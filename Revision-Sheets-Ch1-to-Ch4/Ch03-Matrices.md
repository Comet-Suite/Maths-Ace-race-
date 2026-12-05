# Chapter 3: Matrices — Master Learning Sheet

> **NCERT Source:** `lemh103.pdf` (Class 12 Core Maths, Chapter 3) | **Board Weightage:** Unit II (10 Marks combined with Ch 4) | **CUET Role:** 3–4 MCQs (15–20 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Think of a **Matrix** as a **neat spreadsheet (or Excel table)** that stores numbers inside square brackets. A matrix with $m$ horizontal **rows** and $n$ vertical **columns** is said to have order $m \times n$ (always read **Rows first, Columns second**).

Why does this chapter exist? Instead of writing 10 messy equations separately, we pack all the numbers into tidy boxes and do arithmetic on the whole box at once!
- **Transpose ($A'$ or $A^T$):** Flip the table sideways so rows become columns and columns become rows.
- **Symmetric Matrix ($A' = A$):** A square table that looks identical after flipping (mirror image across the main top-left-to-bottom-right diagonal).
- **Skew-Symmetric Matrix ($A' = -A$):** Flipping changes every sign to its opposite — which forces **every diagonal element to be $0$**!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Matrix Multiplication ($AB$) — "Row-Dive into Column"
1. **Check compatibility first:** Write the orders side by side: $(m \times n) \cdot (p \times q)$. Multiplication is possible **only if the two inner numbers match ($n = p$)**, and the outer numbers $m \times q$ tell you the answer's order.
2. **Multiply pair-by-pair:** Take Row $i$ of $A$ (horizontally) and Column $j$ of $B$ (vertically), multiply matching positions, and add them up to get the $(i, j)$ entry of $AB$:
   $$c_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}$$
3. **Never swap order:** Usually $AB \neq BA$. Always multiply in the exact order written.

### Method B: Expressing a Square Matrix $A$ as Symmetric + Skew-Symmetric
1. Write $A'$ (flip rows into columns).
2. Compute $P = \frac{1}{2}(A + A')$ and explicitly show $P' = P$ (proving $P$ is symmetric).
3. Compute $Q = \frac{1}{2}(A - A')$ and explicitly show $Q' = -Q$ (proving $Q$ is skew-symmetric).
4. Add $P + Q$ to verify $P + Q = A$.

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Example 5
**Question:** Find the values of $a, b, c,$ and $d$ from the following equation:
$$\begin{bmatrix} 2a + b & a - 2b \\ 5c - d & 4c + 3d \end{bmatrix} = \begin{bmatrix} 4 & -3 \\ 11 & 24 \end{bmatrix}$$

**Solution:**
1. Two matrices of the same order are equal if and only if their corresponding elements are equal:
   $$2a + b = 4 \quad \text{and} \quad a - 2b = -3$$
   $$5c - d = 11 \quad \text{and} \quad 4c + 3d = 24$$
2. Solve the first pair: Multiply $2a + b = 4$ by $2$ to get $4a + 2b = 8$. Add to $a - 2b = -3$:
   $$5a = 5 \Rightarrow a = 1$$
   Substitute $a = 1$ into $2a + b = 4 \Rightarrow 2 + b = 4 \Rightarrow b = 2$.
3. Solve the second pair: Multiply $5c - d = 11$ by $3$ to get $15c - 3d = 33$. Add to $4c + 3d = 24$:
   $$19c = 57 \Rightarrow c = 3$$
   Substitute $c = 3$ into $5c - d = 11 \Rightarrow 15 - d = 11 \Rightarrow d = 4$.
   Thus $a = 1, b = 2, c = 3, d = 4$.

---

### Example 2 (Medium/Board Level) — NCERT Example 22
**Question:** Express the matrix $B = \begin{bmatrix} 2 & -2 & -4 \\ -1 & 3 & 4 \\ 1 & -2 & -3 \end{bmatrix}$ as the sum of a symmetric and a skew-symmetric matrix.

**Solution (Full Step-Marking Format):**
1. Find the transpose $B'$:
   $$B' = \begin{bmatrix} 2 & -1 & 1 \\ -2 & 3 & -2 \\ -4 & 4 & -3 \end{bmatrix}$$
2. Let $P = \frac{1}{2}(B + B')$:
   $$P = \frac{1}{2}\begin{bmatrix} 4 & -3 & -3 \\ -3 & 6 & 2 \\ -3 & 2 & -6 \end{bmatrix} = \begin{bmatrix} 2 & -\frac{3}{2} & -\frac{3}{2} \\ -\frac{3}{2} & 3 & 1 \\ -\frac{3}{2} & 1 & -3 \end{bmatrix}$$
   Check $P'$:
   $$P' = \begin{bmatrix} 2 & -\frac{3}{2} & -\frac{3}{2} \\ -\frac{3}{2} & 3 & 1 \\ -\frac{3}{2} & 1 & -3 \end{bmatrix} = P$$
   Thus $P = \frac{1}{2}(B + B')$ is a **symmetric matrix**.
3. Let $Q = \frac{1}{2}(B - B')$:
   $$Q = \frac{1}{2}\begin{bmatrix} 0 & -1 & -5 \\ 1 & 0 & 6 \\ 5 & -6 & 0 \end{bmatrix} = \begin{bmatrix} 0 & -\frac{1}{2} & -\frac{5}{2} \\ \frac{1}{2} & 0 & 3 \\ \frac{5}{2} & -3 & 0 \end{bmatrix}$$
   Check $Q'$:
   $$Q' = \begin{bmatrix} 0 & \frac{1}{2} & \frac{5}{2} \\ -\frac{1}{2} & 0 & -3 \\ -\frac{5}{2} & 3 & 0 \end{bmatrix} = -Q$$
   Thus $Q = \frac{1}{2}(B - B')$ is a **skew-symmetric matrix**.
4. Verify $P + Q = B$:
   $$P + Q = \begin{bmatrix} 2 & -\frac{3}{2} & -\frac{3}{2} \\ -\frac{3}{2} & 3 & 1 \\ -\frac{3}{2} & 1 & -3 \end{bmatrix} + \begin{bmatrix} 0 & -\frac{1}{2} & -\frac{5}{2} \\ \frac{1}{2} & 0 & 3 \\ \frac{5}{2} & -3 & 0 \end{bmatrix} = \begin{bmatrix} 2 & -2 & -4 \\ -1 & 3 & 4 \\ 1 & -2 & -3 \end{bmatrix} = B$$

---

### Example 3 (Hard/CUET Level) — NCERT Miscellaneous Exercise, Q11 & Q5
**Question (NCERT Misc Q11):** If $A$ is a square matrix such that $A^2 = A$, then $(I + A)^3 - 7A$ is equal to:
(A) $A$   (B) $I - A$   (C) $I$   (D) $3A$

**Solution:**
1. Since $I$ commutes with $A$ ($IA = AI = A$), we can expand $(I + A)^3$ using $(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3$:
   $$(I + A)^3 - 7A = I^3 + 3I^2 A + 3I A^2 + A^3 - 7A$$
2. Use $I^3 = I^2 = I$, $IA = A$, and the given condition $A^2 = A$:
   $$A^3 = A^2 \cdot A = A \cdot A = A^2 = A$$
3. Substitute back:
   $$(I + A)^3 - 7A = I + 3A + 3A + A - 7A = I + 7A - 7A = I$$
   Correct option is **(C) $I$**.

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Counting Matrices Formula (NCERT Ex 3.1 Q10):**
   If a matrix of order $m \times n$ has entries chosen from $k$ possible numbers (e.g., $0$ or $1$ gives $k = 2$), there are $mn$ boxes and each box has $k$ choices, so total possible matrices $= k^{mn}$. For a $3 \times 3$ matrix with entries $0$ or $1$:
   $$2^{3 \times 3} = 2^9 = 512$$
2. **Shortcut 2 — Order Elimination & Scalar Test:**
   - Before multiplying 2 or 3 matrices in an MCQ (like $[1 \times 3][3 \times 3][3 \times 1]$), immediately write the outer orders: the result MUST be $1 \times 1$! This often eliminates 2 options in 3 seconds.
   - For theoretical MCQs like "If $A$ is both symmetric and skew-symmetric" (NCERT Misc Q10), instantly recall: $A' = A$ and $A' = -A \Rightarrow A = -A \Rightarrow 2A = O \Rightarrow A$ is a **zero matrix**.

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Element-wise Squaring):** To find $A^2$, students often square each number inside $A$. **NEVER!** $A^2 = A \times A$ using Row $\times$ Column multiplication.
- **Trap #2 (Wrong Reversal Law):** Writing $(AB)' = A'B'$ is wrong! The transpose reverses the product order:
  $$(AB)' = B' A'$$
  (Same reversal holds for inverses: $(AB)^{-1} = B^{-1} A^{-1}$.)
- **Trap #3 (Adding a Plain Number to a Matrix):** In expressions like $A^2 - 5A + 7I = O$, you can never add $7$ alone; it must be $7I = \begin{bmatrix} 7 & 0 \\ 0 & 7 \end{bmatrix}$.
- **Trap #4 (Zero-Product Fallacy):** If $AB = O$, it does **not** mean $A = O$ or $B = O$ (NCERT Example 15).
- **Trap #5 (Non-zero Diagonal in Skew-Symmetric Matrix):** Every diagonal element of a skew-symmetric matrix MUST be $0$ because $a_{ii} = -a_{ii} \Rightarrow a_{ii} = 0$.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 3.1 Q2):** If a matrix has $24$ elements, what are the possible orders it can have? What if it has $13$ elements?
2. **(Board-Level — NCERT Misc Q5):** If $A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}$, show that $A^2 - 5A + 7I = O$.
3. **(CUET MCQ — NCERT Ex 3.3 Q11):** If $A, B$ are symmetric matrices of the same order, then $AB - BA$ is a:
   (A) Skew-symmetric matrix   (B) Symmetric matrix   (C) Zero matrix   (D) Identity matrix

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. For $24$ elements: $1 \times 24, 24 \times 1, 2 \times 12, 12 \times 2, 3 \times 8, 8 \times 3, 4 \times 6, 6 \times 4$. For $13$ elements (prime): $1 \times 13, 13 \times 1$.
2. $A^2 = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix} = \begin{bmatrix} 8 & 5 \\ -5 & 3 \end{bmatrix}$. Then $A^2 - 5A + 7I = \begin{bmatrix} 8 & 5 \\ -5 & 3 \end{bmatrix} - \begin{bmatrix} 15 & 5 \\ -5 & 10 \end{bmatrix} + \begin{bmatrix} 7 & 0 \\ 0 & 7 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} = O$.
3. **(A) Skew-symmetric matrix**. Since $A' = A$ and $B' = B$, we have $(AB - BA)' = (AB)' - (BA)' = B'A' - A'B' = BA - AB = -(AB - BA)$.

</details>
