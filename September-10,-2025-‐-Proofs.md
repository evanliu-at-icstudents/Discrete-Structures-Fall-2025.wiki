# Proofs
*Wednesday, September 10, 2025*

---

## Valid Argument  

- **Definition:**  
  An argument is **valid** if the **conclusion must follow** from the premises.  

---

### Example 1  

> **Premises:**  
> 1. ∀x (c(x) → p(x)) — Every computer science major has a PC.  
> 2. ¬p(Ralph) — Ralph does not have a PC.  

Where:  
- **p(x):** x has a PC  
- **c(x):** x is a computer science major  

---

**Derivation:**  

- From c(Ralph) → p(Ralph) and ¬p(Ralph)  
- Conclude ¬c(Ralph) (**Modus Tollens**)  

**Valid Argument**

---

### Invalid Conclusion  

- Cannot conclude c(Ann) just because p(Ann) (Ann has a PC).  
- Since c(Ann) → p(Ann) can be true whether c(Ann) is true or false, we **cannot deduce** c(Ann).  

---

### Example 2  

> "Reading textbooks helps understand material better. All students read textbooks. Therefore, reading **or** practicing textbooks helps understand material better."

Let:  
- r(x): x reads textbooks  
- u(x): x understands material better  
- p(x): x practices textbooks  

**Premises:**  
1. r(x) → u(x)  
2. ∀x r(x)  

**Conclusion:**  
- (p(x) ∨ r(x)) → u(x) — **Valid**  
  - Because `x ∨ T ≡ T` (Logical equivalence)  

However:  
- (p(x) ∧ r(x)) → u(x) — **Not valid** (too restrictive)  

---

**Important:**  
Without stating ∀x(s(x)) ("Everyone is a student"), some arguments may not be valid.

---

## Proofs  

| Term        | Definition |
|-------------|-----------|
| **Theorem** | A statement that is proven to be true |
| **Axiom**   | A statement that is assumed to be true |
| **Lemma**   | A minor result used to prove larger theorems |
| **Corollary** | A short result that follows from a larger theorem |
| **Conjecture** | A statement believed to be true but unproven |
| **Proof**   | A sequence of valid arguments |

---

## Even and Odd Numbers  

- **Definition (Even):**  
  A number is even if it can be written as n = 2k, where k ∈ ℤ  

- **Definition (Odd):**  
  A number is odd if it can be written as n = 2k + 1, where k ∈ ℤ  

---

### Examples  

- 4 = 2×2 (even)  
- 5 = 2×2 + 1 (odd)  
- −17 = 2×(−9) + 1 (odd)  
- −32 = 2×(−16) (even)

---

### Why k ∈ ℤ Is Important  

If k were not an integer (e.g., k = 2.5):  
> 5 = 2×2.5 ⇒ 5 would be "even," which is false.  

Thus, k ∈ ℤ must be stated in a proof.

---

## Direct Proof  

- **Definition:**  
  To prove "if p, then q":  
  1. **Assume p is true**  
  2. Use valid arguments to show q must be true  

---

### Example: Sum of Two Odd Integers Is Even  

> **Statement:** If x is odd and y is odd, then x + y is even.

**Proof:**  

1. Assume x and y are odd  
2. ∃k₁ ∈ ℤ such that x = 2k₁ + 1  
3. ∃k₂ ∈ ℤ such that y = 2k₂ + 1  
4. x + y = (2k₁ + 1) + (2k₂ + 1)  
5. x + y = 2k₁ + 2k₂ + 2  
6. x + y = 2(k₁ + k₂ + 1)  
7. Let t = k₁ + k₂ + 1 → t ∈ ℤ  
8. x + y = 2t → x + y is even

---

### Notes  

**Things You Can't Do:**  
- Say x = 2k and y = 2k (would imply x = y)  
- Say x = 2k + 1 and y = 2k (would imply x = y + 1, not generally true)  

**Things You Should Do:**  
- Start with "Assume"  
- Use definitions (even, odd, etc.)  
- Explicitly state k ∈ ℤ  

### Remark  

2k − 1 being odd requires proof; we only know 2k + 1 is odd by definition.

---

### Summary
- Valid Arguments
- Proofs
- Direct Proof

---