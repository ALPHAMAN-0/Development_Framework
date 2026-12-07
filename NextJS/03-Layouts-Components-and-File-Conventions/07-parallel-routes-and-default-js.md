# 3.7 Parallel Routes and default.js

> **In one line:** **Parallel routes** show several pages in one layout at the same time through **slots** (`@folder`), and **`default.js`** is the fallback a slot shows when Next.js cannot tell which page belongs there.

## Simple idea

A TV news channel shows the main story in the big area and a stock ticker at the bottom. Each part changes on its own. If you switch the TV off and on, the main story comes back, but the ticker has forgotten where it was, so it shows a default screen. Slots are the screen areas. `default.js` is the default screen.

## Key points

- A **slot** is a folder whose name starts with `@`, like `@team` or `@analytics`. The parent layout receives it as a prop with the same name.
- Slots are **not part of the URL**. `app/@analytics/views/page.js` is served at `/views`.
- `children` is an implicit slot: `app/page.js` is the same as `app/@children/page.js`.
- **Soft navigation** (clicking a `<Link>`): Next.js remembers which page each slot shows, even if it does not match the new URL.
- **Hard navigation** (a reload, or typing the URL): Next.js cannot remember. Each slot that has no page for the URL shows its **`default.js`**.
- `default.js` can receive `params` (a Promise), like a page.
- Uses: dashboards, social feeds, tabs inside one area, and modals (with intercepting routes).

## Example

```text
app/
├── layout.js
├── page.js
├── default.js           -> fallback for children
├── @team/
│   ├── page.js
│   ├── default.js
│   └── settings/page.js
└── @analytics/
    ├── page.js
    └── default.js       -> shown on /settings after a reload
```

```jsx
// app/layout.js
export default function RootLayout({ children, team, analytics }) {
  return (
    <html lang="en">
      <body>
        {children}
        {team}
        {analytics}
      </body>
    </html>
  )
}
```

```jsx
// app/@analytics/default.js
export default function Default() {
  return null // or call notFound() to show a 404
}
```

Output: click a link to `/settings`. `@team` shows its settings page, and `@analytics` keeps showing its old page. Now reload `/settings`. `@analytics` has no `settings` page, so it shows its `default.js`.

**Next.js 16 note:** every slot now needs a `default.js`, or `next build` fails. To keep the old 404 behaviour, let `default.js` call `notFound()` (from `next/navigation`), or return `null` to show nothing.

GfG calls `app/default.js` "the default entry point" that shows for URLs matching no route. That is not right: unmatched URLs show `not-found.js` (3.5). `default.js` only matters for parallel route slots, including the `children` slot beside them.

## Remember for interviews

- `@folder` = a slot = a prop of the parent layout. It is not in the URL.
- Soft navigation keeps each slot's page. Hard navigation falls back to `default.js`.
- Next.js 16: a slot without `default.js` breaks the build.

---

Source: [Next JS File Conventions: default.js](https://www.geeksforgeeks.org/reactjs/next-js-file-conventions-default-js/)

Previous: [3.6 Custom Error Pages (error.js)](06-custom-error-pages.md) | [Chapter 3 home](README.md) | Next: [3.8 Built-in Components: Image, Link, Script and Font](08-built-in-components.md)
