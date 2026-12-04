# Dự án thực hành: Azure Lab Store

Xây dựng một ứng dụng cửa hàng mẫu và vận hành từng phần trên Azure. Bạn thao tác trên Portal là chính; Bicep và GitHub Actions dùng file và CLI. Tài liệu này là **thiết kế và tiêu chí bảo mật cho dự án**, chưa phải bộ đề chi tiết hoàn chỉnh hoặc ứng dụng đã triển khai. Các lab 01–10 là bài độc lập, chưa nên coi chúng đã đáp ứng toàn bộ tiêu chí dưới đây.

## Kiến trúc mục tiêu

Người dùng → HTTPS → App Service → App Configuration, Key Vault và Storage. App Service dùng managed identity. GitHub Actions triển khai qua OIDC bằng identity triển khai riêng. Azure Monitor quan sát ứng dụng; Azure Load Testing chỉ chạy với endpoint của bạn. Bicep quản lý hạ tầng sau khi đã hiểu các tài nguyên trên Portal.

Dùng dữ liệu giả, resource group dành riêng cho lab và budget/alert theo dõi chi phí. Budget alert không phải công tắc tự động ngừng chi tiêu. Kiểm tra SKU, quota, phí và khả năng của subscription trước mỗi chặng. Không thiết kế hệ thống này để chứa dữ liệu thật.

## Các chặng và tiêu chí hoàn thành

1. **Nền tảng:** resource group, tags, budget alert; nhận diện subscription và scope. Xác nhận tài nguyên thuộc group riêng và thiết lập cảnh báo chi phí. Lab 01 tham khảo; lock phải được gỡ trước khi dọn dẹp.
2. **Ứng dụng:** triển khai ứng dụng mẫu lên App Service; HTTPS only, endpoint health, không hiển thị dữ liệu nhạy cảm hoặc stack trace cho khách. Kiểm tra endpoint và cấu hình TLS, runtime, HTTPS trên Azure; xem logs không chứa secret.
3. **Dữ liệu và cấu hình:** Storage chứa tệp giả; tắt anonymous blob access, HTTPS only; app dùng Entra ID và managed identity để đọc dữ liệu. App Configuration chứa feature flag thay đổi một chức năng hiển thị; ứng dụng đọc flag bằng identity. Kiểm tra cả cấu hình lẫn hành vi bật/tắt và dữ liệu trả về; xác nhận truy cập ẩn danh blob bị từ chối khi có thể.
4. **Key Vault:** dùng một secret giả để thực hành khi thật sự cần credential cho dịch vụ chưa hỗ trợ Entra ID; không đưa secret vào code, logs hoặc HTTP response. App dùng Key Vault reference qua managed identity. Kiểm tra role, scope và trạng thái resolve, không đọc giá trị secret. Trường hợp chỉ cần cấu hình thông thường thì dùng App Configuration.
5. **Quan sát và tải:** cấu hình Application Insights/Azure Monitor, kiểm tra logs, metrics và alert; giới hạn log không chứa dữ liệu nhạy cảm và chọn retention có cân nhắc chi phí. Chạy test tải nhỏ trên endpoint của bạn; xem trạng thái run, lỗi và độ trễ; không suy ra năng lực tối đa từ test nhỏ.
6. **IaC:** tái tạo các tài nguyên phù hợp bằng Bicep, xem what-if trước triển khai; không ghi secret vào template, parameters hay output. Xác nhận deployment và trạng thái thực tế. Không tự ý xóa tài nguyên hiện hữu khi đưa vào IaC.
7. **CI/CD:** GitHub Actions build và deploy qua OIDC, federated credential giới hạn repository và branch hoặc environment. Workflow yêu cầu quyền GitHub tối thiểu, tách identity deploy và identity runtime. Kiểm tra workflow/run, RBAC và phiên bản đang chạy. Pin action theo commit SHA đầy đủ và xem xét cập nhật định kỳ.
8. **Mở rộng:** chuyển ứng dụng sang Container Apps khi cần so sánh. Thiết kế identity, ingress, secrets và observability riêng cho môi trường đó; chỉ tạo khi kiểm tra chi phí và quota.

## Ma trận quyền dự kiến

| Chủ thể | Nhu cầu | Quyền / scope dự kiến |
|---|---|---|
| App Service managed identity | Đọc blob mẫu | Storage Blob Data Reader trên container nếu phù hợp và được hỗ trợ; không cấp write |
| App Service managed identity | Đọc cấu hình và flag | App Configuration Data Reader trên store |
| App Service managed identity | Đọc secret cần thiết | Key Vault Secrets User trên vault dành riêng cho lab; kiểm tra các secret khác trước khi cấp vì role này đọc được secrets trong scope |
| GitHub deploy identity | Triển khai app | Xem xét Websites Contributor tại scope web app cho luồng deploy cụ thể; kiểm tra quyền thực tế, có thể cần quyền khác cho bước build/deploy, không mặc định cấp Contributor ở subscription |
| Người kiểm tra | Đọc cấu hình và bằng chứng | Reader tại scope tài nguyên/group cần kiểm tra; một số thông tin data plane, role assignment hoặc Entra cần quyền đọc bổ sung riêng. Không cần quyền đọc giá trị secret |
| Người thiết lập | Tạo tài nguyên và role assignment | Quyền quản lý phù hợp tại scope lab; quyền cấp role là quyền nhạy cảm, cấp riêng và chỉ khi cần. Không dùng identity deploy để cấp quyền cho chính nó |

Cấp role tối thiểu cho từng tác vụ, xem các role kế thừa từ subscription/group và xóa quyền tạm khi xong. Reader trên control plane không tự cấp quyền đọc blob hoặc các dữ liệu khác. Scope thực tế và quyền chính xác phụ thuộc tác vụ; nếu không đủ quyền, dừng và điều tra thay vì cấp Owner.

## Kiểm tra bảo mật

- Kiểm tra identity và role assignment trực tiếp trên từng tài nguyên **và scope kế thừa**; không kết luận least privilege chỉ vì có một role đúng.
- Kiểm tra HTTPS, public access và các quyền data plane. Truy cập Key Vault và Storage qua managed identity; public endpoint với RBAC vẫn có bề mặt mạng công khai. Private endpoint/network isolation là bước nâng cao cần VNet, DNS và chi phí riêng; không khẳng định lab mặc định đạt tiêu chuẩn production.
- Xác minh flag thay đổi hành vi ứng dụng, Key Vault reference resolve và app không xuất secret. Kiểm tra không có secret trong repo hoặc log mà không in nội dung nhạy cảm vào báo cáo.
- Với OIDC, xác nhận issuer, audience và subject giới hạn đúng repo/ref hoặc environment, không có client secret dài hạn và xem xét protections của branch/environment. Xác nhận workflow run thực sự deploy phiên bản quan sát được.
- Báo PASS, FAIL hoặc CHƯA KIỂM TRA cho từng tiêu chí. Không coi lỗi thiếu quyền là FAIL của tài nguyên. Chỉ kiểm tra khi có phiên Azure/GitHub phù hợp; không yêu cầu gửi credentials vào chat.

## Tài liệu tham khảo

- [App Service Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references)
- [Managed identity với App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-integrate-azure-managed-service-identity)
- [OIDC từ GitHub đến Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)
- [Danh sách AZ-400 labs](https://msfthub.com/certs/labs/azure/az-400/)

## Dọn dẹp

Sau khi hoàn thành, kiểm tra tên subscription, scope và danh sách tài nguyên trước khi xóa resource group lab. Kiểm tra tài nguyên nằm ngoài group, app registration, federated credential, role assignment, GitHub secrets/variables và soft-deleted vault riêng; chỉ xóa những thứ tạo cho lab và không còn được dùng. Không tự động purge vault.
