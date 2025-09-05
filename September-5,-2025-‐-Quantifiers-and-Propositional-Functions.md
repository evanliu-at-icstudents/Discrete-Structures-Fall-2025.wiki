# Quantifiers and Propositional Functions  
*Friday, September 5, 2025*

---

## Propositional Functions  

- A **propositional function** is a statement involving one or more **variables**.  
- It is **not** inherently true or false until the variables are given specific values.  
- It consists of:
  - A **variable** (e.g., *y*)  
  - A **predicate** (e.g., *y* ≤ 3)

> **Example**:  
> - *y* ≤ 3: Not a proposition on its own.  
> - Create propositional function: *p(y): y ≤ 3*  
> - Then:  
>   - *p(2)* → True  
>   - *p(-10)* → True  
>   - *p(93)* → False  

> [!Note]  
> Not all expressions with variables are propositional functions.  
> Example: *f(x) = x²* is **not** a propositional function.

---

## Program Logic (Pre/Post Conditions)  

> ### Example 1  
> **Precondition**: i = 1  
> ```text
> for i = 1 to 5
>     print i
> ```  
> **Postcondition**: i = 6
  
> ### Example 2  
> **Precondition**: i = 1  
> ```text
> while i < 5
>     print i
>     i++
> ```  
> **Postcondition**: i ≥ 5

---

## Quantifiers  

### Universal Quantifier  

- Denoted: ∀x P(x)  
- Meaning: "P(x) is true for **all** values of x in the domain."

### Existential Quantifier  

- Denoted: ∃x P(x)  
- Meaning: "There exists **at least one** x in the domain such that P(x) is true."  

- "Such that" is abbreviated: **s.t.**

> **Example**  
> Domain: Students in CS 2210  
> Predicate: p(x) = "x did quiz 1"  
> - p(John) → John did quiz 1  
> - ∃x p(x) → At least one student did quiz 1 → **True**  
> - ∀x p(x) → All students did quiz 1 → **False** if not everyone raised their hand  

---

## Negating Quantifiers  

- ¬∃x P(x) ≡ ∀x ¬P(x)  
- ¬∀x P(x) ≡ ∃x ¬P(x)

> **Example**  
> Statement: Everyone in CS 2210 took Calc 1  
> - p(x) = "x took Calc 1"  
> - Domain: Students in CS 2210  
> - ∀x p(x)  
> - ¬∀x p(x) → Not everyone took Calc 1  
> - ∃x ¬p(x) → There exists a student who **did not** take Calc 1  
> These two are logically equivalent.

---

## Precedence of Quantifiers  

- Quantifiers (∀, ∃) have **higher precedence** than logical connectives (∧, ∨, →, etc.)  

> [!Note]  
> ∀x (p(x)) ∧ q(x) ≡ (∀x p(x)) ∧ q(x)  
> **Not** equivalent to ∀x (p(x) ∧ q(x))

---

## De Morgan’s Laws for Quantifiers  

| Expression             | Equivalent Form        |
|-----------------------|------------------------|
| ¬∃x P(x)              | ∀x ¬P(x)               |
| ¬∀x P(x)              | ∃x ¬P(x)               |

---

## Implication and Quantifier Negation  

> **Example**  
> ¬∀x (P(x) → Q(x))  
> ≡ ∃x ¬(P(x) → Q(x))  
> ≡ ∃x (P(x) ∧ ¬Q(x))

---

## Nested Quantifiers  

- **Nested quantifiers** describe propositions involving multiple variables.

> **Example**  
> ∀x ∀y ((x + y)² = x² + 2xy + y²)  
> - Proposition: Always true for all real x and y  

> **Example**  
> ∀x ∃y (x + y = 8)  
> - For any x, there exists a y such that x + y = 8 → **True**

---