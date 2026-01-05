# React useState() Hook Practice

This project demonstrates how to use the `useState()` hook in React to manage component state and create interactive, stateful functional components.

## What I Learned

### 1. React Hooks Overview
- Hooks are special functions that allow functional components to use React features
- No need to write class components anymore (available since React v16.8)
- Common hooks: `useState`, `useEffect`, `useContext`, `useReducer`, `useCallback`, and more

### 2. What is useState()?
- `useState()` creates a **stateful variable** and a **setter function** to update its value
- Syntax: `const [value, setValue] = useState(initialValue)`
- When state changes, React re-renders the component automatically
- State is stored in the Virtual DOM and persists across renders

### 3. State Declaration Syntax
```javascript
const [name, setName] = useState("Guest");
const [age, setAge] = useState(0);
const [isEmployed, setIsEmployed] = useState(false);
```
- First element: Current state value
- Second element: Function to update that state
- Argument: Initial state value

### 4. Updating State
- Call the setter function with the new value: `setName("Spongebob")`
- State updates trigger component re-renders
- Multiple state variables can be used in one component

### 5. Practical Examples

**MyComponent:**
- Manages three different state variables (name, age, isEmployed)
- Updates simple values: `setName("Spongebob")`
- Updates numeric values: `setAge(age + 1)`
- Toggles boolean values: `setIsEmployed(!isEmployed)`
- Displays state using ternary operator: `{isEmployed ? "Yes" : "No"}`

**Counter Component:**
- Demonstrates a practical counter application
- Increment: `setCount(count + 1)`
- Decrement: `setCount(count - 1)`
- Reset: `setCount(0)`
- Shows real-time state updates with button interactions

### 6. Key Concepts
- **State**: Data that can change over time
- **Setter Function**: Updates state and triggers re-render
- **Functional Components**: Now can have state thanks to hooks
- **Virtual DOM**: React efficiently updates the DOM based on state changes
- **Immutability**: Create new values instead of modifying existing state

## Project Structure

- `App.jsx`: Main component that demonstrates React hooks
- `MyComponent.jsx`: Component with multiple state variables (name, age, employment status)
- `Counter.jsx`: Counter component with increment, decrement, and reset functionality

## Component Examples

### MyComponent State Management
```javascript
const [name, setName] = useState("Guest");

const updateName = () => {
    setName("Spongebob");
}
```

### Counter with Multiple Operations
```javascript
const [count, setCount] = useState(0);

const increment = () => setCount(count + 1);
const decrement = () => setCount(count - 1);
const reset = () => setCount(0);
```

## Key Concepts Demonstrated

- **State Variables**: Multiple useState() calls in a single component
- **Event Handlers**: Updating state with button clicks
- **Conditional Rendering**: Using ternary operators with state
- **Numeric State**: Incrementing and decrementing values
- **Boolean State**: Toggling true/false values
- **Re-rendering**: Components automatically update when state changes
