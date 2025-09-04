# Propositional Logic 3  
*Wednesday, September 3, 2025*

---

## Compound Propositions  

- A **tautology** is a compound proposition that is always true.  
- A **contradiction** is a compound proposition that is always false.  
- A proposition is **satisfiable** if there is at least one assignment that makes it true.  
- A proposition is **unsatisfiable** if it is false for every assignment.  

---

## Logically Equivalent Propositions  

**Definition**:  
Let `p` and `q` be propositions. `p` and `q` are **logically equivalent**, denoted `p ≡ q`, if `p ↔ q` is a tautology.  

> [!example] Example  
> Is `(p ∧ ¬q) ∧ r` logically equivalent to `(p ∧ r) ∧ ¬q`?  
> Check if `((p ∧ ¬q) ∧ r) ↔ ((p ∧ r) ∧ ¬q)` is a tautology.  

| `p` | `q` | `r` | `¬q` | `p ∧ ¬q` | `(p ∧ ¬q) ∧ r` | `p ∧ r` | `(p ∧ r) ∧ ¬q` | (1) ↔ (2) |
| :-: | :-: | :-: | :--: | :------: | :------------: | :-----: | :------------: | :-------: |
|  T  |  T  |  T  |  F   |    F     |       F        |    T    |       F        |     T     |
|  T  |  T  |  F  |  F   |    F     |       F        |    F    |       F        |     T     |
|  T  |  F  |  T  |  T   |    T     |       T        |    T    |       T        |     T     |
|  T  |  F  |  F  |  T   |    T     |       F        |    F    |       F        |     T     |
|  F  |  T  |  T  |  F   |    F     |       F        |    F    |       F        |     T     |
|  F  |  T  |  F  |  F   |    F     |       F        |    F    |       F        |     T     |
|  F  |  F  |  T  |  T   |    F     |       F        |    F    |       F        |     T     |
|  F  |  F  |  F  |  T   |    F     |       F        |    F    |       F        |     T     |

Since the last column is all `T`, the two expressions are logically equivalent.

---

## De Morgan’s Laws  

- `¬(p ∧ q)` ≡ `¬p ∨ ¬q`  
- `¬(p ∨ q)` ≡ `¬p ∧ ¬q`  

> [!example] Example  
> *x* is an integer and *x < 4*  
> Negated: *x is not an integer or x ≥ 4*  

**Proof**: Show `¬(p ∨ q)` ≡ `¬p ∧ ¬q`  

| `p` | `q` | `p ∨ q` | `¬(p ∨ q)` | `¬p` | `¬q` | `¬p ∧ ¬q` | (1) ↔ (2) |
| :-: | :-: | :-----: | :--------: | :--: | :--: | :-------: | :-------: |
|  T  |  T  |    T    |     F      |  F   |  F   |     F     |     T     |
|  T  |  F  |    T    |     F      |  F   |  T   |     F     |     T     |
|  F  |  T  |    T    |     F      |  T   |  F   |     F     |     T     |
|  F  |  F  |    F    |     T      |  T   |  T   |     T     |     T     |

It’s a tautology → `¬(p ∨ q)` ≡ `¬p ∧ ¬q`.

---

## Negation of Implications  

- `¬(p → q)` ≡ `p ∧ ¬q`  
  > *If today is Monday, then it rains.*  
  > Negation → *Today is Monday **and** it doesn’t rain.*  

- `¬(p ↔ q)` ≡ `p ↔ ¬q`  

---

## Logical Equivalences  

| **Equivalence**                                          | **Name**                  |
| -------------------------------------------------------- | ------------------------- |
| `p ∧ T ≡ p`, `p ∨ F ≡ p`                                 | Identity Laws             |
| `p ∧ F ≡ F`, `p ∨ T ≡ T`                                 | Domination Laws           |
| `p ∧ p ≡ p`, `p ∨ p ≡ p`                                 | Idempotent Laws           |
| `¬(¬p) ≡ p`                                              | Double Negation           |
| `p ∨ q ≡ q ∨ p`, `p ∧ q ≡ q ∧ p`                         | Commutative               |
| `(p ∨ q) ∨ r ≡ p ∨ (q ∨ r)`, `(p ∧ q) ∧ r ≡ p ∧ (q ∧ r)` | Associative               |
| `p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r)`                        | Distributive              |
| `p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r)`                        | Distributive              |
| `¬(p ∨ q) ≡ ¬p ∧ ¬q`, `¬(p ∧ q) ≡ ¬p ∨ ¬q`               | De Morgan’s               |
| `p ∨ (p ∧ q) ≡ p`, `p ∧ (p ∨ q) ≡ p`                     | Absorption                |
| `p ∨ ¬p ≡ T`, `p ∧ ¬p ≡ F`                               | Negation                  |
| `p → q ≡ ¬p ∨ q`                                         | Implication               |
| `p ↔ q ≡ (p ∧ q) ∨ (¬p ∧ ¬q)`                            | Biconditional             |
| `¬(p → q) ≡ p ∧ ¬q`                                      | Negation of Implication   |
| `p ↔ q ≡ ¬p ↔ ¬q`                                        | Negation of Biconditional |
| `p → q ≡ ¬q → ¬p`                                        | Contrapositive            |

---

## Example Proof  

> [!question] Show `(¬p ∧ (p ∨ q)) → q` is a tautology using logical equivalences.

|          **Step**           | **Reason**   |
| :-------------------------: | :----------- |
|    `(¬p ∧ (p ∨ q)) → q`     | Given        |
| `((¬p ∧ p) ∨ (¬p ∧ q)) → q` | Distributive |
|    `(F ∨ (¬p ∧ q)) → q`     | Negation     |
|       `(¬p ∧ q) → q`        | Identity     |
|       `¬(¬p ∧ q) ∨ q`       | Implication  |
|       `(p ∨ ¬q) ∨ q`        | De Morgan    |
|      `(p ∨ (¬q ∨ q))`       | Associative  |
|          `(p ∨ T)`          | Negation     |
|             `T`             | Domination   |

Therefore `(¬p ∧ (p ∨ q)) → q` is a tautology.

---
