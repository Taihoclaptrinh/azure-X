# Lab 09 — Argo CD trên máy host quản lý AKS

**Thời gian:** 3–5 giờ. **Phụ thuộc:** Lab 05, Git repo và AKS; máy host có Docker, local Kubernetes (kind/k3d), kubectl và Helm. Argo CD là ứng dụng Kubernetes: lab dùng một cluster Kubernetes local trên host để chạy server/controller, AKS là cluster đích. Không cài Argo CD trực tiếp thành một tiến trình đơn lẻ.

## Kiến trúc và điều kiện

```text
Host: local Kubernetes -> Argo CD -> Git (read only)
                              -> HTTPS Kubernetes API AKS -> namespace online-boutique
AKS: Online Boutique -> ACR (kubelet identity)
```

Host phải chạy và truy cập được Git cùng API AKS; khi host tắt/sleep, ứng dụng đã triển khai vẫn chạy nhưng không được Argo CD đồng bộ. API AKS private cần VPN/private connectivity và DNS; public API cần authorized IP range cho IP public thực sự của host, không mở toàn Internet. IP động có thể đổi. Các phiên user `kubelogin` hết hạn; môi trường controller cần cơ chế xác thực không tương tác và gia hạn được, không giả định kubeconfig trên host tự dùng được trong container. Chọn và thử cơ chế hỗ trợ cho phiên bản Argo CD/AKS, xác thực Entra phù hợp và executable trong container nếu dùng exec plugin. Không lưu token ngắn hạn cố định để chạy dài hạn.

## Yêu cầu

1. Kiểm tra Docker daemon và tài nguyên trống trên host; tạo cluster local riêng cho lab, ghi tên context `local-ob` và xác nhận khác context AKS. Cài Argo CD bản được hỗ trợ vào namespace `argocd` của **cluster local**, pin phiên bản. UI ClusterIP, truy cập localhost bằng `kubectl port-forward --context local-ob -n argocd svc/argocd-server 8080:443`. Không public UI. Quản lý admin credentials an toàn, không in vào chat/Git; thiết lập phương án xác thực phù hợp trước khi vô hiệu admin.
2. Kết nối Git read-only và đăng ký AKS là external cluster. Trước tiên kiểm tra từ môi trường controller: DNS, TLS certificate, đường mạng tới AKS; cấu hình Entra và RBAC theo cơ chế đã chọn. Tạo principal riêng, không dùng `--admin` thường nhật. Nếu công cụ đăng ký cluster tạo quyền cluster-admin mặc định, rà soát và giảm quyền theo các loại resource/namespace thực sự cần; đừng giả định `AppProject` tự hạn chế Kubernetes RBAC. Thử quyền cho phép và từ chối bằng principal phù hợp. Nếu chưa xác minh được gia hạn token hoặc RBAC, dừng ở CHƯA ĐẠT.
3. Tạo AppProject giới hạn Git repo, đích AKS, namespace `online-boutique` và kinds cần dùng. Application ở **local cluster** trỏ manifests/Helm trong Git tới AKS (không dùng `https://kubernetes.default.svc` làm đích vì đó là local cluster). Tự kiểm tra server API, CA và destination trước sync.
4. Sync thủ công productcatalogservice và recommendationservice, kiểm tra revision/digest, rollout và gRPC trong AKS. Tạo PR thay annotation, merge, xem OutOfSync rồi sync. Học auto-sync/self-heal sau; prune có thể xóa tài nguyên, chỉ thử với tài nguyên giả đã rõ scope.
5. Build/push qua GitHub Actions và PR cập nhật digest; Argo CD chỉ đọc Git. Tắt host tạm thời, quan sát AKS vẫn chạy nhưng không sync; bật lại host, kiểm tra controller, credentials và sync. Không kết luận HA/production từ mô hình này.

## Gợi ý / kiểm tra

Xem [Argo CD cluster management](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#clusters), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/) và [AKS identity](https://learn.microsoft.com/en-us/azure/aks/managed-azure-ad). Kiểm tra `kubectl config get-contexts`, `kubectl --context local-ob get pods -n argocd`, `kubectl --context <aks-context> get pods -n online-boutique`. Các tên context là ví dụ, xác nhận trước khi dùng. Đọc application destination, phiên bản, repo, role trực tiếp/kế thừa và bằng chứng refresh auth; test sync, gRPC và hành vi host offline. Thiếu kết nối/credential là CHƯA KIỂM TRA, không dùng token public hoặc quyền rộng để lách.

## Kết thúc buổi

Giữ cấu hình local cluster, Application/AppProject và manifests ở Git không có secrets; backup credential bằng phương thức an toàn riêng nếu cần. Hôm sau khởi động local cluster, kiểm tra Git/API reachability, auth và controller trước khi start/sync ứng dụng. Recreate AKS có thể đổi API endpoint, CA và identity: đăng ký lại và rà soát quyền. Xóa local cluster hay Application cascade chỉ sau khi xem tác động tới AKS. Azure vẫn tính phí AKS/ACR khi host tắt.

## Đường thực hành xác thực theo hai mức

**Checkpoint A — học có giám sát, không tự gia hạn:** tạo service account riêng trong namespace `online-boutique` của AKS và Role/RoleBinding chỉ gồm các verbs/kinds mà Application quản lý; ghi lại các quyền đọc cluster-scope mà Argo phiên bản bạn chọn thật sự cần và không mở rộng mù quáng. Dùng token ngắn hạn có expiry/audience phù hợp thông qua TokenRequest; lưu tạm dưới dạng cluster credential secret của Argo trong local cluster theo tài liệu Argo, bảo vệ quyền đọc secret. Không commit, in token hoặc dùng credential `--admin`. Khi hết hạn, đồng bộ sẽ lỗi: bạn phải cấp lại bằng thao tác có quyền và cập nhật credential. Nếu không thể giới hạn đúng quyền hoặc token không hoạt động với API, dừng và báo lại. Đây là lab tạm thời; Argo có thể cần discovery/read bổ sung, cần kiểm tra thay vì mặc định hoạt động.

**Checkpoint B — xác thực không tương tác tự gia hạn:** đánh giá `argocd-k8s-auth` Azure / `kubelogin` workload identity theo [Argo CD declarative cluster setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/) và [AKS kubelogin](https://learn.microsoft.com/en-us/azure/aks/kubelogin-authentication). Local kind không tự có issuer OIDC công khai tin cậy với Entra hoặc webhook như AKS: cần issuer/token federation phù hợp, TLS/DNS truy cập được từ Entra, audience/subject và token rotation, cùng executable trong controller/server nếu cấu hình yêu cầu. Chỉ chọn sau khi chứng minh được các điều kiện; không xem OIDC local là mặc định có sẵn. Nếu chưa khả thi, giữ checkpoint A cho buổi học hoặc báo CHƯA KIỂM TRA thay vì thêm client secret dài hạn.

**Bằng chứng:** sau khi thêm cluster, xác nhận context/API là AKS, role cho phép sync workload trong namespace lab và bị từ chối thao tác ngoài phạm vi; test token hết hạn/renew, sync sau khi gia hạn. Đọc logs không in token. Không đủ quyền test hoặc chưa kiểm tra renewal → CHƯA KIỂM TRA tự động lâu dài.
