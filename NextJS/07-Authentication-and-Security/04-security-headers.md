# 7.4 Security Headers

> **In one line:** **Security headers** are HTTP response headers that give the browser safety rules, such as which scripts may run and who may show the page in a frame. In Next.js you add them with **`headers()`** in `next.config.js`, or per request in Proxy.

## Simple idea

A parcel carries stickers: "Fragile", "This side up", "Keep dry". The courier obeys them. Security headers are stickers on every page you send, and the browser is the courier that obeys them.

## Key points

- An **HTTP header** is a `Key: value` line of extra information sent with a request or a response.
- A new Next.js app sends **no** security headers like CSP or HSTS. To check, open DevTools, Network tab, click the page request, and read the **Response Headers**.
- They defend against **XSS** (injected scripts), **clickjacking** (your page hidden inside an attacker's frame), file-type tricks and data leaks.
- `headers()` returns a list of `{ source, headers: [{ key, value }] }`. `source: '/(.*)'` means every route.

## The main headers

| Header | Protects against | Example value |
|---|---|---|
| `Content-Security-Policy` (CSP) | XSS and injection: lists the allowed sources for scripts, styles, images... | `default-src 'self'` |
| `X-Frame-Options` | Clickjacking | `DENY` or `SAMEORIGIN` |
| `X-Content-Type-Options` | The browser guessing a file's type | `nosniff` (the only value) |
| `Referrer-Policy` | Sending your full URLs to other sites | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Use of browser features you do not need | `camera=(), microphone=(), geolocation=()` |
| `Strict-Transport-Security` (HSTS) | Plain HTTP connections | `max-age=63072000; includeSubDomains; preload` |

`SAMEORIGIN` allows framing only by your own site. `strict-origin-when-cross-origin` sends other sites only your origin, never the full path. `camera=()` means "nobody", `geolocation=(self)` means "only my site".

## Example: all of them in next.config.js

```js
// next.config.js
const isDev = process.env.NODE_ENV === 'development'
const csp = [
  "default-src 'self'",
  `script-src 'self' 'unsafe-inline'${isDev ? " 'unsafe-eval'" : ''}`,
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' blob: data:",
  "object-src 'none'",
  "frame-ancestors 'none'",
].join('; ')

module.exports = {
  async headers() {
    return [{ source: '/(.*)', headers: [
      { key: 'Content-Security-Policy', value: csp },
      { key: 'X-Frame-Options', value: 'DENY' },
      { key: 'X-Content-Type-Options', value: 'nosniff' },
      { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
      { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
      { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
    ] }]
  },
}
```

Next.js adds some inline scripts and styles to each page, so a CSP without a nonce needs `'unsafe-inline'`. In development, React also needs `'unsafe-eval'`.

## A stricter CSP with a nonce (Proxy)

A **nonce** is a random value made for each request, so it needs Proxy. Only scripts that carry it may run.

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64')
  const isDev = process.env.NODE_ENV === 'development'
  const csp = `default-src 'self'; script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${isDev ? " 'unsafe-eval'" : ''}; style-src 'self' 'nonce-${nonce}'; img-src 'self' blob: data:; object-src 'none'; frame-ancestors 'none'`

  const requestHeaders = new Headers(request.headers)
  requestHeaders.set('x-nonce', nonce)
  requestHeaders.set('Content-Security-Policy', csp) // Next.js reads the nonce from here
  const response = NextResponse.next({ request: { headers: requestHeaders } })
  response.headers.set('Content-Security-Policy', csp) // the browser obeys this one
  return response
}
```

Next.js adds the nonce to its own scripts by itself. Pages must then render on each request (no static pages or ISR). Add a `matcher` that skips static files (see [6.7](../06-API-Routes-Middleware-and-Databases/07-middleware-and-proxy.md)).

**Fixes to GfG:**
- `swcMinify: true` was removed in Next.js 15 (SWC minifies by default). Drop it.
- GfG's CSP writes `image-src`. The real name is **`img-src`**. Keywords are quoted (`'self'`), URLs are not: `https://example.com`.
- `Permissions-Policy` items are separated by **commas**, with origins in double quotes: `microphone=("https://a-domain.com")`.
- `X-Frame-Options` still works, but CSP `frame-ancestors 'none'` is the modern replacement.

## Remember for interviews

- CSP is an allow-list of content sources and the main defence against XSS.
- `X-Frame-Options` or `frame-ancestors` stops clickjacking. `nosniff` stops type guessing. HSTS forces HTTPS.
- Fixed headers: `headers()` in `next.config.js`. Per-request headers like a nonce: `proxy.js`.
- `poweredByHeader: false` in `next.config.js` removes the `X-Powered-By: Next.js` header.

---

Source: [Next.js Security Headers](https://www.geeksforgeeks.org/nextjs/next-js-security-headers/)

Previous: [7.3 Environment Variables](03-environment-variables.md) | [Chapter 7 home](README.md) | Next: [7.5 Summary and Practice](05-summary-and-practice.md)
