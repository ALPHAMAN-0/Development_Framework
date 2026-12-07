# 8.7 Bundle Optimization

> **In one line:** **Bundle optimization** means making the files the browser downloads (mostly JavaScript, and images) smaller, so the page loads and becomes usable faster.

## Simple idea

Before a flight you weigh your bag. You take out what you do not need, swap heavy things for light ones, and send big items later by post. The bag is lighter, so you move faster.

## Key points

- `npm run build` makes the production build in the **`.next`** folder. The code is compiled, **minified**, split into chunks (8.3) and **tree-shaken** (unused code is removed).
- GfG's tips, in order:
  1. **Dynamic imports** for parts not visible at first (8.4).
  2. **Right image format:** SVG for logos and icons, WebP for photos (often 25 to 75% smaller than JPEG or PNG).
  3. **Fast LCP** (aim for under 2.5 s): never lazy load the LCP image, preload it (in Next.js with `<Image preload>`, not a hand-written `<link rel="preload">`), use a CDN, load only the critical CSS first.
  4. **Lazy load images** lower on the page (`next/image` does it by default).
  5. **Intersection Observer:** render a heavy component only when it scrolls into view.
  6. **Specific imports:** import one function, not a whole library.
  7. **`prefetch={false}`** on `<Link>` for links that are rarely clicked.
  8. **Bundle analyzer:** find big libraries, then replace, remove or move them to the server.
- Heavy work that needs no browser (markdown parsing, code highlighting) belongs in a **Server Component**: its library never reaches the browser.
- `experimental.optimizePackageImports: ['my-icon-lib']` in `next.config.js` loads only the parts of a package you use. Many packages (`lucide-react`, `date-fns`, `lodash-es`, `@mui/material`, `react-icons/*`) get this automatically.

## Example: specific imports

```js
// app/lib/helpers.js
import _ from 'lodash'; // bad: the whole library comes along
import remove from 'lodash/remove'; // good: only one function
```

## Example: render only when visible

```jsx
// app/components/LazySection.js
'use client'; // uses refs, state and effects

import { useEffect, useRef, useState } from 'react';
import dynamic from 'next/dynamic';

const Starworld = dynamic(() => import('./Starworld'));

export default function LazySection() {
  const ref = useRef(null);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) setVisible(true);
    });
    observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  return <div ref={ref} style={{ minHeight: 200 }}>{visible && <Starworld />}</div>;
}
```

## Example: analyze the bundle

```bash
npx next analyze           # Turbopack analyzer, opens a treemap in the browser
npx next analyze --output  # saves it to .next/diagnostics/analyze instead
```

**Next.js 16 note:** GfG uses `@next/bundle-analyzer`. It is a **webpack** plugin (wrap the config, then run `ANALYZE=true` with a webpack build). Turbopack is the default bundler in 16, and since **16.1** it has a built-in analyzer: `next analyze`. Also, `next build` no longer prints JS bundle sizes (removed in 16).

**Next.js 16 note:** GfG writes `<Link href="/career" prefetch={false}><a>Career</a></Link>`. No inner `<a>` is needed since Next.js 13. In the App Router, `prefetch={false}` turns prefetching off fully, even on hover (hover prefetch is Pages Router behavior). Prefetching happens only in production, not at build time, and it saves network requests, not bundle size.

## Remember for interviews

- Turbopack: `next analyze`. Webpack: `@next/bundle-analyzer` with `ANALYZE=true`.
- Tree shaking removes unused code, but a whole-library import (like `import _ from 'lodash'`) can still pull everything in. Import single functions, or use `optimizePackageImports`.
- Moving heavy, non-interactive work to Server Components is the easiest way to shrink the client bundle.

---

Source: [Next.js Bundle Optimization to improve Performance](https://www.geeksforgeeks.org/javascript/nextjs-bundle-optimization-to-improve-performance/)

Previous: [8.6 Caching](06-caching.md) | [Chapter 8 home](README.md) | Next: [8.8 Summary and Practice](08-summary-and-practice.md)
