---
trigger: model_decision
description: >-
  Áp dụng khi đánh giá sẵn sàng Sprint (DoR), hoàn thành hạng mục (DoD),
  lập kế hoạch UAT, kiểm tra Release Gate hoặc chuẩn bị Go-Live và bàn giao.
---

# Release Gates & Quality Standards Rule

Mỗi đợt bàn giao (Increment / Release) trong mô hình Hybrid phải vượt qua các cổng kiểm soát (Gates) dưới đây trước khi chuyển trạng thái:

## Gate 1: Definition of Ready (DoR — Trước khi đưa vào Sprint)
- Hạng mục đã truy vết được tới một `WBS-ID` trong Baseline (hoặc CR đã được phê duyệt).
- Đã có SRS/User Story mô tả rõ luồng nghiệp vụ và Acceptance Criteria kiểm thử được.
- Không còn blocker kỹ thuật hoặc phụ thuộc chưa có kế hoạch giải tỏa.

## Gate 2: Definition of Done (DoD — Kết thúc Sprint Task / Story)
- Sản phẩm bàn giao đáp ứng đầy đủ Acceptance Criteria của `WBS-ID` tương ứng.
- Đã hoàn tất kiểm thử đơn vị / tích hợp (SIT) và ghi nhận kết quả (không có Critical/High defect mở ngoài ngoại lệ được duyệt).
- Tài liệu liên quan (SRS, hướng dẫn cấu hình, API spec) đã được cập nhật đồng bộ.

## Gate 3: UAT Entry & Exit Criteria (`05-uat-golive/`)
- **UAT Entry:** SIT Pass đạt ngưỡng cam kết trong UAT Plan; môi trường UAT, dữ liệu mẫu và tài khoản kiểm thử sẵn sàng; danh sách UAT Test Case phủ 100% `WBS-ID` trong phạm vi Release.
- **UAT Exit:** 100% Test Case trọng yếu (P0/P1) đạt Pass; không còn Defect Severity Critical/High chưa xử lý hoặc chưa có Workaround được Business Owner ký chấp nhận; có UAT Sign-off hợp lệ.

## Gate 4: Go-Live Readiness Gate
- Đầy đủ UAT Sign-off của Business Owner & PM.
- Có Go-Live Runbook, Rollback Plan, Hypercare Plan và danh sách On-call Support.
- Có xác nhận Backup/Cutover Readiness từ đội vận hành/IT.
- Nếu thiếu bất kỳ tiêu chí bắt buộc nào: **KHÔNG khuyến nghị Go-Live**, đánh dấu `NO-GO` và liệt kê rõ các điều kiện còn thiếu.
