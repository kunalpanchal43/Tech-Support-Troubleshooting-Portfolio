# Case 06: User Can't Log In — "Invalid Credentials" but Password Is Correct

## Symptom
Customer insists their password is correct (sometimes even copy-pasting it), but the app keeps saying "invalid credentials."

## Possible Causes
- Caps Lock on, or autofill inserting a trailing space
- Account is actually locked/disabled (but the error message is generic and doesn't say so)
- Customer has multiple accounts and is trying the wrong email
- Password was recently changed and customer is using the old one
- SSO/OAuth account trying to log in with a password (if they normally use "Sign in with Google")
- Browser extension or cached old session interfering

## Diagnostic Steps
1. **Ask which email/username they're using** — confirm it matches an actual account in our system (a wrong-but-similar email is one of the most common causes).
2. **Check account status in the admin panel** — is it locked, suspended, or pending verification? A locked account often shows the same generic "invalid credentials" message for security reasons (not revealing account exists).
3. **Check login attempt logs** — how many failed attempts, from where, any pattern (e.g., all attempts show a trailing space or unusual character)?
4. **Ask how they usually log in** — password, or "Sign in with Google/Microsoft"? If they normally use SSO and are now trying a password, that explains it directly.
5. **Ask them to try**: incognito window (rules out extensions/cache), typing password manually instead of autofill (rules out autofill bugs), checking Caps Lock.

## Root Cause (example scenario)
The account has an SSO (Google Sign-In) association, but the customer is trying to log in using "forgot password" flow, which doesn't apply to SSO-only accounts — the system correctly rejects the password attempt but the error message doesn't clarify this.

## Fix
- Immediate: direct the customer to use "Sign in with Google" instead of the password field.
- Longer-term (product/engineering suggestion): the error message should be more specific for SSO accounts, so customers aren't confused — this is a good candidate for a support-to-product feedback loop.

## Customer-Facing Explanation
> "I checked your account, and it looks like it's set up to sign in with Google rather than a password. Could you try the 'Sign in with Google' button on the login page instead? That should log you in directly using your Google account."
