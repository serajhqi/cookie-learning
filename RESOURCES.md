# HTTP Cookies & Browser Storage Resources

## Knowledge

- [MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
  Comprehensive guide covering cookie lifecycle, creation, attributes, security, and privacy. Use for: everything about how cookies work at the HTTP and browser level.

- [MDN: Set-Cookie header reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
  Complete reference for all Set-Cookie attributes: Domain, Path, Expires, Max-Age, HttpOnly, Secure, SameSite, Partitioned. Use for: understanding every cookie attribute.

- [MDN: Document.cookie](https://developer.mozilla.org/en-US/docs/Web/API/Document/cookie)
  How JavaScript interacts with cookies. Use for: reading/setting cookies from the browser, security implications of JS cookie access.

- [MDN: Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API)
  localStorage and sessionStorage explained. Use for: understanding the alternative to cookies for client-side storage.

- [RFC 6265: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/html/rfc6265)
  The official specification for HTTP cookies. Use for: when you need to know exactly how a browser must behave.

- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
  Security best practices for session handling with cookies. Use for: understanding why certain cookie configurations matter for security.

- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
  Best practices for implementing authentication. Use for: token storage decisions, session management patterns.

- [MDN: Using Fetch API — Including credentials](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#including_credentials)
  How `credentials: 'include'` works with fetch. Use for: understanding why React needs this for HttpOnly cookies.

- [JWT.io](https://jwt.io/)
  Interactive JWT debugger. Use for: decoding and understanding JWT token structure.

- [OWASP: Cross-Site Scripting (XSS)](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Scripting_Prevention_Cheat_Sheet.html)
  XSS prevention cheat sheet. Use for: understanding why HttpOnly cookies protect against XSS token theft.

- [OWASP: Cross-Site Request Forgery (CSRF)](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
  CSRF prevention cheat sheet. Use for: understanding why SameSite cookies prevent CSRF attacks.

## React-Specific

- [React Router: Authentication](https://reactrouter.com/start/framework/route-loading)
  Auth patterns with React Router. Use for: protecting routes when using HttpOnly cookie auth.

- [Axios: Handling cookies](https://axios-http.com/docs/credibility)
  Axios `withCredentials` configuration. Use for: setting up axios to send HttpOnly cookies.

## Wisdom (Communities)

- [r/webdev](https://reddit.com/r/webdev)
  Large community of web developers. Use for: practical questions about cookie implementations, debugging help.

- [Stack Overflow: cookies tag](https://stackoverflow.com/questions/tagged/cookies)
  High-volume Q&A. Use for: specific implementation problems and edge cases.
