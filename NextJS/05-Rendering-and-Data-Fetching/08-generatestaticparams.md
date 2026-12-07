# 5.8 generateStaticParams

> **In one line:** **`generateStaticParams`** is a function you export from a dynamic route's `page.js`. It returns a list of `params`, so Next.js can **build those pages at build time**.

## Simple idea

Before the school year starts, the office prints an ID card for every student on the list. A student who joins later gets a card printed on the day they arrive, or is turned away if the rules say so.

## Key points

- It works with dynamic segments: `[id]`, `[slug]` and catch-all `[...slug]` (2.4, 2.5).
- It returns an **array of objects**. Each key is a segment name, and each value is a **string** (an array of strings for a catch-all).
- It runs during `next build`, before the pages are made. In `next dev` it runs when you visit the route.
- The page still reads its value with `const { slug } = await params`. **`params` is a Promise.**
- It replaces **`getStaticPaths`** from the Pages Router.
- Its `fetch` calls are memoized, so the same fetch in the page does not run twice.

## Return shapes (from GfG)

| Route | Return value | Pages built |
|---|---|---|
| `app/student/[id]/page.js` | `[{ id: 'a' }, { id: 'b' }]` | `/student/a`, `/student/b` |
| `app/marks/[name]/[subject]/page.js` | `[{ name: 'a', subject: 'english' }]` | `/marks/a/english` |
| `app/notes/[...slug]/page.js` | `[{ slug: ['a', 'english'] }]` | `/notes/a/english` |

## Example: static blog pages

```jsx
// app/blog/[slug]/page.js
export async function generateStaticParams() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts')
  const posts = await res.json()
  return posts.map((post) => ({ slug: String(post.id) })) // 100 pages
}

export default async function BlogPost({ params }) {
  const { slug } = await params
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${slug}`)
  const post = await res.json()
  return <main><h1>{post.title}</h1><p>{post.body}</p></main>
}
```

Run `npm run build`: the output marks `/blog/[slug]` as `● (SSG)`, and 100 pages are prerendered. Then run `npm start` (not `npm run dev`) and open `/blog/1`.

## Paths that were not generated

```jsx
// app/blog/[slug]/page.js
export const dynamicParams = false // a slug not in the list gives a 404

export async function generateStaticParams() {
  const posts = await fetch('https://.../posts').then((res) => res.json())
  return posts.slice(0, 10).map((post) => ({ slug: post.slug })) // top 10 only
}
```

- `dynamicParams = true` (default): an unlisted path is built on its first visit, then cached.
- `dynamicParams = false`: an unlisted path returns **404**.
- Return `[]` to build nothing at build time and each page on its first visit.
- Two segments: the child page can return both values (**bottom up**), or the parent `layout.js` returns `category` and the child gets it in `params` to return `product` (**top down**).

**Next.js 16 note:** inside `generateStaticParams`, the parent `params` is a plain object, not a Promise: `generateStaticParams({ params: { category } })`. GfG awaits it, which is not needed. The page's own `params` must still be awaited. With Cache Components on, `dynamicParams` is not available and `generateStaticParams` must return at least one item.

## Pages Router (older): getStaticPaths

`getStaticPaths` returns `{ paths: [{ params: { id: '1' } }], fallback: false }`, and `getStaticProps` then fetches each page's data. `fallback: false` works like `dynamicParams = false`. `fallback: true` or `'blocking'` works like `dynamicParams = true`.

## Remember for interviews

- `generateStaticParams` says which dynamic pages to prerender. `params` says which one is being rendered now.
- Return strings: `String(post.id)`, not a number.
- `dynamicParams = false` turns unknown slugs into 404 pages.

---

Source: [generateStaticParams in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-functions-generatestaticparams/)

Previous: [5.7 Fetching Data from an API](07-fetching-data-from-an-api.md) | [Chapter 5 home](README.md) | Next: [5.9 Server Actions](09-server-actions.md)
