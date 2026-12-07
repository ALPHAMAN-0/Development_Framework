# 2.5 Catch-All Routes

> **In one line:** A **catch-all segment** `[...slug]` (three dots inside the brackets) matches **one or more** URL parts and gives them to the page as an **array**.

## Simple idea

A post office has one sorting box for a whole street. Any house number, floor or flat on that street goes into the same box, and the rest of the address is written on the letter as a list. `[...slug]` is that box: one page handles every deeper path.

## Key points

- Syntax: `[...name]`, for example `app/docs/[...slug]/page.js`. The name is up to you (`[...path]` works too).
- `params.slug` is an **array of strings**: `/docs/a/b` gives `['a', 'b']`.
- It needs **at least one** segment. `app/docs/[...slug]` does **not** match `/docs` alone. For that, use an optional catch-all (2.6).
- A catch-all must be the **last** segment of the route.
- More specific routes win: a static route beats a dynamic `[slug]`, and a dynamic route beats a catch-all.
- Good for documentation pages, category trees (`/shop/men/shoes/running`) and CMS pages of any depth.

## Example

GfG puts the catch-all at the root of `app/`, next to the home page:

```text
app/
  page.js            ->  /
  [...slug]/
    page.js          ->  /docs, /docs/nextjs, /a/b/c/d, ...
```

```jsx
// app/[...slug]/page.js
export default async function Page({ params }) {
  const { slug } = await params;
  return (
    <main>
      <h1>Catch-All Route</h1>
      <p>Route segments: {slug.join(' / ')}</p>
    </main>
  );
}
```

| URL | `slug` | Page shows |
|---|---|---|
| `/` | (no match, `app/page.js` handles it) | the home page |
| `/docs` | `['docs']` | docs |
| `/docs/nextjs/routing` | `['docs', 'nextjs', 'routing']` | docs / nextjs / routing |
| `/a/b/c/d` | `['a', 'b', 'c', 'd']` | a / b / c / d |

Output: `http://localhost:3000/docs/nextjs` shows "Route segments: docs / nextjs".

**Watch out:** a catch-all at the root catches **every** URL that no other route matches, so a mistyped URL never shows a 404 page. Check the segments and call `notFound()` (from `next/navigation`) for paths you do not know.

## Remember for interviews

- `[id]` = exactly one segment (a string). `[...slug]` = one or more segments (an array).
- `/docs` does not match `app/docs/[...slug]`. You need `[[...slug]]` or a separate `app/docs/page.js`.
- Order of matching: static, then dynamic, then catch-all.

---

Source: [Catch All Routes in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-catch-all-routes-in-next-js/)

Previous: [2.4 Dynamic Route Segments](04-dynamic-route-segments.md) | [Chapter 2 home](README.md) | Next: [2.6 Optional Catch-All Routes](06-optional-catch-all-routes.md)
