# Lab 08 — Azure Monitor và xử lý sự cố

**Thời gian:** 90–150 phút. **Phụ thuộc:** Lab 05–06. **Chi phí:** log ingestion, retention, alert và cluster runtime.

## Tình huống

Bạn trực vận hành và cần thu thập bằng chứng để tìm nguyên nhân thay vì chỉ restart workload.

## Yêu cầu

1. Bật Azure Monitor/Container Insights theo tùy chọn hỗ trợ, chọn workspace, retention và xem giá trước. Kiểm tra node/pod metrics và logs của namespace lab. Không log secrets hoặc dữ liệu cá nhân.
2. Tạo một alert rule có metric, scope, threshold và evaluation window rõ ràng; dùng CPU hoặc metric khả dụng đã xác nhận. Tạo action group/email của bạn nếu muốn nhận thông báo; không gửi ra bên ngoài nhóm lab. Ghi tình huống tạo tín hiệu và xác nhận trạng thái rule/alert.
3. Trong namespace lab, gây và khắc phục lần lượt: (a) sai image tag, (b) readiness probe sai port, (c) workload demo thiếu quyền đọc Blob. Ghi triệu chứng, bằng chứng `describe/events/logs`, giả thuyết, nguyên nhân, sửa đổi và kết quả sau khôi phục. Với Blob dùng dữ liệu giả và quyền lab riêng; không xóa role của workload khác.
4. Xác minh application hoạt động sau xử lý, tắt workload tạo tải và ghi chú chi phí/cleanup.

## Gợi ý

Dùng `kubectl describe pod`, `kubectl get events --sort-by=.lastTimestamp`, `kubectl logs`, `kubectl rollout status`, metrics của Azure Monitor. Lưu event sớm vì event không được giữ mãi. Phân biệt image pull identity (kubelet) với Workload Identity đọc Blob. Alert rule tồn tại khác alert instance đã kích hoạt.

## Kiểm tra

Kiểm tra Azure Monitor workspace, cấu hình kết nối, rule, scope và điều kiện; Kubernetes kiểm tra tình trạng sau phục hồi; xem log/event hoặc báo cáo có thời điểm cho từng sự cố. Không đủ bằng chứng lịch sử → CHƯA KIỂM TRA sự cố đó, dù trạng thái cuối healthy.

## Câu hỏi / dọn dẹp

- Vì sao pod Running nhưng không Ready?
- Vì sao cấu hình alert đúng vẫn chưa có alert instance?

Xóa alert, action group, workspace nếu tạo riêng và không còn dùng; kiểm tra retention, dữ liệu còn lưu và chi phí. Hoàn tất dọn dẹp toàn dự án theo README.
