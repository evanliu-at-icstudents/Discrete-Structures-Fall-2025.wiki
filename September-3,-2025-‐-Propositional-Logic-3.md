# Wednesday, September 3, 2025  
## Propositional Logic 3
---

### **Compound Propositions**  
**Definitions**:  
- A **tautology** is a compound proposition that is always true.  
- A **contradiction** is a compound proposition that is always false.  
- A proposition is **satisfiable** if there is at least one assignment that makes it true.  
- A proposition is **unsatisfiable** if it is false for every assignment.

---

### **Logically Equivalent Propositions**  
**Definition**: Let `p` and `q` be propositions. `p` and `q` are **logically equivalent**, denoted `p ≡ q`, if `p ↔ q` is a tautology.

> **Example**: Is `(p ∧ ¬q) ∧ r` logically equivalent to `(p ∧ r) ∧ ¬q`?  
> Check if `((p ∧ ¬q) ∧ r) ↔ ((p ∧ r) ∧ ¬q)` is a tautology.

**Truth Table**:
| `p` | `q` | `r` | `¬q` | `p ∧ ¬q` | `(p ∧ ¬q) ∧ r` | `p ∧ r` | `(p ∧ r) ∧ ¬q` | (1) ↔ (2) |
|:--:|:--:|:--:|:--:|:--------:|:----------------:|:-------:|:----------------:|:------:|
| T  | T  | T  |  F |    F     |        F         |    T    |        F         |   T    |
| T  | T  | F  |  F |    F     |        F         |    F    |        F         |   T    |
| T  | F  | T  |  T |    T     |        T         |    T    |        T         |   T    |
| T  | F  | F  |  T |    T     |        F         |    F    |        F         |   T    |
| F  | T  | T  |  F |    F     |        F         |    F    |        F         |   T    |
| F  | T  | F  |  F |    F     |        F         |    F    |        F         |   T    |
| F  | F  | T  |  T |    F     |        F         |    F    |        F         |   T    |
| F  | F  | F  |  T |    F     |        F         |    F    |        F         |   T    |

Since the final column is all `T`, the two expressions are logically equivalent.

---

### **De Morgan’s Laws**  
**Definitions**:  
- `¬(p ∧ q)` ≡ `¬p ∨ ¬q`  
- `¬(p ∨ q)` ≡ `¬p ∧ ¬q`

> **Example**: *x* is an integer and *x < 4*  
> Negated: *x is not an integer or x ≥ 4*

> **Proof**: Show `¬(p ∨ q)` ≡ `¬p ∧ ¬q`

**Truth Table**:
| `p` | `q` | `p ∨ q` | `¬(p ∨ q)` | `¬p` | `¬q` | `¬p ∧ ¬q` | (1) ↔ (2) |
|:--:|:--:|:--------:|:-----------:|:----:|:----:|:----------:|:------------:|
| T  | T  |    T     |      F      |  F   |  F   |     F      |      T       |
| T  | F  |    T     |      F      |  F   |  T   |     F      |      T       |
| F  | T  |    T     |      F      |  T   |  F   |     F      |      T       |
| F  | F  |    F     |      T      |  T   |  T   |     T      |      T       |

It's a tautology, so `¬(p ∨ q)` ≡ `¬p ∧ ¬q`.

---

### **Logical Equivalences (Summary Table)**

| **Equivalence** | **Name** |
|------------------|------------|
| `p ∧ T ≡ p`, `p ∨ F ≡ p` | Identity Laws |
| `p ∧ F ≡ F`, `p ∨ T ≡ T` | Domination Laws |
| `p ∧ p ≡ p`, `p ∨ p ≡ p` | Idempotent Laws |
| `¬(¬p) ≡ p` | Double Negation Law |
| `p ∨ q ≡ q ∨ p`, `p ∧ q ≡ q ∧ p` | Commutative Laws |
| `(p ∨ q) ∨ r ≡ p ∨ (q ∨ r)`, `(p ∧ q) ∧ r ≡ p ∧ (q ∧ r)` | Associative Laws |
| `p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r)` | Distributive Law |
| `p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r)` | Distributive Law |
| `¬(p ∨ q) ≡ ¬p ∧ ¬q`, `¬(p ∧ q) ≡ ¬p ∨ ¬q` | De Morgan’s Laws |
| `p ∨ (p ∧ q) ≡ p`, `p ∧ (p ∨ q) ≡ p` | Absorption Laws |
| `p ∨ ¬p ≡ T`, `p ∧ ¬p ≡ F` | Negation Laws |
| `p → q ≡ ¬p ∨ q` | Implication Law |
| `p ↔ q ≡ (p ∧ q) ∨ (¬p ∧ ¬q)` | Biconditional Law |
| `¬(p → q) ≡ p ∧ ¬q` | Negation of Implication |
| `p ↔ q ≡ ¬p ↔ ¬q` | Negation of Biconditional |
| `p → q ≡ ¬q → ¬p` | Contrapositive Law |

---

### **Worked Example with Equivalences**  

> **Example**: Show that `(¬p ∧ (p ∨ q)) → q` is a tautology using logical equivalences.

| **Step** | **Reason** |
|:--------:|:-----------|
| `(¬p ∧ (p ∨ q)) → q` | Given |
| `((¬p ∧ p) ∨ (¬p ∧ q)) → q` | Distributive Laws |
| `(F ∨ (¬p ∧ q)) → q` | Negation Laws |
| `(¬p ∧ q) → q` | Identity Laws |
| `¬(¬p ∧ q) ∨ q` | Implication Law |
| `(p ∨ ¬q) ∨ q` | De Morgan's Laws |
| `(p ∨ (¬q ∨ q)` | Associative Laws |
| `(p ∨ T)` | Negation Laws |
| `T` | Domination Laws |

`(¬p ∧ (p ∨ q)) ≡ T` therefore, the expression is a tautology.

---

### **Negation of Implications**  
**Key Forms**:
- `¬(p → q)` ≡ `p ∧ ¬q`  
  > *If today is Monday, then it rains.*  
  > *Today is Monday, and it doesn't rain.* ← Negation of implication

- `¬(p ↔ q)` ≡ `p ↔ ¬q`  
  > Useful for flipping truth values while keeping equivalence patterns.

---
