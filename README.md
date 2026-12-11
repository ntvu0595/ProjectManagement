# ProjectEP2P — PM Workspace (Hybrid PMI + Agile)

Workspace quản trị dự án chuẩn **Hybrid (PMI + Agile)**, tối ưu cho quy trình cộng tác giữa Project Manager (PM), Business Analyst (BA), đội kỹ thuật và trợ lý AI.

## Cấu Trúc Workspace

```text
ProjectEP2P/
├── AGENTS.md                        # Sổ tay vận hành PM luôn bật (Hybrid rules & traceability)
├── README.md                        # Tài liệu giới thiệu cấu trúc workspace
├── .agents/                         # Cấu hình rules, skills và subagents cho AI Agent
│   ├── rules/
│   │   ├── pm-governance.md         # always_on: Nguyên tắc quản trị PM & không bịa số liệu
│   │   ├── scope-baseline.md        # Kiểm soát WBS danh từ & truy vết WBS-ID
│   │   ├── reporting-style.md       # Chuẩn báo cáo 2 phần: Summary Target & Detail
│   │   └── release-gates.md         # Cổng kiểm soát DoR, DoD, UAT & Go-Live
│   ├── skills/
│   │   ├── sow-summary/SKILL.md     # Tóm tắt SOW gốc thành Initiation Baseline (01-initiation/)
│   │   ├── stakeholder-raci/SKILL.md # Lập Stakeholder Register, RACI, Comm Plan & Excel 4 sheet
│   │   ├── sow-to-wbs/SKILL.md      # Chuyển đổi SOW thành WBS danh từ chuẩn PMI
│   │   ├── wbs-dictionary/SKILL.md  # Đặc tả WBS Dictionary & xuất Excel 2 sheet (XLOOKUP)
│   │   ├── estimate-and-schedule/SKILL.md # Phiếu ước lượng PERT & lập Master Schedule
│   │   ├── workshop-prep/SKILL.md   # Chuẩn bị Agenda, câu hỏi khám phá & Exit Criteria Workshop
│   │   ├── srs-drafting/SKILL.md    # Soạn thảo SRS gắn mã truy vết WBS
│   │   ├── risk-tracker/SKILL.md    # Khởi tạo, chấm điểm P×I & cập nhật Risk/RAID Register
│   │   ├── sprint-planning/SKILL.md # Lập Sprint Backlog với Task động từ gắn WBS-ID
│   │   ├── meeting-minutes/SKILL.md # Chuẩn hóa biên bản họp (Decisions, Actions, Risks)
│   │   ├── change-request/SKILL.md  # Đánh giá tác động 4 chiều & lập phiếu CR trình CCB/PSC
│   │   ├── weekly-status-report/SKILL.md # Tổng hợp báo cáo tuần (Summary Target & Detail)
│   │   ├── uat-golive-pack/SKILL.md # Đóng gói bộ tài liệu UAT & Go-Live Readiness
│   │   └── project-closure/SKILL.md # Tổng kết Baseline vs. Actual, bàn giao & Lessons Learned
│   └── agents/
│       ├── # Nhóm Auditor / Validator (chỉ đọc)
│       ├── scope-auditor.md         # Kiểm toán phạm vi & WBS traceability
│       ├── risk-analyst.md          # Phân tích rủi ro & phụ thuộc
│       ├── wbs-validator.md         # Kiểm định WBS Baseline vs SOW gốc
│       ├── wbs-dictionary-validator.md # Kiểm định WBS Dictionary & XLOOKUP
│       ├── schedule-validator.md     # Kiểm định PERT Estimation & Master Schedule
│       ├── srs-validator.md          # Kiểm định SRS vs WBS Dictionary, SOW & CR trước Sprint
│       ├── release-validator.md      # Kiểm định cổng UAT & Go-Live Readiness trước Gate Go/No-Go
│       ├── skill-auditor.md         # Kiểm tra đồng bộ & xung đột trong .agents/
│       ├── # Nhóm 7 Role Subagents (chỉ đọc — PERT tham chiếu & review chuyên môn)
│       ├── role-ba.md               # Business Analyst (Workshop, SRS, luồng duyệt, phân quyền, UAT)
│       ├── role-uiux.md             # UI/UX Designer (Wireframe, Design System, Prototype, UI review)
│       ├── role-be.md               # Backend Engineer (DB, nghiệp vụ lõi, tích hợp, migration)
│       ├── role-fe.md               # Frontend Engineer (màn hình/component, form, trạng thái UX)
│       ├── role-qa.md               # QA/Tester (Test Plan, Test Case, SIT/Regression, UAT)
│       ├── role-devops.md           # DevOps Engineer (Dev/UAT/Prod, CI/CD, Backup/DR, Monitoring)
│       └── role-pm.md               # Project Manager (khởi động, phạm vi/CR, tiến độ, Go/No-Go, đóng dự án)
├── _inbox/                          # Hộp thư tiếp nhận tài liệu thô chưa phân loại
├── 00-templates/                    # Bộ mẫu Markdown chuẩn
├── 01-initiation/                   # Charter, SOW Summary, Stakeholder Register & RACI/Comm Plan (.md & .xlsx)
├── 02-planning/                     # WBS Baseline, WBS Dictionary, PERT/Master Schedule, Risk Register, Workshop Notes, SRS
├── 03-execution-sprints/            # Kế hoạch & thực thi theo từng Sprint (sprint-01/...)
├── 04-monitoring-control/           # Status Reports, Meeting Minutes, Change Requests
├── 05-uat-golive/                   # Kế hoạch UAT, Sign-off, Release Gate & Go-Live Runbook
└── 06-closure/                      # Báo cáo đóng dự án, Bàn giao/Nghiệm thu & Lessons Learned
```

## Nguyên Tắc Cốt Lõi

1. **WBS dùng Danh từ — Sprint Task dùng Động từ:** Phân biệt rõ *cái gì cần bàn giao* (WBS Deliverable) và *hành động thực hiện* (Sprint Task).
2. **Truy vết theo mã `WBS-ID`:** Mọi SRS, Sprint Task, Test Case và Change Request phải gắn mã WBS tương ứng.
3. **Không bịa số liệu (Zero Fabrication):** Mọi số liệu, tiến độ, ngày tháng chưa có nguồn xác thực phải đánh dấu `[TBD]`.
4. **Báo cáo 2 phần (`Summary Target` & `Detail`):** Tách rõ thông điệp cho cấp quản lý (Summary Target) và chi tiết thực thi (Detail).

## Bắt Đầu Nhanh

1. Thả tài liệu SOW / ghi chú khởi tạo vào [`_inbox/`](./_inbox/README.md).
2. Chạy **`sow-summary`** và **`stakeholder-raci`** để khởi tạo [`01-initiation/sow-summary.md`](./01-initiation/sow-summary.md), [`01-initiation/stakeholder-register.md`](./01-initiation/stakeholder-register.md) (`.xlsx`) và hoàn thiện [`01-initiation/project-charter.md`](./01-initiation/project-charter.md).
3. Yêu cầu AI chạy chuỗi **`sow-to-wbs`** → **`wbs-dictionary`** → **`estimate-and-schedule`** để khóa Scope Baseline & Master Schedule tại `02-planning/` (kiểm định bằng `wbs-validator`, `wbs-dictionary-validator` & `schedule-validator`).
4. Sử dụng các skill **`workshop-prep`**, **`srs-drafting`** (kiểm định bằng `srs-validator`), **`risk-tracker`**, **`sprint-planning`**, **`meeting-minutes`**, **`change-request`**, **`weekly-status-report`**, **`uat-golive-pack`** (kiểm định bằng `release-validator` trước Gate Go/No-Go) và **`project-closure`** theo từng giai đoạn dự án.
