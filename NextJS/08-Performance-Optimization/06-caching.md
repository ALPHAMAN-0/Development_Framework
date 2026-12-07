# 8.6 Caching

> **In one line:** **Caching** stores the result of work (fetched data or a rendered page) so the next request can reuse it instead of doing the work again.

## Simple idea

A café brews a big pot of coffee in the morning and pours cups from it, instead of brewing each cup from scratch. Every hour it brews a fresh pot (revalidation). A special order is always made fresh (no cache).

## Key points

- Caching makes pages faster, lowers server load and cuts calls to APIs and databases.
- The hard part is **freshness**: how old may the data be? Choose per data: static, refresh every N seconds, or always fresh.
- **Revalidation** refreshes cached data: by **time** (`revalidate`) or **on demand** (`revalidatePath`, `revalidateTag`) after a change.
- **Client-side caching** (GfG): a library like TanStack Query (`useQuery` with `staleTime: 30000`) keeps API data in the browser's memory for 30 seconds.

## The four cache layers

| Layer | Where | What it keeps | How long |
|---|---|---|---|
| **Request memoization** | Server | The result of the same `GET` `fetch` (same URL and options) called in many components | One render (one request) |
| **Data Cache** | Server | `fetch` results you chose to cache | Across requests and deploys, until revalidated |
| **Full Route Cache** | Server | The HTML and RSC payload of prerendered (static) routes | Until revalidated or the next build |
| **Router Cache** (the docs now call it the **Client Cache**) | Browser | Layouts, loading UI and prefetched data of routes you visit | Until the page is refreshed |

## fetch options (the model GfG uses)

This model is for apps **without Cache Components**, which these notes assume (see [5.1](../05-Rendering-and-Data-Fetching/01-data-fetching-methods.md)).

| Goal | Code |
|---|---|
| Static (SSG): cache and reuse | `fetch(url, { cache: 'force-cache' })` |
| ISR: reuse, refresh after 60 s | `fetch(url, { next: { revalidate: 60 } })`, or `export const revalidate = 60` in the page |
| SSR: always fresh | `fetch(url, { cache: 'no-store' })` |
| Tag it for on-demand refresh | `fetch(url, { next: { tags: ['posts'] } })` |

See [Chapter 5](../05-Rendering-and-Data-Fetching/README.md) for SSG, SSR and ISR.

## Example: refresh after a change

```js
// app/actions.js
'use server';

import { revalidatePath, revalidateTag } from 'next/cache';

export async function addPost(formData) {
  // ... save the new post in the database
  revalidatePath('/blog'); // rebuild the /blog page on the next visit
  revalidateTag('posts', 'max'); // mark data tagged 'posts' as stale
}
```

**Next.js 16 note:** `fetch` is **not cached by default** (since 15). Add `cache: 'force-cache'` or `next: { revalidate }` to cache it. `revalidateTag` now needs a second argument, a profile (`'max'` is recommended). To show a user their own change at once in a Server Action, use `updateTag(tag)`.

**Next.js 16 note:** New apps from `create-next-app` turn on **Cache Components** (`cacheComponents: true`). There, data is dynamic by default, the page exports `revalidate`, `dynamic` and `fetchCache` are not available, and you cache with the **`'use cache'`** directive plus `cacheLife()` and `cacheTag()` instead of fetch options. These notes assume Cache Components is off, as in [5.1](../05-Rendering-and-Data-Fetching/01-data-fetching-methods.md). For reference, a cached function looks like this:

```js
// app/lib/data.js
import { cacheLife, cacheTag } from 'next/cache';

export async function getPosts() {
  'use cache';
  cacheLife('hours'); // a preset lifetime
  cacheTag('posts'); // revalidateTag('posts', 'max') can refresh it
  const res = await fetch('https://api.example.com/posts');
  return res.json();
}
```

## Remember for interviews

- Since 15, `fetch` is not cached unless you ask (`force-cache` or `revalidate`).
- Memoization lasts one request. The Data Cache lasts across requests. The Full Route Cache holds whole rendered pages. The Router (Client) Cache lives in the browser.
- `revalidatePath('/blog')` refreshes a path. `revalidateTag('posts', 'max')` refreshes tagged data.
- With Cache Components: `'use cache'` + `cacheLife()` + `cacheTag()`.

---

Source: [Caching in Next.js](https://www.geeksforgeeks.org/reactjs/caching-in-nextjs/)

Previous: [8.5 Lazy Loading](05-lazy-loading.md) | [Chapter 8 home](README.md) | Next: [8.7 Bundle Optimization](07-bundle-optimization.md)
