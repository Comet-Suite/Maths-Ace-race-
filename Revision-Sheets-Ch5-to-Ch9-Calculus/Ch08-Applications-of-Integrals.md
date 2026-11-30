# 🟠 Chapter 8: Applications of Integrals — Confidence Revision Sheet

> **NCERT Book File:** `lemh202.pdf` *(ONLY **8 PAGES TOTAL** — Area between two curves is REMOVED!)*  
> **Board Weightage:** **3–5 Marks** *(Almost guaranteed 3-mark or 5-mark Ellipse/Circle/Line area question!)*  
> **CUET Weightage:** **1–2 MCQs (5–10 marks)** — Circle/Ellipse/Line/`|sin x|` area!  
> **Amol's Anxiety Fix:** **START YOUR CALCULUS HERE!** There are literally only **9 questions** in the entire chapter (`Ex 8.1` has 4 + `Misc Ex` has 5!). You can master ALL of Chapter 8 in **one single evening**!

---

## 🧠 1. Plain-English Core Concepts

### 1. What Is Area Under a Curve?
Just draw a rough sketch of the curve, shade the region between the curve and the x-axis from `x = a` to `x = b`, and integrate:
- **Vertical Strip (standing on x-axis):** `Area = ∫[a, b] y dx`
- **Horizontal Strip (resting on y-axis):** `Area = ∫[c, d] x dy`
- **Below x-axis Rule:** Area can NEVER be negative! If a curve dips below the x-axis, take **`| ∫ y dx |`** (put a minus sign in front of the negative piece!).

### 2. The ONLY 4 Shapes You Need to Sketch
1. **Circle `x² + y² = a²`:** Center `(0, 0)`, Radius `a`. Cuts axes at `(±a, 0)` and `(0, ±a)`.  
   - Symmetry: 4 equal quadrants! `Total Area = 4 × ∫[0, a] √(a² - x²) dx`.
2. **Ellipse `x²/a² + y²/b² = 1`:** Center `(0, 0)`. Cuts x-axis at `(±a, 0)` and y-axis at `(0, ±b)`.  
   - Express `y = (b/a) √(a² - x²)`.  
   - Symmetry: 4 equal quadrants! `Total Area = 4 × (b/a) ∫[0, a] √(a² - x²) dx`.
3. **Parabola `y² = 4ax` (or `y = x²`):**
   - `y² = 4ax` opens **Right** (`U` sideways); `x² = 4ay` opens **Up** (`U`).
4. **Straight Line `y = mx + c` (or `y = |x + 3|`):** Find where it hits the x-axis (`y = 0`), split at that point if part goes below the x-axis!

### 3. The ONE Integral Formula You MUST Memorize for Chapter 8
> **`∫ √(a² - x²) dx = (x / 2) √(a² - x²) + (a² / 2) sin⁻¹(x / a)`**

Look how clean it becomes when you plug limits `0` to `a`:
- At `x = a`: `(a/2)(0) + (a²/2) sin⁻¹(1) = (a²/2)(π/2) =` **`πa² / 4`**!
- At `x = 0`: `0 + 0 = 0`!
So **`∫[0, a] √(a² - x²) dx = πa² / 4`** ALWAYS!

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find area of ellipse `x²/16 + y²/9 = 1`"** (`Ex 8.1 Q1`) | Compare with `x²/a² + y²/b² = 1` → `a = 4, b = 3`. Sketch oval, write `Area = 4 × (3/4) ∫[0, 4] √(16 - x²) dx = 12π` sq. units! |
| **"Area in 1st quadrant of circle `x² + y² = 4`, `x = 0` to `x = 2`"** (`Ex 8.1 Q3`) | `a = 2`, 1st quadrant only (NO `4 ×`!). `Area = ∫[0, 2] √(4 - x²) dx = π(2)²/4 = π`! |
| **"Area of `y² = 4x`, y-axis, and `y = 3`"** (`Ex 8.1 Q4`) | Notice limits are **`y = 0` to `y = 3`** and bounded by **y-axis** → use **`∫[0, 3] x dy`** where `x = y²/4`! |
| **"Area bounded by `y = cos x` (or `sin x`) from `0` to `2π`"** (`Example 4` & `Misc Q3`) | Sketch the wave! Split wherever it crosses `0`, take absolute value of each arch (`1 + 2 + 1 = 4`)! |
| **"Area bounded by `y = |x + 3|` or `y = 3x + 2` from `x = a` to `b`"** (`Misc Q2` & `Example 3`) | Find where `y = 0`, split the integral at that `x`-value, take `+` on both pieces! |

---

## 📝 3. Board Step-Marking Blueprint (The Classic 5-Marker!)

**Question (NCERT Ex 8.1 Q1):** Find the area of the region bounded by the ellipse `x²/16 + y²/9 = 1`.
1. **Sketch + Symmetry (`1 mark`):** Draw clean x-y axes, oval passing through `(±4, 0)` and `(0, ±3)`, shade 1st quadrant `OAB`. Write: *"By symmetry, Total Area = 4 × Area(OAB)."*
2. **Express `y` & Set Integral (`1 mark`):** `y = (3/4) √(16 - x²)`, limits `x = 0` to `x = 4`.  
   `Area = 4 × (3/4) ∫[0, 4] √(4² - x²) dx = 3 ∫[0, 4] √(4² - x²) dx`.
3. **Apply Formula & Substitute Limits (`2 marks`):**  
   `= 3 [ (x/2)√(16 - x²) + (16/2) sin⁻¹(x/4) ]₀⁴`  
   `= 3 [ (0 + 8 · π/2) - (0 + 0) ] = 3(4π)`.
4. **Final Answer (`1 mark`):** **`12π` sq. units**. *(Always write "sq. units"!)*

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **Instant Ellipse & Circle Area (3 Seconds!):**
   - Ellipse `x²/a² + y²/b² = 1` ⇒ **`πab`** (`Ex 8.1 Q1`: `π × 4 × 3 = 12π`; `Ex 8.1 Q2`: `π × 2 × 3 = 6π`)!
   - Circle `x² + y² = r²` ⇒ **`πr²`** (1st quadrant = `πr² / 4`).
2. **Wave Symmetry (`|sin x|` or `|cos x|`):**
   - One half-arch (`0` to `π`) of `sin x` has area = **`2`**.
   - So from `0` to `2π`: **2 arches = `4`** (`Example 4`, `Misc Q3`)!
3. **Odd-Function Trap (`Misc Q4` vs `Misc Q5`!):**
   - **TRAP:** *"Find the area bounded by `y = x³`, x-axis, from `x = -2` to `x = 1`."*  
     If you blindly do `∫[-2, 1] x³ dx = 1/4 - 4 = -15/4`, THAT'S WRONG! Area below x-axis (`-2` to `0`) is `| -4 | = +4`, plus (`0` to `1`) `+1/4` = **`17/4`** (`Misc Q4` Option D)!
   - Similarly, `y = x|x|` from `-1` to `1` (`Misc Q5`): `∫[-1, 0] x² dx + ∫[0, 1] x² dx = 1/3 + 1/3 =` **`2/3`** (NOT `0`!).

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Forgetting to split when the curve crosses the x-axis:** Anytime a curve goes below the x-axis (like `x³`, `sin x`, `cos x`, `3x + 2`), integrating straight through cancels positive and negative areas! **ALWAYS split at `y = 0`!**
2. **Skipping the rough diagram in Boards:** CBSE explicitly reserves **0.5–1 mark** for the neat labeled figure!
3. **Writing `x²/16` gives `a = 16`:** Remember it's `a² = 16` ⇒ **`a = 4`** (take square root!).
4. **Mixing up `dx` limits with `dy` limits:** If your integral ends with `dy`, limits MUST be **`y = ...`** (and integrand in terms of `y`)!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh202.pdf`)

Literally ALL **9 exercise questions** + **Examples 1–4** are short and sweet! Start with these **6**:
- **Ex 8.1:** Q1, Q3, Q4 *(plus Example 1 & 2)*
- **Misc Ex:** Q1(i), Q2, Q3, Q4, Q5 *(plus Example 3 & 4)*

---

## 💪 7. 5-Question Confidence Check

1. Find the area enclosed by the ellipse `x²/25 + y²/16 = 1`.
2. Find the area in the 1st quadrant bounded by `x² + y² = 9`, `x = 0`, `x = 3`.
3. Find the area bounded by `y = x²`, `x = 1`, `x = 2`, and the x-axis *(Misc Q1(i))*.
4. Find the area bounded by `y = sin x` between `x = 0` and `x = 2π` *(Misc Q3)*.
5. Find the area bounded by `y² = 4x`, the y-axis, and the line `y = 3` *(Ex 8.1 Q4)*.

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `a = 5, b = 4` ⇒ `πab =` **`20π` sq. units**.
2. `π(3)² / 4 =` **`9π / 4` sq. units**.
3. `∫[1, 2] x² dx = [x³/3]₁² = 8/3 - 1/3 =` **`7/3` sq. units**.
4. `∫[0, π] sin x dx + |∫[π, 2π] sin x dx| = 2 + 2 =` **`4` sq. units**.
5. `∫[0, 3] (y²/4) dy = [y³/12]₀³ = 27/12 =` **`9/4` sq. units**.

</details>
