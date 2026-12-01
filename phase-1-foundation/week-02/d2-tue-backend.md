# P1-W02-D2 — Backend: DDIA Ch.2 (Data Models) & Postgres JSONB vs Normalized Lab

## 1. Header
- **Mã buổi:** `P1-W02-D2`
- **Ngày:** `15/12/2026`
- **Thứ:** Thứ 3
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 02)
- **Chủ đề:** Backend chuyên sâu — DDIA Ch.2 (*Relational vs Document vs Graph*, Schema-on-read vs Schema-on-write, Data Locality) + Lab thực hành Postgres `JSONB` vs Normalized Tables
- **Nối mạch học:** Ôn lại *Two Pointers* từ `P1-W02-D1` (`14/12/2026`) & *DDIA Ch.1* (-7d: `08/12/2026`) → Chuẩn bị cho Feynman *Relational vs JSONB* ở `P1-W02-D3` (`16/12/2026`) và thiết kế schema `RunbookOps AI` ở `P1-W02-D7` (`20/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cách Two Pointers giảm độ phức tạp từ O(n²) xuống O(n) với O(1) space và nêu rõ điều kiện áp dụng.
2. **Phân biệt chính xác** khi nào chọn Relational chuẩn hoá (normalized) vs Document/`JSONB` dựa trên quan hệ dữ liệu (*one-to-many* vs *many-to-many*), *data locality* và *schema evolution*.
3. **Chạy và đo được trên Postgres 16 Docker** chênh lệch hiệu năng & kích thước giữa truy vấn cột chuẩn hoá và truy vấn trường lồng trong `JSONB` (có và không có GIN index).

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + xem 2 lỗi lặp lại trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở sách DDIA Chương 2 (*Relational Model Versus Document Model* & *Data Locality for Queries*).
- [ ] Đảm bảo container `pg-course` đang chạy (`docker start pg-course`).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: two pointers and database data models. First, drill me on six technical phrases. Then I'll explain the two-pointers pattern and why it saves both time and memory for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"Document models offer better data locality for self-contained one-to-many hierarchies."` *(chú ý `lo-CAL-i-ty`, `HI-er-ar-chies`)*
  2. `"Relational databases shine when queries involve complex many-to-many joins."` *(chú ý âm cuối `queries`, `joins`)*
  3. `"Schema-on-write enforces validation at write time, whereas schema-on-read defers it to read time."` *(chú ý `en-FOR-ces`, `de-FERS`)*
  4. `"In PostgreSQL, JSONB stores binary JSON and supports GIN indexing for flexible metadata."`
  5. `"Overusing JSONB for core relational fields hurts query readability and storage efficiency."`
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W02-D1`):**
  - **Nhiệm vụ:** Giải thích **Two Pointers pattern** qua *Two Sum II* (ví dụ đời thường: chọn 2 món đồ trong danh sách đã xếp theo giá để khớp đúng ngân sách → bắt đầu từ món rẻ nhất và đắt nhất → loại trừ chắc chắn một phía sau mỗi bước).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `sorted array`, `converging pointers`, `search space`, `monotonic`, `constant space`, `invariant`
  - **Câu gợi ý mở ý:**
    - *"Imagine picking two items from a price-sorted menu to hit an exact budget."*
    - *"If the sum of the cheapest and most expensive items is too high, I can safely move the right pointer inward."*
    - *"Every comparison eliminates an entire row or column of candidate pairs, shrinking O(n²) down to O(n)."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"Why doesn't this approach work directly on an unsorted array?"*
    2. *"In Longest Consecutive Sequence, why is the nested while loop still O(n) overall?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W01-D2` — `08/12/2026`):** Tự nhắc lại không nhìn ghi chú: khác biệt giữa *Fault vs Failure*, vì sao p99 quan trọng hơn `AVG`, và cách bật `pg_stat_statements`.
- **Ôn buổi 3 ngày trước (`P1-W01-D6` — `12/12/2026`):** Đọc to lại 1 câu sửa hay nhất từ phiên Mock #1 Behavioral.

---

### 35–80': Nội dung chính — DDIA Ch.2 + Postgres JSONB vs Normalized Lab (45 phút)

#### Phần A: Giải thích Feynman ngắn (10 phút)
1. **Ví dụ đời thường (Data Locality vs Normalization):**
   - **Document (`JSONB` / MongoDB):** Giống việc kẹp cả hồ sơ bệnh án (thông tin bệnh nhân + toàn bộ đơn thuốc + ghi chú) vào chung **1 chiếc bìa hồ sơ**. Khi cần xem toàn bộ hồ sơ của 1 người → mở đúng 1 bìa là có tất cả (**data locality tốt**). Nhưng nếu tên một loại thuốc đổi tên trên toàn bệnh viện, bạn phải lật từng bìa để sửa (nhiều quan hệ *many-to-many* trở thành ác mộng!).
   - **Relational (Chuẩn hoá):** Giống quản lý bảng danh mục riêng (Bệnh nhân, Thuốc, Đơn thuốc nối bằng khoá ngoại). Sửa tên thuốc 1 chỗ là xong, chống dữ liệu lệch pha (*anomalies*), cực mạnh với *many-to-many* — đánh đổi bằng việc cần `JOIN` khi đọc nhiều bảng.
2. **Khái niệm cốt lõi (DDIA Ch.2):**
   - **Schema-on-write (Relational):** Bắt buộc đúng cấu trúc ngay lúc `INSERT/UPDATE` (giống static typing trong TypeScript).
   - **Schema-on-read (Document/JSONB):** Ghi tự do, code ứng dụng tự parse lúc đọc (giống runtime typing/Zod).
   - **Điểm mạnh thực chiến của Postgres (Hybrid):** Cột cốt lõi có quan hệ rõ ràng (`id`, `service_name`, `severity`, `created_at`) dùng **cột chuẩn hoá**; metadata biến động mạnh theo từng nguồn alert (VD: labels linh hoạt của Prometheus/Alertmanager trong `RunbookOps AI`) dùng **`JSONB`**!

#### Phần B: Đọc trọng tâm DDIA Ch.2 (10 phút)
- Đọc mục **"The Birth of NoSQL"**, **"Many-to-One and Many-to-Many Relationships"**, **"Schema flexibility in the document model"**, và **"Data locality for queries"** trong DDIA Ch.2.

#### Phần C: Lab thực hành trên Docker Postgres 16 (25 phút)
Mục tiêu: So sánh trực tiếp bảng `incidents_norm` (chuẩn hoá) với cột `labels JSONB` trên 200.000 alert giả lập Alertmanager.

```bash
docker exec -it pg-course psql -U dev -d labdb
```

Chạy các lệnh SQL sau và quan sát thời gian + kích thước thực tế:
```sql
DROP TABLE IF EXISTS alerts_lab;

CREATE TABLE alerts_lab (
  id BIGSERIAL PRIMARY KEY,
  service_name TEXT NOT NULL,
  severity TEXT NOT NULL,
  labels JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO alerts_lab (service_name, severity, labels, created_at)
SELECT
  svc,
  sev,
  jsonb_build_object(
    'service', svc,
    'severity', sev,
    'env', (ARRAY['prod', 'staging'])[1 + floor(random() * 2)::int],
    'region', (ARRAY['us-east-1', 'eu-west-1', 'ap-southeast-1'])[1 + floor(random() * 3)::int],
    'pod', 'pod-' || (1 + floor(random() * 500)::int)
  ),
  now() - (random() * interval '14 days')
FROM (
  SELECT
    (ARRAY['auth', 'billing', 'checkout', 'search', 'ingest'])[1 + floor(random() * 5)::int] AS svc,
    (ARRAY['info', 'warning', 'critical'])[1 + floor(random() * 3)::int] AS sev
  FROM generate_series(1, 200000)
) t;

ANALYZE alerts_lab;

-- 1. Đo dung lượng bảng hiện tại
SELECT pg_size_pretty(pg_total_relation_size('alerts_lab')) AS total_size;

-- 2. Truy vấn JSONB CHƯA có index (ghi lại Execution Time & Buffers)
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM alerts_lab
WHERE labels @> '{"service": "billing", "severity": "critical", "region": "ap-southeast-1"}';

-- 3. Tạo GIN index (jsonb_path_ops gọn & nhanh hơn cho toán tử @>)
CREATE INDEX idx_alerts_labels_gin ON alerts_lab USING GIN (labels jsonb_path_ops);

-- 4. Chạy lại đúng câu query trên & so sánh Execution Time + kích thước index!
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM alerts_lab
WHERE labels @> '{"service": "billing", "severity": "critical", "region": "ap-southeast-1"}';

SELECT
  pg_size_pretty(pg_relation_size('alerts_lab')) AS table_size,
  pg_size_pretty(pg_relation_size('idx_alerts_labels_gin')) AS gin_index_size;

-- 5. So sánh thêm: câu query dùng ->> có dùng được GIN jsonb_path_ops không?
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM alerts_lab
WHERE labels->>'service' = 'billing' AND labels->>'severity' = 'critical';
```

> **Phát hiện quan trọng cần ghi chép:** Câu (4) dùng toán tử containment `@>` ăn ngay **Bitmap Index Scan** trên GIN, còn câu (5) dùng `->>` sẽ bị rơi về **Seq Scan**! (Đó là cái bẫy production kinh điển khi dev dùng `JSONB` trong Postgres.)

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt khi nào dùng cột chuẩn hoá vs `JSONB` trong Postgres, sự khác nhau giữa *schema-on-write* và *schema-on-read*, và kết quả thực đo `@>` vs `->>` trên GIN index.
2. **Cập nhật [tracker/progress.md](../../tracker/progress.md)** cho buổi `P1-W02-D2`.

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Lưu lại kết quả `EXPLAIN (ANALYZE, BUFFERS)` của 3 câu truy vấn (không index, `@>` có GIN, `->>` rơi về Seq Scan) và kích thước bảng vs GIN index.
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Khi thiết kế schema cho `RunbookOps AI` vào Chủ nhật tới, trường nào của một `incident` nên là cột chuẩn hoá và trường nào nên để trong `JSONB`?
2. Tại sao truy vấn `labels->>'service' = 'billing'` không sử dụng được GIN index tạo bằng `jsonb_path_ops`, trong khi `labels @> '{"service": "billing"}'` lại dùng được?
3. Nếu dữ liệu của bạn chứa rất nhiều quan hệ *many-to-many* (VD: mạng xã hội, quyền truy cập RBAC phức tạp), vì sao Document model thuần trở nên bất tiện?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Two Pointers 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Chạy nhanh script lab `alerts_lab` (giảm xuống 50.000 dòng nếu máy chậm) để thấy tận mắt sự khác biệt giữa `@>` có GIN và `->>` không ăn GIN.
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
