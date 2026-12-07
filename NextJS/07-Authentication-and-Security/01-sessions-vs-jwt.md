# 7.1 Sessions vs JWTs

> **In one line:** With **session-based authentication** the server stores who you are and gives the browser only a **session ID**. With a **JWT** (JSON Web Token) the browser holds a **signed token** that says who you are, and the server stores nothing.

## Simple idea

A session is a coat check: you get a ticket with a number, and your coat (your data) stays in the cloakroom (the server). A JWT is a festival wristband: your access level is printed on the band and sealed, so any gate can check the seal without calling a central desk.

## Key points

- **Authentication** = proving who you are (login). **Authorization** = what you are allowed to do.
- **Session:** the server keeps a **session store** (memory, a database or Redis). The cookie holds only a random ID.
- **JWT:** three parts, `header.payload.signature`. The server checks the **signature** with its secret key, with no lookup. It is **stateless**.
- A JWT payload is only encoded, **not encrypted**. Anyone can read it, so never put a password in it.
- Keep tokens in an **httpOnly cookie**, not in `localStorage`, which any script on the page (for example, an XSS attack) can read.
- The Next.js docs call these **database sessions** and **stateless sessions** (a signed token in a cookie, often a JWT made with the `jose` library).

## How each one works

Both start the same way: the user logs in and the server checks the credentials.

| Step | Session-based | JWT |
|---|---|---|
| Create | Server saves a session in the store | Server creates and signs a JWT |
| Send | Cookie with the session ID | Token in a cookie (or kept by the app) |
| Each request | Browser sends the session ID | Client sends the token |
| Check | Server looks the ID up in the store | Server verifies the signature |

## Differences

| | Session | JWT |
|---|---|---|
| Where the data lives | On the server | Inside the token, on the client |
| Many servers | Harder: all need the shared store | Easy: any server with the key can check it |
| Logout or revoke | Easy: delete the session | Hard: a token stays valid until it expires |
| Server memory | Uses some | None |
| Main risks | Session hijacking, CSRF | Token theft, weak keys |
| Good for | Classic websites, banking, CMS, intranets | REST APIs, SPAs, mobile apps, microservices, single sign-on (SSO) |

## Example: a safe session cookie in Next.js

```js
// app/lib/session.js
import 'server-only'
import { cookies } from 'next/headers'

export async function createSession(token) {
  const cookieStore = await cookies()
  cookieStore.set('session', token, {
    httpOnly: true,           // page scripts cannot read it
    secure: true,             // sent over HTTPS only
    sameSite: 'lax',          // not sent with most cross-site requests (helps against CSRF)
    maxAge: 60 * 60 * 24 * 7, // one week, in seconds
    path: '/',
  })
}
```

`token` is a session ID or a signed JWT. Call `createSession()` from a Server Action or a Route Handler: cookies can only be set there.

**Next.js 16 note:** `cookies()` is async, so write `await cookies()`. Auth.js (7.2) keeps a JWT in an encrypted cookie by default, and uses database sessions when you add a database adapter.

## Remember for interviews

- Session = state on the server, ID in a cookie. JWT = stateless, data inside a signed token.
- JWTs scale easily but are hard to revoke early, so give them a short expiry time.
- A JWT is signed, not encrypted: anyone can read its payload.
- For both, use httpOnly, Secure and SameSite cookies.

---

Source: [Session-Based Authentication vs. JSON Web Tokens (JWTs) in System Design](https://www.geeksforgeeks.org/system-design/session-based-authentication-vs-json-web-tokens-jwts-in-system-design/)

[Chapter 7 home](README.md) | Next: [7.2 Authentication with Auth.js (NextAuth)](02-authjs-nextauth.md)
