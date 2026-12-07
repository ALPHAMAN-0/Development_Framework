# 8.8 Summary and Practice

## Quick summary

- **`next/image`** resizes images, serves **WebP** (AVIF optional), **lazy loads** by default and prevents **layout shift** with `width`/`height` or `fill`.
- Remote images need `width`/`height` (or `fill`) and an entry in **`images.remotePatterns`**. `images.domains` is deprecated.
- Best practices: **`preload`** the one LCP image (the old `priority` is deprecated in 16), lazy load the rest, set **`sizes`** on `fill` images, use `placeholder="blur"`, and list every `quality` you use in **`images.qualities`** (default `[75]` in 16).
- **Core Web Vitals:** **LCP** (biggest item shows), **INP** (reaction to input), **CLS** (layout jumps).
- **Code splitting** cuts JavaScript into chunks. Next.js splits **by route automatically**. Server Component code never reaches the browser.
- **`next/dynamic`** = `React.lazy` + `Suspense`. It loads a component's chunk on first render, with `loading` and `ssr: false` options.
- **`ssr: false`** works only in Client Components. A `dynamic()` call in a Server Component does not split code.
- **Lazy loading** waits until something is needed: components (`next/dynamic`, `React.lazy`), images (default), scripts (`strategy="lazyOnload"`), libraries (`import()` in a handler).
- Four cache layers: **request memoization** (one request), **Data Cache** (fetch results), **Full Route Cache** (prerendered pages), **Router Cache** (browser, now called the Client Cache).
- Since 15, **`fetch` is not cached by default**. Without Cache Components (as in these notes), use `cache: 'force-cache'`, `next: { revalidate }` or `cache: 'no-store'`.
- On-demand refresh: **`revalidatePath(path)`** and **`revalidateTag(tag, 'max')`** (two arguments in 16). New apps with **Cache Components** use `'use cache'`, `cacheLife()` and `cacheTag()`.
- **Bundle optimization:** specific imports, `optimizePackageImports`, heavy work in Server Components, `prefetch={false}` for rarely used links, and the analyzer: **`next analyze`** (Turbopack) or **`@next/bundle-analyzer`** (webpack).

## Practice questions

1. A page shows a big hero image at the top and 20 product photos below it. Which images get `preload`, and which are lazy loaded?
   **Answer:** Only the hero image gets `preload` (it is the LCP image). The 20 photos stay lazy loaded, which is the default.
2. What is wrong here? `<Image src="https://cdn.shop.com/a.jpg" alt="Shoe" />`
   **Answer:** A remote image needs `width` and `height` (or `fill`), and `cdn.shop.com` must be listed in `images.remotePatterns` in `next.config.js`.
3. In Next.js 16, with no image config, you write `quality={90}`. Which quality is served?
   **Answer:** **75.** `images.qualities` defaults to `[75]`, and other values are moved to the closest allowed one. Add 90 to `qualities` to use it.
4. True or false: you must configure the bundler to split code per page.
   **Answer:** **False.** Next.js splits code by route automatically, with no setup.
5. This file has no `'use client'`: `const Map = dynamic(() => import('./Map'), { ssr: false })`. What happens?
   **Answer:** An error. `ssr: false` is not allowed in Server Components. Move the `dynamic()` call into a Client Component.
6. You open a modal with a heavy rich-text editor that few users click. How should you load the editor?
   **Answer:** With `next/dynamic` (or `React.lazy` + `Suspense`) inside a Client Component, rendered only when the modal opens, so its chunk downloads on demand.
7. The layout and the page both call `fetch('https://api.com/user')` during the same request. How many network calls are made, and which layer explains it?
   **Answer:** One. **Request memoization** shares the result of the same `GET` fetch within one render.
8. In Next.js 16, is `await fetch(url)` with no options cached? How do you cache it for one hour?
   **Answer:** No, it is not cached by default. Without Cache Components, use `fetch(url, { next: { revalidate: 3600 } })`. With Cache Components, put the fetch in a `'use cache'` function with `cacheLife('hours')`.
9. A Server Action adds a blog post, but `/blog` still shows the old list. Name two fixes.
   **Answer:** Call `revalidatePath('/blog')`, or tag the fetch with `next: { tags: ['posts'] }` and call `revalidateTag('posts', 'max')` (or `updateTag('posts')` to show the change at once).
10. Your app uses Turbopack. Which command shows what is inside the bundle?
    **Answer:** `npx next analyze` (Next.js 16.1+). `@next/bundle-analyzer` is for webpack builds.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [8.7 Bundle Optimization](07-bundle-optimization.md) | [Chapter 8 home](README.md) | Next chapter: [Chapter 9: SEO, Metadata and Analytics](../09-SEO-Metadata-and-Analytics/README.md)
