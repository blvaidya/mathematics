# Limits, Continuity & Differentiability: the 2-minute toolkit

**The core idea:** these questions are slow because students apply L'Hôpital repeatedly, with heavy algebra at every step. The short route is one of four moves: **replace each function by its first few Taylor terms**, **use e^(lim g(f−1)) for 1^∞ forms**, **read the answer off the leading behaviour** (for limits at infinity), or **find kinks by looking at where an expression changes sign** (for differentiability). Learn which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. 0/0 limits with trig, exponential, log, or inverse trig | Applying L'Hôpital 3 or 4 times | 4–5 min |
| B. 1^∞, 0⁰, ∞⁰ forms | Taking logs, then L'Hôpital | 3–4 min |
| C. Limits at infinity, ∞ − ∞, sequences | Rationalising and dividing step by step | 3–4 min |
| D. Limits with [x], {x}, \|x\|, or sandwich | Not seeing left and right limits | 3 min |
| E. Finding constants so that a limit exists, or a function is continuous | Setting up and solving for the constants | 4 min |
| F. Counting points of non-differentiability | Checking each point from the definition | 3–4 min |
| G. Piecewise functions with continuity and differentiability conditions | Solving several equations | 3–4 min |
| H. Derivative-from-definition limits and functional equations | Not recognising f′(a) | 3 min |

## 2. The fast method for each type

### A. Taylor replacement instead of L'Hôpital

Memorise these expansions near x = 0. You only ever need the first one or two nonzero terms:

| Function | Expansion |
|---|---|
| sin x | x − x³/6 + x⁵/120 |
| cos x | 1 − x²/2 + x⁴/24 |
| tan x | x + x³/3 + 2x⁵/15 |
| eˣ | 1 + x + x²/2 + x³/6 |
| ln(1 + x) | x − x²/2 + x³/3 |
| sin⁻¹x | x + x³/6 |
| tan⁻¹x | x − x³/3 |
| aˣ | 1 + x·ln a + … |
| (1 + x)ⁿ | 1 + nx + n(n−1)x²/2 |

**Procedure (30 seconds):** substitute the expansions, cancel the lowest powers, and read the coefficient of the first surviving power.

**Examples.**

- lim (x − sin x)/x³ = (x³/6)/x³ = **1/6**.
- lim (tan x − sin x)/x³ = (x³/3 + x³/6)/x³ = **1/2**.
- lim (tan x − x)/(x − sin x) = (x³/3)/(x³/6) = **2**.
- lim (sin x − x cos x)/x³: sin x − x cos x = (x − x³/6) − (x − x³/2) = x³/3, so **1/3**.
- lim (sin⁻¹x − tan⁻¹x)/x³ = (1/6 + 1/3) = **1/2**.
- lim (cos x − e^(−x²/2))/x⁴ = (1/24 − 1/8) = **−1/12**.
- lim (eˣ − 1 − x)/x² = **1/2**.
- **Product of cosines:** lim (1 − cos x · cos 2x · cos 3x)/x². Each cos kx ≈ 1 − k²x²/2, so the product ≈ 1 − (1 + 4 + 9)x²/2 = 1 − 7x². The limit is **7**.

**Standard limits for fast use:**

- lim (sin ax)/(bx) = a/b. lim (1 − cos x)/x² = 1/2. lim (aˣ − 1)/x = ln a.
- lim (aˣ − bˣ)/x = ln(a/b). For example, lim (2ˣ − 3ˣ)/x = **ln(2/3)**.
- lim as x → a of (xⁿ − aⁿ)/(x − a) = n·aⁿ⁻¹. For example, (x⁵ − 32)/(x − 2) → **80**.
- **Substitute x = a + h** when x → a, to turn the problem into h → 0. For lim as x → π/2 of (1 − sin x)/(π/2 − x)², put x = π/2 − h: (1 − cos h)/h² → **1/2**.

### B. 1^∞ and other indeterminate powers

**lim f^g = e^(lim g·(f − 1))** when f → 1 and g → ∞.

**Examples.**

- lim as x → 0 of (cos x)^(1/x²): g·(f − 1) = (cos x − 1)/x² → −1/2. So the limit is **e^(−1/2)**.
- lim as x → ∞ of (1 + 3/x)^(2x): g(f − 1) = 2x·3/x = 6. The limit is **e⁶**.
- lim as x → ∞ of ((x + 3)/(x − 1))^x: f − 1 = 4/(x − 1), times x → 4. The limit is **e⁴**.
- lim as x → 0 of ((1 + tan x)/(1 + sin x))^(1/x³): f − 1 = (tan x − sin x)/(1 + sin x) ≈ x³/2, so the limit is **e^(1/2)**.
- **0⁰ and ∞⁰:** take the logarithm. For example, lim as x → 0⁺ of xˣ: x ln x → 0, so the limit is **1**.

### C. Limits at infinity, ∞ − ∞, and sequences

- **Ratio of polynomials:** compare the leading terms. The degrees decide: smaller over larger gives 0, equal degrees give the ratio of leading coefficients.
- **√(x² + ax + b) − x → a/2** as x → +∞. For example, lim x(√(x² + 1) − x) = x·(1/(2x)) = **1/2**.
- **Sign trap at −∞.** √(x²) = |x| = −x for x < 0. So lim as x → −∞ of (√(x² + x) + x) = **−1/2** (the answer flips sign relative to +∞).
- **lim (a₁ⁿ + a₂ⁿ + … + a_kⁿ)^(1/n) = the largest aᵢ.** For example, lim (1ⁿ + 2ⁿ + 3ⁿ)^(1/n) = **3**.
- **Sums as integrals** (also see the Definite Integration notes): lim (n!)^(1/n)/n = exp(∫₀¹ ln x dx) = **1/e**.
- lim x·ln(1 + 1/x) as x → ∞ is **1**. lim n·sin(π/n) as n → ∞ is **π**.

### D. Greatest-integer, fractional part, modulus, sandwich

- For [x], {x}, and |x|, **always compute the left and right limits separately.**
- **lim as x → 0⁺ of x·[1/x] = 1.** Proof: 1/x − 1 < [1/x] ≤ 1/x, so 1 − x < x[1/x] ≤ 1, and by the sandwich theorem the limit is 1.
- **lim as x → 0 of x·{1/x} = 0**, because {1/x} is bounded between 0 and 1.
- **lim x·sin(1/x) = 0** (bounded times zero). But lim sin(1/x) does **not** exist.
- [x] is **right-continuous** at integers, with a jump from the left.

### E. Finding constants so a limit exists

Make the **lowest powers cancel**, then solve for the constants.

**Example 1 (50 seconds).** For what a is lim (a sin x − sin 2x)/x³ finite? Find the limit.

- a(x − x³/6) − (2x − 8x³/6) = (a − 2)x + x³(−a/6 + 4/3).
- Finite requires a = 2. Then the limit is (−2/6 + 8/6) = **1**.

**Example 2 (60 seconds).** Find a, b so that lim (x(1 + a cos x) − b sin x)/x³ = 1.

- x + ax(1 − x²/2) − b(x − x³/6) = (1 + a − b)x + x³(−a/2 + b/6).
- Coefficient of x must vanish: 1 + a − b = 0. Coefficient of x³ equals 1: −a/2 + b/6 = 1.
- Solve: **a = −5/2, b = −3/2**. Check: 1 − 2.5 + 1.5 = 0 ✓, and 1.25 − 0.25 = 1 ✓.

**Continuity constant:** f(x) = (1 − cos 4x)/x² for x ≠ 0, f(0) = k. The limit is 16/2 = 8, so continuity requires **k = 8**.

### F. Counting points of non-differentiability

**Rules (memorise):**

1. **|f(x)| fails to be differentiable exactly at the simple zeros of f** (where f = 0 and f′ ≠ 0). At a zero with f′ = 0, |f| is differentiable (for example, |x²|).
2. **|x − a|·g(x)** is differentiable at a if and only if g(a) = 0.
3. **|x|ⁿ** is differentiable at 0 if n > 1. So x|x| is differentiable at 0, with derivative 0.
4. **f(|x|)** is non-differentiable at 0 if f′(0) ≠ 0. For example, sin|x| is not differentiable at 0, but cos|x| is.
5. **max(f, g) and min(f, g)** can fail at points where f = g and the slopes differ.
6. Differentiable ⇒ continuous. The converse is false (for example |x| at 0).
7. **x² sin(1/x)** with f(0) = 0 is differentiable at 0 (f′(0) = 0), but f′ is not continuous there. x·sin(1/x) is continuous but **not** differentiable at 0.

**Examples.**

- |x² − 3x + 2|: zeros at 1 and 2 are both simple, so **2** points.
- |x| + |x − 1| + |x − 2|: **3** points (the kinks cannot cancel, since all have the same sign).
- |sin x| on (0, 2π): the only zero inside is x = π, so **1** point.
- |cos x| on [0, 2π]: x = π/2 and 3π/2, so **2** points.
- max(sin x, cos x) on [0, 2π]: they cross at π/4 and 5π/4, so **2** points.
- Discontinuities of [x²] on (0, 2): x² takes the integer values 1, 2, 3, so x = 1, √2, √3: **3** points. In general, [g(x)] jumps wherever g crosses an integer.

### G. Piecewise conditions: write one equation per requirement

- **Continuity at the joint:** left value = right value = f(point).
- **Differentiability at the joint:** also left slope = right slope.
- Example (continuity): f(x) = 3 for x ≤ 1, ax + b for 1 < x < 3, 7 for x ≥ 3. Then a + b = 3 and 3a + b = 7, so **a = 2, b = 1**.
- Example (differentiability): f(x) = x² for x ≤ 1, ax + b for x > 1. Then a + b = 1 and a = 2 (slope), so **a = 2, b = −1**.
- **Rolle and Lagrange:** the function must be continuous on [a, b] and differentiable on (a, b). |x| on [−1, 1] violates this. For x³ on [0, 2], f′(c) = 8/2 = 4 gives c = **2/√3**.

### H. Derivative-from-definition limits and functional equations

- f′(a) = lim (f(a + h) − f(a))/h. **Spot it when the numerator is a difference of f at nearby points.**
- **lim as h → 0 of (f(a + 2h) − f(a − 3h))/h = (2 + 3)·f′(a) = 5f′(a).** Each shift contributes its coefficient.
- **lim as x → a of (x²f(a) − a²f(x))/(x − a)** = f(a)·(x² − a²)/(x − a) − a²·(f(x) − f(a))/(x − a) → **2a·f(a) − a²·f′(a)**.
- **f(x + y) = f(x)·f(y)**, f(0) ≠ 0, with f′(0) known: f′(x) = f′(0)·f(x). For example, f(5) = 2 and f′(0) = 3 give f′(5) = **6**.
- **f(x + y) = f(x) + f(y)** means f(x) = cx, and f′(x) = f′(0).

## 3. Ten-second recognition cues

1. Does the limit have sin, tan, cos, eˣ, or ln near 0 with a power of x on the bottom? Use Taylor terms (A).
2. Is the base tending to 1 with an exponent tending to ∞? Use e^(lim g(f − 1)) (B).
3. Does x → ∞ involve a square root minus x? Use a/2, and check the sign for −∞ (C).
4. Is there a sum of nth powers under a 1/n power? Take the largest base (C).
5. Does it contain [ ], { }, or | |? Take left and right limits separately (D).
6. Does it say "find a, b for which the limit exists or equals k"? Make the low powers cancel (E).
7. Does it ask how many points a function is non-differentiable? Find the simple zeros of each modulus (F).
8. Does the numerator look like f(a + something) − f(a − something)? It is a derivative in disguise (H).

## 4. Practice (answers at the end)

1. Evaluate lim (tan x − x)/(x − sin x) as x → 0.
2. Evaluate lim (1 − cos x · cos 2x · cos 3x)/x² as x → 0.
3. Evaluate lim (cos x)^(1/x²) as x → 0.
4. Evaluate lim ((1 + tan x)/(1 + sin x))^(1/x³) as x → 0.
5. Evaluate lim x(√(x² + 1) − x) as x → ∞.
6. Evaluate lim (1ⁿ + 2ⁿ + 3ⁿ)^(1/n) as n → ∞.
7. Find a for which lim (a sin x − sin 2x)/x³ is finite, and the limit.
8. Find the number of points where max(sin x, cos x) is not differentiable on [0, 2π].
9. If f(x + y) = f(x)f(y), f(5) = 2, and f′(0) = 3, find f′(5).
10. Evaluate lim (f(a + 2h) − f(a − 3h))/h as h → 0.
11. Evaluate lim (n!)^(1/n)/n as n → ∞.
12. Find k for continuity if f(x) = (1 − cos 4x)/x² for x ≠ 0 and f(0) = k.
13. Find a and b so that lim (x(1 + a cos x) − b sin x)/x³ = 1.

**Answers:** (1) 2. (2) 7. (3) e^(−1/2). (4) e^(1/2). (5) 1/2. (6) 3. (7) a = 2, limit 1. (8) 2. (9) 6. (10) 5f′(a). (11) 1/e. (12) 8. (13) a = −5/2, b = −3/2.

## 5. Common traps

- **L'Hôpital applies only to 0/0 or ∞/∞**, and only if the limit of the ratio of derivatives exists. It can fail on oscillating functions such as (x² sin(1/x))/sin x.
- **Taylor replacement needs matching order.** If the answer needs x³, keep terms up to x³ in every factor, including products.
- **The 1^∞ formula** needs f → 1. If f → 2, the form is not indeterminate.
- **At −∞, √(x²) = −x.** Rationalising with the wrong sign flips the answer.
- **Standard limits are for x → 0 in radians.** (sin x)/x → 1 only when x is in radians.
- **Left and right limits** must be computed separately for [x], {x}, |x|, and any piecewise function. A limit can exist even when the function is not defined at the point, but the value at the point must equal the limit for continuity.
- **For differentiability, continuity comes first.** If a piecewise function is not continuous at the joint, it is not differentiable there, and there is no need to compare slopes.
- **Kinks can cancel.** In |x| − |x| there is no kink. When several modulus terms share a zero, add the slope jumps before concluding.
