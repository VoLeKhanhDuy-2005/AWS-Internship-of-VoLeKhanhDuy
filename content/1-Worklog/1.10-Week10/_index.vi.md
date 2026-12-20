---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Phối hợp nhóm Thiết kế tiếp nhận bản thiết kế chi tiết (luồng 13 bước, cấu trúc DynamoDB/S3, bảo mật nhiều lớp) làm cơ sở dựng backend.
* Tạo 4 bảng DynamoDB, nạp dữ liệu mẫu và tạo Cognito User Pool.
* Tạo hai Lambda (API và Worker), Lambda Layer, gắn SQS trigger cho Worker.
* Tạo REST API trên API Gateway kèm Cognito Authorizer, CORS và deploy stage prod.
* Kiểm thử toàn luồng bằng smoke test và bàn giao cho nhóm Thiết kế kiểm thử ở tuần 11.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Theo dõi nhóm Thiết kế hoàn thiện luồng 13 bước và cấu trúc DynamoDB/S3; chỉ làm trước các hạng mục không phụ thuộc thiết kế chi tiết.<br>- Kiểm tra model tại Tokyo bằng CloudShell.<br>- Tạo thư mục nova-sonic-layer/python, cài aws-sdk-bedrock-runtime[awscrt], nén nova-sonic-layer.zip và tạo Lambda Layer nova-sonic-dependencies.<br>- Soạn bảng endpoint kèm mẫu request, response gửi Người 2 để giao diện dùng dữ liệu giả trước khi API được deploy. | 30/11/2026 | 30/11/2026 | <https://aws.amazon.com/bedrock/><br><https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html> |
| 3 | - Nhận bản thiết kế bàn giao từ nhóm Thiết kế; đối chiếu 4 bảng DynamoDB (khóa, thuộc tính, các loại mục của VoiceSessions), hạn mức phiên.<br>- Tạo 4 bảng: Topics, VoiceSessions, Transcripts, Mistakes; bật TTL cho VoiceSessions.<br>- Nhận domain CloudFront từ Người 2, tạo Cognito User Pool; gửi User Pool ID và App Client ID cho Người 2 để giao diện cấu hình đăng nhập. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html><br><https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html><br><https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html> |
| 4 | - Dùng CloudShell nạp 3 chủ đề mẫu và item SYSTEM/CONFIG.<br>- Nhận tên bucket Audio và hai role của Lambda từ Người 2, tạo Lambda speakapp-api và speakapp-analyze-worker; gắn layer nova-sonic-dependencies cho Worker.<br>- Khai báo trước các biến môi trường chưa phụ thuộc SQS và role Sonic. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html><br><https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html> |
| 5 | - Nhận URL SQS speakapp-tasks và ARN speakapp-sonic-role từ Người 2; hoàn tất biến môi trường cho Lambda API, dán code lambda_api_hoan_chinh.py, Deploy và thử bằng test event (GET /api/health).<br>- Khai báo biến môi trường cho Worker, dán code lambda_worker_hoan_chinh.py, Deploy; sau khi Người 2 gửi và nhận message thử xong, gắn SQS trigger speakapp-tasks (batch size = 1, maximum concurrency = 2).<br>- Tạo REST API speakapp-api: resource /api, health, topics, voice-sessions và các nhánh {sessionId} (heartbeat, resume, complete, cancel, mistakes, audio-upload-url), me/quota; tạo các method với Lambda proxy integration trỏ tới speakapp-api. | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html><br><https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html><br><https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html> |
| 6 | - Tạo Cognito Authorizer speakapp-cognito-user-pool-authorizer (token source Authorization, scope openid), gắn cho các method (trừ GET /api/health); bật CORS cho các resource gọi từ trình duyệt; Deploy stage prod; kiểm tra POST /api/voice-sessions không kèm token trả 401.<br>- Tạo log group /aws/lambda/speakapp-api và /aws/lambda/speakapp-analyze-worker, retention 30 ngày.<br>- Smoke test toàn luồng với JWT của tài khoản thử; ghi nhận lỗi và sửa.<br>- Bàn giao backend cho nhóm Thiết kế kiểm thử ở tuần 11; giải đáp luồng VoiceSessions và cách tính secondsUsed qua heartbeat. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html><br><https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html> |

### Kết quả đạt được tuần 10

* Tiếp nhận bản thiết kế chi tiết từ nhóm Thiết kế và dựng backend đúng theo thiết kế đã chốt.
* Tạo xong 4 bảng DynamoDB, TTL cho VoiceSessions, 3 chủ đề mẫu và item SYSTEM/CONFIG.
* Tạo xong Cognito User Pool với Return URL là domain CloudFront; giao diện đã nhận thông số đăng nhập.
* Tạo và deploy Lambda API, Lambda Worker kèm Layer, SQS trigger hoạt động (batch size = 1, concurrency = 2).
* REST API speakapp-api có đầy đủ endpoint, Cognito Authorizer, CORS và stage prod; CloudFront gọi được API qua /api/*.
* Log group của hai Lambda lưu 30 ngày; smoke test toàn luồng đạt, sẵn sàng cho nhóm Thiết kế kiểm thử.
