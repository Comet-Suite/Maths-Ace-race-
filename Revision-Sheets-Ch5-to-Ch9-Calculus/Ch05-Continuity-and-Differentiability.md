# 📈 Chapter 5: Continuity & Differentiability — Confidence Revision Sheet

> **NCERT Book File:** `lemh105.pdf` *(Rolle's & Mean Value Theorems are REMOVED!)*  
> **Board Weightage:** **6–8 Marks** (1 Continuity `k` question + 1 Parametric/Log/2nd-order proof + MCQs!)  
> **CUET Weightage:** **3–4 MCQs (15–20 marks)** — Continuity `k`, Chain Rule, Parametric `dy/dx`, `d²y/dx²`!  
> **Amol's Anxiety Fix:** Differentiation is **10 times easier than Integration** because there are fixed, mechanical rules — like peeling layers of an onion (`Chain Rule`). Once you know the basic derivative list, you can solve almost ANY differentiation question step by step!

---

## 🧠 1. Plain-English Core Concepts

### 1. Continuity (`Ex 5.1`) — "Can You Draw It Without Lifting Your Pen?"
A function `f(x)` is **continuous at `x = c`** if:
1. Coming from the **left** (`LHL = lim x→c⁻ f(x)`),
2. Coming from the **right** (`RHL = lim x→c⁺ f(x)`), and
3. Standing **at `c`** (`f(c)`),
**ALL THREE give the EXACT SAME number!** (`LHL = RHL = f(c)`)

### 2. Chain Rule (`Ex 5.2`) — "Peel the Onion from Outside to Inside!"
Example: Differentiate `sin(x² + 5)`:
- **Outer layer:** `sin(...)` → derivative is `cos(...)` → keep inside untouched: `cos(x² + 5)`.
- **Multiply by inner layer's derivative:** `d/dx(x² + 5) = 2x`.
- **Final answer:** `2x cos(x² + 5)`.

### 3. Implicit Functions (`Ex 5.3`) — "`y` Is Mixed Inside `x`"
Just differentiate EVERY term w.r.t. `x` normally — **and whenever you differentiate a `y`-term, stick a `(dy/dx)` next to it!**
- Example: `d/dx(y²) = 2y (dy/dx)` ; `d/dx(sin y) = cos y (dy/dx)` ; `d/dx(xy) = x(dy/dx) + y(1)` *(Product Rule!)*.
- Then group all `(dy/dx)` terms on the left and divide!

### 4. Logarithmic Differentiation (`Ex 5.5`) — "When Variable Is in the Power!"
Whenever you see `(something with x)^(something with x)` like `xˣ`, `(sin x)^x`, or `(x)ᶜᵒˢ ˣ`:
1. Take `log` on both sides (`log y = ...`) so the power drops down in front!
2. Differentiate both sides (`(1/y)(dy/dx) = ...`).
3. Multiply by `y` at the end!
*(WARNING for sums like `y = xˣ + aˣ`: NEVER do `log(A + B) = log A + log B`! Let `y = u + v`, differentiate `u` and `v` separately, then add `du/dx + dv/dx`!)*

### 5. Parametric Form (`Ex 5.6`) & 2nd Derivative (`Ex 5.7`)
- Given `x = f(t)`, `y = g(t)`: **`dy/dx = (dy/dt) / (dx/dt)`**.
- **2nd Order Derivative (`y₂` or `d²y/dx²`):** Just differentiate `dy/dx` ONE more time!

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find `k` so that `f(x)` is continuous at `x = c`"** (`Ex 5.1 Q26–29`) | Compute `LHL` (or `RHL`) and `f(c)`, set **`LHL = f(c)`**, solve for `k`! |
| **"`y = xˣ + (sin x)^cos x`, find `dy/dx`"** (`Ex 5.5 Q6–11`) | Split **`y = u + v`**, take `log` on `u` and `v` SEPARATELY, then `dy/dx = du/dx + dv/dx`! |
| **"`y = √(sin x + √(sin x + ...))`"** or **big product/quotient** (`Ex 5.5 Q1–2`) | Take **`log`** on both sides — multiplication becomes `+`, division becomes `-`, roots become `½`! |
| **"`x = a(θ - sin θ), y = a(1 - cos θ)`"** (`Ex 5.6 Q6`) | Find `dx/dθ`, `dy/dθ`, divide, then use **`sin θ = 2sin(θ/2)cos(θ/2)`** & **`1 - cos θ = 2sin²(θ/2)`**! |
| **"If `y = 3cos(log x) + 4sin(log x)`, show `x²y₂ + xy₁ + y = 0`"** (`Ex 5.7 Q13`) | Find `y₁`, **cross-multiply denominator `x` to left (`x y₁ = ...`) BEFORE differentiating the 2nd time!** Magic! |
| **"Differentiate `sin²x` w.r.t. `e^(cos x)`"** (`Example 43`) | Let `u = sin²x`, `v = e^(cos x)`. Answer = **`(du/dx) / (dv/dx)`**! |

---

## 📝 3. Board Step-Marking Blueprints

### Blueprint A: Continuity `k` Question *(NCERT Ex 5.1 Q26)*
**Question:** Find `k` if `f(x) = (k cos x)/(π - 2x)` for `x ≠ π/2`, and `3` for `x = π/2`, is continuous at `x = π/2`.
1. Write `f(π/2) = 3`. *(0.5 mark)*
2. Write limit with substitution `x = π/2 + h` (as `h → 0`):  
   `lim(h→0) [ k cos(π/2 + h) ] / [ π - 2(π/2 + h) ] = lim(h→0) (-k sin h) / (-2h) = k/2 · lim(h→0) (sin h / h) = k/2`. *(2 marks)*
3. Equate `lim f(x) = f(π/2)` ⇒ `k/2 = 3` ⇒ **`k = 6`**. *(0.5 mark)*

### Blueprint B: `x² y₂ + x y₁ + y = 0` Proof *(NCERT Ex 5.7 Q13)*
1. `y₁ = [-3 sin(log x) + 4 cos(log x)] / x`. *(1 mark)*
2. **Multiply by `x`:** `x y₁ = -3 sin(log x) + 4 cos(log x)`. *(0.5 mark — makes step 3 super clean!)*
3. Differentiate again (Product rule on left):  
   `x y₂ + y₁(1) = [-3 cos(log x) - 4 sin(log x)] / x = -y / x`. *(1.5 marks)*
4. Multiply by `x`: `x² y₂ + x y₁ = -y` ⇒ `x² y₂ + x y₁ + y = 0`. *(1 mark)*

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **L'Hôpital's Rule for Continuity `k` MCQs (10-Second Life-Saver!):**
   - For `lim(x→a) f(x)/g(x)` giving **`0/0`**, **differentiate Top and Bottom separately** and plug `x = a`!
   - *Check on Ex 5.1 Q26 above:* `d/dx(k cos x) / d/dx(π - 2x) = (-k sin x) / (-2)`. Plug `x = π/2`: `(-k · 1)/(-2) = k/2 = 3` ⇒ **`k = 6`** in 5 seconds!
2. **Modulus `|x - a|` Continuity vs Differentiability:**
   - `|x - a|` is **ALWAYS continuous** everywhere, **NOT differentiable** at sharp corner **`x = a`**!
   - Greatest Integer `[x]` is **discontinuous** (and not differentiable) at **every integer**.
3. **Shortcut for `d/dx(xˣ)`:**
   - Memorize **`d/dx(xˣ) = xˣ (1 + log x)`**! Saves 60 seconds in CUET!
4. **Implicit Derivative Partial-Derivative Shortcut:**
   - If `F(x, y) = 0`, then **`dy/dx = - (∂F/∂x) / (∂F/∂y)`** *(Differentiate treating `y` as constant on top, `x` as constant on bottom, with a minus sign!)*.

---

## ⚠️ 5. Top 5 Mistake Traps to Avoid

1. **Writing `log(u + v) = log u + log v`:** BIGGEST MISTAKE! Log NEVER splits `+` or `-`. Always let `y = u + v` and use log on `u` and `v` separately.
2. **Parametric 2nd Derivative `d²y/dx²`:** Do NOT just do `(d²y/dt²) / (d²x/dt²)`! You MUST do **`[ d/dt(dy/dx) ] ÷ (dx/dt)`**!
3. **Forgetting Chain Rule on `sin²x` or `log(cos x)`:** `d/dx(sin²x) = 2 sin x · cos x` (don't forget `cos x`!).
4. **Saying `d/dx(aˣ) = x aˣ⁻¹`:** NO! Base is constant, power is variable ⇒ **`aˣ log a`**! (And `d/dx(e²) = 0`, it's a constant!)
5. **Forgetting to check `x ≠ a` vs `x = a` when finding `k` in Continuity.**

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh105.pdf`)

Just **15 questions** cover the entire chapter:
- **Ex 5.1:** Q17, Q26, Q28, Q30
- **Ex 5.2:** Q4, Q6
- **Ex 5.3:** Q6, Q10, Q13
- **Ex 5.4:** Q5, Q9
- **Ex 5.5:** Q6, Q9, Q14
- **Ex 5.6:** Q6, Q11
- **Ex 5.7:** Q13, Q16, Q17

---

## 💪 7. 5-Question Confidence Check

1. Find `k` if `f(x) = { kx + 1 if x ≤ 5 ; 3x - 5 if x > 5 }` is continuous at `x = 5` *(Ex 5.1 Q28)*.
2. Differentiate `y = sin(cos(x²))` w.r.t. `x`.
3. Find `dy/dx` if `x² + xy + y² = 100`.
4. If `x = at², y = 2at`, find `dy/dx` and `d²y/dx²`.
5. Where is `f(x) = |x - 3|` continuous but NOT differentiable?

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `LHL = f(5) = 5k + 1`. `RHL = 3(5) - 5 = 10`. So `5k + 1 = 10` ⇒ **`k = 9/5`**.
2. `cos(cos(x²)) · (-sin(x²)) · 2x =` **`-2x sin(x²) cos(cos(x²))`**.
3. `2x + x(dy/dx) + y + 2y(dy/dx) = 0` ⇒ **`dy/dx = -(2x + y)/(x + 2y)`**.
4. `dx/dt = 2at`, `dy/dt = 2a` ⇒ `dy/dx = 1/t`. Then `d²y/dx² = d/dt(1/t) ÷ (2at) = (-1/t²) / (2at) =` **`-1 / (2at³)`**.
5. At **`x = 3`** (sharp corner!).

</details>
