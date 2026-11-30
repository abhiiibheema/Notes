Foundations of the Relational Model & Architecture

File Systems vs. Relational Database Management Systems (RDBMS)

In traditional file-processing systems, data is stored in decentralized, flat operating-system files. This design suffers from critical structural shortcomings:

- **Data Redundancy & Inconsistency:** The same customer or transaction details are duplicated across independent application files, leading to storage waste and conflicting records when updates occur in one file but not another.
- **Lack of Data Independence:** File structures are tightly coupled to the application code; changing a record format requires rewriting every program that parses that file.
- **Security & Access Control Limitations:** Operating-system permissions apply broadly to whole files rather than granular data elements, making it difficult to enforce row-level or column-level access controls.

An **RDBMS** resolves these limitations by introducing a logical database management layer between users and raw storage:

```
   +-------------------------------------------------------+
   |                        User                           |
   +-------------------------------------------------------+
                              │ ▲
                              ▼ │
   +-------------------------------------------------------+
   |           Database Management System (DBMS)           |
   |   (Query Engine, Constraint Validation, Transactions) |
   +-------------------------------------------------------+
                              │ ▲
                              ▼ │
   +-------------------------------------------------------+
   |                      Data Store                       |
   |              Structured Tables / Relations            |
   +-------------------------------------------------------+
```

Data is represented logically as two-dimensional tables (relations), insulating application programs from physical storage layouts.

---

Codd’s Foundational Principles

E.F. Codd established 12 foundational rules (or guidelines) that govern the relational database model:

- **Codd's Rule 1 (The Foundation Rule):** All information in a relational database must be represented explicitly at the logical level in exactly one way: as values in tables consisting of rows and columns.
- **Codd's Rule 2 (Guaranteed Access & Uniqueness):** Records (rows/tuples) in a relational table must never be duplicated. Every individual data item must be logically addressable through a combination of table name, primary key value, and column name.

Because duplicate rows are prohibited, every relational table requires an attribute or attribute set that acts as a **monitor** or **differentiator** to distinguish every record uniquely.

---

Relational Model Terminology

|Mathematical / Formal Relational Term|Common / Physical Database Term|Description & Properties|
|---|---|---|
|**Relation**|**Table**|A named two-dimensional structure containing tuples and attributes.|
|**Tuple**|**Row / Record**|A single entity occurrence or data record.|
|**Attribute**|**Column / Field**|A named property or characteristic describing the relation.|
|**Domain**|**Data Type / Permitted Values**|The set of permissible, atomic values for a given attribute.|
|**Arity / Degree**|**Column Count**|The total number of attributes (columns) in a relation schema.|
|**Cardinality**|**Row Count**|The total number of records (rows/tuples) in a relation instance.|

Relational Schema vs. Relational Instance

- **Relational Schema (**$R$**):** The abstract structural blueprint or definition of the table. It specifies the relation name, its attributes, their domains, and integrity constraints. It is static and rarely changes over time. $$\text{Schema: } \text{Student}(\underline{\text{sid}}, \text{sname}, \text{fee}, \text{course})$$
- **Relational Instance (**$r(R)$**):** The snapshot of the relation at a specific instant in time. It comprises the actual set of tuples residing in the database. It is dynamic and changes continuously with insertions, deletions, and updates.

```
  Schema (Blueprint / Static): Student(sid, sname, fee, course)
  ─────────────────────────────────────────────────────────────
  Instance (Snapshot at time t):
  ┌──────┬────────┬─────┬────────┐ ◄─── Attributes (Arity = 4)
  │ sid  │ sname  │ fee │ course │
  ├──────┼────────┼─────┼────────┤
  │  S1  │ Ram    │  20 │   C1   │ ◄─── Tuple 1
  │  S2  │ Shyam  │  30 │   C2   │ ◄─── Tuple 2  (Cardinality = 3)
  │  S3  │ Ram    │  20 │   C1   │ ◄─── Tuple 3
  └──────┴────────┴─────┴────────┘
```

---

The Key Hierarchy & Theoretical Constraints

Keys serve as the mathematical differentiation mechanism in relational tables.

```
  +--------------------------------------------------------------+
  | Superkeys (SK)                                               |
  | (Any attribute set providing Uniqueness)                     |
  |                                                              |
  |   +------------------------------------------------------+   |
  |   | Candidate Keys (CK)                                  |   |
  |   | (Uniqueness + Minimality / Irreducibility)           |   |
  |   |                                                      |   |
  |   |   +-------------------+    +---------------------+   |   |
  |   |   | Primary Key (PK)  |    | Alternate Keys (AK) |   |   |
  |   |   | (Chosen CK,       |    | (Remaining CKs,     |   |   |
  |   |   |  NO NULLs)        |    |  May allow NULLs)   |   |   |
  |   |   +-------------------+    +---------------------+   |   |
  |   +------------------------------------------------------+   |
  +--------------------------------------------------------------+
```

Superkey (SK)

- **Definition:** A set of one or more attributes that, taken collectively, allows unique identification of a tuple in a relation.
- **Core Property:** **Uniqueness**6. If $K$ is a superkey of $R$, then for any two distinct tuples $t_1, t_2 \in r(R)$, $t_1[K] \neq t_2[K]$.
- **Superset Rule:** Any superset of a superkey is guaranteed to be a superkey. If attribute $A$ uniquely identifies rows in $R(A, B, C)$, then $\{A\}$, $\{A, B\}$, $\{A, C\}$, and $\{A, B, C\}$ are all valid superkeys.

Candidate Key (CK)

- **Definition:** A minimal superkey (an irreducible differentiator).
- **Dual Properties:**
    1. **Uniqueness:** Uniquely determines each tuple in the relation.
    2. **Minimality (Irreducibility):** No proper subset of the candidate key is a superkey. Removing even a single attribute causes it to lose its uniqueness property.
- A relation may possess multiple candidate keys (e.g., an employee table may have `Eid`, `PassportNo`, and `AadhaarNo` as candidate keys).

Primary Key (PK)

- **Definition:** The single candidate key selected by the database designer as the principal identifier for the relation.
- **Entity Integrity Constraint:**
    1. Inherits all candidate key constraints (uniqueness and minimality).
    2. **Must be** **NOT NULL****:** No attribute that is part of the primary key may accept a `NULL` value. A `NULL` represents an unknown, unassigned, or non-existent value; permitting `NULL` in a primary key would make an unidentified entity addressable, violating identity integrity.
    3. **Strict Limit:** Exactly **one** primary key is defined per relation.

Alternate Key (AK)

- **Definition:** Any candidate key that is not chosen as the primary key: $$\text{Alternate Keys} = \text{Candidate Keys} \setminus \{\text{Primary Key}\}$$
- **Constraint Nuance:** Alternate keys enforce uniqueness across all non-null entries. Unlike the primary key, attributes of an alternate key **may allow** **NULL** **values** unless an explicit `NOT NULL` constraint is added.
- A relation can have **zero, one, or multiple alternate keys** depending on how many candidate keys exist beyond the primary key.

---

Comparative Key Matrix

|Dimension|Superkey (SK)|Candidate Key (CK)|Primary Key (PK)|Alternate Key (AK)|
|---|---|---|---|---|
|**Uniqueness Enforced?**|Yes|Yes|Yes|Yes|
|**Minimality Required?**|No|Yes (Irreducible)|Yes|Yes|
|**Allowed Count per Relation**|Multiple ($\le 2^n$)|One or more|**Exactly One**9|Zero, one, or more|
|**Null Values Permitted?**|Depends on subsets|Depends on schema|**Strictly Forbidden (****NOT NULL****)**79|**Permitted** by default|
|**Relationship**|Superset of CK|Minimal SK|Selected CK|Remaining CKs ($\text{CK} \setminus \{\text{PK}\}$)|

---

Combinatorics of Key Calculations & Superkey Derivations

The Power Set Principle

For a relation schema $R(A_1, A_2, \dots, A_n)$ with $n$ attributes, the total number of possible attribute combinations is the size of its power set: $$\text{Total Subsets} = 2^n$$ Every superkey corresponds to an attribute subset containing at least one candidate key.

---

Single Candidate Key Formulation

If relation $R$ with $n$ attributes has a single candidate key $K$ composed of $k$ attributes ($|K| = k$):

$$\mathbf{|SK|} = \mathbf{2^{n - k}}$$

Derivation & Intuition

- The $k$ attributes forming the candidate key **must be present** in every superkey to guarantee uniqueness.
- Each of the remaining $(n - k)$ non-key attributes has exactly **two binary choices**: either be included in the superkey or be excluded. $$\underbrace{1 \times 1 \times \dots \times 1}_{k \text{ key attributes}} \times \underbrace{2 \times 2 \times \dots \times 2}_{(n - k) \text{ remaining attributes}} = 2^{n - k}$$

Worked Examples

1. **Relation** $R(A, B, C)$ **with Candidate Key** $A$**:**
    - Total attributes $n = 3$, key size $k = 1$.
    - Superkey count = $2^{3 - 1} = 2^2 = 4$.
    - Explicit enumeration: $A \cup \emptyset = \{A\}$, $A \cup \{B\} = \{AB\}$, $A \cup \{C\} = \{AC\}$, $A \cup \{B, C\} = \{ABC\}$.
2. **Relation** $R(A, B, C, D)$ **with Candidate Key** $A$**:**
    - $n = 4, k = 1 \implies 2^{4 - 1} = 2^3 = 8$ superkeys.
3. **Relation** $R(A, B, C, D, E)$ **with Candidate Key** $BC$**:**
    - $n = 5, k = 2 \implies 2^{5 - 2} = 2^3 = 8$ superkeys.
4. **Relation** $R(A, B, C, D, E)$ **with Candidate Key** $ABC$**:**
    - $n = 5, k = 3 \implies 2^{5 - 3} = 2^2 = 4$ superkeys.

---

Multiple Candidate Keys: Principle of Inclusion-Exclusion (PIE)

When a relation has multiple candidate keys, simply adding their individual superkey counts leads to double-counting because supersets containing both candidate keys are counted twice. We must apply the **Principle of Inclusion-Exclusion (PIE)**1415.

Two Candidate Keys ($K_1, K_2$)

$$|SK| = |SK(K_1) \cup SK(K_2)| = 2^{n - |K_1|} + 2^{n - |K_2|} - 2^{n - |K_1 \cup K_2|}$$

```
        SK containing K1           SK containing K2
       ┌───────────────────┬───────────────────┐
       │                   │   K1 ∩ K2         │
       │   Only K1         │ (Contain BOTH     │
       │                   │  K1 and K2)       │
       │                   │                   │
       └───────────────────┴───────────────────┘
                           ◄─────── Subtracted once
```

Worked Example 1: Disjoint Keys

Relation $R(A, B, C)$ with candidate keys $A$ and $B$:

- $n = 3$; $|K_1| = 1$, $|K_2| = 1$; $|K_1 \cup K_2| = |\{A, B\}| = 2$.
- $SK(A) = 2^{3 - 1} = 4 \implies \{A, AB, AC, ABC\}$.
- $SK(B) = 2^{3 - 1} = 4 \implies \{B, AB, BC, ABC\}$.
- Common superkeys $SK(AB) = 2^{3 - 2} = 2^1 = 2 \implies \{AB, ABC\}$.
- Total superkeys: $$|SK| = 2^2 + 2^2 - 2^1 = 4 + 4 - 2 = 6$$

Worked Example 2: Overlapping Composite Keys

Relation $R(A, B, C, D)$ with candidate keys $AB$ and $AC$:

- $n = 4$; $|AB| = 2$, $|AC| = 2$.
- Union of keys: $AB \cup AC = ABC \implies |ABC| = 3$.
- Total superkeys: $$|SK| = 2^{4 - 2} + 2^{4 - 2} - 2^{4 - 3} = 2^2 + 2^2 - 2^1 = 4 + 4 - 2 = 6$$

Worked Example 3: Six-Attribute Relation with Overlap

Relation $R(A, B, C, D, E, F)$ with candidate keys $AB$ and $BC$:

- $n = 6$; $|AB| = 2$, $|BC| = 2$; $|AB \cup BC| = |ABC| = 3$.
- Total superkeys: $$|SK| = 2^{6 - 2} + 2^{6 - 2} - 2^{6 - 3} = 2^4 + 2^4 - 2^3 = 16 + 16 - 8 = 24$$

---

Three Candidate Keys ($K_1, K_2, K_3$)

$$|SK| = \sum_{i=1}^3 2^{n - |K_i|} - \sum_{1 \le i < j \le 3} 2^{n - |K_i \cup K_j|} + 2^{n - |K_1 \cup K_2 \cup K_3|}$$

Worked Example 1: Symmetric Single-Attribute Keys

Relation $R(A, B, C, D, E)$ with candidate keys $A$, $B$, and $C$:

- $n = 5$; $|A| = |B| = |C| = 1$.
- Pairwise unions: $|AB| = |BC| = |AC| = 2$.
- Triple union: $|ABC| = 3$.
- Calculation: \[\begin{aligned} |SK| &= \left(2^{5-1} + 2^{5-1} + 2^{5-1}\right) - \left(2^{5-2} + 2^{5-2} + 2^{5-2}\right) + 2^{5-3} \\ &= (16 + 16 + 16) - (8 + 8 + 8) + 4 \\ &= 48 - 24 + 4 = 28 \end{aligned}\]

Worked Example 2: Asymmetric Candidate Keys

Relation $R(A, B, C, D, E)$ with candidate keys $A$, $B$, and $DE$:

- $n = 5$; key sizes: $|A| = 1, |B| = 1, |DE| = 2$.
- Pairwise unions:
    - $A \cup B = AB \implies \text{size } 2$.
    - $A \cup DE = ADE \implies \text{size } 3$.
    - $B \cup DE = BDE \implies \text{size } 3$.
- Triple union:
    - $A \cup B \cup DE = ABDE \implies \text{size } 4$.
- Calculation: \[\begin{aligned} |SK| &= \left(2^{5-1} + 2^{5-1} + 2^{5-2}\right) - \left(2^{5-2} + 2^{5-3} + 2^{5-3}\right) + 2^{5-4} \\ &= (16 + 16 + 8) - (8 + 4 + 4) + 2 \\ &= 40 - 16 + 2 = 26 \end{aligned}\]

---

Reverse Engineering: Solving for Relation Degree $n$

**Problem Pattern:** A relation $R$ has 2 candidate keys with 1 and 2 attributes, respectively. There are 40 superkeys in total. What is the total number of attributes $n$ in $R$?

Step-by-Step Analytical Solution

1. **Identify the Key Structure:**
    - Let Candidate Key 1 be $K_1 = \{A_1\}$ with $|K_1| = 1$.
    - Let Candidate Key 2 be $K_2$ with $|K_2| = 2$.
    - **Crucial Property:** Can $K_2$ contain $A_1$ (e.g., $\{A_1, A_2\}$)? **No!** If $K_2 = \{A_1, A_2\}$, it would violate the minimality property of candidate keys, because its proper subset $\{A_1\}$ is already a candidate key. Therefore, $K_1$ and $K_2$ must be completely disjoint: $K_2 = \{A_2, A_3\}$.
2. **Formulate the Union Size:** $$|K_1 \cup K_2| = |\{A_1\} \cup \{A_2, A_3\}| = |\{A_1, A_2, A_3\}| = 3$$
3. **Set Up the PIE Equation:** $$2^{n - 1} + 2^{n - 2} - 2^{n - 3} = 40$$
4. **Factor Out the Lowest Power of 2 (**$2^{n - 3}$**):** $$2^{n - 3} \left(2^2 + 2^1 - 1\right) = 40$$ $$2^{n - 3} (4 + 2 - 1) = 40$$ $$2^{n - 3} \times 5 = 40$$ $$2^{n - 3} = 8 = 2^3$$
5. **Solve for** $n$**:** $$n - 3 = 3 \implies \mathbf{n = 6}$$

---

Foreign Keys & Referential Integrity

Definition & Purpose

A **Foreign Key (FK)** (also known as a **referential key**) establishes a logical relationship between two tables, or between tuples within the same table.

- **Referencing Table (Child Table):** The table containing the foreign key attribute(s).
- **Referenced Table (Parent Table):** The table containing the candidate key or primary key referenced by the foreign key.

```
  Child Table (Referencing Table): Employee
  ┌─────┬───────────┬───────┐
  │ eid │   ename   │  Dno  │───┐ (Foreign Key)
  ├─────┼───────────┼───────┤   │
  │ e1  │ John      │  D1   │   │
  │ e2  │ Smith     │  D1   │   │ References
  │ e3  │ Alice     │  D3   │   │
  └─────┴───────────┴───────┘   │
                                ▼
  Parent Table (Referenced Table): Department
  ┌──────┬──────────┬───────────┐
  │ Dno  │  Dname   │ Dlocation │
  ├──────┼──────────┼───────────┤
  │  D1  │ Admin    │ NY        │
  │  D2  │ HR       │ London    │
  │  D3  │ Sales    │ Hyderabad │
  └──────┴──────────┴───────────┘
   (Primary Key)
```

---

Rules Governing Foreign Keys

1. **Domain Compatibility:** The foreign key and referenced key attributes do not need to share the exact same column names, but they **must share the same data domain and compatible data types**22.
2. **Value Constraint:** Every non-null value in the foreign key column of the referencing table **must exist** as a primary key (or candidate key) value in the referenced table.
3. **Nullability:** **Foreign keys CAN accept** **NULL** **values**23. A `NULL` foreign key signifies that the relationship is currently unassigned, optional, or unknown.
4. **Multiplicity:** A relation can have **more than one foreign key**2425. For example, in an enrollment junction table: $$\text{Enroll}(\underline{\text{sid}}, \underline{\text{cid}})$$ `sid` is a foreign key referencing $\text{Student}(\text{sid})$, and `cid` is a foreign key referencing $\text{Course}(\text{cid})$.
5. **Self-Referencing (Recursive / Unary) Foreign Keys:** A foreign key in relation $R$ can reference the primary key of the **same relation** $R$.
    - _Classic Example:_ Organizational hierarchy table $\text{Employee}(\underline{\text{eid}}, \text{ename}, \text{sal}, \text{address}, \text{mgr\_id})$.
    - `eid` is the Primary Key.
    - `mgr_id` is a Foreign Key referencing `eid` in the same `Employee` table.
    - The top-level executive (CEO) has no manager, so $\text{mgr\_id} = \text{NULL}$.

---

Referential Integrity Under DML Operations

When records are modified, referential integrity may be threatened.

```
                 DML Operation Compatibility Matrix
                 ──────────────────────────────────
          Child Table (Referencing)      Parent Table (Referenced)
         ┌─────────────────────────┐    ┌─────────────────────────┐
  INSERT │ Can cause violation     │    │ CANNOT cause violation  │
         │ (Restricted if invalid) │    │ (Always safe)           │
         ├─────────────────────────┤    ├─────────────────────────┤
  DELETE │ CANNOT cause violation  │    │ Can cause violation     │
         │ (Always safe)           │    │ (Needs action policy)   │
         ├─────────────────────────┤    ├─────────────────────────┤
  UPDATE │ Can cause violation     │    │ Can cause violation     │
         │ (Restricted if invalid) │    │ (Needs action policy)   │
         └─────────────────────────┘    └─────────────────────────┘
```

Detailed Operation Analysis

- **Operations on the Child (Referencing) Table:**
    - **INSERT:** Inserting a row with an FK value that does not exist in the parent table violates referential integrity; the database engine restricts (rejects) the insert.
    - **DELETE:** Deleting a child tuple removes a reference without affecting the parent; this **never causes a foreign key violation**26.
    - **UPDATE:** Modifying an FK attribute to a non-existent parent value causes a violation; the database engine restricts the update.
- **Operations on the Parent (Referenced) Table:**
    - **INSERT:** Inserting a parent tuple adds a new valid candidate for future references; this **never causes a foreign key violation**.
    - **DELETE:** Deleting a parent row whose primary key is currently referenced by one or more child rows causes a violation; it requires an explicit action policy.
    - **UPDATE:** Modifying a referenced primary key value leaves existing child rows pointing to an obsolete value, causing a violation; it requires an explicit action policy.

---

Referential Integrity Violation Policies

When a parent tuple is deleted or its primary key updated, the database engine enforces one of three major integrity policies configured on the foreign key definition:

```
                               Parent Tuple Deleted / Updated
                                             │
             ┌───────────────────────────────┼───────────────────────────────┐
             ▼                               ▼                               ▼
       1. ON DELETE /                 2. ON DELETE /                  3. ON DELETE /
          UPDATE NO ACTION               UPDATE CASCADE                  UPDATE SET NULL
          (RESTRICT)
             │                               │                               │
             ▼                               ▼                               ▼
     Rejects the DML            Automatically deletes or        Sets the corresponding
   operation on Parent if       updates referencing tuples in    FK values in Child to NULL
  child references exist [27]. the Child table [27, 28].      (Requires nullable FK) [27, 29].
```

1. `ON DELETE / UPDATE NO ACTION` (RESTRICT)

- **Behavior:** The system prevents and rejects the deletion or update of the parent tuple if any referencing child record exists.
- **Default:** This is the default SQL behavior when no explicit referential action is specified.

2. `ON DELETE / UPDATE CASCADE`

- **ON DELETE CASCADE****:** Deleting the parent tuple causes the database engine to **automatically delete all child records** referencing that parent.
- **ON UPDATE CASCADE****:** Modifying the parent’s primary key value automatically updates all child foreign key columns to the new value.

3. `ON DELETE / UPDATE SET NULL`

- **Behavior:** Deleting or updating the parent tuple leaves the child tuples intact, but sets their foreign key columns to **NULL**2729.
- **Prerequisite:** The foreign key column in the child table must be declared without the `NOT NULL` constraint; otherwise, the database returns an error and rejects the parent modification.

---

Solved Exam Problems & Pitfalls

Problem 1: True / False Evaluation of Schema Properties

**Question:** Consider the following statements about the relational data model:

- **S:** A relation scheme can have at most one foreign key.
- **S:** A foreign key in a relation scheme $R$ cannot be used to refer to tuples of $R$.

Which one of the following choices is correct? (A) Both S and S are true (B) S is true and S is false (C) S is false and S is true (D) Both S and S are false

Step-by-Step Analysis

- **Evaluating S:** In relational modeling, junction or relationship tables frequently contain multiple foreign keys (e.g., $\text{Enroll}(\text{sid}, \text{cid})$ holds two foreign keys referencing `Student` and `Course` respectively). Hence, a relation can have multiple foreign keys. **S is FALSE**25.
- **Evaluating S:** Through self-referencing (unary/recursive) relations, a foreign key attribute can reference the primary key of the same relation schema (e.g., `mgr_id` in `Employee` referencing `eid`). Thus, a foreign key can refer to tuples of its own relation. **S is FALSE**25.
- **Correct Choice:** **(D) Both S and S are false**25.

---

Problem 2: Tracking Self-Referencing Cascade Deletions

**Question:** The following table has two attributes $A$ and $C$, where $A$ is the primary key and $C$ is the foreign key referencing $A$ with **ON DELETE CASCADE**30:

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

Step-by-Step Execution Trace

1. **Initial Trigger:**
    - Tuple $(2, 4)$ is deleted.
    - The deleted **Primary Key** value is $A = 2$.
2. **Examining the Direction of the Cascade:**
    - The dependency rule states: $C \rightarrow A$ ($C$ is the FK referencing PK $A$).
    - When primary key value $A = x$ is deleted, any tuple with foreign key $C = x$ must be cascaded and deleted.
    - **Common Trap:** In tuple $(2, 4)$, attribute $C = 4$. Students often mistakenly look for $A = 4$ and try to delete $(4, 3)$. Deleting a foreign key value **never** triggers deletion of the referenced parent! Only deleting a primary key triggers cascades.
3. **Wave 1 Cascade (Triggered by** $A = 2$**):**
    - Search for all tuples having foreign key $C = 2$:
        - Tuple $(5, 2)$ has $C = 2 \implies$ **Deleted!**
        - Tuple $(7, 2)$ has $C = 2 \implies$ **Deleted!**
    - These deletions remove two new primary key values: $A = 5$ and $A = 7$.
4. **Wave 2 Cascade (Triggered by** $A = 5$ **and** $A = 7$**):**
    - Search for all tuples having foreign key $C = 5$:
        - Tuple $(9, 5)$ has $C = 5 \implies$ **Deleted!**
    - Search for tuples having foreign key $C = 7$:
        - None exist.
    - This wave removes primary key value $A = 9$.
5. **Wave 3 Cascade (Triggered by** $A = 9$**):**
    - Search for tuples having foreign key $C = 9$:
        - None exist.
6. **Consolidated Additional Deletions:**
    - The additionally deleted tuples are: $\mathbf{(5, 2), (7, 2), \text{ and } (9, 5)}$.
    - **Correct Choice:** **(C)**30.

---

Problem 3: Mutual Cross-Table References (`CASCADE` vs. `SET NULL`)

**Question:** Consider two tables $T_1$ and $T_2$:

- In table $T_1$, attribute $P$ is the primary key and $Q$ is the foreign key referencing $R$ in $T_2$ with **ON DELETE CASCADE** and **ON UPDATE CASCADE**31.
- In table $T_2$, attribute $R$ is the primary key and $S$ is the foreign key referencing $P$ in $T_1$ with **ON DELETE SET NULL** and **ON UPDATE CASCADE**31.

```
                ┌───────────────────────────────────┐
                │          Table T1                 │
                │   P (PK)     Q (FK referencing R) │
                └─────┬──────────────▲──────────────┘
                      │              │
      References P    │              │ References R
      ON DELETE       │              │ ON DELETE
      SET NULL        │              │ CASCADE
                      ▼              │
                ┌────────────────────┴──────────────┐
                │          Table T2                 │
                │   R (PK)     S (FK referencing P) │
                └───────────────────────────────────┘
```

The records in the tables are as follows:

\[\begin{array}{cc} \mathbf{T_1(P, Q)} & \mathbf{T_2(R, S)} \\ (2, 2) & (2, 2) \\ (3, 8) & (8, 3) \\ (7, 3) & (3, 2) \\ (5, 8) & (9, 7) \\ (6, 9) & (5, 7) \\ (8, 5) & (7, 2) \\ (9, 8) & \end{array}\]

In order to delete record $(3, 8)$ from table $T_1$, what is the number of **additional records that need to be deleted from table** $T_1$?

Step-by-Step Analysis

1. **Initial Trigger:**
    - Record $(3, 8)$ is deleted from table $T_1$.
    - In $T_1$, the deleted primary key value is $P = 3$.
2. **Trace References from Table** $T_2$ **to** $T_1$**:**
    - Foreign key attribute $S$ in $T_2$ references $P$ in $T_1$ with the policy **ON DELETE SET NULL**31.
    - Search for records in $T_2$ where $S = 3$:
        - Record $(8, 3)$ has $S = 3$.
    - Apply the action policy: because the rule is `ON DELETE SET NULL`, record $(8, 3)$ in $T_2$ is **NOT deleted**31! Instead, its foreign key attribute is updated to `NULL`: $$(8, 3) \longrightarrow (8, \text{NULL}) \quad [\text{Modified, not deleted}]$$
3. **Trace References from** $T_1$ **to** $T_2$**:**
    - In the deleted record $(3, 8)$, $Q = 8$ was a foreign key referencing $R = 8$ in $T_2$.
    - Deleting a child tuple in $T_1$ **never** cascades deletion back to the parent tuple in $T_2$.
4. **Conclusion:**
    - No records were deleted in $T_2$.
    - Because no parent records were deleted in $T_2$, no cascade triggers back into $T_1$.
    - **Total additional records deleted from** $T_1$ **=** $\mathbf{0}$.

---

Key Exam Traps & Conceptual Edge Cases

1. **The Minimality Disjointness Rule:** When calculating superkeys for a relation with multiple candidate keys of different cardinalities (e.g., key sizes 1 and 2), the multi-attribute candidate key can **never** contain the single-attribute candidate key as a subset. If $A$ is a candidate key, $AB$ cannot be a candidate key by definition of minimality.
2. **The "Deleting a Child" Misconception:** Deleting a row containing a foreign key **never** impacts the parent table. Cascade actions (`ON DELETE CASCADE`) are triggered **only** when a row containing the referenced **primary key** is deleted.
3. **Alternate Key Nullability:** While a primary key strictly forbids `NULL` values, alternate keys are permitted to accept `NULL` values by default unless explicitly restricted with a `NOT NULL` clause.