# 13.2 Last-Minute Notes: Chapters 7-12

Read this the night before an interview. If a line is not clear, open its chapter (the link is in each heading).

## Authentication and Security ([Chapter 7](../07-Authentication-and-Security/README.md))

- **Authentication** proves who the user is. **Authorization** decides what the user may do.

| | Session | JWT |
|---|---|---|
| Where the data lives | On the server, in a session store | Inside a signed token kept by the client (`header.payload.signature`) |
| What the browser holds | Only a **session ID** cookie | The token |
| Good at | Easy to revoke | **Stateless**, easy to scale |
| Weak at | Harder to scale across many servers | Hard to revoke before it expires, so give it a short expiry. Signed, not encrypted: anyone can read the payload |

- Keep session IDs and tokens in **httpOnly, Secure, SameSite** cookies, not in `localStorage`. Set cookies with `await cookies()` in a Server Action or Route Handler.
- **Auth.js (NextAuth)** handles OAuth, sessions, cookies and CSRF protection, with **providers** (Google, GitHub, credentials). The catch-all route `app/api/auth/[...nextauth]/route.js` serves every `/api/auth/*` URL. By default it keeps a JWT in an encrypted cookie, and uses database sessions when you add a database adapter.
- Client side: `<SessionProvider>`, `useSession()`, `signIn('google')` and `signOut()` from `next-auth/react`, in Client Components.

| Auth.js | Setup | Secret | Install |
|---|---|---|---|
| **v5** | `auth.js` exports `{ handlers, auth, signIn, signOut } = NextAuth({ providers })`. The route exports `{ GET, POST } = handlers` | `AUTH_SECRET` | `npm install next-auth@beta` |
| **v4** (GfG, older) | `export { handler as GET, handler as POST }` | `NEXTAUTH_SECRET` | Plain `npm install next-auth` |

- Hiding a button in the browser is not security: check the session on the server before you return private data.
- **Environment variables** live in `.env`, `.env.local`, `.env.development`, `.env.production` and `.env.test`, read with `process.env.NAME`. Load order: `process.env`, `.env.$(NODE_ENV).local`, `.env.local` (skipped in tests), `.env.$(NODE_ENV)`, `.env`.
- **Secrets go in `.env.local`**, never committed, and in the host's settings in production. No prefix = **server only**. **`NEXT_PUBLIC_`** = inlined into the browser bundle at build time.
- `serverRuntimeConfig` and `publicRuntimeConfig` were **removed** in Next.js 16. The legacy `env` key in `next.config.js` always exposes values to the browser, so never pass a secret through it.
- **Security headers** via `headers()` in `next.config.js`: CSP (an allow-list of sources, the main defence against XSS), `X-Frame-Options` or `frame-ancestors` (clickjacking), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` and HSTS (forces HTTPS). `poweredByHeader: false` removes `X-Powered-By`.
- A **CSP nonce** is made per request in `proxy.js`, and the pages must then render dynamically.
- Interview tip: no prefix means server only. `NEXT_PUBLIC_` means sent to the browser, fixed at build time.

## Performance Optimization ([Chapter 8](../08-Performance-Optimization/README.md))

- **`next/image`** resizes images, serves **WebP** (AVIF optional), **lazy loads** by default and prevents **layout shift** with `width`/`height` or `fill`. A static import gets `width`, `height` and blur data for free. Remote images also need **`images.remotePatterns`** (`images.domains` is deprecated).
- Image best practices: **`preload`** the one LCP image (`priority` is deprecated in 16), lazy load the rest, set **`sizes`** on `fill` images (or the browser assumes full screen width), use `placeholder="blur"`, and list every `quality` in **`images.qualities`** (default `[75]` in 16). `onLoadingComplete` became `onLoad`. The old `layout` prop was removed in 13.
- **Core Web Vitals:** **LCP** (the biggest item shows), **INP** (reaction to input), **CLS** (layout jumps).
- **Code splitting** cuts JavaScript into chunks, and Next.js splits **by route automatically**. Server Component code never reaches the browser. Code splitting decides *how* code is cut. Lazy loading decides *when* each piece loads.
- **`next/dynamic`** = `React.lazy` + `Suspense`, plus the `loading` and `ssr: false` options. `ssr: false` works only in Client Components, and a `dynamic()` call in a Server Component does not split code. Every dynamic import is an extra request, so lazy load only big or rarely opened parts.
- **Lazy loading:** components (`next/dynamic`, `React.lazy`), images (default, never the LCP image), scripts (`strategy="lazyOnload"`), libraries (`import()` inside a handler).

| Cache layer | Lives | Holds |
|---|---|---|
| Request memoization | One render (one request), on the server | The same `GET` `fetch` called in many components |
| Data Cache | Across requests | `fetch` results |
| Full Route Cache | Across requests | Prerendered pages |
| Router Cache (now the Client Cache) | In the browser, until the page is refreshed | Layouts, loading UI and prefetched data of visited routes |

- Since 15, **`fetch` is not cached by default**. Without Cache Components (as in these notes): `cache: 'force-cache'`, `next: { revalidate }` or `cache: 'no-store'`.
- On-demand refresh: **`revalidatePath(path)`** and **`revalidateTag(tag, 'max')`** (two arguments in 16). **`updateTag(tag)`** shows a user their own change at once, in a Server Action.
- With **Cache Components** (`cacheComponents: true`, on in new apps): data is dynamic by default, the `revalidate`, `dynamic` and `fetchCache` page exports are not available, and you cache with **`'use cache'`**, `cacheLife()` and `cacheTag()`.
- **Bundle optimization:** import single functions (not all of `lodash`), `optimizePackageImports`, heavy work in Server Components, `prefetch={false}` for rarely used links. Analyzer: **`next analyze`** (Turbopack, 16.1+) or **`@next/bundle-analyzer`** with `ANALYZE=true` (webpack). `next build` no longer prints JS bundle sizes in 16.

## SEO, Metadata and Analytics ([Chapter 9](../09-SEO-Metadata-and-Analytics/README.md))

- **SEO** helps search engines find and understand pages, and server-rendered HTML is easy for crawlers to read. **Semantic HTML** (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) explains meaning and helps screen readers.
- **`app/sitemap.js`** makes **`/sitemap.xml`** (discovery). **`app/robots.js`** makes **`/robots.txt`** (crawl control, a polite request, not a lock). Both live in the root of `app/`. GfG's `robot.txt` is a typo.
- **Metadata API:** a static **`metadata`** object or an async **`generateMetadata`** function, exported from `layout.js` or `page.js`. Server Components only, never both in one file. `next/head` is Pages Router only.
- `params` and `searchParams` are Promises (`await` them). `searchParams` is only given to pages.
- **Title templates:** `title: { template: '%s | Site', default: 'Site' }` in a layout. The template applies to **child** segments only.
- **Dynamic metadata:** a unique title and description per page, plus `openGraph` and `twitter` (link previews), `alternates.canonical` and `robots`. `metadataBase` turns relative URLs into full ones.
- Metadata merges from root to page **shallowly**: a child's `openGraph` replaces the parent's whole object. A page's own `openGraph.images` wins over an `opengraph-image` file.
- **Metadata files:** `favicon.ico` (root only, cannot be generated), `icon`, `apple-icon`, `opengraph-image`, `twitter-image`, `robots`, `sitemap`, `manifest`. Each can be static or generated with code (`ImageResponse` from `next/og`).
- **`generateImageMetadata`** returns an array of `{ id, alt, size, contentType }` to make many images from one file. In 16 the image function gets `id` and `params` as **Promises**, while `generateImageMetadata` itself gets a plain `params`.
- With Cache Components on, a sitemap with `lastModified: new Date()` is rebuilt on every request, and `generateMetadata` that reads request data on an otherwise static page raises an error.
- **Google Analytics:** gtag.js with `next/script` in the root layout (an inline `<Script>` needs an `id`), or `<GoogleAnalytics gaId="..." />` from `@next/third-parties/google`. Keep the ID in **`NEXT_PUBLIC_GA_ID`**.

## Testing and Debugging ([Chapter 10](../10-Testing-and-Debugging/README.md))

| Tool | Kind | Remember |
|---|---|---|
| React Testing Library | Component tests in **jsdom** | Finds elements the way a user does (text, role, label). Needs `@testing-library/dom` |
| Jest + **`next/jest`** | Unit tests | SWC transform, mocks for CSS, images and `next/font`, `.env` loading. Load `@testing-library/jest-dom` in `jest.setup.js` |
| Vitest + `@vitejs/plugin-react` | Unit tests | Jest-compatible API, watch mode by default, `vi.fn()` instead of `jest.fn()`, needs `environment: 'jsdom'` |
| Cypress | E2E and component tests | Files in `cypress/e2e/*.cy.js`. `cypress open` is interactive, `cypress run` is headless (CI) |
| Playwright | E2E in Chromium, Firefox and WebKit | `async`/`await`, `webServer` starts the app, `npx playwright show-report` |

- **Unit tests** check one function, hook or component alone. **E2E tests** check a whole user flow in a real browser. Other types: component, integration and snapshot.
- **Async Server Components** are not supported by Jest or Vitest yet: test them with E2E tests. Run E2E tests against the **production build** (`next build` + `next start`).
- With Cache Components, old pages can stay hidden in the DOM. Use visible-only queries (`getByRole`, `.filter(':visible')`).
- **ESLint** is static analysis (Prettier only formats). Use **`eslint-config-next`** (prefer `/core-web-vitals`) in a flat **`eslint.config.mjs`**, and run `eslint .`.
- Next.js 16 **removed `next lint`**, and `next build` no longer lints, so add `npm run lint` to CI. Codemod: `npx @next/codemod@canary next-lint-to-eslint-cli .`.
- **`.next`** holds the build output and cache (dev output in `.next/dev`). Delete it to fix stale or broken builds. There is no `next build --no-cache`. A stale `.env` value: restart the server. A changed `NEXT_PUBLIC_` value in production: build again.

## Configuration and Deployment ([Chapter 11](../11-Configuration-and-Deployment/README.md))

- **TypeScript** is the default in `create-next-app`. Rename a file to `.ts`/`.tsx` and Next.js creates **`tsconfig.json`** and **`next-env.d.ts`**. `next-env.d.ts` is generated: do not edit it, and add it to `.gitignore`. `next.config.ts` is supported, typed with `NextConfig`.
- `next build` fails on type errors. **`typedRoutes: true`** turns wrong links into type errors. `PageProps<'/blog/[slug]'>` types a page's `params`.
- The **`src` folder** is optional and only for organization: `src/app` (or `src/pages`), components and `proxy.js` go inside. `public/`, config files and `.env*` stay in the root. If a root `app/` exists, `src/app/` is ignored. Point `@/*` to `./src/*`.
- **MDX** = Markdown + JSX: **`@next/mdx`**, `mdx` in `pageExtensions`, and the required **`mdx-components.js`**. MDX pages are Server Components, so interactive parts need `'use client'`. With Turbopack, give remark and rehype plugins as strings.

| Deploy option | How | Features |
|---|---|---|
| Node.js server | `next build` + `next start` | All |
| Docker | `output: 'standalone'` (a small self-contained server) | All |
| Static export | `output: 'export'` + `next build`, written to **`out/`** | No server: no cookies, proxy, ISR, Server Actions, redirects or default image optimization |
| Adapters and platforms | Vercel, Netlify, Cloudflare and others build and host it | Varies |

- Secrets go in the host's env settings, never in Git. `NEXT_PUBLIC_` values are inlined at build time.
- `next export` was removed in v14. For a static export use `images.unoptimized: true` or a custom loader, and turn off Cache Components (not supported with export yet).
- **CRA migration:** replace `react-scripts` with `next`, turn `index.html` into `app/layout.js`, rename `REACT_APP_` to `NEXT_PUBLIC_`, start as an SPA, then move routes to `app/`.

## Practice Code Examples ([Chapter 12](../12-Practice-Code-Examples/README.md))

- Every feature here uses state, effects, events or browser APIs, so it lives in a small **Client Component** (`'use client'`) that a Server Component page imports. Props passed to it must be serializable.

| Feature | Package | Remember |
|---|---|---|
| Image carousel | `react-responsive-carousel` | `autoPlay`, `infiniteLoop`, `interval`, `showThumbs={false}`, plus `next/image` with `width` and `height` |
| Video player | `react-player` | A full URL in the **`src`** prop (v3 renamed `url`). `<video>` for your own files. Autoplay needs `muted` |
| YouTube | `react-youtube` | A **video ID**, `opts.playerVars`, events like `onReady`. Or an `<iframe>`, or `YouTubeEmbed` from `@next/third-parties/google` |
| Form validation | None | Compute errors during render, disable Submit until valid, `preventDefault()`. Validate again on the server: Server Action + `useActionState` |
| Skeleton | `react-loading-skeleton` | `count`, `circle`, `SkeletonTheme`. For page loads, `loading.js` |
| Spinner | `react-loader-spinner` | `Puff`, `Oval`, `TailSpin`, Client Components only. A CSS-only spinner works in `loading.js` |
| Popup | `reactjs-popup` | `trigger`, `modal`, `nested`, a `close` render function. Or `<dialog>` with `showModal()` |
| Date picker | `react-datepicker` | `selected` and `onChange`. Start with `null` to avoid a server and browser mismatch |
| Slider | `react-range` | A `values` **array**, `renderTrack`, `renderThumb`. Or `<input type="range">` |

- Import a package's CSS once, inside the component that uses it. The App Router allows global CSS imports in any component.
- A skeleton shows the shape of what is coming, a spinner only says "wait". Prefer fetching on the server, with `loading.js` or `<Suspense>` for the waiting state.
- **Projects:** beginner (todo, quiz, weather), intermediate (URL shortener, blogging platform), advanced (e-commerce, real-time chat). Build, deploy and explain them (SSG or SSR, where the data is fetched, how login works). Real-time features usually need a WebSocket server or a hosted real-time service.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [13.1 Last-Minute Notes: Chapters 1-6](01-last-minute-notes-chapters-1-to-6.md) | [Chapter 13 home](README.md) | Next: [13.3 Cheat Sheet: Commands, Special Files and Routes](03-cheat-sheet-commands-files-and-routes.md)
