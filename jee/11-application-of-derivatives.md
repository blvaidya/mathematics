# Application of Derivatives: the 2-minute toolkit

**The core idea:** these questions get long when students differentiate, then solve a messy equation, then test signs, all by hand. The short route is one of four moves: **use the slope as the unknown** (for tangent problems, take the touching point as (t, f(t)) and solve for t), **use the sign pattern of f′** (odd and even multiplicity of its factors) instead of testing intervals, **use a known optimum** (standard results for cones, cylinders, boxes), or **use a theorem** (Rolle, Lagrange, monotonicity) to count roots or bound a value. Learn which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Tangent and normal: from an external point, parallel to a line, angle between curves | Finding the touching point by solving two equations | 4 min |
| B. Monotonicity: intervals, "increasing for all x", parameter conditions | Testing signs on every interval | 3–4 min |
| C. Maxima and minima: absolute extrema, optimisation word problems | Setting up the function and differentiating | 4–5 min |
| D. Number of real roots, and parameter ranges for roots | Graphing by hand or solving | 4 min |
| E. Rolle's and Lagrange's theorems, bounds on f | Not seeing which function to apply them to | 3–4 min |
| F. Rate of change and approximation | Chain rule with several variables | 3 min |
| G. Range of a function, inequalities, comparing values | Case work | 3–4 min |

## 2. The fast method for each type

### A. Tangent and normal

- **Slope** m = dy/dx at the point. **Tangent:** y − y₁ = m(x − x₁). **Normal slope:** −1/m (watch the special cases m = 0 and m = ∞).
- **Parametric curves:** dy/dx = (dy/dt)/(dx/dt). For x = t², y = t³: dy/dx = 3t/2. For x = a(t − sin t), y = a(1 − cos t): dy/dx = sin t/(1 − cos t) = **cot(t/2)**.
- **Horizontal tangent:** dy/dx = 0. **Vertical tangent:** dx/dy = 0.
- **Subtangent** = |y/y′|, **subnormal** = |y·y′|.
- **Tangent from an external point:** take the touching point as (t, f(t)), write the tangent at t, and put the external point into it. This gives an equation in t alone.
  - **Example (45 seconds).** Tangents to y = x² through (1, −3). The tangent at (t, t²) is y − t² = 2t(x − t). Put x = 1, y = −3: −3 − t² = 2t − 2t², so t² − 2t − 3 = 0 and t = 3 or −1.
  - The tangents are **y = 6x − 9** (t = 3) and **y = −2x − 1** (t = −1). Both pass through (1, −3) ✓.
- **Angle between two curves** at an intersection: tan θ = |(m₁ − m₂)/(1 + m₁m₂)|. For y = x² and x = y² at (1, 1): m₁ = 2 and m₂ = 1/2, so tan θ = (3/2)/2 = **3/4**. The curves are orthogonal if m₁m₂ = −1.
- **Constant-area property:** the tangent to xy = c² at any point cuts off a triangle of area **2c²** with the axes. For xy = 4, the tangent at (2, 2) is x + y = 4, with intercepts 4 and 4, so the area is 8 = 2·4 ✓.

### B. Monotonicity

- f is increasing where **f′ ≥ 0** (with zeros only at isolated points), and decreasing where f′ ≤ 0.
- **Sign pattern of f′:** factor f′. The sign changes only at zeros of **odd multiplicity**. This avoids testing every interval.
- **"Increasing for all x" conditions:**
  - f(x) = x³ + ax² + 3x + 7: f′ = 3x² + 2ax + 3 ≥ 0 for all x needs D = 4a² − 36 ≤ 0, so **|a| ≤ 3**.
  - f(x) = kx − sin x: f′ = k − cos x ≥ 0 for all x needs **k ≥ 1**.
- **Standard intervals.** f(x) = x·e⁻ˣ has f′ = (1 − x)e⁻ˣ, so it is decreasing for x > 1. f(x) = x/(1 + x²) has f′ = (1 − x²)/(1 + x²)², so it is increasing on (−1, 1).
- **Strictly monotonic means at most one root** of f(x) = 0.
- **Standard inequalities** (each proved by monotonicity):
  - eˣ ≥ 1 + x. ln(1 + x) < x for x > 0. sin x < x for x > 0. tan x > x for 0 < x < π/2.
- **Comparing numbers such as e^π and π^e:** the function (ln x)/x is decreasing for x > e. Since e < π, (ln π)/π < 1/e, so e·ln π < π and **π^e < e^π**.

### C. Maxima and minima

- **Critical points:** f′ = 0 or f′ undefined. **Second derivative test:** f″ < 0 gives a maximum, f″ > 0 gives a minimum. If f″ = 0, use the sign change of f′.
- **Absolute extrema on [a, b]:** compare f at the endpoints and at the critical points inside. For f(x) = x³ − 3x on [0, 2], f′ = 0 at x = 1, and f(0) = 0, f(1) = −2, f(2) = 2. So the maximum is **2** and the minimum is **−2**.
- **Sign pattern of f′:** extrema occur only at zeros of f′ of **odd multiplicity**. If f′ = (x − 1)²(x − 2)(x − 3)³, then x = 1 (even) is not an extremum, so there are **2** extrema (x = 2 and x = 3).
- **A cubic ax³ + bx² + cx + d has two extrema** if and only if b² > 3ac.
- **Trig example.** f(x) = sin x(1 + cos x): f′ = 2cos²x + cos x − 1 = (2cos x − 1)(cos x + 1) = 0, so cos x = 1/2 and x = π/3. The maximum value is (√3/2)(3/2) = **3√3/4**.
- **Memorise these optimisation results:**

| Problem | Optimum | Value |
|---|---|---|
| Cylinder of maximum volume in a sphere of radius R | h = 2R/√3 | V = 4πR³/(3√3) |
| Cone of maximum volume in a sphere of radius R | h = 4R/3 | V = 32πR³/81 |
| Cone of maximum volume with slant height l | h = l/√3 | — |
| Rectangle in a circle of radius R, maximum area | a square | 2R² |
| Open box from a square sheet of side a, cutting squares of side x from the corners | x = a/6 | V = 2a³/27 |
| Fixed perimeter, maximum area rectangle | a square | — |

  - Check of the cone in a sphere: r² = h(2R − h), so V = (π/3)h²(2R − h), and V′ = (π/3)(4Rh − 3h²) = 0 gives h = 4R/3 ✓.
- **AM–GM instead of calculus.** For x + y = 10, the maximum of xy is 25. For x + y = 6, the maximum of x²y occurs at x = 4, y = 2 (split the sum in proportion to the exponents), giving **32**.
- **Shortest distance from a point to a curve:** minimise the squared distance, or note that the normal at the nearest point passes through the given point.
  - Example: (0, 3) and y = x². The squared distance x² + (x² − 3)² has derivative 2x(2x² − 5) = 0, so x² = 5/2 and the squared distance is 5/2 + 1/4 = 11/4. The distance is **√11/2**.
- **The maximum of x^(1/x)** occurs at x = e (equivalent to maximising (ln x)/x).

### D. Number of real roots

1. **Differentiate**, find the turning points, and check the **sign of f at the turning points**.
2. A cubic has **3 real roots** if the local maximum is positive and the local minimum is negative.
   - x³ − 3x + k = 0: f(x) = x³ − 3x has local extrema f(−1) = 2 and f(1) = −2. So there are three distinct real roots if and only if **−2 < k < 2**.
   - x³ − 3x + 1: f(−2) = −1, f(−1) = 3, f(1) = −1, f(2) = 3, so **3** real roots.
3. **If f′ has no real zeros, f has at most one real root.** An odd-degree polynomial with f′ > 0 has exactly one. For example, x⁵ + x + 1 has **exactly 1** real root.
4. **Rolle's consequence:** if f has k distinct real roots, f′ has at least k − 1.
5. **Compare two functions graphically.** For eˣ = x², the function eˣ/x² has a minimum e²/4 ≈ 1.85 at x = 2 for x > 0, so there is no positive root. There is exactly **1** (negative) root.
6. **Counting solutions of sin x = x/100:** the right side is at most 1 when x ≤ 100, so work with |x| ≤ 100.
   - Positive x: the first hump (0, π) gives 1 root (x = 0 is separate). Each later hump (2πk, 2πk + π) for k = 1 to 15 gives 2 roots. The 16th hump starts at 100.5, beyond 100. That gives 1 + 30 = 31 positive roots.
   - By symmetry there are 31 negative roots, plus x = 0. Total **63**.

### E. Rolle's and Lagrange's theorems

- **Rolle:** f continuous on [a, b], differentiable on (a, b), and f(a) = f(b), so f′(c) = 0 for some c in (a, b).
- **Lagrange (LMVT):** f′(c) = (f(b) − f(a))/(b − a) for some c in (a, b). For x³ on [0, 2]: 3c² = 8/2 = 4, so **c = 2/√3**.
- **Bounding a value:** if f′(x) ≤ k everywhere, then f(b) − f(a) ≤ k(b − a). **Example:** f(0) = −3 and f′(x) ≤ 5 give f(2) − f(0) ≤ 10, so **f(2) ≤ 7**.
- **The "build an antiderivative" trick for polynomial roots:** to show ax² + bx + c = 0 has a root in (0, 1) when a/3 + b/2 + c = 0, apply Rolle to F(x) = ax³/3 + bx²/2 + cx. Here F(0) = F(1) = 0, so F′ = ax² + bx + c vanishes somewhere in (0, 1).
- **Standard inequality:** |sin a − sin b| ≤ |a − b| (since |cos| ≤ 1).
- **The conditions matter.** |x| on [−1, 1] satisfies f(−1) = f(1) but is not differentiable at 0, so Rolle fails.

### F. Rate of change and approximation

- **Chain rule:** dV/dt = (dV/dr)(dr/dt). For a sphere, V = (4/3)πr³ gives dV/dt = 4πr²·dr/dt, and the surface area S = 4πr² gives dS/dt = 8πr·dr/dt. With dr/dt = 2 at r = 3: **dV/dt = 72π** and **dS/dt = 48π**.
- **Related rates with a constraint.** A 5 m ladder slides with its foot moving away from the wall at 2 m/s. At x = 3 (so y = 4), x² + y² = 25 gives x·dx/dt + y·dy/dt = 0, so 3·2 + 4·dy/dt = 0 and **dy/dt = −3/2**. The top slides down at 1.5 m/s.
- **Approximation:** f(x + Δx) ≈ f(x) + f′(x)·Δx. √25.2 ≈ 5 + 0.2/10 = **5.02**. ∛28 ≈ 3 + 1/27 ≈ **3.037**.
- **Relative error:** if the radius has 1% error, the volume of a sphere (which depends on r³) has about **3%** error and the surface area about 2%.
- **Derivative of an inverse function:** if g = f⁻¹, then g′(y) = 1/f′(x) at the matching point. For f(x) = x³ + x, f(1) = 2, so g′(2) = 1/f′(1) = **1/4**.

### G. Range of a function

- **Discriminant method for rational functions.** For y = x/(x² + 1): yx² − x + y = 0 must have a real x, so D = 1 − 4y² ≥ 0 and the range is **[−1/2, 1/2]**.
- **Monotonic function on an interval:** the range is between the values at the endpoints. Otherwise, include the extreme values at the critical points.
- **Periodic and bounded functions:** use the amplitude (for a sin x + b cos x, the range is [−√(a² + b²), √(a² + b²)]).

## 3. Ten-second recognition cues

1. Does it say "tangent from a point" or "tangent passing through"? Use (t, f(t)) as the touching point (A).
2. Does it say "increasing for all x"? Make f′ ≥ 0 and use the discriminant (B).
3. Does it ask for the maximum or minimum of a geometric solid? Check the optimisation table first (C).
4. Is the answer for a cubic's roots dependent on a parameter? Check the signs of f at the local max and min (D).
5. Does it give a bound on f′ and ask for a bound on f? Use LMVT (E).
6. Does it say "at a given instant" with rates? Differentiate the constraint with respect to t (F).
7. Is it a rational function with "find the range"? Use the discriminant method (G).

## 4. Practice (answers at the end)

1. Find the tangents to y = x² through (1, −3).
2. For which a is x³ + ax² + 3x + 7 increasing on all of ℝ?
3. Find the maximum of sin x(1 + cos x).
4. Find the absolute maximum and minimum of x³ − 3x on [0, 2].
5. Find the maximum volume of a cone inscribed in a sphere of radius R.
6. For which k does x³ − 3x + k = 0 have three distinct real roots?
7. Find the value of c in Lagrange's theorem for x³ on [0, 2].
8. If f(0) = −3 and f′(x) ≤ 5, find the largest possible f(2).
9. A 5 m ladder has its foot moving away at 2 m/s. How fast does the top slide down when the foot is 3 m from the wall?
10. If f(x) = x³ + x and g = f⁻¹, find g′(2).
11. Find the range of x/(x² + 1).
12. Which is larger, e^π or π^e?
13. How many extrema does f have if f′ = (x − 1)²(x − 2)(x − 3)³?
14. Find the minimum distance from (0, 3) to the parabola y = x².
15. Approximate ∛28.

**Answers:** (1) y = 6x − 9 and y = −2x − 1. (2) |a| ≤ 3. (3) 3√3/4. (4) max 2, min −2. (5) 32πR³/81. (6) −2 < k < 2. (7) 2/√3. (8) 7. (9) 3/2 m/s. (10) 1/4. (11) [−1/2, 1/2]. (12) e^π. (13) 2. (14) √11/2. (15) about 3.037.

## 5. Common traps

- **A critical point is not necessarily an extremum.** f(x) = x³ has f′(0) = 0 but no extremum. Check the sign change or higher derivatives.
- **Absolute extrema on a closed interval need the endpoints.** Many wrong answers come from forgetting them.
- **Points where f′ does not exist** (cusps, corners) can be extrema. Include them as critical points.
- **"Increasing for all x"** allows f′ = 0 at isolated points, so use f′ ≥ 0, not f′ > 0.
- **A tangent from an external point** is not at the external point. The touching point is unknown, so introduce it as (t, f(t)).
- **Normal slope** is −1/m only when m ≠ 0 and m is finite. For a horizontal tangent the normal is vertical.
- **Rolle's and Lagrange's theorems need the conditions.** Check continuity on the closed interval and differentiability on the open interval. The point c is strictly inside.
- **For an optimisation word problem**, restrict the domain (a length cannot be negative) and check the endpoints.
- **Inverse derivative:** evaluate f′ at the matching point x (the one with f(x) = y), not at y.
- **Related rates:** the sign of dy/dt matters. A negative value means "decreasing".
