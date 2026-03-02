# Probability and Statistics: Reasoning Under Uncertainty

The real world is messy. Measurements have errors. Outcomes are unpredictable. People make claims based on limited evidence. Probability and statistics give us the mathematical tools to reason carefully about uncertainty — to quantify what we do not know, to make decisions despite incomplete information, and to separate genuine patterns from noise.

---

## Counting Principles

Before we can calculate probabilities, we need to count possibilities.

### The Multiplication Rule

If one event can happen in `m` ways and a second independent event can happen in `n` ways, then the two events together can happen in `m × n` ways.

**Example:** A restaurant offers 3 appetizers, 5 entrees, and 4 desserts. How many different three-course meals are possible?

```
3 × 5 × 4 = 60 meals
```

### Permutations: Order Matters

A **permutation** is an ordered arrangement. The number of ways to arrange `r` items from a set of `n` is:

```
P(n, r) = n! / (n - r)!
```

where `n! = n × (n-1) × (n-2) × ... × 1` ("n factorial").

**Example:** How many ways can 3 runners finish in 1st, 2nd, and 3rd from a group of 10?

```
P(10, 3) = 10! / 7! = 10 × 9 × 8 = 720
```

### Combinations: Order Does Not Matter

A **combination** is a selection where order is irrelevant. The number of ways to choose `r` items from `n` is:

```
C(n, r) = n! / (r!(n - r)!)
```

**Example:** How many ways can you choose 3 members from a committee of 10?

```
C(10, 3) = 10! / (3! × 7!) = (10 × 9 × 8) / (3 × 2 × 1) = 120
```

> **Key insight:** Combinations remove the "overcounting" from permutations. Since 3 items can be arranged in `3! = 6` orders, we divide: `C(n,r) = P(n,r) / r!`.

---

## Probability Basics

### Sample Space and Events

The **sample space** `S` is the set of all possible outcomes of an experiment.

- Flip a coin: `S = {H, T}`
- Roll a die: `S = {1, 2, 3, 4, 5, 6}`
- Draw a card: `S = {52 cards}`

An **event** is a subset of the sample space. "Rolling an even number" is the event `{2, 4, 6}`.

### The Three Axioms of Probability

All of probability theory rests on just three axioms (due to Kolmogorov, 1933):

1. `P(A) ≥ 0` for any event A (probabilities are non-negative)
2. `P(S) = 1` (something must happen)
3. If A and B are mutually exclusive (cannot both happen), then `P(A or B) = P(A) + P(B)`

Everything else — every formula, every theorem — is derived from these three axioms.

### Basic Rules

| Rule | Formula | Condition |
|------|---------|-----------|
| Complement | `P(not A) = 1 - P(A)` | Always |
| Addition | `P(A or B) = P(A) + P(B) - P(A and B)` | Always |
| Addition (mutually exclusive) | `P(A or B) = P(A) + P(B)` | A and B cannot both occur |
| Multiplication (independent) | `P(A and B) = P(A) × P(B)` | A does not affect B |

**Example:** What is the probability of drawing a heart or a king from a standard deck?

```
P(heart) = 13/52
P(king) = 4/52
P(heart AND king) = 1/52   (the king of hearts)
P(heart OR king) = 13/52 + 4/52 - 1/52 = 16/52 = 4/13
```

---

## Conditional Probability and Bayes' Theorem

### Conditional Probability

The probability of A *given that* B has occurred:

```
P(A|B) = P(A and B) / P(B)
```

**Example:** You roll two dice. Given that the sum is 7, what is the probability that one die shows a 3?

- There are 6 ways to get a sum of 7: (1,6), (2,5), (3,4), (4,3), (5,2), (6,1)
- Of these, 2 have a 3: (3,4) and (4,3)
- `P(die shows 3 | sum is 7) = 2/6 = 1/3`

### Bayes' Theorem

Bayes' theorem lets us "reverse" conditional probabilities:

```
P(A|B) = P(B|A) × P(A) / P(B)
```

This is incredibly powerful because often we know `P(B|A)` but need `P(A|B)`.

### The Medical Test Example

This is the most important example in all of probability. It illustrates why intuition about conditional probability is often wrong.

**Setup:**
- A disease affects 1 in 1,000 people (prevalence = 0.1%)
- A test for the disease is 99% accurate:
  - If you have the disease, the test is positive 99% of the time (sensitivity)
  - If you do not have the disease, the test is negative 99% of the time (specificity)

**Question:** You test positive. What is the probability you actually have the disease?

Most people guess around 99%. The actual answer is about **9%**. Here is why.

**Using Bayes' Theorem:**

```
P(disease | positive) = P(positive | disease) × P(disease) / P(positive)
```

Calculate `P(positive)`:

```
P(positive) = P(positive | disease) × P(disease) + P(positive | no disease) × P(no disease)
            = 0.99 × 0.001 + 0.01 × 0.999
            = 0.00099 + 0.00999
            = 0.01098
```

Now apply Bayes:

```
P(disease | positive) = 0.00099 / 0.01098 ≈ 0.09 = 9%
```

**Concrete numbers:** In a population of 100,000:
- 100 have the disease; 99 of them test positive (true positives)
- 99,900 do not have the disease; 999 of them test positive (false positives)
- Total positive tests: 99 + 999 = 1,098
- Of those, only 99 actually have the disease: 99/1,098 ≈ 9%

> **Key insight:** When the disease is rare, even a highly accurate test produces many more false positives than true positives. This is why doctors order confirmatory tests rather than relying on a single result.

---

## Random Variables and Distributions

A **random variable** is a variable whose value is determined by a random process. It can be **discrete** (finitely many values, like a die roll) or **continuous** (any value in an interval, like a person's height).

### The Binomial Distribution

The **binomial distribution** counts the number of successes in `n` independent trials, each with probability `p` of success.

```
P(X = k) = C(n, k) × p^k × (1-p)^{n-k}
```

**Example:** Flip a fair coin 10 times. What is the probability of getting exactly 7 heads?

```
P(X = 7) = C(10, 7) × (0.5)^7 × (0.5)^3
         = 120 × (0.5)^{10}
         = 120 / 1024
         ≈ 0.117 or about 11.7%
```

### The Normal (Gaussian) Distribution

The **normal distribution** is the most important continuous distribution. Its probability density function is the famous "bell curve":

```
f(x) = (1 / (σ√(2π))) × e^{-(x-μ)^2 / (2σ^2)}
```

where `μ` (mu) is the **mean** (center) and `σ` (sigma) is the **standard deviation** (spread).

**Why the bell curve appears everywhere:**

Imagine measuring the heights of 10,000 adults. Most cluster around the average. A few are very tall or very short. The distribution forms a symmetric bell shape. This happens because height is influenced by many small, independent factors (genetics, nutrition, health), and the sum of many independent random effects tends toward a normal distribution.

**The 68-95-99.7 Rule:**

| Interval | Percentage of data |
|----------|--------------------|
| Within 1 standard deviation of the mean | About 68% |
| Within 2 standard deviations | About 95% |
| Within 3 standard deviations | About 99.7% |

If the average adult male height is 5'10" with a standard deviation of 3 inches, then about 95% of men are between 5'4" and 6'4".

---

## Expected Value and Variance

### Expected Value

The **expected value** (or mean) of a random variable is its long-run average — the value you would expect "on average" over many repetitions.

For a discrete random variable:

```
E[X] = Σ x_i × P(X = x_i)
```

**Example:** A game costs $5 to play. You roll a die; if it shows 6, you win $20. Should you play?

```
E[profit] = (1/6)(20 - 5) + (5/6)(0 - 5)
           = (1/6)(15) + (5/6)(-5)
           = 2.50 - 4.17
           = -$1.67
```

On average, you lose $1.67 per game. You should not play (unless you enjoy the thrill more than you dislike losing $1.67).

### Variance and Standard Deviation

The **variance** measures how spread out the values are:

```
Var(X) = E[(X - μ)^2] = E[X^2] - (E[X])^2
```

The **standard deviation** is the square root of the variance: `σ = √(Var(X))`. It has the same units as the original data, making it more interpretable.

**Example:** Compare two investments:
- Investment A returns $100 ± $5 (low variance, safe)
- Investment B returns $100 ± $50 (high variance, risky)

Both have the same expected return, but B is much riskier.

---

## The Law of Large Numbers

> As the number of trials increases, the sample average converges to the expected value.

Flip a fair coin 10 times — you might get 7 heads (70%). Flip it 1,000,000 times — the proportion of heads will be very close to 50%.

This is why casinos are profitable: individual gamblers may win, but over millions of bets, the casino's average earnings converge to the expected value (which is always positive for the house).

> **Common misconception:** The Law of Large Numbers does NOT say that outcomes "balance out." If you flip 10 heads in a row, the 11th flip is still 50/50. The law says the *proportion* of heads approaches 50% — not that future flips compensate for past results. This misconception is called the **gambler's fallacy**.

---

## The Central Limit Theorem

> The sum (or average) of many independent random variables is approximately normally distributed, regardless of the original distribution.

This is arguably the most remarkable theorem in all of statistics.

**Why it matters:** You do not need to know the shape of the underlying distribution. As long as you are averaging enough independent observations, the result will be approximately bell-shaped. This is why the normal distribution shows up everywhere — it is not because everything is inherently normal, but because most measurements are influenced by many small independent factors, and their sum tends to be normal.

**Example:** Roll a single die — the distribution is uniform (each outcome 1-6 is equally likely). But roll 100 dice and compute the average. Repeat this many times. The distribution of averages will be nearly perfectly bell-shaped, centered at 3.5.

**Practical consequence:** This theorem justifies most of inferential statistics. It is why we can use normal-based methods (confidence intervals, hypothesis tests) even when we do not know the population's distribution.

---

## Descriptive Statistics

**Descriptive statistics** summarize data. They do not draw conclusions beyond the data itself.

### Measures of Center

| Measure | Definition | Best Used When |
|---------|------------|----------------|
| **Mean** | Sum of values divided by count | Data is symmetric, no extreme outliers |
| **Median** | Middle value when sorted | Data is skewed or has outliers |
| **Mode** | Most frequent value | Categorical data |

**Example:** Incomes in a company: $40K, $45K, $50K, $55K, $500K.

- Mean: $138K (misleading — pulled up by the CEO's salary)
- Median: $50K (better represents the "typical" employee)

> **Key insight:** Always be suspicious of averages. Ask "is this the mean or the median?" and "are there outliers?"

### Measures of Spread

| Measure | Description |
|---------|-------------|
| **Range** | Maximum minus minimum (crude, sensitive to outliers) |
| **Interquartile Range (IQR)** | Middle 50% of data (Q3 - Q1) |
| **Standard Deviation** | Average distance from the mean |

### The Standard Deviation Explained

Standard deviation answers the question: "On average, how far are values from the mean?"

**Example:** Test scores: 70, 75, 80, 85, 90. Mean = 80.

```
Deviations from mean: -10, -5, 0, +5, +10
Squared deviations: 100, 25, 0, 25, 100
Mean of squared deviations (variance): 250/5 = 50
Standard deviation: √50 ≈ 7.07
```

On average, scores deviate about 7 points from the mean.

---

## Inferential Statistics

**Inferential statistics** use sample data to draw conclusions about a larger population. This is where the power (and the pitfalls) lie.

### Hypothesis Testing

Hypothesis testing is a structured way to decide whether observed data provides evidence against a claim.

**The framework:**

1. **Null hypothesis (H_0):** The default claim (e.g., "this drug has no effect").
2. **Alternative hypothesis (H_1):** What you are testing for (e.g., "this drug reduces blood pressure").
3. **Collect data** and compute a test statistic.
4. **Calculate the p-value:** How likely is data this extreme if H_0 were true?
5. **Decide:** If the p-value is small enough, reject H_0.

### P-Values: What They Actually Mean

> A **p-value** is the probability of observing data at least as extreme as what was actually observed, assuming the null hypothesis is true.

**Example:** You flip a coin 100 times and get 60 heads. Is the coin fair?

- H_0: The coin is fair (p = 0.5)
- Under H_0, the expected number of heads is 50
- The probability of getting 60 or more heads from a fair coin is about 0.028 (2.8%)
- This is below the conventional threshold of 0.05, so we reject H_0

**What a p-value is NOT:**
- It is NOT the probability that H_0 is true.
- It is NOT the probability that your result was due to chance.
- It is NOT the probability of making an error.

> **Analogy:** A small p-value is like a defendant being caught with very incriminating evidence. It does not prove guilt beyond all doubt, but it does make the "innocent" explanation hard to believe.

### Confidence Intervals

A **95% confidence interval** is a range of values calculated from data such that, if you repeated the experiment many times, 95% of the intervals would contain the true parameter.

**Example:** A poll of 1,000 voters finds 54% support a candidate, with a 95% confidence interval of (51%, 57%).

This does NOT mean there is a 95% chance the true support is between 51% and 57%. The true support is a fixed number — it either is or is not in this interval. The "95%" refers to the *procedure*: if you conducted 100 such polls, about 95 of the resulting intervals would contain the truth.

### Common Significance Threshold

The conventional threshold `α = 0.05` means we reject H_0 when the p-value is below 5%. This is arbitrary — Fisher originally proposed it as a convenient rule of thumb, not a universal law. In particle physics, the threshold is `5σ` (about 1 in 3.5 million). In clinical trials, multiple testing corrections are applied. Context matters.

---

## Common Misunderstandings

| Misconception | Reality |
|---------------|---------|
| "The p-value is the probability H_0 is true" | It is the probability of the data given H_0 |
| "Statistical significance means practical importance" | A tiny, meaningless effect can be statistically significant with a large enough sample |
| "Correlation implies causation" | Correlation measures association, not cause. Ice cream sales and drownings are correlated because both increase in summer |
| "A 95% CI means 95% probability the true value is inside" | It means the procedure captures the truth 95% of the time |
| "Failing to reject H_0 means H_0 is true" | It means the data was insufficient to rule out H_0 |

---

## Bayesian vs. Frequentist Approaches

There are two major philosophies of statistical inference.

### The Frequentist Approach

- Probability is the **long-run frequency** of events.
- Parameters are fixed (unknown) constants.
- Inference is based on the sampling distribution: "If I repeated this experiment infinitely, what would I see?"
- Tools: p-values, confidence intervals, hypothesis tests.

### The Bayesian Approach

- Probability represents **degree of belief**.
- Parameters have probability distributions reflecting our uncertainty.
- Inference updates beliefs using Bayes' theorem: `P(parameter | data) ∝ P(data | parameter) × P(parameter)`.
- Tools: prior distributions, posterior distributions, credible intervals.

**Example:** A coin lands heads 7 out of 10 times.

- **Frequentist:** "A fair coin would produce this result 17% of the time. Not enough evidence to reject fairness (p > 0.05)."
- **Bayesian:** "Before the experiment, I believed the coin was probably fair (prior centered at 0.5). After seeing 7/10 heads, my updated belief (posterior) is shifted toward 0.7, but still spread across many values."

| Aspect | Frequentist | Bayesian |
|--------|-------------|----------|
| What is probability? | Long-run frequency | Degree of belief |
| Parameters | Fixed constants | Random variables |
| Prior information | Not formally used | Explicitly modeled |
| Main output | p-values, confidence intervals | Posterior distribution |
| Strength | Objective, well-established | Intuitive, incorporates prior knowledge |
| Weakness | Cannot state P(hypothesis is true) | Results depend on choice of prior |

> **Key insight:** These are not competing religions — they are different tools. Many modern statisticians use both approaches, choosing whichever is more appropriate for the problem at hand.

---

## Real-World Applications

### Polling and Elections

When a poll says "Candidate A leads with 52% ± 3%," that margin of error is a confidence interval derived from sampling theory. The pollster surveyed perhaps 1,000 people and used the Central Limit Theorem to infer the views of millions. The margin of error depends on sample size — not population size, which surprises many people.

### Clinical Trials

Testing whether a new drug works follows a rigorous statistical protocol:

1. **Randomization:** Patients are randomly assigned to treatment or placebo.
2. **Blinding:** Neither patients nor doctors know who got the drug (double-blind).
3. **Hypothesis testing:** The null hypothesis is that the drug has no effect.
4. **Multiple testing correction:** If you test 20 outcomes, one will appear significant by chance at the 5% level. Corrections like the Bonferroni method adjust for this.

The statistical machinery prevents us from being fooled by random variation.

### A/B Testing in Technology

Tech companies run thousands of A/B tests — experiments where users are randomly shown version A or version B of a feature. The company measures outcomes (clicks, purchases, time spent) and uses hypothesis testing to decide which version is better.

**Example:** A website tests two button colors. Version A (blue) gets 4.2% clicks; version B (green) gets 4.5% clicks. With 100,000 users per group, is this difference statistically significant?

The statistician computes a z-test:

```
z = (0.045 - 0.042) / √(p(1-p)(1/n_A + 1/n_B))
```

where `p` is the pooled proportion. If `z > 1.96` (the threshold for 95% confidence), the difference is statistically significant.

But *practical* significance matters too: is a 0.3 percentage point increase worth the engineering effort? Statistics tells you whether an effect is real; judgment tells you whether it matters.

### Insurance and Risk Assessment

Insurance companies are, at their core, applied statistics operations. They use actuarial tables — massive datasets of mortality, accident, and illness rates — to calculate premiums. The Law of Large Numbers guarantees that over millions of policies, actual losses will be close to expected losses.

---

## Summary

| Concept | Core Idea |
|---------|-----------|
| Counting principles | Multiplication rule, permutations, combinations |
| Probability axioms | Non-negativity, total probability = 1, additivity |
| Conditional probability | How the probability of A changes when B is known |
| Bayes' theorem | Updating beliefs given new evidence |
| Distributions | Binomial (discrete counts), Normal (continuous bell curve) |
| Expected value | Long-run average outcome |
| Law of Large Numbers | Sample averages converge to population means |
| Central Limit Theorem | Averages of large samples are approximately normal |
| Hypothesis testing | A framework for deciding if data contradicts a claim |
| P-values | Probability of data this extreme if H_0 is true |
| Confidence intervals | A procedure that captures the true value X% of the time |

> **Key insight:** Probability and statistics provide the bridge between mathematical idealization and the messy real world. They let us make rigorous statements about uncertainty, draw reliable conclusions from limited data, and make decisions when perfect information is impossible.

---

*Return to [Section Overview](README.md)*
