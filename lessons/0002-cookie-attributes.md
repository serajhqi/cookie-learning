# Cookie Attributes

Lesson 2 — Controlling when, where, and how long cookies live

---

## Domain

The `Domain` attribute controls **which domains** receive the cookie. Without it, the cookie is only sent to the exact host that set it.

### How it works

- **If omitted:** the cookie only goes to the exact host that set it.
- **If set to `example.com`:** both `example.com` and *all subdomains* (`www.example.com`, `api.example.com`, etc.) receive the cookie.
- **Server restriction:** a server can only set `Domain` to its own domain or a parent — not arbitrary third-party domains.

Example:

```
Set-Cookie: session=abc; Domain=example.com
```

This cookie will be sent with every request to `example.com`, `www.example.com`, `shop.example.com`, and so on.

> **Key insight:** If a server on `shop.example.com` sets a cookie *without* the Domain attribute, the cookie only applies to `shop.example.com` — not to `example.com` or other subdomains.

## Path

The `Path` attribute controls **which URLs under the domain** receive the cookie. It narrows the scope further than Domain.

### How it works

- **`Path=/`** (default) — matches every URL on the domain.
- **`Path=/admin`** — only requests to `/admin` and `/admin/*` include the cookie.
- Path matching is prefix-based: `/api` matches `/api`, `/api/users`, `/api/v2/data`.

Example:

```
Set-Cookie: token=xyz; Path=/api
```

This cookie is sent with requests to `/api`, `/api/users`, `/api/v2`, etc. — but *not* with requests to `/` or `/about`.

## Expires / Max-Age

These attributes control **how long a cookie lives**. Without either, the cookie is a *session cookie* and disappears when the browser closes.

### Session cookies

If neither `Expires` nor `Max-Age` is set, the browser treats the cookie as a **session cookie**. It's deleted when you close the browser.

### Permanent cookies

Set one of these to keep the cookie across browser restarts:

**`Expires`** — an absolute date and time:

```
Set-Cookie: remember=1; Expires=Thu, 31 Dec 2025 23:59:59 GMT
```

**`Max-Age`** — relative time in seconds (takes precedence over `Expires`):

```
Set-Cookie: remember=1; Max-Age=2592000
```

(That's 30 days: `2592000 = 30 × 24 × 60 × 60` seconds.)

### Deleting a cookie

To delete a cookie, set `Max-Age=0` or set `Expires` to a date in the past:

```
Set-Cookie: remember=1; Max-Age=0
Set-Cookie: remember=1; Expires=Thu, 01 Jan 1970 00:00:00 GMT
```

## Session vs Permanent Cookies

Understanding the lifecycle difference is critical for choosing the right approach.

```
Session Cookie
Created ───────────────────── Browser closes → Deleted
          Alive (session only)

Permanent Cookie
Created ───────────────────── Expires (date or Max-Age) → Deleted
     Survives browser restarts
     Still alive after restarts
```

> **Caveat:** Session cookies *may* survive a browser close if the browser has a "session restore" or "continue where you left off" feature. Don't rely on browser close as a guaranteed expiration mechanism for sensitive data.

## Check Yourself

1. **A server sets `Set-Cookie: user=alice; Domain=example.com`. Which requests will include this cookie?**
   - Only `example.com` | **Both `example.com` and all subdomains (e.g. `api.example.com`)** | All websites on the internet | Only `www.example.com`
   - Answer: `Domain=example.com` means the cookie is sent to `example.com` and all subdomains.

2. **What happens to a cookie that has no `Expires` or `Max-Age` attribute?**
   - It lives forever | It expires after 1 hour | **It is deleted when the browser closes (session cookie)** | It is sent only once and then deleted
   - Answer: Without `Expires` or `Max-Age`, it's a session cookie — deleted when the browser closes.

3. **A cookie is set with `Path=/api`. Which URL will NOT include this cookie?**
   - `/api/users` | **`/about`** | `/api/v2/data` | `/api`
   - Answer: `Path=/api` matches `/api` and sub-paths like `/api/users`, but not `/about`.

## Key Takeaways

- **Domain** controls which hostnames receive the cookie. Omit it for same-host only.
- **Path** controls which URLs under the domain receive the cookie. Use it to restrict scope.
- **Expires / Max-Age** control lifetime. No expiry = session cookie (deleted on browser close).
- `Max-Age` takes precedence over `Expires` when both are set.
- Set `Max-Age=0` or `Expires` to a past date to delete a cookie.
- Session cookies may survive browser close if the browser restores sessions — treat sensitive data with care.

---

**Primary source:** [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — the definitive reference for all cookie attributes.

[← Previous: What Cookies Are](0001-what-cookies-are.md) | [Next: Security Attributes →](0003-cookie-security-attributes.md)
