# ⚡ 00 — Master Calculus Formula & CUET Shortcut Cheat Sheet (Chapters 5 to 9)

> **Unit III Weightage:** **35 / 80 Board Marks** + **15–20 CUET MCQs**  
> **Golden Rule:** Keep this sheet beside you while solving! Derivatives & Integrals are exact opposites of each other.

---

## 1️⃣ Chapter 5: Continuity & Derivatives (`lemh105.pdf`)

### Continuity at `x = c`
**`LHL = RHL = f(c)`** ⇒ `lim(x→c⁻) f(x) = lim(x→c⁺) f(x) = f(c)`

### Standard Derivatives (`d/dx`)
| `f(x)` | `f'(x)` | `f(x)` | `f'(x)` |
| :--- | :--- | :--- | :--- |
| `xⁿ` | `n xⁿ⁻¹` | `sin x` / `cos x` | `cos x` / `-sin x` |
| `√x` | `1 / (2√x)` *(Memorize!)* | `tan x` / `cot x` | `sec²x` / `-cosec²x` |
| `1/x` | `-1 / x²` | `sec x` / `cosec x` | `sec x tan x` / `-cosec x cot x` |
| `eˣ` / `aˣ` | `eˣ` / `aˣ log a` | `sin⁻¹x` / `cos⁻¹x` | `1/√(1-x²)` / `-1/√(1-x²)` |
| `log x` | `1/x` | `tan⁻¹x` / `cot⁻¹x` | `1/(1+x²)` / `-1/(1+x²)` |
| `Constant c` | `0` | `sec⁻¹x` / `cosec⁻¹x` | `1/(|x|√(x²-1))` / `-1/(|x|√(x²-1))` |

### Rules of Differentiation
- **Product Rule:** `(uv)' = u'v + uv'`
- **Quotient Rule:** `(u/v)' = (u'v - uv') / v²`
- **Chain Rule:** Derivative of **Outside** × Derivative of **Inside** (`d/dx f(g(x)) = f'(g(x)) · g'(x)`).
- **Parametric (`x = f(t), y = g(t)`):** `dy/dx = (dy/dt) / (dx/dt)`  
  **Second Derivative Trap:** `d²y/dx² = [ d/dt(dy/dx) ] ÷ (dx/dt)` *(NEVER forget `÷ dx/dt`!)*
- **Logarithmic (`Variable^Variable` like `xˣ`):** Take `log` on both sides (`log y = x log x`), then differentiate!

---

## 2️⃣ Chapter 6: Applications of Derivatives (`lemh106.pdf`)

- **Rate of Change:** `dy/dt = (dy/dx)(dx/dt)` ; Marginal Cost/Revenue = `dC/dx` or `dR/dx`.
- **Increasing / Decreasing:**
  - Strictly Increasing: `f'(x) > 0` ; Increasing: `f'(x) ≥ 0`
  - Strictly Decreasing: `f'(x) < 0` ; Decreasing: `f'(x) ≤ 0`
- **Maxima & Minima (2nd Derivative Test):**
  1. Find `f'(x) = 0` → critical points `x = c`.
  2. Find `f''(c)`:
     - **`f''(c) < 0`** ⇒ **Local MAXIMUM** *(Think: sad frown `∩` = peak!)*
     - **`f''(c) > 0`** ⇒ **Local MINIMUM** *(Think: happy smile `∪` = bottom!)*
     - `f''(c) = 0` ⇒ Use First Derivative sign-change test.
- **Absolute Max/Min on `[a, b]`:** Evaluate `f(x)` at critical points inside `(a, b)` **AND** at endpoints `a` and `b`!

---

## 3️⃣ Chapter 7: Integrals (`lemh201.pdf`)

### Basic Integrals (`+ C`)
| Integral | Answer | Integral | Answer |
| :--- | :--- | :--- | :--- |
| `∫ xⁿ dx` (`n≠-1`) | `xⁿ⁺¹ / (n+1)` | `∫ (1/x) dx` | `log |x|` |
| `∫ eˣ dx` | `eˣ` | `∫ aˣ dx` | `aˣ / log a` |
| `∫ sin x dx` | `-cos x` | `∫ cos x dx` | `sin x` |
| `∫ sec²x dx` | `tan x` | `∫ cosec²x dx` | `-cot x` |
| `∫ tan x dx` | `log |sec x|` | `∫ cot x dx` | `log |sin x|` |
| `∫ sec x dx` | `log |sec x + tan x|` | `∫ cosec x dx` | `log |cosec x - cot x|` |

### Special Integrals (`Ex 7.4` & `Ex 7.7`)
- `∫ dx / (x² - a²) = (1/2a) log |(x - a)/(x + a)|`
- `∫ dx / (a² - x²) = (1/2a) log |(a + x)/(a - x)|`
- `∫ dx / (x² + a²) = (1/a) tan⁻¹(x/a)`
- `∫ dx / √(a² - x²) = sin⁻¹(x/a)`
- `∫ dx / √(x² ± a²) = log |x + √(x² ± a²)|`
- **`√(a² - x²)` (NEEDED FOR CH 8 AREAS!):** `∫ √(a² - x²) dx = (x/2)√(a² - x²) + (a²/2) sin⁻¹(x/a) + C`

### Methods & Definite Integral Properties
- **By Parts (ILATE):** `∫ u v dx = u ∫v dx - ∫(u' ∫v dx) dx` *(Choose `u` by **I**nverse, **L**og, **A**lgebraic, **T**rig, **E**xp).*
- **Magic `eˣ` Formula:** **`∫ eˣ [f(x) + f'(x)] dx = eˣ f(x) + C`**
- **King's Property (`P4`):** `∫[a, b] f(x) dx = ∫[a, b] f(a + b - x) dx` *(Special: `∫[0, a] f(x) dx = ∫[0, a] f(a - x) dx`)*
- **Odd/Even (`P7`):** For **`∫[-a, a] f(x) dx`**:
  - If `f(-x) = -f(x)` (**Odd**, like `x³, sin x, tan x, x cos x`) ⇒ **`0`** instantly!
  - If `f(-x) = f(x)` (**Even**, like `x², cos x, |x|`) ⇒ **`2 ∫[0, a] f(x) dx`**.

---

## 4️⃣ Chapter 8: Applications of Integrals (`lemh202.pdf`)

- Area under `y = f(x)` from `x = a` to `b`: **`∫[a, b] |y| dx`** *(always positive!)*.
- **CUET Instant Area Formulas:**
  - Circle `x² + y² = a²`: **`π a²`** (1st quadrant = `πa² / 4`).
  - Ellipse `x²/a² + y²/b² = 1`: **`π a b`** (1st quadrant = `πab / 4`).
  - Area of `|sin x|` or `|cos x|` from `0` to `2π`: **`4`** (`1` per arch of width `π/2`!).

---

## 5️⃣ Chapter 9: Differential Equations (`lemh203.pdf`)

- **Order:** Highest derivative present (`y''` ⇒ Order `2`).
- **Degree:** Power of highest derivative **after clearing fractions/radicals**, ONLY if equation is a **polynomial in derivatives**! *(If `sin(dy/dx)` or `e^(dy/dx)` appears ⇒ **Degree NOT defined**!)*
- **Variable Separable:** Put all `y` with `dy` on left, all `x` with `dx` on right, then integrate!
- **Homogeneous (`dy/dx = F(y/x)`):** Put **`y = vx`** ⇒ `dy/dx = v + x(dv/dx)`, then separate `v` and `x`.
- **Linear Differential Equation (5-Marker!):**
  - Form 1: **`dy/dx + P(x) y = Q(x)`** ⇒ **`I.F. = e^(∫ P dx)`** ⇒ Solution: **`y · (I.F.) = ∫ (Q · I.F.) dx + C`**
  - Form 2: **`dx/dy + P₁(y) x = Q₁(y)`** ⇒ **`I.F. = e^(∫ P₁ dy)`** ⇒ Solution: **`x · (I.F.) = ∫ (Q₁ · I.F.) dy + C`**
