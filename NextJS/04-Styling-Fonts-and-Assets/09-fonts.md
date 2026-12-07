# 4.9 Fonts with next/font

> **In one line:** **`next/font`** loads Google Fonts and local font files, **self-hosts** them with your app, and stops the text from jumping when the font arrives.

## Simple idea

Instead of phoning another shop every time a customer wants a product, you keep a copy in your own store room. It is faster, and the other shop never learns who your customers are. `next/font` keeps a copy of the font inside your app.

## Key points

- `next/font` is **built into Next.js**. There is nothing to install.
- **Google Fonts**: `import { Inter } from 'next/font/google'`. The font files are downloaded at **build time** and served from your own domain. The browser sends **no requests to Google**, which helps speed and privacy.
- **No layout shift**: Next.js adds a fallback font with matching size, so text does not jump when the real font loads.
- Call the font function at the top of a file, with options: `subsets` (like `['latin']`), `weight` (required if the font is not a **variable font**), `style`, `display` (default `'swap'`) and `variable`.
- Apply it with **`font.className`**, or use **`font.variable`** to get a CSS variable for your CSS.
- A font only applies where you use it. Use it in the **root layout** to cover the whole app. It is preloaded only on routes that use it.
- Font names with spaces use underscores: `Roboto_Mono`, `Kode_Mono`.

## Example 1: className

```jsx
// app/layout.js
import { Rochester } from 'next/font/google'
import './globals.css'

const rock = Rochester({ subsets: ['latin'], weight: '400' })

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={rock.className}>{children}</body>
    </html>
  )
}
```

Output: all text in the app shows in the Rochester handwriting font.

## Example 2: a CSS variable

```js
// app/fonts.js
import { Rochester } from 'next/font/google'

export const rock = Rochester({
  weight: '400',
  subsets: ['latin'],
  variable: '--rochester-font',
})
```

Then use `<body className={rock.variable}>` in `app/layout.js`, and `body { font-family: var(--rochester-font); }` in `globals.css`. With Tailwind v4, map it in CSS: `@theme inline { --font-sans: var(--rochester-font); }`.

**Next.js 16 note:** GfG installs the `@next/font` package. That package was removed in Next.js 15. Import from `next/font/google` or `next/font/local` instead, with no install.

## Old way: a Google Fonts `<link>`

GfG's third example pastes Google's `<link>` tags inside `next/head`. That is **Pages Router (older)** only, because `next/head` does nothing in the App Router. It also makes every visitor's browser call Google. Prefer `next/font`.

## Remember for interviews

- `next/font` self-hosts fonts: no browser requests to Google and no layout shift.
- `weight` is required for Google fonts that are not variable fonts.
- `className` applies the font directly. `variable` gives a CSS custom property.
- Load a font in the root layout to use it on every page.

---

Source: [Fonts in Next JS](https://www.geeksforgeeks.org/reactjs/fonts-in-next-js/)

Previous: [4.8 Static Files and the public Folder](08-static-file-serving.md) | [Chapter 4 home](README.md) | Next: [4.10 Custom Local Fonts](10-custom-local-fonts.md)
