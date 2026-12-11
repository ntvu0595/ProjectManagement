# Sprint 01 — Sprint Backlog (Mô Hình Cuốn Chiếu — Baseline v1.0)

> [!IMPORTANT]
> - **Trạng thái Baseline:** `Sprint 01 Backlog v1.0 — Đã duyệt bởi PM` | **Ngày chốt:** `2026-12-11`
> - **Nguồn dữ liệu kế thừa (Zero Fabrication):** `02-planning/master-schedule.md` (`Baseline v1.0 — 2 QA / 9.5 FTE`), `02-planning/wbs-dictionary.md` (Acceptance Criteria làm chuẩn DoR), `02-planning/estimation-sheet.xlsx` (`O, M, P, PERT MD`), `01-initiation/stakeholder-register.md` (`Baseline v1.1` — đội triển khai & đầu mối ABCD) và `02-planning/risk-register.md` (`R-01`–`R-11`).
> - **Nguyên tắc cuốn chiếu (Rolling-Wave — Chưa có SRS đầy đủ):** Sprint 01 **không đưa các chức năng nghiệp vụ phức tạp cần SRS vào lập trình**. Toàn bộ năng lực tập trung vào: **(1) Khởi động & gỡ điểm chặn `[TBD]`/`[External]`**, **(2) Hạ tầng DEV/SIT/UAT, Init Repo/BE-FE, CI/CD & 3 `[Tech Spike]` mở đường**, và **(3) Discovery Workshop khảo sát nền tảng GĐ 1** tạo đầu vào soạn SRS cho Sprint 02.
> - **Quy tắc đặt tên:** 100% Sprint Task tuân thủ `[WBS-X.Y.Z] <Động từ hành động> <đối tượng cụ thể>`.

---

## 1. Thông Tin Sprint 01

- **Sprint:** `Sprint 01` *(Giai đoạn Khởi động, Hạ tầng Nền tảng & Discovery Workshop — Cuốn chiếu)*
- **Thời gian:** `[TBD]` → `[TBD]` *(Chưa chốt ngày; tham chiếu ngày làm việc đầu tiên trong `master-schedule.md` là `2027-01-04`, khuyến nghị khung 2 tuần = `10` ngày làm việc)*
- **Sprint Goal:** Hoàn tất Kickoff và chốt toàn bộ điểm mở tổ chức (`KO-01`..`KO-07`); thiết lập hạ tầng môi trường `DEV/SIT/UAT` (`ACT-001` trên Đường găng), khởi tạo khung dự án BE/FE & CI/CD DEV; chạy xong 3 `[Tech Spike]` rủi ro cao (PnL 25MB/SMTP, Oracle ERP/OF, HR/Org/AD); và hoàn tất Discovery Workshop GĐ 1 (RBAC & Master Data COA/Brand-Store) làm đầu vào viết SRS ngay đầu Sprint 02.
- **Phạm vi `WBS-ID` mục tiêu:**
  - **Cam kết lõi (`Committed` — `10` WBS / `10` Activity gốc):** `WBS-INT.2.2`, `WBS-INT.1.1`, `WBS-INT.2.1`, `WBS-1.1.1`, `WBS-1.2.1`, `WBS-1.2.2`, `WBS-1.3.1`, `WBS-1.3.2`, `WBS-4.2.1` *(Tech Spike)*, `WBS-4.2.2` *(Tech Spike)*.
  - **Mở rộng có điều kiện (`Stretch` — `3` Activity):** `ACT-002` (`WBS-INT.1.1`), `ACT-006` (`WBS-1.1.1`), `ACT-024` (`WBS-1.4.1`) — chỉ kích hoạt trong Sprint 01 nếu `KO-04` nâng tạm DevOps lên `1.0 FTE` hoặc thời lượng Sprint > 2 tuần.
- **Tổng Effort kế thừa từ `estimation-sheet.xlsx`:** **`31.83 MD`** *(Cam kết lõi — 10 Activity gốc)* | **`+8.50 MD`** *(Stretch — 3 Activity)*.
- **Team Capacity & Cân Đối Nhân Sự Kiêm Nhiệm (`80%` Focus Factor):**

| Vai trò | Nhân sự UNIT (`stakeholder-register.md`) | Công suất tham chiếu *(nếu Sprint = 10 ngày LV @ 80%)* | Tải Sprint 01 cam kết (MD kế thừa) | Ghi chú kiểm soát quá tải & kiêm nhiệm |
| :--- | :--- | :-: | :-: | :--- |
| **`PM`** | Nguyễn Duy Hà (`STK-U03`, `hand`) | `8.00 MD` *(1.0 FTE)* | **`6.17 MD`** (`ACT-005`) | Cân bằng (~77%); phối hợp `STK-A05` Nguyễn Từ Ngọc Bích (PM ABCD). |
| **`SA / DevOps`** *(Kiêm nhiệm `KO-04`)* | Hứa Thành Hưng (`STK-U05`, `hunght`) | **`4.00 MD`** *(0.5 FTE DevOps)* | **`3.67 MD`** (`ACT-001`) | **Không dồn `ACT-002/003/006` lên `hunght` cùng lúc** để tránh quá tải `>300%`; giao phần Init Repo/Scaffold BE-FE trong `ACT-003` cho BE/FE hỗ trợ. |
| **`BA`** *(Nút thắt #1)* | Hoàng Thị Hằng (`STK-U04`, `hanght`) | `8.00 MD` *(1.0 FTE)* | **`8.74 MD`** (`ACT-021, 008, 011`) | Sát trần tải; đẩy `ACT-024` (`3.17 MD`) sang Stretch và cần chốt sớm BA phía ABCD (`TBU` — `KO-03`) để chia tải chuẩn bị Workshop. |
| **`BE`** *(2 người)* | Trần Phước Hậu (`STK-U07`, `hautp`), Đàm Trọng Nhân (`STK-U08`, `nhandt`) | `16.00 MD` *(2.0 FTE)* | **`8.51 MD`** (`ACT-018, 052, 133`) + phần BE `ACT-003` | Cân bằng (~60–65%); tận dụng 2 BE chạy song song 3 `[Tech Spike]` và dựng khung BE trong lúc chờ SRS. |
| **`FE / UI-UX`** *(Kiêm nhiệm `KO-05`)* | Nguyễn Hồng Phong (`STK-U06`, `phongnh` — FE Lead/UI-UX), Trần Văn Thành (`STK-U09`, `thanhtv` — FE) | `[TBD — Chốt KO-05]` *(2 nhân sự thực tế)* | Phần FE `ACT-003` (`3.67 MD` chung) + dự Workshop UI | **Không giao code màn hình nghiệp vụ**; tập trung dựng khung FE/component nền & khảo sát chuẩn UI ABCD để không quá tải kiêm nhiệm. |
| **`QA`** *(2 người)* | Từ Ngọc Diệp (`STK-U10`, `dieptn`), Phan Thị Thu Uyên (`STK-U11`, `uyenptt`) | `16.00 MD` *(2.0 FTE)* | **`1.08 MD`** (`ACT-007` chuẩn bị) + dự Workshop | Nhẹ tải đầu kỳ; soạn sẵn Smoke Test EP2P & tham gia Workshop rà soát tính kiểm thử (testability) cho Master Data/RBAC. |
| **`PQA (CMMI)`** | Phạm Thanh Thúy (`STK-U12`, `thuypt`) | `[TBD — Ngoài quỹ PERT kỹ thuật]` | Giám sát quy trình | Review Project Charter, quy trình CCB, DoR/DoD và cấu hình kho mã nguồn theo chuẩn CMMI. |

---

## 2. Kiểm Tra Definition of Ready (DoR Gate — Theo Chuẩn `wbs-dictionary.md`)

> *Lưu ý Sprint 01:* Áp dụng ngoại lệ có kiểm soát cho mô hình cuốn chiếu — hạng mục Hạ tầng, Init, `[Tech Spike]` và Discovery Workshop sử dụng **Acceptance Criteria của `02-planning/wbs-dictionary.md`** làm chuẩn DoR (không chờ SRS đầy đủ). Mọi hạng mục lập trình tính năng nghiệp vụ (`WBS-1.2.*` code, `WBS-2.*`–`WBS-4.*` code) **chưa đạt DoR** do chưa có SRS và được giữ ngoài Sprint 01.

| WBS-ID | Phạm vi trong Sprint 01 | Nguồn chuẩn DoR (`wbs-dictionary.md`) | Acceptance Criteria rõ ràng? | Blocker / Điều kiện tiên quyết cần gỡ | Kết quả DoR |
| :--- | :--- | :--- | :-: | :--- | :-: |
| `WBS-INT.2.2` | Kickoff, Charter, CCB/CR & Lịch Workshop | `wbs-dictionary.md:86` + `stakeholder-register.md` | **Đạt** | Không có blocker; cần chốt `KO-01`..`KO-07` ngay tại buổi Kickoff. | **`Ready`** |
| `WBS-INT.1.1` | Thiết lập hạ tầng DEV/SIT/UAT (`ACT-001`) | `wbs-dictionary.md:83` | **Đạt** | `[External - Khách hàng]` IT ABCD (`STK-A04`) cấp server/tài nguyên mạng (`R-03`) & chốt `KO-04`. | **`Ready (Có điều kiện IT)`** |
| `WBS-INT.2.1` | Init kho mã nguồn, khung BE/FE & CI/CD DEV (`ACT-003`) | `wbs-dictionary.md:85` | **Đạt** | Phần repo/scaffold chạy độc lập ngay ngày 1; phần tự động deploy SIT/UAT nối sau `ACT-001/002`. | **`Ready`** |
| `WBS-1.1.1` | Chuẩn bị checklist Smoke Test EP2P chuẩn (`ACT-007`) | `wbs-dictionary.md:18` | **Đạt** | Chuẩn bị kịch bản đạt Ready; thực thi kiểm thử phụ thuộc cài xong gói chuẩn (`ACT-006`). | **`Ready (Phần chuẩn bị)`** |
| `WBS-1.3.1` | `[Tech Spike]` Upload PnL 20–25MB & SMTP (`ACT-018`) | `wbs-dictionary.md:22` | **Đạt** | `[External - Khách hàng]` Cần thông số chính sách lưu trữ & SMTP server từ IT ABCD (`R-11`). | **`Ready (Có điều kiện IT)`** |
| `WBS-4.2.1` | `[Tech Spike]` Khảo sát API/Kết nối Oracle ERP/OF (`ACT-052`) | `wbs-dictionary.md:64` | **Đạt** | `[External - Khách hàng]` Cần tài liệu API/Interface & sandbox Oracle từ IT ABCD (`R-05`). | **`Ready (Có điều kiện IT)`** |
| `WBS-4.2.2` | `[Tech Spike]` Khảo sát HR, Org Chart & AD/LDAP (`ACT-133`) | `wbs-dictionary.md:65` | **Đạt** | `[External - Khách hàng]` Cần đầu mối HR (`KO-06`) & IT ABCD (`STK-A04`) cung cấp giao thức (`R-08`). | **`Ready (Có điều kiện IT)`** |
| `WBS-1.3.2` | Discovery Workshop ma trận phân quyền RBAC (`ACT-021`) | `wbs-dictionary.md:23` | **Đạt** | Cần chốt lịch Workshop với TP CNTT (`STK-A04`) và các TP Nghiệp vụ ABCD (`STK-A06`–`A13`). | **`Ready`** |
| `WBS-1.2.1` | Discovery Workshop Expense Type, Account Code & COA (`ACT-008`) | `wbs-dictionary.md:19` | **Đạt** | `[External - Khách hàng]` ABCD xác nhận bản Masterfile COA chính thức (`STK-A13`, `STK-A06`). | **`Ready`** |
| `WBS-1.2.2` | Discovery Workshop Cost Center, Store–Brand & Address (`ACT-011`) | `wbs-dictionary.md:20` | **Đạt** | `[External - Khách hàng]` ABCD cung cấp danh sách phòng ban/Brand–Store & địa chỉ giao nhận. | **`Ready`** |

---

## 3. Danh Sách Sprint Tasks (100% Động Từ Hành Động — Truy Vết `WBS-ID` & `ACT-ID`)

### 3.1. Nhóm Cam Kết Lõi Sprint 01 (`Committed` — `12` Tasks / `10` Activity gốc = `31.83 MD`)

| Task ID | WBS-ID | Ref (`ACT-ID` / SOW) | Tên Sprint Task (`[WBS-X.Y.Z] <Động từ> ...`) | Role / Owner (`stakeholder-register.md`) | Estimate *(kế thừa `estimation-sheet.xlsx`)* | DoD Check *(Tiêu chí hoàn thành Task)* | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :-: |
| **`S01-T01`** | `WBS-INT.2.2` | `ACT-005` / `KO-01..07` | `[WBS-INT.2.2] Tổ chức họp Kickoff dự án và chốt 7 mục mở (KO-01..KO-07) từ Stakeholder Register` | `PM` — **Nguyễn Duy Hà** (`STK-U03`) & **Nguyễn Từ Ngọc Bích** (`STK-A05`) | `[Thuộc quỹ 6.17 MD của ACT-005]` | Có Biên bản Kickoff lưu `04-monitoring-control/meeting-minutes/`; chốt đủ liên hệ, vị trí `TBU`, tỷ lệ `DevOps` & `FE/UI-UX`. | `To Do` |
| **`S01-T02`** | `WBS-INT.2.2` | `ACT-005` / `G-02, G-10` | `[WBS-INT.2.2] Hoàn thiện Project Charter, quy trình kiểm soát thay đổi (CCB/CR) và phát hành lịch Discovery Workshop` | `PM` — **Nguyễn Duy Hà** (`STK-U03`) *(PQA **Phạm Thanh Thúy** `STK-U12` review CMMI)* | **`6.17 MD`** *(Quỹ ACT-005: O=4, M=6, P=9 — bao gồm `S01-T01..T03`)* | `project-charter.md` trình Đồng GĐDA 2 bên (`A02, A03, U02`) duyệt; lịch họp Daily/Weekly/Monthly/Workshop ban hành đủ 2 bên. | `To Do` |
| **`S01-T03`** | `WBS-INT.2.2` | `ACT-005` / `R-02..11` | `[WBS-INT.2.2] Phát hành danh sách yêu cầu đầu vào [External - Khách hàng] tới IT và các phòng ban nghiệp vụ ABCD` | `PM` — **Nguyễn Duy Hà** (`STK-U03`) phối hợp **Võ Ngọc Trí** (`STK-A04`) | `[Thuộc quỹ 6.17 MD của ACT-005]` | Gửi chính thức checklist yêu cầu server/VPN/SMTP, Masterfile COA, tài liệu API Oracle/HR/AD & chốt hạn bàn giao từ ABCD. | `To Do` |
| **`S01-T04`** | `WBS-INT.1.1` | `ACT-001` **`(CRITICAL)`** / `R-03` | `[WBS-INT.1.1] Khảo sát cấu hình khuyến nghị và thiết lập hạ tầng môi trường DEV / SIT / UAT` | `SA/DevOps` — **Hứa Thành Hưng** (`STK-U05`) *(phối hợp IT ABCD **Võ Ngọc Trí** `STK-A04`)* | **`3.67 MD`** *(ACT-001: O=2, M=3.5, P=6 — `9.17` ngày LV @ `0.5 FTE`)* | 3 môi trường DEV/SIT/UAT được cấp phát tách biệt, có tài liệu thông số kỹ thuật môi trường đạt AC #1, #3 của `WBS-INT.1.1`. | `To Do` |
| **`S01-T05`** | `WBS-INT.2.1` | `ACT-003` / `KO-04, KO-05` | `[WBS-INT.2.1] Khởi tạo kho mã nguồn, quy ước nhánh (Git), khung dự án BE/FE và cấu hình pipeline CI/CD cơ bản cho môi trường DEV` | `BE` — **Trần Phước Hậu** (`STK-U07`), `FE/UI-UX` — **Nguyễn Hồng Phong** (`STK-U06`), `FE` — **Trần Văn Thành** (`STK-U09`) *(SA **Hứa Thành Hưng** duyệt)* | **`3.67 MD`** *(Quỹ ACT-003: O=2, M=3.5, P=6 — deploy tự động SIT/UAT hoàn tất sau `ACT-002`)* | Repo Git phân quyền chuẩn, khung code BE & FE build/lint sạch không lỗi, pipeline build/deploy DEV chạy tự động có release tag. | `To Do` |
| **`S01-T06`** | `WBS-1.3.1` | `ACT-018` / `EP012`, `R-11` | `[WBS-1.3.1] Thực hiện [Tech Spike] khảo sát giới hạn upload/lưu trữ tệp lớn (20–25MB PnL) và yêu cầu cấu hình SMTP/Email` | `BE` — **Đàm Trọng Nhân** (`STK-U08`) *(SA **Hứa Thành Hưng** `STK-U05` review)* | **`1.67 MD`** *(ACT-018: O=1, M=1.5, P=3)* | Có báo cáo kết quả Tech Spike (giới hạn proxy/storage ≥25MB, timeout, thông số SMTP/TLS) được SA xác nhận, không còn điểm mờ cho `ACT-019`. | `To Do` |
| **`S01-T07`** | `WBS-4.2.1` | `ACT-052` / `EP008 R70`, `R-05` | `[WBS-4.2.1] Thực hiện [Tech Spike] khảo sát đặc tả API/Interface, xác thực và kết nối mạng tới Oracle ERP / Oracle Financials (OF)` | `BE` — **Trần Phước Hậu** (`STK-U07`) *(phối hợp SA `STK-U05` & IT ABCD `STK-A04`)* | **`3.67 MD`** *(ACT-052: O=2, M=3.5, P=6)* | Có tài liệu đánh giá giao tiếp Oracle ERP/OF (endpoint tạo mã NCC & đẩy lệnh thanh toán, cơ chế auth, firewall, phương án mock test). | `To Do` |
| **`S01-T08`** | `WBS-4.2.2` | `ACT-133` / `EP008 R71,73–74`, `R-08` | `[WBS-4.2.2] Thực hiện [Tech Spike] khảo sát giao thức kết nối và cấu trúc dữ liệu của 3 hệ thống: Nhân sự (HR), Mạng lưới tổ chức (Org Chart) và AD/LDAP` | `BE` — **Đàm Trọng Nhân** (`STK-U08`) *(phối hợp IT ABCD `STK-A04` & đầu mối HR)* | **`3.17 MD`** *(ACT-133: O=1.5, M=3, P=5.5)* | Có tài liệu ánh xạ giao thức/schema của 3 nguồn HR, Org Chart, AD/LDAP và danh sách yêu cầu mở kết nối gửi IT ABCD. | `To Do` |
| **`S01-T09`** | `WBS-1.3.2` | `ACT-021` **`(CRITICAL)`** / `EP012 R96–99` | `[WBS-1.3.2] Tổ chức Discovery Workshop thu thập và chốt ma trận phân quyền RBAC (User, Group, Role, Permissions) theo phòng ban/Brand/Store` | `BA` — **Hoàng Thị Hằng** (`STK-U04`) *(đầu mối ABCD: **Võ Ngọc Trí** `A04`, **Nguyễn Từ Ngọc Bích** `A05` & các TP `A06–A13`)* | **`3.58 MD`** *(ACT-021: O=2, M=3.5, P=5.5)* | Biên bản Workshop lưu `02-planning/workshop-notes/`; bảng ma trận RBAC theo phòng ban/Brand/Store sẵn sàng trình xác nhận SRS. | `To Do` |
| **`S01-T10`** | `WBS-1.2.1` | `ACT-008` / `EP010 R77–81` | `[WBS-1.2.1] Tổ chức Discovery Workshop phân tích và chốt bộ danh mục Expense Type, Account Code và quy tắc phân bổ theo COA` | `BA` — **Hoàng Thị Hằng** (`STK-U04`) *(đầu mối ABCD: **Nguyễn Thị Xuân Hồng** `A13`, **Nguyễn Thị Nghĩa** `A06`; QA `U10/U11` dự rà soát)* | **`2.58 MD`** *(ACT-008: O=1.5, M=2.5, P=4)* | Chốt bộ danh mục chi phí/tài khoản khớp Masterfile COA ABCD và ghi nhận rõ quy tắc mapping đầu vào cho SRS GĐ 1 & GĐ 2. | `To Do` |
| **`S01-T11`** | `WBS-1.2.2` | `ACT-011` / `EP010 R77–79` | `[WBS-1.2.2] Tổ chức Discovery Workshop phân tích và chốt phân cấp Cost Center–Department (Store–Brand) và danh mục Address giao nhận` | `BA` — **Hoàng Thị Hằng** (`STK-U04`) *(đầu mối ABCD: `A06, A08, A12, A13`; FE/UI **Nguyễn Hồng Phong** `U06` dự khảo sát UI chuẩn ABCD)* | **`2.58 MD`** *(ACT-011: O=1.5, M=2.5, P=4)* | Chốt cấu trúc cha–con `Department–Cost Center` / `Brand–Store`, bộ mẫu Address giao nhận & định hướng UI/UX nền làm đầu vào SRS Sprint 02. | `To Do` |
| **`S01-T12`** | `WBS-1.1.1` | `ACT-007` **`(CRITICAL)`** / `EP015 R106` | `[WBS-1.1.1] Soạn thảo bộ checklist kiểm thử khởi chạy (smoke test) xác nhận các phân hệ chuẩn EP2P hoạt động không lỗi` | `QA` — **Từ Ngọc Diệp** (`STK-U10`) & **Phan Thị Thu Uyên** (`STK-U11`) | **`1.08 MD`** *(Quỹ ACT-007: O=0.5, M=1, P=2 — chạy thực thi ngay khi `ACT-006` hoàn tất)* | Bộ Smoke Test Checklist phủ toàn bộ phân hệ chuẩn EP2P theo SOW được PM/BA rà soát, sẵn sàng thực thi ngay sau cài đặt `WBS-1.1.1`. | `To Do` |

### 3.2. Nhóm Mở Rộng Có Điều Kiện (`Stretch Goals` — `3` Tasks = `8.50 MD`)

> *Chỉ kích hoạt trong Sprint 01 nếu `S01-T04`/`S01-T09` hoàn tất sớm (ví dụ: tại Kickoff chốt nâng tạm DevOps lên `1.0 FTE` hoặc Sprint 01 kéo dài 3–4 tuần); nếu giữ nguyên `0.5 FTE DevOps` và khung 2 tuần, 3 task này tự động chuyển lên đầu **Sprint 02**.*

| Task ID | WBS-ID | Ref (`ACT-ID`) | Tên Sprint Task (`[WBS-X.Y.Z] <Động từ> ...`) | Role / Owner | Estimate *(kế thừa `estimation-sheet.xlsx`)* | Điều kiện kích hoạt | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :-: |
| `S01-S01` | `WBS-INT.1.1` | `ACT-002` **`(CRITICAL)`** | `[WBS-INT.1.1] Cấu hình phân quyền truy cập, kết nối CSDL và chứng chỉ SSL nội bộ cho môi trường DEV / SIT / UAT` | `SA/DevOps` — **Hứa Thành Hưng** (`STK-U05`) | **`2.67 MD`** *(O=1.5, M=2.5, P=4.5)* | Sau khi hoàn tất `S01-T04` (`ACT-001FS`) và còn công suất DevOps. | `Stretch` |
| `S01-S02` | `WBS-1.1.1` | `ACT-006` **`(CRITICAL)`** | `[WBS-1.1.1] Cài đặt, kích hoạt bản quyền và cấu hình nền tảng gói phần mềm chuẩn EP2P trên môi trường DEV/SIT` | `SA/DevOps` — **Hứa Thành Hưng** (`STK-U05`) | **`2.67 MD`** *(O=1.5, M=2.5, P=4.5)* | Sau khi hoàn tất `S01-S01` (`ACT-002FS`) và có bản quyền chuẩn EP2P. | `Stretch` |
| `S01-S03` | `WBS-1.4.1` | `ACT-024` **`(CRITICAL)`** | `[WBS-1.4.1] Khảo sát và chốt ranh giới cấu hình Quản lý nghiệp vụ vs Quản lý quy trình và sơ đồ duyệt đa cấp` | `BA` — **Hoàng Thị Hằng** (`STK-U04`) *(phối hợp `A04, A02, A03`)* | **`3.17 MD`** *(O=2, M=3, P=5)* | Sau khi hoàn tất `S01-T09` (`ACT-021FS`) và còn công suất BA. | `Stretch` |

---

## 4. Sprint Blockers, Dependencies & Đồng Bộ Rủi Ro (`risk-register.md`)

| Mã | Loại | Task bị ảnh hưởng | Mô tả điểm chặn / Phụ thuộc (`[External]` / Kiêm nhiệm) | Hành động gỡ chặn trong Sprint 01 | Đầu mối xử lý | Tham chiếu Risk / Kickoff |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| `B-01` | `[External - Khách hàng]` & Resource | `S01-T04`, `S01-S01`, `S01-S02` | Chậm bàn giao hạ tầng server/mạng DEV-SIT-UAT từ IT ABCD hoặc `Hứa Thành Hưng` (`STK-U05`) quá tải kiêm nhiệm SA/DevOps (`0.5 FTE`) sẽ đẩy lùi toàn bộ Đường găng (`22.5` ngày LV đầu). | Gửi phiếu yêu cầu hạ tầng trước ngày bắt đầu; chốt tỷ lệ `DevOps` (ưu tiên tạm nâng `1.0 FTE` tháng 1/2027) ngay tại Kickoff (`S01-T01`). | `STK-U02`, `STK-U03`, `STK-A04` | `R-03`, `KO-04` |
| `B-02` | Resource (`1 BA` & `TBU`) | `S01-T09`, `S01-T10`, `S01-T11` | `Hoàng Thị Hằng` (`STK-U04`) gánh toàn bộ `8.74 MD` Workshop GĐ 1 (Nút thắt #1 của dự án) trong khi BA phía ABCD vẫn là `TBU` → nguy cơ trễ biên bản & kéo dài chốt SRS sang Sprint 02. | Chốt dứt điểm vị trí `TBU` (`KO-03`) tại Kickoff; phát trước bộ câu hỏi chuẩn bị cho các TP Nghiệp vụ ABCD tối thiểu 2 ngày trước Workshop. | `STK-A02`, `STK-A03`, `STK-A05`, `STK-U04` | `R-04`, `KO-03` |
| `B-03` | `[External - Khách hàng]` | `S01-T06`, `S01-T07`, `S01-T08` | 3 `[Tech Spike]` phụ thuộc IT & HR ABCD cung cấp tài liệu API Oracle ERP/OF, chính sách lưu trữ/SMTP và giao thức HR/Org Chart/AD (hiện thiếu đầu mối Trưởng phòng HR trong Bảng 1). | Gửi checklist yêu cầu kỹ thuật ở `S01-T03`; chốt đầu mối HR (`KO-06`) tại Kickoff; nếu chưa mở được mạng sandbox, dựng đặc tả giả lập (mock spec) trước. | `STK-A04`, `STK-U05`, `STK-U07`, `STK-U08` | `R-05`, `R-08`, `R-11`, `KO-06` |
| `B-04` | Resource Kiêm Nhiệm | `S01-T05` *(và Sprint 02+)* | `Nguyễn Hồng Phong` (`STK-U06`) kiêm `FE Lead/UI-UX` cùng 1 FE (`STK-U09`) = 2 người so với giả định `1 UI/UX + 2 FE` trong `master-schedule.md`. | Chốt tách công suất UI/UX vs FE (`KO-05`) tại Kickoff; Sprint 01 chỉ giao scaffold & khảo sát UI chuẩn, chưa đưa code màn hình nghiệp vụ vào. | `STK-U02`, `STK-U03`, `STK-U06` | `KO-05` |

---

## 5. Đầu Ra Chuyển Tiếp Sang Sprint 02 (Rolling-Wave Handoff)

Khi kết thúc Sprint 01, các đầu ra sau sẽ mở khóa trực tiếp cho **Sprint 02**:
1. **Hạ tầng & Nền tảng:** Hoàn tất `ACT-001` → nối ngay `ACT-002`, `ACT-006` & chạy thực thi Smoke Test `ACT-007` mở khóa toàn đội phát triển trên gói EP2P chuẩn.
2. **Đầu vào SRS (`/srs-drafting`):** Biên bản Discovery Workshop của `WBS-1.3.2` (RBAC), `WBS-1.2.1` (COA/Expense/Account), `WBS-1.2.2` (Store–Brand/Address) sẵn sàng soạn SRS chính thức, tiếp nối khảo sát `WBS-1.4.1` (Process Management) và `WBS-2.1` (Budget Management).
3. **Mở đường kỹ thuật:** Kết quả 3 `[Tech Spike]` (`ACT-018`, `ACT-052`, `ACT-133`) giúp chốt thiết kế hệ thống trình TP CNTT ABCD (`STK-A04` — cổng `G-05`) ngay trong Sprint 02.

---

> **Tài liệu đồng bộ liên quan:** `02-planning/master-schedule.md`, `02-planning/wbs-dictionary.md`, `02-planning/estimation-sheet.xlsx`, `01-initiation/stakeholder-register.md` và `02-planning/risk-register.md`.
