# 3.8 Built-in Components: Image, Link, Script and Font

> **In one line:** Next.js ships ready-made building blocks: **`<Image>`** for optimized images, **`<Link>`** for fast page changes, **`<Script>`** for third-party scripts and **`next/font`** for self-hosted fonts.

## Simple idea

A new flat often comes with a fitted kitchen: the oven, sink and fridge are already in place and sized for the room. You could bring your own, but the fitted ones just work. These components are the fitted kitchen of Next.js.

## Key points

- **Components** are reusable pieces of UI. You write your own in React. Next.js adds these extra ones, each tuned for speed.
- Each comes from its own module: `next/image`, `next/link`, `next/script` and `next/font/google` (or `next/font/local`).
- They work in both the App Router and the Pages Router.
- `next/font` is not a component you render. You call a font function and use the `className` it returns (see 4.9).
- This page is an overview. Go deeper in 8.1 (images), 2.7 (links), 4.9 (fonts) and 9.6 (scripts for analytics).

## Overview

| Built-in | Import | What it does | Main props or options |
|---|---|---|---|
| Image | `import Image from 'next/image'` | Resizes, lazy-loads, serves modern formats like WebP, stops layout shift | `src`, `alt` (both required), `width`, `height`, `fill`, `preload` |
| Link | `import Link from 'next/link'` | Client-side navigation. Prefetches the target page in production | `href` (required), `replace`, `scroll`, `prefetch` |
| Script | `import Script from 'next/script'` | Loads third-party scripts at the right moment | `src`, `strategy`, `onLoad` |
| Font | `import { Inter } from 'next/font/google'` | Self-hosts fonts, no layout shift | `subsets`, `weight`, `variable` |

**Next.js 16 note:** the `priority` prop of `<Image>` is deprecated. Use `preload`, or `loading="eager"` to only turn off lazy loading.

## Example: Image and Link

```jsx
// app/page.js
import Image from 'next/image'
import Link from 'next/link'

export default function Home() {
  return (
    <div>
      <Image
        src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/20210420155809/gfg-new-logo.png"
        width={400}
        height={100}
        alt="GfG logo"
      />
      <Link href="/about">About Page</Link>
    </div>
  )
}
```

A remote image also needs its host allowed in `next.config.js`: `images: { remotePatterns: [{ hostname: 'media.geeksforgeeks.org' }] }` (see 4.7).

GfG lists `rel`, `title` and `active` as Link props. They are not Link props. Normal `<a>` attributes like `className` or `target` are simply passed to the `<a>` that Link renders.

## Script strategies

| `strategy` | When the script loads |
|---|---|
| `beforeInteractive` | Before any Next.js code. Must be in the root layout. Only for critical scripts |
| `afterInteractive` (default) | Soon after the page becomes interactive. Analytics, tag managers |
| `lazyOnload` | When the browser is idle. Chat widgets, social buttons |
| `worker` (experimental) | In a web worker. Pages Router only for now |

```jsx
// app/dashboard/page.js
import Script from 'next/script'

export default function Dashboard() {
  return (
    <>
      <h1>Dashboard</h1>
      <Script src="https://example.com/script.js" strategy="lazyOnload" />
    </>
  )
}
```

`src` is needed unless you write the script inline. `onLoad` and `onError` work only in Client Components.

## Remember for interviews

- `<Image>` needs `alt`. It also needs `width` and `height` (or `fill`), unless the image is a static import.
- `<Link>` prefetches pages in production when the link enters the viewport. No inner `<a>` is needed since Next.js 13.
- The default Script strategy is `afterInteractive`. `beforeInteractive` belongs in the root layout.

---

Source: [Next.js Components](https://www.geeksforgeeks.org/reactjs/next-js-components/)

Previous: [3.7 Parallel Routes and default.js](07-parallel-routes-and-default-js.md) | [Chapter 3 home](README.md) | Next: [3.9 Summary and Practice](09-summary-and-practice.md)
