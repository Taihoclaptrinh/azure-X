# Lab 14 — Cloud security, governance và bằng chứng audit

**Thời gian:** 2–4 giờ. **Phụ thuộc:** Lab 01, 04–07. **Chi phí:** dùng cấu hình và log sẵn có; các gói Defender hoặc dữ liệu log bổ sung có thể tính phí, không bật nếu chưa xem giá.

## Tình huống

Bạn cần chứng minh ai có thể làm gì và phát hiện cấu hình sai trong phạm vi resource group lab.

## Yêu cầu

1. Lập asset inventory: resource, owner, dữ liệu, network exposure, identity, inherited role, quản lý bởi Terraform/Argo hay thủ công. Bao gồm state backend và node group; tránh lộ ID/cấu hình nhạy cảm trong báo cáo công khai.
2. Kiểm tra Storage không anonymous, HTTPS, đường truy cập mạng và cấu hình encryption; kiểm tra Key Vault RBAC, protected networking theo thiết kế và identity runtime. Phân biệt encryption at rest mặc định với customer-managed key; không tuyên bố CMK nếu chưa cấu hình.
3. Kiểm tra AKS API, public ingress, pod security và các role thừa dựa trên ma trận identity; `Reader` không bao gồm mọi data-plane permission. Bằng chứng negative test dùng principal chỉ đọc và scope lab; không thay đổi hoặc test trái phép đối với tài nguyên khác.
4. Thực hành phát hiện một cấu hình sai **giả lập và giới hạn phạm vi**, ưu tiên phân tích manifest/IaC local hoặc tài nguyên lab; ghi rủi ro, khắc phục và xác minh lại. Không public hóa dữ liệu giả nếu không cần.
5. Tạo bảng evidence mô phỏng audit: control, mục tiêu, owner, bằng chứng, thời gian, phạm vi, limitation và kết quả. Nêu điểm còn thiếu để đánh giá ISO 27001/SOC 2; không tuyên bố chứng nhận.

## Kiểm tra / dọn dẹp

Đối chiếu Azure CLI/API, role assignments gồm scope kế thừa, cấu hình mạng, commit/run và bản ghi negative test. Thiếu group memberships, deny/condition hoặc quyền đọc thì ghi CHƯA KIỂM TRA thay vì khẳng định least privilege tuyệt đối. Thu hồi quyền giả lập và dọn artefact chứa thông tin nhạy cảm.
