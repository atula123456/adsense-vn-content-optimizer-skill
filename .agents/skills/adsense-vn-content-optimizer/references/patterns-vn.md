# 14 Mẫu Lỗi Chính sách, Nội dung Mỏng & Thất thoát RPM (Thị trường Việt Nam)

Dùng danh sách này để đối chiếu trong Bước 3 của Workflow. Mỗi mẫu có mã nhận diện (`VN-01` → `VN-14`) để đưa vào báo cáo.

---

### Nhóm 1: Rủi ro Chính sách & Cấp Tài khoản (Ưu tiên P0)

#### `VN-01`: Vi phạm chéo từ Site vệ tinh dùng chung Tài khoản AdSense (DMCA / Nội dung cấm)
- **Triệu chứng**: Site chính sạch nhưng các site vệ tinh nhỏ (nhạc chuông, tải file, phim/truyện, tổng hợp không bản quyền) dùng chung tài khoản AdSense đang dính cảnh báo đỏ/vàng DMCA hoặc chia sẻ tệp trái phép trong Policy Center.
- **Rủi ro**: Vi phạm lặp lại ở site nhỏ chiếm 2–5% thu nhập có thể khiến Google **vô hiệu hóa cả tài khoản AdSense**, làm mất trắng nguồn thu của site chính.
- **Cách sửa**: Xử lý xóa triệt để nội dung vi phạm hoặc gỡ hoàn toàn mã AdSense khỏi các site rủi ro cao; tuyệt đối không đặt site bản quyền mập mờ chung tài khoản với tài sản chính.

#### `VN-02`: Auto-refresh trang hoặc reload quảng cáo trên trang dữ liệu thời gian thực
- **Triệu chứng**: Trang cập nhật trực tiếp (giá vàng, tỷ giá, tỷ số, bảng dữ liệu live) dùng `<meta http-equiv="refresh">`, `location.reload()`, hoặc gọi lại `adsbygoogle.push({})` theo chu kỳ để tăng impression.
- **Rủi ro**: Vi phạm trực tiếp chính sách **Invalid Traffic** -> hạn chế quảng cáo hoặc khóa tài khoản.
- **Cách sửa**: Chỉ cập nhật phần dữ liệu bên trong bảng DOM bằng **AJAX / WebSocket / SSE**; giữ nguyên toàn bộ slot quảng cáo AdSense trong suốt phiên xem trang.

#### `VN-03`: Bẫy bấm nhầm trên Mobile (*Accidental Clicks / Confirmed Click*)
- **Triệu chứng**: Đặt banner quảng cáo sát trên/dưới nút tương tác (*Tìm kiếm*, *Tra cứu*, *Chọn ngày/danh mục*, *Tải về*); hoặc quảng cáo load muộn đẩy nút bấm xuống đúng lúc người dùng chạm.
- **Rủi ro**: Google kích hoạt **Confirmed Click** (bắt xác nhận 2 lần mới tính click -> sụt mạnh CTR/RPM).
- **Cách sửa**: Đặt khoảng đệm tối thiểu `20px–24px`, gắn nhãn *"Quảng cáo"* rõ ràng, đặt `min-height` cố định chặn CLS, không kẹp quảng cáo giữa cụm nút điều hướng.

#### `VN-04`: Quảng cáo che Header / Lấn át màn hình đầu Mobile (360–390px)
- **Triệu chứng**: Top Anchor Ad che kín thanh Header/Menu, kết hợp Auto Ad lớn ngay bên dưới đẩy tiêu đề H1 và nội dung chính xuống quá 55–60% màn hình điện thoại.
- **Rủi ro**: Vi phạm *Better Ads Standards* & *Valuable Inventory*, gây pogo-sticking làm tụt thứ hạng Google Search.
- **Cách sửa**: Bảo đảm H1 + nội dung/công cụ chính xuất hiện ngay trong viewport đầu tiên; nếu muốn chuyển Top Anchor → Bottom Anchor trên site đang có Anchor đóng góp doanh thu lớn, **bắt buộc chạy Thử nghiệm 50/50 trong 14 ngày** thay vì đổi đột ngột 100%.

#### `VN-05`: Ngôn ngữ nhạy cảm / Link out vi phạm Brand Safety & Publisher Restrictions
- **Triệu chứng**: Bài viết dùng từ ngữ gắn với nội dung bị hạn chế (cá cược, nội dung 18+, cam kết tài chính sai lệch, phần mềm crack) hoặc banner/link đối tác/bình luận spam dẫn ra trang vi phạm.
- **Rủi ro**: Kích hoạt bộ lọc *Publisher Restrictions* hoặc khiến các thương hiệu lớn loại trừ domain khi đấu giá -> CPC bị bóp thấp (chỉ ~\$0.01).
- **Cách sửa**: Chuẩn hóa ngôn từ khách quan/chuyên môn, kiểm duyệt chặt bình luận và rà soát định kỳ toàn bộ outbound links.

#### `VN-06`: Chặn nhầm `Mediapartners-Google`, lỗi `/ads.txt` phình to & lỗi JS toàn trang
- **Triệu chứng**: `robots.txt` hoặc WAF/Cloudflare chặn crawler của AdSense vào giờ cao điểm; file `/ads.txt` phình hàng trăm dòng reseller cũ/trùng lặp ID/lỗi cú pháp; hoặc Console có lỗi JS chưa bắt `null` làm gián đoạn khởi tạo quảng cáo.
- **Rủi ro**: Giảm khả năng định giá ngữ cảnh (contextual bidding), lỗi xác thực chuỗi cung ứng (SPO) và mất impression trên trình duyệt.
- **Cách sửa**: Mở tường minh `Mediapartners-Google` & `Googlebot`, dọn `/ads.txt` chỉ giữ đúng các đối tác đang chạy thực tế (1 dòng `google.com, pub-..., DIRECT, f08c47fec0942fa0`), sửa sạch lỗi Console JS.

---

### Nhóm 2: Thất thoát Doanh thu (Viewability / Ad Stack — Ưu tiên P1)

#### `VN-07`: Bẫy Viewability cực thấp từ `Multiplex` / `Auto In-page` rải sâu dưới trang
- **Triệu chứng**: Trong báo cáo `Ad formats`, định dạng `Multiplex` hoặc `Auto In-page` tạo ra hàng chục % tổng impressions nhưng **Active View Viewable cực thấp** (ví dụ Multiplex < 5–10% hoặc Auto In-page < 45%), eCPM chỉ \$0.02–\$0.04.
- **Rủi ro**: Hàng triệu impressions "không ai nhìn thấy" kéo tụt điểm chất lượng Viewability của cả domain xuống dưới 50%, khiến thuật toán đấu giá trả eCPM thấp cho cả các vị trí tốt.
- **Cách sửa**: Chạy **Thử nghiệm 50/50 (14 ngày)** tắt `Multiplex` hoặc hạ mức *Tải quảng cáo (Ad load)* ở nửa dưới trang; xóa các đơn vị Manual Viewability <40% (như In-feed/footer rác) và dồn về 2–3 vị trí Manual Display có Viewability >60–70%.

#### `VN-08`: Bỏ trống "Mỏ vàng" trên Desktop (Impressions/PV cực thấp)
- **Triệu chứng**: Trong báo cáo `Platforms`, **Desktop** có Viewability rất cao (70–80%) và eCPM cao hơn Mobile, nhưng chỉ đạt **0.2–0.5 impressions/pageview** khiến Page RPM Desktop rất thấp. Thường do tắt **`Quảng cáo thanh bên` (Side rails)** & **`Vignette màn hình rộng`**, hoặc nhường vị trí đẹp trên Desktop cho mạng native giá thấp (như MGID).
- **Cách sửa**: So sánh doanh thu thực tế của mạng thứ 3 với giá trị vùng hiển thị; nếu thấp hơn AdSense thì gỡ bỏ hoàn toàn, gỡ các khung sticky cũ để bật **Google Side rails + Wide Vignette** hoặc đặt trực tiếp 2–3 Manual Display Units trên cột chính Desktop.

#### `VN-09`: Lồng mã AdSense vào `<iframe>` tự chế hoặc CSS Desktop tràn ngang Mobile
- **Triệu chứng**: Nhúng `<ins class="adsbygoogle">` bên trong file `iframe` cục bộ (`.jsp`/`.php`/`.html`); hoặc trang chỉ load CSS desktop làm bảng/khối rộng >450px tràn ngang trên màn hình 390px.
- **Rủi ro**: AdSense nằm trong iframe tự tạo bị mất ngữ cảnh nội dung, đo sai Viewability và lỗi responsive; layout tràn ngang trên Mobile khiến responsive ads tính sai chiều rộng và làm xấu UX/SEO.
- **Cách sửa**: Nhúng trực tiếp thẻ `<ins class="adsbygoogle">` vào DOM trang chính (kèm `min-height` cố định và thu gọn khi `data-ad-status="unfilled"`), bổ sung `@media (max-width: 480px)` để bảng và nội dung vừa khít 100% viewport Mobile.

---

### Nhóm 3: Nội dung Mỏng & Lỗi SEO Programmatic (Ưu tiên P1–P2)

#### `VN-10`: Trang tạo tự động (*Programmatic Thin Pages*) trống ngữ cảnh
- **Triệu chứng**: Hàng nghìn URL tự động theo ngày/tỉnh thành/mã sản phẩm/từ khóa chỉ chứa 1 bảng dữ liệu thô hoặc vài dòng lặp khuôn, không có mô tả giá trị hay liên kết hữu ích.
- **Rủi ro**: Dễ bị đánh giá là *Low Value Content* / *Scaled Content Abuse*, lãng phí crawl budget.
- **Cách sửa**: Bổ sung khối tóm tắt động mang thông tin thực sự hữu ích, liên kết điều hướng logic và dữ liệu định danh riêng cho từng thực thể; rà soát GSC trước khi gộp hoặc kiểm soát index các trang lưu trữ sâu không có traffic.

#### `VN-11`: Trang Tiện ích / Công cụ chỉ có Widget, thiếu hướng dẫn & FAQ
- **Triệu chứng**: Trang công cụ (tra cứu, tính toán, quy đổi, lịch...) chỉ có 1 form JS mà gần như không có văn bản `<p>` giải thích trong HTML tĩnh.
- **Rủi ro**: Crawler thấy nội dung mỏng, khó xếp hạng các từ khóa long-tail và dễ bị rớt duyệt AdSense ở site mới.
- **Cách sửa**: Giữ công cụ ngay đầu trang để phục vụ nhanh Search Intent, bổ sung phía dưới công cụ: hướng dẫn sử dụng 3 bước, công thức/quy tắc giải thích, ví dụ minh họa và khối **`FAQPage` schema** (3–5 câu hỏi thực tế).

#### `VN-12`: Index Bloat do tham số URL, trang tìm kiếm nội bộ & Tag/Category rỗng
- **Triệu chứng**: Google index tràn lan các URL dạng `/?page=...`, `/?filter=...`, `/tim-kiem?q=...`, hoặc hàng trăm trang tag chỉ có 1–2 bài viết.
- **Rủi ro**: Loãng sức mạnh SEO domain, tăng tỷ lệ trang chất lượng thấp.
- **Cách sửa**: Chuẩn hóa `canonical` về URL tĩnh chính; gắn `noindex, follow` cho trang kết quả tìm kiếm nội bộ và bộ lọc không nhắm từ khóa SEO (luôn kiểm tra GSC 16 tháng trước khi `noindex` trên site lớn).

#### `VN-13`: Nội dung AI thô / Tin tức copy-paste không biên tập & không ghi nguồn
- **Triệu chứng**: Bài viết sao chép từ báo khác hoặc xuất thẳng từ AI chung chung, không số liệu kiểm chứng, ảnh chụp màn hình dính watermark nguồn khác.
- **Rủi ro**: Vi phạm *Scraped Content*, giảm E-E-A-T và tụt traffic sau các đợt Core Update của Google.
- **Cách sửa**: Biên tập lại bằng góc nhìn phân tích riêng, bổ sung bảng so sánh/dữ liệu thực tế, trích dẫn nguồn chính thức rõ ràng và sử dụng hình ảnh/biểu đồ tự tạo có bản quyền sạch.

#### `VN-14`: Bài Evergreen lỗi thời & Core Web Vitals kém trên mạng 4G di động
- **Triệu chứng**: Bài hướng dẫn quy định/thuế/thủ tục/so sánh vẫn dùng số liệu cũ nhiều năm; ảnh nặng chưa chuyển sang WebP/AVIF, script bên thứ 3 chặn render làm LCP > 3s hoặc INP > 300ms.
- **Rủi ro**: Giảm độ tin cậy (Trust), rớt thứ hạng Mobile-First Indexing và giảm Active View Viewability.
- **Cách sửa**: Rà soát cập nhật bài trụ cột định kỳ mỗi 6 tháng (hiển thị rõ ngày *"Cập nhật lần cuối"*), nén ảnh WebP/AVIF có `width`/`height` cố định và trì hoãn (defer) các widget không thiết yếu.
