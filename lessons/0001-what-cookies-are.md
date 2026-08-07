# What Cookies Are

Lesson 1 — The foundation of state on the web

---

## The Problem: HTTP Is Stateless

Every HTTP request is independent. The server has no memory of who you are between requests. You click a link, the server sends a page, and then it forgets you entirely. This is by design — HTTP is a **stateless** protocol.

But web applications need state. A shopping cart needs to remember what you added. A login needs to persist across pages. A preference for dark mode needs to survive a page reload.

Cookies were invented in 1994 by Lou Montulli at Netscape to solve exactly this problem: *give the server a way to recognize a returning browser*.

## What Is a Cookie?

A cookie is a small piece of data (max ~4KB) that a **server sends to the browser**, and the **browser sends back** with every subsequent request to that server.

Think of it like a name tag. The server gives you a name tag the first time you visit. Every time you come back, you wear it, and the server reads it to remember who you are.

> **Key insight:** The server never "remembers" you directly. It gives the browser a token (the cookie value), and trusts the browser to send it back. The server then looks up what that token means.

## The Full Flow

```
Browser (Client)                    Server (Website)
      |                                  |
      |--- 1. GET /login --------------> |
      |                                  |
      | <-- 2. Set-Cookie: session=abc123 |
      |                                  |
      |  [Cookie Jar: session=abc123]    |
      |                                  |
      |--- 3. Cookie: session=abc123 --> |
      |                                  |
      | <-- 4. Hello, Alice! ----------  |
      |     (personalized page)          |

      The cookie makes the server "remember" you
```

Here's what happens step by step:

1. **Request:** Browser asks for a page (no cookie yet).
2. **Response:** Server sends the page *plus* a `Set-Cookie` header.
3. **Browser stores it:** The browser saves the cookie in its cookie jar for that domain.
4. **Next request:** The browser automatically attaches the cookie via the `Cookie` header.
5. **Server reads it:** The server looks up the session ID and knows who you are.

## How the Server Creates Cookies

The server sets a cookie by including a `Set-Cookie` HTTP response header:

```
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session_id=abc123def456
Set-Cookie: user_preference=dark_mode

<html>...page content...</html>
```

A server can send multiple `Set-Cookie` headers — each one sets a separate cookie. The browser stores all of them.

> **Server-side examples:**
> - Express.js: `res.cookie('session_id', 'abc123')`
> - PHP: `setcookie('session_id', 'abc123')`
> - Python/Flask: `response.set_cookie('session_id', 'abc123')`

## How the Browser Handles Cookies

When the browser receives a `Set-Cookie` header, it:

1. Stores the cookie (name=value pair) tied to the domain.
2. On every future request to that domain, attaches *all* matching cookies via the `Cookie` header.
3. Automatically handles expiry, path, and domain rules.

You can read cookies in JavaScript using `document.cookie`:

```js
// Read all cookies
console.log(document.cookie);
// "session_id=abc123def456; user_preference=dark_mode"

// Set a new cookie (client-side)
document.cookie = "theme=blue; max-age=86400";
```

> **Security note:** `document.cookie` can only access cookies *without* the `HttpOnly` flag. Cookies marked `HttpOnly` are invisible to JavaScript — this is how you protect session tokens from XSS attacks. See [Lesson 3: Security Attributes](0003-cookie-security-attributes.md).

## Check Yourself

1. **What HTTP header does the server use to create a cookie?**
   - `Cookie` | **`Set-Cookie`** | `X-Cookie` | `Create-Cookie`
   - Answer: `Set-Cookie` — the response header the server sends.

2. **What HTTP header does the browser use to send cookies back?**
   - **`Cookie`** | `Set-Cookie` | `Send-Cookie` | `Cookie-Store`
   - Answer: `Cookie` — the request header the browser sends.

3. **Why is HTTP called "stateless"?**
   - It cannot send data | It only works with HTTPS | **Each request is independent — the server forgets you between requests** | It does not support cookies
   - Answer: "Stateless" means each request is independent — the server has no memory of previous requests.

## Key Takeaways

- HTTP is stateless — cookies solve this by giving the server a way to recognize a browser.
- The server creates cookies via the `Set-Cookie` response header.
- The browser stores them and sends them back via the `Cookie` request header.
- Cookies are small (~4KB), per-domain, and automatically attached to every request.
- `document.cookie` lets JavaScript read/write non-`HttpOnly` cookies.

---

**Primary source:** [MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — the definitive reference for everything covered here.

[Next: Cookie Attributes →](0002-cookie-attributes.md)
