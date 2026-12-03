Shift-Reduce Mechanics & LR(0) Item DFA Construction

---

1. The Bottom-Up Parsing Paradigm

1.1 Core Intuition & Direction

In top-down parsing (such as LL(1)), the parser starts at the grammar's start symbol $S$ and attempts to predict which production rule to expand downward to derive the input tokens.

By contrast, a **Bottom-Up Parser** constructs the parse tree beginning directly at the leaves (the terminal tokens of the input string) and works progressively upward toward the root (the start symbol $S$).

```
                     TOP-DOWN PARSING                    BOTTOM-UP PARSING
                 Root (Start Symbol S)                  Root (Start Symbol S)
                          |                                      ^
                          | (Expands non-terminals)              | (Reduces substrings)
                          v                                      |
                     Leaf Tokens                            Leaf Tokens
                 Traces: Leftmost Derivation          Traces: Reverse of Rightmost
                                                              Derivation (RMD)
```

1.2 Mathematical Derivation Basis

- A bottom-up parser operates by executing a **Rightmost Derivation in Reverse Order**.
- At each step, a valid substring of terminals or non-terminals that matches the right-hand side (RHS) of a production rule is replaced by the non-terminal on the left-hand side (LHS) of that rule. This replacement operation is termed a **reduction**.
- The goal of bottom-up parsing is to reduce the entire input string $w$ all the way to the start symbol $S$.

---

2. Handles and Handle Pruning

2.1 Informal and Formal Definitions of a Handle

- **Informal Definition:** A **handle** of a right-sentential form is a substring that matches the right-hand side of a production rule, and whose reduction to that rule's non-terminal represents **one step along the reverse of a rightmost derivation**.
- **Critical Distinction:** Not every substring that matches the right-hand side of a production rule is a handle. It is only a handle if reducing it leads correctly to the start symbol without causing a dead end or syntax error.

```
Formal Definition:
If S =>*alpha A w => alpha beta w (via a rightmost derivation where A -> beta is applied),
then production rule A -> beta at the position following alpha is a HANDLE of alpha beta w.
Note: The string w to the right of the handle contains ONLY terminal symbols.
```

```
Sentential Form: [ alpha ] [ beta ] [   w   ]
                           |------|
                            HANDLE (Matches A -> beta)
                           |------------------------
                           To the right: Terminals only!
```

---

2.2 Handle Pruning

The process of discovering a handle in a right-sentential form and replacing it with the corresponding non-terminal is known as **Handle Pruning**.

- A bottom-up parser performs parsing by repeatedly using **handle detection** until only the start symbol remains.

---

2.3 Worked Problems: Counting and Detecting Handles

Problem 1: Handle Counting in Multi-Level Derivations

**Grammar:**

1. $S \rightarrow xxW$
2. $S \rightarrow y$
3. $W \rightarrow Sz$

**Input String:** $xxxxyzz$ **Task:** Determine the exact sequence and total number of handles detected by a bottom-up parser.

- **Step-by-Step Reverse Trace (Bottom-to-Top):**
    1. Sentential form: $xxxx\mathbf{y}zz$
        - Handle: $\mathbf{y}$ matching $S \rightarrow y$.
        - Reduce $\rightarrow$ $xxxx\mathbf{Sz}z$.
    2. Sentential form: $xxxx\mathbf{Sz}z$
        - Handle: $\mathbf{Sz}$ matching $W \rightarrow Sz$.
        - Reduce $\rightarrow$ $xx\mathbf{xxW}z$.
    3. Sentential form: $xx\mathbf{xxW}z$
        - Handle: $\mathbf{xxW}$ matching $S \rightarrow xxW$.
        - Reduce $\rightarrow$ $xx\mathbf{Sz}$.
    4. Sentential form: $xx\mathbf{Sz}$
        - Handle: $\mathbf{Sz}$ matching $W \rightarrow Sz$.
        - Reduce $\rightarrow$ $\mathbf{xxW}$.
    5. Sentential form: $\mathbf{xxW}$
        - Handle: $\mathbf{xxW}$ matching $S \rightarrow xxW$.
        - Reduce $\rightarrow$ $S$ (Start Symbol).
- **Total Handles Detected:** **5 Handles**.

---

Problem 2: Deep Chained Grammar Handle Detection

**Grammar:**

1. $S \rightarrow AS \mid AB$
2. $A \rightarrow a$
3. $B \rightarrow dB \mid bC$
4. $C \rightarrow c$

**Input String:** $aaadbc$ **Task:** Determine the total number of handles detected during bottom-up parsing.

- **Step-by-Step Reduction Sequence:**
    1. $\mathbf{a}aadbc \implies$ Handle: $a$ (Reduce by $A \rightarrow a$) $\rightarrow$ $Aaadbc$
    2. $A\mathbf{a}adbc \implies$ Handle: $a$ (Reduce by $A \rightarrow a$) $\rightarrow$ $AAadbc$
    3. $AA\mathbf{a}dbc \implies$ Handle: $a$ (Reduce by $A \rightarrow a$) $\rightarrow$ $AAAbc$
    4. $AAAd\mathbf{c} \implies$ Wait, trace string: $AAAd\mathbf{c}$ or $AAAb\mathbf{c}$? Terminal substring is $c$. Handle: $c$ (Reduce by $C \rightarrow c$) $\rightarrow$ $AAAbC$
    5. $AAA\mathbf{bC} \implies$ Handle: $bC$ (Reduce by $B \rightarrow bC$) $\rightarrow$ $AAA\mathbf{B}$
    6. If $d$ was present: $AAA\mathbf{dB} \implies$ Handle: $dB$ (Reduce by $B \rightarrow dB$) $\rightarrow$ $AA\mathbf{AB}$
    7. $AA\mathbf{AB} \implies$ Handle: $AB$ (Reduce by $S \rightarrow AB$) $\rightarrow$ $A\mathbf{AS}$
    8. $A\mathbf{AS} \implies$ Handle: $AS$ (Reduce by $S \rightarrow AS$) $\rightarrow$ $\mathbf{AS}$
    9. $\mathbf{AS} \implies$ Handle: $AS$ (Reduce by $S \rightarrow AS$) $\rightarrow$ $S$
    - **Total Handles Detected:** **9 Handles**.

---

3. Architecture of a Shift-Reduce Parser

A Shift-Reduce parser is the practical stack-based implementation of bottom-up parsing. An LR parser is the generalized, table-driven form of a Shift-Reduce parser.

```
                 +---------------------------------------------+
                 |       INPUT BUFFER: [ a | b | $ ]           |
                 +---------------------------------------------+
                                       |
                                       v (Lookahead / Read)
        +-------+               +---------------+
        |       | <-----------> |  SHIFT-REDUCE | ------> Output (Parse Tree / Error)
        | STACK |               |    PARSER     |
        |  [$]  |               +---------------+
        +-------+
```

3.1 Primary Data Structures

1. **Input Buffer:** Stores the input token string terminated by the end-marker symbol `$`.
2. **Parser Stack:** Stores shifted grammar symbols and parser states, initialized with `$` at the bottom.

3.2 The Four Fundamental Parser Actions

At each step, the parser determines its next move based on the current stack top and the incoming lookahead token:

|Action|Stack Operation|Input Buffer Operation|Condition / Meaning|
|---|---|---|---|
|**SHIFT**|Push the next input terminal onto the stack.|Advance input pointer by one token.|Substring on stack is not yet a complete handle; more context is needed.|
|**REDUCE**|Pop $k$ symbols (the handle RHS) and push the LHS non-terminal $A$.|Input pointer does not move.|A valid handle $\beta$ matching $A \rightarrow \beta$ is located at the top of the stack.|
|**ACCEPT**|Parsing halts successfully.|Input buffer is empty (at `$`).|The stack contains only the start symbol $S$ above `$`.|
|**ERROR**|Invokes syntax error recovery routine.|Parsing halts or error recovery executes.|The parser can neither shift, reduce, nor accept.|

---

3.3 Complete Execution Trace: String Parsing

**Grammar:**

1. $S \rightarrow S + S$
2. $S \rightarrow S * S$
3. $S \rightarrow \mathbf{id}$

**Input String:** `id + id + id$`

| Step   | Stack          | Input Buffer    | Action Taken                              | Rationale / Explanation           |
| ------ | -------------- | --------------- | ----------------------------------------- | --------------------------------- |
| **1**  | `$`            | `id + id + id$` | **Shift**                                 | Move `id` onto stack.             |
| **2**  | `$ id`         | `+ id + id$`    | **Reduce by** $S \rightarrow \mathbf{id}$ | `id` is a handle at stack top.    |
| **3**  | `$ S`          | `+ id + id$`    | **Shift**                                 | Move `+` onto stack.              |
| **4**  | `$ S +`        | `id + id$`      | **Shift**                                 | Move `id` onto stack.             |
| **5**  | `$ S + id`     | `+ id$`         | **Reduce by** $S \rightarrow \mathbf{id}$ | `id` is a handle at stack top.    |
| **6**  | `$ S + S`      | `+ id$`         | **Shift** (or Reduce)*                    | Shift `+` to read further right.  |
| **7**  | `$ S + S +`    | `id$`           | **Shift**                                 | Move `id` onto stack.             |
| **8**  | `$ S + S + id` | `$`             | **Reduce by** $S \rightarrow \mathbf{id}$ | `id` reduced to $S$.              |
| **9**  | `$ S + S + S`  | `$`             | **Reduce by** $S \rightarrow S + S$       | Top $S + S$ reduced to $S$.       |
| **10** | `$ S + S`      | `$`             | **Reduce by** $S \rightarrow S + S$       | Remaining $S + S$ reduced to $S$. |
| **11** | `$ S`          | `$`             | **ACCEPT**                                | Only start symbol $S$ remains.    |

_*Note on Step 6:_ At configuration `($ S + S, + id$)`, the parser could legally reduce $S + S$ to $S$ **or** shift `+` onto the stack. This ambiguity is a classic **Shift/Reduce conflict** caused by the ambiguous grammar.

---

4. LR(0) Items & The Augmented Grammar

To automate handle detection without trial and error, bottom-up parsers use a Deterministic Finite Automaton (DFA) constructed from **LR items**.

4.1 Formal Definition of an LR(0) Item

An **LR(0) item** of a grammar $G$ is a production rule with a dot `•` placed at some position on its right-hand side.

- If $A \rightarrow XYZ$ is a production, it yields 4 distinct LR(0) items:
    1. $A \rightarrow •XYZ$ (Expect to see a string derivable from $XYZ$)
    2. $A \rightarrow X•YZ$ (Symbol $X$ has been seen / pushed to stack; expect $YZ$)
    3. $A \rightarrow XY•Z$ (Symbols $XY$ have been seen; expect $Z$)
    4. $A \rightarrow XYZ•$ (Full production has been seen; handle ready for reduction)

```
Formula for Number of LR(0) Items:
For a production rule A -> alpha:
Total LR(0) Items = |alpha| + 1
(where |alpha| is the length of the RHS string).
For an epsilon production A -> e:
It yields exactly ONE LR(0) item: A -> • (which is identical to A -> •e).
```

---

4.2 Item Classifications

```
                       TYPES OF LR(0) ITEMS
                                 |
         +-----------------------+-----------------------+
         |                       |                       |
         v                       v                       v
    Initial Item            Kernel Item             Reduce Item
   (Dot at start)       (Dot inside or after)      (Dot at the end)
    A -> • X Y Z            A -> X • Y Z             A -> X Y Z •
                          (Also S' -> • S)
```

1. **Initial Items:** Dot is at the very beginning of the RHS (e.g., $A \rightarrow •XYZ$).
2. **Intermediate Items:** Dot is in the middle of symbols (e.g., $A \rightarrow X•YZ$).
3. **Complete / Reduce Items:** Dot is at the extreme right-hand end (e.g., $A \rightarrow XYZ•$). Signals that a handle has been formed.

---

4.3 Why an Augmented Grammar is Required

If the original grammar has start symbol $S$, an **Augmented Grammar** $G'$ is created by adding a new start symbol $S'$ and the production rule: $$S' \rightarrow S$$

- **Purpose:** The production $S' \rightarrow S$ provides an unambiguous signal for when the parser should halt and declare the parse successful.
- When the parser transitions on symbol $S$ to reach the complete item $S' \rightarrow S•$, it enters the unique **ACCEPT state**. Without augmentation, if $S$ appears on the RHS of other productions (e.g., $S \rightarrow aS$), the parser could not distinguish between a recursive expansion of $S$ and the final acceptance of the entire input string.

---

5. Algorithmic Functions: CLOSURE() and GOTO()

The states of the LR(0) DFA correspond to sets of LR(0) items. These sets are constructed using two core functions: `CLOSURE()` and `GOTO()`.

5.1 The CLOSURE() Function

The closure of an item set $I$ is determined algorithmically as follows:

1. **Base Rule:** Every item in $I$ is in $\text{CLOSURE}(I)$.
2. **Inductive Rule:** If $A \rightarrow \alpha • B \beta$ is in $\text{CLOSURE}(I)$, and $B$ is a non-terminal, then add every item of the form $B \rightarrow •\gamma$ to $\text{CLOSURE}(I)$ (where $B \rightarrow \gamma$ is a production in the grammar).
3. Apply this rule repeatedly until no new items can be added.

```
                     CLOSURE(I) EXPANSION TRACE
                              A -> alpha • B beta
                                           |
                              (Dot precedes Non-Terminal B)
                                           |
                                           v
                                   Add: B -> • gamma1
                                        B -> • gamma2
```

---

5.2 The GOTO() Function

`GOTO(I, X)` defines the state transition from item set $I$ on grammar symbol $X$ (where $X \in V \cup T$): $$\text{GOTO}(I, X) = \text{CLOSURE}(\{ A \rightarrow \alpha X • \beta \mid A \rightarrow \alpha • X \beta \in I \})$$

- **Intuition:** `GOTO(I, X)` shifts the dot past the symbol $X$ for all items in $I$ where the dot immediately precedes $X$, and then computes the closure of that resulting set.

```
State I: [ A -> • a ]            ---( on terminal 'a' )--->          State J: [ A -> a • ]
         [ B -> • a ]                                                         [ B -> a • ]
```

---

6. Constructing the Canonical LR(0) Item DFA

6.1 The Complete Construction Algorithm

1. **Augment the Grammar:** Add $S' \rightarrow S$.
2. **Construct State** $I_0$**:** Set $I_0 = \text{CLOSURE}(\{ S' \rightarrow •S \})$.
3. **Iterative State Discovery:** For each existing state $I_k$ and each grammar symbol $X \in (V \cup T)$:
    - Compute $J = \text{GOTO}(I_k, X)$.
    - If $J \ne \emptyset$ and $J$ is not already in the collection, add $J$ as a new state.
    - Draw a directed edge labeled $X$ from $I_k$ to $J$.
4. Continue until no new states or transitions can be formed.

---

7. Step-by-Step Worked DFA Construction Examples

---

Example 1: Basic Sequential Grammar

**Grammar:**

1. $S \rightarrow AB$
2. $A \rightarrow a$
3. $B \rightarrow b$
4. **Step 1: Augmented Grammar**
    - (0) $S' \rightarrow S$
    - (1) $S \rightarrow AB$
    - (2) $A \rightarrow a$
    - (3) $B \rightarrow b$
5. **Step 2: Construct State** $I_0$
    - Base: $\{ S' \rightarrow •S \}$.
    - Dot before $S \implies$ Add $S \rightarrow •AB$.
    - Dot before $A \implies$ Add $A \rightarrow •a$.
    - Dot before terminal `a` $\implies$ Stop.
    - $I_0 = \{ S' \rightarrow •S, \; S \rightarrow •AB, \; A \rightarrow •a \}$.
6. **Step 3: Compute Transitions from** $I_0$
    - $\text{GOTO}(I_0, S)$**:**
        - Shift dot: $S' \rightarrow S•$.
        - $I_1 = \{ S' \rightarrow S• \}$ (ACCEPT State).
    - $\text{GOTO}(I_0, A)$**:**
        - Shift dot: $S \rightarrow A•B$.
        - Dot before $B \implies$ Add $B \rightarrow •b$.
        - $I_2 = \{ S \rightarrow A•B, \; B \rightarrow •b \}$.
    - $\text{GOTO}(I_0, a)$**:**
        - Shift dot: $A \rightarrow a•$.
        - $I_3 = \{ A \rightarrow a• \}$ (Reduce item).
7. **Step 4: Compute Transitions from** $I_2$
    - $\text{GOTO}(I_2, B)$**:**
        - Shift dot: $S \rightarrow AB•$.
        - $I_4 = \{ S \rightarrow AB• \}$ (Reduce item).
    - $\text{GOTO}(I_2, b)$**:**
        - Shift dot: $B \rightarrow b•$.
        - $I_5 = \{ B \rightarrow b• \}$ (Reduce item).

```
                        LR(0) ITEM DFA STATE DIAGRAM:

                               +--------------------+
                               |        I1          |
                               |    S' -> S •       | <--- (ACCEPT State)
                               +--------------------+
                                         ^
                                         | S
                                         |
     +--------------------+    A     +--------------------+    B     +--------------------+
     |        I0          | -------> |        I2          | -------> |        I4          |
     |    S' -> • S       |          |    S -> A • B      |          |    S -> AB •       | (r1)
     |    S  -> • AB      |          |    B -> • b        |          +--------------------+
     |    A  -> • a       |          +--------------------+
     +--------------------+                    |
               |                               | b
             a |                               v
               v                     +--------------------+
     +--------------------+          |        I5          |
     |        I3          |          |    B -> b •        | (r3)
     |    A -> a •        | (r2)     +--------------------+
     +--------------------+
```

- **DFA Statistics:**
    - **Total States:** **6 States (**$I_0$ **through** $I_5$**)**.
    - **Terminal Transitions (Shift Actions):** $I_0 \xrightarrow{a} I_3$, $I_2 \xrightarrow{b} I_5$ $\rightarrow$ **2 Shift transitions**.
    - **Non-Terminal Transitions (GOTO Actions):** $I_0 \xrightarrow{S} I_1$, $I_0 \xrightarrow{A} I_2$, $I_2 \xrightarrow{B} I_4$ $\rightarrow$ **3 GOTO transitions**.

---

Example 2: Expression Grammar with Epsilon and Recursion

**Grammar:**

1. $E \rightarrow T + E$
2. $E \rightarrow T$
3. $T \rightarrow a$
4. **Augmented Grammar:**
    - (0) $E' \rightarrow E$
    - (1) $E \rightarrow T + E$
    - (2) $E \rightarrow T$
    - (3) $T \rightarrow a$
5. **State Construction:**
    - $I_0$**:** $\text{CLOSURE}(\{E' \rightarrow •E\})$
        - Includes: $\{ E' \rightarrow •E, \; E \rightarrow •T + E, \; E \rightarrow •T, \; T \rightarrow •a \}$.
    - $\text{GOTO}(I_0, E) \rightarrow I_1$**:** $\{ E' \rightarrow E• \}$.
    - $\text{GOTO}(I_0, T) \rightarrow I_2$**:**
        - Shift dot: $E \rightarrow T• + E$ and $E \rightarrow T•$.
        - $I_2 = \{ E \rightarrow T• + E, \; E \rightarrow T• \}$.
        - _Notice:_ In state $I_2$, item $E \rightarrow T• + E$ wants to **shift** on terminal `+`, while item $E \rightarrow T•$ is a complete item wanting to **reduce**.
        - This generates a **Shift/Reduce (S/R) Conflict** in state $I_2$!
        - **Conclusion:** This grammar is **NOT an LR(0) grammar**.
    - $\text{GOTO}(I_0, a) \rightarrow I_3$**:** $\{ T \rightarrow a• \}$.
    - $\text{GOTO}(I_2, +) \rightarrow I_4$**:**
        - $E \rightarrow T + •E$
        - Expands to: $\{ E \rightarrow T + •E, \; E \rightarrow •T + E, \; E \rightarrow •T, \; T \rightarrow •a \}$.
    - $\text{GOTO}(I_4, E) \rightarrow I_5$**:** $\{ E \rightarrow T + E• \}$.
    - $\text{GOTO}(I_4, T) \rightarrow I_2$ (loops back to existing state $I_2$).
    - $\text{GOTO}(I_4, a) \rightarrow I_3$ (loops back to existing state $I_3$).
6. **Total States:** **6 States**.

---

Example 3: Multiple Reduce Items & Reduce/Reduce Conflicts

**Grammar:**

1. $S \rightarrow A$
2. $S \rightarrow a$
3. $A \rightarrow a$
4. **Augmented Grammar:**
    - $S' \rightarrow S$
    - $S \rightarrow A$
    - $S \rightarrow a$
    - $A \rightarrow a$
5. **State** $I_0$**:**
    - $I_0 = \text{CLOSURE}(\{S' \rightarrow •S\}) = \{ S' \rightarrow •S, \; S \rightarrow •A, \; S \rightarrow •a, \; A \rightarrow •a \}$.
6. **Transitions:**
    - $\text{GOTO}(I_0, S) \rightarrow I_1 = \{ S' \rightarrow S• \}$.
    - $\text{GOTO}(I_0, A) \rightarrow I_2 = \{ S \rightarrow A• \}$.
    - $\text{GOTO}(I_0, a) \rightarrow I_3$**:**
        - Shift dot for both $S \rightarrow •a$ and $A \rightarrow •a$.
        - $I_3 = \{ S \rightarrow a•, \; A \rightarrow a• \}$!
        - In state $I_3$, there are **two complete items** simultaneously: $S \rightarrow a•$ and $A \rightarrow a•$.
        - The parser cannot decide which non-terminal to reduce terminal `a` to.
        - This is a **Reduce/Reduce (R/R) Conflict**!
        - **Conclusion:** The grammar is **NOT LR(0)**.

---

8. Systematic Conflict Diagnosis in LR(0) States

```
                           LR(0) PARSING CONFLICTS
                                      |
         +----------------------------+----------------------------+
         |                                                         |
         v                                                         v
  Shift/Reduce (S/R) Conflict                               Reduce/Reduce (R/R) Conflict
  State contains:                                           State contains:
  { A -> alpha • a beta                                     { A -> alpha •
    B -> gamma • }                                            B -> beta • }
  (Cannot decide between Shift & Reduce)                    (Cannot decide WHICH rule to reduce)
```

1. Shift/Reduce (S/R) Conflict

Occurs when a single state contains both:

- An item waiting to shift on a terminal: $A \rightarrow \alpha • a \beta$ (where $a \in T$).
- A complete item waiting to reduce: $B \rightarrow \gamma •$.

2. Reduce/Reduce (R/R) Conflict

Occurs when a single state contains two or more distinct complete items:

- $A \rightarrow \alpha •$
- $B \rightarrow \beta •$ (where $A \rightarrow \alpha \ne B \rightarrow \beta$).

Rule for Valid LR(0) Grammars:

A Context-Free Grammar is an **LR(0) grammar** if and only if **no state** in its canonical collection of LR(0) items contains any Shift/Reduce or Reduce/Reduce conflicts.

---

9. Tracing Stack Configurations with State Numbers

Modern LR parsers do not push raw grammar symbols alone; they maintain **interleaved sequences of symbols and state numbers** on the stack: $$\text{Stack Configuration: } \$ \; s_0 \; X_1 \; s_1 \; X_2 \; s_2 \; \dots \; X_m \; s_m$$

The LR Step Execution Engine:

1. Look up the action table entry: $\text{ACTION}[s_m, a_i]$ (where $s_m$ is the current stack top state and $a_i$ is the current lookahead terminal).
2. **If** $\text{ACTION}[s_m, a_i] = \text{Shift } s$**:**
    - Push terminal $a_i$ onto stack.
    - Push next state $s$ onto stack.
    - Advance input buffer.
3. **If** $\text{ACTION}[s_m, a_i] = \text{Reduce } A \rightarrow \beta$**:**
    - Let $r = |\beta|$ (length of RHS).
    - Pop $ \times r$ elements from the stack (popping $r$ symbols and $r$ state numbers).
    - Let $s_{m-r}$ be the state now exposed at the stack top.
    - Push non-terminal $A$ onto stack.
    - Look up $s' = \text{GOTO}[s_{m-r}, A]$ and push state $s'$ onto stack.
    - Input pointer remains unchanged.
4. **If** $\text{ACTION}[s_m, a_i] = \text{Accept}$**:**
    - Parsing terminates successfully.

---

10. Summary of Concepts

|Concept|Definition / Role|Mathematical Form / Condition|Impact on Parser|
|---|---|---|---|
|**Handle**|Substring reduced in reverse RMD.|$A \rightarrow \beta$ in $\alpha A w \Rightarrow \alpha \beta w$.|Unique reduction unit at each step.|
|**Augmented Grammar**|Adds new start symbol $S'$.|$S' \rightarrow S$.|Provides unambiguous ACCEPT state ($S' \rightarrow S•$).|
|**LR(0) Item**|Production with a dot `•` on RHS.|$A \rightarrow \alpha • \beta$.|Encodes parse progress and expectation.|
|**CLOSURE(I)**|Expands un-scanned non-terminals.|If $A \rightarrow \alpha • B \beta$, add $B \rightarrow •\gamma$.|Populates items reachable without input advance.|
|**GOTO(I, X)**|Advances dot past symbol $X$.|$\text{CLOSURE}(\text{items with } •X \rightarrow X•)$.|Creates state transitions in DFA.|
|**Shift/Reduce Conflict**|Ambiguity between shift and reduce.|State has $A \rightarrow \alpha • a \beta$ and $B \rightarrow \gamma •$.|Grammar fails LR(0) requirement.|
|**Reduce/Reduce Conflict**|Ambiguity between two reductions.|State has $A \rightarrow \alpha •$ and $B \rightarrow \beta •$.|Grammar fails LR(0) requirement.|

---

11. Exam Traps & Problem-Solving Checklist

```
                            CRITICAL EXAM TRAPS
                                     |
     +-------------------------------+-------------------------------+
     |                               |                               |
     v                               v                               v
[Epsilon LR(0) Items]       [Popping from Stack]          [Matching Substring != Handle]
A -> eps yields ONE item:   During Reduce A -> beta,      Just because a substring
A -> • (immediately a       pop 2 * |beta| elements       matches a RHS does NOT make it
reduce item!)               (symbols + state numbers!)    a handle! It must lead to S.
```

1. **Items for Epsilon Productions:**
    - **Trap:** Writing $A \rightarrow •\epsilon$ and $A \rightarrow \epsilon•$ as two different items.
    - **Rule:** An $\epsilon$-production yields **exactly 1 item**: $A \rightarrow •$ (the dot has already consumed the empty string). This is immediately a **complete / reduce item** in that state.
2. **Epsilon Productions Induce S/R Conflicts in LR(0):**
    - If a state contains $S \rightarrow •a S b$ and an $\epsilon$-rule expands to $A \rightarrow •$, that state contains both a shift action on `a` and a reduce action on $A \rightarrow \epsilon$. It produces an **immediate Shift/Reduce conflict in LR(0)**!
3. **Popping** $ \times |\beta|$ **Stack Items:**
    - When executing a reduction by $A \rightarrow \beta$ on a state-interleaved stack, remember that for every grammar symbol, there is an accompanying state number. Always pop $ \times |\beta|$ total items from the stack.
4. **Number of Items in Closure:**
    - To find the total number of items in $\text{CLOSURE}(\{E' \rightarrow •E\})$ for the classical expression grammar:
        - $E' \rightarrow •E$ (1)
        - $E \rightarrow •E + T$, $E \rightarrow •T$ (2)
        - $T \rightarrow •T * F$, $T \rightarrow •F$ (2)
        - $F \rightarrow •(E)$, $F \rightarrow •\mathbf{id}$ (2)
        - **Total items in** $I_0$ **= 7 items**.
