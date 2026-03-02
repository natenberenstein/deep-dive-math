# Geometry and Trigonometry: Shape, Space, and Measurement

Geometry is the oldest branch of mathematics after arithmetic. It began with practical problems — measuring land, building temples, navigating the seas — and grew into one of the most elegant and rigorous intellectual frameworks in human history. Trigonometry, born from geometry's study of triangles, extends those ideas into a powerful toolkit for measuring anything involving angles and periodic patterns.

---

## Euclidean Geometry: The Foundation

Euclid of Alexandria (circa 300 BCE) organized the geometric knowledge of his time into *The Elements*, a work so influential that it remained the standard textbook for over 2,000 years. Euclid's approach was revolutionary: start from a handful of self-evident assumptions (axioms) and derive everything else through logical proof.

### The Basic Objects

| Object | Description | Dimension |
|--------|-------------|-----------|
| Point | A location with no size | 0 |
| Line | Extends infinitely in both directions, has no width | 1 |
| Plane | A flat surface extending infinitely | 2 |

From these, we build everything.

### Angles

An **angle** is formed by two rays sharing a common endpoint (the vertex). Angles are measured in **degrees** (360 in a full rotation) or **radians** (2pi in a full rotation).

| Angle Type | Measure |
|------------|---------|
| Acute | Less than 90 degrees |
| Right | Exactly 90 degrees |
| Obtuse | Between 90 and 180 degrees |
| Straight | Exactly 180 degrees |

> **Why 360 degrees?** The Babylonians used a base-60 number system, and 360 is close to the number of days in a year. It is also highly divisible (by 2, 3, 4, 5, 6, 8, 9, 10, 12, 15, 18, 20, 24, 30, 36, 40, 45, 60, 72, 90, 120, 180), making it convenient for dividing circles into equal parts.

### Triangles

A triangle is the simplest polygon — three sides, three angles, always adding up to 180 degrees. Triangles are the workhorses of geometry because *any* polygon can be divided into triangles.

**Types by sides:**
- **Equilateral:** all three sides equal (and all angles are 60 degrees)
- **Isosceles:** two sides equal
- **Scalene:** no sides equal

**Types by angles:**
- **Acute:** all angles less than 90 degrees
- **Right:** one angle is exactly 90 degrees
- **Obtuse:** one angle greater than 90 degrees

### Circles

A **circle** is the set of all points at a fixed distance (the **radius**, `r`) from a central point. Key measurements:

- **Diameter:** `d = 2r`
- **Circumference:** `C = 2πr`
- **Area:** `A = πr^2`

The number **pi** (approximately 3.14159...) is the ratio of any circle's circumference to its diameter. It is irrational — its decimal expansion never terminates or repeats.

---

## Key Theorems

### The Pythagorean Theorem

> In a right triangle, the square of the hypotenuse equals the sum of the squares of the other two sides: **a^2 + b^2 = c^2**

This is arguably the most famous theorem in all of mathematics. There are over 400 known proofs. Here is one of the most elegant.

**Proof (by rearrangement):**

Consider a square with side length `(a + b)`. We can tile this square in two different ways:

**Arrangement 1:** Place four copies of the right triangle (with legs `a` and `b`, hypotenuse `c`) inside the square, arranged so their hypotenuses form an inner square with side `c`.

- Area of outer square: `(a + b)^2`
- Area of four triangles: `4 · (1/2)ab = 2ab`
- Area of inner square: `c^2`
- Therefore: `(a + b)^2 = 4 · (1/2)ab + c^2`

**Arrangement 2:** Expand the left side:

```
a^2 + 2ab + b^2 = 2ab + c^2
```

Subtract `2ab` from both sides:

```
a^2 + b^2 = c^2  ∎
```

**Example:** A right triangle with legs 3 and 4 has hypotenuse `√(9 + 16) = √25 = 5`. The triple (3, 4, 5) is the most famous **Pythagorean triple** — a set of three positive integers satisfying the theorem.

### Triangle Congruence

Two triangles are **congruent** (identical in shape and size) if any of these conditions holds:

- **SSS (Side-Side-Side):** All three pairs of corresponding sides are equal.
- **SAS (Side-Angle-Side):** Two pairs of sides and the angle between them are equal.
- **ASA (Angle-Side-Angle):** Two pairs of angles and the side between them are equal.
- **AAS (Angle-Angle-Side):** Two pairs of angles and a non-included side are equal.

Note: **SSA is NOT sufficient** — two different triangles can have the same two sides and a non-included angle (the "ambiguous case").

### Triangle Similarity

Two triangles are **similar** (same shape, possibly different size) if their corresponding angles are equal. This implies their corresponding sides are proportional.

**Example:** If triangle ABC has angles 30-60-90 and triangle DEF has angles 30-60-90, then:

```
AB/DE = BC/EF = AC/DF
```

This property is the foundation of trigonometry.

---

## Deriving Area and Volume Formulas

Rather than memorizing formulas, let us understand where they come from.

### Area of a Parallelogram

A parallelogram can be cut and rearranged into a rectangle with the same base and height. Therefore:

```
Area of parallelogram = base × height
```

### Area of a Triangle

A triangle is exactly half of a parallelogram (draw the diagonal of a parallelogram):

```
Area of triangle = (1/2) × base × height
```

### Area of a Circle

Imagine slicing a circle into many thin wedges and rearranging them into an approximate rectangle. The "width" of this rectangle is half the circumference (`πr`), and the "height" is the radius (`r`):

```
Area ≈ πr × r = πr^2
```

As the slices get thinner, the approximation becomes exact. This is essentially a calculus argument, which Archimedes discovered 2,000 years before calculus was formally invented.

### Volume of a Cylinder

A cylinder is a stack of circles. The volume is the area of the base times the height:

```
V = πr^2 × h
```

### Volume of a Cone

It takes exactly **three** cones to fill a cylinder of the same base and height (this can be demonstrated by pouring water). Therefore:

```
V = (1/3)πr^2h
```

### Volume of a Sphere

Using calculus (or Cavalieri's principle), one can show:

```
V = (4/3)πr^3
```

Archimedes considered this his greatest discovery and asked for it to be inscribed on his tombstone.

---

## Coordinate Geometry

Rene Descartes's great insight (1637) was to place geometry on a grid — the **Cartesian plane** — so that every geometric object can be described by equations, and every equation can be visualized as a geometric object.

### The Distance Formula

The distance between two points `(x_1, y_1)` and `(x_2, y_2)` is a direct application of the Pythagorean theorem:

```
d = √((x_2 - x_1)^2 + (y_2 - y_1)^2)
```

The horizontal leg is `|x_2 - x_1|`, the vertical leg is `|y_2 - y_1|`, and the distance is the hypotenuse.

### Slope

The **slope** of a line measures its steepness — how much it rises for each unit of horizontal movement:

```
m = (y_2 - y_1) / (x_2 - x_1) = rise / run
```

- Positive slope: line goes up from left to right
- Negative slope: line goes down from left to right
- Zero slope: horizontal line
- Undefined slope: vertical line

### Equations of Lines

**Slope-intercept form:** `y = mx + b` (where `m` is slope, `b` is y-intercept)

**Point-slope form:** `y - y_1 = m(x - x_1)` (useful when you know a point and the slope)

**Standard form:** `Ax + By = C`

**Example:** Find the equation of the line through (1, 3) and (4, 9).

```
Slope: m = (9 - 3) / (4 - 1) = 6/3 = 2
Using point-slope: y - 3 = 2(x - 1)
Simplifying: y = 2x + 1
```

### Equations of Circles

A circle with center `(h, k)` and radius `r` has the equation:

```
(x - h)^2 + (y - k)^2 = r^2
```

This is the distance formula in disguise: it says "the distance from `(x, y)` to the center `(h, k)` equals `r`."

---

## Transformations

Geometric **transformations** are operations that move or change figures in the plane.

### Translation

A **translation** slides every point the same distance in the same direction:

```
(x, y) → (x + a, y + b)
```

Translations preserve size, shape, and orientation.

### Rotation

A **rotation** turns the figure around a fixed point by a given angle. A rotation by angle `θ` around the origin:

```
(x, y) → (x cos θ - y sin θ, x sin θ + y cos θ)
```

Rotations preserve size and shape but change orientation.

### Reflection

A **reflection** flips the figure across a line (the "mirror line").

- Reflection across the x-axis: `(x, y) → (x, -y)`
- Reflection across the y-axis: `(x, y) → (-x, y)`
- Reflection across `y = x`: `(x, y) → (y, x)`

Reflections preserve size and shape but reverse orientation (like a mirror image).

### Dilation

A **dilation** scales the figure by a factor `k` from a center point:

```
(x, y) → (kx, ky)   (centered at the origin)
```

Dilations preserve shape and angles but change size (unless `k = 1` or `k = -1`).

> **Key insight:** Transformations that preserve distances (translations, rotations, reflections) are called **isometries** or **rigid motions**. They are the foundation of the mathematical study of symmetry.

---

## Introduction to Trigonometry

### The Core Idea: Ratios in Right Triangles

Trigonometry begins with a simple observation: in similar right triangles, the ratios of corresponding sides are always the same, regardless of the triangle's size. These ratios depend only on the angles.

For a right triangle with an acute angle `θ`:

| Ratio | Name | Definition |
|-------|------|------------|
| Opposite / Hypotenuse | **Sine** (`sin θ`) | The "height" ratio |
| Adjacent / Hypotenuse | **Cosine** (`cos θ`) | The "width" ratio |
| Opposite / Adjacent | **Tangent** (`tan θ`) | The "steepness" ratio |

> **Mnemonic:** SOH-CAH-TOA (Sine = Opposite/Hypotenuse, Cosine = Adjacent/Hypotenuse, Tangent = Opposite/Adjacent).

### Worked Example

A ladder 10 meters long leans against a wall, making a 65-degree angle with the ground. How high up the wall does it reach?

```
sin(65°) = opposite / hypotenuse = height / 10
height = 10 × sin(65°) ≈ 10 × 0.906 = 9.06 meters
```

### The Unit Circle

The **unit circle** is a circle of radius 1 centered at the origin. It extends trigonometry beyond right triangles to *any* angle — even negative angles or angles greater than 360 degrees.

For any angle `θ`, draw a ray from the origin at angle `θ` from the positive x-axis. Where this ray meets the unit circle, the coordinates are:

```
(cos θ, sin θ)
```

This single definition is the key to all of trigonometry. Every property of sine and cosine can be understood by looking at points moving around the unit circle.

**Key values:**

| Angle (degrees) | Angle (radians) | sin θ | cos θ | tan θ |
|-----------------|-----------------|-------|-------|-------|
| 0 | 0 | 0 | 1 | 0 |
| 30 | π/6 | 1/2 | √3/2 | 1/√3 |
| 45 | π/4 | √2/2 | √2/2 | 1 |
| 60 | π/3 | √3/2 | 1/2 | √3 |
| 90 | π/2 | 1 | 0 | undefined |

### Why Radians?

A **radian** is the angle subtended by an arc equal in length to the radius. One full revolution is `2π` radians (since the circumference is `2πr`, and dividing by `r` gives `2π`).

Radians are the natural unit for angles because they make calculus formulas clean. For example, the derivative of `sin(x)` is `cos(x)` only when x is measured in radians.

---

## Key Trigonometric Identities

### The Pythagorean Identity

Since the point `(cos θ, sin θ)` lies on the unit circle `x^2 + y^2 = 1`, we get:

```
sin^2 θ + cos^2 θ = 1
```

This is the Pythagorean theorem in disguise.

### Addition Formulas

```
sin(A + B) = sin A cos B + cos A sin B
cos(A + B) = cos A cos B - sin A sin B
```

These can be derived geometrically using the unit circle and the distance formula.

### Double Angle Formulas

Setting `A = B` in the addition formulas:

```
sin(2A) = 2 sin A cos A
cos(2A) = cos^2 A - sin^2 A = 2cos^2 A - 1 = 1 - 2sin^2 A
```

### The Law of Sines and Cosines

For any triangle (not just right triangles) with sides `a`, `b`, `c` and opposite angles `A`, `B`, `C`:

**Law of Sines:**

```
a / sin A = b / sin B = c / sin C
```

**Law of Cosines** (generalizes the Pythagorean theorem):

```
c^2 = a^2 + b^2 - 2ab cos C
```

When `C = 90°`, `cos C = 0`, and this reduces to `c^2 = a^2 + b^2`.

---

## Applications

### Surveying and Navigation

Trigonometry was developed precisely for measuring distances that cannot be measured directly. A surveyor can measure the angle to the top of a mountain from two different positions and use the law of sines to calculate the mountain's height — without ever climbing it.

### Architecture

Every arch, dome, and roof truss involves triangles. Architects use trigonometry to calculate load-bearing angles, the pitch of roofs, and the curvature of arches.

### Computer Graphics

Every rotation, projection, and lighting calculation in 3D computer graphics relies on trigonometry. When a video game rotates a character, it uses the rotation formulas:

```
x' = x cos θ - y sin θ
y' = x sin θ + y cos θ
```

Thousands of these calculations happen every frame.

### Signal Processing

Sound waves, radio waves, and light waves are all sinusoidal — they can be described by sine and cosine functions. The **Fourier transform**, which decomposes any signal into a sum of sine waves, is one of the most important tools in modern technology. It powers everything from music compression (MP3) to medical imaging (MRI).

---

## A Brief Look at Non-Euclidean Geometry

For over 2,000 years, mathematicians tried to prove Euclid's fifth postulate (the "parallel postulate") from the other four. The parallel postulate states: given a line and a point not on it, there is exactly one line through the point parallel to the given line.

In the 19th century, Bolyai, Lobachevsky, and Gauss independently realized that consistent geometries exist where this postulate is *false*.

### Hyperbolic Geometry

In hyperbolic geometry, through a point not on a line, there are **infinitely many** lines that do not intersect the given line. Think of a saddle-shaped surface. In this geometry:

- The angles of a triangle sum to **less than** 180 degrees.
- Circles grow exponentially with their radius.

### Spherical (Elliptic) Geometry

On the surface of a sphere, "lines" are great circles (like the equator or lines of longitude). Through a point not on a line, there are **no** parallel lines — every two great circles intersect.

- The angles of a triangle sum to **more than** 180 degrees.
- A triangle can have three right angles (think of the triangle formed by the North Pole and two points on the equator 90 degrees apart).

> **Key insight:** Non-Euclidean geometry is not just a mathematical curiosity. Einstein's general theory of relativity describes gravity as the curvature of spacetime. The geometry of the universe is non-Euclidean — massive objects literally bend the space around them.

---

## Summary

| Topic | Core Idea |
|-------|-----------|
| Euclidean geometry | The study of shape and space based on axioms and logical proof |
| Pythagorean theorem | The fundamental relationship between sides of a right triangle |
| Coordinate geometry | Merging algebra and geometry through the Cartesian plane |
| Transformations | Systematic ways to move and resize geometric figures |
| Trigonometry | The study of angle-side ratios, extended via the unit circle |
| Trig identities | Relationships between trig functions, rooted in the Pythagorean theorem |
| Non-Euclidean geometry | Consistent geometries where the parallel postulate does not hold |

Geometry and trigonometry provide the spatial intuition and measurement tools that the rest of mathematics — especially calculus — builds upon. The connection between geometric shapes and algebraic equations, established by Descartes, remains one of the most powerful ideas in all of mathematics.

---

*Next: [Calculus](calculus.md)*
