# 🟩 Chapter 3: Matrices — Confidence Revision Sheet

> **NCERT Book File:** `lemh103.pdf`  
> **Board Weightage:** Part of **Unit II (10 Marks total with Ch 4)** — guaranteed easy marks!  
> **CUET Weightage:** **3–4 MCQs (15–20 marks)** — Order, Symmetric/Skew-Symmetric tricks, Matrix Equations (`A² - 5A + 7I = O`)!  
> **Amol's Anxiety Fix:** **Start your revision HERE on 26th Nov!** A matrix is literally just a neat Excel table of numbers. There is no Calculus, no Trigonometry (except 1–2 easy questions), and almost every mark comes from careful arithmetic.

---

## 🧠 1. Plain-English Core Concepts

### 1. Order & Elements ("RC = Rows × Columns")
- **Always remember `R × C`** (like **R**oyal **C**hallengers, or **R**ows first, **C**olumns second).
- Rows go **across (horizontal)**; Columns go **down (vertical)**.
- Element `a₂₃` means **2nd Row, 3rd Column**.
- If a matrix has `24` elements, possible orders are all factor pairs `(1×24), (24×1), (2×12), (12×2), (3×8), (8×3), (4×6), (6×4)`. *(If prime like `13`, only `1×13` and `13×1`!)*

### 2. Types of Square Matrices (`m = n`)
- **Diagonal Matrix:** Everyone outside the main top-left-to-bottom-right diagonal is `0`.
- **Scalar Matrix:** A diagonal matrix where all diagonal numbers are the **same** (`k`).
- **Identity Matrix (`I`):** A diagonal matrix where all diagonal numbers are **`1`** (`I² = I`, `AI = IA = A`).
- **Zero Matrix (`O`):** Every entry is `0`.

### 3. Matrix Multiplication (`AB`) — The "Row-Dive into Column" Rule
You can multiply `A` (order `m × n`) and `B` (order `p × q`) **ONLY IF the inner numbers match (`n = p`)**.
- The outer numbers give the answer's order: **`m × q`**!
- **How to multiply:** Take the **1st Row of A** horizontally, turn it vertically onto the **1st Column of B**, multiply pair-by-pair, and add!
  ```text
  [a  b] [x]   [ax + by]
  [c  d] [y] = [cx + dy]
  ```
- **Golden Warning:** `AB` is usually **NOT** equal to `BA`! Always multiply in the **exact order written**.

### 4. Transpose (`Aᵀ` or `A′`) & Symmetric / Skew-Symmetric
- **Transpose:** Flip rows into columns! (Order `m × n` becomes `n × m`.)
- **Reversal Law (CUET Super-Favourite):** **`(AB)ᵀ = Bᵀ Aᵀ`** *(Notice the order flips!)*
- **Symmetric Matrix (`Aᵀ = A`):** Mirror image across the main diagonal (`aᵢⱼ = aⱼᵢ`).
- **Skew-Symmetric Matrix (`Aᵀ = -A`):**
  1. Opposite signs across the main diagonal (`aᵢⱼ = -aⱼᵢ`).
  2. **ALL diagonal elements MUST be `0`!** (`a₁₁ = a₂₂ = a₃₃ = 0`). *(Because `aᵢᵢ = -aᵢᵢ ⇒ 2aᵢᵢ = 0 ⇒ aᵢᵢ = 0`!)*
- **The Split Formula (Guaranteed 3-Mark Board Question!):**
  Every square matrix `A` can be written as `P + Q` where:
  - `P = ½(A + Aᵀ)` → **Symmetric**
  - `Q = ½(A - Aᵀ)` → **Skew-Symmetric**

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What You See in the Question | Instant Action |
| :--- | :--- |
| **"Construct a `2×2` or `3×4` matrix where `aᵢⱼ = ...`"** | Make a blank grid first with positions `a₁₁, a₁₂...`, then plug `i` (row) and `j` (col) one by one! |
| **Two matrices with `=` between them** | They must have the same order — simply equate matching boxes to get simple equations for `x, y, z`. |
| **"Find `A² - 5A + 7I`"** | First compute **`A² = A × A`** *(NEVER square each element individually!!)*, then compute `5A` and `7I` (`7` on diagonal, `0` elsewhere), then add/subtract. |
| **"`[1  x  1] × [3×3] × [column] = O`, find `x`"** *(NCERT Misc Q4, Q6)* | Multiply first two matrices (`1×3` × `3×3` = `1×3`), then multiply by the `3×1` column to get a `1×1` equation = `0`! |
| **"Express `A` as sum of symmetric & skew-symmetric"** | Find `Aᵀ`, compute `P = ½(A + Aᵀ)`, prove `Pᵀ = P`, compute `Q = ½(A - Aᵀ)`, prove `Qᵀ = -Q`, show `P + Q = A`. |
| **"`A` and `B` are symmetric; what is `AB - BA`?"** *(NCERT Ex 3.3 Q11)* | Take transpose: `(AB - BA)ᵀ = (AB)ᵀ - (BA)ᵀ = BᵀAᵀ - AᵀBᵀ = BA - AB = -(AB - BA)` ⇒ **Skew-Symmetric!** |

---

## 📝 3. Board Step-Marking Blueprints

### Blueprint A: Express `A` as Sum of Symmetric & Skew-Symmetric *(NCERT Ex 3.3 Q10)*
1. Write `A`, then write `Aᵀ` clearly. *(0.5 mark)*
2. Let `P = ½(A + Aᵀ)`. Compute `P` and explicitly show `Pᵀ = P` ("Hence `P` is symmetric"). *(1 mark)*
3. Let `Q = ½(A - Aᵀ)`. Compute `Q` and explicitly show `Qᵀ = -Q` ("Hence `Q` is skew-symmetric"). *(1 mark)*
4. Show `P + Q = A` by adding the matrices at the end! *(0.5 mark)*

### Blueprint B: Matrix Polynomial (`Show A² - 5A + 7I = O`, NCERT Misc Q5)
1. Compute `A² = A · A` showing the row × column arithmetic clearly.
2. Write `5A` and `7I = [7 0 ; 0 7]`.
3. Substitute into `A² - 5A + 7I` and show every box becomes `0 = O`.
4. *(Bonus if asked "Hence find `A⁻¹`")*: Multiply by `A⁻¹` ⇒ `A - 5I + 7A⁻¹ = O` ⇒ `A⁻¹ = (1/7)(5I - A)`.

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **Number of possible matrices of order `m × n` with 2 entries (say `0` or `1`):**
   - Total boxes = `m × n`. Each box has `2` choices ⇒ **`2^(mn)`**!
   - *Example:* `3×3` matrix with entries `0` or `1` = `2⁹ = 512`. *(With 3 choices `0, 1, 2` ⇒ `3⁹`!)*
2. **If `A` is BOTH Symmetric and Skew-Symmetric:**
   - `Aᵀ = A` AND `Aᵀ = -A` ⇒ `A = -A` ⇒ `2A = O` ⇒ **`A` MUST be a Zero Matrix `O`!** *(NCERT Misc Q10)*
3. **Power-Matrix Trick (`A² = A`, find `(I + A)³ - 7A`, NCERT Misc Q11):**
   - Expand like algebra `(1 + A)³ = I + 3A + 3A² + A³` (valid because `I` commutes with everything!).
   - Replace `A² = A` and `A³ = A²·A = A·A = A`:
   - `I + 3A + 3A + A - 7A = I + 7A - 7A =` **`I`**!
4. **Row × Column Order Check (5-Second Elimination):**
   - Before multiplying in a CUET MCQ, check the **order** of the result! Often 2 out of 4 options have the wrong order and get eliminated instantly.
5. **`trace` / Diagonal Check for Skew-Symmetric MCQs:**
   - Spot a matrix whose diagonal has non-zero entries? It can **NEVER** be skew-symmetric!

---

## ⚠️ 5. Top 5 Mistake Traps to Avoid

1. **Squaring each entry to get `A²`:** NEVER do `[a  b ; c  d]² = [a²  b² ; c²  d²]`! Always multiply `A × A`!
2. **Writing `(AB)ᵀ = Aᵀ Bᵀ`:** WRONG! It reverses: **`(AB)ᵀ = Bᵀ Aᵀ`**.
3. **Writing `A² - 5A + 7 = O`:** You CANNOT add a plain number `7` to a matrix! It MUST be **`7I`**.
4. **Assuming `AB = O` means `A = O` or `B = O`:** False for matrices! *(NCERT Example 15)*
5. **Sign slips during multiplication:** Always use your left finger on the **row of A** and right finger on the **column of B** so your eyes don't jump rows!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh103.pdf`)

Just **12 questions** make this chapter rock-solid:
- **Ex 3.1:** Q2, Q4(i), Q5(i), Q6, Q7
- **Ex 3.2:** Q3(ii, iii), Q7(ii), Q13, Q16, Q18
- **Ex 3.3:** Q3, Q10(ii), Q11, Q12
- **Misc Ex:** Q4, Q5, Q6, Q10, Q11

---

## 💪 7. 5-Question Confidence Check

1. What is the number of all possible matrices of order `2 × 3` with each entry `0` or `1`?
2. If `A` is of order `3 × 2` and `B` is of order `2 × 4`, what is the order of `AB`? Does `BA` exist?
3. Find `x, y, z` if `[0  2y  z ; x  y  -z ; x  -y  z]` is a skew-symmetric matrix? *(Wait: check diagonal — diagonal has `0, y, z`, so for skew-symmetric what must `y` and `z` be?)*
4. If `A` and `B` are symmetric matrices of the same order, is `AB + BA` symmetric or skew-symmetric?
5. If `A = [1  2 ; 3  4]`, compute `A²`.

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. `2^(2×3) = 2⁶ = 64`.
2. `AB` has order **`3 × 4`**. `BA` does **NOT** exist (`4 ≠ 3`).
3. Diagonal entries of a skew-symmetric matrix must be `0`, so **`y = 0, z = 0`**! (And `a₂₁ = -a₁₂ ⇒ x = -2y = 0`, wait — checking `(3,1)` vs `(1,3)`: `x = -z = 0`, so `x = y = z = 0`.)
4. `(AB + BA)ᵀ = BᵀAᵀ + AᵀBᵀ = BA + AB = AB + BA` ⇒ **Symmetric!** *(Whereas `AB - BA` is Skew-Symmetric!)*
5. `A² = [1·1+2·3   1·2+2·4 ; 3·1+4·3   3·2+4·4] = [7  10 ; 15  22]`.

</details>
