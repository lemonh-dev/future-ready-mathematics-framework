# Mathematics Knowledge Atlas — Project Architecture V1

**Document ID:** MKA-GOV-02  
**Project ID:** FRMF-SP-01  
**Parent:** FUTURE-READY MATHEMATICS FRAMEWORK (FRMF)  
**Version:** V1  
**Status:** Approved — Baseline V1  
**Purpose:** Define the internal knowledge architecture and interfaces of the Mathematics Knowledge Atlas.

---

## 1. Architectural position

The Mathematics Knowledge Atlas (MKA) is a child project within FRMF. It is a **cross-layer mathematical knowledge map and navigation system**.

MKA is not a fifth educational layer and does not replace or redefine the parent FRMF architecture.

The parent architecture remains:
- **Layer A — Mathematical Knowledge / Curriculum**
- **Layer B — Mathematical Competencies**
- **Layer C — Mathematical Specialisation**
- **Layer D — Mathematical Research & Innovation**

MKA organises mathematical knowledge and its relationships so that users can navigate across relevant parts of this architecture. A→B→C→D is a conceptual orientation in FRMF, not a mandatory sequence imposed by the Atlas.

## 2. Architectural objectives

The internal architecture should:
1. Represent mathematical knowledge from foundational ideas to advanced domains.
2. Make conceptual, structural and prerequisite relationships visible.
3. Support multiple starting points and routes.
4. Separate strict prerequisites from common, helpful and parallel relationships.
5. Connect mathematical domains with applications, specialisations and research frontiers.
6. Keep ownership of authoritative FRMF frameworks and curriculum sources in their designated parent modules.
7. Support incremental expansion, review, traceability and future digital representation.

## 3. Conceptual model

MKA uses six connected information dimensions. These are information-design dimensions, not new FRMF educational layers.

| Dimension | What it represents | Example content |
|---|---|---|
| 1. Knowledge territories | Broad areas and subareas of mathematics | Number theory, algebra, geometry, analysis, probability, statistics, logic |
| 2. Knowledge nodes | Concepts, methods, structures and mathematical objects | Prime numbers, functions, vector spaces, limits, groups |
| 3. Relationships | How knowledge elements relate | Prerequisite, supports, generalises, connects, contrasts, application |
| 4. Learning routes | Possible ways to move between nodes or destinations | Foundation-to-calculus route; discrete-mathematics route |
| 5. Application interfaces | Where mathematical ideas are used | Computing, physics, engineering, economics, biology |
| 6. Advanced Domains & Research Frontiers | Advanced specialisations and research territories | Topology, number theory research, mathematical physics, optimisation |

The six dimensions are connected views of one knowledge system, not six independent curricula.

## 4. Knowledge depth and navigation

The existing Atlas V1 describes seven horizons:
- H1 — Curiosity & Mathematical Literacy
- H2 — Core Foundations
- H3 — Core Mathematical Structures
- H4 — Major Mathematical Domains
- H5 — Advanced Mathematics
- H6 — Specialisation & Integration
- H7 — Research Frontiers

These horizons communicate breadth and depth. They are not age bands, qualification levels, readiness thresholds or a prerequisite graph.

A user may enter through a familiar concept, question or application; explore sideways into a connected domain; follow a prerequisite route where needed; pursue an advanced topic with appropriate support; or return to foundational ideas when a knowledge gap appears.

The architecture must support both **hierarchical browsing** and **relationship-based navigation**.

## 5. Relationship architecture

Relationships must be explicit and must not all be rendered as equivalent prerequisite arrows.

### 5.1 Core relationship categories

The current prerequisite register uses these project-defined categories:

| Code | Meaning | Interpretation |
|---|---|---|
| E | Essential | A knowledge element required for the stated destination and intended depth in the specified context. |
| C | Common | Frequently expected or used, but not necessarily universal. |
| H | Helpful | Enriches understanding or supports an application without being a general requirement. |
| P | Parallel | Can be developed alongside the destination or offers an alternative route; it is not a blocking prerequisite. |

These codes are a project-designed convention, not official mathematical or Cambridge classifications. This table is the authoritative definition of E/C/H/P for MKA. Other documents may explain how users encounter these relationships but must not redefine them. A future revision may refine them, but must preserve traceability and explain any migration.

### 5.2 Relationship record fields

A reviewable dependency record should include, where applicable:
- unique relationship ID;
- source node ID;
- destination node ID;
- relationship type;
- intended depth;
- rationale;
- basis or source reference;
- context or pathway;
- status;
- reviewer and review date;
- known alternatives or exceptions.

### 5.3 Relationship status discipline

Use status labels consistently:
- **Proposed:** drafted or transcribed, not yet reviewed sufficiently.
- **In Review:** undergoing mathematical, pedagogical or domain review.
- **Reviewed:** review completed, with reviewer and context recorded.
- **Validated in Context:** supported for a named course, programme, resource sequence or learning context.
- **Retired:** no longer recommended; preserve its history and replacement reference.

A relationship validated in one context is not automatically universal.

### 5.4 Knowledge content lifecycle

Knowledge nodes and Atlas content use a separate lifecycle from prerequisite relationships:

| Status | Meaning |
|---|---|
| Draft | Content is being created and has not entered formal review. |
| In Review | Content is undergoing the required mathematical, source or domain review. |
| Reviewed | Required reviews are complete and recorded; this does not by itself authorise public release. |
| Published | Content is approved for the relevant MKA release or publication context. |
| Retired | Content is no longer maintained as current; preserve its history and replacement reference where applicable. |

Review dimensions such as mathematical review, source checking and pedagogical review should be recorded as evidence or review metadata, not mixed with the content lifecycle status. A published node may later return to review when materially changed.

## 6. Internal repository structure

The structure below separates project governance from mathematical content. It distinguishes current V1 assets from directories that may be added when enough approved content exists.

### 6.1 Current structure after this governance change

- README.md
- Mathematics_Knowledge_Atlas_V1.md
- 00_PROJECT_GOVERNANCE/
  - PROJECT_CHARTER_V1.md
  - PROJECT_ARCHITECTURE_V1.md
  - STRATEGIC_POSITIONING_V1.md
  - KNOWLEDGE_ECOSYSTEM_AND_LINKING_POLICY_V1.md
  - USER_JOURNEY_AND_NAVIGATION_MODEL_V1.md
- 01_CORE_KNOWLEDGE_AND_PREREQUISITES/
  - Mathematical_Core_Knowledge_and_Prerequisite_Map_V1.md
  - Mathematical_Prerequisite_Dependency_Register_V1.md

The five governance documents and README form the current MKA governance set on this branch. Existing core knowledge files remain in their current location.

### 6.2 Possible future extensions

Add a directory only when a defined deliverable and maintenance owner exist.

| Candidate directory | Potential responsibility | Condition for creation |
|---|---|---|
| 02_MAJOR_MATHEMATICAL_DOMAINS | Detailed maps of major mathematical domains | Domain-map scope and review method approved |
| 03_CROSS_DOMAIN_CONNECTIONS | Cross-domain links and synthesis maps | A defined connection model and initial reviewed cases exist |
| 04_LEARNING_PATHWAYS | Example routes and navigation patterns | Routes are linked to reviewed knowledge nodes and prerequisites |
| 05_APPLICATION_INTERFACES | Connections to applied and interdisciplinary fields | Scope is coordinated with FRMF Layer C and relevant domain owners |
| 06_ADVANCED_AND_RESEARCH_FRONTIERS | Advanced territories and research navigation | Coordination with Layer D and clear status/source rules |
| 07_PUBLICATION_AND_VISUALISATION | Approved public views, diagrams and export assets | Publication requirements and source-of-truth rules are approved |

These are planning options, not existing directories or approved commitments. Do not create empty folders solely to make the tree look complete.

## 7. Ownership boundaries and interfaces

MKA should provide links, identifiers and navigation relationships to parent-owned resources. It should not become a duplicate source of truth.

| Information | Authoritative owner | MKA responsibility |
|---|---|---|
| Official Cambridge syllabus, Learning Objectives and qualification mapping | FRMF Layer A / 01_CURRICULUM | Link relevant knowledge nodes to verified curriculum references; preserve qualification and version context |
| FRMC competencies and their definitions | FRMF Layer B / 02_FUTURE_READY_FRAMEWORK | Show how knowledge areas can support competencies without redefining FRMC |
| Six specialisation families and specialist prerequisite matrix | FRMF Layer C / 09_SPECIALISATION_PATHWAYS | Link mathematical domains and nodes to specialist families |
| Research and innovation capability framework | FRMF Layer D / 10_MATHEMATICAL_RESEARCH_AND_INNOVATION | Link advanced knowledge territories to research and innovation contexts |
| Atlas taxonomy, node relationships and navigation | MKA / 11_MATHEMATICS_KNOWLEDGE_ATLAS | Maintain the Atlas source artefacts and their review status |
| External resources and ecosystem relationships | MKA / Knowledge Ecosystem & Linking Policy | Maintain external-resource metadata, attribution, link status and relationship transparency; do not redefine internal node ownership |

Where an Atlas relationship depends on a curriculum or specialist requirement, cite the parent-owned source rather than copying its authority into an Atlas document. External resource selection, metadata, attribution, link maintenance and partnership transparency are governed by the MKA Knowledge Ecosystem & Linking Policy.

## 8. Node and identifier design

Use stable, human-readable identifiers for nodes and relationships. Identifiers should not encode a temporary folder location or a level that may later change.

The current core map uses K-series identifiers for core knowledge and G-series identifiers for advanced gateways. The dependency register uses distinct IDs for relationships. Preserve these identifiers while current V1 artefacts depend on them.

For future expansion:
- assign each new node one stable ID;
- give each node a canonical name and concise definition;
- record aliases and related terms where useful;
- identify its parent territory and relevant cross-links;
- state depth or scope without implying a universal course level;
- record provenance and status;
- avoid reusing retired identifiers for unrelated concepts.

A machine-readable schema may be introduced later, but it must not silently replace the current human-readable source of truth.

## 9. Source, evidence and classification rules

MKA must distinguish:
1. **Established mathematical content:** definitions, theorems, methods and relationships supported by accepted mathematical sources.
2. **Source-based classification:** a domain grouping or taxonomy adopted from a named reference or institution.
3. **Project-designed classification:** a practical grouping selected to make the Atlas navigable.
4. **Project inference:** a proposed relationship or route reasoned from mathematical structure but not yet reviewed in a specific context.
5. **Context-validated guidance:** a relationship reviewed and supported for a named course, programme or use case.

A taxonomy may be useful without being universal. Mathematical domains overlap, and different communities organise them differently. The Atlas should explain its classification choices and avoid implying that one list is definitive.

## 10. Navigation and presentation principles

Any future website, graph or interactive view should:
- offer more than one entry point;
- let users move between overview and detail;
- show the meaning of each relationship type;
- visually distinguish prerequisite from parallel or contextual links;
- expose depth, status and context;
- provide explanations for why a connection exists;
- avoid using colour as the only information channel;
- allow users to follow a route without hiding alternatives;
- indicate when a map is incomplete or under review.

The visual graph is a view of the underlying knowledge records, not the authoritative data itself.

## 11. Quality gates

Before a new node, relationship or route is approved for a release, check:

### Mathematical review
- definitions and notation are accurate;
- relationship direction is justified;
- the stated depth is appropriate;
- exceptions and alternative routes are considered;
- no common course order is incorrectly presented as universal.

### Navigation and pedagogy review
- the content is understandable to its intended users;
- entry points and next steps are visible;
- prerequisite claims do not create unnecessary barriers;
- routes support different goals and prior knowledge;
- explanations clarify why a relationship matters.

### Governance review
- source, provenance and status are recorded;
- ownership does not conflict with FRMF parent modules;
- identifiers and cross-references are consistent;
- changes and downstream impacts are documented;
- publication does not overstate review or validation.

## 12. Change management

For each material change, record:
- change ID or commit reference;
- date and responsible editor;
- affected nodes, relationships and documents;
- reason and supporting source/evidence;
- review and approval status;
- downstream diagrams, routes and links affected.

Changes to the FRMF parent architecture or ownership boundaries require parent-level approval. Internal Atlas changes may be managed within the approved MKA scope.

## 13. Known limitations and future decisions

The V1 architecture does not yet define:
- a complete mathematical ontology or exhaustive domain taxonomy;
- a final machine-readable data model;
- a production graph database or website architecture;
- universal prerequisite thresholds or learner-readiness scores;
- a complete review panel or named subject reviewers;
- a final public release and maintenance schedule.

These are future decisions. Make them only when a concrete use case, evidence base and maintenance responsibility justify them.

## 14. Version history

| Version | Status | Description |
|---|---|---|
| V1 | Proposed | Establishes MKA's position within FRMF, internal knowledge dimensions, relationship model, folder structure, ownership boundaries and quality gates. |
