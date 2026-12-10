# Cambridge Maths Teacher — Knowledge Base

## Mục đích
Repo là nền tảng tri thức và tài liệu vận hành cho chu trình **Plan → Teach → Assess → Diagnose → Intervene → Reassess → Reflect**.

## Kiến trúc hai lớp
- **Layer A — Cambridge Curriculum Knowledge:** syllabus, Learning Objectives, progression, prerequisites và assessment requirements được quản lý theo nguồn và version.
- **Layer B — Future-Ready Mathematics Framework (FRMC):** competency overlay do dự án thiết kế, không phải syllabus hay framework chính thức của Cambridge; được tích hợp vào Layer A, không tạo chương trình song song.

### Sáu năng lực FRMC đề xuất
FR1 Mathematical Fluency · FR2 Mathematical Reasoning · FR3 Mathematical Modelling · FR4 Data & Computational Literacy · FR5 Mathematical Decision-making · FR6 Mathematical Adaptability.

## Phạm vi và trạng thái
| Qualification | Trạng thái |
|---|---|
| Cambridge Primary Mathematics | Có tài liệu tổng quan và quy trình tra cứu LO; mapping chi tiết phải đối chiếu workbook authoritative |
| Cambridge Lower Secondary Mathematics | Có tài liệu tổng quan và quy trình tra cứu LO; mapping chi tiết phải đối chiếu workbook authoritative |
| Cambridge IGCSE Mathematics | Phạm vi mở rộng; cần bổ sung syllabus/version chính thức trước mapping chi tiết |
| Cambridge International AS & A Level Mathematics | Phạm vi mở rộng; cần xác nhận syllabus, route và version trước mapping chi tiết |

Cấu trúc folder không đồng nghĩa curriculum mapping đã hoàn tất.

## Cấu trúc repo
- `00_PROJECT_GOVERNANCE`: kiến trúc, nguồn, version, change control.
- `01_CURRICULUM`: Layer A theo shared framework và qualification.
- `02_FUTURE_READY_FRAMEWORK`: FRMC, mapping, integration, assessment, pilot.
- `03_PEDAGOGY`: teaching strategies và lesson planning.
- `04_QUESTION_BANK`: question design và exercises.
- `05_ASSESSMENT`: assessment, marking guidance, rubrics.
- `06_RESOURCES`: resource catalogue.
- `07_TEACHER_WORKSPACE`: notes và knowledge-base tracking.
- `08_AI_WORKFLOWS`: prompt library.

## Source hierarchy
Official syllabus/curriculum → official examination materials/mark schemes → teacher/school documentation → verified project mappings → established mathematics/pedagogy → AI recommendations.

Phân biệt rõ official source, teacher-created resource, project framework, AI recommendation và inference.

## Dữ liệu và kiểm soát
Tài liệu hiện có chỉ định `STATIC_Math_Library_v3.0.xlsx`, sheet `Curriculum_Navigator`, là nguồn LO authoritative cho Primary/Lower Secondary. Markdown chỉ là hướng dẫn tra cứu, không thay workbook. IGCSE và AS/A Level cần nguồn/version riêng.

Mỗi Layer B activity phải liên kết một mục tiêu Layer A đã xác minh, có evidence, differentiation và time impact. FRMC rubric không phải Cambridge marks.

Xem [Project Architecture](00_PROJECT_GOVERNANCE/PROJECT_ARCHITECTURE.md).
