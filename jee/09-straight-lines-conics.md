# Straight Lines, Circles & Conics: the 2-minute toolkit

**The core idea:** coordinate geometry gets long when you solve for a line or curve by brute force (two equations, two unknowns, then the discriminant). The short route is one of four moves: **use the parametric point** of a conic (t for the parabola, θ for the ellipse), **use the slope form of the tangent** (the c² condition), **use a family of curves** (S + λL = 0, L₁ + λL₂ = 0), or **use T = S₁ and the standard results** for chords, tangents, and midpoints. The standard results (directrix, director circle, focal chord, auxiliary circle) turn a page of algebra into one line.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Straight lines: image, foot, bisector, family, triangle centres | Solving simultaneous equations from scratch | 3–4 min |
| B. Circles: tangent, chord, radical axis, common tangents | Substituting and using the discriminant | 3–4 min |
| C. Parabola: tangent and normal, focal chord, chord with a given midpoint | Eliminating the parameter | 4 min |
| D. Ellipse and hyperbola: tangents, eccentricity, director circle, foci | Long substitution into the curve | 4–5 min |
| E. Common tangents of two different curves | Setting up two tangency conditions | 4–5 min |
| F. Locus questions | Eliminating the parameter | 3–4 min |

## 2. The fast method for each type

### A. Straight lines

**Formulas to know cold:**

- Distance from (x₁, y₁) to ax + by + c = 0 is |ax₁ + by₁ + c|/√(a² + b²).
- Distance between parallel lines ax + by + c₁ = 0 and ax + by + c₂ = 0 is |c₁ − c₂|/√(a² + b²).
- **Image and foot.** Let f = ax₁ + by₁ + c and D = a² + b². The **foot** is (x₁, y₁) − (f/D)·(a, b). The **image** is (x₁, y₁) − (2f/D)·(a, b).
  - Example: the image of (1, 0) in x − y + 1 = 0 has f = 2 and D = 2, so the image is (1, 0) − 2·(1, −1) = **(−1, 2)**. The midpoint (0, 1) lies on the line ✓.
  - Example: the foot of (1, 2) on x + y − 1 = 0 has f = 2 and D = 2, so the foot is (1, 2) − 1·(1, 1) = **(0, 1)**.
- **Angle between lines:** tan θ = |(m₁ − m₂)/(1 + m₁m₂)|. A line through (1, 1) making 45° with y = 2x has slope (2 + 1)/(1 − 2) = −3 or (2 − 1)/(1 + 2) = 1/3.
- **Family of lines through the intersection of L₁ = 0 and L₂ = 0:** L₁ + λL₂ = 0. Find λ from the extra condition.
  - Example: the line through the intersection of x + 2y − 3 = 0 and 2x − y + 1 = 0 and passing through (2, 0). L₁(2, 0) = −1 and L₂(2, 0) = 5, so −1 + 5λ = 0 and λ = 1/5. The line is **7x + 9y − 14 = 0**. Check: 14 − 14 = 0 ✓.
- **Three lines are concurrent** if the 3×3 determinant of their coefficients is zero.
- **Angle bisectors:** (a₁x + b₁y + c₁)/√(a₁² + b₁²) = ±(a₂x + b₂y + c₂)/√(a₂² + b₂²).
  - Example: the bisectors of 3x + 4y = 0 and 5x + 12y = 0 are **7x − 4y = 0** and **4x + 7y = 0** (they are perpendicular, as bisectors must be ✓).
  - To pick the right bisector: make c₁ and c₂ both positive. The "+" sign gives the bisector of the angle that contains the origin. That angle is **obtuse if a₁a₂ + b₁b₂ > 0** and acute if it is < 0.
- **Triangle centres:** centroid G = (sum of vertices)/3. The orthocentre H, centroid G, and circumcentre O are collinear with **H = 3G − 2O**. In a right triangle the orthocentre is the right-angle vertex and the circumcentre is the midpoint of the hypotenuse.
- **Area from intercepts:** the line x/a + y/b = 1 with the axes bounds a triangle of area ½|ab|.

### B. Circles

- **Standard results (all in terms of S = x² + y² + 2gx + 2fy + c):**
  - Tangent at (x₁, y₁): **T = 0**. Chord of contact from an external point: **T = 0**. Chord with midpoint (x₁, y₁): **T = S₁**. Length of tangent from a point: **√S₁**.
  - **Radical axis / common chord** of two circles: S₁ − S₂ = 0.
  - **Circle through the intersection of a circle and a line:** S + λL = 0.
  - **Orthogonal circles:** 2g₁g₂ + 2f₁f₂ = c₁ + c₂.
- **Circle with diameter endpoints (x₁, y₁) and (x₂, y₂):** (x − x₁)(x − x₂) + (y − y₁)(y − y₂) = 0.
  - For (1, 2) and (3, 4): x² + y² − 4x − 6y + 11 = 0.
  - Use this whenever a right angle is subtended (a point P with ∠APB = 90°).
- **Chord length** at distance p from the centre: 2√(r² − p²). For x² + y² = 25 and the line 3x + 4y = 10, p = 2, so the chord is **2√21**.
- **Maximum and minimum distance from an outside point P to a circle:** d ± r (the same as in complex numbers). For (3, 4) and x² + y² = 4, d = 5, so min = 3 and max = **7**.
- **Number of common tangents of two circles** (centre distance d, radii r₁ and r₂):

| Condition | Common tangents |
|---|---|
| d > r₁ + r₂ | 4 |
| d = r₁ + r₂ | 3 |
| \|r₁ − r₂\| < d < r₁ + r₂ | 2 |
| d = \|r₁ − r₂\| | 1 |
| d < \|r₁ − r₂\| | 0 |

  - Example: x² + y² = 1 and (x − 3)² + y² = 4: d = 3 = 1 + 2, so **3** common tangents.

### C. Parabola y² = 4ax

Use the **parametric point (at², 2at)**. Then:

| Quantity | Formula |
|---|---|
| Tangent at t | ty = x + at² |
| Normal at t | y = −tx + 2at + at³ |
| Chord joining t₁ and t₂ | 2x − (t₁ + t₂)y + 2a·t₁t₂ = 0 |
| Tangents at t₁ and t₂ meet at | (a·t₁t₂, a(t₁ + t₂)) |
| Tangent with slope m | y = mx + a/m, touching at (a/m², 2a/m) |
| Normal with slope m | y = mx − 2am − am³ |

**Key results (memorise):**

- **Focal chord:** t₁t₂ = −1. Focal-chord length with parameter t is a(t + 1/t)², whose minimum is the latus rectum 4a. For the two focal segments p and q: **1/p + 1/q = 1/a**.
  - For y² = 12x (a = 3), if one focal segment is 4, the other satisfies 1/q = 1/3 − 1/4 = 1/12, so **q = 12**.
- **Perpendicular tangents** meet on the directrix x = −a. (The condition is t₁t₂ = −1.)
- **Focal distance:** PF = x + a. On y² = 8x, a point with PF = 6 has x + 2 = 6, so x = 4 and y = ±4√2.
- **Three normals** from a point: the parameters satisfy t₁ + t₂ + t₃ = 0.
- **Chord with a given midpoint (h, k):** T = S₁, that is ky − 2a(x + h) = k² − 4ah.
  - Example: y² = 8x, midpoint (2, 2). Then 2y − 4(x + 2) = 4 − 16, which gives **y = 2x − 2**. Check: (2x − 2)² = 8x gives x² − 4x + 1 = 0 with root sum 4, so the midpoint has x = 2 ✓.
- **Midpoint of a chord through the vertex:** the chord from the vertex to (at², 2at) has midpoint (at²/2, at), so the locus is **y² = 2ax**.

### D. Ellipse and hyperbola

**Ellipse x²/a² + y²/b² = 1 (a > b):**

| Quantity | Formula |
|---|---|
| Parametric point | (a cos θ, b sin θ) |
| Eccentricity | e² = 1 − b²/a² |
| Foci and directrices | (±ae, 0); x = ±a/e |
| Sum of focal distances | 2a |
| Latus rectum | 2b²/a |
| Tangent at θ | x cos θ/a + y sin θ/b = 1 |
| Normal at θ | ax/cos θ − by/sin θ = a² − b² |
| Tangent with slope m | y = mx ± √(a²m² + b²) |
| Director circle | x² + y² = a² + b² |
| Auxiliary circle | x² + y² = a² |

**Hyperbola x²/a² − y²/b² = 1:**

| Quantity | Formula |
|---|---|
| Parametric point | (a sec θ, b tan θ) |
| Eccentricity | e² = 1 + b²/a² |
| Foci | (±ae, 0) |
| Difference of focal distances | 2a |
| Asymptotes | y = ±(b/a)x |
| Tangent with slope m | y = mx ± √(a²m² − b²) |
| Director circle | x² + y² = a² − b² (exists only if a > b) |
| Rectangular hyperbola | e = √2, asymptotes perpendicular; xy = c² has point (ct, c/t) and tangent x/t + ty = 2c |
| Conjugate hyperbolas | 1/e₁² + 1/e₂² = 1 |

**Key results:**

- The **foot of the perpendicular from a focus to any tangent** lies on the auxiliary circle. The product of the two focal perpendiculars to a tangent is b².
- **Perpendicular tangents** meet on the director circle.
  - Example: for x²/9 + y²/4 = 1, the point (3, 2) is on x² + y² = 13. The tangents from it are y = 2 (slope 0) and x = 3 (vertical), and they are perpendicular ✓.
- **Chord with a given midpoint:** T = S₁.
- **Examples.**
  - Latus rectum of 9x² + 16y² = 144 (that is, x²/16 + y²/9 = 1): 2b²/a = 2·9/4 = **9/2**.
  - Eccentricity of x²/9 − y²/16 = 1: e² = 1 + 16/9 = 25/9, so **e = 5/3**. The distance between the foci is 2ae = 2·3·(5/3) = **10**.
  - Tangents with slope 1 to x²/16 + y²/9 = 1: c² = 16 + 9 = 25, so **y = x ± 5**.
  - Directrix of the ellipse: if the foci are (±3, 0) and e = 3/5, then a = 5, so the directrices are x = ±25/3.
- **Case b > a:** the major axis is vertical, the foci are (0, ±be), and e² = 1 − a²/b². Always check which denominator is larger.

### E. Common tangents of two different curves

Write the tangent in slope form for the first curve, then impose the tangency condition for the second.

**Example (about 90 seconds).** Find the common tangents of y² = 8x and x² + y² = 2.

- The parabola has a = 2, so the tangent is y = mx + 2/m.
- It is tangent to the circle when the distance from the origin equals √2: (2/|m|)/√(1 + m²) = √2.
- So 4/m² = 2(1 + m²), which gives m⁴ + m² − 2 = 0, so m² = 1.
- **The common tangents are y = x + 2 and y = −x − 2.** Check: the distance from the origin is 2/√2 = √2 ✓.

### F. Locus

1. Take the general point (h, k) and write the given condition.
2. Eliminate the parameter, then replace (h, k) by (x, y).
3. **Midpoint of chords:** use T = S₁ and the condition that the chord passes through a fixed point.
4. **Check whether the locus is the whole curve or only part of it** (an arc, a half-line).
5. Common standard loci: the locus of the midpoint of focal chords of y² = 4ax is **y² = 2a(x − a)**. The locus of the point from which perpendicular tangents are drawn is the director circle.

## 3. Ten-second recognition cues

1. Does the question ask for an image or reflection? Use the f/D formula (A).
2. Does it say "through the intersection of two lines or curves"? Use L₁ + λL₂ or S + λL (A, B).
3. Is a chord given by its midpoint? Use T = S₁ (B, C, D).
4. Is there a focal chord on a parabola? Use t₁t₂ = −1 and 1/p + 1/q = 1/a (C).
5. Does it say "perpendicular tangents"? Use the director circle (D).
6. Is there a tangent with a given slope? Use the slope form with ±√ (C, D).
7. Do two curves share a tangent? Use slope form on one, tangency condition on the other (E).
8. Is there a right angle at a point on a circle? Use the diameter form (B).

## 4. Practice (answers at the end)

1. Find the image of (1, 0) in the line x − y + 1 = 0.
2. Find the bisectors of 3x + 4y = 0 and 5x + 12y = 0.
3. Find the chord of y² = 8x with midpoint (2, 2).
4. How many common tangents have x² + y² = 1 and (x − 3)² + y² = 4?
5. Find the tangent to y² = 12x with slope 3.
6. Find the latus rectum of 9x² + 16y² = 144.
7. Find the director circle of x²/9 + y²/4 = 1.
8. Find the eccentricity and the distance between the foci of x²/9 − y²/16 = 1.
9. On y² = 12x, a focal chord has one segment of length 4. Find the other.
10. Find the maximum distance from (3, 4) to the circle x² + y² = 4.
11. Find the tangents of slope 1 to x²/16 + y²/9 = 1.
12. Find the common tangents of y² = 8x and x² + y² = 2.
13. Find the circle with diameter endpoints (1, 2) and (3, 4).
14. Find the chord length cut from x² + y² = 25 by 3x + 4y = 10.

**Answers:** (1) (−1, 2). (2) 7x − 4y = 0 and 4x + 7y = 0. (3) y = 2x − 2. (4) 3. (5) y = 3x + 1. (6) 9/2. (7) x² + y² = 13. (8) e = 5/3, distance 10. (9) 12. (10) 7. (11) y = x ± 5. (12) y = ±(x + 2). (13) x² + y² − 4x − 6y + 11 = 0. (14) 2√21.

## 5. Common traps

- **Check that the coefficient of x² and y² is 1** before reading g, f, c from a circle equation. Divide first if it is not.
- **Slope-form tangents come in ±pairs.** The condition c² = a²m² + b² has two roots, so there are two tangents for each slope.
- **Parabola parameters:** the form (at², 2at) is for y² = 4ax. For x² = 4ay swap the coordinates.
- **Ellipse with b > a:** the foci lie on the y-axis. Do not apply e² = 1 − b²/a² blindly.
- **Hyperbola director circle** exists only if a > b. If a = b (rectangular), it is a point (the centre). If a < b, no real director circle exists.
- **T = S₁ assumes the midpoint is inside the curve.** If the point is outside, the chord does not exist.
- **Family L₁ + λL₂ = 0 never includes L₂ itself** (that is λ = ∞). Check it separately if the problem allows it.
- **Normals:** four normals can be drawn to an ellipse from a point, and three to a parabola. Do not assume one.
- **Locus:** remove excluded points (for example, a point where the denominator is zero) and state any restriction on x or y.
