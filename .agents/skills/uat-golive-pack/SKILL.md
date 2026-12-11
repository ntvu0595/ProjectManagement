---
name: uat-golive-pack
description: >-
  Use this skill when preparing UAT plans, UAT sign-off logs, release readiness
  checklists, or Go-Live runbooks and rollback plans under 05-uat-golive/. Do not
  use for Sprint backlogs (use sprint-planning), periodic status reports
  (use weekly-status-report), or final project closure/handover (use project-closure).
---

# Skill: UAT & Go-Live Pack

Chuẩn bị và kiểm tra bộ tài liệu UAT, Release Gate và Go-Live Readiness tại `05-uat-golive/` dựa trên `.agents/rules/release-gates.md`.

## Đầu Vào Cần Đọc
1. `02-planning/wbs-baseline.md`, `02-planning/wbs-dictionary.md` (nếu có) và `02-planning/srs/` (phạm vi kiểm thử & Acceptance Criteria).
2. Kết quả thực thi/SIT tại `03-execution-sprints/`.
3. Change Requests đã duyệt tại `04-monitoring-control/change-requests/`.
4. Các tệp mẫu tại `00-templates/` và tài liệu hiện có trong `05-uat-golive/`.
5. `01-initiation/stakeholder-register.md` (tùy chọn — tra cứu RACI cổng UAT Sign-off, Gate GO/NO-GO và danh bạ Cutover/Hypercare).

## Quy Trình Thực Hiện

1. **Rà Soát Phạm Vi UAT Theo `WBS-ID`:**
   - Lập danh sách tất cả `WBS-ID` và `REQ-ID` nằm trong phạm vi Release (bao gồm cả CR đã `Approved`).
   - Đảm bảo mỗi `WBS-ID` có kịch bản UAT (UAT Test Scenario/Case) và Acceptance Criteria rõ ràng.

2. **Kiểm Tra Cổng UAT Entry & Exit (`05-uat-golive/uat-plan.md`, `uat-signoff-log.md`):**
   - Đối chiếu điều kiện đầu vào (SIT Pass, môi trường UAT, dữ liệu mẫu, User UAT).
   - Ghi nhận kết quả thực tế (Pass/Fail/Blocked/Defect Severity). **Không tự điền số liệu Pass Rate** khi chưa có log kiểm thử thực tế — ghi `[TBD]`.
   - Chuẩn bị bảng Sign-off cho từng phân hệ (`WBS-ID`) kèm Business Owner xác nhận.

3. **Lập Go-Live Runbook & Rollback Plan (`05-uat-golive/golive-runbook.md`):**
   - Checklist trước Go-Live (T-7, T-1), Cutover Steps (theo thứ tự thời gian, Owner, bước kiểm chứng), Rollback Trigger & Rollback Steps, kế hoạch Hypercare sau Go-Live.

4. **Đánh Giá Gate GO / NO-GO:**
   - Tổng hợp bảng Readiness Check; nếu bất kỳ tiêu chí bắt buộc nào còn `[TBD]` hoặc `Fail`, kết luận trạng thái hiện tại là **`NO-GO (Chưa đủ điều kiện Go-Live)`** và liệt kê các hạng mục cần hoàn tất.

5. **Duyệt Artifact, Lưu Tệp & Chuyển Tiếp Đóng Dự Án:**
   - Hiển thị Artifact bản nháp để PM duyệt trước khi ghi chính thức vào `05-uat-golive/`.
   - Gợi ý PM chạy subagent `release-validator` thẩm định độc lập hồ sơ UAT & Go-Live trước cuộc họp Gate Go/No-Go.
   - Sau khi hoàn tất Go-Live và Hypercare, chuyển tiếp sang skill `project-closure` để tổng hợp hồ sơ đóng dự án tại `06-closure/`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] UAT Scenarios phủ 100% `WBS-ID` trong phạm vi Release.
- [ ] Có đầy đủ Rollback Plan và Hypercare Plan (không bỏ trống).
- [ ] Không tự giả định trạng thái `GO` hoặc số liệu Pass/Fail khi thiếu sign-off thực tế.
