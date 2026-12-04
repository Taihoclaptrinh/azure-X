# Lab 03 — App Service trên Portal

**Thời gian:** 45–75 phút. **Mục tiêu:** phân biệt App Service plan và web app, quan sát cấu hình và endpoint.

## Tình huống

Một nhóm cần endpoint web để làm nền cho các bài identity và monitoring.

## Yêu cầu

- Tạo group `rg-azurelab-03`, App Service plan và Web App chạy Linux với runtime được Portal hỗ trợ. Chọn SKU có thể dùng trên subscription và xem giá trước khi tạo; tên web app phải duy nhất.
- Tạo application setting `LAB_ENVIRONMENT=student`. Không lưu mật khẩu trong setting này.
- Từ trang Overview mở default domain; ghi lại HTTP status và nội dung hiển thị. Nếu trang mặc định hoạt động, chưa cần triển khai ứng dụng riêng.
- Tìm phần logs, metrics và cấu hình runtime trên Portal; giải thích plan quyết định điều gì.

## Kiểm tra

Gửi tên group và web app. Người kiểm tra dùng `az webapp show -g <group> -n <app>` để xem trạng thái, hostname và plan; `az webapp config show` để xem runtime; `az webapp config appsettings list` để kiểm tra tên và giá trị `LAB_ENVIRONMENT` mà không in các settings khác. Truy cập hostname để kiểm tra HTTP nếu môi trường cho phép. Một trang mặc định chỉ chứng minh web app phản hồi, chưa chứng minh ứng dụng riêng đã được deploy.

## Câu hỏi

1. Web app và App Service plan có quan hệ gì?
2. Việc thay đổi application setting có ảnh hưởng đến tiến trình ứng dụng không?

## Dọn dẹp

Giữ group để làm bài 04 và 05. Sau khi hoàn tất cả ba, kiểm tra tài nguyên rồi xóa group; plan có thể tính phí trong thời gian tồn tại.
