# P1-W04-D2 — Backend: Postgres Indexes Deep Dive & `EXPLAIN (ANALYZE, BUFFERS)`

## 1. Header
- **Mã buổi:** `P1-W04-D2`
- **Ngày:** `29/12/2026`
- **Thứ:** Thứ 3
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 04)
- **Chủ đề:** Backend chuyên sâu — Postgres Indexes Deep Dive: **Composite Index** (*leftmost prefix & Equality-before-Range*), **Partial Index**, **Covering Index (`INCLUDE` → Index-Only Scan)**, và đọc hiểu `EXPLAIN (ANALYZE, BUFFERS)`
- **Nối mạch học:** Ôn lại *Min Stack* từ `P1-W04-D1` (`28/12/2026`) & *B-Tree / WAL* (-7d: `22/12/2026`) → Chuẩn bị Feynman *Composite/Covering Indexes & EXPLAIN* ở `P1-W04-D3` (`30/12/2026`) và bài kiểm tra **Checkpoint Tháng 1** (`02–03/01/2027`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cách thiết kế *Min Stack* đạt O(1) cho cả 4 thao tác và xử lý duplicate minimum.
2. **Thiết kế đúng và chạy đo được bằng `EXPLAIN (ANALYZE, BUFFERS)` trên bảng `orders_1m` (1.000.000 dòng):**
   - Chứng minh thứ tự cột `(equality, range)` thắng `(range, equality)` trong Composite Index;
   - Giảm kích thước index ≥ 70% bằng **Partial Index** (`WHERE status = 'pending'`);
   - Đạt được **Index-Only Scan** với `Heap Fetches: 0` nhờ **Covering Index (`INCLUDE`)** + `VACUUM`.
3. **Đọc hiểu và giải thích được** 4 chỉ số cốt lõi trong `EXPLAIN (ANALYZE, BUFFERS)`: `actual rows vs estimated rows`, `Rows Removed by Filter`, `Buffers: shared hit / read`, và `Heap Fetches`.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + xem *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở tài liệu *Use The Index, Luke!* (mục *Concatenated Indexes*, *Index-Only Scans*, *Partial Indexes*) hoặc PostgreSQL Docs Ch.11 (Indexes).
- [ ] Đảm bảo container `pg-course` đang chạy và bảng `orders_1m` (từ `P1-W03-D2`) vẫn còn sẵn (`SELECT count(*) FROM orders_1m;`).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: Min Stack design and advanced PostgreSQL indexing. First, drill me on six technical phrases. Then I'll explain how Min Stack achieves O of 1 getMin and handles edge cases for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"In a composite index, column order matters: put equality predicates before range conditions."` *(chú ý `com-POS-ite`, `PRED-i-cates`)*
  2. `"A partial index only indexes a small subset of rows, shrinking index size and write overhead."` *(chú ý `PAR-tial`, `SUB-set`)*
  3. `"A covering index with INCLUDE enables an index-only scan, avoiding random heap table lookups."` *(chú ý `COV-er-ing`, `a-VOID-ing`)*
  4. `"High heap fetches during an index-only scan usually mean the visibility map needs VACUUM."` *(chú ý `vis-i-BIL-i-ty`)*
  5. `"Always run EXPLAIN ANALYZE with BUFFERS to see real page reads, not just wall-clock time."`
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W04-D1`):**
  - **Nhiệm vụ:** Giải thích **Min Stack** đạt O(1) mọi thao tác trong 3 phút (ví dụ đời thường: chồng khay cơm mỗi khay đều dán nhãn "khay nhẹ nhất từ đáy lên tới đây" → vì sao 1 biến `min` thất bại khi `pop()` → cách dùng `<=` cho duplicate minimums).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `constant time`, `auxiliary stack`, `running minimum`, `duplicate values`, `stack depth`, `space trade-off`
  - **Câu gợi ý mở ý:**
    - *"A single `min` variable breaks as soon as we pop the current minimum because we'd have to scan the stack in O(n) to find the next one."*
    - *"Instead, we store the running minimum at each stack level, so popping automatically restores the previous minimum in O(1)."*
    - *"When optimizing space with a second stack, we push when `val <= min` to prevent popping a shared minimum too early."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"Can you solve Min Stack with O(1) extra space? What is the overflow risk if you store encoded differences?"*
    2. *"In Evaluate RPN, why did you choose `Math.trunc` over `Math.floor`?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W03-D2` — `22/12/2026`):** Nhẩm lại không nhìn note: độ sâu B-Tree trên `orders_1m`, khác biệt B-Tree vs LSM-Tree, và vì sao `WHERE status = 'paid'` bị Postgres từ chối dùng index.
- **Ôn buổi 3 ngày trước (`P1-W03-D6` — `26/12/2026`):** Đọc to 1 câu Behavioral đã được sửa từ Mock #3.

---

### 35–80': Nội dung chính — Postgres Indexes Deep Dive Lab (45 phút)

#### Phần A: Giải thích Feynman 3 loại Index nâng cao (10 phút)
1. **Composite Index (Quy tắc Leftmost Prefix & Equality-Before-Range):**
   - *Ví dụ đời thường:* Cuốn danh bạ điện thoại xếp theo `(Họ, Tên)`. Bạn tìm cực nhanh theo `Họ = 'Nguyễn'` hoặc `(Họ = 'Nguyễn' AND Tên = 'An')`, nhưng **không thể** dùng danh bạ đó để tìm nhanh `Tên = 'An'` (thiếu cột bên trái!).
   - Tương tự, với truy vấn `WHERE customer_id = 42000 AND created_at >= now() - interval '30 days'`: đặt cột **so sánh bằng (`=`)** `customer_id` đứng trước cột **khoảng (`>=`, `<`)** `created_at` → `(customer_id, created_at)` thu hẹp ngay về đúng 1 nhánh nhỏ liên tục của cây!
2. **Partial Index (`WHERE ...`):**
   - *Ví dụ đời thường:* Thay vì đánh mục lục cho cả 1 triệu đơn hàng (80% đã `paid` xong xuôi chẳng ai quét lại), ta chỉ đánh mục lục riêng cho ~5–20% đơn hàng đang `status = 'pending'` (cần worker quét liên tục). Index nhỏ hơn nhiều lần → nằm gọn trong RAM (`shared_buffers`), `INSERT/UPDATE` đơn `paid` không phải đụng vào index!
3. **Covering Index (`INCLUDE`) & Index-Only Scan:**
   - *Ví dụ đời thường:* Nếu ở ngay trang mục lục sách đã in luôn số trang **kèm cả giá tiền** (`INCLUDE (amount_cents)`), bạn chỉ cần nhìn mục lục là trả lời được ngay mà **không cần lật vào trang nội dung (Heap table)**! Lưu ý đặc sản Postgres: vì thông tin MVCC (dòng có đang hiển thị với transaction hiện tại không) nằm ở Heap, Postgres cần **Visibility Map** sạch (được cập nhật bởi `VACUUM`) mới đạt `Heap Fetches: 0`!

#### Phần B: Lab thực hành trên Docker Postgres 16 — `orders_1m` (35 phút)

```bash
docker exec -it pg-course psql -U dev -d labdb
```

Chạy từng thí nghiệm và **ghi lại số liệu `Execution Time`, `Buffers`, `Heap Fetches`, và `index_size`**:
```sql
\timing on

-- Dọn index cũ từ tuần 3 (giữ lại primary key)
DROP INDEX IF EXISTS idx_orders_customer_id;
DROP INDEX IF EXISTS idx_orders_status;

-- ============================================================
-- THÍ NGHIỆM 1: Composite Index — So sánh (range, equality) vs (equality, range)
-- Truy vấn cần tối ưu: tìm đơn của customer_id = 42000 trong 90 ngày gần nhất
-- ============================================================
CREATE INDEX idx_bad_order ON orders_1m (created_at, customer_id);
CREATE INDEX idx_good_order ON orders_1m (customer_id, created_at);
ANALYZE orders_1m;

-- Xem Postgres chọn index nào và đo Buffers!
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, amount_cents
FROM orders_1m
WHERE customer_id = 42000
  AND created_at >= now() - interval '90 days';

-- Bắt ép thử idx_bad_order bằng cách tạm xoá idx_good_order để thấy sự khác biệt Buffers!
DROP INDEX idx_good_order;
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, amount_cents
FROM orders_1m
WHERE customer_id = 42000
  AND created_at >= now() - interval '90 days';
-- Ghi lại: idx_bad_order phải quét bao nhiêu buffers & mất bao nhiêu ms so với idx_good_order?
DROP INDEX idx_bad_order;

-- ============================================================
-- THÍ NGHIỆM 2: Partial Index — Chỉ đánh index cho đơn 'pending' (~20% bảng)
-- ============================================================
CREATE INDEX idx_full_status_created ON orders_1m (status, created_at);
CREATE INDEX idx_partial_pending_created ON orders_1m (created_at)
  WHERE status = 'pending';
ANALYZE orders_1m;

-- So sánh dung lượng 2 index!
SELECT
  pg_size_pretty(pg_relation_size('idx_full_status_created')) AS full_index_size,
  pg_size_pretty(pg_relation_size('idx_partial_pending_created')) AS partial_index_size;

-- Kiểm tra query lọc đơn pending mới nhất có ăn Partial Index không
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, customer_id, created_at
FROM orders_1m
WHERE status = 'pending'
ORDER BY created_at DESC
LIMIT 20;

-- ============================================================
-- THÍ NGHIỆM 3: Covering Index (INCLUDE) -> Index-Only Scan & Visibility Map!
-- ============================================================
CREATE INDEX idx_covering_cust ON orders_1m (customer_id, created_at)
  INCLUDE (amount_cents);

-- Chạy TRƯỚC khi VACUUM (quan sát Heap Fetches > 0!)
EXPLAIN (ANALYZE, BUFFERS)
SELECT sum(amount_cents)
FROM orders_1m
WHERE customer_id = 42000
  AND created_at >= now() - interval '180 days';

-- Chạy VACUUM để cập nhật Visibility Map rồi chạy lại đúng câu query trên!
VACUUM orders_1m;

EXPLAIN (ANALYZE, BUFFERS)
SELECT sum(amount_cents)
FROM orders_1m
WHERE customer_id = 42000
  AND created_at >= now() - interval '180 days';
-- Quan sát: Index Only Scan + Heap Fetches: 0 + shared hit cực nhỏ!
```

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt quy tắc *Equality before Range*, lợi ích dung lượng/ghi của *Partial Index*, và lý do `Index-Only Scan` trong Postgres cần `VACUUM` / *Visibility Map* để đạt `Heap Fetches: 0`.
2. **Cập nhật [tracker/progress.md](../../tracker/progress.md)** cho buổi `P1-W04-D2`.

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Lưu output thực tế của cả 3 thí nghiệm `EXPLAIN (ANALYZE, BUFFERS)` (chênh lệch Buffers của `bad_order` vs `good_order`, chênh lệch dung lượng `full` vs `partial`, và `Heap Fetches` trước/sau `VACUUM`).
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Với truy vấn `WHERE tenant_id = $1 AND status = $2 AND created_at > $3`, thứ tự cột tốt nhất cho Composite Index là gì? Có dùng được index đó cho truy vấn chỉ lọc `WHERE created_at > $3` không?
2. Trong Thí nghiệm 3, tại sao khi vừa `CREATE INDEX ... INCLUDE (...)` xong mà chưa chạy `VACUUM`, Postgres vẫn có thể hiện `Heap Fetches > 0` dù tất cả cột đã nằm trong index?
3. Kể tên 1 bảng trong dự án `RunbookOps AI` mà bạn có thể áp dụng **Partial Index** (VD: `WHERE status = 'open'` trên bảng `incidents` hoặc job queue `WHERE state = 'pending'`)!

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Min Stack 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Chạy nhanh **Thí nghiệm 1 (Composite order)** và **Thí nghiệm 3 (Covering `INCLUDE` + `VACUUM`)** trên `orders_1m` (để Thí nghiệm 2 xem nhanh cú pháp).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
