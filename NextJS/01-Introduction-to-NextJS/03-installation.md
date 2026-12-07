# 1.3 Installing Next.js

> **In one line:** You install Next.js with the **create-next-app** command (the easy way) or by adding the `next`, `react` and `react-dom` packages yourself (**manual install**).

## Simple idea

Buying a table: you can get it ready-built, or buy flat-pack parts and screw them together. Both give the same table. create-next-app is the ready-built table, and the manual install is the flat-pack.

## Key points

- You need **Node.js 20.9 or newer** (npm comes with it). It works on macOS, Windows (also WSL) and Linux. Check with `node -v` and `npm -v`.
- **create-next-app** is the official setup tool. It works with npm, yarn, pnpm and bun.
- `--yes` skips the questions and uses the defaults: TypeScript, Tailwind CSS, ESLint, App Router, **Turbopack**, import alias `@/*` and an `AGENTS.md` file (notes for AI coding tools). No `src/` folder. Cache Components on.
- **Turbopack** is the default bundler for `next dev` and `next build` (add `--webpack` to use webpack instead).

## Way 1: create-next-app

```bash
npx create-next-app@latest
# or: yarn create next-app | pnpm create next-app | bun create next-app
```

```text
What is your project named? my-app
Would you like to use the recommended Next.js defaults?
    Yes, use recommended defaults
    No, reuse previous settings
    No, customize settings
```

"Customize settings" then asks about: TypeScript, the linter (ESLint, Biome or None), React Compiler, Tailwind CSS, a `src/` folder, Cache Components, the import alias (`@/*`), `AGENTS.md` and agent feedback. Next, it makes a folder named after the project and installs the packages. Then `cd my-app` and `npm run dev` (see 1.4).

**Settings for these notes:** pick "No, customize settings", answer **No** to TypeScript (to get `.js` files) and **No** to Cache Components, so GfG's caching examples work as shown (see [5.1](../05-Rendering-and-Data-Fetching/01-data-fetching-methods.md)).

**Next.js 16 note:** GfG shows older prompts ("Would you like to use ESLint?", "Would you like to use App Router?"). The 16.5 list has no App Router question: new apps use the **App Router**. GfG's article picks "No" for it, because its examples use the Pages Router (older).

## Way 2: manual install

Install the three packages with `npm i next@latest react@latest react-dom@latest`, then add these scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  }
}
```

Last, make an `app/` folder with `app/layout.js` (the **root layout**: required, it holds `<html>` and `<body>`) and `app/page.js` (the home page). If you forget the root layout, `next dev` creates one for you. A `public/` folder for images is optional.

## GfG's examples in the App Router

GfG's article then builds small pages with the **Pages Router (older)**. Here is where each file lives in both routers:

| GfG file (Pages Router, older) | App Router file | URL |
|---|---|---|
| `pages/index.js` | `app/page.js` | `/` |
| `pages/page1.js` | `app/page1/page.js` | `/page1` |
| `pages/dynamicpage/[id].js` | `app/dynamicpage/[id]/page.js` | `/dynamicpage/123` |

GfG reads the path with `useRouter().asPath` from `next/router`. In the App Router, use `usePathname()` from `next/navigation` (see 2.9). GfG also links with plain `<a>` tags. Use `<Link>` instead (see 2.7).

## Remember for interviews

- Next.js 16 needs Node.js **20.9+** (Node 18 is no longer supported).
- `npx create-next-app@latest my-app --yes` is the fastest start, with all defaults.
- A manual install needs three packages: `next`, `react`, `react-dom`, plus the `dev`, `build` and `start` scripts.
- `next lint` was **removed** in 16, so the `lint` script runs `eslint` directly.

---

Source: [Next.js Installation](https://www.geeksforgeeks.org/installation-guide/next-js-installation/)

Previous: [1.2 Next.js vs React](02-nextjs-vs-react.md) | [Chapter 1 home](README.md) | Next: [1.4 create-next-app and Your First Application](04-first-application.md)
