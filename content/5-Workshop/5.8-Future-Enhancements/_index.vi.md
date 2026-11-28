---
report_key: "workshopChapters"
report_language: "vi"
report_fields: {"shortTitle": "Hướng phát triển tương lai", "customTitle": "5.8. Hướng phát triển tương lai (Future Enhancements)", "summary": "Tổng hợp các hướng cải tiến thực tế cho MediMind Clinical AI sau kỳ thực tập: mở rộng tính năng người dùng, nâng cấp Hybrid OCR giảm độ trễ & tăng độ chính xác, và tối ưu hạ tầng AWS khi vận hành dài hạn.", "content": "Định hướng mở rộng tính năng người dùng, xây dựng Hybrid Model cho OCR đơn thuốc nhằm giảm độ trễ và tăng độ chính xác, cùng kế hoạch nâng cấp hạ tầng AWS (ECS Fargate, SQS, Route 53 + ACM, RDS Multi-AZ) cho MediMind Clinical AI sau kỳ thực tập.", "notes": "", "steps": [{"num": "5.8.1", "title": "Mở rộng tính năng cho người dùng", "summary": "Các cải tiến dự kiến nhằm giúp người dân và người lớn tuổi sử dụng thuận tiện hơn trong theo dõi sức khỏe hằng ngày:", "bullets": ["**Quản lý hồ sơ cho người thân:** Hiện tại mỗi tài khoản chỉ gắn 1 hồ sơ cá nhân. Sau này có thể cho phép tạo thêm nhiều hồ sơ trong cùng một tài khoản để theo dõi đơn thuốc và lịch uống thuốc cho bố mẹ hoặc con nhỏ.", "**Gửi thông báo nhắc uống thuốc tự động:** Hiện tại lịch uống thuốc mới xem trực tiếp trên web. Có thể làm thêm chức năng gửi thông báo tự động qua email hoặc thông báo trên điện thoại đúng giờ uống thuốc để người dùng đỡ quên.", "**Nhập triệu chứng bằng giọng nói:** Thêm nút nói tiếng Việt chuyển thành chữ (*Speech-to-Text*) để người lớn tuổi dễ sử dụng hơn, không cần gõ dài trên điện thoại.", "**Ghi chép chỉ số sức khỏe hằng ngày:** Cho người dùng lưu lại huyết áp, đường huyết, cân nặng theo ngày để xem biểu đồ theo dõi và đính kèm luôn vào bản tóm tắt tiền khám."]}, {"num": "5.8.2", "title": "Cải thiện phần AI, Hybrid OCR và dữ liệu", "summary": "Các nâng cấp tập trung vào tốc độ phản hồi, độ chính xác đọc đơn thuốc và độ phủ dữ liệu y tế thực tế:", "bullets": ["**Xây dựng mô hình lai (Hybrid Model) cho OCR đơn thuốc:** Kết hợp bộ đọc OCR nhẹ (chạy nhanh để tách vùng chữ và bảng thuốc) với mô hình Vision LLM (chỉ xử lý các vùng chữ mờ, viết tắt hoặc khó nhận dạng) nhằm **giảm độ trễ (latency)** khi tải ảnh và **tăng độ chính xác** đọc tên thuốc, hàm lượng và liều dùng.", "**Kiểm tra trùng thuốc giữa nhiều đơn:** Hiện tại hệ thống mới đọc và kiểm tra từng đơn thuốc riêng lẻ. Sẽ làm thêm bước đối chiếu giữa nhiều đơn thuốc người dùng đang uống cùng lúc để cảnh báo nếu bị trùng hoạt chất hoặc có thuốc không nên dùng chung.", "**Mở rộng dữ liệu y khoa và cơ sở y tế:** Cập nhật thêm tài liệu chuẩn cho các bệnh thường gặp ở Việt Nam (tiểu đường, cao huyết áp, sốt xuất huyết...) và bổ sung thêm danh sách bệnh viện, phòng khám ở các tỉnh thành khác ngoài TP.HCM và Hà Nội.", "**Thử nghiệm chuyển sang Amazon Bedrock:** Khi vận hành lâu dài có thể chuyển phần gọi AI sang **Amazon Bedrock** để dữ liệu nằm trong hạ tầng AWS và hạn chế tình trạng bị giới hạn lượt gọi (`429`) từ API bên ngoài."]}, {"num": "5.8.3", "title": "Nâng cấp hạ tầng AWS khi đưa vào chạy lâu dài", "summary": "Các thay đổi kiến trúc AWS dự kiến khi chuyển từ quy mô đồ án/thực tập sang phục vụ lượng người dùng lớn hơn:", "bullets": ["**Chuyển từ EC2 sang Amazon ECS Fargate:** Hiện tại nhóm đang chạy Docker trên EC2 và phải tự tạo lại Golden AMI khi cập nhật lớn. Chuyển sang **ECS Fargate** sẽ đỡ công bảo trì hệ điều hành và dễ tăng giảm số lượng container hơn.", "**Tách xử lý ảnh OCR và gửi email sang Amazon SQS:** Đưa các tác vụ tốn thời gian (đọc ảnh đơn thuốc nặng, gửi email nhắc lịch) ra chạy nền qua hàng đợi để web phản hồi nhanh hơn khi có nhiều người dùng cùng lúc.", "**Gắn tên miền riêng và bật RDS Multi-AZ:** Gắn tên miền chính thức bằng **Route 53 + ACM** thay cho link CloudFront mặc định, đồng thời bật **RDS Multi-AZ** (đã tạo sẵn subnet group 2 AZ) để tránh gián đoạn database nếu một AZ gặp sự cố."]}]}
report_index: 7
report_shared: {"code": "5.8"}
title: "Hướng phát triển tương lai"
date: "2026-11-28"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

# 5.8. Hướng phát triển tương lai (Future Enhancements)

> Các hạng mục dưới đây là **định hướng phát triển dự kiến sau kỳ thực tập**, không phải tính năng đã triển khai trong phiên bản hiện tại.

## 5.8.1 — Mở rộng tính năng cho người dùng

- **Quản lý hồ sơ cho người thân:** Hiện tại mỗi tài khoản chỉ gắn 1 hồ sơ cá nhân. Sau này có thể cho phép tạo thêm nhiều hồ sơ trong cùng một tài khoản để theo dõi đơn thuốc và lịch uống thuốc cho bố mẹ hoặc con nhỏ.
- **Gửi thông báo nhắc uống thuốc tự động:** Hiện tại lịch uống thuốc mới xem trực tiếp trên web. Có thể làm thêm chức năng gửi thông báo tự động qua email hoặc thông báo trên điện thoại đúng giờ uống thuốc để người dùng đỡ quên.
- **Nhập triệu chứng bằng giọng nói:** Thêm nút nói tiếng Việt chuyển thành chữ (*Speech-to-Text*) để người lớn tuổi dễ sử dụng hơn, không cần gõ dài trên điện thoại.
- **Ghi chép chỉ số sức khỏe hằng ngày:** Cho người dùng lưu lại huyết áp, đường huyết, cân nặng theo ngày để xem biểu đồ theo dõi và đính kèm luôn vào bản tóm tắt tiền khám.

## 5.8.2 — Cải thiện phần AI, Hybrid OCR và dữ liệu

- **Xây dựng mô hình lai (Hybrid Model) cho OCR đơn thuốc:** Kết hợp bộ đọc OCR nhẹ (chạy nhanh để tách vùng chữ và bảng thuốc) với mô hình Vision LLM (chỉ xử lý các vùng chữ mờ, viết tắt hoặc khó nhận dạng) nhằm **giảm độ trễ (latency)** khi tải ảnh và **tăng độ chính xác** đọc tên thuốc, hàm lượng và liều dùng.
- **Kiểm tra trùng thuốc giữa nhiều đơn:** Hiện tại hệ thống mới đọc và kiểm tra từng đơn thuốc riêng lẻ. Sẽ làm thêm bước đối chiếu giữa nhiều đơn thuốc người dùng đang uống cùng lúc để cảnh báo nếu bị trùng hoạt chất hoặc có thuốc không nên dùng chung.
- **Mở rộng dữ liệu y khoa và cơ sở y tế:** Cập nhật thêm tài liệu chuẩn cho các bệnh thường gặp ở Việt Nam (tiểu đường, cao huyết áp, sốt xuất huyết...) và bổ sung thêm danh sách bệnh viện, phòng khám ở các tỉnh thành khác ngoài TP.HCM và Hà Nội.
- **Thử nghiệm chuyển sang Amazon Bedrock:** Khi vận hành lâu dài có thể chuyển phần gọi AI sang **Amazon Bedrock** để dữ liệu nằm trong hạ tầng AWS và hạn chế tình trạng bị giới hạn lượt gọi (`429`) từ API bên ngoài.

## 5.8.3 — Nâng cấp hạ tầng AWS khi đưa vào chạy lâu dài

- **Chuyển từ EC2 sang Amazon ECS Fargate:** Hiện tại nhóm đang chạy Docker trên EC2 và phải tự tạo lại Golden AMI khi cập nhật lớn. Chuyển sang **ECS Fargate** sẽ đỡ công bảo trì hệ điều hành và dễ tăng giảm số lượng container hơn.
- **Tách xử lý ảnh OCR và gửi email sang Amazon SQS:** Đưa các tác vụ tốn thời gian (đọc ảnh đơn thuốc nặng, gửi email nhắc lịch) ra chạy nền qua hàng đợi để web phản hồi nhanh hơn khi có nhiều người dùng cùng lúc.
- **Gắn tên miền riêng và bật RDS Multi-AZ:** Gắn tên miền chính thức bằng **Route 53 + ACM** thay cho link CloudFront mặc định, đồng thời bật **RDS Multi-AZ** (đã tạo sẵn subnet group 2 AZ) để tránh gián đoạn database nếu một AZ gặp sự cố.
