# Proofs 4 & Sets
*Wednesday, September 17, 2025*

---

## Proof by Cases  

- **Definition:**  
  Separate the problem into cases and prove each case individually.  

---

### Example: min(x, y) + max(x, y) = x + y  

1. **Case 1:** x > y  
   - min(x, y) = y, max(x, y) = x  
   - min(x, y) + max(x, y) = y + x = x + y  

2. **Case 2:** x < y  
   - min(x, y) = x, max(x, y) = y  
   - min(x, y) + max(x, y) = x + y  

3. **Case 3:** x = y  
   - min(x, y) = max(x, y) = x = y  
   - min(x, y) + max(x, y) = x + y  

---

## Existential Proof  

- **Definition:**  
  To prove something **exists**, you must construct or find a **witness**.  

- **Example:**  
  There exists a pair of consecutive integers such that one is a perfect square and the other is a perfect cube.  
  - Strategy: construct such a pair explicitly.

---

## Uniqueness Proof  

- **Definition:**  
  To prove something exists **and is unique**:  
  1. Show a witness exists (existential proof)  
  2. Show that if two witnesses (x, y) satisfy the property, then x = y  

---

### Example: Unique k for an Odd Integer  

> **Statement:** If n is an odd integer, then there exists a unique k such that k − 2 + k + 3 = n  

**Proof:**  

1. **Existence:**  
   - Assume n is odd → ∃k ∈ ℤ such that n = 2k + 1  
   - Then n = k − 2 + k + 3  
   - Witness k exists  

2. **Uniqueness:**  
   - Assume ∃k, l ∈ ℤ, k ≠ l such that:  
     - n = k − 2 + k + 3 = l − 2 + l + 3  
   - Then 2k + 1 = 2l + 1 → 2k = 2l → k − l = 0 → k = l  
   - Contradiction with k ≠ l → k is unique  

---

## Sets  

- **Definition:**  
  A set is an unordered collection of **distinct objects**.  

- **Notation:**  
  - a ∈ A → a belongs to A  
  - a ∉ A → a does not belong to A  

---

### Common Sets  

| Symbol | Set Description |
|--------|----------------|
| ℤ      | Integers {..., -1, 0, 1, ...} |
| ℤ⁺     | Positive integers {1, 2, ...} |
| ℕ      | Non-negative integers {0, 1, 2, ...} |
| ℚ      | Rational numbers {x = p/q | p, q ∈ ℤ, q ≠ 0} |
| ℝ      | Real numbers |
| 𝕀      | Irrational numbers |
| ℂ      | Complex numbers |

---

### Intervals  

- [x, y] → closed interval, includes x and y  
- (x, y) → open interval, excludes x and y  

---

## Equal Sets  

- **Definition:**  
  Two sets A and B are equal if they contain exactly the same elements.  

---

## Special Sets  

- **Subset:**  
  - A ⊆ B if ∀x ∈ A → x ∈ B  
  - Proper subset: A ⊂ B if A ⊆ B and A ≠ B  

- **Example:**  
  - A = {1, 2, 3, 4, 5}  
  - B = {1, 2, 3, 4, 5, 6, 7}  
  - A ⊂ B  

---

### Summary
- Proof by Cases
- Existential and Uniqueness Proofs
- Intro to Sets

---