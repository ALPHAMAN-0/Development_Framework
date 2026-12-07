# 12.4 Form Validation

> **In one line:** **Form validation** checks what the user typed (required fields, email format, password length) and shows clear errors before the form is sent.

## Simple idea

A receptionist checks your form at the desk: "You forgot your name", "This email looks wrong". Fixing it there is much faster than having the office send it back a week later.

## Key points

- Client-side validation gives instant feedback. It runs in a Client Component with `useState`.
- Anyone can skip browser checks and send a request directly, so **always validate again on the server**.
- The modern Next.js option: a **Server Action** with React's **`useActionState`** (see 5.9) checks the data on the server and returns the errors.
- HTML also has built-in checks: `required`, `type="email"` and `minLength={6}`.

## What you will build

A sign-up form: name required, a valid email, and a password of at least 6 characters. A red error shows under each wrong field, and Submit works only when everything is valid.

## Steps

1. No package needed. Create `app/signup/page.js` (the `/signup` route).
2. Optional: add `app/signup/actions.js` for the server-side check.

## Code

```jsx
// app/signup/page.js
'use client' // uses state and form events

import { useState } from 'react'

export default function SignUp() {
  const [values, setValues] = useState({ name: '', email: '', password: '' })

  const errors = {} // worked out from the values on every render
  if (!values.name) errors.name = 'Name is required.'
  if (!/\S+@\S+\.\S+/.test(values.email)) errors.email = 'Email is invalid.'
  if (values.password.length < 6) errors.password = 'Password must be at least 6 characters.'
  const isValid = Object.keys(errors).length === 0

  const handleChange = (e) => setValues({ ...values, [e.target.name]: e.target.value })
  const handleSubmit = (e) => {
    e.preventDefault() // stop the full page reload
    alert('Form submitted successfully!')
  }

  const field = (name, type) => (
    <>
      <input name={name} type={type} placeholder={name} value={values[name]} onChange={handleChange} />
      {errors[name] && <p style={{ color: 'red' }}>{errors[name]}</p>}
    </>
  )

  return (
    <form onSubmit={handleSubmit} style={{ display: 'grid', gap: 10, width: 350 }}>
      <h2>Next.js Form Validation</h2>
      {field('name', 'text')}
      {field('email', 'email')}
      {field('password', 'password')}
      <button type="submit" disabled={!isValid}>Submit</button>
    </form>
  )
}
```

```js
// app/signup/actions.js (server-side check)
'use server'

export async function signUp(prevState, formData) {
  const email = formData.get('email')
  if (!/\S+@\S+\.\S+/.test(email)) return { error: 'Email is invalid.' }
  // save the user here
  return { message: 'Signed up!' }
}
```

To use the action, the form calls `const [state, formAction, pending] = useActionState(signUp, {})`, sets `<form action={formAction}>`, and shows `state.error`.

Output: red errors under the wrong fields. When all three are valid, Submit turns on and shows the success alert.

## How it works

- The errors are computed from the current values during each render, so no `useEffect` is needed.
- `isValid` is true only when `errors` is empty. It drives `disabled` on the button.
- `[e.target.name]` updates the right field, so one `handleChange` serves every input.

**Correction:** GfG runs the checks in `useEffect` and keeps the errors in extra state. It works, but costs an extra render each time. Compute such values during render instead. GfG also uses a button `onClick` with no `<form>`, so Enter does nothing.

## Try it yourself

1. Show an error only after the user leaves a field: track touched fields with `onBlur`.
2. Add a "Confirm password" field that must match the password.
3. Connect `signUp` with `useActionState` and disable the button while `pending` is true.

## Remember for interviews

- Client validation is for the user experience. Server validation is for security. Do both.
- `useActionState` (React 19) returns `[state, formAction, pending]`. It replaced `useFormState`.
- Do not copy state into more state with `useEffect`. Compute it during render.

---

Source: [Add Form Validation In Next.js](https://www.geeksforgeeks.org/reactjs/how-to-add-form-validation-in-next-js/)

Previous: [12.3 YouTube Videos](03-youtube-videos.md) | [Chapter 12 home](README.md) | Next: [12.5 Skeleton Loading](05-skeleton-loading.md)
