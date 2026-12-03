# Mẫu Báo cáo Đầu ra Chuẩn (Output Report Template)

Khi kết thúc Bước 7 của Workflow, trình bày báo cáo theo đúng cấu trúc dưới đây bằng **tiếng Việt**, ngắn gọn, trung thực số liệu, có bằng chứng cụ thể và phân rõ nhóm phụ trách (Admin AdSense / Dev / SEO / Content).

```markdown
# Báo cáo Audit Nội dung, Chính sách & Tối ưu Doanh thu Google AdSense
- **Website / Phạm vi**: [Tên miền hoặc danh sách URL/file đã kiểm tra]
- **Chế độ đánh giá**: [Mode A: Site lớn đang vận hành / Mode B: Site mới xin duyệt]
- **Thị trường & Nguồn traffic**: Việt Nam | Organic Search (Mobile-first)
- **Ngày đánh giá**: [YYYY-MM-DD]
- **Mức rủi ro tổng thể**: [CRITICAL / RỦI RO CAO / CẦN CẢI THIỆN / AN TOÀN] ([X]/40 điểm rủi ro)

---

## Tóm tắt Điều hành & Dữ liệu Thực tế (Nếu có báo cáo AdSense)

| Chỉ số | Thực tế hiện tại | Chuẩn mục tiêu (VN) | Nhận định gốc rễ |
| :--- | :---: | :---: | :--- |
| Page RPM / eCPM | ... | ... | ... |
| Active View Viewability (Mobile / Desktop) | ... | ≥ 60% | ... |
| Impressions / Pageview (Mobile / Desktop) | ... | ... | ... |
| Định dạng đóng góp chính & Định dạng gây loãng | ... | ... | ... |

---

## 1. Kết quả 4 Cổng chặn P0 (Blocker Gates)

| Cổng chặn P0 | Trạng thái | Bằng chứng / Ghi chú |
| :--- | :---: | :--- |
| Gate 1: An toàn chính sách & Rủi ro chéo DMCA cấp tài khoản | PASS / FAIL / CẦN XÁC MINH | ... |
| Gate 2: Không Auto-refresh & Chống bấm nhầm Mobile | PASS / FAIL / CẦN XÁC MINH | ... |
| Gate 3: Crawler (`Googlebot` + `Mediapartners-Google`), SSR & JS | PASS / FAIL / CẦN XÁC MINH | ... |
| Gate 4: Trang pháp lý Footer & `/ads.txt` chuẩn | PASS / FAIL / CẦN XÁC MINH | ... |

---

## 2. Bảng điểm 10 Tiêu chí (Thang 0–2 điểm rủi ro)

| # | Tiêu chí | Điểm (0–2) | Trọng số | Điểm quy đổi | Bằng chứng & Nhận xét ngắn |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1 | Brand Safety & Tuân thủ ngữ cảnh nội dung | ... | x3 | ... | ... |
| ... | ... | ... | ... | ... | ... |
| **Tổng** | | | **Tối đa 40** | **[X]** | **[Mức rủi ro]** |

---

## 3. Các mẫu lỗi phát hiện (`VN-01` → `VN-14`)

- **[Mã lỗi — vd: VN-07] [Tên lỗi]** *(Ưu tiên: P0/P1/P2 | Phụ trách: Admin/Dev/SEO/Content)*
  - **Bằng chứng**: [Số liệu AdSense / URL / phần tử DOM hoặc CSS cụ thể]
  - **Tác động**: [Chính sách AdSense / SEO Organic / Viewability & RPM]
  - **Hành động khắc phục**: [Các bước làm cụ thể, cách A/B Test an toàn]

---

## 4. Kế hoạch Hành động Cuốn chiếu (Action Plan)

### P0 — Xử lý ngay (Bảo vệ tài khoản & Chính sách)
- [ ] ...

### P1 — Đợt 1 & 2 (Tối ưu Viewability, Desktop, Mobile CSS/CLS & Ad Stack)
- [ ] ...

### P2 — Tăng trưởng bền vững (Content Pillar, E-E-A-T, Index Bloat & Nâng tầng Ad Stack)
- [ ] ...

---

## 5. Đề xuất 3–5 Dàn ý Nội dung / Trang Chuẩn hóa
(Chọn từ `references/templates-vn-seo.md`, tùy biến đúng lĩnh vực của website, gồm: H1–H3, Assets, Schema hợp lệ `FAQPage`/`Article`/`WebApplication`, và Vị trí đặt AdSense an toàn)

---

## 6. Lộ trình Triển khai, KPI & Hạng mục Cần xác minh thủ công
- **Lộ trình đề xuất**: [Tóm tắt theo Mode A hoặc Mode B, kèm kỳ vọng thực tế không tô hồng]
- **Cần xác minh thêm** *(nếu chưa có dữ liệu)*:
  - [ ] Báo cáo `Ad formats` & màn hình cài đặt Auto Ads
  - [ ] AdSense Policy Center toàn tài khoản
  - [ ] Google Search Console (traffic từng nhóm URL trước khi `noindex`/gộp)
  - [ ] PageSpeed Insights Mobile thực tế (LCP, INP, CLS)
```
