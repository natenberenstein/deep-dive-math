# Set Theory

## Introduction

If mathematics were a language, **logic** would be its grammar and **set theory** would be its vocabulary. Nearly every mathematical object -- numbers, functions, geometric shapes, probability spaces -- can be described in terms of sets. Set theory is the universal language of modern mathematics.

This chapter starts with the most basic intuition and builds all the way to some of the most surprising ideas in the history of human thought, including the discovery that some infinities are bigger than others.

---

## Part 1: What Is a Set?

### The Basic Idea

A **set** is a collection of distinct objects, considered as a single entity. That is it. The objects in a set are called its **elements** or **members**.

**Examples:**
- The set of primary colors: {red, blue, yellow}
- The set of even numbers less than 10: {0, 2, 4, 6, 8}
- The set of all students enrolled in a course
- The set of solutions to the equation x^2 = 4, which is {-2, 2}

**Key properties of sets:**
1. **Order does not matter.** {1, 2, 3} and {3, 1, 2} are the same set.
2. **Duplicates are ignored.** {1, 1, 2, 3} is the same as {1, 2, 3}.
3. **Membership is binary.** An object is either in the set or not. There is no "half-membership."

### Set Notation

We denote sets with capital letters (A, B, S, etc.) and elements with lowercase letters (a, b, x, etc.).

**Membership:** We write `x in A` to mean "x is an element of A," and `x not in A` to mean "x is not an element of A."

**Two ways to describe a set:**

1. **Roster notation** -- list the elements: A = {1, 2, 3, 4, 5}
2. **Set-builder notation** -- describe a rule: A = {x : x is an integer and 1 <= x <= 5}

The colon (or vertical bar |) is read as "such that."

> **Analogy:** Think of a set as a bag. You can put objects in the bag. The bag does not care what order they went in. If you accidentally put the same object in twice, the bag only counts it once. You can look at an object and ask: "Is it in the bag?" The answer is always yes or no.

---

## Part 2: Important Sets and Subsets

### Special Sets

Several sets appear so frequently that they have standard names:

| Symbol | Name             | Elements                                  |
|--------|------------------|-------------------------------------------|
| N      | Natural numbers  | {0, 1, 2, 3, ...} (or {1, 2, 3, ...})    |
| Z      | Integers         | {..., -2, -1, 0, 1, 2, ...}              |
| Q      | Rational numbers | All fractions a/b where a, b are integers |
| R      | Real numbers     | All points on the number line             |
| C      | Complex numbers  | All numbers a + bi                        |

The **empty set**, written as {} or with the symbol for the empty set, is the set with no elements at all. It is unique -- there is only one empty set.

The **universal set** (often written U) is the set of all objects under consideration in a given context. If we are talking about integers, then U = Z. If we are talking about students, then U is the set of all students.

### Subsets

A set A is a **subset** of B (written A is a subset of B) if every element of A is also an element of B.

**Examples:**
- {1, 2} is a subset of {1, 2, 3, 4}
- The even integers are a subset of all integers
- Every set is a subset of itself
- The empty set is a subset of every set (this is vacuously true -- there are no elements in the empty set that could fail to be in B)

A is a **proper subset** of B if A is a subset of B and A is not equal to B -- that is, B contains at least one element not in A.

> **Key Insight:** The subset relation is like "less than or equal to" for sets. It gives sets a natural ordering. Understanding subsets is the first step toward understanding the structure of mathematical objects.

---

## Part 3: Set Operations

### Union

The **union** of A and B, written A union B, is the set of elements that are in A, in B, or in both.

```
A union B = {x : x in A or x in B}
```

**Example:** {1, 2, 3} union {3, 4, 5} = {1, 2, 3, 4, 5}

**Venn diagram picture:** Imagine two overlapping circles. The union is the entire area covered by either circle.

### Intersection

The **intersection** of A and B, written A intersect B, is the set of elements that are in both A and B.

```
A intersect B = {x : x in A and x in B}
```

**Example:** {1, 2, 3} intersect {3, 4, 5} = {3}

**Venn diagram picture:** The intersection is only the overlapping region where both circles overlap.

Two sets are **disjoint** if their intersection is empty -- they share no elements.

### Complement

The **complement** of A (relative to the universal set U), written A^c or A', is the set of elements in U that are not in A.

```
A^c = {x : x in U and x not in A}
```

**Example:** If U = {1, 2, 3, 4, 5} and A = {1, 3, 5}, then A^c = {2, 4}.

**Venn diagram picture:** Everything outside the circle for A, but still inside the rectangle representing U.

### Set Difference

The **difference** A minus B (written A \ B or A - B) is the set of elements in A but not in B.

```
A \ B = {x : x in A and x not in B}
```

**Example:** {1, 2, 3, 4} \ {2, 4, 6} = {1, 3}

Note: A \ B is not the same as B \ A. Order matters here.

### Symmetric Difference

The **symmetric difference** of A and B, written A triangle B, is the set of elements that are in A or in B but not in both.

```
A triangle B = (A \ B) union (B \ A)
```

**Example:** {1, 2, 3} triangle {3, 4, 5} = {1, 2, 4, 5}

**Venn diagram picture:** The two outer crescents of the overlapping circles, excluding the center overlap.

> **Analogy:** Think of union as "or," intersection as "and," complement as "not," and symmetric difference as "exclusive or." Set operations mirror logical operations perfectly -- this is no coincidence.

### De Morgan's Laws for Sets

These beautiful laws connect complement with union and intersection:

- (A union B)^c = A^c intersect B^c
- (A intersect B)^c = A^c union B^c

**In words:** "Not in A or B" means "not in A AND not in B." These mirror the De Morgan's laws from logic, reinforcing the deep connection between sets and logic.

---

## Part 4: Cartesian Products

The **Cartesian product** of A and B, written A x B, is the set of all ordered pairs (a, b) where a is in A and b is in B.

```
A x B = {(a, b) : a in A and b in B}
```

**Example:** If A = {1, 2} and B = {x, y}, then:
```
A x B = {(1, x), (1, y), (2, x), (2, y)}
```

**Real-world example:** A restaurant menu with 3 entrees and 4 desserts. The Cartesian product gives you all 12 possible meal combinations of one entree and one dessert.

The **Cartesian plane** R x R (often written R^2) is the set of all pairs (x, y) of real numbers -- the familiar coordinate plane from geometry.

If A has m elements and B has n elements, then A x B has m x n elements. This is why it is called a "product."

---

## Part 5: Relations and Functions

### Relations

A **relation** from set A to set B is a subset of A x B. In other words, a relation picks out some of the ordered pairs and says "these are the ones that are related."

**Example:** On the set {1, 2, 3, 4}, the relation "less than" consists of the pairs: {(1,2), (1,3), (1,4), (2,3), (2,4), (3,4)}.

Relations can have special properties:
- **Reflexive:** Every element is related to itself. (a, a) is in the relation for all a.
- **Symmetric:** If (a, b) is in the relation, then (b, a) is too.
- **Transitive:** If (a, b) and (b, c) are in the relation, then (a, c) is too.

A relation that is reflexive, symmetric, and transitive is called an **equivalence relation**. It partitions the set into groups of "equivalent" elements. Equality (=) is the simplest equivalence relation. Congruence modulo n is another classic example.

### Functions

A **function** f from A to B (written f: A -> B) is a special relation where every element of A is paired with **exactly one** element of B.

- A is called the **domain** (inputs)
- B is called the **codomain** (possible outputs)
- The **range** (or image) is the set of outputs actually produced

**Example:** f: {1, 2, 3} -> {a, b, c} defined by f(1) = a, f(2) = b, f(3) = a.

Domain = {1, 2, 3}. Codomain = {a, b, c}. Range = {a, b}.

> **Key Insight:** A function is defined by three things: its domain, codomain, and rule. Change any one of these and you have a different function, even if the formula looks the same.

### Types of Functions

Three important properties a function can have:

**Injective (one-to-one):** Different inputs always give different outputs. If f(x) = f(y), then x = y. No two elements of the domain map to the same element of the codomain.

- Example: f(x) = 2x is injective on the integers. Different numbers doubled give different results.
- Non-example: f(x) = x^2 is not injective on the integers because f(3) = f(-3) = 9.

**Surjective (onto):** Every element of the codomain is "hit" by some element of the domain. The range equals the codomain.

- Example: f: Z -> Z defined by f(x) = x + 1 is surjective. Every integer y is hit by x = y - 1.
- Non-example: f: Z -> Z defined by f(x) = 2x is not surjective. The odd integers are never outputs.

**Bijective (one-to-one and onto):** Both injective and surjective. Every element of the codomain is hit exactly once. A bijection establishes a perfect pairing between the elements of A and B.

- Example: f: R -> R defined by f(x) = 2x + 3 is bijective.
- Bijections are important because they show two sets have the "same size," which leads to our next topic.

---

## Part 6: Cardinality and Infinity

### Cardinality for Finite Sets

The **cardinality** of a set is the number of elements it contains, written |A|.

- |{a, b, c}| = 3
- |{}| = 0 (the empty set has cardinality zero)
- |{1, 2, ..., n}| = n

For finite sets, cardinality is just counting. But what about infinite sets?

### Comparing Infinite Sets

Here is where set theory becomes extraordinary. How do you compare the sizes of infinite sets? You cannot count to infinity. Instead, you use **bijections**.

> **Definition:** Two sets have the same cardinality if there exists a bijection between them.

**A surprising result:** The set of natural numbers N = {0, 1, 2, 3, ...} and the set of even natural numbers E = {0, 2, 4, 6, ...} have the same cardinality. The bijection is f(n) = 2n. Every natural number pairs with exactly one even number, and every even number is paired.

This seems paradoxical: E is a proper subset of N, yet they have the "same size." This is a hallmark of infinity -- an infinite set can be put in bijection with a proper subset of itself. (In fact, this is sometimes taken as the *definition* of an infinite set.)

### Countable Sets

A set is **countably infinite** if it can be put in bijection with the natural numbers. Informally, you can list its elements in a sequence: first, second, third, and so on (even though the list never ends).

**Countable sets include:**
- The natural numbers N
- The integers Z (list them: 0, 1, -1, 2, -2, 3, -3, ...)
- The rational numbers Q (this is less obvious but can be done with a zigzag listing argument)

A set is **countable** if it is either finite or countably infinite.

### Uncountable Sets: Cantor's Diagonal Argument

In 1891, Georg Cantor proved that the real numbers are **not** countable. There are "more" real numbers than natural numbers. The proof is one of the most elegant arguments in all of mathematics.

**Theorem:** The set of real numbers between 0 and 1 is uncountable.

**Proof:** Suppose, for contradiction, that we could list all real numbers between 0 and 1 in a sequence:

```
r_1 = 0.d_11 d_12 d_13 d_14 ...
r_2 = 0.d_21 d_22 d_23 d_24 ...
r_3 = 0.d_31 d_32 d_33 d_34 ...
r_4 = 0.d_41 d_42 d_43 d_44 ...
...
```

Here, d_ij is the j-th decimal digit of the i-th number.

Now construct a new number x = 0.x_1 x_2 x_3 x_4 ... by the following rule: for each i, choose x_i to be *different* from d_ii (the diagonal digit). For example, if d_ii = 5, let x_i = 6; if d_ii = 6, let x_i = 5.

**Concrete example:**
```
r_1 = 0.[5]1720...    -> x_1 is not 5, so pick 6
r_2 = 0.3[3]390...    -> x_2 is not 3, so pick 4
r_3 = 0.71[8]28...    -> x_3 is not 8, so pick 9
r_4 = 0.019[0]5...    -> x_4 is not 0, so pick 1
...

x   = 0.6491...
```

This number x is between 0 and 1, so it should be on our list. But:
- x differs from r_1 in the 1st decimal place
- x differs from r_2 in the 2nd decimal place
- x differs from r_3 in the 3rd decimal place
- In general, x differs from r_n in the n-th decimal place

So x is not equal to any number on the list. But we assumed we had listed *all* real numbers between 0 and 1. Contradiction.

Therefore, the real numbers between 0 and 1 are uncountable. QED.

> **What this means:** There are fundamentally different sizes of infinity. The infinity of the natural numbers (called "aleph-null") is the "smallest" infinity. The infinity of the real numbers (called the "cardinality of the continuum") is strictly larger. Cantor showed there is an infinite hierarchy of ever-larger infinities.

---

## Part 7: Paradoxes and Axioms

### Russell's Paradox

At the dawn of set theory, mathematicians thought you could form a set from any property. "The set of all things with property P" seemed perfectly fine. Then in 1901, Bertrand Russell asked a devastating question.

Consider the set R = {x : x is not an element of itself}. In other words, R is the set of all sets that do not contain themselves.

**Question:** Is R an element of itself?

- If R is in R, then by definition of R, R is a set that does not contain itself, so R is not in R. Contradiction.
- If R is not in R, then R satisfies the condition for membership in R, so R is in R. Contradiction.

Either way, we get a contradiction. This is **Russell's Paradox**.

> **Analogy:** A barber in a town shaves every man who does not shave himself. Who shaves the barber? If he shaves himself, he should not (because the barber only shaves those who do not shave themselves). If he does not shave himself, he should (because the barber shaves all such men). There is no consistent answer.

### The Axiomatic Response

Russell's Paradox showed that naive set theory -- "any collection is a set" -- leads to contradictions. Mathematicians responded by developing **axiomatic set theory**, most commonly the Zermelo-Fraenkel axioms (ZF).

The key idea: not every collection is a set. The axioms carefully control which sets can be formed, preventing the paradox. You can form subsets of existing sets, unions of existing sets, and power sets, but you cannot form "the set of all sets" or other problematic collections.

### The Axiom of Choice

Among the ZF axioms, one stands apart as especially powerful and controversial: the **Axiom of Choice** (AC).

**Informal statement:** Given any collection of non-empty sets, you can simultaneously choose one element from each set.

This sounds obvious. If you have a collection of boxes, each containing at least one marble, of course you can pick one marble from each box. But when the collection is infinite and there is no rule for choosing, things get philosophically murky.

**Why it matters:** The Axiom of Choice is needed to prove many important theorems:
- Every vector space has a basis
- The Cartesian product of non-empty sets is non-empty
- Every set can be well-ordered (put in a sequence-like arrangement)

**Why it is controversial:** It also leads to some bizarre consequences, most famously the Banach-Tarski Paradox: using the Axiom of Choice, you can take a solid ball, cut it into finitely many pieces, and reassemble those pieces into two solid balls, each the same size as the original.

Most mathematicians accept the Axiom of Choice (working in ZFC = ZF + AC), but its status as a non-constructive principle -- it asserts existence without providing a method of construction -- continues to provoke philosophical debate.

> **Key Insight:** The Axiom of Choice is independent of the other ZF axioms. You cannot prove it or disprove it from ZF alone. Mathematics works consistently with or without it, but you get different mathematics depending on your choice (no pun intended).

---

## Part 8: Why Set Theory Is the Foundation

### The Unification Project

In the early 20th century, mathematicians realized that virtually everything in mathematics could be built from sets:

- **Numbers** are sets. (The natural number 0 is the empty set, 1 is {empty set}, 2 is {empty set, {empty set}}, and so on.)
- **Ordered pairs** are sets. ((a, b) can be defined as {{a}, {a, b}}.)
- **Functions** are sets of ordered pairs.
- **Relations** are sets of ordered pairs.
- **Algebraic structures** (groups, rings, fields) are sets with operations.
- **Topological spaces** are sets with specified collections of subsets.

This does not mean mathematicians think about sets every time they add two numbers. But it means there is a **common foundation** beneath all of mathematics. If there is ever a question about whether a definition is valid or a proof is rigorous, we can translate it into the language of sets and check it against the axioms.

### The Power Set and Beyond

The **power set** of A, written P(A), is the set of all subsets of A.

If A = {1, 2}, then P(A) = { {}, {1}, {2}, {1, 2} }.

Notice: A has 2 elements, and P(A) has 4 = 2^2 elements. In general, if |A| = n, then |P(A)| = 2^n. The power set is always strictly larger than the original set, even for infinite sets. This is how Cantor's hierarchy of infinities works: N, P(N), P(P(N)), ... each is a strictly larger infinity.

---

## Summary

- A **set** is a collection of distinct objects. Sets are described by listing elements or by a rule.
- **Set operations** (union, intersection, complement, difference, symmetric difference) mirror logical operations.
- **Cartesian products** create ordered pairs. **Relations** are subsets of Cartesian products. **Functions** are special relations.
- Functions can be **injective**, **surjective**, or **bijective**. Bijections let us compare the sizes of sets.
- Infinite sets can have different sizes. The natural numbers are **countably infinite**. The real numbers are **uncountable** (Cantor's diagonal argument).
- **Russell's Paradox** showed that naive set theory is inconsistent. **Axiomatic set theory** (ZFC) provides a rigorous foundation.
- The **Axiom of Choice** is powerful, controversial, and independent of the other axioms.
- Set theory serves as the **universal foundation** of modern mathematics: virtually every mathematical concept can be expressed in terms of sets.

Everything you encounter in the rest of this deep dive -- numbers, functions, spaces, structures, probabilities -- ultimately rests on the ideas in this chapter.
