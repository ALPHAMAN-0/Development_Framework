# 10.4 Testing with Cypress

> **In one line:** **Cypress** is an **end-to-end (E2E)** test tool: it opens your app in a real browser and clicks through it like a user.

## Simple idea

A unit test checks one brick. Cypress is a visitor who walks through the whole house: opens the front door, goes to the kitchen, comes back. If any door is stuck, the visit fails.

## Key points

- Install with `npm install -D cypress`, then run `npx cypress open` and choose **E2E Testing**. Cypress creates `cypress.config.js` and a `cypress/` folder (`e2e/`, `fixtures/`, `support/`).
- Test files live in `cypress/e2e/` and their names end in **`.cy.js`**, or Cypress will not find them.
- Cypress also does **component testing** (it mounts one component, no server needed). It does not support async Server Components there.
- Cypress needs the app to be running. The docs recommend the **production build**: `npm run build && npm run start`, then Cypress in a second terminal. GfG uses `npm run dev`, which also works.
- `npx cypress open` shows an interactive window. `npx cypress run` runs every test **headless** (no window), which suits CI.
- Add `baseUrl: 'http://localhost:3000'` to the `e2e` config to write `cy.visit('/')`.
- Quick start: `npx create-next-app@latest --example with-cypress my-app`.

## Example: go to About and back

The home page `app/page.js` has a `<Link id="about" href="/about">`. The about page `app/about/page.js` is a Client Component (`'use client'`, because of the click handler) with a **Back** button that calls `router.back()` from `next/navigation`.

```js
// cypress/e2e/navigation.cy.js
describe('Next.js navigation', () => {
  it('goes to the About page and back', () => {
    cy.visit('http://localhost:3000/')
    cy.get('#about').should('contain', 'About Page').click()
    cy.url().should('include', '/about')

    cy.get('button').contains('Back').click()
    cy.url().should('eq', 'http://localhost:3000/')
  })
})
```

Output: the Cypress window lists each step in green and the test passes.

| Command | What it does |
|---|---|
| `cy.visit(url)` | Opens a page |
| `cy.get(selector)` | Finds elements (CSS selector) |
| `.click()` | Clicks the element |
| `.should('contain', text)` | Checks the element |
| `cy.url()` | Reads the current address |

**Next.js 16 note:** with **Cache Components**, a page you navigated away from can stay in the DOM, hidden. A query like `cy.get('h2')` may then match the hidden copy too. Add `.filter(':visible')` before you check or click it.

## Remember for interviews

- Cypress is for E2E (and component) tests in a real browser. Jest and Vitest are for unit tests in jsdom.
- Run E2E tests against `next build` + `next start`, because production behaves differently from dev.
- `cypress open` is interactive. `cypress run` is headless, for CI.

---

Source: [Cypress Testing in Next.js](https://www.geeksforgeeks.org/reactjs/nextjs-cypress-testing/)

Previous: [10.3 Testing with Vitest](03-vitest.md) | [Chapter 10 home](README.md) | Next: [10.5 Testing with Playwright](05-playwright.md)
