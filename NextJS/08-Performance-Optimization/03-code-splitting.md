# 8.3 Code Splitting

> **In one line:** **Code splitting** breaks the app's JavaScript into small files called **chunks** (or bundles), so the browser downloads only the code that the current page needs.

## Simple idea

A big encyclopedia comes as one volume per letter. You carry only the volume you are reading, and fetch the next one when you need it. Carrying all 26 volumes at once would be slow and tiring.

## Key points

- Without splitting, a visitor would download the code for every page before seeing the first one.
- **Route-based splitting is automatic.** Every route in `app/` gets its own bundle at build time. There is no syntax and no setting.
- When the user goes to another route, that route's code downloads then. In production, `<Link>` also **prefetches** the code of links on screen, so the next page opens fast (see [Chapter 2](../02-Routing-and-Navigation/README.md)).
- **Server Components** run on the server, so their code never goes to the browser. Only Client Components add to the browser's JavaScript.
- **Component-level splitting** is up to you: load a big component (chart, map, editor) with `next/dynamic` (8.4) or `React.lazy` (8.5).
- Benefits: a smaller first download, faster pages, less wasted data, better Core Web Vitals and SEO.

## Example 1: automatic route splitting

```text
app/
├── page.js            -> bundle for /
├── about/page.js      -> bundle for /about
├── contact/page.js    -> bundle for /contact
└── dashboard/page.js  -> bundle for /dashboard
```

A visitor who opens `/` downloads only the home bundle. The dashboard code downloads only if they visit `/dashboard`.

## Example 2: component-level splitting

```jsx
// app/page.js
'use client'; // next/dynamic splits the code of Client Components

import dynamic from 'next/dynamic';

const Chart = dynamic(() => import('./components/Chart'));

export default function Home() {
  return (
    <main>
      <h1>Component-Level Code Splitting</h1>
      <Chart />
    </main>
  );
}
```

- `Chart` goes into its own chunk. The page loads first, then the chart's file is fetched.
- Output: the page shows the heading, then a "Sales Chart" box. In the browser's Network tab, the chart code arrives as a separate file.

**Next.js 16 note:** GfG calls `dynamic()` in a page without `'use client'` (a Server Component). The docs say a dynamic import inside a Server Component does **not** split that component's code. Only Client Components below it are lazy loaded. So call `dynamic()` inside a Client Component, as above. In 16, **Turbopack** (the default bundler) does the splitting.

## Route splitting vs component splitting

| | Route-based | Component-level |
|---|---|---|
| Who does it | Next.js, automatically | You, with `next/dynamic` or `React.lazy` |
| Unit | One page (route) | One component |
| When it loads | When the route is visited or prefetched | When the component first renders |
| Good for | Every app | Heavy or rarely used parts |

## Remember for interviews

- Next.js splits code **by route automatically**. You only split by component.
- Server Component code never reaches the browser, so it never grows the client bundle.
- Code splitting decides *how* code is cut into pieces. Lazy loading (8.5) decides *when* each piece loads.

---

Source: [Code Splitting in Next.js](https://www.geeksforgeeks.org/nextjs/code-splitting-in-nextjs/)

Previous: [8.2 Image Optimization: Best Practices](02-image-optimization-best-practices.md) | [Chapter 8 home](README.md) | Next: [8.4 Dynamic Import (next/dynamic)](04-dynamic-import.md)
