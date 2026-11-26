# ⚡ 00 — Master Formula & CUET Shortcut Cheat Sheet (Chapters 10 to 13)

> **Total Weightage:** **27 / 80 Board Marks** + **14–18 CUET MCQs** — **ZERO Calculus!**

---

## 1️⃣ Chapter 10: Vector Algebra (`lemh204.pdf`)

Let `a = a₁î + a₂ĵ + a₃k̂` and `b = b₁î + b₂ĵ + b₃k̂`.

| Concept | Formula |
| :--- | :--- |
| **Magnitude** | `|a| = √(a₁² + a₂² + a₃²)` |
| **Unit Vector along `a`** | `â = a / |a|` *(Vector of magnitude `k` along `a`: `± k (a / |a|)`)* |
| **Vector joining `P → Q`** | `PQ = Position(Q) - Position(P) = (x₂-x₁)î + (y₂-y₁)ĵ + (z₂-z₁)k̂` |
| **Section Formula** | Internal (`m:n`): `(m b + n a)/(m + n)` ; External: `(m b - n a)/(m - n)` |
| **Dot Product (`a · b`)** | `a₁b₁ + a₂b₂ + a₃b₃` = `|a||b| cos θ` *(Scalar answer!)* |
| **Perpendicular (`a ⊥ b`)** | **`a · b = 0`** |
| **Projection of `a` ON `b`** | **`(a · b) / |b|`** *(Denominator = magnitude of the vector **ON** which it falls!)* |
| **Cross Product (`a × b`)** | `| î  ĵ  k̂ ; a₁ a₂ a₃ ; b₁ b₂ b₃ |` ; `|a × b| = |a||b| sin θ` *(Vector!)* |
| **Parallel / Collinear (`a ∥ b`)** | **`a × b = 0`** or `a₁/b₁ = a₂/b₂ = a₃/b₃` (`a = λb`) |
| **Unit Vector `⊥` to both `a, b`** | `± (a × b) / |a × b|` |
| **Area of Triangle** | `½ |a × b|` *(adjacent sides `a, b`)* ; `½ |AB × AC|` *(vertices `A, B, C`)* |
| **Area of Parallelogram** | `|a × b|` *(adjacent sides)* ; `½ |d₁ × d₂|` *(diagonals `d₁, d₂`)* |
| **Scalar Identity Trick** | `|a + b|² = |a|² + |b|² + 2(a · b)` ; `|a - b|² = |a|² + |b|² - 2(a · b)` |
| **Lagrange's Identity (CUET!)** | **`|a × b|² + (a · b)² = |a|² |b|²`** |

---

## 2️⃣ Chapter 11: Three Dimensional Geometry (`lemh205.pdf`)

*(Note: Planes are NOT in the syllabus — only Lines!)*

### Direction Cosines (`l, m, n`) & Direction Ratios (`a, b, c`)
- `l = cos α`, `m = cos β`, `n = cos γ` and **`l² + m² + n² = 1`**
- **CUET Trap:** `sin²α + sin²β + sin²γ = 2`! *(Because `(1-l²) + (1-m²) + (1-n²) = 3 - 1 = 2`)*
- From DRs `(a, b, c)` to DCs: `l = ± a / √(a² + b² + c²)`, etc.
- DRs of line joining `(x₁, y₁, z₁)` & `(x₂, y₂, z₂)`: `(x₂ - x₁, y₂ - y₁, z₂ - z₁)`.

### Equations of a Line
- **Passing through `a (x₁, y₁, z₁)` with direction `b (a, b, c)`:**
  - Vector: **`r = a + λ b`**
  - Cartesian: **`(x - x₁)/a = (y - y₁)/b = (z - z₁)/c`** *(Standard form: `x, y, z` MUST have coefficient `+1`!)*
- **Passing through two points `(x₁, y₁, z₁)` and `(x₂, y₂, z₂)`:**
  - `(x - x₁)/(x₂ - x₁) = (y - y₁)/(y₂ - y₁) = (z - z₁)/(z₂ - z₁)`

### Angle, Perpendicularity & Shortest Distance (`r = a₁ + λb₁`, `r = a₂ + μb₂`)
- **Angle:** `cos θ = |b₁ · b₂| / (|b₁||b₂|)`
- **Perpendicular (`L₁ ⊥ L₂`):** `b₁ · b₂ = 0` ⇒ `a₁a₂ + b₁b₂ + c₁c₂ = 0`
- **Parallel (`L₁ ∥ L₂`):** `a₁/a₂ = b₁/b₂ = c₁/c₂`
- **Shortest Distance (Skew Lines — 5-Marker!):**
  **`d = | (a₂ - a₁) · (b₁ × b₂) | / | b₁ × b₂ |`**
  *(If `d = 0`, the lines **intersect**!)*
- **Shortest Distance (Parallel Lines, `b₁ = b₂ = b`):**
  **`d = | b × (a₂ - a₁) | / | b |`**

---

## 3️⃣ Chapter 12: Linear Programming (`lemh206.pdf`)

- **Objective Function:** `Z = ax + by` (to Maximise or Minimise).
- **Corner Point Theorem:** The optimal value ALWAYS happens at a **corner point (vertex)** of the feasible region.
- **Equal at Two Corners:** Every point on the **line segment** joining those two corners gives the same optimal value!
- **Unbounded Region Extra Step:**
  - After finding `M` (max) or `m` (min) at corners, graph `ax + by > M` (for Max) or `ax + by < m` (for Min) as a **dotted line**.
  - If it has **NO common point** with feasible region ⇒ `M` (or `m`) IS the answer!
  - If it **overlaps** the feasible region ⇒ **No Maximum / No Minimum**!

---

## 4️⃣ Chapter 13: Probability (`lemh207.pdf`)

| Rule / Theorem | Formula |
| :--- | :--- |
| **Conditional Probability** | `P(E | F) = P(E ∩ F) / P(F)` *(where `P(F) ≠ 0`)* |
| **Complement inside Conditional** | `P(E' | F) = 1 - P(E | F)` |
| **Union (`∪`)** | `P(A ∪ B) = P(A) + P(B) - P(A ∩ B)` |
| **Multiplication Theorem** | `P(E ∩ F) = P(E) · P(F | E)` |
| **Independent Events** | **`P(E ∩ F) = P(E) · P(F)`** *(also `P(E | F) = P(E)`)*<br>If `E, F` independent ⇒ `(E', F)`, `(E, F')`, `(E', F')` are ALL independent! |
| **At Least One (Independent)** | **`P(at least one of A, B) = 1 - P(A') P(B')`** |
| **Total Probability** | `P(A) = P(E₁)P(A|E₁) + P(E₂)P(A|E₂) + ... + P(Eₙ)P(A|Eₙ)` |
| **Bayes' Theorem (5-Marker!)** | `P(Eᵢ | A) = [ P(Eᵢ) P(A | Eᵢ) ] / [ Σ P(Eⱼ) P(A | Eⱼ) ]` |
