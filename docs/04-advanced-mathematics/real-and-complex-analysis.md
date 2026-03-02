# Real and Complex Analysis

In the core branches section, you learned calculus: derivatives, integrals, limits, and series. You built intuition for what these ideas mean and how to compute with them. Analysis asks a more uncomfortable question: *how do you know any of it actually works?*

This is not pedantry. There are situations where calculus-style intuition fails spectacularly, where functions behave in ways that seem impossible, where infinite sums do not converge even though each term gets smaller, and where interchanging the order of two operations gives different answers. Analysis provides the rigorous foundation that separates correct reasoning from plausible-sounding mistakes.

Then, when we extend these ideas to the complex numbers, something remarkable happens: theorems become *more* powerful, proofs become *simpler*, and connections appear between areas of mathematics that seemed unrelated.

---

## Why We Need Analysis

### When Intuition Fails

Consider this: is the sum 1 - 1 + 1 - 1 + 1 - 1 + ... equal to 0, 1, or 1/2?

- Group as (1-1) + (1-1) + ... = 0 + 0 + ... = 0
- Group as 1 + (-1+1) + (-1+1) + ... = 1 + 0 + 0 + ... = 1
- Call the sum S. Then S = 1 - (1 - 1 + 1 - 1 + ...) = 1 - S, so 2S = 1, so S = 1/2

Three "proofs," three different answers. Something is deeply wrong, and calculus alone cannot tell you what. Analysis can: the series *diverges*. It has no sum. The error is in assuming S exists before proving that it does.

### Another Surprise

There exist functions that are continuous everywhere but differentiable *nowhere*. You cannot draw their graphs without lifting your pen, yet at no single point do they have a well-defined slope. Weierstrass constructed such a function in 1872, shocking the mathematical community. Without rigorous definitions of continuity and differentiability, you cannot even state why this is surprising, let alone prove it.

> **The lesson:** Rigor is not the enemy of intuition. It is its guardian. Analysis tells you when your intuition is trustworthy and when it is leading you astray.

---

## Epsilon-Delta Definition of Limits

The informal definition of a limit says: "f(x) approaches L as x approaches a." Analysis makes this precise.

### The Definition

> **lim(x->a) f(x) = L** means: for every epsilon > 0 (no matter how small), there exists a delta > 0 such that whenever 0 < |x - a| < delta, we have |f(x) - L| < epsilon.

### What This Means in Plain English

Your opponent picks an arbitrarily tight tolerance epsilon around L. You must respond with a neighborhood delta around a such that every x in that neighborhood (except possibly a itself) maps to a value within epsilon of L. If you can always win this game, no matter how small epsilon is, the limit is L.

> **Analogy:** Imagine a target with a bullseye of radius epsilon. Your job is to guarantee that any dart thrown from within delta of the center of the board hits within the bullseye. The limit exists if you can do this for any bullseye size, no matter how tiny.

### Why This Matters

The epsilon-delta definition eliminates vague language like "approaches" and "gets close to." It turns limits into a precise logical statement that can be verified or disproved. Every theorem in calculus about limits, derivatives, and integrals ultimately rests on this definition.

---

## Sequences and Series

### Sequences

A **sequence** is an ordered list of numbers: a_1, a_2, a_3, ... A sequence **converges** to a limit L if, for any epsilon > 0, all terms beyond some point are within epsilon of L.

Examples:
- 1, 1/2, 1/3, 1/4, ... converges to 0
- 1, -1, 1, -1, ... diverges (oscillates forever)
- 1, 2, 4, 8, 16, ... diverges (grows without bound)

### Series

A **series** is the sum of a sequence: S = a_1 + a_2 + a_3 + ... Formally, a series converges if the sequence of partial sums S_n = a_1 + a_2 + ... + a_n converges.

### Convergence Tests

| Test | Statement | When to Use |
|---|---|---|
| **Divergence test** | If a_n does not converge to 0, the series diverges | Always check this first |
| **Geometric series** | Sum of ar^n converges to a/(1-r) if \|r\| < 1 | When ratio between successive terms is constant |
| **p-series** | Sum of 1/n^p converges if p > 1 | Comparing with a known benchmark |
| **Comparison test** | If 0 <= a_n <= b_n and Sum b_n converges, so does Sum a_n | When you can bound your series by a known one |
| **Ratio test** | If lim |a_(n+1)/a_n| < 1, the series converges | Series involving factorials or exponentials |
| **Alternating series test** | If terms alternate sign, decrease in absolute value, and approach 0, the series converges | Alternating series |

### A Famous Surprise: The Harmonic Series

The series 1 + 1/2 + 1/3 + 1/4 + 1/5 + ... *diverges*. Even though the terms approach 0, the sum grows without bound. This is one of the earliest results that shows why the divergence test is necessary but not sufficient: terms going to zero is required for convergence but does not guarantee it.

---

## Continuity (Formal Definition)

In calculus, you learned that a continuous function is one you can draw "without lifting your pen." Analysis makes this precise:

> A function f is **continuous at a** if lim(x->a) f(x) = f(a).

This requires three things:
1. f(a) is defined.
2. The limit lim(x->a) f(x) exists.
3. The limit equals f(a).

### Types of Discontinuity

| Type | Description | Example |
|---|---|---|
| **Removable** | Limit exists but does not equal f(a) | f(x) = x^2/x at x = 0 (if defined as, say, 5) |
| **Jump** | Left and right limits both exist but differ | Step functions |
| **Essential** | Limit does not exist | sin(1/x) at x = 0 |

### The Intermediate Value Theorem (Rigorous Version)

If f is continuous on [a, b] and f(a) < 0 < f(b), then there exists some c in (a, b) where f(c) = 0. This theorem seems obvious but its proof requires the *completeness* of the real numbers, a property that analysis makes precise.

---

## Differentiation and Integration Revisited

### Differentiation

The derivative is defined as a limit:

> f'(a) = lim(h->0) [f(a+h) - f(a)] / h

Analysis rigorously proves the theorems you used in calculus: the chain rule, product rule, quotient rule, and the Mean Value Theorem. It also proves that differentiable functions are continuous (but the converse is false, as the Weierstrass function shows).

### Integration

The **Riemann integral** is defined as the limit of sums of rectangles (Riemann sums). Analysis proves that this limit exists for continuous functions and for functions with "few" discontinuities.

However, the Riemann integral has limitations. The **Lebesgue integral** (developed in the early 1900s) handles a much wider class of functions and has better theoretical properties, particularly for taking limits of integrals. Lebesgue integration is the foundation of modern probability theory.

### The Fundamental Theorem of Calculus (Rigorous)

The Fundamental Theorem of Calculus, which connects differentiation and integration, is proven rigorously in analysis. The precise statement requires careful hypotheses about continuity and differentiability. Without these hypotheses, the theorem can fail.

---

## Metric Spaces

### Generalized Distance

A **metric space** is a set X together with a function d(x, y) that measures "distance" between any two points, satisfying:

1. **d(x, y) >= 0** and d(x, y) = 0 if and only if x = y (distances are nonnegative; only identical points have zero distance)
2. **d(x, y) = d(y, x)** (distance is symmetric)
3. **d(x, z) <= d(x, y) + d(y, z)** (triangle inequality: the direct route is never longer than a detour)

### Examples

- **R^n with Euclidean distance:** The usual notion of distance. This is the prototype.
- **Discrete metric:** d(x, y) = 0 if x = y, and d(x, y) = 1 otherwise. Every pair of distinct points is equally "far apart."
- **Function spaces:** You can define a distance between functions, for instance d(f, g) = max |f(x) - g(x)| over some domain. This turns the set of continuous functions into a metric space.

> **Why this matters:** By abstracting the notion of distance, we can talk about convergence, continuity, and completeness in settings far beyond ordinary numbers and vectors. This is essential for functional analysis, which underpins quantum mechanics and partial differential equations.

---

## Completeness

A metric space is **complete** if every Cauchy sequence converges within the space. A Cauchy sequence is one where the terms get arbitrarily close to each other as you go further in the sequence.

- The real numbers R are complete. This is actually *the* defining property that distinguishes the reals from the rationals.
- The rationals Q are NOT complete. The sequence 1, 1.4, 1.41, 1.414, 1.4142, ... (approximations of sqrt(2)) is a Cauchy sequence in Q, but it does not converge to any rational number.

Completeness is why calculus "works" on the real numbers. Without it, limits might not exist, the Intermediate Value Theorem would fail, and the entire edifice of calculus would crumble.

---

## Complex Numbers Review

A **complex number** has the form z = a + bi, where a and b are real numbers and i = sqrt(-1).

| Component | Name | Meaning |
|---|---|---|
| a | Real part | The "ordinary" part |
| b | Imaginary part | The part along the new axis |
| \|z\| = sqrt(a^2 + b^2) | Modulus | Distance from the origin |
| theta = arctan(b/a) | Argument | Angle from the positive real axis |

Complex numbers can be visualized as points in a plane (the **complex plane** or **Argand diagram**). Addition corresponds to vector addition. Multiplication corresponds to rotating and scaling: multiply the moduli and add the arguments.

> **Euler's formula:** e^(i*theta) = cos(theta) + i*sin(theta). This single equation connects the exponential function, trigonometry, and complex numbers into one unified framework.

---

## Complex Functions

A **complex function** takes complex numbers as inputs and produces complex numbers as outputs: f: C -> C. Studying these functions reveals structure that is invisible in real analysis.

### Holomorphic Functions

A function is **holomorphic** (or **analytic**) if it is complex-differentiable, meaning the limit:

> f'(z) = lim(h->0) [f(z+h) - f(z)] / h

exists, where h is a *complex* number approaching 0 from any direction in the plane. This is a much stronger requirement than real differentiability because h can approach from infinitely many directions, not just from the left and right.

### The Cauchy-Riemann Equations

Write f(z) = u(x, y) + i*v(x, y), where z = x + iy. The function f is holomorphic if and only if:

> du/dx = dv/dy  and  du/dy = -dv/dx

These are the **Cauchy-Riemann equations**. They link the real and imaginary parts of a holomorphic function. One remarkable consequence: both u and v satisfy Laplace's equation (they are **harmonic functions**), which means complex analysis has deep connections to physics, including electrostatics, fluid flow, and heat conduction.

---

## Contour Integration

In real calculus, you integrate along the x-axis (a line). In complex analysis, you integrate along **contours**: curves in the complex plane.

### Cauchy's Integral Theorem

> If f is holomorphic inside and on a closed contour C, then the integral of f around C is zero.

This is astonishing. It says that the integral depends only on the *topology* of the contour (whether it encloses singularities), not on its exact shape. You can deform the contour freely, and the integral stays the same, as long as you do not cross any singularity.

### The Residue Theorem

When the contour *does* enclose singularities (points where f blows up), the integral is determined entirely by the **residues** at those singularities:

> Integral of f around C = 2*pi*i * (sum of residues inside C)

The **residue** at a singularity is a single number extracted from the Laurent series expansion of f at that point.

> **Why this matters practically:** The residue theorem can evaluate real integrals that are extremely difficult or impossible by real methods. Many integrals in physics and engineering are computed by "going complex": extending the problem to the complex plane, applying the residue theorem, and extracting the real answer.

---

## Power Series and Taylor Series

### Power Series

A **power series** is an infinite polynomial:

> f(z) = a_0 + a_1*z + a_2*z^2 + a_3*z^3 + ...

Every power series has a **radius of convergence** R: it converges for |z| < R and diverges for |z| > R.

### Taylor Series

If f is holomorphic at a point a, it can be expanded as a Taylor series:

> f(z) = f(a) + f'(a)(z-a) + f''(a)(z-a)^2/2! + ...

In complex analysis, a holomorphic function is *always* equal to its Taylor series within the radius of convergence. This is stronger than in real analysis, where a function can be infinitely differentiable but not equal to its Taylor series (the function e^(-1/x^2) is the classic counterexample on the real line).

### Practical Computation

Taylor series are the foundation of how computers evaluate functions like sin, cos, exp, and log. Your calculator does not "know" what sin(0.3) is. It computes:

> sin(0.3) approximately equals 0.3 - 0.3^3/6 + 0.3^5/120 - ...

using enough terms to achieve the desired precision. This is practical approximation powered by analysis.

---

## Fourier Analysis

### The Big Idea

Any "reasonable" periodic function can be decomposed into a sum of sines and cosines:

> f(x) = a_0/2 + sum of [a_n cos(nx) + b_n sin(nx)]

Each term is a pure frequency. The coefficients a_n and b_n tell you how much of each frequency is present in the original function.

> **Analogy:** A musical chord is a sum of pure tones. Fourier analysis is like an ear that can pick out each individual note from the combined sound. A prism decomposing white light into colors is Fourier analysis for light.

### Why Fourier Analysis Matters

| Application | How Fourier Analysis Is Used |
|---|---|
| Signal processing | Decompose audio/radio signals into frequency components |
| Image compression (JPEG) | Represent images as sums of spatial frequencies |
| Solving PDEs | Convert differential equations into algebraic equations |
| Quantum mechanics | Wave functions are analyzed in frequency (momentum) space |
| Medical imaging (MRI) | Reconstruct images from frequency-domain data |

### Convergence Issues

Not every function's Fourier series converges nicely. Analysis provides the rigorous conditions:

- If f is continuous and piecewise smooth, the Fourier series converges to f everywhere.
- At a jump discontinuity, the Fourier series converges to the average of the left and right limits.
- The **Gibbs phenomenon**: near a jump discontinuity, the partial sums of the Fourier series overshoot by about 9%, no matter how many terms you include. This is a genuine mathematical fact, not a computational artifact.

---

## The Broader Perspective: Why Rigor Matters

Analysis exists because mathematicians discovered, painfully and repeatedly, that intuition alone is not enough. Here is a summary of some traps that rigor protects against:

| Intuitive Belief | Reality |
|---|---|
| If the terms go to 0, the series converges | False (harmonic series) |
| Every continuous function is differentiable "almost everywhere" | False (Weierstrass function: continuous everywhere, differentiable nowhere) |
| You can always interchange limits and integrals | False (counterexamples abound; dominated convergence theorem gives conditions) |
| A bounded sequence always converges | False (it has a convergent subsequence, by Bolzano-Weierstrass, but may not converge itself) |
| Every subset of the real line has a well-defined "length" | False (non-measurable sets exist, by the Axiom of Choice) |

> **The takeaway:** Analysis is not about making mathematics difficult. It is about making mathematics *reliable*. Engineers, physicists, and computer scientists can confidently use calculus because analysts have verified, theorem by theorem, that the foundations are solid.

---

## Key Takeaways

> **Real analysis makes calculus rigorous and reveals the conditions under which our intuitive tools actually work. Complex analysis extends the framework to the complex plane, where functions are better behaved and theorems are more powerful.** Together, they provide the bedrock on which modern mathematics, physics, and engineering are built.

The epsilon-delta definition of a limit is the thread from which the entire tapestry is woven. From it come continuity, differentiation, integration, convergence of series, and all the theorems that connect them. Complex analysis then shows that extending to the complex plane is not a complication but a simplification: holomorphic functions are infinitely differentiable, equal to their Taylor series, and amenable to the powerful residue theorem.

Fourier analysis completes the picture by showing that functions themselves can be decomposed into simple building blocks, just as vectors can be decomposed into basis components in linear algebra. The parallel is not a coincidence: function spaces are vector spaces, and Fourier analysis is a change of basis.

---

*Next: [Topology](topology.md)*
