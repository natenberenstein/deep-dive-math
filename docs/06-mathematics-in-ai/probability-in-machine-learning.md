# Probability in Machine Learning

Machine learning is, at its deepest level, the science of learning probability distributions from data. A classifier does not just say "this is a cat" -- it says "the probability that this is a cat is 0.94." A language model does not just produce the next word -- it produces a probability distribution over all possible next words. Understanding probability is essential to understanding what ML models actually do.

---

## Machine Learning as Learning Probability Distributions

Every supervised learning problem can be framed probabilistically:

- **Classification**: Learn `P(class | input)` -- the probability of each class given the input
- **Regression**: Learn `P(output | input)` -- a probability distribution over possible outputs
- **Generative models**: Learn `P(data)` -- the probability distribution of the data itself

When a model "learns," it adjusts its parameters to make the observed training data as probable as possible under the model's learned distribution.

### A Simple Example

Suppose you have emails labeled "spam" or "not spam." A spam classifier learns the distribution:

```
P(spam | email content)
P(not spam | email content)
```

These two probabilities sum to 1 for any email. The model is trained to assign high probability to the correct label for each training email.

---

## Bayes' Theorem in Machine Learning

Bayes' theorem connects what we know before seeing data (**prior**) with what the data tells us (**likelihood**) to produce updated knowledge (**posterior**):

```
P(hypothesis | data) = P(data | hypothesis) * P(hypothesis) / P(data)
```

Or more compactly:

```
posterior = (likelihood * prior) / evidence
```

### The Terms in ML Context

| Term | Symbol | Meaning in ML |
|------|--------|---------------|
| Prior | `P(hypothesis)` | What we believe about model parameters before seeing data |
| Likelihood | `P(data \| hypothesis)` | How probable the observed data is under a particular parameter setting |
| Posterior | `P(hypothesis \| data)` | Updated belief about parameters after seeing data |
| Evidence | `P(data)` | The total probability of the data (a normalizing constant) |

### Example: Bayesian Updating

Suppose you have a coin and want to determine if it is fair. Your prior belief: the coin is probably fair (P(heads) around 0.5).

```
Prior:     P(heads) ~ Beta(10, 10)     (centered around 0.5, moderately confident)

You flip the coin 20 times and get 15 heads.

Likelihood: P(15 heads in 20 flips | p) = C(20,15) * p^15 * (1-p)^5

Posterior:  P(p | 15 heads) ~ Beta(10+15, 10+5) = Beta(25, 15)
            Posterior mean = 25/40 = 0.625
```

The posterior combines the prior (which pulls toward 0.5) and the data (which suggests 0.75). The result, 0.625, is a compromise. With more data, the posterior becomes dominated by the evidence.

---

## Maximum Likelihood Estimation

**Maximum Likelihood Estimation (MLE)** finds the parameter values that make the observed data most probable:

```
theta_MLE = argmax P(data | theta)
```

In practice, we maximize the **log-likelihood** (since logs turn products into sums and are numerically more stable):

```
theta_MLE = argmax sum(log P(x_i | theta))
```

### MLE for a Gaussian Distribution

Given data points `x_1, x_2, ..., x_n`, the MLE estimates for a Gaussian distribution are:

```
mu_MLE = (1/n) * sum(x_i)           (the sample mean)
sigma^2_MLE = (1/n) * sum((x_i - mu)^2)  (the sample variance)
```

These are exactly the formulas from basic statistics -- MLE provides the theoretical justification.

### Connection to Loss Functions

Minimizing cross-entropy loss is equivalent to maximizing the log-likelihood. Minimizing mean squared error is equivalent to maximizing the log-likelihood under a Gaussian noise assumption. This deep connection means that:

> **Training a neural network with a standard loss function is performing maximum likelihood estimation.**

---

## Naive Bayes Classifier: A Worked Example

The Naive Bayes classifier is a direct application of Bayes' theorem with a simplifying assumption: all features are conditionally independent given the class.

### Setup: Email Spam Detection

Features: presence of specific words. Two classes: spam (S) and not-spam (N).

Training data statistics:

```
Total emails: 100 (40 spam, 60 not-spam)

P(S) = 40/100 = 0.4     (prior for spam)
P(N) = 60/100 = 0.6     (prior for not-spam)

Word frequencies:
                In Spam    In Not-Spam
"buy"           30/40      5/60
"meeting"       2/40       25/60
"free"          35/40      3/60
```

### Classifying a New Email

New email contains: "buy" and "free" but not "meeting".

```
P(S | "buy", "free", not "meeting")
  proportional to P(S) * P("buy"|S) * P("free"|S) * P(not "meeting"|S)
  = 0.4 * (30/40) * (35/40) * (38/40)
  = 0.4 * 0.75 * 0.875 * 0.95
  = 0.249

P(N | "buy", "free", not "meeting")
  proportional to P(N) * P("buy"|N) * P("free"|N) * P(not "meeting"|N)
  = 0.6 * (5/60) * (3/60) * (35/60)
  = 0.6 * 0.083 * 0.05 * 0.583
  = 0.00146
```

Normalizing:

```
P(S | email) = 0.249 / (0.249 + 0.00146) = 0.994
P(N | email) = 0.00146 / (0.249 + 0.00146) = 0.006
```

The classifier is 99.4% confident this is spam. The "naive" independence assumption is often wrong (words are not truly independent), but the classifier works surprisingly well in practice.

---

## Gaussian Mixture Models

A **Gaussian Mixture Model (GMM)** represents data as a mixture of multiple Gaussian (normal) distributions. It is used for clustering, density estimation, and as a building block for more complex models.

```
P(x) = sum_{k=1}^{K} pi_k * N(x | mu_k, Sigma_k)
```

where:
- `K` is the number of components (clusters)
- `pi_k` is the **mixing weight** for component k (pi_k >= 0, sum = 1)
- `N(x | mu_k, Sigma_k)` is a Gaussian distribution with mean `mu_k` and covariance `Sigma_k`

### Intuition

Imagine you measure the heights of adults in a population. The overall distribution might not be Gaussian, but it could be well-modeled as a mixture of two Gaussians (one for men, one for women):

```
P(height) = 0.5 * N(height | 178cm, 7cm) + 0.5 * N(height | 164cm, 6cm)
```

### Learning GMMs

GMMs are typically learned using the Expectation-Maximization algorithm (described below). The model learns:
- How many clusters there are (or you specify K)
- The center (mean) of each cluster
- The shape (covariance) of each cluster
- The relative size (weight) of each cluster

---

## Generative vs. Discriminative Models

This is a fundamental distinction in machine learning.

### Discriminative Models

Learn the boundary between classes directly: `P(class | input)`

```
Examples: Logistic regression, SVMs, most neural networks
Approach: Learn to distinguish classes
Strength: Often more accurate for classification
Limitation: Cannot generate new data
```

### Generative Models

Learn the full data distribution: `P(input, class)` or `P(input | class) * P(class)`

```
Examples: Naive Bayes, GMMs, GANs, VAEs, GPT, diffusion models
Approach: Learn to model how data is generated
Strength: Can generate new data, handle missing features, detect anomalies
Limitation: Must model the entire distribution (harder)
```

### The Connection

By Bayes' theorem, a generative model can always be used as a discriminative model:

```
P(class | input) = P(input | class) * P(class) / P(input)
```

But a discriminative model cannot generate new data because it never learned what the data looks like.

> **Modern large language models** are generative: they learn `P(next token | previous tokens)`, which implicitly models the entire distribution of text. This is why they can generate coherent text -- they have learned the probability distribution of language.

---

## Latent Variables

A **latent variable** is a variable that is not directly observed but is inferred from the data. Latent variables are central to many ML models.

### Examples

| Model | Observed | Latent |
|-------|----------|--------|
| GMM | Data points | Which cluster each point belongs to |
| Topic model (LDA) | Documents and words | Topics in each document |
| VAE | Images | Compressed representation in latent space |
| Hidden Markov Model | Observations | Hidden states |

### Why Latent Variables?

Latent variables allow models to capture **hidden structure** in data. The data we observe is often generated by underlying causes we cannot see. Models with latent variables attempt to reverse-engineer these hidden causes.

---

## The Expectation-Maximization Algorithm

The **EM algorithm** is a general method for learning models with latent variables. It alternates between two steps:

### E-Step (Expectation)

Given current parameter estimates, compute the expected values of the latent variables.

"If the parameters were these values, what would the hidden variables probably be?"

### M-Step (Maximization)

Given the expected latent variables, update the parameters to maximize the likelihood.

"If the hidden variables were these values, what would the best parameters be?"

### EM for Gaussian Mixture Models

```
Initialize: Random means, covariances, and mixing weights

E-Step: For each data point x_i, compute the probability it belongs to
        each cluster k (called the "responsibility"):
        r_ik = (pi_k * N(x_i | mu_k, Sigma_k)) / sum_j(pi_j * N(x_i | mu_j, Sigma_j))

M-Step: Update parameters using the responsibilities as weights:
        mu_k = sum_i(r_ik * x_i) / sum_i(r_ik)
        Sigma_k = sum_i(r_ik * (x_i - mu_k)(x_i - mu_k)^T) / sum_i(r_ik)
        pi_k = (1/n) * sum_i(r_ik)

Repeat until convergence.
```

### Intuition

EM is like a chicken-and-egg problem: if we knew the cluster assignments, we could estimate the cluster parameters. If we knew the cluster parameters, we could estimate the assignments. EM solves this by alternating: make soft guesses about assignments, then update parameters, then refine guesses, and so on.

---

## Sampling Methods: MCMC Simplified

When we cannot compute a probability distribution exactly (which is common for complex models), we can approximate it by drawing **samples**.

### Markov Chain Monte Carlo (MCMC)

MCMC constructs a random walk (a Markov chain) that, after enough steps, produces samples from the desired distribution.

### The Metropolis Algorithm (Simplest MCMC)

```
1. Start at some position x
2. Propose a random move: x' = x + noise
3. Compute the acceptance ratio: a = P(x') / P(x)
4. If a >= 1: accept the move (x = x')
   If a < 1: accept with probability a, otherwise stay at x
5. Record x as a sample
6. Repeat from step 2
```

### Intuition

The algorithm spends more time in high-probability regions (because moves to those regions are always accepted) and less time in low-probability regions (because moves there are sometimes rejected). Over time, the fraction of time spent in each region matches the probability distribution.

### Why MCMC Matters for ML

- **Bayesian inference**: Computing exact posteriors is often intractable. MCMC provides approximate samples from the posterior.
- **Energy-based models**: Sampling from complex distributions defined by energy functions.
- **Probabilistic programming**: Running inference in user-defined probabilistic models.

---

## Bayesian Neural Networks

Standard neural networks learn point estimates of weights (one "best" value per weight). **Bayesian neural networks** maintain a full probability distribution over each weight.

```
Standard NN:    w = 2.7           (single value)
Bayesian NN:    w ~ N(2.7, 0.3)  (distribution with mean 2.7, std 0.3)
```

### Predictions with Uncertainty

To make a prediction, a Bayesian neural network samples multiple sets of weights and averages the predictions:

```
For i = 1 to T:
    Sample weights: w_i ~ P(w | data)
    Make prediction: y_i = f(x; w_i)
Prediction: mean(y_i)
Uncertainty: variance(y_i)
```

If the sampled predictions agree, the model is confident. If they disagree, the model is uncertain.

### Practical Challenges

Exact Bayesian inference in neural networks is computationally intractable. Approximations include:
- **Variational inference**: Approximate the posterior with a simpler distribution
- **Monte Carlo dropout**: Use dropout at test time as an approximation to Bayesian inference
- **Ensembles**: Train multiple networks and use their disagreement as an uncertainty measure

---

## Uncertainty Quantification

### Why Uncertainty Matters

In safety-critical applications, knowing what the model does *not* know is as important as knowing what it does know:

- **Medical diagnosis**: "This might be cancer (90% confidence)" vs. "I am uncertain (55% confidence) -- please consult a specialist"
- **Self-driving cars**: "I see a clear road" vs. "I am uncertain about what is ahead -- slow down"
- **Financial predictions**: "The market will likely rise" vs. "My uncertainty is too high to make a recommendation"

### Types of Uncertainty

| Type | Also Called | Source | Can Be Reduced? |
|------|-----------|--------|-----------------|
| **Aleatoric** | Data uncertainty | Noise in the data itself | No (inherent randomness) |
| **Epistemic** | Model uncertainty | Lack of knowledge / insufficient data | Yes (with more data) |

### Aleatoric Uncertainty

A coin flip has 50% uncertainty no matter how much data you collect. This is inherent randomness. In ML, noisy labels or inherently ambiguous inputs create aleatoric uncertainty.

### Epistemic Uncertainty

If you have seen very few examples of a rare disease, your model's predictions about that disease should be uncertain. More data would help. This is epistemic uncertainty.

> **Well-calibrated models** assign probabilities that match reality. If a model says "90% confident" for 100 predictions, roughly 90 of them should be correct.

---

## Probabilistic Programming

**Probabilistic programming** lets you write a generative story for your data (as a program) and then automatically infer the hidden variables.

### The Idea

```
# Pseudocode: a probabilistic program for coin bias estimation
bias = sample(Beta(2, 2))              # prior on bias
for i in 1 to n:
    outcome[i] = sample(Bernoulli(bias))  # generative model

# Now condition on observed data:
observe(outcomes = [H, H, T, H, T, H, H, H, T, H])

# Infer the posterior:
posterior_bias = infer(bias)   # automatically computed!
```

### Frameworks

| Framework | Language | Notes |
|-----------|----------|-------|
| Stan | Stan (custom) | Gold standard for statistical modeling |
| PyMC | Python | Flexible, widely used in research |
| Pyro | Python (PyTorch-based) | Deep learning + probabilistic programming |
| Edward / TensorFlow Probability | Python (TensorFlow-based) | Google's probabilistic ML library |
| Turing.jl | Julia | High-performance, composable |

### Why It Matters

Probabilistic programming separates **model specification** (the generative story) from **inference** (computing the posterior). You write the model, and the framework figures out how to learn from data -- often using MCMC or variational inference under the hood.

---

## The Connection Between Probability and Information Theory

Probability and information theory are deeply intertwined:

### Entropy as Expected Surprise

The **entropy** of a probability distribution measures the average "surprise" or uncertainty:

```
H(X) = -sum(P(x) * log2(P(x)))
```

High entropy means high uncertainty (many equally likely outcomes). Low entropy means low uncertainty (one dominant outcome).

### Cross-Entropy as a Loss Function

The **cross-entropy** between the true distribution and the model's predicted distribution is:

```
H(P, Q) = -sum(P(x) * log(Q(x)))
```

This is the standard loss function for classification. Minimizing cross-entropy means making the model's distribution Q match the true distribution P as closely as possible.

### KL Divergence as the Gap

The **KL divergence** measures how much the model's distribution Q differs from the true distribution P:

```
KL(P || Q) = sum(P(x) * log(P(x) / Q(x)))
           = H(P, Q) - H(P)
```

Since `H(P)` is a constant (the true distribution does not change during training), minimizing cross-entropy is equivalent to minimizing KL divergence.

### The Unifying View

```
Cross-Entropy = Entropy + KL Divergence
H(P, Q)       = H(P)   + KL(P || Q)
```

Training a classifier by minimizing cross-entropy is mathematically identical to minimizing the KL divergence between the model's predictions and reality. This bridges probability (distributions) and information theory (measuring differences between distributions) and is explored in depth in the information theory file.

---

## Summary

| Concept | Core Idea |
|---------|-----------|
| ML as probability | Models learn probability distributions from data |
| Bayes' theorem | Update beliefs (prior -> posterior) using evidence |
| Maximum likelihood | Find parameters that make observed data most probable |
| Naive Bayes | Simple classifier using conditional independence assumption |
| GMMs | Model data as a mixture of Gaussian distributions |
| Generative vs. discriminative | Model the data distribution vs. model the decision boundary |
| Latent variables | Hidden structure inferred from observed data |
| EM algorithm | Iteratively estimate latent variables and parameters |
| MCMC | Approximate intractable distributions via sampling |
| Bayesian NNs | Distributions over weights, not point estimates |
| Uncertainty quantification | Know what the model does not know |
| Probabilistic programming | Write generative models, automate inference |

> **The big picture**: Probability is not just a tool used by ML -- it is the theoretical foundation of ML. Every prediction is a probability. Every training objective is a likelihood or a divergence. Every model is, implicitly or explicitly, a probabilistic model. Understanding this reframes ML from "fitting curves to data" to "learning the rules of a probabilistic universe from finite observations."

---

*Next: [Information Theory](information-theory.md) -- how the mathematics of surprise, compression, and communication underpin modern AI.*
