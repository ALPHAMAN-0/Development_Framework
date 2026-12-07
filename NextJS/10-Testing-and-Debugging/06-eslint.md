# 10.6 ESLint

> **In one line:** **ESLint** is a **linter**: it reads your code without running it and reports bugs and bad patterns. Next.js ships its rules in the **`eslint-config-next`** package.

## Simple idea

ESLint is a spell checker for code. It underlines mistakes while you type, like an `<img>` without `next/image` or a hook in the wrong place, before the code ever runs.

## Key points

- Install: `npm install -D eslint eslint-config-next`. New apps from `create-next-app` already have it.
- `eslint-config-next` includes the Next.js plugin (`@next/eslint-plugin-next`) and the recommended rules of `eslint-plugin-react` and `eslint-plugin-react-hooks`.
- Presets: `eslint-config-next` (base) and **`eslint-config-next/core-web-vitals`** (turns rules that hurt Core Web Vitals into errors, recommended). TypeScript projects add `eslint-config-next/typescript`.
- The config file is the **flat config** **`eslint.config.mjs`** in the project root.
- Sample Next.js rules: `no-img-element` (use `next/image`), `no-html-link-for-pages` (use `<Link>`), `no-sync-scripts`, `no-async-client-component`.
- Run ESLint in your editor (with an ESLint extension) and in CI, so every push is checked.

## Setup

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from 'eslint/config'
import nextVitals from 'eslint-config-next/core-web-vitals'

export default defineConfig([
  ...nextVitals,
  { rules: { 'react/no-unescaped-entities': 'off' } }, // turn one rule off
  globalIgnores(['.next/**', 'out/**', 'build/**', 'next-env.d.ts']),
])
```

```json
"scripts": {
  "lint": "eslint ."
}
```

Run `npm run lint`. Output: a list of problems (file, line, rule name), or nothing when the code is clean. `npx eslint . --fix` fixes the simple ones for you.

## GfG's way vs Next.js 16

GfG shows the older setup. It does not work in Next.js 16 as written.

| GfG (older) | Next.js 16 |
|---|---|
| `.eslintrc` file, or `"eslintConfig": { "extends": "next" }` in `package.json` | Flat config in `eslint.config.mjs` |
| `parserOptions` with `babel-eslint`, `env: browser, node` | Not needed: `eslint-config-next` sets the parser and globals |
| `next lint` command | **Removed**. Run `eslint` directly |
| `next build` also runs the linter | `next build` **no longer lints** |
| `eslint` key in `next.config.js` | Removed |

**Next.js 16 note:** to move an old project, run the codemod `npx @next/codemod@canary next-lint-to-eslint-cli .`. It creates `eslint.config.mjs` and changes the `lint` script from `next lint` to `eslint .`. Because the build no longer lints, add `npm run lint` as its own step in CI.

## Remember for interviews

- ESLint is **static analysis**: it finds problems without running the code. Prettier only formats.
- Next.js 16 removed `next lint`, and `next build` no longer lints. Use the ESLint CLI with `eslint.config.mjs`.
- `core-web-vitals` is the recommended preset: it turns rules that hurt page speed (like `no-sync-scripts` and `no-html-link-for-pages`) from warnings into errors.

---

Source: [Next.js ESLint](https://www.geeksforgeeks.org/nextjs/next-js-eslint/)

Previous: [10.5 Testing with Playwright](05-playwright.md) | [Chapter 10 home](README.md) | Next: [10.7 Resetting the Development Cache](07-resetting-the-dev-cache.md)
