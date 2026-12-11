# SOW Summary — ProjectEP2P (Initiation Baseline v1.0)

> [!IMPORTANT]
> - **Trạng thái Baseline:** `SOW Summary Baseline v1.0 — Đã duyệt bởi PM` | **Ngày chốt:** `2026-12-10`
> - **Tài liệu nguồn (SOW Source):** `_inbox/EP2P_SOW.xlsx` — Sheet `Scope & Cost` (`1` sheet hiển thị, `0` dòng ẩn, `49` vùng ô gộp đã giải gộp fill-down, `Rows 1–109`).
> - **Tài liệu đối chiếu mã WBS:** `02-planning/wbs-baseline.md` *(WBS Baseline v1.0 — gắn tham chiếu cấp `WBS-X.Y`)*.
> - **Nguyên tắc Zero Fabrication:** 100% nội dung bám sát tệp SOW gốc kèm tọa độ `[Row X]`; mọi thông tin pháp lý, ngày mốc hoặc điều khoản không có trong tệp Excel được đánh dấu `[TBD]`.

---

## 1. Thông Tin Tổng Quan Dự Án

| Hạng mục | Nội dung trích xuất từ SOW | Tham chiếu / Ghi chú |
| :--- | :--- | :--- |
| **Tên dự án** | Hệ thống EP2P (`ProjectEP2P`) | `_inbox/EP2P_SOW.xlsx` (Sheet `Scope & Cost`) |
| **Khách hàng** | **ABCD** *(tên pháp nhân đầy đủ trên hợp đồng: `[TBD]`)* | `[Row 4, 7, 12, 25, 55, 57]` |
| **Đơn vị triển khai (Vendor)** | **UNIT** *(tên pháp nhân đầy đủ trên hợp đồng: `[TBD]`)* | `[Row 28]` |
| **Số hợp đồng / Phiên bản SOW** | `[TBD — Không có trong tệp Excel]` | Cần bổ sung từ Hợp đồng chính thức |
| **Ngày hiệu lực hợp đồng** | `[TBD — Không có trong tệp Excel]` | Cần bổ sung từ Hợp đồng chính thức |
| **Thời gian thực hiện / Mốc Go-Live theo SOW** | `[TBD — Tệp SOW Excel không quy định thời lượng hay ngày Go-Live mục tiêu]` | Tham chiếu lập lịch ở `02-planning/master-schedule.md` |
| **Mục tiêu phạm vi chính** | Triển khai gói phần mềm chuẩn EP2P (`EP015`), tùy biến & xây dựng mới 13 phân hệ nghiệp vụ/tích hợp (`EP001`–`EP013`), thực hiện kiểm thử nghiệm thu UAT (`EP014`) và gói hỗ trợ sau Go-Live (`EP016`). | `[Row 2–107]` |
| **Tổng giá trị SOW** | **`3,600,000,000 VND`** *(Tổng 16 hạng mục `EP001`–`EP016`: `3,814,433,000 VND`; Chiết khấu dịch vụ `EP107`: `-214,433,000 VND`)* | `[Row 108–109]` |

---

## 2. Phạm Vi Trong Hợp Đồng (In-Scope)

Tổng hợp đầy đủ **16 hạng mục phạm vi (`EP001`–`EP016`)** và **1 khoản mục chiết khấu thương mại (`EP107`)** trong `_inbox/EP2P_SOW.xlsx` (`Rows 2–109`), đối chiếu với mã **`WBS-X.Y`** tại `02-planning/wbs-baseline.md`:

| Mã SOW | Phân hệ / Hạng mục (Nguyên văn SOW) | Tóm tắt phạm vi hiện hữu (Cột C) & Yêu cầu phát triển/tùy biến (Cột D) | Tham chiếu SOW | Mã `WBS-X.Y` ánh xạ | Chi phí SOW (VND) |
| :--- | :--- | :--- | :--- | :--- | ---: |
| `EP001` | Phân Hệ Quản Lý Ngân Sách (Budget Management) | Quản lý danh mục hạng mục chi phí & cây ngân sách 3 cấp; lập kế hoạch ngân sách đầu năm; điều chỉnh tăng/giảm ngân sách (quy trình duyệt tối thiểu 3 bước, thêm mới hạng mục khi đang dùng, hạng mục tính theo `%`/công thức); điều chuyển ngân sách; đính kèm file diễn giải PnL `20–25MB` vào Budget Final gửi BOD; import hàng loạt & tùy biến UI/UX, cột hiển thị, xét duyệt theo ABCD. | `[Row 2–14]` | `WBS-2.1` | 293,606,000 |
| `EP002` | Phân Hệ Phê Duyệt Sử Dụng Chi Phí (Expense Approval - Proposal) | **Xây dựng mới theo yêu cầu:** Chức năng yêu cầu sử dụng chi phí giải trình trước khi tạo PR. | `[Row 15]` | `WBS-2.2` | 136,490,000 |
| `EP003` | Phân Hệ Quản Lý Quy Trình Mua Hàng (Procurement Management) | Quản lý cây danh mục hàng hóa (import, mở rộng hạng mục mới kèm diễn giải, phân nhóm luồng Procurement/Admin); Manage Catalog (upload & gia hạn bảng giá hợp đồng nguyên tắc); PR Shopping List (bổ sung Supplier & list giá, kiểm soát ngân sách theo Brand, đặt VPP đa cửa hàng); Purchase Requisition (luồng có PO/HĐ & nhỏ lẻ, import, phân bổ Brand/Store, đóng PR hoàn ngân sách, lọc PR pending, tracking tiến trình & TAT); Purchase Order (đánh dấu PO cần HĐ thông báo Legal, đóng PO hoàn ngân sách về PR); Goods Receipt (tách Goods và 2 loại Service trả tiền/trả hàng, xử lý vượt PO `>5%` hoặc `>50tr` qua extra PR/PO & `1 GR` nhiều PO, import xuất hàng thực tế cho Finance hoàn ngân sách). | `[Row 16–43]` | `WBS-3.2` | 473,470,000 |
| `EP004` | Phân Hệ Thông Tin Hợp Đồng Và Tạo Hợp đồng theo template (Contract Management) | **Xây dựng mới theo yêu cầu:** Quản lý file template hợp đồng kết nối `PO – Hợp đồng – Payment – Thanh lý`; quy trình phê duyệt & danh sách trạng thái hợp đồng (`Đã tạo`, `Đã duyệt`, `Đã hoàn thành`); quản lý lịch thanh toán sinh động theo điều khoản hợp đồng (`Payment Term`). | `[Row 44–46]` | `WBS-3.3` | 170,613,000 |
| `EP005` | Phân Hệ Quản Lý Và Phê Duyệt Nhà Cung Cấp (Vendor Approval) | **Xây dựng mới theo yêu cầu:** Vendor Pool (NCC hiện hữu & tạo mới); quy trình phê duyệt vendor và tích hợp tạo mã NCC trên Oracle; Vendor Rating (đánh giá & thẩm định NCC). | `[Row 47–49]` | `WBS-3.1` | 200,489,000 |
| `EP006` | Phân Hệ Quản Lý Xuất Nhập Tồn (Inventory Management) | Quản lý hàng tồn kho (`Manage Inventory`) và nhập số lượng xuất kho thực tế. | `[Row 50–51]` | `WBS-3.4` | 90,994,000 |
| `EP007` | Phân Hệ Quản Lý Thanh Toán (Payment Management) | Thanh toán chi phí chung (`Payment General Expense`: đọc Hóa đơn điện tử từ file XML, ghi nhận Trước VAT/VAT/Sau VAT, bổ sung trường invoice, xem trực tiếp file đính kèm, địa chỉ store giao VPP/dụng cụ, store code/name theo COA, cảnh báo & UI/UX ABCD, Finance staff check Deposit trước FM duyệt, phân công PIC theo account/loại chứng từ, xem PO & add Goods Receipt trực tiếp trên màn hình Payment, xuất Excel `Expense To Be Charged To`); `Payment PO` đa nguồn (cột chi phí phân bổ nhiều tháng); `Payment PR` không qua PO (box tìm kiếm & sao chép mã PR/PO khi tạo New Payment); `Payment Advance/Deposit` & `Payment Cash Advance Clearance`; tích hợp 2 chiều với Oracle Financials (OF) đẩy lệnh thanh toán và nhận trạng thái trừ ngân sách. | `[Row 52–69]` | `WBS-4.1` | 363,974,000 |
| `EP008` | Tích Hợp Giao Tiếp Với Các Hệ Thống Khác (Integration) | Tích hợp 5 hệ thống ngoài: (1) Hệ thống thanh toán/kế toán `Oracle ERP` `[Row 70]`; (2) Hệ thống nhân sự `[Row 71]`; (3) Quy trình phê duyệt `BPM Engine` `[Row 72]`; (4) Mạng lưới tổ chức `[Row 73]`; (5) `AD/LDAP` `[Row 74]`. | `[Row 70–74]` | `WBS-4.2` | 180,406,000 |
| `EP009` | Di Chuyển Data Hiện Có Vào Hệ Thống (Data Migration) | (1) Chuyển đổi `Data Ongoing` đang chưa hoàn thành: `BUDGET, PR, PO, GR` `[Row 75]`; (2) Chuyển đổi `Master Data` hiện có: `Quotation, Contract, Vendor/Supplier` `[Row 76]`. | `[Row 75–76]` | `WBS-4.3` | 32,047,000 |
| `EP010` | Danh mục dữ liệu dùng chung (Master Data) | 10 danh mục hiện hữu (`Expense Type`, `Account Code`, `Cost Center`, `Allocate Expense Type`, `Allocate Account Code`, `Goods/Service Category`, `Unit of Measure`, `City Management`, `Bank`, `Branch Management`) và 2 yêu cầu phát triển: phân cấp `Cost Center` thuộc `Department` (`Store` thuộc `Brand`) `[Row 77]` và `Address` quản lý địa chỉ văn phòng/Brand/Store giao nhận hàng `[Row 78]`. | `[Row 77–86]` | `WBS-1.2` | 227,484,000 |
| `EP011` | Báo Cáo (Report) | 8 báo cáo: (1) Ngân sách so với kế hoạch đã sử dụng `[Row 87]`; (2) `Report for PR` `[Row 88]`; (3) `Report for PO` `[Row 89]`; (4) `Report for GR` `[Row 90]`; (5) `Report Analyst` (dự báo nhu cầu mua sắm) `[Row 91]`; (6) `Report Vendor` (lịch sử đặt hàng & tổng tiền đã trả NCC) `[Row 92]`; (7) `Report Payment` `[Row 93]`; (8) `Report Advance` (tạm ứng nhân viên) `[Row 94]`. | `[Row 87–94]` | `WBS-4.4` | 204,735,000 |
| `EP012` | Quản Trị Hệ Thống (Administration) | 7 chức năng: `System Parameters`, `User Management`, `Group Management`, `Role Management`, `User Permissions`, `Storage Management`, `Notification / Email`. | `[Row 95–101]` | `WBS-1.3` | 61,875,000 |
| `EP013` | Quản Lý Quy Trình (System Management) | 3 chức năng: Quản lý nghiệp vụ (`Process Management`), Quản lý quy trình (`Process Management`), Quản lý ủy quyền (`Delegation Config`). | `[Row 102–104]` | `WBS-1.4` | 41,250,000 |
| `EP014` | UAT và các công việc hỗ trợ khác | Thực hiện UAT và các công việc hỗ trợ khác trong quá trình triển khai dự án. | `[Row 105]` | `WBS-5.1` | 437,250,000 |
| `EP015` | Standard Package / Gói phần mềm chuẩn | Chi phí nền tảng gói phần mềm chuẩn EP2P. | `[Row 106]` | `WBS-1.1` | 875,000,000 |
| `EP016` | Gói hỗ trợ sau Golive | Các công việc hỗ trợ khi Go-Live (sửa lỗi, tinh chỉnh hệ thống, hướng dẫn sử dụng,...). | `[Row 107]` | `WBS-5.2` | 24,750,000 |
| `EP107` | Chiết khấu chi phí dịch vụ | Khoản mục chiết khấu thương mại *(không phải sản phẩm bàn giao kỹ thuật)*. | `[Row 108]` | *Đối chiếu tài chính* | -214,433,000 |
| **TỔNG** | **Tổng giá trị SOW đã ký** | **Bao phủ 100% dòng nội dung `Rows 2–109`** | **`[Row 109]`** | **`WBS-1` – `WBS-5`** | **3,600,000,000** |

---

## 3. Phạm Vi Ngoài Hợp Đồng (Out-of-Scope / Exclusions)

- **`[SOW không liệt kê mục Out-of-Scope riêng]`** trong tệp `_inbox/EP2P_SOW.xlsx` (`Sheet Scope & Cost`, Rows 1–109).
- **Ghi chú giới hạn / điểm loại trừ cần đối chiếu:**
  1. **Giới hạn hiện hữu về quan hệ PR–PO (`[Row 31]`):** SOW ghi nhận *"1 PR chưa cho phép tạo được nhiều PO"* — cần xác nhận chính thức trong Workshop/SRS xem tính năng `1 PR – nhiều PO` thuộc phạm vi phát triển trong `EP003` hay nằm ngoài phạm vi (nếu phát sinh mới sẽ xử lý qua Change Request).
  2. **Hạng mục kỹ thuật & quản trị nội bộ không nằm trong bảng giá SOW:** Các đầu việc nội bộ phục vụ triển khai (`WBS-INT.1` Hạ tầng môi trường DEV/SIT/UAT/Prod & Backup/DR; `WBS-INT.2` CI/CD, Monitoring & Bộ hồ sơ quản trị nội bộ) không có dòng chi phí trong `_inbox/EP2P_SOW.xlsx` và đã được tách riêng với nhãn `[Nội bộ - Ngoài SOW]` tại `02-planning/wbs-baseline.md`.
  3. **Các điều khoản loại trừ thương mại/pháp lý khác:** `[TBD — Cần bổ sung nếu có trong Hợp đồng chính thức]`.

---

## 4. Sản Phẩm Bàn Giao & Mốc Tiến Độ (Deliverables & Milestones)

> **Lưu ý đối chiếu cho `estimate-and-schedule` Chế độ B:** Tệp `_inbox/EP2P_SOW.xlsx` **không chứa** ngày mốc tiến độ, mốc Go-Live mục tiêu hay lộ trình thanh toán theo đợt. Toàn bộ cột **Ngày mục tiêu theo SOW** và **Điều kiện thanh toán/nghiệm thu hợp đồng** ghi `[TBD]` cho đến khi PM bổ sung văn bản Hợp đồng chính thức.

| Mã Deliverable | Nhóm sản phẩm bàn giao chính (theo SOW) | Tham chiếu SOW | Mã `WBS-X.Y` | Mốc ngày mục tiêu theo SOW | Điều kiện nghiệm thu / Thanh toán theo Hợp đồng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DEL-01` | Gói phần mềm chuẩn EP2P (`Standard Package`) | `EP015` `[Row 106]` | `WBS-1.1` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |
| `DEL-02` | Master Data, Quản trị hệ thống & Quản lý quy trình | `EP010, EP012, EP013` `[Row 77–86, 95–104]` | `WBS-1.2, WBS-1.3, WBS-1.4` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |
| `DEL-03` | Phân hệ Quản lý Ngân sách & Phê duyệt sử dụng chi phí (Proposal) | `EP001, EP002` `[Row 2–15]` | `WBS-2.1, WBS-2.2` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |
| `DEL-04` | Phân hệ Mua hàng, Hợp đồng, Phê duyệt NCC & Xuất nhập tồn | `EP003, EP004, EP005, EP006` `[Row 16–51]` | `WBS-3.1, WBS-3.2, WBS-3.3, WBS-3.4` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |
| `DEL-05` | Phân hệ Thanh toán, 5 Cổng tích hợp, Chuyển đổi dữ liệu & 8 Báo cáo | `EP007, EP008, EP009, EP011` `[Row 52–76, 87–94]` | `WBS-4.1, WBS-4.2, WBS-4.3, WBS-4.4` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |
| `DEL-06` | Kết quả kiểm thử nghiệm thu UAT và các công việc hỗ trợ triển khai | `EP014` `[Row 105]` | `WBS-5.1` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |
| `DEL-07` | Gói hỗ trợ sau Go-Live (sửa lỗi, tinh chỉnh, hướng dẫn sử dụng,...) | `EP016` `[Row 107]` | `WBS-5.2` | `[TBD]` | `[TBD — Cần bổ sung từ Hợp đồng]` |

---

## 5. Giả Định, Ràng Buộc & Trách Nhiệm Khách Hàng (Đầu Vào Cho `02-planning/risk-register.md`)

### 5.1. Giả Định & Điểm Mở Cần Chốt Trong Workshop (Trích Từ SOW)
1. **Kiểm soát ngân sách theo Brand vs Store (`[Row 23, 27–28]`):** Đã thống nhất kiểm soát ngân sách theo Brand; UNIT lưu ý trường hợp Brand có Store cần chọn cụ thể Store hoặc `Other Store` để biết trừ vào ngân sách nào — **cần chốt chính thức trong Workshop**.
2. **Đặt VPP đa cửa hàng & quy trình duyệt RF (`[Row 24–25]`):** Cần trao đổi thêm tình huống nhiều cửa hàng order VPP và quy trình approve/reject RF từ Procurement theo rule VPP.
3. **Quan hệ `1 PR – nhiều PO` và liên kết PR pending tạo PO (`[Row 31–32]`):** Cần xác nhận phạm vi chính thức trong Workshop (hiện ghi nhận *"1 PR chưa cho phép tạo được nhiều PO"* và câu hỏi *"có thể link qua tạo PO không"*).
4. **Danh sách trường thông tin hóa đơn & xem file đính kèm (`[Row 58, 60, 63]`):** Row 60 liệt kê chưa khép kín (`số trước INV, số amount thuế, ....`) cần chốt danh sách trường đầy đủ; Row 58 và Row 63 cùng yêu cầu xem trực tiếp file đính kèm trên màn hình Payment.
5. **Ranh giới `Quản lý nghiệp vụ` vs `Quản lý quy trình` (`[Row 102–103]`):** Cả hai dòng đều ghi `(Process Management)` và cột yêu cầu chỉ có dấu `.` — cần làm rõ phạm vi cấu hình.
6. **Thời lượng & SLA của UAT và Hỗ trợ sau Go-Live (`[Row 105, 107]`):** Chưa có thời lượng (số tuần/tháng), tiêu chí nghiệm thu UAT và mức SLA Hypercare trong tệp Excel (`[TBD]`).

### 5.2. Ràng Buộc Nghiệp Vụ & Kỹ Thuật Chính Nêu Trong SOW
- **Dung lượng tệp đính kèm lớn (`[Row 3, 6]`):** Cho phép đính kèm file diễn giải PnL dung lượng `20–25MB` vào Budget Final gửi BOD.
- **Quy tắc phê duyệt & công thức ngân sách (`[Row 9, 12]`):** Quy trình duyệt Budget Adjustment tối thiểu `3` bước; một số hạng mục chi phí ABCD xác định theo tỷ lệ `%` hoặc công thức tính.
- **Ngưỡng kiểm soát nhận hàng vượt PO (`[Row 42]`):** Nhận hàng vượt giá trị PO `> 5%` hoặc `> 50 triệu` phải tạo extra PR & PO, và `1 GR` phải cho phép gắn nhiều PO.
- **Đọc Hóa đơn điện tử XML (`[Row 52]`):** Yêu cầu chức năng đọc tự động dữ liệu Hóa đơn điện tử từ file XML.
- **Tích hợp lõi 2 chiều với Oracle ERP / Oracle Financials (`[Row 48, 54, 68–70]`):** Tạo mã NCC trên Oracle khi duyệt Vendor; đẩy lệnh thanh toán và nhận trạng thái từ OF để ghi nhận trừ chi phí ngân sách cho General Expense, Advance/Deposit và Cash Advance Clearance.

### 5.3. Trách Nhiệm Khách Hàng (ABCD)
- **Dữ liệu COA & danh mục chuẩn (`[Row 57, 77–86]`):** Cung cấp và chốt chuẩn Master File COA (SOW ghi nhận ABCD đã gửi bản ban đầu tại `[Row 57]` thể hiện Brand/Store) cùng các danh mục Cost Center, địa chỉ văn phòng/Brand/Store, ngân hàng.
- **Tham gia Workshop & chốt quy trình ABCD (`[Row 4, 7, 23–25, 28, 44, 55, 87–94]`):** Phối hợp chốt UI/UX, cột hiển thị, cảnh báo kế toán, file template hợp đồng và mẫu 8 báo cáo.
- **Môi trường & đầu mối tích hợp (`[Row 48, 54, 68–74]`):** Cung cấp tài liệu kết nối, quyền truy cập/sandbox và đầu mối kỹ thuật cho 5 hệ thống ngoài (`Oracle ERP/OF`, `HR`, `BPM Engine`, `Mạng lưới tổ chức`, `AD/LDAP`).
- **Chuẩn bị & làm sạch dữ liệu chuyển đổi (`[Row 75–76]`):** Cung cấp dữ liệu nguồn `Data Ongoing` (`BUDGET, PR, PO, GR`) và `Master Data` (`Quotation, Contract, Vendor/Supplier`) phục vụ Data Migration.
- **Tham gia kiểm thử nghiệm thu UAT (`[Row 105]`):** Bố trí người dùng nghiệp vụ thực hiện kiểm thử và xác nhận UAT.
- **Trách nhiệm hạ tầng, SLA phản hồi & điều kiện thanh toán:** `[TBD — Không có trong tệp Excel; cần đối chiếu Hợp đồng chính thức]`.

---

> **Tài liệu đồng bộ liên quan:** `02-planning/wbs-baseline.md` (`WBS Baseline v1.0`), `02-planning/wbs-dictionary.md`, `02-planning/master-schedule.md` (`Master Schedule Baseline v1.0`) và `02-planning/risk-register.md`.
