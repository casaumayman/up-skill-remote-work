# Tài nguyên học tập & Công cụ (Resources)

Danh sách sách, tài liệu, trang web và công cụ dùng xuyên suốt khoá học, gắn rõ **tuần sử dụng** để tránh quá tải tài liệu.  
> **Nguyên tắc:** Không học dàn trải. Mỗi tuần chỉ mở đúng nguồn được chỉ định trong giáo án. Những mục ghi `(cần kiểm tra)` là nguồn bạn nên kiểm tra lại URL/phiên bản/gói miễn phí trước khi dùng.

---

## 1. Tiếng Anh Speaking & Listening (Ưu tiên số 1 — Xuyên suốt W01–W36+)

| Tài nguyên | Link / Truy cập | Mục đích | Tuần sử dụng |
|---|---|---|---|
| **Gemini Live** | Ứng dụng Google Gemini (chế độ thoại) | Tutor luyện phát âm, Feynman 3' (T2–T5) & Mock Interviewer (T7) kết hợp [templates/gemini-tutor-rules.md](templates/gemini-tutor-rules.md) | W01–W36+ |
| **YouGlish** | https://youglish.com/ | Nghe người bản xứ phát âm thuật ngữ kỹ thuật trong ngữ cảnh thật (VD: *idempotent*, *queue*, *throughput*, *serializable*, *latency*) | W01–W36+ |
| **Software Engineering Daily** *(podcast Thứ 6 — tuỳ chọn)* | https://softwareengineeringdaily.com/ | Luyện nghe tiếng Anh kỹ thuật tự nhiên về distributed systems, infra, AI | W01–W36+ (T6) |
| **Latent Space** *(podcast Thứ 6 — tuỳ chọn)* | https://www.latent.space/ | Luyện nghe từ vựng & tư duy AI Engineering (RAG, evals, agents, inference) | W13–W36+ (T6) |
| **The Pragmatic Engineer Podcast** *(podcast Thứ 6 — tuỳ chọn)* | Tìm trên Spotify / Apple Podcasts / YouTube `(cần kiểm tra URL nền tảng bạn dùng)` | Luyện nghe cách Senior/Staff Engineers & Engineering Managers nói về hệ thống lớn và sự nghiệp | W01–W36+ (T6) |

---

## 2. DSA — Thuật toán & Cấu trúc dữ liệu (TypeScript)

| Tài nguyên | Link / Truy cập | Mục đích | Tuần sử dụng |
|---|---|---|---|
| **NeetCode 150** | https://neetcode.io/practice | Danh sách bài tập theo pattern (chọn ~70 bài cốt lõi ở GĐ 1, duy trì Medium/Hard ở GĐ 2–4) | W01–W36+ |
| **LeetCode** | https://leetcode.com/ | Nền tảng nộp bài & chạy test case bằng TypeScript | W01–W36+ |
| **TypeScript Official Docs** | https://www.typescriptlang.org/docs/ | Tra cứu nhanh kiểu dữ liệu, Generics, Utility Types | W01–W36+ |

> **Lưu ý về Heap/Priority Queue trong TypeScript:** JavaScript/TypeScript chuẩn không có sẵn `Heap`. Ở Tuần 09, bạn sẽ tự viết một lớp `MinHeap<T>` gọn (~40 dòng TS) để hiểu bản chất và tái sử dụng khi phỏng vấn.

---

## 3. Backend Chuyên sâu (DDIA & PostgreSQL)

| Tài nguyên | Link / Truy cập | Mục đích | Tuần sử dụng |
|---|---|---|---|
| ***Designing Data-Intensive Applications* (DDIA)** — Martin Kleppmann (O'Reilly, 2017) | Sách in / Ebook O'Reilly | **Phần I (Ch.1–4):** Nền tảng lưu trữ & encoding; **Phần II (Ch.5–9):** Replication, Partitioning, Transactions, Consensus; **Phần III (Ch.10–12):** Batch & Stream Processing | Phần I: W01–W05<br>Phần II–III: W13–W20 |
| **PostgreSQL Official Documentation** | https://www.postgresql.org/docs/current/ | Tài liệu chuẩn cho Indexes (Ch.11), Using `EXPLAIN` (Ch.14), Concurrency Control / MVCC / Locking (Ch.13), Routine Vacuuming (Ch.25), Partitioning (Ch.5) | W01–W12, W26, W30 |
| **Use The Index, Luke!** — Markus Winand | https://use-the-index-luke.com/ | Giải thích cực rõ về B-Tree index, composite index, index-only scan & tối ưu truy vấn SQL | W03–W06 |
| ***PostgreSQL 14 Internals*** — Egor Rogov | Postgres Professional `(cần kiểm tra URL tải PDF miễn phí trên postgrespro.com)` | Đọc sâu bổ sung về MVCC, `VACUUM`, buffer cache, locking | W07–W09 (đọc thêm) |
| **PgBouncer Documentation** | https://www.pgbouncer.org/ | Hiểu Session vs Transaction Pooling và cấu hình kết nối cho Node.js/Lambda | W10 |

---

## 4. System Design & Cloud Architecture

| Tài nguyên | Link / Truy cập | Mục đích | Tuần sử dụng |
|---|---|---|---|
| **Excalidraw** | https://excalidraw.com/ | Công cụ vẽ sơ đồ System Design nhẹ, nhanh — giống hệt môi trường phỏng vấn remote thật | W01–W36+ |
| ***System Design Interview – An Insider's Guide* (Vol. 1 & Vol. 2)** — Alex Xu | Sách in / ByteByteGo | Tham khảo khung trình bày và các bài thiết kế kinh điển (Rate Limiter, URL Shortener, Notification, Chat, Payment, Metrics) | W13–W24 |
| **Hello Interview** | https://www.hellointerview.com/ `(cần kiểm tra danh sách bài miễn phí/trả phí hiện tại)` | Khung Delivery Framework & góc nhìn chấm điểm Senior/Staff cho System Design | W13–W32 |
| **AWS Architecture Center** | https://aws.amazon.com/architecture/ | Tham chiếu mẫu kiến trúc Multi-AZ, Serverless/ECS, VPC & Reliability trên AWS | W11, W23 |
| **ByteByteGo** | https://bytebytego.com/ `(cần kiểm tra nội dung miễn phí hiện có)` | Sơ đồ trực quan ôn nhanh các building blocks | W01–W24 (tham khảo) |

---

## 5. Production AI Engineering & Project Chủ nhật (`RunbookOps AI`)

| Tài nguyên | Link / Truy cập | Mục đích | Tuần sử dụng |
|---|---|---|---|
| **pgvector** | https://github.com/pgvector/pgvector | Extension lưu vector & đánh chỉ mục HNSW / IVFFlat trực tiếp trên PostgreSQL | W01, W10, W14–W16 |
| **Anthropic Documentation** | https://docs.anthropic.com/ | API Messages, Structured Outputs, Prompt Engineering, Tool Use, Rate Limits & Error Handling | W04–W24 |
| **OpenAI Platform Documentation** | https://platform.openai.com/docs | Embeddings API, Responses/Chat API, Structured Outputs & làm Provider dự phòng (Fallback) | W04–W24 |
| ***AI Engineering: Building Applications with Foundation Models*** — Chip Huyen (O'Reilly, 2025) | Sách in / Ebook O'Reilly `(cần kiểm tra mục lục chi tiết theo bản phát hành)` | Tư duy hệ thống cho RAG, Evaluation, Guardrails, Caching, Routing & Latency/Cost optimization | W13–W24 |
| **OpenTelemetry Documentation (JS/Node)** | https://opentelemetry.io/docs/ | Distributed tracing chuẩn công nghiệp cho backend TypeScript & pipeline RAG | W19–W24 |
| **Langfuse** | https://github.com/langfuse/langfuse | Open-source LLM observability (tracing từng bước RAG, chi phí, prompt versioning, evaluation), tự host được bằng Docker | W19–W24 |
| **Promptfoo** *(tuỳ chọn so sánh với eval harness tự viết)* | https://github.com/promptfoo/promptfoo `(cần kiểm tra phiên bản mới nhất)` | Công cụ đánh giá prompt/RAG & red-teaming prompt injection trong CI | W18, W22 |
| **Prometheus & Grafana Docs** | https://prometheus.io/docs/ · https://grafana.com/docs/ | Theo dõi RED metrics, LLM latency/cost/fallback rate và giả lập Alertmanager webhook | W07–W08, W23–W24 |
| **k6 (Grafana)** | https://grafana.com/docs/k6/latest/ | Load testing bằng JS/TS để đo p50/p95/p99 latency & cost dưới tải thật | W21, W23 |

---

## 6. Phỏng vấn, CV & Tìm việc Remote Nước ngoài (GĐ 3–4)

| Tài nguyên | Link / Truy cập | Mục đích | Tuần sử dụng |
|---|---|---|---|
| **Tech Interview Handbook** | https://www.techinterviewhandbook.org/ | Hướng dẫn viết CV kỹ sư phần mềm, Behavioral STAR, câu hỏi hỏi ngược interviewer & đàm phán lương | W25–W36 |
| **Levels.fyi** | https://www.levels.fyi/ | Tra cứu mặt bằng lương Senior Backend / Platform Engineer tại các công ty remote/quốc tế | W34–W36 |
| **Kênh ứng tuyển Remote** | LinkedIn · Wellfound (https://wellfound.com/) · YC Work at a Startup (https://www.workatastartup.com/) · Hacker News "Who is hiring?" · Otta / Welcome to the Jungle `(cần kiểm tra tên miền hiện tại)` | Xây danh sách Tier 1 ("luyện tay") và Tier 2 (mục tiêu) | W32–W36+ |

---

## 7. Môi trường Local cần chuẩn bị sẵn

- **Runtime & Ngôn ngữ:** Node.js 22+, `pnpm` hoặc `npm`, TypeScript, `tsx`, `vitest`.
- **Container & Database:** Docker & Docker Compose chạy Postgres 16+ (image `pgvector/pgvector:pg16`), Redis, Prometheus, Grafana, Langfuse.
- **Database Client:** `psql` CLI (bắt buộc cho các bài lab Transaction/Locking 2 terminal song song) + DBeaver/DataGrip tuỳ thích.
- **AI Coding Assistant:** Claude Code — **chỉ dùng** cho Project Chủ nhật & review tài liệu/CV; **không dùng** khi giải DSA Thứ 2/Thứ 4.
