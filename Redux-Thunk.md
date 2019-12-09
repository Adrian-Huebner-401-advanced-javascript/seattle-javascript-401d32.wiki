# Thunk

## What is thunk?

* Is a function that runs sub routine
* A function that calls another function after a costly operation is completed
* Function currying
   * We can compose a function that uses other functions to compose something more complex
* Redux uses actions (basic objects) to modify state
   * If we need to run any logic before those actions are dispatched, we need to turn our action creators into curried functions.
   * We turn to middleware in order to deal with actions that try to do more than just modify our redux state

## Redux Middleware

* Middleware: A piece of software that runs in between two other places of software
* Redux dispatches actions, and before that action hits our reducer(s), some code applied to it
   * In the case of async actions, we want to apply some thunks
   * Redux thunks, make sure our action is an object, before we pass it to the reducer