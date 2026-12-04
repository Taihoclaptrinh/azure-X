# Azure hands-on labs

Bộ bài tập này tập trung vào thao tác trên Azure Portal. Mỗi bài gồm tình huống, tài nguyên cần tạo và tiêu chí chấm; bạn tự tìm đường thực hiện. Khi hoàn thành, gửi tên resource group và tên tài nguyên để kiểm tra bằng Azure CLI. Không gửi mật khẩu, token hoặc secret trong chat.

## Cách làm

1. Đọc đề và phần điều kiện của bài. Tự thao tác trên https://portal.azure.com/.
2. Dùng subscription Azure for Students và một resource group riêng cho mỗi bài. Chọn region, SKU và kiểm tra giá trước khi tạo; nếu subscription hoặc quota không hỗ trợ, dừng và báo lại.
3. Gửi tên resource group, tên tài nguyên và thông báo đã làm xong. Khi có phiên Azure CLI đã đăng nhập phù hợp, người kiểm tra xác nhận subscription và dùng các lệnh chỉ đọc trong bài. Kết quả sẽ ghi PASS/FAIL/không đủ quyền, kèm bằng chứng; lỗi truy cập không đồng nghĩa với làm sai.
4. Khi đã kiểm tra xong, xem danh sách tài nguyên trong resource group rồi tự xóa resource group của bài trên Portal. Một số dịch vụ có soft delete hoặc tài nguyên nằm ngoài resource group; xem phần dọn dẹp của từng bài.

Bạn có thể kiểm tra subscription đang chọn bằng `az account show --output table`. Nếu có nhiều subscription, chọn đúng bằng `az account set --subscription <subscription-id>`; không cần đưa ID vào chat. Không chạy lệnh xóa được cung cấp bởi người khác khi chưa kiểm tra phạm vi.

## Lộ trình

| Bài | Nội dung | Phụ thuộc |
|---|---|---|
| [01](labs/01-resource-group.md) | Resource group, tags, khóa | Không |
| [02](labs/02-storage.md) | Storage account và blob | Không |
| [03](labs/03-app-service.md) | App Service | Không |
| [04](labs/04-key-vault.md) | Key Vault và managed identity | Lab 03 còn tài nguyên |
| [05](labs/05-monitor.md) | Azure Monitor và alert | Lab 03 còn tài nguyên |
| [06](labs/06-bicep.md) | Bicep và deployment | Azure CLI, Bicep |

Các bài là bài thực hành do mình thiết kế theo mục tiêu bạn mô tả; chưa đối chiếu được từng mục của danh sách AZ-401 vì trang tham khảo không truy cập được. Không cần tạo Azure DevOps organization.

## Bài bổ sung theo danh sách AZ-400

| Bài | Nội dung | Phụ thuộc |
|---|---|---|
| [07](labs/07-container-apps.md) | Triển khai container lên Azure Container Apps | Không |
| [08](labs/08-app-configuration.md) | Azure App Configuration và feature flag | Không |
| [09](labs/09-load-testing.md) | Azure Load Testing với endpoint của bạn | Lab 03 hoặc 07 còn hoạt động |
| [10](labs/10-github-deployment.md) | Triển khai App Service qua GitHub Actions | GitHub và Lab 03 |

Các bài được thiết kế để tự làm theo yêu cầu, có gợi ý và tài liệu tham khảo; không hướng dẫn mọi thao tác tới mức bấm từng nút. Bắt đầu từ mục Gợi ý nếu chưa biết thao tác; nếu gặp lỗi hãy gửi bước đang làm và thông báo lỗi đã xóa thông tin nhạy cảm. Lệnh kiểm tra trong bài là gợi ý kiểm chứng; chưa phải script chấm tự động và không chứng minh tất cả tiêu chí nếu không có đủ quyền hoặc bằng chứng.

## Dự án tổng hợp

Xem [thiết kế Azure Lab Store](/home/chitailam/project/azure-X/DU-AN-AZURE.md) để hiểu các chặng, ma trận quyền và yêu cầu security. Đây là thiết kế dự án; các lab hiện tại chưa được chuyển thành một chuỗi dự án hoàn chỉnh.

## Lộ trình Online Boutique trên Azure

Bắt đầu tại [Online Boutique trên Azure](online-boutique-labs/README.md): các bài từ nền tảng, mạng, identity đến Terraform, GitHub Actions, AKS và xử lý sự cố, dựa trên repo `../microservices-demo`.
