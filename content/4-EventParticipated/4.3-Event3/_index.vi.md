---
title: "Event 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# First Cloud AI Journey: Community Day (FCAJ Community Day)

### Thông tin chung

* **Thời gian:** Thứ Bảy, ngày 31/10/2026 (08:30 – 12:30)
* **Địa điểm:** Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh
* **Vai trò tham gia:** Người tham dự

### Nội dung chính tiếp thu

#### 1. Lộ trình học AWS & Tận dụng tài nguyên cho sinh viên (**Trương Minh Tuấn** – FCAJ)
* Phiên mở đầu tổng hợp cách tiếp cận AWS bài bản qua ba kênh chính: **AWS Study Group** (hệ thống bài lab hướng dẫn chi tiết bằng tiếng Việt), **AWS Skill Builder** (nền tảng lý thuyết, bài thi thử và lab thực hành) và **AWS Builder Center** (cộng đồng kỹ thuật và hoạt động kết nối sinh viên).
* Diễn giả hướng dẫn quy trình xác thực tài khoản sinh viên (**Student Verification**) để nhận quyền lợi học tập trên **AWS Skill Builder** và tích lũy voucher thi chứng chỉ, đồng thời nhấn mạnh thói quen dọn dẹp tài nguyên (`clean up`) ngay sau mỗi bài lab để bảo toàn AWS Credit.

#### 2. Xây dựng Software Factory với `Agentic AI` (**Henry Đức Bùi** – Head of Engineering tại CloudThinker)
* Phiên trình bày chia sẻ kinh nghiệm thực tế đưa AI Agent vào quy trình phát triển phần mềm của một nhóm kỹ sư quy mô 5–6 người, đạt mức tự động hóa và merge gần 3.000 Pull/Merge Requests mỗi tháng.
* Điểm nhấn nằm ở việc thay đổi tư duy cộng tác: đưa AI tham gia ngay từ giai đoạn thảo luận giải pháp với các prompt gợi mở (divergent) trong khi kỹ sư vẫn giữ vai trò kiểm soát và ra quyết định cuối cùng.
* Nhóm quản lý nhiều repository qua một thư mục điều phối chung kèm bộ quy tắc hướng dẫn cho AI Agent, áp dụng kiểm thử đầu-cuối (**End-to-End Testing**) có đối chiếu ảnh chụp giao diện trước/sau khi merge, đồng thời giải quyết nút thắt hạ tầng CI/CD bằng cách cache kết quả kiểm thử và tách server chuyên biệt giúp rút ngắn 70–80% thời gian chạy pipeline.

#### 3. Thực chiến Serverless, Lambda hiện đại & Xử lý bất đồng bộ
* **Bài học triển khai Serverless (Phúc Khang – cựu thực tập sinh FCAJ):** Chia sẻ từ quá trình xây dựng hệ thống web game thời gian thực trên AWS (`AWS Lambda`, `Amazon DynamoDB`, `Amazon SQS`, `Amazon EventBridge`, `API Gateway` và `Amazon Cognito`). Các bài học xương máu gồm: thay thế việc polling `Amazon SQS` liên tục bằng cơ chế hẹn giờ qua `Amazon EventBridge` để tránh phát sinh request ngoài ý muốn, tách **IAM Role** theo nguyên tắc đặc quyền tối thiểu (**Least Privilege**) cho từng hàm thay vì dùng chung một role, chuyển thông tin nhạy cảm sang **AWS Systems Manager Parameter Store** hoặc **AWS Secrets Manager**, và quản lý hạ tầng bằng Infrastructure as Code (IaC) thay cho thao tác thủ công trên Console.
* **AWS Lambda Web Function / Adapter (Thịnh Nguyễn – Styl Solutions):** Phân tích cách đóng gói ứng dụng web dạng container chạy trên `AWS Lambda` với khả năng xử lý đa đồng thời (**Multi-concurrency**, lên tới 128 requests đồng thời trên một instance), tích hợp **Amazon CloudFront** qua **Origin Access Control (OAC)** và mô hình tính phí theo thời gian CPU thực tế (**CPU processing time**, tiết kiệm khoảng 40–70% chi phí so với mô hình cũ), đồng thời lưu ý đánh đổi về thời gian khởi tạo container đối với các tác vụ nhỏ lẻ.
* **Tách rời hệ thống với `Amazon SQS` (Cẩm Đào – FCAJ):** Minh họa cách dùng hàng đợi trung gian để xử lý bất đồng bộ các tác vụ tốn thời gian (như gọi mô hình nền tảng qua `Amazon Bedrock`), phân biệt **Standard Queue** và **FIFO Queue**, cấu hình **Visibility Timeout**, bật **Long Polling** (chờ tối đa 20 giây) để giảm request rỗng và thiết lập **Dead Letter Queue (DLQ)** để cô lập các tin nhắn lỗi.

#### 4. Bắt đầu và duy trì đóng góp mã nguồn mở (**Hưng Trần** – Cloud Native Engineer tại NAB, Top 25 AWS CDK Contributor)
* Diễn giả chia hành trình đóng góp mã nguồn mở (Open Source Software) thành ba chặng: từ con số 0 đến PR đầu tiên, giai đoạn thử nghiệm (1–20 PRs) để tìm dự án phù hợp, và giai đoạn duy trì kỷ luật lâu dài (trên 20 PRs).
* Bí quyết dành cho người mới là bắt đầu từ các issue gắn nhãn `good first issue` hoặc các đợt tái cấu trúc đã có quy chuẩn rõ ràng, giữ mỗi Pull Request gọn gàng và tập trung giải quyết đúng một vấn đề, chủ động theo dõi trang **AWS "What's New"** để cập nhật tính năng mới cho các bộ SDK/IaC, và giữ thái độ kiên nhẫn khi trao đổi cùng maintainer.

### Hình ảnh tham dự

![First Cloud AI Journey: Community Day](/images/4-Event/event2-2026-10-31.jpg)

### Bài học rút ra

* Đây là sự kiện mang lại nhiều kiến thức thực tiễn nhất cho hướng **Serverless Data Pipeline** mà mình theo đuổi: từ kỹ thuật tách rời tác vụ bằng `Amazon SQS` (**Long Polling**, **DLQ**), quản lý cấu hình an toàn qua **Parameter Store**, tuân thủ **Least Privilege** cho từng **IAM Role**, đến việc dùng IaC để kiểm soát tài nguyên và chi phí chặt chẽ.
* Những chia sẻ về đóng góp mã nguồn mở cũng giúp mình rèn thói quen viết commit rõ ràng, chia Pull Request nhỏ gọn và giữ cấu trúc repository sạch sẽ khi làm việc nhóm.
