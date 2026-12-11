# EP2P_SOW — Tài Liệu Phạm Vi & Chi Phí Chuẩn Hóa (Raw SOW Mirror)

> [!NOTE]
> - **Tệp nguồn:** `_inbox/EP2P_SOW.xlsx` — Sheet `Scope & Cost` (`1` sheet hiển thị, `0` dòng ẩn, `49` vùng ô gộp, `Rows 1–109`, `5` cột `A–E`).
> - **Mục đích:** Bản chuẩn hóa Markdown trung thực 100% từ Excel để tra cứu nhanh, so sánh diff Git và làm nguồn đầu vào sạch cho các skill (`sow-summary`, `sow-to-wbs`, `wbs-dictionary`, `srs-drafting`).
> - **Nguyên tắc bảo toàn:** Giữ nguyên 100% nội dung gốc, tọa độ `[Row X]`, số thứ tự đánh dấu gốc và giá trị chi phí (chỉ loại bỏ ký tự khoảng trắng không ngắt dòng `&nbsp;` thừa ở cuối ô). Không tự suy diễn ngày mốc, điều khoản hoặc phạm vi ngoài tệp Excel.

---

## 1. Bảng Tổng Hợp Phân Hệ & Chi Phí (`Rows 2–109`)

| Mã STT (Cột A) | Phân hệ / Module (Cột B) | Phạm vi dòng Excel | Chi phí (VND) (Cột E) |
| :--- | :--- | :---: | ---: |
| `EP001` | Phân Hệ Quản Lý Ngân Sách (Budget Management) | `[Row 2–14]` | 293,606,000 |
| `EP002` | Phân Hệ Phê Duyệt Sử Dụng Chi Phí (Expense Approval - Proposal) | `[Row 15]` | 136,490,000 |
| `EP003` | Phân Hệ Quản Lý Quy Trình Mua Hàng (Procurement Management) | `[Row 16–43]` | 473,470,000 |
| `EP004` | Phân Hệ Thông Tin Hợp Đồng Và Tạo Hợp đồng theo template (Contract Management) | `[Row 44–46]` | 170,613,000 |
| `EP005` | Phân Hệ Quản Lý Và Phê Duyệt Nhà Cung Cấp (Vendor Approval) | `[Row 47–49]` | 200,489,000 |
| `EP006` | Phân Hệ Quản Lý Xuất Nhập Tồn (Inventory Management) | `[Row 50–51]` | 90,994,000 |
| `EP007` | Phân Hệ Quản Lý Thanh Toán (Payment Management) | `[Row 52–69]` | 363,974,000 |
| `EP008` | Tích Hợp Giao Tiếp Với Các Hệ Thống Khác (Integration) | `[Row 70–74]` | 180,406,000 |
| `EP009` | Di Chuyển Data Hiện Có Vào Hệ Thống (Data Migration) | `[Row 75–76]` | 32,047,000 |
| `EP010` | Danh mục dữ liệu dùng chung (Master Data) | `[Row 77–86]` | 227,484,000 |
| `EP011` | Báo Cáo (Report) | `[Row 87–94]` | 204,735,000 |
| `EP012` | Quản Trị Hệ Thống (Administration) | `[Row 95–101]` | 61,875,000 |
| `EP013` | Quản Lý Quy Trình (System Management) | `[Row 102–104]` | 41,250,000 |
| `EP014` | UAT và các công việc hỗ trợ khác | `[Row 105]` | 437,250,000 |
| `EP015` | Standard Package/Gói phần mềm chuẩn | `[Row 106]` | 875,000,000 |
| `EP016` | Gói hỗ trợ sau Golive | `[Row 107]` | 24,750,000 |
| — | **Tổng phụ (`EP001`–`EP016`)** *(tính cộng kiểm tra)* | `[Row 2–107]` | **3,814,433,000** |
| `EP107` | **Chiết khấu chi phí dịch vụ** | `[Row 108]` | **-214,433,000** |
| — | **TỔNG** | `[Row 109]` | **3,600,000,000** |

---

## 2. Chi Tiết Phạm Vi Từng Phân Hệ (Đối Chiếu Nguyên Văn Theo Từng `[Row X]`)

> **Ghi chú đọc bảng:**
> - Cột `Row` khớp tuyệt đối số dòng trong sheet `Scope & Cost` của `_inbox/EP2P_SOW.xlsx` (tiêu đề cột nằm ở `[Row 1]`: `STT | Phân hệ (Module) | Mô tả tính năng hiện hữu | Yêu cầu phát triển | Chi phí (VND)`).
> - Khi một ô ở Cột C hoặc Cột D được gộp nhiều dòng trong Excel, dòng đầu tiên hiển thị nội dung kèm chú thích `*(gộp Cxx:Cyy)*` và các dòng tiếp theo trong cùng vùng gộp ghi `*(thuộc vùng gộp Cxx:Cyy)*` để không mất ngữ cảnh khi trích dẫn lẻ từng dòng.

### `EP001` — Phân Hệ Quản Lý Ngân Sách (Budget Management)

- **Tọa độ Excel:** `[Row 2–14]` | **Chi phí:** `293,606,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 2]` | Quản lý danh mục hạng mục chi phí (Manage Expense Categories) | 3. Điều chỉnh cây ngân sách hiển thị theo 3 level |
| `[Row 3]` | 1. Xây dựng và quản lý danh mục hạng mục chi phí. | 4. Đính kèm file diễn giải PnL có dung lượng lớn (tầm 20-25MB) vào Budget Final gửi BOD |
| `[Row 4]` | 2. Thiết lập cấu trúc cây ngân sách theo từng hạng mục. | 5. Điều chỉnh UI/UX phù hợp với quy trình ABCD |
| `[Row 5]` | — | 6. Bổ sung chức năng import trong các quy trình |
| `[Row 6]` | Quản lý lên kế hoạch ngân sách (Manage Budget Planning) | 3. Điều chỉnh tính năng cho phép đính kèm file diễn giải PnL có dung lượng lớn (tầm 20-25MB) vào Budget Final gửi BOD |
| `[Row 7]` | 1. Lập kế hoạch ngân sách đầu năm, phân bổ ngân sách cho các phòng ban theo danh mục chi phí. | 4. Điều chỉnh giao diện màn hình phù hợp với quy trình ABCD: hiển thị thêm các cột thông tin cần thiết ở các màn hình chỉ định, thêm chức năng xét duyệt |
| `[Row 8]` | 2. Quản lý thông tin ngân sách theo từng đầu tài khoản chi phí. | — |
| `[Row 9]` | Quản lý điều chỉnh tăng giảm ngân sách so với kế hoạch (Manage Budget Adjustment) | 3. Quy trình phê duyệt cần setup tối thiểu 3 bước |
| `[Row 10]` | 1. Điều chỉnh ngân sách giữa các phòng ban, bộ phận theo nhu cầu thực tế. | 4. Cho phép thêm mới hạng mục chi phí khi Budget đã planning và đang được sử dụng |
| `[Row 11]` | 2. Hỗ trợ các điều chỉnh đặc thù cho từng bộ phận (PR, Marketing, v.v.). | 5. Xây dựng chức năng import hàng loạt hạng mục chi phí khi làm Adjustment |
| `[Row 12]` | — | 6. Điều chỉnh Hạng mục chi phí của ABCD có 1 vài hạng mục xác định theo tỷ lệ % (hoặc 1 công thức để tính ra số) |
| `[Row 13]` | Quản lý điều chuyển ngân sách giữa các hạng mục ngân sách (Manage Budget Transfer) | 2. Bổ sung chức năng import trong các quy trình *(gộp `D13:D14`)* |
| `[Row 14]` | 1. Điều chuyển ngân sách giữa các hạng mục trong nội bộ phòng ban và giữa các phòng ban. | *(thuộc vùng gộp `D13:D14`)* |

### `EP002` — Phân Hệ Phê Duyệt Sử Dụng Chi Phí (Expense Approval - Proposal)

- **Tọa độ Excel:** `[Row 15]` | **Chi phí:** `136,490,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 15]` | Chức năng không có sẵn trên hệ thống, cần xây dựng mới theo yêu cầu | 1. Xây dựng chức năng Yêu cầu sử dụng chi phí giải trình trước khi tạo PR |

### `EP003` — Phân Hệ Quản Lý Quy Trình Mua Hàng (Procurement Management)

- **Tọa độ Excel:** `[Row 16–43]` | **Chi phí:** `473,470,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 16]` | Quản lý cây danh mục hàng hoá (Manage Item Tree) | 3. Bổ sung import tạo mới hàng loạt danh mục hàng hóa |
| `[Row 17]` | 1. Xây dựng và quản lý danh mục hạng mục hàng hoá (Items Category). | 4. Cần có tính năng mở rộng các hạng mục chưa có sẵn trong cây hạng mục - kèm theo diễn giải cho thời gian đầu sử dụng |
| `[Row 18]` | 2. Thiết lập cấu trúc cây hàng hoá theo từng hạng mục. | 5. Cần phân nhóm danh mục có sẵn / phát sinh đi theo luồng xử lý bởi Procurement hoặc Admin |
| `[Row 19]` | Quản lý hàng hóa có sẵn với NCC dựa trên hợp đồng nguyên tắc (Manage Catalog) | — *(ô trống gộp `D19:D21`)* |
| `[Row 20]` | 1. Upload bảng giá theo từng nhà cung cấp | — |
| `[Row 21]` | 2. Điều chỉnh thời gian và gia hạn hiệu lực bảng giá | — |
| `[Row 22]` | Quản lý yêu cầu mua sắm dựa trên hàng hóa có sẵn giá và NCC (Manage PR Shopping List) | 3. Bổ sung thông tin Supplier và List hàng hóa có sẵn giá |
| `[Row 23]` | 1. Mua hàng dựa trên hàng hoá từ hợp đồng khung (Hợp đồng nguyên tắc) | 4. Phần Budget đang quy về Brand, không phân bổ theo cửa hàng như hiện tại. Đã thống nhất control ngân sách trên Brand => Cụ thể sẽ trao đổi thêm trong Workshop |
| `[Row 24]` | — | 4. Cần trao đổi thêm khi có nhiều cửa hàng thực hiện order VPP. |
| `[Row 25]` | — | \*\* Note: ABCD cần discuss thêm quy trình approve/reject RF từ Procurement theo rule VPP. |
| `[Row 26]` | Quản lý yêu cầu mua sắm (Manage Purchase Requisition) | 3. Bổ sung import hàng loạt danh mục hàng hoá khi tạo mới PR |
| `[Row 27]` | 1. Quy trình đề nghị mua sắm hàng hoá từ HO/Brand/Store cần sourcing cần có PO, cần có hợp đồng | 4. Ngân sách phân bổ theo đầu Brand, nếu Requester biết phân bổ về Store nào thì chọn Store phân bổ, không thì chỉ cần chọn Brand => Việc phân bổ này phải xuất ra được trong báo cáo |
| `[Row 28]` | 2. Quy trình đề nghị mua sắm hàng hoá từ HO/Brand/Store nhỏ lẻ không cần có PO, không cần hợp đồng | UNIT phản hồi: Nếu brand không có store thì ngân sách đến brand, nếu brand có store cần chọn cụ thể store hoặc other store, không thể chọn brand nếu có store vì không biết trừ vào ngân sách nào trên tổng (thảo luận thêm trong Workshop) |
| `[Row 29]` | — | 5. Yêu cầu hoàn trả lại Ngân sách bằng cách đóng PR nếu không sử dụng hết PR (do có tình huống giá trị thanh lý có thể thấp hơn hợp đồng đã ký) |
| `[Row 30]` | — | 6. Bổ sung màn hình filter PR đã approve nhưng pending chưa tạo PO. |
| `[Row 31]` | — | 7. 1 PR chưa cho phép tạo được nhiều PO. |
| `[Row 32]` | — | 8. Từ màn hình show: PR pending chưa tạo PO có thể link qua tạo PO không. |
| `[Row 33]` | — | 9. Cần bổ sung tính năng tracking tiến trình. |
| `[Row 34]` | — | 10. Bổ sung tính năng theo dõi theo Turn Around Time (TAT) |
| `[Row 35]` | Quản lý đặt hàng với nhà cung cấp dựa trên yêu cầu chi tiêu (Manage Purchase Order) *(gộp `C35:C36`)* | 1. Thêm check đánh dấu PO cần làm hợp đồng sẽ notify cho bộ phận legal làm hợp đồng |
| `[Row 36]` | *(thuộc vùng gộp `C35:C36`)* | 2. Đóng PO trả lại ngân sách còn dư về PR |
| `[Row 37]` | Quản lý giao nhận hàng (Manage Goods Receipt) | 1. Điều chỉnh luồng tạo GR theo loại là Goods hoặc Service |
| `[Row 38]` | - Manage Goods Receip Note (Quản lý nhận hàng và tiến độ giao hàng) | &nbsp;&nbsp;&nbsp;&nbsp;+ Goods sẽ theo số lượng hàng hóa thực nhận, có làm payment |
| `[Row 39]` | - Kiểm soát nhận hàng với loại đơn hàng là Dịch vu/Hàng hoá | &nbsp;&nbsp;&nbsp;&nbsp;+ Service: tách 2 GR riêng, trong đó |
| `[Row 40]` | - Kiểm soát thông tin nhận hàng với đơn hàng đã đặt | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\* Trả bằng tiền -> cần làm thanh toán |
| `[Row 41]` | — | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\* Trả bằng hàng hóa -> không làm thanh toán |
| `[Row 42]` | — | 2. Bổ sung tình huống nhận hàng nhiều hơn giá trị PO > 5% hoặc quá 50 triệu thì cần raise extra PR và PO => 1 GR cần cho add nhiều PO |
| `[Row 43]` | — | 3. Bổ sung chức năng import thực tế xuất hàng (dành cho Finance) để trả lại Ngân sách |

### `EP004` — Phân Hệ Thông Tin Hợp Đồng Và Tạo Hợp đồng theo template (Contract Management)

- **Tọa độ Excel:** `[Row 44–46]` | **Chi phí:** `170,613,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 44]` | Chức năng không có sẵn trên hệ thống, cần xây dựng mới theo yêu cầu *(gộp `C44:C46`)* | 1. Quản lý file template hợp đồng kết nối được PO-Hợp đồng- Payment - Thanh lý |
| `[Row 45]` | *(thuộc vùng gộp `C44:C46`)* | 2. Xây dựng quy trình phê duyệt hợp đồng, liệt kê được danh sách các Hợp đồng đã tạo, đã duyệt, đã hoàn thành |
| `[Row 46]` | *(thuộc vùng gộp `C44:C46`)* | 3. Payment Term (Lịch thanh toán): quản lý nội dung đợt thanh toán để gen động theo payment term trong hợp đồng |

### `EP005` — Phân Hệ Quản Lý Và Phê Duyệt Nhà Cung Cấp (Vendor Approval)

- **Tọa độ Excel:** `[Row 47–49]` | **Chi phí:** `200,489,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 47]` | Chức năng không có sẵn trên hệ thống, cần xây dựng mới theo yêu cầu *(gộp `C47:C49`)* | 1. Xây dựng Vendor Pool: gồm danh sách NCC đã có và NCC tạo mới sau này |
| `[Row 48]` | *(thuộc vùng gộp `C47:C49`)* | 2. Xây dựng quy trình duyệt vendor và tích hợp tạo code ở Oracle |
| `[Row 49]` | *(thuộc vùng gộp `C47:C49`)* | 3. Xây dựng Vendor Rating: đánh giá vả thẩm định NCC |

### `EP006` — Phân Hệ Quản Lý Xuất Nhập Tồn (Inventory Management)

- **Tọa độ Excel:** `[Row 50–51]` | **Chi phí:** `90,994,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 50]` | 1. Quản lý hàng tồn kho (Manage Inventory) | — *(ô trống gộp `D50:D51`)* |
| `[Row 51]` | 2. Nhập số lượng xuất kho thực tế | — |

### `EP007` — Phân Hệ Quản Lý Thanh Toán (Payment Management)

- **Tọa độ Excel:** `[Row 52–69]` | **Chi phí:** `363,974,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 52]` | Thanh toán cho chi phí chung (Payment General Expense) *(gộp `C52:C65`)* | 1. Đối với hoá đơn (Invoice), yêu cầu xây dựng chức năng đọc Hóa đơn điện tử từ file XML |
| `[Row 53]` | *(thuộc vùng gộp `C52:C65`)* | 2. Trong payment cần ghi nhận số tiền trước VAT, số tiền VAT và sau VAT |
| `[Row 54]` | *(thuộc vùng gộp `C52:C65`)* | 3. Tích hợp với OF đẩy lệnh thanh toán và nhận trạng thái thanh toán từ OF để ghi nhận trừ chi phí ngân sách |
| `[Row 55]` | *(thuộc vùng gộp `C52:C65`)* | 4. Điều chỉnh UI/UX phù hợp với quy trình ABCD (thêm các warning message, thêm các trường thông tin cần cho kế toán...) |
| `[Row 56]` | *(thuộc vùng gộp `C52:C65`)* | 5. Chưa custom được địa chỉ store khi giao VPP, dụng cụ-NCC giao đến store |
| `[Row 57]` | *(thuộc vùng gộp `C52:C65`)* | 6. Chưa add store code/name (ABCD đã gởi masterfile COA, thể hiện được brand/store sử dụng) |
| `[Row 58]` | *(thuộc vùng gộp `C52:C65`)* | 7. Phải tải về các file đính kèm mới xem được, không view trực tiếp (cần view trực tiếp tại màn hình payment) |
| `[Row 59]` | *(thuộc vùng gộp `C52:C65`)* | 8. Cho phép add Goods receipt có thể thực hiện trên giao diện payment request (Hiện tại bước goods receipt tách chức năng riêng theo từng PO, có thể customize thao tác trên giao diện payment) |
| `[Row 60]` | *(thuộc vùng gộp `C52:C65`)* | 9. Các trường thông tin invoice chưa có: số trước INV, số amount thuế, .... |
| `[Row 61]` | *(thuộc vùng gộp `C52:C65`)* | 10. Deposit cũng cần Finance staff check trước khi FM duyệt (Tạo theo bước Finance staff check) |
| `[Row 62]` | *(thuộc vùng gộp `C52:C65`)* | 11. FIN staff cần check theo từng loại chứng từ nên cần theo account nhằm asign to PIC |
| `[Row 63]` | *(thuộc vùng gộp `C52:C65`)* | 12. Mục Attached file không cho xem các file đính kèm. |
| `[Row 64]` | *(thuộc vùng gộp `C52:C65`)* | 13. Thêm chức năng view PO trên bước finance staff check payment (Cần view PO trên giao diện payment để kiểm tra các thông tin) |
| `[Row 65]` | *(thuộc vùng gộp `C52:C65`)* | 14. Chưa xuất được file excel phần phân bổ chi phí: Expense To Be Charged To (Cần xuất được file để Finance kiểm tra user có phân bổ đúng hay không?) |
| `[Row 66]` | Thanh toán qua đơn hàng đặt hàng với nhà cung cấp, qua nhiều nguồn (Payment PO) | 15. Trường hợp chi phí phải phân bổ nhiều tháng (đây là chi phí), cần có cột thể hiện |
| `[Row 67]` | Thanh toán với yêu cầu chi tiêu mà không cần qua PO (Payment PR) | 16. Khi tạo New Payment cần có box để search PR/PO để copy Mã PR/PO và tạo payment trên thông tin có sẵn. |
| `[Row 68]` | Thanh toán tạm ứng/đặt cọc (Payment Advance/Deposit) | 1. Tích hợp với OF đẩy lệnh thanh toán và nhận trạng thái thanh toán từ OF để ghi nhận trừ chi phí ngân sách |
| `[Row 69]` | Thanh toán hoàn ứng (Payment Cash Advance Clearance) | 1. Tích hợp với OF đẩy lệnh thanh toán và nhận trạng thái thanh toán từ OF để ghi nhận trừ chi phí ngân sách |

### `EP008` — Tích Hợp Giao Tiếp Với Các Hệ Thống Khác (Integration)

- **Tọa độ Excel:** `[Row 70–74]` | **Chi phí:** `180,406,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 70]` | Tích hợp hệ thống thanh toán/kế toán (Oracle ERP) | — *(ô trống gộp `D70:D74`)* |
| `[Row 71]` | Tích hợp hệ thống nhân sự | — |
| `[Row 72]` | Tích hợp quy trình phê duyệt (BPM Engine) | — |
| `[Row 73]` | Tích hợp mạng lưới tổ chức | — |
| `[Row 74]` | Tích hợp AD/LDAP | — |

### `EP009` — Di Chuyển Data Hiện Có Vào Hệ Thống (Data Migration)

- **Tọa độ Excel:** `[Row 75–76]` | **Chi phí:** `32,047,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 75]` | 1. Di chuyển các data nghiệp vụ đang còn chưa hoàn thành cho các module như: BUDGET, PR, PO, GR (Data Ongoing) | — *(ô trống gộp `D75:D76`)* |
| `[Row 76]` | 2. Di chuyển các master data hiện có lên hệ thống mới như Quotation, Contract, Vendor/Supplier | — |

### `EP010` — Danh mục dữ liệu dùng chung (Master Data)

- **Tọa độ Excel:** `[Row 77–86]` | **Chi phí:** `227,484,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 77]` | 1. Danh mục chi phí (Expense Type) | 11. Department: cần thêm chức năng quản lý các Cost Center thuộc Department nào (Store thuộc Brand) |
| `[Row 78]` | 2. Danh mục tài khoản (Account Code) | 12. Cần thêm chức năng Address: Quản lý các địa chỉ văn phòng/brand/store để giao nhận hàng |
| `[Row 79]` | 3. Danh mục phòng ban (Cost Center) | — |
| `[Row 80]` | 4. Phân bổ chi phí (Allocate Expense Type) | — |
| `[Row 81]` | 5. Phân bổ tài khoản (Allocate Account Code) | — |
| `[Row 82]` | 6. Danh mục hàng hóa dịch vụ (Goods/Service Category) | — |
| `[Row 83]` | 7. Quản lý đơn vị hàng hóa (Unit of Measure) | — |
| `[Row 84]` | 8. Quản lý Tỉnh/Thành phố (City Management) | — |
| `[Row 85]` | 9. Thông tin Ngân hàng (Bank) | — |
| `[Row 86]` | 10. Quản lý chi nhánh (Branch Management) | — |

### `EP011` — Báo Cáo (Report)

- **Tọa độ Excel:** `[Row 87–94]` | **Chi phí:** `204,735,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 87]` | 1. Báo cáo thông tin ngân sách so với kế hoạch đã sử dụng | — *(ô trống gộp `D87:D94`)* |
| `[Row 88]` | 2. Report for PR (Báo cáo yêu cầu chi tiêu) | — |
| `[Row 89]` | 3. Report for PO (Báo cáo danh sách đơn hàng đặt hàng nhà cung cấp) | — |
| `[Row 90]` | 4. Report for GR (Báo cáo Kiểm soát nhận hàng) | — |
| `[Row 91]` | 5. Report Analyst (Báo cáo và dự báo nhu cầu mua sắm) | — |
| `[Row 92]` | 6. Report Vendor (Báo cáo thông tin lịch sử đặt hàng với NCC, tổng tiền đã trả cho NCC) | — |
| `[Row 93]` | 7. Report Payment (Báo cáo thanh toán) | — |
| `[Row 94]` | 8. Report Advance (Báo cáo tạm ứng của nhân viên) | — |

### `EP012` — Quản Trị Hệ Thống (Administration)

- **Tọa độ Excel:** `[Row 95–101]` | **Chi phí:** `61,875,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 95]` | 1. Cấu hình tham số hệ thống (System Parameters) | — *(ô trống gộp `D95:D101`)* |
| `[Row 96]` | 2. Quản trị người dùng (User Management) | — |
| `[Row 97]` | 3. Quản trị nhóm người dùng (Group Management) | — |
| `[Row 98]` | 4. Quản trị quyền (Role Management) | — |
| `[Row 99]` | 5. Quản lý phân quyền (User Permissions) | — |
| `[Row 100]` | 6. Quản lý nơi lưu trữ (Storage Management) | — |
| `[Row 101]` | 7. Quản lý thông báo (Notification) / Email | — |

### `EP013` — Quản Lý Quy Trình (System Management)

- **Tọa độ Excel:** `[Row 102–104]` | **Chi phí:** `41,250,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 102]` | 1. Quản lý nghiệp vụ (Process Management) | `.` *(ký tự gốc trong ô gộp `D102:D104`)* |
| `[Row 103]` | 2. Quản lý quy trình (Process Management) | — |
| `[Row 104]` | 3. Quản lý ủy quyển (Delegation Config) | — |

### `EP014` — UAT và các công việc hỗ trợ khác

- **Tọa độ Excel:** `[Row 105]` | **Chi phí:** `437,250,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 105]` | Thực hiện trong quá trình triển khai dự án | — |

### `EP015` — Standard Package/Gói phần mềm chuẩn

- **Tọa độ Excel:** `[Row 106]` | **Chi phí:** `875,000,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 106]` | Chi phí nền tảng | — |

### `EP016` — Gói hỗ trợ sau Golive

- **Tọa độ Excel:** `[Row 107]` | **Chi phí:** `24,750,000 VND`

| Row | Mô tả tính năng hiện hữu (Cột C) | Yêu cầu phát triển (Cột D) |
| :---: | :--- | :--- |
| `[Row 107]` | Các công việc hỗ trợ khi Golive (sửa lỗi, tinh chỉnh hệ thống, hướng dẫn sử dụng,...) | — |

### `EP107` — Chiết khấu chi phí dịch vụ & Tổng cộng

| Row | STT (Cột A) | Nội dung (Cột B / D) | Chi phí (VND) (Cột E) |
| :---: | :---: | :--- | ---: |
| `[Row 108]` | `EP107` | Chiết khấu chi phí dịch vụ *(gộp `B108:D108`)* | `-214,433,000` |
| `[Row 109]` | — | **TỔNG** | **3,600,000,000** |

---

## 3. Ghi Chú Kiểm Tra Toàn Vẹn Dữ Liệu Nguồn

- **Tổng số dòng đã ánh xạ:** `109 / 109` dòng (`[Row 1]` tiêu đề cột + `[Row 2–107]` 16 hạng mục `EP001`–`EP016` + `[Row 108]` chiết khấu `EP107` + `[Row 109]` dòng `TỔNG`).
- **Các đặc điểm nguyên bản trong Excel được bảo lưu:**
  - Mã chiết khấu ghi `EP107` (`[Row 108]`, thay vì `EP017`).
  - Đánh số mục ở Cột D bắt đầu từ số tiếp nối Cột C ở một số phân hệ (ví dụ `EP001`, `EP003`, `EP010`) và có 2 dòng cùng đánh số `4.` tại `EP003` (`[Row 23]` và `[Row 24]`).
  - Các mục có ghi chú cần làm rõ thêm trong Workshop đã được giữ nguyên tại `[Row 23]`, `[Row 24]`, `[Row 25]`, `[Row 28]`.
  - Tệp Excel gốc không chứa thông tin số hợp đồng, ngày hiệu lực, thời lượng dự án, mốc Go-Live hay mục Out-of-Scope riêng (`[TBD]` — cần đối chiếu Hợp đồng chính thức).
