# Kết thúc buổi học và khôi phục môi trường

Dự án có thể kéo dài nhiều ngày. Chọn cách kết thúc theo thời gian nghỉ, chi phí và dữ liệu cần giữ. Tài liệu này là quy trình lập kế hoạch; kiểm tra tên, subscription, trạng thái và cấu hình thực tế trước khi thực hiện. Không áp dụng cho resource group `MinoShoes` hoặc tài nguyên ngoài lab.

| Lựa chọn | Khi dùng | Điều cần nhớ |
| --- | --- | --- |
| Dừng / khởi động | Học tiếp sớm và muốn giữ trạng thái | AKS stop và VM deallocate giảm compute; disk, ACR, IP, logs và tài nguyên khác có thể vẫn tính phí |
| Destroy / dựng lại | Nghỉ lâu hơn hoặc muốn giảm chi phí tài nguyên lab | Cần code, state, image, dữ liệu và quy trình bootstrap; tạo lại mất thời gian và có thể đổi endpoint |

## Trước khi nghỉ

1. Ghi vào nhật ký lab: bài đang làm, subscription và tên group, region, tài nguyên đang chạy, branch/commit, việc đã hoàn thành và việc tiếp theo. Không ghi token, mật khẩu, secret, kubeconfig hoặc state vào Git.
2. Kiểm tra giá và credit, tài nguyên trong group và các tài nguyên liên quan ngoài group, bao gồm node resource group của AKS, Terraform backend, ACR, DNS và billing/budget. Azure Cost Management có độ trễ; budget alert không tự chặn chi tiêu.
3. Xác định dữ liệu cần giữ: database, persistent volume, blob, secret và image. Chỉ dùng dữ liệu giả trong lab. Nếu có dữ liệu cần giữ, thực hiện backup phù hợp và kiểm tra khả năng khôi phục trước khi xóa; GitOps không khôi phục dữ liệu runtime.
4. Chọn stop/start hoặc destroy dựa trên chi phí thực tế, thời gian tạo lại và điều kiện tài nguyên. Không tự động xóa resource group để dọn nhanh.

## Phương án A — Dừng và tiếp tục hôm sau

### AKS

Kiểm tra cluster có hỗ trợ stop/start và không có thao tác đang chạy. Cluster dùng Node Autoprovisioning không hỗ trợ stop/start; đọc [giới hạn của AKS stop/start](https://learn.microsoft.com/en-us/azure/aks/start-stop-cluster) theo cấu hình cluster. Khi đã xác định đúng group và tên:

```bash
az account show --query '{subscription:name,state:state}' -o table
az aks show --resource-group <group-lab> --name <aks-lab> --query '{name:name,powerState:powerState.code}' -o json
az aks stop --resource-group <group-lab> --name <aks-lab>
az aks show --resource-group <group-lab> --name <aks-lab> --query '{name:name,powerState:powerState.code}' -o json
```

Chờ và xác nhận trạng thái `Stopped`; nếu stop lỗi, đừng giả định compute đã dừng. API Kubernetes không khả dụng khi cluster dừng. Azure vẫn có thể tính phí cho disk, ACR, public IP, load balancer, logs hoặc dịch vụ khác. Cluster stop/start lưu trạng thái trong giới hạn Microsoft quy định; không dùng làm chiến lược backup.

Ngày hôm sau:

```bash
az aks start --resource-group <group-lab> --name <aks-lab>
az aks show --resource-group <group-lab> --name <aks-lab> --query '{name:name,powerState:powerState.code}' -o json
kubectl get nodes
kubectl --context <local-context> get pods -n argocd
kubectl get pods -n online-boutique
```

Chờ node và Pods Ready; khởi động local Kubernetes trên host, kiểm tra Argo CD, kết nối Git/AKS và endpoint. Một số node hoặc ứng dụng có thể cần thời gian khởi động; nếu thiếu kubeconfig hoặc namespace, xem cấu hình thực tế. Không mặc định thao tác start thành công ngay lập tức.

### VM và dịch vụ khác

Với VM, dùng Portal → VM → Stop hoặc `az vm deallocate`, rồi xác minh **VM deallocated**; shutdown từ guest có thể chỉ đưa VM sang stopped/allocated và vẫn tính compute. Disk và một số tài nguyên mạng vẫn có thể tính phí. Hôm sau dùng Portal Start hoặc `az vm start`; public IP có thể thay đổi tùy cấu hình.

```bash
az vm get-instance-view --resource-group <group-lab> --name <vm-lab> --query "instanceView.statuses[?starts_with(code, 'PowerState/')].displayStatus" -o tsv
```

App Service plan, database, Load Testing resource, Log Analytics, ACR và Storage có vòng đời và cách tính phí riêng. Việc dừng AKS/VM không dừng chúng. Xem SKU và phương án tạm dừng hoặc xóa cụ thể trước khi nghỉ.

## Phương án B — Xóa hạ tầng và dựng lại

### Thiết kế cần chuẩn bị trước

- Terraform quản lý hạ tầng lab theo các phạm vi/state rõ ràng. Backend lưu state được bootstrap và giữ tách biệt với stack bị destroy; bảo vệ quyền truy cập, state lock và dữ liệu nhạy cảm. Không commit state hoặc file plan nhạy cảm.
- Giữ source Terraform, phiên bản provider lock file, cấu hình không nhạy cảm, manifest/Helm values, Argo CD Application/AppProject và hướng dẫn bootstrap trong Git. Lưu secrets ở hệ thống phù hợp; không commit secret hoặc state.
- Quyết định **giữ ACR và trả chi phí tồn tại**, hoặc xóa ACR rồi build/push lại image. Ghi tag/digest, build context và phiên bản cần thiết; không giả định ACR còn image sau khi xóa.
- Backup dữ liệu cần giữ và kiểm tra restore. Dữ liệu trong database, persistent disk, blob hoặc Secret được tạo thủ công không tự xuất hiện lại chỉ vì `terraform apply` hoặc Argo CD sync.
- Ghi các tài nguyên ngoài state như app registration, federated credential, role assignment, node resource group và budget; làm rõ tài nguyên nào giữ, tài nguyên nào xóa khi kết thúc dự án.

### Kết thúc buổi

1. Xác nhận Terraform backend và workspace/state đang dùng, subscription và resource group, và backup cần thiết.
2. Xem `terraform plan -destroy`; đọc từng tài nguyên được đề xuất xóa, đặc biệt database, disks, ACR, Key Vault và các tài nguyên dùng chung. Nếu scope sai hoặc có dữ liệu chưa backup, dừng.
3. Chỉ khi đã xác định đúng phạm vi, thực hiện `terraform destroy` trong stack lab. Không xóa backend đang chứa state như một phần của cùng thao tác.
4. Kiểm tra kết quả Terraform và Azure Portal/CLI, kể cả AKS node resource group và tài nguyên tạo ngoài Terraform. Ghi danh sách còn lại và chi phí dự kiến. Key Vault soft delete, public IP, log workspace và storage có vòng đời riêng.

### Bắt đầu buổi sau

1. Đăng nhập, xác nhận subscription, credit, quota và region; kiểm tra backend còn truy cập được.
2. Checkout đúng commit, chạy `terraform init` và `terraform plan`; đọc thay đổi và xác nhận scope trước `apply`. Resource name/IP hoặc quota có thể khác lần trước.
3. Nếu ACR đã bị xóa, build/push lại image theo hướng dẫn và đảm bảo kubelet identity có role phù hợp với chế độ RBAC/ABAC của ACR.
4. Lấy kubeconfig AKS theo cơ chế phù hợp; khởi động hoặc bootstrap Argo CD trên local Kubernetes, đăng ký lại AKS nếu endpoint/CA/identity thay đổi và kết nối Git theo hướng dẫn dự án. Chỉ enable auto-sync/prune theo thiết kế đã hiểu. GitOps sync manifest/Helm; không khôi phục backup hoặc tạo secret ngoài Git thay bạn.
5. Khôi phục dữ liệu đã backup và cấu hình identity/secrets theo yêu cầu, kiểm tra Argo CD `Synced/Healthy`, Pods, ingress, endpoint và chi phí trước khi tiếp tục bài.

## Đầu ra cần báo cho người kiểm tra

Gửi tên resource group/AKS/VM của lab, chế độ đã chọn và trạng thái sau stop/destroy hoặc start/rebuild. Người kiểm tra dùng lệnh chỉ đọc để xác nhận trạng thái và liệt kê tài nguyên còn lại, rồi báo PASS/FAIL/CHƯA KIỂM TRA. Không thể kết luận chi phí bằng 0 chỉ từ trạng thái stop hay danh sách một resource group.

## Tài liệu tham khảo

- [AKS stop/start](https://learn.microsoft.com/en-us/azure/aks/start-stop-cluster)
- [VM power states và billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
- [Azure budget và độ trễ dữ liệu](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Terraform backend Azure Storage](https://developer.hashicorp.com/terraform/language/backend/azurerm)

## Checkpoint dựng lại theo trạng thái hiện tại của bộ lab

Bộ lab hiện là yêu cầu và gợi ý, **chưa có Terraform module, pipeline, Compose hoặc bootstrap Argo CD hoàn chỉnh**. Đừng xóa môi trường với kỳ vọng chỉ một lệnh có thể dựng lại cho tới khi chính bạn đã tạo và diễn tập các artifact dưới đây:

1. Ghi và review đường dẫn/commit Terraform, backend riêng, `.terraform.lock.hcl`, variables không nhạy cảm, lệnh init/plan/apply và bản backup state theo chính sách.
2. Ghi image digest hoặc quy trình build/push lại nếu ACR bị xóa; ghi local Kubernetes bootstrap, phiên bản Argo, Git read credential và **cơ chế AKS credential hết hạn/gia hạn**; kiểm tra AKS API/CA khi cluster tạo mới.
3. Lưu config local Prometheus/Grafana/Collector, nguồn metrics, config Tailscale egress và đường kết nối, nhưng không commit secrets. Ghi vị trí volumes và retention; xác nhận tailnet credentials/policy sau khi proxy tạo lại.
4. Backup dữ liệu mẫu độc lập với cluster, thực hiện restore thử lên đích riêng (Lab 12). Ghi resource scopes và role assignments nằm ngoài state để không bỏ sót.
5. Diễn tập trong môi trường lab: `plan -destroy` → chỉ xóa đúng stack đã chọn → `init/plan/apply` → auth → Argo sync → test app → restore/test data → metrics/trace. Ghi thời gian, chi phí và lỗi. Chỉ đánh dấu sẵn sàng rebuild khi diễn tập thành công; trước đó ưu tiên stop/start nếu cấu hình hỗ trợ và chi phí chấp nhận được.
