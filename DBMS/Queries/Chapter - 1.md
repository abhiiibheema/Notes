1. Relational Query Foundations & Classification

1.1 Taxonomy of Database Queries

A **query** is a declarative or procedural request for data retrieval from a database management system. Query languages in the relational model are classified according to **how** the user specifies the retrieval process:

```
                                      Database Queries
                                             │
                     ┌───────────────────────┴───────────────────────┐
                     ▼                                               ▼
             Procedural Queries                             Non-Procedural Queries
      ┌──────────────────────────────┐               ┌───────────────────────────────────┐
      │ Specifies:                   │               │ Specifies:                        │
      │ 1. WHAT data to retrieve     │               │ 1. WHAT data to retrieve          │
      │ 2. HOW to retrieve it        │               │    (System determines the "HOW")  │
      │    (Step-by-step operations) │               └─────────────────┬─────────────────┘
      └──────────────┬───────────────┘                                 │
                     ▼                               ┌─────────────────┴─────────────────┐
             Relational Algebra                      ▼                                   ▼
                   (RA)                     Tuple Relational Calculus           Domain Relational Calculus
                                                    (TRC)                               (DRC)
                                                     │
                                                     ▼
                                            Commercial Languages
                                                   (SQL)
```

- **Procedural Languages (Relational Algebra):** The user directs the DBMS by specifying both **what** data is required and the exact **procedural sequence of mathematical operations** needed to construct the result.
- **Non-Procedural / Declarative Languages (Relational Calculus & SQL):** The user specifies only **what** conditions the desired result must satisfy. The internal query processor and optimizer determine the execution strategy.
- **Expressive Equivalence:** Codd's Equivalence Theorem establishes that basic Relational Algebra, safe Tuple Relational Calculus, and safe Domain Relational Calculus have identical expressive power. A query language is termed **relationally complete** if it can express any query formulable in basic Relational Algebra.

---

1.2 Mathematical Foundations & The Closure Property

Relational Algebra operates on relations as mathematical sets:

- **Operands:** Relational tables (sets of tuples).
- **Operators:** Dedicated algebraic operators (unary and binary) designed to filter, transform, or combine relations.
- **The Closure Property:** The result of applying any relational algebra operator to one or more valid relations is **always another valid relation**.

$$\text{Relation}_1 \xrightarrow{\quad\text{Operator}\quad} \text{Relation}_{\text{result}}$$

$$\text{Relation}_1 \times \text{Relation}_2 \xrightarrow{\quad\text{Operator}\quad} \text{Relation}_{\text{result}}$$

Because the output is itself a relation, operations can be **nested and composed** arbitrarily to form complex query trees.

---

1.3 Fundamental vs. Derived Operators

```
                             Relational Algebra Operators
                                          │
            ┌─────────────────────────────┴─────────────────────────────┐
            ▼                                                           ▼
     Basic / Primitive Operators                                Derived Operators
  (Cannot be formulated from each other)                     (Syntactic shortcuts defined via
  ──────────────────────────────────────                      compositions of basic operators)
  1. Selection:       σ                                      ────────────────────────────────
  2. Projection:      π                                      1. Join:         ⨝  (using ×, σ, π)
  3. Cross Product:   ×                                      2. Intersection: ∩  (using −)
  4. Set Union:       ∪                                      3. Division:     /  (using ×, −, π)
  5. Set Difference:  −
  6. Rename:          ρ
```

---

2. Fundamental Relational Algebra Operators

2.1 The Selection Operator ($\sigma$)

Definition & Purpose

The **Selection** operator acts as a **horizontal filter**. It examines a relation tuple by tuple and outputs a new relation containing only those rows that satisfy a specified predicate (Boolean selection condition).

```
        Input Relation R                                   Output Relation: σ_{A ≥ 4}(R)
     ┌─────┬─────┬─────┐                                         ┌─────┬─────┬─────┐
     │  A  │  B  │  C  │                                         │  A  │  B  │  C  │
     ├─────┼─────┼─────┤                                         ├─────┼─────┼─────┤
     │  2  │  4  │  6  │ ──► [Condition A ≥ 4: False]            │  4  │  4  │  6  │
     │  3  │  4  │  2  │ ──► [Condition A ≥ 4: False]            │  5  │  5  │  3  │
     │  4  │  4  │  6  │ ──► [Condition A ≥ 4: True]  ───────►   └─────┴─────┴─────┘
     │  5  │  5  │  3  │ ──► [Condition A ≥ 4: True]  ───────►   (Horizontal Partition)
     └─────┴─────┴─────┘
```

Syntax & Predicate Formulation

$$\sigma_{\langle\text{condition}\rangle}(R)$$

- $\langle\text{condition}\rangle$ is a propositional formula composed of:
    - **Operands:** Attribute names, literals, or constants.
    - **Comparison Operators:** $\{=, \neq, <, \le, >, \ge\}$.
    - **Logical Connectives:** $\wedge$ (AND), $\vee$ (OR), $\neg$ (NOT).

Algebraic Properties

1. **Arity / Degree Invariance:** Selection filters rows, never columns. The degree (number of attributes) of the resulting relation is **identical** to the degree of the input relation: $$\text{Degree}(\sigma_C(R)) = \text{Degree}(R)$$
2. **Cardinality Bounds:** If $|R| = N$ tuples: $$0 \le |\sigma_C(R)| \le N$$
    - Minimum = $0$ (when no tuples satisfy condition $C$).
    - Maximum = $N$ (when all tuples satisfy condition $C$).
3. **Commutativity of Selection:** Cascaded selections can be evaluated in any order without changing the result: $$\sigma_{C_1}(\sigma_{C_2}(R)) = \sigma_{C_2}(\sigma_{C_1}(R)) = \sigma_{C_1 \wedge C_2}(R)$$

---

2.2 The Projection Operator ($\pi$)

Definition & Purpose

The **Projection** operator acts as a **vertical filter**. It selects specified attributes (columns) from a relation and discards the rest.

```
            Input Relation R                               Output Relation: π_{B, C}(R)
     ┌─────┬─────┬─────┐                                         ┌─────┬─────┐
     │  A  │  B  │  C  │                                         │  B  │  C  │
     ├─────┼─────┼─────┤                                         ├─────┼─────┤
     │  2  │  4  │  6  │ ──► (Extract B, C) ──► (4, 6) ───────►  │  4  │  6  │
     │  3  │  4  │  2  │ ──► (Extract B, C) ──► (4, 2) ───────►  │  4  │  2  │
     │  4  │  4  │  6  │ ──► (Extract B, C) ──► (4, 6) [DUPLICATE]│  5  │  3  │
     │  5  │  5  │  3  │ ──► (Extract B, C) ──► (5, 3) ───────►  └─────┴─────┘
     └─────┴─────┴─────┘                                      (Duplicate (4,6) purged!)
```

Syntax

$$\pi_{A_1, A_2, \dots, A_k}(R)$$ Where $\{A_1, A_2, \dots, A_k\} \subseteq \text{Attributes}(R)$.

Set Semantics & Duplicate Elimination

- Relational Algebra is strictly **set-based** (unlike SQL, which defaults to multiset/bag semantics).
- By definition, a mathematical relation cannot contain duplicate tuples.
- If projecting a subset of attributes creates identical rows, **the projection operator automatically eliminates duplicate tuples**.

Algebraic Properties

1. **Degree of Output:** The degree of the resulting relation is strictly equal to the number of attributes specified in the projection list: $$\text{Degree}(\pi_{A_1, \dots, A_k}(R)) = k$$
2. **Cardinality Bounds:** If $|R| = N$ tuples ($N \ge 1$): $$1 \le |\pi_L(R)| \le N$$
    - If the projection list $L$ contains a candidate key or superkey of $R$, no duplicates can occur, so $|\pi_L(R)| = N$.
    - If the projection list does not include a key, identical sub-tuples merge, yielding $|\pi_L(R)| \le N$.
3. **Idempotence / Cascade Simplification:** Projecting repeatedly over nested attribute sets reduces to projecting only the outermost attribute list: $$\pi_{L_1}(\pi_{L_2}(R)) = \pi_{L_1}(R) \quad \text{provided } L_1 \subseteq L_2$$

---

2.3 The Cartesian Product / Cross Product ($\times$)

Definition & Purpose

The **Cartesian Product** is a binary operator that pairs every tuple of relation $R$ with every tuple of relation $S$. It provides the foundational mechanism for **combining data across multiple tables**.

```
      Table R              Table S                     Table R × S
   ┌─────┬─────┐        ┌─────┬─────┐        ┌─────┬─────┬─────┬─────┐
   │  A  │  B  │        │  C  │  D  │        │  A  │  B  │  C  │  D  │
   ├─────┼─────┤        ├─────┼─────┤        ├─────┼─────┼─────┼─────┤
   │  1  │  2  │        │  x  │  y  │        │  1  │  2  │  x  │  y  │
   │  3  │  4  │        │  u  │  v  │        │  1  │  2  │  u  │  v  │
   └─────┴─────┘        └─────┴─────┘        │  3  │  4  │  x  │  y  │
                                             │  3  │  4  │  u  │  v  │
                                             └─────┴─────┴─────┴─────┘
```

Dimensional Rules

Let relation $R$ have degree $p$ and cardinality $m$ ($|R| = m$). Let relation $S$ have degree $q$ and cardinality $n$ ($|S| = n$).

$$\mathbf{\text{Degree}(R \times S) = p + q}$$

$$\mathbf{\text{Cardinality}(R \times S) = m \times n}$$

Naming Conflicts (Disambiguation)

If relation $R$ and relation $S$ contain an attribute with the same name (e.g., both contain attribute $C$), the resulting schema prepends the source relation name to preserve uniqueness: $$R \times S \implies (A, B, R.C, S.C, D)$$

---

3. Combining Operators: Cross Product with Selection

Because the Selection operator ($\sigma$) is unary, it cannot directly compare attributes across two distinct relations. To compare or link data between two relations, Relational Algebra pairs all rows using a **Cross Product** and then applies a **Selection** condition over the combination:

$$\sigma_{\langle\text{join\_condition}\rangle}(R \times S)$$

```
  Step 1: Compute Cross Product (R × S)
          ──► Generates all possible tuple combinations (m × n rows)
  
  Step 2: Apply Selection Predicate σ_{R.ForeignKey = S.PrimaryKey}
          ──► Filters out invalid cross-combinations, keeping only matching entities
  
  Step 3: Apply Projection π_{Attributes}
          ──► Drops redundant join keys and irrelevant columns
```

Comprehensive Step-by-Step Example

Consider an enterprise schema:

- $\text{Employee}(\underline{\text{eid}}, \text{ename}, \text{sal}, \text{Dno})$
- $\text{Department}(\underline{\text{Dno}}, \text{Dname}, \text{Dlocation})$

```
  Employee Table (3 tuples)                  Department Table (4 tuples)
  ┌─────┬────────┬────────┬─────┐            ┌─────┬───────────┬───────────┐
  │ eid │ ename  │ sal    │ Dno │            │ Dno │ Dname     │ Dlocation │
  ├─────┼────────┼────────┼─────┤            ├─────┼───────────┼───────────┤
  │ e1  │ Aditya │ 25000  │  1  │            │  1  │ Marketing │ Mumbai    │
  │ e2  │ Sneha  │ 30000  │  1  │            │  2  │ Research  │ Hyderabad │
  │ e3  │ Rohan  │ 18000  │  2  │            │  3  │ Finance   │ Delhi     │
  └─────┴────────┴────────┴─────┘            │  4  │ Logistics │ Delhi     │
                                             └─────┴───────────┴───────────┘
```

**Query:** _"Retrieve the_ _eid_ _of all employees whose department is located in Hyderabad."_

Step 1: Compute Full Cartesian Product ($\text{Employee} \times \text{Department}$)

Degree = $4 + 3 = 7$. Cardinality = $3 \times 4 = 12$ tuples:

|Employee.eid|Employee.ename|Employee.sal|Employee.Dno|Department.Dno|Department.Dname|Department.Dlocation|
|---|---|---|---|---|---|---|
|e1|Aditya|25000|1|1|Marketing|Mumbai|
|**e1**|**Aditya**|**25000**|**1**|**2**|**Research**|**Hyderabad**|
|e1|Aditya|25000|1|3|Finance|Delhi|
|e1|Aditya|25000|1|4|Logistics|Delhi|
|e2|Sneha|30000|1|1|Marketing|Mumbai|
|**e2**|**Sneha**|**30000**|**1**|**2**|**Research**|**Hyderabad**|
|e2|Sneha|30000|1|3|Finance|Delhi|
|e2|Sneha|30000|1|4|Logistics|Delhi|
|e3|Rohan|18000|2|1|Marketing|Mumbai|
|**e3**|**Rohan**|**18000**|**2**|**2**|**Research**|**Hyderabad**|
|e3|Rohan|18000|2|3|Finance|Delhi|
|e3|Rohan|18000|2|4|Logistics|Delhi|

Step 2: Apply Cross-Table Selection Predicate

Notice that rows like `(e1, Aditya, ..., Dno=1, Dno=2, Research, Hyderabad)` match the location filter `Dlocation = 'Hyderabad'`, but **Employee.Dno** **does not match** **Department.Dno** ($1 \neq 2$). This row pairs employee `e1` with a department they do not belong to.

To prevent invalid associations, we must enforce the **foreign key link**: $$\sigma_{\text{Employee.Dno} = \text{Department.Dno} \;\wedge\; \text{Dlocation} = \text{'Hyderabad'}}(\text{Employee} \times \text{Department})$$

This compound condition filters the 12 intermediate rows down to 1 valid tuple: $$\mathbf{(e3, Rohan, 18000, 2, 2, Research, Hyderabad)}$$

Step 3: Project Target Column

$$\pi_{\text{eid}}\left(\sigma_{\text{Employee.Dno} = \text{Department.Dno} \;\wedge\; \text{Dlocation} = \text{'Hyderabad'}}(\text{Employee} \times \text{Department})\right) \implies \mathbf{\{e3\}}$$

---

4. Derived Join Mechanics

Joins simplify multi-table queries by combining Cartesian product, selection, and projection into single operators.

```
                                  Join Operators
                                        │
        ┌───────────────────────────────┴───────────────────────────────┐
        ▼                                                               ▼
   Inner Joins                                                     Outer Joins
  (Keep only matching rows)                                      (Preserve unmatched rows with NULLs)
  ─────────────────────────                                      ───────────────────────────────────
  1. Theta / Conditional Join: ⨝_C                               1. Left Outer Join:   ⟕
  2. Equi-Join:                ⨝_{R.A = S.B}                     2. Right Outer Join:  ⟖
  3. Natural Join:             ⨝                                 3. Full Outer Join:   ⟗
```

---

4.1 Theta Join / Conditional Join ($\bowtie_C$)

A **Theta Join** is defined as a Cartesian Product followed immediately by an arbitrary selection condition $C$:

$$\mathbf{R \bowtie_C S = \sigma_C(R \times S)}$$

- The condition $C$ can use any comparison operator: $\{=, <, \le, >, \ge, \neq\}$.
- **Degree:** Does not eliminate any columns. $$\text{Degree}(R \bowtie_C S) = \text{Degree}(R \times S) = \text{Degree}(R) + \text{Degree}(S)$$
- **Cardinality:** At most $m \times n$. $$0 \le |R \bowtie_C S| \le |R| \times |S|$$

---

4.2 Equi-Join

An **Equi-Join** is a specific type of Theta Join where the condition $C$ uses **only the equality operator (**$=$**)**:

$$R \bowtie_{R.A = S.B} S = \sigma_{R.A = S.B}(R \times S)$$

- **Attribute Preservation:** Both join attributes ($R.A$ and $S.B$) are retained in the result schema, even though their values are identical in every row.

---

4.3 Natural Join ($\bowtie$)

Definition & Structural Mechanics

A **Natural Join** enforces equality on **all attributes that share the same name** across both relations, and then automatically projects out the duplicate join columns so that common attributes appear **only once**.

$$\mathbf{R \bowtie S = \pi_{\text{Distinct Attributes}}\left(\sigma_{\text{Common Attributes Equality}}(R \times S)\right)}$$

```
  Relation R(A, B, C)                         Relation S(C, D)
  Common Attribute: C
  ─────────────────────────────────────────────────────────────
  Step 1: Compute Cross Product:          R × S ──► (A, B, R.C, S.C, D)
  Step 2: Filter on Equality of Common:   σ_{R.C = S.C}(R × S)
  Step 3: Project Out Duplicate Column:   π_{A, B, C, D}( ... )
```

Multi-Attribute Common Keys

If $R$ and $S$ share multiple common attributes (e.g., $R(A, B, C)$ and $S(B, C, D)$), the natural join requires equality across **all** of them: $$R \bowtie S = \pi_{A, B, C, D}\left(\sigma_{R.B = S.B \;\wedge\; R.C = S.C}(R \times S)\right)$$

Edge Case: Disjoint Attribute Sets (No Common Attributes)

If $R(A, B)$ and $S(C, D)$ share **no** common attribute names:

- There are no attribute pairs to compare, so the selection condition holds vacuously for all rows.
- No duplicate columns exist to project out.
- **Under this condition, Natural Join is identical to the Cartesian Product:** $$\mathbf{R \bowtie S = R \times S \quad \text{when } \text{Attributes}(R) \cap \text{Attributes}(S) = \emptyset}$$

Natural Join Degree Formula

$$\mathbf{\text{Degree}(R \bowtie S) = \text{Degree}(R) + \text{Degree}(S) - |\text{Attributes}(R) \cap \text{Attributes}(S)|}$$ Consequently: $$\text{Degree}(R \bowtie S) \le \text{Degree}(R \times S)$$

---

5. Outer Joins

In an inner or natural join, tuples from either table that lack a matching value in the other table are omitted from the output. **Outer Joins** retain these non-matching tuples by padding missing attributes with $\text{NULL}$.

```
  Table R(A, B, C)               Table S(C, D)
  ┌───┬───┬───┐                  ┌───┬────┐
  │ A │ B │ C │                  │ C │ D  │
  ├───┼───┼───┤                  ├───┼────┤
  │ 1 │ 2 │ 3 │ ───────────────► │ 3 │ a1 │ (Matches on C = 3)
  │ 3 │ 4 │ 5 │ ───────────────► │ 5 │ c1 │ (Matches on C = 5)
  │ 6 │ 7 │ 1 │ (No match)       │ 2 │ b1 │ (No match)
  └───┴───┴───┘                  └───┴────┘
```

---

5.1 Left Outer Join ($R \ \unicode{x27D5}\ S$)

Definition & Algebraic Formulation

Retains **every tuple from the left relation (**$R$**)**, regardless of whether it matches a tuple in the right relation ($S$). If no match exists in $S$, all attributes from $S$ that are not already in $R$ are populated with $\text{NULL}$:

$$R \ \unicode{x27D5}\ S = (R \bowtie S) \cup \left(\left(R - \pi_{\text{Attributes}(R)}(R \bowtie S)\right) \times \{(\underbrace{\text{NULL}, \dots, \text{NULL}}_{|\text{Attributes}(S) \setminus \text{Attributes}(R)|})\}\right)$$

Step-by-Step Evaluation Trace

- Matched pairs:
    - $(1, 2, 3)$ matches $(3, a1) \implies (1, 2, 3, a1)$
    - $(3, 4, 5)$ matches $(5, c1) \implies (3, 4, 5, c1)$
- Unmatched from Left ($R$):
    - Tuple $(6, 7, 1)$ has $C = 1$. Table $S$ has no record with $C = 1$.
    - Retain $(6, 7, 1)$ and pad right-side attributes ($D$) with $\text{NULL} \implies (6, 7, 1, \text{NULL})$.

**Result (**$R \ \unicode{x27D5}\ S$**):**

|A|B|C|D|
|---|---|---|---|
|1|2|3|a1|
|3|4|5|c1|
|6|7|1|$\text{NULL}$|

---

5.2 Right Outer Join ($R \ \unicode{x27D6}\ S$)

Definition

Retains **every tuple from the right relation (**$S$**)**. If a tuple in $S$ has no match in $R$, all attributes from $R$ that are not already in $S$ are populated with $\text{NULL}$:

$$R \ \unicode{x27D6}\ S = (R \bowtie S) \cup \left(\{(\underbrace{\text{NULL}, \dots, \text{NULL}}_{|\text{Attributes}(R) \setminus \text{Attributes}(S)|})\} \times \left(S - \pi_{\text{Attributes}(S)}(R \bowtie S)\right)\right)$$

Step-by-Step Evaluation Trace

- Matched pairs: $(1, 2, 3, a1)$ and $(3, 4, 5, c1)$.
- Unmatched from Right ($S$):
    - Tuple $(2, b1)$ has $C = 2$. Table $R$ has no record with $C = 2$.
    - Retain $(2, b1)$ and pad left-side attributes ($A, B$) with $\text{NULL} \implies (\text{NULL}, \text{NULL}, 2, b1)$.

**Result (**$R \ \unicode{x27D6}\ S$**):**

|A|B|C|D|
|---|---|---|---|
|1|2|3|a1|
|3|4|5|c1|
|$\text{NULL}$|$\text{NULL}$|2|b1|

---

5.3 Full Outer Join ($R \ \unicode{x27D7}\ S$)

Definition

Retains **all tuples from both relations**. Unmatched tuples from either side are padded with $\text{NULL}$ values:

$$\mathbf{R \ \unicode{x27D7}\ S = (R \ \unicode{x27D5}\ S) \cup (R \ \unicode{x27D6}\ S)}$$

**Result (**$R \ \unicode{x27D7}\ S$**):**

|A|B|C|D|
|---|---|---|---|
|1|2|3|a1|
|3|4|5|c1|
|6|7|1|$\text{NULL}$|
|$\text{NULL}$|$\text{NULL}$|2|b1|

---

6. Algebraic Query Optimization: Selection Pushdown

6.1 The Cost of Un-Optimized Query Processing

Evaluating queries by computing a full Cartesian product (or large join) before filtering creates large intermediate tables, consuming substantial memory and CPU time:

```
               Un-Optimized Strategy                           Optimized Strategy (Pushdown)
          π_{eid}(σ_{Dloc='Hyd'}(Emp ⨝ Dept))              π_{eid}(Emp ⨝ (σ_{Dloc='Hyd'}(Dept)))
                         ┌───┐                                             ┌───┐
                         │ π │                                             │ π │
                         └───┘                                             └───┘
                           │                                                 │
                         ┌───┐                                             ┌───┐
                         │ σ │                                             │ ⨝ │
                         └───┘                                            ┌┴───┴┐
                           │                                              │     │
                         ┌───┐                                          ┌───┐ ┌───┐
                         │ ⨝ │                                          │Emp│ │ σ │
                        ┌┴───┴┐                                         └───┘ └───┘
                        │     │                                                 │
                      ┌───┐ ┌────┐                                            ┌────┐
                      │Emp│ │Dept│                                            │Dept│
                      └───┘ └────┘                                            └────┘
       Large join tree evaluated first.               Selection reduces relation size BEFORE the join!
```

---

6.2 Selection Pushdown Equivalence Rule

When selection condition $C_1$ involves attributes found **only in relation** $S$, the selection can be **pushed down** through the join:

$$\mathbf{\sigma_{C_1}(R \bowtie S) \equiv R \bowtie (\sigma_{C_1}(S))}$$

Similarly, if condition $C_2$ involves attributes found only in $R$: $$\sigma_{C_2}(R \bowtie S) \equiv (\sigma_{C_2}(R)) \bowtie S$$

---

6.3 Mathematical Cost Analysis Example

Consider two relations:

- $R(A, B, C)$ with $|R| = 100$ tuples. Attribute $B$ contains values $1$ through $100$. Exactly **2 tuples** satisfy condition $B \ge 99$.
- $S(C, D)$ with $|S| = 200$ tuples.

Compare the computational effort of evaluating:

Plan A (Filter After Join): $\sigma_{B \ge 99}(R \bowtie S)$

1. Compute join $R \bowtie S$. In the worst-case cross product, this generates: $$100 \times 200 = \mathbf{20{,}000 \text{ intermediate tuples}}$$
2. The selection operator scans all $20{,}000$ tuples to evaluate $B \ge 99$.

Plan B (Selection Pushdown): $(\sigma_{B \ge 99}(R)) \bowtie S$

1. Evaluate $\sigma_{B \ge 99}(R)$ locally on relation $R$. The filter scans 100 tuples and produces: $$\mathbf{2 \text{ tuples}}$$
2. Join the 2 filtered tuples with relation $S$ ($200$ tuples): $$2 \times 200 = \mathbf{400 \text{ intermediate comparisons}}$$

**Performance Gain:** Pushing down the selection reduces intermediate tuple processing by **50x** ($20{,}000 \rightarrow 400$).

---

7. Multi-Table Relational Expressions & Query Formulation

To write relational algebra queries over multi-table enterprise schemas, use a structured three-step translation pipeline:

```
  Step 1: Identify Target Attributes  ──► Determines the outermost Projection (π)
  Step 2: Identify Filtering Rules    ──► Determines the Selection predicates (σ)
  Step 3: Identify Required Tables    ──► Determines the Joins (⨝) or Cross Products (×)
```

Reference Schema

- $\text{EMPLOYEE}(\text{Fname}, \text{Minit}, \text{Lname}, \underline{\text{Ssn}}, \text{Bdate}, \text{Address}, \text{Sex}, \text{Salary}, \text{Super\_ssn}, \text{Dno})$
- $\text{DEPARTMENT}(\text{Dname}, \underline{\text{Dnumber}}, \text{Mgr\_ssn}, \text{Mgr\_start\_date})$
- $\text{DEPT\_LOCATIONS}(\underline{\text{Dnumber}}, \underline{\text{Dlocation}})$
- $\text{PROJECT}(\text{Pname}, \underline{\text{Pnumber}}, \text{Plocation}, \text{Dnum})$

---

Query 1: Department-Employee Join

**Request:** _"Retrieve the first name, last name, and address of all employees who work for the 'Research' department."_

Analysis

1. **Target Attributes:** `Fname, Lname, Address` (from `EMPLOYEE`).
2. **Filter Condition:** $\text{Dname} = \text{'Research'}$ (from `DEPARTMENT`).
3. **Connecting Tables:** Join `EMPLOYEE` with `DEPARTMENT` on $\text{Dno} = \text{Dnumber}$.

Expression Formulation

- **Approach A (Single Composed Expression with Pushdown):** $$\pi_{\text{Fname}, \text{Lname}, \text{Address}}\left(\text{EMPLOYEE} \bowtie_{\text{Dno} = \text{Dnumber}} \left(\sigma_{\text{Dname} = \text{'Research'}}(\text{DEPARTMENT})\right)\right)$$
- **Approach B (Step-by-Step Intermediate Relations via Assignment** $\leftarrow$**):** $$\text{Research\_Dept} \leftarrow \sigma_{\text{Dname} = \text{'Research'}}(\text{DEPARTMENT})$$ $$\text{Research\_Emps} \leftarrow \text{EMPLOYEE} \bowtie_{\text{Dno} = \text{Dnumber}} \text{Research\_Dept}$$ $$\text{Result} \leftarrow \pi_{\text{Fname}, \text{Lname}, \text{Address}}(\text{Research\_Emps})$$

---

Query 2: Three-Table Join (Project-Department-Manager)

**Request:** _"For every project located in 'Stafford', list the project number, the controlling department number, and the department manager's last name, address, and birth date."_

Analysis

1. **Target Attributes:** `Pnumber, Dnum` (from `PROJECT`), `Lname, Address, Bdate` (from `EMPLOYEE`).
2. **Filter Condition:** $\text{Plocation} = \text{'Stafford'}$ (from `PROJECT`).
3. **Connecting Tables:**
    - Filter `PROJECT` where $\text{Plocation} = \text{'Stafford'}$.
    - Join with `DEPARTMENT` on controlling department link: $\text{Dnum} = \text{Dnumber}$.
    - Join that result with `EMPLOYEE` on manager link: $\text{Mgr\_ssn} = \text{Ssn}$.

Step-by-Step Algebraic Construction

1. Filter the project relation locally: $$\text{Stafford\_Projects} \leftarrow \sigma_{\text{Plocation} = \text{'Stafford'}}(\text{PROJECT})$$
2. Join filtered projects with their controlling departments: $$\text{Proj\_Dept} \leftarrow \text{Stafford\_Projects} \bowtie_{\text{Dnum} = \text{Dnumber}} \text{DEPARTMENT}$$
3. Join with the employee table to obtain the manager's personal details: $$\text{Proj\_Dept\_Mgr} \leftarrow \text{Proj\_Dept} \bowtie_{\text{Mgr\_ssn} = \text{Ssn}} \text{EMPLOYEE}$$
4. Project only the requested fields: $$\mathbf{\text{Result} \leftarrow \pi_{\text{Pnumber}, \text{Dnum}, \text{Lname}, \text{Address}, \text{Bdate}}(\text{Proj\_Dept\_Mgr})}$$

---

8. Solved Problems, MCQ/MSQ Analysis & Exam Reference

Problem 1: Duplicate Elimination in Projections

Consider the relation instance $\text{BookDetails}$:

|BOOK_ID|YEAR_PUB|BOOK_TITLE|AUTHOR_NAME|TOTAL_SOLD_COPIES|
|---|---|---|---|---|
|1001|2010|DBMS|KORTH|15000|
|1002|2010|OPERATING SYSTEM|GALVIN|25000|
|1003|2020|COMPILER|ULLMAN|12000|
|1004|1995|DATA STRUCTURES|CORMEN|20000|
|1005|1995|DATA STRUCTURES|ULLMAN|20000|
|1006|1990|COMPUTER NETWORKS|FOROUZAN|15000|
|1007|2010|MACHINE LEARNING|MITCHELL|18000|

**Question A:** Identify the exact output produced by the relational expression: $$\pi_{\text{BOOK\_TITLE}}\left(\sigma_{\text{TOTAL\_SOLD\_COPIES} > 18000}(\text{BookDetails})\right)$$

Step-by-Step Solution

1. **Apply Selection** $\sigma_{\text{TOTAL\_SOLD\_COPIES} > 18000}$**:**
    - Row 1002: $25000 > 18000$ (True) $\implies$ `OPERATING SYSTEM`
    - Row 1004: $20000 > 18000$ (True) $\implies$ `DATA STRUCTURES`
    - Row 1005: $20000 > 18000$ (True) $\implies$ `DATA STRUCTURES`
    - All other rows fail the predicate ($15000, 12000, 18000 \ngtr 18000$).
2. **Apply Projection** $\pi_{\text{BOOK\_TITLE}}$**:**
    - Extract titles: `{'OPERATING SYSTEM', 'DATA STRUCTURES', 'DATA STRUCTURES'}`.
    - Under set semantics, duplicate values are **purged**.
3. **Final Result:**

|BOOK_TITLE|
|---|
|OPERATING SYSTEM|
|DATA STRUCTURES|

_(Note: An output table containing duplicate rows for_ _DATA STRUCTURES_ _is incorrect under set semantics.)_

---

**Question B:** Which operation produces the following output instance?

|BOOK_ID|YEAR_PUB|BOOK_TITLE|AUTHOR_NAME|TOTAL_SOLD_COPIES|
|---|---|---|---|---|
|1002|2010|OPERATING SYSTEM|GALVIN|25000|
|1007|2010|MACHINE LEARNING|MITCHELL|18000|

(A) $\pi_{(\text{YEAR\_PUB} = 2010) \;\vee\; (\text{TOTAL\_SOLD\_COPIES} > 15000)}(\text{BookDetails})$ (B) $\pi_{(\text{YEAR\_PUB} = 2010) \;\wedge\; (\text{TOTAL\_SOLD\_COPIES} > 15000)}(\text{BookDetails})$ (C) $\sigma_{(\text{YEAR\_PUB} = 2010) \;\vee\; (\text{TOTAL\_SOLD\_COPIES} > 15000)}(\text{BookDetails})$ (D) $\sigma_{(\text{YEAR\_PUB} = 2010) \;\wedge\; (\text{TOTAL\_SOLD\_COPIES} > 15000)}(\text{BookDetails})$

Step-by-Step Solution

- **Operator Check:** The operation filters rows while preserving all original columns; this requires **Selection (**$\sigma$**)**, not Projection ($\pi$). This eliminates options (A) and (B).
- **Predicate Check:**
    - In row 1001, $\text{YEAR\_PUB} = 2010$, but $\text{TOTAL\_SOLD\_COPIES} = 15000$ (not $> 15000$). Row 1001 is omitted from the output.
    - An $\vee$ (OR) condition would include row 1001 because its year matches.
    - Therefore, the condition must use logical $\wedge$ **(AND)**: both $\text{YEAR\_PUB} = 2010$ and $\text{TOTAL\_SOLD\_COPIES} > 15000$ must hold.
- **Correct Choice:** **(D)**.

---

Problem 2: Preserving Relations vs. Spurious Tuples (MSQ)

Consider schema instance $\text{Gallery}(\text{PaintingID}, \text{Artist}, \text{Theme})$:

|PaintingID|Artist|Theme|
|---|---|---|
|A12|J.Ray|Landscape|
|A187|J.Ray|Portrait|
|B3|KatieP|Abstract|
|H23|L.Houston|Landscape|

**Question:** Which of the following expressions produce(s) **exactly the same tuples** as the original $\text{Gallery}$ relation? (A) $\pi_{\text{PaintingID}, \text{Artist}}(\text{Gallery}) \bowtie \pi_{\text{PaintingID}, \text{Theme}}(\text{Gallery})$ (B) $\pi_{\text{PaintingID}, \text{Artist}}(\text{Gallery}) \bowtie \pi_{\text{Artist}, \text{Theme}}(\text{Gallery})$ (C) $\pi_{\text{PaintingID}, \text{Theme}}(\text{Gallery}) \bowtie \pi_{\text{PaintingID}, \text{Theme}}(\text{Gallery})$ (D) $\pi_{\text{PaintingID}, \text{Theme}, \text{Artist}}(\text{Gallery}) \times \pi_{\text{Theme}}(\text{Gallery})$

Step-by-Step Solution

- **Option (A):**
    - Sub-relation 1: $R_1(\text{PaintingID}, \text{Artist})$.
    - Sub-relation 2: $R_2(\text{PaintingID}, \text{Theme})$.
    - Common attribute: `PaintingID`.
    - Because `PaintingID` is a candidate key in $\text{Gallery}$, each `PaintingID` uniquely identifies its row. The natural join matches each painting to its original artist and theme without creating false combinations. **Produces the exact original relation (Lossless). (A) is CORRECT.**
- **Option (B):**
    - Sub-relation 1: $R_1(\text{PaintingID}, \text{Artist})$.
    - Sub-relation 2: $R_2(\text{Artist}, \text{Theme})$.
    - Common attribute: `Artist`.
    - Is `Artist` a key? **No.** `J.Ray` painted two paintings: `(A12, Landscape)` and `(A187, Portrait)`.
    - Natural join on `Artist = 'J.Ray'` pairs both painting IDs with both themes:
        - $(A12, \text{J.Ray}) \bowtie (\text{J.Ray}, \text{Portrait}) \implies \mathbf{(A12, \text{J.Ray}, \text{Portrait})}$ **[SPURIOUS TUPLE]**
        - $(A187, \text{J.Ray}) \bowtie (\text{J.Ray}, \text{Landscape}) \implies \mathbf{(A187, \text{J.Ray}, \text{Landscape})}$ **[SPURIOUS TUPLE]**
    - This output contains 6 tuples instead of the original 4. **(B) is INCORRECT.**
- **Option (C):**
    - Both sub-relations are projected onto $(\text{PaintingID}, \text{Theme})$.
    - The attribute `Artist` is missing entirely from both sub-relations and the final result. **(C) is INCORRECT.**
- **Option (D):**
    - Computes a Cartesian Product with $\pi_{\text{Theme}}(\text{Gallery})$.
    - This multiplies each original tuple by the 3 distinct themes, yielding 12 tuples with duplicate columns. **(D) is INCORRECT.**
- **Correct Choice:** **(A)**.

---

Problem 3: Attribute Substitution in Natural Joins

Consider relation $\text{Gardens}(\text{Name}, \text{Location}, \text{OpensAt}, \text{ClosesAt}, \text{KnownFor})$:

|Name|Location|OpensAt|ClosesAt|KnownFor|
|---|---|---|---|---|
|Bageecha|Delhi|10am|6pm|Orchids|
|FloralParadise|Delhi|10am|7.30pm|Sunflower|
|TreeLand|Mumbai|1pm|10pm|Anthuriums|
|TreeLand|Mumbai|1pm|10pm|Hyacinths|
|FloralParadise|Pune|8am|11pm|Celosia|

Given sub-relations: $$R_1 = \pi_{X, Y}\left(\sigma_{\text{OpensAt} = \text{'10am'}}(\text{Gardens})\right)$$ $$R_2 = \pi_{M, N}\left(\sigma_{\text{Location} = \text{'Pune'}}(\text{Gardens})\right)$$

**Question:** What attributes must replace $X, Y, M, N$ such that the natural join $R_1 \bowtie R_2$ produces the single tuple: $$\mathbf{(FloralParadise, Delhi, Celosia)}$$

(A) $X = \text{Name},\; Y = \text{Location},\; M = \text{Location},\; N = \text{KnownFor}$ (B) $X = \text{Name},\; Y = \text{Location},\; M = \text{Name},\; N = \text{KnownFor}$ (C) $X = \text{Name},\; Y = \text{KnownFor},\; M = \text{Location},\; N = \text{KnownFor}$ (D) $X = \text{Name},\; Y = \text{KnownFor},\; M = \text{Name},\; N = \text{Location}$

Step-by-Step Solution

1. **Analyze Target Output:**
    - Target tuple: `(FloralParadise, Delhi, Celosia)`.
    - Attributes in the target schema: `Name`, `Location`, and `KnownFor`.
2. **Evaluate the Source Rows:**
    - In $R_1$, $\sigma_{\text{OpensAt} = \text{'10am'}}$ matches two rows:
        - `(Bageecha, Delhi)`
        - `(FloralParadise, Delhi)`
    - In $R_2$, $\sigma_{\text{Location} = \text{'Pune'}}$ matches one row:
        - `(FloralParadise, Pune, 8am, 11pm, Celosia)`
3. **Determine the Natural Join Key:**
    - To combine `Delhi` (from $R_1$) with `Celosia` (from $R_2$), the two tables must join on an attribute common to both records.
    - `FloralParadise` appears in both source rows as the **Name** attribute.
    - Therefore, `Name` must be the common join attribute:
        - $X = \text{Name}$ (in $R_1$)
        - $M = \text{Name}$ (in $R_2$)
4. **Determine the Remaining Attributes:**
    - $R_1$ must provide `Location` ($Y = \text{Location}$) to supply `Delhi`.
    - $R_2$ must provide `KnownFor` ($N = \text{KnownFor}$) to supply `Celosia`.
5. **Verify the Join:**
    - $R_1(\text{Name}, \text{Location}) = \{(\text{Bageecha}, \text{Delhi}), (\text{FloralParadise}, \text{Delhi})\}$
    - $R_2(\text{Name}, \text{KnownFor}) = \{(\text{FloralParadise}, \text{Celosia})\}$
    - $R_1 \bowtie R_2$ matches on common attribute `Name = 'FloralParadise'`: $$\implies \mathbf{(FloralParadise, Delhi, Celosia)}$$
6. **Correct Choice:** **(B)**.

---

Important Formulas, Definitions & Exam Traps

```
  ┌───────────────────────┬───────────────────────────────┬──────────────────────────────┐
  │ Operator              │ Degree (Columns)              │ Cardinality (Rows)           │
  ├───────────────────────┼───────────────────────────────┼──────────────────────────────┤
  │ Selection σ_C(R)      │ Equal to Deg(R)               │ 0 ≤ |σ_C(R)| ≤ |R|           │
  │ Projection π_L(R)     │ Equal to |L|                  │ 1 ≤ |π_L(R)| ≤ |R| (if |R|≥1)│
  │ Cross Product R × S   │ Deg(R) + Deg(S)               │ |R| × |S|                    │
  │ Conditional Join ⨝_C  │ Deg(R) + Deg(S)               │ 0 ≤ |R ⨝_C S| ≤ |R| × |S|    │
  │ Natural Join R ⨝ S    │ Deg(R)+Deg(S) − |Common Attr| │ 0 ≤ |R ⨝ S| ≤ |R| × |S|      │
  └───────────────────────┴───────────────────────────────┴──────────────────────────────┘
```

Core Pitfalls & Concepts to Remember

1. **Projection Purges Duplicates:** Unlike SQL `SELECT` (which defaults to `ALL`), Relational Algebra's $\pi$ operator always eliminates duplicate rows.
2. **Natural Join Without Common Attributes:** If two relations share no attributes with identical names, their natural join does **not** fail; it evaluates as a **Cartesian Product** ($R \bowtie S = R \times S$).
3. **Selection Pushdown Efficiency:** Always push selections below joins before evaluating query trees: $$\sigma_C(R \bowtie S) \equiv (\sigma_C(R)) \bowtie S \quad (\text{if } C \text{ references only } R)$$ This reduces the volume of intermediate data compared to filtering after the join.
4. **Spurious Tuples:** Joining two relations on an attribute that is **not a candidate key** in either relation can produce false, invalid combinations (spurious tuples). A lossless join requires the common attribute(s) to form a superkey in at least one of the relations.
