# Binomial Theorem: the 2-minute toolkit

**The core idea:** most binomial questions are slow because students expand, or add up C(n, r) terms one by one. The short route is one of four moves: **general term plus index matching**, **a generating-function trick** (differentiate, integrate, or substitute a special value of x), **a modular trick** (write the base as a multiple of the modulus ± 1), or **comparing consecutive terms** (ratio method).

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Coefficient, term independent of x, middle term, equal-coefficient conditions | Expanding several terms to find a pattern | 3–4 min |
| B. Sums such as Σ r·C(n, r), Σ C(n, r)², Σ C(n, r)/(r+1) | Writing out the terms | 4–5 min |
| C. Coefficient in a product, or in (1 + x + x²)ⁿ | Multiplying two expansions | 4 min |
| D. Remainder, last digits, divisibility | Computing the power | 3–4 min |
| E. Greatest term, greatest coefficient, ratio of consecutive coefficients | Computing every term | 3–4 min |
| F. Counting terms (rational terms, number of distinct terms) | Listing them | 3 min |
| G. Approximation and comparison of large powers | Doing the arithmetic | 3 min |
| H. Series with a negative or fractional index | Not recognising it as a binomial series | 4–5 min |

## 2. The fast method for each type

### A. General term and index matching

**T₍ᵣ₊₁₎ = C(n, r)·a^(n−r)·b^r** for (a + b)ⁿ. The term number is r + 1, not r.

Procedure (30 seconds):

1. Write T₍ᵣ₊₁₎ with every power of x collected.
2. Set the exponent of x equal to the target. Solve for r.
3. If r is not a whole number from 0 to n, the coefficient is **0**.

**Examples.**

- Term independent of x in (x² + 1/x)⁹: the exponent is 2(9 − r) − r = 18 − 3r. So r = 6, and the term is C(9, 6) = **84**.
- Term independent of x in (2x − 1/x)⁶: the exponent is 6 − 2r, so r = 3. The term is C(6, 3)·2³·(−1)³ = **−160**.
- **Classic equal-coefficient condition.** The coefficient of x⁷ in (ax² + 1/(bx))¹¹ equals the coefficient of x⁻⁷ in (ax − 1/(bx²))¹¹. Find the relation between a and b.
  - First expansion: the exponent is 22 − 3r = 7, so r = 5. The coefficient is C(11, 5)·a⁶·b⁻⁵.
  - Second expansion: the exponent is 11 − 3r = −7, so r = 6. The coefficient is C(11, 6)·a⁵·b⁻⁶ (the sign is (−1)⁶ = +).
  - Since C(11, 5) = C(11, 6), set a⁶b⁻⁵ = a⁵b⁻⁶. So a = 1/b, which gives **ab = 1**.
- **Middle term:** in (a + b)²ⁿ it is T₍ₙ₊₁₎ = C(2n, n)·aⁿbⁿ. If the power is odd (n odd), there are **two** middle terms, T₍(n+1)/2₎ and T₍(n+3)/2₎.

### B. Sums of binomial coefficients

**Memorise this table.** It handles about 90% of questions.

| Sum (r from 0 to n) | Value |
|---|---|
| ΣC(n, r) | 2ⁿ |
| Σ(−1)ʳ·C(n, r) | 0 |
| sum over even r = sum over odd r | 2ⁿ⁻¹ |
| Σ r·C(n, r) | n·2ⁿ⁻¹ |
| Σ r²·C(n, r) | n(n + 1)·2ⁿ⁻² |
| Σ C(n, r)² | C(2n, n) |
| Σ C(n, r)/(r + 1) | (2ⁿ⁺¹ − 1)/(n + 1) |
| Σ (−1)ʳ·C(n, r)/(r + 1) | 1/(n + 1) |
| Σ (r + 1)·C(n, r) | (n + 2)·2ⁿ⁻¹ |

Check of the r² formula with n = 2: 0 + 1·2 + 4·1 = 6, and 2·3·2⁰ = 6 ✓.

**Three reusable techniques:**

1. **Differentiate (1 + x)ⁿ and put x = 1.** This gives Σ r·C(n, r) = n·2ⁿ⁻¹. Differentiate twice for r(r − 1).
2. **Integrate (1 + x)ⁿ from 0 to 1.** This gives Σ C(n, r)/(r + 1) = (2ⁿ⁺¹ − 1)/(n + 1).
3. **Vandermonde:** ΣC(m, r)·C(n, k − r) = C(m + n, k). This is the same as comparing the coefficient of xᵏ in (1 + x)ᵐ(1 + x)ⁿ = (1 + x)ᵐ⁺ⁿ.

**Examples.**

- Σ r·C(10, r) = 10·2⁹ = **5120**.
- Σ C(10, r)² = C(20, 10) = **184756**. Also Σ C(5, r)² = C(10, 5) = **252**.
- Σ C(9, r)/(r + 1) = (2¹⁰ − 1)/10 = **1023/10**.
- Σ (−1)ʳ·C(9, r)/(r + 1) = **1/10**.
- **Hockey stick:** ΣC(k, r) for k = r to n equals C(n + 1, r + 1). So Σ_{k=5}^{10} C(k, 5) = C(11, 6) = **462**. This is also the coefficient of x⁵ in (1 + x)⁵ + (1 + x)⁶ + … + (1 + x)¹⁰.
- **Roots of unity filter** for every third coefficient: C(n, 0) + C(n, 3) + C(n, 6) + … = (2ⁿ + 2cos(nπ/3))/3.
  - n = 6: (64 + 2)/3 = 22, and indeed 1 + 20 + 1 = 22 ✓.
  - n = 3: (8 − 2)/3 = 2, and indeed 1 + 1 = 2 ✓.

### C. Products and (1 + x + x²)ⁿ

- **Combine bases first.** The coefficient of xᵏ in (1 + x)ᵐ(1 + x)ⁿ is C(m + n, k).
- **Term independent of x in (1 + x)ⁿ(1 + 1/x)ⁿ.** It is ΣC(n, r)² = **C(2n, n)**.
- **(1 + x + x²)ⁿ.** Write it as (1 − x³)ⁿ·(1 − x)⁻ⁿ and use the series for (1 − x)⁻ⁿ. Or use the multinomial coefficient n!/(a!·b!·c!).
  - Coefficient of x⁴ in (1 + x + x²)⁵: from (1 − x³)⁵(1 − x)⁻⁵, the coefficient is C(8, 4) − 5·C(5, 4) = 70 − 25 = **45**.
  - Check by the multinomial method: the choices (1 one, 4 x's) give 5, (2 ones, 2 x's, 1 x²) give 30, and (3 ones, 2 x²'s) give 10, total 45 ✓.
- **Sum of all coefficients:** put x = 1. For even-power or odd-power coefficients only: [f(1) ± f(−1)]/2.
  - The sum of the coefficients of (1 + x − 3x²)²¹⁶³ is (−1)²¹⁶³ = **−1**.

### D. Remainders, last digits, divisibility

**Method:** write the base as (multiple of the modulus) ± 1, then expand. Only the first one or two terms survive.

**Examples.**

- **7¹⁰⁰ mod 50:** 7² = 49 = 50 − 1, so 7¹⁰⁰ = (50 − 1)⁵⁰ ≡ **1**. The last two digits are **01**.
- **11²⁵, last two digits:** (10 + 1)²⁵ = 1 + 25·10 + (multiples of 100) = 251, so **51**.
- **2²⁰²⁵ mod 7:** 2³ = 8 = 7 + 1, and 2025 = 3·675, so 8⁶⁷⁵ ≡ 1ⁿ = **1**.
- **Divisibility proof:** 3²ⁿ⁺² − 8n − 9 is divisible by 64 because 9ⁿ⁺¹ = (1 + 8)ⁿ⁺¹ = 1 + 8(n + 1) + 64·(…).
- **Integer and fractional parts (the conjugate trick).** Let (5 + 2√6)ⁿ = I + f with I an integer and 0 < f < 1. The conjugate f′ = (5 − 2√6)ⁿ is also between 0 and 1, and I + f + f′ is an integer, so f + f′ = 1. Then (I + f)(1 − f) = (5 + 2√6)ⁿ(5 − 2√6)ⁿ = **1**.

### E. Greatest term and consecutive-term ratios

- **Ratio of consecutive terms:** T₍ᵣ₊₁₎/Tᵣ = ((n − r + 1)/r)·(b/a).
  - The terms increase while this ratio is above 1. The greatest term is at the first r where it drops below 1.
- For (1 + x)ⁿ, compute m = (n + 1)|x|/(1 + |x|). If m is not an integer, the greatest term is T₍⌊m⌋₊₁₎. If m is an integer, then T_m and T₍ₘ₊₁₎ are equal and both are greatest.
  - Example: (1 + x)¹⁰ at x = 1/2. m = 11·(1/2)/(3/2) = 11/3 = 3.67, so the greatest term is **T₄ = C(10, 3)/2³ = 15**.
- **Greatest coefficient:** the middle one, C(n, n/2) for even n, and two equal ones C(n, (n ± 1)/2) for odd n.
- **Consecutive coefficients in a given ratio.** If C(n, r − 1) : C(n, r) : C(n, r + 1) = 1 : 2 : 3, then:
  - C(n, r)/C(n, r − 1) = (n − r + 1)/r = 2, so n + 1 = 3r.
  - C(n, r + 1)/C(n, r) = (n − r)/(r + 1) = 3/2, so 2n = 5r + 3.
  - Solve: **r = 5, n = 14**. Check: C(14, 4) = 1001, C(14, 5) = 2002, C(14, 6) = 3003 ✓.

### F. Counting terms

- (a + b)ⁿ has **n + 1** terms. (a + b)ⁿ + (a − b)ⁿ has **⌊n/2⌋ + 1** terms (the odd-index terms cancel).
- (x + y + z)ⁿ has **C(n + 2, 2)** terms.
- **Rational terms** in (√2 + ∛3)¹⁰: the term is C(10, r)·2^((10−r)/2)·3^(r/3). It is rational when r is a multiple of 3 and 10 − r is even. So r = 0 and 6, which gives **2** rational terms.

### G. Approximation and comparison

- **Approximation with the first three terms:** (1.01)¹⁰ ≈ 1 + 10(0.01) + 45(0.0001) = **1.1045**.
- **Comparison.** Show 101⁵⁰ > 99⁵⁰ + 100⁵⁰.
  - Write 101⁵⁰ − 99⁵⁰ = (100 + 1)⁵⁰ − (100 − 1)⁵⁰. The even-index terms cancel and the odd-index terms double: 2[50·100⁴⁹ + C(50, 3)·100⁴⁷ + …].
  - The first term alone is 100·100⁴⁹ = 100⁵⁰, and the remaining terms are positive, so 101⁵⁰ − 99⁵⁰ > 100⁵⁰ ✓.

### H. Negative and fractional index: the binomial series (|x| < 1)

- (1 − x)⁻¹ = 1 + x + x² + …
- (1 − x)⁻² = Σ (k + 1)xᵏ. (1 + x)⁻² = Σ (−1)ᵏ(k + 1)xᵏ.
- **(1 − x)⁻ⁿ** has coefficient of xᵏ equal to C(k + n − 1, n − 1). For example, the coefficient of x⁵ in (1 − x)⁻³ is C(7, 2) = **21**.
- (1 + x)^(1/2) = 1 + x/2 − x²/8 + x³/16 − …

**Recognising a hidden binomial series (60 seconds).** Evaluate S = 1 + 1/4 + (1·3)/(4·8) + (1·3·5)/(4·8·12) + …

- Compare with (1 − x)⁻ᵖ = 1 + p·x + p(p + 1)x²/2! + p(p + 1)(p + 2)x³/3! + …
- First term: p·x = 1/4. Second term: p(p + 1)x²/2 = 3/32. Dividing, (p + 1)x/2 = 3/8, so (p + 1)x = 3/4.
- Subtracting, x = 1/2, and then p = 1/2.
- **S = (1 − 1/2)^(−1/2) = √2.**
- Check the third term: p(p + 1)(p + 2)x³/3! = (1/2)(3/2)(5/2)(1/8)/6 = 15/384, and the given term is 15/384 ✓.

## 3. Ten-second recognition cues

1. Does the question ask for a coefficient or a term independent of x? Use the general term and solve for r (A).
2. Is there a sum with r, r², 1/(r + 1), or C(n, r)²? Use the table and the differentiate or integrate trick (B).
3. Does it ask about a product or (1 + x + x²)ⁿ? Combine bases or use (1 − x³)ⁿ(1 − x)⁻ⁿ (C).
4. Does it ask for a remainder or last digits? Write the base as a multiple of the modulus ± 1 (D).
5. Does it say "greatest term" or "coefficients in the ratio"? Use the consecutive-term ratio (E).
6. Is the series infinite with a pattern in the numerators (1·3·5 …)? Match it with (1 − x)⁻ᵖ (H).

## 4. Practice (answers at the end)

1. Find the term independent of x in (2x − 1/x)⁶.
2. Find the last two digits of 11²⁵.
3. Find the remainder when 2²⁰²⁵ is divided by 7.
4. Find the coefficient of x⁴ in (1 + x + x²)⁵.
5. If three consecutive coefficients in the expansion of (1 + x)ⁿ are in the ratio 1 : 2 : 3, find n.
6. Find the greatest term in the expansion of (1 + x)¹⁰ when x = 1/2.
7. How many rational terms are in the expansion of (√2 + ∛3)¹⁰?
8. Find C(6, 0) + C(6, 3) + C(6, 6).
9. Evaluate 1 + 1/4 + (1·3)/(4·8) + (1·3·5)/(4·8·12) + …
10. Find the sum of the coefficients in (1 + x − 3x²)²¹⁶³.
11. Find Σ C(5, r)² for r from 0 to 5.
12. Find Σ(−1)ʳ·C(9, r)/(r + 1) for r from 0 to 9.

**Answers:** (1) −160. (2) 51. (3) 1. (4) 45. (5) 14. (6) T₄ = 15. (7) 2. (8) 22. (9) √2. (10) −1. (11) 252. (12) 1/10.

## 5. Common traps

- **The term number is r + 1.** T₍ᵣ₊₁₎ uses the exponent r on the second term. Many wrong answers come from this off-by-one error.
- **Signs and coefficients inside the bracket.** In (2x − 1/x)⁶ the 2 is raised to a power and the minus sign is raised to a power. Do not forget either.
- **Odd n has two middle terms.** Even n has one.
- **A negative remainder must be converted.** If the leftover is −1, the remainder is the modulus minus 1. For example, 7¹⁰² = (50 − 1)⁵¹ ≡ −1 ≡ **49** (mod 50), not −1.
- **The binomial series for a negative or fractional index** is valid only for |x| < 1. For |x| ≥ 1 it diverges.
- **Σ C(n, r) starts at r = 0.** If the sum starts at r = 1, subtract 1 (or C(n, 0) for the relevant identity).
- **"Greatest term" and "greatest coefficient" are different.** The greatest term depends on x, but the greatest coefficient does not.
