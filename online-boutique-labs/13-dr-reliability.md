# Lab 13 — DR, business continuity và reliability

**Thời gian:** 3–5 giờ qua nhiều buổi. **Phụ thuộc:** Lab 06, 09, 10, 12; phải có backup đã kiểm tra. **Chi phí:** thời gian cluster chạy, rebuild và backup; không tạo cluster thứ hai thường trực.

## Tình huống

Giả lập mất workload hoặc môi trường lab. Xác định dịch vụ tối thiểu, phục hồi và đo kết quả trong phạm vi một region.

## Yêu cầu

1. Định nghĩa một user journey của Boutique, SLI availability/latency, mục tiêu SLO và cách đo; ghi rõ một buổi chạy ngắn không chứng minh SLO dài hạn. Lập bảng dependency, mode suy giảm, RTO/RPO mục tiêu và trách nhiệm.
2. Diễn tập workload failure trong namespace lab: ghi baseline, làm hỏng readiness hoặc dừng một backend có thể khôi phục, quan sát dashboard/traces/logs, xác định impact và làm theo runbook. Ghi timeline UTC, giả thuyết, bằng chứng, khôi phục và cải tiến.
3. Diễn tập DR **tùy chọn, phá hủy có chủ đích**: sau khi người học xác định scope và backup, xem plan destroy của stack lab, kiểm tra Terraform state/backend, image và secrets; khôi phục cluster, bootstrap Argo CD, restore database mẫu và test journey. Nếu chưa sẵn sàng, viết tabletop runbook và đánh dấu chưa diễn tập thực tế.
4. Đo thời gian khôi phục từ thời điểm sự cố đến khi journey hoạt động; so sánh dữ liệu trước/sau để tính mất dữ liệu. So sánh với RTO/RPO đặt ra, ghi nguyên nhân không đạt. Thiết kế dự phòng cross-region trên giấy, nêu DNS, dữ liệu, secrets, quota và chi phí; không tự khẳng định regional failover đã được thử.
5. Viết postmortem không đổ lỗi: impact, detection, timeline, nguyên nhân, recovery, hai hành động phòng ngừa có owner/due date và cách xác minh.

## Kiểm tra / dọn dẹp

Dùng Git commit, Terraform plan/run, trạng thái Argo, dashboard, logs/events và kết quả restore có timestamps. Không suy luận RTO/RPO từ cấu hình. Thiếu dữ liệu hoặc chỉ tabletop → CHƯA KIỂM TRA DR thực tế. Sau diễn tập xóa tài nguyên lab theo kế hoạch và kiểm tra chi phí. Không phá hủy tài nguyên ngoài lab.
