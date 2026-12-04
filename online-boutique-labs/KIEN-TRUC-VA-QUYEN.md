# Kiến trúc và ma trận quyền — Online Boutique trên Azure

## Mục tiêu và ranh giới

Argo CD chạy trên Kubernetes local của host, không chạy trong AKS. Prometheus, Grafana, Collector và trace backend ưu tiên chạy trên host; luồng AKS gửi telemetry về host cần mạng private hai chiều. GitHub Actions kiểm tra, build và push image lên ACR, rồi đề xuất thay đổi image digest trong Git. Sau review/merge, Argo CD đọc Git và đồng bộ workload vào AKS. Terraform quản lý hạ tầng Azure; GitOps quản lý tài nguyên ứng dụng Kubernetes. Không để Terraform, Argo CD và thao tác thủ công đồng thời sở hữu cùng một tài nguyên. Bootstrap Argo CD và tài nguyên cluster-scope phải có chủ sở hữu được ghi rõ.

```text
GitHub PR -> CI checks/build -> ACR -> PR cập nhật digest -> Git
                                                       -> Argo CD trên local Kubernetes -> AKS API -> workloads
AKS kubelet identity ----------------------------------> ACR pull
Pod service account -> Workload Identity -> Blob/Key Vault
Terraform plan/apply -> Azure resources; backend -> state container riêng
Người học/kiểm tra -> Entra + Azure RBAC / Kubernetes RBAC
```

Baseline lab: resource group riêng, dữ liệu giả, TLS cho endpoint public khi có domain/certificate, secrets không nằm trong Git hoặc log, theo dõi chi phí và dừng/dọn theo tài liệu. Dùng public endpoint được kiểm soát cho lab nếu không có đường quản trị riêng; ghi rõ ngoại lệ và không coi đó là production. Private endpoint, DNS, WAF và HA là bước mở rộng cần thiết kế/giá riêng.

## Identity và quyền dự kiến

Các quyền bên dưới là mục tiêu cần xác nhận theo thao tác, scope và chế độ tài nguyên; không mặc định cấp tất cả. Kiểm tra role trực tiếp, kế thừa, nhóm, deny và conditions khi có quyền xem. Nếu thiếu visibility, kết luận CHƯA KIỂM TRA.

| Principal | Hành động | Scope / quyền đề xuất | Không cấp mặc định |
| --- | --- | --- | --- |
| Người bootstrap | Tạo backend, identity và role assignment | Quyền tạo resource và role assignment theo phạm vi được giao; cấp theo thời gian cần thiết | Owner subscription thường trực |
| Người học | Tạo/sửa tài nguyên lab | Role phù hợp theo từng group/tài nguyên lab; tách quyền cấp role | Quyền quản lý toàn subscription |
| Người kiểm tra | Xem control plane | Reader tại scope lab; bổ sung data-plane hoặc Entra read riêng khi một tiêu chí cần | Quyền đọc secret, quyền ghi tài nguyên |
| Terraform plan | Đọc hạ tầng và state, khóa state | Azure Reader ở scope phù hợp; backend cần data-plane đọc và lease/ghi khi dùng locking; xác minh role thao tác thực tế | Apply, role assignment; quyền state bao hàm khả năng sửa state nên bảo vệ như quyền nhạy cảm |
| Terraform apply | Thay đổi hạ tầng | Quyền quản lý chỉ ở group/tài nguyên lab; quyền state tương ứng; tách bootstrap RBAC | Được tự cấp role cho chính mình, quyền subscription không cần thiết |
| GitHub build | Push image | Quyền push đúng registry/repository theo chế độ RBAC/ABAC của ACR | Kubernetes admin, quyền tạo hạ tầng |
| AKS control plane | Quản lý hạ tầng liên quan cluster | Managed identity và quyền theo tài nguyên mạng/cluster thực tế | Dùng cùng identity của workload |
| AKS kubelet | Pull image | AcrPull với ACR RBAC thông thường hoặc Container Registry Repository Reader với ABAC, scope/điều kiện phù hợp | Push image |
| Ứng dụng | Đọc Blob / secret | Workload Identity riêng, Storage Blob Data Reader tại container và Key Vault Secrets User tại vault lab riêng khi cần | Storage key, quyền ghi Blob, quản trị vault |
| Argo CD | Đọc repo; quản lý workload | Git read-only; AppProject + Kubernetes RBAC giới hạn repo, namespace, loại tài nguyên và thao tác cần thiết | Git write, Azure Owner, cluster-admin thường trực cho application controller |

Argo CD có thể cần các quyền cluster-scope đọc hoặc quyền bootstrap tùy cách cài. AppProject không thay thế Kubernetes RBAC; xác định và kiểm tra quyền thực tế của bản cài, ghi nhận ngoại lệ cần thiết. Không mặc định kết luận cài đặt có namespace isolation hoàn chỉnh.

## Mạng và runtime

- Lab VM có public IP/SSH từ IP cá nhân là ngoại lệ ngắn hạn; ghi người dùng, lý do, thời gian gỡ. Sản xuất nên xem xét đường quản trị riêng, ví dụ Bastion tùy nhu cầu/chi phí.
- AKS API: ưu tiên private khi có đường quản trị riêng; trong lab dùng public endpoint với authorized IP ranges nếu tính năng/cấu hình hỗ trợ. Cần tính IP động, DNS và đường truy cập của người kiểm tra. Entra authentication và Kubernetes RBAC là yêu cầu; không dùng admin credential thường nhật.
- Ingress public duy nhất cho frontend; backend ClusterIP; giới hạn traffic giữa workload bằng network policy được cluster hỗ trợ. Đảm bảo DNS và các dependency cần thiết trước khi deny; test luồng cho phép và bị chặn.
- Từng workload cần resources, probes, image có nguồn rõ ràng; non-root, drop capabilities, seccomp, không privileged và read-only root filesystem khi ứng dụng tương thích. Áp dụng Pod Security admission ở namespace sau khi xác minh các workload cần ngoại lệ.
- Storage tắt anonymous access, HTTPS; Entra identity cho data plane. Key Vault và database dùng ranh giới mạng phù hợp; private endpoint đòi hỏi VNet/DNS và chi phí. Không coi RBAC một mình là private network.

## GitHub và môi trường

- PR từ fork/untrusted không nhận cloud identity/state; chạy fmt/validate không cần cloud ở PR đó. PR nội bộ có quyền plan chỉ theo chính sách phê duyệt và repo đáng tin cậy. `plan` có thể thực thi provider/code và state chứa dữ liệu nhạy cảm.
- OIDC subject giới hạn repo + branch hoặc environment chính xác; protected environment/branch cho apply khi khả dụng. Quyền GitHub job nhỏ nhất, pin actions theo commit SHA, không cấp `pull_request_target` quyền nhạy cảm cho code không tin cậy.
- Scan image/dependency theo công cụ khả dụng; lưu báo cáo và xử lý kết quả. Tag theo commit, triển khai digest để tham chiếu bất biến. Scan không bảo đảm image an toàn tuyệt đối.
- Không để secrets trong Terraform state nếu tránh được; state vẫn có thể chứa secrets. Không lưu plan, state, kubeconfig, Azure CLI cache, tokens vào Git hoặc log.

## Dừng, khôi phục và kiểm tra

Đọc [Tạm dừng và khôi phục](TAM-DUNG-VA-KHOI-PHUC.md). Tách state backend và image khỏi stack tạm thời; destroy không khôi phục dữ liệu runtime. Người kiểm tra ghi PASS/FAIL/CHƯA KIỂM TRA theo yêu cầu, evidence và thời điểm. Role đúng không chứng minh ứng dụng đã dùng identity; Synced không chứng minh dịch vụ hoạt động; một lệnh đọc không chứng minh absence của mọi quyền thừa.

Nguồn: [AKS network security](https://learn.microsoft.com/en-us/azure/aks/network-policy-best-practices), [AKS–ACR](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration), [GitHub OIDC Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect), [Argo CD security](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/), [Terraform Azure backend](https://developer.hashicorp.com/terraform/language/backend/azurerm).

## Giới hạn host

Host ngủ/tắt thì GitOps và observability dừng; workload AKS tiếp tục chạy và có thể tính phí. Local cluster cần route và xác thực gia hạn được tới AKS API; port-forward chỉ đi từ host tới AKS, không tạo đường ngược cho OTLP. Không expose endpoint quản trị/telemetry lên Internet để giải quyết kết nối. Xem Lab 09 và 10.

## Kết nối OTLP bằng Tailscale

[Lab 09B](09b-tailscale.md) thiết kế AKS egress proxy tới host Collector qua tailnet với policy theo identity/port và Kubernetes NetworkPolicy. Operator có quyền riêng cần review; tailnet policy không nhận diện Pod phía sau proxy. Argo CD host → AKS API là đường kết nối riêng, không tự được thiết lập bởi egress proxy.
