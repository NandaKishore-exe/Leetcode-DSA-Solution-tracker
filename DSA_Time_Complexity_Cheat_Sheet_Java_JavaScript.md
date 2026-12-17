# DSA Time & Space Complexity Cheat Sheet
## Java + JavaScript | Quick reference for coding interviews

Use this as a lookup sheet while solving problems. Complexity assumes `n` elements unless stated otherwise. Average-case hash-table operations are usually **O(1)**; worst-case behavior can be **O(n)**.

---

## 1. Big-O quick reference

| Complexity | Name | Typical example |
|---|---|---|
| O(1) | Constant | Array access by index; stack push/pop |
| O(log n) | Logarithmic | Binary search; heap insert/remove |
| O(n) | Linear | Scan an array; linked-list search |
| O(n log n) | Linearithmic | Merge sort; heap sort; typical comparison sorting |
| O(n²) | Quadratic | Two nested loops over the same input; bubble sort |
| O(2ⁿ) | Exponential | Generating all subsets recursively |
| O(n!) | Factorial | Generating all permutations |

**Rules of thumb**
- Consecutive loops: add the costs, then keep the dominant term: `O(n) + O(n²) = O(n²)`.
- Nested loops: often multiply: `O(n) × O(n) = O(n²)`.
- Drop constants and lower-order terms: `O(3n + 10) = O(n)`.
- Space complexity includes extra memory used by the algorithm; clarify whether the input is counted.
- Recursive algorithms also use call-stack space.

## 2. Arrays / dynamic arrays

### Java

Use `int[]` for fixed-size primitive arrays. Use `ArrayList<Integer>` when the size must grow.

| Operation | Java `int[]` | Java `ArrayList` |
|---|---:|---:|
| Read/update by index | O(1) | O(1) |
| Search unsorted | O(n) | O(n) |
| Append | Not supported | Amortized O(1), occasional O(n) resize |
| Insert/remove at end | Not supported | Amortized O(1) append; remove-last O(1) |
| Insert/remove at beginning or middle | O(n) if shifting manually | O(n) |
| Get size | `.length` O(1) | `.size()` O(1) |
| Sort | `Arrays.sort()` O(n log n) for object/comparison sorting; primitive implementation details vary | `list.sort(...)` O(n log n) |
| Copy | `Arrays.copyOf()` O(n) | `new ArrayList<>(list)` O(n) |

Useful Java snippets:

```java
int[] a = {4, 2, 7};
int n = a.length;
Arrays.sort(a);                 // O(n log n)
int[] copy = Arrays.copyOf(a, a.length); // O(n)

List<Integer> list = new ArrayList<>();
list.add(10);                   // amortized O(1)
list.get(0);                    // O(1)
list.set(0, 20);                // O(1)
list.contains(20);             // O(n)
list.remove(list.size() - 1);  // O(1)
list.remove(0);                 // O(n), shifts elements
```

### JavaScript

A JavaScript `Array` is a dynamic array-like structure. Big-O below describes typical engine behavior, not a language-level guarantee.

| Method / operation | Typical time | Notes |
|---|---:|---|
| `arr[i]`, `arr[i] = x` | O(1) | Indexed access/update |
| `arr.length` | O(1) | Read length |
| `push(x)` | Amortized O(1) | Add at end |
| `pop()` | O(1) | Remove from end |
| `unshift(x)` | O(n) | Add at beginning; shifts items |
| `shift()` | O(n) | Remove from beginning |
| `splice(i, 0, x)` | O(n) | Insert; shifting may be needed |
| `splice(i, 1)` | O(n) | Remove; shifting may be needed |
| `slice()` / `slice(l, r)` | O(k) | Copies `k` elements |
| `concat()` | O(n + m) | Creates a new array |
| `indexOf()` / `includes()` | O(n) | Linear search |
| `find()` / `findIndex()` | O(n) | Worst case scans all |
| `map()` / `filter()` / `forEach()` | O(n) | Callback runs once per visited element |
| `reduce()` | O(n) | One pass, excluding callback's own cost |
| `reverse()` | O(n) | Mutates the array |
| `sort()` | Usually O(n log n) | Mutates; comparator matters |
| `flat(d)` | O(total output size) | Depends on nesting/output size |

```javascript
const a = [4, 2, 7];
a.push(9);                 // amortized O(1)
a.pop();                   // O(1)
a.unshift(1);              // O(n)
a.shift();                 // O(n)
a.splice(1, 0, 99);        // O(n)
a.slice(1, 3);             // O(k), creates a copy
a.includes(7);             // O(n)
a.sort((x, y) => x - y);   // usually O(n log n), numeric sort
```

**Important:** `sort()` without a comparator sorts values as strings. For numbers use `(a, b) => a - b`.

## 3. Strings

Strings are immutable in both Java and JavaScript. Creating a modified string generally creates a new string.

| Operation | Java | JavaScript |
|---|---:|---:|
| Read character at index | `charAt(i)` O(1) | `s[i]` / `s.charAt(i)` typically O(1) |
| Length | `length()` O(1) | `length` O(1) |
| Search substring/character | `indexOf()` O(n·m) worst-case general bound; implementation optimized | `indexOf()` O(n·m) worst-case general bound; implementation optimized |
| Compare strings | `equals()` O(n) worst case | `===` O(1) for primitive string identity/value checks in typical use; content comparison may depend on implementation |
| Extract substring | `substring()` O(k) in modern implementations | `slice()` / `substring()` O(k) |
| Concatenate repeatedly | Can become O(n²) | Can become O(n²) if repeatedly rebuilding |
| Build with mutable buffer | `StringBuilder.append()` amortized O(1), final `toString()` O(n) | Array `push()` amortized O(1), then `join()` O(total length) |

Java:
```java
String s = "hello";
char ch = s.charAt(1);
int len = s.length();
int idx = s.indexOf("ll");

StringBuilder sb = new StringBuilder();
sb.append("hello");
sb.append('!');
String result = sb.toString();
```

JavaScript:
```javascript
const s = "hello";
const ch = s[1];
const len = s.length;
const idx = s.indexOf("ll");

const parts = [];
parts.push("hello");
parts.push("!");
const result = parts.join("");
```

## 4. Linked lists

| Operation | Singly linked list | Doubly linked list |
|---|---:|---:|
| Access by index | O(n) | O(n) |
| Search by value | O(n) | O(n) |
| Insert at head | O(1) | O(1) |
| Remove at head | O(1) | O(1) |
| Insert at tail | O(n), or O(1) with tail pointer | O(1) with tail pointer |
| Remove at tail | O(n) without previous pointer | O(1) with tail pointer |
| Insert/remove when node is already known | O(1) with required predecessor/reference | O(1) |

Java `LinkedList` implements both `List` and `Deque`:
```java
LinkedList<Integer> list = new LinkedList<>();
list.addFirst(10);  // O(1)
list.addLast(20);   // O(1)
list.get(1);        // O(n)
list.removeFirst(); // O(1)
list.removeLast();  // O(1)
```
Avoid using `LinkedList.get(i)` inside a loop: repeated indexed access can make the whole loop O(n²).

JavaScript has no built-in linked-list class. Implement nodes and pointers yourself:
```javascript
class ListNode {
  constructor(value, next = null) {
    this.value = value;
    this.next = next;
  }
}
```

## 5. Stack (LIFO)

| Operation | Java `ArrayDeque` | JavaScript array |
|---|---:|---:|
| Push | O(1) amortized | `push()` amortized O(1) |
| Pop | O(1) | `pop()` O(1) |
| Peek/top | O(1) | `arr[arr.length - 1]` O(1) |
| Empty check | O(1) | `arr.length === 0` O(1) |
| Search | O(n) | O(n) |

Java:
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
stack.push(20);
int top = stack.peek();
int removed = stack.pop();
boolean empty = stack.isEmpty();
```

JavaScript:
```javascript
const stack = [];
stack.push(10);
stack.push(20);
const top = stack[stack.length - 1];
const removed = stack.pop();
const empty = stack.length === 0;
```

Prefer Java `ArrayDeque` over the legacy `Stack` class for normal stack problems.

## 6. Queue and deque

| Operation | Java `ArrayDeque` | JavaScript array |
|---|---:|---:|
| Enqueue at rear | `offer()` O(1) amortized | `push()` amortized O(1) |
| Dequeue from front | `poll()` O(1) amortized | `shift()` O(n) |
| Peek front | `peek()` O(1) | `arr[0]` O(1) |
| Add/remove at both ends | O(1) amortized | End: O(1); front: O(n) |
| Size / empty | O(1) | O(1) |

Java:
```java
Deque<Integer> queue = new ArrayDeque<>();
queue.offer(10);       // enqueue
queue.offer(20);
int front = queue.peek();
int removed = queue.poll(); // dequeue
```

JavaScript: `shift()` is easy but O(n). For performance-sensitive BFS, use a head index:
```javascript
const queue = [];
let head = 0;

queue.push(10);
queue.push(20);
const front = queue[head]; // O(1)
head++;                    // dequeue in O(1)
const empty = head === queue.length;
```
A deque supports insertion/removal at both ends. Java `ArrayDeque` is a common choice.

## 7. Hash map / dictionary

| Operation | Java `HashMap` | JavaScript `Map` / plain object |
|---|---:|---:|
| Insert / update | Average O(1), worst O(n) | Average O(1) |
| Get / lookup | Average O(1), worst O(n) | Average O(1) |
| Remove | Average O(1), worst O(n) | Average O(1) |
| Contains key | Average O(1), worst O(n) | Average O(1) |
| Iterate all entries | O(n) | O(n) |

Java:
```java
Map<String, Integer> map = new HashMap<>();
map.put("apple", 3);
int count = map.getOrDefault("apple", 0);
boolean exists = map.containsKey("apple");
map.remove("apple");
```

JavaScript:
```javascript
const map = new Map();
map.set("apple", 3);
const count = map.get("apple") ?? 0;
const exists = map.has("apple");
map.delete("apple");
```

Plain object alternative:
```javascript
const freq = {};
freq["apple"] = (freq["apple"] ?? 0) + 1;
```
For general DSA key-value work, `Map` is usually clearer and supports keys of any type. Use `Object.hasOwn(obj, key)` when checking own object properties.

## 8. Hash set

| Operation | Java `HashSet` | JavaScript `Set` |
|---|---:|---:|
| Add | Average O(1), worst O(n) | Average O(1) |
| Contains | Average O(1), worst O(n) | Average O(1) |
| Remove | Average O(1), worst O(n) | Average O(1) |
| Iterate | O(n) | O(n) |

Java:
```java
Set<Integer> set = new HashSet<>();
set.add(5);
boolean found = set.contains(5);
set.remove(5);
```

JavaScript:
```javascript
const set = new Set();
set.add(5);
const found = set.has(5);
set.delete(5);
```

## 9. Heap / priority queue

A binary heap is commonly used to implement a priority queue.

| Operation | Binary heap |
|---|---:|
| Peek min/max | O(1) |
| Insert | O(log n) |
| Remove min/max | O(log n) |
| Build heap from n values | O(n) |
| Search arbitrary value | O(n) |

Java:
```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(5);        // O(log n)
minHeap.offer(2);
int min = minHeap.peek(); // O(1)
int removed = minHeap.poll(); // O(log n)

PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>(Comparator.reverseOrder());
```

JavaScript has no built-in priority queue. Implement a binary heap or use a carefully chosen library if allowed. Do not assume sorting the whole array after every insertion is equivalent in efficiency: repeated full sorting is more expensive.

## 10. Binary search tree (BST)

For a reasonably balanced BST:

| Operation | Average / balanced | Worst case (skewed) |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Min/max | O(log n) | O(n) |
| In-order traversal | O(n) | O(n) |

A self-balancing tree (e.g. Java `TreeMap` / `TreeSet`, based on a red-black tree) guarantees O(log n) search/insert/delete. JavaScript has no built-in ordered tree map/set.

## 11. Trie (prefix tree)

Let `L` be the length of the word/prefix and `N` the number of stored words.

| Operation | Typical time |
|---|---:|
| Insert word | O(L) |
| Search exact word | O(L) |
| Search prefix | O(L) |
| Delete word | O(L) |

Space: proportional to the total number of characters stored (up to O(total characters × alphabet representation overhead)).

No standard built-in Trie in Java or JavaScript; implement using nodes and child maps/arrays.

## 12. Graph representations and operations

Let `V` = vertices and `E` = edges.

| Operation | Adjacency list | Adjacency matrix |
|---|---:|---:|
| Space | O(V + E) | O(V²) |
| Check whether edge exists | O(degree(u)) | O(1) |
| Iterate neighbors of vertex | O(degree(u)) | O(V) |
| Add edge | O(1) typical | O(1) |
| Remove edge | O(degree(u)) | O(1) |

| Algorithm | Time | Extra space (typical) |
|---|---:|---:|
| BFS | O(V + E) | O(V) |
| DFS | O(V + E) | O(V) |
| Topological sort (Kahn / DFS) | O(V + E) | O(V) |
| Dijkstra with binary min-heap + adjacency list | O((V + E) log V) | O(V + E) |
| Bellman-Ford | O(VE) | O(V) |
| Floyd-Warshall | O(V³) | O(V²) |
| Kruskal MST | O(E log E) | O(V + E) |
| Prim MST with binary heap + adjacency list | O((V + E) log V) | O(V + E) |

Java adjacency list:
```java
List<List<Integer>> graph = new ArrayList<>();
for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
graph.get(u).add(v);
```

JavaScript adjacency list:
```javascript
const graph = Array.from({ length: n }, () => []);
graph[u].push(v);
```
For an undirected graph, add both `u -> v` and `v -> u`.

## 13. Disjoint Set Union (Union-Find)

With path compression and union by rank/size:

| Operation | Amortized time |
|---|---:|
| `find(x)` | O(α(n)) |
| `union(a, b)` | O(α(n)) |
| Build / initialize n elements | O(n) |

`α(n)` is the inverse Ackermann function, effectively constant for practical input sizes.

Use cases: connected components, cycle detection in undirected graphs, Kruskal's MST.

## 14. Sorting algorithms

| Algorithm | Best | Average | Worst | Extra space | Stable? |
|---|---:|---:|---:|---:|---|
| Bubble sort (optimized) | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick sort | O(n log n) | O(n log n) | O(n²) | O(log n) average recursion | Usually no |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) typical in-place | No |
| Counting sort | O(n + k) | O(n + k) | O(n + k) | O(n + k) | Can be |
| Radix sort | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | Usually stable per digit |

`k` = value range / radix base; `d` = number of digits. Built-in sorting implementations differ by language/runtime and data type. For interview analysis, state the expected comparison-sort complexity as O(n log n), unless the problem specifies a different sort.

## 15. Common operations to memorize

| Need | Java | JavaScript | Complexity |
|---|---|---|---:|
| Sort ascending | `Arrays.sort(a)` / `list.sort(...)` | `a.sort((x,y) => x-y)` | O(n log n) |
| Reverse array/list | `Collections.reverse(list)`; manual for array | `a.reverse()` | O(n) |
| Binary search sorted array | `Arrays.binarySearch(a, x)` | Implement manually | O(log n) |
| Frequency map | `Map<T,Integer>` + `merge` | `Map` + `get/set` | O(n) to count n items |
| Unique values | `HashSet` | `Set` | O(n) average to build |
| Min/max scan | loop / `Collections.min` | loop / `Math.min(...a)` for small arrays | O(n) |
| Prefix sum construction | loop | loop | O(n) |
| Two-pointer scan | indices + loop | indices + loop | Usually O(n) |
| Sliding window | indices + loop | indices + loop | Usually O(n) |
| Matrix traversal | nested loops | nested loops | O(rows × cols) |

Avoid `Math.min(...veryLargeArray)` in JavaScript: spreading a huge array into function arguments can exceed engine argument limits. A loop is safer.

## 16. DSA pattern complexity reminders

| Pattern | Typical time | Typical extra space |
|---|---:|---:|
| Two pointers | O(n) | O(1) |
| Sliding window | O(n) | O(1) or O(k) |
| Prefix sum build + queries | O(n) build, O(1) per range query | O(n) |
| Hashing / frequency counting | O(n) average | O(n) |
| Binary search | O(log n) | O(1) iterative |
| BFS / DFS | O(V + E) | O(V) |
| Backtracking | Often exponential | Depends on recursion/output |
| Generate all subsets | O(n·2ⁿ) including copying/output | O(n) recursion, plus output |
| Generate all permutations | O(n·n!) including output | O(n) recursion, plus output |

## 17. Java vs JavaScript quick reminders

| Topic | Java | JavaScript |
|---|---|---|
| Fixed-size array | `int[]` | `Array` is dynamic |
| Dynamic array | `ArrayList<T>` | `Array` |
| Hash map | `HashMap<K,V>` | `Map` |
| Hash set | `HashSet<T>` | `Set` |
| Stack | `ArrayDeque<T>` | Array with `push/pop` |
| Queue | `ArrayDeque<T>` | Array + head index |
| Priority queue | `PriorityQueue<T>` | Implement binary heap |
| Linked list | `LinkedList<T>` | Implement nodes |
| String builder | `StringBuilder` | Array + `join("")` |
| Sort numbers | `Arrays.sort(int[])` | `arr.sort((a,b) => a-b)` |

## 18. Complexity checklist before submitting a solution

1. How many times does each loop run?
2. Are there nested loops, or do two pointers only move forward?
3. Does an operation hide a linear cost (`shift`, `unshift`, `splice`, `ArrayList` middle removal, linked-list indexed access)?
4. Am I doing repeated string concatenation?
5. Did I choose a hash map/set, heap, or queue where appropriate?
6. What is the auxiliary space: data structures, copies, and recursion stack?
7. Is the complexity average-case or worst-case?
8. Does the algorithm include the cost of sorting or producing output?

**Interview habit:** State both time and auxiliary space complexity, and mention assumptions (for example, “HashMap operations are average O(1)”).
