# 5.10 Draft Mode

> **In one line:** **Draft Mode** lets an editor see **unpublished content** from a headless CMS on the real site, by skipping the cache and the static pages for that editor only.

## Simple idea

A shop window shows the finished display to everyone. The window designer has a key to the back room, where they can see the new display before it goes in the window. Customers keep seeing the old display until the new one is ready.

## Key points

- Static and cached pages are fast, but they do not show a draft you just saved in a CMS (Contentful, Sanity and so on). Draft Mode fixes this for editors only.
- Turning it on sets a cookie named **`__prerender_bypass`**. Requests with this cookie skip the cache: `fetch` goes straight to the CMS, and the page renders on each request.
- Other visitors keep getting the cached, static page.
- `draftMode()` comes from `next/headers` and is **async**: `const draft = await draftMode()`. It gives `isEnabled`, `enable()` and `disable()`.
- Turn it on in a **Route Handler** that checks a **secret token** known only to your app and the CMS.
- It ends when the browser closes, or when you call `disable()`.

## Steps

1. Make a secret and keep it in `.env.local` as `DRAFT_SECRET`. Set the CMS preview URL to `/api/draft?secret=<token>&slug=<slug>`.
2. The Route Handler checks the secret, enables Draft Mode and redirects to the page.
3. The page fetches as usual. In Draft Mode the fetch is not cached, so it gets the latest draft.
4. Show a banner so the editor knows it is a draft, with a way to exit.

```js
// app/api/draft/route.js
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'

export async function GET(request) {
  const { searchParams } = new URL(request.url)
  const slug = searchParams.get('slug')
  if (searchParams.get('secret') !== process.env.DRAFT_SECRET || !slug) {
    return new Response('Invalid token', { status: 401 })
  }
  const draft = await draftMode()
  draft.enable() // sets the __prerender_bypass cookie
  redirect(`/posts/${slug}`)
}
```

```jsx
// app/posts/[slug]/page.js
import { draftMode } from 'next/headers'

export default async function Post({ params }) {
  const { slug } = await params
  const { isEnabled } = await draftMode()
  const post = await fetch(`https://cms.example.com/posts/${slug}`).then((r) => r.json())
  return (
    <main>
      {isEnabled && <p>You are viewing a draft.</p>}
      <h1>{post.title}</h1>
    </main>
  )
}
```

To exit, call `(await draftMode()).disable()` in a Server Action (5.9) or a Route Handler. If you link to a disable route with `<Link>`, add `prefetch={false}`, or the prefetch clears the cookie before the editor clicks.

**Next.js 16 note:** GfG calls `draftMode()` without `await`. It is async since Next.js 15. GfG also puts App Router code (`next/headers`, `export async function GET`) in `pages/api/...` files. In the App Router, the handler lives in `app/api/draft/route.js`.

## Pages Router (older)

Turn it on in an API route with `res.setDraftMode({ enable: true })`, then read **`context.draftMode`** in `getStaticProps` to fetch the draft. GfG reads `context.preview`: that is the old **Preview Mode**, which Draft Mode replaced.

## Remember for interviews

- Draft Mode = a bypass cookie that makes static pages render at request time, for editors only.
- Protect the enable route with a secret token, or anyone could switch it on.
- App Router: `await draftMode()` from `next/headers`. Pages Router: `res.setDraftMode()` and `context.draftMode`.

---

Source: [Draft Mode Next.js](https://www.geeksforgeeks.org/reactjs/draft-mode-next-js/)

Previous: [5.9 Server Actions](09-server-actions.md) | [Chapter 5 home](README.md) | Next: [5.11 Summary and Practice](11-summary-and-practice.md)
