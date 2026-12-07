# 10.1 Unit Testing

> **In one line:** **Unit testing** checks one small piece of code (a function, a hook or a component) on its own, to prove that it works as expected.

## Simple idea

A car factory tests each part before it builds the car: the brakes, the lights, the horn. If the horn is broken, the test finds it at once, long before a driver does. Unit tests do the same for each piece of your app.

## Key points

- Unit tests find bugs **early**, before users see them. They also let you change code safely: if a test fails, you broke something.
- You can test components, pages and plain utility functions.
- Common tools: **Jest** or **Vitest** run the tests (10.2, 10.3). **React Testing Library** renders a component and acts like a user. **Cypress** and **Playwright** test the whole app in a real browser (10.4, 10.5).
- **jsdom** is a fake browser that runs inside Node.js, so component tests do not need a real browser.
- **Async Server Components** are not supported by Jest or Vitest yet. Test them with end-to-end tests.

## Types of tests

| Type | What it checks | Example tool |
|---|---|---|
| **Unit** | One function, hook or component, alone | Jest, Vitest |
| **Component** | How a component renders and reacts to props and clicks | React Testing Library, Cypress |
| **Integration** | Several units working together | Jest, Vitest |
| **End-to-end (E2E)** | A full user flow in a real browser, like sign-up | Cypress, Playwright |
| **Snapshot** | The rendered output did not change by accident | Jest |

## Example: test a button

```jsx
// components/Button.js
export default function Button({ label, onClick }) {
  return <button onClick={onClick}>{label}</button>
}
```

```jsx
// components/Button.test.js
import { render, screen, fireEvent } from '@testing-library/react'
import Button from './Button'

test('calls onClick when clicked', () => {
  const handleClick = jest.fn() // a fake function that records its calls
  render(<Button label="Click me" onClick={handleClick} />)
  fireEvent.click(screen.getByText(/click me/i))
  expect(handleClick).toHaveBeenCalled()
})
```

Run it with `npm test`. Output: the terminal marks the test as passed. GfG also installs `jest-html-reporter` to get an HTML report that you can open in a browser.

**Next.js 16 note:** GfG's `jest.config.js` only sets `testEnvironment: "jsdom"`. A Next.js app has no Babel config, so plain Jest cannot read the JSX. Wrap the config with `next/jest` (10.2). React Testing Library also needs `@testing-library/dom` installed next to it.

## Remember for interviews

- Unit test = one piece, alone, in jsdom. E2E test = the whole app in a real browser, like a user.
- React Testing Library tests what the user sees (text, roles, labels), not the component's inner state.
- `jest.fn()` makes a fake function, so you can check that a click handler was called.
- Async Server Components: use E2E tests, because Jest and Vitest do not support them yet.

---

Source: [Unit Testing in Next.js](https://www.geeksforgeeks.org/reactjs/unit-testing-in-next-js-ensuring-code-quality-in-your-project/)

[Chapter 10 home](README.md) | Next: [10.2 Testing with Jest](02-jest.md)
