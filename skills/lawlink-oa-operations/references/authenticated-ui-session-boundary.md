# Authenticated UI Session Boundary

## Purpose

Use this reference when a user reports that LawLink is already logged in but the active browser/API tool still reaches the login page.

## Evidence sequence

1. Navigate directly to the protected route, such as `/matters` or `/matters/<id>`.
2. Read back the final URL and page title/snapshot.
3. Treat `/login?callbackUrl=...` as `AUTH_SESSION_UNAVAILABLE` for the active context.
4. Do not infer authenticated rendering from `/api/health`, `/login` HTTP 200, database rows, or a historical UI receipt.
5. Only promote UI verification after the same browser context returns the protected page and the target business component/content is read back.

## Credential boundary

Never type, echo, copy, or persist a user-supplied password or token. A login in Safari, a separate browser profile, or a separate automation context is not evidence that the current context is authenticated. Ask the user to authenticate in the active context or provide a non-secret authenticated handoff; do not work around the boundary with credentials in shell commands, browser fields, headers, screenshots, logs, or memory.

## Closeout labels

- `PASS_AUTHENTICATED_UI_READBACK`: protected route rendered in the same context and business content was verified.
- `NOT_RUN_NO_REUSABLE_AUTH_SESSION`: route redirected to login; no protected-page claim.
- `RUNTIME_HEALTH_ONLY`: health/HTTP/DB checks passed but UI authentication was not verified.
