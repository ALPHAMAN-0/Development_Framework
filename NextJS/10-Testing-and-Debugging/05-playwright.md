# 10.5 Testing with Playwright

> **In one line:** **Playwright** is an **E2E** test framework that drives **Chromium, Firefox and WebKit** (the Safari engine) with one API.

## Simple idea

Playwright is a tester with three different phones. It runs the same check on each phone, so you know the app works in every main browser, not only in yours.

## Key points

- Set it up with `npm init playwright@latest`. It asks: JavaScript or TypeScript, the tests folder, a GitHub Actions workflow, and whether to download the browsers. It creates `playwright.config.js` and an example test.
- Quick start: `npx create-next-app@latest --example with-playwright my-app`.
- A test gets a `page`. You call `page.goto()`, find elements with `page.getByRole()`, and check with `expect(...)`. Every step is `await`ed.
- The app must be running. Test the production build: `npm run build`, `npm run start`, then `npx playwright test` in another terminal.
- Or let Playwright start the app itself with the **`webServer`** option.
- Tests run **headless** by default. `npx playwright show-report` opens the HTML report.

## Example: a counter

`app/page.js` is a Client Component (`'use client'`, because it uses `useState`). It shows a heading `Counter: {count}` and two buttons, **Increment** and **Decrement**.

```js
// tests/counter.spec.js
import { test, expect } from '@playwright/test'

test('counter goes up and down', async ({ page }) => {
  await page.goto('http://localhost:3000')
  await expect(page.getByRole('heading')).toContainText('Counter: 0')

  await page.getByRole('button', { name: 'Increment' }).click()
  await expect(page.getByRole('heading')).toContainText('Counter: 1')

  await page.getByRole('button', { name: 'Decrement' }).click()
  await expect(page.getByRole('heading')).toContainText('Counter: 0')
})
```

Add `"test:e2e": "playwright test"` to `scripts` and run `npm run test:e2e`. Output: 3 passed (one run per browser).

```js
// playwright.config.js (part of defineConfig)
webServer: {
  command: 'npm run build && npm run start',
  url: 'http://localhost:3000',
  reuseExistingServer: !process.env.CI, // reuse a running app on your machine
},
```

**Next.js 16 note:** with **Cache Components**, old pages can stay hidden in the DOM after a client-side navigation. `getByRole` skips hidden elements, so prefer it over plain CSS selectors.

## Cypress vs Playwright

| | Cypress | Playwright |
|---|---|---|
| Code style | Chained commands: `cy.get().click()` | `async`/`await` |
| Browsers | Chrome-family (Chrome, Edge, Electron), Firefox | Chromium, Firefox, WebKit |
| Usual run | Interactive window (`cypress open`) | Headless (`playwright test`) |
| Component tests | Yes | Experimental |

## Remember for interviews

- Playwright runs E2E tests across Chromium, Firefox and WebKit, written with `async`/`await`.
- `webServer` in the config lets Playwright start the Next.js app before the tests run.
- E2E tests are the way to test async Server Components and real navigation.

---

Source: [Playwright Testing in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-playwright-testing/)

Previous: [10.4 Testing with Cypress](04-cypress.md) | [Chapter 10 home](README.md) | Next: [10.6 ESLint](06-eslint.md)
