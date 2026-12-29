# Sets, Relations & Functions: the 2-minute toolkit

**The core idea:** these questions get long when students list elements or test every pair. The short route is one of four moves: **use a counting formula** (power set, relations, functions, inclusion–exclusion), **test with one counter-example** (a property of a relation fails if a single pair breaks it), **substitute a smart value or swap the variable** (functional equations), or **use a structural fact** (a one-one function between equal finite sets is also onto, a bijection has an inverse, an LCM gives a period). Learn which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Counting with sets: Venn problems, subsets, pairs of subsets | Drawing diagrams and listing | 3 min |
| B. Relations: testing properties, counting relations, smallest equivalence relation | Checking all pairs | 3–4 min |
| C. Counting functions: one-one, onto, constrained | Listing the functions | 3–4 min |
| D. Domain and range | Solving several inequalities at once | 3–4 min |
| E. Functional equations | Not knowing which substitution to try | 3–4 min |
| F. Composition, inverse, self-inverse functions, repeated composition | Computing f(f(x)) several times | 3–4 min |
| G. Periodicity and parity | Testing the definition by hand | 3 min |

## 2. The fast method for each type

### A. Counting with sets

- **Inclusion–exclusion:** n(A ∪ B) = n(A) + n(B) − n(A ∩ B). For three sets: n(A ∪ B ∪ C) = Σn(A) − Σn(A ∩ B) + n(A ∩ B ∩ C).
  - 100 students, 60 like maths, 50 like physics, 30 like both: neither = 100 − (60 + 50 − 30) = **20**.
- **Exactly one or two sets:** exactly one = Σn(A) − 2Σn(A ∩ B) + 3n(A ∩ B ∩ C). Exactly two = Σn(A ∩ B) − 3n(A ∩ B ∩ C).
- **Smallest and largest overlap:** with n(A) = 60 and n(B) = 50 in a universe of 100, the intersection is at least 60 + 50 − 100 = **10** and at most min(60, 50) = **50**.
- **Symmetric difference:** n(A Δ B) = n(A) + n(B) − 2n(A ∩ B). For n(A) = 5, n(B) = 7, n(A ∩ B) = 2: **8**.
- **Subsets of an n-element set:** 2ⁿ in total, **C(n, k)** of size k, **2ⁿ⁻¹** containing a given element, and 2ⁿ⁻¹ with an even number of elements. The power set of a 2-element set has 4 elements, and its power set has **16**.
- **Pairs of subsets (the 3ⁿ rule).** For each element of S there are three choices: in neither, in B only, or in both. So the number of ordered pairs with **A ⊆ B ⊆ S** is **3ⁿ**. The same count holds for A ∩ B = ∅ or for A ∪ B = S. For |S| = 4: **81**.
- **Cartesian product:** n(A × B) = n(A)·n(B). The number of relations from A to B is **2^(mn)**.

### B. Relations

**The three properties, and the quickest way to test each:**

| Property | Definition | Quick test |
|---|---|---|
| Reflexive | (a, a) is in R for every a | try a typical element, a = 0 or a negative |
| Symmetric | (a, b) in R gives (b, a) in R | does the rule treat a and b the same way? |
| Transitive | (a, b) and (b, c) give (a, c) | look for a counter-example with a chain a, b, c |
| Antisymmetric | (a, b) and (b, a) give a = b | check equal-looking pairs |

An **equivalence relation** is reflexive, symmetric, and transitive. It splits the set into **disjoint equivalence classes**.

**Standard classifications (memorise):**

- aRb iff a − b is divisible by n on ℤ: **equivalence relation** with n classes.
- aRb iff |a − b| ≤ 1: reflexive and symmetric, **not transitive** (1 R 2 and 2 R 3, but not 1 R 3).
- aRb iff ab ≥ 0 on ℝ: reflexive and symmetric, **not transitive** (−1 R 0 and 0 R 1, but −1·1 < 0).
- aRb iff a divides b on ℕ: reflexive, antisymmetric, transitive (a partial order).
- aRb iff a < b: transitive only (also antisymmetric and asymmetric vacuously).

**Counting relations on an n-element set:**

| Type | Count | n = 2 | n = 3 |
|---|---|---|---|
| All relations | 2^(n²) | 16 | 512 |
| Reflexive | 2^(n² − n) | 4 | 64 |
| Symmetric | 2^(n(n+1)/2) | 8 | 64 |
| Reflexive and symmetric | 2^(n(n−1)/2) | 2 | 8 |
| Antisymmetric | 2ⁿ·3^(n(n−1)/2) | 12 | 216 |
| Asymmetric | 3^(n(n−1)/2) | 3 | 27 |
| Equivalence relations | Bell numbers 1, 2, 5, 15, 52 | 2 | 5 |

**Smallest relation with a property:**

- **Smallest equivalence relation containing {(1, 2), (2, 3)} on {1, 2, 3}:** the elements 1, 2, 3 all end up in one class, so the relation is the full 3 × 3 set of **9** pairs. That means 7 pairs have to be added.
- **Make {(1, 2)} on {1, 2, 3} reflexive and symmetric:** add (1, 1), (2, 2), (3, 3), and (2, 1): **4** pairs, giving 5 pairs in total (this is already an equivalence relation).

### C. Counting functions

For f: A → B with |A| = m and |B| = n:

| Type | Count |
|---|---|
| All functions | nᵐ |
| One-one | P(n, m) = n!/(n − m)! (needs n ≥ m) |
| Onto | Σ (−1)ᵏ·C(n, k)·(n − k)ᵐ |
| Bijective (m = n) | n! |

- **Onto formulas:** m → 2 gives **2ᵐ − 2**. m → 3 gives **3ᵐ − 3·2ᵐ + 3**. So 4 → 2 gives **14**, 4 → 3 gives 81 − 48 + 3 = **36**, and 5 → 3 gives **150**.
- **One-one:** 3 → 5 gives P(5, 3) = **60**.
- **Increasing functions.** The number of strictly increasing f: {1, 2, 3} → {1, …, n} is C(n, 3); non-decreasing is C(n + 2, 3). For n = 5 that is **10** strictly increasing, and **35** non-decreasing.
- **Not onto:** the number of functions {1, …, n} → {1, …, n} that are not onto is nⁿ − n!. For n = 3: **21**.
- **Involutions** (f(f(x)) = x) on 3 elements: the identity and 3 swaps give **4**.
- **Idempotent functions** (f(f(x)) = f(x)) on 3 elements: choose the set S of fixed points of size k, and map the other elements into S. That gives Σ C(3, k)·k^(3−k) = 3 + 6 + 1 = **10**.
- **For finite sets of equal size**, one-one is the same as onto.
- **For real functions:**
  - A strictly monotonic function is one-one. A continuous one-one function is strictly monotonic.
  - Onto means the range equals the codomain.
  - x³ on ℝ is a bijection. eˣ: ℝ → ℝ is one-one but not onto (its range is (0, ∞)).
  - A polynomial of **even degree** is not one-one and not onto ℝ. An odd-degree polynomial is onto ℝ.
  - f(x) = x/(1 + x²) on ℝ is **neither**: f(2) = f(1/2) = 2/5, and the range is [−1/2, 1/2].
  - |x| on ℝ is neither.

### D. Domain and range

**Domain rules:**

- √f needs f ≥ 0. log f needs f > 0. 1/f needs f ≠ 0. sin⁻¹f and cos⁻¹f need |f| ≤ 1. [x] and the trig functions have their own gaps (tan x, for example).
- For f(g(x)), x must be in the domain of g and g(x) must be in the domain of f.
- √(x² − 3x + 2) has domain **(−∞, 1] ∪ [2, ∞)**. sin⁻¹(2x − 1) has domain **[0, 1]**.

**Range methods:**

1. **Discriminant method** for rational functions (put y = f(x) and require a real x). For x/(1 + x²) the range is **[−1/2, 1/2]**.
2. **Bounds on the inner expression.** For 1/(1 − 2 cos x): 1 − 2 cos x ranges over [−1, 3] but cannot be 0. So t = 1 − 2 cos x is in [−1, 0) ∪ (0, 3], and 1/t is in **(−∞, −1] ∪ [1/3, ∞)**.
3. **Monotonic function:** the range is between the endpoint values.
4. **Piecewise absolute values:** |x − 1| + |x − 2| has range **[1, ∞)**.
5. sin x + cos x has range [−√2, √2].

### E. Functional equations

**Standard solutions (for continuous functions):**

| Equation | Solution |
|---|---|
| f(x + y) = f(x) + f(y) | f(x) = kx |
| f(x + y) = f(x)·f(y) | f(x) = aˣ |
| f(xy) = f(x) + f(y) | f(x) = k ln x |
| f(xy) = f(x)·f(y) | f(x) = xⁿ |

- f(x + y) = f(x) + f(y) with f(1) = 2: f(k) = 2k, so Σ f(k) for k = 1 to n is **n(n + 1)**.
- f(xy) = f(x)f(y) with f(2) = 4 (polynomial or continuous): f(x) = x², so f(3) = **9**.

**Substitution method:**

- **Swap x and 1/x.** f(x) + 2f(1/x) = 3x. Replacing x by 1/x gives f(1/x) + 2f(x) = 3/x. Eliminate f(1/x): **f(x) = 2/x − x**. Check: f(x) + 2f(1/x) = 2/x − x + 4x − 2/x = 3x ✓. So f(2) = **−1**.
- **Even and odd parts:** f(x) = [f(x) + f(−x)]/2 + [f(x) − f(−x)]/2. If an equation involves f(x) and f(−x), solve the pair.
- **Pairing identity.** For f(x) = 4ˣ/(4ˣ + 2): f(x) + f(1 − x) = 1, because f(1 − x) = 2/(2 + 4ˣ). So Σ from k = 1 to 39 of f(k/40) = 19 pairs + f(1/2) = 19 + 1/2 = 39/2, and **Σ f(k/40) − f(1/2) = 19**.
- **Plug in simple values:** x = 0, x = 1, x = y, or y = 1/x often reveals f(0), f(1), or the symmetry.

### F. Composition and inverse

- **(f ∘ g)(x) = f(g(x)).** Composition is associative but **not commutative**. For f(x) = 2x + 1 and g(x) = x²: f ∘ g = 2x² + 1 and g ∘ f = 4x² + 4x + 1.
- **If f ∘ g is one-one then g is one-one. If f ∘ g is onto then f is onto.**
- **Inverse exists if and only if f is a bijection.** **(f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹** (note the order).
- **Finding f⁻¹:** put y = f(x), solve for x, then swap the names. For f(x) = (2x + 3)/(x − 1): x = (y + 3)/(y − 2), so **f⁻¹(x) = (x + 3)/(x − 2)**.
- **The graphs of f and f⁻¹ are mirror images in y = x.** If f is increasing, any solution of f(x) = f⁻¹(x) also satisfies f(x) = x.
- **Self-inverse (Möbius) functions:** f(x) = (ax + b)/(cx + d) is its own inverse if and only if **a + d = 0**. For f(x) = (3x − 2)/(x − 3): a = 3, d = −3. Check: f(0) = 2/3, and f(2/3) = (2 − 2)/(2/3 − 3) = 0 ✓.
- **Repeated composition:** compute f(f(x)) and f(f(f(x))) and look for a cycle.
  - f(x) = 1/(1 − x): f(f(x)) = (x − 1)/x, and f(f(f(x))) = **x**. So f has period 3 under composition, and f²⁰²⁵(x) = x (since 2025 = 3·675).

### G. Periodicity and parity

**Period rules:**

- sin(ax + b) and cos(ax + b) have period **2π/|a|**. tan has π/|a|. sin²x, cos²x, |sin x|, |cos x|, and tan x have period π.
- **Sum of periodic functions:** the period is the LCM of the individual periods. For fractions, **lcm(p/q, r/s) = lcm(p, r)/gcd(q, s)**.
  - sin x + cos(x/2): periods 2π and 4π, LCM = **4π**.
  - sin(2πx) + cos(3πx): periods 1 and 2/3, LCM = lcm(1, 2)/gcd(1, 3) = **2**.
- **f(x + a) = −f(x)** means the period is 2a. **f(x + a) = 1/f(x)** also gives 2a.
- {x} = x − [x] has period 1. [x] is not periodic.
- **The LCM is a period, but not always the smallest.** |sin x| + |cos x| has period **π/2**, not π.
- **If the ratio of the periods is irrational** (for example sin x + sin √2·x), the sum is **not periodic**.
- **Transformed argument:** if f has period T, then f(ax + b) has period T/|a|.

**Parity rules:**

- f(x) + f(−x) is even. f(x) − f(−x) is odd.
- even × even = even, odd × odd = even, even × odd = odd. Odd functions satisfy f(0) = 0 if 0 is in the domain.
- eˣ + e⁻ˣ is even. log(x + √(1 + x²)) is odd. sin x/x is even.

## 3. Ten-second recognition cues

1. Does the question give the number of students in two or three groups? Use inclusion–exclusion (A).
2. Does it ask for pairs of subsets (A, B) with a condition? Use the 3ⁿ rule (A).
3. Does it ask which property a relation has? Find one counter-example for each property (B).
4. Does it ask for "the number of relations" of a given type? Use the count table (B).
5. Does it say "number of onto functions"? Use inclusion–exclusion (C).
6. Does it ask for the range of a rational or trig-fraction function? Use the discriminant or bounds (D).
7. Does a functional equation involve f(x) and f(1/x) or f(−x)? Swap and solve the pair (E).
8. Is there f(f(x))? Look for a cycle, or check a + d = 0 (F).
9. Is it a sum of trig functions? LCM of periods (G).

## 4. Practice (answers at the end)

1. In a class of 100 students, 60 like maths, 50 like physics, and 30 like both. How many like neither?
2. Count the ordered pairs (A, B) with A ⊆ B ⊆ S for a 4-element set S.
3. On a 3-element set, how many relations are reflexive, symmetric, and antisymmetric?
4. How many pairs are in the smallest equivalence relation on {1, 2, 3} containing {(1, 2), (2, 3)}?
5. Is aRb iff ab ≥ 0 on ℝ transitive?
6. How many onto functions are there from a 4-element set to a 3-element set?
7. How many strictly increasing functions are there from {1, 2, 3} to {1, 2, 3, 4, 5}?
8. Find the range of 1/(1 − 2 cos x).
9. If f(x) + 2f(1/x) = 3x, find f(2).
10. If f(x) = 1/(1 − x), find f²⁰²⁵(x).
11. If f(x) = 4ˣ/(4ˣ + 2), find Σ from k = 1 to 39 of f(k/40) − f(1/2).
12. Find the period of sin(2πx) + cos(3πx).
13. Find the domain of √(x² − 3x + 2).
14. Is f(x) = (3x − 2)/(x − 3) self-inverse?
15. How many idempotent functions (f ∘ f = f) are there on a 3-element set?

**Answers:** (1) 20. (2) 81. (3) 64, 64, 216. (4) 9. (5) No (−1 R 0 and 0 R 1, but not −1 R 1). (6) 36. (7) 10. (8) (−∞, −1] ∪ [1/3, ∞). (9) −1. (10) x. (11) 19. (12) 2. (13) (−∞, 1] ∪ [2, ∞). (14) Yes (a + d = 0). (15) 10.

## 5. Common traps

- **Relations are sets of pairs, functions are special relations.** A relation from A to B can pair an element with several elements. A function cannot.
- **A symmetric relation need not be reflexive.** (a, b) and (b, a) can both be present with no (a, a). The empty relation is symmetric and transitive but not reflexive (unless the set is empty).
- **Transitivity fails with a single chain.** To disprove it, find one chain a R b, b R c with a not related to c.
- **Antisymmetric is not the opposite of symmetric.** A relation can be both (for example the identity) or neither.
- **Onto depends on the codomain.** The same formula can be onto ℝ⁺ but not onto ℝ. Always check the stated codomain.
- **Domain of a composite** f(g(x)) is not just the domain of g. Restrict x so that g(x) lies in the domain of f.
- **Inverse of a composition reverses the order.** (f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹.
- **LCM of periods is a period but not necessarily the smallest.** For a "fundamental period" question, test the half-period.
- **For functional equations, check the answer** by substituting back into the original equation.
- **Equivalence classes partition the set.** Every element belongs to exactly one class. A counting question about "number of equivalence relations" is a Bell-number question (a partition count).
