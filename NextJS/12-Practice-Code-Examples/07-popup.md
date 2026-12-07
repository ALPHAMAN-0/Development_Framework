# 12.7 Popup (Modal)

> **In one line:** A **popup** (or **modal**) is a small box that opens on top of the page to show a message or ask for input. Here it is built with the **`reactjs-popup`** package.

## Simple idea

A popup is a waiter who steps in front of your table with an important question. You answer, the waiter steps away, and you go back to your meal. Until then, the rest of the room waits.

## Key points

- `reactjs-popup` gives one `<Popup>` component. The **`trigger`** prop is the element that opens it.
- **`modal`** shows it in the center of the screen with a dark overlay. **`nested`** lets a popup open inside another popup.
- The children can be a function that receives **`close`**, so your own button can close the popup.
- Import the CSS once: `reactjs-popup/dist/index.css`.
- It needs `'use client'` (open and close state, clicks).
- Without a package, the HTML **`<dialog>`** element with `showModal()` and `close()` gives a real modal.
- For a modal that has its own URL (like a photo opened from a feed), Next.js uses parallel and intercepting routes (see 3.7).

## What you will build

A centered **Open Popup** button. A click opens a modal with a welcome message and a **Close** button. A second version uses the native `<dialog>` element.

## Steps

1. Install the package: `npm install reactjs-popup`
2. Create `components/WelcomePopup.js` and render it in `app/page.js`.

## Code

```jsx
// components/WelcomePopup.js
'use client' // the popup opens and closes on clicks

import Popup from 'reactjs-popup'
import 'reactjs-popup/dist/index.css'

export default function WelcomePopup() {
  return (
    <Popup trigger={<button>Open Popup</button>} modal nested>
      {(close) => (
        <div style={{ padding: 20, textAlign: 'center' }}>
          <h2>Welcome!</h2>
          <p>This popup was made in Next.js with reactjs-popup.</p>
          <button onClick={close}>Close</button>
        </div>
      )}
    </Popup>
  )
}
```

```jsx
// components/DialogPopup.js (no package)
'use client' // uses a ref and click events

import { useRef } from 'react'

export default function DialogPopup() {
  const dialogRef = useRef(null)

  return (
    <>
      <button onClick={() => dialogRef.current.showModal()}>Open dialog</button>
      <dialog ref={dialogRef}>
        <p>Hello from a native dialog.</p>
        <button onClick={() => dialogRef.current.close()}>Close</button>
      </dialog>
    </>
  )
}
```

Output: the button opens a white box over a dark overlay. **Close**, a click on the overlay, or the Escape key closes it.

## How it works

- `trigger` gets a React element. `reactjs-popup` adds the click handler to it for you.
- `{(close) => ...}` is a **render function**: the package calls it and passes `close`.
- `showModal()` opens a `<dialog>` above everything with a backdrop, and Escape closes it. The browser handles focus for you.

## Try it yourself

1. Remove `modal` and add `position="right center"` to get a small tooltip-style popup.
2. Control it yourself: keep `isOpen` in `useState` and pass `open={isOpen}` and `onClose={() => setIsOpen(false)}`.
3. Open the popup by itself 3 seconds after the page loads, with `setTimeout` inside `useEffect`.

## Remember for interviews

- A modal needs state and events, so it is a Client Component.
- The native `<dialog>` element with `showModal()` is a good modal without any package.
- A modal with its own URL in Next.js = parallel routes + intercepting routes.

---

Source: [Way to add Popup in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-popup-in-nextjs/)

Previous: [12.6 Spinner Loader](06-spinner-loader.md) | [Chapter 12 home](README.md) | Next: [12.8 Date Picker](08-datepicker.md)
