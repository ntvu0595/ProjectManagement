# WBS Baseline v1.0 — ProjectEP2P

> **Trạng thái Baseline:** `WBS Baseline v1.0 — Đã duyệt bởi PM` | **Cập nhật lần cuối:** `2026-12-09`  
> **Tài liệu nguồn:** `_inbox/EP2P_SOW.xlsx` — Sheet `Scope & Cost` (Rows 2–109, Tổng giá trị SOW: `3,600,000,000 VND`)  
> **Quy tắc tuân thủ:** 100% cụm danh từ sản phẩm bàn giao (PMI Deliverable-Oriented), dừng ở mức Work Package (chưa tách Sprint Task), không bịa số Man-days/ngày mốc (`[Cần team ước lượng]` / `[TBD]`). Hạng mục kỹ thuật/quản trị nội bộ không nằm trong SOW được tách riêng xuống cuối bảng với nhãn `[Nội bộ - Ngoài SOW]`.

---

## 1. Cấu Trúc Cây WBS 3 Cấp (Deliverable-Oriented — Danh Từ)

```text
WBS-0 Hệ thống EP2P (ProjectEP2P — Phạm vi SOW đã ký)
├── WBS-1 GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống
│   ├── WBS-1.1 Gói phần mềm chuẩn / Nền tảng (Standard Package) [EP015]
│   ├── WBS-1.2 Phân hệ Danh mục dữ liệu dùng chung (Master Data) [EP010]
│   ├── WBS-1.3 Phân hệ Quản trị Hệ thống (Administration) [EP012]
│   └── WBS-1.4 Phân hệ Quản lý Quy trình (System Management) [EP013]
├── WBS-2 GĐ 2: Quản lý Ngân sách & Phê duyệt Chi phí
│   ├── WBS-2.1 Phân hệ Quản lý Ngân sách (Budget Management) [EP001]
│   └── WBS-2.2 Phân hệ Phê duyệt Sử dụng Chi phí (Expense Approval - Proposal) [EP002]
├── WBS-3 GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho
│   ├── WBS-3.1 Phân hệ Quản lý và Phê duyệt Nhà cung cấp (Vendor Approval) [EP005]
│   ├── WBS-3.2 Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) [EP003]
│   ├── WBS-3.3 Phân hệ Thông tin Hợp đồng và Tạo Hợp đồng theo Template (Contract Management) [EP004]
│   └── WBS-3.4 Phân hệ Quản lý Xuất Nhập Tồn (Inventory Management) [EP006]
├── WBS-4 GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo
│   ├── WBS-4.1 Phân hệ Quản lý Thanh toán (Payment Management) [EP007]
│   ├── WBS-4.2 Tích hợp Giao tiếp với Các Hệ thống Khác (Integration) [EP008]
│   ├── WBS-4.3 Di chuyển Data Hiện có vào Hệ thống (Data Migration) [EP009]
│   └── WBS-4.4 Phân hệ Báo cáo (Report) [EP011]
├── WBS-5 GĐ 5: Nghiệm thu UAT, Go-Live & Hỗ trợ Sau Go-Live
│   ├── WBS-5.1 UAT và các công việc hỗ trợ khác [EP014]
│   └── WBS-5.2 Gói hỗ trợ sau Go-Live [EP016]
└── WBS-INT [Nội bộ - Ngoài SOW] Hạ tầng Triển khai & Quản trị Nội bộ
    ├── WBS-INT.1 [Nội bộ - Ngoài SOW] Hạ tầng Môi trường & Sao lưu
    └── WBS-INT.2 [Nội bộ - Ngoài SOW] Quy trình CI/CD & Hồ sơ Quản trị Nội bộ
```

---

## 2. Bảng WBS Baseline 3 Cấp (Kèm Tách Biệt Nội Bộ Ngoài SOW)

| Mã WBS | Cấp 1 (Giai đoạn) | Cấp 2 (Module / Deliverable) | Cấp 3 (Work Package) | Vai trò chính | Ước lượng (Man-days) | Phụ thuộc | Tham chiếu SOW (Row) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `WBS-1.1.1` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Gói phần mềm chuẩn / Nền tảng (Standard Package) | Gói phần mềm nền tảng chuẩn EP2P (Standard Package — Chi phí nền tảng) | Tech Lead / Infra | `[Cần team ước lượng]` | - | `EP015 (Row 106)` |
| `WBS-1.2.1` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Danh mục dữ liệu dùng chung (Master Data) | Bộ danh mục chi phí, tài khoản và phân bổ (Expense Type, Account Code, Allocate Expense Type, Allocate Account Code) | BA / Dev | `[Cần team ước lượng]` | `WBS-1.1.1` | `EP010 (Row 77 [C], 78 [C], 80–81)` |
| `WBS-1.2.2` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Danh mục dữ liệu dùng chung (Master Data) | Bộ danh mục phòng ban, Cost Center và địa chỉ giao nhận (Cost Center, phân cấp Cost Center thuộc Department / Store thuộc Brand, Address văn phòng/Brand/Store) | BA / Dev | `[Cần team ước lượng]` | `WBS-1.1.1` | `EP010 (Row 77 [D], 78 [D], 79)` |
| `WBS-1.2.3` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Danh mục dữ liệu dùng chung (Master Data) | Bộ danh mục hàng hóa dịch vụ, đơn vị tính, địa lý và ngân hàng (Goods/Service Category, Unit of Measure, City Management, Bank, Branch Management) | BA / Dev | `[Cần team ước lượng]` | `WBS-1.1.1` | `EP010 (Row 82–86)` |
| `WBS-1.3.1` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Quản trị Hệ thống (Administration) | Phân hệ cấu hình tham số hệ thống, nơi lưu trữ và thông báo/Email (System Parameters, Storage Management, Notification/Email) | Tech Lead / Dev | `[Cần team ước lượng]` | `WBS-1.1.1` | `EP012 (Row 95, 100–101)` |
| `WBS-1.3.2` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Quản trị Hệ thống (Administration) | Phân hệ quản trị người dùng, nhóm, vai trò và phân quyền (User, Group, Role Management & User Permissions) | BA / Dev | `[Cần team ước lượng]` | `WBS-1.1.1` | `EP012 (Row 96–99)` |
| `WBS-1.4.1` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Quản lý Quy trình (System Management) | Phân hệ quản lý nghiệp vụ và quy trình phê duyệt (Process Management) | BA / Tech Lead | `[Cần team ước lượng]` | `WBS-1.1.1, WBS-1.3.2` | `EP013 (Row 102–103)` |
| `WBS-1.4.2` | GĐ 1: Nền tảng, Dữ liệu Dùng chung & Quản trị Hệ thống | Phân hệ Quản lý Quy trình (System Management) | Chức năng cấu hình ủy quyền phê duyệt (Delegation Config) | BA / Dev | `[Cần team ước lượng]` | `WBS-1.4.1` | `EP013 (Row 104)` |
| `WBS-2.1.1` | GĐ 2: Quản lý Ngân sách & Phê duyệt Chi phí | Phân hệ Quản lý Ngân sách (Budget Management) | Chức năng quản lý danh mục hạng mục chi phí và cây ngân sách 3 cấp (Manage Expense Categories, đính kèm file diễn giải PnL 20–25MB vào Budget Final gửi BOD, UI/UX ABCD, import trong các quy trình) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-1.2.1, WBS-1.2.2` | `EP001 (Row 2–5)` |
| `WBS-2.1.2` | GĐ 2: Quản lý Ngân sách & Phê duyệt Chi phí | Phân hệ Quản lý Ngân sách (Budget Management) | Chức năng quản lý lập kế hoạch ngân sách (Manage Budget Planning: kế hoạch đầu năm theo phòng ban & đầu tài khoản chi phí, đính kèm PnL 20–25MB vào Budget Final gửi BOD, giao diện/cột thông tin & chức năng xét duyệt ABCD) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-2.1.1, WBS-1.4.1` | `EP001 (Row 6–8)` |
| `WBS-2.1.3` | GĐ 2: Quản lý Ngân sách & Phê duyệt Chi phí | Phân hệ Quản lý Ngân sách (Budget Management) | Chức năng quản lý điều chỉnh tăng giảm ngân sách (Manage Budget Adjustment: điều chỉnh phòng ban & đặc thù PR/Marketing, quy trình duyệt tối thiểu 3 bước, thêm mới hạng mục chi phí khi Budget đang sử dụng, import hàng loạt, hạng mục tính theo tỷ lệ %/công thức) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-2.1.2` | `EP001 (Row 9–12)` |
| `WBS-2.1.4` | GĐ 2: Quản lý Ngân sách & Phê duyệt Chi phí | Phân hệ Quản lý Ngân sách (Budget Management) | Chức năng quản lý điều chuyển ngân sách giữa các hạng mục (Manage Budget Transfer: điều chuyển nội bộ/liên phòng ban và chức năng import trong các quy trình) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-2.1.2` | `EP001 (Row 13–14)` |
| `WBS-2.2.1` | GĐ 2: Quản lý Ngân sách & Phê duyệt Chi phí | Phân hệ Phê duyệt Sử dụng Chi phí (Expense Approval - Proposal) | Chức năng yêu cầu sử dụng chi phí / giải trình trước khi tạo PR (xây dựng mới theo yêu cầu) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-2.1.2, WBS-1.4.1` | `EP002 (Row 15)` |
| `WBS-3.1.1` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý và Phê duyệt Nhà cung cấp (Vendor Approval) | Kho dữ liệu nhà cung cấp (Vendor Pool: danh sách NCC hiện hữu và NCC tạo mới sau này — xây dựng mới) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-1.2.3` | `EP005 (Row 47)` |
| `WBS-3.1.2` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý và Phê duyệt Nhà cung cấp (Vendor Approval) | Quy trình phê duyệt nhà cung cấp và tích hợp tạo mã NCC trên Oracle ERP (xây dựng mới) | BA / Dev / Integration / QA | `[Cần team ước lượng]` | `WBS-3.1.1, WBS-1.4.1, WBS-4.2.1` | `EP005 (Row 48)` |
| `WBS-3.1.3` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý và Phê duyệt Nhà cung cấp (Vendor Approval) | Chức năng đánh giá và thẩm định nhà cung cấp (Vendor Rating — xây dựng mới) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.1.1` | `EP005 (Row 49)` |
| `WBS-3.2.1` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) | Chức năng quản lý cây danh mục hàng hóa (Manage Item Tree: Items Category & cây hàng hóa, import hàng loạt, mở rộng hạng mục mới kèm diễn giải giai đoạn đầu, phân nhóm có sẵn/phát sinh theo luồng Procurement hoặc Admin) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-1.2.3, WBS-1.4.1` | `EP003 (Row 16–18)` |
| `WBS-3.2.2` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) | Chức năng quản lý hàng hóa có sẵn với NCC theo hợp đồng nguyên tắc (Manage Catalog: upload bảng giá NCC, điều chỉnh thời gian & gia hạn hiệu lực bảng giá) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.1.1, WBS-3.2.1` | `EP003 (Row 19–21)` |
| `WBS-3.2.3` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) | Chức năng quản lý yêu cầu mua sắm hàng có sẵn giá và NCC (Manage PR Shopping List: mua hàng từ hợp đồng khung, bổ sung Supplier & list giá, kiểm soát ngân sách theo Brand & quy trình order/approve/reject VPP đa cửa hàng) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.2.2, WBS-2.1.2` | `EP003 (Row 22–25)` |
| `WBS-3.2.4` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) | Chức năng quản lý yêu cầu mua sắm (Manage Purchase Requisition: luồng có PO/HĐ & nhỏ lẻ không PO/HĐ, import hàng loạt, phân bổ ngân sách Brand/Store phục vụ báo cáo, đóng PR hoàn ngân sách, lọc & liên kết PR pending tạo PO, kiểm soát 1 PR–PO, tracking tiến trình & TAT) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-2.1.2, WBS-2.2.1, WBS-3.2.1` | `EP003 (Row 26–34)` |
| `WBS-3.2.5` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) | Chức năng quản lý đặt hàng với nhà cung cấp (Manage Purchase Order: đặt hàng theo yêu cầu chi tiêu, đánh dấu PO cần làm hợp đồng thông báo Legal, đóng PO trả lại ngân sách dư về PR) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.2.4, WBS-3.1.1` | `EP003 (Row 35–36)` |
| `WBS-3.2.6` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Quy trình Mua hàng (Procurement Management) | Chức năng quản lý giao nhận hàng (Manage Goods Receipt: GRN & kiểm soát nhận hàng Goods/Service [tách 2 loại GR Service trả tiền vs trả hàng], xử lý vượt PO >5% hoặc >50 triệu qua extra PR/PO & 1 GR nhiều PO, import xuất hàng thực tế cho Finance hoàn ngân sách) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.2.5` | `EP003 (Row 37–43)` |
| `WBS-3.3.1` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Thông tin Hợp đồng và Tạo Hợp đồng theo Template (Contract Management) | Chức năng quản lý file template và hồ sơ hợp đồng kết nối PO – Hợp đồng – Payment – Thanh lý (xây dựng mới) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.2.5, WBS-3.1.1` | `EP004 (Row 44)` |
| `WBS-3.3.2` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Thông tin Hợp đồng và Tạo Hợp đồng theo Template (Contract Management) | Quy trình phê duyệt và danh sách theo dõi trạng thái hợp đồng (Đã tạo, Đã duyệt, Đã hoàn thành — xây dựng mới) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.3.1, WBS-1.4.1` | `EP004 (Row 45)` |
| `WBS-3.3.3` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Thông tin Hợp đồng và Tạo Hợp đồng theo Template (Contract Management) | Chức năng quản lý lịch thanh toán sinh động theo điều khoản hợp đồng (Payment Term — xây dựng mới) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.3.1` | `EP004 (Row 46)` |
| `WBS-3.4.1` | GĐ 3: Nhà cung cấp, Mua hàng, Hợp đồng & Kho | Phân hệ Quản lý Xuất Nhập Tồn (Inventory Management) | Chức năng quản lý hàng tồn kho và ghi nhận số lượng xuất kho thực tế (Manage Inventory) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.2.6` | `EP006 (Row 50–51)` |
| `WBS-4.1.1` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Quản lý Thanh toán (Payment Management) | Chức năng thanh toán chi phí chung và xử lý hóa đơn/chứng từ (Payment General Expense: đọc Hóa đơn điện tử XML, ghi nhận Trước VAT/VAT/Sau VAT, các trường thông tin hóa đơn, xem trực tiếp file đính kèm, địa chỉ Store giao VPP/dụng cụ, Store code/name theo COA, UI/UX & cảnh báo kế toán ABCD) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-1.2.1, WBS-1.2.2, WBS-2.1.2` | `EP007 (Row 52–53, 55–58, 60, 63)` |
| `WBS-4.1.2` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Quản lý Thanh toán (Payment Management) | Chức năng Finance Staff Check, gắn Goods Receipt và xuất Excel phân bổ chi phí trên màn hình thanh toán (Finance check Deposit trước FM duyệt, phân công PIC theo account/loại chứng từ, xem PO & add GR trực tiếp trên Payment, xuất Excel `Expense To Be Charged To`) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-4.1.1, WBS-3.2.5, WBS-3.2.6` | `EP007 (Row 59, 61–62, 64–65)` |
| `WBS-4.1.3` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Quản lý Thanh toán (Payment Management) | Chức năng thanh toán theo PO và theo PR không qua PO (Payment PO đa nguồn kèm cột chi phí phân bổ nhiều tháng; Payment PR kèm hộp tìm kiếm & sao chép mã PR/PO khi tạo New Payment) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-4.1.1, WBS-3.2.4, WBS-3.2.5, WBS-3.3.3` | `EP007 (Row 66–67)` |
| `WBS-4.1.4` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Quản lý Thanh toán (Payment Management) | Chức năng thanh toán tạm ứng/đặt cọc và hoàn ứng (Payment Advance/Deposit & Payment Cash Advance Clearance) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-4.1.1, WBS-4.1.2` | `EP007 (Row 68–69 [C])` |
| `WBS-4.1.5` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Quản lý Thanh toán (Payment Management) | Luồng tích hợp đẩy lệnh thanh toán và nhận trạng thái thanh toán từ Oracle Financials (OF) để trừ ngân sách (áp dụng cho General Expense, Advance/Deposit, Cash Advance Clearance) | Tech Lead / Integration / QA | `[Cần team ước lượng]` | `WBS-4.1.1, WBS-4.1.3, WBS-4.1.4, WBS-4.2.1` | `EP007 (Row 54, 68 [D], 69 [D])` |
| `WBS-4.2.1` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Tích hợp Giao tiếp với Các Hệ thống Khác (Integration) | Cổng tích hợp hệ thống thanh toán/kế toán (Oracle ERP / OF) | Tech Lead / Integration / QA | `[Cần team ước lượng]` | `WBS-1.1.1, WBS-1.2.1` | `EP008 (Row 70)` |
| `WBS-4.2.2` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Tích hợp Giao tiếp với Các Hệ thống Khác (Integration) | Cổng tích hợp hệ thống nhân sự, mạng lưới tổ chức và AD/LDAP | Tech Lead / Integration / QA | `[Cần team ước lượng]` | `WBS-1.1.1, WBS-1.3.2` | `EP008 (Row 71, 73–74)` |
| `WBS-4.2.3` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Tích hợp Giao tiếp với Các Hệ thống Khác (Integration) | Cổng tích hợp quy trình phê duyệt (BPM Engine) | Tech Lead / Integration / QA | `[Cần team ước lượng]` | `WBS-1.1.1, WBS-1.4.1` | `EP008 (Row 72)` |
| `WBS-4.3.1` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Di chuyển Data Hiện có vào Hệ thống (Data Migration) | Bộ dữ liệu nghiệp vụ đang xử lý sau chuyển đổi (Data Ongoing: BUDGET, PR, PO, GR) | Data / BA / QA | `[Cần team ước lượng]` | `WBS-2.1.3, WBS-2.1.4, WBS-3.2.3, WBS-3.2.6, WBS-4.3.2` | `EP009 (Row 75)` |
| `WBS-4.3.2` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Di chuyển Data Hiện có vào Hệ thống (Data Migration) | Bộ Master Data hiện hữu sau chuyển đổi (Quotation, Contract, Vendor/Supplier) | Data / BA / QA | `[Cần team ước lượng]` | `WBS-1.2.1, WBS-1.2.2, WBS-1.2.3, WBS-3.1.2, WBS-3.1.3, WBS-3.3.2, WBS-3.3.3` | `EP009 (Row 76)` |
| `WBS-4.4.1` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Báo cáo (Report) | Bộ báo cáo ngân sách, thanh toán và tạm ứng (Ngân sách so với kế hoạch đã sử dụng, Report Payment, Report Advance của nhân viên) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-2.1.3, WBS-2.1.4, WBS-4.1.5` | `EP011 (Row 87, 93–94)` |
| `WBS-4.4.2` | GĐ 4: Thanh toán, Tích hợp, Chuyển đổi Dữ liệu & Báo cáo | Phân hệ Báo cáo (Report) | Bộ báo cáo mua hàng, giao nhận, phân tích nhu cầu và nhà cung cấp (Report PR, Report PO, Report GR, Report Analyst dự báo nhu cầu mua sắm, Report Vendor lịch sử & tổng tiền đã trả NCC) | BA / Dev / QA | `[Cần team ước lượng]` | `WBS-3.1.2, WBS-3.1.3, WBS-3.2.3, WBS-3.2.6, WBS-4.1.5` | `EP011 (Row 88–92)` |
| `WBS-5.1.1` | GĐ 5: Nghiệm thu UAT, Go-Live & Hỗ trợ Sau Go-Live | UAT và các công việc hỗ trợ khác | Bộ kết quả kiểm thử nghiệm thu UAT và các hạng mục hỗ trợ trong quá trình triển khai dự án | PM / QA / BA / Business Owner | `[Cần team ước lượng]` | `WBS-1.3.1, WBS-1.4.2, WBS-3.4.1, WBS-4.2.2, WBS-4.2.3, WBS-4.3.1, WBS-4.4.1, WBS-4.4.2` | `EP014 (Row 105)` |
| `WBS-5.2.1` | GĐ 5: Nghiệm thu UAT, Go-Live & Hỗ trợ Sau Go-Live | Gói hỗ trợ sau Go-Live | Gói dịch vụ hỗ trợ sau Go-Live (sửa lỗi, tinh chỉnh hệ thống, hướng dẫn sử dụng,...) | PM / Tech Lead / Support | `[Cần team ước lượng]` | `WBS-5.1.1` | `EP016 (Row 107)` |
| `WBS-INT.1.1` | `[Nội bộ - Ngoài SOW]` Hạ tầng Triển khai & Quản trị Nội bộ | `[Nội bộ - Ngoài SOW]` Hạ tầng Môi trường & Sao lưu | `[Nội bộ - Ngoài SOW]` Hạ tầng môi trường phát triển và kiểm thử (DEV / SIT / UAT) | Infra / DevOps | `[Cần team ước lượng]` | - | `[Nội bộ - Ngoài SOW]` |
| `WBS-INT.1.2` | `[Nội bộ - Ngoài SOW]` Hạ tầng Triển khai & Quản trị Nội bộ | `[Nội bộ - Ngoài SOW]` Hạ tầng Môi trường & Sao lưu | `[Nội bộ - Ngoài SOW]` Hạ tầng môi trường Production, cơ chế sao lưu và khôi phục (Backup & DR) | Infra / DevOps | `[Cần team ước lượng]` | `WBS-INT.1.1` | `[Nội bộ - Ngoài SOW]` |
| `WBS-INT.2.1` | `[Nội bộ - Ngoài SOW]` Hạ tầng Triển khai & Quản trị Nội bộ | `[Nội bộ - Ngoài SOW]` Quy trình CI/CD & Hồ sơ Quản trị Nội bộ | `[Nội bộ - Ngoài SOW]` Hệ thống CI/CD, quản lý mã nguồn và giám sát vận hành (Monitoring/Logging) | DevOps / Tech Lead | `[Cần team ước lượng]` | `WBS-INT.1.1` | `[Nội bộ - Ngoài SOW]` |
| `WBS-INT.2.2` | `[Nội bộ - Ngoài SOW]` Hạ tầng Triển khai & Quản trị Nội bộ | `[Nội bộ - Ngoài SOW]` Quy trình CI/CD & Hồ sơ Quản trị Nội bộ | `[Nội bộ - Ngoài SOW]` Bộ hồ sơ quản trị dự án và chuyển giao nội bộ (Project Charter, SRS, Sprint Plan, Cutover & Rollback Runbook) | PM / BA / Tech Lead | `[Cần team ước lượng]` | - | `[Nội bộ - Ngoài SOW]` |

> **Ghi chú điều phối phụ thuộc liên giai đoạn (T6):** Hạng mục `WBS-4.2.1` (*Cổng tích hợp hệ thống thanh toán/kế toán Oracle ERP / OF*) giữ nguyên mã thuộc nhóm Tích hợp ở GĐ 4 theo cấu trúc SOW, nhưng **khởi chạy song song từ GĐ 3** để đáp ứng phụ thuộc tích hợp tạo mã NCC của `WBS-3.1.2`.

---

## 3. Đối Chiếu 100% Phạm Vi & Giá Trị Thương Mại SOW (`Rows 2–109`)

| Mã SOW | Phân hệ / Hạng mục (Nguyên văn SOW) | Dòng SOW | Mã WBS ánh xạ | Chi phí SOW (VND) |
| :--- | :--- | :--- | :--- | ---: |
| `EP001` | Phân Hệ Quản Lý Ngân Sách (Budget Management) | Row 2–14 | `WBS-2.1.1` – `WBS-2.1.4` | 293,606,000 |
| `EP002` | Phân Hệ Phê Duyệt Sử Dụng Chi Phí (Expense Approval - Proposal) | Row 15 | `WBS-2.2.1` | 136,490,000 |
| `EP003` | Phân Hệ Quản Lý Quy Trình Mua Hàng (Procurement Management) | Row 16–43 | `WBS-3.2.1` – `WBS-3.2.6` | 473,470,000 |
| `EP004` | Phân Hệ Thông Tin Hợp Đồng Và Tạo Hợp đồng theo template (Contract Management) | Row 44–46 | `WBS-3.3.1` – `WBS-3.3.3` | 170,613,000 |
| `EP005` | Phân Hệ Quản Lý Và Phê Duyệt Nhà Cung Cấp (Vendor Approval) | Row 47–49 | `WBS-3.1.1` – `WBS-3.1.3` | 200,489,000 |
| `EP006` | Phân Hệ Quản Lý Xuất Nhập Tồn (Inventory Management) | Row 50–51 | `WBS-3.4.1` | 90,994,000 |
| `EP007` | Phân Hệ Quản Lý Thanh Toán (Payment Management) | Row 52–69 | `WBS-4.1.1` – `WBS-4.1.5` | 363,974,000 |
| `EP008` | Tích Hợp Giao Tiếp Với Các Hệ Thống Khác (Integration) | Row 70–74 | `WBS-4.2.1` – `WBS-4.2.3` | 180,406,000 |
| `EP009` | Di Chuyển Data Hiện Có Vào Hệ Thống (Data Migration) | Row 75–76 | `WBS-4.3.1` – `WBS-4.3.2` | 32,047,000 |
| `EP010` | Danh mục dữ liệu dùng chung (Master Data) | Row 77–86 | `WBS-1.2.1` – `WBS-1.2.3` | 227,484,000 |
| `EP011` | Báo Cáo (Report) | Row 87–94 | `WBS-4.4.1` – `WBS-4.4.2` | 204,735,000 |
| `EP012` | Quản Trị Hệ Thống (Administration) | Row 95–101 | `WBS-1.3.1` – `WBS-1.3.2` | 61,875,000 |
| `EP013` | Quản Lý Quy Trình (System Management) | Row 102–104 | `WBS-1.4.1` – `WBS-1.4.2` | 41,250,000 |
| `EP014` | UAT và các công việc hỗ trợ khác | Row 105 | `WBS-5.1.1` | 437,250,000 |
| `EP015` | Standard Package/Gói phần mềm chuẩn | Row 106 | `WBS-1.1.1` | 875,000,000 |
| `EP016` | Gói hỗ trợ sau Golive | Row 107 | `WBS-5.2.1` | 24,750,000 |
| `EP107` | Chiết khấu chi phí dịch vụ *(Khoản mục thương mại — không phải Work Package)* | Row 108 | *Đối chiếu tài chính* | -214,433,000 |
| **TỔNG** | **Tổng giá trị SOW đã ký (Row 109)** | **Row 2–109** | **40 SOW Work Packages** | **3,600,000,000** |

---

## 4. Open Questions / Scope Clarifications (Cần Chốt Trong Workshop & SRS)

1. **`WBS-3.2.3` (`EP003` — Row 23–25):** Cơ chế kiểm soát ngân sách theo Brand, đặt VPP nhiều cửa hàng và quy trình approve/reject RF từ Procurement theo rule VPP.
2. **`WBS-3.2.4` (`EP003` — Row 27–28):** Thống nhất giữa ABCD và UNIT về quy tắc chọn Brand vs Store / Other Store khi Brand có Store.
3. **`WBS-3.2.4` (`EP003` — Row 31–32):** Xác nhận chính thức quan hệ `1 PR – nhiều PO` và liên kết tạo PO từ màn hình PR pending.
4. **`WBS-4.1.1` (`EP007` — Row 58, 60, 63):** Chốt đầy đủ danh sách trường thông tin hóa đơn (Row 60 có `....`); Row 58 và Row 63 cùng yêu cầu xem trực tiếp file đính kèm (đã gộp về `WBS-4.1.1`).
5. **`WBS-1.4.1` (`EP013` — Row 102–103):** Làm rõ ranh giới cấu hình giữa `Quản lý nghiệp vụ` và `Quản lý quy trình` (cả hai dòng đều ghi `(Process Management)`).
6. **`WBS-5.1.1` & `WBS-5.2.1` (`EP014` Row 105, `EP016` Row 107):** Xác nhận thời lượng UAT, thời lượng Hypercare và SLA hỗ trợ từ hợp đồng chính thức (`[TBD]`).
7. **Baseline Metadata chưa có trong SOW:** `Ước lượng (Man-days)` (`[Cần team ước lượng]`), `Owner cụ thể` (`[TBD]`), `Acceptance Criteria chi tiết` (`[TBD — sẽ tách và chuẩn hóa tại 02-planning/wbs-dictionary.md khi triển khai Workshop & SRS]`) và `Timeline/Milestone` (`[TBD]`).
