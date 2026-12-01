# P1-W03-D2 — Backend: DDIA Ch.3 (LSM-Tree vs B-Tree) & Postgres B-Tree Lab (1M Rows)

## 1. Header
- **Mã buổi:** `P1-W03-D2`
- **Ngày:** `22/12/2026`
- **Thứ:** Thứ 3
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 03)
- **Chủ đề:** Backend chuyên sâu — DDIA Ch.3 (*Storage & Retrieval*: LSM-Trees, SSTables, Compaction vs B-Trees, Pages, WAL) + Lab Postgres B-Tree Index trên bảng 1.000.000 dòng
- **Nối mạch học:** Ôn lại *Sliding Window* từ `P1-W03-D1` (`21/12/2026`) & *DDIA Ch.2 / JSONB* (-7d: `15/12/2026`) → Chuẩn bị Feynman *B-Tree vs LSM-Tree & WAL* ở `P1-W03-D3` (`23/12/2026`) và chuyên sâu Composite/Covering Indexes ở `P1-W04-D2` (`29/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** mô hình Sliding Window (expand/shrink invariant) và vì sao vòng lặp lồng nhau vẫn đạt O(n).
2. **So sánh được bằng kỹ thuật Feynman** kiến trúc **LSM-Tree / SSTable** (tối ưu ghi tuần tự) vs **B-Tree** (tối ưu đọc ổn định, dùng trong Postgres) cùng vai trò của **Write-Ahead Log (WAL)**.
3. **Chạy và đo được bằng số liệu thực tế** trên bảng **1.000.000 dòng** trong Docker Postgres 16: thời gian & số page đọc (`shared hit/read`) giữa *Seq Scan* vs *B-Tree Index Scan*, cùng chi phí dung lượng đĩa và tốc độ `INSERT` khi có thêm index.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + rà *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở sách DDIA Chương 3 (*SSTables and LSM-Trees* & *B-Trees*) và tham khảo thêm mục *Anatomy of an Index* trên *Use The Index, Luke!* (`https://use-the-index-luke.com/`).
- [ ] Đảm bảo container `pg-course` đang chạy (`docker start pg-course`).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: sliding window algorithms and database storage engines. First, drill me on six technical phrases. Then I'll explain the sliding window invariant and why it runs in linear time for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"A B-tree stores sorted keys in fixed-size pages, keeping tree depth shallow even for millions of rows."` *(chú ý `SHAL-low`, âm cuối `keys`, `pages`, `rows`)*
  2. `"Postgres writes changes to the write-ahead log first to guarantee crash recovery."` *(chú ý `re-COV-er-y`, `guar-an-TEE`)*
  3. `"LSM-trees turn random writes into sequential appends, but background compaction can hurt tail latency."` *(chú ý `se-QUEN-tial`, `com-PAC-tion`)*
  4. `"Adding an index speeds up selective reads at the cost of slower writes and extra disk space."` *(chú ý `se-LEC-tive`)*
  5. `"Without an index, Postgres falls back to a full sequential scan across every heap page."`
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W03-D1`):**
  - **Nhiệm vụ:** Giải thích **Sliding Window pattern** qua bài *Longest Substring Without Repeating Characters* trong 3 phút (ví dụ đời thường: khung cửa sổ trượt qua dãy toa tàu → mở bên phải, thu bên trái khi vi phạm điều kiện → chứng minh O(n) & edge case `"abba"`).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `sliding window`, `window invariant`, `expand`, `shrink`, `amortized linear time`, `stale index`
  - **Câu gợi ý mở ý:**
    - *"Picture looking at a row of books through an adjustable frame that can slide right."*
    - *"Whenever the new character on the right violates uniqueness, we shrink from the left until the window is valid again."*
    - *"Each index is touched at most twice, so total work is O(n) instead of O(n²)."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"When is Sliding Window NOT applicable to a subarray problem?"* *(Gợi ý: khi có số âm làm phá vỡ tính đơn điệu khi thu hẹp cửa sổ!)*
    2. *"How does using a `Map` of last-seen positions differ from using a `Set`?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W02-D2` — `15/12/2026`):** Nhẩm nhanh không nhìn note: khác biệt giữa toán tử `@>` và `->>` với Postgres GIN `jsonb_path_ops`, và *schema-on-write* vs *schema-on-read*.
- **Ôn buổi 3 ngày trước (`P1-W02-D6` — `19/12/2026`):** Nhắc lại 1 điểm yếu nhất từ Mock #2 System Design Mini để tránh lặp lại ở Mock tới.

---

### 35–80': Nội dung chính — DDIA Ch.3 + Lab Postgres 1M Rows (45 phút)

#### Phần A: Giải thích Feynman — B-Tree vs LSM-Tree & WAL (10 phút)
1. **Ví dụ đời thường:**
   - **B-Tree (PostgreSQL, MySQL InnoDB):** Giống **mục lục sách giáo khoa nhiều tầng** (Chương → Mục → Số trang 8 KB). Với branching factor ~500, cây sâu chỉ **3–4 tầng** đã quản lý được hàng trăm triệu dòng! Đọc cực kỳ nhanh và ổn định. Nhưng khi `UPDATE/INSERT` chen vào giữa trang đã đầy, phải chia trang (*page split*) và ghi đè tại chỗ (*random I/O*). Để không hỏng cây nếu mất điện giữa chừng khi đang split page → Postgres luôn ghi nhật ký tuần tự vào **Write-Ahead Log (WAL)** trước!
   - **LSM-Tree / SSTable (RocksDB, Cassandra, ScyllaDB, Prometheus TSDB blocks):** Giống **quyển sổ nháp ghi nối tiếp ở cuối trang** (*append-only*) vào RAM (*Memtable*), đầy thì xả xuống đĩa thành file đã sắp xếp bất biến (*SSTable*). Ghi cực nhanh (thuần *sequential I/O*), nén tốt; nhưng khi đọc có thể phải kiểm tra nhiều file SSTable (dùng *Bloom Filter* để giảm đọc thừa) và quá trình gộp nền (*Compaction*) có thể gây tăng đột biến p99 latency!
2. **Liên hệ thực tế Senior:** Hiểu ngay vì sao **Postgres (B-Tree)** là lựa chọn hàng đầu cho OLTP yêu cầu p99 đọc ổn định + transaction mạnh, còn **Cassandra/RocksDB/ClickHouse/TSDB (LSM-style)** lại thắng ở tải ghi cực lớn (metrics, logs, telemetry).

#### Phần B: Đọc trọng tâm DDIA Ch.3 (10 phút)
- Đọc mục **"Comparing B-Trees and LSM-Trees"** và **"Making B-trees reliable (WAL)"** trong DDIA Chương 3.

#### Phần C: Lab thực hành trên Postgres 16 Docker — Bảng 1.000.000 dòng (25 phút)

```bash
docker exec -it pg-course psql -U dev -d labdb
```

Chạy từng bước và **ghi chép lại số đo thực tế** (`Execution Time`, `Buffers: shared hit/read`, kích thước bảng vs index):
```sql
DROP TABLE IF EXISTS orders_1m;

CREATE TABLE orders_1m (
  id BIGSERIAL PRIMARY KEY,
  customer_id INT NOT NULL,
  status TEXT NOT NULL,
  amount_cents INT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL
);

-- Bật đo thời gian trong psql
\timing on

-- Chèn 1.000.000 dòng (mất khoảng 2–5 giây)
INSERT INTO orders_1m (customer_id, status, amount_cents, created_at)
SELECT
  1 + floor(random() * 200000)::int,
  (ARRAY['pending', 'paid', 'paid', 'paid', 'refunded'])[1 + floor(random() * 5)::int],
  (500 + random() * 50000)::int,
  now() - (random() * interval '365 days')
FROM generate_series(1, 1000000);

ANALYZE orders_1m;

-- 1. Truy vấn CHƯA có index trên customer_id (quan sát Seq Scan + Buffers + Execution Time)
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, amount_cents, created_at
FROM orders_1m
WHERE customer_id = 42000;

-- 2. Tạo B-Tree index trên customer_id
CREATE INDEX idx_orders_customer_id ON orders_1m (customer_id);

-- 3. Chạy lại đúng câu truy vấn trên (quan sát Index Scan / Bitmap Heap Scan + Buffers giảm bao nhiêu lần!)
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, amount_cents, created_at
FROM orders_1m
WHERE customer_id = 42000;

-- 4. Kiểm tra độ sâu B-Tree thực tế (thường chỉ 3 tầng cho 1 triệu dòng!) & kích thước index
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT level AS tree_depth, root FROM bt_metap('idx_orders_customer_id');

SELECT
  pg_size_pretty(pg_relation_size('orders_1m')) AS table_size,
  pg_size_pretty(pg_relation_size('idx_orders_customer_id')) AS index_size;

-- 5. Thử độ chọn lọc thấp (low selectivity: status = 'paid' chiếm ~60% bảng!)
CREATE INDEX idx_orders_status ON orders_1m (status);
ANALYZE orders_1m;

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders_1m WHERE status = 'paid';
-- Quan sát: Postgres TỪ CHỐI dùng idx_orders_status và chọn Seq Scan! Tại sao?
```

> **Bài học Senior từ bước 5:** Đánh index lên cột có độ chọn lọc thấp (`status = 'paid'` chiếm 60% số dòng) là vô nghĩa — thậm chí lãng phí RAM/disk và làm chậm `INSERT/UPDATE` vì đọc 60% dòng bằng random I/O qua index chậm hơn nhiều so với đọc tuần tự cả bảng (*Seq Scan*)! (Tuần sau ta sẽ dùng **Partial Index** `WHERE status = 'pending'` để giải bài toán này!)

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt trade-off B-Tree vs LSM-Tree, vai trò của WAL khi crash, và con số thực đo (Execution Time + `tree_depth` + lý do bước 5 bỏ qua index `status`).
2. **Cập nhật [tracker/progress.md](../../tracker/progress.md)** cho buổi `P1-W03-D2`.

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Lưu lại output thực tế từ lab 1M rows: `Execution Time` & `Buffers` trước/sau B-Tree index, `tree_depth` từ `bt_metap`, và output bước 5 (low selectivity).
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Với bảng 1.000.000 dòng, cây B-Tree trong Postgres của bạn chỉ có độ sâu bao nhiêu tầng (`tree_depth`), và vì sao nó thấp đến vậy?
2. Tại sao Postgres phải ghi thay đổi xuống WAL trước khi sửa các trang B-Tree trên đĩa?
3. Vì sao truy vấn `WHERE status = 'paid'` (60% bảng) lại được Postgres Planner chọn **Seq Scan** ngay cả khi đã có B-Tree index trên `status`?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Sliding Window 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Chạy nhanh bước 1–4 của lab `orders_1m` (có thể giảm xuống 300k dòng nếu máy chậm) để đo trực tiếp `Seq Scan` vs `Index Scan` và `bt_metap`.
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
