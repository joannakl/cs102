# CSCI-UA 102 Final Exam: Practice Question Pool

This pool covers the material of the whole semester. It is organized by topic. Each question is tagged
with the topic and sub-topic it covers. An answer key follows the questions.

Your section may not have covered all the topics, so focus on the ones that were discussed in class.

Unless a question says otherwise, use these conventions:

- **Tree height**: a leaf has height 0 and an empty tree has height -1 (height counts edges).
- **AVL balance factor**: `height(right subtree) - height(left subtree)`.
  A value of -2 means that the left subtree is too deep, and +2 means that the right subtree is too deep.
- **BST removal**: when a node has two children, use the **predecessor** rule
  (the largest value in the left subtree) unless the question asks for the successor.
- **Graph traversals**: when a node has several neighbors, visit them in **alphabetical**
  (or increasing numerical) order. Use these versions of DFS and BFS, where `adj` is the
  adjacency list of a graph with `n` nodes. Both run in O(n + m) time for a graph with `m` edges.

  ```
  visited[n] - boolean array, initially all false

  dfs ( start )
      if visited[start] return   //already processed this node

      visited[start] = true      //mark before exploring neighbors
      visit/process the node

      for neighbor in adj[start]
          dfs( neighbor )
  ```

  ```
  visited[n] - boolean array, initially all false
  queue      - stores nodes to process

  bfs ( start )
      visited[start] = true
      visit/process the start node
      queue.enqueue( start )

      while queue is not empty
          node = queue.dequeue()
          for neighbor in adj[node]
              if ! visited[neighbor]
                  visited[neighbor] = true
                  visit/process neighbor
                  queue.enqueue( neighbor )
  ```
- **Heaps**: the array representation is 0-indexed, so the root is at index 0.
- **"Mark all that apply"** questions may have more than one correct answer.

| Section | Topic | Questions |
|---|---|---|
| A | Java Programs in Memory: Stack and Heap | 1 – 10 |
| B | Algorithm Performance and Big-O | 11 – 16 |
| C | Singly Linked Lists | 17 – 29 |
| D | Array-Based Lists and Amortized Analysis | 30 – 36 |
| E | Doubly and Circular Linked Lists, Iterators, Generics | 37 – 45 |
| F | Stacks and Queues: Implementations | 46 – 57 |
| G | Problem Solving with Stacks and Queues | 58 – 66 |
| H | Recursion | 67 – 82 |
| I | Searching and Sorting | 83 – 99 |
| J | Graphs | 100 – 112 |
| K | Trees: Terminology, Traversals, Recursive Algorithms | 113 – 124 |
| L | Binary Search Trees | 125 – 139 |
| M | Balanced BSTs: AVL Trees | 140 – 148 |
| N | Priority Queues and Binary Heaps | 149 – 159 |
| O | Hash Tables and Maps | 160 – 179 |

---

## Section A: Java Programs in Memory: Stack and Heap

For the questions in this section, assume that a `char` takes 2 bytes, an `int` takes 4 bytes, a `double` takes 8 bytes, and a memory address (a reference) takes 8 bytes.

### Question 1
**Topic:** Java memory: arrays

(a) How many bytes are allocated for the elements of each array? Do not count any array header.
`new int[25]`, `new double[10]`, `new char[12]`, `new String[6]` (count only the reference slots).
(b) `int[] a = new int[25];` starts at address 2000. What is the address of `a[7]`? Of the last element?
(c) `Point[] pts = new Point[5];` starts at address 6000. What is the address of `pts[3]`? Does the answer change after `pts[3] = new Point(7, 8);`?

### Question 2
**Topic:** Java memory: stack vs. heap

The code below is inside a method. For each item, state whether it is stored on the stack or on the heap.

```java
int count = 102;
Point p = new Point(1, 2);
int[] nums = new int[5];
Point[] pts = new Point[3];
pts[0] = new Point(3, 4);
```

(a) `count` (b) the reference `p` (c) the `Point` object that `p` refers to (d) the `x` field of that object
(e) the reference `nums` (f) `nums[2]` (g) `pts[0]` (h) the `Point` object that `pts[0]` refers to

### Question 3
**Topic:** Java memory: references and aliasing

`Circle` has a public field `radius` and a constructor that sets it.

```java
Circle a = new Circle(4);
Circle b = new Circle(9);
Circle c = a;
c.radius = 12;
a = b;
b.radius = 3;
b = c;
System.out.println(a.radius + " " + b.radius + " " + c.radius);
```

What is printed? How many `Circle` objects exist? Draw the references after the last assignment.

### Question 4
**Topic:** Java memory: `==` vs. `equals`

`Point` has public fields `x` and `y`, and its `equals` method compares both coordinates.

```java
Point p1 = new Point(3, 5);
Point p2 = new Point(3, 5);
Point p3 = p1;
p3.y = 8;
System.out.println(p1 == p2);
System.out.println(p1.equals(p2));
System.out.println(p1 == p3);
System.out.println(p2.equals(new Point(3, 5)));
System.out.println(p1.y);
```

What is printed? How many `Point` objects are created on the heap?

### Question 5
**Topic:** Java memory: pass-by-value

```java
public static void main(String[] args) {
    int n = 4;
    int[] data = {1, 2, 3};
    change(n, data);
    System.out.println(n + " " + data[0] + " " + data[1]);
}
static void change(int k, int[] arr) {
    k = k * 10;
    arr[0] = k;
    arr = new int[]{7, 8, 9};
    arr[1] = 100;
}
```

(a) What is printed?
(b) Which variables are in the stack frame for `main`? For `change`?
(c) What happens to the array `{7, 100, 9}` after `change` returns?

### Question 6
**Topic:** Java memory: swapping

```java
static void swap(Point a, Point b)  { Point t = a; a = b; b = t; }
static void swapX(Point a, Point b) { int t = a.x; a.x = b.x; b.x = t; }

Point p = new Point(1, 1);
Point q = new Point(2, 2);
swap(p, q);
System.out.println(p.x + " " + q.x);
swapX(p, q);
System.out.println(p.x + " " + q.x);
```

What is printed? Explain why one method has a visible effect and the other does not.

### Question 7
**Topic:** Java memory: stack frames

```java
static void main(String[] args) { a(); }
static void a()      { b(1); c(); }
static void b(int x) { if (x < 3) b(x + 1); }
static void c()      { b(2); }
```

(a) Show the stack frames (bottom to top) at the moment `b(3)` starts for the first time.
(b) What is the largest number of frames on the stack at the same time?
(c) How many stack frames are created in total while the program runs?

### Question 8
**Topic:** Java memory: stack frame contents

```java
static int countVowels(String s, boolean ignoreY) {
    int count = 0;
    String vowels = "aeiou";
    for (int i = 0; i < s.length(); i++) {
        char ch = s.charAt(i);
        if (vowels.indexOf(ch) >= 0) count++;
    }
    return count;
}
```

How many local variables (including parameters) does the stack frame for `countVowels` hold? Which of them are references?
Where is the `String` object `"aeiou"` stored?

### Question 9
**Topic:** Java memory: arrays of objects

```java
Circle[] cs = new Circle[6];
for (int i = 0; i < 4; i++)
    cs[i] = new Circle(i + 1);
cs[4] = cs[1];
cs[1] = null;
cs[0] = cs[3];
```

(a) How many `Circle` objects are created?
(b) Draw the array and show which object (by radius) each element refers to.
(c) How many different `Circle` objects can still be reached through the array? Which object is garbage?
(d) If `cs` starts at address 6000, what is the address of `cs[4]`?

### Question 10
**Topic:** Java memory: concepts

Mark all the statements that are true.

- [ ] Local variables of primitive types are stored on the stack.
- [ ] Every object created with `new` is stored on the heap.
- [ ] A heap object is deleted as soon as the method that created it returns.
- [ ] Infinite recursion eventually causes a `StackOverflowError`.
- [ ] An `int` array declared inside a method stores its elements on the stack.
- [ ] `javac` compiles source code into bytecode, which is executed by the Java Virtual Machine.

---

## Section B: Algorithm Performance and Big-O

### Question 11
**Topic:** Performance: the phone-book search

A phone book is searched with three algorithms: *Take 1* (turn one page at a time), *Take 2* (turn two pages at a time and go back one page if you overshoot),
and *Take 3* (open in the middle and throw away the half that cannot contain the name).

(a) For a 1,000-page phone book, what is the largest number of pages each algorithm looks at (approximately)?
(b) Answer the same question for a 1,000,000-page phone book.
(c) Give the Big-O running time of each algorithm.

### Question 12
**Topic:** Performance: Big-O of code fragments

Give the Big-O running time of each fragment in terms of `n`.

```java
// (a)
for (int i = 0; i < n; i++) sum += a[i];
// (b)
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++) sum += i * j;
// (c)
while (n > 1) n = n / 2;
// (d)
for (int i = 0; i < n; i++)
    for (int j = i; j < n; j++) sum++;
// (e)
x = a[n / 2];
// (f)
for (int i = 1; i < n; i *= 2)
    for (int j = 0; j < n; j++) sum++;
// (g)
for (int i = 0; i < n; i++)
    for (int j = 0; j < 5; j++) sum++;
```

### Question 13
**Topic:** Performance: operations on sorted data

(a) An array holds `n ≥ 2` distinct numbers sorted from smallest to largest in indexes `0 ... size-1`, and `size` is known.
Mark all the operations that are **O(1)**.

- [ ] find the smallest value
- [ ] find the largest value
- [ ] find the median
- [ ] remove the largest value
- [ ] remove the smallest value (the remaining values must start at index 0)
- [ ] insert a new value so that the array stays sorted
- [ ] decide whether a given value is in the array

(b) The same values are stored in a sorted **singly** linked list with `head` and `tail` references. Which of the operations above are O(1) now?

### Question 14
**Topic:** Performance: growth rates

An algorithm takes 2 seconds on an input of size 1,000,000. Approximately how long does it take on an input of size 4,000,000 if its running time is
(a) O(n)? (b) O(n²)? (c) O(log n)? (d) O(1)?

### Question 15
**Topic:** Performance: arrays vs. linked lists

Fill in the Big-O running times.

| operation | array (with resizing) | singly linked list with `head` and `tail` |
|---|---|---|
| access the element at index `i` | | |
| search, unsorted data | | |
| search, sorted data | | |
| add at the end | | |
| add at the front | | |
| remove from the end | | |

### Question 16
**Topic:** Performance: binary search on a linked list

The values in a singly linked list are sorted. Explain why binary search does not give O(log N) performance on this list.
What is the best running time you can achieve for a search?

---

## Section C: Singly Linked Lists

For the code-tracing questions, draw the list(s) after the code runs. Show `head`, `tail`, and any other references that still point to nodes. Omit nodes that can no longer be reached.

### Question 17
**Topic:** Linked lists: tracing reference changes

```
head                  tail
 |                     |
 v                     v
[A] -> [B] -> [C] -> [D] -> null
```

```java
Node n = new Node('X');
n.next = head.next;
head.next = n;
head = head.next.next;
```

### Question 18
**Topic:** Linked lists: tracing reference changes

```
head                         tail
 |                            |
 v                            v
[1] -> [2] -> [3] -> [4] -> [5] -> null
```

```java
Node cur = head;
while (cur.next != tail)
    cur = cur.next;
cur.next = null;
tail = cur;
```

(a) Draw the list after the code runs. What does the code do? What is its running time?
(b) What happens if the list has exactly one node?

### Question 19
**Topic:** Linked lists: reading code

Each node stores an `int`. What is printed for the list `5 -> 3 -> 8 -> 6 -> 7 -> 2 -> null`? What does the code count?

```java
Node cur = head;
int count = 0;
while (cur != null && cur.next != null) {
    if (cur.data > cur.next.data) count++;
    cur = cur.next;
}
System.out.println(count);
```

### Question 20
**Topic:** Linked lists: iterating the wrong way

This method is part of the linked list class.

```java
void printList() {
    while (head != null) {
        System.out.print(head.data + ", ");
        head = head.next;
    }
}
```

Does it print the whole list? What is wrong with it? Fix it.

### Question 21
**Topic:** Linked lists: adding at the front

Complete the method so that it works for empty and non-empty lists. The class has `head`, `tail` and `size` fields.

```java
public void addFirst(E data) {
    Node<E> n = new Node<>(data);
    ________________________________ ;
    ________________________________ ;
    ________________________________ ;
    size++;
}
```

What goes wrong if the two statements `n.next = head;` and `head = n;` are written in the opposite order?

### Question 22
**Topic:** Linked lists: removing from the front

```java
public E removeFirst() {
    if (head == null) return null;
    E data = head.data;
    head = head.next;
    size--;
    return data;
}
```

(a) This method has a bug when the list has exactly one node. What is it? Add the missing line.
(b) Describe a sequence of calls after which the bug produces a visibly wrong result.

### Question 23
**Topic:** Linked lists: implementing get

Write `public E get(int pos)` for a singly linked list with `head` and `size` fields. Throw `NoSuchElementException` if `pos` is invalid.
What is its running time?

### Question 24
**Topic:** Linked lists: implementing find

```java
public int find(E it) {
    Node<E> current = head;
    int counter = 0;
    while (current != null && !current.data.equals(it)) {
        current = current.next;
        counter++;
    }
    if (current == null) return -1;
    return counter;
}
```

(a) What does `find("m")` return for the list `"k" -> "m" -> "p" -> "m"`? What does `find("z")` return?
(b) What happens if `it` is `null`? What happens if some node stores `null` as its data? How can the method be fixed?

### Question 25
**Topic:** Linked lists: stopping at the right node

Write a code fragment that sets `cur` to the **second-to-last** node of a singly linked list. If the list has fewer than two nodes,
`cur` must be `null` and the code must not crash. Why would this be useful?

### Question 26
**Topic:** Linked lists: adding numbers

Positive integers are stored in linked lists with the ones digit in the first node. For example, 1,673 is `3 -> 7 -> 6 -> 1`.

(a) What list represents the sum of `3 -> 7 -> 6 -> 1` and `9 -> 4 -> 5`?
(b) What list represents the sum of `9 -> 9` and `1`?
(c) Describe the algorithm. What must happen after one of the lists runs out of nodes, and at the very end?

### Question 27
**Topic:** Linked lists: reversing a list

```java
Node prev = null, cur = head;
while (cur != null) {
    Node nxt = cur.next;
    cur.next = prev;
    prev = cur;
    cur = nxt;
}
tail = head;
head = prev;
```

The code runs on `[P] -> [Q] -> [R] -> [S] -> null`.

(a) Draw the nodes and the references `head`, `prev` and `cur` after two iterations of the loop.
(b) Draw the final list.
(c) What is the running time? How much extra memory does it use?

### Question 28
**Topic:** Linked lists: slow and fast references

```java
Node slow = head, fast = head;
while (fast.next != null && fast.next.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
System.out.println(slow.data);
```

What is printed for `10 -> 20 -> 30 -> 40 -> 50`? For `10 -> 20 -> 30 -> 40 -> 50 -> 60`? What does the code find?

### Question 29
**Topic:** Linked lists: detecting a loop

In a list with a *loop*, the last node points back to some node in the list instead of to `null`.
Describe an algorithm that decides whether a list (given only `head`) has a loop, using O(1) extra memory. Why does it always stop?

---

## Section D: Array-Based Lists and Amortized Analysis

### Question 30
**Topic:** Dynamic arrays: doubling

A dynamic array starts with capacity 2 and doubles its capacity whenever an `add` finds it full. Starting empty, 20 elements are appended.

(a) What is the final capacity? Which insertions trigger a resize?
(b) How many element copies are made in total during the resizes?
(c) How many times is the element at index 0 copied? The element at index 10?

### Question 31
**Topic:** Dynamic arrays: amortized analysis

30 elements are appended to an initially empty dynamic array with initial capacity 3.

(a) The capacity grows by **adding 3** each time the array is full. How many resizes happen, and how many element copies in total?
(b) The capacity **doubles** each time the array is full. How many resizes, and how many copies?
(c) Explain why appending takes amortized O(1) time with multiplicative growth, but not with additive growth.

### Question 32
**Topic:** Array lists: removing at a position

An array-based list stores `String`s in `words` and tracks the count in `size`. Mark all the loop headers that correctly complete `remove`.

```java
public String remove(int pos) {
    if (pos < 0 || pos >= size) throw new NoSuchElementException();
    String removed = words[pos];
    for ( ____________________________ )
        words[i] = words[i + 1];
    words[size - 1] = null;
    size--;
    return removed;
}
```

- [ ] `int i = pos; i < size - 1; i++`
- [ ] `int i = pos; i < size; i++`
- [ ] `int i = size - 1; i > pos; i--`
- [ ] `int i = pos + 1; i < size; i++`

### Question 33
**Topic:** Array lists: ArrayList operations

```java
ArrayList<String> L = new ArrayList<>();
L.add("a"); L.add("b"); L.add("c");
L.add(1, "d");
L.remove(2);
L.add(0, "e");
L.set(3, "f");
System.out.println(L + " " + L.size() + " " + L.indexOf("d") + " " + L.contains("b"));
```

What is printed? How many element shifts are made in total by the calls to `add(index, ...)` and `remove(index)`?

### Question 34
**Topic:** Array lists: capacity and size

An `ArrayList` has capacity 8 and holds 5 elements.

(a) After 3 elements are removed, what are its capacity and its size?
(b) What does `trimToSize()` change?
(c) Why is `clear()` O(N) for an `ArrayList`, even though it could simply set `size` to 0?

### Question 35
**Topic:** Array lists: performance of iteration

```java
for (int i = 0; i < list.size(); i++)
    System.out.println(list.get(i));
```

(a) What is the running time of this loop if `list` is an `ArrayList`? A `LinkedList`?
(b) What is the running time of the same loop written with an iterator, for each class?
(c) The alternative `equals` from the slides compares `this.get(i)` with `other.get(i)` for every `i`. What is its running time for two `LinkedList`s?

### Question 36
**Topic:** Lists: equality

What does each line print? `List.of` creates an unmodifiable list, and `Arrays.asList` creates a list from its arguments.

```java
ArrayList<Integer> a = new ArrayList<>(List.of(1, 2, 3));
LinkedList<Integer> b = new LinkedList<>(List.of(1, 2, 3));
ArrayList<Integer> c = new ArrayList<>(List.of(3, 2, 1));
List<String> d = Arrays.asList("x", null);
List<String> e = Arrays.asList("x", null);
System.out.println(a.equals(b));
System.out.println(a.equals(c));
System.out.println(a == new ArrayList<>(a));
System.out.println(d.equals(e));
```

---

## Section E: Doubly and Circular Linked Lists, Iterators, Generics

### Question 37
**Topic:** Doubly linked lists: tracing

`<=>` indicates references in both directions. Draw the list after the code runs, with the final positions of `head` and `tail`.

```
 head                          tail
  |                             |
  v                             v
null<-[A]<=>[B]<=>[C]<=>[D]->null
```

```java
Node t = tail.prev;
t.prev.next = tail;
tail.prev = t.prev;
t = null;
```

### Question 38
**Topic:** Doubly linked lists: inserting a node

`n` is a new node that must be inserted right after node `p`, which is **not** the last node. Mark all the orderings of statements that work correctly.

- [ ] `n.prev = p;  n.next = p.next;  p.next.prev = n;  p.next = n;`
- [ ] `p.next = n;  n.prev = p;  n.next = p.next;  p.next.prev = n;`
- [ ] `n.next = p.next;  n.prev = p;  p.next = n;  n.next.prev = n;`
- [ ] `p.next.prev = n;  p.next = n;  n.prev = p;  n.next = p.next;`

### Question 39
**Topic:** Doubly linked lists: removing the last node

Complete the method for a doubly linked list with `head` and `tail`. It must run in O(1) time and handle a one-element list.

```java
public E removeLast() {
    if (tail == null) return null;
    E d = tail.data;
    if (head == tail) {
        ________________________________ ;
    } else {
        ________________________________ ;
        ________________________________ ;
    }
    size--;
    return d;
}
```

Why can a singly linked list not remove its last node in O(1) time, even with a `tail` reference?

### Question 40
**Topic:** Circular linked lists

A circular **singly** linked list keeps only a `tail` reference (the first node is `tail.next`).

(a) Write the statements for `addFirst(n)` and `addLast(n)` for a non-empty list. Both must be O(1).
(b) The list is `A -> B -> C -> (back to A)` with `tail` at `C`. Draw it after `addLast(D)` and then `addFirst(Z)`.

### Question 41
**Topic:** Circular doubly linked lists: tracing

The list is circular: `E.next` is `A` and `A.prev` is `E`.

```
   head
    |
    v
==>[A]<=>[B]<=>[C]<=>[D]<=>[E]<==
||                              ||
==================================
```

```java
Node cur = head.next.next;
cur.prev.next = cur.next;
cur.next.prev = cur.prev;
head = cur.next;
cur.next = null;
cur.prev = null;
```

Draw the resulting list and show the final position of `head`. Which values are printed by following `next` four times, starting at `head`?

### Question 42
**Topic:** Linked lists: is it circular?

(a) A list has `head` and `tail` references. How can you decide in O(1) time whether it is circular?
(b) A list has only a `head` reference, and it is either an ordinary list or circular (the last node points to the first). Describe an O(N) algorithm.
(c) Why does the algorithm from (b) not work for a list in which the last node points to a node in the middle?

### Question 43
**Topic:** Iterators: independent iterators

What is printed? No operation changes the list.

```java
List<String> list = List.of("hello", "big", "pink", "cat");
Iterator<String> a = list.iterator();
Iterator<String> b = list.iterator();
System.out.print(a.next());
a.next();
System.out.print(b.next());
System.out.print(a.next());
System.out.print(b.next() + a.next());
System.out.print(a.hasNext());
```

What would one more call to `a.next()` do?

### Question 44
**Topic:** Iterators: implementing an iterator

Complete the iterator for a singly linked list class `MyList<E> implements Iterable<E>`, which has a `head` field.

```java
private class MyIterator implements Iterator<E> {
    private Node<E> current = ____________ ;
    public boolean hasNext() {
        return ______________________ ;
    }
    public E next() {
        if (!hasNext()) throw new NoSuchElementException();
        ______________________________ ;
        ______________________________ ;
        return ____________ ;
    }
}
public Iterator<E> iterator() {
    return ______________________ ;
}
```

Why must `iterator()` return a **new** iterator object every time it is called?

### Question 45
**Topic:** Generics and abstract data types

Mark all the statements that are true.

- [ ] `Node<int> n = new Node<>();` compiles.
- [ ] `Node<Integer> n = new Node<>();` compiles.
- [ ] A generic `Node<E>` class lets the same code store values of any reference type.
- [ ] An abstract data type specifies the operations and their behavior, not how the data is stored.
- [ ] `ArrayList<E>` and `LinkedList<E>` implement the same `List<E>` interface, so they have the same performance.
- [ ] A Java interface can be used to describe an abstract data type.

---

## Section F: Stacks and Queues: Implementations

### Question 46
**Topic:** Stacks: tracing an array-based stack

The stack is stored in an array of capacity 4, with the bottom at index 0. Show the array and `size` after each operation. What does each `pop` and `peek` return?

```
push(4)
push(9)
push(1)
pop()
push(6)
peek()
TMP = pop()
push(2 * TMP)
push(3)
```

What happens if `push(5)` is called next?

### Question 47
**Topic:** Queues: tracing queue operations

Show the queue (front to back) after the operations below. What do `dequeue` and `front` return?

```
enqueue 3
enqueue 8
enqueue 1
dequeue
enqueue 4
front
TMP = dequeue
enqueue 2 * TMP
TMP = front
enqueue 10 * TMP
```

### Question 48
**Topic:** Queues: circular array

A circular array-based queue has capacity `C = 6`, `front = 4`, `size = 3`, and contains `X`, `Y`, `Z` (front to back).
`enqueue` stores an item at index `(front + size) mod C`. `dequeue` clears the front slot and advances `front` by one, modulo `C`.

(a) Draw the array.
(b) Draw the array after `enqueue(W)`, `dequeue()`, `dequeue()`, `enqueue(V)`, `enqueue(U)`. Give the final values of `front`, `size` and `back` (the index where the next item will be stored).

### Question 49
**Topic:** Queues: growing a circular array

A circular queue has capacity 4 and is full: `front = 2`, and the array is `[C, D, A, B]` (so the queue, front to back, is `A, B, C, D`).
`enqueue(E)` must grow the array to capacity 8.

(a) The old elements are copied to the same indexes in the new array. Why does this not work?
(b) Each element at index `i` of the old array is copied to index `(i - front) mod 4` of the new array. Draw the new array after `E` is added. What are `front`, `size` and `back`?

### Question 50
**Topic:** Queues: modulo arithmetic

(a) Compute by hand: `19 mod 6`, `-4 mod 6`, `-13 mod 6`, `18 mod 6`.
(b) What does `-4 % 6` evaluate to in Java? Write a Java expression that computes the true modulus of `x` and `cap` for negative `x`.
(c) A circular queue has `capacity = 12`, `front = 9`, and `size = 7`. At which index is the next element added? At which index is the last element in the queue?

### Question 51
**Topic:** Stacks and queues: choosing the ends of a linked list

The list is singly linked.

(a) With only a `head` reference, what are the running times of `push` and `pop` if the top of the stack is at the **front** of the list? At the **end**?
(b) A queue uses a list with `head` and `tail`. Where should the front and the back of the queue be? What goes wrong with the opposite choice?

### Question 52
**Topic:** Stacks and queues: performance

Fill in the Big-O running times, assuming good implementations (a circular array for the array-based queue).

| operation | array stack | linked stack | array queue | linked queue |
|---|---|---|---|---|
| add (`push` / `enqueue`) | | | | |
| remove (`pop` / `dequeue`) | | | | |
| `peek` / `front` | | | | |

Which operations have a worst case that differs from their typical case, and why?

### Question 53
**Topic:** Queues: implementing a queue with two stacks

A queue is implemented with two stacks, `in` and `out`. `enqueue(x)` pushes `x` onto `in`. `dequeue()` pops from `out`, but if `out` is empty,
it first pops every element of `in` and pushes it onto `out`.

(a) What do the `dequeue` calls return in the sequence below? What do `in` and `out` contain at the end?

```
enqueue(1); enqueue(2); enqueue(3); dequeue(); enqueue(4); dequeue(); dequeue();
```

(b) What is the worst-case running time of one `dequeue`? Why is the amortized time O(1)?

### Question 54
**Topic:** Stacks and queues: reversing a queue

Using one stack and only the queue operations, describe how to reverse the order of the elements in a queue. Show the steps for the queue `1, 2, 3, 4` (front to back).
What is the running time?

### Question 55
**Topic:** Stacks and queues: Java's Deque

`ArrayDeque` implements the `Deque` interface. `push` and `pop` work at the front, as on a stack.

```java
Deque<Integer> d = new ArrayDeque<>();
d.push(1);
d.push(2);
d.addLast(3);
d.offerFirst(4);
System.out.print(d.pop() + " " + d.pollLast() + " " + d.peekFirst() + " " + d.size());
```

(a) What is printed?
(b) Which `Deque` methods would you use to treat it as a queue (add at the back, remove from the front)?

### Question 56
**Topic:** Stacks and queues: Java library methods

(a) What is the difference between `Queue.poll()` and `Queue.remove()` when the queue is empty?
(b) What is the difference between `Queue.offer()` and `Queue.add()`?
(c) Why does the Java documentation recommend `Deque` implementations instead of the `Stack` class?

### Question 57
**Topic:** Stacks and queues: concepts

Mark all the statements that are true.

- [ ] A stack is a last-in, first-out (LIFO) structure.
- [ ] In an array-based stack with the bottom at index 0, the top element is at index `size - 1`.
- [ ] In an array-based stack, putting the top at index 0 makes `push` and `pop` O(1).
- [ ] A queue is a first-in, first-out (FIFO) structure.
- [ ] In a circular array-based queue, `size` equals `(back - front) mod capacity` whenever `size < capacity`.
- [ ] A queue built from a singly linked list with only a `head` reference can have O(1) `enqueue` and `dequeue`.

---

## Section G: Problem Solving with Stacks and Queues

### Question 58
**Topic:** Stacks: bracket matching

Use the stack-based bracket matching algorithm to validate the expression below.
Show the contents of the stack after each character is processed. Is the expression
valid? If not, at which character does the algorithm detect the error?

```
{ [ ( ) ] ( }
```

### Question 59
**Topic:** Stacks: bracket matching

Mark all the strings that the bracket matching algorithm (supporting `()`, `[]` and `{}`) reports as **valid**.

- [ ] `([]{})`
- [ ] `([)]`
- [ ] `((())`
- [ ] `)(`
- [ ] `{[()()]}`
- [ ] the empty string

For each invalid string, explain how the algorithm detects the problem: a mismatched pop, a pop from an empty stack, or a non-empty stack at the end.

### Question 60
**Topic:** Stacks: evaluating prefix expressions

Use the stack-based prefix evaluation algorithm (scan the tokens from right to left) to evaluate:

```
- * 3 + 4 2 / 8 4
```

Show the stack after each token. What is the final value? What is the largest
number of values on the stack at any one time?

### Question 61
**Topic:** Prefix and postfix notation

Write the infix expression below in prefix notation and in postfix notation. Then evaluate it.

```
(7 - 2) * (3 + 4 * 5)
```

### Question 62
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

### Question 63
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

### Question 64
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

### Question 65
**Topic:** Stacks: the backspace problem

An editor shows the backspace key as the character `<`. Each `<` erases the character
before it. What text was intended by each input below? Which data structure would you use, and why?

(a) `ab<c<<de<f` &nbsp;&nbsp;&nbsp; (b) `a<a<a<aa<<`

### Question 66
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

## Section H: Recursion

### Question 67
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

### Question 68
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

### Question 69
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
from Question 67 make? (Ignore integer overflow.)
(c) Express the number of calls for each function in Big-O notation, in terms of `a`.

### Question 70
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

### Question 71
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

### Question 72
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

### Question 73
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

### Question 74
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

### Question 75
**Topic:** Recursion: generating sequences with restrictions

We want all binary sequences of length `n = 4` that **do not** have a `0` at index 2 (zero-based).

(a) How many such sequences are there?
(b) Version 1 generates all sequences and prints only the ones that qualify.
Version 2 never appends a `0` when the sequence has length 2. How many recursive calls (including the first one)
does each version make?

### Question 76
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

### Question 77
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

### Question 78
**Topic:** Recursion: backtracking (subset sum)

Refer to the algorithm in Question 77.

(a) What would go wrong if the `index == array.size` check were removed and the algorithm were called
on `[1, 1, 1, 1]` with target 10?
(b) The array may now contain negative numbers. Which base case is no longer correct, and why?

### Question 79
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

### Question 80
**Topic:** Recursion: finding bugs

```java
int fib(int n) {
    if (n == 1) return 1;
    return fib(n - 1) + fib(n - 2);
}
```

What happens when `fib(2)` is called? Explain, and fix the method.

### Question 81
**Topic:** Recursion: finding bugs

```java
int sum(int[] a, int i) {
    if (i == a.length) return 0;
    return a[i] + sum(a, i);
}
```

What happens when `sum(new int[]{1, 2, 3}, 0)` is called? Fix the method. After the fix, how many stack frames
for `sum` are on the call stack at the deepest point, for an array of length `n`?

### Question 82
**Topic:** Recursion: concepts

Mark all the statements that are true.

- [ ] Any problem that can be solved recursively can also be solved iteratively.
- [ ] A recursive implementation is always faster than the corresponding iterative one.
- [ ] Each recursive call gets its own stack frame with its own copies of the parameters and local variables.
- [ ] A recursive method must have exactly one base case.
- [ ] A wrapper method is a good place for error checks that only need to run once.
- [ ] If the base case can never be reached, the program eventually fails with a `StackOverflowError`.

---

## Section I: Searching and Sorting

### Question 83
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

### Question 84
**Topic:** Searching: performance

(a) What is the largest number of array elements that binary search compares with the key in a sorted
array of 1,000 elements? Of 1,000,000 elements?
(b) Answer the same questions for linear search.
(c) Binary search requires something of the array that linear search does not. What is it?

### Question 85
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

### Question 86
**Topic:** Sorting: bubble sort

Using the bubble sort implementation from the slides (an outer loop with index `i`, and an inner loop
that compares `list[j]` and `list[j+1]` for `j` from 0 to `length - i - 2`), show the array
`[5, 1, 4, 2, 8, 3]` after the first iteration and after the second iteration of the outer loop.
How many swaps happen during the first iteration?

### Question 87
**Topic:** Sorting: selection sort

Show the array `[29, 10, 14, 37, 13, 5]` after each iteration of the outer loop of selection sort
(find the smallest value in the unsorted part and swap it into place). How many swaps are actually
performed? (The implementation skips the swap when the smallest value is already in place.)

### Question 88
**Topic:** Sorting: insertion sort

Show the array `[7, 3, 9, 1, 6]` after each iteration of the outer loop of insertion sort.
How many times, in total, is an element shifted one position to the right?

### Question 89
**Topic:** Sorting: recognizing algorithms

The array `[4, 8, 2, 9, 1, 7]` is being sorted from smallest to largest. For each array below, state
which algorithm (bubble sort, selection sort, or insertion sort, as implemented in the slides)
produces it after the **first** iteration of its outer loop.

(a) `[1, 8, 2, 9, 4, 7]` &nbsp;&nbsp; (b) `[4, 2, 8, 1, 7, 9]` &nbsp;&nbsp; (c) `[4, 8, 2, 9, 1, 7]`

### Question 90
**Topic:** Sorting: performance

The input array is already sorted. Mark all the algorithms that sort it in O(n) time, as implemented in the slides.

- [ ] bubble sort
- [ ] selection sort
- [ ] insertion sort
- [ ] merge sort
- [ ] quick sort

### Question 91
**Topic:** Sorting: merging

The merge step combines two sorted, adjacent parts of an array. How many comparisons between elements
does merge make when combining:

(a) `[2, 4, 6, 8, 10]` and `[1, 3, 5, 7, 9]`?
(b) `[1, 2, 3]` and `[4, 5, 6]`?
(c) In the worst case, how many comparisons does merge make for two parts of sizes `m` and `k`?

### Question 92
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

### Question 93
**Topic:** Sorting: merge sort recursion

For the merge sort from Question 92 applied to an array of 16 elements:

(a) How many calls to `mergeSortRec` end in the base case?
(b) How many times is `merge` called?
(c) What is the largest number of `mergeSortRec` stack frames on the call stack at the same time?
(d) Why is merge sort O(n log n) in the best, average and worst cases?

### Question 94
**Topic:** Sorting: merge sort bugs

Refer to the code in Question 92. What happens in each case?

(a) Line 2 passes `array.length` as the third argument, not `array.length - 1`.
(b) Line 8 passes `mid` as the second argument, not `mid + 1`.

### Question 95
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

### Question 96
**Topic:** Sorting: quick sort partitioning

Each array below was partitioned once using quick sort. The pivot ended up in its final position.
Which values could have been the pivot? If no value could have been the pivot, write NOT POSSIBLE.

(a) `[3, 1, 2, 4, 7, 5, 9, 8]`
(b) `[1, 2, 6, 5, 3, 7, 9, 8]`
(c) `[4, 2, 1, 8, 6, 5, 9, 7]`

### Question 97
**Topic:** Sorting: quick sort concepts

Mark all the statements that are true.

- [ ] Quick sort performs O(n²) operations when the pivot is always the smallest or largest value of the part being sorted.
- [ ] Always picking the first element as the pivot gives O(n²) behavior on an already sorted array.
- [ ] Choosing the median of the first, middle and last elements makes a bad split less likely.
- [ ] Merge sort performs O(n²) operations in the worst case.
- [ ] After partitioning, the pivot is in its final sorted position.
- [ ] Quick sort needs a merge step after the two recursive calls.

### Question 98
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

### Question 99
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

## Section J: Graphs

Questions 100, 101, 102 and 112 use the undirected graph **G1**, given by its edges:

```
A-B   A-C   B-D   C-D   C-E   D-F   E-F   F-G
```

### Question 100
**Topic:** Graphs: representations

(a) Write the adjacency list of G1, with the neighbors in alphabetical order.
(b) Write its adjacency matrix. What are its dimensions, and how many entries are 1?
(c) What is the degree of `D`? What is the sum of all the degrees, and how is it related to the number of edges?

### Question 101
**Topic:** Graphs: BFS and DFS traversals

(a) Give the BFS and DFS traversals of G1 starting at `A`.
(b) Give the BFS and DFS traversals of G1 starting at `G`.

### Question 102
**Topic:** Graphs: shortest paths in unweighted graphs

Run the BFS that records parents, starting at `A` in G1.

(a) Give the parent of every node.
(b) Reconstruct the shortest path from `A` to `G`. What is its length? Is it the only shortest path?

### Question 103
**Topic:** Graphs: directed graphs

A directed graph has the edges:

```
A->B   B->C   C->A   C->D   D->E   E->D   F->E
```

(a) Write its adjacency list. What is the in-degree of `D`? The out-degree of `C`?
(b) Which nodes can be reached from `A`? Is there a path from `D` to `A`?
(c) Give the BFS traversal starting at `A` and the BFS traversal starting at `F`.
(d) How many entries of the adjacency matrix are 1? Is the matrix symmetric?

### Question 104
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

### Question 105
**Topic:** Graphs: comparing representations

A graph has `n` nodes and `m` edges. Mark all the statements that are true.

- [ ] An adjacency matrix uses Θ(n²) memory, no matter how many edges there are.
- [ ] With an adjacency matrix, checking whether the edge `(u, v)` exists takes O(1) time.
- [ ] With adjacency lists, listing all the neighbors of `u` takes O(deg(u)) time.
- [ ] An edge list is the best choice for quickly finding all the neighbors of a node.
- [ ] The adjacency matrix of an undirected graph is symmetric.
- [ ] BFS takes O(n + m) time with adjacency lists and O(n²) time with an adjacency matrix.

### Question 106
**Topic:** Graphs: trees

(a) Is the undirected graph with nodes `1` to `6` and edges `1-2, 1-3, 3-4, 3-5, 5-6` a tree?
(b) Is the undirected graph with nodes `1` to `6` and edges `1-2, 2-3, 3-1, 4-5, 5-6` a tree?
It also has 5 edges, so explain what is different.
(c) Describe an algorithm that decides whether an undirected graph is a tree.

### Question 107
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

### Question 108
**Topic:** Graphs: shortest paths in weighted graphs

An undirected weighted graph has the edges (with weights):

```
A-B 4   A-C 1   B-C 2   B-D 5   C-D 8   D-E 3   C-E 12
```

(a) What is the shortest path from `A` to `E`, and what is its total weight?
(b) What path would a BFS (fewest edges) find from `A` to `E`? What is its weight?
(c) Why can BFS not be used to find shortest paths in weighted graphs?

### Question 109
**Topic:** Graphs: the traveling salesperson problem

Four cities have the distances below. Every pair of cities is connected.

```
A-B 2   A-C 9   A-D 10   B-C 6   B-D 4   C-D 3
```

(a) List all the different tours that start and end at `A` and visit every city exactly once (count a tour and its reverse as the same tour). Give the length of each.
(b) What is the shortest tour?
(c) How many different tours are there for 10 cities? Why is checking all of them impractical for large numbers of cities?

### Question 110
**Topic:** Graphs: BFS and DFS concepts

Mark all the statements that are true.

- [ ] BFS uses a queue.
- [ ] DFS can be implemented with recursion or with an explicit stack.
- [ ] A BFS that starts at `s` visits every node of the graph, even when the graph is disconnected.
- [ ] BFS visits nodes in non-decreasing order of their distance (number of edges) from the start node.
- [ ] DFS finds shortest paths in unweighted graphs.
- [ ] With adjacency lists, both BFS and DFS take O(n + m) time.

### Question 111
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

### Question 112
**Topic:** Graphs: valid BFS orders

Assume that the neighbors of each node may be stored in **any** order. Mark all the sequences that are valid BFS traversals of G1 starting at `A`.

- [ ] `A, C, B, D, E, F, G`
- [ ] `A, B, C, E, D, F, G`
- [ ] `A, B, D, C, E, F, G`
- [ ] `A, C, B, E, D, F, G`
- [ ] `A, B, C, D, E, G, F`

---

## Section K: Trees: Terminology, Traversals, Recursive Algorithms

Questions 113, 114, 118, 119, 120 and 121 use the binary tree **T1**:

```
             A
           /   \
          B     C
         / \     \
        D   E     F
           / \   /
          G   H I
```

### Question 113
**Topic:** Trees: terminology

For tree T1:

(a) Which node is the root? Which nodes are leaves? Which nodes are internal nodes?
(b) Who is the parent of `I`? Who are the siblings of `D`?
(c) List the ancestors of `H` and the descendants of `C`.
(d) What is the level of `G`? What is the height of node `B`? What is the height of the tree?
(e) How many edges does the tree have? How many subtrees does it have?

### Question 114
**Topic:** Trees: traversals

Write the preorder, inorder, postorder and level-order traversals of tree T1.

### Question 115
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

### Question 116
**Topic:** Trees: counting nodes and levels

(a) What is the largest number of nodes at level 4 of a binary tree (the root is at level 0)?
(b) What is the largest number of nodes in a binary tree with 5 levels?
(c) What is the smallest number of levels a binary tree with 100 nodes can have? The largest?
(d) What is the height of a complete binary tree with 50 nodes?

### Question 117
**Topic:** Trees: reconstruction from traversals

A binary tree has the following traversals:

```
preorder:  M, F, C, A, H, K, T, P, W
inorder:   A, C, F, H, K, M, P, T, W
```

(a) Draw the tree. (b) Write its postorder traversal.
(c) Can a binary tree always be reconstructed from its preorder and postorder traversals alone?
Give an example to support your answer.

### Question 118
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

### Question 119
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

### Question 120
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

### Question 121
**Topic:** Trees: reading recursive code

```java
int bar(Node n, int depth) {
    if (n == null) return 0;
    return depth + bar(n.left, depth + 1) + bar(n.right, depth + 1);
}
```

What does `bar(root, 0)` return for tree T1? Describe in one sentence what `bar` computes.

### Question 122
**Topic:** Trees: writing recursive methods

Write a recursive method `int countOneChild(Node n)` that returns the number of nodes in the tree
that have exactly one child. What does it return for tree T1?

### Question 123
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

### Question 124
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

## Section L: Binary Search Trees

Questions 125 through 128 and 131 through 136 use the binary search tree **B1**:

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

### Question 125
**Topic:** BST: insertion

Insert the values `42, 62, 5, 95` into B1 in that order. Draw the resulting tree.

### Question 126
**Topic:** BST: removal

For each value, state whether its node is a leaf, has one child, or has two children. Then draw the tree
after removing it. **Start each removal from the original tree B1.**

(a) remove 10 &nbsp; (b) remove 60 &nbsp; (c) remove 30 (predecessor rule) &nbsp; (d) remove 30 (successor rule)
&nbsp; (e) remove 50 (predecessor rule) &nbsp; (f) remove 80

### Question 127
**Topic:** BST: searching

List the values that are compared with the target when searching B1 for (a) 35 and (b) 67. What is the result of each search?

### Question 128
**Topic:** BST: traversals and shape

(a) Write the preorder traversal of B1.
(b) If the values are inserted into an empty BST in the order of the preorder traversal, what tree results?
(c) If they are inserted in the order of the inorder traversal, what tree results? What is its height?

### Question 129
**Topic:** BST: insertion order and shape

Inserting `40, 20, 60, 10, 30, 50, 70` into an empty BST produces a perfectly balanced tree.
Mark all the insertion orders that produce **exactly the same tree**.

- [ ] `40, 60, 20, 70, 50, 30, 10`
- [ ] `20, 40, 60, 10, 30, 50, 70`
- [ ] `40, 20, 10, 30, 60, 50, 70`
- [ ] `40, 10, 20, 30, 60, 50, 70`
- [ ] `40, 60, 50, 70, 20, 30, 10`

What rule must every order that produces the same tree follow?

### Question 130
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

### Question 131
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

### Question 132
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

### Question 133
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

### Question 134
**Topic:** BST: ceiling and floor

The **ceiling** of `x` is the smallest value in the tree that is greater than or equal to `x`.
The **floor** of `x` is the largest value in the tree that is less than or equal to `x`.

(a) List the nodes visited, in order, when finding the ceiling of 47 in B1. What is the result?
(b) List the nodes visited, in order, when finding the floor of 62 in B1. What is the result?
(c) Write an iterative method `Integer floor(Node root, int x)` that visits at most one node per level and returns `null` if no such value exists.

### Question 135
**Topic:** BST: k-th smallest

(a) What is the 5th smallest value in B1?
(b) Describe an algorithm that finds the k-th smallest value in a BST. What is its running time?
(c) If each node also stored the size of its subtree, how could you find the k-th smallest value in O(H) time?

### Question 136
**Topic:** BST: performance

Mark all the statements that are true for an ordinary (not self-balancing) BST with N nodes and height H.

- [ ] `find` takes O(H) time.
- [ ] H can be as large as N - 1.
- [ ] Inserting values in increasing order produces a tree of height N - 1.
- [ ] Removing a node with two children takes O(1) time.
- [ ] An inorder traversal visits the values in sorted order.
- [ ] An inorder traversal takes O(log N) time.

### Question 137
**Topic:** BST: string keys

Insert the strings below, in this order, into an empty BST that uses alphabetical order.
Draw the tree and state its height.

```
"mango", "kiwi", "pear", "apple", "lime", "plum", "fig", "orange"
```

### Question 138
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

### Question 139
**Topic:** BST: generics

The class is declared as `class BST<T extends Comparable<T>>`. Mark all the statements that are true.

- [ ] The type used for `T` must implement the `Comparable<T>` interface.
- [ ] The type used for `T` must be a subclass of `BST`.
- [ ] Inside `BST`, the code may call `data.compareTo(other)` on values of type `T`.
- [ ] `BST<Object> tree = new BST<>();` compiles.
- [ ] `BST<String>` and `BST<Integer>` both compile.

---

## Section M: Balanced BSTs: AVL Trees

### Question 140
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

### Question 141
**Topic:** AVL: insertion with rotations

Insert `10, 20, 30, 40, 50, 25` in this order into an empty AVL tree. Every time a rotation happens, name it
(LL, RR, LR or RL) and the node where it is applied. Draw the final tree.

### Question 142
**Topic:** AVL: insertion with rotations

The values `1, 2, 3, 4, 5, 6, 7` are inserted in increasing order into an empty AVL tree.
How many rotations are performed, and of which type? Draw the final tree.
How would the result differ for an ordinary BST?

### Question 143
**Topic:** AVL: double rotations

The values `30, 10, 20` are inserted into an empty AVL tree.

(a) Which node becomes unbalanced, and what is its balance factor?
(b) Which rotation restores the balance? Draw the result.
(c) What would the tree look like if an LL rotation were applied instead? Is that tree balanced?

### Question 144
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

### Question 145
**Topic:** AVL: concepts

Mark all the statements that are true.

- [ ] `find`, `add` and `remove` in an AVL tree are O(log N) in the worst case.
- [ ] Every AVL tree is a complete binary tree.
- [ ] Every complete binary search tree satisfies the AVL property.
- [ ] Storing the height in each node makes computing a balance factor an O(1) operation.
- [ ] An imbalance with balance factor -2 at `A` and -1 at `A.left` is fixed with an RR rotation.
- [ ] After an insertion, the heights only need to be updated along the path from the new node up to the root.

### Question 146
**Topic:** AVL: minimum size (challenge)

What is the smallest number of nodes an AVL tree of height 3 can have? Draw such a tree with valid BST values.
How many nodes does the smallest AVL tree of height 4 have?

### Question 147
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

### Question 148
**Topic:** AVL: building without rotations

Give an order for inserting `1, 2, 3, 4, 5, 6, 7` into an empty AVL tree so that no rotation is ever needed.
What property must the order have?

---

## Section N: Priority Queues and Binary Heaps

### Question 149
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

### Question 150
**Topic:** Heaps: properties

Mark all the statements that are true for binary heaps with **distinct** values (0-indexed arrays).

- [ ] The root of a max-heap holds the largest value.
- [ ] The parent of the element at index `i` is at index `(i - 1) / 2`.
- [ ] The inorder traversal of a min-heap is sorted.
- [ ] A heap is always a complete binary tree.
- [ ] The smallest value in a max-heap is always in a leaf.
- [ ] The second largest value in a max-heap is at index 1 or index 2.
- [ ] The level-order traversal of a max-heap is sorted from largest to smallest.

### Question 151
**Topic:** Heaps: recognizing heaps

For each array, decide whether it represents a max-heap, a min-heap, both, or neither.

(a) `[95, 60, 78, 40, 55, 70, 12, 10, 35]`
(b) `[3, 9, 5, 14, 10, 6, 8, 17, 15, 13]`
(c) `[50, 30, 40, 35, 10, 20, 5]`
(d) `[10, 20, 15, 25, 30, 12, 40]`
(e) `[7, 7, 7]`

### Question 152
**Topic:** Heaps: adding and removing

(a) Starting with an empty max-heap, add `25, 30, 45, 32, 11, 35, 50, 12` in this order. Show the array after all the additions.
(b) Then call `remove()` twice. Show the array after each removal.
(c) Repeat (a) for a min-heap.

### Question 153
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

### Question 154
**Topic:** Heaps: adding to a min-heap

Add 3 to the min-heap `[5, 10, 8, 20, 15, 12, 9]`. List the swaps that happen and show the final array.

### Question 155
**Topic:** Heaps: array representation

(a) A binary min-heap has 4 levels. What are the smallest and the largest number of values it can hold?
(b) A min-heap holds 18 values in a 0-indexed array. At which index is the smallest value? In which range of indexes can the largest value be?
(c) In a 0-indexed heap, what are the indexes of the parent and the children of the element at index 13?
What are they if the array is 1-indexed (the root at index 1)?

### Question 156
**Topic:** Heaps: heap sort

(a) Add `4, 10, 3, 5, 1` in this order to an empty max-heap. Show the array after each addition.
(b) Remove all the values one at a time. In what order do they come out? Show the array after each removal.
(c) What is the running time of sorting n values this way?

### Question 157
**Topic:** Heaps: problem solving

You need to keep track of the 3 largest values in a stream of numbers, using a **min-heap** that never holds more than 3 values.

(a) Describe what happens when each new number arrives.
(b) What does the heap contain after the stream `5, 1, 9, 3, 7, 8, 2`? What value is at the root, and what does it represent?
(c) Why is a min-heap, and not a max-heap, the right choice? What is the running time for a stream of n numbers?

### Question 158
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

### Question 159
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

## Section O: Hash Tables and Maps

### Question 160
**Topic:** Hash tables: separate chaining

The table has size `M = 7`, `hash(key) = key % 7`, and uses separate chaining (new pairs go at the end of a chain).
Insert the keys `15, 8, 22, 4, 29, 11, 36` in this order.

(a) Draw the table.
(b) Which insertions caused a collision? What is the load factor?
(c) How many key comparisons does `get(36)` make? `get(43)`?
(d) What is it about these keys that makes this table perform badly?

### Question 161
**Topic:** Hash tables: linear and quadratic probing

The table has size `M = 11` and `hash(key) = key % 11`. Insert the keys `14, 25, 3, 36, 19, 8, 47, 30` in this order using
(a) linear probing and (b) quadratic probing. For each key, list the locations checked. Draw both final tables.

(c) For the linear probing table, which locations does `get(30)` check? `get(58)`?
(d) Which method produced more collisions with these keys?

### Question 162
**Topic:** Hash tables: double hashing

The table has size `M = 7`, `hash(key) = key % 7`, and step `step(key) = 1 + key % 5`. Locations are tried in the order
`h, h + step, h + 2*step, ...` (all `% 7`). Insert `10, 17, 24, 31`. Where does each key go?
Why is double hashing better than linear probing for these keys?

### Question 163
**Topic:** Hash tables: removal with tombstones

The table has size `M = 7`, `hash(key) = key % 7`, and uses linear probing. `remove` leaves a `DELETED` marker.

(a) Insert `5, 12, 19, 6` in this order. Draw the table.
(b) Run `remove(12)`. Draw the table.
(c) Which locations does `get(6)` check, and what is the result? What would happen if `remove` had set the location to `null`?
(d) Which locations does `get(26)` check? Why does the search stop where it does?
(e) Where does `put(26, ...)` store the new pair?

### Question 164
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

### Question 165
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

### Question 166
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

### Question 167
**Topic:** Hash functions: String.hashCode

`String.hashCode()` computes `s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]` (`'A'` = 65, `'B'` = 66, `'C'` = 67, `'b'` = 98).

(a) Compute `"Ab".hashCode()` and `"BC".hashCode()`.
(b) At which index do they land in a table of size 16 that uses `hashCode % 16`?
(c) Do `"AbBC"` and `"BCAb"` have the same hash code? How many strings of length 8 that are made of the blocks `"Ab"` and `"BC"` share the same hash code?
(d) Does this break the `hashCode`/`equals` contract? Why could it be a problem for a web server?

### Question 168
**Topic:** Hash functions: patterns in keys

The `Integer` keys `100, 200, 300, ..., 1500` are stored in a table that uses `hash(key) = key % M`.

(a) Where do the keys go when `M = 100`?
(b) Where do they go when `M = 101`?
(c) Why are prime table sizes often recommended?

### Question 169
**Topic:** Hash functions: negative hash codes

`h` is an `int` hash code that may be negative (including `Integer.MIN_VALUE`), and `M` is a positive table size.
Mark all the expressions that always produce an index in the range `0 ... M-1`.

- [ ] `h % M`
- [ ] `Math.abs(h) % M`
- [ ] `Math.floorMod(h, M)`
- [ ] `(h & 0x7fffffff) % M`
- [ ] `Math.abs(h % M)`

### Question 170
**Topic:** Hash tables: rehashing in Java's HashMap

A `HashMap` starts with capacity 16 and load factor 0.75. It doubles its capacity whenever the number of entries exceeds `capacity * 0.75`.

(a) Which insertion triggers the first resize?
(b) What is the capacity after 100 distinct keys have been inserted? How many resizes have happened?
(c) Each resize is O(N). Why do we still say that `put` takes O(1) time?

### Question 171
**Topic:** Hash tables: collision resolution concepts

Mark all the statements that are true.

- [ ] With separate chaining, the load factor can be larger than 1.
- [ ] With linear probing, the load factor must stay below 1.
- [ ] With quadratic probing, a prime table size and a load factor of at most 0.5 guarantee that an empty location is found.
- [ ] With linear probing, `remove` can simply set the location to `null`.
- [ ] Primary clustering is a problem for separate chaining.
- [ ] Double hashing avoids both primary and secondary clustering.

### Question 172
**Topic:** Hash tables: quadratic probing

The table has size `M = 8`, `hash(key) = key % 8`, and uses quadratic probing. Insert `0, 8, 16, 24`.
Where does each key go? What happens with 24, even though the table has empty locations?
What is the load factor when this happens? How would choosing `M` differently help?

### Question 173
**Topic:** Maps: choosing a map

Would you use a `HashMap`, a `LinkedHashMap`, or a `TreeMap` for each task? Explain briefly.

(a) count how many times each word appears in a book
(b) print all students sorted by last name
(c) remember the order in which users first logged in, without duplicates
(d) find the first appointment scheduled at or after 2pm
(e) a cache that throws away the least recently used entry when it is full

### Question 174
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

### Question 175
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

### Question 176
**Topic:** Maps: counting with a HashMap

What does this code print?

```java
String[] words = {"to", "be", "or", "not", "to", "be"};
Map<String, Integer> c = new HashMap<>();
for (String w : words)
    c.put(w, c.getOrDefault(w, 0) + 1);
System.out.println(c.get("to") + " " + c.get("or") + " " + c.get("is") + " " + c.size());
```

### Question 177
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

### Question 178
**Topic:** Hash tables: performance

Mark all the statements that are true.

- [ ] The average running time of `get` in a hash table with a good hash function and a bounded load factor is O(1).
- [ ] The worst-case running time of `get` in a hash table is O(1).
- [ ] Java's `HashMap` turns long chains into balanced trees, which makes the worst case of `get` O(log N).
- [ ] Rehashing a table with N entries is an O(N) operation.
- [ ] A `TreeMap` guarantees O(log N) `get`, `put` and `remove`.
- [ ] A hash table can efficiently find all keys between two values.

### Question 179
**Topic:** Hash tables: when rehashing happens

The table uses separate chaining, starts with size `M = 5`, and uses `hash(key) = key % M`. **Before** each insertion,
if the insertion would make the load factor greater than 0.75, the table first grows to size `2M + 1`
and the existing keys are re-inserted (visiting the old table from index 0 up).

(a) Insert `6, 11, 16`. Draw the table.
(b) Does inserting 3 cause a rehash? If so, what is the new size? Draw the table after inserting 3, and then after inserting 21.
(c) How many key comparisons does `get(16)` make before the rehash? After?

---
---

# Answer Key

## Section A

**1.** (a) 100, 80, 24 and 48 bytes. (b) `a[7]` is at 2000 + 7 × 4 = **2028**. The last element, `a[24]`, is at **2096**.
(c) 6000 + 3 × 8 = **6024**. No: the array stores only references, so creating the `Point` object does not change where the slot `pts[3]` is.

**2.** Stack: (a) `count`, (b) `p`, (e) `nums`. Heap: (c) the `Point` object, (d) its `x` field, (f) `nums[2]`, (g) `pts[0]`, and (h) the second `Point` object.
(Array elements are part of the array object, so they are on the heap.)

**3.** `3 12 12`. There are 2 objects. After the last assignment, `a` refers to the second circle (radius 3), and `b` and `c` refer to the first circle (radius 12).

**4.**
```
false
false
true
true
8
```
`p1` and `p3` refer to the same object, which is now (3, 8), so `p1.equals(p2)` is false. 3 `Point` objects are created (including the one in the 4th `println`).

**5.** (a) `4 40 2`. (b) `main`: `args`, `n`, `data`. `change`: `k`, `arr`. (c) Nothing refers to it any more, so the garbage collector eventually reclaims it.
(`arr` received a copy of the reference in `data`, so `arr[0] = k` changes the original array, but reassigning `arr` does not affect `data`.)

**6.**
```
1 2
2 1
```
`swap` exchanges only its own copies of the references, which disappear when it returns. `swapX` follows the references and changes the objects themselves.

**7.** (a) `main`, `a`, `b(1)`, `b(2)`, `b(3)` (bottom to top). (b) 5 (also later: `main`, `a`, `c`, `b(2)`, `b(3)`).
(c) 8: `main`, `a`, `b(1)`, `b(2)`, `b(3)`, `c`, `b(2)`, `b(3)`.

**8.** 6: `s`, `ignoreY`, `count`, `vowels`, `i` and `ch`. The references are `s` and `vowels`. The `String` object `"aeiou"` is on the heap.

**9.** (a) 4. (b) `cs[0]` → radius 4, `cs[1]` → null, `cs[2]` → radius 3, `cs[3]` → radius 4, `cs[4]` → radius 2, `cs[5]` → null.
(c) 3 objects (radius 2, 3 and 4). The circle with radius 1 is garbage. (d) 6000 + 4 × 8 = **6032**.

**10.** True: the 1st, 2nd, 4th and 6th statements.

## Section B

**11.** (a) Take 1: about 1,000. Take 2: about 500. Take 3: about 10. (b) About 1,000,000, about 500,000, and about 20.
(c) Take 1 and Take 2 are O(N). Take 3 is O(log N).

**12.** (a) O(n) (b) O(n²) (c) O(log n) (d) O(n²) (about n²/2 steps) (e) O(1) (f) O(n log n) (g) O(n).

**13.** (a) Find the smallest, find the largest, find the median, and remove the largest (`size--`).
Removing the smallest requires shifting, inserting requires shifting, and searching is O(log n) with binary search.
(b) Find the smallest (`head`), find the largest (`tail`), and remove the smallest. Removing the largest needs the node before the tail (O(n)), and the median needs a traversal.

**14.** (a) About 8 seconds. (b) About 32 seconds. (c) About 2.2 seconds (log₂ grows from about 20 to about 22). (d) 2 seconds.

**15.**

| operation | array | singly linked list |
|---|---|---|
| access index `i` | O(1) | O(N) |
| search, unsorted | O(N) | O(N) |
| search, sorted | O(log N) | O(N) |
| add at the end | O(1) amortized (O(N) when it resizes) | O(1) |
| add at the front | O(N) | O(1) |
| remove from the end | O(1) | O(N) |

**16.** Getting to the middle node requires walking through the list, which is O(N), not O(1). Even when each step walks only from the
current position, the walks add up to about N/2 + N/4 + ... ≈ N node visits. So the best is O(N), the same as a linear search.

## Section C

**17.** The list is `n -> [X] -> [B] -> [C] -> [D] -> null`, with `head` at B and `tail` at D. A is no longer reachable.

**18.** (a) `[1] -> [2] -> [3] -> [4] -> null`, with `tail` at 4. It removes the last node. It is O(N), because it walks to the node before the tail.
(b) `head == tail` and `cur.next` is `null`, which is not equal to `tail`, so `cur` becomes `null`. The next loop test, `cur.next`, throws a `NullPointerException`.

**19.** **3** (the pairs 5 > 3, 8 > 6, 7 > 2). It counts the adjacent pairs in which a value is larger than the next one.

**20.** Yes, it prints everything. But it moves `head` itself, so afterwards `head` is `null` and the whole list is lost.
Fix: use a local reference: `Node current = head; while (current != null) { System.out.print(current.data + ", "); current = current.next; }`.

**21.** `n.next = head;` `head = n;` `if (tail == null) tail = n;`.
In the opposite order, `head = n` runs first, so `n.next = head` makes `n` point to itself and the rest of the list is lost.

**22.** (a) When the only node is removed, `head` becomes `null`, but `tail` still refers to the removed node. Add `if (head == null) tail = null;` after `head = head.next;`.
(b) For example: `addLast(1)`, `removeFirst()`, `addLast(2)`. `addLast` sees that `tail` is not null, so it attaches 2 to the removed node and never sets `head`.
The list looks empty (`head == null`) even though `size` is 1.

**23.**
```java
public E get(int pos) {
    if (pos < 0 || pos >= size) throw new NoSuchElementException();
    Node<E> current = head;
    for (int i = 0; i < pos; i++)
        current = current.next;
    return current.data;
}
```
It is O(N) (O(pos), to be precise).

**24.** (a) 1 and -1. (b) If `it` is `null`, `equals(null)` is false for every node, so the method returns -1 without crashing.
If a node stores `null`, `current.data.equals(it)` throws a `NullPointerException` when the loop reaches it.
Fix: compare with `Objects.equals(current.data, it)`, which also lets the method find `null` values.

**25.**
```java
Node cur = null;
if (head != null && head.next != null) {
    cur = head;
    while (cur.next.next != null)
        cur = cur.next;
}
```
It is needed to remove the last node of a singly linked list: the node before the last one must have its `next` set to `null` (and become the new `tail`).

**26.** (a) 1673 + 549 = 2222: `2 -> 2 -> 2 -> 2`. (b) 99 + 1 = 100: `0 -> 0 -> 1`.
(c) Walk both lists at the same time and add the two digits and the carry. Store `sum % 10` in a new node and carry `sum / 10` to the next step.
When one list runs out, treat its digits as 0 (or continue with the other list and the carry). At the end, if the carry is 1, add one more node.

**27.** (a) `prev -> [Q] -> [P] -> null`, and `cur -> [R] -> [S] -> null`. `head` still refers to P (which now points to `null`), and `tail` still refers to S.
(b) `[S] -> [R] -> [Q] -> [P] -> null`, with `head` at S and `tail` at P. (c) O(N) time and O(1) extra memory (three references).

**28.** 30 and 30. It finds the middle node (for an even number of nodes, the first of the two middle nodes).

**29.** Floyd's algorithm: move `slow` one node at a time and `fast` two nodes at a time. If `fast` (or `fast.next`) reaches `null`, there is no loop.
If `slow == fast` at some point, there is a loop. Once both references are inside the loop, the distance between them shrinks by one at every step, so they must meet.

## Section D

**30.** (a) 32. The 3rd, 5th, 9th and 17th insertions trigger resizes (2 → 4 → 8 → 16 → 32). (b) 2 + 4 + 8 + 16 = **30** copies.
(c) Index 0: 4 times. Index 10: once (when the capacity grows from 16 to 32).

**31.** (a) 9 resizes (at the 4th, 7th, ..., 28th insertions), with 3 + 6 + ... + 27 = **135** copies.
(b) 4 resizes (3 → 6 → 12 → 24 → 48), with 3 + 6 + 12 + 24 = **45** copies.
(c) With doubling, the copies form a geometric series that adds up to less than 2n for n appends, so the cost per append is O(1) on average.
With a constant increment k, there are about n/k resizes, and they copy about n²/(2k) elements in total, which is O(n) per append.

**32.** Only the 1st header. The 2nd reads `words[size]`, which is outside the array when it is full. The 3rd copies in the wrong direction and overwrites values.
The 4th never overwrites `words[pos]`, so the removed value stays in the list.

**33.** `[e, a, d, f] 4 2 false`. Shifts: `add(1, "d")` shifts 2, `remove(2)` shifts 1, and `add(0, "e")` shifts 3: **6** in total.

**34.** (a) The capacity is still 8 and the size is 2. (b) It shrinks the capacity to the size (2). (c) `clear()` sets every used slot to `null`,
so that the removed objects are no longer referenced and the garbage collector can reclaim them.

**35.** (a) `ArrayList`: O(N). `LinkedList`: O(N²), because each `get(i)` walks from the front of the list. (b) O(N) for both. (c) O(N²).

**36.**
```
true
false
false
true
```
List equality compares the elements in order, for any `List` implementations, and treats `null` elements as equal to `null`. `==` compares references.

## Section E

**37.** `null<-[A]<=>[B]<=>[D]->null`, with `head` at A and `tail` at D. C is no longer reachable.

**38.** The 1st and the 3rd orderings. In the 2nd, `p.next = n` runs first, so `n.next = p.next` makes `n` point to itself.
In the 4th, the last statement sets `n.next = p.next`, which is `n` itself by then.

**39.** `head = null; tail = null;` and `tail = tail.prev; tail.next = null;`.
In a singly linked list, the new tail is the node *before* the last one, and the only way to find it is to walk from `head` (O(N)).

**40.** (a) `addFirst`: `n.next = tail.next; tail.next = n;`. `addLast`: the same two statements, followed by `tail = n;`.
(b) After `addLast(D)`: `A -> B -> C -> D -> (A)`, with `tail` at D. After `addFirst(Z)`: `Z -> A -> B -> C -> D -> (Z)`, with `tail` at D.

**41.** C is removed and `head` moves to D: `==>[D]<=>[E]<=>[A]<=>[B]<==`, circular (B.next is D and D.prev is B).
Starting at `head` and visiting four nodes gives D, E, A, B (the next step returns to D).

**42.** (a) Check whether `tail.next == head` (for a non-empty list). (b) Walk from `head`. If you reach `null`, the list is not circular. If you come back to `head`, it is.
(c) The walk never reaches `null` and never comes back to `head`, so it never ends. Floyd's algorithm (Question 29) is needed.

**43.** `hellohellopinkbigcatfalse`. Another call to `a.next()` throws a `NoSuchElementException`.

**44.** `head`; `current != null`; `E d = current.data;`; `current = current.next;`; `d`; `new MyIterator()`.
Each iterator keeps its own position. A new one is needed so that every traversal starts at the beginning, and so that several traversals can happen independently (as in Question 43).

**45.** True: the 2nd, 3rd, 4th and 6th statements. (Generic types must be reference types, so `Node<int>` does not compile.
The two list classes have the same operations but very different performance, for example for `get(i)`.)

## Section F

**46.** `[4]` size 1; `[4, 9]` size 2; `[4, 9, 1]` size 3; `pop` returns **1**, size 2; `[4, 9, 6]` size 3; `peek` returns **6**;
`pop` returns **6**, size 2; `[4, 9, 12]` size 3; `[4, 9, 12, 3]` size 4 (full). `push(5)` finds the array full, so it creates a larger array
(capacity 8), copies the 4 elements, and stores 5 at index 4.

**47.** `[3]`, `[3, 8]`, `[3, 8, 1]`; `dequeue` returns **3**; `[8, 1, 4]`; `front` returns **8**; `TMP = 8`, `[1, 4]`; `[1, 4, 16]`;
`TMP = 1`; final queue (front to back): **`[1, 4, 16, 10]`**.

**48.** (a) Index 0: Z, 1: empty, 2: empty, 3: empty, 4: X, 5: Y.
(b) W goes to index (4 + 3) mod 6 = 1. Dequeuing X and Y moves `front` to 5 and then to 0. V goes to index 2 and U to index 3.
The final array is `[Z, W, V, U, _, _]`, with `front = 0`, `size = 4` and `back = 4`.

**49.** (a) The new array would be `[C, D, A, B, _, _, _, _]` with `front = 2`. The queue reads A, B and then empty slots: C and D are now *before* the front,
and the next `enqueue` (index 6) would put E in the wrong place.
(b) `[A, B, C, D, E, _, _, _]`, with `front = 0`, `size = 5` and `back = 5`.

**50.** (a) 1, 2, 5, 0. (b) `-4`. Use `((x % cap) + cap) % cap` (or `Math.floorMod(x, cap)`).
(c) The next element goes to (9 + 7) mod 12 = **4**. The last element in the queue is at (9 + 7 − 1) mod 12 = **3**.

**51.** (a) At the front, `push` and `pop` are both O(1). At the end, both are O(N), because they must walk the list (to the last node, or to the node before it).
(b) The front of the queue at `head` (dequeue = remove the first node) and the back at `tail` (enqueue = add after the tail): both are O(1).
With the opposite choice, `dequeue` must remove the last node, which needs the node before it, so it is O(N).

**52.**

| operation | array stack | linked stack | array queue | linked queue |
|---|---|---|---|---|
| add | O(1) amortized | O(1) | O(1) amortized | O(1) |
| remove | O(1) | O(1) | O(1) | O(1) |
| peek / front | O(1) | O(1) | O(1) | O(1) |

Adding to an array-based stack or queue is O(N) in the worst case, when the array is full and has to grow. With multiplicative growth, this happens rarely enough that the amortized cost is O(1).

**53.** (a) The calls return 1, 2 and 3. At the end, `in` holds `[4]` and `out` is empty.
(b) O(N), when all the elements must be moved from `in` to `out`. But each element is moved at most once, so n operations take O(n) time in total, which is O(1) per operation (amortized).

**54.** Dequeue every element and push it onto the stack (the stack holds 1, 2, 3, 4 with 4 on top). Then pop every element and enqueue it.
The queue becomes `4, 3, 2, 1`. The running time is O(N).

**55.** (a) `4 3 2 2` (the deque goes from `[1]` to `[2, 1]`, `[2, 1, 3]` and `[4, 2, 1, 3]`; `pop` removes 4 and `pollLast` removes 3, leaving `[2, 1]`).
(b) `addLast` / `offerLast` (or `offer`) to add, and `pollFirst` / `removeFirst` (or `poll`) to remove, with `peekFirst` (or `peek`) for the front.

**56.** (a) `poll()` returns `null`, and `remove()` throws a `NoSuchElementException`. (b) For a queue with a capacity limit that is full, `offer()` returns `false`
and `add()` throws an `IllegalStateException`. (c) `Stack` extends `Vector`: its methods are synchronized (slower), and it allows access by index,
which breaks the stack abstraction. `ArrayDeque` provides the stack operations without these problems.

**57.** True: the 1st, 2nd, 4th and 5th statements. (With the top at index 0, every `push` and `pop` shifts all the elements.
With only `head`, either `enqueue` or `dequeue` has to walk the whole list.)

## Section G

**58.** Stack after each character (bottom to top): `{` → `{` ; `[` → `{ [` ; `(` → `{ [ (` ; `)` → `{ [` ; `]` → `{` ;
`(` → `{ (` ; `}` → the algorithm pops `(`, which does not match `}`. **Invalid**: the error is detected at the 7th character, the final `}`.

**59.** Valid: `([]{})`, `{[()()]}`, and the empty string.
`([)]`: mismatched pop (`)` pops `[`). `((())`: the stack is not empty at the end. `)(`: pop from an empty stack.

**60.** Tokens from right to left: `4, 8, /, 2, 4, +, 3, *, -`.
`[4]` → `[4, 8]` → `/`: pop 8, pop 4, 8/4 = 2 → `[2]` → `[2, 2]` → `[2, 2, 4]` → `+`: 4 + 2 = 6 → `[2, 6]` →
`[2, 6, 3]` → `*`: 3 × 6 = 18 → `[2, 18]` → `-`: 18 − 2 = **16**. The largest stack size is **3**.
(Check: `(3 * (4 + 2)) - (8 / 4) = 16`.)

**61.** Prefix: `* - 7 2 + 3 * 4 5`. Postfix: `7 2 - 3 4 5 * + *`. Value: 5 × 23 = **115**.

**62.** (a) `1101` (b) `1000` (c) It prints the binary representation of `n`. The stack reverses the order of the remainders.

**63.** (a) `0 1 1 2 3 5` (b) `[8, 13]` (c) the Fibonacci numbers.

**64.** (a) Removed in the order 3, 6, 2, 7, 5, 1. **Child 4 wins.**
(b) `repeat K-1 times: queue.enqueue(queue.dequeue())`, then `queue.dequeue()` (this child is removed).

**65.** (a) `df` (b) the empty string. Use a stack: push every normal character and pop on `<`. A stack gives
the characters back in reverse, so the result is either reversed at the end or built with a structure that
allows access from both ends (a deque, or a `StringBuilder` used as a stack).

**66.** (a) `R` → `[5,4,3,2,1]`, `D` → `[4,3,2,1]`, `R` → `[1,2,3,4]`, `D` → `[2,3,4]`. Output `[2, 3, 4]`.
(b) `error` (the third `D` is applied to an empty list).
(c) A real reversal costs O(n) each time, so the whole program can take O(n · p) steps, about 10¹⁰ here. Instead, store the list in a
**deque** and keep a boolean "reversed" flag: `R` flips the flag in O(1), and `D` removes from the front (or from the back
if the flag is set) in O(1). At the end, print the list front to back or back to front, depending on the flag.

## Section H

**67.**

| call | a | b | x | val | returns |
|---|---|---|---|---|---|
| foo(6, 3) | 6 | 3 | 3 | 27 | 729 |
| foo(3, 3) | 3 | 3 | 1 | 3 | 27 |
| foo(1, 3) | 1 | 3 | 0 | 1 | 3 |
| foo(0, 3) | 0 | 3 | – | – | 1 |

4 calls. `foo(a, b)` computes b<sup>a</sup> (here 3⁶ = 729).

**68.** `bar(13, 4)` returns **52**. The calls are bar(13), bar(6), bar(3), bar(1), bar(0): **5 calls**, returning 0, 4, 12, 24, 52 from the deepest call up.
`bar(a, b)` computes `a * b` using only addition and halving.

**69.** (a) 6 calls (a = 5, 4, 3, 2, 1, 0). (b) `power(1024, 2)`: 1025 calls. `foo(1024, 2)`: 12 calls
(a = 1024, 512, 256, 128, 64, 32, 16, 8, 4, 2, 1, 0). (c) `power`: O(a). `foo`: O(log a).

**70.** The first and the fourth options. The second never counts anything, and the third never makes the string shorter,
so it recurses forever (`StackOverflowError`).

**71.** (a) `""` has length 0, so the base case is skipped. Then `last = -1` and `str.charAt(-1)` throws a
`StringIndexOutOfBoundsException`. Fix: use `str.length() == 0` as the base case and return `str`.
(b) A string that is not `null` can never become `null` in a recursive call, so checking it in every call wastes time.
The wrapper performs the check once and then calls the recursive method.

**72.** (a) 9 (b) -3 (c) 4 frames. The 4th call (on node 7) is the base case `n.next == null`.
(d) The largest value in the list (it returns 0 for an empty list).

**73.** `print(5)`: `5 3 1 1 3 5`. `print(4)`: `4 2 2 4`.

**74.** (a) The first is `000`, the last is `111`, and the fourth is `011`. (b) 1 + 2 + 4 + 8 = **15** calls.
(c) The first is `111` and the last is `000`.

**75.** (a) 2³ = **8**. (b) Version 1: 1 + 2 + 4 + 8 + 16 = **31** calls (16 sequences are generated and 8 are thrown away).
Version 2: 1 + 2 + 4 + 4 + 8 = **19** calls.

**76.** `perms(prefix + remaining.charAt(i), remaining.substring(0, i) + remaining.substring(i + 1))`.
Order: `cat, cta, act, atc, tca, tac`. For 5 distinct characters, 5! = **120** lines are printed.

**77.** The calls `(index, sum)`: `(0,0) → (1,3) → (2,11)` [11 > 10: false] `→ (2,3) → (3,8) → (4,10)` [sum == target: true].
It returns **true** after 6 calls. The subset found is **3 + 5 + 2**.

**78.** (a) The sum never reaches 10, so the recursion continues past the end of the array. `array[4]` throws an
`ArrayIndexOutOfBoundsException`. (b) The check `sum > target → false` is wrong: a later negative value could bring the sum
back down to the target. With negative values, the search can stop only at the end of the array (or when the sum equals the target).

**79.** (a) **15** calls. (b) `fib(2)` is computed **3** times, and `fib(1)` is called **5** times. (c) **O(n)**.

**80.** `fib(2)` calls `fib(1)` (which returns 1) and `fib(0)`. `fib(0)` is not a base case, so it calls `fib(-1)` and
`fib(-2)`, and so on, without ever reaching a base case: the result is a `StackOverflowError`. Fix: `if (n <= 1) return n;`.

**81.** `sum(a, i)` calls itself with the same `i`, so it never gets closer to the base case. The result is a `StackOverflowError`.
Fix: `return a[i] + sum(a, i + 1);`. After the fix there are **n + 1** frames at the deepest point (i = 0 ... n).

**82.** True: the 1st, 3rd, 5th and 6th statements. (Recursion adds the overhead of method calls, so it is often a bit *slower*,
and a recursive method can have several base cases.)

## Section I

**83.** (a) `(0,9,4)`: a[4] = 16 < 23 → `(5,9,7)`: a[7] = 56 > 23 → `(5,6,5)`: a[5] = 23 → returns **5**.
(b) `(0,9,4)`: 16 < 60 → `(5,9,7)`: 56 < 60 → `(8,9,8)`: 72 > 60 → `(8,7)`: left > right → returns **-1**.

**84.** (a) 10 for 1,000 elements, and 20 for 1,000,000 elements (⌊log₂ n⌋ + 1). (b) 1,000 and 1,000,000.
(c) The array must be sorted.

**85.** (a) **-1**. The `equals` inherited from `Object` compares references, and the argument is a different object.
(b) **3**. (c) If `p` were `null`, `p.equals(...)` would throw a `NullPointerException`. Calling `equals` on `p`
(which is known not to be null) works even when some array locations are `null`, because `p.equals(null)` simply returns false.

**86.** After the 1st iteration: `[1, 4, 2, 5, 3, 8]` (4 swaps). After the 2nd iteration: `[1, 2, 4, 3, 5, 8]`.

**87.** `[5, 10, 14, 37, 13, 29]` → `[5, 10, 14, 37, 13, 29]` (no swap) → `[5, 10, 13, 37, 14, 29]` →
`[5, 10, 13, 14, 37, 29]` → `[5, 10, 13, 14, 29, 37]`. **4** swaps.

**88.** `[3, 7, 9, 1, 6]` → `[3, 7, 9, 1, 6]` → `[1, 3, 7, 9, 6]` → `[1, 3, 6, 7, 9]`. Shifts: 1 + 0 + 3 + 2 = **6**.

**89.** (a) selection sort (b) bubble sort (c) insertion sort (inserting 8 after 4 changes nothing).

**90.** Only **insertion sort** is O(n) (its inner loop stops immediately). The bubble sort in the slides has no early
exit, so it is still O(n²). Selection sort is O(n²). Merge sort and quick sort are O(n log n).

**91.** (a) **9** comparisons (the right part runs out after 9; then 10 is copied without a comparison).
(b) **3** comparisons. (c) **m + k − 1**.

**92.** (a) `[3, 27, 38, 43, 9, 82, 10]` (b) `[3, 27, 38, 43, 9, 10, 82]` (c) **13** calls, **7** of them base cases.
(d) **6** (e) **4**.

**93.** (a) 16 (b) 15 (c) 5 (d) There are about log₂ n levels of recursion, and the merges on each level process n elements
in total. The splitting does not depend on the values, so the work is the same for every input.

**94.** (a) The last index used is `array.length`, which is out of bounds. The algorithm eventually accesses
`array[array.length]` and throws an `ArrayIndexOutOfBoundsException`. (b) For a part of size 2, `[i, i+1]`,
`mid = i`, so line 8 calls `mergeSortRec(array, i, i+1)` again on the same range. The recursion never ends: `StackOverflowError`.

**95.** (a) The pivot index is 3 (value 7). The result is `[5, 1, 2, 6, 4, 7, 9, 8]`, and the method returns **5**.
(b) The left part is indexes 0 to 4. The pivot index is 2 (value 2). The result is `[1, 2, 4, 6, 5, 7, 9, 8]`, and the method returns **1**.

**96.** (a) 4 (b) 1, 2 and 7 (c) NOT POSSIBLE.

**97.** True: the 1st, 2nd, 3rd and 5th statements.

**98.**

| algorithm | best | average | worst |
|---|---|---|---|
| bubble sort | O(n²) | O(n²) | O(n²) |
| selection sort | O(n²) | O(n²) | O(n²) |
| insertion sort | O(n) | O(n²) | O(n²) |
| merge sort | O(n log n) | O(n log n) | O(n log n) |
| quick sort | O(n log n) | O(n log n) | O(n²) |

**Merge sort** needs O(n) extra memory for the temporary array used by `merge`.

**99.**
```java
int tmp = a[start];
a[start] = a[minIdx];
a[minIdx] = tmp;
selSort(a, start + 1);
```

## Section J

**100.** (a) A: B, C. B: A, D. C: A, D, E. D: B, C, F. E: C, F. F: D, E, G. G: F.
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

**101.** (a) BFS: A B C D E F G. DFS: A B D C E F G. (b) BFS: G F D E B C A. DFS: G F D B A C E.

**102.** (a) parent[B] = A, parent[C] = A, parent[D] = B, parent[E] = C, parent[F] = D, parent[G] = F.
(b) A → B → D → F → G, of length 4. It is not the only one: A-C-D-F-G and A-C-E-F-G also have length 4.

**103.** (a) A: [B]. B: [C]. C: [A, D]. D: [E]. E: [D]. F: [E]. The in-degree of D is 2 and the out-degree of C is 2.
(b) From A: B, C, D, E (not F). No, there is no path from D to A (from D you can only reach E).
(c) From A: A B C D E. From F: F E D. (d) 7 entries are 1 (one per edge). The matrix is not symmetric.

**104.** (a) {0, 1, 2}, {3, 4, 9}, {5, 6, 7}, {8}.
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

**105.** True: the 1st, 2nd, 3rd, 5th and 6th statements.

**106.** (a) Yes: it is connected and has n − 1 = 5 edges (so it has no cycle). (b) No: it is not connected, and it has a cycle (1-2-3).
(c) Run BFS or DFS from any node. The graph is a tree if every node is visited (it is connected) and the number of edges is exactly n − 1.
(Alternatively: it is connected and no traversal reaches an already visited node other than through the edge it arrived on.)

**107.** (a) 10 nodes. The shortest path has length **6**: (0,0) → (0,1) → (0,2) → (1,2) → (2,2) → (2,3) → (3,3).
BFS finds it. (b) The even labels {0, 2, 4} are all adjacent to each other, and so are the odd labels {1, 3, 5}: **6 edges** and **2 components**.

**108.** (a) A → C → B → D → E, with weight 1 + 2 + 5 + 3 = **11**. (b) A → C → E (2 edges), with weight 13.
(c) BFS minimizes the number of edges, not the total weight. A path with more edges can be lighter.

**109.** (a) A-B-C-D-A: 2 + 6 + 3 + 10 = 21. A-B-D-C-A: 2 + 4 + 3 + 9 = 18. A-C-B-D-A: 9 + 6 + 4 + 10 = 29.
(b) **A-B-D-C-A**, with length 18. (c) (10 − 1)!/2 = 181,440. The number of tours grows factorially, so even fast
computers cannot check all of them for, say, 30 cities.

**110.** True: the 1st, 2nd, 4th and 6th statements.

**111.** A is not marked as visited before its neighbors are explored. `dfs(A)` calls `dfs(B)`, which sees that A is
"not visited" and calls `dfs(A)` again, and so on forever (`StackOverflowError`). Fix: mark `visited[v] = true` at the
start of `dfs(v)`, before the loop (or check at the start whether `v` is already visited and return).

**112.** The 1st and the 4th sequences. In the 2nd, B is dequeued before C, so D (B's neighbor) must be visited before E.
In the 3rd, D (distance 2) comes before C (distance 1). In the 5th, G (distance 4) comes before F (distance 3).

## Section K

**113.** (a) Root: A. Leaves: D, G, H, I. Internal nodes: A, B, C, E, F. (b) The parent of I is F. D's sibling is E.
(c) The ancestors of H are E, B, A. The descendants of C are F and I. (d) G is at level 3. The height of B is 2. The height of the tree is 3.
(e) 8 edges (n − 1), and 9 subtrees (one per node).

**114.** Preorder: A B D E G H C F I. Inorder: D B G E H A C I F. Postorder: D G H E B I F C A.
Level-order: A B C D E F G H I.

**115.** P: full yes, complete yes. Q: full no, complete no. R: full no (3 has one child), complete yes. S: full yes, complete no.

**116.** (a) 2⁴ = 16 (b) 2⁵ − 1 = 31 (c) At least ⌊log₂ 100⌋ + 1 = **7** levels, and at most **100** levels (a chain). (d) ⌊log₂ 50⌋ = **5**.

**117.** (a)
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

**118.**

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

**119.** (a) `[A]` (b) **3** (for example A, B, D). (c) The stack remembers the nodes whose left subtree is being explored,
so that the traversal can come back to them. The recursive version gets this for free from the method call stack.

**120.** The number of **leaves**. It returns **4** for T1.

**121.** **17** (0 + 1 + 1 + 2 + 2 + 2 + 3 + 3 + 3). It computes the sum of the depths of all the nodes.

**122.**
```java
int countOneChild(Node n) {
    if (n == null) return 0;
    int here = ((n.left == null) != (n.right == null)) ? 1 : 0;
    return here + countOneChild(n.left) + countOneChild(n.right);
}
```
It returns **2** for T1 (C and F).

**123.** (a) Q (b) `null` (X has no children) (c)
```java
int size(TreeNode n) {
    if (n == null) return 0;
    return 1 + size(n.firstChild) + size(n.nextSibling);
}
```

**124.** (a) `h1` returns 0 and `h2` returns 1. (b) `h1`. `h2` computes the number of levels (the number of nodes on the longest path from the root to a leaf).
(c) Both are O(n), because they visit every node.

## Section L

**125.**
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

**126.** (a) 10 is a leaf: 20's left child becomes null.
(b) 60 has one child: 70's left child becomes 65.
(c) 30 has two children. Its predecessor is 25, so 25 replaces 30 and 20's right child becomes null.
(d) With the successor rule, 35 replaces 30 and 40's left child becomes null.
(e) 50 has two children. Its predecessor is 45, so 45 becomes the root and 40's right child becomes null.
(f) 80 has one child: 70's right child becomes 90 (which still has 85 as its left child).

Preorder of each result: (a) 50 30 20 25 40 35 45 70 60 65 80 90 85; (b) 50 30 20 10 25 40 35 45 70 65 80 90 85;
(c) 50 25 20 10 40 35 45 70 60 65 80 90 85; (d) 50 35 20 10 25 40 45 70 60 65 80 90 85;
(e) 45 30 20 10 25 40 35 70 60 65 80 90 85; (f) 50 30 20 10 25 40 35 45 70 60 65 90 85.

**127.** (a) 50, 30, 40, 35: found. (b) 50, 70, 60, 65: then 65's right child is null, so the search reports not found.

**128.** (a) 50 30 20 10 25 40 35 45 70 60 65 80 90 85. (b) Exactly B1 again: every node is inserted after its parent.
(c) A chain of right children (10, 20, 25, ..., 90), which has height 13.

**129.** The 1st, 3rd and 5th orders. Rule: the root (40) must come first, and every value must be inserted after its parent
(20 before 10 and 30; 60 before 50 and 70).

**130.** (a) (ii) and (iv) are valid. (i) is not: 25 is in the left subtree of 20 but larger than 20. (iii) is not: 15 is in the right subtree of 20.
(b) (i) (or (iii)): every node is correctly ordered relative to its own children, but not relative to an ancestor.
(c) `true`; `false`; `isBST(n.left, min, n.data) && isBST(n.right, n.data, max)`.

**131.**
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

**132.** **8** (25, 30, 35, 40, 45, 50, 60, 65). It counts the values in the range `[lo, hi]`. When `n.data < lo`,
every value in the left subtree is smaller than `n.data`, and therefore also smaller than `lo`.

**133.** (a) The predecessor of 50 is 45 and its successor is 60. The successor of 45 is 50. The successor of 85 is 90. The predecessor of 60 is 50.
(b) 45 has no right child, so `current` is `null` and `current.left` throws a `NullPointerException`. `remove` only uses
this method for nodes with two children, so the node always has a right subtree.

**134.** (a) 50 (candidate 50, go left), 30 (smaller, go right), 40 (go right), 45 (go right, null): the result is **50**.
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

**135.** (a) **35** (10, 20, 25, 30, 35). (b) Do an inorder traversal with a counter, and stop when the counter reaches k.
This is O(k + H), which is O(N) in the worst case. (c) At each node, let L be the size of its left subtree.
If k ≤ L, go left. If k = L + 1, this node is the answer. Otherwise, go right looking for the (k − L − 1)-th smallest value.

**136.** True: the 1st, 2nd, 3rd and 5th statements. (Finding the predecessor or successor takes O(H). An inorder traversal takes O(N).)

**137.**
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

**138.** `new Node(data)`; `n.left = add(n.left, data)`; `n.right = add(n.right, data)`; `n`.
The new node must be attached to its parent. Returning the (possibly new) root of each subtree lets the caller
store it in `left` or `right`, and it also handles an empty tree (`root = add(root, data)`).

**139.** True: the 1st, 3rd and 5th statements.

## Section M

**140.** (a) Heights: 5:0, 10:1, 30:0, 20:2, 80:0, 70:1, 60:2, 40:3. Balance factors: 40: 0, 20: −1, 10: −1, 5: 0, 30: 0, 60: **+2**, 70: +1, 80: 0.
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

**141.** Inserting 30: **RR at 10** gives 20(10, 30). Inserting 50: **RR at 30** gives 20(10, 40(30, 50)).
Inserting 25 (as the left child of 30): node 20 has balance factor +2 and 40 has −1, so an **RL at 20** is needed.
```
        30
      /    \
    20      40
   /  \       \
  10  25       50
```

**142.** **4 RR rotations**, at 1 (when 3 is added), at 3 (when 5 is added), at 2 (when 6 is added), and at 5 (when 7 is added).
The final tree is 4(2(1, 3), 6(5, 7)), which is perfectly balanced. An ordinary BST would be a chain of height 6.

**143.** (a) 30, with balance factor −2 (its left child 10 has balance factor +1). (b) An **LR rotation**, which gives 20(10, 30).
(c) An LL rotation gives 10 with right child 30, which has left child 20. 10 now has balance factor +2, so the tree is still unbalanced.

**144.** (a)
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

**145.** True: the 1st, 3rd, 4th and 6th statements. (The case in the 5th statement needs an LL rotation.)

**146.** **7** nodes. One example (heights in edges):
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

**147.** (a) Heights: 2:0, 5:1, 15:0, 10:2, 40:0, 30:1, 20:3. Balance factors: 20: −1, 10: −1, 5: −1, 30: +1. All are in {−1, 0, 1}.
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

**148.** For example, `4, 2, 6, 1, 3, 5, 7`. Each value must be inserted after its parent in the perfectly balanced tree:
the median first, then the medians of each half, and so on.

## Section N

**149.**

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

**150.** True: the 1st, 2nd, 4th, 5th and 6th statements.

**151.** (a) max-heap (b) min-heap (c) neither (30 is smaller than its child 35, and the root 50 is not the minimum)
(d) neither (15 is larger than its child 12) (e) both.

**152.** (a) `[50, 32, 45, 25, 11, 30, 35, 12]` (b) `[45, 32, 35, 25, 11, 30, 12]`, then `[35, 32, 30, 25, 11, 12]`
(c) `[11, 12, 35, 25, 30, 45, 50, 32]`.

**153.** (a) `[90, 75, 80, 60, 70, 50, 65, 20, 40, 30, _, _]`, with 90 at index 0.
(b) 88 goes to index 10, then is swapped with 70 and then with 75: `[90, 88, 80, 60, 75, 50, 65, 20, 40, 30, 70]`.
(c) 30 moves to the root and is swapped with 80 and then with 65: `[80, 75, 65, 60, 70, 50, 30, 20, 40]`.

**154.** 3 goes to index 7. It is swapped with 20 (index 3), then with 10 (index 1), then with 5 (index 0).
The result is `[3, 5, 8, 10, 15, 12, 9, 20]`.

**155.** (a) At least 8 and at most 15. (b) The smallest value is at index 0. The largest value is in a leaf: indexes 9 to 17.
(c) 0-indexed: the parent is at 6 and the children are at 27 and 28. 1-indexed: the parent is at 6 and the children are at 26 and 27.

**156.** (a) `[4]` → `[10, 4]` → `[10, 4, 3]` → `[10, 5, 3, 4]` → `[10, 5, 3, 4, 1]`.
(b) They come out as 10, 5, 4, 3, 1, leaving `[5, 4, 3, 1]` → `[4, 1, 3]` → `[3, 1]` → `[1]` → `[]`.
Placing each removed value at the back of the array produces the array sorted in ascending order.
(c) O(n log n): n additions and n removals, each O(log n).

**157.** (a) Add the number. If the heap now holds 4 values, remove the minimum. (Equivalently: if the heap is full and
the new number is larger than the root, replace the root.) (b) {7, 8, 9}. The root is **7**, the 3rd largest value seen so far.
(c) The value that must be thrown away is the smallest of the current top 3, and a min-heap keeps exactly that value at the root.
The running time is O(n log k), which is O(n) for k = 3.

**158.** `4 4 1 4`

**159.** `2*i + 1 < size`; `2*i + 1`; `child + 1 < size && heap[child + 1] > heap[child]`; `break`; `child`.
If the method always used the left child, a larger right child could end up below a smaller parent.
For example, in `[1, 5, 9]`, swapping 1 with 5 gives `[5, 1, 9]`, where 9 is larger than its parent 5.

## Section O

**160.** (a) Index 1: 15 → 8 → 22 → 29 → 36. Index 4: 4 → 11. All the other indexes are empty.
(b) 8, 22, 29, 36 and 11 collided. The load factor is 7/7 = 1.0.
(c) `get(36)`: 5 comparisons. `get(43)`: 43 % 7 = 1, 5 comparisons, not found.
(d) Most of the keys have the same remainder modulo 7, so they all land in the same chain.

**161.** (a) Linear probing: 14→3; 25: 3, 4; 3: 3, 4, 5; 36: 3, 4, 5, 6; 19→8; 8: 8, 9; 47: 3, 4, 5, 6, 7; 30: 8, 9, 10.
Table: `[_, _, _, 14, 25, 3, 36, 47, 19, 8, 30]`.
(b) Quadratic probing: 14→3; 25: 3, 4; 3: 3, 4, 7; 36: 3, 4, 7, 1; 19→8; 8: 8, 9; 47: 3, 4, 7, 1, 8, 6;
30: 8, 9, 1, 6, 2. Table: `[_, 36, 30, 14, 25, _, 47, 3, 19, 8, _]`.
(c) `get(30)`: 8, 9, 10 (found). `get(58)`: 58 % 11 = 3, so it checks 3, 4, 5, 6, 7, 8, 9, 10, 0 and stops at the empty index 0: not found (9 locations).
(d) Linear probing: 13 collisions. Quadratic probing: 16 collisions. With these keys, quadratic probing had more.

**162.** 10 → 3. 17: step 3, tries 3, 6 → **6**. 24: step 5, tries 3, 1 → **1**. 31: step 2, tries 3, 5 → **5**.
All four keys have the same home index, but each follows its own probe sequence, so they do not pile up in one cluster.

**163.** (a) `[19, 6, _, _, _, 5, 12]` (5→5; 12: 5, 6; 19: 5, 6, 0; 6: 6, 0, 1).
(b) `[19, 6, _, _, _, 5, DELETED]`.
(c) `get(6)` checks 6 (DELETED, keep going), 0 (19), and 1 (6: found). With `null` at index 6, the search would stop
immediately and wrongly report that 6 is not in the table.
(d) It checks 5, 6, 0, 1, 2. It stops at index 2 because it has never been used: if 26 were in the table, `put` would have placed it there or earlier.
(e) At index 6, the first DELETED location the search passed (after checking that 26 is not already in the table).

**164.** (a) Index 4: (4, A) → (9, D) → (14, C). The size is 3.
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

**165.** (a) It follows the contract and is a good hash function. (b) It breaks the contract: two books with the same ISBN and different titles are equal but have different hash codes.
(c) It follows the contract but is terrible: every key collides, so every operation is O(N). (d) It breaks the contract
(equal books may have titles of different lengths), and it would have many collisions anyway. (e) It breaks the contract:
two distinct but equal `Book` objects almost always get different hash codes.

**166.** `true`, `null`, `null`, `1`. After `setY(7)`, the key object stored in the map is (3, 7), whose hash code (1061)
differs from the one used when it was stored (1058). `get(a)` searches the wrong place. `get(new Point(3, 4))` searches the right place, but
the key there is no longer equal to (3, 4). The pair is still in the map, so the size is 1. Instead: remove the pair, change the point,
and put it back. Better still, make key classes immutable.

**167.** (a) Both are 65 × 31 + 98 = 66 × 31 + 67 = **2113**. (b) Index 1. (c) Yes. All four strings `AbAb`, `AbBC`, `BCAb` and `BCBC`
have the hash code 2032706. Length 8 means 4 blocks, so there are 2⁴ = 16 such strings. (d) No. Unequal objects are allowed to have the same hash code.
But an attacker can generate thousands of colliding keys (hash flooding) and make the server's map operations slow.

**168.** (a) Every key goes to index 0. (b) 100k % 101 = 101 − k, so the keys go to indexes 100, 99, ..., 86, all different.
(c) Keys often follow patterns (multiples of 10, 100, and so on). A prime size shares no factors with those patterns, so the keys spread out.

**169.** `Math.floorMod(h, M)`, `(h & 0x7fffffff) % M` and `Math.abs(h % M)`. (`h % M` can be negative, and `Math.abs(Integer.MIN_VALUE)` is negative.)

**170.** (a) The 13th (12 = 16 × 0.75). (b) **256**, after 4 resizes (at the 13th, 25th, 49th and 97th insertions).
(c) The capacity doubles each time, so after a resize at size N, the next one happens only after about N more insertions.
Spread over those insertions, the cost is O(1) per `put` (amortized).

**171.** True: the 1st, 2nd, 3rd and 6th statements.

**172.** 0 → 0, 8 → 1, 16 → 4. For 24, the offsets i² mod 8 are only 0, 1 and 4, so it can only try indexes 0, 1 and 4,
which are all taken. The insertion fails even though 5 locations are empty. The load factor is 3/8 at that point.
A prime table size (with a load factor of at most 0.5) guarantees that an empty location is found.

**173.** (a) `HashMap` (b) `TreeMap` (c) `LinkedHashMap` (or `LinkedHashSet`) (d) `TreeMap` (`ceilingKey`)
(e) `LinkedHashMap` in access order, with `removeEldestEntry`.

**174.**
```
25
40
55
null
[10, 25]
10
```

**175.** (a) `[z, x, y, w]` (b) `[x, y, z, w]` (c) `[x, y, w]` (z is the least recently used key, so it is removed).

**176.** `2 1 null 4`

**177.**
```
null
1
5
null
1
```
`put` returns the previous value, or `null` if the key was new. This is misleading when the key was already in the map with the value `null`.

**178.** True: the 1st, 3rd, 4th and 5th statements.

**179.** (a) Index 1: 6 → 11 → 16 (load factor 3/5).
(b) Yes: 4/5 = 0.8 > 0.75, so the table grows to size **11** first. After inserting 3: index 0: 11; index 3: 3; index 5: 16; index 6: 6.
After inserting 21: also index 10: 21. (c) 3 comparisons before the rehash, 1 after it.
