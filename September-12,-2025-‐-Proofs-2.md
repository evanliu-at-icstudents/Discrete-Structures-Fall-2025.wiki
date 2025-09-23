# Proofs 2
*Friday, September 12, 2025*

---

## Contrapositive Proof  

- **Definition:**  
  Let p and q be propositions. Given p → q, we know that ¬q → ¬p is **logically equivalent** to p → q.  

- **Method:**  
  1. Take p → q  
  2. Construct the contrapositive ¬q → ¬p  
  3. Use a **direct proof** to prove ¬q → ¬p  

---

### Example: Contrapositive Proof  

> **Statement:** If x + y ≥ 2, then x ≥ 1 or y ≥ 1, where x, y ∈ ℝ.  

**Proof (by Contraposition):**  

1. Contrapositive: If x < 1 and y < 1, then x + y < 2  
2. Assume x < 1 and y < 1  
3. Then x + y < 1 + y < 1 + 1 = 2  
4. Therefore, x + y < 2  

Thus, the original statement is proven by contraposition.

---

## Rational Numbers  

- **Definition:**  
  A real number r is **rational** if  
  ∃p, q ∈ ℤ, q ≠ 0 such that r = p / q  

---

### Examples  

- 5 is rational since 5 = 5 / 1 (p = 5, q = 1 ∈ ℤ)  
- π is **not** rational  

---

### Example: Difference of Two Rational Numbers  

> **Statement:** The difference between two unequal rational numbers is rational.  

**Proof (Direct):**  

1. Assume x and y are two unequal rational numbers  
2. By definition:  
   - x = p₁ / q₁, y = p₂ / q₂, where p₁, p₂, q₁, q₂ ∈ ℤ, q₁ ≠ 0, q₂ ≠ 0  
3. x − y = (p₁ / q₁) − (p₂ / q₂)  
4. x − y = (p₁q₂ − q₁p₂) / (q₁q₂)  
5. Let t = q₁q₂ ⇒ t ∈ ℤ and t ≠ 0  
6. Let s = p₁q₂ − q₁p₂ ⇒ s ∈ ℤ  
7. Therefore, x − y = s / t, which is rational  

Hence, the difference of two rational numbers is rational.

---

## Proof by Contradiction  

- **Definition:**  
  To prove a statement s by contradiction:  
  1. Assume ¬s (the negation of s)  
  2. Show that this assumption leads to a contradiction (something impossible or always false)  
  3. Conclude that s must be true  

- **Note:**  
  If s = p → q, then ¬s = p ∧ ¬q  

---

### Example: √2 is Irrational  

**Proof (by Contradiction):**  

1. Assume √2 is rational  
2. Then ∃p, q ∈ ℤ, q ≠ 0 such that √2 = p / q, where p and q share no common factor  
3. Square both sides:  
   - 2 = (p / q)²  
   - 2 = p² / q²  
   - 2q² = p² ⇒ p² is even  
4. **Lemma:** If p² is even, then p is even  
   - So p is even ⇒ p = 2k for some k ∈ ℤ  
5. Substitute:  
   - 2q² = (2k)²  
   - 2q² = 4k²  
   - q² = 2k² ⇒ q² is even ⇒ q is even  
6. Hence, both p and q are even — contradicts the assumption that p and q share no common factor  

Therefore, √2 cannot be rational.  

---

### Summary
- Contrapositive Proof
- Rational Numbers
- Proof by Contradiction

---