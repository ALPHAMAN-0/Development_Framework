# 1.1 What Is Next.js?

> **In one line:** **Next.js** is a **React framework** that adds routing, server rendering and speed features on top of React, so you can build a full web app (front end and back end) in one project.

## Simple idea

React gives you good bricks: components. With bricks alone, you still have to plan the house, lay the pipes and wire the lights. Next.js is the builder's kit: the plan (routing), the pipes (a backend), and a factory that builds rooms before guests arrive (pre-rendering) all come in the box.

## Key points

- Next.js is **open source** and made by **Vercel**. You write normal React components, and Next.js handles the rest.
- It is a **full-stack** framework: it builds the UI (front end) and API endpoints (back end) in the same project (see [Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md)).
- **File-based routing**: folders and files become URLs, with no router setup (see [Chapter 2](../02-Routing-and-Navigation/README.md)).
- **Server-Side Rendering (SSR)**: the HTML is made on the server **at request time**. Good for SEO and fresh data.
- **Static Site Generation (SSG)**: the HTML is made **at build time** and reused for every visitor. Very fast.
- Built-in speed features: **code splitting** (each page loads only its own code), image and font optimization, and caching tools.
- **Why learn it:** one framework for front end and back end, speed features with no extra setup, used by big companies (GfG names Netflix, TikTok and Uber), and backed by Vercel with a large community.

## Example: Hello, World!

```jsx
// app/page.js
export default function Home() {
  return <h1>Hello, World!</h1>;
}
```

- The file `app/page.js` is the home page, so it shows at the root URL `/`.
- `Home` is a normal React function component that returns JSX.
- It must be the **default export**, so Next.js can find it and render it.

Output: the browser shows a heading "Hello, World!" at `http://localhost:3000`.

## How Next.js works

1. **The request arrives.** A user asks for a page. The Next.js server (running on Node.js) receives the request.
2. **The page is rendered.** Next.js picks the rendering strategy for that page: SSG (already built), SSR (build it now) or **ISR** (rebuild a static page after some time). It turns the React components into HTML (see [Chapter 5](../05-Rendering-and-Data-Fetching/README.md)).
3. **The page is delivered.** HTML, CSS and JavaScript go to the browser. The HTML shows at once, then React makes the page interactive.

**Next.js 16 note:** the latest version is **Next.js 16.5** (with React 19.2), and it needs **Node.js 20.9 or newer**. New apps use the **App Router** (the `app/` folder). Its pages and layouts are **Server Components** by default.

**Next.js 16 note:** GfG says caching is on "by default". Since Next.js 15, `fetch` results are **not** cached unless you ask for it (see [Chapter 8](../08-Performance-Optimization/README.md)).

## Remember for interviews

- React is a **library** for UI. Next.js is a **framework** built on React that adds routing, rendering and a back end.
- SSR builds the HTML on every request. SSG builds it once, at build time. ISR rebuilds static pages in the background.
- "Full-stack" means Next.js can also serve API endpoints (route handlers in `app/.../route.js`).

---

Source: [Next.js Introduction](https://www.geeksforgeeks.org/nextjs/next-js-introduction/), [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

[Chapter 1 home](README.md) | Next: [1.2 Next.js vs React](02-nextjs-vs-react.md)
