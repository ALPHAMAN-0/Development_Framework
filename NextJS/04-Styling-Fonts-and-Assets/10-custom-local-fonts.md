# 4.10 Custom Local Fonts

> **In one line:** **`next/font/local`** loads font files that live inside your project (like `.woff2` or `.ttf`) and optimizes them the same way as Google Fonts.

## Simple idea

Sometimes the paint shop does not sell the colour you want, so you bring your own tin. The painter still does the job well. `next/font/local` is how you bring your own font file, and Next.js still handles it well.

## Key points

- Use it for brand fonts, paid fonts, or any font that is not on Google Fonts. You can also download a Google font (GfG uses **Rubik**) and host the files yourself.
- Import the default function: `import localFont from 'next/font/local'`.
- **`src`** is required. Its path is **relative to the file that calls `localFont`**, not to `public/`.
- One file: `src: './fonts/MyFont.woff2'`. Several files of one family: an array of `{ path, weight, style }` objects.
- The files can live anywhere: `app/fonts/`, a `fonts/` folder in the root, or `public/`.
- Prefer **`.woff2`** files, the smallest format. One **variable font** file covers all weights.
- The options are like Google fonts: `display`, `variable`, `fallback` and `preload`, plus `declarations` for extra `@font-face` settings.
- Apply it with `className` (or `variable`). Use it in the root layout to cover the whole app.

## Steps

1. Download the font files (GfG downloads Rubik from Google Fonts).
2. Make a `fonts` folder and move the files into it (GfG uses `src/fonts`).
3. Load the files with `localFont` in the root layout.
4. Add the font's `className` to `<body>`.
5. Run `npm run dev`.

## Example

```jsx
// app/layout.js  (font files are in app/fonts/)
import localFont from 'next/font/local'

const rubik = localFont({
  src: [
    { path: './fonts/Rubik-Regular.ttf', weight: '400', style: 'normal' },
    { path: './fonts/Rubik-Bold.ttf', weight: '700', style: 'normal' },
    { path: './fonts/Rubik-Italic.ttf', weight: '400', style: 'italic' },
  ],
  display: 'swap',
})

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={rubik.className}>{children}</body>
    </html>
  )
}
```

Output: "Hello Geeks" and all other text show in Rubik. Bold text uses the Bold file, and italic text uses the Italic file.

In GfG's project the layout is in `src/app/` and the fonts are in `src/fonts/`, so the paths start with `../fonts/`. The rule is the same: the path starts from the file that calls `localFont`.

## Remember for interviews

- `next/font/google` is for Google fonts. `next/font/local` is for your own font files.
- `src` paths are relative to the file that calls `localFont`.
- Use an array in `src` to load several weights or styles of one family.

---

Source: [Way to Add Custom Local Fonts in Next.js](https://www.geeksforgeeks.org/reactjs/how-to-add-custom-local-fonts-in-next-js/)

Previous: [4.9 Fonts with next/font](09-fonts.md) | [Chapter 4 home](README.md) | Next: [4.11 Summary and Practice](11-summary-and-practice.md)
