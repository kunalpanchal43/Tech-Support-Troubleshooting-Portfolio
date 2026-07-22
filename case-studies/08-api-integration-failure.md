# Case 08: Third-Party API Integration Suddenly Failing

## Symptom
Customer's integration (e.g., syncing with Slack, Google Calendar, a payment gateway) was working fine and suddenly stopped, with errors like "authentication failed" or "connection error."

## Possible Causes
- The third-party API changed something (deprecated an endpoint, changed auth requirements)
- OAuth token/API key expired and wasn't refreshed automatically
- The third-party service itself is down (check their status page)
- Rate limit exceeded on the third-party API
- Customer revoked access accidentally (e.g., removed the app from their Google account permissions)

## Diagnostic Steps
1. **Check the exact error message and error code** — this usually tells you immediately whether it's an auth issue (401/403) vs a rate limit (429) vs a server issue (5xx from the third party).
2. **Check the third-party service's public status page** (e.g., status.slack.com) — rules out "it's down on their end, nothing to do with us."
3. **Check our integration logs** for this customer — when did it last work, what changed at that exact time?
4. **Check token/credential expiry** — OAuth tokens often expire and need a refresh flow; check if the refresh token itself failed or expired (this happens if a user doesn't log in for a long time, or revokes access).
5. **Ask the customer**: did they recently change anything on the third-party service's side — password change, revoked app permissions, organization admin settings?

## Root Cause (example scenario)
The error code is 401 (unauthorized). Checking logs shows the OAuth access token expired, and the refresh token also failed — tracing further shows the customer's IT admin revoked the app's access in their Google Workspace admin console, likely during a routine security review, without realizing it would break the integration.

## Fix
- Immediate: guide the customer to re-authorize the integration (re-connect via OAuth flow), since revoked access requires a fresh authorization, not just a token refresh.
- If it's a recurring issue: check whether the app needs to request a longer-lived token scope, or whether we should send an automated alert before tokens expire.

## Customer-Facing Explanation
> "I checked our logs and found that the connection to Google was interrupted because access was revoked on Google's side, possibly during an admin security review. This isn't something on our end — to fix it, you'll just need to reconnect the integration: go to Settings → Integrations → Reconnect Google. Let me know once you've done that and I'll confirm the sync is working again."
