# 3.1 File Conventions Overview

> **In one line:** **File conventions** are special file names, like `page.js`, `layout.js` and `loading.js`, that Next.js looks for inside the `app` folder to build each route and its UI.

## Simple idea

Think of a restaurant where every table has the same cards in the same places: a menu, a "please wait" card and a "sorry, sold out" card. The staff never search, because the places never change. Next.js works the same way. It looks for files with fixed names in each folder and knows what each one is for.

## Key points

- Each folder in `app/` is a **route segment**. Special files inside it decide what that segment shows.
- A folder becomes a URL only when it has a `page.js` (UI) or a `route.js` (API). Other files can safely sit next to them (**colocation**).
- Special files are **Server Components** by default. Only `error.js` and `global-error.js` must be Client Components.
- Some files live in the **project root**, next to `app/`: `proxy.js` (old name `middleware.js`), `instrumentation.js` and `next.config.js`.
- Pages and layouts can also export settings (**Route Segment Config**, like `export const maxDuration = 30`). **Metadata files** like `favicon.ico` and `sitemap.js` are covered in 9.4.

## The special files

| File | What it does | More |
|---|---|---|
| `page.js` | The UI of one route. Makes the route public | 2.2 |
| `layout.js` | Shared UI that wraps child pages and keeps its state | 3.2 |
| `template.js` | Like a layout, but remounts on every navigation | 3.3 |
| `loading.js` | Loading UI while the page loads (a Suspense boundary) | 3.4 |
| `not-found.js` | UI for `notFound()` and unknown URLs (404) | 3.5 |
| `error.js`, `global-error.js` | UI when rendering throws an error | 3.6 |
| `default.js` | Fallback for a parallel route slot | 3.7 |
| `route.js` | An API endpoint (`GET`, `POST`, ...) | [Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md) |
| `proxy.js` (root) | Runs code before a request reaches a route | Chapter 6 |
| `instrumentation.js` (root) | Runs once at server start, for monitoring | - |

## Component hierarchy

Inside one folder, Next.js nests the special files in this order (simplified):

```jsx
<Layout>
  <Template>
    <ErrorBoundary fallback={<Error />}>
      <Suspense fallback={<Loading />}>
        <NotFoundBoundary fallback={<NotFound />}>
          <Page />
        </NotFoundBoundary>
      </Suspense>
    </ErrorBoundary>
  </Template>
</Layout>
```

So `error.js` cannot catch an error in the `layout.js` of the same folder, because the layout sits outside it.

## Example

GfG's small app:

```text
app/
├── layout.js       -> wraps every page (title + nav links)
├── page.js         -> /
├── not-found.js    -> shown for unknown URLs
└── about/
    └── page.js     -> /about
```

Output: every page shows the green title and the nav. `/profile` has no `page.js`, so it shows the not-found UI. (GfG makes the root layout `'use client'` to call `router.push()`. Use `<Link>` (2.7) and keep the layout a Server Component.)

**Next.js 16 note:** GfG puts `middleware.js` in `app/` and writes it like Express (`req, res, next`). In Next.js 16 it is `proxy.js` in the project root, exporting `function proxy(request)`. GfG's `route.js` is also wrong: it must export HTTP method functions, like `export async function GET() {}`.

## Remember for interviews

- `page.js` makes a route public. `layout.js` wraps it. A folder with neither `page.js` nor `route.js` is not a URL.
- Nesting order: layout, template, error, loading, not-found, page.
- `error.js` needs `'use client'`. The other special files are Server Components by default.
- `middleware.js` became `proxy.js` in Next.js 16, and it lives next to `app/`, not inside it.

---

Source: [File Conventions in Next.js](https://www.geeksforgeeks.org/reactjs/file-conventions-in-next-js/)

[Chapter 3 home](README.md) | Next: [3.2 Layouts](02-layouts.md)
