# Public Website Sitemap V1

## FUTURE-READY MATHEMATICS FRAMEWORK

**Document ID:** FRMF-PUB-SITE-001  
**Version:** V1.0  
**Status:** Approved — Baseline V1  
**Purpose:** Public website structure and navigation specification  
**Related documents:** Public Information Architecture V1; Public Publication Standards V1

---

## 1. Website purpose

The website is the primary public entry point to the FRMF Open Knowledge platform.

It should help a first-time visitor answer three questions quickly:

1. What does mathematics contain?
2. What can I explore here?
3. Where can I begin or continue?

The website is a presentation and navigation layer over the project's maintained knowledge sources. It should not become a separate, manually duplicated knowledge repository.

## 2. Primary navigation

```text
HOME
MATHEMATICS ATLAS
LEARN MATHEMATICS
SPECIALISATIONS
MATHEMATICS IN THE WORLD
OPEN KNOWLEDGE
```

Recommended persistent elements:
- search;
- clear site identity;
- language selector only when more than one language is actually supported;
- mobile navigation;
- footer with About, standards, licence, contact/feedback and version information.

## 3. Sitemap tree

```text
/
├── Home
│   ├── Explore the Atlas
│   ├── Start Learning
│   ├── Explore Applications
│   ├── Explore Specialisations
│   └── Latest Publications
│
├── /mathematics-atlas
│   ├── Overview
│   ├── Major Branches
│   │   └── [Branch]
│   │       └── [Field or Topic]
│   ├── Knowledge Connections
│   └── Advanced Areas
│
├── /learn-mathematics
│   ├── Core Mathematical Knowledge
│   ├── Topics
│   │   └── [Topic]
│   ├── Prerequisite Navigation
│   ├── Learning Pathways
│   │   └── [Pathway]
│   └── Learning Resources
│
├── /specialisations
│   ├── Overview
│   ├── Six Specialisation Families
│   │   └── [Specialisation Family]
│   ├── Prerequisite Matrix
│   └── Advanced and Research Directions
│
├── /mathematics-in-the-world
│   ├── Physics
│   ├── Engineering
│   ├── Computer Science
│   ├── Artificial Intelligence
│   ├── Statistics and Data Science
│   ├── Economics
│   └── Biology and Other Sciences
│
├── /open-knowledge
│   ├── About the Framework
│   ├── Publication Standards
│   ├── Sources and References
│   ├── Licensing and Attribution
│   ├── Contribution Guidelines
│   ├── Corrections and Feedback
│   └── Version History
│
└── /search
```

Bracketed paths are content templates, not pages that must exist at launch. Publish a route only when it has meaningful content or a clearly labelled development status.

## 4. Page specifications

### 4.1 Home `/`

**Primary goal:** orient and direct.

Recommended sections:
1. Hero: "Explore the World of Mathematics".
2. Short explanation: mathematics as a connected world of ideas.
3. Primary call to action: Explore the Mathematics Atlas.
4. Three discovery routes: Discover, Learn, Explore Further.
5. Mathematics in the World.
6. Featured discovery question or topic.
7. Latest published knowledge.
8. Open Knowledge principles and footer links.

Avoid:
- long institutional history above the fold;
- too many competing calls to action;
- unreviewed content presented as featured knowledge.

### 4.2 Atlas overview `/mathematics-atlas`

**Primary goal:** show the structure of mathematical knowledge.

Required elements:
- concise introduction;
- top-level branch map;
- expandable or linked hierarchy;
- topic descriptions;
- related topics and prerequisite indicators where supported;
- route to Core Knowledge and Specialisations.

### 4.3 Branch page `/mathematics-atlas/[branch]`

**Primary goal:** explain a branch and expose its internal structure.

Suggested elements:
- branch overview;
- major fields and topics;
- central questions and ideas;
- relationships to other branches;
- applications;
- foundational and advanced entry points.

### 4.4 Topic page `/learn-mathematics/topics/[topic]`

**Primary goal:** help a visitor understand and navigate a topic.

Use the topic-page standard:
- What is it?
- Why does it matter?
- Core ideas and notation.
- Prerequisites.
- Examples or explanations.
- Connections.
- What to explore next?
- Sources and metadata.

### 4.5 Core knowledge page `/learn-mathematics/core-knowledge`

**Primary goal:** provide a navigable overview of core mathematical knowledge.

Show:
- knowledge areas;
- links to topic pages;
- dependency and prerequisite relationships where reviewed;
- routes toward advanced fields.

### 4.6 Prerequisite navigation `/learn-mathematics/prerequisites`

**Primary goal:** help visitors understand what knowledge supports a target topic.

For each relationship, show:
- source topic;
- target topic;
- relationship type;
- essential/recommended/context-dependent status where known;
- explanation or evidence;
- alternative entry routes where appropriate.

### 4.7 Learning pathway page `/learn-mathematics/pathways/[pathway]`

**Primary goal:** organise a possible learning route toward a stated goal.

Show:
- intended goal;
- assumed starting knowledge;
- ordered topics;
- why each step is included;
- optional branches;
- links to explanations and resources;
- limitations and review status.

Do not imply that a pathway is the only valid route.

### 4.8 Specialisations overview `/specialisations`

**Primary goal:** make advanced mathematical directions discoverable.

Show the six approved families, short descriptions, representative fields and links to the prerequisite matrix. Use the approved family names and definitions from the project's corresponding knowledge artefact.

### 4.9 Specialisation page `/specialisations/[family]`

Show:
- family scope;
- constituent fields;
- central questions;
- core mathematical foundations;
- links to the prerequisite matrix;
- connections to other disciplines;
- selected advanced directions.

### 4.10 Mathematics in the World page

Show:
- a motivating question or real-world problem;
- the relevant domain context;
- mathematical concepts involved;
- links to prerequisite topics;
- references and caveats.

Do not reduce a complex discipline to a single formula or branch.

### 4.11 Open Knowledge pages

These pages establish public trust:
- About explains mission, scope and governance.
- Publication Standards explains how content is checked.
- Sources and References explains citation practice.
- Licensing explains what users may reuse.
- Contribution Guidelines explains how to submit improvements.
- Corrections and Feedback provides a reporting route.
- Version History records material changes.

## 5. Footer specification

Recommended footer groups:

**Explore**
- Mathematics Atlas
- Learn Mathematics
- Specialisations
- Mathematics in the World

**About**
- About the Framework
- Open Knowledge Principles
- Publication Standards

**Participate**
- Contributions
- Corrections and Feedback

**Legal and records**
- Licensing and Attribution
- Sources
- Version History

Include project identity, current site/content version where applicable, and a contact route only when one is established.

## 6. URL and naming conventions

Recommended:
- lowercase paths;
- hyphen-separated words;
- stable URLs;
- human-readable topic slugs;
- avoid embedding version numbers in URLs unless a version-specific archive is intended.

Examples:
- `/mathematics-atlas`
- `/learn-mathematics/topics/linear-algebra`
- `/specialisations`
- `/open-knowledge/publication-standards`

When a page is renamed, preserve a redirect where the platform supports it.

## 7. Minimum viable website for Public Launch V1

Required pages:
1. Home.
2. Mathematics Atlas overview.
3. Major branch or topic pages sufficient to make the Atlas usable.
4. Core Mathematical Knowledge overview.
5. Initial prerequisite navigation.
6. About the Framework.
7. Publication Standards.
8. Sources, licensing and version information.

The initial site does not require:
- accounts;
- user dashboards;
- course enrolment;
- discussion forums;
- AI tutor;
- complex graph engine;
- full research database.

## 8. Content-to-site mapping

| Public knowledge product | Website destination |
|---|---|
| Mathematics Knowledge Atlas V1 | Mathematics Atlas |
| Mathematical Core Knowledge & Prerequisite Map V1 | Learn Mathematics / Core Knowledge |
| Mathematical Prerequisite Dependency Register V1 | Prerequisite Navigation |
| Six Specialisation Families V1 | Specialisations |
| Specialisation Prerequisite Matrix V1 | Specialisations / Prerequisite Matrix |
| Public Publication Standards V1 | Open Knowledge / Publication Standards |

## 9. Navigation and usability acceptance criteria

- A first-time visitor can reach the Atlas from the homepage in one clear action.
- Primary navigation labels are understandable without project-specific knowledge.
- Topic pages link to relevant prerequisites and related topics where known.
- Visitors can return to the parent branch or Atlas.
- Pages work on common mobile and desktop screen sizes.
- No placeholder page is presented as a completed resource.
- Published and in-development content are visibly distinguished.
- Search, where implemented, returns relevant pages and indicates content status.

## 10. Implementation notes

The sitemap is platform-neutral. Select a publishing platform only after checking:
- Markdown support and content portability;
- navigation and search;
- responsive design and accessibility;
- version control or reliable export;
- hosting and domain costs;
- ability to maintain redirects and backups;
- licensing and analytics options.

Use a single source of truth for substantive content. The website should render or reference controlled source documents rather than become a parallel source of truth.

---

**End of document**
