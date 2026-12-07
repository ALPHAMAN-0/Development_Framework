# 8.2 Image Optimization: Best Practices

> **In one line:** **Image best practices** are small habits with `next/image` (give the size, preload the main image, lazy load the rest, pick the right quality and format) that make pages load faster.

## Simple idea

Packing a bag for a trip: you take clothes in the right size, fold them small, and put what you need first on top. Everything else stays at the bottom until you need it.

## Key points

- **Use `<Image>`, not a plain `<img>`.** In GfG's test, a 6.9 KB PNG logo was served as a 3.5 KB WebP file.
- **Give the size.** Set `width` and `height` (or `fill`), so the space is kept and nothing jumps (no CLS).
- **Set `sizes` on responsive images.** For `fill` or CSS-sized images, `sizes` tells the browser how wide the image will be, so it picks a smaller file. Without it, the browser assumes the full screen width (`100vw`).
- **Preload the LCP image only.** The big hero image at the top is usually the **Largest Contentful Paint** element. Load it first and never lazy load it.
- **Lazy load the rest.** It is the default, so leave `loading` alone for images further down the page.
- **Blur placeholder:** `placeholder="blur"` shows a blurry preview while the image loads. Static imports get the blur data for free. Remote images need a tiny `blurDataURL`.
- **Balance quality.** The default `quality` is 75. Use less for images that matter less.
- **Pick the format.** Next.js serves WebP by default. AVIF files are smaller, but slower to make the first time.

## Example: a hero image and a responsive card

```jsx
// app/page.js
import Image from 'next/image';
import hero from './hero.jpg'; // static import: size and blur data are automatic

export default function Home() {
  return (
    <>
      <Image src={hero} alt="Students learning" preload placeholder="blur" />

      <div style={{ position: 'relative', height: '300px' }}>
        <Image
          src="/card.png"
          alt="Course card"
          fill
          sizes="(max-width: 768px) 100vw, 33vw"
          quality={60}
        />
      </div>
    </>
  );
}
```

- `preload` adds a `<link rel="preload">` to the `<head>`, so the browser fetches the hero image early.
- `sizes` says: the full width on phones, one third of the screen on wider screens.

```js
// next.config.js
module.exports = {
  images: {
    formats: ['image/avif', 'image/webp'], // AVIF first, WebP as the fallback
    qualities: [60, 75], // only these quality values are allowed
  },
};
```

**Next.js 16 note:** GfG sets `priority={true}`. `priority` is **deprecated** in 16. Use `preload` for one known LCP image, or `loading="eager"` with `fetchPriority="high"`. Do not put `preload` together with `loading` or `fetchPriority`.

**Next.js 16 note:** `images.qualities` now defaults to `[75]`. A `quality={100}` (as in GfG) is served as 75, unless you add 100 to `qualities`.

**Next.js 16 note:** GfG lists a `layout` prop (`intrinsic`, `responsive`, `fixed`). It was removed in Next.js 13. Use `width`/`height`, `fill`, `sizes` and CSS instead.

## Remember for interviews

- Preload the LCP image (do not lazy load it). Lazy load everything below it (the default).
- Without `sizes`, a `fill` image is treated as full screen width, so the browser may download a much bigger file than needed.
- In 16: `priority` became `preload`, and every `quality` value must be listed in `images.qualities`.

---

Source: [Next JS Image Optimization](https://www.geeksforgeeks.org/reactjs/next-js-image-optimization-best-practices-for-faster-loading/)

Previous: [8.1 Image Optimization](01-image-optimization.md) | [Chapter 8 home](README.md) | Next: [8.3 Code Splitting](03-code-splitting.md)
