# 🟨 Chapter 4: Determinants — Confidence Revision Sheet

> **NCERT Book File:** `lemh104.pdf`  
> **Board Weightage:** Part of **Unit II (10 Marks total with Ch 3)** — **almost ALWAYS includes a 5-Mark `AX = B` Question!**  
> **CUET Weightage:** **3–4 MCQs (15–20 marks)** — `|kA|`, `|adj A|`, Area of Triangle, Collinearity, Row-Cofactor properties!  
> **Amol's Anxiety Fix:** Chapter 4 has **zero guesswork**. The big 5-mark question (`Solve the system of equations using matrix method`) is the exact same 4-step recipe every single year! Practice it 3 times and those 5 marks are practically in your pocket.

---

## 🧠 1. Plain-English Core Concepts

### 1. Determinant (`|A|`) vs Matrix (`[A]`)
- A **Matrix** is a *box of numbers*.
- A **Determinant** is a **single number** calculated from a *square* matrix!
- **2×2 Determinant:** `|a  b ; c  d| = ad - bc` *(Down-right minus Up-right)*.
- **3×3 Determinant (Expand along Row 1 with chessboard signs `+  -  +`):**
  ```text
  | a1  b1  c1 |
  | a2  b2  c2 |  =  +a1(b2·c3 - b3·c2)  -  b1(a2·c3 - a3·c2)  +  c1(a2·b3 - a3·b2)
  | a3  b3  c3 |
  ```
  *Smart Tip:* Expand along whichever row or column has the **most zeros**!

### 2. Area of a Triangle & Collinearity
- Vertices `(x₁, y₁)`, `(x₂, y₂)`, `(x₃, y₃)`:
  `Δ = ½ | x₁  y₁  1 ; x₂  y₂  1 ; x₃  y₃  1 |`
- **Collinear (all 3 points lie on one straight line):** Area `Δ = 0`.
- **Equation of line through `(x₁, y₁)` and `(x₂, y₂)`:** Put `(x, y)` as the 3rd point and set `Δ = 0`!

### 3. Minors (`Mᵢⱼ`), Cofactors (`Aᵢⱼ`), Adjoint (`adj A`) & Inverse (`A⁻¹`)
1. **Minor `Mᵢⱼ`:** Cross out row `i` and column `j`; take the determinant of what's left.
2. **Cofactor `Aᵢⱼ`:** Just Minor `Mᵢⱼ` multiplied by the **chessboard sign** `(-1)^(i+j)`:
   ```text
   +  -  +
   -  +  -
   +  -  +
   ```
   *(Notice only the 4 "diamond" positions `A₁₂, A₂₁, A₂₃, A₃₂` flip sign!)*
3. **Adjoint (`adj A`):** Put all 9 cofactors into a matrix and **TAKE ITS TRANSPOSE!**
4. **Inverse (`A⁻¹`):** `A⁻¹ = (1 / |A|) · adj(A)`.
   - Exists **ONLY IF `|A| ≠ 0`** (`A` is **non-singular**).
   - If `|A| = 0`, `A` is **singular** and `A⁻¹` does NOT exist!

### 4. Solving System of Linear Equations (`AX = B`)
Write equations `a₁x + b₁y + c₁z = d₁`, etc., as **`AX = B`**:
- **Step 1:** Find `|A|`. (Check `|A| ≠ 0` so `A⁻¹` exists!)
- **Step 2:** Find all 9 cofactors → write `adj(A)` (don't forget Transpose!).
- **Step 3:** Write `A⁻¹ = (1 / |A|) adj(A)`.
- **Step 4:** Compute `X = A⁻¹ B = (1 / |A|) (adj A) B`. Multiply `adj(A) × B` first, then divide by `|A|` at the very end!

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Find `k` if Area of triangle is `4` sq. units"** *(NCERT Ex 4.2 Q3)* | Write `½ |...| = ±4` (**USE BOTH `+4` and `-4`!** Gives TWO values of `k`!). |
| **"Show points are collinear"** | Compute `Δ = ½ |...|` and show it equals `0`. |
| **"Find equation of line joining `(1, 3)` and `(0, 0)`"** | Set `| x  y  1 ; 1  3  1 ; 0  0  1 | = 0` and expand! |
| **"`A` is singular, find `x`"** | Simply set **`|A| = 0`** and solve for `x`! |
| **"Verify `A(adj A) = |A|I`"** | Compute `|A|`, find `adj(A)`, multiply `A × adj(A)` → must become `[|A| 0 0 ; 0 |A| 0 ; 0 0 |A|]`. |
| **"Show `A² - 5A + 7I = O`, hence find `A⁻¹`"** *(NCERT Ex 4.4 Q13)* | Do NOT compute `adj(A)`! Multiply equation by `A⁻¹`: `A - 5I + 7A⁻¹ = O` ⇒ `A⁻¹ = (1/7)(5I - A)`. |
| **"Use product `PQ` to solve system of equations"** *(NCERT Example 19)* | Multiply `P × Q`. You'll get `I` (or `kI`). Then `P⁻¹ = Q` (or `Q/k`), so `X = P⁻¹ B = Q B` in 30 seconds! |

---

## 📝 3. Board Step-Marking Blueprint (The Guaranteed 5-Marker!)

**Question:** Solve `x - y + 2z = 7`, `3x + 4y - 5z = -5`, `2x - y + 3z = 12` by matrix method *(NCERT Ex 4.5 Q14)*.
1. **Write Matrix Form (`0.5 mark`):** `AX = B`, clearly writing `A`, `X`, and `B`.
2. **Find `|A|` (`1 mark`):** Show `|A| = 4 ≠ 0`. Write: *"Since `|A| ≠ 0`, `A` is non-singular, so `A⁻¹` exists and the system has a unique solution."*
3. **Find Cofactors & `adj(A)` (`2 marks`):** List `A₁₁, A₁₂, ..., A₃₃` clearly with signs, then write `adj(A) = [Cofactors]ᵀ`.
4. **Compute `A⁻¹` & `X = A⁻¹B` (`1.5 marks`):**  
   **Pro Check Before Submitting:** Plug your final `x, y, z` back into ALL 3 original equations! If all 3 match, you are **100% guaranteed 5/5 marks!**

---

## ⚡ 4. CUET 20-Second Shortcut Corner

Memorize these **6 Golden CUET Formulas** (for any `n × n` matrix `A`, mostly `n = 3` in exams):

1. **`|kA| = kⁿ |A|`**
   - *CUET Q:* If `A` is `3×3` and `|A| = 5`, find `|2A|`.  
   - *Answer:* `2³ × 5 = 8 × 5 = 40`! *(Careful: NOT `2 × 5 = 10`!)*
2. **`|adj A| = |A|^(n - 1)`** *(NCERT Ex 4.4 Q17)*
   - For `3×3`: **`|adj A| = |A|²`**. *(If `|A| = -3`, `|adj A| = (-3)² = 9`!)*
   - For `2×2`: **`|adj A| = |A|`**.
3. **`|A · adj A| = |A|ⁿ`**
   - Since `A(adj A) = |A|I`, for `3×3`: `|A · adj A| = |A|³`.
4. **`|A⁻¹| = 1 / |A|`** *(NCERT Ex 4.4 Q18)*
   - Also **`|(kA)⁻¹| = 1 / (kⁿ |A|)`**.
5. **2×2 `adj(A)` Instant Trick:**
   - For `A = [a  b ; c  d]`, **swap `a ↔ d` and negate `b, c`**: `adj(A) = [d  -b ; -c  a]`.
   - Then `A⁻¹ = [d  -b ; -c  a] / (ad - bc)` in **10 seconds flat!**
6. **Check `|A|` of a `3×3` Skew-Symmetric Matrix:**
   - Diagonal is `0`, opposite signs across diagonal ⇒ **`|A| = 0` ALWAYS!** *(Zero calculation needed!)*

---

## ⚠️ 5. Top 5 Mistake Traps to Avoid

1. **Forgetting the `-` sign on the middle term when expanding `|A|`:** Row 1 signs are **`+`, `-`, `+`**. If `b₁ = -3`, `-b₁` becomes **`+3`**!
2. **Forgetting to TRANSPOSE the cofactor matrix to get `adj(A)`:** Always write `adj(A) = [Aᵢⱼ]ᵀ`!
3. **Forgetting `±` in Area of Triangle when solving for `k`:** If area = `4`, write `½|...| = ±4`, not just `+4`!
4. **In `AX = B`, putting `X = B A⁻¹` instead of `X = A⁻¹ B`:** Matrix multiplication order matters! `A⁻¹` MUST go on the **left**!
5. **Dividing by `|A|` too early:** Keep `1/|A|` outside while doing `adj(A) × B`, and divide at the very last step to avoid ugly fractions!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh104.pdf`)

Just **13 questions** cover almost every Board + CUET question type:
- **Ex 4.1:** Q3, Q4, Q5(i), Q7
- **Ex 4.2:** Q1(ii), Q2, Q3(i), Q4(i)
- **Ex 4.3:** Q3, Q5
- **Ex 4.4:** Q1, Q13, Q17, Q18
- **Ex 4.5:** Q4, Q11, Q14, Q15, Q16 *(plus Example 19!)*

---

## 💪 7. 5-Question Confidence Check

1. If `A` is a `3 × 3` matrix such that `|A| = 4`, find `|3A|` and `|adj A|`.
2. Find `x` if `| 2  4 ; 5  1 | = | 2x  4 ; 6  x |` *(NCERT Ex 4.1 Q7)*.
3. Find `adj(A)` in 10 seconds for `A = [2  3 ; 1  4]`.
4. If `A` is an invertible matrix of order `2` and `|A| = 5`, find `det(A⁻¹)`.
5. If `Δ = |a₁₁ a₁₂ a₁₃ ; a₂₁ a₂₂ a₂₃ ; a₃₁ a₃₂ a₃₃|`, what is `a₁₁A₂₁ + a₁₂A₂₂ + a₁₃A₂₃`?

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `|3A| = 3³ × 4 = 27 × 4 = 108`. `|adj A| = 4^(3-1) = 4² = 16`.
2. `2 - 20 = 2x² - 24` ⇒ `-18 = 2x² - 24` ⇒ `2x² = 6` ⇒ `x² = 3` ⇒ **`x = ±√3`**.
3. Swap `2 ↔ 4`, negate `3, 1`: **`[4  -3 ; -1  2]`**.
4. **`1/5`**.
5. **`0`** (Elements of Row 1 multiplied by Cofactors of Row 2 = always `0`!).

</details>
