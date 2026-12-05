# Chapter 4: Determinants — Master Learning Sheet

> **NCERT Source:** `lemh104.pdf` (Class 12 Core Maths, Chapter 4) | **Board Weightage:** Unit II (10 Marks combined with Ch 3 — almost always a 5-mark $AX = B$ question!) | **CUET Role:** 3–4 MCQs (15–20 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

If a **Matrix** is a box of numbers, a **Determinant** ($|A|$) is a **single magic number** calculated from a *square* matrix.

What does that single number tell you? Think of a system of 3 equations ($AX = B$) like a **lock**:
- If $|A| \neq 0$ (non-singular), the lock clicks open cleanly and gives **exactly ONE unique solution** ($X = A^{-1}B$).
- If $|A| = 0$ (singular), the matrix has **no inverse**, and the equations either collapse or clash.

We also use determinants to find the **Area of a Triangle** (just drop the 3 corner points into a $3 \times 3$ box with a column of $1$s!) and to build the **Adjoint** ($\text{adj } A$) so we can find $A^{-1}$.

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Solving $AX = B$ (The Guaranteed 5-Mark Board Recipe)
1. **Pack into Matrix Form:** Write $AX = B$, listing $A$, $X$, and $B$ clearly.
2. **Check $|A| \neq 0$:** Expand $|A|$ along Row 1 using the chessboard signs $+, -, +$:
   $$|A| = a_{11}(a_{22}a_{33} - a_{23}a_{32}) - a_{12}(a_{21}a_{33} - a_{23}a_{31}) + a_{13}(a_{21}a_{32} - a_{22}a_{31})$$
   State: *"Since $|A| \neq 0$, $A$ is non-singular, so $A^{-1}$ exists and the system has a unique solution."*
3. **Find Cofactors ($A_{ij} = (-1)^{i+j} M_{ij}$):** Calculate all 9 minors and apply the chessboard signs $\begin{bmatrix} + & - & + \\ - & + & - \\ + & - & + \end{bmatrix}$.
4. **Take Transpose to get $\text{adj}(A)$:** Put the 9 cofactors into a matrix and **flip rows into columns**: $\text{adj}(A) = [A_{ij}]'$.
5. **Find $X = A^{-1}B$:** Write $A^{-1} = \frac{1}{|A|} \text{adj}(A)$, multiply $\text{adj}(A) \cdot B$ first, and divide by $|A|$ at the very end!

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Example 6 & Example 5
**Question (NCERT Example 6):** Find the area of the triangle whose vertices are $(3, 8)$, $(-4, 2)$ and $(5, 1)$.

**Solution:**
1. The area of the triangle with vertices $(x_1, y_1), (x_2, y_2), (x_3, y_3)$ is:
   $$\Delta = \frac{1}{2} \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix}$$
2. Substitute the points $(3, 8)$, $(-4, 2)$, $(5, 1)$:
   $$\Delta = \frac{1}{2} \begin{vmatrix} 3 & 8 & 1 \\ -4 & 2 & 1 \\ 5 & 1 & 1 \end{vmatrix}$$
3. Expand along Row 1:
   $$\Delta = \frac{1}{2} [ 3(2 - 1) - 8(-4 - 5) + 1(-4 - 10) ]$$
   $$= \frac{1}{2} [ 3(1) - 8(-9) + 1(-14) ] = \frac{1}{2} [ 3 + 72 - 14 ] = \frac{61}{2} \text{ sq. units}$$

---

### Example 2 (Medium/Board Level) — NCERT Example 18
**Question:** The sum of three numbers is $6$. If we multiply the third number by $3$ and add the second number to it, we get $11$. By adding first and third numbers, we get double of the second number. Represent it algebraically and find the numbers using matrix method.

**Solution (Full Step-Marking Format):**
1. Let the numbers be $x, y, z$. The equations are:
   $$x + y + z = 6, \quad y + 3z = 11, \quad x - 2y + z = 0$$
2. Write in matrix form $AX = B$:
   $$A = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 1 & -2 & 1 \end{bmatrix}, \quad X = \begin{bmatrix} x \\ y \\ z \end{bmatrix}, \quad B = \begin{bmatrix} 6 \\ 11 \\ 0 \end{bmatrix}$$
3. Find $|A|$:
   $$|A| = 1(1 + 6) - 1(0 - 3) + 1(0 - 1) = 7 + 3 - 1 = 9 \neq 0$$
   Since $|A| \neq 0$, $A^{-1}$ exists and the system has a unique solution.
4. Find all 9 cofactors of $A$:
   $$A_{11} = +(1 + 6) = 7, \quad A_{12} = -(0 - 3) = 3, \quad A_{13} = +(0 - 1) = -1$$
   $$A_{21} = -(1 + 2) = -3, \quad A_{22} = +(1 - 1) = 0, \quad A_{23} = -(-2 - 1) = 3$$
   $$A_{31} = +(3 - 1) = 2, \quad A_{32} = -(3 - 0) = -3, \quad A_{33} = +(1 - 0) = 1$$
5. Write $\text{adj}(A)$ (transpose of cofactor matrix) and $A^{-1}$:
   $$\text{adj } A = \begin{bmatrix} 7 & -3 & 2 \\ 3 & 0 & -3 \\ -1 & 3 & 1 \end{bmatrix}, \quad A^{-1} = \frac{1}{9} \begin{bmatrix} 7 & -3 & 2 \\ 3 & 0 & -3 \\ -1 & 3 & 1 \end{bmatrix}$$
6. Compute $X = A^{-1} B$:
   $$\begin{bmatrix} x \\ y \\ z \end{bmatrix} = \frac{1}{9} \begin{bmatrix} 7 & -3 & 2 \\ 3 & 0 & -3 \\ -1 & 3 & 1 \end{bmatrix} \begin{bmatrix} 6 \\ 11 \\ 0 \end{bmatrix} = \frac{1}{9} \begin{bmatrix} 42 - 33 + 0 \\ 18 + 0 + 0 \\ -6 + 33 + 0 \end{bmatrix} = \frac{1}{9} \begin{bmatrix} 9 \\ 18 \\ 27 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}$$
   Hence the three numbers are $x = 1, y = 2, z = 3$.

---

### Example 3 (Hard/CUET Level) — NCERT Example 19 & Ex 4.4 Q15
**Question (NCERT Example 19):** Use product $\begin{bmatrix} 1 & -1 & 2 \\ 0 & 2 & -3 \\ 3 & -2 & 4 \end{bmatrix} \begin{bmatrix} -2 & 0 & 1 \\ 9 & 2 & -3 \\ 6 & 1 & -2 \end{bmatrix}$ to solve the system of equations $x - y + 2z = 1$, $2y - 3z = 1$, $3x - 2y + 4z = 2$.

**Solution:**
1. Multiply the two matrices:
   $$\begin{bmatrix} 1 & -1 & 2 \\ 0 & 2 & -3 \\ 3 & -2 & 4 \end{bmatrix} \begin{bmatrix} -2 & 0 & 1 \\ 9 & 2 & -3 \\ 6 & 1 & -2 \end{bmatrix} = \begin{bmatrix} -2 - 9 + 12 & 0 - 2 + 2 & 1 + 3 - 4 \\ 0 + 18 - 18 & 0 + 4 - 3 & 0 - 6 + 6 \\ -6 - 18 + 24 & 0 - 4 + 4 & 3 + 6 - 8 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} = I$$
2. Since $AB = I$, the second matrix IS directly $A^{-1}$! You do **not** need cofactors at all:
   $$A^{-1} = \begin{bmatrix} -2 & 0 & 1 \\ 9 & 2 & -3 \\ 6 & 1 & -2 \end{bmatrix}$$
3. Solve $X = A^{-1} B$:
   $$\begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} -2 & 0 & 1 \\ 9 & 2 & -3 \\ 6 & 1 & -2 \end{bmatrix} \begin{bmatrix} 1 \\ 1 \\ 2 \end{bmatrix} = \begin{bmatrix} -2 + 0 + 2 \\ 9 + 2 - 6 \\ 6 + 1 - 4 \end{bmatrix} = \begin{bmatrix} 0 \\ 5 \\ 3 \end{bmatrix}$$
   Hence $x = 0, y = 5, z = 3$.

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — The Determinant Power Formulas (Order $n \times n$):**
   Never construct a matrix when CUET gives you $|A|$! Use these instant formulas (mostly $n = 3$):
   - $$|kA| = k^n |A|$$ (For $3 \times 3$: $|2A| = 2^3 |A| = 8|A|$)
   - $$|\text{adj } A| = |A|^{n - 1}$$ (For $3 \times 3$: $|\text{adj } A| = |A|^2$)
   - $$|A \cdot \text{adj } A| = |A|^n$$ (Because $A(\text{adj } A) = |A|I$)
   - $$|A^{-1}| = \frac{1}{|A|}$$
2. **Shortcut 2 — 5-Second $2 \times 2$ Adjoint & Inverse:**
   For $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, **swap the main diagonal ($a \leftrightarrow d$) and negate the other two ($b, c$)**:
   $$\text{adj}(A) = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}, \quad A^{-1} = \frac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$$

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Forgetting to Transpose for $\text{adj}(A)$):** Writing the cofactor matrix directly without transposing it ruins $A^{-1}$ and $X$! Always double-check $\text{adj}(A) = [A_{ij}]'$.
- **Trap #2 (Skipping $\pm$ in Area Questions):** When the question gives the area (say $4$ sq. units) and asks for $k$ (NCERT Ex 4.2 Q3), you MUST write $\Delta = \pm 4$, giving **two** values of $k$!
- **Trap #3 (Writing $|2A| = 2|A|$):** Every row gets multiplied by $2$, so a $3 \times 3$ determinant pulls out $2^3 = 8$, not $2$.
- **Trap #4 (Row $\times$ Different-Row Cofactors):** Sum of products of elements of Row 1 with cofactors of Row 1 is $|A|$, **but** elements of Row 1 multiplied by cofactors of Row 2 is ALWAYS **$0$**!
- **Trap #5 ($X = B A^{-1}$ instead of $X = A^{-1} B$):** Left-multiplying $AX = B$ by $A^{-1}$ puts $A^{-1}$ on the **left** of $B$.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 4.1 Q7(i)):** Find values of $x$ if $\begin{vmatrix} 2 & 4 \\ 5 & 1 \end{vmatrix} = \begin{vmatrix} 2x & 4 \\ 6 & x \end{vmatrix}$.
2. **(Board-Level — NCERT Ex 4.4 Q13):** If $A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}$, show that $A^2 - 5A + 7I = O$. Hence find $A^{-1}$.
3. **(CUET MCQ — NCERT Ex 4.4 Q17):** Let $A$ be a nonsingular square matrix of order $3 \times 3$. Then $|\text{adj } A|$ is equal to:
   (A) $|A|$   (B) $|A|^2$   (C) $|A|^3$   (D) $3|A|$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $2(1) - 5(4) = 2x^2 - 24 \Rightarrow -18 = 2x^2 - 24 \Rightarrow 2x^2 = 6 \Rightarrow x^2 = 3 \Rightarrow x = \pm\sqrt{3}$.
2. After verifying $A^2 - 5A + 7I = O$, post-multiply by $A^{-1}$: $A - 5I + 7A^{-1} = O \Rightarrow 7A^{-1} = 5I - A = \begin{bmatrix} 5 & 0 \\ 0 & 5 \end{bmatrix} - \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix} = \begin{bmatrix} 2 & -1 \\ 1 & 3 \end{bmatrix}$. Thus $A^{-1} = \frac{1}{7}\begin{bmatrix} 2 & -1 \\ 1 & 3 \end{bmatrix}$.
3. **(B) $|A|^2$**. Using $|\text{adj } A| = |A|^{n-1}$ with $n = 3$ gives $|A|^{3-1} = |A|^2$.

</details>
