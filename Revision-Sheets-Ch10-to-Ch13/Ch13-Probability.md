# 🎲 Chapter 13: Probability — Confidence Revision Sheet

> **NCERT Book File:** `lemh207.pdf`  
> **Board Weightage:** **Unit VI = 8 Marks!** *(Almost ALWAYS includes a **5-Mark Bayes' Theorem** question + 1–2 short/MCQs!)*  
> **CUET Weightage:** **3–5 MCQs (15–25 marks)** — Conditional Probability, Independent Events, and 1-step Bayes' Theorem!  
> **Amol's Anxiety Fix:** Forget memorizing 10 scary formulas. Class 12 Probability is mostly **common sense + drawing a tiny branching tree**. Once you draw the tree diagram for Bayes' Theorem, you can literally *read* the answer straight off the branches!

---

## 🧠 1. Plain-English Core Concepts

### 1. Conditional Probability `P(E | F)` — "Shrink the Universe!"
Read `P(E | F)` as: **"Probability of `E` happening, GIVEN `F` already happened."**
- Because we *already know* `F` happened, `F` becomes our **new total universe** (the denominator!):
  **`P(E | F) = P(E ∩ F) / P(F)`** *(or simply: `Count(E ∩ F) / Count(F)`!)*
- *Real-Life Example:* You roll a die. Given that the number is **even** (`F = {2, 4, 6}`), what is the chance it's **> 3** (`E = {4, 6}`)?  
  New universe = `{2, 4, 6}` (3 items). Winning items = `{4, 6}` (2 items). Answer = **`2/3`**!

### 2. Multiplication Theorem (Going Step-by-Step)
- Want `A` **AND** `B` to happen one after another? **Multiply!**
- **`P(A ∩ B) = P(A) · P(B | A)`**
- **Without Replacement Trap:** Drawing 2 cards from 52 *without putting the first back*:  
  First card black: `26/52`. Second card black: **`25/51`** *(Total dropped from 52 to 51, black dropped from 26 to 25!)*.

### 3. Independent Events (Don't Confuse With Mutually Exclusive!)
Two events `A` and `B` are **Independent** if one does NOT affect the other (e.g., tossing a coin & rolling a die).
- **The ONLY Test:** **`P(A ∩ B) = P(A) · P(B)`**
- Also if `A, B` are independent: `P(A | B) = P(A)` and `P(B | A) = P(B)`.
- **Super Useful Rule:** If `A, B` are independent, then `A' & B'`, `A & B'`, `A' & B` are **ALSO independent**!
  So **`P(at least one of A, B) = 1 - P(neither) = 1 - P(A') P(B')`**!

### 4. Total Probability & Bayes' Theorem (The Tree-Diagram Magic!)
Whenever a question has **2 stages** — e.g., *"First pick a bag (or person/machine), THEN draw a ball (or test result)"* — draw this 2-step tree:

```text
         P(E1)                  P(A | E1)
Start ---------> [ Bag 1 / E1 ] ---------> Result A  (Branch 1 = P(E1)·P(A|E1))
  |
  |      P(E2)                  P(A | E2)
  +------------> [ Bag 2 / E2 ] ---------> Result A  (Branch 2 = P(E2)·P(A|E2))
```

- **Asking Forward (`Total Probability`):** *"What is the probability the ball drawn is Red?"*  
  Just **add all Red branches**: `P(A) = Branch 1 + Branch 2`.
- **Asking Backward (`Bayes' Theorem`):** *"Given the ball IS Red, what is the probability it came from Bag 1?"*  
  **`P(E₁ | A) = Branch 1 / (Branch 1 + Branch 2)`**!  
  *(Put the **asked branch on TOP**, and the **sum of ALL matching branches on BOTTOM**!)*

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find `P(A | B)` given `P(A), P(B), P(A ∪ B)`"** | First find `P(A ∩ B) = P(A) + P(B) - P(A ∪ B)`, then divide by `P(B)`! |
| **"...if it is KNOWN that..." / "...GIVEN that..."** | That's **Conditional Probability `P(Wanted | Known)`**! Put the "known" event in the denominator. |
| **"Check if `A` and `B` are independent"** | Compute `P(A ∩ B)` and `P(A) · P(B)` separately. Equal? Independent! Not equal? Not independent! |
| **"Find probability that the problem is solved (by at least one)"** | **NEVER** add `P(A) + P(B)`! Do **`1 - P(A' ∩ B') = 1 - (1 - P(A))(1 - P(B))`**! |
| **"...found to be red/defective/six; find probability it came from Bag 1 / Machine A / truth"** | **BAYES' THEOREM!** Define `E₁, E₂` (causes) and `A` (observed result), draw the tree, and use `Branch 1 / (Branch 1 + Branch 2)`. |

---

## 📝 3. Board Step-Marking Blueprint (The Guaranteed 5-Marker!)

**Question (NCERT Ex 13.3 Q2):** Bag I has 4 red, 4 black balls; Bag II has 2 red, 6 black balls. One bag is chosen at random and a ball is drawn, which is found to be red. Find the probability it was drawn from Bag I.

Write these **4 clean blocks** every time:
1. **Define Events (`1 mark`):**  
   Let `E₁` = choosing Bag I, `E₂` = choosing Bag II, `A` = drawing a red ball.
2. **List Branch Probabilities (`1.5 marks`):**  
   - `P(E₁) = 1/2`, `P(E₂) = 1/2`
   - `P(A | E₁) = 4/8 = 1/2`
   - `P(A | E₂) = 2/8 = 1/4`
3. **Write Bayes' Formula (`1 mark`):**  
   `P(E₁ | A) = [ P(E₁) P(A | E₁) ] / [ P(E₁) P(A | E₁) + P(E₂) P(A | E₂) ]`
4. **Substitute & Simplify (`1.5 marks`):**  
   `= [(1/2)(1/2)] / [(1/2)(1/2) + (1/2)(1/4)] = (1/4) / (1/4 + 1/8) = (1/4) / (3/8) =` **`2/3`**.

*(Pro Tip: Keep denominators UN-SIMPLIFIED if they're already matching, e.g. `(1/2)(4/8)` and `(1/2)(2/8)` — the `16` cancels immediately and gives `4 / (4 + 2) = 4/6 = 2/3` with zero fraction headache!)*

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **The "Cancel Equal Priors" Bayes' Shortcut!**
   - If `P(E₁) = P(E₂) = 1/2` (like choosing Bag I or Bag II at random), **they cancel out top and bottom!**
   - Just do: `P(A|E₁) / (P(A|E₁) + P(A|E₂))`!  
   - *Check on Bag problem above:* `(4/8) / (4/8 + 2/8) = 4 / (4 + 2) = 4/6 = 2/3` in **5 seconds!**
2. **Independent ≠ Mutually Exclusive (Classic CUET Theory Trap!):**
   - **Mutually Exclusive:** `P(A ∩ B) = 0` *(Cannot happen together)*.
   - **Independent:** `P(A ∩ B) = P(A) · P(B)` *(If `P(A), P(B) > 0`, they CAN happen together, so two non-zero independent events are NEVER mutually exclusive!)*.
3. **Two-Children Conditional Trap *(NCERT Misc Q2)*:**
   - Sample space `{BB, BG, GB, GG}`.
   - *"At least one is a boy"* ⇒ Universe = `{BB, BG, GB}` (3 cases) ⇒ `P(both boys) =` **`1/3`**!
   - *"Elder child is a boy"* ⇒ Universe = `{BB, BG}` (2 cases) ⇒ `P(both boys) =` **`1/2`**!
   - *(Students always confuse `1/3` and `1/2` — read **"at least one"** vs **"elder"** carefully!)*
4. **Subset / Disjoint `P(B | A)` *(NCERT Misc Q1)*:**
   - If `A ⊂ B`, then `A ∩ B = A` ⇒ `P(B | A) = P(A)/P(A) =` **`1`**.
   - If `A ∩ B = ∅`, then `P(B | A) =` **`0`**.

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Swapping `P(E | F)` and `P(F | E)`:** Remember the vertical bar `|` means **"given that the RIGHT side happened"** — the RIGHT side goes in the **denominator**!
2. **Thinking Independent means `P(A ∩ B) = 0`:** NO! That's Mutually Exclusive. Independent means **`P(A ∩ B) = P(A) · P(B)`**.
3. **Forgetting to write `P(E₁), P(E₂), P(A|E₁), P(A|E₂)` explicitly in Bayes' Theorem:** CBSE deducts marks if events aren't clearly defined before plugging into the formula.
4. **In "Truth/Lie" Bayes' questions *(NCERT Example 21)*:** If a man speaks truth `3/4` of the time and reports a `6`:
   - If it *actually* was `6` (`1/6`), he spoke truth (`3/4`).
   - If it was *NOT* `6` (`5/6`), he **lied** (`1 - 3/4 = 1/4`)! Don't forget `1 - 3/4` on the second branch!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh207.pdf`)

Just **13 questions** make Chapter 13 super solid:
- **Ex 13.1:** Q1, Q3, Q5, Q6(i, ii), Q10
- **Ex 13.2:** Q2, Q8, Q13, Q14, Q16
- **Ex 13.3:** Q1, Q2, Q4, Q6, Q10 *(plus Example 21 — the truth/die classic!)*
- **Misc Ex:** Q1, Q2, Q3, Q12, Q13

---

## 💪 7. 5-Question Confidence Check

1. Given `P(A) = 0.4`, `P(B) = 0.5`, and `P(A ∩ B) = 0.2`. Find `P(A | B)`. Are `A` and `B` independent?
2. A die is thrown twice and the sum of numbers is observed to be `6`. What is the conditional probability that the number `4` appeared at least once?
3. Probability of A solving a problem is `1/2` and B solving it is `1/3` (independently). Find the probability that **at least one** of them solves it.
4. Bag I has 3 red, 4 black balls; Bag II has 5 red, 6 black balls. A bag is picked at random and a red ball is drawn. Find the probability it came from Bag II.
5. If `P(A) + P(B) - P(A ∩ B) = P(A)`, what is `P(A | B)`? *(NCERT Misc Q13)*

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `P(A | B) = 0.2 / 0.5 =` **`0.4`**. Also `P(A) · P(B) = 0.4 × 0.5 = 0.2 = P(A ∩ B)` ⇒ **Yes, independent!**
2. Sum = 6 cases (`F`): `{(1,5), (2,4), (3,3), (4,2), (5,1)}` (5 cases). Those with `4` (`E ∩ F`): `{(2,4), (4,2)}` (2 cases). Answer = **`2/5`**.
3. `1 - P(A')P(B') = 1 - (1 - 1/2)(1 - 1/3) = 1 - (1/2)(2/3) = 1 - 1/3 =` **`2/3`**.
4. Equal priors cancel! `(5/11) / (3/7 + 5/11) = (5/11) / ((33 + 35)/77) = 35 / 68`!
5. From the given equation, `P(B) = P(A ∩ B)` ⇒ `P(A | B) = P(A ∩ B) / P(B) = P(B)/P(B) =` **`1`**!

</details>
