---
name: wbs-dictionary
description: >-
  Use this skill after WBS Baseline is validated to build a PMI WBS Dictionary
  (Scope Description, Deliverables, Acceptance Criteria, 8/80 check) from
  02-planning/wbs-baseline.md and export a 2-sheet Excel workbook linked via XLOOKUP.
  Do not use for decomposing SOW from scratch (use sow-to-wbs), Sprint tasks
  (use sprint-planning), or PERT estimation/Master Schedule (use estimate-and-schedule).
---

# Skill: WBS Dictionary (PMI Scope Baseline)

Đặc tả chi tiết 100% Work Package từ `02-planning/wbs-baseline.md` thành **WBS Dictionary chuẩn PMI** và xuất workbook 2 sheet liên kết tự động bằng `XLOOKUP`.

## Đầu Vào Cần Đọc
1. `02-planning/wbs-baseline.md` (nguồn chân lý về mã `WBS-X.Y.Z`).
2. File SOW gốc trong `_inbox/` (để đối chiếu thêm ngữ cảnh chi tiết khi cần).

## Quy Trình Thực Hiện

1. **Đặc tả 100% Work Package (cấp lá):**
   - Khớp tuyệt đối mọi mã `WBS-X.Y.Z` từ `02-planning/wbs-baseline.md`; không thêm bớt mã và không chuyển thành task kỹ thuật của dev.
   - Các trường bắt buộc: `WBS-ID | Giai đoạn | Tên Work Package (Danh từ) | Mô tả phạm vi (Bao gồm & Loại trừ) | Sản phẩm bàn giao (Deliverables) | Acceptance Criteria | Owner | Phụ thuộc | Giả định & Ràng buộc | Ước lượng (Man-days) | SOW Ref / SRS Ref`.
   - Acceptance Criteria phải cụ thể, kiểm chứng được. Các thông tin chưa có trong đầu vào ghi `[TBD]`.

2. **Kiểm tra Quy tắc 8/80 & Điểm Mơ Hồ:**
   - Thêm mục nhận xét cuối tài liệu chỉ ra các Work Package quá lớn (nên tách) hoặc quá nhỏ mang tính task lẻ (nên gộp), cùng các điểm cần làm rõ (nếu có).

3. **Duyệt Artifact & Xuất Workbook 2 Sheet (`XLOOKUP`):**
   - Hiển thị Artifact bản Markdown để PM duyệt trước.
   - Sau khi PM duyệt, lưu `02-planning/wbs-dictionary.md` và dùng Python (`openpyxl`) tạo `02-planning/wbs-scope-baseline.xlsx` gồm 2 sheet:
     - `WBS_3_Cap`: dữ liệu tĩnh từ `02-planning/wbs-baseline.md`.
     - `WBS_Dictionary`: các cột `Giai đoạn`, `Tên Work Package`, `Owner`, `Phụ thuộc`, `Ước lượng`, `SOW Ref` dùng công thức `=_xlfn.XLOOKUP(...)` (dấu phẩy `,` chuẩn OpenXML để Excel 365 và Google Sheets tự nhận đúng theo locale máy người dùng) tham chiếu về `WBS_3_Cap` theo `WBS-ID`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] 100% mã `WBS-X.Y.Z` khớp tuyệt đối với `02-planning/wbs-baseline.md`.
- [ ] Mọi Work Package có Acceptance Criteria kiểm chứng được và không có số liệu tự bịa (`[TBD]`).
- [ ] Công thức `XLOOKUP` trong `wbs-scope-baseline.xlsx` không bị lỗi `#NAME?` hoặc `#N/A`.