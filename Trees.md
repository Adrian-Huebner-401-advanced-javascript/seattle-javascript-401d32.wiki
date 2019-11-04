# Trees Notes with .Net

- Binary Trees
- Binary Search Trees

## Tree
- Made up of nodes
  - Have a left child
  - Have a right child
  - Nodes on the bottom with no children, that are null are called LEAFS
- Trees can have trees within them
- There is only one super root
- Tree's have a height/depth is directly related to the number of edges that a tree has
  _ Depth starts at 0
- Tree's have a level is directly related to the number of Nodes that are in the tree, starting with the super root
  - Level starts at 1

### Types of Traversal
1. Depth First
   1. Pre-Order
      - Recursion to go down and look at all the nodes in the tree
      - Root, Left, Right
        - Goes to top, looks at that, then goes down to the left until it can't, then it goes up to the root, than goes to the right
        - Goes back up, until it reaches head, go to the right, then go to the left, if there isn't anything after that, go back up and then go to the right
   1. In-Order
      - Left, Root, Right
        - Goes to the lowest Node, Goes up to that last one's root, than goes to the right, repeats order until it reaches the top
        - Goes down to the right side, goes the bottom left and repeats the process again
   1. Post-Order
      - Left, Right, Root
        - Outputs bottom left node, then bottom right node, then does the root, repeats until it gets to the top, then goes to the right and repeats that process
1. Breath First (level search)

- Always go left first and then you go right

### Pseudo Code
 - PreOrder Check
if(root.leftChild is not null){
  preOrder()
};
- InOrder Check
if(root.rightChild is not null){
  preOrder()
}
- PostOrder Check

## Binary Search Tree

- Has organized data to it
- Anything that is less than the super root has to go to the left of BST
- Anything that is greater than or equal to the super root has to the right

### Big O

#### BST

- Time for BST is O(logN)
- Space for BST is O(1) or O(H) // H = Height

#### BT

- Time for BT is O(n)
- Space for BT is O(H) or O(D) // H = Height or D = Depth