# Calculus: The Mathematics of Change

Calculus is the most powerful mathematical tool ever invented by humans. It was developed independently by Isaac Newton and Gottfried Wilhelm Leibniz in the late 17th century, and it fundamentally transformed our ability to understand and predict the natural world. Where algebra deals with static relationships and geometry with fixed shapes, calculus deals with *change* — quantities that are moving, growing, shrinking, curving, or flowing.

---

## The Two Big Questions

All of calculus stems from two deceptively simple questions:

1. **How fast is something changing at this exact instant?** (This leads to *derivatives*.)
2. **How much of something has accumulated over time?** (This leads to *integrals*.)

These questions are everywhere:

- A doctor monitors how fast a drug concentration is changing in the bloodstream.
- A physicist calculates the total work done by a varying force.
- An economist measures how quickly inflation is accelerating.
- An engineer computes the total amount of water flowing through a pipe.

The miracle of calculus is that these two questions, which seem unrelated, turn out to be **deeply connected** — two sides of the same coin. This connection is the Fundamental Theorem of Calculus, which we will build toward.

---

## Limits: The Foundation

Before we can talk about instantaneous rates of change, we need to address a philosophical problem: how do you measure something at a single instant? Speed is distance divided by time, but at a single instant, both distance and time are zero, giving us the meaningless expression `0/0`.

The solution is the **limit** — the central idea that makes calculus work.

### Intuitive Definition

The **limit** of `f(x)` as `x` approaches `a` is the value that `f(x)` gets closer and closer to, even if `f(a)` itself is undefined.

**Example:** Consider `f(x) = (x^2 - 1)/(x - 1)`. At `x = 1`, this is `0/0` — undefined. But let us see what happens as x *approaches* 1:

| x | f(x) |
|---|------|
| 0.9 | 1.9 |
| 0.99 | 1.99 |
| 0.999 | 1.999 |
| 1.001 | 2.001 |
| 1.01 | 2.01 |
| 1.1 | 2.1 |

The values approach 2 from both sides. We write:

```
lim (x→1) (x^2 - 1)/(x - 1) = 2
```

Algebraically, we can confirm this by factoring: `(x^2 - 1)/(x - 1) = (x+1)(x-1)/(x-1) = x+1`, which equals 2 when `x = 1`.

> **Analogy:** A limit is like asking "what floor is the elevator heading toward?" You can answer this even if the elevator never actually reaches that floor.

### Key Limit Properties

Limits obey the rules you would expect:

- `lim [f(x) + g(x)] = lim f(x) + lim g(x)`
- `lim [f(x) · g(x)] = lim f(x) · lim g(x)`
- `lim [f(x) / g(x)] = lim f(x) / lim g(x)` (provided the denominator limit is not zero)

---

## Derivatives: Measuring Instantaneous Change

### The Slope of a Tangent Line

Consider a curve `y = f(x)`. The **average rate of change** between two points is the slope of the line connecting them (called a **secant line**):

```
Average rate of change = [f(x + h) - f(x)] / h
```

As `h` gets smaller, the secant line approaches the **tangent line** — the line that just touches the curve at a single point. The slope of this tangent line is the **instantaneous rate of change**, or the **derivative**:

```
f'(x) = lim (h→0) [f(x + h) - f(x)] / h
```

### Worked Example: Deriving the Derivative of x^2

Let `f(x) = x^2`. Using the definition:

```
f'(x) = lim (h→0) [(x + h)^2 - x^2] / h
       = lim (h→0) [x^2 + 2xh + h^2 - x^2] / h
       = lim (h→0) [2xh + h^2] / h
       = lim (h→0) [2x + h]
       = 2x
```

So the derivative of `x^2` is `2x`. This tells us:
- At `x = 1`, the slope of the tangent line is `2(1) = 2`
- At `x = 3`, the slope is `2(3) = 6`
- At `x = 0`, the slope is `0` (the tangent is horizontal — this is the bottom of the parabola)

### Physical Interpretation

If `s(t)` represents position as a function of time:
- `s'(t)` = velocity (rate of change of position)
- `s''(t)` = acceleration (rate of change of velocity)

**Example:** A ball thrown upward has position `s(t) = -16t^2 + 64t + 5` feet (where t is seconds).

```
Velocity: v(t) = s'(t) = -32t + 64
Acceleration: a(t) = s''(t) = -32 ft/s^2
```

The acceleration is constant at -32 ft/s^2 (gravity). The ball reaches its highest point when velocity equals zero: `-32t + 64 = 0`, so `t = 2` seconds. The maximum height is `s(2) = -16(4) + 64(2) + 5 = 69` feet.

---

## Rules of Differentiation

Computing derivatives from the limit definition every time would be tedious. Fortunately, we can derive general rules.

### The Power Rule

If `f(x) = x^n`, then `f'(x) = nx^{n-1}`.

| Function | Derivative |
|----------|------------|
| `x^3` | `3x^2` |
| `x^{10}` | `10x^9` |
| `x^{1/2} = √x` | `(1/2)x^{-1/2}` |
| `x^{-1} = 1/x` | `-x^{-2} = -1/x^2` |

### The Product Rule

If `f(x) = u(x) · v(x)`, then:

```
f'(x) = u'(x) · v(x) + u(x) · v'(x)
```

> **Mnemonic:** "The derivative of the first times the second, plus the first times the derivative of the second."

**Example:** Find the derivative of `f(x) = x^2 · sin(x)`.

```
f'(x) = 2x · sin(x) + x^2 · cos(x)
```

### The Chain Rule

If `f(x) = g(h(x))` — a function inside a function — then:

```
f'(x) = g'(h(x)) · h'(x)
```

> **Analogy:** If a gear turns a gear that turns a wheel, the final speed is the product of the gear ratios. The chain rule is the mathematical version of this.

**Example:** Find the derivative of `f(x) = (3x + 1)^5`.

Let `h(x) = 3x + 1` and `g(u) = u^5`.

```
f'(x) = 5(3x + 1)^4 · 3 = 15(3x + 1)^4
```

### Other Important Derivatives

| Function | Derivative |
|----------|------------|
| `sin(x)` | `cos(x)` |
| `cos(x)` | `-sin(x)` |
| `e^x` | `e^x` |
| `ln(x)` | `1/x` |

> **Key insight:** The function `e^x` is its own derivative. This is not a coincidence — it is the *defining property* of the number `e`. No other base has this property, which is why `e` appears so often in mathematics and science.

---

## Applications of Derivatives

### Optimization

To find the maximum or minimum of a function, set its derivative equal to zero (because at a peak or valley, the tangent line is horizontal).

**Example:** A farmer has 200 meters of fencing and wants to enclose the largest possible rectangular area against a river (so only three sides need fencing).

Let `x` be the width. Then the length is `200 - 2x`, and the area is:

```
A(x) = x(200 - 2x) = 200x - 2x^2
```

Take the derivative and set it to zero:

```
A'(x) = 200 - 4x = 0
x = 50
```

The maximum area is `A(50) = 50 × 100 = 5000` square meters.

We can verify this is a maximum (not a minimum) by checking the second derivative: `A''(x) = -4 < 0`, which confirms the function is concave down — it is indeed a peak.

### Related Rates

When multiple quantities change simultaneously, derivatives let us relate their rates of change.

**Example:** A spherical balloon is being inflated. When the radius is 5 cm, it is increasing at 2 cm/s. How fast is the volume increasing?

```
V = (4/3)πr^3
dV/dt = 4πr^2 · (dr/dt)
dV/dt = 4π(5)^2 · (2) = 200π ≈ 628.3 cm^3/s
```

---

## Integrals: Accumulation and Area

### The Motivating Problem

How do you find the area of a region with curved boundaries? For rectangles, the formula is simple: width times height. But what about the area under a curve?

### Riemann Sums

The idea: approximate the curved region with many thin rectangles, then take the limit as the rectangles become infinitely narrow.

If we divide the interval `[a, b]` into `n` equal parts, each of width `Δx = (b - a)/n`, and evaluate the function at each point:

```
Area ≈ Σ f(x_i) · Δx    (sum over i = 1 to n)
```

As `n → ∞`, this sum approaches the exact area. We write:

```
∫_a^b f(x) dx = lim (n→∞) Σ f(x_i) · Δx
```

The integral sign `∫` is an elongated "S" for "sum" — it represents the limit of infinitely many infinitesimally thin rectangles.

### Antiderivatives

An **antiderivative** of `f(x)` is a function `F(x)` whose derivative is `f(x)`: `F'(x) = f(x)`.

**Examples:**

| f(x) | F(x) (antiderivative) |
|-------|----------------------|
| `x^2` | `x^3/3 + C` |
| `cos(x)` | `sin(x) + C` |
| `e^x` | `e^x + C` |
| `1/x` | `ln|x| + C` |

The `+ C` is crucial — it represents an arbitrary constant, because the derivative of a constant is zero. For example, both `x^3/3 + 7` and `x^3/3 - 42` have derivative `x^2`.

---

## The Fundamental Theorem of Calculus

This is the crown jewel of calculus. It says:

> **If `F` is an antiderivative of `f`, then:**
> ```
> ∫_a^b f(x) dx = F(b) - F(a)
> ```

### Why This Is Remarkable

The left side is about **area** — a geometric concept involving limits of sums. The right side is about **antiderivatives** — an algebraic concept involving reversing differentiation. The Fundamental Theorem says these two seemingly different operations are inverses of each other.

Think of it this way:
- Differentiation asks: "Given position, what is velocity?"
- Integration asks: "Given velocity, what is total displacement?"

These are inverse questions. If you know the velocity at every instant, you can recover the total distance traveled — and that is exactly what integration does.

### Worked Example

Find the area under `f(x) = x^2` from `x = 0` to `x = 3`.

**Step 1:** Find an antiderivative: `F(x) = x^3/3`

**Step 2:** Apply the Fundamental Theorem:

```
∫_0^3 x^2 dx = F(3) - F(0) = 27/3 - 0/3 = 9
```

The area is 9 square units.

Without the Fundamental Theorem, we would need to compute the limit of a Riemann sum — a much more laborious process that yields the same answer.

---

## Techniques of Integration

Not all integrals are as straightforward as the previous example. Here are key techniques.

### Substitution (Reverse Chain Rule)

If the integrand contains a function and its derivative, substitution simplifies the problem.

**Example:** `∫ 2x · cos(x^2) dx`

Let `u = x^2`, so `du = 2x dx`:

```
∫ cos(u) du = sin(u) + C = sin(x^2) + C
```

### Integration by Parts (Reverse Product Rule)

```
∫ u dv = uv - ∫ v du
```

**Example:** `∫ x · e^x dx`

Let `u = x` (so `du = dx`) and `dv = e^x dx` (so `v = e^x`):

```
∫ x · e^x dx = x · e^x - ∫ e^x dx = x · e^x - e^x + C = e^x(x - 1) + C
```

### Partial Fractions

For rational functions (polynomial divided by polynomial), decompose into simpler fractions.

**Example:** `∫ 1/(x^2 - 1) dx = ∫ 1/((x-1)(x+1)) dx`

Decompose: `1/((x-1)(x+1)) = (1/2)/(x-1) - (1/2)/(x+1)`

```
∫ = (1/2) ln|x-1| - (1/2) ln|x+1| + C
```

---

## Applications of Integrals

### Area Between Curves

The area between `f(x)` (upper curve) and `g(x)` (lower curve) from `a` to `b`:

```
Area = ∫_a^b [f(x) - g(x)] dx
```

### Volume of Revolution

Rotating a curve around an axis creates a 3D solid. The **disk method** says:

```
Volume = ∫_a^b π[f(x)]^2 dx
```

**Example:** Rotating `f(x) = √x` around the x-axis from 0 to 4:

```
V = ∫_0^4 π(√x)^2 dx = π ∫_0^4 x dx = π[x^2/2]_0^4 = π(8 - 0) = 8π
```

### Probability

For a continuous probability distribution with density function `f(x)`:

```
P(a ≤ X ≤ b) = ∫_a^b f(x) dx
```

The total probability must be 1: `∫_{-∞}^{∞} f(x) dx = 1`.

This connects calculus directly to probability theory — you cannot do serious probability without integration.

---

## Introduction to Multivariable Calculus

Real-world functions often depend on more than one variable. Temperature depends on position (x, y, z) and time (t). The cost of manufacturing depends on materials, labor, and quantity.

### Partial Derivatives

When a function `f(x, y)` depends on two variables, the **partial derivative** with respect to `x` measures how `f` changes as `x` varies while `y` is held constant:

```
∂f/∂x = lim (h→0) [f(x + h, y) - f(x, y)] / h
```

**Example:** If `f(x, y) = x^2y + 3xy^2`, then:

```
∂f/∂x = 2xy + 3y^2    (treat y as a constant)
∂f/∂y = x^2 + 6xy     (treat x as a constant)
```

### The Gradient

The **gradient** of a function `f(x, y)` is a vector pointing in the direction of steepest ascent:

```
∇f = (∂f/∂x, ∂f/∂y)
```

> **Analogy:** If `f(x, y)` represents the altitude of a mountain at each point `(x, y)`, the gradient at any point tells you which direction to walk to go uphill most steeply, and how steep the climb is.

### Connection to Machine Learning

In machine learning, a model is trained by minimizing a **loss function** `L(w_1, w_2, ..., w_n)` that depends on many parameters (weights). The gradient `∇L` tells you how to adjust the weights to reduce the error most efficiently.

**Gradient descent** is the fundamental optimization algorithm:

```
w_new = w_old - α · ∇L(w_old)
```

where `α` is the **learning rate** — how big a step to take. This is calculus in action, powering everything from image recognition to language models.

- The gradient tells you *which direction* to move.
- The learning rate tells you *how far* to move.
- The process repeats until the loss is minimized (or close enough).

This is why calculus is a prerequisite for understanding modern AI: training a neural network is fundamentally an exercise in multivariable calculus.

---

## Summary

| Concept | Core Idea |
|---------|-----------|
| Limits | Describing the value a function approaches |
| Derivatives | Instantaneous rate of change (slope of tangent line) |
| Differentiation rules | Power rule, product rule, chain rule |
| Optimization | Find extrema by setting the derivative to zero |
| Integrals | Accumulated total (area under a curve) |
| Fundamental Theorem | Differentiation and integration are inverse operations |
| Integration techniques | Substitution, parts, partial fractions |
| Partial derivatives | Rate of change with respect to one variable, holding others fixed |
| Gradient | Direction of steepest ascent; foundation of ML optimization |

> **Key insight:** Calculus gives us the power to analyze anything that changes continuously. Its two big ideas — derivatives (local change) and integrals (global accumulation) — are connected by the Fundamental Theorem, making them two views of the same underlying reality.

---

*Next: [Probability and Statistics](probability-and-statistics.md)*
