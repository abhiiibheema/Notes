COMPILER DESIGN COMPLETE STUDY NOTES: BATCH 8

Conflict Diagnosis, Operator Precedence & The Parser Hierarchy

---

1. Universal Conflict Diagnosis Framework

In deterministic parsing, a **conflict** occurs whenever the parser cannot uniquely decide its next move from the current state and incoming lookahead token.

```
                             PARSING CONFLICT TAXONOMY
                                         |
            +----------------------------+----------------------------+
            |                                                         |
            v                                                         v
   Shift/Reduce (S/R) Conflict                               Reduce/Reduce (R/R) Conflict
   - Parser cannot decide whether to                         - Parser cannot decide WHICH
     shift lookahead or reduce handle.                         production rule to reduce.
   - Occurs when shift condition and                         - Occurs when two distinct complete
     reduce condition overlap.                                 items share a lookahead terminal.
```

1.1 Mathematical Conflict Conditions Across Parser Families

|Parser Model|Shift/Reduce (S/R) Condition|Reduce/Reduce (R/R) Condition|Resolution Capability|
|---|---|---|---|
|**LL(1)** _(Top-Down)_|$\text{FIRST}(\alpha) \cap \text{FIRST}(\beta) \ne \emptyset$ across alternate branches.|If $A \rightarrow \epsilon$, $\text{FIRST}(A) \cap \text{FOLLOW}(A) \ne \emptyset$.|Cannot parse left recursion or common prefixes.|
|**LR(0)**|State has $A \rightarrow \alpha • a \beta$ and $B \rightarrow \gamma •$.|State has $A \rightarrow \alpha •$ and $B \rightarrow \beta •$.|**Zero resolution.** Reduction is placed across all terminals.|
|**SLR(1)**|State has $A \rightarrow \alpha • a \beta$, $B \rightarrow \gamma •$ **AND** $a \in \text{FOLLOW}(B)$.|State has $A \rightarrow \alpha •$, $B \rightarrow \beta •$ **AND** $\text{FOLLOW}(A) \cap \text{FOLLOW}(B) \ne \emptyset$.|**Filters reductions** via global $\text{FOLLOW}$ sets.|
|**LALR(1)**|Pre-merging CLR state already had S/R conflict.|Merged state $I_{mn}$ unions lookaheads such that $\text{LA}_m \cap \text{LA}_n \ne \emptyset$.|**State merging never creates S/R conflicts**, but can create R/R conflicts.|
|**CLR(1)**|State has $[A \rightarrow \alpha • a \beta, b]$ and $[B \rightarrow \gamma •, a]$.|State has $[A \rightarrow \alpha •, a]$ and $[B \rightarrow \beta •, a]$.|**Exact lookahead tracking.** Most powerful deterministic parser.|

---

1.2 The Ambiguity Rule for Standard LR/LL Parsers

- An ambiguous grammar produces **two or more distinct parse trees** for at least one string in its language.
- **Universal Invariant:** An ambiguous grammar can **NEVER** be parsed by an LL(1), LR(0), SLR(1), LALR(1), or CLR(1) parser.
- If a grammar is proven ambiguous, every standard table-driven algorithm will yield at least one unresolvable Shift/Reduce or Reduce/Reduce conflict.

```
    +-------------------------------------------------------------------+
    |                   UNAMBIGUOUS GRAMMARS                            |
    |   +-----------------------------------------------------------+   |
    |   | CLR(1)                                                    |   |
    |   |   +---------------------------------------------------+   |   |
    |   |   | LALR(1)                                           |   |   |
    |   |   |   +-------------------------------------------+   |   |   |
    |   |   |   | SLR(1)                                    |   |   |   |
    |   |   |   |   +-----------------------------------+   |   |   |   |
    |   |   |   |   | LR(0)                             |   |   |   |   |
    |   |   |   |   +-----------------------------------+   |   |   |   |
    |   |   |   +-------------------------------------------+   |   |   |
    |   |   +---------------------------------------------------+   |   |
    |   +-----------------------------------------------------------+   |
    +-------------------------------------------------------------------+
                                                      ^
                                                      | (Strict Barrier)
    +-------------------------------------------------+-----------------+
    | AMBIGUOUS GRAMMARS                                                |
    | - Produce fatal conflicts in all LL & LR parsers [8, 11]         |
    | - EXCEPTION: Operator Precedence Parsing can handle them! [12]    |
    +-------------------------------------------------------------------+
```

---

2. Operator Precedence Parsing (OPP)

**Operator Precedence Parsing** is a specialized bottom-up Shift-Reduce parsing method designed specifically for arithmetic and expression processing.

2.1 The Unique Capability of OPP

- **Handles Ambiguous Grammars:** While standard LR and LL parsers strictly reject ambiguous grammars, an Operator Precedence parser **can successfully parse ambiguous grammars** by enforcing operator precedence and associativity rules externally via a precedence relation table.
- It works by identifying a **precedence-based handle** rather than constructing formal canonical derivation sequences.

---

2.2 Formal Definition of an Operator Grammar

A Context-Free Grammar is an **Operator Grammar** if and only if it satisfies two conditions:

1. **Condition 1 (No Epsilon):** The grammar contains **no** $\epsilon$**-productions** ($A \rightarrow \epsilon$ is strictly forbidden).
2. **Condition 2 (No Adjacent Non-Terminals):** The right-hand side of every production rule contains **no two adjacent non-terminals**.

```
                     OPERATOR GRAMMAR VALIDATION RULE
                                    |
          +-------------------------+-------------------------+
          |                                                   |
          v                                                   v
   Condition 1:                                        Condition 2:
   No epsilon productions!                             No adjacent non-terminals!
   A -> eps  ===> INVALID [15]                         S -> A B  ===> INVALID [15, 16]
```

Examples: Operator vs. Non-Operator Grammars

- **Example 1:** $$S \rightarrow AB, \quad A \rightarrow a, \quad B \rightarrow b$$
    - RHS of $S \rightarrow AB$ has two adjacent non-terminals ($AB$).
    - **Result: NOT an Operator Grammar**.
- **Example 2:** $$E \rightarrow E + T \mid T, \quad T \rightarrow T * F \mid F, \quad F \rightarrow a$$
    - Contains no $\epsilon$-productions, and non-terminals are separated by terminals (`+`, `*`).
    - **Result: VALID Operator Grammar**.
- **Example 3:** $$S \rightarrow AaB, \quad A \rightarrow a, \quad B \rightarrow \epsilon$$
    - Contains production $B \rightarrow \epsilon$.
    - **Result: NOT an Operator Grammar**.

---

2.3 Operator Precedence Relations

In Operator Precedence Parsing, relations are defined strictly between **pairs of terminal symbols** (and the end-marker `$`), completely bypassing non-terminal symbols on the stack:

|Relation|Symbol|Mathematical & Operational Meaning|
|---|---|---|
|**Yields Precedence**|$a \lessdot b$|Terminal $a$ has lower precedence than $b$; **Shift** $b$ **onto stack**.|
|**Equal Precedence**|$a \doteq b$|$a$ and $b$ have identical precedence; both form part of the same handle (e.g., `(` and `)`).|
|**Takes Precedence**|$a \gtrdot b$|Terminal $a$ has higher precedence than $b$; **Reduce the handle ending at** $a$.|

- **Important Note:** These relations are **not equivalence relations** and are **not symmetric**. For example, if $+ \lessdot *$, it does not mean $* \gtrdot +$ algebraically in numeric terms; it specifically means in configuration `... + * ...`, the parser must shift `*` because `*` takes priority.

---

2.4 Determining Precedence and Associativity from Grammars

When inspecting an expression grammar, precedence and associativity are directly embedded in tree depth and recursive direction:

```
                                GRAMMAR HIERARCHY RULES
                                           |
            +------------------------------+------------------------------+
            |                                                             |
            v                                                             v
   [Precedence Rule]                                             [Associativity Rule]
   Deeper subtree in parse tree                                  - Left-Recursive (A -> A op B):
   = Lower in the grammar                                          LEFT-ASSOCIATIVE [14, 18]
   = HIGHER OPERATOR PRECEDENCE [10, 14]                         - Right-Recursive (A -> B op A):
                                                                   RIGHT-ASSOCIATIVE [14, 18]
```

Worked Exercise from Class Notes:

**Grammar:** $$A \rightarrow B \oplus A \mid B$$ $$B \rightarrow B \ \& \ C \mid C$$ $$C \rightarrow D \ @ \ C \mid D$$ $$D \rightarrow a$$

- **Precedence Analysis:**
    - $A$ expands to $\oplus$ (top of grammar hierarchy $\rightarrow$ lowest precedence).
    - $B$ expands to $\&$ (middle of grammar hierarchy $\rightarrow$ intermediate precedence).
    - $C$ expands to $@$ (lowest in grammar hierarchy $\rightarrow$ **highest precedence**).
    - Precedence ordering: $@ > \& > \oplus$.
- **Associativity Analysis:**
    - $A \rightarrow B \oplus A$: Non-terminal $A$ is on the right $\rightarrow$ $\oplus$ **is right-associative**.
    - $B \rightarrow B \ \& \ C$: Non-terminal $B$ is on the left $\rightarrow$ $\&$ **is left-associative**.
    - $C \rightarrow D \ @ \ C$: Non-terminal $C$ is on the right $\rightarrow$ $@$ **is right-associative**.
- **Exam Problem Check:** If asked _"Which of the following is false?"_ with options:
    - (a) $@$ has higher precedence than $\oplus$ _(True)_19
    - (b) $@$ is right-associative _(True)_19
    - (c) $\&$ has higher precedence than $\oplus$ _(True)_19
    - (d) $\oplus$ is left-associative _(FALSE)_19
    - **Answer:** Option (d) is false because $\oplus$ is right-associative.

---

3. Step-by-Step Problem Walkthroughs from Source Notes & DPPs

---

Problem 1: Fast Ambiguity Spotting & Instant Parser Elimination

**Grammar:** $$S \rightarrow Aa \mid Sa \mid d$$ $$A \rightarrow Ab \mid Sb \mid d$$

**Question:** Determine whether $G$ is LR(0), SLR(1), LALR(1), or CLR(1).

- **Step 1: Check for Ambiguity**
    - Test string `da`:
        - Derivation 1: $S \Rightarrow Aa \Rightarrow da$.
        - Derivation 2: $S \Rightarrow Sa \Rightarrow da$.
    - Two distinct parse trees exist for `da`.
- **Step 2: Conclusion**
    - Because the grammar is **ambiguous**, it cannot be parsed by any deterministic bottom-up or top-down parser.
    - **Result:** $G$ is **neither LR(0), SLR(1), LALR(1), nor CLR(1)**.

---

Problem 2: Full State Conflict Audit (LALR(1) vs. SLR(1))

**Grammar:** $$S \rightarrow Aa \mid bAc \mid dc \mid bda$$ $$A \rightarrow d$$

**Question:** Is this grammar SLR(1), LALR(1), or CLR(1)?20

- **Step 1: Augmented Grammar & DFA Construction**
    - $S' \rightarrow •S, \; \{\$\}$
    - Item set $I_0$ contains:
        - $S' \rightarrow •S, \; \{\$\}$
        - $S \rightarrow •Aa, \; \{\$\}$
        - $S \rightarrow •bAc, \; \{\$\}$
        - $S \rightarrow •dc, \; \{\$\}$
        - $S \rightarrow •bda, \; \{\$\}$
        - Dot before $A \implies A \rightarrow •d, \; \{a\}$ (since $\text{FIRST}(a\$) = \{a\}$).
- **Step 2: Transition on Terminal** **d** **from** $I_0$
    - Shift dot on `d` creates state $I_5$: $$I_5 = \{ S \rightarrow d • c, \; A \rightarrow d • \}$$
- **Step 3: Conflict Diagnosis in State** $I_5$
    - **SLR(1) Evaluation:**
        - $S \rightarrow d • c$ wants to **Shift** on terminal `c`.
        - $A \rightarrow d •$ wants to **Reduce** on lookaheads in $\text{FOLLOW}(A)$.
        - Let us compute $\text{FOLLOW}(A)$:
            - From $S \rightarrow Aa \implies a \in \text{FOLLOW}(A)$.
            - From $S \rightarrow bAc \implies c \in \text{FOLLOW}(A)$.
            - Thus, $\text{FOLLOW}(A) = \{a, c\}$!
        - In SLR(1), the reduce action is placed under both `a` and `c`.
        - Therefore, in column `c`, state $I_5$ has **both Shift and Reduce**!
        - **Result: Shift/Reduce (S/R) Conflict exists in SLR(1). NOT SLR(1)**.
    - **CLR(1) & LALR(1) Evaluation:**
        - In CLR(1), track the local lookahead of $A \rightarrow •d$ inside state $I_0$:
            - In $I_0$, $A$ is preceded by dot only in $S \rightarrow •Aa, \; \{\$\}$.
            - The lookahead is $\text{FIRST}(a\$) = \{a\}$.
            - Therefore, in state $I_5$, the item is: $$[A \rightarrow d •, \; \{a\}]$$
        - The reduce action is placed **only under** **a**, while the shift action is on `c`.
        - Since $\{c\} \cap \{a\} = \emptyset$, **no conflict exists in CLR(1)**!
        - Across all reachable states, merging identical cores introduces no new conflicts.
- **Final Verdict:** $G$ **is LALR(1) (and CLR(1)), but NOT SLR(1)**.

---

Problem 3: Language Properties & DCFL Truth Values

**Statements from DPP 02:**

- $S_1$**:** _"If a context-free grammar is unambiguous, then the language generated by this grammar must be a DCFL."_21
- $S_2$**:** _"Every CFG corresponding to a DCFL must be unambiguous."_21

**Analysis:**

1. **Evaluating** $S_1$**:**
    - Counterexample: The language of even-length palindromes $L = \{w w^R \mid w \in \{a, b\}^*\}$ is a well-known non-deterministic CFL (cannot be recognized by any DPDA).
    - It is generated by the CFG: $$S \rightarrow a S a \mid b S b \mid \epsilon$$
    - This grammar is **unambiguous**, yet the language is **not a DCFL**.
    - $S_1$ **is FALSE**.
2. **Evaluating** $S_2$**:**
    - The language $a^*$ is a regular language (and every regular language is a DCFL).
    - However, it can be generated by the CFG: $$S \rightarrow S S \mid a \mid \epsilon$$
    - This grammar is **ambiguous**.
    - A DCFL can easily be generated by an ambiguous grammar.
    - $S_2$ **is FALSE**.
3. **Conclusion:** **Both** $S_1$ **and** $S_2$ **are FALSE**.

---

Problem 4: CLR(1) and Ambiguity Invariants

**Statements from DPP 02:**

- $S_1$**:** _"Every CLR(1) grammar is unambiguous."_22
- $S_2$**:** _"Every unambiguous grammar is CLR(1)."_22

**Analysis:**

- If a grammar is CLR(1), its parsing table has no multiply defined entries, guaranteeing a unique parse tree for every valid string $\implies$ $S_1$ **is TRUE**.
- Some unambiguous grammars require $k > 1$ tokens of lookahead (e.g., LR(2)) or are non-deterministic $\implies$ $S_2$ **is FALSE**.
- **Conclusion:** $S_1$ **is TRUE, while** $S_2$ **is FALSE**.

---

4. The Comprehensive Parser Hierarchy

```
                            THE GLOBAL PARSER HIERARCHY
                                         |
     +-------------------------------------------------------------------+
     | All Context-Free Languages (CFL)                                  |
     |   +-----------------------------------------------------------+   |
     |   | Deterministic Context-Free Languages (DCFL)               |   |
     |   |   +---------------------------------------------------+   |   |
     |   |   | CLR(1) / LR(1) Grammars                           |   |   |
     |   |   |   +-------------------------------------------+   |   |   |
     |   |   |   | LALR(1) Grammars (e.g., Yacc, Bison) [8] |   |   |   |
     |   |   |   |   +-----------------------------------+   |   |   |   |
     |   |   |   |   | SLR(1) Grammars                   |   |   |   |   |
     |   |   |   |   |   +---------------------------+   |   |   |   |   |
     |   |   |   |   |   | LR(0) Grammars            |   |   |   |   |   |
     |   |   |   |   |   +---------------------------+   |   |   |   |   |
     |   |   |   +---+-----------------------------------+   |   |   |   |
     |   |   |       |                                       |   |   |   |
     |   |   |       |   +-------------------------------+   |   |   |   |
     |   |   |       +---| LL(1) Grammars (Top-Down)     |   |   |   |   |
     |   |   |           +-------------------------------+   |   |   |   |
     |   |   +---------------------------------------------------+   |   |
     |   +-----------------------------------------------------------+   |
     +-------------------------------------------------------------------+
```

4.1 Relative Power & Strict Subsets

1. **Strict Inclusion Chain:** $$\mathbf{\text{LR}(0) \subset \text{SLR}(1) \subset \text{LALR}(1) \subset \text{CLR}(1)}$$
2. **Top-Down vs. Bottom-Up Placement:**
    - $\text{LL}(1) \subset \text{CLR}(1)$**:** Every grammar that is LL(1) is guaranteed to be CLR(1)/LR(1).
    - **Incomparability:** $\text{LL}(1)$ and $\text{LR}(0)$ (as well as $\text{LL}(1)$ and $\text{SLR}(1)$) are **incomparable**. There are grammars that are LL(1) but not LR(0), and grammars that are LR(0) but not LL(1) (e.g., grammars with left recursion).
    - **LL(1) vs. LALR(1):** Most practical LL(1) grammars are also LALR(1), but strictly, LL(1) is a subset of LR(1).
3. **Canonical LR vs. LL:** Canonical LR is strictly more powerful than any LL parser.

---

5. Grand Comparative Matrix of All Parsing Methods

|Dimension|LL(1)|Operator Precedence (OPP)|LR(0)|SLR(1)|LALR(1)|CLR(1)|
|---|---|---|---|---|---|---|
|**Direction**|Top-Down|Bottom-Up|Bottom-Up|Bottom-Up|Bottom-Up|Bottom-Up|
|**Derivation Traced**|Leftmost|Reverse RMD (approx.)|Reverse RMD|Reverse RMD|Reverse RMD|Reverse RMD|
|**Lookahead**|1 token|1 token relation|0 tokens|1 token|1 token|1 token|
|**Can Parse Ambiguous?**|**NO**|**YES**|**NO**|**NO**|**NO**|**NO**|
|**Handles Left Recursion?**|**NO**|**YES**|**YES**|**YES**|**YES**|**YES**|
|**Handles** $\epsilon$**-rules?**|**YES**|**STRICTLY NO**|Weak (Causes conflicts)|**YES**|**YES**|**YES**|
|**Table Size (States)**|Small (Non-terminals)|Small (|T|$\times$|T|)|
|**Primary Industry Use**|Predictive parsing|Expression parsers|Theoretical foundation|Educational baseline|**Yacc / Bison, C/C++/Java compilers**|Verifiers, reference parsers|

---

6. Exam Traps & Problem-Solving Shortcuts

```
                              EXAM TRAP ALERT
                                     |
     +-------------------------------+-------------------------------+
     |                               |                               |
     v                               v                               v
[Operator Grammar Trap]     [The Ambiguity Shortcut]      [LALR State Calculation]
Adjacent non-terminals or   If grammar is ambiguous,      Never build LR(1) items
an epsilon-rule DISQUALIFY  eliminate LL(1), LR(0),       to count LALR states! Count
a grammar from OPP! [15]    SLR, LALR, and CLR! [8, 11]  LR(0) states directly. [7]
```

1. **Spotting Operator Grammars at a Glance:**
    - If a grammar contains any rule like $A \rightarrow \epsilon$ or $S \rightarrow AB$, it is **instantly not an operator grammar**.
2. **The Ambiguity Shortcut:**
    - If an exam question asks: _"Is grammar_ $G$ _LR(0), SLR(1), or LALR(1)?"_ always check for ambiguity first. If you find two parse trees for a short string (e.g., `da`, `abab`, `n+n*n`), you can immediately mark **"None of the above"** without drawing a single DFA state.
3. **State Count Invariance:**
    - Number of states in LR(0) = Number of states in SLR(1) = Number of states in LALR(1).
4. **Error Detection Delay in LALR(1):**
    - LALR(1) parsers may perform additional reductions on erroneous input compared to CLR(1), but will **never shift an erroneous token**.
