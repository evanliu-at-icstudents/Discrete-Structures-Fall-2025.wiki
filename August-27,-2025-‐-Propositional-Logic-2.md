# Propositional Logic 2  
*Wednesday, August 27, 2025*  

---

## Exclusive Or (XOR)  

**Definition**:  
Let `p` and `q` be propositions. The **exclusive or**, denoted `p ⊕ q`, is the statement:  
> “`p` or `q`, but not both.”  

It is true when exactly one of `p` or `q` is true.  

> [!example] Example  
> - `p`: Today is Monday  
> - `q`: Today is Wednesday  
> - `p ⊕ q`: Today is Monday or Wednesday, but not both → true if only one is true  

| `p` | `q` | `p ⊕ q` |
| :-: | :-: | :-----: |
|  F  |  F  |    F    |
|  F  |  T  |    T    |
|  T  |  F  |    T    |
|  T  |  T  |    F    |

---

## Conditional (If–Then)  

**Definition**:  
Let `p` and `q` be propositions. The **conditional**, denoted `p → q`, is the statement:  
> “If `p`, then `q`.”  

It is false only when `p` is true and `q` is false.  

> [!example] Examples  
> - If it rains, then I take an umbrella → `rain → umbrella`  
> - I stay home if I am sick → `sick → home`  
> - If I am sick, then I stay home → `sick → home`  

| `p` | `q` | `p → q` |
| :-: | :-: | :-----: |
|  T  |  T  |    T    |
|  T  |  F  |    F    |
|  F  |  T  |    T    |
|  F  |  F  |    T    |

---

## Inverse, Converse, and Contrapositive  

For a conditional `p → q`:  

- **Inverse**: `¬p → ¬q`  
- **Converse**: `q → p`  
- **Contrapositive**: `¬q → ¬p`  

> [!example] Example  
> - Original: If you study, then you will do well (`study → do well`)  
> - Inverse: If you don’t study, then you won’t do well (`¬study → ¬do well`)  
> - Converse: If you do well, then you studied (`do well → study`)  
> - Contrapositive: If you don’t do well, then you didn’t study (`¬do well → ¬study`)  

| `p` | `q` | `p → q` | `¬p` | `¬q` | `¬q → ¬p` | `q → p` | `¬p → ¬q` |
| :-: | :-: | :-----: | :--: | :--: | :-------: | :-----: | :-------: |
|  T  |  T  |    T    |  F   |  F   |     T     |    T    |     T     |
|  T  |  F  |    F    |  F   |  T   |     F     |    T    |     T     |
|  F  |  T  |    T    |  T   |  F   |     T     |    F    |     F     |
|  F  |  F  |    T    |  T   |  T   |     T     |    T    |     T     |
|     |     |         |      |      |           |         |           |

---

## Biconditional (If and Only If)  

**Definition**:  
Let `p` and `q` be propositions. The **biconditional**, denoted `p ↔ q`, is the statement:  
> “`p` if and only if `q`.”  

It is true when both `p` and `q` have the same truth value.  

> [!example] Example  
> Today is Monday if and only if it is the first day of work.  

| `p` | `q` | `p ↔ q` |
| :-: | :-: | :-----: |
|  T  |  T  |    T    |
|  T  |  F  |    F    |
|  F  |  T  |    F    |
|  F  |  F  |    T    |

---

## Precedence of Logical Operations  

| **Precedence** | **Operation**                 |
| :------------: | ----------------------------- |
|       1        | `¬` (Negation)                |
|       2        | `∧` (Conjunction)             |
|       3        | `∨` (Disjunction)             |
|       4        | `→`, `↔` (Conditional, Biconditional) |

---

## Example Proposition  

**Expression**: `(p ∧ ¬q) ∨ (¬p → q)`  

| `p` | `q` | `¬q` | `p ∧ ¬q` | `¬p` | `¬p → q` | `(p ∧ ¬q) ∨ (¬p → q)` |
| :-: | :-: | :--: | :------: | :--: | :------: | :-------------------: |
|  T  |  T  |  F   |    F     |  F   |    T     |           T           |
|  T  |  F  |  T   |    T     |  F   |    T     |           T           |
|  F  |  T  |  F   |    F     |  T   |    T     |           T           |
|  F  |  F  |  T   |    F     |  T   |    F     |           F           |

---