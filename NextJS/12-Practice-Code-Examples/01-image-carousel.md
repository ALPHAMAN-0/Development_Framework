# 12.1 Image Carousel

> **In one line:** An **image carousel** shows several images in one spot and slides from one to the next. Here it is built with the **`react-responsive-carousel`** package.

## Simple idea

A carousel is a photo frame that changes the picture every few seconds. You can also tap the arrows or the dots to jump to the photo you want.

## Key points

- A carousel needs clicks, swipes and timers, so it must be a **Client Component** (`'use client'`).
- Keep the page a Server Component, and import the small client carousel into it.
- Put the images in `public/images/`. They are served at `/images/1.png` (see 4.8).
- `next/image` needs `width` and `height` for each image (see 3.8 and 8.1).
- Import the package's CSS once. In the App Router, a component can import global CSS from a package.

## What you will build

A box that shows three images, moves to the next one every 3 seconds, loops forever, and has arrows, dots and a caption on each slide.

## Steps

1. Install the package: `npm install react-responsive-carousel`
2. Add `1.png`, `2.png` and `3.png` to `public/images/`.
3. Create `components/ImageCarousel.js`, then render it in `app/page.js`.

## Code

```jsx
// components/ImageCarousel.js
'use client' // the carousel uses state, timers and click events

import Image from 'next/image'
import { Carousel } from 'react-responsive-carousel'
import 'react-responsive-carousel/lib/styles/carousel.min.css'

const images = ['/images/1.png', '/images/2.png', '/images/3.png']

export default function ImageCarousel() {
  return (
    <Carousel showThumbs={false} autoPlay infiniteLoop interval={3000}>
      {images.map((src, i) => (
        <div key={src}>
          <Image src={src} alt={`Image ${i + 1}`} width={800} height={400} />
          <p className="legend">Image {i + 1}</p>
        </div>
      ))}
    </Carousel>
  )
}
```

```jsx
// app/page.js
import ImageCarousel from '@/components/ImageCarousel'

export default function Home() {
  return (
    <main>
      <h2>Next.js Carousel</h2>
      <ImageCarousel />
    </main>
  )
}
```

Output: a large image with arrows and dots that slides to the next image every 3 seconds.

## How it works

- `autoPlay` with `interval={3000}` moves to the next slide every 3 seconds. `infiniteLoop` goes back to the first slide after the last one.
- `showThumbs={false}` hides the row of small thumbnails under the slider.
- `className="legend"` is a style from the package: it puts the caption on top of the image.
- GfG writes five slides by hand. Mapping over an array is shorter and easier to change.
- The page stays a Server Component. Only the carousel's code is sent to the browser.

## Try it yourself

1. Add `showStatus={false}` and `transitionTime={800}` and see what changes.
2. Fetch the image list in `app/page.js` (a Server Component) and pass it to the carousel as a prop.
3. Build a carousel without a package: keep the current index in `useState` and add Prev and Next buttons.

## Remember for interviews

- Anything with timers, swipes or clicks must live in a Client Component. Keep that component small.
- Props from a Server Component to a Client Component must be serializable (strings, numbers, arrays, plain objects).
- Use `next/image` with `width` and `height` to avoid layout shift.

---

Source: [Way to add Image Carousel in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-image-carousel-in-next-js/)

[Chapter 12 home](README.md) | Next: [12.2 Video Player](02-video-player.md)
