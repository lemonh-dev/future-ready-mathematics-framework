# Public Publication Standards V1

## FUTURE-READY MATHEMATICS FRAMEWORK

**Document ID:** FRMF-PUB-STD-001  
**Version:** V1.0  
**Status:** Approved — Baseline V1  
**Owner:** FUTURE-READY MATHEMATICS FRAMEWORK  
**Applies to:** Public articles, maps, learning pathways, diagrams, downloadable resources and other published content

---

## 1. Purpose

This standard defines the minimum requirements for publishing and maintaining public knowledge under the Open Knowledge model.

Its purpose is to make content:
- mathematically reliable;
- understandable to its intended audience;
- traceable to sources;
- transparent about its maturity and limitations;
- reusable within clearly stated licence conditions;
- maintainable through version control.

This is a project publication standard. It is not an external accreditation or a claim of formal peer review.

## 2. Publication principles

1. **Accuracy before appearance:** visual polish must never conceal mathematical errors.
2. **Source transparency:** readers must be able to distinguish established knowledge, sourced claims and project interpretation.
3. **Progressive accessibility:** explain ideas at an appropriate depth without weakening mathematical meaning.
4. **Explicit uncertainty:** unresolved or context-dependent points must be labelled.
5. **Version integrity:** public documents must have stable identifiers and visible change histories.
6. **Responsible openness:** publish only material the project has the right to share.
7. **Correctability:** provide a clear route for reporting errors and proposing improvements.

## 3. Content classification

Every substantial publication should identify the nature of its content where relevant.

| Classification | Meaning | Publication treatment |
|---|---|---|
| Established mathematical knowledge | Definitions, results or methods accepted in the relevant mathematical context | State precisely; provide references where useful |
| Official curriculum or standard | Content taken from an identified official curriculum or standards source | Name the authority, document and applicable version |
| Referenced research or external claim | Claim based on a paper, book, institution or other external source | Cite the source and avoid overstating its conclusion |
| Framework interpretation | The project's organisation, taxonomy or explanation of knowledge | Label as the framework's proposed or adopted structure |
| Teacher-created learning resource | Original explanation, example, exercise or teaching material | Label as project-created; check solutions and attribution |
| Proposal or unverified content | Material awaiting sufficient review or evidence | Keep out of Published status; label clearly if exposed publicly |

A page may contain more than one classification. Do not imply that a project-created map is an official universal taxonomy of mathematics.

## 4. Publication status

Use the following controlled statuses.

| Status | Definition | Public visibility |
|---|---|---|
| Proposed | Suggested content or structure not yet approved for publication | Normally internal; may be shown in a roadmap as proposed |
| In Development | Being drafted or assembled | May be listed in a development roadmap; not presented as completed knowledge |
| In Review | Under mathematical, source or editorial review | Optional preview with a clear warning; not a final publication |
| Published | Passed the required checks and approved for public release | Public |
| Superseded | Replaced by a newer version or publication | Retain where useful for history; link to current version |

Do not use `Reviewed` as a general status unless the project defines exactly what review occurred and records it. A Published item should retain its review record.

## 5. Required metadata

Each substantial public document must include:

| Field | Requirement |
|---|---|
| Document ID | Stable unique identifier |
| Title | Clear and descriptive |
| Version | Explicit version number |
| Status | One of the controlled statuses |
| Scope | What is and is not covered |
| Sources | References actually consulted |
| Last Updated | Date of latest substantive update |
| Related Topics | Links or identifiers to related content |
| Prerequisites | Required/recommended background, if applicable |
| Next Learning Steps | Suggested onward exploration, if applicable |
| Author/Creator | Person or project attribution as appropriate |
| Licence | Exact licence or rights statement |
| Review Record | Review type, date and reviewer/role where recorded |

For short posts or media items, a reduced metadata display may be used, but the underlying record should preserve applicable rights, source and version information.

## 6. Mathematical quality requirements

Before publication, check the content appropriate to its scope.

### 6.1 Definitions and statements

- Definitions use precise and consistent terminology.
- Conditions and assumptions are stated.
- Theorems and results are not stated more broadly than justified.
- Notation is defined and used consistently.
- Distinctions between examples, conjectures and proven results are preserved.

### 6.2 Derivations and proofs

- Each inference follows from the preceding steps.
- Required assumptions and domains are explicit.
- Edge cases and exceptional values are considered where relevant.
- A numerical example is not presented as proof of a general statement.
- Proof sketches are labelled as such.

### 6.3 Calculations and examples

- Arithmetic and algebra are checked.
- Exact and approximate values are distinguished.
- Units and rounding are stated where relevant.
- Diagrams, graphs, axes, labels and scales match the text.
- Worked solutions match the published questions.

### 6.4 Maps and prerequisite claims

- Node names and hierarchy are consistent with the approved taxonomy.
- Prerequisite edges are distinguished from related-topic links.
- Essential, recommended and context-dependent prerequisites are not conflated.
- No claim is made that one learning sequence is the only valid route unless the mathematics warrants it.

## 7. Accessibility and editorial quality

Content should:
- define specialist terms when first needed;
- introduce notation before relying on it;
- use examples that illuminate the stated idea;
- use headings and short sections for navigation;
- provide descriptive captions or alternatives for meaningful diagrams;
- distinguish introductory explanations from formal treatment;
- avoid unexplained jumps in reasoning;
- avoid presenting simplifications as universally valid statements.

A page can be mathematically advanced and still be accessible through orientation, definitions and navigation.

## 8. Source and citation standard

### 8.1 Source selection

Prefer primary and authoritative sources where appropriate:
- original mathematical publications;
- recognised textbooks and scholarly references;
- official institutional or curriculum documents;
- reputable research institutions and academic publications.

The appropriate source depends on the claim. A basic mathematical definition may not need a citation on every page, while a historical, empirical, institutional or current research claim generally needs a traceable source.

### 8.2 Citation requirements

For each cited source, provide enough information to locate it:
- author or organisation;
- title;
- publication or publisher;
- year or version, where available;
- DOI or stable URL, where available;
- access date for changeable online sources, where relevant.

### 8.3 Source integrity

- Never invent a reference, DOI, quotation or page number.
- Do not cite a source that was not consulted.
- Distinguish a source that supports a definition from one that supports an application or historical claim.
- Identify translations, adaptations and paraphrases where relevant.
- Record unresolved source gaps.

## 9. Licensing, attribution and reuse

Open Knowledge does not mean all material is automatically public domain or freely reusable.

For each content asset, determine:
1. who created it;
2. whether the project owns or has permission to publish it;
3. which licence applies;
4. what attribution is required;
5. whether modifications and redistribution are allowed;
6. whether third-party restrictions apply.

### 9.1 Project-created content

The project may choose an appropriate Creative Commons licence for original text and educational materials. The exact licence must be selected and displayed before publication. Do not assume that the same licence applies to code, datasets, photographs, diagrams and third-party material.

### 9.2 Third-party content

Do not republish protected text, images, diagrams, question sets or other material without a valid legal basis. A citation alone does not automatically grant permission to reproduce it.

### 9.3 Code and data

Use a licence suited to software or data where applicable. Keep code licensing distinct from content licensing.

### 9.4 Public-domain and openly licensed material

Record the source and verify the licence or public-domain status. Preserve required attribution and notices.

## 10. Review workflow

Recommended workflow:

`Draft → Mathematical Review → Source Review → Editorial and Accessibility Review → Rights Check → Publication Approval → Publish`

Not every short update needs a full independent review, but the review depth must match the risk and complexity of the content.

### Review roles

- **Content creator:** prepares content and records sources.
- **Mathematical reviewer:** checks mathematical correctness and scope.
- **Source reviewer:** checks references and attribution.
- **Editorial reviewer:** checks clarity, structure and accessibility.
- **Publication owner:** confirms status, metadata, licence and release.

One person may hold multiple roles in a small project. Where possible, high-impact or technically difficult content should receive an independent second check.

## 11. Corrections and change management

Provide a public route for reporting:
- mathematical errors;
- unclear explanations;
- broken links;
- incorrect metadata;
- attribution or licensing concerns;
- accessibility problems.

Each report should be logged with:
- date received;
- affected document and version;
- issue description;
- severity;
- decision and rationale;
- corrective action;
- date resolved.

For substantive corrections, increment the version and record the change. Do not silently alter a published mathematical statement in a way that changes its meaning.

## 12. Versioning policy

Use semantic-style versioning as a project convention:

- **Major version (2.0):** substantial structural or conceptual change that may invalidate previous references.
- **Minor version (1.1):** significant additions or revisions that preserve the document's overall structure.
- **Patch version (1.0.1):** corrections, clarifications or formatting changes that do not materially alter scope.

This convention is proposed for FRMF and is not an external standard requirement.

Maintain a change log for each substantial publication.

## 13. Publication checklist

Before setting status to Published:

- [ ] Scope and intended depth are clear.
- [ ] Mathematical statements and calculations have been checked.
- [ ] Assumptions, conditions and limitations are visible.
- [ ] Notation and terminology are consistent.
- [ ] Examples, diagrams and answers match.
- [ ] Prerequisite relationships are correctly labelled.
- [ ] Sources are genuine and traceable.
- [ ] External claims are appropriately attributed.
- [ ] Rights and licence are confirmed.
- [ ] Required metadata is complete.
- [ ] Links and navigation work.
- [ ] Accessibility and readability have been checked.
- [ ] Review record and version are recorded.
- [ ] Public status accurately reflects maturity.

## 14. Scope and limitations

This V1 standard defines a minimum publication process. It does not establish:
- formal peer-review status;
- legal advice or a definitive copyright determination;
- universal mathematical consensus for every taxonomy;
- a guarantee that every public resource is suitable for every learner;
- a requirement that all content be independently reviewed by multiple specialists.

Where a rights, mathematical or source question cannot be resolved, hold publication or publish only the parts that can be responsibly supported.

---

**End of document**
