# 🧊 Chapter 11: Three Dimensional Geometry — Confidence Revision Sheet

> **NCERT Book File:** `lemh205.pdf` *(Only **17 pages** — Planes are REMOVED!)*  
> **Board Weightage:** Part of **Unit IV (14 Marks total with Ch 10)** — **almost ALWAYS includes a 5-Mark Shortest Distance Question!**  
> **CUET Weightage:** **3–4 MCQs (15–20 marks)** — Direction Cosines, Standard-Form Line Traps, Perpendicularity (`k`), Shortest Distance!  
> **Amol's Anxiety Fix:** If you learned Chapter 10 (Vectors), **you already know 80% of Chapter 11!** A 3D line `r = a + λ b` is literally just a **starting point `a`** plus a **direction vector `b`**. There are NO Planes in the syllabus anymore!

---

## 🧠 1. Plain-English Core Concepts

### 1. Direction Cosines (`l, m, n`) vs Direction Ratios (`a, b, c`)
Imagine standing at the origin pointing a laser beam in 3D space:
- **Direction Angles (`α, β, γ`):** Angles the line makes with the positive `x, y, z`-axes.
- **Direction Cosines (`l, m, n`):** `l = cos α`, `m = cos β`, `n = cos γ`.  
  **Golden Identity:** **`l² + m² + n² = 1`** *(Think of `(l, m, n)` as a unit vector!)*
- **Direction Ratios (`a, b, c`):** Any 3 numbers proportional to `(l, m, n)`. *(If `(2, -1, -2)` are DRs, `(4, -2, -4)` are also DRs!)*
- **How to convert DRs `(a, b, c)` → DCs `(l, m, n)`:** Just divide by length `r = √(a² + b² + c²)`:
  `l = ± a/r`, `m = ± b/r`, `n = ± c/r`.

### 2. Two Ways to Write the Same Line
Every line needs just **TWO things**:
1. A **Point** it passes through: `a = x₁î + y₁ĵ + z₁k̂`
2. A **Direction** vector it goes along: `b = aî + bĵ + ck̂`

| Form | Formula | How to Read It Instantly |
| :--- | :--- | :--- |
| **Vector Form** | **`r = (x₁î + y₁ĵ + z₁k̂) + λ(aî + bĵ + ck̂)`** | Point = first bracket; Direction = bracket after `λ` |
| **Cartesian Form** | **`(x - x₁)/a = (y - y₁)/b = (z - z₁)/c`** | Point = **`(x₁, y₁, z₁)`** (flip signs!); Direction = **`(a, b, c)`** (denominators!) |

> **IMPORTANT:** You can convert Vector ↔ Cartesian in **5 seconds** just by swapping `(x₁, y₁, z₁)` and `(a, b, c)`!

### 3. Angle, Perpendicular & Parallel Lines
Just look at the two **direction vectors `b₁ = (a₁, b₁, c₁)` and `b₂ = (a₂, b₂, c₂)`** (ignore the starting points!):
- **Angle:** `cos θ = |b₁ · b₂| / (|b₁||b₂|)`
- **Perpendicular (`L₁ ⊥ L₂`):** **`a₁a₂ + b₁b₂ + c₁c₂ = 0`** *(Dot product = 0!)*
- **Parallel (`L₁ ∥ L₂`):** **`a₁/a₂ = b₁/b₂ = c₁/c₂`**

### 4. Shortest Distance Between Two Lines (The Guaranteed 5-Marker!)
- **Skew Lines** (not parallel, never intersect — like a bridge road over a highway):
  **`d = | (a₂ - a₁) · (b₁ × b₂) | / | b₁ × b₂ |`**
- **Parallel Lines** (when `b₁` and `b₂` are same or proportional, use common `b`):
  **`d = | b × (a₂ - a₁) | / | b |`**
- **Intersecting Lines:** If `d = 0`, the two lines **intersect**!

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Line makes equal angles with coordinate axes"** | `α = β = γ` ⇒ `l = m = n`. Since `3l² = 1`, DCs are **`(±1/√3, ±1/√3, ±1/√3)`**! |
| **"Line makes angles `90°, 135°, 45°` with axes"** *(NCERT Ex 11.1 Q1)* | Just take `cos` of each: `cos 90° = 0`, `cos 135° = -1/√2`, `cos 45° = 1/√2`. |
| **Weird Cartesian line like `(1 - x)/3 = (7y - 14)/2p = (z - 3)/2`** *(NCERT Ex 11.2 Q10)* | **STOP! Fix it to standard form FIRST!** Pull coefficients of `x, y, z` out to make them `+1`: `(x - 1)/(-3) = (y - 2)/(2p/7) = (z - 3)/2`. THEN read DRs! |
| **"Line in `r = (1 - t)î + (t - 2)ĵ + (3 - 2t)k̂` form"** *(NCERT Ex 11.2 Q15)* | Separate numbers without `t` and numbers with `t`: `r = (î - 2ĵ + 3k̂) + t(-î + ĵ - 2k̂)`! Now `a` and `b` are crystal clear! |
| **"Find shortest distance between two lines"** | Pull out `a₁, b₁, a₂, b₂` → compute `a₂ - a₁` → compute `b₁ × b₂` → dot them → divide by `|b₁ × b₂|`! |
| **"Line passing through `(1,2,-4)` and `⊥` to two given lines"** *(NCERT Misc Q5)* | Its direction `b` MUST be **`b₁ × b₂`**! Find `b₁ × b₂`, then write `r = a + λ(b₁ × b₂)`! |

---

## 📝 3. Board Step-Marking Blueprint (The Guaranteed 5-Marker!)

**Question:** Find the shortest distance between `r = (î + 2ĵ + 3k̂) + λ(î - 3ĵ + 2k̂)` and `r = (4î + 5ĵ + 6k̂) + μ(2î + 3ĵ + k̂)` *(NCERT Ex 11.2 Q14)*.
1. **Extract vectors (`1 mark`):** Clearly write `a₁, b₁, a₂, b₂`. *(Check `b₁` is not proportional to `b₂` → skew lines!)*
2. **Compute `a₂ - a₁` (`0.5 mark`):** `(4-1)î + (5-2)ĵ + (6-3)k̂ = 3î + 3ĵ + 3k̂`.
3. **Compute `b₁ × b₂` & its magnitude (`2 marks`):**
   - `b₁ × b₂ = | î ĵ k̂ ; 1 -3 2 ; 2 3 1 | = -9î + 3ĵ + 9k̂`
   - `|b₁ × b₂| = √((-9)² + 3² + 9²) = √171 = 3√19`.
4. **Apply formula (`1.5 marks`):**
   - `(a₂ - a₁) · (b₁ × b₂) = 3(-9) + 3(3) + 3(9) = -27 + 9 + 27 = 9`.
   - `d = |9| / (3√19) =` **`3 / √19` units**. *(Never forget `|...|` absolute value and "units"!)*

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **The `sin²α + sin²β + sin²γ` Trick:**
   - CUET loves asking `sin²α + sin²β + sin²γ = ?`
   - Convert `sin² = 1 - cos²`: `(1 - l²) + (1 - m²) + (1 - n²) = 3 - (l² + m² + n²) = 3 - 1 =` **`2`**!
   - Also **`cos 2α + cos 2β + cos 2γ = -1`**! *(Because `2(l²+m²+n²) - 3 = 2 - 3 = -1`)*
2. **Reading Standard Form Trap in 5 Seconds:**
   - Given `(2x - 4)/3 = (3 - y)/2 = (z + 1)/5`, NEVER answer `(3, 2, 5)`!
   - Divide top & bottom by each variable's coefficient: `(x - 2)/(3/2) = (y - 3)/(-2) = (z + 1)/5` ⇒ DRs are `(3/2, -2, 5)` or `(3, -4, 10)`!
3. **Which Coordinate Axis Is Parallel? (NCERT Misc Q2):**
   - Line parallel to **x-axis** has direction **`î`** (DCs: `1, 0, 0`), Cartesian: `y = 0, z = 0` or `(x - 0)/1 = (y - 0)/0 = (z - 0)/0`.
   - *(Note: `0` in denominator of Cartesian line means that coordinate stays constant!)*
4. **If Two Lines Are Parallel (`b₁ = k b₂`):**
   - Notice `b₁ × b₂ = 0`! If you try the skew-lines formula, you'll get `0/0` — immediately switch to the **parallel-lines formula** `|b × (a₂ - a₁)| / |b|`!

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Reading DRs without making coefficients of `x, y, z` equal to `+1`:** Biggest trap in CBSE & CUET! Always rewrite `(2x - 1)` as `2(x - 1/2)` and `(1 - x)` as `-(x - 1)`.
2. **Writing `(x + 2)/3` gives point `(+2, ...)`:** WRONG! Standard form is `(x - x₁)`, so `(x + 2)` means **`x₁ = -2`**!
3. **Using the Skew-Lines formula when `b₁ ∥ b₂`:** Always check `a₁/a₂ = b₁/b₂ = c₁/c₂` first!
4. **Negative Distance:** Always keep the modulus **`|...|`** around the dot product `(a₂ - a₁)·(b₁ × b₂)` — distance can NEVER be negative!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh205.pdf`)

Just **11 questions** cover 95% of Boards & CUET:
- **Ex 11.1:** Q1, Q3, Q4, Q5
- **Ex 11.2:** Q3, Q5, Q9(i), Q10, Q12, Q14, Q15
- **Misc Ex:** Q2, Q3, Q4, Q5

---

## 💪 7. 5-Question Confidence Check

1. If a line has direction ratios `2, -1, -2`, find its direction cosines.
2. What is the value of `sin²α + sin²β + sin²γ` for any line in 3D space?
3. Find the point and direction vector of the line `(5 - x)/3 = (y + 4)/7 = (2z - 6)/4`.
4. Find `p` if the lines `(x - 1)/3 = (y - 2)/(2p) = (z - 3)/2` and `(x - 1)/(3p) = (y - 5)/1 = (z - 6)/(-5)` are perpendicular.
5. Check if lines `r = (î + ĵ) + λ(2î - ĵ + k̂)` and `r = (2î + ĵ - k̂) + μ(4î - 2ĵ + 2k̂)` are skew or parallel.

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `r = √(4 + 1 + 4) = 3` ⇒ **`(2/3, -1/3, -2/3)`**.
2. **`2`**.
3. Rewrite in standard form: `(x - 5)/(-3) = (y + 4)/7 = (z - 3)/2`. Point = **`(5, -4, 3)`**, Direction = **`(-3, 7, 2)`**.
4. `3(3p) + (2p)(1) + 2(-5) = 0` ⇒ `11p = 10` ⇒ **`p = 10/11`**.
5. Look at directions: `b₂ = 4î - 2ĵ + 2k̂ = 2(2î - ĵ + k̂) = 2b₁` ⇒ **Parallel!** (Use parallel-lines distance formula!).

</details>
