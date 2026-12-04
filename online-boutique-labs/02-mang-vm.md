# Lab 02 — VNet, Linux VM và cloud-init

**Thời gian:** 90–120 phút. **Phụ thuộc:** Lab 01. **Chi phí:** VM, disk, public IP và load balancer có thể tính phí.

## Tình huống

Chuẩn bị mạng và một máy chủ Nginx để tìm hiểu đường đi của traffic trước khi dùng AKS.

## Yêu cầu

1. Tạo VNet `vnet-ob-lab` với dải `10.42.0.0/16`, hai subnet không chồng lấn `snet-edge` (`10.42.1.0/24`) và `snet-app` (`10.42.2.0/24`). Nêu route mặc định và khi nào cần route table tùy chỉnh; không tạo route làm mất khả năng kết nối.
2. Tạo NSG cho subnet/VM: cho HTTP 80 theo thiết kế, SSH 22 chỉ từ IP công cộng của bạn dạng `/32`; không mở SSH từ Internet. Kiểm tra cả rule mặc định, subnet và NIC. IP động thay đổi thì cập nhật rule.
3. Tạo Linux VM nhỏ với SSH public key trong `snet-app`. Cấp public IP tạm cho VM để thực hành; ghi rõ đây là bài mạng cơ bản, không phải production private subnet. Dùng cloud-init cài Nginx và trang chào `Online Boutique lab`.
4. Kiểm tra SSH bằng key, HTTP và cloud-init status. Giải thích subnet không tự mang tính public/private, và đường đi từ máy bạn tới VM.
5. Mở rộng tùy chọn: đưa HTTP qua Azure Load Balancer với backend, health probe và rule, sau đó giới hạn thiết kế truy cập VM phù hợp. Dừng và xem giá trước khi tạo. Application Gateway là bài mở rộng riêng do chi phí/phức tạp.

## Gợi ý

Portal → Virtual networks → Create; Network security groups → Security rules; Virtual machines → Create → Advanced → Custom data/cloud-init. Public key `~/.ssh/id_ed25519.pub` chỉ là public key; không chia sẻ private key. `cloud-init status --long`, `systemctl status nginx`, và `curl` giúp phân biệt lỗi khởi tạo và mạng. Sau khi test, Portal → VM → Stop để deallocate; kiểm tra trạng thái thay vì chỉ shutdown trong guest.

## Kiểm tra

CLI/API đọc VNet/subnet, effective route/NSG khi có quyền, NIC, public IP và cấu hình VM. SSH kiểm tra nếu bạn cấp đường truy cập phù hợp; HTTP kiểm tra từ bên ngoài khi được phép. Cloud-init kết quả cần xem trên VM; VM tồn tại không chứng minh Nginx chạy. LB tùy chọn cần kiểm tra probe, backend và rule riêng.

## Câu hỏi và dọn dẹp

- Một NSG allow SSH từ IP của bạn có đủ nếu NSG ở lớp khác chặn không?
- Stop và deallocate khác gì về compute billing?

Xóa VM và tài nguyên dành riêng cho bài sau khi kiểm tra; xem disk/NIC/public IP còn sót và xác nhận phạm vi trước khi xóa. Không xóa VNet nếu còn dùng cho lab khác.
