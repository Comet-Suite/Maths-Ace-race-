# Chapter 9: Differential Equations — Master Learning Sheet

> **NCERT Source:** `lemh203.pdf` (Class 12 Core Maths, Chapter 9 — Note: Formation of DE is NOT in the 2026–27 syllabus!) | **Board Weightage:** 4–6 Marks | **CUET Role:** 3–4 MCQs (15–20 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Normal algebra equations (like $x + 2 = 5$) ask you to find an unknown **number** $x$. A **Differential Equation (DE)** contains derivatives like $\frac{dy}{dx}$ or $\frac{d^2y}{dx^2}$, and it asks you to find an unknown **function** $y = f(x)$!

Think of it as a detective puzzle where you are given the **rate of change** (slope) and have to rebuild the original curve by integrating. We classify every DE by two labels:
- **Order:** The **highest derivative** present ($\frac{d^2y}{dx^2} \Rightarrow$ Order $2$).
- **Degree:** The **power** of that highest derivative — *only if* the equation is a clean polynomial in derivatives (no $\sin(\frac{dy}{dx})$ or $e^{y'}$!).

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

Identify which of the **3 First-Order Methods** matches your equation:

1. **Variable Separable (Ex 9.3):** Can you push all $y$-terms to $\,dy$ on the left and all $x$-terms to $\,dx$ on the right?
   $$f(y) dy = g(x) dx \Rightarrow \int f(y) dy = \int g(x) dx + C$$
2. **Homogeneous DE (Ex 9.4):** Does every term in $\frac{dy}{dx} = F(x, y)$ have the same total power (or look like $g(\frac{y}{x})$)?
   - Substitute $y = vx$, so $\frac{dy}{dx} = v + x\frac{dv}{dx}$.
   - Separate $v$ and $x$, integrate, and replace $v = \frac{y}{x}$ at the end.
3. **Linear Differential Equation (Ex 9.5 — The 5-Mark Recipe):**
   - Put into standard form $\frac{dy}{dx} + P(x)y = Q(x)$ (make sure coefficient of $\frac{dy}{dx}$ is $1$!).
   - Compute the **Integrating Factor**: $\text{I.F.} = e^{\int P \, dx}$.
   - Write the solution directly:
     $$y \cdot (\text{I.F.}) = \int (Q \cdot \text{I.F.}) dx + C$$
   - *(Note: If $x$ is linear instead of $y$, write $\frac{dx}{dy} + P_1(y)x = Q_1(y)$ with $\text{I.F.} = e^{\int P_1 \, dy}$.)*

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Ex 9.1 Q11 & Ex 9.3 Q5
**Question (NCERT Ex 9.1 Q11):** Find the order and degree of the differential equation $(\frac{d^2y}{dx^2})^3 + (\frac{dy}{dx})^2 + \sin(\frac{dy}{dx}) + 1 = 0$.

**Solution:**
1. **Order:** The highest-order derivative appearing in the equation is $\frac{d^2y}{dx^2}$, so the **Order is $2$**.
2. **Degree:** Because the term $\sin(\frac{dy}{dx})$ traps a derivative inside a trigonometric function, the differential equation is **not** a polynomial equation in its derivatives. Therefore, the **Degree is not defined**.

---

### Example 2 (Medium/Board Level) — NCERT Ex 9.5 Q6
**Question:** Find the general solution of the differential equation $x\frac{dy}{dx} + 2y = x^2 \log x$.

**Solution (Full Step-Marking Format):**
1. **Convert to standard linear form** $\frac{dy}{dx} + Py = Q$ by dividing throughout by $x$ ($x \neq 0$):
   $$\frac{dy}{dx} + (\frac{2}{x})y = x \log x$$
   Here $P = \frac{2}{x}$ and $Q = x \log x$.
2. **Calculate the Integrating Factor (I.F.):**
   $$\text{I.F.} = e^{\int P \, dx} = e^{\int \frac{2}{x} dx} = e^{2\log x} = e^{\log(x^2)} = x^2$$
3. **Write the general solution formula:**
   $$y \cdot (\text{I.F.}) = \int (Q \cdot \text{I.F.}) dx + C$$
   $$y \cdot x^2 = \int (x \log x) \cdot x^2 dx + C = \int x^3 \log x \, dx + C$$
4. **Integrate $\int x^3 \log x \, dx$ by parts** (take $u = \log x$ and $v = x^3$):
   $$\int x^3 \log x \, dx = (\log x)(\frac{x^4}{4}) - \int (\frac{1}{x})(\frac{x^4}{4}) dx = \frac{x^4 \log x}{4} - \frac{1}{4}\int x^3 dx$$
   $$= \frac{x^4 \log x}{4} - \frac{x^4}{16}$$
5. **Substitute back and divide by $x^2$:**
   $$y x^2 = \frac{x^4 \log x}{4} - \frac{x^4}{16} + C \Rightarrow y = \frac{x^2 \log x}{4} - \frac{x^2}{16} + C x^{-2}$$

---

### Example 3 (Hard/CUET Level) — NCERT Example 22
**Question:** Solve the differential equation $(\tan^{-1} y - x) dy = (1 + y^2) dx$.

**Solution:**
1. Notice $x$ appears only once to power $1$, while $y$ has $\tan^{-1} y$ and $y^2$! Rewrite as $\frac{dx}{dy} + P_1(y) x = Q_1(y)$:
   $$(1 + y^2)\frac{dx}{dy} = \tan^{-1} y - x \Rightarrow \frac{dx}{dy} + \frac{1}{1 + y^2} x = \frac{\tan^{-1} y}{1 + y^2}$$
   Here $P_1 = \frac{1}{1 + y^2}$ and $Q_1 = \frac{\tan^{-1} y}{1 + y^2}$.
2. Find the Integrating Factor in terms of $y$:
   $$\text{I.F.} = e^{\int \frac{1}{1 + y^2} dy} = e^{\tan^{-1} y}$$
3. Write the solution:
   $$x \cdot e^{\tan^{-1} y} = \int \frac{\tan^{-1} y}{1 + y^2} e^{\tan^{-1} y} dy + C$$
4. Substitute $t = \tan^{-1} y \Rightarrow dt = \frac{dy}{1 + y^2}$:
   $$\int t e^t dt = t e^t - \int 1 \cdot e^t dt = e^t(t - 1) = e^{\tan^{-1} y}(\tan^{-1} y - 1)$$
5. Substitute back and divide by $e^{\tan^{-1} y}$:
   $$x e^{\tan^{-1} y} = e^{\tan^{-1} y}(\tan^{-1} y - 1) + C \Rightarrow x = \tan^{-1} y - 1 + C e^{-\tan^{-1} y}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — The $e^{k\log x}$ Simplifier for I.F. MCQs:**
   CUET often asks ONLY for the Integrating Factor (like Ex 9.5 Q18–19). Always push coefficients into the log exponent before cancelling $e^{\log}$:
   $$e^{2\log x} = x^2, \quad e^{-\log x} = e^{\log(x^{-1})} = \frac{1}{x}, \quad e^{\frac{1}{2}\log(1 + x^2)} = \sqrt{1 + x^2}$$
2. **Shortcut 2 — Arbitrary Constants Counting Rule:**
   - Number of arbitrary constants in the **General Solution** of an $n$-th order DE $= n$.
   - Number of arbitrary constants in a **Particular Solution** of ANY order DE $= 0$! (Always $0$, answered in 2 seconds!)

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Forgetting to Clear Coefficient of $\frac{dy}{dx}$ Before Reading $P$):** In $x\frac{dy}{dx} - y = 2x^2$, $P$ is $-\frac{1}{x}$, NOT $-1$!
- **Trap #2 (Writing $e^{-\log x} = -x$):** WRONG! Bring $-1$ up as a power: $e^{\log(x^{-1})} = \frac{1}{x}$.
- **Trap #3 (Reporting a Degree When $\sin(y')$ or $e^{y'}$ Exists):** Even if the highest derivative is $y''$, a non-polynomial term like $\sin(y')$ makes the **degree of the entire equation undefined**.
- **Trap #4 (Forgetting Particular Condition $C$):** When values like $y = 0, x = \frac{\pi}{3}$ are given, plug them in to solve for $C$ and substitute $C$ back!

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 9.1 Q12):** What is the order of the differential equation $2x^2\frac{d^2y}{dx^2} - 3\frac{dy}{dx} + y = 0$?
2. **(Board-Level — NCERT Ex 9.5 Q5):** Find the general solution of $\cos^2 x \frac{dy}{dx} + y = \tan x$ ($0 \le x < \frac{\pi}{2}$).
3. **(CUET MCQ — NCERT Ex 9.5 Q18):** The Integrating Factor of the differential equation $x\frac{dy}{dx} - y = 2x^2$ is:
   (A) $e^{-x}$   (B) $e^{-y}$   (C) $\frac{1}{x}$   (D) $x$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. The highest derivative is $\frac{d^2y}{dx^2}$, so the order is **$2$**.
2. Divide by $\cos^2 x$: $\frac{dy}{dx} + (\sec^2 x) y = \tan x \sec^2 x$. Here $P = \sec^2 x$, so $\text{I.F.} = e^{\int \sec^2 x \, dx} = e^{\tan x}$. Then $y e^{\tan x} = \int (\tan x \sec^2 x) e^{\tan x} dx + C$. Put $t = \tan x \Rightarrow dt = \sec^2 x \, dx$: $\int t e^t dt = e^t(t - 1) = e^{\tan x}(\tan x - 1)$. Thus $y = \tan x - 1 + C e^{-\tan x}$.
3. **(C) $\frac{1}{x}$**. Divide by $x$: $\frac{dy}{dx} - \frac{1}{x}y = 2x$, so $P = -\frac{1}{x}$ and $\text{I.F.} = e^{\int -\frac{1}{x}dx} = e^{-\log x} = \frac{1}{x}$.

</details>
