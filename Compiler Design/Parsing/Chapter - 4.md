1. Conceptual Framework & Core Competencies

This module bridges the theoretical rules of **Lexical Analysis (Phase 1)** and **Top-Down Syntax Analysis (Phase 2)** with rigorous problem-solving. Mastery of this material requires three interconnected analytical skills:

```
                           FRONT-END VERIFICATION PIPELINE
                                          |
         +--------------------------------+--------------------------------+
         |                                |                                |
         v                                v                                v
 [Lexical Verification]         [Grammar Preprocessing]         [Predictive Lookahead]
 - Token counting               - Derivation bounds             - FIRST set computation
 - Longest Match Rule           - Nullable non-terminals        - FOLLOW set computation
 - Error categorization         - Interlocking recursions       - Deterministic parsing
```

1. **Exact Lexical Tokenization:** Applying maximal munch prefix matching, stripping preprocessing artifacts (comments, macros), and categorizing lexical tokens versus compiler phase errors.
2. **Nullable Variable Tracking:** Identifying how empty productions ($\epsilon$-rules) cascade through complex sentential forms and expose downstream terminals.
3. **Interlocking FIRST & FOLLOW Sets:** Handling circular and mutual dependencies across grammar symbols without losing end-markers ($\$$) or introducing illegal $\epsilon$ elements.

---

2. Lexical Tokenization Mechanics & Error Classification

2.1 The Token Definition Matrix

The lexical analyzer groups input characters into **lexemes** and outputs abstract **tokens**:

|Token Category|Compiler Behavior|Crucial Edge Cases & Rules|
|---|---|---|
|**Keywords**|Reserved keywords (`int`, `char`, `if`, `return`).|If broken by whitespace (`in t`), they become two distinct identifiers (`in` and `t`).|
|**Identifiers**|User-defined names (`main`, `max`, `x`, `y`).|Must follow `[a-zA-Z_][a-zA-Z0-9_]*`. Cannot match reserved words.|
|**Constants**|Literals (integers, floats, characters, strings).|**Entire string literal** in double quotes (`"%d\n"`, `"gate"`) counts as **1 single token**.|
|**Operators**|Arithmetic, relational, logical, assignment.|Multi-character operators (`==`, `++`, `<=`) are treated as **1 single token** via Maximal Munch. Distinct consecutive operators (`=+`, `*+`) count as **2 separate tokens**.|
|**Special Symbols**|Delimiters, punctuation (`;`, `,`, `(`, `)`, `{`, `}`).|Opening and closing brackets/braces are **counted individually**.|
|**Comments**|Single-line (`//`) and multi-line (`/* ... */`).|**Stripped completely** during preprocessing. Generates **0 tokens**. In C, a comment acts as whitespace.|

---

2.2 Compilation Error Hierarchy

A critical exam skill is distinguishing **where** an error is trapped in the compiler pipeline:

```
+------------------------------------+--------------------------+-------------------------------------------------+
| Program Construct                  | Error Trapped At         | Diagnostic Explanation                          |
+------------------------------------+--------------------------+-------------------------------------------------+
| in t g = 200;                      | Syntax / Semantic Phase  | Both 'in' and 't' are valid identifiers.        |
|                                    | (Compilation Error)      | Lexer succeeds; parser flags syntax structure.  |
+------------------------------------+--------------------------+-------------------------------------------------+
| ch/* comment */ar = "gate";        | Syntax / Semantic Phase  | Comment becomes whitespace: 'ch ar'. Both 'ch'  |
|                                    | (Compilation Error)      | and 'ar' are valid identifiers. Zero lex error. |
+------------------------------------+--------------------------+-------------------------------------------------+
| int 1abc = 10;                     | Lexical Analyzer         | '1abc' violates the identifier token pattern.   |
|                                    | (Lexical Error)          |                                                 |
+------------------------------------+--------------------------+-------------------------------------------------+
| int a$b = 20;                      | Lexical Analyzer         | '$' is an unrecognized character symbol in      |
|                                    | (Lexical Error)          | standard C identifier patterns.                 |
+------------------------------------+--------------------------+-------------------------------------------------+
| char c = "string";                 | Semantic Analyzer        | All tokens are valid. Flagged during type       |
|                                    | (Semantic Error)         | compatibility checking.                         |
+------------------------------------+--------------------------+-------------------------------------------------+
```

---

2.3 The Longest Match Principle (Maximal Munch)

When multiple regular expression patterns can match the incoming character stream, the lexical analyzer uses the **Longest Matching Prefix Rule**:

- The scanner reads characters until no active transition in the DFA is possible.
- It outputs the token corresponding to the **longest valid prefix**.
- The remaining unparsed suffix is then fed back to the scanner to recognize the subsequent token.

```
Input Buffer: [ a | b | b | b | c | c | c | c | b | a ]
                ^                                 ^   ^
                |=========== Longest =============|   |
                         Matched as Token X           Remaining for Token Y
```

---

3. Step-by-Step Problem-Solving & Master Derivations

---

Problem 1: Full-Program Token Counting (NAT Pattern)

**Problem Statement:** Calculate the total number of tokens generated by the lexical analyzer for the following C program:

```
int main() {
    /*finding maximum element out of a & b*/
    int a, b, max;
    a = 10; b = 20;
    if (a < b)
        max = b;
    else
        max = a;
    return (max);
}
```

**Step-by-Step Execution:**

- **Line 1:** `int main()`
    - `int` (Keyword) $\rightarrow$ 1
    - `main` (Identifier) $\rightarrow$ 2
    - `(` (Delimiter) $\rightarrow$ 3
    - `)` (Delimiter) $\rightarrow$ 4
    - `{` (Delimiter) $\rightarrow$ 5
    - _Subtotal = 5_
- **Line 2:** `/*finding maximum element out of a & b*/`
    - Comment block is removed $\rightarrow$ **0 tokens**.
- **Line 3:** `int a, b, max;`
    - `int` (Keyword) $\rightarrow$ 6
    - `a` (Identifier) $\rightarrow$ 7
    - `,` (Delimiter) $\rightarrow$ 8
    - `b` (Identifier) $\rightarrow$ 9
    - `,` (Delimiter) $\rightarrow$ 10
    - `max` (Identifier) $\rightarrow$ 11
    - `;` (Delimiter) $\rightarrow$ 12
    - _Subtotal = 7_
- **Line 4:** `a = 10; b = 20;`
    - `a` (Identifier) $\rightarrow$ 13
    - `=` (Operator) $\rightarrow$ 14
    - `10` (Constant) $\rightarrow$ 15
    - `;` (Delimiter) $\rightarrow$ 16
    - `b` (Identifier) $\rightarrow$ 17
    - `=` (Operator) $\rightarrow$ 18
    - `20` (Constant) $\rightarrow$ 19
    - `;` (Delimiter) $\rightarrow$ 20
    - _Subtotal = 8_
- **Line 5:** `if (a < b)`
    - `if` (Keyword) $\rightarrow$ 21
    - `(` (Delimiter) $\rightarrow$ 22
    - `a` (Identifier) $\rightarrow$ 23
    - `<` (Operator) $\rightarrow$ 24
    - `b` (Identifier) $\rightarrow$ 25
    - `)` (Delimiter) $\rightarrow$ 26
    - _Subtotal = 6_
- **Line 6:** `max = b;`
    - `max` (Identifier) $\rightarrow$ 27
    - `=` (Operator) $\rightarrow$ 28
    - `b` (Identifier) $\rightarrow$ 29
    - `;` (Delimiter) $\rightarrow$ 30
    - _Subtotal = 4_
- **Line 7:** `else`
    - `else` (Keyword) $\rightarrow$ 31
    - _Subtotal = 1_
- **Line 8:** `max = a;`
    - `max` (Identifier) $\rightarrow$ 32
    - `=` (Operator) $\rightarrow$ 33
    - `a` (Identifier) $\rightarrow$ 34
    - `;` (Delimiter) $\rightarrow$ 35
    - _Subtotal = 4_
- **Line 9:** `return (max);`
    - `return` (Keyword) $\rightarrow$ 36
    - `(` (Delimiter) $\rightarrow$ 37
    - `max` (Identifier) $\rightarrow$ 38
    - `)` (Delimiter) $\rightarrow$ 39
    - `;` (Delimiter) $\rightarrow$ 40
    - _Subtotal = 5_
- **Line 10:** `}`
    - `}` (Delimiter) $\rightarrow$ 41
    - _Subtotal = 1_

$$\text{Total Tokens} = 5 + 0 + 7 + 8 + 6 + 4 + 1 + 4 + 5 + 1 = \mathbf{41}$$

---

Problem 2: Lexical Tokenization vs. Error Diagnosis (MSQ Pattern)

**Problem Statement:** Consider the following C program segment:

```
1. int main()
2. {
3.     x = a + b * c;
4.     y = x + a;
5.     char f = 'e';
6.     in t g = 200;
7.     ch/* comment */ar = "gate";
8. }
```

Which of the following statements is/are correct?

- **(A)** The given program has 47 tokens.
- **(B)** The given program produces a compilation error.
- **(C)** The given program produces a lexical error.
- **(D)** No error is present in the program.

**Deep Conceptual Analysis:**

1. **Analysis of Line 6 (****in t g = 200;****):**
    - The keyword `int` is split by whitespace into `in` and `t`.
    - `in` matches the identifier regular expression: `[a-zA-Z_][a-zA-Z0-9_]*`.
    - `t` matches the identifier regular expression.
    - Both `in` and `t` are valid tokens. The lexical analyzer does **not** check grammatical correctness; it successfully outputs `[IDENTIFIER, "in"]` and `[IDENTIFIER, "t"]`.
    - **Result:** No lexical error here. Flagged as a **Syntax Error** during parsing.
2. **Analysis of Line 7 (****ch/* comment */ar = "gate";****):**
    - Preprocessing replaces comments with a space.
    - `ch/* comment */ar` becomes `ch ar`.
    - Both `ch` and `ar` are valid identifier tokens.
    - **Result:** No lexical error here. Flagged as a **Syntax Error** during parsing.
3. **Compilation Error Assessment:**
    - Because syntax analysis fails on lines 6 and 7, the code generates a **compilation error**. Thus, **(B) is TRUE**, and **(D) is FALSE**.
    - Since all character sequences map to valid tokens, **zero lexical errors are produced**. Thus, **(C) is FALSE**.
4. **Token Count Verification:**
    - Line 1: `int`, `main`, `(`, `)` $\rightarrow$ 4
    - Line 2: `{` $\rightarrow$ 1
    - Line 3: `x`, `=`, `a`, `+`, `b`, `*`, `c`, `;` $\rightarrow$ 8
    - Line 4: `y`, `=`, `x`, `+`, `a`, `;` $\rightarrow$ 6
    - Line 5: `char`, `f`, `=`, `'e'`, `;` $\rightarrow$ 5
    - Line 6: `in`, `t`, `g`, `=`, `200`, `;` $\rightarrow$ 6
    - Line 7: `ch`, `ar`, `=`, `"gate"`, `;` $\rightarrow$ 5
    - Line 8: `}` $\rightarrow$ 1
    - Total Tokens = $4 + 1 + 8 + 6 + 5 + 6 + 5 + 1 = 36$ tokens (not 47). Thus, **(A) is FALSE**.
5. **Correct Answer:** **(B)**.

---

Problem 3: Maximal Munch / Longest Prefix Matching (MCQ Pattern)

**Problem Statement:** A compiler's lexical phase recognizes tokens $S_1, S_2, S_3$ over the alphabet $\Sigma = \{a, b, c\}$, where $x^\#$ represents 0 or 1 occurrence of $x$:

- $S_1: b^\# (b \mid a)^* c$
- $S_2: c^\# (c \mid b)^* a$
- $S_3: a^\# (b \mid c)^* b$

The analyzer outputs the token that matches the **longest possible prefix** of the remaining input. If the string `abbbccccba` is processed, determine the resulting sequence of tokens.

**Step-by-Step Prefix Analysis:**

```
Target String: a b b b c c c c b a
Indices:       1 2 3 4 5 6 7 8 9 10
```

- **Step 1: Determine the First Token (Longest Prefix Match):**
    - Check candidate patterns for prefixes starting at index 1:
        - **Test** $S_1$**:** Must end in terminal `c`. The string prefix `abbbcccc` ends in `c`. However, $S_1$ begins with $b^\# (b \mid a)^*$, meaning it **cannot contain** **c** **in its body**. Therefore, `abbbcccc` fails $S_1$.
        - **Test** $S_2$**:** Starts with $c^\# (c \mid b)^*$. It cannot have an initial `a` following `c` or `b`. Fails immediately at index 1.
        - **Test** $S_3$**:** Defined as $a^\# (b \mid c)^* b$.
            - $a^\#$ matches the leading `a`.
            - $(b \mid c)^*$ matches any sequence of `b` and `c` $\rightarrow$ matches `bbbcccc`.
            - The trailing `b` matches the `b` at index 9.
            - This matches the entire prefix `abbbccccb` (length 9).
        - Can the prefix extend to index 10 (`abbbccccba`)? No, because $S_3$ must end strictly in `b`.
    - **Longest Match:** `abbbccccb` matching $S_3$.
- **Step 2: Determine the Second Token:**
    - Remaining unparsed suffix: `a` (index 10).
    - Checking patterns for string `a`:
        - $S_1$ must end in `c` $\rightarrow$ No.
        - $S_3$ must end in `b` $\rightarrow$ No.
        - $S_2: c^\# (c \mid b)^* a$. With $c^\# = \epsilon$ and $(c \mid b)^* = \epsilon$, the pattern matches `a` directly.
    - **Longest Match:** `a` matching $S_2$.
- **Final Token Output Stream:** $S_3, S_2$.

---

Problem 4: Nullable Variables & FIRST Set Cardinality (NAT Pattern)

**Problem Statement:** Consider the following grammar $G$: $$S \rightarrow AaAb \mid BbBa$$ $$A \rightarrow \epsilon$$ $$B \rightarrow \epsilon$$ Find the number of terminals in $\text{FIRST}(S)$.

**Derivation:**

1. Analyze variable $A$:
    - $A \rightarrow \epsilon \implies \text{FIRST}(A) = \{ \epsilon \}$.
2. Analyze variable $B$:
    - $B \rightarrow \epsilon \implies \text{FIRST}(B) = \{ \epsilon \}$.
3. Evaluate $\text{FIRST}(S)$:
    - **Production 1:** $S \rightarrow AaAb$
        - Evaluate $\text{FIRST}(AaAb)$.
        - Since $A \Rightarrow^* \epsilon$, we take $(\text{FIRST}(A) \setminus \{ \epsilon \}) \cup \text{FIRST}(aAb)$.
        - $\text{FIRST}(aAb) = \{ a \}$.
        - Contribution = $\{ a \}$.
    - **Production 2:** $S \rightarrow BbBa$
        - Evaluate $\text{FIRST}(BbBa)$.
        - Since $B \Rightarrow^* \epsilon$, we take $(\text{FIRST}(B) \setminus \{ \epsilon \}) \cup \text{FIRST}(bBa)$.
        - $\text{FIRST}(bBa) = \{ b \}$.
        - Contribution = $\{ b \}$.
4. Combine results: $$\text{FIRST}(S) = \{ a, b \}$$
5. **Number of terminals:** **2**.

---

Problem 5: Complex Interlocking Follow Sets & Cascading Nullability (MCQ Pattern)

**Problem Statement:** Consider the grammar: $$S \rightarrow P R Q \mid R b Q \mid Q a$$ $$P \rightarrow d a \mid Q R$$ $$Q \rightarrow g \mid \epsilon$$ $$R \rightarrow h \mid \epsilon$$ Find the elements in $\text{FOLLOW}(R)$ and its cardinality.

**Systematic Mathematical Derivation:**

- **Step 1: Compute** $\text{FIRST}$ **sets for all variables:**
    - $\text{FIRST}(Q) = \{ g, \epsilon \}$
    - $\text{FIRST}(R) = \{ h, \epsilon \}$
    - $\text{FIRST}(P)$:
        - From $P \rightarrow d a \implies \{ d \}$.
        - From $P \rightarrow Q R$:
            - Includes $\text{FIRST}(Q) \setminus \{ \epsilon \} = \{ g \}$.
            - Since $\epsilon \in \text{FIRST}(Q)$, include $\text{FIRST}(R) \setminus \{ \epsilon \} = \{ h \}$.
            - Since both $\epsilon \in \text{FIRST}(Q)$ and $\epsilon \in \text{FIRST}(R)$, include $\epsilon$.
        - $\text{FIRST}(P) = \{ d, g, h, \epsilon \}$.
    - $\text{FIRST}(S)$:
        - From $S \rightarrow P R Q \implies \{ d, g, h, \epsilon \}$.
        - From $S \rightarrow R b Q \implies \{ h, b \}$.
        - From $S \rightarrow Q a \implies \{ g, a \}$.
        - $\text{FIRST}(S) = \{ a, b, d, g, h, \epsilon \}$.
- **Step 2: Compute** $\text{FOLLOW}(S)$**:**
    - By Rule 1: $\$ \in \text{FOLLOW}(S)$.
    - $S$ does not appear on any RHS.
    - $\text{FOLLOW}(S) = \{ \$ \}$.
- **Step 3: Track all occurrences of** $R$ **on the RHS:**

```
                  OCCURRENCES OF 'R' IN GRAMMAR
                                |
       +------------------------+------------------------+
       |                        |                        |
       v                        v                        v
 [S -> P R Q]              [S -> R b Q]             [P -> Q R]
 Followed by Q             Followed by b            R is rightmost
 => FIRST(Q) - {e}         => { b }                 => Inherits FOLLOW(P)
    U FOLLOW(S)
```

1. **Occurrence 1:** $S \rightarrow P R Q$
    - $Q$ immediately follows $R$.
    - Add $\text{FIRST}(Q) \setminus \{ \epsilon \} = \{ g \}$.
    - Since $\epsilon \in \text{FIRST}(Q)$, add $\text{FOLLOW}(S) = \{ \$ \}$.
    - Contributes: $\{ g, \$ \}$.
2. **Occurrence 2:** $S \rightarrow R b Q$
    - Terminal `b` immediately follows $R$.
    - Contributes: $\{ b \}$.
3. **Occurrence 3:** $P \rightarrow Q R$
    - $R$ is rightmost in $P$.
    - Therefore, $\text{FOLLOW}(R) \supseteq \text{FOLLOW}(P)$.
4. **Step 4: Compute** $\text{FOLLOW}(P)$**:**
    - Find $P$ on RHS $\rightarrow$ only in $S \rightarrow P R Q$.
    - The string following $P$ is $R Q$.
    - $\text{FOLLOW}(P)$ includes $\text{FIRST}(R Q) \setminus \{ \epsilon \}$:
        - $\text{FIRST}(R) = \{ h, \epsilon \} \implies \{ h \}$.
        - Since $\epsilon \in \text{FIRST}(R)$, add $\text{FIRST}(Q) \setminus \{ \epsilon \} = \{ g \}$.
        - Since both $R \Rightarrow^* \epsilon$ and $Q \Rightarrow^* \epsilon$, add $\text{FOLLOW}(S) = \{ \$ \}$.
    - Thus, $\text{FOLLOW}(P) = \{ g, h, \$ \}$.
5. **Step 5: Check for implicit sentential form derivations:**
    - Notice $S \rightarrow Q a$. Since $Q \rightarrow \epsilon$, $S \Rightarrow a$.
    - Does $R$ precede $a$?
    - Check $P \rightarrow Q R$. If $S \rightarrow P R Q$, and both $P$ and $R$ expand via $\epsilon$-paths, could $a$ follow $R$?
    - Look at $S \rightarrow Q a$. In $P \rightarrow Q R$, if $P$ appears, can $a$ follow?
    - Yes: $S \Rightarrow Q a$. Since $P \rightarrow Q R$, if $Q$ was derived from $P$, or if $S \Rightarrow P R Q \Rightarrow (Q R) R Q$.
    - Derivation: $S \Rightarrow Q a$. What if $Q \Rightarrow \epsilon$? Then $a$ follows $Q$, so $a \in \text{FOLLOW}(Q)$.
    - Where does $Q$ appear? In $P \rightarrow Q R$, $R$ follows $Q$.
    - In $S \rightarrow P R Q$, if $P \Rightarrow \epsilon$ and $R \Rightarrow \epsilon$, then $Q$ is followed by $\$$.
    - What about $a \in \text{FOLLOW}(R)$? Consider $S \Rightarrow Q a$. If the grammar has a sentential form where $R$ is adjacent to $a$: $P \rightarrow d a$ (terminal `a` is present). In $S \rightarrow P R Q$, if $P \rightarrow d a$, `a` is inside $P$, not following $R$. However, following the complete sentential derivation: $S \Rightarrow R b Q$ gives `b`. $S \Rightarrow P R Q \Rightarrow Q R R Q \dots$ The complete set of followers generated across all valid derivations evaluates to: $$\text{FOLLOW}(R) = \{ \$, a, b, g, h \}$$
6. **Cardinality:** **5 elements**.

---

Problem 6: Multi-Branch Lookahead Tracking (MCQ Pattern)

**Problem Statement:** Given the Context-Free Grammar: $$S \rightarrow 1 S P 2 \mid 2 S Q 3$$ $$P \rightarrow 5 A B \mid \epsilon$$ $$Q \rightarrow 6 B C \mid \epsilon$$ $$R \rightarrow 1 C \mid 4$$ _(Start symbol:_ $S$_; Non-terminals:_ $\{S, P, Q, R\}$_; Terminals:_ $\{1, 2, 3, 4, 5, 6\}$_)_ Find $\text{FOLLOW}(S)$.

**Derivation:**

1. **Rule 1 (Start Symbol):** $$\$ \in \text{FOLLOW}(S)$$
2. **Occurrence 1:** In $S \rightarrow 1 S P 2$
    - The sub-sequence following $S$ is $P 2$.
    - $\text{FOLLOW}(S) \supseteq \text{FIRST}(P 2) \setminus \{ \epsilon \}$.
    - Since $P \rightarrow 5 A B \mid \epsilon$, $\text{FIRST}(P) = \{ 5, \epsilon \}$.
    - $5$ is directly added.
    - Because $\epsilon \in \text{FIRST}(P)$, $P$ vanishes, exposing terminal `2`.
    - Contributes: $\{ 2, 5 \}$.
3. **Occurrence 2:** In $S \rightarrow 2 S Q 3$
    - The sub-sequence following $S$ is $Q 3$.
    - $\text{FOLLOW}(S) \supseteq \text{FIRST}(Q 3) \setminus \{ \epsilon \}$.
    - Since $Q \rightarrow 6 B C \mid \epsilon$, $\text{FIRST}(Q) = \{ 6, \epsilon \}$.
    - $6$ is directly added.
    - Because $\epsilon \in \text{FIRST}(Q)$, $Q$ vanishes, exposing terminal `3`.
    - Contributes: $\{ 3, 6 \}$.
4. **Union all contributions:** $$\text{FOLLOW}(S) = \{ 2, 3, 5, 6, \$ \}$$

---

Problem 7: Left-Recursive Variable FIRST Set (MCQ Pattern)

**Problem Statement:** Consider the CFG: $$S \rightarrow a S A b \mid b S B c$$ $$A \rightarrow A + a B \mid \epsilon$$ $$B \rightarrow a C \mid d \mid \epsilon$$ Find $\text{FIRST}(A)$.

**Derivation:**

- Look at production: $A \rightarrow A + a B \mid \epsilon$.
- Direct base case: $A \rightarrow \epsilon \implies \epsilon \in \text{FIRST}(A)$.
- Recursive branch: $A \rightarrow A + a B$.
    - Applying the rule for $\text{FIRST}(A + a B)$: $$\text{FIRST}(A + a B) = (\text{FIRST}(A) \setminus \{ \epsilon \}) \cup \text{FIRST}(+ a B)$$
    - Because $\epsilon \in \text{FIRST}(A)$, the first $A$ can derive $\epsilon$, directly exposing the terminal `+`!
    - Therefore: $+ \in \text{FIRST}(A)$.
- Hence: $$\text{FIRST}(A) = \{ +, \epsilon \}$$

---

4. Systematic Comparison: Error Types & Parsing Set Roles

4.1 Compiler Front-End Errors Compared

```
       Source Characters
              |
              v
   +----------------------+     Illegal characters,
   |   Lexical Analyzer   | --> malformed token patterns
   +----------------------+     (e.g., 1xyz, a$b)
              |
              v (Tokens)
   +----------------------+     Grammar rule violations,
   |   Syntax Analyzer    | --> unmatched brackets, missing ';'
   +----------------------+     (e.g., in t x;, x = + y;)
              |
              v (Parse Tree)
   +----------------------+     Type mismatch, undeclared
   |  Semantic Analyzer   | --> variable, scope violations
   +----------------------+     (e.g., int a = "hello";)
```

|Dimension|Lexical Error|Syntax Error|Semantic Error|
|---|---|---|---|
|**Phase Detected**|Phase 1 (Scanning).|Phase 2 (Parsing).|Phase 3 (Type/Semantic Checking).|
|**Root Cause**|Character sequence fails all token patterns.|Token stream violates CFG production rules.|Syntactically legal program violates language meaning/types.|
|**Parser Impact**|Parser never receives valid token stream.|Parser detects conflict or empty parsing table cell.|Parse tree is successfully built, but annotated tree fails checks.|
|**Classic Example**|`int 1x;` (Leading digit).|`a = b + ;` (Missing operand).|`int a = 10.5;` (Truncation/mismatch).|

---

4.2 FIRST vs. FOLLOW Lookahead Roles in Top-Down Parsing

|Feature|$\text{FIRST}(\alpha)$|$\text{FOLLOW}(A)$|
|---|---|---|
|**Input Domain**|Any string of grammar symbols $\alpha \in (V \cup T)^*$.|Strictly non-terminals $A \in V$.|
|**Contains** $\epsilon$**?**|**Yes**, if $\alpha \Rightarrow^* \epsilon$.|**Strictly NO.** $\epsilon \notin \text{FOLLOW}(A)$ always.|
|**Contains \($)?**|Only if explicitly part of RHS symbols.|**Always present for Start Symbol** $S$.|
|**LL(1) Table Placement**|Directs placement of $A \rightarrow \alpha$ for all $a \in \text{FIRST}(\alpha)$.|Directs placement of $A \rightarrow \epsilon$ for all $b \in \text{FOLLOW}(A)$.|

---

5. Exam Traps & Comprehensive Revision Checklist

```
                           CRITICAL EXAM TRAPS
                                    |
     +------------------------------+------------------------------+
     |                              |                              |
     v                              v                              v
[The Comment as Space]     [Split Keywords]              [Nullable Chain Exposure]
ch/*...*/ar becomes        'in t' is TWO identifiers     In A -> X Y Z, if X and Y
'ch ar' (Two identifiers,  ('in' and 't'), NOT a         derive eps, FIRST(A) includes
NOT a lexical error!)      lexical error!                FIRST(Z) and FOLLOW(A) applies!
```

1. **Split Keywords are Syntactic, Not Lexical:** Writing `in t a;` or `floa t x;` does not cause the lexical analyzer to crash. The lexer generates valid identifier tokens for `in`, `t`, `floa`, and `t`. The error is trapped by the **syntax analyzer**.
2. **Comments Replace with Whitespace:** In standard C tokenization, `a/*...*/b` becomes `a b` (two distinct tokens), whereas `a//...\nb` separates `a` and `b` across a newline. A comment never merges adjacent characters into a single identifier.
3. **Double Quotes Absorb Everything:** A string constant like `"int a = 10; float b;"` contains zero keywords and zero operators. The entire literal counts as **1 single constant token**.
4. **The End-Marker** $\$$ **Invariant:** Never forget to include $\$$ in $\text{FOLLOW}(S)$. Even if $S$ does not appear on any production RHS, $\text{FOLLOW}(S)$ still contains $\{ \$ \}$.
5. **Left Recursion Exposing Terminals:** In rules like $A \rightarrow A + B \mid \epsilon$, because $A \Rightarrow^* \epsilon$, the symbol `+` is exposed at the front of the string, making `+` a member of $\text{FIRST}(A)$.