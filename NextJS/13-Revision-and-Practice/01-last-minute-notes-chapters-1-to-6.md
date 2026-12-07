# 13.1 Last-Minute Notes: Chapters 1-6

Read this the night before an interview. If a line is not clear, open its chapter (the link is in each heading).

## Introduction to Next.js ([Chapter 1](../01-Introduction-to-NextJS/README.md))

- **Next.js:** an open-source **React framework** by Vercel. It adds routing, server rendering and a back end to React, so UI pages and API endpoints live in one project (**full-stack**).
- **React** is a UI **library**: you call its code. A **framework** calls your code and sets the structure (folders, routing, build). A plain React SPA renders in the browser, so the first paint is slow and SEO is weaker. Next.js sends ready HTML.
- Next.js adds **file-based routing**, **Fast Refresh**, **automatic code splitting**, API routes and built-in CSS support. It complements React, it does not replace it. It has no built-in state manager, UI kit, database or login system.

| Rendering | HTML is made | Remember |
|---|---|---|
| SSR | On every request | Fresh, can be personal |
| SSG | Once, at build time | Fastest, the same for everyone |
| ISR | At build time, then rebuilt in the background after a set time | Static, but fresh enough |

- **Next.js 16.5** (React 19.2) needs **Node.js 20.9+**. Install with `npx create-next-app@latest`, or by hand with `next`, `react` and `react-dom`.
- `--yes` defaults: TypeScript, Tailwind CSS, ESLint, App Router, Turbopack, the `@/*` alias, `AGENTS.md`, Cache Components, no `src/`. These notes pick "No, customize settings" with **JavaScript** and **Cache Components off**.
- Scripts: `dev` (develop at `localhost:3000`), `build` (production build), `start` (serves the build, fails without one), `lint` (runs `eslint`). `next dev` writes to `.next/dev`, so dev and build can run at the same time.
- Removed: `next export` (in v14, use `output: 'export'`) and `next lint` (in v16). `next build` no longer lints.
- The **App Router** (`app/`, Server Components by default) is the modern router. The **Pages Router** (`pages/`, `getStaticProps`, `getServerSideProps`) is older but still supported.
- Folders: only `page.js` and `route.js` make a URL. `public/` is served from `/` (never write `/public` in a path). `.env.local` holds secrets and stays out of Git, and only `NEXT_PUBLIC_` variables reach the browser. `.next/` is generated: never edit it, delete it to clear the cache. `src/` is optional.
- Interview tip: "Next.js = React + routing + rendering + a back end."

## Routing and Navigation ([Chapter 2](../02-Routing-and-Navigation/README.md))

| Folder in `app/` | Matches | Value |
|---|---|---|
| `blog/[id]/page.js` | `/blog/5` (exactly one segment) | `id` = `'5'` |
| `docs/[...slug]/page.js` | `/docs/a`, `/docs/a/b` (not `/docs`) | `slug` = `['a', 'b']` |
| `docs/[[...slug]]/page.js` | `/docs`, `/docs/a`, `/docs/a/b` | `slug` is `undefined` on `/docs` |

- **File-based routing:** folders in `app/` are URL segments. A folder needs a `page.js` (UI) or a `route.js` (API), and the two cannot share a folder. A middle folder without `page.js` gives a 404.
- A **page** is the default export of `page.js`, a Server Component by default. It gets `params` and `searchParams`, both **Promises** since Next.js 15: `const { id } = await params`. In a Client Component: `useParams()` and `useSearchParams()`.
- Pages Router (older): every file in `pages/` is a page (`pages/index.js` is `/`), and API routes live in `pages/api/`.
- Matching order: static routes first, then dynamic, then catch-all. Do not put a `page.js` in the parent folder of an optional catch-all (like `app/page.js` next to `app/[[...slug]]/`): both match the base path.
- **`<Link>`** from `next/link`: client-side navigation with no full reload, plus **prefetching** (production only). No child `<a>` since Next.js 13. A plain `<a>` is fine for external sites.
- **`useRouter()`** from `next/navigation` (Client Components only): `push` (adds a history entry), `replace` (no entry, good after a login), `back`, `forward`, `refresh`, `prefetch`. It has no `pathname`, `query` or `asPath`. `next/router` is the Pages Router.
- **`usePathname()`** gives the path without the query, `useSearchParams()` the query, `useParams()` the dynamic values. All four hooks come from `next/navigation`.
- **Redirects:** `redirects()` in `next.config.js` (**308** permanent, **307** temporary: they keep the request method), `redirect()` / `permanentRedirect()` in server code (it throws, so call it outside `try/catch`), `NextResponse.redirect()` in proxy, `router.push()` in a click handler. Order: config redirects, then proxy, then rendering.
- **i18n:** App Router = `app/[lang]/` + dictionaries + a proxy that reads `Accept-Language` (or a cookie). Pages Router = the `i18n` key in `next.config.js`.
- With Cache Components on, code that reads `params` (or the URL hooks on dynamic routes) should sit inside `<Suspense>` or below `loading.js`.

## Layouts, Components and File Conventions ([Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md))

| File | Job | Remember |
|---|---|---|
| `page.js` | The UI of one route | Makes the folder public |
| `layout.js` | Shared UI around `children` | Keeps state, does not re-render on navigation, cannot read `searchParams`. The root layout is required and has `<html>` and `<body>` |
| `template.js` | Like a layout | Remounts on every navigation: state resets, `useEffect` runs again |
| `loading.js` | Instant loading UI while the page streams | An automatic `<Suspense>` around the page (not around the same folder's layout) |
| `not-found.js` | The 404 UI | Unknown URL: the root file. `notFound()`: the nearest file. Takes no props |
| `error.js` | Error fallback for its segment | Must be `'use client'`. Gets `error` and `retry()` (16.3+, `reset()` still exists). Does not catch errors in the layout beside it |
| `global-error.js` | Errors in the root layout | Needs its own `<html>` and `<body>` |
| `default.js` | A slot's fallback after a hard navigation | In 16 every `@slot` needs one, or the build fails |

- Nesting order inside one folder: **layout, template, error, loading, not-found, page**.
- **Route groups** like `(shop)` give pages different layouts without changing the URL. **Parallel routes** use `@slot` folders, passed to the layout as props, and are not in the URL.
- The root `app/layout.js` replaces `_app.js` (Pages Router). `middleware.js` became `proxy.js`, in the project root, not inside `app/`.
- Built-ins: **`<Image>`** (needs `alt`, plus `width` and `height` or `fill` unless statically imported), **`<Link>`** (client navigation and prefetch), **`<Script>`** (default strategy `afterInteractive`, `beforeInteractive` goes in the root layout) and **`next/font`** (self-hosted fonts). In 16 the Image `priority` prop is deprecated: use `preload`.
- Interview tip: 404 means `not-found.js`, a crash means `error.js`. Forgetting `'use client'` in `error.js` is a classic bug.

## Styling, Fonts and Assets ([Chapter 4](../04-Styling-Fonts-and-Assets/README.md))

- **Global CSS:** import it once in the root layout (`import './globals.css'`) and it styles every route. Pages Router: in `_app.js`.
- **CSS Modules** (`*.module.css`): unique class names that stay inside one component, used as `styles.className`. Classes have low, equal **specificity**, so on a tie the CSS imported later wins. Use **CSS variables** (`var(--x)`) for values that change with props.
- **Sass:** `npm install --save-dev sass`, then `.scss` or `.module.scss` files with variables, nesting and mixins. Settings go in `sassOptions`. With Turbopack, `sassOptions.functions` needs webpack and the old `~` import prefix does not work.
- **CSS-in-JS** (styled-components and others): **Client Components** only, plus a **style registry** built with `useServerInsertedHTML`. styled-components also needs `compiler.styledComponents: true`. Server Components use CSS Modules or Tailwind.
- **Tailwind CSS v4:** `npm install -D tailwindcss @tailwindcss/turbopack`, then `@import 'tailwindcss';` in `globals.css`. No `tailwind.config.js`. The v3 setup (`npx tailwindcss init -p`, `@tailwind base;`) is older. Utility-first: many tiny classes like `p-8`.
- **Material UI:** install `@mui/material @emotion/react @emotion/styled` (plus `@mui/material-nextjs` for the App Router), and wrap the root layout in `AppRouterCacheProvider` and `ThemeProvider`. State and events need `'use client'`.
- **`<Image>`** from `next/image`: resizes, lazy-loads, serves modern formats. `alt` is required. `width` and `height` are needed except for static imports (or use `fill`). Remote images need **`images.remotePatterns`** (`images.domains` is deprecated). In 16, `priority` is deprecated (use `preload`) and the allowed `quality` values default to `[75]`.
- **`public/`** serves files from `/` (`public/a.png` is `/a.png`), with `Cache-Control: public, max-age=0`.
- **`next/font/google`** self-hosts Google fonts: no browser requests to Google and no layout shift. `weight` is required for fonts that are not variable. Use `className` or a CSS `variable`. The old `@next/font` package is gone. **`next/font/local`** loads your own files: `src` is relative to the calling file and can be an array of weights and styles.

## Rendering and Data Fetching ([Chapter 5](../05-Rendering-and-Data-Fetching/README.md))

| Method | HTML is made | App Router (without Cache Components) | Pages Router (older) |
|---|---|---|---|
| SSG | At build time | The default when a page reads no request data, or `cache: 'force-cache'` | `getStaticProps` |
| SSR | On every request | `cache: 'no-store'`, `cookies()`, `headers()` or `searchParams` | `getServerSideProps` |
| ISR | At build, then rebuilt after N seconds | `next: { revalidate: N }` | `getStaticProps` with `revalidate` |
| CSR | In the browser | `'use client'` with `useEffect`, SWR or TanStack Query | The same |

- `fetch` is **not cached by default** since Next.js 15: caching is opt-in. With **Cache Components** on (the default in new apps), you cache with `'use cache'` plus `cacheLife()` instead, and ISR becomes `'use cache'` with `cacheLife('hours')`.
- Build output: `○ (Static)`, `● (SSG)` for pages from `generateStaticParams`, `ƒ (Dynamic)`. `npm run dev` renders on every request, so check real SSG with `npm run build` and `npm start`.
- **Server Components** (the default): can be `async`, fetch data, use secrets, and add no JavaScript. **Client Components** (`'use client'`): state, effects, events, browser APIs. They are also prerendered on the server, then hydrated.
- `'use client'` marks a **boundary**: its imports become client code too. Pass serializable props down, and Server Components as `children`. Push `'use client'` down to the leaves. `'use server'` does **not** make a Server Component: it marks Server Actions.
- **ISR** is stale-while-revalidate: the old page is served while a new one is built in the background. `revalidate` is a maximum age, not a clock. On demand: `revalidatePath()` or `revalidateTag()`.
- **CSR** data is not in the first HTML (weak for SEO), and `useEffect` never runs on the server.
- **Fetching from an API:** an async Server Component, `await fetch()`, check `res.ok` (fetch does not throw on HTTP errors), add `loading.js` and `error.js`, and use `Promise.all` for parallel requests. Identical fetches in one render are deduplicated.
- **`generateStaticParams`** returns the params to prerender and replaces `getStaticPaths`. Return strings. `dynamicParams = false` makes unlisted paths 404. Inside it the parent `params` is a plain object, while the page's own `params` is a Promise.
- `params`, `searchParams`, `cookies()`, `headers()` and `draftMode()` are **async**: always `await` them.
- **Server Actions:** `'use server'` functions called from `<form action={fn}>`. They get `FormData`, use POST, refresh data with `revalidatePath()` or `revalidateTag(tag, 'max')`, and pair with `useActionState` (which replaces `useFormState`). Treat each one as a public endpoint: check auth and validate input.
- **Draft Mode:** a `__prerender_bypass` cookie, set in a secret-protected Route Handler, lets editors see CMS drafts on static pages. Read it with `await draftMode()` from `next/headers`.

## API Routes, Middleware and Databases ([Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md))

- **API routes** are server-only endpoints, which make Next.js full-stack. Pages Router (older): `pages/api/hello.js` with `export default function handler(req, res)`. App Router: `app/api/hello/route.js` with named exports.
- A **Route Handler** (`route.js`) exports `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` or `OPTIONS` and returns a Web `Response`. A missing method gives **405**. Route Handlers are not cached by default, and cannot share a folder with `page.js`.
- Build by resource: `api/users/route.js` for the list, `api/users/[id]/route.js` for one item. Read JSON with `await request.json()`, validate it, and answer **201** (created), **400** (bad input), **404** or **500**. Use `try...catch`, and never send stack traces to the browser.
- **Dynamic API routes:** `params` is the **second argument** and a Promise: `const { id } = await params`. Params are strings. Static beats dynamic, and dynamic beats catch-all.
- **NextRequest** = Web Request + `nextUrl` (`pathname`, `searchParams`, `clone()`) + `cookies`. Query: `request.nextUrl.searchParams.get('key')`. `ip` and `geo` were removed in Next.js 15.
- **NextResponse** adds `json()`, `redirect()` (URL changes), `rewrite()` (URL stays), `next()` (Proxy only), and cookie and header helpers. Redirect and rewrite need **absolute URLs**.
- **Proxy** (Middleware before 16): one `proxy.js` at the root, `export function proxy(request)`, an optional `config.matcher`. Codemod: `npx @next/codemod@canary middleware-to-proxy .`. It runs before the route on the **Node.js runtime** only. Use it for quick, optimistic checks, and check the user again in the Route Handler, Server Action or data layer.
- **Edge runtime:** runs near users and starts fast, but has limited APIs and no ISR. Node.js is the default, and `runtime = 'edge'` is deprecated. Edge code before requests means keeping the deprecated `middleware.js`.
- **MongoDB:** `npm install mongodb`, `MONGODB_URI` in `.env.local` (never `NEXT_PUBLIC_`), one cached client in `lib/mongodb.js` (on `globalThis` in development), used only from server code. `_id` is an `ObjectId`: call `toString()` before using it as a key.
- Interview tip: a Server Component should read the database directly, not `fetch` your own API route (an extra trip, and it fails at build time).

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

[Chapter 13 home](README.md) | Next: [13.2 Last-Minute Notes: Chapters 7-12](02-last-minute-notes-chapters-7-to-12.md)
