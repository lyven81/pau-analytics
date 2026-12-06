# Lead Check — 2026-12-06

**Run time:** 2026-12-06 (automated scheduled task)
**Status:** ⚠️ API UNREACHABLE

---

## What Happened

The scheduled lead check ran but could **not reach the Web Chat Lead Manager API**.

```
GET https://web-chat-lead-manager-production.up.railway.app/api/leads  → 403 (blocked)
GET https://web-chat-lead-manager-production.up.railway.app/api/stats  → 403 (blocked)
```

The outbound proxy used by this remote Claude Code session does not allow connections to `web-chat-lead-manager-production.up.railway.app`. This is a **network policy restriction** on the cloud environment — not a Railway outage.

---

## What This Means

- No lead data was fetched.
- No follow-up messages were drafted.
- **Action required from you** to review leads manually today.

---

## How to Check Leads Manually

1. Open the Railway dashboard: https://railway.app
2. Navigate to your Web Chat Lead Manager project
3. Open the app URL and check the `/api/leads` endpoint directly
4. Or run the lead check locally from your Windows machine:
   - Double-click `start.bat` in `C:\Users\Lenovo\Documents\Pau Analytics\Web Chat Lead Manager\`
   - Then ask Claude: "check leads"

---

## To Fix the Automated Check

The Railway app URL is blocked by the Claude Code remote session's egress proxy. To allow it, you need to whitelist `web-chat-lead-manager-production.up.railway.app` in the session's network policy at https://code.claude.com/docs/en/claude-code-on-the-web.

---

*This file is overwritten each day by the scheduled lead check task.*
