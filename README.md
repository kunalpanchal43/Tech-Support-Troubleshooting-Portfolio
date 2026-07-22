# Technical Support Troubleshooting Portfolio

I'm a BCA graduate preparing for a Technical Support Engineer role in a SaaS/product environment. This repo documents how I approach common technical issues — not just "what's the fix," but how I'd actually diagnose the problem the way a support engineer does: gather symptoms, form hypotheses, isolate the cause, verify, and explain it clearly to a customer.

Each case study follows the same structure:
1. **Symptom** — what the user/customer reports
2. **Possible causes** — the range of things it could be
3. **Diagnostic steps** — how I'd narrow it down (tools, commands, questions to ask)
4. **Root cause** — the most likely actual cause in this scenario
5. **Fix** — the resolution
6. **Customer-facing explanation** — how I'd summarize this in a ticket/chat reply, in plain language

## Case Studies

| # | Issue | Category |
|---|-------|----------|
| 01 | [Website showing 500 Internal Server Error](case-studies/01-http-500-error.md) | Web/HTTP |
| 02 | [Website showing 404 for a page that should exist](case-studies/02-http-404-error.md) | Web/HTTP |
| 03 | [DNS not resolving / "site can't be reached"](case-studies/03-dns-not-resolving.md) | Networking |
| 04 | [Slow API response times](case-studies/04-slow-api-response.md) | Web/API |
| 05 | [SQL query returning wrong/duplicate data](case-studies/05-sql-wrong-data.md) | Database |
| 06 | [User can't log in — "invalid credentials" but password is correct](case-studies/06-login-failure.md) | Application |
| 07 | [Application works on one browser, not another](case-studies/07-browser-specific-issue.md) | Web/Frontend |
| 08 | [Third-party API integration suddenly failing](case-studies/08-api-integration-failure.md) | Integration |

## Why I built this

Most fresher resumes list skills without proof. I wanted to show, not just claim, that I understand how to think through a technical problem the way a support engineer would — asking the right questions, using the right tools, and explaining the fix without jargon.

## Tools referenced across these case studies
- SQL (joins, filtering, debugging queries)
- Browser DevTools (Network tab, Console)
- Command line: `ping`, `nslookup`/`dig`, `curl`, `traceroute`
- HTTP status codes and REST API concepts
- Basic Linux log reading (`tail`, `grep`)
