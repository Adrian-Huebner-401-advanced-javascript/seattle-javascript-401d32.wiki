# Class Day Three Readings

## FS Module Docs
* Link to site: https://nodejs.org/dist/latest-v6.x/docs/api/fs.html
### Notes on this:
* I think that all the notes that I would want to take on this would be re-copying the website so I think that the best thing to do is to bookmark the website for future reference.

## Understanding Error-First Callbacks
* Callbacks enable a balanced, non-blocking flow of asynchronous control across modules and applications
* Error-First Callbacks are a standard for the standard for Node.js

### Why Standardize?
* Continuation-Passing Style (CPS): Old-school name for how Node.js uses callbacks today
  * "Callbacks": passed as an argument to be called once the rest of that code has been run

### Defining Error-First Callback
1. The first argument of the callback is reserved for an error object
2. The second argument of the callback is reserved for any successful response data.

### Propagating Your Errors
* When function passes its errors to a callback it no longer has to make assumptions on how that error should be handled

## Eloquent-Javascript: Chapter 11

### Asynchronicity
* Synchronous Programming - Things happen one at a time
  * Thread: Another running program whose execution maybe interleaved with other programs by the operating system
* Asynchronous Programming - Allows multiple things to happen at the same time

### Callbacks
* Approach to to asynchronous programming is to make functions that perform a slow action take an extra argument that is called a callback function
* By running multiple asynchronous functions in a row using callbacks, you have to keep passing new functions to handle the continuation
* Crow nest computers are built to communicate using the request-response pairs
  * This means one nest sends a message to another, which then immediately sends a confirming receipt and a message back with a response to the question
* Type: Determines how it is handled, it is in the message
  * SEND: method that sends off a request
  * NOTE: Request type
  * defineRequestType: function defines a new type of request
  * NAME: Property that holds their name
  * DONE: Callback function that it must call when it is done with the request

### Promises
* Promise: Asynchronous action that may complete at some point and produce a value
* Easiest way to create a promise:
  * Promise.resolve
    * Ensures that the value you give is wrapped up in a promise
* You can create a promise, by creating a promise constructor
* Resolve
  * The code that created the promise can resolve it

### Failure
* Regular JS can fail by throwing an exception
* Problem with callbacks is that it makes it extremely difficult for make sure that failures are properly reported to the callbacks
* Most used convention:
   1. First argument to the callback is used to indicate that the action failed
   2. Second argument contains the value produced by the action was successful
* Promise.reject: function that creates a new, immediately rejected promise

### Networks are Hard
* It is possible for a single to be sent and never received
* Will cause the callback given SEND to never be called and for the program to stop without knowing that there is a problem
* Promise.resolve: used to convert the value returned by the handler to a promise if it isn't already

### The Event Loop
* Asynchronous programs are executed piece by piece
* Callbacks are not directly called by the code that scheduled them

## Jest Mocks
* Great mocking libraries:
  1. testdouble
  2. sinon

### Mock Function
* Goal is to replace something that we don't control with something that we do
* Mock Function provides features to:
  * Capture calls
  * Set return values
  * Change the implementation
* **Dependency Injection:** Passing it directly as an argument to the function you are testing
* **Mocking Modules and Functions:** Three main types of module and function mocking:
  1. `jest.fn`: Mock a function
  2. `jest.mock`: Mock a module
  3. `jest.spyOn`: Spy or mock a function