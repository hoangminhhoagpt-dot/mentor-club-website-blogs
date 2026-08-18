# Mentor Club — Bảng nội dung Blog Website

Kho này chứa **prompt và đặc tả schema** cho bảng Lark Base dùng để **viết, duyệt, đăng và đo** bài blog trên `hoangminhhoa.com` (WordPress).

## Có gì trong đây

| File | Dùng để làm gì |
|---|---|
| [`PROMPT-TAO-SCHEMA.md`](PROMPT-TAO-SCHEMA.md) | **Prompt chính** — copy dán cho AI là dựng được schema bảng. Gồm bối cảnh, 8 nguyên tắc thiết kế, 7 nhóm cột, luồng trạng thái, view, ràng buộc Lark ↔ WordPress, tiêu chí nghiệm thu. |
| [`schema.json`](schema.json) | Đặc tả cột dạng máy đọc, đúng định dạng Lark Open API. Mỗi cột có nhãn `giu` / `moi` / `nang_kieu` để script biết cột nào cần tạo thêm. |
| [`PHAN-TICH-BANG-HIEN-TAI.md`](PHAN-TICH-BANG-HIEN-TAI.md) | Bản đọc hiểu bảng đang chạy: 36 cột, 110 dòng, mức độ dùng thật của từng cột, và 5 lỗ hổng khiến bảng chưa đăng bài được. |

## Ý chính

Bảng `2.1 Web Hoàng Minh Hoá` hiện là **bảng kế hoạch SEO**: có từ khoá, dàn ý, meta, ảnh, số liệu GA4 — nhưng **không có cột nào chứa nội dung bài viết** và **không có cơ chế đăng**. Bài viết nằm ngoài bảng nên phải đăng tay.

Schema mới biến nó thành **bảng nội dung + bàn đăng bài**:

```
Ý tưởng → Chờ viết → Đang viết → Chờ duyệt → Đã duyệt → [tick Đăng ngay] → Đã đăng
                                     ↑                                          │
                                     └──────────── Cần cập nhật ←───────────────┘
```

Ba nhóm cột được thêm vào:

- **Nhóm C — Nội dung:** `Nội dung (Markdown)`, `Nội dung (HTML)`, `File nội dung`, `Tóm tắt mở bài`, `Số từ thực tế`, `CTA cuối bài`, `Phiên bản`.
- **Nhóm F — Xuất bản:** `Đăng ngay` (nút bấm), `Chế độ đăng`, `WordPress Post ID`, `Kết quả đăng`, `Log lỗi`, `Lần đăng gần nhất`.
- **Bổ sung D/E:** `Thẻ WordPress`, `Canonical URL`, `Câu hỏi FAQ`, độ dài meta, `Prompt ảnh AI`.

## Nguyên tắc bảo mật

Kho này **không chứa và không được chứa** token, app secret, hay WordPress Application Password. Mọi khoá đặt trong `.env` (đã `.gitignore`) hoặc GitHub Secrets.
