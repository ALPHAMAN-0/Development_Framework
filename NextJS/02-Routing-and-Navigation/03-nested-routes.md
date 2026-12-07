# 2.3 Nested Routes

> **In one line:** A **nested route** is a URL with several parts, like `/articles/dsa/post1`, made by putting folders inside folders in `app/`.

## Simple idea

A library is split into sections, each section into shelves, and each shelf holds books. "Articles, then DSA, then post 1" is a path through that library. Nested folders give the same kind of path to your URLs.

## Key points

- Each folder adds one **segment** to the URL. Folders inside folders make deeper URLs.
- Each level needs its **own `page.js`** to be visitable. If `app/articles/dsa/` has no `page.js`, then `/articles/dsa` shows a 404, even if `/articles/dsa/post1` works.
- Parts of a route: the **root segment** (`/`), normal **segments** (`articles`, `dsa`) and the **leaf segment** (the last one).
- No router setup is needed: create the folder and the file, and the route exists.
- **Layouts nest too.** A `layout.js` inside `app/articles/` wraps every page under `/articles` (see [Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md)).
- GfG's project uses `src/app/` because it chose a `src/` folder. The routes are the same (see 11.2).

## Example: a small GeeksforGeeks site

```text
app/
  page.js                  ->  /
  articles/
    page.js                ->  /articles
    dsa/
      page.js              ->  /articles/dsa
      post1/
        page.js            ->  /articles/dsa/post1
```

```jsx
// app/articles/dsa/post1/page.js
export default function Post1() {
  return <h1>Sample post of GeeksforGeeks</h1>;
}
```

Output: `http://localhost:3000/articles/dsa/post1` shows "Sample post of GeeksforGeeks".

## Better: share the heading with a layout

GfG repeats the same green "Geeks for Geeks" heading in every page. A layout writes it once for the whole section:

```jsx
// app/articles/layout.js
export default function ArticlesLayout({ children }) {
  return (
    <section>
      <h1 style={{ color: 'green' }}>Geeks for Geeks</h1>
      {children}
    </section>
  );
}
```

Now `/articles`, `/articles/dsa` and `/articles/dsa/post1` all show the heading, and each page only adds its own content. The root layout (`app/layout.js`) wraps this layout, and this layout wraps the pages.

## Remember for interviews

- URL `/a/b/c` means the folders `app/a/b/c/` with a `page.js` at the end.
- A middle folder without `page.js` is only a path step. Visiting it gives a 404.
- Nested folders give nested layouts: the outer layout wraps the inner one, and layouts keep their state while you move between child pages.

---

Source: [Next.js Nested Routes](https://www.geeksforgeeks.org/nextjs/next-js-nested-routes/)

Previous: [2.2 Pages](02-pages.md) | [Chapter 2 home](README.md) | Next: [2.4 Dynamic Route Segments](04-dynamic-route-segments.md)
