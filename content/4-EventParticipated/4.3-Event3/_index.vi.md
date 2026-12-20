---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “FCAJ X FPTU: CLOUD MASTERY”
- Thời gian: 09:00 - 12/12/2026
- Địa điểm: Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
- Vai trò tham gia: Người tham dự

### Mục Đích Của Sự Kiện

- Mang đến góc nhìn thực tế về vận hành Cloud trong doanh nghiệp.
- Chia sẻ quy trình bảo mật mã nguồn, chiến lược triển khai và phát hành an toàn.
- Giới thiệu hành trình tự động hóa CloudOps hiện đại theo mô hình Build - Break - Heal.
- Hướng dẫn thiết kế kiến trúc mạng Multi-Account trên AWS (dùng VPC Peering và AWS Transit Gateway) theo bài toán thực tế của ngành ngân hàng.
- Phân tích chuyên sâu về High Availability (HA), các chỉ số độ sẵn sàng và cách phòng tránh lỗi thiết kế phổ biến trên môi trường production.

### Danh Sách Diễn Giả

- Duy Khánh - FCJ Admin
- Phúc Khang - Thành viên FCAJ
- Lê Lực - CloudOps Engineer tại LPC Corporation
- Duy Khiêm - CloudOps Engineer tại Styl Solution
- Hoàng Hiếu - CloudOps Engineer tại LPC Corporation

### Nội Dung Nổi Bật

#### 1. From Secure Code to Safe Release (Duy Khánh)

- Trình bày tổng quan về CloudOps: Quản lý hạ tầng cloud cho nhiều team song song, quản lý chi phí, phân quyền, quản trị tuân thủ, monitoring và xử lý sự cố.
- Trình bày mô hình Shift-Left Security với Snyk: Đẩy việc kiểm thử bảo mật lên sớm ngay từ giai đoạn viết code để giảm chi phí sửa lỗi. Snyk hỗ trợ quét static code, quét lỗ hổng CVE trong thư viện/dependency và gợi ý bản vá, quét container base image và cấu hình IaC.
- Trình bày các chiến lược Deploy an toàn: Big Bang, Rolling, Blue/Green, Canary, tách biệt Deploy và Release với Feature Flags.

#### 2. Tự động hóa CloudOps: Build - Break - Heal (Phúc Khang)
- Build: Xem hạ tầng như một sản phẩm, sử dụng Backstage tạo Golden Path kết hợp rào chắn bảo mật.
- Break: Ứng dụng Chaos Engineering bằng AWS Fault Injection Service để chủ động gây lỗi trong phạm vi kiểm soát.
- Heal: Xây dựng vòng lặp tự phục hồi (CloudWatch Alarm đo tỷ lệ lỗi -> EventBridge -> Step Functions quyết định -> Lambda/SSM Automation rollback ECS -> xác minh lại).

#### 3. Kết nối mạng Multi-Account: VPC Peering & AWS Transit Gateway (Lê Lực & Duy Khiêm)

- Kiến trúc Multi-Account trong ngân hàng: Tách biệt account theo nghiệp vụ để đảm bảo bỏa mật, cô lập rủi ro và tách bạch chi phí.
- Trình bày về VPC & VPC Peering:
  - Ôn tập CIDR block, Subnet, AZ, Route Table, Security Group, NACL và cơ chế mã hóa gói tin tối ưu bằng phần cứng AWS Nitro Card.
  - VPC Peering: Kết nối trực tiếp giữa các VPC không đi qua Internet. Tuy nhiên, không hỗ trợ định tuyến bắc cầu và khó quản lý khi quy mô lớn.
  - AWS Transit Gateway: Đóng vai trò Hub trung tâm, chia sẻ toàn Organization bằng AWS RAM. Kết nối Hybrid Cloud với hạ tầng on-premise qua Site-to-Site VPN hoặc AWS Direct Connect.
  - Tiêu chí lựa chọn: Dưới 3 VPC ưu tiên VPC Peering để tối ưu chi phí; từ 3 VPC trở lên hoặc cần phân tách môi trường/kết nối on-premise nên dùng Transit Gateway để giảm tải vận hành.

#### 4. High Availability (HA) trong doanh nghiệp (Hoàng Hiếu)

- Các mức độ sự cố & Gray Failure: Phân biệt lỗi rõ ràng (mất 1 instance, mất cả AZ) với lỗi xám - khi Health Check vẫn báo xanh nhưng người dùng thực tế không truy cập được.
- Chỉ số đo lường độ sẵn sàng: RTO (Recovery Time Objective), RPO (Recovery Point Objective), SLO (Service Level Objective) và công thức tính Availability dựa trên MTBF và MTTR.
- Dự phòng sẵn năng lực chịu tải ($N / (N-1)$) để hệ thống tự chịu tải ngay khi mất 1 AZ mà không cần chờ cấp phát thêm tài nguyên.
- Sử dụng ARC Zonal Shift, AWS FIS và AWS Resilience Hub để kiểm chứng thực tế khả năng phục hồi khi mất AZ.

### Những Gì Học Được

- Shift-Left Security: Phát hiện và xử lý lỗ hổng bảo mật càng sớm trong quy trình phát triển càng tiết kiệm chi phí bảo trì.
- Chủ động kiểm chứng lỗi: Không đợi sự cố xảy ra mới xử lý, mà chủ động thử nghiệm phá vỡ hệ thống một cách có kiểm soát.
- Phân biệt rõ ràng giữa Deploy và Release, biết cách chọn chiến lược triển khai.
- Hiểu rõ giới hạn của VPC Peering và cách thiết kế kiến trúc mạng với AWS Transit Gateway cho hệ thống Multi-Account.
- Biết cách tính toán độ sẵn sàng, cấu hình Health Check chuẩn xác để tránh sập dây chuyền.

### Trải nghiệm trong event
- Xuyên suốt các phiên chia sẻ đều có các câu hỏi quiz nhanh giúp củng cố kiến thức ngay tại chỗ, đặc biệt là trò chơi “Sống hay Sập” giúp em nhận diện trực quan và nắm bắt các thông tin quan trọng của phiên chia sẻ.
- Cuối chương trình, cả hội trường cùng tham gia trò chơi Quiz đánh Boss trên nền tảng game do chính team FCAJ tự phát triển, tạo không khí vô cùng hào hứng.

#### Một số hình ảnh khi tham gia sự kiện

![Hình ảnh tham gia Event 3](/images/4-EventParticipated/event3.jpg)