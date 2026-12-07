# 3.2 Layouts

> **In one line:** A **layout** (`layout.js`) is UI shared by many pages, like a header and a footer. It wraps the pages below it through the **`children`** prop.

## Simple idea

A shopping mall has one building, one entrance and one set of signs. The shops inside change, but the building stays. The layout is the building and each page is a shop. Walking from shop to shop does not rebuild the mall.

## Key points

- A layout is a component that takes **`children`** and places it in its UI. `children` is the page (or a nested layout) below it.
- The **root layout** (`app/layout.js`) is required. It must contain the **`<html>`** and **`<body>`** tags, and it wraps every page.
- Do not write `<head>`, `<title>` or `<meta>` by hand. Export `metadata` instead (see 9.2).
- **Nested layout**: a `layout.js` inside a folder wraps only that folder's pages, inside the root layout.
- On navigation, layouts **keep their state**, stay interactive and **do not re-render**. Only the page part changes.
- Layouts are **Server Components** by default, so they can fetch data. They cannot read `searchParams` or the pathname (the value would go stale). Use a Client Component with `useSearchParams()` or `usePathname()` for that.
- A layout inside a dynamic folder (like `app/[role]/layout.js`) also gets **`params`**, so it can change with the URL.
- Benefits: one consistent look, less repeated code, and one place to change the whole site.

## Example: root and nested layout

```jsx
// app/layout.js
import './globals.css'

export const metadata = { title: 'My App' }

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <header>Navbar</header>
        <main>{children}</main>
        <footer>Footer</footer>
      </body>
    </html>
  )
}
```

```jsx
// app/dashboard/layout.js
export default function DashboardLayout({ children }) {
  return (
    <div className="dashboard-layout">
      <aside>Dashboard Sidebar</aside>
      <section>{children}</section>
    </div>
  )
}
```

Output: `/dashboard` shows Navbar, then the sidebar next to "Dashboard Home" (from `app/dashboard/page.js`), then Footer. `/about` gets Navbar and Footer, but no sidebar.

**Next.js 16 note:** GfG's dynamic layout reads `params.role` directly. Since Next.js 15, `params` is a Promise, so make the layout `async` and write `const { role } = await params`.

## Different layouts with route groups

A **route group** is a folder name in brackets, like `(shop)`. It is left out of the URL, so it can give a group of pages its own layout:

| File | URL | Layout used |
|---|---|---|
| `app/(marketing)/about/page.js` | `/about` | `app/(marketing)/layout.js` |
| `app/(shop)/cart/page.js` | `/cart` | `app/(shop)/layout.js` |

If there is no `app/layout.js`, each group layout is a root layout with its own `<html>` and `<body>`. Moving between two root layouts causes a full page reload.

## Pages Router (older): `_app.js`

Before the App Router, a global layout was a normal component wrapped around every page in `pages/_app.js`:

```jsx
// pages/_app.js  (Pages Router, older)
import Layout from '../components/Layout'

export default function MyApp({ Component, pageProps }) {
  return (
    <Layout>
      <Component {...pageProps} />
    </Layout>
  )
}
```

GfG's version takes `{ children, Component }` and then uses `pageProps`, which is never defined. The right props are `{ Component, pageProps }`. In the App Router, `app/layout.js` replaces `_app.js`.

## Remember for interviews

- The root layout is required and must contain `<html>` and `<body>`.
- Layout vs page: a layout wraps many pages and keeps state. A page is the unique UI of one route.
- Layouts do not re-render on navigation, so they cannot read `searchParams`.
- `_app.js` (Pages Router) is replaced by `app/layout.js` (App Router).

---

Source: [Next JS Layout Component](https://www.geeksforgeeks.org/reactjs/next-js-layout-component/), [Next.js Layouts](https://www.geeksforgeeks.org/reactjs/next-js-layouts/)

Previous: [3.1 File Conventions Overview](01-file-conventions-overview.md) | [Chapter 3 home](README.md) | Next: [3.3 Templates (template.js)](03-templates.md)
