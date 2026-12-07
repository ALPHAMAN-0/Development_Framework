# 11.6 Migrating from Create React App

> **In one line:** **Migrating** from **Create React App (CRA)** means replacing `react-scripts` with Next.js while you keep your React components, then adopting Next.js features step by step.

## Simple idea

When you move house, you do not rebuild your furniture. You carry it in, start living there, and rearrange one room at a time. The official guide does the same: it first runs your CRA app inside Next.js as it is, then you move to Next.js features slowly.

## Key points

- Why move: CRA renders only in the browser, so the first load is slow, there is no automatic code splitting, and data requests can form waterfalls. Next.js adds server rendering, file-based routing, streaming and built-in image, font and script optimization.
- The React team deprecated CRA for new apps in 2025, so this move is common.
- Your components, CSS and CSS Modules move over almost unchanged.
- `public/index.html` becomes the **root layout** `app/layout.js`.
- Env variables: rename **`REACT_APP_`** to **`NEXT_PUBLIC_`** (7.3).
- An image import (`import logo from './logo.png'`) gives an **object** in Next.js. Use `logo.src` in an `<img>`, or pass `logo` to `next/image`.
- CRA's `"homepage"` field becomes `basePath`. Its `"proxy"` field becomes `rewrites()`, which needs a server (not `output: 'export'`).

## Steps (official guide, short)

1. `npm uninstall react-scripts` and `npm install next@latest`.
2. Create `next.config.js` with `output: 'export'` and `distDir: 'build'`. The app starts as a static single-page app (SPA). Remove `output` later to use server features.
3. Create `src/app/layout.js`: copy the `<html>`, `<head>` and `<body>` from `index.html`, put `<div id="root">{children}</div>` in the body, and import your global CSS.
4. Make an optional catch-all route `src/app/[[...slug]]/` (2.6), so every URL reaches one page and your old router keeps working.
5. Load your old `<App />` in the browser only:

```jsx
// src/app/[[...slug]]/client.js
'use client' // App uses browser-only code (React Router, window)

import dynamic from 'next/dynamic'

const App = dynamic(() => import('../../App'), { ssr: false }) // no server render

export function ClientOnly() {
  return <App />
}
```

```jsx
// src/app/[[...slug]]/page.js
import { ClientOnly } from './client'

export function generateStaticParams() {
  return [{ slug: [''] }] // build one page for "/"
}

export default function Page() {
  return <ClientOnly />
}
```

6. Fix image imports and rename the env variables.
7. Scripts: `"dev": "next dev"`, `"build": "next build"`, `"start": "npx serve@latest ./build"`. Add `.next` and `next-env.d.ts` to `.gitignore`.
8. Clean up: delete `public/index.html`, `src/index.js`, `reportWebVitals` and `react-app-env.d.ts`.

Then move routes from React Router into `app/` folders one by one (see 8.4 for `next/dynamic`). GfG jumps straight to that end goal: `app/layout.tsx` with a `metadata` export, `app/page.tsx`, and `app/about/page.tsx` using a button from `components/`.

**Correction:** GfG runs `npx create-react-app myReactApp`, but npm names cannot contain capital letters, so use `my-react-app`. GfG also installs TypeScript globally and runs `tsc --init`. That is not needed: TypeScript is optional, and Next.js creates `tsconfig.json` itself when it finds a `.ts` or `.tsx` file (11.1).

## Remember for interviews

- CRA = client-only SPA. Next.js = server rendering + file-based routing + built-in optimizations.
- `index.html` becomes `app/layout.js`, `REACT_APP_` becomes `NEXT_PUBLIC_`, and `react-scripts` becomes `next dev`, `next build` and `next start`.
- Migrate step by step: run it as an SPA first, then move pages to the App Router.

---

Source: [Migrating from Create React App to NextJS: A Practical Guide](https://www.geeksforgeeks.org/reactjs/migrating-from-create-react-app-to-nextjs-a-practical-guide/)

Previous: [11.5 Static HTML Export](05-static-html-export.md) | [Chapter 11 home](README.md) | Next: [11.7 Summary and Practice](07-summary-and-practice.md)
