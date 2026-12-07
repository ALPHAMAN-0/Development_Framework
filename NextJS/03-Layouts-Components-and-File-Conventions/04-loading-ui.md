# 3.4 Loading UI (loading.js)

> **In one line:** **`loading.js`** shows an instant loading UI (text, a spinner or a skeleton) while a route's content loads. It does this by wrapping the page in a React **`<Suspense>`** boundary.

## Simple idea

In a restaurant, the waiter brings bread while the kitchen cooks your meal. You know your order is coming, and you are not staring at an empty table. `loading.js` is the bread.

## Key points

- Put `loading.js` in a folder. Next.js wraps that folder's `page.js`, and the folders below it, in `<Suspense fallback={<Loading />}>`.
- The fallback shows **at once** when you navigate. When the page is ready, it is **swapped in** automatically. Sending the page in parts like this is called **streaming**.
- Without loading UI, users may think the app is frozen.
- `loading.js` takes no props. It is a Server Component by default, but it can be a Client Component.
- The layout of the same folder stays on screen and stays interactive. But `loading.js` cannot cover slow work inside that layout, because the layout sits above it.
- Navigation can be interrupted: the user can click another link before the page finishes.
- A page that is already cached may appear with no loader at all.
- For finer control, wrap single slow components in your own `<Suspense>` boundary.

## How it works

```jsx
<Layout>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</Layout>
```

## Example

GfG's first example fakes slow data with `await new Promise((r) => setTimeout(r, 5000))` in `app/page.js`. The second one loads a GitHub user from a dynamic route:

```jsx
// app/loading.js
export default function Loading() {
  return <p>Loading the user...</p>
}
```

```jsx
// app/[user]/page.js
export default async function UserPage({ params }) {
  const { user } = await params
  const res = await fetch(`https://api.github.com/users/${user}`)
  const data = await res.json()

  return (
    <div>
      <p>GitHub user: {user}</p>
      <p>Public repos: {data.public_repos}</p>
      <p>Followers: {data.followers}</p>
    </div>
  )
}
```

Output: open `/vercel`. "Loading the user..." shows first. When the fetch ends, the user's details replace it.

**Next.js 16 note:** `params` is a Promise (since Next.js 15). GfG's `const { user } = params` must become `const { user } = await params`.

## Remember for interviews

- `loading.js` = an automatic `<Suspense>` boundary around the page of its folder.
- It does not wrap the `layout.js` of the same folder, so slow data in that layout is not covered.
- Manual `<Suspense>` boundaries let different parts of one page stream in separately.

---

Source: [loading.js in Next JS](https://www.geeksforgeeks.org/reactjs/loading-js-in-next-js/)

Previous: [3.3 Templates (template.js)](03-templates.md) | [Chapter 3 home](README.md) | Next: [3.5 Not-Found Pages (not-found.js)](05-not-found-pages.md)
