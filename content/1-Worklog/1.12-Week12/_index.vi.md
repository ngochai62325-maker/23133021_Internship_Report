---
title: "Worklog Tuần 12"
date: 2026-12-21
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Chuẩn bị và trình bày **Demo Workshop** / bảo vệ dự án (sau mốc nộp bài **20/12/2026**), tiếp nhận góp ý và giải đáp câu hỏi từ mentor/hội đồng.
* Kiểm tra lại toàn bộ bước **Clean-up** tài nguyên AWS (`terraform destroy`) và xác nhận **AWS Budgets / Billing** không phát sinh chi phí ngoài ý muốn.
* Tổng kết bài học kinh nghiệm và hoàn tất các thủ tục kết thúc kỳ thực tập (**01/01/2027**).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 – 3 | - Rà soát kịch bản trình bày **Demo Workshop** cho phần phụ trách của mình (kiến trúc Ingestion, tầng Bronze và Terraform IaC) và chuẩn bị câu hỏi phản biện dự kiến (Serverless, SQS + DLQ, tối ưu chi phí S3 Lifecycle) <br> - Tự chạy thử (dry-run) phần trình bày Demo, kiểm tra thời lượng và luồng chuyển đổi giữa sơ đồ kiến trúc với giao diện AWS Management Console | 21/12/2026 | 22/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html> |
| 4 – 5 | - Hoàn tất trình bày **Demo Workshop** phần Ingestion & tầng Bronze cho đồ án **Serverless Urban AQI & Weather Data Lakehouse trên AWS**, giải đáp câu hỏi kỹ thuật và ghi nhận góp ý chuyên môn <br> - Thực hiện quy trình **Clean-up** toàn bộ tài nguyên AWS phần Ingestion bằng `terraform destroy` (EventBridge Scheduler, Lambda, SQS/DLQ, SSM Parameter, CloudWatch Alarm, IAM Roles và S3 bucket) và kiểm tra lại trên AWS Console (`ap-southeast-2`) | 23/12/2026 | 24/12/2026 | <https://developer.hashicorp.com/terraform/cli/commands/destroy> |
| 6 | - Kiểm tra bảng điều khiển **AWS Billing & Cost Management** và **AWS Budgets** để xác nhận không phát sinh chi phí ngoài ý muốn sau khi dọn dẹp hạ tầng <br> - Sao lưu tài liệu học tập và tổng hợp ghi chú kiến thức AWS đã tích lũy trong suốt kỳ thực tập | 25/12/2026 | 25/12/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 2 – 6 *(Tuần cuối)* | - Tổng kết toàn bộ hành trình 12 tuần thực tập tại chương trình **First Cloud AI Journey (FCAJ)**, rút ra bài học kinh nghiệm về thiết kế hạ tầng Cloud và làm việc nhóm <br> - Hoàn tất các thủ tục tổng kết và kết thúc kỳ thực tập (**01/01/2027**) | 28/12/2026 | 01/01/2027 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 12:

* Trình bày thành công **Demo Workshop** đồ án nhóm và tiếp nhận đầy đủ góp ý chuyên môn từ mentor.
* Hoàn tất dọn dẹp 100% tài nguyên AWS bằng `terraform destroy` và xác nhận trên AWS Billing/Budgets không phát sinh chi phí ngoài ý muốn.
* Hoàn thành trọn vẹn kỳ thực tập 12 tuần tại **First Cloud AI Journey (FCAJ)** (01/10/2026 – 01/01/2027).
