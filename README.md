# Báo cáo Thực tập & AWS Workshop — Nguyễn Thành Khiêm

Trang báo cáo tổng kết kỳ thực tập **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Viet Nam** (`14/09/2026 – 30/11/2026`), được xây dựng bằng **Hugo** (`hugo-theme-learn`) với nội dung song ngữ **Tiếng Việt / English** và tự động deploy lên **GitHub Pages**.

## Thông tin sinh viên

- **Họ và tên:** Nguyễn Thành Khiêm
- **MSSV:** `SE190060`
- **Trường:** Đại học FPT — **Ngành:** Trí tuệ nhân tạo
- **Lớp:** `FCAJ - FPT - Season 4` — **Nhóm:** `CBT_TEAM`
- **Đơn vị thực tập:** Công ty TNHH Amazon Web Services Viet Nam

## Liên kết nhanh

- **Báo cáo Live (Tiếng Việt):** https://khiemdong2005.github.io/workshop_NguyenThanhKhiem/vi/
- **Báo cáo Live (English):** https://khiemdong2005.github.io/workshop_NguyenThanhKhiem/
- **Ứng dụng MediMind Clinical AI (Live HTTPS):** https://d2typ9pphzk4as.cloudfront.net
- **Video Demo Live (YouTube):** https://www.youtube.com/watch?v=vF3kyvuShqo
- **Mã nguồn dự án (`chatbot_medical`):** https://github.com/MediMind-Clinical-AI/chatbot_medical
- **Dự toán chi phí AWS (13 dịch vụ):** https://calculator.aws/#/estimate?id=ec26a26022ee93e0eb9785a0048f4dca71eb6fb3

## Nội dung chính của báo cáo

| Mục | Thư mục | Tóm tắt nội dung |
| --- | --- | --- |
| **1. Nhật ký công việc** | `content/1-Worklog/` | Ghi chép chi tiết quá trình học AWS, làm lab và phát triển dự án qua **11 tuần** (`14/09/2026 – 30/11/2026`). |
| **2. Đề xuất dự án** | `content/2-Proposal/` | Đề xuất **MediMind Clinical AI** trên kiến trúc **AWS VPC 3 tầng Multi-AZ** (`ap-southeast-1`), lộ trình 12 tuần, ngân sách & rủi ro. |
| **3. Các bài Blog đã đăng** | `content/3-BlogsPosted/` | 3 bài tìm hiểu dịch vụ AWS: **Amazon Comprehend Medical**, **Amazon Transcribe Medical** và **Amazon Bedrock Evaluations**. |
| **4. Sự kiện đã tham gia** | `content/4-EventParticipated/` | Ghi nhận **6 sự kiện** cộng đồng FCAJ / AWS (nội dung tiếp thu, bài học áp dụng và ảnh tham gia). |
| **5. Workshop thực hành** | `content/5-Workshop/` | Hướng dẫn **8 chương (`5.1` – `5.8`)** triển khai MediMind Clinical AI lên AWS (VPC, EC2 ASG, RDS, EFS, ALB, WAF, CloudFront, CloudWatch, Budgets, Cleanup, Live Demo & hướng phát triển). |
| **6. Tự đánh giá** | `content/6-Self-evaluation/` | Tổng kết 11 tuần thực tập, bảng tự đánh giá 12 tiêu chí, nhận xét bản thân theo 8 khía cạnh và các điểm cần cải thiện. |
| **7. Chia sẻ & đóng góp** | `content/7-Feedback/` | Đánh giá chung theo 6 tiêu chí, mức độ hài lòng, đề xuất cải thiện và chia sẻ sau kỳ thực tập. |

## Chạy và kiểm tra trên máy local

Yêu cầu cài đặt **Hugo Extended `0.167.0`** (đúng phiên bản đang dùng trong CI `.github/workflows/hugo.yml`), sau đó chạy tại thư mục gốc repository:

```sh
hugo server --baseURL http://localhost:1313/ --disableFastRender
```

Truy cập trình duyệt tại:
- Tiếng Việt: `http://localhost:1313/vi/`
- English: `http://localhost:1313/`

Để build kiểm tra bản production:

```sh
hugo --minify
```

## Cấu trúc thư mục

- `content/`: toàn bộ nội dung Markdown song ngữ (`_index.md` và `_index.vi.md` / `index.md` và `index.vi.md`).
- `static/`: hình ảnh minh họa, tài liệu PDF (`medimind-aws-pricing-calculator.pdf`), CSS và tài nguyên tĩnh.
- `layouts/`: bố cục và shortcode tùy chỉnh.
- `themes/hugo-theme-learn/`: mã nguồn theme Hugo Learn được lưu trực tiếp trong repo.
- `archetypes/`: mẫu khởi tạo file nội dung mới cho Hugo.
- `config.toml`: cấu hình `baseURL`, đa ngôn ngữ (`en` / `vi`) và giao diện.
- `.github/workflows/hugo.yml`: workflow GitHub Actions tự động build (`hugo --minify`) và deploy lên GitHub Pages khi push nhánh `main`.

> **Lưu ý triển khai:** Thư mục `public/` được liệt kê trong `.gitignore` và do Hugo tự sinh lúc build. Để GitHub Pages tự cập nhật, vào **Settings → Pages → Source** và chọn **GitHub Actions**.
