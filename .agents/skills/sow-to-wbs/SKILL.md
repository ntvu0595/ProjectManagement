---
name: sow-to-wbs
description: >-
  Use this skill when converting a Statement of Work (SOW in Excel/PDF/DOCX/MD),
  project charter, or raw scope document into a PMI deliverable-oriented WBS Baseline
  (100% noun phrases, WBS-X.Y.Z IDs) with SOW traceability. Do not use for summarizing
  SOW into 01-initiation/ (use sow-summary), detailed WBS Dictionary specs (use wbs-dictionary), or Sprint technical tasks (use sprint-planning).
---

# Skill: SOW to WBS (PMI Deliverable-Oriented)

Chuyển đổi tài liệu SOW / phạm vi đầu vào thành cấu trúc **WBS Baseline chuẩn PMI (100% Cụm Danh Từ)** tại `02-planning/wbs-baseline.md` và `02-planning/wbs-baseline.xlsx`.

## Đầu Vào Cần Đọc
1. Tài liệu SOW / phạm vi trong `_inbox/` (ưu tiên file `.xlsx` nếu có) hoặc `01-initiation/sow-summary.md`, `01-initiation/project-charter.md`.
2. Mẫu chuẩn tại `00-templates/tpl-wbs-baseline.md` (nếu có).

## Quy Trình Thực Hiện

1. **Trích xuất Phạm vi & Deliverable từ SOW:**
   - Nếu đầu vào là `.xlsx`, dùng Python (`openpyxl`, `data_only=True`) đọc toàn bộ dòng hiển thị (bỏ qua dòng ẩn), tự giải gộp `merged_cells` (fill-down giá trị ô gốc) và giữ nguyên tọa độ `[Row X]` làm `SOW Ref`.
   - Tách rõ **In-Scope**, **Out-of-Scope** và **Assumptions / Constraints** (nếu có). Giữ nguyên 100% phạm vi đã chốt, không tự suy diễn tính năng ngoài SOW.
   - Nếu cần bổ sung đầu việc kỹ thuật nội bộ không nằm trong SOW (môi trường, CI/CD, backup), tách riêng xuống cuối bảng với nhãn `[Nội bộ - Ngoài SOW]`.

2. **Xây dựng Cây WBS 3 Cấp (Quy tắc Danh từ):**
   - Áp dụng **100% Rule** của PMI: tổng các nút con phải bao phủ 100% phạm vi của nút cha.
   - Đánh mã phân cấp `WBS-1`, `WBS-1.1`, `WBS-1.1.1` (3 cấp).
   - **Kiểm tra từ loại:** Mọi tên nút WBS **PHẢI là cụm danh từ** chỉ sản phẩm/kết quả bàn giao (Deliverable). Chuyển đổi mọi động từ (ví dụ: *"Khảo sát nghiệp vụ"* -> *"Tài liệu Khảo sát Nghiệp vụ (As-Is / To-Be)"*).
   - Cột chuẩn: `WBS-ID | Cấp 1 (Giai đoạn) | Cấp 2 (Deliverable/Module) | Cấp 3 (Work Package) | Vai trò chính | Ước lượng (Man-days) | Phụ thuộc | SOW Ref`.

3. **Duyệt Artifact & Xuất Tệp:**
   - Hiển thị Artifact bản nháp để PM duyệt trước khi ghi tệp chính thức.
   - Sau khi PM duyệt, lưu `02-planning/wbs-baseline.md` và xuất đồng bộ sang `02-planning/wbs-baseline.xlsx`. Không tự bịa số liệu (ngày, man-day, ngân sách chưa có ghi `[TBD]`).
   - Gợi ý PM chạy subagent `wbs-validator` kiểm định trước khi chạy tiếp `/wbs-dictionary`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] 100% tên WBS item là cụm danh từ (không có động từ hành động).
- [ ] Mọi Work Package có mã `WBS-X.Y(.Z)` duy nhất và có `SOW Ref` khớp `[Row X]`.
- [ ] Không có số liệu tự bịa; các mục thiếu thông tin đều gắn `[TBD]`.