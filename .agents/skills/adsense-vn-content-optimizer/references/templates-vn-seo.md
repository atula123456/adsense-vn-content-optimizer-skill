# 10 Mẫu Trang & Bài Viết SEO Việt Nam (An toàn AdSense & Tối ưu Organic Search)

Mọi mẫu đều thiết kế theo nguyên tắc **Mobile-first (360–390px)**, **trả lời nhanh Search Intent trước**, **chống bấm nhầm quảng cáo (Confirmed Click)** và **giữ Brand Safety cao**.

---

### 1) Trang Tra cứu Dữ liệu / Bảng tổng hợp theo Chủ đề (Data Hub Page)
- **H1**: `[Chủ đề tra cứu] hôm nay - Cập nhật [Ngày/Khu vực] mới nhất`
- **Cấu trúc H2–H3**:
  - Bảng dữ liệu chính (render SSR ngay đầu trang, vừa khít viewport 360px)
  - H2: Tóm tắt biến động / Điểm nổi bật kỳ này
  - H2: Biểu đồ lịch sử & Đối chiếu theo mốc thời gian
  - H2: Nguồn dữ liệu, lịch cập nhật & Lưu ý tra cứu
- **Assets**: Bảng HTML responsive (`table-layout: fixed` gọn trên mobile), biểu đồ nhẹ (SVG/WebP).
- **SEO & Schema**: `BreadcrumbList`, `WebPage` (kèm `dateModified`), liên kết nội bộ tới kỳ trước/kỳ sau và các mục liên quan.
- **Vị trí AdSense an toàn**: Không che bảng dữ liệu ở màn hình đầu Mobile; đặt 1 Manual Responsive Unit ngay dưới bảng chính (cách tối thiểu `20px`, `min-height: 280px`), 1 unit dưới khối lịch sử.

### 2) Trang Công cụ Tiện ích Trực tuyến (Utility / Calculator Page)
- **H1**: `Công cụ [Tên công cụ — vd: Tính thuế / Tra cứu / Quy đổi] trực tuyến chính xác`
- **Cấu trúc H2–H3**:
  - Form công cụ tương tác (ở ngay đầu trang, nút chạm tối thiểu `40–44px`)
  - H2: Hướng dẫn sử dụng công cụ trong 3 bước
  - H2: Công thức / Quy tắc tính toán áp dụng hiện hành
  - H2: Ví dụ minh họa thực tế
  - H2: Câu hỏi thường gặp (FAQ)
- **Assets**: Form nhẹ tải nhanh (INP < 200ms), bảng ví dụ minh họa rõ ràng.
- **SEO & Schema**: `WebApplication` + `BreadcrumbList` + `FAQPage` (tuyệt đối không dùng `QAPage`).
- **Vị trí AdSense an toàn**: **Không đặt quảng cáo sát nút Submit/Tính toán** (cách tối thiểu `24px`); đặt 1 unit phía dưới khối kết quả trả về và 1 unit giữa phần hướng dẫn.

### 3) Bài Phân tích Dữ liệu & Thống kê (Data-Driven Analysis)
- **H1**: `Thống kê & Phân tích [Chủ đề/Ngành] năm [Năm]: Dữ liệu & Xu hướng`
- **Cấu trúc H2–H3**:
  - H2: Tóm tắt các phát hiện chính (Key Findings)
  - H2: Bảng số liệu tổng hợp & Phương pháp thu thập
  - H2: Phân tích chi tiết từng nhóm chỉ số (nhiều H3)
  - H2: Nhận định & Khuyến nghị thực tế
- **Assets**: Biểu đồ tự thiết kế, bảng số liệu so sánh theo tháng/năm.
- **SEO & Schema**: `Article` + `BreadcrumbList`; trích dẫn rõ nguồn dữ liệu gốc để tăng mạnh E-E-A-T.
- **Vị trí AdSense an toàn**: 1 unit sau phần tóm tắt dữ liệu chính, 1 unit giữa các H2 lớn, 1 unit cuối bài trước khối bài liên quan.

### 4) Cẩm nang Hướng dẫn Thủ tục / Quy trình (Evergreen How-To Guide)
- **H1**: `Hướng dẫn chi tiết [Thủ tục / Quy trình] mới nhất: Điều kiện, Hồ sơ & Lưu ý`
- **Cấu trúc H2–H3**:
  - H2: Điều kiện áp dụng & Chuẩn bị cần thiết
  - H2: Các bước thực hiện chi tiết (Bước 1 → Bước N)
  - H2: Bảng chi phí / Thuế / Thời hạn xử lý (nếu có)
  - H2: Những lỗi thường gặp cần tránh
  - H2: Giải đáp thắc mắc phổ biến
- **Assets**: Checklist tải/xem nhanh, ảnh chụp màn hình từng bước (nén WebP, không watermark bên khác).
- **SEO & Schema**: `Article` + `FAQPage`; ghi rõ ngày *"Cập nhật lần cuối"* và dẫn chiếu văn bản/nguồn chính thức.
- **Vị trí AdSense an toàn**: Đặt giữa các H2 chính, cách bảng biểu và checklist tối thiểu `20px`.

### 5) Bài So sánh Chuyên sâu (Versus Comparison)
- **H1**: `So sánh [Lựa chọn A] và [Lựa chọn B]: Bảng đối chiếu & Nên chọn loại nào?`
- **Cấu trúc H2–H3**:
  - H2: Bảng so sánh nhanh (Thông số, Chi phí, Ưu/Nhược điểm, Đối tượng phù hợp)
  - H2: Đánh giá chi tiết [Lựa chọn A]
  - H2: Đánh giá chi tiết [Lựa chọn B]
  - H2: Kết luận: Trường hợp nào nên chọn A hay B?
- **Assets**: Bảng so sánh 2–3 cột tối ưu mobile, ảnh thực tế hoặc sơ đồ minh họa.
- **SEO & Schema**: `Article` + `BreadcrumbList`; trung lập, khách quan (nhắm đúng từ khóa thương mại có CPC cao).
- **Vị trí AdSense an toàn**: Đặt dưới bảng so sánh nhanh và giữa hai mục đánh giá chi tiết.

### 6) Bài Đánh giá Chuyên sâu (In-Depth Review)
- **H1**: `Đánh giá chi tiết [Sản phẩm / Dịch vụ] [Năm]: Trải nghiệm thực tế, Ưu & Nhược điểm`
- **Cấu trúc H2–H3**:
  - H2: Tổng quan & Thông số chính
  - H2: Trải nghiệm sử dụng thực tế (kèm bằng chứng/ảnh thật)
  - H2: Ưu điểm nổi bật & Điểm hạn chế
  - H2: So sánh với các lựa chọn thay thế cùng phân khúc
  - H2: Tổng kết — Có đáng chọn không?
- **Assets**: Ảnh tự chụp/ảnh test thực tế, bảng tổng hợp thông số.
- **SEO & Schema**: `Article` + `BreadcrumbList`; thể hiện rõ *Experience* (trải nghiệm thật) trong E-E-A-T.
- **Vị trí AdSense an toàn**: Sau đoạn mở đầu 2–3 đoạn văn, giữa phần trải nghiệm và cuối bài.

### 7) Bài Khắc phục Lỗi / Xử lý Sự cố (Troubleshooting Guide)
- **H1**: `Cách khắc phục lỗi [Tên/Mã lỗi] nhanh chóng trên [Nền tảng/Thiết bị]`
- **Cấu trúc H2–H3**:
  - H2: Nguyên nhân gây ra lỗi [Mã lỗi]
  - H2: Cách sửa 1 (Nhanh nhất — hiệu quả cao nhất)
  - H2: Cách sửa 2 & Cách sửa 3 (Chuyên sâu)
  - H2: Cách phòng tránh lỗi tái diễn
- **Assets**: Ảnh chụp màn hình báo lỗi và thao tác sửa từng bước.
- **SEO & Schema**: `Article` + `BreadcrumbList`; nhắm đúng từ khóa mã lỗi tìm kiếm cao.
- **Vị trí AdSense an toàn**: Đặt giữa các phương pháp sửa lỗi, không chen giữa các bước thao tác liền mạch.

### 8) Kho Hỏi Đáp Chuẩn Hóa (FAQ Knowledge Base)
- **H1**: `Giải đáp [20–30] câu hỏi thường gặp về [Chủ đề]`
- **Cấu trúc H2–H3**:
  - Mục lục nhảy nhanh (Table of Contents) gọn trên mobile
  - H2: Nhóm câu hỏi cơ bản (H3 cho từng câu hỏi)
  - H2: Nhóm câu hỏi kỹ thuật / quy định chi tiết
  - H2: Nhóm câu hỏi xử lý tình huống đặc biệt
- **Assets**: Bảng tóm tắt thuật ngữ, liên kết tới các bài hướng dẫn chi tiết.
- **SEO & Schema**: Dùng **`FAQPage` schema** (KHÔNG dùng `QAPage` vì `QAPage` chỉ dành cho diễn đàn có nhiều người dùng trả lời 1 câu hỏi).
- **Vị trí AdSense an toàn**: Đặt 1 unit giữa mỗi nhóm H2 lớn (không chèn quảng cáo giữa từng cặp H3 gây vỡ mạch đọc).

### 9) Bài Tin tức & Bình luận Chuyên sâu (News Commentary)
- **H1**: `[Sự kiện / Thay đổi chính sách]: Tác động thực tế & Những điều cần biết`
- **Cấu trúc H2–H3**:
  - H2: Tóm tắt diễn biến chính (dẫn rõ nguồn công bố chính thức)
  - H2: Phân tích tác động cụ thể tới người dùng / thị trường Việt Nam
  - H2: Đối chiếu với bối cảnh trước đó (bảng/dữ liệu tự tổng hợp)
  - H2: Khuyến nghị hành động cho người đọc
- **Assets**: Đồ họa/bảng tóm tắt tự dựng, không copy ảnh dính watermark báo điện tử khác.
- **SEO & Schema**: `NewsArticle` / `Article`, có tên tác giả/ban biên tập và thời gian cập nhật rõ ràng.
- **Vị trí AdSense an toàn**: 1 unit sau phần tóm tắt sự kiện, 1 unit giữa bài phân tích, 1 unit cuối bài.

### 10) Trang Trụ cột Chủ đề (Pillar Page / Evergreen Hub)
- **H1**: `Cẩm nang toàn tập về [Chủ đề lớn] từ A đến Z`
- **Cấu trúc H2–H3**:
  - H2: Tổng quan khái niệm & Bức tranh toàn cảnh
  - H2: Hướng dẫn bắt đầu cho người mới
  - H2: Kiến thức nâng cao & Các công cụ hỗ trợ
  - H2: Danh mục bài viết chuyên sâu liên quan (Cluster links)
- **Assets**: Sơ đồ tổng quan, bảng tổng hợp tài nguyên, mục lục điều hướng.
- **SEO & Schema**: `Article` / `WebPage` + `BreadcrumbList`; đóng vai trò Hub điều phối sức mạnh liên kết nội bộ cho cả cụm chủ đề (thay thế hiệu quả cho hàng chục bài ngắn mỏng <300 từ).
- **Vị trí AdSense an toàn**: Đặt đều theo các H2 chính (khoảng cách ≥400–500 từ giữa các in-article unit), đảm bảo mật độ quảng cáo <30% chiều cao nội dung trên mobile.
