# Lab 06 — Online Boutique, Service, Ingress, HPA

**Thời gian:** 2–3 giờ. **Phụ thuộc:** Lab 05. **Chi phí:** nodes, public IP/load balancer/ingress, metrics và các thành phần liên quan.

## Tình huống

Đưa ứng dụng cửa hàng lên AKS, chỉ phơi frontend ra ngoài và kiểm tra hành vi khi scale.

## Yêu cầu

1. Dựa trên README và manifests, lập dependency map của frontend và checkout. Triển khai các service/Redis cần cho chức năng bạn chọn; kiểm tra image và ServiceAccount cho từng service. Giữ `loadgenerator` tắt lúc đầu. Không apply mù toàn bộ release vì `frontend-external` là Service LoadBalancer.
2. Dùng ClusterIP cho backend; frontend truy cập qua Ingress controller/Gateway phù hợp hiện được hỗ trợ, một điểm public ingress, TLS khi có domain và certificate hợp lệ. Ghi rõ nếu lab tạm dùng HTTP công khai: đó là giới hạn lab, không dùng dữ liệu thật. Không tạo đồng thời LB ngoài ý muốn.
3. Kiểm tra trang sản phẩm và một luồng nghiệp vụ phù hợp với dependencies; phân biệt ứng dụng demo với payment thật. Kiểm tra readiness/liveness, resource requests/limits và endpoints.
4. Tạo HPA dựa trên CPU cho một service phù hợp, min 1 max 2, đảm bảo metrics API hoạt động và pod có CPU requests. Quan sát HPA current metrics; chỉ tạo tải nhỏ có kiểm soát và đặt giới hạn chi phí. Không khẳng định scale thành công nếu không có dữ liệu.

## Gợi ý

`kubectl get deploy,pods,svc,ingress -n <namespace>`, `kubectl describe`, `kubectl top`, `kubectl get hpa` giúp kiểm tra. Xem cấu hình frontend env trong release và `redis-cart` cho cart. Chọn ingress dựa trên hỗ trợ thực tế tại thời điểm thực hiện, tránh dựa vào hướng dẫn controller cũ mà chưa kiểm tra vòng đời. Một ingress controller có thể tạo Azure Load Balancer và IP tính phí.

## Kiểm tra

Đọc cluster resources, endpoints, HPA và controller; Azure CLI xác minh load balancer/public IP. Gọi HTTP(S), xác minh đường đi và kết quả ứng dụng. HPA tồn tại không chứng minh đã scale; kiểm tra metrics/event và thời điểm. TLS kiểm tra certificate/hostname nếu cấu hình.

## Câu hỏi / dọn dẹp

- Ingress resource và ingress controller khác nhau thế nào?
- Readiness và liveness có tác dụng gì khi dependency thất bại?

Xóa các resources theo đúng Helm release/manifests đã dùng; kiểm tra LB và public IP được tạo. Giữ cluster chỉ khi tiếp tục lab và theo dõi chi phí.

## Bổ sung bắt buộc — GitOps và kiểm soát traffic

Sau Lab 09, chuyển quyền quản lý ứng dụng sang Argo CD theo kế hoạch bàn giao rõ ràng: Terraform quản lý hạ tầng, Argo CD quản lý workload, một resource không có hai controller cùng quản lý. Frontend chỉ có một đường public ingress; kiểm tra `frontend-external` không tạo thêm LoadBalancer. Hạn chế API/ingress theo thiết kế và bật TLS cho đường public khi có domain/certificate.

Xây NetworkPolicy tối thiểu theo dependency map, bao gồm DNS và traffic gRPC cần thiết; kiểm tra cả kết nối được phép lẫn bị chặn. Không đưa manifest production lên Git khi chưa đánh giá pod security, requests, limits, probes và image digest. HTTP public nếu dùng tạm phải ghi nhận là ngoại lệ, không có dữ liệu thật và có thời hạn dọn.

**Tiêu chí kiểm tra bổ sung:** Argo CD hiển thị đúng commit/digest, không có đường public ngoài thiết kế, network policy có hiệu lực trong CNI hiện dùng, chứng minh traffic và endpoint ứng dụng. `Synced` không đủ chứng minh checkout hoạt động.
