# Quadratic Equations & Inequalities: the 2-minute toolkit

**The core idea:** these questions get long when students solve the equation for its roots and then work with the roots. The short route is one of four moves: **work with α + β and αβ and never with the roots themselves**, **use the graph of f(x) = ax² + bx + c** (the sign of f at a point and the position of the vertex decide where the roots lie), **use the discriminant as a tool** (for a range, a common root, or "for all real x"), or **use the wavy-curve sign pattern** for inequalities. Learn which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Symmetric functions of roots, power sums, forming a new equation | Finding the roots and substituting | 3–4 min |
| B. Nature of roots and parameter conditions | Solving the discriminant inequality with errors | 3 min |
| C. Position of roots relative to a number or an interval | Casework on the roots | 4 min |
| D. Common roots of two equations | Solving both and comparing | 4 min |
| E. Maximum, minimum, and range of expressions | Calculus or trial and error | 3–4 min |
| F. Inequalities: polynomial, rational, modulus, logarithmic | Sign testing on every interval | 3–4 min |
| G. Equations reducible to quadratics (radical, exponential, reciprocal, modulus) | Finding the right substitution | 3–4 min |

## 2. The fast method for each type

### A. Symmetric functions and transformed equations

For ax² + bx + c = 0: **α + β = −b/a**, **αβ = c/a**, **|α − β| = √D/|a|** with D = b² − 4ac.

- α² + β² = (α + β)² − 2αβ.
- α³ + β³ = (α + β)³ − 3αβ(α + β).
- α⁴ + β⁴ = (α² + β²)² − 2(αβ)².
- **Power-sum recurrence.** Let Sₙ = αⁿ + βⁿ. Then Sₙ = −(b/a)Sₙ₋₁ − (c/a)Sₙ₋₂, with S₀ = 2 and S₁ = −b/a.
  - For x² − x − 1: S₂ = 3, S₃ = 4, S₄ = 7, **S₅ = 11**.
- **The same recurrence works for aₙ = αⁿ − βⁿ.** For x² − 6x − 2 = 0: α² = 6α + 2, so α¹⁰ = 6α⁹ + 2α⁸. The same holds for β, so a₁₀ = 6a₉ + 2a₈ and **(a₁₀ − 2a₈)/(2a₉) = 6/2 = 3**.

**Forming a new equation:**

| New roots | Replace |
|---|---|
| α + k, β + k | x → x − k in the original |
| kα, kβ | x → x/k |
| −α, −β | x → −x |
| 1/α, 1/β | reverse the order of the coefficients |
| α², β² | x² − (S² − 2P)x + P², with S = α + β and P = αβ |

  - For x² − 3x + 1 = 0: S = 3 and P = 1, so the equation with roots α², β² is x² − 7x + 1 = 0. **x² − 7x + 1 = 0**.

**Conditions on the roots (memorise):**

- **Roots in the ratio m : n:** mn·b² = (m + n)²·ac. For the ratio 2 : 3: **6b² = 25ac**. (Check with x² − 5x + 6: 6·25 = 25·6 ✓.)
- **One root is the square of the other** (a = 1, roots α and α²): **p³ + q² + q = 3pq** for x² + px + q = 0. (Check with roots 2, 4: p = −6, q = 8, and −216 + 64 + 8 = −144 = 3(−6)(8) ✓.)
- **Roots are reciprocals:** c = a. **Roots are equal and opposite:** b = 0. **One root is 0:** c = 0.
- **If a + b + c = 0, one root is 1. If a − b + c = 0, one root is −1.**
- **Cubic ax³ + bx² + cx + d = 0:** Σα = −b/a, Σαβ = c/a, αβγ = −d/a, and Σα² = (Σα)² − 2Σαβ.

### B. Nature of roots

- D > 0: two distinct real roots. D = 0: equal real roots. D < 0: complex conjugate roots (for real coefficients).
- Roots are **rational** if D is a perfect square (and the coefficients are rational).
- **For real coefficients, irrational roots p + √q come with the conjugate p − √q**, and complex roots come in conjugate pairs.
- **Example.** x² − (m − 3)x + m = 0 has real roots when D = (m − 3)² − 4m = m² − 10m + 9 = (m − 1)(m − 9) ≥ 0, so **m ≤ 1 or m ≥ 9**.
- **A quadratic is positive for all real x** if a > 0 and D < 0. It is non-negative if a > 0 and D ≤ 0.
- **If the leading coefficient contains the parameter**, check the case where it is zero separately (the equation becomes linear).

### C. Position of roots

Let f(x) = ax² + bx + c. Work with a > 0 (or multiply by a: use the sign of a·f).

| Condition | Test |
|---|---|
| Both roots greater than k | D ≥ 0, a·f(k) > 0, vertex −b/2a > k |
| Both roots less than k | D ≥ 0, a·f(k) > 0, vertex −b/2a < k |
| k lies between the roots | a·f(k) < 0 (D > 0 is automatic) |
| Exactly one root in (k₁, k₂) | f(k₁)·f(k₂) < 0 |
| Both roots in (k₁, k₂) | D ≥ 0, a·f(k₁) > 0, a·f(k₂) > 0, k₁ < −b/2a < k₂ |
| Roots of opposite signs | c/a < 0 |
| Both roots positive | D ≥ 0, −b/a > 0, c/a > 0 |

**Example (60 seconds).** Both roots of x² − 2ax + a² − 1 = 0 lie in (−2, 4). The roots are a ± 1, so the answer comes directly: a − 1 > −2 and a + 1 < 4 give **−1 < a < 3**. Using the table: f(−2) = (a + 1)(a + 3) > 0, f(4) = (a − 3)(a − 5) > 0, and −2 < a < 4. The intersection is −1 < a < 3 ✓.

### D. Common roots

**One common root** of a₁x² + b₁x + c₁ = 0 and a₂x² + b₂x + c₂ = 0:

**(a₁c₂ − a₂c₁)² = (a₁b₂ − a₂b₁)(b₁c₂ − b₂c₁)**

**Both roots common:** a₁/a₂ = b₁/b₂ = c₁/c₂.

**Example (60 seconds).** x² + ax + 1 = 0 and x² + x + a = 0 have a common root.

- Subtract: (a − 1)x + (1 − a) = 0, so (a − 1)(x − 1) = 0. Either a = 1 (the equations are identical) or x = 1.
- If x = 1: 1 + a + 1 = 0, so a = −2.
- **a = −2 or a = 1.** Check a = −2: x² − 2x + 1 = (x − 1)² and x² + x − 2 = (x − 1)(x + 2), which share the root 1 ✓.
- The formula gives the same: (a − 1)² = −(a − 1)²(a + 1).

**Method:** subtract the two equations to eliminate x², solve the resulting linear equation for the common root, and substitute back.

### E. Maximum, minimum, and range

- **Extreme value of ax² + bx + c:** at x = −b/2a, the value is **−D/4a**. It is a minimum if a > 0 and a maximum if a < 0.
- **Sum of squared distances:** (x − p)² + (x − q)² is smallest at x = (p + q)/2. For p = 1 and q = 5 the minimum is 4 + 4 = **8**.
- **Fixed sum:** x + y = k gives a maximum of xy equal to k²/4.
- **Range of a rational function by the discriminant method.** Put y = f(x), form a quadratic in x, and require D ≥ 0.
  - y = (x² + x + 1)/(x² − x + 1): (y − 1)x² − (y + 1)x + (y − 1) = 0. D = (y + 1)² − 4(y − 1)² = (3 − y)(3y − 1) ≥ 0, so the range is **[1/3, 3]**. (y = 1 gives x = 0, which is valid.)
  - y = 1/(x² + x + 1): the denominator is at least 3/4, so the range is **(0, 4/3]**.
- **Max/min with a constraint.** For the roots α, β of x² − (m − 2)x + (m² + 3m + 5) = 0:
  - Real roots need D = −3m² − 16m − 16 ≥ 0, so (3m + 4)(m + 4) ≤ 0 and −4 ≤ m ≤ −4/3.
  - α² + β² = (m − 2)² − 2(m² + 3m + 5) = −m² − 10m − 6 = 19 − (m + 5)². On [−4, −4/3] this is decreasing, so the **maximum is 18** (at m = −4).

### F. Inequalities

- **Quadratic:** a > 0, then f(x) < 0 between the roots and f(x) > 0 outside them.
- **Wavy-curve method (polynomials and rational functions):**
  1. Factor completely and mark every zero on the number line.
  2. Start with the sign at the far right (positive if the leading coefficient is positive).
  3. Move left: the sign **changes at a zero of odd multiplicity** and **does not change at a zero of even multiplicity**.
  4. **Never multiply across a denominator**: a zero of the denominator is excluded from the solution.
  - Example: (x − 1)(x − 2)²(x − 3) > 0. The zeros 1 and 3 are odd, 2 is even. The sign is + for x > 3, − on (2, 3), − on (1, 2) (no change at 2), and + for x < 1. **Solution: x < 1 or x > 3.** (Check x = 0: (−1)(4)(−3) = 12 > 0 ✓.)
  - (x − 1)/(x + 2) ≥ 0: **x < −2 or x ≥ 1**.
  - (x² − 5x + 6)/(x² + 1) < 0: the denominator is positive, so **2 < x < 3**.
- **Modulus:**
  - |x − a| < b means a − b < x < a + b. |x − a| > b means x < a − b or x > a + b. |f| < g means −g < f < g.
  - |x|² − 3|x| + 2 = 0 gives |x| = 1 or 2, so **4** real solutions.
  - **|x − p| + |x − q| = |p − q|** holds for every x between p and q. For example, |x − 2| + |x − 3| = 1 has infinitely many solutions, all x in **[2, 3]**.
  - **The minimum of |x − a| + |x − b| + |x − c|** (a < b < c) is at x = b, with value c − a. For 1, 2, 6 the minimum is **5**.
  - |a| + |b| = |a + b| holds exactly when ab ≥ 0.
- **Integer solutions:** x² − x − 6 ≤ 0 gives −2 ≤ x ≤ 3, which has **6** integers.
- **Logarithmic:** first find the domain. For the base a > 1 the inequality direction stays, for 0 < a < 1 it flips. log₂(x − 1) < 3 means 0 < x − 1 < 8, so **1 < x < 9**.

### G. Equations reducible to quadratics

- **Reciprocal substitution:** put t = x + 1/x. Then x² + 1/x² = t² − 2. If x + 1/x = 3 then x² + 1/x² = **7**.
- **Radical equations:** isolate the root, square, solve, and **check every answer in the original**.
  - √(x + 5) = x − 1 gives x + 5 = x² − 2x + 1, so x² − 3x − 4 = 0 and x = 4 or −1. Check: x = 4 gives 3 = 3 ✓, but x = −1 gives 2 = −2 ✗. So **x = 4**.
- **Exponential:** put t = 2ˣ. 4ˣ − 3·2ˣ + 2 = 0 gives t = 1 or 2, so **x = 0 or 1**.
- **Repeated expression:** put t = x² + x + 1 in (x² + x + 1)(x² + x + 2) = 12. Then t(t + 1) = 12, so t = 3 or t = −4. The case t = 3 gives x² + x − 2 = 0 and x = 1 or −2. The case t = −4 gives x² + x + 5 = 0 (complex). **Real roots: 1 and −2.**
- **Modulus in a quadratic:** x² − |x| − 6 = 0 gives |x| = 3, so x = ±3.

## 3. Ten-second recognition cues

1. Does the question mention α and β with some expression in them? Use S = α + β and P = αβ (A).
2. Is there a recurrence for αⁿ − βⁿ? Use the equation to reduce powers (A).
3. Does it ask for a range of parameters for real roots? Use D ≥ 0 (B).
4. Does it say "roots greater than k" or "lie in an interval"? Use the position table (C).
5. Do two equations share a root? Subtract them, or use the common-root formula (D).
6. Does it ask for the range of a rational function? Use the discriminant method (E).
7. Does it say "solve the inequality" with a product of factors? Use the wavy curve with odd and even multiplicity (F).
8. Does a repeated expression appear? Substitute t (G).

## 4. Practice (answers at the end)

1. Find α⁵ + β⁵ for the roots of x² − x − 1 = 0.
2. If α, β are roots of x² − 6x − 2 = 0 and aₙ = αⁿ − βⁿ, find (a₁₀ − 2a₈)/(2a₉).
3. Find the equation with roots α², β² if α, β are the roots of x² − 3x + 1 = 0.
4. Find the condition for the roots of ax² + bx + c = 0 to be in the ratio 2 : 3.
5. For which a do both roots of x² − 2ax + a² − 1 = 0 lie in (−2, 4)?
6. Find a for which x² + ax + 1 = 0 and x² + x + a = 0 have a common root.
7. Find the range of (x² + x + 1)/(x² − x + 1).
8. Solve (x − 1)(x − 2)²(x − 3) > 0.
9. How many real solutions does |x|² − 3|x| + 2 = 0 have?
10. Solve √(x + 5) = x − 1.
11. Find the real roots of (x² + x + 1)(x² + x + 2) = 12.
12. Find the maximum value of α² + β² for the roots of x² − (m − 2)x + (m² + 3m + 5) = 0.
13. How many integers satisfy x² − x − 6 ≤ 0?
14. Find the minimum of |x − 1| + |x − 2| + |x − 6|.

**Answers:** (1) 11. (2) 3. (3) x² − 7x + 1 = 0. (4) 6b² = 25ac. (5) −1 < a < 3. (6) a = −2 or a = 1. (7) [1/3, 3]. (8) x < 1 or x > 3. (9) 4. (10) x = 4. (11) 1 and −2. (12) 18. (13) 6. (14) 5.

## 5. Common traps

- **Check a ≠ 0.** If the leading coefficient depends on a parameter, treat the value that makes it zero separately (the equation may be linear).
- **"Roots" vs "real roots".** A condition such as D ≥ 0 applies only when the question wants real roots.
- **Squaring can introduce extra roots** in radical equations. Always substitute back.
- **Never multiply an inequality by an expression of unknown sign.** For rational inequalities, move everything to one side and use the wavy curve, and exclude the zeros of the denominator.
- **Even-multiplicity zeros do not change the sign**, but they are still included in a "≥ 0" inequality and excluded in "> 0".
- **In the position-of-roots conditions**, do not forget the vertex condition. Without it you may count a configuration where one root is on each side.
- **A common root is not a common equation.** The formula covers one common root. Check separately whether both roots are common.
- **Domain first** for logarithmic and radical inequalities.
- **Modulus equations:** split into cases (or use the geometric meaning as distances), and check each case's interval.
