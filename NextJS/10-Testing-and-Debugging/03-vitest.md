# 10.3 Testing with Vitest

> **In one line:** **Vitest** is a fast test runner built on Vite. With **`@vitejs/plugin-react`** and **jsdom**, it runs React component tests for a Next.js app.

## Simple idea

Vitest is a newer, faster exam checker. It asks the same kind of questions as Jest (`describe`, `test`, `expect`), so moving between the two is easy.

## Key points

- Packages: `vitest`, `@vitejs/plugin-react`, `jsdom`, `@testing-library/react` and `@testing-library/dom`. GfG also adds `@testing-library/jest-dom` for matchers like `toBeInTheDocument()`.
- The config file is `vitest.config.js` (or `.mts`) in the project root. TypeScript projects also add `vite-tsconfig-paths`, so `@/` imports work in tests.
- `vitest` runs in **watch mode** by default: it re-runs the tests when you save.
- `globals: true` lets you use `describe`, `test` and `expect` without importing them.
- Vitest does not support **async Server Components** yet. Test them with E2E tests (10.4, 10.5).
- Keep JSX in `.jsx` or `.tsx` files for Vitest, like the docs and GfG do. Vite does not read JSX in `.js` files by default.
- The newest Vitest and jsdom need Node.js 24.15 or later, which is newer than the Next.js minimum (20.9).
- Quick start: `npx create-next-app@latest --example with-vitest my-app`.

## Steps

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom
```

```js
// vitest.config.js
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom', // fake browser
    globals: true,
    setupFiles: ['./vitest.setup.js'], // it holds: import '@testing-library/jest-dom/vitest'
  },
})
```

Add `"test": "vitest"` to `scripts` in `package.json`.

## Example test

```jsx
// __tests__/Button.test.jsx
import { render, screen } from '@testing-library/react'
import { describe, test, expect } from 'vitest'
import Button from '../components/Button'

describe('Button', () => {
  test('renders button text', () => {
    render(<Button label="Click Me" />)
    expect(screen.getByText('Click Me')).toBeInTheDocument()
  })
})
```

Run `npm test`. Output: Vitest reports 1 passed test and keeps watching for changes.

## Jest vs Vitest

| | Jest | Vitest |
|---|---|---|
| Next.js setup | `next/jest` (built in) | `@vitejs/plugin-react` + jsdom |
| Watch mode | `jest --watch` | On by default |
| Fake function | `jest.fn()` | `vi.fn()` |
| Test API | `describe`, `test`, `expect` | The same (Jest-compatible) |

## Remember for interviews

- Vitest is Jest-compatible: the same `describe`, `test` and `expect`, with `vi.fn()` instead of `jest.fn()`.
- `environment: 'jsdom'` is needed to render components. Without it there is no `document`.
- Neither Jest nor Vitest can test async Server Components: use Playwright or Cypress.

---

Source: [Vitest Testing in Next.js](https://www.geeksforgeeks.org/reactjs/nextjs-vitest-testing/)

Previous: [10.2 Testing with Jest](02-jest.md) | [Chapter 10 home](README.md) | Next: [10.4 Testing with Cypress](04-cypress.md)
