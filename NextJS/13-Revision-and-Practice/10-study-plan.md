# 13.10 Study Plan

There are two plans. The 4-week plan (about 2 hours a day) is for a first full pass. The 2-week fast track is for people who know React and have used Next.js a little.
Keep **one practice app** for the whole plan, and add each day's feature to it. Type the code yourself, do not copy and paste.

- **Q** = interview questions: Q1-Q19 in [13.6](06-interview-questions-basics-routing-rendering.md), Q20-Q35 in [13.7](07-interview-questions-data-api-and-config.md), Q36-Q50 in [13.8](08-interview-questions-performance-auth-deployment.md). **E1-E13** are the extra App Router questions at the end of the same files.
- Feature tasks marked 12.x are in [Chapter 12](../12-Practice-Code-Examples/README.md). More links are in [13.9](09-practice-links.md).

## 4-Week Plan

| Day | Study | Build and practise |
|---|---|---|
| 1 | [Chapter 1](../01-Introduction-to-NextJS/README.md) 1.1-1.3: what Next.js is, Next.js vs React, installing | Install Node.js 20.9+. Run `npx create-next-app@latest my-notes`, choose "No, customize settings" and answer No to Cache Components (as in [5.1](../05-Rendering-and-Data-Fetching/01-data-fetching-methods.md)). Start it with `npm run dev` |
| 2 | 1.4-1.7: the first app, the tour, folder structure | Change `app/page.js` and add `app/about/page.js`. Q1-Q5 aloud |
| 3 | [Chapter 2](../02-Routing-and-Navigation/README.md) 2.1-2.3: routing basics, pages, nested routes | Make `/blog` and `/blog/authors`, with links between them |
| 4 | 2.4-2.6: dynamic, catch-all and optional catch-all routes | `app/blog/[slug]/page.js` that shows the slug, and a `docs/[[...slug]]` page that lists the parts |
| 5 | 2.7-2.12: links, `useRouter`, the current route, redirects, i18n | A navbar that marks the active link with `usePathname()`, and one redirect in `next.config.js`. Q8-Q10, Q13, Q35 |
| 6 | [Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md) 3.1-3.4: file conventions, layouts, templates, loading UI | A shared layout with a header, and a `loading.js` skeleton (12.5) |
| 7 | 3.5-3.9: not-found, error pages, parallel routes, built-in components | A custom `not-found.js`, and an `error.js` with a Try again button. Q11, Q12, Q14, Q15, E5 |
| 8 | [Chapter 4](../04-Styling-Fonts-and-Assets/README.md) 4.1-4.5: global CSS, CSS Modules, Sass, CSS-in-JS, Tailwind | Style the blog with CSS Modules, then one page with Tailwind. Q6, Q7 |
| 9 | 4.6-4.11: Material UI, images, the `public/` folder, fonts | A logo with `next/image`, a font with `next/font/local`, and the image carousel (12.1). E11 |
| 10 | [Chapter 5](../05-Rendering-and-Data-Fetching/README.md) 5.1-5.3: data fetching, Server and Client Components, SSG | Fetch a list of posts in a Server Component, and add a small Client "Like" button. E1, E2 |
| 11 | 5.4-5.6: SSR, SSG/SSR/ISR in practice, CSR | Show the same posts with `force-cache`, `next: { revalidate: 60 }` and `no-store`, and read the `○` and `ƒ` marks in `npm run build`. Q16-Q19, E3, E4 |
| 12 | 5.7-5.8: fetching from an API, `generateStaticParams` | Pre-build every blog post page with `generateStaticParams`. Q20-Q26 |
| 13 | 5.9-5.11: Server Actions, Draft Mode | An "Add post" form with a Server Action and `useActionState`, plus form validation (12.4). E6 |
| 14 | Review Chapters 1-5 with [13.3](03-cheat-sheet-commands-files-and-routes.md) and [13.4](04-cheat-sheet-rendering-caching-and-data.md) | Rebuild Day 13's form without notes. Redo every question you missed |
| 15 | [Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md) 6.1-6.4: API routes, route handlers, dynamic API routes | `GET` and `POST` in `app/api/posts/route.js`, and `GET` in `app/api/posts/[id]/route.js`. Q27 |
| 16 | 6.5-6.8: NextRequest, NextResponse, proxy, edge functions | A `proxy.js` that sends `/dashboard` to `/login` when a cookie is missing. Q28, Q29, E9 |
| 17 | 6.9-6.10: MongoDB | Save the posts in MongoDB. Finish a Todo app (a GfG beginner project) |
| 18 | [Chapter 7](../07-Authentication-and-Security/README.md): sessions vs JWTs, Auth.js, environment variables, security headers | Log in with Auth.js, protect `/dashboard`, keep secrets in `.env.local`, add `headers()`. Q30, Q31, Q33, Q43, Q44 |
| 19 | [Chapter 8](../08-Performance-Optimization/README.md) 8.1-8.5: images, code splitting, dynamic import, lazy loading | Load a heavy component with `next/dynamic`. Build the popup (12.7) and the spinner (12.6). Q36-Q39 |
| 20 | 8.6-8.8: caching, bundle optimization | Tag the posts fetch and refresh it with `revalidateTag()` after a new post. Run `npx next analyze`. Q40, Q41, E7, E8 |
| 21 | [Chapter 9](../09-SEO-Metadata-and-Analytics/README.md): SEO, metadata, metadata files, analytics | `generateMetadata` for each post, `sitemap.js`, `robots.js` and an `opengraph-image`. Q42, E13 |
| 22 | [Chapter 10](../10-Testing-and-Debugging/README.md) 10.1-10.3: unit testing, Jest, Vitest | Test one Client Component with Vitest and React Testing Library |
| 23 | 10.4-10.8: Cypress, Playwright, ESLint, the dev cache | One Playwright test for the login flow. Run `npx eslint .`. Q50 |
| 24 | [Chapter 11](../11-Configuration-and-Deployment/README.md) 11.1-11.3: TypeScript, `src/`, MDX | Change one page to `.tsx`, and write one post in MDX. Q32, Q34 |
| 25 | 11.4-11.7: deploying, static export, moving from Create React App | Deploy to Vercel. Try `output: 'export'` on a copy and note what breaks. Q45-Q49, E12 |
| 26 | [Chapter 12](../12-Practice-Code-Examples/README.md) 12.1-12.9: the features not built yet | Video player, YouTube videos, date picker and slider |
| 27 | 12.10-12.11 and [13.5](05-app-router-vs-pages-router.md) | Start an intermediate GfG project (URL shortener or blogging platform). E10 |
| 28 | Final revision: [13.1](01-last-minute-notes-chapters-1-to-6.md) to [13.8](08-interview-questions-performance-auth-deployment.md) and your mistakes list | Answer all 50 questions and E1-E13 aloud. Re-read only the weak topics, then rest |

## 2-Week Fast Track

| Day | Study | Build and practise |
|---|---|---|
| 1 | Chapter 1 and 2.1-2.6 | A new app with static, nested and dynamic routes. Q1-Q5, Q9 |
| 2 | 2.7-2.12 and Chapter 3 | Navbar, a redirect, a layout, `loading.js`, `not-found.js`, `error.js`. Q8, Q10-Q15, E5 |
| 3 | Chapter 4 | CSS Modules, Tailwind, `next/image`, `next/font`. Q6, Q7, E11 |
| 4 | 5.1-5.6 | The posts page as SSG, ISR and SSR. Q16-Q19, E1-E4 |
| 5 | 5.7-5.11 | `generateStaticParams` and a Server Action form. Q20-Q26, E6 |
| 6 | Chapter 6 | Route handlers, a `proxy.js` redirect, MongoDB. Q27-Q29, E9 |
| 7 | Chapter 7 | Auth.js login, `.env.local`, security headers. Q30, Q31, Q33, Q43, Q44 |
| 8 | Chapter 8 | `next/dynamic`, tagged caching, `next analyze`. Q36-Q41, E7, E8 |
| 9 | Chapter 9 | Metadata, sitemap, robots, an Open Graph image. Q42, E13 |
| 10 | Chapter 10 | One Vitest test, one Playwright test, ESLint. Q50 |
| 11 | Chapter 11 | Deploy to Vercel and try a static export. Q32, Q34, Q35, Q45-Q49, E10, E12 |
| 12 | Chapter 12 | Build three features from 12.1-12.9 |
| 13 | One GfG beginner project | A notes app or a blog, with no tutorial |
| 14 | Final revision: 13.1-13.8 | All questions aloud. Light revision only |

## Daily Habits

- Start each session by answering again one question you got wrong the day before. Spaced repetition works better than re-reading.
- When GfG shows Pages Router code (`getStaticProps`, `_app.js`, `next/router`), also write the App Router version. [13.5](05-app-router-vs-pages-router.md) has the map.
- After any data change, run `npm run build` and check which routes are `○ (Static)` and which are `ƒ (Dynamic)`.
- Ask "does this need the browser?" before every `'use client'`. If not, keep it a Server Component.
- When an article and the [Next.js docs](https://nextjs.org/docs) disagree, trust the docs.
- If the dev server acts strangely, stop it, delete `.next` and start again.
- For interviews, answer ten questions aloud every day, each in under a minute.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/), [Next.js Interview Questions and Answers](https://www.geeksforgeeks.org/reactjs/next-js-interview-questions-answers/)

Previous: [13.9 Practice Links](09-practice-links.md) | [Chapter 13 home](README.md) | [All chapters](../README.md)
