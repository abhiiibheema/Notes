Functional Dependency (FD) Theory & Foundations

Core Concept & Intuition

A **Functional Dependency (FD)** is a semantic constraint between two sets of attributes in a relational database schema. It formalizes the concept of a mathematical function $y = f(x)$: once the input $X$ is determined, the output $Y$ is uniquely fixed.

In a relation schema $R$, given two attribute sets $X, Y \subseteq R$, the functional dependency: $$X \rightarrow Y$$ (read as _"_$X$ _functionally determines_ $Y$_"_ or _"_$Y$ _is functionally dependent on_ $X$_"_) states that whenever two tuples agree on their values for attribute set $X$, they **must** also agree on their values for attribute set $Y$.

```
                          Functional Dependency: X ──► Y
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │ Condition:  If  t1[X] = t2[X]   ──►   THEN  t1[Y] = t2[Y]                   │
  │ Meaning:    Agreement on X guarantees identical values in Y.                │
  └─────────────────────────────────────────────────────────────────────────────┘
```

Formal Mathematical Definition

For any valid relational instance $r(R)$, $X \rightarrow Y$ holds if and only if: $$\forall \, t_1, t_2 \in r(R), \quad \left(t_1[X] = t_2[X] \implies t_1[Y] = t_2[Y]\right)$$

---

Operational Cases: How FDs Behave on Data Instances

When validating whether an FD $X \rightarrow Y$ holds on a given table instance, analyze the left-hand side ($X$) across tuples:

```
                                  Evaluating X ──► Y
                                          │
            ┌─────────────────────────────┴─────────────────────────────┐
            ▼                                                           ▼
     Case 1: All values of X                                     Case 2: Duplicate values
          are Distinct                                              exist in X
            │                                                           │
            ▼                                                           ▼
  Premise t1[X] = t2[X] is never                              Must inspect attribute Y:
  satisfied for distinct tuples.                              • If t1[Y] = t2[Y]: Holds ✓
  ──► FD holds VACUOUSLY / TRIVIALLY.                         • If t1[Y] ≠ t2[Y]: VIOLATED ✗
  ──► X can determine ANY attribute!
```

- **Case 1: All values in** $X$ **are distinct (unique).** If no two tuples share the same value for $X$, the condition $t_1[X] = t_2[X]$ never arises for distinct rows. Consequently, the implication $t_1[X] = t_2[X] \implies t_1[Y] = t_2[Y]$ is never contradicted. **Key Rule:** An attribute with all unique values functionally determines **every** attribute in the relation.
- **Case 2: Duplicate values exist in** $X$**.** If two or more tuples have identical values in $X$, inspect their corresponding values in $Y$:
    - If their $Y$ values are identical, the dependency is satisfied.
    - If any two tuples share the same $X$ value but have different $Y$ values, the dependency is **violated**.

---

Step-by-Step Instance Validation Example

Consider the relation instance $r(A, B, C)$:

|$A$|$B$|$C$|
|---|---|---|
|1|4|2|
|3|5|6|
|3|4|6|
|7|3|8|
|9|1|0|

Let us systematically test the following proposed dependencies:

```
  ┌───────────────┬────────────────────────────────────────────────────────┬─────────────┐
  │ Proposed FD   │ Evaluation Trace                                       │ Status      │
  ├───────────────┼────────────────────────────────────────────────────────┼─────────────┤
  │ A ──► B       │ Tuples 2 & 3 have A = 3. But Tuple 2 has B = 5 while    │ VIOLATED ✗  │
  │               │ Tuple 3 has B = 4 (5 ≠ 4).                             │             │
  ├───────────────┼────────────────────────────────────────────────────────┼─────────────┤
  │ A ──► C       │ Tuples 2 & 3 have A = 3. Both have C = 6 (6 = 6).       │ HOLDS ✓     │
  │               │ All other A values (1, 7, 9) are unique.               │             │
  ├───────────────┼────────────────────────────────────────────────────────┼─────────────┤
  │ AB ──► C      │ AB pairs: (1,4), (3,5), (3,4), (7,3), (9,1).           │ HOLDS ✓     │
  │               │ Every composite pair is distinct! Holds vacuously.     │             │
  ├───────────────┼────────────────────────────────────────────────────────┼─────────────┤
  │ C ──► A       │ Tuples 2 & 3 have C = 6. Both have A = 3 (3 = 3).       │ HOLDS ✓     │
  │               │ All other C values (2, 8, 0) are distinct.             │             │
  ├───────────────┼────────────────────────────────────────────────────────┼─────────────┤
  │ BC ──► A      │ BC pairs: (4,2), (5,6), (4,6), (3,8), (1,0).           │ HOLDS ✓     │
  │               │ All composite pairs are distinct. Holds vacuously.     │             │
  ├───────────────┼────────────────────────────────────────────────────────┼─────────────┤
  │ AC ──► B      │ Tuples 2 & 3 both have AC = (3, 6).                    │ VIOLATED ✗  │
  │               │ However, Tuple 2 has B = 5 while Tuple 3 has B = 4!    │             │
  └───────────────┴────────────────────────────────────────────────────────┴─────────────┘
```

---

Classification: Trivial vs. Non-Trivial Dependencies

Functional dependencies are categorized based on the set relationship between the left-hand side (LHS) and right-hand side (RHS) attributes:

```
                        Types of Functional Dependencies
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
     Trivial FD: Y ⊆ X                                   Non-Trivial FD: Y ⊈ X
   (X ∩ Y = Y ≠ ∅)                                                │
   Attribute already known                             ┌──────────┴──────────┐
   from LHS.                                           ▼                     ▼
   Always holds universally!                     Completely            Semi-Non-Trivial
   Examples:                                     Non-Trivial           (Overlap exists)
   • A ──► A                                     (X ∩ Y = ∅)           (Y ⊈ X and X ∩ Y ≠ ∅)
   • AB ──► A                                    Examples:             Examples:
   • AB ──► AB                                   • A ──► B             • AB ──► BC
                                                 • AC ──► B            • Sid, Cid ──► Sid, Sname
```

1. Trivial Functional Dependency

- **Definition:** An FD $X \rightarrow Y$ is trivial if the right-hand side is a subset of the left-hand side ($Y \subseteq X$).
- **Set Condition:** $X \cap Y = Y$.
- **Core Property:** A trivial dependency carries zero domain-specific information. It holds universally in **every** relational schema and on **every** conceivable table instance regardless of data, because an attribute value naturally determines itself.
- **Examples:** $\text{Sid} \rightarrow \text{Sid}$ $\{\text{Sid}, \text{Sname}\} \rightarrow \text{Sid}$ $\{\text{Sid}, \text{Sname}\} \rightarrow \text{Sname}$ $AB \rightarrow A$, $AB \rightarrow B$, $AB \rightarrow AB$

2. Non-Trivial Functional Dependency

- **Definition:** An FD $X \rightarrow Y$ is non-trivial if at least one attribute on the RHS does not appear on the LHS ($Y \not\subseteq X$).
- **Sub-types:**
    - **Completely Non-Trivial:** The attribute sets are completely disjoint: $$X \cap Y = \emptyset$$ _Examples:_ $A \rightarrow B$, $AC \rightarrow B$, $\text{Sid} \rightarrow \text{Sname}$, $\{\text{Sid}, \text{Cid}\} \rightarrow \text{Sname}$.
    - **Semi-Non-Trivial:** The RHS contains new attributes, but shares some overlap with the LHS ($Y \not\subseteq X$ and $X \cap Y \neq \emptyset$). _Example:_ $AB \rightarrow BC$ (since $C$ is new, but $B$ is shared). Using inference rules, this can be split into trivial $AB \rightarrow B$ and completely non-trivial $AB \rightarrow C$.

---

Armstrong’s Axioms & Inference Rules

Given an initial set of functional dependencies $F$, other dependencies are logically implied. William W. Armstrong developed a set of sound and complete inference axioms to deduce all valid dependencies.

Foundational Properties

- **Soundness:** Any dependency derived using these axioms is guaranteed to hold in every relation instance that satisfies $F$ (no false positives).
- **Completeness:** Repeated application of these axioms will generate **all** functional dependencies that logically follow from $F$ (the complete closure $F^+$).

```
                      Inference Axioms (Armstrong's Rules)
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
     Primary Axioms                                        Secondary / Derived Rules
  1. Reflexivity:                                       4. Union (Additivity):
     If Y ⊆ X ──► X ──► Y                                  X ──► Y and X ──► Z ──► X ──► YZ
  2. Augmentation:                                      5. Decomposition (Projectivity):
     If X ──► Y ──► XZ ──► YZ                              X ──► YZ ──► X ──► Y and X ──► Z
  3. Transitivity:                                      6. Pseudotransitivity:
     If X ──► Y and Y ──► Z ──► X ──► Z                    X ──► Y and YW ──► Z ──► XW ──► Z
```

---

Primary (Fundamental) Axioms

1. Axiom of Reflexivity

- **Statement:** If $Y \subseteq X$, then $X \rightarrow Y$.
- **Intuition:** Any attribute set uniquely determines any of its own subsets.
- **Example:** If $X = \{A, B\}$ and $Y = \{A\}$, then $AB \rightarrow A$.

2. Axiom of Augmentation

- **Statement:** If $X \rightarrow Y$, then $XZ \rightarrow YZ$ (and consequently $XZ \rightarrow Y$) for any attribute set $Z$.
- **Intuition:** Adding the same context $Z$ to both sides cannot destroy an existing functional relationship.
- **Example:** If $\text{RollNo} \rightarrow \text{Fee}$, then $\{\text{RollNo}, \text{Name}\} \rightarrow \{\text{Fee}, \text{Name}\}$ and $\{\text{RollNo}, \text{Name}\} \rightarrow \text{Fee}$.

3. Axiom of Transitivity

- **Statement:** If $X \rightarrow Y$ and $Y \rightarrow Z$, then $X \rightarrow Z$.
- **Intuition:** If $X$ locks down the identity of $Y$, and $Y$ locks down the identity of $Z$, then knowing $X$ indirectly locks down $Z$.
- **Example:** If $\text{EmpID} \rightarrow \text{DeptID}$ and $\text{DeptID} \rightarrow \text{DeptLocation}$, then $\text{EmpID} \rightarrow \text{DeptLocation}$.

---

Secondary (Derived) Rules

These rules are derived directly from the three primary axioms:

4. Union Rule (Additivity)

- **Statement:** If $X \rightarrow Y$ and $X \rightarrow Z$, then $X \rightarrow YZ$.
- **Derivation Proof:**
    1. $X \rightarrow Y \implies XX \rightarrow XY \implies X \rightarrow XY$ (Augmenting by $X$).
    2. $X \rightarrow Z \implies XY \rightarrow YZ$ (Augmenting by $Y$).
    3. By Transitivity on $X \rightarrow XY$ and $XY \rightarrow YZ$, we obtain $\mathbf{X \rightarrow YZ}$.

5. Decomposition Rule (Projectivity)

- **Statement:** If $X \rightarrow YZ$, then $X \rightarrow Y$ and $X \rightarrow Z$.
- **Derivation Proof:**
    1. $Y \subseteq YZ$, so by Reflexivity, $YZ \rightarrow Y$.
    2. By Transitivity on $X \rightarrow YZ$ and $YZ \rightarrow Y$, we get $\mathbf{X \rightarrow Y}$.
    3. Similarly, $Z \subseteq YZ \implies YZ \rightarrow Z \implies \mathbf{X \rightarrow Z}$.

6. Pseudotransitivity Rule

- **Statement:** If $X \rightarrow Y$ and $YW \rightarrow Z$, then $XW \rightarrow Z$.
- **Derivation Proof:**
    1. $X \rightarrow Y \implies XW \rightarrow YW$ (Augmenting by $W$).
    2. Since $XW \rightarrow YW$ and $YW \rightarrow Z$, by Transitivity, $\mathbf{XW \rightarrow Z}$.

---

Critical Traps & Negative Rules

1. **The LHS Decomposition Fallacy (MOST FREQUENT EXAM ERROR):**
    - Decomposition works **ONLY on the Right-Hand Side (RHS)**, never on the Left-Hand Side (LHS).
    - $X \rightarrow YZ \implies X \rightarrow Y \text{ and } X \rightarrow Z$ (VALID).
    - $XY \rightarrow Z \;\mathbf{\not\implies}\; X \rightarrow Z \text{ or } Y \rightarrow Z$ (INVALID). _Counter-example:_ In an enrollment table, $\{\text{StudentID}, \text{CourseID}\} \rightarrow \text{Grade}$. Neither $\text{StudentID} \rightarrow \text{Grade}$ nor $\text{CourseID} \rightarrow \text{Grade}$ holds on its own.
2. **The Symmetry Fallacy:**
    - Functional dependency is a directed mapping, **not** an algebraic equality.
    - $X \rightarrow Y \;\mathbf{\not\implies}\; Y \rightarrow X$.

---

Attribute Closure Algorithm ($\{X\}^+$)

Definition & Purpose

The **attribute closure** of an attribute set $X$ under a set of functional dependencies $F$, denoted as $\mathbf{\{X\}^+}$ (or $X^+$), is the set of **all** attributes in schema $R$ that are functionally determined by $X$ using dependencies in $F$: $$X^+ = \{A \in R \mid F \vDash X \rightarrow A\}$$

Attribute closure is the single most important computational tool in relational database design:

- It tests whether a specific dependency $X \rightarrow Y$ is logically valid.
- It finds candidate keys and superkeys.
- It determines equivalence of dependency sets and constructs minimal covers.

---

The Closure Algorithm

```
  Algorithm: Attribute Closure Computation
  ──────────────────────────────────────────
  Input:   Relation schema R, set of FDs F, attribute set X ⊆ R
  Output:  Attribute closure X+

  Step 1:  Initialize Closure:
           X+ = X                                  // Trivial reflexivity

  Step 2:  Iterative Expansion:
           Repeat
               For each FD (Y ──► Z) in F:
                   If Y ⊆ X+:                      // All LHS attributes are known
                       X+ = X+ ∪ Z                 // Absorb RHS attributes
           Until X+ does not change in a full pass

  Step 3:  Return X+
```

---

Validating FDs Using Attribute Closures

To test whether a dependency $X \rightarrow Y$ logically follows from $F$:

1. Compute the closure of the LHS: $X^+$ under $F$.
2. **Membership Check:**
    - If $Y \subseteq X^+$, the dependency $X \rightarrow Y$ is **VALID**.
    - If any attribute of $Y$ is not in $X^+$, the dependency is **INVALID**.

Worked Example 1: Formal Axiomatic vs. Closure Derivation

**Problem:** Given $R(A, B, C, D)$ with $F = \{A \rightarrow B, BC \rightarrow D\}$. Does $AC \rightarrow D$ hold?

- **Method 1: Using Inference Axioms**
    1. Start with $A \rightarrow B$.
    2. Augment both sides by $C$: $AC \rightarrow BC$.
    3. We are given $BC \rightarrow D$.
    4. By Transitivity on $AC \rightarrow BC$ and $BC \rightarrow D$, we deduce: $$\mathbf{AC \rightarrow D} \quad \text{(Valid!)}$$
- **Method 2: Using Attribute Closure**
    1. Compute $\{AC\}^+$ under $F$:
        - Initialize: $\{AC\}^+ = \{A, C\}$.
        - Apply $A \rightarrow B$ (since $A \subseteq \{A, C\}$): $\{AC\}^+ = \{A, B, C\}$.
        - Apply $BC \rightarrow D$ (since $BC \subseteq \{A, B, C\}$): $\{AC\}^+ = \{A, B, C, D\}$.
    2. Check if $D \in \{AC\}^+$:
        - $D \in \{A, B, C, D\}$. Therefore, $\mathbf{AC \rightarrow D}$ is strictly valid!

Worked Example 2: Multi-Step Transitive Closure

**Problem:** Given $F = \{A \rightarrow B, C \rightarrow X, BX \rightarrow Z\}$. Can we derive $AC \rightarrow Z$?

- Compute $\{AC\}^+$:
    - Initial: $\{AC\}^+ = \{A, C\}$.
    - Apply $A \rightarrow B \implies \{AC\}^+ = \{A, B, C\}$.
    - Apply $C \rightarrow X \implies \{AC\}^+ = \{A, B, C, X\}$.
    - Apply $BX \rightarrow Z$ (since $BX \subseteq \{A, B, C, X\}$) $\implies \{AC\}^+ = \{A, B, C, X, Z\}$.
- Since $Z \in \{AC\}^+$, $\mathbf{AC \rightarrow Z}$ is valid.

---

Solved Exam Problem: Multi-Select Question (MSQ)

**Question:** Suppose the following functional dependencies hold on relation $U(P, Q, R, S, T)$:

1. $P \rightarrow QR$
2. $RS \rightarrow T$

Which of the following dependencies can be inferred? (A) $PS \rightarrow T$ (B) $R \rightarrow T$ (C) $P \rightarrow R$ (D) $PS \rightarrow Q$

Step-by-Step Verification

- **Evaluate Option (C):** $P \rightarrow R$ Compute $P^+$:
    - Initial: $P^+ = \{P\}$.
    - Using $P \rightarrow QR \implies P^+ = \{P, Q, R\}$.
    - No further rules apply.
    - Since $R \in P^+$, **Option (C) is TRUE**.
- **Evaluate Option (D):** $PS \rightarrow Q$ Compute $\{PS\}^+$:
    - Initial: $\{PS\}^+ = \{P, S\}$.
    - Since $P \subseteq \{PS\}^+$, apply $P \rightarrow QR \implies \{PS\}^+ = \{P, Q, R, S\}$.
    - Since $Q \in \{PS\}^+$, **Option (D) is TRUE**.
- **Evaluate Option (A):** $PS \rightarrow T$ Continue evaluating $\{PS\}^+$:
    - Current closure: $\{PS\}^+ = \{P, Q, R, S\}$.
    - Since $RS \subseteq \{P, Q, R, S\}$, apply $RS \rightarrow T \implies \{PS\}^+ = \{P, Q, R, S, T\}$.
    - Since $T \in \{PS\}^+$, **Option (A) is TRUE**.
- **Evaluate Option (B):** $R \rightarrow T$ Compute $R^+$:
    - Initial: $R^+ = \{R\}$.
    - Check dependencies: $P \rightarrow QR$ needs $P$; $RS \rightarrow T$ needs both $R$ and $S$.
    - Neither applies. $R^+ = \{R\}$.
    - Since $T \notin R^+$, **Option (B) is FALSE**.
- **Final Correct Options:** **(A), (C), and (D)**.

---

Candidate Key Derivation from Functional Dependencies

Formal Definition via Closures

Given a relation schema $R$ and an FD set $F$:

1. **Superkey Condition:** A subset of attributes $K \subseteq R$ is a **superkey** if its attribute closure covers all attributes of $R$: $$K^+ = R$$
2. **Candidate Key Condition:** $K$ is a **candidate key** if:
    - $K^+ = R$ (Uniqueness / Superkey property), **AND**
    - $\forall \, A \in K, \; (K \setminus \{A\})^+ \neq R$ (Minimality / Irreducibility property).

---

The 4-Category Attribute Classification Framework

Testing every subset of $2^n$ attribute combinations is computationally prohibitive. By analyzing where attributes appear across the LHS and RHS of dependencies in $F$, attributes partition into **four distinct categories**:

```
                       Attribute Placement Partition
                                     │
      ┌──────────────────────────────┼──────────────────────────────┐
      ▼                              ▼                              ▼
  Category 1                     Category 2                     Category 4
  (Left-Only)                    (Right-Only)                   (Neither / Absent)
  Appear ONLY on LHS.            Appear ONLY on RHS.            Do not appear in F.
  Cannot be derived by           Can be derived, but cannot     Cannot be derived by
  any other attribute.           derive anything else.          anything.
  ─────────────────────          ──────────────────────────     ─────────────────────
  MUST be in EVERY CK!           CANNOT be in ANY CK!           MUST be in EVERY CK!
                                     │
                                     ▼
                                 Category 3
                                (Both Sides)
                                Appear on both LHS and RHS.
                                Might or might not be in a CK.
                                ──────────────────────────────
                                Tested incrementally!
```

|Category|Syntactic Position in $F$|Core Relational Property|Membership Rule in Candidate Keys|
|---|---|---|---|
|**Category 1 (Essential)**|Appears **ONLY on LHS**|No FD can derive these attributes; they must supply their own value.|**MUST be present in EVERY candidate key.**|
|**Category 4 (Essential)**|**Absent from** $F$ (neither side)|Completely independent; cannot be derived by any functional dependency.|**MUST be present in EVERY candidate key.**|
|**Category 2 (Redundant)**|Appears **ONLY on RHS**|Derived by other attributes, but cannot help derive any new attribute.|**CAN NEVER be part of ANY candidate key.**|
|**Category 3 (Middle)**|Appears on **BOTH sides**|Can derive attributes and can also be derived by others.|May or may not be part of a candidate key; tested in combination with essential attributes.|

---

Systematic Candidate Key Derivation Algorithm

```
  Algorithm: Find All Candidate Keys
  ─────────────────────────────────
  Step 1: Identify Essential Core:
          Core = (Attributes appearing ONLY on LHS) ∪ (Attributes ABSENT from F)

  Step 2: Test Core Closure:
          Compute (Core)+ under F.
          • If (Core)+ = R:
            Core is the UNIQUE Candidate Key! Stop.
          • If (Core)+ ≠ R:
            Proceed to Step 3.

  Step 3: Combine with Middle Attributes:
          Middle = (Attributes appearing on BOTH LHS and RHS)
          • Test 1-attribute additions: For each M ∈ Middle, compute (Core ∪ {M})+.
            If closure = R, then (Core ∪ {M}) is a Candidate Key.
          • Test 2-attribute additions: If needed, combine Core with pairs from Middle
            (ensuring no subset is already a recognized Candidate Key).
          • Repeat systematically until all candidate keys are identified.
```

---

Solved Examples & Key Derivation Patterns

Pattern 1: Multi-Attribute Candidate Keys via Branching

**Problem:** Let $R(A, B, C, D)$ with $F = \{AB \rightarrow C, C \rightarrow D, D \rightarrow B\}$. Find all candidate keys.

- **Step 1: Attribute Classification**
    - LHS attributes: $\{A, B, C, D\}$.
    - RHS attributes: $\{B, C, D\}$.
    - $A$ appears **only on the LHS**.
    - Attributes $B, C, D$ appear on **both LHS and RHS**.
    - **Essential attribute:** $A$ **must** be part of every candidate key.
- **Step 2: Check Essential Core Closure**
    - $A^+ = \{A\} \neq R$. (Cannot form a key alone; needs companion attributes).
- **Step 3: Test 2-Attribute Combinations with** $A$
    - **Test** $AB$**:** $\{AB\}^+ = \{A, B\} \cup \{C\} \cup \{D\} = \{A, B, C, D\} = R$. No proper subset of $AB$ is a key (since $A^+ = \{A\}$ and $B^+ = \{B\}$). $\implies \mathbf{AB}$ **is a Candidate Key**.
    - **Test** $AC$**:** $\{AC\}^+ = \{A, C\} \cup \{D\} \cup \{B\} = \{A, C, D, B\} = R$. $A^+ = \{A\}$, $C^+ = \{C, D, B\}$ (neither is $R$). $\implies \mathbf{AC}$ **is a Candidate Key**.
    - **Test** $AD$**:** $\{AD\}^+ = \{A, D\} \cup \{B\} \cup \{C\} = \{A, D, B, C\} = R$. $A^+ = \{A\}$, $D^+ = \{D, B\}$ (neither is $R$). $\implies \mathbf{AD}$ **is a Candidate Key**.
- **Conclusion:** The candidate keys are $\mathbf{AB, AC, AD}$.

---

Pattern 2: Cyclic Dependencies with Unconstrained Attributes

**Problem:** Relation $R(A, B, C, D, E)$ with $F = \{A \rightarrow B, B \rightarrow C, C \rightarrow D, D \rightarrow A\}$. Find all candidate keys.

- **Step 1: Identify Essential Attributes**
    - Look at attribute $E$: $E$ **never appears anywhere in** $F$!
    - Since $E$ cannot be derived by any functional dependency, $E$ **must be included in every candidate key**.
- **Step 2: Test Candidate Key Candidates with** $E$
    - Notice the cycle among the other attributes: $A \rightarrow B \rightarrow C \rightarrow D \rightarrow A$.
    - $A^+ = \{A, B, C, D\}$. With $E$: $\{AE\}^+ = \{A, B, C, D, E\} = R$.
    - Similarly:
        - $\{BE\}^+ = \{B, C, D, A, E\} = R$.
        - $\{CE\}^+ = \{C, D, A, B, E\} = R$.
        - $\{DE\}^+ = \{D, A, B, C, E\} = R$.
- **Conclusion:** The candidate keys are $\mathbf{AE, BE, CE, DE}$.

---

Pattern 3: Eight-Attribute Key Derivation (GATE Problem)

**Problem:** Relation $R(A, B, C, D, E, F, G, H)$ has functional dependencies: $$F = \{CH \rightarrow G, \; A \rightarrow BC, \; B \rightarrow CFH, \; E \rightarrow A, \; F \rightarrow EG\}$$ How many candidate keys does the relation have?

- **Step 1: Locate the Essential Attribute**
    - Check every attribute against LHS and RHS in $F$:
        - LHS: $A, B, C, E, F, H$.
        - RHS: $A, B, C, E, F, G, H$.
        - **Attribute** $D$ **does NOT appear anywhere in** $F$!
    - Therefore, $D$ **must be present in every candidate key**.
- **Step 2: Trace Closures of Pairs Containing** $D$
    - **Test** $AD$**:** $\{AD\}^+ = \{A, D\} \cup \{B, C\} \cup \{F, H\} \cup \{E, G\} = \{A, B, C, D, E, F, G, H\} = R$. $\implies \mathbf{AD}$ **is a Candidate Key (Key 1)**.
    - **Trace backwards using RHS occurrences:**
        - In $E \rightarrow A$: Since $AD$ is a key and $E \rightarrow A$, test $ED$: $\{ED\}^+ = \{E, D\} \cup \{A\} \cup \dots = R \implies \mathbf{ED}$ **is a Candidate Key (Key 2)**.
        - In $F \rightarrow EG$: Since $ED$ is a key and $F \rightarrow E$, test $FD$: $\{FD\}^+ = \{F, D\} \cup \{E, G\} \cup \{A\} \cup \dots = R \implies \mathbf{FD}$ **is a Candidate Key (Key 3)**.
        - In $B \rightarrow CFH$: Since $FD$ is a key and $B \rightarrow F$, test $BD$: $\{BD\}^+ = \{B, D\} \cup \{C, F, H\} \cup \{E, G\} \cup \{A\} \cup \dots = R \implies \mathbf{BD}$ **is a Candidate Key (Key 4)**.
        - Can $CH$ derive $B$ or others? $\{CHD\}^+ = \{C, H, D, G\} \neq R$. (Cannot derive remaining attributes).
- **Total Candidate Keys:** Exactly **** ($AD, BD, ED, FD$).

---

Pattern 4: Large Schema Elimination (GATE Problem)

**Problem:** Given $R(E, F, G, H, I, J, K, L, M, N)$ and dependencies: $$F = \{\{E, F\} \rightarrow \{G\}, \; \{F\} \rightarrow \{I, J\}, \; \{E, H\} \rightarrow \{K, L\}, \; \{K\} \rightarrow \{M\}, \; \{L\} \rightarrow \{N\}\}$$ What is the candidate key for $R$? (A) $\{E, F\}$ (B) $\{E, F, H\}$ (C) $\{E, F, H, K, L\}$ (D) $\{E\}$

- **Analysis:**
    - Find attributes that **never appear on the RHS**:
        - RHS contains: $G, I, J, K, L, M, N$.
        - Attributes missing from RHS: $E, F, H$.
    - Therefore, $\{E, F, H\}$ **must be a subset of every candidate key**.
    - Compute $\{E, F, H\}^+$:
        - Initial: $\{E, F, H\}$.
        - From $F \rightarrow \{I, J\} \implies \{E, F, H, I, J\}$.
        - From $\{E, F\} \rightarrow \{G\} \implies \{E, F, H, I, J, G\}$.
        - From $\{E, H\} \rightarrow \{K, L\} \implies \{E, F, H, I, J, G, K, L\}$.
        - From $K \rightarrow \{M\} \implies \dots \cup \{M\}$.
        - From $L \rightarrow \{N\} \implies \dots \cup \{N\} = R$.
    - Since $\{E, F, H\}$ derives all attributes and is irreducible, it is the unique candidate key.
- **Correct Choice:** **(B)** $\{E, F, H\}$.

---

Equivalence of Functional Dependency Sets (Covering)

Theoretical Definition

Let $F$ and $G$ be two sets of functional dependencies over relation schema $R$.

- $F$ **covers** $G$ **(denoted** $F \supseteq G$ **or** $G \subseteq F^+$**):** $F$ covers $G$ if **every** functional dependency in $G$ can be inferred/derived from $F$. $$\forall \, (X \rightarrow Y) \in G, \quad Y \subseteq X^+_F$$
- **Equivalence (**$F \equiv G$**):** Two sets $F$ and $G$ are functionally equivalent if and only if: $$F \text{ covers } G \quad \mathbf{AND} \quad G \text{ covers } F$$ (i.e., their closures are identical: $F^+ = G^+$).

```
                       Testing Equivalence: F ≡ G
                                    │
            ┌───────────────────────┴───────────────────────┐
            ▼                                               ▼
       Test 1: F covers G                              Test 2: G covers F
   For every X ──► Y in G:                         For every A ──► B in F:
   Compute X+ using F.                             Compute A+ using G.
   Must have: Y ⊆ X+ (under F)                     Must have: B ⊆ A+ (under G)
            │                                               │
            └───────────────────────┬───────────────────────┘
                                    ▼
                         Both Tests True?
                         • Yes ──► F ≡ G (Equivalent)
                         • No  ──► NOT Equivalent
```

---

Step-by-Step Equivalence Test

**Problem:** Given:

- $F = \{A \rightarrow B, \; B \rightarrow C, \; C \rightarrow A\}$
- $G = \{A \rightarrow BC, \; B \rightarrow AC, \; BC \rightarrow A, \; AB \rightarrow C\}$

Are $F$ and $G$ equivalent?

Part 1: Check if $F$ covers $G$

For each dependency $X \rightarrow Y \in G$, compute $X^+$ using $F$:

1. For $A \rightarrow BC$: $A^+_F = \{A\} \cup \{B\} \cup \{C\} = \{A, B, C\}$. Since $BC \subseteq A^+_F$ $\implies$ **Covered ✓**.
2. For $B \rightarrow AC$: $B^+_F = \{B\} \cup \{C\} \cup \{A\} = \{A, B, C\}$. Since $AC \subseteq B^+_F$ $\implies$ **Covered ✓**.
3. For $BC \rightarrow A$: $\{BC\}^+_F = \{B, C\} \cup \{A\} = \{A, B, C\}$. Since $A \subseteq \{BC\}^+_F$ $\implies$ **Covered ✓**.
4. For $AB \rightarrow C$: $\{AB\}^+_F = \{A, B\} \cup \{C\} = \{A, B, C\}$. Since $C \subseteq \{AB\}^+_F$ $\implies$ **Covered ✓**.

$\implies \mathbf{F}$ **covers** $\mathbf{G}$.

Part 2: Check if $G$ covers $F$

For each dependency in $F$, compute the closure using $G$:

1. For $A \rightarrow B$: $A^+_G$: Using $A \rightarrow BC$, $A^+_G = \{A, B, C\}$. Since $B \in A^+_G$ $\implies$ **Covered ✓**.
2. For $B \rightarrow C$: $B^+_G$: Using $B \rightarrow AC$, $B^+_G = \{B, A, C\}$. Since $C \in B^+_G$ $\implies$ **Covered ✓**.
3. For $C \rightarrow A$: $C^+_G$: Dependencies in $G$ having $C$ on LHS require $BC$; none have $C$ alone. $C^+_G = \{C\}$! Since $A \notin C^+_G$, $G$ **fails** to derive $C \rightarrow A$!

**Conclusion:** $F$ covers $G$, but $G$ does not cover $F$. Therefore, $F$ **and** $G$ **are NOT equivalent**!

---

Canonical Cover / Minimal Cover (Irreducible Equivalent)

Definition & The Three Inviolable Conditions

A **canonical cover** (or **minimal cover** / **irreducible set**), denoted $F_c$, is a streamlined, non-redundant set of functional dependencies equivalent to the original set $F$.

To be minimal, $F_c$ must simultaneously satisfy **three strict conditions**:

```
                       The 3 Inviolable Conditions of Fc
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │ 1. Simple Right-Hand Side:                                                  │
  │    Every FD must have exactly ONE attribute on its RHS:  X ──► A            │
  ├─────────────────────────────────────────────────────────────────────────────┤
  │ 2. Left-Reduced (No Extraneous LHS Attributes):                             │
  │    No attribute on the LHS of any FD can be removed without losing closure. │
  ├─────────────────────────────────────────────────────────────────────────────┤
  │ 3. Non-Redundant:                                                           │
  │    No complete FD can be removed from Fc without altering its total closure.│
  └─────────────────────────────────────────────────────────────────────────────┘
```

---

The Minimal Cover Algorithm

```
  Algorithm: Construction of Canonical / Minimal Cover (Fc)
  ─────────────────────────────────────────────────────────
  Input:   Set of functional dependencies F
  Output:  Canonical cover Fc

  Step 1: Singleton RHS Decomposition (Make Simple)
          For each FD (X ──► Y1 Y2 ... Ym) in F where m > 1:
              Replace with m separate FDs: (X ──► Y1), (X ──► Y2), ..., (X ──► Ym)

  Step 2: Remove Extraneous Attributes from LHS (Left-Reduction)
          For each FD (XY ──► A) where LHS has > 1 attribute:
              To test if Y is extraneous (unnecessary):
                  Compute X+ using the CURRENT set of FDs.
                  If A ∈ X+:
                      Y is EXTRANEOUS!
                      Replace (XY ──► A) with (X ──► A).

  Step 3: Eliminate Redundant Functional Dependencies
          For each FD (X ──► A) in the current set:
              Temporarily remove (X ──► A):  F' = F \ {X ──► A}
              Compute X+ using F'.
              If A ∈ (X+) under F':
                  (X ──► A) was completely REDUNDANT!
                  Permanently discard (X ──► A).
              Else:
                  Retain (X ──► A).
```

---

Worked Examples of Minimal Cover

Example 1: Redundancy Detection

**Problem:** Find the minimal cover for $F = \{A \rightarrow B, \; B \rightarrow C, \; A \rightarrow C\}$.

- **Step 1: Singleton RHS** All FDs already have a single attribute on the RHS.
- **Step 2: Left-Reduction** All LHS attribute sets are single attributes; no left reduction is possible.
- **Step 3: Redundancy Elimination**
    - **Test** $A \rightarrow B$**:** Remove it: $F' = \{B \rightarrow C, \; A \rightarrow C\}$. Compute $A^+_{F'} = \{A, C\}$. $B \notin A^+_{F'}$. **Keep** $A \rightarrow B$.
    - **Test** $B \rightarrow C$**:** Remove it: $F' = \{A \rightarrow B, \; A \rightarrow C\}$. Compute $B^+_{F'} = \{B\}$. $C \notin B^+_{F'}$. **Keep** $B \rightarrow C$.
    - **Test** $A \rightarrow C$**:** Remove it: $F' = \{A \rightarrow B, \; B \rightarrow C\}$. Compute $A^+_{F'}$: $A \rightarrow B \implies B \rightarrow C \implies A^+_{F'} = \{A, B, C\}$. Since $C \in A^+_{F'}$, $A \rightarrow C$ is **redundant** and discarded!
- **Canonical Cover:** $\mathbf{F_c = \{A \rightarrow B, \; B \rightarrow C\}}$.

---

Example 2: Cyclic Equivalence & Multiple Minimal Covers

**Problem:** Given $F = \{X \rightarrow Y, \; Y \rightarrow X, \; Y \rightarrow Z, \; Z \rightarrow Y, \; X \rightarrow Z, \; Z \rightarrow X\}$.

- Notice that $X, Y, Z$ form a cycle of mutual dependencies: $X \equiv Y \equiv Z$.
- There are multiple valid minimal covers depending on the cycle chosen:
    - $F_{c1} = \{Y \rightarrow Z, \; Z \rightarrow Y, \; X \rightarrow Z, \; Z \rightarrow X\}$
    - $F_{c2} = \{X \rightarrow Y, \; Y \rightarrow X, \; X \rightarrow Z, \; Z \rightarrow X\}$
    - $F_{c3} = \{X \rightarrow Y, \; Y \rightarrow X, \; Y \rightarrow Z, \; Z \rightarrow Y\}$
- **Key Insight:** Minimal covers are **not necessarily unique**. A dependency set may yield several valid minimal covers.

---

Example 3: Comprehensive Multi-Attribute Reduction

**Problem:** Find the canonical cover for: $$F = \{X \rightarrow Z, \; XY \rightarrow WP, \; XY \rightarrow ZWQ, \; XZ \rightarrow R\}$$

- **Step 1: Decompose RHS into Single Attributes** $$F_1 = \{X \rightarrow Z, \; XY \rightarrow W, \; XY \rightarrow P, \; XY \rightarrow Z, \; XY \rightarrow Q, \; XZ \rightarrow R\}$$ _(Notice duplicate_ $XY \rightarrow W$ _is eliminated naturally)_2829.
- **Step 2: Eliminate Redundant FDs**
    - Check $XY \rightarrow Z$: Can $XY$ derive $Z$ without this rule? Yes, because $X \rightarrow Z$ is present! $\{XY\}^+ = \{X, Y, Z\} \implies XY \rightarrow Z$ is redundant.
    - The set becomes: $$F_2 = \{X \rightarrow Z, \; XY \rightarrow W, \; XY \rightarrow P, \; XY \rightarrow Q, \; XZ \rightarrow R\}$$
- **Step 3: Left-Reduction (Remove Extraneous Attributes from LHS)**
    - **Test** $XY \rightarrow P$**:**
        - Check if $Y$ is extraneous: compute $X^+$ under $F_2$: $X^+ = \{X, Z, R\}$. $P \notin X^+$. Thus, $Y$ is required.
        - Check if $X$ is extraneous: compute $Y^+$: $Y^+ = \{Y\}$. $P \notin Y^+$. Thus, $X$ is required.
        - $XY \rightarrow P$ remains unchanged. (Similarly for $XY \rightarrow W$ and $XY \rightarrow Q$).
    - **Test** $XZ \rightarrow R$**:**
        - Can we reduce $XZ$ to $X$ (is $Z$ extraneous)? Compute $X^+$ without assuming $Z$: From $X \rightarrow Z$, we get $Z \in X^+$! Then $XZ \rightarrow R$ fires, giving $X^+ = \{X, Z, R\}$! Since $X$ derives $R$ on its own via $Z$, $Z$ **is extraneous in** $XZ \rightarrow R$!
        - Replace $XZ \rightarrow R$ with $\mathbf{X \rightarrow R}$.
- **Canonical Cover:** $$\mathbf{F_c = \{X \rightarrow Z, \; X \rightarrow R, \; XY \rightarrow P, \; XY \rightarrow W, \; XY \rightarrow Q\}}$$ _(Equivalently recombined: $X \rightarrow ZR, \; XY \rightarrow PWQ$)_

---

Example 4: GATE 2017 Exam Problem

**Problem:** The following dependencies hold for $R(V, W, X, Y, Z)$: $$F = [V \rightarrow W, \; VW \rightarrow X, \; Y \rightarrow VX, \; Y \rightarrow Z]$$ Which of the following is the irreducible equivalent (canonical cover)?

- **Step 1: Decompose RHS** $$F_1 = \{V \rightarrow W, \; VW \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow X, \; Y \rightarrow Z\}$$
- **Step 2: Left-Reduction on** $VW \rightarrow X$
    - Test if $W$ is extraneous: Compute $V^+$ using $V \rightarrow W$: $V^+ = \{V, W\}$. Now $VW \rightarrow X$ fires, so $V^+ = \{V, W, X\}$. Since $V$ derives $X$ alone, $W$ **is extraneous**! Replace $VW \rightarrow X$ with $\mathbf{V \rightarrow X}$.
- **Step 3: Redundancy Check on** $Y \rightarrow X$
    - Dependency set is now: $\{V \rightarrow W, \; V \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow X, \; Y \rightarrow Z\}$.
    - Temporarily remove $Y \rightarrow X$: Compute $Y^+$: $Y \rightarrow V \implies V \in Y^+$. From $V \rightarrow X \implies X \in Y^+$. Thus $Y^+ = \{Y, V, W, X\}$. Since $X \in Y^+$ without $Y \rightarrow X$, $Y \rightarrow X$ **is redundant** and eliminated!
- **Final Canonical Cover:** $$\mathbf{F_c = \{V \rightarrow W, \; V \rightarrow X, \; Y \rightarrow V, \; Y \rightarrow Z\}}$$

---

Example 5: Comprehensive Homework Challenge Problem

**Problem:** Find the minimal cover for: $$F = \{BCD \rightarrow A, \; BC \rightarrow E, \; A \rightarrow F, \; F \rightarrow G, \; C \rightarrow D, \; A \rightarrow G\}$$

- **Step 1: Check Singleton RHS** All right-hand sides are single attributes.
- **Step 2: Eliminate Redundant FDs**
    - Check $A \rightarrow G$: From $A \rightarrow F$ and $F \rightarrow G$, by transitivity $A \rightarrow G$ is derived. $A^+_{\{F \setminus \{A \rightarrow G\}\}} = \{A, F, G\}$. $\implies \mathbf{A \rightarrow G}$ **is redundant and removed**.
- **Step 3: Left-Reduction on** $BCD \rightarrow A$
    - Can $D$ be removed from $BCD$? Compute $\{BC\}^+$ under the current set:
        - $\{BC\}^+ = \{B, C\}$.
        - Using $C \rightarrow D \implies \{BC\}^+ = \{B, C, D\}$.
        - Since $D \in \{BC\}^+$, the attribute $D$ is already supplied by $C$!
        - Therefore, $D$ **is extraneous**!
        - Replace $BCD \rightarrow A$ with $\mathbf{BC \rightarrow A}$.
- **Canonical Cover Result:** $$\mathbf{F_c = \{BC \rightarrow A, \; BC \rightarrow E, \; C \rightarrow D, \; A \rightarrow F, \; F \rightarrow G\}}$$

---

Comparison Matrices & Exam Reference

Trivial vs. Non-Trivial Dependencies

|Feature|Trivial FD|Non-Trivial FD|Completely Non-Trivial FD|
|---|---|---|---|
|**Mathematical Condition**|$Y \subseteq X$|$Y \not\subseteq X$|$X \cap Y = \emptyset$|
|**Semantic Information**|None (always true by definition)|Expresses a true business constraint|Pure cross-attribute mapping|
|**Relation Instance Dependence**|Satisfied in **every** possible relation|Holds only if the specific data satisfies it|Holds only if the specific data satisfies it|
|**Canonical Cover Presence**|**Never allowed** in a minimal cover|Fundamental building block of $F_c$|Primary target representation|

---

Redundant FD vs. Extraneous Attribute

|Dimension|Redundant Functional Dependency|Extraneous Attribute|
|---|---|---|
|**Where it occurs**|An entire rule inside $F$|A specific attribute inside the LHS of an FD|
|**Condition for removal**|$X^+_{(F \setminus \{X \rightarrow A\})} \supseteq A$|$(X \setminus \{B\})^+_F \supseteq A$ for $X \rightarrow A$|
|**Effect of removal**|The entire dependency is deleted|The attribute is pruned from the LHS (FD remains, simplified)|
|**Risk of omission**|Bloats query verification overhead|May falsely prevent 2NF/3NF/BCNF normalization testing|

---

Important Formulas & Shortcuts Summary

1. **Closure Test for Candidate Key:** $$K \text{ is a Candidate Key} \iff K^+ = R \quad \text{and} \quad \forall A \in K, \; (K \setminus \{A\})^+ \neq R$$
2. **Left-Only & Absent Attribute Principle:** $$\text{Essential Core} = (R \setminus \text{RHS}(F)) \subseteq \mathbf{CK}_{\text{every}}$$ _(Always compute the closure of this core first; if it equals_ $R$_, it is the unique candidate key!)_19
3. **Equivalence Criterion:** $$F \equiv G \iff (\forall X \rightarrow Y \in G, \; Y \subseteq X^+_F) \;\land\; (\forall A \rightarrow B \in F, \; B \subseteq A^+_G)$$
4. **LHS Reduction Rule:** For $XY \rightarrow A$, if $A \in X^+$, then $Y$ is extraneous $\implies X \rightarrow A$.
