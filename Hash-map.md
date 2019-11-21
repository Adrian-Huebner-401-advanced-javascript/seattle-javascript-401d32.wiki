# Hash map

- First mistake people make during interview, you don't have to build out a hash map, use ones that are built out in your language
- Ask if you have them built in, our if you need to build them out

[MDN Map Article](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)

## What is a hash?

- Takes an input and the algorithm is going to transform that input into something else
- Transform it in such a way that there is no way to go back to what the original input was, will take far to long for humans to wait to do that

## What is crypto

- There is a way to go back and find the original input, need the key if needed

## HASHMAPS

- Data structure that uses a hash code to find elements in an array

### Arrays

- Pros:
  - O(1) Look Up
  - Insertion
- Cons:
  - Fixed Space
  - Insertion
- Keys can only be integers in an array, and we want something more flexible where anything can be a key and anything can be a value

## Collisions

- When you take the hash that you got, mod it by the length of the array sometimes it will give back the same number for different hashes in the table

### Separate Chaining

- If we have a collision, instead of throwing it everywhere, instead going to make a linked list where all of the collisions are stored in a node (you can also use an array in Javascript)

## When to use them in the Real World

### Build

- An array
- Hash Function
- Collision Detection

### Use

- Get (key) // will give you a value
- Put (key, value)

## Set

- You only have keys

[MDN Article on Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

## Using Hashmaps in Interviews

- Very common in interviews
- Common words to think of:
  - Count
  - Duplicates
  - Keep Track
  - Look Up