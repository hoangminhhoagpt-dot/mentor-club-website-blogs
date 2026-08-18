---
type: output
title: Đọc hiểu bảng 2.1 Web Hoàng Minh Hoá và viết lại prompt tạo schema bảng content blog
created: 2026-08-18
updated: 2026-08-18
tags: [lark-base, seo, wordpress, blog, schema]
sources: [lark-base-TxSrb3qKeaMqZDslH9Uln3yzgyb]
---

# Đọc hiểu bảng "2.1 Web Hoàng Minh Hoá"

> **Câu hỏi gốc:** "Em đọc hiểu và thấu suốt bảng này [link Lark Base]. Mục tiêu bảng này trên Lark Base sẽ chứa content, để đăng bài trên blog website, em viết lại prompt để tạo schema bảng này. Sau đó push lên git."

Dữ liệu bên dưới đọc trực tiếp từ Lark Open API ngày 2026-08-18, không suy đoán.

## 1. Bảng này là gì

| | |
|---|---|
| Base | `TxSrb3qKeaMqZDslH9Uln3yzgyb` — miền `studiosuccess.sg.larksuite.com`, 36 bảng |
| Bảng | `2.1 Web Hoàng Minh Hoá` (`tblZvnflMZWEOoa3`) |
| Quy mô | **36 cột · 110 dòng** |
| Trạng thái dòng | `Đã đăng` 72 · `Chờ viết` 37 · trống 1 |

Bản chất: **bảng kế hoạch SEO cho blog `hoangminhhoa.com`** (WordPress). Mỗi dòng là một bài dự kiến, bám vào một từ khoá chính, có meta, dàn ý, ảnh, rồi hứng số liệu GA4/GSC sau khi đăng.

Bảng nằm trong một chùm 4 bảng nối với nhau bằng liên kết hai chiều qua cột `Bài viết`:

| Bảng | Vai trò |
|---|---|
| `2.1 Web Hoàng Minh Hoá` | **bảng gốc** — mỗi dòng một bài |
| `2.2 SEO URL daily` | số liệu theo ngày cho từng URL: clicks, impressions, CTR, vị trí, sessions, leads, doanh thu |
| `2.3 GSC keyword daily` | số liệu theo ngày cho từng cặp URL × từ khoá, có `Nhóm thứ hạng` |
| `2.4 SEO summary 28 day` | tổng kết 28 ngày: tăng trưởng click, số keyword top 10, `Trạng thái SEO`, `Vấn đề chính`, `Hành động đề xuất` |

## 2. 36 cột hiện có, xếp theo mức dùng thật

Đếm số dòng có dữ liệu trên tổng 110:

| Mức dùng | Cột |
|---|---|
| **110/110 — dùng triệt để** | Tiêu đề bài viết · ID · Từ khoá chính · Volume tháng · Độ khó KD · Từ khoá phụ · Từ khoá người dùng · Danh mục WordPress · URL Slug · Meta Title · Meta Description · Người viết · Số từ mục tiêu · Schema Type · Internal Links · Số hình ảnh · Ghi chú SEO |
| **106–109** | Ngày đăng (109) · Trạng thái (109) · Outline (106) |
| **50–91 — dùng sau khi đăng** | Alt text ảnh (91) · GA4 Lượt xem / Sessions / Thời gian TB / Cập nhật (72) · Link web sau đăng (71) · Lan toả FB (69) · File ảnh (60) · WordPress Media ID (58) · Backlink Targets (50) |
| **2–24 — gần như bỏ trống** | Liên kết 2.4 (24) · Liên kết 2.2 (21) · Liên kết 2.3 (8) · Link ảnh Drive (2) · Lan toả Email (2) · Kết quả ranking (0) |

Đọc bảng này thấy rõ: **phần lập kế hoạch được làm rất kỹ** (17 cột đầy 100%), **phần đo lường chạy được một nửa** (GA4 có, GSC gần như chưa nối), **phần sản xuất và xuất bản thì trống hoàn toàn**.

## 3. Năm lỗ hổng khiến bảng chưa dùng để đăng bài được

1. **Không có cột chứa nội dung.** Cột xa nhất là `Outline` (dàn ý H1/H2). Thân bài nằm ngoài bảng → không đăng tự động được, và không ai biết bản nào là bản cuối.
2. **Không có cơ chế kích hoạt đăng.** Không có ô tick, không có `Chế độ đăng` (nháp/công khai), không có nơi ghi kết quả. `Link web sau đăng` là điền tay sau khi đã đăng thủ công.
3. **Không có `WordPress Post ID`.** Đăng xong muốn sửa lại bài thì không có đường quay về đúng post đó → mọi lần cập nhật đều có nguy cơ đẻ ra bài trùng.
4. **Không có nhật ký lỗi.** Đăng hỏng thì không biết hỏng vì sao nếu không mở console.
5. **Thiếu trường WordPress hay dùng:** `excerpt`, `tags`, `canonical`, và FAQ schema (dù `Schema Type` đã có sẵn giá trị `FAQPage`).

Cộng thêm ba điểm nhỏ nên chỉnh: `Người viết`, `Schema Type`, `Danh mục WordPress` đang là **Văn bản tự do** trong khi giá trị đã ổn định — để tự do thì sớm muộn cũng sai chính tả và automation tra không ra.

## 4. Kết quả bàn giao

| File | Nội dung |
|---|---|
| [`PROMPT-TAO-SCHEMA.md`](PROMPT-TAO-SCHEMA.md) | Prompt viết lại — dán vào là AI dựng được schema đầy đủ |
| [`schema.json`](schema.json) | Đặc tả 60 cột dạng máy đọc, đúng định dạng Lark Open API, có nhãn `giu` / `moi` / `nang_kieu` |
| [`README.md`](README.md) | Giới thiệu kho cho người mở lần đầu |

Prompt mới giữ trọn 36 cột cũ và 110 dòng dữ liệu, **thêm 21 cột** chia vào ba mảng còn thiếu: **nội dung** (7 cột), **xuất bản** (7 cột), **SEO/ảnh bổ sung** (7 cột) — biến bảng kế hoạch thành bàn làm việc trọn vòng đời: viết trong bảng → duyệt trong bảng → tick một ô là bài lên web → số liệu chạy ngược về.

**Điểm khác biệt lớn nhất so với prompt cũ:** prompt cũ mô tả *bài viết sẽ trông thế nào*; prompt mới mô tả *bài viết sống ở đâu và đi ra web bằng đường nào*.
