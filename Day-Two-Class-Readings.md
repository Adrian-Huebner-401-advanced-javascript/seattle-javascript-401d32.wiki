# Class Two Readings

## Inheritance Types

* There are three different types of Prototypal Inheritance:

### 1. Delegation/Differential Inheritance
 * Object that serves as a base for another object
 * **Prototype Chain:** All objects inherit the properties and methods from Object.prototype
 * **Important Highlight from Article:**
    * Method Delegation can preserve memory resources because you only need one copy of each method to be shared by all instances. 
 * **Factory Function:** Any function which is not a class or constructor that returns a (presumedly new) object 

### 2. Concatenative Inheritance/Cloning/Mixins
 * Process of copying the properties from one object to another, without retaining a reference between the two objects

### 3. Functional Inheritance
 * Makes use of a factory function, then tacks on new properties using concatenative inheritance 
 * **Functional Mixins:** Created for the purpose of extending existing objects
 * Allows you to use the functional closure to encapsulate private data
 * **Privileged Methods:** Are any methods defined within the closure's function scope, which gives them access to private data

## Functional Programming
* The bigger the problem, the more complex and harder to understand
* Sometimes after mistakes are made in coding, the best solution is to just start all over again
* Programmers should always look for a way to keep the code as un-complicated as possible, to achieve this is to make code more abstract
* Functional programming avoids changing-state and mutable data
* Create pure functions

## Objects
* Objects come in two forms:
  1. Declarative (literal) forms
  2. Constructed forms
* Literal Syntax looks like this:
`var myObj = {
	key: value
	// ...
};`
* Constructed Syntax looks like this:
`var myObj = new Object();
myObj.key = value;`

### Types
1. string
2. number
3. boolean
4. null
5. undefined
6. object

### Built-In Objects
1. String
2. Number
3. Boolean
4. Object
5. Function
6. Array
7. Date
8. RegExp
9. Error

* I think that this site has a lot of great information, that I will definitely bookmark as a reference to have when I get stuck on something