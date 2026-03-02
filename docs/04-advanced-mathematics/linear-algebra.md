# Linear Algebra

Linear algebra is arguably the most practically important branch of advanced mathematics. It is the language of data, the engine of machine learning, the backbone of computer graphics, and the framework physicists use to describe quantum mechanics. If calculus is the mathematics of change, linear algebra is the mathematics of *structure in multiple dimensions*.

Every time you search the web, watch a recommended video, or ask an AI a question, linear algebra is working behind the scenes. This chapter will show you why.

---

## Why Linear Algebra Matters

In the core branches, you learned to solve equations like `3x + 5 = 20`. That is one equation with one unknown. But the real world rarely gives us just one equation. Consider:

- A business tracking revenue across 50 product lines over 12 months
- A neural network with millions of parameters being adjusted simultaneously
- A physicist modeling forces acting on an object in three-dimensional space

All of these require solving *many* equations with *many* unknowns at the same time. Linear algebra gives us the tools to do this efficiently and to understand the geometry hidden inside those systems.

---

## Vectors

### The Geometric View

A **vector** is a quantity that has both a *magnitude* (size) and a *direction*. Think of an arrow drawn in space. The arrow from your house to the grocery store is a vector: it tells you how far to go and in which direction.

> **Analogy:** A scalar is like saying "drive 5 miles." A vector is like saying "drive 5 miles northeast." The direction makes all the difference.

In two dimensions, we can draw vectors as arrows on a flat plane. In three dimensions, arrows in space. But the real power of linear algebra is that we can work with vectors in 4, 100, or even a million dimensions, far beyond what we can visualize.

### The Algebraic View

Algebraically, a vector is simply an ordered list of numbers:

- A 2D vector: **v** = (3, 4)
- A 3D vector: **v** = (1, -2, 5)
- A 1000D vector: **v** = (v_1, v_2, ..., v_1000)

Each number is called a **component**. In machine learning, a single data point (say, a patient's medical record with 50 measured features) is represented as a 50-dimensional vector. An image with 1 million pixels is a vector with 1 million components.

### Connecting the Two Views

The geometric and algebraic views are two sides of the same coin. The vector (3, 4) can be drawn as an arrow pointing 3 units right and 4 units up. Its magnitude (length) is sqrt(3^2 + 4^2) = 5. Every algebraic operation we perform has a geometric meaning, and every geometric intuition can be translated into algebra.

---

## Vector Operations

### Addition

Adding vectors means combining them tip-to-tail:

- (2, 3) + (1, -1) = (3, 2)

Geometrically, walk along the first arrow, then from its tip walk along the second arrow. The result is where you end up.

### Scalar Multiplication

Multiplying a vector by a number (scalar) stretches or shrinks it:

- 3 * (2, 1) = (6, 3)

A negative scalar reverses the direction. Multiplying by 0.5 halves the length.

### The Dot Product

The **dot product** takes two vectors and produces a single number:

- (2, 3) . (4, -1) = 2*4 + 3*(-1) = 8 - 3 = 5

The dot product has a beautiful geometric interpretation:

> **a . b = |a| |b| cos(theta)**

where theta is the angle between the two vectors. This means:

| Dot Product Value | Geometric Meaning |
|---|---|
| Positive | Vectors point in roughly the same direction |
| Zero | Vectors are perpendicular (at 90 degrees) |
| Negative | Vectors point in roughly opposite directions |

**Why this matters for AI:** In machine learning, the dot product measures *similarity*. If two data vectors have a large positive dot product, they are "similar." Search engines, recommendation systems, and large language models all rely on this idea.

### The Cross Product

The **cross product** (defined only in 3D) takes two vectors and produces a *new vector* perpendicular to both:

- (1, 0, 0) x (0, 1, 0) = (0, 0, 1)

The magnitude of the cross product equals the area of the parallelogram formed by the two input vectors. This is essential in physics (torque, angular momentum) and computer graphics (computing surface normals).

---

## Matrices

### What Is a Matrix?

A **matrix** is a rectangular grid of numbers:

```
A = | 2  1 |
    | 3  4 |
```

This is a 2x2 matrix (2 rows, 2 columns). Matrices can be any size: 3x3, 100x50, or 10000x10000.

### What Do Matrices Represent?

Matrices have several interpretations, all of which turn out to be the same idea in disguise:

1. **A transformation.** A matrix can rotate, stretch, shear, or reflect space. When you multiply a matrix by a vector, you *transform* that vector.
2. **A system of equations.** Each row of a matrix can represent one equation in a system.
3. **A collection of data.** A spreadsheet is a matrix. Rows might be customers; columns might be features.
4. **A linear map.** In more abstract terms, a matrix represents a function that maps vectors to vectors while preserving the operations of addition and scalar multiplication.

> **Analogy:** Think of a matrix as a *machine*. You feed in a vector, and the machine outputs a new vector. The matrix tells the machine what to do: rotate it, stretch it, project it, or some combination.

### Matrix Operations

**Addition:** Add corresponding entries. Both matrices must be the same size.

**Scalar multiplication:** Multiply every entry by the scalar.

**Matrix multiplication:** This is the most important operation. To multiply matrix A (size m x n) by matrix B (size n x p), each entry of the result is a dot product of a row of A with a column of B. The result has size m x p.

Key rule: **matrix multiplication is NOT commutative.** AB does not generally equal BA. Applying transformation A then B is different from applying B then A, just as "rotate then stretch" is different from "stretch then rotate."

---

## Systems of Linear Equations as Matrix Equations

The system:

```
2x + y  = 5
3x + 4y = 11
```

can be written as the matrix equation **Ax = b**:

```
| 2  1 | | x |   | 5  |
| 3  4 | | y | = | 11 |
```

This is not just a notational convenience. It transforms the problem of solving equations into the problem of understanding a matrix. All the powerful tools of linear algebra (determinants, inverses, factorizations) become available.

When you have thousands of equations with thousands of unknowns, as in training a neural network, this matrix perspective is not optional. It is the only practical way to think about the problem.

---

## Determinants

The **determinant** of a square matrix is a single number that captures essential information about the transformation the matrix represents.

For a 2x2 matrix:

```
det | a  b | = ad - bc
    | c  d |
```

### What the Determinant Tells You

| Determinant Value | Meaning |
|---|---|
| det(A) > 0 | The transformation preserves orientation (no flipping) |
| det(A) < 0 | The transformation reverses orientation (mirror image) |
| det(A) = 0 | The transformation collapses space (information is lost) |
| |det(A)| = 1 | The transformation preserves area (or volume) |

> **Analogy:** Imagine stamping shapes on a rubber sheet. The determinant tells you how the area of those shapes changes when the matrix stretches and rotates the sheet. A determinant of 2 means areas double. A determinant of 0 means the entire sheet gets squashed flat into a lower dimension.

When the determinant is zero, the system of equations either has no solution or infinitely many solutions. The matrix is called **singular**, and it cannot be inverted.

---

## Inverse Matrices

If a matrix A transforms a vector, the **inverse matrix** A^(-1) *undoes* that transformation:

> A^(-1) A = I (the identity matrix)

The identity matrix is the matrix equivalent of the number 1: it leaves every vector unchanged.

If Ax = b, then x = A^(-1)b. This is how we "solve" a system of linear equations using matrices.

**A matrix has an inverse if and only if its determinant is not zero.** This connects determinants back to solvability: a nonzero determinant means a unique solution exists.

---

## Vector Spaces and Subspaces

### The Abstract View

A **vector space** is any collection of objects where you can add two objects together and multiply an object by a scalar, and these operations obey certain natural rules (like commutativity of addition, existence of a zero element, and so on).

This sounds abstract, but it is powerful because it means the tools of linear algebra apply far beyond arrows in space.

### The Concrete View

Examples of vector spaces:

- **R^n**: The set of all n-tuples of real numbers. R^2 is the plane, R^3 is 3D space, R^n is n-dimensional space.
- **Polynomials of degree at most 3**: You can add two such polynomials and multiply one by a scalar, and the result is still a polynomial of degree at most 3.
- **All continuous functions on [0, 1]**: Add two continuous functions, and you get a continuous function. Multiply one by a scalar, and it stays continuous.
- **Solutions to a homogeneous linear differential equation**: They form a vector space, which is why linear algebra is essential for differential equations.

A **subspace** is a vector space that lives inside a larger vector space. For example, a line through the origin is a subspace of R^2. A plane through the origin is a subspace of R^3. Subspaces always pass through the origin (they must contain the zero vector).

---

## Linear Independence and Basis

### Linear Independence

A set of vectors is **linearly independent** if no vector in the set can be written as a combination of the others. Think of it as "no redundancy."

- In R^2, the vectors (1, 0) and (0, 1) are linearly independent. Neither is a multiple or sum of the other.
- The vectors (1, 0), (0, 1), and (1, 1) are linearly *dependent* because (1, 1) = (1, 0) + (0, 1).

### Basis

A **basis** is a set of linearly independent vectors that spans the entire space. It is the minimal set of "building blocks" from which every vector in the space can be constructed.

In R^3, you need exactly 3 linearly independent vectors to form a basis. The most familiar basis is {(1, 0, 0), (0, 1, 0), (0, 0, 1)}, called the **standard basis**. But infinitely many other bases exist.

The number of vectors in a basis is the **dimension** of the space. R^n has dimension n, which is why we call it "n-dimensional."

> **Why this matters for AI:** In machine learning, when we talk about "reducing dimensionality," we are finding a smaller basis that captures most of the information. This is the idea behind Principal Component Analysis (PCA).

---

## Eigenvalues and Eigenvectors

This is one of the most important concepts in all of mathematics. The word "eigen" is German for "own" or "characteristic."

### The Core Idea

Most vectors change direction when a matrix transforms them. But some special vectors only get stretched or shrunk, without changing direction. These are **eigenvectors**, and the factor by which they get stretched is the **eigenvalue**.

> **Mathematically:** If Av = lambda * v, then v is an eigenvector and lambda is the corresponding eigenvalue.

### Intuition

> **Analogy:** Imagine pushing a door. Most pushes involve force in a direction that both rotates the door and pushes it forward. But if you push exactly along the hinge axis, the door does not rotate at all. That direction is like an eigenvector: the transformation (your push) acts on it in the simplest possible way.

### Finding Eigenvalues

To find eigenvalues, solve:

> det(A - lambda * I) = 0

This is called the **characteristic equation**. For a 2x2 matrix, it gives a quadratic equation. For an n x n matrix, it gives a degree-n polynomial.

### Why Eigenvalues Matter

| Application | How Eigenvalues Are Used |
|---|---|
| Stability of systems | Eigenvalues determine if a system grows, decays, or oscillates |
| PageRank (Google) | The dominant eigenvector of the web's link matrix ranks pages |
| Principal Component Analysis | Eigenvectors of the covariance matrix are the principal components |
| Quantum mechanics | Observable quantities are eigenvalues of operators |
| Vibration analysis | Natural frequencies of structures are eigenvalues |

---

## Diagonalization

A matrix A is **diagonalizable** if we can write it as:

> A = P D P^(-1)

where D is a diagonal matrix (nonzero entries only on the main diagonal) and P is a matrix whose columns are the eigenvectors of A.

### Why This Is Useful

Diagonal matrices are trivially easy to work with. Computing A^100 directly would be nightmarish, but if A = P D P^(-1), then:

> A^100 = P D^100 P^(-1)

And D^100 is computed by simply raising each diagonal entry to the 100th power. This trick is essential for analyzing systems that evolve over many time steps.

### When Is a Matrix Diagonalizable?

A matrix is diagonalizable if and only if it has enough linearly independent eigenvectors to form a basis. Not all matrices are diagonalizable (some "defective" matrices lack enough eigenvectors), but symmetric matrices always are.

---

## Singular Value Decomposition (SVD)

SVD is the "Swiss army knife" of linear algebra. Every matrix, regardless of shape or properties, has an SVD.

### The Idea

Any matrix A can be decomposed as:

> A = U S V^T

where:

- **U** is an orthogonal matrix (its columns are the "output" directions)
- **S** (Sigma) is a diagonal matrix of **singular values** (the "stretching factors")
- **V^T** is an orthogonal matrix (its columns are the "input" directions)

### Simplified Interpretation

Every linear transformation, no matter how complicated, can be broken into three simple steps:

1. **Rotate** (or reflect) the input space (V^T)
2. **Stretch** along each axis by a different amount (S)
3. **Rotate** (or reflect) into the output space (U)

> **Analogy:** Imagine any complicated dance move. SVD says you can always decompose it into: face a certain direction, stretch your limbs by certain amounts, then face another direction. Three simple moves replicate any complex one.

### Why SVD Matters

- **Image compression:** Keep only the largest singular values and their corresponding directions. You lose very little visual quality but save enormous storage.
- **Recommendation systems:** Netflix's recommendation algorithm uses SVD to find latent factors in user-movie rating matrices.
- **Noise reduction:** Small singular values often correspond to noise. Discarding them "cleans" the data.
- **Pseudoinverse:** SVD lets you find best-fit solutions even for systems with no exact solution.

---

## Applications

### Computer Graphics

Every 3D game and animated movie relies on linear algebra. Rotating a 3D character is matrix multiplication. Projecting a 3D scene onto a 2D screen is a matrix transformation. Lighting calculations use dot products to determine how much light hits a surface.

### Google's PageRank

Google's original algorithm modeled the web as a giant matrix (billions of rows and columns). Each entry represented a link from one page to another. The PageRank of each page was determined by the **dominant eigenvector** of this matrix. Pages linked to by many important pages had higher eigenvector components.

### Principal Component Analysis (PCA)

PCA is one of the most widely used techniques in data science. Given high-dimensional data (say, thousands of gene expression levels), PCA finds the directions of greatest variation. These directions are eigenvectors of the data's covariance matrix. By keeping only the top few principal components, you reduce thousands of dimensions to a handful while retaining most of the information.

### Neural Networks and Deep Learning

> **This is where linear algebra becomes indispensable for AI.**

A neural network is, at its core, a sequence of matrix multiplications interspersed with nonlinear functions. Training a neural network means adjusting the entries of these matrices so that the network's output matches the desired behavior.

- **Forward pass:** Input vector is multiplied by weight matrices, layer by layer.
- **Backpropagation:** Gradients (used to update weights) are computed via matrix operations.
- **Attention mechanisms** in transformers (the architecture behind modern large language models) are built entirely from matrix multiplications and dot products.
- **Embeddings:** Words, images, and other data are represented as vectors. Similarity between embeddings is measured by dot products or cosine similarity.

Without linear algebra, none of modern AI would exist. It is not an exaggeration to say that understanding linear algebra is the single most important mathematical prerequisite for understanding machine learning.

---

## Key Takeaways

> **Linear algebra is the mathematics of multidimensional structure.** Vectors, matrices, and transformations give us the language and tools to work with data, solve systems of equations, and build the algorithms that power modern technology.

The central theme is this: complicated transformations can be understood by breaking them into simple pieces. Eigenvectors find the natural directions. Singular values measure the stretching. Diagonalization and SVD decompose complexity into simplicity. This philosophy of decomposition runs through all of mathematics and all of engineering.

---

*Next: [Abstract Algebra](abstract-algebra.md)*
