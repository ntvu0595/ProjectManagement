---
trigger: model_decision
description: >-
  Áp dụng khi soạn thảo báo cáo tiến độ tuần/tháng, báo cáo điều hành,
  biên bản họp, tổng hợp kiểm toán phạm vi hoặc phân tích rủi ro dự án.
  Bắt buộc trình bày theo cấu trúc 2 phần: Summary Target và Detail.
---

# Reporting Style Rule (Summary Target & Detail)

Mọi báo cáo quản trị trong `ProjectEP2P` (Weekly Status Report, Executive Summary, Audit Summary, Risk Review) bắt buộc tuân thủ cấu trúc **2 phần rõ rệt**:

## Phần 1: Summary Target (Tóm Tắt Mục Tiêu & Quyết Định Cấp Quản Lý)
Dành cho Sponsor, Steering Committee và PM đọc trong ≤ 60 giây:
1. **Overall RAG & Target Status:** Trạng thái tổng thể (`Green` / `Amber` / `Red` / `[TBD]` nếu thiếu dữ liệu) so với Baseline/Target của kỳ báo cáo.
2. **Key Highlights / Milestones Achieved:** 3–5 điểm hoàn thành nổi bật gắn `WBS-ID`.
3. **Top Risks, Blockers & Decisions Needed:** Các vấn đề cần lãnh đạo quyết định ngay (kèm Owner & Target Date).
4. **Next Period Target:** Mục tiêu trọng tâm kỳ tới gắn `WBS-ID` hoặc Sprint Goal.

## Phần 2: Detail (Chi Tiết Thực Thi & Bằng Chứng)
Dành cho PM, Tech Lead, BA, QA theo dõi và đối soát:
1. **Tiến độ theo WBS & Sprint:** Bảng đối chiếu Plan vs Actual theo từng `WBS-ID` và Sprint Task.
2. **Scope & Change Request Log:** Danh sách CR mở/đã duyệt và tác động đến Baseline.
3. **Risk & Issue Register Chi Tiết:** Mã rủi ro, xác suất/tác động, phương án ứng phó, bằng chứng nguồn.
4. **Action Items & Traceability Appendix:** Danh sách đầu việc tồn đọng (Ai làm — Làm gì — Hạn chót) và liên kết tài liệu nguồn.

## Quy Định Trình Bày
- Ngắn gọn, ưu tiên bảng biểu và gạch đầu dòng có cấu trúc.
- Mọi con số phải ghi rõ nguồn trích xuất; số liệu thiếu ghi `[TBD]`.
