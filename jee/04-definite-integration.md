# Definite Integration: the 2-minute toolkit

Most definite integrals that look impossible are designed around one property. If you spot that property in about 10 seconds, the computation shrinks to a line or two.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Integrals over [0, a] with sin/cos/eˣ combinations that have no clean antiderivative | Students attempt integration directly | 5+ min (or never) |
| B. Integrals over [−a, a] | Not noticing odd/even parts | 3–4 min |
| C. Integrals of \|f\|, [x], or {x} | Splitting at every breakpoint | 3–4 min |
| D. Limits of sums, lim Σ f(k/n) | Trying to evaluate the sum first | 4 min |
| E. sinᵐx cosⁿx over 0 to π/2 | Reduction formulas | 3–4 min |
| F. d/dx of an integral, or limits like (∫₀ˣ …)/xⁿ | Attempting to integrate first | 3 min |
| G. Integrals involving an inverse function or a functional equation | Finding f explicitly | 3–4 min |

## 2. The fast method for each type

### A. King's property: the first thing to try

**∫ₐᵇ f(x)dx = ∫ₐᵇ f(a+b−x)dx**. Add the original to the transformed one: 2I = ∫(f(x) + f(a+b−x))dx. Often the sum simplifies.

Cues for A:

- sin x and cos x swapped, as in sinⁿx/(sinⁿx + cosⁿx): the answer is **(b−a)/2** for any n over [0, π/2], giving π/4 (the same holds for tan, cot, sec, cosec pairs).
- A bare x multiplying a function of sin x over [0, π]: **∫₀^π x·f(sin x)dx = (π/2)∫₀^π f(sin x)dx**.
- Combinations such as ln(1 + tan x) over [0, π/4].

**Example 1 (about 60 seconds).** Evaluate ∫₀^π x sin x/(1 + cos²x) dx.

- Apply the cue: I = (π/2)∫₀^π sin x/(1 + cos²x) dx.
- With u = cos x, the integral is [−tan⁻¹(cos x)] from 0 to π = π/4 + π/4 = π/2.
- So **I = π²/4**.

**Example 2.** Evaluate ∫₀^{π/4} ln(1 + tan x) dx.

- Replace x with π/4 − x: 1 + tan(π/4 − x) = 2/(1 + tan x).
- So 2I = ∫₀^{π/4} ln 2 dx = (π/4)ln 2, giving **I = (π/8)ln 2**.

### B. Symmetric limits [−a, a]

- f odd: the integral is **0**. f even: the integral is **2∫₀ᵃ f**.
- If f is neither, use **∫₋ₐᵃ f(x)dx = ∫₀ᵃ [f(x) + f(−x)]dx**.
- Cue: the factor 1/(1 + eˣ), 1/(1 + aˣ), or a function of the form f(x)/(1 + aˣ). Then f(x)/(1+aˣ) + f(−x)/(1+a⁻ˣ) simplifies, because 1/(1+eˣ) + 1/(1+e⁻ˣ) = 1.

**Example (30 seconds).** Evaluate ∫ from −π/2 to π/2 of sin²x/(1 + eˣ) dx.

- f(x) + f(−x) = sin²x·[1/(1+eˣ) + 1/(1+e⁻ˣ)] = sin²x.
- So I = ∫₀^{π/2} sin²x dx = **π/4**.

Check parity term by term, for example x³, x cos x, and tan⁵x are all odd. The integral ∫ from −π/2 to π/2 of (x³ + x cos x + tan⁵x + 1) dx = ∫ 1 dx = **π**.

### C. Periodic, modulus, floor, fractional part

- If f has period T: **∫₀^{nT} f = n∫₀^T f**. For |sin x| or |cos x|, T = π: **∫₀^{nπ}|sin x|dx = 2n**.
- **∫₀ⁿ {x} dx = n/2**. For [x]: ∫₀ⁿ [x]dx = n(n−1)/2.
- **Use area for modulus or semicircles**: ∫₀^a √(a² − x²)dx = πa²/4. For |x − c| over an interval, draw a triangle.
- Split only at the points where the expression inside changes sign.

### D. Sums as integrals

**lim (1/n) Σ f(k/n) = ∫₀¹ f(x)dx**, with k = 1 to n (or k = 0 to n−1; the limit is the same).

How to apply it:

1. Pull out 1/n so each term looks like f(k/n).
2. The lower limit is the value of k/n for the first k. The upper limit is the value for the last k.

**Example (30 seconds).** Evaluate lim Σ from k = 1 to n of n/(n² + k²).

- n/(n² + k²) = (1/n)·1/(1 + (k/n)²).
- So the limit is ∫₀¹ dx/(1+x²) = **π/4**.

Another form: lim (1/n^{3/2})(√1 + √2 + … + √n) = ∫₀¹ √x dx = **2/3**.

### E. Wallis formula (0 to π/2)

**∫₀^{π/2} sinᵐx cosⁿx dx = [(m−1)(m−3)…][(n−1)(n−3)…] / [(m+n)(m+n−2)…] × K**

- The factors stop at 1 or 2. **K = π/2 if both m and n are even**, otherwise K = 1.
- Check with ∫₀^{π/2} sin⁴x cos²x dx = (3·1)(1) / (6·4·2) × π/2 = **π/32**. (I verified: 3π/16 − 5π/32 = π/32 ✓.)
- ∫₀^{π/2} sin³x cos⁴x dx = (2)(3·1)/(7·5·3·1) = **2/35**. (Check with u = cos x: 1/5 − 1/7 = 2/35 ✓.)
- Extension: over **0 to π**, sinᵐ x with any m doubles the 0-to-π/2 value. For cosⁿx over 0 to π, the integral is **0 if n is odd** and double the value if n is even.

### F. Differentiating under the integral (Leibniz)

**d/dx ∫_{g(x)}^{h(x)} f(t)dt = f(h)·h′ − f(g)·g′**

For a limit of the form (∫₀ˣ f)/xⁿ, apply L'Hôpital to the integral with this rule.

**Example (30 seconds).** Evaluate lim as x → 0 of (1/x³)∫₀ˣ t·ln(1+t) dt.

- Differentiate top and bottom: x·ln(1+x)/(3x²) = ln(1+x)/(3x) → **1/3**.

### G. Inverse functions and functional equations

- **∫ₐᵇ f + ∫_{f(a)}^{f(b)} f⁻¹ = b·f(b) − a·f(a)**. This is the area picture of f and f⁻¹.
  - Example: f(x) = x³ + x, so f(1) = 2. Then ∫₀² f⁻¹ = 1·2 − ∫₀¹(x³+x)dx = 2 − 3/4 = **5/4**.
- If **f(x) + f(a−x) = k**, then ∫₀ᵃ f(x)dx = **ka/2**.

## 3. Ten-second recognition cues

1. Are there sin/cos or similar functions that swap under x → a − x? Use King's property (A).
2. Is there a bare x in the numerator over [0, π]? Use King's property (A).
3. Are the limits symmetric, like [−a, a]? Check odd or even parts, or add f(−x) (B).
4. Is there |·|, [·], or {·}? Use period or area (C).
5. Is there a limit of a sum? Convert it to an integral from 0 to 1 (D).
6. Are there powers of sin and cos over 0 to π/2? Use the Wallis formula (E).
7. Is the limit an integral over xⁿ? Use Leibniz and L'Hôpital (F).

## 4. Practice (answers at the end)

1. Evaluate ∫₀^{π/2} √(sin x)/(√(sin x) + √(cos x)) dx.
2. Evaluate ∫ from −π/2 to π/2 of (x³ + x cos x + tan⁵x + 1) dx.
3. Evaluate ∫₀^{π/2} sin³x cos⁴x dx.
4. Evaluate lim (1/n^{3/2})(√1 + √2 + … + √n).
5. Evaluate ∫₀^{10π} |sin x| dx.
6. Evaluate ∫₀^{π/2} sin⁶x dx.

**Answers:** (1) π/4. (2) π. (3) 2/35. (4) 2/3. (5) 20. (6) 5π/32.

## 5. Common traps

- King's property for [a, b] uses **a + b − x**, not a − x. The a − x form works only for [0, a].
- In the Wallis formula, the π/2 factor appears **only when both** m and n are even.
- When you convert a sum to an integral, check the limits (k/n at the first and last k), not just the shape of the function.
- Never integrate across a discontinuity or a point where |·| changes sign without splitting.
- For [x] and {x} integrals, count the whole units and the leftover piece separately.
