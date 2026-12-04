# Lab 07 — Workload Identity, Key Vault và database

**Thời gian:** 2–3 giờ. **Phụ thuộc:** AKS Lab 05; role assignment và federated credential cần quyền phù hợp. **Chi phí:** Key Vault, database, private DNS/network tùy chọn.

## Tình huống

Cho một workload Kubernetes truy cập Azure theo identity riêng và khảo sát cách tích hợp database thật.

## Yêu cầu

1. Bật AKS OIDC issuer và Workload Identity; tạo user-assigned identity và federated credential khớp issuer, namespace và Kubernetes ServiceAccount. Gắn ServiceAccount và label cần thiết cho workload. Không tạo service principal client secret cho Pod.
2. Tạo Key Vault riêng cho lab, RBAC model; tạo secret **giả**. Cấp workload identity quyền đọc cần thiết ở scope vault dành riêng cho lab, xem cả quyền kế thừa. Dùng một workload demo/ứng dụng đã có code Azure SDK để đọc secret; không in nội dung ra logs, HTTP hoặc terminal. Xác minh thành công bằng trạng thái hoặc marker không chứa secret.
3. Tùy chọn sau khi xem phí: tạo Azure Database theo hỗ trợ subscription, hạn chế mạng và xác thực phù hợp. Nếu thiết kế private endpoint/VNet integration, tạo và kiểm tra private DNS/network liên quan. Kết nối ứng dụng demo và kiểm tra dữ liệu giả. Online Boutique gốc dùng Redis cho cart; không giả định nó đã hỗ trợ database Azure SQL/PostgreSQL mà chưa sửa hoặc chọn ứng dụng tương thích.
4. Ghi vai trò Workload Identity và Key Vault CSI: có thể dùng SDK qua Workload Identity hoặc CSI để mount; chỉ chọn một luồng và kiểm chứng thực tế. Không dùng secret thật trong bài.

## Gợi ý

[AKS Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview) giải thích mapping service account và federated credential; kiểm tra issuer/subject/audience, service account annotation, pod label và role. 403 cần kiểm tra cả RBAC, network và thời gian lan truyền. Private endpoint không tự cấu hình DNS đúng cho mọi mạng.

## Kiểm tra

Azure CLI/API đọc issuer, identity, federated credential, vault, networking và role; Kubernetes kiểm tra service account, pod spec và status. Xác nhận marker thành công mà không đọc secret. Database: kiểm tra network/DNS và kết quả truy vấn dữ liệu giả nếu có quyền. Cấu hình identity không chứng minh workload đã dùng identity nếu thiếu bằng chứng runtime.

## Dọn dẹp

Xóa workload, role assignment và federated credential riêng; xóa database và các private endpoint/DNS khi hết dùng, xác nhận không chia sẻ. Key Vault có soft delete/purge protection; không purge tự động.

## Bổ sung bắt buộc — ranh giới identity

Ghi bảng mapping namespace + Kubernetes ServiceAccount -> federated credential subject/audience -> user-assigned identity -> role + scope. Một workload dùng identity riêng theo nhu cầu; không dùng kubelet identity để đọc secret. Kiểm tra role kế thừa; vault lab chỉ chứa secret giả. Cấp `Key Vault Secrets User` ở vault scope cho phép đọc tất cả secret trong vault đó, nên dùng vault riêng và ghi nhận phạm vi; nếu cần phân tách sâu hơn, thiết kế scope/role và kiểm chứng theo tài liệu Azure.

Kiểm tra đường truy cập và DNS của vault/database: RBAC không biến public endpoint thành private. Nếu dùng private endpoint, kiểm tra DNS từ workload, route và public access theo chính sách. Chứng minh thao tác thành công bằng marker không lộ secret, và một identity không được cấp quyền bị từ chối; tách lỗi network với lỗi authorization.
