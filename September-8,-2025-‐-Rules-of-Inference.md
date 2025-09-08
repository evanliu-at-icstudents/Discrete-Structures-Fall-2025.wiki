# Nested Quantifiers and Rules of Inference  
*Monday, September 8, 2025*

---

## Nested Quantifiers  

- Quantifiers of different types **are not commutative**; the order matters.  

> **Examples:**  
> 1. ∀x ∃y (x = y²)  
> - "For all x, there exists y such that x = y²."  
> - **False**: Negative x values have no real y satisfying x = y².  

> 2. ∃x ∀y (x = y²)  
> - "There exists an x such that for all y, x = y²."  
> - **False**: No single x equals y² for every y (since y² varies).  

> 3. ∀y ∃x (x = y²)  
> - "For all y, there exists x such that x = y²."  
> - **True**: For any y, choose x = y².

---

## More Examples  

- ∃x ∀y (x = x * y)  
- True, because x = 0 satisfies this for all y: 0 = 0 * y

---

## Translating English Statements to Propositional Logic  

> **Example:** "Sum of two negative numbers is negative."  

- Variables: x, y  
- Predicates: x < 0, y < 0  
- Logical form:  
  > ∀x ∀y ((x < 0 ∧ y < 0) → (x + y < 0))

---

## Negation of Nested Quantifiers  

Given:  
> p = ∃x ∀y ∃z (P(x,q) ∧ q(y,z))

Negation of p:  
> ¬p = ¬∃x ∀y ∃z (P(x,q) ∧ q(y,z))  
> = ∀x ¬∀y ∃z (P(x,q) ∧ q(y,z))  
> = ∀x ∃y ¬∃z (P(x,q) ∧ q(y,z))  
> = ∀x ∃y ∀z ¬(P(x,q) ∧ q(y,z))  
> = ∀x ∃y ∀z (¬P(x,q) ∨ ¬q(y,z))

---

## Rules of Inference for Propositions  

| Premises                    | Conclusion             | Name                    |
|----------------------------|-----------------------|-------------------------|
| p → q, p                   | q                     | Modus Ponens            |
| p → q, ¬q                  | ¬p                    | Modus Tollens           |
| p → q, q → r               | p → r                  | Hypothetical Syllogism  |
| p ∨ q, ¬p                  | q                     | Disjunctive Syllogism   |
| p                          | p ∨ q                  | Addition                |
| p ∧ q                      | p                     | Simplification          |
| p, q                       | p ∧ q                  | Conjunction             |
| p ∨ q, ¬p ∨ r              | q ∨ r                  | Resolution              |

---

## Definitions  

- **Argument**: A set of propositions where all except the last are called **premises**, and the last is the **conclusion**.

---

## Example Argument  

Tony is either a CS or Math major. Tony is not a CS major. If Tony is a math major, then Tony likes logic.

- Let:  
  p: Tony is a CS major  
  q: Tony is a Math major  
  r: Tony likes logic  

- Premises:  
  1. p ∨ q  
  2. ¬p  
  3. q → r

- Derivations:  
  From (1) and (2):  
  > p ∨ q, ¬p ⟹ q

  From (3) and q:  
  > q, q → r ⟹ r

---

## Rules of Inference for Quantified Statements  

| Premise                      | Conclusion                | Name                    |
|-----------------------------|--------------------------|-------------------------|
| ∀x P(x)                      | P(c) (for arbitrary c)    | Universal Instantiation  |
| P(c) (arbitrary c)            | ∀x P(x)                  | Universal Generalization |
| ∃x P(x)                      | P(c) (some element c)     | Existential Instantiation|
| P(c) (some element c)         | ∃x P(x)                  | Existential Generalization|

---
