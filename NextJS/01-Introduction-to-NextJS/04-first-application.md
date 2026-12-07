# 1.4 create-next-app and Your First Application

> **In one line:** **create-next-app** is the official command-line tool (from Vercel) that builds a ready-to-run Next.js project in one command, with no setup by hand.

## Simple idea

Moving into a furnished flat: the rooms, the furniture and the light switches are already there. You only unpack your own things. create-next-app gives you a furnished project, and you start writing pages at once.

## Key points

- It saves time: the config files, the folder layout and the package install are done for you, with TypeScript, ESLint, Tailwind CSS and the App Router ready if you want them.
- The dev server runs at **`http://localhost:3000`** by default.
- **Fast Refresh**: when you save a file, the browser updates at once, without a full page reload.

## Steps

1. Check that Node.js and npm are installed: `node -v` and `npm -v` (Node.js 20.9+).
2. Create the project: `npx create-next-app@latest demo-next`.
3. Answer the prompts. Pick **"No, customize settings"** to choose each option yourself (see 1.3). These notes assume **No** to TypeScript and **No** to Cache Components (see [5.1](../05-Rendering-and-Data-Fetching/01-data-fetching-methods.md)).
4. Wait. The tool installs the packages and prints a success message.
5. Open the project: `cd demo-next`, then `code .` (VS Code).
6. Look at the starter files (below).
7. Start the dev server: `npm run dev`.
8. Open `http://localhost:3000` in the browser. Output: the Next.js welcome page.

## The starter files

The exact files depend on your answers. A JavaScript app looks about like this:

| File or folder | What it is |
|---|---|
| `app/layout.js` | The **root layout**: the `<html>` and `<body>` shell around every page |
| `app/page.js` | The **home page**, shown at `/` |
| `app/globals.css`, `app/favicon.ico` | Styles for the whole app, and the tab icon |
| `public/` | Static files (images, SVGs), served from `/` |
| `package.json` | The packages and the scripts (`dev`, `build`, `start`, `lint`) |
| `next.config.mjs` | Next.js settings (`next.config.ts` in a TypeScript app) |
| `jsconfig.json` | The `@/*` import alias (`tsconfig.json` in a TypeScript app) |
| `eslint.config.mjs` | ESLint rules |
| `AGENTS.md` | Notes that point AI coding tools to the Next.js docs |

## Edit your first page

Replace the content of `app/page.js` and save:

```jsx
// app/page.js
export default function Home() {
  return (
    <main>
      <h1>My first Next.js app</h1>
      <p>Edit app/page.js and save to see the change.</p>
    </main>
  );
}
```

Output: the browser shows the new heading right after you save, thanks to Fast Refresh.

## dev vs build vs start

| Script | Runs | When | What it does |
|---|---|---|---|
| `npm run dev` | `next dev` | While coding | Dev server with Turbopack, Fast Refresh and an error overlay. Not optimized. |
| `npm run build` | `next build` | Before you deploy | Makes an optimized production build in `.next/`. Prints each route as `○` (Static) or `ƒ` (Dynamic). |
| `npm run start` | `next start` | In production | Serves the built app. Run `build` first. |

To change the port: `npm run dev -- -p 4000`.

**Next.js 16 note:** `next dev` now writes to `.next/dev`, so dev and build can run at the same time. `next build` no longer runs the linter: run `npm run lint` yourself.

## Remember for interviews

- `next dev` is for development (fast rebuilds, not optimized). `next build` + `next start` is how you run in production.
- `next start` fails if you have not run `next build` first.
- `app/page.js` is the home page. `app/layout.js` is the required root layout.

---

Source: [Next Installation and First Application](https://www.geeksforgeeks.org/nextjs/next-js-create-next-app/)

Previous: [1.3 Installing Next.js](03-installation.md) | [Chapter 1 home](README.md) | Next: [1.5 Getting Started: A Quick Tour](05-getting-started-tour.md)
