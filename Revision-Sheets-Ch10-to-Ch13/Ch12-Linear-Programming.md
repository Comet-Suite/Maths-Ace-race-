# Chapter 12: Linear Programming — Master Learning Sheet

> **NCERT Source:** `lemh206.pdf` (Class 12 Core Maths, Chapter 12 — Only 12 pages and 1 exercise!) | **Board Weightage:** Unit V (5 Guaranteed Marks!) | **CUET Role:** 2–3 MCQs (10–15 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Imagine you own a small bakery making **Cakes ($x$)** and **Cookies ($y$)**. Each Cake gives ₹250 profit, and each Cookie gives ₹75 profit, so your total profit is $Z = 250x + 75y$ (called the **Objective Function**).

However, you have limited flour and oven time (e.g., $x + 2y \le 8$ and $3x + 2y \le 12$), and you cannot bake negative cakes ($x \ge 0, y \ge 0$). When you draw all these limits on a graph, they trap an overlapping shaded area called the **Feasible Region**.

Here is the magic shortcut of Linear Programming (**Corner Point Theorem**): you do **not** have to test all million points inside the shaded region! The maximum (or minimum) profit ALWAYS sits at one of the **sharp corners (vertices)** of that shaded region!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

1. **Convert inequalities to equations & find 2 points per line:** Replace $\le$ or $\ge$ with $=$. Put $x = 0$ to find $y$, and put $y = 0$ to find $x$.
2. **Draw lines and test $(0, 0)$ to shade:** Plug $(0, 0)$ into the original inequality.
   - If **true** ($0 \le 8$), shade **towards** $(0, 0)$.
   - If **false** ($0 \ge 6$), shade **away** from $(0, 0)$.
   - If the line passes *through* $(0, 0)$ (like $x - 2y \ge 0$), test $(1, 0)$ instead!
3. **Identify all Corner Points:** Read the boundary corners and solve the two intersecting lines simultaneously for any middle intersection corner.
4. **Evaluate $Z = ax + by$ in a Corner Point Table:** Plug every corner $(x, y)$ into $Z$.
5. **Bounded vs Unbounded Check:**
   - If **bounded** (closed polygon), the largest value in the table is the Maximum, and the smallest is the Minimum.
   - If **unbounded** (open to infinity), draw the dotted line $ax + by < m$ (for minimum $m$) or $ax + by > M$ (for maximum $M$). If that half-plane has **no common point** with the feasible region, $m$ (or $M$) IS the answer; otherwise, **no optimal value exists**!

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Exercise 12.1, Q1
**Question:** Maximise $Z = 3x + 4y$ subject to the constraints: $x + y \le 4$, $x \ge 0$, $y \ge 0$.

**Solution:**
1. Convert $x + y \le 4$ to the line $x + y = 4$:
   - When $x = 0$, $y = 4 \Rightarrow (0, 4)$.
   - When $y = 0$, $x = 4 \Rightarrow (4, 0)$.
2. Test $(0, 0)$ in $x + y \le 4$: $0 + 0 = 0 \le 4$ (True), so shade towards the origin. Since $x \ge 0, y \ge 0$, the feasible region is the bounded triangle $OAB$ with vertices $O(0, 0)$, $A(4, 0)$, and $B(0, 4)$.
3. Evaluate $Z = 3x + 4y$ at each corner point:
   - At $O(0, 0)$: $Z = 3(0) + 4(0) = 0$
   - At $A(4, 0)$: $Z = 3(4) + 4(0) = 12$
   - At $B(0, 4)$: $Z = 3(0) + 4(4) = 16$
4. Therefore, the maximum value of $Z$ is **$16$** at the point **$(0, 4)$**.

---

### Example 2 (Medium/Board Level) — NCERT Example 3
**Question:** Minimise and Maximise $Z = 3x + 9y$ subject to the constraints: $x + 3y \le 60$, $x + y \ge 10$, $x \le y$, $x \ge 0, y \ge 0$.

**Solution (Full Step-Marking Format):**
1. Find two points for each boundary line:
   - Line 1 ($x + 3y = 60$): $(0, 20)$ and $(60, 0)$. Testing $(0, 0)$: $0 \le 60$ (True $\Rightarrow$ shade towards origin).
   - Line 2 ($x + y = 10$): $(0, 10)$ and $(10, 0)$. Testing $(0, 0)$: $0 \ge 10$ (False $\Rightarrow$ shade away from origin).
   - Line 3 ($x = y$): passes through $(0, 0)$ and $(10, 10)$. Testing $(10, 0)$ in $x \le y$: $10 \le 0$ (False $\Rightarrow$ shade towards $y$-axis).
2. Find the corner points of the bounded quadrilateral $ABCD$:
   - $A(0, 10)$ (intersection of $x = 0$ and $x + y = 10$).
   - $B$: Solve $x = y$ and $x + y = 10 \Rightarrow 2x = 10 \Rightarrow x = 5, y = 5 \Rightarrow B(5, 5)$.
   - $C$: Solve $x = y$ and $x + 3y = 60 \Rightarrow 4x = 60 \Rightarrow x = 15, y = 15 \Rightarrow C(15, 15)$.
   - $D(0, 20)$ (intersection of $x = 0$ and $x + 3y = 60$).
3. Corner Point Table for $Z = 3x + 9y$:
   - At $A(0, 10)$: $Z = 0 + 90 = 90$
   - At $B(5, 5)$: $Z = 15 + 45 = 60$ (Minimum)
   - At $C(15, 15)$: $Z = 45 + 135 = 180$ (Maximum)
   - At $D(0, 20)$: $Z = 0 + 180 = 180$ (Maximum)
4. **Conclusion:** Minimum value of $Z$ is **$60$** at $(5, 5)$. Maximum value of $Z$ is **$180$**, occurring at two corner points $C(15, 15)$ and $D(0, 20)$, so **every point on the line segment joining $(15, 15)$ and $(0, 20)$ gives the maximum value $180$**.

---

### Example 3 (Hard/CUET Level) — NCERT Example 4 (Unbounded Region Trap)
**Question:** Determine graphically the minimum value of the objective function $Z = -50x + 20y$ subject to the constraints: $2x - y \ge -5$, $3x + y \ge 3$, $2x - 3y \le 12$, $x \ge 0, y \ge 0$.

**Solution:**
1. Sketch the lines $2x - y = -5$, $3x + y = 3$, and $2x - 3y = 12$ in the first quadrant. The feasible region is **unbounded**, with corner points $(0, 5)$, $(0, 3)$, $(1, 0)$, and $(6, 0)$.
2. Evaluate $Z = -50x + 20y$ at the corners:
   - At $(0, 5)$: $Z = 100$
   - At $(0, 3)$: $Z = 60$
   - At $(1, 0)$: $Z = -50$
   - At $(6, 0)$: $Z = -300$
3. Here the smallest table value is $-300$, **but the region is unbounded**! Test the open half-plane:
   $$-50x + 20y < -300 \quad \text{i.e., } -5x + 2y < -30$$
4. Plot $-5x + 2y = -30$ (dotted line through $(6, 0)$ and $(0, -15)$). Points like $(10, 0)$ satisfy all constraints AND $-5(10) + 0 = -50 < -30$, meaning the open half-plane shares common points with the feasible region!
5. Therefore, $Z = -50x + 20y$ has **no minimum value** subject to the given constraints.

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Direct Corner Plug-In (No Drawing Needed!):**
   In 80% of CUET LPP questions, the corner points (or graph) are already given! Never waste time redrawing — plug each corner $(x, y)$ directly into $Z = ax + by$ and pick the max/min in 10 seconds.
2. **Shortcut 2 — Constraint Elimination Filter:**
   If CUET gives inequalities and asks *"Which point maximizes $Z$?"* or *"Which point lies in the feasible region?"*, test the 4 option points directly against the inequalities! Any point violating even one constraint (like $x \ge 0$ or $x + 2y \le 8$) is immediately eliminated. And watch out for contradictory pairs like $x - y \le -1$ and $-x + y \le 0$ (NCERT Ex 12.1 Q10), which mean **no feasible region**!

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Skipping the Dotted-Line Check on Unbounded Regions):** Even if the minimum value from your table turns out to be correct, CBSE deducts **1 full mark** if you do not write and check $ax + by < m$ (or $> M$) when the feasible region is unbounded!
- **Trap #2 (Testing $(0, 0)$ on a Line Through the Origin):** For $x \le y$ or $2x - y \le 0$, $(0, 0)$ sits right ON the line, so it tells you nothing! Always test $(1, 0)$ or $(0, 1)$.
- **Trap #3 (Forgetting $x \ge 0, y \ge 0$):** Shading below the $x$-axis or left of the $y$-axis breaks the non-negative constraints and gives fake corners.
- **Trap #4 (Missing the Multiple-Optimal Statement):** When two corners tie for the maximum/minimum (NCERT Example 3 & Ex 12.1 Q6), always state that **every point on the line segment joining those two corners** gives the optimal value.

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 12.1 Q2):** Minimise $Z = -3x + 4y$ subject to $x + 2y \le 8$, $3x + 2y \le 12$, $x \ge 0, y \ge 0$.
2. **(Board-Level — NCERT Ex 12.1 Q7):** Minimise and Maximise $Z = 5x + 10y$ subject to $x + 2y \le 120$, $x + y \ge 60$, $x - 2y \ge 0$, $x, y \ge 0$.
3. **(CUET MCQ — NCERT Theorem Concept):** The corner points of the feasible region determined by a system of linear inequalities are $(0, 10), (5, 5), (15, 15), (0, 20)$. Let $Z = px + qy$, where $p, q > 0$. Condition on $p$ and $q$ so that the maximum of $Z$ occurs at both $(15, 15)$ and $(0, 20)$ is:
   (A) $p = q$   (B) $p = 2q$   (C) $q = 2p$   (D) $q = 3p$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. Bounded region with corner points $(0, 0), (4, 0), (2, 3), (0, 4)$. Values of $Z = -3x + 4y$: $0$, $-12$, $6$, $16$. Minimum $Z = -12$ at $(4, 0)$.
2. Bounded region with corner points $(60, 0), (120, 0), (60, 30), (40, 20)$. Values of $Z = 5x + 10y$: at $(60, 0) \to 300$; at $(120, 0) \to 600$; at $(60, 30) \to 600$; at $(40, 20) \to 400$. Thus Minimum $Z = 300$ at $(60, 0)$, and Maximum $Z = 600$ at all points on the line segment joining $(120, 0)$ and $(60, 30)$.
3. **(D) $q = 3p$**. Setting $Z(15, 15) = Z(0, 20)$ gives $15p + 15q = 20q \Rightarrow 15p = 5q \Rightarrow q = 3p$.

</details>
