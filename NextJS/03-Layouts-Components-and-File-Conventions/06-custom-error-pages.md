# 3.6 Custom Error Pages (error.js)

> **In one line:** **`error.js`** shows a friendly fallback UI when code in a route segment throws an unexpected error, and **`global-error.js`** does the same for the root layout.

## Simple idea

A circuit breaker cuts the power to one room when something goes wrong there. The other rooms keep their lights on, and you can flip the switch to try again. `error.js` is the breaker for one part of your app.

## Key points

- There are two kinds of error page. **Page not found (404)** uses `not-found.js` (see 3.5). A **runtime error** (a crash while rendering) uses `error.js`.
- GfG's article builds the custom 404: an `app/not-found.js` with a "404 - Page Not Found" heading, shown for every unknown URL.
- `error.js` wraps its segment in a React **Error Boundary**. A crash in the page shows the fallback, while the rest of the app (like the layout) keeps working.
- `error.js` **must be a Client Component** (`'use client'`), because React error boundaries run in the browser.
- Props: **`error`** (the thrown value) and **`retry()`** (fetch and render the segment again).
- Errors **bubble up** to the nearest parent `error.js`. It does not catch errors in the `layout.js` of the same folder.
- In production, a Server Component error shows a generic message plus **`error.digest`**, an ID that matches the real error in the server logs. This hides secrets from users.
- Error boundaries do not catch errors in event handlers (like `onClick`). Use `try/catch` there.

## Example: error.js

```jsx
// app/dashboard/error.js
'use client' // error boundaries must be Client Components

export default function Error({ error, retry }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => retry()}>Try again</button>
    </div>
  )
}
```

Output: if `app/dashboard/page.js` throws, the user sees "Something went wrong!" and a button. The click renders the page again.

**Next.js 16 note:** since 16.3 the docs use `retry()`. The older `reset()` prop still exists, but it only clears the error and re-renders, without fetching again. Prefer `retry()`.

## Example: global-error.js

The root layout has no parent, so its errors go to `app/global-error.js`. This file replaces the root layout when it is active, so it needs its own `<html>` and `<body>`:

```jsx
// app/global-error.js
'use client'

export default function GlobalError({ error, retry }) {
  return (
    <html>
      <body>
        <h2>Something went wrong!</h2>
        <button onClick={() => retry()}>Try again</button>
      </body>
    </html>
  )
}
```

## App Router vs Pages Router (older)

| Case | App Router | Pages Router (older) |
|---|---|---|
| Page not found | `app/not-found.js` | `pages/404.js` |
| Runtime or server error | `error.js`, `global-error.js` | `pages/500.js`, `pages/_error.js` |

## Remember for interviews

- `error.js` needs `'use client'`. Forgetting it is a classic bug.
- `error.js` catches errors in its page and below, not in the layout beside it. Use `global-error.js` for the root layout.
- 404 means `not-found.js`. A crash means `error.js`.

---

Source: [Create a Custom Error Page in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-create-a-custom-error-page-in-next-js/)

Previous: [3.5 Not-Found Pages (not-found.js)](05-not-found-pages.md) | [Chapter 3 home](README.md) | Next: [3.7 Parallel Routes and default.js](07-parallel-routes-and-default-js.md)
