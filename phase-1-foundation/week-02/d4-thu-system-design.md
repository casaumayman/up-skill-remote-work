# P1-W02-D4 — System Design Foundations: Caching Strategies & Redis

## 1. Header
- **Mã buổi:** `P1-W02-D4`
- **Ngày:** `17/12/2026`
- **Thứ:** Thứ 5
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 02)
- **Chủ đề:** System Design Foundations — Caching Strategies (*Cache-Aside, Write-Through, Write-Behind*), Eviction Policies (LRU/LFU), *Cache Stampede / Penetration / Avalanche* & Redis
- **Nối mạch học:** Ôn lại *3Sum & Two Pointers* từ `P1-W02-D3` (`16/12/2026`), *Longest Consecutive* (-3d: `14/12`) & *Networking/LB* (-7d: `10/12`) → Chuẩn bị trực tiếp cho **Mock #2 (SD Mini: Caching)** ở `P1-W02-D6` (`19/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cách giải *3Sum* O(n²) tránh trùng lặp mà không cần Hash Set và chứng minh greedy choice của *Container With Most Water*.
2. **Phân biệt và vẽ được trên Excalidraw** 3 chiến lược cache (*Cache-Aside, Write-Through, Write-Behind*) và trình bày bằng tiếng Anh cách phòng 3 thảm hoạ cache (*Cache Stampede/Thundering Herd, Cache Penetration, Cache Avalanche*).
3. **Tự trình bày hoàn chỉnh bằng tiếng Anh (35–45')** mini System Design *Read-Heavy Product Catalog / Runbook Metadata Cache* theo đủ khung 7 bước.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + xem *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở **Excalidraw** (`https://excalidraw.com/`).
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: 3Sum optimization and distributed caching strategies. First, drill me on six technical phrases. Then I'll explain how to solve 3Sum without duplicate triplets for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"With cache-aside, the application checks Redis first and falls back to Postgres on a cache miss."` *(chú ý phát âm `cache` = `/kæʃ/`, không đọc "cây-chơ")*
  2. `"A cache stampede happens when a hot key expires and thousands of requests hit the database simultaneously."` *(chú ý `stam-PEDE`, `si-mul-TA-ne-ous-ly`)*
  3. `"Adding randomized TTL jitter prevents keys from expiring all at once."` *(chú ý `RAN-dom-ized`, `JIT-ter`)*
  4. `"Cache invalidation introduces a brief window of stale reads under concurrent writes."` *(chú ý `in-val-i-DA-tion`, `stale`)*
  5. `"We can mitigate cache penetration by caching null results with a short TTL or using a Bloom filter."`
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W02-D3`):**
  - **Nhiệm vụ:** Giải thích cách giải **3Sum** (từ brute force O(n³) → sort + fix `i` + two pointers O(n²) + 2 điểm skip duplicate) trong 3 phút.
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `numeric comparator`, `outer loop`, `duplicate skipping`, `early termination`, `quadratic time`, `unique triplets`
  - **Câu gợi ý mở ý:**
    - *"A naive triple loop runs in cubic O(n³) time, so I sort the array first to unlock the two-pointer technique."*
    - *"For each fixed index `i`, I find pairs summing to `-nums[i]` in linear time."*
    - *"Skipping repeated values at both `i` and the inner pointers guarantees unique triplets without hashing."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"Why didn't you just dump every found triplet into a Set of strings to deduplicate?"*
    2. *"In Container With Most Water, convince me why moving the shorter pointer never misses the global maximum."*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 3 ngày trước (`P1-W02-D1` — `14/12/2026`):** Nhẩm lại không nhìn code: điều kiện bắt đầu chuỗi trong *Longest Consecutive Sequence* (`!set.has(num - 1)`) và lưu ý duyệt trên `Set`. Đánh dấu `+3d` trong `tracker/dsa-log.md`.
- **Ôn buổi 7 ngày trước (`P1-W01-D4` — `10/12/2026`):** Kể nhanh trong 60 giây đường đi của request qua `DNS → CDN → L7 ALB (TLS termination) → Stateless App`.

---

### 35–80': Nội dung chính — System Design Foundations: Caching (45 phút)

#### Phần A: Giải thích Feynman — 3 Chiến lược & 3 Thảm hoạ Cache (10 phút)
- **Ví dụ đời thường:**
  - **Cache-Aside (Lazy Loading):** Bạn cần tra 1 công thức nấu ăn → xem giấy note dán trên tủ lạnh (Redis) trước; chưa có thì mở sách dày (Postgres), đọc xong viết lên giấy note dán lại. *Ưu:* chỉ cache dữ liệu thực sự hay đọc; Redis chết hệ thống vẫn sống (chỉ chậm hơn). *Nhược:* cache miss lần đầu chậm + có thể đọc dữ liệu cũ (*stale*).
  - **Write-Through:** Mỗi khi sửa công thức, bạn ghi **cùng lúc** vào cả giấy note lẫn sách dày. *Ưu:* dữ liệu luôn tươi. *Nhược:* ghi chậm hơn & cache chứa cả dữ liệu ít ai đọc.
  - **Write-Behind (Write-Back):** Bạn ghi nhanh lên giấy note rồi báo "xong!", cuối buổi mới gom chép 1 lượt vào sách dày. *Ưu:* tốc độ ghi cực cao (hợp với view counter / analytics). *Nhược:* giấy note rách (Redis crash trước khi flush) → **mất dữ liệu**!
- **3 Thảm hoạ Cache & Cách xử lý chuẩn Senior:**
  1. **Cache Stampede (Thundering Herd):** 1 hot key hết hạn → 10.000 request cùng miss → đánh sập Postgres. *Fix:* Request coalescing / singleflight (per-key mutex/lock), probabilistic early expiration, hoặc background refresh.
  2. **Cache Penetration:** Kẻ tấn công / bug liên tục hỏi ID không tồn tại (`id = -99999`) → luôn miss Redis → luôn chọc DB. *Fix:* Cache giá trị rỗng (*negative caching*, TTL ngắn 30–60s) hoặc **Bloom filter**.
  3. **Cache Avalanche:** Hàng loạt key đặt cùng TTL (VD: 3600s lúc khởi động) → hết hạn đồng loạt cùng 1 giây → sập DB. *Fix:* Cộng thêm **TTL jitter** ngẫu nhiên (VD: `3600 + random(0..300)` giây).

#### Phần B: Tự trình bày Mini System Design bằng tiếng Anh theo Khung 7 bước (35 phút — Excalidraw)
**Đề bài:** *"Design a low-latency caching layer for a read-heavy API (95% reads, 5% writes; 100,000 read RPS; p99 read < 15ms) backed by PostgreSQL."*

Tự nói to tiếng Anh và vẽ trên Excalidraw:
1. **Requirements (4'):** Read-heavy 95:5, 100k read RPS, 5k write RPS, chấp nhận *eventual consistency* cho reads (stale ≤ vài giây) ngoại trừ luồng thanh toán/cấu hình nhạy cảm.
2. **Estimation (4'):**
   - Working set (20% hot items — quy tắc 80/20): giả sử 10M items, hot 2M items × 2 KB ≈ 4 GB RAM → vừa gọn 1 Redis cluster nhỏ (thêm replica & headroom 2× ≈ 16–24 GB RAM).
   - Nếu cache hit ratio đạt 95% → DB chỉ còn chịu 5,000 read RPS thay vì 100,000 RPS!
3. **Core APIs (3'):** `GET /v1/items/:id`, `PUT /v1/items/:id` (kèm `ETag` / `version` để chống stale overwrite).
4. **Data Model & Cache Key Design (4'):**
   - Key format có version/namespace: `item:v2:{tenantId}:{itemId}` (giúp deploy đổi schema không đọc nhầm payload cũ).
   - Eviction policy: `allkeys-lru` hoặc `allkeys-lfu` + TTL có jitter.
5. **High-Level Architecture (8'):**
   - `Client → CDN (static/public) → L7 LB → Stateless API (tầng L1 in-memory siêu ngắn tuỳ chọn) → Redis Cluster (L2 distributed cache) → Postgres Primary + Read Replicas`.
6. **Deep Dive (8'):**
   - **Cache Invalidation Race Condition:** Tại sao khi `PUT` cập nhật DB xong nên **DELETE cache key** (thay vì `SET` trực tiếp vào cache)? *(Vì 2 concurrent writes A và B có thể ghi DB theo thứ tự A→B nhưng lại `SET` cache theo thứ tự B→A → cache giữ mãi dữ liệu cũ của A!)*
   - **Thundering Herd Protection:** Singleflight / distributed lock với timeout ngắn khi hot key miss.
7. **Trade-offs & Failure Modes (4'):**
   - Redis cluster down thì sao? (Circuit breaker + rate-limit fallback xuống DB để tránh hiệu ứng domino làm sập luôn Postgres!).
   - Memory fragmentation & Big keys trong Redis (vì sao tránh lưu list/hash hàng chục MB trong 1 key Redis single-threaded?).

#### Các câu Interviewer hay hỏi xoáy
1. *"In Cache-Aside, should you update the cache or delete the cache key on a database write? Why?"*
2. *"What happens if Redis fails completely during peak traffic? Won't falling back to Postgres kill Postgres too?"*
3. *"How do you avoid serving stale data right after a user updates their own profile (read-your-own-writes)?"*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Chốt khác biệt Cache-Aside vs Write-Through, lý do DELETE key an toàn hơn UPDATE key khi ghi DB, và 1 cách chống Cache Stampede.
2. **Cập nhật tracker:**
   - Đánh dấu `P1-W02-D4` trong [tracker/progress.md](../../tracker/progress.md).
   - Xác nhận dấu `+3d` trong [tracker/dsa-log.md](../../tracker/dsa-log.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Sơ đồ Excalidraw kiến trúc Multi-Layer Caching + Luồng Read/Write & Invalidation.
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Hãy mô tả kịch bản 2 request ghi song song khiến việc `UPDATE cache` sau `UPDATE DB` dẫn đến dữ liệu bẩn vĩnh viễn cho tới khi hết TTL.
2. Phân biệt nhanh bằng tiếng Anh trong 30 giây: *Cache Stampede* vs *Cache Penetration* vs *Cache Avalanche*.
3. Tại sao một Big Key (VD: JSON 5 MB) trong Redis có thể làm tăng đột biến p99 latency của **tất cả** các request khác trên cùng Redis shard?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman 3Sum 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Vẽ nhanh sơ đồ Cache-Aside trên Excalidraw và tự nói to tiếng Anh 2 Deep Dive: *DELETE vs UPDATE khi invalidate* và *3 thảm hoạ cache*.
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
