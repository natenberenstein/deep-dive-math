# Linear Algebra in Neural Networks

Neural networks are, at their mathematical core, sequences of matrix multiplications interleaved with simple nonlinear functions. Understanding this reveals why linear algebra is not just useful for AI -- it is the very language in which neural networks are written.

---

## Why Neural Networks Are Linear Algebra Machines

A neural network takes an input, transforms it through a series of layers, and produces an output. Each layer performs two operations:

1. A **linear transformation** (matrix multiplication + bias addition)
2. A **nonlinear activation function** (applied element-wise)

Strip away the activation functions and you have pure linear algebra. The activation functions are necessary -- without them, stacking linear transformations would just produce another linear transformation -- but the computational heavy lifting is matrix math.

> **Key insight**: Roughly 90-95% of the computation time in training and running neural networks is spent on matrix operations. This is why GPUs, which are designed for parallel matrix arithmetic, revolutionized the field.

---

## The Neuron as a Dot Product + Activation

A single artificial neuron takes multiple inputs, multiplies each by a weight, adds a bias, and applies an activation function:

```
output = activation(w1*x1 + w2*x2 + ... + wn*xn + b)
       = activation(w . x + b)
       = activation(dot_product(w, x) + b)
```

The term `w . x` is a **dot product** -- the most fundamental operation in linear algebra.

### What the Dot Product Measures

The dot product of two vectors measures their **alignment**:

- Large positive value: vectors point in similar directions
- Near zero: vectors are roughly perpendicular (unrelated)
- Large negative value: vectors point in opposite directions

So a neuron is asking: "How well does this input align with my weight pattern?" The activation function then decides whether the alignment is strong enough to "fire."

### Common Activation Functions

| Function | Formula | Range | Use Case |
|----------|---------|-------|----------|
| Sigmoid | `1 / (1 + e^(-z))` | (0, 1) | Output probabilities |
| Tanh | `(e^z - e^(-z)) / (e^z + e^(-z))` | (-1, 1) | Hidden layers (older) |
| ReLU | `max(0, z)` | [0, infinity) | Hidden layers (modern standard) |
| Softmax | `e^(z_i) / sum(e^(z_j))` | (0, 1), sums to 1 | Multi-class output |

---

## Weight Matrices and What They Represent

When you have a layer with multiple neurons, you stack all their weight vectors into a **weight matrix**.

Consider a layer that takes 3 inputs and has 4 neurons:

```
W = | w11  w12  w13 |     shape: 4 x 3
    | w21  w22  w23 |
    | w31  w32  w33 |
    | w41  w42  w43 |
```

Each row of `W` is one neuron's weight vector. The entire layer computes:

```
z = W * x + b
```

where `x` is the input vector (3 x 1), `b` is the bias vector (4 x 1), and `z` is the output vector (4 x 1).

### What the Weight Matrix Does Geometrically

A matrix multiplication is a **linear transformation** -- it rotates, scales, stretches, and projects the input vector. Think of the weight matrix as reshaping the input space so that the data becomes easier to classify or predict.

Each layer of a neural network applies a different transformation, progressively reshaping the data until the final layer can separate or predict what it needs to.

---

## The Forward Pass as Matrix Multiplication

The forward pass -- computing the output from the input -- is a chain of matrix multiplications:

```
Layer 1:  z1 = W1 * x  + b1,    a1 = activation(z1)
Layer 2:  z2 = W2 * a1 + b2,    a2 = activation(z2)
Layer 3:  z3 = W3 * a2 + b3,    output = activation(z3)
```

### Dimensions Through a Network

Let us trace the dimensions through a concrete network with:
- Input: 784 features (a 28x28 pixel image, flattened)
- Hidden layer 1: 256 neurons
- Hidden layer 2: 128 neurons
- Output: 10 classes (digits 0-9)

```
Input x:        784 x 1

W1:             256 x 784
b1:             256 x 1
z1 = W1*x + b1: 256 x 1

W2:             128 x 256
b2:             128 x 1
z2 = W2*a1 + b2: 128 x 1

W3:             10 x 128
b3:             10 x 1
z3 = W3*a2 + b3: 10 x 1
```

Total parameters: `(256*784 + 256) + (128*256 + 128) + (10*128 + 10) = 234,506`

The dimension rule: if layer `l` has `n_l` neurons and receives input from `n_(l-1)` neurons, then `W_l` has shape `n_l x n_(l-1)`.

---

## Batch Processing as Matrix Operations

In practice, we do not process one input at a time. We process a **batch** of inputs simultaneously.

Instead of a single input vector `x`, we have a matrix `X` where each column is one example:

```
X:     784 x 32    (32 images, each 784 pixels)
W1:    256 x 784
Z1 = W1 * X + b1:  256 x 32   (all 32 images transformed at once)
```

This is a single matrix multiplication that processes 32 images in one operation. The arithmetic is identical to the single-example case -- the beauty of linear algebra is that it naturally generalizes to batches.

### Why Batching Matters

- **Computational efficiency**: One large matrix multiplication is much faster than many small ones (due to memory access patterns and parallelism)
- **Hardware utilization**: GPUs are designed for large matrix operations and are underutilized on small matrices
- **Statistical benefits**: Batch statistics (like in Batch Normalization) smooth out noise

---

## Convolutional Layers as Matrix Operations

Convolutional neural networks (CNNs) are used for image processing. A convolutional layer slides a small filter (kernel) across the image, computing dot products at each position.

### How Convolution Relates to Matrix Multiplication

A convolution can be rewritten as a matrix multiplication using the **im2col** (image-to-column) trick:

1. Extract each patch of the input that the filter will be applied to
2. Stack these patches as columns of a matrix
3. Multiply the filter (reshaped as a row vector) by this matrix

```
Input image: 6 x 6
Filter: 3 x 3
Output: 4 x 4 (16 positions)

Im2col matrix: 9 x 16   (each column is a flattened 3x3 patch)
Filter vector: 1 x 9

Output = Filter * Im2col_matrix   ->   1 x 16 (reshaped to 4 x 4)
```

With multiple filters (typical: 64, 128, 256), this becomes:

```
Filter matrix: num_filters x 9
Output = Filter_matrix * Im2col_matrix
```

This is why GPUs accelerate CNNs so effectively -- convolutions are matrix multiplications in disguise.

---

## The Attention Mechanism: The Math Behind Transformers

The **attention mechanism** is the mathematical core of Transformer models, which power GPT, Claude, and other large language models. It is an elegant application of linear algebra.

### The Core Idea

Attention allows each position in a sequence to "look at" and gather information from every other position, with learned weights determining how much attention to pay.

### The Q, K, V Framework

For each input token, we compute three vectors:

- **Query (Q)**: "What am I looking for?"
- **Key (K)**: "What do I contain?"
- **Value (V)**: "What information do I provide?"

These are computed via matrix multiplication:

```
Q = X * W_Q     (input projected into query space)
K = X * W_K     (input projected into key space)
V = X * W_V     (input projected into value space)
```

where `X` is the matrix of input embeddings and `W_Q`, `W_K`, `W_V` are learned weight matrices.

### The Attention Computation

```
Attention(Q, K, V) = softmax(Q * K^T / sqrt(d_k)) * V
```

Breaking this down:

1. **`Q * K^T`**: Compute the dot product of every query with every key. This produces a matrix of **attention scores** -- how relevant each position is to each other position.

2. **`/ sqrt(d_k)`**: Scale by the square root of the key dimension. Without this, dot products grow large for high-dimensional vectors, pushing softmax into regions with tiny gradients.

3. **`softmax(...)`**: Convert scores to probabilities. Each row sums to 1, creating a distribution over positions.

4. **`* V`**: Weight the value vectors by the attention probabilities and sum. Each position gets a weighted mix of information from all other positions.

### Multi-Head Attention

In practice, the model runs multiple attention "heads" in parallel, each with its own Q, K, V projections:

```
head_i = Attention(X * W_Q_i, X * W_K_i, X * W_V_i)
MultiHead(X) = Concat(head_1, head_2, ..., head_h) * W_O
```

Each head can learn to attend to different types of relationships (syntactic, semantic, positional, etc.).

### Why This Is Linear Algebra

The entire attention mechanism is:
- Matrix multiplications (computing Q, K, V)
- A matrix product (Q * K^T for attention scores)
- Element-wise operations (scaling, softmax)
- Another matrix product (scores * V for the output)

No loops over sequence positions. Everything is expressed as matrix operations, making it highly parallelizable.

---

## Embedding Spaces: Words as Vectors

### The Idea

An **embedding** maps discrete objects (words, tokens, users, products) to continuous vectors in a high-dimensional space. The key property: **semantic relationships become geometric relationships**.

```
"king"   -> [0.52, -0.31, 0.89, 0.14, ...]   (300 dimensions)
"queen"  -> [0.48, -0.29, 0.91, -0.72, ...]
"man"    -> [0.61, 0.12, -0.15, 0.83, ...]
"woman"  -> [0.57, 0.14, -0.13, -0.03, ...]
```

### Semantic Arithmetic

The famous example:

```
vector("king") - vector("man") + vector("woman") ≈ vector("queen")
```

This works because the embedding space organizes concepts geometrically. The vector from "man" to "king" captures "royalty," and adding it to "woman" lands near "queen."

### Similarity as Dot Product

To measure how similar two words (or concepts) are, compute the **cosine similarity** of their embedding vectors:

```
cosine_similarity(a, b) = (a . b) / (|a| * |b|)
```

This is a normalized dot product, ranging from -1 (opposite) to 1 (identical).

### The Embedding Matrix

The embedding layer in a neural network is a matrix `E` of shape `vocab_size x embedding_dim`:

```
E:  50,000 x 768    (50K vocabulary, 768-dimensional embeddings)
```

Looking up a word's embedding is a matrix operation: multiply a one-hot vector by `E`. In practice, it is implemented as a table lookup, but mathematically it is matrix multiplication.

---

## Dimensionality Reduction

High-dimensional data is hard to visualize and can contain redundant information. Dimensionality reduction projects data to fewer dimensions while preserving important structure.

### Principal Component Analysis (PCA)

PCA finds the directions of maximum variance in the data. These are the **eigenvectors** of the data's covariance matrix.

```
Steps:
1. Center the data (subtract the mean)
2. Compute the covariance matrix: C = (1/n) * X^T * X
3. Find eigenvectors and eigenvalues of C
4. Sort eigenvectors by eigenvalue (largest first)
5. Project data onto the top k eigenvectors
```

The first principal component captures the most variance, the second captures the most remaining variance orthogonal to the first, and so on.

### t-SNE (t-distributed Stochastic Neighbor Embedding)

t-SNE is a nonlinear method specifically designed for visualization (usually reducing to 2 or 3 dimensions). It preserves **local neighborhood structure**: points that are close in high-dimensional space remain close in the visualization.

The algorithm:
1. Compute pairwise similarities in high-dimensional space using Gaussian distributions
2. Initialize random low-dimensional positions
3. Iteratively adjust positions to match high-dimensional similarities, using a Student's t-distribution in low-dimensional space

t-SNE is widely used to visualize word embeddings, learned representations, and cluster structures.

### PCA vs. t-SNE

| Property | PCA | t-SNE |
|----------|-----|-------|
| Type | Linear | Nonlinear |
| Preserves | Global variance | Local structure |
| Speed | Fast | Slow (iterative) |
| Deterministic | Yes | No (random initialization) |
| Use case | General reduction, preprocessing | Visualization |

---

## Tensor Operations

### What Is a Tensor?

A **tensor** is a generalization of scalars, vectors, and matrices to arbitrary dimensions:

| Object | Dimensions | Example |
|--------|-----------|---------|
| Scalar | 0 | A single number: `5` |
| Vector | 1 | A list: `[1, 2, 3]` |
| Matrix | 2 | A grid: `[[1,2],[3,4]]` |
| 3D Tensor | 3 | A stack of matrices (e.g., a color image: height x width x 3 channels) |
| 4D Tensor | 4 | A batch of images: batch_size x height x width x channels |

### Tensor Operations in Deep Learning

Neural network computations routinely involve tensors of 3, 4, or more dimensions:

- **Batch of word embeddings**: shape `(batch_size, sequence_length, embedding_dim)` -- a 3D tensor
- **Attention scores**: shape `(batch_size, num_heads, seq_length, seq_length)` -- a 4D tensor
- **Convolutional feature maps**: shape `(batch_size, channels, height, width)` -- a 4D tensor

### Key Tensor Operations

- **Reshape**: Change the shape without changing the data (e.g., flatten a 28x28 image to a 784 vector)
- **Transpose**: Swap dimensions (essential for attention: `K^T`)
- **Broadcasting**: Automatically expand dimensions to make operations compatible
- **Einstein summation (einsum)**: A compact notation for expressing any tensor contraction

```
# Matrix multiplication in einsum notation:
C_ij = sum_k (A_ik * B_kj)    ->   einsum("ik,kj->ij", A, B)

# Batch matrix multiplication:
C_bij = sum_k (A_bik * B_bkj) ->   einsum("bik,bkj->bij", A, B)

# Attention scores:
S_bij = sum_k (Q_bik * K_bjk) ->   einsum("bik,bjk->bij", Q, K)
```

---

## GPU Acceleration: Why Matrix Operations Are Parallelizable

### The Key Insight

In a matrix multiplication `C = A * B`, each element of `C` is computed independently:

```
C_ij = sum_k (A_ik * B_kj)
```

For a 1000 x 1000 matrix, there are 1,000,000 output elements, each requiring 1,000 multiply-add operations. Critically, **no output element depends on any other output element**. They can all be computed simultaneously.

### CPU vs. GPU

| Feature | CPU | GPU |
|---------|-----|-----|
| Cores | 8-64 (powerful, general) | 5,000-16,000 (simple, specialized) |
| Clock speed | High (3-5 GHz) | Moderate (1-2 GHz) |
| Approach | Sequential, few tasks fast | Parallel, many tasks simultaneously |
| Good for | General computing, branching logic | Matrix operations, data parallelism |

### Why This Matters for Neural Networks

A single forward pass through a large language model involves hundreds of matrix multiplications, each potentially multiplying matrices with millions of elements. On a CPU, these are computed mostly sequentially. On a GPU, thousands of elements are computed simultaneously.

This parallelism is why:
- Training GPT-3 would take approximately 350 years on a single CPU but weeks on a GPU cluster
- GPU memory (not compute speed) is often the bottleneck for large models
- Specialized hardware (TPUs, custom AI chips) takes this further with matrix units designed specifically for the `multiply-and-accumulate` operation

### Memory Layout Matters

For GPU efficiency, data must be stored in **contiguous memory** so it can be loaded efficiently:

- **Row-major** (C, Python/NumPy default): elements of each row are contiguous
- **Column-major** (Fortran, MATLAB, Julia): elements of each column are contiguous

The choice affects which operations are fast. Transposing a matrix in row-major format can be expensive because it changes the memory access pattern. Modern deep learning frameworks handle these details automatically, but understanding them explains why seemingly equivalent operations can have very different speeds.

---

## Summary

| Concept | Role in Neural Networks |
|---------|------------------------|
| Dot product | A single neuron's core computation |
| Matrix multiplication | An entire layer's computation |
| Weight matrix | Learned linear transformation |
| Forward pass | Chain of matrix multiplications + activations |
| Batch processing | Same math, wider matrices |
| Convolution | Matrix multiplication via im2col |
| Attention (Q, K, V) | Learned similarity via matrix products |
| Embeddings | Mapping discrete items to continuous vectors |
| PCA | Finding principal directions via eigenvectors |
| Tensors | Generalization to higher-dimensional data |
| GPU parallelism | Independent elements computed simultaneously |

> **The big picture**: A neural network is a function composed of matrix multiplications and simple nonlinearities. Understanding linear algebra lets you see through the complexity of modern architectures to the elegant mathematical structure underneath. Every neural network, from a simple classifier to a large language model with hundreds of billions of parameters, is built from the same linear algebra primitives.

---

*Next: [Probability in Machine Learning](probability-in-machine-learning.md) -- how probabilistic reasoning enables models to learn from data and quantify uncertainty.*
