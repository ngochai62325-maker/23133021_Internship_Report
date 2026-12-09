---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Phối hợp với các thành viên trong nhóm tích hợp dữ liệu từ tầng **Bronze** sang tầng **Silver** và **Gold**.
* Kiểm thử toàn luồng (end-to-end), theo dõi log/metrics/alarm trên **Amazon CloudWatch**.
* Lập bảng dự toán chi phí bằng **AWS Pricing Calculator**, quay video/chuẩn bị **Demo** và hoàn thiện toàn bộ báo cáo song ngữ (**Worklog**, **Proposal**, **Blogs**, **Events**, **Workshop**, **Self-evaluation**, **Feedback**).
* Deploy trang báo cáo lên GitHub Pages, rà soát hồ sơ và nộp bài đầy đủ trên **FCAJ Portal** / **FCAJ Submission** đúng hạn (**20/12/2026**).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra khả năng tích hợp dữ liệu từ S3 Bronze và hàng đợi SQS sang tầng **Silver** (đối chiếu schema, định dạng Parquet và phân vùng thời gian) <br> - Đối chiếu số lượng bản ghi và kiểm tra các quy tắc xử lý giá trị âm/thiếu giữa dữ liệu đầu vào Bronze và tầng Silver | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/glue/latest/dg/populate-catalog-methods.html> |
| 3 | - Kiểm thử luồng dữ liệu đầu ra từ tầng **Bronze** qua **Silver** đến **Gold** bằng các truy vấn xác nhận trên **Amazon Athena** <br> - Kiểm thử toàn luồng (end-to-end) từ EventBridge Scheduler → Ingestion Lambda → SQS → tầng xử lý phía sau; theo dõi log, metric và trạng thái CloudWatch Alarm | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 4 | - Lập và rà soát bảng ước tính chi phí vận hành hàng tháng cho kiến trúc Serverless (trọng tâm là cụm Ingestion & lưu trữ S3 Bronze) trên **AWS Pricing Calculator** và đối chiếu hạn mức AWS Free Tier <br> - Hoàn thiện nội dung mục **Proposal** (bài toán, kiến trúc, giải pháp kỹ thuật, ước tính chi phí) đồng bộ hai ngôn ngữ Việt – Anh | 16/12/2026 | 16/12/2026 | <https://calculator.aws/> |
| 5 | - Tổng hợp và hoàn thiện toàn bộ các mục tài liệu **Workshop** (từ Ingestion, ETL đến truy vấn/trực quan hóa và hướng dẫn Clean-up tài nguyên) <br> - Chuẩn bị kịch bản Demo và quay đoạn video minh họa luồng Ingestion & tầng Bronze hoạt động thực tế trên AWS Console | 17/12/2026 | 17/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html> |
| 6 | - Hoàn thiện các mục còn lại trong báo cáo thực tập: **Blogs đã đăng**, **Sự kiện đã tham gia**, **Đánh giá bản thân (Self-evaluation)** và **Chia sẻ & Đóng góp ý kiến (Feedback)** trên cả 2 bản tiếng Việt và tiếng Anh <br> - Kiểm tra chính tả, định dạng bảng biểu, hình ảnh minh họa và đường dẫn tham khảo trên toàn bộ báo cáo | 18/12/2026 | 18/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Rà soát tổng thể tính đồng bộ song ngữ Việt – Anh giữa tất cả 7 mục của báo cáo thực tập và kiểm tra hiển thị giao diện trang báo cáo <br> - Triển khai (deploy) phiên bản hoàn chỉnh của trang báo cáo lên **GitHub Pages** và kiểm tra truy cập thực tế trên trình duyệt | 19/12/2026 | 19/12/2026 | <https://docs.github.com/en/pages> |
| CN | - Kiểm tra lại lần cuối toàn bộ liên kết báo cáo, minh chứng chứng nhận, bài blog, sự kiện và sản phẩm đồ án theo yêu cầu chương trình <br> - Nộp đầy đủ hồ sơ báo cáo thực tập trên **FCAJ Portal / FCAJ Submission** đúng hạn (**20/12/2026**) | 20/12/2026 | 20/12/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 11:

* Tích hợp và kiểm thử thành công toàn luồng dữ liệu từ tầng **Bronze** sang **Silver** và **Gold**, xác nhận hệ thống vận hành ổn định trên CloudWatch.
* Hoàn thiện dự toán chi phí trên AWS Pricing Calculator, kịch bản/video Demo và toàn bộ 7 mục báo cáo thực tập song ngữ Việt – Anh.
* Deploy thành công trang báo cáo lên GitHub Pages và hoàn tất nộp bài trên **FCAJ Portal / FCAJ Submission** đúng hạn **20/12/2026**.
