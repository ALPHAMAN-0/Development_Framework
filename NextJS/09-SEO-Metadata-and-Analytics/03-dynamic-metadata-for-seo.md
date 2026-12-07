# 9.3 Dynamic Metadata for SEO

> **In one line:** **Dynamic metadata** is page-specific metadata (title, description, social preview) built from the page's own data, usually with `generateMetadata` in a dynamic route like `app/blog/[slug]/page.js`.

## Simple idea

A newspaper prints its own headline and summary on each article, not one headline for the whole paper. Search engines and social apps read those to decide how to show each link.

## Key points

- Every blog post, product or profile page should have a **unique** title and description. The same metadata on every page looks like duplicate content.
- Common SEO fields:
  - `title` and `description`: shown in search results and the browser tab.
  - **`openGraph`**: the link preview on Facebook, LinkedIn and chat apps.
  - **`twitter`**: the card on X (Twitter), for example `card: 'summary_large_image'`.
  - **`alternates.canonical`**: the preferred URL of the page, to avoid duplicates.
  - **`robots`**: whether search engines may index the page and follow its links.
- How it works: a page is requested, `generateMetadata` runs, its tags go into the HTML, and crawlers read them. Check with **View Page Source** (Ctrl+U).
- Set **`metadataBase`** (your site URL) in the root layout, so relative URLs like `/og.png` become full URLs.
- Metadata merges **shallowly**: a page's `openGraph` replaces the layout's whole `openGraph` object.

## Example: one blog post, its own metadata

```jsx
// app/blog/[slug]/page.js
const posts = {
  'nextjs-guide': { title: 'Complete Next.js Guide', description: 'Learn the App Router.' },
  'react-hooks': { title: 'React Hooks Explained', description: 'useState, useEffect and more.' },
};

export async function generateMetadata({ params }) {
  const { slug } = await params;
  const post = posts[slug];
  return {
    title: post?.title ?? 'Blog',
    description: post?.description ?? 'Blog post',
    alternates: { canonical: `/blog/${slug}` },
    openGraph: { title: post?.title, images: ['/og-blog.png'] },
  };
}

export default async function BlogPost({ params }) {
  const { slug } = await params;
  return <h1>{posts[slug]?.title}</h1>;
}
```

```jsx
// app/layout.js (only the metadata part)
export const metadata = {
  metadataBase: new URL('https://example.com'),
  twitter: { card: 'summary_large_image' },
};
```

Output: `/blog/nextjs-guide` has the title "Complete Next.js Guide", its own description, a canonical link `https://example.com/blog/nextjs-guide` and `og:` tags. `/blog/react-hooks` gets different ones.

With real data, call the same `fetch` in `generateMetadata` and in the page. It is memoized, so the API is called only once. For a database call, wrap the function in React's `cache()`.

## Static vs dynamic metadata

| | Static `metadata` | Dynamic `generateMetadata` |
|---|---|---|
| Values | Fixed in the code | Built from params or fetched data |
| Per request | Always the same | Different for each page |
| Best for | Home, About, Contact | Blogs, products, docs, profiles |
| Updates | By hand | Follow the content automatically |

**Next.js 16 note:** For dynamic pages, Next.js can **stream** the metadata after the first part of the page. Bots that cannot run JavaScript (like Facebook's) still get it inside `<head>`.

**Next.js 16 note:** With **Cache Components** on, if `generateMetadata` reads `params`, `searchParams` or uncached data while the rest of the page is fully static, Next.js raises an error. Cache the data with `'use cache'`, or mark the page as dynamic on purpose.

## Remember for interviews

- Unique title and description per page, plus Open Graph and Twitter fields for link previews.
- `alternates.canonical` names the main URL. `metadataBase` turns relative URLs into full ones.
- Nested objects like `openGraph` are replaced, not merged, by a child segment.

---

Source: [Dynamic Metadata for SEO in Next.js](https://www.geeksforgeeks.org/nextjs/dynamic-metadata-for-seo-in-next-js/)

Previous: [9.2 The Metadata API and generateMetadata](02-generatemetadata.md) | [Chapter 9 home](README.md) | Next: [9.4 Metadata Files](04-metadata-files.md)
