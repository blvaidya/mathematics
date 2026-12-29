# Matrices & Determinants: the 2-minute toolkit

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Aⁿ for a large n (A²⁰²⁵, A¹⁰⁰) | Students multiply A·A·A and hunt for a pattern | 4–5 min |
| B. adj / inverse / determinant chains, such as \|adj(adj A)\| or \|3A⁻¹\| | Computing the matrices instead of using the properties | 3 min |
| C. Polynomial in A, such as A⁴ − 5A² + I, or finding A⁻¹ | Brute-force multiplication | 3–4 min |
| D. System of equations with parameters (λ, μ) | Full row reduction or Cramer's rule | 4 min |
| E. Evaluating a determinant that contains letters | Direct expansion | 3–4 min |
| F. Conceptual: symmetric, skew, orthogonal, A² = I, counting matrices | Trial and error | 2–3 min |

## 2. The fast method for each type

### A. Powers Aⁿ: first identify the pattern (10 seconds)

Compute trace (tr) and determinant (det) for a 2×2. Then match:

| What you see | Result |
|---|---|
| **A² = kA** (this happens when det = 0 for a 2×2, with k = tr) | Aⁿ = kⁿ⁻¹·A |
| **A = I + N** with N² = 0 | Aⁿ = I + nN |
| **A = cI + N** with N² = 0 (this is when tr² = 4·det) | Aⁿ = cⁿI + n·cⁿ⁻¹·N |
| **A² = I** | Aⁿ = I (n even) or A (n odd) |
| **Rotation** [[cos θ, −sin θ],[sin θ, cos θ]] | Aⁿ is the same with nθ |
| **Diagonal or triangular with equal diagonal** | Raise the diagonal to the power. For [[1,1],[0,1]], Aⁿ = [[1,n],[0,1]]. |
| **Rank 1**, A = u·vᵀ | Aⁿ = (vᵀu)ⁿ⁻¹·A |

**Example (about 70 seconds).** Take B = [[3, −1],[1, 1]]. Find B¹⁰.

- tr = 4 and det = 4, so tr² = 4·det. That means there is a repeated eigenvalue 2, so B = 2I + N.
- N = B − 2I = [[1, −1],[1, −1]], and N² = 0.
- B¹⁰ = 2¹⁰I + 10·2⁹·N = 1024I + 5120N.
- **B¹⁰ = [[6144, −5120],[5120, −4096]]**.
- Check: the trace should be 2·2¹⁰ = 2048, and 6144 − 4096 = 2048 ✓. The determinant should be 4¹⁰ = 2²⁰, and the matrix gives 1048576 ✓.

### B. Properties: never compute adj or A⁻¹ explicitly

For an n×n matrix:

| Expression | Result |
|---|---|
| \|kA\| | kⁿ·\|A\| |
| \|adj A\| | \|A\|ⁿ⁻¹ |
| adj(adj A) | \|A\|ⁿ⁻²·A |
| \|adj(adj A)\| | \|A\|⁽ⁿ⁻¹⁾² |
| \|A⁻¹\| | 1/\|A\| |
| adj(AB) | adj B · adj A |
| A·adj A | \|A\|·I |

**Example (30 seconds).** A is 3×3 with |A| = 2. Find |adj(2A)|.

- |2A| = 2³·2 = 16.
- |adj(2A)| = 16² = **256**.

For a **2×2**, adj A is immediate: swap the diagonal entries and negate the off-diagonal ones.

### C. Cayley–Hamilton (2×2): A² = (tr A)·A − (det A)·I

Use it to reduce every higher power to the form (aA + bI).

**Example (about 80 seconds).** Take A = [[1, 2],[3, 4]]. Find A⁴.

- tr = 5 and det = −2, so A² = 5A + 2I.
- A⁴ = (5A + 2I)² = 25A² + 20A + 4I = 25(5A + 2I) + 20A + 4I = **145A + 54I**.
- This gives [[199, 290],[435, 634]]. I checked it by direct squaring of A² = [[7,10],[15,22]] ✓.
- The same equation gives the inverse for free: A⁻¹ = (A − 5I)/2.

### D. Systems with parameters: row-combine to isolate the parameters

Use row combinations that kill x and y so the equation becomes (something)·z = (something).

**Example (45 seconds).** Take x + y + z = 6, x + 2y + 3z = 10, x + 2y + λz = μ.

- R3 − R2 gives **(λ − 3)z = μ − 10**.
- λ ≠ 3: unique solution.
- λ = 3 and μ ≠ 10: no solution.
- λ = 3 and μ = 10: infinitely many solutions.

**Homogeneous system with a "nontrivial solution" condition.** Skip the determinant. Eliminate k between two equations to get the ratio, then use the third equation.

- Example: x + ky + 3z = 0, 3x + ky − 2z = 0, 2x + 3y − 4z = 0. Find xz/y².
- Subtract the first two: 2x − 5z = 0, so x = 5z/2.
- The third equation then gives 5z + 3y − 4z = 0, so y = −z/3.
- xz/y² = (5z²/2) / (z²/9) = **45/2**. (k works out to 33/2, which agrees with the determinant 33 − 2k = 0.)

### E. Determinants with letters

1. **Add all columns to C₁ (or all rows to R₁)**, then factor out the common sum.
2. **Look for a structure**:
   - Rows or columns in AP, or entries like i+j or i·j (3×3 or bigger) mean **det = 0**.
   - Two rows proportional, or a row a combination of others, means **det = 0**.
   - Circulant [[a,b,c],[b,c,a],[c,a,b]] = −(a³ + b³ + c³ − 3abc) = −(a+b+c)(a²+b²+c²−ab−bc−ca).
   - Vandermonde [[1,a,a²],[1,b,b²],[1,c,c²]] = (b−a)(c−a)(c−b).
3. If a, b, c are roots of x³ + px + q = 0, then a + b + c = 0, so the circulant is **0 immediately**.
4. A **skew-symmetric matrix of odd order** has det = 0.

### F. Conceptual shortcuts

- A² = I and A ≠ ±I (2×2) means the eigenvalues are 1 and −1, so **tr A = 0 and det A = −1**.
- (A + I)ⁿ when A² = I: (A+I)² = 2(A+I), so (A+I)ⁿ = 2ⁿ⁻¹(A+I).
- (A+B)² = A² + 2AB + B² **only if AB = BA**.
- Every matrix equals a symmetric part plus a skew part: A = (A+Aᵀ)/2 + (A−Aᵀ)/2.
- A matrix is orthogonal if AAᵀ = I, which gives |A| = ±1.

## 3. Ten-second recognition cues

1. Is there a large power? Compute tr and det first (A).
2. Does the question mention adj, A⁻¹, or kA? Use the formula table and don't compute anything (B).
3. Is there a polynomial in A? Use Cayley–Hamilton (C).
4. Are there λ and μ? Row-combine to isolate them (D).
5. Does the determinant contain a, b, c? Try C₁ → C₁+C₂+C₃ or look for a structure (E).

## 4. Practice (answers at the end)

1. A = [[1, 2],[2, 4]]. Find tr(A¹⁰).
2. A = [[1, 1],[0, 1]]. Find the sum of all entries of A¹⁰⁰.
3. A is 3×3 with |A| = −3. Find |adj(adj A)|.
4. For x + y + z = 5, x + 2y + 3z = 9, x + 3y + λz = μ, find the λ and μ for which there are infinitely many solutions.
5. A is 2×2 with A² = I and A ≠ ±I. Find tr A and det A.
6. If a, b, c are the roots of x³ − 7x + 6 = 0, evaluate [[a,b,c],[b,c,a],[c,a,b]].

**Answers:** (1) 5¹⁰ = 9765625. (2) 102. (3) 81. (4) λ = 5, μ = 13. (5) tr = 0, det = −1. (6) 0, because a+b+c = 0.

## 5. Common traps

- adj(adj A) = |A|ⁿ⁻²·A, **not** |A|·A. The exponent depends on n.
- det(A + B) is **not** det A + det B.
- Cayley–Hamilton for 3×3 has a cubic polynomial, which is longer. Often a structural pattern is faster.
- Scalar factors: k out of a **row** of a determinant gives a factor k, but the matrix kA has k on **all** n rows, so the factor is kⁿ.
