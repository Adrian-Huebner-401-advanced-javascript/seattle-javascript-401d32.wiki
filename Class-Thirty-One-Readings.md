# Hooks

- This is a more performant and purely functional way of created react components
- It is the idea of creating stateless JSX components and allows us to import React functions meant for HOOKING into class React features

```js
class Name extends React.Components {
  constructor(){
    this.state = {}
  }
 
  componentDidMount(){
    render(){
     return <h1></h1>
    }
  }
}
```

NOW

```js
const Name = () => {
  const [state, setState] = useState()

  return(
     <h1></h1>
  )
}
```

## useState

- We now have to import the ability to use values like `this.state` (but is not the same)
- Now we use getter and setter

```js
import React, { useState } from 'react';

const App = () => {
  let [count, setCount] = useState(0);
  
  const IncrementCount = () => {
     setCount(count++)
  }

  return (
    <>
      <h1>Hello World</h1>
      <p>Count: {state.count}</p>
      <button onClick = {IncrementCount}>Increment</button>
    </>
  )
}

export default App;
```

## useEffect

- This is how we hook into lifecycle methods / handling side effects
- Handles things like subscriptions
  - Handling events
  - Cleaning up side effects

```js
import React, { useState, useEffect } from 'react';

  const App = () => {
  let [count, setCount] = useState(0);

  useEffect(() => {
    console.log('render', count);
  })

  const IncrementCount = () => {
     setCount(count++)
  }

  return (
    <>
      <h1>Hello World</h1>
      <p>Count: {state.count}</p>
      <button onClick = {IncrementCount}>Increment</button>
    </>
  )
}

export default App;
```

## useReducer

- This uses getters and setters more like how traditional this.setState would update values
- The getter is an initialState and the setter is a function that 

```js
import React, { useReducer } from 'react';

const initialState = {
  count: 0,
}

const reducer = (state, action) => {
  switch(action.type){
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count -1 };
    default:
      throw new Error();
  }
}

const Counter = () => {
  let [state, dispatch] = useReducer(reducer, initalState);

  return (
    <div>
      <h2>Reducer Counter: {state.count}</h2>
      <button onClick = {() => dispatch({ type: 'increment' })}>
         +
      </button>
      <button onClick = {() => dispatch({ type: 'decrement' })}>
         -
      </button>
    </div>
  )
}

```