Section 1: Candidate Key Identification & Combinatorics

Problem 1.1: Finding Candidate Keys from Table Instances (Instance Analysis)

**Problem Statement:** From the following instance $r(A, B, C)$, identify the minimal attribute set(s) that uniquely distinguish its displayed tuples. This instance alone cannot establish schema-level candidate keys without the relation's functional dependencies or constraints.

|$A$|$B$|$C$|
|---|---|---|
|2|4|3|
|2|4|6|
|2|5|3|
|2|5|6|
|4|4|3|

Step-by-Step Solution:

1. **Test Single Attributes (Degree 1):**
    - **Attribute** $A$**:** Values are $\{2, 2, 2, 2, 4\}$. Contains duplicates (value $2$ repeats). Cannot uniquely differentiate rows.
    - **Attribute** $B$**:** Values are $\{4, 4, 5, 5, 4\}$. Duplicates exist. Not a key.
    - **Attribute** $C$**:** Values are $\{3, 6, 3, 6, 3\}$. Duplicates exist. Not a key.
2. **Test 2-Attribute Combinations (Degree 2):**
    - **Pair** $AB$**:** Tuples yield $\{(2,4), (2,4), (2,5), (2,5), (4,4)\}$. Notice that $(2,4)$ appears twice (rows 1 and 2). Not a candidate key.
    - **Pair** $AC$**:** Tuples yield $\{(2,3), (2,6), (2,3), (2,6), (4,3)\}$. The pair $(2,3)$ repeats across rows 1 and 3. Not a candidate key.
    - **Pair** $BC$**:** Tuples yield $\{(4,3), (4,6), (5,3), (5,6), (4,3)\}$. The pair $(4,3)$ appears in row 1 and row 5. Not a candidate key.
3. **Test 3-Attribute Combination (Degree 3):**
    - **Set** $ABC$**:** Tuples are $(2,4,3), (2,4,6), (2,5,3), (2,5,6), (4,4,3)$. Every row is distinct.
    - Minimality check: No proper subset of $ABC$ (neither single attributes nor pairs) is unique.
4. **Final Answer:** $\mathbf{ABC}$ is the only minimal attribute set that uniquely identifies the tuples in this instance; whether it is a schema-level candidate key depends on the declared constraints.

---

Problem 1.2: Counting Superkeys with Multiple Composite Keys

**Problem Statement:** If the candidate keys are $AB$ and $AC$ in relation $R(A, B, C, D)$, calculate the total number of superkeys.

Step-by-Step Solution:

1. **Parameters:** Total attributes $n = 4$.
    - $K_1 = AB \implies |K_1| = 2$.
    - $K_2 = AC \implies |K_2| = 2$.
2. **Union of Keys:** $$K_1 \cup K_2 = AB \cup AC = ABC \implies |K_1 \cup K_2| = 3$$
3. **Apply Principle of Inclusion-Exclusion (PIE):** $$|SK| = 2^{n - |K_1|} + 2^{n - |K_2|} - 2^{n - |K_1 \cup K_2|}$$ $$|SK| = 2^{4 - 2} + 2^{4 - 2} - 2^{4 - 3} = 2^2 + 2^2 - 2^1 = 4 + 4 - 2 = \mathbf{6}$$
4. **Explicit Superkeys:** $\{AB, ABC, ABD, ABCD, AC, ACD\}$.
5. **Final Answer:** $\mathbf{6}$.

---

Problem 1.3: Superkey Derivation on Six Attributes

**Problem Statement:** Given relation schema $R(A, B, C, D, E, F)$ with candidate keys $\{AB, BC\}$. How many superkeys exist for relation $R$?

Step-by-Step Solution:

1. **Parameters:** Total attributes $n = 6$.
    - $K_1 = AB \implies |K_1| = 2$.
    - $K_2 = BC \implies |K_2| = 2$.
2. **Union of Candidate Keys:** $$K_1 \cup K_2 = AB \cup BC = ABC \implies |K_1 \cup K_2| = 3$$
3. **Calculate via PIE:** \[\begin{aligned} |SK| &= 2^{n - |AB|} + 2^{n - |BC|} - 2^{n - |ABC|} \\ &= 2^{6 - 2} + 2^{6 - 2} - 2^{6 - 3} \\ &= 2^4 + 2^4 - 2^3 = 16 + 16 - 8 = \mathbf{24} \end{aligned}\]
4. **Final Answer:** $\mathbf{24}$ superkeys.

---

Problem 1.4: Reverse-Engineering Relation Degree $n$

**Problem Statement:** A relation $R$ has 2 candidate keys with 1 and 2 attributes, respectively. There are 40 superkeys of $R$. What is the total number of attributes $n$ in $R$?

Step-by-Step Solution:

1. **Analyze Key Minimality:**
    - Let $K_1 = \{A_1\}$ (size 1).
    - Let $K_2$ be the 2-attribute key.
    - Can $K_2$ contain $A_1$ (e.g., $\{A_1, A_2\}$)? **No.** If $A_1 \in K_2$, $K_2$ contains a proper subset that is already a candidate key, violating irreducibility.
    - Thus, $K_2 = \{A_2, A_3\}$ must be completely disjoint from $K_1$.
2. **Determine Set Cardinalities:**
    - $|K_1| = 1$.
    - $|K_2| = 2$.
    - $|K_1 \cup K_2| = |\{A_1, A_2, A_3\}| = 3$.
3. **Formulate and Solve Equation:** $$2^{n - 1} + 2^{n - 2} - 2^{n - 3} = 40$$ Factor out the lowest term $2^{n - 3}$: $$2^{n - 3} \left(2^2 + 2^1 - 1\right) = 40$$ $$2^{n - 3} (4 + 2 - 1) = 40 \implies 2^{n - 3} \times 5 = 40$$ $$2^{n - 3} = 8 = 2^3 \implies n - 3 = 3 \implies \mathbf{n = 6}$$
4. **Final Answer:** $\mathbf{n = 6}$ attributes.

---

Section 2: Foreign Key Constraints & Referential Integrity Traps

Problem 2.1: Relational Schema True/False Evaluation

**Problem Statement:** Consider the following statements $S_1$ and $S_2$ about the relational data model:

- $S_1$**:** A relation scheme can have at most one foreign key.
- $S_2$**:** A foreign key in a relation scheme $R$ cannot be used to refer to tuples of $R$.

Which one of the following choices is correct? (A) Both $S_1$ and $S_2$ are true (B) $S_1$ is true and $S_2$ is false (C) $S_1$ is false and $S_2$ is true (D) Both $S_1$ and $S_2$ are false

Step-by-Step Solution:

- **Evaluating** $S_1$**:** A relational table can have multiple foreign keys. For example, a junction enrollment table $\text{Enroll}(\text{sid}, \text{cid})$ contains two separate foreign keys: `sid` referencing `Student(sid)` and `cid` referencing `Course(cid)`. Therefore, $S_1$ **is FALSE**.
- **Evaluating** $S_2$**:** A relation can maintain a recursive/self-referencing foreign key. For example, in $\text{Employee}(\text{eid}, \text{ename}, \text{mgr\_id})$, `mgr_id` is a foreign key that references `eid` within the same table. Therefore, $S_2$ **is FALSE**.
- **Final Answer:** **(D) Both** $S_1$ **and** $S_2$ **are false**.

---

Problem 2.2: Cascading Deletions in Self-Referencing Relations

**Problem Statement:** The following table has two attributes $A$ and $C$, where $A$ is the primary key and $C$ is the foreign key referencing $A$ with **ON DELETE CASCADE**:

|$A$ (PK)|$C$ (FK)|
|---|---|
|2|4|
|3|4|
|4|3|
|5|2|
|7|2|
|9|5|
|6|4|

The set of all tuples that must be **additionally deleted** to preserve referential integrity when tuple $(2, 4)$ is deleted is: (A) $(3, 4)$ and $(6, 4)$ (B) $(5, 2)$ and $(7, 2)$ (C) $(5, 2)$, $(7, 2)$ and $(9, 5)$ (D) $(3, 4)$, $(4, 3)$ and $(6, 4)$

Step-by-Step Solution:

1. **Analyze Cascade Direction:** The foreign key is $C$, referencing primary key $A$ (i.e., $C \rightarrow A$). When primary key value $A = k$ is deleted, all records having foreign key $C = k$ must be deleted automatically.
2. **Initial Trigger:** Delete tuple $(2, 4)$. The deleted primary key value is $A = 2$.
    - _Common Trap:_ Do not delete rows where $A = 4$. The value $4$ is the foreign key of the deleted record. Deleting a child tuple does not trigger parent deletion!
3. **Cascade Wave 1 (Find all tuples with** $C = 2$**):**
    - Tuple $(5, 2)$ has $C = 2 \implies$ **Deleted** (removes PK $A = 5$).
    - Tuple $(7, 2)$ has $C = 2 \implies$ **Deleted** (removes PK $A = 7$).
4. **Cascade Wave 2 (Find all tuples with** $C = 5$ **or** $C = 7$**):**
    - Tuple $(9, 5)$ has $C = 5 \implies$ **Deleted** (removes PK $A = 9$).
    - No tuples have $C = 7$.
5. **Cascade Wave 3 (Find all tuples with** $C = 9$**):**
    - No tuples have $C = 9$. Cascade terminates.
6. **Final Answer:** **(C)** $(5, 2)$**,** $(7, 2)$ **and** $(9, 5)$.

---

Problem 2.3: Inter-Table Cascade vs. `SET NULL`

**Problem Statement:** Consider two tables $T_1$ and $T_2$:

- In $T_1$, $P$ is the primary key and $Q$ is the foreign key referencing $R$ in $T_2$ with `ON DELETE CASCADE` and `ON UPDATE CASCADE`.
- In $T_2$, $R$ is the primary key and $S$ is the foreign key referencing $P$ in $T_1$ with `ON DELETE SET NULL` and `ON UPDATE CASCADE`.

Table instances are given as: $$\begin{array}{cc} \mathbf{T_1(P, Q)} & \mathbf{T_2(R, S)} \\ (2, 2) & (2, 2) \\ (3, 8) & (8, 3) \\ (7, 3) & (3, 2) \\ (5, 8) & (9, 7) \\ (6, 9) & (5, 7) \\ (8, 5) & (7, 2) \\ (9, 8) & \text{} \end{array}$$

In order to delete record $(3, 8)$ from table $T_1$, determine the number of **additional records that need to be deleted from table** $T_1$.

Step-by-Step Solution:

1. **Initial Deletion:** Record $(3, 8)$ is deleted from $T_1$.
    - The deleted primary key in $T_1$ is $P = 3$.
2. **Inspect** $T_2$ **References to** $P = 3$**:**
    - Attribute $S$ in $T_2$ references $P$.
    - We search for records in $T_2$ where $S = 3$. Record $(8, 3)$ matches.
    - The constraint on $S$ is **ON DELETE SET NULL**.
    - Therefore, row $(8, 3)$ is **not deleted**; its value updates to $(8, \text{NULL})$.
3. **Inspect** $T_1$ **References to** $T_2$**:**
    - In the deleted row $(3, 8)$, $Q = 8$ was a child foreign key. Deleting a child tuple never affects the parent table $T_2$.
4. **Cascade Check:**
    - Because no tuples were deleted in $T_2$, no cascade actions fire back into $T_1$.
5. **Final Answer:** Exactly $\mathbf{0}$ additional records are deleted from $T_1$.

---

Section 3: Functional Dependency Validation & Inference

Problem 3.1: Validating FDs on a Concrete Relation Instance

**Problem Statement:** Given the relation instance $r(A, B, C)$, state whether or not each of the following functional dependencies is satisfied:

|$A$|$B$|$C$|
|---|---|---|
|1|4|2|
|3|5|6|
|3|4|6|
|7|3|8|
|9|1|0|

Dependencies to evaluate: (a) $A \rightarrow B$ (b) $A \rightarrow C$ (c) $AB \rightarrow C$ (d) $C \rightarrow A$ (e) $BC \rightarrow A$ (f) $AC \rightarrow B$

Step-by-Step Evaluation:

- **(a)** $A \rightarrow B$**:** In row 2, $A = 3 \implies B = 5$. In row 3, $A = 3 \implies B = 4$. Identical $A$ maps to different $B$ values ($ \neq 4$). **Does NOT hold (VIOLATED)**.
- **(b)** $A \rightarrow C$**:** Identical values occur only at $A = 3$; both corresponding rows have $C = 6$. All other $A$ values are unique. **HOLDS**.
- **(c)** $AB \rightarrow C$**:** Pairs for $AB$ are $(1,4), (3,5), (3,4), (7,3), (9,1)$. Every combination of $AB$ is completely distinct. Thus, it holds vacuously. **HOLDS**.
- **(d)** $C \rightarrow A$**:** Identical values occur only at $C = 6$; both corresponding rows have $A = 3$. All other $C$ values are distinct. **HOLDS**.
- **(e)** $BC \rightarrow A$**:** Pairs for $BC$ are $(4,2), (5,6), (4,6), (3,8), (1,0)$. All pairs are unique. **HOLDS**.
- **(f)** $AC \rightarrow B$**:** Rows 2 and 3 both have $AC = (3, 6)$. But row 2 has $B = 5$ while row 3 has $B = 4$. **Does NOT hold (VIOLATED)**.

---

Problem 3.2: Axiomatic Derivations vs. Closures

**Problem Statement:** Given relational schema $R(A, B, C, D)$ with dependencies $F = \{A \rightarrow B, \; BC \rightarrow D\}$. Determine which of the following can be derived: (a) $AC \rightarrow D$ (b) $B \rightarrow D$ (c) $AD \rightarrow B$

Step-by-Step Solution:

- **Test (a)** $AC \rightarrow D$**:**
    - _Method 1 (Armstrong's Axioms):_ Augment $A \rightarrow B$ by $C \implies AC \rightarrow BC$. Using transitivity with $BC \rightarrow D$, we obtain $AC \rightarrow D$.
    - _Method 2 (Closure):_ $\{AC\}^+ = \{A, C\} \cup \{B\} \cup \{D\} = \{A, B, C, D\}$. Since $D \in \{AC\}^+$, it holds.
    - **Result:** **Valid**.
- **Test (b)** $B \rightarrow D$**:**
    - Compute $B^+$: $B^+ = \{B\}$. Neither FD applies.
    - **Result:** **Invalid**.
- **Test (c)** $AD \rightarrow B$**:**
    - Compute $\{AD\}^+$: Since $A \rightarrow B$, $\{AD\}^+ = \{A, D, B\}$. Since $B \in \{AD\}^+$, $AD \rightarrow B$ is valid (derived by augmenting $A \rightarrow B$ with $D$).
    - **Result:** **Valid**.

---

Problem 3.3: Multistep Attribute Closure Validation

**Problem Statement:** Show whether the functional dependency $XY \rightarrow Q$ holds given: $$F = \{XY \rightarrow W, \; Y \rightarrow Z, \; WZ \rightarrow P, \; WP \rightarrow QR, \; Q \rightarrow X\}$$

Step-by-Step Solution:

1. Compute the attribute closure of the LHS: $\{XY\}^+$.
2. Initialize: $\{XY\}^+ = \{X, Y\}$.
3. Apply $XY \rightarrow W \implies \{XY\}^+ = \{X, Y, W\}$.
4. Apply $Y \rightarrow Z \implies \{XY\}^+ = \{X, Y, W, Z\}$.
5. Apply $WZ \rightarrow P$ (since $W, Z \in \{XY\}^+$) $\implies \{XY\}^+ = \{X, Y, W, Z, P\}$.
6. Apply $WP \rightarrow QR$ (since $W, P \in \{XY\}^+$) $\implies \{XY\}^+ = \{X, Y, W, Z, P, Q, R\}$.
7. Since $Q \in \{XY\}^+$, the dependency is verified.
8. **Final Answer:** **Valid (Holds)**.

---

Problem 3.4: Multi-Select Inferencing (MSQ)

**Problem Statement:** Suppose the following functional dependencies hold on relation $U(P, Q, R, S, T)$:

- $P \rightarrow QR$
- $RS \rightarrow T$

Which of the following functional dependencies can be inferred? (A) $PS \rightarrow T$ (B) $R \rightarrow T$ (C) $P \rightarrow R$ (D) $PS \rightarrow Q$

Step-by-Step Solution:

- **Option (C)** $P \rightarrow R$**:** Compute $P^+$: $P^+ = \{P, Q, R\}$. Since $R \in P^+$, **(C) is TRUE**.
- **Option (D)** $PS \rightarrow Q$**:** Compute $\{PS\}^+$: From $P \rightarrow QR$, $\{PS\}^+ = \{P, S, Q, R\}$. Since $Q \in \{PS\}^+$, **(D) is TRUE**.
- **Option (A)** $PS \rightarrow T$**:** From above, $R, S \in \{PS\}^+$. Using $RS \rightarrow T \implies \{PS\}^+ = \{P, Q, R, S, T\}$. Since $T \in \{PS\}^+$, **(A) is TRUE**.
- **Option (B)** $R \rightarrow T$**:** Compute $R^+$: $R^+ = \{R\}$. Cannot derive $T$ because $S$ is missing. **(B) is FALSE**.
- **Final Answer:** **(A), (C), and (D)**.

---

Section 4: Complex Candidate Key Derivations

Problem 4.1: Branching Composite Keys

**Problem Statement:** Find all candidate keys for relation $R(A, B, C, D)$ with dependencies: $$F = \{AB \rightarrow C, \; C \rightarrow D, \; D \rightarrow B\}$$

Step-by-Step Solution:

1. **Attribute Categorization:**
    - Attribute $A$ appears only on the LHS. $A$ is essential and must be in every candidate key.
    - Attributes $B, C, D$ appear on both sides.
2. **Compute Closures with Essential Attribute** $A$**:**
    - $A^+ = \{A\} \neq R$.
    - **Test** $AB$**:** $\{AB\}^+ = \{A, B, C, D\} = R$. Minimality: $A^+=\{A\}, B^+=\{B\}$. $\implies \mathbf{AB}$ is a Candidate Key.
    - Trace replacements via RHS occurrences:
        - $D \rightarrow B \implies$ replace $B$ with $D$ in $AB$ to test $AD$: $\{AD\}^+ = \{A, D, B, C\} = R \implies \mathbf{AD}$ is a Candidate Key.
        - $C \rightarrow D \implies$ replace $D$ with $C$ in $AD$ to test $AC$: $\{AC\}^+ = \{A, C, D, B\} = R \implies \mathbf{AC}$ is a Candidate Key.
3. **Final Answer:** Candidate keys are $\mathbf{AB, AD, AC}$.

---

Problem 4.2: Cyclic Dependencies with Unconstrained Attributes

**Problem Statement:** Find all candidate keys for $R(A, B, C, D, E)$ with: $$F = \{A \rightarrow B, \; B \rightarrow C, \; C \rightarrow D, \; D \rightarrow A\}$$

Step-by-Step Solution:

1. **Identify Missing Attribute:**
    - Attribute $E$ does not appear anywhere in $F$.
    - Therefore, $E$ must be an attribute in **every** candidate key.
2. **Cycle Analysis:**
    - Attributes $A, B, C, D$ form a directed cycle: $A \rightarrow B \rightarrow C \rightarrow D \rightarrow A$.
    - Any single attribute among $\{A, B, C, D\}$ derives all four attributes.
3. **Form Keys with** $E$**:**
    - $\{AE\}^+ = \{A, B, C, D, E\} = R \implies \mathbf{AE}$ is a Candidate Key.
    - $\{BE\}^+ = \{B, C, D, A, E\} = R \implies \mathbf{BE}$ is a Candidate Key.
    - $\{CE\}^+ = \{C, D, A, B, E\} = R \implies \mathbf{CE}$ is a Candidate Key.
    - $\{DE\}^+ = \{D, A, B, C, E\} = R \implies \mathbf{DE}$ is a Candidate Key.
4. **Final Answer:** **(B) 4** (Candidate keys: $AD, ED, FD, BD$).

---

Problem 4.3: Eight-Attribute Key Derivation

**Problem Statement:** Relation $R(A, B, C, D, E, F, G, H)$ has atomic fields. Dependencies: $F = \{CH \rightarrow G, \; A \rightarrow BC, \; B \rightarrow CFH, \; E \rightarrow A, \; F \rightarrow EG\}$. How many candidate keys does the relation $R$ have? (A) 3 (B) 4 (C) 5 (D) 6

Step-by-Step Solution:

1. **Find Unconstrained Attribute:**
    - Attribute $D$ does not appear in any functional dependency in $F$.
    - Therefore, $D$ **must be present in every candidate key**.
2. **Evaluate 2-Attribute Combinations with** $D$**:**
    - **Test** $AD$**:** $\{AD\}^+ = \{A, D\} \cup \{B, C\} \cup \{F, H\} \cup \{E, G\} = R \implies \mathbf{AD}$ is Key 1.
    - Since $E \rightarrow A$, test $ED$: $\{ED\}^+ = \{E, D\} \cup \{A\} \cup \dots = R \implies \mathbf{ED}$ is Key 2.
    - Since $F \rightarrow E$, test $FD$: $\{FD\}^+ = \{F, D\} \cup \{E, G\} \cup \{A\} \cup \dots = R \implies \mathbf{FD}$ is Key 3.
    - Since $B \rightarrow F$, test $BD$: $\{BD\}^+ = \{B, D\} \cup \{C, F, H\} \cup \{E, G\} \cup \{A\} = R \implies \mathbf{BD}$ is Key 4.
3. **Check Other Combinations:**
    - $\{CHD\}^+ = \{C, H, D, G\} \neq R$.
    - The remaining attributes $C$, $G$, and $H$, each paired with $D$, do not determine all attributes.
4. **Final Answer:** **(B) 4** (Candidate keys: $AD, ED, FD, BD$).

---

Problem 4.4: Ten-Attribute Large Schema Derivation

**Problem Statement:** Given $R(E, F, G, H, I, J, K, L, M, N)$ with dependencies: $$F = \{\{E, F\} \rightarrow \{G\}, \; \{F\} \rightarrow \{I, J\}, \; \{E, H\} \rightarrow \{K, L\}, \; \{K\} \rightarrow \{M\}, \; \{L\} \rightarrow \{N\}\}$$ What is the candidate key for $R$? (A) $\{E, F\}$ (B) $\{E, F, H\}$ (C) $\{E, F, H, K, L\}$ (D) $\{E\}$

Step-by-Step Solution:

1. **Find Attributes Missing from RHS:**
    - RHS contains: $\{G, I, J, K, L, M, N\}$.
    - Attributes $E, F, H$ never appear on the RHS of any dependency.
    - Hence, $\{E, F, H\}$ must be part of every candidate key.
2. **Compute Attribute Closure** $\{E, F, H\}^+$**:**
    - $\{E, F, H\}^+ = \{E, F, H\}$
    - From $F \rightarrow \{I, J\} \implies \{E, F, H, I, J\}$
    - From $\{E, F\} \rightarrow \{G\} \implies \{E, F, H, I, J, G\}$
    - From $\{E, H\} \rightarrow \{K, L\} \implies \{E, F, H, I, J, G, K, L\}$
    - From $K \rightarrow \{M\} \implies \dots \cup \{M\}$
    - From $L \rightarrow \{N\} \implies \dots \cup \{N\} = R$.
3. Since $\{E, F, H\}^+ = R$ and all three attributes are required, it is minimal.
4. **Final Answer:** **(B)** $\{E, F, H\}$.

---

Section 5: Equivalence, Covering & Canonical/Minimal Covers

Problem 5.1: Dependency Set Covering Test

**Problem Statement:** Given: $$F = \{A \rightarrow B, \; B \rightarrow C, \; C \rightarrow A\}$$ $$G = \{A \rightarrow BC, \; B \rightarrow AC, \; BC \rightarrow A, \; AB \rightarrow C\}$$ Which statement is true? (a) $F$ covers $G$ (b) $G$ covers $F$ (c) $F = G$ (d) None

Step-by-Step Solution:

1. **Check if** $F$ **covers** $G$**:**
    - $A^+_F = \{A, B, C\} \supseteq BC \implies A \rightarrow BC$ is covered.
    - $B^+_F = \{B, C, A\} \supseteq AC \implies B \rightarrow AC$ is covered.
    - $\{BC\}^+_F = \{B, C, A\} \supseteq A \implies BC \rightarrow A$ is covered.
    - $\{AB\}^+_F = \{A, B, C\} \supseteq C \implies AB \rightarrow C$ is covered.
    - $F$ **covers** $G$ **is TRUE.**
2. **Check if** $G$ **covers** $F$**:**
    - For $C \rightarrow A$: Compute $C^+_G$.
    - Notice that in $G$, $C$ never appears alone on the LHS; it only appears as $BC$.
    - Thus, $C^+_G = \{C\}$.
    - Attribute $A \notin C^+_G$. Therefore, $G$ cannot derive $C \rightarrow A$.
3. **Final Answer:** **(a)** $F$ **covers** $G$.

---

Problem 5.2: Canonical Cover with Extraneous Attributes & Redundancies

**Problem Statement:** Find the canonical cover for: $$F = \{X \rightarrow Z, \; XY \rightarrow WP, \; XY \rightarrow ZWQ, \; XZ \rightarrow R\}$$

Step-by-Step Solution:

1. **Singleton RHS Decomposition:** $$F_1 = \{X \rightarrow Z, \; XY \rightarrow W, \; XY \rightarrow P, \; XY \rightarrow Z, \; XY \rightarrow Q, \; XZ \rightarrow R\}$$
2. **Eliminate Redundant FDs:**
    - Test $XY \rightarrow Z$: Since $X \rightarrow Z$ is present, $\{XY\}^+$ derives $Z$ without this rule. Discard $XY \rightarrow Z$.
    - Current set: $\{X \rightarrow Z, \; XY \rightarrow W, \; XY \rightarrow P, \; XY \rightarrow Q, \; XZ \rightarrow R\}$.
3. **Left-Reduction (Check Extraneous LHS Attributes):**
    - In $XZ \rightarrow R$: Check if $Z$ is extraneous.
    - Compute $X^+$ using the current set: From $X \rightarrow Z$, $Z \in X^+$. Then $XZ \rightarrow R$ fires, deriving $R$.
    - Since $X$ derives $R$ independently of $Z$, $Z$ **is extraneous**!
    - Replace $XZ \rightarrow R$ with $X \rightarrow R$.
    - In $XY \rightarrow W, P, Q$: Compute $X^+$ and $Y^+$; neither derives $W, P, Q$. Both $X$ and $Y$ are required.
4. **Final Answer:** $\mathbf{F_c = \{X \rightarrow Z, \; X \rightarrow R, \; XY \rightarrow W, \; XY \rightarrow P, \; XY \rightarrow Q\}}$ _(Combined representation: $\{X \rightarrow ZR, \; XY \rightarrow WPQ\}$.)_

---

Problem 5.3: Minimal Cover with Transitive and Left Reductions

**Problem Statement:** Find the minimal cover for: $$F = \{BCD \rightarrow A, \; BC \rightarrow E, \; A \rightarrow F, \; F \rightarrow G, \; C \rightarrow D, \; A \rightarrow G\}$$

Step-by-Step Solution:

1. **Singleton RHS Check:** All dependencies already have a single attribute on the RHS.
2. **Eliminate Redundant Dependencies:**
    - Check $A \rightarrow G$: From $A \rightarrow F$ and $F \rightarrow G$, $A^+$ without $A \rightarrow G$ is $\{A, F, G\}$. Since $G \in A^+$, $A \rightarrow G$ **is redundant and eliminated**.
3. **Left-Reduction on** $BCD \rightarrow A$**:**
    - Check if $D$ is extraneous: Compute $\{BC\}^+$ under current dependencies.
    - From $C \rightarrow D \implies \{BC\}^+ = \{B, C, D, E, A, F, G\}$.
    - Because $D$ is derived by $C$, $BC$ alone derives $A$.
    - Therefore, $D$ **is extraneous**! Replace $BCD \rightarrow A$ with $BC \rightarrow A$.
4. **Final Answer:** $\mathbf{F_c = \{BC \rightarrow A, \; BC \rightarrow E, \; C \rightarrow D, \; A \rightarrow F, \; F \rightarrow G\}}$.

---

Problem 5.4: Irreducible Equivalent of Five FDs

**Problem Statement:** The following functional dependencies hold true for schema $R(V, W, X, Y, Z)$: $$[V \rightarrow W, \; VW \rightarrow X, \; Y \rightarrow VX, \; Y \rightarrow Z]$$ Which of the following is the irreducible equivalent? (A) $\{V \rightarrow W, \; V \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow Z\}$ (B) $\{V \rightarrow W, \; W \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow Z\}$ (C) $\{V \rightarrow W, \; V \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow X, \; Y \rightarrow Z\}$ (D) $\{V \rightarrow W, \; W \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow X, \; Y \rightarrow Z\}$

Step-by-Step Solution:

1. **Decompose RHS:** $\{V \rightarrow W, \; VW \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow X, \; Y \rightarrow Z\}$.
2. **Left-Reduce** $VW \rightarrow X$**:** Compute $V^+$: $V \rightarrow W \implies V^+ = \{V, W\}$. Now $VW \rightarrow X$ fires $\implies X \in V^+$. Since $V$ alone derives $X$, $W$ **is extraneous**. Replace with $V \rightarrow X$.
3. **Eliminate Redundant FDs:** Dependencies: $\{V \rightarrow W, \; V \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow X, \; Y \rightarrow Z\}$. Test $Y \rightarrow X$: Remove it and compute $Y^+$. $Y \rightarrow V \implies V \rightarrow X \implies X \in Y^+$. Therefore, $Y \rightarrow X$ **is redundant and removed**.
4. **Final Answer:** **(A)** $\{V \rightarrow W, \; V \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow Z\}$.

---

Section 6: Decomposition Properties (Lossless Join & Dependency Preservation)

Problem 6.1: Testing Binary Decompositions for Lossless Join

**Problem Statement:** Let $R(A, B, C)$ with $F = \{A \rightarrow B\}$. Analyze the following decompositions:

- **Case 1:** $R_1(A, B)$ and $R_2(A, C)$
- **Case 2:** $R_1(A, B)$ and $R_2(B, C)$

Step-by-Step Solution:

- **Case 1:** $R_1(A, B)$ **and** $R_2(A, C)$
    1. Attribute preservation: $R_1 \cup R_2 = \{A, B, C\} = R$.
    2. Intersection: $R_1 \cap R_2 = \{A\} \neq \emptyset$.
    3. Superkey check: $A^+ = \{A, B\} = R_1$. Common attribute $A$ is a key of $R_1$.
    4. **Result:** **Lossless Join**.
- **Case 2:** $R_1(A, B)$ **and** $R_2(B, C)$
    1. Attribute preservation: $R_1 \cup R_2 = \{A, B, C\} = R$.
    2. Intersection: $R_1 \cap R_2 = \{B\}$.
    3. Superkey check: $B^+ = \{B\}$. $B$ is neither a key of $R_1$ nor of $R_2$.
    4. **Result:** **Lossy Decomposition**.

---

Problem 6.2: Missing Attributes and Disjoint Intersections

**Problem Statement:** Let $R(A, B, C, D, E)$ with $F = \{AB \rightarrow C, \; C \rightarrow D, \; B \rightarrow E\}$. State whether the following decompositions are lossless or lossy:

- **Scheme 1:** $R_1(A, B, C)$ and $R_2(C, D)$
- **Scheme 2:** $R_1(A, B, C)$ and $R_2(D, E)$

Step-by-Step Solution:

- **Scheme 1:** $R_1 \cup R_2 = \{A, B, C, D\} \neq R$. Attribute $E$ is missing. **Lossy**.
- **Scheme 2:** $R_1 \cap R_2 = \emptyset$. No common attribute exists to perform a join. **Lossy**.

---

Problem 6.3: Multi-Table Join Tree Evaluation

**Problem Statement:** Let $R(A, B, C, D, E)$ with $F = \{AB \rightarrow C, \; B \rightarrow D, \; D \rightarrow E\}$. Show that decomposition $D = \{R_1(A, B, C), \; R_2(B, D), \; R_3(D, E)\}$ is lossless.

Step-by-Step Solution:

1. **Join** $R_2(B, D)$ **and** $R_3(D, E)$**:**
    - Common attribute: $R_2 \cap R_3 = \{D\}$.
    - $D^+ = \{D, E\} = R_3 \implies D$ is a key of $R_3$.
    - $R_2$ and $R_3$ merge losslessly into $R_{23}(B, D, E)$.
2. **Join** $R_1(A, B, C)$ **and** $R_{23}(B, D, E)$**:**
    - Common attribute: $R_1 \cap R_{23} = \{B\}$.
    - $B^+ = \{B, D, E\} = R_{23} \implies B$ is a key of $R_{23}$.
    - $R_1$ and $R_{23}$ merge losslessly into $R(A, B, C, D, E)$.
3. **Final Answer:** The decomposition is **Lossless**.

---

Problem 6.4: The Chase Test for Multi-Table Decompositions

**Problem Statement:** Let $R(A, B, C, D, E)$ be decomposed into $\{A, B, C\}, \{B, C, D\}, \{A, C, E\}\}$. Using the Chase test, determine if the decomposition is lossless under: (a) $B \rightarrow E$ and $CE \rightarrow A$ (b) $AC \rightarrow E$ and $BC \rightarrow D$ (c) $A \rightarrow D, \; D \rightarrow E$, and $B \rightarrow D$ (d) $A \rightarrow D, \; CD \rightarrow E$, and $E \rightarrow D$

Step-by-Step Solution for (b):

1. **Construct Initial Chase Table:** Let $a_j$ denote distinguished symbols and $b_{ij}$ non-distinguished symbols:

|Relation|$A$|$B$|$C$|$D$|$E$|
|---|---|---|---|---|---|
|$R_1(A, B, C)$|$a_1$|$a_2$|$a_3$|$b_{14}$|$b_{15}$|
|$R_2(B, C, D)$|$b_{21}$|$a_2$|$a_3$|$a_4$|$b_{25}$|
|$R_3(A, C, E)$|$a_1$|$b_{32}$|$a_3$|$b_{34}$|$a_5$|

1. **Apply** $AC \rightarrow E$**:** Rows 1 and 3 share $A = a_1$ and $C = a_3$. Equate $E$-values: update row 1 to $a_5$.
2. **Apply** $BC \rightarrow D$**:** Rows 1 and 2 share $B = a_2$ and $C = a_3$. Equate $D$-values: update row 1 to $a_4$.
3. **Result on Row 1:** Row 1 becomes $(a_1, a_2, a_3, a_4, a_5)$ (all distinguished symbols).
4. **Final Answer:** **Lossless** for (b).

---

Problem 6.5: GATE 2021 Decomposition Analysis

**Problem Statement:** Consider $R(P, Q, S, T, X, Y, Z, W)$ with dependencies: $$PQ \rightarrow X, \quad P \rightarrow YX, \quad Q \rightarrow Y, \quad Y \rightarrow ZW$$ Evaluate two decomposition schemes:

- $D_1: R_1(P, Q, S, T), \; R_2(P, T, X), \; R_3(Q, Y), \; R_4(Y, Z, W)$
- $D_2: R_1(P, Q, S), \; R_2(T, X), \; R_3(Q, Y), \; R_4(Y, Z, W)$

Which one of the following options is correct? (A) $D_1$ is a lossless decomposition, but $D_2$ is a lossy decomposition (B) $D_1$ is a lossy decomposition, but $D_2$ is a lossless decomposition (C) Both $D_1$ and $D_2$ are lossless decompositions (D) Both $D_1$ and $D_2$ are lossy decompositions

Step-by-Step Solution:

- **Analysis of** $D_1$**:**
    1. Merge $R_3(Q, Y)$ and $R_4(Y, Z, W)$: Intersection is $\{Y\}$. Since $Y \rightarrow ZW$, $Y^+ = \{Y, Z, W\} = R_4 \implies$ **Lossless**; forms $R_{34}(Q, Y, Z, W)$.
    2. Merge $R_1(P, Q, S, T)$ and $R_2(P, T, X)$: Intersection is $\{P, T\}$. Since $P \rightarrow YX$, $\{P, T\}^+ = \{P, T, Y, X, Z, W\} \supseteq R_2 \implies$ **Lossless**; forms $R_{12}(P, Q, S, T, X)$.
    3. Merge $R_{12}$ and $R_{34}$: Intersection is $\{Q\}$. Since $Q \rightarrow Y \rightarrow ZW$, $Q^+ = \{Q, Y, Z, W\} = R_{34} \implies$ **Lossless**.
    4. $D_1$ is **Lossless**.
- **Analysis of** $D_2$**:**
    - In $D_2$, table $R_2$ is $(T, X)$. Attribute $T$ appears **nowhere else** across the remaining sub-relations $R_1(P, Q, S)$, $R_3(Q, Y)$, or $R_4(Y, Z, W)$.
    - The intersection of $R_2$ with all other tables is strictly $\{X\}$.
    - Compute closure: $X^+ = \{X\}$. $X$ cannot derive $T$.
    - Thus, $T$ cannot be recovered through a lossless join. $D_2$ is **Lossy**.
- **Final Answer:** **(A)** $D_1$ **is a lossless decomposition, but** $D_2$ **is a lossy decomposition**.

---

Problem 6.6: Dependency Preservation Verification

**Problem Statement:** Let $R(A, B, C, D)$ with dependencies $F = \{A \rightarrow B, \; B \rightarrow C, \; C \rightarrow D, \; D \rightarrow B\}$. Decomposition: $R_1(AB), \; R_2(BC), \; R_3(BD)$. Is dependency preservation satisfied?

Step-by-Step Solution:

1. **Find Local Dependencies for Sub-relations:**
    - $R_1(AB): F_1 = \{A \rightarrow B\}$
    - $R_2(BC): F_2 = \{B \rightarrow C, \; C \rightarrow B\}$ (Since $C \rightarrow D \rightarrow B$, $C \rightarrow B$ holds)
    - $R_3(BD): F_3 = \{B \rightarrow D, \; D \rightarrow B\}$ (Since $B \rightarrow C \rightarrow D$, $B \rightarrow D$ holds)
2. **Combine Local Sets:** $G = F_1 \cup F_2 \cup F_3 = \{A \rightarrow B, \; B \rightarrow C, \; C \rightarrow B, \; B \rightarrow D, \; D \rightarrow B\}$.
3. **Verify Each Original Dependency Under** $G$**:**
    - $A \rightarrow B$: present directly in $G$.
    - $B \rightarrow C$: present directly in $G$.
    - $D \rightarrow B$: present directly in $G$.
    - **Test** $C \rightarrow D$**:** Compute $C^+_G$: $C \rightarrow B \implies B \rightarrow D \implies C^+_G = \{C, B, D\}$. Since $D \in C^+_G$, $C \rightarrow D$ is preserved!
4. **Final Answer:** **Dependency Preservation is SATISFIED (Preserved)**.

---

Section 7: Normal Form Analysis (1NF, 2NF, 3NF, BCNF)

Problem 7.1: Identifying Highest Normal Form (GATE 2008)

**Problem Statement:** Let $R(A, B, C, D, E, P, G)$ be a relational schema with: $$F = \{AB \rightarrow CD, \; DE \rightarrow P, \; C \rightarrow E, \; P \rightarrow C, \; B \rightarrow G\}$$ The relational schema $R$ is: (A) in BCNF (B) in 3NF, but not in BCNF (C) in 2NF, but not in 3NF (D) not in 2NF

Step-by-Step Solution:

1. **Compute Candidate Key:**
    - Attributes $A$ and $B$ never appear on the RHS. $AB$ must be part of every candidate key.
    - $\{AB\}^+ = \{A, B, C, D, E, P, G\} = R$. Unique Candidate Key = $\mathbf{AB}$.
2. **Classify Attributes:**
    - Prime attributes: $\{A, B\}$.
    - Non-prime attributes: $\{C, D, E, P, G\}$.
3. **Inspect Dependencies:**
    - Check $B \rightarrow G$:
        - LHS is $B$, which is a **proper subset** of candidate key $AB$.
        - RHS is $G$, which is a **non-prime attribute**.
        - This defines a **Partial Dependency**!
4. **Final Answer:** **(D) not in 2NF**.

---

Problem 7.2: Normal Form of Schema with Partial Dependencies

**Problem Statement:** A table has fields $F_1, F_2, F_3, F_4, F_5$ with dependencies: $$F_1 \rightarrow F_3, \quad F_2 \rightarrow F_4, \quad (F_1, F_2) \rightarrow F_5$$ In terms of Normalization, this table is in: (A) 1NF (B) 2NF (C) 3NF (D) None of these

Step-by-Step Solution:

1. **Candidate Key:** $\{F_1, F_2\}^+ = \{F_1, F_2, F_3, F_4, F_5\} = R$. Candidate Key is $\{F_1, F_2\}$.
2. **Prime vs. Non-Prime:** Prime: $\{F_1, F_2\}$; Non-prime: $\{F_3, F_4, F_5\}$.
3. **Check Dependencies:** In $F_1 \rightarrow F_3$, $F_1 \subset \{F_1, F_2\}$ determines non-prime $F_3$. This is a partial dependency.
4. **Final Answer:** **(A) 1NF**.

---

Problem 7.3: Symmetric Dependencies in Student Performance (GATE 2004)

**Problem Statement:** The relation scheme `Student Performance(name, courseNo, rollNo, grade)` has functional dependencies:

- $\{\text{name}, \text{courseNo}\} \rightarrow \text{grade}$
- $\{\text{rollNo}, \text{courseNo}\} \rightarrow \text{grade}$
- $\text{name} \rightarrow \text{rollNo}$
- $\text{rollNo} \rightarrow \text{name}$

The highest normal form of this relation scheme is: (A) 2NF (B) 3NF (C) BCNF (D) 4NF

Step-by-Step Solution:

1. **Find Candidate Keys:**
    - $\{\text{name}, \text{courseNo}\}^+ = R \implies \mathbf{\{\text{name}, \text{courseNo}\}}$ is Candidate Key 1.
    - $\{\text{rollNo}, \text{courseNo}\}^+ = R \implies \mathbf{\{\text{rollNo}, \text{courseNo}\}}$ is Candidate Key 2.
2. **Classify Attributes:**
    - Prime: $\{\text{name}, \text{rollNo}, \text{courseNo}\}$.
    - Non-prime: $\{\text{grade}\}$.
3. **Test BCNF:** In $\text{name} \rightarrow \text{rollNo}$, `name` is not a superkey ($\text{name}^+ = \{\text{name}, \text{rollNo}\} \neq R$). Fails BCNF.
4. **Test 3NF:**
    - In $\text{name} \rightarrow \text{rollNo}$, RHS (`rollNo`) is prime. Satisfies 3NF.
    - In $\text{rollNo} \rightarrow \text{name}$, RHS (`name`) is prime. Satisfies 3NF.
    - For both composite dependencies determining `grade`, the LHS is a superkey. Satisfies 3NF.
5. **Final Answer:** **(B) 3NF**.

---

Problem 7.4: Library Database Evaluation (GATE 2008)

**Problem Statement:** Consider schemas for a library database:

- `Book(Title, Author, Catalog_no, Publisher, Year, Price)`
- `Collection(Title, Author, Catalog_no)`

Dependencies:

- **I.** $\text{Title, Author} \rightarrow \text{Catalog\_no}$
- **II.** $\text{Catalog\_no} \rightarrow \text{Title, Author, Publisher, Year}$
- **III.** $\text{Publisher, Title, Year} \rightarrow \text{Price}$

Assume `Publisher, Title, Year` is determined by `Catalog_no`. Assume `{Author, Title}` is the primary key for both schemas. Which of the following statements is true? (A) Both Book and Collection are in BCNF (B) Both Book and Collection are in 3NF only (C) Book is in 2NF and Collection in 3NF (D) Both Book and Collection are in 2NF only

Step-by-Step Solution:

1. **Analyze** **Collection(Title, Author, Catalog_no)****:**
    - Candidate Keys: `{Title, Author}` and `{Catalog_no}`.
    - All attributes in `Collection` are prime.
    - Because every attribute is prime, **Collection** **is in 3NF**.
    - In $\text{Title, Author} \rightarrow \text{Catalog\_no}$ and $\text{Catalog\_no} \rightarrow \text{Title, Author}$, both left-hand sides are superkeys.
    - Thus, `Collection` is also in **BCNF** (and therefore in 3NF).
2. **Analyze** **Book****:**
    - In `Book`, Candidate Keys are `{Title, Author}` and `{Catalog_no}`.
    - Prime: `Title, Author, Catalog_no`.
    - Non-prime: `Publisher, Year, Price`.
    - Consider dependency $\text{Catalog\_no} \rightarrow \text{Publisher, Year}$:
        - LHS (`Catalog_no`) is a candidate key (superkey). Full dependency.
    - Consider $\text{Publisher, Title, Year} \rightarrow \text{Price}$:
        - LHS is `{Publisher, Title, Year}`. Is this a superkey?
        - No. `Publisher, Title, Year` does not determine `Author` or `Catalog_no`, so it is not a superkey. Since `Price` is non-prime, this dependency violates 3NF.
    - Does it violate 2NF? There are no partial dependencies on candidate keys. Thus, `Book` is in 2NF.
3. **Final Answer:** **(C) Book is in 2NF and Collection in 3NF**.

---

Problem 7.5: 3NF but Not in BCNF (GATE 2018)

**Problem Statement:** Consider four relational schemas with non-trivial dependencies:

- **Schema I:** `Registration(rollno, courses)` where `courses` is set-valued; $\text{rollno} \rightarrow \text{courses}$.
- **Schema II:** `Registration(rollno, courseid, email)`; dependencies: $\{\text{rollno}, \text{courseid}\} \rightarrow \text{email}$, $\text{email} \rightarrow \text{rollno}$.
- **Schema III:** `Registration(rollno, courseid, marks, grade)`; dependencies: $\{\text{rollno}, \text{courseid}\} \rightarrow \{\text{marks}, \text{grade}\}$, $\text{marks} \rightarrow \text{grade}$.
- **Schema IV:** `Registration(rollno, courseid, credit)`; dependencies: $\{\text{rollno}, \text{courseid}\} \rightarrow \text{credit}$, $\text{courseid} \rightarrow \text{credit}$.

Which one of the relational schemas is in **3NF but not in BCNF**? (A) Schema I (B) Schema II (C) Schema III (D) Schema IV

Step-by-Step Solution:

- **Schema I:** `courses` is non-atomic (set-valued). Violates 1NF.
- **Schema II:**
    - Candidate Keys: $\{\text{rollno}, \text{courseid}\}$ and $\{\text{email}, \text{courseid}\}$.
    - Prime attributes: `rollno, courseid, email`.
    - **All attributes are prime**, so Schema II is **automatically in 3NF**!
    - In $\text{email} \rightarrow \text{rollno}$, `email` is not a superkey. Violates BCNF.
    - **Matches condition: 3NF but NOT BCNF.**
- **Schema III:** `marks` is non-prime, determining non-prime `grade`. Transitive dependency violates 3NF (in 2NF).
- **Schema IV:** `courseid` is a proper subset of key determining non-prime `credit`. Partial dependency violates 2NF (in 1NF).
- **Final Answer:** **(B) Schema II**.

---

Problem 7.6: Cyclic Functional Dependencies with Trailing Non-Primes

**Problem Statement:** Find the highest normal form satisfied by relation $R(A, B, C, D, E, F)$ with dependencies: $$AB \rightarrow C, \quad C \rightarrow DE, \quad E \rightarrow F, \quad F \rightarrow A$$

Step-by-Step Solution:

1. **Find Candidate Keys:**
    - Attribute $B$ never appears on the RHS; $B$ is essential.
    - Trace closures:
        - $\{AB\}^+ = \{A, B, C, D, E, F\} = R \implies \mathbf{AB}$ is a Candidate Key.
        - From $F \rightarrow A$, replace $A$ with $F \implies \{FB\}^+ = \{F, B, A, C, D, E\} = R \implies \mathbf{FB}$ is a Candidate Key.
        - From $E \rightarrow F$, replace $F$ with $E \implies \{EB\}^+ = \{E, B, F, A, C, D\} = R \implies \mathbf{EB}$ is a Candidate Key.
        - From $C \rightarrow E$, replace $E$ with $C \implies \{CB\}^+ = \{C, B, D, E, F, A\} = R \implies \mathbf{CB}$ is a Candidate Key.
2. **Classify Attributes:**
    - Prime attributes: $\{A, B, C, E, F\}$.
    - Non-prime attribute: $\{D\}$.
3. **Test 2NF (Check for Partial Dependencies):**
    - Check proper subsets of candidate keys determining non-prime $D$:
        - Subsets of $AB$: $A^+ = \{A\}$, $B^+ = \{B\}$.
        - Subsets of $CB$: $C^+ = \{C, D, E, F, A\}$.
    - Notice that $C \subset CB$ (proper subset of candidate key $CB$) and $C^+ \supseteq D$ (where $D$ is non-prime)!
    - Dependency $C \rightarrow D$ is a **Partial Dependency**!
4. **Final Answer:** The highest normal form is **1NF** (not in 2NF).

---

Section 8: Step-by-Step Normal Form Decompositions

Problem 8.1: Normalization from 1NF to 2NF

**Problem Statement:** Decompose $R(A, B, C, D)$ with $F = \{AB \rightarrow C, \; B \rightarrow D\}$ into 2NF.

Step-by-Step Solution:

1. **Identify the Problem:** Candidate Key is $AB$. Non-prime attributes are $C, D$.
2. Dependency $B \rightarrow D$ has a proper subset of key $B$ determining non-prime $D$.
3. **Decompose:**
    - Take the closure of the offending determinant: $B^+ = \{B, D\}$.
    - Sub-relation 1: $R_2(B, D)$ with Candidate Key $B$.
    - Sub-relation 2: Remove derived non-prime $D$ from $R \implies R_1(A, B, C)$ with Candidate Key $AB$.
4. **Verification:**
    - Common attribute: $R_1 \cap R_2 = \{B\}$ (Key of $R_2$) $\implies$ **Lossless Join**.
    - $AB \rightarrow C$ is in $R_1$; $B \rightarrow D$ is in $R_2$ $\implies$ **Dependency Preserved**.
5. **Final Answer:** $R_1(A, B, C)$ and $R_2(B, D)$.

---

Problem 8.2: Multi-Branching 2NF Decomposition

**Problem Statement:** Decompose $R(A, B, C, D)$ with $F = \{A \rightarrow B, \; C \rightarrow D\}$ into 2NF.

Step-by-Step Solution:

1. Candidate Key is $AC$. Prime: $A, C$; Non-prime: $B, D$.
2. Both $A \rightarrow B$ and $C \rightarrow D$ are partial dependencies.
3. **Decompose:**
    - From $A \rightarrow B$: Create $R_2(A, B)$ with key $A$.
    - From $C \rightarrow D$: Create $R_3(C, D)$ with key $C$.
    - Retain candidate key attributes: $R_1(A, C)$ with key $AC$.
4. **Final Answer:** $R_1(A, C), \; R_2(A, B), \; R_3(C, D)$.

---

Problem 8.3: Full Normalization from 1NF to 3NF

**Problem Statement:** Decompose $R(A, B, C, D, E, F, G)$ with Candidate Key $AB$ and: $$F = \{AB \rightarrow C, \quad C \rightarrow D, \quad B \rightarrow E, \quad E \rightarrow F, \quad A \rightarrow G\}$$

Step-by-Step Solution:

1. **Stage 1: Decompose to 2NF (Eliminate Partial Dependencies):**
    - Partial dependencies: $B \rightarrow E$ (and $B \rightarrow F$) and $A \rightarrow G$.
    - $B^+ = \{B, E, F\} \implies$ Create $R_2(B, E, F)$.
    - $A^+ = \{A, G\} \implies$ Create $R_3(A, G)$.
    - Remaining attributes: $R_1(A, B, C, D)$ with key $AB$.
2. **Stage 2: Decompose to 3NF (Eliminate Transitive Dependencies):**
    - In $R_1(A, B, C, D)$: $C \rightarrow D$ is a transitive dependency ($C$ is not a superkey, $D$ is non-prime).
        - $C^+ = \{C, D\} \implies$ Create $R_{12}(C, D)$ with key $C$.
        - Remaining: $R_{11}(A, B, C)$ with key $AB$.
    - In $R_2(B, E, F)$: $E \rightarrow F$ is a transitive dependency ($E$ is not a superkey, $F$ is non-prime).
        - $E^+ = \{E, F\} \implies$ Create $R_{22}(E, F)$ with key $E$.
        - Remaining: $R_{21}(B, E)$ with key $B$.
    - In $R_3(A, G)$: Key is $A$; already in 3NF/BCNF.
3. **Final Answer:** The final 3NF relations are: $$\mathbf{R_{11}(A, B, C), \quad R_{12}(C, D), \quad R_{21}(B, E), \quad R_{22}(E, F), \quad R_3(A, G)}$$

---

Problem 8.4: BCNF Decomposition with Dependency Preservation

**Problem Statement:** Decompose $R(A, B, C, D, E)$ with dependencies: $$F = \{AB \rightarrow C, \quad BC \rightarrow A, \quad AC \rightarrow B\}$$

Step-by-Step Solution:

1. **Find Candidate Keys:** Attributes $D, E$ are not present in $F$. They must be part of every candidate key.
    - Candidate keys: $ABDE, BCDE, ACDE$.
2. **Analyze BCNF Violations:**
    - For $AB \rightarrow C$, LHS ($AB$) is not a superkey (missing $D, E$).
3. **Decompose:**
    - Sub-relation 1: $R_2(A, B, C)$ with dependencies $\{AB \rightarrow C, BC \rightarrow A, AC \rightarrow B\}$. Here $AB, BC, AC$ are candidate keys, so $R_2$ is in **BCNF**.
    - Sub-relation 2: $R_1(A, B, D, E)$ with key $ABDE$; in **BCNF**.
4. **Properties:**
    - Common attribute: $R_1 \cap R_2 = \{A, B\}$ (Key of $R_2$) $\implies$ **Lossless Join**.
    - All functional dependencies are preserved in $R_2 \implies$ **Dependency Preserved**!
5. **Final Answer:** $R_1(A, B, D, E)$ and $R_2(A, B, C)$.

---

Problem 8.5: BCNF Decomposition Sacrificing Dependency Preservation

**Problem Statement:** Decompose $R(A, B, C)$ with dependencies $F = \{AB \rightarrow C, \; C \rightarrow A\}$ into BCNF.

Step-by-Step Solution:

1. **Candidate Keys:** $AB$ and $BC$.
2. **Prime Attributes:** $A, B, C$ (all attributes are prime).
3. **Normal Form Check:** Because all attributes are prime, $R$ is in 3NF. However, in $C \rightarrow A$, $C$ is not a superkey, so $R$ violates BCNF.
4. **Decompose on Offending Dependency** $C \rightarrow A$**:**
    - $R_2(C, A)$ with key $C$ (in BCNF).
    - $R_1(C, B)$ with key $CB$ (in BCNF).
5. **Verify Properties:**
    - Common attribute $R_1 \cap R_2 = \{C\}$ (Key of $R_2$) $\implies$ **Lossless Join**.
    - Can we enforce $AB \rightarrow C$? $A$ and $B$ reside in different relations. **Dependency** $AB \rightarrow C$ **is LOST**!
6. **Final Answer:** $R_1(C, B)$ and $R_2(C, A)$ with loss of dependency $AB \rightarrow C$.

---

Section 9: Quick-Reference Decision Table for Normal Forms

|Normal Form|Condition to Test for Every Non-Trivial FD $X \rightarrow A$|What It Strictly Prohibits|Can It Preserve Dependencies?|Can It Guarantee Lossless Join?|
|---|---|---|---|---|
|**1NF**|Domain of each attribute contains only atomic values|Multi-valued, nested, or set-valued attributes|Yes|Yes|
|**2NF**|$X$ is not a proper subset of any Candidate Key, **OR** $A$ is prime|**Partial Dependencies:** $\text{Proper Subset of CK} \rightarrow \text{Non-Prime}$|Yes|Yes|
|**3NF**|$X$ is a Superkey, **OR** $A$ is a Prime Attribute|**Transitive Dependencies:** $\text{Non-Key} \rightarrow \text{Non-Prime}$|**Always Yes** (via 3NF synthesis)|**Always Yes**|
|**BCNF**|$X$ **MUST be a Superkey** (No exceptions)|Any functional dependency where the determinant is not a superkey|**May be lost**|**Always Yes**|
