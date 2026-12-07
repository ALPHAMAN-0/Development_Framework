# 8.5 Lazy Loading

> **In one line:** **Lazy loading** means waiting to load a component, image, script or library until it is really needed, so the first page load is small and fast.

## Simple idea

A hotel does not prepare every room in the morning. It prepares a room when a guest checks in. The first guests are not kept waiting for rooms nobody has booked yet.

## Key points

- Lazy loading cuts the first JavaScript download and makes the page ready sooner.
- For components it applies to **Client Components**. Server Components are already split and streamed by Next.js.
- Two ways for components: **`next/dynamic`** (recommended in Next.js, see 8.4) and **`React.lazy()` with `<Suspense>`**.
- Do **not** lazy load what is on screen at the start, like the header or the hero image. That only makes it appear later.

| What | How to lazy load it |
|---|---|
| Client Component | `next/dynamic`, or `React.lazy()` + `<Suspense>` |
| Image | `next/image` lazy loads by default (8.1). A plain `<img>` can use `loading="lazy"` |
| Third-party script | `<Script strategy="lazyOnload">` from `next/script` |
| Big library | `await import('library')` inside an event handler |

## Example 1: next/dynamic with a loading message

```jsx
// app/page.js
'use client'; // needs useState and onClick

import { useState } from 'react';
import dynamic from 'next/dynamic';

const LazyComp = dynamic(() => import('./components/LazyComp'), {
  loading: () => <p>Loading...</p>,
});

export default function Home() {
  const [shown, setShown] = useState(false);
  return (
    <div>
      <button onClick={() => setShown(!shown)}>Load Component</button>
      {shown && <LazyComp />}
    </div>
  );
}
```

Output: after the click, "Loading..." shows for a moment, then the component's text appears.

## Example 2: React.lazy and Suspense

```jsx
// app/page.js
'use client'; // React.lazy and useState work in Client Components

import { useState, Suspense, lazy } from 'react';

const LazyComp = lazy(() => import('./components/LazyComp'));

export default function Home() {
  const [shown, setShown] = useState(false);
  return (
    <div>
      <button onClick={() => setShown(!shown)}>Load Component</button>
      {shown && (
        <Suspense fallback={<h1>Loading...</h1>}>
          <LazyComp />
        </Suspense>
      )}
    </div>
  );
}
```

With `React.lazy`, you add the `<Suspense>` boundary yourself. `next/dynamic` adds one for you when you pass `loading`.

## Example 3: a script loaded when the browser is idle

```jsx
// app/layout.js
import Script from 'next/script';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
      <Script src="https://example.com/chat-widget.js" strategy="lazyOnload" />
    </html>
  );
}
```

`next/script` strategies: `beforeInteractive` (very early, root layout only), `afterInteractive` (the default) and `lazyOnload` (when the browser is idle). Use `lazyOnload` for chat widgets and social media embeds.

## Remember for interviews

- `next/dynamic` and `React.lazy` both lazy load Client Components. `next/dynamic` also has the `loading` and `ssr` options.
- `next/image` is lazy by default. Never lazy load the LCP (hero) image.
- `strategy="lazyOnload"` delays a third-party script until the browser is idle.

---

Source: [Lazy Loading in Next.js](https://www.geeksforgeeks.org/reactjs/lazy-loading-in-next-js/)

Previous: [8.4 Dynamic Import (next/dynamic)](04-dynamic-import.md) | [Chapter 8 home](README.md) | Next: [8.6 Caching](06-caching.md)
