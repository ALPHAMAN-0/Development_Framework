# 4.11 Summary and Practice

## Quick summary

- **Global CSS** is imported once in the root layout (`import './globals.css'`) and styles every route. In the Pages Router (older) it goes in `_app.js`.
- **CSS Modules** (`*.module.css`) make unique class names, so styles stay inside one component. Use them as `styles.className`.
- CSS Module classes have low, equal **specificity**. When two rules tie, the CSS imported later wins. **CSS variables** (`var(--x)`) handle values that change with props.
- **Sass**: `npm install --save-dev sass`, then `.scss` / `.module.scss` files with variables, nesting and mixins. Settings go in `sassOptions`.
- **CSS-in-JS** (styled-components and others) works only in **Client Components** and needs a **style registry** built with `useServerInsertedHTML`.
- **Tailwind CSS v4** (16.5 docs): install `tailwindcss @tailwindcss/turbopack`, add `@import 'tailwindcss';` to `globals.css`, no `tailwind.config.js`. The v3 setup (`npx tailwindcss init -p`, `@tailwind base;`) is older.
- **Material UI**: install `@mui/material @emotion/react @emotion/styled`, and wrap the root layout in `AppRouterCacheProvider` and `ThemeProvider`. Event handlers and state need `'use client'`.
- **`<Image>`** from `next/image` resizes, lazy-loads and serves modern formats. `alt` is required. `width` and `height` are needed except for static imports.
- Remote images need **`images.remotePatterns`**. In Next.js 16, `priority` is deprecated (use `preload`) and `images.domains` is deprecated.
- The **`public`** folder serves files from `/` (`public/a.png` is `/a.png`), with `Cache-Control: public, max-age=0`.
- **`next/font/google`** self-hosts Google fonts: no browser requests to Google and no layout shift. The old `@next/font` package is gone.
- **`next/font/local`** loads your own font files. `src` is relative to the calling file and can be an array of weights and styles.

## Practice questions

1. You write `.title { color: red; }` in `Card.module.css` and `.title { color: blue; }` in `Hero.module.css`. Does one override the other?
   **Answer:** No. Each CSS Module gets unique class names (like `Card_title__x1` and `Hero_title__y2`), so they never clash.
2. What is wrong here? `import styles from './Button.css'` and then `className={styles.button}`.
   **Answer:** A plain `.css` file is global CSS and exports no class names, so `styles.button` does not work. Rename it to `Button.module.css`.
3. Which package do you install to use `.scss` files, and do you need to change `next.config.js`?
   **Answer:** `sass` (`npm install --save-dev sass`). No config change is needed. `sassOptions` is optional.
4. A Server Component uses `styled.button` from styled-components and throws an error. Why, and what are the fixes?
   **Answer:** Runtime CSS-in-JS works only in Client Components. Add `'use client'` (plus the style registry), or switch to CSS Modules or Tailwind.
5. Your `globals.css` has `@tailwind base; @tailwind components; @tailwind utilities;` but the project uses Tailwind v4. What should the file contain?
   **Answer:** One line: `@import 'tailwindcss';`. The three `@tailwind` lines are the Tailwind v3 (older) syntax.
6. A page passes `onClick` to an MUI `<Button>` but has no `'use client'`. What happens?
   **Answer:** It fails: a Server Component cannot pass a function to a Client Component. Move the button into a `'use client'` file.
7. `<Image src="https://cdn.example.com/a.png" alt="A" width={300} height={200} />` fails. What is missing?
   **Answer:** The host must be allowed in `next.config.js` with `images: { remotePatterns: [{ protocol: 'https', hostname: 'cdn.example.com' }] }`.
8. A file is saved at `public/docs/guide.pdf`. What URL opens it?
   **Answer:** `/docs/guide.pdf`. The word `public` is never part of the URL.
9. True or false: with `next/font/google`, each visitor's browser downloads the font from Google's servers.
   **Answer:** **False.** The font is downloaded at build time and served from your own domain.
10. `app/layout.js` calls `localFont({ src: './fonts/Brand.woff2' })`. Where must the file be?
    **Answer:** In `app/fonts/Brand.woff2`, because `src` is relative to the file that calls `localFont`.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [4.10 Custom Local Fonts](10-custom-local-fonts.md) | [Chapter 4 home](README.md) | Next chapter: [Chapter 5: Rendering and Data Fetching](../05-Rendering-and-Data-Fetching/README.md)
