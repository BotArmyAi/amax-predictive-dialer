# Amax Predictive Dialer — Full Project Scope

**Project:** Autonomous Predictive Dialer with Retell AI Agent Handoff
**Client:** Amax Lending
**Purpose:** Replace expensive per-call Retell dialing with a predictive dialer that only connects live humans to AI agents, cutting costs ~85%.

---

## Architecture Overview

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────┐
│  Bonzo CRM  │────▶│  Orchestrator │────▶│  Telnyx API │────▶│ Prospect │
│  (prospects) │     │  (Node.js)   │     │  (SIP/PSTN) │     │  Phone   │
└─────────────┘     └──────┬───────┘     └──────┬──────┘     └──────────┘
                           │                     │
                           │              AMD Detection
                           │              (voicemail/busy/
                           │               no-answer filtered)
                           │                     │
                           │              Live Human Detected
                           │                     │
                           ▼                     ▼
                    ┌──────────────┐     ┌─────────────┐
                    │   Dashboard  │     │  Retell AI  │
                    │  (Next.js)   │     │   Agent     │
                    └──────────────┘     └─────────────┘
                           │                     │
                           │              Post-call result
                           │                     │
                           ▼                     ▼
                    ┌──────────────┐     ┌─────────────┐
                    │ Email Reports│     │ Bonzo Update │
                    └──────────────┘     └─────────────┘
```

## Required API Keys (David provides these)

| Service | Purpose | Signup URL |
|---------|---------|------------|
| **Telnyx** | SIP trunk, phone numbers, AMD, call control | https://telnyx.com |
| **Retell** | AI voice agent (already active) | https://retellai.com |
| **Bonzo** | CRM — prospect data, campaign management | Already active |
| **SendGrid or Resend** | Email summaries to David | https://resend.com |

## Environment Variables

```env
# Telnyx
TELNYX_API_KEY=
TELNYX_SIP_CONNECTION_ID=
TELNYX_MESSAGING_PROFILE_ID=

# Retell
RETELL_API_KEY=
RETELL_AGENT_ID_MIA=
RETELL_AGENT_ID_ALEX=

# Bonzo
BONZO_API_KEY=
BONZO_API_BASE_URL=

# Email
RESEND_API_KEY=
REPORT_EMAIL=dgirjis@amaxlending.com

# App
DATABASE_URL=postgresql://...
NEXTAUTH_SECRET=
NEXTAUTH_URL=
DASHBOARD_PASSWORD=

# Dialer Config (defaults — adjustable via dashboard)
MAX_CONCURRENT_CALLS=6
AMD_TIMEOUT_MS=3500
CALLS_PER_BATCH=50
MAX_RETRIES_PER_PROSPECT=3
DIALING_HOURS_START=9
DIALING_HOURS_END=17
DIALING_DAYS=1,2,3,4,5
```

---

## Phase 1: Foundation & Telnyx Integration

**Goal:** Establish core telephony — buy numbers, make outbound calls, detect voicemail vs live human.

### Tasks

#### 1.1 — Project Scaffold
- **Stack:** Next.js 14 (App Router), TypeScript strict, Tailwind, Prisma, PostgreSQL
- **Structure:**
```
amax-predictive-dialer/
├── src/
│   ├── app/                    # Next.js pages + API routes
│   │   ├── api/
│   │   │   ├── dialer/         # Dialer control endpoints
│   │   │   ├── telnyx/         # Telnyx webhook handlers
│   │   │   ├── bonzo/          # Bonzo sync endpoints
│   │   │   ├── retell/         # Retell webhook handlers
│   │   │   └── reports/        # Email report triggers
│   │   ├── dashboard/          # Dashboard UI
│   │   └── login/              # Simple auth
│   ├── lib/
│   │   ├── telnyx.ts           # Telnyx API client
│   │   ├── retell.ts           # Retell API client
│   │   ├── bonzo.ts            # Bonzo API client
│   │   ├── dialer-engine.ts    # Core dialer logic
│   │   ├── amd.ts              # AMD handling
│   │   ├── number-manager.ts   # Number purchase/rotation
│   │   ├── timezone.ts         # Timezone detection from area code
│   │   ├── email.ts            # Email reports
│   │   └── db.ts               # Prisma client
│   └── types/                  # Shared types
├── prisma/
│   └── schema.prisma
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.example
├── package.json
└── README.md
```

#### 1.2 — Database Schema
```prisma
model PhoneNumber {
  id          String   @id @default(cuid())
  number      String   @unique
  telnyxId    String   @unique
  agent       String   // "mia" | "alex"
  areaCode    String
  active      Boolean  @default(true)
  flagged     Boolean  @default(false)
  callCount   Int      @default(0)
  lastUsed    DateTime?
  purchasedAt DateTime @default(now())
  createdAt   DateTime @default(now())
}

model Prospect {
  id            String   @id @default(cuid())
  bonzoId       String   @unique
  campaignId    String
  campaignName  String
  firstName     String
  lastName      String
  phone         String
  areaCode      String
  timezone      String?  // Resolved from area code if unknown
  retryCount    Int      @default(0)
  lastCalledAt  DateTime?
  status        String   @default("pending") // pending | calling | connected | voicemail | busy | no_answer | completed | do_not_call
  sortOrder     Int      // For alphabetical batching
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  calls         Call[]
}

model Call {
  id              String   @id @default(cuid())
  prospectId      String
  prospect        Prospect @relation(fields: [prospectId], references: [id])
  agent           String   // "mia" | "alex"
  phoneNumberUsed String
  telnyxCallId    String?  @unique
  retellCallId    String?
  status          String   // initiated | ringing | amd_processing | voicemail | busy | no_answer | live_detected | transferred | completed | failed
  amdResult       String?  // human | machine | no_answer | busy | fax
  duration        Int?     // seconds
  retellDuration  Int?     // seconds (only the AI conversation part)
  outcome         String?  // positive | neutral | negative | callback | not_interested | wrong_number
  notes           String?  // AI-generated call summary
  costTelnyx      Float?
  costRetell      Float?
  recordingUrl    String?
  transferredAt   DateTime?
  completedAt     DateTime?
  createdAt       DateTime @default(now())
}

model DialSession {
  id            String   @id @default(cuid())
  agent         String
  campaignId    String
  campaignName  String
  status        String   @default("active") // active | paused | completed | stopped
  batchSize     Int      @default(50)
  currentBatch  Int      @default(1)
  totalDialed   Int      @default(0)
  liveConnects  Int      @default(0)
  voicemails    Int      @default(0)
  transfers     Int      @default(0)
  startedAt     DateTime @default(now())
  stoppedAt     DateTime?
}

model Settings {
  id                    String @id @default("default")
  maxConcurrentCalls    Int    @default(6)
  amdTimeoutMs          Int    @default(3500)
  batchSize             Int    @default(50)
  maxRetriesPerProspect Int    @default(3)
  dialingHoursStart     Int    @default(9)  // Local time
  dialingHoursEnd       Int    @default(17) // Local time
  dialingDays           String @default("1,2,3,4,5") // Mon-Fri
  numberRotationAfter   Int    @default(100) // Rotate after N calls
}
```

#### 1.3 — Telnyx Number Management
```typescript
// lib/number-manager.ts
// Capabilities required:
// - purchaseNumbers(areaCode: string, quantity: number): Buy local numbers matching prospect area codes
// - rotateNumber(agent: string): Pick least-used active number for next call
// - flagNumber(numberId: string): Mark as flagged (spam labeled), stop using
// - autoReplenish(): If active numbers for an agent < 3, auto-buy replacements
// - releaseNumber(numberId: string): Release flagged numbers after 30 days

// Number rotation strategy:
// 1. Group numbers by area code
// 2. Match prospect area code to number area code (local presence)
// 3. Round-robin within matching numbers
// 4. Track calls-per-number, rotate after threshold (default 100)
// 5. If number gets flagged by carriers, auto-replace
```

#### 1.4 — Telnyx Call Control
```typescript
// lib/telnyx.ts
// Outbound call flow:
// 1. Create outbound call via Telnyx Call Control API
// 2. Set AMD detection enabled
// 3. Handle webhooks for call events:
//    - call.initiated → log call started
//    - call.answered → AMD starts processing
//    - call.machine.detection.ended → result: human | machine | ...
//      - If machine → hang up immediately (don't waste Retell minutes)
//      - If human → transfer to Retell agent via SIP
//    - call.hangup → log final status
//    - call.bridged → log transfer success

// AMD Configuration:
// - Use Telnyx premium AMD (most accurate)
// - Timeout: 3500ms (balance between accuracy and wait time)
// - If AMD uncertain after timeout: treat as human (better to transfer than miss a lead)
```

### Phase 1 Tests
- [ ] **Unit:** Number purchase mock → returns valid number object
- [ ] **Unit:** Number rotation → distributes calls evenly across numbers
- [ ] **Unit:** AMD result handling → correct routing for each AMD outcome
- [ ] **Integration:** Telnyx API → actually purchase a number (use test/sandbox mode)
- [ ] **Integration:** Telnyx API → make outbound call to test number
- [ ] **Integration:** Telnyx webhook → receives and processes call events correctly
- [ ] **E2E:** Full call flow with test number → AMD detection → correct outcome logged

---

## Phase 2: Bonzo CRM Integration

**Goal:** Pull prospects from campaigns, maintain sync, respect all filtering rules.

### Tasks

#### 2.1 — Bonzo API Client
```typescript
// lib/bonzo.ts
// Required endpoints (verify against Bonzo API docs):
// - GET campaigns → list all campaigns
// - GET campaign/:id/prospects → list prospects in campaign
// - GET prospect/:id → prospect details
// - PUT prospect/:id → update prospect record
//
// CRITICAL RULES (from David's requirements):
// 1. ONLY pull from specified campaign (e.g., "Refi New Leads")
// 2. NEVER call prospects outside the target campaign
// 3. Validate campaign membership BEFORE every call
// 4. Sort prospects alphabetically by lastName, firstName
// 5. Process in batches of 50
// 6. After completing full list, start over from top
// 7. Max 3 retry attempts per prospect
// 8. Do NOT move prospects between campaigns
// 9. Do NOT add/modify tags
```

#### 2.2 — Campaign Sync Service
```typescript
// Sync flow:
// 1. On start / every 30 min: pull full prospect list from target campaign
// 2. Upsert into local Prospect table
// 3. Assign sortOrder based on alphabetical order (lastName, firstName)
// 4. Flag any prospects that disappeared from campaign (removed externally)
// 5. SAFEGUARD: Before any call, verify prospect.campaignId matches target campaign
//    - Double-check via Bonzo API if local data is >30 min old
//    - If mismatch → skip prospect, log warning, alert David
```

#### 2.3 — Prospect Filtering Engine
```typescript
// Filters applied BEFORE dialing:
// 1. Campaign membership verified ← MOST IMPORTANT (David's #1 issue)
// 2. retryCount < maxRetries (default 3)
// 3. Not called in last 24 hours
// 4. Within dialing hours for prospect's timezone
// 5. Current day is Mon-Fri
// 6. Prospect status not in: completed, do_not_call, wrong_number
// 7. Prospect phone number is valid (10+ digits, not David's number lol)
//
// Timezone resolution:
// - If prospect has timezone in Bonzo → use it
// - If not → resolve from phone area code (use libphonenumber or area-code-timezone mapping)
// - If area code unknown → default to EST (conservative)
```

### Phase 2 Tests
- [ ] **Unit:** Prospect sorting → correct alphabetical order
- [ ] **Unit:** Filter engine → correctly excludes over-retried, wrong timezone, wrong campaign
- [ ] **Integration:** Bonzo API → pull real prospects from test campaign
- [ ] **Integration:** Campaign verification → rejects prospect not in target campaign
- [ ] **E2E:** Sync + filter → only valid prospects queued for dialing
- [ ] **CRITICAL TEST:** Create a prospect NOT in target campaign → verify system NEVER dials them

---

## Phase 3: Retell AI Agent Handoff

**Goal:** When AMD detects a live human, seamlessly transfer the call to the Retell AI agent.

### Tasks

#### 3.1 — Retell Transfer Bridge
```typescript
// lib/retell.ts
// Transfer flow:
// 1. AMD confirms live human
// 2. Telnyx bridges call to Retell via SIP or WebRTC
// 3. Pass prospect context to Retell (name, property info, loan details)
// 4. Retell agent takes over conversation
// 5. On call end, Retell webhook fires with:
//    - Call transcript
//    - Call outcome/sentiment
//    - Duration
//    - Any extracted info (callback time, interest level, etc.)
//
// Retell integration options (pick based on Retell's current API):
// Option A: SIP Transfer — Telnyx transfers active call to Retell SIP endpoint
// Option B: Retell Create Call API — trigger Retell to call prospect directly (less ideal, adds latency)
// Option C: WebSocket — stream audio from Telnyx to Retell via WebSocket
//
// Preferred: Option A (SIP transfer) — lowest latency, most natural
// Fallback: Option C if SIP not available
//
// IMPORTANT: Pass prospect metadata to Retell so the AI agent knows who it's talking to:
// - First name, last name
// - Property address
// - Current rate, loan balance
// - Campaign context (refi)
```

#### 3.2 — Retell Webhook Handler
```typescript
// POST /api/retell/webhook
// Handles:
// - call_ended → extract outcome, transcript, duration
// - call_analyzed → sentiment analysis, key topics
//
// Post-call actions:
// 1. Update Call record with Retell data
// 2. Update Prospect status based on outcome
// 3. If positive/neutral → queue for email report
// 4. If callback requested → create follow-up task
// 5. Log Retell cost for the call
```

### Phase 3 Tests
- [ ] **Unit:** Context builder → correctly formats prospect data for Retell
- [ ] **Integration:** Retell API → create test call, verify webhook received
- [ ] **Integration:** SIP transfer → Telnyx call bridges to Retell successfully
- [ ] **E2E:** Full flow: Telnyx dial → AMD human → transfer to Retell → post-call logged
- [ ] **Latency test:** Time from AMD human detection to Retell agent speaking < 2 seconds

---

## Phase 4: Dialer Engine (Core Orchestrator)

**Goal:** The brain — manages concurrent calls, batching, pacing, and the full dialing loop.

### Tasks

#### 4.1 — Dialer Engine
```typescript
// lib/dialer-engine.ts
//
// Core loop:
// 1. Check: is it within dialing hours? Is it Mon-Fri? If no → sleep until next window.
// 2. Pull next batch of filtered prospects (batch size from settings, default 50)
// 3. Begin concurrent dialing (maxConcurrentCalls from settings, default 6)
// 4. For each call:
//    a. Select phone number (local presence matching)
//    b. Initiate Telnyx call with AMD enabled
//    c. Wait for AMD result
//    d. Route: human → Retell transfer | machine → hang up | no answer → log + retry later
// 5. Maintain concurrency: as calls complete, start new ones (keep 4-8 active)
// 6. After batch complete → start next batch
// 7. After all prospects dialed → loop back to first (respecting retry limits)
//
// Pacing strategy:
// - Don't blast all 6 calls simultaneously at start
// - Stagger: 1 call every 500ms until max concurrent reached
// - This prevents all calls connecting at once (overwhelming single Retell agent)
//
// Agent assignment:
// - Each DialSession is tied to one agent (Mia or Alex)
// - Each agent can run independently with separate campaigns
// - Agents use their own phone number pools
//
// Safety:
// - If Telnyx API errors 3x in a row → pause session, alert David
// - If Retell transfer fails → apologize to prospect, hang up gracefully, log error
// - If >50% of calls in a batch fail → pause and alert
// - NEVER exceed 10 concurrent calls (hard cap regardless of settings)
```

#### 4.2 — Session Manager
```typescript
// API endpoints:
// POST /api/dialer/start   → Start a dial session for an agent
//   Body: { agent: "mia" | "alex", campaignId: string }
// POST /api/dialer/pause   → Pause active session
// POST /api/dialer/resume  → Resume paused session
// POST /api/dialer/stop    → Stop session completely
// GET  /api/dialer/status  → Current session stats
//
// Session states: active → paused → active → completed
//                 active → stopped (manual kill)
//                 active → error (auto-pause on failures)
```

### Phase 4 Tests
- [ ] **Unit:** Pacing → calls staggered correctly, never exceeds max concurrent
- [ ] **Unit:** Batch progression → moves through alphabetical list correctly
- [ ] **Unit:** Retry logic → respects max retries, 24hr cooldown
- [ ] **Unit:** Time window → rejects calls outside Mon-Fri 9-5 local time
- [ ] **Integration:** Start session → dials first batch → handles results
- [ ] **E2E:** Full session: start → dial batch → AMD → transfer/skip → next batch → complete
- [ ] **Safety test:** Simulate 3 consecutive failures → session auto-pauses
- [ ] **Safety test:** Attempt to start outside dialing hours → rejected

---

## Phase 5: Dashboard & Reporting

**Goal:** Simple web UI for David to manage everything + automated email reports.

### Tasks

#### 5.1 — Dashboard UI
```
Pages:
├── /login                  → Simple password auth
├── /dashboard              → Overview: active sessions, today's stats, cost summary
├── /dashboard/agents       → Agent management (Mia/Alex): start/stop/pause dialing
├── /dashboard/campaigns    → Campaign sync status, prospect counts
├── /dashboard/calls        → Call log with filters (date, agent, outcome, campaign)
├── /dashboard/numbers      → Phone number inventory, rotation status, flagged numbers
├── /dashboard/settings     → Dialer config (concurrent calls, hours, retries, etc.)
└── /dashboard/reports      → Generate/view reports, email settings

Dashboard stats (real-time):
- Calls made today / this week / this month
- Live connect rate (%)
- Transfers to AI agent
- Positive / Neutral / Negative outcomes
- Cost: Telnyx spend vs. estimated Retell-only cost (show savings!)
- Active concurrent calls (live counter)
- Prospects remaining in current batch
```

#### 5.2 — Email Reports
```typescript
// lib/email.ts
// Automated emails to dgirjis@amaxlending.com:
//
// 1. Real-time alerts (immediate):
//    - Positive outcome calls (prospect interested)
//    - Neutral outcome calls (might be interested)
//    - Callback requests
//    Template: Prospect name, phone, address, call summary, transcript snippet, agent
//
// 2. Daily summary (end of dialing hours):
//    - Total calls made
//    - Live connects / connect rate
//    - Outcomes breakdown
//    - Top prospects (positive/callback)
//    - Cost summary (Telnyx + Retell)
//    - Estimated savings vs. Retell-only
//
// 3. Weekly summary (Friday EOD):
//    - Week totals
//    - Best performing time slots
//    - Number health (any flagged?)
//    - Campaign progress (% of list contacted)
```

### Phase 5 Tests
- [ ] **Unit:** Report generator → correct stats aggregation
- [ ] **Unit:** Email template → renders correctly with sample data
- [ ] **Integration:** Dashboard API → returns correct live stats
- [ ] **Integration:** Email send → delivers to test address
- [ ] **E2E:** Complete call → positive outcome → email sent within 60 seconds
- [ ] **E2E:** Dashboard → shows real-time call counter during active session
- [ ] **UI test:** Dashboard renders correctly on mobile (David will check on phone)

---

## Phase 6: Hardening & Production Deploy

**Goal:** Battle-test everything, add monitoring, deploy to production.

### Tasks

#### 6.1 — Error Handling & Recovery
- Telnyx API failures → exponential backoff, session pause after 3 consecutive
- Retell transfer failures → graceful prospect handling ("we'll call back"), log error
- Bonzo sync failures → continue with cached data, alert David
- Database connection issues → retry with backoff
- Process crash → auto-restart via PM2/systemd, resume from last position
- Duplicate call prevention → check call log before dialing any prospect

#### 6.2 — Rate Limiting & Safety
- Hard cap: 10 concurrent calls max (never exceed regardless of config)
- Telnyx API: respect rate limits (100 calls/sec default)
- Bonzo API: respect rate limits
- DNC list check: if prospect says "don't call" → mark do_not_call immediately
- Cost cap: configurable daily spend limit, auto-pause if exceeded

#### 6.3 — Monitoring & Alerts
- Health check endpoint: GET /api/health
- Webhook for critical errors → Telegram notification to David
- Daily cost tracking vs budget
- Number health monitoring (spam score tracking if available)

#### 6.4 — Deployment
- **Target:** David's existing DigitalOcean droplet (45.55.54.146)
- **Process manager:** PM2
- **Database:** PostgreSQL (already on server)
- **Reverse proxy:** Caddy (already on server)
- **Domain:** dialer.amaxlending.com (or subdomain David chooses)
- **SSL:** Auto via Caddy

#### 6.5 — Production Checklist
- [ ] All env vars set and validated on startup
- [ ] Database migrations run cleanly
- [ ] Telnyx webhooks registered and verified
- [ ] Retell webhooks registered and verified  
- [ ] PM2 ecosystem config with auto-restart
- [ ] Caddy config with SSL
- [ ] Backup strategy for database
- [ ] Log rotation configured
- [ ] All tests passing in production environment

### Phase 6 Tests
- [ ] **Load test:** 50 concurrent calls simulated → system stable
- [ ] **Failure test:** Kill database → system pauses gracefully, resumes on recovery
- [ ] **Failure test:** Telnyx webhook delivery fails → retry mechanism works
- [ ] **Recovery test:** Process crash → PM2 restarts → resumes dial session
- [ ] **Cost test:** Set $1 daily limit → system pauses when exceeded
- [ ] **Full E2E production test:** Real calls to test numbers, full flow end to end

---

## Implementation Notes for AI Agent

### Order of Operations
1. **Phase 1 first** — get telephony working before anything else
2. **Phase 2 next** — Bonzo integration (this was the biggest source of bugs before)
3. **Phase 3** — Retell handoff (the money maker)
4. **Phase 4** — Orchestrator (ties everything together)
5. **Phase 5** — Dashboard (David needs visibility)
6. **Phase 6** — Harden and deploy

### Critical Requirements (Non-Negotiable)
1. **Campaign isolation** — NEVER call a prospect not in the target campaign. This was the #1 bug in the previous system. Triple-validate.
2. **Time windows** — Mon-Fri only, 9am-5pm in prospect's local timezone. David got complaints about weekend/early morning calls.
3. **Retry limits** — Max 3 attempts per prospect. People complained about repeated calls.
4. **Number pronunciation** — This is a Retell config issue, not this system's job. But if passing context to Retell, format numbers as words (e.g., "six point eight percent" not "6.8%").
5. **Alphabetical ordering** — David specifically requested A-Z by last name, in batches of 50.

### API Documentation to Reference
- **Telnyx Call Control:** https://developers.telnyx.com/docs/api/v2/call-control
- **Telnyx AMD:** https://developers.telnyx.com/docs/api/v2/call-control/answering-machine-detection
- **Telnyx Number Orders:** https://developers.telnyx.com/docs/api/v2/numbers
- **Retell API:** https://docs.retellai.com/api-references
- **Bonzo API:** Check David's Bonzo account for API docs / ask David for API documentation link

### Cost Estimates
| Item | Cost |
|------|------|
| Telnyx phone numbers | ~$1/mo each |
| Telnyx outbound calls | ~$0.005/min |
| Telnyx AMD | Included with call control |
| Retell (only live connects) | ~$0.10-0.20/min |
| DigitalOcean (existing) | $0 additional |
| **Total per 1000 dials** | **~$15-25** vs **$150-250 current** |

### Testing Strategy
- Use Telnyx test/sandbox mode for Phase 1-4 development
- Use a dedicated test phone number for E2E testing before going live
- Create a test campaign in Bonzo with 5-10 test prospects (team members)
- Run full E2E with real calls to team members before production launch
- Monitor first 100 production calls manually before going hands-off

---

## Success Criteria
- [ ] David pastes 3 API keys, hits "Start" → system dials autonomously
- [ ] Only prospects from target campaign are ever called
- [ ] Calls only happen Mon-Fri, 9am-5pm prospect local time
- [ ] Max 3 retries per prospect
- [ ] Live humans transferred to Retell in <2 seconds
- [ ] Voicemails/busy/no-answer filtered before Retell (no wasted AI minutes)
- [ ] David gets email for every positive/neutral call within 60 seconds
- [ ] Daily summary email at end of dialing hours
- [ ] Dashboard shows real-time stats
- [ ] 80%+ cost reduction vs current Retell-only dialing
- [ ] System runs stable for 8 hours continuous without intervention
