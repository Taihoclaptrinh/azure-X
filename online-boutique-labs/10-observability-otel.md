# Lab 10 — Observability trên host kết nối AKS

**Thời gian:** 3–5 giờ. **Phụ thuộc:** Lab 05, 06, 09, 09B; Docker host, Online Boutique trên AKS. **Chi phí:** tài nguyên host, AKS và đường truyền; Azure PVC, public endpoint hoặc backend managed nếu chọn có thể tính phí. Chạy từng thành phần theo khả năng máy.

## Kiến trúc và điều kiện mạng

```text
Host: Prometheus -> pull qua localhost port-forward/API -> metrics AKS
Host: Grafana -> Prometheus + trace backend local
AKS app -> OTLP -> Collector local -> trace backend local
```

Luồng metrics local → AKS có thể dùng `kubectl port-forward`, chỉ bind localhost và cần phiên tiếp tục chạy; port-forward không tự khám phá mọi Pod và chấm dứt khi Pod được chọn biến mất. Với node/pod metrics, cần nguồn metrics thực tế và quyền truy cập phù hợp; metrics-server/kubectl top không tự cung cấp Prometheus scrape endpoint có cùng ý nghĩa. Chọn từng target và chứng minh dữ liệu thay vì giả định.

Luồng traces đi theo chiều **AKS → host**: `kubectl port-forward` không làm AKS gọi được localhost của máy bạn. Dùng Tailscale egress proxy và tailnet policy theo [Lab 09B](09b-tailscale.md) làm đường private tới endpoint OTLP host, định tuyến/DNS, firewall, TLS và xác thực phù hợp. Không mở OTLP công khai để thử. Nếu chưa có kết nối private, dừng tiêu chí end-to-end, chạy thử Collector/backend bằng một ứng dụng trên host và ghi CHƯA KIỂM TRA trace từ AKS; có thể dùng một Collector trong AKS làm gateway tạm khi đã thiết kế đường truyền an toàn, nhưng Pod đó vẫn cần tài nguyên Azure.

## Yêu cầu

1. Lập bảng telemetry: source, protocol, chiều kết nối, nơi lưu, identity, retention, ước lượng host/chi phí và giới hạn host offline. Dữ liệu giả, không thu secret/PII. Kiểm tra CPU/RAM/disk trống trước; tắt khi nghỉ.
2. Chạy Prometheus và Grafana trên host bằng Docker Compose hoặc local Kubernetes, pin phiên bản; UI bind localhost, không tạo public IP Azure. Chọn target có metrics thật trong AKS, truy cập qua forward có giới hạn và có xác thực cần thiết. Dashboard tối thiểu: target up, một metric workload thực có ý nghĩa, và Pod restarts/CPU/memory khi có nguồn metrics phù hợp. Ghi PromQL, units, thời gian. Retention ngắn và giới hạn dung lượng; local volume không phải backup.
3. Chạy OTel Collector và trace backend nhỏ trên host (Docker/cluster local). Xem `src/frontend/main.go`: điều kiện tracing, địa chỉ collector thực tế, protocol và sampler. Sau khi có kết nối private AKS→host, cấu hình exporter và Collector xử lý trace; test request, xác nhận trace ID và parent/child spans qua service. Nếu backend không instrument thì bổ sung trên branch lab hoặc ghi rõ chỉ có frontend span. Collector không tự instrument ứng dụng.
4. Tạo alert dựa trên tín hiệu có thật, cố tình sai endpoint collector hoặc ngừng forward, quan sát và khôi phục; phân biệt ứng dụng lỗi với đường telemetry lỗi. Nếu thêm Loki, chạy local sau khi kiểm tra resource, hạn chế retention và nhãn high cardinality. Không in telemetry nhạy cảm.
5. Tắt máy host trong một khoảng ngắn, quan sát mất telemetry hoặc queue/drop tùy cấu hình; bật lại và ghi recovery. Không khẳng định dữ liệu mất đã tự được bù.

## Kiểm tra

Gửi cấu hình không chứa secrets, Git revision, target, query và thời điểm request. Kiểm tra local container/pod, bind address, route, role API, config protocol và bằng chứng dashboard/traces; xác nhận cùng trace ID/parent-child mới gọi là distributed trace. Nếu không có tunnel private hoặc không truy cập được host, CHƯA KIỂM TRA end-to-end. Azure CLI không đủ chứng minh telemetry; cần bằng chứng local và Kubernetes.

## Dọn dẹp

Dừng containers/forward/tunnel và bảo vệ local volumes. Nếu có agent/collector trên AKS, xóa theo scope lab; kiểm tra Azure resources và disk còn lại. Local host là mô hình học tập, không HA, mất khả năng quan sát khi máy tắt. [OTel gateway](https://opentelemetry.io/docs/collector/deploy/gateway/), [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/) và [Prometheus storage](https://prometheus.io/docs/prometheus/latest/storage/).

## Nguồn metrics mặc định cho lab

Bắt đầu với **kube-state-metrics** một replica trong AKS để đọc trạng thái đối tượng (ví dụ Pod restart) qua Kubernetes API. Cài riêng với quyền đọc cần thiết, ClusterIP, tài nguyên nhỏ; dùng `kubectl port-forward` từ host tới Service và cấu hình Prometheus local scrape `127.0.0.1:<port>` ở cùng network namespace. Nếu Prometheus chạy trong Docker bridge, `127.0.0.1` của container không phải localhost host: chọn cấu hình mạng local phù hợp, không bind công khai; xác minh reachability từ chính container.

Tiêu chí đầu: target `up`, metric restart cho Pod lab và một biểu đồ; test bằng một workload giả được phép restart. kube-state-metrics không đo mức sử dụng CPU/RAM. Đối với CPU/RAM, bắt đầu bằng `kubectl top` qua metrics-server để học/kiểm tra; muốn biểu đồ Prometheus thì thêm một nguồn metrics tài nguyên tương thích (ví dụ kubelet/cAdvisor hoặc collector được cấu hình đúng), với TLS/RBAC và kiểm tra version, không coi metrics-server là endpoint scrape thay thế. Nếu chỉ lấy một target qua forward, không khẳng định bao phủ mọi node. Forward có thể ngắt khi Pod đổi; theo dõi và khởi động lại.

## Các bước phụ thuộc đã chỉnh

1. Hoàn thành [Lab 09A](09a-chuan-bi-observability.md) để có Collector/backend local và trace giả.
2. Hoàn thành [Lab 09B](09b-tailscale.md) để test đường AKS → host bằng debug Pod.
3. Thực hành metrics host → AKS như trên; cấu hình frontend và xác nhận trace thực từ Online Boutique. Collector/backend config và protocol phải trùng hai đầu; chưa có backend spans thì không tính distributed trace.

Tham khảo [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics), [metrics-server](https://github.com/kubernetes-sigs/metrics-server) và [Collector configuration](https://opentelemetry.io/docs/collector/configuration/).
