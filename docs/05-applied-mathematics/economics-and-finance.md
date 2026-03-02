# Economics and Finance: The Mathematics of Markets and Money

Economics and finance are built on mathematical models. Every price, every interest rate, every insurance premium, and every investment strategy is the output of a mathematical calculation. Understanding the math behind these systems demystifies how money works and reveals why markets behave the way they do.

> "Economics is a mathematical science, even though not all economists know it."
> -- Leon Walras

---

## Supply and Demand as Functions

### The Most Famous Graph in Economics

Supply and demand are **functions** -- mathematical relationships between price and quantity.

**Demand function**: As price increases, quantity demanded decreases.

```
Q_d = a - b * P
```

**Supply function**: As price increases, quantity supplied increases.

```
Q_s = c + d * P
```

where a, b, c, d are positive constants that depend on the specific market.

**Equilibrium** occurs where supply equals demand:

```
Q_d = Q_s
a - b * P = c + d * P
P* = (a - c) / (b + d)
```

### A Concrete Example

Suppose the demand for coffee is Q_d = 100 - 2P and supply is Q_s = 10 + 3P (where P is in dollars and Q is in thousands of cups):

```
100 - 2P = 10 + 3P
90 = 5P
P* = $18
Q* = 100 - 2(18) = 64 thousand cups
```

At $18 per unit, 64,000 cups are bought and sold. If the government sets a price ceiling below $18, a shortage results. If it sets a price floor above $18, a surplus results. The math predicts both outcomes precisely.

### Elasticity

**Price elasticity of demand** measures how sensitive buyers are to price changes:

```
E = (% change in quantity) / (% change in price) = (dQ/dP) * (P/Q)
```

| Elasticity | Meaning | Example |
|-----------|---------|---------|
| |E| > 1 | Elastic (sensitive to price) | Luxury goods, entertainment |
| |E| < 1 | Inelastic (insensitive to price) | Gasoline, insulin, salt |
| |E| = 1 | Unit elastic | Theoretical boundary case |

> **Why this matters**: Governments use elasticity to predict the effect of taxes. Taxing inelastic goods (like cigarettes) raises revenue because people keep buying. Taxing elastic goods causes people to stop buying, reducing revenue.

---

## Optimization: Maximizing Profit, Minimizing Cost

### Calculus in Business

Every business faces optimization problems: maximize revenue, minimize cost, maximize profit. Calculus provides the tools.

**Profit** = Revenue - Cost = P(Q) * Q - C(Q)

To find the quantity that maximizes profit, take the derivative and set it to zero:

```
d(Profit)/dQ = d(Revenue)/dQ - d(Cost)/dQ = 0
```

This gives us the fundamental rule: **profit is maximized when marginal revenue equals marginal cost**.

### Example: A Factory

Suppose a factory's revenue is R(Q) = 50Q - 0.5Q² and cost is C(Q) = 10Q + 100:

```
Marginal Revenue: dR/dQ = 50 - Q
Marginal Cost: dC/dQ = 10

Set equal: 50 - Q = 10
Q* = 40 units
```

At 40 units, the factory maximizes profit. Producing more or fewer units yields less profit. This is not a rule of thumb -- it is a mathematical theorem.

### Constrained Optimization with Lagrange Multipliers

In practice, businesses face constraints (limited budget, limited labor, limited materials). **Lagrange multipliers** handle optimization with constraints.

**Problem**: Maximize output f(x, y) subject to budget constraint g(x, y) = c.

**Method**: Solve the system where the gradient of f equals lambda times the gradient of g:

```
grad(f) = lambda * grad(g)
g(x, y) = c
```

The value lambda is the **shadow price** -- it tells you how much one more dollar of budget would increase output. This concept is used throughout economics and operations research.

---

## Game Theory

### Mathematics of Strategic Interaction

Game theory analyzes situations where the outcome depends on the choices of multiple decision-makers, each acting in their own interest.

### The Prisoner's Dilemma

Two suspects are arrested. Each can either **cooperate** (stay silent) or **defect** (betray the other). The payoffs:

| | Suspect B Cooperates | Suspect B Defects |
|---|---------------------|-------------------|
| **Suspect A Cooperates** | Both get 1 year | A gets 10 years, B goes free |
| **Suspect A Defects** | A goes free, B gets 10 years | Both get 5 years |

The **dominant strategy** for each suspect is to defect, because defecting gives a better outcome regardless of what the other does. But if both defect, they get 5 years each -- worse than if both cooperated (1 year each).

This is the core tension of game theory: **individual rationality can lead to collectively suboptimal outcomes**.

### Nash Equilibrium

A **Nash equilibrium** is a set of strategies where no player can improve their outcome by unilaterally changing their strategy. In the Prisoner's Dilemma, (Defect, Defect) is the Nash equilibrium.

John Nash proved that every finite game has at least one Nash equilibrium (possibly involving randomized strategies). This result won him the Nobel Prize in Economics in 1994.

### Applications

| Domain | Game Theory Application |
|--------|------------------------|
| Business | Pricing wars, market entry decisions |
| Politics | Voting strategies, coalition formation |
| Biology | Evolutionary stable strategies |
| Auctions | Bidding strategies (eBay, government spectrum auctions) |
| International relations | Arms races, trade negotiations |
| Technology | Network effects, platform competition |

> **Real-world example**: Mobile carriers choosing pricing plans is a game. If one carrier lowers prices, others must respond. Nash equilibrium analysis predicts the stable market prices.

---

## Linear Programming

### Optimizing with Linear Constraints

**Linear programming** (LP) finds the best outcome (maximum profit or minimum cost) given linear constraints. It was developed by George Dantzig in 1947 and is now used in virtually every large organization.

**Standard form**:

```
Maximize:    c^T * x
Subject to:  A * x <= b
             x >= 0
```

where x is the vector of decision variables, c contains the objective coefficients, A is the constraint matrix, and b is the constraint vector.

### Example: Production Planning

A factory makes chairs and tables:

| | Chair | Table | Available |
|---|-------|-------|-----------|
| Wood (units) | 2 | 4 | 120 |
| Labor (hours) | 3 | 2 | 100 |
| Profit ($) | 40 | 50 | Maximize |

Let x = chairs, y = tables:

```
Maximize:    40x + 50y
Subject to:  2x + 4y <= 120  (wood)
             3x + 2y <= 100  (labor)
             x, y >= 0
```

The solution lies at a corner of the feasible region (this is always true for linear programs). Solving yields x = 20 chairs, y = 20 tables, profit = $1,800.

### Scale of Modern LP

Modern linear programs can have millions of variables and constraints. They are used for:

- Airline scheduling (crew assignments, gate assignments, flight routes)
- Supply chain optimization
- Military logistics
- Energy grid management
- Portfolio optimization

---

## The Black-Scholes Model: Options Pricing

### The Equation That Earned a Nobel Prize

An **option** is a contract that gives you the right (but not the obligation) to buy or sell an asset at a specific price in the future. How do you determine a fair price for this contract?

In 1973, Fischer Black, Myron Scholes, and Robert Merton developed the **Black-Scholes model**, which provides an exact formula for European option prices. Scholes and Merton received the Nobel Prize in 1997 (Black had passed away).

### The Black-Scholes Formula

For a European call option (the right to buy):

```
C = S * N(d1) - K * e^(-rT) * N(d2)
```

where:

| Symbol | Meaning |
|--------|---------|
| C | Call option price |
| S | Current stock price |
| K | Strike price (agreed purchase price) |
| r | Risk-free interest rate |
| T | Time until expiration |
| N() | Cumulative normal distribution function |
| d1, d2 | Intermediate values involving S, K, r, T, and volatility |

### What the Math Says

The formula tells us that an option's value depends on five things:

1. **Current stock price** (higher stock price = more valuable call option)
2. **Strike price** (lower strike = more valuable call)
3. **Time to expiration** (more time = more valuable)
4. **Volatility** (more volatile = more valuable)
5. **Interest rate** (higher rate = slightly more valuable call)

### The Underlying Differential Equation

The Black-Scholes formula comes from solving a partial differential equation:

```
dV/dt + 0.5 * sigma² * S² * d²V/dS² + r * S * dV/dS - r * V = 0
```

This is a diffusion equation similar to the heat equation in physics. The analogy is deep: option prices "diffuse" through the space of possible stock prices, just as heat diffuses through a material.

> **Important caveat**: The Black-Scholes model assumes stock prices follow a log-normal distribution with constant volatility. Real markets violate these assumptions, especially during crises. The 2008 financial crisis was partly caused by over-reliance on mathematical models that underestimated extreme events.

---

## Risk Modeling and Value at Risk

### Measuring Financial Risk

**Value at Risk (VaR)** answers the question: "What is the maximum loss I can expect over a given time period, at a given confidence level?"

**Example**: "The 1-day 95% VaR of this portfolio is $1 million" means there is a 95% probability that the portfolio will not lose more than $1 million in one day.

### How VaR Is Calculated

Three common methods:

1. **Historical simulation**: Use actual past returns to estimate the distribution of losses
2. **Parametric (variance-covariance)**: Assume returns follow a normal distribution, use portfolio variance
3. **Monte Carlo simulation**: Generate thousands of random scenarios and measure losses

### Limitations

VaR tells you the threshold but not how bad losses can be beyond that threshold. A portfolio might have a 95% VaR of $1 million but could lose $100 million in the worst 5% of scenarios. This is why **Conditional VaR** (Expected Shortfall) is increasingly used -- it measures the average loss in the tail.

---

## Monte Carlo Simulations

### Using Randomness to Solve Problems

Monte Carlo methods use **random sampling** to estimate quantities that are difficult or impossible to calculate analytically. Named after the casino in Monaco, these methods embrace randomness rather than fighting it.

### How It Works

**Example: Estimating pi**

1. Draw a square with side length 2 (area = 4)
2. Inscribe a circle with radius 1 (area = pi)
3. Randomly generate points inside the square
4. Count how many fall inside the circle
5. Ratio = pi / 4, so pi = 4 * (points in circle / total points)

| Random Points | Estimate of Pi |
|---------------|---------------|
| 100 | ~3.12 |
| 10,000 | ~3.141 |
| 1,000,000 | ~3.14159 |

### Applications in Finance

Monte Carlo simulations are essential for:

- **Option pricing**: Especially for complex options where no analytical formula exists
- **Portfolio risk assessment**: Simulating thousands of market scenarios
- **Retirement planning**: Modeling how savings grow under uncertain market conditions
- **Insurance**: Estimating claim distributions
- **Project management**: Estimating project completion times under uncertainty

> **Power of the method**: Monte Carlo can handle any probability distribution, any number of correlated variables, and any complexity of relationships. It trades mathematical elegance for computational brute force.

---

## Time Value of Money and Compound Interest

### Einstein's "Eighth Wonder of the World"

The most powerful concept in personal finance is **compound interest** -- earning interest on your interest.

> "Compound interest is the eighth wonder of the world. He who understands it, earns it; he who doesn't, pays it."
> -- Attributed to Albert Einstein (though the attribution is disputed)

### The Formula

```
A = P * (1 + r/n)^(n*t)
```

| Symbol | Meaning |
|--------|---------|
| A | Final amount |
| P | Principal (initial investment) |
| r | Annual interest rate |
| n | Compounding frequency (times per year) |
| t | Time (years) |

### The Power of Compounding

Starting with $10,000 at 7% annual return:

| Years | Value | Growth |
|-------|-------|--------|
| 0 | $10,000 | -- |
| 10 | $19,672 | Nearly doubled |
| 20 | $38,697 | Nearly quadrupled |
| 30 | $76,123 | More than 7x |
| 40 | $149,745 | Nearly 15x |

The growth is **exponential**, not linear. This is why starting to invest early matters so much -- a 25-year-old who invests $5,000/year for 10 years and stops will typically have more at retirement than a 35-year-old who invests $5,000/year for 30 years.

### Continuous Compounding

As compounding frequency n approaches infinity, the formula becomes:

```
A = P * e^(r*t)
```

The number **e** (approximately 2.71828) appears naturally from the mathematics of continuous growth, connecting finance to calculus.

---

## Portfolio Theory: Markowitz and Diversification

### The Mathematics of "Don't Put All Your Eggs in One Basket"

Harry Markowitz's **Modern Portfolio Theory** (1952, Nobel Prize 1990) showed mathematically why diversification works.

### Key Insight

The risk of a portfolio is **not** the average risk of its components. Because assets are imperfectly correlated, combining them reduces overall risk.

**Portfolio return** (weighted average):

```
E(R_p) = w_1 * E(R_1) + w_2 * E(R_2)
```

**Portfolio variance** (this is where the magic happens):

```
Var(R_p) = w_1² * Var(R_1) + w_2² * Var(R_2) + 2 * w_1 * w_2 * Cov(R_1, R_2)
```

The covariance term is critical. If two assets are negatively correlated (when one goes up, the other tends to go down), the portfolio variance can be **less than either individual asset's variance**.

### The Efficient Frontier

Markowitz showed that for any desired level of return, there is a portfolio with minimum risk. The set of all such optimal portfolios forms the **efficient frontier** -- a curve in risk-return space. Rational investors should only hold portfolios on this frontier.

---

## Behavioral Economics and Probability

### When Humans Get Math Wrong

Behavioral economics studies how people actually make decisions, often deviating from mathematical rationality.

### Common Biases

| Bias | Description | Mathematical Reality |
|------|-------------|---------------------|
| Gambler's fallacy | "I've lost 5 times, so I'm due for a win" | Each event is independent; probability does not change |
| Anchoring | First number heard influences estimates | Rational estimates should be based on data, not anchors |
| Loss aversion | Losing $100 feels worse than gaining $100 feels good | Kahneman and Tversky showed losses are weighted ~2x gains |
| Overconfidence | Estimating 90% confidence intervals that are far too narrow | Calibration studies show people are right ~50% of the time |
| Base rate neglect | Ignoring prior probabilities when evaluating evidence | Bayes' theorem provides the correct calculation |

### Prospect Theory

Kahneman and Tversky's **prospect theory** (Nobel Prize 2002) provides a mathematical model of how people actually evaluate risk:

- People evaluate outcomes relative to a **reference point** (not in absolute terms)
- The **value function** is concave for gains and convex for losses (diminishing sensitivity)
- The value function is steeper for losses than gains (loss aversion)
- People **overweight** small probabilities and **underweight** large ones

This explains why people simultaneously buy lottery tickets (overweighting the small chance of winning) and insurance (overweighting the small chance of catastrophe).

---

## Econometrics Basics

### Statistics Applied to Economics

Econometrics uses statistical methods to test economic theories and forecast economic variables.

### Linear Regression in Economics

The workhorse of econometrics is **linear regression**:

```
Y = beta_0 + beta_1 * X_1 + beta_2 * X_2 + ... + epsilon
```

where Y is the outcome variable, X_i are explanatory variables, beta_i are coefficients to estimate, and epsilon is the error term.

**Example**: Does education affect income?

```
Income = beta_0 + beta_1 * YearsOfEducation + beta_2 * Experience + epsilon
```

If beta_1 = 5,000, this suggests each additional year of education is associated with $5,000 higher annual income, holding experience constant.

### Causal Inference

The fundamental challenge of econometrics: **correlation does not imply causation**. Techniques to establish causality include:

- **Randomized controlled trials** (the gold standard)
- **Instrumental variables** (finding an external factor that affects the cause but not the outcome directly)
- **Difference-in-differences** (comparing changes over time between treatment and control groups)
- **Regression discontinuity** (exploiting arbitrary cutoffs in policy)

---

## Cryptocurrency Mathematics

### Digital Money Built on Math

Cryptocurrencies combine several mathematical concepts covered in this section and the cryptography chapter:

**Elliptic curve digital signatures**: Every transaction is signed using ECDSA (Elliptic Curve Digital Signature Algorithm), proving the owner authorized it.

**Hash functions**: SHA-256 (Bitcoin) and Keccak-256 (Ethereum) secure the blockchain.

**Game theory**: Mining incentives are designed so that honest behavior is the Nash equilibrium. Attacking the network is more expensive than participating honestly.

**Monetary policy as a mathematical function**: Bitcoin's supply follows a geometric series:

```
Total supply = 21,000,000 BTC (limit as block rewards halve every 210,000 blocks)
```

The block reward is:

```
Reward(n) = 50 * (1/2)^(floor(n / 210,000))
```

where n is the block number. This creates a deflationary monetary policy encoded in pure mathematics.

---

## Summary

| Topic | Core Math | Real-World Application |
|-------|-----------|----------------------|
| Supply and demand | Functions, algebra | Price prediction, policy analysis |
| Optimization | Calculus | Business decisions, resource allocation |
| Game theory | Strategic analysis, probability | Business strategy, auctions, politics |
| Linear programming | Linear algebra, optimization | Logistics, scheduling, planning |
| Black-Scholes | Partial differential equations | Options pricing |
| Risk modeling | Probability, statistics | Financial risk management |
| Monte Carlo | Random sampling, probability | Complex financial modeling |
| Compound interest | Exponential functions | Personal finance, banking |
| Portfolio theory | Statistics, optimization | Investment management |
| Behavioral economics | Probability, psychology | Understanding market anomalies |
| Econometrics | Statistics, regression | Economic research, policy evaluation |
| Cryptocurrency | Cryptography, game theory | Decentralized finance |

> **The takeaway**: Financial markets are mathematical systems. The prices you see, the interest rates you pay, and the returns you earn are all outputs of mathematical models. Understanding even the basics gives you a significant advantage in navigating the financial world.

---

*Next: [Biology and Medicine](biology-and-medicine.md) -- how mathematics saves lives.*
