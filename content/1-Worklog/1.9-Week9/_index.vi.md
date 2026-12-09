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
* Xây dựng và tối ưu pipeline thu thập dữ liệu tầng Bronze (OpenAQ & Open-Meteo) cho dự án **Urban AQI & Weather Lakehouse on AWS**.
* Kiểm toán (audit) dữ liệu tầng Bronze và khởi tạo, triển khai S3 Bronze Lakehouse bucket bằng Terraform IaC.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2   | - Rà soát lại bản thảo bài blog **AWS IAM Role & STS AssumeRole**, chuẩn bị kịch bản test thực tế bằng Lambda (`boto3`) và đối chiếu lại các condition key trong Trust Policy | 30/11/2026   | 30/11/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html> |
| 3 | - Biên tập bài blog **AWS IAM Role & STS AssumeRole** chuẩn đăng Facebook <br> - Thiết kế lại sơ đồ kiến trúc Cross-Account `AssumeRole` trên draw.io <br> - **Thực hành:** <br>&emsp; + Tạo S3 bucket và `DemoAuditRole` (`s3:GetObject`, `sts:ExternalId`) <br>&emsp; + Dùng AWS Lambda (Python 3.12) test `sts:AssumeRole` và Least Privilege trên S3 <br>&emsp; + Dọn dẹp tài nguyên sau khi test <br> - Đăng bài blog kèm sơ đồ lên nhóm AWS Study Group | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> |
| 4   | - Đồng bộ repository dự án của nhóm và tạo nhánh phát triển riêng cho phần Ingestion <br> - Khảo sát endpoint OpenAQ v3 API và bucket public `openaq-data-archive` để lên thiết kế bộ script tải dữ liệu tầng Bronze | 02/12/2026   | 02/12/2026      | <https://docs.openaq.org/> |
| 5 | - Xây dựng và tổ chức lại pipeline thu thập dữ liệu lịch sử tầng Bronze cho dự án **Urban AQI & Weather Lakehouse**: <br>&emsp; + Truy vấn OpenAQ v3 API để lọc 34 trạm quan trắc hợp lệ tại Việt Nam <br>&emsp; + Tải dữ liệu AQI theo giờ dạng nén `.csv.gz` từ S3 public `openaq-data-archive` <br>&emsp; + Tải dữ liệu thời tiết theo giờ dạng JSON từ Open-Meteo Archive API kèm cơ chế retry và xử lý giới hạn tốc độ (HTTP 429) <br> - Thiết kế cơ chế chia nhỏ danh sách trạm để các thành viên trong nhóm có thể chạy tải song song <br> - Chuẩn hóa cấu hình biến môi trường mẫu và loại trừ dữ liệu thô khỏi Git | 03/12/2026 | 03/12/2026 | <https://docs.openaq.org/> <br> <https://open-meteo.com/en/docs/historical-weather-api> |
| 6 | - Hoàn tất thu thập dữ liệu lịch sử tầng Bronze cho toàn bộ 34 trạm quan trắc tại Việt Nam (9.755 file OpenAQ `.csv.gz` với 2.224.104 dòng dữ liệu và 102 file JSON thời tiết từ Open-Meteo) <br> - Xây dựng script kiểm toán (audit) dữ liệu tầng Bronze để kiểm tra số lượng file, số dòng, giá trị null, giá trị bất thường, độ phủ thời gian và xuất báo cáo tổng hợp <br> - Phát hiện 4 trạm có giá trị âm bất thường và ghi nhận để xử lý Data Quality ở tầng Silver <br> - Khởi tạo cấu hình Terraform IaC cho Amazon S3 Bronze Lakehouse bucket kèm cấu hình chặn truy cập công khai | 04/12/2026 | 04/12/2026 | <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket> <br> <https://pandas.pydata.org/docs/> |
| CN | - Hoàn thiện cấu hình Terraform IaC cho Amazon S3 Bronze Lakehouse bucket kèm chặn truy cập công khai và khai báo output URI bucket <br> - Chạy `terraform apply` để triển khai thực tế S3 Bronze Lakehouse bucket trên AWS <br> - Cập nhật `.gitignore` để loại trừ các file state và provider cục bộ của Terraform, sau đó đẩy cấu hình lên repository dự án | 06/12/2026 | 06/12/2026 | <https://developer.hashicorp.com/terraform/cli/commands/apply> <br> <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_public_access_block> |

### Kết quả đạt được tuần 9:

* Hoàn thiện và đăng bài blog kỹ thuật về **AWS IAM Role, STS AssumeRole và phòng chống Confused Deputy** lên AWS Study Group kèm sơ đồ kiến trúc trên draw.io.
* Kiểm chứng thực tế thành công cơ chế `sts:AssumeRole`, `sts:ExternalId` và nguyên tắc Least Privilege trên AWS bằng Lambda (`boto3`).
* Xây dựng pipeline thu thập dữ liệu lịch sử tầng Bronze có tính module hóa, hỗ trợ chia tải song song cho cả nguồn OpenAQ và Open-Meteo.
* Hoàn tất thu thập và kiểm toán (audit) dữ liệu lịch sử tầng Bronze cho 34 trạm tại Việt Nam (9.755 file OpenAQ, 2.224.104 dòng dữ liệu, 102 file JSON thời tiết), đồng thời khoanh vùng 4 trạm có giá trị âm để xử lý Data Quality ở tầng Silver.
* Hoàn thiện cấu hình Terraform IaC và triển khai thành công Amazon S3 Bronze Lakehouse bucket kèm chặn truy cập công khai trên AWS.
