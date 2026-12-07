# 1.7 Summary and Practice

## Quick summary

- **Next.js** is an open-source **React framework** by Vercel. It adds routing, server rendering and a back end to React.
- It is **full-stack**: UI pages and API endpoints live in one project.
- **SSR** makes the HTML on every request. **SSG** makes it once at build time. **ISR** rebuilds static pages after a set time.
- How it works: the request arrives, Next.js renders the page with the right strategy, and the browser gets ready HTML that React then makes interactive.
- **React** is a UI **library** (JSX, Virtual DOM, one-way data flow). A plain React SPA renders in the browser, so SEO is weaker.
- Next.js adds **file-based routing**, **Fast Refresh**, **automatic code splitting**, API routes and built-in CSS support. It complements React, it does not replace it.
- Next.js 16 needs **Node.js 20.9+**. Install with `npx create-next-app@latest` or by hand with `next`, `react` and `react-dom`.
- `--yes` gives the defaults: TypeScript, Tailwind, ESLint, App Router, Turbopack, `@/*` alias, `AGENTS.md`, Cache Components. These notes pick "customize settings" with JavaScript and Cache Components off.
- Scripts: `dev` (develop at `localhost:3000`), `build` (production build), `start` (serve the build), `lint` (`eslint`).
- `next export` (removed in v14) and `next lint` (removed in v16) no longer exist.
- The **App Router** (`app/`) is the modern router. The **Pages Router** (`pages/`, `getStaticProps`) is older but still supported.
- Only `page.js` and `route.js` make a route public. `public/` files are served from `/`.
- Your own folders (`components/`, `lib/`, `hooks/`) have no special meaning. `src/` is optional.
- Next.js has no built-in state manager, UI kit, database or login system.

## Practice questions

1. Is Next.js a library or a framework? What does it add to React?
   **Answer:** A **framework**. It adds file-based routing, server rendering (SSR, SSG, ISR), API endpoints and speed features such as code splitting.
2. A news site wants Google to read every article, and wants the first page load to be fast. Plain React SPA or Next.js?
   **Answer:** **Next.js**. The server sends ready HTML, which is better for SEO and the first load than an SPA that builds the page with JavaScript.
3. Your laptop has Node.js 18. Will `npx create-next-app@latest` give a working Next.js 16 app?
   **Answer:** No. Next.js 16 needs **Node.js 20.9 or newer**. Update Node first.
4. What URL shows the content of `app/page.js`? And of `pages/page1.js` in an old project?
   **Answer:** `app/page.js` is `/`. `pages/page1.js` is `/page1` (Pages Router).
5. You run `npm run start` right after creating a project and it fails. Why?
   **Answer:** `next start` serves a production build. You must run `npm run build` first.
6. What is wrong with this script list in a Next.js 16 project: `"export": "next export"`, `"lint": "next lint"`?
   **Answer:** Both commands were removed. Use `output: 'export'` in `next.config.js` with `next build`, and `"lint": "eslint"`.
7. What is wrong here? `<Link href="/about"><a>About</a></Link>`
   **Answer:** Since Next.js 13, `<Link>` makes the `<a>` itself. Write `<Link href="/about">About</Link>`.
8. True or false: the file `app/dashboard/Chart.js` creates the URL `/dashboard/Chart`.
   **Answer:** **False.** Only a `page.js` (or `route.js`) makes a route. `Chart.js` is safely colocated.
9. An image is saved as `public/images/logo.png`. What `src` do you use?
   **Answer:** `/images/logo.png`. The `public` part is not written.
10. In the Pages Router, which function fetches data at build time, and which on every request? What replaces them in the App Router?
    **Answer:** `getStaticProps` (build time) and `getServerSideProps` (every request). The App Router uses **async Server Components** that call `fetch`.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [1.6 Folder Structure](06-folder-structure.md) | [Chapter 1 home](README.md) | Next chapter: [Chapter 2: Routing and Navigation](../02-Routing-and-Navigation/README.md)
