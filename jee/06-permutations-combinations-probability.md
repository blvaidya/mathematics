# Permutations, Combinations & Probability: the 2-minute toolkit

**The core idea:** most of these questions are slow because students count directly. The short route is one of four moves: **complement** (count what you don't want), **glue or gap** (block or space method), **symmetry** (the answer is a simple fraction of the total), or **a formula for a standard model**. Learn to recognise which move applies in the first 10 seconds.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Equation solutions and distribution of identical items, with limits | Casework on each variable | 4 min |
| B. Arrangements with restrictions (together, never together, rank in dictionary) | Listing the cases | 4 min |
| C. Selection with conditions, geometry counting, groups | Many cases | 4 min |
| D. Digit and number problems | Handling zero and divisibility case by case | 4 min |
| E. Derangement, circular, necklace, onto functions | Not knowing the model | 3 min |
| F. Probability: conditional, Bayes, multiple events | Drawing a large tree | 4–5 min |
| G. Repeated trials, alternating turns, binomial | Summing a long series | 4 min |
| H. Expected value and "symmetry" questions | Computing the full distribution | 3–4 min |

## 2. The fast method for each type

### A. Equations and distributions

**Model table** (the first thing to identify is whether the objects and the boxes are identical or distinct):

| Objects | Boxes | Count |
|---|---|---|
| distinct | distinct, any number allowed | (boxes)^(objects) |
| distinct | distinct, none empty | onto: Σ(−1)ᵏ·C(b, k)·(b − k)ⁿ |
| identical | distinct, any number allowed | C(n + b − 1, b − 1) |
| identical | distinct, each at least 1 | C(n − 1, b − 1) |
| identical | identical | partitions of n (list them) |
| distinct | identical | divide the "distinct boxes" count by b! if all groups have the same size |

**Shifting for lower bounds:** if x ≥ 2, replace x with x′ + 2. The equation x + y + z = 10 becomes x′ + y + z = 8, which gives C(10, 2) = **45**.

**Upper bounds by complement (inclusion–exclusion):**

- Example: x + y + z = 10 with each variable between 0 and 5.
- Total: C(12, 2) = 66. A violation means one variable ≥ 6: shift by 6 to get x′ + y + z = 4, which gives C(6, 2) = 15, times 3 variables = 45. Two violations at once need 12 > 10, so they are impossible.
- Answer: 66 − 45 = **21**. Same pattern for x + y + z = 12 with each ≤ 6: 91 − 3·21 = **28**.

**Product equations:** the number of ordered triples (x, y, z) of positive integers with xyz = 24 = 2³·3. Distribute the three 2's among three variables: C(5, 2) = 10. Distribute the 3: 3 ways. Total **30**.

**Divisors:** for N = p^a·q^b·r^c, the number of divisors is (a+1)(b+1)(c+1). For 360 = 2³·3²·5 that is 4·3·2 = **24**. Ordered pairs (a, b) with ab = 360 and gcd(a, b) = 1: 2³ = **8** (each prime power goes entirely to one side).

### B. Arrangements with restrictions

- **Together:** glue them into one block, arrange the block with the others, then arrange inside the block.
  - 5 boys and 3 girls in a row, girls together: 6!·3! = **4320**.
- **Never together (the gap method):** arrange the others first, then insert the restricted objects in the gaps.
  - Same 5 boys and 3 girls, no two girls adjacent: 5! ways for the boys, 6 gaps, choose and arrange 3 girls in them: P(6, 3) = 120. Total 120·120 = **14400**.
  - 4 boys and 3 girls, no two girls adjacent: 4!·P(5, 3) = 24·60 = **1440**.
- **Repeated letters with no two S together (MISSISSIPPI):**
  - Arrange the 7 non-S letters (M, IIII, PP): 7!/(4!·2!) = 105.
  - They create 8 gaps; choose 4 for the S's: C(8, 4) = 70.
  - Total **7350**.
- **Rank in a dictionary:** go letter by letter. For each position count the smaller unused letters, multiplied by the factorial of the remaining positions.
  - MOTHER (sorted letters E, H, M, O, R, T): before M: 2·5! = 240. Then before O: 2·4! = 48. Then before T: 3·3! = 18. Then before H: 1·2! = 2. Then add 1 for the word itself. Rank = **309**.
  - LEARN (sorted A, E, L, N, R): before L: 2·4! = 48. Then before E: 1·3! = 6. Then before A: 0. Then before R: 1·1! = 1. Plus 1. Rank = **56**.
- **Circular:** n distinct people around a table: (n − 1)!. Two specified people together: 2·(n − 2)!. Two specified people **not** adjacent (7 people): 6! − 2·5! = **480**.

### C. Selection

- **Conditions of the "at least" type: direct or complement, whichever has fewer cases.**
  - Committee of 5 from 6 men and 4 women with at least 2 women. Direct: 120 + 60 + 6 = 186. Complement: 252 − 6 − 60 = **186**.
  - Committee of 4 from 5 men and 4 women with at least one of each: C(9, 4) − C(5, 4) − C(4, 4) = 126 − 5 − 1 = **120**.
- **Geometry counts:**
  - Triangles from n points with m collinear: C(n, 3) − C(m, 3). With 12 points and 5 collinear: 220 − 10 = **210**.
  - Diagonals of an n-gon: n(n − 3)/2.
  - Rectangles in an 8×8 chessboard: C(9, 2)² = **1296**. Squares: Σk² for k = 1 to 8 = **204**.
- **Identical items, "at least one":** from 3 identical apples, 4 identical oranges, and 2 identical pears: (3 + 1)(4 + 1)(2 + 1) − 1 = **59**.
- **Dividing into groups:** 12 distinct people into 3 groups of 4. **Divide by 3! when the groups are the same size and unlabelled.** 12!/((4!)³·3!) = **5775**. If the groups are labelled (A, B, C), do not divide by 3!: 34650.
- **Two groups of 4 from 8 people:** C(8, 4)/2 = **35**.

### D. Digit and number problems

- **Divisible by 4:** the last two digits decide. 4-digit numbers from the digits 1–5 with no repetition: the possible endings are 12, 24, 32, 52, so 4 endings. The first two places are filled from the remaining 3 digits: P(3, 2) = 6. Total **24**.
- **Even numbers with distinct digits, 3-digit:**
  - Last digit 0: 9·8 = 72.
  - Last digit 2, 4, 6, or 8 (4 choices): the first digit cannot be 0 or the last digit, so 8 choices; the middle has 8 choices: 4·8·8 = 256.
  - Total **328**.
- **Sum of all numbers formed from n distinct digits (all used once):** (n − 1)!·(sum of digits)·(11…1, n ones). From 1, 2, 3, 4: 3!·10·1111 = **66660**. From 1, 2, 3: 2!·6·111 = **1332**.
- **If 0 is among the digits:** compute the total as if 0 were an ordinary digit, then subtract the arrangements that start with 0.

### E. Standard models

- **Derangements:** D₁ = 0, D₂ = 1, D₃ = 2, D₄ = 9, D₅ = 44, D₆ = 265. **Exactly r fixed points:** C(n, r)·D_{n−r}.
  - 6 letters with exactly 3 in the right envelope: C(6, 3)·D₃ = 20·2 = **40**.
- **Necklace of n distinct beads:** (n − 1)!/2. For 6 beads: **60**.
- **Onto functions** from a 4-set to a 2-set: 2⁴ − 2 = **14**. 5 distinct balls into 3 distinct boxes with none empty: 3⁵ − 3·2⁵ + 3 = **150**.
- **Identities:** C(n, r) = C(n, n − r). C(n, r) + C(n, r − 1) = C(n + 1, r). r·C(n, r) = n·C(n − 1, r − 1). **If C(n, x) = C(n, y) then x = y or x + y = n.**

### F. Probability: conditional, Bayes, multiple events

- **Conditional probability: shrink the sample space.**
  - Two dice with sum 8: the outcomes are (2,6), (3,5), (4,4), (5,3), (6,2). Probability both are even: **3/5**.
- **Bayes: multiply and normalise.** Do not compute the common denominators.
  - Machines A, B, C make 50%, 30%, 20% of output with defect rates 1%, 2%, 3%. Weights: 0.5·1 : 0.3·2 : 0.2·3 = 5 : 6 : 6. So P(A | defective) = **5/17**. (P(defective) = 0.017.)
  - Urn I has 2 white and 3 black, urn II has 4 white and 1 black. A white ball is drawn. Weights are 2/5 and 4/5, so P(urn II) = **2/3**.
- **At least one:** 1 − P(none). For independent events: P(A ∪ B ∪ C) = 1 − P(A′)P(B′)P(C′).
  - Three shooters hit with probabilities 1/2, 1/3, 1/4. At least one hits: 1 − (1/2)(2/3)(3/4) = **3/4**. Exactly one hits: 1/4 + 1/8 + 1/12 = **11/24**.
- **Dice counts to memorise:** two dice, sum 2…12 has 1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1 ways. Three dice, sum 3…10 has 1, 3, 6, 10, 15, 21, 25, 27 ways (and it is symmetric about 10.5). So three dice give sum 10 with probability 27/216 = **1/8**.
- **Cards:** both cards drawn are aces: C(4, 2)/C(52, 2) = 6/1326 = **1/221**.

### G. Repeated trials and alternating turns

- **Binomial:** P(r successes in n trials) = C(n, r)pʳqⁿ⁻ʳ. Mean = np, variance = npq.
  - 5 coin tosses, at least 3 heads: (10 + 5 + 1)/32 = **1/2**.
- **Symmetry for a fair coin:** in 10 tosses, P(more heads than tails) = (1 − P(equal))/2 = (1 − 252/1024)/2 = **193/512**.
- **Alternating turns (first success wins):** the probability that the first player wins is p/(1 − q₁q₂), where q₁ and q₂ are the failure probabilities.
  - A and B throw a die alternately and the first to get a 6 wins, A starts: (1/6)/(1 − 25/36) = **6/11**.
  - A and B toss a coin alternately and the first head wins, A starts: (1/2)/(1 − 1/4) = **2/3**.

### H. Expectation and symmetry

- **Linearity of expectation** works even when events are dependent. The expected number of fixed points in a random permutation of n objects is **1**, because each position has probability 1/n of being fixed and there are n positions.
- **Symmetry:**
  - In a random arrangement, the probability that A comes before B is **1/2**.
  - Two specified people are adjacent in a random row of n: 2/n. Around a round table: 2/(n − 1). For 7 people around a table: 2/6 = **1/3**.
- **Divisibility by union:** the probability that a number from 1 to 100 is divisible by 2 or 3 is (50 + 33 − 16)/100 = **67/100**.

## 3. Ten-second recognition cues

1. Does the question ask for the number of solutions of x + y + z = n? Use stars and bars with shifts (A).
2. Does a phrase say "together" or "never together"? Glue or gap method (B).
3. Does it say "at least" or "at most"? Check which side has fewer cases, and consider the complement (C).
4. Does it count numbers with digits? Think about the last digit, and handle 0 separately (D).
5. Does the question mention wrong envelopes or exactly r fixed points? Derangements (E).
6. Is there a "given that" or "it turned out that"? Shrink the sample space, or use Bayes with weights (F).
7. Does the first success win an alternating game? p/(1 − q₁q₂) (G).
8. Is there a symmetry between two objects? The answer is probably a simple fraction (H).

## 4. Practice (answers at the end)

1. 4 boys and 3 girls in a row, no two girls adjacent. Count the arrangements.
2. Count the non-negative solutions of x + y + z = 12 with each ≤ 6.
3. Find the rank of LEARN in the dictionary of its letters.
4. 8 people are split into two unlabelled groups of 4. How many ways?
5. A and B toss a coin alternately and the first head wins. A starts. Find P(A wins).
6. Urn I has 2 white and 3 black balls, urn II has 4 white and 1 black. An urn is chosen at random and a white ball is drawn. Find P(urn II).
7. In 10 tosses of a fair coin, find P(more heads than tails).
8. Three dice are thrown. Find P(sum = 10).
9. How many 3-digit even numbers with distinct digits exist?
10. Find the sum of all 4-digit numbers formed using the digits 1, 2, 3, 4 once each.
11. Find the expected number of fixed points in a random permutation of n objects.
12. Count the triangles formed by 12 points where 5 are collinear.

**Answers:** (1) 1440. (2) 28. (3) 56. (4) 35. (5) 2/3. (6) 2/3. (7) 193/512. (8) 1/8. (9) 328. (10) 66660. (11) 1. (12) 210.

## 5. Common traps

- **Order matters or not:** ask whether swapping two chosen objects gives a different outcome.
- **"Identical" vs "distinct":** reread the problem for the word "different" or "identical".
- **Zero in the first place** for digit problems. Check every case.
- **Dividing by k!** for equal-size unlabelled groups. Do not divide when the groups differ in size or have labels.
- **Overcounting when you choose first and then arrange.** For example, choosing "the pair first, then the rest" can count the same committee twice. Prefer a direct count or the complement.
- **The gap method:** do not forget to arrange the restricted objects among themselves after you choose their gaps. Also do not forget the two end gaps.
- **P(A | B) ≠ P(B | A).** Check which event is the condition.
- **Independence is not automatic.** Without replacement, successive draws are dependent.
- **Circular arrangements:** a seating with a fixed head position is linear, not circular. Count (n − 1)! only when rotations are the same arrangement.
