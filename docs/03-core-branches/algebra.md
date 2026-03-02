# Algebra: The Language of Mathematics

Algebra is often the first place where mathematics stops being about specific numbers and starts being about *relationships*. It is the art of using symbols to express patterns, and the science of manipulating those symbols to discover truths. If arithmetic is about calculating answers, algebra is about understanding *why* those answers work and *how* they generalize.

---

## What Algebra Really Is

At its heart, algebra is **generalized arithmetic**. Consider this simple arithmetic fact:

```
3 + 5 = 5 + 3
```

This is true, but it is only one example. Algebra lets us say something far more powerful:

```
a + b = b + a    (for all numbers a and b)
```

That single statement captures an infinite number of arithmetic facts. The letters `a` and `b` are **variables** — they stand in for any number. This is the fundamental move of algebra: replacing specific numbers with symbols so we can talk about *all* numbers at once.

> **Key insight:** Algebra is not about "finding x." It is about expressing general truths and solving problems that arithmetic alone cannot handle.

### Why Variables Matter

Variables let us:

- **State general rules:** `a(b + c) = ab + ac` (the distributive property works for every number)
- **Describe relationships:** `distance = rate x time`, or `d = rt`
- **Pose questions:** If `2x + 3 = 11`, what is `x`?

The third use is what most people think of as "algebra," but the first two are arguably more important.

---

## Expressions and Equations

### Expressions

An **expression** is a mathematical phrase that combines numbers, variables, and operations. It does not have an equals sign.

Examples:
- `3x + 7`
- `x^2 - 4x + 1`
- `(a + b)^2`

An expression can be **evaluated** (if you know the values of the variables) or **simplified** (by combining like terms, factoring, etc.), but it cannot be "solved" because it does not make a claim that two things are equal.

### Equations

An **equation** is a statement that two expressions are equal:

```
2x + 3 = 11
```

This is a claim: "there exists some value of x that makes the left side equal to the right side." **Solving** the equation means finding that value.

### The Balance Analogy

Think of an equation as a balance scale. The left side and the right side have equal weight. You can do anything you want to the equation — add, subtract, multiply, divide — **as long as you do the same thing to both sides**. This keeps the scale balanced.

---

## Solving Linear Equations

A **linear equation** is one where the variable appears only to the first power (no `x^2`, no `x^3`). The graph of a linear equation is always a straight line.

### Worked Example

Solve: `3x - 7 = 2x + 5`

**Step 1:** Get all the x terms on one side. Subtract `2x` from both sides:

```
3x - 2x - 7 = 5
x - 7 = 5
```

**Step 2:** Get the constant terms on the other side. Add `7` to both sides:

```
x = 12
```

**Step 3:** Verify by substituting back into the original equation:

```
3(12) - 7 = 36 - 7 = 29
2(12) + 5 = 24 + 5 = 29  ✓
```

### The General Pattern

Any linear equation can be written as `ax + b = 0`, which has the solution `x = -b/a` (provided `a` is not zero).

---

## Quadratic Equations

A **quadratic equation** has the form:

```
ax^2 + bx + c = 0
```

where `a`, `b`, and `c` are constants and `a ≠ 0`. These equations arise constantly in physics (projectile motion), economics (profit optimization), and engineering.

### Method 1: Factoring

If you can express the quadratic as a product of two linear factors, setting each factor to zero gives you the solutions.

**Example:** Solve `x^2 - 5x + 6 = 0`

We need two numbers that multiply to 6 and add to -5. Those numbers are -2 and -3.

```
(x - 2)(x - 3) = 0
```

So `x = 2` or `x = 3`.

### Method 2: Completing the Square

This method works for *any* quadratic and reveals deep geometric meaning.

**Example:** Solve `x^2 + 6x + 2 = 0`

**Step 1:** Move the constant to the right side:

```
x^2 + 6x = -2
```

**Step 2:** Take half the coefficient of x (that is, 3), square it (that is, 9), and add it to both sides:

```
x^2 + 6x + 9 = -2 + 9
x^2 + 6x + 9 = 7
```

**Step 3:** The left side is now a perfect square:

```
(x + 3)^2 = 7
```

**Step 4:** Take the square root of both sides:

```
x + 3 = ±√7
x = -3 ± √7
```

So `x ≈ -0.354` or `x ≈ -5.646`.

### Method 3: The Quadratic Formula (Derived!)

The quadratic formula is not a magical incantation — it is what you get when you complete the square on the *general* quadratic equation. Let us derive it.

Start with: `ax^2 + bx + c = 0`

**Step 1:** Divide everything by `a`:

```
x^2 + (b/a)x + c/a = 0
```

**Step 2:** Move the constant:

```
x^2 + (b/a)x = -c/a
```

**Step 3:** Complete the square. Half of `b/a` is `b/(2a)`. Square it: `b^2/(4a^2)`. Add to both sides:

```
x^2 + (b/a)x + b^2/(4a^2) = -c/a + b^2/(4a^2)
```

**Step 4:** The left side is a perfect square. The right side simplifies:

```
(x + b/(2a))^2 = (b^2 - 4ac) / (4a^2)
```

**Step 5:** Take the square root:

```
x + b/(2a) = ±√(b^2 - 4ac) / (2a)
```

**Step 6:** Solve for x:

```
x = (-b ± √(b^2 - 4ac)) / (2a)
```

> **Key insight:** The expression under the square root, `b^2 - 4ac`, is called the **discriminant**. It tells you how many real solutions exist:
> - If `b^2 - 4ac > 0`: two distinct real solutions
> - If `b^2 - 4ac = 0`: exactly one real solution (a repeated root)
> - If `b^2 - 4ac < 0`: no real solutions (the solutions are complex numbers)

---

## Systems of Equations

Sometimes one equation is not enough. A **system of equations** is a set of two or more equations with the same variables.

### Example: Two Linear Equations

```
2x + y = 10
x - y = 2
```

**Method: Elimination.** Add the two equations to eliminate y:

```
(2x + y) + (x - y) = 10 + 2
3x = 12
x = 4
```

Substitute back: `4 - y = 2`, so `y = 2`.

**Solution:** `(4, 2)`

**Geometric interpretation:** Each linear equation represents a line. The solution is the point where the two lines intersect. Two lines can intersect at one point (one solution), be parallel (no solution), or be the same line (infinitely many solutions).

### Method: Substitution

From the second equation: `x = y + 2`. Substitute into the first:

```
2(y + 2) + y = 10
2y + 4 + y = 10
3y = 6
y = 2, then x = 4
```

---

## Polynomials and Their Properties

A **polynomial** is an expression of the form:

```
a_n x^n + a_{n-1} x^{n-1} + ... + a_1 x + a_0
```

The highest power of x that appears (with a nonzero coefficient) is called the **degree**.

| Degree | Name | Example |
|--------|------|---------|
| 0 | Constant | `5` |
| 1 | Linear | `3x + 2` |
| 2 | Quadratic | `x^2 - 4x + 1` |
| 3 | Cubic | `x^3 + 2x - 7` |
| 4 | Quartic | `x^4 - 1` |

### Key Properties

- A polynomial of degree `n` has **at most** `n` real roots (zeros).
- Polynomials are **smooth and continuous** — their graphs have no breaks, holes, or sharp corners.
- The **Fundamental Theorem of Algebra** states that every polynomial of degree `n` has exactly `n` roots when counted in the complex numbers (with multiplicity).

### Polynomial Division and Factoring

Just as you can divide integers, you can divide polynomials. The **Factor Theorem** says: if `p(a) = 0`, then `(x - a)` is a factor of `p(x)`. This gives us a systematic way to find factors — test values and divide.

---

## Inequalities

An **inequality** is like an equation but uses `<`, `>`, `≤`, or `≥` instead of `=`.

**Example:** Solve `2x - 3 > 7`

```
2x > 10
x > 5
```

The solution is not a single number but an **interval**: all numbers greater than 5.

> **Critical rule:** When you multiply or divide both sides of an inequality by a **negative number**, you must **reverse the inequality sign**. For example, if `-2x > 6`, then `x < -3` (not `x > -3`).

Why? Because multiplying by a negative number reverses the order of the number line. For instance, `3 > 1`, but `(-1)(3) = -3 < -1 = (-1)(1)`.

---

## Functions

A **function** is a rule that assigns to each input exactly one output. We write `f(x) = ...` to define a function.

### Domain and Range

- **Domain:** the set of all valid inputs (x-values)
- **Range:** the set of all possible outputs (y-values)

**Example:** For `f(x) = √x`, the domain is `x ≥ 0` (you cannot take the square root of a negative number in the reals) and the range is `f(x) ≥ 0`.

### Function Composition

If you have two functions `f` and `g`, you can compose them — feed the output of one into the other:

```
(f ∘ g)(x) = f(g(x))
```

**Example:** If `f(x) = x^2` and `g(x) = x + 3`, then:

```
(f ∘ g)(x) = f(x + 3) = (x + 3)^2
(g ∘ f)(x) = g(x^2) = x^2 + 3
```

Notice that `f ∘ g ≠ g ∘ f` in general. Order matters.

### Inverse Functions

A function `g` is the **inverse** of `f` if `g(f(x)) = x` for all x in the domain of f. In other words, g "undoes" what f does.

**Example:** If `f(x) = 2x + 3`, then `f^{-1}(x) = (x - 3)/2`.

Check: `f(f^{-1}(x)) = f((x-3)/2) = 2((x-3)/2) + 3 = (x-3) + 3 = x`. It works.

---

## Exponential and Logarithmic Functions

### Exponential Functions

An **exponential function** has the form `f(x) = b^x`, where `b > 0` and `b ≠ 1`. The variable is in the *exponent*, which makes these functions grow (or decay) far faster than any polynomial.

**Real-world example:** A bacteria population that doubles every hour. If you start with 100 bacteria:

| Hours | Population |
|-------|------------|
| 0 | 100 |
| 1 | 200 |
| 2 | 400 |
| 3 | 800 |
| 4 | 1,600 |
| 10 | 102,400 |

The formula is `P(t) = 100 · 2^t`. After 24 hours, the population would be over 1.6 billion. This explosive growth is the hallmark of exponential functions.

### Logarithms: An Intuitive Explanation

A **logarithm** answers the question: "What exponent do I need?"

```
log_b(x) = y    means    b^y = x
```

Think of it this way: if exponentiation is the question "2 raised to the 3rd power is what?" (answer: 8), then the logarithm is the reverse question: "2 raised to *what power* gives 8?" (answer: 3).

```
2^3 = 8    ↔    log_2(8) = 3
```

> **Analogy:** Logarithms are to exponentiation what division is to multiplication. They "undo" exponentiation.

### Key Logarithm Properties

These follow directly from the properties of exponents:

| Property | Rule | Why It Works |
|----------|------|-------------|
| Product rule | `log(ab) = log(a) + log(b)` | `b^m · b^n = b^{m+n}` |
| Quotient rule | `log(a/b) = log(a) - log(b)` | `b^m / b^n = b^{m-n}` |
| Power rule | `log(a^n) = n · log(a)` | `(b^m)^n = b^{mn}` |

These properties are why logarithms were historically revolutionary — they turned multiplication into addition, making complex calculations feasible before computers existed.

### The Natural Logarithm

The most important base in advanced mathematics is `e ≈ 2.71828...` (Euler's number). The logarithm with base `e` is called the **natural logarithm**, written `ln(x)`.

Why is `e` special? Because the function `f(x) = e^x` is its own derivative — it is the unique function whose rate of growth at any point equals its current value. This makes it the natural language for describing continuous growth and decay.

**Real-world application:** Compound interest. If you invest $1,000 at 5% annual interest compounded continuously, after t years you have:

```
A(t) = 1000 · e^{0.05t}
```

---

## Real-World Connections

### Linear Relationships in Business

A company's total cost might be:

```
C(x) = 500 + 12x
```

where `x` is the number of units produced, 500 is the fixed cost (rent, equipment), and 12 is the variable cost per unit. This is a linear function. The **break-even point** occurs when revenue equals cost:

```
Revenue: R(x) = 20x
Break-even: 20x = 500 + 12x  →  8x = 500  →  x = 62.5
```

So the company must sell at least 63 units to make a profit.

### Exponential Growth in Biology

The spread of an infection in a population often follows exponential growth in its early stages. If each infected person infects 2 others per week:

```
I(t) = I_0 · 2^t
```

Starting with 1 infected person, after 10 weeks there would be 1,024 infected people. After 20 weeks: over 1 million. This is why epidemiologists care so much about reducing the transmission rate — small changes in the base of the exponential have enormous effects over time.

---

## Why Algebra Is Called "The Language of Mathematics"

Every branch of mathematics uses algebraic notation. When a physicist writes `F = ma`, that is algebra. When a statistician writes `P(A|B) = P(B|A)P(A)/P(B)`, that is algebra. When a computer scientist analyzes the running time of an algorithm as `O(n log n)`, that is algebra.

Algebra provides:

- **Precision:** Symbolic notation eliminates the ambiguity of natural language.
- **Generality:** A single formula captures infinitely many specific cases.
- **Manipulability:** We can transform equations mechanically to reveal hidden relationships.
- **Abstraction:** We can work with structures (groups, rings, fields) that generalize numbers themselves.

> **Key insight:** Learning algebra is not just about solving equations. It is about learning to read and write the universal language in which all of mathematics is expressed.

The word "algebra" itself comes from the Arabic *al-jabr*, meaning "the reunion of broken parts," from the title of a 9th-century book by Muhammad ibn Musa al-Khwarizmi. The original meaning — restoring balance to an equation — captures the essence of what algebra does: it finds the hidden structure in mathematical relationships.

---

## Summary

| Concept | Key Idea |
|---------|----------|
| Variables | Symbols that represent unknown or general quantities |
| Equations | Statements of equality; solved by maintaining balance |
| Quadratic formula | Derived by completing the square on the general quadratic |
| Systems of equations | Multiple equations constraining the same variables |
| Functions | Rules assigning each input exactly one output |
| Exponentials | Growth where the variable is in the exponent |
| Logarithms | The inverse of exponentiation — "what power gives this result?" |

Algebra is the foundation upon which the rest of this section builds. The techniques you have seen here — manipulating expressions, solving equations, working with functions — will appear again and again in geometry, calculus, and statistics.

---

*Next: [Geometry and Trigonometry](geometry-and-trigonometry.md)*
