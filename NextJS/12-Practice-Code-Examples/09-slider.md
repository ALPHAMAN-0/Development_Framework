# 12.9 Slider

> **In one line:** A **slider** (range input) lets the user pick a number by dragging a handle along a track. Here it uses the **`react-range`** package.

## Simple idea

A slider is the volume knob on a radio, laid flat. You drag the handle left for less and right for more, and you see the number change as you move.

## Key points

- `react-range` gives a `<Range>` component that draws nothing by itself. You draw the **track** with `renderTrack` and the **thumb** (handle) with `renderThumb`.
- `values` is always an **array**: `[50]` gives one handle, `[20, 80]` gives two handles (a range).
- `min`, `max` and `step` set the limits. `onChange` receives the new array.
- Spread the given `props` onto your elements. They carry the position, the mouse and touch events, and the ARIA attributes.
- It works with mouse, touch and keyboard (arrow keys). The `label` prop gives it a name for screen readers.
- It needs `'use client'` (dragging updates state).
- Without a package: `<input type="range" min={0} max={100} />`.

## What you will build

A 300-pixel slider from 0 to 100 with a grey track and a round blue handle, and the text "Selected value: 50" that updates while you drag.

## Steps

1. Install the package: `npm install react-range`
2. Create `components/ValueSlider.js` and render it in `app/page.js`.

## Code

```jsx
// components/ValueSlider.js
'use client' // dragging updates state

import { useState } from 'react'
import { Range } from 'react-range'

export default function ValueSlider() {
  const [values, setValues] = useState([50])

  return (
    <div style={{ width: 300 }}>
      <Range
        label="Select a value"
        step={1}
        min={0}
        max={100}
        values={values}
        onChange={setValues}
        renderTrack={({ props, children }) => (
          <div {...props} style={{ ...props.style, height: 6, width: '100%', background: '#ccc' }}>
            {children}
          </div>
        )}
        renderThumb={({ props }) => (
          <div
            {...props}
            key={props.key}
            style={{ ...props.style, height: 20, width: 20, borderRadius: '50%', background: '#0070f3' }}
          />
        )}
      />
      <p>Selected value: {values[0]}</p>
    </div>
  )
}
```

Output: a grey bar with a blue dot in the middle. Dragging the dot changes the number from 0 to 100.

## How it works

- The `values` array lives in state. `onChange={setValues}` stores the new array on every move.
- `renderTrack` draws the grey bar. Its `children` are the thumbs, placed on the bar by the package.
- `props.style` holds the computed position. Spread it first, then add your own styles, or the thumb will not move.
- `key={props.key}` follows the package's own example: each thumb needs its key.

## Try it yourself

1. Make it a two-handle range: `useState([20, 80])`, and show both numbers.
2. Change `step` to 10 and draw tick marks with the `renderMark` prop.
3. Rebuild it with `<input type="range">` and compare the amount of code.

## Remember for interviews

- A slider is a controlled component: the value lives in state, and `onChange` updates it.
- "Headless" libraries like `react-range` give behavior and accessibility, and you supply all the styles.
- Always give a slider an accessible name (`label` or `aria-label`).

---

Source: [Way to add Slider in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-add-slider-in-next-js/)

Previous: [12.8 Date Picker](08-datepicker.md) | [Chapter 12 home](README.md) | Next: [12.10 Next.js Project Ideas](10-project-ideas.md)
