# Formula & CUET Cheat Sheet: Chapters 10 to 13 (Obsidian LaTeX Edition)

> **Board Weightage:** 27 / 80 Marks (Unit IV: 14 + Unit V: 5 + Unit VI: 8) | **CUET Role:** 14–18 MCQs (70–90 Marks)

---

## Chapter 10: Vector Algebra (`lemh204.pdf`)
- **Magnitude & Unit Vector:** $|\vec{a}| = \sqrt{a_1^2 + a_2^2 + a_3^2}$, $\hat{a} = \frac{\vec{a}}{|\vec{a}|}$, $\vec{PQ} = Q - P$.
- **Dot Product:** $\vec{a} \cdot \vec{b} = a_1 b_1 + a_2 b_2 + a_3 b_3 = |\vec{a}||\vec{b}|\cos\theta$. Perpendicular $\iff \vec{a}\cdot\vec{b} = 0$.
- **Projection of $\vec{a}$ on $\vec{b}$:** $\frac{\vec{a}\cdot\vec{b}}{|\vec{b}|}$.
- **Cross Product:** $|\vec{a}\times\vec{b}| = |\vec{a}||\vec{b}|\sin\theta$. Parallel $\iff \vec{a}\times\vec{b} = \vec{0}$.
- **Areas:** Triangle $= \frac{1}{2}|\vec{a}\times\vec{b}|$; Parallelogram (sides) $= |\vec{a}\times\vec{b}|$; Parallelogram (diagonals) $= \frac{1}{2}|\vec{d}_1\times\vec{d}_2|$.
- **Identities:** $|\vec{a} + \vec{b}|^2 = |\vec{a}|^2 + |\vec{b}|^2 + 2(\vec{a}\cdot\vec{b})$ and $|\vec{a}\times\vec{b}|^2 + (\vec{a}\cdot\vec{b})^2 = |\vec{a}|^2|\vec{b}|^2$.

## Chapter 11: Three Dimensional Geometry (`lemh205.pdf`)
- **Direction Cosines:** $l^2 + m^2 + n^2 = 1$, $\sin^2\alpha + \sin^2\beta + \sin^2\gamma = 2$, $l = \frac{a}{\sqrt{a^2+b^2+c^2}}$.
- **Line Equations:** $\vec{r} = \vec{a} + \lambda\vec{b}$ and $\frac{x - x_1}{a} = \frac{y - y_1}{b} = \frac{z - z_1}{c}$.
- **Angle:** $\cos\theta = \frac{|\vec{b}_1 \cdot \vec{b}_2|}{|\vec{b}_1||\vec{b}_2|}$. Perpendicular $\iff a_1a_2 + b_1b_2 + c_1c_2 = 0$.
- **Shortest Distance (Skew):** $d = \frac{|(\vec{a}_2 - \vec{a}_1)\cdot(\vec{b}_1 \times \vec{b}_2)|}{|\vec{b}_1 \times \vec{b}_2|}$ | **(Parallel):** $d = \frac{|\vec{b} \times (\vec{a}_2 - \vec{a}_1)|}{|\vec{b}|}$.

## Chapter 12: Linear Programming (`lemh206.pdf`)
- **Corner Point Theorem:** Optimal value of $Z = ax + by$ always occurs at a vertex of the feasible region.
- **Unbounded Check:** Graph $ax + by < m$ (or $> M$) as a dotted line; no overlap with feasible region $\Rightarrow m$ (or $M$) is optimal.

## Chapter 13: Probability (`lemh207.pdf`)
- **Conditional:** $P(E \mid F) = \frac{P(E \cap F)}{P(F)}$ ($P(F) \neq 0$).
- **Independent:** $P(A \cap B) = P(A)P(B)$, and $P(\text{at least one}) = 1 - P(A')P(B')$.
- **Bayes' Theorem:** $P(E_i \mid A) = \frac{P(E_i)P(A \mid E_i)}{\sum_{j=1}^{n} P(E_j)P(A \mid E_j)}$.
