# Browser Session Identity and Desktop Readback

## Problem

LawLink may be open in the user's macOS Safari while the agent's `browser_*` tools operate an independent CLI/headless browser. The two contexts do not implicitly share cookies, LocalStorage, tabs, or authentication state.

## Evidence pattern

Record these fields separately:

- `instance`: Safari / Chrome / CLI-headless;
- `origin`: exact scheme + host + port;
- `url`: final tab URL after navigation;
- `title`: page title;
- `authenticated_ui`: a small, non-sensitive set of visible labels proving the protected page rendered;
- `api_db_runtime`: separate API/database/launchd evidence, never substituted for UI evidence.

A CLI redirect to `/login?callbackUrl=...` proves only that the CLI context lacks a reusable session. It does not prove the desktop browser is logged out.

## macOS read-only fallback

If `computer_use` cannot attach to the desktop, use native read-only AppleScript to inspect Safari/Chrome window/tab URL and title. If permitted for the UI verification task, execute DOM reads that return only page title, URL, visible non-sensitive text, and control labels. Never read `document.cookie`, tokens, password fields, or storage values; never type a password.

Example read-only shape (adapt the tab index after enumerating tabs):

```applescript
tell application "Safari"
  get {URL of every tab of every window, name of every tab of every window}
end tell
```

For page readback, use a bounded DOM projection such as `document.title`, `location.href`, and a truncated `document.body.innerText`; redact business identifiers before reporting.

## Verification closeout

When opening a temporary authenticated route in Safari, use a new tab, verify the protected component and empty/data state without mutations, then close only the temporary tab. Preserve the user's existing tab and page. Report the exact browser instance and origin in the final evidence.

## Boundary

Desktop UI evidence is not API evidence; API health is not authenticated component rendering; database schema presence is not UI route success. Keep the three claims separate.
