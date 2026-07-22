# Case 01: Website Showing 500 Internal Server Error

## Symptom
A customer reports that a page (e.g., their dashboard or checkout page) shows "500 Internal Server Error" instead of loading normally.

## Possible Causes
- Bug in server-side code (unhandled exception)
- Database connection failure or timeout
- Server resource exhaustion (memory/CPU maxed out)
- A recent deployment introduced a bug
- Misconfigured server settings (e.g., wrong environment variables)
- Third-party service the server depends on is down

## Diagnostic Steps
1. **Reproduce the issue** — try loading the same page myself; note the exact time it happened.
2. **Check server/application logs** around that timestamp using `tail -f` or `grep` for error traces — this usually shows the actual exception, not just "500."
3. **Check recent deployments** — was there a code release around the time this started? A 500 that started suddenly often correlates with a recent change.
4. **Check dependent services** — is the database up? Is a third-party API (payment gateway, auth provider) responding?
5. **Check server health** — CPU/memory usage, disk space (a full disk can cause 500s in surprising ways).
6. **Ask the customer**: does it happen every time, or intermittently? On all pages or just one? This narrows "broad outage" vs "specific bug."

## Root Cause (example scenario)
Logs show a database connection pool exhaustion — too many simultaneous requests, and the app ran out of available DB connections, causing unhandled exceptions on any request needing the database.

## Fix
- Immediate: restart the affected service to clear the connection pool and restore access.
- Underlying fix (for engineering team): increase connection pool size or fix a query that wasn't releasing connections properly.
- As support, my job is to identify this is a backend/infra issue, gather the right diagnostic info (timestamps, affected users, logs if accessible), and escalate to the right team with clear context — not to fix the code myself.

## Customer-Facing Explanation
> "Thanks for reporting this — I can see this was caused by a temporary issue on our server that affected some requests around [time]. Our engineering team has restored normal service, and I've confirmed the page is loading correctly again on my end. Could you try refreshing and let me know if you still see the error?"

**Note:** No internal jargon ("connection pool exhaustion") in the customer reply — just what happened and that it's resolved.
