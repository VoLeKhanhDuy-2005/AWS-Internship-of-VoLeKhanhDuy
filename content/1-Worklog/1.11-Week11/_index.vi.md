---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Hỗ trợ nhóm Thiết kế kiểm thử như người dùng thật, tiếp nhận phản hồi và sửa backend.
* Kiểm chứng backend hoạt động đúng khi có WAF và cảnh báo CloudWatch (do Người 2 cấu hình): request hợp lệ vẫn qua, lỗi Lambda và DLQ kích hoạt cảnh báo.
* Hoàn thiện báo cáo phần AI & Backend (mục 5.1) trên Hugo kèm ảnh minh chứng.
* Rà soát chéo cùng nhóm Thiết kế về tên dịch vụ, số liệu, luồng hoạt động và chi phí; dọn dẹp tài nguyên backend.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Hỗ trợ nhóm Thiết kế kiểm thử luồng chính trên giao diện đã triển khai (HTTPS, đăng ký và đăng nhập Cognito, danh sách chủ đề, quyền micro, hội thoại giọng nói); theo dõi CloudWatch Logs của speakapp-api và speakapp-analyze-worker để xử lý kịp thời khi có sự cố.<br>- Phối hợp Người 2: bàn giao lại thông số Cognito và địa chỉ API, kiểm tra các API đi qua CloudFront. | 07/12/2026 | 07/12/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |
| 3 | - Tiếp nhận phản hồi từ các kịch bản biên của nhóm Thiết kế và đối chiếu với backend: bộ đếm maxSeconds, giới hạn 1 phiên mỗi người dùng, giới hạn resume, cancel, complete tự retry tối đa 3 lần, bản ghi chữ, lịch sử lỗi sai.<br>- Sửa code, biến môi trường của Lambda theo kết quả kiểm thử, Deploy lại. | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html> |
| 4 | - Sau khi nhóm Thiết kế hoàn tất kiểm thử, phối hợp Người 2 hoàn thiện bảo mật và giám sát.<br>- Kiểm chứng cảnh báo từ phía backend: tạo lỗi có chủ đích ở Lambda API để kích hoạt speakapp-api-errors; gửi message sai schema để Worker thất bại 3 lần, message vào DLQ và alarm gửi email.<br>- Kiểm tra hoạt động của Worker: kiểm tra JSON theo schema, ghi có điều kiện không trùng lỗi, giá trị analysisStatus của Transcripts. | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html> |
| 5 | - Tổng hợp báo cáo cấu hình AI & Backend, chuyển sang Hugo markdown, sắp xếp ảnh minh chứng và hai file code backend.<br>- Rà soát dự toán chốt của nhóm Thiết kế. | 10/12/2026 | 10/12/2026 | <https://calculator.aws/#/estimate?id=77dce1f3537fc0b300520069348b2ce48b5f00ff> |
| 6 | - Phối hợp nhóm Thiết kế rà soát chéo: đối chiếu tên dịch vụ, số liệu và luồng hoạt động giữa Proposal, Workshop Overview và báo cáo cấu hình.<br>- Kiểm thử toàn hệ thống cùng nhóm: đăng nhập, xin phiên thoại, hội thoại, lưu bản ghi chữ và lịch sử lỗi.<br>- Dọn dẹp tài nguyên backend theo thứ tự phụ thuộc, chụp ảnh minh chứng từng bước: API Gateway speakapp-api, hai Lambda, layer nova-sonic-dependencies, Cognito User Pool, 4 bảng DynamoDB, 2 log group.<br>- Rà soát báo cáo, đối chiếu ảnh minh chứng và hoàn thiện worklog. | 11/12/2026 | 11/12/2026 | [Tài liệu tổng quan Workshop AI Speakapp](/vi/2-proposal/) |

### Kết quả đạt được tuần 11

* Hỗ trợ nhóm Thiết kế kiểm thử thành công luồng chính (đăng nhập, hội thoại giọng nói, giới hạn phiên, lịch sử lỗi sai); sửa và deploy lại backend theo phản hồi.
* Xác nhận backend hoạt động đúng khi có WAF; cảnh báo lỗi Lambda và DLQ đã được kiểm chứng bằng email.
* Hoàn thiện báo cáo AI & Backend (5.1) trên Hugo kèm ảnh minh chứng và mã nguồn hai Lambda.
* Số liệu đồng bộ với nhóm Thiết kế, rà soát chi phí theo dự toán 76,50 USD/tháng.
* Dọn dẹp xong tài nguyên backend theo đúng thứ tự phụ thuộc.
