# Lab 05 — Azure Monitor và alert

**Thời gian:** 45–60 phút. **Phụ thuộc:** Lab 03. **Mục tiêu:** đọc metric và cấu hình điều kiện cảnh báo.

## Tình huống

Nhóm cần phát hiện web app có phản hồi lỗi HTTP server trong giai đoạn thực hành.

## Yêu cầu

- Mở Metrics của web app, chọn metric HTTP server errors (HTTP 5xx) và xem dữ liệu theo thời gian. Ghi lại khoảng thời gian và aggregation.
- Tạo metric alert `lab-http5xx` nhắm đúng web app, điều kiện tổng HTTP 5xx lớn hơn 0 trong cửa sổ 5 phút, đánh giá mỗi 1 phút nếu Portal/SKU hỗ trợ. Bật alert; không bắt buộc action group để tránh gửi thông báo ngoài ý muốn.
- Xem trang Alerts và giải thích khác biệt giữa alert rule được bật và một alert instance thực sự được kích hoạt. Không cần cố tình gây lỗi trên dịch vụ khác.

## Kiểm tra

Gửi tên group và app. `az monitor metrics alert show -g <group> -n lab-http5xx` cho phép kiểm tra enabled, scopes, condition, window và frequency. `az monitor metrics list --resource <web-app-resource-id> --metric Http5xx` có thể dùng xem metric nếu tên metric khả dụng; xác nhận namespace/tên metric từ Portal hoặc `az monitor metrics list-definitions`. Không có alert instance không chứng minh rule sai khi chưa có lỗi.

## Câu hỏi

1. Evaluation frequency và window size khác nhau thế nào?
2. Vì sao alert rule đúng nhưng không có cảnh báo nào?

## Dọn dẹp

Kiểm tra group trước khi xóa. Metric alert và các dịch vụ monitoring có thể phát sinh phí; xóa các tài nguyên lab sau khi hoàn tất.
