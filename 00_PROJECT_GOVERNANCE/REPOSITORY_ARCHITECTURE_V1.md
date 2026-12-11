# Repository Architecture V1

**Repository:** [lemonh-dev/future-ready-mathematics-framework](https://github.com/lemonh-dev/future-ready-mathematics-framework)  
**Document ID:** MKA-GOV-REPO-001  
**Version:** V1.0  
**Status:** Approved — Baseline V1  
**Authority:** Project repository governance  
**Effective scope:** Repository structure, document ownership, naming, lifecycle and cross-folder relationships

---

## 1. Purpose

This document establishes the unified operating architecture for the `future-ready-mathematics-framework` repository.

It defines:
- the responsibility and boundaries of each top-level folder;
- where new documents and project workstreams belong;
- how knowledge, curriculum, teaching, assessment and publication materials connect;
- naming, versioning, status and change-control conventions;
- how GitHub and Google Drive are used without creating competing authorities.

This is the repository's operational architecture. It complements, and does not replace, the educational four-layer model in [Project Architecture](PROJECT_ARCHITECTURE.md).

## 2. Repository identity and governing model

The repository is the version-controlled knowledge base and development workspace for the **FUTURE-READY MATHEMATICS FRAMEWORK (FRMF)** and its child project **Mathematics Knowledge Atlas (MKA)**.

The project combines two complementary views:

1. **Educational knowledge architecture:** what mathematics learners encounter and how knowledge, competencies, specialisations and inquiry connect.
2. **Operational repository architecture:** how the project stores, develops, reviews and publishes its materials.

The educational model remains:
- **Layer A — Mathematical Knowledge / Curriculum**
- **Layer B — Mathematical Competencies (FRMC)**
- **Layer C — Mathematical Specialisation**
- **Layer D — Mathematical Research & Innovation**

The four layers are not four repository folders, age bands or compulsory linear stages. Their current definitions and integrity rules remain governed by `00_PROJECT_GOVERNANCE/PROJECT_ARCHITECTURE.md`.

The Mathematics Knowledge Atlas is a cross-layer navigation map, not a replacement for official curriculum sources.

## 3. Top-level repository structure

The following structure is the approved target architecture for V1. It preserves the existing numbered modules and adds Public Launch as the next workstream. Existing paths are not to be renamed or moved merely to make the tree look uniform.

```text
future-ready-mathematics-framework/
│
├── README.md
│
├── 00_PROJECT_GOVERNANCE/
│   ├── PROJECT_ARCHITECTURE.md
│   ├── EDUCATIONAL_MISSION_AND_DESIGN_PRINCIPLES.md
│   ├── REPOSITORY_ARCHITECTURE_V1.md
│   ├── project policies, source register and change records
│   └── project-level templates and indexes
│
├── 01_CURRICULUM/                         # Layer A (Cambridge Pathway 5 stages)
│   ├── shared/                            # (actual folder: 00_SHARED_FRAMEWORK)
│   ├── Cambridge_Early_Years/             # (actual folder: 00_EARLY_YEARS, Age 3+)
│   ├── Cambridge_Primary/                 # (actual folder: 01_PRIMARY, Age 5+)
│   ├── Cambridge_Lower_Secondary/         # (actual folder: 02_LOWER_SECONDARY, Age 11+)
│   ├── Cambridge_IGCSE/                   # (actual folder: 03_IGCSE — Upper Secondary: IGCSE & O Level, Age 14+)
│   └── Cambridge_AS_A_LEVEL/              # (actual folder: 04_AS_A_LEVEL — Cambridge Advanced: AS & A Level, Age 16+)
│
├── 02_FUTURE_READY_FRAMEWORK/             # Layer B / FRMC
│   ├── competencies/
│   ├── curriculum_mapping/
│   ├── learning_activities/
│   ├── assessment/
│   └── pilot_and_evaluation/
│
├── 03_PEDAGOGY/
│   ├── teaching_strategies/
│   ├── lesson_design/
│   ├── differentiation/
│   └── misconceptions_and_intervention/
│
├── 04_QUESTION_BANK/
│   ├── by_qualification/
│   ├── by_topic/
│   ├── diagnostic/
│   ├── reasoning_and_problem_solving/
│   └── exam_style/
│
├── 05_ASSESSMENT/
│   ├── assessment_design/
│   ├── marking_guidance/
│   ├── rubrics/
│   └── results_analysis/
│
├── 06_RESOURCES/
│   ├── worksheets/
│   ├── presentations/
│   ├── homework_and_revision/
│   └── resource_catalogue/
│
├── 07_TEACHER_WORKSPACE/
│   ├── planning/
│   ├── reflection/
│   └── action_tracking/
│
├── 08_AI_WORKFLOWS/
│   ├── prompts/
│   ├── procedures/
│   └── evaluation/
│
├── 09_SPECIALISATION_PATHWAYS/            # Layer C
│   ├── six_specialisation_families/
│   ├── prerequisite_matrices/
│   └── pathway_examples/
│
├── 10_MATHEMATICAL_RESEARCH_AND_INNOVATION/ # Layer D
│   ├── inquiry/
│   ├── discovery/
│   ├── research/
│   ├── computational_experimentation/
│   └── interdisciplinary_contribution/
│
├── 11_MATHEMATICS_KNOWLEDGE_ATLAS/        # Cross-layer knowledge map
│   ├── 01_CORE_KNOWLEDGE_AND_PREREQUISITES/
│   ├── domains_and_branches/
│   ├── relationships_and_dependencies/
│   └── navigation_and_pathways/
│
└── 12_PUBLIC_LAUNCH/                      # Public-facing publication workstream
    ├── README.md
    ├── 00_STRATEGY/
    ├── 01_PUBLICATION_GOVERNANCE/
    ├── 02_INFORMATION_ARCHITECTURE/
    ├── 03_WEBSITE_ARCHITECTURE/
    └── 04_EXECUTION/
```

**Important:** The nested paths above define the target organisation for new and progressively reorganised materials. They do not assert that every nested directory already exists or that every proposed content item has been completed. Git tracks files, not empty folders; create a nested folder when its first approved file is ready.

## 4. Folder ownership and placement rules

| Folder | Owns | Does not own |
|---|---|---|
| `00_PROJECT_GOVERNANCE` | Mission, project architecture, repository rules, source policy, document control and cross-project decisions | Topic teaching content or individual public web pages |
| `01_CURRICULUM` | Official syllabus sources, qualification mapping, learning objectives, curriculum progression and source-linked prerequisites | Project-designed FRMC competencies or public website navigation |
| `02_FUTURE_READY_FRAMEWORK` | Layer B competencies, integration with verified Layer A objectives, learning activities, pilot and evaluation | A parallel or substitute Cambridge syllabus |
| `03_PEDAGOGY` | Teaching methods, lesson design, differentiation, misconception response and intervention approaches | Official curriculum source files or question-bank ownership |
| `04_QUESTION_BANK` | Reusable questions and question sets, classified by purpose, topic and demand | Assessment policy and official mark schemes unless stored as source evidence with provenance |
| `05_ASSESSMENT` | Assessment design, marking guidance, rubrics, analysis and feedback frameworks | Unverified claims about official Cambridge marks or grade boundaries |
| `06_RESOURCES` | Reusable teaching and learning artefacts and their catalogue | The authoritative syllabus or knowledge taxonomy |
| `07_TEACHER_WORKSPACE` | Working plans, reflections, operational notes and action tracking | Publicly published knowledge or official source records |
| `08_AI_WORKFLOWS` | Prompt library, repeatable AI procedures, evaluation and safe-use instructions | The underlying authoritative mathematical or curriculum content |
| `09_SPECIALISATION_PATHWAYS` | Layer C specialist families, mathematical prerequisites and exploratory routes | Institution-specific admissions rules unless independently sourced and dated |
| `10_MATHEMATICAL_RESEARCH_AND_INNOVATION` | Layer D inquiry, research, computational experimentation and interdisciplinary contribution | Claims of proof, global novelty or validated impact without evidence |
| `11_MATHEMATICS_KNOWLEDGE_ATLAS` | Cross-layer mathematical knowledge map, domain structure, relationships, dependency records and navigation | Qualification-specific official curriculum records |
| `12_PUBLIC_LAUNCH` | Public Launch strategy, publication governance, information architecture, website structure, release planning and public launch backlog | A second copy of the canonical mathematical knowledge content |

### Placement decision rule

Place a document according to the **primary thing it governs**, not every topic it mentions.

- A mathematical topic definition or dependency belongs in the Atlas / knowledge area.
- An official Cambridge learning objective belongs in Curriculum, with qualification and source version.
- A teaching approach belongs in Pedagogy.
- A reusable problem belongs in Question Bank.
- An assessment instrument or marking framework belongs in Assessment.
- A public presentation or release specification belongs in Public Launch.
- A cross-project rule belongs in Project Governance.

Use links and references to connect related material. Do not duplicate full documents across folders merely because several modules use them.

## 5. Relationship between the Atlas and Public Launch

The two areas have different responsibilities:

- **11_MATHEMATICS_KNOWLEDGE_ATLAS** maintains the mathematical knowledge model: topics, branches, concepts, relationships, prerequisites and routes through mathematical ideas.
- **12_PUBLIC_LAUNCH** governs how selected, reviewed knowledge is presented and released to public audiences: information architecture, publication standards, website sitemap, launch sequencing and feedback.

Public Launch is therefore a publication workstream built on the knowledge base. It is not a separate mathematical taxonomy and must not become a competing source of mathematical truth.

The website should present and navigate maintained knowledge rather than manually maintain a second, disconnected copy.

## 6. Document naming and metadata

### 6.1 Folder naming

- Keep the two-digit numeric prefix for top-level folders.
- Use uppercase snake case for top-level folder names.
- Use descriptive, stable names; do not encode temporary dates or personal names in folder paths.
- Do not renumber existing top-level folders without an approved migration plan.

### 6.2 File naming

Use descriptive names that are searchable and stable.

Recommended conventions:
- Governance standards: `UPPER_SNAKE_CASE.md`
- Knowledge and resource documents: `Descriptive_Name_V1.md`
- Versioned registers/matrices: `Descriptive_Register_V1.md` or `Descriptive_Matrix_V1.md`
- Index files: `README.md`

Use underscores rather than spaces. Use `V1`, `V2` etc. for controlled document versions, not for every minor edit. Preserve existing file names until a rename provides clear value and all inbound links can be updated.

### 6.3 Required metadata

Substantive controlled documents should include, where applicable:

- Title
- Document ID (for governed standards, registers and major deliverables)
- Version
- Status
- Owner or responsible module
- Last updated date
- Source / authority
- Related documents

Do not invent an official source, owner approval or validation status.

## 7. Status and lifecycle

Use these controlled statuses consistently:

| Status | Meaning |
|---|---|
| Draft | Work in progress; not ready for formal review |
| Proposed | Complete enough for consideration; not approved |
| In Review | Under an identified review |
| Approved | Accepted by the project owner / authorised reviewer |
| Published | Released to the intended audience |
| Superseded | Replaced by a later approved version |
| Archived | Retained for history; not current for use |

A document can be Approved internally without being Published publicly. A folder's existence does not imply that its contents are complete, reviewed or validated.

## 8. Source authority and integrity

Preserve the project's source hierarchy:

1. Official syllabus / curriculum documents supplied for the relevant qualification and version.
2. Official examination materials and mark schemes.
3. Teacher or school curriculum documentation.
4. Verified project mappings and approved project frameworks.
5. Established mathematical knowledge and pedagogical research.
6. AI-generated recommendations and inference.

Apply the hierarchy within its proper scope. A project-designed framework does not override an official syllabus; an official syllabus does not automatically validate a project-designed learning progression.

Every qualification-specific claim must identify the relevant qualification and source version. Distinguish official content, project-designed models, teacher-created resources, AI recommendations and inference.

## 9. GitHub and Google Drive operating model

### 9.1 GitHub repository

GitHub is the version-controlled development environment for the repository:
- source files and structured knowledge documents;
- reviewable changes and commit history;
- issue/backlog tracking where used;
- links between related project artefacts.

The repository's default branch should contain the current accepted working baseline. Proposed structural or substantive changes should be reviewed before merging.

### 9.2 Google Drive — Public Launch V1 official archive

The project owner has designated the supplied Google Drive folder as the **official storage location for the approved Public Launch V1 document pack**.

For that specific release:
- Google Drive holds the official approved/archive copy.
- GitHub holds the version-controlled working copy and change history.
- A GitHub draft or commit does not, by itself, mean the Drive release has been updated.
- After approval, synchronise the final files to Drive and record the release/version and sync date in the release record.
- If the Drive-approved V1 and an unapproved GitHub working copy differ, the Drive copy remains the official V1 release until a new release is approved and synchronised.

This is a scoped rule for the Public Launch V1 pack. It does not make Google Drive the authority for all mathematical knowledge or all repository content.

### 9.3 Avoiding conflicting copies

- Maintain one editable working source per document.
- Do not independently edit the Drive archive and GitHub working copy in parallel.
- Make changes in the working source, review them, approve them, then synchronise the release copy.
- Record unresolved differences rather than silently choosing or merging content.

## 10. Change control and repository maintenance

For a structural or cross-module change, record:
1. reason and intended outcome;
2. affected folders and documents;
3. source or evidence supporting the change;
4. impact on links, dependencies and downstream resources;
5. review and approval status;
6. migration and rollback approach if files are moved or renamed.

### Rules

- Prefer additive, low-risk changes over broad moves.
- Do not move or rename existing files solely for visual consistency.
- Before a rename, search and update internal links.
- Keep historical versions when needed for traceability; mark them Superseded or Archived.
- Do not mark a mapping, framework or assessment tool Validated without evidence and an identified validation process.
- Review the top-level architecture when a new permanent project responsibility cannot reasonably fit an existing module.

## 11. Initial implementation sequence

| Order | Action | Acceptance condition |
|---|---|---|
| 1 | Add this architecture document under Project Governance | One repository-level reference defines folder ownership and conventions |
| 2 | Link this document from the root README | A contributor can find the architecture from the repository landing page |
| 3 | Add the Public Launch index under `12_PUBLIC_LAUNCH` | The workstream has a clear entry point and scope |
| 4 | Place the existing Public Launch V1 deliverables in their designated subfolders | No duplicate or ambiguous canonical working copies |
| 5 | Update cross-links and record the Drive synchronisation | GitHub and the official Drive release can be reconciled |
| 6 | Apply the conventions to new documents first; migrate legacy files only when touched | Structure improves without unnecessary repository churn |

## 12. Definition of done for V1

Repository Architecture V1 is ready for approval when:
- the top-level folder responsibilities are unambiguous;
- the distinction between Layers A–D and repository folders is explicit;
- the Atlas and Public Launch have separate, connected responsibilities;
- source authority and document status are clear;
- GitHub and Drive roles are defined without competing release authority;
- the root README links to this document;
- no existing content has been silently moved, deleted or reclassified.

---

**Change note:** V1 establishes a consistent target architecture while preserving the repository's existing top-level modules. It is not a claim that every proposed subfolder or deliverable already exists.
