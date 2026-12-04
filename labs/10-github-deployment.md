# Lab 10 — GitHub Actions triển khai App Service

**Thời gian:** 90–120 phút. **Phụ thuộc:** Lab 03, GitHub repo bạn sở hữu, quyền thiết lập identity và role assignment. **Mục tiêu:** kết nối repo với Azure và quan sát CI/CD.

## Tình huống và yêu cầu

Nhóm muốn khi thay đổi ứng dụng trên branch chính, GitHub Actions triển khai một phiên bản mới đến App Service.

1. Tạo repo riêng chứa một web app nhỏ tương thích runtime của App Service trong Lab 03. Ứng dụng phải có trang trả về chuỗi `Azure lab 10`.
2. Cấu hình GitHub Actions workflow build và deploy khi push lên branch chính hoặc chạy thủ công. Dùng OpenID Connect với `azure/login` và federated credential; cấp quyền Azure ở phạm vi tối thiểu cần để deploy. Không commit client secret hoặc publish profile.
3. Chạy workflow, kiểm tra từng bước trong GitHub Actions và mở URL của web app để thấy nội dung mong đợi. Thay đổi chuỗi hiển thị, push và quan sát lần deploy tiếp theo.
4. Ghi lại URL repo, tên workflow, run ID và tên web app để kiểm tra. Nếu policy của tenant không cho tạo application/federated credential hoặc cấp quyền, dừng và báo lỗi; không mở rộng quyền tùy tiện.

## Gợi ý tự làm

Trên GitHub tạo repo → Settings → Secrets and variables → Actions để lưu các ID cấu hình cần thiết; chúng không thay thế phân quyền Azure. Trên Azure Portal tìm **Microsoft Entra ID → App registrations**, tạo app và federated credential có subject khớp repo/branch hoặc environment. Cấp role ở scope web app nếu thao tác deploy và quyền tenant cho phép. Trong workflow cấu hình `permissions: id-token: write` và `contents: read`; tên runtime, build và deploy phải khớp ứng dụng bạn chọn. Repo private cần cấp quyền đọc cho người kiểm tra nếu muốn đối chiếu GitHub.

Tham khảo [kết nối GitHub với Azure bằng OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) và [deploy App Service với GitHub Actions](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions).

## Kiểm tra và câu hỏi

Trên Azure: `az webapp show -g <group> -n <app>` kiểm tra trạng thái và hostname, sau đó truy cập endpoint xem nội dung. Trên GitHub: xem workflow, trigger, OIDC permissions và run ID thành công; nếu không được cấp quyền xem repo thì ghi nhận chưa xác minh. Kiểm tra federated credential và role assignment cần quyền đọc Entra/RBAC; không in secrets. Endpoint đúng chưa đủ chứng minh deployment đến từ workflow đó.

- Vì sao OIDC giảm nhu cầu lưu credential dài hạn trong GitHub?
- Vì sao workflow thành công chưa chắc người dùng đang thấy đúng phiên bản?

## Dọn dẹp

Xóa role assignment, federated credential và app registration chỉ khi chúng được tạo riêng cho lab và không còn sử dụng; kiểm tra scope trước. Xóa tài nguyên Azure Lab 03 sau khi hoàn tất các bài phụ thuộc. Repo và workflow trên GitHub được quản lý riêng với Azure resource group.
