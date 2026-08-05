# Mission: HTTP Cookies & Browser Storage

## Why

To become a well-rounded web developer who can confidently handle authentication, session management, and client-side storage in any web application. Understanding how cookies, localStorage, sessionStorage, and tokens work — and when to use which — is foundational to building secure, performant web apps.

## Success looks like

- Can explain the full lifecycle of a cookie: server creates it via `Set-Cookie`, browser stores it, browser sends it back via `Cookie` header
- Can choose the right storage mechanism (cookie vs localStorage vs sessionStorage vs IndexedDB) for a given use case
- Can set and read cookies using both HTTP headers and JavaScript (`document.cookie`)
- Understands security attributes: `HttpOnly`, `Secure`, `SameSite`, `Path`, `Domain`
- Understands where tokens (JWT) fit in the authentication picture and why `HttpOnly` cookies are preferred over localStorage for storing them
- Can debug cookie-related issues using browser DevTools

## Constraints

- Focus on practical understanding, not RFC spec memorization
- Lessons should be completable in 5-10 minutes each
- Build up from fundamentals to advanced security topics

## Out of scope

- Deep dive into OAuth 2.0 flows (separate topic)
- Server-side session store implementations (Redis, etc.)
- GDPR/cookie consent banner implementation
