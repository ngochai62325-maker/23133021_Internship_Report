---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Nghiên cứu sâu cơ chế **Trust Policy vs. Permissions Policy** trong `sts:AssumeRole` (Same-account và Cross-account).
* Phân tích 2 kịch bản lỗ hổng **Confused Deputy** và viết hoàn chỉnh bản thảo bài blog kỹ thuật.
* Thiết kế sơ đồ minh họa Cross-Account `AssumeRole` trên draw.io và cùng nhóm chốt cấu trúc repository dự án.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu chi tiết cách AWS đánh giá quyền khi gọi `sts:AssumeRole`: <br>&emsp; + Trường hợp Same-account (chỉ định ARN cụ thể so với khai báo `root` + `aws:PrincipalArn`) <br>&emsp; + Trường hợp Cross-account bắt buộc thỏa mãn cả identity policy bên gọi lẫn Trust Policy bên đích | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> |
| 3 | - Phân tích 2 kịch bản lỗ hổng **Confused Deputy**: <br>&emsp; + Bên thứ ba (Third-Party SaaS) và lý do `sts:ExternalId` không phải bí mật nhưng vẫn chặn được giả mạo <br>&emsp; + Dịch vụ AWS (Service Principal) và cách ràng buộc bằng `aws:SourceArn`, `aws:SourceAccount` <br> - Lên dàn ý chi tiết cho bài viết chia sẻ trên AWS Study Group | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html> |
| 4 | - Viết bản nháp hoàn chỉnh cho bài blog kỹ thuật <br> - Bổ sung các đoạn JSON Condition minh họa và kiểm tra lại từng câu chữ đối chiếu với tài liệu AWS Docs | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html> |
| 5 | - Thiết kế sơ đồ minh họa luồng Cross-Account `AssumeRole` trên **draw.io**, chỉnh sửa lại bố cục các mũi tên để thể hiện rõ bước gọi STS và nhận bộ temporary credentials | 26/11/2026 | 26/11/2026 | <https://app.diagrams.net/> |
| 6 | - Rà soát và hoàn thiện bản thảo bài blog kỹ thuật cùng sơ đồ kiến trúc minh họa <br> - Họp nhóm thống nhất cấu trúc thư mục dự án, quy tắc `.gitignore` và nhánh làm việc để chuẩn bị khởi tạo GitHub repository <br> - Nhận mốc **$20 AWS Credit** từ chương trình AWS Builder Center | 27/11/2026 | 27/11/2026 | <https://docs.github.com/en/get-started/using-git/about-git> |

### Kết quả đạt được tuần 8:

* Hoàn thành bản thảo bài blog kỹ thuật về **AWS IAM Role, STS AssumeRole & Confused Deputy** bám sát AWS Docs.
* Hoàn thiện bản vẽ sơ đồ kiến trúc minh họa luồng Cross-Account `AssumeRole` trên draw.io.
* Thống nhất xong cấu trúc thư mục và quy ước làm việc trên Git cho repository dự án của nhóm.
* Nhận mốc **$20 AWS Credit** (`27/11/2026`) phục vụ triển khai và kiểm thử tài nguyên trên AWS.
