# Differential Equations: the 2-minute toolkit

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Linear DE with an initial condition | Computing IF, then ∫Q·IF, then finding c | 3–4 min |
| B. "Hidden" exact differentials, such as x dy ± y dx | Students try y = vx or the IF method on an ugly equation | 4–5 min |
| C. Substitution types (homogeneous, dy/dx = f(ax+by+c), Bernoulli) | The algebra after the substitution | 3–4 min |
| D. Forming a DE from a family of curves | Eliminating 2 or more constants | 3 min |
| E. Integral equations, such as f(x) = x + ∫₀ˣ f(t)dt | Students don't see that it is a DE | 3 min |
| F. Geometric conditions (tangent, normal, subtangent) | Translating the words into a DE | 3–4 min |

## 2. The fast method for each type

### A. Linear DE: memorise the integrating factors

Write the equation as dy/dx + P·y = Q, then read off the IF straight from P.

| P | IF | P | IF |
|---|---|---|---|
| 1/x | x | tan x | sec x |
| −1/x | 1/x | cot x | sin x |
| k | eᵏˣ | 2x/(1+x²) | 1+x² |
| 1/(x ln x) | ln x | −tan x | cos x |

Then the answer is **y·IF = ∫Q·IF dx + c**. Don't expand anything first. Often **Q·IF is a perfect derivative you can write down by sight**.

**Example (about 75 seconds).** Take x ln x · dy/dx + y = 2 ln x, with y(e) = 0. Find y(e²).

- Divide through: P = 1/(x ln x), so IF = ln x.
- Q·IF = (2/x)·ln x, and ∫ = (ln x)².
- So y ln x = (ln x)² + c. Put x = e, y = 0: 0 = 1 + c, so c = −1.
- At x = e²: 2y = 4 − 1, so **y(e²) = 3/2**.

### B. Hidden exact differentials (the biggest time-saver)

Memorise these. If you see one of the left-hand patterns, you are done.

| Pattern | It equals |
|---|---|
| x dy + y dx | d(xy) |
| (x dy − y dx)/x² | d(y/x) |
| (y dx − x dy)/y² | d(x/y) |
| (x dy − y dx)/(x²+y²) | d(tan⁻¹(y/x)) |
| x dx + y dy | ½ d(x²+y²) |
| (x dy + y dx)/(xy) | d(ln xy) |
| (x dy − y dx)/(xy) | d(ln(y/x)) |
| (xy)ⁿ·(x dy + y dx) | d((xy)ⁿ⁺¹)/(n+1) |

**Example (about 60 seconds).** Take x dy + y dx = x²y² dx, with y(1) = 1. Find y.

- Divide by (xy)²: d(xy)/(xy)² = dx.
- Integrate: −1/(xy) = x + c. Put (1,1): c = −2.
- So 1/(xy) = 2 − x, which gives **y = 1/(x(2−x))**. I verified this by substituting back into the equation.

### C. Substitution types

- **dy/dx = f(ax+by+c).** Put v = ax+by+c. The equation becomes separable at once.
  - Example: dy/dx = (x+y)², y(0) = 0. With v = x+y, v′ = 1+v², so tan⁻¹v = x, and **y = tan x − x**.
- **Homogeneous.** Set y = vx, giving x·dv/dx = f(v) − v, and separate. Don't expand anything before this step.
- **Bernoulli (yⁿ on the right).** Divide by yⁿ and put z = y¹⁻ⁿ. This gives a linear DE.

### D. Forming a DE: differentiate until the constants vanish

- Rule: **order = number of independent constants**.
- Trick: take a log or rearrange *before* differentiating.
  - Family y = a·e^(bx). Take ln: ln y = ln a + bx. Differentiate twice: (ln y)″ = 0, so **y·y″ = (y′)²**. This takes 15 seconds, compared with 2 minutes of elimination.
  - Family y² = 4a(x+b). Differentiate: 2yy′ = 4a. Differentiate again: **y·y″ + (y′)² = 0**.

### E. Integral equations: differentiate

If f(x) = (stuff) + ∫ₐˣ g(t)dt, **differentiate** and use x = a for the initial value.

- f(x) = x + ∫₀ˣ f(t)dt. Then f′ = 1 + f and f(0) = 0, so **f(x) = eˣ − 1**.
- Always recover the initial condition by plugging the lower limit into the original equation.

### F. Geometric conditions: the translation table

| Words | DE |
|---|---|
| slope of the tangent | y′ |
| slope of the normal | −1/y′ |
| tangent meets the x-axis at | x-intercept = x − y/y′ |
| tangent meets the y-axis at | y-intercept = y − xy′ |
| length of the subtangent | \|y/y′\| |
| the point is the midpoint of the intercepted segment | usually reduces to y′ = ±y/x |

### Plug in the options

For an initial-value problem, **check which option satisfies the initial condition**, then **differentiate that option** and check it against the DE. This is often faster than solving.

## 3. Ten-second recognition cues

1. Do you see **x dy ± y dx** with x and y tangled together? Try an exact differential (B).
2. Is the equation linear in y and y′ with functions of x as coefficients? Use the IF table (A).
3. Do you see (ax+by+c) repeated? Put v = ax+by+c (C).
4. Is every term the same total degree? It is homogeneous, so set y = vx (C).
5. Is there an integral with a variable upper limit? Differentiate (E).
6. Does the problem give a family of curves? Differentiate, and take logs first if you can (D).

## 4. Practice (answers at the end)

1. x dy − y dx = x² dx, y(1) = 2. Find y(2).
2. dy/dx + y tan x = sin 2x, y(0) = 0. Find y(π/3).
3. dy/dx = (x+y)², y(0) = 0. Find y(π/4).
4. f(x) = 2 + ∫₁ˣ f(t)/t dt. Find f(3).
5. Find the differential equation of the family y = a·e^(bx).

**Answers:** (1) 6. (2) 1/2. (3) 1 − π/4. (4) 6. (5) y·y″ = (y′)².

## 5. Common traps

- In Q·IF, don't forget the c. Then apply the condition **after** you have the full solution.
- When dividing by y or x, you may lose a constant solution (for example y = 0).
- For "degree", first clear all fractional powers and trig/exponential terms of derivatives. If y′ sits inside sin or e, the degree is **not defined**.
