# How To Use This Scope — Instructions for David

## What This Is
A complete project scope for building your own predictive dialer. Your AI bot reads it, builds it phase by phase, tests each phase, and moves on.

## What You Need First
Sign up for these (5 min each):
1. **Telnyx** → https://telnyx.com (SIP trunk + phone numbers)
2. **Resend** → https://resend.com (email reports, free tier is fine)
3. You already have Retell and Bonzo — just grab the API keys.

## How To Tell Your AI Bot to Build It

Copy and paste the prompt below to your AI bot. Replace the placeholder values with your real API keys.

---

### 🔽 COPY EVERYTHING BELOW THIS LINE 🔽

---

## Project: Amax Predictive Dialer

Read the full project scope here: https://github.com/BotArmyAi/amax-predictive-dialer/blob/master/README.md

That README contains the complete architecture, database schema, file structure, every phase broken into tasks, all test requirements, and critical rules.

### Your Instructions

**Build this project phase by phase. Do NOT skip ahead.**

For each phase (1 through 6):
1. Read the phase requirements from the README
2. Implement every task in that phase
3. Run ALL tests listed for that phase
4. Do not move to the next phase until all tests pass
5. After each phase, report: what you built, what tests passed, any issues

### Phase Order (mandatory)
- **Phase 1:** Foundation & Telnyx Integration (telephony, numbers, AMD)
- **Phase 2:** Bonzo CRM Integration (prospect sync, campaign filtering)
- **Phase 3:** Retell AI Agent Handoff (SIP transfer, webhooks)
- **Phase 4:** Dialer Engine (orchestrator, concurrency, batching)
- **Phase 5:** Dashboard & Reporting (UI, email reports)
- **Phase 6:** Hardening & Production Deploy (error handling, monitoring, deploy)

### Environment Variables
Set these up in `.env`:
```
TELNYX_API_KEY=YOUR_TELNYX_KEY
TELNYX_SIP_CONNECTION_ID=YOUR_SIP_CONNECTION_ID
RETELL_API_KEY=YOUR_RETELL_KEY
RETELL_AGENT_ID_MIA=YOUR_MIA_AGENT_ID
RETELL_AGENT_ID_ALEX=YOUR_ALEX_AGENT_ID
BONZO_API_KEY=YOUR_BONZO_KEY
BONZO_API_BASE_URL=YOUR_BONZO_URL
RESEND_API_KEY=YOUR_RESEND_KEY
REPORT_EMAIL=dgirjis@amaxlending.com
DATABASE_URL=postgresql://YOUR_DB_CONNECTION
NEXTAUTH_SECRET=GENERATE_A_RANDOM_STRING
DASHBOARD_PASSWORD=YOUR_DASHBOARD_PASSWORD
```

### Critical Rules (read these carefully)
1. **Campaign isolation is #1 priority.** NEVER dial a prospect not in the target campaign. Triple-validate before every call. This was our biggest bug before.
2. **Dialing hours:** Mon-Fri only, 9am-5pm in the prospect's local timezone. Use area code to determine timezone if unknown.
3. **Max 3 retries** per prospect. No exceptions.
4. **Alphabetical order** by last name, batches of 50.
5. **All tests must pass** before moving to the next phase.
6. **Use Telnyx sandbox/test mode** during development. Do NOT make real calls until Phase 6 production testing.

### Deploy Target
- Server: Your existing DigitalOcean droplet
- Process manager: PM2
- Database: PostgreSQL
- Reverse proxy: Caddy
- Domain: Set up a subdomain (e.g., dialer.amaxlending.com)

### When You're Done
After Phase 6 is complete and all production tests pass:
1. Run 10 test calls to team members' phones
2. Verify: AMD detection works, live calls transfer to Retell, voicemails get filtered
3. Verify: dashboard shows real-time stats
4. Verify: email reports arrive for positive/neutral outcomes
5. Report final results and the system is ready for production

Start with Phase 1 now.

---

### 🔼 COPY EVERYTHING ABOVE THIS LINE 🔼

---

## That's It
Paste that to your bot, fill in the API keys, and let it run. It'll build the whole thing phase by phase, testing as it goes.

If your bot has questions about the Bonzo API specifically (since their docs aren't public), you may need to provide the API documentation URL or paste relevant endpoints.
