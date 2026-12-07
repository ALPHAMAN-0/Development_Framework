# 9.1 SEO Basics: Semantic HTML, Sitemaps and robots.txt

> **In one line:** **SEO** (Search Engine Optimization) helps search engines find and understand your pages: **semantic HTML** explains each page, a **sitemap** lists your pages, and **robots.txt** tells crawlers where they may go.

## Simple idea

Think of a library. Semantic HTML is the chapter titles and contents page inside each book. The sitemap is the library catalog that lists every book. robots.txt is the sign on the staff-only door: "visitors, not this way".

## Key points

- Good SEO means more visibility in search results, better indexing and more free (**organic**) visitors.
- Next.js helps SEO because pages are rendered on the server: crawlers get full HTML, not an empty page.
- **Semantic elements** say what each part of the page is: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`. They also help screen readers.
- **Sitemap:** `app/sitemap.js` makes the URL **`/sitemap.xml`**. It helps crawlers find new, deep or rarely linked pages, which matters most on large sites.
- **robots.txt:** `app/robots.js` makes **`/robots.txt`**. It allows or blocks paths for crawlers and can point to the sitemap.
- Both files go in the **root** of `app/`. You can also write them by hand as `app/sitemap.xml` and `app/robots.txt` (more in 9.4).

## Example: a semantic page

```jsx
// app/page.js
import Link from 'next/link';

export default function Home() {
  return (
    <>
      <header><h1>Next.js SEO Guide</h1></header>
      <nav>
        <Link href="/">Home</Link> <Link href="/blog">Blog</Link>
      </nav>
      <main>
        <section><h2>Why Semantic HTML?</h2></section>
        <article><h3>Semantic HTML in Next.js</h3></article>
        <aside>SEO tip: a clear structure helps crawlers.</aside>
      </main>
      <footer>© 2026 GeeksforGeeks</footer>
    </>
  );
}
```

GfG uses `<a href>` for these menu links. Inside the app, use `<Link>`: it still renders an `<a>` that crawlers follow, and it adds fast client-side navigation.

## Example: sitemap and robots

```js
// app/sitemap.js
export default function sitemap() {
  return [
    { url: 'https://example.com', lastModified: '2026-01-15' },
    { url: 'https://example.com/blog', lastModified: '2026-01-15' },
  ];
}
```

```js
// app/robots.js
export default function robots() {
  return {
    rules: { userAgent: '*', allow: '/', disallow: '/admin' },
    sitemap: 'https://example.com/sitemap.xml',
  };
}
```

Output: `/sitemap.xml` shows an XML list of the two URLs. `/robots.txt` shows `User-Agent: *`, `Allow: /`, `Disallow: /admin` and the `Sitemap:` line.

**Next.js 16 note:** With Cache Components on (the default for new apps), a sitemap that uses `lastModified: new Date()` is rebuilt on every request. Use fixed dates, as above, or `'use cache'` to prerender it.

## Semantic HTML vs sitemap vs robots.txt

| | Semantic HTML | Sitemap | robots.txt |
|---|---|---|---|
| Job | Explains what the content means | Lists the important URLs | Says which paths crawlers may visit |
| Focus | Content structure | Page discovery | Crawl control |
| In Next.js | Elements in your JSX | `app/sitemap.js` gives `/sitemap.xml` | `app/robots.js` gives `/robots.txt` |

Together: robots.txt lets the crawler in and points to the sitemap, the sitemap shows it every page, and semantic HTML helps it understand each page.

## Remember for interviews

- Semantic HTML is for understanding, the sitemap is for discovery, robots.txt is for crawl control.
- `app/sitemap.js` and `app/robots.js` export a default function. Next.js turns the result into `sitemap.xml` and `robots.txt`.
- robots.txt is a polite request, not a lock. Protect private pages with authentication.

---

Source: [Role of semantics, sitemap and robots.txt in SEO](https://www.geeksforgeeks.org/web-tech/role-of-semantics-sitemap-and-robots-txt-in-seo/)

[Chapter 9 home](README.md) | Next: [9.2 The Metadata API and generateMetadata](02-generatemetadata.md)
