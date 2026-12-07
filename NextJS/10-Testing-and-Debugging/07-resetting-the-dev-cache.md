# 10.7 Resetting the Development Cache

> **In one line:** **Resetting the cache** means deleting the saved build files, mainly the **`.next`** folder, so Next.js rebuilds everything from scratch.

## Simple idea

A cook chops vegetables in advance to save time. If some of them go bad, the dish tastes wrong however good the recipe is. Throwing away the old prep and starting fresh fixes it. Deleting `.next` is the same.

## Key points

- Reasons to reset: old code or data still shows after a change, strange build errors, or a stuck dev server after an upgrade or a branch switch.
- The **`.next`** folder holds the build output and the cache. Next.js makes it again on the next `npm run dev` or `npm run build`, so it is **always safe to delete**.
- `.next` is listed in `.gitignore`. Never commit it.
- **Next.js 16 note:** `next dev` now writes to **`.next/dev`**, so dev and build do not clash. Turbopack also saves its work on disk (`.next/dev/cache` for dev, `.next/cache` for builds) to start faster next time. A broken disk cache is one more reason to delete `.next`.

## Ways to reset

1. **Delete `.next`** (the main fix). Stop the server with Ctrl + C, delete the folder, and start again:

```bash
rm -rf .next          # macOS and Linux
# rmdir /s /q .next   # Windows Command Prompt
npm run dev
```

2. **Reinstall packages** when a dependency is broken: `rm -rf node_modules package-lock.json`, then `npm install` (with Yarn: delete `yarn.lock` and run `yarn install`). Deleting the lock file can upgrade packages, so try deleting only `node_modules` first.
3. **Clear the browser cache:** open DevTools (Ctrl + Shift + I), go to the Network tab, tick **Disable cache**, and reload.
4. **Restart after `.env` changes:** the dev server usually reloads `.env` files by itself, but restart it if a new value does not show up. In production, `NEXT_PUBLIC_` values are written into the code at build time, so rebuild after you change them (see 7.3).
5. **Use a script**, so the whole team runs one command on any OS:

```js
// clear-cache.js
const fs = require('fs')
const path = require('path')

fs.rmSync(path.join(__dirname, '.next'), { recursive: true, force: true })
console.log('.next folder deleted')
```

Add `"clear-cache": "node clear-cache.js"` to `scripts` and run `npm run clear-cache`.

**Correction:** GfG suggests `next build --no-cache`. The `next build` command has no such flag. Delete `.next` (or only `.next/cache`) before the build instead.

## Remember for interviews

- `.next` = build output + cache. Deleting it is safe and is the first fix for stale or broken builds.
- There is no `next build --no-cache` flag.
- A stale `.env` value: restart the server. A changed `NEXT_PUBLIC_` variable in production: build again.

---

Source: [How to Reset Next.js Development Cache?](https://www.geeksforgeeks.org/reactjs/how-to-reset-next-js-development-cache/)

Previous: [10.6 ESLint](06-eslint.md) | [Chapter 10 home](README.md) | Next: [10.8 Summary and Practice](08-summary-and-practice.md)
