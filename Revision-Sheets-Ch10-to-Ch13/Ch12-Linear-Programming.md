# 📊 Chapter 12: Linear Programming (LPP) — Confidence Revision Sheet

> **NCERT Book File:** `lemh206.pdf` *(Only **12 pages**, ONLY **1 Exercise**!)*  
> **Board Weightage:** **Unit V = 5 Guaranteed Marks!** *(Usually 1 full 3-mark/5-mark graph question OR 2 MCQs + 3-marker)*  
> **CUET Weightage:** **2–3 MCQs (10–15 marks)** — Corner points, Optimal value, Feasible vs Unbounded region!  
> **Amol's Anxiety Fix:** **This is the EASIEST 5 marks in the entire Class 12 Maths syllabus.** There are zero tricky formulas, zero Calculus, zero Trig. It's literally drawing 2 straight lines on a graph paper (just like Class 10!) and testing 3–4 corner points in a tiny table!

---

## 🧠 1. Plain-English Core Concepts

Imagine you run a small bakery making **Cakes (`x`)** and **Cookies (`y`)**:
- **Objective Function (`Z = ax + by`):** Your **Profit** (Maximise `Z`) or **Cost** (Minimise `Z`).
- **Constraints:** Your limits! (e.g., `x + 2y ≤ 8` means you only have 8 kg of flour).
- **Non-Negative Constraints (`x ≥ 0, y ≥ 0`):** You can't bake `-2` cakes! This ALWAYS keeps your graph in the **1st Quadrant** (top-right).
- **Feasible Region:** The **shaded overlapping zone** that satisfies ALL rules at once.
- **Corner Point Theorem:** You don't have to test infinite points inside the shaded zone — the best answer ALWAYS sits at one of the **sharp corners (vertices)**!

---

## 🎯 2. The Foolproof 5-Step Board Recipe (Never Lose a Mark!)

Every single LPP question in NCERT (`Ex 12.1`) uses these exact 5 steps:

1. **Step 1 — Find 2 Points for Each Line:**  
   Replace `≤` or `≥` with `=`. Put `x = 0` to find `y`, then put `y = 0` to find `x`.  
   *(Example: For `x + 2y = 8` → points are `(0, 4)` and `(8, 0)`.)*
2. **Step 2 — Draw Lines & Shade using the `(0, 0)` Test:**  
   Plug `(0, 0)` into the **original inequality**:
   - If **TRUE** (e.g., `0 + 0 ≤ 8` ✅): Shade **TOWARDS** the origin `(0, 0)`.
   - If **FALSE** (e.g., `0 + 0 ≥ 6` ❌): Shade **AWAY** from the origin `(0, 0)`.
   - *(What if the line passes THROUGH `(0, 0)`, like `x - 2y ≥ 0` in Ex 12.1 Q7? Plug any other point like `(1, 0)` → `1 - 0 ≥ 0` ✅, so shade towards `(1, 0)`!)*
3. **Step 3 — Find All Corner Points of the Common Shaded Region:**  
   Read the axis intercepts from your graph, and **solve the two intersecting lines simultaneously** for any corner floating in the middle!
4. **Step 4 — Make the Corner Point Table:**
   ```text
   Corner Point    |   Z = 5x + 3y
   --------------------------------
   A (0, 0)        |   0
   B (2, 0)        |   10
   C (20/19, 45/19)|   235/19 = 12.37  <-- Maximum!
   D (0, 3)        |   9
   ```
5. **Step 5 — Check Bounded vs Unbounded!**
   - **If Bounded** (closed box/polygon): The biggest/smallest number in your table IS the final answer. **Done!**
   - **If Unbounded** (open to infinity): Do the **1-Minute Dotted-Line Check** (see below!).

---

## 🔍 3. The Unbounded Region Check (Where Toppers & Smart Students Shine!)

Suppose your shaded region goes off to infinity (unbounded), and your table says Minimum `Z` is `7` at `(2, 1)`:
1. Write the inequality: **`Z < 7`** (for Minimum) or **`Z > M`** (for Maximum).
2. Draw `ax + by = 7` as a **dotted line** on the graph.
3. Check if the half-plane `ax + by < 7` shares ANY point with your shaded feasible region:
   - **NO common point** (strictly outside/disjoint) ⇒ **`7` IS the Minimum!**
   - **Shares common points** (cuts into the shaded area) ⇒ **NO Minimum / NO Maximum exists!** *(NCERT Example 4)*

*(Special Case — **Multiple Optimal Solutions**):* If TWO corners give the exact same max/min `Z` (like `Ex 12.1 Q6` and `Q7`), write: **"Every point on the line segment joining these two corners gives the same optimal value."**

---

## ⚡ 4. CUET 20-Second Shortcut Corner

In CUET MCQs, you don't even have graph paper — and you **don't need it**!

1. **Corner Points Already Given in Question?**
   - Don't draw anything! Just plug the 3–4 corners directly into `Z = ax + by` and pick the max/min! *(10 seconds!)*
2. **Inequalities Given, Asking for Max/Min `Z`?**
   - Test `(0,0)`, `(x-intercept, 0)`, `(0, y-intercept)`, and the intersection of the two lines!
   - **FASTEST FILTER:** Any candidate point `(x, y)` MUST satisfy **ALL** inequalities (`≤`, `≥`, `x≥0, y≥0`). Before checking `Z`, eliminate any option point that violates even ONE constraint!
3. **No Feasible Region (`Ex 12.1 Q10` / `Example 5`):**
   - Look at `x - y ≤ -1` (`y ≥ x + 1`) and `-x + y ≤ 0` (`y ≤ x`). Can `y` be both `≥ x + 1` AND `≤ x`? **IMPOSSIBLE!** Answer: **No feasible solution!**
4. **Always Check Boundary/Corner Theorem:**
   - CUET theoretical MCQ favourite: *"The optimal value of `Z` occurs at ___?"* → **Corner points of the feasible region.**

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Forgetting `x ≥ 0, y ≥ 0`:** Always stay inside the **1st Quadrant**! Never shade below the x-axis or left of the y-axis.
2. **Testing `(0, 0)` on a line that passes through `(0, 0)`:** For `2x - y ≤ 0` (`Ex 12.1 Q8`), `(0, 0)` gives `0 ≤ 0` which tells you NOTHING about which side to shade! Always test `(1, 0)` or `(0, 1)` instead.
3. **Not labelling scale & corner coordinates cleanly on the Board graph:** Examiners check if `(0, 4)`, `(4, 0)`, intersection point, and shaded region `ABCD` are clearly labelled!
4. **Skipping the Dotted-Line Check on Unbounded regions:** Even if the number from your table turns out right, CBSE reserves **1 full mark** for writing the `ax + by < m` check!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh206.pdf`)

There are literally ONLY 10 questions in the whole chapter! Solve these **6 key ones** to master every single case:
- **Ex 12.1:**
  - **Q1** (Basic 1-line Bounded Max)
  - **Q3** (2-line Bounded Max with fractional intersection `(20/19, 45/19)`)
  - **Q4** (Unbounded Min)
  - **Q6** (Unbounded Min occurring at infinitely many points!)
  - **Q7** (Line through origin `x - 2y ≥ 0` + both Min & Max!)
  - **Q10** (No Feasible Region trap!)

---

## 💪 7. 5-Question Confidence Check

1. Maximise `Z = 3x + 4y` subject to `x + y ≤ 4, x ≥ 0, y ≥ 0` *(NCERT Ex 12.1 Q1)*.
2. Corner points of a feasible region are `(0, 0), (5, 0), (3, 4), (0, 5)`. Where does `Z = 4x + 5y` reach its maximum?
3. If `Z = 5x + 10y` attains its minimum at `(60, 0)` and `(40, 20)`, what is its value at the midpoint `(50, 10)`?
4. For the constraint `2x - y ≤ 0`, which side of the line contains `(1, 0)`? Should you shade towards `(1, 0)`?
5. Can `x + y ≤ 2` and `x + y ≥ 5` (`x, y ≥ 0`) have a feasible region?

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. Corners: `(0,0) → 0`, `(4,0) → 12`, `(0,4) → 16`. Max `Z =` **`16`** at `(0, 4)`.
2. Values: `0`, `20`, `12 + 20 = 32`, `25`. Max `Z =` **`32`** at **`(3, 4)`**.
3. `Z(60,0) = 300`, `Z(40,20) = 400`? Wait — if both were equal (say `Z = 5x + 5y`), every point on the segment gives the exact same value; here `Z(50,10) = 250 + 100 = 350`. (In `Ex 12.1 Q7`, Min is `300` at `(60,0)` and Max is `600` at BOTH `(120,0)` and `(60,30)`!)
4. Test `(1, 0)`: `2(1) - 0 = 2 ≤ 0` is **FALSE**! So shade **AWAY** from `(1, 0)` (towards `(0, 1)`).
5. **No!** A number `x + y` cannot be both `≤ 2` and `≥ 5`. **No feasible region.**

</details>
