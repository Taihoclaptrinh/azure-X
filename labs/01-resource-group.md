# Lab 01 — Resource group, tags và resource lock

**Thời gian:** 30–45 phút. **Mục tiêu:** hiểu phạm vi resource group, metadata và khóa bảo vệ.

## Tình huống

Bạn chuẩn bị một không gian riêng cho dự án học tập. Nhóm cần nhận diện chi phí theo dự án và hạn chế xóa nhầm resource group.

## Yêu cầu

- Tạo resource group `rg-azurelab-01` trong subscription Students, chọn một region được phép.
- Đặt tags trên resource group: `project=azure-labs`, `environment=lab`, `owner=student`.
- Tạo lock loại **CanNotDelete** trên chính resource group, tên `protect-lab`.
- Quan sát trên Portal resource group, tags và lock. Giải thích vì sao lock không thay thế phân quyền RBAC.

## Kiểm tra

Gửi tên resource group và cho biết đã hoàn thành. Người kiểm tra dùng `az group show -n rg-azurelab-01` và `az lock list --resource-group rg-azurelab-01`; xác nhận đúng subscription, tags và scope của lock. Không xem được lock vì thiếu quyền sẽ được báo riêng.

## Câu hỏi

1. Tag ở resource group có tự xuất hiện trên mọi tài nguyên bên trong không?
2. Lock CanNotDelete cho phép sửa tài nguyên không? Điều gì xảy ra khi xóa group?

## Dọn dẹp

Trên Portal xóa lock trước, sau đó kiểm tra đúng group rồi xóa group. Nếu tiếp tục các lab, mỗi bài vẫn dùng group riêng.
