# Mathematical Core Knowledge & Prerequisite Map — V1
## A multi-path dependency map from foundational mathematics to advanced mathematical gateways

**Document ID:** MKA-02  
**Status:** Project-designed knowledge architecture — V1  
**Parent:** [Mathematics Knowledge Atlas V1](../Mathematics_Knowledge_Atlas_V1.md)  
**Audience:** Lifelong learners, mathematics educators, curriculum/resource designers and independent learners. No age, qualification or career restriction.  
**Authority:** Project-designed synthesis of established mathematical structure and common learning routes. It is not an official Cambridge curriculum, a universal course sequence, an admissions specification or an exhaustive prerequisite graph.

---

## 1. Purpose

The Mathematics Knowledge Atlas identifies the major territories of mathematics. This document adds an operational layer: **what knowledge commonly supports what further knowledge, and how can a learner navigate between them?**

It answers five questions:
1. What are the core mathematical knowledge blocks?
2. Which concepts are essential before studying a later concept at a specified level?
3. Which topics are common preparation, helpful background or parallel alternatives rather than strict prerequisites?
4. What different routes can lead to the same mathematical destination?
5. Which advanced mathematical territories become accessible from the core?

The map avoids two opposite errors:
- **False linearity:** implying that everyone must follow one long sequence.
- **False independence:** presenting advanced subjects as if they can be entered without the concepts, language or proof methods they actually use.

A prerequisite is relative to a **target topic and intended depth**. An intuitive introduction to probability does not require measure theory; a rigorous treatment of probability on general spaces may.

## 2. Design principles

### 2.1 A network, not a ladder
Mathematical learning is a directed, multi-path network. Several knowledge blocks can support one destination, and one block can open several destinations. Learners may enter through different interests and revisit foundations at greater depth.

### 2.2 Depth matters
The same subject can have multiple entry levels. “Calculus”, “probability” or “geometry” does not name one fixed level. This map distinguishes introductory access from rigorous or specialist study.

### 2.3 Prerequisites are purpose-specific
The labels describe common mathematical dependencies, not universal rules for every textbook, institution or research route. Alternative approaches exist.

### 2.4 Proof develops throughout the journey
Informal explanation, examples and counterexamples can begin early. Formal proof becomes increasingly important in abstract structures and advanced mathematics. Proof is not a gate that must be fully completed before mathematical exploration can begin.

### 2.5 Computation supports, but does not replace, mathematical understanding
Programming and computational tools enable experimentation, simulation and numerical work. They are essential in some pathways, helpful in many, and not a universal prerequisite for pure mathematics.

### 2.6 Broader than Cambridge
Cambridge qualifications may provide useful foundations for some routes, but this document does not claim that any qualification covers every listed topic or provides automatic readiness for university-level mathematics. Exact curriculum mapping must be handled separately against the relevant official syllabus and version.

---

## 3. Prerequisite notation

Each relationship is classified from the perspective of the **destination topic**.

| Code | Relationship | Meaning |
|---|---|---|
| **E — Essential** | Essential prerequisite | Required for the explicitly stated destination scope and intended depth. Identify the precise knowledge element; do not treat an entire broad source node as required when only part is needed. |
| **C — Commonly expected** | Common preparation | Standard in many courses or routes, but not indispensable in every approach. |
| **H — Helpful** | Helpful background | Improves understanding, fluency or application; can often be developed alongside the destination. |
| **P — Parallel / alternative** | Parallel / alternative relationship | A non-blocking learning connection. P is not a prerequisite edge and must not be used in readiness calculations. |

**Important:** E applies only to the stated scope, depth and context. It does not mean “must be learned years earlier”; just-in-time review may be sufficient. C and H must not be silently upgraded to E. P is non-blocking, not a dependency. Multiple records between the same pair are permitted only when scope, context or rationale materially differs.

Relationship notation:
- A —E→ B: A is essential for B at the intended level.
- A —C→ B: A is commonly expected before B.
- A —H→ B: A is helpful but not required.
- A —P→ B: A may be studied alongside B or through an alternative route.

These classifications are V1 design judgements. Review them when a specific course, learner goal or specialist topic is defined.

---

## 4. Core knowledge blocks

The blocks are grouped by function, not age or school stage. IDs are stable project identifiers, not Cambridge syllabus codes.

### K0 — Mathematical language, representation and reasoning
- Quantities, units and mathematical vocabulary.
- Reading and constructing diagrams, tables, graphs and symbols.
- Definitions, statements, examples and counterexamples.
- Logical connectives and the meaning of “if”, “only if” and “if and only if”.
- Estimation, checking, mathematical communication and explanation.

**Opens:** every other block. This knowledge is continuously refined rather than completed once.

### K1 — Number systems and arithmetic
- Counting, place value and operations.
- Integers, factors, multiples, primes and divisibility.
- Fractions, decimals, percentages and rational numbers.
- Ratio, proportion, rates and unit conversion.
- Powers, roots, standard form and approximation.
- Real-number ideas and the number line.

**Opens:** algebraic manipulation, elementary number theory, quantitative modelling, elementary probability and measurement.

### K2 — Algebraic fluency
- Variables, expressions and substitution.
- Equivalent expressions, expansion and factorisation.
- Linear and quadratic equations and inequalities.
- Formula rearrangement and simultaneous equations.
- Indices, surds and algebraic fractions.
- Polynomial operations and elementary rational expressions.

**Opens:** functions, coordinate methods, trigonometric manipulation, calculus, linear algebra and mathematical models.

### K3 — Geometry, measurement and spatial reasoning
- Angles, polygons, circles and geometric properties.
- Perimeter, area, surface area and volume.
- Congruence, similarity, symmetry and transformations.
- Coordinate geometry and geometric constructions.
- Geometric argument and proof.
- Units, scale, precision and dimensional reasoning.

**Opens:** trigonometry, vectors, analytic geometry, spatial modelling, mechanics and geometry at higher levels.

### K4 — Functions, graphs and mathematical relationships
- Variables as quantities that vary.
- Function notation, domain and range.
- Linear, quadratic, polynomial and rational functions.
- Exponential and logarithmic functions.
- Graph interpretation, transformations and composition.
- Inverse functions and piecewise definitions.
- Parameters, modelling and rates of change.

**Opens:** calculus, mathematical modelling, differential equations, analysis and many applied fields.

### K5 — Trigonometry and periodic relationships
- Angle measure, degrees and radians.
- Sine, cosine and tangent.
- Unit-circle interpretation and graphs.
- Trigonometric identities and equations.
- Periodic phenomena and elementary applications.

**Opens:** calculus of trigonometric functions, vectors and geometry, oscillations, waves, mechanics and Fourier-related ideas at later levels.

### K6 — Vectors and matrices: introductory linear methods
- Vectors in two and three dimensions.
- Magnitude, direction, components and scalar product.
- Lines, planes and geometric vector methods.
- Matrices and matrix operations.
- Systems of linear equations.
- Linear transformations as an introductory idea.

**Opens:** linear algebra, analytic geometry, mechanics, computer graphics, data science, numerical methods and optimisation.

### K7 — Sequences, recursion and discrete structures
- Arithmetic and geometric sequences.
- Recursive definitions and recurrence relations.
- Patterns, counting principles and elementary combinatorics.
- Sets, relations and functions in discrete settings.
- Graphs, networks and trees at an introductory level.
- Algorithms and finite procedures as mathematical objects.

**Opens:** discrete mathematics, combinatorics, graph theory, algorithms, number theory and theoretical computer science.

### K8 — Data, statistics and elementary probability
- Data collection, organisation and visualisation.
- Measures of centre and spread.
- Sampling, variation and data quality.
- Outcomes, events and sample spaces.
- Basic probability, complement and combined events.
- Conditional probability and independence at an introductory level.
- Interpretation, uncertainty and limitations.

**Opens:** statistical inference, probability theory, data science, experimental design and stochastic modelling.

### K9 — Calculus: introductory differential and integral methods
- Limits as an intuitive and formalising idea.
- Continuity and differentiation.
- Derivatives, rates of change and optimisation.
- Integration, accumulation and area.
- Fundamental connections between differentiation and integration.
- Applications to functions and simple models.

**Opens:** multivariable calculus, differential equations, real analysis, mathematical physics, optimisation and applied mathematics.

### K10 — Mathematical proof and abstraction
- Precise definitions and quantified statements.
- Direct proof, contrapositive and contradiction.
- Proof by cases and mathematical induction.
- Necessary and sufficient conditions.
- Sets, relations, equivalence and mappings.
- Constructing examples and counterexamples.
- Reading and writing structured mathematical arguments.

**Opens:** rigorous university mathematics, abstract algebra, real analysis, discrete mathematics, topology, logic and research-level reading.

Proof is developed progressively. Elementary proof can be studied alongside K1–K9; formal proof maturity is a major gateway to advanced theory.

### K11 — Programming and computational thinking
- Algorithmic decomposition and step-by-step procedures.
- Variables, conditionals, loops and functions in a programming language.
- Data representation and basic debugging.
- Numerical experimentation, plotting and simulation.
- Reproducibility and interpretation of computational output.

**Opens:** computational mathematics, numerical analysis, data science, simulation, algorithmic number theory and computational research. It is not a universal prerequisite for pure mathematics.

---

## 5. Dependency map: core routes

The table records major relationships. It is intentionally selective, not a complete list of every dependency.

| Destination | Essential (E) | Commonly expected (C) | Helpful / parallel |
|---|---|---|---|
| **K2 Algebraic fluency** | K1 | K0 | K3 (H) |
| **K4 Functions and graphs** | K2 | K1, K0 | K3 (H) |
| **K5 Trigonometry** | K2, K3 | K4 | K6 (H) |
| **K7 Sequences and discrete structures** | K0, basic K1 | K2 | K11 (H); programming may also be studied in parallel (P) |
| **K8 Elementary probability and statistics** | K1, K0 | K7 for counting-based probability | K11 (H) |
| **K6 Vectors and introductory matrices** | K2 | K3, K4 | K11 (H) |
| **K9 Introductory calculus** | K2, K4 | K5 for trigonometric calculus; K1 fluency | K6 (H for applications) |
| **K10 Proof and abstraction** | K0 | K7 and familiarity with definitions | Any mathematical topic can provide examples (P) |
| **K11 Computational thinking** | K0 | Basic K1 | K2, K7 (H) |

**Interpretation:** K0 is not a course to finish. Mathematical language and reasoning are continually developed. Some destinations can be introduced intuitively before all listed preparation is secure; the table describes a reliable route to independent study at the intended depth.

### 5.1 Core route diagram

    K0 Mathematical language and reasoning
     |
     +--> K1 Number systems and arithmetic
     |      +--> K2 Algebraic fluency
     |      |      +--> K4 Functions and graphs
     |      |      |      +--> K9 Introductory calculus
     |      |      |      +--> K5 Trigonometry (with K3)
     |      |      +--> K6 Vectors and matrices (with K3)
     |      +--> K8 Data, statistics and elementary probability
     |      +--> K7 Sequences, recursion and discrete structures
     |
     +--> K3 Geometry, measurement and spatial reasoning
     |      +--> K5 Trigonometry
     |      +--> K6 Vectors and matrices
     |
     +--> K10 Mathematical proof and abstraction
            (develops alongside other blocks; becomes a gateway
             to rigorous and abstract mathematics)

    K11 Programming and computational thinking
            (parallel enabling route; especially useful for computation,
             simulation, data and numerical mathematics)

The diagram is simplified. Use the table and destination-specific sections for the relationship classifications.

---

## 6. Advanced mathematical gateways

A “gateway” is a common route into a field, not a guarantee of mastery or a universal course requirement.

### G1 — Linear algebra
**Core destination:** vector spaces, linear maps, bases, dimension, eigenvalues/eigenvectors, inner products and matrix representations.
- **E:** K2; relevant parts of K6 are essential for the matrix/vector-based entry route, but are not a universal prerequisite for every abstract treatment of linear algebra.
- **C:** K10 for proof-oriented or theoretical treatments.
- **H:** K9 for applications involving differential equations, optimisation or continuous models.
- **P:** K11 for computational exploration.
**Leads toward:** abstract algebra, numerical linear algebra, differential equations, optimisation, statistics, machine learning, quantum mechanics and applied mathematics.

### G2 — Discrete mathematics and combinatorics
**Core destination:** counting, graph theory, recurrence, discrete structures, extremal and probabilistic combinatorics.
- **E:** K0 and relevant parts of K1 (integer arithmetic and counting).
- **C:** K10 for rigorous proofs; K7 for sequences, recursion and introductory structures.
- **H:** K11 for algorithmic and computational approaches.
- **P:** K8 for probabilistic methods.
**Leads toward:** graph theory, algorithms, complexity theory, coding theory, combinatorial optimisation, cryptography and discrete probability.

### G3 — Elementary and algebraic number theory
**Core destination:** divisibility, congruences, Diophantine equations and arithmetic structure.
- **E:** K1 and K10 at the intended proof-based level.
- **C:** K2 for algebraic manipulation.
- **H:** K7 for recurrence and discrete patterns; K11 for computational number theory.
- **P:** K8 for probabilistic number-theoretic methods at advanced levels.
**Leads toward:** analytic number theory, algebraic number theory, cryptography, arithmetic geometry and computational number theory.

### G4 — Real analysis
**Core destination:** rigorous limits, continuity, sequences, series, differentiation, integration and convergence.
- **E:** K9 and K10.
- **C:** strong K4; familiarity with sequences and series from K7.
- **H:** K6 for multivariable and applied directions.
- **P:** K11 for numerical experiments, not as a substitute for proof.
**Leads toward:** measure theory, functional analysis, differential equations, probability theory, dynamical systems and advanced optimisation.

### G5 — Abstract algebra
**Core destination:** groups, rings, fields, homomorphisms, quotient structures and structural reasoning.
- **E:** K10 for proof-oriented study.
- **C:** relevant parts of K1/K2 (number systems, operations and algebraic fluency) are common preparation and provide examples; they are not a universal barrier to exploratory entry through symmetry or other concrete structures.
- **C:** G1 for routes into linear, representation or matrix-group topics.
- **H:** G3 for modular arithmetic and arithmetic examples.
- **P:** K7 for discrete examples and symmetry investigations.
**Leads toward:** Galois theory, representation theory, algebraic number theory, commutative algebra, algebraic geometry and mathematical physics.

### G6 — Multivariable calculus and differential equations
**Core destination:** partial derivatives, multiple integrals, vector calculus, ordinary differential equations and introductory partial differential equations.
- **E:** K9.
- **C:** K4 and K5; G1 for systems and linear methods.
- **H:** K6 for geometric/vector formulations; K11 for simulation.
- **P:** K10 for rigorous theoretical treatments.
**Leads toward:** mathematical modelling, mechanics, fluid dynamics, mathematical physics, dynamical systems, control and applied analysis.

### G7 — Probability theory and mathematical statistics
**Core destination:** random variables, distributions, expectation, limit theorems, inference and statistical models.
- **E:** the probability elements of K8 for routes that build directly from elementary probability; descriptive-statistics elements are not a universal prerequisite.
- **C:** K1 for numerical fluency; K10 for proof-oriented probability; K9 and G1 for many advanced statistical treatments.
- **H:** K7 for counting-based probability; K11 for simulation and data workflows.
- **Scoped advanced dependency:** G4, with measure-theoretic foundations at the required level, is essential for measure-theoretic probability, not introductory probability or all of G7.
**Leads toward:** stochastic processes, Bayesian statistics, statistical learning, econometrics, biostatistics, quantitative finance and data science.

### G8 — Topology
**Core destination:** topological spaces, continuity, compactness, connectedness and related structural ideas.
- **E:** K0 and K10 (sets, definitions, functions and proof).
- **C:** G4 for analysis-oriented routes and familiarity with metric spaces.
- **H:** G1/G5 for algebraic topology and geometric connections.
- **P:** introductory point-set topology can be approached without completing every advanced analysis course.
**Leads toward:** algebraic topology, differential geometry, functional analysis, geometry, dynamical systems and parts of mathematical physics.

### G9 — Numerical and computational mathematics
**Core destination:** numerical error, stability, convergence, numerical linear algebra, approximation and computational solution methods.
- **E:** K2 for algebraic formulation; K11 only for a route requiring independent programming implementation. A guided or tool-supported introduction need not require prior programming.
- **C:** K9 and G1 for calculus-based and linear-algebraic methods.
- **H:** K10 for understanding convergence and correctness; G4 for rigorous numerical analysis.
- **P:** K7 for algorithmic thinking.
**Leads toward:** scientific computing, simulation, computational physics, optimisation, inverse problems and computational research.

### G10 — Optimisation, operations research and control
**Core destination:** objective functions, constraints, linear/nonlinear optimisation, discrete optimisation and dynamic/control systems.
- **E:** K2 and K4 for the stated function-and-constraint formulation route.
- **C:** G1 for linear optimisation and many control routes; K9 for continuous optimisation; G2 for discrete and combinatorial optimisation.
- **H:** K8 for stochastic decisions; K11 for computational solution.
- **P:** K10 for theoretical analysis.
**Leads toward:** engineering, logistics, economics, machine learning, decision science, control theory and applied mathematics.

### G11 — Complex analysis and advanced analysis
**Core destination:** complex differentiability, contour integration, analytic functions and deeper analytic structures.
- **E:** G4 and K2/K4 algebraic-function fluency.
- **C:** K9 and familiarity with sequences, series and convergence.
- **H:** G5 for algebraic connections; G6 for applied routes.
- **P:** K11 for visualisation and numerical experimentation.
**Leads toward:** analytic number theory, mathematical physics, PDEs, harmonic analysis and advanced analysis.

### G12 — Differential geometry and geometric analysis
**Core destination:** smooth manifolds, tangent spaces, differential forms, curvature and geometric structures.
- **E:** G1 and G6.
- **C:** G8 and G4.
- **H:** G5 for symmetry and group actions.
- **P:** G11 for some specialised routes.
**Leads toward:** Riemannian geometry, geometric analysis, general relativity, gauge theory, topology and mathematical physics.

### G13 — Logic, set theory and foundations
**Core destination:** formal languages, proof systems, models, computability, axiomatic set theory and foundations.
- **E:** K0 and K10.
- **C:** G2 and experience with abstract structures.
- **H:** K11 for computability and formal verification.
- **P:** G5 as a source of mathematical structures.
**Leads toward:** model theory, proof theory, computability theory, type theory, formal methods and foundations of mathematics.

### G14 — Information theory, coding and cryptography
**Core destination:** entropy, coding, error correction, information transmission and mathematical security.
- **C:** K1 and K2 for quantitative and algebraic fluency; G2 for discrete/coding routes; G3 for number-theoretic cryptography; K8 for probability and information-theoretic treatments.
- **H:** G1 and K11.
- **P:** G5 for algebraic coding and cryptographic structures. These are route-specific connections, not shared prerequisites for all information theory, coding and cryptography.
**Leads toward:** coding theory, communication systems, cybersecurity, quantum information and theoretical computer science.

---

## 7. Cross-domain dependency patterns

| Pattern | Core connection | Example destinations |
|---|---|---|
| **Algebra + functions + calculus** | Symbolic relationships become objects that can be analysed and optimised. | Analysis, differential equations, mathematical modelling |
| **Proof + sets + abstraction** | Precise definitions and logical arguments support general theories. | Abstract algebra, topology, logic, rigorous analysis |
| **Linear algebra + calculus** | Linear structure and continuous change combine in higher-dimensional models. | Differential equations, optimisation, physics, machine learning |
| **Combinatorics + probability** | Counting structures and random processes inform each other. | Probabilistic combinatorics, algorithms, stochastic models |
| **Number theory + abstract algebra** | Integer properties connect to algebraic structures. | Algebraic number theory, cryptography |
| **Analysis + topology + geometry** | Continuity, space and local/global structure interact. | Differential geometry, geometric analysis, topology |
| **Mathematics + computation** | Algorithms and numerical experiments extend what can be explored. | Numerical analysis, data science, computational research |
| **Probability + statistics + optimisation** | Uncertainty, evidence and decisions are modelled together. | Statistical learning, econometrics, operations research |

---

## 8. Example learning routes

These are illustrative routes, not prescribed curricula. Starting knowledge, intended depth and available support determine the actual sequence.

### Route A — From the beginning to broad mathematical fluency
K0 → K1 → K2 → K3/K4 → K5/K6 → K7/K8 → K9 → K10, with K11 introduced when useful.

Geometry, data and proof should not be postponed until all algebra is complete.

### Route B — Pure mathematics and abstract structures
K0 + K1 + K2 → K10 (progressively) → G3/G5/G4 → G8/G13 → selected advanced specialisations.

Possible directions include number theory, algebra, analysis, topology and logic. G4 and G5 can be developed in parallel after their respective preparation.

### Route C — Computing, algorithms and AI foundations
K0 + K1 + K2 → K7 + K11 → G1 + G2 + K8 → G9/G14/G10 → specialist study in algorithms, data science, machine learning or cryptography.

The relative importance of probability, optimisation, linear algebra and theoretical computer science depends on the intended specialisation.

### Route D — Engineering and physical sciences
K1 + K2 + K3 → K4 + K5 + K6 → K9 → G1 + G6 → G9/G10/G12 and relevant applied fields.

Physics knowledge is also required for many physical-science pathways; it is not replaced by mathematical preparation.

### Route E — Data, statistics and quantitative social science
K1 + K2 + K4 + K8 → G1 + G7 → G9/G10 and relevant modelling methods.

Causal inference, econometrics and specialist statistics require additional domain knowledge and careful treatment of assumptions.

### Route F — Mathematical research orientation
Develop K0–K10 with increasing proof maturity → choose a focused domain → study its advanced gateways → read specialist texts and papers with supervision or a suitable scholarly community → formulate and investigate a well-defined question.

There is no single “research readiness” threshold in this map. Research requires domain-specific knowledge, methodological judgement, sustained reading, feedback and responsible practice.

---

## 9. How to use this map

### For an individual learner
1. Identify the mathematical question or destination that interests you.
2. Locate the relevant gateway in Section 6.
3. Check the E prerequisites first.
4. Check C prerequisites and decide whether to review them before or during study.
5. Add H topics when they improve understanding or are needed for an application.
6. Treat P topics as optional parallel routes, not barriers.
7. Use worked examples and diagnostic questions to test readiness rather than relying only on course completion.
8. Revisit the map when your goal changes.

### For teachers and resource designers
For each topic or learning resource, record:
- stable topic ID and canonical name;
- intended depth and learning outcomes;
- essential prior knowledge;
- common preparation;
- helpful and parallel knowledge;
- likely misconceptions and diagnostic evidence;
- examples, representations and applications;
- next topics it supports;
- source, version and review status.

Do not mark a learner “not ready” solely because one C or H item is missing. Identify the exact knowledge needed for the task and provide targeted support.

### For curriculum mapping
Map a qualification or syllabus only after consulting the exact official source and version. Record coverage separately; do not infer that a syllabus teaches a whole university-level gateway because it introduces one related concept.

---

## 10. Diagnostic readiness: a practical rule

Before a learner starts a destination topic, use a short diagnostic aligned to its E prerequisites.

- **Secure:** can explain and apply the prerequisite independently in varied examples.
- **Developing:** understands the main idea but needs prompts, worked examples or practice.
- **Not yet secure:** cannot yet use the prerequisite in the way the destination requires.

Then intervene on the specific gap. Do not reteach an entire previous course if one narrow skill is missing.

This is a planning heuristic, not a validated assessment scale. Develop topic-specific diagnostic tasks and review their reliability before high-stakes use.

---

## 11. Limits and cautions

1. **No universal sequence:** textbooks, universities and mathematical communities organise courses differently.
2. **Depth-sensitive relationships:** a prerequisite for a rigorous treatment may not be needed for an intuitive introduction.
3. **Multiple entry points:** learners may encounter applications before formal theory, then revisit theory later.
4. **Field overlap:** advanced domains are not isolated; one topic may sit in several territories.
5. **Not admissions advice:** institutional prerequisites and course requirements must be checked independently.
6. **Not a measure of ability:** the map describes knowledge relationships, not intelligence, potential or a learner's worth.
7. **Not exhaustive:** V1 selects core gateways and common dependencies. Specialist subfields need their own maps and expert review.
8. **Not an official Cambridge resource:** no syllabus codes, official coverage claims or examination requirements are assigned here.

---

## 12. Quality control and future development

Before promoting a relationship from draft to reviewed status:

### Mathematical review
- Verify that the source concept is genuinely needed at the stated destination depth.
- Check whether the relationship is E, C, H or P rather than relying on customary course order.
- Identify viable alternative approaches.
- Check terminology, definitions and notation.
- Test the map against representative textbooks or university course descriptions where appropriate.

### Pedagogical review
- Check whether the dependency is usable for diagnosis and intervention.
- Avoid unnecessary barriers that delay exploration.
- Distinguish conceptual readiness from procedural fluency.
- Provide accessible entry points and routes for different goals.

### Governance
Each future edge should carry:
- source topic ID;
- destination topic ID;
- relationship code;
- intended depth/context;
- rationale;
- evidence/source and version;
- reviewer and review date;
- status: proposed, reviewed or validated for a specified context.

Use the shared lifecycle: Proposed → In Review → Reviewed → Validated in Context → Retired. “Validated in Context” must always name the context and supporting evidence. A relationship validated for one course or programme is not automatically universal.

### Recommended next development
1. Review the K0–K11 core blocks and G1–G14 gateways with mathematics educators and subject specialists.
2. Convert the tables into a structured edge register that can power a visual, searchable graph.
3. Develop detailed prerequisite maps for the six Layer C specialisation families.
4. Build diagnostic checks for high-impact gateway prerequisites.
5. Expand one advanced domain at a time rather than attempting an exhaustive catalogue.

---

## 13. Related structured register

The [Mathematical Prerequisite Dependency Register V1](Mathematical_Prerequisite_Dependency_Register_V1.md) converts the relationships in this map into traceable records with stable IDs, relationship types, intended depth, rationale, source section and review status. All V1 records are Proposed and require context-specific mathematical and pedagogical review.

---

## 14. Version record

| Version | Status | Scope |
|---|---|---|
| V1 | Initial project-designed map | K0–K11 core blocks; E/C/H/P relationship scheme; core routes; G1–G14 advanced gateways; cross-domain patterns; example pathways; use and QC rules |

**Review status:** Initial architecture drafted. Mathematical and pedagogical expert review is required before any edge is treated as validated for a particular course, institution or learner pathway.
