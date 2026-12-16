# React.js – Basic Code Examples

These examples are for future practice after setting up a React project.

## 1. Basic Component

```jsx
function Welcome() {
    return <h1>Welcome to React.js!</h1>;
}

export default Welcome;
```

## 2. Using Props

```jsx
function Student(props) {
    return <h2>Hello, {props.name}</h2>;
}

export default Student;
```

Example usage:

```jsx
<Student name="Sanjai" />
```

## 3. Using useState

```jsx
import { useState } from "react";

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>
            <button onClick={() => setCount(count + 1)}>
                Increase
            </button>
        </div>
    );
}

export default Counter;
```

## Expected Learning
- Create reusable components.
- Pass data using props.
- Manage state.
- Handle user interactions.