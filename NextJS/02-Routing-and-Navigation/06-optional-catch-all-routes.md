# 2.6 Optional Catch-All Routes

> **In one line:** An **optional catch-all segment** `[[...slug]]` (double square brackets) matches **zero or more** URL parts, so the base path with nothing after it also matches.

## Simple idea

Think of the street sorting box from 2.5 again. The optional version also takes letters that have only the street name and no house number. One box now handles the street itself and every address on it.

## Key points

- Syntax: three dots inside **double** brackets: `app/route/[[...gfg]]/page.js`.
- It matches `/route`, `/route/ads`, `/route/ads/one` and so on.
- With no extra segments, the param is **`undefined`**. Always check it before you call `.join()` or `.map()`.
- With one or more segments, it is an array of strings, just like a normal catch-all.
- Use it when one page should handle both a list (`/docs`) and any detail below it (`/docs/a/b`).

## Example

```jsx
// app/route/[[...gfg]]/page.js
export default async function Gfg({ params }) {
  const { gfg } = await params;
  return <h1>Path: /route/{gfg ? gfg.join('/') : ''}</h1>;
}
```

| URL | `gfg` | Page shows |
|---|---|---|
| `/route` | `undefined` | Path: /route/ |
| `/route/ads` | `['ads']` | Path: /route/ads |
| `/route/ads/one` | `['ads', 'one']` | Path: /route/ads/one |

Now rename the folder to `[...gfg]` (single brackets) and remove the `gfg ?` check. `/route/ads` still works, but `/route` now gives a 404, because a normal catch-all needs at least one segment.

## Catch-all vs optional catch-all

| | `[...slug]` | `[[...slug]]` |
|---|---|---|
| Brackets | Single | Double |
| Matches the base path (`/route`) | No | **Yes** |
| Segments needed | 1 or more | 0 or more |
| `slug` with no segments | (no match) | `undefined` |
| `slug` for `/route/a/b` | `['a', 'b']` | `['a', 'b']` |

**Correction:** GfG puts `[[...gfg]]` straight inside `src/app/`, next to the existing `src/app/page.js`. Both files then match `/`, and Next.js reports an error for two routes with the same URL. Either delete `app/page.js` or put the optional catch-all inside a folder (as above).

## Remember for interviews

- The only difference from a catch-all: the **base path also matches**.
- Guard against `undefined`: `slug?.join('/') ?? ''`.
- Do not put a `page.js` in the parent folder of an optional catch-all (for example `app/page.js` next to `app/[[...slug]]/`): both match the base path.

---

Source: [Next.js Optional Catch-all Routes](https://www.geeksforgeeks.org/nextjs/next-js-optional-catch-all-routes/)

Previous: [2.5 Catch-All Routes](05-catch-all-routes.md) | [Chapter 2 home](README.md) | Next: [2.7 Linking Between Pages](07-linking-between-pages.md)
