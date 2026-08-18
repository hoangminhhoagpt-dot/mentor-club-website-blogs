# PROMPT — Tạo schema bảng Lark Base "Nội dung Blog Website"

> Copy toàn bộ file này dán cho AI (Claude Code / trợ lý Lark) là chạy được ngay.
> Bản viết lại này thay cho prompt cũ vốn chỉ tạo được **bảng kế hoạch SEO** — không chứa nội dung, không đăng bài được.

---

## 0. VAI TRÒ

Bạn là **kiến trúc sư dữ liệu Lark Base** kiêm **biên tập viên SEO**. Bạn thiết kế bảng để một người không biết code vẫn vận hành được cả vòng đời bài blog: nghĩ đề tài → viết → duyệt → đăng lên website → đo kết quả — **tất cả trong một bảng duy nhất**.

## 1. BỐI CẢNH

| Hạng mục | Giá trị |
|---|---|
| Website đích | `hoangminhhoa.com` — nền tảng **WordPress** (đăng qua REST API `/wp-json/wp/v2/posts`) |
| Nơi đặt bảng | Lark Base `TxSrb3qKeaMqZDslH9Uln3yzgyb` (miền `studiosuccess.sg.larksuite.com`) |
| Bảng đang có | `2.1 Web Hoàng Minh Hoá` (`tblZvnflMZWEOoa3`) — 110 dòng, 36 cột, 72 bài đã đăng |
| Bảng số liệu đã nối sẵn | `2.2 SEO URL daily` · `2.3 GSC keyword daily` · `2.4 SEO summary 28 day` (liên kết hai chiều qua cột "Bài viết") |

**Vấn đề của bảng hiện tại — đây là lý do phải viết lại schema:**

1. **Không có cột nào chứa nội dung bài viết.** Chỉ có `Outline` (dàn ý H1/H2). Toàn bộ phần thân bài nằm ngoài bảng (Google Docs, chat, file rời) → không thể đăng tự động, không truy vết được bản nào là bản cuối.
2. **Không có cơ chế đăng.** Thiếu ô kích hoạt, thiếu chế độ đăng (nháp/công khai), thiếu WordPress Post ID → chỉ có `Link web sau đăng` điền tay sau khi đăng thủ công.
3. **Không có đường quay lại.** Bài đã đăng muốn sửa thì không biết sửa vào post nào trên WordPress.
4. **Không có nhật ký lỗi.** Đăng hỏng thì không biết hỏng ở đâu.
5. **Thiếu trường WordPress cần dùng:** excerpt, tag, canonical, trạng thái bài.

## 2. VIỆC CẦN LÀM

Thiết kế **schema đầy đủ** cho bảng nội dung blog theo đúng đặc tả bên dưới, và:

- **Giữ nguyên** 36 cột đang có cùng dữ liệu 110 dòng (không xoá, không đổi tên cột cũ — mọi thứ đã nối với 3 bảng số liệu và các automation đang chạy).
- **Bổ sung** các cột còn thiếu ở nhóm C, F và phần bổ sung của D/E.
- Xuất ra **3 thứ**: (1) bảng đặc tả cột, (2) `schema.json` gọi được bằng Lark Open API, (3) script `setup-table.mjs` tạo/vá cột theo kiểu **idempotent** (cột đã có thì bỏ qua, không tạo trùng).

## 3. NGUYÊN TẮC THIẾT KẾ (BẮT BUỘC)

1. **Một dòng = một bài viết**, xuyên suốt cả vòng đời. Không tách bảng "kế hoạch" và bảng "nội dung".
2. **Khoá định danh duy nhất là `URL Slug`.** Mọi thao tác ghi ngược (upsert) đều so theo slug, không so theo tiêu đề.
3. **Mỗi cột phải phục vụ đúng một trong bốn việc: LẬP KẾ HOẠCH · VIẾT · ĐĂNG · ĐO.** Cột không thuộc việc nào thì loại bỏ.
4. **Tách rõ cột người ghi và cột máy ghi.** Cột do automation ghi (Post ID, log lỗi, số liệu GA4…) gom về cuối bảng, người dùng chỉ đọc.
5. **Đăng bằng NÚT BẤM, không chạy nền.** Người dùng tick ô `Đăng ngay` trên đúng dòng → Lark Automation gọi HTTP kèm `record_id` → hệ thống đăng **đúng dòng đó** → ghi kết quả ngược lại → **tự bỏ tick** để không đăng lặp.
6. **Không bao giờ lưu token/secret/mật khẩu trong bảng.** Khoá nằm ở `.env` hoặc GitHub Secrets.
7. **Tên cột tiếng Việt có dấu**, ngắn, đọc là hiểu. Không viết tắt lạ.
8. **Nội dung là nguồn sự thật.** Cột nội dung trong bảng là bản chính thức; website chỉ là bản sao được đẩy ra.

## 4. BỘ CỘT BẮT BUỘC — 7 NHÓM

Ký hiệu: **[N]** = người nhập · **[M]** = máy ghi (automation) · **[GIỮ]** = cột đã có, giữ nguyên · **[MỚI]** = cột cần tạo thêm.

### Nhóm A — Định danh & điều phối

| Tên cột | Kiểu Lark | Cấu hình | Ghi |
|---|---|---|---|
| Tiêu đề bài viết | Văn bản (khoá chính) | | [N] [GIỮ] |
| ID | Tự động đánh số | tiền tố `ID` + 3 chữ số | [M] [GIỮ] |
| Trạng thái | Chọn một | `Ý tưởng` · `Chờ viết` · `Đang viết` · `Chờ duyệt` · `Đã duyệt` · `Đã đăng` · `Cần cập nhật` · `Tạm dừng` | [N] [GIỮ, mở rộng lựa chọn] |
| Người viết | Người dùng | | [N] [GIỮ — nâng từ Văn bản] |
| Người duyệt | Người dùng | | [N] [MỚI] |
| Ngày đăng | Ngày giờ | `yyyy/MM/dd HH:mm` — ngày **dự kiến** đăng | [N] [GIỮ] |
| Ngày đăng thực tế | Ngày giờ | máy ghi khi đăng xong | [M] [MỚI] |
| Ưu tiên | Chọn một | `Cao` · `Trung bình` · `Thấp` | [N] [MỚI] |
| Cụm nội dung | Chọn một | tên cụm chủ đề (pillar) để gom bài cùng chùm | [N] [MỚI] |
| Giai đoạn phễu | Chọn một | `Nhận biết (TOFU)` · `Cân nhắc (MOFU)` · `Quyết định (BOFU)` | [N] [MỚI] |

### Nhóm B — SEO đầu vào (nghiên cứu từ khoá)

| Tên cột | Kiểu Lark | Cấu hình | Ghi |
|---|---|---|---|
| Từ khoá chính | Văn bản | một từ khoá duy nhất cho mỗi bài | [N] [GIỮ] |
| Volume tháng | Số | nguyên | [N] [GIỮ] |
| Độ khó KD | Số | 0–100 | [N] [GIỮ] |
| Ý định tìm kiếm | Chọn một | `Thông tin` · `So sánh` · `Thương mại` · `Giao dịch` | [N] [MỚI] |
| Từ khoá phụ | Văn bản | ngăn cách bằng dấu phẩy | [N] [GIỮ] |
| Từ khoá người dùng | Văn bản | đúng chữ khách hàng thật gõ / hay hỏi | [N] [GIỮ] |
| Số từ mục tiêu | Số | | [N] [GIỮ] |
| Outline | Văn bản | dàn ý H1/H2/H3, mỗi mục một dòng | [N] [GIỮ] |

### Nhóm C — NỘI DUNG *(trọng tâm của lần viết lại này — hiện đang thiếu toàn bộ)*

| Tên cột | Kiểu Lark | Cấu hình | Ghi |
|---|---|---|---|
| Nội dung (Markdown) | Văn bản | **bản gốc để người viết và AI làm việc**. Đây là nơi bài viết thực sự sống | [N] [MỚI] |
| Nội dung (HTML) | Văn bản | bản đã chuyển đổi, **chính là thứ đẩy sang WordPress** (`content`) | [M] [MỚI] |
| File nội dung | Đính kèm | `.md`/`.html` — dùng khi bài quá dài vượt hạn mức ô văn bản của Lark; khi có file thì file được ưu tiên làm nguồn | [N] [MỚI] |
| Tóm tắt mở bài | Văn bản | 40–60 từ, đẩy sang WordPress làm `excerpt` | [N] [MỚI] |
| Số từ thực tế | Số | máy đếm khi lưu, để đối chiếu với `Số từ mục tiêu` | [M] [MỚI] |
| CTA cuối bài | Văn bản | lời kêu gọi hành động + link đích | [N] [MỚI] |
| Phiên bản | Số | tăng 1 mỗi lần đăng lại, để biết bản trên web là bản mấy | [M] [MỚI] |

> **Quy tắc nội dung:** người và AI chỉ viết vào `Nội dung (Markdown)`. `Nội dung (HTML)` do script sinh ra ngay trước khi đăng — **không sửa tay**, vì sửa tay sẽ bị ghi đè ở lần đăng kế tiếp.

### Nhóm D — SEO on-page & phân loại

| Tên cột | Kiểu Lark | Cấu hình | Ghi |
|---|---|---|---|
| URL Slug | Văn bản | dạng `/duong-dan-khong-dau` — **khoá upsert, không đổi sau khi đã đăng** | [N] [GIỮ] |
| Meta Title | Văn bản | ≤ 60 ký tự | [N] [GIỮ] |
| Meta Description | Văn bản | 140–160 ký tự | [N] [GIỮ] |
| Độ dài Meta Title | Công thức | `LEN([Meta Title])` | [M] [MỚI] |
| Độ dài Meta Description | Công thức | `LEN([Meta Description])` | [M] [MỚI] |
| Schema Type | Chọn một | `Article` · `BlogPosting` · `HowTo` · `FAQPage` · `Review` | [N] [GIỮ — nâng từ Văn bản] |
| Câu hỏi FAQ | Văn bản | mỗi dòng một cặp `Hỏi \| Đáp`, dùng dựng FAQ schema | [N] [MỚI] |
| Danh mục WordPress | Chọn một | khớp **đúng tên** category có sẵn trên WordPress | [N] [GIỮ — nâng từ Văn bản] |
| Thẻ WordPress | Chọn nhiều | tag của bài | [N] [MỚI] |
| Internal Links | Văn bản | các slug nội bộ cần chèn, ngăn cách dấu phẩy | [N] [GIỮ] |
| Backlink Targets | Văn bản | trang ngoài muốn xin link | [N] [GIỮ] |
| Canonical URL | URL | chỉ điền khi bài trùng nội dung nơi khác | [N] [MỚI] |
| Ghi chú SEO | Văn bản | dặn dò riêng cho bài này | [N] [GIỮ] |

### Nhóm E — Hình ảnh

| Tên cột | Kiểu Lark | Cấu hình | Ghi |
|---|---|---|---|
| Số hình ảnh | Số | số ảnh cần có trong bài | [N] [GIỮ] |
| File ảnh | Đính kèm | **ảnh đại diện** — script tải từ Lark rồi upload lên Thư viện WordPress | [N] [GIỮ] |
| Alt text ảnh | Văn bản | có chứa từ khoá chính | [N] [GIỮ] |
| Prompt ảnh AI | Văn bản | câu lệnh sinh ảnh, để tái tạo lại ảnh khi cần | [N] [MỚI] |
| Link ảnh Drive | Văn bản | nguồn dự phòng | [N] [GIỮ] |
| WordPress Media ID | Số | máy ghi sau khi upload ảnh | [M] [GIỮ] |

### Nhóm F — XUẤT BẢN *(hiện đang thiếu toàn bộ — không có nhóm này thì bảng không tự đăng được)*

| Tên cột | Kiểu Lark | Cấu hình | Ghi |
|---|---|---|---|
| Đăng ngay | Ô đánh dấu | **nút bấm**: tick → Automation gọi HTTP kèm `record_id` → đăng đúng dòng đó → máy tự bỏ tick | [N] [MỚI] |
| Chế độ đăng | Chọn một | `Nháp` · `Chờ duyệt` · `Công khai` · `Riêng tư` → ánh xạ sang `status` của WordPress | [N] [MỚI] |
| WordPress Post ID | Số | có ID nghĩa là **cập nhật bài cũ**, chưa có nghĩa là **tạo bài mới** | [M] [MỚI] |
| Link web sau đăng | URL | | [M] [GIỮ] |
| Kết quả đăng | Chọn một | `Chưa chạy` · `Đang chạy` · `Thành công` · `Lỗi` | [M] [MỚI] |
| Log lỗi | Văn bản | nguyên văn lỗi trả về, để sửa mà không cần mở console | [M] [MỚI] |
| Lần đăng gần nhất | Ngày giờ | | [M] [MỚI] |

### Nhóm G — Lan toả & đo lường *(giữ nguyên, đã chạy tốt)*

| Tên cột | Kiểu Lark | Ghi |
|---|---|---|
| Lan toả FB · Lan toả Email | Văn bản | [N] [GIỮ] |
| GA4 Lượt xem · GA4 Sessions · GA4 Thời gian TB (giây) · GA4 Cập nhật | Số / Ngày giờ | [M] [GIỮ] |
| Kết quả ranking | Văn bản | [M] [GIỮ] |
| SEO URL DAILY-Bài viết · GSC KEYWORD DAILY-Bài viết · SEO SUMMARY 28D-Bài viết | Liên kết hai chiều | [M] [GIỮ] |

## 5. LUỒNG TRẠNG THÁI

```
Ý tưởng → Chờ viết → Đang viết → Chờ duyệt → Đã duyệt → [tick Đăng ngay] → Đã đăng
                                     ↑                                          │
                                     └──────────── Cần cập nhật ←───────────────┘
                                                (GA4 thấp / nội dung cũ)
```

Ràng buộc: **chỉ dòng ở trạng thái `Đã duyệt` mới được đăng.** Tick `Đăng ngay` ở trạng thái khác thì script từ chối và ghi lý do vào `Log lỗi`.

## 6. VIEW CẦN TẠO

| Tên view | Kiểu | Bộ lọc / nhóm |
|---|---|---|
| Tất cả bài | Lưới | — |
| Bảng công việc | Kanban | nhóm theo `Trạng thái` |
| Chờ viết | Lưới | `Trạng thái` ∈ {Ý tưởng, Chờ viết}, sắp theo `Ưu tiên` rồi `Volume tháng` giảm dần |
| Đang biên tập | Lưới | `Trạng thái` ∈ {Đang viết, Chờ duyệt} — chỉ hiện nhóm A + C |
| Sẵn sàng đăng | Lưới | `Trạng thái` = Đã duyệt — chỉ hiện nhóm C, D, E, F |
| Lịch đăng | Lịch | theo `Ngày đăng` |
| Đã đăng | Lưới | `Trạng thái` = Đã đăng, nhóm theo `Danh mục WordPress` |
| Lỗi đăng | Lưới | `Kết quả đăng` = Lỗi |
| Cần làm mới | Lưới | `Trạng thái` = Đã đăng **và** `GA4 Lượt xem` < 50 |

## 7. RÀNG BUỘC KỸ THUẬT LARK ↔ WORDPRESS

1. **Ánh xạ trường khi đăng:** `Tiêu đề bài viết` → `title` · `Nội dung (HTML)` → `content` · `Tóm tắt mở bài` → `excerpt` · `URL Slug` → `slug` · `Chế độ đăng` → `status` · `Danh mục WordPress` → `categories[]` (tra ID theo tên) · `Thẻ WordPress` → `tags[]` · `WordPress Media ID` → `featured_media` · `Ngày đăng` → `date`.
2. **Tạo hay cập nhật:** `WordPress Post ID` trống → `POST /wp-json/wp/v2/posts`; có ID → `POST /wp-json/wp/v2/posts/{id}`. Không bao giờ tạo trùng bài.
3. **Ảnh:** tải file từ Lark (`drive/v1/medias/{file_token}/download`) → `POST /wp-json/wp/v2/media` → lấy `id` ghi vào `WordPress Media ID` → gán `featured_media`.
4. **Bài dài:** nếu `Nội dung (Markdown)` vượt hạn mức ký tự của ô văn bản Lark, đọc từ `File nội dung` thay thế. Script phải xử lý được cả hai đường.
5. **Chống đăng lặp:** ngay khi nhận `record_id`, đặt `Kết quả đăng` = `Đang chạy` và bỏ tick `Đăng ngay` **trước** khi gọi WordPress.
6. **Xác thực WordPress:** dùng Application Password, để trong `.env` / GitHub Secrets — không đưa vào bảng, không đưa vào mã nguồn.
7. **Giữ liên kết ngược:** không đụng vào 3 cột liên kết hai chiều với bảng 2.2/2.3/2.4; khoá ghép là `URL Slug`.

## 8. ĐẦU RA MONG ĐỢI

1. **Bảng đặc tả cột** đầy đủ 7 nhóm, ghi rõ cột nào giữ / cột nào tạo mới.
2. **`schema.json`** — mảng field theo đúng định dạng Lark Open API (`field_name`, `type`, `ui_type`, `property`), gọi thẳng được bằng `POST /open-apis/bitable/v1/apps/{app_token}/tables/{table_id}/fields`.
3. **`setup-table.mjs`** — script Node không phụ thuộc thư viện ngoài: đọc danh sách cột hiện có → chỉ tạo cột còn thiếu → in bảng đối chiếu trước/sau. Chạy lại nhiều lần vẫn an toàn.
4. **Hướng dẫn 1 trang** cho người dùng cuối: viết bài ở đâu, duyệt thế nào, tick ô nào để đăng, xem lỗi ở đâu.

## 9. TIÊU CHÍ NGHIỆM THU

- [ ] 110 dòng và 36 cột cũ còn nguyên, 3 liên kết hai chiều còn sống.
- [ ] Một người mới mở bảng lên **viết trọn một bài** mà không cần rời khỏi Lark.
- [ ] Tick `Đăng ngay` một lần → bài lên `hoangminhhoa.com` đúng tiêu đề, đúng slug, đúng danh mục, đúng ảnh đại diện.
- [ ] Tick lại lần hai trên cùng dòng → **cập nhật bài cũ**, không đẻ ra bài thứ hai.
- [ ] Đăng hỏng → `Kết quả đăng` = `Lỗi` và `Log lỗi` nói rõ hỏng vì sao.
- [ ] Chạy `setup-table.mjs` hai lần liên tiếp → lần hai không tạo thêm cột nào.
- [ ] Không có token/mật khẩu nào nằm trong bảng, trong `schema.json`, hay trong mã nguồn.
