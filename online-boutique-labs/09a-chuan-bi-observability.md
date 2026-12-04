# Lab 09A — Chuẩn bị Collector và trace backend trên host

**Thời gian:** 60–120 phút. **Phụ thuộc:** Docker daemon và dung lượng host; không cần AKS hay Tailscale. Đây là bước chuẩn bị cho Lab 09B và Lab 10, tránh phụ thuộc vòng. Dùng phiên bản được hỗ trợ đã pin, dữ liệu giả và local volumes có giới hạn.

## Mục tiêu / yêu cầu

1. Chạy Collector và một trace backend có OTLP tương thích trên host bằng Docker Compose hoặc local Kubernetes. Bind UI và OTLP vào `127.0.0.1` khi thử local. Ghi các port, protocol, phiên bản, data path, retention và tài nguyên yêu cầu. Không public endpoint; không lưu credentials trong Git.
2. Tạo cấu hình Collector gồm receiver OTLP, memory limiter/batch phù hợp và exporter tới backend; receiver, exporter phải nằm trong `service.pipelines.traces`. Tạo một span giả từ một client local bằng công cụ hoặc ứng dụng sample tương thích, xem span trong UI. Ghi trace ID và thời điểm.
3. Cố tình sai địa chỉ exporter, xem Collector log và trạng thái backend; sửa lại và gửi trace mới. Không in payload nhạy cảm.
4. Khi tới Lab 09B mới thay cấu hình bind/firewall để proxy tailnet tới được Collector: xác định Tailscale chạy ở Windows hay WSL, network namespace Docker, địa chỉ thực tế, TLS/ACL. Không suy đoán rằng bind localhost hoặc `kubectl port-forward` cho phép Pod AKS truy cập host.

## Gợi ý theo cấp độ

- **Gợi ý 1:** Collector không tự lưu traces; cần receiver → processor → exporter và backend tương thích. Docker host loopback khác container loopback.
- **Gợi ý 2:** Đọc [Collector configuration](https://opentelemetry.io/docs/collector/configuration/), bắt đầu từ một OTLP receiver và backend hỗ trợ OTLP. Đối chiếu protocol gRPC/HTTP và port của đúng phiên bản.
- **Nếu lỗi:** kiểm tra `docker compose ps`, container logs không lộ credentials, port binding, receiver pipeline và kết nối exporter. Kiểm tra host disk/RAM; không bật nhiều thành phần cùng lúc nếu thiếu.

## Đạt / kiểm tra / nghỉ

PASS khi có một trace giả trong backend với ID và thời gian, cấu hình/version được ghi, không lộ port public; cấu hình tồn tại không đủ chứng minh nhận trace. Hết buổi dừng compose/local cluster, giữ file cấu hình và volume theo retention; dữ liệu local có thể mất nếu xóa volume. Không gửi mật khẩu/token trong bằng chứng.
