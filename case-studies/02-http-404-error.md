# Case 02: Website Showing 404 for a Page That Should Exist

## Symptom
A customer clicks a link (from an email, bookmark, or in-app navigation) and gets a "404 Page Not Found" error, even though the page should exist.

## Possible Causes
- The URL structure changed (page moved/renamed) and the old link wasn't redirected
- Typo in the URL, or a broken link in an email/marketing campaign
- The resource was deleted (e.g., a user's document or record)
- Permissions issue being incorrectly shown as a 404 instead of a 403 (some apps hide "forbidden" behind "not found" for security)
- DNS pointing to the wrong environment (e.g., old staging server)

## Diagnostic Steps
1. **Get the exact URL** the customer used — copy-paste it, don't retype (typos are common and easy to miss).
2. **Try the URL myself** in an incognito window (rules out the customer's browser cache/cookies as the cause).
3. **Check if the resource exists** in the backend/admin panel — was it deleted or renamed?
4. **Check if this is a permissions issue** — log in as a test user with the same access level as the customer and see if the behavior repeats.
5. **Check when this link was generated** — was it from an old email campaign referencing a URL structure that's since changed?

## Root Cause (example scenario)
The company recently restructured URLs (e.g., `/dashboard/reports` → `/analytics/reports`) as part of a product update, and old bookmarked links or old email links weren't redirected to the new path.

## Fix
- Immediate: give the customer the correct, working URL.
- Underlying fix (engineering): set up a redirect rule (301 redirect) from the old URL pattern to the new one, so this doesn't affect every customer with an old bookmark.

## Customer-Facing Explanation
> "Thanks for flagging this — that link was from an older version of our site structure, which has since changed. Here's the correct link: [URL]. I've also flagged this to our team so we can redirect the old link automatically for anyone else who has it bookmarked."
