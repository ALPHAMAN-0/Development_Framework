# 4.5 Tailwind CSS

> **In one line:** **Tailwind CSS** is a **utility-first** CSS framework: you style elements with small ready-made classes like `p-8`, `text-3xl` and `text-green-600`, written straight in your JSX.

## Simple idea

Instead of sewing a new outfit for every event, you keep a box of standard pieces: a red shirt, blue jeans, a black belt. You mix them for each look. Tailwind classes are the standard pieces, and your `className` is the outfit.

## Key points

- Each class does one small job (`flex`, `mt-4`, `bg-gray-100`). You combine many of them in `className`.
- No separate CSS file per component. Only the classes you use end up in the final CSS.
- `create-next-app` can set Tailwind up for you. With `--yes` it is on by default.
- The Next.js 16.5 docs use **Tailwind CSS v4**: one `@import 'tailwindcss';` line and **no `tailwind.config.js`**. You change the theme in CSS with `@theme`.
- Tailwind is plain CSS in the end, so it works in Server Components too.

## Steps: add Tailwind v4 to an app

1. Install Tailwind and its Turbopack loader: `npm install -D tailwindcss @tailwindcss/turbopack`.
2. Add the loader to `next.config.js`:

```js
// next.config.js
module.exports = {
  turbopack: {
    rules: {
      '*.css': { loaders: ['@tailwindcss/turbopack'] },
    },
  },
}
```

3. Put one line in `app/globals.css`: `@import 'tailwindcss';`
4. Import `./globals.css` in `app/layout.js` (see 4.1).
5. Use the classes, then run `npm run dev`:

```jsx
// app/page.js
export default function Home() {
  return (
    <div className="min-h-screen bg-gray-100 p-8">
      <h1 className="text-3xl font-bold text-green-600">Hello Geeks!</h1>
      <p className="mt-4 text-lg text-gray-700">
        Tailwind CSS is successfully installed in Next.js.
      </p>
    </div>
  )
}
```

Output: "Hello Geeks!" in big, bold green text on a light grey page, with a grey line of text below.

**Next.js 16 note:** GfG installs `tailwindcss @tailwindcss/postcss postcss` and puts `export default { plugins: { '@tailwindcss/postcss': {} } }` in `postcss.config.mjs`. That still works (Turbopack reads PostCSS config files), and it is the setup to use with webpack (`next build --webpack`). But Turbopack is now the default bundler, so the 16.5 docs use the `@tailwindcss/turbopack` loader shown above.

## Tailwind v4 vs v3 (older)

| | v4 (Next.js 16.5 docs) | v3 (older) |
|---|---|---|
| Install | `tailwindcss @tailwindcss/turbopack` (or `@tailwindcss/postcss`) | `tailwindcss@^3 postcss autoprefixer`, then `npx tailwindcss init -p` |
| Config file | Not needed. Theme goes in CSS with `@theme` | `tailwind.config.js` with a `content` list of files to scan |
| Global CSS | `@import 'tailwindcss';` | `@tailwind base;` `@tailwind components;` `@tailwind utilities;` |

Many older tutorials show the v3 setup. Use v3 only if you must support very old browsers.

## Remember for interviews

- Tailwind is utility-first: many tiny classes instead of custom CSS rules.
- v4 needs just `@import 'tailwindcss';`. v3 needed `tailwind.config.js` and three `@tailwind` lines.
- Import the global CSS file in the root layout, or no Tailwind class will work.

---

Source: [Install & Setup Tailwind CSS with Next.js](https://www.geeksforgeeks.org/nextjs/install-setup-tailwind-css-with-next-js/)

Previous: [4.4 CSS-in-JS](04-css-in-js.md) | [Chapter 4 home](README.md) | Next: [4.6 Material UI](06-material-ui.md)
