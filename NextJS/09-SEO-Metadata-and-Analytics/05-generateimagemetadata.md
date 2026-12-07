# 9.5 generateImageMetadata

> **In one line:** **`generateImageMetadata`** is a function you export from an image metadata file (`opengraph-image.js`, `twitter-image.js`, `icon.js` or `apple-icon.js`) to make **several images** from one file, each with its own `id`, `alt`, `size` and `contentType`.

## Simple idea

A print shop gets one order: "print this poster in blue and in green". First it writes a ticket for each version (the metadata). Then it prints each version from the same design, reading the ticket number (the `id`).

## Key points

- It returns an **array**. Each item **must** have an `id`. It can also have `alt` (text), `size` (`{ width, height }`) and `contentType` (like `'image/png'`).
- The default export (the **image function**) runs once per item and gets that item's `id`, so it can draw a different image each time.
- It can read the `params` of a dynamic route, for example to make several images for each product.
- It shows nothing on the page. It only adds image tags (like `og:image` and `og:image:width`) to the `<head>` for search engines and social apps.
- For **one** image you do not need it: export `alt`, `size` and `contentType` constants from the file instead.
- The images are drawn with **`ImageResponse`** from `next/og`, using JSX and inline CSS (flexbox).

## Example: two Open Graph images

```jsx
// app/opengraph-image.js
import { ImageResponse } from 'next/og';

const size = { width: 1200, height: 630 };

export function generateImageMetadata() {
  return [
    { id: 'blue', alt: 'Blue card', size, contentType: 'image/png' },
    { id: 'green', alt: 'Green card', size, contentType: 'image/png' },
  ];
}

export default async function Image({ id }) {
  const color = await id; // Next.js 16: id is a Promise
  return new ImageResponse(
    (
      <div style={{ display: 'flex', width: '100%', height: '100%', alignItems: 'center',
        justifyContent: 'center', fontSize: 60, color: '#fff', background: color }}>
        Next.js Image Metadata
      </div>
    ),
    size
  );
}
```

Output: the home page looks the same, but its `<head>` now has two `og:image` tags, each with its own width, height, type and alt text.

## What each function receives in Next.js 16

| Function | Receives | Type in 16 |
|---|---|---|
| `generateImageMetadata({ params })` | The route's params | A plain object |
| Image function `({ params, id })` | The route's params and one item's `id` | **Both are Promises**: `await` them |

**Next.js 16 note:** GfG's image function ignores `id` and makes only one image. In 16, the image function's `params` and `id` are Promises (they were plain values in 15), so write `await id` and `await params`. `generateImageMetadata` itself still gets a plain `params` object.

## Single image vs many images

| | One image | Many images |
|---|---|---|
| How | Export `alt`, `size`, `contentType` constants | Export `generateImageMetadata` |
| Image function gets | `params` | `params` and `id` |
| Example | One OG card for the site | Icons in two sizes, one card per color |

## Remember for interviews

- Every item needs an `id`. The image function receives it (as a Promise in 16).
- It works in `opengraph-image`, `twitter-image`, `icon` and `apple-icon` files.
- One image: export constants. Many images from one file: `generateImageMetadata`.

---

Source: [generateImageMetadata in Next.js](https://www.geeksforgeeks.org/reactjs/generateimagemetadata-nextjs/)

Previous: [9.4 Metadata Files](04-metadata-files.md) | [Chapter 9 home](README.md) | Next: [9.6 Google Analytics](06-google-analytics.md)
