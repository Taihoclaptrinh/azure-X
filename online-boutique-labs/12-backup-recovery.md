# Lab 12 — Backup, restore và kiểm chứng dữ liệu

**Thời gian:** 3–5 giờ. **Phụ thuộc:** AKS Lab 05, GitOps Lab 09; workload database **mẫu riêng** trên cluster, dữ liệu giả. **Chi phí:** PVC/disk và storage backup; không bắt buộc Azure Backup managed service. Không dùng dữ liệu thật hay backup vào tài nguyên chia sẻ.

## Tình huống

Online Boutique hiện không có relational database để thực hành đơn hàng bền vững. Bạn vận hành một PostgreSQL mẫu riêng để hiểu dữ liệu, backup và restore, sau đó liên hệ với hệ thống Boutique.

## Yêu cầu

1. Thiết kế database sample trong namespace `data-lab`: PVC riêng, network policy, service account và secrets demo cấp riêng; không public database ra Internet. Chọn image tin cậy, pin version/digest, requests/limits. Một instance phục vụ học tập không phải HA.
2. Tạo bảng dữ liệu giả và ít nhất hai mốc dữ liệu có timestamp. Xác định RPO/RTO mục tiêu của bài, ghi rõ thời điểm restore được; dump định kỳ không tự là point-in-time recovery.
3. Tạo backup bằng công cụ tương thích phiên bản database, lưu vào vị trí tách khỏi PVC nguồn. Cấu hình mã hóa và quyền đọc/ghi tối thiểu cho nơi lưu; nếu dùng Blob, dùng Entra/Workload Identity khi công cụ hỗ trợ, không hardcode key. Ghi lịch, retention, backup inventory và thời điểm; kiểm tra quyền xóa/ghi backup có thể bị lạm dụng.
4. Kiểm tra restore vào **database đích riêng**; không ghi đè nguồn. So sánh số hàng, giá trị mẫu và timestamp, ghi elapsed time và data loss tính từ dữ liệu đã biết. Thử backup thiếu/không hợp lệ và ghi dấu hiệu lỗi. Không khẳng định RTO/RPO đạt nếu không đo.
5. Ghi runbook tái tạo workload bằng GitOps, restore data từ bản backup, test ứng dụng và dọn namespace đích. Git/Argo CD không tự khôi phục data.

## Gợi ý

Dùng tài liệu PostgreSQL về `pg_dump`/`pg_restore` cho version đang chọn; backup logic và snapshot có ranh giới consistency khác nhau. Cẩn thận TLS, permissions, storage retention, credential rotation. Nếu AKS bị destroy, PVC cùng zone/disk có thể bị xóa tùy reclaim policy; kiểm tra trước. Không cần bật Azure Backup nếu quota/chi phí không phù hợp.

## Kiểm tra / dọn dẹp

Kiểm tra cấu hình PVC, backup location/permissions, logs không lộ dữ liệu, thời gian backup và restore, so sánh dữ liệu giả trong source/target. Người kiểm tra cần quyền K8s/data phù hợp; nếu không, CHƯA KIỂM TRA. Bằng chứng phải cho thấy restore thực tế chứ không chỉ có backup file. Xóa DB đích và backup giả theo kế hoạch retention; kiểm tra PV/disk và đối tượng Blob còn sót.

## Gợi ý theo cấp độ

- **Bắt đầu:** vẽ hai database độc lập `source` và `restore`; lập bảng dữ liệu giả `(id, created_at, status)`. Ghi phiên bản PostgreSQL, DB/user, PVC, thời điểm hai lần ghi và nơi lưu backup, không ghi mật khẩu.
- **Gợi ý tiếp:** tìm tài liệu `pg_dump` định dạng custom và `pg_restore`; tách quyền tạo backup và quyền đọc bản backup. Dùng Kubernetes Secret cho demo với RBAC phù hợp và biết rằng Secret không tự là vault; không đưa giá trị vào Git hoặc shell history. Nơi lưu backup phải sống sót khi PVC nguồn bị xóa và có encryption/permissions như yêu cầu.
- **Checkpoint:** so sánh `COUNT(*)` và các ID/timestamp của dữ liệu giả giữa nguồn và đích sau restore; ghi thời điểm backup gần nhất, thời điểm sự cố, thời gian phục hồi. Với dump logic đơn lẻ không tự có PITR. Nếu hai database khác version hoặc quyền thiếu, xem log đã che thông tin nhạy cảm, không thử ghi đè nguồn.
