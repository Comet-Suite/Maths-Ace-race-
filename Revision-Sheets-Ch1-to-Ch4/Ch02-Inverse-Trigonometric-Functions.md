# Chapter 2: Inverse Trigonometric Functions — Master Learning Sheet

> **NCERT Source:** `lemh102.pdf` (Class 12 Core Maths, Chapter 2) | **Board Weightage:** Unit I (8 Marks combined with Ch 1) | **CUET Role:** 2–3 MCQs (10–15 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Think of normal trigonometry ($\sin x$) as a **calculator button** where you type in an **angle** (like $\frac{\pi}{6}$ or $30^\circ$) and it spits out a **number** ($\frac{1}{2}$).

**Inverse Trigonometry** ($\sin^{-1} x$) is the **Reverse Button**: you type in the **number** ($\frac{1}{2}$), and it tells you the **angle** ($\frac{\pi}{6}$).

Why is there a catch? Because $\sin(30^\circ) = \frac{1}{2}$, $\sin(150^\circ) = \frac{1}{2}$, and $\sin(390^\circ) = \frac{1}{2}$! A function cannot give 10 different answers for one input. So NCERT restricts each inverse function to a strict **Principal Value Branch** (a "VIP Angle Room") so there is always **one clean answer**:
- **Team A (Odd / Right Half-Circle):** $\sin^{-1} x \in [-\frac{\pi}{2}, \frac{\pi}{2}]$, $\tan^{-1} x \in (-\frac{\pi}{2}, \frac{\pi}{2})$, $\text{cosec}^{-1} x \in [-\frac{\pi}{2}, \frac{\pi}{2}] - \{0\}$.
- **Team B ($\pi$-Team / Top Half-Circle):** $\cos^{-1} x \in [0, \pi]$, $\cot^{-1} x \in (0, \pi)$, $\sec^{-1} x \in [0, \pi] - \{\frac{\pi}{2}\}$.

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Finding Principal Value (Ex 2.1)
1. **Name it $y$:** Write $y = \sin^{-1}(\text{value})$ (or whichever function is given), so $\sin y = \text{value}$.
2. **Handle the minus sign using the Two-Team Rule:**
   - If the function is in **Team A** ($\sin^{-1}, \tan^{-1}, \text{cosec}^{-1}$), pull the minus sign straight outside: $\sin^{-1}(-x) = -\sin^{-1}(x)$.
   - If the function is in **Team B** ($\cos^{-1}, \sec^{-1}, \cot^{-1}$), subtract from $\pi$: $\cos^{-1}(-x) = \pi - \cos^{-1}(x)$.
3. **Check the VIP Room:** Verify your final angle lies inside that function's Principal Value Branch!

### Method B: Simplifying Algebraic Expressions (Ex 2.2)
1. Look at the square root or trig pattern inside the bracket and pick the matching substitution:
   - See $\sqrt{a^2 - x^2}$? Put $x = a\sin\theta$ or $x = a\cos\theta$.
   - See $\sqrt{a^2 + x^2}$? Put $x = a\tan\theta$.
   - See $\sqrt{x^2 - a^2}$? Put $x = a\sec\theta$.
   - See $\frac{1 - \cos x}{1 + \cos x}$? Use $1 - \cos x = 2\sin^2(\frac{x}{2})$ and $1 + \cos x = 2\cos^2(\frac{x}{2})$.
2. Simplify until the inside matches the outside inverse function (e.g., $\tan^{-1}(\tan\theta) = \theta$), then substitute $\theta$ back in terms of $x$.

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Example 2
**Question:** Find the principal value of $\cot^{-1}(\frac{-1}{\sqrt{3}})$.

**Solution:**
1. Let $y = \cot^{-1}(\frac{-1}{\sqrt{3}})$. Then:
   $$\cot y = -\frac{1}{\sqrt{3}} = -\cot(\frac{\pi}{3})$$
2. Since $\cot^{-1}$ belongs to **Team B**, its principal value branch is $(0, \pi)$. Use $\cot(\pi - \theta) = -\cot\theta$:
   $$\cot y = \cot(\pi - \frac{\pi}{3}) = \cot(\frac{2\pi}{3})$$
3. Since $\frac{2\pi}{3} \in (0, \pi)$, the principal value of $\cot^{-1}(\frac{-1}{\sqrt{3}})$ is:
   $$\frac{2\pi}{3}$$

---

### Example 2 (Medium/Board Level) — NCERT Example 4
**Question:** Express $\tan^{-1}(\frac{\cos x}{1 - \sin x})$, $-\frac{3\pi}{2} < x < \frac{\pi}{2}$ in the simplest form.

**Solution (Full Step-Marking Format):**
1. Rewrite $\cos x$ and $1 - \sin x$ using half-angle identities $\cos x = \cos^2(\frac{x}{2}) - \sin^2(\frac{x}{2})$ and $1 = \cos^2(\frac{x}{2}) + \sin^2(\frac{x}{2})$, $\sin x = 2\sin(\frac{x}{2})\cos(\frac{x}{2})$:
   $$\tan^{-1}(\frac{\cos^2(\frac{x}{2}) - \sin^2(\frac{x}{2})}{\cos^2(\frac{x}{2}) + \sin^2(\frac{x}{2}) - 2\sin(\frac{x}{2})\cos(\frac{x}{2})})$$
2. Factor numerator as $(a + b)(a - b)$ and denominator as $(a - b)^2$:
   $$= \tan^{-1}(\frac{(\cos(\frac{x}{2}) + \sin(\frac{x}{2}))(\cos(\frac{x}{2}) - \sin(\frac{x}{2}))}{(\cos(\frac{x}{2}) - \sin(\frac{x}{2}))^2}) = \tan^{-1}(\frac{\cos(\frac{x}{2}) + \sin(\frac{x}{2})}{\cos(\frac{x}{2}) - \sin(\frac{x}{2})})$$
3. Divide numerator and denominator by $\cos(\frac{x}{2})$:
   $$= \tan^{-1}(\frac{1 + \tan(\frac{x}{2})}{1 - \tan(\frac{x}{2})}) = \tan^{-1}(\tan(\frac{\pi}{4} + \frac{x}{2}))$$
4. Check the interval: since $-\frac{3\pi}{2} < x < \frac{\pi}{2}$, dividing by $2$ and adding $\frac{\pi}{4}$ gives:
   $$-\frac{\pi}{2} < \frac{\pi}{4} + \frac{x}{2} < \frac{\pi}{2}$$
   which lies inside the principal branch $(-\frac{\pi}{2}, \frac{\pi}{2})$ of $\tan^{-1}$. Thus the simplest form is:
   $$\frac{\pi}{4} + \frac{x}{2}$$

---

### Example 3 (Hard/CUET Level) — NCERT Miscellaneous Exercise, Q1 & Q2
**Question:** Find the value of (i) $\cos^{-1}(\cos(\frac{13\pi}{6}))$ and (ii) $\tan^{-1}(\tan(\frac{7\pi}{6}))$.

**Solution:**
- **(i)** Beware! $\frac{13\pi}{6}$ is **not** in $[0, \pi]$, so you cannot write $\frac{13\pi}{6}$. Rewrite using $2\pi$:
  $$\frac{13\pi}{6} = 2\pi + \frac{\pi}{6}$$
  $$\cos(2\pi + \frac{\pi}{6}) = \cos(\frac{\pi}{6})$$
  Since $\frac{\pi}{6} \in [0, \pi]$, we get:
  $$\cos^{-1}(\cos(\frac{13\pi}{6})) = \cos^{-1}(\cos(\frac{\pi}{6})) = \frac{\pi}{6}$$
- **(ii)** Beware! $\frac{7\pi}{6}$ is **not** in $(-\frac{\pi}{2}, \frac{\pi}{2})$. Rewrite using $\pi$:
  $$\frac{7\pi}{6} = \pi + \frac{\pi}{6}$$
  $$\tan(\pi + \frac{\pi}{6}) = \tan(\frac{\pi}{6})$$
  Since $\frac{\pi}{6} \in (-\frac{\pi}{2}, \frac{\pi}{2})$, we get:
  $$\tan^{-1}(\tan(\frac{7\pi}{6})) = \tan^{-1}(\tan(\frac{\pi}{6})) = \frac{\pi}{6}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — The Right-Triangle Trick for Mixed Functions (NCERT Misc Q13):**
   If CUET asks for $\sin(\tan^{-1} x)$ or $\cos(\sin^{-1} x)$, draw a quick right triangle! For $\theta = \tan^{-1} x$, set $\tan\theta = \frac{x}{1}$ (Opposite $= x$, Adjacent $= 1$), so Hypotenuse $= \sqrt{1 + x^2}$. Instantly read off:
   $$\sin(\tan^{-1} x) = \frac{x}{\sqrt{1 + x^2}}$$
   Done in 10 seconds without any identities!
2. **Shortcut 2 — Option Plug-in for Equations (NCERT Misc Q14):**
   For equations like $\sin^{-1}(1 - x) - 2\sin^{-1} x = \frac{\pi}{2}$, **never solve algebraically in CUET**. Plug the 4 options directly!
   - Test $x = 0$: $\sin^{-1}(1) - 2\sin^{-1}(0) = \frac{\pi}{2} - 0 = \frac{\pi}{2}$ (True!).
   - Test $x = \frac{1}{2}$: $\sin^{-1}(\frac{1}{2}) - 2\sin^{-1}(\frac{1}{2}) = -\frac{\pi}{6} \neq \frac{\pi}{2}$ (False!).
   Answer $x = 0$ found in 10 seconds.

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Blind Cancellation):** Writing $\sin^{-1}(\sin(\frac{2\pi}{3})) = \frac{2\pi}{3}$ is the **#1 mistake**! Always check if the angle is inside the Principal Value Branch first. Here $\sin(\frac{2\pi}{3}) = \sin(\pi - \frac{\pi}{3}) = \sin(\frac{\pi}{3})$, so the answer is $\frac{\pi}{3}$.
- **Trap #2 (Wrong Minus Rule):** Writing $\cos^{-1}(-\frac{1}{2}) = -\frac{\pi}{3}$ is wrong! Team B ($\cos^{-1}, \sec^{-1}, \cot^{-1}$) ALWAYS uses $\pi - \theta$, so $\cos^{-1}(-\frac{1}{2}) = \pi - \frac{\pi}{3} = \frac{2\pi}{3}$.
- **Trap #3 (Confusing $\sin^{-1} x$ with $(\sin x)^{-1}$):** NCERT explicitly warns in Section 2.2 that $\sin^{-1} x \neq \frac{1}{\sin x}$. The reciprocal of $\sin x$ is $(\sin x)^{-1} = \text{cosec } x$.
- **Trap #4 (Open vs Closed Brackets in Range MCQs):** $\sin^{-1}$ and $\cos^{-1}$ have closed brackets $[-\frac{\pi}{2}, \frac{\pi}{2}]$ and $[0, \pi]$, while $\tan^{-1}$ and $\cot^{-1}$ have open brackets $(-\frac{\pi}{2}, \frac{\pi}{2})$ and $(0, \pi)$.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 2.1 Q11):** Find the value of $\tan^{-1}(1) + \cos^{-1}(-\frac{1}{2}) + \sin^{-1}(-\frac{1}{2})$.
2. **(Board-Level — NCERT Ex 2.2 Q4):** Write $\tan^{-1}(\sqrt{\frac{1 - \cos x}{1 + \cos x}})$, $0 < x < \pi$ in the simplest form.
3. **(CUET MCQ — NCERT Ex 2.1 Q14):** $\tan^{-1}(\sqrt{3}) - \sec^{-1}(-2)$ is equal to:
   (A) $\pi$   (B) $-\frac{\pi}{3}$   (C) $\frac{\pi}{3}$   (D) $\frac{2\pi}{3}$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $\tan^{-1}(1) = \frac{\pi}{4}$, $\cos^{-1}(-\frac{1}{2}) = \pi - \frac{\pi}{3} = \frac{2\pi}{3}$, $\sin^{-1}(-\frac{1}{2}) = -\frac{\pi}{6}$. Sum $= \frac{\pi}{4} + \frac{2\pi}{3} - \frac{\pi}{6} = \frac{3\pi + 8\pi - 2\pi}{12} = \frac{9\pi}{12} = \frac{3\pi}{4}$.
2. Using $1 - \cos x = 2\sin^2(\frac{x}{2})$ and $1 + \cos x = 2\cos^2(\frac{x}{2})$, we get $\tan^{-1}(\sqrt{\tan^2(\frac{x}{2})})$. Since $0 < x < \pi \Rightarrow 0 < \frac{x}{2} < \frac{\pi}{2}$ (first quadrant, $\tan(\frac{x}{2}) > 0$), this equals $\tan^{-1}(\tan(\frac{x}{2})) = \frac{x}{2}$.
3. **(B) $-\frac{\pi}{3}$**. $\tan^{-1}(\sqrt{3}) = \frac{\pi}{3}$ and $\sec^{-1}(-2) = \pi - \sec^{-1}(2) = \pi - \frac{\pi}{3} = \frac{2\pi}{3}$. Thus $\frac{\pi}{3} - \frac{2\pi}{3} = -\frac{\pi}{3}$.

</details>
