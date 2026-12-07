# 2.11 Internationalization (i18n) Routing

> **In one line:** **Internationalization (i18n)** means serving one site in several languages. In the App Router you put every route under an **`app/[lang]/`** folder and use **`proxy.js`** to send each visitor to their language.

## Simple idea

An airport sign shows the same message in several languages, and each traveller reads their own line. URLs can work the same way: `/en/about` and `/hi/about` are the same page with different words.

## Key points

- A **locale** names a language, and sometimes a region: `en-US` (English, United States), `nl` (Dutch, any region).
- Two URL styles: **sub-path routing** (`/fr/products`) and **domain routing** (`my-site.fr/products`).
- The browser sends the user's languages in the **`Accept-Language`** header. Use it to choose the best locale.
- The App Router has **no built-in i18n setting**. Use a dynamic segment `app/[lang]/` that holds all pages (the root layout can move to `app/[lang]/layout.js` too), plus a proxy that redirects `/about` to `/en/about`.
- Translations live in **dictionaries**: one JSON file per language, such as `{ "navigation": { "home": "Home" } }`. They load on the server, so they add no JavaScript to the browser.
- A **language switcher** is a small Client Component with `<Link>`s to `/en/...` and `/hi/...`. `generateStaticParams` can pre-build every language (5.8).

## Step 1: load a dictionary

```js
// app/[lang]/dictionaries.js
import 'server-only'; // stops this file from being used in the browser

const dictionaries = {
  en: () => import('./dictionaries/en.json').then((m) => m.default),
  hi: () => import('./dictionaries/hi.json').then((m) => m.default),
};

export const hasLocale = (locale) => locale in dictionaries;
export const getDictionary = async (locale) => dictionaries[locale]();
```

## Step 2: use it in a page

```jsx
// app/[lang]/page.js
import { notFound } from 'next/navigation';
import { getDictionary, hasLocale } from './dictionaries';

export default async function Home({ params }) {
  const { lang } = await params;
  if (!hasLocale(lang)) notFound();
  const dict = await getDictionary(lang);
  return <h1>{dict.page.home.title}</h1>;
}
```

Output: `/en` shows "Welcome to NextJs i18n", and `/hi` shows the Hindi title.

## Step 3: send visitors to their language

```js
// proxy.js
import { NextResponse } from 'next/server';

const locales = ['en', 'hi'];

export function proxy(request) {
  const { pathname } = request.nextUrl;
  const hasLang = locales.some((l) => pathname === `/${l}` || pathname.startsWith(`/${l}/`));
  if (hasLang) return;

  const wanted = request.headers.get('accept-language') ?? '';
  const locale = wanted.startsWith('hi') ? 'hi' : 'en';
  request.nextUrl.pathname = `/${locale}${pathname}`;
  return NextResponse.redirect(request.nextUrl);
}

export const config = { matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'] };
```

Output: a Hindi browser that opens `/about` lands on `/hi/about`. Real apps pick the locale with libraries such as `negotiator` and `@formatjs/intl-localematcher`.

## Pages Router (older): the built-in i18n config

The Pages Router has an **`i18n`** key in `next.config.js`, for example `i18n: { locales: ['en-US', 'fr', 'nl-NL'], defaultLocale: 'en-US' }`. Then `pages/blog.js` is served at `/blog`, `/fr/blog` and `/nl-nl/blog` (the default locale has no prefix), and Next.js detects the language at `/` by itself. This key does nothing for `app/` routes.

**Correction:** GfG installs `next-i18next`, a Pages Router library, but its code never uses it. The dictionary approach needs no package. GfG also stores Hindi text in `de.json` (the code for German) under the key `hn`. Use the real code `hi` and name the file `hi.json`.

## Remember for interviews

- App Router i18n = `app/[lang]/` + dictionaries + proxy for detection. Pages Router i18n = the `i18n` key in `next.config.js`.
- The locale comes from the **`Accept-Language`** header (or a cookie that stores the user's choice).

---

Source: [Next JS Routing: Internationalization](https://www.geeksforgeeks.org/reactjs/next-js-routing-internationalization/)

Previous: [2.10 Redirects](10-redirects.md) | [Chapter 2 home](README.md) | Next: [2.12 Summary and Practice](12-summary-and-practice.md)
