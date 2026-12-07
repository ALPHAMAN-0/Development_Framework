# 9.2 The Metadata API and generateMetadata

> **In one line:** The **Metadata API** fills a page's `<head>` (title, description and more): export a static **`metadata`** object, or an async **`generateMetadata`** function when the values depend on data.

## Simple idea

Every item in a shop has a label with its name and a short description. Normal items get a printed label (static `metadata`). A custom order gets a label written by hand when the order comes in (`generateMetadata`).

## Key points

- Export `metadata` or `generateMetadata` from a **`layout.js`** or **`page.js`**. Next.js turns it into `<title>` and `<meta>` tags.
- Both work only in **Server Components**. A `'use client'` page cannot export metadata: keep the page on the server and move the interactive part into a child Client Component.
- You cannot export **both** from the same file.
- `generateMetadata({ params, searchParams }, parent)`: `params` holds the dynamic route values, `searchParams` holds the query string like `?name=gfg` (pages only), and `parent` is the parent's metadata.
- `params` and `searchParams` are **Promises**, so `await` them.
- Metadata is merged from the root layout down to the page. A deeper file replaces the same key.
- Use plain `metadata` when nothing depends on the request. `fetch` calls in `generateMetadata` are **memoized**, so the page can fetch the same data without a second request.
- Two tags are always added for you: `<meta charset>` and `<meta name="viewport">`.

## Example: a title template and generateMetadata

```jsx
// app/layout.js
export const metadata = {
  title: { template: '%s | GeeksforGeeks', default: 'GeeksforGeeks' },
  description: 'Learn Next.js step by step',
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

```jsx
// app/course/page.js
export async function generateMetadata({ searchParams }) {
  const { name } = await searchParams; // a Promise since Next.js 15
  const course = name ?? 'Course';
  return {
    title: course,
    description: `Course name is ${course}`,
  };
}

export default function Course() {
  return <h1>Course Page</h1>;
}
```

Output: `/course?name=Python` has the tab title "Python | GeeksforGeeks". `app/page.js` is in the same segment as the root layout, so the template does not touch the home page's title.

## Title options

- `title: 'About'`: a plain title.
- `title: { default: 'Acme' }` in a layout: the fallback for child pages that set no title.
- `title: { template: '%s | Acme', default: 'Acme' }` in a layout: a child title `'About'` becomes "About | Acme". A `default` is required with a template.
- `title: { absolute: 'About' }`: ignores the parent's template.

**Pages Router (older):** a page put tags in `<Head>` from `next/head`. `next/head` does **not** work in the App Router. Use the Metadata API.

GfG puts the course page in a dynamic folder, `app/[course]/page.js`. It works, but a plain `app/course/` folder is clearer for the URL `/course`.

## Remember for interviews

- `metadata` (static object) vs `generateMetadata` (async function): same result, Server Components only, never both in one file.
- `params` and `searchParams` are Promises. `searchParams` is only given to pages.
- `title.template` applies to **child** segments, not to the page in the layout's own folder.

---

Source: [Next.js Functions: generateMetadata](https://www.geeksforgeeks.org/reactjs/next-js-functions-generatemetadata/)

Previous: [9.1 SEO Basics: Semantic HTML, Sitemaps and robots.txt](01-seo-semantics-sitemap-robots.md) | [Chapter 9 home](README.md) | Next: [9.3 Dynamic Metadata for SEO](03-dynamic-metadata-for-seo.md)
