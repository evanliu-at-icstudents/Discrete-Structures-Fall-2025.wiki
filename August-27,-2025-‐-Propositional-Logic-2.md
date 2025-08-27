# Wednesday, August 26, 2025
## Propositional Logic 2
---

### **Xor**
**Definition**: Let p and q be proportions, The exclusive or (xor) denoted p ⊕ q, is a proposition that is true if exactly on of p or q is true. 
> **Example**: Today is monday or Today is wednesday.

**Note**: Can be used to detect odd parity.  

**Truth Table**:
| `p` | `q` | `p ⊕ q` |
|:---:|:---:|:---:|
| F | F | F |
| F | T | T |
| T | F | T |
| T | T | F |

---

### **If**
**Definition**: Let p and q be propositios. The conditional statement p impies q, denoted p → q, is a satement of the form "if p, then q."
> **Examples**: 
> If it rain, then I take umbrella. (rain → umbrella)  
> I stay home, if I am sick. (sick → home)  
> I stay home, if and only if I am sick (sick ↔ home)  
> If I am sick, then I stay home. (sick → home)  

**Note**: If p is false then it doesn't matter what q is, the implication is true.

**Truth Table**:
| `p` | `q` | `p → q` |
|:---:|:---:|:---:|
| F | F | T |
| F | T | T |
| T | F | F |
| T | T | T |

---

### Condition
The inverse of p -> q, is !p -> !q
The converse of p -> q, is q -> p
The contrapositive of p -> q, is !q -> !p

> **Examples**: If you study, then you will do well. (p: you study, q: you will do well)  
> Inverse: If you don't study, then you won't do well.  
> Converse: If you do well, then you study.  
> Contrapositive: If you don't do well, then you don't study.  

