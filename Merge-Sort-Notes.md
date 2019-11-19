# Sorting

## Types of Sorts:

[link to geeks for geeks sorting types](https://www.geeksforgeeks.org/sorting-algorithms/)

### Not the best for computers

- Insertion Sort
- Selection Sort
- Bubble Sort

### Best for computers

- Quicksort
- Merge Sort

## Divide and Conquer

[link to geeks for geeks](https://www.geeksforgeeks.org/divide-and-conquer-algorithm-introduction/)

## Merge Sort

- By the book implementation of divide and conquer

### Walk through

First we have: 7125948  
Second split them in half: 7125 / 948  
Third split again: 71 / 25 / 9 / 48  
Fourth split again: 7 / 1 / 2 / 5 / 9 / 4 / 8  
Combine: 17 / 25 / 9 / 48  
Combine again: 1257 / 489  
Combine again: 1245789  

![Diagram from Geeks for Geeks Merge Sort](https://www.geeksforgeeks.org/wp-content/uploads/Merge-Sort-Tutorial.png)

#### Notes

- Merge is stable and not in place
- Insertion is stable and in place
- Merge sort O(nLogn) Best Worst Average Case