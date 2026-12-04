# Lab 03 — Web app và Blob bằng managed identity

**Thời gian:** 90–150 phút. **Phụ thuộc:** Lab 01. **Chi phí:** App Service plan, Storage, requests; kiểm tra SKU trước khi tạo.

## Tình huống

Bạn cần một web app nhỏ đọc một tệp mẫu trong Blob mà không lưu storage key. Online Boutique hiện không có sẵn chức năng này; bài này dùng ứng dụng mẫu riêng và không giả định frontend repo đã tích hợp Storage.

## Yêu cầu

1. Tạo StorageV2 Standard LRS, HTTPS only, tắt anonymous blob access; container `lab-content` private. Upload `welcome.txt` có nội dung giả.
2. Tạo App Service Linux với runtime và SKU phù hợp. Bật system-assigned managed identity và HTTPS only.
3. Cấp identity role `Storage Blob Data Reader` tại scope container nếu khả dụng. Trên một app mẫu của bạn, dùng Azure Identity và Blob SDK lấy `welcome.txt` bằng managed identity; endpoint trả nội dung mẫu. Không sử dụng access key, connection string hoặc SAS trong source/settings.
4. Kiểm tra endpoint và thử từ chối truy cập anonymous tới blob. Nếu app chưa có source, tự tạo app nhỏ theo tài liệu Azure SDK; lưu source riêng và không thay đổi repo Online Boutique chưa được yêu cầu.

## Gợi ý

Portal → Storage account → Data storage → Containers; App Service → Identity → System assigned; Storage container → Access Control (IAM). Role assignment có thể cần thời gian lan truyền. App sử dụng `DefaultAzureCredential` hoặc managed identity credential phù hợp; kiểm tra phiên bản SDK và runtime. [Hướng dẫn Blob với managed identity](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory).

## Kiểm tra

Đọc resource configuration, identity, role assignment trực tiếp và kế thừa bằng Azure CLI; kiểm tra endpoint HTTP và anonymous access bằng request không mang credential. Quyền role chính xác không chứng minh code thực sự dùng identity: cần xem source/config và chứng cứ chạy. Nếu không có quyền xem source hoặc data plane thì CHƯA KIỂM TRA phần đó.

## Xử lý lỗi / dọn dẹp

403: xem identity, scope, role data plane, network restrictions và thời gian lan truyền. 500: xem logs đã che secrets. Xóa App Service plan, app, storage và role dành riêng khi hết dùng; data mẫu sẽ bị xóa.

## Gợi ý theo cấp độ

- Bắt đầu bằng một app mẫu ngôn ngữ bạn quen có endpoint `/health` và một endpoint đọc `welcome.txt`; thử local trước với dữ liệu giả.
- Tách ba bước: cấp quyền cho identity, cấu hình tên account/container/blob không nhạy cảm, rồi code gọi Blob SDK. Tìm ví dụ [Azure Identity cho Python](https://learn.microsoft.com/en-us/azure/developer/python/sdk/authentication/azure-hosted-apps) hoặc SDK ngôn ngữ bạn chọn. Không cần dùng connection string.
- Nếu 403, xác minh principal ID, role data plane và scope, chờ quyền lan truyền rồi xem network; nếu 500, đọc log đã che secret. Trang default App Service không chứng minh app đã deploy.
