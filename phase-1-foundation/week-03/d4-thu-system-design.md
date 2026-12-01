# P1-W03-D4 — System Design Foundations: Database Scaling, Read Replicas & Sharding

## 1. Header
- **Mã buổi:** `P1-W03-D4`
- **Ngày:** `24/12/2026`
- **Thứ:** Thứ 5
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 03)
- **Chủ đề:** System Design Foundations — Database Scaling: Vertical Scaling, Read Replicas, *Replication Lag* (*Read-your-own-writes*), Horizontal Sharding, Shard Key Selection & Consistent Hashing cơ bản
- **Nối mạch học:** Ôn lại *Sliding Window Frequency Maps* từ `P1-W03-D3` (`23/12/2026`), *Sliding Window 1* (-3d: `21/12`) & *Caching* (-7d: `17/12`) → Chuẩn bị cho Feynman *Read Replicas & Sharding* ở `P1-W04-D1` (`28/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cách dùng Frequency Array + Sliding Window giải *Longest Repeating Character Replacement* và *Permutation in String* đạt O(n).
2. **Trình bày được bằng tiếng Anh và vẽ trên Excalidraw** lộ trình mở rộng Postgres chuẩn thực tế (*Optimize queries/indexes → Connection pooling → Caching → Vertical scaling → Read Replicas → Sharding là phương án cuối cùng*) kèm 3 vấn đề khó của Sharding (*Cross-shard joins, Hot partitions, Rebalancing*).
3. **Tự trình bày hoàn chỉnh bằng tiếng Anh (35–45')** mini System Design *Multi-Tenant Event / Telemetry Storage* theo đủ khung 7 bước.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + kiểm tra *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở **Excalidraw** (`https://excalidraw.com/`).
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: sliding window frequency maps and database scaling. First, drill me on six technical phrases. Then I'll explain how frequency arrays keep sliding window solutions in linear time for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"Before sharding Postgres, we should exhaust query tuning, caching, and read replicas first."` *(chú ý `ex-HAUST`, `REP-li-cas`)*
  2. `"Asynchronous replication improves write latency, but introduces replication lag and stale reads."` *(chú ý `a-SYN-chro-nous`, `REP-li-ca-tion`)*
  3. `"To preserve read-your-own-writes, route a user's immediate reads to the primary node."` *(chú ý `pre-SERVE`, `PRI-ma-ry`)*
  4. `"Choosing a poor shard key creates hot partitions and uneven load across nodes."` *(chú ý `par-TI-tions`, `un-E-ven`)*
  5. `"Consistent hashing minimizes key movement when adding or removing database shards."` *(chú ý `MIN-i-mi-zes`)*
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W03-D3`):**
  - **Nhiệm vụ:** Giải thích cách kết hợp **Sliding Window + 26-element Frequency Array** qua *Longest Repeating Character Replacement* (variable window) và *Permutation in String* (fixed window + `matches` counter) trong 3 phút.
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `fixed-size window`, `variable-size window`, `frequency array`, `most frequent character`, `matches counter`, `constant space`
  - **Câu gợi ý mở ý:**
    - *"When working with lowercase or uppercase English strings, a 26-slot frequency array gives O(1) lookups and constant space."*
    - *"In Character Replacement, the window stays valid as long as `windowLength - maxFreq <= k`."*
    - *"In Permutation in String, keeping a running `matches` counter avoids scanning all 26 buckets on every shift."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"What would change if the string could contain arbitrary Unicode characters instead of just 26 English letters?"*
    2. *"Why is a naive brute-force check of all substrings O(n²) or O(n³)?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 3 ngày trước (`P1-W03-D1` — `21/12/2026`):** Nhẩm lại không nhìn code: *Best Time to Buy/Sell Stock* và *Longest Substring Without Repeating Characters* (edge case `"abba"`). Đánh dấu `+3d` trong `tracker/dsa-log.md`.
- **Ôn buổi 7 ngày trước (`P1-W02-D4` — `17/12/2026`):** Nhớ lại vì sao DELETE cache key an toàn hơn UPDATE cache key khi có 2 concurrent writes.

---

### 35–80': Nội dung chính — System Design Foundations: Database Scaling (45 phút)

#### Phần A: Giải thích Feynman — Read Replicas, Replication Lag & Sharding (10 phút)
- **Ví dụ đời thường:**
  - **Read Replicas & Replication Lag:** Giống 1 thầy giáo viết bài lên bảng chính (Primary) và 3 trợ giảng chép lại sang 3 bảng phụ (Read Replicas) để cả hội trường cùng đọc. Nếu 1 học sinh vừa đưa tờ giấy sửa bài cho thầy (Write lên Primary) rồi quay sang nhìn bảng phụ ngay tích tắc sau đó (Read từ Replica), trợ giảng chưa kịp chép xong → học sinh tưởng bài sửa của mình bị mất (**Read-your-own-writes anomaly**!).
    - *Cách xử lý:* Đọc từ Primary đối với dữ liệu do chính user đó vừa sửa (trong cửa sổ vài giây hoặc gắn `last_write_timestamp`/LSN), còn traffic đọc thông thường đẩy sang Replica.
  - **Horizontal Sharding (Phân mảnh ngang):** Khi 1 quyển sổ đã nặng quá không máy chủ nào gánh nổi lượng **Ghi (Writes)** hoặc dung lượng đĩa nữa, bạn xé quyển sổ thành 8 tập theo chữ cái đầu (`tenant_id` hash). *Đánh đổi cực lớn:* mất `JOIN` xuyên shard, mất transaction ACID đơn giản xuyên shard, khó đổi số lượng shard (*rebalancing* — giải bằng *Consistent Hashing* hoặc *Virtual Shards / Logical Partitions*).
- **Tư duy Senior cực ăn điểm phỏng vấn:** Đừng bao giờ nhảy thẳng vào "I will shard Postgres" khi traffic chỉ mới 2.000 QPS! Một kỹ sư Senior luôn nêu thứ tự nâng cấp:
  1. Tối ưu query & index (`EXPLAIN ANALYZE`) →
  2. Connection pooling (PgBouncer) + Caching (Redis) →
  3. Vertical scaling (RDS/EC2 lớn hơn — một node Postgres hiện đại gánh dễ dàng hàng chục nghìn QPS và nhiều TB!) →
  4. Read Replicas (gỡ nghẽn đọc) →
  5. Partitioning / Archiving →
  6. **Sharding** (chỉ khi vượt giới hạn ghi / dung lượng của 1 node Primary!).

#### Phần B: Tự trình bày Mini System Design bằng tiếng Anh theo Khung 7 bước (35 phút — Excalidraw)
**Đề bài:** *"Design the database scaling architecture for a B2B SaaS Incident & Audit Log platform serving 5,000 organizations: 40,000 writes/sec of telemetry/incidents and 120,000 reads/sec, with 10 TB of hot data per year."*

Tự nói to tiếng Anh và vẽ trên Excalidraw:
1. **Requirements (4'):** Multi-tenant B2B, 40k write RPS + 120k read RPS, 10 TB/năm, đảm bảo *read-your-own-writes* khi user vừa tạo/cập nhật incident; truy vấn phổ biến luôn nằm trong phạm vi 1 `tenant_id`.
2. **Estimation (5'):**
   - 40k writes/sec × 500 bytes ≈ 20 MB/s ≈ 1.7 TB/ngày (raw) → cần nén/archive dữ liệu lạnh (S3/Parquet) sau 30–90 ngày, giữ ~10 TB hot data.
   - 1 Postgres Primary khó gánh bền vững 40k random writes/sec + 10 TB hot indexes → đây là trường hợp **thực sự cần Sharding**!
3. **Core APIs (3'):** `POST /v1/tenants/:tenantId/events`, `GET /v1/tenants/:tenantId/events?from=...&to=...` (cursor pagination!).
4. **Data Model & Shard Key (6'):**
   - Chọn **Shard Key = `tenant_id`** (hash-based vào N logical shards).
   - *Hỏi ngược chính mình:* Nếu 1 khách hàng Enterprise khổng lồ chiếm 30% tổng traffic (**celebrity / hot tenant problem**) thì sao? → Dùng **Dedicated Shard (silo)** cho Enterprise tenant lớn, hoặc thêm compound key `(tenant_id, bucket)` / salting cho bảng ghi nặng!
5. **High-Level Architecture (8'):**
   - `Client → L7 LB → Stateless API → Shard Router (mapping table: tenant_id -> logical_shard -> physical DB cluster) → Shards 1..K (mỗi shard gồm 1 Primary + 2 Read Replicas + PgBouncer) → Cold Archive Worker → S3`.
6. **Deep Dive (5'):**
   - **Rebalancing không downtime:** Tách *Logical Shards* (VD: 1.024 logical shards) khỏi *Physical Nodes* (VD: 8 máy) hoặc dùng **Consistent Hashing + Virtual Nodes** để khi thêm máy thứ 9 chỉ phải di chuyển ~1/9 dữ liệu thay vì rehash 100% bảng (`hash(key) % N`)!
7. **Trade-offs & Failure Modes (4'):**
   - Mất cross-shard joins & distributed transactions (giải bằng data colocation theo `tenant_id` và denormalize nhẹ).
   - Replication lag khi failover (async mất dữ liệu gần nhất vs semi-sync tăng write latency).

#### Các câu Interviewer hay hỏi xoáy
1. *"Why didn't you shard by `created_at` (timestamp) instead of `tenant_id`?"* *(Gợi ý: shard theo timestamp làm 100% lượng ghi hiện tại dồn hết vào ĐÚNG 1 shard mới nhất — hot shard!)*
2. *"A user creates an incident and immediately reloads the page, getting a 404 from a Read Replica. How do you fix this?"*
3. *"Why is `hash(key) % N` terrible when you need to grow from 4 shards to 5 shards?"*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Nêu thứ tự scale DB trước khi shard, cách giải bài toán *read-your-own-writes* với Read Replicas, và vì sao không chọn timestamp làm shard key.
2. **Cập nhật tracker:**
   - Đánh dấu `P1-W03-D4` trong [tracker/progress.md](../../tracker/progress.md) và xác nhận mốc `+3d` trong [tracker/dsa-log.md](../../tracker/dsa-log.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Sơ đồ Excalidraw kiến trúc Multi-Tenant Sharded DB (Shard Router + Primary/Replicas + Cold Archive).
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Bạn có thể đọc mạch lạc 5 bước scale PostgreSQL **trước khi** phải đụng đến Horizontal Sharding không?
2. Giải thích trong 30 giây bằng tiếng Anh vì sao *Hot Tenant* phá vỡ phân tải đều của `hash(tenant_id)` và 1 cách xử lý thực tế.
3. Khác biệt lớn nhất giữa `hash(key) % N` và **Consistent Hashing** (hoặc *fixed logical shards*) khi thêm 1 node mới vào cluster là gì?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Sliding Window 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Vẽ nhanh sơ đồ Primary + Read Replicas + Shards trên Excalidraw và nói to tiếng Anh 3 câu hỏi xoáy (*timestamp shard key*, *read-your-own-writes*, *hash mod N vs consistent hashing*).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
