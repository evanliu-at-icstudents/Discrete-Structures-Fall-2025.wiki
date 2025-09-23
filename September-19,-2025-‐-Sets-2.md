# Sets 2
*Friday, September 19, 2025*

---

## Empty Set  

- **Definition:**  
  The empty set, denoted \(\emptyset\), is a set that contains **no elements**.  

- **Notes:**  
  - \(\emptyset \subseteq S\) and \(S \subseteq S\) hold for any set \(S\).  
  - General property: If \(s\) is a set, \(\emptyset \subseteq s \subseteq S\).  

- **Example:**  
  - N ⊆ Z ⊆ Q, where N = natural numbers, Z = integers, Q = rational numbers  
  - **Proof:** Assume x ∈ Z. Then x = x / 1 by definition of rational numbers → x ∈ Q. Hence Z ⊆ Q.  

---

## Cardinality  

- **Definition:**  
  The cardinality of a set is the **number of elements** in the set, denoted \(|A|\).  

- **Examples:**  
  - A = {1,2,3,4} → |A| = 4  
  - L = set of all capital English letters → |L| = 26  
  - Odd numbers between 0 and 18 → |{1,3,5,7,9,11,13,15,17}| = 9  

---

## Power Set  

- **Definition:**  
  The power set of a set S, denoted P(S), is the set of **all subsets of S**.  

- **Example:**  
  - S = {a, b, c}  
  - P(S) = {∅, {a}, {b}, {c}, {a,b}, {a,c}, {b,c}, {a,b,c}}  

- **Note:**  
  If |S| = n, then |P(S)| = 2ⁿ  
  - Example: |S| = 3 → |P(S)| = 2³ = 8  

---

## Ordered Pair  

- **Definition:**  
  An ordered n-tuple (a₁, a₂, …, aₙ) is a collection where the **order matters**: a₁ comes first, a₂ second, etc.  

---

## Cartesian Product  

- **Definition:**  
  Given sets A and B, the Cartesian product \(A \times B = \{(a,b) | a ∈ A, b ∈ B\}\)  

- **Example:**  
  - A = {a, b}, B = {1, 2}  
  - A × B = {(a,1), (a,2), (b,1), (b,2)}  
  - B × A = {(1,a), (1,b), (2,a), (2,b)}  

- **Note:**  
  - |A × B| = |A| × |B|  
  - Generalization: |A₁ × A₂ × … × Aₙ| = |A₁| × |A₂| × … × |Aₙ|  

---

## Set Operations  

Let A and B be sets:  

1. **Union:**  
   \(A \cup B = \{x | x ∈ A \text{ or } x ∈ B\}\)  
   - Elements in either set  

2. **Intersection:**  
   \(A \cap B = \{x | x ∈ A \text{ and } x ∈ B\}\)  
   - Elements in both sets  

3. **Difference:**  
   \(A \setminus B = \{x | x ∈ A \text{ and } x ∉ B\}\)  
   - Elements in A but not in B  

4. **Complement:**  
   Let U be the universal set:  
   \(_A = \{x | x ∈ U \text{ and } x ∉ A\} = U \setminus A\)  

---

### Example  

- A = {a, b, c}, B = {a, d, e}  
  - A ∪ B = {a, b, c, d, e}  
  - A ∩ B = {a}  
  - A \ B = {b, c}  

---

## Summary
- Empty Set
- Cardinality
- Power Set
- Ordered Pairs
- Cartesian Product
- Set Operations 

---