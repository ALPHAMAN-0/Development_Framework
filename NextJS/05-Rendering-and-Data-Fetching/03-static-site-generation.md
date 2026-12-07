# 5.3 Static Site Generation (SSG)

> **In one line:** **Static Site Generation (SSG)** builds a page's HTML once, at **build time** (`next build`), and serves the same ready-made file to every visitor.

## Simple idea

A printed book. The printer makes all the copies before the shop opens, so every reader gets a copy at once, with no waiting. But a mistake stays in print until the next edition (the next build).

## Key points

- In the App Router, a page is **static by default** when it reads no request data: no `cookies()`, `headers()` or `searchParams`, and no `cache: 'no-store'` fetch. The docs call this **prerendering**.
- Data fetched at build time is baked into the HTML. `fetch(url, { cache: 'force-cache' })` also keeps the response in the Next.js cache.
- A static page can be served from a **CDN**, so it is the fastest option. The full HTML is also good for **SEO**.
- For dynamic routes like `app/blog/[slug]`, list the pages to build with `generateStaticParams` (5.8).
- The data is only as fresh as the last build. To update it without a full rebuild, use ISR (5.5).
- **Best for** content that rarely changes: docs, marketing pages, blog posts, product catalogs.

## Steps (from GfG)

1. Create the app: `npx create-next-app@latest my-next-app`, then `cd my-next-app`.
2. Write a page with no request data (below).
3. Build: `npm run build`. Next.js prerenders the page into HTML.
4. Serve the build: `npm start`, then open `http://localhost:3000`. The same HTML is sent for every request.

```jsx
// app/page.js
export default function Home() {
  return (
    <main>
      <h1>Welcome to GeeksforGeeks</h1>
      <p>This page is statically generated using Next.js.</p>
    </main>
  )
}
```

With data from an API:

```jsx
// app/posts/page.js
export default async function Posts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts', {
    cache: 'force-cache',
  })
  const posts = await res.json()
  return <ul>{posts.slice(0, 5).map((p) => <li key={p.id}>{p.title}</li>)}</ul>
}
```

The build output marks these routes `○ (Static)`. Dynamic routes built from `generateStaticParams` show `● (SSG)`.

**Next.js 16 note:** GfG puts the page in `src/app/page.js`. A new app has no `src/` folder unless you ask for one, so the file is `app/page.js`. Also, `npm run dev` renders every page on each request, so you see real SSG only after `npm run build` and `npm start`.

## Pages Router (older): getStaticProps

```jsx
// pages/index.js (Pages Router)
export async function getStaticProps() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts')
  const posts = await res.json()
  return { props: { posts } } // the page gets these as props
}

export default function Home({ posts }) {
  return <p>{posts.length} posts</p>
}
```

`getStaticProps` runs only on the server, during `next build`. Dynamic pages also need `getStaticPaths`. In the App Router, an async Server Component replaces both.

## Remember for interviews

- SSG = HTML made at build time, the same for everyone. Fastest and great for SEO, but the data can be stale.
- In the App Router, static is the default. A page turns dynamic when it reads request data or uses `no-store` (5.4).
- `getStaticProps` + `getStaticPaths` is the Pages Router way. `generateStaticParams` replaces `getStaticPaths`.

---

Source: [Static-Site Generation (SSG) in Next.js](https://www.geeksforgeeks.org/nextjs/static-site-generation-ssg-in-next-js/)

Previous: [5.2 Server and Client Components](02-server-components.md) | [Chapter 5 home](README.md) | Next: [5.4 Server-Side Rendering (SSR)](04-server-side-rendering.md)
