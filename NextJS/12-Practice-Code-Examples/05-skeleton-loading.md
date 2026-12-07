# 12.5 Skeleton Loading

> **In one line:** **Skeleton loading** shows grey placeholder shapes, in the layout of the real content, while that content is loading.

## Simple idea

Before the food arrives, the table is already set: plates, glasses and cutlery in their places. You know what is coming and where it will go. A skeleton screen sets the table for your content.

## Key points

- Skeletons feel faster than a blank page or a spinner, and the page does not jump when the content arrives.
- The **`react-loading-skeleton`** package gives a `<Skeleton />` component. Useful props: `count`, `width`, `height` and `circle`. Import its CSS once.
- The package marks itself as a Client Component, so `<Skeleton />` can also be used in a Server Component file like `loading.js`.
- The Next.js way for page loads is **`loading.js`** in a route folder. Next.js wraps the page in a React **`<Suspense>`** boundary and shows `loading.js` until the page's data is ready (see 3.4).
- For one slow part of a page, wrap only that part in `<Suspense fallback={...}>`. The rest of the page shows at once (streaming).

## What you will build

1. GfG's demo: a checkbox that switches between a skeleton bar and the real heading.
2. A route-level skeleton: `app/posts/loading.js`, shown while a slow `app/posts/page.js` loads.

## Steps

1. Install the package: `npm install react-loading-skeleton`
2. Create `components/SkeletonDemo.js` and render it in `app/page.js`.
3. Create `app/posts/page.js` as an async Server Component that awaits a slow `fetch`, and `app/posts/loading.js` next to it.

## Code

```jsx
// components/SkeletonDemo.js
'use client' // uses state and a checkbox event

import { useState } from 'react'
import Skeleton from 'react-loading-skeleton'
import 'react-loading-skeleton/dist/skeleton.css'

export default function SkeletonDemo() {
  const [loading, setLoading] = useState(false)

  return (
    <main style={{ padding: 30 }}>
      <label>
        <input type="checkbox" checked={loading} onChange={() => setLoading(!loading)} />
        Loading
      </label>
      {loading ? <Skeleton height={30} width={300} /> : <h2>Next.js Skeleton Loading</h2>}
    </main>
  )
}
```

```jsx
// app/posts/loading.js (shown while app/posts/page.js loads)
import Skeleton from 'react-loading-skeleton'
import 'react-loading-skeleton/dist/skeleton.css'

export default function Loading() {
  return (
    <div style={{ padding: 30 }}>
      <Skeleton height={30} width={300} />
      <Skeleton count={5} />
    </div>
  )
}
```

Output: on `/`, ticking the box swaps the heading for a grey shimmering bar. On `/posts`, a title bar and five grey lines show until the posts appear.

## How it works

- In the demo, the `loading` state decides what to render: `<Skeleton>` or the heading.
- `count={5}` draws five grey lines. Without `width`, a skeleton fills the width of its container.
- `loading.js` needs no state at all. Next.js shows it automatically, then swaps in the page when its data is ready.

## Try it yourself

1. Add an avatar placeholder: `<Skeleton circle width={50} height={50} />`.
2. Wrap one slow component in `<Suspense fallback={<Skeleton count={3} />}>`, so the rest of the page shows first.
3. Change the colors with `<SkeletonTheme baseColor="#202020" highlightColor="#444">`.

## Remember for interviews

- `loading.js` = an automatic Suspense boundary around a route's page.
- A skeleton shows the shape of what is coming. A spinner (12.6) only says "please wait".
- Match the skeleton's size to the real content, or the page will still jump.

---

Source: [Way to add Skeleton Loading in NextJS](https://www.geeksforgeeks.org/nextjs/how-to-add-skeleton-loading-in-nextjs/)

Previous: [12.4 Form Validation](04-form-validation.md) | [Chapter 12 home](README.md) | Next: [12.6 Spinner Loader](06-spinner-loader.md)
