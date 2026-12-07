# 4.8 Static Files and the public Folder

> **In one line:** Files you put in the **`public`** folder are served as they are from the root URL `/`, so `public/images/logo.png` is at `/images/logo.png`.

## Simple idea

The `public` folder is a shop window. Whatever you put in the window, anyone passing by can see, exactly as it is. No shop assistant (no code) is needed to hand it over.

## Key points

- **Static files** are the same for every visitor: images, SVGs, PDFs, icons, `robots.txt`, plain HTML or JS files.
- `public/` sits in the project root, next to `app/`.
- Link to a file from `/`, **without** the word `public`: `public/geeksforgeeks.png` becomes `/geeksforgeeks.png`.
- Subfolders keep their path: `public/images/dummyimage.png` becomes `/images/dummyimage.png`.
- Only `public/` serves files at their own URL. Files in `app/` or `components/` are code, not URLs (special metadata files are the exception).
- Next.js cannot safely cache `public` files, because they may change. They are sent with `Cache-Control: public, max-age=0`.
- In the App Router, prefer **metadata files** inside `app/` for `favicon.ico`, `robots.txt` and the sitemap (see 9.4).
- **Pages Router (older):** a file in `public/` must not have the same name as a page in `pages/`, or you get an error.

## Example

```text
my-app/
├── app/
│   └── page.js
└── public/
    ├── geeksforgeeks.png     -> /geeksforgeeks.png
    └── images/
        └── dummyimage.png    -> /images/dummyimage.png
```

```jsx
// app/page.js
import Image from 'next/image'

export default function Home() {
  return (
    <main>
      <h1>My Awesome Next App</h1>
      <Image src="/geeksforgeeks.png" alt="GfG logo" width={500} height={100} />
      <a href="/images/dummyimage.png">Open the image</a>
    </main>
  )
}
```

Output: the page shows the heading and the GfG logo. Visiting `http://localhost:3000/images/dummyimage.png` opens the image file directly.

GfG fixes: its syntax example `<Image src="/images/dummyimage.png" width={400} />` misses `height` and `alt`, and a path string needs both. GfG also starts the app with `npm start`, which serves a production build. Run `npm run build` first, or use `npm run dev` while you develop.

## Remember for interviews

- `public/` holds static files, served from `/`.
- Never put `public` in a URL or a `src` string: write `src="/logo.png"`, not `src="/public/logo.png"`.
- `public` files are served with `max-age=0`, so the browser checks for a new version each time.

---

Source: [Next.js Static File Serving](https://www.geeksforgeeks.org/nextjs/nextjs-static-file-serving/)

Previous: [4.7 Importing Images](07-importing-images.md) | [Chapter 4 home](README.md) | Next: [4.9 Fonts with next/font](09-fonts.md)
