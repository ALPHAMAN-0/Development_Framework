# 4.3 Sass

> **In one line:** **Sass** is a CSS preprocessor that adds **variables, nesting and mixins** to CSS. Next.js supports it out of the box once you install the `sass` package.

## Simple idea

Writing plain CSS is like writing a full address on every letter. Sass lets you give a short name to things you reuse ("Mum's house") and group related lines together. In the end it still turns into normal CSS for the browser.

## Key points

- **Sass** means Syntactically Awesome Style Sheets. Install it once with `npm install --save-dev sass`. No config is needed.
- Two syntaxes: **`.scss`** (CSS plus extras, with braces) and **`.sass`** (indented, no braces). Start with `.scss`, because any CSS is already valid SCSS.
- **Global Sass**: import a `.scss` file like a global CSS file. **Scoped Sass**: name it `.module.scss` and use it like a CSS Module (4.1).
- Features: **variables** (`$primary: #333`), **nesting** (child rules inside the parent), **mixins** (reusable blocks of rules) and `&:hover`.
- Change Sass settings with `sassOptions` in `next.config.js`, for example `additionalData` to add a variable to every file.
- A `.module.scss` file can **export** Sass variables to JavaScript with `:export { primaryColor: $primary-color; }`, then use `variables.primaryColor` in JSX.

## Steps

1. Create the app: `npx create-next-app@latest gfg`, then `cd gfg`.
2. Install Sass: `npm install --save-dev sass`.
3. Write `app/style.scss`.
4. Import it in a page or layout: `import './style.scss'`.
5. Run `npm run dev`.

## Example

```scss
// app/style.scss
$box-color: rgb(6, 6, 92);

.container {
  display: flex;
  gap: 10px;

  .box {
    height: 150px;
    width: 150px;
    background-color: $box-color;
  }

  button:hover {
    background-color: black;
  }
}
```

```jsx
// app/page.js
'use client' // needed for useRef and onClick
import { useRef } from 'react'
import './style.scss'

export default function Home() {
  const box = useRef(null)
  const changeColor = (color) => {
    box.current.style.backgroundColor = color
  }
  return (
    <div className="container">
      <div className="box" ref={box}></div>
      <button onClick={() => changeColor('red')}>Red</button>
      <button onClick={() => changeColor('green')}>Green</button>
    </div>
  )
}
```

Output: a dark blue square with two buttons. A click paints the square red or green.

GfG's code never imports the `.scss` file, so none of its styles would apply. Add the `import './style.scss'` line.

**Next.js 16 note:** Turbopack, the default bundler, compiles Sass out of the box. Two limits: custom Sass functions (`sassOptions.functions`) need webpack, and the old `~` prefix for `node_modules` imports does not work (write the package path without it).

## Remember for interviews

- Sass needs only `npm install --save-dev sass`. Then use `.scss` or `.module.scss` files.
- `.scss` is a superset of CSS. `.sass` uses indentation instead of braces.
- `sassOptions` in `next.config.js` changes the Sass settings.

---

Source: [Next.js Styling: Sass](https://www.geeksforgeeks.org/reactjs/next-js-styling-sass/)

Previous: [4.2 Controlling CSS Module Specificity](02-css-modules-specificity.md) | [Chapter 4 home](README.md) | Next: [4.4 CSS-in-JS](04-css-in-js.md)
