# Complex Numbers: the 2-minute toolkit

The idea behind all of this is that complex-number questions get long when you work in x + iy form. They get short when you move to modulus, argument, ω, or geometry.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Large powers, such as (1+i)ⁿ, iⁿ sums, ((1+i√3)/(1−i√3))ⁿ | Multiplying out or expanding binomially | 3–4 min |
| B. Expressions in ω (cube roots of unity) | Expanding and substituting ω = −1/2 + i√3/2 | 3–4 min |
| C. nth roots of unity, Σcos(2πk/n), products Π(1 − ωᵏ) | Not seeing the sum is 0 | 4–5 min |
| D. \|z\| extremes, constraints like \|z + 1/z\| = 2, \|z\| = 1 tricks | Setting z = x + iy and getting a mess | 4–5 min |
| E. Locus and region problems | Converting to Cartesian form and completing squares | 3–4 min |
| F. Counting solutions of equations in z (z² = z̄, …) | Writing z = x + iy | 4 min |
| G. Square roots of a + ib; quadratics with complex roots | Solving two simultaneous equations | 3 min |
| H. Geometry: rotation, equilateral triangle, square | Coordinates and distance formula | 3–4 min |

## 2. The fast method for each type

### A. Powers: reduce to a unit, then use the cycle

Memorise these units. Each one has a short cycle:

| Number | Value | Cycle |
|---|---|---|
| (1+i)² | 2i | (1+i)⁸ = 16 |
| (1−i)² | −2i | (1−i)⁸ = 16 |
| (1+i)/(1−i) | i | period 4 |
| (1+i√3)/2 | e^{iπ/3} | period 6 |
| (√3+i)/2 | e^{iπ/6} | period 12 |
| (1+i√3)/(1−i√3) | ω | period 3 |

**Example 1 (40 seconds).** Evaluate ((1+i√3)/(1−i√3))⁵⁰.

- 1 + i√3 = 2e^{iπ/3} and 1 − i√3 = 2e^{−iπ/3}, so the ratio is e^{2πi/3} = ω.
- 50 mod 3 = 2, so the result is ω² = **−1/2 − i√3/2**.

**Example 2 (40 seconds).** Evaluate ((√3 + i)/2)²⁰²⁵.

- (√3 + i)/2 = e^{iπ/6}, which has period 12.
- 2025 = 12·168 + 9, so the result is e^{i·9π/6} = e^{3πi/2} = **−i**.

**Example 3 (60 seconds).** Evaluate S = i + 2i² + 3i³ + … + 100i¹⁰⁰.

- Group in fours: the m-th group is (4m+1)i − (4m+2) − (4m+3)i + (4m+4) = **2 − 2i**. The m cancels.
- There are 25 groups, so **S = 50 − 50i**.

**Example 4 (30 seconds).** Evaluate 1 + i + i² + … + i²⁰²⁵.

- Each block of four consecutive powers sums to 0. There are 2026 terms, which is 506 full blocks plus two leftover terms, i²⁰²⁴ + i²⁰²⁵ = 1 + i. The answer is **1 + i**.

### B. Cube roots of unity (ω): never substitute the numerical value

Rules: **1 + ω + ω² = 0, ω³ = 1, ω̄ = ω²**. Reduce every exponent mod 3.

- Useful: **1 + ω = −ω², 1 + ω² = −ω, ω + ω² = −1**.
- **ωⁿ + ω²ⁿ = 2 if 3 divides n, otherwise −1.** Likewise 1 + ωⁿ + ω²ⁿ = 3 or 0.
- **(a + bω + cω²)(a + bω² + cω) = a² + b² + c² − ab − bc − ca.**
- **x² + x + 1 has roots ω and ω².** So any polynomial P(ω) is found by reducing the exponents.

**Example 1 (50 seconds).** Evaluate (1 + ω − ω²)⁷ + (1 − ω + ω²)⁷.

- 1 + ω − ω² = (1 + ω) − ω² = −ω² − ω² = −2ω².
- 1 − ω + ω² = (1 + ω²) − ω = −ω − ω = −2ω.
- So the sum is (−2)⁷(ω¹⁴ + ω⁷) = −128(ω² + ω) = **128**.

**Example 2 (30 seconds).** Evaluate (2 − ω)(2 − ω²).

- Since (x − ω)(x − ω²) = x² + x + 1, put x = 2: **7**.

**Example 3 (30 seconds).** Evaluate (1+ω)(1+ω²)(1+ω⁴)(1+ω⁸).

- 1 + ω⁴ = 1 + ω = −ω² and 1 + ω⁸ = 1 + ω² = −ω.
- The product is (−ω²)(−ω)(−ω²)(−ω) = ω⁶ = **1**.

### C. nth roots of unity: the sum is zero

Let ω = e^{2πi/n}. The key facts:

- **1 + ω + ω² + … + ωⁿ⁻¹ = 0.** Taking real parts, **Σcos(2πk/n) = 0** and Σsin(2πk/n) = 0 over a full period.
- **Π from k = 1 to n−1 of (1 − ωᵏ) = n**, because (xⁿ − 1)/(x − 1) = Π(x − ωᵏ) with x = 1.
- **Σ from k = 1 to n−1 of 1/(1 − ωᵏ) = (n − 1)/2**.
- The roots of zⁿ = c form a regular n-gon, and **their sum is 0** (for n ≥ 2).
- The product of the distances from one vertex of a regular n-gon inscribed in a unit circle to all the others is **n**.

**Example 1 (45 seconds).** Evaluate cos(2π/7) + cos(4π/7) + cos(6π/7).

- Σ from k = 1 to 6 of cos(2πk/7) = −1 (the full sum 0 minus the k = 0 term).
- cos(2πk/7) and cos(2π(7−k)/7) are equal, so the six terms pair up: the three required terms add up to half: **−1/2**.

**Example 2 (45 seconds).** Evaluate Σ from k = 1 to 10 of (sin(2πk/11) + i·cos(2πk/11)).

- sin θ + i cos θ = i·(cos θ − i sin θ) = i·e^{−iθ}.
- The sum is i·Σ e^{−2πik/11}, with k from 1 to 10. That inner sum is 0 − 1 = −1.
- So the total is **−i**.

### D. Modulus problems: use the triangle inequality, not x + iy

- |z₁ + z₂| ≤ |z₁| + |z₂|, and |z₁ − z₂| ≥ ||z₁| − |z₂||. The **parallelogram law**: |z₁ + z₂|² + |z₁ − z₂|² = 2(|z₁|² + |z₂|²).
- |z|² = z·z̄. If |z| = 1 then **z̄ = 1/z**, and z + 1/z = 2cos θ.
- If |z| = 1 (z ≠ −1), then **(z − 1)/(z + 1) is purely imaginary**.
- If |z| = 1, then |z − w| = |1 − z̄w| for any w.

**Example 1 (50 seconds).** If |z + 1/z| = 2, find the maximum and minimum of |z|.

- Let r = |z|. Then |r − 1/r| ≤ |z + 1/z| ≤ r + 1/r.
- The maximum r satisfies r − 1/r = 2, so r² − 2r − 1 = 0 and **r = 1 + √2**.
- The minimum satisfies 1/r − r = 2, so **r = √2 − 1**.

**Example 2.** If |z − 6 − 8i| = 4, find the minimum and maximum of |z|.

- The centre is 6 + 8i with |c| = 10, and the radius is 4. So |z| ranges from 10 − 4 = **6** to 10 + 4 = **14**. In general, for |z − c| = r the range of |z − z₀| is |c − z₀| ± r.

### E. Locus

Read the locus from the geometry. Do not convert to x and y.

| Condition | Locus |
|---|---|
| \|z − a\| = r | circle |
| \|z − a\| = \|z − b\| | perpendicular bisector of a and b |
| \|z − a\| + \|z − b\| = k, k > \|a − b\| | ellipse with foci a, b |
| \|\|z − a\| − \|z − b\|\| = k, k < \|a − b\| | hyperbola |
| \|z − a\| = k\|z − b\|, k ≠ 1 | circle (Apollonius) |
| arg((z − a)/(z − b)) = α | arc of a circle through a and b |
| arg((z − a)/(z − b)) = ±π/2 | circle with diameter ab |
| (z − a)/(z − b) is real | the line through a and b |
| (z − a)/(z − b) is purely imaginary | circle with diameter ab |

**Apollonius shortcut (60 seconds).** For |z − 1| = 2|z + 1|:

- Find the two points on the line AB that divide AB in the ratio 2 : 1, internally and externally. Here A = 1 and B = −1. These are the points −1/3 and −3.
- They are the endpoints of a diameter. The centre is **−5/3** and the radius is **4/3**.
- (Direct algebra gives 3x² + 3y² + 10x + 3 = 0, which matches.)

**Example.** The condition |(z − i)/(z + i)| = 1 means |z − i| = |z + i|. That is the perpendicular bisector of i and −i, so it is the **real axis**.

**Minimum |z| in a region.** For |z − 25i| ≤ 15, the minimum |z| is 25 − 15 = **10** and the maximum is **40**.

### F. Counting solutions of equations in z: take the modulus first

The pattern: take modulus on both sides, deduce |z| ∈ {0, 1, …}, then use zz̄ = |z|².

**Example 1 (45 seconds).** How many solutions has z² = z̄?

- Moduli: |z|² = |z|, so |z| = 0 or 1.
- If |z| = 1, multiply by z: z³ = zz̄ = 1, giving the 3 cube roots of unity. Add z = 0.
- That gives **4 solutions**.

**Example 2.** How many solutions has z³ = z̄?

- |z|³ = |z|, so |z| = 0 or 1. For |z| = 1, z⁴ = 1 gives 4 roots. Add z = 0. That gives **5 solutions**.

**Example 3.** How many solutions has z² + |z| = 0?

- z² = −|z|, so z is purely imaginary, z = iy. Then −y² + |y| = 0 gives |y| = 0 or 1. So **3 solutions**: 0, i, −i.

### G. Square roots and quadratics

For √(a + ib) with |z| = √(a² + b²) known:

**√(a + ib) = ±[ √((|z| + a)/2) + i·sgn(b)·√((|z| − a)/2) ]**

- √(3 + 4i): |z| = 5, so √4 + i√1 = **±(2 + i)**. Check: (2 + i)² = 3 + 4i ✓.
- √(8 − 6i): |z| = 10, so √9 − i√1 = **±(3 − i)**. Check: (3 − i)² = 8 − 6i ✓.
- √(−5 + 12i): |z| = 13, so √4 + i√9 = **±(2 + 3i)**.
- With a real-coefficient polynomial, **complex roots come in conjugate pairs**. That is not true for complex coefficients.

### H. Geometry with complex numbers

- **Rotate** z₁ about z₀ by θ anticlockwise: **z = z₀ + e^{iθ}(z₁ − z₀)**. For 90°, multiply by i.
  - Rotating 3 + 4i about 1 + i by 90°: (2 + 3i)·i = −3 + 2i, so z = (1 + i) + (−3 + 2i) = **−2 + 3i**.
- **Equilateral triangle** on z₁, z₂: z₃ = z₁ + e^{±iπ/3}(z₂ − z₁). For z₁ = 0 and z₂ = 4, z₃ = **2 ± 2i√3**.
- **Square** on consecutive vertices z₁, z₂: z₃ = z₂ ± i(z₂ − z₁).
- **Collinear** points: (z₁ − z₂)/(z₃ − z₂) is real. **Perpendicular** sides: it is purely imaginary.
- A triangle with vertices z₁, z₂, z₃ is **equilateral** iff z₁² + z₂² + z₃² = z₁z₂ + z₂z₃ + z₃z₁.

## 3. Ten-second recognition cues

1. Is there a large power? Write it as e^{iθ} and use the period (A).
2. Is there ω, or 1 + ω + ω²? Use the identities and reduce mod 3 (B).
3. Is there a sum over k of cos or sin of a multiple of 2π/n? Use the root-of-unity sum (C).
4. Is there a constraint like |z + 1/z| = k or |z| = 1? Use the triangle inequality or z̄ = 1/z (D).
5. Is the question about a locus or region? Use the geometry table (E).
6. Does the question count solutions? Take the modulus first (F).
7. Is there a square root of a + ib? Use the formula (G).
8. Does the question mention a triangle, square, or rotation? Multiply by e^{iθ} (H).

## 4. Practice (answers at the end)

1. Evaluate ((1+i)/(1−i))⁹⁹.
2. Evaluate (√3 + i)¹².
3. Evaluate 1 + i + i² + … + i²⁰²⁵.
4. Evaluate (2 − ω)(2 − ω²).
5. Evaluate cos(2π/7) + cos(4π/7) + cos(6π/7).
6. If |z + 1/z| = 2, find the maximum |z|.
7. If |z − 6 − 8i| = 4, find the minimum |z|.
8. How many solutions has z³ = z̄?
9. Find √(8 − 6i).
10. Find the third vertex of an equilateral triangle with two vertices 0 and 4.

**Answers:** (1) −i. (2) 4096. (3) 1 + i. (4) 7. (5) −1/2. (6) 1 + √2. (7) 6. (8) 5. (9) ±(3 − i). (10) 2 ± 2i√3.

## 5. Common traps

- arg is defined only modulo 2π. Check the quadrant before you write tan⁻¹(b/a). For example, arg(−1 − i) = −3π/4, not π/4.
- |z|² is z·z̄, not z².
- For z̄ = 1/z you need |z| = 1.
- The conjugate-root theorem works only for real coefficients.
- In the Apollonius case, k = 1 is a line, not a circle.
- When counting solutions, don't forget z = 0. Don't count the same root twice.
- (a + bω + cω²) is not a real number in general, so don't compare it with the real number a² + b² + c² − ab − bc − ca. Use the conjugate product.
