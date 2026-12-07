# 13.5 App Router vs Pages Router

Next.js has two routers. The **Pages Router** (`pages/` folder) is the older one. The **App Router** (`app/` folder, stable since Next.js 13.4) is the modern one and the default for new projects.
Both still work in Next.js 16. Many GfG articles and interview questions use the Pages Router, so learn to translate between them.

## The Big Map

| Topic | Pages Router (older): `pages/` | App Router: `app/` |
|---|---|---|
| A page | `pages/about.js` or `pages/about/index.js` | `app/about/page.js` |
| Dynamic route | `pages/blog/[slug].js` | `app/blog/[slug]/page.js` |
| Catch-all route | `pages/docs/[...slug].js` | `app/docs/[...slug]/page.js` |
| Components by default | Client components (rendered on the server, then hydrated) | **Server Components**. Add `'use client'` for interactivity |
| App-wide wrapper (global CSS, providers) | `pages/_app.js` | The root `app/layout.js` |
| HTML shell (`<html>`, `<body>`) | `pages/_document.js` | The root `app/layout.js` |
| Nested layouts | Done by hand (the `getLayout` pattern) | `layout.js` in any folder. `template.js` to remount |
| Loading state | Done by hand (router events and state) | `loading.js` and `<Suspense>` (streaming) |
| Data at build time | `getStaticProps` | `async` component with `fetch(url, { cache: 'force-cache' })` (without Cache Components), or `'use cache'` (with Cache Components) |
| Data on every request | `getServerSideProps` | `async` component with `fetch(url, { cache: 'no-store' })`, `await cookies()` or `await headers()` (without Cache Components). With Cache Components, uncached data is dynamic by default |
| ISR | `getStaticProps` returns `revalidate: 60` | `fetch(url, { next: { revalidate: 60 } })` or `export const revalidate = 60` (without Cache Components), or `'use cache'` with `cacheLife()` |
| Dynamic paths at build | `getStaticPaths` with `fallback` | `generateStaticParams` with `dynamicParams` |
| Data for any render | `getInitialProps` (legacy) | Not used. Fetch in Server Components |
| The request | `context.req`, `context.res` | `await cookies()`, `await headers()` |
| Route params | `context.params`, `router.query` | `params` prop (a Promise) or `useParams()` |
| Query string | `router.query` | `searchParams` prop (a Promise) or `useSearchParams()` |
| API endpoint | `pages/api/hello.js` with `handler(req, res)` | `app/api/hello/route.js` with `export async function GET(request)` returning a `Response` |
| Form submit, data changes | An API route plus `fetch` from the browser | **Server Actions** (`'use server'`) |
| Title and meta tags | `<Head>` from `next/head` | `export const metadata` or `generateMetadata()`, plus metadata files |
| Router hooks | `useRouter` from `next/router` (`pathname`, `query`, `asPath`, events) | `useRouter`, `usePathname`, `useSearchParams`, `useParams` from `next/navigation` |
| 404 page | `pages/404.js` | `not-found.js` and `notFound()` |
| Error page | `pages/_error.js`, `pages/500.js` | `error.js` per segment (a Client Component) and `global-error.js` |
| Redirect from data code | Return `{ redirect: { destination, permanent } }` | `redirect()` or `permanentRedirect()` from `next/navigation` |
| Languages (i18n) | The `i18n` key in `next.config.js` | An `app/[lang]/` folder plus `proxy.js` to detect the language |

**The same in both:** `next/link`, `next/image`, `next/script`, `next/font`, the `public/` folder, `.env` files, `proxy.js` (was `middleware.js`), `output: 'export'`, and `redirects()`, `rewrites()` and `headers()` in `next.config.js`.

## The Same Page in Both

```jsx
// pages/posts/[id].js  (Pages Router, older)
export async function getServerSideProps({ params }) {
  const res = await fetch(`https://api.example.com/posts/${params.id}`)
  return { props: { post: await res.json() } }
}

export default function Post({ post }) {
  return <h1>{post.title}</h1>
}
```

```jsx
// app/posts/[id]/page.js  (App Router)
export default async function Post({ params }) {
  const { id } = await params
  const res = await fetch(`https://api.example.com/posts/${id}`, { cache: 'no-store' })
  const post = await res.json()
  return <h1>{post.title}</h1>
}
```

- No separate data function: the page itself is `async` and fetches on the server.
- `params` is a Promise in the App Router, so it is awaited. In `getServerSideProps` it is a plain object.
- `cache: 'no-store'` makes it run on every request, like `getServerSideProps` (fetch-option model, without Cache Components).

## Using Both Together

- `app/` and `pages/` can live in the same project, so a big app can move one page at a time. Keep each URL in only one of the two folders.
- Moving between a page in `app/` and a page in `pages/` is a full page load, and `<Link>` does not prefetch across the two routers.
- Steps to move a page: make the root `app/layout.js` from `_app.js` and `_document.js`, move the page to `app/.../page.js`, replace the data functions with an `async` Server Component, swap `next/router` for `next/navigation`, swap `next/head` for `metadata`, and turn `pages/api` files into `route.js` files.

## When You Still Meet the Pages Router

- **Older projects** built before the App Router, and many tutorials (several GfG articles included).
- **Interviews:** questions about `getStaticProps`, `getServerSideProps`, `getStaticPaths` and `_app.js` are still common. Answer them, then give the App Router way.
- **Projects halfway through a move**, with both folders in use.
- **Libraries made for `pages/`**, such as `next-i18next`, or the built-in `i18n` config.
- It is still supported in 16, but new features (Server Components, Server Actions, nested layouts, Cache Components) are App Router only. Start new projects with the App Router.

## Quick Translations

- `getStaticProps` maps to a cached fetch or `'use cache'`, `getServerSideProps` to uncached data, `getStaticPaths` to `generateStaticParams`.
- `_app.js` and `_document.js` both become the root `layout.js`. `next/head` becomes the Metadata API.
- `pages/api/x.js` becomes `app/api/x/route.js`, and `next/router` becomes `next/navigation`.
- `404.js` becomes `not-found.js`, and `_error.js` becomes `error.js` plus `global-error.js`.

---

Source: [Routing in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-routing/), [Next.js Pages](https://www.geeksforgeeks.org/nextjs/nextjs-pages/), [Data Fetching Methods in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-data-fetching-methods/)

Previous: [13.4 Cheat Sheet: Rendering, Caching and Data](04-cheat-sheet-rendering-caching-and-data.md) | [Chapter 13 home](README.md) | Next: [13.6 Interview Questions: Basics, Routing and Rendering](06-interview-questions-basics-routing-rendering.md)
