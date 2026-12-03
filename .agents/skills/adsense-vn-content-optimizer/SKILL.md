---
name: adsense-vn-content-optimizer
description: >-
  Audit, optimize, and protect content quality, SEO organic traffic, and Google
  AdSense compliance/RPM for Vietnamese websites—especially mobile-first,
  search-driven utility, data, news, and content portals. Use when assessing
  "Low Value Content" or Policy Center risks, diagnosing low Viewability/RPM
  from AdSense reports, fixing programmatic thin pages or mobile CLS/accidental
  clicks, designing AdSense-safe Vietnamese SEO content templates, or creating
  a phased remediation and monetization roadmap.
---

# AdSense Content, Policy & Revenue Optimizer (Việt Nam & Organic Search)

Skill này trang bị quy trình chuẩn để kiểm tra (audit), khắc phục rủi ro chính sách và tối ưu chất lượng nội dung + doanh thu quảng cáo cho các website phục vụ người dùng **Việt Nam**, lấy **Google Organic Search** làm nguồn truy cập chủ lực (cổng tra cứu dữ liệu, trang tiện ích, blog chuyên ngành, trang tin tức).

## 1. Bối cảnh mặc định (Domain Context)

Trừ khi người dùng nêu khác, mặc định áp dụng các đặc thù của thị trường Việt Nam:
- **Thiết bị & Mạng**: **Mobile-first (75–90% traffic di động trên màn hình 360–412px, mạng 4G)**; tuy nhiên **Desktop** thường có Viewability & eCPM cao hơn và hay bị bỏ trống lượt hiển thị nếu cấu hình sai.
- **Nguồn traffic**: Chủ yếu từ **Google Organic Search** với hành vi tìm kiếm thông tin/tra cứu nhanh (phiên ngắn 15–60 giây trên trang tiện ích hoặc đọc sâu trên trang hướng dẫn/tin tức).
- **4 Nút thắt phổ biến nhất tại thị trường VN**:
  1. **Rủi ro cấp tài khoản & Chính sách**: Vi phạm bản quyền DMCA / nội dung bị hạn chế từ các site vệ tinh dùng chung tài khoản AdSense, hoặc ngôn ngữ nhạy cảm làm giảm Brand Safety (kéo tụt CPC).
  2. **Programmatic Thin Content / Index Bloat**: Hàng nghìn trang tự động theo ngày/danh mục/tham số lọc có nội dung mỏng hoặc trùng lặp.
  3. **Viewability thấp & Auto Ads rải quá loãng**: Auto Ads In-page / Multiplex rải sâu dưới trang làm tỷ lệ *Active View Viewable* tụt dưới 50%, kéo giảm giá thầu eCPM toàn domain.
  4. **Trải nghiệm Mobile & Bấm nhầm (*Accidental Clicks / Confirmed Click*)**: Quảng cáo che Header/nội dung đầu trang, bảng/layout bị tràn ngang màn hình 390px, nhảy CLS quanh nút thao tác chính, hoặc auto-refresh sai luật.

## 2. Inputs cần thu thập

- **Chế độ đánh giá**:
  - **Mode A — Site lớn đang vận hành**: Ưu tiên bảo vệ tài khoản, xử lý cảnh báo Policy Center, tăng Viewability & RPM qua A/B Test mà **không làm tụt thứ hạng SEO** hoặc phá hỏng UX.
  - **Mode B — Site mới / Chuyên mục mới xin duyệt AdSense**: Ưu tiên đạt chuẩn chất lượng nội dung, pháp lý và index sạch trước khi nộp đơn duyệt.
- **Phạm vi kiểm tra**: Danh sách URL đại diện (Trang chủ, trang chuyên mục/hub, trang chi tiết/lưu trữ, trang tiện ích/công cụ, bài viết/tin tức), source code trong workspace, hoặc dữ liệu báo cáo AdSense (ảnh/CSV `Platforms`, `Sites`, `Ad formats`, `Ad units`, `Policy Center`).
- **Ngữ cảnh bổ sung (nếu có)**: Tỷ lệ Mobile/Desktop, có chạy thêm mạng quảng cáo thứ 3 không, có traffic từ EEA/UK/Thụy Sĩ hay không.

## 3. Workflow thực thi (7 bước)

Thực hiện tuần tự, chỉ đọc các file trong `references/` khi bước tương ứng yêu cầu:

1. **Thu thập phạm vi, dữ liệu AdSense & mẫu trang đại diện**
   - Nếu có file/code trong workspace hoặc số liệu AdSense (CSV/ảnh): đọc và tổng hợp các chỉ số cốt lõi (Page RPM, Impression RPM/eCPM, Active View Viewability, Impressions/PV theo Mobile vs Desktop và theo từng định dạng `Anchor`, `Vignette`, `In-page`, `Multiplex`, `Manual Display`, `Ad Intents`).
   - Nếu là URL live: kiểm tra bằng công cụ duyệt web/tìm kiếm khả dụng trên cả **Desktop (`1440x900`)** và **Mobile (`390x844`)**, đồng thời kiểm tra `/robots.txt`, `/ads.txt`, lỗi Console JS và HTML server-side (SSR).
   - Luôn chọn đủ các **nhóm trang đại diện** (không chỉ kiểm tra 1 trang chủ).

2. **Kiểm tra Cổng chặn P0 (Blocker Gates) & Chấm điểm 10 tiêu chí**
   - Đọc [criteria-vn.md](./references/criteria-vn.md).
   - Kiểm tra **4 Cổng chặn P0 trước tiên** (An toàn chính sách & DMCA cấp tài khoản; Không Auto-refresh & Chống bấm nhầm Mobile; Crawler `Mediapartners-Google`/SSR; Trang pháp lý & `/ads.txt` chuẩn). Bất kỳ Gate nào trượt đều gắn nhãn **`CRITICAL`** ngay đầu báo cáo.
   - Chấm điểm theo 10 tiêu chí có trọng số (0–2 điểm rủi ro/tiêu chí, tổng tối đa 40 điểm) và phân loại mức rủi ro.

3. **Đối chiếu 14 mẫu lỗi đặc thù Việt Nam**
   - Đọc [patterns-vn.md](./references/patterns-vn.md).
   - Ánh xạ từng vấn đề tìm thấy vào mã lỗi (`VN-01` → `VN-14`) kèm bằng chứng cụ thể (số liệu AdSense, URL, phần tử DOM/CSS, dòng `/ads.txt`).

4. **Lập kế hoạch khắc phục & Tối ưu RPM (Khách quan, không tô hồng)**
   - Phân nhóm hành động theo **`P0` (Khẩn cấp — bảo vệ tài khoản)** → **`P1` (Tác động lớn — Viewability, Desktop, Mobile UX/CLS)** → **`P2` (Bền vững — E-E-A-T, Content Pillar, nâng tầng Ad Stack)**.
   - **Nguyên tắc an toàn doanh thu & SEO**:
     - Không bao giờ đề xuất tắt đột ngột định dạng đang chiếm tỷ trọng doanh thu lớn (như Anchor/Vignette/Auto In-page) mà không chạy **Thử nghiệm (Experiments 50/50 trong 14 ngày)**.
     - Không xóa/đổi URL hoặc gắn `noindex` hàng loạt các trang đang có traffic Organic Search khi chưa đối chiếu dữ liệu Google Search Console.
     - Ước lượng mức tăng doanh thu **khách quan theo trần thực tế của thị trường Việt Nam (Tier-3)**, tránh phóng đại.

5. **Đề xuất dàn ý & chuẩn hóa nội dung SEO Việt Nam**
   - Đọc [templates-vn-seo.md](./references/templates-vn-seo.md).
   - Chọn **3–5 mẫu trang/bài viết** phù hợp nhất với nhóm trang đang yếu hoặc cần mở rộng Organic Search sạch Brand Safety.
   - Xuất dàn ý H1–H3 tiếng Việt tự nhiên, Assets, Schema hợp lệ (`FAQPage`, `Article`, `WebApplication`, `BreadcrumbList` — **không nhầm sang `QAPage`**) và vị trí đặt Manual AdSense an toàn cho Mobile/Desktop.

6. **Lập lộ trình triển khai thực tế**
   - Đọc [execution-plan.md](./references/execution-plan.md).
   - Chọn **Mode A** (site lớn đang vận hành) hoặc **Mode B** (site mới chuẩn bị duyệt) và chia đợt triển khai cuốn chiếu để đo được hiệu quả của từng thay đổi.

7. **Đóng gói báo cáo theo mẫu chuẩn**
   - Đọc [output-report-template.md](./references/output-report-template.md).
   - Xuất một báo cáo thống nhất bằng **tiếng Việt**, có bảng điểm, bằng chứng cụ thể, checklist QA cho Dev/SEO/Content và danh sách hạng mục cần xác minh thủ công.

## 4. Nguyên tắc kiểm soát chất lượng (Guardrails)

- **Chính sách & Bảo vệ tài khoản là số 1**: Một site vệ tinh vi phạm bản quyền (DMCA) hoặc nội dung cấm dùng chung tài khoản AdSense có thể làm mất trắng toàn bộ hệ thống site chính.
- **Số liệu thật quyết định — không phỏng đoán**: Luôn ưu tiên phân tích dữ liệu `Ad formats` và `Platforms` thực tế (ví dụ: không tắt `Ad Intents` hay `Từ khóa dự phòng` nếu báo cáo cho thấy eCPM cao; không tắt `Anchor` đang chiếm 30–40% doanh thu).
- **Bảo vệ Organic Search Mobile**: Nội dung chính phải xuất hiện ngay màn hình đầu 360px, không tràn ngang, **LCP < 2.5s, INP < 200ms, CLS < 0.1**.
- **Không dùng kiến thức AdSense lỗi thời**:
  - Không áp dụng luật cũ "tối đa 3 quảng cáo/trang" (đã bỏ từ 2016) — đánh giá theo **Valuable Inventory**, **Better Ads Standards** và **Active View Viewability (>60%)**.
  - Dùng **INP** thay cho FID.
  - Không tự chế popup GDPR bằng `localStorage` hay bịa API `non_personalized`; nếu có traffic đáng kể từ EEA/UK/Thụy Sĩ thì chỉ dùng **Google-certified CMP (IAB TCF + Consent Mode v2)**.

## 5. Tài liệu tham chiếu (Load on demand)

- [references/criteria-vn.md](./references/criteria-vn.md): 4 Cổng chặn P0 + Bảng chấm điểm 10 tiêu chí có trọng số cho thị trường VN.
- [references/patterns-vn.md](./references/patterns-vn.md): 14 mẫu lỗi nội dung mỏng, chính sách, Viewability & kỹ thuật AdSense (`VN-01` → `VN-14`).
- [references/templates-vn-seo.md](./references/templates-vn-seo.md): 10 mẫu trang & bài viết SEO Việt Nam an toàn AdSense.
- [references/execution-plan.md](./references/execution-plan.md): Lộ trình triển khai thực tế theo Mode A (site lớn) và Mode B (site mới).
- [references/output-report-template.md](./references/output-report-template.md): Khung báo cáo đầu ra chuẩn hóa.
