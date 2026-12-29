# Statistics: the 2-minute toolkit

**The core idea:** statistics questions get long when students recompute the mean and the variance from scratch after every change. The short route is one of four moves: **track Σx and Σx² instead of the individual values** (every change to the data is just an update to these two numbers), **use the transformation rules** (a shift changes the mean but not the variance, a scale of a changes the variance by a²), **use the combined-variance formula with the d² correction**, or **use a standard result** (variance of 1 to n, of an AP, of a binomial). Learn which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Mean and variance after a linear change, or after adding, removing, or replacing observations | Recomputing from the raw data | 3–4 min |
| B. Finding missing observations from the mean and variance | Setting up and solving the equations | 4 min |
| C. Combining two groups | Forgetting the d² correction, or recomputing Σx² | 3–4 min |
| D. Variance of standard sets (1 to n, AP, even numbers) | Listing and computing | 3 min |
| E. Mean deviation about the mean or median | Many absolute values | 3–4 min |
| F. Grouped data: mean, median, mode, missing frequency | Cumulative tables and formula errors | 4–5 min |
| G. Coefficient of variation and consistency | Not knowing the definition | 2 min |
| H. Mean and variance of a probability distribution | Expanding Σ pᵢxᵢ² | 3–4 min |

## 2. The fast method for each type

### A. Linear change, adding, removing, replacing

**Formulas (population version, dividing by n, as used in JEE):**

- **Mean** x̄ = Σx/n. **Variance** σ² = Σx²/n − x̄² = Σ(x − x̄)²/n.
- **Shift:** x → x + k gives mean + k, variance unchanged.
- **Scale and shift:** y = ax + b gives ȳ = a·x̄ + b, σ_y² = a²σ_x², σ_y = |a|σ_x.
- **Assumed mean:** x̄ = a + Σ(x − a)/n, and σ² = Σ(x − a)²/n − [Σ(x − a)/n]².
- **Σ(x − a)² = Σ(x − x̄)² + n(x̄ − a)²**, so Σ(x − a)² is smallest at a = x̄.

**Examples.**

- Mean 10 and variance 4, then y = 3x + 2 has mean **32** and variance **36**.
- **Replacing an observation (about 60 seconds).** Five observations have mean 6 and variance 4. Then Σx = 30 and Σx² = 5(4 + 36) = 200. Replace 8 by 12: Σx = 34 and Σx² = 200 − 64 + 144 = 280. New mean 6.8, new variance 280/5 − 6.8² = 56 − 46.24 = **9.76**.
- **Adding or removing a value equal to the mean** (a useful trick): the mean does not change, and the sum of squared deviations Σ(x − x̄)² = nσ² does not change either.
  - Five observations with mean 6 and variance 4: Σ(x − 6)² = 20. Adding the value 6 gives n = 6 and variance **20/6 = 10/3**.
  - Six observations with mean 5 and variance 2: Σ(x − 5)² = 12. Removing the value 5 gives n = 5 and variance **12/5**.
- **Assumed mean example.** n = 20, Σ(x − 10) = 20, Σ(x − 10)² = 100. Then the mean is 10 + 20/20 = **11** and the variance is 100/20 − 1² = **4**.

### B. Finding missing observations

Use the two sums: Σx = n·x̄ and Σx² = n(σ² + x̄²). Then solve for the unknowns from the sum and the sum of squares.

**Example (60 seconds).** The mean of 5 observations is 4 and the variance is 5.2. Three of them are 1, 2, 6. Find the other two.

- Σx = 20, so the other two sum to 20 − 9 = 11.
- Σx² = 5(5.2 + 16) = 106. The known squares are 1 + 4 + 36 = 41, so the other two squares sum to 65.
- Then 2xy = 11² − 65 = 56, so xy = 28. The numbers are the roots of t² − 11t + 28 = 0: **4 and 7**.

### C. Combining two groups

For groups with sizes n₁, n₂, means x̄₁, x̄₂, and variances σ₁², σ₂²:

- **Combined mean** x̄ = (n₁x̄₁ + n₂x̄₂)/(n₁ + n₂).
- **Combined variance** σ² = [n₁(σ₁² + d₁²) + n₂(σ₂² + d₂²)]/(n₁ + n₂), where **dᵢ = x̄ᵢ − x̄**.
- **Equal sizes:** σ² = (σ₁² + σ₂²)/2 + ((x̄₁ − x̄₂)/2)².

**Example (75 seconds).** Group A has 10 observations with mean 5 and variance 4. Group B has 20 observations with mean 8 and variance 6.

- Combined mean = (50 + 160)/30 = **7**. Then d₁ = −2 and d₂ = 1.
- Combined variance = [10(4 + 4) + 20(6 + 1)]/30 = (80 + 140)/30 = **22/3**.
- Check with sums of squares: Σx² = 10(4 + 25) + 20(6 + 64) = 290 + 1400 = 1690, and 1690/30 − 49 = 22/3 ✓.

### D. Standard sets

- **First n natural numbers:** mean (n + 1)/2, **variance (n² − 1)/12**, Σx² = n(n + 1)(2n + 1)/6.
  - 1 to 10: variance 99/12 = **33/4**.
- **Any AP with common difference d:** variance **d²(n² − 1)/12**.
  - The first n even numbers 2, 4, …, 2n: variance 4(n² − 1)/12 = (n² − 1)/3. For n = 10: **33**.
- **Two values a and b:** variance **((a − b)/2)²**. For 3 and 11: **16**.
- **Largest possible variance** for data in [a, b]: **((b − a)/2)²**, achieved when half of the data is at a and half at b. For data in [0, 10]: **25**.
- **If all values are equal**, the variance is 0.

### E. Mean deviation

- **Mean deviation about a** = (1/n)Σ|x − a|. It is **smallest about the median**.
- For symmetric data, the mean and the median are the same.
- **Example:** 2, 4, 6, 8, 10: mean 6, and MD = (4 + 2 + 0 + 2 + 4)/5 = **12/5**.
- **Example (about the median).** Data 3, 9, 5, 3, 12, 10, 18, 4, 7, 19, 21. Sorted: 3, 3, 4, 5, 7, 9, 10, 12, 18, 19, 21, so the median is 9. Deviations: 6, 6, 5, 4, 2, 0, 1, 3, 9, 10, 12, with sum 58. MD = **58/11**.
- **For two values** a and b, the mean deviation about the mean equals the standard deviation, |a − b|/2.
- MD about the mean ≤ standard deviation.

### F. Grouped data

**Formulas:**

- **Mean** = Σf·m/Σf, with m the class midpoint.
- **Median** = l + ((n/2 − F)/f)·h, with l the lower boundary of the median class, F the cumulative frequency before it, f its frequency, h the class width.
- **Mode** = l + ((f₁ − f₀)/(2f₁ − f₀ − f₂))·h, with f₁ the modal class frequency and f₀, f₂ the frequencies of the classes before and after.
- **Empirical relation:** mode ≈ 3·median − 2·mean.

**Worked example (about 2 minutes).** Classes 0–10, 10–20, 20–30, 30–40, 40–50 with frequencies 5, 8, 15, 16, 6 (n = 50).

- **Median:** n/2 = 25. Cumulative frequencies: 5, 13, 28, so the median class is 20–30 with F = 13 and f = 15. Median = 20 + (25 − 13)/15·10 = **28**.
- **Mode:** the modal class is 30–40 (f₁ = 16, f₀ = 15, f₂ = 6). Mode = 30 + (16 − 15)/(32 − 15 − 6)·10 = **30 + 10/11 = 340/11**.
- **Mean:** midpoints 5, 15, 25, 35, 45 give Σf·m = 25 + 120 + 375 + 560 + 270 = 1350, so the mean is **27**. Check: 3·28 − 2·27 = 30 ≈ 30.9 ✓.

**Finding a missing frequency.** Same classes with frequencies 5, 8, x, 16, 6 and median 28.

- n = 35 + x. 20 + (n/2 − 13)/x·10 = 28 gives (n/2 − 13)/x = 0.8, so (9 + x)/2 = 0.8x and **x = 15**.

**Variance of grouped data:** σ² = Σf·m²/Σf − (mean)². Use the step-deviation method if midpoints are large: u = (m − a)/h, then σ² = h²·σ_u².

### G. Coefficient of variation

**CV = (σ/x̄) × 100%.** The series with the **smaller CV** is more consistent (more uniform).

- Series A with mean 50 and σ = 5 has CV 10%. Series B with mean 60 and σ = 9 has CV 15%. **A is more consistent.**
- CV compares variability across different units or very different means.

### H. Mean and variance of a probability distribution

- **E(X) = Σ pᵢxᵢ, Var(X) = E(X²) − [E(X)]².** For aX + b: E = a·E(X) + b, Var = a²·Var(X).
- **Fair die:** E = 7/2. E(X²) = 91/6. Var = 91/6 − 49/4 = **35/12**.
- **Binomial B(n, p):** mean np and variance npq. For 3 tosses of a fair coin: mean 1.5 and variance 0.75.
- **Finding n and p from the mean and variance:** divide to get q = variance/mean. If the mean is 4 and the variance is 2, then q = 1/2, p = 1/2, and **n = 8**.

## 3. Ten-second recognition cues

1. Does it say "each observation is multiplied or increased"? Use the transformation rules (A).
2. Is one observation replaced, added, or removed? Update Σx and Σx² (A).
3. Is the added or removed value equal to the mean? The sum of squared deviations is unchanged (A).
4. Is the answer a pair of unknown observations? Solve with the sum and the sum of squares (B).
5. Are there two groups? Use the combined formula with d² (C).
6. Does it say "first n natural numbers" or "AP"? Use the standard variance (D).
7. Does it say "mean deviation"? Take the absolute differences, about the specified point (E).
8. Is there a frequency table? Use the median and mode formulas, with the cumulative table (F).
9. Does it ask which series is more consistent? Compare the coefficients of variation (G).

## 4. Practice (answers at the end)

1. Mean 10 and variance 4 for x. Find the mean and variance of y = 3x + 2.
2. Five observations have mean 6 and variance 4. Replace 8 by 12. Find the new variance.
3. The mean of 5 observations is 4 and the variance is 5.2. Three observations are 1, 2, 6. Find the other two.
4. Group A: 10 observations, mean 5, variance 4. Group B: 20 observations, mean 8, variance 6. Find the combined mean and variance.
5. Find the variance of the first 10 even natural numbers.
6. n = 20, Σ(x − 10) = 20, Σ(x − 10)² = 100. Find the mean and the variance.
7. For the grouped data above (frequencies 5, 8, 15, 16, 6), find the median and mode.
8. For the frequencies 5, 8, x, 16, 6 with median 28, find x.
9. Find the mean deviation about the median of 3, 9, 5, 3, 12, 10, 18, 4, 7, 19, 21.
10. Five observations have mean 6 and variance 4. A sixth observation equal to 6 is added. Find the new variance.
11. Series A has mean 50 and σ = 5. Series B has mean 60 and σ = 9. Which is more consistent?
12. A binomial distribution has mean 4 and variance 2. Find n and p.
13. Find the variance of the score on a fair die.
14. What is the largest possible variance for data in [0, 10]?
15. Find the variance of the two numbers 3 and 11.

**Answers:** (1) mean 32, variance 36. (2) 9.76. (3) 4 and 7. (4) mean 7, variance 22/3. (5) 33. (6) mean 11, variance 4. (7) median 28, mode 340/11. (8) 15. (9) 58/11. (10) 10/3. (11) A. (12) n = 8, p = 1/2. (13) 35/12. (14) 25. (15) 16.

## 5. Common traps

- **Population versus sample variance.** JEE uses the population version (divide by n). Do not divide by n − 1.
- **Scaling the data by a multiplies the variance by a²**, not a. A shift does not change the variance at all.
- **Σx² is not (Σx)².** Always compute Σx² = n(σ² + x̄²) from the variance.
- **Combined variance needs the d² terms.** Averaging the two variances is wrong unless the means are equal.
- **When removing or replacing an observation,** update both Σx and Σx², then recompute the mean before computing the variance.
- **Mean deviation uses absolute values** and is measured about a specific point (mean or median). Specify which.
- **Class boundaries.** For inclusive classes like 10–19, 20–29, use boundaries 9.5–19.5, 19.5–29.5 before applying the median or mode formula.
- **The median and mode formulas need equal class widths** and the correct class (median class from cumulative frequency, modal class from the highest frequency).
- **A smaller coefficient of variation means more consistent**, not "smaller standard deviation".
- **Check the empirical relation as a sanity check only.** It is approximate.
