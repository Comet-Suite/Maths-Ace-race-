# 🎢 Chapter 6: Applications of Derivatives — Confidence Revision Sheet

> **NCERT Book File:** `lemh106.pdf` *(Tangents/Normals & Approximations are REMOVED — only 3 exercises!)*  
> **Board Weightage:** **4–6 Marks** (Expect a Rate of Change / Increasing-Decreasing 2–3 marker OR a 5-mark Maxima/Minima Case Study!)  
> **CUET Weightage:** **3–4 MCQs (15–20 marks)** — Intervals of Increase/Decrease, Local Max/Min, Rate of Change!  
> **Amol's Anxiety Fix:** Only **3 topics** exist in the whole chapter! And **Increasing/Decreasing** + **Rate of Change** literally use basic polynomial derivatives (`3x² - 6x`).

---

## 🧠 1. Plain-English Core Concepts

### 1. Rate of Change (`Ex 6.1`) — "Speedometer Maths"
`dy/dt` simply means **"how fast `y` changes per second."**
- **Increasing?** Positive (`+`). **Decreasing?** Negative (`-`).
- **4-Step Word Problem Recipe:**
  1. Write what is **given** (e.g., `dr/dt = 0.7 cm/s`).
  2. Write the geometry **formula** (e.g., `Area A = πr²`, `Volume V = (4/3)πr³`).
  3. Differentiate BOTH sides w.r.t. **`t`** (NEVER forget `* dr/dt` at the end!).
  4. Plug in the numbers at the very end!

### 2. Increasing & Decreasing Functions (`Ex 6.2`) — "Going Uphill vs Downhill"
Imagine walking left-to-right along a roller coaster `y = f(x)`:
- **Uphill (`f'(x) > 0`):** Strictly Increasing!
- **Downhill (`f'(x) < 0`):** Strictly Decreasing!
- **How to find the intervals (Wavy Curve / Sign-Check Method):**
  1. Find `f'(x)` and factorize it completely.
  2. Set `f'(x) = 0` to get **critical points** (say `x = 1, 3`).
  3. Mark them on a number line → splits into `(-∞, 1)`, `(1, 3)`, `(3, ∞)`.
  4. Pick ANY easy test number inside each interval (like `0`, `2`, `4`), plug into `f'(x)` → `+` means Increasing, `-` means Decreasing!

### 3. Maxima & Minima (`Ex 6.3`) — "Hilltop vs Valley"
- **Local Max / Min (Second Derivative Test):**
  1. Find `f'(x) = 0` → critical point `x = c`.
  2. Compute `f''(c)`:
     - **`f''(c) < 0`** (negative) ⇒ **Local MAXIMA** *(Think: sad face `∩` = hilltop!)*
     - **`f''(c) > 0`** (positive) ⇒ **Local MINIMA** *(Think: happy smile `∪` = valley!)*
- **Absolute Max / Min on a Closed Interval `[a, b]`:**
  1. Find `f'(x) = 0` → keep ONLY points inside `[a, b]`.
  2. Calculate `f(x)` at those points **AND at the boundary corners `a` and `b`**.
  3. Largest value = **Absolute Max**; Smallest = **Absolute Min**!

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find rate of change of area/volume when `r = 10`"** (`Ex 6.1`) | Differentiate formula w.r.t. **`t`** (`dA/dt = 2πr · dr/dt`), plug in `dr/dt` and `r = 10`! |
| **"Marginal Cost / Marginal Revenue at `x = 17`"** (`Ex 6.1 Q15–16`) | Simply find **`C'(x)`** (or `R'(x)`) and put **`x = 17`**! *(1-minute free marks!)* |
| **"Find intervals where `f(x)` is strictly increasing/decreasing"** (`Ex 6.2`) | Find `f'(x) = 0` → number line → test 1 point in each region for `+` or `-`! |
| **"Find `a` so `f(x) = x² + ax + 1` is increasing on `[1, 2]`"** (`Ex 6.2 Q14`) | Find `f'(x) = 2x + a`. We need `2x + a ≥ 0` on `[1, 2]` → check smallest `x = 1`: `2(1) + a ≥ 0` ⇒ `a ≥ -2`! |
| **"Find local max and local min of `f(x)`"** (`Ex 6.3 Q3`) | `f'(x) = 0` → `f''(c)` sign check (`< 0` max, `> 0` min) → plug `c` back into **`f(x)`** for the value! |
| **"Word problem / Case Study: Maximise Volume/Area given fixed Perimeter/Surface Area"** (`Ex 6.3 Q19–26`) | Use the **given constraint** to eliminate one variable (`y` in terms of `x`), write `Volume(x)`, then do `V'(x) = 0` & `V''(x) < 0`! |

---

## 📝 3. Board Step-Marking Blueprints

### Blueprint A: Increasing/Decreasing Intervals *(NCERT Ex 6.2 Q6)*
**Question:** Find intervals where `f(x) = 2x³ - 3x² - 36x + 7` is strictly increasing or decreasing.
1. **Differentiate (`1 mark`):** `f'(x) = 6x² - 6x - 36 = 6(x² - x - 6) = 6(x - 3)(x + 2)`.
2. **Critical Points (`0.5 mark`):** `f'(x) = 0` ⇒ `x = -2, 3`.
3. **Sign Table (`1.5 marks`):**
   - On `(-∞, -2)` (test `-3`): `6(-)(-) = + > 0` ⇒ **Strictly Increasing**
   - On `(-2, 3)` (test `0`): `6(-)(+) = - < 0` ⇒ **Strictly Decreasing**
   - On `(3, ∞)` (test `4`): `6(+)(+) = + > 0` ⇒ **Strictly Increasing**
4. **Final Conclusion (`0.5 mark`):** Increasing on **`(-∞, -2) ∪ (3, ∞)`**, Decreasing on **`(-2, 3)`**.

### Blueprint B: Rate of Change *(NCERT Ex 6.1 Q8)*
1. State variables: Let radius = `r`, volume `V = (4/3)πr³`. Given `dV/dt = 900 cm³/s`, find `dr/dt` at `r = 15`. *(1 mark)*
2. Differentiate: `dV/dt = 4πr² (dr/dt)`. *(1 mark)*
3. Plug in: `900 = 4π(15)² (dr/dt) = 900π (dr/dt)` ⇒ `dr/dt =` **`1/π cm/s`**. *(1 mark)*

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **Symmetry Trick for "Rectangle / Triangle inside a Circle / Fixed Perimeter" Word Problems:**
   - **Maximum area rectangle** of fixed perimeter = **SQUARE**!
   - **Maximum area rectangle inscribed in a circle of radius `R`** = **SQUARE** of side `R√2`, Area = **`2R²`**!
   - **Maximum perimeter** rectangle of fixed area = **SQUARE**!
   - **Two numbers with sum `S` and maximum product `xy`:** Always **half-half (`x = y = S/2`)**!
   - *(In CUET MCQs, you can answer Case-Study optimization questions in 5 seconds using symmetry!)*
2. **Maximum Value of `a sin x + b cos x`:**
   - Always **`+√(a² + b²)`**, Minimum = **`-√(a² + b²)`**! *(Zero calculus needed!)*
3. **Quick Sign Check for `f(x) = x + 1/x`:**
   - Local Min at `x = 1` (`value = 2`), Local Max at `x = -1` (`value = -2`)! *(Notice Local Min `2` > Local Max `-2` — classic CUET conceptual trap!)*
4. **Plug-in Test for Increasing/Decreasing MCQs:**
   - Pick any point in the option's interval and check `f'(x)`! If `f'(x) < 0` when the question asks for "increasing", cross out that option immediately!

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Mixing up `f''(c) < 0` with Minimum:** Remember the opposite rule: Negative `f''` (`< 0`) = **MAXIMA**; Positive `f''` (`> 0`) = **MINIMA**!
2. **Writing the *point* `x = c` when the question asks for the *Maximum Value*:** Always plug `c` back into `f(x)` to report `f(c)`!
3. **Forgetting `-` sign for "decreasing" rate in `Ex 6.1`:** If length `x` decreases at `5 cm/min`, write **`dx/dt = -5`** (NOT `+5`!).
4. **Forgetting endpoints `[a, b]` in Absolute Max/Min:** Always test `a` and `b` alongside the critical points!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh106.pdf`)

Just **13 questions** cover 95% of Boards & CUET:
- **Ex 6.1:** Q2, Q5, Q7, Q8, Q15, Q16
- **Ex 6.2:** Q4, Q6(a, c), Q12, Q13, Q14
- **Ex 6.3:** Q3(i, iii), Q5(i, iii), Q13, Q14, Q19 *(plus Example 29 — Helicopter nearest point!)*

---

## 💪 7. 5-Question Confidence Check

1. Total revenue `R(x) = 3x² + 36x + 5`. Find the marginal revenue when `x = 5` *(Ex 6.1 Q16 style)*.
2. Find the interval in which `f(x) = x² - 4x + 6` is strictly increasing *(Ex 6.2 Q4)*.
3. Find the local maximum and local minimum values of `f(x) = x³ - 3x`.
4. Find two positive numbers whose sum is `16` and the sum of whose cubes is minimum *(Ex 6.3 Q14)*.
5. What is the maximum value of `3 sin x + 4 cos x`?

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `MR = R'(x) = 6x + 36`. At `x = 5`: `6(5) + 36 =` **`66`**.
2. `f'(x) = 2x - 4 > 0` ⇒ `x > 2` ⇒ **`(2, ∞)`**.
3. `f'(x) = 3x² - 3 = 0` ⇒ `x = ±1`. `f''(x) = 6x`. At `x = -1`, `f''(-1) = -6 < 0` ⇒ Local Max = `(-1)³ - 3(-1) =` **`2`**. At `x = 1`, `f''(1) = 6 > 0` ⇒ Local Min = `1 - 3 =` **`-2`**.
4. By symmetry (`x + y = 16`, symmetric in `x, y`), **`8` and `8`**! (Check: `S(x) = x³ + (16-x)³` ⇒ `S'(x) = 3x² - 3(16-x)² = 0` ⇒ `x = 8`, `S''(8) > 0`.)
5. `√(3² + 4²) =` **`5`**.

</details>
