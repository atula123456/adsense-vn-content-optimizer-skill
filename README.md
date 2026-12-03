# AdSense Content & Revenue Optimizer Skill (Vietnam & Organic Search)

Agent Skill chuyên biệt để **kiểm tra (audit), bảo vệ tài khoản khỏi rủi ro chính sách và tối ưu doanh thu (RPM / Viewability)** cho các website phục vụ người dùng **Việt Nam**, lấy **Google Organic Search (Mobile-first)** làm nguồn traffic chủ lực — phù hợp với cổng thông tin tra cứu, trang tiện ích, blog chuyên ngành và trang tin tức.

## Tính năng chính

- **4 Cổng chặn P0 (Blocker Gates)**: Phát hiện sớm các lỗi có thể dẫn đến hạn chế phân phát quảng cáo hoặc khóa tài khoản (vi phạm chính sách/bản quyền DMCA chéo giữa các site chung tài khoản, auto-refresh/accidental clicks, chặn `Mediapartners-Google`/SSR, thiếu trang pháp lý & `/ads.txt` lỗi).
- **Bảng chấm điểm 10 tiêu chí có trọng số (0–40 điểm rủi ro)**: Đo lường khách quan chất lượng nội dung, E-E-A-T, trải nghiệm Mobile 360px, Core Web Vitals (**LCP, INP, CLS**) trên 4G Việt Nam và Index Bloat.
- **14 Mẫu lỗi thực tế tại thị trường Việt Nam (`VN-01` → `VN-14`)**: Bao gồm bẫy *Auto Ads Viewability thấp* (như Multiplex/In-page rải sâu dưới trang), lồng AdSense vào iframe, Desktop bị bỏ trống lượt hiển thị, Programmatic Thin Content, AI thô và Index Bloat.
- **10 Mẫu trang & bài viết SEO Việt Nam an toàn AdSense**: Đầy đủ cấu trúc H1–H3, dữ liệu/Assets, Schema hợp lệ (`FAQPage`, `Article`, `WebApplication` — không nhầm `QAPage`) và vị trí đặt AdSense chống bấm nhầm (*Confirmed Click*).
- **Lộ trình triển khai 2 chế độ**:
  - **Mode A**: Website lớn đang có traffic Organic Search ổn định (ưu tiên bảo vệ SEO, tăng Viewability & RPM qua A/B Test).
  - **Mode B**: Website / chuyên mục mới chuẩn bị nộp duyệt AdSense (vượt lỗi *Low Value Content*).

## Cấu trúc thư mục

```text
.agents/skills/adsense-vn-content-optimizer/
├── SKILL.md                               # Hướng dẫn chính (YAML frontmatter + quy trình 7 bước)
└── references/
    ├── criteria-vn.md                     # 4 Cổng chặn P0 + Bảng điểm 10 tiêu chí có trọng số
    ├── patterns-vn.md                     # 14 mẫu lỗi nội dung mỏng, chính sách & tối ưu RPM (VN-01..VN-14)
    ├── templates-vn-seo.md                # 10 mẫu trang/bài viết SEO Việt Nam an toàn AdSense
    ├── execution-plan.md                  # Lộ trình Mode A (site lớn đang chạy) & Mode B (site mới duyệt)
    └── output-report-template.md          # Khung báo cáo đầu ra chuẩn hóa bằng tiếng Việt
```

## Cách cài đặt & sử dụng

### 1. Dùng trực tiếp với Antigravity
Clone repo này hoặc sao chép thư mục `.agents/skills/adsense-vn-content-optimizer/` vào:
- `.agents/skills/` ở thư mục gốc dự án của bạn (chỉ dùng cho dự án đó), hoặc
- `~/.gemini/config/skills/` (dùng toàn cục cho mọi dự án trên máy).

### 2. Dùng với Claude Code / Cursor / các Agent hỗ trợ chuẩn `SKILL.md`
Sao chép thư mục `adsense-vn-content-optimizer/` vào `.claude/skills/` hoặc thư mục skills tương ứng của công cụ bạn đang dùng.

### 3. Ví dụ Prompt sử dụng

- **Audit tổng thể website đang chạy (Mode A)**:
  > *"Dùng skill `adsense-vn-content-optimizer` đánh giá rủi ro chính sách AdSense, bố cục Mobile 390px, Viewability và đề xuất kế hoạch tăng RPM cho website `https://example.vn`."*
- **Phân tích dữ liệu báo cáo AdSense thực tế**:
  > *"Dùng `adsense-vn-content-optimizer` phân tích bảng CSV `Ad formats` và ảnh báo cáo `Platforms` / `Policy Center` này, chỉ ra nguyên nhân RPM thấp và các công tắc Auto Ads cần bật/tắt."*
- **Chuẩn bị duyệt AdSense cho site mới (Mode B)**:
  > *"Kiểm tra website của tôi theo chế độ Mode B của `adsense-vn-content-optimizer` để phát hiện lỗi Low Value Content, đề xuất 5 dàn ý bài trụ cột chuẩn SEO Việt Nam và lộ trình 3 tuần trước khi nộp đơn duyệt."*

## Giấy phép

Phát hành theo giấy phép [MIT License](./LICENSE).
