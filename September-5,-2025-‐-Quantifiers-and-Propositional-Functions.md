# Quantifiers and Propositional Functions  
*Friday, September 5, 2025*

---

## Propositional Functions  

- A **propositional function** is a statement involving one or more **variables**.  
- It is **not** inherently true or false until the variables are given specific values.  
- It consists of:
  - A **variable** (e.g., \(y\))  
  - A **predicate** (e.g., \(y \leq 3\))

> **Example**: 
> - \(y \leq 3\): Not a proposition on its own.  
> - Create propositional function: \(p(y): y \leq 3\)  
> - Then:  
>   - \(p(2)\) → True  
>   - \(p(-10)\) → True  
>   - \(p(93)\) → False  

> **Note**  
> Not all expressions with variables are propositional functions.  
> Example: \(f(x) = x^2\) is **not** a propositional function.

---

## Program Logic (Pre/Post Conditions)  

> ### Example 1  
> **Precondition**: \(i = 1\)  
> ```text
> for i = 1 to 5
>     print i
> ```  
> **Postcondition**: \(i = 6\)
  
> ### Example 2  
> **Precondition**: \(i = 1\)  
> ```text
> while i < 5
>     print i
>     i++
> ```  
> **Postcondition**: \(i \geq 5\)

---

## Quantifiers  

### Universal Quantifier  

- Denoted: \(\forall x\, P(x)\)  
- Meaning: "\(P(x)\) is true for **all** values of \(x\) in the domain."

### Existential Quantifier  

- Denoted: \(\exists x\, P(x)\)  
- Meaning: "There exists **at least one** \(x\) in the domain such that \(P(x)\) is true."  

- "Such that" is abbreviated: **s.t.**

> **Example**  
> Domain: Students in CS 2210  
> Predicate: \(p(x) = \text{"}x \text{ did quiz 1"}\)  
> - \(p(\text{John})\) → John did quiz 1  
> - \(\exists x\, p(x)\) → At least one student did quiz 1 → **True**  
> - \(\forall x\, p(x)\) → All students did quiz 1 → **False** if not everyone raised their hand  

---

## Negating Quantifiers  

- \(\neg \exists x\, P(x) \equiv \forall x\, \neg P(x)\)  
- \(\neg \forall x\, P(x) \equiv \exists x\, \neg P(x)\)

> **Example**  
> Statement: Everyone in CS 2210 took Calc 1  
> - \(p(x) = \text{"}x \text{ took Calc 1"}\)  
> - Domain: Students in CS 2210  
> - \(\forall x\, p(x)\)  
> - \(\neg \forall x\, p(x)\) → Not everyone took Calc 1  
> - \(\exists x\, \neg p(x)\) → There exists a student who **did not** take Calc 1  
> These two are logically equivalent.

---

## Precedence of Quantifiers  

- Quantifiers (\(\forall\), \(\exists\)) have **higher precedence** than logical connectives (\(\wedge\), \(\vee\), \(\to\), etc.)  

> **Note**  
> \(\forall x\, (p(x)) \wedge q(x) \equiv (\forall x\, p(x)) \wedge q(x)\)  
> **Not** equivalent to \(\forall x\, (p(x) \wedge q(x))\)

---

## De Morgan’s Laws for Quantifiers  

| Expression                  | Equivalent Form                |
|----------------------------|--------------------------------|
| \(\neg \exists x\, P(x)\)    | \(\forall x\, \neg P(x)\)         |
| \(\neg \forall x\, P(x)\)    | \(\exists x\, \neg P(x)\)         |

---

## Implication and Quantifier Negation  

> **Example**  
> \[
> \neg \forall x\, (P(x) \to Q(x)) \equiv \exists x\, \neg (P(x) \to Q(x)) \equiv \exists x\, (P(x) \wedge \neg Q(x))
> \]

---

## Nested Quantifiers  

- **Nested quantifiers** describe propositions involving multiple variables.

> **Example**  
> \[
> \forall x \forall y\, ((x + y)^2 = x^2 + 2xy + y^2)
> \]  
> - Proposition: Always true for all real \(x\) and \(y\)  

> **Example**  
> \[
> \forall x \exists y\, (x + y = 8)
> \]  
> - For any \(x\), there exists a \(y\) such that \(x + y = 8\) → **True**
