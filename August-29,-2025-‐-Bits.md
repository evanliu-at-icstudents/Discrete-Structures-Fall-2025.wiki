# Friday, August 29, 2025  
## Bits  
---

### **Bit**  
**Definition**: A *bit* is a binary digit that can have only one of two values:  
- `T` (True) is represented by **1**  
- `F` (False) is represented by **0**

---

### **Bit String**  
**Definition**: A *bit string* is a sequence of zero or more bits. The **length** of a bit string is the number of bits it contains.

> **Example**:  
> * Bit string: `100110`  
> * Length: `6`

---

### **Bitwise AND** (`a ∧ b`)  
**Definition**: Each bit in the result is `1` **only if both** corresponding bits are `1`.

> **Example**:  
> * `a = 100110`  
> * `b = 011110`  
> * `a ∧ b = 000110`

**Evaluation**:  
| `a` | `b` | `a ∧ b` |
|:--:|:--:|:--------:|
|  1 |  0 |     0    |
|  0 |  1 |     0    |
|  0 |  1 |     0    |
|  1 |  1 |     1    |
|  1 |  1 |     1    |
|  0 |  0 |     0    |

---

### **Bitwise OR** (`a ∨ b`)  
**Definition**: Each bit in the result is `1` **if at least one** of the corresponding bits is `1`.

> **Example**:  
> * `a = 100110`  
> * `b = 011110`  
> * `a ∨ b = 111110`

**Evaluation**:  
| `a` | `b` | `a ∨ b` |
|:--:|:--:|:--------:|
|  1 |  0 |     1    |
|  0 |  1 |     1    |
|  0 |  1 |     1    |
|  1 |  1 |     1    |
|  1 |  1 |     1    |
|  0 |  0 |     0    |

---

### **Bitwise XOR** (`a ⊕ b`)  
**Definition**: Each bit in the result is `1` **if exactly one** of the corresponding bits is `1`.

> **Example**:  
> * `a = 100110`  
> * `b = 011110`  
> * `a ⊕ b = 111000`

**Evaluation**:  
| `a` | `b` | `a ⊕ b` |
|:--:|:--:|:--------:|
|  1 |  0 |     1    |
|  0 |  1 |     1    |
|  0 |  1 |     1    |
|  1 |  1 |     0    |
|  1 |  1 |     0    |
|  0 |  0 |     0    |

---

### **Bitwise NOT** (`¬a`)  
**Definition**: Each bit in the result is the **inverse** of the original bit (1 becomes 0, 0 becomes 1).

> **Example**:  
> * `a = 100110`  
> * `¬a = 011001`

**Evaluation**:  
| `a` | `¬a` |
|:--:|:----:|
|  1 |   0  |
|  0 |   1  |
|  0 |   1  |
|  1 |   0  |
|  1 |   0  |
|  0 |   1  |

---

### **Translating English to Logical Expressions**  
Convert ordinary English statements into symbolic logic expressions using propositional variables.

> **Example 1**:  
> "Today is a sunny day only if it is not raining and it is not snowing."  
> Let:  
> `p`: Today is a sunny day  
> `q`: It is raining  
> `r`: It is snowing  
> Translation: `p ⇒ (¬q ∧ ¬r)`

> **Example 2**:  
> "The dog can bark or the cat can't fly."  
> Let:  
> `p`: The dog can bark  
> `q`: The cat can fly  
> Translation: `p ∨ ¬q`

**Note**:  
- "`x` only if `y`" translates to: `x ⇒ y`  
- "`x` if `y`" translates to: `y ⇒ x`

---

### **Boolean Circuits**  
Boolean circuits use logic gates to represent logical expressions physically.
  
![Logic Gates](https://github.com/evanliu-at-icstudents/Discrete-Structures-Fall-2025/blob/main/Logicgates.png)

> **Example 1**:  
> Expression: `p ∨ (¬q ∧ ¬r)`  
>  
> ![Circuit 1](https://github.com/evanliu-at-icstudents/Discrete-Structures-Fall-2025/blob/main/Circuit1.png)
  
> **Example 2**:  
> Expression: `p ∨ (q ∧ ¬p)`  
>  
> ![Circuit 2](https://github.com/evanliu-at-icstudents/Discrete-Structures-Fall-2025/blob/main/Circuit2.png)

---

### Logic Puzzles
In this puzzle there is a king and a treasure.  
The king has 3 trunks, each containing a message with its proposition and its truth value, but only one containing the treasure. In which case are you certain where the treasure is?  
* Trunk 1: The treasure is in Trunk 3  
* Trunk 2: The treasure is in Trunk 3  
* Trunk 3: This trunk is empty  

**Truth Table**:
| IT1 | IT2 | IT3 | |
|:-:|:-:|:-:|:-:|
| T | T | T | X |
| T | T | F | The treasure is in T3 |
| T | F | T | X |
| T | F | F | X |
| F | T | T | X |
| F | T | F | X |
| F | F | T | The chance is 50:50 in T1 or T2 |
| F | F | F | X |

T, T, F is your answer.

**Note**: Because there are 3 independent propositions, the number of rows in the Truth Table is 2^3 = 8.  
**Another Note**: Look at the different puzzles in the textbook and remember their solutions.

---