# _inbox — Tiếp Nhận Tài Liệu Thô

Thư mục này dùng để lưu tạm các tài liệu đầu vào chưa phân loại hoặc chưa chuẩn hóa (SOW bản gốc, email trao đổi, ghi chú nhanh, file export từ Jira/Excel, v.v.).

## Quy Ước Đặt Tên
- `YYYY-MM-DD-<ten-tai-lieu>.md` (ví dụ: `2026-12-09-sow-draft-v1.md`)

## Luồng Xử Lý
1. Đặt tài liệu thô vào `_inbox/`.
2. Chạy skill tương ứng (`sow-to-wbs`, `srs-drafting`, `meeting-minutes`) để trích xuất vào thư mục chuẩn (`01-*` đến `05-*`).
3. Ghi nhận trạng thái vào bảng Intake Log bên dưới (không tự bịa ngày/nguồn).

## Intake Log

| Ngày nhận | Tên tệp trong `_inbox/` | Nguồn cung cấp | Đã chuyển sang tài liệu chuẩn | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `Pending` |
