# Proofs 3
*Monday, September 15, 2025*

---

## Contrapositive Proof Example  

> **Statement:** If p² is even, then p is even  

### Methods to Prove  

1. **Direct:** Assume p² is even, show p is even  
2. **Contrapositive:** Assume p is odd, show p² is odd  
3. **Contradiction:** Assume p² is even and p is odd, show impossibility  

---

### Proof by Contrapositive  

- Assume p is odd  
- By definition of odd: ∃k ∈ ℤ such that p = 2k + 1  
- Then:  
  p² = (2k + 1)² = 4k² + 4k + 1 = 2(k² + 2k) + 1  
- Let t = k² + 2k ⇒ t ∈ ℤ  
- So p² = 2t + 1 ⇒ **p² is odd by definition**  

**QED** — Proven by contrapositive

---

## Counterexample  

- **Definition:** To disprove a statement, it is sufficient to find **one example** where the statement fails.  

---

## Bad Proofs  

> **Example:** "Prove 2 = 1"  

1. Let a = b  
2. Multiply both sides: a² = ab  
3. Subtract b²: a² − b² = ab − b²  
4. Factor: (a − b)(a + b) = b(a − b)  
5. Divide by (a − b): a + b = b  
6. Replace b = a: 2a = a → 2 = 1  

**Bad Step:** Step 4 — dividing by (a − b) when a = b is dividing by 0, which is invalid.  

**Note:** In even/odd proofs, you may only use **addition, subtraction, multiplication, and exponentiation**, otherwise integers may be changed incorrectly.

---

## "If and Only If" (IFF) Statements  

- **Definition:**  
  To prove p ↔ q:  
  1. Prove p → q  
  2. Prove q → p  

---

### Example: 3x + 2 is even iff x + 5 is odd  

1. **Prove p → q (Contrapositive)**  

   - Statement: If x + 5 is even, then 3x + 2 is odd  
   - Assume x + 5 is even → ∃k ∈ ℤ, x + 5 = 2k  
   - x = 2k − 5  
   - 3x + 2 = 3(2k − 5) + 2 = 6k − 13 = 2(3k − 7) + 1  
   - Let t = 3k − 7 ⇒ t ∈ ℤ  
   - Hence 3x + 2 = 2t + 1 ⇒ **odd**  

2. **Prove q → p (Direct)**  

   - Statement: If x + 5 is odd, then 3x + 2 is even  
   - Assume x + 5 is odd → ∃k ∈ ℤ, x + 5 = 2k + 1  
   - x = 2k − 4  
   - 3x + 2 = 3(2k − 4) + 2 = 6k − 10 = 2(3k − 5)  
   - Let t = 3k − 5 ⇒ t ∈ ℤ  
   - Hence 3x + 2 = 2t ⇒ **even**  

---

## Exhaustive Proof  

- Works when there are **only a few cases** to check.  

### Example: Prove n² + 1 ≥ 2ⁿ for positive integers 1 ≤ n ≤ 4  

- Case n = 1: 1² + 1 = 2 ≥ 2¹ → True  
- Case n = 2: 2² + 1 = 5 ≥ 2² → True  
- Case n = 3: 3² + 1 = 10 ≥ 2³ → True  
- Case n = 4: 4² + 1 = 17 ≥ 2⁴ → True  

All cases verified ⇒ statement is true

---

### Summary
- Contrapositive
- Counterexamples
- Bad Proofs
- IFF
- Exhaustive Proofs

---