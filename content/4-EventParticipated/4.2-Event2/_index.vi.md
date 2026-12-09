---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Fireside Chat with Dr. Werner Vogels: Navigating the Future of Cloud & AI in Vietnam

### Thông tin chung

* **Thời gian:** Thứ Sáu, ngày 02/10/2026
* **Địa điểm:** Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh
* **Vai trò tham gia:** Người tham dự
* **Diễn giả & Điều phối:**
  * **Dr. Werner Vogels** – Vice President & Chief Technology Officer (CTO), Amazon
  * **Nguyễn Gia Hưng** – Solutions Architect Manager, AWS Vietnam
  * **Mỹ Nguyễn** – Sr. Prototyping Architect, AWS Vietnam

### Nội dung chính tiếp thu

#### 1. Thiết kế hệ thống ở quy mô lớn & Câu chuyện ra đời **Dynamo**
* **Dr. Werner Vogels** chia sẻ lại sự cố sập cụm cơ sở dữ liệu lớn của Amazon trong mùa mua sắm cao điểm hơn hai thập kỷ trước. Từ việc phân tích lại các mẫu truy cập thực tế, đội ngũ nhận ra khoảng 70% tác vụ chỉ là tra cứu key-value đơn giản, 20% thao tác trên một bảng đơn lẻ và chỉ khoảng 10% thực sự cần tính năng quan hệ phức tạp.
* Phát hiện đó đã thúc đẩy sự ra đời của kiến trúc lưu trữ phân tán **Dynamo** và đặt nền móng cho **Amazon DynamoDB** sau này, một minh chứng rõ ràng rằng kiến trúc dữ liệu phải xuất phát từ đặc thù truy cập (access pattern) thực tế chứ không nên mặc định dồn mọi thứ vào một loại cơ sở dữ liệu duy nhất.

#### 2. Tư duy hệ thống và kỹ năng giao tiếp của kỹ sư hiện đại
* Phá bỏ định kiến về người lập trình viên chỉ làm việc tách biệt với màn hình, **Dr. Werner Vogels** nhấn mạnh hai năng lực cốt lõi là tư duy hệ thống và giao tiếp.
* Khách hàng hay các bên liên quan thường mang đến một "giải pháp đóng gói sẵn" (ví dụ: *"chúng ta cần dùng AI cho việc này"*). Nhiệm vụ thực sự của một kỹ sư giỏi là đặt câu hỏi đào sâu để tìm ra vấn đề gốc rễ cần giải quyết trước khi chọn công nghệ.

#### 3. AI sinh mã nguồn & Trách nhiệm của kỹ sư
* Đề cập đến làn sóng AI tạo sinh và `Agentic AI`, ông ví các công cụ sinh mã hiện nay giống như một trình biên dịch ngôn ngữ tự nhiên chưa hoàn toàn chính xác: chúng rút ngắn đáng kể thời gian dựng mẫu thử (prototyping), nhưng người kỹ sư vẫn chịu trách nhiệm hoàn toàn về chất lượng, các trường hợp biên, bảo mật và độ tin cậy khi đưa hệ thống vào vận hành.

#### 4. Cơ hội công nghệ tại Việt Nam
* Trong phần trao đổi cùng cộng đồng, ông đánh giá cao tốc độ chuyển đổi số và lực lượng kỹ sư trẻ năng động tại Việt Nam, đồng thời khuyến khích sinh viên đầu tư nghiêm túc vào kiến thức nền tảng về hệ thống phân tán và điện toán đám mây.

### Hình ảnh tham dự

![Fireside Chat with Dr. Werner Vogels](/images/4-Event/event1-2026-10-02.jpg)

### Bài học rút ra

* Với định hướng **Kỹ thuật Dữ liệu**, câu chuyện về **Dynamo** giúp mình ghi nhớ nguyên tắc: luôn phân tích khối lượng dữ liệu, tần suất đọc/ghi và nhu cầu truy vấn trước khi chọn dịch vụ lưu trữ hay xử lý trên AWS.
* Khi mới bắt đầu hành trình thực tập tại FCAJ, việc nắm vững các thành phần nền tảng (`IAM`, `VPC`, `Compute`, `Storage`) và rèn kỹ năng đọc tài liệu chính thức quan trọng hơn nhiều so với việc chạy theo quá nhiều công cụ phức tạp cùng lúc.
* Mình xem các công cụ AI hỗ trợ viết code hay cấu hình hạ tầng như bản nháp tăng tốc, luôn cần tự kiểm tra kỹ lưỡng và hiểu rõ từng dòng trước khi triển khai.
