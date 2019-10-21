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