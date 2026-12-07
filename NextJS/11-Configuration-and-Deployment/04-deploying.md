# 11.4 Deploying a Next.js App

> **In one line:** **Deploying** means making a production build of the app and putting it on a server or platform, so anyone on the internet can open it.

## Simple idea

Cooking at home is development. Opening a restaurant is deployment: the kitchen must serve real guests every day. You can rent your own place (a Node.js server), use a food truck that can park anywhere (Docker), sell packed meals (a static export), or join a food court that runs the place for you (a hosting platform).

## Key points

- Test the production build on your machine first: `npm run build`, then `npm run start` (port 3000). Never use `next dev` in production.
- The docs list **four ways** to deploy:

| Option | Next.js features | How |
|---|---|---|
| **Node.js server** | All | `next build` + `next start` on any host that runs Node.js |
| **Docker** | All | A container image. `output: 'standalone'` keeps it small |
| **Static export** | Limited | `output: 'export'`, upload the `out/` folder to any static host (11.5) |
| **Adapters and platforms** | Varies | Vercel, Netlify, Cloudflare, AWS Amplify, Firebase and others build and host it for you |

- Put secrets in the host's environment variable settings, never in Git. `NEXT_PUBLIC_` values are inlined at build time (see 7.3).
- When you host it yourself, put a **reverse proxy** such as Nginx in front of the Node.js server.

## Docker with standalone output

```js
// next.config.js
module.exports = {
  output: 'standalone', // .next/standalone gets only the files needed to run
}
```

After `next build`, copy `public/` and `.next/static/` into `.next/standalone/` (they are not copied for you), then start the small server with `node .next/standalone/server.js`. A Docker image only needs this folder, not the full `node_modules`.

## Example: deploy on Vercel (GfG's steps)

Vercel is the company that makes Next.js, and it needs no config for it.

1. Create the app and check it at `http://localhost:3000` with `npm run dev`.
2. Push the code to a new GitHub repository:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-repo-url>
git push -u origin main
```

3. On Vercel, add a new project, import the repository, and click **Deploy**.
4. Vercel runs `next build` and gives a live URL like `my-app.vercel.app`. Every new push deploys again.

Output: the app is live on the internet at the new URL.

Other platforms follow the same idea: connect the repository, and they build and host it. Before you push, check that `.env` files are in `.gitignore`.

## Remember for interviews

- `next build` makes the production build, and `next start` serves it. `next dev` is only for development.
- `output: 'standalone'` = a small self-contained server for Docker. `output: 'export'` = static files with no server.
- A Node.js server or Docker supports every feature. A static export does not.

---

Source: [Deploying your Next.js App](https://www.geeksforgeeks.org/reactjs/deploying-your-next-js-app/)

Previous: [11.3 MDX](03-mdx.md) | [Chapter 11 home](README.md) | Next: [11.5 Static HTML Export](05-static-html-export.md)
