# Formula & CUET Cheat Sheet: Chapters 5 to 9 Calculus (Obsidian LaTeX Edition)

> **Board Weightage:** Unit III = 35 / 80 Marks | **CUET Role:** 15–20 MCQs (75–100 Marks)

---

## Chapter 5: Continuity & Differentiability (`lemh105.pdf`)
- **Continuity at $x = c$:** $\lim_{x \to c^-} f(x) = \lim_{x \to c^+} f(x) = f(c)$.
- **Core Derivatives:**
  $$\frac{d}{dx}(x^n) = nx^{n-1}, \quad \frac{d}{dx}(\sqrt{x}) = \frac{1}{2\sqrt{x}}, \quad \frac{d}{dx}(a^x) = a^x \log a, \quad \frac{d}{dx}(\log x) = \frac{1}{x}$$
  $$\frac{d}{dx}(\sin^{-1} x) = \frac{1}{\sqrt{1 - x^2}}, \quad \frac{d}{dx}(\tan^{-1} x) = \frac{1}{1 + x^2}, \quad \frac{d}{dx}(x^x) = x^x(1 + \log x)$$
- **Parametric:** $\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$ and $\frac{d^2y}{dx^2} = \frac{\frac{d}{dt}(\frac{dy}{dx})}{\frac{dx}{dt}}$.

## Chapter 6: Applications of Derivatives (`lemh106.pdf`)
- **Increasing / Decreasing:** $f'(x) > 0 \Rightarrow$ strictly increasing; $f'(x) < 0 \Rightarrow$ strictly decreasing.
- **Second Derivative Test:** $f'(c) = 0$ and $f''(c) < 0 \Rightarrow$ Local Maxima; $f''(c) > 0 \Rightarrow$ Local Minima.
- **Bounds:** Maximum of $a\sin x + b\cos x$ is $\sqrt{a^2 + b^2}$; minimum is $-\sqrt{a^2 + b^2}$.

## Chapter 7: Integrals (`lemh201.pdf`)
- **Special Integrals:**
  $$\int \frac{dx}{x^2 + a^2} = \frac{1}{a}\tan^{-1}(\frac{x}{a}) + C, \quad \int \frac{dx}{\sqrt{a^2 - x^2}} = \sin^{-1}(\frac{x}{a}) + C$$
  $$\int \frac{dx}{x^2 - a^2} = \frac{1}{2a}\log|\frac{x - a}{x + a}| + C, \quad \int \frac{dx}{\sqrt{x^2 \pm a^2}} = \log|x + \sqrt{x^2 \pm a^2}| + C$$
  $$\int \sqrt{a^2 - x^2} dx = \frac{x}{2}\sqrt{a^2 - x^2} + \frac{a^2}{2}\sin^{-1}(\frac{x}{a}) + C$$
- **Magic Exponential:** $\int e^x[f(x) + f'(x)] dx = e^x f(x) + C$.
- **King's Property ($P_3$ / $P_4$):** $\int_a^b f(x) dx = \int_a^b f(a + b - x) dx$ and $\int_a^b \frac{f(x)}{f(x) + f(a+b-x)} dx = \frac{b - a}{2}$.
- **Odd / Even ($P_7$):** For $\int_{-a}^a f(x) dx$, odd $f \Rightarrow 0$, even $f \Rightarrow 2\int_0^a f(x) dx$.

## Chapter 8: Applications of Integrals (`lemh202.pdf`)
- **Circle Area ($x^2 + y^2 = r^2$):** $\pi r^2$ (1st quadrant $= \frac{\pi r^2}{4}$).
- **Ellipse Area ($\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$):** $\pi a b$ (1st quadrant $= \frac{\pi ab}{4}$).

## Chapter 9: Differential Equations (`lemh203.pdf`)
- **Order & Degree:** Highest derivative = Order; its power (when polynomial in derivatives) = Degree.
- **Linear DE ($\frac{dy}{dx} + Py = Q$):** $\text{I.F.} = e^{\int P \, dx}$ and $y \cdot (\text{I.F.}) = \int (Q \cdot \text{I.F.}) dx + C$.
