# Master Schedule Baseline v1.0 — ProjectEP2P (Chế Độ B — Đã Chốt 2 QA)

> [!IMPORTANT]
> - **Nguồn dữ liệu ước lượng được PM xác nhận:** `02-planning/estimation-draft-ai.xlsx` (`164 / 164` Activity đã điền đủ `O, M, P` — `0` dòng thiếu `[TBD]`; lưu ý đây là bộ số tham chiếu AI được PM xác nhận làm cơ sở lập lịch).
> - **Mốc Go-Live theo SOW:** `Không có` (theo xác nhận của PM và kiểm tra `01-initiation/sow-summary.md` & `_inbox/EP2P_SOW.xlsx`).
> - **Tham số lập lịch PM xác nhận:** Ngày bắt đầu `2027-01-01` *(ngày làm việc đầu tiên: `2027-01-04` do `01/01/2027` là Tết Dương lịch)* | Nhân sự: `1 BA`, `1 UI/UX`, `2 BE`, `2 FE`, **`2 QA`** *(đã cập nhật +1 QA)*, `0.5 DevOps`, `1 PM` (`9.5 FTE`) | Hệ số tập trung: `80%` | Buffer dự phòng: `30%` | Trừ cuối tuần (T7–CN) & ngày nghỉ lễ theo quy định Việt Nam (Điều 112 BLLĐ 2019).
> - **Phương pháp tính toán:** Tách bạch rõ **Effort (Man-days)** vs **Duration (ngày làm việc & ngày lịch)** trên **2 mô hình kiểm chứng song song**: (1) **Pure CPM** (chỉ ràng buộc phụ thuộc `FS/SS/FF`, tính chính xác `ES, EF, LS, LF, Total Float` & **Critical Path**); (2) **Resource-Leveled Schedule** (phân bổ đúng định biên thực tế `1 BA / 2 QA / 2 BE / 2 FE / 0.5 DevOps` để PM thấy rõ nút thắt nhân sự).

---

## Phần 1: Summary Target (Tóm Tắt Điều Hành & Mốc Tiến Độ Dự Kiến)

### 1.1. Tổng Hợp Mốc Go-Live & Kết Thúc Dự Án

| Kịch bản / Mô hình lập lịch | Tổng Effort PERT (MD) | Go-Live (Gate 4 `ACT-162`) — Chưa Buffer | Go-Live (+30% Buffer) | Kết thúc Dự án (`ACT-164` Hypercare) — Chưa Buffer | Kết thúc Dự án (+30% Buffer) | Ý nghĩa quản trị |
| :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| **1. Pure CPM** *(Chỉ ràng buộc phụ thuộc `FS/SS/FF`, không giới hạn song song)* | `634.83` | `165.83` ngày LV → **`2027-09-06`** | `215.58` ngày LV → **`2027-11-15`** | `179.38` ngày LV → **`2027-09-24`** | `233.19` ngày LV → **`2027-12-09`** | Giới hạn ngắn nhất theo logic phụ thuộc |
| **2. Resource-Leveled Baseline *(Khuyến nghị dùng cam kết — Đã cập nhật 2 QA)*** *(Đúng định biên `1 BA, 2 QA, 2 BE, 2 FE, 0.5 DevOps` @ `80%`)* | `634.83` | `210.73` ngày LV → **`2027-11-08`** | `273.95` ngày LV → **`2028-02-11`** | `224.27` ngày LV → **`2027-11-26`** | `291.55` ngày LV → **`2028-03-08`** | Rút ngắn `-10.1` ngày LV so với cấu hình 1 QA cũ |

> [!WARNING]
> **Phát hiện nút thắt sau khi bổ sung `+1 QA` (tổng `9.5 FTE`):**
> 1. **QA đã được giải tỏa hoàn toàn (`158.33` → `79.17` ngày LV), nút thắt chuyển sang `1 BA` & `2 BE`:** Tổng Effort của `1 BA` (`113.83 MD` → `142.29` ngày LV) và `2 BE` (`221.08 MD` → `138.18` ngày LV) trở thành 2 nút thắt chính kế tiếp, khiến lịch Resource-Leveled vẫn dài hơn Pure CPM **`+44.90` ngày LV (~2 tháng)** và mốc `+30% Buffer` vẫn sang **Q1/2028**.
> 2. **Nút thắt khởi động `0.5 DevOps`:** 3 Activity đầu tiên trên Đường găng (`ACT-001` → `ACT-002` → `ACT-006`) tiêu tốn **`22.5` ngày làm việc (~4,5 tuần)** chỉ để dựng DEV/SIT và cài nền tảng chuẩn EP2P trước khi mở khóa toàn đội dự án.
> 3. **Rủi ro lớn nhất về độ lệch chuẩn (`SD`):** Nhánh UAT & Hypercare (`ACT-157`, `ACT-164`, `ACT-158`, `ACT-159`) chiếm trọn Top 4 bất định cao nhất (`SD = 1.33–2.50` MD) do thời lượng UAT/Hypercare theo hợp đồng vẫn đang `[TBD]` (Open Question #6).

### 1.2. Tổng Effort & Năng Lực Từng Vai Trò (Hệ Số Tập Trung `80%`)

| Vai trò | Định biên (FTE) | Công suất hiệu dụng (MD/ngày LV) | Số Activity | Tổng PERT Expected (MD) | Số ngày LV tối thiểu (Chưa Buffer) | Số ngày LV (+30% Buffer) | Đánh giá tải |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| **`BA`** | `1.0` | `0.80` | 33 | `113.83` | **`142.29`** | `184.98` | **Nút thắt #1 (Căng tải)** |
| **`BE`** | `2.0` | `1.60` | 51 | `221.08` | **`138.18`** | `179.63` | **Nút thắt #2 (Sát tải, 2 luồng)** |
| **`QA`** | **`2.0`** | **`1.60`** | 40 | `126.67` | **`79.17`** | `102.92` | **Đã giải tỏa** *(giảm từ `158.33d`)* |
| **`FE`** | `2.0` | `1.60` | 24 | `97.17` | `60.73` | `78.95` | Dư tải (có thể hỗ trợ UI/test) |
| **`DevOps`** | `0.5` | `0.40` | 7 | `23.42` | `58.54` | `76.10` | **Nút thắt khởi đầu (22.5 ngày đầu)** |
| **`PM`** | `1.0` | `0.80` | 4 | `38.00` | `47.50` | `61.75` | Tập trung mạnh ở UAT/Hypercare |
| **`UI/UX`** | `1.0` | `0.80` | 5 | `14.67` | `18.33` | `23.83` | Nhẹ tải |
| **TỔNG** | **9.5** | **7.60** | **164** | **`634.83`** | — | — | Effort SD toàn dự án: `8.99 MD` |

### 1.3. Các Mốc Milestone Chính Theo Giai Đoạn (Chưa Buffer — Đối Chiếu Pure CPM vs Resource-Leveled 2 QA)

| Mã Mốc | Giai đoạn / Cột mốc chính | Tổng Effort (MD) | Pure CPM (Bắt đầu → Kết thúc) | Resource-Leveled 2 QA (Bắt đầu → Kết thúc) | Ghi chú cổng kiểm soát |
| :--- | :--- | :-: | :--- | :--- | :--- |
| `M0` | GĐ 0: Khởi tạo, Hạ tầng DEV/SIT/UAT & CI/CD | `18.83` | `2027-01-04` → `2027-02-12` | `2027-01-04` → `2027-03-04` | Mở khóa cài đặt EP2P chuẩn |
| `M1` | GĐ 1: Nền tảng Chuẩn, Master Data & Quản trị (`WBS-1`) | `52.50` | `2027-01-25` → `2027-03-08` | `2027-01-25` → `2027-04-01` | Chốt COA, RBAC & Process Mgmt |
| `M2` | GĐ 2: Quản lý Ngân sách & Proposal (`WBS-2`) | `82.42` | `2027-02-17` → `2027-04-06` | `2027-02-26` → `2027-08-25` | Chốt Budget Planning & Proposal |
| `M3` | GĐ 3: Vendor, Procurement, Contract & Inventory (`WBS-3`) | `201.92` | `2027-02-17` → `2027-05-21` | `2027-03-30` → `2027-09-09` | Khởi chạy song song Oracle (`WBS-4.2.1`) |
| `M4` | GĐ 4: Payment, Tích hợp, Migration & Báo cáo (`WBS-4`) | `209.92` | `2027-02-11` → `2027-07-14` | `2027-02-11` → `2027-09-17` | Hoàn tất SIT & Migration UAT |
| `M5` | Gate 3 — Hoàn tất UAT & Ký UAT Sign-off (`ACT-156`–`159`) | `40.00` | `2027-07-14` → `2027-08-25` | `2027-09-17` → `2027-10-29` | Đạt Gate 3 (0 lỗi Critical/High) |
| **`M6`** | **Gate 4 — Go-Live (`ACT-162` Cutover & GO/NO-GO)** | `13.25` | **`2027-09-06`** *(+30%: `2027-11-15`)* | **`2027-11-08`** *(+30%: `2028-02-11`)* | Đạt Gate 4 + Backup/Restore DR |
| **`M7`** | **Nghiệm thu & Kết thúc Hypercare (`ACT-164`)** | `16.00` | **`2027-09-24`** *(+30%: `2027-12-09`)* | **`2027-11-26`** *(+30%: `2028-03-08`)* | Bàn giao vận hành & Đóng dự án |

---

## Phần 2: Detail (Critical Path, Lịch Nghỉ Lễ VN, Phương Án Nén Tiến Độ & Rủi Ro Bổ Sung)

### 2.1. Chuỗi Đường Găng — Critical Path (`29` Activities có `Total Float = 0.00`, PERT SD Đường Găng = `5.63` MD)

| STT | ACT-ID | WBS-ID | Vai trò | Activity | PERT (MD) | Dur (Ngày LV) | ES | EF | LS | LF | TF | Ngày BĐ (CPM) | Ngày KT (CPM) |
| :-: | :--- | :--- | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | `ACT-001` | `WBS-INT.1.1` | `DevOps` | Khảo sát cấu hình khuyến nghị và thiết lập hạ tầng môi trường DEV / SIT / UAT | 3.67 | 9.17 | 0 | 9.17 | 0 | 9.17 | **0** | 2027-01-04 | 2027-01-15 |
| 2 | `ACT-002` | `WBS-INT.1.1` | `DevOps` | Cấu hình phân quyền truy cập, kết nối CSDL và chứng chỉ SSL nội bộ cho DEV / SIT / UAT | 2.67 | 6.67 | 9.17 | 15.83 | 9.17 | 15.83 | **0** | 2027-01-15 | 2027-01-25 |
| 3 | `ACT-006` | `WBS-1.1.1` | `DevOps` | Cài đặt, kích hoạt bản quyền và cấu hình nền tảng gói phần mềm chuẩn EP2P trên DEV/SIT | 2.67 | 6.67 | 15.83 | 22.5 | 15.83 | 22.5 | **0** | 2027-01-25 | 2027-02-03 |
| 4 | `ACT-007` | `WBS-1.1.1` | `QA` | Thực hiện kiểm tra khởi chạy cơ bản (smoke test) xác nhận các phân hệ chuẩn EP2P hoạt động không lỗi | 1.08 | 1.35 | 22.5 | 23.85 | 22.5 | 23.85 | **0** | 2027-02-03 | 2027-02-11 |
| 5 | `ACT-021` | `WBS-1.3.2` | `BA` | Thu thập và chốt ma trận phân quyền RBAC (User, Group, Role, Permissions) theo phòng ban/Brand/Store | 3.58 | 4.48 | 23.85 | 28.33 | 23.85 | 28.33 | **0** | 2027-02-11 | 2027-02-18 |
| 6 | `ACT-024` | `WBS-1.4.1` | `BA` | Khảo sát và chốt ranh giới cấu hình Quản lý nghiệp vụ vs Quản lý quy trình và sơ đồ duyệt đa cấp | 3.17 | 3.96 | 28.33 | 32.29 | 28.33 | 32.29 | **0** | 2027-02-18 | 2027-02-24 |
| 7 | `ACT-025` | `WBS-1.4.1` | `BE` | Cấu hình phân hệ Process Management và thiết lập các luồng phê duyệt đa cấp | 3.67 | 4.58 | 32.29 | 36.88 | 32.29 | 36.88 | **0** | 2027-02-24 | 2027-03-02 |
| 8 | `ACT-034` | `WBS-2.1.2` | `BA` | Đặc tả SRS Budget Planning, danh sách cột thông tin hiển thị thêm và luồng xét duyệt ACFC | 3.67 | 4.58 | 32.29 | 36.88 | 32.29 | 36.88 | **0** | 2027-02-24 | 2027-03-02 |
| 9 | `ACT-036` | `WBS-2.1.2` | `BE` | Phát triển phân bổ kế hoạch đầu năm, đính kèm PnL 25MB, xét duyệt và chốt đặc tả API (BE–FE) | 5.25 | 6.56 | 36.88 | 43.44 | 36.88 | 43.44 | **0** | 2027-03-02 | 2027-03-11 |
| 10 | `ACT-049` | `WBS-2.2.1` | `BE` | Thiết kế CSDL, phát triển nghiệp vụ Proposal gắn ngân sách/duyệt và chốt đặc tả API (BE–FE) | 6.25 | 7.81 | 43.44 | 51.25 | 43.44 | 51.25 | **0** | 2027-03-11 | 2027-03-23 |
| 11 | `ACT-082` | `WBS-3.2.4` | `BE` | Phát triển lõi 2 luồng PR (cần PO/HĐ & nhỏ lẻ), import hàng loạt, phân bổ Brand/Store và chốt đặc tả API (BE–FE) | 5.67 | 7.08 | 51.25 | 58.33 | 51.25 | 58.33 | **0** | 2027-03-23 | 2027-04-01 |
| 12 | `ACT-083` | `WBS-3.2.4` | `BE` | Phát triển đóng PR hoàn ngân sách, lọc & liên kết PR pending tạo PO, quy tắc 1 PR–PO và tính TAT | 5.75 | 7.19 | 58.33 | 65.52 | 58.33 | 65.52 | **0** | 2027-04-01 | 2027-04-12 |
| 13 | `ACT-087` | `WBS-3.2.5` | `BE` | Phát triển nghiệp vụ PO, thông báo tự động Legal, đóng PO hoàn ngân sách về PR và chốt đặc tả API (BE–FE) | 4.17 | 5.21 | 65.52 | 70.73 | 65.52 | 70.73 | **0** | 2027-04-12 | 2027-04-20 |
| 14 | `ACT-091` | `WBS-3.2.6` | `BE` | Phát triển luồng GRN đối chiếu PO tách Goods và Service (trả tiền vs trả hàng) và chốt đặc tả API (BE–FE) | 4.67 | 5.83 | 70.73 | 76.56 | 70.73 | 76.56 | **0** | 2027-04-20 | 2027-04-28 |
| 15 | `ACT-092` | `WBS-3.2.6` | `BE` | Phát triển xử lý vượt PO >5%/50tr (extra PR/PO, 1 GR nhiều PO) và import xuất hàng hoàn ngân sách | 5.75 | 7.19 | 76.56 | 83.75 | 76.56 | 83.75 | **0** | 2027-04-28 | 2027-05-11 |
| 16 | `ACT-117` | `WBS-4.1.2` | `BE` | [Tech Spike] Đánh giá kiến trúc nhúng thao tác tạo/gắn Goods Receipt và xem PO ngay trên màn hình Payment | 2.08 | 2.6 | 83.75 | 86.35 | 83.75 | 86.35 | **0** | 2027-05-11 | 2027-05-14 |
| 17 | `ACT-118` | `WBS-4.1.2` | `BE` | Phát triển luồng Finance check Deposit, định tuyến PIC, API nhúng GR/xem PO, xuất Excel và chốt đặc tả API (BE–FE) | 6.25 | 7.81 | 86.35 | 94.17 | 86.35 | 94.17 | **0** | 2027-05-14 | 2027-05-26 |
| 18 | `ACT-126` | `WBS-4.1.4` | `BE` | Phát triển quản lý tạm ứng/đặt cọc, hoàn ứng đối trừ số dư và chốt đặc tả API (BE–FE) | 4.17 | 5.21 | 94.17 | 99.38 | 94.17 | 99.38 | **0** | 2027-05-26 | 2027-06-02 |
| 19 | `ACT-131` | `WBS-4.1.5` | `BE` | Phát triển luồng đẩy lệnh thanh toán sang OF và xử lý trạng thái trừ/hoàn ngân sách tự động | 6.75 | 8.44 | 99.38 | 107.81 | 99.38 | 107.81 | **0** | 2027-06-02 | 2027-06-14 |
| 20 | `ACT-153` | `WBS-4.4.2` | `BE` | Phát triển truy vấn, logic dự báo Report Analyst, xuất tệp cho 5 báo cáo và chốt đặc tả API (BE–FE) | 7.33 | 9.17 | 107.81 | 116.98 | 107.81 | 116.98 | **0** | 2027-06-14 | 2027-06-25 |
| 21 | `ACT-154` | `WBS-4.4.2` | `FE` | Phát triển giao diện xem, lọc và xuất tệp cho 5 báo cáo PR, PO, GR, Analyst và Vendor | 5.58 | 6.98 | 116.98 | 123.96 | 116.98 | 123.96 | **0** | 2027-06-25 | 2027-07-06 |
| 22 | `ACT-155` | `WBS-4.4.2` | `QA` | Đối chiếu số liệu 5 báo cáo mua sắm/NCC với giao dịch gốc, kiểm thử phân quyền và xuất tệp | 4.17 | 5.21 | 123.96 | 129.17 | 123.96 | 129.17 | **0** | 2027-07-06 | 2027-07-14 |
| 23 | `ACT-156` | `WBS-5.1.1` | `QA` | Xây dựng bộ kịch bản kiểm thử UAT bao phủ 100% 38 Work Package nghiệp vụ/tích hợp và chuẩn bị dữ liệu UAT | 6.67 | 8.33 | 129.17 | 137.5 | 129.17 | 137.5 | **0** | 2027-07-14 | 2027-07-26 |
| 24 | `ACT-157` | `WBS-5.1.1` | `PM` | Tổ chức điều phối UAT, hỗ trợ người dùng chạy kịch bản, quản lý defect và thu thập UAT Sign-off | 15.83 | 19.79 | 137.5 | 157.29 | 137.5 | 157.29 | **0** | 2027-07-26 | 2027-08-23 |
| 25 | `ACT-158` | `WBS-5.1.1` | `BE` | Khắc phục lỗi phát sinh trong UAT (Defect Fixing), triển khai bản vá và hỗ trợ kiểm thử hồi quy | 10.17 | 12.71 | 137.5 | 150.21 | 137.5 | 150.21 | **0** | 2027-07-26 | 2027-08-12 |
| 26 | `ACT-159` | `WBS-5.1.1` | `QA` | Thực hiện kiểm thử lại (Retest / Regression) và tổng hợp báo cáo kết quả nghiệm thu UAT | 7.33 | 9.17 | 150.21 | 159.38 | 150.21 | 159.38 | **0** | 2027-08-12 | 2027-08-25 |
| 27 | `ACT-162` | `WBS-INT.2.2` | `PM` | Soạn thảo Go-Live Cutover Runbook, Rollback Plan và tổ chức rà soát cổng GO/NO-GO (Gate 4) | 5.17 | 6.46 | 159.38 | 165.83 | 159.38 | 165.83 | **0** | 2027-08-25 | 2027-09-06 |
| 28 | `ACT-163` | `WBS-5.2.1` | `BA` | Biên soạn tài liệu hướng dẫn sử dụng theo vai trò và tổ chức đào tạo người dùng cuối (End-User Training) | 5.17 | 6.46 | 159.38 | 165.83 | 159.38 | 165.83 | **0** | 2027-08-25 | 2027-09-06 |
| 29 | `ACT-164` | `WBS-5.2.1` | `PM` | Vận hành hỗ trợ sau Go-Live (Hypercare): tiếp nhận sự cố, sửa lỗi, tinh chỉnh trong phạm vi và bàn giao đóng gói | 10.83 | 13.54 | 165.83 | 179.38 | 165.83 | 179.38 | **0** | 2027-09-06 | 2027-09-24 |

*(Ghi chú: Toàn bộ bảng tính đầy đủ 164 Activity kèm `ES, EF, LS, LF, Total Float`, `Critical?`, `RL Start/Finish Date` sẽ được xuất trọn vẹn trong Sheet `Master_Schedule_CPM` của `02-planning/master-schedule.xlsx`.)*

### 2.2. Lịch Ngày Nghỉ Lễ Quy Định Việt Nam Đã Loại Trừ (Điều 112 BLLĐ 2019)

- **Năm 2027 (`11` ngày làm việc nghỉ lễ):**
  - Tết Dương lịch: `2027-01-01` (Thứ 6).
  - Tết Nguyên đán Đinh Mùi 2027 *(Mùng 1 = T7 `2027-02-06`)*: `2027-02-04`, `2027-02-05`, `2027-02-08`, `2027-02-09`, `2027-02-10` (5 ngày làm việc).
  - Giỗ Tổ Hùng Vương (10/3 ÂL): `2027-04-16` (Thứ 6).
  - 30/4 & 1/5: `2027-04-30` (Thứ 6) và `2027-05-03` (Thứ 2 nghỉ bù 1/5).
  - Quốc khánh 2/9: `2027-09-02` (Thứ 5) và `2027-09-03` (Thứ 6).
- **Năm 2028 *(áp dụng cho lịch Resource-Leveled +30% Buffer)*:**
  - Tết Dương lịch: `2028-01-03` (Thứ 2 nghỉ bù 1/1).
  - Tết Nguyên đán Mậu Thân 2028 *(Mùng 1 = T4 `2028-01-26`)*: `2028-01-25`, `2028-01-26`, `2028-01-27`, `2028-01-28`, `2028-01-31` (5 ngày làm việc).

### 2.3. Đề Xuất 3 Phương Án Tối Ưu / Nén Tiến Độ (Tham Khảo Để Đưa Go-Live Về Trong Năm 2027)

Dù SOW không áp mốc Go-Live cứng, sau khi bổ sung `+1 QA` (`9.5 FTE`), lịch **Resource-Leveled +30% Buffer** vẫn kéo dài sang `2028-03-08` (vướng kỳ nghỉ Tết 2028). Dưới đây là 3 phương án nén tiến độ tiếp theo nếu PM muốn rút ngắn hơn nữa:

| Phương án | Biện pháp cụ thể | Go-Live (Chưa Buffer) | Kết thúc Dự án (Chưa Buffer / +30% Buffer) | Mức tiết kiệm thêm so với Baseline 2 QA | Đánh đổi chi phí / rủi ro |
| :--- | :--- | :-: | :-: | :-: | :--- |
| **PA 1: Crashing Nhẹ *(Khuyến nghị nếu cần thêm tốc độ)*** | Bổ sung thêm **`+1 BA`** *(2 BA, 2 QA, 2 BE, 2 FE, 0.5 DevOps)* để tháo nút thắt `142.3d BA` | `2027-10-19` (`196.88` ngày LV) | `2027-11-08` / `2028-02-11` | Rút ngắn thêm **`~13.9` ngày LV** (~3 tuần) | Tăng chi phí 1 BA; giải tỏa nút thắt SRS/Workshop GĐ 2–4 |
| **PA 2: Crashing Toàn Diện** | Bổ sung **`+1 BA, +1 BE, +0.5 DevOps`** *(2 BA, 3 BE, 2 FE, 2 QA, 1.0 DevOps — tháo ngay 11,25 ngày đầu trên Đường găng)* | **`2027-08-23`** (`157.29` ngày LV) | **`2027-09-13`** / **`2027-11-24`** | Rút ngắn thêm **`~53.4` ngày LV** (xong gọn trong 2027 kể cả +30% Buffer!) | Tăng chi phí nhân sự cao nhất; cần PM quản trị phối hợp 3 BE sát |
| **PA 3: Fast Tracking + Chia 2 Pha Bàn Giao** | Giữ nguyên **`9.5 FTE`**, dùng `Data Interface Spec` + `SS + Lag` chạy song song BE–FE và tách **Pha 1** (Nền tảng + Budget + Proposal + Vendor + Procurement + Contract + Inventory → Go-Live trước) & **Pha 2** (Payment + OF + Migration + Report) | Pha 1 dự kiến Q3/2027 *(tùy chốt phạm vi Pha)* | Giữ nguyên định biên `9.5 FTE` | Đưa giá trị nghiệp vụ vào vận hành sớm 2–3 tháng | Tăng công sức chạy 2 đợt UAT/Cutover và rủi ro rework khi `SS + Lag` |

### 2.4. Danh Sách Rủi Ro Đã Bổ Sung (Append, Giữ Nguyên `R-01`) Vào `02-planning/risk-register.md`

Các rủi ro tổng hợp từ **`62` điểm `[External - Khách hàng]`**, **`10` mục `[Tech Spike]`**, nhóm **High-SD (`SD >= 1.0` MD)** và **nút thắt tài nguyên**:

| Risk ID | WBS-ID | Nhóm rủi ro | Mô tả rủi ro (Nguyên nhân → Hệ quả) | Mức độ (P x I) | Phương án phòng ngừa / Ứng phó | Owner | Nguồn / Ngày ghi nhận | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `R-02` | `WBS-5.1.1, WBS-5.2.1` | `Schedule` | Thời lượng UAT, cam kết Business Tester và thời lượng/SLA Hypercare chưa chốt trong SOW (Open Question #6; `ACT-157`/`164` có `SD = 2.50 MD` cao nhất dự án) → có thể kéo dài UAT/Hypercare 3–6 tuần. | `[TBD — Đề xuất: High]` | Chốt lịch UAT, danh sách Business Tester & SLA Hypercare với ACFC trước kết thúc GĐ 2; giữ đủ 30% Buffer. | `[TBD — PM]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |
| `R-03` | `WBS-INT.1.1, WBS-1.1.1` | `Schedule & Resource` | `DevOps` định biên `0.5 FTE` nằm trực tiếp trên 22.5 ngày làm việc đầu tiên của Đường găng (`ACT-001`→`002`→`006`) cộng phụ thuộc `[External - Khách hàng]` cấp server/firewall/license → trễ 1 tuần đầu đẩy lùi toàn bộ lịch Go-Live. | `[TBD — Đề xuất: High]` | Gửi yêu cầu hạ tầng/port/license cho IT ACFC ngay trước `2027-01-04`; cân nhắc tạm tăng DevOps lên `1.0 FTE` trong tháng 1/2027. | `[TBD — DevOps / PM]` | `2026-12-10 (Master Schedule CPM)` | `Open` |
| `R-04` | `WBS-1`–`WBS-5` | `Resource` | Sau khi bổ sung lên `2 QA`, nút thắt chuyển sang `1 BA` (`142.3` ngày LV tải) và `2 BE` (`138.2` ngày LV tải), gây chênh lệch `+44.9` ngày LV giữa Pure CPM và Resource-Leveled → kéo lịch +30% Buffer tràn sang `Q1/2028` (vướng Tết 2028). | `[TBD — Đề xuất: High]` | Quản trị sát tiến độ chốt SRS của BA (tránh dồn Workshop), xem xét PA 1 bổ sung `+1 BA` ở cao điểm GĐ 2–3 nếu cần rút ngắn thêm. | `[TBD — PM]` | `2026-12-10 (Master Schedule RL 2 QA)` | `Open` |
| `R-05` | `WBS-4.2.1, WBS-3.1.2, WBS-4.1.5` | `Technical & Integration` | `[Tech Spike]` & `[External - Khách hàng]` Tích hợp 2 chiều Oracle ERP / Oracle Financials (`ACT-052`, `053`, `060`, `130`, `131`, `SD = 1.08 MD`): phụ thuộc API spec, firewall, sandbox Oracle và mapping COA/thuế → tắc nghẽn cả luồng duyệt NCC (GĐ 3) lẫn thanh toán/trừ ngân sách (GĐ 4). | `[TBD — Đề xuất: High]` | Khởi chạy `ACT-052` (Tech Spike Oracle) ngay từ GĐ 1; chốt hợp đồng giao tiếp và mock server để không chặn phát triển nghiệp vụ. | `[TBD — BE Lead / IT ACFC]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |
| `R-06` | `WBS-3.2.3, WBS-3.2.4, WBS-3.2.6` | `Scope` | `[External - Khách hàng]` Open Questions #1, #2, #3 chưa chốt trong Workshop (ngân sách Brand vs Store, đặt VPP đa cửa hàng, 1 PR–nhiều PO, vượt PO >5%/50tr; `ACT-080`–`094` nằm trên Đường găng) → nguy cơ rework sâu schema DB và UI. | `[TBD — Đề xuất: High]` | Tổ chức Workshop chốt dứt điểm 3 điểm mở trước khi bắt đầu phát triển GĐ 3; ghi nhận mọi thay đổi sau chốt vào Change Request. | `[TBD — BA / Business Owner]` | `2026-12-10 (wbs-dictionary.md)` | `Open` |
| `R-07` | `WBS-4.1.1, WBS-4.1.2` | `Technical & Scope` | `[Tech Spike]` & `[External - Khách hàng]` Đọc Hóa đơn điện tử XML đa NCC (`ACT-111`, `113`, `SD = 1.08 MD`, Open Question #4) và nhúng thao tác tạo GR/xem PO trên màn hình Payment (`ACT-117`, `118` trên Đường găng) → rủi ro sai lệch thuế/trạng thái chéo module. | `[TBD — Đề xuất: High]` | Thu thập bộ file XML mẫu từ nhiều NCC hóa đơn (VNPT/Viettel/MISA/BKAV) và hoàn tất 2 Tech Spike (`ACT-111`, `117`) trước GĐ 4. | `[TBD — BE Lead / BA]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |
| `R-08` | `WBS-4.2.2, WBS-4.2.3` | `Technical & Integration` | `[Tech Spike]` & `[External - Khách hàng]` Tích hợp 4 hệ thống ngoài (`HR`, `Org Chart`, `AD/LDAP` tại `ACT-133`–`135` và `BPM Engine` tại `ACT-137`–`138`) phụ thuộc nhiều đầu mối IT/HR ACFC → nguy cơ chậm mở kết nối hoặc lệch trạng thái duyệt (split-brain). | `[TBD — Đề xuất: Medium]` | Chạy 2 Tech Spike (`ACT-133`, `137`) sớm; tách theo dõi riêng tiến độ từng đầu mối AD, HR, Org Chart, BPM. | `[TBD — BE Lead / IT ACFC]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |
| `R-09` | `WBS-4.3.1, WBS-4.3.2` | `Data & Schedule` | `[Tech Spike]` & `[External - Khách hàng]` Chuyển đổi Master Data (`ACT-141`–`143`) & Data Ongoing `BUDGET/PR/PO/GR` (`ACT-145`–`147`, `SD = 1.17 MD`): dữ liệu nguồn ACFC bẩn hoặc chốt cut-off chậm → lệch số dư ngân sách, buộc chạy nạp & đối soát lại nhiều vòng. | `[TBD — Đề xuất: High]` | Bàn giao template làm sạch dữ liệu sớm cho ACFC; chạy diễn tập dry-run migration trên tập mẫu thực tế (`ACT-141`, `145`) trước UAT. | `[TBD — BE / BA / Finance]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |
| `R-10` | `WBS-4.4.2, WBS-2.1.3` | `Scope & Technical` | Công thức dự báo `Report Analyst` (`ACT-153`, `SD = 1.17 MD` trên Đường găng) và công thức tỷ lệ % `Budget Adjustment` (`ACT-040`, `SD = 1.00 MD`) chưa chốt chi tiết → trễ phát triển báo cáo & lỗi hiệu năng tổng hợp dữ liệu lớn. | `[TBD — Đề xuất: Medium]` | Chốt bộ công thức tính và mẫu báo cáo với Procurement/Finance ngay trong pha SRS; kiểm thử hiệu năng với dữ liệu giả lập lớn. | `[TBD — BA / BE Lead]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |
| `R-11` | `WBS-1.3.1, WBS-INT.1.2` | `Infrastructure` | `[Tech Spike]` & `[External - Khách hàng]` Yêu cầu upload/lưu trữ PnL 20–25MB (`ACT-018`), cấu hình SMTP và mục tiêu RPO/RTO hạ tầng Production (`ACT-160`, `161`) đang `[TBD]` → nguy cơ không đạt Gate 4 (Go-Live Readiness). | `[TBD — Đề xuất: Medium]` | Hoàn tất `ACT-018` sớm ở GĐ 1; chốt yêu cầu RPO/RTO & lịch diễn tập Backup/Restore với IT ACFC trước UAT. | `[TBD — DevOps / IT ACFC]` | `2026-12-10 (estimation-draft-ai.xlsx)` | `Open` |

---

> **Tài liệu đồng bộ liên quan:** `02-planning/master-schedule.xlsx` (4 sheet đầy đủ 164 Activity kèm công thức CPM & Tổng hợp vai trò), `02-planning/estimation-draft-ai.xlsx` (dữ liệu PERT nguồn được PM xác nhận), `02-planning/wbs-dictionary.md` (phạm vi chuẩn) và `02-planning/risk-register.md` (đã append `R-02` → `R-11`, giữ nguyên `R-01`).
