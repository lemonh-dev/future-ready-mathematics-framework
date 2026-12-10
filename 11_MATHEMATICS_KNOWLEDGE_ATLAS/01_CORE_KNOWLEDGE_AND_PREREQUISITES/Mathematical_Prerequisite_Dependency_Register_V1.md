# Mathematical Prerequisite Dependency Register — V1
## Structured register of knowledge relationships in the Mathematics Knowledge Atlas

**Document ID:** MKA-03  
**Status:** Project-designed register — V1  
**Parent documents:**
- [Mathematics Knowledge Atlas V1](../Mathematics_Knowledge_Atlas_V1.md)
- [Mathematical Core Knowledge & Prerequisite Map V1](Mathematical_Core_Knowledge_and_Prerequisite_Map_V1.md)

**Audience:** Mathematics educators, subject reviewers, pathway designers, knowledge-base maintainers and lifelong learners.  
**Authority:** This register operationalises relationships already described in the project’s Core Knowledge & Prerequisite Map V1. It is not an official Cambridge document, universal prerequisite specification, admissions rule or fully validated academic dependency graph.

---

## 1. Purpose

The Core Knowledge & Prerequisite Map explains the major knowledge blocks and common routes to advanced mathematics. This register turns the relationships in that map into **traceable, reviewable records** that can later support:

- a visual or interactive dependency graph;
- pathway planning from different starting points;
- prerequisite-gap diagnosis;
- curriculum and resource mapping;
- specialist pathway development;
- versioned review of mathematical dependencies.

The register is deliberately limited to relationships stated or clearly represented in the parent V1 map. It does not claim to contain every dependency in mathematics.

## 2. Register design

### 2.1 Relationship codes

| Code | Type | Register meaning |
|---|---|---|
| **E** | Essential prerequisite | Needed for the destination at the stated scope/depth in this project map. |
| **C** | Commonly expected | Common preparation in many standard routes; alternatives may exist. |
| **H** | Helpful | Supports understanding or application but is not a gate. |
| **P** | Parallel / alternative | A parallel or alternative learning relationship, not a prerequisite dependency. |

**Important distinction:** E, C and H are directed prerequisite/support edges. P is recorded separately as a parallel/alternative relationship and must not be rendered as a blocking dependency in a graph or readiness algorithm.

### 2.2 Intended depth labels

| Label | Meaning |
|---|---|
| **Introductory** | Initial conceptual or procedural treatment. |
| **Core** | Independent study of the central ideas and standard methods. |
| **Proof-oriented** | Definitions, general arguments and proof-based treatment. |
| **Advanced** | Specialist university-level or advanced theoretical treatment. |
| **Applied / computational** | Treatment emphasising modelling, numerical methods, algorithms or implementation. |

Depth labels describe the context of a relationship, not a qualification level or age band.

### 2.3 Status labels

| Status | Meaning |
|---|---|
| **Proposed** | Captured from the parent V1 map; not independently reviewed. |
| **Reviewed** | Checked by an identified reviewer for the stated context. |
| **Validated-context** | Supported for a named course, programme, textbook route or defined learning context. |
| **Retired** | Superseded or no longer recommended; retained for change history. |

All relationships in this V1 register begin as **Proposed**. A relationship must not be called validated without a named context, evidence and review record.

### 2.4 Record schema

Each relationship record contains:

| Field | Purpose |
|---|---|
| Dependency ID | Stable unique identifier for the relationship. |
| Source ID | Knowledge block that supports the destination. |
| Destination ID | Knowledge block or gateway being studied. |
| Type | E, C, H or P. |
| Intended depth | Context in which the relationship applies. |
| Rationale | Why the relationship is recorded. |
| Basis | Exact parent-map section/table from which it was captured. |
| Status | Proposed / Reviewed / Validated-context / Retired. |
| Review note | Open issue, limitation or required evidence. |

**ID convention:** `D-CORE-###` for core relationships, `D-GW-###` for gateway relationships and `P-###` for parallel/alternative relationships. IDs are project identifiers, not syllabus codes.

---

## 3. Node registry

The node names and scope below follow the parent Core Knowledge & Prerequisite Map V1. They are not new curriculum statements.

### 3.1 Core knowledge nodes

| Node ID | Canonical name | Scope summary |
|---|---|---|
| K0 | Mathematical Language, Representation & Reasoning | Quantities, units, representations, definitions, logical language, explanation and checking. |
| K1 | Number Systems & Arithmetic | Number, operations, fractions, ratio, powers, roots, approximation and real-number ideas. |
| K2 | Algebraic Fluency | Expressions, equations, inequalities, rearrangement, factorisation and polynomial fluency. |
| K3 | Geometry, Measurement & Spatial Reasoning | Geometric properties, measurement, transformations, coordinate geometry and geometric argument. |
| K4 | Functions, Graphs & Relationships | Function language, families, graphs, transformations, composition, inverse and modelling. |
| K5 | Trigonometry & Periodic Relationships | Angle measure, trigonometric functions, identities, equations and periodic behaviour. |
| K6 | Vectors & Introductory Matrices | Vectors, scalar product, matrices, linear systems and introductory transformations. |
| K7 | Sequences, Recursion & Discrete Structures | Sequences, recurrence, counting, sets, relations, graphs, networks and algorithms. |
| K8 | Data, Statistics & Elementary Probability | Data, summary, sampling, variation, elementary probability, conditional probability and interpretation. |
| K9 | Introductory Calculus | Limits, continuity, differentiation, integration and applications. |
| K10 | Mathematical Proof & Abstraction | Definitions, quantified statements, proof methods, sets, relations and structured argument. |
| K11 | Programming & Computational Thinking | Algorithms, programming constructs, data representation, debugging, numerical experiments and simulation. |

### 3.2 Advanced gateway nodes

| Node ID | Gateway | Scope summary |
|---|---|---|
| G1 | Linear Algebra | Vector spaces, linear maps, bases, dimension, eigenvalues and inner products. |
| G2 | Discrete Mathematics & Combinatorics | Counting, graph theory, recurrence and combinatorial structures. |
| G3 | Elementary & Algebraic Number Theory | Divisibility, congruences, Diophantine equations and arithmetic structures. |
| G4 | Real Analysis | Rigorous limits, continuity, sequences, series, differentiation, integration and convergence. |
| G5 | Abstract Algebra | Groups, rings, fields, homomorphisms and structural reasoning. |
| G6 | Multivariable Calculus & Differential Equations | Partial derivatives, multiple integrals, vector calculus, ODEs and introductory PDEs. |
| G7 | Probability Theory & Mathematical Statistics | Random variables, distributions, expectation, limit theorems, inference and statistical models. |
| G8 | Topology | Topological spaces, continuity, compactness and connectedness. |
| G9 | Numerical & Computational Mathematics | Numerical error, stability, convergence, approximation and computational solution methods. |
| G10 | Optimisation, Operations Research & Control | Objective functions, constraints, optimisation and control systems. |
| G11 | Complex Analysis & Advanced Analysis | Complex differentiability, contour integration and analytic functions. |
| G12 | Differential Geometry & Geometric Analysis | Manifolds, tangent spaces, differential forms, curvature and geometric structures. |
| G13 | Logic, Set Theory & Foundations | Formal languages, proof systems, models, computability and axiomatic foundations. |
| G14 | Information Theory, Coding & Cryptography | Entropy, coding, error correction, information transmission and mathematical security. |

---

## 4. Core dependency register

The following records capture the core relationships in Section 5 and the core route table of the parent map. Where a parent-map row groups more than one source, each source is recorded as an individual edge for traceability.

| Dependency ID | Source | Destination | Type | Intended depth | Rationale | Basis | Status |
|---|---|---|---|---|---|---|---|
| D-CORE-001 | K1 | K2 | E | Core | Number operations, fractions, ratio and numerical fluency support algebraic manipulation. | Core Map §5 | Proposed |
| D-CORE-002 | K0 | K2 | C | Core | Mathematical language and representation are commonly expected for independent algebra study. | Core Map §5 | Proposed |
| D-CORE-003 | K2 | K4 | E | Core | Expressions, equations and symbolic manipulation support function notation and graph relationships. | Core Map §5 | Proposed |
| D-CORE-004 | K1 | K4 | C | Core | Numerical fluency supports interpreting function values, scales and quantitative relationships. | Core Map §5 | Proposed |
| D-CORE-005 | K0 | K4 | C | Core | Graphs, symbols and mathematical language are commonly expected. | Core Map §5 | Proposed |
| D-CORE-006 | K2 | K5 | E | Core | Algebraic manipulation supports trigonometric identities and equations. | Core Map §5 | Proposed |
| D-CORE-007 | K3 | K5 | E | Core | Geometric angle and spatial ideas support trigonometric meaning and applications. | Core Map §5 | Proposed |
| D-CORE-008 | K4 | K5 | C | Core | Function and graph fluency commonly supports trigonometric functions and periodic graphs. | Core Map §5 | Proposed |
| D-CORE-009 | K0 | K7 | E | Introductory | Sets, relations, representations and mathematical language support discrete structures. | Core Map §5 | Proposed |
| D-CORE-010 | K1 | K7 | E | Introductory | Integer arithmetic and numerical patterns support elementary sequences and counting. | Core Map §5 | Proposed |
| D-CORE-011 | K2 | K7 | C | Core | Algebraic notation and manipulation commonly support recurrence and sequence work. | Core Map §5 | Proposed |
| D-CORE-012 | K1 | K8 | E | Introductory | Numerical fluency supports data summaries, ratios and elementary probability calculations. | Core Map §5 | Proposed |
| D-CORE-013 | K0 | K8 | E | Introductory | Representation, interpretation and mathematical language are needed to communicate data and uncertainty. | Core Map §5 | Proposed |
| D-CORE-014 | K7 | K8 | C | Introductory | Counting structures are commonly used in counting-based probability; not all introductory statistics requires this route. | Core Map §5 | Proposed |
| D-CORE-015 | K2 | K6 | E | Core | Algebraic manipulation and solving systems support introductory matrix and vector methods. | Core Map §5 | Proposed |
| D-CORE-016 | K3 | K6 | C | Core | Geometric and spatial reasoning commonly supports vector interpretation and applications. | Core Map §5 | Proposed |
| D-CORE-017 | K4 | K6 | C | Core | Coordinate and function relationships commonly support vector and matrix applications. | Core Map §5 | Proposed |
| D-CORE-018 | K2 | K9 | E | Core | Algebraic fluency is needed for standard differentiation and integration techniques. | Core Map §5 | Proposed |
| D-CORE-019 | K4 | K9 | E | Core | Functions and graphs provide the objects studied by introductory calculus. | Core Map §5 | Proposed |
| D-CORE-020 | K5 | K9 | C | Core | Trigonometry is commonly expected for calculus involving trigonometric functions, but not for every introductory calculus route. | Core Map §5 | Proposed |
| D-CORE-021 | K1 | K9 | C | Core | Numerical and algebraic fluency supports calculation and interpretation in calculus. | Core Map §5 | Proposed |
| D-CORE-022 | K0 | K10 | E | Proof-oriented | Precise language, definitions and logical statements are foundational to proof and abstraction. | Core Map §5 | Proposed |
| D-CORE-023 | K7 | K10 | C | Proof-oriented | Discrete structures, induction and examples commonly provide a route into proof. | Core Map §5 | Proposed |
| D-CORE-024 | K0 | K11 | E | Introductory | Representing procedures and interpreting instructions support computational thinking. | Core Map §5 | Proposed |
| D-CORE-025 | K1 | K11 | C | Introductory | Basic numerical fluency is commonly expected for mathematical computation and experimentation. | Core Map §5 | Proposed |

### 4.1 Core helpful relationships

These are supportive links, not readiness gates.

| Dependency ID | Source | Destination | Type | Intended depth | Rationale | Basis | Status |
|---|---|---|---|---|---|---|---|
| D-CORE-026 | K3 | K2 | H | Core | Geometric representation can enrich algebraic reasoning, but is not required for algebraic fluency. | Core Map §5 | Proposed |
| D-CORE-027 | K3 | K4 | H | Core | Coordinate geometry provides a useful representation of functions and graphs. | Core Map §5 | Proposed |
| D-CORE-028 | K6 | K5 | H | Core | Vector methods can support some trigonometric and geometric treatments. | Core Map §5 | Proposed |
| D-CORE-029 | K11 | K7 | H | Applied / computational | Programming supports experimentation with sequences, recursion and discrete structures. | Core Map §5 | Proposed |
| D-CORE-030 | K11 | K8 | H | Applied / computational | Computation supports data handling, simulation and statistical exploration. | Core Map §5 | Proposed |
| D-CORE-031 | K11 | K6 | H | Applied / computational | Computation can support matrix operations and vector experimentation. | Core Map §5 | Proposed |
| D-CORE-032 | K6 | K9 | H | Applied | Vectors and matrices support some applied and multivariable calculus contexts. | Core Map §5 | Proposed |
| D-CORE-033 | K2 | K11 | H | Applied / computational | Algebraic fluency helps express mathematical procedures and computational models. | Core Map §5 | Proposed |
| D-CORE-034 | K7 | K11 | H | Applied / computational | Discrete structures and algorithms provide useful mathematical contexts for programming. | Core Map §5 | Proposed |

---

## 5. Advanced gateway dependency register

These records reproduce the E/C/H/P relationships in the gateway descriptions of the parent map. “Relevant parts” means only the portions named in the rationale; it must not be interpreted as requiring every topic in a source block.

| Dependency ID | Source | Destination | Type | Intended depth | Rationale | Basis | Status |
|---|---|---|---|---|---|---|---|
| D-GW-001 | K2 | G1 | E | Core | Algebraic fluency supports matrix operations and linear algebraic notation. | Core Map §6, G1 | Proposed |
| D-GW-002 | K6 | G1 | E | Core | Introductory vectors, matrices and linear systems are the direct entry preparation. | Core Map §6, G1 | Proposed |
| D-GW-003 | K10 | G1 | C | Proof-oriented | Proof maturity is commonly expected in theoretical linear algebra. | Core Map §6, G1 | Proposed |
| D-GW-004 | K9 | G1 | H | Applied | Calculus supports applications involving differential equations, optimisation and continuous models. | Core Map §6, G1 | Proposed |
| D-GW-005 | K0 | G2 | E | Core | Mathematical language and discrete representation support combinatorial structures. | Core Map §6, G2 | Proposed |
| D-GW-006 | K1 | G2 | E | Core | Integer arithmetic and counting are foundational to combinatorics. | Core Map §6, G2 | Proposed |
| D-GW-007 | K10 | G2 | C | Proof-oriented | Rigorous combinatorics commonly relies on structured proof. | Core Map §6, G2 | Proposed |
| D-GW-008 | K7 | G2 | C | Core | Sequences, recursion and introductory discrete structures commonly prepare learners for the field. | Core Map §6, G2 | Proposed |
| D-GW-009 | K11 | G2 | H | Applied / computational | Algorithms and computation support experimental and algorithmic approaches. | Core Map §6, G2 | Proposed |
| D-GW-010 | K1 | G3 | E | Core | Divisibility, primes and integer arithmetic are the starting content of number theory. | Core Map §6, G3 | Proposed |
| D-GW-011 | K10 | G3 | E | Proof-oriented | The intended proof-based treatment requires mathematical argument and proof. | Core Map §6, G3 | Proposed |
| D-GW-012 | K2 | G3 | C | Core | Algebraic manipulation commonly supports Diophantine equations and congruence work. | Core Map §6, G3 | Proposed |
| D-GW-013 | K7 | G3 | H | Core | Discrete patterns and recurrence provide useful supporting examples. | Core Map §6, G3 | Proposed |
| D-GW-014 | K11 | G3 | H | Applied / computational | Computation supports experimentation in computational number theory. | Core Map §6, G3 | Proposed |
| D-GW-015 | K9 | G4 | E | Proof-oriented | Real analysis gives rigorous foundations for calculus concepts. | Core Map §6, G4 | Proposed |
| D-GW-016 | K10 | G4 | E | Proof-oriented | Rigorous analysis depends on definitions, quantifiers and proof. | Core Map §6, G4 | Proposed |
| D-GW-017 | K4 | G4 | C | Core | Strong function knowledge is commonly expected for analysis. | Core Map §6, G4 | Proposed |
| D-GW-018 | K7 | G4 | C | Core | Sequences and series are central in many standard routes into analysis. | Core Map §6, G4 | Proposed |
| D-GW-019 | K6 | G4 | H | Applied | Linear methods support multivariable and applied directions. | Core Map §6, G4 | Proposed |
| D-GW-020 | K10 | G5 | E | Proof-oriented | Abstract algebra is built around definitions, structures and proof. | Core Map §6, G5 | Proposed |
| D-GW-021 | K1 | G5 | E | Core | Number systems and operations provide foundational examples of algebraic structures. | Core Map §6, G5 | Proposed |
| D-GW-022 | K2 | G5 | E | Core | Algebraic manipulation and symbolic fluency support structural algebra. | Core Map §6, G5 | Proposed |
| D-GW-023 | G1 | G5 | C | Advanced | Linear algebra is common preparation for representation and matrix-group directions, not every abstract algebra course. | Core Map §6, G5 | Proposed |
| D-GW-024 | G3 | G5 | H | Advanced | Number theory supplies modular and arithmetic examples that enrich abstract algebra. | Core Map §6, G5 | Proposed |
| D-GW-025 | K9 | G6 | E | Core | Introductory calculus is the foundation for multivariable calculus and differential equations. | Core Map §6, G6 | Proposed |
| D-GW-026 | K4 | G6 | C | Core | Function fluency is commonly expected for calculus-based modelling. | Core Map §6, G6 | Proposed |
| D-GW-027 | K5 | G6 | C | Core | Trigonometry is commonly used in multivariable calculus and differential-equation models. | Core Map §6, G6 | Proposed |
| D-GW-028 | G1 | G6 | C | Core | Linear methods are commonly used for systems and linear differential equations. | Core Map §6, G6 | Proposed |
| D-GW-029 | K6 | G6 | H | Applied | Vector methods support geometric formulations and vector calculus. | Core Map §6, G6 | Proposed |
| D-GW-030 | K11 | G6 | H | Applied / computational | Programming supports numerical solution and simulation. | Core Map §6, G6 | Proposed |
| D-GW-031 | K8 | G7 | E | Core | Elementary probability and statistics provide the initial concepts for advanced probability and statistics. | Core Map §6, G7 | Proposed |
| D-GW-032 | K1 | G7 | E | Core | Algebraic and numerical fluency supports probability calculations and statistical methods. | Core Map §6, G7 | Proposed |
| D-GW-033 | K10 | G7 | C | Proof-oriented | Rigorous probability commonly requires proof maturity. | Core Map §6, G7 | Proposed |
| D-GW-034 | K9 | G7 | C | Advanced | Calculus is common preparation for many advanced probability and statistical treatments. | Core Map §6, G7 | Proposed |
| D-GW-035 | G1 | G7 | C | Advanced | Linear algebra is commonly expected in multivariate statistics and statistical modelling. | Core Map §6, G7 | Proposed |
| D-GW-036 | K7 | G7 | H | Core | Combinatorics supports discrete probability methods. | Core Map §6, G7 | Proposed |
| D-GW-037 | K11 | G7 | H | Applied / computational | Simulation and data workflows support statistical exploration. | Core Map §6, G7 | Proposed |
| D-GW-038 | K0 | G8 | E | Proof-oriented | Precise sets, functions and mathematical language support topology. | Core Map §6, G8 | Proposed |
| D-GW-039 | K10 | G8 | E | Proof-oriented | Topology is definition- and proof-intensive. | Core Map §6, G8 | Proposed |
| D-GW-040 | G4 | G8 | C | Advanced | Analysis and metric-space familiarity commonly support analysis-oriented topology routes. | Core Map §6, G8 | Proposed |
| D-GW-041 | G1 | G8 | H | Advanced | Linear algebra supports geometric and algebraic-topological connections. | Core Map §6, G8 | Proposed |
| D-GW-042 | G5 | G8 | H | Advanced | Algebraic structures support algebraic topology and symmetry connections. | Core Map §6, G8 | Proposed |
| D-GW-043 | K2 | G9 | E | Applied / computational | Algebraic manipulation is needed to formulate and implement numerical methods. | Core Map §6, G9 | Proposed |
| D-GW-044 | K11 | G9 | E | Applied / computational | A programming-based route requires computational implementation skills. | Core Map §6, G9 | Proposed |
| D-GW-045 | K9 | G9 | C | Applied / computational | Calculus is common preparation for numerical methods for continuous problems. | Core Map §6, G9 | Proposed |
| D-GW-046 | G1 | G9 | C | Applied / computational | Linear algebra is central to numerical linear algebra and many computational methods. | Core Map §6, G9 | Proposed |
| D-GW-047 | K10 | G9 | H | Proof-oriented | Proof helps understand convergence, correctness and numerical guarantees. | Core Map §6, G9 | Proposed |
| D-GW-048 | G4 | G9 | H | Advanced | Real analysis supports rigorous numerical analysis. | Core Map §6, G9 | Proposed |
| D-GW-049 | K2 | G10 | E | Core | Algebra supports formulation of objective functions and constraints. | Core Map §6, G10 | Proposed |
| D-GW-050 | K4 | G10 | E | Core | Functions and relationships support mathematical formulation of optimisation problems. | Core Map §6, G10 | Proposed |
| D-GW-051 | G1 | G10 | E | Core | Linear algebra is foundational to standard linear optimisation and many control models. | Core Map §6, G10 | Proposed |
| D-GW-052 | K9 | G10 | C | Core | Calculus is common preparation for continuous optimisation. | Core Map §6, G10 | Proposed |
| D-GW-053 | G2 | G10 | C | Advanced | Discrete mathematics and combinatorics support discrete and combinatorial optimisation. | Core Map §6, G10 | Proposed |
| D-GW-054 | K8 | G10 | H | Applied | Probability and statistics support optimisation under uncertainty. | Core Map §6, G10 | Proposed |
| D-GW-055 | K11 | G10 | H | Applied / computational | Computation supports solving and testing optimisation models. | Core Map §6, G10 | Proposed |
| D-GW-056 | G4 | G11 | E | Advanced | Rigorous real analysis supports the theory of complex differentiability and integration. | Core Map §6, G11 | Proposed |
| D-GW-057 | K2 | G11 | E | Core | Algebraic and function fluency supports complex function manipulation. | Core Map §6, G11 | Proposed |
| D-GW-058 | K4 | G11 | E | Core | Function concepts and transformations support complex function study. | Core Map §6, G11 | Proposed |
| D-GW-059 | K9 | G11 | C | Core | Calculus and limits are common preparation for complex analysis. | Core Map §6, G11 | Proposed |
| D-GW-060 | K7 | G11 | C | Core | Sequences and series are common preparation for analytic function theory. | Core Map §6, G11 | Proposed |
| D-GW-061 | G5 | G11 | H | Advanced | Algebraic structures enrich some complex-analytic connections. | Core Map §6, G11 | Proposed |
| D-GW-062 | G6 | G11 | H | Advanced | Differential-equation applications connect with complex analysis. | Core Map §6, G11 | Proposed |
| D-GW-063 | G1 | G12 | E | Advanced | Linear algebra supplies vector spaces and linear maps used in tangent spaces and differential geometry. | Core Map §6, G12 | Proposed |
| D-GW-064 | G6 | G12 | E | Advanced | Multivariable calculus supplies differential methods used on smooth spaces. | Core Map §6, G12 | Proposed |
| D-GW-065 | G8 | G12 | C | Advanced | Topology commonly supports the study of manifolds and global geometric structure. | Core Map §6, G12 | Proposed |
| D-GW-066 | G4 | G12 | C | Advanced | Analysis supports rigorous differential and geometric methods. | Core Map §6, G12 | Proposed |
| D-GW-067 | G5 | G12 | H | Advanced | Algebra supports symmetry and group-action approaches. | Core Map §6, G12 | Proposed |
| D-GW-068 | K0 | G13 | E | Proof-oriented | Logical language and precise statements are foundational to formal logic. | Core Map §6, G13 | Proposed |
| D-GW-069 | K10 | G13 | E | Proof-oriented | Proof systems and foundations require explicit proof and abstraction. | Core Map §6, G13 | Proposed |
| D-GW-070 | G2 | G13 | C | Advanced | Discrete structures commonly provide examples and preparation for logic and computability. | Core Map §6, G13 | Proposed |
| D-GW-071 | K11 | G13 | H | Applied / computational | Programming supports computability, algorithms and formal verification examples. | Core Map §6, G13 | Proposed |
| D-GW-072 | K1 | G14 | E | Core | Quantitative and number fluency supports elementary information and coding calculations. | Core Map §6, G14 | Proposed |
| D-GW-073 | K2 | G14 | E | Core | Algebraic fluency supports coding and mathematical security methods. | Core Map §6, G14 | Proposed |
| D-GW-074 | G2 | G14 | C | Advanced | Discrete mathematics is common preparation for coding and cryptography. | Core Map §6, G14 | Proposed |
| D-GW-075 | G3 | G14 | C | Advanced | Number theory is commonly used in many cryptographic routes, but not all information theory or coding theory. | Core Map §6, G14 | Proposed |
| D-GW-076 | K8 | G14 | C | Advanced | Probability is commonly used in information-theoretic treatments. | Core Map §6, G14 | Proposed |
| D-GW-077 | G1 | G14 | H | Advanced | Linear algebra supports algebraic coding and quantum information directions. | Core Map §6, G14 | Proposed |
| D-GW-078 | K11 | G14 | H | Applied / computational | Programming supports implementation, testing and cryptographic computation. | Core Map §6, G14 | Proposed |
| D-GW-079 | G5 | G14 | H | Advanced | Abstract algebra supports algebraic coding and cryptographic structures. | Core Map §6, G14 | Proposed |

**Register note:** G1→G5, G3→G5, G4→G8, G1/G5→G8 and other gateway-to-gateway records are retained as common or helpful routes only where the parent map explicitly names them. They do not imply a single mandatory sequence.

---

## 6. Parallel and alternative relationship register

P relationships are not prerequisites. Keep them in a separate graph layer or render them with a visually distinct, non-blocking edge.

| Relationship ID | Source | Destination | Type | Intended depth | Parallel / alternative rationale | Basis | Status |
|---|---|---|---|---|---|---|---|
| P-001 | K11 | K7 | P | Introductory / applied | Programming can be developed alongside discrete structures; it is not required for the conceptual study of sequences or combinatorics. | Core Map §5 | Proposed |
| P-002 | K10 | K2–K9 | P | Introductory to core | Proof and abstraction can be developed alongside mathematical content rather than completed as a separate prior course. | Core Map §4, §5 | Proposed |
| P-003 | K11 | G1 | P | Applied | Computational exploration can accompany linear algebra; it is not required for a theoretical route. | Core Map §6, G1 | Proposed |
| P-004 | K8 | G2 | P | Advanced | Probability can accompany combinatorics in probabilistic methods; it is not a prerequisite for all combinatorics. | Core Map §6, G2 | Proposed |
| P-005 | K8 | G3 | P | Advanced | Probabilistic number-theoretic methods form a parallel route, not a general prerequisite for number theory. | Core Map §6, G3 | Proposed |
| P-006 | K11 | G4 | P | Applied | Numerical experiments can accompany analysis but do not replace proof or rigorous foundations. | Core Map §6, G4 | Proposed |
| P-007 | K7 | G5 | P | Advanced | Discrete examples and symmetry investigations can be studied alongside abstract algebra. | Core Map §6, G5 | Proposed |
| P-008 | K10 | G6 | P | Advanced | Proof maturity can develop alongside applied calculus and differential-equation study; it is not always a prior course. | Core Map §6, G6 | Proposed |
| P-009 | G4 | G7 | P | Advanced | Measure-theoretic probability is a rigorous route requiring analysis; introductory probability and statistics do not require completion of real analysis. | Core Map §6, G7 | Proposed |
| P-010 | G8 | G4 | P | Advanced | Introductory point-set topology can be studied without completing every advanced analysis course. | Core Map §6, G8 | Proposed |
| P-011 | K7 | G9 | P | Applied / computational | Algorithmic thinking can develop alongside numerical mathematics. | Core Map §6, G9 | Proposed |
| P-012 | K10 | G10 | P | Advanced | Theoretical proof methods can develop alongside applied optimisation and control. | Core Map §6, G10 | Proposed |
| P-013 | K11 | G11 | P | Applied | Visualisation and numerical experimentation can accompany complex analysis without replacing theory. | Core Map §6, G11 | Proposed |
| P-014 | G11 | G12 | P | Advanced | Complex analysis is useful in some specialised geometric routes, but is not a universal prerequisite for differential geometry. | Core Map §6, G12 | Proposed |
| P-015 | G5 | G13 | P | Advanced | Abstract algebra can provide examples of structures studied in foundations; it is not a prerequisite for all logic or set theory. | Core Map §6, G13 | Proposed |
| P-016 | G5 | G14 | P | Advanced | Abstract algebra is a parallel route for algebraic coding and cryptography, not all information theory. | Core Map §6, G14 | Proposed |

**Range note:** P-002 is a broad relationship family rather than one atomic edge. For a production graph, expand it into separate source–destination records only when a specific learning design needs those links. Do not treat the range notation as machine-ready edge data.

---

## 7. How to interpret and use the register

### 7.1 For pathway planning
1. Select a destination node and intended depth.
2. Retrieve its E relationships. Check these first.
3. Retrieve C relationships and decide whether to review them before or during study.
4. Use H relationships to enrich learning or prepare for an application.
5. Display P relationships as optional parallel routes, never as blocking prerequisites.
6. Identify alternative routes where a C relationship is not relevant to the chosen approach.

### 7.2 For learner readiness
The register alone cannot determine readiness. A learner may know a prerequisite through a different route or may need only part of a source node.

Use the dependency record to generate a focused diagnostic:
- identify the precise knowledge element named in the rationale;
- ask the learner to explain or apply it in a new example;
- distinguish conceptual gaps from procedural slips;
- provide targeted intervention;
- reassess before making a broader judgement.

Never infer ability, potential or overall readiness from a missing node alone.

### 7.3 For a visual dependency graph
Recommended rendering:
- E: solid directional edge;
- C: dashed directional edge;
- H: light/dotted directional edge;
- P: separate parallel/alternative connector or overlay.

The visual system must also expose intended depth and status. Do not rely on colour alone; use line styles and text labels for accessibility.

### 7.4 For data implementation
A future machine-readable export should use one record per relationship with fields equivalent to:

```json
{
  "dependency_id": "D-CORE-001",
  "source_id": "K1",
  "destination_id": "K2",
  "relationship_type": "E",
  "intended_depth": "Core",
  "rationale": "Number operations and numerical fluency support algebraic manipulation.",
  "basis": "Mathematical Core Knowledge & Prerequisite Map V1, Section 5",
  "status": "Proposed",
  "review": {
    "reviewer": null,
    "review_date": null,
    "context": null,
    "evidence": []
  }
}
```

The JSON is an illustrative schema, not a second authoritative dataset. The Markdown register remains the V1 human-readable source until a controlled data format and validation workflow are adopted.

---

## 8. Review and validation workflow

A dependency relationship should move through these stages:

1. **Captured:** copied from a named parent-map statement or table.
2. **Mathematically reviewed:** a subject reviewer checks whether the relationship is accurate at the stated depth.
3. **Pedagogically reviewed:** an educator checks whether it is useful for sequencing, diagnosis and intervention.
4. **Context validated:** evidence supports the relationship for a named course, programme, textbook sequence or learning context.
5. **Maintained:** reviewed when the parent map, context or evidence changes.

For each reviewed record, add:
- reviewer name or role;
- review date;
- intended context and depth;
- rationale or correction;
- source evidence;
- decision and status;
- next review trigger, if applicable.

Do not set a record to Validated-context without naming the context. A relationship validated in one course is not automatically universal.

---

## 9. Known limitations and review flags

The register is a structured transcription of the parent V1 map, not an independent expert validation. Several relationships need particular care in future review:

1. **K0 is broad:** mathematical language and reasoning are continuously developed. A single K0 node may need to be split into mathematical language, representation, logic and communication for diagnostics.
2. **K1 is broad:** number fluency, ratio, real numbers and arithmetic are not identical prerequisites for every destination. Specific concept-level records may be needed.
3. **K6 combines vectors and matrices:** these have overlapping but non-identical prerequisite structures. Later versions may split them into separate nodes.
4. **K8 combines statistics and probability:** descriptive statistics, elementary probability, inference and measure-theoretic probability require different routes. Split when building detailed pathways.
5. **K10 is progressive:** proof can be introduced early and developed in parallel. Treating it as one all-or-nothing prerequisite would create a false barrier.
6. **G1 and G6 are broad:** linear algebra and differential equations contain multiple course levels; dependencies should be refined by destination subtopic.
7. **G7 is depth-sensitive:** introductory probability, mathematical statistics and measure-theoretic probability have materially different prerequisite demands.
8. **G8 topology has multiple entry routes:** point-set topology, algebraic topology and geometric topology should not be treated as one undifferentiated destination.
9. **G9 is pathway-sensitive:** a programming-based numerical course may require K11, while a conceptual numerical-methods introduction can be taught with guided tools.
10. **G10 is multi-field:** linear programming, nonlinear optimisation, combinatorial optimisation and control theory do not share one identical prerequisite set.
11. **G14 groups distinct fields:** information theory, coding theory and cryptography need separate submaps before detailed pathway decisions.
12. **Gateway-to-gateway edges are common routes:** they must not be interpreted as universal or strict prerequisites.

These flags are not evidence that a relationship is wrong. They identify where the next level of modelling should be more granular.

---

## 10. V1 quality-control checklist

Before approving a new or amended record, confirm:

- [ ] Source and destination IDs exist in the node registry.
- [ ] The direction of the relationship is correct.
- [ ] E, C, H or P is justified; P is not treated as a blocking edge.
- [ ] Intended depth is explicit.
- [ ] The rationale identifies the actual mathematical knowledge involved.
- [ ] The relationship is supported by a named source or clearly labelled project inference.
- [ ] Alternatives and exceptions have been considered.
- [ ] The record does not turn a customary course order into a universal dependency.
- [ ] Status accurately reflects the level of review.
- [ ] Related records and pathway diagrams are updated consistently.

---

## 11. Recommended next development

Do not expand all 14 gateways at once. The highest-value next steps are:

1. **Review and refine node granularity:** split broad nodes only where it improves prerequisite accuracy or diagnostic usefulness.
2. **Mathematical review of high-impact edges:** begin with K1→K2, K2→K4, K4→K9, K9→G4, K10→G5 and K8→G7.
3. **Build a machine-readable edge dataset:** use one atomic record per edge and validate IDs, types and references.
4. **Create a small pathway prototype:** test whether a learner can navigate from a known starting point to one selected gateway without false prerequisite barriers.
5. **Connect Layer C:** map the six specialisation families to relevant mathematical nodes after the core register is reviewed.

---

## 12. Version record

| Version | Status | Scope |
|---|---|---|
| V1 | Initial structured register | K0–K11 and G1–G14 node registry; core and advanced E/C/H records; separate P relationships; schema, governance, review flags and QC |

**Review status:** All V1 records are Proposed. They are captured from the parent project map and require mathematical and pedagogical review before being treated as validated for any particular course, institution or learner pathway.
