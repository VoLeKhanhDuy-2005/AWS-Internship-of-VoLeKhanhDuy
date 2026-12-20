---
title: "Worklog Tuần 8"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu kiến trúc Data Lake trên AWS và các dịch vụ liên quan: Amazon S3, Kinesis Data Firehose, AWS Glue, Amazon Athena, Amazon Quick
* Thực hành xây dựng Data Lake: thu thập, lưu trữ, tạo Data Catalog, chuyển đổi, phân tích và trực quan hóa dữ liệu
* Tìm hiểu Amazon DynamoDB và các nội dung trong DynamoDB Immersion Day: các lab thực hành, mô hình hóa dữ liệu NoSQL
* Thực hành các thao tác cơ bản với Amazon DynamoDB bằng Console, CloudShell và Python (AWS SDK)
* Thực hành phân tích chi phí và hiệu năng sử dụng với AWS Glue và Amazon Athena

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu tổng quan về Data Lake.<br>- **Thực hành:** Data Lake on AWS (phần 1)<br>&emsp; + Tạo IAM Role và Policy.<br>&emsp; + Tạo S3 bucket, Firehose stream.<br>&emsp; + Tạo dữ liệu mẫu. | 16/11/2026 | 16/11/2026 | <https://000035.awsfcaj.com/vi/> |
| 3 | - **Thực hành:** Data Lake on AWS (phần 2)<br>&emsp; + Tạo Data Catalog bằng Glue Crawler, kiểm tra dữ liệu.<br>&emsp; + Chuyển đổi dữ liệu.<br>&emsp; + Phân tích bằng Athena, trực quan hóa bằng Amazon Quick.<br>&emsp; + Dọn dẹp tài nguyên. | 17/11/2026 | 17/11/2026 | <https://000035.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu tổng quan về Amazon DynamoDB qua DynamoDB Immersion Day:<br>&emsp; + Đặc điểm của DynamoDB (key-value, document).<br>&emsp; + Các nhóm workshop: Hands-on Labs, Advanced Design Patterns, Design Challenges, Change Data Capture, Global Tables, Event Driven Architecture. | 18/11/2026 | 18/11/2026 | <https://000039.awsstudygroup.com/> |
| 5 | - Tìm hiểu các khái niệm cơ bản của DynamoDB: Primary Key, Secondary Index, Read Consistency, Read/Write Capacity Mode.<br>- **Thực hành:** Làm việc với Amazon DynamoDB<br>&emsp; + Dùng Console và CloudShell: tạo table, ghi, đọc, cập nhật, truy vấn dữ liệu, tạo và truy vấn Global Secondary Index.<br>&emsp; + Dùng AWS SDK (Python): các thao tác CRUD, query, scan.<br>&emsp; + Dọn dẹp tài nguyên. | 19/11/2026 | 19/11/2026 | <https://000060.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu AWS Glue và Amazon Athena.<br>- **Thực hành:** Phân tích chi phí và hiệu năng sử dụng với AWS Glue và Amazon Athena<br>&emsp; + Chuẩn bị, xây dựng và kiểm tra cơ sở dữ liệu.<br>&emsp; + Phân tích dữ liệu, chi phí, tagging và phân bổ chi phí, usage.<br>&emsp; + Dọn dẹp tài nguyên. | 20/11/2026 | 20/11/2026 | <https://000040.awsfcaj.com/vi/1-introduce/> |

### Kết quả đạt được tuần 8:

* Hiểu tổng quan về Data Lake:
  * Là kiến trúc lưu trữ dữ liệu tập trung trên Amazon S3, chứa lượng lớn dữ liệu thô, bán cấu trúc và đã xử lý, phục vụ phân tích, machine learning và business intelligence
  * Ba tính chất chính: thu thập mọi loại dữ liệu, đa người dùng, truy cập linh hoạt (batch, SQL tương tác, near-real-time,...)
  * Trong lab: AWS Glue làm data catalog và công cụ ETL, Amazon Athena truy vấn dữ liệu bằng SQL chuẩn, Amazon Quick tạo dashboard

* Thực hành xây dựng Data Lake:
  * Chuẩn bị IAM Role và Policy, tạo S3 bucket, Firehose stream và dữ liệu mẫu (dữ liệu streaming thiết bị của một công ty âm nhạc)
  * Tạo Data Catalog bằng Glue Crawler và kiểm tra dữ liệu đã thu thập
  * Chuyển đổi dữ liệu, phân tích bằng Athena và trực quan hóa bằng Amazon Quick
  * Dọn dẹp tài nguyên sau bài lab

* Hiểu tổng quan về Amazon DynamoDB:
  * Là cơ sở dữ liệu NoSQL dạng key-value và document, độ trễ mili giây ở mọi quy mô
  * DynamoDB Immersion Day gồm các workshop: Hands-on Labs (CLI và Console), Advanced Design Patterns, Design Challenges (đánh đổi khi thiết kế mô hình dữ liệu), Change Data Capture, Global Tables (ứng dụng serverless đa Region), kiến trúc hướng sự kiện với DynamoDB Streams và Lambda, tích hợp zero-ETL sang OpenSearch và Amazon Bedrock
  * Nên bắt đầu từ Hands-on Labs nếu mới làm quen với DynamoDB

* Hiểu và thực hành Amazon DynamoDB:
  * Nắm các khái niệm cốt lõi: Primary Key, Secondary Index (Global Secondary Index), quy tắc đặt tên và kiểu dữ liệu, Read Consistency, Read/Write Capacity Mode
  * Biết cách tạo table, ghi, đọc, cập nhật và truy vấn dữ liệu trên Console và CloudShell, tạo và truy vấn Global Secondary Index
  * Biết cấu hình AWS CLI và dùng Python (AWS SDK) để thực hiện các thao tác tạo table, ghi, đọc, cập nhật, xóa dữ liệu, truy vấn (query) và quét (scan)
  * Dọn dẹp tài nguyên sau bài lab

* Hiểu và thực hành phân tích chi phí và hiệu năng sử dụng với AWS Glue và Amazon Athena:
  * AWS Glue là dịch vụ chuẩn bị dữ liệu cho ETL (Extract - Transform - Load), có Glue Studio để tạo và theo dõi quy trình ETL, Glue DataBrew để làm sạch dữ liệu không cần viết code
  * Luồng hoạt động: dữ liệu trên S3 được Glue Crawler tạo thành bảng, ETL chuyển sang định dạng Parquet lưu vào S3, Crawler tạo catalog và dùng Athena để truy vấn
  * Lưu ý: Glue cần quyền GetObject/PutObject trên S3, S3 chứa kết quả truy vấn của Athena phải cùng Region với Athena
  * Trong lab làm việc trực tiếp trên file Parquet có sẵn để phân tích chi phí, tagging, phân bổ chi phí và usage, theo AWS Well-Architected Framework
  * Dọn dẹp tài nguyên sau bài lab
