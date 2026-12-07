# 9.6 Google Analytics

> **In one line:** **Google Analytics (GA4)** counts and describes your visitors. You add it to a Next.js app by loading Google's **gtag.js** script with `next/script` in the root layout, or with the ready-made `GoogleAnalytics` component.

## Simple idea

A shop puts a people counter at the door and notes which shelves people stop at. The owner then knows what is popular and where people leave. Google Analytics is that counter for a website.

## Key points

- GA shows traffic, viewed pages, where visitors come from, and who is on the site right now (**Realtime** report).
- In GA you create an **account**, then a **property** (one site or app to track), then a **Web data stream** with your site URL. GA then gives you a **Measurement ID** like `G-XXXXXXXXXX`.
- Keep the ID in an environment variable named **`NEXT_PUBLIC_GA_ID`**. The `NEXT_PUBLIC_` prefix lets browser code read it (it is inlined at build time). The ID is not a secret (see [Chapter 7](../07-Authentication-and-Security/README.md)).
- Put the scripts in the **root layout** (`app/layout.js`) so every page is tracked. `next/script` loads a script **only once**, even when the user moves between pages.
- An inline `<Script>` needs a unique **`id`**.
- GA4 counts page changes made by client-side navigation by itself, when **Enhanced Measurement** ("page changes based on browser history events") is on.

## Steps

1. Create the GA account, property and Web data stream. Copy the Measurement ID.
2. Add it to `.env.local`:
   ```text
   NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
   ```
3. Add the scripts to the root layout (below).
4. Deploy the app (GfG uses Vercel, see [Chapter 11](../11-Configuration-and-Deployment/README.md)), open the site and watch yourself appear in the Realtime report.

## Example: gtag.js with next/script

```jsx
// app/layout.js
import Script from 'next/script';

const GA_ID = process.env.NEXT_PUBLIC_GA_ID;

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
      <Script src={`https://www.googletagmanager.com/gtag/js?id=${GA_ID}`} />
      <Script id="google-analytics">
        {`window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${GA_ID}');`}
      </Script>
    </html>
  );
}
```

Both scripts use the default strategy, `afterInteractive`: they load early, but only after part of the page is hydrated (made interactive).

## Example: the @next/third-parties component

Install it with `npm install @next/third-parties@latest` (the docs still call this library experimental).

```jsx
// app/layout.js
import { GoogleAnalytics } from '@next/third-parties/google';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
      <GoogleAnalytics gaId={process.env.NEXT_PUBLIC_GA_ID} />
    </html>
  );
}
```

To track a custom event, call `sendGAEvent('event', 'buttonClicked', { value: 'xyz' })` from a button's `onClick` in a Client Component.

**Next.js 16 note:** GfG puts the scripts in `page.js` (labelled `pages/index.js`), talks about `_app.js`, gives both scripts the same `id` and hard-codes the ID. In the App Router, use the root layout, give the inline script its own `id`, and read the ID from an env variable. The `async` prop is not needed: `next/script` handles loading.

**Pages Router (older):** the same `<Script>` tags (or `<GoogleAnalytics>`) go in `pages/_app.js`.

## Remember for interviews

- Root layout + `next/script` (default `afterInteractive`), or `<GoogleAnalytics gaId="G-..." />` from `@next/third-parties/google`.
- Values read in the browser need the `NEXT_PUBLIC_` prefix.
- An inline `<Script>` must have an `id`.

---

Source: [How to Add Google Analytics to a Next.js Application?](https://www.geeksforgeeks.org/reactjs/how-to-add-google-analytics-to-a-next-js-application/)

Previous: [9.5 generateImageMetadata](05-generateimagemetadata.md) | [Chapter 9 home](README.md) | Next: [9.7 Summary and Practice](07-summary-and-practice.md)
