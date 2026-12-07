# 9.4 Metadata Files

> **In one line:** **Metadata files** are special file names in `app/` (like `favicon.ico`, `opengraph-image.png`, `robots.js` and `sitemap.js`) that Next.js turns into the right `<head>` tags or URLs for you.

## Simple idea

You put a nameplate on your front door and a mailbox by the gate. Because they are in the expected places, visitors and the postman know what to do, with no extra instructions.

## Key points

- **Metadata** is hidden information about a page, read by browsers, search engines and social apps: title, description, author, keywords, date, favicon.
- There are two ways to add it: **config-based** (the `metadata` object or `generateMetadata`, see 9.2) and **file-based** (this topic).
- Each file can be **static** (an image or text file) or **generated with code** (a `.js` file, often using `ImageResponse` from `next/og`).
- Next.js serves the file and adds the tags (URL, type, size) automatically. In production, the URLs get a hash for caching.
- An image file in a deeper folder (like `app/blog/opengraph-image.png`) is used for that route instead of the one above it.
- Generated files are made at build time and cached, unless they use request data.

## The files

| File | Static form | Generated form | Job |
|---|---|---|---|
| `favicon` | `favicon.ico` (only in the root of `app/`) | not possible | Browser tab icon |
| `icon` | `.ico`, `.jpg`, `.jpeg`, `.png`, `.svg` | `icon.js` | App icon (any folder) |
| `apple-icon` | `.jpg`, `.jpeg`, `.png` | `apple-icon.js` | iPhone home-screen icon |
| `opengraph-image` | `.jpg`, `.jpeg`, `.png`, `.gif` (+ `opengraph-image.alt.txt`) | `opengraph-image.js` | Social preview image |
| `twitter-image` | same as `opengraph-image` | `twitter-image.js` | X (Twitter) card image |
| `robots` | `robots.txt` | `robots.js` | Crawler rules (9.1) |
| `sitemap` | `sitemap.xml` | `sitemap.js` | List of page URLs (9.1) |
| `manifest` | `manifest.json` or `manifest.webmanifest` | `manifest.js` | Web app info: name, colors, icons |

`robots`, `sitemap` and `manifest` go in the root of `app/`.

## Example: a generated icon

```jsx
// app/icon.js
import { ImageResponse } from 'next/og';

export const size = { width: 32, height: 32 };
export const contentType = 'image/png';

export default function Icon() {
  return new ImageResponse(
    (
      <div style={{ width: '100%', height: '100%', display: 'flex', alignItems: 'center',
        justifyContent: 'center', background: 'green', color: 'white', fontSize: 24 }}>
        G
      </div>
    ),
    { ...size } // draw the image at 32 x 32
  );
}
```

Output: the tab shows a green square with a white "G". Next.js adds `<link rel="icon" href="/icon?..." type="image/png" sizes="32x32">`.

## Example: a web app manifest

```js
// app/manifest.js
export default function manifest() {
  return {
    name: 'GfG Notes',
    short_name: 'Notes',
    start_url: '/',
    display: 'standalone',
    background_color: '#ffffff',
    theme_color: '#2f8d46',
    icons: [{ src: '/favicon.ico', sizes: 'any', type: 'image/x-icon' }],
  };
}
```

**Next.js 16 note:** GfG writes `robot.txt` and `robot.js`. The correct names are **`robots.txt`** and **`robots.js`**.

**Next.js 16 note:** GfG's `generateMetadata` reads `params.id` directly. Since Next.js 15, `params` is a Promise: `const { id } = await params`. In 16, a `sitemap` function gets its `id` (from `generateSitemaps`) as a Promise, and generated image files (`icon`, `opengraph-image` and the others) get `params` as a Promise too.

## Remember for interviews

- `favicon.ico` lives only in the root of `app/` and cannot be generated with code. Use `icon` for other folders or for code.
- A page's own `openGraph.images` in `metadata` wins over an `opengraph-image` file.
- Every metadata file can be static or generated with a `.js` file.

---

Source: [Metadata Files Next.js](https://www.geeksforgeeks.org/reactjs/metadata-files-next-js/)

Previous: [9.3 Dynamic Metadata for SEO](03-dynamic-metadata-for-seo.md) | [Chapter 9 home](README.md) | Next: [9.5 generateImageMetadata](05-generateimagemetadata.md)
