# ⚡ 00 — Master Formula & CUET Shortcut Cheat Sheet (Chapters 1 to 4)

> **How to use this sheet:** Keep this beside you whenever you practice. Everything you need to remember for **18 Board Marks** + **CUET MCQs** from Chapters 1–4 is right here.

---

## 1️⃣ Chapter 1: Relations & Functions

### Equivalence Relation Checklist (Set A)
| Property | Meaning in English | Mathematical Condition |
| :--- | :--- | :--- |
| **Reflexive** | Everyone relates to *themselves* (Mirror) | `(a, a) ∈ R` for **all** `a ∈ A` |
| **Symmetric** | *Two-way street* | If `(a, b) ∈ R` ⇒ `(b, a) ∈ R` |
| **Transitive** | *Friend of a friend* | If `(a, b) ∈ R` and `(b, c) ∈ R` ⇒ `(a, c) ∈ R` |
| **Equivalence** | All 3 pass! | Reflexive + Symmetric + Transitive |

### Functions (`f : A → B`)
- **One-One (Injective):** Different inputs ⇒ different outputs.  
  *Board test:* Start with `f(x₁) = f(x₂)` and prove `x₁ = x₂`.
- **Onto (Surjective):** Every element in **Co-domain B** has an arrow hitting it (`Range = Co-domain`).  
  *Board test:* Put `y = f(x)`, solve for `x` in terms of `y`, check if `x` lives in **Domain A** for every `y ∈ B`.
- **Bijective:** Both One-One and Onto (Invertible iff Bijective!).

### ⚡ CUET Counting Shortcuts (If `n(A) = m`, `n(B) = n`)
1. Total relations on `A` = `2^(m²)` (from `A` to `B` = `2^(mn)`).
2. Total reflexive relations on `A` = `2^(m² - m)`.
3. Total symmetric relations on `A` = `2^(m(m+1)/2)`.
4. Total functions from `A` to `B` = `n^m`.
5. Total **one-one** functions from `A` to `B`:
   - If `m > n`: **`0`**
   - If `m ≤ n`: **`nPm = n! / (n - m)!`** (For `A → A`: **`m!`**)
6. Total **bijective** functions from `A` to `A` = **`m!`** (and if `m ≠ n`, **`0`**).
7. **Golden Finite-Set Trick:** If `f : A → A` (finite set) is One-One, it is **automatically Onto** (and vice versa!).

---

## 2️⃣ Chapter 2: Inverse Trigonometric Functions

### The "Two Teams" Principal Value Range Trick
Never mix up negative values again — just split the 6 functions into **Team A** and **Team B**:

| Team | Functions | Range (Principal Branch) | Negative Input Rule (`x > 0`) |
| :--- | :--- | :--- | :--- |
| **Team A (Odd / `[-π/2, π/2]`)** | `sin⁻¹x`, `cosec⁻¹x`, `tan⁻¹x` | `sin⁻¹`: `[-π/2, π/2]`<br>`cosec⁻¹`: `[-π/2, π/2] - {0}`<br>`tan⁻¹`: `(-π/2, π/2)` | **Minus jumps outside!**<br>`sin⁻¹(-x) = -sin⁻¹x`<br>`tan⁻¹(-x) = -tan⁻¹x`<br>`cosec⁻¹(-x) = -cosec⁻¹x` |
| **Team B (π-Team / `[0, π]`)** | `cos⁻¹x`, `sec⁻¹x`, `cot⁻¹x` | `cos⁻¹`: `[0, π]`<br>`sec⁻¹`: `[0, π] - {π/2}`<br>`cot⁻¹`: `(0, π)` | **`π -` rule!**<br>`cos⁻¹(-x) = π - cos⁻¹x`<br>`sec⁻¹(-x) = π - sec⁻¹x`<br>`cot⁻¹(-x) = π - cot⁻¹x` |

### Domains (CUET Favourite!)
- `sin⁻¹x`, `cos⁻¹x`: `x ∈ [-1, 1]`
- `tan⁻¹x`, `cot⁻¹x`: `x ∈ R`
- `sec⁻¹x`, `cosec⁻¹x`: `x ∈ R - (-1, 1)` (i.e., `|x| ≥ 1`)

### Must-Know Identities & Substitutions
- `sin⁻¹x + cos⁻¹x = π/2` (`x ∈ [-1, 1]`)
- `tan⁻¹x + cot⁻¹x = π/2` (`x ∈ R`)
- `sec⁻¹x + cosec⁻¹x = π/2` (`|x| ≥ 1`)
- `tan⁻¹x + tan⁻¹y = tan⁻¹((x + y)/(1 - xy))` *(for `xy < 1`)*
- `2tan⁻¹x = tan⁻¹(2x/(1 - x²)) = sin⁻¹(2x/(1 + x²)) = cos⁻¹((1 - x²)/(1 + x²))`
- **Simplest-Form Substitutions:**
  - See `√(a² - x²)` ⇒ put `x = a sin θ` or `a cos θ`
  - See `√(a² + x²)` ⇒ put `x = a tan θ`
  - See `√(x² - a²)` ⇒ put `x = a sec θ`
  - See `1 - cos x` ⇒ `2 sin²(x/2)` ; See `1 + cos x` ⇒ `2 cos²(x/2)`

---

## 3️⃣ Chapter 3: Matrices

### Core Rules
- **Order:** `Rows × Columns` (`R × C`). Elements = `m × n`.
- **Addition/Subtraction (`A ± B`):** Possible **only** if `A` and `B` have the **exact same order**.
- **Multiplication (`AB`):** Possible iff `(Columns of A) = (Rows of B)`.  
  If `A` is `m × n` and `B` is `n × p`, then `AB` has order **`m × p`**.
- **Warning:** Usually **`AB ≠ BA`** and `AB = O` does **not** mean `A = O` or `B = O`.

### Transpose (`Aᵀ` or `A′`) & Symmetry
- `(Aᵀ)ᵀ = A`, `(kA)ᵀ = kAᵀ`, `(A ± B)ᵀ = Aᵀ ± Bᵀ`
- **Reversal Law (VERY IMPORTANT):** **`(AB)ᵀ = Bᵀ Aᵀ`** *(and `(AB)⁻¹ = B⁻¹ A⁻¹`!)*
- **Symmetric:** `Aᵀ = A` (e.g., `aᵢⱼ = aⱼᵢ`)
- **Skew-Symmetric:** `Aᵀ = -A` ⇒ **All diagonal elements MUST be `0`!** (`aᵢᵢ = 0`)
- **Split any square matrix `A` into Symmetric + Skew-Symmetric:**
  `A = ½(A + Aᵀ) + ½(A - Aᵀ)`  
  *(First part is Symmetric `P`, second part is Skew-Symmetric `Q`.)*

---

## 4️⃣ Chapter 4: Determinants

### Quick Formulas
- **2×2 Determinant:** `|a  b ; c  d| = ad - bc`
- **Area of Triangle** with `(x₁, y₁), (x₂, y₂), (x₃, y₃)`:  
  `Δ = ½ | x₁  y₁  1 ; x₂  y₂  1 ; x₃  y₃  1 |` *(always take `+` value for area; use `±Area` when finding `k`!)*
- **Collinear points:** `Δ = 0`.
- **Cofactor:** `Aᵢⱼ = (-1)^(i+j) Mᵢⱼ` *(remember the chessboard signs `+ - + / - + - / + - +`!)*
- **Row-Cofactor Trap (1-mark MCQ!):**
  - Same row × same row cofactors = **`|A|`** (e.g., `a₁₁A₁₁ + a₁₂A₁₂ + a₁₃A₁₃ = |A|`)
  - One row × *different* row cofactors = **`0`** (e.g., `a₁₁A₂₁ + a₁₂A₂₂ + a₁₃A₂₃ = 0`)

### Adjoint, Inverse & Solving `AX = B`
- **`adj(A)`** = Transpose of the Cofactor Matrix.
- **2×2 `adj(A)` 2-Second Trick:** For `A = [a  b ; c  d]`, **swap diagonal (`a ↔ d`), negate off-diagonal (`b → -b, c → -c`)**:  
  `adj(A) = [d  -b ; -c  a]`!
- **Fundamental Identity:** `A(adj A) = (adj A)A = |A| I`
- **Inverse:** `A⁻¹ = (1 / |A|) adj(A)` *(exists iff **`|A| ≠ 0`**, i.e., `A` is non-singular)*
- **Matrix Method (`AX = B`):**
  - If `|A| ≠ 0`: **Unique solution** `X = A⁻¹ B` (Consistent).
  - If `|A| = 0` and `(adj A)B ≠ O`: **No solution** (Inconsistent).
  - If `|A| = 0` and `(adj A)B = O`: **Infinite solutions or No solution**.

### ⚡ CUET Magic Determinant Formulas (If `A` is `n × n` square matrix)
| Formula | Example for `3 × 3` (`n = 3`) |
| :--- | :--- |
| **`|kA| = kⁿ |A|`** | `|2A| = 2³|A| = 8|A|` |
| **`|AB| = |A| |B|`** | `|A³| = |A|³` |
| **`|Aᵀ| = |A|`** | Determinant never changes on transpose |
| **`|A⁻¹| = 1 / |A|`** | If `|A| = 5`, then `|A⁻¹| = 1/5` |
| **`|adj A| = |A|^(n-1)`** | For `3×3`: **`|adj A| = |A|²`** |
| **`|A · adj A| = |A|ⁿ`** | Because `A(adj A) = |A|I` ⇒ `||A|I| = |A|ⁿ` |
| **`adj(adj A) = |A|^(n-2) A`** | For `3×3`: `adj(adj A) = |A| A` |
| **`|adj(adj A)| = |A|^((n-1)²)`** | For `3×3`: `|A|⁴` |
| **Skew-symmetric of odd order (`3×3`)** | **`|A| = 0`** always! |
