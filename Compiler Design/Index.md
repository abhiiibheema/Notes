### **Phase 1: Syntax Analysis & Parsing**

- **1. Foundations & Grammar Processing**
    - Role of the parser and types of parsing (Top-Down vs. Bottom-Up)
    - Grammar derivations, parse trees, and handling ambiguity
    - Elimination of Left Recursion (direct and indirect)
    - Left Factoring techniques
- **2. Top-Down Parsing**
    - Computation of **FIRST** and **FOLLOW** sets
    - Non-recursive predictive parsing
    - Construction of **LL(1)** parsing tables
    - Detecting and resolving LL(1) conflicts
- **3. Bottom-Up Parsing (LR Parsers)**
    - Shift-reduce mechanics and handles
    - **LR(0)** items and Canonical collection construction
    - **SLR(1)** parsing table construction & limitations
    - **CLR(1)** parsing and LR(1) items
    - **LALR(1)** parser construction (merging states with identical cores)
    - Analyzing and resolving **Shift/Reduce (S/R)** and **Reduce/Reduce (R/R)** conflicts
    - Operator precedence parsing
- **4. Parsing Problem Solving**
    - Tracing strings through parsing tables
    - Checking grammar equivalence across LL and LR classes

---

### **Phase 2: Semantic Analysis & Syntax-Directed Translation (SDT)**

- **1. Syntax-Directed Definitions (SDDs)**
    - Synthesized vs. Inherited attributes
    - Annotated (decorated) parse trees and evaluation orders
    - Dependency graphs and topological sorting for evaluation
- **2. Classification & Evaluation Schemes**
    - **S-attributed definitions** and purely bottom-up evaluation
    - **L-attributed definitions** and depth-first evaluation
    - Syntax-Directed Translation Schemes (SDTs) with embedded semantic actions
    - Implementation of SDTs during Top-Down and Bottom-Up parsing

---

### **Phase 3: Intermediate Code Generation (ICG)**

- **1. Intermediate Representations**
    - Postfix notation and Abstract Syntax Trees (ASTs)
    - Three-Address Code (TAC) representations
    - Quadruples, Triples, and Indirect Triples
    - Translation of expressions, Boolean operations, and control-flow statements

---

### **Phase 4: Code Optimization & Basic Blocks**

- **1. Program Flow Analysis**
    - Partitioning Three-Address Code into **Basic Blocks**
    - Identification of leader statements
    - Construction of **Control Flow Graphs (CFGs)**
- **2. Optimization Techniques**
    - Local optimization within basic blocks (DAG representation)
    - Common subexpression elimination and dead-code elimination
    - Loop optimizations (code motion/frequency reduction, loop unrolling, induction variable elimination)
    - Data-flow analysis and variable liveness