# Sets 3
*Monday, September 22, 2025*

---

## Disjoint Sets  

- **Definition:**  
  Sets A and B are disjoint if \(A \cap B = \emptyset\) (no common elements).  

- **Example:**  
  - A = {1,2,3}, B = {4,9}  
  - A ∩ B = ∅ → A and B are disjoint  

- **Note:**  
  - ∅ ≠ {∅}  
    - |∅| = 0  
    - |{∅}| = 1  

---

## Proofs Involving Sets  

- **Equality of Sets:**  
  To prove \(A = B\), show ∀x, \(x ∈ A ↔ x ∈ B\)  

- **Example:** Prove \(A \setminus B = A ∩ \overline{B}\)  

1. **Left ⊆ Right:**  
   - Let x ∈ A \ B  
   - By definition of difference: x ∈ A and x ∉ B  
   - By definition of complement: x ∈ \(\overline{B}\)  
   - By definition of intersection: x ∈ A ∩ \(\overline{B}\)  

2. **Right ⊆ Left:**  
   - Let x ∈ A ∩ \(\overline{B}\)  
   - By definition of intersection: x ∈ A and x ∈ \(\overline{B}\) → x ∉ B  
   - By definition of difference: x ∈ A \ B  

- **Conclusion:**  
  A \ B = A ∩ \(\overline{B}\)  

- **Note:**  
  If a proof involves A ∪ B, you must check both cases: x ∈ A or x ∈ B.  

---

## Representing Sets  

- For finite sets, elements can be represented in **arbitrary order**.  
- **Example:**  
  - Universe U = {a,b,c,d} → indices 0,1,2,3  
  - A = {a,c} → 1010 (binary string)  
  - B = {a,d} → 1001  
  - Operations:  
    - A ∪ B = 1011 → {a,c,d}  
    - A ∩ B = 1000 → {a}  

---

## Functions  

- **Definition:**  
  Let A and B be non-empty sets. A function f: A → B assigns **exactly one element of B to each element of A**.  

- **Terminology:**  
  - A = domain  
  - B = codomain (range)  
  - f(a) = b, where b is unique  

- **Examples:**  
  - f: Student → GPA (Domain: students, Codomain: GPA ∈ [0,4])  
  - f(x) = x², x ∈ ℝ → Domain: ℝ, Codomain: ℝ⁺  

- **Operations on functions:**  
  - (f₁ + f₂)(x) = f₁(x) + f₂(x)  
  - (f₁ * f₂)(x) = f₁(x) * f₂(x)  
  - Example: f₁(x) = x², f₂(x) = −2x + 1 → (f₁ + f₂)(x) = x² − 2x + 1 = (x−1)²  

---

### One-to-One Functions (Injection)  

- f: A → B is **one-to-one** if f(a) = f(b) → a = b  
- Every element in A maps to a **unique image** in B  

---

### Onto Functions (Surjection)  

- f: A → B is **onto** if ∀b ∈ B, ∃a ∈ A such that f(a) = b  
- Example:  
  - Domain ℝ, Range ℝ, f(x) = x² → Not 1-1 (f(2)=f(−2)), Not onto (no x satisfies f(x)=−1)  
  - Domain ℝ, Range ℝ⁺, f(x) = x² → Not 1-1, but Onto  
  - Domain ℝ⁺, Range ℝ⁺, f(x) = x² → 1-1 and onto  

---

### Bijection  

- f: A → B is a **bijection** if it is both **1-1** and **onto**  
- Example: f(x) = 3x + 5, f: ℝ → ℝ → 1-1 and onto → bijection  

---

### Monotonic Functions  

- **Increasing:** f(x) < f(y) whenever x < y  
- **Decreasing:** f(x) > f(y) whenever x < y  

---

## Summary
- Disjoint Sets
- Set Proofs
- Representations
- Functions  

---