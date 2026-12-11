---
name: workshop-prep
description: >-
  Use this skill before requirement workshops to prepare a time-boxed agenda,
  WBS-aligned business discovery questions, assumptions to validate, and exit
  goals in 02-planning/workshop-notes/. Do not use for post-meeting minutes
  (use meeting-minutes) or drafting SRS specifications (use srs-drafting).
---

# Skill: Workshop Preparation (Requirement Discovery)

Chuẩn bị tài liệu dẫn dắt buổi Discovery Workshop theo từng phân hệ `WBS-X.Y.Z` để khai thác đủ nghiệp vụ trước khi viết SRS.

## Đầu Vào Cần Đọc
1. `02-planning/wbs-dictionary.md` và `01-initiation/sow-summary.md` (lấy phạm vi & Acceptance Criteria sơ bộ của phân hệ cần họp).
2. `01-initiation/stakeholder-register.md` (chọn đúng đầu mối nghiệp vụ & kỹ thuật cần mời theo RACI).
3. `02-planning/master-schedule.md` (tùy chọn — bám thứ tự ưu tiên trên Đường găng).

## Quy Trình Thực Hiện
1. **Xác định phạm vi buổi họp:** Liệt kê các `WBS-X.Y.Z` mục tiêu và các hạng mục **Out-of-Scope** cần nhắc lại để tránh lan man.
2. **Lập tài liệu chuẩn bị (`02-planning/workshop-notes/WS-XX-<phan-he>-prep.md`):**
   - **Thông tin & Thành phần mời:** Thời lượng dự kiến, Chủ trì, Danh sách mời lấy từ `stakeholder-register.md` (thiếu ghi `[TBD]`).
   - **Agenda theo khung thời gian (Time-boxed):** Chia rõ thời lượng từng phần và mục tiêu cần chốt.
   - **Bộ câu hỏi khai thác nghiệp vụ (gắn `WBS-X.Y.Z`):** Chia 5 nhóm: Luồng nghiệp vụ chính (As-Is/To-Be), Quy tắc & ngoại lệ (Business Rules), Phân quyền & Luồng duyệt, Dữ liệu đầu vào/ra & Báo cáo, Tích hợp & Phi chức năng.
   - **Giả định cần xác nhận (Assumptions to Validate):** Liệt kê các điểm chưa rõ để khách hàng xác nhận Đúng/Sai ngay trong buổi họp.
   - **Tiêu chí hoàn thành Workshop (Exit Criteria):** Danh sách đầu ra tối thiểu phải chốt để đủ điều kiện chạy `srs-drafting`.
3. **Duyệt Artifact & Lưu Tệp:** Hiển thị Artifact để PM/BA duyệt trước khi lưu vào `02-planning/workshop-notes/`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Mọi câu hỏi đều gắn mã `WBS-X.Y.Z` rõ ràng và bám đúng phạm vi SOW.
- [ ] Không tự bịa ngày họp hay tên người tham dự ngoài `stakeholder-register.md` (thiếu ghi `[TBD]`).
- [ ] Có mục Exit Criteria rõ ràng để chuyển tiếp sang `srs-drafting`.