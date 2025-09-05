# Arrays and Collections

*In this lesson we will go over arrays and important collections including ArrayLists, Stacks, and Queues.*

---

### Elements
**Definition**: An element is the value stored at a particular position within an _array_.  
> **Example**: Suppose an array of integers: [5,3,2,6], The 2nd element (index 1) in the array is 3.

---

### Arrays
**Definition**: An array is a fixed-size, ordered collection of _elements_ of the same type stored in contiguous memory locations.

> **Example**
> ```java
> int[] scores = {95, 87, 74, 100};
> System.out.println(scores[2]); // prints 74
> scores[2] = 80; // update the third element
> System.out.println(scores[2]); // prints 80
> System.out.println(scores.length); // prints 4
> ```

**Key Characteristics**:
- **Fixed Size**: Once created, the length of an array cannot be changed.
- **Indexed Access**: Elements are accessed using a zero-based index (Indices start at 0).
- **Homogeneous Data**: All elements must be of the same data type.
- **Direct Lookup**: Java can access any element immediately using its index.

> [!WARNING]  
> Accessing an index outside the valid range (`0` to `array.length - 1`) will cause a  
> `ArrayIndexOutOfBoundsException`.  
>
> **Example**:
> ```java
> int[] numbers = {1, 2, 3};
> System.out.println(numbers[3]); // ERROR: valid indices are 0,1,2
> ```

---

### Collections
> [!NOTE]  
> Collections in Java are dynamic data structures that can grow or shrink in size, unlike arrays which have a fixed length. They are part of the **Java Collections Framework (JCF)**, which provides a set of interfaces and classes for storing and manipulating groups of objects. However, even though most of these are beyond the scope of this lesson, learning them is encouraged.

**Main Interfaces in JCF**:
- **List**: Ordered, allows duplicates (e.g., `ArrayList`, `LinkedList`).
- **Set**: Unordered, unique elements only (e.g., `HashSet`, `TreeSet`).
- **Queue**: Ordered for processing, typically FIFO (e.g., `LinkedList`, `PriorityQueue`, `ArrayDeque`).
- **Map**: Key-value pairs (e.g., `HashMap`, `TreeMap`, `LinkedHashMap`).

**Diagram Placeholder:** *(Java Collections Framework hierarchy diagram)*

---

### ArrayList

```java
import java.util.ArrayList;

ArrayList<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Charlie");

System.out.println(names.get(1)); // prints Bob
names.remove("Alice"); // removes Alice
System.out.println(names); // prints [Bob, Charlie]
```

**Diagram Placeholder:** *(ArrayList growth/resizing visualization)*

---

### Stack
> [!TIP]  
> A `Stack` follows the **LIFO (Last In, First Out)** rule. Think of a stack of plates; the last plate placed is the first one taken off.

```java
import java.util.Stack;

Stack<Integer> stack = new Stack<>();
stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop()); // prints 30
System.out.println(stack.peek()); // prints 20
```

**Diagram Placeholder:** *(Stack visual with push/pop arrows)*

---

### Queue
> [!TIP]  
> A `Queue` follows the **FIFO (First In, First Out)** rule. Think of a line at the grocery store; the first person in line is the first one served.

```java
import java.util.LinkedList;
import java.util.Queue;

Queue<String> queue = new LinkedList<>();
queue.add("first");
queue.add("second");
queue.add("third");

System.out.println(queue.poll()); // prints "first"
System.out.println(queue.peek()); // prints "second"
```

**Common Implementations**:
- `LinkedList` → general-purpose, doubly linked.
- `ArrayDeque` → efficient double-ended queue.
- `PriorityQueue` → orders elements by priority instead of insertion order.

**Diagram Placeholder:** *(Queue visualization with arrows for enqueue/dequeue)*

---

> [!SUMMARY]  
> - Use **ArrayList** for lists that need to resize automatically.  
> - Use **Stack** when you need LIFO behavior.  
> - Use **Queue** when you need FIFO behavior.  
> - Arrays are still useful when working with a fixed number of elements.
