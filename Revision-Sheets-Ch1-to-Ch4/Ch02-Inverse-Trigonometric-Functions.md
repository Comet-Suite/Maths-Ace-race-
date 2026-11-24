# 📐 Chapter 2: Inverse Trigonometric Functions — Confidence Revision Sheet

> **NCERT Book File:** `lemh102.pdf`  
> **Board Weightage:** Part of **Unit I (8 Marks total with Ch 1)** — usually 1–2 MCQs + one 2-mark or 3-mark simplifying question!  
> **CUET Weightage:** **2–3 MCQs (10–15 marks)** — Domain, Principal Value, and `sin⁻¹(sin x)` traps!  
> **Amol's Anxiety Fix:** Does Trigonometry scare you? Good news: **90% of Chapter 2 doesn't need weird trig identities** — it just needs **ONE range table** and the standard `0°, 30°, 45°, 60°, 90°` table!

---

## 🧠 1. Plain-English Core Concepts

### What is `sin⁻¹(x)`?
- Normal `sin(30°) = 1/2`: You give an **angle**, it gives a **number**.
- Inverse `sin⁻¹(1/2) = 30°` (`π/6`): You give a **number**, it gives back the **angle**!
- **CRITICAL:** `sin⁻¹(x)` is **NOT** `1 / sin(x)`! (`1 / sin x` is `(sin x)⁻¹ = cosec x`.)

### The "Two Teams" Principal Value Trick
Since `sin(30°) = 1/2` AND `sin(150°) = 1/2`, maths creates a **Principal Value Branch** (a strict VIP room of allowed angles) so there is only **ONE** right answer.

Split the 6 functions into **2 simple teams**:

| Team | Functions | Allowed Angles (Range) | What If Input Is Negative? (`-x`) |
| :--- | :--- | :--- | :--- |
| **Team A** *(Right Half of Circle)* | `sin⁻¹x`<br>`cosec⁻¹x`<br>`tan⁻¹x` | `[-π/2, π/2]`<br>`[-π/2, π/2] - {0}`<br>`(-π/2, π/2)` | **Minus just pops outside!**<br>`sin⁻¹(-1/2) = -sin⁻¹(1/2) = -π/6`<br>`tan⁻¹(-1) = -π/4` |
| **Team B** *(Top Half of Circle)* | `cos⁻¹x`<br>`sec⁻¹x`<br>`cot⁻¹x` | `[0, π]`<br>`[0, π] - {π/2}`<br>`(0, π)` | **Subtract from `π`!**<br>`cos⁻¹(-1/2) = π - cos⁻¹(1/2) = π - π/3 = 2π/3`<br>`cot⁻¹(-√3) = π - π/6 = 5π/6` |

### Quick Angle Cheat Table (Radians!)
| Angle | `0` | `π/6` (30°) | `π/4` (45°) | `π/3` (60°) | `π/2` (90°) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`sin`** | `0` | `1/2` | `1/√2` | `√3/2` | `1` |
| **`cos`** | `1` | `√3/2` | `1/√2` | `1/2` | `0` |
| **`tan`** | `0` | `1/√3` | `1` | `√3` | `∞` |

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **Negative inside `sin⁻¹`, `tan⁻¹`, `cosec⁻¹`** | Pull `-` outside: `sin⁻¹(-1/2) = -π/6`. Done! |
| **Negative inside `cos⁻¹`, `sec⁻¹`, `cot⁻¹`** | Do `π - positive angle`: `cos⁻¹(-1/√2) = π - π/4 = 3π/4`. |
| **`sin⁻¹(sin θ)` or `cos⁻¹(cos θ)` where `θ` is OUTSIDE range** | **DO NOT cancel blindly!** Bring `θ` inside the range using `π ± α` or `2π ± α`. *(See Trap #1 below!)* |
| **Domain of `sin⁻¹(2x - 1)` or `cos⁻¹(x² - 4)`** | Sandwich the inside expression between `-1` and `1`: `-1 ≤ inside ≤ 1`, then solve for `x`! |
| **`√(1 - x²)` or `√(a² - x²)`** | Substitute **`x = a sin θ`** (or `a cos θ`). |
| **`√(1 + x²)` or `√(a² + x²)`** | Substitute **`x = a tan θ`**. |
| **`√(x² - 1)` or `√(x² - a²)`** | Substitute **`x = a sec θ`** *(NCERT Example 5)*. |
| **`(1 - cos x) / (1 + cos x)` inside `tan⁻¹√(...)`** | Use `1 - cos x = 2sin²(x/2)` and `1 + cos x = 2cos²(x/2)` ⇒ simplifies to `tan⁻¹(tan(x/2)) = x/2`! *(NCERT Ex 2.2 Q4)* |
| **`(cos x - sin x) / (cos x + sin x)` inside `tan⁻¹`** | Divide numerator & denominator by **`cos x`** ⇒ `tan⁻¹((1 - tan x)/(1 + tan x)) = tan⁻¹(tan(π/4 - x)) = π/4 - x`! *(NCERT Ex 2.2 Q5 & Example 4)* |

---

## 📝 3. Board Step-Marking Blueprints

### Blueprint A: Principal Value Sum (e.g., `tan⁻¹(1) + cos⁻¹(-1/2) + sin⁻¹(-1/2)` — NCERT Ex 2.1 Q11)
1. **Solve each piece separately** and mention its principal value branch:
   - `tan⁻¹(1) = π/4` *(since `π/4 ∈ (-π/2, π/2)`)*
   - `cos⁻¹(-1/2) = π - cos⁻¹(1/2) = π - π/3 = 2π/3` *(since `2π/3 ∈ [0, π]`)*
   - `sin⁻¹(-1/2) = -sin⁻¹(1/2) = -π/6` *(since `-π/6 ∈ [-π/2, π/2]`)*
2. **Add neatly:** `π/4 + 2π/3 - π/6 = (3π + 8π - 2π)/12 = 9π/12 = 3π/4`.

### Blueprint B: Simplest Form (`tan⁻¹(√((1 - cos x)/(1 + cos x)))`, `0 < x < π` — NCERT Ex 2.2 Q4)
1. Write half-angle formulas: `1 - cos x = 2sin²(x/2)` and `1 + cos x = 2cos²(x/2)`.
2. Cancel `2`: `tan⁻¹(√(tan²(x/2)))`.
3. Check interval: `0 < x < π` ⇒ `0 < x/2 < π/2` (1st quadrant, so `tan(x/2) > 0`).
4. Answer: `tan⁻¹(tan(x/2)) = x/2`.

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **The `sin⁻¹(sin θ)` Range-Fix Trick (Guaranteed CUET Question!):**
   - Example: Find `cos⁻¹(cos(13π/6))` *(NCERT Misc Q1)*.
   - `13π/6` is NOT in `[0, π]`. Write `13π/6 = 2π + π/6`. Since `cos(2π + π/6) = cos(π/6)`, answer = **`π/6`**!
   - Example: Find `tan⁻¹(tan(7π/6))` *(NCERT Misc Q2)*.
   - `7π/6` is NOT in `(-π/2, π/2)`. Write `7π/6 = π + π/6`. Since `tan(π + π/6) = tan(π/6)`, answer = **`π/6`**!
   - Example: Find `sin⁻¹(sin(3π/5))`.
   - `3π/5 = 108°` is NOT in `[-90°, 90°]`. Use `sin(π - θ) = sin θ` ⇒ `sin(π - 3π/5) = sin(2π/5)` ⇒ answer = **`2π/5`**!
2. **Option-Check Trick for Equations (`sin⁻¹(1 - x) - 2sin⁻¹x = π/2`, NCERT Misc Q14):**
   - **Never solve algebraically in CUET!** Just plug in the 4 options (`x = 0`, `x = 1/2`, `x = 1`).
   - Test `x = 0`: `sin⁻¹(1) - 2sin⁻¹(0) = π/2 - 0 = π/2` ✅!
   - Test `x = 1/2`: `sin⁻¹(1/2) - 2sin⁻¹(1/2) = -π/6 ≠ π/2` ❌!
   - Answer is **`x = 0`** in 10 seconds!
3. **Triangle Trick for Mixed Functions (e.g., `sin(tan⁻¹ x)`, NCERT Misc Q13):**
   - Put `tan⁻¹x = θ` ⇒ `tan θ = x/1` (Opposite = `x`, Adjacent = `1`, Hypotenuse = `√(1 + x²)`).
   - So `sin θ = Opposite / Hypotenuse = x / √(1 + x²)`! Done in 10 seconds!

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Blindly cancelling `sin⁻¹(sin(2π/3)) = 2π/3`:** WRONG! `2π/3` is outside `[-π/2, π/2]`. Correct answer is `π - 2π/3 = π/3`.
2. **Using `cos⁻¹(-x) = -cos⁻¹x`:** WRONG! `cos⁻¹`, `sec⁻¹`, `cot⁻¹` are **Team B (`π - ...`)**!
3. **Square brackets vs Round brackets in Range MCQs:**
   - `sin⁻¹` & `cos⁻¹` include endpoints **`[ ]`** (`-π/2 ≤ y ≤ π/2`, `0 ≤ y ≤ π`).
   - `tan⁻¹` & `cot⁻¹` exclude endpoints **`( )`** (`-π/2 < y < π/2`, `0 < y < π`).
4. **Forgetting `sin⁻¹x + cos⁻¹x = π/2`:** Whenever a CUET question has `sin⁻¹(...) + cos⁻¹(...)` with the *same* angle/number inside `[-1, 1]`, it instantly collapses to **`π/2`**!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh102.pdf`)

Just **11 questions** lock down the entire chapter:
- **Ex 2.1:** Q1, Q5, Q9, Q11, Q12, Q14
- **Ex 2.2:** Q4, Q5, Q6, Q8
- **Misc Ex:** Q1, Q2, Q13, Q14 *(plus Examples 4 & 5)*

---

## 💪 7. 5-Question Confidence Check

1. Find the principal value of `cos⁻¹(-√3 / 2)`.
2. Find the value of `tan⁻¹(√3) - sec⁻¹(-2)` *(NCERT Ex 2.1 Q14)*.
3. Evaluate `sin(π/3 - sin⁻¹(-1/2))`.
4. Find the domain of `f(x) = sin⁻¹(2x - 3)`.
5. Evaluate `sin⁻¹(sin(5π/6))`.

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. Team B (`π -`): `π - cos⁻¹(√3/2) = π - π/6 = 5π/6`.
2. `tan⁻¹(√3) = π/3`. `sec⁻¹(-2) = π - sec⁻¹(2) = π - π/3 = 2π/3`. So `π/3 - 2π/3 = -π/3`.
3. `sin⁻¹(-1/2) = -π/6`. Inside becomes `π/3 - (-π/6) = π/2`. `sin(π/2) = 1`.
4. `-1 ≤ 2x - 3 ≤ 1` ⇒ `2 ≤ 2x ≤ 4` ⇒ `1 ≤ x ≤ 2`, i.e., **`[1, 2]`**.
5. `5π/6` is outside `[-π/2, π/2]`. `sin(5π/6) = sin(π - π/6) = sin(π/6)` ⇒ answer = **`π/6`**.

</details>
