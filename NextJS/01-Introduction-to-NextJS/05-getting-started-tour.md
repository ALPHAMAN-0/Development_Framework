# 1.5 Getting Started: A Quick Tour

> **In one line:** A first walk through the main parts of a Next.js app (scripts, pages, links, route groups, SEO, API routes and data fetching), with a pointer to the chapter that covers each one in depth.

## Simple idea

A bus tour of a new city stops at each landmark for one minute, so you know what is where. This file is the bus tour, and the later chapters are the real visits.

## Key points

- Next.js is built on React **Server Components**: components run on the server by default, which is fast and good for SEO.
- The **App Router** (`app/` folder) is the router to learn. It is stable since Next.js 13.4 and brings layouts, Server Components, streaming and route handlers.
- The **Pages Router** (`pages/` folder) is the **older** router. It still works in Next.js 16, and GfG often mixes it in.

## Scripts

```json
"scripts": {
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "eslint"
}
```

**Next.js 16 note:** GfG also lists `"export": "next export"` and `"lint": "next lint"`. Both were removed: `next export` in v14 (use `output: 'export'`, see 11.5) and `next lint` in v16 (run `eslint`, see 10.6).

## The tour

| Stop | In short | Details |
|---|---|---|
| Pages and routes | A folder is a URL segment. `page.js` makes it public: `app/about/page.js` is `/about`. | 2.1, 2.2 |
| Layouts | Shared UI (header, nav) that keeps its state between pages | [Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md) |
| Links | `<Link>` prefetches and moves between pages without a reload. `useRouter` moves in code. | 2.7, 2.8 |
| Dynamic routes and groups | `[id]` matches any value. `(name)` groups routes but stays out of the URL. | 2.4, 1.6 |
| Loading and errors | `loading.js` shows a fallback while the page streams. `error.js` catches runtime errors. | [Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md) |
| API routes | `route.js` (App Router) or `pages/api` (Pages Router) | [Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md) |
| SEO | Server HTML plus the metadata API (`export const metadata`) | [Chapter 9](../09-SEO-Metadata-and-Analytics/README.md) |
| TypeScript | Rename a file to `.tsx` and run `next dev`. Next.js adds `tsconfig.json`. | 11.1 |

**Correction:** GfG writes `<Link href="/about"><a>About</a></Link>`. Since Next.js 13, `<Link>` renders the `<a>` itself: `<Link href="/about">About</Link>`.

## Data fetching

Four ways: on the server with `fetch` or with a library (database, ORM), and on the client through a route handler or with a library such as SWR. **Caching** keeps data so it is not fetched again. **Revalidating** replaces old data after a set time or on demand ([Chapter 5](../05-Rendering-and-Data-Fetching/README.md)).

```jsx
// app/posts/page.js  (App Router: an async Server Component)
export default async function Posts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  const posts = await res.json();
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

```jsx
// pages/posts.js  (Pages Router, older: runs at build time)
export async function getStaticProps() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  return { props: { posts: await res.json() } };
}
```

Output: a list of post titles. This assumes Cache Components is off (1.3). With it on, wrap the fetching part in `<Suspense>` or cache it with `'use cache'` (Chapter 5).

## What Next.js gives, and what it does not

- **Gives:** SSR and SSG, code splitting, file-based routing, data fetching, image optimization, TypeScript support.
- **Does not give:** a state manager (use Context or Redux), a UI kit or styling library (CSS, Sass and Tailwind all work, you choose), a database or a login system.

## Remember for interviews

- App Router = `app/`, Server Components, layouts. Pages Router = `pages/`, `getStaticProps` / `getServerSideProps`.
- `getStaticProps` = build time (SSG). `getServerSideProps` = every request (SSR). The App Router replaces both with async Server Components.

---

Source: [Getting Started with Next JS](https://www.geeksforgeeks.org/reactjs/getting-started-with-next-js/)

Previous: [1.4 create-next-app and Your First Application](04-first-application.md) | [Chapter 1 home](README.md) | Next: [1.6 Folder Structure](06-folder-structure.md)
