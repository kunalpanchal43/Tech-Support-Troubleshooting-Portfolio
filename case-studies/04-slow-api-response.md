# Case 04: Slow API Response Times

## Symptom
Customer using the product's API integration reports that requests are taking much longer than usual to respond (e.g., 10+ seconds instead of the usual under 1 second).

## Possible Causes
- Backend database query became slow (e.g., missing index, table grew large)
- Increased traffic/load on the server
- Customer sending an inefficient request (e.g., requesting a huge dataset in one call, no pagination)
- Network latency between customer and server (regional/ISP issue)
- A specific endpoint has a bug causing it to do unnecessary work

## Diagnostic Steps
1. **Ask for specifics**: which endpoint, what request payload, approximate timestamps, is it all requests or just one endpoint?
2. **Check API response times on our monitoring dashboard** for that endpoint — is this affecting everyone or just this customer?
3. **Check if the customer's request is unusually large** — e.g., are they requesting 10,000 records in one call instead of using pagination?
4. **Use `curl -w "@timing-format"` or browser DevTools Network tab** to measure actual response time and see where time is spent (DNS lookup, connection, waiting for server, downloading).
5. **Check server-side logs/APM tool** (if accessible) for slow database query logs around that endpoint.

## Root Cause (example scenario)
The customer is calling an endpoint that returns a full list of records without using pagination, and their account has grown to have significantly more records than when they first integrated — the query was fine at their old data size, but now scans a much larger table without an index optimized for it.

## Fix
- Immediate: advise the customer to use the pagination parameters already supported by the API (`?limit=50&offset=0`) to reduce response size.
- Longer-term (engineering): flag to the team that this endpoint may need a database index or query optimization for accounts with large datasets.

## Customer-Facing Explanation
> "I checked this on our end — the delay is happening because your account now has a large number of records, and the request you're sending pulls all of them in a single call. Our API supports pagination (using the `limit` and `offset` parameters), which should bring response times back down significantly. Here's a quick example: [example]. I've also shared this with our engineering team to see if we can optimize this further on our side."
