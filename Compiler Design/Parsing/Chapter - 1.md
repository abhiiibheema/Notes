1. High-Level Compiler Architecture & Front-End Phases

A compiler is a language translator that converts a high-level source program into an equivalent low-level target assembly or machine language program. The execution pipeline is divided into distinct sequential phases, each transforming the representation of the source program.

```
                 +-----------------------+
                 |  High-Level Language  |
                 +-----------------------+
                             |
                             v
                 +-----------------------+
                 |    Lexical Analyzer   | <----+
                 +-----------------------+      |
                             | (Tokens)         |
                             v                  |
                 +-----------------------+      |
                 |    Syntax Analyzer    |      |
                 +-----------------------+      |
                             | (Parse Tree)     |
                             v                  |   Symbol Table
                 +-----------------------+      |       and
                 |   Semantic Analyzer   | <----+  Error Handling
                 +-----------------------+      |   (Accessible
                             |                  |    by all
                             v                  |    phases)
                 +-----------------------+      |
                 | Intermediate Code Gen |      |
                 +-----------------------+      |
                             | (3-Address Code) |
                             v                  |
                 +-----------------------+      |
                 |     Code Optimizer    |      |
                 +-----------------------+      |
                             |                  |
                             v                  |
                 +-----------------------+      |
                 | Target Code Generator | <----+
                 +-----------------------+
                             |
                             v
                 +-----------------------+
                 |   Assembly/Machine    |
                 +-----------------------+
```

Phase Breakdown & Roles

1. **Lexical Analyzer (Scanner):** Reads the raw character stream of the source program and groups valid character sequences into logical units called **tokens**. Strips comments and whitespace.
2. **Syntax Analyzer (Parser):** Takes the sequence of tokens from the lexer and verifies whether it conforms to the structural rules specified by a **Context-Free Grammar (CFG)**. Produces a hierarchical **Parse Tree**.
3. **Semantic Analyzer:** Checks for semantic consistency (e.g., type checking, type compatibility, scope resolution, array bound verification).
4. **Intermediate Code Generator (ICG):** Translates the verified parse tree into an intermediate, machine-independent low-level representation such as Three-Address Code (TAC), quadruples, or triples.
5. **Code Optimizer:** Transforms intermediate code to improve execution speed and reduce memory consumption without altering program semantics.
6. **Target Code Generator:** Translates the optimized intermediate code into target assembly code or machine code for a specific computer architecture.

**Global Data Structures:**

- **Symbol Table:** Maintains variable and function attributes (names, types, scope, memory locations) across all phases.
- **Error Handling Routine:** Detects, flags, and attempts recovery from errors at each individual phase.

---

2. Lexical Analysis (Scanning)

2.1 Formal Definitions

- **Token:** An abstract category or sequence of characters treated as a single logical entity by the compiler.
- **Lexeme:** The actual concrete character sequence in the source code matching the pattern of a token.
- **Pattern:** The formal rule (typically specified using regular expressions) that defines which lexemes constitute a valid token.

2.2 Classification of Tokens

Tokens in typical programming languages (such as C) fall into five distinct categories:

|Category|Description|Examples|
|---|---|---|
|**Identifiers**|User-defined names for variables, functions, and arrays.|`main`, `x`, `sum`, `avg123`, `function1`3|
|**Keywords**|Reserved words possessing predefined syntactic meanings.|`int`, `float`, `char`, `if`, `else`, `return`9|
|**Operators**|Arithmetic, relational, logical, and assignment operations.|`+`, `-`, `*`, `/`, `=`, `==`, `<`, `>`, `++`3|
|**Special Symbols**|Delimiters and punctuation marks.|`(`, `)`, `{`, `}`, `[`, `]`, `,`, `;`312|
|**Constants**|Fixed literal values.|`100`, `20.6`, `'a'`, `"compiler"`15|

```
                       +-------------------+
                       |      TOKENS       |
                       +-------------------+
                                 |
         +-----------+-----------+-----------+-----------+
         |           |           |           |           |
         v           v           v           v           v
    Identifiers   Keywords   Operators   Special     Constants
                                         Symbols
```

---

2.3 Lexer Operational Mechanics & Identifier DFA

Identifiers are formally recognized using a Deterministic Finite Automaton (DFA):

- **Rule 1:** Must begin with an alphabet letter (`[a-zA-Z]`).
- **Rule 2:** May be followed by any sequence of letters or digits (`[a-zA-Z0-9]*`).
- **Rule 3:** Keywords cannot be used as valid identifier names.
- **Rule 4:** Special characters (such as `$`, `@`) are strictly prohibited in standard identifiers.

```
                     letter
      [Start] ------> ( State 0 )
                          |
                          | letter
                          v
         +------------> (( State 1 )) <---+
         |                |     |         |
         |  letter, digit |     +---------+
         +----------------+
                          |
                          | Other (delimiter/space/operator)
                          v
                    (( State 2 )) [Accept Token]
```

---

2.4 Categories of Constants

1. **Integer Constants:** Unbroken sequences of digits (e.g., `100`, `200`).
2. **Real / Floating-Point Constants:** Digits separated by a decimal point (e.g., `10.5`, `5.85`, `20.6`).
3. **Character Constants:** Single characters enclosed within single quotes (e.g., `'a'`, `'e'`).
4. **String Constants:** Sequences of arbitrary characters enclosed in double quotes (e.g., `"compiler"`, `"gate"`, `"%d%d"`).

---

2.5 Crucial Token-Counting Rules & Pitfalls

1. String Literals

Any string enclosed in double quotes—regardless of what it contains (spaces, format specifiers, punctuation)—is treated as **one single constant token**.

- _Example:_ `printf("%d%d", x, y);`
    - Tokens: `printf`, `(`, `"%d%d"`, `,`, `x`, `,`, `y`, `)`, `;` $\rightarrow$ **9 tokens**.

2. Comments

All comments (both multi-line `/* ... */` and single-line `// ...`) are completely stripped by the lexical analyzer and generate **zero (0) tokens**.

3. Multi-character Operators

Compound operators count as a single token under the **Longest Match Rule (Maximal Munch)**.

- `==` is **1 relational operator token**, NOT two assignment tokens.
- `++` is **1 increment operator token**, NOT two addition operators.
- However, consecutive distinct operators without spaces, such as `=+` or `*+`, are tokenized into separate tokens: `=` followed by `+`, or `*` followed by `+`.

4. Delimiters and Paired Brackets

Opening and closing parentheses `(` and `)`, braces `{` and `}`, and brackets `[` and `]` are counted **individually as distinct tokens**.

---

2.6 Lexical Errors vs. Later Stage Errors

A **Lexical Error** occurs when the lexical analyzer encounters a sequence of characters that cannot be mapped to any predefined token pattern (e.g., unknown symbols, malformed tokens).

```
+------------------------------------+--------------------------+
| Statement                          | Error Classification     |
+------------------------------------+--------------------------+
| int 1xyz;                          | Lexical Error            |
| (Identifier begins with a digit)   | (Violates Token Pattern) |
+------------------------------------+--------------------------+
| int a$b;                           | Lexical Error            |
| (Illegal symbol '$' in identifier) | (Unrecognized Symbol)    |
+------------------------------------+--------------------------+
| int a = "hello";                   | Semantic Error           |
| (Type mismatch: string to int)     | (Valid Lexical Tokens)   |
+------------------------------------+--------------------------+
| int b = 5.89;                      | Semantic Warning/Error   |
| (Type truncation: float to int)    | (Valid Lexical Tokens)   |
+------------------------------------+--------------------------+
| a = b; + c;                        | Syntax Error             |
| (Invalid grammatical structure)    | (Valid Lexical Tokens)   |
+------------------------------------+--------------------------+
```

- **Core Takeaway:** Type mismatches and illegal expressions containing valid characters are **not** lexical errors. The lexer successfully generates valid tokens for them; detection is deferred to the parser or semantic analyzer.

---

3. Worked Token-Counting Questions

Problem 1: Basic Tokenization

**Statement:**

```
int a = "compiler";
```

- **Step-by-step breakdown:**
    1. `int` (Keyword)
    2. `a` (Identifier)
    3. `=` (Assignment Operator)
    4. `"compiler"` (String Constant)
    5. `;` (Special Symbol / Semicolon)
- **Total Tokens:** **5**.

---

Problem 2: Mixed Arithmetic and String Constant

**Statement:**

```
int a = 20 + "gate";
```

- **Step-by-step breakdown:**
    1. `int`
    2. `a`
    3. `=`
    4. `20` (Integer Constant)
    5. `+` (Arithmetic Operator)
    6. `"gate"` (String Constant)
    7. `;`
- **Total Tokens:** **7**.

---

Problem 3: Relational Condition Statement

**Statement:**

```
if (z == a) function1(10);
```

- **Step-by-step breakdown:**
    1. `if`
    2. `(`
    3. `z`
    4. `==` (Single Relational Operator Token)
    5. `a`
    6. `)`
    7. `function1` (Identifier)
    8. `(`
    9. `10` (Constant)
    10. `)`
    11. `;`
- **Total Tokens:** **11**.

---

Problem 4: Complete Program Block with Comments

**Program Segment:**

```
int main() {
    /* finding maximum element out of a & b */
    int a, b, max;
    a = 10; b = 20;
    if (a < b)
        max = b;
    else
        max = a;
    return (max);
}
```

- **Detailed Token Count:**
    - Line 1: `int` (1), `main` (2), `(` (3), `)` (4), `{` (5)
    - Line 2: `/* ... */` $\rightarrow$ **0 tokens (Comment removed)**
    - Line 3: `int` (6), `a` (7), `,` (8), `b` (9), `,` (10), `max` (11), `;` (12)
    - Line 4: `a` (13), `=` (14), `10` (15), `;` (16), `b` (17), `=` (18), `20` (19), `;` (20)
    - Line 5: `if` (21), `(` (22), `a` (23), `<` (24), `b` (25), `)` (26)
    - Line 6: `max` (27), `=` (28), `b` (29), `;` (30)
    - Line 7: `else` (31)
    - Line 8: `max` (32), `=` (33), `a` (34), `;` (35)
    - Line 9: `return` (36), `(` (37), `max` (38), `)` (39), `;` (40)
    - Line 10: `}` (41)
- **Total Tokens:** **41**.

---

Problem 5: Longest Match Prefix Principle (Maximal Munch)

**Setup:** A compiler uses the following patterns for tokens $S_1, S_2, S_3$ over $\Sigma = \{a, b, c\}$ where $x^\#$ denotes 0 or 1 occurrence of $x$ ($x \mid \epsilon$):

- $S_1: b^\# (b \mid a)^* c$
- $S_2: c^\# (c \mid b)^* a$
- $S_3: a^\# (b \mid c)^* b$

**Input String:** `abbbccccba`

- **Step 1: First Token Match**
    - Find the longest prefix of `abbbccccba` matching $S_1, S_2,$ or $S_3$.
    - Pattern $S_3$ starts with optional $a$, follows with any sequence of $b$ and $c$, and ends strictly in $b$.
    - Prefix `abbb` ends in $b$ and matches $S_3$.
    - Can it extend further?
        - `abbbc` ends in $c$ (fails $S_3$).
        - `abbbcccc` ends in $c$ (fails $S_3$).
        - `abbbccccb` matches $a^\# (b \mid c)^* b$! Length = .
    - Does `abbbccccba` match? Ends in $a$, which cannot match $S_3$ (must end in $b$), nor $S_1$ (must end in $c$). Does it match $S_2$? $S_2$ can end in $a$, but it starts with $c^\# (c \mid b)^*$, meaning it cannot contain an $a$ in its middle portion. Thus the entire string cannot match $S_2$.
    - Therefore, the longest matching prefix is `abbbccccb`, which matches $S_3$.
- **Step 2: Second Token Match**
    - Remaining unparsed string: `a`.
    - Looking at $S_2$: $c^\# (c \mid b)^* a$.
    - For $c^\# = \epsilon$ and $(c \mid b)^* = \epsilon$, the expression reduces to `a`.
    - Hence, `a` matches $S_2$.
- **Resulting Token Stream:** $S_3, S_2$.

---

4. Syntax Analysis & The Role of the Parser

4.1 Foundational Concepts

- **Syntax:** The formal structural arrangement of program statements according to grammatical rules.
- **Parsing:** The algorithmic process of determining whether a given linear sequence of tokens belongs to the formal language defined by a grammar.
- **Syntax Analyzer (Parser):** Takes a token sequence as input, validates it against a CFG, and builds a **Parse Tree**. If the token stream violates grammar rules, it issues a **Syntax Error**.

```
                     +------------------+
                     |   Token Stream   |
                     +------------------+
                               |
                               v
                     +------------------+
   CFG Rules ------> |      PARSER      |
                     +------------------+
                               |
                 +-------------+-------------+
                 |                           |
                 v                           v
        [Valid Membership]           [Invalid Syntax]
                 |                           |
                 v                           v
          (( Parse Tree ))          (( Syntax Error ))
```

4.2 Why Finite Automata Fail for Syntax Analysis

- **Theoretical Limitation:** Lexical analysis is implemented via **Finite Automata (FA)**, which represent **Regular Languages**.
- A Finite Automaton has finite memory (states) and cannot count arbitrary quantities; it can only count modulo $k$.
- Programming languages feature deeply nested, recursive structures—such as nested parentheses `(( ... ))`, nested blocks `{ { ... } }`, matching `if-else` statements, and recursively defined arithmetic expressions.
- Recognizing nested structures requires tracking unbounded matching pairs ($a^n b^n$), which requires stack memory.
- Therefore, parsers are modeled as **Pushdown Automata (PDA)**, specifically **Deterministic Pushdown Automata (DPDA)** for unambiguous, efficient deterministic compilation.

---

5. Formal Grammars & Derivations

5.1 Formal Definition of a Grammar

A formal grammar $G$ is defined as a 4-tuple: $$G = (V, T, P, S) \quad \text{or} \quad G = (N, T, P, S)$$

- $V$ **(or** $N$**):** Finite non-empty set of **Non-terminals / Variables** (syntactic categories, uppercase: $S, A, B, C$).
- $T$ **(or** $\Sigma$**):** Finite non-empty set of **Terminals** (tokens/characters of the language, lowercase: $a, b, c$, symbols: $+$, $*$, `;`). ($V \cap T = \emptyset$).
- $P$**:** Finite set of **Production Rules** of the form $\alpha \rightarrow \beta$, dictating how syntactic variables are expanded.
- $S$**:** The **Start Symbol** ($S \in V$), which serves as the root of all derivations.

5.2 Derivations

A **derivation** is the step-by-step substitution process that starts from the start symbol $S$ and repeatedly replaces non-terminals with the right-hand side (RHS) of appropriate production rules until the string consists solely of terminals.

1. Leftmost Derivation (LMD)

At every substitution step, the **leftmost non-terminal** in the sentential form is replaced.

- _Engineered for:_ **Top-Down Parsers**.

2. Rightmost Derivation (RMD)

At every substitution step, the **rightmost non-terminal** in the sentential form is replaced.

- Also known as the **Canonical Derivation**.
- _Engineered for:_ **Bottom-Up Parsers**, which construct parse trees in the **reverse order of a Rightmost Derivation**.

---

5.3 Comparative Trace: LMD vs. RMD

**Grammar:**

1. $S \rightarrow ABC$
2. $A \rightarrow a$
3. $B \rightarrow b$
4. $C \rightarrow d$

**Target String:** `abd`

```
+-----------------------------------+------------------------------------+
| Leftmost Derivation (LMD)         | Rightmost Derivation (RMD)         |
+-----------------------------------+------------------------------------+
| S                                 | S                                  |
| => ABC    [Expand leftmost: A]    | => ABC    [Expand rightmost: C]    |
| => aBC    [Expand leftmost: B]    | => ABd    [Expand rightmost: B]    |
| => abd    [Expand leftmost: C]    | => Abd    [Expand rightmost: A]    |
| => abd    (Completed)             | => abd    (Completed)              |
+-----------------------------------+------------------------------------+
```

---

6. Parse Trees (Derivation Trees)

A **Parse Tree** is the graphical representation of a derivation.

```
                     S  <-- Root (Start Symbol)
                   / | \
                  /  |  \
                 A   B   C  <-- Interior Nodes (Non-terminals)
                 |   |   |
                 a   b   d  <-- Leaf Nodes (Terminals)
```

Properties of Parse Trees

- **Root Node:** Must be labeled with the grammar's start symbol $S$.
- **Interior Nodes:** Must be labeled with non-terminal symbols ($V$).
- **Leaf Nodes:** Labeled with terminal symbols ($T$) or $\epsilon$.
- **Yield of the Tree:** The string obtained by concatenating all leaf nodes read strictly **from left to right**. The yield represents the valid derived sentence of the grammar.

---

7. Grammar Construction & Language Identification Patterns

```
                                  RECURSIVE GRAMMAR PATTERNS
                                               |
             +---------------------------------+---------------------------------+
             |                                 |                                 |
             v                                 v                                 v
      Balanced / Nested              Independent Blocks                 Prefix / Suffix
       (Single Variable)             (Multiple Variables)               (Chained Counts)
   S -> a S b | ab                   S -> A B                           S -> A B
   => L = { a^n b^n | n >= 1 }       A -> a A b | ab                    A -> a A | e   (a^n, n>=0)
                                     B -> c B d | cd                    B -> b B | bb  (b^m, m>=2)
                                     => L = { a^n b^n c^m d^m }         => L = { a^n b^m }
```

Pattern 1: Equal Power Balancing ($a^n b^n$)

- **Grammar:** $$S \rightarrow aSb \mid ab$$
- **Analysis:**
    - Base case ($n = 1$): $S \Rightarrow ab$.
    - Recursive step ($n = 2$): $S \Rightarrow aSb \Rightarrow a(ab)b = a^2b^2$.
    - Recursive step ($n = 3$): $S \Rightarrow aSb \Rightarrow a(aSb)b \Rightarrow a^2(ab)b^2 = a^3b^3$.
- **Generated Language:** $L = \{ a^n b^n \mid n \ge 1 \}$.
- _Variation:_ If $S \rightarrow aSb \mid \epsilon$, the base case yields $\epsilon$, generating $L = \{ a^n b^n \mid n \ge 0 \}$.

---

Pattern 2: Independent Nested Blocks ($a^n b^n c^m d^m$)

- **Grammar:** $$S \rightarrow AB$$ $$A \rightarrow aAb \mid ab$$ $$B \rightarrow cBd \mid cd$$
- **Analysis:**
    - Non-terminal $A$ recursively generates balanced $a$'s and $b$'s: $\{ a^n b^n \mid n \ge 1 \}$.
    - Non-terminal $B$ independently generates balanced $c$'s and $d$'s: $\{ c^m d^m \mid m \ge 1 \}$.
    - Production $S \rightarrow AB$ concatenates the two independent languages.
- **Generated Language:** $L = \{ a^n b^n c^m d^m \mid n, m \ge 1 \}$.

---

Pattern 3: Unbalanced Concatenation with Minimum Bounds

- **Grammar:** $$S \rightarrow AB$$ $$A \rightarrow aA \mid \epsilon$$ $$B \rightarrow bB \mid bb$$
- **Analysis:**
    - Production $A \rightarrow aA \mid \epsilon$ generates any number of $a$'s (including zero): $\{ a^n \mid n \ge 0 \}$.
    - Production $B \rightarrow bB \mid bb$ has base case $bb$, meaning the minimum number of $b$'s generated is 23738. Successive recursive applications add one $b$ at a time: $\{ b^m \mid m \ge 2 \}$.
- **Generated Language:** $L = \{ a^n b^m \mid n \ge 0, m \ge 2 \}$.

---

Pattern 4: Programming Language Variable Declaration Grammar

- **Grammar:** $$S \rightarrow T \; D ;$$ $$T \rightarrow \text{int} \mid \text{float}$$ $$D \rightarrow I, D \mid I$$ $$I \rightarrow a \mid b \mid c \mid \dots \mid z$$
- **Syntactic Analysis:**
    - Derives standard declaration statements such as `int a, b;` or `float c, d, e;`.
    - $T$ acts as the type specifier.
    - $D$ implements a right-recursive comma-separated list of identifier tokens.
    - $I$ defines the allowable identifier single-letter terminals.

---

8. The Chomsky Hierarchy & Compiler Alignment

All formal grammars are classified into four hierarchical classes defined by Noam Chomsky. Each type imposes specific structural constraints on its production rules ($\alpha \rightarrow \beta$) and maps directly to an automaton class and compiler phase:

```
      +--------------------------------------------------------------+
      | Type 0: Unrestricted Grammars (Turing Machine)               |
      |   +------------------------------------------------------+   |
      |   | Type 1: Context-Sensitive Grammars (LBA)             |   |
      |   |   +----------------------------------------------+   |   |
      |   |   | Type 2: Context-Free Grammars (PDA)          |   |   |
      |   |   |   +--------------------------------------+   |   |   |
      |   |   |   | Type 3: Regular Grammars (DFA / NFA) |   |   |   |
      |   |   |   +--------------------------------------+   |   |   |
      |   |   +----------------------------------------------+   |   |
      |   +------------------------------------------------------+   |
      +--------------------------------------------------------------+
```

|Type|Grammar Class|Production Form ($\alpha \rightarrow \beta$)|Abstract Machine|Compiler Phase|
|---|---|---|---|---|
|**Type 3**|**Regular Grammar**|$A \rightarrow wB \mid w$ (Right-Linear) or $A \rightarrow Bw \mid w$ (Left-Linear)|Finite Automaton (FA)|**Lexical Analysis**|
|**Type 2**|**Context-Free Grammar (CFG)**|$A \rightarrow \alpha$, where $A \in V$ and $\alpha \in (V \cup T)^*$|Pushdown Automaton (PDA)|**Syntax Analysis (Parsing)**|
|**Type 1**|**Context-Sensitive Grammar (CSG)**|$\alpha \rightarrow \beta$, where \(|\alpha|\le|
|**Type 0**|**Unrestricted Grammar**|$\alpha \rightarrow \beta$, where $\alpha, \beta \in (V \cup T)^*$ and $\alpha \ne \epsilon$|Turing Machine (TM)|Full Computability|

---

9. Systematic Comparison: Top-Down vs. Bottom-Up Parsing

Modern syntax analyzers are broadly classified based on how they construct the parse tree:

|Comparison Dimension|Top-Down Parsing|Bottom-Up Parsing|
|---|---|---|
|**Construction Direction**|Starts at root ($S$) and builds downward toward leaves.|Starts at leaves (tokens) and works upward to root ($S$).|
|**Derivation Basis**|Traces **Leftmost Derivation (LMD)**.|Traces **Rightmost Derivation in Reverse (RMD in reverse)**.|
|**Core Operation**|Non-terminal expansion via production prediction.|Shift symbols onto stack and **Reduce** handles.|
|**Decision Mechanism**|Lookahead evaluation to pick production.|**Handle Detection** using LR item DFA states.|
|**Left Recursion Handling**|**Cannot** handle Left Recursion (causes infinite loops).|Naturally handles Left Recursion without transformation.|
|**Common Parsers**|Recursive Descent, LL(1).|Operator Precedence, LR(0), SLR(1), LALR(1), CLR(1).|
|**Relative Power**|Less powerful (LL class is smaller than LR class).|More powerful; covers a broader subset of CFGs.|

---

10. Summary & Exam Traps

```
                              EXAM TRAPS & PITFALLS
                                        |
     +----------------------------------+----------------------------------+
     |                                  |                                  |
     v                                  v                                  v
[Comments & Strings]           [Operator Tokenizing]             [Error Categorization]
- Comments = 0 tokens          - '==' = 1 token (Relational)     - 'int a = "str";' is
- Anything in "..." = 1 token  - '=+' = 2 tokens (Assign + Add)    SEMANTIC, not lexical!
```

1. **Format Specifiers in Strings:**
    - Inside strings, formatting characters (`"%d %s %f"`) do **not** form separate tokens. The entire string literal is a single constant token.
2. **Comment Token Count:**
    - Comments are removed during lexical preprocessing. Never count characters or words inside `/* ... */` as tokens.
3. **Identifiers vs. Keywords:**
    - If a word matches a reserved keyword (`int`, `return`), it is tokenized as a **Keyword**, not an Identifier.
4. **Error Classification Rules:**
    - A statement like `char c = 25.5;` or `int x = "abc";` contains valid tokens. The lexer will process it with zero lexical errors. It is flagged later during semantic type checking.
5. **Derivation Order vs. Parsing:**
    - Top-down parsers produce a parse tree matching a **Leftmost Derivation**.
    - Bottom-up parsers produce a parse tree matching the **reverse of a Rightmost Derivation** (reductions occur at the rightmost available non-terminal handle).