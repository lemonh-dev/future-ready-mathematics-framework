# Mathematics Knowledge Atlas — User Journey and Navigation Model V1

**Project:** Mathematics Knowledge Atlas (MKA)  
**Parent Framework:** FUTURE-READY MATHEMATICS FRAMEWORK (FRMF)  
**Document ID:** MKA-GOV-05  
**Version:** V1  
**Status:** Proposed — pending project-owner approval  
**Document Type:** User Experience and Navigation Architecture

---

## 1. Purpose

This document defines how users explore and navigate Mathematics Knowledge Atlas.

The model translates MKA's strategic positioning into a coherent user experience.

The central objective is to help users:
1. Understand where they are in the mathematical knowledge landscape.
2. Identify what they can learn next.
3. Discover how mathematics connects with other disciplines.
4. Explore possible specialisations.
5. Understand pathways towards research and new knowledge.

The model is designed for users with different ages, backgrounds, levels of knowledge and personal goals.

## 2. Core Navigation Model

MKA uses five connected navigation functions:

| Function | Core question | User outcome |
|---|---|---|
| Locate | Where am I? | Understand a position within mathematical knowledge |
| Navigate | What should I learn next? | Identify relevant learning pathways |
| Connect | How does mathematics connect to the world? | Discover interdisciplinary relationships |
| Explore | What can I pursue? | Identify specialisations and applications |
| Discover | How can I contribute new knowledge? | Understand research and innovation pathways |

These functions are interconnected. They are not five compulsory stages.

Users may enter through any function and move between them according to their interests.

## 3. User Entry Points

MKA should support multiple entry points.

### 3.1 Curiosity Entry
The user wants to explore an interesting mathematical idea.

Examples:
- Why do prime numbers matter?
- How does mathematics describe nature?
- What is infinity?
- How does mathematics help artificial intelligence?

The system should connect the question to relevant knowledge nodes and related topics.

### 3.2 Topic Entry
The user already knows a topic and wants to explore it further.

Examples include calculus, linear algebra, probability, number theory and topology.

The system should show the topic's position, related concepts, prerequisites and possible directions.

### 3.3 Current Knowledge Entry
The user wants to understand what they already know and where they can progress.

The system should support self-identification of known topics and allow users to explore possible gaps.

Any inferred knowledge level must be presented as provisional unless supported by explicit assessment evidence.

### 3.4 Goal Entry
The user has a specific learning, academic or professional objective.

Examples:
- Study machine learning.
- Understand quantum mechanics.
- Explore mathematical finance.
- Prepare for university mathematics.
- Investigate mathematical research.

The system should work backwards from the goal to identify relevant knowledge and possible pathways.

### 3.5 Research Question Entry
The user is interested in an advanced problem or research area.

The system should connect the question to relevant mathematical domains, established knowledge, research resources and prerequisite concepts where these can be identified reliably.

## 4. Function 1 — Locate

**Question:** Where am I in the mathematical knowledge landscape?

### Objective
Help users understand the location and context of a mathematical topic or their self-identified knowledge.

### Core Features
- Global mathematical knowledge map.
- Domain and subdomain navigation.
- Concept and topic pages.
- Related knowledge nodes.
- Foundational knowledge references.
- Links to the seven knowledge horizons.
- Optional personal learning position.

### Expected User Experience
A user selects a mathematical topic. MKA displays:
1. Its location within the mathematical landscape.
2. Its parent domain and related subdomains.
3. Important connected concepts.
4. Relevant prerequisites.
5. Possible next directions.

### Output
A clear knowledge position with meaningful connections.

## 5. Function 2 — Navigate

**Question:** What should I learn next?

### Objective
Help users move from existing knowledge towards a selected topic or goal.

### Core Features
- Prerequisite dependency map.
- Learning pathway visualisation.
- Alternative learning routes.
- Knowledge gap identification.
- Next-topic suggestions.
- Foundation-to-advanced progression.

### Relationship Types

MKA uses the following project-defined prerequisite categories:

| Code | Category | User-facing interpretation |
|---|---|---|
| E | Essential | Show as required for the stated destination, intended depth and context recorded in the relationship. |
| C | Common | Show as frequently expected or used, but not universal. |
| H | Helpful | Show as useful supporting knowledge, not a blocking requirement. |
| P | Parallel | Show as a concurrent or alternative route, not a blocking prerequisite. |

These categories are project conventions, not universal academic standards. Project Architecture V1 is the authoritative source for their definitions and relationship-record requirements. This User Journey document describes how the categories are presented to users and must not create alternative definitions.

The system must distinguish a prerequisite relationship from a mere conceptual association.

### Expected User Experience
A user selects a target topic. MKA shows:
- Required foundational knowledge.
- Common supporting knowledge.
- Helpful topics.
- Parallel learning opportunities.
- Possible learning routes.

### Output
A transparent and navigable pathway, with alternative routes where appropriate.

## 6. Function 3 — Connect

**Question:** How does mathematics connect to science, technology and the wider world?

### Objective
Reveal relationships between mathematical concepts and real-world disciplines, problems and applications.

### Core Domains
- Physics and natural sciences.
- Engineering and technology.
- Computing, data and artificial intelligence.
- Economics, finance and business.
- Biology, medicine and health.
- Social sciences.
- Interdisciplinary research.

### Core Features
- Cross-domain knowledge maps.
- Application examples.
- Shared mathematical foundations.
- Related concepts across disciplines.
- Links to external research and learning resources.
- Contextual explanations of why a connection matters.

### Expected User Experience
A user selects a mathematical topic or an external discipline. MKA shows relevant mathematical concepts, how they are used and which other areas of knowledge they connect to.

### Output
An understandable map of mathematical relationships across disciplines.

## 7. Function 4 — Explore

**Question:** What specialisations can I pursue using mathematics?

### Objective
Help users discover directions for further study, application and professional development.

### Core Structure
MKA connects this function to the six FRMF Layer C specialisation families:
1. Mathematical Sciences.
2. Computing, Data & AI.
3. Engineering & Technology.
4. Physical & Natural Sciences.
5. Economics, Finance & Business.
6. Health, Life & Social Sciences.

### Core Features
- Specialisation family maps.
- Subfield exploration.
- Mathematical prerequisite profiles.
- Related disciplines.
- Example applications.
- External programme and institutional resources.
- Alternative pathways.

### Expected User Experience
A user selects an area of interest. MKA shows:
- What the field investigates.
- How mathematics is used.
- Which mathematical domains are relevant.
- Which foundational topics may be needed.
- What further areas the user could explore.
- Relevant external learning and institutional resources, where appropriate.

### Output
A structured overview of possible mathematical specialisation directions.

MKA should inform exploration, not make career decisions for users.

## 8. Function 5 — Discover

**Question:** How can I reach research and create new knowledge?

### Objective
Introduce users to mathematical research, inquiry and innovation.

### Core Structure
This function connects to FRMF Layer D:
- Mathematical Inquiry.
- Mathematical Discovery.
- Mathematical Research.
- Computational & Experimental Mathematics.
- Mathematical Innovation.
- Interdisciplinary Contribution.

### Core Features
- Advanced mathematical topic maps.
- Research area introductions.
- Open-question exploration where appropriately sourced.
- Research methodology pathways.
- Links to research papers and repositories.
- Computational and experimental tools.
- Interdisciplinary research examples.
- Research institutions and communities.

### Expected User Experience
A user selects an advanced topic or research area. MKA helps them understand:
1. The established mathematical foundations.
2. The relevant advanced concepts.
3. The connected research domains.
4. The methods used in the field.
5. The available research resources.
6. Potential directions for further investigation.

### Output
An entry point into mathematical research and discovery.

MKA should distinguish established results, open problems, conjectures, hypotheses and speculative ideas.

It must not imply that every advanced topic contains an accessible open problem or that every learner is expected to conduct research.

## 9. Relationship with the Seven Horizons

The five navigation functions operate across the seven MKA horizons.

| Horizon | Primary navigation opportunities |
|---|---|
| H1 — Curiosity & Mathematical Literacy | Locate, Connect, Explore |
| H2 — Core Foundations | Locate, Navigate |
| H3 — Core Mathematical Structures | Locate, Navigate, Connect |
| H4 — Major Mathematical Domains | Locate, Navigate, Connect, Explore |
| H5 — Advanced Mathematics | Navigate, Connect, Explore, Discover |
| H6 — Specialisation & Integration | Connect, Explore, Discover |
| H7 — Research Frontiers | Discover, Connect, Explore |

This table indicates likely navigation emphasis, not exclusive access. Every function may be relevant at multiple horizons.

Horizons organise knowledge exploration by depth and scope. Mathematics Knowledge Atlas V1 is the authoritative source for their names, scope and interpretation. This document describes how the horizons inform navigation; they are not age categories or compulsory learning stages.

## 10. Relationship with FRMF Layers

| Navigation function | Main FRMF connection |
|---|---|
| Locate | Layer A |
| Navigate | Layer A, supported by Layer B competencies |
| Connect | Layer A and Layer C |
| Explore | Layer C |
| Discover | Layer D |

These relationships are indicative. The functions can cross multiple layers, and no function creates a new FRMF layer. Project Charter V1 and Project Architecture V1 remain authoritative for FRMF ownership boundaries and MKA's responsibilities at each interface.

## 11. Personal Learning Journey

MKA may provide an optional personal journey experience.

A personal journey can include:
- Topics the user has explored.
- Topics the user identifies as familiar.
- Topics the user wants to understand.
- Selected learning goals.
- Suggested prerequisite pathways.
- Saved external resources.
- Areas of interest.
- Potential next steps.

The system should distinguish:
- User-declared knowledge.
- Knowledge demonstrated through assessment.
- System-generated recommendations.
- Inferred or uncertain information.

A user's self-reported knowledge should not be treated as verified mastery.

Personalisation should remain transparent and under user control.

## 12. Recommended Page Architecture

### 12.1 Atlas Home
- Introduction to the mathematical landscape.
- Global knowledge map.
- Five navigation entry points.
- Search and discovery.

### 12.2 Knowledge Domain Page
- Domain overview.
- Subdomains.
- Important concepts.
- Relationships.
- Related horizons.
- External resources.

### 12.3 Knowledge Node Page
- Concept or topic description.
- Position in the taxonomy.
- Related concepts.
- Prerequisite relationships.
- Learning pathways.
- Cross-domain connections.
- References and review status.

### 12.4 Learning Pathway Page
- Target knowledge or goal.
- Prerequisite map.
- Suggested sequence.
- Alternative routes.
- Supporting resources.

### 12.5 Specialisation Page
- Specialisation family.
- Subfields.
- Mathematical foundations.
- Applications.
- Related knowledge nodes.
- External resources.

### 12.6 Research Frontier Page
- Research domain.
- Established foundations.
- Related advanced concepts.
- Research methods.
- Relevant publications and resources.
- Open questions where verified.

## 13. Navigation and Search Principles

MKA should support:
- Hierarchical browsing.
- Concept-based search.
- Relationship-based navigation.
- Cross-domain exploration.
- Goal-based exploration.
- Search by mathematical term, topic or field.
- Clear movement between overview and detailed pages.

Search results should identify the type and context of each result.

A concept, learning resource, research paper and institution should not be presented as equivalent kinds of results.

## 14. External Resource Integration

External resources should appear in the context of the user's exploration.

Examples:
- A foundational topic may link to introductory learning materials.
- An advanced topic may link to specialist references.
- A specialisation page may link to university programmes and professional resources.
- A research page may link to publications and research repositories.

All external resources must follow the MKA Knowledge Ecosystem and Linking Policy, which is the authoritative source for resource metadata, status, attribution, licensing considerations and partnership transparency.

Links must not imply formal partnerships or endorsements unless explicitly confirmed.

## 15. Development Priorities

### V1 — Foundation Navigation
- Atlas home and global knowledge map.
- Knowledge domain and node pages.
- Basic Locate experience.
- Basic Navigate experience.
- Prerequisite relationship display.
- Search and hierarchical browsing.

### V2 — Cross-Domain Exploration
- Connect experience.
- Specialisation exploration.
- Cross-domain knowledge maps.
- External resource integration.
- Improved learning pathway navigation.

### V3 — Research and Personal Discovery
- Discover experience.
- Research frontier navigation.
- Personal learning journey.
- Goal-based navigation.
- More advanced exploration and recommendation capabilities.

The sequence is a recommended product development plan. It does not constrain the user's freedom to explore the atlas.

## 16. Success Indicators

Potential measures include:
- Users can locate a selected topic.
- Users can identify relevant prerequisites.
- Users can understand why a topic connects to another domain.
- Users can discover a relevant specialisation.
- Users can find appropriate research resources.
- Users can navigate between overview and detailed knowledge.
- Users can identify useful next steps without being forced into a single route.

Evaluation should combine usability evidence, user feedback, content quality and navigation effectiveness.

Page views and clicks alone are insufficient evidence of learning or discovery.

## 17. Governance

This model is the authoritative source for MKA's five user-facing navigation functions, entry points, journey logic and page architecture. It does not redefine the internal knowledge model, prerequisite relationship definitions, Seven Horizons or FRMF layer ownership, which are governed by Project Architecture V1, Mathematics Knowledge Atlas V1 and Project Charter V1 respectively.

It does not change:
- The four-layer FRMF architecture.
- The seven MKA horizons.
- The authoritative knowledge taxonomy.
- The prerequisite relationship conventions.
- The scope of the six Layer C specialisation families.
- The scope of FRMF Layer D.

Changes to the core navigation model require project-owner review.

New features should be assessed against the five existing navigation functions before additional core functions are introduced.

---

**End of Document**
