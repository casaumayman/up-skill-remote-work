# Syllabus Toàn Khoá — Senior Backend / Platform Engineer (AI-Focused)

- **Ngày bắt đầu:** Thứ 2, `07/12/2026`
- **Thời lượng cốt lõi:** 36 tuần (9 tháng, chia thành 9 block × 4 tuần) + Chu kỳ ứng tuyển lặp lại Tháng 10–12 (W37–W48) đến khi chốt offer.
- **Định dạng mã buổi:** `P<Giai đoạn>-W<Tuần>-D<Ngày>` (VD: `P1-W01-D1` là Thứ 2 Tuần 1 Giai đoạn 1; `D5` là Thứ 6 nghỉ).
- **Mục tiêu DSA Giai đoạn 1:** ~70 bài cốt lõi trong NeetCode 150 bằng TypeScript (gồm 2 bài chính/buổi + 1 bài mở rộng ở các tuần cơ bản + 9 bài chưa gặp trong 3 kỳ Checkpoint).
- **Project AI xuyên suốt (Chủ nhật):** **RunbookOps AI** — *AI Engineering Runbook & Incident Assistant* (TypeScript + Postgres/`pgvector` + RAG + Eval + Tracing + Cost Tracking + Multi-Provider Fallback + Prometheus/Grafana).

---

## Tổng quan 4 Giai đoạn

| Giai đoạn | Thời gian | Tuần | Trọng tâm Kỹ thuật | Trọng tâm Tiếng Anh | Điều kiện qua giai đoạn (Exit Criteria) |
|---|---|---|---|---|---|
| **1. Nền tảng** | `07/12/2026` – `28/02/2027` (Tháng 1–3) | W01–W12 | NeetCode 150 (~70 bài TS); DDIA Phần I (Ch.1–4); Postgres sâu (Index, `EXPLAIN`, MVCC, Isolation, Locking, PgBouncer); System Design nền tảng; Backend nền cho Project AI | Xây thói quen nói hằng ngày 30' với Gemini Live; sửa lỗi phát âm/ngữ pháp cốt lõi; giải thích Feynman 3' trôi chảy | Giải được 2/3 bài DSA chưa gặp đúng hạn; giải thích 1 chủ đề Backend/SD trong 5' đạt trung bình ≥ 3.2/5; chạy được MVP Project AI trên Docker |
| **2. System Design + AI Production** | `01/03/2027` – `23/05/2027` (Tháng 4–6) | W13–W24 | 12 bài System Design kinh điển; DDIA Phần II–III (Ch.5–12); AI Production (Hybrid RAG, Eval CI, OTel/Langfuse Tracing, Cost Guardrails, Fallback); DSA duy trì 1 buổi/tuần | Tự trình bày System Design 45' hoàn toàn bằng tiếng Anh; trả lời câu hỏi trade-off & deep-dive tự nhiên | Trình bày đủ 7 bước System Design không ngắt quãng đạt ≥ 3.8/5; Project AI chạy production-ready có Eval CI, Tracing, Cost dashboard, Fallback & load test report |
| **3. Phỏng vấn** | `24/05/2027` – `18/07/2027` (Tháng 7–8) | W25–W32 | 8 câu chuyện STAR từ kinh nghiệm thật; Mock interview hằng tuần đủ 3 vòng (Coding, System Design, Behavioral); Bảo vệ kiến trúc AI & Live debugging; Hoàn thiện Portfolio & 2 bài viết kỹ thuật | Phản xạ tự tin dưới áp lực thời gian; kể chuyện STAR rõ tác động; hỏi ngược interviewer sắc sảo | Đạt ≥ 4.0/5 ở cả 3 vòng Mock (Coding, SD, Behavioral); hoàn tất 8 STAR stories + README/ADR/demo video 5' tiếng Anh cho Project AI |
| **4. Ứng tuyển** | `19/07/2027` – `15/08/2027`+ (Tháng 9–12) | W33–W36+ | CV tiếng Anh có số liệu tác động; LinkedIn & Warm Outreach; Apply Batch 1 ("luyện tay") → Batch 2 (công ty mục tiêu); Đàm phán lương & hợp đồng remote | Pitch 2 phút ấn tượng; giao tiếp tự nhiên vòng Recruiter, Hiring Manager, Bar-Raiser & Negotiation | Tỉ lệ qua vòng sàng lọc ổn định; điều chỉnh kịp thời sau mỗi vòng thực tế; đạt ít nhất 1 offer Senior Backend/Platform remote đạt mục tiêu thu nhập |

---

## GIAI ĐOẠN 1: NỀN TẢNG (Tháng 1–3 | W01–W12 | `07/12/2026` – `28/02/2027`)

> **Nhịp tuần Giai đoạn 1:** D1 (Thứ 2) DSA · D2 (Thứ 3) Backend (DDIA P1 + Postgres) · D3 (Thứ 4) DSA · D4 (Thứ 5) System Design Foundations · D5 (Thứ 6) Nghỉ/Podcast · D6 (Thứ 7) Mock + Review · D7 (Chủ nhật) Project AI Foundation.

### Tháng 1 (`07/12/2026` – `03/01/2027`) — Arrays, Pointers, Sliding Window, Stack · DDIA Ch.1–3 · Postgres Indexes

#### Tuần 01 (`07/12/2026` – `13/12/2026`) — Khởi động & Hash Maps / Storage Basics
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W01-D1` | `07/12/2026` | Thứ 2 | **DSA — Arrays & Hashing (1):** Contains Duplicate, Valid Anagram, Two Sum *(Hash Map / Frequency Count)* | Self-introduction (Senior Dev background) & Hash Map time-space trade-off |
| `P1-W01-D2` | `08/12/2026` | Thứ 3 | **Backend — DDIA Ch.1:** Reliability, Scalability, Maintainability (p50/p95/p99 latency) + Setup Docker Postgres 16 & `pg_stat_statements` | Giải thích Hash Map & Two Sum (ôn buổi D1) |
| `P1-W01-D3` | `09/12/2026` | Thứ 4 | **DSA — Arrays & Hashing (2):** Group Anagrams, Top K Frequent Elements *(+ mở rộng: Product of Array Except Self)* | Giải thích Scalability, tail latency (p99) & bottlenecks (ôn buổi D2) |
| `P1-W01-D4` | `10/12/2026` | Thứ 5 | **System Design Foundations:** Networking (DNS, HTTP/2, TLS), Load Balancing (L4 vs L7) & Reverse Proxy + Giới thiệu khung 7 bước | Giải thích Bucket Sort / Hash grouping trong Top K Frequent (ôn buổi D3) |
| `P1-W01-D6` | `12/12/2026` | Thứ 7 | **Mock #1 (Behavioral):** Career story, "Tell me about yourself" & 1 dự án backend tự hào nhất + **Weekly Review W01** | Mock Interviewer 45' (chấm 4 tiêu chí) |
| `P1-W01-D7` | `13/12/2026` | CN | **AI Project — M01:** Khởi tạo repo `runbookops-ai` (TypeScript, Fastify, Zod, Vitest), Docker Compose (Postgres 16 + `pgvector` + Prometheus), viết ADR-001 bằng tiếng Anh | Design Decision Notes (tiếng Anh) |

#### Tuần 02 (`14/12/2026` – `20/12/2026`) — Two Pointers · DDIA Ch.2 · Caching
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W02-D1` | `14/12/2026` | Thứ 2 | **DSA — Hashing (3) & Two Pointers (1):** Longest Consecutive Sequence, Valid Palindrome, Two Sum II | Giải thích L4 vs L7 Load Balancer & Health Checks (ôn W01-D4) |
| `P1-W02-D2` | `15/12/2026` | Thứ 3 | **Backend — DDIA Ch.2:** Relational vs Document vs Graph Data Models + Lab Postgres JSONB vs Normalized tables | Giải thích Two Pointers pattern & vì sao giảm O(n²) xuống O(n) |
| `P1-W02-D3` | `16/12/2026` | Thứ 4 | **DSA — Two Pointers (2):** 3Sum, Container With Most Water *(xử lý duplicate & greedy pointer move)* | Khi nào chọn Relational vs Document/JSONB trong Postgres (ôn D2) |
| `P1-W02-D4` | `17/12/2026` | Thứ 5 | **System Design Foundations:** Caching (Cache-Aside, Write-Through, Write-Behind, Eviction, Cache Stampede, Redis) | Trình bày cách tránh trùng lặp & tối ưu trong 3Sum |
| `P1-W02-D6` | `19/12/2026` | Thứ 7 | **Mock #2 (System Design Mini):** Thảo luận chiến lược Cache cho Read-Heavy API + **Weekly Review W02** | Mock Interviewer 45' |
| `P1-W02-D7` | `20/12/2026` | CN | **AI Project — M02:** Thiết kế Postgres schema (`runbooks`, `runbook_chunks`, `incidents`), xây REST API `POST/GET /runbooks` + structured logging (Pino) | Design Decision Notes (Schema & Validation) |

#### Tuần 03 (`21/12/2026` – `27/12/2026`) — Sliding Window · DDIA Ch.3 & B-Tree · DB Scaling
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W03-D1` | `21/12/2026` | Thứ 2 | **DSA — Sliding Window (1):** Best Time to Buy and Sell Stock, Longest Substring Without Repeating Characters | Giải thích Cache-Aside vs Write-Through & cách chống Cache Stampede |
| `P1-W03-D2` | `22/12/2026` | Thứ 3 | **Backend — DDIA Ch.3:** Storage & Retrieval (LSM-Trees, SSTables vs B-Trees, WAL) + Lab tạo bảng 1 triệu dòng & đo B-Tree index trên Postgres Docker | Giải thích Sliding Window pattern (expand/shrink invariant) |
| `P1-W03-D3` | `23/12/2026` | Thứ 4 | **DSA — Sliding Window (2):** Longest Repeating Character Replacement, Permutation in String *(+ mở rộng: Minimum Window Substring)* | So sánh B-Tree vs LSM-Tree & vai trò của Write-Ahead Log (WAL) |
| `P1-W03-D4` | `24/12/2026` | Thứ 5 | **System Design Foundations:** Database Scaling — Read Replicas, Replication Lag, Vertical vs Horizontal Sharding, Consistent Hashing cơ bản | Giải thích vì sao Frequency Map giúp Sliding Window đạt O(n) |
| `P1-W03-D6` | `26/12/2026` | Thứ 7 | **Mock #3 (Behavioral):** Debug sự cố khó / Technical Ownership + **Weekly Review W03** | Mock Interviewer 45' |
| `P1-W03-D7` | `27/12/2026` | CN | **AI Project — M03:** Markdown Runbook Parser, deterministic text chunker (token/heading budget) & idempotent ingestion bằng `content_hash` | Design Decision Notes (Chunking & Idempotency) |

#### Tuần 04 (`28/12/2026` – `03/01/2027`) — Stack · Postgres Indexes & EXPLAIN · Message Queues · **Checkpoint Tháng 1**
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W04-D1` | `28/12/2026` | Thứ 2 | **DSA — Stack (1):** Valid Parentheses, Min Stack, Evaluate Reverse Polish Notation | Giải thích Read Replicas, Replication Lag & Trade-off của Sharding |
| `P1-W04-D2` | `29/12/2026` | Thứ 3 | **Backend — Postgres Indexes & `EXPLAIN` (1):** Composite (leftmost prefix), Partial, Covering (`INCLUDE`), GIN trên JSONB + đọc `EXPLAIN (ANALYZE, BUFFERS)` | Giải thích cách thiết kế Min Stack đạt O(1) cho `getMin()` |
| `P1-W04-D3` | `30/12/2026` | Thứ 4 | **DSA — Stack (2 — Monotonic Stack):** Daily Temperatures, Car Fleet | Giải thích Composite Index, Index-Only Scan & cách đọc `EXPLAIN ANALYZE` |
| `P1-W04-D4` | `31/12/2026` | Thứ 5 | **System Design Foundations:** Async Processing, Message Queues (SQS/Kafka/BullMQ), Backpressure, Retries & Dead Letter Queues (DLQ) | Giải thích Monotonic Stack & bài toán "Next Greater Element" |
| `P1-W04-D6` | `02/01/2027` | Thứ 7 | **Checkpoint Tháng 1 (Phần 1):** Speaking 5 phút (chủ đề ngẫu nhiên Tháng 1 với Gemini Live, chấm 4 tiêu chí) + **Monthly Review Tháng 1** | Speaking 5' Assessment + Review |
| `P1-W04-D7` | `03/01/2027` | CN | **AI Project — M04:** LLM Provider Interface (OpenAI/Anthropic adapter, timeout, exponential backoff retry) + **Checkpoint Tháng 1 (Phần 2: 3 bài DSA chưa làm + 10 câu tự luận)** | Design Decision Notes + Checkpoint Assessment |

---

### Tháng 2 (`04/01/2027` – `31/01/2027`) — Binary Search, Linked List, Trees · DDIA Ch.4 · Postgres Planner, MVCC & Isolation

#### Tuần 05 (`04/01/2027` – `10/01/2027`) — Binary Search · DDIA Ch.4 · API Design
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W05-D1` | `04/01/2027` | Thứ 2 | **DSA — Binary Search (1):** Binary Search, Search a 2D Matrix, Koko Eating Bananas *(Binary Search on Answer)* | Giải thích Message Queue, Backpressure & Dead Letter Queue |
| `P1-W05-D2` | `05/01/2027` | Thứ 3 | **Backend — DDIA Ch.4:** Encoding & Schema Evolution (JSON, Protobuf, Backward/Forward Compatibility) + Lab Zero-Downtime Postgres Migration (Expand-Contract) | Giải thích Binary Search trên không gian kết quả (Koko Eating Bananas) |
| `P1-W05-D3` | `06/01/2027` | Thứ 4 | **DSA — Binary Search (2):** Find Minimum in Rotated Sorted Array, Search in Rotated Sorted Array *(+ mở rộng: Time Based Key-Value Store)* | Giải thích Backward/Forward Compatibility & Expand-Contract Migration |
| `P1-W05-D4` | `07/01/2027` | Thứ 5 | **System Design Foundations:** API Design (REST vs gRPC), Cursor vs Offset Pagination, Idempotency Keys | Giải thích cách tìm pivot & thu hẹp nửa mảng trong Rotated Sorted Array |
| `P1-W05-D6` | `09/01/2027` | Thứ 7 | **Mock #5 (Behavioral):** Architecture Trade-off & Technical Decision-Making + **Weekly Review W05** | Mock Interviewer 45' |
| `P1-W05-D7` | `10/01/2027` | CN | **AI Project — M05:** Bảng `llm_usage_logs` trên Postgres + Cost Accounting Middleware (tính input/output tokens & chi phí USD theo model pricing table) | Design Decision Notes (Cost Attribution) |

#### Tuần 06 (`11/01/2027` – `17/01/2027`) — Linked List · Postgres Query Planner · Rate Limiting
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W06-D1` | `11/01/2027` | Thứ 2 | **DSA — Linked List (1):** Reverse Linked List, Merge Two Sorted Lists, Linked List Cycle *(Fast & Slow Pointers)* | So sánh Offset vs Cursor Pagination & giải thích Idempotency Key |
| `P1-W06-D2` | `12/01/2027` | Thứ 3 | **Backend — Postgres Query Planner sâu:** Seq vs Index vs Bitmap Scan; Nested Loop vs Hash Join vs Merge Join; Statistics (`ANALYZE`, `pg_stats`) | Giải thích Floyd's Cycle Detection (Fast & Slow Pointers) |
| `P1-W06-D3` | `13/01/2027` | Thứ 4 | **DSA — Linked List (2):** Reorder List, Remove Nth Node From End of List *(+ mở rộng: Copy List with Random Pointer)* | Khi nào Postgres chọn Seq Scan thay vì Index Scan & so sánh 3 thuật toán Join |
| `P1-W06-D4` | `14/01/2027` | Thứ 5 | **System Design Foundations:** Rate Limiting Algorithms (Token Bucket, Leaky Bucket, Sliding Window Log/Counter) & Distributed Rate Limiting với Redis | Giải thích cách ghép 3 kỹ thuật (find mid, reverse, merge) trong Reorder List |
| `P1-W06-D6` | `16/01/2027` | Thứ 7 | **Mock #6 (System Design Mini):** Thiết kế Webhook Receiver có Idempotency & Rate Limit + **Weekly Review W06** | Mock Interviewer 45' |
| `P1-W06-D7` | `17/01/2027` | CN | **AI Project — M06:** Multi-Provider LLM Fallback (Primary → Secondary model/provider) + In-memory Circuit Breaker + Unit tests giả lập lỗi 429/5xx | Design Decision Notes (Resilience & Fallback) |

#### Tuần 07 (`18/01/2027` – `24/01/2027`) — LRU Cache & Trees (1) · Postgres MVCC & VACUUM · Observability
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W07-D1` | `18/01/2027` | Thứ 2 | **DSA — Data Structure Design:** LRU Cache *(Hash Map + Doubly Linked List — đạt O(1) `get`/`put`)* | So sánh Token Bucket vs Sliding Window trong Rate Limiting |
| `P1-W07-D2` | `19/01/2027` | Thứ 3 | **Backend — Postgres MVCC & VACUUM:** Tuple versions (`xmin`/`xmax`), Dead tuples, Table/Index Bloat, `AUTOVACUUM` & Transaction ID Wraparound (lab tạo bloat & đo bằng `pgstattuple`) | Giải thích kiến trúc LRU Cache & vì sao cần cả Hash Map lẫn Doubly Linked List |
| `P1-W07-D3` | `20/01/2027` | Thứ 4 | **DSA — Trees (1 — DFS Recursion):** Invert Binary Tree, Maximum Depth, Diameter of Binary Tree, Same Tree | Giải thích Postgres MVCC & lý do `UPDATE` sinh dead tuples cần `VACUUM` |
| `P1-W07-D4` | `21/01/2027` | Thứ 5 | **System Design Foundations:** Observability & SRE — Logs, Metrics, Traces, RED/USE Methods, SLIs/SLOs/Error Budgets | Giải thích tư duy Bottom-Up DFS trong bài Diameter of Binary Tree |
| `P1-W07-D6` | `23/01/2027` | Thứ 7 | **Mock #7 (Behavioral):** Xử lý bất đồng kỹ thuật với đồng nghiệp / PM + **Weekly Review W07** | Mock Interviewer 45' |
| `P1-W07-D7` | `24/01/2027` | CN | **AI Project — M07:** Xuất Prometheus metrics (`http_duration`, `llm_latency`, `llm_tokens_total`, `llm_cost_usd`, `llm_fallback_total`) + Grafana Dashboard v1 | Design Decision Notes (AI Observability Metrics) |

#### Tuần 08 (`25/01/2027` – `31/01/2027`) — Trees (2–3) · Postgres Isolation Levels · Consistency · **Checkpoint Tháng 2**
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W08-D1` | `25/01/2027` | Thứ 2 | **DSA — Trees (2 — BFS & BST):** Lowest Common Ancestor of a BST, Binary Tree Level Order Traversal, Binary Tree Right Side View | Giải thích khác biệt giữa SLI, SLO, SLA và Error Budget |
| `P1-W08-D2` | `26/01/2027` | Thứ 3 | **Backend — Postgres Isolation Levels:** Read Committed, Repeatable Read, Serializable; Non-repeatable Read, Phantom Read & Write Skew *(lab 2 phiên `psql` song song tái hiện Write Skew)* | So sánh BFS vs DFS trên cây nhị phân & ứng dụng của mỗi loại |
| `P1-W08-D3` | `27/01/2027` | Thứ 4 | **DSA — Trees (3 — BST Validation & Traversal):** Validate Binary Search Tree, Kth Smallest Element in a BST *(+ mở rộng: Construct Binary Tree from Preorder & Inorder)* | Giải thích hiện tượng Write Skew & cách Postgres Serializable (SSI) ngăn chặn |
| `P1-W08-D4` | `28/01/2027` | Thứ 5 | **System Design Foundations:** Distributed Consistency — CAP/PACELC, Strong vs Eventual Consistency, Distributed Locks & Fencing Tokens | Giải thích vì sao Validate BST cần truyền khoảng `(min, max)` thay vì chỉ so node con |
| `P1-W08-D6` | `30/01/2027` | Thứ 7 | **Checkpoint Tháng 2 (Phần 1):** Speaking 5 phút (chủ đề ngẫu nhiên Tháng 2, chấm 4 tiêu chí) + **Monthly Review Tháng 2** | Speaking 5' Assessment + Review |
| `P1-W08-D7` | `31/01/2027` | CN | **AI Project — M08:** Endpoint nhận webhook từ Alertmanager (`POST /webhooks/alertmanager`), lưu incident context + **Checkpoint Tháng 2 (Phần 2: 3 bài DSA chưa làm + 10 câu tự luận)** | Design Decision Notes + Checkpoint Assessment |

---

### Tháng 3 (`01/02/2027` – `28/02/2027`) — Tries, Heap, Backtracking, Graphs, DP · Postgres Locking, PgBouncer, Partitioning

> **Ghi chú linh hoạt dịp Tết Nguyên Đán (02/2027):** Nếu trùng lịch nghỉ Tết, bạn có thể áp dụng phiên bản rút gọn 45' hoặc tạm dừng 1 tuần và ghi chú ngày dời vào [tracker/progress.md](tracker/progress.md).

#### Tuần 09 (`01/02/2027` – `07/02/2027`) — Tries & Heap · Postgres Locking · Service Resilience
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W09-D1` | `01/02/2027` | Thứ 2 | **DSA — Tries & Heap (1):** Implement Trie (Prefix Tree), Kth Largest Element in a Stream, K Closest Points to Origin | Giải thích CAP/PACELC & vai trò của Fencing Token khi dùng Distributed Lock |
| `P1-W09-D2` | `02/02/2027` | Thứ 3 | **Backend — Postgres Locking sâu:** Row-level locks, `SELECT ... FOR UPDATE`, `SKIP LOCKED` (xây hàng đợi job bằng Postgres), Advisory Locks & Deadlock diagnosis (`pg_locks`) | Giải thích cơ chế Min-Heap / Max-Heap & vì sao tìm Top-K đạt O(n log k) |
| `P1-W09-D3` | `03/02/2027` | Thứ 4 | **DSA — Heap (2):** Kth Largest Element in an Array, Task Scheduler *(+ mở rộng: Find Median from Data Stream)* | Giải thích `SELECT ... FOR UPDATE SKIP LOCKED` & cách tránh Deadlock trong Postgres |
| `P1-W09-D4` | `04/02/2027` | Thứ 5 | **System Design Foundations:** Service Resilience — Timeouts, Retries with Exponential Backoff & Jitter, Circuit Breaker, Bulkhead, Graceful Degradation | Giải thích Greedy + Max-Heap trong bài Task Scheduler |
| `P1-W09-D6` | `06/02/2027` | Thứ 7 | **Mock #9 (Behavioral):** Nâng năng suất team / Tooling & Mentorship (khai thác kinh nghiệm tự viết Claude Code skills) + **Weekly Review W09** | Mock Interviewer 45' |
| `P1-W09-D7` | `07/02/2027` | CN | **AI Project — M09:** Xây Async Embedding Worker ngay trên Postgres bằng `FOR UPDATE SKIP LOCKED` (retry, visibility timeout, DLQ status) | Design Decision Notes (Postgres Queue vs External Broker) |

#### Tuần 10 (`08/02/2027` – `14/02/2027`) — Backtracking & Graphs (1) · PgBouncer · Architecture Patterns
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W10-D1` | `08/02/2027` | Thứ 2 | **DSA — Backtracking:** Subsets, Combination Sum, Permutations *(+ mở rộng: Word Search)* | Giải thích Retry Storm & vì sao cần Jitter + Circuit Breaker |
| `P1-W10-D2` | `09/02/2027` | Thứ 3 | **Backend — Connection Pooling:** Kiến trúc process-per-connection của Postgres, PgBouncer (Session vs Transaction Pooling), tác động lên Prepared Statements & Lambda/Serverless | Giải thích khung tư duy Backtracking (choose → explore → unchoose) |
| `P1-W10-D3` | `10/02/2027` | Thứ 4 | **DSA — Graphs (1 — Grid DFS/BFS):** Number of Islands, Clone Graph, Max Area of Island | Giải thích PgBouncer Transaction Pooling & vì sao Serverless/Lambda cần connection pooler |
| `P1-W10-D4` | `11/02/2027` | Thứ 5 | **System Design Foundations:** Modular Monolith vs Microservices, Transactional Outbox Pattern & Saga Pattern | Giải thích cách duyệt đồ thị tránh vòng lặp vô hạn (visited set) trong Clone Graph |
| `P1-W10-D6` | `13/02/2027` | Thứ 7 | **Mock #10 (System Design Mini):** Transactional Outbox & Reliable Event Publishing + **Weekly Review W10** | Mock Interviewer 45' |
| `P1-W10-D7` | `14/02/2027` | CN | **AI Project — M10:** Tích hợp Embeddings API + lưu vector vào `pgvector` + API tìm kiếm cosine similarity cơ bản | Design Decision Notes (Embedding Model & Vector Storage) |

#### Tuần 11 (`15/02/2027` – `21/02/2027`) — Graphs (2–3) & Intervals · Postgres Partitioning · AWS/Security
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W11-D1` | `15/02/2027` | Thứ 2 | **DSA — Graphs (2 — Multi-source BFS & Topo Sort):** Pacific Atlantic Water Flow, Rotting Oranges, Course Schedule | Giải thích Transactional Outbox Pattern & vì sao giải quyết bài toán Dual-Write |
| `P1-W11-D2` | `16/02/2027` | Thứ 3 | **Backend — Postgres Partitioning:** Declarative Partitioning (Range/List/Hash), Partition Pruning, chiến lược lưu trữ log/metrics & data retention | Giải thích Topological Sort (Kahn's Algorithm / Cycle Detection) trong Course Schedule |
| `P1-W11-D3` | `17/02/2027` | Thứ 4 | **DSA — Graphs (3 — Dijkstra) & Intervals:** Course Schedule II, Network Delay Time, Merge Intervals *(+ mở rộng: Insert Interval, Non-overlapping Intervals)* | Khi nào nên Partition bảng Postgres & cơ chế Partition Pruning |
| `P1-W11-D4` | `18/02/2027` | Thứ 5 | **System Design Foundations:** Cloud & Security Essentials (AWS VPC, Subnets, IAM Least Privilege, Secrets, Multi-AZ vs Multi-Region Failover) | Giải thích thuật toán Dijkstra (Min-Heap) trong Network Delay Time |
| `P1-W11-D6` | `20/02/2027` | Thứ 7 | **Mock #11 (Behavioral):** Làm việc trong yêu cầu mơ hồ & chủ động chốt giải pháp + **Weekly Review W11** | Mock Interviewer 45' |
| `P1-W11-D7` | `21/02/2027` | CN | **AI Project — M11:** End-to-End MVP Triage Flow (`POST /incidents/:id/analyze` → retrieve top-K chunks → prompt có cấu trúc → trả JSON + lưu trace/cost vào DB) | Design Decision Notes (Structured Output & Prompt Contract) |

#### Tuần 12 (`22/02/2027` – `28/02/2027`) — Dynamic Programming · Postgres Playbook · **Checkpoint Tháng 3 (Tổng kết GĐ 1)**
| Mã buổi | Ngày | Thứ | Chủ đề chính | Chủ đề Speaking (Feynman 3') |
|---|---|---|---|---|
| `P1-W12-D1` | `22/02/2027` | Thứ 2 | **DSA — 1D DP & Greedy:** Climbing Stairs, House Robber, Coin Change *(+ mở rộng: Maximum Subarray, Jump Game)* | So sánh Multi-AZ vs Multi-Region failover (RPO/RTO trade-offs) |
| `P1-W12-D2` | `23/02/2027` | Thứ 3 | **Backend — Postgres Troubleshooting Playbook:** Quy trình chuẩn Senior chẩn đoán query chậm (`pg_stat_statements` → `EXPLAIN (ANALYZE, BUFFERS)` → Index/Lock/Bloat fix) | Giải thích tư duy Dynamic Programming (state, transition, base case) qua Coin Change |
| `P1-W12-D3` | `24/02/2027` | Thứ 4 | **DSA — 1D/2D DP:** Longest Increasing Subsequence, Word Break, Unique Paths *(+ mở rộng: Longest Common Subsequence)* | Trình bày quy trình 4 bước debug một endpoint bị chậm đột ngột do Postgres |
| `P1-W12-D4` | `25/02/2027` | Thứ 5 | **System Design Bridge (45' Warmup):** Thiết kế Pastebin / Config Service đơn giản theo đủ khung 7 bước bằng tiếng Anh (bước đệm sang GĐ 2) | Full 45' System Design tiếng Anh lần đầu |
| `P1-W12-D6` | `27/02/2027` | Thứ 7 | **Checkpoint Tháng 3 — Tổng kết Giai đoạn 1 (Phần 1):** Speaking 5 phút + Đánh giá điều kiện sang Giai đoạn 2 | Speaking 5' Assessment + Phase 1 Gate Review |
| `P1-W12-D7` | `28/02/2027` | CN | **AI Project — M12:** Chạy demo trọn vẹn MVP trên Docker, viết `ARCHITECTURE-v1.md` (tiếng Anh) + **Checkpoint Tháng 3 (Phần 2: 3 bài DSA chưa làm + 10 câu tự luận)** | MVP Demo & Checkpoint Assessment |

---

## GIAI ĐOẠN 2: SYSTEM DESIGN + PRODUCTION AI (Tháng 4–6 | W13–W24 | `01/03/2027` – `23/05/2027`)

> **Nhịp tuần Giai đoạn 2:** D1 (Thứ 2) **DSA duy trì 1 buổi/tuần** (Timed Medium/Hard) · D2 (Thứ 3) **DDIA Phần II–III & Production Backend** · D3 (Thứ 4) **AI Systems Engineering chuyên sâu** · D4 (Thứ 5) **1 bài System Design kinh điển / tuần (45' tiếng Anh)** · D6 (Thứ 7) Mock SD/Behavioral + Review · D7 (Chủ nhật) **Xây full Production AI (RAG, Eval, Tracing, Cost, Fallback)**.

### Tháng 4 (`01/03/2027` – `28/03/2027`) — DDIA Ch.5–8 · Hybrid RAG & `pgvector` HNSW · System Design #1–#4

| Tuần & Ngày | D1 (Thứ 2) — DSA (1 buổi/tuần) | D2 (Thứ 3) — DDIA P2 & Backend | D3 (Thứ 4) — AI Systems Engineering | D4 (Thứ 5) — System Design Kinh điển (45' EN) | D6 (Thứ 7) — Mock & Review | D7 (CN) — AI Project Production |
|---|---|---|---|---|---|---|
| **W13**<br>`01/03 – 07/03` | Timed Review (45'): Hash Map & Sliding Window (2 Mediums) | **DDIA Ch.5:** Replication (Leader-Follower, Multi-Leader, Leaderless, Read-your-writes) | Chunking Strategies (Fixed, Recursive, Markdown-aware) & Metadata Filtering | **SD #1: URL Shortener & Click Analytics** (ID gen, caching, async analytics) | Mock #13 (SD Deep-Dive) + Review W13 | Heading-aware Runbook Chunker + Rich Metadata Filtering (`service`, `severity`, `env`) |
| **W14**<br>`08/03 – 14/03` | Timed Review (45'): Binary Search & Monotonic Stack | **DDIA Ch.6:** Partitioning/Sharding, Rebalancing, Hot Keys & Secondary Indexes | `pgvector` Indexing: Flat vs IVFFlat vs HNSW (Recall vs Latency vs RAM) | **SD #2: Distributed Rate Limiter** (Redis Lua, race conditions, multi-region) | Mock #14 (Behavioral) + Review W14 | Tạo `pgvector` HNSW index, viết script benchmark Recall@K & p95 latency theo `ef_search` |
| **W15**<br>`15/03 – 21/03` | Timed Review (45'): Trees & BST | **DDIA Ch.7:** Transactions Deep Dive (2PL, Snapshot Isolation, SSI, Distributed Tx) | Hybrid Search: Postgres Full-Text Search (`tsvector`/GIN) + Vector + Reciprocal Rank Fusion (RRF) | **SD #3: Notification & Alerting System** (Fan-out, priority queues, dedup, rate limit) | Mock #15 (SD Deep-Dive) + Review W15 | Implement Hybrid Search (FTS + `pgvector` + RRF) và so sánh chất lượng truy hồi với Vector-only |
| **W16**<br>`22/03 – 28/03` | Timed Review (45'): Graphs & Topological Sort | **DDIA Ch.8:** Trouble with Distributed Systems (Unreliable Networks, Clocks, Process Pauses) | Reranking, Context Window Budgeting & Citation Grounding (giảm hallucination) | **SD #4: Distributed Job Scheduler / Task Queue** (Leases, retries, idempotency, worker scaling) | **Checkpoint Tháng 4 (Phần 1)** + Monthly Review | Citation Grounding (trích dẫn đúng đoạn runbook) + Refusal Policy khi retrieval score thấp + **Checkpoint Phần 2** |

### Tháng 5 (`29/03/2027` – `25/04/2027`) — DDIA Ch.9–12 · Evals, Tracing & Cost Control · System Design #5–#8

| Tuần & Ngày | D1 (Thứ 2) — DSA (1 buổi/tuần) | D2 (Thứ 3) — DDIA P2–3 & Backend | D3 (Thứ 4) — AI Systems Engineering | D4 (Thứ 5) — System Design Kinh điển (45' EN) | D6 (Thứ 7) — Mock & Review | D7 (CN) — AI Project Production |
|---|---|---|---|---|---|---|
| **W17**<br>`29/03 – 04/04` | Timed Review (45'): Heap & Intervals | **DDIA Ch.9:** Consistency & Consensus (Linearizability, Total Order Broadcast, Raft overview) | Evaluation (1): Thiết kế Golden Dataset & Retrieval Metrics (`Recall@K`, `MRR`, `NDCG`) | **SD #5: Webhook Delivery & Event Ingestion System** (Signing, retries, tenant isolation) | Mock #17 (SD Deep-Dive) + Review W17 | Xây Golden Dataset (30–50 tình huống incident) + Automated Retrieval Eval Script (TypeScript) |
| **W18**<br>`05/04 – 11/04` | Timed Review (45'): Dynamic Programming | **DDIA Ch.10:** Batch Processing & Dataflow Systems | Evaluation (2): Generation Metrics, LLM-as-a-Judge, Faithfulness & CI Eval Gates | **SD #6: Real-Time Chat & Presence System** (WebSockets, fan-out, offline sync, ordering) | Mock #18 (Behavioral) + Review W18 | Xây LLM-as-a-Judge Eval Pipeline + Tích hợp GitHub Actions chặn PR khi chất lượng tụt |
| **W19**<br>`12/04 – 18/04` | Timed Review (45'): Graphs (Dijkstra / Union-Find) | **DDIA Ch.11:** Stream Processing (Kafka, Event Sourcing, CDC/Debezium, Exactly-Once) | LLM Observability & Tracing: OpenTelemetry spans + Langfuse self-hosted trên Docker | **SD #7: News Feed / Timeline Service** (Fan-out on write vs read, hybrid celebrity problem) | Mock #19 (SD Deep-Dive) + Review W19 | Tích hợp OpenTelemetry + Langfuse Tracing (đo riêng latency: embed → search → rerank → LLM) |
| **W20**<br>`19/04 – 25/04` | Timed Review (45'): Data Structure Design (LRU / TimeMap / Trie) | **DDIA Ch.12:** Future of Data Systems (Derived Data, End-to-End Integrity) | Cost Engineering: Token Budgets, Tiered Model Routing (nhỏ vs lớn) & Semantic Caching | **SD #8: Metrics & Monitoring Pipeline** *(Prometheus-scale TSDB, ingestion, alerting — thế mạnh của bạn)* | **Checkpoint Tháng 5 (Phần 1)** + Monthly Review | Per-tenant Cost Quota, Model Router (route query đơn giản sang model rẻ) & Semantic Cache + **Checkpoint Phần 2** |

### Tháng 6 (`26/04/2027` – `23/05/2027`) — Production Hardening, Guardrails, AWS Deploy · System Design #9–#12

| Tuần & Ngày | D1 (Thứ 2) — DSA (1 buổi/tuần) | D2 (Thứ 3) — Production Backend | D3 (Thứ 4) — AI Systems Engineering | D4 (Thứ 5) — System Design Kinh điển (45' EN) | D6 (Thứ 7) — Mock & Review | D7 (CN) — AI Project Production |
|---|---|---|---|---|---|---|
| **W21**<br>`26/04 – 02/05` | Timed Mixed (45'): 2 bài Medium bất kỳ | Load Testing với k6, Node.js Event Loop Lag & Memory Profiling | Streaming SSE, Multi-Provider Fallback, Hedged Requests & Chaos Testing | **SD #9: Distributed Key-Value Store / Cache** (Consistent hashing, quorum, hinted handoff) | Mock #21 (SD Deep-Dive) + Review W21 | Streaming SSE cho Incident Triage + Chaos Test giả lập primary LLM outage/429 kiểm chứng fallback |
| **W22**<br>`03/05 – 09/05` | Timed Mixed (45'): 2 bài Medium bất kỳ | Multi-Tenant Data Isolation, Security & Per-Tenant Quotas | AI Security & Guardrails: Prompt Injection Defense, PII Redaction & Audit Logging | **SD #10: Payment Ledger & Double-Entry Billing System** (ACID, idempotency, reconciliation) | Mock #22 (Behavioral) + Review W22 | PII Redaction middleware + Prompt Injection filter + Immutable Audit Log cho mọi LLM call |
| **W23**<br>`10/05 – 16/05` | Timed Mixed (45'): Ôn các pattern yếu nhất trong `dsa-log.md` | AWS Production Architecture (ECS Fargate vs Lambda, RDS Postgres, VPC, CloudFormation/IaC) | Safe Tool Calling / Agentic Triage (read-only tools truy vấn Prometheus/logs khi chẩn đoán) | **SD #11: Enterprise RAG & AI Search Platform** *(gắn trực tiếp với Project AI)* | Mock #23 (SD Deep-Dive) + Review W23 | Read-only Tool Calling (truy vấn Prometheus metric trong luồng triage) + Load Test bằng k6 |
| **W24**<br>`17/05 – 23/05` | Timed Assessment (45'): 2 bài Medium chưa gặp | Production Readiness Review (PRR), SLOs & Incident Postmortems | Cost / Latency / Quality Pareto Optimization cho hệ thống AI | **SD #12: Multi-Tenant LLM Gateway** *(Routing, Quotas, Caching, Fallback — bài tủ Senior AI Platform)* | **Checkpoint Tháng 6 — Tổng kết GĐ 2 (Phần 1)** + Review | Deploy bản Production Demo (AWS/Docker), hoàn thiện Grafana dashboard, báo cáo Load Test & Eval + **Checkpoint Phần 2** |

---

## GIAI ĐOẠN 3: PHỎNG VẤN (Tháng 7–8 | W25–W32 | `24/05/2027` – `18/07/2027`)

> **Nhịp tuần Giai đoạn 3:** D1 Timed Coding Mock · D2 Xây & luyện 8 câu chuyện STAR thật · D3 Bảo vệ kiến trúc AI / Postgres Q&A / Live Debugging · D4 Full System Design Mock (45' không xem note) · D6 **Mock luân phiên 3 vòng (Coding / System Design / Behavioral)** + Review · D7 Đóng gói Portfolio & viết kỹ thuật bằng tiếng Anh.

### Tháng 7 (`24/05/2027` – `20/06/2027`) — STAR Stories #1–#4 · Full Mock Loop (Vòng 1) · Portfolio Packaging

| Tuần & Ngày | D1 (Thứ 2) — Timed Coding | D2 (Thứ 3) — STAR Stories | D3 (Thứ 4) — Deep-Dive Defense | D4 (Thứ 5) — SD Full Mock (45' EN) | D6 (Thứ 7) — Mock 3 Vòng & Review | D7 (CN) — Portfolio & Content |
|---|---|---|---|---|---|---|
| **W25**<br>`24/05 – 30/05` | Coding Mock: Arrays / Sliding Window / Two Pointers | **STAR #1:** *Highest-Impact Architecture / Ownership* | Bảo vệ kiến trúc RunbookOps AI: RAG, Hybrid Search & Eval trade-offs | SD Mock: Distributed Rate Limiter / API Gateway (biến thể Multi-Region) | **Mock: Coding Interview** + Review W25 | Hoàn thiện README tiếng Anh + Sơ đồ kiến trúc + Bảng số liệu Benchmark & Eval cho Project AI |
| **W26**<br>`31/05 – 06/06` | Coding Mock: Trees & Graphs | **STAR #2:** *Production Incident / Failure & Postmortem* | Rapid-fire Q&A: Postgres Internals & DDIA (20 câu hỏi Senior) | SD Mock: Prometheus-scale Alerting & Monitoring Pipeline | **Mock: System Design** + Review W26 | Viết 3 Architecture Decision Records (ADRs) tiếng Anh (pgvector+FTS, Fallback, Eval CI) |
| **W27**<br>`07/06 – 13/06` | Coding Mock: Heap / Intervals / LRU Design | **STAR #3:** *Technical Disagreement / Influencing Without Authority* | Live Code Review & Debugging Simulation (Node/TS concurrency + SQL bug) | SD Mock: Distributed Job Queue & Transactional Outbox | **Mock: Behavioral** + Review W27 | Quay video Demo Walkthrough 5 phút bằng tiếng Anh (giới thiệu kiến trúc, Grafana, Eval & Fallback) |
| **W28**<br>`14/06 – 20/06` | Coding Mock: DP & Backtracking | **STAR #4:** *Ambiguity & Trade-off Under Tight Deadline* | Bảo vệ kiến trúc RunbookOps AI: Tracing, Cost Tracking & Fallback Failure Modes | SD Mock: Enterprise RAG Platform (multi-tenant, ACL, freshness) | **Checkpoint Tháng 7 (Mock Loop)** + Monthly Review | Viết bài blog kỹ thuật #1 (tiếng Anh): *"Building a Production RAG Assistant with Postgres, Evals & Cost Guardrails"* + **Checkpoint Phần 2** |

### Tháng 8 (`21/06/2027` – `18/07/2027`) — STAR Stories #5–#8 · Full Mock Loop (Vòng 2) · Interview Readiness Gate

| Tuần & Ngày | D1 (Thứ 2) — Timed Coding | D2 (Thứ 3) — STAR Stories | D3 (Thứ 4) — Practical & Platform | D4 (Thứ 5) — SD Full Mock (45' EN) | D6 (Thứ 7) — Mock 3 Vòng & Review | D7 (CN) — Portfolio & Readiness |
|---|---|---|---|---|---|---|
| **W29**<br>`21/06 – 27/06` | Coding Mock: 2 bài Medium chưa gặp (45' strict) | **STAR #5:** *Mentoring & Raising Team Bar (Claude Code Skills / DX)* | Practical Coding Round (TS): Implement Rate Limiter / Retry Worker + Unit Tests | SD Mock: Payment Ledger & Idempotent Billing | **Mock: Coding Interview** + Review W29 | Dọn dẹp GitHub profile, pin repo nổi bật, kiểm tra chạy 1 lệnh `docker compose up` mượt mà |
| **W30**<br>`28/06 – 04/07` | Coding Mock: 1 Medium + 1 Hard-Medium (45' strict) | **STAR #6:** *Performance / Cost Optimization (AWS, Postgres, LLM)* | DevOps/Platform Deep-Dive Q&A (Docker, CI/CD, AWS Serverless/VPC, Monitoring) | SD Mock: Multi-Tenant LLM Gateway (quotas, routing, semantic cache) | **Mock: System Design** + Review W30 | Viết bài blog kỹ thuật #2 (tiếng Anh): *"Postgres Indexing, MVCC & Concurrency Pitfalls in Production"* |
| **W31**<br>`05/07 – 11/07` | Coding Mock: Luyện pattern yếu nhất từ `dsa-log.md` | **STAR #7 & #8:** *Cross-Team Collaboration* & *Fast Ramp-up (Mobile → Backend/Platform → AI)* | Behavioral Curveballs ("Weaknesses?", "Why remote?", "Senior scope?") | SD Mock: Real-Time Event Streaming & Notification | **Mock: Behavioral** + Review W31 | Tổng hợp Story × Competency Matrix (8 câu chuyện map sang Leadership/Ownership/Conflict/Failure) |
| **W32**<br>`12/07 – 18/07` | Coding Mock: Full Timed Simulation | Hiring Manager Pitch (2' Intro + Career Narrative + 6 câu hỏi thông minh ngược lại HM) | End-to-End Senior Backend/AI Defense Dry Run | SD Mock: Đề bất ngờ Senior-level (không chuẩn bị trước) | **Checkpoint Tháng 8 — Phase 3 Gate (Back-to-Back Mock)** + Review | Lập danh sách mục tiêu: 15 công ty Tier 1 ("luyện tay") + 20 công ty Tier 2 (mục tiêu) + **Checkpoint Phần 2** |

---

## GIAI ĐOẠN 4: ỨNG TUYỂN & CHỐT OFFER (Tháng 9+ | W33–W36+ | `19/07/2027` – `15/08/2027`+)

> **Chiến lược:** Không apply công ty mơ ước ngay lập tức. Dùng **Batch 1 ("luyện tay")** để cọ xát phỏng vấn thực tế bằng tiếng Anh, tối ưu CV/pitch theo dữ liệu thật, rồi mới dồn lực vào **Batch 2 (công ty mục tiêu)**.

| Tuần & Ngày | D1 (Thứ 2) — DSA | D2 (Thứ 3) — Job Search & CV | D3 (Thứ 4) — Screening & Negotiation | D4 (Thứ 5) — SD Mock | D6 (Thứ 7) — Simulation & Pipeline | D7 (CN) — Execution & Take-Home |
|---|---|---|---|---|---|---|
| **W33**<br>`19/07 – 25/07` | DSA Sharpening (Timed 45') | **Viết CV tiếng Anh có số liệu tác động** (công thức XYZ, tối ưu ATS, 2 bản: *Senior Backend/Platform* & *Senior AI Platform*) | Recruiter Screen Simulation (Pitch 2', múi giờ, remote setup, kỳ vọng lương) | SD Mock (chủ đề cốt lõi) | Mock: Recruiter + Hiring Manager Screen & Review W33 | Rà soát & chỉnh sửa CV cuối cùng, kiểm tra tất cả link GitHub/Blog/Demo |
| **W34**<br>`26/07 – 01/08` | DSA Sharpening (Timed 45') | **Tối ưu LinkedIn & Cold Outreach / Referral Scripts** (nhắn Engineering Managers & Senior Engineers bằng tiếng Anh) | Remote Work Excellence Q&A (Async writing, RFCs, autonomy across timezones) | SD Mock (chủ đề AI/Data) | Mock: Technical Screen (Coding + Mini SD) & Review W34 | Tạo Job Pipeline Tracker + **Apply Batch 1 — "Luyện tay" (10–15 vị trí)** |
| **W35**<br>`02/08 – 08/08` | DSA Sharpening (ưu tiên dạng hay hỏi ở vòng sàng lọc) | **Phân tích Batch 1:** Tỉ lệ phản hồi CV, điểm yếu vòng Recruiter/Tech → chỉnh CV & câu trả lời | Practical Backend / Take-Home Strategy (scope, tests, README, trade-offs) | SD Mock bám sát tech stack công ty đã gọi phỏng vấn | Real-Interview Debrief / Mô phỏng vòng sắp thi + Pipeline Review | **Apply Batch 2 — Công ty mục tiêu (10–15 vị trí)** + Luyện 1 bài mini take-home 90' |
| **W36**<br>`09/08 – 15/08` | DSA Sharpening (Timed 45') | **Đánh giá Offer & Đàm phán lương Remote** (Base, Equity, EOR vs Contractor, thuế/PTO, script thương lượng tiếng Anh) | Final-Round Bar-Raiser / Executive Behavioral Mock | SD Mock (AI Platform / Distributed Systems) | **Checkpoint Tháng 9 — Pipeline & Conversion Review** | Chốt kế hoạch **Chu kỳ lặp Tháng 10–12 (W37–W48)** nếu chưa ký offer |

### Chu kỳ lặp Tháng 10–12 (W37–W48 | `16/08/2027` – `07/11/2027`)
Nếu sau Tháng 9 đang trong quy trình phỏng vấn hoặc cần thêm vòng mới, lặp lại chu kỳ 2 tuần bền vững:
- **Mỗi tuần:** 8–10 đơn ứng tuyển chất lượng (ưu tiên có referral/outreach trực tiếp) + 1 buổi DSA giữ phong độ + 1 buổi System Design bám đúng công ty + 1 buổi Debrief mọi câu hỏi phỏng vấn thật đã gặp + cập nhật `english-log.md` từ các vòng thực tế.
- **Tiêu chí dừng:** Nhận offer đạt mục tiêu thu nhập, vai trò Senior Backend/Platform (có đất dụng võ AI), môi trường làm việc remote lành mạnh.
