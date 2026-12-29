# Sequences & Series: the 2-minute toolkit

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. AGP series (arithmetico-geometric), finite or infinite | Students derive S − rS from scratch every time | 3–4 min |
| B. Σ of 1/(k(k+1)(k+2)…) or similar | Partial fractions for every term | 4 min |
| C. Σ of k(k+1)(k+2)…, or Σk², Σk³ combinations | Expanding and using three separate formulas | 3–4 min |
| D. 7 + 77 + 777 + … and similar "digit" series | Finding the general term | 3 min |
| E. AP/GP/HP relations among a, b, c | Algebra with many symbols | 3–4 min |
| F. Recurrence aₙ₊₁ = f(aₙ), or finding Tₙ from Sₙ | Computing term after term | 3–4 min |
| G. Infinite series with n! (e-series) | Not seeing the telescoping or n(n−1) split | 3 min |
| H. Irregular patterns, such as 1² + 2·2² + 3² + 2·4² + … | Fixing the n-th term when the pattern alternates | 4 min |

## 2. The fast method for each type

### A. AGP: use the formula

For the series a, (a+d)r, (a+2d)r², …:

**S∞ = a/(1−r) + dr/(1−r)²**, valid for |r| < 1.

**Example (40 seconds).** Take 1 + 4/5 + 7/25 + 10/125 + …

- a = 1, d = 3, r = 1/5.
- S = 1/(4/5) + 3(1/5)/(16/25) = 5/4 + 15/16 = **35/16**.
- Numeric check: the partial sums approach 2.1875 = 35/16 ✓.

Special case: **Σ k·xᵏ = x/(1−x)²**. For example, Σ k/2ᵏ = (1/2)/(1/4) = 2.

### B. Telescoping with consecutive factors

For r+1 consecutive factors in the denominator:

**1/[k(k+1)…(k+r)] = (1/r)·[ 1/(k…(k+r−1)) − 1/((k+1)…(k+r)) ]**

The sum is then just the first term minus the last.

**Example.** Σ from k = 1 to n of 1/(k(k+1)(k+2)) = ½[1/2 − 1/((n+1)(n+2))].

- Check n = 1: ½[1/2 − 1/6] = 1/6 ✓.
- For n = 10: ½[1/2 − 1/132] = **65/264**. For n → ∞: **1/4**.
- For four factors, the infinite sum is (1/3)·(1/(1·2·3)) = **1/18**.

For √ terms, rationalise: 1/(√k + √(k+1)) = √(k+1) − √k, which telescopes.

### C. Sums of products of consecutive integers: the "n(n+1)…" rule

**Σ k(k+1)…(k+r−1) = n(n+1)…(n+r)/(r+1)**

| Series | Sum |
|---|---|
| Σ k(k+1) | n(n+1)(n+2)/3 |
| Σ k(k+1)(k+2) | n(n+1)(n+2)(n+3)/4 |
| Σ k(k+1)(k+2)(k+3) | n(n+1)(n+2)(n+3)(n+4)/5 |

- **Example:** 1·2 + 2·3 + … + 20·21 = 20·21·22/3 = **3080**. Check: Σk² + Σk = 2870 + 210 = 3080 ✓.
- To handle k², write k² = k(k+1) − k. To handle k³, write k³ = k(k+1)(k+2) − 3k(k+1) + k.
- Standard values: Σk = n(n+1)/2, Σk² = n(n+1)(2n+1)/6, **Σk³ = (Σk)²**, and the sum of the first n odd numbers is n².

### D. Digit series (7 + 77 + 777 + …)

Write each term as (7/9)(10ᵏ − 1). So **Sₙ = (7/81)(10ⁿ⁺¹ − 10 − 9n)**.

- Check n = 1: (7/81)(100 − 10 − 9) = 7 ✓. Check n = 2: (7/81)(1000 − 10 − 18) = 84 ✓.
- The pattern is the same for any digit d: Sₙ = (d/81)(10ⁿ⁺¹ − 10 − 9n).

### E. AP / GP / HP: choose smart values or smart variables

- **Test with numbers.** Use a, b, c = 1, 2, 3 for AP, 1, 2, 4 for GP, and 6, 3, 2 for HP (the reciprocals 1/6, 1/3, 1/2 are in AP).
  - Example: a, b, c in AP, so b + c, c + a, a + b are in? With 1, 2, 3 we get 5, 4, 3, which is an AP ✓.
  - Warning: one test can mislead if two options both fit. Test a second set, such as 2, 5, 8.
- **Smart variables.** For three terms in AP use a−d, a, a+d. For three in GP use a/r, a, ar. For five terms use a−2d, a−d, a, a+d, a+2d.
- **Means.** AM ≥ GM ≥ HM. For two numbers, **GM² = AM × HM**. For a fixed sum, the product is largest when the numbers are equal.
- **Term-index trick.** If the mth term of an AP is 1/n and the nth term is 1/m, then a = d = 1/(mn), so the (mn)th term is **1**.

### F. Recurrences and Tₙ from Sₙ

- **aₙ₊₁ = p·aₙ + q:** find the fixed point L = q/(1−p). Then **aₙ − L = pⁿ⁻¹(a₁ − L)**.
  - Example: a₁ = 1, aₙ₊₁ = 3aₙ + 2. L = −1, so aₙ + 1 = 2·3ⁿ⁻¹, giving **aₙ = 2·3ⁿ⁻¹ − 1** (a₂ = 5 ✓).
- **aₙ₊₁ = aₙ + f(n):** aₙ = a₁ + Σ f(k) (a telescoping sum of differences).
- **Tₙ = Sₙ − Sₙ₋₁** for n ≥ 2, and T₁ = S₁. Remember that T₁ may not fit the general formula.

### G. e-series with n!

Rewrite the numerator so it cancels with the factorial.

- n/(n+1)! = 1/n! − 1/(n+1)!, so **Σ n/(n+1)! = 1**.
- n² = n(n−1) + n, so **Σ n²/n! = e + e = 2e**. Numerically the partial sums give about 5.436 against 2e = 5.4366 ✓.
- n(n−1)/n! = 1/(n−2)!, so **Σ from n = 2 of n(n−1)/n! = e**.

### H. Irregular patterns: compute Sₙ for small n and test the options

**Example.** 1² + 2·2² + 3² + 2·4² + 5² + 2·6² + …, with the sum of n terms for even n.

- n = 2: 1 + 8 = 9. n = 4: 1 + 8 + 9 + 32 = 50.
- The candidate **n(n+1)²/2** gives 2·9/2 = 9 ✓ and 4·25/2 = 50 ✓.
- This took about 40 seconds, because you test the options against two small n values instead of deriving a formula.

## 3. Ten-second recognition cues

1. Does the series have the form (AP term) × (GP term)? Use the AGP formula (A).
2. Is the denominator a product of consecutive integers? Telescope (B).
3. Is the numerator a product of consecutive integers? Use the n(n+1)… rule (C).
4. Are the terms made of repeated digits? Use (d/81)(10ⁿ⁺¹ − 10 − 9n) (D).
5. Does the question ask "which of these are in AP/GP/HP"? Test numbers (E).
6. Is there a recurrence? Find the fixed point (F).
7. Is there n! in the denominator? Split the numerator (G).

## 4. Practice (answers at the end)

1. Find Σ from k = 1 to ∞ of k/2ᵏ.
2. Find the infinite sum Σ 1/(k(k+1)(k+2)(k+3)).
3. Find Σ from k = 1 to n of k(k+1)(k+2)(k+3).
4. a₁ = 2 and aₙ₊₁ = 2aₙ − 1. Find a₁₀.
5. The mth term of an AP is 1/n and the nth term is 1/m. Show that the (mn)th term is 1.
6. Evaluate Σ from n = 1 to ∞ of n²/n!.

**Answers:** (1) 2. (2) 1/18. (3) n(n+1)(n+2)(n+3)(n+4)/5. (4) 513. (5) done above. (6) 2e.

## 5. Common traps

- The AGP and GP infinite-sum formulas need **|r| < 1**.
- Count the number of terms: from k = 1 to n is n terms, but from 10 to 99 is 90 terms.
- A recurrence's fixed point must be found **before** you apply pⁿ⁻¹, otherwise the exponent is off by one.
- When using Tₙ = Sₙ − Sₙ₋₁, check n = 1 separately.
- In a "which are in AP" question, a numeric test that satisfies two options needs a second test set.
