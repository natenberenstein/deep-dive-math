# Computer Science and Cryptography: The Mathematics of the Digital World

Every time you send a message, make a purchase online, or unlock your phone, mathematics is working behind the scenes to make it possible and keep it secure. Computer science is not just about programming -- at its foundation, it is a branch of applied mathematics.

> "Computer science is no more about computers than astronomy is about telescopes."
> -- Edsger Dijkstra

---

## Boolean Algebra and Logic Gates

### The Math Inside Every Computer

At the lowest level, computers operate on **bits** -- values that are either 0 or 1. The mathematics of these binary values is **Boolean algebra**, developed by George Boole in the 1840s, over a century before digital computers existed.

### The Basic Operations

| Operation | Symbol | What It Does | Truth Table |
|-----------|--------|-------------|-------------|
| AND | A AND B | True only if both are true | 0,0->0; 0,1->0; 1,0->0; 1,1->1 |
| OR | A OR B | True if at least one is true | 0,0->0; 0,1->1; 1,0->1; 1,1->1 |
| NOT | NOT A | Flips the value | 0->1; 1->0 |
| XOR | A XOR B | True if exactly one is true | 0,0->0; 0,1->1; 1,0->1; 1,1->0 |

### From Logic to Hardware

These logical operations are implemented physically as **logic gates** -- tiny electronic circuits etched into silicon chips. A modern processor contains billions of these gates.

**Example: Adding two single-bit numbers**

To add two bits A and B, you need:
- **Sum** = A XOR B
- **Carry** = A AND B

This is called a **half adder**. Chain these together, and you get a full adder, which is how your computer performs arithmetic. Every calculation your computer does -- from rendering video to running a spreadsheet -- reduces to combinations of AND, OR, and NOT operations on billions of bits.

### Boolean Algebra Laws

Boolean algebra follows rules analogous to regular algebra:

- **Commutative**: A AND B = B AND A
- **Associative**: (A AND B) AND C = A AND (B AND C)
- **Distributive**: A AND (B OR C) = (A AND B) OR (A AND C)
- **De Morgan's Laws**: NOT(A AND B) = (NOT A) OR (NOT B)

> **Key insight**: The entire digital world -- every app, every website, every AI model -- is built on this simple binary mathematics.

---

## Graph Theory: Networks and Connections

### What Is a Graph?

In mathematics, a **graph** is a collection of **nodes** (points) connected by **edges** (lines). This simple structure models an astonishing variety of real-world systems.

| Real-World System | Nodes | Edges |
|-------------------|-------|-------|
| Social network | People | Friendships |
| Internet | Computers | Connections |
| Road map | Intersections | Roads |
| Airline routes | Airports | Flights |
| Web pages | Pages | Hyperlinks |

### Shortest Path Algorithms

One of the most practical problems in graph theory is finding the shortest path between two nodes.

**Dijkstra's Algorithm** (1959) solves this efficiently:

1. Start at the source node. Assign distance 0 to it, infinity to all others.
2. Visit the unvisited node with the smallest known distance.
3. Update the distances of its neighbors.
4. Repeat until you reach the destination.

**Where you use this daily**:
- Google Maps finding driving directions
- Network routing (how your data packets travel across the internet)
- GPS navigation

### The Traveling Salesman Problem

Given a list of cities and distances between them, what is the shortest route that visits each city exactly once and returns to the start?

This problem is easy to state but extraordinarily hard to solve. For n cities, there are (n-1)!/2 possible routes:

| Cities | Possible Routes |
|--------|----------------|
| 5 | 12 |
| 10 | 181,440 |
| 20 | ~60 quadrillion |
| 50 | More than atoms in the universe |

This is a classic example of a problem where brute-force search becomes impossible, motivating the study of **computational complexity**.

### Social Network Analysis

Graph theory provides tools to analyze social networks:

- **Degree centrality**: How many connections does a node have?
- **Betweenness centrality**: How often does a node lie on the shortest path between others?
- **Clustering coefficient**: How interconnected are a node's neighbors?

These measures help identify influential people, detect communities, and understand information spread.

---

## Combinatorics in Algorithm Analysis

### Counting to Measure Efficiency

When computer scientists analyze algorithms, they need to count how many operations an algorithm requires. This is where combinatorics meets computer science.

**Big-O notation** describes how an algorithm's running time scales with input size n:

| Complexity | Name | Example | 1,000 items |
|-----------|------|---------|-------------|
| O(1) | Constant | Hash table lookup | 1 operation |
| O(log n) | Logarithmic | Binary search | ~10 operations |
| O(n) | Linear | Scanning a list | 1,000 operations |
| O(n log n) | Linearithmic | Merge sort | ~10,000 operations |
| O(n²) | Quadratic | Bubble sort | 1,000,000 operations |
| O(2^n) | Exponential | Brute-force subset search | ~10^301 operations |

### Why This Matters

The difference between O(n log n) and O(n²) sorting is the difference between sorting a billion items in seconds versus taking years. Algorithm analysis using combinatorics is what makes modern software fast enough to be usable.

---

## Complexity Theory: P vs NP

### The Biggest Open Question in Computer Science

Complexity theory classifies problems by how hard they are to solve.

- **P** (Polynomial time): Problems that can be **solved** efficiently (in polynomial time). Example: sorting a list, finding shortest paths.
- **NP** (Nondeterministic Polynomial time): Problems where a proposed solution can be **verified** efficiently. Example: given a proposed route for the traveling salesman, you can quickly check its total distance.

### The P vs NP Question

> Does every problem whose solution can be quickly verified also have a quick solution?

In symbols: **Does P = NP?**

If P = NP, then every problem that is easy to check is also easy to solve. This would mean, among other things, that most modern cryptography could be broken.

Most computer scientists believe P does not equal NP, but nobody has proven it. This is another **Millennium Prize Problem** worth one million dollars.

### NP-Complete Problems

Some NP problems are special: if you could solve any one of them efficiently, you could solve **all** NP problems efficiently. These are called **NP-complete**. Examples include:

- The traveling salesman problem
- Boolean satisfiability (given a logical formula, find values that make it true)
- Graph coloring (color a map so no adjacent regions share a color)
- Subset sum (find a subset of numbers that adds to a target)

---

## Information Theory: Bits and Entropy

### Claude Shannon's Revolution

In 1948, Claude Shannon published "A Mathematical Theory of Communication," founding **information theory**. He showed that information can be measured mathematically.

### Bits

A **bit** is the fundamental unit of information -- the answer to a single yes/no question.

**Example**: If you flip a fair coin, the outcome contains 1 bit of information. If you roll a fair 6-sided die, the outcome contains:

```
log_2(6) = 2.585 bits
```

### Entropy

**Entropy** measures the average information content (or uncertainty) of a random variable:

```
H(X) = -sum over all x of P(x) * log_2(P(x))
```

| Scenario | Entropy | Intuition |
|----------|---------|-----------|
| Fair coin | 1 bit | Maximum uncertainty for two outcomes |
| Biased coin (99% heads) | 0.08 bits | Almost no surprise -- you know the outcome |
| Fair die (6 sides) | 2.585 bits | More uncertainty than a coin |
| English letter (average) | ~4.1 bits | Constrained by language patterns |

### Data Compression

Entropy sets a fundamental limit on data compression. You cannot compress data below its entropy without losing information. This is why:

- **Lossless compression** (ZIP, PNG) reduces file size but preserves all data
- **Lossy compression** (MP3, JPEG) achieves smaller sizes by discarding information humans are unlikely to notice

---

## Number Theory in Cryptography

### Why Prime Numbers Protect Your Data

Number theory -- the study of integers and their properties -- seemed like the purest, most impractical branch of mathematics for centuries. Then came public-key cryptography, and prime numbers became essential to global security.

### The RSA Algorithm: Step by Step (Simplified)

RSA (Rivest-Shamir-Adleman, 1977) is one of the first public-key cryptosystems and is still widely used.

**Key generation**:

1. Choose two large prime numbers, p and q (in practice, each hundreds of digits long)
2. Compute n = p * q (this is your public modulus)
3. Compute phi(n) = (p - 1) * (q - 1)
4. Choose e such that 1 < e < phi(n) and gcd(e, phi(n)) = 1 (commonly e = 65537)
5. Compute d such that e * d = 1 (mod phi(n)) (d is the modular inverse of e)

**Public key**: (n, e) -- you share this with the world

**Private key**: (n, d) -- you keep this secret

**Encryption**: To send message m, compute:

```
c = m^e mod n
```

**Decryption**: To recover m from ciphertext c:

```
m = c^d mod n
```

### Why It Works

The security of RSA rests on a mathematical fact: **multiplying two large primes is easy, but factoring their product is extraordinarily hard**.

| Operation | Difficulty |
|-----------|-----------|
| Multiply two 300-digit primes | Microseconds on a modern computer |
| Factor a 600-digit number into its prime factors | Billions of years with current algorithms |

This **asymmetry** is what makes RSA secure. Anyone can encrypt (using the public key), but only the holder of the private key can decrypt.

### A Tiny Example

Let p = 5, q = 11:

1. n = 55
2. phi(n) = 4 * 10 = 40
3. Choose e = 3 (gcd(3, 40) = 1)
4. d = 27 (because 3 * 27 = 81 = 2 * 40 + 1, so 81 mod 40 = 1)
5. Encrypt m = 7: c = 7^3 mod 55 = 343 mod 55 = 13
6. Decrypt c = 13: m = 13^27 mod 55 = 7

---

## Elliptic Curve Cryptography (Simplified)

### Stronger Security, Smaller Keys

Elliptic Curve Cryptography (ECC) achieves the same security as RSA with much smaller key sizes.

An **elliptic curve** is defined by an equation like:

```
y² = x³ + ax + b
```

The "points" on this curve form a mathematical group. You can define an operation called **point addition** that combines two points to get a third point, all on the curve.

### The Hard Problem

Given a point P and a number n, computing Q = nP (adding P to itself n times) is easy. But given P and Q, finding n is extremely hard. This is the **Elliptic Curve Discrete Logarithm Problem**.

| System | Key Size for Equivalent Security |
|--------|--------------------------------|
| RSA | 3,072 bits |
| ECC | 256 bits |

**Where ECC is used**:
- HTTPS (securing web traffic)
- Bitcoin and Ethereum (digital signatures)
- Signal protocol (encrypted messaging)
- TLS 1.3 (modern internet security)

---

## Hash Functions

### Digital Fingerprints

A **hash function** takes any input and produces a fixed-size output (the "hash" or "digest"). Good cryptographic hash functions have three properties:

1. **Deterministic**: Same input always gives the same output
2. **One-way**: Given the hash, you cannot recover the input
3. **Collision-resistant**: It is infeasible to find two different inputs with the same hash

**Example** (SHA-256):

| Input | SHA-256 Hash |
|-------|-------------|
| "hello" | 2cf24dba5fb0a30e26e83b2ac5b9e29e... |
| "Hello" | 185f8db32271fe25f561a6fc938b2e26... |

Changing a single character completely changes the hash. This is called the **avalanche effect**.

**Applications**:
- Password storage (websites store hashes, not passwords)
- File integrity verification (detecting corrupted downloads)
- Digital signatures (signing the hash of a document)
- Blockchain (linking blocks together)

---

## Error-Correcting Codes

### Mathematics That Fixes Mistakes

When data is transmitted or stored, errors inevitably occur. Error-correcting codes use mathematics to detect and fix these errors.

### Hamming Codes

Richard Hamming developed codes that can detect and correct single-bit errors by adding **parity bits** to data.

**Example**: To send 4 data bits (d1, d2, d3, d4), you add 3 parity bits (p1, p2, p3), creating a 7-bit codeword. The parity bits are calculated so that specific combinations of bits have even parity. If any single bit flips during transmission, the pattern of parity checks reveals which bit was corrupted.

### Reed-Solomon Codes

Used in CDs, DVDs, Blu-rays, QR codes, and deep-space communication. These codes treat data as polynomials over finite fields and can correct multiple errors.

> **Real-world impact**: The Voyager spacecraft, now billions of miles from Earth, uses Reed-Solomon codes to send data back. Despite the enormous distance weakening the signal, the mathematics recovers the original data from the noisy transmission.

---

## Discrete Mathematics in Programming

### Recursion

Recursion is a mathematical concept where a function is defined in terms of itself. The classic example is the **factorial**:

```
n! = n * (n-1)!    with 0! = 1
```

So: 5! = 5 * 4! = 5 * 4 * 3! = 5 * 4 * 3 * 2 * 1 = 120

Recursive algorithms solve problems by breaking them into smaller instances of the same problem. Examples include:

- **Merge sort**: Split the list in half, sort each half, merge
- **Tree traversal**: Process a node, then recursively process its children
- **Fractal generation**: Apply a rule, then apply it again to the result

### Modular Arithmetic

**Modular arithmetic** is arithmetic where numbers "wrap around" after reaching a certain value (the modulus). You already use it daily -- clock arithmetic is modular:

```
14:00 + 3 hours = 17:00
22:00 + 5 hours = 3:00  (mod 24)
```

In computer science, modular arithmetic is used for:

- Hash tables (mapping keys to array indices)
- Cryptography (RSA, Diffie-Hellman)
- Checksums and error detection
- Random number generation
- Circular buffers

---

## Blockchain Mathematics

### How Cryptocurrencies Work

A blockchain is a data structure that chains blocks of data together using cryptographic hash functions. The mathematics involved includes:

**Hash chaining**: Each block contains the hash of the previous block. Changing any block invalidates all subsequent hashes.

```
Block 1: data_1, hash_0 -> hash_1
Block 2: data_2, hash_1 -> hash_2
Block 3: data_3, hash_2 -> hash_3
```

**Proof of Work**: Miners must find a number (nonce) such that the hash of the block starts with a certain number of zeros:

```
hash(block_data + nonce) = 000000...something
```

Because hash functions are unpredictable, the only way to find such a nonce is trial and error. This requires enormous computational effort, which is what makes the blockchain tamper-resistant.

**Digital signatures**: Each transaction is signed using elliptic curve cryptography (specifically, Bitcoin uses the secp256k1 curve). This proves that the owner of the funds authorized the transaction.

### The Mathematical Guarantee

The security of a blockchain rests on:

1. The **one-way property** of hash functions (you cannot reverse-engineer a block)
2. The **difficulty of the discrete logarithm problem** on elliptic curves (you cannot forge signatures)
3. The **computational cost of proof of work** (you cannot rewrite history without more computing power than the entire network)

---

## The Connection to Your Daily Life

Every time you:

| Action | Mathematics Involved |
|--------|---------------------|
| Visit a website (HTTPS) | RSA or ECC key exchange, symmetric encryption, hash functions |
| Send a text message | Error-correcting codes, encryption, compression |
| Use a password | Hash functions, entropy |
| Make a credit card purchase | Public-key cryptography, digital signatures |
| Stream a video | Compression algorithms, error correction, graph routing |
| Use GPS navigation | Graph theory (shortest paths), differential equations |
| Search Google | Graph theory (PageRank), information retrieval, Boolean algebra |
| Use cryptocurrency | Elliptic curves, hash functions, proof of work |

> **The bottom line**: Mathematics is not protecting you in some abstract sense. Specific equations, specific theorems, and specific algorithms are running right now on your devices, keeping your data private, your transactions secure, and your communications intact.

---

## Summary

| Topic | Core Math | Why It Matters |
|-------|-----------|---------------|
| Logic gates | Boolean algebra | Foundation of all digital computation |
| Networks | Graph theory | Internet routing, social networks, navigation |
| Algorithm analysis | Combinatorics | Making software fast enough to use |
| Complexity theory | Discrete math | Understanding the limits of computation |
| Information theory | Probability, logarithms | Data compression, communication limits |
| RSA cryptography | Number theory | Secure communication |
| Elliptic curves | Algebraic geometry | Efficient cryptography |
| Hash functions | Number theory | Data integrity, passwords, blockchain |
| Error correction | Algebra over finite fields | Reliable data storage and transmission |
| Blockchain | Cryptographic primitives | Decentralized trust |

---

*Next: [Economics and Finance](economics-and-finance.md) -- how mathematics drives markets and models economies.*
