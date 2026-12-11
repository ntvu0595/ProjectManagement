# AGENTS.md — Sổ Tay Vận Hành PM Workspace (Hybrid PMI + Agile)

> **Phạm vi áp dụng:** Toàn bộ dự án `ProjectEP2P`. Mọi agent và cộng tác viên khi tạo, cập nhật, rà soát hoặc tổng hợp tài liệu PM trong workspace này đều phải tuân thủ sổ tay này.

---

## 1. Triết Lý Vận Hành Hybrid (PMI + Agile)

Workspace này kết hợp **kỷ luật phạm vi & kiểm soát của PMI** với **tốc độ triển khai lặp của Agile**:
- **PMI (Baseline & Governance):** Quản lý SOW, Project Charter, WBS Baseline, Change Request (CR), Risk/Issue Register, Release Gates và Closure.
- **Agile (Iterative Execution):** Phân rã WBS thành Epic/User Story/Sprint Task theo từng Sprint ngắn, có Definition of Ready (DoR), Definition of Done (DoD) và UAT theo từng đợt giao hàng.

---

## 2. Nguyên Tắc Vàng (Bắt Buộc)

### 2.1. Tách Bạch WBS (Danh Từ) và Sprint Task (Động Từ)
- **WBS (Work Breakdown Structure — PMI):** BẮT BUỘC đặt tên bằng **Cụm Danh Từ (Noun Phrase)** thể hiện **sản phẩm/kết quả bàn giao (Deliverable)**, tuyệt đối không viết dưới dạng hành động hay tên phòng ban.
  - *Đúng:* `WBS-2.1 Tài liệu Đặc tả Yêu cầu Hệ thống (SRS)` / `WBS-3.2 Phân hệ Phê duyệt Chứng từ`
  - *Sai:* `Viết tài liệu SRS` / `Team Dev làm màn hình duyệt`
- **Sprint Task (Agile Execution):** BẮT BUỘC đặt tên bắt đầu bằng **Động Từ Hành Động (Action Verb)** thể hiện công việc cụ thể để tạo ra Deliverable thuộc WBS.
  - *Đúng:* `[WBS-3.2] Thiết kế API phê duyệt chứng từ cấp 1` / `[WBS-3.2] Kiểm thử luồng từ chối chứng từ`
  - *Sai:* `API phê duyệt` / `Module 3.2`

### 2.2. Truy Vết Xuyên Suốt Theo Mã WBS (`WBS-ID`)
Mọi hạng mục từ khởi tạo đến đóng dự án phải gắn ít nhất một mã `WBS-X.Y(.Z)` hợp lệ theo cấu trúc:
`SOW / Scope` → `WBS Dictionary` → `SRS / User Story` → `Sprint Backlog / Task` → `UAT Test Case` → `Release / Acceptance` → `CR (nếu thay đổi)`.
- Nếu một Sprint Task hoặc Requirement không truy vết được về `WBS-ID` trong Baseline: **gắn cờ `[OUT-OF-SCOPE / UNMAPPED]`** và đề xuất xử lý qua Change Request (`04-monitoring-control/change-requests/`) hoặc loại khỏi Sprint.

### 2.3. Không Bịa Số Liệu & Không Suy Đoán Ảo (Zero Fabrication)
- **Tuyệt đối không tự bịa** số liệu tiến độ (`%`), velocity, story points, ngân sách, ngày cam kết, KPI, tên người phụ trách (Owner) hoặc trạng thái RAG nếu không có bằng chứng trực tiếp trong các tệp của workspace hoặc do người dùng cung cấp.
- Khi thiếu dữ liệu đầu vào: ghi rõ **`[TBD]`** hoặc **`[Chưa có dữ liệu — Cần PM xác nhận]`** kèm nguồn cần thu thập.
- Mọi kết luận trạng thái (Green/Amber/Red) phải trích dẫn đường dẫn tệp nguồn hoặc biên bản họp tương ứng.

---

## 3. Bản Đồ Thư Mục & Quy Ước Lưu Trữ

| Thư mục | Vai trò PMI / Agile | Quy ước tệp chính |
| :--- | :--- | :--- |
| `_inbox/` | Tiếp nhận tài liệu thô (SOW, email, note họp chưa phân loại) | Đặt tên `YYYY-MM-DD-<ten-tai-lieu>.md` |
| `00-templates/` | Bộ mẫu chuẩn dùng chung cho toàn dự án | Tệp `tpl-*.md` |
| `01-initiation/` | Khởi tạo & phê duyệt dự án (Charter, Stakeholders, SOW Baseline) | `project-charter.md`, `sow-summary.md`, `stakeholder-register.md`, `stakeholder-register.xlsx` |
| `02-planning/` | Lập kế hoạch phạm vi, WBS, ước lượng, tiến độ, rủi ro, workshop & SRS | `wbs-baseline.md`, `wbs-baseline.xlsx`, `wbs-dictionary.md`, `wbs-scope-baseline.xlsx`, `estimation-sheet.xlsx`, `master-schedule.md`, `master-schedule.xlsx`, `risk-register.md`, `workshop-notes/`, `srs/` |
| `03-execution-sprints/` | Kế hoạch & thực thi theo từng Sprint (`sprint-01/`, `sprint-02/`, ...) | `sprint-backlog.md`, `sprint-review-retro.md` |
| `04-monitoring-control/` | Theo dõi, báo cáo, biên bản họp và kiểm soát thay đổi (CR) | `status-reports/`, `meeting-minutes/`, `change-requests/` |
| `05-uat-golive/` | Chuẩn bị UAT, Release Gate, Cutover & Go-Live Checklist | `uat-plan.md`, `uat-signoff-log.md`, `golive-runbook.md` |
| `06-closure/` | Nghiệm thu cuối, bàn giao vận hành & Lessons Learned | `project-closure-report.md`, `handover-and-signoff.md`, `lessons-learned.md` |

---

## 4. Tự Động Hóa & Customization (`.agents/`)

- **Rules (`.agents/rules/`):**
  - `pm-governance.md` (`always_on`): Nguyên tắc bất biến của PM Workspace.
  - `scope-baseline.md`: Kiểm soát WBS danh từ, truy vết WBS-ID và Change Request.
  - `reporting-style.md`: Chuẩn báo cáo 2 phần **Summary Target & Detail**.
  - `release-gates.md`: Tiêu chuẩn DoR, DoD và cổng kiểm soát UAT/Go-Live.
- **Skills (`.agents/skills/`):**
  - `sow-summary`, `stakeholder-raci`, `sow-to-wbs`, `wbs-dictionary`, `estimate-and-schedule`, `workshop-prep`, `srs-drafting`, `risk-tracker`, `sprint-planning`, `meeting-minutes`, `change-request`, `weekly-status-report`, `uat-golive-pack`, `project-closure`.
- **Agents (`.agents/agents/` — Chỉ đọc / Read-Only):**
  - **Nhóm Auditor / Validator (8 subagents):**
    - `scope-auditor`: Kiểm toán độ lệch phạm vi giữa SOW/WBS Baseline và SRS/Sprint/CR.
    - `risk-analyst`: Quét tài liệu dự án để phát hiện rủi ro, nút thắt phụ thuộc và cảnh báo sớm.
    - `wbs-validator`: Kiểm định độc lập WBS Baseline đối chiếu từng dòng với file SOW gốc trong `_inbox/`.
    - `wbs-dictionary-validator`: Kiểm định độc lập WBS Dictionary và workbook 2 sheet (`XLOOKUP`) đối chiếu với WBS Baseline & SOW gốc.
    - `schedule-validator`: Kiểm định độc lập phiếu ước lượng PERT (Chế độ A) và Master Schedule / Risk Register (Chế độ B) đối chiếu với WBS Dictionary & SOW.
    - `srs-validator`: Kiểm định độc lập tài liệu SRS (`02-planning/srs/`) đối chiếu với WBS Baseline, WBS Dictionary, SOW & CR trước khi đưa vào Sprint.
    - `release-validator`: Kiểm định độc lập cổng UAT & Go-Live Readiness (`05-uat-golive/`) đối chiếu với WBS Baseline, CR, Risk Register & `release-gates.md` trước họp Gate Go/No-Go.
    - `skill-auditor`: Kiểm tra xung đột trigger, đứt mạch Input/Output, quy ước và ngưỡng dung lượng trong `.agents/`.
  - **Nhóm 7 Role Subagents (ước lượng PERT tham chiếu & phản biện chuyên môn theo vai trò):**
    - `role-ba`: Business Analyst (Workshop, SRS, Business Rules, luồng duyệt, phân quyền, UAT nghiệp vụ).
    - `role-uiux`: UI/UX Designer (Wireframe, Design System, Prototype, Responsive, UI review).
    - `role-be`: Backend Engineer (DB schema, nghiệp vụ lõi, tích hợp, bảo mật, migration, hiệu năng).
    - `role-fe`: Frontend Engineer (dựng màn hình/component, validation form, trạng thái/luồng UX, hiển thị).
    - `role-qa`: QA/Tester (Test Plan, Test Case, kiểm thử chức năng/tích hợp/hồi quy, defect, hỗ trợ UAT).
    - `role-devops`: DevOps Engineer (hạ tầng Dev/UAT/Prod, CI/CD, Backup/Restore, RPO/RTO, Monitoring, Go-live Runbook).
    - `role-pm`: Project Manager (khởi động, phạm vi/CR, tiến độ/báo cáo tuần, rủi ro, Gate Go/No-Go, đóng dự án).

---

## 5. Luồng Làm Việc Tiêu Chuẩn

1. **Intake:** Đưa tài liệu thô vào `_inbox/` (`_inbox/README.md`).
2. **Initiation, Scope & Schedule:** Chốt Charter & chạy `sow-summary`, `stakeholder-raci` (`01-initiation/`) → chạy `sow-to-wbs` (kiểm định `wbs-validator`) → `wbs-dictionary` (kiểm định `wbs-dictionary-validator`) → `estimate-and-schedule` (kiểm định `schedule-validator`) lập phiếu PERT & Master Schedule (`02-planning/`).
3. **Requirements:** Chạy `workshop-prep` chuẩn bị buổi khảo sát (`02-planning/workshop-notes/`) → ghi nhận biên bản workshop → chạy skill `srs-drafting` tạo SRS truy vết WBS (`02-planning/srs/`, kiểm định bằng `srs-validator`).
4. **Sprint Execution:** Chạy skill `sprint-planning` để tách Sprint Task động từ gắn `WBS-ID` vào `03-execution-sprints/sprint-XX/`.
5. **Monitoring & Control:** Dùng `meeting-minutes`, `risk-tracker` (`02-planning/risk-register.md`), `change-request` (`04-monitoring-control/change-requests/`) và `weekly-status-report` (`04-monitoring-control/status-reports/`). Định kỳ gọi `scope-auditor` & `risk-analyst` kiểm tra chéo.
6. **UAT & Closure:** Dùng `uat-golive-pack` tại `05-uat-golive/` (kiểm định bằng `release-validator` trước họp Gate Go/No-Go) và chạy `project-closure` đóng dự án tại `06-closure/`.
