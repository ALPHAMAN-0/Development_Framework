# 5.5 SSG, SSR and ISR in Practice

> **In one line:** Pick a method per page: **SSG** for data that rarely changes, **SSR** for fresh or personal data, and **ISR (Incremental Static Regeneration)** for static pages that **rebuild themselves in the background** after a set time.

## Simple idea

A newspaper stand. A history book is printed once (SSG). A letter is written only when you ask (SSR). The daily paper is printed in advance, but a new edition replaces it every hour (ISR): you get a copy at once, and it is never more than an hour old.

## Key points

- GfG's example is an article site like GeeksforGeeks: every article page comes from one dynamic route and is built from data, so it loads fast and ranks well.
- **ISR = SSG + a timer.** Set it with `export const revalidate = 60` in a page, or `next: { revalidate: 60 }` on one `fetch`.
- **On-demand** ISR: after the data changes, call `revalidatePath('/blog/1')` or `revalidateTag('posts', 'max')` in a Server Action (5.9) or a Route Handler.
- ISR rebuilds one page at a time, so one edit never needs a full site rebuild. Test it with `npm run build` and `npm start` (dev renders on every request).

## How ISR works (revalidate = 60)

1. `next build` prerenders the pages.
2. For 60 seconds, every request gets the cached page at once.
3. After 60 seconds, the **next request still gets the old (stale) page**, and starts a rebuild of it in the background.
4. When the rebuild succeeds, the new page replaces the old one for the next visitors. A page not built yet (say `/blog/26`) is built on its first visit (5.8).

```jsx
// app/blog/[id]/page.js
export const revalidate = 60 // rebuild at most once every 60 seconds

export async function generateStaticParams() {
  const posts = await fetch('https://jsonplaceholder.typicode.com/posts').then((r) => r.json())
  return posts.slice(0, 10).map((post) => ({ id: String(post.id) }))
}

export default async function Page({ params }) {
  const { id } = await params
  const post = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`).then((r) => r.json())
  return <h1>{post.title}</h1>
}
```

## Which one to pick

| Page | Choice | Why |
|---|---|---|
| About page, docs | SSG | Same for everyone, rarely changes |
| Blog post, GfG-style article | SSG or ISR | Fast and SEO-friendly. ISR picks up edits |
| News home page, product prices | ISR | Must update every few minutes |
| Dashboard, cart, search results | SSR | Fresh on each request, may depend on the user |
| Live chat, notifications | CSR (5.6) | Changes while the user is on the page |

## Pages Router (older) names

| Pages Router | Does | App Router way |
|---|---|---|
| `getStaticProps` | Fetch at build time (SSG) | Async Server Component (static by default) |
| `getStaticProps` returning `revalidate: 60` | ISR | `export const revalidate = 60` |
| `getStaticPaths` | Lists the dynamic pages to build | `generateStaticParams` (5.8) |
| `getServerSideProps` | Fetch on every request (SSR) | `cache: 'no-store'` or request-time APIs |

**Next.js 16 note:** GfG creates this app with `npx create-react-app` and an Express `server.js`. Use `npx create-next-app@latest`: no Express server is needed. Its `getServerSideProps` fetch URL also contains the literal text `[id]`. It should use `context.params.id`.

**Next.js 16 note:** with Cache Components on, ISR is `'use cache'` plus `cacheLife('hours')` (or another profile) instead of `revalidate`.

## Remember for interviews

- ISR serves the stale page first and rebuilds in the background (**stale-while-revalidate**). No visitor waits for the rebuild.
- `revalidate` is a maximum age, not a clock: nothing is rebuilt until a request comes in after the time is up.
- On-demand ISR: call `revalidatePath()` or `revalidateTag()` right after a change, instead of waiting for the timer.

---

Source: [Data fetching in Next.js Using SSG and SSR](https://www.geeksforgeeks.org/reactjs/how-to-fetch-data-faster-in-next-js/)

Previous: [5.4 Server-Side Rendering (SSR)](04-server-side-rendering.md) | [Chapter 5 home](README.md) | Next: [5.6 Client-Side Data Fetching (CSR)](06-client-side-data-fetching.md)
