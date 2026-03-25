# Advanced Cryptography

A collection of Python implementations of advanced cryptographic algorithms, covering public-key encryption, primality testing, integer factorization, discrete logarithms, and elliptic curves.

---

## Algorithms Implemented

### 1. ElGamal Decryption
**File:** `ElGamal Decryption.py`

Implements decryption of the ElGamal public-key cryptosystem over a **Galois Field GF(27)** — a finite field of 27 elements represented as a 27×27 multiplication table.

**How it works:**
- The cipher text is a list of character pairs `(y1, y2)`
- Each `y1` is raised to the private key `a = 11` using the GF(27) multiplication table
- The multiplicative inverse of `y1^a` is computed
- The plaintext is recovered as `y2 × (y1^a)^(-1)` in GF(27)

**Key parameters:**
- Generator: `α = C`, Private key: `a = 11`, Public key component: `β = E`
- Character-to-integer and integer-to-character mappings for A–Z (1–26)

---

### 2. Miller-Rabin Primality Testing
**File:** `Miller Rabin Primality Testing.py`

Implements the **Miller-Rabin probabilistic primality test** and computes the largest error probability for a set of odd integers.

**How it works:**
- Decomposes `n - 1` as `2^s × r`
- For each candidate witness `a`, applies modular exponentiation using the **Square-and-Multiply** algorithm
- Reports whether the number is likely prime (True) or composite (False)
- Computes the error probability as the fraction of witnesses that incorrectly classify the number

**Usage:**
- Tests a set of known primes: `{115231, 119341, 118301, 115669, 115921, 121301, 117157, 121153, 117569, 122221}`
- Can be extended to test all odd integers in the range `[115,000 – 125,000]` (commented-out code included)
- Measures and reports execution time

---

### 3. Pollard-Rho Discrete Logarithms
**File:** `Pollard-RHO discrete logarithms.py`

Implements the **Pollard-Rho algorithm for solving the discrete logarithm problem** — computing `x` such that `α^x ≡ β (mod p)`.

**How it works:**
- Generates an RSA-safe prime `p` using Miller-Rabin primality testing
- Partitions group elements into 3 subgroups and applies Floyd's cycle-detection (tortoise-and-hare)
- Uses the **Extended Euclidean Algorithm** to solve the final linear congruence
- Reports the discrete logarithm and execution time

**Key parameters:**
- `α = 2`, `β = 56851`, safe prime generated at 40 bits

---

### 4. Pollard-Rho Factoring
**File:** `Pollard-RHO factoring.py`

Implements two variants of the **Pollard-Rho integer factorization algorithm**:

**Plain Pollard-Rho:**
- Uses Floyd's cycle detection on `f(x) = x² + 1 (mod n)`
- Computes `gcd(|x - y|, n)` at each step to find a non-trivial factor
- Reports the number of iterations taken

**Pollard-Rho with Brent's Accumulator:**
- Batches `k = 10` consecutive values before computing the GCD
- Reduces the number of expensive GCD calls, improving performance

**Workflow:**
1. Generates two RSA-safe primes of 50 bits each using Miller-Rabin
2. Multiplies them to produce a semiprime `n`
3. Runs both factoring algorithms on `n` and compares results and timing

---

### 5. RSA Safe Primes
**File:** `RSA-safe primes.py`

Generates **RSA-safe primes** — primes `p` such that `(p - 1) / 2` is also prime (Sophie Germain primes). These are used in RSA and Diffie-Hellman to resist subgroup attacks.

**How it works:**
- Generates a random `b`-bit prime candidate using Miller-Rabin
- Checks if `2 × candidate + 1` is also prime
- Repeats until both conditions are satisfied

---

### 6. Shanks' Baby-Step Giant-Step on RSA Safe Prime
**File:** `Shanks_RSASafePrime.py`

Implements the **Baby-Step Giant-Step (BSGS) algorithm** (Shanks' algorithm) to solve the discrete logarithm problem `α^x ≡ β (mod p)` on an RSA-safe prime modulus.

**How it works:**
- Precomputes a table of "baby steps": `α^j (mod p)` for `j = 0, 1, ..., m-1` where `m = ⌈√p⌉`
- Computes "giant steps": `β × (α^(-m))^i (mod p)` and checks for a table match
- Recovers `x = i × m + j` when a collision is found

---

### 7. Elliptic Curve — Number of Points and Order
**File:** `elliptic_curve_no_of_points_order.py`

Counts the **number of points on an elliptic curve** over a finite field and computes the **order of each point** (i.e., the smallest `k` such that `k × P = ∞`).

**Curve:** `E: y² = x³ + x + 28 (mod 71)`

**How it works:**
- Iterates over all `x ∈ GF(71)`, computes `x³ + x + 28 (mod 71)`
- Checks if the result is a quadratic residue using Euler's criterion
- Collects all valid `(x, y)` points on the curve (including the point at infinity)
- For each point, iterates point doubling and addition to determine its order

---

## Project Structure

```
Advanced-Cryptography/
│
├── ElGamal Decryption.py                  # ElGamal decryption over GF(27)
├── Miller Rabin Primality Testing.py      # Miller-Rabin probabilistic primality test
├── Pollard-RHO discrete logarithms.py     # Pollard-Rho discrete log solver
├── Pollard-RHO factoring.py               # Pollard-Rho factoring (plain + Brent)
├── RSA-safe primes.py                     # RSA safe prime generation
├── Shanks_RSASafePrime.py                 # Baby-step giant-step on RSA safe prime
└── elliptic_curve_no_of_points_order.py   # Elliptic curve point counting and order
```

---

## Key Concepts

- **Galois Field (GF)** — A finite field used in algebraic cryptography
- **ElGamal Encryption** — Public-key system based on the hardness of the discrete logarithm
- **Miller-Rabin Test** — A probabilistic algorithm to determine if a number is prime
- **Pollard-Rho** — A randomized algorithm for factoring integers and solving discrete logs in subexponential time
- **RSA-Safe Primes** — Primes of the form `2q + 1` where `q` is also prime, used to harden RSA and DH
- **Baby-Step Giant-Step** — A meet-in-the-middle algorithm for discrete logarithms with `O(√n)` complexity
- **Elliptic Curves** — Algebraic structures over finite fields used as the basis for ECC cryptography
- **Square-and-Multiply** — An efficient modular exponentiation algorithm used throughout

---

## References

- Stinson, D. R. — *Cryptography: Theory and Practice*
- Menezes, van Oorschot, Vanstone — *Handbook of Applied Cryptography* ([free online](https://cacr.uwaterloo.ca/hac/))
- [Miller-Rabin primality test (Wikipedia)](https://en.wikipedia.org/wiki/Miller%E2%80%93Rabin_primality_test)
- [Pollard's rho algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Pollard%27s_rho_algorithm)
- [Elliptic curve cryptography (Wikipedia)](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography)

---

## Author

**Maitri Vaghela**  
[GitHub Profile](https://github.com/MaitriVaghela)
