# 4.7 Importing Images

> **In one line:** Show images with the **`<Image>`** component from **`next/image`**. It resizes, lazy-loads and optimizes each image for you.

## Simple idea

Picture a photo shop that prints each customer's photo at the exact size of their frame, and only when the customer arrives. No paper is wasted. `<Image>` does the same: the right size for each screen, loaded only when it is about to be seen.

## Key points

- Benefits: **smaller files** (the right size per device, modern formats like WebP), **faster pages** (lazy loading: an image loads only when it nears the screen), **visual stability** (no layout shift, good for CLS) and resizing on demand, even for remote images.
- Three ways to give `src`:
  1. A **static import** (`import logo from './logo.png'`): Next.js finds `width` and `height` itself.
  2. A **path string** to a file in `public/`, like `"/gfgLogo.png"`: you must set `width` and `height`.
  3. A **remote URL**: set `width` and `height`, and allow the host in `next.config.js` with `images.remotePatterns`.
- `alt` is required. It describes the image for screen readers and search engines.

## Main props

| Prop | Meaning |
|---|---|
| `src` | A static import, a path string or a URL |
| `alt` | Text that describes the image (required) |
| `width`, `height` | Size in pixels. Optional for static imports |
| `fill` | Fill the parent box. The parent needs `position: relative` (or fixed or absolute) |
| `preload` | Load early. For a large image at the top of the page |
| `quality` | 1 to 100 (default 75) |
| `placeholder` | `"empty"` (default) or `"blur"` while loading |

## Example

```jsx
// app/page.js
import Image from 'next/image'
import gfgLogo from '../public/gfgLogo.png'

export default function Home() {
  return (
    <>
      {/* 1. Static import: width and height are automatic */}
      <Image src={gfgLogo} alt="GfG logo (import)" />
      {/* 2. Path to a file in public/ */}
      <Image src="/gfgLogo.png" alt="GfG logo (path)" width={400} height={100} />
      {/* 3. Remote URL: the host must be allowed in next.config.js */}
      <Image
        src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/20210420155809/gfg-new-logo.png"
        alt="GfG logo (remote)"
        width={400}
        height={100}
      />
    </>
  )
}
```

```js
// next.config.js
module.exports = {
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'media.geeksforgeeks.org' }],
  },
}
```

Output: the GfG logo shows three times, once for each way of loading it.

**Next.js 16 note:** the `priority` prop that GfG lists is deprecated. Use `preload`, or `loading="eager"` to only turn off lazy loading. `images.domains` is deprecated too: use `remotePatterns`. The allowed `quality` values now default to `[75]`, so list any other values in `images.qualities`.

## Remember for interviews

- `width` and `height` are required for remote and `public/` path images, not for static imports. `fill` is the other option.
- Remote images need `images.remotePatterns` in `next.config.js`, or Next.js refuses them.
- `<Image>` lazy-loads by default. For speed tips, see 8.1 and 8.2.

---

Source: [Import image in Next.js](https://www.geeksforgeeks.org/reactjs/how-to-import-image-in-next-js/)

Previous: [4.6 Material UI](06-material-ui.md) | [Chapter 4 home](README.md) | Next: [4.8 Static Files and the public Folder](08-static-file-serving.md)
