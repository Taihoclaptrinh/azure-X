# Lab 04 — Key Vault và managed identity

**Thời gian:** 60–90 phút. **Phụ thuộc:** Lab 03. **Mục tiêu:** truy cập secret bằng identity của web app.

## Tình huống

Ứng dụng cần một giá trị cấu hình nhưng nhóm không muốn đặt trực tiếp giá trị trong application settings.

## Yêu cầu

- Trong `rg-azurelab-03`, tạo Key Vault với tên duy nhất và mô hình phân quyền Azure RBAC. Tạo secret `lab-message` có giá trị mẫu không nhạy cảm.
- Bật system-assigned managed identity cho web app bài 03. Cấp quyền đọc secrets phù hợp cho identity tại scope Key Vault. Để tạo secret hoặc role assignment, tài khoản của bạn cần quyền tương ứng; nếu thiếu quyền, ghi lại lỗi.
- Thêm application setting `LAB_MESSAGE` bằng Key Vault reference trỏ tới secret. Trên Portal kiểm tra trạng thái reference đã resolve; không đưa giá trị thực vào chat.

## Kiểm tra

Gửi tên web app, vault và group. Người kiểm tra dùng `az webapp identity show`, `az keyvault show`, và `az role assignment list --assignee-object-id <principal-id> --scope <vault-resource-id>` để đối chiếu principal, role và scope. Dùng `az webapp config appsettings list` lọc riêng `LAB_MESSAGE` để xem reference, không liệt kê các settings khác. Trạng thái resolve cần xem trên Portal hoặc API hỗ trợ; chỉ có reference và role assignment chưa chứng minh secret đã được resolve. Không đọc hoặc in giá trị secret.

## Câu hỏi

1. Managed identity khác service principal có client secret như thế nào?
2. Vì sao role assignment mới tạo có thể chưa hoạt động ngay?

## Dọn dẹp

Giữ group cho Lab 05 nếu tiếp tục. Khi xóa group, Key Vault có thể còn ở trạng thái soft-deleted; tìm hiểu retention và purge protection trước khi quyết định xóa vĩnh viễn. Không purge vault ngoài lab.
