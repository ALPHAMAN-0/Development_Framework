# 4.2 Controlling CSS Module Specificity

> **In one line:** **Specificity** decides which CSS rule wins when two rules style the same element. CSS Modules keep it under control by giving every class a unique, local name.

## Simple idea

In a big office, two people called "Sam" cause mix-ups. Call them "Sam from Sales" and "Sam from Support", and the mix-ups stop. A CSS Module adds the "team name" (its file) to every class.

## Key points

- In plain CSS, `.button` in one file can override `.button` in another. The more specific rule wins, or the one loaded last.
- A CSS Module renames `.button` to something like `Button_button__x7d2a`. Classes from different files can no longer collide, even with third-party CSS.
- Each module class is one class selector, so specificity stays low and equal. You rarely need `!important`.
- If two module classes style the same element, the **import order** decides the winner (see 4.1).
- To be more specific on purpose, nest classes in the same module: `.card .title { ... }`.
- **Approach 1 (GfG): one module per component.** Pair `Button.js` with `Button.module.css` and `Header.js` with `Header.module.css`. The component tree keeps the styles organised and isolated.
- **Approach 2 (GfG): dynamic styling with scoped CSS variables.** Pass a value as a CSS custom property, and let the CSS read it with `var()`.

## Approach 1: each component with its own module

```css
/* components/Button.module.css */
.button {
  padding: 10px 20px;
  background-color: lightblue;
  border: none;
  border-radius: 5px;
}
```

```jsx
// components/Button.js
import styles from './Button.module.css'

export default function Button({ children }) {
  return <button className={styles.button}>{children}</button>
}
```

`Header.module.css` could also have a `.button` class. The two never affect each other.

## Approach 2: scoped CSS variables

```jsx
// components/ProfileCard.js
// ProfileCard.module.css: .card { background-color: var(--card-bg); padding: 20px; }
import styles from './ProfileCard.module.css'

export default function ProfileCard({ name, jobTitle, backgroundColor }) {
  return (
    <div className={styles.card} style={{ '--card-bg': backgroundColor }}>
      <h2>{name}</h2>
      <p>{jobTitle}</p>
    </div>
  )
}
```

Output: `<ProfileCard backgroundColor="lightblue" ... />` and `<ProfileCard backgroundColor="lightpink" ... />` show two cards, each with its own color. The variable lives only on its own card.

GfG (Pages Router) builds the CSS string in a helper and injects it with `<style jsx>`. Two fixes: CSS reads a variable with `var(--name)`, not `let(--name)` as GfG writes. And in the App Router, `<style jsx>` (styled-jsx) works only in Client Components (see 4.4). The version above needs neither.

## Remember for interviews

- CSS Modules make class names local, so there are no global clashes.
- Same specificity on the same element: the CSS imported later wins.
- Use CSS variables (`var(--x)`) for values that change with props.

---

Source: [Controlling the specificity of CSS Modules in a Next.js App](https://www.geeksforgeeks.org/nextjs/controlling-the-specificity-of-css-modules-in-a-next-js-app/)

Previous: [4.1 Adding Stylesheets: Global CSS and CSS Modules](01-adding-stylesheets.md) | [Chapter 4 home](README.md) | Next: [4.3 Sass](03-sass.md)
