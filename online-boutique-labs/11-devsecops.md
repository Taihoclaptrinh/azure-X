# Lab 11 — DevSecOps từ PR đến ACR và Argo CD

**Thời gian:** 3–4 giờ. **Phụ thuộc:** Lab 04, 05, 09; GitHub repo bạn quản lý. **Chi phí:** kiểm tra GitHub Actions minutes, quota registry và tính năng có sẵn trước khi bật dịch vụ trả phí.

## Tình huống

Một thay đổi service phải được review, quét và triển khai có thể truy vết, trong khi PR không tin cậy không tiếp cận credentials hoặc state.

## Yêu cầu

1. Lập threat model ngắn cho PR, runner, OIDC, ACR, GitOps và AKS: tài sản, principal, trust boundary và đường rò rỉ secret. Vẽ luồng identity build/push và identity runtime khác nhau.
2. CI PR chạy formatter/tests phù hợp repo, quét dependency, secret giả, IaC và container image bằng công cụ được cài/chọn phù hợp. Ghi version, phạm vi, hạn chế và false positive; dùng chuỗi kiểm thử được công cụ công bố, không đưa credential thật vào Git. Không fail toàn bộ pipeline dựa trên kết quả chưa phân loại; nêu chính sách severity và ngoại lệ có thời hạn.
3. Tạo SBOM cho một image, lưu artifact với retention và quyền phù hợp; đối chiếu image digest trong scan/SBOM với digest triển khai. SBOM không chứng minh không có lỗ hổng. Không public hóa artifact nhạy cảm.
4. Sau merge, workflow với quyền GitHub tối thiểu và Azure OIDC đúng subject build/push ACR. Tạo PR cập nhật image digest vào GitOps; Argo CD sync sau review. Pin action bằng commit SHA; không để PR từ fork chạy code chưa tin cậy với cloud credentials/state hoặc `pull_request_target` có quyền ghi.
5. Chứng minh một finding giả bị phát hiện, ghi phương án xử lý và xác nhận pipeline phục hồi. Kiểm tra không có secret trong logs. Lập bảng quyền và scope cho từng job.

## Gợi ý và kiểm tra

Kiểm tra GitHub run, workflow, OIDC federated subject, ACR mode, role push/pull và `kubectl` image digest; đối chiếu scan/SBOM với digest, PR, Argo revision và workload. Nếu thiếu quyền repo, phần CI là CHƯA KIỂM TRA. Cơ chế scan khác nhau tùy plan; không bắt buộc dịch vụ trả phí. Tham khảo [GitHub OIDC Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect).

## Câu hỏi / dọn dẹp

- Vì sao scan tag mutable không đủ chứng minh image đang chạy đã được quét?
- Vì sao plan PR có thể truy cập state nhạy cảm?

Xóa findings và sample giả theo chính sách repo, thu hồi credentials/role riêng của lab khi xong. Xem lượng GitHub minutes và storage artifacts.
