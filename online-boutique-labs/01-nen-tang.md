# Lab 01 — Resource group, chi phí và RBAC

**Thời gian:** 60–90 phút. **Phụ thuộc:** Lab 00. **Chi phí:** kiểm tra giá, thông thường resource group và tag không đại diện chi phí compute.

## Tình huống

Thiết lập phạm vi riêng và một người kiểm tra có quyền chỉ đọc, trước khi nhóm triển khai hạ tầng.

## Yêu cầu

1. Trên Portal xác nhận đúng subscription, tạo `rg-ob-lab` ở region đã chọn; đặt 3 tags theo README.
2. Trong Cost Management tạo budget phù hợp số credit của bạn, chọn scope hợp lệ và cảnh báo 50%, 80%, 100% đến email của bạn nếu giao diện cho phép. Ghi rõ budget scope, kỳ tính và mức tiền; không gửi email hay ID cá nhân cho người kiểm tra.
3. Quan sát IAM của resource group. Chọn một principal kiểm tra riêng do bạn quản lý và cấp role Reader ở scope `rg-ob-lab` nếu đủ quyền; nếu chưa có principal hoặc không có quyền tạo role assignment, ghi nhận và dừng tiêu chí RBAC. Không cấp Owner hoặc Contributor để khắc phục một lỗi đọc.
4. Dùng CLI xem group, tags và resource list. Trả lời: ai có thể tạo resource? Reader có thể đọc nội dung blob không?

## Gợi ý

Portal: Resource groups → Create → Tags; Cost Management + Billing → Budgets; Resource group → Access control (IAM) → Role assignments. Budget phụ thuộc quyền billing và scope. So sánh role trực tiếp với role kế thừa từ subscription; một user có sẵn role rộng vẫn có thể thao tác vượt Reader. Data plane có quyền riêng.

```bash
AZURE_CONFIG_DIR=../azure-X/.azure-cli az group show -n rg-ob-lab --query '{name:name,location:location,tags:tags}' -o json
```

Điều chỉnh `AZURE_CONFIG_DIR` theo vị trí hiện tại hoặc dùng cấu hình mặc định trên terminal của bạn.

## Kiểm tra

PASS khi group/tags khớp; budget có scope, kỳ, ngưỡng đúng; assignment chỉ định đúng principal, Reader và group. Kiểm tra cả inherited role; không kết luận quyền hiệu dụng đầy đủ nếu thiếu visibility về group memberships/deny/condition. Budget email và principal không cần tiết lộ trong báo cáo. Không đọc được billing hoặc RBAC → CHƯA KIỂM TRA.

## Xử lý lỗi / dọn dẹp

Không tạo được budget: kiểm tra đúng subscription, scope, billing permissions và tính khả dụng; không tự cấp quyền rộng. Giữ group cho các bài sau. Khi kết thúc dự án, xóa budget/assignment ngoài vòng đời group nếu có.
