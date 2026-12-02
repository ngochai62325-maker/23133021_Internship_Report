---
title: "Worklog Tuần 9"
date: 2026-12-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Hoàn thiện và đăng bài blog kỹ thuật về AWS IAM Role & STS AssumeRole lên AWS Study Group.
* Tự thực hành kiểm chứng `sts:AssumeRole`, `sts:ExternalId` (Confused Deputy) và Least Privilege trên AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | *(Chưa cập nhật)* | 30/11/2026 | 30/11/2026 | |
| 3 | - Biên tập bài blog **AWS IAM Role & STS AssumeRole** chuẩn đăng Facebook <br> - Thiết kế lại sơ đồ kiến trúc Cross-Account `AssumeRole` trên draw.io <br> - **Thực hành:** <br>&emsp; + Tạo S3 bucket và `DemoAuditRole` (`s3:GetObject`, `sts:ExternalId`) <br>&emsp; + Dùng AWS Lambda (Python 3.12) test `sts:AssumeRole` và Least Privilege trên S3 <br>&emsp; + Dọn dẹp tài nguyên sau khi test <br> - Đăng bài blog kèm sơ đồ lên nhóm AWS Study Group | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> |
| 4 | *(Chưa cập nhật)* | 02/12/2026 | 02/12/2026 | |
| 5 | *(Chưa cập nhật)* | 03/12/2026 | 03/12/2026 | |
| 6 | *(Chưa cập nhật)* | 04/12/2026 | 04/12/2026 | |

### Kết quả đạt được tuần 9:

* Hoàn thiện và đăng bài blog về **AWS IAM Role, STS AssumeRole và phòng chống Confused Deputy** lên AWS Study Group.
* Hoàn thiện sơ đồ kiến trúc Cross-Account `AssumeRole` theo chuẩn AWS Architecture Icons trên draw.io.
* Kiểm chứng thực tế thành công trên AWS bằng Lambda + Python (`boto3`):
  * Thiếu `sts:ExternalId` bị chặn (`AccessDenied`).
  * Đúng `sts:ExternalId` nhận temporary credentials (1 giờ).
  * `s3:GetObject` thành công, `s3:DeleteObject` bị chặn (`AccessDenied`).
