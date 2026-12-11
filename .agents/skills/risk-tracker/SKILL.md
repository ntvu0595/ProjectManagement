---
name: risk-tracker
description: >-
  Use this skill to create, score (Probability x Impact), and update
  02-planning/risk-register.md (Risks, Issues, Assumptions, Dependencies)
  with mitigation and contingency plans. Do not use for read-only risk auditing
  (use risk-analyst) or weekly status reporting (use weekly-status-report).
---

# Skill: Risk & RAID Register Management (PMI)

Khởi tạo và cập nhật có kiểm soát `02-planning/risk-register.md` theo chuẩn đánh giá Xác suất × Tác động (P×I) và kế hoạch ứng phó.

## Đầu Vào Cần Đọc
1. `02-planning/risk-register.md` (nếu đã tồn tại — bắt buộc đọc để cập nhật/append, tuyệt đối không xóa lịch sử cũ).
2. `02-planning/master-schedule.md`, `02-planning/wbs-dictionary.md` và `01-initiation/stakeholder-register.md` (lấy `STK-ID`/Owner hợp lệ).
3. Các ghi chú mới từ `04-monitoring-control/meeting-minutes/` hoặc `_inbox/` (nếu PM chỉ định).

## Quy Trình Thực Hiện
1. **Nhận diện & Phân loại:** Tách rõ `Risk` (chưa xảy ra), `Issue` (đã xảy ra), `Assumption` (giả định) và `Dependency` (phụ thuộc ngoài/nội bộ); gắn mã duy nhất kế thừa đúng chuẩn hiện có trong tệp (`R-XX` cho Risk, `ISS-XX` cho Issue, `ASM-XX`/`DEP-XX` cho Assumption/Dependency; chỉ dùng `RSK-XXX` nếu khởi tạo tệp mới) và mã `WBS-X.Y.Z` liên quan. Giữ nguyên cấu trúc bảng đang dùng trong `02-planning/risk-register.md`.
2. **Chấm điểm & Lập phương án ứng phó:**
   - Chấm `Xác suất (P: 1–5)` × `Tác động (I: 1–5)` = `Score` (`1–4: Low`, `5–9: Medium`, `10–15: High`, `16–25: Critical`).
   - Với mọi mục `High` / `Critical`, bắt buộc có đủ: **Kế hoạch giảm thiểu (Mitigation)**, **Phương án dự phòng (Contingency)**, **Owner** (lấy từ `stakeholder-register.md`, chưa có ghi `[TBD]`) và **Hạn xử lý** (`[TBD]` nếu chưa chốt).
3. **Duyệt Artifact & Cập nhật Tệp:**
   - Hiển thị diff/Artifact (nêu rõ mục Thêm mới, Cập nhật trạng thái, hoặc Đóng) để PM duyệt trước khi ghi vào `02-planning/risk-register.md`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Không ghi đè mất các mã rủi ro/vấn đề cũ (`R-XX`/`ISS-XX`/`RSK-XXX`; mục đã xử lý đổi trạng thái sang `Closed`, không xóa dòng).
- [ ] Mọi mục `High`/`Critical` có đủ Mitigation, Contingency và gắn `WBS-ID` liên quan.
- [ ] Không tự bịa tên Owner hoặc ngày hạn chót (ghi `[TBD]` nếu chưa xác nhận).