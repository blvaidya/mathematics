# Trigonometry & Inverse Trigonometry: the 2-minute toolkit

**The core idea:** these questions get long when students expand compound angles term by term, or convert everything to sin and cos. The short route is one of four moves: **recognise a standard product or triple-angle pattern** (sin x·sin(60° − x)·sin(60° + x) and the like), **telescope a sum** by multiplying by 2 sin(d/2) or using cot x − cot 2x = cosec 2x, **pair complementary angles** (θ and 90° − θ), or **use the right-triangle picture for inverse trig** instead of formulas. Learn which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Exact values and products of sines and cosines of special angles | Expanding with compound-angle formulas | 4 min |
| B. Sums of sines and cosines of angles in AP, and telescoping series | Adding term by term | 4 min |
| C. Trig equations and counting solutions in an interval | Converting and solving case by case | 3–4 min |
| D. Maximum and minimum values | Differentiating or guessing | 3 min |
| E. Inverse trig: simplification, principal values, sums | Not knowing the range restrictions | 3–4 min |
| F. Inverse trig equations and ranges | Taking trig of both sides and checking | 4 min |
| G. Conditional identities (A + B + C = π) | Expanding all terms | 3 min |

## 2. The fast method for each type

### A. Exact values and standard products

**Values to memorise:**

| Angle | sin | cos | tan |
|---|---|---|---|
| 15° | (√6 − √2)/4 | (√6 + √2)/4 | 2 − √3 |
| 18° | (√5 − 1)/4 | — | — |
| 36° | — | (√5 + 1)/4 | — |
| 75° | (√6 + √2)/4 | (√6 − √2)/4 | 2 + √3 |
| 22.5° | — | — | √2 − 1 |

Also cos 72° = sin 18° = (√5 − 1)/4.

**The three product identities (they appear often):**

- **sin x · sin(60° − x) · sin(60° + x) = sin 3x / 4**
- **cos x · cos(60° − x) · cos(60° + x) = cos 3x / 4**
- **tan x · tan(60° − x) · tan(60° + x) = tan 3x**

**Examples (about 30 seconds each).**

- sin 20° · sin 40° · sin 80°: take x = 20°, so the product is sin 60°/4 = **√3/8**.
- cos 20° · cos 40° · cos 80° = cos 60°/4 = **1/8**.
- tan 20° · tan 40° · tan 80° = tan 60° = **√3**.
- sin 10° · sin 30° · sin 50° · sin 70°: the factor sin 30° = 1/2, and sin 10° sin 50° sin 70° = sin 30°/4 = 1/8. The product is **1/16**.
- **Doubling product:** cos θ·cos 2θ·cos 4θ… cos(2ⁿ⁻¹θ) = sin(2ⁿθ)/(2ⁿ sin θ). So cos(π/7)·cos(2π/7)·cos(4π/7) = sin(8π/7)/(8 sin(π/7)) = **−1/8**, and cos(π/9)·cos(2π/9)·cos(4π/9) = **1/8**.
- **Triple angle:** sin 3x = 3 sin x − 4 sin³x. cos 3x = 4 cos³x − 3 cos x.
- **Product of sum and difference:** sin(A + B)·sin(A − B) = sin²A − sin²B. cos(A + B)·cos(A − B) = cos²A − sin²B.
- **Reciprocal sums:** tan x + cot x = 2/sin 2x. cot x − tan x = 2 cot 2x. (sin θ + cos θ)² = 1 + sin 2θ.
- **Powers:** sin⁴θ + cos⁴θ = 1 − ½ sin²2θ. sin⁶θ + cos⁶θ = 1 − ¾ sin²2θ.

### B. Sums of sines and cosines, and telescoping

- **Angles in AP:** Σ from k = 0 to n−1 of sin(a + kd) = [sin(nd/2)/sin(d/2)]·sin(a + (n−1)d/2). The same formula with cos in the last factor gives the cosine sum.
- **Telescoping by 2 sin(d/2).** Multiply the sum by 2 sin(d/2) so each product turns into a difference.
  - **Example (60 seconds).** S = cos(π/7) + cos(3π/7) + cos(5π/7). Then 2 sin(π/7)·S = sin(2π/7) + [sin(4π/7) − sin(2π/7)] + [sin(6π/7) − sin(4π/7)] = sin(6π/7) = sin(π/7). So **S = 1/2**.
  - cos(2π/7) + cos(4π/7) + cos(6π/7) = **−1/2** (the sum over k = 1 to 6 is −1, and the terms pair up).
- **Pairing complementary angles** (θ and 90° − θ):
  - sin²1° + sin²2° + … + sin²89°: each pair sin²θ + sin²(90° − θ) = 1. There are 44 pairs and the middle term sin²45° = 1/2. The sum is **44.5 = 89/2**.
  - tan 1°·tan 2°·…·tan 89° = **1** (because tan θ·tan(90° − θ) = 1).
- **Telescoping with cotangent:** cot x − cot 2x = cosec 2x. So Σ from k = 1 to n of 1/sin(2ᵏx) = cot x − cot(2ⁿx).

### C. Trig equations and counting solutions

**General solutions:**

| Equation | Solution |
|---|---|
| sin θ = sin α | θ = nπ + (−1)ⁿα |
| cos θ = cos α | θ = 2nπ ± α |
| tan θ = tan α | θ = nπ + α |
| sin²θ = sin²α (or cos², tan²) | θ = nπ ± α |

**Method:** bring everything to one side, then factor with sum-to-product. **Do not divide by a trig factor**, because it loses solutions.

**Examples.**

- sin x + sin 2x + sin 3x = 0: group sin x + sin 3x = 2 sin 2x cos x, so sin 2x(2 cos x + 1) = 0. Then sin 2x = 0 gives x = nπ/2 and cos x = −1/2 gives x = 2nπ ± 2π/3. In [0, 2π) the solutions are 0, π/2, π, 3π/2 and 2π/3, 4π/3, a total of **6**.
- sin 3x = sin x: sin 3x − sin x = 2 cos 2x sin x = 0. In [0, π]: sin x = 0 gives 0 and π, and cos 2x = 0 gives π/4 and 3π/4. A total of **4**.
- cos 2x = cos x: 2x = 2nπ ± x, so x = 2nπ or x = 2nπ/3. In [0, 2π]: 0, 2π/3, 4π/3, 2π gives **4** (including both endpoints).
- 2 sin²x − 3 sin x + 1 = 0: sin x = 1 or 1/2, so x = π/2, π/6, 5π/6, a total of **3**.
- sin x + cos x = 1: sin(x + π/4) = 1/√2, so x = 0 or π/2 (plus multiples of 2π).
- |cos x| = sin x in [0, 2π]: x = π/4 and 3π/4, a total of **2**.
- **a sin x + b cos x = c** has a solution if and only if |c| ≤ √(a² + b²).
- **Counting trick:** always state whether the endpoints of the interval are included, and check each family of solutions against the interval.

### D. Maximum and minimum values

- **a sin θ + b cos θ** ranges over [−√(a² + b²), √(a² + b²)].
  - Max of 3 cos x + 5 sin(x − π/6): expand 5 sin(x − π/6) = (5√3/2) sin x − (5/2) cos x. The total is (5√3/2) sin x + (1/2) cos x, with amplitude √(75/4 + 1/4) = **√19**.
- **sec²θ + cosec²θ = 1/(sin²θ cos²θ) = 4/sin²2θ ≥ 4.** So the minimum is **4**. Likewise tan²θ + cot²θ ≥ **2**.
- **If sin θ + cosec θ = 2**, then sin θ = 1 (since sin θ + 1/sin θ ≥ 2 for positive values, with equality at 1). Then sinⁿθ + cosecⁿθ = **2** for every n.
- **Powers of sin and cos:** use sin²θ + cos²θ = 1 and AM–GM or the double angle.

### E. Inverse trig: ranges and simplification

**Principal ranges (memorise):**

| Function | Range |
|---|---|
| sin⁻¹x | [−π/2, π/2] |
| cos⁻¹x | [0, π] |
| tan⁻¹x | (−π/2, π/2) |
| cot⁻¹x | (0, π) |
| sec⁻¹x | [0, π] excluding π/2 |
| cosec⁻¹x | [−π/2, π/2] excluding 0 |

**Identities:**

- sin⁻¹x + cos⁻¹x = π/2 and tan⁻¹x + cot⁻¹x = π/2.
- sin⁻¹(−x) = −sin⁻¹x. **cos⁻¹(−x) = π − cos⁻¹x.**
- tan⁻¹x + tan⁻¹(1/x) = π/2 if x > 0 and −π/2 if x < 0.
- **tan⁻¹x + tan⁻¹y = tan⁻¹((x + y)/(1 − xy))** if xy < 1. If xy > 1 and x, y > 0, add π. If xy > 1 and x, y < 0, subtract π.
- 2 tan⁻¹x = sin⁻¹(2x/(1 + x²)) for |x| ≤ 1, and = cos⁻¹((1 − x²)/(1 + x²)) for x ≥ 0.

**Examples.**

- tan⁻¹(1/2) + tan⁻¹(1/3) = tan⁻¹(1) = **π/4**.
- tan⁻¹2 + tan⁻¹3: xy = 6 > 1, so π + tan⁻¹(5/(1 − 6)) = π − π/4 = **3π/4**.

**sin⁻¹(sin x) = x only when x lies in [−π/2, π/2].** Otherwise reduce first:

- sin⁻¹(sin(2π/3)) = sin⁻¹(sin(π/3)) = **π/3**.
- sin⁻¹(sin 3) = sin⁻¹(sin(π − 3)) = **π − 3**.
- cos⁻¹(cos(7π/6)) = cos⁻¹(−√3/2) = **5π/6**.
- tan⁻¹(tan(3π/4)) = **−π/4**.

**The right-triangle picture** for trig of an inverse trig. Draw a triangle with the given ratio and read off the other sides.

- sin(2 sin⁻¹(3/5)) = 2·(3/5)·(4/5) = **24/25**.
- tan(sin⁻¹(3/5) + tan⁻¹(1/2)): tan(sin⁻¹(3/5)) = 3/4, so (3/4 + 1/2)/(1 − 3/8) = (5/4)/(5/8) = **2**.
- cos(sin⁻¹x) = √(1 − x²). sin(tan⁻¹x) = x/√(1 + x²). cos(tan⁻¹x) = 1/√(1 + x²).

**Telescoping inverse-trig sums:** tan⁻¹a − tan⁻¹b = tan⁻¹((a − b)/(1 + ab)).

- tan⁻¹(1/(1 + k(k + 1))) = tan⁻¹(k + 1) − tan⁻¹k. The infinite sum is π/2 − π/4 = **π/4**.
- tan⁻¹(2k/(2 + k² + k⁴)) = tan⁻¹(k² + k + 1) − tan⁻¹(k² − k + 1). So the sum from 1 to n is **tan⁻¹(n² + n + 1) − π/4**, and the infinite sum is π/2 − π/4 = **π/4**. (Check n = 1: tan(tan⁻¹3 − π/4) = 2/4 = 1/2, and the term is tan⁻¹(2/4) ✓.)

### F. Inverse trig equations and ranges

- **Domain first.** sin⁻¹ and cos⁻¹ need |argument| ≤ 1.
- **Equation example.** sin⁻¹x + sin⁻¹(1 − x) = cos⁻¹x: the solutions are **x = 0 and x = 1/2**. Check: x = 0 gives 0 + π/2 = π/2 = cos⁻¹0 ✓. x = 1/2 gives π/6 + π/6 = π/3 = cos⁻¹(1/2) ✓.
- **Range of an expression with a constraint a + b = π/2.** For (sin⁻¹x)³ + (cos⁻¹x)³, let a = sin⁻¹x in [−π/2, π/2] and b = π/2 − a.
  - a³ + b³ = (π/2)(a² − ab + b²) = (π/2)(3a² − (3π/2)a + π²/4).
  - The quadratic has its minimum at a = π/4, value π²/16, so the minimum is π³/32. The maximum is at a = −π/2, where the quadratic equals 7π²/4, so the maximum is 7π³/8.
  - The range is **[π³/32, 7π³/8]**.

### G. Conditional identities (A + B + C = π)

| Identity | Value |
|---|---|
| tan A + tan B + tan C | tan A · tan B · tan C |
| cot A · cot B + cot B · cot C + cot C · cot A | 1 |
| sin 2A + sin 2B + sin 2C | 4 sin A sin B sin C |
| cos A + cos B + cos C | 1 + 4 sin(A/2) sin(B/2) sin(C/2) |
| sin²A + sin²B + sin²C | 2 + 2 cos A cos B cos C |

- **Bounds in a triangle:** cos A + cos B + cos C ≤ 3/2, sin A + sin B + sin C ≤ 3√3/2, and sin A sin B sin C ≤ 3√3/8, each with equality for the equilateral triangle.
- **Why it works:** tan(A + B) = −tan C, which gives the first identity directly.

## 3. Ten-second recognition cues

1. Do you see sin x·sin(60° − x)·sin(60° + x), or angles like 20°, 40°, 80°? Use the product identity (A).
2. Is it a product cos θ·cos 2θ·cos 4θ…? Multiply and divide by sin θ (A).
3. Is it a sum of cosines of angles in AP? Multiply by 2 sin(d/2) and telescope (B).
4. Are there angles that pair to 90° across a sum (sin²1° … sin²89°)? Pair them (B).
5. Does a trig equation appear with sums of sines? Use sum-to-product, then factor (C).
6. Is it a maximum or minimum of a sin θ + b cos θ, or of sec² + cosec²? Use the amplitude or the double angle (D).
7. Is there sin⁻¹(sin x) with x outside [−π/2, π/2]? Reduce into the range first (E).
8. Is there a sum of tan⁻¹ terms? Try tan⁻¹a − tan⁻¹b to telescope (E).
9. Do the angles satisfy A + B + C = π? Use the conditional identities (G).

## 4. Practice (answers at the end)

1. Find sin 20°·sin 40°·sin 80°.
2. Find cos(π/7) + cos(3π/7) + cos(5π/7).
3. Find sin²1° + sin²2° + … + sin²89°.
4. How many solutions does sin x + sin 2x + sin 3x = 0 have in [0, 2π)?
5. Find the minimum of sec²θ + cosec²θ.
6. Find the maximum of 3 cos x + 5 sin(x − π/6).
7. Find sin⁻¹(sin 3).
8. Find tan(sin⁻¹(3/5) + tan⁻¹(1/2)).
9. Find tan⁻¹2 + tan⁻¹3.
10. Find the range of (sin⁻¹x)³ + (cos⁻¹x)³.
11. Solve sin⁻¹x + sin⁻¹(1 − x) = cos⁻¹x.
12. Find tan 20°·tan 40°·tan 80°.
13. If sin θ + cos θ = 1/2, find sin 2θ.
14. Find sin 10°·sin 30°·sin 50°·sin 70°.
15. Find the infinite sum of tan⁻¹(2k/(2 + k² + k⁴)), k from 1.

**Answers:** (1) √3/8. (2) 1/2. (3) 89/2. (4) 6. (5) 4. (6) √19. (7) π − 3. (8) 2. (9) 3π/4. (10) [π³/32, 7π³/8]. (11) x = 0 and 1/2. (12) √3. (13) −3/4. (14) 1/16. (15) π/4.

## 5. Common traps

- **Principal values.** sin⁻¹(sin x) is x only inside [−π/2, π/2]. cos⁻¹(cos x) is x only inside [0, π]. tan⁻¹(tan x) is x only inside (−π/2, π/2).
- **tan⁻¹x + tan⁻¹y formula** needs xy < 1. If xy > 1, adjust by ±π.
- **Never divide both sides of an equation by a trig expression** (for example sin x or cos x). You lose the solutions where it is zero. Factor instead.
- **Squaring introduces extra solutions.** Check each answer in the original equation.
- **Count solutions in the interval carefully.** For [0, 2π] versus [0, 2π), the endpoint 2π is counted in one and not the other.
- **Signs by quadrant.** After finding sin x from cos x with a square root, pick the sign from the quadrant.
- **cos⁻¹(−x) = π − cos⁻¹x**, not −cos⁻¹x. For sin⁻¹ the sign does flip.
- **Degrees and radians.** Use one throughout. The small-angle limits assume radians.
- **Domain.** sin⁻¹x and cos⁻¹x are defined only for −1 ≤ x ≤ 1.
- **Conditional identities** (A + B + C = π) hold only for that condition. For A + B + C = π/2 the identities are different.
