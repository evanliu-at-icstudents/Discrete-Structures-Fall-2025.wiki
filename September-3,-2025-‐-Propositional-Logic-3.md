# Wednesday, September 3, 2025
## Propositions 3

---

### Compound propositions
**Definitions**:  
- A compound proposition that is always true is called a **tautology*.
- A compound proposition that is always false is called a **contradiction**.
- A compound proposition is called a **satisifiable** if there is at least one assignment that makes it true. Otherwise, it is an **unsatisfiable**.


---

### Logically equivalent propositions
**Definition**: Let p and q be propositions. p and q are logically equivalent, denoted (triple equal sign), if p <-> is a tautology, p is equivalent to q.  

> **Example**: Is (p*!q)*r equivalent to (p*r)*!q?
> You need to deem if ((p*!q)*r) <-> ((p*r)!q) is a tautology.

**Truth Table**
| p | q | r | !q | p*!q | (p*!q)*r | p*r | (p*r)*!q | ((p*!q)*r) <-> ((p*r)!q) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| T | T | T | F | F | F | T | F | T |
| T | T | F | F | F | F | F | F | T |
| T | F | T | T | T | T | T | T | T | 
| T | F | F | T | T | F | F | F | T |
| F | T | T | F | F | F | F | F | T |
| F | T | F | F | F | F | F | F | T | 
| F | F | T | T | F | F | F | F | T |
| F | F | F | T | F | F | F | F | T |

So yes, ((p*!q)*r) <-> ((p*r)!q) is a tautology. So (p*!q)*r is logically equivalent (p*r)!q.

---

###  De Morgan's rules
**Definitions**:  
- !(p*q) is logically equivalent to !p+!q
- !(p+q) is logically equivalent to !p*!q

> **Example**: x is an integer and x < 4  
> Negated: x is not an integer or x >= 4
  
> Proof: Show !(p+q) is logically equivalent to !p*!q. To do this show hat !(p+q) <-> !p*!q is a tautology.
 
| p | q | p+q | !(p+q) | !p | !q | !p*!q | !(p+q) <-> !p*!q |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| T | T | T | F | F | F | F | T |
| T | F | T | F | F | T | F | T |
| F | T | T | F | T | F | F | T |
| F | F | F | T | T | T | T | T |

It is a tautology so it has been proved.

---

### Logical equivalences

**Truth Table**
| Equivalence | Name |
|:-:|:-:|
| p*T=p, p+F=p | Identity Laws |
| p*F=F, p+T=T | Domination Laws |
| p*p=p, p+p=p | Idempotent Laws |
| !(!p)=p | Double Negation Laws |
| p+q=q+p,p*q=q*p | Commutative Laws |
| (p+q)+r=p+(q+r), (p*q)*r, p*(q*r) | Associative Laws |
| p+(q*r)=(p+q)*(p+r), p*(q+r)=(p*q)+(p*r) | Distributive Laws |
| !(p+q)=!p*!q, !(p*q)=!p+!q | De Morgan's Laws |
| p+(p*q)=p, p*(p+q)=p | Absorption Laws |
| p+!p=F,p*!p=F | Negation Laws |
... continue from textbook

>**Example**: Show that (!p*(p+q)) -> q is a tautology using logical equivalences.
| Proposition | Name |
|:-:|:-:|
|(!p*(p+q)) -> q| Given |
|((!p*p)+(!p*q))-> q| Distributive Laws |
|(F+(!p*q)) -> q | |
|(!p->q)+(q->q) | |
|(!p->q)+T) | |
| T | |
---

#### Negation of p implies q
**Remember this**
> !(p->q) is logically equivalent to p*!q
> If today is Monday, then it rains.
> Today is monday, and it doesn't rain.
  
> But !(p<->q) is logically equivalent to !p<->!q

---