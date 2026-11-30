# ⚙️ Chapter 9: Differential Equations — Confidence Revision Sheet

> **NCERT Book File:** `lemh203.pdf` *(Formation of DE is REMOVED!)*  
> **Board Weightage:** **4–6 Marks** (1–2 Order/Degree MCQs + one **3/5-mark Linear DE or Homogeneous DE**!)  
> **CUET Weightage:** **3–4 MCQs (15–20 marks)** — Order & Degree, Integrating Factor (`I.F.`), Variable Separable!  
> **Amol's Anxiety Fix:** Even though this is Chapter 9, **it is one of the easiest chapters in Calculus!** Order & Degree takes 5 seconds, and **Linear DE (`dy/dx + Py = Q`)** is a fixed 4-step mechanical recipe!

---

## 🧠 1. Plain-English Core Concepts

### 1. Order & Degree (`Ex 9.1`) — Free 1–2 Marks!
- **Order:** Simply the **highest derivative** in the equation (`y'` = 1, `y''` = 2, `y'''` = 3).
- **Degree:** The **power (exponent)** of that highest derivative — **ONLY AFTER**:
  1. Removing any fractions/square roots on derivatives (e.g., `(d²y/dx²)^(1/2)` → square both sides!).
  2. Checking it's a **clean polynomial in `y', y'', ...`**!
  - **CRITICAL TRAP:** If ANY derivative is trapped inside `sin(dy/dx)`, `cos(y'')`, `e^(y')`, or `log(y')`, then **Order is defined, but Degree is NOT DEFINED**! *(Ex 9.1 Q11!)*

### 2. Three Ways to Solve a 1st-Order Differential Equation

| Type | How to Spot It | Recipe |
| :--- | :--- | :--- |
| **Type 1: Variable Separable** (`Ex 9.3`) | You can push all `y`-stuff to `dy` and all `x`-stuff to `dx`! | Separate: `f(y) dy = g(x) dx` → Integrate both sides + `C`! |
| **Type 2: Homogeneous** (`Ex 9.4`) | Every term has the **same total degree** in `x` & `y` (e.g. `x² + xy`, `x - y`, or `sin(y/x)`). | Put **`y = v x`** ⇒ `dy/dx = v + x(dv/dx)` → simplifies to Variable Separable in `v` and `x`! |
| **Type 3: Linear DE** (`Ex 9.5`) ⭐ | **`dy/dx + P(x) y = Q(x)`** *(Notice `y` and `dy/dx` only appear to power `1`, never `y²`!)* | 1. Find `P` and `Q`<br>2. **`I.F. = e^(∫ P dx)`**<br>3. **`y · (I.F.) = ∫ (Q · I.F.) dx + C`** |

*(Backup Type 3B: Sometimes `x` is alone instead of `y`! Then write **`dx/dy + P₁(y) x = Q₁(y)`** with `I.F. = e^(∫ P₁ dy)` and `x · (I.F.) = ∫ (Q₁ · I.F.) dy + C` — e.g., Ex 9.5 Q10–12 & Example 22!)*

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find order and degree"** | Spot highest derivative = Order. Check for `sin(y')` / `e^(y')` (if yes → Degree Not Defined!). Clear roots/fractions → read power of highest derivative! |
| **"Solve `dy/dx = (1 + y²)/(1 + x²)`"** (`Ex 9.3 Q5`) | Separate immediately: `dy/(1 + y²) = dx/(1 + x²)` → `tan⁻¹y = tan⁻¹x + C`! |
| **"Find particular solution given `y = 0` when `x = 1`"** | Solve for `+ C` normally first, then plug `x = 1, y = 0` to find the exact number for `C`, and rewrite the equation! |
| **"Solve `x² dy + (xy + y²) dx = 0`"** (`Ex 9.4`) | Every term has power `2` (`x²`, `xy`, `y²`) → **Homogeneous!** Write `dy/dx = -(xy + y²)/x²` and put `y = vx`! |
| **"Solve `cos²x (dy/dx) + y = tan x`"** (`Ex 9.5 Q5`) | **Divide by `cos²x` FIRST** so `dy/dx` is clean: `dy/dx + (sec²x) y = tan x sec²x`! Now `P = sec²x`, `I.F. = e^(tan x)`! |
| **"See `tan⁻¹y - x` or `(x + 3y²) dy/dx = y`"** (`Ex 9.5 Q12`, `Ex 22`) | Flip it to **`dx/dy + P₁x = Q₁`**! |

---

## 📝 3. Board Step-Marking Blueprint (The Guaranteed Linear DE 5-Marker!)

**Question (NCERT Ex 9.5 Q6):** Solve `x (dy/dx) + 2y = x² log x`.
1. **Convert to Standard Form (`1 mark`):** Divide by `x`:  
   `dy/dx + (2/x) y = x log x`.  
   Compare with `dy/dx + Py = Q`: **`P = 2/x`**, **`Q = x log x`**.
2. **Find Integrating Factor `I.F.` (`1.5 marks`):**  
   `I.F. = e^(∫ (2/x) dx) = e^(2 log x) = e^(log x²) =` **`x²`**. *(Remember: `e^(log f(x)) = f(x)`!)*
3. **Write Solution Formula & Integrate (`2 marks`):**  
   `y · x² = ∫ (x log x) · x² dx + C = ∫ x³ log x dx + C`.  
   Integrate by parts (`u = log x`, `v = x³`):  
   `y x² = (log x)(x⁴/4) - ∫ (1/x)(x⁴/4) dx + C = (x⁴ log x)/4 - x⁴/16 + C`.
4. **Final Clean Form (`0.5 mark`):** `y = (x²/4) log x - x²/16 + C x⁻²`.

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **The `e^(k log x)` Simplifier (Used in 80% of I.F. MCQs!):**
   - `e^(log x) = x`
   - `e^(2 log x) = e^(log x²) = x²`
   - `e^(-log x) = e^(log x⁻¹) = 1/x`
   - `e^(½ log(1 + x²)) = √(1 + x²)`
   - **Never leave `e^(log ...)` unsimplified in an MCQ!**
2. **Order & Degree 3-Second Rules:**
   - Look at `Ex 9.1 Q11`: `(d²y/dx²)³ + (dy/dx)² + sin(dy/dx) + 1 = 0` → Order = **`2`**, Degree = **`Not defined`** (because `sin(dy/dx)`!).
   - Look at `d²y/dx² = ∛(1 + (dy/dx)²)` → Cube both sides → `(d²y/dx²)³ = 1 + (dy/dx)²` → Order = **`2`**, Degree = **`3`**!
3. **Number of Arbitrary Constants:**
   - **General solution** of an `n`-th order DE has **`n`** arbitrary constants (e.g., 3rd order DE → `3` constants).
   - **Particular solution** has **`0`** arbitrary constants! *(CUET favourite 1-marker!)*
4. **I.F.-Only MCQs (`Ex 9.5 Q18–19`):**
   - CUET often asks ONLY for the **Integrating Factor**! Don't solve the whole DE — just clean `dy/dx`, read `P`, and compute `e^(∫ P dx)` in 15 seconds!

---

## ⚠️ 5. Top 5 Mistake Traps to Avoid

1. **Forgetting to make coefficient of `dy/dx` equal to `1` before reading `P`:** In `x(dy/dx) + 2y = x²`, `P` is **`2/x`**, NOT `2`!
2. **Writing `e^(-log x) = -x`:** WRONG! Bring `-1` inside the log as a power first: `e^(log x⁻¹) =` **`1/x`**!
3. **Saying Degree is `3` when `sin(dy/dx)` is present:** Highest derivative is `y''`, even if `sin` is on `y'`, the *entire equation* is not a polynomial in derivatives ⇒ **Degree is NOT defined!**
4. **Forgetting `+ C`** when integrating, or forgetting to replace `v = y/x` back at the end of a Homogeneous DE!
5. **Confusing `dx/dy` vs `dy/dx`:** Check if `x` appears linearly (`x` to power 1, while `y` has `y²` or `tan⁻¹y`) — if so, flip to `dx/dy + P₁x = Q₁`!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh203.pdf`)

Just **14 questions** cover 95% of Boards & CUET:
- **Ex 9.1:** Q1, Q4, Q6, Q10, Q11, Q12
- **Ex 9.3:** Q1, Q5, Q10, Q11
- **Ex 9.4:** Q1, Q4, Q10
- **Ex 9.5:** Q4, Q5, Q6, Q12, Q13, Q18, Q19 *(plus Example 22)*

---

## 💪 7. 5-Question Confidence Check

1. Find the order and degree of `(d³y/dx³)² + (d²y/dx²)³ + cos(dy/dx) = 0`.
2. Find the Integrating Factor (I.F.) of `x (dy/dx) - y = 2x²` *(Ex 9.5 Q18)*.
3. How many arbitrary constants are in the **particular solution** of a 4th-order differential equation?
4. Solve `dy/dx = (1 + y²) / (1 + x²)`.
5. Solve `dy/dx + y = 1` (`y ≠ 1`).

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. **Order = `3`**, **Degree = `Not defined`** (due to `cos(dy/dx)`!).
2. Divide by `x`: `dy/dx - (1/x)y = 2x`. `P = -1/x`. `I.F. = e^(∫ -1/x dx) = e^(-log x) =` **`1/x`**.
3. **`0`**! (General solution has `4`; particular solution has `0`!)
4. `dy/(1+y²) = dx/(1+x²)` ⇒ **`tan⁻¹y = tan⁻¹x + C`**.
5. `dy/(1 - y) = dx` ⇒ `-log|1 - y| = x + C` (or `y = 1 - A e⁻ˣ`).

</details>
