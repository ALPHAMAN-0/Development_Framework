# 12.3 YouTube Videos

> **In one line:** The **`react-youtube`** package embeds a YouTube video through YouTube's **IFrame Player API**, so your code can control the player and react to its events.

## Simple idea

A plain YouTube embed is a TV in a shop window: people can watch, but you cannot touch it. `react-youtube` gives you the remote, so your page knows when the video starts or ends and can pause it.

## Key points

- You pass the **video ID** (the part after `v=` in the URL), not the full link.
- `opts` sets `width`, `height` and `playerVars`, which are YouTube's own settings (`autoplay`, `controls`, `start` and more).
- Events: `onReady`, `onPlay`, `onPause`, `onEnd`. In each one, `event.target` is the YouTube player, with methods like `playVideo()` and `pauseVideo()`.
- It needs `'use client'` (events and a browser-only API).
- Options without this package: a plain `<iframe src="https://www.youtube.com/embed/VIDEO_ID">`, or `YouTubeEmbed` from **`@next/third-parties/google`** (experimental, loads faster).

## What you will build

A centered YouTube video, 640 by 390 pixels, that does not autoplay and is paused when the player is ready.

## Steps

1. Install the package: `npm install react-youtube`
2. Create `components/YouTubeVideo.js`, then render it in `app/page.js` with a video ID.

## Code

```jsx
// components/YouTubeVideo.js
'use client' // listens to player events in the browser

import YouTube from 'react-youtube'

const opts = {
  width: '640',
  height: '390',
  playerVars: { autoplay: 0 }, // 1 = start playing on load
}

export default function YouTubeVideo({ videoId }) {
  const onReady = (event) => {
    event.target.pauseVideo() // event.target is the YouTube player
  }

  return <YouTube videoId={videoId} opts={opts} onReady={onReady} />
}
```

```jsx
// app/page.js
import YouTubeVideo from '@/components/YouTubeVideo'

export default function Home() {
  return (
    <main style={{ display: 'grid', placeItems: 'center', gap: 20 }}>
      <h2>Next.js YouTube Video</h2>
      <YouTubeVideo videoId="sTnm5jvjgjM" />
    </main>
  )
}
```

Output: the page shows the title and the YouTube player in the center, ready to play.

## How it works

- `videoId` tells the component which video to load. The page passes it as a prop, which is fine because a string is serializable.
- `opts` is defined outside the component, so it is not created again on every render.
- `onReady` runs once the player has loaded. GfG uses it to pause the video. That only makes a difference if you set `autoplay: 1`.

## Try it yourself

1. Add `onEnd={() => alert('Video finished')}`.
2. Save `event.target` in a `useRef` inside `onReady`, then add your own Play button that calls `playerRef.current.playVideo()`.
3. Swap in `<YouTubeEmbed videoid="sTnm5jvjgjM" height={400} />` from `@next/third-parties/google` and compare the load speed.

## Remember for interviews

- `react-youtube` takes a video ID. `react-player` (12.2) takes a full URL.
- `playerVars` holds YouTube's own player settings.
- Many embeds slow a page down. Lazy-load them (`loading="lazy"` on an iframe) or use `YouTubeEmbed` ([Chapter 8](../08-Performance-Optimization/README.md)).

---

Source: [Way to add Youtube Videos in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-youtube-videos-in-next-js/)

Previous: [12.2 Video Player](02-video-player.md) | [Chapter 12 home](README.md) | Next: [12.4 Form Validation](04-form-validation.md)
