---
name: meeting-minutes
description: >-
  Use this skill when converting raw meeting notes or transcripts into structured
  Minutes of Meeting (MoM) with decisions, WBS-linked action items, risks, and scope alerts.
  Do not use for periodic project status reports (use weekly-status-report),
  building Stakeholder/RACI registers (use stakeholder-raci), or pre-workshop
  agendas (use workshop-prep).
---

# Skill: Meeting Minutes (MoM)

Chuẩn hóa ghi chú cuộc họp hoặc transcript thô thành Biên bản cuộc họp (MoM) tại `04-monitoring-control/meeting-minutes/YYYY-MM-DD-<chu-de>.md`.

## Đầu Vào Cần Đọc
1. Ghi chú/transcript cuộc họp (trong `_inbox/` hoặc do người dùng cung cấp).
2. Mẫu chuẩn tại `00-templates/tpl-meeting-minutes.md`.
3. `02-planning/wbs-baseline.md` (để gắn `WBS-ID` và kiểm tra phát sinh ngoài phạm vi).
4. `01-initiation/stakeholder-register.md` (tùy chọn — đối chiếu chuẩn họ tên, đơn vị 2 bên, lịch họp định kỳ và thẩm quyền duyệt RACI).

## Quy Trình Thực Hiện

1. **Thông Tin Chung Cuộc Họp:**
   - Ngày giờ, thành phần tham dự, chủ trì, mục tiêu cuộc họp (thiếu mục nào ghi `[TBD]`, không tự điền danh sách người tham dự).

2. **Tóm Tắt Thảo Luận & Quyết Định Đã Chốt (Decisions):**
   - Tách riêng **Key Decisions** (Quyết định cuối cùng) khỏi nội dung trao đổi thông thường.
   - Gắn `WBS-ID` liên quan cho từng quyết định.

3. **Bảng Action Items (Động Từ Hành Động):**
   - Mỗi Action Item phải ghi: `ID`, `WBS-ID`, `Nội dung hành động (bắt đầu bằng động từ)`, `Owner` (`[TBD]` nếu họp chưa chốt người), `Due Date` (`[TBD]` nếu chưa chốt ngày), `Status`.

4. **Phát Hiện Rủi Ro & Cảnh Báo Phạm Vi (Scope / Risk Signals):**
   - Nếu trong cuộc họp có yêu cầu mới chưa thuộc WBS Baseline: gắn cờ `[OUT-OF-SCOPE CANDIDATE]` và đề xuất chạy skill `change-request` để lập phiếu tại `04-monitoring-control/change-requests/`.
   - Nếu có blocker/rủi ro mới: đề xuất chạy skill `risk-tracker` để cập nhật (append, không ghi đè) vào `02-planning/risk-register.md`.

5. **Duyệt Artifact & Lưu Tệp:**
   - Hiển thị Artifact bản nháp để PM duyệt trước khi lưu chính thức vào `04-monitoring-control/meeting-minutes/YYYY-MM-DD-<chu-de>.md`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Mọi Action Item đều bắt đầu bằng động từ và gắn `WBS-ID` (hoặc `[GENERAL]`/`[PENDING-CR]`).
- [ ] Không suy diễn quyết định hoặc gán Owner/Deadline nếu cuộc họp chưa thống nhất.
- [ ] Lưu đúng thư mục `04-monitoring-control/meeting-minutes/`.
