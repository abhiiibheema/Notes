FIRST & FOLLOW Set Computation: Foundations, Algorithms & Edge Cases

---

1. Conceptual Motivation & Role in Syntax Analysis

In Top-Down predictive parsing (such as LL(1)) and Bottom-Up table construction (such as SLR(1), CLR(1), and LALR(1)), the parser must make deterministic decisions:

1. **Top-Down Parsing:** When a non-terminal $A$ is on top of the parser stack and the lookahead symbol in the input buffer is $a$, which production rule $A \rightarrow \alpha_1 \mid \alpha_2 \mid \dots \mid \alpha_n$ should be applied?
2. **Bottom-Up Parsing:** When a reduction item $A \rightarrow \alpha \cdot$ is reached, under which incoming lookahead terminals is it safe to reduce the handle $\alpha$ to $A$?

To answer these questions algorithmically without backtracking, the compiler computes two mathematical sets:

- $\text{FIRST}(\alpha)$**:** The set of all terminal symbols that can appear as the first symbol of a string derived from $\alpha$.
- $\text{FOLLOW}(A)$**:** The set of all terminal symbols that can appear immediately to the right of non-terminal $A$ in any valid sentential form.

```
                          COMPILER LOOKAHEAD MACHINERY
                                       |
           +---------------------------+---------------------------+
           |                                                       |
           v                                                       v
     FIRST(alpha)                                              FOLLOW(A)
  "What terminal can                                      "What terminal can
   START strings derived                                   APPEAR RIGHT AFTER
   from alpha?"                                            variable A?"
           |                                                       |
           v                                                       v
  Directs Expansion Choices                               Enforces Reductions on eps
  in Predictive LL(1) Tables                              & SLR(1) Reduction Action Cells
```

---

2. The FIRST Set: Definition & Mathematical Rules

2.1 Formal Definition

For any grammar symbol or string of grammar symbols $X \in (V \cup T)^*$: $$\text{FIRST}(X) = \{ a \in T \mid X \Rightarrow^* a\beta \}$$

- If $X \Rightarrow^* \epsilon$, then $\epsilon \in \text{FIRST}(X)$.
- Informally: $\text{FIRST}(X)$ is the collection of all initial terminals that can begin strings derived from $X$, plus $\epsilon$ if $X$ can derive the empty string.

---

2.2 Formal Construction Rules for $\text{FIRST}$

```
                       FIRST SET COMPUTATION RULES
                                    |
     +------------------------------+------------------------------+
     |                              |                              |
     v                              v                              v
[Terminal Symbol]         [Direct Terminal Prefix]      [Non-Terminal Sequence]
X in T                    A -> a alpha                  A -> X1 X2 ... Xn
=> FIRST(X) = {X}         => a in FIRST(A)              => FIRST(X1) - {eps}
                                                        (Pass eps down chain)
```

Rule 1: Terminal Symbols

If $a$ is a terminal ($a \in T$): $$\text{FIRST}(a) = \{ a \}$$

- _Example:_ $\text{FIRST}(abc) = \{ a \}$, $\text{FIRST}(+) = \{ + \}$, $\text{FIRST}(\mathbf{id}) = \{ \mathbf{id} \}$.

Rule 2: Epsilon Production

If $A \rightarrow \epsilon$ is a production rule: $$\epsilon \in \text{FIRST}(A)$$

Rule 3: Direct Terminal Prefix

If $A \rightarrow a \alpha$ where $a \in T$ and $\alpha \in (V \cup T)^*$: $$\text{Add } a \text{ to } \text{FIRST}(A)$$

Rule 4: Non-Terminal Head with Chained Epsilon Propagation

For a production rule $A \rightarrow X_1 X_2 X_3 \dots X_n$:

1. Add all non-$\epsilon$ symbols from $\text{FIRST}(X_1)$ to $\text{FIRST}(A)$: $$\text{FIRST}(A) = \text{FIRST}(A) \cup (\text{FIRST}(X_1) \setminus \{ \epsilon \})$$
2. If $\epsilon \in \text{FIRST}(X_1)$, then $X_1$ can vanish, exposing $X_2$. Therefore, add all non-$\epsilon$ symbols from $\text{FIRST}(X_2)$ to $\text{FIRST}(A)$: $$\text{FIRST}(A) = \text{FIRST}(A) \cup (\text{FIRST}(X_2) \setminus \{ \epsilon \})$$
3. Continue this propagation sequentially for $X_3, \dots, X_k$ as long as all preceding symbols $X_1, X_2, \dots, X_{k-1}$ derive $\epsilon$ (i.e., $\forall j < k, \; \epsilon \in \text{FIRST}(X_j)$).
4. **All-Epsilon Termination Condition:** If **every** symbol $X_1, X_2, \dots, X_n$ derives $\epsilon$ ($\epsilon \in \text{FIRST}(X_i)$ for all $1 \le i \le n$), then: $$\text{Add } \epsilon \text{ to } \text{FIRST}(A)$$

---

3. The FOLLOW Set: Definition & Mathematical Rules

3.1 Formal Definition

For a non-terminal $A \in V$: $$\text{FOLLOW}(A) = \{ a \in T \mid S \Rightarrow^* \alpha A a \beta \}$$ where $S$ is the start symbol, and $\alpha, \beta \in (V \cup T)^*$.

- If $A$ can be the rightmost symbol in a sentential form ($S \Rightarrow^* \alpha A$), then the end-marker symbol $\$$ is in $\text{FOLLOW}(A)$.
- **CRITICAL INVARIANT:** $\epsilon$ **NEVER belongs to a** $\text{FOLLOW}$ **set.** A $\text{FOLLOW}$ set contains exclusively terminals and the input end-marker $\$$.

---

3.2 Formal Construction Rules for $\text{FOLLOW}$

```
                       FOLLOW SET COMPUTATION RULES
                                    |
     +------------------------------+------------------------------+
     |                              |                              |
     v                              v                              v
[Start Symbol Rule]         [Intermediate Variable]         [Trailing Variable]
For Start Symbol S:         A -> alpha B beta               A -> alpha B  OR
=> $ in FOLLOW(S)           => FIRST(beta) - {eps}          A -> alpha B beta (beta =>* eps)
                               in FOLLOW(B)                 => FOLLOW(A) in FOLLOW(B)
```

Rule 1: The Start Symbol Rule

For the start symbol $S$ of the grammar, place the special end-of-input marker $\$$ into its $\text{FOLLOW}$ set: $$\$ \in \text{FOLLOW}(S)$$

Rule 2: Non-Terminal Followed by a Symbol String ($A \rightarrow \alpha B \beta$)

If there is a production $A \rightarrow \alpha B \beta$, where $\alpha, \beta \in (V \cup T)^*$ and $B \in V$: $$\text{Everything in } (\text{FIRST}(\beta) \setminus \{ \epsilon \}) \text{ is in } \text{FOLLOW}(B)$$

Rule 3: Non-Terminal at the Rightmost End ($A \rightarrow \alpha B$)

If there is a production $A \rightarrow \alpha B$, where $B$ is the rightmost symbol on the RHS: $$\text{Everything in } \text{FOLLOW}(A) \text{ is in } \text{FOLLOW}(B)$$ _(Intuition: Since nothing follows_ $B$ _in this rule, whatever can legally follow the parent non-terminal_ $A$ _must also be able to follow_ $B$_)._

Rule 4: Trailing Symbol Derives Epsilon ($A \rightarrow \alpha B \beta$ where $\epsilon \in \text{FIRST}(\beta)$)

If there is a production $A \rightarrow \alpha B \beta$ and $\beta \Rightarrow^* \epsilon$ ($\epsilon \in \text{FIRST}(\beta)$): $$\text{FOLLOW}(B) = (\text{FIRST}(\beta) \setminus \{ \epsilon \}) \cup \text{FOLLOW}(A)$$ _(Intuition: When_ $\beta$ _vanishes via an_ $\epsilon$_-derivation,_ $B$ _effectively becomes the rightmost symbol of the production, inheriting all followers of_ $A$_)._

---

4. Step-by-Step Worked Foundation Problems

Problem 1: Basic Non-Terminal Propagation

**Grammar:**

1. $S \rightarrow AB$
2. $A \rightarrow a \mid b$
3. $B \rightarrow d$
4. **Computing** $\text{FIRST}$**:**
    - $\text{FIRST}(B) = \{ d \}$ (from $B \rightarrow d$).
    - $\text{FIRST}(A) = \{ a, b \}$ (from $A \rightarrow a \mid b$).
    - $\text{FIRST}(S)$: Look at $S \rightarrow AB$. Since $\epsilon \notin \text{FIRST}(A)$, $\text{FIRST}(S) = \text{FIRST}(A) = \{ a, b \}$.
5. **Computing** $\text{FOLLOW}$**:**
    - $\text{FOLLOW}(S) = \{ \$ \}$ (Start symbol rule).
    - $\text{FOLLOW}(A)$: In $S \rightarrow AB$, $B$ immediately follows $A$. Therefore, $\text{FOLLOW}(A) = \text{FIRST}(B) = \{ d \}$.
    - $\text{FOLLOW}(B)$: In $S \rightarrow AB$, $B$ is at the right end. Therefore, $\text{FOLLOW}(B) = \text{FOLLOW}(S) = \{ \$ \}$.

---

Problem 2: Epsilon Infiltration in $\text{FIRST}$ and $\text{FOLLOW}$

**Grammar:**

1. $S \rightarrow AB$
2. $A \rightarrow a \mid b$
3. $B \rightarrow \epsilon$
4. **Computing** $\text{FIRST}$**:**
    - $\text{FIRST}(B) = \{ \epsilon \}$.
    - $\text{FIRST}(A) = \{ a, b \}$.
    - $\text{FIRST}(S)$: From $S \rightarrow AB$, $\text{FIRST}(S) = \text{FIRST}(A) = \{ a, b \}$ (since $\epsilon \notin \text{FIRST}(A)$, $B$ is never exposed at the start).
5. **Computing** $\text{FOLLOW}$**:**
    - $\text{FOLLOW}(S) = \{ \$ \}$.
    - $\text{FOLLOW}(A)$: In $S \rightarrow AB$, $B$ follows $A$. Thus, $\text{FOLLOW}(A) = (\text{FIRST}(B) \setminus \{ \epsilon \}) \cup \text{FOLLOW}(S) = \emptyset \cup \{ \$ \} = \{ \$ \}$.
    - $\text{FOLLOW}(B)$: In $S \rightarrow AB$, $B$ is rightmost $\implies \text{FOLLOW}(B) = \text{FOLLOW}(S) = \{ \$ \}$.

---

Problem 3: Multi-Level Epsilon Cascade

**Grammar:**

1. $S \rightarrow da \mid BC$
2. $B \rightarrow g \mid \epsilon$
3. $C \rightarrow h \mid \epsilon$
4. **Computing** $\text{FIRST}$**:**
    - $\text{FIRST}(B) = \{ g, \epsilon \}$.
    - $\text{FIRST}(C) = \{ h, \epsilon \}$.
    - $\text{FIRST}(S)$:
        - From $S \rightarrow da$: includes $\{ d \}$.
        - From $S \rightarrow BC$:
            - Add $(\text{FIRST}(B) \setminus \{ \epsilon \}) = \{ g \}$.
            - Since $\epsilon \in \text{FIRST}(B)$, advance to $C$ and add $(\text{FIRST}(C) \setminus \{ \epsilon \}) = \{ h \}$.
            - Since both $\epsilon \in \text{FIRST}(B)$ and $\epsilon \in \text{FIRST}(C)$, add $\epsilon$.
        - Combining: $\text{FIRST}(S) = \{ d, g, h, \epsilon \}$.

---

Problem 4: The Benchmark Expression Grammar

**Grammar (Left-Recursion Eliminated):**

1. $E \rightarrow T E'$
2. $E' \rightarrow + T E' \mid \epsilon$
3. $T \rightarrow F T'$
4. $T' \rightarrow * F T' \mid \epsilon$
5. $F \rightarrow (E) \mid \mathbf{id}$

```
       DEPENDENCY TRACE FOR FIRST & FOLLOW IN EXPRESSION GRAMMAR:

         E  --->  T  --->  F  ===> FIRST(F) = { (, id }
         |        |
         v        v
         E'       T'
      { +, e }  { *, e }

      FOLLOW Calculations:
      - Start Symbol: FOLLOW(E) = { $, ) } (due to F -> (E))
      - End Inherit:  FOLLOW(E') = FOLLOW(E) = { $, ) }
      - Middle Step:  FOLLOW(T) = (FIRST(E') - {e}) U FOLLOW(E) = { +, $, ) }
      - End Inherit:  FOLLOW(T') = FOLLOW(T) = { +, $, ) }
      - Inner Step:   FOLLOW(F) = (FIRST(T') - {e}) U FOLLOW(T) = { *, +, $, ) }
```

- **Step-by-Step Derivation of** $\text{FIRST}$**:**
    - $\text{FIRST}(F) = \{ (, \mathbf{id} \}$
    - $\text{FIRST}(T') = \{ *, \epsilon \}$
    - $\text{FIRST}(T) = \text{FIRST}(F) = \{ (, \mathbf{id} \}$
    - $\text{FIRST}(E') = \{ +, \epsilon \}$
    - $\text{FIRST}(E) = \text{FIRST}(T) = \{ (, \mathbf{id} \}$
- **Step-by-Step Derivation of** $\text{FOLLOW}$**:**
    1. $\text{FOLLOW}(E)$**:**
        - $E$ is the start symbol $\implies \$ \in \text{FOLLOW}(E)$.
        - In $F \rightarrow (E)$, ')' follows $E \implies ) \in \text{FOLLOW}(E)$.
        - $\text{FOLLOW}(E) = \{ ), \$ \}$.
    2. $\text{FOLLOW}(E')$**:**
        - In $E \rightarrow T E'$, $E'$ is rightmost $\implies \text{FOLLOW}(E') = \text{FOLLOW}(E) = \{ ), \$ \}$.
        - In $E' \rightarrow + T E'$, $E'$ is rightmost $\implies \text{FOLLOW}(E') \supseteq \text{FOLLOW}(E')$.
        - $\text{FOLLOW}(E') = \{ ), \$ \}$.
    3. $\text{FOLLOW}(T)$**:**
        - In $E \rightarrow T E'$, $E'$ follows $T \implies (\text{FIRST}(E') \setminus \{ \epsilon \}) = \{ + \}$.
        - Since $\epsilon \in \text{FIRST}(E')$, add $\text{FOLLOW}(E) = \{ ), \$ \}$.
        - In $E' \rightarrow + T E'$, $E'$ follows $T$, giving the same contribution.
        - $\text{FOLLOW}(T) = \{ +, ), \$ \}$.
    4. $\text{FOLLOW}(T')$**:**
        - In $T \rightarrow F T'$, $T'$ is rightmost $\implies \text{FOLLOW}(T') = \text{FOLLOW}(T) = \{ +, ), \$ \}$.
        - $\text{FOLLOW}(T') = \{ +, ), \$ \}$.
    5. $\text{FOLLOW}(F)$**:**
        - In $T \rightarrow F T'$, $T'$ follows $F \implies (\text{FIRST}(T') \setminus \{ \epsilon \}) = \{ * \}$.
        - Since $\epsilon \in \text{FIRST}(T')$, add $\text{FOLLOW}(T) = \{ +, ), \$ \}$.
        - $\text{FOLLOW}(F) = \{ *, +, ), \$ \}$.

---

Problem 5: Circular & Mutual Dependencies

**Grammar:**

1. $S \rightarrow a A b \mid b B a \mid \epsilon$
2. $A \rightarrow S$
3. $B \rightarrow S$
4. **Computing** $\text{FIRST}$**:**
    - $\text{FIRST}(S)$ directly derives $\{ a, b, \epsilon \}$ from $S \rightarrow a A b \mid b B a \mid \epsilon$.
    - Since $A \rightarrow S \implies \text{FIRST}(A) = \text{FIRST}(S) = \{ a, b, \epsilon \}$.
    - Since $B \rightarrow S \implies \text{FIRST}(B) = \text{FIRST}(S) = \{ a, b, \epsilon \}$.
5. **Computing** $\text{FOLLOW}$**:**
    1. $S$ is start symbol $\implies \$ \in \text{FOLLOW}(S)$.
    2. In $S \rightarrow a A b$, $b$ follows $A \implies b \in \text{FOLLOW}(A)$.
    3. In $S \rightarrow b B a$, $a$ follows $B \implies a \in \text{FOLLOW}(B)$.
    4. In $A \rightarrow S$, $S$ is rightmost $\implies \text{FOLLOW}(S) \supseteq \text{FOLLOW}(A)$.
    5. In $B \rightarrow S$, $S$ is rightmost $\implies \text{FOLLOW}(S) \supseteq \text{FOLLOW}(B)$.
    6. Therefore: $$\text{FOLLOW}(S) = \{ \$, a, b \}$$
    7. Back-propagating to $A$ and $B$:
        - Since $A \rightarrow S$ and $B \rightarrow S$, derivations like $S \Rightarrow aAb \Rightarrow aSb$ mean that $b$ follows $S$, and in turn whatever follows $S$ can follow $A$ and $B$.
        - Thus, $\text{FOLLOW}(A) = \{ a, b \}$ and $\text{FOLLOW}(B) = \{ a, b, \$ \}$.

---

5. Advanced Examination Problems & Question Patterns

Pattern 1: Nullable Non-Terminals and Chained Followers

**Grammar:**

1. $S \rightarrow 1 S P 2 \mid 2 S Q 3$
2. $P \rightarrow 5 A B \mid \epsilon$
3. $Q \rightarrow 6 B C \mid \epsilon$
4. $R \rightarrow 1 C \mid 4$ _(Terminals:_ $\{ 1, 2, 3, 4, 5, 6 \}$_, Variables:_ $\{ S, P, Q, R \}$_, Start Variable:_ $S$_)_

**Question:** Find $\text{FOLLOW}(S)$.

- **Step 1:** By the start symbol rule: $$\$ \in \text{FOLLOW}(S)$$
- **Step 2:** Find all occurrences of $S$ on the RHS of productions:
    - **Occurrence 1:** In $S \rightarrow 1 S P 2$:
        - The string following $S$ is $P 2$.
        - $\text{FOLLOW}(S)$ includes $(\text{FIRST}(P 2) \setminus \{ \epsilon \})$.
        - $\text{FIRST}(P) = \{ 5, \epsilon \}$.
        - Non-$\epsilon$ component: $\{ 5 \}$.
        - Since $\epsilon \in \text{FIRST}(P)$, look ahead to the next symbol: $2$. $\text{FIRST}(2) = \{ 2 \}$.
        - Thus, $\text{FIRST}(P 2) = \{ 5, 2 \}$.
        - Contributes: $\{ 2, 5 \}$.
    - **Occurrence 2:** In $S \rightarrow 2 S Q 3$:
        - The string following $S$ is $Q 3$.
        - $\text{FIRST}(Q) = \{ 6, \epsilon \}$.
        - Non-$\epsilon$ component: $\{ 6 \}$.
        - Since $\epsilon \in \text{FIRST}(Q)$, look ahead to the next symbol: $3$. $\text{FIRST}(3) = \{ 3 \}$.
        - Thus, $\text{FIRST}(Q 3) = \{ 6, 3 \}$.
        - Contributes: $\{ 3, 6 \}$.
- **Step 3:** Union all contributions: $$\text{FOLLOW}(S) = \{ 2, 3, 5, 6, \$ \}$$
- _(Note: Non-terminal_ $R$ _is completely unreachable from_ $S$ _and does not affect_ $\text{FOLLOW}(S)$_)._

---

Pattern 2: Identifying $\text{FOLLOW}$ with Interleaved Productions

**Grammar:**

1. $S \rightarrow P a \mid b P c \mid d c \mid b d a$
2. $P \rightarrow d$

**Question:** Find $\text{FIRST}(S)$ and $\text{FOLLOW}(P)$.

- **Step 1: Compute** $\text{FIRST}(S)$**:**
    - From $S \rightarrow P a \implies \text{FIRST}(P) = \{ d \}$.
    - From $S \rightarrow b P c \implies \{ b \}$.
    - From $S \rightarrow d c \implies \{ d \}$.
    - From $S \rightarrow b d a \implies \{ b \}$.
    - Union: $\text{FIRST}(S) = \{ b, d \}$.
- **Step 2: Compute** $\text{FOLLOW}(P)$**:**
    - Occurrence 1: $S \rightarrow P a \implies a$ directly follows $P \implies a \in \text{FOLLOW}(P)$.
    - Occurrence 2: $S \rightarrow b P c \implies c$ directly follows $P \implies c \in \text{FOLLOW}(P)$.
    - Union: $\text{FOLLOW}(P) = \{ a, c \}$.

---

Pattern 3: The "Disappearing Suffix" Trap

**Grammar:**

1. $S \rightarrow a P$
2. $P \rightarrow b c \mid \epsilon$
3. $Q \rightarrow d \mid e \mid \epsilon$
4. $R \rightarrow \epsilon$

**Question:** Find $\text{FOLLOW}(P)$.

- **Step 1:** Locate $P$ on RHS:
    - Only appears in $S \rightarrow a P$.
- **Step 2:** Analyze the symbol after $P$:
    - Nothing follows $P$ on the RHS of $S \rightarrow a P$.
    - By Rule 3: $\text{FOLLOW}(P) = \text{FOLLOW}(S)$.
- **Step 3:** Compute $\text{FOLLOW}(S)$:
    - $S$ is the start symbol $\implies \$ \in \text{FOLLOW}(S)$.
    - $S$ does not appear on the RHS of any production rule.
    - Therefore: $\text{FOLLOW}(S) = \{ \$ \}$.
- **Conclusion:** $$\text{FOLLOW}(P) = \{ \$ \}$$
- _The Common Mistake:_ Students often look at $Q$ or $R$ because they appear below $P$ in the grammar list and incorrectly include $\{ d, e \}$. Non-terminals $Q$ and $R$ are completely disconnected from $P$ and have zero effect on its followers.

---

6. Systematic Comparison: FIRST vs. FOLLOW

|Dimension|$\text{FIRST}(\alpha)$|$\text{FOLLOW}(A)$|
|---|---|---|
|**Applicability**|Defined for any symbol or string $\alpha \in (V \cup T)^*$.|Defined **strictly for non-terminals** ($A \in V$).|
|**Membership of** $\epsilon$|**Permitted.** $\epsilon \in \text{FIRST}(\alpha)$ if $\alpha \Rightarrow^* \epsilon$.|**STRICTLY FORBIDDEN.** $\epsilon \notin \text{FOLLOW}(A)$ always.|
|**Membership of** $\$$|Only if $\$$ is explicitly in the production RHS.|**Mandatory for Start Symbol** ($S$), and inherited by others.|
|**Derivation Perspective**|Look **downwards** through production expansions.|Look **sideways/upwards** in surrounding sentential forms.|
|**Compiler Role**|Selects which production to expand in LL(1).|Determines where to place reduction entries in LL(1) & SLR(1).|

---

7. Exam Traps & Systematic Checklist

```
                              EXAM TRAP ALERT
                                     |
     +-------------------------------+-------------------------------+
     |                               |                               |
     v                               v                               v
[Epsilon in FOLLOW]         [The $ on Start Symbol]       [Chain Propagation]
NEVER include eps in any    ALWAYS add $ to FOLLOW(S)     If A -> B C D and
FOLLOW set! If beta =>* eps, even if S never appears       B, C derive eps,
add FOLLOW(A), NOT eps.     on any RHS!                   FIRST(A) includes FIRST(D)!
```

1. **The Epsilon Trap in** $\text{FOLLOW}$ **Sets:**
    - When evaluating $A \rightarrow \alpha B \beta$ where $\beta \Rightarrow^* \epsilon$, do **NOT** put $\epsilon$ into $\text{FOLLOW}(B)$. The rule states: add $(\text{FIRST}(\beta) \setminus \{ \epsilon \})$, and then add $\text{FOLLOW}(A)$.
2. **The Missing** $\$$ **on the Start Symbol:**
    - Even if the start symbol $S$ never appears on the right-hand side of any production, its $\text{FOLLOW}$ set is never empty—it always contains at least $\{ \$ \}$.
3. **Overlooking Subsequent Symbols in** $\text{FIRST}$**:**
    - In $A \rightarrow X Y Z$, if $\epsilon \in \text{FIRST}(X)$, you cannot stop after adding $\text{FIRST}(X) \setminus \{ \epsilon \}$. You must evaluate $Y$. If $\epsilon \in \text{FIRST}(Y)$, you must evaluate $Z$. Only stop advancing when a symbol does not derive $\epsilon$.
4. **Unreachable Variables:**
    - In competitive exam questions, examiners frequently introduce "dummy" non-terminals (e.g., $R \rightarrow 1C \mid 4$ in Problem 5) that do not appear in any derivation reachable from the start symbol. Ignore them when calculating sets for reachable variables.