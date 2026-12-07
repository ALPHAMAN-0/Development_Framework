# 9.7 Summary and Practice

## Quick summary

- **SEO** helps search engines find and understand pages. Server-rendered HTML from Next.js is easy for crawlers to read.
- **Semantic HTML** (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) explains what content means and helps screen readers.
- **`app/sitemap.js`** makes **`/sitemap.xml`** (page discovery). **`app/robots.js`** makes **`/robots.txt`** (crawl control). Both live in the root of `app/`.
- The **Metadata API**: a static **`metadata`** object or an async **`generateMetadata`** function, exported from `layout.js` or `page.js`.
- Metadata works only in **Server Components**, and a file cannot export both forms. `next/head` is Pages Router only.
- `params` and `searchParams` are **Promises**: `await` them. `searchParams` is only given to pages.
- **Title templates:** `title: { template: '%s | Site', default: 'Site' }` in a layout. The template applies to **child** segments only.
- **Dynamic metadata** gives each page a unique title and description, plus `openGraph` and `twitter` link previews, `alternates.canonical` and `robots`. `metadataBase` turns relative URLs into full ones.
- Metadata merges from root to page, **shallowly**: a child's `openGraph` replaces the parent's whole object.
- **Metadata files:** `favicon.ico` (root only), `icon`, `apple-icon`, `opengraph-image`, `twitter-image`, `robots`, `sitemap`, `manifest`. Each can be static or generated with code (`ImageResponse` from `next/og`).
- **`generateImageMetadata`** returns an array of `{ id, alt, size, contentType }` to make many images from one image file. In 16, the image function gets `id` and `params` as **Promises**.
- **Google Analytics:** load gtag.js with `next/script` in the root layout, or use `<GoogleAnalytics gaId="..." />` from `@next/third-parties/google`. Keep the ID in **`NEXT_PUBLIC_GA_ID`**.

## Practice questions

1. Which URLs do `app/sitemap.js` and `app/robots.js` create?
   **Answer:** `/sitemap.xml` and `/robots.txt`.
2. What is wrong here?
   ```jsx
   // app/cart/page.js
   'use client';
   export const metadata = { title: 'Cart' };
   ```
   **Answer:** Metadata is only supported in Server Components. Remove `'use client'` from the page and move the interactive part into a child Client Component.
3. Spot the bug in Next.js 16: `export async function generateMetadata({ params }) { return { title: params.slug }; }`
   **Answer:** `params` is a Promise. Write `const { slug } = await params;` first.
4. The root layout has `title: { template: '%s | Shop', default: 'Shop' }`. `app/about/page.js` sets `title: 'About'` and `app/page.js` sets `title: 'Home'`. What are the two tab titles?
   **Answer:** "About | Shop" and "Home". The template applies to child segments, and `app/page.js` is in the same segment as the root layout.
5. True or false: a page can export both `metadata` and `generateMetadata`.
   **Answer:** **False.** Use one or the other in a route segment.
6. You want a special tab icon for `/blog` only. Can you put a `favicon.ico` in `app/blog/`?
   **Answer:** No. `favicon.ico` only works in the root of `app/`. Use `app/blog/icon.png` (or `icon.js`).
7. `app/blog/page.js` sets `openGraph.images`, and `app/blog/opengraph-image.png` also exists. Which image is used?
   **Answer:** The page's `openGraph.images`. An explicit value in `metadata` or `generateMetadata` wins over the file.
8. What is wrong in Next.js 16? `export default function Icon({ id }) { return new ImageResponse(<div>{id.toUpperCase()}</div>); }`
   **Answer:** With `generateImageMetadata`, `id` is a Promise in 16. Make the function `async` and use `const iconId = await id;`.
9. A Client Component reads `process.env.GA_ID` and gets `undefined`. Why?
   **Answer:** Only variables that start with **`NEXT_PUBLIC_`** reach the browser. Rename it to `NEXT_PUBLIC_GA_ID`.
10. robots.txt says `Disallow: /admin`. Are the admin pages now safe?
    **Answer:** No. robots.txt is only a request to well-behaved crawlers. Anyone can still open `/admin`, so protect it with authentication.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [9.6 Google Analytics](06-google-analytics.md) | [Chapter 9 home](README.md) | Next chapter: [Chapter 10: Testing and Debugging](../10-Testing-and-Debugging/README.md)
