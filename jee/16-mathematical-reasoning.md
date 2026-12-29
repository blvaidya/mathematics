# Mathematical Reasoning: the 2-minute toolkit

**The core idea:** logic questions get long when students build a full truth table with every column. The short route is one of four moves: **force the statement to be false** (to test a tautology, assume the whole thing is false and look for a contradiction), **use the standard equivalences** (convert → into ~p ∨ q, then use De Morgan and distribution), **negate by the rules** (and ↔ or, ∀ ↔ ∃, "if p then q" becomes "p and not q"), or **count rows instead of listing them**. These questions are among the fastest in the paper if you know the rules. Most take under a minute.

## 1. Question types that eat time

| Type | Why it's slow | Typical time |
|---|---|---|
| A. Is the sentence a statement? Truth values of simple and compound statements | Not knowing the criteria | 1–2 min |
| B. Negation of compound statements, implications, and quantifiers | Mixing up "and", "or", "if" | 2 min |
| C. Tautology, contradiction, and equivalence tests | Building a full truth table | 3–4 min |
| D. Simplifying a logical expression | Expanding without a plan | 3 min |
| E. Converse, inverse, contrapositive; necessary and sufficient conditions | Confusing the directions | 2 min |
| F. Counting the number of T's in a truth table | Listing all 2ⁿ rows | 3 min |
| G. Validity of arguments | Not knowing the standard forms | 2–3 min |

## 2. The fast method for each type

### A. Statements and truth values

- A **statement** is a sentence that is **either true or false, but not both**. Questions, commands, exclamations, and open sentences like "x + 3 = 5" (with x unspecified) are **not** statements. Opinions like "roses are beautiful" are not statements either (no definite truth value).
- "2 + 3 = 5" and "Every set is finite" are statements (the first is true, the second false).
- **Truth rules (memorise these five):**

| Operator | Symbol | When it is true |
|---|---|---|
| Negation | ~p | when p is false |
| Conjunction | p ∧ q | **only** when both are true |
| Disjunction | p ∨ q | unless **both** are false |
| Implication | p → q | **false only when p is true and q is false** |
| Biconditional | p ↔ q | when p and q have the same truth value |

- **p → q is true whenever p is false** (the "vacuous" case). This is the most common source of error.
- **If p → q is false**, then p = T and q = F. Then p ∧ q = F, p ∨ q = T, ~p ∨ q = F, q → p = T, and p ↔ q = F.

### B. Negations

| Statement | Negation |
|---|---|
| ~(p ∧ q) | ~p ∨ ~q |
| ~(p ∨ q) | ~p ∧ ~q |
| ~(p → q) | **p ∧ ~q** |
| ~(p ↔ q) | (p ∧ ~q) ∨ (~p ∧ q), which is also p ↔ ~q |
| ~(∀x P(x)) | ∃x ~P(x) |
| ~(∃x P(x)) | ∀x ~P(x) |

**Examples.**

- The negation of "If x is even then x² is even" is **"x is even and x² is not even"**. It is not "If x is even then x² is odd".
- The negation of "For all real x, x² ≥ 0" is **"There is a real x with x² < 0"**.
- The negation of "The sun rises in the east and sets in the west" is "The sun does not rise in the east **or** does not set in the west".
- The negation of "All students passed" is "**Some** student did not pass" (not "No student passed").
- **~(p ∨ q) ∨ (~p ∧ q) ≡ ~p:** the first part is ~p ∧ ~q, so the whole is ~p ∧ (~q ∨ q) = ~p.

### C. Tautology, contradiction, equivalence

- A **tautology** is always true. A **contradiction** is always false. A statement that can be either is a **contingency**.
- **Fast test for a tautology: assume it is false** and look for a contradiction. If none is possible, it is a tautology.
  - **p → (q → p):** for it to be false, p must be T and (q → p) must be F. But q → p is F only when p is F. Contradiction, so it is a **tautology**.
  - **((p → q) ∧ ~q) → ~p** (modus tollens): false needs (p → q) = T, ~q = T, and ~p = F. So p = T and q = F, but then p → q is F. Contradiction, so it is a **tautology**.
  - **(p → q) ∨ (q → p):** false needs both p → q and q → p to be F, which needs p = T, q = F and q = T, p = F. Impossible, so it is a **tautology**.
  - **(p → q) ↔ (~q → ~p)** is a tautology (the contrapositive).
- **Two statements are equivalent** if and only if p ↔ q is a tautology.
- **Standard tautologies:** p ∨ ~p, p → p, (p ∧ q) → p, p → (p ∨ q), and the syllogism ((p → q) ∧ (q → r)) → (p → r). The standard contradiction is p ∧ ~p.

### D. Simplification

**Equivalences to memorise:**

- p → q ≡ ~p ∨ q ≡ ~q → ~p.
- p ↔ q ≡ (p → q) ∧ (q → p) ≡ (p ∧ q) ∨ (~p ∧ ~q).
- **Distribution:** p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r), and p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r).
- **Absorption:** p ∨ (p ∧ q) ≡ p, and p ∧ (p ∨ q) ≡ p.
- **Useful consequences:**
  - **p ∧ (~p ∨ q) ≡ p ∧ q.**
  - **p ∨ (~p ∧ q) ≡ p ∨ q.**
  - (p ∧ ~q) ∨ q ≡ p ∨ q.

**Examples.**

- ~(p → ~q): p → ~q ≡ ~p ∨ ~q, so the negation is **p ∧ q**.
- (p ∧ ~q) ∨ q ∨ (~p ∧ q): the first two parts give p ∨ q, and adding (~p ∧ q) changes nothing, so the answer is **p ∨ q**.
- ~(p ∨ q) ∨ (~p ∧ q) ≡ **~p** (shown above).

### E. Converse, inverse, contrapositive

For the statement **p → q**:

| Form | Statement | Equivalent to the original? |
|---|---|---|
| Converse | q → p | No |
| Inverse | ~p → ~q | No (but it is equivalent to the converse) |
| Contrapositive | ~q → ~p | **Yes** |

**Example.** "If a number is divisible by 6 then it is divisible by 3" is true. Its contrapositive "If a number is not divisible by 3 then it is not divisible by 6" is also true. Its converse "If divisible by 3 then divisible by 6" is **false** (take 9).

**Translating English into logic:**

- **"p only if q"** means p → q. **"p if q"** means q → p. **"p if and only if q"** means p ↔ q.
- **p is a sufficient condition for q** means p → q. **q is a necessary condition for p** means p → q. **Necessary and sufficient** means p ↔ q.
- **"p unless q"** means ~q → p, which is the same as p ∨ q.
- **"Neither p nor q"** means ~p ∧ ~q.
- **"Not both p and q"** means ~(p ∧ q) ≡ ~p ∨ ~q.

### F. Counting the T's in a truth table

With n variables the table has 2ⁿ rows. **Count by reasoning, not by listing.**

- **p → (q ∧ r):** false only when p = T and (q ∧ r) = F. With p = T, there are 4 combinations of q, r, and 3 of them have q ∧ r false. So there are 3 false rows and **5 true rows** out of 8.
- **(p ↔ q) ∧ r:** p ↔ q is true in 2 of the 4 (p, q) combinations, and r must be T. So **2 true rows** out of 8.
- **(p ∨ q) ∧ ~r:** (p ∨ q) is true in 3 of 4, and ~r in 1 of 2. That is 3·1 = **3 true rows** out of 8.
- **Number of different truth-table columns** (distinct Boolean functions) with n variables: **2^(2ⁿ)**. For n = 2 that is **16**, and for n = 3 it is **256**.

### G. Validity of arguments

- **Modus ponens:** p → q and p, therefore q. **Modus tollens:** p → q and ~q, therefore ~p. **Syllogism:** p → q and q → r, therefore p → r.
- **Test:** assume all premises are true and the conclusion is false. If that is impossible, the argument is **valid**.
- **Common fallacies:** affirming the conclusion (p → q and q, therefore p) and denying the hypothesis (p → q and ~p, therefore ~q) are **not** valid.
- "All men are mortal. Socrates is a man. Therefore Socrates is mortal." is valid.

## 3. Ten-second recognition cues

1. Does it ask whether a sentence is a statement? Check for a definite truth value (A).
2. Does it say "negation"? Apply the table. "If … then" becomes "and not" (B).
3. Does it ask whether something is a tautology? Assume it false and look for a contradiction (C).
4. Does it ask for the simplest equivalent form? Use p ∧ (~p ∨ q) ≡ p ∧ q and the other three rules (D).
5. Does it say "converse", "contrapositive", or "necessary"? Use the table in E.
6. Does it ask how many rows are true? Count by reasoning on the false rows (F).
7. Is there a premise-and-conclusion argument? Try to make the premises true and the conclusion false (G).

## 4. Practice (answers at the end)

1. Is p → (q → p) a tautology?
2. Simplify ~(p → ~q).
3. Simplify ~(p ∨ q) ∨ (~p ∧ q).
4. Write the negation of "If x is even then x² is even".
5. Write the negation of "For every real x, x² ≥ 0".
6. Write the contrapositive of "If a number is divisible by 6 then it is divisible by 3".
7. How many true rows has p → (q ∧ r)?
8. Is ((p → q) ∧ ~q) → ~p a tautology?
9. If p → q is false, what is the truth value of p ∨ q? Of q → p?
10. Is (p → q) ∨ (q → p) a tautology?
11. Write the negation of p ↔ q.
12. Which is a statement: "x + 3 = 5" or "2 + 3 = 5"?
13. Simplify (p ∧ ~q) ∨ q ∨ (~p ∧ q).
14. How many different truth-table columns exist for 3 variables?
15. Translate "p only if q" into symbols.

**Answers:** (1) Yes. (2) p ∧ q. (3) ~p. (4) x is even and x² is not even. (5) There is a real x with x² < 0. (6) If a number is not divisible by 3 then it is not divisible by 6. (7) 5 of 8. (8) Yes. (9) p ∨ q is T and q → p is T. (10) Yes. (11) (p ∧ ~q) ∨ (~p ∧ q). (12) "2 + 3 = 5" (the first is an open sentence). (13) p ∨ q. (14) 256. (15) p → q.

## 5. Common traps

- **p → q is true when p is false.** Do not read "if then" as a causal link. The implication is false only for T → F.
- **The negation of "if p then q" is "p and not q"**, not "if p then not q" and not "if not p then not q".
- **De Morgan:** the negation of "and" is "or" (and the reverse). Many students negate each part but keep the connective.
- **Quantifier negation** flips the quantifier **and** negates the predicate. The negation of "all" is "some … not", not "none".
- **Converse and inverse are equivalent to each other** but not to the original. Only the contrapositive is equivalent to the original.
- **"Only if" is the reverse of "if".** "p only if q" is p → q. "p if q" is q → p.
- **"Necessary" and "sufficient" get swapped.** In p → q, p is sufficient and q is necessary.
- **A tautology test by "assume false"** must consider every way for the statement to be false. Check that each branch leads to a contradiction.
- **Not every sentence is a statement.** Questions, commands, and open sentences with a free variable have no truth value.
- **When counting rows,** use 2ⁿ for n variables. A "distinct statement" count is 2^(2ⁿ), not 2ⁿ.
