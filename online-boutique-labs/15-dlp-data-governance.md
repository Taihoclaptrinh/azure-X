# Lab 15 — DLP và data governance với dữ liệu giả (lab riêng)

**Thời gian:** 3–4 giờ. **Phụ thuộc:** GitHub repo lab, AKS tùy chọn. **Chi phí:** ưu tiên công cụ local miễn phí; dịch vụ DLP chuyên dụng/license là tùy chọn và phải xem giá. Không dùng danh tính hoặc thông tin khách hàng thật.

## Tình huống

Nhóm lưu log và exports. Bạn phải phát hiện và ngăn dữ liệu giả được đưa vào repo hoặc log, đồng thời phân tích false positive và cách vượt kiểm soát.

## Yêu cầu

1. Tạo bộ fixtures hoàn toàn tổng hợp: một số dữ liệu giả theo định dạng nhạy cảm, trường vô hại dễ bị match, và một chuỗi test do công cụ công bố. Định nghĩa phân loại, nơi dữ liệu được phép lưu, owner và thời hạn giữ; không dùng secret thật, số định danh/thẻ thật.
2. Chọn một công cụ local có license phù hợp và thiết kế rule phát hiện dữ liệu mẫu; định nghĩa input/output, policy chặn PR, whitelist có lý do và giới hạn thông tin trong log. Chạy rule trên fixtures, so sánh true/false positive và negative; điều chỉnh có ghi lại tradeoff. Nếu regex tự viết, kiểm tra với ít nhất bộ mẫu dương/âm và trường hợp biến thể.
3. Tích hợp kiểm tra PR không có cloud credential; chứng minh fixture dương làm job fail và thay đổi đã xử lý làm job pass. Không tải dữ liệu nhạy cảm lên dịch vụ quét bên ngoài. Xem output scan không in dữ liệu nguyên mẫu.
4. Phân tích đường dữ liệu: repo → CI log/artifact → cluster logs → backup. Đề xuất controls cho từng chặng, quyền truy cập và retention. Thử redaction trên ứng dụng demo/log giả rồi chứng minh tín hiệu hữu ích vẫn còn.
5. Nêu rõ phạm vi: scan repo/log là một phần DLP, không tự kiểm soát email, endpoint, SaaS hoặc outbound network. Viết một kịch bản vượt kiểm soát và biện pháp bổ sung.

## Kiểm tra / dọn dẹp

Xem fixture giả, rules, CI run fail/pass và báo cáo đo detection; không cần đọc giá trị nhạy cảm. Kiểm tra quyền job và retention artifacts. Dọn fixture khỏi lịch sử Git nếu lỡ chứa dữ liệu thật và xử lý như incident; không xóa lịch sử dùng chung tùy tiện. Không yêu cầu license DLP trả phí.
