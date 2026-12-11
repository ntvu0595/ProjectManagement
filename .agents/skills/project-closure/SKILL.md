---
name: project-closure
description: >-
  Use this skill at project completion to compile 06-closure/ deliverables:
  Final Project Closure Report (Baseline vs. Actual), Handover & Acceptance
  Sign-off pack, and Lessons Learned. Do not use for UAT testing or Go-Live
  cutover (use uat-golive-pack) or weekly reports (use weekly-status-report).
---

# Skill: Project Closure & Lessons Learned (PMI)

Tổng hợp đầy đủ hồ sơ nghiệm thu đóng dự án, so sánh Baseline với Thực tế, bàn giao vận hành và rút kinh nghiệm vào thư mục `06-closure/`.

## Đầu Vào Cần Đọc
1. `01-initiation/project-charter.md` (mục tiêu kinh doanh/Business Objectives), `01-initiation/sow-summary.md` và `01-initiation/stakeholder-register.md` (người ký nghiệm thu thanh lý).
2. `02-planning/wbs-baseline.md`, `02-planning/master-schedule.md` và `02-planning/risk-register.md`.
3. `04-monitoring-control/change-requests/`, `04-monitoring-control/status-reports/` và `05-uat-golive/` (`uat-signoff-log.md`, `golive-runbook.md`).

## Quy Trình Thực Hiện
1. **Soạn Báo cáo Tổng kết Dự án (`06-closure/project-closure-report.md`):**
   - Trình bày theo chuẩn 2 phần **Summary Target & Detail** (`.agents/rules/reporting-style.md`), đối chiếu **Baseline vs. Actual** về: Mức độ đạt Business Objectives (`project-charter.md`), Phạm vi (tỷ lệ hoàn thành `WBS-X.Y.Z`), Tiến độ (ngày Milestone kế hoạch vs thực tế), Tổng hợp Change Requests đã duyệt/từ chối, và Tình trạng đóng các Rủi ro/Issue. Mọi số liệu thực tế chưa có trong tài liệu ghi `[TBD]`.
2. **Soạn Checklist Bàn giao & Khung Biên bản Nghiệm thu (`06-closure/handover-and-signoff.md`):**
   - Danh mục tài sản bàn giao (mã nguồn, tài liệu SRS/vận hành/hướng dẫn sử dụng, tài khoản quản trị, dữ liệu/backup, cam kết bảo hành/Hypercare).
   - Khung chữ ký nghiệm thu tổng thể khớp đúng thẩm quyền trong `stakeholder-register.md`.
3. **Soạn Bài học Kinh nghiệm (`06-closure/lessons-learned.md`):**
   - Tổng hợp từ các báo cáo tuần, CR và Risk Register theo 3 nhóm: **Điểm làm tốt (Keep)**, **Điểm cần cải thiện (Improve)** và **Khuyến nghị áp dụng cho dự án sau** (phân theo Quy trình, Kỹ thuật, Phối hợp khách hàng).
4. **Duyệt Artifact & Lưu Tệp:** Hiển thị Artifact để PM duyệt trước khi lưu các tệp vào `06-closure/`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Mọi chỉ số Baseline vs. Actual trích xuất đúng từ tài liệu trong workspace, không tự bịa số liệu (thiếu ghi `[TBD]`).
- [ ] Thẩm quyền ký nghiệm thu khớp chính xác với `01-initiation/stakeholder-register.md`.
- [ ] Đủ 3 tệp đầu ra trong `06-closure/`: báo cáo tổng kết, bàn giao/nghiệm thu và Lessons Learned.