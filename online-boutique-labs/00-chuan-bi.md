# Lab 00 — Chuẩn bị và đọc kiến trúc

**Thời gian:** 45–60 phút. **Chi phí:** không tạo Azure resource.

## Tình huống

Bạn là DevOps engineer triển khai Online Boutique sang Azure. Trước khi tạo hạ tầng, cần biết ứng dụng gồm những gì, môi trường hiện tại và giới hạn chi phí.

## Yêu cầu

1. Xác nhận subscription Students đang Enabled, xem số dư và ngày hết hạn tại [Azure Sponsorships](https://www.microsoftazuresponsorships.com/balance). Ghi ngân sách tối đa cho mỗi buổi và tổng dự án; ước tính thời gian giữ tài nguyên.
2. Trong repo `../microservices-demo`, xem branch và trạng thái Git; đọc `README.md`, `kubernetes-manifests/productcatalogservice.yaml`, `recommendationservice.yaml`, `frontend.yaml` và `release/kubernetes-manifests.yaml`. Không thay đổi hay stash phần đang làm của bạn.
3. Vẽ luồng frontend → service nội bộ; nêu service recommendation phụ thuộc ai và service nào là ClusterIP hay LoadBalancer. So sánh tên image trong source manifest và release manifest.
4. Ghi lại region bạn dự kiến dùng, kiểm tra quota VM/AKS, loại subscription và các công cụ bạn có: `az`, `git`, `terraform`, `kubectl`, Docker. Không cần cài hết ngay; ghi công cụ còn thiếu.

## Gợi ý

```bash
cd ../microservices-demo
git status -sb
az account show --query '{name:name,state:state}' -o table
command -v az git terraform kubectl docker
```

`command -v` có thể không liệt kê đủ trong mọi shell; kiểm tra từng công cụ riêng. Source manifests cần quy trình build/thay image tương ứng; release manifest có image dựng sẵn. Xem README và Skaffold trước khi dùng. `frontend-external` trong release có thể tạo load balancer, đừng apply toàn bộ khi chưa tính chi phí.

## Đạt / kiểm tra

Người học giải thích được dependency, nguồn image, endpoint, công cụ còn thiếu và ngân sách. Người kiểm tra đọc repo và cấu hình account, không cần số dư hay ID tài khoản. Không thể xác nhận ngân sách cá nhân nếu bạn không cung cấp số đó.

## Câu hỏi

- Vì sao hai Deployment cần hai Service riêng? Vì sao Pod Running chưa chứng minh ứng dụng hoạt động?
- Nếu tạo cluster và quên xóa, các tài nguyên nào có thể còn tính phí?
