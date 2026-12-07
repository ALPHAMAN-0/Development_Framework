# 2.8 Navigating in Code with useRouter

> **In one line:** The **`useRouter()`** hook from `next/navigation` lets a Client Component change the page **in code**, for example after a button click or a finished form.

## Simple idea

A `<Link>` is a signpost: the user has to read it and walk. `useRouter` is a taxi driver: your code says "go to /dashboard now" at the right moment, such as right after a login succeeds.

## Key points

- Use it only in **Client Components** (the file starts with `'use client'`), because it reacts to clicks and other events in the browser.
- Import it from **`next/navigation`**. `next/router` is the **Pages Router (older)** and does not work in `app/`.
- Use **`<Link>`** for normal links. It gives a real `<a>` tag, prefetching and better accessibility. Use `useRouter` only when code must decide when or where to go.
- `router.push()` makes a **client-side** move, just like `<Link>`: no full reload.
- Never pass an untrusted URL to `push` or `replace`. A `javascript:` URL would run code on your page (an XSS attack).
- To redirect on the **server** (before the page shows), use `redirect()` instead (2.10).

## The router methods

| Method | What it does |
|---|---|
| `router.push('/path')` | Go to a page and add it to the browser history |
| `router.replace('/path')` | Go to a page without adding a history entry ("Back" skips it) |
| `router.back()` | Go back one page in history |
| `router.forward()` | Go forward one page in history |
| `router.refresh()` | Ask the server for the current route again (fresh Server Component data). Client state is kept. |
| `router.prefetch('/path')` | Load a page in the background before the user goes there |

## Example: a button that navigates

```jsx
// app/components/LoginButton.js
'use client'; // needed: the component handles a click

import { useRouter } from 'next/navigation';

export default function LoginButton() {
  const router = useRouter();

  async function handleLogin() {
    // ... check the user's details here
    router.push('/dashboard');
  }

  return <button onClick={handleLogin}>Log in</button>;
}
```

Output: after a click, the app moves to `/dashboard` without reloading the page.

## GfG's navbar example

GfG builds a `Navbar` of `<Link>`s (Home, About, Contact, Services) and a `Layout` component that it wraps around every page by hand. In the App Router, put the navbar in `app/layout.js` once:

```jsx
// app/layout.js
import Navbar from './components/Navbar';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        <main>{children}</main>
      </body>
    </html>
  );
}
```

**Correction:** GfG's navbar has `href="services"` with no leading slash. That is a relative path, so from `/about/team` it would go to `/about/services`. Write `href="/services"`. GfG also mixes a `pages/` folder with an `app/page.js` file. Pick one router: the App Router.

## Remember for interviews

- `push` adds a history entry. `replace` does not (good after a login or a form).
- `useRouter` needs `'use client'`. In a Server Component, use `redirect()` instead.
- App Router `useRouter` has no `pathname`, `query` or `asPath`. Use `usePathname()` and `useSearchParams()` (2.9).

---

Source: [Navigate Between Pages in NextJS](https://www.geeksforgeeks.org/reactjs/navigate-between-pages-in-nextjs/)

Previous: [2.7 Linking Between Pages](07-linking-between-pages.md) | [Chapter 2 home](README.md) | Next: [2.9 Getting the Current Route](09-get-current-route.md)
