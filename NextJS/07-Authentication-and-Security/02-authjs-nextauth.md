# 7.2 Authentication with Auth.js (NextAuth)

> **In one line:** **Auth.js** (formerly **NextAuth.js**, npm package `next-auth`) adds login to a Next.js app through **providers** such as Google and GitHub, and manages the session for you.

## Simple idea

A hotel front desk checks your passport once (the Google login). Then it gives you a key card (the session cookie). Every door checks the key card, and nobody asks for your passport again.

## Key points

- A **provider** is the service that proves who the user is: Google, GitHub, Microsoft, an email link, or your own username and password ("credentials").
- Auth.js makes the login endpoints under `/api/auth/*` through one **catch-all route**: `app/api/auth/[...nextauth]/route.js` (see [6.4](../06-API-Routes-Middleware-and-Databases/04-dynamic-api-routes.md)).
- Steps (GfG): create the app, install the package, create OAuth keys (client ID and client secret) in the Google Cloud Console, put them and a random **secret** in `.env.local` (7.3), configure Auth.js, add a session provider, add sign-in buttons.
- In Google Cloud, the redirect URI is `http://localhost:3000/api/auth/callback/google`. Make the secret with `openssl rand -base64 32`.
- In Client Components, `useSession()`, `signIn('google')` and `signOut()` come from `next-auth/react`. `useSession()` needs a `<SessionProvider>` above it.
- **Two versions exist.** GfG's code is **v4**: `npm install next-auth` still installs v4 (the npm `latest` tag when these notes were written). The newer **v5** is installed with `npm install next-auth@beta`. Their setup code is different, so do not mix them.

## Setup with v5

```js
// auth.js  (project root)
import NextAuth from 'next-auth'
import Google from 'next-auth/providers/google'

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [Google], // reads AUTH_GOOGLE_ID and AUTH_GOOGLE_SECRET
})

// app/api/auth/[...nextauth]/route.js
import { handlers } from '@/auth'
export const { GET, POST } = handlers
```

`.env.local` holds `AUTH_SECRET`, `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`. On the server, `const session = await auth()` gives the session in Server Components, Route Handlers and Server Actions.

## Sign-in buttons (GfG's example)

```jsx
// app/page.js
'use client' // needs the useSession hook and click handlers
import { useSession, signIn, signOut } from 'next-auth/react'

export default function Home() {
  const { data: session } = useSession()
  return session ? (
    <button onClick={() => signOut()}>Sign Out</button>
  ) : (
    <button onClick={() => signIn('google')}>Sign In with Google</button>
  )
}
```

GfG puts `<SessionProvider>` in a small Client Component, `app/providers.js`, and wraps the app with it in `app/layout.js`: `<Providers>{children}</Providers>`. The layout itself stays a Server Component.

Output: the page shows "Sign In with Google". After the Google login, it shows "Sign Out".

## v4 (GfG's code, older) vs v5

| | v4 | v5 |
|---|---|---|
| Install | `npm install next-auth` | `npm install next-auth@beta` |
| Config | in the route file: `const handler = NextAuth({...})` and `export { handler as GET, handler as POST }` | in `auth.js`: `NextAuth({...})` returns `handlers, auth, signIn, signOut` |
| Secret | `NEXTAUTH_SECRET` (plus `NEXTAUTH_URL`) | `AUTH_SECRET` |
| Google keys | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, passed in by hand | `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, read automatically |
| Session on the server | `getServerSession(authOptions)` | `await auth()` |

**Pages Router (older):** v4 apps put the config in `pages/api/auth/[...nextauth].js` with `export default NextAuth({...})`.

## Remember for interviews

- Auth.js = NextAuth.js. It handles OAuth, sessions, cookies and CSRF protection.
- The catch-all route `[...nextauth]` serves every `/api/auth/*` URL.
- v5 pattern: `auth.js` exports `{ handlers, auth, signIn, signOut }`, the route exports `{ GET, POST } = handlers`, and the secret is `AUTH_SECRET`.
- Hiding a button in the browser is not security. Check the session on the server before you return private data.

---

Source: [Implement User Authentication in Next.js with Auth.js](https://www.geeksforgeeks.org/nextjs/adding-user-authentication-in-next-js-using-nextauth/)

Previous: [7.1 Sessions vs JWTs](01-sessions-vs-jwt.md) | [Chapter 7 home](README.md) | Next: [7.3 Environment Variables](03-environment-variables.md)
