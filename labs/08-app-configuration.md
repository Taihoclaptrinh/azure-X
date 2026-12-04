# Lab 08 — App Configuration và feature flag

**Thời gian:** 45–60 phút. **Mục tiêu:** phân biệt cấu hình và feature flag, thử bật/tắt tính năng.

## Tình huống và yêu cầu

Nhóm muốn kiểm soát việc phát hành chức năng mà không thay đổi mã nguồn mỗi lần bật hoặc tắt.

1. Tạo `rg-azurelab-08` và một Azure App Configuration store. Chọn tier được subscription hỗ trợ và xem giá trước khi tạo.
2. Tạo key-value `app:environment` với giá trị `lab` và label `dev`.
3. Tạo feature flag `new-checkout`, ban đầu tắt. Quan sát thông tin của flag, sau đó bật rồi tắt lại; ghi nhận trạng thái cuối là tắt.
4. Giải thích ứng dụng cần làm gì để trạng thái flag thực sự ảnh hưởng đến hành vi; bài này không yêu cầu triển khai ứng dụng đọc flag.

## Gợi ý tự làm

Trên Portal tìm **App Configuration** → Create. Trong store tìm **Configuration explorer** cho key-value và **Feature manager** cho flag; giao diện có thể thay đổi tên mục. Label phân biệt các phiên bản cấu hình; một feature flag trong store không tự làm thay đổi ứng dụng nếu ứng dụng chưa tích hợp.

Tham khảo [App Configuration quickstart trên Portal](https://learn.microsoft.com/en-us/azure/azure-app-configuration/quickstart-azure-app-configuration-create) và [feature management](https://learn.microsoft.com/en-us/azure/azure-app-configuration/concept-feature-management).

## Kiểm tra và câu hỏi

Gửi group và tên store. Kiểm tra tài nguyên bằng `az appconfig show -g <group> -n <store>`. Kiểm tra key và flag bằng `az appconfig kv show --name <store> --key 'app:environment' --label dev --auth-mode login` và `az appconfig feature show --name <store> --feature new-checkout --auth-mode login`. Các lệnh data plane cần RBAC dữ liệu, có thể chờ quyền lan truyền; báo không đủ quyền thay vì kết luận sai. Trạng thái cuối không chứng minh đã từng bật, cần lịch sử hoặc ghi nhận của bạn.

- Label có tác dụng gì?
- Feature flag khác deployment mới như thế nào?

## Dọn dẹp

Xóa group sau khi kiểm tra. Store có thể dùng soft delete; kiểm tra chính sách và không purge tài nguyên ngoài lab.
