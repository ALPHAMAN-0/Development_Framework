# 8.1 Image Optimization

> **In one line:** The **`<Image>` component** from `next/image` is an `<img>` tag with built-in **image optimization**: it resizes images, serves modern formats, lazy loads them and stops the page from jumping.

## Simple idea

A photo lab gets one big photo from you. For each customer it prints the right size on lighter paper, and only when the customer reaches that page of the album. It also hangs an empty frame of the right size first, so nothing moves when the photo arrives.

## Key points

- Import it with `import Image from 'next/image'`. Like `<img>`, it needs `src` and `alt`.
- **Size optimization:** Next.js resizes each image for the device and serves a modern format like **WebP** when the browser supports it.
- **Lazy loading by default:** an image loads only when it comes near the screen (`loading="lazy"`). `loading="eager"` loads it at once.
- **No layout shift:** `width` and `height` give the **aspect ratio**, so the browser keeps the space free until the image arrives.
- `width` and `height` are needed unless the image is **statically imported** (Next.js reads the size from the file) or uses **`fill`**.
- The optimized file comes from a URL like `/_next/image?url=/gfgg.png&w=640&q=75` (`w` = width, `q` = quality).
- It helps the three **Core Web Vitals**: **LCP** (how fast the biggest item shows), **INP** (how fast the page reacts to a click) and **CLS** (how much the page jumps).

## Example: a fixed-size image and a fill image

```jsx
// app/page.js
import Image from 'next/image';

export default function Home() {
  return (
    <>
      <Image src="/gfgg.png" alt="GfG logo" width={500} height={550} />

      <div style={{ position: 'relative', width: '100%', height: '400px' }}>
        <Image src="/banner.png" alt="Banner" fill style={{ objectFit: 'cover' }} />
      </div>
    </>
  );
}
```

- Both files live in `public/`, so `src` starts with `/` (see [Chapter 4](../04-Styling-Fonts-and-Assets/README.md)).
- With **`fill`**, the image fills its parent. The parent needs `position: relative` (or `fixed`, `absolute`) and a size.
- `objectFit` sets how it fits: `contain` (whole image, may leave gaps), `cover` (fills, may crop), `fill` (stretches), `none` (original size).

**Remote images** (from another website) need `width`/`height` or `fill`, and the host must be allowed:

```js
// next.config.js
module.exports = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'media.geeksforgeeks.org', pathname: '/wp-content/**' },
    ],
  },
};
```

## Main props

| Prop | What it does |
|---|---|
| `src`, `alt` | Path or URL, and a text description (both required) |
| `width`, `height` | Size in pixels, used for the aspect ratio |
| `fill` | Fill the parent box instead of a fixed size |
| `loading` | `lazy` (default) or `eager` |
| `preload` | Load the main (LCP) image first (see 8.2) |
| `placeholder`, `blurDataURL` | `empty` (default) or `blur` while loading |
| `quality` | 1 to 100, default 75 |
| `sizes` | How wide the image is on screen at each breakpoint |
| `unoptimized`, `loader` | Skip optimization, or use your own image service |

**Next.js 16 note:** GfG uses `priority`. It is **deprecated** in 16: use `preload`, or `loading="eager"`. `onLoadingComplete` is deprecated: use `onLoad`. `images.domains` is deprecated: use **`images.remotePatterns`**. `next/legacy/image` is deprecated too.

## Remember for interviews

- `next/image` = resizing + modern format (WebP) + lazy loading + no layout shift, with no setup.
- Remote images need `width`/`height` (or `fill`) and a matching entry in `images.remotePatterns`.
- A statically imported image gets `width`, `height` and blur data for free.

---

Source: [Next.js Image Optimization](https://www.geeksforgeeks.org/nextjs/next-js-image-optimization/)

[Chapter 8 home](README.md) | Next: [8.2 Image Optimization: Best Practices](02-image-optimization-best-practices.md)
