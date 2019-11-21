# Efficiency

## What is it

- Running Time (time efficiency/complexity) Most of our focus
- Memory Space (space efficiency/complexity) No longer a huge concern, a money issue a good amount of the time

## Analysis Framework

- Measure of the input size
- Units for measuring Running Time
- Orders of Growth
- Best/Worst/Average Case Efficiency

### Input Size

- The larger the input the longer the algorithm will run
  - Going through a linked list with 2 nodes will take way less time than linked list with a million nodes
  - The larger the net value, the longer it is going to run
- Starting Point: The input size (n) is the number of the elements in the list or the total number of elements in all the matrices
- The input size (n) can sometimes be more than one parameter

### Units for Measuring Running Time

- Focus is on an algorithms efficiency
- Determine time 3 different ways
  - Time in milliseconds
    - Related to the computer that you are working on, only will get fast times if you have a nice computer
  - Count the number of times each operation is executed
    - Way to many operations
  - Count the number of times the "Basic Operation" is executed

#### Basic Operation Evaluation

- Operation contributing the most to the total running time
- **Usually the most time consuming operation in the algorithms innermost loop**

##### Types of Operations:

1. Division
2. Multiplication
3. Addition
4. Subtraction
5. Comparison

### Order of Growth

- Order of Growth is used to evaluate algorithms overall efficiency (Which algorithm is better and why)
- Easier to see and determine on large values of n (n = input)
- Algorithms that require an exponential number of operations are practical for only solving problems of small sizes