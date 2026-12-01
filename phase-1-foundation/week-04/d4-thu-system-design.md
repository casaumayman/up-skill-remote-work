# P1-W04-D4 — System Design Foundations: Async Processing, Message Queues & DLQ

## 1. Header
- **Mã buổi:** `P1-W04-D4`
- **Ngày:** `31/12/2026`
- **Thứ:** Thứ 5
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 04)
- **Chủ đề:** System Design Foundations — Async Processing, Message Queues vs Event Logs (*SQS/BullMQ vs Kafka*), Delivery Guarantees (*At-Least-Once + Idempotent Consumer*), *Backpressure*, *Visibility Timeout* & *Dead Letter Queues (DLQ)*
- **Nối mạch học:** Ôn lại *Monotonic Stack* từ `P1-W04-D3` (`30/12/2026`), *Stack (1)* (-3d: `28/12`) & *Database Scaling* (-7d: `24/12`) → Chốt kiến thức Tháng 1 chuẩn bị cho **Checkpoint Tháng 1** (`02–03/01/2027`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cơ chế *Monotonic Stack* qua *Daily Temperatures* và chứng minh độ phức tạp amortized O(n).
2. **Phân biệt rõ và trình bày bằng tiếng Anh** sự khác nhau giữa **Task Queue (SQS / RabbitMQ / Postgres `SKIP LOCKED`)** vs **Distributed Event Log (Kafka)**, lý do *At-Least-Once + Idempotent Consumer* là chuẩn thực chiến thay vì ảo tưởng "Exactly-Once", và cách vận hành **DLQ + Backpressure**.
3. **Tự trình bày hoàn chỉnh bằng tiếng Anh (35–45')** mini System Design *Async Runbook Indexing & Webhook Processing Pipeline* theo đủ khung 7 bước.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + xem *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở **Excalidraw** (`https://excalidraw.com/`).
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: monotonic stacks and asynchronous message queues. First, drill me on six technical phrases. Then I'll explain how a monotonic stack solves Daily Temperatures in linear time for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"Message queues decouple producers from slow consumers and absorb sudden traffic spikes."` *(chú ý `de-COUP-le`, `ab-SORB`)*
  2. `"In practice, we pair at-least-once delivery with idempotent consumers to prevent duplicate side effects."` *(chú ý `i-dem-PO-tent` hoặc `ID-em-po-tent`, `de-LIV-er-y`)*
  3. `"Poison pills that fail repeatedly should be routed to a dead-letter queue for inspection."` *(chú ý `in-SPEC-tion`)*
  4. `"Unlike SQS, Kafka retains events as an append-only log so multiple consumer groups can replay history."` *(chú ý `re-TAINS`, `RE-play`)*
  5. `"Without backpressure, an overloaded worker pool can exhaust memory and crash the whole fleet."` *(chú ý `BACK-pres-sure`, `ex-HAUST`)*
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W04-D3`):**
  - **Nhiệm vụ:** Giải thích **Monotonic Stack** qua *Daily Temperatures* trong 3 phút (ví dụ hàng ghế chờ ngày ấm hơn → vì sao lưu index → chứng minh mỗi phần tử vào/ra tối đa 1 lần nên là O(n)).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `monotonic decreasing`, `next greater element`, `store indices`, `amortized linear time`, `pop`, `unresolved elements`
  - **Câu gợi ý mở ý:**
    - *"Think of the stack as a waiting room of days still looking for a warmer temperature."*
    - *"The stack stays monotonically decreasing because as soon as a warmer day arrives, it resolves every cooler day sitting on top."*
    - *"Since each index is pushed once and popped at most once, the total work across the entire array is O(n)."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"In Car Fleet, why did you sort cars from closest to the target rather than from zero upward?"*
    2. *"What is the worst-case space complexity of Daily Temperatures, and what input triggers it?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 3 ngày trước (`P1-W04-D1` — `28/12/2026`):** Nhẩm nhanh không nhìn code: *Min Stack* (`<=` trên `minStack`) và *Evaluate RPN* (`Math.trunc`). Đánh dấu `+3d` trong `tracker/dsa-log.md`.
- **Ôn buổi 7 ngày trước (`P1-W03-D4` — `24/12/2026`):** Nêu nhanh 5 bước scale Postgres trước khi Shard và lý do tránh chọn timestamp làm shard key.

---

### 35–80': Nội dung chính — System Design Foundations: Queues, Backpressure & DLQ (45 phút)

#### Phần A: Giải thích Feynman — Task Queue vs Event Log, Idempotency & DLQ (10 phút)
- **Ví dụ đời thường:**
  - **Task Queue (AWS SQS, BullMQ, RabbitMQ, Postgres `SKIP LOCKED`):** Giống **rổ phiếu order ở bếp nhà hàng**. Một đầu bếp nhặt 1 phiếu nấu xong thì xé bỏ phiếu đó (chỉ 1 người làm). Nếu đầu bếp đang nấu giữa chừng bị ngất (worker crash) quá **Visibility Timeout** (VD: 60 giây), phiếu tự quay lại rổ cho đầu bếp khác nhặt!
  - **Distributed Event Log (Apache Kafka):** Giống **cuốn nhật ký gắn số trang cố định** (*append-only partitioned log*). Phiếu không bị xé sau khi đọc! Đội Kế toán (Consumer Group A), Đội Kho (Consumer Group B), và Đội Analytics (Consumer Group C) có thể đọc độc lập cùng một sự kiện theo tốc độ riêng, thậm chí tua lại (*replay*) nhật ký từ hôm qua!
  - **At-Least-Once + Idempotent Consumer:** Vì mạng có thể mất gói ACK đúng lúc đầu bếp nấu xong, cùng 1 phiếu có thể bị giao **2 lần**. Do đó mọi consumer production PHẢI được thiết kế **Idempotent** (làm 2 lần kết quả y hệt làm 1 lần — VD: check `event_id` UNIQUE constraint trong DB hoặc `content_hash`!).
  - **Poison Pill & DLQ (Dead Letter Queue):** Nếu có 1 phiếu bị viết sai định dạng khiến đầu bếp nào nhặt lên cũng crash, nó sẽ lặp vô hạn làm nghẽn cả bếp! Sau `maxReceiveCount` lần retry (VD: 3–5 lần có exponential backoff), hệ thống đẩy phiếu độc đó sang **DLQ** và bắn alert sang Prometheus/PagerDuty cho kỹ sư kiểm tra + replay sau khi fix bug!

#### Phần B: Tự trình bày Mini System Design bằng tiếng Anh theo Khung 7 bước (35 phút — Excalidraw)
**Đề bài:** *"Design an asynchronous job processing pipeline for ingesting 50,000 runbook/document updates per hour (with 10× burst spikes during bulk migrations), calling external LLM Embedding APIs (rate-limited at 500 req/sec), and storing vectors in PostgreSQL."*

Tự nói to tiếng Anh và vẽ trên Excalidraw:
1. **Requirements (4'):** API trả về `202 Accepted` trong < 100ms; chịu được spike 10× mà không làm sập Postgres hoặc dính bão 429 từ Embedding API; không mất job; không tạo trùng embeddings; cho phép theo dõi trạng thái job (`queued`, `processing`, `completed`, `failed_dlq`).
2. **Estimation (4'):**
   - Bình thường: 50k docs/giờ ≈ 14 docs/giây; giả sử 1 doc = 5 chunks → ~70 embedding calls/giây (rất nhẹ).
   - Khi burst 10× (bulk migration): 700 calls/giây > giới hạn 500 req/sec của LLM provider → **Queue làm bộ giảm chấn (load leveling)** để worker rút đều ở mức ≤ 400 req/sec!
3. **Core APIs (3'):** `POST /v1/runbooks` → trả `202 { runbookId, jobId, status: "queued" }`; `GET /v1/jobs/:jobId`.
4. **Data Model (4'):** Bảng `ingestion_jobs(id, runbook_id, content_hash, status, attempts, next_run_at, last_error)` + `UNIQUE (runbook_id, content_hash)` để chống tạo job trùng.
5. **High-Level Architecture (8'):**
   - `Client → L7 LB → API Service → [1] Save runbook + outbox/job in Postgres → [2] Enqueue to SQS (hoặc Postgres SKIP LOCKED ở quy mô nhỏ/vừa) → Auto-Scaled Worker Pool (kèm token-bucket rate limiter cho LLM API) → External Embedding API → Update pgvector → DLQ + Alertmanager khi vượt max retries`.
6. **Deep Dive (8'):**
   - **Visibility Timeout vs Heartbeat:** Nếu 1 job mất 45s mà Visibility Timeout đặt 30s → 2 worker chạy song song cùng 1 job! (Đặt timeout ≥ 3× p99 processing time hoặc gia hạn lease định kỳ).
   - **Backpressure & Rate Limiting:** Worker chủ động kéo (*pull-based*) theo tốc độ an toàn của LLM provider (concurrency cap + exponential backoff with jitter khi gặp `429 Too Many Requests`), thay vì để producer đẩy (*push*) làm nổ RAM worker.
   - **Idempotency:** Upsert chunk theo `(runbook_id, chunk_index)` + `content_hash` để retry không bao giờ nhân đôi vector.
7. **Trade-offs & Failure Modes (4'):**
   - SQS vs Kafka vs Postgres `SKIP LOCKED` (kết nối thẳng với `RunbookOps AI` M09 sắp tới: dưới ~500 jobs/sec, dùng ngay Postgres `SKIP LOCKED` giúp không phải vận hành thêm broker mà vẫn có transaction ACID cùng bảng `runbooks`!).
   - Dual-write bug: ghi Postgres thành công nhưng gọi `sqs.sendMessage` bị crash mạng → giải quyết bằng **Transactional Outbox** (sẽ đào sâu ở W10!).

#### Các câu Interviewer hay hỏi xoáy
1. *"Why not use Kafka for every background job queue?"* *(Gợi ý: Kafka mạnh về ordered log, fan-out nhiều consumer groups & replay, nhưng không hỗ trợ tốt per-message ACK/retry/delay linh hoạt và nặng vận hành hơn SQS cho task queue đơn thuần.)*
2. *"Your API writes to Postgres and then publishes a message to SQS. What if the server crashes right between those two calls?"*
3. *"How do you handle a 'poison pill' message so it doesn't stall your entire consumer fleet?"*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** So sánh Task Queue (SQS) vs Event Log (Kafka), giải thích *At-Least-Once + Idempotent Consumer*, và vai trò của *Visibility Timeout + DLQ*.
2. **Cập nhật tracker:**
   - Đánh dấu `P1-W04-D4` trong [tracker/progress.md](../../tracker/progress.md) và xác nhận mốc `+3d` trong [tracker/dsa-log.md](../../tracker/dsa-log.md).
   - Đọc lướt [checkpoints/month-01.md](../../checkpoints/month-01.md) để nắm quy trình thi Checkpoint cuối tuần (KHÔNG mở trước lời giải hay ôn tủ đề DSA!).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Sơ đồ Excalidraw luồng Async Ingestion Pipeline (API → Queue → Rate-Limited Workers → Embedding API → Postgres + DLQ).
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Khi nào bạn chọn **AWS SQS** (hoặc Postgres `SKIP LOCKED`), và khi nào bạn thực sự cần **Kafka**?
2. Tại sao *At-Least-Once delivery* bắt buộc phải đi kèm *Idempotent Consumer* (và lấy 1 ví dụ cụ thể trong hệ thống thanh toán hoặc ingestion runbook)?
3. Nếu đặt **Visibility Timeout** quá ngắn so với thời gian xử lý thực tế của worker thì lỗi gì sẽ xảy ra?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận — đêm Giao thừa Dương lịch!)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Monotonic Stack 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Vẽ nhanh sơ đồ Async Queue + DLQ trên Excalidraw và tự nói to tiếng Anh 3 câu hỏi xoáy (*SQS vs Kafka*, *Dual-write crash*, *Poison pill & DLQ*).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
