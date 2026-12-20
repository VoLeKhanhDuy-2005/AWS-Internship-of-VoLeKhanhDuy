---
title: "Worklog Tuần 4"
4date: 2026-10-23
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu tổng quan về Amazon S3: Khái niệm, đặc điểm, cách thức hoạt động, S3 Access Points, các lớp lưu trữ, quản lý vòng đời dữ liệu
* Tìm hiểu về Host Static Website & CORS trên S3, cách kiểm soát quyền truy cập, Amazon Glacier và Object Lock
* Tìm hiểu về AWS Snow Family: Mục đích, các thiết bị chính
* Tìm hiểu các chiến lược khắc phục thảm họa, chiến lược phục hồi chính trên AWS
* Tìm hiểu về AWS Backup: Khái niệm, đặc điểm, lưu ý để tối ưu chi phí
* Tìm hiểu cách sử dụng dịch vụ VM Import/Export để import các máy ảo từ môi trường ảo hóa vào Amazon EC2 và ngược lại
* Tìm hiểu cách sử dụng Amazon FSx for Windows File Server để cung cấp bộ lưu trữ dùng chung

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu tổng quan về Amazon S3 <br>- Tìm hiểu về Host Static Website & CORS trên S3<br>- Tìm hiểu các cơ chế kiểm soát quyền truy cập<br>- Tìm hiểu về Amazon S3 Glacier và Object Lock. | 19/10/2026   | 19/10/2026      |<https://youtu.be/_yunukwcAwc?si=NFxIUPppigcONm5w/> <br> <br> <https://youtu.be/mPBjB6Ltl_Q?si=yyGb74_4TaX8jWhE/>|
| 3   | - **Thực hành:**<br>&emsp; + Sử dụng dịch vụ VM Import/Export để import các máy ảo từ môi trường ảo hóa vào Amazon EC2 và ngược lại.<br>&emsp; + Dọn dẹp các tài nguyên liên quan sau khi hoàn thành bài thực hành | 20/10/2026 | 20/10/2026 | <https://000014.awsfcaj.com/vi/1-deploy-application-server/> <br> <br> <https://000014.awsfcaj.com/vi/2-import-vm-to-aws/> <br> <br> <https://000014.awsfcaj.com/vi/3-export-vm-from-aws/> <br> <br> <https://000014.awsfcaj.com/vi/4-clean-up/> |
| 4   | - Tìm hiểu tổng quan về AWS Snow Family:<br>&emsp; + Mục đích sử dụng <br>&emsp; + Các trường hợp sử dụng.<br>&emsp; + Các thiết bị chính<br>- Tìm hiểu về AWS Storage Gateway:<br>&emsp; + Mô hình Hybrid Storage kết hợp hệ thống lưu trữ on-premises với AWS.<br>&emsp; + File Gateway và các giao thức NFS, SMB.<br>&emsp; + Volume Gateway và giao thức iSCSI.<br>&emsp; + Tape Gateway và cơ chế lưu trữ băng từ ảo | 21/10/2026   | 21/10/2026      | <https://youtu.be/YXn8Q_Hpsu4?si=22-2X8JCW28cCVhV/> |
| 5 | - Tìm hiểu về chiến lược khắc phục thảm họa (Disaster Recovery):<br>&emsp; + Recovery Time Objective (RTO).<br>&emsp; + Recovery Point Objective (RPO).<br>&emsp; + Backup and Restore.<br>&emsp; + Pilot Light.<br>&emsp; + Low Capacity Active-Active.<br>&emsp; + Full Capacity Active-Active.<br>- Tìm hiểu tổng quan về AWS Backup:<br>&emsp; + Khả năng quản lý và tự động hóa các tác vụ sao lưu tập trung.<br>&emsp; + Các dịch vụ AWS được hỗ trợ sao lưu.<br>&emsp; + Lập lịch, cấu hình chính sách và giám sát các tác vụ sao lưu.<br>&emsp; + Thiết lập thời gian lưu giữ bản sao lưu (Retention) để tối ưu chi phí lưu trữ. | 22/10/2026 | 22/10/2026 | <https://youtu.be/YXn8Q_Hpsu4?si=l28KdBJsCOTt9oaC/> |
| 6 | - Tìm hiểu về Amazon FSx for Windows File Server:<br>&emsp; + Khái niệm và mục đích sử dụng.<br>&emsp; + Khả năng cung cấp bộ lưu trữ tập tin dùng chung.<br>&emsp; + Cách sử dụng Amazon FSx for Windows File Server để cung cấp bộ lưu trữ dùng chung.<br>- Tổng hợp và ôn tập các kiến thức về lưu trữ, sao lưu, khôi phục dữ liệu và di chuyển máy ảo trên AWS. | 23/10/2026 | 23/10/2026 | <https://000025.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

* Hiểu tổng quan về Amazon S3: 
  * Là dịch vụ lưu trữ đối tượng
  * Phù hợp với dữ liệu dạng ghi một lần, đọc nhiều lần (Write Once Read Many - WORM)
  * Dung lượng lưu trữ không giới hạn, dung lượng tối đa cho mỗi object là 5 TB 
  * Dữ liệu mặc định được nhân bản trên 3 Availability Zones trong cùng một Region
  * Hỗ trợ kích hoạt sự kiện tự động
  * Độ bền dữ liệu và độ sẵn sàng cao
  * Hỗ trợ Multipart Upload để tải lên các file có dung lượng lớn
  * Cách thức hoạt động: dùng HTTP PUT để tải lên và GET để tải về
  * Access Points: Cho phép tạo nhiều điểm truy cập với các hostname khác nhau trỏ về cùng một bucket duy nhất. Từ đó dễ dàng gán quyền riêng biệt cho từng ứng dụng 
  * Các lớp lưu trữ (Storage Classes): S3 Standard (dữ liệu được truy cập thường xuyên), S3 Standard - Infrequent Access (IA) (dữ liệu ít truy cập), S3 Intelligent-Tiering (Tự động di chuyển object giữa các lớp lưu trữ dựa trên hành vi truy cập thực tế để tiết kiệm chi phí), S3 One Zone - IA (dữ liệu ít truy cập, chỉ lưu trữ trên 1 AZ), Glacier / Archive Classes (lưu trữ dài hạn, rất ít khi đọc đến)
  * Quản lý vòng đời dữ liệu (Object Lifecycle Management): Cho phép thiết lập các quy tắc tự động chuyển đổi dữ liệu giữa các lớp lưu trữ hoặc xóa dữ liệu sau một khoảng thời gian nhất định (tính từ ngày object được tạo ra)

* Hiểu được tính năng Host Static Website & CORS trên S3, Kiểm soát quyền truy cập và Glacier:
  * Static Website: S3 có tính năng hỗ trợ host các trang web tĩnh
  * CORS (Cross-Origin Resource Sharing): Cơ chế cho phép các tài nguyên (như fonts, Javascript,...) của một trang web có thể được truy vấn từ một domain khác với domain của trang đó
  * Kiểm soát quyền truy cập S3:
    * Access Control List (ACL): Cơ chế kiểm soát quyền cũ (gắn ở cả mức bucket và từng object)
    * S3 Bucket Policy và IAM Policy: Hiện nay được dùng phổ biến hơn để quản lý tập trung thông qua việc gán policy trực tiếp vào S3 bucket
  * S3 Endpoint & S3 Versioning:
    * S3 Endpoint: Cho phép truy cập vào S3 thông qua mạng nội bộ của AWS (IP Private) thay vì đi qua internet
    * S3 Versioning: Lưu giữ nhiều phiên bản của một object giúp khôi phục dữ liệu khi bị xóa/ghi đè nhầm hoặc bị tấn công bởi Ransomware (mã hóa object)
  * Amazon S3 Glacier: lớp lưu trữ có chi phí rẻ, dùng cho dữ liệu lưu trữ dài hạn không yêu cầu truy xuất trực tiếp. Muốn đọc dữ liệu từ Glacier, phải thực hiện thao tác Retrieve đưa về các lớp lưu trữ thông thường
  * Object Lock: Tính năng khóa đối tượng, ngăn chặn hoàn toàn việc xóa hoặc chỉnh sửa dữ liệu

* Hiểu tổng quan về AWS Snow Family:
  * Dùng cho các trường hợp chuyển dữ liệu dung lượng lớn mà băng thông internet không đáp ứng được hoặc độ trễ qua đường truyền cao. Dữ liệu được ghi vào thiết bị phần cứng vật lý chuyên dụng rồi vận chuyển (ship) trực tiếp đến AWS
  * Các thiết bị chính:
    * AWS Snowball (80 TB)
    * AWS Snowball Edge (100 TB)
    * AWS Snowmobile (lên đến Exabyte)
  * AWS Storage Gateway: 
    * Giải pháp Hybrid Storage giúp kết hợp hệ thống lưu trữ tại chỗ với dung lượng của AWS
    * Ba phương thức kết nối chính:
      * File Gateway (kết nối tập tin): Thông qua giao thức NFS và SMB, dữ liệu đồng bộ trực tiếp lên S3 dưới dạng các object
      * Volume Gateway (kết nối ổ đĩa): Cung cấp lưu trữ dạng khối thông qua giao thức iSCSI, hỗ trợ tạo EBS Snapshot
      * Tape Gateway (kết nối băng từ): cung cấp thư viện băng từ ảo qua giao thức iSCSI, hỗ trợ lưu trữ dữ liệu trên S3 hoặc Glacier

* Chiến lược Khắc phục thảm họa (Disaster Recovery)
  * RTO (Recovery Time Objective - Thời gian phục hồi mục tiêu): Thời gian cần thiết để phục hồi dịch vụ trở lại trạng thái bình thường
  * RPO (Recovery Point Objective - Thời điểm phục hồi mục tiêu): Khoảng thời gian tối đa mà dữ liệu có thể bị mất
* Bốn chiến lược phục hồi chính trên AWS
  * Backup and Restore: Sao lưu và khôi phục
  * Pilot Light: Mô hình Active-Standby (máy chủ truyền thống hoặc máy chủ AWS 1 trong 2 sẽ Active, khi có sự cố máy còn lại Active)
  * Low Capacity Active-Active: tương tự Pilot Light nhưng khoảng 80% máy chủ truyền thống, 20% máy chủ AWS
  * Full Capacity Active-Active: Hai hệ thống hoạt động đồng thời

* Hiểu tổng quan về AWS Backup:
  * Dịch vụ quản lý tác vụ sao lưu tập trung trên AWS, giúp thay thế các máy chủ backup truyền thống
  * Hỗ trợ lập lịch, cấu hình chính sách, giám sát việc backup cho Amazon EC2, EBS, RDS, DynamoDB EFS và Storage Gateway Volumes
  * Cần chú ý thiết lập thời gian giữ lại bản sao lưu (Retention) hợp lý để tối ưu chi phí lưu trữ

* Biết cách sử dụng dịch vụ VM Import/Export để import các máy ảo từ môi trường ảo hóa vào Amazon EC2 và ngược lại:
  * Biết cách khởi tạo instance trên môi trường ảo hóa on-premises với hệ điều hành Ubuntu Desktop
  * Biết cách xuất máy ảo từ VMWare Workstation để chuẩn bị cho việc chuyển đổi lên nền tảng AWS
  * Biết cách dùng Amazon S3 để lưu trữ các tập tin máy ảo đã được xuất từ môi trường ảo hóa on-premises
  * Biết cách tạo một IAM role (tên vmimport) và import máy ảo đã được tải lên Amazon S3 bucket thành Amazon Machine Image
  * Biết cách triển khai EC2 instance từ AMI vừa được import
  * Biết cách tạo S3 Bucket để lưu trữ bản Export, cấu hình Block Public Access, Access Control List cho S3
  * Biết cách export máy ảo từ EC2 Instance và lưu vào S3
  * Biết cách sử dụng AWS CLI để export máy ảo từ AMI
  * Dọn dẹp tài nguyên đã tạo ở bài lab theo thứ tự: Xóa EC2 Instance, xóa AMI, xóa Volume, xóa S3 Bucket, tạm giữ IAM Role để sử dụng trong tương lai

* Biết cách dùng Amazon FSx for Windows File Server để cung cấp bộ lưu trữ dùng chung