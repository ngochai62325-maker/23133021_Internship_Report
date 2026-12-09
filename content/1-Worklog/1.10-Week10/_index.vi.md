---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Hoàn thiện cấu hình **Terraform IaC** và **Lambda handler** cho luồng **Hourly Near Real-Time Ingestion** (EventBridge Scheduler, Lambda, SSM Parameter Store, SQS + DLQ, CloudWatch Alarm).
* Kiểm chứng pipeline hoạt động thực tế trên AWS Console (`ap-southeast-2`) và đẩy dữ liệu lịch sử lên S3 Bronze.
* Biên soạn tài liệu Workshop phần **5.1 Thu thập Dữ liệu & Tầng Bronze (Ingestion)** trong báo cáo thực tập.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Viết cấu hình Terraform IaC cho pipeline thu thập dữ liệu hàng giờ: EventBridge Scheduler, Ingestion Lambda, SSM Parameter Store (`SecureString`), SQS + DLQ và CloudWatch Alarm <br> - Viết mã nguồn Lambda handler kèm bản tin mẫu để gọi OpenAQ + Open-Meteo và đẩy bản tin qua SQS; commit và push lên nhánh dự án <br> - Biên soạn tài liệu Workshop phần **5.1 Thu thập Dữ liệu & Tầng Bronze** (Historical Batch, Hourly Pipeline, Console Verification) trong báo cáo thực tập | 07/12/2026 | 07/12/2026 | <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/scheduler_schedule> <br> <https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html> |
| 3 | - Triển khai thực tế hạ tầng Hourly Ingestion (12 tài nguyên AWS) bằng Terraform lên Region `ap-southeast-2`: S3 Lifecycle chuyển Glacier sau 90 ngày, SSM Parameter Store (`SecureString`), SQS + DLQ, CloudWatch Alarm, IAM Role theo Least Privilege, Lambda Python 3.12 và EventBridge Scheduler (`rate(1 hour)`) <br> - Đồng bộ toàn bộ dữ liệu lịch sử tầng Bronze (**9.858 objects** gồm dữ liệu AQI và thời tiết) lên Amazon S3 và kiểm chứng kết quả lưu trữ | 08/12/2026 | 08/12/2026 | <https://developer.hashicorp.com/terraform/cli/commands/apply> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 4 | - Chạy kiểm thử nhanh (Smoke Test) bằng AWS CLI: gọi thử Ingestion Lambda cho 5 thành phố (Hà Nội, TP.HCM, Đà Nẵng, Hải Phòng, Cần Thơ) và xác nhận 5 bản tin JSON hợp nhất được đẩy thành công vào SQS <br> - Kiểm tra đối chiếu toàn bộ tài nguyên trên AWS Management Console (`ap-southeast-2`): EventBridge Scheduler, Lambda Configuration, CloudWatch Logs, SQS Queue + DLQ (0 bản tin lỗi) và CloudWatch Alarm ở trạng thái `OK` | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html> |
| 5 | - Chụp ảnh minh chứng trên AWS Console cho toàn bộ các bước kiểm chứng (S3 Lifecycle, SSM Parameter Store, EventBridge Scheduler, Lambda Config & Logs, SQS Queues & Sample Message, CloudWatch Alarm) và hoàn thiện tài liệu song ngữ Workshop phần **5.1 Thu thập Dữ liệu & Tầng Bronze** <br> - Rà soát schema bản tin JSON (chỉ số phụ AQI, múi giờ `UTC+7`) cùng 5 quy tắc làm sạch dữ liệu tầng Bronze để chuẩn bị bàn giao cho nhóm xử lý tầng Silver/Gold | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html> |
| 6 | - Tổng hợp và cập nhật đầy đủ thông tin đầu ra tầng Ingestion (URI S3 Bronze, URL hàng đợi SQS, cấu trúc bản tin mẫu và quy tắc làm sạch) sẵn sàng cho giai đoạn ETL Silver/Gold <br> - Kiểm tra lại toàn bộ tài liệu bàn giao tầng Bronze (quy ước phân vùng S3, schema JSON đầu ra SQS) và chuẩn bị các kịch bản kiểm thử tích hợp cho Tuần 11 | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |

### Kết quả đạt được tuần 10:

* Hoàn thiện cấu hình Terraform IaC và Lambda handler cho luồng thu thập dữ liệu định kỳ hàng giờ.
* Triển khai thành công 12 tài nguyên AWS tại Region `ap-southeast-2`, đồng bộ **9.858 objects** dữ liệu lịch sử lên S3 Bronze và kiểm chứng Smoke Test cho 5 thành phố không phát sinh lỗi trên DLQ.
* Hoàn thiện tài liệu kỹ thuật Workshop phần **5.1 Thu thập Dữ liệu & Tầng Bronze** kèm ảnh minh chứng AWS Console và bàn giao đầy đủ đầu ra tầng Bronze cho giai đoạn Silver/Gold ETL.
