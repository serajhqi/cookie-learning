# Cookie Debugging

Lesson 6 — DevTools, common pitfalls, and troubleshooting

---

## Chrome DevTools — Application Tab

The **Application** tab is your primary view into the browser's cookie storage. It shows every cookie stored for the current domain.

### How to open it

1. Open DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`).
2. Click the **Application** tab.
3. In the left panel, expand **Storage** → **Cookies**.
4. Click on your domain to see its cookies.

You'll see a table with these columns:

| Column | What It Shows |
|--------|---------------|
| `Name` | Cookie name |
| `Value` | Cookie value |
| `Domain` | Which domain the cookie belongs to |
| `Path` | URL path prefix for the cookie |
| `Expires` | When the cookie expires (or "Session" if it's a session cookie) |
| `Size` | Size in bytes |
| `HttpOnly` | ✓ if the cookie is inaccessible to JavaScript |
| `Secure` | ✓ if the cookie only sends over HTTPS |
| `SameSite` | Strict, Lax, or None |

> **Pro tip:** You can double-click any cookie in the Application tab to **edit** its value, domain, path, or attributes. You can also right-click to **delete** individual cookies, or click the 🚫 icon to clear all cookies for a domain.

## Chrome DevTools — Network Tab

The **Network** tab shows you exactly what headers are being sent and received. This is where you confirm whether cookies are actually traveling over the wire.

### What to look for

- **Request Headers** → Look for `Cookie: session_id=abc123; theme=blue`. This is what the browser sends.
- **Response Headers** → Look for `Set-Cookie: new_cookie=value; ...`. This is what the server sets.

### Steps

1. Open the Network tab and reload the page.
2. Click on a request (e.g. your API call or page load).
3. Expand **Headers** on the right panel.
4. Scroll down to **Request Headers** to find `Cookie`.
5. Scroll down to **Response Headers** to find `Set-Cookie`.

> **Watch out:** The Network tab only shows headers for requests made *while the tab is open*. If you open DevTools after the page has already loaded, you'll miss the initial request. Always open DevTools first, then reload.

## Firefox DevTools — Storage Inspector

Firefox has a similar tool under the **Storage** tab. It works the same way as Chrome's Application tab:

1. Open DevTools (`F12`).
2. Click the **Storage** tab.
3. Expand **Cookies** and click on your domain.
4. See the same columns: Name, Value, Domain, Path, Expires, etc.

Firefox's Network tab also lets you inspect Cookie and Set-Cookie headers, just like Chrome.

## Common Pitfalls

### 1. Cookie Not Being Sent

If your request arrives at the server without cookies, check these:

- **SameSite attribute:** If the cookie is `SameSite=Strict` or `SameSite=Lax`, it won't be sent on cross-site requests (e.g. from `app.example.com` to `api.example.com` if they're treated as different sites).
- **Path mismatch:** A cookie set with `Path=/api` won't be sent to `/web/dashboard`.
- **Domain mismatch:** A cookie set on `.example.com` won't be sent to `other-domain.com`.
- **Secure flag on HTTP localhost:** A cookie with `Secure` only sends over HTTPS. On `http://localhost`, it won't be sent. Some browsers make exceptions for localhost, but not all.

### 2. Cookie Not Being Set

If you expect a cookie but don't see it:

- Open the **Network tab** and check the response headers for `Set-Cookie`. Is the server actually sending it?
- **HttpOnly flag:** An HttpOnly cookie won't appear in `document.cookie` — but it *will* appear in the Application tab. Don't use `document.cookie` to check if a cookie exists.
- **SameSite=None requires Secure:** If the server sends `SameSite=None` without `Secure`, the browser rejects the cookie entirely.
- **Domain restrictions:** The cookie's Domain must match the current page's domain (or be a parent domain).

### 3. Cookie Disappearing

If a cookie was there and now it's gone:

- **Session cookie:** If no `Max-Age` or `Expires` was set, the cookie is deleted when the browser closes.
- **Max-Age too short:** A cookie with `Max-Age=60` expires after 1 minute.
- **Server setting past Expires:** Some servers accidentally send `Set-Cookie` with an `Expires` date in the past, which immediately expires the cookie.

### 4. CORS and Cookies

When your frontend at `app.example.com` makes a cross-origin request to `api.example.com`, cookies require extra setup on **both sides**:

- **Client:** Use `credentials: 'include'` (fetch) or `withCredentials: true` (axios) to tell the browser to send cookies cross-origin.
- **Server:** Must respond with `Access-Control-Allow-Credentials: true`.
- **Server:** Cannot use `Access-Control-Allow-Origin: *` with credentials. The origin must be explicit (e.g. `https://app.example.com`).

> **CORS is the #1 cookie blocker.** Most "cookies aren't working" issues in single-page apps come down to missing `credentials: 'include'` on the client or missing `Access-Control-Allow-Credentials: true` on the server. Always check both sides.

## React-Specific Debugging Tips

- **Network tab is your best friend.** It tells you whether cookies are actually being sent and received. If you don't see a Cookie header in the request, no cookie is being sent.
- `console.log(document.cookie)` **won't show HttpOnly cookies** — that's by design! HttpOnly cookies are invisible to JavaScript. Use the Application tab instead.
- **Check Response Headers** in the Network tab for `Set-Cookie` in the login response. If the server isn't sending it, no cookie gets stored.
- Verify `credentials: 'include'` is in **all** fetch/axios calls, not just the login call. The browser only sends cookies if this option is present.
- **Common mistake:** Forgetting to set `withCredentials: true` in axios defaults. Setting it on one call but not others causes intermittent cookie issues.

## React + Axios Cookie Setup

Here's the correct way to configure axios and fetch for cookie-based authentication:

```js
// Axios instance with cookies
const api = axios.create({
  baseURL: '/api',
  withCredentials: true  // sends HttpOnly cookies
});

// For individual requests
axios.get('/api/data', { withCredentials: true });

// Or for fetch
fetch('/api/data', { credentials: 'include' });

// React Native doesn't support cookies the same way
// — use token-based auth instead
```

> **Why this matters:** Without `withCredentials: true` (axios) or `credentials: 'include'` (fetch), the browser silently omits cookies from cross-origin requests. The request succeeds, but the server never receives your session cookie — so it treats you as unauthenticated.

## Debugging Checklist

When cookies aren't working, walk through this checklist:

```
Is the cookie in the Network tab response headers?
         │                    │
        YES                  NO
         │                    │
    Server is setting it    Server issue
    Check browser rules     Fix the Set-Cookie header
    below
         │
         ▼
┌─ Check these browser-side rules: ─────────────────┐
│ ☐ SameSite matches the request type?              │
│ ☐ Path matches the request URL?                   │
│ ☐ Domain matches the current page?                │
│ ☐ Secure flag matches HTTP vs HTTPS?              │
│ ☐ Cookie hasn't expired?                          │
└───────────────────────────────────────────────────┘
         │
         ▼
┌─ Check these CORS rules (cross-origin only): ─────┐
│ ☐ Client has credentials: 'include'?              │
│ ☐ Server has Access-Control-Allow-Credentials:     │
│    true?                                           │
│ ☐ Server doesn't use Allow-Origin: *?             │
└───────────────────────────────────────────────────┘
```

## Check Yourself

1. **You log in, but the browser doesn't send the session cookie on subsequent requests. You check the Network tab and the cookie *is* in the response Set-Cookie header. What's the most likely cause?**
   - The server is down | The cookie name is wrong | **SameSite, Path, Domain, or Secure is blocking the cookie from being sent** | The cookie is too large
   - Answer: SameSite, Path, Domain, or Secure rules can block the browser from sending a cookie even when the server sets it correctly.

2. **You run `console.log(document.cookie)` and see nothing, but the Application tab shows the cookie is there. Why?**
   - **The cookie is HttpOnly — it's invisible to JavaScript by design** | The cookie hasn't loaded yet | document.cookie is broken in your browser | The cookie is a session cookie
   - Answer: HttpOnly cookies are invisible to `document.cookie` — that's the whole point of the HttpOnly flag (XSS protection).

3. **Your React app calls a cross-origin API. Cookies aren't being sent. You check the axios config and see `withCredentials: true`. What else should you check on the server?**
   - The API uses GET instead of POST | The server's Content-Type header | **The server has Access-Control-Allow-Credentials: true and doesn't use Allow-Origin: \*** | The server's port number
   - Answer: The server must respond with `Access-Control-Allow-Credentials: true` and cannot use a wildcard origin when credentials are involved.

## Key Takeaways

- The **Application tab** (Chrome) / **Storage tab** (Firefox) is where you inspect stored cookies and their attributes.
- The **Network tab** shows you the raw Cookie and Set-Cookie headers — use it to confirm what's actually being sent.
- `document.cookie` can't see HttpOnly cookies. Use the Application tab instead.
- Most cookie issues fall into four categories: not sent (SameSite/Path/Domain/Secure), not set (server-side), disappearing (expiry), or CORS blocking.
- For React apps, `withCredentials: true` (axios) or `credentials: 'include'` (fetch) must be set on **every** cross-origin request.
- When debugging, always start with the Network tab and work outward from there.

---

**Primary source:** [MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — the definitive reference for everything covered here.

[← Previous: Tokens & Cookies](0005-tokens-and-cookies.md) | [Next: React + HttpOnly →](0007-react-httpOnly-patterns.md)
