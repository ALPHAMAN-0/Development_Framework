# 12.8 Date Picker

> **In one line:** A **date picker** lets the user choose a date from a calendar instead of typing it. **`react-datepicker`** is a popular package for it.

## Simple idea

Typing a date invites mistakes: is 03/04 March or April? A date picker is a wall calendar you point at. The user taps a day, and the app gets a real date, always in the right format.

## Key points

- `selected` is the current value (a `Date` or `null`). `onChange` receives the new date.
- Import the CSS once: `react-datepicker/dist/react-datepicker.css`.
- Useful props: `dateFormat`, `placeholderText`, `minDate`, `maxDate`, `showTimeSelect` and `inline`.
- It needs `'use client'` (state and clicks).
- Without a package, `<input type="date">` opens the browser's own date picker.
- Start with `null`, not `new Date()`. The page is first rendered on the server (at build time for a static page), so `new Date()` there can differ from the browser's date and cause a hydration mismatch.

## What you will build

A date field with the placeholder "Pick a date". Clicking it opens a calendar. The chosen date shows under the field.

## Steps

1. Install the package: `npm install react-datepicker`
2. Create `components/DateField.js` and render it in `app/page.js`.

## Code

```jsx
// components/DateField.js
'use client' // keeps the chosen date in state

import { useState } from 'react'
import DatePicker from 'react-datepicker'
import 'react-datepicker/dist/react-datepicker.css'

export default function DateField() {
  const [selectedDate, setSelectedDate] = useState(null)

  return (
    <div>
      <h2>Simple Date Picker</h2>
      <DatePicker
        selected={selectedDate}
        onChange={(date) => setSelectedDate(date)}
        placeholderText="Pick a date"
        dateFormat="dd/MM/yyyy"
      />
      {selectedDate && <p>You chose: {selectedDate.toDateString()}</p>}
    </div>
  )
}
```

Output: an input with "Pick a date". A click opens a month calendar. After a click on a day, the input shows it (for example `14/02/2026`) and the text below says "You chose: Sat Feb 14 2026".

## How it works

- `selectedDate` holds a JavaScript `Date` object, or `null` before the user picks.
- `onChange` gives the new `Date`, and `setSelectedDate` stores it, so the input and the text update.
- `dateFormat` uses date-fns tokens: `dd` is the day, `MM` the month, `yyyy` the year.

**Change from GfG:** GfG starts with `useState(new Date())`. This note starts with `null` and a placeholder to avoid a server and browser mismatch. It also shows the chosen date, so you can see the state change.

## Try it yourself

1. Block past dates with `minDate={new Date()}`.
2. Pick a time too: add `showTimeSelect` and `dateFormat="Pp"`.
3. Build a date range with two pickers: use `selectsStart` and `selectsEnd`, and pass `startDate` and `endDate` to both.

## Remember for interviews

- A date picker is a controlled component: the value lives in state, and `onChange` updates it.
- Values that differ between server and browser (time, random numbers) can break hydration. Create them in the browser or start with `null`.
- `<input type="date">` is the no-package option, but its look depends on the browser.

---

Source: [Way to Add Simple DatePicker in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-simple-datepicker-in-next-js/)

Previous: [12.7 Popup (Modal)](07-popup.md) | [Chapter 12 home](README.md) | Next: [12.9 Slider](09-slider.md)
