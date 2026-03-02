# Number Systems

## Introduction

Numbers are so familiar that we rarely stop to ask: *Where do they come from? Why are there so many kinds? Why is one kind not enough?*

The story of number systems is a story of **building blocks**. Each new number system was invented because the previous one could not answer some natural, important question. Negative numbers exist because subtraction demanded them. Fractions exist because division demanded them. Irrational numbers exist because geometry demanded them. And "imaginary" numbers exist because algebra demanded them.

In this chapter, we will build the number systems from the ground up, one layer at a time, like constructing a tower where each floor rests on the one below it.

```
    Complex Numbers (C)          <-- Floor 5: algebra works completely
   Real Numbers (R)              <-- Floor 4: no gaps in the number line
  Irrational Numbers             <-- Floor 3.5: filling the gaps
 Rational Numbers (Q)            <-- Floor 3: division always works
Integers (Z)                     <-- Floor 2: subtraction always works
Natural Numbers (N)              <-- Floor 1: counting
```

---

## Part 1: The Natural Numbers -- Counting

### Where It All Begins

The **natural numbers** are the numbers we use to count: 0, 1, 2, 3, 4, 5, ...

(Whether 0 is a natural number depends on the convention. In logic and computer science, 0 is usually included. In some older traditions, natural numbers start at 1. We will include 0.)

These are humanity's oldest mathematical objects. A shepherd counting sheep. A merchant counting coins. A child counting fingers. Before writing, before cities, before agriculture -- people counted.

### The Peano Axioms (Simplified)

In the late 1800s, the Italian mathematician Giuseppe Peano asked: what are the *essential properties* of natural numbers? He distilled them into a small set of axioms:

1. **Zero is a natural number.** (There is a starting point.)
2. **Every natural number has a successor.** (After 0 comes 1, after 1 comes 2, after n comes n+1. The chain never ends.)
3. **Zero is not the successor of any natural number.** (There is nothing before the beginning.)
4. **Different natural numbers have different successors.** (The chain never loops back on itself. If n is not equal to m, then n+1 is not equal to m+1.)
5. **Principle of Induction.** (If a property holds for 0, and whenever it holds for n it also holds for n+1, then it holds for all natural numbers.)

> **Analogy:** Imagine standing at the bottom of an infinite staircase. Peano's axioms say: (1) There is a ground floor. (2) Every floor has a next floor. (3) The ground floor is truly the bottom. (4) No two different floors lead to the same next floor. (5) If you can prove something about the ground floor, and prove that truth "climbs" from any floor to the next, then it is true on every floor.

### What Natural Numbers Can Do

With natural numbers, you can:
- **Add:** 3 + 5 = 8. Addition always produces another natural number.
- **Multiply:** 3 x 5 = 15. Multiplication always produces another natural number.
- **Compare:** 3 < 5. Natural numbers have a natural ordering.

### What Natural Numbers Cannot Do

Try to solve: 3 - 5 = ?

There is no natural number that answers this. Subtraction can take you "below zero," and natural numbers have no below zero. To handle this, we need a bigger system.

---

## Part 2: The Integers -- Subtraction Always Works

### Extending Below Zero

The **integers** extend the natural numbers by adding negative numbers:

```
Z = {..., -3, -2, -1, 0, 1, 2, 3, ...}
```

The letter Z comes from the German word *Zahlen*, meaning "numbers."

Now 3 - 5 = -2, and subtraction always produces a valid answer. Every equation of the form a - b = ? has a solution in the integers.

### Why Negative Numbers Matter

Negative numbers were resisted for centuries. The ancient Greeks did not use them. European mathematicians called them "absurd" or "fictitious" as late as the 1700s. But they are indispensable:

- **Finance:** A debt of 50 dollars is -50.
- **Temperature:** 10 degrees below zero is -10.
- **Elevation:** Below sea level is negative altitude.
- **Direction:** Moving left on a number line versus moving right.

> **Building-block insight:** The integers are the natural numbers with a mirror attached. For every positive number n, we add its reflection -n. Zero sits at the center.

### What Integers Cannot Do

Try to solve: 7 / 2 = ?

There is no integer that equals 3.5. Division does not always work in the integers. To fix this, we need fractions.

---

## Part 3: The Rational Numbers -- Division (Almost) Always Works

### Fractions

The **rational numbers** are all numbers that can be expressed as a fraction a/b, where a and b are integers and b is not zero.

```
Q = {a/b : a, b in Z, b != 0}
```

The letter Q comes from "quotient."

**Examples:** 1/2, -3/7, 42/1 (= 42), 0/5 (= 0).

Every integer is a rational number (just write it as n/1). So the rationals extend the integers.

### Density: Rationals Are Everywhere

A remarkable property of the rational numbers: between any two distinct rationals, there is another rational. No matter how close two fractions are, you can always squeeze another one in between.

**Proof sketch:** If a/b and c/d are distinct rationals with a/b < c/d, then (a/b + c/d) / 2 is a rational number strictly between them.

This means the rational numbers are **dense** -- there are no gaps between consecutive rationals (because there are no consecutive rationals). They form a kind of fog that seems to fill the entire number line.

### The Decimal Connection

Every rational number has a decimal expansion that either:
- **Terminates:** 1/4 = 0.25
- **Repeats:** 1/3 = 0.333..., 1/7 = 0.142857142857...

Conversely, every terminating or repeating decimal represents a rational number. This gives a quick test: if a decimal goes on forever without repeating, the number is not rational.

### What Rationals Cannot Do

Despite being dense, the rational numbers have **gaps**. Not every point on the number line corresponds to a fraction. To see this, we need to meet the irrational numbers.

---

## Part 4: The Irrational Numbers -- Filling the Gaps

### The Discovery That Shook Mathematics

The ancient Greeks discovered that some lengths cannot be expressed as fractions. The most famous example: the diagonal of a unit square has length sqrt(2), and sqrt(2) is not a rational number.

**Why sqrt(2) is irrational:** We proved this in the Logic and Proof chapter using proof by contradiction. If sqrt(2) = a/b in lowest terms, then both a and b turn out to be even, contradicting "lowest terms."

### Famous Irrational Numbers

**sqrt(2) = 1.41421356...**
The first irrational number to be discovered (around 500 BCE). It is the length of the diagonal of a unit square.

**Pi = 3.14159265...**
The ratio of a circle's circumference to its diameter. It appears everywhere: geometry, trigonometry, probability, physics, number theory. Its decimal expansion is infinite and never repeats.

**e = 2.71828182...**
Euler's number. The base of the natural logarithm. It appears in compound interest, population growth, radioactive decay, and the famous equation e^(i*pi) + 1 = 0.

**The Golden Ratio phi = (1 + sqrt(5))/2 = 1.61803398...**
Appears in art, architecture, the Fibonacci sequence, and the arrangement of petals in flowers.

### Why Irrational Numbers Exist

The rationals are dense, but they do not fill the number line. Here is an analogy:

> **Analogy:** Imagine the number line as a ruler. The rational numbers are like ink dots placed at every fraction. No matter how many dots you place, there are still "invisible" points between them that no fraction hits. The irrational numbers are those invisible points. Together, rationals and irrationals fill every single point on the ruler.

### Algebraic vs. Transcendental Numbers

Irrational numbers come in two flavors:

**Algebraic numbers** are roots of polynomial equations with integer coefficients. For example:
- sqrt(2) is algebraic: it is a root of x^2 - 2 = 0.
- The golden ratio is algebraic: it is a root of x^2 - x - 1 = 0.
- The cube root of 5 is algebraic: it is a root of x^3 - 5 = 0.

**Transcendental numbers** are *not* roots of any polynomial equation with integer coefficients. They "transcend" algebra.
- Pi is transcendental (proved by Lindemann in 1882).
- e is transcendental (proved by Hermite in 1873).

> **A startling fact:** "Almost all" real numbers are transcendental. The algebraic numbers, despite including all rationals and many irrationals, are countable. The transcendental numbers are uncountable. So in a precise sense, if you picked a random real number, the probability that it is algebraic is zero.

---

## Part 5: The Real Numbers -- The Complete Number Line

### Putting It All Together

The **real numbers** R are all the rational and irrational numbers combined. They correspond to every point on the number line, with no gaps.

```
R = Q union (irrational numbers)
```

### Completeness: The Defining Property

The real numbers have a property that the rationals lack: **completeness**. Informally, this means there are no "holes" in the real number line.

**More precisely:** Every bounded increasing sequence of real numbers converges to a real number. If you keep climbing but there is a ceiling, you eventually approach some specific real number.

**Example of a hole in Q:** Consider the sequence 1, 1.4, 1.41, 1.414, 1.4142, ... Each term is rational, and the sequence is increasing and bounded above (by 2, say). In the rationals, this sequence has no limit -- it "wants" to converge to sqrt(2), but sqrt(2) is not in Q. In the reals, it converges to sqrt(2) just fine.

> **Building-block insight:** The real numbers are the rationals with all the gaps filled in. They complete the number line. This is why they are called "real" -- they capture every possible measurement on a continuous line.

### The Real Numbers Are Uncountable

As we saw in the Set Theory chapter, Cantor's diagonal argument proves that the real numbers are uncountable. There are strictly more real numbers than natural numbers, integers, or rationals. The real number line is incomparably richer than any list could capture.

### Decimal Representation

Every real number has a (possibly infinite) decimal expansion:
- Rationals: terminating or repeating decimals
- Irrationals: non-terminating, non-repeating decimals

The decimal system gives us a practical way to approximate any real number to whatever precision we need.

---

## Part 6: The Complex Numbers -- When Algebra Demands More

### The Problem That Created Them

The real numbers seem like they should be enough. Every point on the number line is a real number. What more could you want?

Consider the equation x^2 = -1. In the real numbers, this has no solution. Every real number squared is non-negative. But this equation arises naturally in algebra -- when you try to factor certain polynomials or apply the quadratic formula, you sometimes encounter square roots of negative numbers.

For centuries, mathematicians either avoided such equations or treated them as meaningless. Then they tried something bold: **What if we just invent a solution and see what happens?**

### The Imaginary Unit

Define **i** to be a number such that i^2 = -1. That is it. We do not ask "what is i, really?" We just define it by its key property and explore the consequences.

> **On the name "imaginary":** Descartes coined the term "imaginary" as an insult -- he thought these numbers were useless fictions. The name stuck, but the sentiment is wrong. Complex numbers are no more "imaginary" than negative numbers (which were also called fictional for centuries). They are a legitimate, useful, and beautiful extension of the number system.

### Complex Numbers

A **complex number** is any number of the form:

```
z = a + bi
```

where a and b are real numbers. Here:
- a is called the **real part** (Re(z) = a)
- b is called the **imaginary part** (Im(z) = b)

The set of all complex numbers is denoted **C**.

Every real number is a complex number (with b = 0). So the complexes extend the reals.

### Arithmetic with Complex Numbers

**Addition:** (a + bi) + (c + di) = (a + c) + (b + d)i

**Multiplication:** (a + bi)(c + di) = ac + adi + bci + bdi^2 = (ac - bd) + (ad + bc)i

(Using the fact that i^2 = -1.)

**Example:**
```
(3 + 2i) + (1 - 5i) = 4 - 3i
(3 + 2i)(1 - 5i) = 3 - 15i + 2i - 10i^2 = 3 - 13i + 10 = 13 - 13i
```

### The Complex Plane

Just as real numbers live on a one-dimensional line, complex numbers live on a two-dimensional **plane**. The horizontal axis represents the real part, and the vertical axis represents the imaginary part.

```
        Im
         |
    2i   |   * (3 + 2i)
    i    |
         |
  -------+--------> Re
         |    1   2   3
   -i    |
   -2i   |
```

This is called the **Argand diagram** or complex plane.

### Why Complex Numbers Are Useful

Complex numbers are not just a curiosity. They are indispensable in:

**Algebra:** The **Fundamental Theorem of Algebra** states that every polynomial equation of degree n with complex coefficients has exactly n complex roots (counting multiplicity). For example, x^2 + 1 = 0 has no real roots but two complex roots: i and -i. In the complex numbers, algebra is "complete" -- every polynomial factors fully.

**Electrical engineering:** AC circuits are analyzed using complex impedance. The "imaginary" part represents phase shifts between voltage and current.

**Quantum mechanics:** The wave function in quantum mechanics is complex-valued. The theory fundamentally requires complex numbers, not just reals.

**Fluid dynamics:** Complex functions model two-dimensional fluid flow elegantly.

**Signal processing:** The Fourier transform, which decomposes signals into frequencies, is naturally expressed with complex exponentials.

> **Key Insight:** Complex numbers are where algebra becomes "complete." In the reals, some polynomials have no roots. In the complex numbers, every polynomial has exactly the right number of roots. This is why mathematicians say the complex numbers are **algebraically closed**.

---

## Part 7: The Complete Hierarchy

Let us step back and see the entire tower of number systems:

```
N  is a subset of  Z  is a subset of  Q  is a subset of  R  is a subset of  C
```

| System   | What was added            | What problem was solved          |
|----------|---------------------------|----------------------------------|
| N        | (the starting point)      | Counting                         |
| Z        | Negative numbers          | Subtraction always works         |
| Q        | Fractions                 | Division (almost) always works   |
| R        | Irrational numbers        | No gaps in the number line       |
| C        | The imaginary unit i      | Every polynomial has roots       |

Each extension was conservative: all the old numbers still work, and all the old rules still apply. You just get new numbers and new capabilities.

> **Building-block insight:** Each floor of the tower was built because someone asked a question the current floor could not answer. "What is 3 - 5?" forced us to Z. "What is 7/2?" forced us to Q. "What is the diagonal of a unit square?" forced us to R. "What is the square root of -1?" forced us to C. Mathematics grows by refusing to accept "there is no answer."

---

## Part 8: Beyond the Complex Numbers

### Do We Need More?

The complex numbers are algebraically closed, so there is no polynomial equation forcing us to extend further. But mathematicians have explored what happens if you try anyway.

### Quaternions

In 1843, William Rowan Hamilton discovered the **quaternions**, denoted **H** (in his honor). A quaternion has the form:

```
q = a + bi + cj + dk
```

where i, j, k are three different "imaginary" units satisfying:

```
i^2 = j^2 = k^2 = ijk = -1
```

**The price of extension:** Quaternion multiplication is **not commutative**. In general, p * q is not equal to q * p. We lose the familiar property that order does not matter in multiplication.

**Why they matter:** Quaternions are used extensively in computer graphics, robotics, and aerospace engineering to represent three-dimensional rotations. They avoid a problem called "gimbal lock" that plagues other rotation representations.

### Octonions

Going further, the **octonions** (8-dimensional) lose not only commutativity but also **associativity** -- (a * b) * c is not always equal to a * (b * c). They have connections to string theory and exceptional mathematical structures.

### The Pattern of Loss

Each extension beyond the reals sacrifices some algebraic property:

| System      | Dimension | What is lost              |
|-------------|-----------|---------------------------|
| Real (R)    | 1         | (nothing)                 |
| Complex (C) | 2         | Ordering (< and > no longer make sense) |
| Quaternions (H) | 4     | Commutativity of multiplication |
| Octonions   | 8         | Associativity of multiplication |

> **Key Insight:** You cannot get something for nothing. Each extension gives you new power but costs you a familiar property. The real numbers are "maximally well-behaved" among the number systems, which is why they remain the default setting for most of mathematics.

By a theorem of Hurwitz, these four (R, C, H, octonions) are the **only** normed division algebras over the reals. The dimensions 1, 2, 4, 8 are the only possibilities. Beyond 8, the losses become too severe to maintain a meaningful algebra.

---

## Part 9: Numbers as Structures

### What Makes a Number System?

Looking back at our tower, each number system is not just a set -- it is a set equipped with **operations** (addition, multiplication) and **properties** (commutativity, associativity, distributivity, etc.).

Mathematicians capture this idea with the concept of an **algebraic structure**:

- **(N, +, x)** is a commutative semiring.
- **(Z, +, x)** is a commutative ring.
- **(Q, +, x)** is a field.
- **(R, +, x)** is a complete ordered field.
- **(C, +, x)** is an algebraically closed field.

You do not need to know what all these terms mean yet (that is for the Algebra chapter). The point is that each number system has a precise identity defined by its properties, and the progression from N to C is a progression through increasingly rich algebraic structures.

### The Role of Construction

Each number system can be formally *constructed* from the previous one:

- **Z from N:** An integer is an equivalence class of pairs (a, b) of natural numbers, where (a, b) represents a - b.
- **Q from Z:** A rational is an equivalence class of pairs (a, b) of integers with b != 0, where (a, b) represents a/b.
- **R from Q:** A real number is a Dedekind cut (a partition of Q into two sets) or an equivalence class of Cauchy sequences of rationals.
- **C from R:** A complex number is an ordered pair (a, b) of real numbers with a special multiplication rule.

These constructions confirm that each extension is **logically justified** -- we are not just wishing new numbers into existence. We are building them carefully from what we already have.

> **Building-block insight:** The entire edifice of number systems is built from the natural numbers, which themselves are built from the empty set using set theory. Starting from literally nothing (the empty set), we can construct all of mathematics. This is the power of foundations.

---

## Summary

- **Natural numbers** (N) allow counting. Peano's axioms define them. They lack closure under subtraction.
- **Integers** (Z) extend N with negatives. Subtraction always works. They lack closure under division.
- **Rational numbers** (Q) extend Z with fractions. Division works (except by zero). But there are gaps: irrational numbers.
- **Irrational numbers** fill the gaps. Some are algebraic (sqrt(2)), others transcendental (pi, e). Almost all real numbers are transcendental.
- **Real numbers** (R) combine rationals and irrationals. The number line is complete, with no gaps. The reals are uncountable.
- **Complex numbers** (C) extend R with i = sqrt(-1). Every polynomial equation has roots. Algebra is complete.
- **Quaternions** and **octonions** extend further but sacrifice commutativity and associativity.
- Each number system was created to solve problems the previous one could not handle. Mathematics grows by expanding its foundations.

The numbers you use every day -- counting, measuring, calculating -- are the end product of thousands of years of mathematical invention, each layer built carefully on the one below. Understanding where they come from gives you a much deeper appreciation for what they are and why they work.
