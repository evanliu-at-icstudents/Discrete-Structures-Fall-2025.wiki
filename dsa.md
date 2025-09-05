# Arrays and Collections

*In this lesson we will go over arrays and important collections including ArrayLists, Stacks, and Queues.*

---

### Elements
**Definition**: An element is the value stored at a particular position within an _array_.  
> **Example**: Suppose an array of integers: [5,3,2,6], The 2nd element (index 1) in the array is 3.

---

### Arrays
**Definition**: An array is a fixed-size, ordered collection of _elements_ of the same type stored in contiguous memory locations.

**Key Characteristics**:
- **Fixed Size**: Once created, the length of an array cannot be changed.
- **Indexed Access**: Elements are accessed using a zero-based index (Indices start at 0).
- **Homogeneous Data**: All elements must be of the same data type.
- **Efficient Lookup**: Java can access any element via index in one cycle.


> **Example**
> ```java
> int[] scores = {95, 87, 74, 100};
> System.out.println(scores[2]); // prints 74
> scores[2] = 80; // update the third element
> System.out.println(scores[2]); // prints 80
> System.out.println(scores.length); // prints 4
> ```

> [!WARNING]
> Accessing an index outside the valid range (`0` to `array.length - 1`) will cause a  
> `ArrayIndexOutOfBoundsException`.  
>
> **Example**:
> ```java
> int[] numbers = {1, 2, 3};
> System.out.println(numbers[3]); // ERROR: valid indices are 0,1,2

---



