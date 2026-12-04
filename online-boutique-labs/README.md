# Online Boutique trên Azure — lộ trình thực hành

Dùng repo `../microservices-demo` làm ứng dụng, xây dần môi trường Azure và tự thực hiện theo yêu cầu. Azure Portal là đường chính cho Lab 01–03; Terraform, GitHub Actions, `kubectl` và CLI dùng ở các lab phù hợp. Đây là các đề bài có gợi ý và tài liệu tham khảo, không phải lời giải từng nút. Bạn có thể gửi lỗi đã che thông tin nhạy cảm để được hướng dẫn.

## Bản đồ

| Lab | Kết quả | Phụ thuộc |
| --- | --- | --- |
| [00](00-chuan-bi.md) | Kiểm tra repo, account, chi phí và lập kế hoạch | Không |
| [01](01-nen-tang.md) | Resource group, tags, budget, RBAC | 00 |
| [02](02-mang-vm.md) | VNet, NSG, VM, cloud-init, HTTP | 01 |
| [03](03-web-storage.md) | Web app mẫu, Blob Storage, identity | 01 |
| [04](04-terraform-github.md) | Terraform state, PR plan, OIDC | 01; 02–03 hữu ích |
| [05](05-aks-acr.md) | AKS + ACR, hai service gRPC | 04 |
| [06](06-ung-dung-ingress.md) | Online Boutique, ingress, probes, HPA | 05; 09 để bàn giao GitOps |
| [07](07-identity-database.md) | Workload Identity, Key Vault, database | 05; 06 hữu ích |
| [08](08-monitoring-su-co.md) | Azure Monitor và troubleshooting | 05–06 |
| [09](09-argocd-gitops.md) | Argo CD trên host và GitOps | 05; học trước phần GitOps của 06 |
| [09A](09a-chuan-bi-observability.md) | Chuẩn bị Collector và trace backend local | Docker host |
| [09B](09b-tailscale.md) | Tailscale kết nối AKS tới host | 05, 09A; trước 10 |
| [10](10-observability-otel.md) | Observability trên host và tracing | 05, 06, 09 |
| [11](11-devsecops.md) | DevSecOps, SBOM và GitOps | 04, 05, 09 |
| [12](12-backup-recovery.md) | Backup và restore database mẫu | 05, 09 |
| [13](13-dr-reliability.md) | DR, business continuity và SLO | 06, 09, 10, 12 |
| [14](14-cloud-security-audit.md) | Cloud security, governance và audit | 01, 04–07 |
| [15](15-dlp-data-governance.md) | DLP với dữ liệu giả; lab riêng | GitHub; AKS tùy chọn |
| [16](16-data-platform.md) | Database, cache và broker; lab riêng | 05, 12 |

## Quy ước

- Chỉ dùng resource group của lab. `MinoShoes` là resource group sẵn có, không dùng hay xóa cho dự án này.
- Đề xuất group `rg-ob-lab` ở region subscription hỗ trợ; đặt tag `project=online-boutique`, `environment=lab`, `owner=student`. Tên Storage, ACR, Key Vault và web app cần duy nhất toàn Azure; tự chọn hậu tố chữ/số.
- Lưu thông số không nhạy cảm trong ghi chú cá nhân: tên group, region, tên tài nguyên, tên branch và resource ID khi cần. Không lưu token, key, kubeconfig hoặc state vào Git. Không gửi secrets vào chat.
- Mỗi lab: đọc tình huống, tự làm requirement, xem gợi ý khi cần; khi xong gửi tên tài nguyên và kết quả cần thiết. Người hướng dẫn kiểm tra bằng Azure CLI/API, `kubectl` và GitHub nếu có quyền; báo PASS, FAIL hoặc CHƯA KIỂM TRA kèm bằng chứng.
- Trước khi tạo từng dịch vụ xem SKU, quota, region và chi phí. Budget là cảnh báo, không tự dừng chi tiêu. Stop VM trong Portal để deallocate khi không dùng; disk và các tài nguyên khác vẫn có thể tính phí. AKS, ACR, public IP, load balancer, monitoring và database có chi phí riêng.
- Dự án dành cho học tập; một số lựa chọn tiết kiệm có giới hạn so với production. Không dùng dữ liệu thật. Kiểm tra quyền kế thừa và chỉ cấp quyền cần thiết tại scope nhỏ nhất phù hợp.

## Dọn dẹp và kiểm tra chi phí

Trước khi xóa: đọc lại subscription, liệt kê tài nguyên, kiểm tra Terraform state, và xem các phụ thuộc. Hủy bằng Terraform đối với tài nguyên do Terraform quản lý theo lab 04; xóa group lab trên Portal khi đã chắc chắn chỉ chứa tài nguyên lab. AKS có thể tạo node resource group riêng: xác minh tài nguyên liên quan đã được dọn sau khi xóa cluster. Xóa các role assignment, app registration và federated credential dành riêng cho lab ở ngoài resource group. Budget ở subscription và state backend cũng có thể tồn tại riêng. Kiểm tra Key Vault soft-delete trước khi quyết định xử lý; không tự động purge. Kiểm tra Cost Management sau khi xóa vì dữ liệu chi phí có thể cập nhật trễ.

## Tài liệu chính thức

- [Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets), [VM cloud-init](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/using-cloud-init)
- [AKS và ACR](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration), [AKS Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview)
- [GitHub OIDC cho Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect), [Azure Monitor containers](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-overview)

## Học nhiều ngày

Trước khi nghỉ hoặc khi dựng lại môi trường, xem [Tạm dừng và khôi phục](TAM-DUNG-VA-KHOI-PHUC.md). Tài liệu phân biệt stop/start với destroy/apply, liệt kê state, image và dữ liệu cần giữ, cùng các bước kiểm tra chi phí và khôi phục.

## Kiến trúc và bảo mật

Đọc [Kiến trúc và ma trận quyền](KIEN-TRUC-VA-QUYEN.md) trước khi tạo hạ tầng hoặc identity. Lộ trình đề xuất: 00–05, 09, 06–08.

## Các nhánh nâng cao sau AKS

Sau 00–05, 09 và 06, làm 09A (Collector local), 09B (Tailscale), 10 (observability), 11 (DevSecOps), 12–14 (backup/DR/security) theo khả năng và thời gian. Lab 15–16 dùng workload mẫu riêng vì Online Boutique không bao phủ đầy đủ DLP hoặc database/broker. Thực hiện từng thành phần, kiểm tra headroom và chi phí trước khi thêm Pod/PVC; dùng dữ liệu giả và dọn tài nguyên sau mỗi buổi.

Argo CD chạy trên Kubernetes local của host; các backend observability chạy local khi khả thi. AKS phải kết nối ngược tới host qua mạng private để gửi OTLP; `kubectl port-forward` không cung cấp đường ngược đó. Xem Lab 09–10 trước khi cài.

Kết nối trace AKS → Collector host dùng phương án [Tailscale Lab 09B](09b-tailscale.md); Argo CD kết nối API AKS là luồng riêng và vẫn cần thiết lập quyền và mạng theo Lab 09.

Kiểm tra từng chặng: báo tên tài nguyên và yêu cầu đã hoàn thành; người hướng dẫn dùng CLI/API/Kubernetes/GitHub phù hợp và báo PASS/FAIL/CHƯA KIỂM TRA kèm bằng chứng. Không yêu cầu script chấm tự động.
