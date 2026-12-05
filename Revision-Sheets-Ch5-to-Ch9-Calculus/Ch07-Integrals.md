# Chapter 7: Integrals — Master Learning Sheet

> **NCERT Source:** `lemh201.pdf` (Class 12 Core Maths, Chapter 7 — Note: Definite Integral as Limit of Sum is NOT in the 2026–27 syllabus!) | **Board Weightage:** 8–12 Marks | **CUET Role:** 4–6 MCQs (20–30 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Integration is literally **Differentiation in reverse** (the "Undo Button"!). If the derivative of $x^3$ is $3x^2$, then the integral of $3x^2$ brings you right back to $x^3 + C$ (we always add a constant $+ C$ in indefinite integrals because the derivative of any constant is $0$).

And what is a **Definite Integral** $\int_a^b f(x) dx$? Instead of giving an algebraic formula $+ C$, it locks in start and end limits $a$ and $b$ and gives a **single number** representing the net signed area under the curve from $x = a$ to $x = b$!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

When you look at an integral, run through this **4-Step Recognition Checklist** in order:
1. **Can I split or apply a direct formula (Ex 7.1 / 7.4)?** Simplify algebra first (divide terms separately, or complete the square in quadratic denominators $x^2 + bx + c$).
2. **Do I see a function AND its derivative (Ex 7.2)?** Put the inner function $g(x) = t$, replace $g'(x) dx = dt$, and integrate in $t$.
3. **Is it a product $u \cdot v$ or $e^x[f(x) + f'(x)]$ (Ex 7.6)?**
   - Check $\int e^x [f(x) + f'(x)] dx = e^x f(x) + C$ first!
   - Otherwise use **By Parts (ILATE order for $u$):** $\int u v dx = u \int v dx - \int (u' \int v dx) dx$.
4. **Is it a Definite Integral with tricky limits (Ex 7.10)?**
   - Symmetric limits $[-a, a]$? Test **Odd/Even ($P_7$)** first ($f(-x) = -f(x) \Rightarrow 0$)!
   - Limits $[0, a]$ or $[a, b]$ with $\sin x, \cos x$, or symmetric denominators? Use **King's Property ($P_4$ / $P_3$):** replace $x$ with $(a + b - x)$ and add the two equations!

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Ex 7.2 Q37 & Ex 7.6 Q17
**Question:** Evaluate (a) $\int \frac{x^3 \sin(\tan^{-1} x^4)}{1 + x^8} dx$ (NCERT Ex 7.2 Q37), and (b) $\int e^x (\frac{1}{x} - \frac{1}{x^2}) dx$.

**Solution:**
- **(a)** Put $t = \tan^{-1}(x^4)$. Differentiating gives $dt = \frac{4x^3}{1 + (x^4)^2} dx = \frac{4x^3}{1 + x^8} dx \Rightarrow \frac{x^3 dx}{1 + x^8} = \frac{dt}{4}$.
  $$\int \frac{x^3 \sin(\tan^{-1} x^4)}{1 + x^8} dx = \frac{1}{4}\int \sin t \, dt = -\frac{1}{4}\cos t + C = -\frac{1}{4}\cos(\tan^{-1} x^4) + C$$
- **(b)** Here $f(x) = \frac{1}{x}$ and $f'(x) = -\frac{1}{x^2}$. Using $\int e^x[f(x) + f'(x)] dx = e^x f(x) + C$:
  $$\int e^x (\frac{1}{x} - \frac{1}{x^2}) dx = \frac{e^x}{x} + C$$

---

### Example 2 (Medium/Board Level) — NCERT Example 32
**Question:** Evaluate $\int_0^{\pi/2} \frac{\sin^4 x}{\sin^4 x + \cos^4 x} dx$.

**Solution (Full Step-Marking Format):**
1. Let the given integral be equation (1):
   $$I = \int_0^{\pi/2} \frac{\sin^4 x}{\sin^4 x + \cos^4 x} dx$$
2. Apply King's Property $P_4$: $\int_0^a f(x) dx = \int_0^a f(a - x) dx$ with $a = \frac{\pi}{2}$:
   $$I = \int_0^{\pi/2} \frac{\sin^4(\frac{\pi}{2} - x)}{\sin^4(\frac{\pi}{2} - x) + \cos^4(\frac{\pi}{2} - x)} dx$$
   Since $\sin(\frac{\pi}{2} - x) = \cos x$ and $\cos(\frac{\pi}{2} - x) = \sin x$:
   $$I = \int_0^{\pi/2} \frac{\cos^4 x}{\cos^4 x + \sin^4 x} dx$$
3. Add equation (1) and equation (2):
   $$2I = \int_0^{\pi/2} \frac{\sin^4 x + \cos^4 x}{\sin^4 x + \cos^4 x} dx = \int_0^{\pi/2} 1 \, dx$$
4. Integrate and apply limits:
   $$2I = [x]_0^{\pi/2} = \frac{\pi}{2} - 0 = \frac{\pi}{2} \Rightarrow I = \frac{\pi}{4}$$

---

### Example 3 (Hard/CUET Level) — NCERT Example 30
**Question:** Evaluate $\int_0^\pi \frac{x \sin x}{1 + \cos^2 x} dx$.

**Solution:**
1. Let $I = \int_0^\pi \frac{x \sin x}{1 + \cos^2 x} dx$.
2. Apply King's Property $P_4$ ($x \to \pi - x$):
   $$I = \int_0^\pi \frac{(\pi - x)\sin(\pi - x)}{1 + \cos^2(\pi - x)} dx = \int_0^\pi \frac{(\pi - x)\sin x}{1 + \cos^2 x} dx$$
   $$I = \pi \int_0^\pi \frac{\sin x}{1 + \cos^2 x} dx - I$$
3. Move $-I$ to the left:
   $$2I = \pi \int_0^\pi \frac{\sin x}{1 + \cos^2 x} dx \Rightarrow I = \frac{\pi}{2} \int_0^\pi \frac{\sin x}{1 + \cos^2 x} dx$$
4. Substitute $\cos x = t \Rightarrow -\sin x \, dx = dt$. When $x = 0, t = 1$; when $x = \pi, t = -1$:
   $$I = \frac{\pi}{2} \int_1^{-1} \frac{-dt}{1 + t^2} = \frac{\pi}{2} \int_{-1}^1 \frac{dt}{1 + t^2} = \pi \int_0^1 \frac{dt}{1 + t^2}$$
   $$= \pi [\tan^{-1} t]_0^1 = \pi(\frac{\pi}{4} - 0) = \frac{\pi^2}{4}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Differentiate the Options (Indefinite Integrals):**
   Stuck on an Indefinite Integral MCQ $\int f(x) dx$? Differentiate the 4 answer choices (or plug in a simple number like $x = 0$ or $x = 1$ into the derivatives)! The option whose derivative equals the original integrand is guaranteed to be right.
2. **Shortcut 2 — Generalized King & Odd-Function Killers:**
   - For ANY symmetric ratio integral $\int_a^b \frac{f(x)}{f(x) + f(a + b - x)} dx$: the answer is ALWAYS $\frac{b - a}{2}$! (e.g., $\int_{\pi/6}^{\pi/3} \frac{1}{1 + \sqrt{\tan x}} dx$ from NCERT Ex 7.10 Q3 is $\frac{\pi/3 - \pi/6}{2} = \frac{\pi}{12}$ in 3 seconds!)
   - For $\int_{-a}^a f(x) dx$, check $f(-x)$ first: if $f(-x) = -f(x)$ (like $x^3\cos^4 x$ or $\sin^7 x$), answer is **$0$** in 2 seconds!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Forgetting $+ C$):** Every indefinite integral loses $0.5$ marks in Boards if $+ C$ is omitted.
- **Trap #2 (Not Updating Limits in Definite Substitution):** If you substitute $t = \cos x$ on $[0, \pi]$, you MUST change the limits from $x = 0, \pi$ to $t = 1, -1$!
- **Trap #3 (Writing $\int \log x \, dx = \frac{1}{x}$):** $\frac{1}{x}$ is the *derivative* of $\log x$. To integrate $\log x$, use By Parts with $v = 1$: $\int \log x \, dx = x\log x - x + C$.
- **Trap #4 (Missing $\frac{1}{a}$ in $\int \frac{dx}{x^2 + a^2}$):** $\int \frac{dx}{x^2 + a^2} = \frac{1}{a}\tan^{-1}(\frac{x}{a}) + C$, whereas $\int \frac{dx}{\sqrt{a^2 - x^2}} = \sin^{-1}(\frac{x}{a}) + C$ has NO $\frac{1}{a}$!

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 7.10 Q13):** Evaluate $\int_{-\pi/2}^{\pi/2} \sin^7 x \, dx$.
2. **(Board-Level — NCERT Example 33):** Evaluate $\int_{\pi/6}^{\pi/3} \frac{dx}{1 + \sqrt{\tan x}}$.
3. **(CUET MCQ — NCERT Misc Q40):** If $f(a + b - x) = f(x)$, then $\int_a^b x f(x) dx$ is equal to:
   (A) $\frac{a + b}{2}\int_a^b f(b - x) dx$   (B) $\frac{a + b}{2}\int_a^b f(b + x) dx$   (C) $\frac{b - a}{2}\int_a^b f(x) dx$   (D) $\frac{a + b}{2}\int_a^b f(x) dx$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. Let $f(x) = \sin^7 x$. Then $f(-x) = (\sin(-x))^7 = -\sin^7 x = -f(x)$ (odd function). By $P_7$, $\int_{-\pi/2}^{\pi/2} \sin^7 x \, dx = 0$.
2. Rewrite as $I = \int_{\pi/6}^{\pi/3} \frac{\sqrt{\cos x}}{\sqrt{\cos x} + \sqrt{\sin x}} dx$. Using $P_3$ ($x \to \frac{\pi}{6} + \frac{\pi}{3} - x = \frac{\pi}{2} - x$) gives $I = \int_{\pi/6}^{\pi/3} \frac{\sqrt{\sin x}}{\sqrt{\sin x} + \sqrt{\cos x}} dx$. Adding both gives $2I = \int_{\pi/6}^{\pi/3} 1 \, dx = \frac{\pi}{3} - \frac{\pi}{6} = \frac{\pi}{6} \Rightarrow I = \frac{\pi}{12}$.
3. **(D) $\frac{a + b}{2}\int_a^b f(x) dx$**. Using $P_3$, $I = \int_a^b (a + b - x)f(a + b - x)dx = (a + b)\int_a^b f(x)dx - I \Rightarrow 2I = (a + b)\int_a^b f(x)dx$.

</details>
