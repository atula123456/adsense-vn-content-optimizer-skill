# Lộ trình Triển khai Thực tế (2 Chế độ: Site Lớn vs Site Mới)

Không áp dụng máy móc một lịch 7 ngày cứng nhắc cho mọi website. Chọn đúng chế độ phù hợp với hiện trạng để tránh tụt traffic SEO, sốc doanh thu hoặc bị Google từ chối duyệt lặp lại.

---

## Mode A: Website lớn đang có traffic Organic Search ổn định

**Mục tiêu**: Bảo vệ tài khoản AdSense, cải thiện Active View Viewability (>60%), khai thác vùng bị bỏ trống (đặc biệt Desktop) và nâng RPM bền vững thông qua đo lường cuốn chiếu (không thay đổi ồ ạt cùng lúc).

### Đợt 1 (Tuần 1 — Ngày 1–7): Khóa rủi ro P0 & Ăn phần "dễ nhất, chắc nhất"
- **Bảo vệ tài khoản & Kỹ thuật nền**:
  - Kiểm tra *Policy Center* toàn tài khoản: xử lý hoặc gỡ mã AdSense khỏi các site vệ tinh vi phạm bản quyền (DMCA) / nội dung cấm (`VN-01`).
  - Dọn sạch `/ads.txt` (chỉ giữ đúng đối tác đang chạy thực tế, không trùng lặp ID, không lỗi cú pháp) và xác nhận `robots.txt` mở cho `Googlebot` + `Mediapartners-Google` (`VN-06`).
  - Sửa sạch lỗi Console JS trên trang và gỡ bỏ các slot rác có Viewability <40% / eCPM \$0.02.
- **Khai thác Desktop & Rà soát mạng thứ 3**:
  - Đối chiếu doanh thu thực tế của các mạng quảng cáo phụ (nếu có) so với diện tích chiếm dụng; gỡ mạng giá thấp gây chậm trang.
  - Nếu Desktop có `Impressions/PV < 0.8`: gỡ các khung sticky tự chế/iframe `.jsp`/`.php`, đồng bộ bật **`Quảng cáo thanh bên` (Side rails)** + **`Vignette màn hình rộng`** trong `Định dạng lớp phủ` (hoặc đặt trực tiếp Manual Display Units trong DOM).
- **KPI đo sau 7 ngày**: 0 cảnh báo P0; Desktop tăng rõ rệt `Impressions/PV` và doanh thu tuần; không phát sinh lỗi Console/chồng đè quảng cáo.

### Đợt 2 (Tuần 2–3 — Ngày 8–21): Nâng Viewability Mobile & A/B Test Auto Ads
- **Nguyên tắc**: Không tắt đột ngột định dạng đang chiếm tỷ trọng doanh thu lớn; dùng **Tối ưu hóa → Thử nghiệm (Experiments 50/50 trong 14 ngày)** trong AdSense.
- **Triển khai**:
  - Chạy **Thử nghiệm 50/50 tắt `Multiplex`** nếu báo cáo `Ad formats` cho thấy Viewability <10–20% và eCPM thấp (`VN-07`).
  - Fix CSS Responsive Mobile (`≤480px`) để bảng dữ liệu và nội dung không tràn ngang màn hình `360–390px` (`VN-09`).
  - Đặt trực tiếp **2–3 Manual Responsive Units trong DOM** (không bọc iframe) ở vị trí mắt nhìn lâu nhất với `min-height` cố định (`CLS < 0.1`), thu gọn khi `unfilled`, và khoảng đệm `≥20px` quanh nút bấm (`VN-03`).
  - Sau khi hoàn tất test Multiplex, cân nhắc test 50/50 hạ mức *Ad load* của Auto In-page ở vùng dưới sâu để dồn giá thầu vào vùng Viewability cao.
- **KPI đo sau 14 ngày**: Viewability Mobile tăng từ <50% lên **≥60%**; CLS < 0.1; theo dõi **Tổng doanh thu ròng cả site** (lưu ý thuật toán định giá Viewability của Google thường cần 10–14 ngày để phản ánh vào eCPM).

### Đợt 3 (Tuần 4 trở đi): Chuẩn hóa Nội dung, Index Bloat & Nâng tầng Ad Stack
- Hoàn thiện 5 trang pháp lý ở footer (*Giới thiệu, Liên hệ, Chính sách bảo mật, Điều khoản sử dụng, Miễn trừ trách nhiệm*).
- Xuất dữ liệu GSC (16 tháng) trước khi xử lý Index Bloat: chỉ gắn `canonical` / `noindex, follow` cho các URL tham số/tìm kiếm nội bộ **không có traffic search**.
- Gộp các bài mỏng (<300 từ) thành bài Pillar chuẩn SEO Việt Nam; bổ sung hướng dẫn + `FAQPage` schema cho các trang tiện ích.
- Với website quy mô lớn (hàng chục triệu PV/tháng) đã đạt Viewability >60%: cân nhắc thử nghiệm **Google Ad Manager (GAM) + AdX / Header Bidding** (qua đối tác GCPP uy tín, test trước trên 10–20% traffic để so sánh Net RPM thực nhận với AdSense thuần).

---

## Mode B: Website / Chuyên mục mới chuẩn bị nộp duyệt Google AdSense

**Mục tiêu**: Xây dựng nền tảng sạch, nội dung giàu giá trị, chờ Google re-crawl & index sạch trước khi nộp đơn để tránh vòng lặp từ chối *Low Value Content*.

### Tuần 1: Dọn sạch & Dựng nền tảng kỹ thuật
- Xóa hoặc `noindex` mọi trang placeholder, tag rỗng, trang tham số.
- Hoàn thiện đầy đủ các trang pháp lý (Giới thiệu, Liên hệ, Bảo mật, Điều khoản, Miễn trừ trách nhiệm), menu điều hướng rõ ràng, kết nối GA4 + Google Search Console, nộp sitemap sạch.
- Xác nhận trang render SSR tốt và `robots.txt` mở cho `Googlebot` + `Mediapartners-Google`.

### Tuần 2: Xuất bản cụm nội dung trụ cột (Tối thiểu 15–25 trang/bài chất lượng)
- Áp dụng các mẫu trong [templates-vn-seo.md](./templates-vn-seo.md) để tạo hệ sinh thái nội dung có chiều sâu, liên kết nội bộ chặt chẽ, hình ảnh/bảng biểu bản quyền sạch, ngôn từ an toàn Brand Safety.
- Kiểm tra tốc độ Mobile (LCP < 2.5s, INP < 200ms, CLS < 0.1).

### Tuần 3: Xác minh Index sạch & Nộp duyệt
- **Quan trọng**: Kiểm tra Google Search Console (*Indexing → Pages*) và truy vấn `site:domain.vn` để đảm bảo Google **đã loại bỏ các trang mỏng cũ** và **đã index đầy đủ bài chất lượng mới** (thường cần 7–14 ngày sau khi chỉnh sửa).
- Gắn mã AdSense trực tiếp vào `<head>`, tạo `/ads.txt` chuẩn và gửi đơn xét duyệt; duy trì xuất bản đều 2–3 bài/tuần trong suốt thời gian chờ Google duyệt.
