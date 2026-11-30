Relational Anomalies & The Purpose of Normalization

Why Normalization Is Required

In an un-normalized relational database design, multiple real-world concepts or entities are often crammed into a single table. This introduces **data redundancy**—the unnecessary repetition of identical data values across multiple rows.

Data redundancy consumes excess storage and introduces three operational errors known as **data modification anomalies**:

```
                       Un-Normalized Schema (High Redundancy)
                                        │
             ┌──────────────────────────┼──────────────────────────┐
             ▼                          ▼                          ▼
      Update Anomaly             Insertion Anomaly          Deletion Anomaly
  ("Double Work" Hazard)       ("The Blocker" Hazard)   ("Accidental Loss" Hazard)
             │                          │                          │
  Modifying shared data in    Cannot insert new entity   Deleting one entity
  one row leaves conflicting  data without inventing     unintentionally purges
  stale values elsewhere.     dummy / NULL key values.   unrelated entity records.
```

---

The Three Modification Anomalies

Consider an un-normalized table: `Student_Course(StudentID, StudentName, City, CourseCode, CourseName, CourseFee)`:

|StudentID (PK)|StudentName|City|CourseCode (PK)|CourseName|CourseFee|
|---|---|---|---|---|---|
|101|Aditya|Varanasi|CS-10|DBMS|₹4,000|
|101|Aditya|Varanasi|MA-20|DM|₹3,500|
|102|Anjali|Patna|CS-10|DBMS|₹4,000|
|103|Vikram|Delhi|CS-10|DBMS|₹4,000|

1. Update Anomaly (The "Double Work / Inconsistency" Problem)

- **Scenario:** The college increases the course fee for "DBMS" (CS-10) from ₹4,000 to ₹4,500.
- **The Problem:** The string `"DBMS"` and its fee appear in three distinct rows. A database update must locate and rewrite every single row.
- **The Hazard:** If the application updates rows for Aditya and Anjali but fails or gets interrupted before updating Vikram's row, the database enters an inconsistent state where the exact same course displays two conflicting fee amounts.

2. Insertion Anomaly (The "Blocker" Problem)

- **Scenario:** The department introduces a new elective course: "Cloud Computing" (CS-50) with a fee of ₹6,000, but no student has enrolled in it yet.
- **The Problem:** In this table, `StudentID` is part of the composite primary key `{StudentID, CourseCode}`.
- **The Hazard:** Under the **Entity Integrity Constraint**, primary key columns **cannot contain** **NULL**. Because no student has enrolled yet, we cannot store the course code, name, or fee without inserting a dummy student record. The schema blocks valid data insertion.

3. Deletion Anomaly (The "Accidental Loss" Problem)

- **Scenario:** Aditya (101) is the only student enrolled in Discrete Mathematics ("DM", MA-20). He decides to drop the course.
- **The Problem:** Deleting Aditya's enrollment requires deleting the second row of the table.
- **The Hazard:** Removing that tuple erases Aditya's enrollment, but **also purges the record that course MA-20 exists**, along with its title and fee. Deleting an entity record unintentionally destroys independent course catalog data.

---

Resolving Anomalies via Decomposition

To eliminate these anomalies, the relation is decomposed into smaller, structured relations linked by foreign keys:

1. `Student(StudentID, StudentName, City)` with Primary Key: `StudentID`
2. `Course(CourseCode, CourseName, CourseFee)` with Primary Key: `CourseCode`
3. `Enrollment(StudentID, CourseCode)` with Primary Key: `{StudentID, CourseCode}`

```
      Student Table                   Course Table
   ┌───────────┬─────────────┐     ┌────────────┬───────────┐
   │ StudentID │ StudentName │     │ CourseCode │ CourseFee │
   ├───────────┼─────────────┤     ├────────────┼───────────┤
   │    101    │ Aditya      │     │   CS-10    │   ₹4,000  │
   │    102    │ Anjali      │     │   MA-20    │   ₹3,500  │
   └───────────┴─────────────┘     └────────────┴───────────┘
                 ▲                               ▲
                 │                               │
                 └───────┐               ┌───────┘
                   Enrollment Table (Junction)
                 ┌───────────┬────────────┐
                 │ StudentID │ CourseCode │
                 ├───────────┼────────────┤
                 │    101    │   CS-10    │
                 │    101    │   MA-20    │
                 └───────────┴────────────┘
```

- **No Update Anomaly:** The fee for DBMS exists in exactly one place (the `Course` table). Updating it changes one row.
- **No Insertion Anomaly:** A new course like "Cloud Computing" is inserted directly into `Course` with no student enrollment needed.
- **No Deletion Anomaly:** If Aditya drops course MA-20, only the referencing row in `Enrollment` is removed. The record for MA-20 remains intact in `Course`.

---

Decomposition Properties: Lossless Join & Dependency Preservation

Decomposition must not distort data or discard functional constraints. A well-designed decomposition must satisfy two fundamental properties:

```
                            Properties of a Valid Decomposition
                                            │
            ┌───────────────────────────────┴───────────────────────────────┐
            ▼                                                               ▼
  1. Lossless Join (LLJ)                                          2. Dependency Preservation (DP)
     (NON-NEGOTIABLE REQUIREMENT)                                    (DESIRABLE PERFORMANCE PROPERTY)
  Recombining tables via Natural Join                             All original functional constraints can
  yields EXACTLY the original relation instance:                  be verified locally without performing
         R1 ⋈ R2 ⋈ ... ⋈ Rk = R                                   expensive cross-table natural joins:
  No missing tuples; NO SPURIOUS (fake) tuples.                          (F1 ∪ F2 ∪ ... ∪ Fk)+ = F+
```

---

Lossless Join Decomposition vs. Lossy Decomposition

- **Lossless Join Decomposition:** When sub-relations are recombined using a natural join ($\bowtie$), the reconstructed relation contains **identical tuples** to the original table $R$: $$R_1 \bowtie R_2 \bowtie \dots \bowtie R_k = R$$
- **Lossy Decomposition:** When recombined, the natural join produces extra, incorrect tuples called **spurious tuples**: $$R \subset (R_1 \bowtie R_2)$$ _Note on Terminology:_ The word "lossy" does not mean records were dropped; it means **logical precision and data integrity were lost** due to the creation of false records that never existed originally.

---

Demonstrating Lossless vs. Lossy via Concrete Data

Consider bank account relation `Account(AccNo, Branch, Balance)`:

|AccNo|Branch|Balance|
|---|---|---|
|1001|Varanasi|₹5,000|
|1002|Varanasi|₹9,000|

Scenario A: Lossless Decomposition onto Common Key `AccNo`

Decompose into $R_1(\text{AccNo}, \text{Branch})$ and $R_2(\text{AccNo}, \text{Balance})$:

$$R_1: \begin{array}{|c|c|} \hline \text{AccNo} & \text{Branch} \\ \hline 1001 & \text{Varanasi} \\ 1002 & \text{Varanasi} \\ \hline \end{array} \qquad R_2: \begin{array}{|c|c|} \hline \text{AccNo} & \text{Balance} \\ \hline 1001 & ₹5,000 \\ 1002 & ₹9,000 \\ \hline \end{array}$$

Perform Natural Join $R_1 \bowtie R_2$ on common attribute `AccNo`:

- `(1001, Varanasi)` joins only with `(1001, ₹5000)`.
- `(1002, Varanasi)` joins only with `(1002, ₹9000)`.
- Result: Exactly the original 2 tuples. **Lossless!**

Scenario B: Lossy Decomposition onto Non-Key Common Attribute `Branch`

Decompose into $R_1(\text{AccNo}, \text{Branch})$ and $R_2(\text{Branch}, \text{Balance})$:

$$R_1: \begin{array}{|c|c|} \hline \text{AccNo} & \text{Branch} \\ \hline 1001 & \text{Varanasi} \\ 1002 & \text{Varanasi} \\ \hline \end{array} \qquad R_2: \begin{array}{|c|c|} \hline \text{Branch} & \text{Balance} \\ \hline \text{Varanasi} & ₹5,000 \\ \text{Varanasi} & ₹9,000 \\ \hline \end{array}$$

Perform Natural Join $R_1 \bowtie R_2$ on common attribute `Branch`:

- `(1001, Varanasi)` joins with `(Varanasi, ₹5000)` $\implies (1001, \text{Varanasi}, ₹5000)$ [Valid]
- `(1001, Varanasi)` joins with `(Varanasi, ₹9000)` $\implies \mathbf{(1001, \text{Varanasi}, ₹9000)}$ **[SPURIOUS!]**
- `(1002, Varanasi)` joins with `(Varanasi, ₹5000)` $\implies \mathbf{(1002, \text{Varanasi}, ₹5000)}$ **[SPURIOUS!]**
- `(1002, Varanasi)` joins with `(Varanasi, ₹9000)` $\implies (1002, \text{Varanasi}, ₹9000)$ [Valid]

The result contains 4 rows instead of 2. Two spurious tuples appeared because `Branch` is not a key in either table. The system cannot distinguish which balance belongs to which account.

---

The Formal Mathematical Test for Lossless Join (Binary Decomposition)

A decomposition of relation $R$ into two sub-relations $R_1$ and $R_2$ is **lossless** if and only if all three of the following conditions are met:

\[\begin{aligned} \text{1. Attribute Preservation:} &\quad R_1 \cup R_2 = R \\ \text{2. Non-Empty Intersection:} &\quad R_1 \cap R_2 \neq \emptyset \\ \text{3. Common Attribute Superkey Rule:} &\quad (R_1 \cap R_2) \rightarrow R_1 \quad \mathbf{OR} \quad (R_1 \cap R_2) \rightarrow R_2 \end{aligned}\]

_In plain terms:_ The common attribute(s) between the two tables **must form a superkey (or candidate key) of at least one of the decomposed tables**.

```
                           Binary Lossless Join Test
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
     Check Condition 1 & 2                                 Check Condition 3
     • Does R1 ∪ R2 = R?                                   Compute closure of common attributes:
     • Is R1 ∩ R2 ≠ ∅?                                            (R1 ∩ R2)+
            │                                                     │
            └──────────────────────────┬──────────────────────────┘
                                       ▼
                       Does closure cover all of R1 OR all of R2?
                       • YES ──► Lossless Join (LLJ) ✓
                       • NO  ──► Lossy Join (Spurious Tuples Generated) ✗
```

Worked Example: Binary Lossless Check

**Problem:** Let $R(A, B, C)$ with $F = \{A \rightarrow B\}$. Test two decomposition schemes:

1. $D_1 = \{R_1(A, B), R_2(A, C)\}$
    - $R_1 \cup R_2 = \{A, B, C\} = R$ (Preserved).
    - $R_1 \cap R_2 = \{A\}$.
    - Check closure of common attribute: $A^+ = \{A, B\} = R_1$.
    - Since $A$ is a key of $R_1$, $\mathbf{D_1}$ **is Lossless**.
2. $D_2 = \{R_1(A, B), R_2(B, C)\}$
    - $R_1 \cup R_2 = \{A, B, C\} = R$.
    - $R_1 \cap R_2 = \{B\}$.
    - Compute closure: $B^+ = \{B\}$.
    - $B$ cannot determine $R_1$ ($\{A, B\}$) nor $R_2$ ($\{B, C\}$).
    - $\mathbf{D_2}$ **is Lossy**.

---

Lossless Testing for Multi-Relation Decompositions (The Join Tree Method)

When a relation is decomposed into 3 or more tables ($R_1, R_2, R_3, \dots, R_k$), evaluate pair-wise joins sequentially:

```
  Decomposition: R1(A,B,C), R2(B,D), R3(D,E) with F = {AB ──► C, B ──► D, D ──► E}
  ───────────────────────────────────────────────────────────────────────────────
  Step 1: Test R2 and R3
          Common attributes: R2 ∩ R3 = {D}
          Compute D+ = {D, E} = R3  ──► D is a superkey of R3!
          Result: R2 and R3 combine losslessly into R23(B, D, E)

  Step 2: Test R1 and R23
          Common attributes: R1 ∩ R23 = {B}
          Compute B+ = {B, D, E} = R23  ──► B is a superkey of R23!
          Result: R1 and R23 combine losslessly into R123(A, B, C, D, E) = R

  Conclusion: The entire decomposition is LOSSLESS!
```

---

Dependency Preservation Test

Let relation $R$ with FD set $F$ be decomposed into $R_1, R_2, \dots, R_k$.

- For each sub-relation $R_i$, its local functional dependencies $F_i$ are those implied by $F$ using attributes exclusively within $R_i$: $$F_i = \{X \rightarrow Y \in F^+ \mid X \cup Y \subseteq R_i\}$$
- Let $F' = F_1 \cup F_2 \cup \dots \cup F_k$.
- The decomposition is **Dependency Preserving** if: $$(F')^+ = F^+$$
- **Practical Test:** For every original dependency $X \rightarrow Y \in F$, can $X \rightarrow Y$ be derived using dependencies in $F'$?
    - If every $X \rightarrow Y \in F$ is derived $\implies$ **Preserved**.
    - If even one dependency cannot be derived without joining tables $\implies$ **Not Preserved**.

Step-by-Step Dependency Preservation Example

**Problem:** Given $R(A, B, C, D)$ with $F = \{AB \rightarrow CD, \; D \rightarrow A\}$. Decomposition: $R_1(A, D)$ and $R_2(B, C, D)$.

1. **Find Local Dependencies:**
    - In $R_1(A, D)$: $D \rightarrow A$ contains only attributes in $R_1$. $F_1 = \{D \rightarrow A\}$.
    - In $R_2(B, C, D)$:
        - Compute closures using $F$: $B^+ = \{B\}$, $C^+ = \{C\}$, $D^+ = \{D, A\}$. $\{BD\}^+ = \{B, D, A\} \cup \{C\} = \{A, B, C, D\}$. Projecting onto $R_2$: $BD \rightarrow C$ is valid in $R_2$. $F_2 = \{BD \rightarrow C\}$.
2. **Combine Local Sets:** $F' = F_1 \cup F_2 = \{D \rightarrow A, \; BD \rightarrow C\}$.
3. **Verify Each Original Dependency Under** $F'$**:**
    - **Test** $D \rightarrow A$**:** Directly in $F_1$ $\implies$ **Preserved ✓**.
    - **Test** $AB \rightarrow CD$**:** Compute $\{AB\}^+$ using only $F' = \{D \rightarrow A, \; BD \rightarrow C\}$:
        - Initial: $\{AB\}^+ = \{A, B\}$.
        - Check $D \rightarrow A$: We don't have $D$. Cannot fire.
        - Check $BD \rightarrow C$: We don't have $D$. Cannot fire.
        - Final closure: $\{AB\}^+ = \{A, B\}$.
        - Attributes $C$ and $D$ cannot be derived!
4. **Conclusion:** The dependency $AB \rightarrow CD$ is **lost**. The decomposition is **NOT dependency preserving**.

---

Prime vs. Non-Prime Attributes

The classification of attributes forms the foundation of all normal form definitions:

```
                          All Attributes in Relation Schema R
                                           │
            ┌──────────────────────────────┴──────────────────────────────┐
            ▼                                                             ▼
     Prime Attribute                                              Non-Prime Attribute
  An attribute that is a member of                              An attribute that is NOT part
  AT LEAST ONE Candidate Key.                                   of ANY Candidate Key.
```

- **Candidate Keys:** Calculate **all** candidate keys of $R$.
- **Prime Attributes (**$\text{Prime}$**):** $$\text{Prime} = \bigcup_{i} CK_i$$
- **Non-Prime Attributes (**$\text{Non-Prime}$**):** $$\text{Non-Prime} = R \setminus \text{Prime}$$

Calculation Example

Let $R(A, B, C, D)$ have Candidate Keys $AB$ and $BC$:

- Prime attributes: $A, B, C$ (since $A, B \in AB$ and $B, C \in BC$).
- Non-prime attributes: $D$ (does not appear in any candidate key).

---

The Normal Forms: 1NF through BCNF

Normalization organizes relations through progressively stricter structural filters:

```
       ┌─────────────────────────────────────────────────────────┐
       │ 1NF: Atomic attribute values (no repeating groups/sets) │
       │   ┌─────────────────────────────────────────────────────┤
       │   │ 2NF: 1NF + No Partial Dependencies                 │
       │   │   ┌─────────────────────────────────────────────────┤
       │   │   │ 3NF: 2NF + No Transitive Dependencies           │
       │   │   │   ┌─────────────────────────────────────────────┤
       │   │   │   │ BCNF: Every determinant is a Superkey       │
       │   │   │   └─────────────────────────────────────────────┘
```

---

First Normal Form (1NF)

- **Definition:** A relation $R$ is in 1NF if and only if all attribute values are **atomic** (indivisible single units of data).
- **Violations:** Multi-valued attributes, comma-separated lists, nested relations, or repeating attribute groups.
- _Example Violation:_ A department table where attribute `Locations` contains `{'Bellaire', 'Sugarland', 'Houston'}` for department 5 violates 1NF. It is converted to 1NF by creating a separate tuple for each location value: `(5, 'Bellaire')`, `(5, 'Sugarland')`, `(5, 'Houston')`.

---

Second Normal Form (2NF)

Definition & Core Rule

A relation schema $R$ is in 2NF if:

1. It is in 1NF, **AND**
2. **No non-prime attribute is partially dependent on any candidate key.** Every non-prime attribute must be **fully functionally dependent** on every candidate key.

```
                      The 2NF Violation Condition (Partial Dependency)
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │ Condition:   (Proper Subset of a Candidate Key) ──► (Non-Prime Attribute)   │
  │ Status:      STRICTLY PROHIBITED IN 2NF!                                    │
  └─────────────────────────────────────────────────────────────────────────────┘
```

What Does NOT Violate 2NF?

- $\text{Full Key} \rightarrow \text{Non-Prime}$ (Full Functional Dependency, valid ✓).
- $\text{Proper Subset of Key} \rightarrow \mathbf{Prime}$ (RHS is prime, valid ✓).
- $\text{Non-Prime} \rightarrow \text{Non-Prime}$ (Does not violate 2NF; this is a 3NF issue).

Two Automatic 2NF Guarantees (Exam Shortcuts)

1. **Single-Attribute Candidate Key Rule:** If **all** candidate keys of relation $R$ consist of a single attribute, $R$ **is automatically in 2NF**. _Reasoning:_ A single-attribute candidate key has no proper non-empty subsets; therefore, partial dependency is mathematically impossible.
2. **All-Prime Attribute Rule:** If **every** attribute in $R$ is a prime attribute (no non-prime attributes exist), $R$ **is automatically in 2NF**.

How to Systematically Test for 2NF

1. Find all candidate keys. Identify prime and non-prime attributes.
2. For every candidate key $K$:
    - Generate every proper subset $S \subset K$.
    - Compute attribute closure $S^+$.
    - If $S^+$ contains any **non-prime attribute**, a partial dependency exists $\implies$ **Fails 2NF!**

---

Third Normal Form (3NF)

Definition & Intuition

A relation schema $R$ is in 3NF if it prevents non-prime attributes from determining other non-prime attributes (eliminating transitive dependencies):

```
       Candidate Key ────────► Non-Prime Attribute 1 ────────► Non-Prime Attribute 2
       └───────────────────────── Transitive Chain ────────────────────────────────┘
                               (Prohibited in 3NF)
```

Formal Condition

A relation schema $R$ is in 3NF if, for **every** non-trivial functional dependency $X \rightarrow A$, **at least ONE** of the following conditions holds:

\[\begin{aligned} \mathbf{1.} &\quad X \text{ is a Superkey of } R \quad (\mathbf{X \in SK}) \\ &\qquad\qquad\qquad\qquad\mathbf{OR} \\ \mathbf{2.} &\quad A \text{ is a Prime Attribute of } R \quad (\mathbf{A \in \text{Prime}}) \end{aligned}\]

- **The "Prime Attribute" Escape Clause:** Condition 2 allows a dependency where the LHS is not a superkey, **provided the RHS is part of some candidate key**. This escape clause ensures that any relation can be decomposed into 3NF while guaranteeing **both** a lossless join and dependency preservation.
- **Automatic 3NF Guarantee:** If all attributes in $R$ are prime attributes, $R$ **is automatically in 3NF**.

---

Boyce-Codd Normal Form (BCNF)

Definition & Strictness

Boyce-Codd Normal Form is a stricter version of 3NF that eliminates the prime attribute escape clause:

For **every** non-trivial functional dependency $X \rightarrow A$: $$\mathbf{X \text{ MUST be a Superkey of } R \quad (X \in SK)}$$

```
                              Comparison of Normal Form Filters
  ┌──────┬──────────────────────────────────────────────────────────────────────┐
  │ 2NF  │ Prohibits:  (Part of Key) ──► (Non-Prime)                            │
  ├──────┼──────────────────────────────────────────────────────────────────────┤
  │ 3NF  │ For X ──► A:  X must be Superkey   OR   A must be Prime              │
  ├──────┼──────────────────────────────────────────────────────────────────────┤
  │ BCNF │ For X ──► A:  X must be Superkey   (NO EXCEPTIONS!)                  │
  └──────┴──────────────────────────────────────────────────────────────────────┘
```

---

Systematic Normal Form Verification Pipeline

When determining the highest normal form of a relation schema, follow this step-by-step decision sequence:

```
  Step 1: Compute ALL Candidate Keys. List Prime & Non-Prime Attributes.
                            │
                            ▼
  Step 2: Test BCNF First (Fastest & Clearest Filter)
          Inspect each non-trivial FD: X ──► A.
          Is every LHS (X) a Superkey?
          • YES ──► Relation is in BCNF (and therefore in 3NF, 2NF, 1NF). STOP!
          • NO  ──► At least one FD violates BCNF. Proceed to Step 3.
                            │
                            ▼
  Step 3: Test 3NF
          For every FD (X ──► A) where X is NOT a Superkey:
          Is the RHS attribute (A) a Prime Attribute?
          • YES (for all violating FDs) ──► Highest Normal Form is 3NF. STOP!
          • NO  (at least one FD has non-prime RHS) ──► Proceed to Step 4.
                            │
                            ▼
  Step 4: Test 2NF
          Does any FD have (Proper Subset of CK) ──► (Non-Prime)?
          • NO  ──► Highest Normal Form is 2NF. STOP!
          • YES ──► Highest Normal Form is 1NF.
```

---

Decomposition Algorithms

1. Decomposition into 2NF

2. Identify every functional dependency $X \rightarrow Y$ causing a partial dependency (where $X \subset CK$ and $Y \subseteq \text{Non-Prime}$).
3. Compute $X^+$.
4. Create a new sub-relation $R_i(X^+)$ with candidate key $X$.
5. Remove the determined non-prime attributes from the original table: $$R_{\text{rest}} = R \setminus (X^+ \setminus X)$$
6. Repeat until no partial dependencies remain.

Worked Example: 2NF Decomposition

**Problem:** Let $R(A, B, C, D)$ with $F = \{AB \rightarrow C, \; B \rightarrow D\}$.

- Candidate Key: $AB$. Prime: $A, B$; Non-Prime: $C, D$.
- $B \rightarrow D$ has $B \subset AB$ and $D \in \text{Non-Prime}$ $\implies$ **Partial Dependency!** Schema is in 1NF.
- Decompose using $B^+$:
    - $B^+ = \{B, D\}$.
    - Sub-relation 1: $R_2(B, D)$ with key $B$.
    - Sub-relation 2: $R_1(R \setminus \{D\}) = R_1(A, B, C)$ with key $AB$.
- **Verification:**
    - $R_1 \cap R_2 = \{B\}$ (Key of $R_2$) $\implies$ **Lossless ✓**.
    - $AB \rightarrow C$ in $R_1$, $B \rightarrow D$ in $R_2$ $\implies$ **Dependency Preserving ✓**.
    - Both $R_1$ and $R_2$ are in 2NF.

---

2. Decomposition into 3NF (Synthesis Algorithm)

The 3NF synthesis algorithm guarantees **both a lossless join and dependency preservation**:

```
  Algorithm: 3NF Synthesis Decomposition
  ──────────────────────────────────────
  Input:   Relation R, set of functional dependencies F
  Output:  Decomposition D = {R1, R2, ..., Rk} satisfying 3NF, LLJ, and DP

  Step 1:  Compute Canonical Cover Fc of F.

  Step 2:  Group FDs by common LHS:
           For each distinct LHS X, create a relation R_i consisting of X and all
           attributes it determines: R_i = X ∪ {A1, A2, ...} where X ──► A_j ∈ Fc.

  Step 3:  Ensure Lossless Join (Candidate Key Check):
           Check if at least one generated sub-relation contains a Candidate Key of R.
           • If YES: Step 3 is satisfied.
           • If NO:  Create an additional sub-relation R_key containing ANY
                     candidate key of R.

  Step 4:  Prune Subsumed Schemas:
           If any relation R_i is a complete subset of another relation R_j (R_i ⊆ R_j),
           delete R_i.
```

---

3. Decomposition into BCNF

```
  Algorithm: BCNF Decomposition
  ─────────────────────────────
  Input:   Relation R, set of functional dependencies F
  Output:  Decomposition D in BCNF

  Step 1:  Check if R is in BCNF.
           If yes, return {R}.

  Step 2:  Find a non-trivial FD (X ──► Y) that violates BCNF (X is not a superkey).

  Step 3:  Decompose R into:
           • R1 = X ∪ Y  (or X+)
           • R2 = R \ (Y \ X)

  Step 4:  Recursively apply Steps 1–3 to R1 and R2 until all sub-relations are in BCNF.
```

Critical Trade-off: BCNF vs. Dependency Preservation

While BCNF decomposition is **always lossless**, it **may fail to preserve dependencies**.

The Classic BCNF Loss of Dependency Proof

Let $R(A, B, C)$ with $F = \{AB \rightarrow C, \; C \rightarrow A\}$.

1. **Find Candidate Keys:**
    - $\{AB\}^+ = \{A, B, C\} \implies AB$ is a Candidate Key.
    - In $C \rightarrow A$, replace $A$ with $C$ in $AB \implies \{BC\}^+ = \{B, C, A\} \implies BC$ is a Candidate Key.
2. **Classify Attributes:** Prime: $A, B, C$. Non-prime: None.
3. **Determine Normal Form:**
    - All attributes are prime $\implies$ Automatically in **3NF**!
    - Check BCNF on $C \rightarrow A$: $C$ is not a superkey ($C^+ = \{A, C\} \neq R$). $\implies$ **Violates BCNF!** (Highest normal form is 3NF).
4. **Decompose to BCNF using violating dependency** $C \rightarrow A$**:**
    - $R_1(C, A)$ with key $C$. (In BCNF).
    - $R_2(C, B)$ with key $BC$. (In BCNF).
5. **Lossless Join Check:**
    - $R_1 \cap R_2 = \{C\}$. Since $C$ is the key of $R_1$, the join is **Lossless ✓**.
6. **Dependency Preservation Check:**
    - Local dependencies: $R_1$ enforces $C \rightarrow A$; $R_2$ has no non-trivial dependencies.
    - Can we enforce $AB \rightarrow C$? Attributes $A$ and $B$ are in different tables! To verify $AB \rightarrow C$, we must join $R_1$ and $R_2$.
    - Therefore, $AB \rightarrow C$ **is lost!**

---

Normal Form Properties Comparison Matrix

|Property / Feature|1NF|2NF|3NF|BCNF|
|---|---|---|---|---|
|**Eliminates Repeating Groups / Sets**|Yes|Yes|Yes|Yes|
|**Eliminates Partial Dependencies**|No|Yes|Yes|Yes|
|**Eliminates Transitive Dependencies**|No|No|Yes|Yes|
|**Eliminates All Redundancy from FDs**|No|No|No|**Yes**|
|**Lossless Join (LLJ) Guaranteed?**|Yes|Yes|**Yes**|**Yes**|
|**Dependency Preservation (DP) Guaranteed?**|Yes|Yes|**Yes**|**MAY OR MAY NOT BE PRESERVED**|

---

Solved Exam Problems & Advanced Problem Patterns

Problem 1: Determining Highest Normal Form (GATE 2008)

**Question:** Let $R(A, B, C, D, E, P, G)$ have functional dependencies: $$F = \{AB \rightarrow CD, \; DE \rightarrow P, \; C \rightarrow E, \; P \rightarrow C, \; B \rightarrow G\}$$ What is the highest normal form satisfied by $R$? (A) In BCNF (B) In 3NF, but not in BCNF (C) In 2NF, but not in 3NF (D) Not in 2NF

Step-by-Step Solution

1. **Find Essential Attributes & Candidate Keys:**
    - Check which attributes never appear on the RHS: $A, B$ never appear on the RHS.
    - Therefore, $AB$ **must be part of every candidate key**.
    - Compute closure $\{AB\}^+$:
        - $\{AB\}^+ = \{A, B\} \cup \{C, D\} \cup \{G\} \cup \{E\} \cup \{P\} = \{A, B, C, D, E, P, G\} = R$.
    - Since $\{AB\}^+ = R$, $\mathbf{AB}$ **is the unique candidate key**.
2. **Classify Attributes:**
    - **Prime Attributes:** $\{A, B\}$.
    - **Non-Prime Attributes:** $\{C, D, E, P, G\}$.
3. **Inspect Dependencies for 2NF Violations:**
    - Check $B \rightarrow G$:
        - LHS is $B$, which is a **proper subset** of candidate key $AB$.
        - RHS is $G$, which is a **non-prime attribute**.
        - $B \rightarrow G$ is a **Partial Dependency**!
4. **Conclusion:** Because a partial dependency exists, the relation fails 2NF.
5. **Correct Choice:** **(D) Not in 2NF**.

---

Problem 2: Five-Attribute Normalized Form Analysis (GATE 2005)

**Question:** A table has fields $F_1, F_2, F_3, F_4, F_5$ with dependencies: $$F_1 \rightarrow F_3, \quad F_2 \rightarrow F_4, \quad (F_1, F_2) \rightarrow F_5$$ In terms of normalization, this table is in: (A) 1NF (B) 2NF (C) 3NF (D) None of these

Step-by-Step Solution

1. **Find Candidate Keys:**
    - Attributes missing from RHS: $F_1, F_2$.
    - Closure: $\{F_1, F_2\}^+ = \{F_1, F_2, F_5\} \cup \{F_3\} \cup \{F_4\} = R$.
    - **Candidate Key:** $\{F_1, F_2\}$.
2. **Classify Attributes:**
    - **Prime:** $\{F_1, F_2\}$.
    - **Non-Prime:** $\{F_3, F_4, F_5\}$.
3. **Evaluate Dependencies:**
    - $F_1 \rightarrow F_3$: $F_1 \subset \{F_1, F_2\}$ and $F_3$ is non-prime $\implies$ **Partial Dependency!**
    - $F_2 \rightarrow F_4$: $F_2 \subset \{F_1, F_2\}$ and $F_4$ is non-prime $\implies$ **Partial Dependency!**
4. **Conclusion:** The presence of partial dependencies restricts the relation to 1NF.
5. **Correct Choice:** **(A) 1NF**.

---

Problem 3: Symmetric Cyclic Dependencies (GATE 2004)

**Question:** The relation scheme `Student_Performance(name, courseNo, rollNo, grade)` has functional dependencies:

1. $\{\text{name}, \text{courseNo}\} \rightarrow \text{grade}$
2. $\{\text{rollNo}, \text{courseNo}\} \rightarrow \text{grade}$
3. $\text{name} \rightarrow \text{rollNo}$
4. $\text{rollNo} \rightarrow \text{name}$

The highest normal form of this relation scheme is: (A) 2NF (B) 3NF (C) BCNF (D) 4NF

Step-by-Step Solution

1. **Find Candidate Keys:**
    - From dependency 1: $\{\text{name}, \text{courseNo}\}^+ = \{\text{name}, \text{courseNo}, \text{grade}, \text{rollNo}\} = R$. $\implies \mathbf{\{\text{name}, \text{courseNo}\}}$ is Candidate Key 1.
    - From dependency 2: $\{\text{rollNo}, \text{courseNo}\}^+ = \{\text{rollNo}, \text{courseNo}, \text{grade}, \text{name}\} = R$. $\implies \mathbf{\{\text{rollNo}, \text{courseNo}\}}$ is Candidate Key 2.
2. **Classify Attributes:**
    - **Prime Attributes:** $\{\text{name}, \text{rollNo}, \text{courseNo}\}$.
    - **Non-Prime Attribute:** $\{\text{grade}\}$.
3. **Check BCNF First:**
    - Check $\text{name} \rightarrow \text{rollNo}$: LHS is `name`. Is `name` a superkey? $\text{name}^+ = \{\text{name}, \text{rollNo}\} \neq R$. `name` is **not a superkey** $\implies$ **Fails BCNF!**
4. **Check 3NF:**
    - In $\text{name} \rightarrow \text{rollNo}$: RHS is `rollNo`, which is a **prime attribute** (member of Candidate Key 2). Satisfies 3NF condition 2.
    - In $\text{rollNo} \rightarrow \text{name}$: RHS is `name`, which is a **prime attribute** (member of Candidate Key 1). Satisfies 3NF condition 2.
    - In $\{\text{name}, \text{courseNo}\} \rightarrow \text{grade}$: LHS is a candidate key (superkey). Satisfies 3NF condition 1.
    - In $\{\text{rollNo}, \text{courseNo}\} \rightarrow \text{grade}$: LHS is a candidate key (superkey). Satisfies 3NF condition 1.
5. **Conclusion:** All functional dependencies satisfy 3NF criteria, but fail BCNF.
6. **Correct Choice:** **(B) 3NF**.

---

Problem 4: Multi-Schema Evaluation (GATE 2018)

**Question:** Consider the following four relational schemas. In each schema, all non-trivial dependencies are listed. Which schema is in **3NF but not in BCNF**?

- **Schema I:** `Registration(rollno, courses)` where `courses` is a set-valued attribute. _Analysis:_ Because `courses` is set-valued, it violates atomicity. It is not even in 1NF.
- **Schema II:** `Registration(rollno, courseid, email)` Dependencies: $\{\text{rollno}, \text{courseid}\} \rightarrow \text{email}$ $\text{email} \rightarrow \text{rollno}$ _Analysis:_
    - CK 1: $\{\text{rollno}, \text{courseid}\}$.
    - In $\text{email} \rightarrow \text{rollno}$, replacing `rollno` with `email` gives CK 2: $\{\text{email}, \text{courseid}\}$.
    - Prime attributes: `rollno`, `courseid`, `email`. All attributes are prime!
    - Since all attributes are prime, the relation is **automatically in 3NF**.
    - In $\text{email} \rightarrow \text{rollno}$, `email` is not a superkey ($\text{email}^+ = \{\text{email}, \text{rollno}\} \neq R$). Thus it **violates BCNF**.
    - **Result: Schema II is in 3NF but NOT in BCNF!**
- **Schema III:** `Registration(rollno, courseid, marks, grade)` Dependencies: $\{\text{rollno}, \text{courseid}\} \rightarrow \{\text{marks}, \text{grade}\}$ $\text{marks} \rightarrow \text{grade}$ _Analysis:_ CK is $\{\text{rollno}, \text{courseid}\}$. `marks` and `grade` are non-prime. In $\text{marks} \rightarrow \text{grade}$, LHS is not a superkey and RHS is non-prime. This is a transitive dependency; it is in 2NF, not 3NF.
- **Schema IV:** `Registration(rollno, courseid, credit)` Dependencies: $\{\text{rollno}, \text{courseid}\} \rightarrow \text{credit}$ $\text{courseid} \rightarrow \text{credit}$ _Analysis:_ `courseid` is a proper subset of candidate key determining non-prime `credit`. This is a partial dependency; it is in 1NF, not 2NF.
- **Correct Choice:** **(B) Schema II**.

---

Problem 5: Complex GATE Decomposition Evaluation (GATE 2021)

**Question:** Consider relation $R(P, Q, S, T, X, Y, Z, W)$ with dependencies: $$PQ \rightarrow X, \quad P \rightarrow YX, \quad Q \rightarrow Y, \quad Y \rightarrow ZW$$ Consider two decomposition schemes:

- $D_1: R_1(P, Q, S, T), \; R_2(P, T, X), \; R_3(Q, Y), \; R_4(Y, Z, W)$
- $D_2: R_1(P, Q, S), \; R_2(T, X), \; R_3(Q, Y), \; R_4(Y, Z, W)$

Which one of the following options is correct? (A) $D_1$ is lossless, but $D_2$ is lossy (B) $D_1$ is lossy, but $D_2$ is lossless (C) Both $D_1$ and $D_2$ are lossless (D) Both $D_1$ and $D_2$ are lossy

Step-by-Step Analysis

1. **Analyze Scheme** $D_1$**:**
    - Pair 1: Join $R_3(Q, Y)$ and $R_4(Y, Z, W)$: $R_3 \cap R_4 = \{Y\}$. From $Y \rightarrow ZW$, $Y^+ = \{Y, Z, W\} = R_4$. $Y$ is a key of $R_4 \implies$ **Lossless!** Produces $R_{34}(Q, Y, Z, W)$.
    - Pair 2: Join $R_1(P, Q, S, T)$ and $R_2(P, T, X)$: $R_1 \cap R_2 = \{P, T\}$. Compute $\{P, T\}^+$: from $P \rightarrow YX$, $\{P, T\}^+ = \{P, T, Y, X, Z, W\}$. This covers $R_2(P, T, X) \implies$ **Lossless!** Produces $R_{12}(P, Q, S, T, X)$.
    - Pair 3: Join $R_{12}(P, Q, S, T, X)$ and $R_{34}(Q, Y, Z, W)$: Intersection is $\{Q\}$. Compute $Q^+$: from $Q \rightarrow Y$ and $Y \rightarrow ZW$, $Q^+ = \{Q, Y, Z, W\} = R_{34}$. $Q$ is a key of $R_{34} \implies$ **Lossless!**
    - **Result:** $D_1$ **is a Lossless decomposition.**
2. **Analyze Scheme** $D_2$**:**
    - Look at $R_2(T, X)$: Does any other table contain $T$? $R_1$ has $(P, Q, S)$, $R_3$ has $(Q, Y)$, $R_4$ has $(Y, Z, W)$. **Attribute** $T$ **appears ONLY in** $R_2$**!** Intersection of $R_2$ with the union of all other tables: $(T, X) \cap (P, Q, S, Y, Z, W) = \{X\}$. Compute closure $X^+$: $X$ does not appear on the LHS of any dependency. $X^+ = \{X\}$. $X$ is not a key of $R_2$ (cannot derive $T$) nor of any other table.
    - **Result:** $D_2$ **is a Lossy decomposition.**
3. **Correct Choice:** **(A)** $D_1$ **is a lossless decomposition, but** $D_2$ **is a lossy decomposition**.

---

Key Exam Traps & Conceptual Edge Cases

1. **The Isolated Attribute Lossy Trap:** If an attribute $A$ appears in only one sub-relation $R_i$ and its intersection with other sub-relations cannot derive $A$, the decomposition is **always lossy**.
2. **The 3NF "Prime RHS" Shortcut:** When an FD $X \rightarrow A$ has a non-superkey on the LHS, do not automatically assume it violates 3NF! Check if $A$ is prime. If $A$ belongs to **any** candidate key, the dependency is valid in 3NF.
3. **The "All-Prime = 3NF" Rule:** If all attributes in a schema are prime, the relation is guaranteed to be in **3NF** without checking dependencies. However, it is **not** guaranteed to be in BCNF.
4. **BCNF Preservability:** BCNF decomposition guarantees a lossless join, but functional dependencies across sub-tables may be lost. If dependency preservation is mandatory, stop at **3NF**.