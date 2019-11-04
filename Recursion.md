# Recursion

- What is recursion?
  - A function that calls itself

- Let's say that we want to add numbers:

```js
function add(a, b){
  // Base Case: answer that is known and we can stop or function
  if(b === 1){
     return a + b;
  }
  return add(a +1, b - 1);
}
```