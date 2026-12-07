# 13.3 Cheat Sheet: Commands, Special Files and Routes

Use this page as a quick lookup. Each row links to the topic that explains it.
Everything here is for **Next.js 16.5** and the **App Router** (the `app/` folder).

## Commands ([Chapter 1](../01-Introduction-to-NextJS/README.md))

```bash
# Create a project
npx create-next-app@latest my-app          # asks questions
npx create-next-app@latest my-app --yes    # recommended defaults, no questions

# Run it (the scripts in package.json)
npm run dev        # next dev:   http://localhost:3000, with Fast Refresh
npm run build      # next build: optimized production build in .next/
npm start          # next start: serves that build (run build first)

# Other commands
npx next dev --webpack     # use webpack instead of Turbopack
npx next dev -p 4000       # use another port
npx next typegen           # make route types without a full build
npx next analyze           # bundle analyzer (Turbopack, 16.1+)
npx next info              # system details for a bug report
npx next upgrade           # move to the latest Next.js
npx eslint .               # lint the code (next lint was removed in 16)
rm -rf .next               # clear the build and dev cache
```

- `--yes` defaults: **TypeScript**, **Tailwind CSS**, **ESLint**, the **App Router**, **Turbopack**, the `@/*` import alias, an `AGENTS.md` file and **Cache Components**. No `src/` folder. To follow the fetch-option examples of [Chapter 5](../05-Rendering-and-Data-Fetching/README.md), choose "No, customize settings" and answer No to Cache Components. ([1.3](../01-Introduction-to-NextJS/03-installation.md), [1.4](../01-Introduction-to-NextJS/04-first-application.md))
- Useful flags: `--js` or `--ts`, `--tailwind`, `--eslint`, `--biome` or `--no-linter`, `--app`, `--src-dir`, `--import-alias "@/*"`, `--empty`, `--use-npm` (or `--use-pnpm`, `--use-yarn`, `--use-bun`), `--example <name>`, `--webpack`. Put `--no-` in front of a default to turn it off, such as `--no-tailwind`.
- **Turbopack** is the default bundler for both `next dev` and `next build`. The `--turbopack` flag only forces it on. Use `--webpack` to opt out.
- Needs **Node.js 20.9** or newer. Running `next` with no command is the same as `next dev`.
- With `npm run`, put `--` before extra flags: `npm run dev -- -p 4000`.
- Old project? Codemods: `npx @next/codemod@canary middleware-to-proxy .` and `npx @next/codemod@canary next-lint-to-eslint-cli .`. ESLint and the cache: [10.6](../10-Testing-and-Debugging/06-eslint.md), [10.7](../10-Testing-and-Debugging/07-resetting-the-dev-cache.md).

## Special Files in `app/` ([Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md))

| File | What it does | Topic |
|---|---|---|
| `page.js` | The UI of one route. It makes the folder a public URL. | [2.2](../02-Routing-and-Navigation/02-pages.md) |
| `layout.js` | Shared UI around child pages (header, nav). Keeps its state when you navigate. The root `app/layout.js` must have `<html>` and `<body>`. | [3.2](../03-Layouts-Components-and-File-Conventions/02-layouts.md) |
| `template.js` | Like a layout, but it remounts (fresh state) on every navigation. | [3.3](../03-Layouts-Components-and-File-Conventions/03-templates.md) |
| `loading.js` | Loading UI. Wraps the page in a React `<Suspense>` boundary. | [3.4](../03-Layouts-Components-and-File-Conventions/04-loading-ui.md) |
| `not-found.js` | UI for unknown URLs and for `notFound()` calls. | [3.5](../03-Layouts-Components-and-File-Conventions/05-not-found-pages.md) |
| `error.js` | Error UI for its segment. Must be a Client Component. Gets `error` and `retry()`. | [3.6](../03-Layouts-Components-and-File-Conventions/06-custom-error-pages.md) |
| `global-error.js` | Catches errors in the root layout. Must have its own `<html>` and `<body>`. | [3.6](../03-Layouts-Components-and-File-Conventions/06-custom-error-pages.md) |
| `default.js` | Fallback for a parallel route slot. In 16 every `@slot` needs one. | [3.7](../03-Layouts-Components-and-File-Conventions/07-parallel-routes-and-default-js.md) |
| `route.js` | An API endpoint: export `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. Cannot sit in the same folder as a `page.js`. | [6.2](../06-API-Routes-Middleware-and-Databases/02-route-handlers.md) |
| `proxy.js` | In the project root (or `src/`), not in `app/`. Runs before a request finishes: redirects, rewrites, headers, quick auth checks. Was `middleware.js`. | [6.7](../06-API-Routes-Middleware-and-Databases/07-middleware-and-proxy.md) |
| `favicon.ico`, `icon`, `apple-icon` | Icons for the browser tab and phones. | [9.4](../09-SEO-Metadata-and-Analytics/04-metadata-files.md) |
| `opengraph-image`, `twitter-image` | The picture shown when a link is shared. | [9.4](../09-SEO-Metadata-and-Analytics/04-metadata-files.md), [9.5](../09-SEO-Metadata-and-Analytics/05-generateimagemetadata.md) |
| `sitemap.js`, `robots.js` | Make `/sitemap.xml` and `/robots.txt`. | [9.1](../09-SEO-Metadata-and-Analytics/01-seo-semantics-sitemap-robots.md) |
| `manifest.js` | Makes the web app manifest. | [9.4](../09-SEO-Metadata-and-Analytics/04-metadata-files.md) |

Other files: `public/` (static files, served from `/`, [4.8](../04-Styling-Fonts-and-Assets/08-static-file-serving.md)), `app/globals.css` ([4.1](../04-Styling-Fonts-and-Assets/01-adding-stylesheets.md)), `.env.local` ([7.3](../07-Authentication-and-Security/03-environment-variables.md)), `mdx-components.js` ([11.3](../11-Configuration-and-Deployment/03-mdx.md)), an optional `src/` folder ([11.2](../11-Configuration-and-Deployment/02-src-directory.md)). Overview: [3.1](../03-Layouts-Components-and-File-Conventions/01-file-conventions-overview.md).

How the special files nest inside one route segment:

```text
layout.js
  template.js
    error.js            (React error boundary)
      loading.js        (React Suspense boundary)
        not-found.js
          page.js       (or a nested layout.js)
```

## Route Patterns ([Chapter 2](../02-Routing-and-Navigation/README.md))

| Folder in `app/` | URL | Topic |
|---|---|---|
| `page.js` | `/` | [2.1](../02-Routing-and-Navigation/01-routing-basics.md) |
| `about/page.js` | `/about` | [2.1](../02-Routing-and-Navigation/01-routing-basics.md) |
| `blog/authors/page.js` | `/blog/authors` (nested) | [2.3](../02-Routing-and-Navigation/03-nested-routes.md) |
| `blog/[slug]/page.js` | `/blog/hello`, with `slug` = `'hello'` | [2.4](../02-Routing-and-Navigation/04-dynamic-route-segments.md) |
| `shop/[...slug]/page.js` | `/shop/a`, `/shop/a/b` (not `/shop`), with `slug` = `['a', 'b']` | [2.5](../02-Routing-and-Navigation/05-catch-all-routes.md) |
| `docs/[[...slug]]/page.js` | `/docs`, `/docs/a`, `/docs/a/b` (`slug` is `undefined` on `/docs`) | [2.6](../02-Routing-and-Navigation/06-optional-catch-all-routes.md) |
| `[lang]/page.js` | `/en`, `/fr` | [2.11](../02-Routing-and-Navigation/11-internationalization.md) |
| `(marketing)/about/page.js` | `/about`: a **route group**, the name in brackets is not in the URL | [2.1](../02-Routing-and-Navigation/01-routing-basics.md) |
| `@team/page.js` (+ `@team/default.js`) | No URL of its own: a **parallel route** slot, the layout gets a `team` prop | [3.7](../03-Layouts-Components-and-File-Conventions/07-parallel-routes-and-default-js.md) |
| `_components/Button.js` | None: a **private folder** is never a route | [1.6](../01-Introduction-to-NextJS/06-folder-structure.md) |
| `feed/(..)photo/[id]/page.js` | An **intercepting route**: a click on `/photo/1` inside the feed opens it as a modal. A refresh shows the full photo page. | [2.1](../02-Routing-and-Navigation/01-routing-basics.md) |
| `api/users/route.js` | `/api/users` | [6.2](../06-API-Routes-Middleware-and-Databases/02-route-handlers.md) |
| `api/users/[id]/route.js` | `/api/users/42`, with `id` = `'42'` | [6.4](../06-API-Routes-Middleware-and-Databases/04-dynamic-api-routes.md) |

- A folder becomes a URL only when it has a `page.js` or `route.js`. Other files in it (components, CSS, tests) stay private.
- Intercepting prefixes: `(.)` same level, `(..)` one level up, `(..)(..)` two levels up, `(...)` from the `app` root.
- In pages, layouts, route handlers and `generateMetadata`, `params` and `searchParams` are **Promises**: `const { slug } = await params`. In a Client Component use `useParams()` and `useSearchParams()`.
- A fixed folder such as `blog/new` wins over `blog/[slug]` for the URL `/blog/new`.

## next.config.js Options ([Chapter 11](../11-Configuration-and-Deployment/README.md))

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'images.example.com' }],
  },
  async redirects() {
    return [{ source: '/old-blog', destination: '/blog', permanent: true }]
  },
}

module.exports = nextConfig
```

| Option | What it does | Topic |
|---|---|---|
| `output: 'export'` | Static HTML export into `out/`. No server features. | [11.5](../11-Configuration-and-Deployment/05-static-html-export.md) |
| `output: 'standalone'` | A small self-contained server in `.next/standalone` (good for Docker). | [11.4](../11-Configuration-and-Deployment/04-deploying.md) |
| `images.remotePatterns` | Allows remote image hosts for `next/image`. `images.domains` is deprecated. | [8.1](../08-Performance-Optimization/01-image-optimization.md) |
| `images.unoptimized: true` | Serves images as they are (needed in a static export). | [11.5](../11-Configuration-and-Deployment/05-static-html-export.md) |
| `redirects()` | Sends the browser to a new URL: 308 if `permanent: true`, else 307. | [2.10](../02-Routing-and-Navigation/10-redirects.md) |
| `rewrites()` | Shows another path's content. The URL in the browser stays the same. | [2.10](../02-Routing-and-Navigation/10-redirects.md) |
| `headers()` | Adds response headers (security, caching). | [7.4](../07-Authentication-and-Security/04-security-headers.md) |
| `env` | Inlines values at build time. `.env` files are the usual way. | [7.3](../07-Authentication-and-Security/03-environment-variables.md) |
| `pageExtensions` | Lets `.md` and `.mdx` files be pages. | [11.3](../11-Configuration-and-Deployment/03-mdx.md) |
| `reactStrictMode` | React Strict Mode. Already on in the App Router, so GfG's `reactStrictMode: true` only matters for `pages/`. | [2.10](../02-Routing-and-Navigation/10-redirects.md), [7.4](../07-Authentication-and-Security/04-security-headers.md) |
| `cacheComponents: true` | Turns on Cache Components (`'use cache'`). | [8.6](../08-Performance-Optimization/06-caching.md) |
| `experimental` | Pre-release flags. They can change in any release. | [13.7](07-interview-questions-data-api-and-config.md) |
| `i18n` | **Pages Router only**: built-in locale routing. | [2.11](../02-Routing-and-Navigation/11-internationalization.md) |

- **Removed:** the `eslint` key and `serverRuntimeConfig` / `publicRuntimeConfig` (in 16), `amp` (in 16), `swcMinify` (in 15, minifying is always on). There is no `excludes` option (see Q32 in [13.7](07-interview-questions-data-api-and-config.md)).
- `next.config.js` runs in Node.js at build and server start. It is never sent to the browser. You can also write `next.config.mjs` or `next.config.ts`.

---

Source: [Next Installation and First Application](https://www.geeksforgeeks.org/nextjs/next-js-create-next-app/), [Next.js Folder Structure](https://www.geeksforgeeks.org/reactjs/nextjs-14-folder-structure/), [File Conventions in Next.js](https://www.geeksforgeeks.org/reactjs/file-conventions-in-next-js/), [Routing in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-routing/)

Previous: [13.2 Last-Minute Notes: Chapters 7-12](02-last-minute-notes-chapters-7-to-12.md) | [Chapter 13 home](README.md) | Next: [13.4 Cheat Sheet: Rendering, Caching and Data](04-cheat-sheet-rendering-caching-and-data.md)
