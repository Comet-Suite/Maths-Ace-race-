# ➡️ Chapter 10: Vector Algebra — Confidence Revision Sheet

> **NCERT Book File:** `lemh204.pdf`  
> **Board Weightage:** Part of **Unit IV (14 Marks total with Ch 11)** — expect 2–3 MCQs + 2 short/medium questions!  
> **CUET Weightage:** **4–5 MCQs (20–25 marks)** — Unit vectors, Projection, `|a + b|`, Dot/Cross identities, Area!  
> **Amol's Anxiety Fix:** Think of a vector `2î + 3ĵ - k̂` as just a **3-step GPS instruction**: *"Go 2 steps East (`î`), 3 steps North (`ĵ`), and 1 step Down (`k̂`)."* Everything in this chapter is just adding, dotting, or taking a `3×3` determinant of those 3 numbers!

---

## 🧠 1. Plain-English Core Concepts

### 1. Basic Setup (`a = a₁î + a₂ĵ + a₃k̂`)
- **Magnitude (Length):** `|a| = √(a₁² + a₂² + a₃²)`.
- **Unit Vector (`â`):** A vector of length `1` pointing in the same direction: `â = a / |a|`.  
  *(Want a vector of length `5` along `a`? Just do `5 × (a / |a|)`!)*
- **Vector from Point `P` to Point `Q`:** **`PQ = Q - P`** *(Head minus Tail — NEVER `P - Q`!)*.

### 2. The Two Products (Never Confuse Them!)

| Feature | Dot Product (`a · b`) | Cross Product (`a × b`) |
| :--- | :--- | :--- |
| **Output Type** | **Single Number** (Scalar) | **New Vector** (`⊥` to BOTH `a` and `b`) |
| **How to Calculate** | `a₁b₁ + a₂b₂ + a₃b₃` *(multiply & add)* | `3×3` Determinant with `î, ĵ, k̂` on top row! |
| **Angle Formula** | `a · b = |a| |b| cos θ` | `|a × b| = |a| |b| sin θ` |
| **When is it ZERO?** | When **`a ⊥ b`** (`θ = 90°`) | When **`a ∥ b`** (`θ = 0°` or `180°`) |
| **Order Swap** | `a · b = b · a` (Same!) | **`a × b = -(b × a)`** (Sign flips!) |

### 3. The `î, ĵ, k̂` Cyclic Wheel (CUET 5-Second Saver!)
Imagine a clock circle: **`î → ĵ → k̂ → î`**:
- **Going Clockwise:** `î × ĵ = k̂`, `ĵ × k̂ = î`, `k̂ × î = ĵ`.
- **Going Reverse:** `ĵ × î = -k̂`, `k̂ × ĵ = -î`, `î × k̂ = -ĵ`.
- **Self-Cross:** `î × î = ĵ × ĵ = k̂ × k̂ = 0` *(parallel = 0!)*.
- **Self-Dot:** `î · î = ĵ · ĵ = k̂ · k̂ = 1` ; **Mixed Dot:** `î · ĵ = 0`.

### 4. Projection & Areas
- **Projection of `a` ON `b`:** `(a · b) / |b|`.  
  *Memory Trick:* The vector that comes **AFTER the word "on"** goes in the **denominator** (`|b|`)!
- **Area of Triangle** (sides `a, b`): `½ |a × b|`. *(If vertices `A, B, C` are given: find `AB = B - A` and `AC = C - A`, then `½ |AB × AC|`!)*
- **Area of Parallelogram** (adjacent sides `a, b`): `|a × b|`.  
  *(If diagonals `d₁, d₂` are given: `½ |d₁ × d₂|` — don't forget the `½`!)*

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find a unit vector along `a + b`"** | First add `c = a + b`, then find `|c|`, then write `c / |c|`. |
| **"Find a vector of magnitude `8` in direction of `a`"** | Write `8 × (a / |a|)`. *(If "opposite direction", put `-` in front!)* |
| **"Show `a` and `b` are perpendicular"** / **"Find `λ` if `a ⊥ b`"** | Immediately compute **`a · b = 0`**! |
| **"Show `A, B, C` are collinear"** | Find `AB` and `BC`; show `AB = λ BC` (same ratio of components) OR `AB × BC = 0`. |
| **"Find a vector perpendicular to BOTH `a` and `b`"** | Take **`a × b`**! *(If "unit vector `⊥` to both", divide by `|a × b|` and put `±`.)* |
| **"If `|a| = 3, |b| = 4` and `a + b + c = 0`, find `a·b + b·c + c·a`"** *(NCERT Ex 10.3 Q13 / Example 29)* | **Square it!** `(a + b + c) · (a + b + c) = 0` ⇒ `|a|² + |b|² + |c|² + 2(a·b + b·c + c·a) = 0`! |
| **"If `a, b` are unit vectors and `a + b` is a unit vector, find `θ`"** *(NCERT Misc Q17)* | Square `|a + b|² = 1²` ⇒ `|a|² + |b|² + 2|a||b|cos θ = 1` ⇒ `1 + 1 + 2 cos θ = 1` ⇒ `cos θ = -1/2` ⇒ `θ = 2π/3`! |

---

## 📝 3. Board Step-Marking Blueprints

### Blueprint A: `|a + b|` / Dot-Identity Questions *(NCERT Example 28)*
**Question:** If `|a| = 3, |b| = 4, |c| = 5` and each is perpendicular to the sum of the other two, find `|a + b + c|`.
1. **Write given conditions (`1 mark`):** `a · (b + c) = 0`, `b · (c + a) = 0`, `c · (a + b) = 0`.
2. **Add them (`0.5 mark`):** `2(a·b + b·c + c·a) = 0`.
3. **Use square formula (`1.5 marks`):**  
   `|a + b + c|² = |a|² + |b|² + |c|² + 2(a·b + b·c + c·a) = 3² + 4² + 5² + 0 = 50`.
4. **Take square root (`1 mark`):** `|a + b + c| = √50 = 5√2` *(magnitude is never negative!)*.

### Blueprint B: Area of Triangle with Vertices `A(1,1,2), B(2,3,5), C(1,5,5)` *(NCERT Ex 10.4 Q9)*
1. Find `AB = B - A = î + 2ĵ + 3k̂` and `AC = C - A = 0î + 4ĵ + 3k̂`. *(1 mark)*
2. Compute `AB × AC` via `3×3` determinant = `-6î - 3ĵ + 4k̂`. *(1.5 marks)*
3. Find `|AB × AC| = √((-6)² + (-3)² + 4²) = √61`. *(1 mark)*
4. Write `Area = ½ |AB × AC| = √61 / 2` sq. units. *(0.5 mark)*

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **The Magic `|a × b|² + (a · b)² = |a|² |b|²` Formula:**
   - CUET loves giving `|a| = 2, |b| = 5, |a × b| = 8` and asking for `a · b`!
   - Plug straight in: `8² + (a · b)² = 2² × 5² = 100` ⇒ `(a · b)² = 36` ⇒ `a · b = ±6`! *(10 seconds!)*
2. **The `î·(ĵ × k̂)` Shortcut *(NCERT Misc Q18)*:**
   - Use the wheel: `ĵ × k̂ = î`, `î × k̂ = -ĵ`, `î × ĵ = k̂`.
   - So `î·(ĵ×k̂) + ĵ·(î×k̂) + k̂·(î×ĵ) = î·î + ĵ·(-ĵ) + k̂·k̂ = 1 - 1 + 1 =` **`1`**!
3. **If `|a × b| = |a · b|`, find angle `θ` *(NCERT Misc Q19)*:**
   - `|a||b| sin θ = |a||b| cos θ` ⇒ `tan θ = 1` ⇒ **`θ = π/4`**!
4. **Angle with Axes (`cos α, cos β, cos γ`):**
   - Unit vector `a / |a|` literally IS `(cos α)î + (cos β)ĵ + (cos γ)k̂`! Need angle with x-axis? Just `cos α = a₁ / |a|`!

---

## ⚠️ 5. Top 5 Mistake Traps to Avoid

1. **Computing `AB = A - B`:** WRONG! Always **Second minus First (`B - A`)**!
2. **Swapping denominator in Projection:** "Projection of `a` **on** `b`" = `(a · b) / |b|` (NOT `/ |a|`).
3. **Forgetting `½` in Area of Triangle (or adding `½` to Parallelogram with sides):**
   - Triangle = `½ |a × b|`
   - Parallelogram (sides) = `|a × b|` (NO `½`!)
   - Parallelogram (diagonals) = `½ |d₁ × d₂|`
4. **Saying `|a + b| = |a| + |b|`:** FALSE! You MUST square `|a + b|² = |a|² + |b|² + 2(a · b)`.
5. **Forgetting `-` on the middle `ĵ` term in `a × b` determinant!**

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh204.pdf`)

Just **14 questions** lock down Chapter 10:
- **Ex 10.2:** Q7, Q10, Q15, Q17
- **Ex 10.3:** Q4, Q6, Q10, Q13, Q16
- **Ex 10.4:** Q4, Q5, Q9, Q10
- **Misc Ex:** Q6, Q10, Q17, Q18 *(plus Examples 28 & 29)*

---

## 💪 7. 5-Question Confidence Check

1. Find a unit vector in the direction of `a = î + 2ĵ + 2k̂`.
2. Find `λ` if `a = 2î + λĵ + k̂` and `b = î - 2ĵ + 3k̂` are perpendicular.
3. Find the projection of `a = 2î + 3ĵ + 2k̂` on `b = î + 2ĵ + k̂`.
4. If `|a| = 3, |b| = 5` and `|a × b| = 12`, find `|a · b|`.
5. Find the area of a parallelogram whose adjacent sides are `a = 3î + ĵ + 4k̂` and `b = î - ĵ + k̂`.

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `|a| = √(1 + 4 + 4) = 3` ⇒ `â = (1/3)î + (2/3)ĵ + (2/3)k̂`.
2. `a · b = 0` ⇒ `2(1) + λ(-2) + 1(3) = 0` ⇒ `5 - 2λ = 0` ⇒ **`λ = 5/2`**.
3. `(a · b) / |b| = (2 + 6 + 2) / √(1 + 4 + 1) =` **`10 / √6`**.
4. `|a · b|² = |a|²|b|² - |a × b|² = 9(25) - 144 = 225 - 144 = 81` ⇒ **`9`**.
5. `a × b = (1 - (-4))î - (3 - 4)ĵ + (-3 - 1)k̂ = 5î + ĵ - 4k̂`. Area = `|a × b| = √(25 + 1 + 16) =` **`√42`** sq. units.

</details>
