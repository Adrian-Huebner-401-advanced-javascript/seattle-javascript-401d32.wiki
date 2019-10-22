# Linked Lists


## Singly Linked List
* Similar to arrayX
* Nodes (assigned to the List)
  * values
  * next
* List
  * head (type node)
  * value
     * string
     * number
     * object  

[value|next]->[value|next]->[value|next]

* Next encapsulates the next node
* Node.value =  same node
* Node.next = the next node 

* class LinkedList
  * head Node
* class Node
  * value (type: any)
  * next (type: Node)

- Signally Linked List which will only have a next

---Pseudo Code---   
check if current node.next === null,   
if so: we've reached the end   
if not: 

## DSA Num. 1 Linked List
- Defining the linked list, what properties?
  - head: {Node}
- Defining the node, with what properties?
  - value: {any}
  - next: {Node}
- Define Linked List method Traverse 

# Big (O)
* Code efficiency (space and time)
* Memory use and amount of time
* Think of amount of operations

O(n)
O(n^2)
O(lg n)
O(n lg n)
O(1)

### Rules 
1. Always consider the biggest factor
2. Ignore constants

## Other Notes
* Linear Time = for(....){} O(n)
* Quadratic Time = for(....){for(...)}} O(n^2)

## JavaScript Link Lists

* What are linked lists?
  * A linear chain of Nodes
     * Node: Structure containing one `values` and a reference to another node, which is usually called `next`
  * Usually just contains a property called `head`
     * `head` is a Node

```js

//Our Node class for a linked list
class Node {
  constructor(value){
     this.value = value;
     this.next = null;
  }
}

//Our LL class is es6 JS
class LinkedList {
   constructor(){
      this.head = null;
   }
   // traversing a linked list
   traverse(){
      let current = this.head;
      while(current.next !== null){
         console.log(current.value);
         current = current.next;
      }
   }
}

const Node1 = new Node(1);

const ll = new LinkedList();

ll.head = Node(1);
ll.head.next = new Node(2);

```