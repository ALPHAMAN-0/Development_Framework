# 10.2 Testing with Jest

> **In one line:** **Jest** is a JavaScript test runner. Next.js has built-in support for it through **`next/jest`**.

## Simple idea

Jest is an exam checker. You write the questions and the right answers (the tests). Jest runs every question and marks each one pass or fail, in a second.

## Key points

- Packages: `jest`, `jest-environment-jsdom`, `@testing-library/react`, `@testing-library/dom` and `@testing-library/jest-dom`.
- **`next/jest`** sets Jest up for you. It compiles your code with the Next.js compiler (SWC), mocks CSS, image and `next/font` imports, loads `.env` files and `next.config.js`, and ignores `node_modules` and `.next`.
- **`@testing-library/jest-dom`** adds matchers like `toBeInTheDocument()`. Load it once in `jest.setup.js`.
- Put tests in a `__tests__` folder at the root (or next to the component). `jest --watch` re-runs tests when a file changes.
- Quick start: `npx create-next-app@latest --example with-jest my-app`.
- Jest does not support **async Server Components**. Unit-test sync Server Components and Client Components. Test async ones with E2E tests.

## Steps

```bash
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom
```

```js
// jest.config.js
const nextJest = require('next/jest')

const createJestConfig = nextJest({ dir: './' }) // where to find next.config.js and .env

module.exports = createJestConfig({
  testEnvironment: 'jsdom', // fake browser
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
})
```

Then:
1. Create `jest.setup.js` with one line: `import '@testing-library/jest-dom'`.
2. Add `"test": "jest"` to `scripts` in `package.json`.
3. Folder layout: `app/`, `components/Button.js`, `__tests__/Button.test.js`, and the two config files in the root.

## Example test

```jsx
// __tests__/Button.test.js
import { render, screen } from '@testing-library/react'
import Button from '../components/Button'

describe('Button component', () => {
  test('renders the button text', () => {
    render(<Button label="Click Me" />)
    expect(screen.getByText('Click Me')).toBeInTheDocument()
  })
})
```

Run `npm test`. Output: Jest prints `PASS __tests__/Button.test.js` and `Tests: 1 passed`.

You can also add a **snapshot test**: `expect(container).toMatchSnapshot()` saves the HTML the first time and fails later if it changes by accident.

## Remember for interviews

- `next/jest` is the zero-config bridge between Next.js and Jest: SWC transform, mocks for CSS, images and fonts, and `.env` loading.
- `describe` groups tests, `test` (or `it`) is one test, and `expect` checks a result.
- `setupFilesAfterEnv` runs a file before each test file. It is the place to load jest-dom.

---

Source: [Jest Testing in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-jest-testing/)

Previous: [10.1 Unit Testing](01-unit-testing.md) | [Chapter 10 home](README.md) | Next: [10.3 Testing with Vitest](03-vitest.md)
