# 12.6 Spinner Loader

> **In one line:** A **spinner loader** is a small animated icon that tells the user "something is happening, please wait".

## Simple idea

A spinner is the "please wait" sign at a counter. It does not tell you what is coming, only that someone is working on it and you have not been forgotten.

## Key points

- The **`react-loader-spinner`** package has over 30 spinners: `Puff`, `Oval`, `TailSpin`, `ThreeDots`, `Audio` and more.
- Common props: `height`, `width`, `color`, `ariaLabel` (read by screen readers) and `visible`.
- The package uses React hooks and styled-components inside, so use it only in a **Client Component** (`'use client'`).
- Show a spinner only while something is loading. Keep a "loading" flag or "no data yet" check in state.
- For whole-page loads, put a spinner in `loading.js` (see 3.4). A CSS-only spinner works there with no package.

## What you will build

GfG shows a `Puff` spinner on its own. Here it does a real job: it spins while a post is fetched in the browser, then the post title replaces it.

## Steps

1. Install the package: `npm install react-loader-spinner`
2. Create `components/PostWithSpinner.js` and render it in `app/page.js`.

## Code

```jsx
// components/PostWithSpinner.js
'use client' // uses state and an effect

import { useEffect, useState } from 'react'
import { Puff } from 'react-loader-spinner'

export default function PostWithSpinner() {
  const [post, setPost] = useState(null)

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts/1')
      .then((res) => res.json())
      .then(setPost)
  }, [])

  if (!post) {
    return <Puff height="100" width="100" color="#00BFFF" ariaLabel="loading" />
  }
  return <h2>{post.title}</h2>
}
```

```css
/* app/globals.css: a CSS-only spinner for app/loading.js */
.spinner {
  width: 48px;
  height: 48px;
  border: 5px solid #ddd;
  border-top-color: #00bfff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
```

Then `app/loading.js` only needs `export default function Loading() { return <div className="spinner" /> }`.

Output: blue pulsing rings show for a moment, then the post title appears.

## How it works

- On the first render `post` is `null`, so the component returns the spinner.
- `useEffect` runs after the first render, fetches the post and saves it with `setPost`. The new state causes a re-render, and the title replaces the spinner.
- The CSS spinner is a circle with one colored edge that rotates forever. It needs no JavaScript, so it also works in a Server Component.

## Try it yourself

1. Swap `Puff` for `Oval`, `TailSpin` or `ThreeDots`.
2. Add a "Reload" button that sets `post` back to `null` and fetches again.
3. Add `.catch()` and show an error message when the fetch fails.

## Remember for interviews

- A spinner says "wait". A skeleton (12.5) shows the shape of what is coming.
- Fetching in `useEffect` is client-side data fetching (5.6). It always shows a loading state on the first render.
- In Next.js, prefer fetching on the server, with `loading.js` or `<Suspense>` for the waiting state.

---

Source: [Way to Add Spinner Loader in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-spinner-loader-in-nextjs/)

Previous: [12.5 Skeleton Loading](05-skeleton-loading.md) | [Chapter 12 home](README.md) | Next: [12.7 Popup (Modal)](07-popup.md)
