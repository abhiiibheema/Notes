Canonical LR (CLR(1)) & Lookahead LR (LALR(1)) Parsers

---

1. The Need for CLR(1) and Exact Lookahead Propagation

In **SLR(1)** parsing, reductions are guided by the global $\text{FOLLOW}$ set of the LHS non-terminal: $$\text{If } A \rightarrow \alpha • \in I_i, \quad \text{place reduce } r_k \text{ under all } a \in \text{FOLLOW}(A)$$

The Fundamental Flaw of SLR(1)

- $\text{FOLLOW}(A)$ **is a global context:** It aggregates every terminal that can follow $A$ across **any** derivation tree anywhere in the entire grammar.
- **A specific parser state is a local context:** When the parser is in a specific state after shifting a particular prefix, only a **subset** of $\text{FOLLOW}(A)$ can validly appear as the next input terminal.
- By using the global $\text{FOLLOW}$ set, SLR(1) frequently places reduce actions in lookahead columns where the production can never actually be reduced in that specific state. This produces **false Shift/Reduce or Reduce/Reduce conflicts**.

```
                           THE CONTEXT PRECISION GAP
                                       |
          +----------------------------+----------------------------+
          |                                                         |
          v                                                         v
   SLR(1) Approach:                                          CLR(1) Approach:
   Uses GLOBAL FOLLOW(A)                                     Uses LOCAL Lookahead
   - Too broad; includes terminals                           - Carries exact context
     from unrelated derivations.                               with each item.
   - Induces spurious conflicts.                             - Eliminates false conflicts.
```

To resolve this limitation, **Canonical LR (CLR(1))** attaches a **second-component lookahead** directly to each item, tracking valid followers dynamically as the parser moves through states.

---

2. LR(1) Items & Augmented Grammar

2.1 Formal Definition of an LR(1) Item

An **LR(1) item** is an ordered pair: $$[A \rightarrow \alpha • \beta, \; a]$$ where:

1. $A \rightarrow \alpha \beta$ is a production rule in the grammar.
2. The dot `•` marks the current progress on the RHS.
3. $a$ is the **lookahead terminal** or the end-marker $\$$ (i.e., $a \in T \cup \{\$\}$).

```
                       ANATOMY OF AN LR(1) ITEM
                                  |
                [ A -> alpha • beta ,  a ]
                  |---------------|    |
                      LR(0) Core       Lookahead Component
                     (Syntactic        (Terminal that must
                      Progress)         follow A)
```

Meaning of the Lookahead Component:

- For an item $[A \rightarrow \alpha • \beta, \; a]$ with $\beta \ne \epsilon$, the lookahead $a$ has **no direct effect** while the parser is still shifting symbols across $\beta$.
- For a **complete item** $[A \rightarrow \alpha •, \; a]$, the lookahead $a$ acts as an exact gatekeeper: the parser is permitted to reduce $\alpha$ to $A$ **if and only if the current incoming terminal in the input buffer is exactly** $a$!

---

2.2 The Augmented Grammar

As in all LR parsing algorithms, the grammar is augmented with a fresh start symbol $S'$ and the production: $$S' \rightarrow S$$ The initial item in state $I_0$ is always initialized with the end-marker $\$$ as its lookahead: $$[S' \rightarrow •S, \; \$]$$

---

3. LR(1) Algorithmic Machinery: `CLOSURE()` and `GOTO()`

3.1 The LR(1) `CLOSURE()` Algorithm

When the dot precedes a non-terminal, new productions must be brought into the state, and their lookaheads must be computed using the **FIRST** function:

```
                     LR(1) CLOSURE PROPAGATION RULE
                                    |
                    Item in set: [ A -> alpha • B beta ,  a ]
                                                |
                           (Dot precedes Non-Terminal B)
                                                |
                                                v
             Add items: [ B -> • gamma ,  b ]  FOR ALL B -> gamma
                               where b in FIRST(beta a)
```

Step-by-Step Execution:

1. **Base Rule:** Every item in $I$ is in $\text{CLOSURE}(I)$.
2. **Expansion Rule:** If $[A \rightarrow \alpha • B \beta, \; a] \in \text{CLOSURE}(I)$, where $B \in V$:
    - For every production $B \rightarrow \gamma$ in the grammar:
    - Compute $\text{FIRST}(\beta a)$.
    - For every terminal $b \in \text{FIRST}(\beta a)$, add $[B \rightarrow •\gamma, \; b]$ to $\text{CLOSURE}(I)$.
3. Repeat until no new items can be added.

Mathematical Lookahead Formula:

$$b \in \text{FIRST}(\beta a)$$

- **Case 1 (**$\beta \ne \epsilon$ **and** $\beta \not\Rightarrow^* \epsilon$**):** $\text{FIRST}(\beta a) = \text{FIRST}(\beta)$. The lookahead $a$ is shielded by $\beta$ and does not pass down.
- **Case 2 (**$\beta = \epsilon$**):** $\text{FIRST}(\beta a) = \text{FIRST}(a) = \{ a \}$. The parent lookahead $a$ is directly inherited by $B$.
- **Case 3 (**$\beta \Rightarrow^* \epsilon$**):** $\text{FIRST}(\beta a) = (\text{FIRST}(\beta) \setminus \{\epsilon\}) \cup \{ a \}$.

---

3.2 The LR(1) `GOTO()` Algorithm

For an item set $I$ and a grammar symbol $X \in (V \cup T)$: $$\text{GOTO}(I, X) = \text{CLOSURE}(\{ [A \rightarrow \alpha X • \beta, \; a] \mid [A \rightarrow \alpha • X \beta, \; a] \in I \})$$

- **CRITICAL INVARIANT:** Shifting the dot across a symbol $X$ **preserves the lookahead verbatim**. Lookaheads change **only** during `CLOSURE()` expansions, never during `GOTO()` shifts!

---

4. Canonical LR (CLR(1)) Table Construction

4.1 Parsing Table Construction Rules

Let $\mathcal{C} = \{I_0, I_1, \dots, I_n\}$ be the canonical collection of LR(1) item sets:

```
                        CLR(1) TABLE FILLING RULES
                                     |
         +---------------------------+---------------------------+
         |                           |                           |
         v                           v                           v
   [Shift Action]              [Accept Action]             [Reduce Action]
If GOTO(I_i, a) = I_j       If I_i contains:            If I_i contains:
(where 'a' is a terminal)   [ S' -> S • ,  $ ]          [ A -> alpha • ,  a ] (Rule k)
=> ACTION[i, a] = s_j       => ACTION[i, $] = Accept    => ACTION[i, a] = r_k
                                                        ONLY under lookahead column 'a'!
```

1. **Shift Actions:** If $[A \rightarrow \alpha • a \beta, \; b] \in I_i$ and $\text{GOTO}(I_i, a) = I_j$ for terminal $a \in T$: $$\text{Set } \text{ACTION}[i, a] = s_j$$
2. **GOTO Actions:** If $\text{GOTO}(I_i, A) = I_j$ for non-terminal $A \in V$: $$\text{Set } \text{GOTO}[i, A] = j$$
3. **Accept Action:** If $[S' \rightarrow S•, \; \$] \in I_i$: $$\text{Set } \text{ACTION}[i, \$] = \text{Accept}$$
4. **Reduce Actions (The CLR(1) Defining Rule):** If $[A \rightarrow \alpha •, \; a] \in I_i$, where $A \rightarrow \alpha$ is production $k$ (and $A \ne S'$): $$\text{Set } \text{ACTION}[i, a] = r_k$$ _(The reduce action_ $r_k$ _is placed_ **strictly and exclusively** _under the specific terminal column matching lookahead_ $a$_)._

---

4.2 Comprehensive Walkthrough: Complete CLR(1) DFA & Table Construction

**Grammar:**

1. $S \rightarrow C C$
2. $C \rightarrow c C$
3. $C \rightarrow d$
4. **Step 1: Augmented Grammar**
    - (0) $S' \rightarrow S$
    - (1) $S \rightarrow C C$
    - (2) $C \rightarrow c C$
    - (3) $C \rightarrow d$
5. **Step 2: Construct State** $I_0$
    - Start with $[S' \rightarrow •S, \; \$]$.
    - Dot before $S \implies$ Add $S \rightarrow •C C$ with lookahead $\text{FIRST}(\epsilon \$) = \{\$\}$.
        - $[S \rightarrow •C C, \; \$]$
    - Dot before $C \implies$ Add $C$-productions with lookahead $\text{FIRST}(C \$)$.
        - Since $\text{FIRST}(C) = \{c, d\}$, the lookahead is $\{c, d\}$.
        - $[C \rightarrow •c C, \; c/d]$
        - $[C \rightarrow •d, \; c/d]$
    - $I_0 = \{ [S' \rightarrow •S, \$], \; [S \rightarrow •C C, \$], \; [C \rightarrow •c C, c/d], \; [C \rightarrow •d, c/d] \}$.
6. **Step 3: State Transitions from** $I_0$
    - $\text{GOTO}(I_0, S) \rightarrow I_1$**:**
        - $I_1 = \{ [S' \rightarrow S•, \; \$] \}$ $\rightarrow$ **Accept State**
    - $\text{GOTO}(I_0, C) \rightarrow I_2$**:**
        - Shift dot on $C$: $[S \rightarrow C • C, \; \$]$.
        - Dot before $C \implies$ Add $C \rightarrow •c C$ and $C \rightarrow •d$ with lookahead $\text{FIRST}(\epsilon \$) = \{\$\}$.
        - $I_2 = \{ [S \rightarrow C • C, \; \$], \; [C \rightarrow •c C, \; \$], \; [C \rightarrow •d, \; \$] \}$.
    - $\text{GOTO}(I_0, c) \rightarrow I_3$**:**
        - Shift dot on `c`: $[C \rightarrow c • C, \; c/d]$.
        - Dot before $C \implies$ Add $C \rightarrow •c C$ and $C \rightarrow •d$ with lookahead $\text{FIRST}(\epsilon (c/d)) = \{c, d\}$.
        - $I_3 = \{ [C \rightarrow c • C, \; c/d], \; [C \rightarrow •c C, \; c/d], \; [C \rightarrow •d, \; c/d] \}$.
    - $\text{GOTO}(I_0, d) \rightarrow I_4$**:**
        - Shift dot on `d`:
        - $I_4 = \{ [C \rightarrow d •, \; c/d] \}$ $\rightarrow$ **Reduce by Rule 3 under columns** **c** **and** **d**.
7. **Step 4: Transitions from** $I_2$
    - $\text{GOTO}(I_2, C) \rightarrow I_5$**:**
        - $I_5 = \{ [S \rightarrow C C •, \; \$] \}$ $\rightarrow$ **Reduce by Rule 1 under column** **$**.
    - $\text{GOTO}(I_2, c) \rightarrow I_6$**:**
        - Shift dot on `c`: $[C \rightarrow c • C, \; \$]$.
        - Expands with lookahead $\text{FIRST}(\epsilon \$) = \{\$\}$:
        - $I_6 = \{ [C \rightarrow c • C, \; \$], \; [C \rightarrow •c C, \; \$], \; [C \rightarrow •d, \; \$] \}$.
    - $\text{GOTO}(I_2, d) \rightarrow I_7$**:**
        - $I_7 = \{ [C \rightarrow d •, \; \$] \}$ $\rightarrow$ **Reduce by Rule 3 under column** **$**.
8. **Step 5: Transitions from** $I_3$ **and** $I_6$
    - From $I_3$:
        - $\text{GOTO}(I_3, C) \rightarrow I_8 = \{ [C \rightarrow c C •, \; c/d] \}$ $\rightarrow$ **Reduce by Rule 2 under** **c, d**.
        - $\text{GOTO}(I_3, c) \rightarrow I_3$ (self-loop).
        - $\text{GOTO}(I_3, d) \rightarrow I_4$.
    - From $I_6$:
        - $\text{GOTO}(I_6, C) \rightarrow I_9 = \{ [C \rightarrow c C •, \; \$] \}$ $\rightarrow$ **Reduce by Rule 2 under** **$**.
        - $\text{GOTO}(I_6, c) \rightarrow I_6$ (self-loop).
        - $\text{GOTO}(I_6, d) \rightarrow I_7$.

```
                            CANONICAL LR(1) DFA (10 STATES)

                                 +-------------------------+
                                 |           I1            |
                                 |     [S' -> S •, $]      | (Accept)
                                 +-------------------------+
                                              ^
                                            S |
                                              |
     +-------------------------+    C    +-------------------------+    C    +-------------------------+
     |           I0            | ------> |           I2            | ------> |           I5            |
     | [S' -> • S,   $]        |         | [S -> C • C,  $]        |         | [S -> C C •,  $]        | (r1 on $)
     | [S  -> • C C, $]        |         | [C -> • c C,  $]        |         +-------------------------+
     | [C  -> • c C, c/d]      |         | [C -> • d,    $]        |
     | [C  -> • d,   c/d]      |         +-------------------------+
     +-------------------------+           |                     |
            |            |               c |                   d |
          c |          d |                 v                     v
            v            v       +-------------------+ +-------------------+
     +-------------+ +---------+ |        I6         | |        I7         |
     |     I3      | |   I4    | | [C -> c • C, $]   | | [C -> d •, $]     | (r3 on $)
     | [C->c•C,c/d]| | [C->d•, | | [C -> • c C, $]   | +-------------------+
     | [C->•cC,c/d]| |   c/d]  | | [C -> • d,   $]   |           ^
     | [C->•d, c/d]| +---------+ +-------------------+           | d
     +-------------+  (r3 on c,d)   |        |             c     |
        |   ^     \               C |      c +-------------------+
      C |   | c    \ d              v        (self-loop)
        v   +-------+           +-------------------+
     +-------------+            |        I9         |
     |     I8      |            | [C -> c C •, $]   | (r2 on $)
     | [C->cC•,c/d]| (r2 on c,d)+-------------------+
     +-------------+
```

The CLR(1) Parsing Table:

```
+-------+-------------------------+--------------+
|       |         ACTION          |     GOTO     |
| STATE +---------+---------+-----+----+----+----+
|       |    c    |    d    |  $  | S  | C  |    |
+-------+---------+---------+-----+----+----+----+
|  I_0  |   s3    |   s4    |     | 1  | 2  |    |
|  I_1  |         |         | acc |    |    |    |
|  I_2  |   s6    |   s7    |     |    | 5  |    |
|  I_3  |   s3    |   s4    |     |    | 8  |    |
|  I_4  |   r3    |   r3    |     |    |    |    |
|  I_5  |         |         | r1  |    |    |    |
|  I_6  |   s6    |   s7    |     |    | 9  |    |
|  I_7  |         |         | r3  |    |    |    |
|  I_8  |   r2    |   r2    |     |    |    |    |
|  I_9  |         |         | r2  |    |    |    |
+-------+---------+---------+-----+----+----+----+
```

- **Result:** Every entry is completely deterministic. **The grammar is CLR(1)**.
- **State Count:** **10 States**.

---

5. Lookahead LR (LALR(1)) Parsers: State Merging & Table Compression

5.1 Motivation: Conquering the CLR(1) State Explosion

While CLR(1) provides maximum parsing power, its table size is often impractically large for real-world programming languages (thousands of states).

**Key Observation in the CLR(1) DFA above:** Notice the striking structural identity between state pairs:

- $I_3$ and $I_6$ have the exact same core items: `C -> c • C`, `C -> • c C`, `C -> • d`. They differ **only in lookaheads** (`c/d` vs. `$`).
- $I_4$ and $I_7$ have the exact same core item: `C -> d •`. They differ **only in lookaheads** (`c/d` vs. `$`).
- $I_8$ and $I_9$ have the exact same core item: `C -> c C •`. They differ **only in lookaheads** (`c/d` vs. `$`).

**The LALR(1) Solution:** Merge all states in the CLR(1) collection that share the **exact same LR(0) core**, combining their lookaheads via set union.

---

5.2 The State Merging Transformation

For our grammar $S \rightarrow C C, \; C \rightarrow c C \mid d$:

1. **Merge** $I_3$ **and** $I_6$ **into** $I_{36}$**:** $$I_{36} = \{ [C \rightarrow c • C, \; c/d/\$], \; [C \rightarrow •c C, \; c/d/\$], \; [C \rightarrow •d, \; c/d/\$] \}$$
2. **Merge** $I_4$ **and** $I_7$ **into** $I_{47}$**:** $$I_{47} = \{ [C \rightarrow d •, \; c/d/\$] \}$$
3. **Merge** $I_8$ **and** $I_9$ **into** $I_{89}$**:** $$I_{89} = \{ [C \rightarrow c C •, \; c/d/\$] \}$$
4. States $I_0, I_1, I_2, I_5$ have unique cores and remain unmerged.

```
       CLR(1) States (10)                          LALR(1) States (6)
      +------------------+                        +------------------+
      |  I0, I1, I2, I5  | ---------------------> |  I0, I1, I2, I5  | (Unchanged)
      +------------------+                        +------------------+
      |     I3 & I6      | ---------------------> |       I36        | (Lookaheads unioned)
      |     I4 & I7      | ---------------------> |       I47        | (Lookaheads unioned)
      |     I8 & I9      | ---------------------> |       I89        | (Lookaheads unioned)
      +------------------+                        +------------------+
```

- **LALR(1) State Count:** Reduced from 10 states to **6 states**!
- **Crucial Rule:** The number of states in an LALR(1) parser is **always exactly equal to the number of states in an LR(0) or SLR(1) parser**!

---

5.3 The LALR(1) Parsing Table:

```
+-------+-------------------------+--------------+
|       |         ACTION          |     GOTO     |
| STATE +---------+---------+-----+----+----+----+
|       |    c    |    d    |  $  | S  | C  |    |
+-------+---------+---------+-----+----+----+----+
|  I_0  |   s36   |   s47   |     | 1  | 2  |    |
|  I_1  |         |         | acc |    |    |    |
|  I_2  |   s36   |   s47   |     |    | 5  |    |
|  I_36 |   s36   |   s47   |     |    | 89 |    |
|  I_47 |   r3    |   r3    | r3  |    |    |    |
|  I_5  |         |         | r1  |    |    |    |
|  I_89 |   r2    |   r2    | r2  |    |    |    |
+-------+---------+---------+-----+----+----+----+
```

- **Result:** No multiple entries. **The grammar is LALR(1)**.

---

6. Conflict Dynamics During LALR(1) State Merging

Merging states with identical cores modifies the lookahead sets. What happens to conflicts?

```
                     CONFLICT INVARIANCE DURING STATE MERGING
                                        |
         +------------------------------+------------------------------+
         |                                                             |
         v                                                             v
   Shift/Reduce (S/R) Conflicts                                  Reduce/Reduce (R/R) Conflicts
   CANNOT BE CREATED!                                            CAN BE CREATED!
   (Merging never introduces new S/R conflicts)                  (Merging can introduce new R/R conflicts)
```

6.1 Theorem 1: Merging States CANNOT Create Shift/Reduce Conflicts

- **Formal Proof / Reasoning:**
    - Suppose merging created an S/R conflict on terminal `a`.
    - That would require the merged state to contain a shift item $[A \rightarrow \alpha • a \beta, \; b]$ and a reduce item $[B \rightarrow \gamma •, \; a]$.
    - Because states are merged **only when they share the exact same core**, the core item $A \rightarrow \alpha • a \beta$ must have already existed in both states before merging.
    - If the reduce item $[B \rightarrow \gamma •, \; a]$ existed in one of those states with lookahead `a`, then that state **already contained both the shift on** **a** **and the reduce on** **a** **before merging**!
    - Thus, the S/R conflict already existed in the CLR(1) parser.
- **Conclusion:** If a grammar is CLR(1), state merging **can never introduce a Shift/Reduce conflict in LALR(1)**.

---

6.2 Theorem 2: Merging States CAN Create Reduce/Reduce Conflicts

- **Reasoning & Mechanism:**
    - Suppose two different CLR(1) states $I_m$ and $I_n$ have identical cores:
        - $I_m = \{ [A \rightarrow \alpha •, \; a], \; [B \rightarrow \beta •, \; b] \}$
        - $I_n = \{ [A \rightarrow \alpha •, \; c], \; [B \rightarrow \beta •, \; d] \}$
    - In CLR(1), $I_m$ has reductions on $\{a\}$ and $\{b\}$ (no conflict if $a \ne b$). $I_n$ has reductions on $\{c\}$ and $\{d\}$ (no conflict if $c \ne d$).
    - Now, merge $I_m$ and $I_n$ into $I_{mn}$: $$I_{mn} = \{ [A \rightarrow \alpha •, \; a/c], \; [B \rightarrow \beta •, \; b/d] \}$$
    - If the unioned lookaheads overlap (i.e., $\{a, c\} \cap \{b, d\} \ne \emptyset$, for example if $a = d$ or $b = c$), then **both reductions are commanded under the same lookahead column**!
- **Conclusion:** Merging identical cores can create **new Reduce/Reduce conflicts**. A grammar may be CLR(1) but fail to be LALR(1)!

---

7. Step-by-Step Problem Walkthroughs: Classic Exam Questions

---

Problem 1: The Canonical Grammar Resolving SLR(1) via CLR(1) & LALR(1)

**Grammar:**

1. $S \rightarrow L = R$
2. $S \rightarrow R$
3. $L \rightarrow * R$
4. $L \rightarrow \mathbf{id}$
5. $R \rightarrow L$

**Question:** Is this grammar SLR(1), CLR(1), and LALR(1)?

- **SLR(1) Review:**
    - In State $I_2$, we had $S \rightarrow L • = R$ (shift `=`) and $R \rightarrow L •$ (reduce by $R \rightarrow L$).
    - In SLR(1), $\text{FOLLOW}(R) = \{=, \$\}$, placing $r$ under `=`, causing an **S/R conflict** under `=`. **Not SLR(1)**!
- **CLR(1) Derivation:**
    - In CLR(1), compute the exact lookahead for $[R \rightarrow L •, \; ?]$ in $I_2$:
    - In $I_0$: $[S' \rightarrow •S, \; \$]$.
    - Expansion yields $[S \rightarrow •R, \; \$]$.
    - $R$-production expansions inherit the lookahead: $[R \rightarrow •L, \; \$]$.
    - When shifting on $L$ to enter state $I_2$: $$I_2 = \{ [S \rightarrow L • = R, \; \$], \quad [R \rightarrow L •, \; \$] \}$$
    - **Lookahead check:**
        - Shift action is on terminal `=`.
        - Reduce action $R \rightarrow L •$ has lookahead **strictly** $\{\$\}$!
        - Under column `=`, there is **only Shift**.
        - Under column `$`, there is **only Reduce**.
    - **Zero conflict! The grammar is CLR(1)**.
- **LALR(1) Verification:**
    - When states with identical cores are merged, the core of $I_2$ is unique across the DFA. No other state has core $\{S \rightarrow L • = R, \; R \rightarrow L •\}$.
    - Across all merged states, no R/R conflicts emerge.
    - **The grammar is LALR(1)**!
- **Final Verdict:** **CLR(1) and LALR(1), but NOT SLR(1)**.

---

Problem 2: Classic Grammar CLR(1) but NOT LALR(1)

**Grammar:**

1. $S \rightarrow a A d \mid b B d \mid a B e \mid b A e$
2. $A \rightarrow c$
3. $B \rightarrow c$

**Question:** Prove this grammar is CLR(1) but NOT LALR(1).

- **Step 1: CLR(1) Item Generation**
    - From $I_0$, transition on `a` leads to state containing:
        - $[S \rightarrow a • A d, \; \$]$
        - $[S \rightarrow a • B e, \; \$]$
        - Expanding on `c` gives state $I_x$: $$I_x = \{ [A \rightarrow c •, \; d], \quad [B \rightarrow c •, \; e] \}$$
        - In $I_x$, $A \rightarrow c$ reduces on `d`; $B \rightarrow c$ reduces on `e`. Since $\{d\} \cap \{e\} = \emptyset$, **no conflict** in CLR(1)!
    - Transition on `b` leads to state containing:
        - $[S \rightarrow b • B d, \; \$]$
        - $[S \rightarrow b • A e, \; \$]$
        - Expanding on `c` gives state $I_y$: $$I_y = \{ [B \rightarrow c •, \; d], \quad [A \rightarrow c •, \; e] \}$$
        - In $I_y$, $B \rightarrow c$ reduces on `d`; $A \rightarrow c$ reduces on `e`. Since $\{d\} \cap \{e\} = \emptyset$, **no conflict** in CLR(1)!
    - **Result:** Grammar is **CLR(1)**.
- **Step 2: LALR(1) Merging Collision**
    - Notice that $I_x$ and $I_y$ have the **exact same LR(0) core**: $$\text{Core: } \{ A \rightarrow c •, \quad B \rightarrow c • \}$$
    - LALR(1) merges $I_x$ and $I_y$ into $I_{xy}$: $$I_{xy} = \{ [A \rightarrow c •, \; d/e], \quad [B \rightarrow c •, \; d/e] \}$$
    - In the merged state $I_{xy}$:
        - On terminal `d`: commands reduce by $A \rightarrow c$ **AND** reduce by $B \rightarrow c$!
        - On terminal `e`: commands reduce by $A \rightarrow c$ **AND** reduce by $B \rightarrow c$!
    - **Result:** **Two unresolvable Reduce/Reduce (R/R) conflicts**!
- **Final Verdict:** **CLR(1), but NOT LALR(1)**.

---

Problem 3: Practice Problem on Parser Inclusions (DPP Pattern)

**Statements:**

1. Canonical LR is more powerful than LL parser.
2. Every SLR(1) grammar is also an LALR(1) grammar.
3. Every LL(1) grammar is also a CLR(1) grammar. **Question:** How many of the above statements are incorrect?
4. **Analysis:**
    - Statement 1: "Canonical LR is more powerful than LL parser." **True.** CLR(1) accepts a strictly larger family of deterministic context-free grammars than LL(1).
    - Statement 2: "Every SLR(1) grammar is also an LALR(1) grammar." **True.** Since $\text{SLR}(1) \subset \text{LALR}(1)$, any grammar parsed by SLR(1) is parsed without conflicts by LALR(1).
    - Statement 3: "Every LL(1) grammar is also a CLR(1) grammar." **True.** Every LL(1) grammar is guaranteed to be an LR(1)/CLR(1) grammar.
5. **Conclusion:** The number of incorrect statements is **0**.

---

8. Systematic Comparison: LR(0), SLR(1), LALR(1), CLR(1)

|Feature|LR(0)|SLR(1)|LALR(1)|CLR(1)|
|---|---|---|---|---|
|**Item Form**|$A \rightarrow \alpha • \beta$|$A \rightarrow \alpha • \beta$|$[A \rightarrow \alpha • \beta, a]$ (Merged)|$[A \rightarrow \alpha • \beta, a]$ (Individual)|
|**Lookahead during Reduction**|0 tokens (None)|1 token ($\text{FOLLOW}$)|1 token (Merged Lookahead)|1 token (Exact Lookahead)|
|**Reduce Action Placement**|All terminal columns|Columns in $\text{FOLLOW}(A)$|Strictly under lookahead $a$|Strictly under lookahead $a$|
|**Number of States**|$N$|$N$|$N$ **(Same as LR(0))**1|$M \ge N$ **(Larger)**1|
|**S/R Conflict Resolution**|None|Moderate (via FOLLOW)|High (Identical to CLR)|Maximum|
|**R/R Conflict Resolution**|None|Weak|Moderate|Maximum|
|**Power Hierarchy**|Weakest|Intermediate|Very High (Used in Yacc/Bison)|Most Powerful Unambiguous Parser|

---

9. Exam Traps, Theoretical Theorems & Revision Checklist

```
                           CRITICAL EXAM TRAPS
                                    |
     +------------------------------+------------------------------+
     |                              |                              |
     v                              v                              v
[State Count Invariant]     [Merging Conflict Rule]       [Error Detection Delay]
|LALR(1)| = |SLR(1)| =      Merging can cause R/R         LALR(1) may execute extra
|LR(0)| ALWAYS!             conflicts, but NEVER          reductions on error, but
CLR(1) >= LALR(1)           S/R conflicts!                NEVER shifts an invalid token!
```

1. **State Count Equality:** $$\mathbf{|\text{States}_{\text{CLR}}| \ge |\text{States}_{\text{LALR}}| = |\text{States}_{\text{SLR}}| = |\text{States}_{\text{LR(0)}}|}$$ If an exam asks for the number of states in an LALR(1) parser, you **do not need to build LR(1) items**. Simply build the LR(0) DFA and count its states!
2. **Conflict Rule on Merging:**
    - Merging states **NEVER produces a Shift/Reduce (S/R) conflict**.
    - Merging states **CAN produce a Reduce/Reduce (R/R) conflict**.
3. **Syntactic Error Detection Delay:**
    - Compared to CLR(1), an LALR(1) parser may perform a few **extra reduction moves** on an invalid input string before flagging an error.
    - However, it will **never shift an invalid terminal token onto the stack**.
4. **DCFL and Ambiguity Truths:**
    - Every CLR(1) grammar is unambiguous.
    - Not every unambiguous grammar is CLR(1).
    - An unambiguous grammar does **not** necessarily generate a DCFL (e.g., $L = \{w w^R\}$ is non-deterministic CFL, yet has an unambiguous grammar).