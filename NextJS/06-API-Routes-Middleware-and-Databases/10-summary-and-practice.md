# 6.10 Summary and Practice

## Quick summary

- **API routes** are server-only endpoints inside a Next.js app. They make Next.js full-stack.
- **Pages Router (older):** `pages/api/hello.js` with `export default function handler(req, res)`. **App Router:** `app/api/hello/route.js` with named exports.
- A **Route Handler** (`route.js`) exports `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` or `OPTIONS` and returns a Web `Response`. A missing method gives **405**.
- Route Handlers are **not cached by default**. A `route.js` and a `page.js` cannot share a folder.
- Build an API by resource: `api/users/route.js` for the list, `api/users/[id]/route.js` for one item. Read JSON with `await request.json()`, validate it, and send status codes like **201**, **400**, **404** and **500**.
- **Dynamic API routes** use `[id]`, `[...slug]` (catch-all) and `[[...slug]]` (optional catch-all). `params` is the second argument and is a **Promise**: `const { id } = await params`.
- **NextRequest** = Web Request + `nextUrl` (`pathname`, `searchParams`, `clone()`) + `cookies`. `ip` and `geo` were removed in Next.js 15.
- **NextResponse** adds `json()`, `redirect()` (URL changes), `rewrite()` (URL stays), `next()` (Proxy only), and cookie and header helpers. Redirect and rewrite need **absolute URLs**.
- **Middleware is now Proxy** (Next.js 16): one `proxy.js` at the root, `export function proxy(request)`, an optional `config.matcher`. Codemod: `npx @next/codemod@canary middleware-to-proxy .`
- Proxy runs before the route, on the **Node.js runtime** only. Use it for quick, optimistic checks, not as your only security.
- The **Edge runtime** runs near users and starts fast, but has limited APIs and no ISR. It is not the default, and `runtime = 'edge'` is deprecated. To keep edge code before requests, you must keep the deprecated `middleware.js`.
- **MongoDB:** `npm install mongodb`, `MONGODB_URI` in `.env.local`, one cached client in `lib/mongodb.js` (on `globalThis` in development), used only from server code.
- Server Components should read data directly, not `fetch` your own API routes.

## Practice questions

1. Which URL does `app/api/products/[id]/route.js` serve, and how do you read the id inside `GET`?
   **Answer:** `/api/products/<anything>`, like `/api/products/42`. Use `GET(request, { params })`, then `const { id } = await params`. The id is the string `'42'`.
2. What is wrong with this Route Handler?
   ```js
   // app/api/ok/route.js
   export async function GET(req, res) {
     res.status(200).json({ ok: true })
   }
   ```
   **Answer:** That is the Pages Router style. A Route Handler has no `res`. Return a response: `return Response.json({ ok: true })`.
3. A `route.js` exports only `GET` and `POST`. A client sends `DELETE`. What happens?
   **Answer:** Next.js answers **405 Method Not Allowed**.
4. A folder has both `app/about/page.js` and `app/about/route.js`. What happens, and how do you fix it?
   **Answer:** It is a conflict, because both answer `/about`. Move the endpoint to another folder, such as `app/api/about/route.js`.
5. Proxy runs `NextResponse.rewrite(new URL('/new', request.url))` for a visit to `/old`. What does the address bar show?
   **Answer:** `/old`. A rewrite serves `/new` content but keeps the URL. A redirect would show `/new`.
6. Spot the bug in `proxy.js`: `return NextResponse.redirect('/login')`.
   **Answer:** Redirect URLs must be absolute. Use `NextResponse.redirect(new URL('/login', request.url))`.
7. True or false: in Next.js 16 you can write `export const config = { runtime: 'edge', matcher: '/a' }` in `proxy.js`.
   **Answer:** **False.** Proxy is Node.js only, and setting `runtime` makes the build fail. For the Edge runtime, keep the deprecated `middleware.js`.
8. A POST creates a new user. Which status code fits? And for a missing `name` field?
   **Answer:** **201 Created** for the new user. **400 Bad Request** for the missing field.
9. In development, your app opens more and more MongoDB connections each time you save a file. Why, and what is the fix?
   **Answer:** Hot reload runs the module again and makes a new client each time. Keep the client (or its connect promise) on `globalThis` in development and reuse it.
10. Can a Client Component read `process.env.MONGODB_URI`?
    **Answer:** No. Without `NEXT_PUBLIC_` it is server-only, so it is `undefined` in the browser. That is correct: a database string must never reach the browser. Call a Route Handler or Server Action instead.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [6.9 Connecting MongoDB](09-mongodb.md) | [Chapter 6 home](README.md) | Next chapter: [Chapter 7: Authentication and Security](../07-Authentication-and-Security/README.md)
