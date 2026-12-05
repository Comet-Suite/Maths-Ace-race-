# Chapter 5: Continuity and Differentiability — Master Learning Sheet

> **NCERT Source:** `lemh105.pdf` (Class 12 Core Maths, Chapter 5 — Note: Rolle's & Mean Value Theorems are NOT in the 2026–27 syllabus!) | **Board Weightage:** 6–8 Marks | **CUET Role:** 3–4 MCQs (15–20 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Imagine drawing the graph of a function on paper with a pen:
- **Continuity:** You can draw right through a point $x = c$ **without lifting your pen**! That means the road coming from the left (**LHL**), the road going out to the right (**RHL**), and the exact dot at $c$ (**$f(c)$**) all meet at the exact same height: $\text{LHL} = \text{RHL} = f(c)$.
- **Differentiability:** Not only is the road connected without gaps, it is **smooth** (no sharp V-shaped corners like $|x|$!).
- **Chain Rule:** Think of differentiating a wrapped gift box (like $\sin(x^2 + 5)$). You peel off the **outside wrapper** first ($\sin \to \cos$), keep the inside untouched, and then multiply by the derivative of the **inside** ($2x$).
- **Logarithmic Differentiation:** Whenever a variable $x$ climbs up into the exponent (like $x^x$ or $(\sin x)^x$), taking $\log$ brings the power safely back down to the ground!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Checking Continuity / Finding $k$ at $x = c$ (Ex 5.1)
1. Compute $f(c)$ directly from the $=$ piece.
2. Compute Left-Hand Limit: $\lim_{h \to 0} f(c - h)$ and Right-Hand Limit: $\lim_{h \to 0} f(c + h)$.
3. Set $\text{LHL} = \text{RHL} = f(c)$ and solve for $k$.

### Method B: Differentiation Toolkit (Ex 5.2 – 5.7)
1. **Standard / Chain Rule:** Differentiate outer function, multiply by derivative of inner expression.
2. **Implicit ($x, y$ mixed):** Differentiate every term w.r.t. $x$, and attach $\frac{dy}{dx}$ every time you differentiate a $y$-term. Group $\frac{dy}{dx}$ on one side.
3. **Variable Power ($u^v$):** If $y = u + v$, differentiate $u$ and $v$ **separately** using $\log u$ and $\log v$, then add $\frac{dy}{dx} = \frac{du}{dx} + \frac{dv}{dx}$.
4. **Parametric ($x = f(t), y = g(t)$):** Compute $\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$. For $\frac{d^2y}{dx^2}$, differentiate $\frac{dy}{dx}$ w.r.t. $t$ and **divide by $\frac{dx}{dt}$**.

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Example 31 & Ex 5.1 Q28
**Question (NCERT Example 31):** Find $\frac{dy}{dx}$, if $x = a\cos\theta$ and $y = a\sin\theta$.

**Solution:**
1. Differentiate $x$ and $y$ with respect to the parameter $\theta$:
   $$\frac{dx}{d\theta} = -a\sin\theta, \quad \frac{dy}{d\theta} = a\cos\theta$$
2. Use the parametric formula $\frac{dy}{dx} = \frac{dy/d\theta}{dx/d\theta}$:
   $$\frac{dy}{dx} = \frac{a\cos\theta}{-a\sin\theta} = -\cot\theta$$

---

### Example 2 (Medium/Board Level) — NCERT Exercise 5.7, Q13
**Question:** If $y = 3\cos(\log x) + 4\sin(\log x)$, show that $x^2 y_2 + x y_1 + y = 0$.

**Solution (Full Step-Marking Format):**
1. Differentiate both sides with respect to $x$ to find $y_1 = \frac{dy}{dx}$:
   $$y_1 = 3(-\sin(\log x)) \cdot \frac{1}{x} + 4\cos(\log x) \cdot \frac{1}{x}$$
   $$y_1 = \frac{-3\sin(\log x) + 4\cos(\log x)}{x}$$
2. **Smart step:** Multiply both sides by $x$ before taking the second derivative:
   $$x y_1 = -3\sin(\log x) + 4\cos(\log x)$$
3. Differentiate again with respect to $x$ (apply Product Rule on the left):
   $$x y_2 + y_1(1) = -3\cos(\log x)\cdot\frac{1}{x} - 4\sin(\log x)\cdot\frac{1}{x}$$
   $$x y_2 + y_1 = \frac{-[3\cos(\log x) + 4\sin(\log x)]}{x}$$
4. Notice the numerator inside the bracket is $y$:
   $$x y_2 + y_1 = \frac{-y}{x}$$
5. Multiply both sides by $x$:
   $$x^2 y_2 + x y_1 = -y \Rightarrow x^2 y_2 + x y_1 + y = 0$$
   Hence proved.

---

### Example 3 (Hard/CUET Level) — NCERT Exercise 5.5, Q6 & Example 43
**Question (NCERT Example 43):** Differentiate $\sin^2 x$ with respect to $e^{\cos x}$.

**Solution:**
1. Let $u(x) = \sin^2 x$ and $v(x) = e^{\cos x}$. We need $\frac{du}{dv} = \frac{du/dx}{dv/dx}$.
2. Differentiate $u$ w.r.t. $x$ using Chain Rule:
   $$\frac{du}{dx} = 2\sin x \cdot \frac{d}{dx}(\sin x) = 2\sin x \cos x$$
3. Differentiate $v$ w.r.t. $x$ using Chain Rule:
   $$\frac{dv}{dx} = e^{\cos x} \cdot \frac{d}{dx}(\cos x) = -(\sin x) e^{\cos x}$$
4. Divide $\frac{du}{dx}$ by $\frac{dv}{dx}$ (assuming $\sin x \neq 0$):
   $$\frac{du}{dv} = \frac{2\sin x \cos x}{-(\sin x) e^{\cos x}} = -\frac{2\cos x}{e^{\cos x}}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — L'Hôpital's Rule for Continuity $k$ MCQs:**
   When finding $k$ in a $\frac{0}{0}$ limit like $\lim_{x \to \pi/2} \frac{k\cos x}{\pi - 2x} = 3$, differentiate the numerator and denominator **separately** w.r.t. $x$, then plug $x = \frac{\pi}{2}$:
   $$\frac{-k\sin(\frac{\pi}{2})}{-2} = \frac{k}{2} = 3 \Rightarrow k = 6$$
   Solved in 5 seconds instead of doing $x = \frac{\pi}{2} + h$ substitution!
2. **Shortcut 2 — Memorize $\frac{d}{dx}(x^x)$ & Corner Discontinuities:**
   - $\frac{d}{dx}(x^x) = x^x(1 + \log x)$ (saves 60 seconds in MCQs!).
   - $|x - a|$ is **always continuous** everywhere, **not differentiable** at $x = a$.
   - Greatest integer $[x]$ is **discontinuous** (and not differentiable) at every integer $x \in Z$.

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 ($\log(u + v) = \log u + \log v$):** NEVER split addition inside a logarithm! For $y = x^x + (\sin x)^x$, you MUST set $y = u + v$ and take $\log$ on $u$ and $v$ separately.
- **Trap #2 (Parametric Second Derivative):** Writing $\frac{d^2y}{dx^2} = \frac{d^2y/dt^2}{d^2x/dt^2}$ is completely wrong! It MUST be:
  $$\frac{d^2y}{dx^2} = \frac{\frac{d}{dt}(\frac{dy}{dx})}{\frac{dx}{dt}}$$
- **Trap #3 (Confusing $a^x$ with $x^n$):** $\frac{d}{dx}(a^x) = a^x \log a$, NOT $x a^{x-1}$!
- **Trap #4 (Missing Chain Rule on $\sin^2 x$):** $\frac{d}{dx}(\sin^2 x) = 2\sin x \cos x$, not $2\sin x$.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 5.1 Q28):** Find the value of $k$ so that $f(x) = kx + 1$ for $x \le 5$ and $f(x) = 3x - 5$ for $x > 5$ is continuous at $x = 5$.
2. **(Board-Level — NCERT Ex 5.7 Q17):** If $y = (\tan^{-1} x)^2$, show that $(x^2 + 1)^2 y_2 + 2x(x^2 + 1) y_1 = 2$.
3. **(CUET MCQ — Standard Derivative):** If $y = e^{\log x}$ for $x > 0$, then $\frac{dy}{dx}$ is equal to:
   (A) $\frac{1}{x}$   (B) $e^{\log x}$   (C) $1$   (D) $0$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $\text{LHL} = f(5) = 5k + 1$, and $\text{RHL} = \lim_{x \to 5^+}(3x - 5) = 10$. Setting $5k + 1 = 10$ gives $k = \frac{9}{5}$.
2. $y_1 = \frac{2\tan^{-1} x}{1 + x^2} \Rightarrow (x^2 + 1)y_1 = 2\tan^{-1} x$. Differentiating again: $(x^2 + 1)y_2 + 2x y_1 = \frac{2}{x^2 + 1}$. Multiplying both sides by $(x^2 + 1)$ gives $(x^2 + 1)^2 y_2 + 2x(x^2 + 1)y_1 = 2$.
3. **(C) $1$**. Since $e^{\log x} = x$ for $x > 0$, we simply have $y = x \Rightarrow \frac{dy}{dx} = 1$.

</details>
