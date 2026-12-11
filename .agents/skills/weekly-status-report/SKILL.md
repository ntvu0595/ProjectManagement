---
name: weekly-status-report
description: >-
  Use this skill when compiling weekly or periodic project status reports from
  sprint backlogs, WBS baseline, risks, meeting minutes, and change requests,
  formatted strictly in Summary Target & Detail structure.
  Do not use for single meeting notes or transcripts (use meeting-minutes),
  risk register updates (use risk-tracker), or final closure reports (use project-closure).
---

# Skill: Weekly Status Report (Summary Target & Detail)

Tổng hợp báo cáo tình hình dự án định kỳ tại `04-monitoring-control/status-reports/YYYY-WXX-status-report.md` tuân thủ quy tắc `.agents/rules/reporting-style.md`.

## Đầu Vào Cần Đọc (Chỉ Dùng Dữ Liệu Thực Tế)
1. `02-planning/wbs-baseline.md`, `02-planning/master-schedule.md` (nếu có) và `02-planning/risk-register.md`.
2. `01-initiation/stakeholder-register.md` (tùy chọn — đối chiếu Communication Plan, người có quyền `A` cho Decisions Needed và tiến độ Kickoff Open Items).
3. Các tệp `sprint-backlog.md` / `sprint-review-retro.md` hiện hành trong `03-execution-sprints/`.
4. Biên bản họp tuần trong `04-monitoring-control/meeting-minutes/` và CR trong `04-monitoring-control/change-requests/`.
5. Mẫu `00-templates/tpl-weekly-status-report.md`.

## Quy Trình Thực Hiện

1. **Thu Thập & Đối Soát Bằng Chứng:**
   - Kiểm tra ngày cập nhật và số liệu thực tế trong từng tệp nguồn.
   - **Tuyệt đối không bịa số liệu:** nếu % hoàn thành, velocity hoặc trạng thái của một `WBS-ID` chưa được cập nhật trong backlog/report nguồn, ghi `[TBD]` hoặc `[Chưa có cập nhật tuần này]`.

2. **Soạn Phần 1 — Summary Target (Dành cho Lãnh Đạo / Sponsor):**
   - **Overall RAG & Target:** Green / Amber / Red (hoặc `[TBD]` nếu thiếu dữ liệu đánh giá) kèm lý do ngắn gọn dựa trên bằng chứng.
   - **Completed vs Target (Theo `WBS-ID`):** Các cột mốc/hạng mục đạt được trong tuần.
   - **Top Risks, Blockers & Decisions Needed:** Tối đa 3–5 điểm cần quyết định hoặc hỗ trợ ngay.
   - **Next Week Target:** Mục tiêu tuần tới gắn `WBS-ID`.

3. **Soạn Phần 2 — Detail (Dành cho PM & Delivery Team):**
   - Bảng tiến độ chi tiết theo `WBS-ID` & Sprint Task (Plan vs Actual + Link tệp nguồn).
   - Bảng Change Request (Open / Approved / Rejected).
   - Bảng Risk & Issue cập nhật.
   - Danh sách Action Items quá hạn hoặc cần theo dõi sát.

4. **Duyệt Artifact & Lưu Tệp:**
   - Hiển thị Artifact bản nháp để PM duyệt trước khi lưu chính thức vào `04-monitoring-control/status-reports/YYYY-WXX-status-report.md`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Có đủ 2 phần tách biệt: **1. Summary Target** và **2. Detail**.
- [ ] Mọi số liệu, phần trăm, trạng thái đều dẫn chiếu tệp nguồn; phần thiếu ghi `[TBD]`.
- [ ] Mọi hạng mục công việc đều truy vết `WBS-ID`.
