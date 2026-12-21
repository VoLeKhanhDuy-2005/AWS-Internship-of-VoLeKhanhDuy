---
title: "Worklog Tuần 2"
date: 2026-10-10
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---


### Mục tiêu tuần 2:

* Tìm hiểu các công cụ quản lý dịch vụ AWS, các phương pháp tối ưu hóa chi phí và các gói hỗ trợ của AWS Support.
* Nắm được các kiến thức cơ bản về quản lý danh tính và phân quyền truy cập trên AWS thông qua IAM, Access Key, IAM User, IAM Group, IAM Role và MFA.
* Tìm hiểu các dịch vụ mạng cốt lõi trên AWS, bao gồm Amazon VPC, Subnet, Route Table, Internet Gateway, NAT Gateway, Security Group, VPC Peering, Transit Gateway, VPN, Direct Connect và Elastic Load Balancing.
* Hiểu cách thiết kế và triển khai hệ thống mạng trên AWS, cách kết nối các tài nguyên trong VPC cũng như kết nối giữa môi trường AWS và hệ thống mạng bên ngoài.
* Thực hành tạo và cấu hình các tài nguyên AWS như IAM, AWS Budget, VPC, Subnet, EC2 Instance, NAT Gateway và EC2 Instance Connect Endpoint.
* Tìm hiểu và thực hành cấu hình Hybrid DNS bằng Route 53 Resolver, giúp thiết lập khả năng phân giải tên miền giữa môi trường AWS và hệ thống mạng on-premises.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu các công cụ quản lý AWS service <br> - Tìm hiểu cách tối ưu hóa chi phí trên AWS <br> - Nắm được các gói hỗ trợ chính của AWS Support <br> - **Thực hành:** <br>&emsp; + Tạo tài khoản AWS Free Tier <br>&emsp; + Tích hợp MFA cho tài khoản AWS | 05/10/2026 | 05/10/2026      |<https://youtu.be/2PQYqH_HkXw?si=wXuQbToZHNuLYQEh/> <br> <br> <https://youtu.be/IY61YlmXQe8?si=tpPtwdtk60nZBqLb/> <br> <br> <https://youtu.be/waR5S_lljrk?si=uq8lMKE09MtgPm-0/> <br> <br> <https://youtu.be/1dG5xutGbr4?si=e9lrEUVUZRUms43V/>|
| 3   | - **Thực hành:** <br>&emsp; + Tạo Admin Group, Admin User, Access key, IAM role, deactive và xóa Access key <br>&emsp; + Tạo case nhờ AWS hỗ trợ <br>&emsp; + Tạo budget từ template và custom budget với AWS Budget <br>&emsp; + Dọn dẹp Usage budget | 06/10/2026   | 06/10/2026     | <https://youtu.be/b9pK1oG534Q?si=y6Ed5paNVKQidEpX/> <br> <br> <https://youtu.be/69iKhwI7k2Y?si=yZxXa5g4E-KIrbIk/> |
| 4   | - Tìm hiểu các nội dung cốt lõi về dịch vụ mạng Amazon Virtual Private Cloud (VPC) <br> - Tìm hiểu về dịch vụ mạng VPN & Direct Connect, Elastic Load Balancing | 07/10/2026| 07/10/2026 | <https://youtu.be/O9Ac_vGHquM?si=L85ksN23EhPnsAXN/> <br> <br> <https://youtu.be/BPuD1l2hEQ4?si=mzV8JLg7vGDaSVte/> <br> <br> <https://youtu.be/CXU8D3kyxIc?si=0uhfAfZD1f_5DkE5/> |
| 5   | - **Thực hành:** <br>&emsp; + Tạo VPC <br>&emsp; + Tạo Subnet <br>&emsp; + Tạo Internet Gateway và gắn vào VPC <br> - **Thực hành:** <br>&emsp; + Tạo Route table để đi ra ngoài Internet thông qua Internet Gateway <br>&emsp; + Tạo security group| 08/10/2026 | 08/10/2026 | <https://youtu.be/fZa_kQ69stI?si=Af__EwftRdUG3HPL/> <br> <br> <https://youtu.be/xl0hyM6qHgw?si=SCOdOw74qrNFN0Y8/> <br> <br> <https://youtu.be/nSRrWRBSphc?si=_CbR1oid6LmWGp-I/> <br> <br>  <https://youtu.be/_6t-LnZndb0?si=Q0TKd5GgdEmqmMLU/> <br> <br> <https://youtu.be/BclZq6Dvyjk?si=t09uia7UOYdOzKy8/> |     
| 6   | - **Thực hành:** <br>&emsp; + Tạo EC2 Instances trong subnet <br>&emsp; + Kiểm tra kết nối <br>&emsp; + Tạo NAT gateway <br>&emsp; + Cấu hình EC2 Instance Connect Endpoint <br>&emsp; + Cấu hình Hybrid DNS với Route 53 Resolver | 09/10/2026   | 09/10/2026      | <https://www.youtube.com/watch?v=duJEdF_g1To/> <br> <br> <https://youtu.be/wWu67GyrUNY?si=-AoE1ahnSAGFaZH5/> <br> <br> <https://youtu.be/cAcCplBJ210?si=0Zrpc1zzhvcA4pbL/> <br> <br> <https://youtu.be/7NjNTnXon5s?si=BQ_9qphkSfKu8FSK/> <br> <br> <https://youtu.be/FGicpWOmMDI?si=2Z9aVN3_KnxIxDPk/> <br> <br> <https://000010.awsstudygroup.com//> <br> <br> <https://youtu.be/Oo2UpjL-exE?si=CgDchZogcFkSAE6r/> <br> <br> <https://youtu.be/EQ-5P6U7Ph4?si=Ogk5GP3WWmb-_hUk/> <br> <br> <https://youtu.be/kE_krznNBFU?si=JFpm7DWZUUe2LzkW/> <br> <br> <https://youtu.be/HACor1gL3ww?si=bYkJNvO6114qxJtA/> <br> <br> <https://youtu.be/YRNb7bJFtQU?si=DwkxqCDoccQXBEEX/> <br> <br> <https://000010.awsstudygroup.com/5-setuphyriddns/5.1-createoe/> <br> <br> <https://000010.awsstudygroup.com/4-setupad/> <br> <br> <https://youtu.be/3KwnJsVivOs?si=RjEAXDGZznUezs9c/> <br> <br> <https://youtu.be/tUi1AYFsdbo?si=_WpLWw1GBbjykSBA/> <br> <br> <https://000010.awsstudygroup.com/vi/5-setuphyriddns/5.3-createie/> <br> <br> <https://youtu.be/r-00KoWbC8c?si=VzpwwWhZK4XfUSCa/> <br> <br> <https://youtu.be/5lMR8zA_DXU?si=TTf5KGWc4jgKn15r/>|


### Kết quả đạt được tuần 2:

* Nằm được các công cụ quản lý AWS services: 
  * AWS Management console (Root login, IAM user login, Service Search, Support Center)
  * AWS Command Line Interface (CLI) 
  * AWS SDK 

* Nắm được cách tối ưu hóa chi phí trên AWS:
  * Lựa chọn cấu hình tài nguyên tính toán và nơi lưu trữ dữ liệu phù hợp
  * Tận dụng các phương thức thanh toán giảm giá như cam kết sử dụng lâu dài (reserved instance, saving plan), cho thuê tài nguyên tạm (spot)
  * Xóa các tài nguyên không sử dụng, bật tắt tự động các tài nguyên không cần chạy 24/7
  * Tận dụng các dịch vụ serverless
  * Thiết kế kiến trúc tối ưu theo yêu cầu
  * Sử dụng AWS Budget để theo dõi biến động của chi phí, AWS Pricing Calculator để ước lượng chi phí các dịch vụ phổ biến trên AWS
  * Quản lý chi phí theo phòng ban, ứng dụng bằng cost allocation tag
  * Liên tục theo dõi và tối ưu chi phí

* Nắm được các gói hỗ trợ chính của AWS Support:
  * Basic (Explore)
  * Developer (Test/Dev)
  * Business (Production)
  * Enterprise (Large Enterprise)

* Đã tạo và cấu hình MFA cho AWS Free Tier account thành công.

* Đã tạo thành công Admin Group, Admin User, Tạo Access key cho Admin User, Deactive và xóa access key, tạo IAM role (gán cho 1 dịch vụ AWS là EC2)

* Biết cách tạo case để nhờ đội ngũ AWS hỗ trợ (chẳng hạn khi kích hoạt tài khoản không thành công) qua kênh giao tiếp là web, phone, chat

* Hiểu các cách quản lý các loại chi phí phổ biến với AWS Budget là Cost budget, Usage budget, Reserve instance budget, Saving Plan budget bằng cách chỉnh sửa các template có sẵn hoặc tự custom template, cách dọn dẹp các tài nguyên này

* Nắm được các nội dung cốt lõi về dịch vụ mạng Amazon Virtual Private Cloud (VPC):
  * Subnet
  * Route Table
  * Elastic Network Interface (ENI)
  * Elastic IP Address (EIP)
  * VPC Endpoint
  * Internet Gateway
  * NAT Gateway
  * Security group
  * Network Access Control List (NACL)
  * VPC Flow Logs

* Nắm được sơ lược nội dung dịch vụ mạng VPC Peering & Transit Gateway:
  * VPC Peering
  * Transit Gateway
  * Transit Gateway Attachment
  * Nắm được các nội dung cốt lõi về dịch vụ mạng VPN & Direct Connect:
  * VPN Site to Site
  * VPN Client to Site
  * AWS Direct Connect

* Nắm được các nội dung cốt lõi về dịch vụ mạng Elastic Load Balancing:
  * Khái niệm
  * Các giao thức sử dụng
  * Vị trí đặt
  * Các tính năng nổi bật: Health check để chỉ gửi lưu lượng đến Instance đạt chuẩn, Sticky session, lưu trữ log truy cập (access log)
  * Phân loại: Application Load Balancer, Network Load Balancer, Classic Load Balancer, Gateway Load Balancer

* Nắm được cách tạo VPC, Subnet, Internet Gateway (gắn Internet Gateway vào VPC), tạo Route table để đi ra ngoài Internet thông qua Internet Gateway, liên kết subnet với route table, tạo security groups cho EC2 nằm trong public VPC, tạo EC2 nằm trong subnet, Kiểm tra kết nối đến public IP của EC2 bằng MobaXterm, ping gói tin đến private IP của EC2 khác cho phép truy cập qua security group

* Tạo NAT gateway cho phép các instances trong private subnet có thể kết nối ra internet để tải updates, packages, truy cập các AWS services và chặn các kết nối từ internet vào

* Tạo EC2 Instance Connect Endpoint cho phép khách hàng kết nối trực tiếp đến private IP EC2 qua SSH, RDP (giúp giảm chi phí, công sức quản lý)

* Thiết lặp Hybrid DNS với Route 53 Resolver với các bước: sinh Key Pair, khởi tài nguyên qua CloudFormation Template, cấu hình Security Group, DNS, tạo Route 53 Outbound Endpoint, triển khai AWS Managed Microsoft Active Directory để giả lập DNS on-premise, tạo Route 53 Resolver Rules, tạo Route 53 Inbound Endpoints, kiểm tra kết quả kết nối và dọn dẹp tài nguyên
