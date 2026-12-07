# 11.7 Summary and Practice

## Quick summary

- **TypeScript** is the default in `create-next-app`. Rename a file to `.ts`/`.tsx` and Next.js creates **`tsconfig.json`** and **`next-env.d.ts`** for you.
- `next-env.d.ts` is generated: do not edit it, and add it to `.gitignore`. `next.config.ts` is supported, typed with `NextConfig`.
- `next build` fails on type errors. **`typedRoutes: true`** turns wrong links into type errors. `PageProps<'/blog/[slug]'>` types a page's `params`.
- The **`src` folder** is optional: `src/app` (or `src/pages`), components and `proxy.js` go inside. `public/`, config files and `.env*` stay in the root.
- If `app/` exists in the root, `src/app/` is ignored. Point the `@/*` alias to `./src/*`.
- **MDX** = Markdown + JSX, set up with **`@next/mdx`**, `pageExtensions` and the required **`mdx-components.js`**.
- MDX pages are Server Components. Interactive components inside them need `'use client'`.
- Deploy options: **Node.js server** (`next build` + `next start`, all features), **Docker** (`output: 'standalone'`), **static export**, or **platforms and adapters** like Vercel.
- Secrets go in the host's env settings, never in Git. `NEXT_PUBLIC_` values are inlined at build time.
- **Static export:** `output: 'export'` + `next build` writes to **`out/`**. `next export` was removed in v14.
- A static export has no server: no cookies, proxy, ISR, Server Actions, redirects or default image optimization. Use `images.unoptimized: true` or a custom loader.
- **CRA migration:** replace `react-scripts` with `next`, turn `index.html` into `app/layout.js`, rename `REACT_APP_` to `NEXT_PUBLIC_`, start as an SPA, then move routes to `app/`.

## Practice questions

1. You add `app/page.tsx` to a JavaScript Next.js app and run `next dev`. What happens?
   **Answer:** Next.js sees a TypeScript file, installs the needed packages, and creates `tsconfig.json` and `next-env.d.ts`. You do not write the config yourself.
2. A teammate added custom types inside `next-env.d.ts`, and they keep disappearing. Why?
   **Answer:** Next.js regenerates that file on `next dev` and `next build`. Put custom types in your own file (like `types.d.ts`) and add it to the tsconfig `include` list.
3. A project has both `app/page.js` and `src/app/page.js`. Which one is used?
   **Answer:** The root **`app/page.js`**. `src/app` is ignored when `app` exists in the root.
4. Where does `public/` go in a project that uses `src/`?
   **Answer:** It **stays in the root**, like `package.json`, `next.config.js` and the `.env` files.
5. You created `app/blog/page.mdx`, but the build fails in the App Router. What file is probably missing?
   **Answer:** **`mdx-components.js`** in the project root (or in `src/`). It is required for `@next/mdx` with the App Router. Also check that `pageExtensions` includes `mdx`.
6. What is wrong with this script in a Next.js 16 project: `"export": "next build && next export"`?
   **Answer:** `next export` was **removed in v14**. Set `output: 'export'` in `next.config.js` and run only `next build`. The files go to `out/`.
7. Your static export fails because a page calls `cookies()`. Why?
   **Answer:** A static export has no server at request time, so request data like cookies does not exist. Move that logic to the client or deploy with a Node.js server.
8. You want a small Docker image. Which `next.config.js` option helps, and what do you copy afterwards?
   **Answer:** `output: 'standalone'`. After `next build`, copy `public/` and `.next/static/` into `.next/standalone/`, then run `node .next/standalone/server.js`.
9. In a migrated CRA app, `process.env.REACT_APP_API_URL` is `undefined` in the browser. How do you fix it?
   **Answer:** Rename it to **`NEXT_PUBLIC_API_URL`** (in `.env` and in the code). Only `NEXT_PUBLIC_` variables reach the browser.
10. True or false: deploying with `next build` and `next start` on your own Node.js server supports fewer features than a hosting platform.
    **Answer:** **False.** A Node.js server (or Docker) supports **all** Next.js features. Only the static export is limited.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [11.6 Migrating from Create React App](06-migrating-from-create-react-app.md) | [Chapter 11 home](README.md) | Next chapter: [Chapter 12: Practice Code Examples](../12-Practice-Code-Examples/README.md)
