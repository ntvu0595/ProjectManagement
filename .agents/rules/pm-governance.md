---
trigger: always_on
---

# PM Governance Rule (Always On)

Mọi hoạt động phân tích, soạn thảo, rà soát và báo cáo trong workspace `ProjectEP2P` bắt buộc tuân thủ các quy tắc quản trị Hybrid (PMI + Agile) sau:

1. **Tách Bạch WBS (Danh Từ) và Sprint Task (Động Từ):**
   - WBS Item phải đặt tên bằng **cụm danh từ** mô tả sản phẩm/kết quả bàn giao (Deliverable).
   - Sprint Task phải đặt tên bắt đầu bằng **động từ hành động** mô tả công việc thực thi.
   - Không trộn lẫn cấu trúc Deliverable của PMI với Task thực thi của Agile.

2. **Truy Vết Theo Mã `WBS-ID`:**
   - Mọi yêu cầu (SRS/User Story), Sprint Task, Test Case UAT, Biên bản quyết định và Change Request đều phải tham chiếu ít nhất một mã `WBS-X.Y(.Z)` hợp lệ trong `02-planning/wbs-baseline.md`.
   - Hạng mục chưa có `WBS-ID` phải gắn nhãn `[UNMAPPED]` hoặc `[PENDING-CR]`.

3. **Không Bịa Số Liệu (Zero Fabrication Policy):**
   - Tuyệt đối không tự tạo số liệu `% hoàn thành`, story points, velocity, ngày mốc, chi phí, số lượng bug, tên người phụ trách hoặc trạng thái RAG khi không có dữ liệu xác thực trong workspace hoặc do người dùng cung cấp.
   - Mọi thông tin thiếu phải đánh dấu rõ ràng bằng `[TBD]` kèm chỉ dẫn nguồn cần xác nhận.
   - Mọi nhận định hoặc con số tổng hợp phải dẫn chiếu tệp nguồn cụ thể.

4. **Kiểm Soát Nguồn Tài Liệu:**
   - Tài liệu thô mới tiếp nhận phải đặt tại `_inbox/` trước khi phân loại vào các thư mục `01-*` đến `06-*`.
   - Không ghi đè làm mất lịch sử phê duyệt trong `01-initiation/` và `04-monitoring-control/change-requests/` khi chưa có xác nhận của PM.
