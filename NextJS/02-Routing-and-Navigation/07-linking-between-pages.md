# 2.7 Linking Between Pages

> **In one line:** The **`<Link>`** component from `next/link` moves the user to another page **on the client**, without a full page reload, and **prefetches** the target page in the background.

## Simple idea

A plain `<a>` tag is like leaving a building and coming back in through the front door: everything starts again. `<Link>` is an inside corridor between two rooms. You keep what you are holding, and a helper has already peeked into the next room (prefetch), so you arrive at once.

## Key points

- Import it with `import Link from 'next/link'`. The `href` prop is required.
- `<Link>` renders a real `<a>` tag, so it works for SEO and accessibility. Extra props such as `className` or `target` go to that `<a>`.
- **Client-side navigation**: only the new page content changes. Shared layouts stay, and React state is kept.
- **Prefetching**: a `<Link>` that enters the screen is loaded in the background. This happens in **production only**, not in `next dev`.
- `<Link>` works in Server Components, so no `'use client'` is needed.
- `href` can be a string (`"/about"`, `` `/blog/${slug}` ``) or an object: `{ pathname: '/about', query: { name: 'test' } }` gives `/about?name=test`.

## Example

GfG makes two pages, `first` and `second`, and links them from the home page:

```jsx
// app/page.js
import Link from 'next/link';

export default function Home() {
  return (
    <div>
      <h1>This is Homepage</h1>
      <Link href="/first">Go to First Page</Link>
      <br />
      <Link href="/second">Go to Second Page</Link>
    </div>
  );
}
```

```jsx
// app/first/page.js
import Link from 'next/link';

export default function First() {
  return (
    <div>
      <p>This is the first page.</p>
      <Link href="/second">Go to Second Page</Link>
    </div>
  );
}
```

Output: clicking a link changes the page at once, with no white flash and no full reload. `app/second/page.js` is the same, with a link back to `/first`.

**Correction:** GfG writes `<Link href="/first"><a><button>...</button></a></Link>`. Since Next.js 13, the child of `<Link>` can no longer be an `<a>`: `<Link>` makes the `<a>` itself, and an `<a>` inside an `<a>` is invalid HTML. A `<button>` inside a link is also invalid HTML. Style the link to look like a button, or use a button with `router.push()` (2.8).

**Correction:** GfG uses the Pages Router (`pages/first.js`) and runs the app with `npm start`. `npm start` only serves a production build. During development, run `npm run dev`.

## Useful props

| Prop | What it does |
|---|---|
| `href` | Where to go (required) |
| `replace` | Replace the current history entry instead of adding one, so "Back" skips this page |
| `scroll` | `scroll={false}` keeps the scroll position instead of moving to the new page's top |
| `prefetch` | `prefetch={false}` turns off prefetching for this link |

## Remember for interviews

- `<Link>` = client-side navigation + prefetching. `<a>` = full page reload.
- No child `<a>` since Next.js 13. If you see one in old code, remove it.
- Prefetching only runs in production builds.
- For a link to an external site, a plain `<a href="https://...">` is fine.

---

Source: [Linking between pages in Next.js](https://www.geeksforgeeks.org/nextjs/linking-between-pages-in-next-js/)

Previous: [2.6 Optional Catch-All Routes](06-optional-catch-all-routes.md) | [Chapter 2 home](README.md) | Next: [2.8 Navigating in Code with useRouter](08-navigating-with-userouter.md)
