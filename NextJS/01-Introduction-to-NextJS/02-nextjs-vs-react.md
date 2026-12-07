# 1.2 Next.js vs React

> **In one line:** **React** is a JavaScript **library** for building user interfaces. **Next.js** is a **framework** built on React that adds routing, server rendering and a back end.

## Simple idea

React is a car engine: strong, but you still need a body, wheels and brakes before you can drive. Next.js is the whole car built around that engine. You can still change parts, but it is ready to drive.

## Key points

- **React** was made by Facebook (now Meta). You build the UI from reusable **components**, in JavaScript or TypeScript.
- React features: **JSX** (HTML-like syntax inside JavaScript, turned into plain JavaScript by a compiler such as Babel), the **Virtual DOM** (React updates only the parts of the page that changed), and **one-way data binding** (data flows from parent to child through **props**, and a child cannot change its parent's data).
- A plain React app is usually a **single-page application (SPA)**: the browser gets an almost empty HTML file, and JavaScript builds the page. Search engines can find this harder to read, so **SEO** is weaker.
- React code can be reused for mobile apps with **React Native**.
- **Next.js** was made by Vercel. It adds **Fast Refresh** (edits show at once, and component state is usually kept), **automatic code splitting**, server rendering, **file-based routing**, **API routes** and built-in CSS support.
- Next.js **complements** React. It does not replace it: every Next.js app is a React app.

## Next.js vs React

| Point | Next.js | React |
|---|---|---|
| What it is | A **framework** built on React | A UI **library** |
| Rendering | SSR, SSG and ISR built in | Renders in the browser by default |
| Routing | Built in, from folders and files | Needs a library (React Router) |
| Back end | API endpoints in the same project | None, needs a separate server |
| SEO | Strong: HTML comes from the server | Weaker for SPAs |
| Speed features | Code splitting, image and font optimization built in | Up to you and your build tool |
| HTML entry | HTML is made for each page | Usually one `index.html` file |
| Learning | Learn React first | Easier to start |

What the browser first receives for a shop page:

```text
<!-- Plain React SPA: an empty shell, JavaScript fills it later -->
<div id="root"></div>

<!-- Next.js: the content is already in the HTML -->
<div><h1>Shoes</h1><ul><li>Running shoe</li></ul></div>
```

**Correction:** GfG says React has no server-side rendering. React does have low-level server rendering APIs (`react-dom/server`), but you must build the server, routing and data loading yourself. Next.js sets all of this up for you.

## When to use which

- **Next.js:** sites that need SEO and a fast first load (blogs, shops, news, marketing pages), personalised content, and full-stack apps where front end and back end live together.
- **React alone** (with a build tool such as Vite): a dashboard behind a login where SEO does not matter, a widget inside an existing site, or a team that already has its own back end. React also works with Redux and React Router for big data-driven SPAs.
- React's own docs now suggest starting new apps with a framework, and Next.js is one of the main choices.

## Remember for interviews

- Library vs framework: with a library, **you** call the code. A framework calls **your** code and sets the structure (folders, routing, build).
- Next.js solves React's SPA problems: slow first paint and weak SEO, because the server sends ready HTML.
- You need React knowledge to learn Next.js. Next.js is "React plus routing, rendering and a back end".

---

Source: [NextJS vs React](https://www.geeksforgeeks.org/reactjs/nextjs-vs-reactjs-which-one-to-choose/)

Previous: [1.1 What Is Next.js?](01-what-is-nextjs.md) | [Chapter 1 home](README.md) | Next: [1.3 Installing Next.js](03-installation.md)
