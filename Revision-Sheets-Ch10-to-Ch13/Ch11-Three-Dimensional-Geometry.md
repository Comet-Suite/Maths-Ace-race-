# Chapter 11: Three Dimensional Geometry — Master Learning Sheet

> **NCERT Source:** `lemh205.pdf` (Class 12 Core Maths, Chapter 11 — Note: Planes are NOT in the 2026–27 syllabus!) | **Board Weightage:** Unit IV (14 Marks combined with Ch 10 — usually a 5-mark Shortest Distance question!) | **CUET Role:** 3–4 MCQs (15–20 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

In the rationalized NCERT textbook (`lemh205.pdf`), **Planes are completely removed**, leaving ONLY **Straight Lines in 3D space**!

To describe ANY straight line floating in a 3D room, you only need two things (just like giving someone flying drone directions):
1. **A Starting Point** $\vec{a} = x_1\hat{i} + y_1\hat{j} + z_1\hat{k}$ where the line passes through.
2. **A Direction Arrow** $\vec{b} = a\hat{i} + b\hat{j} + c\hat{k}$ showing which way the line points.

Put them together and you get the Vector Equation of a Line: $\vec{r} = \vec{a} + \lambda\vec{b}$. And what are **Skew Lines**? Imagine two highways: one on the ground going North-South, and an overpass bridge above it going East-West. They are **neither parallel nor intersecting** — and the **Shortest Distance** is the vertical height between them!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Reading & Converting Line Equations
1. **Vector Form:** $\vec{r} = (x_1\hat{i} + y_1\hat{j} + z_1\hat{k}) + \lambda(a\hat{i} + b\hat{j} + c\hat{k})$.
2. **Cartesian Standard Form:**
   $$\frac{x - x_1}{a} = \frac{y - y_1}{b} = \frac{z - z_1}{c}$$
   Before reading $(a, b, c)$, make sure $x, y, z$ each have coefficient **$+1$**!

### Method B: Shortest Distance Between Two Lines (The 5-Mark Blueprint)
1. **Extract** $\vec{a}_1, \vec{b}_1$ from Line 1 and $\vec{a}_2, \vec{b}_2$ from Line 2.
2. **Check if parallel:** Are $\vec{b}_1$ and $\vec{b}_2$ proportional ($\vec{b}_2 = k\vec{b}_1$)?
   - **If NOT parallel (Skew Lines):**
     1. Compute $\vec{a}_2 - \vec{a}_1$.
     2. Compute $\vec{b}_1 \times \vec{b}_2$ (using the $3 \times 3$ determinant) and its magnitude $|\vec{b}_1 \times \vec{b}_2|$.
     3. Apply:
        $$d = \frac{|(\vec{a}_2 - \vec{a}_1) \cdot (\vec{b}_1 \times \vec{b}_2)|}{|\vec{b}_1 \times \vec{b}_2|}$$
   - **If parallel ($\vec{b}_1 = \vec{b}_2 = \vec{b}$):** Apply:
     $$d = \frac{|\vec{b} \times (\vec{a}_2 - \vec{a}_1)|}{|\vec{b}|}$$

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Ex 11.1 Q3 & Ex 11.2 Q10
**Question (NCERT Ex 11.1 Q3):** If a line has the direction ratios $-18, 12, -4$, then what are its direction cosines?

**Solution:**
1. Let $a = -18, b = 12, c = -4$. Compute $r = \sqrt{a^2 + b^2 + c^2}$:
   $$r = \sqrt{(-18)^2 + 12^2 + (-4)^2} = \sqrt{324 + 144 + 16} = \sqrt{484} = 22$$
2. Divide each direction ratio by $r = 22$ to get direction cosines $(l, m, n)$:
   $$l = \frac{-18}{22} = -\frac{9}{11}, \quad m = \frac{12}{22} = \frac{6}{11}, \quad n = \frac{-4}{22} = -\frac{2}{11}$$
   Thus the direction cosines are $-\frac{9}{11}, \frac{6}{11}, -\frac{2}{11}$.

---

### Example 2 (Medium/Board Level) — NCERT Example 9
**Question:** Find the shortest distance between the lines $l_1$ and $l_2$ whose vector equations are $\vec{r} = \hat{i} + \hat{j} + \lambda(2\hat{i} - \hat{j} + \hat{k})$ and $\vec{r} = 2\hat{i} + \hat{j} - \hat{k} + \mu(3\hat{i} - 5\hat{j} + 2\hat{k})$.

**Solution (Full Step-Marking Format):**
1. Compare with $\vec{r} = \vec{a}_1 + \lambda\vec{b}_1$ and $\vec{r} = \vec{a}_2 + \mu\vec{b}_2$:
   $$\vec{a}_1 = \hat{i} + \hat{j}, \quad \vec{b}_1 = 2\hat{i} - \hat{j} + \hat{k}$$
   $$\vec{a}_2 = 2\hat{i} + \hat{j} - \hat{k}, \quad \vec{b}_2 = 3\hat{i} - 5\hat{j} + 2\hat{k}$$
   (Since $\vec{b}_1$ is not a scalar multiple of $\vec{b}_2$, the lines are not parallel.)
2. Compute $\vec{a}_2 - \vec{a}_1$:
   $$\vec{a}_2 - \vec{a}_1 = (2 - 1)\hat{i} + (1 - 1)\hat{j} + (-1 - 0)\hat{k} = \hat{i} - \hat{k}$$
3. Compute $\vec{b}_1 \times \vec{b}_2$:
   $$\vec{b}_1 \times \vec{b}_2 = \begin{vmatrix} \hat{i} & \hat{j} & \hat{k} \\ 2 & -1 & 1 \\ 3 & -5 & 2 \end{vmatrix} = (-2 + 5)\hat{i} - (4 - 3)\hat{j} + (-10 + 3)\hat{k} = 3\hat{i} - \hat{j} - 7\hat{k}$$
4. Compute $|\vec{b}_1 \times \vec{b}_2|$:
   $$|\vec{b}_1 \times \vec{b}_2| = \sqrt{3^2 + (-1)^2 + (-7)^2} = \sqrt{9 + 1 + 49} = \sqrt{59}$$
5. Compute the dot product $(\vec{a}_2 - \vec{a}_1) \cdot (\vec{b}_1 \times \vec{b}_2)$:
   $$(\hat{i} + 0\hat{j} - \hat{k}) \cdot (3\hat{i} - \hat{j} - 7\hat{k}) = 1(3) + 0(-1) + (-1)(-7) = 3 + 7 = 10$$
6. Substitute into the shortest distance formula:
   $$d = \frac{|(\vec{a}_2 - \vec{a}_1) \cdot (\vec{b}_1 \times \vec{b}_2)|}{|\vec{b}_1 \times \vec{b}_2|} = \frac{10}{\sqrt{59}} \text{ units}$$

---

### Example 3 (Hard/CUET Level) — NCERT Ex 11.2 Q10 & Misc Q5
**Question (NCERT Ex 11.2 Q10):** Find the values of $p$ so that the lines $\frac{1 - x}{3} = \frac{7y - 14}{2p} = \frac{z - 3}{2}$ and $\frac{7 - 7x}{3p} = \frac{y - 5}{1} = \frac{6 - z}{5}$ are at right angles.

**Solution:**
1. **Fix BOTH equations into standard Cartesian form** (make coefficient of $x, y, z$ equal to $+1$):
   - Line 1: Divide top and bottom of middle term by $7$ and negate the first term:
     $$\frac{x - 1}{-3} = \frac{y - 2}{\frac{2p}{7}} = \frac{z - 3}{2}$$
     So direction ratios of Line 1 are $(a_1, b_1, c_1) = (-3, \frac{2p}{7}, 2)$.
   - Line 2: Divide first term by $-7$ and negate third term:
     $$\frac{x - 1}{-\frac{3p}{7}} = \frac{y - 5}{1} = \frac{z - 6}{-5}$$
     So direction ratios of Line 2 are $(a_2, b_2, c_2) = (-\frac{3p}{7}, 1, -5)$.
2. Since the lines are at right angles (perpendicular), $a_1 a_2 + b_1 b_2 + c_1 c_2 = 0$:
   $$(-3)(-\frac{3p}{7}) + (\frac{2p}{7})(1) + (2)(-5) = 0$$
   $$\frac{9p}{7} + \frac{2p}{7} - 10 = 0 \Rightarrow \frac{11p}{7} = 10 \Rightarrow p = \frac{70}{11}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Direction Cosine Identity ($\sin^2\alpha + \sin^2\beta + \sin^2\gamma = 2$):**
   Since $l^2 + m^2 + n^2 = \cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1$, CUET loves asking for $\sin^2\alpha + \sin^2\beta + \sin^2\gamma$ or $\cos 2\alpha + \cos 2\beta + \cos 2\gamma$. Memorize both instantly:
   $$\sin^2\alpha + \sin^2\beta + \sin^2\gamma = 3 - (l^2 + m^2 + n^2) = 2$$
   $$\cos 2\alpha + \cos 2\beta + \cos 2\gamma = 2(l^2 + m^2 + n^2) - 3 = -1$$
2. **Shortcut 2 — Reading $(a, b, c)$ from Non-Standard Lines in 5 Seconds:**
   Instead of rewriting the whole line, just divide each denominator by the coefficient of $x, y, z$ in its numerator! For $\frac{5 - x}{3} = \frac{2y - 6}{4} = \frac{z + 1}{5}$, divide denominators by $(-1, 2, 1)$ to instantly read DRs $(-3, 2, 5)$!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Unfixed Cartesian Form):** Reading direction ratios directly from $\frac{1 - x}{3}$ as $+3$ instead of $-3$ is the **#1 mistake** in CBSE and CUET! Always make coefficients of $x, y, z$ equal to $+1$ first.
- **Trap #2 (Sign of the Point in Cartesian Form):** In $\frac{x + 2}{3} = \frac{y - 1}{4} = \frac{z}{5}$, the point on the line is $(-2, 1, 0)$, NOT $(+2, -1, 0)$!
- **Trap #3 (Using Skew Formula on Parallel Lines):** If $\vec{b}_1$ and $\vec{b}_2$ are parallel ($\vec{b}_1 \times \vec{b}_2 = \vec{0}$), the skew formula gives $\frac{0}{0}$! Always check proportionality of $\vec{b}_1, \vec{b}_2$ first, and use $\frac{|\vec{b} \times (\vec{a}_2 - \vec{a}_1)|}{|\vec{b}|}$ if parallel.
- **Trap #4 (Forgetting $| \cdot |$ Modulus in Distance):** Distance is always non-negative — never leave a negative numerator!

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 11.1 Q1):** If a line makes angles $90^\circ, 135^\circ, 45^\circ$ with the $x, y$ and $z$-axes respectively, find its direction cosines.
2. **(Board-Level — NCERT Ex 11.2 Q14):** Find the shortest distance between the lines $\vec{r} = (\hat{i} + 2\hat{j} + 3\hat{k}) + \lambda(\hat{i} - 3\hat{j} + 2\hat{k})$ and $\vec{r} = (4\hat{i} + 5\hat{j} + 6\hat{k}) + \mu(2\hat{i} + 3\hat{j} + \hat{k})$.
3. **(CUET MCQ — Standard Concept):** If a line makes equal angles with all three coordinate axes, then its direction cosines are:
   (A) $(\pm 1, \pm 1, \pm 1)$   (B) $(\pm \frac{1}{3}, \pm \frac{1}{3}, \pm \frac{1}{3})$   (C) $(\pm \frac{1}{\sqrt{3}}, \pm \frac{1}{\sqrt{3}}, \pm \frac{1}{\sqrt{3}})$   (D) $(0, 0, 1)$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $l = \cos 90^\circ = 0$, $m = \cos 135^\circ = -\frac{1}{\sqrt{2}}$, $n = \cos 45^\circ = \frac{1}{\sqrt{2}}$.
2. $\vec{a}_2 - \vec{a}_1 = 3\hat{i} + 3\hat{j} + 3\hat{k}$, $\vec{b}_1 \times \vec{b}_2 = -9\hat{i} + 3\hat{j} + 9\hat{k}$, $|\vec{b}_1 \times \vec{b}_2| = \sqrt{81 + 9 + 81} = \sqrt{171} = 3\sqrt{19}$. Dot product $= -27 + 9 + 27 = 9$. So $d = \frac{9}{3\sqrt{19}} = \frac{3}{\sqrt{19}}$ units.
3. **(C) $(\pm \frac{1}{\sqrt{3}}, \pm \frac{1}{\sqrt{3}}, \pm \frac{1}{\sqrt{3}})$**. Equal angles give $l = m = n$, and $l^2 + m^2 + n^2 = 1 \Rightarrow 3l^2 = 1 \Rightarrow l = \pm \frac{1}{\sqrt{3}}$.

</details>
