# 12.2 Video Player

> **In one line:** A **video player** plays video on the page. The **`react-player`** package plays YouTube, Vimeo and plain video files with one component.

## Simple idea

`react-player` is a universal remote. Whether the show comes from YouTube, Vimeo or a file on your own server, you use the same buttons.

## Key points

- `react-player` looks at the URL and loads the right player (YouTube, Vimeo, Wistia, Mux, HLS, or an MP4 file).
- It runs in the browser, so the component needs `'use client'`.
- `controls` shows play, pause, volume and full screen. `playing`, `muted`, `loop` and `volume` control playback from your code.
- Browsers block autoplay with sound. To autoplay, also set `muted`.
- For a simple file in `public/`, the plain HTML `<video>` tag is enough. No package and no `'use client'` needed.

**Package update:** `react-player` v3 renamed the `url` prop to **`src`**. GfG's `url="..."` is the v2 API and does not work with the current version.

## What you will build

A full-width YouTube player with controls, and a plain MP4 player below it.

## Steps

1. Install the package: `npm install react-player`
2. Put a video file at `public/videos/intro.mp4` (for the second player).
3. Create `components/VideoPlayer.js`, then render it in `app/page.js`.

## Code

```jsx
// components/VideoPlayer.js
'use client' // the player runs browser-only code and handles clicks

import ReactPlayer from 'react-player'

export default function VideoPlayer() {
  return (
    <ReactPlayer
      src="https://www.youtube.com/watch?v=wWgIAphfn2U"
      controls
      style={{ width: '100%', height: 'auto', aspectRatio: '16/9' }}
    />
  )
}
```

```jsx
// app/page.js
import VideoPlayer from '@/components/VideoPlayer'

export default function Home() {
  return (
    <main>
      <h2>Next.js Video Player</h2>
      <VideoPlayer />
      {/* a local file needs no package */}
      <video src="/videos/intro.mp4" controls width={640} />
    </main>
  )
}
```

Output: a full-width YouTube player with controls, and a smaller MP4 player under it.

## How it works

- `src` is the video URL. `react-player` sees a YouTube link and loads YouTube's player inside.
- `controls` shows the player's own buttons.
- `width: '100%'`, `height: 'auto'` and `aspectRatio: '16/9'` make the player fill its box and keep its shape on any screen.
- The `<video>` tag can sit in a Server Component, because it is plain HTML with no React state.

## Try it yourself

1. Add a Play/Pause button: keep `playing` in `useState` and pass `playing={playing}`.
2. Keep a list of URLs in an array and add a "Next video" button.
3. Add the `light` prop, so only a thumbnail shows until the user clicks.

## Remember for interviews

- Players that use state, refs or browser APIs need `'use client'`.
- Autoplay works in modern browsers only when the video is `muted`.
- Own video files: use `<video>`. YouTube or Vimeo: use their `<iframe>` or a player package.

---

Source: [Why to add Video Player in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-video-player-in-nextjs/)

Previous: [12.1 Image Carousel](01-image-carousel.md) | [Chapter 12 home](README.md) | Next: [12.3 YouTube Videos](03-youtube-videos.md)
