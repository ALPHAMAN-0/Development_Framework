# 3.3 Templates (template.js)

> **In one line:** A **template** (`template.js`) wraps pages like a layout, but it **remounts** on every navigation, so its state and effects start fresh each time.

## Simple idea

A layout is a whiteboard fixed to the classroom wall: what you write stays there. A template is a fresh sheet of paper handed out at the start of every lesson. The frame looks the same each time, but the old notes are gone.

## Key points

- Create `template.js` in any folder and export a component that takes `children`, just like a layout.
- It sits **between the layout and the page**: `<Layout><Template key={...}>{children}</Template></Layout>`.
- Next.js gives the template a unique **key** for its segment. When that segment changes, React throws the old template away and builds a new one.
- On navigation, Client Component **state resets**, the DOM is rebuilt and **`useEffect` runs again**.
- Changing only the search params (`?q=...`) does not remount a template.
- Templates are Server Components by default. Add `'use client'` only when you use hooks like `useEffect`.
- Use cases: run code on every page visit (logging, an enter animation), reset a form input, or show a Suspense fallback on every navigation.

## Layout vs template

| | `layout.js` | `template.js` |
|---|---|---|
| On navigation | Stays mounted, keeps state | Remounts, state resets |
| `useEffect` | Runs once | Runs on every navigation |
| Required? | The root layout is required | Always optional |
| Typical use | Header, sidebar, nav | Page-enter effects, logging, animations |

## Example

GfG's template shows a nav and gives the page a random background color each time you move between Home and About:

```jsx
// app/template.js
'use client' // needed for useEffect

import { useEffect } from 'react'
import Link from 'next/link'

export default function RootTemplate({ children }) {
  useEffect(() => {
    const colors = ['#FFE4E1', '#ADD8E6', '#90EE90']
    const pick = colors[Math.floor(Math.random() * colors.length)]
    document.body.style.backgroundColor = pick
  }, [])

  return (
    <div>
      <nav>
        <Link href="/">Home</Link> | <Link href="/about">About</Link>
      </nav>
      {children}
    </div>
  )
}
```

Output: each click on Home or About remounts the template, so the effect runs again and the background color changes. If the same code were in `layout.js`, the color would change only once, on the first load.

GfG's first example uses the same template without `'use client'` and without the effect. It just shares the nav between `/` and `/contact`, which a layout could also do.

## Remember for interviews

- Layout keeps state. Template remounts and resets state on every navigation.
- Order: `layout.js` wraps `template.js`, which wraps the page.
- A template remounts when its own segment changes, not when only the search params change.

---

Source: [template.js in Next JS](https://www.geeksforgeeks.org/reactjs/template-js-in-next-js/)

Previous: [3.2 Layouts](02-layouts.md) | [Chapter 3 home](README.md) | Next: [3.4 Loading UI (loading.js)](04-loading-ui.md)
