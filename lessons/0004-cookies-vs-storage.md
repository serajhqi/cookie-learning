# Cookies vs localStorage vs sessionStorage

Lesson 4 — Choosing the right storage mechanism

---

## Comparison Table

The browser gives you several ways to store data. Each has different trade-offs around size, lifetime, scope, and server visibility.

| Feature | Cookie | localStorage | sessionStorage |
|---------|--------|-------------|----------------|
| **Sent to server** | Yes (every request) | No | No |
| **Size limit** | ~4KB | ~5–10MB | ~5–10MB |
| **Expiry** | Configurable | Never (until explicitly deleted) | On tab close |
| **Scope** | Per domain + path | Per origin | Per origin + tab |
| **Accessible from JS** | Yes (unless HttpOnly) | Yes | Yes |
| **Shared across tabs** | Yes | Yes | No |
| **API complexity** | String-based (document.cookie) | Simple key-value | Simple key-value |

> **Key insight:** The fundamental difference: cookies are sent to the server automatically, while localStorage and sessionStorage stay entirely in the browser. This makes cookies unique for authentication but wasteful for storing non-server data.

## localStorage

`localStorage` is the Web Storage API's persistent store. It gives you a simple key-value interface where *all values are strings*.

### Characteristics

- Key-value pairs, strings only (must serialize/deserialize objects with `JSON.stringify` / `JSON.parse`)
- Persists until explicitly deleted — no automatic expiry
- Shared across all tabs and windows of the same origin
- Never sent to the server
- ~5–10MB storage limit (varies by browser)

### API

```js
// Store a value
localStorage.setItem('theme', 'dark');

// Retrieve it
const theme = localStorage.getItem('theme'); // "dark"

// Remove a key
localStorage.removeItem('theme');

// Clear everything
localStorage.clear();

// Store objects (must serialize)
localStorage.setItem('user', JSON.stringify({ name: 'Alice', role: 'admin' }));
const user = JSON.parse(localStorage.getItem('user'));
```

### Use Cases

- User preferences (theme, language, layout)
- Cached data that doesn't change often
- Non-sensitive UI state that should survive page reloads
- Feature flags or A/B test assignments

> **Never store sensitive data in localStorage.** It's accessible to any JavaScript running on the page, making it vulnerable to XSS attacks. Auth tokens should always go in HttpOnly cookies instead.

## sessionStorage

`sessionStorage` has the exact same API as localStorage, but with a shorter lifetime and narrower scope.

### Characteristics

- Same key-value API as localStorage
- Cleared when the tab or browser is closed
- **Not shared across tabs** — each tab has its own storage
- Data from `window.open` is copied to the new tab's sessionStorage

### API

```js
// Identical API to localStorage
sessionStorage.setItem('formStep', '2');
const step = sessionStorage.getItem('formStep'); // "2"
sessionStorage.removeItem('formStep');
```

### Use Cases

- Multi-step form data that shouldn't persist after closing the tab
- Single-tab workflows (e.g., a checkout wizard)
- Temporary state that's too complex for a URL parameter
- Preventing duplicate form submissions (store a "submitted" flag)

## IndexedDB (Brief)

IndexedDB is the browser's built-in database. It handles structured data, large volumes (hundreds of MB or more), and supports indexes for fast queries.

### When to Consider IndexedDB

- You need to store more than a few MB of data
- Data is structured (objects with properties you want to query)
- You need to work offline (Progressive Web Apps)
- You need to cache API responses or large datasets

### Trade-offs

- Async API — more complex than localStorage's synchronous calls
- No simple `.setItem()` — requires opening a database, creating object stores, and using transactions
- Overkill for simple key-value needs

> **Rule of thumb:** Start with localStorage. Move to IndexedDB only when you hit its limits — large datasets, complex queries, or offline requirements.

## When to Use Which — Decision Guide

```
Need to store data?
       │
       ├── Server needs it? ──YES──> Cookie
       │
       ├── Auth token? ──YES──> HttpOnly Cookie (never localStorage!)
       │
       ├── Persists across tabs? ──YES──> localStorage
       │
       ├── Large dataset? ──YES──> IndexedDB
       │
       └── No to all ──> sessionStorage
```

### Quick Reference

- **Need data on the server?** → Cookie
- **Auth token?** → HttpOnly cookie (NEVER localStorage)
- **User preference that persists?** → localStorage
- **Form wizard data?** → sessionStorage
- **Large offline cache?** → IndexedDB

## React Patterns

In React, cookies and Web Storage serve different roles. Cookies are managed by the browser at the HTTP level — React doesn't create them. But localStorage and sessionStorage pair naturally with React state.

### Theme Persistence with localStorage

A common pattern: use `useState` for the current value, and `useEffect` to sync with localStorage.

```jsx
import { useState, useEffect } from 'react';

function ThemeToggle() {
  const [theme, setTheme] = useState(() => {
    return localStorage.getItem('theme') || 'light';
  });

  useEffect(() => {
    localStorage.setItem('theme', theme);
    document.documentElement.setAttribute('data-theme', theme);
  }, [theme]);

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current: {theme}
    </button>
  );
}
```

> **How it works:** The lazy initializer in `useState(() => ...)` reads localStorage once on mount. Every time `theme` changes, the `useEffect` writes it back. This gives you reactive state *and* persistence.

### Cookies Are Invisible to React State

Cookies don't participate in React's rendering cycle. They're set by HTTP headers or `document.cookie`, and the browser attaches them to requests automatically. You don't need — and shouldn't use — React state to manage cookies.

```js
// This is NOT how you manage auth cookies.
// The server sets the cookie via Set-Cookie header.
// React doesn't need to know about it.

// ❌ Don't do this
const [token, setToken] = useState(document.cookie);

// ✅ Do this — let the browser handle cookies
// The browser sends the cookie automatically with fetch/axios
```

### Custom Hook for Web Storage

```jsx
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored !== null ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Usage
const [settings, setSettings] = useLocalStorage('settings', {
  fontSize: 16,
  notifications: true,
});
```

## Check Yourself

1. **You need to store a user's JWT auth token. Which mechanism should you use?**
   - localStorage — it's persistent and easy to access | **HttpOnly cookie — inaccessible to JavaScript, protected from XSS** | sessionStorage — it clears when the tab closes | IndexedDB — it has the most storage space
   - Answer: HttpOnly cookies are inaccessible to JavaScript, making them the safe choice for auth tokens.

2. **A user sets their language preference in Tab A. They open Tab B on the same site. Which storage shows the same preference?**
   - **localStorage — shared across all tabs of the same origin** | sessionStorage — it's isolated per tab | Neither — both are tab-scoped | IndexedDB — it's the only cross-tab storage
   - Answer: localStorage is shared across all tabs of the same origin.

3. **You're building a multi-step checkout form. The user should NOT be able to resume if they close the tab. Which storage?**
   - localStorage — it persists forever | Cookie — it can be configured to expire | **sessionStorage — it's cleared when the tab closes** | None — use URL parameters instead
   - Answer: sessionStorage is cleared when the tab closes, making it perfect for temporary single-session data.

## Key Takeaways

- Cookies are sent to the server on every request — localStorage and sessionStorage are browser-only.
- localStorage persists forever; sessionStorage dies when the tab closes.
- localStorage is shared across tabs; sessionStorage is per-tab.
- Never store auth tokens in localStorage — use HttpOnly cookies.
- In React, use `useState` + `useEffect` to sync localStorage with component state.
- For large structured data, reach for IndexedDB instead of Web Storage.

---

**Primary source:** [MDN Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) — the definitive reference for localStorage and sessionStorage.

[← Previous: Security Attributes](0003-cookie-security-attributes.md) | [Next: Tokens & Cookies →](0005-tokens-and-cookies.md)
