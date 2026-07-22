# Case 03: DNS Not Resolving / "Site Can't Be Reached"

## Symptom
Customer reports the website won't load at all — browser shows "This site can't be reached" or "DNS_PROBE_FINISHED_NXDOMAIN."

## Possible Causes
- DNS records misconfigured or not propagated (if a domain change happened recently)
- Domain expired or registration issue
- Customer's local DNS/network issue (not actually our side)
- ISP-level DNS resolution problem on the customer's end
- CDN or hosting provider outage

## Diagnostic Steps
1. **Check if it's happening for everyone or just this customer** — check status page/monitoring, ask on internal channels if others report it.
2. **Run `nslookup <domain>` or `dig <domain>`** myself to see if DNS resolves correctly from my side — if it resolves for me but not the customer, the problem is likely on their end (their network/ISP/local DNS cache).
3. **Ask the customer to try**:
   - A different network (mobile data instead of WiFi) — isolates whether it's their network
   - `ping <domain>` or accessing via a different device — isolates device-specific issues
   - Flushing local DNS cache (`ipconfig /flushdns` on Windows)
4. **Check domain registration status** — confirm the domain hasn't expired (rare, but happens, and causes exactly this symptom for everyone).
5. **Check DNS provider dashboard** — were any DNS records changed recently? A/CNAME record errors will cause this.

## Root Cause (example scenario)
It's isolated to this one customer. Their local ISP's DNS resolver has a stale cached entry pointing to an old IP address (from before the company migrated hosting providers). Other customers on different ISPs are unaffected.

## Fix
- Have the customer try Google's public DNS (8.8.8.8) instead of their ISP's default DNS, or flush their local DNS cache.
- If widespread and not isolated: check DNS TTL settings and propagation status; may need to wait for propagation or contact the DNS provider.

## Customer-Facing Explanation
> "I tested this from my end and the site is loading normally, which tells me this is likely a DNS caching issue specific to your network. Could you try switching to Google DNS (8.8.8.8) or accessing the site on mobile data instead of WiFi? That usually resolves this exact symptom — let me know if it still doesn't load after that."
