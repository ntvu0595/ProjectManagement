---
trigger: model_decision
description: >-
  Áp dụng khi làm việc với SOW, Scope Baseline, WBS, WBS Dictionary, SRS,
  Sprint Backlog hoặc Change Request để đảm bảo quy tắc WBS danh từ,
  Sprint Task động từ và truy vết phạm vi theo mã WBS.
---

# Scope Baseline & Traceability Rule

1. **Quy Chuẩn Đặt Tên WBS (PMI Deliverable-Oriented):**
   - Cấu trúc đánh số phân cấp: `WBS-1`, `WBS-1.1`, `WBS-1.1.1` (tối đa 3–4 cấp để dễ quản lý).
   - Tên node WBS **phải là cụm danh từ** (ví dụ: `Hệ thống Quản lý Đề nghị Mua hàng (PR)`, `Tài liệu SRS Phân hệ Phê duyệt`).
   - Mỗi Work Package (cấp lá của WBS) phải có định nghĩa rõ **Acceptance Criteria** và **Owner** trong WBS Dictionary.

2. **Quy Chuẩn Sprint Task (Agile Execution-Oriented):**
   - Mọi Task trong `03-execution-sprints/` bắt buộc viết theo mẫu: `[WBS-X.Y.Z] <Động từ hành động> <đối tượng cụ thể>`.
   - Một Sprint Task phải có thể hoàn thành gọn trong 1 Sprint (khuyến nghị ≤ 2–3 ngày công) và gắn với Definition of Done (DoD).

3. **Kiểm Soát Scope Creep & Change Request:**
   - Khi phát sinh yêu cầu từ workshop, email hoặc họp không nằm trong `02-planning/wbs-baseline.md`:
     1. Không tự ý thêm vào WBS Baseline.
     2. Ghi nhận là `[OUT-OF-SCOPE CANDIDATE]` và lập phiếu tại `04-monitoring-control/change-requests/`.
     3. Chỉ cập nhật `wbs-baseline.md` sau khi CR đạt trạng thái `Approved`.

4. **Ma Trận Truy Vết (RTM):**
   - Duy trì ánh xạ 2 chiều: `SOW Ref` ↔ `WBS-ID` ↔ `SRS Req-ID` ↔ `Sprint Task` ↔ `UAT Test ID`.
