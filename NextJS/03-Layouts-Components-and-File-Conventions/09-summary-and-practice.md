# 3.9 Summary and Practice

## Quick summary

- **File conventions** are special file names in `app/`. `page.js` makes a folder a public route. `route.js` makes an API endpoint.
- Nesting order inside one folder: **layout, template, error, loading, not-found, page**.
- A **layout** wraps pages through `children`, keeps its state and does not re-render on navigation.
- The **root layout** (`app/layout.js`) is required and must contain `<html>` and `<body>`. It replaces the Pages Router's `_app.js`.
- **Nested layouts** wrap only their folder. **Route groups** like `(shop)` give pages different layouts without changing the URL.
- A **template** is like a layout but **remounts** on every navigation, so state resets and `useEffect` runs again.
- **`loading.js`** wraps the page in a `<Suspense>` boundary and shows instant loading UI while the page **streams** in.
- **`not-found.js`** shows for unknown URLs (root file) and for `notFound()` calls (nearest file). It takes no props.
- **`error.js`** must be a Client Component. It gets `error` and `retry()` (16.3+, `reset()` still exists).
- **`global-error.js`** catches errors in the root layout and needs its own `<html>` and `<body>`.
- **Parallel routes** use `@slot` folders passed as props to the layout. **`default.js`** is a slot's fallback after a hard navigation. In Next.js 16, every slot needs one.
- Built-ins: **`<Image>`** (optimized images), **`<Link>`** (client navigation and prefetch), **`<Script>`** (strategies) and **`next/font`** (self-hosted fonts).
- In Next.js 16, `params` and `searchParams` are Promises, `middleware.js` is now `proxy.js`, and the Image `priority` prop is deprecated.

## Practice questions

1. You create `app/blog/utils.js` and `app/blog/Card.js`, but no `page.js`. Can a user visit `/blog`?
   **Answer:** No. A folder is a public route only when it has a `page.js` (or `route.js`). The other files are just colocated.
2. What is wrong with this root layout? `export default function RootLayout({ children }) { return <div>{children}</div> }`
   **Answer:** The root layout must render the `<html>` and `<body>` tags. Wrap `children` in `<html><body>...</body></html>`.
3. You render one `<Counter />` Client Component (it uses `useState`) inside `app/layout.js` and another inside `app/template.js`. You click both up to 5, then go from `/` to `/about`. Which counter resets to 0?
   **Answer:** The template's counter. The template remounts on navigation. The layout stays mounted and keeps its state.
4. `app/dashboard/layout.js` fetches slow data. Will `app/dashboard/loading.js` show while it loads?
   **Answer:** No. `loading.js` sits below the layout of the same folder, so it only covers the page and the folders below. Move the fetch into the page or wrap it in its own `<Suspense>`.
5. Spot the bug: `app/error.js` starts with `export default function Error({ error, retry }) {...}` and has no directive.
   **Answer:** It needs `'use client'` at the top. Error boundaries must be Client Components.
6. `app/layout.js` throws an error. Which file shows the fallback UI?
   **Answer:** `app/global-error.js`. `app/error.js` cannot catch errors in the layout beside it.
7. How do you show the 404 page when a blog post is missing in `app/blog/[slug]/page.js`?
   **Answer:** Import `notFound` from `next/navigation`, then `if (!post) notFound()`. The nearest `not-found.js` is shown.
8. True or false: in Next.js 16, an `@analytics` slot with only a `page.js` builds without errors.
   **Answer:** **False.** Every parallel route slot needs a `default.js` in Next.js 16, or the build fails.
9. Which Script strategy fits a chat widget that is not urgent? And which one is the default?
   **Answer:** `lazyOnload` for the chat widget. The default is `afterInteractive`.
10. An `<Image src="/logo.png" alt="Logo" />` shows an error. Why?
    **Answer:** A path string (not a static import) needs `width` and `height`, or the `fill` prop.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [3.8 Built-in Components: Image, Link, Script and Font](08-built-in-components.md) | [Chapter 3 home](README.md) | Next chapter: [Chapter 4: Styling, Fonts and Assets](../04-Styling-Fonts-and-Assets/README.md)
