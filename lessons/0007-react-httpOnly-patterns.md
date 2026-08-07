# React + HttpOnly Cookies

Lesson 7 — Complete auth patterns for React applications

---

This is the capstone lesson that ties everything together. You've learned what cookies are, how security attributes work, and why HttpOnly matters. Now we'll see how React applications actually implement authentication using HttpOnly cookies — and why the patterns are simpler than you think.

## The Fundamental Insight

Here is the single most important thing to understand about React and HttpOnly cookies:

> **HttpOnly cookies are INVISIBLE to React — and that's the whole point.**
> React never needs to "store" the auth token. React never needs to "read" the auth token. The browser handles everything automatically. This is a FEATURE, not a bug — it's what makes them secure.

When you use localStorage to store a JWT, your JavaScript code must:

1. Receive the token from the server response
2. Parse it and store it in localStorage
3. Read it back on every request
4. Attach it as an Authorization header
5. Handle refresh, expiry, and rotation manually

When you use HttpOnly cookies, your React code does **none of that**. The server sets a cookie, the browser sends it back automatically, and React doesn't even know it exists. You just make API calls and check if the server says you're logged in.

> **Mental model:** Think of it like a bouncer at a club. With localStorage, you carry your own ID card and show it at the door. With HttpOnly cookies, the bouncer gives you a wristband that only the bouncer can verify — you never see or touch it yourself.

## Architecture: How It All Fits Together

```
React App                         Browser                    API Server
(JavaScript)                    (Cookie Jar)               (Sets & validates)
no token access              HttpOnly: accessible         Res.cookie() /
withCredentials: true           ONLY here                  req.cookies

      │──HTTP──>                  │                          │
      │                           │──auto──>                 │
      │                           │<──Set-Cookie──           │
      │                           │                          │

Flow:
1. React calls api.post('/auth/login', { email, password })
2. Server responds: Set-Cookie: access_token=eyJhbG...; HttpOnly; Secure; SameSite=Lax
3. Browser stores cookie in cookie jar (invisible to React)
4. Next request: Browser auto-attaches cookie → Server validates → Authenticated!
5. React never reads, stores, or manages the token — it's completely hands-off
```

The key insight: **React only talks to the server via HTTP**. The browser's cookie jar sits in between, automatically attaching the HttpOnly cookie to every request. React never sees the token — it doesn't need to.

## Pattern 1: Simple Login/Logout

The foundation of any auth system. Notice how little React code is involved — the server does the heavy lifting, and the browser handles storage.

### The API Client

First, configure your HTTP client to send cookies with every request. This is the single most important setting in the entire auth system.

```js
// api.js — configured axios instance
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true  // CRITICAL: sends cookies
});

export default api;
```

> **Without `withCredentials: true`, cookies are never sent.** This is the #1 mistake developers make. If your API calls work in Postman but not in the browser, this is almost certainly why.

For fetch API instead of axios:

```js
// Using fetch instead of axios
const res = await fetch('/api/data', {
  credentials: 'include'  // CRITICAL: sends cookies
});
```

### Login Page

```jsx
// LoginPage.jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import api from './api';

export function LoginPage() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await api.post('/auth/login', { email, password });
      // HttpOnly cookie is now set by the server
      // React doesn't see it, but the browser stores it
      navigate('/dashboard');
    } catch (err) {
      setError('Invalid credentials');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email}
        onChange={e => setEmail(e.target.value)} />
      <input type="password" value={password}
        onChange={e => setPassword(e.target.value)} />
      {error && <p className="error">{error}</p>}
      <button type="submit">Sign In</button>
    </form>
  );
}
```

### Logout Button

```jsx
// LogoutButton.jsx
import { useNavigate } from 'react-router-dom';
import api from './api';

export function LogoutButton() {
  const navigate = useNavigate();

  const handleLogout = async () => {
    await api.post('/auth/logout');
    // Server clears the HttpOnly cookie
    navigate('/login');
  };

  return <button onClick={handleLogout}>Logout</button>;
}
```

> **No token cleanup needed.** Notice there's no `localStorage.removeItem()` call. No state to clear. No token to revoke in client storage. The server simply clears the cookie, and the browser stops sending it. That's it.

## Pattern 2: Checking Auth Status

Since you can't read the HttpOnly cookie directly, you ask the server: "Am I logged in?" This is done via a simple API endpoint that returns the current user's info if the cookie is valid.

### Custom Hook: useAuth

```js
// useAuth.js — custom hook
import { useState, useEffect } from 'react';
import api from './api';

export function useAuth() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    api.get('/auth/me')
      .then(res => setUser(res.data.user))
      .catch(() => setUser(null))
      .finally(() => setLoading(false));
  }, []);

  return { user, loading, isAuthenticated: !!user };
}
```

### Using It in App

```jsx
// App.jsx
import { useAuth } from './useAuth';
import { LoginPage } from './LoginPage';
import { Dashboard } from './Dashboard';
import { Spinner } from './Spinner';

function App() {
  const { user, loading } = useAuth();

  if (loading) return <Spinner />;
  if (!user) return <LoginPage />;
  return <Dashboard user={user} />;
}
```

> **Why call `/auth/me` on every page load?** Because the server is the source of truth. The cookie is just a key — the server decides if it's valid, if it's expired, if the user has been banned. Checking with the server on load is the correct pattern, not a limitation.

## Pattern 3: Token Refresh

Access tokens are short-lived (15 minutes). Refresh tokens are longer-lived (7 days). When the access token expires, you need to silently get a new one without logging the user out. With HttpOnly cookies, the server handles both tokens — React just retries the failed request.

### Axios Interceptors for Auto-Refresh

```js
// api.js — with interceptors for token refresh
import axios from 'axios';

const api = axios.create({
  baseURL: '/api',
  withCredentials: true
});

// Track if we're already refreshing to avoid loops
let isRefreshing = false;
let failedQueue = [];

const processQueue = (error) => {
  failedQueue.forEach(prom => {
    if (error) prom.reject(error);
    else prom.resolve();
  });
  failedQueue = [];
};

api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      if (isRefreshing) {
        // Queue this request until refresh completes
        return new Promise((resolve, reject) => {
          failedQueue.push({ resolve, reject });
        }).then(() => api(originalRequest));
      }

      originalRequest._retry = true;
      isRefreshing = true;

      try {
        await api.post('/auth/refresh');
        // Server issued new access token cookie
        processQueue(null);
        return api(originalRequest); // retry original request
      } catch {
        // Refresh failed — redirect to login
        processQueue(error);
        window.location.href = '/login';
      } finally {
        isRefreshing = false;
      }
    }
    return Promise.reject(error);
  }
);

export default api;
```

> **The user never sees the refresh.** When the access token expires, the interceptor catches the 401, silently refreshes the token via a cookie-only endpoint, and retries the original request. From the user's perspective, everything just works.

### What Happens Server-Side During Refresh

```js
// Server-side refresh endpoint
app.post('/auth/refresh', (req, res) => {
  const refreshToken = req.cookies.refresh_token;

  if (!refreshToken) return res.status(401).json({ error: 'No refresh token' });

  const user = verifyRefreshToken(refreshToken);
  if (!user) return res.status(401).json({ error: 'Invalid refresh token' });

  // Issue new access token (short-lived)
  const newAccessToken = generateAccessToken(user);
  res.cookie('access_token', newAccessToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: 900000,  // 15 minutes
    path: '/'
  });

  res.json({ ok: true });
});
```

## Pattern 4: CSRF Protection with Double Submit

HttpOnly cookies are automatically sent with requests — which means they're vulnerable to CSRF (Cross-Site Request Forgery). An attacker's site could trigger requests to your API, and the browser would happily attach the cookie. The defense? A CSRF token.

### How Double Submit Works

The server sets *two* cookies:

1. **HttpOnly cookie** — contains the JWT (for authentication)
2. **Regular cookie** — contains a CSRF token (accessible to JavaScript)

React reads the CSRF cookie and sends it as a header on state-changing requests. An attacker can't read either cookie (cross-origin), so they can't forge the CSRF header.

```js
// Helper to read the CSRF cookie
function getCsrfToken() {
  return document.cookie
    .split('; ')
    .find(row => row.startsWith('csrf_token='))
    ?.split('=')[1];
}

// Include in state-changing requests
await api.post('/api/update', data, {
  headers: { 'X-CSRF-Token': getCsrfToken() }
});
```

### Server-Side CSRF Setup

```js
// Server sets both cookies on login
app.post('/auth/login', (req, res) => {
  const user = authenticate(req.body);
  const token = generateJWT(user);
  const csrfToken = generateCsrfToken();

  // Auth cookie — HttpOnly, can't be read by JS
  res.cookie('access_token', token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: 900000,
    path: '/'
  });

  // CSRF cookie — NOT HttpOnly, readable by JS
  res.cookie('csrf_token', csrfToken, {
    httpOnly: false,   // React needs to read this
    secure: true,
    sameSite: 'strict',
    maxAge: 900000,
    path: '/'
  });

  res.json({ user: { id: user.id, name: user.name } });
});

// Middleware to validate CSRF on POST/PUT/DELETE
function csrfProtection(req, res, next) {
  if (['POST', 'PUT', 'DELETE', 'PATCH'].includes(req.method)) {
    const cookieToken = req.cookies.csrf_token;
    const headerToken = req.headers['x-csrf-token'];

    if (!cookieToken || !headerToken || cookieToken !== headerToken) {
      return res.status(403).json({ error: 'CSRF token mismatch' });
    }
  }
  next();
}
```

> **SameSite=Lax is your first line of defense.** If you set `SameSite=Lax` on your auth cookie, CSRF is mostly prevented already. The double-submit pattern is an additional layer for extra security.

## Server-Side Setup (Node/Express)

Here's a complete Express.js setup that sets and clears HttpOnly cookies.

```js
// Server setting HttpOnly cookie on login
app.post('/auth/login', (req, res) => {
  const user = authenticate(req.body);
  const token = generateJWT(user);

  res.cookie('access_token', token, {
    httpOnly: true,     // JS can't access it
    secure: true,       // HTTPS only
    sameSite: 'lax',    // CSRF protection
    maxAge: 900000,     // 15 minutes
    path: '/'
  });

  // Return user info (not the token!)
  res.json({ user: { id: user.id, name: user.name } });
});

// Server clearing cookie on logout
app.post('/auth/logout', (req, res) => {
  res.clearCookie('access_token', {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/'
  });
  res.json({ message: 'Logged out' });
});

// Server checking auth status
app.get('/auth/me', (req, res) => {
  const token = req.cookies.access_token;
  if (!token) return res.status(401).json({ error: 'Not authenticated' });

  try {
    const user = verifyJWT(token);
    res.json({ user });
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
});
```

> **`res.json({ user })` — not `res.json({ user, token })`** — Never send the JWT back in the response body. The token lives in the HttpOnly cookie only. Sending it in the response body would expose it to JavaScript, defeating the entire purpose.

## Common Mistakes in React

1. **Forgetting `credentials: 'include'`** — `fetch('/api/data')` won't send cookies. You need `fetch('/api/data', { credentials: 'include' })` or `axios.create({ withCredentials: true })`.

2. **Trying to read HttpOnly cookies in JS** — `document.cookie` will never show HttpOnly cookies. If you find yourself reading a JWT from JavaScript, you've already lost the security benefit.

3. **Storing JWT in localStorage "just in case"** — This defeats the purpose. If you store the token in localStorage as a backup, you're exposed to XSS just like before. The HttpOnly cookie IS your storage.

4. **Not handling 401 responses** — Without an interceptor to catch 401s and refresh the token, your users will get logged out every time the access token expires (15 minutes). Implement the refresh pattern from Pattern 3.

5. **Using `*` in CORS Allow-Origin** — When using credentials (cookies), the server cannot return `Access-Control-Allow-Origin: *`. It must return a specific origin.

## Check Yourself

1. **Why does React not need to store or read the auth token when using HttpOnly cookies?**
   - React stores it in a component state automatically | **The browser handles the cookie automatically — React never sees it** | The token is embedded in the HTML page source | React reads it from the DOM on every request
   - Answer: The browser handles everything — React never sees the token, which is the whole point of HttpOnly.

2. **What happens when a user's access token expires and they make an API request?**
   - The server crashes and returns a 500 error | The browser deletes all cookies automatically | **The server returns 401, the interceptor refreshes the token, and retries** | React detects the expiry and shows a login page
   - Answer: The server returns 401, an interceptor refreshes the token silently, and retries — the user never notices.

3. **Why can't you use `Access-Control-Allow-Origin: *` with HttpOnly cookies?**
   - The wildcard blocks all cookies for performance reasons | **Browsers refuse to send credentials when the origin is a wildcard** | CORS and cookies are completely unrelated | Only HTTPS supports wildcard CORS
   - Answer: Browsers refuse to include credentials (cookies) when the CORS origin is a wildcard, for security reasons.

## Key Takeaways

- HttpOnly cookies are invisible to JavaScript — this is a **feature**, not a limitation.
- React never stores, reads, or manages the auth token. The browser handles it.
- The only critical setting is `withCredentials: true` (axios) or `credentials: 'include'` (fetch).
- Use `/auth/me` to check login status — the server is the source of truth.
- Implement token refresh with axios interceptors for seamless UX.
- Never send the JWT in the response body — it belongs in the HttpOnly cookie only.
- CSRF protection via SameSite cookies or double-submit pattern is essential.
- This is the final lesson — you now have the complete picture of how cookies work on the web.

---

**Primary sources:**
[MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — the definitive reference for cookies.
[OWASP: Session Management](https://owasp.org/www-community/attacks/Session_hijacking_attack) — session management best practices.

[← Previous: Cookie Debugging](0006-cookie-debugging.md) | [Next: Best Practices →](0008-best-practices.md)
