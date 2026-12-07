# 1.6 Folder Structure

> **In one line:** A Next.js project follows **conventions**: a few folder and file names have a special meaning (`app/`, `public/`, `next.config.js`), and you organize everything else as you like.

## Simple idea

A house has some rooms with a fixed job: the kitchen must have the water pipes, and the front door must face the street. The other rooms you can use as you wish. In Next.js, `app/` and `public/` are the fixed rooms, and `components/` or `lib/` are rooms you name yourself.

## Key points

- `app/` holds your routes (App Router). Folders become URL parts, but only a `page.js` or `route.js` file makes a route public.
- So other files can safely live inside `app/` (**colocation**): a `Button.js` next to a `page.js` never becomes a URL.
- `public/` files are served from the root URL: `public/logo.png` is `/logo.png`.
- Next.js does not care about your own folders (`components/`, `lib/`, `hooks/`...). They are just a tidy habit.

## Top-level files and folders

| Name | What it is |
|---|---|
| `app/` | Routes, layouts and pages (App Router) |
| `pages/` | Routes in the **Pages Router (older)** |
| `public/` | Static files: images, icons, `robots.txt` |
| `src/` | Optional folder that holds `app/` and your code, apart from config files (see 11.2) |
| `next.config.js` (or `.mjs`, `.ts`) | Next.js settings |
| `package.json` | Packages and scripts |
| `eslint.config.mjs` | ESLint rules (flat config) |
| `jsconfig.json` / `tsconfig.json` | Import alias `@/*` (and TypeScript settings) |
| `.env.local` | Secret keys and settings, never committed to git (see 7.3) |
| `proxy.js` | Optional code that runs before each request (formerly `middleware.js`, see 6.7) |
| `.next/` | Build output and dev cache. Made by Next.js, safe to delete (see 10.7). |
| `node_modules/` | Installed packages |

## Special files inside app/ (at a glance)

| File or folder | Job |
|---|---|
| `page.js` | The UI of a route, makes it public |
| `layout.js` | Shared UI around pages, keeps its state |
| `loading.js` | Loading fallback (a Suspense boundary) |
| `error.js` / `not-found.js` | Error page / 404 page |
| `route.js` | An API endpoint |
| `template.js` / `default.js` | A layout that remounts / a fallback for parallel routes |
| `[slug]`, `(group)`, `_private`, `@slot` | Dynamic segment, route group (not in URL), private folder (not routed), parallel route slot |

Details are in [Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md).

## A recommended layout

GfG suggests these extra folders (inside `src/` if you use it):

```text
my-app/
  .env.local       secret settings (in the project root)
  public/          static files
  src/
    app/           routes
    components/    reusable UI parts
    hooks/         custom React hooks
    lib/           helpers and third-party setup
    services/      API, database and auth calls
    utils/         small helper functions
    styles/        global styles and CSS Modules
    assets/        images and fonts that you import
```

GfG's steps: open the project (`code .`), create these folders, and add `.env.local` in the **project root**.

**Correction:** GfG lists a `layouts/` folder for page layouts. In the App Router, real layouts are `layout.js` files inside `app/`. A `layouts/` folder only holds normal components such as a header or footer.

## Remember for interviews

- Only `page.js` and `route.js` make a URL. Other files in `app/` stay private.
- `public/` is served from `/`. Do not write `/public` in the path.
- `.env.local` holds secrets and must stay out of git. Only `NEXT_PUBLIC_` variables reach the browser.
- `.next/` is generated: never edit it, and delete it to clear the cache.

---

Source: [Next.js Folder Structure](https://www.geeksforgeeks.org/reactjs/nextjs-14-folder-structure/)

Previous: [1.5 Getting Started: A Quick Tour](05-getting-started-tour.md) | [Chapter 1 home](README.md) | Next: [1.7 Summary and Practice](07-summary-and-practice.md)
