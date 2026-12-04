# Lab 09 — Azure Load Testing

**Thời gian:** 60–90 phút. **Phụ thuộc:** endpoint thuộc quyền kiểm soát của bạn từ Lab 03 hoặc 07. **Mục tiêu:** tạo load test nhỏ, đọc kết quả và nhận diện giới hạn phép đo.

## Tình huống và yêu cầu

Nhóm muốn biết endpoint phản hồi thế nào với một lượng truy cập nhỏ trước khi triển khai thay đổi.

1. Kiểm tra giá và quota của Azure Load Testing, đặt giới hạn chi phí phù hợp. Nếu dịch vụ không khả dụng cho subscription, ghi nhận lỗi và dừng.
2. Tạo resource group `rg-azurelab-09` và Azure Load Testing resource. Tạo URL-based test đối với HTTPS endpoint do bạn sở hữu; dùng cấu hình nhỏ nhất Portal cho phép, thời gian ngắn và một engine instance nếu có tùy chọn.
3. Chạy test một lần. Ghi tổng requests, tỷ lệ lỗi, response time percentile và thời gian chạy. Không chạy lặp hoặc tăng tải trước khi hiểu chi phí.
4. Nếu có thể, kết nối server-side metrics của Azure resource đích để xem đồng thời tải và tài nguyên; ghi rõ nếu quyền hoặc loại resource không hỗ trợ.

## Gợi ý tự làm

Trên Portal tìm **Azure Load Testing** → Create. Trong resource tìm **Tests** → Create → URL-based test, nhập URL của ứng dụng của chính bạn và xem cấu hình tải trước khi Run. Đảm bảo endpoint còn chạy và truy cập được trước khi tạo test. Xem tab kết quả sau khi run kết thúc; một test nhỏ không đủ để kết luận năng lực tối đa của ứng dụng.

Tham khảo [tạo URL-based load test](https://learn.microsoft.com/en-us/azure/load-testing/quickstart-create-and-run-load-test) và [giá Azure Load Testing](https://azure.microsoft.com/pricing/details/load-testing/).

## Kiểm tra và câu hỏi

Gửi tên resource group, resource và test, cùng thời điểm chạy. Kiểm tra ARM resource bằng `az resource list -g <group> -o table`; dữ liệu test/run cần dùng API hoặc CLI extension hỗ trợ, hoặc xem trên Portal. Báo PASS cho resource khi tìm thấy; chỉ xác nhận run và metrics khi thực sự đọc được kết quả. Không suy ra hiệu năng từ việc resource tồn tại.

- Percentile response time mô tả điều gì?
- Tại sao một kết quả ít request không đủ chứng minh hệ thống chịu tải cao?

## Dọn dẹp

Xóa resource group của load test sau khi kiểm tra; nếu endpoint được tạo riêng, dọn resource group của endpoint sau khi các lab phụ thuộc hoàn tất. Việc dừng test không tự xóa resource.
