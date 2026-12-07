# 11.3 MDX

> **In one line:** **MDX** is **Markdown + JSX**: you write normal Markdown and can drop React components into it. Next.js supports it with the **`@next/mdx`** package.

## Simple idea

Markdown is a plain letter. MDX is a letter where you can also glue in a working gadget, like a button or a chart. You write the text the easy way and still get interactive parts.

## Key points

- **Markdown** is a light way to format text: `# Heading`, `**bold**`, `_italics_`, `> quote`. It turns into HTML. MDX is a **superset** of Markdown.
- Good for blogs, documentation and portfolios.
- Install: `npm install @next/mdx @mdx-js/loader @mdx-js/react @types/mdx`.
- In `next.config.mjs`, wrap the config with `createMDX()` and add `md` and `mdx` to **`pageExtensions`**.
- An **`mdx-components.js`** file in the project root (or in `src/`) is **required** for the App Router. It can also map Markdown tags to your own styled components.
- `app/about/page.mdx` becomes the `/about` route. You can also import an `.mdx` file into a normal page and render it like a component.
- Next.js supports local MDX files and remote MDX fetched on the server. Frontmatter is not supported by default: add a remark plugin such as `remark-frontmatter`.

## Setup

```js
// next.config.mjs
import createMDX from '@next/mdx'

const nextConfig = {
  pageExtensions: ['js', 'jsx', 'md', 'mdx', 'ts', 'tsx'],
}

const withMDX = createMDX({}) // remark and rehype plugins go here

export default withMDX(nextConfig)
```

```jsx
// mdx-components.js (required, in the project root)
const components = {
  h1: ({ children }) => <h1 style={{ color: 'green' }}>{children}</h1>,
}

export function useMDXComponents() {
  return components
}
```

```mdx
{/* app/about/page.mdx */}
import MyComponent from '@/components/MyComponent'

# Welcome to MDX

This is some **bold** and _italics_ text.

> A blockquote

<MyComponent />
```

Output: `/about` shows a green heading, the formatted text, a quote and the React component.

MDX pages are **Server Components** by default. GfG's `MyComponent` has a button with `onClick`, so `components/MyComponent.js` needs `'use client'` at the top.

**Correction:** GfG says MDX stands for "Multidimensional Expressions". That is a different thing (a query language for data cubes). Here MDX means Markdown + JSX. GfG also styles the page with a `<style jsx-global>` block inside the MDX file. Styled JSX only works in Client Components, so style MDX with global CSS or through `mdx-components.js`.

**Next.js 16 note:** with Turbopack (the default), give remark and rehype plugins as strings, for example `createMDX({ options: { remarkPlugins: ['remark-gfm'] } })`.

## Remember for interviews

- MDX = Markdown + JSX. Use it for content-heavy pages that need a few components.
- `mdx-components.js` is required for `@next/mdx` in the App Router.
- `pageExtensions` must include `mdx`, or `.mdx` files do not become pages.
- Interactive components inside MDX still need `'use client'`.

---

Source: [MDX in Next JS](https://www.geeksforgeeks.org/reactjs/mdx-in-next-js/)

Previous: [11.2 The src Directory](02-src-directory.md) | [Chapter 11 home](README.md) | Next: [11.4 Deploying a Next.js App](04-deploying.md)
