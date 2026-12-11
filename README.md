# FUTURE-READY MATHEMATICS FRAMEWORK (FRMF) — Mathematics Knowledge Atlas

## Educational mission

Develop people who can use mathematics to **understand the world, solve meaningful problems, and create new value**. Mathematical knowledge and attainment remain essential foundations, while the project also develops reasoning, application, informed decision-making, adaptability and responsible contribution.

See [Educational Mission and Design Principles](00_PROJECT_GOVERNANCE/EDUCATIONAL_MISSION_AND_DESIGN_PRINCIPLES.md) for the graduate vision, design principles, evidence categories and mission-alignment decision filter.

## Mục đích

Repo là nền tảng tri thức và tài liệu vận hành cho chu trình **Plan → Teach → Assess → Diagnose → Intervene → Reassess → Reflect**.

## Kiến trúc bốn lớp

- **Layer A — Mathematical Knowledge / Curriculum:** syllabus, Learning Objectives, progression, prerequisites và assessment requirements được quản lý theo nguồn và version.
- **Layer B — Mathematical Competencies:** Future-Ready Mathematics Competencies (FRMC), một competency overlay do dự án thiết kế, tích hợp vào Layer A chứ không tạo syllabus song song.
- **Layer C — Mathematical Specialisation:** bản đồ các nhóm chuyên ngành và các prerequisite toán học, kết nối nền tảng phổ thông với bối cảnh học tập/nghề nghiệp chuyên sâu.
- **Layer D — Mathematical Research & Innovation:** inquiry, discovery, research, computational experimentation, innovation và interdisciplinary contribution.

A–D là bản đồ tri thức, năng lực và cách sử dụng toán học; không phải bốn cấp học tuyến tính hay một lộ trình bắt buộc. Layer D không phải đích đến bắt buộc của mọi người học.

### Layer B — Sáu năng lực FRMC

FR1 Mathematical Fluency · FR2 Mathematical Reasoning · FR3 Mathematical Modelling · FR4 Data & Computational Literacy · FR5 Mathematical Decision-making · FR6 Mathematical Adaptability.

### Layer C — Sáu nhóm chuyên ngành

Mathematical Sciences · Computing, Data & AI · Engineering & Technology · Physical & Natural Sciences · Economics, Finance & Business · Health, Life & Social Sciences.

### Layer D — Sáu nhóm năng lực

D1 Mathematical Inquiry · D2 Mathematical Discovery · D3 Mathematical Research · D4 Computational & Experimental Mathematics · D5 Mathematical Innovation · D6 Interdisciplinary Contribution.

## Trạng thái và phạm vi

| Cambridge Pathway Stage | Phạm vi / Qualification | Trạng thái |
|---|---|---|
| **Cambridge Early Years** (Age 3+ · Giai đoạn giáo dục mầm non) | Early Years | Cần bổ sung nguồn chương trình chính thức và version trước khi mapping |
| **Cambridge Primary** (Age 5+ · Mathematics, Science và các môn học khác) | Cambridge Primary Mathematics | Có tài liệu tổng quan và quy trình tra cứu LO; mapping chi tiết phải đối chiếu workbook authoritative |
| **Cambridge Lower Secondary** (Age 11+ · Mathematics, Science và các môn học khác) | Cambridge Lower Secondary Mathematics | Có tài liệu tổng quan và quy trình tra cứu LO; mapping chi tiết phải đối chiếu workbook authoritative |
| **Cambridge Upper Secondary** (Age 14+ · Cambridge IGCSE và Cambridge O Level) | Cambridge IGCSE & O Level Mathematics | Cần bổ sung syllabus/version chính thức trước mapping chi tiết |
| **Cambridge Advanced** (Age 16+ · Cambridge International AS & A Level) | Cambridge International AS & A Level Mathematics | Cần xác nhận syllabus, route và version trước mapping chi tiết |

Layer B, C và D là framework do dự án thiết kế, không phải framework/syllabus chính thức hoặc được Cambridge chứng nhận. Folder hoặc tài liệu được tạo không đồng nghĩa mapping hay framework đã được kiểm định.

## Mathematics Knowledge Atlas

The [Mathematics Knowledge Atlas V1](11_MATHEMATICS_KNOWLEDGE_ATLAS/Mathematics_Knowledge_Atlas_V1.md) maps mathematical knowledge from first ideas and foundations to major domains, advanced specialisations, interdisciplinary applications and research frontiers. It is a project-designed, lifelong-learning map; it is not an official Cambridge curriculum or a single compulsory sequence.

The [Mathematical Core Knowledge & Prerequisite Map V1](11_MATHEMATICS_KNOWLEDGE_ATLAS/01_CORE_KNOWLEDGE_AND_PREREQUISITES/Mathematical_Core_Knowledge_and_Prerequisite_Map_V1.md) adds multi-path dependencies from core knowledge blocks to advanced mathematical gateways. Its E/C/H/P classifications are project-designed and require context-specific review; they are not universal or official prerequisites.

The [Mathematical Prerequisite Dependency Register V1](11_MATHEMATICS_KNOWLEDGE_ATLAS/01_CORE_KNOWLEDGE_AND_PREREQUISITES/Mathematical_Prerequisite_Dependency_Register_V1.md) provides a structured, reviewable record of core and advanced dependencies. Its records are initially Proposed, not validated.

## Repository architecture

The repository is organised by responsibility, not by the four educational layers alone. The top-level modules separate curriculum, competencies, pedagogy, questions, assessment, resources, teacher workspace, AI workflows, specialisation, research, the cross-layer Atlas and public publication.

Read [Repository Architecture V1](00_PROJECT_GOVERNANCE/REPOSITORY_ARCHITECTURE_V1.md) for folder ownership, placement rules, naming, document lifecycle, source authority and GitHub/Google Drive governance.

## Cấu trúc repo

| Folder | Responsibility |
|---|---|
| `00_PROJECT_GOVERNANCE` | Mission, architecture, source policy, versioning and change control |
| `01_CURRICULUM` | Layer A — official syllabus sources, learning objectives, progression and prerequisites |
| `02_FUTURE_READY_FRAMEWORK` | Layer B — FRMC competencies, mapping, integration, assessment and pilot |
| `03_PEDAGOGY` | Teaching strategies, lesson design, differentiation and intervention |
| `04_QUESTION_BANK` | Question design and exercise collections |
| `05_ASSESSMENT` | Assessment design, marking guidance, rubrics and results analysis |
| `06_RESOURCES` | Reusable learning and teaching resources |
| `07_TEACHER_WORKSPACE` | Working notes, planning, reflection and action tracking |
| `08_AI_WORKFLOWS` | Prompt library and repeatable AI workflows |
| `09_SPECIALISATION_PATHWAYS` | Layer C — specialist families and mathematical prerequisites |
| `10_MATHEMATICAL_RESEARCH_AND_INNOVATION` | Layer D — inquiry, research, experimentation and innovation |
| `11_MATHEMATICS_KNOWLEDGE_ATLAS` | Cross-layer mathematical knowledge map and dependency relationships |
| `12_PUBLIC_LAUNCH` | Public Launch strategy, publication standards, information architecture, website sitemap and execution backlog |

## Source hierarchy

Official syllabus/curriculum → official examination materials/mark schemes → teacher/school documentation → verified project mappings → established mathematics/pedagogy → AI recommendations.

Phân biệt rõ official source, teacher-created resource, project framework, AI recommendation và inference.

## Dữ liệu và kiểm soát

Tài liệu nội bộ chỉ định `STATIC_Math_Library_v3.0.xlsx`, sheet `Curriculum_Navigator`, là nguồn LO authoritative cho Primary/Lower Secondary. Markdown chỉ là hướng dẫn tra cứu, không thay workbook. IGCSE và AS/A Level cần nguồn/version riêng.

Mỗi Layer B activity phải liên kết một mục tiêu Layer A đã xác minh, có evidence, differentiation và time impact. FRMC rubric không phải Cambridge marks. Layer C prerequisites là định hướng học thuật, không phải admissions rules. Layer D yêu cầu phân biệt personal discovery với global novelty, proof với empirical evidence, và prototype với validated impact.

Xem [Project Architecture](00_PROJECT_GOVERNANCE/PROJECT_ARCHITECTURE.md) và [Repository Architecture V1](00_PROJECT_GOVERNANCE/REPOSITORY_ARCHITECTURE_V1.md).
