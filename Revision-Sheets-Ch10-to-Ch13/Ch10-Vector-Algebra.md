# Chapter 10: Vector Algebra — Master Learning Sheet

> **NCERT Source:** `lemh204.pdf` (Class 12 Core Maths, Chapter 10) | **Board Weightage:** Unit IV (14 Marks combined with Ch 11) | **CUET Role:** 4–5 MCQs (20–25 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Think of a **Vector** $\vec{a} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}$ as a **3D GPS arrow**: it has both a **length** (magnitude $|\vec{a}|$) and a **direction** ($a_1$ steps along $x$-axis, $a_2$ along $y$-axis, $a_3$ along $z$-axis).

There are two completely different ways to multiply two arrows:
1. **Dot Product ($\vec{a} \cdot \vec{b}$):** Measures **how much two arrows push in the same direction**. It gives a **plain number** (scalar). If they are at $90^\circ$ (perpendicular), neither helps the other, so $\vec{a} \cdot \vec{b} = 0$!
2. **Cross Product ($\vec{a} \times \vec{b}$):** Creates a **brand-new arrow sticking straight up ($90^\circ$ perpendicular)** to BOTH $\vec{a}$ and $\vec{b}$, whose length equals the **area of the parallelogram** formed by $\vec{a}$ and $\vec{b}$! If the two arrows are parallel, the parallelogram squishes flat, so $\vec{a} \times \vec{b} = \vec{0}$.

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Dot Product, Angle & Projection (Ex 10.3)
1. To find a vector from point $P(x_1, y_1, z_1)$ to $Q(x_2, y_2, z_2)$, always do **Head minus Tail**:
   $$\vec{PQ} = (x_2 - x_1)\hat{i} + (y_2 - y_1)\hat{j} + (z_2 - z_1)\hat{k}$$
2. Multiply matching components and add:
   $$\vec{a} \cdot \vec{b} = a_1 b_1 + a_2 b_2 + a_3 b_3$$
3. Use $|\vec{a}| = \sqrt{a_1^2 + a_2^2 + a_3^2}$ to find angle $\cos\theta = \frac{\vec{a}\cdot\vec{b}}{|\vec{a}||\vec{b}|}$ or projection of $\vec{a}$ **on** $\vec{b}$ as $\frac{\vec{a}\cdot\vec{b}}{|\vec{b}|}$.

### Method B: Cross Product & Areas (Ex 10.4)
1. Set up a $3 \times 3$ determinant with $\hat{i}, \hat{j}, \hat{k}$ in Row 1, $\vec{a}$ in Row 2, and $\vec{b}$ in Row 3:
   $$\vec{a} \times \vec{b} = \begin{vmatrix} \hat{i} & \hat{j} & \hat{k} \\ a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \end{vmatrix}$$
2. Expand carefully with signs $+, -, +$!
3. For a **unit vector perpendicular to both**, divide by $|\vec{a} \times \vec{b}|$ (with $\pm$). For **area of triangle**, compute $\frac{1}{2}|\vec{a} \times \vec{b}|$; for **area of parallelogram** (adjacent sides), compute $|\vec{a} \times \vec{b}|$.

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Ex 10.3 Q4 & Ex 10.2 Q7
**Question:** Find the projection of the vector $\vec{a} = \hat{i} + 3\hat{j} + 7\hat{k}$ on the vector $\vec{b} = 7\hat{i} - \hat{j} + 8\hat{k}$.

**Solution:**
1. The projection of $\vec{a}$ on $\vec{b}$ is given by:
   $$\text{Projection} = \frac{\vec{a} \cdot \vec{b}}{|\vec{b}|}$$
2. Compute the dot product $\vec{a} \cdot \vec{b}$:
   $$\vec{a} \cdot \vec{b} = (1)(7) + (3)(-1) + (7)(8) = 7 - 3 + 56 = 60$$
3. Compute the magnitude $|\vec{b}|$:
   $$|\vec{b}| = \sqrt{7^2 + (-1)^2 + 8^2} = \sqrt{49 + 1 + 64} = \sqrt{114}$$
4. Therefore, the projection of $\vec{a}$ on $\vec{b}$ is:
   $$\frac{60}{\sqrt{114}}$$

---

### Example 2 (Medium/Board Level) — NCERT Example 28
**Question:** Let $\vec{a}, \vec{b}, \vec{c}$ be three vectors such that $|\vec{a}| = 3, |\vec{b}| = 4, |\vec{c}| = 5$ and each one of them being perpendicular to the sum of the other two, find $|\vec{a} + \vec{b} + \vec{c}|$.

**Solution (Full Step-Marking Format):**
1. Since each vector is perpendicular to the sum of the other two, their dot products are zero:
   $$\vec{a} \cdot (\vec{b} + \vec{c}) = 0 \Rightarrow \vec{a}\cdot\vec{b} + \vec{a}\cdot\vec{c} = 0$$
   $$\vec{b} \cdot (\vec{c} + \vec{a}) = 0 \Rightarrow \vec{b}\cdot\vec{c} + \vec{b}\cdot\vec{a} = 0$$
   $$\vec{c} \cdot (\vec{a} + \vec{b}) = 0 \Rightarrow \vec{c}\cdot\vec{a} + \vec{c}\cdot\vec{b} = 0$$
2. Adding all three equations (and using $\vec{a}\cdot\vec{b} = \vec{b}\cdot\vec{a}$):
   $$2(\vec{a}\cdot\vec{b} + \vec{b}\cdot\vec{c} + \vec{c}\cdot\vec{a}) = 0$$
3. Now expand $|\vec{a} + \vec{b} + \vec{c}|^2 = (\vec{a} + \vec{b} + \vec{c}) \cdot (\vec{a} + \vec{b} + \vec{c})$:
   $$|\vec{a} + \vec{b} + \vec{c}|^2 = |\vec{a}|^2 + |\vec{b}|^2 + |\vec{c}|^2 + 2(\vec{a}\cdot\vec{b} + \vec{b}\cdot\vec{c} + \vec{c}\cdot\vec{a})$$
   $$= 3^2 + 4^2 + 5^2 + 0 = 9 + 16 + 25 = 50$$
4. Taking the positive square root (magnitude is non-negative):
   $$|\vec{a} + \vec{b} + \vec{c}| = \sqrt{50} = 5\sqrt{2}$$

---

### Example 3 (Hard/CUET Level) — NCERT Miscellaneous Exercise, Q17 & Q18
**Question (NCERT Misc Q17):** Let $\vec{a}$ and $\vec{b}$ be two unit vectors and $\theta$ is the angle between them. Then $\vec{a} + \vec{b}$ is a unit vector if:
(A) $\theta = \frac{\pi}{4}$   (B) $\theta = \frac{\pi}{3}$   (C) $\theta = \frac{\pi}{2}$   (D) $\theta = \frac{2\pi}{3}$

**Solution:**
1. Since $\vec{a}, \vec{b}$, and $\vec{a} + \vec{b}$ are all unit vectors, $|\vec{a}| = 1$, $|\vec{b}| = 1$, and $|\vec{a} + \vec{b}| = 1$.
2. Square $|\vec{a} + \vec{b}| = 1$:
   $$|\vec{a} + \vec{b}|^2 = |\vec{a}|^2 + |\vec{b}|^2 + 2(\vec{a} \cdot \vec{b}) = 1$$
3. Substitute $\vec{a} \cdot \vec{b} = |\vec{a}||\vec{b}|\cos\theta = \cos\theta$:
   $$1^2 + 1^2 + 2\cos\theta = 1 \Rightarrow 2 + 2\cos\theta = 1 \Rightarrow \cos\theta = -\frac{1}{2}$$
4. Since $0 \le \theta \le \pi$, $\cos\theta = -\frac{1}{2}$ gives:
   $$\theta = \frac{2\pi}{3}$$
   Correct option is **(D) $\theta = \frac{2\pi}{3}$**.

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Lagrange's Identity ($|\vec{a} \times \vec{b}|^2 + (\vec{a} \cdot \vec{b})^2 = |\vec{a}|^2 |\vec{b}|^2$):**
   Whenever CUET gives $|\vec{a}|, |\vec{b}|$, and $|\vec{a} \times \vec{b}|$ and asks for $\vec{a} \cdot \vec{b}$ (or vice versa), do NOT find $\theta$! Just plug into:
   $$|\vec{a} \times \vec{b}|^2 + (\vec{a} \cdot \vec{b})^2 = |\vec{a}|^2 |\vec{b}|^2$$
   For example, if $|\vec{a}| = 2, |\vec{b}| = 5, |\vec{a} \times \vec{b}| = 8$, then $8^2 + (\vec{a}\cdot\vec{b})^2 = 4(25) = 100 \Rightarrow |\vec{a}\cdot\vec{b}| = 6$ in 5 seconds!
2. **Shortcut 2 — Cyclic Wheel for $\hat{i}, \hat{j}, \hat{k}$ (NCERT Misc Q18):**
   Picture the circle $\hat{i} \to \hat{j} \to \hat{k} \to \hat{i}$: clockwise cross product gives the **next** vector ($+$), anti-clockwise gives **minus** ($-$), and self-cross is $\vec{0}$. Thus $\hat{i}\cdot(\hat{j}\times\hat{k}) + \hat{j}\cdot(\hat{i}\times\hat{k}) + \hat{k}\cdot(\hat{i}\times\hat{j}) = \hat{i}\cdot\hat{i} + \hat{j}\cdot(-\hat{j}) + \hat{k}\cdot\hat{k} = 1 - 1 + 1 = 1$ in 5 seconds!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Wrong Order in $\vec{AB}$):** Computing $\vec{AB} = \text{Position}(A) - \text{Position}(B)$ is backwards! It is ALWAYS **Head minus Tail**: $\vec{AB} = B - A$.
- **Trap #2 (Wrong Denominator in Projection):** "Projection of $\vec{a}$ **on** $\vec{b}$" has $|\vec{b}|$ in the denominator, NOT $|\vec{a}|$. Remember: the vector after the word *"on"* goes underneath!
- **Trap #3 (Missing $\frac{1}{2}$ in Areas):**
  - Triangle (adjacent sides $\vec{a}, \vec{b}$): $\frac{1}{2}|\vec{a} \times \vec{b}|$
  - Parallelogram (adjacent sides $\vec{a}, \vec{b}$): $|\vec{a} \times \vec{b}|$ (NO $\frac{1}{2}$!)
  - Parallelogram (diagonals $\vec{d}_1, \vec{d}_2$): $\frac{1}{2}|\vec{d}_1 \times \vec{d}_2|$
- **Trap #4 (Thinking $|\vec{a} + \vec{b}| = |\vec{a}| + |\vec{b}|$):** Almost never true! Always square $|\vec{a} + \vec{b}|^2 = |\vec{a}|^2 + |\vec{b}|^2 + 2(\vec{a}\cdot\vec{b})$.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 10.2 Q10):** Find a vector in the direction of vector $5\hat{i} - \hat{j} + 2\hat{k}$ which has magnitude $8$ units.
2. **(Board-Level — NCERT Ex 10.4 Q9):** Find the area of the triangle with vertices $A(1, 1, 2)$, $B(2, 3, 5)$ and $C(1, 5, 5)$.
3. **(CUET MCQ — NCERT Misc Q19):** If $\theta$ is the angle between any two vectors $\vec{a}$ and $\vec{b}$, then $|\vec{a} \cdot \vec{b}| = |\vec{a} \times \vec{b}|$ when $\theta$ is equal to:
   (A) $0$   (B) $\frac{\pi}{4}$   (C) $\frac{\pi}{2}$   (D) $\pi$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $|\vec{a}| = \sqrt{25 + 1 + 4} = \sqrt{30}$. Required vector $= 8(\frac{5\hat{i} - \hat{j} + 2\hat{k}}{\sqrt{30}}) = \frac{40}{\sqrt{30}}\hat{i} - \frac{8}{\sqrt{30}}\hat{j} + \frac{16}{\sqrt{30}}\hat{k}$.
2. $\vec{AB} = \hat{i} + 2\hat{j} + 3\hat{k}$ and $\vec{AC} = 0\hat{i} + 4\hat{j} + 3\hat{k}$. $\vec{AB} \times \vec{AC} = (6 - 12)\hat{i} - (3 - 0)\hat{j} + (4 - 0)\hat{k} = -6\hat{i} - 3\hat{j} + 4\hat{k}$. Area $= \frac{1}{2}|\vec{AB} \times \vec{AC}| = \frac{1}{2}\sqrt{36 + 9 + 16} = \frac{\sqrt{61}}{2}$ sq. units.
3. **(B) $\frac{\pi}{4}$**. $|\vec{a}||\vec{b}||\cos\theta| = |\vec{a}||\vec{b}|\sin\theta \Rightarrow \tan\theta = 1 \Rightarrow \theta = \frac{\pi}{4}$.

</details>
