# 11.5 Static HTML Export

> **In one line:** A **static export** turns the whole app into plain HTML, CSS and JS files at build time, so any static web server can host it with **no Node.js server**.

## Simple idea

It is like printing a website as a stack of finished pages. Any shelf (a static host or a CDN) can hold the pages and hand them out fast. But nothing can be cooked to order after printing.

## Key points

- Set **`output: 'export'`** in `next.config.js`, then run `next build`. The files go to the **`out/`** folder.
- Each route becomes an HTML file: `/about` becomes `out/about.html`. With `trailingSlash: true` you get `out/about/index.html`.
- Host `out/` anywhere: GitHub Pages, AWS S3, Nginx, Apache or a CDN. Preview it with `npx serve out`.
- Server Components still work: they run **once, during the build**. Client Components and client-side fetching work as normal.
- Dynamic routes need `generateStaticParams()`, so every page is known at build time (5.8).

**Next.js 16 note:** GfG uses the `next export` command. It was **removed in v14**. Use `output: 'export'` and run only `next build`. Also turn off Cache Components (`cacheComponents: false`) when you export: they are not supported with a static export yet.

## Setup

```js
// next.config.js
module.exports = {
  output: 'export',
  images: { unoptimized: true }, // no image server, so serve images as they are
  // trailingSlash: true,        // /about -> out/about/index.html
}
```

```bash
npm run build   # writes the site to out/
npx serve out   # preview it at http://localhost:3000
```

GfG's example has Home, About and Contact pages and a header with `<Link>`s. In the App Router these are `app/page.js`, `app/about/page.js` and `app/contact/page.js`. Output: `out/index.html`, `out/about.html` and `out/contact.html`, plus a `404.html` and the JS and CSS files.

## What does not work

Anything that needs a server when a request arrives:

- `cookies()`, `headers()`, Server Actions and Draft Mode
- Proxy (middleware), and `rewrites`, `redirects` and `headers` in `next.config.js`
- ISR (revalidate) and intercepting routes
- Dynamic routes without `generateStaticParams()` (or with `dynamicParams: true`)
- Route handlers that read the request. A `GET` handler with `export const dynamic = 'force-static'` is fine and becomes a file.
- Default image optimization. Use `images.unoptimized: true` or a custom image loader (for example Cloudinary).

Using one of these with `output: 'export'` gives an error.

## Remember for interviews

- `output: 'export'` + `next build` writes the site to `out/`. The `next export` command no longer exists.
- No server means no cookies, proxy, ISR, Server Actions or default image optimization.
- SSG pages normally still run on a Next.js server, which allows ISR. A static export has no server at all.

---

Source: [Next.js Static HTML Export](https://www.geeksforgeeks.org/nextjs/next-js-static-html-export/)

Previous: [11.4 Deploying a Next.js App](04-deploying.md) | [Chapter 11 home](README.md) | Next: [11.6 Migrating from Create React App](06-migrating-from-create-react-app.md)
