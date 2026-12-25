# React

## What is it?
React is a JavaScript library (reusable code) from Meta for building user interfaces.

## Why use it?
You build the screen from small pieces and reuse them.

## Key ideas
- **Component:** a reusable piece of the screen.
- **JSX:** HTML-like code inside JavaScript.
- **Props:** data passed into a component.
- **State:** data that can change and updates the screen.

## Example
```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Clicked {count} times</button>;
}
```

## Strengths and limitations
- **Strength:** flexible and widely used.
- **Limitation:** features such as routing often need extra libraries.

## Learn more
https://react.dev

