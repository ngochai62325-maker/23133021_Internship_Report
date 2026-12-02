---
title: "Worklog Tuần 9"
date: 2026-12-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Hoàn thiện nội dung, sơ đồ kiến trúc và đăng bài blog kỹ thuật về AWS IAM Role & STS AssumeRole lên cộng đồng AWS Study Group.
* Tự thực hành kiểm chứng cơ chế cấp quyền tạm thời (`sts:AssumeRole`), phòng chống lỗi Confused Deputy (`sts:ExternalId`) và nguyên tắc Least Privilege trên AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | *(Chưa cập nhật)* | 30/11/2026 | 30/11/2026 | |
| 3 | - Rà soát, biên tập và hoàn thiện bài blog kỹ thuật **"AWS IAM Role & STS AssumeRole: Cấp quyền tạm thời sao cho đúng và tránh lỗi Confused Deputy"** (tối ưu bố cục đọc trên Facebook, bổ sung ví dụ JSON `Condition` với `sts:ExternalId`) <br> - Thiết kế lại sơ đồ kiến trúc Cross-Account `AssumeRole` trên draw.io theo chuẩn AWS Architecture Icons (`EC2`, `AWS STS`, `IAM Role`, `Amazon S3`, `Trust Policy`, `Permissions Policy`) và xuất ảnh PNG nền trắng <br> - **Thực hành kiểm chứng trên AWS (Lambda + IAM + STS + S3):** <br>&emsp; + Tạo S3 bucket chứa file `test.txt` và tạo `DemoAuditRole` (Permissions Policy chỉ cấp `s3:GetObject`, Trust Policy ràng buộc `sts:ExternalId`) <br>&emsp; + Tạo hàm AWS Lambda (Python 3.12), cấu hình timeout 15s và cấp quyền `sts:AssumeRole` cho Lambda Execution Role <br>&emsp; + Chạy kiểm thử đủ 4 kịch bản: thiếu `ExternalId` bị `AccessDenied`; đúng `ExternalId` nhận temporary credentials (thời hạn 1 giờ); `s3:GetObject` thành công; `s3:DeleteObject` bị `AccessDenied` (Least Privilege) <br>&emsp; + Dọn dẹp tài nguyên sau khi kiểm thử <br> - Định dạng và đăng bài blog kèm sơ đồ kiến trúc lên nhóm cộng đồng **AWS Study Group** | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> <br> <https://www.facebook.com/groups/awsstudygroupfcj> |
| 4 | *(Chưa cập nhật)* | 02/12/2026 | 02/12/2026 | |
| 5 | *(Chưa cập nhật)* | 03/12/2026 | 03/12/2026 | |
| 6 | *(Chưa cập nhật)* | 04/12/2026 | 04/12/2026 | |

### Kết quả đạt được tuần 9:

* Hoàn thiện và đăng tải bài blog kỹ thuật về **AWS IAM Role, AWS STS (`sts:AssumeRole`) và phòng chống lỗ hổng Confused Deputy** lên nhóm cộng đồng AWS Study Group.
* Chuẩn hóa được sơ đồ kiến trúc Cross-Account `AssumeRole` trên draw.io theo đúng quy chuẩn AWS Architecture Icons (nét icon trắng, khung AWS Account chuẩn, luồng mũi tên rõ ràng).
* Tự thực hành và kiểm chứng thành công trên AWS bằng AWS Lambda + Python (`boto3`):
  * Thiếu `sts:ExternalId` → bị chặn (`AccessDenied`).
  * Truyền đúng `sts:ExternalId` → nhận bộ temporary credentials có thời hạn 1 giờ.
  * Truy cập S3 bằng temporary credentials: `s3:GetObject` thành công, `s3:DeleteObject` bị từ chối (`AccessDenied`) đúng theo nguyên tắc Least Privilege.
