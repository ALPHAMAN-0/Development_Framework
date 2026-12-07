# 8.4 Dynamic Import (next/dynamic)

> **In one line:** **`next/dynamic`** loads a component's code only when the component is first rendered, so it is left out of the page's first JavaScript download.

## Simple idea

A restaurant does not cook every dish when it opens. It cooks a dish when someone orders it. After the first order, the cook knows the recipe, so the next order is quick.

## Key points

- `next/dynamic` combines React's **`React.lazy()`** and **`<Suspense>`** in one helper. It works the same in the App Router and the Pages Router.
- The code is fetched the **first time the component renders**. Once loaded, it is not fetched again.
- Each dynamic import makes its **own chunk** (nested ones too) and adds **one more network request**. So use it for big or rarely used parts, not for every small component.
- **`loading`** option: a placeholder shown while the code arrives.
- **`ssr: false`** option: skip the server prerender, for libraries that touch `window` or `document` when they are imported. It works **only in Client Components**. In a Server Component it is an error.
- Write the path as a plain string inside `dynamic()` (not a variable or a template string), and call `dynamic()` at the top level of the file, not inside a component.

## Syntax

```jsx
// app/dashboard/Panels.js
'use client'; // ssr: false is only allowed in a Client Component

import dynamic from 'next/dynamic';

const Chart = dynamic(() => import('../components/Chart'), {
  loading: () => <p>Loading chart...</p>, // optional placeholder
  ssr: false, // optional, Client Components only
});

// A named export: pick it from the loaded module
const Hello = dynamic(() =>
  import('../components/hello').then((mod) => mod.Hello)
);
```

## Example: load a component on a click

```jsx
// app/page.js
'use client'; // needs useState and onClick

import { useState } from 'react';
import dynamic from 'next/dynamic';
import Hello from '../components/Hello';

const GFG = dynamic(() => import('../components/GFG'));

export default function Home() {
  const [showComp, setShowComp] = useState(false);
  return (
    <div>
      {showComp ? <GFG /> : <Hello />}
      <button onClick={() => setShowComp(!showComp)}>Toggle Component</button>
    </div>
  );
}
```

Output: the page shows "Hello Geeks". After the first click it shows "Welcome to GeeksforGeeks", and only then does the browser download the `GFG` chunk. Later clicks do not download it again.

## Normal import vs next/dynamic

| | Normal `import` | `next/dynamic` |
|---|---|---|
| When the code loads | With the page | When first rendered |
| Where the code goes | In the page bundle | In its own chunk |
| Placeholder | None | `loading` option |
| Good for | Small parts that are always visible | Modals, charts, maps, editors |

## Remember for interviews

- `next/dynamic` = `React.lazy` + `Suspense`, plus the `loading` and `ssr` options.
- `ssr: false` is allowed only inside a Client Component (`'use client'`).
- Every dynamic import is an extra request: lazy load what is big or rarely opened, and import small things normally.

---

Source: [Next.js Dynamic Import](https://www.geeksforgeeks.org/nextjs/next-js-dynamic-import/)

Previous: [8.3 Code Splitting](03-code-splitting.md) | [Chapter 8 home](README.md) | Next: [8.5 Lazy Loading](05-lazy-loading.md)
