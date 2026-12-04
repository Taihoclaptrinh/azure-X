# Lab 05 — AKS, ACR và hai service gRPC

**Thời gian:** 2–3 giờ. **Phụ thuộc:** Lab 04, Docker, Terraform, kubectl, quyền tạo AKS và ACR; kiểm tra quota/region. **Chi phí:** node VM, disk, ACR, mạng và logs dù chọn AKS Free tier.

## Tình huống

Triển khai từng service lên cluster và xác nhận kết nối nội bộ trước khi mở ứng dụng ra Internet.

## Yêu cầu

1. Ước lượng requests từ manifest, chọn node count/size có thể chạy workload và system pods; không giả định SKU nhỏ nhất đủ. Tạo AKS bằng Terraform, node pool và identity phù hợp. Ghi tên cluster, resource group và node resource group. Không bật thành phần tính phí mà chưa xem estimate.
2. Build image `productcatalogservice` và `recommendationservice` từ source repo, tag theo version/commit, push lên ACR với identity có quyền push riêng. Dùng kubelet managed identity và role kéo image tương ứng chế độ RBAC/ABAC của ACR; không bật admin user hoặc lưu registry password trong manifest.
3. Tạo namespace lab, triển khai hai Deployment, ClusterIP Service và ServiceAccount; điều chỉnh image đến ACR và giữ probes/security context từ repo nếu phù hợp. Recommendation phải trỏ `productcatalogservice:3550`. Không sửa checkout gốc chưa được commit; tạo manifests/overlay riêng.
4. Kiểm tra rollout, pod readiness, service endpoints, logs và gRPC bằng công cụ phù hợp với proto. Không coi `curl` HTTP vào cổng gRPC là kiểm tra chức năng. Nếu dùng debug pod, dùng image đáng tin cậy và xóa sau khi thử.
5. Thực hành cố ý cấu hình sai image tag trên branch/manifest của lab, quan sát `ImagePullBackOff`, sửa và khôi phục readiness. Không xóa log hay tài nguyên ngoài lab.

## Gợi ý

Đọc `src/productcatalogservice`, `src/recommendationservice`, `protos/demo.proto`, `kubernetes-manifests/*` và `release/kubernetes-manifests.yaml`. Kiểm tra Dockerfile, build context và kiến trúc node trước build. Microsoft mô tả [AKS–ACR integration](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration); ABAC-enabled ACR dùng role repository reader, không dùng attach-acr thông thường. Truy cập API AKS và kubeconfig chỉ trên máy tin cậy, không commit kubeconfig.

## Kiểm tra

Azure CLI đọc AKS, ACR, kubelet identity và RBAC; `kubectl` đọc namespace, deployments, pods, services, endpoints, events và rollout. Xác nhận kết quả gRPC hoặc log phù hợp; kiểm tra image digest/tag và nguồn registry. Không đủ kubeconfig hoặc quyền Kubernetes → CHƯA KIỂM TRA phần cluster. Không thể chứng minh từng bước sửa lỗi chỉ qua trạng thái cuối; giữ event/log làm bằng chứng.

## Câu hỏi / dọn dẹp

- Kubelet identity kéo image khác identity ứng dụng truy cập Blob thế nào?
- Vì sao readiness thành công không chứng minh mọi dependency và luồng nghiệp vụ hoạt động?

Khi nghỉ, xem khả năng stop cluster theo tài liệu AKS và các giới hạn; disk/registry/network vẫn có thể tính phí. Kết thúc dự án, destroy cluster từ đúng Terraform state và kiểm tra node resource group.

## Bổ sung bắt buộc — quản trị và cô lập

Thiết kế AKS API trước khi tạo: private endpoint nếu có đường quản trị riêng; nếu dùng public trong lab, giới hạn authorized IP ranges khi cấu hình hỗ trợ, ghi IP quản trị và cách xử lý IP thay đổi. Bật Entra authentication và chọn mô hình Kubernetes/Azure RBAC; tạo principal kiểm tra có quyền đọc namespace lab thay vì dùng cluster-admin thường xuyên. Xem quyền hiện hành bằng `kubectl auth can-i` với identity thích hợp; không dùng impersonation trừ khi được phép.

Chọn network plugin/policy hỗ trợ Kubernetes NetworkPolicy, xác định namespace, DNS, egress và traffic gRPC cần thiết trước khi thiết lập. Kiểm tra Pod Security admission và security context phù hợp từng service; không bật chính sách chặn toàn bộ khi chưa chứng minh luồng cần thiết. Tách quyền AKS control plane, kubelet pull, image push và workload.

**Tiêu chí kiểm tra bổ sung:** xem API access, Entra/RBAC, role kubelet và registry mode; xác nhận principal kiểm tra không ghi workload theo quyền đã cấp, xem quyền kế thừa; kiểm tra effective policy bằng traffic thử hợp lệ và bị chặn. Nếu thiếu quyền hoặc không thể xác minh từ vị trí mạng của người kiểm tra, đánh dấu CHƯA KIỂM TRA.
