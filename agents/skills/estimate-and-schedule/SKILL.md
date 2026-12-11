---
name: estimate-and-schedule
description: >-
  Use this skill after WBS Dictionary is ready to decompose Work Packages into
  an Activity List, generate a PERT Estimation Sheet (.xlsx) for the team to fill,
  and build the Master Schedule (Critical Path, Milestones, Buffer) plus Risk Register
  updates. Do not use for creating WBS Dictionary (use wbs-dictionary) or detailed Sprint
  User Stories/backlogs (use sprint-planning).
---

# Skill: Estimate & Schedule (PMI Schedule Management)

Chuyển hóa `02-planning/wbs-dictionary.md` thành **Phiếu ước lượng PERT** gửi đội thực thi (Chế độ A), sau đó tổng hợp số liệu đội thực thi thành **Master Schedule Baseline** và bổ sung rủi ro vào **Risk Register** (`02-planning/risk-register.md`) (Chế độ B).

## Đầu Vào Cần Đọc
1. `02-planning/wbs-dictionary.md` và `02-planning/wbs-baseline.md` (nguồn chân lý mã `WBS-X.Y.Z` và phụ thuộc cấp WBS).
2. `01-initiation/sow-summary.md` (hoặc SOW gốc trong `_inbox/`) để đối chiếu các mốc Milestone hợp đồng (nếu có).
3. `01-initiation/stakeholder-register.md` (tùy chọn — đọc ở Chế độ B để đối chiếu nhân sự theo vai trò, tách công suất nhân sự kiêm nhiệm và cổng phê duyệt RACI).
4. `02-planning/srs/` (nếu có — đọc đặc tả chi tiết).
5. *(Chế độ B)* File phiếu ước lượng đã được team điền số tại `02-planning/estimation-sheet.xlsx` hoặc `_inbox/`.
6. Nếu dự án không có sẵn các thư mục chuẩn trên, hỏi PM đường dẫn đầu vào/đầu ra trước khi thực hiện.

## Quy Trình Thực Hiện

### Chế độ A: Tạo Phiếu Ước Lượng PERT (Khi chưa có số liệu từ team)
1. **Define Activities (Phân rã Activity):**
   - Tách từng Work Package (`WBS-X.Y.Z`) trong `wbs-dictionary.md` thành các Activity cụ thể (dạng động từ hành động) cho từng vai trò (`BA`, `UI/UX`, `BE`, `FE`, `QA`, `DevOps`, `PM`).
   - Giữ nguyên mã `WBS-X.Y.Z` cha cho mọi Activity và đánh mã `ACT-001`, `ACT-002`...
   - Không tự ý tách thêm Activity kỹ thuật ngoài thực tế đội nhóm; chỉ tách bước ngắn `Thống nhất cấu trúc dữ liệu đầu vào/đầu ra FE–BE (Data Interface Spec)` hoặc dùng `SS + Lag` khi PM yêu cầu chạy song song BE–FE.
   - Đánh dấu `[Tech Spike]` cho các hạng mục tích hợp hoặc công nghệ mới cần khảo sát kỹ thuật trước khi chốt số.
2. **Sequence Activities (Xác định phụ thuộc & Đóng kín đồ thị CPM):**
   - Kế thừa đầy đủ mọi quan hệ phụ thuộc cấp WBS đã khai báo trong `02-planning/wbs-dictionary.md`.
   - Xác định quan hệ `Predecessor` (`FS`, `SS`, `FF`) đảm bảo **không hở đuôi (No Open Ends)**: mọi Activity QA phải nối về mốc chuẩn bị UAT, UAT Sign-off bắt buộc nối `FS` vào Gate Go/No-Go, và các Activity xuyên suốt (như Monitoring) nối `FF` vào mốc Go/No-Go.
   - Đánh dấu rõ phụ thuộc ngoài (`[External - Khách hàng]`) cho mọi hạng mục chờ khách hàng hoặc bên thứ ba.
3. **Xuất Phiếu Ước Lượng Excel (`02-planning/estimation-sheet.xlsx`):**
   - Dùng Python (`openpyxl`) tạo file Excel gồm các cột:
     `Activity ID | WBS-ID | Tên Work Package | Activity | Vai trò | Predecessor | O (Lạc quan) | M (Khả dĩ) | P (Bi quan) | PERT Expected | Độ lệch chuẩn | Giả định / Rủi ro`
   - **Tuyệt đối để trống** 3 cột `O`, `M`, `P` để đội kỹ thuật điền (không tự bịa số Man-days).
   - Gắn sẵn công thức Excel ở cột `PERT Expected`: `=IF(COUNTA(G2:I2)=3, (G2+4*H2+I2)/6, "")` và cột `Độ lệch chuẩn`: `=IF(COUNTA(G2:I2)=3, (I2-G2)/6, "")` (dùng dấu phẩy `,` chuẩn OpenXML).
   - Nếu tạo sheet tổng hợp tiến độ điền phiếu, dùng điều kiện đếm `>=0` (không dùng `>0`) để vẫn ghi nhận các Activity có `0` Man-days là đã điền.
   - Hiển thị Artifact danh sách Activity để PM duyệt trước khi xuất file `.xlsx`.

### Chế độ B: Lập Master Schedule (Sau khi team đã điền `O, M, P`)
1. **Đọc phiếu ước lượng đã điền:**
   - Dùng Python (`openpyxl`, `data_only=True`) đọc toàn bộ dữ liệu; báo ngay nếu còn dòng nào chưa điền `O, M, P` (ghi `[TBD]`).
2. **Quy đổi Effort sang Duration & Tính Đường Găng:**
   - Tính tổng Man-days theo từng vai trò và từng Work Package.
   - Hỏi PM (nếu chưa cung cấp): **Ngày khởi chạy**, **Số nhân sự theo từng vai trò**, **Hệ số tập trung** (75–80% là mức tham chiếu — chỉ áp dụng khi PM xác nhận, nếu chưa chốt ghi `[TBD]`) và **Tỷ lệ Buffer/Contingency** (15–20% cho các hạng mục có độ lệch chuẩn lớn là mức tham chiếu — chỉ áp dụng khi PM xác nhận, nếu chưa chốt ghi `[TBD]`).
   - Xác định **Đường găng (Critical Path)** và đối chiếu ngày hoàn thành dự kiến với mốc Milestone trong SOW.
   - Nếu vượt mốc SOW, đề xuất rõ 2–3 phương án nén tiến độ (**Fast Tracking**, **Crashing**, hoặc **Chia pha bàn giao**) kèm đánh đổi rủi ro/chi phí.
3. **Duyệt Artifact & Xuất Tệp:**
   - Hiển thị Artifact để PM duyệt trước.
   - Sau khi PM duyệt, lưu `02-planning/master-schedule.md`, xuất `02-planning/master-schedule.xlsx` và chỉ bổ sung (append, không ghi đè) các rủi ro/phụ thuộc ngoài mới phát hiện vào `02-planning/risk-register.md`.

## Tiêu Chuẩn Kiểm Tra Đầu Ra (Checklist)
- [ ] 100% Work Package trong `wbs-dictionary.md` đều có ít nhất 1 Activity tương ứng, giữ đúng mã `WBS-X.Y.Z`.
- [ ] Không tự bịa số `O, M, P` ở Chế độ A; công thức PERT trong file Excel hoạt động đúng, không lỗi `#VALUE!`.
- [ ] Ở Chế độ B, tách rõ Effort (Man-days) và Duration (ngày lịch), chỉ rõ Critical Path và không bịa ngày bắt đầu nếu PM chưa cung cấp.