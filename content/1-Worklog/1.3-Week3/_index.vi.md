---
title: "Worklog Tuần 3"
date: 2026-10-16
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---


### Mục tiêu tuần 3:
* Tìm hiểu tổng quan về VPC Peering, mục đích kết nối giữa hai VPC thông qua mạng nội bộ AWS, các điều kiện cần thiết để thiết lập VPC Peering
* Tìm hiểu tổng quan về AWS Backup và AWS SNS, hiểu vai trò của AWS Backup và AWS SNS trong việc bảo vệ dữ liệu cho hệ thống.
* Tạo kế hoạch sao lưu tự động (Backup Plan) cho tài nguyên đang chạy trên AWS.
* Thiết lập thông báo khi các job sao lưu/khôi phục hoàn thành.
* Kiểm thử sao lưu và khôi phục, sau đó dọn dẹp tài nguyên để tránh phát sinh chi phí.
* Tìm hiểu các cập nhật mới của AWS Well-Architected Framework: cấu trúc Cloud Foundations và Cloud Workloads, các best practice mới

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu|
| --- | --- | --- | --- | --- |
| 2   |  - Tìm hiểu tổng quan về VPC Peering: mục đích kết nối, các điều kiện cần thiết để thiết lập <br>- **Thực hành:**<br>&emsp; + Khởi tạo các tài nguyên cần thiết thông qua CloudFormation Template.<br>&emsp; + Tạo Security Group cho các EC2 Instance thuộc hai VPC.<br>&emsp; + Tạo EC2 Instance trong từng VPC và kiểm tra khả năng kết nối giữa các máy chủ.<br>&emsp; + Cấu hình Network Access Control List (NACL) để kiểm soát lưu lượng truy cập mạng.<br>&emsp; + Tạo VPC Peering Connection giữa My VPC và HG VPC, thực hiện chấp nhận yêu cầu kết nối từ phía HG VPC.<br>&emsp; + Cấu hình Route Table trên cả hai VPC để định tuyến lưu lượng thông qua VPC Peering Connection.<br>&emsp; + Kiểm tra kết nối giữa hai EC2 Instance thông qua địa chỉ IP nội bộ (Private IP).<br>&emsp; + Tìm hiểu và cấu hình Cross-Peer DNS để hỗ trợ phân giải DNS giữa hai VPC.<br>&emsp; + Kiểm tra kết nối thông qua DNS và thực hiện dọn dẹp các tài nguyên AWS sau khi hoàn thành bài thực hành. | 12/10/2026 | 12/10/2026 | <https://youtu.be/sllYqAECBoM?si=DOWRfulve1rODLxw> <br> <br> <https://000019.awsfcaj.com/> <br> <br> <https://000019.awsfcaj.com/vi/2-prerequiste/2.1-launchcloudformation/> <br> <br> <https://000019.awsfcaj.com/vi/2-prerequiste/2.2-createsecuritygroup/> <br> <br> <https://000019.awsfcaj.com/vi/2-prerequiste/2.3-createec2/> <br> <br> <https://000019.awsfcaj.com/vi/3-updatenetworkacl/> <br> <br> <https://000019.awsfcaj.com/vi/4-vpcpeering/> <br> <br> <https://000019.awsfcaj.com/vi/5-routetables/> <br> <br> <https://youtu.be/H8o5TSzb_l4?si=chtv0Ho-ltUro8y7> <br> <br> <https://youtu.be/Va6_jUcwYlA?si=KE2pnZ_wIpXs6fGX> |
| 3   | - Tìm hiểu về các máy chủ ảo trên AWS <br>&emsp; + Amazon Elastic Compute Cloud (EC2) <br>&emsp; + Amazon EFS/FSx <br>&emsp; + Amazon Lightsail <br>&emsp; + AWS Application Migration Service (MGN) | 13/10/2026 | 13/10/2026 | <https://youtu.be/-t5h4N6vfBs?si=rgAsRZYFgpHnhDyK/> <br> <br> <https://youtu.be/e7XeKdOVq40?si=FrfRlRzacp8PwXIr> <br> <br> <https://youtu.be/yAR6QRT3N1k?si=Kjo94g0Grtsf61Tz/> <br> <br> <https://youtu.be/hKr_TfGP7NY?si=cXkpR9iWIG0GU2jD//> <br> <br> <https://youtu.be/6IHNDJ85aoQ?si=jPsojbP0VA3S9i0x/> <br> <br> <https://youtu.be/_v_43Wi7zjo?si=ge996tzYgvdwoQo-/> <br> <br> <https://youtu.be/Ew3QRaKJQSA?si=-bNX3EEbZtRg8QRG/> <br> <br> <https://youtu.be/bbLcPitXJSY?si=r7xROtAobStY83YC/> <br> <br> <https://youtu.be/hFVYG8WqfU0?si=H40oORT-_DvhsICJ/> |
| 4   | - **Thực hành:**<br>&emsp; + Tạo S3 Bucket và triển khai hạ tầng bằng CloudFormation Stack, bao gồm EC2 Instance, SNS Topic và Lambda Function.<br>&emsp; + Tạo Backup Plan với lịch sao lưu hằng ngày và thiết lập Backup Vault riêng.<br>&emsp; + Cấu hình sao lưu ACLs, Object Tags cho S3 và gán tài nguyên cần sao lưu thông qua Resource Tag.<br>&emsp; + Cấu hình thông báo cho Backup Vault thông qua SNS bằng AWS CLI trên CloudShell.<br>&emsp; + Kiểm tra thông báo qua email khi quá trình sao lưu và khôi phục hoàn thành.<br>&emsp; + Thực hiện sao lưu theo yêu cầu (On-demand Backup) cho EC2 Instance và theo dõi trạng thái Backup Job.<br>&emsp; + Kiểm tra log của Lambda Function trên CloudWatch để xác nhận quá trình khôi phục thành công.<br>&emsp; + Kiểm tra lại cấu hình và dọn dẹp các tài nguyên AWS sau khi hoàn thành bài thực hành. | 14/10/2026   | 14/10/2026      | <https://000013.awsfcaj.com/vi/1-introduce/> <br> <br> <https://000013.awsfcaj.com/vi/2-prerequiste/> <br> <br> <https://000013.awsfcaj.com/vi/3-createbackupplan/> <br> <br> <https://000013.awsfcaj.com/vi/4-enablenoti/> <br> <br> <https://000013.awsfcaj.com/vi/5-testrestore/> <br> <br> <https://000013.awsfcaj.com/vi/6-cleanup/> |
| 5   | - Tìm hiểu tổng quan về Amazon S3: Bucket, Object, các lớp lưu trữ, bảo mật, Versioning và các trường hợp sử dụng phổ biến.<br>- **Thực hành:**<br>&emsp; + Tạo S3 Bucket và tải dữ liệu website lên bucket.<br>&emsp; + Cấu hình Static Website Hosting và kiểm tra truy cập thông qua Website Endpoint.<br>&emsp; + Cấu hình quyền truy cập công khai và Block Public Access cho S3 Bucket.<br>&emsp; + Sử dụng Amazon CloudFront để phân phối website tĩnh và thiết lập truy cập S3 an toàn.<br>&emsp; + Bật Bucket Versioning, quản lý các phiên bản Object và thực hành di chuyển Object trong Bucket.<br>&emsp; + Cấu hình Cross-Region Replication giữa hai S3 Bucket ở các Region khác nhau và kiểm tra khả năng đồng bộ dữ liệu.<br>&emsp; + Tìm hiểu các phương pháp bảo mật, tối ưu hiệu suất, chi phí và khắc phục các lỗi thường gặp khi sử dụng Amazon S3.<br>&emsp; + Dọn dẹp tài nguyên sau khi hoàn thành bài thực hành.| 15/10/2026   | 15/10/2026      | |
| 6   | 	- Tìm hiểu các cập nhật của AWS Well-Architected Framework:<br>&emsp; + Cấu trúc mới: Well-Architected Cloud Foundations và Well-Architected Cloud Workloads.<br>&emsp;+ Các best practice mới theo từng trụ cột. | 16/10/2026   | 16/10/2026      | <https://aws.amazon.com/vi/blogs/architecture/announcing-updates-to-the-aws-well-architected-framework-3/?refid=44307514-e1f3-460c-9905-c9d33f83ba5c/>|

### Kết quả đạt được tuần 3:
* Hiểu được khái niệm, mục đích và điều kiện thiết lập VPC Peering, đặc biệt là yêu cầu hai VPC không có dải địa chỉ CIDR trùng lặp.
* Biết cách tạo và cấu hình các tài nguyên AWS phục vụ kết nối mạng như CloudFormation, EC2 Instance, Security Group và Network ACL.
* Thực hành tạo VPC Peering Connection giữa hai VPC và cấu hình Route Table để thiết lập định tuyến giữa chúng.
* Kiểm tra kết nối thành công giữa hai EC2 Instance thông qua Private IP mà không cần đi qua Internet.
* Cấu hình được Cross-Peer DNS để hỗ trợ phân giải DNS giữa hai VPC.
* Biết cách dọn dẹp các tài nguyên AWS sau khi hoàn thành bài thực hành.

* Hiểu sơ lược các máy chủ ảo trên AWS:
  * Amazon Elastic Compute Cloud (EC2): Điểm giống và khác nhau giữa EC2 và máy chủ truyền thống, Instance type và các ảnh hưởng của nó đến cấu hình EC2 (CPU/GPU, Memory, Network, Storage), mục đích của AMI, các khái niệm về backup, Key Pair, Elastic block store, Instance Store, User Data, Metadata, EC2 Auto Scaling, Pricing options (On demand, Reserved Instance, Saving plans, Spot instance)
  * Amazon EFS/FSx: mục đích 
  * Amazon Lightsail: chi phí thấp phù hợp cho workload nhẹ, khả năng backup, chạy trên 1 VPC đặc biệt có thể kết nối qua VPC Peering
  * AWS Application Migration Service (MGN): lợi ích khi sử dụng (Hỗ trợ migrate môi trường on premise lên AWS, thiết lập môi trường khôi phục sự cố an toàn trên AWS Cloud)

* Hiểu AWS Backup là dịch vụ bảo vệ dữ liệu tập trung, cho phép tự động hóa sao lưu cho nhiều loại tài nguyên (chẳng hạn EC2).
* Hiểu vai trò của RTO (Mục tiêu thời gian khôi phục) và RPO (Mục tiêu điểm khôi phục) khi thiết kế chiến lược sao lưu cho từng khối lượng công việc.
* Triển khai hạ tầng bài lab bằng CloudFormation, gồm EC2 instance, SNS Topic và Lambda Function.
* Tạo thành công Backup Plan gồm:
  * Backup rule chạy hằng ngày
  * Backup Vault riêng
  * Resource assignment theo tag
* Cấu hình thông báo SNS cho Backup Vault bằng AWS CLI (CloudShell) và xác minh thành công.
* Chạy on-demand backup, nhận email thông báo khi backup hoàn tất.
* Hiểu cơ chế tự động kiểm thử khôi phục bằng Lambda: khi backup hoàn tất, Lambda khởi động restore, sau khi restore xong thì dọn dẹp tài nguyên vừa tạo và gửi thông báo ở mỗi bước.
* Biết xem log Lambda trên CloudWatch để kiểm tra kết quả restore.
* Dọn dẹp toàn bộ tài nguyên đúng thứ tự (SNS Subscriber, SNS Topic, Backup Vaults, Backup Plan, CloudFormation Stack, CloudWatch Logs, S3 Bucket), tránh phát sinh chi phí ngoài ý muốn.
* Hiểu các cập nhật mới của AWS Well-Architected Framework:
  * Framework vẫn giữ 6 trụ cột nhưng được tách thành hai phần: Cloud Foundations (quyết định ở cấp tài khoản và tổ chức, 45 best practice) và Cloud Workloads (từng workload, 216 best practice, giảm từ 307), giúp mỗi lần review nhanh hơn và dễ tự động hóa
  * Loại bỏ các best practice về chiến lược kinh doanh, con người và quy trình tổ chức
  * Bổ sung best practice mới về secure coding, cyber resilience cho dữ liệu sao lưu, dùng AI/generative AI cho vận hành và đo lường hiệu quả sử dụng tài nguyên



