---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu các dịch vụ Serverless phục vụ thu thập và xử lý dữ liệu: **AWS Lambda**, **EventBridge Scheduler**, **SQS/DLQ** và **SSM Parameter Store**.
* Nắm quy trình phân vùng S3, **AWS Glue**, **Amazon Athena** và **Amazon QuickSight** trong kiến trúc Data Lakehouse.
* Thực hành thiết kế luồng thu thập dữ liệu định kỳ (scheduled ingestion) và tối ưu định dạng lưu trữ trên Amazon S3.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học **AWS Lambda** & mô hình Event-driven trên Skill Builder: <br>&emsp; + Viết handler Python (`boto3`), cấu hình Execution Role, timeout và memory <br>&emsp; + Đọc log thực thi Lambda trên Amazon CloudWatch | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html> <br> <https://skillbuilder.aws/> |
| 3 | - Tìm hiểu **Amazon EventBridge Scheduler** (trigger định kỳ theo giờ), **Amazon SQS + Dead-Letter Queue (DLQ)** để đệm dữ liệu chống mất gói khi lỗi <br> - Thực hành lưu API Key an toàn bằng **AWS Systems Manager (SSM) Parameter Store** (`SecureString`) thay cho hard-code trong mã nguồn | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> <br> <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html> |
| 4 | - Tìm hiểu **Amazon S3 Partitioning** (`year=/month=/day=`), **AWS Glue Data Catalog / ETL**, **Amazon Athena** và **Amazon QuickSight** <br> - Xem lại các hướng dẫn mẫu trong mục Data & Analytics trên Cloud Journey | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsfcaj.com/6-dataandanalytic/> <br> <https://docs.aws.amazon.com/athena/latest/ug/partitions.html> |
| 5 | - Tìm hiểu kiến trúc **Medallion (Bronze – Silver – Gold)** và các mẫu thiết kế Data Lakehouse Serverless trên AWS <br> - Nghiên cứu cách tổ chức thư mục, định dạng Parquet/JSON và tối ưu chi phí truy vấn với Amazon Athena | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/decision-guides/latest/decision-guides/analytics-on-aws-how-to-choose.html> <br> <https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html> |
| 6 | - Thực hành gọi REST API bằng Python (`requests` / `urllib`) kết hợp `boto3` để tải dữ liệu JSON lên Amazon S3 <br> - Tìm hiểu xử lý giới hạn tần suất gọi API (rate-limit), retry với exponential backoff và đồng bộ múi giờ (`UTC+7`) | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/boto3/latest/reference/services/s3.html> <br> <https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html> |

### Kết quả đạt được tuần 6:

* Nắm vững cách kết hợp EventBridge Scheduler, Lambda, SSM Parameter Store và SQS/DLQ cho bài toán thu thập dữ liệu định kỳ.
* Hiểu rõ cách tổ chức kiến trúc Data Lakehouse theo mô hình nhiều tầng và tối ưu lưu trữ phân vùng trên S3.
* Thực hành thành công quy trình thu thập dữ liệu từ API bên ngoài, xử lý retry/rate-limit và ghi dữ liệu lên Amazon S3 bằng Python.
