# Public Launch Backlog V1

## FUTURE-READY MATHEMATICS FRAMEWORK

**Document ID:** FRMF-PUB-BKL-001  
**Version:** V1.0  
**Status:** Approved — Baseline V1  
**Planning basis:** Public Launch Strategy V1  
**Delivery model:** Incremental Open Knowledge release  
**Priority rule:** Deliver a trustworthy, usable public knowledge experience before adding advanced platform features.

---

## 1. Purpose

This backlog converts the Public Launch Strategy into an ordered set of work packages, deliverables and acceptance criteria.

It is a proposed execution baseline. It does not imply that any item has started or been completed.

## 2. Delivery principles

1. **Content before platform complexity:** establish the knowledge products and publication rules before investing in advanced features.
2. **One source of truth:** avoid maintaining separate, inconsistent copies of the same content.
3. **Small public releases:** publish coherent V1 products as they pass review.
4. **Quality gates:** mathematical accuracy, source integrity and rights checks are release conditions.
5. **Scope discipline:** defer accounts, AI personalisation, forums and elaborate visualisations until evidence justifies them.
6. **Measure real use:** establish baseline data before setting aggressive growth targets.

## 3. Priority definitions

| Priority | Meaning |
|---|---|
| P0 -- Critical | Required to publish responsibly or unblock the launch |
| P1 -- High | Required for a usable Public Launch V1 |
| P2 -- Medium | Valuable soon after launch; not a launch blocker |
| P3 -- Deferred | Future capability; explicitly outside initial release |

## 4. Workstream overview

| Workstream | Outcome |
|---|---|
| WS1 -- Governance and publication | Reliable rules for status, review, sources, rights and corrections |
| WS2 -- Knowledge products | Initial public mathematics knowledge products |
| WS3 -- Information and navigation | A coherent public structure and usable navigation |
| WS4 -- Website and publishing | A low-maintenance public access point |
| WS5 -- Quality assurance | Release checks and correction handling |
| WS6 -- Measurement and feedback | Evidence about discovery, use and quality |

## 5. Prioritised backlog

### WS1 -- Governance and publication

| ID | Priority | Task | Deliverable | Acceptance criteria | Dependency |
|---|---|---|---|---|---|
| GOV-01 | P0 | Approve public positioning and scope | Approved launch baseline | Open Knowledge and universal audience are explicit; launch scope is bounded | Strategy |
| GOV-02 | P0 | Finalise publication metadata | Metadata template | Required fields and controlled statuses are agreed | GOV-01 |
| GOV-03 | P0 | Finalise publication review process | Review workflow and checklist | Mathematical, source, editorial and rights checks are defined | GOV-01 |
| GOV-04 | P0 | Define licensing and attribution approach | Rights policy | Licence must be confirmed per asset; third-party rights are not assumed | GOV-03 |
| GOV-05 | P1 | Establish correction and feedback process | Issue/report template | Reports can be logged, assessed, resolved and traced | GOV-03 |
| GOV-06 | P1 | Establish versioning and change log | Version convention and log template | Published changes can be traced to a version and date | GOV-02 |

### WS2 -- Knowledge products

| ID | Priority | Task | Deliverable | Acceptance criteria | Dependency |
|---|---|---|---|---|---|
| KNOW-01 | P0 | Review Mathematics Knowledge Atlas V1 scope and structure | Atlas release candidate | Taxonomy is internally consistent; uncertain classifications are labelled | GOV-02, GOV-03 |
| KNOW-02 | P0 | Prepare Atlas overview for public readers | Public Atlas page/document | A new visitor can understand the map and navigate to available branches | KNOW-01 |
| KNOW-03 | P0 | Prepare Core Knowledge overview | Public Core Knowledge page/document | Core areas are described and linked to the Atlas | KNOW-01 |
| KNOW-04 | P1 | Prepare initial prerequisite navigation | Initial prerequisite map/register | Relationship types are explicit; unsupported dependencies are not asserted | KNOW-03 |
| KNOW-05 | P1 | Prepare topic-page starter set | Initial topic pages | Each page meets the topic-page standard and has metadata | KNOW-02, KNOW-03 |
| KNOW-06 | P2 | Publish Mathematical Prerequisite Dependency Register V1 | Public register | Dependencies are traceable and consistently labelled | KNOW-04 |
| KNOW-07 | P2 | Publish Six Specialisation Families V1 | Specialisation overview | Approved six-family taxonomy is used; scope and limitations are clear | Atlas taxonomy |
| KNOW-08 | P2 | Publish Specialisation Prerequisite Matrix V1 | Public matrix | Each family is mapped to prerequisite knowledge with relationship strength explained | KNOW-07, KNOW-06 |
| KNOW-09 | P3 | Add research-frontier profiles | Selected advanced pages | Claims are current enough for their purpose and supported by authoritative sources | KNOW-07 |

### WS3 -- Information and navigation

| ID | Priority | Task | Deliverable | Acceptance criteria | Dependency |
|---|---|---|---|---|---|
| IA-01 | P0 | Approve public information architecture | Public Information Architecture V1 | Top-level areas, content types and navigation paths are agreed | GOV-01 |
| IA-02 | P0 | Approve sitemap | Public Website Sitemap V1 | Launch pages are distinguished from future routes | IA-01 |
| IA-03 | P1 | Define topic and branch page templates | Page templates | Templates support orientation, prerequisites, connections and next steps | IA-01 |
| IA-04 | P1 | Define cross-linking rules | Linking convention | Atlas, topics, prerequisites and pathways link consistently | IA-03 |
| IA-05 | P2 | Define search taxonomy | Search metadata | Topic names, synonyms and content types can be indexed | IA-01 |

### WS4 -- Website and publishing

| ID | Priority | Task | Deliverable | Acceptance criteria | Dependency |
|---|---|---|---|---|---|
| WEB-01 | P0 | Select publishing platform | Platform decision record | Decision considers portability, cost, accessibility, search and maintenance | IA-02 |
| WEB-02 | P1 | Create basic site structure and navigation | Public website shell | Required navigation works on mobile and desktop | WEB-01 |
| WEB-03 | P1 | Publish homepage | Home page | Value proposition and main routes are clear quickly | WEB-02 |
| WEB-04 | P1 | Publish Atlas and Core Knowledge | Public knowledge pages | Content matches approved release documents | KNOW-02, KNOW-03, WEB-02 |
| WEB-05 | P1 | Publish Open Knowledge pages | About, standards, sources and licensing pages | Public rules and rights information are visible | GOV-02 to GOV-06, WEB-02 |
| WEB-06 | P2 | Add search and improved navigation | Search and navigation enhancements | Visitors can find topics and return to parent pages | WEB-04 |
| WEB-07 | P3 | Add interactive knowledge graph | Interactive Atlas | Graph uses reviewed relationship data and remains accessible | KNOW-06, WEB-06 |

### WS5 -- Quality assurance

| ID | Priority | Task | Deliverable | Acceptance criteria | Dependency |
|---|---|---|---|---|---|
| QA-01 | P0 | Create release checklist | Publication checklist | All mandatory checks are explicit | GOV-03 |
| QA-02 | P0 | Review launch content | Review records | Mathematical, source, editorial and rights checks are recorded | KNOW-02 to KNOW-04 |
| QA-03 | P1 | Test navigation and links | Test log | Critical routes and links work; broken links are resolved or labelled | WEB-04, WEB-05 |
| QA-04 | P1 | Test mobile and accessibility basics | Usability test log | Content is readable and navigable on common screen sizes | WEB-02 |
| QA-05 | P1 | Run first-time visitor test | User test findings | Testers can identify what the platform is, explore a topic and find a next step | WEB-03, WEB-04 |
| QA-06 | P2 | Establish periodic content review | Review calendar or policy | Review intervals are defined according to content risk and change rate | GOV-03 |

### WS6 -- Measurement and feedback

| ID | Priority | Task | Deliverable | Acceptance criteria | Dependency |
|---|---|---|---|---|---|
| MEAS-01 | P1 | Define privacy-conscious analytics | Measurement specification | Only necessary metrics are collected; applicable privacy requirements are considered | WEB-01 |
| MEAS-02 | P1 | Establish baseline metrics | Baseline report | Traffic, Atlas use and navigation data are recorded after launch | WEB-04, MEAS-01 |
| MEAS-03 | P1 | Add usefulness feedback | Feedback mechanism | Visitors can report errors and give feedback without unnecessary barriers | GOV-05, WEB-05 |
| MEAS-04 | P2 | Review discovery and learning behaviour | First post-launch review | Findings distinguish observed data from interpretation | MEAS-02 |
| MEAS-05 | P2 | Set measurable improvement targets | Improvement plan | Targets are based on baseline and project capacity | MEAS-04 |

## 6. Release plan

### Release 0 -- Publication readiness

Includes:
- approved positioning and scope;
- information architecture and sitemap;
- publication standards;
- metadata, status and version conventions;
- rights and attribution rules;
- initial release checklist.

**Exit gate:** the project can determine what may be published, how it is checked and how it is maintained.

### Release 1 -- Public Foundation

Includes:
- homepage;
- Mathematics Knowledge Atlas V1;
- Core Knowledge overview;
- initial prerequisite navigation;
- About and Open Knowledge information;
- sources, status and licence information.

**Exit gate:** a first-time visitor can understand the platform, explore a mathematical area, see relevant background knowledge and identify a next step.

### Release 2 -- Knowledge Navigation

Includes:
- fuller prerequisite dependency register;
- topic-page starter library;
- cross-linking;
- search improvements;
- learning pathway pages.

**Exit gate:** visitors can navigate across related mathematical ideas without relying on a single linear course.

### Release 3 -- Advanced Mathematics

Includes:
- Six Specialisation Families V1;
- Specialisation Prerequisite Matrix V1;
- selected advanced topic pages;
- interdisciplinary pathways.

**Exit gate:** visitors can see how core knowledge connects to advanced mathematical directions.

### Release 4 -- Open Knowledge Community

Includes:
- contribution workflow;
- public correction mechanism;
- selected community contributions;
- educational articles and media.

**Exit gate:** contributions can be accepted, reviewed, attributed and maintained without weakening publication quality.

## 7. Critical path

```text
Approve strategy and scope
          ↓
Information architecture and sitemap
          ↓
Publication standards and rights policy
          ↓
Review Atlas and Core Knowledge products
          ↓
Prepare public page content
          ↓
Select and configure publishing platform
          ↓
Publish website and knowledge products
          ↓
Quality, usability and first-visitor testing
          ↓
Public Launch V1
```

Some governance and content preparation can proceed in parallel, but public release must not bypass the rights and quality gates.

## 8. Definition of Done -- Public Launch V1

Public Launch V1 is ready when all critical conditions are met:

- [ ] Public positioning and audience are approved.
- [ ] Information architecture and sitemap are approved.
- [ ] Publication standards and metadata are in use.
- [ ] Licence and attribution are confirmed for every released asset.
- [ ] Mathematics Knowledge Atlas V1 is published.
- [ ] Core Knowledge overview is published.
- [ ] Initial prerequisite navigation is available and accurately labelled.
- [ ] Homepage and primary navigation work.
- [ ] About, standards, sources and licensing information are accessible.
- [ ] Critical mathematical and source reviews are recorded.
- [ ] Mobile and basic accessibility checks are complete.
- [ ] First-time visitor test meets the agreed usability criteria.
- [ ] Feedback and correction route is available.
- [ ] No known critical error or unresolved rights issue remains in the released content.

## 9. Initial measurement framework

Do not set arbitrary traffic targets before collecting baseline data.

Track:
- unique visitors and returning visitors;
- Atlas entry and branch exploration;
- topic page views;
- navigation from one topic to another;
- prerequisite-map interactions;
- downloads, where enabled;
- feedback and correction reports;
- correction resolution time.

### Knowledge Discovery Rate

Proposed metric:

`KDR = Visitors who move from an entry topic to at least one related topic ÷ Visitors who view an eligible entry topic`

Define the measurement window, eligible pages and bot filtering before comparing periods. Treat KDR as a navigation indicator, not proof of learning or mastery.

## 10. Risks and controls

| Risk | Control |
|---|---|
| Scope expansion delays launch | Protect the Release 1 scope; defer P2/P3 items |
| Atlas taxonomy is not sufficiently reviewed | Publish a bounded V1 and label unresolved classifications |
| Content is difficult for newcomers | Add orientation, definitions and multiple entry points |
| Website duplicates source documents | Maintain one source of truth and controlled publishing |
| Licensing is unclear | Hold affected assets until rights are resolved |
| Advanced features consume capacity | Require evidence of user value before starting |
| Metrics reward traffic rather than learning | Combine reach, discovery, quality and feedback measures |
| Project depends on one maintainer | Document workflows, metadata and release procedures |

## 11. First execution sprint

Recommended first sprint, in this order:

1. Confirm the four public launch documents as the working baseline.
2. Audit the existing Atlas and Core Knowledge artefacts against publication standards.
3. Create the public document metadata and release checklist.
4. Identify the minimum Atlas branches and topic pages needed for a meaningful first release.
5. Decide the publishing platform using the platform decision criteria.
6. Prepare the homepage and first public pages.
7. Run mathematical, source, rights and usability checks.

Do not start with a full interactive graph, AI tutor, membership system or social community platform.

## 12. Backlog governance

For each backlog item, maintain:
- ID;
- priority;
- owner;
- status;
- dependencies;
- target release;
- acceptance evidence;
- risks or blockers;
- completion date.

Suggested work statuses:

`Not Started | Ready | In Progress | In Review | Blocked | Done | Deferred`

A task is Done only when its deliverable and acceptance evidence exist. A drafted specification is not the same as an implemented website or a published knowledge product.

---

**End of document**
