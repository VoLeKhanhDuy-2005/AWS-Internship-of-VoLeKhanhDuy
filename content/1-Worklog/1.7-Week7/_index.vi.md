---
title: "Worklog Tuần 7"
date: 2026-11-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Ôn tập các khái niệm nền tảng về cơ sở dữ liệu, phân biệt RDBMS/NoSQL và OLTP/OLAP
* Tìm hiểu Amazon RDS, Amazon Aurora, Amazon Redshift và Amazon ElastiCache
* Thực hành khởi tạo RDS, sao lưu và phục hồi dữ liệu
* Thực hành chuyển đổi schema và di chuyển cơ sở dữ liệu Oracle lên Aurora (tương thích PostgreSQL) bằng AWS SCT và AWS DMS

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Ôn tập các khái niệm cơ bản về cơ sở dữ liệu:<br>&emsp; + Primary Key, Foreign Key, Index, Partition, Execution Plan, Log, Buffer.<br>&emsp; + RDBMS và NoSQL, OLTP và OLAP. | 09/11/2026 | 09/11/2026 | <http://www.youtube.com/watch?v=OOD2RwWuLRw> |
| 3 | - Tìm hiểu Amazon RDS và Amazon Aurora:<br>&emsp; + RDS: Automated Backup, Multi-AZ, Read Replica.<br>&emsp; + Aurora: Cluster Volume, Backtrack, Fast Cloning, Global Database. | 10/11/2026 | 10/11/2026 | <http://www.youtube.com/watch?v=qbrobQZrokY> |
| 4 | - Tìm hiểu Amazon Redshift và Amazon ElastiCache:<br>&emsp; + Redshift: kiến trúc MPP, Columnar Storage, Redshift Spectrum.<br>&emsp; + ElastiCache: Redis, Memcached, caching logic. | 11/11/2026 | 11/11/2026 | <http://www.youtube.com/watch?v=UvdiRW34aNI> |
| 5 | - **Thực hành:** Amazon RDS<br>&emsp; + Tạo VPC, Security Group, DB Subnet Group, RDS và EC2.<br>&emsp; + Triển khai ứng dụng, sao lưu và phục hồi dữ liệu.<br>&emsp; + Dọn dẹp tài nguyên. | 12/11/2026 | 12/11/2026 | <https://000005.awsfcaj.com/vi/> |
| 6 | - **Thực hành:** Database Schema Conversion & Migration<br>&emsp; + Chuẩn bị môi trường, cài đặt SCT.<br>&emsp; + Chuyển đổi schema Oracle sang Aurora (tương thích PostgreSQL).<br>&emsp; + Di chuyển dữ liệu bằng DMS, dọn dẹp tài nguyên. | 13/11/2026 | 13/11/2026 | <https://000043.awsfcaj.com/> |

### Kết quả đạt được tuần 7:

* Nắm được các khái niệm nền tảng về cơ sở dữ liệu:
  * Primary Key, Foreign Key, Normalization, Index, Partition, Execution Plan, Log, Buffer
  * RDBMS (schema cố định, ACID, mở rộng dọc) và NoSQL (schema động, BASE, mở rộng ngang)
  * OLTP phục vụ xử lý giao dịch, OLAP (Data Warehouse) phục vụ phân tích

* Hiểu Amazon RDS và Amazon Aurora:
  * RDS là dịch vụ cơ sở dữ liệu quan hệ được quản lý, dùng cho OLTP, hỗ trợ Automated Backup, Multi-AZ (đồng bộ, failover tự động) và Read Replica (bất đồng bộ, giảm tải đọc)
  * Aurora sao chép ở tầng lưu trữ trên 3 AZ, không có replication lag, hiệu năng cao hơn RDS, có thêm Backtrack, Fast Cloning, Global Database

* Hiểu Amazon Redshift và Amazon ElastiCache:
  * Redshift là kho dữ liệu cho OLAP, dùng kiến trúc MPP và lưu trữ dạng cột, Redshift Spectrum truy vấn dữ liệu trên S3
  * ElastiCache là bộ nhớ đệm (Redis, Memcached) đặt trước DB để tăng tốc độ đọc, cần tự thiết kế caching logic

* Thực hành Amazon RDS:
  * Biết cách tạo RDS trong VPC với DB Subnet Group, kết nối với ứng dụng trên EC2
  * Biết cách sao lưu, phục hồi bằng Snapshot và dọn dẹp tài nguyên

* Thực hành chuyển đổi schema và di chuyển dữ liệu:
  * SCT chuyển đổi schema và code object sang định dạng tương thích với DB đích
  * DMS di chuyển dữ liệu từ nguồn sang đích trong khi DB nguồn vẫn hoạt động
  * Biết quy trình: cài SCT, chuyển đổi schema, tạo replication instance, endpoint, migration task, kiểm tra dữ liệu và dọn dẹp tài nguyên
