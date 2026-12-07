# 5.9 Server Actions

> **In one line:** A **Server Action** is an `async` function marked with **`'use server'`**. It runs only on the server, and you call it from a form or a button to **change data** (create, update, delete).

## Simple idea

A form box at a bank. You fill in a slip at the counter and drop it in the box (the browser). Staff in the back office read it and update the records (the server). You never touch the records, and you do not need a separate "API desk" to do it.

## Key points

- Put `'use server'` at the top of an async function's body, or at the top of a file to make every export an action.
- A **Server Component** can define an action inline. A **Client Component** cannot define one, but it can **import** one from a `'use server'` file, or get one as a prop.
- Pass it to `<form action={createPost}>`. The action receives the form's **`FormData`**: `formData.get('title')`.
- Behind the scenes, Next.js sends a **POST** request. You do not write a `route.js` API for it.
- After changing data, call **`revalidatePath('/posts')`** so cached pages show the new data, or **`redirect('/posts')`** to move the user.
- Forms with Server Actions work even before JavaScript loads (**progressive enhancement**).
- **Security:** anyone can call an action with a direct POST request. Check the user and validate the input inside every action.

## Example

```js
// app/actions.js
'use server'
import { revalidatePath } from 'next/cache'

export async function addTodo(prevState, formData) {
  const title = formData.get('title')
  if (!title) return { message: 'Title is required' }
  await saveTodo(title) // your own database code
  revalidatePath('/todos') // rebuild /todos with the new item
  return { message: 'Saved' }
}
```

```jsx
// app/todos/add-form.js
'use client' // useActionState is a hook
import { useActionState } from 'react'
import { addTodo } from '@/app/actions'

export default function AddForm() {
  const [state, formAction, pending] = useActionState(addTodo, { message: '' })
  return (
    <form action={formAction}>
      <input name="title" placeholder="New todo" />
      <button disabled={pending}>{pending ? 'Saving...' : 'Add'}</button>
      <p>{state.message}</p>
    </form>
  )
}
```

**`useActionState(action, initialState)`** returns the latest `state`, a wrapped `formAction` and a **`pending`** flag. With it, the action gets `prevState` first and `formData` second.

An inline action in a Server Component needs no hook:

```jsx
// app/page.js
export default function Page() {
  async function subscribe(formData) {
    'use server'
    console.log('New subscriber:', formData.get('email')) // logs on the server
  }
  return <form action={subscribe}><input name="email" /><button>Join</button></form>
}
```

**Next.js 16 note:** `useActionState` (React 19) replaces the old `useFormState`. GfG says `'use server'` defines a server component: it does not, it marks server functions. GfG's `action={(e) => formSubmit(e)}` can simply be `action={formSubmit}`. Its table imports `data.json` into a Client Component, so new rows never show. Read the data in a Server Component and call `revalidatePath()` in the action instead.

## Remember for interviews

- `'use server'` marks a Server Action (a function). `'use client'` marks a Client Component file. Server Components need no directive.
- Server Actions use POST and get `FormData` from forms. Refresh data with `revalidatePath()` or `revalidateTag(tag, 'max')`.
- Treat every action like a public API endpoint: check auth and validate input inside it.

---

Source: [Server Actions in Next.js](https://www.geeksforgeeks.org/reactjs/server-actions-in-next-js/)

Previous: [5.8 generateStaticParams](08-generatestaticparams.md) | [Chapter 5 home](README.md) | Next: [5.10 Draft Mode](10-draft-mode.md)
