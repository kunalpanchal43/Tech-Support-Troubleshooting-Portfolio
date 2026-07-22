# Case 07: Application Works on One Browser, Not Another

## Symptom
Customer reports a feature (e.g., a button, a form, an upload) doesn't work in one browser (say, Safari) but works fine in Chrome.

## Possible Causes
- Browser-specific JavaScript API not supported or behaving differently (e.g., a feature Safari implements differently from Chrome)
- CSS rendering difference causing an element to be invisible/unclickable
- Browser extension interfering (ad blockers are a very common cause)
- Outdated browser version missing a needed feature
- Cached old version of the app's JS/CSS files

## Diagnostic Steps
1. **Confirm the exact browser and version** — "Safari" could mean very different behavior across versions.
2. **Reproduce it myself** in the same browser/version if possible.
3. **Check browser console for JavaScript errors** (DevTools → Console) — this is usually the fastest way to spot the actual failure, e.g., a function not defined or an API not supported.
4. **Ask the customer to try**:
   - Incognito/private window (rules out extensions and cache)
   - Disabling extensions temporarily (rules out ad blockers, which commonly block scripts thinking they're trackers)
   - Hard refresh (Ctrl+Shift+R) to rule out stale cached files
5. **Check if this is a known browser compatibility gap** — search internal bug tracker/known issues list for this browser.

## Root Cause (example scenario)
Browser console shows an error referencing a JavaScript method that Safari doesn't support in the same way Chrome does. The upload button relies on this method, so clicking it silently fails in Safari with no visible error to the user — just nothing happens.

## Fix
- Immediate: recommend the customer use Chrome/Firefox as a workaround while this is fixed.
- Underlying fix (engineering): add a compatibility shim or alternate implementation for Safari, and add proper error handling so the button shows a message instead of failing silently.

## Customer-Facing Explanation
> "Thanks for the detailed report — I was able to reproduce this, and it turns out to be a compatibility issue specific to Safari that our engineering team will need to fix on their end. In the meantime, using Chrome or Firefox should let you use this feature without issue. I've filed this with our engineering team and will update you once it's resolved in Safari."
