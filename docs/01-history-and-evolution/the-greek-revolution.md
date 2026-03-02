# The Greek Revolution: From Computation to Proof

Every civilization before the Greeks used mathematics as a tool. They computed areas, tracked planets, divided grain, and built monuments. They were extraordinarily good at it. But they rarely, if ever, asked a question that would have seemed strange to a Babylonian scribe or an Egyptian surveyor:

*Why does this work?*

The Greeks asked that question, and the answer they demanded -- **rigorous logical proof** -- transformed mathematics from a collection of useful recipes into an eternal structure of absolute truths. This chapter tells the story of that transformation.

---

## What Made the Greeks Different?

To understand why the Greek approach was revolutionary, consider this comparison:

| Aspect | Before the Greeks | The Greek Approach |
|--------|------------------|-------------------|
| **Goal** | Get the right answer | Prove *why* the answer is right |
| **Method** | Rules and recipes, learned by example | Logical deduction from stated axioms |
| **Scope** | Specific problems | Universal truths |
| **Validation** | "It works in practice" | "It must work in all cases, and here is why" |
| **Knowledge type** | Empirical (based on observation) | Deductive (based on reasoning) |

A Babylonian mathematician could tell you that a triangle with sides 3, 4, and 5 has a right angle. A Greek mathematician would prove that **every** triangle whose sides satisfy a^2 + b^2 = c^2 has a right angle, and that this must be true not because we have checked many cases, but because it follows inevitably from the definitions and axioms of geometry.

> **Key insight:** The Greek revolution was not about new calculations. It was about a new **standard of truth**. For the Greeks, mathematical knowledge had to be **certain** -- not probably true, not true in all the cases we have checked, but *necessarily* and *eternally* true. This is an astonishingly ambitious demand, and mathematics is the only human endeavor that has come close to meeting it.

### Why Greece?

Historians debate why this shift happened in Greece specifically. Contributing factors likely include:

- **Greek philosophical culture** valued debate, argumentation, and the pursuit of knowledge for its own sake
- The Greek **polis** (city-state) fostered public debate and rhetoric, creating a culture that valued persuasion through reason
- Greek thinkers had access to Babylonian and Egyptian mathematical knowledge (through trade and colonization) and could build upon it
- The relative political fragmentation of Greece meant that ideas competed in a marketplace, rather than being dictated by a central authority

---

## Thales of Miletus (c. 624 -- 546 BCE)

**Thales** is traditionally considered the first Greek mathematician and the first philosopher in the Western tradition. He lived in Miletus, a Greek city on the coast of what is now Turkey -- a crossroads of Greek and Eastern cultures.

Thales is credited with several geometric theorems, including:

- A circle is bisected by its diameter
- The base angles of an isosceles triangle are equal
- Vertical angles (formed by two intersecting lines) are equal
- **Thales' theorem**: any angle inscribed in a semicircle is a right angle

What matters about Thales is not just *what* he proved but *that he proved it*. According to tradition, he was the first person to demonstrate mathematical statements through logical reasoning rather than empirical observation or appeal to authority. He reportedly learned geometry in Egypt but went beyond what the Egyptians had done by seeking to understand *why* geometric facts are true.

> **Analogy:** Imagine the difference between a cookbook and a chemistry textbook. The cookbook says "add baking soda to make it rise." The chemistry textbook explains *why* baking soda makes dough rise -- the chemical reaction, the production of CO2 gas, the role of heat. Thales was the first person to demand a "chemistry textbook" approach to mathematics.

---

## Pythagoras and the Pythagorean School (c. 570 -- 495 BCE)

**Pythagoras** was born on the island of Samos and later founded a philosophical and mathematical community in Croton, southern Italy. The Pythagoreans were part philosophical school, part religious brotherhood, and part mathematical research group.

### "All Is Number"

The Pythagorean motto was **"All is number."** They believed that the universe was fundamentally mathematical -- that numbers and their relationships were the deep structure underlying all of reality. This idea, radical in the 6th century BCE, would echo through the centuries and find its fullest expression in modern physics.

The Pythagoreans discovered that musical harmony is mathematical. When you pluck a string and then pluck a string half its length, the second note is exactly one octave higher. A string 2/3 the length produces a fifth. A string 3/4 the length produces a fourth. **Musical harmony arises from simple numerical ratios.** This astonishing discovery convinced the Pythagoreans that numbers governed everything.

### The Pythagorean Theorem

The theorem that bears Pythagoras's name states:

> **In a right triangle, the square of the hypotenuse (the side opposite the right angle) equals the sum of the squares of the other two sides: a^2 + b^2 = c^2.**

As we saw in the previous chapter, this relationship was known empirically to the Babylonians, Indians, and Chinese. What Pythagoras (or his school) contributed was a **proof** -- a logical demonstration that this must be true for all right triangles, not just the specific ones that had been measured.

Over the centuries, more than 400 different proofs of the Pythagorean theorem have been discovered, including one by a twelve-year-old and one by a United States president (James A. Garfield, in 1876).

### The Crisis of Irrational Numbers

The Pythagoreans believed that all quantities could be expressed as ratios of whole numbers (what we call **rational numbers**). This belief was shattered by a discovery within their own school -- one of the most dramatic moments in the history of mathematics.

Consider a square with side length 1. By the Pythagorean theorem, its diagonal has length:

diagonal^2 = 1^2 + 1^2 = 2, so diagonal = sqrt(2)

A Pythagorean named **Hippasus** (according to tradition) proved that the square root of 2 **cannot** be expressed as a ratio of two whole numbers. It is **irrational** -- literally, "without ratio."

Here is the essence of the proof (one of the most beautiful in all of mathematics):

1. Suppose, for the sake of contradiction, that sqrt(2) = p/q, where p and q are whole numbers with no common factors.
2. Then 2 = p^2/q^2, so p^2 = 2q^2.
3. This means p^2 is even, which means p must be even (since the square of an odd number is always odd).
4. If p is even, then p = 2k for some integer k.
5. Substituting: (2k)^2 = 2q^2, so 4k^2 = 2q^2, so q^2 = 2k^2.
6. This means q^2 is even, so q must be even.
7. But if both p and q are even, they share a common factor of 2 -- contradicting our assumption.
8. Therefore, the assumption that sqrt(2) is rational must be false.

This proof is a classic example of **proof by contradiction** (reductio ad absurdum), one of the most powerful tools in the mathematician's arsenal.

> **The crisis:** The discovery of irrational numbers was devastating to the Pythagorean worldview. Legend has it that Hippasus was drowned at sea for revealing this secret -- though this story is likely apocryphal. What is not apocryphal is the intellectual crisis: if "all is number" but some quantities cannot be expressed as ratios of numbers, then the Pythagorean philosophy had a gaping hole. This crisis would take two centuries to resolve, and its resolution (through Eudoxus's theory of proportion, later refined by Euclid) was a landmark in the development of rigorous mathematics.

---

## Euclid and the Axiomatic Method (c. 300 BCE)

**Euclid** lived in Alexandria, Egypt, the intellectual capital of the Hellenistic world. Almost nothing is known about his life, but his work **Elements** is one of the most influential books ever written -- in any subject. It was used as a mathematics textbook for over 2,000 years, and its logical structure has influenced fields from philosophy to law to computer science.

### The Structure of the Elements

The Elements consists of 13 books covering plane geometry, number theory, and solid geometry. Its revolutionary feature is its **axiomatic method**:

1. Begin with a small set of **definitions** (what a point is, what a line is, etc.)
2. State a small set of **postulates** (self-evident truths that are assumed without proof)
3. State a small set of **common notions** (general logical principles)
4. **Derive everything else** through logical deduction from these foundations

Euclid's five postulates are:

1. A straight line can be drawn between any two points.
2. A straight line can be extended indefinitely.
3. A circle can be drawn with any center and any radius.
4. All right angles are equal.
5. If a straight line crossing two other straight lines makes the interior angles on one side less than two right angles, then the two lines, if extended, will meet on that side. (The **Parallel Postulate**)

The fifth postulate is noticeably more complicated than the others. For over 2,000 years, mathematicians tried to prove it from the other four -- and the eventual proof that it **cannot** be derived from them led to the discovery of non-Euclidean geometry in the 19th century, which in turn became the mathematical foundation for Einstein's general theory of relativity.

> **Key insight:** The axiomatic method is one of humanity's greatest intellectual inventions. The idea that you can start with a few simple, agreed-upon truths and build an entire cathedral of knowledge through pure logic is breathtaking. Every formal system in modern mathematics, computer science, and much of science is modeled on Euclid's approach.

### The Infinitude of Primes

One of the most famous proofs in the Elements (Book IX, Proposition 20) is Euclid's proof that **there are infinitely many prime numbers**. The argument is elegant:

1. Suppose there are only finitely many primes: p1, p2, ..., pn.
2. Consider the number N = (p1 x p2 x ... x pn) + 1.
3. N is not divisible by any of the primes p1, ..., pn (dividing by any of them leaves a remainder of 1).
4. Therefore, N is either prime itself or is divisible by some prime not in our list.
5. Either way, our list was incomplete -- contradiction.

This proof, written around 300 BCE, is still considered one of the most beautiful arguments in mathematics.

---

## Archimedes of Syracuse (c. 287 -- 212 BCE)

**Archimedes** is widely regarded as the greatest mathematician of antiquity and one of the greatest of all time. He combined the Greek love of proof with an extraordinary ability to solve practical problems.

### The Method of Exhaustion

Archimedes refined a technique called the **method of exhaustion** (originally developed by **Eudoxus**) to calculate areas and volumes of curved shapes. The idea is to approximate a curved figure with simpler shapes (typically polygons) and then show that the approximation can be made as close to the true answer as desired.

To calculate the area of a circle, Archimedes inscribed and circumscribed regular polygons:

- A hexagon inside the circle (6 sides) gives a rough lower bound
- A hexagon outside the circle gives a rough upper bound
- Double the number of sides: a 12-sided polygon is closer
- Double again: 24 sides, then 48, then 96 sides

Using 96-sided polygons, Archimedes proved that:

**3 + 10/71 < pi < 3 + 1/7**

That is: **3.14084... < pi < 3.14285...**

This is an extraordinary result for 250 BCE. Note that Archimedes did not just compute an approximation -- he **proved** rigorous bounds. He knew that pi was between these two values, with certainty.

> **The method of exhaustion is a precursor to calculus.** The core idea -- approximating a quantity with ever-finer approximations and then reasoning about the limit -- is exactly what Newton and Leibniz would formalize 1,900 years later. Archimedes was doing proto-calculus in the 3rd century BCE.

### Other Achievements of Archimedes

- Computed the surface area and volume of a sphere (his proudest result -- he asked that a sphere inscribed in a cylinder be carved on his tombstone)
- Discovered the principle of buoyancy (**Archimedes' Principle**), reportedly while in a bath, leading to the legendary exclamation "Eureka!" ("I have found it!")
- Invented war machines that defended Syracuse against the Romans
- Calculated that the number of grains of sand that could fill the universe was finite (in a work called *The Sand Reckoner*), in the process inventing a system for expressing very large numbers
- In his recently discovered **Palimpsest** (a manuscript overwritten by monks in the Middle Ages and recovered in the 20th century), he used a method essentially equivalent to integral calculus

---

## Apollonius of Perga (c. 262 -- 190 BCE)

**Apollonius** wrote the definitive ancient work on **conic sections** -- the curves formed by slicing a cone with a plane. These curves are:

| Conic Section | How it is formed | Modern importance |
|---------------|-----------------|-------------------|
| **Circle** | Plane cuts perpendicular to cone axis | Everywhere in mathematics |
| **Ellipse** | Plane cuts at an angle to axis | Planetary orbits (Kepler) |
| **Parabola** | Plane cuts parallel to cone slope | Projectile trajectories, satellite dishes |
| **Hyperbola** | Plane cuts steeper than cone slope | Navigation systems, special relativity |

Apollonius named these curves and studied their properties in exhaustive detail across eight books. His work seemed purely abstract at the time -- an exercise in geometry for its own sake. Yet nearly 2,000 years later, Kepler discovered that planets move in **ellipses**, and Newton showed that all orbits under gravity are conic sections. This is one of the most striking examples of pure mathematics anticipating practical application by centuries.

> **Key insight:** The story of conic sections illustrates an important truth about mathematics: results pursued purely for intellectual interest often turn out to be exactly what science needs later. This "unreasonable effectiveness of mathematics" (as physicist Eugene Wigner called it in 1960) remains one of the deepest mysteries about the relationship between mathematics and the physical world.

---

## Eratosthenes of Cyrene (c. 276 -- 194 BCE)

**Eratosthenes** was the chief librarian at the Library of Alexandria and a polymath who made contributions to mathematics, geography, astronomy, and more. His most famous achievement was **measuring the circumference of the Earth** using geometry and observation.

### How Eratosthenes Measured the Earth

Eratosthenes knew that at noon on the summer solstice in Syene (modern Aswan), the sun shone directly into a deep well -- meaning it was directly overhead. At the same time in Alexandria, roughly 800 kilometers to the north, a vertical pole cast a shadow. He measured the angle of the shadow and found it to be about 1/50 of a full circle (approximately 7.2 degrees).

His reasoning:

1. If the Earth is a sphere (which the Greeks already knew), then the angle of the shadow in Alexandria equals the angle at the Earth's center between Alexandria and Syene.
2. If that angle is 1/50 of a full circle, then the distance from Alexandria to Syene is 1/50 of the Earth's circumference.
3. The distance was approximately 5,000 stadia (an ancient unit of distance).
4. Therefore, the Earth's circumference is approximately 250,000 stadia.

Converting to modern units (the exact length of a stadion is debated), this gives a circumference of roughly **39,000 to 46,000 km**. The actual value is about 40,075 km. Eratosthenes was accurate to within a few percent -- **in the 3rd century BCE, using a stick, a well, and geometry**.

---

## Diophantus of Alexandria (c. 200 -- 284 CE)

**Diophantus** is often called the "father of algebra," though his algebra looks very different from what we learn in school. His major work, **Arithmetica**, contained 130 problems involving equations to be solved for whole-number or rational solutions.

### Diophantine Equations

A **Diophantine equation** is one where only integer (whole number) solutions are sought. For example:

- Find integers x and y such that x^2 + y^2 = z^2 (Pythagorean triples)
- Find integers x and y such that x^2 - 61y^2 = 1 (a Pell equation)

These problems look simple but can be extraordinarily deep. **Fermat's Last Theorem** -- the statement that x^n + y^n = z^n has no positive integer solutions when n > 2 -- is a Diophantine problem. It was proposed in 1637 and not proved until 1995, by Andrew Wiles.

Diophantus introduced abbreviations for unknowns and their powers, moving toward the symbolic algebra we use today. Before him, all mathematical reasoning was expressed in words (rhetorical algebra) or at most with a few abbreviations (syncopated algebra).

> **The tomb riddle:** Almost nothing is known about Diophantus's life, but a famous riddle (possibly fictional) purports to give his age at death: "His boyhood lasted 1/6 of his life; his beard grew after 1/12 more; after 1/7 more he married; 5 years later he had a son; the son lived half as long as the father, and the father died 4 years after the son." Solving this: x/6 + x/12 + x/7 + 5 + x/2 + 4 = x gives x = 84.

---

## Hypatia of Alexandria (c. 360 -- 415 CE)

**Hypatia** was a mathematician, astronomer, and philosopher in Alexandria -- one of the last great scholars of the ancient world. She was the head of the Neoplatonic school in Alexandria and was renowned as a brilliant teacher.

Hypatia is known to have:

- Written commentaries on Diophantus's Arithmetica and Apollonius's Conics
- Edited Ptolemy's astronomical work, the Almagest
- Designed or improved astrolabes and hydrometers (instruments for astronomy and measuring liquid density)

Hypatia was murdered by a Christian mob in 415 CE, in an event that has come to symbolize the end of classical learning in the ancient Mediterranean world. The great Library of Alexandria had already been in decline, and Hypatia's death is often seen as a marker of the transition from the classical to the medieval world.

> **Historical note:** Hypatia is the first female mathematician whose life and work are reasonably well documented. She was almost certainly not the first woman to do mathematics, but the historical record before her is largely silent on women's contributions -- a silence that reflects the biases of the societies that kept the records, not the actual distribution of mathematical talent.

---

## The Legacy of Greek Mathematics

The Greek contribution to mathematics can be summarized in one word: **proof**. Before the Greeks, mathematics was a collection of techniques. After the Greeks, mathematics was a science of necessary truths.

### What the Greeks Gave Us

- **The axiomatic method** -- building complex knowledge from simple, stated assumptions
- **Proof by contradiction** -- one of the most powerful reasoning techniques
- **The concept of mathematical rigor** -- the demand that results be demonstrated, not just observed
- **Pure mathematics** -- the idea that mathematical truth is valuable for its own sake, independent of applications
- **The method of exhaustion** -- the ancestor of calculus
- **Number theory** -- the study of the properties of whole numbers
- **The study of conic sections** -- curves that would become essential to physics

### What the Greeks Did Not Do

Greek mathematics, for all its brilliance, had limitations:

- **No symbolic notation.** Greek proofs were written entirely in words and geometric diagrams. This made algebra difficult and limited the kinds of problems that could be tackled efficiently.
- **Geometric bias.** The Greeks expressed almost everything geometrically, even results that are more naturally algebraic. This sometimes led to cumbersome formulations.
- **Resistance to infinity.** Greek mathematicians were uncomfortable with the concept of infinity and went to great lengths to avoid it (the method of exhaustion is, in part, an avoidance strategy).
- **Limited engagement with negative numbers and zero.** These concepts, which came from Indian mathematics, were foreign to the Greek tradition.

### The Transmission Problem

After the fall of Rome and the decline of the classical world, much of Greek mathematical knowledge was at risk of being lost. The survival of this knowledge -- its preservation and extension by Islamic scholars, its eventual transmission to medieval Europe, and its fusion with Indian mathematical innovations -- is the subject of the next chapter.

---

## Summary

The Greek revolution in mathematics was not primarily about new results (though there were many). It was about a new **way of thinking**:

- Mathematics is not just about getting answers; it is about **understanding why answers are correct**
- Mathematical truths are **universal and eternal** -- they do not depend on measurement, observation, or authority
- Complex knowledge can be built systematically from simple foundations through **logical deduction**
- Mathematical beauty and truth are worth pursuing **for their own sake**

These ideas, born in the eastern Mediterranean between roughly 600 BCE and 300 CE, remain the foundation of all mathematics today. Every theorem you encounter, every proof you read, every logical argument you follow is an heir to the revolution that Thales, Pythagoras, Euclid, and Archimedes began.

In the next chapter, we follow the thread of mathematical knowledge as it passes through the Islamic world, enters medieval Europe, and ignites a new revolution -- one that will give us algebra, coordinate geometry, calculus, and the modern mathematical world.
