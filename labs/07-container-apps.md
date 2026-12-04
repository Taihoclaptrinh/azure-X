# Lab 07 — Triển khai Azure Container Apps

**Thời gian:** 60–90 phút. **Mục tiêu:** hiểu container app, environment, revision và ingress. **Chuẩn bị:** subscription hoạt động; quyền tạo resource group và tài nguyên; region hỗ trợ Container Apps. Kiểm tra giá trước khi tạo, đặc biệt environment và log workspace.

## Tình huống và yêu cầu

Đội phát triển muốn chạy một web container có endpoint công khai, có thể cập nhật phiên bản và giảm số replica khi không có lưu lượng.

1. Tạo resource group `rg-azurelab-07` và Container Apps environment trong region được hỗ trợ.
2. Tạo container app `lab-web` sử dụng quickstart image của Azure Container Apps hiển thị trong Portal. Bật ingress external, target port đúng với image; đặt minimum replicas 0 và maximum replicas 2 nếu SKU hỗ trợ.
3. Mở URL trong Overview và ghi HTTP status. Xem revision và tìm nơi xem log của ứng dụng. Ghi lại tên environment và FQDN.
4. Thay đổi một cấu hình revision như giới hạn CPU/memory hợp lệ, tạo revision mới và xem revision active. Không cần xóa revision cũ.

## Gợi ý tự làm

Tìm **Container Apps** trên Portal → Create. Màn hình tạo thường có các mục Environment, Container, Ingress, Scale; tìm quickstart image trong phần cấu hình container. Nếu không truy cập được, kiểm tra ingress, target port và trạng thái revision trước khi thay đổi image. Khi min replicas bằng 0, lần truy cập đầu có thể cần thời gian khởi động.

Tham khảo [quickstart Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/get-started) và [ingress](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview).

## Kiểm tra và câu hỏi

Gửi tên group và app. Người kiểm tra dùng `az containerapp show -g rg-azurelab-07 -n lab-web` để kiểm tra environment, ingress, image, target port, min/max replicas và FQDN; `az containerapp revision list -g rg-azurelab-07 -n lab-web` để xem revisions. Thử HTTP endpoint nếu mạng cho phép. Thiếu extension hoặc quyền sẽ báo riêng; số revision không chứng minh chính xác thao tác bạn đã thực hiện nếu không có lịch sử phù hợp.

- Container Apps environment và container app khác nhau thế nào?
- External ingress và target port có nhiệm vụ gì?
- Tại sao min replicas 0 ảnh hưởng đến lần truy cập đầu?

## Dọn dẹp

Kiểm tra tên group và tài nguyên, rồi xóa group trên Portal sau khi kiểm tra. Kiểm tra log workspace, public IP hoặc tài nguyên liên quan có nằm ngoài group hay không; chỉ xóa tài nguyên được tạo cho lab.
