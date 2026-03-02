# Logic and Proof

## Introduction

Mathematics is not about memorizing formulas. It is about **knowing things for certain**. A physicist runs an experiment a thousand times and becomes very confident in a result. A mathematician proves something once and knows it is true forever, everywhere, without exception.

How is that possible? The answer lies in **logic** -- the science of valid reasoning -- and **proof** -- the method of chaining logical steps into an airtight argument. This chapter will teach you both.

---

## Part 1: Mathematical Statements

### What Is a Statement?

A **mathematical statement** (or **proposition**) is a sentence that is either true or false, but not both. That is the only requirement: it must have a definite truth value.

**Examples of statements:**
- "7 is a prime number." (True)
- "2 + 3 = 6." (False)
- "Every even number greater than 2 is the sum of two primes." (This is either true or false -- we just do not know which yet. It is still a statement.)

**Not statements:**
- "Is 5 a prime number?" (A question, not a claim)
- "x + 3 = 10." (Depends on x -- not yet a statement; it becomes one when x is specified)
- "This sentence is false." (A paradox -- it cannot be assigned true or false consistently)

> **Key Insight:** The entire machinery of logic operates on statements. If something is not a statement, logic has nothing to say about it.

### Open Sentences and Variables

The expression "x + 3 = 10" is called an **open sentence**. It contains a variable (x) and becomes a statement when you substitute a value. For x = 7 it is true; for x = 4 it is false. We will return to this idea when we discuss predicate logic.

---

## Part 2: Logical Connectives

Statements can be combined using **logical connectives** to form more complex statements. There are five fundamental connectives.

### Negation (NOT)

The **negation** of a statement P, written **NOT P** (or ~P, or "P is false"), simply flips the truth value.

| P     | NOT P |
|-------|-------|
| True  | False |
| False | True  |

**Example:** If P is "It is raining," then NOT P is "It is not raining."

### Conjunction (AND)

The **conjunction** of P and Q, written **P AND Q** (or P ^ Q), is true only when both P and Q are true.

| P     | Q     | P AND Q |
|-------|-------|---------|
| True  | True  | True    |
| True  | False | False   |
| False | True  | False   |
| False | False | False   |

**Example:** "It is raining AND I have an umbrella" is only true if both parts are true. If either part fails, the whole statement is false.

### Disjunction (OR)

The **disjunction** of P and Q, written **P OR Q** (or P v Q), is true when at least one of P or Q is true. This is the **inclusive or** -- both can be true simultaneously.

| P     | Q     | P OR Q |
|-------|-------|--------|
| True  | True  | True   |
| True  | False | True   |
| False | True  | True   |
| False | False | False  |

**Example:** "I will have coffee OR I will have tea" is true if you have coffee, tea, or both. It is only false if you have neither.

> **Watch out:** In everyday English, "or" often means "one or the other but not both" (exclusive or). In mathematics, OR is always inclusive unless explicitly stated otherwise.

### Implication (IF...THEN / IMPLIES)

The **implication** P IMPLIES Q (written P -> Q, read "if P then Q") is the most important and most confusing connective. It is false **only** when P is true and Q is false.

| P     | Q     | P IMPLIES Q |
|-------|-------|-------------|
| True  | True  | True        |
| True  | False | False       |
| False | True  | True        |
| False | False | True        |

**Why are the last two rows true?** Think of it as a promise. "If it rains, I will bring an umbrella." When does this promise get broken? Only when it rains and you do *not* bring an umbrella. If it does not rain, the promise is intact regardless -- you never said anything about what you would do on a sunny day.

**Real example:** "If n is divisible by 4, then n is even."
- n = 12: divisible by 4 and even. True. (T -> T)
- n = 6: not divisible by 4, but even. True. (F -> T, promise not broken)
- n = 7: not divisible by 4, not even. True. (F -> F, promise not broken)
- Can we ever have n divisible by 4 but not even? No. The implication holds for all integers.

### Biconditional (IF AND ONLY IF)

The **biconditional** P IF AND ONLY IF Q (written P <-> Q, or "P iff Q") is true when P and Q have the same truth value.

| P     | Q     | P IFF Q |
|-------|-------|---------|
| True  | True  | True    |
| True  | False | False   |
| False | True  | False   |
| False | False | True    |

**Example:** "A number is even IF AND ONLY IF it is divisible by 2." This captures exact equivalence -- the two properties always go together.

---

## Part 3: Predicate Logic and Quantifiers

Propositional logic deals with fixed statements. But mathematics often makes claims about *all* numbers, or asserts that *some* object exists with a property. For this, we need **predicate logic**.

### Predicates

A **predicate** is a statement template with one or more variables. We write P(x) to mean "property P applied to x."

- P(x): "x is prime"
- Q(x, y): "x is greater than y"

P(7) is a statement (true). P(4) is a statement (false). P(x) by itself is a predicate -- it becomes a statement when x gets a value.

### Universal Quantifier: "For All"

The symbol **for all** is written as an upside-down A. We will write it as `for all` in text. The statement `for all x, P(x)` means "P(x) is true for every possible x in the domain."

**Example:** "For all integers n, n + 0 = n." This claims that adding zero does nothing, and it holds for every single integer.

**To disprove** a "for all" statement, you only need **one counterexample**.

### Existential Quantifier: "There Exists"

The symbol **there exists** is written as a backwards E. We will write it as `there exists` in text. The statement `there exists x such that P(x)` means "there is at least one x for which P(x) is true."

**Example:** "There exists a prime number greater than 100." True -- 101 is prime.

**To prove** a "there exists" statement, you only need to find **one witness**.

### Combining Quantifiers

Powerful mathematical statements often combine quantifiers:

- "For all epsilon > 0, there exists delta > 0 such that..." -- this is the structure behind the formal definition of limits in calculus.
- "There exists a number N such that for all n > N, ..." -- this appears in the definition of convergence.

> **Key Insight:** The order of quantifiers matters enormously. "For all x, there exists y such that y > x" (true -- you can always find a bigger number) is very different from "There exists y such that for all x, y > x" (false -- there is no single number bigger than all others).

### Negating Quantified Statements

Negation flips quantifiers:
- NOT (for all x, P(x)) is equivalent to: there exists x such that NOT P(x).
- NOT (there exists x, P(x)) is equivalent to: for all x, NOT P(x).

**In plain English:** "Not all swans are white" means "There exists a swan that is not white." And "There is no perfect number less than 6" means "All numbers less than 6 are not perfect."

---

## Part 4: Proof Techniques

Now for the heart of mathematics. A **proof** is a logical argument that establishes the truth of a statement beyond any doubt. Here are the main techniques, each illustrated with a worked example.

### Technique 1: Direct Proof

**Strategy:** Assume the hypothesis is true and use logical steps to arrive at the conclusion.

**Theorem:** The sum of any two even numbers is even.

**Proof:**
Let a and b be even numbers. By definition, an even number is one that can be written as 2k for some integer k.

So a = 2m for some integer m, and b = 2n for some integer n.

Then a + b = 2m + 2n = 2(m + n).

Since m + n is an integer (call it k), we have a + b = 2k, which is even by definition.

Therefore, the sum of two even numbers is even. QED.

> **Why this works:** We started from the definition, used algebra (which preserves truth), and arrived at the conclusion. Every step is justified. There is no gap an opponent could attack.

### Technique 2: Proof by Contradiction

**Strategy:** Assume the statement you want to prove is *false*. Show that this assumption leads to an impossibility (a contradiction). Since the assumption leads to nonsense, the original statement must be true.

**Theorem:** The square root of 2 is irrational.

**Proof:**
Suppose, for the sake of contradiction, that sqrt(2) is rational. Then we can write sqrt(2) = a/b where a and b are integers with no common factors (the fraction is fully reduced).

Squaring both sides: 2 = a^2 / b^2, so a^2 = 2b^2.

This means a^2 is even, which means a itself must be even (because if a were odd, a^2 would be odd). So a = 2k for some integer k.

Substituting: (2k)^2 = 2b^2, which gives 4k^2 = 2b^2, so b^2 = 2k^2.

This means b^2 is even, so b is even.

But now both a and b are even, meaning they share a factor of 2. This contradicts our assumption that a/b was fully reduced.

Therefore, our assumption was wrong, and sqrt(2) is irrational. QED.

> **Analogy:** Proof by contradiction is like a detective who assumes the suspect is innocent and then finds this leads to an impossible timeline. The suspect must be guilty.

### Technique 3: Proof by Contrapositive

**Strategy:** Instead of proving "if P then Q," prove the logically equivalent statement "if NOT Q then NOT P."

These two are always equivalent. Think about it: "If it rains, then the ground is wet" says exactly the same thing as "If the ground is not wet, then it did not rain."

**Theorem:** If n^2 is even, then n is even.

**Proof (by contrapositive):**
We prove the contrapositive: "If n is not even (i.e., n is odd), then n^2 is not even (i.e., n^2 is odd)."

Let n be odd. Then n = 2k + 1 for some integer k.

n^2 = (2k + 1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1.

Since 2k^2 + 2k is an integer, n^2 has the form 2m + 1, so n^2 is odd.

Therefore, by contrapositive, if n^2 is even, then n is even. QED.

> **When to use it:** The contrapositive is especially useful when the conclusion is hard to work with directly, but its negation gives you something concrete to start from.

### Technique 4: Mathematical Induction

**Strategy:** Prove a statement for all natural numbers by showing two things:
1. **Base case:** The statement is true for n = 1 (or whatever the starting value is).
2. **Inductive step:** *If* the statement is true for some arbitrary n = k, *then* it is true for n = k + 1.

Together, these create an infinite chain: true for 1, so true for 2, so true for 3, and so on forever.

**Analogy:** Imagine an infinite line of dominoes. You show that (1) the first domino falls, and (2) whenever any domino falls, it knocks over the next one. Conclusion: every domino falls.

**Theorem:** For all natural numbers n, 1 + 2 + 3 + ... + n = n(n+1)/2.

**Proof:**

**Base case (n = 1):**
Left side: 1.
Right side: 1(1+1)/2 = 1.
They are equal. The base case holds.

**Inductive step:**
Assume the formula holds for n = k. That is, assume:
```
1 + 2 + 3 + ... + k = k(k+1)/2
```

We must show it holds for n = k + 1. Consider the sum:
```
1 + 2 + 3 + ... + k + (k+1)
```

By the inductive hypothesis, the first k terms sum to k(k+1)/2, so:
```
k(k+1)/2 + (k+1)  =  (k+1) * [k/2 + 1]  =  (k+1)(k+2)/2
```

This is exactly the formula with n = k + 1. The inductive step holds.

By the principle of mathematical induction, the formula holds for all natural numbers n. QED.

### A Second Induction Example

**Theorem:** For all n >= 1, the number 4^n - 1 is divisible by 3.

**Proof:**

**Base case (n = 1):** 4^1 - 1 = 3, which is divisible by 3. Check.

**Inductive step:** Assume 4^k - 1 is divisible by 3 for some k >= 1. That is, 4^k - 1 = 3m for some integer m, which means 4^k = 3m + 1.

Now consider 4^(k+1) - 1:
```
4^(k+1) - 1  =  4 * 4^k - 1  =  4(3m + 1) - 1  =  12m + 4 - 1  =  12m + 3  =  3(4m + 1)
```

Since 4m + 1 is an integer, 4^(k+1) - 1 is divisible by 3. The inductive step holds.

By induction, 4^n - 1 is divisible by 3 for all n >= 1. QED.

---

## Part 5: Why Proof Matters

### Proof vs. Evidence

In the empirical sciences, you gather evidence and form theories. A theory is always provisional -- new evidence might overturn it. Newtonian gravity worked for centuries until Einstein showed it was an approximation.

In mathematics, a proof is **permanent**. The Pythagorean theorem, proved over 2,500 years ago, is just as true today as it was then. No future discovery will overturn it. This is because mathematical proof does not depend on observation -- it depends on logic alone.

### When Intuition Fails

This is why proof matters: human intuition is unreliable about mathematical truth.

Consider this claim: "Every even number greater than 2 can be written as the sum of two primes." (Goldbach's Conjecture.) Computers have verified this for numbers up to 4 x 10^18. Every mathematician believes it is true. But no one has proved it. In mathematics, billions of examples are not enough -- we need a proof.

Here is a case where intuition is actually wrong. The number n^2 - n + 41 produces primes for n = 1, 2, 3, ..., 40. Every single one. You might guess the pattern continues forever. But for n = 41, you get 41^2 - 41 + 41 = 41^2 = 1681, which is not prime. Testing is not proof.

---

## Part 6: Famous Proofs Explained Simply

### The Infinitude of Primes

**Theorem (Euclid, ~300 BCE):** There are infinitely many prime numbers.

**Proof:** Suppose, for contradiction, that there are only finitely many primes. List them all: p_1, p_2, ..., p_n.

Now consider the number N = (p_1 x p_2 x ... x p_n) + 1.

What happens when we try to divide N by any of our primes? When we divide N by p_1, we get a remainder of 1 (because N is the product of all primes plus 1). The same is true for p_2, p_3, and every prime on our list.

So N is not divisible by any prime on our list. But every integer greater than 1 either is prime or has a prime factor. So N either is itself a new prime (not on our list) or is divisible by some prime not on our list.

Either way, our list was incomplete. This contradicts our assumption that we had listed all primes.

Therefore, there are infinitely many primes. QED.

> **Why this proof is beautiful:** It is over 2,300 years old and requires nothing beyond basic arithmetic. Yet it settles an infinite question with complete certainty.

### The Irrationality of sqrt(2)

We already proved this above (see Proof by Contradiction). It is worth noting that this discovery reportedly shocked the ancient Greek Pythagoreans, who believed all quantities could be expressed as ratios of whole numbers. According to legend, the mathematician Hippasus was drowned at sea for revealing this disturbing truth.

Whether the legend is true or not, the mathematical result certainly is: there is no fraction a/b that, when squared, gives exactly 2.

---

## Part 7: Building Your Proof Intuition

### How to Choose a Proof Technique

There is no algorithm for choosing the "right" method, but here are useful guidelines:

| If the statement looks like...                 | Try...                  |
|-----------------------------------------------|-------------------------|
| "If P then Q" with P giving useful structure  | Direct proof            |
| "X does not exist" or "X is impossible"       | Proof by contradiction  |
| "If P then Q" but Q is hard to use directly   | Proof by contrapositive |
| "For all natural numbers n, ..."              | Mathematical induction  |
| "There exists an X such that ..."             | Construct a specific X  |

### Common Mistakes to Avoid

1. **Assuming what you want to prove.** (Circular reasoning.) You cannot use the conclusion as a step in the proof.
2. **Proving a single case instead of the general case.** Showing the formula works for n = 5 is not the same as proving it for all n.
3. **Confusing an implication with its converse.** "If it rains, the ground is wet" does not mean "If the ground is wet, it rained." (Someone could have used a hose.)
4. **Forgetting the base case in induction.** Without the base case, you have dominoes lined up but no finger to push the first one.

---

## Summary

- **Statements** are sentences that are true or false. Logic operates on statements.
- **Connectives** (AND, OR, NOT, IMPLIES, IFF) combine simple statements into complex ones.
- **Quantifiers** (for all, there exists) let us make claims about entire collections of objects.
- **Proof** is the gold standard of mathematical certainty. The main techniques are direct proof, contradiction, contrapositive, and induction.
- Mathematical proof is **permanent and universal**. It does not depend on experiments, observations, or opinions.

Logic and proof are the tools you will use in every other area of mathematics. They are the grammar that makes mathematical communication precise, unambiguous, and trustworthy.
