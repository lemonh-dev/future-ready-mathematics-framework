# FRMC Curriculum Source Register — Version 1.0

**Purpose:** Track authoritative sources used for curriculum mapping. Update this register whenever a new syllabus/framework version is adopted.

## 1. Source hierarchy

1. Official Cambridge curriculum framework or syllabus for the exact qualification/version.
2. Official Cambridge syllabus updates and official assessment materials for the same version/session.
3. Approved school curriculum documentation and the provenance-linked school LO database.
4. Verified project mapping records.
5. Teacher-created materials and established mathematical/pedagogical knowledge.
6. AI-generated suggestions, which remain unverified until checked.

A lower-level source cannot silently override a higher-level source. Record conflicts for review.

## 2. Current source inventory

| Source ID | Qualification | Official subject/code | Source | Version / coverage | Use | Status |
|---|---|---|---|---|---|---|
| SRC-EY | Cambridge Early Years (Age 3+) | Early Years Foundation / Mathematical development | Official programme source still to be captured | Exact curriculum framework/version pending | Confirm developmental areas and orientation context | Unverified (pending source capture) |
| SRC-PRI-0096 | Cambridge Primary (Age 5+) | Mathematics 0096 | Official programme page | Current programme overview; exact framework file/version still to be captured | Confirm strands and programme context | Partially verified |
| SRC-LS-0862 | Cambridge Lower Secondary (Age 11+) | Mathematics 0862 | Official programme page | Current programme overview; exact framework file/version still to be captured | Confirm strands and programme context | Partially verified |
| SRC-IG-0580 | Cambridge Upper Secondary (Age 14+ · IGCSE & O Level) | Mathematics 0580 (and O Level where applicable) | Official subject page and syllabus PDFs | Separate 2025–2027 and 2028–2030 versions are published | Select cohort, then map exact content and assessment | Partially verified |
| SRC-AL-9709 | Cambridge Advanced (Age 16+ · AS & A Level) | Mathematics 9709 | Official subject page and syllabus PDFs | 2026–2027 and 2028–2030 versions are published; route choices apply | Select cohort and route, then map exact content | Partially verified |
| SRC-LO-WB-V3 | Primary / Lower Secondary | Project LO database | `STATIC_Math_Library_v3.0.xlsx`, sheet `Curriculum_Navigator` | Workbook version 3.0, per existing project governance documentation | Primary/Lower Secondary LO lookup | Asset not present in this module workspace; ingestion/check pending |

## 3. Official source URLs

### Primary 0096
- Programme page: https://www.cambridgeinternational.org/programmes-and-qualifications/cambridge-primary/curriculum/mathematics/
- The programme page identifies Number; Geometry and Measure; Statistics and Probability and describes Thinking and Working Mathematically.
- Obtain and archive the exact Curriculum Framework before LO-level mapping.

### Lower Secondary 0862
- Programme page: https://www.cambridgeinternational.org/programmes-and-qualifications/cambridge-lower-secondary/curriculum/mathematics/
- The programme page identifies Number; Algebra, Geometry and Measure; Statistics and Probability and describes Thinking and Working Mathematically.
- Cambridge states that subject curriculum frameworks provide learning objectives for each stage. Obtain and archive the exact Mathematics Curriculum Framework before LO-level mapping.

### IGCSE 0580
- Official subject page: https://www.cambridgeinternational.org/programmes-and-qualifications/cambridge-igcse-mathematics-0580/
- The page lists 2025–2027 and 2028–2030 syllabus families. Do not combine them.
- The exact syllabus PDF and update applicable to the examination cohort must be stored and cited in each mapping batch.

### AS & A Level 9709
- Official subject page: https://www.cambridgeinternational.org/programmes-and-qualifications/cambridge-international-as-and-a-level-mathematics-9709/
- The page lists 2026–2027 and 2028–2030 syllabus families and describes route choices.
- The exact syllabus PDF, update and selected route must be stored and cited in each mapping batch.

## 4. Required metadata for every source

| Field | Requirement |
|---|---|
| Source ID | Unique stable ID |
| Qualification / subject code | Exact official name and code |
| Source title | Exact title |
| Source type | Framework / syllabus / update / assessment material / school database |
| Publisher | Cambridge International Education or named school/source owner |
| Version / examination years | Exact stated version |
| Publication / update date | As stated by publisher |
| URL / file path | Stable source location |
| Page / section / sheet | Exact location used |
| Retrieval / review date | Date checked |
| Status | Official — verified / Partially verified / Unverified |
| Notes | Route, tier, stage, exclusions or conflicts |

## 5. Version-control rules

- Treat each examination-year syllabus as a separate source.
- Do not overwrite superseded syllabus files or mappings.
- Keep route-specific records for 9709.
- Keep Core/Extended and other applicable distinctions for 0580 where relevant.
- Recheck source updates before each new cohort mapping.
- Keep FRMC versioning separate from Cambridge versioning.
- A programme webpage is not a substitute for the complete curriculum framework or syllabus.

## 6. Source capture checklist

- [ ] Exact official source located.
- [ ] Correct qualification and subject code.
- [ ] Correct examination year / framework stage.
- [ ] Latest applicable update checked.
- [ ] Source file archived or stable URL recorded.
- [ ] Page/section/LO locator recorded.
- [ ] Any route, tier, option or exclusion preserved.
- [ ] Mapping batch reviewer assigned.
