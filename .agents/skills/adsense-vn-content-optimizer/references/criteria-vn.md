# Tiêu chí Đánh giá AdSense, Nội dung & Doanh thu (Thị trường Việt Nam)

Quy trình đánh giá luôn gồm **2 lớp**: kiểm tra **4 Cổng chặn P0 (Blocker Gates)** trước, sau đó chấm **10 tiêu chí có trọng số**.

---

## Phần A: 4 Cổng chặn P0 (Blocker Gates — Bắt buộc ĐẠT)

Nếu vi phạm bất kỳ cổng nào dưới đây, trạng thái hệ thống/site tự động bị xếp hạng **`CRITICAL — CẦN XỬ LÝ NGAY`**, bất kể điểm tổng ở Phần B cao đến đâu.

### Gate 1: An toàn Chính sách & Rủi ro Chéo Cấp Tài khoản (*Policy & Cross-Site Risk*)
- **Đạt (PASS)**:
  - Không có cảnh báo nghiêm trọng lặp lại trong *Policy Center* (đặc biệt là **vi phạm bản quyền DMCA / chia sẻ tệp trái phép** từ các site vệ tinh dùng chung tài khoản AdSense).
  - Nội dung tuân thủ *Google Publisher Policies* & *Publisher Restrictions*: không chứa nội dung người lớn, cá cược/cờ bạc trái phép, phần mềm lậu, kích động thù hận, hay dẫn link affiliate/banner tới dịch vụ bị cấm.
- **Trượt (FAIL)**: Có site dùng chung tài khoản đang bị chặn/hạn chế vì DMCA lặp lại (rủi ro khóa toàn bộ tài khoản publisher); hoặc trang chứa từ khóa/liên kết vi phạm nhóm nội dung cấm.

### Gate 2: Không Invalid Traffic & Chống Bẫy bấm nhầm (*Accidental Clicks*)
- **Đạt (PASS)**:
  - Các trang cập nhật dữ liệu thời gian thực (tỷ giá, giá vàng, thời tiết, tỷ số, lịch...) cập nhật dữ liệu bằng AJAX/WebSocket/SSE **mà KHÔNG reload cả trang hoặc tự động refresh khối quảng cáo AdSense**.
  - Khoảng đệm an toàn giữa quảng cáo và nút tương tác chính (*Tìm kiếm*, *Tra cứu*, *Tải xuống*, *Menu*, *Phân trang*) tối thiểu `16px–24px`; không để quảng cáo load muộn đẩy nút bấm xuống (CLS) gây phạt **Confirmed Click**.
- **Trượt (FAIL)**: Dùng `<meta http-equiv="refresh">`, `location.reload()`, hoặc tự gọi lại `adsbygoogle.push({})` trên slot đã có quảng cáo; quảng cáo dán sát nút bấm hoặc che nội dung/điều hướng chính trên mobile.

### Gate 3: Khả năng thu thập của Crawler (`Googlebot` & `Mediapartners-Google`) + SSR
- **Đạt (PASS)**: `robots.txt` cho phép cả `Googlebot` và `Mediapartners-Google`; HTML trả về từ server (SSR/SSG) đã có sẵn nội dung chính; WAF/Cloudflare không chặn hoặc thách thức CAPTCHA với crawler Google vào giờ cao điểm; không có lỗi JS nghiêm trọng làm gián đoạn render quảng cáo.
- **Trượt (FAIL)**: Chặn `Mediapartners-Google`, khóa nội dung sau login wall, hoặc render thuần CSR khiến HTML ban đầu trống rỗng (dễ bị đánh lỗi *Low Value Content*).

### Gate 4: Pháp lý, Minh bạch & Cấu hình `/ads.txt` chuẩn
- **Đạt (PASS)**: Footer có đầy đủ và truy cập được các trang: **Giới thiệu**, **Liên hệ**, **Chính sách bảo mật** (nêu rõ việc sử dụng cookie & Google AdSense), **Điều khoản sử dụng**, và **Miễn trừ trách nhiệm** (nếu là site tra cứu/dữ liệu/YMYL). File `/ads.txt` ở thư mục gốc sạch, đúng cú pháp, không trùng lặp ID và chỉ chứa đối tác thực sự đang chạy.
- **Trượt (FAIL)**: Thiếu Chính sách bảo mật/Liên hệ/Giới thiệu, link footer lỗi 404, hoặc file `/ads.txt` sai publisher ID, lỗi cú pháp hoặc phình to hàng trăm dòng reseller rác không sử dụng.

---

## Phần B: 10 Tiêu chí Chấm điểm Có Trọng số (Thang 0–2 điểm rủi ro)

Mỗi tiêu chí chấm theo mức độ **vấn đề (rủi ro)**:
- `0` = Đạt chuẩn tốt
- `1` = Cần cải thiện
- `2` = Có vấn đề nghiêm trọng

| # | Tiêu chí | Trọng số | Dấu hiệu đạt (`0`) | Dấu hiệu lỗi (`2`) |
| :-: | :--- | :-: | :--- | :--- |
| 1 | **Brand Safety & Tuân thủ ngữ cảnh nội dung** | **x3** | Ngôn từ khách quan, sạch chính sách, an toàn thương hiệu (giúp mở rộng tập nhà quảng cáo đấu giá) | Lạm dụng từ khóa nhạy cảm, giật tít phản cảm, nội dung gây hạn chế quảng cáo (kéo tụt CPC) |
| 2 | **Giá trị hữu ích & Chống nội dung mỏng (Thin Content)** | **x3** | Trang tra cứu/tiện ích có công cụ + hướng dẫn/ngữ cảnh rõ ràng; bài viết có chiều sâu, số liệu/ví dụ thực tế | Trang trống ngữ cảnh, trang tạo tự động (programmatic) lặp khuôn, bài <300 từ hoặc AI thô |
| 3 | **Trải nghiệm Mobile, Viewability & Bố cục Ad Stack** | **x3** | Màn hình 360px thấy ngay nội dung chính, không tràn ngang; **Active View Viewability ≥ 60%**; không bị Auto Ads/Multiplex rải rác; Desktop được khai thác đủ (≥1.3 imp/PV) | Top Anchor che Header, quảng cáo chiếm >50% màn hình đầu; Viewability <50%; bọc AdSense trong iframe tự chế; Desktop bị bỏ trống (<0.5 imp/PV) |
| 4 | **Core Web Vitals (LCP, INP, CLS) trên 4G VN** | **x2** | LCP < 2.5s, INP < 200ms, CLS < 0.1; đặt `min-height` cố định cho slot quảng cáo; thu gọn gọn gàng khi `unfilled` | Nhảy layout mạnh khi tải quảng cáo; nhiều script mạng thứ 3 giá thấp làm chậm trang & tăng INP |
| 5 | **Kiến trúc Index & Chống Index Bloat** | **x2** | Canonical chuẩn, tham số lọc (`?page=`, `?filter=`) và trang tìm kiếm nội bộ được kiểm soát; sitemap chỉ gồm URL 200 OK có giá trị | Hàng chục nghìn URL tham số, trang tìm kiếm nội bộ, tag/category rỗng bị Google index tràn lan |
| 6 | **E-E-A-T & Độ chính xác dữ liệu** | **x2** | Ghi rõ nguồn đối chiếu, ngày cập nhật, tác giả/ban biên tập, thông tin chính xác & kiểm chứng được | Thông tin lỗi thời nhiều năm, không nguồn trích dẫn, thiếu minh bạch đơn vị vận hành |
| 7 | **Đáp ứng Search Intent (Organic Search VN)** | **x2** | Trả lời thẳng nhu cầu tìm kiếm ngay đầu trang trước khi mở rộng nội dung phụ | Bắt người dùng cuộn qua nhiều quảng cáo/văn bản sáo rỗng mới thấy câu trả lời hoặc công cụ chính |
| 8 | **Tính nguyên bản (Originality)** | **x1** | Có dữ liệu tự tổng hợp, bảng so sánh, biểu đồ, hướng dẫn/trải nghiệm thực tế hoặc bình luận riêng | Copy-paste từ báo khác, dịch máy hoặc spin hàng loạt cùng một khuôn mẫu từ khóa |
| 9 | **Cấu trúc nội dung & Liên kết nội bộ** | **x1** | H1–H3 mạch lạc, bảng dễ đọc trên 360px, điều hướng & liên kết nội bộ hợp lý giữa Hub ↔ Bài chi tiết | Văn bản dính cục, bảng tràn ngang trên mobile, nhiều trang mồ côi (orphan pages) |
| 10 | **Quyền riêng tư (Việt Nam & Quốc tế)** | **x1** | Chính sách bảo mật rõ ràng; nếu có traffic đáng kể từ EEA/UK/CH thì dùng **Google-certified CMP (TCF + Consent Mode v2)** | Không công bố cookie/quảng cáo; hoặc có traffic châu Âu nhưng tự chế popup `localStorage` sai chuẩn |

---

## Phần C: Quy đổi Mức độ Rủi ro Tổng thể

- **Tổng điểm rủi ro tối đa**: `40 điểm` ($\sum \text{Điểm}_i \times \text{Trọng số}_i$).
- **Quy tắc phân loại**:
  - **Vi phạm bất kỳ Gate P0 nào** → **`CRITICAL`** (Ưu tiên xử lý P0 trước mọi tối ưu RPM).
  - **0 – 8 điểm** (và đạt đủ 4 Gate) → **`AN TOÀN (LOW RISK)`**: Tập trung A/B Test vị trí, tối ưu Viewability và mở rộng cụm từ khóa Organic Search.
  - **9 – 18 điểm** (và đạt đủ 4 Gate) → **`CẦN CẢI THIỆN (MEDIUM RISK)`**: Xử lý các mục điểm 2 có trọng số x3 và x2 trong 2 tuần.
  - **19 – 40 điểm** → **`RỦI RO CAO (HIGH RISK)`**: Nguy cơ tụt SEO, thất thoát RPM lớn hoặc bị hạn chế quảng cáo; cần kế hoạch khắc phục cuốn chiếu theo từng đợt.
