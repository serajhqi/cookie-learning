# Best Practices & Industry Standards

Lesson 8 — How the industry actually uses cookies

---

## 1. Session Authentication (Server-Side Sessions)

The most traditional authentication approach: the server stores session data and the cookie holds only an opaque session ID. The server looks up the session on every request.

### How it works

1. User logs in with credentials.
2. Server creates a session object (stored in Redis, a database, or in-memory).
3. Server sends a cookie containing only the session ID.
4. On each subsequent request, the server uses that ID to look up the session data.

### Session cookie attributes

```
Set-Cookie: sid=abc123def456; HttpOnly; Secure; SameSite=Lax; Path=/
```

### Critical practices

- **Regenerate session ID after login** — prevents session fixation attacks where an attacker pre-sets a session ID before the victim logs in.
- **Idle timeout (15–30 min)** — expire sessions that haven't been active. Essential for banking, healthcare, and admin panels.
- **Absolute timeout (24 hours)** — force re-authentication regardless of activity.
- **Destroy session on logout** — don't just clear the cookie; invalidate the session server-side.

> **Session stores:**
> - **Redis** — fast, supports TTL, production standard.
> - **PostgreSQL / MySQL** — durable, queryable, good for audit trails.
> - **In-memory** — fine for small apps / development, but lost on restart.

## 2. Token Authentication (JWT)

JWTs encode user data directly in the token. The server verifies the signature instead of looking up a session store. This is the dominant approach for SPAs and mobile backends.

### Two-token pattern (industry standard)

| Token | Lifetime | Cookie Attributes | Purpose |
|-------|----------|-------------------|---------|
| Access token | 5–15 min | `HttpOnly; Secure; SameSite=Lax` | Authenticates API requests |
| Refresh token | 7–30 days | `HttpOnly; Secure; SameSite=Strict; Path=/api/auth` | Obtains new access tokens |

### Rules the industry agrees on

- **Never store JWT in localStorage** — accessible to any JS on the page, vulnerable to XSS. This is industry consensus.
- **Token rotation on refresh** — issue a new refresh token each time one is used. Limits the window if a token is stolen.
- **Revocation strategy** — maintain a token blacklist (e.g., store revoked JTI claims in Redis) for logout. Stateless doesn't mean you can't revoke.

> **Common mistake:** Storing JWTs in `localStorage` or `sessionStorage` is the most common security mistake in SPAs. Any XSS vulnerability exposes the token. HttpOnly cookies eliminate this entire attack vector.

## 3. Cookie Security Checklist (Industry Standard)

| Attribute | Rule | Why |
|-----------|------|-----|
| `HttpOnly` | Always for auth tokens | Prevents JavaScript access (XSS defense) |
| `Secure` | Always | Cookie only sent over HTTPS |
| `SameSite` | `Lax` (default) or `Strict` | CSRF defense; `Strict` for sensitive ops |
| `Path` | `/` unless scoped | Limits which requests carry the cookie |
| `Max-Age` | Short for sessions (15–30 min) | Limits exposure if cookie is stolen |
| Value | Opaque ID, not user data | Never expose PII or secrets in cookies |
| `__Host-` prefix | Use when possible | Enforces Secure, Path=/, and host-only |

> **The `__Host-` prefix:** If a cookie name starts with `__Host-`, the browser enforces: must be `Secure`, must have `Path=/`, and cannot have a `Domain` attribute. This prevents subdomain-based attacks.
> Example: `Set-Cookie: __Host-session=abc123; Secure; HttpOnly; SameSite=Lax`

## 4. CSRF Protection

Cross-Site Request Forgery tricks a logged-in user's browser into making unwanted requests. An attacker embeds a form or image on their site that submits to your bank's API — the browser sends your cookies automatically, and the request appears legitimate.

### Defense layers

- **SameSite cookies (primary defense)** — `SameSite=Lax` prevents cookies from being sent on cross-site POST requests. `SameSite=Strict` blocks all cross-site cookie transmission.
- **Double-submit cookie pattern** — server sets a random value in a cookie AND requires it in a form field or header. An attacker can't read your cookies (due to SameSite or Same-Origin), so they can't submit the matching value.
- **CSRF tokens** — server generates a unique token per session, embeds it in forms. The server validates it on POST/PUT/DELETE. This is the traditional defense and still widely used.

> **GET requests must be safe.** HTTP spec says GET should never cause side effects. If `GET /api/delete-account` exists, you've got a CSRF vulnerability that no SameSite cookie can fix (browser follows image/link navigations without restrictions).

## 5. XSS Prevention

Cross-Site Scripting is when an attacker injects malicious JavaScript into your page. XSS can steal cookies, session tokens, and user data. HttpOnly cookies protect tokens from XSS, but the best defense is preventing XSS entirely.

### Defense layers

- **HttpOnly cookies** — even if XSS succeeds, the attacker can't read the auth cookie via `document.cookie`.
- **Content Security Policy (CSP)** — HTTP header that restricts which scripts, styles, and sources the browser will load. Blocks inline scripts and eval.
- **Input sanitization** — validate and escape all user input on the server side.
- **React's built-in protection** — React auto-escapes content in JSX. `{userInput}` renders as text, not HTML.
- **Avoid `dangerouslySetInnerHTML`** — this bypasses React's escaping. Only use it with content you fully control or have sanitized server-side.

> **Why `dangerouslySetInnerHTML` is dangerous:** It tells React to render raw HTML. If the HTML contains `<script>steal(document.cookie)</script>`, it executes. The name literally tells you it's dangerous — React added the warning on purpose.

## 6. CORS with Cookies

Cross-Origin Resource Sharing controls whether a site can make requests to a different domain. When cookies are involved, CORS becomes more restrictive.

### Server requirements

```js
// Express server
app.use(cors({
  origin: 'https://your-app.com',    // Must be exact — no '*'
  credentials: true                    // Allow cookies
}));

// Response headers:
// Access-Control-Allow-Origin: https://your-app.com
// Access-Control-Allow-Credentials: true
```

### Key rules

- `Access-Control-Allow-Credentials: true` must be set on the server.
- `Access-Control-Allow-Origin` **cannot be `*`** when credentials are allowed. You must specify the exact origin.
- On the client, use `credentials: 'include'` in fetch or `withCredentials: true` in axios.
- The browser sends cookies with cross-origin requests **only if** both sides approve it.

```js
// Client fetch
fetch('https://api.example.com/data', {
  credentials: 'include'
});

// Client axios
axios.get('https://api.example.com/data', {
  withCredentials: true
});
```

## 7. Performance Considerations

Cookies are attached to **every HTTP request** to matching domains. This includes images, scripts, CSS, and API calls. Poorly managed cookies add significant overhead.

- **Keep cookies small** — every byte in the cookie is transmitted with every request. A 4KB cookie on a page with 20 resources = 80KB of extra headers.
- **Use `Path` to scope** — a cookie with `Path=/api/auth` is only sent to `/api/auth/*` endpoints, not to static assets.
- **Don't store large data** — use localStorage, sessionStorage, or IndexedDB for anything beyond a few hundred bytes.
- **Mobile impact** — on slow connections, extra headers add latency to every request. Cookie overhead is real on 3G networks.

> **Rule of thumb:** If a cookie exceeds 1KB, reconsider what you're storing. Auth tokens and session IDs should be well under 500 bytes.

## 8. Third-Party Cookies

Third-party cookies are set by a domain different from the one in the address bar. They've been used for cross-site tracking, analytics, and embedded widgets. Browsers are phasing them out for privacy.

### Browser status

- **Safari** — blocked since 2017 (ITP)
- **Firefox** — blocked by default (ETP)
- **Chrome** — phased out starting 2024 (Privacy Sandbox)

### Alternatives

- **First-party cookies** — set cookies on your own domain instead of a third-party script's domain.
- **Partitioned cookies (CHIPS)** — cookies partitioned by top-level site. Use `Partitioned; Path=/` attribute.
- **Private State Tokens** — Chrome's replacement for anti-fraud checks without cookies.
- **Server-side analytics** — track events on your own server instead of sending data to third-party domains.

> **What this means for your apps:** Don't rely on third-party cookies for authentication or essential functionality. If you embed a payment widget or social login from another domain, that vendor needs to support first-party alternatives.

## 9. React-Specific Best Practices

Modern React SPAs with a separate backend follow these patterns:

- **Axios instance with `withCredentials: true`** — configure it once, not on every request.
- **401 interceptor** — catch 401 responses, silently attempt a token refresh, then retry the original request.
- **No tokens in React state that persists to localStorage** — use in-memory state or React context. Refresh on page load from the HttpOnly cookie.
- **React Router loaders/actions** — use them for auth checks instead of useEffect boilerplate. They run before rendering.
- **Cookie-based CSRF tokens in forms** — read the CSRF cookie and include it in form submissions or custom headers.

## Server Setup (Express)

A production-ready Express setup with session and JWT support:

```js
const express = require('express');
const cors = require('cors');
const crypto = require('crypto');

const app = express();

// CORS — must match your frontend origin exactly
app.use(cors({
  origin: 'https://your-app.com',
  credentials: true
}));

app.use(express.json());

// --- Session-based auth (for reference) ---
const sessions = new Map(); // Use Redis in production

app.post('/api/login', (req, res) => {
  const { email, password } = req.body;

  // Validate credentials...
  const user = authenticateUser(email, password);
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });

  // Regenerate session ID to prevent session fixation
  const sessionId = crypto.randomUUID();
  sessions.set(sessionId, {
    userId: user.id,
    createdAt: Date.now(),
    lastActivity: Date.now()
  });

  res.cookie('sid', sessionId, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 1800000  // 30 min
  });

  res.json({ user: { id: user.id, name: user.name } });
});

// --- JWT-based auth (production pattern) ---
const ACCESS_SECRET = process.env.ACCESS_SECRET;
const REFRESH_SECRET = process.env.REFRESH_SECRET;

app.post('/api/jwt/login', (req, res) => {
  const user = authenticateUser(req.body.email, req.body.password);
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });

  const accessToken = signJwt({ sub: user.id }, ACCESS_SECRET, '10m');
  const refreshToken = signJwt({ sub: user.id }, REFRESH_SECRET, '7d');

  res.cookie('access_token', accessToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 600000  // 10 min
  });

  res.cookie('refresh_token', refreshToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'strict',
    path: '/api/auth',  // Scoped — only sent to auth endpoints
    maxAge: 604800000   // 7 days
  });

  res.json({ user: { id: user.id, name: user.name } });
});

app.post('/api/auth/refresh', (req, res) => {
  const token = req.cookies.refresh_token;
  if (!token) return res.status(401).json({ error: 'No refresh token' });

  const payload = verifyJwt(token, REFRESH_SECRET);
  if (!payload) return res.status(401).json({ error: 'Invalid refresh token' });

  // Token rotation — issue new refresh token
  const newRefresh = signJwt({ sub: payload.sub }, REFRESH_SECRET, '7d');
  const newAccess = signJwt({ sub: payload.sub }, ACCESS_SECRET, '10m');

  res.cookie('refresh_token', newRefresh, {
    httpOnly: true,
    secure: true,
    sameSite: 'strict',
    path: '/api/auth',
    maxAge: 604800000
  });

  res.cookie('access_token', newAccess, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 600000
  });

  res.json({ ok: true });
});

app.post('/api/logout', (req, res) => {
  res.clearCookie('access_token', { path: '/' });
  res.clearCookie('refresh_token', { path: '/api/auth' });
  res.json({ ok: true });
});
```

## Client Setup (React + Axios)

```js
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,       // Send cookies with every request
  headers: { 'Content-Type': 'application/json' }
});

// 401 interceptor — silent refresh flow
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        await api.post('/api/auth/refresh');
        return api(originalRequest);   // Retry original request
      } catch {
        // Refresh failed — redirect to login
        window.location.href = '/login';
        return Promise.reject(error);
      }
    }

    return Promise.reject(error);
  }
);

// Usage in components
function Dashboard() {
  const [user, setUser] = React.useState(null);

  React.useEffect(() => {
    api.get('/api/me')
      .then(res => setUser(res.data.user))
      .catch(() => {/* 401 interceptor handles redirect */});
  }, []);

  // ... render with user data
}

// CSRF token helper (double-submit pattern)
function getCsrfToken() {
  const match = document.cookie.match(/csrf_token=([^;]+)/);
  return match ? match[1] : '';
}

// Use in state-changing requests
async function deleteItem(id) {
  await api.delete(`/api/items/${id}`, {
    headers: { 'X-CSRF-Token': getCsrfToken() }
  });
}
```

## Check Yourself

1. **An attacker manages to inject a script tag into your page via a comment field. Which of the following would NOT protect the user's auth token?**
   - HttpOnly cookie | Content Security Policy (CSP) | **Storing the token in localStorage** | React's auto-escaping of JSX
   - Answer: Storing tokens in localStorage exposes them to any XSS attack. HttpOnly cookies, CSP, and React's auto-escaping all help — but localStorage is a direct vulnerability.

2. **Your frontend is at `https://app.example.com` and your API is at `https://api.example.com`. You want to send cookies with cross-origin API requests. Which CORS configuration is correct?**
   - `Access-Control-Allow-Origin: *` + `Allow-Credentials: true` | **`Access-Control-Allow-Origin: https://app.example.com` + `Allow-Credentials: true`** | `Access-Control-Allow-Origin: https://app.example.com` + `Allow-Credentials: false` | `Access-Control-Allow-Origin: https://api.example.com` + `Allow-Credentials: true`
   - Answer: The origin must match the frontend exactly, and credentials must be allowed. A wildcard origin cannot be used with credentials.

3. **You implement a JWT auth flow with access and refresh tokens. Why should you rotate (re-issue) the refresh token each time it's used?**
   - To reduce the size of the token | **To limit the window of exposure if a refresh token is stolen** | Because refresh tokens expire after one use by the JWT spec | To prevent the user from logging out
   - Answer: Token rotation limits the damage window: a stolen refresh token only works until the next legitimate use, then it's invalid.

## Quick Reference

### Cookie Security Checklist

- ✅ `HttpOnly` on all auth cookies
- ✅ `Secure` on all cookies (even in staging)
- ✅ `SameSite=Lax` (minimum) or `SameSite=Strict` for sensitive ops
- ✅ `Path=/` unless scoped to a specific route
- ✅ Short `Max-Age` for session cookies (15–30 min)
- ✅ Opaque session IDs — never store PII or secrets in cookie values
- ✅ `__Host-` prefix for session cookies when possible
- ✅ Regenerate session ID after login
- ✅ Destroy sessions server-side on logout
- ✅ CSRF protection (SameSite + tokens for state-changing requests)
- ✅ CSP headers to prevent XSS
- ✅ Never store JWT in localStorage
- ✅ Rotate refresh tokens on each use
- ✅ Keep cookies under 1KB
- ✅ Use `Path` to limit which requests carry the cookie
- ✅ Plan for the end of third-party cookies

## Key Takeaways

- Session auth = server stores data, cookie holds ID. JWT = data in the token, server verifies signature.
- Never store JWT in `localStorage` — use HttpOnly cookies. This is industry consensus.
- Every auth cookie needs `HttpOnly`, `Secure`, and `SameSite`.
- CSRF is defended by SameSite cookies + CSRF tokens on state-changing requests.
- XSS is defended by CSP headers, input sanitization, and React's auto-escaping.
- CORS with cookies requires exact origin (no `*`) and `credentials: 'include'`.
- Keep cookies small — they travel with every request. Under 1KB is the target.
- Third-party cookies are dying — build with first-party alternatives.
- Rotate refresh tokens and regenerate session IDs after login.

---

**Primary sources:**
[OWASP: Cookie-Based Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Cookie-Based_Session_Management_Cheat_Sheet.html) ·
[OWASP: CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) ·
[OWASP: XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) ·
[MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

[← Previous: React + HttpOnly](0007-react-httpOnly-patterns.md)
