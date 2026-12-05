# Chapter 6: Applications of Derivatives — Master Learning Sheet

> **NCERT Source:** `lemh106.pdf` (Class 12 Core Maths, Chapter 6 — Note: Tangents/Normals & Approximations are NOT in the 2026–27 syllabus!) | **Board Weightage:** 4–6 Marks | **CUET Role:** 3–4 MCQs (15–20 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Now that you know how to calculate a derivative $f'(x)$, what is it actually *good* for? Think of $f'(x)$ as a **slope-and-speedometer tool** with three real-world jobs:
1. **Rate of Change (Ex 6.1):** Tells how fast one thing changes compared to another (e.g., as air enters a balloon, how fast does its radius grow?).
2. **Increasing / Decreasing (Ex 6.2):** Imagine walking left-to-right along a roller-coaster track $y = f(x)$. Where $f'(x) > 0$, you are climbing **uphill** (increasing); where $f'(x) < 0$, you are sliding **downhill** (decreasing).
3. **Maxima & Minima (Ex 6.3):** At the top of a hill (Maximum) or bottom of a valley (Minimum), the roller-coaster track goes flat for an instant ($f'(x) = 0$). Checking $f''(x)$ tells you if it's a hilltop ($f'' < 0$, sad frown) or a valley ($f'' > 0$, happy smile)!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Intervals of Increasing / Decreasing (Ex 6.2)
1. Differentiate $f(x)$ to find $f'(x)$ and factorize it completely.
2. Solve $f'(x) = 0$ to find the critical points and mark them on a number line.
3. Test one easy number inside each sub-interval to check the sign of $f'(x)$:
   - $f'(x) > 0 \Rightarrow$ **Strictly Increasing**
   - $f'(x) < 0 \Rightarrow$ **Strictly Decreasing**

### Method B: Local Maxima / Minima via 2nd Derivative Test (Ex 6.3)
1. Find $f'(x)$ and solve $f'(x) = 0$ to get critical points $x = c$.
2. Find $f''(x)$ and evaluate $f''(c)$:
   - If $f''(c) < 0 \Rightarrow$ $c$ is a point of **Local Maxima** (Max value $= f(c)$).
   - If $f''(c) > 0 \Rightarrow$ $c$ is a point of **Local Minima** (Min value $= f(c)$).
   - (If $f''(c) = 0$, check sign change of $f'(x)$ around $c$.)

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Example 6
**Question:** The total revenue in Rupees received from the sale of $x$ units of a product is given by $R(x) = 3x^2 + 36x + 5$. Find the marginal revenue, when $x = 5$, where by marginal revenue we mean the rate of change of total revenue with respect to the number of items sold at an instant.

**Solution:**
1. Marginal Revenue (MR) is the derivative of $R(x)$ with respect to $x$:
   $$\text{MR} = \frac{dR}{dx} = \frac{d}{dx}(3x^2 + 36x + 5) = 6x + 36$$
2. Substitute $x = 5$:
   $$\text{MR}|_{x=5} = 6(5) + 36 = 30 + 36 = 66$$
   Hence, the required marginal revenue is **₹66**.

---

### Example 2 (Medium/Board Level) — NCERT Example 13 & Ex 6.2 Q6
**Question (NCERT Example 13):** Find the intervals in which the function $f$ given by $f(x) = \sin x + \cos x$, $0 \le x \le 2\pi$ is increasing or decreasing.

**Solution (Full Step-Marking Format):**
1. Differentiate $f(x)$ w.r.t. $x$:
   $$f'(x) = \cos x - \sin x$$
2. Set $f'(x) = 0$ to find critical points in $[0, 2\pi]$:
   $$\cos x - \sin x = 0 \Rightarrow \sin x = \cos x \Rightarrow \tan x = 1$$
   In $[0, 2\pi]$, this gives $x = \frac{\pi}{4}$ and $x = \frac{5\pi}{4}$.
3. These points split $[0, 2\pi]$ into three intervals: $[0, \frac{\pi}{4})$, $(\frac{\pi}{4}, \frac{5\pi}{4})$, and $(\frac{5\pi}{4}, 2\pi]$. Check the sign of $f'(x) = \cos x - \sin x$:
   - In $[0, \frac{\pi}{4})$ (e.g., $x = 0$): $f'(0) = 1 - 0 = 1 > 0 \Rightarrow$ **Increasing**.
   - In $(\frac{\pi}{4}, \frac{5\pi}{4})$ (e.g., $x = \frac{\pi}{2}$): $f'(\frac{\pi}{2}) = 0 - 1 = -1 < 0 \Rightarrow$ **Decreasing**.
   - In $(\frac{5\pi}{4}, 2\pi]$ (e.g., $x = \frac{3\pi}{2}$): $f'(\frac{3\pi}{2}) = 0 - (-1) = 1 > 0 \Rightarrow$ **Increasing**.
4. **Conclusion:** $f$ is increasing on $[0, \frac{\pi}{4}) \cup (\frac{5\pi}{4}, 2\pi]$ and decreasing on $(\frac{\pi}{4}, \frac{5\pi}{4})$.

---

### Example 3 (Hard/CUET Level) — NCERT Example 29 & Ex 6.3 Q19
**Question (NCERT Example 29):** An Apache helicopter of enemy is flying along the curve given by $y = x^2 + 7$. A soldier, placed at $(3, 7)$, wants to shoot down the helicopter when it is nearest to him. Find the nearest distance.

**Solution:**
1. Any point on the curve $y = x^2 + 7$ is $(x, x^2 + 7)$. Its distance $D$ from $(3, 7)$ is:
   $$D = \sqrt{(x - 3)^2 + (x^2 + 7 - 7)^2} = \sqrt{(x - 3)^2 + x^4}$$
2. Minimizing $D$ is equivalent to minimizing $f(x) = D^2 = (x - 3)^2 + x^4$:
   $$f'(x) = 2(x - 3) + 4x^3 = 4x^3 + 2x - 6 = 2(x - 1)(2x^2 + 2x + 3)$$
3. Set $f'(x) = 0$: Since $2x^2 + 2x + 3 = 0$ has discriminant $4 - 24 < 0$ (no real roots), the only real critical point is $x = 1$.
4. Check second derivative $f''(x) = 12x^2 + 2$: at $x = 1$, $f''(1) = 14 > 0$, confirming a minimum!
5. Substitute $x = 1$ back into $D$:
   $$D_{\min} = \sqrt{(1 - 3)^2 + 1^4} = \sqrt{4 + 1} = \sqrt{5} \text{ units}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Symmetry Rule for Optimization Word Problems:**
   In CUET MCQs asking for maximum/minimum geometry values:
   - Rectangle of fixed perimeter with maximum area $\Rightarrow$ **Square**!
   - Rectangle inscribed in a circle of radius $R$ with maximum area $\Rightarrow$ **Square** of area $2R^2$!
   - Two positive numbers with fixed sum $S$ and maximum product $xy$ (or minimum sum of squares $x^2 + y^2$) $\Rightarrow$ **Split half-and-half ($x = y = \frac{S}{2}$)**!
2. **Shortcut 2 — Option Testing & Trig Bounds:**
   - For *"On which interval is $f(x)$ decreasing?"*, pick one test point inside each option's interval and plug it into $f'(x)$. Any interval giving $f'(x) > 0$ is eliminated in 5 seconds!
   - Maximum value of $a\sin x + b\cos x$ is always $\sqrt{a^2 + b^2}$, and minimum is $-\sqrt{a^2 + b^2}$ — zero calculus needed!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Swapping $f'' < 0$ and Minimum):** Students think "$< 0$ means smaller = minimum". WRONG! $f''(c) < 0$ means **Local MAXIMA**; $f''(c) > 0$ means **Local MINIMA**.
- **Trap #2 (Reporting $x = c$ instead of $f(c)$):** If the question asks for *"the maximum value"*, you must plug $c$ back into $f(x)$ to find $f(c)$!
- **Trap #3 (Missing the Minus Sign in Decreasing Rates):** In Ex 6.1 Q7, *"length $x$ is decreasing at $5$ cm/min"* means $\frac{dx}{dt} = -5$, not $+5$.
- **Trap #4 (Forgetting Endpoints in Absolute Max/Min):** On a closed interval $[a, b]$, you must compare $f(a)$ and $f(b)$ along with the critical points!

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 6.1 Q8):** A balloon, which always remains spherical on inflation, is being inflated by pumping in $900$ cubic centimetres of gas per second. Find the rate at which the radius of the balloon increases when the radius is $15$ cm.
2. **(Board-Level — NCERT Ex 6.2 Q4):** Find the intervals in which the function $f$ given by $f(x) = x^2 - 4x + 6$ is (a) strictly increasing, (b) strictly decreasing.
3. **(CUET MCQ — NCERT Ex 6.2 Q13):** On which of the following intervals is the function $f$ given by $f(x) = x^{100} + \sin x - 1$ decreasing?
   (A) $(0, 1)$   (B) $(\frac{\pi}{2}, \pi)$   (C) $(0, \frac{\pi}{2})$   (D) None of these

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $V = \frac{4}{3}\pi r^3 \Rightarrow \frac{dV}{dt} = 4\pi r^2 \frac{dr}{dt}$. Given $\frac{dV}{dt} = 900$ and $r = 15$: $900 = 4\pi(225)\frac{dr}{dt} = 900\pi \frac{dr}{dt} \Rightarrow \frac{dr}{dt} = \frac{1}{\pi}$ cm/s.
2. $f'(x) = 2x - 4 = 2(x - 2)$. $f'(x) = 0 \Rightarrow x = 2$. For $x > 2$, $f'(x) > 0$ so strictly increasing on $(2, \infty)$; for $x < 2$, $f'(x) < 0$ so strictly decreasing on $(-\infty, 2)$.
3. **(D) None of these**. $f'(x) = 100x^{99} + \cos x$. On $(0, 1)$, $100x^{99} > 0$ and $\cos x > 0$. On $(\frac{\pi}{2}, \pi)$, $x > 1$ so $100x^{99} > 100$ while $\cos x \ge -1$, so $f'(x) > 0$ on ALL three intervals!

</details>
