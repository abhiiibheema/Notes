Context-Free Grammars, Derivations, Ambiguity & Grammar Engineering

---

1. Context-Free Grammars (CFGs): Motivation & Foundations

1.1 Why Compilers Require Context-Free Grammars

In compiler architecture, the lexical phase relies on **Finite Automata (FA)** to recognize tokens. However, Finite Automata possess only finite memory (states) and can count only modulo $k$.

Programming languages are inherently **hierarchical, recursive, and nested**:

- **Nested parenthesis structures:** `((A + B) * (C - D))`
- **Nested block statements:** `{ { int x; { x = 5; } } }`
- **Matching control structures:** `if ... then ... else` constructs
- **Function calls within expressions:** `foo(bar(baz(x)))`

Recognizing nested dependencies of arbitrary depth (such as matching $n$ opening symbols with $n$ closing symbols: $L = \{a^n b^n \mid n \ge 1\}$) requires an unbounded counting mechanism. This is provided by a **Stack**, elevating the theoretical model from a Finite Automaton to a **Pushdown Automaton (PDA)**. The grammatical formalism generating these languages is the **Context-Free Grammar (CFG)**.

```
       +--------------------------------------------------------------+
       | Regular Languages (Finite Automata / Regular Expressions)   |
       | - Linear patterns, keywords, identifiers, constants          |
       | - CANNOT handle unbounded nesting or arbitrary recursion    |
       +--------------------------------------------------------------+
                                      |
                                      v
       +--------------------------------------------------------------+
       | Context-Free Languages (Pushdown Automata / CFG)             |
       | - Arbitrary nesting, recursive language constructs           |
       | - Foundation of modern programming language Syntax Analysis  |
       +--------------------------------------------------------------+
```

---

1.2 Formal Definition of a CFG

A Context-Free Grammar is formally defined as a 4-tuple: $$G = (V, T, P, S)$$

- $V$ **(Variables / Non-terminals):** Finite set of syntactic categories (written in uppercase: $S, A, B, E, T, F$).
- $T$ **(Terminals):** Finite set of basic symbols or tokens that form the strings of the language (written in lowercase: $a, b, c$, digits: `0`-`9`, or operator symbols: `+`, `*`, `(`, `)`). $V \cap T = \emptyset$.
- $P$ **(Production Rules):** Finite set of rewrite rules of the strict form: $$A \rightarrow \alpha \quad \text{where } A \in V \text{ and } \alpha \in (V \cup T)^*$$ _(The left-hand side must contain exactly one non-terminal; the right-hand side can be any string of variables and terminals, including the empty string_ $\epsilon$_)._
- $S$ **(Start Symbol):** A distinguished variable $S \in V$ from which all derivations originate.

---

2. Systematic Grammar Construction for Pattern Languages

Constructing grammars requires converting mathematical dependencies and nested structures into recursive production rules.

```
                       GRAMMAR CONSTRUCTION ARCHETYPES
                                      |
         +----------------------------+----------------------------+
         |                                                         |
         v                                                         v
   Nested / Balanced                                      Independent Blocks
   (Coupled Symbols)                                     (Uncoupled Symbols)
   S -> a S b | ab                                        S -> A B
   => Enforces |a| = |b|                                  A -> a A | a ; B -> b B | b
                                                          => Independent counts
```

Pattern 1: Equal Balancing ($L = \{a^n b^n \mid n \ge 1\}$)

- **Grammar:** $$S \rightarrow a S b \mid ab$$
- **Intuition:** Each recursive expansion introduces one $a$ at the prefix and one $b$ at the suffix simultaneously, maintaining a 1:1 ratio.
- _Variation:_ For $n \ge 0$, change the base termination rule to $\epsilon$: $$S \rightarrow a S b \mid \epsilon$$

---

Pattern 2: Independent Concatenation ($L = \{a^n b^m \mid n, m \ge 1\}$)

- **Grammar:** $$S \rightarrow A B$$ $$A \rightarrow a A \mid a$$ $$B \rightarrow b B \mid b$$
- **Intuition:** Because the count of $a$ is independent of the count of $b$, split the generation into two decoupled non-terminals $A$ and $B$.

---

Pattern 3: Hybrid Nested-Block Concatenation ($L = \{a^n b^n c^m \mid n, m \ge 1\}$)

- **Grammar:** $$S \rightarrow A B$$ $$A \rightarrow a A b \mid ab$$ $$B \rightarrow c B \mid c$$
- **Intuition:** Variable $A$ enforces the strict balance between $a$ and $b$, while variable $B$ independently generates the suffix of $c$'s.

---

Pattern 4: Multiple Paired Nested Blocks ($L = \{a^n b^n c^m d^m \mid n, m \ge 1\}$)

- **Grammar:** $$S \rightarrow A B$$ $$A \rightarrow a A b \mid ab$$ $$B \rightarrow c B d \mid cd$$
- **Intuition:** Two distinct pairs of balanced brackets/tokens operating sequentially.

---

3. The Chomsky Hierarchy: Structural Grammar Classifications

Every formal grammar belongs to a level within the Chomsky Hierarchy, distinguished strictly by the mathematical form of its productions $\alpha \rightarrow \beta$:

```
       +------------------------------------------------------------------+
       | Type 0: Unrestricted Grammar (Turing Machine)                    |
       |   alpha -> beta (alpha contains at least one non-terminal)       |
       |   +----------------------------------------------------------+   |
       |   | Type 1: Context-Sensitive Grammar (LBA)                  |   |
       |   |   alpha -> beta where |alpha| <= |beta|                  |   |
       |   |   +--------------------------------------------------+   |   |
       |   |   | Type 2: Context-Free Grammar (Pushdown Auto.)   |   |   |
       |   |   |   A -> alpha (A in V, alpha in (V U T)*)         |   |   |
       |   |   |   +------------------------------------------+   |   |   |
       |   |   |   | Type 3: Regular Grammar (Finite Auto.)   |   |   |   |
       |   |   |   |   A -> wB | w  OR  A -> Bw | w           |   |   |   |
       |   |   |   +------------------------------------------+   |   |   |
       |   |   +--------------------------------------------------+   |   |
       |   +----------------------------------------------------------+   |
       +------------------------------------------------------------------+
```

|Type|Grammar Class|Production Form ($\alpha \rightarrow \beta$)|Automaton|Compiler Phase|
|---|---|---|---|---|
|**Type 3**|**Regular Grammar**|Right-Linear: $A \rightarrow wB \mid w$ Left-Linear: $A \rightarrow Bw \mid w$|Finite Automaton (DFA/NFA)|**Lexical Analyzer** (Token recognition)|
|**Type 2**|**Context-Free Grammar**|$A \rightarrow \alpha$, where $A \in V$ and $\alpha \in (V \cup T)^*$|Pushdown Automaton (PDA)|**Syntax Analyzer** (Parsing)|
|**Type 1**|**Context-Sensitive Grammar**|$\alpha \rightarrow \beta$, where \(|\alpha|\le|
|**Type 0**|**Unrestricted Grammar**|$\alpha \rightarrow \beta$, where $\alpha \ne \epsilon$ and $\alpha, \beta \in (V \cup T)^*$|Turing Machine (TM)|Full Algorithmic Computation|

Identifying Grammars: Edge Cases & Traps

1. **Right-Linear vs. Left-Linear Mixing:**
    - If a grammar contains both $A \rightarrow aB$ and $B \rightarrow Ca$, it is **not** Type 3; it is a **Type 2 (CFG)**. A regular grammar must be strictly right-linear throughout, or strictly left-linear throughout.
2. **Length Constraint Violation in Type 1:**
    - A production of the form $aA \rightarrow a$ has $|\alpha| = 2 > |\beta| = 1$. It violates the non-contracting condition $|\alpha| \le |\beta|$. Thus, it drops down to a **Type 0 (Unrestricted Grammar)**.

---

4. Ambiguity in Context-Free Grammars

4.1 Formal Definition of Ambiguity

A Context-Free Grammar $G$ is **ambiguous** if there exists at least one string $w \in L(G)$ for which any of the following equivalent conditions hold:

1. The string $w$ can be derived by **two or more distinct Parse Trees (Derivation Trees)**.
2. The string $w$ has **two or more distinct Leftmost Derivations (LMDs)**.
3. The string $w$ has **two or more distinct Rightmost Derivations (RMDs)**.

```
                         STRING: w in L(G)
                                 |
              +------------------+------------------+
              |                                     |
              v                                     v
       Parse Tree 1                          Parse Tree 2
      (Yields Meaning A)                    (Yields Meaning B)
              |                                     |
              +------------------+------------------+
                                 |
                                 v
                     [ AMBIGUOUS GRAMMAR ]
             (Compiler cannot determine semantic meaning!)
```

4.2 Why Ambiguity is Fatal to Compilers

A compiler uses the hierarchical structure of a parse tree to generate executable code:

- Interior nodes represent operations; subtree depth determines evaluation sequence.
- If a statement produces two distinct parse trees, the compiler has **two competing interpretations** of program logic, leading to non-deterministic runtime behavior.
- **Deterministic Parsers (LL, LR, LALR, SLR) require unambiguous grammars.** An ambiguous grammar introduces unresolvable conflicts in predictive and bottom-up parsing tables.

---

5. Proving Ambiguity: Step-by-Step Problem Walkthroughs

To prove a grammar is ambiguous, identify **a single witness string** that produces two different parse trees or two distinct Leftmost Derivations.

---

Problem 1: Classical Arithmetic Expression Ambiguity

**Grammar:** $$E \rightarrow E + E \mid E * E \mid n$$ **Target Witness String:** $n + n * n$ (or concrete input: `2 + 3 * 4`)

- **Derivation 1 (Leftmost Derivation):**
    1. $E \Rightarrow E * E$
    2. $\Rightarrow (E + E) * E$
    3. $\Rightarrow (n + E) * E$
    4. $\Rightarrow (n + n) * E$
    5. $\Rightarrow (n + n) * n$
    6. _Semantic Meaning:_ Evaluates `(2 + 3) * 4 = 20`. Addition is executed first because it is placed deeper in the tree.
- **Derivation 2 (Alternative Leftmost Derivation):**
    1. $E \Rightarrow E + E$
    2. $\Rightarrow n + E$
    3. $\Rightarrow n + (E * E)$
    4. $\Rightarrow n + (n * E)$
    5. $\Rightarrow n + (n * n)$
    6. _Semantic Meaning:_ Evaluates `2 + (3 * 4) = 14`. Multiplication is executed first.

```
       PARSE TREE 1 (Yield: 20)                 PARSE TREE 2 (Yield: 14)

                 E                                        E
               / | \                                    / | \
              E  *  E                                  E  +  E
            / | \   |                                  |   / | \
           E  +  E  n                                  n  E  *  E
           |     |                                        |     |
           n     n                                        n     n
```

- **Conclusion:** Two distinct parse trees exist for `n + n * n`. **The grammar is ambiguous.**

---

Problem 2: Balanced-Symbol Grammar

**Grammar:** $$S \rightarrow aSbS \mid bSaS \mid \epsilon$$ **Target Witness String:** `abab`

- **Tree 1 Construction:** Expand the first $S$ using $S \rightarrow aSbS$, and expand the second $S$ with $aSbS$: $$S \Rightarrow a \underline{S} b S \Rightarrow a \epsilon b \underline{S} \Rightarrow ab (a \underline{S} b S) \Rightarrow aba \epsilon b \underline{S} \Rightarrow abab$$
- **Tree 2 Construction:** Expand the outermost $S$ using $S \rightarrow aSbS$, but expand the nested first $S$ using $S \rightarrow bSaS$: $$S \Rightarrow a \underline{S} b S \Rightarrow a (b \underline{S} a S) b S \Rightarrow ab \epsilon a \underline{S} b S \Rightarrow aba \epsilon b \underline{S} \Rightarrow abab$$

```
          TREE 1 FOR 'abab'                        TREE 2 FOR 'abab'

                 S                                        S
             / /   \ \                                / /   \ \
            a S     b S                              a S     b S
              |     / | \ \                            |       |
              e    a  S  b S                         / | \ \   e
                      |    |                        b  S  a S
                      e    e                           |    |
                                                       e    e
```

- **Conclusion:** `abab` yields two distinct structural interpretations. **The grammar is ambiguous.**

---

Problem 3: Multi-Variable Interlocking Grammar

**Grammar:** $$S \rightarrow AB \mid BC$$ $$A \rightarrow BA \mid a$$ $$B \rightarrow CC \mid b$$ $$C \rightarrow AB \mid a$$ **Target Witness String:** `bab`

- **Derivation 1 (via** $S \rightarrow AB$**):** $$S \Rightarrow AB \Rightarrow (BA)B \Rightarrow (bA)B \Rightarrow (ba)B \Rightarrow bab$$
- **Derivation 2 (via** $S \rightarrow BC$**):** $$S \Rightarrow BC \Rightarrow bC \Rightarrow b(AB) \Rightarrow b(aB) \Rightarrow bab$$

```
          TREE 1 FOR 'bab'                         TREE 2 FOR 'bab'

                 S                                        S
                / \                                      / \
               A   B                                    B   C
              / \  |                                    |  / \
             B   A b                                    b A   B
             |   |                                        |   |
             b   a                                        a   b
```

- **Conclusion:** The string `bab` has two distinct derivation trees. **The grammar is ambiguous.**

---

Problem 4: Competing Recursive Branches

**Grammar:** $$S \rightarrow Aa \mid Sa \mid d$$ $$A \rightarrow Ab \mid Sb \mid d$$ **Target Witness String:** `da`

- **Parse Tree 1:** $$S \Rightarrow Aa \Rightarrow da$$
- **Parse Tree 2:** $$S \Rightarrow Sa \Rightarrow da$$
- **Conclusion:** The string `da` can be derived using two completely different root productions. **The grammar is ambiguous.**

---

Problem 5: The "Self-Concatenation" Trap

**Grammar:** $$S \rightarrow SS \mid \epsilon$$

- The empty string $\epsilon$ can be derived via $S \Rightarrow \epsilon$ in one step, or via $S \Rightarrow SS \Rightarrow \epsilon \epsilon = \epsilon$.
- Any grammar containing $S \rightarrow SS \mid \alpha$ where $\alpha$ can derive $\epsilon$ is **always ambiguous**.

---

6. Eliminating Ambiguity: Operator Precedence & Associativity

To disambiguate arithmetic expression grammars, convert programmer intent regarding **precedence** and **associativity** into structural grammar rules.

6.1 The Two Fundamental Principles of Grammar Engineering

```
+-------------------------------------------------------------------------+
| 1. PRECEDENCE RULE:                                                     |
|    "Lower in the Grammar Hierarchy = Lower in the Parse Tree =          |
|     Evaluated First = HIGHER OPERATOR PRECEDENCE."                      |
+-------------------------------------------------------------------------+
| 2. ASSOCIATIVITY RULE:                                                  |
|    - LEFT-ASSOCIATIVE operators require LEFT-RECURSIVE productions:     |
|      A -> A op B | B                                                    |
|    - RIGHT-ASSOCIATIVE operators require RIGHT-RECURSIVE productions:   |
|      A -> B op A | B                                                    |
+-------------------------------------------------------------------------+
```

---

6.2 Transforming the Expression Grammar

**Target Requirements:**

- Multiplication (`*`) has higher precedence than addition (`+`).
- Both `+` and `*` are **left-associative**.

**Step-by-step Transformation:**

1. **Level 1 (Lowest Precedence - Addition** **+****):** Create the start variable $E$ (Expression). Make it left-recursive for `+`: $$E \rightarrow E + T \mid T$$
2. **Level 2 (Higher Precedence - Multiplication** *******):** Introduce variable $T$ (Term). Make it left-recursive for `*`: $$T \rightarrow T * F \mid F$$
3. **Level 3 (Highest Precedence - Atomic Operands & Grouping):** Introduce variable $F$ (Factor). Produces atomic identifiers or parenthesized expressions that restart the hierarchy at $E$: $$F \rightarrow (E) \mid id \mid a$$

**The Resulting Unambiguous Grammar:** $$E \rightarrow E + T \mid T$$ $$T \rightarrow T * F \mid F$$ $$F \rightarrow (E) \mid id$$

```
       PARSE TREE FOR "id + id * id" IN THE UNAMBIGUOUS GRAMMAR:

                              E
                            / | \
                           E  +  T
                           |   / | \
                           T  T  *  F
                           |  |     |
                           F  F    id
                           |  |
                          id id

   Note: T * F is forced into a deeper subtree than E + T.
   Therefore, multiplication MUST be reduced before addition!
```

---

6.3 Enforcing Right-Associativity (e.g., Exponentiation `^`)

If an operator is right-associative (such as `2 ^ 3 ^ 4` evaluated as `2 ^ (3 ^ 4)`):

- Use **right-recursion**: $$E \rightarrow T \uparrow E \mid T$$ $$T \rightarrow id$$

```
       PARSE TREE FOR "id ^ id ^ id" (Right-Associative):

                              E
                            / | \
                           T  ^  E
                           |   / | \
                          id  T  ^  E
                              |     |
                             id     T
                                    |
                                   id

   Note: The tree grows downward to the right!
```

---

6.4 Operator Grammar Analysis Walkthrough

Given the grammar: $$A \rightarrow B \oplus A \mid B$$ $$B \rightarrow B \ \& \ C \mid C$$ $$C \rightarrow D \ @ \ C \mid D$$ $$D \rightarrow a$$

**Analyzing Precedence and Associativity:**

- **Precedence:**
    - $A$ expands to $\oplus$ (highest in grammar $\rightarrow$ lowest precedence).
    - $B$ expands to $\&$ (middle in grammar $\rightarrow$ intermediate precedence).
    - $C$ expands to $@$ (lowest in grammar $\rightarrow$ **highest precedence**).
    - **Hierarchy:** Precedence of $@ > \& > \oplus$.
- **Associativity:**
    - $A \rightarrow B \oplus A$ is right-recursive $\rightarrow$ $\oplus$ **is right-associative**.
    - $B \rightarrow B \ \& \ C$ is left-recursive $\rightarrow$ $\&$ **is left-associative**.
    - $C \rightarrow D \ @ \ C$ is right-recursive $\rightarrow$ $@$ **is right-associative**.

---

7. Theoretical Limits & Decidability of Ambiguity

```
                          UNDECIDABILITY PROPERTIES
                                     |
         +---------------------------+---------------------------+
         |                                                       |
         v                                                       v
[Checking Ambiguity]                                   [Removing Ambiguity]
Given an arbitrary CFG:                                Given an arbitrary CFG:
"Is this grammar ambiguous?"                           "Construct an equivalent
=> UNDECIDABLE                                          unambiguous grammar"
(No algorithm exists!)                                 => UNDECIDABLE
```

7.1 Key Decidability Results

1. **Ambiguity Problem for CFGs:** Given an arbitrary CFG $G$, determining whether $G$ is ambiguous is **undecidable** (proven via reduction from the Post Correspondence Problem).
2. **Ambiguity Removal:** Given an ambiguous CFG, there is **no algorithm** that can convert it into an equivalent unambiguous CFG in the general case.
3. **Equivalence of CFGs:** Given two arbitrary CFGs $G_1$ and $G_2$, checking if $L(G_1) = L(G_2)$ is **undecidable**.

7.2 Inherently Ambiguous Languages

- A Context-Free Language $L$ is termed **Inherently Ambiguous** if **every possible CFG** that generates $L$ is ambiguous.
- For such languages, ambiguity is a property of the language itself, not just a flaw in grammar design.
- **Classic Example:** $$L = \{a^i b^j c^k \mid i = j \text{ or } j = k; \quad i, j, k \ge 1\}$$
    - Any grammar generating this language must provide derivations for strings where $i = j$ and derivations for strings where $j = k$.
    - Any string where $i = j = k$ (e.g., $a^n b^n c^n$) can be parsed via both paths, generating two distinct parse trees in every valid CFG.

---

8. Cross-Hierarchy Truth Matrix: CFGs, DCFLs & Parser Compatibility

The relationships between language classes, grammar properties, and parser capabilities are common points of confusion:

```
    +-------------------------------------------------------------------+
    | Context-Free Languages (CFL)                                      |
    |   +-----------------------------------------------------------+   |
    |   | Deterministic CFLs (DCFL)                                 |   |
    |   |   +---------------------------------------------------+   |   |
    |   |   | Parsed by CLR(1) / LR(1)                          |   |   |
    |   |   |   +-------------------------------------------+   |   |   |
    |   |   |   | Parsed by LALR(1)                         |   |   |   |
    |   |   |   |   +-----------------------------------+   |   |   |   |
    |   |   |   |   | Parsed by SLR(1)                  |   |   |   |   |
    |   |   |   |   |   +---------------------------+   |   |   |   |   |
    |   |   |   |   |   | Parsed by LR(0)           |   |   |   |   |   |
    |   |   |   |   |   +---------------------------+   |   |   |   |   |
    |   |   |   |   +-----------------------------------+   |   |   |   |
    |   |   |   +-------------------------------------------+   |   |   |
    |   |   +---------------------------------------------------+   |   |
    |   +-----------------------------------------------------------+   |
    +-------------------------------------------------------------------+
```

Critical Theoretical Assertions

1. **Every CLR(1) grammar is unambiguous:** **TRUE.** If a grammar were ambiguous, at least one state in its CLR(1) table would have multiple actions (Shift/Reduce or Reduce/Reduce conflicts), which violates the definition of a CLR(1) parser.
2. **Every unambiguous grammar is CLR(1):** **FALSE.** Some unambiguous grammars require lookahead $k > 1$, while others are not deterministic at all (e.g., unambiguous grammars generating non-deterministic CFLs).
3. **If a CFG is unambiguous, the language must be a DCFL:** **FALSE.** _Counterexample:_ The language of even-length palindromes $L = \{w w^R \mid w \in \{a, b\}^*\}$ is a well-known non-deterministic CFL (cannot be accepted by any DPDA). However, it is generated by the CFG: $$S \rightarrow a S a \mid b S b \mid \epsilon$$ This grammar is **completely unambiguous**, yet the language is **not** a DCFL.
4. **Every CFG corresponding to a DCFL must be unambiguous:** **FALSE.** A language that is a DCFL can still be generated by an ambiguous grammar. _Example:_ The language $a^*$ is regular (and therefore a DCFL), but the grammar $S \rightarrow S S \mid a \mid \epsilon$ is highly ambiguous.
5. **Can ANY standard LR or LL parser parse an ambiguous grammar?** **NO.** An ambiguous grammar can never be LL(k), LR(0), SLR(1), LALR(1), or CLR(1). _(Special exception: Operator Precedence Parsing can parse certain ambiguous expression grammars when augmented with explicit precedence and associativity tables)._

---

9. Comparative Summary of Concepts

|Concept|Key Property|Mechanism / Test|Significance in Compilers|
|---|---|---|---|
|**Ambiguous CFG**|Multiple parse trees for at least one string.|Find witness string with 2 distinct LMDs/RMDs.|Causes non-deterministic code generation; breaks table-driven parsers.|
|**Unambiguous CFG**|Exactly one parse tree for every valid string.|Stratify grammar by operator precedence and associativity.|Required for deterministic parsing (LL and LR).|
|**Inherently Ambiguous Language**|Every possible CFG generating the language is ambiguous.|Formal language property (e.g., overlapping independent conditions).|Cannot be parsed deterministically by standard CFG-based techniques.|
|**Precedence Encoding**|Depth in tree controls operation order.|Place higher precedence operators further from the start symbol.|Ensures operations like `*` evaluate before `+`.|
|**Associativity Encoding**|Tree growth direction controls grouping.|Left recursion for left-associative; right recursion for right-associative.|Ensures left-to-right evaluation of equal-precedence operators.|

---

10. Exam Traps, Fallacies & Revision Checklist

```
                              EXAM TRAP ALERT
                                     |
     +-------------------------------+-------------------------------+
     |                               |                               |
     v                               v                               v
[LMD vs RMD]               [Ambiguity & Language]        [Checking Ambiguity]
Having both LMD and RMD    Unambiguous grammar != DCFL!  "Write an algorithm to
does NOT mean ambiguous!   (e.g., ww^R is non-DCFL       detect ambiguity" is an
Must have 2 LMDs.          yet has an unambiguous CFG)   IMPOSSIBLE question (Undecidable!)
```

1. **The LMD / RMD Confusion:**
    - **Trap:** A student finds one Leftmost Derivation and one Rightmost Derivation for a string, sees they look different, and claims the grammar is ambiguous.
    - **Correction:** That is false! Every non-trivial unambiguous grammar has different LMDs and RMDs for the same string because one replaces variables from the left and the other from the right. Ambiguity requires **two different LMDs** (or two different RMDs, or two different parse trees).
2. **The "Multiple Parse Trees" Misunderstanding:**
    - If a string does not belong to the language (syntax error), it has zero parse trees. This does not make the grammar ambiguous. Ambiguity requires $\ge 2$ trees for a valid string.
3. **Decidability Questions:**
    - Whenever an exam question asks: _"Which algorithm decides whether an arbitrary CFG is ambiguous?"_ the answer is **None — the problem is Undecidable**.
4. **Parser Classification Shortcut:**
    - If an exam gives you a grammar and asks whether it is LR(0), SLR(1), or LL(1), **first test if the grammar is ambiguous**.
    - If you spot an ambiguous construct like $E \rightarrow E + E$ or $S \rightarrow SS$, you can immediately eliminate LR(0), SLR(1), LALR(1), CLR(1), and LL(1) without constructing states or tables.