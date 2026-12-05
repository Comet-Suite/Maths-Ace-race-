# Chapter 13: Probability — Master Learning Sheet

> **NCERT Source:** `lemh207.pdf` (Class 12 Core Maths, Chapter 13) | **Board Weightage:** Unit VI (8 Marks — almost always a 5-mark Bayes' Theorem question!) | **CUET Role:** 3–5 MCQs (15–25 Marks)

---

## 1. 🧠 Concept Breakdown (Plain English)

Class 12 Probability has three super logical ideas — think of them like detective work:

1. **Conditional Probability $P(E \mid F)$ ("Shrink the Universe"):** You want the chance of $E$, **given that $F$ has already happened**. Because $F$ is already guaranteed, forget everything outside $F$! Your new total sample space shrinks down to $F$:
   $$P(E \mid F) = \frac{P(E \cap F)}{P(F)}$$
2. **Independent Events ("No Influence"):** Two events $A$ and $B$ are independent if knowing $A$ happened gives **zero** clue about $B$ (like tossing a coin and rolling a die). Mathematically:
   $$P(A \cap B) = P(A) \cdot P(B)$$
3. **Bayes' Theorem ("Reverse Detective"):** Suppose there are two factories ($E_1, E_2$) making bulbs, and you pick up a **defective bulb ($A$)**. Bayes' Theorem asks backwards: *"Now that we know it is defective, what is the chance it came from Factory 1?"* You simply take **Factory 1's defective path** divided by the **sum of ALL defective paths**!

---

## 2. 🛠️ The Step-by-Step Method (How to Solve)

### Method A: Bayes' Theorem (The Guaranteed 5-Mark Board Recipe)
1. **Define the causes ($E_1, E_2, \dots, E_n$):** These are the initial mutually exclusive choices (e.g., Bag I, Bag II; or Machine A, B, C). Write their prior probabilities $P(E_i)$.
2. **Define the observed event ($A$):** What actually happened at the end (e.g., *"the ball drawn is red"* or *"the bolt is defective"*).
3. **List conditional probabilities $P(A \mid E_i)$:** The chance of observing $A$ *inside* each cause $E_i$.
4. **Apply Bayes' Formula:** Put the **asked branch on top**, and the **sum of all branches on the bottom**:
   $$P(E_i \mid A) = \frac{P(E_i) P(A \mid E_i)}{\sum_{j=1}^{n} P(E_j) P(A \mid E_j)}$$

---

## 3. ✍️ Worked Examples (The "Show Me" Phase)

### Example 1 (Easy) — NCERT Ex 13.1 Q3 & Ex 13.2 Q1
**Question (NCERT Ex 13.1 Q3):** If $P(A) = 0.8$, $P(B) = 0.5$ and $P(B \mid A) = 0.4$, find (i) $P(A \cap B)$, (ii) $P(A \mid B)$, and (iii) $P(A \cup B)$.

**Solution:**
1. **(i) Find $P(A \cap B)$:** Using $P(B \mid A) = \frac{P(A \cap B)}{P(A)}$:
   $$P(A \cap B) = P(A) \cdot P(B \mid A) = 0.8 \times 0.4 = 0.32$$
2. **(ii) Find $P(A \mid B)$:**
   $$P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{0.32}{0.5} = 0.64$$
3. **(iii) Find $P(A \cup B)$:**
   $$P(A \cup B) = P(A) + P(B) - P(A \cap B) = 0.8 + 0.5 - 0.32 = 0.98$$

---

### Example 2 (Medium/Board Level) — NCERT Example 19
**Question:** In a factory which manufactures bolts, machines A, B and C manufacture respectively $25\%$, $35\%$ and $40\%$ of the bolts. Of their outputs, $5, 4$ and $2$ percent are respectively defective bolts. A bolt is drawn at random from the product and is found to be defective. What is the probability that it is manufactured by the machine B?

**Solution (Full Step-Marking Format):**
1. **Define the events:** Let $E$ be the event that the drawn bolt is defective, and let:
   - $B_1$: bolt is manufactured by machine A
   - $B_2$: bolt is manufactured by machine B
   - $B_3$: bolt is manufactured by machine C
2. **Write the probabilities:**
   $$P(B_1) = \frac{25}{100} = 0.25, \quad P(B_2) = \frac{35}{100} = 0.35, \quad P(B_3) = \frac{40}{100} = 0.40$$
   $$P(E \mid B_1) = 0.05, \quad P(E \mid B_2) = 0.04, \quad P(E \mid B_3) = 0.02$$
3. **State Bayes' Theorem:**
   $$P(B_2 \mid E) = \frac{P(B_2) P(E \mid B_2)}{P(B_1) P(E \mid B_1) + P(B_2) P(E \mid B_2) + P(B_3) P(E \mid B_3)}$$
4. **Substitute and simplify:**
   $$P(B_2 \mid E) = \frac{0.35 \times 0.04}{(0.25 \times 0.05) + (0.35 \times 0.04) + (0.40 \times 0.02)}$$
   $$= \frac{0.0140}{0.0125 + 0.0140 + 0.0080} = \frac{0.0140}{0.0345} = \frac{140}{345} = \frac{28}{69}$$

---

### Example 3 (Hard/CUET Level) — NCERT Example 21 & Misc Q2
**Question (NCERT Example 21):** A man is known to speak truth $3$ out of $4$ times. He throws a die and reports that it is a six. Find the probability that it is actually a six.

**Solution:**
1. Let $E$ be the event that the man reports a six, $S_1$ be the event that six actually occurs, and $S_2$ be the event that six does not occur.
2. Write prior and conditional probabilities:
   $$P(S_1) = \frac{1}{6}, \quad P(S_2) = \frac{5}{6}$$
   $$P(E \mid S_1) = P(\text{man speaks truth}) = \frac{3}{4}$$
   $$P(E \mid S_2) = P(\text{man tells a lie}) = 1 - \frac{3}{4} = \frac{1}{4}$$
3. Apply Bayes' Theorem:
   $$P(S_1 \mid E) = \frac{P(S_1) P(E \mid S_1)}{P(S_1) P(E \mid S_1) + P(S_2) P(E \mid S_2)} = \frac{\frac{1}{6} \times \frac{3}{4}}{(\frac{1}{6} \times \frac{3}{4}) + (\frac{5}{6} \times \frac{1}{4})} = \frac{3}{3 + 5} = \frac{3}{8}$$

---

## 4. ⚡ The CUET 60-Second Kill

1. **Shortcut 1 — Cancel Equal Priors in Bayes' MCQs:**
   When choosing equally between 2 bags or 2 coins ($P(E_1) = P(E_2) = \frac{1}{2}$), the $\frac{1}{2}$ cancels out top and bottom! Just divide the conditional probabilities directly:
   $$P(E_1 \mid A) = \frac{P(A \mid E_1)}{P(A \mid E_1) + P(A \mid E_2)}$$
   For Bag I ($4$ red, $4$ black) and Bag II ($2$ red, $6$ black), probability a red ball came from Bag I is $\frac{4/8}{4/8 + 2/8} = \frac{4}{4 + 2} = \frac{2}{3}$ in 5 seconds!
2. **Shortcut 2 — "At Least One" Complement Trick (NCERT Example 14):**
   Whenever a CUET MCQ asks for *"probability that at least one of $A, B, C$ solves the problem"* (with independent probabilities $p_1, p_2, p_3$), NEVER add them! Do:
   $$P(\text{at least one}) = 1 - P(\text{none}) = 1 - (1 - p_1)(1 - p_2)(1 - p_3)$$

---

## 5. 🚨 The Red Zone (Traps to Avoid)

- **Trap #1 (Confusing Independent vs Mutually Exclusive):**
  - **Mutually Exclusive:** $P(A \cap B) = 0$ (cannot happen together).
  - **Independent:** $P(A \cap B) = P(A) \cdot P(B)$ (when $P(A), P(B) > 0$, independent events can NEVER be mutually exclusive!).
- **Trap #2 (Swapping $P(E \mid F)$ and $P(F \mid E)$):** The event written **after** the vertical bar $|$ (the "given" / "known" event) ALWAYS goes in the **denominator**.
- **Trap #3 ("At Least One" vs "Elder Child" in 2-Child Problems — NCERT Misc Q2):** Sample space is $\{BB, BG, GB, GG\}$. Given *"at least one is male"*, denominator has $3$ outcomes ($\{BB, BG, GB\}$), giving $\frac{1}{3}$. Given *"elder child is female"*, denominator has $2$ outcomes ($\{GB, GG\}$), giving $\frac{1}{2}$!
- **Trap #4 (Truth/Lie Second Branch):** When $S_2$ happens (not a six), the man only reports a six if he **lies** ($1 - \frac{3}{4} = \frac{1}{4}$), not $\frac{3}{4}$!

---

## 6. 🎯 Your Turn (Practice)

1. **(Easy — NCERT Ex 13.1 Q5):** If $P(A) = \frac{6}{11}$, $P(B) = \frac{5}{11}$ and $P(A \cup B) = \frac{7}{11}$, find $P(A \cap B)$ and $P(A \mid B)$.
2. **(Board-Level — NCERT Ex 13.3 Q2):** A bag contains $4$ red and $4$ black balls, another bag contains $2$ red and $6$ black balls. One of the two bags is selected at random and a ball is drawn from the bag which is found to be red. Find the probability that the ball is drawn from the first bag.
3. **(CUET MCQ — NCERT Misc Q13):** If $A$ and $B$ are any two events such that $P(A) + P(B) - P(A \text{ and } B) = P(A)$, then:
   (A) $P(B \mid A) = 1$   (B) $P(A \mid B) = 1$   (C) $P(B \mid A) = 0$   (D) $P(A \mid B) = 0$

<details>
<summary><b>Click to Reveal Answers & Explanations</b></summary>

1. $P(A \cap B) = \frac{6}{11} + \frac{5}{11} - \frac{7}{11} = \frac{4}{11}$. Then $P(A \mid B) = \frac{4/11}{5/11} = \frac{4}{5}$.
2. Let $E_1, E_2$ be choosing Bag I and Bag II ($P(E_1) = P(E_2) = \frac{1}{2}$), and $A$ be drawing a red ball ($P(A \mid E_1) = \frac{4}{8} = \frac{1}{2}$, $P(A \mid E_2) = \frac{2}{8} = \frac{1}{4}$). By Bayes' Theorem, $P(E_1 \mid A) = \frac{(1/2)(1/2)}{(1/2)(1/2) + (1/2)(1/4)} = \frac{1/4}{3/8} = \frac{2}{3}$.
3. **(B) $P(A \mid B) = 1$**. The given equation simplifies to $P(B) - P(A \cap B) = 0 \Rightarrow P(A \cap B) = P(B)$, so $P(A \mid B) = \frac{P(A \cap B)}{P(B)} = 1$.

</details>
