---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Ôn tập 6 trụ cột của **AWS Well-Architected Framework**, đặc biệt là **Security** và **Cost Optimization** cho hệ thống Serverless.
* Thực hành vẽ sơ đồ kiến trúc AWS chuẩn bằng **draw.io** với bộ AWS Architecture Icons.
* Tìm hiểu **Terraform IaC** cơ bản, chọn chủ đề blog kỹ thuật và tham gia sự kiện cộng đồng ngày 21/11.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu tổng quan **AWS Well-Architected Framework** và 6 trụ cột thiết kế hệ thống trên Cloud <br> - Tìm hiểu các mẫu kiến trúc Serverless giúp giảm chi phí vận hành và tự động mở rộng theo tải | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html> |
| 3 | - Đi sâu vào trụ cột **Security** và **Cost Optimization** trong AWS Well-Architected Framework: <br>&emsp; + Nguyên tắc phân quyền tối thiểu (Least Privilege) với IAM User/Role và quản lý bí mật qua SSM Parameter Store <br>&emsp; + Tối ưu chi phí dịch vụ Serverless trong hạn mức AWS Free Tier | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html> |
| 4 | - Thực hành vẽ sơ đồ kiến trúc hệ thống trên **draw.io** sử dụng bộ **AWS Architecture Icons** chuẩn <br> - Luyện tập biểu diễn luồng xử lý dữ liệu hướng sự kiện: EventBridge Scheduler → Lambda → SSM / SQS (+ DLQ) → Amazon S3 | 18/11/2026 | 18/11/2026 | <https://app.diagrams.net/> <br> <https://aws.amazon.com/architecture/icons/> |
| 5 | - Học **Terraform IaC** cơ bản cho AWS: cấu hình `provider "aws"`, `aws_s3_bucket`, variables/outputs và quy tắc `.gitignore` cho `.terraform/` và `*.tfstate` | 19/11/2026 | 19/11/2026 | <https://developer.hashicorp.com/terraform/tutorials/aws-get-started> |
| 6 | - Chọn chủ đề bài blog kỹ thuật về **AWS IAM Role, STS AssumeRole & phòng chống lỗ hổng Confused Deputy** <br> - Tổng hợp tài liệu tham chiếu chính thức từ AWS IAM User Guide và AWS STS API Reference | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> |
| 7 | - Tham dự sự kiện cộng đồng AWS/FCAJ tại văn phòng Bitexco (ngày 21/11/2026): nghe chia sẻ kinh nghiệm thực tế và trao đổi cùng các nhóm thực tập sinh khác | 21/11/2026 | 21/11/2026 | <https://hcm-rules.awsfcaj.com/> |

### Kết quả đạt được tuần 7:

* Nắm vững các nguyên tắc bảo mật (Least Privilege, quản lý secret) và tối ưu chi phí theo AWS Well-Architected Framework.
* Thực hành thành thạo việc vẽ sơ đồ kiến trúc AWS trên draw.io bằng bộ AWS Architecture Icons chuẩn.
* Nắm được cấu trúc file Terraform cơ bản để chuẩn bị triển khai hạ tầng S3, EventBridge, Lambda và SQS bằng mã nguồn.
* Chốt xong chủ đề cùng nguồn tài liệu AWS Docs cho bài blog và tham dự sự kiện cộng đồng ngày 21/11 để giao lưu, trao đổi kinh nghiệm chuẩn bị Workshop cùng các nhóm khác.
