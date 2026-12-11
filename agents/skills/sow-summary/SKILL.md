---
name: sow-summary
description: >-
  Use this skill to extract and summarize a raw Statement of Work (SOW in Excel,
  PDF, DOCX, or Markdown) from _inbox/ into 01-initiation/sow-summary.md (In-Scope,
  Out-of-Scope, Milestones, Assumptions, Client Responsibilities). Do not use for
  building a 3-level WBS Baseline (use sow-to-wbs), WBS Dictionary (use wbs-dictionary), or stakeholder/RACI registers (use stakeholder-raci).
---

# Skill: SOW Summary (Initiation Baseline)

Trích xuất và chuẩn hóa tài liệu SOW gốc trong `_inbox/` thành bản tóm tắt chuẩn tại `01-initiation/sow-summary.md` làm nguồn đối chiếu phạm vi và Milestone cho toàn dự án.

## Đầu Vào Cần Đọc
1. File SOW gốc trong `_inbox/` (ưu tiên file `.xlsx` hoặc file người dùng chỉ định).
2. `02-planning/wbs-baseline.md` (tùy chọn — chỉ đọc nếu đã tồn tại để gắn thêm tham chiếu chéo `WBS-X.Y`).
3. Mẫu chuẩn `00-templates/tpl-sow-summary.md` (nếu có).
4. Nếu dự án chưa có thư mục `_inbox/` hoặc `01-initiation/`, hỏi PM đường dẫn đầu vào/đầu ra trước khi thực hiện.

## Quy Trình Thực Hiện
1. **Đọc chính xác tệp SOW gốc:**
   - Nếu là file `.xlsx`, bắt buộc dùng Python (`openpyxl`, `data_only=True`) đọc toàn bộ các dòng hiển thị (bỏ qua dòng/sheet ẩn), tự giải gộp `merged_cells` (fill-down giá trị ô gốc) và giữ nguyên tọa độ `[Row X]` (hoặc `[Sheet | Row X]` nếu nhiều sheet).
   - Bám sát 100% nội dung hợp đồng, tuyệt đối không suy diễn hoặc tự bịa ngày chốt, ngân sách hay điều khoản ngoài tệp — mục nào tệp không có ghi `[TBD]`.
2. **Tổng hợp theo 5 mục chuẩn:**
   - **1. Thông tin tổng quan dự án:** Tên dự án, khách hàng, mục tiêu chính, thời gian thực hiện dự kiến.
   - **2. Phạm vi Trong hợp đồng (In-Scope):** Gom theo từng phân hệ/module kèm `[Row X]` (và mã `WBS-X.Y` nếu `wbs-baseline.md` đã có).
   - **3. Phạm vi Ngoài hợp đồng (Out-of-Scope / Exclusions):** Trích nguyên ý kèm `[Row X]` (nếu SOW không có mục riêng, ghi rõ `[SOW không liệt kê mục Out-of-Scope]`).
   - **4. Sản phẩm bàn giao & Mốc tiến độ (Deliverables & Milestones):** Các mốc nghiệm thu, điều kiện thanh toán/bàn giao và ngày mục tiêu (nếu có) để làm chuẩn đối chiếu cho `estimate-and-schedule` Chế độ B.
   - **5. Giả định, Ràng buộc & Trách nhiệm khách hàng:** Kèm `[Row X]` để làm đầu vào cho `02-planning/risk-register.md`.
3. **Duyệt Artifact & Lưu Tệp:**
   - Hiển thị Artifact để PM duyệt trước khi ghi chính thức vào `01-initiation/sow-summary.md`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] 100% nội dung trích xuất có tọa độ tham chiếu `[Row X]` hoặc mục SOW gốc.
- [ ] Không tự bịa mốc ngày, ngân sách hay điều khoản ngoài SOW (thiếu ghi `[TBD]`).
- [ ] Không lấn sang phân rã cây WBS 3 cấp (việc đó thuộc `sow-to-wbs`).