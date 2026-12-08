# CSCI-UA 102 Final Exam: Practice Question Pool

This pool covers the material taught after the midterm. It is organized by topic,
and each question is tagged with the topic and sub-topic it covers. An answer key
follows the questions.

Unless a question says otherwise, use these conventions:

- **Tree height**: a leaf has height 0 and an empty tree has height -1 (height counts edges).
- **AVL balance factor**: `height(right subtree) - height(left subtree)`, as in the slides.
  A value of -2 means that the left subtree is too deep, and +2 means that the right subtree is too deep.
- **BST removal**: when a node has two children, use the **predecessor** rule
  (the largest value in the left subtree) unless the question asks for the successor.
- **Graph traversals**: when a node has several neighbors, visit them in **alphabetical**
  (or increasing numerical) order. DFS is the recursive version from the slides.
- **Heaps**: the array representation is 0-indexed, so the root is at index 0.
- **"Mark all that apply"** questions may have more than one correct answer.

| Section | Topic | Questions |
|---|---|---|
| A | Problem Solving with Stacks and Queues | 1 – 9 |
| B | Recursion | 10 – 25 |
| C | Searching and Sorting | 26 – 42 |
| D | Trees: Terminology, Traversals, Recursive Algorithms | 43 – 54 |
| E | Binary Search Trees | 55 – 69 |
| F | Balanced BSTs: AVL Trees | 70 – 78 |
| G | Priority Queues and Binary Heaps | 79 – 89 |
| H | Hash Tables and Maps | 90 – 109 |
| I | Graphs | 110 – 122 |

---

## Section A: Problem Solving with Stacks and Queues

### Question 1
**Topic:** Stacks: bracket matching

Use the stack-based bracket matching algorithm to validate the expression below.
Show the contents of the stack after each character is processed. Is the expression
valid? If not, at which character does the algorithm detect the error?

```
{ [ ( ) ] ( }
```

### Question 2
**Topic:** Stacks: bracket matching

Mark all the strings that the bracket matching algorithm (supporting `()`, `[]` and `{}`) reports as **valid**.

- [ ] `([]{})`
- [ ] `([)]`
- [ ] `((())`
- [ ] `)(`
- [ ] `{[()()]}`
- [ ] the empty string

For each invalid string, explain how the algorithm detects the problem: a mismatched pop, a pop from an empty stack, or a non-empty stack at the end.

### Question 3
**Topic:** Stacks: evaluating prefix expressions

Use the stack-based prefix evaluation algorithm (scan the tokens from right to left) to evaluate:

```
- * 3 + 4 2 / 8 4
```

Show the stack after each token. What is the final value? What is the largest
number of values on the stack at any one time?

### Question 4
**Topic:** Prefix and postfix notation

Write the infix expression below in prefix notation and in postfix notation. Then evaluate it.

```
(7 - 2) * (3 + 4 * 5)
```

### Question 5
**Topic:** Stacks: mystery algorithm

```
create an empty stack
while n > 0 :
    stack.push(n % 2)
    n = n / 2          // integer division
while stack is not empty
    print stack.pop()
```

(a) What is printed when `n = 13`? (b) When `n = 8`? (c) In one sentence, what does this algorithm compute?

### Question 6
**Topic:** Queues: mystery algorithm

```
create an empty queue
queue.enqueue(0)
queue.enqueue(1)
for i = 1 to 6
    a = queue.dequeue()
    b = queue.dequeue()
    queue.enqueue(b)
    queue.enqueue(a + b)
    print a
```

(a) What is printed? (b) What does the queue contain when the loop ends? (c) What sequence does this algorithm produce?

### Question 7
**Topic:** Queues: Josephus problem

Seven children, numbered 1 to 7, stand in a circle. Child 1 starts counting and the counting
goes in increasing order (1, 2, ..., 7, 1, 2, ...). Every child that counts `K = 3`
is removed, and the next child starts again at 1.

(a) In what order are the children removed? Which child wins?

(b) Complete the queue-based pseudocode that finds the winner:

```
add children 1 ... n to a queue
while queue.size() > 1
    __________________________________
    __________________________________
return queue.dequeue()
```

### Question 8
**Topic:** Stacks: the backspace problem

An editor shows the backspace key as the character `<`. Each `<` erases the character
before it. What text was intended by each input below? Which data structure would you use, and why?

(a) `ab<c<<de<f` &nbsp;&nbsp;&nbsp; (b) `a<a<a<aa<<`

### Question 9
**Topic:** Deques: problem solving (integer list language)

A language has two operations on lists of integers: `R` reverses the list, and `D` drops the
first element (or produces `error` if the list is empty). A program such as `RDD` applies the
operations from left to right.

(a) What is the output of `RDRD` on `[1, 2, 3, 4, 5]`?
(b) What is the output of `DDD` on `[7, 8]`?
(c) The input list can have 100,000 elements and the program can have 100,000 operations.
Explain why actually reversing the list for each `R` is too slow, and describe a data structure
and approach that make every operation O(1).

---

## Section B: Recursion

### Question 10
**Topic:** Recursion: tracing

```java
int foo(int a, int b) {
    if (a == 0)
        return 1;
    int x = a / 2;
    int val = foo(x, b);
    if (a % 2 == 0)
        return val * val;
    else
        return val * val * b;
}
```

Trace the call `foo(6, 3)`. Fill in a table with one row per call, showing the values of
`a`, `b`, `x`, `val` and the return value. How many calls are made in total
(including the first one)? What does `foo` compute?

### Question 11
**Topic:** Recursion: tracing

```java
int bar(int a, int b) {
    if (a == 0)
        return 0;
    int x = a / 2;
    int val = bar(x, b);
    if (a % 2 == 0)
        return val + val;
    else
        return val + val + b;
}
```

What does `bar(13, 4)` return? How many calls are made? What does `bar` compute in general?

### Question 12
**Topic:** Recursion: efficiency

```java
int power(int a, int b) {
    if (a == 0)
        return 1;
    return b * power(a - 1, b);
}
```

(a) How many calls to `power` does `power(5, 2)` make (including the first one)?
(b) How many calls does `power(1024, 2)` make? How many calls does `foo(1024, 2)`
from Question 10 make? (Ignore integer overflow.)
(c) Express the number of calls for each function in Big-O notation, in terms of `a`.

### Question 13
**Topic:** Recursion: writing recursive methods

The method below should count how many times the character `c` appears in `s`.
Mark all the options that correctly replace the `// ?` line.

```java
int count(String s, char c) {
    if (s.length() == 0) return 0;
    // ?
}
```

- [ ] `return (s.charAt(0) == c ? 1 : 0) + count(s.substring(1), c);`
- [ ] `return count(s.substring(1), c);`
- [ ] `return (s.charAt(0) == c ? 1 : 0) + count(s, c);`
- [ ] `if (s.charAt(0) == c) return 1 + count(s.substring(1), c); else return count(s.substring(1), c);`

### Question 14
**Topic:** Recursion: base cases and wrapper methods

```java
String reverse(String str) {
    if (str.length() == 1)
        return str;
    int last = str.length() - 1;
    return str.charAt(last) + reverse(str.substring(0, last));
}
```

(a) What happens when this method is called with the empty string `""`? Fix the base case.
(b) A null check is added at the start of the method. Why is it better to move that check into a separate
*wrapper* method that then calls the recursive method?

### Question 15
**Topic:** Recursion on linked lists

Each node has an `int data` field and a `next` reference.

```java
int mystery(Node n) {
    if (n == null) return 0;
    if (n.next == null) return n.data;
    return Math.max(n.data, mystery(n.next));
}
```

(a) What does `mystery(head)` return for the list `4 -> 9 -> 2 -> 7 -> null`?
(b) For the list `-3 -> -8 -> null`?
(c) What is the largest number of `mystery` stack frames on the call stack at the same time for the list in (a)?
(d) What does the method compute?

### Question 16
**Topic:** Recursion: order of execution

```java
void print(int n) {
    if (n <= 0) return;
    System.out.print(n + " ");
    print(n - 2);
    System.out.print(n + " ");
}
```

What is printed by `print(5)`? What is printed by `print(4)`?

### Question 17
**Topic:** Recursion: generating sequences

```java
void getAllBinarySequences(int length, String seq) {
    if (seq.length() == length) {
        System.out.println(seq);
        return;
    }
    getAllBinarySequences(length, seq + "0");
    getAllBinarySequences(length, seq + "1");
}
```

The method is called as `getAllBinarySequences(3, "")`.

(a) What is the first sequence printed? The last? The fourth?
(b) How many calls to `getAllBinarySequences` are made in total, including the first one?
(c) How do the answers to (a) change if the two recursive calls are swapped?

### Question 18
**Topic:** Recursion: generating sequences with restrictions

We want all binary sequences of length `n = 4` that **do not** have a `0` at index 2 (zero-based).

(a) How many such sequences are there?
(b) Version 1 generates all sequences and prints only the ones that qualify.
Version 2 never appends a `0` when the sequence has length 2. How many recursive calls (including the first one)
does each version make?

### Question 19
**Topic:** Recursion: permutations

Complete the method so that it prints every arrangement of the characters in `remaining`,
with each character used exactly once. The initial call is `perms("", "cat")`.

```java
void perms(String prefix, String remaining) {
    if (remaining.length() == 0) {
        System.out.println(prefix);
        return;
    }
    for (int i = 0; i < remaining.length(); i++) {
        ____________________________________________ ;
    }
}
```

In what order are the arrangements of `"cat"` printed? How many lines are printed for a string with 5 distinct characters?

### Question 20
**Topic:** Recursion: backtracking (subset sum)

```
find_target(array, target, index, sum)
    if sum == target    return true
    if sum > target     return false
    if index == array.size  return false
    return find_target(array, target, index + 1, sum + array[index])   // use it
           ||
           find_target(array, target, index + 1, sum)                  // skip it
```

Trace `find_target([3, 8, 5, 2], 10, 0, 0)`. List every call as `(index, sum)` in the order the calls are made.
What is returned? Which elements make up the subset that is found?

### Question 21
**Topic:** Recursion: backtracking (subset sum)

Refer to the algorithm in Question 20.

(a) What would go wrong if the `index == array.size` check were removed and the algorithm were called
on `[1, 1, 1, 1]` with target 10?
(b) The array may now contain negative numbers. Which base case is no longer correct, and why?

### Question 22
**Topic:** Recursion: repeated calls and memoization

```java
int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

(a) How many calls to `fib` does `fib(5)` make, including the first one?
(b) How many times is `fib(2)` computed during that process? How many times is `fib(1)` called?
(c) What is the running time of the memoized (or bottom-up) version, in Big-O notation?

### Question 23
**Topic:** Recursion: finding bugs

```java
int fib(int n) {
    if (n == 1) return 1;
    return fib(n - 1) + fib(n - 2);
}
```

What happens when `fib(2)` is called? Explain, and fix the method.

### Question 24
**Topic:** Recursion: finding bugs

```java
int sum(int[] a, int i) {
    if (i == a.length) return 0;
    return a[i] + sum(a, i);
}
```

What happens when `sum(new int[]{1, 2, 3}, 0)` is called? Fix the method. After the fix, how many stack frames
for `sum` are on the call stack at the deepest point, for an array of length `n`?

### Question 25
**Topic:** Recursion: concepts

Mark all the statements that are true.

- [ ] Any problem that can be solved recursively can also be solved iteratively.
- [ ] A recursive implementation is always faster than the corresponding iterative one.
- [ ] Each recursive call gets its own stack frame with its own copies of the parameters and local variables.
- [ ] A recursive method must have exactly one base case.
- [ ] A wrapper method is a good place for error checks that only need to run once.
- [ ] If the base case can never be reached, the program eventually fails with a `StackOverflowError`.

---

## Section C: Searching and Sorting

### Question 26
**Topic:** Searching: recursive binary search

```java
int binSearch(int[] a, int key, int left, int right) {
    if (left > right) return -1;
    int mid = (left + right) / 2;
    if (key < a[mid]) return binSearch(a, key, left, mid - 1);
    if (key > a[mid]) return binSearch(a, key, mid + 1, right);
    return mid;
}
```

```
index:  0   1   2   3   4   5   6   7   8   9
value:  2   5   8  12  16  23  38  56  72  91
```

For each search, list the `(left, right, mid)` values of every call, and the value returned.
(a) `binSearch(a, 23, 0, 9)` &nbsp;&nbsp; (b) `binSearch(a, 60, 0, 9)`

### Question 27
**Topic:** Searching: performance

(a) What is the largest number of array elements that binary search compares with the key in a sorted
array of 1,000 elements? Of 1,000,000 elements?
(b) Answer the same questions for linear search.
(c) Binary search requires something of the array that linear search does not. What is it?

### Question 28
**Topic:** Searching: linear search with objects

```java
int linearSearch(Point[] points, Point p) {
    if (p == null) return -1;
    for (int i = 0; i < points.length; i++)
        if (p.equals(points[i])) return i;
    return -1;
}
```

`points` contains `new Point(1, 2)` at index 3. What does `linearSearch(points, new Point(1, 2))` return

(a) if `Point` does not override `equals`?
(b) if `Point` overrides `equals` to compare the coordinates?

(c) Why does the method check whether `p` is `null` first, and why is the call written as `p.equals(points[i])`
and not as `points[i].equals(p)`?

### Question 29
**Topic:** Sorting: bubble sort

Using the bubble sort implementation from the slides (an outer loop with index `i`, and an inner loop
that compares `list[j]` and `list[j+1]` for `j` from 0 to `length - i - 2`), show the array
`[5, 1, 4, 2, 8, 3]` after the first iteration and after the second iteration of the outer loop.
How many swaps happen during the first iteration?

### Question 30
**Topic:** Sorting: selection sort

Show the array `[29, 10, 14, 37, 13, 5]` after each iteration of the outer loop of selection sort
(find the smallest value in the unsorted part and swap it into place). How many swaps are actually
performed? (The implementation skips the swap when the smallest value is already in place.)

### Question 31
**Topic:** Sorting: insertion sort

Show the array `[7, 3, 9, 1, 6]` after each iteration of the outer loop of insertion sort.
How many times, in total, is an element shifted one position to the right?

### Question 32
**Topic:** Sorting: recognizing algorithms

The array `[4, 8, 2, 9, 1, 7]` is being sorted from smallest to largest. For each array below, state
which algorithm (bubble sort, selection sort, or insertion sort, as implemented in the slides)
produces it after the **first** iteration of its outer loop.

(a) `[1, 8, 2, 9, 4, 7]` &nbsp;&nbsp; (b) `[4, 2, 8, 1, 7, 9]` &nbsp;&nbsp; (c) `[4, 8, 2, 9, 1, 7]`

### Question 33
**Topic:** Sorting: performance

The input array is already sorted. Mark all the algorithms that sort it in O(n) time, as implemented in the slides.

- [ ] bubble sort
- [ ] selection sort
- [ ] insertion sort
- [ ] merge sort
- [ ] quick sort

### Question 34
**Topic:** Sorting: merging

The merge step combines two sorted, adjacent parts of an array. How many comparisons between elements
does merge make when combining:

(a) `[2, 4, 6, 8, 10]` and `[1, 3, 5, 7, 9]`?
(b) `[1, 2, 3]` and `[4, 5, 6]`?
(c) In the worst case, how many comparisons does merge make for two parts of sizes `m` and `k`?

### Question 35
**Topic:** Sorting: merge sort tracing

```
1  mergeSort(array)
2    mergeSortRec(array, 0, array.length - 1)

3  mergeSortRec(array, firstIndex, lastIndex)
4    if (firstIndex >= lastIndex)
5      return
6    mid = (firstIndex + lastIndex) / 2
7    mergeSortRec(array, firstIndex, mid)
8    mergeSortRec(array, mid + 1, lastIndex)
9    merge(array, firstIndex, mid, mid + 1, lastIndex)
```

The algorithm is applied to `[38, 27, 43, 3, 9, 82, 10]`.

(a) What does the array look like after the call on line 7 of the **first** call to `mergeSortRec` completes?
(b) After the call on line 8 of the first call completes?
(c) How many calls to `mergeSortRec` are made in total? How many of them end in the base case?
(d) How many times is `merge` called?
(e) What is the largest number of `mergeSortRec` stack frames on the call stack at the same time?

### Question 36
**Topic:** Sorting: merge sort recursion

For the merge sort from Question 35 applied to an array of 16 elements:

(a) How many calls to `mergeSortRec` end in the base case?
(b) How many times is `merge` called?
(c) What is the largest number of `mergeSortRec` stack frames on the call stack at the same time?
(d) Why is merge sort O(n log n) in the best, average and worst cases?

### Question 37
**Topic:** Sorting: merge sort bugs

Refer to the code in Question 35. What happens in each case?

(a) Line 2 passes `array.length` as the third argument, not `array.length - 1`.
(b) Line 8 passes `mid` as the second argument, not `mid + 1`.

### Question 38
**Topic:** Sorting: quick sort partitioning

```
partition(array, left, right, pivot)
  swap array[right] and array[pivot]
  set pivot to right
  set right to right - 1
  while left <= right
    while array[left] < array[pivot]
      left++
    while right >= left AND array[right] >= array[pivot]
      right--
    if right > left
      swap array[left] with array[right]
  swap array[left] with array[pivot]
  return left
```

The pivot index is chosen as `(left + right) / 2`.

(a) Apply the first partition call to `[5, 9, 2, 7, 4, 8, 1, 6]` (left = 0, right = 7). Show the array
after partitioning and the index that is returned.
(b) The next partition call is applied to the left part. Show the array after it completes and the
index it returns.

### Question 39
**Topic:** Sorting: quick sort partitioning

Each array below was partitioned once using quick sort. The pivot ended up in its final position.
Which values could have been the pivot? If no value could have been the pivot, write NOT POSSIBLE.

(a) `[3, 1, 2, 4, 7, 5, 9, 8]`
(b) `[1, 2, 6, 5, 3, 7, 9, 8]`
(c) `[4, 2, 1, 8, 6, 5, 9, 7]`

### Question 40
**Topic:** Sorting: quick sort concepts

Mark all the statements that are true.

- [ ] Quick sort performs O(n²) operations when the pivot is always the smallest or largest value of the part being sorted.
- [ ] Always picking the first element as the pivot gives O(n²) behavior on an already sorted array.
- [ ] Choosing the median of the first, middle and last elements makes a bad split less likely.
- [ ] Merge sort performs O(n²) operations in the worst case.
- [ ] After partitioning, the pivot is in its final sorted position.
- [ ] Quick sort needs a merge step after the two recursive calls.

### Question 41
**Topic:** Sorting: performance summary

Fill in the table with Big-O running times, for the implementations discussed in class.

| algorithm | best case | average case | worst case |
|---|---|---|---|
| bubble sort | | | |
| selection sort | | | |
| insertion sort | | | |
| merge sort | | | |
| quick sort | | | |

Which of these algorithms needs O(n) additional memory for a temporary array?

### Question 42
**Topic:** Sorting and recursion: recursive selection sort

Complete the recursive version of selection sort. The outer loop is replaced by recursion. The initial call is `selSort(a, 0)`.

```java
void selSort(int[] a, int start) {
    if (start >= a.length - 1) return;
    int minIdx = start;
    for (int j = start + 1; j < a.length; j++)
        if (a[j] < a[minIdx]) minIdx = j;
    ____________________________________ ;   // swap a[start] and a[minIdx]
    ____________________________________ ;
    ____________________________________ ;
    ____________________________________ ;   // recursive call
}
```

---

## Section D: Trees: Terminology, Traversals, Recursive Algorithms

Questions 43, 44, 48, 49, 50 and 51 use the binary tree **T1**:

```
             A
           /   \
          B     C
         / \     \
        D   E     F
           / \   /
          G   H I
```

### Question 43
**Topic:** Trees: terminology

For tree T1:

(a) Which node is the root? Which nodes are leaves? Which nodes are internal nodes?
(b) Who is the parent of `I`? Who are the siblings of `D`?
(c) List the ancestors of `H` and the descendants of `C`.
(d) What is the level of `G`? What is the height of node `B`? What is the height of the tree?
(e) How many edges does the tree have? How many subtrees does it have?

### Question 44
**Topic:** Trees: traversals

Write the preorder, inorder, postorder and level-order traversals of tree T1.

### Question 45
**Topic:** Trees: full and complete binary trees

For each tree, state whether it is **full** and whether it is **complete**.

```
Tree P             Tree Q             Tree R               Tree S
     1                  1                   1                  1
    / \                / \                /   \               / \
   2   3              2   3              2     3             2   3
  / \                  \                / \   /                 / \
 4   5                  5              4   5 6                 6   7
```

### Question 46
**Topic:** Trees: counting nodes and levels

(a) What is the largest number of nodes at level 4 of a binary tree (the root is at level 0)?
(b) What is the largest number of nodes in a binary tree with 5 levels?
(c) What is the smallest number of levels a binary tree with 100 nodes can have? The largest?
(d) What is the height of a complete binary tree with 50 nodes?

### Question 47
**Topic:** Trees: reconstruction from traversals

A binary tree has the following traversals:

```
preorder:  M, F, C, A, H, K, T, P, W
inorder:   A, C, F, H, K, M, P, T, W
```

(a) Draw the tree. (b) Write its postorder traversal.
(c) Can a binary tree always be reconstructed from its preorder and postorder traversals alone?
Give an example to support your answer.

### Question 48
**Topic:** Trees: iterative size with a stack

```
int size() {
    counter = 0;
    if (root is not null) {
        create an empty stack;
        stack.push(root);
        while (stack is not empty) {
            current = stack.pop();
            counter = counter + 1;
            if (current has a left child)  stack.push(left child);
            if (current has a right child) stack.push(right child);
        }
    }
    return counter;
}
```

Trace `size()` on tree T1. For each iteration of the `while` loop, show `counter`, `current`, and the stack
contents (bottom to top) at the end of the iteration. In what order are the nodes counted?
What changes if the stack is replaced with a queue?

### Question 49
**Topic:** Trees: iterative inorder traversal

```
inorder() {
    create an empty stack; current = root; done = false;
    while (!done) {
        if (current is not null) {
            stack.push(current);  current = current.left;
        } else if (stack is not empty) {
            current = stack.pop();  process current;  current = current.right;
        } else {
            done = true;
        }
    }
}
```

Apply the algorithm to tree T1.

(a) What does the stack contain (bottom to top) right after `E` is popped and processed?
(b) What is the largest number of nodes on the stack at the same time?
(c) Why does the iterative version need a stack, when the recursive version does not use one explicitly?

### Question 50
**Topic:** Trees: reading recursive code

```java
int foo(Node n) {
    if (n == null) return 0;
    if (n.left == null && n.right == null) return 1;
    return foo(n.left) + foo(n.right);
}
```

What does `foo(root)` compute? What does it return for tree T1?

- [ ] the number of nodes
- [ ] the number of leaves
- [ ] the height of the tree
- [ ] the number of internal nodes

### Question 51
**Topic:** Trees: reading recursive code

```java
int bar(Node n, int depth) {
    if (n == null) return 0;
    return depth + bar(n.left, depth + 1) + bar(n.right, depth + 1);
}
```

What does `bar(root, 0)` return for tree T1? Describe in one sentence what `bar` computes.

### Question 52
**Topic:** Trees: writing recursive methods

Write a recursive method `int countOneChild(Node n)` that returns the number of nodes in the tree
that have exactly one child. What does it return for tree T1?

### Question 53
**Topic:** Trees: general trees

A general tree is stored with nodes that have `firstChild` and `nextSibling` references.
In the tree below, `R` has children `X`, `Y`, `Z` (in that order) and `Y` has children `P`, `Q`.

```
        R
      / | \
     X  Y  Z
       / \
      P   Q
```

(a) Which node is `R.firstChild.nextSibling.firstChild.nextSibling`?
(b) What is `R.firstChild.firstChild`?
(c) Write a recursive method `int size(TreeNode n)` that counts the nodes of a general tree stored this way.

### Question 54
**Topic:** Trees: height

```java
int h1(Node n) {                          int h2(Node n) {
    if (n == null) return -1;                 if (n == null) return 0;
    return 1 + Math.max(h1(n.left),            return 1 + Math.max(h2(n.left),
                        h1(n.right));                              h2(n.right));
}                                          }
```

(a) What does each method return for a single leaf node?
(b) Which method computes the height of the tree, with leaves at height 0? What does the other one compute?
(c) What is the running time of each method for a tree with `n` nodes?

---

## Section E: Binary Search Trees

Questions 55 through 58 and 61 through 66 use the binary search tree **B1**:

```
                 50
              /      \
            30        70
           /  \      /  \
         20    40   60   80
        /  \  /  \    \    \
       10 25 35  45   65    90
                           /
                          85
```

### Question 55
**Topic:** BST: insertion

Insert the values `42, 62, 5, 95` into B1 in that order. Draw the resulting tree.

### Question 56
**Topic:** BST: removal

For each value, state whether its node is a leaf, has one child, or has two children. Then draw the tree
after removing it. **Start each removal from the original tree B1.**

(a) remove 10 &nbsp; (b) remove 60 &nbsp; (c) remove 30 (predecessor rule) &nbsp; (d) remove 30 (successor rule)
&nbsp; (e) remove 50 (predecessor rule) &nbsp; (f) remove 80

### Question 57
**Topic:** BST: searching

List the values that are compared with the target when searching B1 for (a) 35 and (b) 67. What is the result of each search?

### Question 58
**Topic:** BST: traversals and shape

(a) Write the preorder traversal of B1.
(b) If the values are inserted into an empty BST in the order of the preorder traversal, what tree results?
(c) If they are inserted in the order of the inorder traversal, what tree results? What is its height?

### Question 59
**Topic:** BST: insertion order and shape

Inserting `40, 20, 60, 10, 30, 50, 70` into an empty BST produces a perfectly balanced tree.
Mark all the insertion orders that produce **exactly the same tree**.

- [ ] `40, 60, 20, 70, 50, 30, 10`
- [ ] `20, 40, 60, 10, 30, 50, 70`
- [ ] `40, 20, 10, 30, 60, 50, 70`
- [ ] `40, 10, 20, 30, 60, 50, 70`
- [ ] `40, 60, 50, 70, 20, 30, 10`

What rule must every order that produces the same tree follow?

### Question 60
**Topic:** BST: the ordering property

(a) Which of these trees are valid binary search trees?

```
 (i)    20        (ii)    20         (iii)    20        (iv)   8
       /  \              /  \                /  \               \
     10    30          10    30            10    30              9
       \              /  \     \                /  \              \
        25           5   15     40            15    40            10
```

(b) A student checks a tree by testing, at every node, that `left.data < n.data < right.data`.
Which of the trees above shows why this test is not enough?

(c) Complete the method that correctly checks the ordering property. The initial call is `isBST(root, null, null)`.

```java
boolean isBST(Node n, Integer min, Integer max) {
    if (n == null) return ______________ ;
    if ((min != null && n.data <= min) || (max != null && n.data >= max))
        return ______________ ;
    return isBST(n.left, ______ , ______ ) && isBST(n.right, ______ , ______ );
}
```

### Question 61
**Topic:** BST: reading recursive code

```java
Node mystery(Node n, int x) {
    if (n == null) return null;
    if (n.data < x) return mystery(n.right, x);
    n.left = mystery(n.left, x);
    return n;
}
```

Draw B1 after `root = mystery(root, 35);`. What does `mystery` do in general?

### Question 62
**Topic:** BST: reading recursive code

```java
int foo(Node n, int lo, int hi) {
    if (n == null) return 0;
    if (n.data < lo) return foo(n.right, lo, hi);
    if (n.data > hi) return foo(n.left, lo, hi);
    return 1 + foo(n.left, lo, hi) + foo(n.right, lo, hi);
}
```

What does `foo(root, 25, 65)` return for B1? What does the method compute? Why can it skip the left subtree when `n.data < lo`?

### Question 63
**Topic:** BST: predecessor and successor

(a) In B1, what are the inorder predecessor and the inorder successor of 50? The successor of 45? The successor of 85? The predecessor of 60?

(b) The slides give this method, which is used when removing a node with two children:

```
T getSuccessor(BSTNode node)
    BSTNode current = node.right
    while (current.left != null)
        current = current.left
    return current.data
```

What happens if it is called on the node containing 45? Why is this not a problem during `remove`?

### Question 64
**Topic:** BST: ceiling and floor

The **ceiling** of `x` is the smallest value in the tree that is greater than or equal to `x`.
The **floor** of `x` is the largest value in the tree that is less than or equal to `x`.

(a) List the nodes visited, in order, when finding the ceiling of 47 in B1. What is the result?
(b) List the nodes visited, in order, when finding the floor of 62 in B1. What is the result?
(c) Write an iterative method `Integer floor(Node root, int x)` that visits at most one node per level and returns `null` if no such value exists.

### Question 65
**Topic:** BST: k-th smallest

(a) What is the 5th smallest value in B1?
(b) Describe an algorithm that finds the k-th smallest value in a BST. What is its running time?
(c) If each node also stored the size of its subtree, how could you find the k-th smallest value in O(H) time?

### Question 66
**Topic:** BST: performance

Mark all the statements that are true for an ordinary (not self-balancing) BST with N nodes and height H.

- [ ] `find` takes O(H) time.
- [ ] H can be as large as N - 1.
- [ ] Inserting values in increasing order produces a tree of height N - 1.
- [ ] Removing a node with two children takes O(1) time.
- [ ] An inorder traversal visits the values in sorted order.
- [ ] An inorder traversal takes O(log N) time.

### Question 67
**Topic:** BST: string keys

Insert the strings below, in this order, into an empty BST that uses alphabetical order.
Draw the tree and state its height.

```
"mango", "kiwi", "pear", "apple", "lime", "plum", "fig", "orange"
```

### Question 68
**Topic:** BST: implementing add

Complete the recursive `add` method. It returns the root of the (sub)tree after the insertion and ignores duplicate values.

```java
private Node add(Node n, T data) {
    if (n == null) return ___________________________ ;
    int c = data.compareTo(n.data);
    if (c < 0)       _______________________________ ;
    else if (c > 0)  _______________________________ ;
    return __________ ;
}
```

Why does the method return a node, rather than being `void`?

### Question 69
**Topic:** BST: generics

The class is declared as `class BST<T extends Comparable<T>>`. Mark all the statements that are true.

- [ ] The type used for `T` must implement the `Comparable<T>` interface.
- [ ] The type used for `T` must be a subclass of `BST`.
- [ ] Inside `BST`, the code may call `data.compareTo(other)` on values of type `T`.
- [ ] `BST<Object> tree = new BST<>();` compiles.
- [ ] `BST<String>` and `BST<Integer>` both compile.

---

## Section F: Balanced BSTs: AVL Trees

### Question 70
**Topic:** AVL: heights and balance factors

```
              40
            /    \
          20      60
         /  \       \
       10    30      70
      /                \
     5                  80
```

(a) Give the height and the balance factor of every node.
(b) Is this an AVL tree? If not, which node is out of balance, which rotation fixes it, and what does the tree look like afterwards?

### Question 71
**Topic:** AVL: insertion with rotations

Insert `10, 20, 30, 40, 50, 25` in this order into an empty AVL tree. Every time a rotation happens, name it
(LL, RR, LR or RL) and the node where it is applied. Draw the final tree.

### Question 72
**Topic:** AVL: insertion with rotations

The values `1, 2, 3, 4, 5, 6, 7` are inserted in increasing order into an empty AVL tree.
How many rotations are performed, and of which type? Draw the final tree.
How would the result differ for an ordinary BST?

### Question 73
**Topic:** AVL: double rotations

The values `30, 10, 20` are inserted into an empty AVL tree.

(a) Which node becomes unbalanced, and what is its balance factor?
(b) Which rotation restores the balance? Draw the result.
(c) What would the tree look like if an LL rotation were applied instead? Is that tree balanced?

### Question 74
**Topic:** AVL: implementing rotations

The LL rotation is implemented as follows:

```
AVLNode balanceLL(AVLNode A)
    AVLNode B = A.left
    A.left = B.right
    B.right = A
    updateHeight(A)
    updateHeight(B)
    return B
```

(a) Write the pseudocode for the RR rotation.
(b) Why must `updateHeight(A)` be called before `updateHeight(B)`?
(c) What is the running time of a rotation?

### Question 75
**Topic:** AVL: concepts

Mark all the statements that are true.

- [ ] `find`, `add` and `remove` in an AVL tree are O(log N) in the worst case.
- [ ] Every AVL tree is a complete binary tree.
- [ ] Every complete binary search tree satisfies the AVL property.
- [ ] Storing the height in each node makes computing a balance factor an O(1) operation.
- [ ] An imbalance with balance factor -2 at `A` and -1 at `A.left` is fixed with an RR rotation.
- [ ] After an insertion, the heights only need to be updated along the path from the new node up to the root.

### Question 76
**Topic:** AVL: minimum size (challenge)

What is the smallest number of nodes an AVL tree of height 3 can have? Draw such a tree with valid BST values.
How many nodes does the smallest AVL tree of height 4 have?

### Question 77
**Topic:** AVL: removal

```
              20
            /    \
          10      30
         /  \       \
        5    15      40
       /
      2
```

(a) Verify that this is an AVL tree.
(b) Which values can be removed **without** any rebalancing? Use the predecessor rule for nodes with two children.
Would the answer for 10 change with the successor rule?
(c) Show the tree after removing 40, including any rotation that is needed.

### Question 78
**Topic:** AVL: building without rotations

Give an order for inserting `1, 2, 3, 4, 5, 6, 7` into an empty AVL tree so that no rotation is ever needed.
What property must the order have?

---

## Section G: Priority Queues and Binary Heaps

### Question 79
**Topic:** Priority queues: implementation choices

Fill in the Big-O running times of `enqueue` and `dequeue` (remove the highest-priority element) for each implementation.

| implementation | enqueue | dequeue |
|---|---|---|
| unsorted array | | |
| sorted array (highest priority at the end) | | |
| unsorted linked list | | |
| sorted linked list (highest priority at the front) | | |
| balanced BST | | |
| binary heap | | |

Why is the binary heap usually preferred over a balanced BST for a priority queue?

### Question 80
**Topic:** Heaps: properties

Mark all the statements that are true for binary heaps with **distinct** values (0-indexed arrays).

- [ ] The root of a max-heap holds the largest value.
- [ ] The parent of the element at index `i` is at index `(i - 1) / 2`.
- [ ] The inorder traversal of a min-heap is sorted.
- [ ] A heap is always a complete binary tree.
- [ ] The smallest value in a max-heap is always in a leaf.
- [ ] The second largest value in a max-heap is at index 1 or index 2.
- [ ] The level-order traversal of a max-heap is sorted from largest to smallest.

### Question 81
**Topic:** Heaps: recognizing heaps

For each array, decide whether it represents a max-heap, a min-heap, both, or neither.

(a) `[95, 60, 78, 40, 55, 70, 12, 10, 35]`
(b) `[3, 9, 5, 14, 10, 6, 8, 17, 15, 13]`
(c) `[50, 30, 40, 35, 10, 20, 5]`
(d) `[10, 20, 15, 25, 30, 12, 40]`
(e) `[7, 7, 7]`

### Question 82
**Topic:** Heaps: adding and removing

(a) Starting with an empty max-heap, add `25, 30, 45, 32, 11, 35, 50, 12` in this order. Show the array after all the additions.
(b) Then call `remove()` twice. Show the array after each removal.
(c) Repeat (a) for a min-heap.

### Question 83
**Topic:** Heaps: adding and removing

```
                90
             /      \
           75        80
          /  \      /  \
        60    70  50    65
       /  \   /
     20   40 30
```

(a) Draw the array that stores this max-heap, marking index 0.
(b) Show the heap (as an array) after `add(88)`, starting from the original heap.
(c) Show the heap after `remove()`, starting from the original heap.

### Question 84
**Topic:** Heaps: adding to a min-heap

Add 3 to the min-heap `[5, 10, 8, 20, 15, 12, 9]`. List the swaps that happen and show the final array.

### Question 85
**Topic:** Heaps: array representation

(a) A binary min-heap has 4 levels. What are the smallest and the largest number of values it can hold?
(b) A min-heap holds 18 values in a 0-indexed array. At which index is the smallest value? In which range of indexes can the largest value be?
(c) In a 0-indexed heap, what are the indexes of the parent and the children of the element at index 13?
What are they if the array is 1-indexed (the root at index 1)?

### Question 86
**Topic:** Heaps: heap sort

(a) Add `4, 10, 3, 5, 1` in this order to an empty max-heap. Show the array after each addition.
(b) Remove all the values one at a time. In what order do they come out? Show the array after each removal.
(c) What is the running time of sorting n values this way?

### Question 87
**Topic:** Heaps: problem solving

You need to keep track of the 3 largest values in a stream of numbers, using a **min-heap** that never holds more than 3 values.

(a) Describe what happens when each new number arrives.
(b) What does the heap contain after the stream `5, 1, 9, 3, 7, 8, 2`? What value is at the root, and what does it represent?
(c) Why is a min-heap, and not a max-heap, the right choice? What is the running time for a stream of n numbers?

### Question 88
**Topic:** Priority queues: Java's PriorityQueue

What does this code print? (Java's `PriorityQueue` is a min-heap. `poll()` removes and returns the smallest element, and `peek()` returns it without removing it.)

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.add(15); pq.add(4); pq.add(22); pq.add(8); pq.add(4);
System.out.print(pq.poll() + " ");
System.out.print(pq.poll() + " ");
pq.add(1);
System.out.print(pq.peek() + " ");
System.out.print(pq.size());
```

### Question 89
**Topic:** Heaps: implementing remove

Complete the method that moves the element at index `i` down a max-heap stored in `heap[0 .. size-1]`.

```java
private void bubbleDown(int i) {
    while ( ______________________ ) {          // i has at least one child
        int child = ______________ ;            // left child
        if ( ______________________________ )   // right child exists and is larger
            child++;
        if (heap[i] >= heap[child]) ________ ;
        swap(i, child);
        i = ________ ;
    }
}
```

What goes wrong if the method always swaps with the left child?

---

## Section H: Hash Tables and Maps

### Question 90
**Topic:** Hash tables: separate chaining

The table has size `M = 7`, `hash(key) = key % 7`, and uses separate chaining (new pairs go at the end of a chain).
Insert the keys `15, 8, 22, 4, 29, 11, 36` in this order.

(a) Draw the table.
(b) Which insertions caused a collision? What is the load factor?
(c) How many key comparisons does `get(36)` make? `get(43)`?
(d) What is it about these keys that makes this table perform badly?

### Question 91
**Topic:** Hash tables: linear and quadratic probing

The table has size `M = 11` and `hash(key) = key % 11`. Insert the keys `14, 25, 3, 36, 19, 8, 47, 30` in this order using
(a) linear probing and (b) quadratic probing. For each key, list the locations checked. Draw both final tables.

(c) For the linear probing table, which locations does `get(30)` check? `get(58)`?
(d) Which method produced more collisions with these keys?

### Question 92
**Topic:** Hash tables: double hashing

The table has size `M = 7`, `hash(key) = key % 7`, and step `step(key) = 1 + key % 5`. Locations are tried in the order
`h, h + step, h + 2*step, ...` (all `% 7`). Insert `10, 17, 24, 31`. Where does each key go?
Why is double hashing better than linear probing for these keys?

### Question 93
**Topic:** Hash tables: removal with tombstones

The table has size `M = 7`, `hash(key) = key % 7`, and uses linear probing. `remove` leaves a `DELETED` marker.

(a) Insert `5, 12, 19, 6` in this order. Draw the table.
(b) Run `remove(12)`. Draw the table.
(c) Which locations does `get(6)` check, and what is the result? What would happen if `remove` had set the location to `null`?
(d) Which locations does `get(26)` check? Why does the search stop where it does?
(e) Where does `put(26, ...)` store the new pair?

### Question 94
**Topic:** Hash tables: implementation with resizing

A hash table implementation works as follows:

- separate chaining, new pairs go at the end of the chain, `hash(key) = key % capacity`, and the initial capacity is 5;
- `put` replaces the value if the key is already in the table; otherwise it adds the pair, increments `size`,
  and then, if `size / capacity > 0.75`, it **resizes**;
- `resize` creates an array of capacity `2 * capacity + 1` and re-inserts every pair, visiting the old array
  from index 0 up and each chain from front to back;
- `toString` lists the pairs as `key = value`, one per line, visiting the array from index 0 up and each chain from front to back.

```java
map.put(4, 'A');
map.put(9, 'B');
map.put(14, 'C');
map.put(9, 'D');
map.put(7, 'E');
map.put(2, 'F');
System.out.println(map);
```

(a) Draw the table after the first four calls to `put`. What is the size?
(b) Which call triggers a resize? Draw the table right after that call completes.
(c) What is printed? What is the final load factor? What does `map.get(9)` return?

### Question 95
**Topic:** Hash tables: the hashCode/equals contract

```java
class Book {
    private String isbn;
    private String title;
    public boolean equals(Object o) {        // equal if the ISBNs are equal
        if (!(o instanceof Book)) return false;
        return isbn.equals(((Book) o).isbn);
    }
    // hashCode() ???
}
```

For each possible `hashCode()`, does it follow the contract? Is it a good hash function?

(a) `return isbn.hashCode();`
(b) `return Objects.hash(isbn, title);`
(c) `return 7;`
(d) `return title.length();`
(e) no `hashCode()` method at all (the one inherited from `Object` is used)

### Question 96
**Topic:** Hash tables: changing a key

`Point` overrides `equals` (compares `x` and `y`) and `hashCode` (`Objects.hash(x, y)`, which equals `961 + 31*x + y`), and has a `setY` method.
What does this code print? Explain each line.

```java
Map<Point, String> m = new HashMap<>();
Point a = new Point(3, 4);
m.put(a, "x");
System.out.println(m.containsKey(new Point(3, 4)));
a.setY(7);
System.out.println(m.get(a));
System.out.println(m.get(new Point(3, 4)));
System.out.println(m.size());
```

What should a program do instead if it needs to change the coordinates of a key?

### Question 97
**Topic:** Hash functions: String.hashCode

`String.hashCode()` computes `s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]` (`'A'` = 65, `'B'` = 66, `'C'` = 67, `'b'` = 98).

(a) Compute `"Ab".hashCode()` and `"BC".hashCode()`.
(b) At which index do they land in a table of size 16 that uses `hashCode % 16`?
(c) Do `"AbBC"` and `"BCAb"` have the same hash code? How many strings of length 8 that are made of the blocks `"Ab"` and `"BC"` share the same hash code?
(d) Does this break the `hashCode`/`equals` contract? Why could it be a problem for a web server?

### Question 98
**Topic:** Hash functions: patterns in keys

The `Integer` keys `100, 200, 300, ..., 1500` are stored in a table that uses `hash(key) = key % M`.

(a) Where do the keys go when `M = 100`?
(b) Where do they go when `M = 101`?
(c) Why are prime table sizes often recommended?

### Question 99
**Topic:** Hash functions: negative hash codes

`h` is an `int` hash code that may be negative (including `Integer.MIN_VALUE`), and `M` is a positive table size.
Mark all the expressions that always produce an index in the range `0 ... M-1`.

- [ ] `h % M`
- [ ] `Math.abs(h) % M`
- [ ] `Math.floorMod(h, M)`
- [ ] `(h & 0x7fffffff) % M`
- [ ] `Math.abs(h % M)`

### Question 100
**Topic:** Hash tables: rehashing in Java's HashMap

A `HashMap` starts with capacity 16 and load factor 0.75. It doubles its capacity whenever the number of entries exceeds `capacity * 0.75`.

(a) Which insertion triggers the first resize?
(b) What is the capacity after 100 distinct keys have been inserted? How many resizes have happened?
(c) Each resize is O(N). Why do we still say that `put` takes O(1) time?

### Question 101
**Topic:** Hash tables: collision resolution concepts

Mark all the statements that are true.

- [ ] With separate chaining, the load factor can be larger than 1.
- [ ] With linear probing, the load factor must stay below 1.
- [ ] With quadratic probing, a prime table size and a load factor of at most 0.5 guarantee that an empty location is found.
- [ ] With linear probing, `remove` can simply set the location to `null`.
- [ ] Primary clustering is a problem for separate chaining.
- [ ] Double hashing avoids both primary and secondary clustering.

### Question 102
**Topic:** Hash tables: quadratic probing

The table has size `M = 8`, `hash(key) = key % 8`, and uses quadratic probing. Insert `0, 8, 16, 24`.
Where does each key go? What happens with 24, even though the table has empty locations?
What is the load factor when this happens? How would choosing `M` differently help?

### Question 103
**Topic:** Maps: choosing a map

Would you use a `HashMap`, a `LinkedHashMap`, or a `TreeMap` for each task? Explain briefly.

(a) count how many times each word appears in a book
(b) print all students sorted by last name
(c) remember the order in which users first logged in, without duplicates
(d) find the first appointment scheduled at or after 2pm
(e) a cache that throws away the least recently used entry when it is full

### Question 104
**Topic:** Maps: TreeMap

What does this code print?

```java
TreeMap<Integer, String> t = new TreeMap<>();
t.put(10, "a"); t.put(25, "b"); t.put(40, "c"); t.put(55, "d");
System.out.println(t.floorKey(30));
System.out.println(t.ceilingKey(30));
System.out.println(t.higherKey(40));
System.out.println(t.lowerKey(10));
System.out.println(t.headMap(40).keySet());
System.out.println(t.firstKey());
```

### Question 105
**Topic:** Maps: LinkedHashMap

```java
LinkedHashMap<String, Integer> m = new LinkedHashMap<>(16, 0.75f, true);  // access order
m.put("x", 1); m.put("y", 2); m.put("z", 3);
m.get("x");
m.put("y", 20);
m.put("w", 4);
System.out.println(m.keySet());
```

(a) What is printed?
(b) What would be printed if the map were created with `new LinkedHashMap<>()` (insertion order)?
(c) What would be printed if `m` were an LRU cache with capacity 3 (access order, removing the eldest entry when `size() > 3`)?

### Question 106
**Topic:** Maps: counting with a HashMap

What does this code print?

```java
String[] words = {"to", "be", "or", "not", "to", "be"};
Map<String, Integer> c = new HashMap<>();
for (String w : words)
    c.put(w, c.getOrDefault(w, 0) + 1);
System.out.println(c.get("to") + " " + c.get("or") + " " + c.get("is") + " " + c.size());
```

### Question 107
**Topic:** Maps: return values of Map methods

What does this code print?

```java
Map<String, Integer> m = new HashMap<>();
System.out.println(m.put("a", 1));
System.out.println(m.put("a", 5));
System.out.println(m.get("a"));
System.out.println(m.remove("b"));
System.out.println(m.size());
```

How can the return value of `put` tell you whether a key was new? When can it mislead you?

### Question 108
**Topic:** Hash tables: performance

Mark all the statements that are true.

- [ ] The average running time of `get` in a hash table with a good hash function and a bounded load factor is O(1).
- [ ] The worst-case running time of `get` in a hash table is O(1).
- [ ] Java's `HashMap` turns long chains into balanced trees, which makes the worst case of `get` O(log N).
- [ ] Rehashing a table with N entries is an O(N) operation.
- [ ] A `TreeMap` guarantees O(log N) `get`, `put` and `remove`.
- [ ] A hash table can efficiently find all keys between two values.

### Question 109
**Topic:** Hash tables: when rehashing happens

The table uses separate chaining, starts with size `M = 5`, and uses `hash(key) = key % M`. **Before** each insertion,
if the insertion would make the load factor greater than 0.75, the table first grows to size `2M + 1`
and the existing keys are re-inserted (visiting the old table from index 0 up).

(a) Insert `6, 11, 16`. Draw the table.
(b) Does inserting 3 cause a rehash? If so, what is the new size? Draw the table after inserting 3, and then after inserting 21.
(c) How many key comparisons does `get(16)` make before the rehash? After?

---

## Section I: Graphs

Questions 110, 111, 112 and 122 use the undirected graph **G1**, given by its edges:

```
A-B   A-C   B-D   C-D   C-E   D-F   E-F   F-G
```

### Question 110
**Topic:** Graphs: representations

(a) Write the adjacency list of G1, with the neighbors in alphabetical order.
(b) Write its adjacency matrix. What are its dimensions, and how many entries are 1?
(c) What is the degree of `D`? What is the sum of all the degrees, and how is it related to the number of edges?

### Question 111
**Topic:** Graphs: BFS and DFS traversals

(a) Give the BFS and DFS traversals of G1 starting at `A`.
(b) Give the BFS and DFS traversals of G1 starting at `G`.

### Question 112
**Topic:** Graphs: shortest paths in unweighted graphs

Run the BFS that records parents, starting at `A` in G1.

(a) Give the parent of every node.
(b) Reconstruct the shortest path from `A` to `G`. What is its length? Is it the only shortest path?

### Question 113
**Topic:** Graphs: directed graphs

A directed graph has the edges:

```
A->B   B->C   C->A   C->D   D->E   E->D   F->E
```

(a) Write its adjacency list. What is the in-degree of `D`? The out-degree of `C`?
(b) Which nodes can be reached from `A`? Is there a path from `D` to `A`?
(c) Give the BFS traversal starting at `A` and the BFS traversal starting at `F`.
(d) How many entries of the adjacency matrix are 1? Is the matrix symmetric?

### Question 114
**Topic:** Graphs: connected components

An undirected graph has nodes `0` to `9` and the edges:

```
0-1   1-2   3-4   5-6   6-7   7-5   9-3
```

(a) List its connected components.
(b) The graph is stored as adjacency lists `adj[v]`, and there is a global array `boolean[] visited` that starts all `false`.
Complete the methods below, which return the size of every connected component, in the order the components are discovered.
What does `componentSizes(10)` return for this graph?

```java
List<Integer> componentSizes(int V) {
    List<Integer> sizes = new ArrayList<>();
    for (int i = 0; i < V; i++) {
        ______________________________________
        ______________________________________
    }
    return sizes;
}

int dfsCount(int v) {      // marks everything reachable from v; returns how many nodes it marked
    ______________________________________
    int count = 1;
    for (int nb : adj[v])
        ______________________________________
    return count;
}
```

### Question 115
**Topic:** Graphs: comparing representations

A graph has `n` nodes and `m` edges. Mark all the statements that are true.

- [ ] An adjacency matrix uses Θ(n²) memory, no matter how many edges there are.
- [ ] With an adjacency matrix, checking whether the edge `(u, v)` exists takes O(1) time.
- [ ] With adjacency lists, listing all the neighbors of `u` takes O(deg(u)) time.
- [ ] An edge list is the best choice for quickly finding all the neighbors of a node.
- [ ] The adjacency matrix of an undirected graph is symmetric.
- [ ] BFS takes O(n + m) time with adjacency lists and O(n²) time with an adjacency matrix.

### Question 116
**Topic:** Graphs: trees

(a) Is the undirected graph with nodes `1` to `6` and edges `1-2, 1-3, 3-4, 3-5, 5-6` a tree?
(b) Is the undirected graph with nodes `1` to `6` and edges `1-2, 2-3, 3-1, 4-5, 5-6` a tree?
It also has 5 edges, so explain what is different.
(c) Describe an algorithm that decides whether an undirected graph is a tree.

### Question 117
**Topic:** Graphs: implicit graphs

(a) Each passable cell (`.`, `S` or `E`) of the grid below is a node. Two nodes are adjacent if their cells share a side.
How many nodes does the graph have? What is the length of the shortest path from `S` to `E`? Which algorithm finds it?

```
S . . #
# # . #
. . . .
. # # E
```

(b) A graph has nodes `0` to `5`. Two distinct nodes are adjacent if the sum of their labels is even.
How many edges and how many connected components does this graph have?

### Question 118
**Topic:** Graphs: shortest paths in weighted graphs

An undirected weighted graph has the edges (with weights):

```
A-B 4   A-C 1   B-C 2   B-D 5   C-D 8   D-E 3   C-E 12
```

(a) What is the shortest path from `A` to `E`, and what is its total weight?
(b) What path would a BFS (fewest edges) find from `A` to `E`? What is its weight?
(c) Why can BFS not be used to find shortest paths in weighted graphs?

### Question 119
**Topic:** Graphs: the traveling salesperson problem

Four cities have the distances below. Every pair of cities is connected.

```
A-B 2   A-C 9   A-D 10   B-C 6   B-D 4   C-D 3
```

(a) List all the different tours that start and end at `A` and visit every city exactly once (count a tour and its reverse as the same tour). Give the length of each.
(b) What is the shortest tour?
(c) How many different tours are there for 10 cities? Why is checking all of them impractical for large numbers of cities?

### Question 120
**Topic:** Graphs: BFS and DFS concepts

Mark all the statements that are true.

- [ ] BFS uses a queue.
- [ ] DFS can be implemented with recursion or with an explicit stack.
- [ ] A BFS that starts at `s` visits every node of the graph, even when the graph is disconnected.
- [ ] BFS visits nodes in non-decreasing order of their distance (number of edges) from the start node.
- [ ] DFS finds shortest paths in unweighted graphs.
- [ ] With adjacency lists, both BFS and DFS take O(n + m) time.

### Question 121
**Topic:** Graphs: finding bugs in DFS

```
dfs(v)
    visit/process v
    for nb in adj[v]
        if !visited[nb]
            dfs(nb)
    visited[v] = true
```

What happens when this DFS is run from `A` on the graph with the single edge `A-B`? Fix the algorithm.

### Question 122
**Topic:** Graphs: valid BFS orders

Assume that the neighbors of each node may be stored in **any** order. Mark all the sequences that are valid BFS traversals of G1 starting at `A`.

- [ ] `A, C, B, D, E, F, G`
- [ ] `A, B, C, E, D, F, G`
- [ ] `A, B, D, C, E, F, G`
- [ ] `A, C, B, E, D, F, G`
- [ ] `A, B, C, D, E, G, F`

---
---

# Answer Key

## Section A

**1.** Stack after each character (bottom to top): `{` → `{` ; `[` → `{ [` ; `(` → `{ [ (` ; `)` → `{ [` ; `]` → `{` ;
`(` → `{ (` ; `}` → the algorithm pops `(`, which does not match `}`. **Invalid**: the error is detected at the 7th character, the final `}`.

**2.** Valid: `([]{})`, `{[()()]}`, and the empty string.
`([)]`: mismatched pop (`)` pops `[`). `((())`: the stack is not empty at the end. `)(`: pop from an empty stack.

**3.** Tokens from right to left: `4, 8, /, 2, 4, +, 3, *, -`.
`[4]` → `[4, 8]` → `/`: pop 8, pop 4, 8/4 = 2 → `[2]` → `[2, 2]` → `[2, 2, 4]` → `+`: 4 + 2 = 6 → `[2, 6]` →
`[2, 6, 3]` → `*`: 3 × 6 = 18 → `[2, 18]` → `-`: 18 − 2 = **16**. The largest stack size is **3**.
(Check: `(3 * (4 + 2)) - (8 / 4) = 16`.)

**4.** Prefix: `* - 7 2 + 3 * 4 5`. Postfix: `7 2 - 3 4 5 * + *`. Value: 5 × 23 = **115**.

**5.** (a) `1101` (b) `1000` (c) It prints the binary representation of `n`. The stack reverses the order of the remainders.

**6.** (a) `0 1 1 2 3 5` (b) `[8, 13]` (c) the Fibonacci numbers.

**7.** (a) Removed in the order 3, 6, 2, 7, 5, 1. **Child 4 wins.**
(b) `repeat K-1 times: queue.enqueue(queue.dequeue())`, then `queue.dequeue()` (this child is removed).

**8.** (a) `df` (b) the empty string. Use a stack: push every normal character and pop on `<`. A stack gives
the characters back in reverse, so the result is either reversed at the end or built with a structure that
allows access from both ends (a deque, or a `StringBuilder` used as a stack).

**9.** (a) `R` → `[5,4,3,2,1]`, `D` → `[4,3,2,1]`, `R` → `[1,2,3,4]`, `D` → `[2,3,4]`. Output `[2, 3, 4]`.
(b) `error` (the third `D` is applied to an empty list).
(c) A real reversal costs O(n) each time, so the whole program can take O(n · p) steps, about 10¹⁰ here. Instead, store the list in a
**deque** and keep a boolean "reversed" flag: `R` flips the flag in O(1), and `D` removes from the front (or from the back
if the flag is set) in O(1). At the end, print the list front to back or back to front, depending on the flag.

## Section B

**10.**

| call | a | b | x | val | returns |
|---|---|---|---|---|---|
| foo(6, 3) | 6 | 3 | 3 | 27 | 729 |
| foo(3, 3) | 3 | 3 | 1 | 3 | 27 |
| foo(1, 3) | 1 | 3 | 0 | 1 | 3 |
| foo(0, 3) | 0 | 3 | – | – | 1 |

4 calls. `foo(a, b)` computes b<sup>a</sup> (here 3⁶ = 729).

**11.** `bar(13, 4)` returns **52**. The calls are bar(13), bar(6), bar(3), bar(1), bar(0): **5 calls**, returning 0, 4, 12, 24, 52 from the deepest call up.
`bar(a, b)` computes `a * b` using only addition and halving.

**12.** (a) 6 calls (a = 5, 4, 3, 2, 1, 0). (b) `power(1024, 2)`: 1025 calls. `foo(1024, 2)`: 12 calls
(a = 1024, 512, 256, 128, 64, 32, 16, 8, 4, 2, 1, 0). (c) `power`: O(a). `foo`: O(log a).

**13.** The first and the fourth options. The second never counts anything, and the third never makes the string shorter,
so it recurses forever (`StackOverflowError`).

**14.** (a) `""` has length 0, so the base case is skipped. Then `last = -1` and `str.charAt(-1)` throws a
`StringIndexOutOfBoundsException`. Fix: use `str.length() == 0` as the base case and return `str`.
(b) A string that is not `null` can never become `null` in a recursive call, so checking it in every call wastes time.
The wrapper performs the check once and then calls the recursive method.

**15.** (a) 9 (b) -3 (c) 4 frames. The 4th call (on node 7) is the base case `n.next == null`.
(d) The largest value in the list (it returns 0 for an empty list).

**16.** `print(5)`: `5 3 1 1 3 5`. `print(4)`: `4 2 2 4`.

**17.** (a) The first is `000`, the last is `111`, and the fourth is `011`. (b) 1 + 2 + 4 + 8 = **15** calls.
(c) The first is `111` and the last is `000`.

**18.** (a) 2³ = **8**. (b) Version 1: 1 + 2 + 4 + 8 + 16 = **31** calls (16 sequences are generated and 8 are thrown away).
Version 2: 1 + 2 + 4 + 4 + 8 = **19** calls.

**19.** `perms(prefix + remaining.charAt(i), remaining.substring(0, i) + remaining.substring(i + 1))`.
Order: `cat, cta, act, atc, tca, tac`. For 5 distinct characters, 5! = **120** lines are printed.

**20.** The calls `(index, sum)`: `(0,0) → (1,3) → (2,11)` [11 > 10: false] `→ (2,3) → (3,8) → (4,10)` [sum == target: true].
It returns **true** after 6 calls. The subset found is **3 + 5 + 2**.

**21.** (a) The sum never reaches 10, so the recursion continues past the end of the array. `array[4]` throws an
`ArrayIndexOutOfBoundsException`. (b) The check `sum > target → false` is wrong: a later negative value could bring the sum
back down to the target. With negative values, the search can stop only at the end of the array (or when the sum equals the target).

**22.** (a) **15** calls. (b) `fib(2)` is computed **3** times, and `fib(1)` is called **5** times. (c) **O(n)**.

**23.** `fib(2)` calls `fib(1)` (which returns 1) and `fib(0)`. `fib(0)` is not a base case, so it calls `fib(-1)` and
`fib(-2)`, and so on, without ever reaching a base case: the result is a `StackOverflowError`. Fix: `if (n <= 1) return n;`.

**24.** `sum(a, i)` calls itself with the same `i`, so it never gets closer to the base case. The result is a `StackOverflowError`.
Fix: `return a[i] + sum(a, i + 1);`. After the fix there are **n + 1** frames at the deepest point (i = 0 ... n).

**25.** True: the 1st, 3rd, 5th and 6th statements. (Recursion adds the overhead of method calls, so it is often a bit *slower*,
and a recursive method can have several base cases.)

## Section C

**26.** (a) `(0,9,4)`: a[4] = 16 < 23 → `(5,9,7)`: a[7] = 56 > 23 → `(5,6,5)`: a[5] = 23 → returns **5**.
(b) `(0,9,4)`: 16 < 60 → `(5,9,7)`: 56 < 60 → `(8,9,8)`: 72 > 60 → `(8,7)`: left > right → returns **-1**.

**27.** (a) 10 for 1,000 elements, and 20 for 1,000,000 elements (⌊log₂ n⌋ + 1). (b) 1,000 and 1,000,000.
(c) The array must be sorted.

**28.** (a) **-1**. The `equals` inherited from `Object` compares references, and the argument is a different object.
(b) **3**. (c) If `p` were `null`, `p.equals(...)` would throw a `NullPointerException`. Calling `equals` on `p`
(which is known not to be null) works even when some array locations are `null`, because `p.equals(null)` simply returns false.

**29.** After the 1st iteration: `[1, 4, 2, 5, 3, 8]` (4 swaps). After the 2nd iteration: `[1, 2, 4, 3, 5, 8]`.

**30.** `[5, 10, 14, 37, 13, 29]` → `[5, 10, 14, 37, 13, 29]` (no swap) → `[5, 10, 13, 37, 14, 29]` →
`[5, 10, 13, 14, 37, 29]` → `[5, 10, 13, 14, 29, 37]`. **4** swaps.

**31.** `[3, 7, 9, 1, 6]` → `[3, 7, 9, 1, 6]` → `[1, 3, 7, 9, 6]` → `[1, 3, 6, 7, 9]`. Shifts: 1 + 0 + 3 + 2 = **6**.

**32.** (a) selection sort (b) bubble sort (c) insertion sort (inserting 8 after 4 changes nothing).

**33.** Only **insertion sort** is O(n) (its inner loop stops immediately). The bubble sort in the slides has no early
exit, so it is still O(n²). Selection sort is O(n²). Merge sort and quick sort are O(n log n).

**34.** (a) **9** comparisons (the right part runs out after 9; then 10 is copied without a comparison).
(b) **3** comparisons. (c) **m + k − 1**.

**35.** (a) `[3, 27, 38, 43, 9, 82, 10]` (b) `[3, 27, 38, 43, 9, 10, 82]` (c) **13** calls, **7** of them base cases.
(d) **6** (e) **4**.

**36.** (a) 16 (b) 15 (c) 5 (d) There are about log₂ n levels of recursion, and the merges on each level process n elements
in total. The splitting does not depend on the values, so the work is the same for every input.

**37.** (a) The last index used is `array.length`, which is out of bounds. The algorithm eventually accesses
`array[array.length]` and throws an `ArrayIndexOutOfBoundsException`. (b) For a part of size 2, `[i, i+1]`,
`mid = i`, so line 8 calls `mergeSortRec(array, i, i+1)` again on the same range. The recursion never ends: `StackOverflowError`.

**38.** (a) The pivot index is 3 (value 7). The result is `[5, 1, 2, 6, 4, 7, 9, 8]`, and the method returns **5**.
(b) The left part is indexes 0 to 4. The pivot index is 2 (value 2). The result is `[1, 2, 4, 6, 5, 7, 9, 8]`, and the method returns **1**.

**39.** (a) 4 (b) 1, 2 and 7 (c) NOT POSSIBLE.

**40.** True: the 1st, 2nd, 3rd and 5th statements.

**41.**

| algorithm | best | average | worst |
|---|---|---|---|
| bubble sort | O(n²) | O(n²) | O(n²) |
| selection sort | O(n²) | O(n²) | O(n²) |
| insertion sort | O(n) | O(n²) | O(n²) |
| merge sort | O(n log n) | O(n log n) | O(n log n) |
| quick sort | O(n log n) | O(n log n) | O(n²) |

**Merge sort** needs O(n) extra memory for the temporary array used by `merge`.

**42.**
```java
int tmp = a[start];
a[start] = a[minIdx];
a[minIdx] = tmp;
selSort(a, start + 1);
```

## Section D

**43.** (a) Root: A. Leaves: D, G, H, I. Internal nodes: A, B, C, E, F. (b) The parent of I is F. D's sibling is E.
(c) The ancestors of H are E, B, A. The descendants of C are F and I. (d) G is at level 3. The height of B is 2. The height of the tree is 3.
(e) 8 edges (n − 1), and 9 subtrees (one per node).

**44.** Preorder: A B D E G H C F I. Inorder: D B G E H A C I F. Postorder: D G H E B I F C A.
Level-order: A B C D E F G H I.

**45.** P: full yes, complete yes. Q: full no, complete no. R: full no (3 has one child), complete yes. S: full yes, complete no.

**46.** (a) 2⁴ = 16 (b) 2⁵ − 1 = 31 (c) At least ⌊log₂ 100⌋ + 1 = **7** levels, and at most **100** levels (a chain). (d) ⌊log₂ 50⌋ = **5**.

**47.** (a)
```
           M
         /   \
        F     T
       / \   / \
      C   H P   W
     /     \
    A       K
```
(b) Postorder: A C K H F P W T M.
(c) No. For example, the tree "X with left child Y" and the tree "X with right child Y" both have preorder X, Y and postorder Y, X.
(An inorder traversal is needed to tell left from right.)

**48.**

| counter | current | stack after the iteration |
|---|---|---|
| 1 | A | B, C |
| 2 | C | B, F |
| 3 | F | B, I |
| 4 | I | B |
| 5 | B | D, E |
| 6 | E | D, G, H |
| 7 | H | D, G |
| 8 | G | D |
| 9 | D | (empty) |

The nodes are counted in the order A C F I B E H G D, and the method returns 9. With a queue, it still counts all 9 nodes,
but in level order: A B C D E F G H I.

**49.** (a) `[A]` (b) **3** (for example A, B, D). (c) The stack remembers the nodes whose left subtree is being explored,
so that the traversal can come back to them. The recursive version gets this for free from the method call stack.

**50.** The number of **leaves**. It returns **4** for T1.

**51.** **17** (0 + 1 + 1 + 2 + 2 + 2 + 3 + 3 + 3). It computes the sum of the depths of all the nodes.

**52.**
```java
int countOneChild(Node n) {
    if (n == null) return 0;
    int here = ((n.left == null) != (n.right == null)) ? 1 : 0;
    return here + countOneChild(n.left) + countOneChild(n.right);
}
```
It returns **2** for T1 (C and F).

**53.** (a) Q (b) `null` (X has no children) (c)
```java
int size(TreeNode n) {
    if (n == null) return 0;
    return 1 + size(n.firstChild) + size(n.nextSibling);
}
```

**54.** (a) `h1` returns 0 and `h2` returns 1. (b) `h1`. `h2` computes the number of levels (the number of nodes on the longest path from the root to a leaf).
(c) Both are O(n), because they visit every node.

## Section E

**55.**
```
                  50
              /        \
            30          70
           /  \        /  \
         20    40     60   80
        /  \  /  \      \    \
       10 25 35  45     65    90
      /         /      /     /  \
     5         42     62    85   95
```

**56.** (a) 10 is a leaf: 20's left child becomes null.
(b) 60 has one child: 70's left child becomes 65.
(c) 30 has two children. Its predecessor is 25, so 25 replaces 30 and 20's right child becomes null.
(d) With the successor rule, 35 replaces 30 and 40's left child becomes null.
(e) 50 has two children. Its predecessor is 45, so 45 becomes the root and 40's right child becomes null.
(f) 80 has one child: 70's right child becomes 90 (which still has 85 as its left child).

Preorder of each result: (a) 50 30 20 25 40 35 45 70 60 65 80 90 85; (b) 50 30 20 10 25 40 35 45 70 65 80 90 85;
(c) 50 25 20 10 40 35 45 70 60 65 80 90 85; (d) 50 35 20 10 25 40 45 70 60 65 80 90 85;
(e) 45 30 20 10 25 40 35 70 60 65 80 90 85; (f) 50 30 20 10 25 40 35 45 70 60 65 90 85.

**57.** (a) 50, 30, 40, 35: found. (b) 50, 70, 60, 65: then 65's right child is null, so the search reports not found.

**58.** (a) 50 30 20 10 25 40 35 45 70 60 65 80 90 85. (b) Exactly B1 again: every node is inserted after its parent.
(c) A chain of right children (10, 20, 25, ..., 90), which has height 13.

**59.** The 1st, 3rd and 5th orders. Rule: the root (40) must come first, and every value must be inserted after its parent
(20 before 10 and 30; 60 before 50 and 70).

**60.** (a) (ii) and (iv) are valid. (i) is not: 25 is in the left subtree of 20 but larger than 20. (iii) is not: 15 is in the right subtree of 20.
(b) (i) (or (iii)): every node is correctly ordered relative to its own children, but not relative to an ancestor.
(c) `true`; `false`; `isBST(n.left, min, n.data) && isBST(n.right, n.data, max)`.

**61.**
```
          50
        /    \
      40      70
     /  \    /  \
    35  45  60   80
              \    \
              65    90
                   /
                  85
```
It removes every value smaller than `x` from the tree.

**62.** **8** (25, 30, 35, 40, 45, 50, 60, 65). It counts the values in the range `[lo, hi]`. When `n.data < lo`,
every value in the left subtree is smaller than `n.data`, and therefore also smaller than `lo`.

**63.** (a) The predecessor of 50 is 45 and its successor is 60. The successor of 45 is 50. The successor of 85 is 90. The predecessor of 60 is 50.
(b) 45 has no right child, so `current` is `null` and `current.left` throws a `NullPointerException`. `remove` only uses
this method for nodes with two children, so the node always has a right subtree.

**64.** (a) 50 (candidate 50, go left), 30 (smaller, go right), 40 (go right), 45 (go right, null): the result is **50**.
(b) 50 (candidate 50, go right), 70 (larger, go left), 60 (candidate 60, go right), 65 (larger, go left, null): the result is **60**.
(c)
```java
Integer floor(Node n, int x) {
    Integer best = null;
    while (n != null) {
        if (n.data == x) return x;
        if (n.data > x) n = n.left;
        else { best = n.data; n = n.right; }
    }
    return best;
}
```

**65.** (a) **35** (10, 20, 25, 30, 35). (b) Do an inorder traversal with a counter, and stop when the counter reaches k.
This is O(k + H), which is O(N) in the worst case. (c) At each node, let L be the size of its left subtree.
If k ≤ L, go left. If k = L + 1, this node is the answer. Otherwise, go right looking for the (k − L − 1)-th smallest value.

**66.** True: the 1st, 2nd, 3rd and 5th statements. (Finding the predecessor or successor takes O(H). An inorder traversal takes O(N).)

**67.**
```
              mango
            /       \
         kiwi        pear
        /    \      /    \
     apple   lime orange  plum
         \
         fig
```
The height is 3.

**68.** `new Node(data)`; `n.left = add(n.left, data)`; `n.right = add(n.right, data)`; `n`.
The new node must be attached to its parent. Returning the (possibly new) root of each subtree lets the caller
store it in `left` or `right`, and it also handles an empty tree (`root = add(root, data)`).

**69.** True: the 1st, 3rd and 5th statements.

## Section F

**70.** (a) Heights: 5:0, 10:1, 30:0, 20:2, 80:0, 70:1, 60:2, 40:3. Balance factors: 40: 0, 20: −1, 10: −1, 5: 0, 30: 0, 60: **+2**, 70: +1, 80: 0.
(b) No. Node 60 is out of balance (right-right case), so an **RR rotation at 60** fixes it:
```
          40
        /    \
      20      70
     /  \    /  \
    10  30  60  80
   /
  5
```

**71.** Inserting 30: **RR at 10** gives 20(10, 30). Inserting 50: **RR at 30** gives 20(10, 40(30, 50)).
Inserting 25 (as the left child of 30): node 20 has balance factor +2 and 40 has −1, so an **RL at 20** is needed.
```
        30
      /    \
    20      40
   /  \       \
  10  25       50
```

**72.** **4 RR rotations**, at 1 (when 3 is added), at 3 (when 5 is added), at 2 (when 6 is added), and at 5 (when 7 is added).
The final tree is 4(2(1, 3), 6(5, 7)), which is perfectly balanced. An ordinary BST would be a chain of height 6.

**73.** (a) 30, with balance factor −2 (its left child 10 has balance factor +1). (b) An **LR rotation**, which gives 20(10, 30).
(c) An LL rotation gives 10 with right child 30, which has left child 20. 10 now has balance factor +2, so the tree is still unbalanced.

**74.** (a)
```
AVLNode balanceRR(AVLNode A)
    AVLNode B = A.right
    A.right = B.left
    B.left = A
    updateHeight(A)
    updateHeight(B)
    return B
```
(b) After the rotation, A is a child of B, so B's height depends on A's new height. (c) O(1).

**75.** True: the 1st, 3rd, 4th and 6th statements. (The case in the 5th statement needs an LL rotation.)

**76.** **7** nodes. One example (heights in edges):
```
        5
      /   \
     3     7
    / \     \
   2   4     8
  /
 1
```
The smallest AVL tree of height 4 has 12 nodes (N(h) = N(h−1) + N(h−2) + 1, with N(0) = 1 and N(1) = 2).

**77.** (a) Heights: 2:0, 5:1, 15:0, 10:2, 40:0, 30:1, 20:3. Balance factors: 20: −1, 10: −1, 5: −1, 30: +1. All are in {−1, 0, 1}.
(b) **2**, **5** and **10** (with the predecessor rule, 5 replaces 10 and 2 moves up). With the successor rule,
removing 10 makes 15 replace it, 15's left subtree has height 1 and its right subtree is empty, so a rotation would be needed.
Removing 15, 20, 30 or 40 requires rebalancing.
(c) After removing 40, node 20 has balance factor −2 and 10 has −1, so an **LL rotation at 20** is needed:
```
        10
      /    \
     5      20
    /      /  \
   2      15   30
```

**78.** For example, `4, 2, 6, 1, 3, 5, 7`. Each value must be inserted after its parent in the perfectly balanced tree:
the median first, then the medians of each half, and so on.

## Section G

**79.**

| implementation | enqueue | dequeue |
|---|---|---|
| unsorted array | O(1) amortized | O(N) |
| sorted array | O(N) | O(1) |
| unsorted linked list | O(1) | O(N) |
| sorted linked list | O(N) | O(1) |
| balanced BST | O(log N) | O(log N) |
| binary heap | O(log N) | O(log N) |

A heap has the same running times as a balanced BST, but it is stored in a simple array (no references or rebalancing),
it does not maintain a full ordering that a priority queue does not need, and `front()` is O(1).

**80.** True: the 1st, 2nd, 4th, 5th and 6th statements.

**81.** (a) max-heap (b) min-heap (c) neither (30 is smaller than its child 35, and the root 50 is not the minimum)
(d) neither (15 is larger than its child 12) (e) both.

**82.** (a) `[50, 32, 45, 25, 11, 30, 35, 12]` (b) `[45, 32, 35, 25, 11, 30, 12]`, then `[35, 32, 30, 25, 11, 12]`
(c) `[11, 12, 35, 25, 30, 45, 50, 32]`.

**83.** (a) `[90, 75, 80, 60, 70, 50, 65, 20, 40, 30, _, _]`, with 90 at index 0.
(b) 88 goes to index 10, then is swapped with 70 and then with 75: `[90, 88, 80, 60, 75, 50, 65, 20, 40, 30, 70]`.
(c) 30 moves to the root and is swapped with 80 and then with 65: `[80, 75, 65, 60, 70, 50, 30, 20, 40]`.

**84.** 3 goes to index 7. It is swapped with 20 (index 3), then with 10 (index 1), then with 5 (index 0).
The result is `[3, 5, 8, 10, 15, 12, 9, 20]`.

**85.** (a) At least 8 and at most 15. (b) The smallest value is at index 0. The largest value is in a leaf: indexes 9 to 17.
(c) 0-indexed: the parent is at 6 and the children are at 27 and 28. 1-indexed: the parent is at 6 and the children are at 26 and 27.

**86.** (a) `[4]` → `[10, 4]` → `[10, 4, 3]` → `[10, 5, 3, 4]` → `[10, 5, 3, 4, 1]`.
(b) They come out as 10, 5, 4, 3, 1, leaving `[5, 4, 3, 1]` → `[4, 1, 3]` → `[3, 1]` → `[1]` → `[]`.
Placing each removed value at the back of the array produces the array sorted in ascending order.
(c) O(n log n): n additions and n removals, each O(log n).

**87.** (a) Add the number. If the heap now holds 4 values, remove the minimum. (Equivalently: if the heap is full and
the new number is larger than the root, replace the root.) (b) {7, 8, 9}. The root is **7**, the 3rd largest value seen so far.
(c) The value that must be thrown away is the smallest of the current top 3, and a min-heap keeps exactly that value at the root.
The running time is O(n log k), which is O(n) for k = 3.

**88.** `4 4 1 4`

**89.** `2*i + 1 < size`; `2*i + 1`; `child + 1 < size && heap[child + 1] > heap[child]`; `break`; `child`.
If the method always used the left child, a larger right child could end up below a smaller parent.
For example, in `[1, 5, 9]`, swapping 1 with 5 gives `[5, 1, 9]`, where 9 is larger than its parent 5.

## Section H

**90.** (a) Index 1: 15 → 8 → 22 → 29 → 36. Index 4: 4 → 11. All the other indexes are empty.
(b) 8, 22, 29, 36 and 11 collided. The load factor is 7/7 = 1.0.
(c) `get(36)`: 5 comparisons. `get(43)`: 43 % 7 = 1, 5 comparisons, not found.
(d) Most of the keys have the same remainder modulo 7, so they all land in the same chain.

**91.** (a) Linear probing: 14→3; 25: 3, 4; 3: 3, 4, 5; 36: 3, 4, 5, 6; 19→8; 8: 8, 9; 47: 3, 4, 5, 6, 7; 30: 8, 9, 10.
Table: `[_, _, _, 14, 25, 3, 36, 47, 19, 8, 30]`.
(b) Quadratic probing: 14→3; 25: 3, 4; 3: 3, 4, 7; 36: 3, 4, 7, 1; 19→8; 8: 8, 9; 47: 3, 4, 7, 1, 8, 6;
30: 8, 9, 1, 6, 2. Table: `[_, 36, 30, 14, 25, _, 47, 3, 19, 8, _]`.
(c) `get(30)`: 8, 9, 10 (found). `get(58)`: 58 % 11 = 3, so it checks 3, 4, 5, 6, 7, 8, 9, 10, 0 and stops at the empty index 0: not found (9 locations).
(d) Linear probing: 13 collisions. Quadratic probing: 16 collisions. With these keys, quadratic probing had more.

**92.** 10 → 3. 17: step 3, tries 3, 6 → **6**. 24: step 5, tries 3, 1 → **1**. 31: step 2, tries 3, 5 → **5**.
All four keys have the same home index, but each follows its own probe sequence, so they do not pile up in one cluster.

**93.** (a) `[19, 6, _, _, _, 5, 12]` (5→5; 12: 5, 6; 19: 5, 6, 0; 6: 6, 0, 1).
(b) `[19, 6, _, _, _, 5, DELETED]`.
(c) `get(6)` checks 6 (DELETED, keep going), 0 (19), and 1 (6: found). With `null` at index 6, the search would stop
immediately and wrongly report that 6 is not in the table.
(d) It checks 5, 6, 0, 1, 2. It stops at index 2 because it has never been used: if 26 were in the table, `put` would have placed it there or earlier.
(e) At index 6, the first DELETED location the search passed (after checking that 26 is not already in the table).

**94.** (a) Index 4: (4, A) → (9, D) → (14, C). The size is 3.
(b) `put(7, 'E')`: the size becomes 4, and 4/5 = 0.8 > 0.75. The new capacity is 11. Afterwards:
index 3: (14, C); index 4: (4, A); index 7: (7, E); index 9: (9, D).
(c) Printed:
```
2 = F
14 = C
4 = A
7 = E
9 = D
```
The load factor is 5/11, and `get(9)` returns `'D'`.

**95.** (a) It follows the contract and is a good hash function. (b) It breaks the contract: two books with the same ISBN and different titles are equal but have different hash codes.
(c) It follows the contract but is terrible: every key collides, so every operation is O(N). (d) It breaks the contract
(equal books may have titles of different lengths), and it would have many collisions anyway. (e) It breaks the contract:
two distinct but equal `Book` objects almost always get different hash codes.

**96.** `true`, `null`, `null`, `1`. After `setY(7)`, the key object stored in the map is (3, 7), whose hash code (1061)
differs from the one used when it was stored (1058). `get(a)` searches the wrong place. `get(new Point(3, 4))` searches the right place, but
the key there is no longer equal to (3, 4). The pair is still in the map, so the size is 1. Instead: remove the pair, change the point,
and put it back. Better still, make key classes immutable.

**97.** (a) Both are 65 × 31 + 98 = 66 × 31 + 67 = **2113**. (b) Index 1. (c) Yes. All four strings `AbAb`, `AbBC`, `BCAb` and `BCBC`
have the hash code 2032706. Length 8 means 4 blocks, so there are 2⁴ = 16 such strings. (d) No. Unequal objects are allowed to have the same hash code.
But an attacker can generate thousands of colliding keys (hash flooding) and make the server's map operations slow.

**98.** (a) Every key goes to index 0. (b) 100k % 101 = 101 − k, so the keys go to indexes 100, 99, ..., 86, all different.
(c) Keys often follow patterns (multiples of 10, 100, and so on). A prime size shares no factors with those patterns, so the keys spread out.

**99.** `Math.floorMod(h, M)`, `(h & 0x7fffffff) % M` and `Math.abs(h % M)`. (`h % M` can be negative, and `Math.abs(Integer.MIN_VALUE)` is negative.)

**100.** (a) The 13th (12 = 16 × 0.75). (b) **256**, after 4 resizes (at the 13th, 25th, 49th and 97th insertions).
(c) The capacity doubles each time, so after a resize at size N, the next one happens only after about N more insertions.
Spread over those insertions, the cost is O(1) per `put` (amortized).

**101.** True: the 1st, 2nd, 3rd and 6th statements.

**102.** 0 → 0, 8 → 1, 16 → 4. For 24, the offsets i² mod 8 are only 0, 1 and 4, so it can only try indexes 0, 1 and 4,
which are all taken. The insertion fails even though 5 locations are empty. The load factor is 3/8 at that point.
A prime table size (with a load factor of at most 0.5) guarantees that an empty location is found.

**103.** (a) `HashMap` (b) `TreeMap` (c) `LinkedHashMap` (or `LinkedHashSet`) (d) `TreeMap` (`ceilingKey`)
(e) `LinkedHashMap` in access order, with `removeEldestEntry`.

**104.**
```
25
40
55
null
[10, 25]
10
```

**105.** (a) `[z, x, y, w]` (b) `[x, y, z, w]` (c) `[x, y, w]` (z is the least recently used key, so it is removed).

**106.** `2 1 null 4`

**107.**
```
null
1
5
null
1
```
`put` returns the previous value, or `null` if the key was new. This is misleading when the key was already in the map with the value `null`.

**108.** True: the 1st, 3rd, 4th and 5th statements.

**109.** (a) Index 1: 6 → 11 → 16 (load factor 3/5).
(b) Yes: 4/5 = 0.8 > 0.75, so the table grows to size **11** first. After inserting 3: index 0: 11; index 3: 3; index 5: 16; index 6: 6.
After inserting 21: also index 10: 21. (c) 3 comparisons before the rehash, 1 after it.

## Section I

**110.** (a) A: B, C. B: A, D. C: A, D, E. D: B, C, F. E: C, F. F: D, E, G. G: F.
(b)
```
    A B C D E F G
A   0 1 1 0 0 0 0
B   1 0 0 1 0 0 0
C   1 0 0 1 1 0 0
D   0 1 1 0 0 1 0
E   0 0 1 0 0 1 0
F   0 0 0 1 1 0 1
G   0 0 0 0 0 1 0
```
It is 7 × 7, with **16** entries equal to 1. (c) The degree of D is 3. The degrees add up to 16 = 2 × 8, twice the number of edges.

**111.** (a) BFS: A B C D E F G. DFS: A B D C E F G. (b) BFS: G F D E B C A. DFS: G F D B A C E.

**112.** (a) parent[B] = A, parent[C] = A, parent[D] = B, parent[E] = C, parent[F] = D, parent[G] = F.
(b) A → B → D → F → G, of length 4. It is not the only one: A-C-D-F-G and A-C-E-F-G also have length 4.

**113.** (a) A: [B]. B: [C]. C: [A, D]. D: [E]. E: [D]. F: [E]. The in-degree of D is 2 and the out-degree of C is 2.
(b) From A: B, C, D, E (not F). No, there is no path from D to A (from D you can only reach E).
(c) From A: A B C D E. From F: F E D. (d) 7 entries are 1 (one per edge). The matrix is not symmetric.

**114.** (a) {0, 1, 2}, {3, 4, 9}, {5, 6, 7}, {8}.
(b)
```java
// in componentSizes:
if (!visited[i])
    sizes.add(dfsCount(i));

// in dfsCount:
visited[v] = true;
//   ... inside the loop:
if (!visited[nb]) count += dfsCount(nb);
```
It returns `[3, 3, 3, 1]`.

**115.** True: the 1st, 2nd, 3rd, 5th and 6th statements.

**116.** (a) Yes: it is connected and has n − 1 = 5 edges (so it has no cycle). (b) No: it is not connected, and it has a cycle (1-2-3).
(c) Run BFS or DFS from any node. The graph is a tree if every node is visited (it is connected) and the number of edges is exactly n − 1.
(Alternatively: it is connected and no traversal reaches an already visited node other than through the edge it arrived on.)

**117.** (a) 10 nodes. The shortest path has length **6**: (0,0) → (0,1) → (0,2) → (1,2) → (2,2) → (2,3) → (3,3).
BFS finds it. (b) The even labels {0, 2, 4} are all adjacent to each other, and so are the odd labels {1, 3, 5}: **6 edges** and **2 components**.

**118.** (a) A → C → B → D → E, with weight 1 + 2 + 5 + 3 = **11**. (b) A → C → E (2 edges), with weight 13.
(c) BFS minimizes the number of edges, not the total weight. A path with more edges can be lighter.

**119.** (a) A-B-C-D-A: 2 + 6 + 3 + 10 = 21. A-B-D-C-A: 2 + 4 + 3 + 9 = 18. A-C-B-D-A: 9 + 6 + 4 + 10 = 29.
(b) **A-B-D-C-A**, with length 18. (c) (10 − 1)!/2 = 181,440. The number of tours grows factorially, so even fast
computers cannot check all of them for, say, 30 cities.

**120.** True: the 1st, 2nd, 4th and 6th statements.

**121.** A is not marked as visited before its neighbors are explored. `dfs(A)` calls `dfs(B)`, which sees that A is
"not visited" and calls `dfs(A)` again, and so on forever (`StackOverflowError`). Fix: mark `visited[v] = true` at the
start of `dfs(v)`, before the loop (or check at the start whether `v` is already visited and return).

**122.** The 1st and the 4th sequences. In the 2nd, B is dequeued before C, so D (B's neighbor) must be visited before E.
In the 3rd, D (distance 2) comes before C (distance 1). In the 5th, G (distance 4) comes before F (distance 3).
