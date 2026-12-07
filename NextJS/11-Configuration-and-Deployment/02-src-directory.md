# 11.2 The src Directory

> **In one line:** The **`src` directory** is an optional folder that holds your app code (`src/app` or `src/pages`), so it sits apart from the config files in the project root.

## Simple idea

A house has a garage for tools and a living room for living. You do not keep the lawnmower on the sofa. The `src` folder is the living room for your code, and the project root is the garage for config files.

## Key points

- It is **optional** and changes nothing about how the app works. No extra config is needed.
- Create it: answer **Yes** to "Would you like your code inside a `src/` directory?", or run `npx create-next-app@latest my-app --src-dir`.
- In an existing app, move `app/` to `src/app/` (or `pages/` to `src/pages/`).
- **These stay in the root:** `public/`, `package.json`, `next.config.js`, `tsconfig.json` and the `.env*` files.
- `proxy.js` (the old `middleware.js`) goes **inside** `src/`, next to `app/`.
- If both `app/` and `src/app/` exist, the root `app/` wins and `src/app/` is ignored.
- Point the `@/*` alias in `tsconfig.json` (or `jsconfig.json`) to `./src/*`. `--src-dir` does this for you.
- Tailwind v3 (older) needs the `src/` paths in the `content` list of `tailwind.config.js`. Tailwind v4 finds your files by itself.

## Folder layout

```text
my-app/
├── public/            stays in the root (files served by URL)
├── src/
│   ├── app/           routes: layout.js, page.js, route.js ...
│   ├── components/    reusable UI: Button, Card, Navbar
│   ├── hooks/         custom hooks: useAuth, useFetch, useTheme
│   ├── contexts/      React Context providers (shared state)
│   ├── services/      API calls to other servers
│   ├── utils/         helpers: formatDate, validators
│   ├── styles/        global CSS and CSS Modules
│   ├── assets/        images and icons you import in code
│   ├── config/        app settings
│   └── proxy.js       optional, inside src
├── next.config.js
├── package.json
└── .env.local
```

## What the folders are for

| Folder | Holds | Why it helps |
|---|---|---|
| `components/` | Reusable UI pieces | Change one file, update it everywhere |
| `hooks/` | Custom hooks | Shares logic, keeps components small |
| `contexts/` | Context providers | Avoids passing props through many levels. Providers need `'use client'` |
| `services/` | API calls | One place to change an endpoint |
| `utils/` | Helper functions | No repeated code |
| `assets/` vs `public/` | Imported files vs files served by URL | `import logo from '@/assets/logo.png'` vs `/logo.png` (see 4.8) |

Only `app/` (or `pages/`) is special to Next.js. The other names are a common team habit, not a rule.

**Pages Router (older):** GfG creates `src/pages/` and talks about `pages/api/`. In the App Router, routes live in `src/app/`, and API endpoints are `route.js` files ([Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md)).

## Remember for interviews

- `src` is optional and only for organization: it does not change routing or features.
- Inside `src`: `app` or `pages`, components and `proxy.js`. In the root: `public`, config files and `.env` files.
- If a root `app/` exists, `src/app/` is ignored.

---

Source: [Next.js src Directory](https://www.geeksforgeeks.org/reactjs/next-js-src-directory/)

Previous: [11.1 TypeScript](01-typescript.md) | [Chapter 11 home](README.md) | Next: [11.3 MDX](03-mdx.md)
