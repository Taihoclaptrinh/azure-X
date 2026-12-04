# Lab 04 — Terraform, remote state và GitHub Actions

**Thời gian:** 2–3 giờ. **Phụ thuộc:** Lab 01, GitHub repo của bạn; các bài Portal giúp hiểu tài nguyên. **Chi phí:** storage state, ACR và tài nguyên bạn tạo; xem estimate trước apply.

## Tình huống

Nhóm cần mô tả hạ tầng có thể lặp lại, review thay đổi trước khi triển khai, dùng OIDC thay cho client secret dài hạn.

## Yêu cầu

1. Tạo state storage và private container riêng, bật HTTPS, tắt anonymous access. Ghi cách bootstrap backend và vòng đời của nó. State có thể chứa bí mật: không commit state, plan có dữ liệu nhạy cảm, `.terraform/`, credentials hay kubeconfig.
2. Tạo Terraform code trong workspace/repo riêng cho Azure; tạo group hạ tầng riêng, VNet/subnets và ACR. Dùng variables/output cần thiết, versions của Terraform/provider có kiểm soát. Không quản lý cùng resource đồng thời bằng hai state.
3. Chạy `terraform fmt -check`, `init`, `validate`, `plan`; xem plan, apply sau khi hiểu thay đổi, chạy plan lại và giải thích drift/no changes. Remote backend dùng Microsoft Entra ID/OIDC nếu hỗ trợ môi trường, không hardcode access key.
4. GitHub Actions: pull request chạy fmt, validate, plan; merge vào main mới có thể apply. Dùng environment có approval nếu khả dụng; giới hạn OIDC subject theo repo và ref/environment. Không cho untrusted fork PR dùng quyền Azure nhạy cảm. Quyền đọc state thường rộng hơn read-only vì state nhạy cảm; bảo vệ plan output/artifact.
5. Tách identity PR và apply khi quyền yêu cầu khác nhau; apply chỉ có quyền cần cho tài nguyên và không cấp quyền tự sửa role assignment. Nếu chưa đủ quyền, mô tả chỗ cần người quản trị thay vì cấp Owner.

## Gợi ý

[Terraform azurerm backend](https://developer.hashicorp.com/terraform/language/backend/azurerm) mô tả backend và Entra/OIDC; [Azure OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) mô tả federated identity. Xác nhận credential mode và quyền blob data plane cho backend, lock state, scope và branch protection. Không chạy apply trên PR.

## Kiểm tra

Xem code, backend cấu hình không lộ bí mật, plan, state access và role; trên GitHub đối chiếu workflow trigger, `permissions`, federated subject và run PR/main. Nếu không có quyền repo, xác nhận Azure resource riêng và đánh dấu GitHub CHƯA KIỂM TRA. Azure CLI xác minh kết quả tài nguyên, không chứng minh chúng được tạo bởi đúng workflow.

## Dọn dẹp

Đọc plan destroy trước; destroy tài nguyên do state quản lý. Giữ backend đến khi state đã được xử lý an toàn; kiểm tra lock và bản backup theo chính sách, sau đó xóa backend nếu tạo riêng cho lab. Dọn app registration, federated credential và role assignment ngoài group.

## Bổ sung bắt buộc — identity, state và PR

Trước khi làm, hoàn thành [ma trận quyền](KIEN-TRUC-VA-QUYEN.md) cho principal thực tế: bootstrap, plan, apply và build. Với backend ghi rõ group/account/container, owner, OIDC/Entra, role data plane và lock. Xác nhận backup/restore trước khi dùng dữ liệu cần giữ; cân nhắc tắt Shared Key sau khi xác nhận mọi công cụ dùng Entra. Với `plan` có locking, chỉ cấp Azure control-plane Reader không đủ cho state lease; quyền backend là quyền nhạy cảm và phải kiểm tra riêng.

PR không tin cậy chỉ chạy kiểm tra offline; không cấp OIDC hay state. PR nội bộ chỉ được plan khi đã xem xét code và chính sách repo; output/plan có thể chứa secrets. Phân biệt rõ plan chạy ở đâu, ai duyệt, quyền `id-token`, và `apply` chỉ xảy ra sau merge với environment/approval khi tính năng khả dụng. Pin actions theo SHA; test phân quyền và không dùng `pull_request_target` để chạy code PR với credentials.

**Tiêu chí kiểm tra bổ sung:** đối chiếu federated subject, role và scope kế thừa; chứng minh state locking, quyền backend và PR ngoài luồng không nhận credentials; kiểm tra plan không apply và workflow apply chỉ chạy đúng điều kiện. Không có quyền GitHub/backend là CHƯA KIỂM TRA.

## Gợi ý theo cấp độ

- Vẽ hai lớp: backend bootstrap riêng và stack lab. Tạo backend bằng Portal trước khi cấu hình Terraform backend; ghi container, quyền Entra và vòng đời. Không đặt backend bên trong stack sẽ destroy.
- Trước tiên viết Terraform chỉ cho resource group và VNet trong stack mới; sau khi hiểu `plan` mới thêm ACR. Nếu resource đã được tạo thủ công, chọn import có kiểm tra hoặc tạo group mới, không khai báo trùng rồi apply mù.
- Chạy `fmt`/`validate` offline trong PR trước khi thêm OIDC plan. Đối chiếu repo, ref/environment và audience trong federated credential; lập identity plan/apply riêng rồi kiểm tra quyền backend/state lock. Không gửi state, plan hoặc token vào chat.
