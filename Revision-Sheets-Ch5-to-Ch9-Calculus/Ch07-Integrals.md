# 🧩 Chapter 7: Integrals (Targeted High-ROI Guide) — Confidence Revision Sheet

> **NCERT Book File:** `lemh201.pdf` *(67 pages — DO NOT try to do everything!)*  
> **Board Weightage:** **~8–12 Marks** (usually 1–2 MCQs + 1 substitution/parts + 1 **Definite Integral King Property** question!)  
> **CUET Weightage:** **4–6 MCQs (20–30 marks)** — Basic formulas, `eˣ[f(x)+f'(x)]`, Odd/Even `∫[-a, a]`, King's Property!  
> **Amol's Anxiety Fix:** Chapter 7 looks scary ONLY if you try to memorize 200 weird questions. For **60+/80**, you ONLY need **5 high-ROI patterns**! Plus, in CUET you can **differentiate the 4 options** instead of integrating!

---

## 🧠 1. The ONLY 5 Patterns You Need First (High-ROI Strategy)

Master these 5 in order — they cover ~80% of Board & CUET questions:

### Pattern 1: Direct Formula + Algebra Split (`Ex 7.1`)
Split numerators over single denominators!
- Example: `∫ (x³ + 3x + 4)/√x dx = ∫ (x^(5/2) + 3x^(1/2) + 4x^(-1/2)) dx` → apply `∫ xⁿ dx = xⁿ⁺¹/(n+1)`!

### Pattern 2: Substitution `t` (`Ex 7.2`) — "Spot Function + Its Derivative!"
Look for an expression `g(x)` AND its derivative `g'(x)` sitting next to `dx`. Put **`g(x) = t`**!
- Classic Examples:
  - `∫ (2x)/(1 + x²) dx`: Put `1 + x² = t` ⇒ `2x dx = dt` ⇒ **`log|1 + x²| + C`**!
  - `∫ (tan⁻¹x)/(1 + x²) dx`: Put `tan⁻¹x = t` ⇒ `dx/(1+x²) = dt` ⇒ **`(tan⁻¹x)²/2 + C`**!
  - `∫ (log x)/x dx`: Put `log x = t` ⇒ `(1/x)dx = dt` ⇒ **`(log x)²/2 + C`**!
  - **Super Shortcut:** **`∫ f'(x)/f(x) dx = log |f(x)| + C`**!

### Pattern 3: The Magic `eˣ [f(x) + f'(x)]` Pattern (`Ex 7.6 Q16–20`)
**`∫ eˣ [ f(x) + f'(x) ] dx = eˣ f(x) + C`**
- Example: `∫ eˣ (sin x + cos x) dx = eˣ sin x + C` *(since derivative of `sin x` is `cos x`!)*.
- Example: `∫ eˣ (1/x - 1/x²) dx = eˣ (1/x) + C` *(since derivative of `1/x` is `-1/x²`!)*.

### Pattern 4: Partial Fractions (`Ex 7.5`) — Only Proper Fractions!
If Numerator degree ≥ Denominator degree → **Divide first!** Otherwise split:
- `1 / [(x - a)(x - b)] = A/(x - a) + B/(x - b)`
- `1 / [(x - a)²(x - b)] = A/(x - a) + B/(x - a)² + C/(x - b)`
- `1 / [(x - a)(x² + b)] = A/(x - a) + (Bx + C)/(x² + b)`

### Pattern 5: Definite Integrals (`Ex 7.8 – 7.10`) — **King's Property (`P4`) & Odd/Even (`P7`)!**
- **King's Property (`P4`) — THE MOST REPEATED 3/5-MARKER IN CBSE:**
  1. Call the integral `I = ∫[a, b] f(x) dx`.
  2. Replace every `x` with **`(a + b - x)`** (or `a - x` when lower limit is `0`).
  3. **ADD** the old `I` and new `I`: `2I = ∫[a, b] 1 dx = b - a` ⇒ **`I = (b - a) / 2`**!
  *(Works on `∫[0, π/2] √sin x / (√sin x + √cos x) dx = π/4` — `Ex 7.10 Q2`!)*
- **Odd/Even (`P7`) — INSTANT ZERO:**
  If limits are symmetric **`-a` to `+a`**: check `f(-x)`:
  - If `f(-x) = -f(x)` (**Odd**): **Answer = `0`!** *(e.g. `∫[-π/2, π/2] sin⁷x dx = 0`, `Ex 7.10 Q13`!)*
  - If `f(-x) = f(x)` (**Even**): `2 ∫[0, a] f(x) dx`.

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Integral | Instant Move |
| :--- | :--- |
| **`sin²x` or `cos²x`** (`Ex 7.3`) | Replace with **`(1 - cos 2x)/2`** or **`(1 + cos 2x)/2`**! |
| **`eˣ` multiplied by `(something + something)`** | Check if one term is the derivative of the other (`eˣ[f + f'] = eˣf`)! |
| **`x · sin x`, `x · eˣ`, `log x`, `tan⁻¹x`** (`Ex 7.6`) | Use **By Parts (ILATE)**! *(For `∫ log x dx` or `∫ tan⁻¹x dx`, take `v = 1`!)* |
| **`dx / (x² + 4x + 13)`** (`Ex 7.4`) | **Complete the square** in denominator: `(x + 2)² + 3²`, then use `1/a tan⁻¹(...)`! |
| **`∫[-a, a] (...) dx`** (`Ex 7.10`) | Check Odd vs Even FIRST! If odd → `0`! |
| **`∫[0, π/2] (sinⁿx) / (sinⁿx + cosⁿx) dx`** | **King's Property (`P4`)!** Answer is ALWAYS **`π/4`**! |
| **Modulus `∫[a, b] |x - c| dx`** | Split at `x = c` where inside becomes `0`: `∫[a, c] -(x - c) dx + ∫[c, b] (x - c) dx`! |

---

## 📝 3. Board Step-Marking Blueprint (King's Property 3/5-Marker!)

**Question:** Evaluate `I = ∫[0, π/2] sin⁴x / (sin⁴x + cos⁴x) dx` *(NCERT Ex 7.10 Q1/Q3 style)*.
1. **Label Equation (1) (`0.5 mark`):** `I = ∫[0, π/2] sin⁴x / (sin⁴x + cos⁴x) dx`.
2. **State Property (`0.5 mark`):** Using `∫[0, a] f(x) dx = ∫[0, a] f(a - x) dx`:
3. **Apply `x → π/2 - x` (`1.5 marks`):** Since `sin(π/2 - x) = cos x` and `cos(π/2 - x) = sin x`:  
   `I = ∫[0, π/2] cos⁴x / (cos⁴x + sin⁴x) dx` ... (2).
4. **Add (1) & (2) (`1 mark`):**  
   `2I = ∫[0, π/2] (sin⁴x + cos⁴x)/(sin⁴x + cos⁴x) dx = ∫[0, π/2] 1 dx = [x]₀^(π/2) = π/2`.
5. **Divide by 2 (`0.5 mark`):** **`I = π/4`**.

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **Reverse-Differentiation Hack (Indefinite Integrals):**
   - Stuck on `∫ f(x) dx` in a CUET MCQ? **Differentiate the 4 options!** Whichever option differentiates back to the question's integrand is the answer!
2. **Generalized King Shortcut:**
   - For ANY `n` (even `n = 3/2, 100, √`):  
     **`∫[a, b] f(x) / (f(x) + f(a + b - x)) dx = (b - a) / 2`**!  
   - *Check:* `∫[2, 8] √(10 - x) / (√x + √(10 - x)) dx` ⇒ `(8 - 2)/2 =` **`3`** in 3 seconds!
3. **`∫[0, π/2] log(tan x) dx = 0`** and **`∫[0, π/2] log(sin x) dx = -(π/2) log 2`** *(NCERT Example 34 — memorize this exact number for CUET!)*.
4. **Partial Fraction "Cover-Up" Trick (Heaviside):**
   - For `1 / [(x - 1)(x - 3)] = A/(x - 1) + B/(x - 3)`:
   - To find `A`, cover `(x - 1)` and plug `x = 1` into the rest: `1 / (1 - 3) = -1/2`!
   - To find `B`, cover `(x - 3)` and plug `x = 3` into the rest: `1 / (3 - 1) = +1/2`!
   - Zero simultaneous equations needed!

---

## ⚠️ 5. Top 5 Mistake Traps to Avoid

1. **Forgetting `+ C`** in Indefinite Integrals (`0.5` mark lost per question in Boards!).
2. **Not changing limits in Definite Integral Substitution:** If you put `u = cos x` for `x = 0` to `π/2`, you MUST change limits to `u = 1` to `0`!
3. **Writing `∫ log x dx = 1/x`:** NO! `1/x` is the *derivative* of `log x`. Integral of `log x` (by parts with `1`) is **`x log x - x + C`**!
4. **In `∫ 1/(x² + a²) dx`, forgetting `1/a` in front of `tan⁻¹(x/a)`** (whereas `∫ 1/√(a² - x²) dx = sin⁻¹(x/a)` has NO `1/a`!).
5. **Forgetting `÷ (coefficient of x)`:** `∫ sin(3x) dx = (-cos 3x) / 3 + C`!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh201.pdf`)

Focus ONLY on these **18 high-yield questions** (skip the rest until you've locked in 60+!):
- **Ex 7.1:** Q10, Q12, Q19
- **Ex 7.2:** Q2, Q10, Q19, Q37
- **Ex 7.3:** Q1, Q3, Q13
- **Ex 7.4:** Q1, Q10, Q12
- **Ex 7.5:** Q1, Q7
- **Ex 7.6:** Q9, Q16, Q18, Q20
- **Ex 7.10:** Q2, Q5, Q8, Q13, Q16 *(plus Example 30 & Example 34!)*

---

## 💪 7. 5-Question Confidence Check

1. Evaluate `∫ (eˣ (tan⁻¹x + 1/(1+x²))) dx` *(Ex 7.6 Q17 style)*.
2. Evaluate `∫[-1, 1] x¹⁷ cos⁴x dx`.
3. Evaluate `∫[0, π/2] √cos x / (√sin x + √cos x) dx`.
4. Evaluate `∫ (2x + 3) / (x² + 3x + 5) dx`.
5. Evaluate `∫[1, 4] |x - 2| dx`.

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. Derivative of `tan⁻¹x` is `1/(1+x²)` ⇒ **`eˣ tan⁻¹x + C`**.
2. `f(-x) = (-x)¹⁷ cos⁴(-x) = -x¹⁷ cos⁴x = -f(x)` (Odd!) ⇒ **`0`**.
3. By King's Property (`P4`) ⇒ **`π/4`**.
4. Top = derivative of bottom (`f'(x)/f(x)`) ⇒ **`log |x² + 3x + 5| + C`**.
5. Split at `x = 2`: `∫[1, 2] (2 - x) dx + ∫[2, 4] (x - 2) dx = 1/2 + 2 =` **`5/2`**.

</details>
