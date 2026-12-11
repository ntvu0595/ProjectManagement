---
name: srs-drafting
description: >-
  Use this skill when drafting or updating Software Requirements Specifications (SRS)
  from workshop notes, SOW, and WBS Baseline, ensuring every requirement maps to a WBS-ID.
  Do not use for WBS Baseline (use sow-to-wbs) or WBS Dictionary (use wbs-dictionary).
---

# Skill: SRS Drafting (Traceable to WBS)

Soạn thảo hoặc cập nhật tài liệu Đặc tả Yêu cầu Hệ thống (SRS) trong `02-planning/srs/` dựa trên ghi chú workshop và WBS Baseline.

## Đầu Vào Cần Đọc
1. `02-planning/wbs-baseline.md` (nguồn chuẩn `WBS-ID`) và `02-planning/wbs-dictionary.md` (nếu có).
2. Các biên bản/ghi chú kết quả đã chốt sau họp tại `02-planning/workshop-notes/` (`YYYY-MM-DD-workshop-*.md`) hoặc `_inbox/` *(không lấy câu hỏi mở trong tệp chuẩn bị `WS-XX-*-prep.md` làm yêu cầu đã duyệt)*.
3. Mẫu chuẩn tại `00-templates/tpl-srs.md`.
4. `01-initiation/stakeholder-register.md` (tùy chọn — tra cứu thẩm quyền Sign-off SRS theo RACI).

## Quy Trình Thực Hiện

1. **Ánh Xạ Nghiệp Vụ Về `WBS-ID`:**
   - Đọc workshop notes và gom yêu cầu theo từng `WBS-ID` trong `wbs-baseline.md`.
   - Nếu phát hiện yêu cầu từ workshop **không nằm trong WBS Baseline**: tách riêng vào mục **Out-of-Scope / Change Request Candidates** (`[PENDING-CR]`) và đề xuất chạy skill `change-request`, không tự ý hợp thức hóa vào Baseline.

2. **Chuẩn Hóa Mã Yêu Cầu & Đặc Tả:**
   - Đặt mã yêu cầu duy nhất: `REQ-<WBS>-01` (ví dụ: `REQ-2.1-01`) hoặc `FR-XX` / `NFR-XX` kèm cột **`WBS-ID`**.
   - Với mỗi Functional Requirement, nêu rõ: Actor, Pre-condition, Main Flow, Exception/Validation Rules, Acceptance Criteria (kiểm thử được) và Nguồn trích dẫn (Workshop note ngày nào / SOW mục nào).
   - Nêu rõ Non-Functional Requirements (bảo mật, phân quyền, hiệu năng, audit log) nếu có dữ liệu đầu vào; phần chưa chốt ghi `[TBD]`.

3. **Lập Bảng Truy Vết (RTM Snippet):**
   - Tạo bảng `REQ-ID` ↔ `WBS-ID` ↔ `Workshop/SOW Source` ↔ `Priority` ↔ `Status` (`Draft` / `Reviewed` / `Baselined`).

4. **Duyệt Artifact & Lưu Tệp:**
   - Hiển thị Artifact bản nháp để PM/BA duyệt trước khi lưu SRS Baseline.
   - Sau khi được duyệt, lưu tại `02-planning/srs/srs-<ten-phan-he>.md` (hoặc `02-planning/srs/README.md` cho chỉ mục tổng).
   - Gợi ý PM chạy subagent `srs-validator` kiểm định độc lập SRS trước khi ký Sign-off và chuyển sang `sprint-planning`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Mọi yêu cầu trong SRS đều gắn `WBS-ID` hợp lệ hoặc đánh dấu `[PENDING-CR]`.
- [ ] Acceptance Criteria cụ thể, đo lường/kiểm thử được (sẵn sàng cho Gate DoR và UAT).
- [ ] Các thông số SLA/hiệu năng chưa xác nhận đều để `[TBD]`, không tự đoán.
