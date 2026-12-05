# Chapter 8: Applications of Integrals — Master Learning Sheet

> **NCERT Source:** `lemh202.pdf` (Class 12 Core Maths, Chapter 8 — Only 8 pages! Area between two curves is NOT in the 2026–27 syllabus!) | **Board Weightage:** 3–5 Marks | **CUET Role:** 1–2 MCQs (5–10 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Think of Chapter 8 as **painting a fenced wall under a curved roof** and calculating how much paint (Area) you need!

In the 2026–27 NCERT book, **Area between two curves is removed** — you ONLY have to find the area between **one simple curve** (a circle, ellipse, parabola, line, or sine/cosine wave) and the **$x$-axis** (or $y$-axis).

Because paint area can never be negative, if any part of the curve dips **below** the $x$-axis, we split the integral at the point where it crosses $y = 0$ and take the positive (absolute) value of each piece!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

1. **Draw a clean rough sketch:** Mark the intercepts on the $x$-axis and $y$-axis (e.g., for $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, mark $(\pm a, 0)$ and $(0, \pm b)$) and shade the required region.
2. **Use symmetry to keep limits simple:** For circles and ellipses centered at $(0, 0)$, find the area in the **first quadrant** ($x = 0$ to $x = a$) and multiply by $4$.
3. **Express $y$ in terms of $x$ (for vertical strip $\int y \, dx$)**, or $x$ in terms of $y$ (for horizontal strip $\int x \, dy$ if bounded by the $y$-axis).
4. **Apply the golden Area Integral Formula:**
   $$\int \sqrt{a^2 - x^2} dx = \frac{x}{2}\sqrt{a^2 - x^2} + \frac{a^2}{2}\sin^{-1}(\frac{x}{a})$$
5. **Substitute upper and lower limits** and write the final answer with **sq. units**.

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Miscellaneous Exercise, Q1(i) & Ex 8.1 Q4
**Question (NCERT Ex 8.1 Q4):** Find the area of the region bounded by the curve $y^2 = 4x$, $y$-axis and the line $y = 3$.

**Solution:**
1. The curve $y^2 = 4x$ is a parabola opening to the right with vertex at $(0, 0)$. The region is bounded by the $y$-axis ($x = 0$) from $y = 0$ to $y = 3$.
2. Since the limits are along the $y$-axis, use a horizontal strip $\int_0^3 x \, dy$, where $x = \frac{y^2}{4}$:
   $$\text{Area} = \int_0^3 x \, dy = \int_0^3 \frac{y^2}{4} dy$$
3. Integrate and apply limits:
   $$\text{Area} = \frac{1}{4}[\frac{y^3}{3}]_0^3 = \frac{1}{12}(3^3 - 0^3) = \frac{27}{12} = \frac{9}{4} \text{ sq. units}$$

---

### Example 2 (Medium/Board Level) — NCERT Example 2
**Question:** Find the area enclosed by the ellipse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.

**Solution (Full Step-Marking Format):**
1. **Symmetry:** The ellipse is symmetrical about both the $x$-axis and the $y$-axis. So total area $= 4 \times (\text{Area of region } OAB \text{ in the 1st quadrant})$.
2. **Express $y$ in terms of $x$:**
   $$\frac{y^2}{b^2} = 1 - \frac{x^2}{a^2} = \frac{a^2 - x^2}{a^2} \Rightarrow y = \frac{b}{a}\sqrt{a^2 - x^2}$$
   (taking positive sign since the 1st quadrant has $y \ge 0$, with $x$ going from $0$ to $a$).
3. **Set up the integral:**
   $$\text{Area} = 4 \int_0^a y \, dx = 4\frac{b}{a} \int_0^a \sqrt{a^2 - x^2} dx$$
4. **Integrate using $\int \sqrt{a^2 - x^2} dx = \frac{x}{2}\sqrt{a^2 - x^2} + \frac{a^2}{2}\sin^{-1}(\frac{x}{a})$:**
   $$\text{Area} = \frac{4b}{a}[\frac{x}{2}\sqrt{a^2 - x^2} + \frac{a^2}{2}\sin^{-1}(\frac{x}{a})]_0^a$$
5. **Apply upper limit $x = a$ and lower limit $x = 0$:**
   $$= \frac{4b}{a}[(0 + \frac{a^2}{2}\sin^{-1}(1)) - (0 + 0)] = \frac{4b}{a}(\frac{a^2}{2} \cdot \frac{\pi}{2}) = \pi a b \text{ sq. units}$$

---

### Example 3 (Hard/CUET Level) — NCERT Example 3 & Example 4
**Question (NCERT Example 3):** Find the area of the region bounded by the line $y = 3x + 2$, the $x$-axis and the ordinates $x = -1$ and $x = 1$.

**Solution:**
1. Find where the line crosses the $x$-axis by setting $y = 0$:
   $$3x + 2 = 0 \Rightarrow x = -\frac{2}{3}$$
2. Notice the line lies **below** the $x$-axis on $[-1, -\frac{2}{3}]$ ($y \le 0$) and **above** the $x$-axis on $[-\frac{2}{3}, 1]$ ($y \ge 0$).
3. Split the integral at $x = -\frac{2}{3}$ and negate the below-axis part so both areas are positive:
   $$\text{Required Area} = |\int_{-1}^{-2/3} (3x + 2) dx| + \int_{-2/3}^{1} (3x + 2) dx$$
4. Evaluate each piece:
   $$\int_{-1}^{-2/3} (3x + 2) dx = [\frac{3x^2}{2} + 2x]_{-1}^{-2/3} = (\frac{2}{3} - \frac{4}{3}) - (\frac{3}{2} - 2) = -\frac{2}{3} + \frac{1}{2} = -\frac{1}{6}$$
   $$\int_{-2/3}^{1} (3x + 2) dx = [\frac{3x^2}{2} + 2x]_{-2/3}^{1} = (\frac{3}{2} + 2) - (\frac{2}{3} - \frac{4}{3}) = \frac{7}{2} + \frac{2}{3} = \frac{25}{6}$$
5. Add their positive values:
   $$\text{Area} = \frac{1}{6} + \frac{25}{6} = \frac{26}{6} = \frac{13}{3} \text{ sq. units}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Standard Shape Areas in 3 Seconds:**
   - **Circle** $x^2 + y^2 = r^2$: Total area $= \pi r^2$; First quadrant $= \frac{\pi r^2}{4}$.
   - **Ellipse** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$: Total area $= \pi a b$; First quadrant $= \frac{\pi a b}{4}$. (For $\frac{x^2}{16} + \frac{y^2}{9} = 1$, $a = 4, b = 3 \Rightarrow 12\pi$ instantly!)
2. **Shortcut 2 — Arch Count for $\sin x$ and $\cos x$ (NCERT Example 4 & Misc Q3):**
   Every single half-wave arch of $y = \sin x$ or $y = \cos x$ (width $\pi$) has area **$2$**. Between $0$ and $2\pi$, there are $2$ full arches (one above, one below), so the total enclosed area is ALWAYS **$4$**!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Integrating Straight Across the $x$-axis):** In NCERT Misc Q4 ($y = x^3$ from $x = -2$ to $x = 1$), computing $\int_{-2}^1 x^3 dx = -\frac{15}{4}$ is **WRONG**! You MUST split at $x = 0$: $|\int_{-2}^0 x^3 dx| + \int_0^1 x^3 dx = 4 + \frac{1}{4} = \frac{17}{4}$.
- **Trap #2 (Confusing $a^2$ with $a$):** In $\frac{x^2}{16} + \frac{y^2}{9} = 1$, $a = \sqrt{16} = 4$ and $b = \sqrt{9} = 3$, NOT $16$ and $9$!
- **Trap #3 (Skipping the Sketch in Boards):** CBSE reserves $0.5$ to $1$ mark for drawing and shading the rough diagram.
- **Trap #4 (Wrong Limits for $dy$):** If you integrate with respect to $dy$, both the integrand and the limits must be in terms of $y$.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 8.1 Q3):** Area lying in the first quadrant and bounded by the circle $x^2 + y^2 = 4$ and the lines $x = 0$ and $x = 2$ is: (find the value).
2. **(Board-Level — NCERT Ex 8.1 Q1):** Find the area of the region bounded by the ellipse $\frac{x^2}{16} + \frac{y^2}{9} = 1$.
3. **(CUET MCQ — NCERT Misc Q5):** The area bounded by the curve $y = x|x|$, $x$-axis and the ordinates $x = -1$ and $x = 1$ is given by:
   (A) $0$   (B) $\frac{1}{3}$   (C) $\frac{2}{3}$   (D) $\frac{4}{3}$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. Circle radius $a = 2$. First quadrant area $= \int_0^2 \sqrt{4 - x^2} dx = [\frac{x}{2}\sqrt{4 - x^2} + 2\sin^{-1}(\frac{x}{2})]_0^2 = 2(\frac{\pi}{2}) = \pi$ sq. units.
2. By symmetry, $\text{Area} = 4 \int_0^4 \frac{3}{4}\sqrt{16 - x^2} dx = 3[\frac{x}{2}\sqrt{16 - x^2} + 8\sin^{-1}(\frac{x}{4})]_0^4 = 3(8 \cdot \frac{\pi}{2}) = 12\pi$ sq. units.
3. **(C) $\frac{2}{3}$**. On $[-1, 0]$, $y = -x^2 \le 0$; on $[0, 1]$, $y = x^2 \ge 0$. Splitting gives $|\int_{-1}^0 (-x^2)dx| + \int_0^1 x^2 dx = \frac{1}{3} + \frac{1}{3} = \frac{2}{3}$.

</details>
