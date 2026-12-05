# Formula & CUET Cheat Sheet: Chapters 1 to 4 (Obsidian LaTeX Edition)

> **Board Weightage:** 18 / 80 Marks (Unit I: 8 + Unit II: 10) | **CUET Role:** 12–16 MCQs (60–80 Marks)

---

## Chapter 1: Relations & Functions (`lemh101.pdf`)
- **Reflexive:** $(a, a) \in R$ for all $a \in A$.
- **Symmetric:** $(a, b) \in R \Rightarrow (b, a) \in R$.
- **Transitive:** $(a, b) \in R$ and $(b, c) \in R \Rightarrow (a, c) \in R$.
- **Equivalence Relation:** Reflexive + Symmetric + Transitive.
- **One-One (Injective):** $f(x_1) = f(x_2) \Rightarrow x_1 = x_2$.
- **Onto (Surjective):** For every $y \in B$, there exists $x \in A$ with $f(x) = y$ ($\text{Range} = \text{Co-domain}$).
- **Counting ($n(A) = m$, $n(B) = n$):**
  - Total relations on $A$: $2^{m^2}$ | Reflexive: $2^{m^2 - m}$ | Symmetric: $2^{\frac{m(m+1)}{2}}$
  - Total functions $A \to B$: $n^m$ | Bijections $A \to A$: $m!$

## Chapter 2: Inverse Trigonometric Functions (`lemh102.pdf`)
- **Team A (Minus jumps out, $\text{fn}(-x) = -\text{fn}(x)$):**
  - $\sin^{-1} : [-1, 1] \to [-\frac{\pi}{2}, \frac{\pi}{2}]$
  - $\text{cosec}^{-1} : R - (-1, 1) \to [-\frac{\pi}{2}, \frac{\pi}{2}] - \{0\}$
  - $\tan^{-1} : R \to (-\frac{\pi}{2}, \frac{\pi}{2})$
- **Team B ($\pi -$ rule, $\text{fn}(-x) = \pi - \text{fn}(x)$):**
  - $\cos^{-1} : [-1, 1] \to [0, \pi]$
  - $\sec^{-1} : R - (-1, 1) \to [0, \pi] - \{\frac{\pi}{2}\}$
  - $\cot^{-1} : R \to (0, \pi)$
- **Complementary Identities:**
  $$\sin^{-1} x + \cos^{-1} x = \frac{\pi}{2}, \quad \tan^{-1} x + \cot^{-1} x = \frac{\pi}{2}, \quad \sec^{-1} x + \text{cosec}^{-1} x = \frac{\pi}{2}$$

## Chapter 3: Matrices (`lemh103.pdf`)
- **Multiplication:** $(m \times n) \cdot (n \times p) \to (m \times p)$. In general $AB \neq BA$.
- **Transpose Laws:** $(A')' = A$, $(kA)' = kA'$, $(A + B)' = A' + B'$, $(AB)' = B' A'$.
- **Symmetric:** $A' = A$ | **Skew-Symmetric:** $A' = -A$ (diagonal entries $= 0$).
- **Split Theorem:** $A = \frac{1}{2}(A + A') + \frac{1}{2}(A - A')$.

## Chapter 4: Determinants (`lemh104.pdf`)
- **Area of Triangle:** $\Delta = \frac{1}{2} \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix}$ (Collinear $\iff \Delta = 0$).
- **Cofactor:** $A_{ij} = (-1)^{i+j} M_{ij}$. Note: $a_{11}A_{21} + a_{12}A_{22} + a_{13}A_{23} = 0$.
- **Adjoint & Inverse:** $\text{adj}(A) = [A_{ij}]'$, $A(\text{adj } A) = (\text{adj } A)A = |A|I$, $A^{-1} = \frac{1}{|A|}\text{adj}(A)$ (exists iff $|A| \neq 0$).
- **CUET Determinant Shortcuts ($n \times n$ matrix $A$):**
  $$|kA| = k^n |A|, \quad |\text{adj } A| = |A|^{n-1}, \quad |A \cdot \text{adj } A| = |A|^n, \quad |A^{-1}| = \frac{1}{|A|}$$
