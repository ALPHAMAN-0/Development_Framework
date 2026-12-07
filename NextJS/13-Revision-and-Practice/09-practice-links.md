# 13.9 Practice Links

GfG has no quiz for Next.js, so practice here means **building things** and **answering aloud**.
Use the GfG tutorial, its interview page, its practice examples and its project list, then check your work against the official docs.

## GfG Pages

| Page | Good for |
|---|---|
| [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/) | The full topic list these notes follow (Chapters 1-12), in GfG's order |
| [Next.js Interview Questions and Answers](https://www.geeksforgeeks.org/reactjs/next-js-interview-questions-answers/) | The 50 questions for oral practice. [13.6](06-interview-questions-basics-routing-rendering.md) to [13.8](08-interview-questions-performance-auth-deployment.md) answer every one, with Next.js 16 updates |
| [Next.js Projects](https://www.geeksforgeeks.org/blogs/top-nextjs-projects-to-enhance-your-developement/) | Project ideas in three levels: beginner, intermediate and advanced ([12.10](../12-Practice-Code-Examples/10-project-ideas.md)) |

## Official Next.js Pages

| Page | Good for |
|---|---|
| [Next.js Docs](https://nextjs.org/docs) | The reference for every API. When an article and the docs disagree, the docs win |
| [Learn Next.js](https://nextjs.org/learn) | The free official course: build a full app step by step with the App Router |

## Build These to Practise ([Chapter 12](../12-Practice-Code-Examples/README.md))

Each one is a small feature from the GfG tutorial. Build it as GfG shows, then make it fit the App Router: decide which part needs `'use client'` and keep the rest on the server.

| Feature | GfG article | It practises | Notes |
|---|---|---|---|
| Image carousel | [Way to add Image Carousel in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-image-carousel-in-next-js/) | A client library (`react-responsive-carousel`), `'use client'`, `next/image` | [12.1](../12-Practice-Code-Examples/01-image-carousel.md) |
| Video player | [Why to add Video Player in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-video-player-in-nextjs/) | `react-player`, a video from a URL (YouTube, Vimeo or a file in `public/`) | [12.2](../12-Practice-Code-Examples/02-video-player.md) |
| YouTube videos | [Way to add Youtube Videos in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-youtube-videos-in-next-js/) | `react-youtube`, embedding third-party content | [12.3](../12-Practice-Code-Examples/03-youtube-videos.md) |
| Form validation | [Add Form Validation In Next.js](https://www.geeksforgeeks.org/reactjs/how-to-add-form-validation-in-next-js/) | `useState`, controlled inputs, error messages. Then redo it with a Server Action | [12.4](../12-Practice-Code-Examples/04-form-validation.md) |
| Skeleton loading | [Way to add Skeleton Loading in NextJS](https://www.geeksforgeeks.org/nextjs/how-to-add-skeleton-loading-in-nextjs/) | `react-loading-skeleton`, then the same skeleton in `loading.js` | [12.5](../12-Practice-Code-Examples/05-skeleton-loading.md) |
| Spinner loader | [Way to Add Spinner Loader in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-spinner-loader-in-nextjs/) | `react-loader-spinner`, loading state while data arrives | [12.6](../12-Practice-Code-Examples/06-spinner-loader.md) |
| Popup (modal) | [Way to add Popup in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-popup-in-nextjs/) | `reactjs-popup`, open and close state | [12.7](../12-Practice-Code-Examples/07-popup.md) |
| Date picker | [Way to Add Simple DatePicker in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-simple-datepicker-in-next-js/) | `react-datepicker`, controlled state, importing a library's CSS | [12.8](../12-Practice-Code-Examples/08-datepicker.md) |
| Slider | [Way to add Slider in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-slider-in-next-js/) | `react-range`, state from user input | [12.9](../12-Practice-Code-Examples/09-slider.md) |
| Custom local fonts | [Way to Add Custom Local Fonts in Next.js](https://www.geeksforgeeks.org/reactjs/how-to-add-custom-local-fonts-in-next-js/) | `next/font/local` | [4.10](../04-Styling-Fonts-and-Assets/10-custom-local-fonts.md) |
| Custom error page | [Create a Custom Error Page in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-create-a-custom-error-page-in-next-js/) | A custom 404 with `not-found.js`. Then add an `error.js` with a Try again button | [3.5](../03-Layouts-Components-and-File-Conventions/05-not-found-pages.md), [3.6](../03-Layouts-Components-and-File-Conventions/06-custom-error-pages.md) |

## Projects from the GfG List

Pick one project per level from [Next.js Projects](https://www.geeksforgeeks.org/blogs/top-nextjs-projects-to-enhance-your-developement/) and build it with no tutorial.

| Project (GfG level) | Next.js skills it trains | Chapters |
|---|---|---|
| Todo Application or Notes App (beginner) | Server Actions, `useActionState`, `revalidatePath()`, a database | [5](../05-Rendering-and-Data-Fetching/README.md), [6](../06-API-Routes-Middleware-and-Databases/README.md) |
| Personal Blog Application (beginner) | SSG, `generateStaticParams`, `generateMetadata`, `sitemap.js`, maybe MDX | [5](../05-Rendering-and-Data-Fetching/README.md), [9](../09-SEO-Metadata-and-Analytics/README.md), [11](../11-Configuration-and-Deployment/README.md) |
| Weather Monitoring Dashboard (beginner) | Fetching an API with a time-based refresh, search with `useSearchParams` | [5](../05-Rendering-and-Data-Fetching/README.md), [8](../08-Performance-Optimization/README.md) |
| URL Shortener (intermediate) | A route handler, a dynamic route, `redirect()` | [2](../02-Routing-and-Navigation/README.md), [6](../06-API-Routes-Middleware-and-Databases/README.md) |
| E-Commerce Dashboard (intermediate) | Login with Auth.js, `proxy.js`, route handlers, caching | [6](../06-API-Routes-Middleware-and-Databases/README.md), [7](../07-Authentication-and-Security/README.md), [8](../08-Performance-Optimization/README.md) |
| E-Commerce App (advanced) | All of the above, plus tests and a deploy | [10](../10-Testing-and-Debugging/README.md), [11](../11-Configuration-and-Deployment/README.md) |

## Suggested Order

1. Finish a chapter and its Summary and Practice file.
2. The same day, build the matching feature from the table above. First build it the GfG way, then the App Router way.
3. After [Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md), work through the official Learn Next.js course from start to end.
4. After [Chapter 9](../09-SEO-Metadata-and-Analytics/README.md), build one beginner project from the GfG list on your own. After [Chapter 11](../11-Configuration-and-Deployment/README.md), build and deploy one intermediate project.
5. Before an interview, answer [13.6](06-interview-questions-basics-routing-rendering.md) to [13.8](08-interview-questions-performance-auth-deployment.md) aloud, then go through the GfG interview page without looking.
6. The day before, read [13.1](01-last-minute-notes-chapters-1-to-6.md) to [13.5](05-app-router-vs-pages-router.md).

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/), [Next.js Interview Questions and Answers](https://www.geeksforgeeks.org/reactjs/next-js-interview-questions-answers/), [Next.js Projects](https://www.geeksforgeeks.org/blogs/top-nextjs-projects-to-enhance-your-developement/)

Previous: [13.8 Interview Questions: Performance, Auth and Deployment](08-interview-questions-performance-auth-deployment.md) | [Chapter 13 home](README.md) | Next: [13.10 Study Plan](10-study-plan.md)
