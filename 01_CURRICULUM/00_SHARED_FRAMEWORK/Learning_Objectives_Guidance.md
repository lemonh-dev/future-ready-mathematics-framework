# Learning Objectives

## 1. Nguồn authoritative

Nguồn Learning Objectives chính thức:

- Workbook: `STATIC_Math_Library_v3.0.xlsx`.
- Sheet chính: `Curriculum_Navigator`.
- Fallback kỹ thuật: `STATIC_Math_Library_v3.0_clean.xlsx`.

Không sử dụng file Markdown này để thay thế dữ liệu LO trong workbook.

## 2. Các trường dữ liệu chính

`Curriculum_Navigator` gồm:

| Trường | Ý nghĩa |
|---|---|
| `lo_id` | ID bản ghi |
| `stage` | Stage 1–9 |
| `lo_code` | Mã Learning Objective |
| `strand_en`, `strand_vi` | Strand |
| `topic_en`, `topic_vi` | Topic |
| `skill_en`, `skill_vi` | Kỹ năng cụ thể |
| `lo_desc_en`, `lo_desc_vi` | Mô tả LO |
| `misconception_vi` | Hiểu lầm thường gặp |
| `pedagogical_appr` | Gợi ý sư phạm |
| `complexity_score` | Chỉ báo độ phức tạp |
| `related_lo_codes` | LO liên quan |

## 3. Quy trình tra cứu

1. Xác định Stage và Programme.
2. Chuẩn hóa Unit/Topic/Lesson.
3. Tra sheet `Unit` để tìm `unit_id` và các LO liên kết.
4. Tra sheet `Lesson` để xác nhận `linked_lo_codes`.
5. Đối chiếu từng mã trong `Curriculum_Navigator`.
6. Dùng `Skills_List` để hiểu hành động/kỹ năng chi tiết.
7. Dùng `Prerequisite_Matrix` cho prerequisite và remediation.
8. Dùng `Taxonomy_Standard` hỗ trợ phân loại Knowing/Applying/Reasoning.
9. Dùng `Terminology_Glossary` cho thuật ngữ Anh–Việt.

## 4. Quy tắc mapping

Một nội dung được coi là:

- **Suitable:** trực tiếp đánh giá/dạy LO của Stage.
- **Partial:** chỉ bao phủ một phần LO hoặc thiếu điều kiện quan trọng.
- **Unsuitable:** lệch mục tiêu, không mapping được LO.
- **Beyond Stage:** đòi hỏi kiến thức của Stage sau.

Không tự tạo mã LO, mô tả LO hoặc prerequisite khi không có dữ liệu nguồn.

## 5. Cách trình bày LO trong output

| LO | Strand | Mô tả | Skill | Vai trò trong bài |
|---|---|---|---|---|

Chỉ liệt kê LO thực sự liên quan. Không đưa danh sách LO dài để tạo cảm giác đầy đủ.

## 6. Kiểm tra chất lượng

Trước khi dùng LO:

- Stage có khớp không?
- Mã LO có tồn tại không?
- Mô tả có đúng với mã không?
- Unit/Lesson có liên kết trực tiếp hay chỉ liên quan gián tiếp?
- Câu hỏi hoặc hoạt động có đánh giá đúng hành động trong LO không?
- Nội dung có vô tình vượt Stage không?

## 7. Khi nguồn không có dữ liệu

Nêu rõ:

> Không tìm thấy LO tương ứng trong nguồn `STATIC_Math_Library_v3.0.xlsx`; không tự tạo dữ liệu thay thế.

Sau đó yêu cầu nguồn chính thức hoặc thông tin Unit/Topic cụ thể hơn.

— Cambridge Maths Mentor | Linda Homeschool
