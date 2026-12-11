---
name: change-request
description: >-
  Use this skill to assess a scope, schedule, or design change request against
  SOW, WBS Baseline, and Master Schedule, and draft a formal CR document in
  04-monitoring-control/change-requests/ for CCB/PSC approval. Do not use for
  initial SOW-to-WBS setup (use sow-to-wbs) or Sprint tasks (use sprint-planning).
---

# Skill: Integrated Change Control (Change Request / CCB)

Đánh giá tác động toàn diện của yêu cầu thay đổi (Change Request) đối với Scope, Schedule và Effort để trình Hội đồng Kiểm soát Thay đổi (CCB / PSC) phê duyệt.

## Đầu Vào Cần Đọc
1. Nội dung yêu cầu thay đổi (PM cung cấp hoặc file trong `_inbox/`).
2. `01-initiation/sow-summary.md`, `02-planning/wbs-baseline.md`, `02-planning/wbs-dictionary.md` và `02-planning/master-schedule.md`.
3. `01-initiation/stakeholder-register.md` (lấy đúng cấp phê duyệt CCB/PSC theo RACI).
4. Mẫu chuẩn `00-templates/tpl-change-request.md` và sổ nhật ký `04-monitoring-control/change-requests/change-request-log.md` (để đánh đúng mã `CR-XXX` kế tiếp).

## Quy Trình Thực Hiện
1. **Phân loại Phạm vi:** Đối chiếu yêu cầu với `sow-summary.md` và `wbs-dictionary.md` để kết luận rõ: `Out-of-Scope (Cần CR)` hay `In-Scope (Làm rõ nghiệp vụ)`.
2. **Phân tích Tác động 4 Chiều:**
   - **Phạm vi (Scope):** Liệt kê các `WBS-X.Y.Z` bị sửa đổi, thêm mới hoặc loại bỏ.
   - **Tiến độ (Schedule):** Kiểm tra xem thay đổi có chạm **Đường găng (Critical Path)** trong `master-schedule.md` không; ước tính số ngày đẩy lùi mốc Milestone (ghi `[TBD]` nếu chưa có estimate từ team).
   - **Nguồn lực / Chi phí (Effort & Cost):** Nêu các vai trò bị ảnh hưởng; tuyệt đối không tự bịa số Man-days hoặc chi phí (ghi `[TBD - Chờ team ước lượng]`).
   - **Rủi ro & Phụ thuộc:** Rủi ro phát sinh cần bổ sung vào `02-planning/risk-register.md` nếu CR được duyệt.
3. **Đề xuất Phương án cho CCB/PSC:** Đưa 2–3 lựa chọn rõ ràng (Ví dụ: *PA1: Thực hiện ngay + điều chỉnh mốc/chi phí*; *PA2: Đổi ngang phạm vi để giữ nguyên mốc Go-Live*; *PA3: Chuyển sang Phase 2*).
4. **Duyệt Artifact & Lưu Phiếu CR:**
   - Hiển thị Artifact để PM duyệt trước khi lưu vào `04-monitoring-control/change-requests/CR-XXX-<ten-ngan>.md` (theo mẫu `tpl-change-request.md`) và cập nhật thêm 1 dòng tổng hợp tương ứng vào `04-monitoring-control/change-requests/change-request-log.md`.
   - **Nguyên tắc khóa Baseline:** Tuyệt đối **không tự sửa** `wbs-baseline.md`, `wbs-dictionary.md` hay `master-schedule.md` cho đến khi PM xác nhận CR đã có trạng thái `Approved`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Có đối chiếu cụ thể `SOW Ref` và `WBS-X.Y.Z` bị tác động.
- [ ] Không tự sửa các file Baseline khi CR chưa ở trạng thái `Approved`.
- [ ] Không tự bịa Man-days, chi phí hay ngày chốt (thiếu ghi `[TBD]`).
- [ ] Đã đồng bộ 1 dòng tóm tắt `CR-XXX` vào `04-monitoring-control/change-requests/change-request-log.md`.