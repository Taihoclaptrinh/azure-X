# Lab 09B — Kết nối AKS tới Collector trên host bằng Tailscale

**Thời gian:** 2–3 giờ. **Thứ tự:** sau Lab 05 và 09A, trước phần tích hợp Lab 10; có thể song song với Lab 09. **Mục tiêu:** workload trên AKS gửi được OTLP về host qua đường riêng có kiểm soát. **Chi phí:** operator và proxy chạy Pod trên AKS; xem tài nguyên node và [gói/giới hạn Tailscale](https://tailscale.com/pricing) trước khi bật, bao gồm thiết bị tagged/ephemeral. Không yêu cầu Azure VPN Gateway hoặc public LoadBalancer mới.

## Kiến trúc

```text
AKS: frontend -> Kubernetes Service -> Tailscale egress proxy
                                             | tailnet mã hóa
Host: Tailscale interface -> firewall -> Collector OTLP -> trace backend local
```

Tailnet chỉ là một phần của trust boundary. Service nội bộ và NetworkPolicy hạn chế workload truy cập proxy; tailnet policy chỉ cho identity proxy tới identity host trên cổng OTLP đã chọn. Kiểm tra host firewall và TLS/xác thực của Collector nếu thực hiện được trong phiên bản công cụ; không giả định tailnet tự chứng minh danh tính workload Kubernetes hoặc bảo vệ dữ liệu sau khi tới host.

## Điều kiện trước khi bắt đầu

- AKS và `kubectl` hoạt động, hiểu namespace/context; host có Tailscale chạy được và Docker/Collector local. Có quyền quản lý tailnet policy và cài operator vào cluster. Không gửi OAuth secret, auth key hoặc token vào chat/Git.
- Kiểm tra gói Tailscale, số resource và thời gian chạy; xem CPU/RAM của operator, proxy và Collector. Tài nguyên Azure vẫn tính phí theo cấu hình, dù dùng tailnet.
- Xác định Tailscale chạy trong Windows hay WSL/Linux, địa chỉ Collector bind và đường tới container. Nếu bind localhost, proxy AKS không thể truy cập trực tiếp; chỉ bind interface/địa chỉ cần thiết và giới hạn firewall, tránh bind mọi interface ra Internet.
- Xác định protocol frontend/exporter thật sự dùng (gRPC/HTTP) và cổng; ví dụ OTLP/gRPC thường dùng 4317, nhưng phải xác nhận cấu hình. Dùng dữ liệu giả, không gửi secret hoặc PII.

## Yêu cầu

1. Tạo tailnet cá nhân và kết nối host. Ghi loại thiết bị và Tailscale IP/tên trong ghi chú riêng; không công khai thông tin đăng nhập. Kiểm tra host interface, route, firewall và địa chỉ Collector nghe; giải thích vì sao `localhost` trong Pod không phải host của bạn.
2. Cài Tailscale Kubernetes Operator phiên bản đã chọn theo tài liệu chính thức. Tạo operator credential phạm vi tối thiểu theo hướng dẫn hiện hành; lưu secret an toàn trong Kubernetes và không commit manifest chứa secret. Ghi namespace, service account, quyền operator và owner của tag. Xem RBAC/CRD trước cài; operator cần quyền quản trị một số Kubernetes resources, đây là quyền rộng hơn workload thông thường và phải được ghi nhận.
3. Cấu hình egress Service tới **một host và cổng Collector cụ thể** theo [hướng dẫn Tailscale](https://tailscale.com/docs/kubernetes-operator/egress/access-tailnet-service). Áp dụng tailnet grants/ACL theo identity/tag của proxy đến host:port, không dùng quyền mọi thiết bị → mọi cổng. Thêm Kubernetes NetworkPolicy giới hạn namespace/workload được gọi Service/proxy; kiểm tra DNS, proxy labels và policy CNI hỗ trợ trước khi bật deny.
4. Dùng Collector local và backend đã chuẩn bị ở Lab 09A, cấu hình test receiver không chứa dữ liệu nhạy cảm; xác minh gRPC/HTTP, TLS/certificate và identity khớp hai đầu. Không expose Grafana hoặc OTLP công khai. Dùng debug Pod tin cậy trong namespace được phép gửi OTLP mẫu; xác nhận Collector nhận và backend lưu trace.
5. Negative tests: một thiết bị tailnet không được cấp quyền không tới được host:port; một workload Kubernetes không thuộc policy không kết nối được egress Service; kết nối sai certificate bị từ chối nếu bật TLS. Phân biệt lỗi tailnet policy, network policy, DNS, firewall và TLS. Test chỉ trên tài nguyên lab và xóa debug Pod.
6. Đổi frontend sang Service egress theo Lab 10, tạo request và tìm trace; sau đó tắt host/tunnel, quan sát retry/drop rồi khôi phục. Ghi giới hạn telemetry mất khi host offline. Không cần đưa production traffic qua lab.

## Kiểm tra / troubleshooting

- `kubectl get pods,svc -n <namespace>` và trạng thái operator/proxy; xem endpoints, NetworkPolicy, logs đã lọc secrets.
- Trên host xem trạng thái Tailscale, địa chỉ bind/firewall và log Collector; không in token. Xác định source IP thực tế, vì egress proxy có thể thay đổi địa chỉ mạng nguồn.
- Bằng chứng: policy tag/identity và port, Service đích, TLS, một kết nối được phép, các kết nối bị chặn, trace ID và khoảng thời gian. Thiếu quyền hoặc không thiết lập được đường riêng → CHƯA KIỂM TRA; không thay bằng public endpoint.
- Egress proxy giới hạn truy cập qua tailnet theo identity proxy, còn nhiều Pod có thể dùng chung proxy nếu Kubernetes network không hạn chế; kiểm tra cả hai lớp. Tailscale ACL không thay thế Kubernetes NetworkPolicy.

## Kết thúc và phục hồi

Dừng debug workload, Collector và tunnel khi không học; AKS vẫn có chi phí nếu còn chạy. Hôm sau xác minh host/tailnet, policy, proxy, certificate và Collector trước khi tạo trace. Khi kết thúc lab, gỡ Service/proxy/operator theo hướng dẫn, thu hồi OAuth credential/tag chỉ dành riêng cho lab và kiểm tra device còn lại trong tailnet. Không xóa cấu hình hoặc thiết bị dùng chung.

Tham khảo: [Operator setup](https://tailscale.com/docs/kubernetes-operator/install-operator), [egress access](https://tailscale.com/docs/kubernetes-operator/egress/access-tailnet-service), [Tailscale pricing](https://tailscale.com/pricing), [OTel Collector](https://opentelemetry.io/docs/collector/).
