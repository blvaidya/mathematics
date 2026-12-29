# 3D Geometry & Vectors: the 2-minute toolkit

**The core idea:** 3D problems get long when you set up coordinates and solve for several unknowns at once. The short route is one of four moves: **use the cross product to get a normal or an area**, **use the scalar triple product for volume and coplanarity**, **use the f/N formula for the foot and image of a point**, or **use the shortest-distance formula for skew lines**. Almost every question reduces to one of these four tools.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Dot and cross products: projection, angle, area, unit vector perpendicular to two vectors | Expanding component by component | 3 min |
| B. Triple products: coplanarity, volume, identities | Expanding a 3×3 determinant with unknowns | 3–4 min |
| C. Planes: equation, distance, foot, image, angle with a line | Solving several equations | 4 min |
| D. Skew lines: shortest distance, coplanarity, intersection | Parametric equations and minimising | 4–5 min |
| E. Direction cosines and angles | Mixing up ratios and cosines | 3 min |
| F. Vector identity problems (a × (b × c) = …, finding an unknown vector) | Working in components | 4 min |

## 2. The fast method for each type

### A. Dot and cross products

- **Dot product:** a·b = |a||b|cos θ = a₁b₁ + a₂b₂ + a₃b₃. **Cross product** a × b = determinant of the rows (i, j, k), (a₁, a₂, a₃), (b₁, b₂, b₃). It is perpendicular to both vectors, and **a × b = −(b × a)**.
- **|a × b|² = |a|²|b|² − (a·b)².** With |a| = 3, |b| = 4, a·b = 6: |a × b| = √(144 − 36) = **6√3**.
- **Projection of a on b:** (a·b)/|b|. The vector projection is ((a·b)/|b|²)·b.
- **Area of a triangle** with vertices A, B, C: ½|AB × AC|. For A(1, 0, 0), B(0, 1, 0), C(0, 0, 1): AB = (−1, 1, 0), AC = (−1, 0, 1), and AB × AC = (1, 1, 1), so the area is **√3/2**. A parallelogram has area |a × b|.
- **Unit vector perpendicular to a and b:** ±(a × b)/|a × b|. For i + j and j + k: (1, 1, 0) × (0, 1, 1) = (1, −1, 1), so the unit vectors are **±(i − j + k)/√3**.
- **Parallelogram law:** |a + b|² + |a − b|² = 2(|a|² + |b|²). If |a + b| = |a − b| then a ⊥ b.
- **Unit vectors a and b with |a + b| = √3:** 2 + 2cos θ = 3, so cos θ = 1/2 and **θ = 60°**. If a + b + c = 0 with all three unit vectors, each pair has angle **120°**.
- **Bisector direction:** the vector â + b̂ (sum of the unit vectors) bisects the angle between a and b.

### B. Scalar triple product

**[a b c] = a·(b × c) = the 3×3 determinant of the components.**

- |[a b c]| is the volume of the parallelepiped. The volume of the tetrahedron is |[a b c]|/6.
- **Coplanar vectors, or four coplanar points:** [a b c] = 0. For four points, use three edge vectors from one of them.
- **Properties to memorise:**
  - Cyclic order is unchanged: [a b c] = [b c a] = [c a b]. Swapping two vectors flips the sign.
  - [a + b, b + c, c + a] = **2[a b c]**.
  - [a × b, b × c, c × a] = **[a b c]²**.
  - Scalar multiples come out: [2a, 3b, c] = 6[a b c].
  - [a b c]² = determinant of the Gram matrix of dot products.
- **Examples.**
  - If [a b c] = 3, then [a + b, b + c, c + a] = **6**.
  - The tetrahedron O, (1, 0, 0), (0, 2, 0), (0, 0, 3) has volume 1·2·3/6 = **1**.
  - Vectors (2, −1, 1), (1, 2, −3), (3, λ, 5) are coplanar when 2(10 + 3λ) + (5 + 9) + (λ − 6) = 0, that is 28 + 7λ = 0, so **λ = −4**.
  - Rows in AP (for example (1, 2, 3), (2, 3, 4), (3, 4, 5)) give a zero determinant, so the vectors are coplanar.
- **Vector triple product:** **a × (b × c) = b(a·c) − c(a·b)** (the "BAC − CAB" rule). Note a × (b × c) ≠ (a × b) × c.
  - **Classic.** a, b, c are unit vectors and a × (b × c) = ½(b + c), with b and c not parallel. Matching coefficients of b and c: a·c = 1/2 and a·b = −1/2. So the angle between a and b is **120°** and between a and c is **60°**.
- **Solving a × x = b and a·x = c** (with a ⊥ b): x = (c·a + b × a)/|a|². For a = i and b = j: x = c·i − k.
- **Independence:** if a, b, c are non-coplanar and xa + yb + zc = 0, then x = y = z = 0. Use this to compare coefficients.

### C. Planes

**Plane: ax + by + cz + d = 0, with normal n = (a, b, c).**

- **Distance from (x₁, y₁, z₁) to the plane:** |ax₁ + by₁ + cz₁ + d|/√(a² + b² + c²). Between parallel planes: |d₁ − d₂|/√(a² + b² + c²).
- **Foot and image.** Let f = ax₁ + by₁ + cz₁ + d and N = a² + b² + c². The **foot** is P − (f/N)·n. The **image** is P − (2f/N)·n.
  - For (1, 2, 3) and x + y + z = 3: f = 3 and N = 3, so the foot is (1, 2, 3) − (1, 1, 1) = **(0, 1, 2)** and the image is **(−1, 0, 1)**.
- **Plane through three points:** take the cross product of two edge vectors as the normal. For (1, 0, 0), (0, 1, 0), (0, 0, 1): the normal is (1, 1, 1), so the plane is **x + y + z = 1**. Intercept form: x/a + y/b + z/c = 1.
- **Family of planes through the intersection of P₁ = 0 and P₂ = 0:** P₁ + λP₂ = 0. Use this for "plane through a line and a point".
  - **Example (45 seconds).** The plane through the intersection of x + y + z = 6 and 2x + 3y + 4z + 5 = 0 and passing through the origin. P₁(0) = −6 and P₂(0) = 5, so λ = 6/5. Then 5(x + y + z − 6) + 6(2x + 3y + 4z + 5) = 0, which becomes **17x + 23y + 29z = 0** (the constants cancel).
- **Angle between a line (direction d) and a plane (normal n):** sin φ = |d·n|/(|d||n|). Note the **sin**, not cos. The angle between two planes uses their normals: cos θ = |n₁·n₂|/(|n₁||n₂|).
- **Distance from a point to a line** through A with direction d: |AP × d|/|d|.
  - For P(1, 2, 3) and the line through the origin with direction (1, 1, 1): (1, 2, 3) × (1, 1, 1) = (−1, 2, −1), so the distance is √6/√3 = **√2**. Check: the foot is (2, 2, 2) and |(−1, 0, 1)| = √2 ✓.
- **Line through two points** A and B: direction B − A. **Symmetric form:** (x − x₁)/l = (y − y₁)/m = (z − z₁)/n.

### D. Skew lines

**Shortest distance between L₁: r = a₁ + t·b₁ and L₂: r = a₂ + s·b₂:**

**d = |(a₂ − a₁)·(b₁ × b₂)| / |b₁ × b₂|**

- The lines are **coplanar** (intersecting or parallel) when the numerator (the triple product) is 0.
- **If b₁ × b₂ = 0** the lines are parallel. Then use the distance between parallel lines: |(a₂ − a₁) × b|/|b|.
- **Example (about 75 seconds).** L₁: (x − 1)/2 = (y − 2)/3 = (z − 3)/4 and L₂: (x − 2)/3 = (y − 4)/4 = (z − 5)/5.
  - a₂ − a₁ = (1, 2, 2). b₁ × b₂ = (2, 3, 4) × (3, 4, 5) = (15 − 16, 12 − 10, 8 − 9) = (−1, 2, −1).
  - Numerator: (1, 2, 2)·(−1, 2, −1) = −1 + 4 − 2 = 1. Denominator: √6.
  - So the shortest distance is **1/√6**.
- **Point where lines intersect:** equate the parametric coordinates, solve for t and s from two equations, and verify with the third.

### E. Direction cosines and angles

- **Direction cosines (l, m, n)** satisfy **l² + m² + n² = 1**. Direction ratios (a, b, c) are any proportional triple. To normalise, divide by √(a² + b² + c²).
- **Line equally inclined to the axes:** l = m = n = ±1/√3.
- **For a line making angles α, β, γ with the axes:** cos²α + cos²β + cos²γ = 1, and equivalently sin²α + sin²β + sin²γ = 2.
  - A line makes 45° with the x-axis and 60° with the y-axis: cos²γ = 1 − 1/2 − 1/4 = 1/4, so **γ = 60° or 120°**.
- **Angle between lines:** cos θ = |l₁l₂ + m₁m₂ + n₁n₂|.
- **Cube.** The diagonals have directions (1, 1, 1) and (1, 1, −1), so cos θ = 1/3 and the angle between two body diagonals is **cos⁻¹(1/3)**. The angle between a body diagonal and an edge has cos θ = 1/√3.
- **Projection of a segment PQ on a line** with unit direction d̂: |PQ·d̂|.

### F. Vector identity problems

1. **Use the dot product to turn conditions into scalars.** For example, a·b = 0, |a| = 1.
2. **Square both sides** when a magnitude condition is given: |a + b|² = |a|² + 2a·b + |b|².
3. **Expand vector triple products with BAC − CAB**, then compare coefficients of the independent vectors.
4. **Use the scalar triple product** to test coplanarity instead of solving.
5. **Section formula:** the point dividing AB in the ratio m : n has position vector (n·a + m·b)/(m + n). Three points are collinear if AB = λ·AC.

## 3. Ten-second recognition cues

1. Does it ask for the area of a triangle or parallelogram? Use the cross product (A).
2. Does it ask for a vector perpendicular to two vectors, or the normal of a plane? Use the cross product (A, C).
3. Does it say "coplanar", "volume", or give a determinant of vectors? Use the scalar triple product (B).
4. Is there a × (b × c)? Use BAC − CAB (B).
5. Does it ask for the image of a point in a plane or a line? Use f/N (C).
6. Does it say "plane through a line and a point" or "through the intersection of two planes"? Use P₁ + λP₂ (C).
7. Does it ask for the shortest distance between two lines? Use the skew-line formula (D).
8. Is there an angle between a line and a plane? The formula has sin, not cos (C).

## 4. Practice (answers at the end)

1. If |a| = 3, |b| = 4, and a·b = 6, find |a × b|.
2. Find the area of the triangle with vertices (1, 0, 0), (0, 1, 0), (0, 0, 1).
3. If [a b c] = 3, find [a + b, b + c, c + a].
4. Find λ so that (2, −1, 1), (1, 2, −3), (3, λ, 5) are coplanar.
5. Find the image of (1, 2, 3) in the plane x + y + z = 3.
6. Find the shortest distance between (x − 1)/2 = (y − 2)/3 = (z − 3)/4 and (x − 2)/3 = (y − 4)/4 = (z − 5)/5.
7. Find the angle between two body diagonals of a cube.
8. Find the plane through the intersection of x + y + z = 6 and 2x + 3y + 4z + 5 = 0 passing through the origin.
9. Find the distance from (1, 2, 3) to the line through the origin with direction (1, 1, 1).
10. Find the unit vectors perpendicular to both i + j and j + k.
11. A line makes 45° with the x-axis and 60° with the y-axis. Find the angle with the z-axis.
12. Find the volume of the tetrahedron with vertices O, (1, 0, 0), (0, 2, 0), (0, 0, 3).
13. Let a, b, c be unit vectors with a × (b × c) = ½(b + c). Find the angle between a and b.

**Answers:** (1) 6√3. (2) √3/2. (3) 6. (4) −4. (5) (−1, 0, 1). (6) 1/√6. (7) cos⁻¹(1/3). (8) 17x + 23y + 29z = 0. (9) √2. (10) ±(i − j + k)/√3. (11) 60° or 120°. (12) 1. (13) 120°.

## 5. Common traps

- **Cross product order matters.** a × b = −(b × a). A wrong order flips the sign of the triple product and of the normal.
- **Direction ratios are not direction cosines.** Normalise before using l² + m² + n² = 1.
- **Line and plane:** the angle uses **sin φ = |d·n|/(|d||n|)**. The angle between the line and the normal uses cos.
- **Foot vs image:** the foot uses f/N, and the image uses 2f/N.
- **b₁ × b₂ = 0 means the lines are parallel.** The skew-line formula then divides by zero. Use the parallel-lines distance.
- **Four points are coplanar** only if the triple product of the three edge vectors from a common point is zero. Do not use the position vectors alone, unless one of the points is the origin.
- **a × (b × c) ≠ (a × b) × c.** The vector triple product is not associative.
- **(a·b)c is not a(b·c).** They point in different directions.
- **Intersection of lines:** after solving t and s from two equations, always check them in the third. If it fails, the lines are skew.
- **Normal of a plane** comes straight from the coefficients (a, b, c). A line's direction is not the plane's normal unless the line is perpendicular to the plane.
