# 7.5 Summary and Practice

## Quick summary

- **Authentication** proves who the user is. **Authorization** decides what the user may do.
- **Session-based auth:** the server keeps the session in a store and the browser holds only a **session ID** cookie. Easy to revoke, harder to scale across many servers.
- **JWT:** a signed token, `header.payload.signature`, kept by the client. **Stateless** and easy to scale, but hard to revoke before it expires. The payload is readable by anyone.
- Keep session IDs and tokens in **httpOnly, Secure, SameSite** cookies, not in `localStorage`. In Next.js, set cookies with `await cookies()` in a Server Action or Route Handler.
- **Auth.js (NextAuth)** adds login with **providers** (Google, GitHub, credentials). A catch-all route, `app/api/auth/[...nextauth]/route.js`, serves every `/api/auth/*` URL.
- On the client: `<SessionProvider>`, `useSession()`, `signIn('google')`, `signOut()` from `next-auth/react`, in Client Components.
- **v5:** `auth.js` exports `{ handlers, auth, signIn, signOut } = NextAuth({ providers })`, the route exports `{ GET, POST } = handlers`, and the secret is `AUTH_SECRET`. **v4 (GfG, older):** `export { handler as GET, handler as POST }` and `NEXTAUTH_SECRET`.
- Plain `npm install next-auth` installs v4. v5 needs `next-auth@beta`.
- **Environment variables** live in `.env`, `.env.local`, `.env.development`, `.env.production` and `.env.test`, and are read with `process.env.NAME`.
- Load order: `process.env`, `.env.$(NODE_ENV).local`, `.env.local`, `.env.$(NODE_ENV)`, `.env`. **Secrets go in `.env.local`**, which is never committed.
- Variables are **server-only** by default. **`NEXT_PUBLIC_`** ones are inlined into the browser bundle at build time.
- `serverRuntimeConfig` and `publicRuntimeConfig` were removed in Next.js 16. The `env` key in `next.config.js` always exposes values to the browser.
- **Security headers** are added with `headers()` in `next.config.js`: CSP, `X-Frame-Options`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` and HSTS.
- A **CSP nonce** is made per request in `proxy.js`, and the pages must then render dynamically.

## Practice questions

1. A banking site must log a user out on every device the moment they press "Log out everywhere". Sessions or JWTs?
   **Answer:** **Sessions.** The server deletes the sessions from its store, and they stop working at once. A JWT stays valid until it expires.
2. True or false: a JWT payload is encrypted, so it is a safe place for the user's password.
   **Answer:** **False.** A JWT is signed, not encrypted. Anyone can decode and read the payload.
3. A developer saves the login token in `localStorage`. What is the risk, and what is better?
   **Answer:** Any script on the page, including one injected by an XSS attack, can read `localStorage`. Use an **httpOnly** cookie, which page scripts cannot read.
4. Where does `export const { GET, POST } = handlers` go, and where does `handlers` come from?
   **Answer:** In `app/api/auth/[...nextauth]/route.js`. `handlers` is exported from `auth.js`, where `NextAuth({ providers })` is called (Auth.js v5).
5. Someone runs `npm install next-auth`, then copies v5 code: `const { handlers, auth } = NextAuth(...)`. The route breaks. Why?
   **Answer:** That command installs **v4**, where `NextAuth()` returns a single handler, not `{ handlers, auth }`. Install `next-auth@beta` for v5, or use the v4 pattern `export { handler as GET, handler as POST }`.
6. `process.env.API_KEY` is `undefined` inside a Client Component. Why? Should you rename it to `NEXT_PUBLIC_API_KEY`?
   **Answer:** Variables without `NEXT_PUBLIC_` are server-only. If it is a secret key, do **not** rename it, because it would be visible in the browser. Use it in a Route Handler or Server Action instead.
7. `MY_VAR` is set in both `.env` and `.env.local`, and you run `next dev`. Which value is used?
   **Answer:** The one in **`.env.local`**. It is checked before `.env`.
8. After deploying, you change `NEXT_PUBLIC_API_URL` on the server but do not rebuild. Does the browser see the new value?
   **Answer:** **No.** `NEXT_PUBLIC_` values are written into the JavaScript bundle at build time. You must build again.
9. Which header (or CSP rule) stops other sites from showing your page inside an `<iframe>`?
   **Answer:** `X-Frame-Options: DENY` (or `SAMEORIGIN`), or the newer CSP rule `frame-ancestors 'none'`.
10. Spot the bugs in this CSP: `image-src 'https://cdn.example.com'`.
    **Answer:** The directive is `img-src`, not `image-src`, and URLs are written without quotes: `img-src https://cdn.example.com`.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [7.4 Security Headers](04-security-headers.md) | [Chapter 7 home](README.md) | Next chapter: [Chapter 8: Performance Optimization](../08-Performance-Optimization/README.md)
