# Lab 02 — Storage account và blob

**Thời gian:** 45–60 phút. **Mục tiêu:** phân biệt account, container, blob và xác thực bằng Entra ID.

## Tình huống

Nhóm cần lưu một tệp báo cáo mẫu trong storage riêng và không cho phép truy cập blob ẩn danh.

## Yêu cầu

- Tạo group `rg-azurelab-02` và Storage account loại StorageV2, Standard, LRS; tên account phải duy nhất toàn Azure.
- Cấu hình account chỉ cho phép HTTPS và tắt truy cập ẩn danh blob ở cấp account.
- Tạo container `reports` với mức truy cập private. Upload một tệp văn bản không nhạy cảm tên `hello.txt` có nội dung `Azure lab 02`.
- Trên Portal dùng xác thực Microsoft Entra ID khi truy cập dữ liệu; nếu bị từ chối, tìm hiểu data-plane RBAC và cấp quyền phù hợp nếu bạn được phép. Không dùng account key để giải quyết bài này.

## Kiểm tra

Gửi tên resource group và storage account. Kiểm tra cấu hình bằng `az storage account show -g <group> -n <account>` và container/blob bằng `az storage container show --account-name <account> --name reports --auth-mode login` và `az storage blob show --account-name <account> --container-name reports --name hello.txt --auth-mode login`. Đọc nội dung cần quyền dữ liệu; thiếu quyền hoặc network restriction sẽ báo không kiểm tra được, không in secret hay key. Sự tồn tại của blob không chứng minh nội dung nếu chưa đọc được.

## Câu hỏi

1. Quyền quản lý storage account khác quyền đọc blob thế nào?
2. Tắt anonymous access ảnh hưởng gì tới URL blob?

## Dọn dẹp

Xóa group sau khi kiểm tra. Xóa blob cũng xóa dữ liệu của bạn; chỉ dùng dữ liệu mẫu. Kiểm tra các tùy chọn soft delete nếu có.
