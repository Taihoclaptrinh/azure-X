# Lab 06 — Triển khai Azure bằng Bicep

**Thời gian:** 60–90 phút. **Mục tiêu:** tạo tài nguyên có thể lặp lại và xem deployment history.

## Tình huống

Nhóm muốn tái tạo một storage account mà không phải nhập từng trường trên Portal. Bài này dùng CLI để triển khai vì mục tiêu là thực hành IaC.

## Yêu cầu

- Tạo group `rg-azurelab-06`. Viết file Bicep triển khai một StorageV2 account Standard_LRS trong region của group; tên account là parameter, hợp lệ và duy nhất.
- Tắt blob anonymous access, bật HTTPS only và gắn tag `project=azure-labs` trên storage account.
- Chạy `az deployment group what-if` để xem thay đổi, sau đó `az deployment group create` với deployment name `lab06`. Xem deployment history trên Portal và giải thích sự khác nhau giữa template, parameters và deployment.
- Chạy triển khai lần thứ hai với cùng inputs và quan sát thay đổi. Không dùng secret làm parameter.

Ví dụ khung lệnh (thay tên file và parameter theo file của bạn):

```bash
az deployment group what-if --resource-group rg-azurelab-06 --template-file main.bicep --parameters storageName=<ten-account>
az deployment group create --resource-group rg-azurelab-06 --name lab06 --template-file main.bicep --parameters storageName=<ten-account>
```

## Kiểm tra

Gửi tên group và storage account. Người kiểm tra dùng `az deployment group show -g <group> -n lab06` để kiểm tra provisioning state; `az storage account show -g <group> -n <account>` để kiểm tra SKU, kind, tag, HTTPS và anonymous access. Cần xem file Bicep và kết quả lần chạy thứ hai để xác nhận các yêu cầu về source và tính lặp lại; deployment thành công một lần chưa đủ chứng minh.

## Câu hỏi

1. `what-if` giúp phát hiện điều gì trước triển khai?
2. Vì sao một lần triển khai thành công chưa đảm bảo mọi lần chạy đều không thay đổi?

## Dọn dẹp

Xóa group sau khi kiểm tra và lưu source Bicep ở máy nếu muốn tiếp tục học. Không dùng dữ liệu quan trọng trong account lab.
