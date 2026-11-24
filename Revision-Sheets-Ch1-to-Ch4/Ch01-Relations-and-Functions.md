# 📘 Chapter 1: Relations & Functions — Confidence Revision Sheet

> **NCERT Book File:** `lemh101.pdf`  
> **Board Weightage:** Part of **Unit I (8 Marks total with Ch 2)** — expect 1 long/short proof (3 or 5 marks) + 1–2 MCQs!  
> **CUET Weightage:** Usually **2–3 MCQs (10–15 marks)** — mostly counting formulas & checking one-one/onto!  
> **Amol's Anxiety Fix:** You don't need to "invent" proofs here. Every Board proof in Chapter 1 follows a **fixed 3-sentence English template**. Memorize the template, plug in the relation/function, and collect full marks!

---

## 🧠 1. Plain-English Core Concepts (Zero Jargon!)

### Part A: Types of Relations (on a set `A`)
Think of a relation `R` as a rule connecting people in a room `A`:

1. **Empty Relation (`R = ∅`):** Nobody is connected to anyone.  
   *(e.g., "a is the sister of b" in a boys' school — NCERT Example 1)*
2. **Universal Relation (`R = A × A`):** Everyone is connected to everyone.
3. **The Big 3 for Equivalence Relations:**
   - **Reflexive ("The Mirror Rule"):** Every single person `a` in `A` MUST relate to *themselves* — `(a, a) ∈ R` for **ALL** `a ∈ A`.  
     *Trap:* Even if ONE element `a` misses `(a, a)`, it is **NOT** reflexive!
   - **Symmetric ("The Two-Way Street"):** *Whenever* `a` points to `b`, `b` MUST point back to `a`.  
     *Check:* If `(a, b) ∈ R` ⇒ `(b, a) ∈ R`. *(Note: If there is no `(a, b)` with `a ≠ b` at all, e.g., `{(1,1), (2,2)}`, it's still symmetric!)*
   - **Transitive ("Friend of a Friend"):** *Whenever* `(a, b) ∈ R` AND `(b, c) ∈ R`, we MUST have `(a, c) ∈ R`.  
     *Life-Saver Rule:* Transitive only breaks if you find a **chain `(a, b)` and `(b, c)`** where **`(a, c)` is missing**. If no such chain exists at all, it **IS** transitive!
4. **Equivalence Relation:** A relation that passes **ALL THREE** (Reflexive + Symmetric + Transitive).
5. **Equivalence Class `[a]`:** The "friend group" of `a` — the set of all elements related to `a`.  
   *(e.g., for "a - b is divisible by 2" on integers, `[0]` = all even integers, `[1]` = all odd integers!)*

---

### Part B: Types of Functions (`f : A → B`)
Think of `A` as **Students** and `B` as **Seats/Chairs**. Every student in `A` MUST sit on exactly 1 chair in `B`.

1. **One-One (Injective) — "No Sharing Chairs":**  
   Every student sits on a **different** chair. Two different inputs `x₁ ≠ x₂` can NEVER give the same output `f(x₁) = f(x₂)`.
   - *Fails when:* You find two inputs giving the same output! Example: `f(x) = x²` on `R` fails because `f(1) = 1` and `f(-1) = 1`!
2. **Onto (Surjective) — "No Empty Chairs":**  
   Every single chair in **Co-domain `B`** has at least one student sitting on it (`Range = Co-domain`).
   - *Fails when:* Some element in `B` is left out! Example: `f(x) = 2x` from `N → N` is NOT onto because `3 ∈ N` has no `x ∈ N` with `2x = 3` (NCERT Example 8).
3. **Bijective:** Both **One-One AND Onto**. *(Every student gets 1 unique chair, and no chair is empty!)*
4. **Composition (`gof` and `fog`) & Invertible Function** *(NCERT Sec 1.4)*:
   - `gof(x) = g(f(x))` — apply **`f` first**, then **`g`** (read right-to-left!).
   - Usually **`gof ≠ fog`**.
   - A function `f` is **invertible** if and only if `f` is **Bijective (One-One + Onto)**.

---

## 🎯 2. "If You See THIS → Do THIS" Trigger Table

| What the Question Says | Your Immediate First Move |
| :--- | :--- |
| **"Show that R is an equivalence relation"** | Run the **3-Step Template**: (1) Check `(a, a) ∈ R`, (2) Assume `(a, b) ∈ R`, flip to `(b, a)`, (3) Assume `(a, b), (b, c) ∈ R`, combine to `(a, c)`. |
| **"Show that R is NOT reflexive / symmetric / transitive"** | Don't write algebra! Just give **ONE concrete number example** (counterexample). *(e.g., `1 < 1` is false, so `<` is not reflexive!)* |
| **"Find equivalence class `[1]` or `[0]`"** | Put `b = 1` (or `0`) in the relation rule and list all `a ∈ A` that satisfy it. |
| **"Check if `f : R → R` is One-One"** | Start with: *"Let `f(x₁) = f(x₂)`"* and try to reach `x₁ = x₂`. If `x²`, `|x|`, or `sin x` appears, immediately test `x₁ = 1, x₂ = -1`! |
| **"Check if `f : R → R` is Onto"** | Put `y = f(x)`, solve for `x` in terms of `y`, then plug that `x` back into `f(x)` to show `f(x) = y`. |
| **"Find number of equivalence / one-one / onto functions on `{1, 2, 3}`"** | Use the **CUET Counting Shortcuts** below (or list small sets manually!). |

---

## 📝 3. Board Step-Marking Blueprints (Copy-Paste Templates!)

### Blueprint A: Equivalence Relation Proof (e.g., `R = {(a, b) : 2 divides (a - b)}` on `Z`)
Write these exact 4 blocks cleanly:
1. **Reflexive:** For any `a ∈ Z`, `a - a = 0`, which is divisible by 2. Hence `(a, a) ∈ R` ∀ `a ∈ Z`. So **R is reflexive.** *(1 mark)*
2. **Symmetric:** Let `(a, b) ∈ R`. Then `a - b` is divisible by 2 ⇒ `b - a = -(a - b)` is also divisible by 2. Hence `(b, a) ∈ R`. So **R is symmetric.** *(1 mark)*
3. **Transitive:** Let `(a, b) ∈ R` and `(b, c) ∈ R`. Then `a - b = 2k` and `b - c = 2m`. Adding them: `a - c = 2(k + m)`, which is divisible by 2. Hence `(a, c) ∈ R`. So **R is transitive.** *(1.5 marks)*
4. **Conclusion:** Since R is reflexive, symmetric, and transitive, **R is an equivalence relation.** *(0.5 mark)*

### Blueprint B: Proving `f : R - {3} → R - {1}`, `f(x) = (x - 2)/(x - 3)` is Bijective *(NCERT Ex 1.2 Q10 — Super Famous!)*
1. **One-One:** Let `f(x₁) = f(x₂)` ⇒ `(x₁ - 2)/(x₁ - 3) = (x₂ - 2)/(x₂ - 3)`. Cross-multiply:  
   `x₁x₂ - 3x₁ - 2x₂ + 6 = x₁x₂ - 2x₁ - 3x₂ + 6` ⇒ `-x₁ = -x₂` ⇒ `x₁ = x₂`. Hence **one-one**.
2. **Onto:** Let `y ∈ R - {1}` and `y = (x - 2)/(x - 3)`. Solving for `x`:  
   `y(x - 3) = x - 2` ⇒ `x(y - 1) = 3y - 2` ⇒ `x = (3y - 2)/(y - 1)`.  
   Since `y ≠ 1`, `x` exists, and `x ≠ 3` (if `x = 3`, `3y - 2 = 3y - 3` ⇒ `-2 = -3`, impossible!).  
   Also `f(x) = y`. Hence **onto**. Therefore **bijective**.

---

## ⚡ 4. CUET 20-Second Shortcut Corner

1. **Number of Equivalence Relations on small sets (Bell Numbers — memorize these 4!):**
   - `n = 1` element ⇒ **`1`**
   - `n = 2` elements ⇒ **`2`**
   - `n = 3` elements ⇒ **`5`**
   - `n = 4` elements ⇒ **`15`**
2. **Equivalence relations on `A = {1, 2, 3}` containing `(1, 2)`:** Always **`2`**! *(NCERT Example 24 & Misc Q7!)*  
   - One is minimal: `{(1,1),(2,2),(3,3),(1,2),(2,1)}`
   - One is universal: `A × A`
3. **One-One / Onto / Bijective Counting:**
   - `f : {1, 2, 3} → {1, 2, 3}` one-one functions = `3! = 6` *(NCERT Ex 22)*.
   - Total onto functions from `{1, 2, ..., n}` to itself = **`n!`** *(NCERT Misc Q4)*.
   - **Domain changes everything!** Always check if the arrow says **`N → N`**, **`Z → Z`**, or **`R → R`** before ticking an MCQ!
     - `f(x) = x²` on `N → N` **IS** one-one, on `Z → Z` is **NOT** one-one!
4. **Horizontal Line Test (CUET Visual Trick):** Draw a rough graph of `f(x)`. If ANY horizontal line cuts the graph **twice**, it is **NOT one-one** (`x²`, `|x|`, `cos x`).

---

## ⚠️ 5. Top 4 Mistake Traps to Avoid

1. **Forgetting to check the Domain/Co-domain (`N`, `Z`, `R`):** `f(x) = 2x` is onto on `R → R`, NOT onto on `N → N`!
2. **Writing "because `(a,b) ∈ R`..." without checking if it's false:** For `a ≤ b²` on `R`, `a = 1/2` fails reflexive (`1/2 ≤ 1/4` is false!). Always test **fractions (`1/2`)** and **negatives (`-1`)** when checking `a ≤ b²` or `a ≤ b³`! *(NCERT Ex 1.1 Q2, Q4, Q5)*
3. **Confusing `A = {1, 2, 3}` small-relation counting questions:** Check carefully whether the question asks for *"reflexive + transitive, not symmetric"* (Ex 23 → answer `3`) vs *"reflexive + symmetric, not transitive"* (Misc Q6 → answer `1`) vs *"equivalence"* (Misc Q7 → answer `2`).
4. **In Onto proof, forgetting to verify `x` is actually in Domain `A`:** e.g., when `A = R - {3}`, state why `x ≠ 3`!

---

## ✅ 6. Targeted Must-Do NCERT Checklist (`lemh101.pdf`)

Do ONLY these **12 handpicked questions** first — they cover 95% of Board & CUET patterns:
- **Ex 1.1:** Q1(i, iv), Q2, Q5, Q8, Q9, Q12
- **Ex 1.2:** Q2(i, ii), Q4, Q7(i, ii), Q9, Q10
- **Misc Ex:** Q1, Q6, Q7 *(plus Examples 18, 21, 22, 24)*

---

## 💪 7. 5-Question Confidence Check (Test Yourself!)

1. Let `A = {1, 2, 3}` and `R = {(1, 1), (2, 2), (3, 3), (1, 2)}`. Is `R` Reflexive? Symmetric? Transitive?
2. Find the number of all one-one functions from `A = {1, 2, 3, 4}` to itself.
3. Check if `f : N → N` defined by `f(x) = x²` is one-one and onto.
4. Let `f : R → R` be `f(x) = 3 - 4x`. Is it bijective?
5. How many equivalence relations on `{1, 2, 3}` contain `(1, 2)`?

<details>
<summary><b>🔓 Click to Check Answers</b></summary>

1. **Reflexive:** Yes (`(1,1),(2,2),(3,3)` all present). **Symmetric:** No (`(1,2) ∈ R` but `(2,1) ∉ R`). **Transitive:** Yes (no broken chain `(a,b), (b,c)` exists!).
2. **`4! = 24`**.
3. **One-One:** Yes (since `x₁, x₂ ∈ N` are positive, `x₁² = x₂² ⇒ x₁ = x₂`). **Onto:** No (`2 ∈ N` has no `x ∈ N` with `x² = 2`).
4. **Yes, bijective** (`3 - 4x₁ = 3 - 4x₂ ⇒ x₁ = x₂`; and for any `y ∈ R`, `x = (3 - y)/4 ∈ R`).
5. **`2`** (`{(1,1),(2,2),(3,3),(1,2),(2,1)}` and the universal relation `A × A`).

</details>
