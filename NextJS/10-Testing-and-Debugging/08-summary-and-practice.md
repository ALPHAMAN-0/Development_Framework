# 10.8 Summary and Practice

## Quick summary

- **Unit tests** check one function, hook or component alone. **E2E tests** check a whole user flow in a real browser.
- Test types: unit, component, integration, end-to-end and snapshot.
- **React Testing Library** renders components and finds elements the way a user does (text, role, label). **jsdom** is the fake browser it runs in.
- **Jest** + **`next/jest`**: SWC transform, mocks for CSS, images and `next/font`, and `.env` loading. Load `@testing-library/jest-dom` in `jest.setup.js`.
- **Vitest** + `@vitejs/plugin-react` + jsdom: Jest-compatible API, watch mode by default, `vi.fn()` instead of `jest.fn()`.
- **Async Server Components** are not supported by Jest or Vitest yet. Test them with E2E tests.
- **Cypress**: E2E and component tests. Files in `cypress/e2e/*.cy.js`. `cypress open` is interactive, `cypress run` is headless.
- **Playwright**: E2E in Chromium, Firefox and WebKit with `async`/`await`. `webServer` can start the app. `npx playwright show-report` opens the report.
- Run E2E tests against the **production build** (`next build` + `next start`).
- With Cache Components, old pages can stay hidden in the DOM. Use visible-only queries (`getByRole`, `.filter(':visible')`).
- **ESLint** with **`eslint-config-next`** (prefer `/core-web-vitals`) in a flat **`eslint.config.mjs`**. Run `eslint .`.
- Next.js 16 **removed `next lint`**, and `next build` no longer lints. Codemod: `next-lint-to-eslint-cli`.
- **`.next`** holds the build output and cache (dev output in `.next/dev`). Delete it to fix stale or broken builds. There is no `next build --no-cache`.

## Practice questions

1. You must test an `async` Server Component that awaits a database call. Jest or Playwright?
   **Answer:** **Playwright** (or Cypress). Jest and Vitest do not support async Server Components yet, so the docs recommend E2E tests for them.
2. What is wrong with this config in a Next.js app?
   ```js
   module.exports = { testEnvironment: 'jsdom' }
   ```
   **Answer:** Jest has no transform for JSX, because a Next.js app has no Babel config. Wrap the config with `nextJest({ dir: './' })` from `next/jest`.
3. Your test uses `toBeInTheDocument()` and fails with "is not a function". What is missing?
   **Answer:** The `@testing-library/jest-dom` matchers. Import it in `jest.setup.js` and list that file in `setupFilesAfterEnv`.
4. Cypress does not find your test in `cypress/e2e/home.js`. Why?
   **Answer:** E2E spec files must end in **`.cy.js`** (for example `home.cy.js`).
5. True or false: in Next.js 16, `next build` stops the build when ESLint finds errors.
   **Answer:** **False.** `next build` no longer runs the linter. Run `eslint .` yourself, for example as a CI step.
6. A teammate's `package.json` has `"lint": "next lint"`. What happens in Next.js 16, and how do you fix it?
   **Answer:** The command fails, because `next lint` was removed. Run `npx @next/codemod@canary next-lint-to-eslint-cli .`, which creates `eslint.config.mjs` and changes the script to `eslint .`.
7. Which Vitest option gives your tests a `document` to render into?
   **Answer:** `test: { environment: 'jsdom' }` in `vitest.config.js` (with `jsdom` installed).
8. You fixed a bug, but the dev server still shows the old page. What do you try first?
   **Answer:** Stop the server, delete the **`.next`** folder (`rm -rf .next`) and run `npm run dev` again. Then check the browser cache.
9. You changed `NEXT_PUBLIC_API_URL` in `.env.production`, but the live site still uses the old URL. Why?
   **Answer:** `NEXT_PUBLIC_` values are inlined into the JavaScript at **build time**. Rebuild and redeploy.
10. Why do the docs recommend running E2E tests against `next build` and `next start`, not `next dev`?
    **Answer:** The production build behaves like the real site (optimized code, caching, prefetching). Dev mode adds extra checks and compiles pages on demand.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [10.7 Resetting the Development Cache](07-resetting-the-dev-cache.md) | [Chapter 10 home](README.md) | Next chapter: [Chapter 11: Configuration and Deployment](../11-Configuration-and-Deployment/README.md)
