# 5.2 Server and Client Components

> **In one line:** **Server Components** render only on the server and send no JavaScript of their own. **Client Components** (marked with `'use client'`) also run in the browser, so they can use state, effects and events.

## Simple idea

A restaurant kitchen cooks the meal (server), and the waiter brings the finished plate. The salt and pepper stay on your table, so you can change the taste yourself (client). Most of the work happens in the kitchen.

## Key points

- In the `app/` folder, every component is a **Server Component by default**. They came with the App Router in Next.js 13.
- A Server Component can be `async`, so it can `await` data from an API or a database. Secrets stay on the server.
- Add `'use client'` at the **top of a file** (above the imports) to make a **Client Component**.
- Client Components are **still prerendered to HTML on the server** for the first load. Then the browser loads their JavaScript and **hydrates** them (attaches the event handlers).
- Server Components become the **RSC Payload**: the rendered tree, with placeholders for Client Components and their props.
- Server rendering can be **static** (build time, 5.3), **dynamic** (request time, 5.4) or **streamed** (parts sent when ready, with `loading.js` or `<Suspense>`, see 3.4).

## What each can do

| Feature | Server Component | Client Component |
|---|---|---|
| Default in `app/` | Yes | No, needs `'use client'` |
| Where it runs | Server only | Server (first HTML) and browser |
| `async` / `await` in the component | Yes | No |
| Database, private API keys | Yes, safe | No (only `NEXT_PUBLIC_` variables reach the browser) |
| `useState`, `useEffect`, `onClick` | No | Yes |
| Browser APIs (`window`, `localStorage`) | No | Yes |
| React context | No | Yes |
| Adds JavaScript to the bundle | No | Yes |

## The boundary

```jsx
// app/posts/[id]/page.js (Server Component: gets the data)
import LikeButton from '@/app/ui/like-button'

export default async function Page({ params }) {
  const { id } = await params
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`)
  const post = await res.json()
  return (
    <main>
      <h1>{post.title}</h1>
      <LikeButton initialLikes={0} />
    </main>
  )
}
```

```jsx
// app/ui/like-button.js
'use client' // needs state and a click handler
import { useState } from 'react'

export default function LikeButton({ initialLikes }) {
  const [likes, setLikes] = useState(initialLikes)
  return <button onClick={() => setLikes(likes + 1)}>{likes} likes</button>
}
```

- `'use client'` marks a **boundary**. That file, everything it imports and the components it renders directly become client code. So put it on small leaf parts (a button, a search box), not on a whole page.
- Data goes from server to client as **props**. Props must be **serializable**: strings, numbers, arrays, plain objects. Functions cannot be passed, except Server Actions (5.9).
- To show a Server Component inside a Client Component, pass it as `children`: `<Modal><Cart /></Modal>`.

**Next.js 16 note:** GfG's example here is really a Client Component (`'use client'` with `useEffect`), and it uses an object as the key (`key={post}`). As a Server Component, the same list is an `async` function that awaits `fetch` and uses `key={post.id}`.

## Remember for interviews

- `'use client'` makes a Client Component. `'use server'` does **not** make a Server Component: it marks Server Actions (5.9). Server Components need no directive.
- A Client Component is not "browser only". It is prerendered on the server too, then hydrated.
- Keep most of the tree on the server and push `'use client'` down to the leaves: less JavaScript, faster pages.

---

Source: [Server Components in Next.js](https://www.geeksforgeeks.org/reactjs/server-components-in-next-js/)

Previous: [5.1 Data Fetching Methods: An Overview](01-data-fetching-methods.md) | [Chapter 5 home](README.md) | Next: [5.3 Static Site Generation (SSG)](03-static-site-generation.md)
