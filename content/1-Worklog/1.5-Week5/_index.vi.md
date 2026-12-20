---
title: "Worklog Tuần 5"
date: 2024-10-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Mục tiêu tuần 5:

* Tìm hiểu mô hình chia sẻ trách nhiệm
* Tìm hiểu tổng quan về AWS IAM và các phương pháp quản lý định danh, phân quyền truy cập tài nguyên AWS theo nguyên tắc quyền tối thiểu
* Tìm hiểu Amazon Cognito, phân biệt User Pool và Identity Pool trong việc xác thực và cấp quyền cho người dùng ứng dụng
* Tìm hiểu AWS Organizations và AWS Identity Center (SSO) để quản lý nhiều tài khoản AWS và quyền truy cập tập trung
* Tìm hiểu AWS KMS và AWS Security Hub, hiểu vai trò của mã hóa dữ liệu và kiểm tra bảo mật trên AWS
* Nghiên cứu các bài thực hành về IAM Role, IAM Permission Boundary, Resource Tag, Security Hub, SSO và KMS

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu mô hình chia sẻ trách nhiệm <br> - Tìm hiểu AWS Identity and Access Management (IAM) <br> - Tìm hiểu IAM Policy, Identity-based Policy, Resource-based Policy và nguyên tắc ưu tiên Deny tường minh<br> - Tìm hiểu IAM Role, Assume Role, AWS STS | 26/10/2026 | 26/10/2026 | <https://youtu.be/tsobAlSg19g?si=DbBHDXgPNlJbEpeJ/> <br> <br> <https://youtu.be/N_vlJGAqZxo?si=LNdi8krah0IeTM2x/> |
| 3 | - Tìm hiểu Amazon Cognito <br> - Tìm hiểu AWS Organization <br>- Tìm hiểu AWS IAM Identity Center (SSO) | 27/10/2026 | 27/10/2026 | <https://youtu.be/pZ2fgEFK3Vs?si=OdzBr02cuOCBXnh8/> <br> <br> <https://youtu.be/5oQY8Rogz9Y?si=mKh3ZOJXP91xtBk1/> <br> <br> <https://youtu.be/NW1xrMkNMjU?si=NjqligIsU8520lzV/> |
| 4 | - Tìm hiểu AWS Key Management Service (KMS) <br>- Tìm hiểu AWS Security Hub | 28/10/2026 | 28/10/2026 | <https://youtu.be/GMihNQojhZc?si=oJ-ox8CHuUPVx4R2/> <br> <br> <https://youtu.be/clj2E0rNBEs?si=kgyooMztlK_-NpCR/> |
| 5 | - **Thực hành:**<br>&emsp; + Tạo IAM Group, IAM User, IAM Role và Assume Role<br>&emsp; + Tạo User quản trị EC2, RDS và Group quản trị; cấu hình Switch Role và IAM Role Condition giới hạn theo IP, thời gian<br>&emsp; + Tìm hiểu sử dụng Access Key và IAM Role cho ứng dụng chạy trên EC2<br>&emsp; + Tạo Policy giới hạn quyền, thiết lập IAM Permission Boundary và kiểm tra quyền của IAM User<br>&emsp; + Sử dụng Tag bằng Console và CLI, lọc tài nguyên theo Tag và tìm hiểu Resource Groups.<br>&emsp; + Tìm hiểu quản lý EC2 qua Resource Tag bằng IAM Policy và IAM Role | 29/10/2026 | 29/10/2026 | <https://youtu.be/0SdpD2GPYz4?si=g1pWssjWcD56pWeV> |
| 6 | - **Thực hành:**<br>&emsp; + Tìm hiểu các bước kích hoạt AWS Security Hub và theo dõi điểm của từng bộ tiêu chuẩn bảo mật.<br>&emsp; + Tìm hiểu cách tạo AWS Account trong AWS Organizations, thiết lập OU, cấu hình và kiểm tra AWS IAM Identity Center (SSO)<br>&emsp; + Nghiên cứu KMS Workshop: thiết lập môi trường, mã hóa với AWS KMS, Key Policy, best practices và giám sát việc sử dụng KMS | 30/10/2026 | 30/10/2026 | <https://youtu.be/0SdpD2GPYz4?si=g1pWssjWcD56pWeV> |


### Kết quả đạt được tuần 5:

* Hiểu được cơ bản về mô hình chia sẻ trách nhiệm (Shared Responsibility Model):
    * Trách nhiệm của AWS: chịu trách nhiệm các dịch vụ tính toán, lưu trữ, dữ liệu, mạng, phần cứng vật lý, hạ tầng toàn cầu (Regions, AZs, Edge Locations)
    * Trách nhiệm của Khách hàng: chịu trách nhiệm cấu hình, áp dụng best practice, sử dụng các dịch vụ để đảm bảo bảo mật cho ứng dụng, dữ liệu
    * Sự phân chia trách nhiệm theo từng loại dịch vụ:
        * Các dịch vụ hạ tầng (ví dụ: Amazon EC2): Khách hàng chịu trách nhiệm cấu hình hầu hết mọi thứ từ hệ điều hành, tường lửa, vá lỗi đến ứng dụng và dữ liệu
        * Nhóm dịch vụ quản lý kết hợp (ví dụ: RDS): AWS quản lý cơ sở dữ liệu và hệ điều hành, khách hàng tập trung vào kết nối đến để sử dụng, tối ưu truy vấn, phát triển ứng dụng
        * Nhóm dịch vụ quản lý hoàn toàn (ví dụ: Amazon S3): AWS quản lý hạ tầng, khách hàng tập trung vào mã hóa, lựa chọn dịch vụ, nơi đặt để tối ưu chi phí

* Hiểu được vai trò của AWS IAM trong việc kiểm soát quyền truy cập vào các dịch vụ và tài nguyên AWS:
  * Root Account: có toàn quyền truy cập; hiểu các lưu ý bảo vệ thông tin xác thực và hạn chế sử dụng Root Account cho công việc thường ngày.
  * IAM User và IAM Group: hiểu cách tổ chức người dùng, gán quyền thông qua IAM Policy và việc IAM User mặc định không có quyền.
  * IAM Policy: hiểu cấu trúc Policy (dạng JSON), phân biệt Identity based Policy và Resource based Policy, nắm được nguyên tắc Deny tường minh được ưu tiên hơn Allow.
  * IAM Role: hiểu cơ chế Assume Role, cách AWS STS cung cấp thông tin xác thực tạm thời; hiểu vai trò của IAM Role đối với việc truy cập giữa các tài khoản AWS và ứng dụng chạy trên EC2.

* Hiểu Amazon Cognito là dịch vụ hỗ trợ xác thực, cấp phép và quản lý người dùng cho ứng dụng web và di động:
  * User Pool: hỗ trợ đăng ký, đăng nhập và xác thực người dùng, bao gồm đăng nhập thông qua nhà cung cấp danh tính bên thứ ba.
  * Identity Pool: hỗ trợ cấp quyền truy cập các dịch vụ AWS.
  * Hiểu cách kết hợp User Pool và Identity Pool để truy cập các tài nguyên AWS.

* Hiểu vai trò của AWS Organization trong việc quản lý tập trung nhiều AWS Account, tổ chức tài khoản theo Organization Unit (OU) và thanh toán tập trung (Consolidated Billing).
* Nắm được mục đích của Service Control Policy (SCP) trong việc giới hạn quyền tối đa của các IAM User và IAM Role thuộc tài khoản thành viên.
* Hiểu AWS IAM Identity Center (SSO) hỗ trợ quản lý quyền truy cập tập trung, nắm được vai trò của Identity Source và Permission Set trong việc cấp quyền cho User và Group trên nhiều AWS Account.

* Hiểu AWS KMS là dịch vụ tạo và quản lý encryption key phục vụ bảo vệ dữ liệu trên AWS. Nắm được vai trò của Customer Manage Key (CMK) và Data Key trong quá trình mã hóa, giải mã dữ liệu.

* Hiểu AWS Security Hub hỗ trợ kiểm tra cấu hình bảo mật liên tục theo AWS best practices và các tiêu chuẩn ngành như PCIDSS; biết mục đích của điểm bảo mật trong việc xác định tài nguyên cần chú ý.

* Nắm được quy trình thực hành các nội dung quản lý định danh và bảo mật trên AWS:
  * Tạo IAM User, IAM Group, IAM Role và cấu hình Assume Role.
  * Cấu hình IAM Role Condition để giới hạn truy cập theo IP và thời gian; tìm hiểu cách sử dụng IAM Role cho ứng dụng trên EC2.
  * Thiết lập IAM Permission Boundary để giới hạn quyền tối đa của IAM User.
  * Sử dụng Tag và Resource Groups để tổ chức tài nguyên.
  * Kích hoạt Security Hub, theo dõi điểm bảo mật và tìm hiểu quy trình thiết lập SSO trên AWS Organizations.
  * Nắm sơ bộ các bước trong KMS Workshop: xác định Key Policy, mã hóa và giám sát việc sử dụng KMS.
