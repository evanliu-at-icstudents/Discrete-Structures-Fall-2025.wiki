# Friday, August 29, 2025  
## Bits  
---

### **Bit**  
**Definition**: A *bit* is a binary digit that can have only one of two values:  
- `T` (True) ≅ **1**  
- `F` (False) ≅ **0**

---

### **Bit String**  
**Definition**: A *bit string* is a sequence of zero or more bits.  
The **length** of a bit string is the number of bits in it.  

> **Example**:  
> - Bit string: `100110`  
> - Length: `6`

---

### **Bitwise Operations on Bit Strings**  
Bitwise operations can be performed on two bit strings of **equal length**.  
We apply the operation to each corresponding pair of bits.

---

#### **Bitwise AND** (`∧`)  
**Definition**: Each bit in the result is `1` **only if both** corresponding bits are `1`.  
> **Example**:  
> - `a = 100110`  
> - `b = 011110`  
> - `a ∧ b = 000110`

| **a ∧ b** | **0** | **0** | **0** | **1** | **1** | **0** |
|:--------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| a        |  1    |  0    |  0    |  1    |  1    |  0    |
| b        |  0    |  1    |  1    |  1    |  1    |  0    |

---

#### **Bitwise OR** (`∨`)  
**Definition**: Each bit in the result is `1` **if at least one** of the corresponding bits is `1`.  
> **Example**:  
> - `a = 100110`  
> - `b = 011110`  
> - `a ∨ b = 111110`

| **a ∨ b** | **1** | **1** | **1** | **1** | **1** | **0** |
|:--------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| a        |  1    |  0    |  0    |  1    |  1    |  0    |
| b        |  0    |  1    |  1    |  1    |  1    |  0    |

---

#### **Bitwise XOR** (`⊕`)  
**Definition**: Each bit in the result is `1` **if exactly one** of the corresponding bits is `1`.  
> **Example**:  
> - `a = 100110`  
> - `b = 011110`  
> - `a ⊕ b = 111000`

| **a ⊕ b** | **1** | **1** | **1** | **0** | **0** | **0** |
|:--------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| a        |  1    |  0    |  0    |  1    |  1    |  0    |
| b        |  0    |  1    |  1    |  1    |  1    |  0    |

---

#### **Bitwise NOT** (`¬`)  
**Definition**: The result is the **inverse** of each bit.  
> **Example**:  
> - `a = 100110`  
> - `¬a = 011001`

| **¬a** | **0** | **1** | **1** | **0** | **0** | **1** |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| a     |  1    |  0    |  0    |  1    |  1    |  0    |

---

### **Translating English to a logical expression
> **Example**: Today is a sunny day only if it is not raining and it is not snowing.
> p: Today is a sunny day
> q: It is raining
> r: It is snowing
> p -> (not q and not r)

>**Example**: The dog can bark or the cat can't fly.
> p: The dog can bark.
> q: The cat can fly:
> p or not q

**Note**: In english, if you were to say 'x, only if y' or 'if x, then y, then x -> y. However if you were to say 'x, if y', then y -> x.

---

### Boolean Circuits
(insert pictures of logic gates)

> **Examples**: 
> p or (not q and not r)
(insert picture of this circuit)
> p or (q and not p)
(insert picture of this circuit)

---

### Logic Puzzles
In this puzzle there is a king and a treasure.
The king has 3 trunks, each containing a message with its proposition and its truth value, but only one containing the treasure.
In which case are you certain where the treasure is?
Trunk 1: The treasure is in Trunk 3
Trunk 2: The treasure is in Trunk 3
Trunk 3: This trunk is empty

**Truth Table**:
| IT1 | IT2 | IT3 | |
|:-:|:-:|:-:|:-:|
| T | T | T | X |
| T | T | F | The treasure is in trunk 3 |
| T | F | T | X |
| T | F | F | X |
| F | T | T | X |
| F | T | F | X |
| F | F | T | The chance is 50:50 in T1 or T2 |
| F | F | F | X |

T, T, F is your answer.

**Note**: Because there are 3 independent propositions the number of rows in the Truth Table is 2^3 = 8.

---