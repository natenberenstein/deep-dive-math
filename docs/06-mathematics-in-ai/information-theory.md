# Information Theory

Information theory is the mathematical framework for quantifying information. Founded by Claude Shannon in 1948, it answers a deceptively simple question: **how do you measure information?**

Shannon's insight was revolutionary: information is not about meaning — it is about **surprise**. The less likely an event is, the more information it carries when it occurs. A weather forecast of "sunny" in the Sahara tells you almost nothing. A forecast of "blizzard" in the Sahara is enormously informative — precisely because it is surprising.

This single idea connects data compression, communication, cryptography, statistics, and — as it turns out — the mathematical foundations of modern AI.

> **Why this matters for AI:** The loss function used to train nearly every classification neural network (cross-entropy) comes directly from information theory. Large language models are, at their mathematical core, entropy minimizers. Understanding information theory is understanding what AI is actually optimizing.

---

## What Is Information?

### The Intuition

Consider these two statements:

1. "The sun will rise tomorrow."
2. "A magnitude 9.0 earthquake just hit Kansas."

Statement 1 carries almost no information — you already expected it. Statement 2 carries a lot of information — it is highly unexpected.

Shannon formalized this intuition:

> **Information content of an event** = -log₂(probability of the event)

If an event has probability p, its information content (also called **surprisal** or **self-information**) is:

```
I(x) = -log₂(p(x))
```

| Event | Probability | Information (bits) |
|-------|------------|-------------------|
| Fair coin lands heads | 0.5 | 1 bit |
| Roll a 6 on a die | 1/6 | 2.58 bits |
| Specific card from a deck | 1/52 | 5.70 bits |
| Winning the lottery | 1/300,000,000 | 28.1 bits |
| Certain event | 1.0 | 0 bits |

Notice: a certain event (probability 1) carries **zero** information. You learned nothing because you already knew it would happen.

### Why Logarithms?

The logarithm is the right choice because information should be **additive**. If you flip a fair coin twice, learning the results of both flips should give you 2 bits of information (1 bit per flip). Since the flips are independent:

```
-log₂(0.5 × 0.5) = -log₂(0.5) + (-log₂(0.5)) = 1 + 1 = 2 bits
```

The logarithm converts multiplication (of probabilities) into addition (of information). This is exactly what we want.

### Why Base 2?

Using base 2 means information is measured in **bits** (binary digits). One bit is the information gained from learning the outcome of a fair coin flip — the most fundamental unit of uncertainty resolution. You can use other bases (natural log gives "nats," base 10 gives "hartleys"), but bits are most common in computer science.

---

## Entropy

### Definition

**Entropy** is the average amount of information (surprise) produced by a random source. For a random variable X with possible outcomes x₁, x₂, ..., xₙ and probabilities p(x₁), p(x₂), ..., p(xₙ):

```
H(X) = -Σ p(xᵢ) log₂ p(xᵢ)
```

Entropy is the **expected surprise**. It measures the average uncertainty about the outcome before you observe it.

### The Coin Flip Example

Let's compute the entropy of a coin flip with probability p of heads:

```
H(X) = -p log₂(p) - (1-p) log₂(1-p)
```

| p (probability of heads) | H(X) (bits) | Interpretation |
|--------------------------|-------------|----------------|
| 0.0 (always tails) | 0.0 | No uncertainty at all |
| 0.1 (very biased) | 0.47 | Low uncertainty |
| 0.3 (somewhat biased) | 0.88 | Moderate uncertainty |
| 0.5 (fair coin) | 1.0 | Maximum uncertainty |
| 0.7 (somewhat biased) | 0.88 | Moderate uncertainty |
| 1.0 (always heads) | 0.0 | No uncertainty at all |

Key observations:

- **Entropy is maximized when all outcomes are equally likely.** A fair coin (p = 0.5) has entropy of exactly 1 bit. This makes intuitive sense: maximum uncertainty means maximum information when the outcome is revealed.
- **Entropy is zero when the outcome is certain.** If p = 0 or p = 1, you already know what will happen, so there is no uncertainty to resolve.
- **Entropy is always non-negative.** You cannot have negative uncertainty.

> **Analogy:** Entropy is like the average "surprise" you feel when checking the outcome. With a fair coin, every flip surprises you equally. With a biased coin (say, 99% heads), most flips are boring (heads again), with an occasional surprise (tails!). The average surprise is low.

### Entropy of Multiple Outcomes

For a fair six-sided die:

```
H(die) = -6 × (1/6) × log₂(1/6) = log₂(6) ≈ 2.58 bits
```

For the English language (averaging over letter frequencies):

```
H(English) ≈ 4.11 bits per letter (first-order approximation)
H(English) ≈ 1.0-1.5 bits per letter (accounting for context)
```

The gap between 4.11 and 1.0-1.5 is the **redundancy** of English — the reason you can read "cn y rd ths?" despite missing vowels, and the reason text compression works.

---

## Cross-Entropy

### Definition

Cross-entropy measures the average number of bits needed to encode events from a distribution p using an encoding optimized for a distribution q:

```
H(p, q) = -Σ p(xᵢ) log₂ q(xᵢ)
```

### Why Cross-Entropy Matters for AI

Cross-entropy is **the most widely used loss function in classification tasks**. Here's why.

Suppose you have a neural network that outputs predicted probabilities q for each class, and the true distribution is p (typically a one-hot vector: all probability on the correct class).

```
Loss = H(p, q) = -Σ p(xᵢ) log₂ q(xᵢ)
```

For a single example with true class k:

```
Loss = -log₂ q(xₖ)
```

This is simply the negative log probability assigned to the correct class. If the model assigns high probability to the correct class, the loss is low. If it assigns low probability, the loss is high (very high, approaching infinity as q(xₖ) → 0).

| Model's probability for correct class | Cross-entropy loss |
|---------------------------------------|-------------------|
| 0.99 | 0.014 |
| 0.9 | 0.152 |
| 0.5 | 1.0 |
| 0.1 | 3.32 |
| 0.01 | 6.64 |
| 0.001 | 9.97 |

> **The connection:** Training a neural network with cross-entropy loss is mathematically equivalent to finding the distribution q that best approximates the true distribution p. This is why cross-entropy is the natural loss function for classification.

### Cross-Entropy vs. Entropy

Cross-entropy is always greater than or equal to entropy:

```
H(p, q) ≥ H(p)
```

Equality holds if and only if q = p (when your model perfectly matches reality). The difference between cross-entropy and entropy is the KL divergence.

---

## KL Divergence

### Definition

The Kullback-Leibler divergence (also called **relative entropy**) measures how different distribution q is from distribution p:

```
D_KL(p || q) = Σ p(xᵢ) log₂ (p(xᵢ) / q(xᵢ))
```

Equivalently:

```
D_KL(p || q) = H(p, q) - H(p)
```

KL divergence measures the **extra bits** needed when you use an encoding based on q instead of the optimal encoding based on p.

### Key Properties

- **Non-negative:** D_KL(p || q) ≥ 0, with equality if and only if p = q.
- **Not symmetric:** D_KL(p || q) ≠ D_KL(q || p) in general. This means KL divergence is not a true "distance."
- **Not a metric:** It doesn't satisfy the triangle inequality either.

### The Asymmetry Matters

The asymmetry of KL divergence has practical consequences:

- **D_KL(p || q):** Penalizes q heavily for assigning low probability where p has high probability. This is "I-projection" or "mean-seeking" — q tries to cover all the modes of p.
- **D_KL(q || p):** Penalizes q for assigning high probability where p has low probability. This is "M-projection" or "mode-seeking" — q tends to concentrate on the highest mode of p.

> **In practice:** Maximum likelihood estimation minimizes D_KL(p_data || p_model), which means the model tries to assign probability everywhere the data has probability. Variational inference often minimizes D_KL(q || p), which means the approximation tends to be overconfident.

---

## Mutual Information

### Definition

Mutual information I(X; Y) measures how much knowing one variable tells you about another:

```
I(X; Y) = H(X) - H(X|Y) = H(Y) - H(Y|X)
```

It is the reduction in uncertainty about X after observing Y (or vice versa).

### Intuition

- If X and Y are **independent**: I(X; Y) = 0. Knowing Y tells you nothing about X.
- If X **determines** Y completely: I(X; Y) = H(Y). Knowing X removes all uncertainty about Y.
- In general: 0 ≤ I(X; Y) ≤ min(H(X), H(Y)).

### Examples

| X | Y | Mutual Information |
|---|---|-------------------|
| Die roll | Coin flip (independent) | 0 |
| Temperature | Ice cream sales | High (correlated) |
| Password | Hash of password | H(password) (deterministic) |
| English word | Next English word | ~1-2 bits (language has structure) |

### Applications in ML

- **Feature selection:** Choose features with high mutual information with the target variable.
- **Representation learning:** Learn representations that maximize mutual information with the input (InfoNCE loss, contrastive learning).
- **Clustering:** Maximize mutual information between cluster assignments and data.

---

## The Connection Between Compression and Prediction

Shannon proved a fundamental result: **you cannot compress data below its entropy**. This is the **source coding theorem**.

If the entropy of a source is H bits per symbol, then on average, you need at least H bits per symbol to represent the data losslessly.

### Why This Connects to Prediction

Good compression requires good prediction. If you can predict the next symbol accurately, you can encode it cheaply (assign it few bits). If you cannot predict it, you need many bits.

This is exactly what large language models do. An LLM predicts the probability distribution over the next token. Better prediction (lower cross-entropy) corresponds to better compression. In fact:

> **A language model IS a compression algorithm.** The cross-entropy of the model on a text is exactly the number of bits per token the model would use to compress that text.

| Model Quality | Cross-Entropy (bits/token) | Compression Ratio |
|--------------|---------------------------|-------------------|
| Uniform random guess | ~15 bits (for 50k vocab) | ~1:1 (no compression) |
| Simple bigram model | ~8 bits | ~2:1 |
| GPT-2 (2019) | ~3.5 bits | ~4:1 |
| GPT-4 class (2023) | ~2 bits | ~7:1 |
| Human-level | ~1-1.5 bits | ~10:1 |

The steady decrease in cross-entropy is the mathematical signature of AI "getting smarter."

---

## Entropy in Decision Trees

Decision trees use entropy (or the related Gini impurity) to decide how to split data.

### The Algorithm

At each node, the tree picks the feature that maximizes the **information gain** — the reduction in entropy after the split:

```
Information Gain = H(parent) - Σ (weighted) H(child)
```

### Worked Example

Suppose you're classifying emails as spam (40%) or not spam (60%):

```
H(parent) = -0.4 log₂(0.4) - 0.6 log₂(0.6) ≈ 0.97 bits
```

Splitting on "contains word 'free'":
- Left child (contains "free"): 80% spam, 20% not spam → H ≈ 0.72 bits
- Right child (no "free"): 20% spam, 80% not spam → H ≈ 0.72 bits
- Weighted average: 0.72 bits
- **Information gain: 0.97 - 0.72 = 0.25 bits**

Splitting on "sender is in contacts":
- Left child (in contacts): 5% spam, 95% not spam → H ≈ 0.29 bits
- Right child (not in contacts): 70% spam, 30% not spam → H ≈ 0.88 bits
- Weighted average: ~0.59 bits
- **Information gain: 0.97 - 0.59 = 0.38 bits**

The tree chooses "sender is in contacts" because it provides more information gain.

---

## The Math Behind Large Language Models

### Next-Token Prediction as Entropy Minimization

A large language model is trained to predict the probability distribution over the next token, given all previous tokens:

```
p(xₜ | x₁, x₂, ..., xₜ₋₁)
```

The training objective is to minimize the cross-entropy between the true distribution (from the training data) and the model's predicted distribution:

```
Loss = -1/T Σ log p_model(xₜ | x₁, ..., xₜ₋₁)
```

This is equivalent to:
1. **Minimizing KL divergence** between the data distribution and the model distribution.
2. **Maximizing the likelihood** of the training data under the model.
3. **Maximizing the compression ratio** the model achieves on the training data.

All three are the same optimization, just viewed from different angles. Information theory unifies them.

### Temperature and Entropy

When generating text, the "temperature" parameter controls the entropy of the output distribution:

| Temperature | Effect | Entropy |
|------------|--------|---------|
| T → 0 | Always picks the most likely token (greedy) | Approaches 0 |
| T = 1.0 | Samples from the model's learned distribution | Model's native entropy |
| T > 1.0 | Flattens the distribution, more random | Higher than native |

Temperature T modifies the logits z before the softmax:

```
p(xᵢ) = exp(zᵢ / T) / Σ exp(zⱼ / T)
```

Lower temperature concentrates probability on likely tokens (less surprising, more repetitive). Higher temperature spreads probability more evenly (more surprising, more creative but potentially incoherent).

### Perplexity

**Perplexity** is the standard metric for evaluating language models:

```
Perplexity = 2^(cross-entropy)
```

A perplexity of 20 means the model is, on average, as uncertain as if it were choosing uniformly among 20 options at each step. Lower is better.

---

## Variational Autoencoders and the ELBO

Variational autoencoders (VAEs) use information theory at their core.

### The Problem

We want to learn a generative model p(x) of data (e.g., images). We introduce latent variables z and write:

```
p(x) = ∫ p(x|z) p(z) dz
```

This integral is typically intractable.

### The ELBO

The Evidence Lower BOund (ELBO) provides a tractable objective:

```
ELBO = E_q[log p(x|z)] - D_KL(q(z|x) || p(z))
```

The two terms have clear information-theoretic interpretations:

1. **Reconstruction term** E_q[log p(x|z)]: How well can the decoder reconstruct x from z? (Maximize this.)
2. **KL term** D_KL(q(z|x) || p(z)): How far is the encoder's posterior from the prior? (Minimize this.)

The ELBO trades off between faithful reconstruction and having a well-structured latent space. The KL term acts as a regularizer, preventing the encoder from just memorizing the data.

> **The information bottleneck view:** The encoder compresses input x into a latent code z, keeping only the information needed for reconstruction. The KL term limits how many bits of information z can carry about x. This forces the model to learn meaningful, compressed representations.

---

## Information-Theoretic Limits of Learning

### The Data Processing Inequality

If X → Y → Z forms a Markov chain (Z depends on X only through Y), then:

```
I(X; Z) ≤ I(X; Y)
```

You cannot increase information by processing it. Every layer of processing can only lose or preserve information, never create it.

### Implications for Deep Learning

Each layer of a neural network processes the output of the previous layer. The data processing inequality implies that later layers cannot have more information about the input than earlier layers.

This has led to the **information bottleneck theory** of deep learning (Tishby, 2015): deep networks work by progressively compressing the input, keeping only the information relevant to the output.

The theory suggests two phases of training:
1. **Fitting phase:** The network increases mutual information I(layers; output).
2. **Compression phase:** The network decreases mutual information I(layers; input) while preserving I(layers; output).

Whether this theory fully explains deep learning is still debated, but it provides a beautiful information-theoretic lens on what neural networks do.

---

## Claude Shannon: The Father of Information Theory

Claude Elwood Shannon (1916-2001) published "A Mathematical Theory of Communication" in 1948. This single paper created an entire field.

### Key Contributions

- **Defined information mathematically** using entropy.
- **Source coding theorem:** You cannot compress below entropy.
- **Channel coding theorem:** Reliable communication is possible at rates below the channel capacity, even with noise. This was shocking — no one expected it.
- **Channel capacity:** The maximum rate of reliable communication through a noisy channel.
- **Founded the field of information theory**, which now underpins telecommunications, data storage, cryptography, statistics, and machine learning.

### The Remarkable Person

Shannon was also a juggler, unicyclist, and inventor. He built a flame-throwing trumpet, a calculator that operated in Roman numerals, and a machine whose sole purpose was to turn itself off (the "Ultimate Machine"). He was known for riding his unicycle through the halls of Bell Labs while juggling.

> "Information is the resolution of uncertainty." — Claude Shannon

His work is arguably the most influential mathematical contribution to technology in the 20th century. Every time you stream a video, make a phone call, send encrypted data, or train a neural network, Shannon's mathematics is at work.

---

## Summary

| Concept | Key Idea | AI Connection |
|---------|----------|---------------|
| Information | Surprise: -log₂(p) | Rare events are informative |
| Entropy | Average surprise: H = -Σ p log p | Measures uncertainty in data |
| Cross-entropy | H(p,q) = -Σ p log q | The standard classification loss function |
| KL divergence | Extra bits: D_KL = H(p,q) - H(p) | Measures model quality; used in VAEs |
| Mutual information | I(X;Y) = H(X) - H(X|Y) | Feature selection, contrastive learning |
| Compression = prediction | Better prediction → fewer bits | LLMs are compression algorithms |
| Perplexity | 2^(cross-entropy) | Standard LM evaluation metric |
| ELBO | Reconstruction - KL penalty | VAE training objective |
| Data processing inequality | Processing can't create information | Limits what neural networks can extract |

> **The big picture:** Information theory provides the mathematical language for understanding what AI systems are actually doing. When a model minimizes cross-entropy, it is learning the statistical structure of data. When it generates text at a certain temperature, it is controlling the entropy of its outputs. When it compresses representations through layers, it is following the information bottleneck principle. Shannon's 1948 paper is, in a very real sense, the mathematical birth certificate of the AI era.

---

*Previous: [Probability in Machine Learning](probability-in-machine-learning.md)*
