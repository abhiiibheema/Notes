LR(0) & SLR(1) Parsing Table Construction, Action/GOTO Matrices & Conflict Resolution

---

1. Conceptual Framework & The Evolution to Table-Driven Parsing

In bottom-up parsing, the parser relies on an automaton to detect handles and make deterministic decisions. While the **LR(0) Item DFA** maps out all reachable states of progress, the compiler executes parsing by querying a precomputed **Parsing Table** at runtime.

```
                 +---------------------------------------------+
                 |       INPUT BUFFER: [ a | b | $ ]           |
                 +---------------------------------------------+
                                       |
                                       v (Lookahead symbol a_i)
        +-------+               +---------------+
        |       | <-----------> |   LR PARSER   | ------> Output (Parse Tree / Error)
        | STACK |               |    PROGRAM    |
        |  [$]  |               +---------------+
        +-------+                       |
                                        v
                        +-------------------------------+
                        |         PARSING TABLE         |
                        |  +-------------------------+  |
                        |  |   ACTION   |    GOTO    |  |
                        |  | (Terminals |   (Non-    |  |
                        |  |    + $)    | Terminals) |  |
                        |  +-------------------------+  |
                        +-------------------------------+
```

The Architecture of an LR Parsing Table

An LR parsing table is divided into two distinct functional sections:

1. **ACTION Table:** Indexed by `[Current State, Terminal Symbol]` (including the end-marker `$`). Controls parser actions:
    - **Shift (**$s_n$**):** Push the lookahead terminal and destination state $n$ onto the stack.
    - **Reduce (**$r_k$**):** Pop the production handle from the stack and reduce to non-terminal $A$.
    - **Accept (****acc****):** Successfully terminate parsing.
    - **Blank / Error:** Unmapped syntax error.
2. **GOTO Table:** Indexed by `[Current State, Non-Terminal Symbol]`. Determines the next state to push onto the stack immediately following a reduction.

---

2. LR(0) Parsing Table Construction

2.1 The LR(0) Philosophy

The designation **LR(0)** signifies:

- **L:** Left-to-right scanning of the input string.
- **R:** Construction of a Rightmost Derivation in reverse.
- **(0):** **Zero tokens of lookahead** are consulted when making a reduction decision.

Because zero lookahead is consulted, when a state in the LR(0) DFA contains a completed item $A \rightarrow \alpha •$, the parser commands a **reduction unconditionally across all terminal columns**.

---

2.2 Formal Construction Rules for an LR(0) Table

Let the set of states of the Canonical LR(0) DFA be $\{I_0, I_1, \dots, I_n\}$, and let the grammar productions be numbered $, 2, \dots, p$.

```
                         LR(0) TABLE FILLING RULES
                                     |
         +---------------------------+---------------------------+
         |                           |                           |
         v                           v                           v
   [Shift Action]              [Accept Action]             [Reduce Action]
If GOTO(I_i, a) = I_j       If I_i contains:            If I_i contains:
(where 'a' is a terminal)   S' -> S •                   A -> alpha • (Rule k)
=> ACTION[i, a] = s_j       => ACTION[i, $] = Accept    => ACTION[i, t] = r_k
                                                        FOR ALL terminals t in (T U {$})!
```

1. **Shift Entries:** If $A \rightarrow \alpha • a \beta \in I_i$ and $\text{GOTO}(I_i, a) = I_j$ where $a \in T$: $$\text{Set } \text{ACTION}[i, a] = s_j \quad (\text{Shift to state } j)$$
2. **GOTO Entries:** If $\text{GOTO}(I_i, A) = I_j$ where $A \in V$: $$\text{Set } \text{GOTO}[i, A] = j$$
3. **Accept Entry:** If the augmented start item $S' \rightarrow S• \in I_i$: $$\text{Set } \text{ACTION}[i, \$] = \text{Accept}$$
4. **Reduce Entries (The LR(0) Defining Rule):** If $A \rightarrow \alpha • \in I_i$, where this production is numbered $k$ (and $A \ne S'$): $$\text{Set } \text{ACTION}[i, t] = r_k \quad \mathbf{\forall \, t \in (T \cup \{\$\})}$$ _(The reduction $r_k$ is copied into every terminal column, including the end-marker `$` column.)_

---

2.3 Comprehensive Walkthrough: Complete LR(0) Table Construction

**Grammar:**

1. $S \rightarrow AB$
2. $A \rightarrow a$
3. $B \rightarrow b$
4. **Step 1: Augmented Grammar & Numbered Rules**
    - (0) $S' \rightarrow S$
    - (1) $S \rightarrow AB$
    - (2) $A \rightarrow a$
    - (3) $B \rightarrow b$
5. **Step 2: Canonical Collection of LR(0) Items (DFA States)**
    - $I_0$**:** $\text{CLOSURE}(\{S' \rightarrow •S\}) = \{ S' \rightarrow •S, \; S \rightarrow •AB, \; A \rightarrow •a \}$
    - $I_1$**:** $\text{GOTO}(I_0, S) = \{ S' \rightarrow S• \}$ $\rightarrow$ **Accept State**
    - $I_2$**:** $\text{GOTO}(I_0, A) = \{ S \rightarrow A•B, \; B \rightarrow •b \}$
    - $I_3$**:** $\text{GOTO}(I_0, a) = \{ A \rightarrow a• \}$ $\rightarrow$ **Reduce item for Rule 2** ($r_2$)
    - $I_4$**:** $\text{GOTO}(I_2, B) = \{ S \rightarrow AB• \}$ $\rightarrow$ **Reduce item for Rule 1** ($r_1$)
    - $I_5$**:** $\text{GOTO}(I_2, b) = \{ B \rightarrow b• \}$ $\rightarrow$ **Reduce item for Rule 3** ($r_3$)
6. **Step 3: Populating the LR(0) Parsing Table**
    - In State 0: on `a` $\rightarrow$ shift to state 3 (`s3`). On `S` $\rightarrow 1$; on `A` $\rightarrow 2$.
    - In State 1: contains $S' \rightarrow S•$ $\rightarrow$ `Accept` under column `$`.
    - In State 2: on `b` $\rightarrow$ shift to state 5 (`s5`). On `B` $\rightarrow 4$.
    - In State 3: contains $A \rightarrow a•$ (Rule 2). Place $r_2$ in **every terminal column** (`a`, `b`, `$`).
    - In State 4: contains $S \rightarrow AB•$ (Rule 1). Place $r_1$ in **every terminal column** (`a`, `b`, `$`).
    - In State 5: contains $B \rightarrow b•$ (Rule 3). Place $r_3$ in **every terminal column** (`a`, `b`, `$`).

```
+-------+--------------------+-------------------+
|       |       ACTION       |       GOTO        |
| STATE +------+------+------+-----+-----+-------+
|       |  a   |  b   |  $   |  S  |  A  |   B   |
+-------+------+------+------+-----+-----+-------+
|  I_0  |  s3  |      |      |  1  |  2  |       |
|  I_1  |      |      | acc  |     |     |       |
|  I_2  |      |  s5  |      |     |     |   4   |
|  I_3  |  r2  |  r2  |  r2  |     |     |       |
|  I_4  |  r1  |  r1  |  r1  |     |     |       |
|  I_5  |  r3  |  r3  |  r3  |     |     |       |
+-------+------+------+------+-----+-----+-------+
```

- **Observation:** Every cell in the table contains at most one action. There are no multiple entries. Therefore, **this grammar is an LR(0) grammar**.

---

3. SLR(1) Parsing: Motivation & Table Construction

3.1 Why LR(0) Fails: The Lack of Lookahead Context

Because LR(0) places reductions across **all** terminals, it frequently places a reduction in a column where the LHS non-terminal can **never legally appear** in any sentential form.

```
LR(0) Weakness:
Suppose State I_k contains A -> alpha •
LR(0) blindly puts 'Reduce A -> alpha' in ALL terminal columns {a, b, c, $}.
If the incoming lookahead is 'c', but 'c' can NEVER follow A in any valid derivation
(i.e., c is NOT in FOLLOW(A)), the parser attempts a reduction that is doomed to fail!
```

---

3.2 The SLR(1) Improvement

**SLR(1)** stands for **Simple LR with 1 token lookahead**.

- **Core Insight:** An SLR(1) parser uses the **exact same canonical collection of LR(0) items (identical DFA states)** as the LR(0) parser.
- **The Critical Difference:** When filling reduction actions for $A \rightarrow \alpha •$, SLR(1) does **NOT** fill all terminal columns. Instead, it places the reduce action $r_k$ **strictly under terminals that belong to** $\text{FOLLOW}(A)$!

```
                    SLR(1) REDUCE ACTION RULE
                                 |
                 State I_i contains: A -> alpha •
                                 |
                                 v
             Place reduce action r_k ONLY in columns:
                      t in FOLLOW(A) (including $)
```

---

3.3 Formal Construction Rules for an SLR(1) Table

Let $\{I_0, I_1, \dots, I_n\}$ be the canonical LR(0) collection of states:

1. **Shift actions (****s_j****):** Exactly identical to LR(0).
2. **GOTO actions (****j****):** Exactly identical to LR(0).
3. **Accept action (****acc****):** If $S' \rightarrow S• \in I_i$, place `Accept` under `$` (since $\text{FOLLOW}(S') = \{\$\}$).
4. **Reduce actions (****r_k****):** If $A \rightarrow \alpha • \in I_i$, where production $A \rightarrow \alpha$ is numbered $k$: $$\text{Set } \text{ACTION}[i, a] = r_k \quad \mathbf{\forall \, a \in \text{FOLLOW}(A)}$$

---

3.4 Table Comparison on the Walkthrough Grammar

Recall our previous grammar: $S \rightarrow AB$, $A \rightarrow a$, $B \rightarrow b$.

- Compute $\text{FOLLOW}$ sets:
    - $\text{FOLLOW}(S) = \{ \$ \}$
    - $\text{FOLLOW}(A) = \text{FIRST}(B) = \{ b \}$
    - $\text{FOLLOW}(B) = \text{FOLLOW}(S) = \{ \$ \}$

Now, let us reconstruct the ACTION table under **SLR(1)** rules:

- State $I_3$ contains $A \rightarrow a•$ (Rule 2). Since $\text{FOLLOW}(A) = \{ b \}$, place $r_2$ **only under** **b**! (Columns `a` and `$` remain empty error cells).
- State $I_4$ contains $S \rightarrow AB•$ (Rule 1). Since $\text{FOLLOW}(S) = \{ \$ \}$, place $r_1$ **only under** **$**!
- State $I_5$ contains $B \rightarrow b•$ (Rule 3). Since $\text{FOLLOW}(B) = \{ \$ \}$, place $r_3$ **only under** **$**!

```
+-------+--------------------+-------------------+
|       |       ACTION       |       GOTO        |
| STATE +------+------+------+-----+-----+-------+
|       |  a   |  b   |  $   |  S  |  A  |   B   |
+-------+------+------+------+-----+-----+-------+
|  I_0  |  s3  |      |      |  1  |  2  |       |
|  I_1  |      |      | acc  |     |     |       |
|  I_2  |      |  s5  |      |     |     |   4   |
|  I_3  |      |  r2  |      |     |     |       |  <-- Notice: r2 is ONLY under 'b'
|  I_4  |      |      |  r1  |     |     |       |  <-- Notice: r1 is ONLY under '$'
|  I_5  |      |      |  r3  |     |     |       |  <-- Notice: r3 is ONLY under '$'
+-------+------+------+------+-----+-----+-------+
```

- **Key Takeaway:** The SLR(1) table has significantly fewer reduce entries than the LR(0) table, freeing up cells and eliminating false conflicts.

---

4. Mathematical Conflict Conditions & Conflict Resolution

4.1 Shift/Reduce (S/R) Conflicts: LR(0) vs. SLR(1)

```
State Configuration:
I_m = { A -> alpha • a beta,
        B -> gamma • }
(where 'a' is a terminal symbol)
```

1. Condition for S/R Conflict in LR(0):

- In LR(0), the shift action on `a` is placed under column `a`.
- The reduce action for $B \rightarrow \gamma •$ is placed under **all** terminal columns, which automatically includes `a`!
- **Conclusion:** Any state containing both a shift item on terminal `a` and any complete reduce item has an **unavoidable Shift/Reduce conflict in LR(0)**.

2. Condition for S/R Conflict in SLR(1):

- In SLR(1), the shift action is placed under `a`.
- The reduce action is placed **only under** $\text{FOLLOW}(B)$.
- **The Conflict Condition:** An S/R conflict occurs in SLR(1) if and only if: $$a \in \text{FOLLOW}(B)$$
- **The Resolution:** If $a \notin \text{FOLLOW}(B)$, the shift action sits in column `a`, while the reduce action sits in entirely different columns. **The conflict is completely resolved in SLR(1)**!

---

4.2 Reduce/Reduce (R/R) Conflicts: LR(0) vs. SLR(1)

```
State Configuration:
I_m = { A -> alpha •,
        B -> beta • }
(where A -> alpha and B -> beta are two distinct production rules)
```

1. Condition for R/R Conflict in LR(0):

- $A \rightarrow \alpha •$ places $r_A$ across all terminal columns.
- $B \rightarrow \beta •$ places $r_B$ across all terminal columns.
- Every terminal column receives both $r_A$ and $r_B$.
- **Conclusion:** Any state containing two complete items has an **unconditional Reduce/Reduce conflict in LR(0)**.

2. Condition for R/R Conflict in SLR(1):

- $A \rightarrow \alpha •$ places $r_A$ only under columns in $\text{FOLLOW}(A)$.
- $B \rightarrow \beta •$ places $r_B$ only under columns in $\text{FOLLOW}(B)$.
- **The Conflict Condition:** An R/R conflict occurs in SLR(1) if and only if: $$\text{FOLLOW}(A) \cap \text{FOLLOW}(B) \ne \emptyset$$
- **The Resolution:** If $\text{FOLLOW}(A) \cap \text{FOLLOW}(B) = \emptyset$, the two reductions are placed in completely disjoint sets of columns. **The conflict is resolved in SLR(1)**!

---

5. Detailed Step-by-Step Problem Walkthroughs

---

Problem 1: Grammar Resolving from LR(0) Conflict to SLR(1) Success

**Grammar:**

1. $S \rightarrow L = R$
2. $S \rightarrow R$
3. $L \rightarrow *R$
4. $L \rightarrow \mathbf{id}$
5. $R \rightarrow L$

**Task:** Determine if this grammar is LR(0) and whether it is SLR(1).

- **Step 1: Compute** $\text{FOLLOW}$ **sets**
    - $\text{FOLLOW}(S) = \{ \$ \}$
    - In $S \rightarrow L = R$, `=` follows $L \implies = \in \text{FOLLOW}(L)$.
    - In $S \rightarrow R \implies \text{FOLLOW}(R) \supseteq \text{FOLLOW}(S) = \{ \$ \}$.
    - In $S \rightarrow L = R \implies \text{FOLLOW}(R) \supseteq \text{FOLLOW}(S) = \{ \$ \}$.
    - In $R \rightarrow L \implies \text{FOLLOW}(L) \supseteq \text{FOLLOW}(R) = \{ \$ \}$.
    - Thus:
        - $\text{FOLLOW}(R) = \{ \$, = \}$ (since $R$ appears where $L$ appears in $L \rightarrow *R$).
        - $\text{FOLLOW}(L) = \{ =, \$ \}$.
- **Step 2: Construct Key State** $I_2$ **from** $I_0$
    - $I_0 = \text{CLOSURE}(\{S' \rightarrow •S\})$
    - Transition on $L$: $\text{GOTO}(I_0, L) \rightarrow I_2$: $$I_2 = \{ S \rightarrow L • = R, \quad R \rightarrow L • \}$$
- **Step 3: Analyze State** $I_2$ **for Conflicts**
    - **Item 1:** $S \rightarrow L • = R$ wants to **Shift** on terminal `=`.
    - **Item 2:** $R \rightarrow L •$ wants to **Reduce** by production $R \rightarrow L$.
    - **LR(0) Check:** State $I_2$ contains both a shift and a reduce action $\implies$ **S/R Conflict exists in LR(0)**. **Conclusion: NOT LR(0)**.
    - **SLR(1) Check:**
        - Shift action is under `=`.
        - Reduce action $R \rightarrow L$ is placed under $\text{FOLLOW}(R)$.
        - Is `=` in $\text{FOLLOW}(R)$?
        - Yes! $\text{FOLLOW}(R) = \{ =, \$ \}$.
        - Therefore, in the SLR(1) table under column `=`, there is **both** $s$ **and** $r$!
        - **Conclusion: NOT SLR(1) either**! _(Note: This classical grammar requires CLR(1) or LALR(1) to resolve, which we cover in Batch 7!_714_)_

---

Problem 2: Epsilon Production Conflict Test

**Grammar:**

1. $S \rightarrow a S b$
2. $S \rightarrow b S a$
3. $S \rightarrow \epsilon$

**Task:** Determine if the grammar is LR(0).

- **Step 1: Construct Augmented State** $I_0$
    - $S' \rightarrow •S$
    - Add $S \rightarrow •a S b$
    - Add $S \rightarrow •b S a$
    - Add $S \rightarrow •$ (from $S \rightarrow \epsilon$) $$I_0 = \{ S' \rightarrow •S, \; S \rightarrow •a S b, \; S \rightarrow •b S a, \; S \rightarrow • \}$$
- **Step 2: Conflict Analysis in** $I_0$
    - Items $S \rightarrow •a S b$ and $S \rightarrow •b S a$ command **Shifts** on terminals `a` and `b`.
    - Item $S \rightarrow •$ is a complete item commanding a **Reduce**.
    - In LR(0), the reduce action is placed across all terminals (`a`, `b`, `$`).
    - This creates **Shift/Reduce conflicts on both** **a** **and** **b** **in State** $I_0$!
- **Conclusion:** The grammar is **NOT LR(0)**.

---

Problem 3: R/R Conflict Diagnosis in SLR(1)

**Grammar:**

1. $S \rightarrow A$
2. $S \rightarrow a$
3. $A \rightarrow a$

**Task:** Test if this grammar is SLR(1).

- **Step 1: Compute** $\text{FOLLOW}$ **sets**
    - $S$ is start symbol $\implies \text{FOLLOW}(S) = \{ \$ \}$.
    - In $S \rightarrow A$, $A$ is rightmost $\implies \text{FOLLOW}(A) = \text{FOLLOW}(S) = \{ \$ \}$.
- **Step 2: DFA Construction and Collision State**
    - $I_0 = \text{CLOSURE}(\{S' \rightarrow •S\}) = \{ S' \rightarrow •S, \; S \rightarrow •A, \; S \rightarrow •a, \; A \rightarrow •a \}$
    - Transition on `a`: $\text{GOTO}(I_0, a) \rightarrow I_3$: $$I_3 = \{ S \rightarrow a•, \quad A \rightarrow a• \}$$
- **Step 3: Analyze** $I_3$ **for SLR(1) R/R Conflict**
    - Item 1: $S \rightarrow a•$ (Rule 2) $\rightarrow$ Reduce placed under $\text{FOLLOW}(S) = \{ \$ \}$.
    - Item 2: $A \rightarrow a•$ (Rule 3) $\rightarrow$ Reduce placed under $\text{FOLLOW}(A) = \{ \$ \}$.
    - Check intersection of lookaheads: $$\text{FOLLOW}(S) \cap \text{FOLLOW}(A) = \{ \$ \} \cap \{ \$ \} = \{ \$ \} \ne \emptyset$$
    - In column `$`, state $I_3$ contains both $r_2$ and $r_3$!
- **Conclusion:** A **Reduce/Reduce (R/R) conflict exists under** **$**. The grammar is **NOT SLR(1)**.

---

Problem 4: SLR(1) Success via Disjoint FOLLOW Sets

**Grammar:**

1. $S \rightarrow A a$
2. $S \rightarrow B b$
3. $A \rightarrow a$
4. $B \rightarrow a$

**Task:** Determine if this grammar is LR(0) and SLR(1).

- **Step 1: Compute** $\text{FOLLOW}$ **sets**
    - In $S \rightarrow A a \implies \text{FOLLOW}(A) = \{ a \}$.
    - In $S \rightarrow B b \implies \text{FOLLOW}(B) = \{ b \}$.
- **Step 2: Construct the Critical Item State**
    - In state $I_0$: $\{ S' \rightarrow •S, \; S \rightarrow •A a, \; S \rightarrow •B b, \; A \rightarrow •a, \; B \rightarrow •a \}$.
    - Transition on terminal `a`: $$I_k = \{ A \rightarrow a•, \quad B \rightarrow a• \}$$
- **Step 3: Conflict Evaluation**
    - **LR(0) Check:** State $I_k$ has two complete items. In LR(0), both $r_3$ and $r_4$ are placed in all columns $\implies$ **R/R Conflict in LR(0)**. **NOT LR(0)**.
    - **SLR(1) Check:**
        - Reduce $A \rightarrow a•$ is placed under $\text{FOLLOW}(A) = \{ a \}$.
        - Reduce $B \rightarrow a•$ is placed under $\text{FOLLOW}(B) = \{ b \}$.
        - Check intersection: $$\text{FOLLOW}(A) \cap \text{FOLLOW}(B) = \{ a \} \cap \{ b \} = \emptyset$$
        - Column `a` receives **only** $r_3$.
        - Column `b` receives **only** $r_4$.
        - **Zero conflicts in the SLR(1) table!**
- **Conclusion:** The grammar is **SLR(1), but NOT LR(0)**.

---

6. Parser Execution Trace Engine

To understand how the parser uses the table during compilation, trace the configuration stack for input string $ab\$$ using our worked grammar from Section 221.

**Grammar & Production Numbers:**

- (1) $S \rightarrow AB$
- (2) $A \rightarrow a$
- (3) $B \rightarrow b$

**Input String:** `a b $`

Step-by-Step Parser Execution Trace :

|Step|Parser Stack|Input Buffer|Action Lookup|Action Taken / State Change|
|---|---|---|---|---|
|**1**|`$ 0`|`a b $`|`ACTION[0, a]`|$s_3$ (Shift `a`, push state 3)|
|**2**|`$ 0 a 3`|`b $`|`ACTION[3, b]`|$r_2$ (Reduce by $A \rightarrow a$)|
|**3**|Pop $ \times 1 = 2$ elements (`a 3`). Exposed state is `0`. Look up `GOTO[0, A] = 2`. Push `A`, push state 2. Stack: **$ 0 A 2**|`b $`|`ACTION[2, b]`|$s_5$ (Shift `b`, push state 5)|
|**4**|`$ 0 A 2 b 5`|`$`|`ACTION[5, $]`|$r_3$ (Reduce by $B \rightarrow b$)|
|**5**|Pop $ \times 1 = 2$ elements (`b 5`). Exposed state is `2`. Look up `GOTO[2, B] = 4`. Push `B`, push state 4. Stack: **$ 0 A 2 B 4**|`$`|`ACTION[4, $]`|$r_1$ (Reduce by $S \rightarrow AB$)|
|**6**|Pop $ \times 2 = 4$ elements (`A 2 B 4`). Exposed state is `0`. Look up `GOTO[0, S] = 1`. Push `S`, push state 1. Stack: **$ 0 S 1**|`$`|`ACTION[1, $]`|**Accept** (Parsing completes successfully)|

- **Execution Statistics:**
    - Total Shifts executed = **2** (`s3`, `s5`).
    - Total Reductions executed = **3** (`r2`, `r3`, `r1`).
    - Acceptance at State 1 on `$`.

---

7. Systematic Comparison: LR(0) vs. SLR(1)

|Dimension|LR(0) Parser|SLR(1) Parser|
|---|---|---|
|**Automaton Basis**|Canonical collection of LR(0) items.|**Identical** canonical collection of LR(0) items.|
|**Number of States**|$N$ states.|**Exactly equal to LR(0)** ($N$ states).|
|**Lookahead during Reduction**|**0 tokens** (None).|**1 token** (examines current input symbol).|
|**Reduce Action Placement**|Placed in **all** terminal columns $T \cup \{\$\}$.|Placed **strictly in columns** $a \in \text{FOLLOW}(A)$.|
|**S/R Conflict Condition**|State has $A \rightarrow \alpha • a \beta$ and $B \rightarrow \gamma •$.|State has $A \rightarrow \alpha • a \beta$, $B \rightarrow \gamma •$ **AND** $a \in \text{FOLLOW}(B)$.|
|**R/R Conflict Condition**|State has $A \rightarrow \alpha •$ and $B \rightarrow \beta •$.|State has $A \rightarrow \alpha •$, $B \rightarrow \beta •$ **AND** $\text{FOLLOW}(A) \cap \text{FOLLOW}(B) \ne \emptyset$.|
|**Relative Parsing Power**|Weakest bottom-up parser.|Strictly more powerful than LR(0) ($\text{LR}(0) \subset \text{SLR}(1)$).|
|**Grammar Inclusion**|**Every LR(0) grammar is SLR(1)**.|Not every SLR(1) grammar is LR(0).|

---

8. Structural Invariants & The Parser Hierarchy

```
                            THE PARSER HIERARCHY
                                      |
     +-----------------------------------------------------------------+
     | Unambiguous CFGs                                                |
     |   +---------------------------------------------------------+   |
     |   | CLR(1) / LR(1)                                          |   |
     |   |   +-------------------------------------------------+   |   |
     |   |   | LALR(1)                                         |   |   |
     |   |   |   +-----------------------------------------+   |   |   |
     |   |   |   | SLR(1)                                  |   |   |   |
     |   |   |   |   +---------------------------------+   |   |   |   |
     |   |   |   |   | LR(0)                           |   |   |   |   |
     |   |   |   |   +---------------------------------+   |   |   |   |
     |   |   |   +-----------------------------------------+   |   |   |
     |   |   +-------------------------------------------------+   |   |
     |   +---------------------------------------------------------+   |
     +-----------------------------------------------------------------+
```

Fundamental Theoretical Assertions:

1. **State Count Invariant:** $$\text{Number of States: } \quad \mathbf{\text{CLR}(1) \ge \text{LALR}(1) = \text{SLR}(1) = \text{LR}(0)}$$
    - SLR(1) and LALR(1) never create more states than LR(0); they share the exact same state count.
2. **Grammar Capability Hierarchy:** $$\mathbf{\text{LR}(0) \subset \text{SLR}(1) \subset \text{LALR}(1) \subset \text{CLR}(1)}$$
3. **Ambiguity Rule:**
    - An ambiguous grammar can **NEVER** be LR(0), SLR(1), LALR(1), or CLR(1).
    - If a grammar is ambiguous, it will produce unresolvable conflicts in all four LR parsing tables.

---

9. Exam Traps & Problem-Solving Shortcuts

```
                              EXAM TRAP ALERT
                                     |
     +-------------------------------+-------------------------------+
     |                               |                               |
     v                               v                               v
[State Count Fallacy]       [The Epsilon LR(0) Trap]      [R/R Shortcut via FOLLOW]
"SLR(1) has more states     Any grammar with an eps-rule  To disprove SLR(1) R/R:
 than LR(0) because of       A -> eps whose parent state   Check if FOLLOW sets of
 lookahead." FALSE! States   has a shift action FAILS      competing reduce items
 are IDENTICAL.              LR(0) automatically!          overlap. If yes => NOT SLR(1).
```

1. **The State Count Trick:**
    - Questions often ask: _"If an LR(0) parser has 14 states for a grammar, how many states will the SLR(1) parser have?"_
    - **Answer: Exactly 14 states.** SLR(1) does not split states; it only filters reduction placements using FOLLOW sets.
2. **Fast-Checking for LR(0) Viability:**
    - If you spot an $\epsilon$-production in a grammar where the head non-terminal is also involved in shifts, that state will have an immediate S/R conflict in LR(0). You can conclude the grammar is **not LR(0)** without drawing the entire DFA.
3. **Quick Test for SLR(1) R/R Conflict:**
    - When two productions $A \rightarrow \alpha$ and $B \rightarrow \beta$ end up with dots at the end in the same state (common when RHS ends in the same suffix), compute $\text{FOLLOW}(A) \cap \text{FOLLOW}(B)$. If this intersection is non-empty, the grammar is **instantly disqualified from being SLR(1)**.
4. **Table Cell Overlap:**
    - In LR(0), every reduction $r_k$ takes up $|T| + 1$ cells in that state's row.
    - In SLR(1), reduction $r_k$ takes up exactly $|\text{FOLLOW}(A)|$ cells.

---

