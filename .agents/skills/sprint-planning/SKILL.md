---
name: sprint-planning
description: >-
  Use this skill when planning a specific Sprint backlog from WBS Baseline,
  WBS Dictionary, Master Schedule, and SRS, breaking noun-based WBS deliverables
  into verb-based Sprint Tasks with WBS-ID traceability. Do not use for writing
  WBS Dictionary (use wbs-dictionary) or whole-project PERT estimation and Master
  Schedule (use estimate-and-schedule).
---

# Skill: Sprint Planning (WBS Noun -> Sprint Task Verb)

Chuyển đổi các hạng mục Deliverable trong WBS Dictionary / Master Schedule / SRS thành kế hoạch Sprint tại `03-execution-sprints/sprint-XX/sprint-backlog.md`.

## Đầu Vào Cần Đọc
1. `02-planning/wbs-baseline.md`, `02-planning/wbs-dictionary.md` (lấy phạm vi & Acceptance Criteria chuẩn), `02-planning/master-schedule.md` (lấy thứ tự ưu tiên, phụ thuộc & Effort đã chốt nếu có) và `02-planning/estimation-sheet.xlsx` (nếu có).
2. Tài liệu đặc tả liên quan trong `02-planning/srs/` (nếu có).
3. Trạng thái Sprint trước (nếu có) và mẫu `00-templates/tpl-sprint-backlog.md`.
4. Kiểm tra quy tắc DoR trong `.agents/rules/release-gates.md`.

## Quy Trình Thực Hiện

1. **Xác Định Sprint Goal & Phạm Vi `WBS-ID`:**
   - Chọn các `WBS-ID` mục tiêu của Sprint từ `master-schedule.md` (hoặc theo chỉ định của PM) và kiểm tra điều kiện **Definition of Ready (DoR)** (đã có Acceptance Criteria/SRS, không có blocker chưa rõ hướng xử lý).
   - Ghi nhận Capacity / Sprint Dates theo thông tin PM cung cấp; nếu chưa có ghi `[TBD]`.

2. **Phân Rã Sang Sprint Task (Quy tắc Động Từ):**
   - Với mỗi `WBS-ID` / `REQ-ID`, tách thành các User Story và Sprint Task cụ thể cho từng vai trò (`BA`, `UI/UX`, `BE`, `FE`, `QA`, `DevOps`).
   - Nếu phân hệ tách riêng BE và FE cần chạy song song trong Sprint, ưu tiên tách task ngắn `Thống nhất cấu trúc dữ liệu đầu vào/đầu ra FE–BE (Data Interface Spec)` lên đầu Sprint.
   - **Quy tắc đặt tên Task bắt buộc:** `[WBS-X.Y.Z] <Động từ hành động> <đối tượng cụ thể>`.
     - Ví dụ đúng: `[WBS-2.1.1] Thiết kế schema CSDL cho đề nghị mua hàng`, `[WBS-2.1.1] Viết unit test kiểm tra luồng duyệt 2 cấp`.
     - Tuyệt đối không dùng danh từ trần làm tên Task.

3. **Gán Thuộc Tính Thực Thi:**
   - Bảng Sprint Backlog gồm: `Task ID`, `WBS-ID`, `SRS/REQ Ref`, `Tên Sprint Task (Động từ)`, `Role/Owner` (`[TBD]` nếu chưa phân công), `Estimate` (kế thừa từ `estimation-sheet.xlsx` nếu có, chưa có ghi `[TBD]`), `DoD Check`, `Status`.

4. **Ghi Nhận Phụ Thuộc, Rủi Ro & Duyệt Artifact:**
   - Liệt kê các dependency liên nhóm hoặc cần quyết định sớm vào bảng Sprint Risks/Blockers (đồng bộ với `02-planning/risk-register.md` nếu là rủi ro mức dự án).
   - Hiển thị Artifact để PM duyệt trước khi ghi chính thức vào `03-execution-sprints/sprint-XX/sprint-backlog.md`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] 100% Sprint Task bắt đầu bằng động từ hành động (sau tiền tố `[WBS-X.Y.Z]`).
- [ ] Mọi Task đều truy vết được về `WBS-ID` và `SRS/REQ Ref` (nếu có SRS).
- [ ] Không tự bịa Story Points, Velocity hay ngày hoàn thành khi chưa có input.