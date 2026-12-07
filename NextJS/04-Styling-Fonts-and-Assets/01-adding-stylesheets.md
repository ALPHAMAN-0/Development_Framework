# 4.1 Adding Stylesheets: Global CSS and CSS Modules

> **In one line:** In Next.js you `import` CSS files: a **global stylesheet** styles the whole app, and a **CSS Module** (`*.module.css`) styles one component only.

## Simple idea

A school has rules for everyone, like the uniform, and rules for one class, like "this class sits in a circle". Global CSS is the school rule. A CSS Module is the class rule: it cannot leak into other classrooms.

## Key points

- **Global CSS**: import it once in the **root layout** (`app/layout.js`). Its rules apply to every route.
- **CSS Module**: name the file `Name.module.css`. Import it as an object and use `styles.className`.
- A CSS Module makes **unique class names** at build time (like `Navbar_current__a1b2c`), so the same class name in two files never clashes.
- **Package CSS** from `node_modules`, like Bootstrap, can be imported in the root layout or in any component.
- In the App Router, global CSS can be imported in any layout, page or component. Keep it for truly global rules, because Next.js does not remove those styles when you navigate away.
- The **order of imports** sets the order of the CSS. In production, Next.js merges and minifies all CSS into small files per route.
- **Pages Router (older):** global CSS may only be imported in `pages/_app.js`.

## Syntax

| What | Code |
|---|---|
| Global file | `import './globals.css'` |
| CSS Module | `import styles from './Navbar.module.css'` |
| Use a module class | `className={styles.current}` |
| Package CSS | `import 'bootstrap/dist/css/bootstrap.min.css'` |

## Example: global CSS

```css
/* app/globals.css */
body {
  background-color: #1e293b;
  color: white;
  font-family: Arial, sans-serif;
}
```

```jsx
// app/layout.js
import './globals.css'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

Output: every page now has a dark blue background and white Arial text.

## Example: CSS Module

GfG's navbar marks the current page in red. `Navbar.module.css` holds one rule: `.current { color: indianred; text-decoration: none; }`.

```jsx
// components/Navbar.js
import Link from 'next/link'
import styles from './Navbar.module.css'

export default function Navbar({ current }) {
  return (
    <ul>
      <li>
        <Link href="/">Home page</Link>{' '}
        {current === 'home' && <span className={styles.current}>current page</span>}
      </li>
      <li>
        <Link href="/user">Products page</Link>{' '}
        {current === 'user' && <span className={styles.current}>current page</span>}
      </li>
    </ul>
  )
}
```

Output: `app/page.js` renders `<Navbar current="home" />`, so the words "current page" show in red next to "Home page" only.

## Remember for interviews

- Global CSS goes in the root layout (App Router) or in `_app.js` (Pages Router, older).
- Only files ending in `.module.css` are CSS Modules.
- CSS Modules avoid class name clashes by making unique names.

---

Source: [Add Stylesheet in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-stylesheet-in-next-js/)

[Chapter 4 home](README.md) | Next: [4.2 Controlling CSS Module Specificity](02-css-modules-specificity.md)
