# 13.4 Cheat Sheet: Rendering, Caching and Data

Two questions decide almost everything: **when** is the HTML made (at build time, on each request, or in the browser), and **where** does the code run (server or browser).
Next.js 16 has two caching models. These notes teach GfG's **fetch-option** model, which is for apps **without Cache Components**. New apps made with the recommended `create-next-app` defaults turn **Cache Components** on, and cache with `'use cache'` instead. Both are shown side by side.

## Rendering Strategies ([Chapter 5](../05-Rendering-and-Data-Fetching/README.md))

| Strategy | HTML is made | Pick it when | Topic |
|---|---|---|---|
| **SSG** (Static Site Generation) | Once, at build time | The page is the same for everyone and rarely changes: blog, docs, landing page | [5.3](../05-Rendering-and-Data-Fetching/03-static-site-generation.md) |
| **ISR** (Incremental Static Regeneration) | At build time, then again in the background after N seconds or on demand | Mostly static, but it must stay fresh: product list, news | [5.5](../05-Rendering-and-Data-Fetching/05-ssg-ssr-and-isr-in-practice.md) |
| **SSR** (Server-Side Rendering) | On every request | Fresh or per-user data: dashboard, search results, anything that reads cookies | [5.4](../05-Rendering-and-Data-Fetching/04-server-side-rendering.md) |
| **CSR** (Client-Side Rendering) | In the browser, after the JavaScript loads | Very interactive or private parts, live data, no SEO need | [5.6](../05-Rendering-and-Data-Fetching/06-client-side-data-fetching.md) |

| Strategy | App Router, without Cache Components | App Router, with Cache Components | Pages Router (older) |
|---|---|---|---|
| SSG | `fetch(url, { cache: 'force-cache' })`, or no request-time data | `'use cache'` with a long `cacheLife`, such as `'max'` | `getStaticProps` |
| ISR | `fetch(url, { next: { revalidate: 60 } })` or `export const revalidate = 60` | `'use cache'` with `cacheLife('hours')`, or `cacheTag()` plus an on-demand refresh | `getStaticProps` returning `revalidate: 60` |
| SSR | `fetch(url, { cache: 'no-store' })`, or read `cookies()`, `headers()`, `searchParams` | The default for uncached data. Put that part inside `<Suspense>`. | `getServerSideProps` |
| Pages for `[slug]` at build | `generateStaticParams()` | `generateStaticParams()` | `getStaticPaths` |
| CSR | Client Component with `useEffect`, SWR or TanStack Query | The same | The same |

```text
Same data for every visitor?
  no  -> on the server per request (SSR), or in the browser (CSR) if SEO does not matter
  yes -> does it change after the build?
           no  -> SSG
           yes -> ISR (refresh every N seconds, or on demand after a change)
```

- **Hydration:** the browser gets ready HTML first. Then React attaches the event handlers, so buttons start to work.
- Without Cache Components, a route is **static** unless it reads request data (`cookies()`, `headers()`, `searchParams`) or uses `cache: 'no-store'`. `next build` marks each route `○ (Static)` or `ƒ (Dynamic)`.
- With Cache Components, one page can be both: the cached parts form a **static shell** that is sent at once, and the uncached parts inside `<Suspense>` stream in at request time (**Partial Prerendering**).

## fetch Options (without Cache Components)

| Option | What happens | Like |
|---|---|---|
| No option | Not cached (since Next.js 15). Fetched once at build if the route is static, on every request if the route is dynamic. | Decided by the route |
| `{ cache: 'force-cache' }` | Uses the server cache. Fetches only when the entry is missing or stale. | SSG, `getStaticProps` |
| `{ cache: 'no-store' }` | Fetches on every request. | SSR, `getServerSideProps` |
| `{ next: { revalidate: 60 } }` | Caches, then refreshes at most every 60 seconds. | ISR |
| `{ next: { revalidate: 0 } }` | Never caches. (`false` caches with no time limit.) | SSR |
| `{ next: { tags: ['posts'] } }` | Labels the entry, so `revalidateTag('posts', 'max')` can refresh it. | On-demand ISR |

- The same `GET` fetch (same URL and options) in one render runs only once and is shared (**memoization**). So a layout and a page can each fetch what they need.
- Route segment config for this model: `export const revalidate = 60`, `export const dynamic = 'force-dynamic'` (or `'force-static'`), `export const dynamicParams = false`. With Cache Components on, `dynamic`, `revalidate` and `fetchCache` cause an error.
- Conflicting options such as `{ cache: 'no-store', next: { revalidate: 60 } }` are both ignored.

## Cache Components and `'use cache'` ([8.6](../08-Performance-Optimization/06-caching.md))

```js
// app/lib/posts.js
import { cacheLife, cacheTag } from 'next/cache'

export async function getPosts() {
  'use cache'
  cacheLife('hours')    // how long the cached result lives
  cacheTag('posts')     // a label for revalidateTag() or updateTag()
  const res = await fetch('https://api.example.com/posts')
  return res.json()
}
```

- Turn it on with `cacheComponents: true` in `next.config.js`. It is already on in new apps made with the recommended defaults.
- Data is **dynamic by default**. You cache on purpose: put `'use cache'` at the top of an async function, a component or a whole file.
- `cacheLife()` profiles: `seconds`, `minutes`, `hours`, `days`, `weeks`, `max` (`default` if you set none). Both `cacheLife()` and `cacheTag()` are stable in 16 (no `unstable_` prefix).
- Request-time data such as `cookies()`, `headers()` and `searchParams` cannot be read inside `'use cache'`. Read it outside and pass the value in as an argument, and put the component that reads it inside `<Suspense>`.
- Moving over from the fetch-option model: `force-cache`, `next.revalidate` and `next.tags` become `'use cache'`, `cacheLife()` and `cacheTag()`. The fetch options are not the way to cache once Cache Components is on.

## Refreshing Cached Data

| Function (from `next/cache`) | Call it in | What happens |
|---|---|---|
| `revalidatePath('/blog')` | Server Action, Route Handler | Clears cached data for that path. In a Server Action the current page updates at once. From a Route Handler it happens on the next visit. |
| `revalidateTag('posts', 'max')` | Server Action, Route Handler | Marks tagged data as stale. Visitors get the old copy while a fresh one loads in the background. In 16 the second argument (a `cacheLife` profile) is required. |
| `updateTag('posts')` | Server Action only | New in 16. Expires the tag and fetches again now, so the user sees their own change at once (**read-your-own-writes**). |
| `refresh()` | Server Action only | Re-renders the current page without clearing cached data. |
| `router.refresh()` | Client Component | Asks the server for the current page again and keeps client state. |

## Server vs Client Components ([5.2](../05-Rendering-and-Data-Fetching/02-server-components.md))

| | Server Component (the default) | Client Component (`'use client'`) |
|---|---|---|
| Runs | Only on the server. Its code never reaches the browser. | Pre-rendered on the server, then hydrated and run in the browser |
| Can | Be `async`, read a database, files and secrets, `await fetch()` | Use `useState`, `useEffect`, `onClick`, `window`, `localStorage`, custom hooks |
| Cannot | Use state, effects, event handlers or browser APIs | Be `async`, or read server secrets (only `NEXT_PUBLIC_` variables) |
| Good for | Data fetching, big libraries, SEO content, less JavaScript | Forms with live checks, toggles, carousels, modals |

- `'use client'` goes at the very top of the file. It marks a **boundary**: that file and everything it imports also run in the browser.
- Keep Client Components small and near the leaves of the tree. A Client Component can still show Server Components passed in as `children`.
- Props from a Server to a Client Component must be **serializable** (text, numbers, plain objects, arrays). Functions are not allowed, except Server Actions.
- `'use server'` is **not** the opposite of `'use client'`. It marks **Server Actions**. To keep a module out of the browser, put `import 'server-only'` at its top.

## Data: Where Things Go

| Task | Use |
|---|---|
| Read data for a page | An `async` Server Component: `await fetch(...)` or a database query |
| Live or user-driven data in the browser | A Client Component with SWR or TanStack Query (or `useEffect`) |
| Change data from a form | A **Server Action** (`'use server'`), then `revalidatePath()` or `updateTag()` |
| An endpoint for other apps, webhooks or a mobile app | A Route Handler: `app/api/.../route.js` |
| Read cookies or headers | `await cookies()` and `await headers()` from `next/headers` |

```jsx
// app/posts/new/page.js
import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'
import { db } from '@/lib/db' // your database client

async function createPost(formData) {
  'use server'
  await db.post.create({ data: { title: formData.get('title') } })
  revalidatePath('/posts')
  redirect('/posts')
}

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" required />
      <button type="submit">Save</button>
    </form>
  )
}
```

## Imports to Remember

| Import | From | Note |
|---|---|---|
| `useRouter`, `usePathname`, `useSearchParams`, `useParams` | `next/navigation` | Hooks, so Client Components only |
| `useSelectedLayoutSegment`, `useSelectedLayoutSegments` | `next/navigation` | The active child segment (for tabs) |
| `redirect`, `permanentRedirect`, `notFound` | `next/navigation` | Functions, not hooks |
| `Link`, `useLinkStatus` | `next/link` | `useLinkStatus` shows a pending state while a link loads |
| `cookies`, `headers`, `draftMode` | `next/headers` | Async: `await cookies()` |
| `NextRequest`, `NextResponse`, `connection` | `next/server` | Used in route handlers and proxy |
| `revalidatePath`, `revalidateTag`, `updateTag`, `refresh`, `cacheLife`, `cacheTag` | `next/cache` | Server only |
| `useActionState` | `react` | Form state for a Server Action (replaces `useFormState`) |
| `useFormStatus` | `react-dom` | Pending state inside a `<form>` |
| `useRouter` | `next/router` | **Pages Router only**. The wrong import inside `app/` |

---

Source: [Data Fetching Methods in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-data-fetching-methods/), [Static-Site Generation (SSG) in Next.js](https://www.geeksforgeeks.org/nextjs/static-site-generation-ssg-in-next-js/), [Server-Side Rendering in Next.js](https://www.geeksforgeeks.org/nextjs/what-is-ssr-in-nextjs/), [Client-Side Data Fetching in Next.js](https://www.geeksforgeeks.org/nextjs/client-side-data-fetching/), [Server Components in Next.js](https://www.geeksforgeeks.org/reactjs/server-components-in-next-js/), [Server Actions in Next.js](https://www.geeksforgeeks.org/reactjs/server-actions-in-next-js/), [Caching in Next.js](https://www.geeksforgeeks.org/reactjs/caching-in-nextjs/)

Previous: [13.3 Cheat Sheet: Commands, Special Files and Routes](03-cheat-sheet-commands-files-and-routes.md) | [Chapter 13 home](README.md) | Next: [13.5 App Router vs Pages Router](05-app-router-vs-pages-router.md)
