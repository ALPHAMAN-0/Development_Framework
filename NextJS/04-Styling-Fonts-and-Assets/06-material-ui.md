# 4.6 Material UI

> **In one line:** **Material UI (MUI)** is a React library of ready-made components (buttons, cards, dialogs, app bars) that follow Google's **Material Design**, and it works in Next.js with a small setup.

## Simple idea

Instead of building furniture from raw wood, you buy flat-pack pieces from one shop. They all match, and you only put them together. MUI is that shop for UI parts.

## Key points

- MUI gives themed components such as `Button`, `Typography`, `Card`, `Dialog` and `AppBar`.
- It styles them with **Emotion**, a CSS-in-JS library (4.4), so you install Emotion too.
- A **theme** made with `createTheme` sets colours, fonts and spacing for all components. **`ThemeProvider`** passes the theme down, and **`CssBaseline`** resets the browser's default styles.
- For the App Router, the `@mui/material-nextjs` package gives **`AppRouterCacheProvider`**. It collects Emotion's CSS during server rendering, so pages arrive already styled.
- MUI components are Client Components inside. A Server Component page can render them, as long as it passes no functions (like `onClick`) and uses no state. Put `'use client'` at the top of files that use state, effects or event handlers.
- MUI is not part of Next.js, so its own Next.js guide (mui.com) is the reference for this setup.

## Steps

1. `npx create-next-app@latest my-next-mui`, then `cd my-next-mui`.
2. Install: `npm install @mui/material @emotion/react @emotion/styled @mui/material-nextjs @emotion/cache`.
3. Create a theme file and wrap the root layout.
4. Use MUI components in your pages.

## Example

```jsx
// app/theme.js
'use client'
import { createTheme } from '@mui/material/styles'

const theme = createTheme({
  palette: {
    primary: { main: '#1976d2' },
    secondary: { main: '#9c27b0' },
  },
})
export default theme
```

```jsx
// app/layout.js
import { AppRouterCacheProvider } from '@mui/material-nextjs/v16-appRouter'
import { ThemeProvider } from '@mui/material/styles'
import CssBaseline from '@mui/material/CssBaseline'
import theme from './theme'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <AppRouterCacheProvider>
          <ThemeProvider theme={theme}>
            <CssBaseline />
            {children}
          </ThemeProvider>
        </AppRouterCacheProvider>
      </body>
    </html>
  )
}
```

```jsx
// app/page.js
import { Button, Typography } from '@mui/material'

export default function Home() {
  return (
    <main style={{ padding: '20px' }}>
      <Typography variant="h4">Welcome to Material UI</Typography>
      <Button variant="contained" color="secondary">Get Started</Button>
    </main>
  )
}
```

Output: a large "Welcome to Material UI" heading and a purple "Get Started" button.

To make the button do something, move it into a component file with `'use client'` and add `onClick` there.

**Next.js 16 note:** the import path names a Next.js version. GfG uses `@mui/material-nextjs/v15-appRouter`. The current package also has `v16-appRouter`, which matches Next.js 16. Check MUI's Next.js guide if your versions differ.

## Remember for interviews

- Install `@mui/material @emotion/react @emotion/styled`. For the App Router, add `@mui/material-nextjs` and wrap the root layout in `AppRouterCacheProvider`.
- `createTheme` + `ThemeProvider` give the whole app one consistent look.
- MUI with state or event handlers needs `'use client'`.

---

Source: [Using Material-UI with Next.js](https://www.geeksforgeeks.org/reactjs/how-to-use-material-ui-with-next-js/)

Previous: [4.5 Tailwind CSS](05-tailwind-css.md) | [Chapter 4 home](README.md) | Next: [4.7 Importing Images](07-importing-images.md)
