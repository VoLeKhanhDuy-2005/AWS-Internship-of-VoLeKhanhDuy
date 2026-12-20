---
title: "Worklog Tuần 6"
date: 2026-11-06
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu AWS Security Hub: Khái niệm, chi phí, các tiêu chuẩn bảo mật
* Thực hành kích hoạt Security Hub, xem điểm từng bộ tiêu chuẩn và dọn dẹp tài nguyên
* Thực hành tối ưu chi phí EC2 bằng AWS Lambda: tự động tắt/bật EC2 instance theo lịch, thông báo qua Slack
* Tìm hiểu và thực hành quản lý tài nguyên bằng Tag và AWS Resource Groups

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu tổng quan về AWS Security Hub và các tiêu chuẩn bảo mật.<br>- **Thực hành:**<br>&emsp; + Kích hoạt Security Hub.<br>&emsp; + Xem điểm từng bộ tiêu chuẩn.<br>&emsp; + Dọn dẹp tài nguyên. | 02/11/2026 | 02/11/2026 | <https://000018.awsfcaj.com/vi/> |
| 3 | - **Thực hành:** Tối ưu chi phí EC2 với Lambda (phần chuẩn bị)<br>&emsp; + Tạo VPC, Security Group, EC2 instance.<br>&emsp; + Tạo Incoming Webhook trên Slack.<br>&emsp; + Gắn tag cho instance và tạo IAM Role cho Lambda. | 03/11/2026 | 03/11/2026 | <https://000022.awsfcaj.com/> |
| 4 | - **Thực hành:** Tối ưu chi phí EC2 với Lambda (phần triển khai)<br>&emsp; + Tạo 2 Lambda function (Python) để tắt và bật EC2 instance theo lịch.<br>&emsp; + Kiểm tra kết quả.<br>&emsp; + Dọn dẹp tài nguyên. | 04/11/2026 | 04/11/2026 | <https://000022.awsfcaj.com/5-createlambdafunction/> |
| 5 | - Tìm hiểu tổng quan về Tag và AWS Resource Groups.<br>- **Thực hành:** Sử dụng Tag trên Console<br>&emsp; + Tạo EC2 instance kèm thẻ.<br>&emsp; + Quản lý thẻ với tài nguyên AWS.<br>&emsp; + Lọc tài nguyên theo thẻ. | 05/11/2026 | 05/11/2026 | <https://000027.awsfcaj.com/vi/> |
| 6 | - **Thực hành:**<br>&emsp; + Sử dụng thẻ với AWS CLI.<br>&emsp; + Tạo Resource Group.<br>&emsp; + Dọn dẹp tài nguyên. | 06/11/2026 | 06/11/2026 | <https://000027.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 6:

* Hiểu tổng quan về AWS Security Hub:
  * Là nơi tổng hợp, sắp xếp và phân độ ưu tiên các cảnh báo bảo mật từ nhiều dịch vụ AWS (như GuardDuty, Inspector, Macie) và từ giải pháp của đối tác
  * Hiển thị rủi ro trên trang tổng quan trực quan, tự động kiểm tra tuân thủ theo các thực nghiệm tối ưu của AWS và các tiêu chuẩn thị trường
  * Chi phí tính theo số lần kiểm tra bảo mật và số sự kiện tấn công được tìm thấy, thường dưới 1 USD/tháng nếu chỉ dùng để thử nghiệm

* Thực hành Security Hub:
  * Biết cách kích hoạt Security Hub và xem điểm từng bộ tiêu chuẩn bảo mật
  * Dọn dẹp tài nguyên sau khi hoàn thành bài thực hành

* Thực hành tối ưu chi phí EC2 với AWS Lambda:
  * Chuẩn bị môi trường (VPC, Security Group, EC2), tạo Incoming Webhook Slack, gắn tag environment_auto cho instance và tạo IAM Role cấp quyền cho Lambda
  * Viết 2 Lambda function bằng Python: một hàm quét và tắt các EC2 instance có tag, một hàm bật lại các instance đó
  * Lab dùng lịch theo tần suất (rate-based, ví dụ mỗi 8 và 9 giờ) để kiểm tra nhanh; thực tế production nên dùng lịch cron để chạy đúng giờ cố định (ví dụ bật 08:00, tắt 18:00 từ Thứ 2 đến Thứ 6)
  * Kiểm tra kết quả và dọn dẹp tài nguyên sau bài lab

* Hiểu và thực hành quản lý tài nguyên bằng Tag và Resource Groups:
  * Tag là nhãn gồm Key và Value (tùy chọn) gắn vào tài nguyên AWS, dùng để phân loại theo mục đích, chủ sở hữu hoặc môi trường và nhanh chóng xác định tài nguyên cần tìm
  * Biết cách tạo EC2 instance kèm thẻ, quản lý và lọc tài nguyên theo thẻ trên Console, cũng như sử dụng thẻ với AWS CLI
  * AWS Resource Groups cho phép quản lý và tự động hóa thao tác cho nhiều tài nguyên cùng lúc, tạo theo Tag hoặc theo CloudFormation stack
  * Biết cách tạo Resource Group và dọn dẹp tài nguyên sau bài lab
