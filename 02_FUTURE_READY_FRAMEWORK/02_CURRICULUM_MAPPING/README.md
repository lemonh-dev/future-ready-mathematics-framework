# 02 — FRMC Curriculum Mapping

**Version:** 1.0  
**Status:** Mapping architecture and qualification-level design completed; detailed LO mapping pending source ingestion and verification.  
**Owner:** Future-Ready Mathematics Framework (Layer B)  
**Nature:** Project-designed mapping; not official Cambridge curriculum guidance or endorsement.

## 1. Purpose

This module connects the six FRMC competencies to Layer A curriculum content without creating a parallel syllabus, adding unsupported curriculum requirements or confusing FRMC evidence with Cambridge assessment.

It provides two distinct mapping layers:

1. **Qualification-level orientation:** identifies plausible connections between FRMC and the published structure/content of a qualification. This is a planning hypothesis, not a verified LO mapping.
2. **LO/content-statement mapping:** links a specific FRMC competency to an exact Learning Objective or syllabus statement, after checking the authoritative source and version.

## 2. Module files

| File | Purpose |
|---|---|
| [FRMC_Qualification_Level_Mapping_V1.md](FRMC_Qualification_Level_Mapping_V1.md) | Indicative progression and mapping opportunities across four qualification phases |
| [FRMC_LayerA_Mapping_Register_Template_V1.md](FRMC_LayerA_Mapping_Register_Template_V1.md) | Standard record structure for each verified or provisional mapping |
| [FRMC_Mapping_Workflow_and_Verification_V1.md](FRMC_Mapping_Workflow_and_Verification_V1.md) | Source-to-mapping workflow, verification states and approval gates |
| [FRMC_Curriculum_Source_Register_V1.md](FRMC_Curriculum_Source_Register_V1.md) | Source inventory, authority and version-control requirements |
| [FRMC_Curriculum_Mapping_QC_Checklist_V1.md](FRMC_Curriculum_Mapping_QC_Checklist_V1.md) | Quality gate before mapping approval or activity design |

## 3. Governing principles

- Layer A remains the curriculum authority; FRMC is an overlay.
- Use the exact qualification, subject code, syllabus/framework version and route.
- Never infer a Cambridge LO code or syllabus statement from a topic heading, textbook, memory or AI-generated summary.
- A competency is mapped only when the task or objective elicits observable evidence of that competency.
- Every activity has one primary FRMC competency; zero to two secondary competencies are allowed only when justified by evidence.
- Keep Direct, Supporting and Enrichment links distinct.
- A qualification-level relationship cannot be promoted to Verified LO-level mapping.
- Do not imply FRMC is a Cambridge assessment objective, official competency framework or endorsed programme.
- Do not assume digital tools, coding, AI or calculator use are required or permitted in a Cambridge assessment.

## 4. Mapping status at V1

| Qualification | Official source orientation | Detailed mapping status |
|---|---|---|
| Cambridge Early Years (Age 3+) | Foundational early-childhood stage of the five-stage Cambridge Pathway | Pending official curriculum source capture and version lock |
| Cambridge Primary Mathematics (0096, Age 5+) | Official programme overview identifies Number; Geometry and Measure; Statistics and Probability, and Thinking and Working Mathematically | Pending exact LO source/workbook check |
| Cambridge Lower Secondary Mathematics (0862, Age 11+) | Official programme overview identifies Number; Algebra, Geometry and Measure; Statistics and Probability, and Thinking and Working Mathematically | Pending exact LO source/workbook check |
| Cambridge Upper Secondary — IGCSE (0580) & O Level (Age 14+) | Official syllabus family and examination years are published for IGCSE 0580; content and assessment objectives must be checked for the selected year (and O Level if in scope) | Pending full selected-version syllabus extraction and mapping |
| Cambridge Advanced — AS & A Level (9709, Age 16+) | Official syllabus family publishes multiple examination-year versions and route choices | Pending route- and version-specific content mapping |

The project currently identifies `STATIC_Math_Library_v3.0.xlsx`, sheet `Curriculum_Navigator`, as the authoritative LO source for Primary and Lower Secondary. This workbook is a separately managed asset and was not available during creation of this module. Therefore no individual LO code or row is asserted here.

## 5. Recommended implementation order

1. Ingest and verify the authoritative Primary/Lower Secondary workbook.
2. Map Primary stage-by-stage, starting with one strand and one FRMC competency at a time.
3. Map Lower Secondary stage-by-stage using the same register and evidence rules.
4. Lock the intended IGCSE 0580 examination cohort and syllabus version; then map content statements and assessment demands.
5. Lock the AS & A Level 9709 examination cohort and route; map Pure Mathematics and only the selected applied components.
6. Review gaps, overlaps, workload and progression before designing activities.

## 6. What “complete” means

The module specification is complete for V1 when the register, workflow, source policy and QC are usable. The curriculum mapping itself is not complete until the individual records have been populated from authoritative sources and reviewed.

A folder, matrix or AI-generated list does not count as completed mapping.

## 7. Dependencies

- Upstream: `01_COMPETENCY_MODEL` V1.0.
- Layer A: `01_CURRICULUM` and its authoritative source assets.
- Downstream: `03_INTEGRATION`, `04_ASSESSMENT`, `05_ACTIVITIES`.
- Any change to competency definitions requires review of affected mapping records and downstream resources.

## 8. Version history

| Version | Status | Change |
|---|---|---|
| 1.0 | Initial module specification | Establishes mapping layers, qualification orientation, register, source control, workflow and QC |
