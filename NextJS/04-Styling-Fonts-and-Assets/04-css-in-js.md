# 4.4 CSS-in-JS

> **In one line:** **CSS-in-JS** means writing CSS inside JavaScript files with a library like **styled-components**. In the App Router it works only in **Client Components** and needs a **style registry**.

## Simple idea

Usually the clothes (CSS) and the person (component) are kept in separate rooms. CSS-in-JS sews the clothes onto the person. Each component carries its own styles, and the styles can change with props, like a jacket that changes colour with the weather.

## Key points

- Styles live next to the component, are scoped to it and can read props: `` color: ${(p) => (p.primary ? 'blue' : 'darkblue')}; ``.
- The Next.js docs list these as working in App Router Client Components: `styled-components`, `styled-jsx`, `@mui/material`, `@mui/joy`, `chakra-ui`, `pandacss`, `stylex`, `tamagui`, `tss-react`, `vanilla-extract`, `kuma-ui` and more. Emotion support is still in progress.
- Runtime CSS-in-JS builds styles with React context while the app runs, so the files that use it need **`'use client'`**. Server Components cannot use it.
- For server rendering, add a **style registry**: a Client Component that collects the CSS made during a render and puts it into the HTML with the **`useServerInsertedHTML`** hook. Wrap the root layout's `children` with it.
- For styled-components, also turn on the compiler: `compiler: { styledComponents: true }` in `next.config.js`.
- CSS Modules and Tailwind have no runtime, so they also work in Server Components.

## Steps (styled-components)

1. `npx create-next-app@latest my-app`, then `cd my-app`.
2. `npm install styled-components`.
3. Add `compiler: { styledComponents: true }` to `next.config.js`.
4. Create the registry and wrap the root layout with it.
5. Write styled components in `'use client'` files.

## The registry

```jsx
// app/lib/registry.js
'use client'
import { useState } from 'react'
import { useServerInsertedHTML } from 'next/navigation'
import { ServerStyleSheet, StyleSheetManager } from 'styled-components'

export default function StyledComponentsRegistry({ children }) {
  const [sheet] = useState(() => new ServerStyleSheet())

  useServerInsertedHTML(() => {
    const styles = sheet.getStyleElement()
    sheet.instance.clearTag()
    return <>{styles}</>
  })

  if (typeof window !== 'undefined') return <>{children}</>
  return <StyleSheetManager sheet={sheet.instance}>{children}</StyleSheetManager>
}
```

In `app/layout.js`, import it and wrap the body content: `<body><StyledComponentsRegistry>{children}</StyledComponentsRegistry></body>`.

## Example

```jsx
// app/page.js
'use client' // styled-components runs in the browser

import styled from 'styled-components'

const StyledButton = styled.button`
  background-color: #3498db;
  color: white;
  padding: 10px 20px;
  border-radius: 5px;
`

export default function Home() {
  return <StyledButton>Click Me</StyledButton>
}
```

Output: a blue "Click Me" button. Its CSS is already in the HTML from the server, so there is no flash of unstyled content.

GfG fixes: you do not need `npm install -g next` (create-next-app installs Next.js). The package is `styled-components` (GfG's package.json shows `styled-component`). GfG also skips the registry, which can make the page flash without styles on first load.

## Remember for interviews

- CSS-in-JS in the App Router = Client Components + a style registry (`useServerInsertedHTML`).
- Server Components cannot use runtime CSS-in-JS. Use CSS Modules or Tailwind there.
- styled-components also needs `compiler.styledComponents: true` in `next.config.js`.

---

Source: [CSS-in-JS Next JS](https://www.geeksforgeeks.org/reactjs/css-in-js-next-js/)

Previous: [4.3 Sass](03-sass.md) | [Chapter 4 home](README.md) | Next: [4.5 Tailwind CSS](05-tailwind-css.md)
