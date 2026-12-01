# P1-W01-D2 — Backend: DDIA Ch.1 & Docker Postgres 16 Lab

## 1. Header
- **Mã buổi:** `P1-W01-D2`
- **Ngày:** `08/12/2026`
- **Thứ:** Thứ 3
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 01)
- **Chủ đề:** Backend chuyên sâu — DDIA Ch.1 (*Reliability, Scalability, Maintainability*, percentiles p50/p95/p99) + Setup Docker Postgres 16 local & `pg_stat_statements`
- **Nối mạch học:** Ôn lại *Hash Map & Two Sum* từ `P1-W01-D1` (`07/12/2026`) → Chuẩn bị cho Feynman về *Scalability & tail latency (p99)* ở `P1-W01-D3` (`09/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cách Hash Map giải bài Two Sum trong O(n) và vì sao phải kiểm tra `complement` trước khi chèn vào Map.
2. **Phân biệt được bằng ví dụ thực tế** 3 khái niệm *Fault vs Failure*, *Throughput vs Latency*, và vì sao **p99 latency** quan trọng hơn average latency (theo DDIA Ch.1).
3. **Khởi chạy và truy vấn được** Postgres 16 chạy trên Docker local đã bật extension `pg_stat_statements`, tạo dữ liệu mẫu 100.000 dòng và đo được truy vấn chậm nhất.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live và kiểm tra các lỗi đã ghi ngày `07/12/2026` trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở sách *Designing Data-Intensive Applications (DDIA)* — Chương 1 (phần *Scalability — Describing Load & Performance*).
- [ ] Kiểm tra Docker daemon đang chạy (`docker ps`) và mở terminal.

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: hash maps, scalability, and tail latency. First, drill me on six technical phrases, including my past mistakes. Then I'll explain the Two Sum hash map solution for 3 minutes. Let me finish, then correct my top 3 mistakes and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Nhớ thêm 1–2 câu từ `tracker/english-log.md` ngày `07/12` nếu có lỗi phát âm nổi bật)*:
  1. `"Average latency hides outliers, so we monitor the ninety-ninth percentile."` *(chú ý `per-CEN-tile`, `OUT-li-ers`)*
  2. `"A fault is a single component issue, whereas a failure brings down the whole system."` *(chú ý `WHERE-as`, âm cuối `brings`)*
  3. `"Throughput measures requests per second, while latency measures response duration."` *(chú ý `THROU-put`, `du-RA-tion`)*
  4. `"Fan-out on write trades higher write cost for faster read performance."`
  5. `"We should design systems to be fault-tolerant, not fault-free."`
  6. `[Chèn 1–2 câu bị sửa ngày 07/12 từ tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi trước `P1-W01-D1`):**
  - **Nhiệm vụ:** Giải thích bài **Two Sum** và **Hash Map** trong 3 phút (ví dụ đời thường → cơ chế Hash Map → độ phức tạp O(n) & edge case `[3, 3]`).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `complement`, `single pass`, `key-value pair`, `time-space trade-off`, `duplicate elements`, `worst-case space`
  - **Câu gợi ý mở ý:**
    - *"To solve Two Sum in linear time, I keep a hash map of numbers I've already visited."*
    - *"For each element, I compute the complement and check if it's already in the map before inserting."*
    - *"That order prevents using the same element twice when the target is double a number."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"What if the input array were already sorted? Would you still use a hash map?"*
    2. *"How would you handle the case where there are multiple valid pairs?"*
- **25–30' — Chốt log tiếng Anh:** Yêu cầu *"Wrap up"* theo 3 nhóm lỗi và chép vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi liền trước (`P1-W01-D1` — `07/12/2026`):** Nhìn đề bài *Valid Anagram* không mở code — tự nhẩm lại trong 90 giây cách viết bằng `Map<string, number>` và trường hợp Unicode.
- Tự đặt 1 câu tiếng Anh tóm tắt khác biệt giữa `Set` và `Map` trong TypeScript.

---

### 35–80': Nội dung chính — DDIA Ch.1 + Docker Postgres 16 Lab (45 phút)

#### Phần A: Giải thích Feynman ngắn (10 phút)
1. **Ví dụ đời thường (p50 vs p99 & Tail Latency Amplification):**
   Hãy tưởng tượng bạn đi ăn nhóm 10 người. Món của 9 người ra trong 5 phút (p50 = 5 phút), nhưng món của người thứ 10 ra sau 45 phút (p99). Cả bàn vẫn phải chờ người chậm nhất mới ăn xong! Trong hệ thống microservice, nếu 1 request gọi song song 10 backend services mà mỗi service có 1% tỉ lệ chậm (p99), thì xác suất request của người dùng dính chậm sẽ vọt lên gần `1 - 0.99^10 ≈ 9.6%`.
2. **Khái niệm cốt lõi (DDIA Ch.1):**
   - **Reliability:** Hệ thống vẫn chạy đúng kể cả khi xảy ra *fault* (lỗi phần cứng, phần mềm, lỗi con người). Mục tiêu là ngăn *fault* biến thành *failure* (sập toàn hệ thống).
   - **Scalability:** Không nói chung chung "hệ thống có scale không" — phải mô tả bằng **load parameters** (VD: fan-out của Twitter — người nổi tiếng đăng 1 tweet phải đẩy sang hàng triệu follower).
   - **Maintainability:** Operability (dễ vận hành/giám sát), Simplicity (giảm độ phức tạp ngẫu nhiên), Evolvability (dễ thay đổi về sau).
3. **Ví dụ kỹ thuật:** Kết nối thẳng với kinh nghiệm Prometheus/Grafana của bạn — đó là lý do histogram buckets (`histogram_quantile(0.99, ...)`) quan trọng hơn metric trung bình (`avg`).

#### Phần B: Đọc trọng tâm DDIA Ch.1 (10 phút)
- Đọc nhanh mục **"Describing Load" (Twitter Home Timeline example)** và **"Describing Performance" (Percentiles in Practice, Head-of-line blocking, Tail latency amplification)** trong DDIA Chương 1.

#### Phần C: Lab thực hành trên Docker Postgres 16 local (25 phút)
Mục tiêu: Dựng môi trường Postgres 16 tái sử dụng cho toàn bộ Phase 1, bật `pg_stat_statements`, chèn 100.000 dòng và quan sát truy vấn chậm nhất.

**Bước 1 — Khởi chạy Postgres 16 có bật `pg_stat_statements`:**
```bash
docker run -d \
  --name pg-course \
  -e POSTGRES_USER=dev \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_DB=labdb \
  -p 5432:5432 \
  postgres:16 \
  -c shared_preload_libraries=pg_stat_statements \
  -c pg_stat_statements.track=all
```

**Bước 2 — Kết nối bằng `psql` và tạo bảng + 100.000 dòng sự kiện:**
```bash
docker exec -it pg-course psql -U dev -d labdb
```
Chạy các lệnh SQL sau trong `psql`:
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

CREATE TABLE api_events (
  id BIGSERIAL PRIMARY KEY,
  service_name TEXT NOT NULL,
  status_code INT NOT NULL,
  latency_ms INT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO api_events (service_name, status_code, latency_ms, created_at)
SELECT
  (ARRAY['auth', 'billing', 'search', 'gateway', 'worker'])[1 + floor(random() * 5)::int],
  CASE WHEN random() < 0.95 THEN 200 ELSE 500 END,
  CASE WHEN random() < 0.98 THEN (10 + random() * 80)::int ELSE (500 + random() * 2500)::int END,
  now() - (random() * interval '30 days')
FROM generate_series(1, 100000);

ANALYZE api_events;
```

**Bước 3 — Tính p50, p95, p99 latency bằng chính Postgres & so với `AVG`:**
```sql
SELECT
  service_name,
  round(avg(latency_ms), 1) AS avg_ms,
  percentile_cont(0.50) WITHIN GROUP (ORDER BY latency_ms) AS p50_ms,
  percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95_ms,
  percentile_cont(0.99) WITHIN GROUP (ORDER BY latency_ms) AS p99_ms
FROM api_events
GROUP BY service_name
ORDER BY p99_ms DESC;
```
> Quan sát chênh lệch khổng lồ giữa `avg_ms` (~70–90ms) và `p99_ms` (~1.500–2.500ms)!

**Bước 4 — Chạy 1 query lọc không có index rồi kiểm tra `pg_stat_statements`:**
```sql
SELECT count(*) FROM api_events WHERE service_name = 'billing' AND status_code = 500;
SELECT count(*) FROM api_events WHERE service_name = 'billing' AND status_code = 500;

SELECT
  calls,
  round(mean_exec_time::numeric, 2) AS mean_ms,
  round(max_exec_time::numeric, 2) AS max_ms,
  left(query, 80) AS short_query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 5;
```
*(Ghi lại kết quả `mean_ms`, `p50_ms`, `p99_ms` vào ghi chú buổi học để so sánh ở Tuần 03 khi ta gắn B-Tree index.)*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:**
   - Câu 1: Khác biệt giữa *fault* và *failure*.
   - Câu 2: Vì sao dùng p95/p99 thay vì average latency khi đặt SLO.
   - Câu 3: Kết quả thực tế bạn đo được từ `pg_stat_statements` hôm nay.
2. **Cập nhật [tracker/progress.md](../../tracker/progress.md)** cho buổi `P1-W01-D2`.

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Container Docker `pg-course` (Postgres 16) chạy ổn định, đã bật `pg_stat_statements`.
- [ ] Lưu output thực tế của câu query `p50/p95/p99` và `pg_stat_statements` (vào file note cá nhân hoặc thư mục `notes/`).
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Vì sao khi một API gọi song song 5 microservice (mỗi service có p99 = 1s), tỉ lệ người dùng chịu độ trễ ≥ 1s lại cao hơn nhiều so với 1%?
2. Trong bài toán Twitter home timeline (DDIA Ch.1), vì sao fan-out-on-write gặp vấn đề với tài khoản hàng chục triệu follower và cách khắc phục hybrid là gì?
3. Lệnh nào trong Postgres cho bạn biết top 5 truy vấn tốn tổng thời gian thực thi nhất trên toàn database?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — đọc mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Two Sum 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Chỉ dựng container `pg-course`, chèn 100k rows và chạy câu query tính `avg` vs `p50/p95/p99` (để `pg_stat_statements` sang đầu tuần sau).
- **40–45':** Viết 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
