# 12.10 Next.js Project Ideas

> **In one line:** Building **projects** is the best way to learn Next.js. GfG lists project ideas from **beginner** to **advanced**, and each one practises a different set of features.

## Simple idea

You learn to cook by cooking, not by reading recipes. Start with toast, then a full dinner, then a party menu for twenty guests. Each step uses what you learned before and adds something new.

## Key points

- Projects give hands-on practice and something real to show in a portfolio and in interviews.
- Start small, finish it, and deploy it (11.4). A small finished app beats a big unfinished one.
- Each level adds skills: state and routing, then APIs, databases and auth, then real-time data and payments.
- Reuse the Chapter 12 pieces (carousel, forms, loaders, modals) in your projects.

## Beginner

| Project | What it practises |
|---|---|
| Calculator App | Client Components, `useState`, click events |
| Todo Application | State, lists with keys, forms |
| Notes App | Forms, `localStorage` or a route handler ([Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md)) |
| Quiz App | State, conditional rendering, dynamic routes (2.4) |
| Dictionary App | Fetching an external API (5.7), a search box |
| Weather Monitoring Dashboard | API data, an API key in env variables (7.3), loading UI (12.5) |
| Expense Tracker | Forms, validation (12.4), totals computed from state |
| Task Reminder App | Dates (12.8), timers, `localStorage` |
| Personal Blog Application | SSG with `generateStaticParams` (5.8), MDX (11.3), metadata ([Chapter 9](../09-SEO-Metadata-and-Analytics/README.md)) |
| Recipe Generator | Search, API data, images with `next/image` (8.1) |

## Intermediate

| Project | What it practises |
|---|---|
| URL Shortener | Route handlers, a database (6.9), redirects (2.10) |
| Blogging Platform | Create, edit and delete with Server Actions (5.9), login (7.2) |
| Music Player App | The `<audio>` element, client state, playlists |
| Document Management System | File uploads, auth, protected routes |
| E-Commerce Dashboard | Tables and charts, server data fetching, caching (8.6) |
| Real Estate Listing Platform | Dynamic routes, filters in search params, image galleries (12.1) |
| Event Booking Application | Forms, date picker, database, auth |
| E-Medical Store | Product lists, cart state, a checkout flow |
| Car Rental System | Date ranges, booking rules, database |
| Daily Activity Planner | Dates, create and delete tasks, saved data |

## Advanced

| Project | What it practises |
|---|---|
| E-Commerce App | Full stack: auth, payments, database, cached product pages, SEO |
| Social Networking Platform | Auth, database, image uploads, feeds, nested layouts (3.2) |
| Real-Time Chatting Platform | WebSockets or a real-time service, auth |
| Real-Time Notification System | Live updates, background events |
| Cryptocurrency Tracker | Frequently refreshed data, revalidation, charts |
| Social Media Dashboard | Data from many APIs, charts, auth (GfG lists it at both the intermediate and advanced levels) |

## Remember for interviews

- Pick two or three projects and be ready to explain your choices: SSG or SSR, where the data is fetched, how login works.
- Deploy every project and put the live link and the GitHub link on your CV.
- Real-time features (chat, live notifications) usually need a WebSocket server or a hosted real-time service next to Next.js.

---

Source: [Next.js Projects](https://www.geeksforgeeks.org/blogs/top-nextjs-projects-to-enhance-your-developement/)

Previous: [12.9 Slider](09-slider.md) | [Chapter 12 home](README.md) | Next: [12.11 Summary and Practice](11-summary-and-practice.md)
