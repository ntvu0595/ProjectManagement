---
name: stakeholder-raci
description: >-
  Use this skill to build 01-initiation/stakeholder-register.md and a 4-sheet
  01-initiation/stakeholder-register.xlsx (Stakeholder Register, RACI Matrix,
  Communication Plan, Kickoff Open Items) from a coordination appendix, org chart,
  kickoff list, or raw stakeholder input in _inbox/. Do not use for summarizing
  SOW scope (use sow-summary) or recording meeting minutes (use meeting-minutes).
---

# Skill: Stakeholder Register, RACI & Communication Plan (PMI)

Trích xuất và chuẩn hóa danh sách các bên liên quan, ma trận trách nhiệm (RACI), kế hoạch giao tiếp và danh sách mục cần chốt Kickoff từ tài liệu đầu vào của dự án ra song song `01-initiation/stakeholder-register.md` và `01-initiation/stakeholder-register.xlsx`.

## Đầu Vào Cần Đọc
1. Tài liệu quy trình phối hợp, phụ lục nhân sự, sơ đồ tổ chức (`.docx`, `.pdf`, `.xlsx`, `.md`) trong `_inbox/` hoặc danh sách thô PM cung cấp.
2. `02-planning/master-schedule.md` (tùy chọn — đọc nếu đã có để ánh xạ RACI khớp đúng các cổng phê duyệt/Milestone thực tế).
3. Nếu dự án chưa có thư mục `_inbox/` hoặc `01-initiation/`, hỏi PM đường dẫn đầu vào/đầu ra trước khi thực hiện.

## Quy Trình Thực Hiện

1. **Trích xuất chính xác từ tài liệu gốc:**
   - Nếu là `.docx`, dùng Python (`python-docx`, hoặc `zipfile` + `xml.etree.ElementTree` nếu máy chưa cài `python-docx`) đọc toàn bộ bảng biểu và đoạn văn; nếu là `.xlsx`, dùng `openpyxl` (`data_only=True`).
   - Tự nhận diện tên **Bên Khách hàng** và **Bên Triển khai** theo đúng tài liệu gốc. Nếu phát hiện tệp gốc viết lẫn nhiều tên/ký hiệu khác nhau cho cùng một bên, cảnh báo để PM chọn tên chuẩn.
   - Tuyệt đối không tự bịa họ tên, email, số điện thoại hay lịch họp không có trong đầu vào — mọi trường thiếu ghi `[TBD]` (giữ nguyên `TBU` nếu tài liệu gốc ghi vậy).

2. **Chuẩn hóa nội dung thành 4 phần (`01-initiation/stakeholder-register.md`):**
   - **Phần 1 — Stakeholder Register:** Tách rõ bảng **Bên Khách hàng** và bảng **Bên Triển khai**, gồm các cột: `STK-ID | Bên | Họ và tên | Chức vụ / Vai trò | Mã NV / Email / SĐT | Trách nhiệm chính | Power | Interest | Chiến lược tương tác (Manage Closely / Keep Satisfied / Keep Informed / Monitor) | Ghi chú kiêm nhiệm`.
   - **Phần 2 — Ma trận RACI theo các Cổng duyệt chính:** Ánh xạ `R / A / C / I` theo đúng thẩm quyền trong tài liệu gốc cho các cổng chính (Hợp đồng/Thanh lý, Scope & Schedule Baseline, SRS/Thiết kế, Change Request/CCB, UAT Sign-off, Gate Go/No-Go). Đảm bảo mỗi cổng có rõ người chịu trách nhiệm cuối (`A` — Accountable, ghi chú nếu đồng phê duyệt).
   - **Phần 3 — Communication Plan & Quy trình thay đổi:** Trích nguyên văn các cuộc họp định kỳ, thành phần tham dự, kênh, mục tiêu, tần suất/thời gian và người chủ trì từ tài liệu gốc (thiếu ghi `[TBD]`).
   - **Phần 4 — Kickoff Open Items & Lưu ý nguồn lực:** Liệt kê các mục `[TBD]`/`TBU`, vai trò còn thiếu, và **đánh dấu rõ các nhân sự kiêm nhiệm nhiều vai trò** để PM tách tỷ lệ công suất chính xác khi chạy `estimate-and-schedule`.

3. **Duyệt Artifact & Xuất song song Markdown + Excel 4 Sheet:**
   - Hiển thị Artifact bản Markdown để PM duyệt trước khi ghi tệp chính thức.
   - Sau khi PM duyệt, lưu `01-initiation/stakeholder-register.md` và dùng Python (`openpyxl`) xuất đồng bộ `01-initiation/stakeholder-register.xlsx` gồm 4 sheet (định dạng header rõ ràng, `wrap_text=True`, freeze header, autofilter):
     - `1_Stakeholder_Register`: Toàn bộ nhân sự 2 bên (nguồn tĩnh, có cột `Bên` để lọc nhanh).
     - `2_RACI_Matrix`: Ma trận RACI kèm cột cuối kiểm tra số lượng chữ `A` bằng công thức `=COUNTIF(...)` chuẩn OpenXML (dấu phẩy `,`).
     - `3_Communication_Plan`: Bảng kế hoạch giao tiếp & quy trình CCB.
     - `4_Kickoff_Open_Items`: Bảng checklist các mục `[TBD]`/`TBU` và lưu ý nhân sự kiêm nhiệm cần chốt khi Kickoff (`Hạng mục | Chi tiết thiếu | Bên phụ trách | Hạn chốt | Trạng thái`).

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] Không bỏ sót bất kỳ nhân sự, trách nhiệm hoặc lịch họp nào có trong tài liệu gốc.
- [ ] Không tự bịa thông tin liên hệ, chức danh hoặc lịch họp (thiếu ghi `[TBD]`).
- [ ] Ma trận RACI khớp đúng thẩm quyền gốc; công thức `COUNTIF` trên sheet `2_RACI_Matrix` chạy đúng, không lỗi Excel.
- [ ] Đã ghi chú rõ các nhân sự kiêm nhiệm nhiều vai trò ở sheet `4_Kickoff_Open_Items`.