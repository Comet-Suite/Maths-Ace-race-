# Chapter 1: Relations and Functions — Master Learning Sheet

> **NCERT Source:** `lemh101.pdf` (Class 12 Core Maths, Chapter 1) | **Board Weightage:** Unit I (8 Marks combined with Ch 2) | **CUET Role:** 2–3 MCQs (10–15 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Imagine a school classroom full of students (let us call this set $A$).

A **Relation** $R$ on set $A$ is just a **rule of connection** between pairs of students, written as $(a, b) \in R$ (meaning "$a$ is connected to $b$"). Think of an **Equivalence Relation** as a **Friend Group Sorter**: it sorts everyone in the room into neat, non-overlapping clubs (called *Equivalence Classes*) if the rule passes three fairness checks:
1. **Reflexive (The Mirror Rule):** Everyone must be connected to *themselves*: $(a, a) \in R$ for all $a \in A$.
2. **Symmetric (The Two-Way Street):** If $a$ is connected to $b$, then $b$ must also be connected to $a$: $(a, b) \in R \Rightarrow (b, a) \in R$.
3. **Transitive (Friend of a Friend):** If $a$ connects to $b$ and $b$ connects to $c$, then $a$ must connect straight to $c$: $(a, b) \in R$ and $(b, c) \in R \Rightarrow (a, c) \in R$.

A **Function** $f : A \to B$ is like **assigning students ($A$) to chairs ($B$)** where every student sits on **exactly one** chair:
- **One-One (Injective) — No Sharing Chairs:** Two different students can never sit on the same chair. Different inputs give different outputs.
- **Onto (Surjective) — No Empty Chairs:** Every single chair in the room $B$ has at least one student sitting on it. That means $\text{Range} = \text{Co-domain}$.
- **Bijective:** Both One-One and Onto (every student has a unique chair, and no chair is empty). Only bijective functions have an inverse $f^{-1}$.

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Proving an Equivalence Relation on Set $A$
1. **Logic first:** Never test just one or two numbers to prove something is true for all elements — write the proof for a general element $a, b, c \in A$. (Only use a single number example when *disproving*!)
2. **Reflexive step:** Put $b = a$ in the rule of $R$ and check if $(a, a)$ always obeys the rule for every $a \in A$.
3. **Symmetric step:** Start with *"Let $(a, b) \in R$"*, write what that condition means, and rearrange it to show $(b, a) \in R$.
4. **Transitive step:** Start with *"Let $(a, b) \in R$ and $(b, c) \in R$"*, combine the two equations/conditions (add, multiply, or chain them), and deduce $(a, c) \in R$.

### Method B: Proving $f : A \to B$ is One-One and Onto
1. **For One-One:** Assume two inputs give the same output:
   $$f(x_1) = f(x_2)$$
   Simplify algebraically to show $x_1 = x_2$. (If $x^2$, $|x|$, or $\sin x$ is involved, check if two distinct values like $1$ and $-1$ give the same output — if yes, it is *not* one-one!)
2. **For Onto:** Pick any arbitrary element $y \in B$ (co-domain) and set:
   $$y = f(x)$$
   Solve for $x$ in terms of $y$. Verify that this $x$ actually belongs to the domain $A$, and show $f(x) = y$.

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Example 9
**Question:** Prove that the function $f : R \to R$, given by $f(x) = 2x$, is one-one and onto.

**Solution:**
1. **Check One-One:** Let $x_1, x_2 \in R$ such that:
   $$f(x_1) = f(x_2)$$
   $$2x_1 = 2x_2 \Rightarrow x_1 = x_2$$
   Hence, $f$ is **one-one**.
2. **Check Onto:** Let $y \in R$ (co-domain) be any real number. Put $f(x) = y$:
   $$2x = y \Rightarrow x = \frac{y}{2}$$
   Since $y \in R$, we clearly have $\frac{y}{2} \in R$ (domain). Now check:
   $$f(\frac{y}{2}) = 2(\frac{y}{2}) = y$$
   Hence, $f$ is **onto**.

---

### Example 2 (Medium/Board Level) — NCERT Exercise 1.2, Q10
**Question:** Let $A = R - \{3\}$ and $B = R - \{1\}$. Consider the function $f : A \to B$ defined by $f(x) = \frac{x - 2}{x - 3}$. Is $f$ one-one and onto? Justify your answer.

**Solution (Full Step-Marking Format):**
1. **One-One (Injective):** Let $x_1, x_2 \in A$ such that $f(x_1) = f(x_2)$:
   $$\frac{x_1 - 2}{x_1 - 3} = \frac{x_2 - 2}{x_2 - 3}$$
   Cross-multiplying:
   $$(x_1 - 2)(x_2 - 3) = (x_2 - 2)(x_1 - 3)$$
   $$x_1 x_2 - 3x_1 - 2x_2 + 6 = x_1 x_2 - 2x_1 - 3x_2 + 6$$
   Cancelling $x_1 x_2 + 6$ from both sides:
   $$-3x_1 - 2x_2 = -2x_1 - 3x_2 \Rightarrow x_2 = x_1$$
   Therefore, $f$ is **one-one**.
2. **Onto (Surjective):** Let $y \in B = R - \{1\}$ be any element. Set $y = f(x)$:
   $$y = \frac{x - 2}{x - 3}$$
   $$y(x - 3) = x - 2 \Rightarrow xy - 3y = x - 2$$
   $$x(y - 1) = 3y - 2 \Rightarrow x = \frac{3y - 2}{y - 1}$$
   Since $y \neq 1$, $x$ is a well-defined real number. Also, $x \neq 3$ because if $\frac{3y - 2}{y - 1} = 3$, then $3y - 2 = 3y - 3 \Rightarrow -2 = -3$, which is impossible. Thus $x \in A = R - \{3\}$.
   Now verify $f(x)$:
   $$f(\frac{3y - 2}{y - 1}) = \frac{\frac{3y - 2}{y - 1} - 2}{\frac{3y - 2}{y - 1} - 3} = \frac{3y - 2 - 2y + 2}{3y - 2 - 3y + 3} = \frac{y}{1} = y$$
   Therefore, $f$ is **onto**. Hence, $f$ is both one-one and onto (bijective).

---

### Example 3 (Hard/CUET Level) — NCERT Miscellaneous Exercise, Q1 & Example 24
**Question (NCERT Misc Q1):** Show that the function $f : R \to \{x \in R : -1 < x < 1\}$ defined by $f(x) = \frac{x}{1 + |x|}$, $x \in R$ is one-one and onto.

**Solution:**
1. **One-One:** Let $x_1, x_2 \in R$ and $f(x_1) = f(x_2)$.
   - **Case I ($x_1 \ge 0, x_2 \ge 0$):** $|x_1| = x_1$ and $|x_2| = x_2$, so:
     $$\frac{x_1}{1 + x_1} = \frac{x_2}{1 + x_2} \Rightarrow x_1 + x_1 x_2 = x_2 + x_1 x_2 \Rightarrow x_1 = x_2$$
   - **Case II ($x_1 < 0, x_2 < 0$):** $|x_1| = -x_1$ and $|x_2| = -x_2$, so:
     $$\frac{x_1}{1 - x_1} = \frac{x_2}{1 - x_2} \Rightarrow x_1 - x_1 x_2 = x_2 - x_1 x_2 \Rightarrow x_1 = x_2$$
   - **Case III (Opposite signs, say $x_1 \ge 0, x_2 < 0$):** Here $f(x_1) \ge 0$ while $f(x_2) < 0$, so $f(x_1) = f(x_2)$ is impossible!
   Hence, $f$ is **one-one**.
2. **Onto:** Let $y \in (-1, 1)$.
   - If $0 \le y < 1$, choose $x = \frac{y}{1 - y} \ge 0$. Then $f(x) = \frac{y/(1 - y)}{1 + y/(1 - y)} = y$.
   - If $-1 < y < 0$, choose $x = \frac{y}{1 + y} < 0$. Then $f(x) = \frac{y/(1 + y)}{1 - y/(1 + y)} = y$.
   In both cases, $x \in R$ exists such that $f(x) = y$. Hence, $f$ is **onto**.

---

## 4. ⚡ The CUET 60-Second Kill

In CUET, Chapter 1 appears almost exclusively as **counting MCQs** or **quick injectivity/surjectivity domain checks**:

1. **Shortcut 1 — Counting Relations & Functions Formula Bank:**
   If set $A$ has $m$ elements and set $B$ has $n$ elements:
   - Total relations on $A$: $$2^{m^2}$$
   - Total reflexive relations on $A$: $$2^{m^2 - m}$$
   - Total symmetric relations on $A$: $$2^{\frac{m(m + 1)}{2}}$$
   - Total one-one functions from $A$ to $A$: $$m!$$
   - Total equivalence relations on $A = \{1, 2, 3\}$ containing $(1, 2)$ (NCERT Ex 24 / Misc Q7): **$2$** (the minimal one and the universal relation $A \times A$).
2. **Shortcut 2 — The Quick Counterexample & Finite-Set Rule:**
   - To check One-One in 5 seconds, immediately plug **$x = 1$ and $x = -1$** (for $x^2, |x|, \cos x$) or **$x = 0$ and $x = \pi$** (for $\sin x$). If two inputs match, it is *many-one*!
   - Remember NCERT Examples 13 & 14: For a **finite set $X$**, a function $f : X \to X$ is **one-one if and only if it is onto**!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Domain Blindness):** Never judge a function without checking the arrow! $f(x) = x^2$ is **one-one** on $N \to N$, but **not one-one** on $Z \to Z$ or $R \to R$. Similarly, $f(x) = 2x$ is **onto** on $R \to R$, but **not onto** on $N \to N$ (since $3 \in N$ has no pre-image $1.5 \in N$).
- **Trap #2 (Proving with Examples):** Giving 2 numerical pairs like $(2, 4)$ and $(4, 6)$ does **not** prove a relation on $Z$ is transitive. You must use general letters $a, b, c$.
- **Trap #3 (Fractions & Negatives in $a \le b^2$ or $a \le b^3$):** In NCERT Ex 1.1 Q2 & Q5, $a = \frac{1}{2} \in R$ fails reflexivity because $\frac{1}{2} \le (\frac{1}{2})^2 = \frac{1}{4}$ is **false**! Always test $\frac{1}{2}$ and $-1$.
- **Trap #4 (Confusing "No chain = Transitive"):** If $R = \{(1, 1), (2, 2), (3, 3), (1, 2)\}$, it **IS transitive** because there is no $(b, c)$ starting with $2$ (other than $(2, 2)$, which gives $(1, 2) \in R$).

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 1.1 Q1(i)):** Determine whether the relation $R$ in the set $A = \{1, 2, 3, \dots, 14\}$ defined as $R = \{(x, y) : 3x - y = 0\}$ is reflexive, symmetric, and transitive.
2. **(Board-Level — NCERT Ex 1.1 Q9(i)):** Show that the relation $R$ in the set $A = \{x \in Z : 0 \le x \le 12\}$ given by $R = \{(a, b) : |a - b| \text{ is a multiple of } 4\}$ is an equivalence relation. Also find the set of all elements related to $1$ (equivalence class $[1]$).
3. **(CUET MCQ — NCERT Misc Q6):** Let $A = \{1, 2, 3\}$. Then the number of relations containing $(1, 2)$ and $(1, 3)$ which are reflexive and symmetric but not transitive is:
   (A) $1$   (B) $2$   (C) $3$   (D) $4$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $R = \{(1, 3), (2, 6), (3, 9), (4, 12)\}$.
   - Not reflexive: $(1, 1) \notin R$.
   - Not symmetric: $(1, 3) \in R$ but $(3, 1) \notin R$.
   - Not transitive: $(1, 3) \in R$ and $(3, 9) \in R$, but $(1, 9) \notin R$.
2. - **Reflexive:** $|a - a| = 0 = 4 \times 0$, so $(a, a) \in R$.
   - **Symmetric:** If $|a - b| = 4k$, then $|b - a| = |a - b| = 4k$, so $(b, a) \in R$.
   - **Transitive:** $|a - b| = 4k \Rightarrow a - b = \pm 4k$ and $b - c = \pm 4m$; adding gives $a - c = 4(\text{integer})$, so $|a - c|$ is a multiple of $4 \Rightarrow (a, c) \in R$.
   - **Equivalence class $[1]$:** $\{x \in A : |x - 1| \text{ is a multiple of } 4\} = \{1, 5, 9\}$.
3. **(A) $1$**. To be reflexive and symmetric containing $(1, 2)$ and $(1, 3)$, it must contain $\{(1,1), (2,2), (3,3), (1,2), (2,1), (1,3), (3,1)\}$. Notice $(2, 1)$ and $(1, 3)$ are present, so adding $(2, 3)$ (and $(3, 2)$) would make it transitive! Thus only $1$ such relation exists.

</details>
