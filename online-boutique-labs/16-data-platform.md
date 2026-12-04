# Lab 16 — Vận hành database, cache và message broker (lab riêng)

**Thời gian:** 4–6 giờ qua nhiều buổi. **Phụ thuộc:** Lab 05 và kiến thức backup Lab 12; namespace/dữ liệu riêng. **Chi phí:** pods, PVC và disk; chạy từng thành phần trong giờ học, không bật dịch vụ managed đắt theo mặc định.

## Tình huống

Một hệ thống xử lý đơn hàng giả sử dụng database lưu record, Redis cache và message broker cho xử lý bất đồng bộ. Đây là workload mẫu riêng; không tuyên bố Online Boutique đã có pipeline này.

## Yêu cầu

1. Vẽ kiến trúc producer → broker → consumer → database và đường đọc cache; mô tả ownership, delivery semantics và trường hợp lỗi. Chọn các image có nguồn/version rõ, scope RBAC/network riêng; giữ các Service nội bộ, secrets chỉ là demo.
2. Triển khai database, Redis và broker trong `data-lab`, có requests/limits, probes và persistent storage phù hợp. Thiết kế rõ dữ liệu nào ephemeral, dữ liệu nào persistent và reclaim policy. Ghi giới hạn cấu hình một replica.
3. Dùng producer/consumer hoặc client mẫu đơn giản gửi các event giả có ID; chứng minh ghi dữ liệu và quan sát trạng thái queue. Thiết kế consumer idempotent theo event ID; giả lập gửi trùng và khởi động lại consumer, chứng minh không tạo record trùng trong điều kiện đã thiết kế. Không khẳng định exactly-once toàn hệ thống từ một demo.
4. Đặt TTL cho cache; thay đổi dữ liệu nguồn, tái hiện cache stale và xử lý invalidation; ghi tradeoff. Ngắt một dependency trong namespace lab, xem retry/backoff và ảnh hưởng queue; khôi phục rồi xác minh dữ liệu.
5. Backup/restore database theo Lab 12, kiểm tra metrics queue depth, xử lý lỗi và tài liệu runbook. Nêu khác biệt retention message, backup DB và replay event.

## Kiểm tra / dọn dẹp

Kiểm tra Service/NetworkPolicy, PVC, phiên bản, dữ liệu giả trước/sau sự cố, queue depth và log theo timestamps. Kiểm tra source/app logic và bằng chứng chạy để xác nhận idempotency; cấu hình một mình không đủ. Dọn workload và PVC/disk lab khi đã kiểm tra backup; bảo toàn bằng chứng không chứa secrets.

## Gợi ý theo cấp độ

- **Bắt đầu:** chọn stack cụ thể PostgreSQL + Redis + RabbitMQ, triển khai lần lượt, không cần chạy cùng lúc khi thiếu tài nguyên. Dùng namespace riêng, Service ClusterIP; tìm image/chart và chính sách security phù hợp, pin version. Vẽ bảng port, PVC và readiness cho từng service.
- **Dữ liệu:** tạo bảng `processed_events(event_id PRIMARY KEY, ...)` và xử lý insert trong transaction; producer gửi event giả có ID cố định hai lần. Tìm hiểu consumer acknowledgment và khi nào gửi ack sau commit. Cách này là minh họa idempotency cho DB, không bảo đảm exactly-once với mọi side effect.
- **Cache:** tạo key với TTL, cập nhật DB mà không xóa cache để thấy dữ liệu stale, rồi thử invalidation. Ghi rõ tình huống race và TTL không bảo đảm consistency ngay lập tức.
- **Broker:** dùng UI/client qua `kubectl port-forward` localhost; giới hạn user/vhost và quyền. Dừng consumer lab, quan sát queue, khởi động lại và đối chiếu ID đã xử lý. Không public broker; không dùng password mặc định ngoài môi trường demo.
- **Khi lỗi:** xem `kubectl describe`, events, readiness, network policy và log đã che secret; nếu Pod Pending, kiểm tra PVC và node headroom trước khi tăng node. Đối chiếu với kết quả restore Lab 12.
