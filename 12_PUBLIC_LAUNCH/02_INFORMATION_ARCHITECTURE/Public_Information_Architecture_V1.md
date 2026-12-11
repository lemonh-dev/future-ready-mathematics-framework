# Public Information Architecture V1

## FUTURE-READY MATHEMATICS FRAMEWORK

**Document ID:** FRMF-PUB-IA-001  
**Version:** V1.0  
**Status:** Approved — Baseline V1  
**Owner:** FUTURE-READY MATHEMATICS FRAMEWORK  
**Strategic model:** Open Knowledge  
**Primary audience:** Everyone, without age or prior-knowledge restrictions  
**Related document:** Public Launch Strategy V1

---

## 1. Purpose

This document defines how public knowledge, learning resources and navigation are organised across the FUTURE-READY MATHEMATICS FRAMEWORK (FRMF).

It establishes a common information structure for the website and its supporting publication channels. It is intended to help visitors:

1. discover the landscape of mathematics;
2. understand individual mathematical ideas;
3. see relationships and prerequisites;
4. identify a useful next learning step;
5. explore advanced specialisations and connections to other disciplines.

This is an information architecture, not a claim that all mapped content is already complete or reviewed.

## 2. Design principles

### 2.1 Open access, universal audience

Public content should be accessible without assuming a particular age, qualification, educational background or profession. Where practical, basic reading and exploration should not require an account.

### 2.2 One knowledge structure, multiple entry points

Maintain one coherent mathematical knowledge structure. Provide different entry points based on curiosity, current knowledge and intended application rather than creating disconnected maps for different age groups.

### 2.3 Progressive depth

A topic may offer several levels of depth:

- **Orientation:** What is this topic? Why does it matter?
- **Foundations:** Definitions, notation, examples and prerequisite ideas.
- **Development:** Core results, methods, connections and applications.
- **Advanced study:** Formal definitions, theorems, proofs and specialist material.
- **Frontiers:** Selected open questions, active research areas or emerging directions, clearly labelled and sourced.

Not every topic must have all five levels at launch.

### 2.4 Explicit relationships

Distinguish among:
- prerequisite relationships: knowledge normally needed before studying another topic;
- conceptual relationships: ideas that illuminate or generalise one another;
- application relationships: mathematics used in another field;
- historical relationships: developments that influenced one another.

Do not represent every relationship as a strict prerequisite.

### 2.5 Trust and traceability

Every published item should expose its status, version, scope, sources and relevant licence information. Proposed, incomplete or unreviewed content must not appear indistinguishable from reviewed publications.

### 2.6 Usability before complexity

Prioritise clear navigation, readable pages, search, mobile access and low maintenance cost. Advanced graph visualisation and personalisation are later enhancements, not launch dependencies.

## 3. Top-level public information model

The public platform has six primary areas.

| Area | Purpose | Primary user question |
|---|---|---|
| Home | Explain the project and direct visitors | What is this platform and where do I begin? |
| Mathematics Atlas | Reveal the landscape and structure of mathematics | What does mathematics contain? |
| Learn Mathematics | Explain topics and support learning | What is this idea and what should I learn first? |
| Specialisations | Show advanced fields and pathways | Where can deeper mathematical study lead? |
| Mathematics in the World | Connect mathematics with science, technology and society | Where is mathematics used? |
| Open Knowledge | Explain quality, sources, licensing and participation | How can I trust, use or contribute to this knowledge? |

## 4. Detailed information architecture

### 4.1 Home

Purpose: communicate value quickly and provide clear routes into the knowledge system.

Recommended content:
- concise project mission and positioning;
- primary action: Explore the Mathematics Atlas;
- secondary actions: Start learning; Explore applications; Explore specialisations;
- selected topics or discovery questions;
- explanation of how to navigate the framework;
- publication status and latest updates.

The homepage must not become a long project history or a directory of internal documents.

### 4.2 Mathematics Atlas

Purpose: provide the high-level map of mathematical knowledge.

Recommended structure:
1. Overview of mathematics.
2. Major branches and fields.
3. Topics and subtopics.
4. Connections among branches.
5. Links to core knowledge.
6. Links to specialisations and interdisciplinary areas.

The Atlas should support both broad browsing and direct topic lookup. The initial version may be a structured, navigable hierarchy; an interactive graph can be added when the underlying relationships are sufficiently reliable.

### 4.3 Learn Mathematics

Purpose: provide explanations and navigable learning routes.

Recommended structure:
- Core Mathematical Knowledge.
- Topic library.
- Prerequisite navigation.
- Learning pathways.
- Definitions and notation.
- Worked examples and explanations.
- Practice and exploration resources, when available.

A topic page should use the topic-page standard in Section 6.

### 4.4 Specialisations

Purpose: make advanced mathematical directions visible without presenting them as a single compulsory endpoint.

Initial content:
- Six Specialisation Families V1.
- Specialisation Prerequisite Matrix V1.
- descriptions of representative fields;
- links to required core knowledge;
- cross-disciplinary connections;
- advanced topics and research directions as content becomes available.

The six families and their internal scope must follow the approved project artefacts. Do not invent or silently rename the approved taxonomy.

### 4.5 Mathematics in the World

Purpose: reveal how mathematical ideas connect to other knowledge domains.

Potential areas include:
- physics;
- engineering;
- computer science;
- artificial intelligence;
- statistics and data science;
- economics;
- biology and other sciences.

Each area should link back to the mathematical concepts it uses. Avoid suggesting that an application is explained by a single mathematical topic when it depends on a wider body of knowledge.

### 4.6 Open Knowledge

Purpose: establish trust and explain how the public knowledge system is maintained.

Pages:
- About the Framework.
- Publication and Review Standards.
- Sources and References.
- Licensing and Attribution.
- Contribution Guidelines.
- Version History and Change Log.
- Corrections and Feedback.

## 5. Navigation model

### Primary navigation

`Home | Mathematics Atlas | Learn Mathematics | Specialisations | Mathematics in the World | Open Knowledge`

### Persistent navigation aids

Where practical, provide:
- site-wide search;
- breadcrumbs;
- related topics;
- prerequisite topics;
- next learning steps;
- previous/next topic navigation;
- clear return links to the Atlas.

### Navigation paths

Support at least four patterns:

**A. Browse from the whole**

`Home → Mathematics Atlas → Branch → Topic → Related topics`

**B. Start with a question**

`Home → Discovery question → Mathematical explanation → Related concepts`

**C. Start with an application**

`Mathematics in the World → Application area → Mathematics used → Prerequisites`

**D. Start with an advanced goal**

`Specialisations → Specialisation family → Target field → Prerequisite map → Core topics`

These are navigation patterns, not mandatory learning sequences.

## 6. Standard topic-page structure

Each public topic page should include the fields that are relevant and sufficiently supported.

1. **Title and short description**
2. **What is it?** -- an accessible orientation.
3. **Why does it matter?** -- mathematical significance or applications.
4. **Core ideas** -- key concepts, definitions and notation.
5. **Prerequisites** -- required or recommended prior knowledge, with relationship type stated.
6. **Examples** -- checked examples appropriate to the page's stated depth.
7. **Connections** -- related mathematical topics and applications.
8. **What to explore next?** -- useful next steps, not a rigid prescription.
9. **Sources and further reading**
10. **Publication metadata** -- ID, version, status, date and licence.

If a section is not yet available, omit it or label it as in development. Do not fill gaps with unsupported claims.

## 7. Knowledge relationship model

Use controlled relationship labels.

| Relationship | Meaning | Example label |
|---|---|---|
| Prerequisite | Usually needed before the target topic | `requires` |
| Recommended background | Helpful but not always essential | `recommended_before` |
| Builds on | Develops or extends an idea | `builds_on` |
| Related concept | Conceptual connection without a strict order | `related_to` |
| Application | Used in a context or discipline | `applied_in` |
| Generalisation | Extends a concept to a broader setting | `generalises` |
| Historical connection | Documented historical influence | `historically_connected_to` |

For each prerequisite link, record whether it is essential, recommended or context-dependent where that distinction is known. A prerequisite map is a learning-navigation aid, not a universal theorem about the only possible order of study.

## 8. Content types

| Content type | Intended use | Minimum metadata |
|---|---|---|
| Atlas node | Represent a branch, field or topic | ID, title, parent/relations, status |
| Topic article | Explain a mathematical topic | ID, title, scope, level of depth, sources, status |
| Learning pathway | Organise a route toward a goal | goal, entry assumptions, ordered topics, alternatives |
| Specialisation profile | Describe an advanced family or field | scope, core areas, prerequisites, connections |
| Application profile | Explain mathematics in a domain | domain, mathematical links, sources |
| Resource | Provide an example, exercise or downloadable item | type, author/creator, answers if applicable, licence |
| Reference | Identify a source | bibliographic details, access information, usage rights |

## 9. Search and discovery

Search should eventually support:
- exact topic names;
- alternative names and common terminology;
- branch and specialisation filters;
- prerequisite and related-topic discovery;
- content type and publication status.

For the initial release, a simple search and well-designed browse hierarchy are sufficient. Do not delay launch for semantic search or AI recommendations.

## 10. Accessibility and presentation

Public pages should:
- use clear headings and descriptive link text;
- work on mobile and desktop;
- avoid relying on colour alone to convey meaning;
- provide text alternatives for meaningful diagrams;
- use readable mathematical notation;
- distinguish interactive controls from static illustrations;
- keep pages navigable by keyboard where supported by the chosen platform;
- offer downloadable formats where rights and production capacity permit.

## 11. Scope boundaries

### Required for Public Launch V1

- Home.
- Mathematics Atlas.
- Core Knowledge overview.
- initial prerequisite navigation;
- About and publication metadata;
- sources, status and licence information.

### Later enhancements

- full interactive knowledge graph;
- personalised pathway recommendations;
- accounts and progress tracking;
- community publishing workflows;
- advanced search and AI-assisted discovery;
- comprehensive multimedia library.

## 12. Acceptance criteria

This architecture is ready for implementation when:
- top-level navigation and page purposes are agreed;
- each public product has a defined location;
- topic-page and metadata standards are agreed;
- relationship types are explicit;
- launch scope is separated from future enhancements;
- no navigation path depends on unpublished content without a clear status label.

---

**End of document**
