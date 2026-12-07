# 12.11 Summary and Practice

## Quick summary

- Every feature in this chapter uses state, effects, events or browser APIs, so it lives in a small **Client Component** (`'use client'`) that a Server Component page imports.
- **Image carousel:** `react-responsive-carousel` with `autoPlay`, `infiniteLoop`, `interval` and `showThumbs={false}`, plus `next/image` with `width` and `height`.
- **Video player:** `react-player` takes a full URL in the **`src`** prop (v3 renamed `url`). Use `<video>` for your own files. Autoplay needs `muted`.
- **YouTube:** `react-youtube` takes a **video ID**, `opts.playerVars` and events like `onReady`. Options without it: an `<iframe>`, or `YouTubeEmbed` from `@next/third-parties/google`.
- **Form validation:** compute errors from state during render, disable Submit until valid, use `<form onSubmit>` with `preventDefault()`. Always validate again on the server: **Server Action + `useActionState`**.
- **Skeleton loading:** `react-loading-skeleton` (`count`, `circle`, `SkeletonTheme`). For page loads, **`loading.js`** gives an automatic **Suspense** boundary.
- **Spinner:** `react-loader-spinner` (`Puff`, `Oval`, `TailSpin`) in Client Components only. A CSS-only spinner works in `loading.js`.
- **Popup:** `reactjs-popup` with `trigger`, `modal`, `nested` and a `close` render function. No-package option: `<dialog>` with `showModal()`.
- **Date picker:** `react-datepicker` with `selected` and `onChange`. Start with `null` to avoid a server and browser mismatch.
- **Slider:** `react-range` with a `values` **array**, `renderTrack` and `renderThumb`. No-package option: `<input type="range">`.
- Import a package's CSS once, inside the component that uses it. The App Router allows global CSS imports in any component.
- **Projects:** beginner (todo, quiz, weather), intermediate (URL shortener, blogging platform), advanced (e-commerce, real-time chat). Build, deploy and explain them.

## Practice questions

1. You build the carousel in `app/page.js` without `'use client'`. What happens?
   **Answer:** An error. The carousel uses state, effects and event handlers, which only work in Client Components. Add `'use client'` to a small carousel component and import it into the page.
2. With the latest `react-player`, `<ReactPlayer url="https://youtu.be/abc" />` shows nothing. Why?
   **Answer:** Version 3 renamed `url` to **`src`**. Write `<ReactPlayer src="..." />`.
3. A video has `autoPlay` but does not start in Chrome. What is missing?
   **Answer:** **`muted`**. Browsers only allow autoplay without sound.
4. Which prop does `react-youtube` need for `https://www.youtube.com/watch?v=sTnm5jvjgjM`?
   **Answer:** `videoId="sTnm5jvjgjM"`, the ID after `v=`, not the full URL.
5. What is the problem with validating only in the browser?
   **Answer:** Anyone can skip the browser and send a request directly. Check the data again on the server, for example in a Server Action.
6. Spot the issue: `useEffect(() => { setErrors(validate(values)) }, [values])`.
   **Answer:** It copies derived data into extra state, which costs an extra render. Compute `const errors = validate(values)` during render instead.
7. You want a skeleton while `app/products/page.js` fetches data on the server. What file do you add, and what does Next.js do with it?
   **Answer:** `app/products/loading.js`. Next.js wraps the page in a `<Suspense>` boundary and shows `loading.js` until the page is ready.
8. Why does this note start the date picker with `useState(null)` instead of `useState(new Date())`?
   **Answer:** The page is first rendered on the server. A date made there can differ from the browser's date and cause a hydration mismatch. `null` plus a placeholder avoids it.
9. In `react-range`, why is the state `useState([50])` and not `useState(50)`?
   **Answer:** `values` is always an **array**, one number per handle. `[20, 80]` gives a two-handle range.
10. True or false: a modal must always use a package.
    **Answer:** **False.** The native `<dialog>` element with `showModal()` and `close()` gives a modal, with Escape-to-close and a backdrop.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [12.10 Next.js Project Ideas](10-project-ideas.md) | [Chapter 12 home](README.md) | Next chapter: [Chapter 13: Revision and Practice](../13-Revision-and-Practice/README.md)
