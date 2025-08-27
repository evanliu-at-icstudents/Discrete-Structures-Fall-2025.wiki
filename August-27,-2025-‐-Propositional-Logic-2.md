# Wednesday, August 27, 2025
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
**Definition**: Let p and q be propositios. The conditional statement p impies q, denoted p → q, is a statement of the form "if p, then q."
> **Examples**: 
> If it rain, then I take umbrella. (rain → umbrella)  
> I stay home, if I am sick. (sick → home)  
> If I am sick, then I stay home. (sick → home)  

**Note**: If p is false then it doesn't matter what q is, the implication is true.

**Truth Table**:
| `p` | `q` | `p → q` |
|:---:|:---:|:---:|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

---

### Conditions
The inverse of p -> q, is !p -> !q
The converse of p -> q, is q -> p
The contrapositive of p -> q, is !q -> !p

> **Examples**: If you study, then you will do well. (p: you study, q: you will do well)  
> Inverse: If you don't study, then you won't do well.  
> Converse: If you do well, then you study.  
> Contrapositive: If you don't do well, then you don't study.  

**Truth Table**:
| `p` | `q` | `p → q` | `!p` | `!q` | `!q → !p` | `q → p` | `!p -> !q` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| T | T | T | F | F | T | T | T |
| T | F | F | F | T | F | T | T |
| F | T | T | T | F | T | F | F |
| F | F | T | T | T | T | T | T |

---

### If and only if
**Definition**: let p and q be propositions. The biconditional is the statement "p if and only if q", denoted p <-> q
> **Example**: Today is Monday if and only if it's the first day of work.

**Truth Table**:
| `p` | `q` | `p <-> q` |
|:---:|:---:|:---:|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | T |

---

### Precedence of logical operations
|:---:|:---:|
| 1 | ! |
| 2 | and |
| 3 | or |
| 4 | conditional |

(p*!q)+(!p->q), What values does this proposition take?
**Truth Table**:
| p | q | !q | p*!q (1) | !p | !p->q (2) | (1)+(2) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| T| T | F | F | F | T | T |
| T | F | T | T | F | T | T |
| F | T | F | F | T | T | T |
| F | F | T | F | T | F | F |

---
