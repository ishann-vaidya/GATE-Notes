# Programming & Data Structures — Part 1
## GATE (CS/IT) Deep-Dive Notes

---

# PART 1: Big Picture

### What is this topic?
"Programming & Data Structures" is about two things working together:
- **Programming (in C)**: how to give step-by-step instructions to a computer — loops, functions, pointers, arrays.
- **Data Structures**: how to organize data in memory so that it can be stored, accessed, and modified efficiently — linked lists, stacks, queues.

Think of programming as the **language** you speak to the computer, and data structures as the **furniture arrangement** of the data inside memory. You need both: a language to give instructions, and a smart arrangement so those instructions run fast and correctly.

### Why does it exist?
Computers don't understand "keep a list of student marks and let me add/remove one anytime." You must translate that need into:
1. A way to write logic (C programming constructs).
2. A way to hold the data in memory that supports the operations you need (data structures).

Different problems need different memory arrangements. A queue at a ticket counter behaves differently from a stack of plates. Data structures exist because **no single arrangement is efficient for every situation** — you pick the one that matches your problem.

### What problem does it solve?
- **C programming** solves the problem of *precisely controlling* how a program behaves, including direct memory access (via pointers) — something high-level languages hide from you.
- **Data structures** solve the problem of *efficient storage and retrieval*. Without them, every operation (insert, delete, search) would be slow and clumsy.

### Where is it used in Computer Science?
- Operating systems (process scheduling uses queues, function calls use stacks).
- Compilers (expression evaluation uses stacks, symbol tables use various structures).
- Databases (ordered tables, indexing).
- Every single software system you can think of — because all software eventually stores and manipulates data.

### Why does GATE ask questions from it?
- It tests whether you can **trace code mentally** (loops, pointers, recursion) — a core skill for any programmer.
- It tests whether you understand **how data structures behave internally** (not just "how to use" them, but "what happens in memory").
- Many GATE questions combine C + data structures: e.g., "trace this C code that manipulates a linked list" or "what is the output of this pointer arithmetic."
- These topics form the **foundation** for later topics like Algorithms, so GATE builds on them heavily.

---

# PART 2: Teach Every Subtopic

## 2.1 Programming in C / An Overview of C

*(These two are combined since "An Overview of C" is the introductory view of "Programming in C.")*

### Concept in simple language
C is a language that sits "close to the machine." Unlike Python or Java, C gives you direct control over memory (via pointers), and it does very little automatically for you — no automatic garbage collection, no hidden safety checks. This is exactly why GATE loves C: mistakes and behaviors are very explicit and traceable.

### How it works — the building blocks
A C program is built from:
- **Variables**: named memory locations that hold data of a certain **type** (int, char, float, etc.)
- **Statements**: instructions executed one after another.
- **Functions**: reusable blocks of code, including a mandatory `main()` function where execution starts.
- **Compilation**: C source code (.c) is converted by a **compiler** into machine code before it runs (unlike interpreted languages).

### Simple example
```c
#include <stdio.h>
int main() {
    int a = 5, b = 10;
    int sum = a + b;
    printf("%d", sum);   // prints 15
    return 0;
}
```
Step by step: memory is reserved for `a`, `b`, `sum`; values are assigned; addition happens; result is printed.

### Important properties / rules
- C is **statically typed**: variable types are fixed at compile time.
- C is **case-sensitive**: `Sum` and `sum` are different variables.
- Every statement ends with a semicolon `;`.
- **Scope** rules: a variable declared inside `{ }` exists only inside that block.
- **Storage classes** — auto (default, local), static (retains value between function calls), extern (declared elsewhere), register (suggests CPU register storage). GATE loves asking about `static` variable behavior across function calls, since its value persists.

### Common mistakes / misconceptions
- Thinking a `static` local variable resets to its initial value every function call — it does **not**; it initializes only once.
- Confusing `=` (assignment) with `==` (comparison) — a classic GATE trap in `if` conditions.
- Forgetting that uninitialized local variables contain **garbage values**, not zero.

### Key Takeaways
- C compiles to machine code; it gives direct, low-level memory control.
- Variables have a fixed type and a scope.
- `static` variables retain their value across function calls — a favorite GATE trap.
- Uninitialized variables hold garbage, not zero.
- `=` is assignment, `==` is comparison — mixing them is a very common bug.

---

## 2.2 Loops

### Concept in simple language
A loop repeats a block of code until a condition becomes false. Instead of writing the same instruction 100 times, you write it once and tell the computer "repeat this."

### Types and how they work step by step
| Loop Type | Structure | When condition is checked | Guaranteed to run at least once? |
|---|---|---|---|
| `for` | `for(init; condition; update)` | Before every iteration | No |
| `while` | `while(condition) { ... }` | Before every iteration | No |
| `do...while` | `do { ... } while(condition);` | After every iteration | **Yes**, always runs once |

### Simple example
```c
int i;
for (i = 1; i <= 3; i++)
    printf("%d ", i);   // prints 1 2 3
```
Step by step: `i=1` (init, runs once) → check `i<=3` (true) → print → `i++` → check again → repeat until `i<=3` is false.

### Important properties / rules
- `for` loop's three parts (init, condition, update) are all **optional** — `for(;;)` is a valid infinite loop.
- `break` exits the loop entirely; `continue` skips to the next iteration.
- Loop variables can be modified *inside* the loop body too, which can change how many times it runs — GATE loves this trick.
- **Nested loops**: the inner loop completes fully for every single iteration of the outer loop; total iterations = product of both loop counts (if independent).

### Common mistakes / misconceptions
- Forgetting `do...while` always executes the body **at least once**, even if the condition is false from the start.
- Miscounting iterations when the loop variable is modified inside the body (a very common GATE numerical trap).
- Off-by-one errors: `for(i=0; i<n; i++)` runs `n` times, but `for(i=0; i<=n; i++)` runs `n+1` times.
- Assuming `for(;;)` is a syntax error — it's actually a valid infinite loop.

### Key Takeaways
- `for`/`while` check condition **before** executing; `do...while` checks **after**.
- `do...while` always runs at least once.
- Watch for loop variables being changed inside the body — recompute iteration count carefully.
- Off-by-one errors (`<` vs `<=`) are a top source of GATE trace-the-code mistakes.

---

## 2.3 Enumerated Data Type

### Concept in simple language
An `enum` lets you give meaningful names to a set of integer constants, instead of using "magic numbers" like 0, 1, 2 directly in code.

### How it works
```c
enum day {MON, TUE, WED, THU, FRI, SAT, SUN};
enum day today = WED;
printf("%d", today);   // prints 2
```
By default, the first name gets value `0`, and each subsequent name gets the previous value + 1.

### Important rules
- You can assign custom starting values: `enum day {MON=1, TUE, WED};` → TUE = 2, WED = 3 (continues incrementing from the last given value).
- Enum constants are essentially `int` under the hood — they occupy the same size as `int` (commonly 4 bytes) and can be used in arithmetic.
- Enum values need **not** be unique — two names can share the same integer value.

### Common mistakes / misconceptions
- Assuming enum members are strings — they are integers; you cannot `printf` them with `%s`.
- Forgetting that after an explicit value assignment, subsequent constants continue counting up from that value, not from 0.

### Key Takeaways
- `enum` = named integer constants, starting at 0 by default.
- Explicit assignment changes the starting point for later members.
- Enums are stored and behave like `int`.
- Never assume enum values print as text.

---

## 2.4 Bit Fields

### Concept in simple language
A bit field lets you tell the compiler "I only need this many **bits** for this variable," not a full byte or int. This is used to pack multiple small values tightly inside a `struct`, saving memory.

### How it works
```c
struct status {
    unsigned int isReady : 1;   // uses 1 bit
    unsigned int mode    : 3;   // uses 3 bits
};
```
Here `isReady` can only hold 0 or 1, and `mode` can hold values from 0 to 7 (2³ - 1).

### Important properties / rules
- Bit fields are typically declared as `unsigned int` (or `int`) with `: n` specifying the number of bits.
- The total size of the struct is **compiler and platform dependent** — bit fields may or may not cross byte/word boundaries depending on implementation, which is why GATE rarely asks for exact `sizeof` values, but does ask conceptual questions.
- You **cannot** take the address of a bit field member (`&status.isReady` is illegal), since it may not start at a byte boundary.
- Bit fields cannot be arrays.

### Common mistakes / misconceptions
- Assuming a fixed, predictable memory layout across all compilers — layout is implementation-defined.
- Trying to use `&` on a bit field member — this is a compile error.
- Assigning a value that overflows the bit width (e.g., assigning 9 to a 3-bit field) leads to truncation/undefined behavior.

### Key Takeaways
- Bit fields pack small values into fewer bits to save memory.
- `: n` after a member specifies bit width.
- You cannot take the address of a bit field.
- Layout is implementation/compiler dependent — don't assume a fixed byte layout.

---

## 2.5 Pointers to Function

### Concept in simple language
Just like a normal pointer stores the address of a variable, a **function pointer** stores the address of a function. This lets you call a function *indirectly*, or pass a function as an argument to another function.

### How it works step by step
```c
int add(int a, int b) { return a + b; }

int main() {
    int (*fp)(int, int);   // declare a pointer to a function taking 2 ints, returning int
    fp = add;              // fp now holds address of add (same as fp = &add)
    printf("%d", fp(2,3)); // calls add(2,3) indirectly → prints 5
}
```

### Important rules
- Declaration syntax: `returnType (*pointerName)(parameterTypes);` — the parentheses around `*pointerName` are **mandatory**; without them, `int *fp(int,int)` means "a function returning `int*`," which is completely different.
- A function name by itself **decays** into a pointer to that function (similar to how array names decay into pointers).
- Function pointers are commonly used for **callback functions** (e.g., passing a comparator function to a sorting function like `qsort`).

### Common mistakes / misconceptions
- Forgetting parentheses: `int *fp(int)` (function returning `int*`) vs `int (*fp)(int)` (pointer to function) — a classic GATE trap testing declaration-reading skills.
- Assuming you must always write `&add`; plain `add` also works since the function name decays to its address.

### Key Takeaways
- Syntax: `returnType (*name)(paramTypes);` — parentheses around `*name` are essential.
- A function pointer stores a function's address and can be called indirectly.
- Function names decay to pointers automatically.
- Used heavily for callbacks (e.g., custom comparator functions).

---

## 2.6 Functions Returning Pointers

### Concept in simple language
A function can return the **address** of something (a variable, array element, or dynamically allocated memory) instead of returning a value directly.

### How it works
```c
int* getPointer() {
    static int x = 10;   // must be static (or dynamically allocated)
    return &x;
}
```
Declaration: `returnType *functionName(parameters);` — this means "function returning a pointer to `returnType`."

### Important rules / the most critical GATE trap
- **Never return the address of a local (automatic) variable.** Once the function ends, that variable's memory is no longer guaranteed to be valid — this is **undefined behavior**, even though many compilers won't show an error and might even seem to "work" by accident.
- Safe options: return address of a `static` local variable, a dynamically allocated (`malloc`) block, or a variable passed in from outside (like a global or caller's variable).

### Common mistakes / misconceptions
- Returning `&localVar` where `localVar` is a normal (non-static) local variable — this is the single most common GATE trap in this subtopic.
- Confusing `int *func()` (function returning pointer to int) with `int (*func)()` (pointer to a function returning int) — read the declaration carefully.

### Key Takeaways
- A function can return a pointer using `returnType *funcName(...)`.
- Never return the address of a regular local variable — its memory becomes invalid after the function returns.
- Safe to return addresses of `static`, `malloc`-ed, or externally passed variables.
- Watch declaration syntax carefully to avoid confusing it with function pointers.

---

## 2.7 Arrays

### Concept in simple language
An array is a collection of elements of the **same type**, stored in **contiguous (back-to-back) memory locations**, accessed using an index.

### How it works step by step
```c
int arr[5] = {10, 20, 30, 40, 50};
printf("%d", arr[2]);   // 30
```
- `arr[0]` is at some base address, say 1000.
- `arr[i]` is located at address = `base_address + i * sizeof(type)`.
- So `arr[2]` (with `int` = 4 bytes) is at address `1000 + 2*4 = 1008`.

### Important formulas
**Address of `arr[i]` = Base Address + i × size of one element**
- Base Address = address of `arr[0]`
- `i` = index (0-based)
- size of one element = `sizeof(type)` (e.g., 4 for int on most systems)

For a **2D array** `arr[R][C]` (row-major order, which is what C uses):
**Address of arr[i][j] = Base + (i × C + j) × size**
- `R` = number of rows, `C` = number of columns
- Row-major means the entire first row is stored, then the entire second row, and so on.

### Important properties / rules
- Array name **decays** into a pointer to its first element in most expressions: `arr` is equivalent to `&arr[0]`.
- `arr[i]` is internally treated as `*(arr + i)` — pointer arithmetic.
- **`sizeof(arr)`** on the array itself gives total bytes (e.g., 5 ints × 4 bytes = 20), but if the array decays into a pointer (e.g., passed to a function), `sizeof` on that pointer gives the pointer's size (commonly 8 bytes on 64-bit systems) — a classic trap.
- Array indices in C start at **0**, and C does **not** do automatic bounds checking — accessing `arr[10]` on a 5-element array is undefined behavior, not a caught error.
- Multi-dimensional arrays in C are stored in **row-major order**.

### Common mistakes / misconceptions
- Assuming `sizeof(arr)` inside a function (where `arr` was received as a parameter) gives the array's full size — it actually gives the pointer's size, since arrays decay to pointers when passed to functions.
- Off-by-one indexing errors.
- Assuming out-of-bounds access will be caught by the compiler/runtime — it silently corrupts memory instead (undefined behavior).
- Confusing row-major address formula with column-major (C uses row-major; FORTRAN uses column-major — GATE sometimes asks about column-major too, so read the question carefully).

### Key Takeaways
- Address of `arr[i]` = Base + i × size; for 2D row-major: Base + (i×C + j) × size.
- Arrays decay into pointers to their first element in most contexts.
- `sizeof` behaves differently on a true array vs. a decayed pointer.
- No automatic bounds checking — out-of-bounds access is undefined behavior, not an error.
- C stores multi-dimensional arrays in row-major order by default.


---

## 2.8 Linked Lists

### Concept in simple language
A linked list is a chain of "nodes" scattered anywhere in memory, where each node holds **data** plus a **pointer (link)** to the next node. Unlike arrays, elements are **not** stored in contiguous memory — they are connected logically through pointers.

### How it works step by step
```c
struct Node {
    int data;
    struct Node *next;
};
```
- Each node is created (usually with `malloc`).
- A special pointer called **head** points to the first node.
- The last node's `next` is set to `NULL`, marking the end.

To traverse: start at `head`, print `data`, move to `next`, repeat until you hit `NULL`.

### Simple example
```c
struct Node *head = NULL, *second = NULL, *third = NULL;
head = malloc(sizeof(struct Node));
second = malloc(sizeof(struct Node));
third = malloc(sizeof(struct Node));

head->data = 1; head->next = second;
second->data = 2; second->next = third;
third->data = 3; third->next = NULL;
```
This creates: `1 -> 2 -> 3 -> NULL`

### Important properties, rules, comparisons
| Feature | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Scattered, connected via pointers |
| Access | Direct, O(1) via index | Sequential only, O(n) to reach i-th node |
| Insertion/Deletion at beginning | O(n) — shifting needed | O(1) — just update pointers |
| Insertion/Deletion in middle | O(n) — shifting needed | O(n) to find position, O(1) to link once found |
| Memory overhead | None extra | Extra memory per node for storing the pointer |
| Size | Fixed (static arrays) or needs resizing | Dynamically grows/shrinks easily |

### Common mistakes / misconceptions
- Forgetting to set the last node's `next` to `NULL` — traversal will then read garbage memory and likely crash or loop forever.
- Losing the `head` pointer while traversing (always traverse with a *temporary* pointer, never move `head` itself, or you lose access to the whole list).
- Forgetting to `free()` a deleted node, causing a **memory leak**.
- Confusing "linked list has no fixed size" with "linked list has faster access" — access is actually *slower* (sequential, O(n)) compared to arrays.

### Key Takeaways
- A linked list = nodes connected via pointers; not stored contiguously.
- Insertion/deletion at the front is O(1); random access is O(n) (unlike arrays).
- Always use a temporary traversal pointer — never lose `head`.
- The last node's `next` must be `NULL`.

---

## 2.9 Double Linked List

### Concept in simple language
A doubly linked list is like a singly linked list, but each node has **two** pointers: one to the **next** node and one to the **previous** node. This lets you traverse in both directions.

### How it works
```c
struct DNode {
    int data;
    struct DNode *prev;
    struct DNode *next;
};
```
- `head`'s `prev` is `NULL`.
- The last node's `next` is `NULL`.
- Every other node has valid `prev` and `next` pointers.

### Important properties / rules
- Deleting a node is easier than in a singly linked list: you don't need to separately track "the previous node" during traversal, because `node->prev` already gives it to you directly.
- Needs **more memory per node** (extra pointer) compared to a singly linked list.
- Can be traversed forward (using `next`) or backward (using `prev`) — useful for operations like "undo" or navigating both ways (e.g., browser history).

### Common mistakes / misconceptions
- Forgetting to update **both** `prev` and `next` pointers on insertion/deletion (a very common source of bugs — you must fix links on *both* sides of the affected node).
- Forgetting to set the new head's `prev` to `NULL` after deleting the original head.

### Key Takeaways
- Each node has `prev` and `next` pointers — bidirectional traversal.
- Deletion is easier since you don't need a separate "previous node tracker."
- Costs extra memory per node compared to singly linked lists.
- Always update both `prev` and `next` when inserting/deleting.

---

## 2.10 Linked Lists Using Dynamic Variables

### Concept in simple language
This refers to creating linked list nodes **at runtime** using dynamic memory allocation (`malloc`/`calloc`) rather than declaring a fixed number of node variables in advance. This is *the standard, real-world way* linked lists are implemented in C.

### How it works
```c
struct Node *newNode = (struct Node*) malloc(sizeof(struct Node));
newNode->data = 5;
newNode->next = NULL;
```
- `malloc` reserves memory from the **heap** at runtime and returns a pointer to it.
- Because it's dynamic, you can create exactly as many nodes as you need, when you need them — the list can grow/shrink during program execution.

### Important rules
- Always check if `malloc` returned `NULL` (allocation can fail if memory is exhausted) before using the pointer — skipping this check is a common bug (though many textbook examples skip this for simplicity, GATE questions may test awareness of it).
- Memory allocated by `malloc` **must** be freed with `free()` when no longer needed, or it causes a memory leak.
- Contrast with **static** node creation (declaring `struct Node n1, n2, n3;` directly) — static creation is simpler but inflexible; you must know the exact count in advance and it doesn't scale for lists whose size is unknown beforehand.

### Common mistakes / misconceptions
- Forgetting `sizeof(struct Node)` inside `malloc` and instead writing `malloc(sizeof(int))` — allocates too little memory.
- Not freeing nodes after deletion (memory leak).
- Using a node after it has been `free()`-d (a **dangling pointer** — undefined behavior).

### Key Takeaways
- Dynamic linked lists use `malloc` to create nodes at runtime — no fixed count needed in advance.
- Always match `free()` with every `malloc()` to avoid memory leaks.
- Never use a pointer after it has been freed (dangling pointer).
- This is the standard real-world method for implementing linked lists in C.

---

## 2.11 Dynamic and Array Implementation of Linked List

### Concept in simple language
A linked list can be implemented in two fundamentally different ways in memory: using **dynamically allocated nodes connected by pointers** (dynamic implementation), or using a **fixed-size array** where "links" are simulated using array indices instead of real memory pointers (array implementation).

### How array implementation works
- You maintain a large array of node-like structures (`data` + `next` field), but here `next` stores an **index** into the array, not a memory address.
- A separate `free list` (or "avail list") tracks which array slots are currently unused, so new nodes can reuse freed slots.

```c
struct Node {
    int data;
    int next;   // index of next node in the array, -1 means end
} nodes[MAX];
int head = -1, avail = 0;
```

### Comparison Table
| Feature | Dynamic (pointer-based) Implementation | Array (index-based) Implementation |
|---|---|---|
| Memory location | Heap, scattered | Contiguous block, pre-allocated |
| Max size | Limited only by available heap memory | Fixed at compile time (array size) |
| "Link" representation | Actual memory address | Array index |
| Overhead | malloc/free calls | Managing a free list of unused indices |
| Flexibility | Very flexible, grows as needed | Rigid — capped at array size |
| Use case | General-purpose, unknown size | Systems without dynamic memory (e.g., some embedded systems), or when simulating pointers is needed for study/teaching |

### Common mistakes / misconceptions
- Assuming array implementation is "the same as a normal array" — it isn't; you still traverse via `next` indices, not sequential array positions.
- Forgetting to manage the **free list** properly in array implementation, leading to reuse conflicts or wasted slots.
- Assuming array-based linked lists have O(1) random access like normal arrays — they do NOT; you still must traverse node-by-node via the `next` index chain.

### Key Takeaways
- Dynamic implementation uses heap memory and real pointers; array implementation uses a fixed array and integer indices as "links."
- Array implementation needs a **free list** to track unused slots.
- Array-based lists are still traversed sequentially — indices don't give random access.
- Choose array implementation when dynamic memory isn't available or for simpler simulation.

---

## 2.12 Algorithm to Reverse Direction of all Links of a Singly Linked List

### Concept in simple language
This means changing the linked list so that every node's `next` pointer now points to the **previous** node instead of the next one — effectively flipping the entire list's direction, without using extra data structures (in-place).

### How it works step by step
Use **three pointers**: `prev`, `curr`, `next`.
1. Start with `prev = NULL`, `curr = head`.
2. Loop while `curr != NULL`:
   a. Save `next = curr->next` (so we don't lose the rest of the list).
   b. Reverse the link: `curr->next = prev`.
   c. Move `prev = curr`.
   d. Move `curr = next`.
3. After the loop ends, set `head = prev` (prev is now the new first node — the old last node).

### Simple example
Original: `1 -> 2 -> 3 -> NULL`
- Step 1: `prev=NULL, curr=1`. Save next=2. `1->next=NULL`. prev=1, curr=2.
- Step 2: Save next=3. `2->next=1`. prev=2, curr=3.
- Step 3: Save next=NULL. `3->next=2`. prev=3, curr=NULL. Loop ends.
- `head = prev = 3`.
Result: `3 -> 2 -> 1 -> NULL`

### Important properties
- Time complexity: **O(n)** — visits each node exactly once.
- Space complexity: **O(1)** — no extra list is created, only a few pointer variables (in-place reversal).
- This is different from a **recursive** reversal, which uses O(n) space due to the function call stack.

### Common mistakes / misconceptions
- Forgetting to save `next` before overwriting `curr->next` — this **disconnects** the rest of the list permanently (a very common bug/GATE trap).
- Forgetting to update `head` to point to the new first node (the old last node) after the loop.
- Confusing this with reversing just the **data values** in the nodes (which is a different, less efficient approach involving copying values, not links).

### Key Takeaways
- Reversal uses three pointers: `prev`, `curr`, `next` — always save `next` before breaking the link.
- Time: O(n), Space: O(1) for the iterative approach.
- Don't forget to update `head` at the end.
- Recursive reversal also exists but uses O(n) stack space.

---

## 2.13 Storing Ordered Table as Linked List

### Concept in simple language
An "ordered table" here means a linked list where nodes are always kept in **sorted order** (say, ascending order of data), instead of insertion order. Every new insertion must find the correct sorted position.

### How it works step by step
To insert value `x`:
1. Start at `head`, traverse while the next node's data is less than `x`.
2. Stop just before the node whose data is ≥ `x` (this is the insertion point).
3. Link the new node in at that position (adjust `prev->next` and `newNode->next`).

### Important properties
- Maintaining sorted order means **insertion takes O(n)** time in the worst case (you may need to traverse the whole list to find the position), unlike inserting at the head of an unordered list which is O(1).
- Searching can potentially stop early once you pass the point where the value *would* be (since the list is sorted, if you cross past where it should be, it's not present) — but this is still O(n) because linked lists don't support the binary search "jump," they only allow sequential access.
- Deletion also requires locating the correct node first (O(n)), then unlinking it (O(1) once found).

### Common mistakes / misconceptions
- Assuming that because the list is sorted, you can perform **binary search** on it in O(log n) — you **cannot**, because linked lists lack random access; binary search's efficiency depends on jumping directly to the middle element, which isn't possible here.
- Forgetting the special case: inserting a new smallest element (becomes new `head`) or new largest element (becomes new tail).

### Key Takeaways
- Ordered linked lists keep nodes sorted; insertion/search/deletion are all O(n) due to lack of random access.
- You **cannot** binary search a linked list, even if sorted.
- Handle the edge cases of inserting at the very front (new head) and very end (new tail) carefully.
- Sequential search can stop early once you pass the correct position, but this doesn't change the worst-case complexity.

---

## 2.14 Storing a Polynomial in a Linked List

### Concept in simple language
A polynomial like `5x^3 + 3x^2 + 1` can be represented as a linked list where each node stores a **coefficient** and an **exponent** for one term, linked together in decreasing (or increasing) order of exponent.

### How it works
```c
struct PolyNode {
    int coeff;
    int expo;
    struct PolyNode *next;
};
```
Example: `5x^3 + 3x^2 + 1` → nodes: `(5,3) -> (3,2) -> (1,0) -> NULL`

### How polynomial addition works step by step
To add two polynomials represented this way:
1. Traverse both lists simultaneously using two pointers.
2. Compare exponents of the current nodes in each list:
   - If exponents are **equal**: add the coefficients, create a result node (skip if the resulting coefficient is 0).
   - If one exponent is **larger**: copy that term as-is to the result, advance only that list's pointer.
3. Continue until both lists are exhausted; append any remaining terms from either list.

### Important properties
- Keeping terms sorted by exponent (typically descending) makes addition/multiplication efficient — similar to merging two sorted lists.
- This is a great real-world example of why "storing data logically as nodes" is powerful — you can represent an abstract mathematical object (a polynomial) very naturally.
- Multiplication is more complex: every term of one polynomial is multiplied with every term of the other, and like terms (same exponent) are then combined.

### Common mistakes / misconceptions
- Forgetting to handle the case where the resultant coefficient becomes **0** after addition — such a term should typically be dropped, not stored with coefficient 0.
- Not keeping the polynomial list sorted by exponent, which breaks the simple merge-based addition algorithm.
- Confusing "exponent" and "coefficient" fields while coding — a simple mix-up that changes the entire meaning.

### Key Takeaways
- Each node = one term = (coefficient, exponent) pair, linked in sorted exponent order.
- Addition works like merging two sorted lists, combining same-exponent terms.
- Drop terms whose resulting coefficient becomes 0.
- Polynomial multiplication requires combining every pair of terms, then merging like terms.


---

## 2.15 Stack & Queue (Overview)

### Concept in simple language
A **stack** is a data structure where the **last** element added is the **first** one removed — like a stack of plates: you add and remove from the top only. This is called **LIFO** (Last In, First Out).

A **queue** is a data structure where the **first** element added is the **first** one removed — like a line at a ticket counter. This is called **FIFO** (First In, First Out).

### How it works
- **Stack** operations: `push` (add to top), `pop` (remove from top), `peek`/`top` (view top element without removing).
- **Queue** operations: `enqueue` (add to rear), `dequeue` (remove from front), `front`/`peek`.

### Simple example
Stack: push(1), push(2), push(3) → stack is `[1,2,3]` (3 on top). pop() removes 3, giving `[1,2]`.
Queue: enqueue(1), enqueue(2), enqueue(3) → queue is `[1,2,3]` (1 at front). dequeue() removes 1, giving `[2,3]`.

### Important properties
- Both can be implemented using **arrays** (fixed size, simpler) or **linked lists** (dynamic size, no overflow until memory runs out).
- All core operations (push/pop, enqueue/dequeue) are **O(1)** when implemented correctly.
- Stack has one "active end" (the top); queue has two "active ends" (front for removal, rear for insertion).

### Common mistakes / misconceptions
- Confusing LIFO and FIFO — always tie it to a mental image (plates for stack, ticket line for queue).
- Assuming a queue can be efficiently implemented with a plain array without careful index management (see 2.20 for why a **naive** array queue wastes space).

### Key Takeaways
- Stack = LIFO (top-only access); Queue = FIFO (front removal, rear insertion).
- Core operations are O(1) with correct implementation.
- Can be implemented with arrays or linked lists.
- Stack has one active end; queue has two.

---

## 2.16 Representing Stacks in C

### Concept in simple language
This is about how to actually code a stack in C — usually using an array plus a variable called `top` that tracks the index of the topmost element.

### How it works
```c
#define MAX 100
int stack[MAX];
int top = -1;   // -1 means stack is empty
```
- `top == -1` means the stack is empty.
- `top == MAX - 1` means the stack is full.
- The topmost element is always `stack[top]`.

### Important properties
- Using `top = -1` for "empty" is a convention — some textbooks instead use `top = 0` meaning "points to the next free slot" (i.e., the stack is empty when `top == 0`). **Always check which convention a given problem uses**, since it changes the push/pop logic slightly.
- A **linked-list-based** stack representation instead uses a `top` *pointer* to the first node, with `push` adding a new head node and `pop` removing the head node — this avoids a fixed size limit entirely.

### Common mistakes / misconceptions
- Mixing up the two `top` conventions (index of top element vs. index of next free slot) — this changes overflow/underflow conditions and is a frequent source of GATE trace errors.
- Forgetting to check for **overflow** (`top == MAX-1` before push) or **underflow** (`top == -1` before pop) before performing operations.

### Key Takeaways
- Array-based stack uses an array + a `top` index variable.
- Two common conventions for `top`: "index of top element" (-1 = empty) vs. "index of next free slot" (0 = empty) — know which one applies.
- Linked-list stacks avoid fixed size limits.
- Always check overflow/underflow before push/pop.

---

## 2.17 Implementing Pop and Push Operation

### Concept in simple language
This is the actual step-by-step logic for adding (`push`) and removing (`pop`) elements from a stack.

### How it works step by step (array-based, `top` = index of top element, -1 = empty)
**Push(x):**
1. Check overflow: if `top == MAX-1`, print "Stack Overflow" and stop.
2. Increment `top` (`top = top + 1`).
3. Store: `stack[top] = x`.

**Pop():**
1. Check underflow: if `top == -1`, print "Stack Underflow" and stop.
2. Read value: `x = stack[top]`.
3. Decrement `top` (`top = top - 1`).
4. Return `x`.

### Simple example
Start: `top = -1` (empty).
- push(10): top becomes 0, stack = [10].
- push(20): top becomes 1, stack = [10, 20].
- pop(): returns 20, top becomes 0.

### Important formulas / rules
- Overflow condition: `top == MAX - 1` (array is full).
- Underflow condition: `top == -1` (array is empty).
- Number of elements currently in the stack = `top + 1`.

### Common mistakes / misconceptions
- Reading the value **before** incrementing `top` in push (should increment first, then store — order matters!) — or, equivalently, storing **before** decrementing in pop (should read first, then decrement).
- Forgetting overflow/underflow checks, which GATE often tests by asking "what happens if you push onto a full stack without a check?"

### Key Takeaways
- Push: check overflow → increment top → store value.
- Pop: check underflow → read value → decrement top.
- Number of elements = `top + 1` (when top is the index convention).
- Order of increment/decrement relative to read/write matters — a classic GATE trace trap.

---

## 2.18 Infix, Postfix, and Prefix

### Concept in simple language
These are three different ways to **write** mathematical expressions, based on where the operator is placed relative to its operands:
- **Infix**: operator **between** operands — the normal way humans write math. `A + B`
- **Postfix (Reverse Polish)**: operator **after** operands. `A B +`
- **Prefix (Polish)**: operator **before** operands. `+ A B`

### Why this matters
Computers find infix expressions hard to evaluate directly because of operator precedence and parentheses. Postfix/prefix expressions can be evaluated **without needing precedence rules or parentheses at all** — this is why compilers convert expressions to postfix/prefix internally, using a **stack**.

### How Infix → Postfix conversion works (step by step, using a stack)
1. Scan the infix expression left to right.
2. If the symbol is an **operand**, add it directly to the output.
3. If the symbol is `(`, push it onto the stack.
4. If the symbol is `)`, pop from the stack and add to output until a `(` is found; discard the `(`.
5. If the symbol is an **operator**:
   - While the stack top has an operator of **higher or equal precedence** (and isn't `(`), pop it to output.
   - Then push the current operator onto the stack.
6. After scanning, pop all remaining operators from the stack to output.

### Simple example
Convert `A + B * C` to postfix:
- A → output: `A`
- + → stack empty, push: stack=`[+]`
- B → output: `A B`
- * → precedence of * > +, so just push: stack=`[+,*]`
- C → output: `A B C`
- End: pop all → output: `A B C * +`

### Evaluating a Postfix expression using a stack
1. Scan left to right.
2. If operand, push onto stack.
3. If operator, pop the top **two** values (`op2` first, then `op1` — order matters for `-` and `/`), compute `op1 operator op2`, push the result back.
4. At the end, the stack has exactly one value — the final answer.

### Important properties / comparison table
| Notation | Operator Position | Needs Parentheses? | Needs Precedence Rules to Evaluate? | Evaluated Using |
|---|---|---|---|---|
| Infix | Between operands | Yes (for correctness) | Yes | Not directly evaluated by simple stack scan |
| Postfix | After operands | No | No | Single left-to-right stack scan |
| Prefix | Before operands | No | No | Single **right-to-left** stack scan |

### Common mistakes / misconceptions
- In postfix evaluation, popping operands in the **wrong order** for non-commutative operators (`-`, `/`) — the **first popped** value is the second operand (`op2`), and the second popped is the first operand (`op1`). So the computation is `op1 - op2`, not `op2 - op1`.
- Forgetting that **prefix** expressions must be scanned **right to left** (not left to right like postfix) when evaluating with a stack.
- Ignoring **associativity** for operators with equal precedence (e.g., `-` is left-associative, so `A - B - C` = `(A-B)-C`) during conversion — this affects the "pop while higher or equal precedence" rule for left-associative operators specifically.

### Key Takeaways
- Postfix/prefix removes the need for parentheses and precedence during evaluation — this is why compilers use them internally.
- Infix → Postfix conversion uses a stack to hold operators, popping based on precedence.
- Postfix evaluation: scan **left to right**, pop 2 operands, note the **order** (first popped = second operand).
- Prefix evaluation: scan **right to left**.

---

## 2.19 Dequeue

### Concept in simple language
A **dequeue** (Double-Ended Queue, pronounced "deck") is a queue where insertion and deletion are allowed at **both** ends — front and rear — unlike a normal queue which only inserts at rear and deletes at front.

### How it works
Operations: `insertFront`, `insertRear`, `deleteFront`, `deleteRear`.

### Important variations (compare table)
| Type | Restriction |
|---|---|
| **Input-restricted dequeue** | Insertion allowed **only at one end** (say, rear), but deletion allowed at **both** ends |
| **Output-restricted dequeue** | Deletion allowed **only at one end** (say, front), but insertion allowed at **both** ends |
| **Unrestricted dequeue** | Both insertion and deletion allowed at **both** ends (the general dequeue) |

### Important properties
- A dequeue is a generalization: a normal stack and a normal queue can both be simulated using a dequeue by restricting which operations you use.
- Typically implemented using a **circular array** or a **doubly linked list**, since both ends need efficient (O(1)) access.

### Common mistakes / misconceptions
- Confusing "dequeue" (the double-ended queue data structure) with "**de**queue" the **operation** (removing an element from a normal queue) — same-sounding word, completely different meaning! Context matters: "a dequeue" (noun) is the structure; "to dequeue" (verb) is the removal operation on a plain queue.
- Mixing up input-restricted and output-restricted definitions — remember: the restriction describes what's limited to one end (input = insertion, output = deletion).

### Key Takeaways
- Dequeue allows insertion/deletion at **both** ends.
- Input-restricted = insertion at one end only; Output-restricted = deletion at one end only.
- Watch the word "dequeue" carefully — it can mean the structure (noun) or the remove operation (verb) on an ordinary queue.
- Best implemented with a circular array or doubly linked list for O(1) operations at both ends.

---

## 2.20 Add & Delete Operations to Multiple Stack

### Concept in simple language
This is about storing **more than one stack** inside a **single array**, to use memory more efficiently instead of giving each stack its own separately-sized array.

### How it works — the simplest approach (two stacks in one array)
- Stack 1 grows from the **left end** (index 0) **rightward**.
- Stack 2 grows from the **right end** (index MAX-1) **leftward**.
- They share the middle space; overflow only occurs when the two stacks' `top` pointers **meet/cross**.

```c
int arr[MAX];
int top1 = -1;          // stack 1 grows rightward from 0
int top2 = MAX;          // stack 2 grows leftward from MAX-1
```
Push onto stack 1: check `top1 + 1 == top2` (collision) → else `top1++; arr[top1] = x;`
Push onto stack 2: check `top2 - 1 == top1` (collision) → else `top2--; arr[top2] = x;`

### For more than two stacks (k stacks in one array)
- Divide the array into `k` roughly equal fixed blocks — simple but can waste space if one stack needs more room than its block while another stack's block sits empty.
- A more memory-efficient approach uses linked structures or dynamically shiftable boundaries, but the **two-stack-from-both-ends trick is the classic, most memory-efficient technique specifically for exactly two stacks.**

### Important properties
- The two-stack-from-both-ends approach **fully utilizes** the array's space — overflow happens only when the array is genuinely full (both stacks combined), unlike splitting the array in half in advance (which could overflow one half while the other half is empty).
- This is a favorite GATE conceptual question: "why is the two-ends approach better than splitting the array into two fixed halves?"

### Common mistakes / misconceptions
- Splitting the array into two fixed, separate halves for two stacks — this wastes space because one stack could overflow while the other half sits unused; the correct, efficient trick is growing from **both ends toward the middle**.
- Forgetting the overflow check must compare the **two tops directly** (`top1 + 1 == top2`), not against a fixed midpoint.

### Key Takeaways
- Two stacks in one array: grow from opposite ends toward the middle for full space utilization.
- Overflow occurs only when the two `top` pointers meet — not based on any fixed midpoint.
- Fixed-half splitting is inefficient and a common wrong-answer trap in GATE conceptual questions.
- For more than 2 stacks, space division becomes more complex and less naturally efficient.

---

## 2.21 Two Stacks Containing Same Type of Entries

*(This refers to the same "two stacks sharing one array" technique as above, emphasized as a distinct, classic GATE scenario — implementing two stacks of the same data type efficiently within a single array.)*

### Concept in simple language
When you have exactly two stacks holding the **same type** of data (e.g., both hold integers), the most space-efficient way to store them together is the "grow from both ends" technique described in 2.20.

### Key Takeaways
- This is the identical technique as 2.20: two stacks grown from opposite ends of a shared array.
- Efficient because no space is wasted until the array is truly full.
- A very commonly repeated GATE conceptual question — know the "opposite ends" trick by heart.
- Different from having two **separate** arrays, which risks one overflowing while the other has free space.

---

## 2.22 C Implementation of Queues

### Concept in simple language
This covers how to code a queue in C, and importantly, why a **naive** array-based queue is inefficient, motivating the **circular queue** design.

### The naive (linear) array queue — and its problem
```c
int queue[MAX];
int front = -1, rear = -1;
```
- `enqueue`: increment `rear`, store value.
- `dequeue`: read `queue[front]`, increment `front`.

**Problem:** once `rear` reaches `MAX-1`, you can't enqueue anymore — **even if** many slots at the beginning (before `front`) are empty due to earlier dequeues! This wastes space.

### The fix: Circular Queue
Treat the array as circular — after the last index, wrap around back to index 0, using the **modulo operator**.

**Important formulas:**
- `rear = (rear + 1) % MAX` (move rear forward, wrapping around)
- `front = (front + 1) % MAX` (move front forward, wrapping around)
- **Queue Full condition:** `(rear + 1) % MAX == front`
- **Queue Empty condition:** `front == -1` (or, in another convention, `front == rear` when using a `count` variable to disambiguate)

### Important properties / the full-vs-empty ambiguity problem
- If you use only `front` and `rear` (no counter), **both "completely full" and "completely empty" can look like `front == rear`** — this is genuinely ambiguous. Two standard solutions:
  1. Sacrifice **one slot** — the queue is considered "full" when there's exactly one empty slot left, i.e., `(rear+1)%MAX == front`. This never lets `front==rear` mean "full."
  2. Keep a separate `count` variable tracking the number of elements — `count==0` means empty, `count==MAX` means full.

### Common mistakes / misconceptions
- Using a **linear** (non-circular) array queue and being surprised that it reports "full" even though elements were dequeued from the front — this wastes array slots that are logically free but structurally "used up" since front only moves forward.
- Not handling the **full vs empty ambiguity** at all (a bare `front==rear` check is broken because it matches both states) — GATE frequently tests this exact conceptual point.
- Forgetting the modulo `%MAX` when advancing `front`/`rear`, causing an array index out-of-bounds instead of wrapping around.

### Key Takeaways
- A naive linear array queue wastes space once `rear` hits the array end, even with empty slots at the front.
- Circular queue uses `% MAX` to wrap `front`/`rear` around.
- `front == rear` is ambiguous between empty and full — resolved by sacrificing one slot, or using a `count` variable.
- Full condition (sacrificed-slot method): `(rear+1) % MAX == front`.

---

## 2.23 Priority Queue

### Concept in simple language
A priority queue is a queue where each element has a **priority**, and the element with the **highest priority** (not necessarily the one inserted first) is removed first — unlike a normal FIFO queue.

### How it works
- Every `enqueue` operation inserts an item along with its priority value.
- `dequeue` always removes the item with the **highest priority** currently present (ties are typically broken by insertion order, i.e., FIFO among equal priorities — though this can vary by definition).

### Common implementations (compare table)
| Implementation | Insert Time | Extract-Max/Min Time | Notes |
|---|---|---|---|
| Unsorted array/list | O(1) | O(n) — must scan for highest priority | Simple but slow removal |
| Sorted array/list | O(n) — must find correct sorted position | O(1) — highest priority always at one end | Fast removal, slow insert |
| **Binary Heap** | O(log n) | O(log n) | The standard, most efficient general-purpose choice |

### Important properties
- A **Binary Heap** (usually a min-heap or max-heap) is the classic and most GATE-relevant implementation of a priority queue, since it balances insertion and removal both at O(log n), better than either array extreme.
- Priority queues are used in real algorithms like **Dijkstra's shortest path** and **Huffman coding**, both of which repeatedly need "give me the smallest/largest item right now."

### Common mistakes / misconceptions
- Assuming a priority queue is always implemented as a heap — it's a **concept** (an abstract data type); heaps are just the most efficient common implementation, not the only one.
- Forgetting that "priority" doesn't have to mean numerically larger = higher priority — it depends on the problem definition (could be min-priority-first, e.g., Dijkstra's algorithm uses a min-priority queue).

### Key Takeaways
- Priority queue removes the highest (or lowest) priority element first, not necessarily the first-inserted one.
- Binary heap gives the best balance: O(log n) insert and O(log n) extract.
- Sorted array: fast removal (O(1)) but slow insertion (O(n)); unsorted array: reverse trade-off.
- Used in real algorithms like Dijkstra's shortest path and Huffman coding.


---

# PART 3: Connect the Concepts — The Mental Map

Think of this whole topic as **three layers built on top of each other**:

**Layer 1 — The Language Foundation (C basics)**
`Programming in C → Loops → Enums → Bit Fields → Function Pointers → Functions Returning Pointers → Arrays`
This layer gives you the *tools*: how to control flow (loops), how to name memory precisely (pointers, arrays), and how to pass logic around (function pointers). Everything above depends on understanding **pointers** and **arrays** solidly — they are the two pillars everything else stands on.

**Layer 2 — Dynamic Data Organization (Linked Lists)**
`Arrays (Layer 1) → Linked Lists → Doubly Linked Lists → Dynamic Node Creation → Array vs Dynamic Implementation → Reversal → Ordered Lists → Polynomial Representation`
Once you understand pointers, linked lists are just "structs that point to other structs." Every variation (doubly linked, array-simulated, ordered, polynomial) is the **same core node-and-pointer idea**, just applied to a different real-world need. Reversal is the most tested *algorithm* on this structure because it directly tests whether you truly understand pointer manipulation.

**Layer 3 — Controlled Access Structures (Stack & Queue)**
`Arrays/Linked Lists (Layer 1 & 2) → Stack → Push/Pop → Infix-Postfix-Prefix (application of stack) → Queue → Circular Queue → Dequeue → Multiple Stacks in One Array → Priority Queue`
Stacks and queues are **linked lists or arrays with restricted access rules**. A stack is "a linked list where you can only touch the head." A queue is "a linked list where you insert at tail, remove at head." Once you see this, you realize: **you already know how to implement them**, because you already know arrays and linked lists from Layers 1 and 2.

**The single biggest connecting thread:** *Everything is pointers + memory layout.* Whether it's a function pointer, a linked list node, or a `top` index into an array — GATE is really testing one skill throughout this whole topic: **can you precisely track what address/value a pointer/index holds at each step?**

---

# PART 4: GATE Perspective

### Most frequently asked concepts
- Pointer arithmetic and array-pointer relationship (2.7)
- Linked list operations, especially **reversal** (2.8, 2.12)
- Infix/Postfix/Prefix conversion and evaluation (2.18)
- Circular queue full/empty conditions (2.22)
- Stack push/pop trace-the-code questions (2.16, 2.17)
- `static` variable behavior, function pointer declaration syntax (2.1, 2.5, 2.6)

### Easy concepts (usually quick, low-error marks if concepts are clear)
- Loops (2.2) — mostly about careful tracing
- Enumerated data types (2.3)
- Basic stack/queue operation identification (2.15)

### Confusing concepts (commonly cause silly mistakes)
- Function pointer vs. pointer-returning-function syntax (2.5, 2.6)
- `sizeof` on arrays vs. decayed pointers (2.7)
- Full vs. empty ambiguity in circular queues (2.22)
- Dequeue (structure) vs. "dequeue" (the remove operation) (2.19)
- Bit field memory layout expectations (2.4)

### Concepts that usually appear as numerical questions
- Array address calculation, 2D array row-major addressing (2.7)
- Loop iteration counting with modified loop variables (2.2)
- Postfix/prefix expression evaluation — compute the final numeric answer (2.18)
- Trace-the-code output questions involving stacks/queues (2.16, 2.17, 2.22)

### Concepts that usually appear as conceptual MCQs
- Static vs dynamic memory (2.1, 2.10)
- Array vs linked list trade-offs (2.8)
- Why binary search doesn't work on linked lists (2.13)
- Priority queue implementation trade-offs (2.23)
- Multiple stacks in one array — why "grow from both ends" beats fixed splitting (2.20, 2.21)

### Concepts commonly used to create tricky/trap questions
- Returning the address of a local variable (2.6) — a favorite "spot the bug" question
- Order of increment/decrement in push/pop (2.17)
- Order of popped operands in postfix evaluation (`op1 - op2`, not `op2 - op1`) (2.18)
- `sizeof` behavior when an array decays to a pointer inside a function (2.7)
- The "front==rear" ambiguity in circular queues (2.22)

### Most important formulas to remember
1. **Array address:** `Base + i × size(type)`
2. **2D array (row-major):** `Base + (i×C + j) × size(type)`
3. **Circular queue full:** `(rear + 1) % MAX == front`
4. **Circular queue empty:** `front == -1` (or `count == 0`)
5. **Stack elements count:** `top + 1` (when `top` = index of top element)

---

# PART 5: Memory Tricks

- **LIFO vs FIFO:** Stack = "**S**tack of plates, **S**ame side in and out" (LIFO). Queue = "**Q**ueue at a shop, **Q**uit from the front" (FIFO).
- **Row-major formula:** Remember "**R**ow-major → **R**ow index multiplied by **C**olumns first": `(i×C + j)`. Say it as "rows times columns, plus your column."
- **Function pointer vs pointer-returning function:** "**Parentheses protect the pointer.**" If `*name` is wrapped in `( )`, it's a pointer to a function. If not wrapped, it's a function returning a pointer.
- **Postfix operand order:** "**First popped is the Second operand**" — remember "FPS" (First-Popped-Second). So for `A B -`, popped order is B then A, and the result is `A - B`.
- **Circular queue full condition:** Picture a clock — the queue is "full" the moment `rear` is *just one step behind* `front` going around the clock face: `(rear+1)%MAX == front`.
- **Reversing a linked list:** Think of it as "**passing a baton**" — you always carry `prev`, hand it to `curr`, and step forward together, but you must **grab `next` before you let go**, or you lose the rest of the runners (list).
- **Static variable persistence:** "**Static = sticky**" — its value sticks around between function calls, unlike a normal local variable which resets each time.
- **Never return address of a local variable:** "**Local dies at the door**" — once the function returns (exits the door), a plain local variable's memory is no longer guaranteed to be yours.
- **Dequeue restriction types:** "**Input restricted = insertion restricted**" (only one end for insertion); "**Output restricted = deletion (output) restricted**" (only one end for deletion). The word before "restricted" tells you *which operation* is limited.

---

# PART 6: One-Page Revision Sheet

### C Fundamentals
- `static` local variable: keeps value across calls; initializes only once.
- Uninitialized local variables hold **garbage**, not 0.
- `do...while` always runs **at least once**; `for`/`while` check condition first.
- `enum {A,B,C}` → A=0,B=1,C=2 by default; custom start value shifts subsequent members upward from it.
- Bit field: `type name : bits;` inside struct — cannot take its address (`&`).
- Function pointer: `returnType (*fp)(paramTypes);` — parentheses mandatory around `*fp`.
- Function returning pointer: `returnType *func(params);` — **never** return address of a plain local variable (undefined behavior); safe to return `static`, `malloc`-ed, or externally-owned addresses.

### Arrays
- Address of `arr[i]` = `Base + i × size(type)`
- 2D row-major: Address of `arr[i][j]` = `Base + (i×C + j) × size(type)`
- Array decays to pointer to first element in most expressions.
- `sizeof(array)` = full size; `sizeof(decayed pointer param)` = pointer size only.
- No automatic bounds checking in C.

### Linked Lists
| Structure | Access | Insert at Front | Extra Memory |
|---|---|---|---|
| Array | O(1) | O(n) | None |
| Singly Linked List | O(n) | O(1) | 1 pointer/node |
| Doubly Linked List | O(n) | O(1) | 2 pointers/node |

- Sorted linked lists: insertion/search/deletion = **O(n)**; binary search is **impossible** (no random access).
- Reversal (iterative): 3 pointers `prev, curr, next`; save `next` **before** breaking the link; O(n) time, O(1) space; update `head = prev` at the end.
- Polynomial: node = (coeff, expo); addition = merge sorted lists by exponent, combine equal exponents, drop zero-coefficient results.
- Array-based (index) linked list needs a **free list** to track unused slots; still O(n) sequential traversal, not random access.

### Stack
- `top == -1` → empty (common convention); `top == MAX-1` → full.
- Push: check overflow → **increment top** → store.
- Pop: check underflow → **read value** → **decrement top**.
- Elements count = `top + 1`.
- Two stacks in one array: grow from **opposite ends**, collide when `top1+1==top2` — fully utilizes space (better than fixed splitting).

### Queue
- Naive linear array queue wastes space once `rear` hits array end.
- Circular queue: `rear=(rear+1)%MAX`, `front=(front+1)%MAX`.
- **Full:** `(rear+1)%MAX == front` (sacrificed-slot method) — OR use a `count` variable.
- `front==rear` is ambiguous (empty vs full) unless resolved by one of the above methods.
- Dequeue = insertion/deletion at **both** ends. Input-restricted = insert at 1 end only; Output-restricted = delete at 1 end only.
- Priority Queue: removes highest/lowest priority first, not FIFO order; Binary Heap gives O(log n) insert & extract (best general-purpose choice).

### Infix / Postfix / Prefix
- Postfix: operator **after** operands; evaluate **left→right**; pop 2 values — **first popped = second operand** (`op1 op op2`).
- Prefix: operator **before** operands; evaluate **right→left**.
- Infix→Postfix: use a stack for operators; pop to output while stack-top has higher/equal precedence (respecting associativity); push `(` on stack, pop until `(` on seeing `)`.

### Top Traps to Remember
1. Returning address of a local variable → undefined behavior.
2. `sizeof` on a decayed array pointer ≠ full array size.
3. Postfix operand order: first popped is the second operand, not the first.
4. `front == rear` ambiguity in circular queues (empty vs full).
5. Off-by-one loop errors (`<` vs `<=`).
6. Forgetting to save `next` before reversing a link → list gets disconnected.
7. Splitting an array into fixed halves for two stacks wastes space — grow from both ends instead.