---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Họp nhóm cùng nhóm Thiết kế, thống nhất đề tài SpeakApp, phạm vi bài toán, phân chia hai nhóm Thiết kế và Triển khai.
* Nắm kiến trúc serverless 6 lớp và luồng xử lý từ giao diện web đến AI hội thoại giọng nói, tập trung phần backend.
* Tìm hiểu các dịch vụ phía backend: DynamoDB, Cognito, API Gateway + Lambda, STS, SQS + Lambda Worker, Bedrock Nova 2.5 Sonic.
* Lập danh sách quyền tối thiểu của Lambda API và Lambda Worker để Người 2 tạo IAM role ở tuần 10.
* Thống nhất với Người 2 các thông số kết nối và thứ tự dựng tài nguyên theo phụ thuộc.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Họp nhóm cùng nhóm Thiết kế: thống nhất đề tài SpeakApp, phạm vi bài toán và các phần ngoài phạm vi workshop; phân chia nhóm Thiết kế và nhóm Triển khai (Người 1 backend, Người 2 DevOps).<br>- Đọc tài liệu tổng quan workshop, tập trung các phần Cognito, API, Lambda, DynamoDB.<br>- Đăng nhập Console bằng IAM user (nguoi1-backend), lưu thông tin đăng nhập, chọn Region Tokyo và thử mở CloudShell. | 23/11/2026 | 23/11/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |
| 3 | - Tìm hiểu luồng xin phiên thoại (Voice Broker): kiểm tra hạn mức, assume IAM role Sonic qua STS với session policy, trả credentials ngắn hạn cho trình duyệt.<br>- Tìm hiểu API Gateway với Lambda proxy integration và Cognito Authorizer xác thực JWT.<br>- Tìm hiểu Amazon Bedrock với Nova 2.5 Sonic: dùng cho cả hội thoại giọng nói và phân tích lỗi. | 24/11/2026 | 24/11/2026 | <https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw><br><https://aws.amazon.com/bedrock/><br><https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html><br><https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-5-sonic.html> |
| 4 | - Tìm hiểu DynamoDB: thiết kế 4 bảng (Topics, VoiceSessions, Transcripts, Mistakes), partition key và sort key; thiết kế một bảng nhiều loại mục cho VoiceSessions (SESSION, LOCK#ACTIVE, DAY, SYSTEM/CONFIG, SLOT); conditional write, TransactWriteItems, TTL với ttlDeleteAfter, Query, Scan, ConsistentRead.<br>- Tìm hiểu Cognito User Pool: app client dạng SPA, đăng nhập bằng Email, tự đăng ký, Return URL, cấu trúc JWT. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html><br><https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html><br><https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis-iam.html><br><https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html><br><https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html> |
| 5 | - Tìm hiểu SQS và DLQ, Lambda SQS trigger (batch size, maximum concurrency) để giữ hạn mức phiên cho người dùng.<br>- Tìm hiểu cách Worker gọi InvokeModelWithBidirectionalStream (mở và đóng phiên đúng thứ tự event), kiểm tra JSON đầu ra theo schema cố định, ghi có điều kiện để không tạo bản ghi trùng.<br>- Lập danh sách quyền tối thiểu gửi Người 2: Lambda API cần DynamoDB (4 bảng), SQS gửi message, S3 PutObject trên prefix audio, sts:AssumeRole cho role Sonic, ghi log; Lambda Worker cần DynamoDB, bedrock:InvokeModel trên cùng model ARN, nhận và xóa message SQS, ghi log. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html><br><https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html><br><https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html><br><https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html>|
| 6 | - Thống nhất với Người 2 các thông số kết nối: Cognito User Pool ID, App Client ID, địa chỉ API, CORS origin là domain CloudFront; các giá trị Người 2 sẽ bàn giao lại (URL SQS, tên bucket Audio, hai role của Lambda).<br>- Tham gia buổi tổng hợp cùng nhóm Thiết kế để thống nhất khung 6 lớp và ràng buộc kỹ thuật: HTTPS để mở micro, credentials STS kết hợp maxSeconds và heartbeat, tách hai bucket S3, giới hạn 20 phiên đồng thời.<br>- Lập kế hoạch chi tiết tuần 10 theo thứ tự phụ thuộc. | 27/11/2026 | 27/11/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/)<br><https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw> |

### Kết quả đạt được tuần 9

* Chốt vai trò Người 1 phụ trách AI & Backend và phạm vi backend của workshop.
* Nắm luồng Voice Broker, cách kiểm soát hạn mức bằng DynamoDB và luồng phân tích lỗi bất đồng bộ qua SQS, Worker.
* Có danh sách quyền tối thiểu của Lambda API và Lambda Worker đã gửi Người 2.
* Có bảng thông số kết nối và bảng phụ thuộc giữa hai người, sẵn sàng nhận bản thiết kế chi tiết ở tuần 10.
