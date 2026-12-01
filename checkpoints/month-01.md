# Checkpoint Tháng 1 (Tuần 01–04 | Giai đoạn 1: Nền tảng)

- **Ngày thực hiện:** Thứ 7 `02/01/2027` (Phần 1: Speaking 5') & Chủ nhật `03/01/2027` (Phần 2: DSA 60' + Phần 3: Tự luận 30')
- **Phạm vi kiểm tra:** Toàn bộ nội dung Tuần 01–04 (Speaking tiếng Anh, Arrays & Hashing, Two Pointers, Sliding Window, Stack / Monotonic Stack, DDIA Ch.1–3, Postgres Indexes & `EXPLAIN`, Networking/LB, Caching, DB Scaling, Message Queues & `RunbookOps AI` M01–M04).
- **Quy tắc thi nghiêm túc:** Không mở ghi chú, không tra Google, **tắt hoàn toàn AI autocomplete / Claude Code** trong suốt thời gian làm bài. Mục tiêu không phải điểm đẹp ảo mà là **đo đúng năng lực thật để điều chỉnh Tháng 2**.

---

## PHẦN 1: SPEAKING — GIẢI THÍCH CHỦ ĐỀ BẤT KỲ TRONG 5 PHÚT (Thứ 7 `02/01/2027`)

### Cách thi
1. Chạy lệnh chọn ngẫu nhiên 1 số từ 1 đến 6 (hoặc bốc thăm): `shuf -i 1-6 -n 1`
2. Mở Gemini Live (đã lưu [templates/gemini-tutor-rules.md](../templates/gemini-tutor-rules.md)), đọc to đoạn mở đầu bên dưới (≤ 60 từ), bấm giờ **đúng 5 phút** độc thoại không nhìn tài liệu, sau đó trả lời 5 câu hỏi xoáy của Gemini Live.

### Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)
> "Today you are my Staff Engineer interviewer for my Month 1 checkpoint. I'll explain [CHỦ ĐỀ] for 5 minutes uninterrupted. Then ask five tough senior follow-ups on trade-offs and failure modes. At the end, score me 1 to 5 on Clarity, Fluency, Technical Vocabulary, and Answer Structure, plus top 3 weaknesses."

### Ngân hàng 6 chủ đề bốc thăm (Tất cả đều thuộc Tháng 1)
1. **Why p99 latency matters more than average latency & tail latency amplification** *(DDIA Ch.1)*
2. **L4 vs L7 Load Balancing, TLS termination, stateless APIs & `/healthz` vs `/readyz`** *(W01-D4)*
3. **Normalized relational columns vs PostgreSQL `JSONB` (including GIN `@>` vs `->>` pitfalls)** *(DDIA Ch.2 & W02-D2)*
4. **Caching strategies (Cache-Aside, Write-Through, Write-Behind), invalidation races & Stampede/Penetration/Avalanche** *(W02-D4)*
5. **B-Trees vs LSM-Trees, WAL crash recovery, and Composite / Partial / Covering Indexes in Postgres** *(DDIA Ch.3, W03-D2 & W04-D2)*
6. **Scaling PostgreSQL before sharding (Read Replicas, Read-your-own-writes, Sharding trade-offs) OR Task Queues (SQS) vs Event Logs (Kafka) + DLQ** *(W03-D4 / W04-D4)*

### Tiêu chí chấm điểm (1–5 cho mỗi tiêu chí)

| Tiêu chí | 1–2 (Chưa đạt) | 3 (Đạt mốc Tháng 1) | 4–5 (Vượt mục tiêu / Sẵn sàng Senior) | Điểm của bạn |
|---|---|---|---|---|
| **Clarity (Rõ ràng)** | Hay nuốt âm cuối, người nghe phải đoán từ kỹ thuật | Phát âm rõ ý chính, chỉ vấp một vài từ khó | Rõ ràng, trọng âm và âm cuối ổn định, dễ theo dõi hoàn toàn | `__/5` |
| **Fluency (Trôi chảy)** | Dừng quá lâu (> 5s) thường xuyên, dịch từ tiếng Việt sang | Nói liên tục hết 5 phút với vài khoảng ngập ngừng nhỏ | Nhịp tự nhiên, biết dùng câu đệm chuyên nghiệp khi suy nghĩ | `__/5` |
| **Technical Vocabulary** | Thiếu thuật ngữ chuẩn, diễn giải vòng vo | Dùng đúng 60–80% thuật ngữ cốt lõi của chủ đề | Dùng chuẩn xác thuật ngữ Senior + phrasing tự nhiên như bản xứ | `__/5` |
| **Answer Structure** | Nhảy ý lộn xộn, quên nêu trade-off | Có mở đầu → giải thích cơ chế → nêu ít nhất 1 trade-off | Cấu trúc sắc nét (High-level → Analogy → Internals → Trade-offs/Metrics) | `__/5` |

- **Ngưỡng đạt Tháng 1:** Trung bình ≥ **3.0/5** (và không có tiêu chí nào dưới 2.5).
- **So sánh với Mock #1 (`12/12/2026`):** `Clarity: +/-__` · `Fluency: +/-__` · `Vocab: +/-__` · `Structure: +/-__`

---

## PHẦN 2: DSA — 3 BÀI CHƯA LÀM CÙNG PATTERN (Giới hạn: 60 phút | Chủ nhật `03/01/2027`)

> **Quy tắc:** Ngôn ngữ **TypeScript**, tắt AI autocomplete, **vừa giải vừa nói to bằng tiếng Anh** như phỏng vấn thật. Ghi lại thời gian hoàn thành từng bài. Không đưa lời giải sẵn.

### Bài 1 (Giới hạn 18 phút) — Valid Sudoku (LeetCode 36 · Medium)
- **Pattern kiểm tra:** Arrays & Hashing (Tuần 01)
- **Yêu cầu:** Kiểm tra bảng Sudoku 9×9 đã điền một phần (`string[][]`, ô trống là `'.'`) có hợp lệ hay không (không trùng chữ số `1–9` trên cùng hàng, cùng cột, hoặc cùng ô vuông con 3×3).
- **Khởi tạo TypeScript:**
  ```ts
  function isValidSudoku(board: string[][]): boolean {
    // Target: single pass O(81) = O(1) time, clean Set/bitmask tracking
  }
  ```
- **Tiêu chí chấm đạt:** Pass 100% test cases trong ≤ 18 phút, tính đúng chỉ số ô 3×3 (`Math.floor(r / 3)` và `Math.floor(c / 3)`), không quét đi quét lại thừa.

### Bài 2 (Giới hạn 17 phút) — Encode and Decode Strings (NeetCode 150 / LC 271 · Medium)
- **Pattern kiểm tra:** Arrays & Hashing / String Protocol Framing (Tuần 01–02)
- **Yêu cầu:** Thiết kế 2 hàm `encode(strs: string[]): string` và `decode(s: string): string[]` sao cho `decode(encode(strs))` trả về **chính xác** mảng chuỗi gốc, kể cả khi các chuỗi chứa **bất kỳ ký tự ASCII/UTF-8 nào** (bao gồm `#`, `,`, `\n`, số `0-9`, hoặc chuỗi rỗng `""`!).
- **Khởi tạo & Local Test Harness TypeScript** *(chạy bằng `npx tsx` hoặc `vitest`, không cần LeetCode Premium)*:
  ```ts
  function encode(strs: string[]): string {
    // Hint mindset: Think like TCP / Redis RESP protocol framing (length-prefix)
    return '';
  }

  function decode(s: string): string[] {
    return [];
  }

  // Test cases tự kiểm chứng sau khi code xong:
  const cases: string[][] = [
    ['lint', 'code', 'love', 'you'],
    ['we', 'say', ':', 'yes', '!@#$%^&*()'],
    [''],
    [],
    ['4#abc', '0#', '12#hello#world'],
  ];
  for (const input of cases) {
    const output = decode(encode(input));
    console.assert(
      JSON.stringify(output) === JSON.stringify(input),
      `Failed for ${JSON.stringify(input)} -> got ${JSON.stringify(output)}`
    );
  }
  console.log('All Encode/Decode tests passed!');
  ```
- **Tiêu chí chấm đạt:** Pass cả 5 test case trên (đặc biệt case `['4#abc', '0#', '12#hello#world']` và `['']` / `[]`) đạt O(total chars) time trong ≤ 17 phút.

### Bài 3 (Giới hạn 25 phút — Thử thách Senior) — Trapping Rain Water (LeetCode 42 · Hard)
- **Pattern kiểm tra:** Two Pointers **hoặc** Monotonic Stack (Tuần 02 & Tuần 04)
- **Yêu cầu:** Cho mảng `height: number[]` biểu diễn độ cao các cột có bề rộng 1. Tính tổng lượng nước mưa có thể đọng lại sau khi trời mưa.
- **Khởi tạo TypeScript:**
  ```ts
  function trap(height: number[]): number {
    // Acceptable: O(n) time & O(n) space (prefix/suffix max or monotonic stack)
    // Optimal Senior target: O(n) time & O(1) space (converging two pointers)
  }
  ```
- **Tiêu chí chấm đạt:**
  - **Đạt chuẩn (1 điểm):** Pass 100% test cases trong ≤ 25 phút với độ phức tạp O(n) time (O(n) hoặc O(1) space).
  - **Đạt một phần (0.5 điểm):** Đúng ý tưởng O(n) prefix/suffix hoặc Two Pointers nhưng quá giờ hoặc dính 1 bug biên nhỏ.

### Kết quả Phần 2 (DSA)
- Bài 1 (*Valid Sudoku*): `[ ] Đạt` · Thời gian: `___ phút` · Ghi chú: `___`
- Bài 2 (*Encode/Decode Strings*): `[ ] Đạt` · Thời gian: `___ phút` · Ghi chú: `___`
- Bài 3 (*Trapping Rain Water*): `[ ] Đạt` · Thời gian: `___ phút` · Ghi chú: `___`
- **Tổng số bài đạt đúng hạn:** `__/3` *(Ngưỡng đạt Tháng 1: ≥ 2/3 bài, trong đó Bài 1 & Bài 2 phải pass trọn vẹn).*

---

## PHẦN 3: KIẾN THỨC — 10 CÂU HỎI TỰ LUẬN NGẮN (Giới hạn: 30 phút | Chủ nhật `03/01/2027`)

> Viết ngắn gọn 2–4 dòng cho mỗi câu (khuyến khích viết bằng tiếng Anh hoặc song ngữ, không tra tài liệu). Sau khi làm xong hết 10 câu mới tự chấm theo **Tiêu chí chấm** bên dưới (mỗi câu: `1.0` = đầy đủ ý cốt lõi; `0.5` = đúng hướng nhưng thiếu trade-off/cơ chế; `0` = sai/trống).

1. **(DDIA Ch.1)** Một endpoint gọi song song 8 downstream services, mỗi service có p99 = 500ms và p50 = 20ms. Giải thích ngắn vì sao xác suất user gặp độ trễ ≥ 500ms cao hơn nhiều so với 1%, và hiện tượng này gọi là gì?
2. **(Networking/LB)** Nêu 2 điểm khác biệt cốt lõi giữa L4 và L7 Load Balancer, và giải thích vì sao endpoint liveness (`/healthz`) KHÔNG nên query Postgres.
3. **(DDIA Ch.2 & Postgres)** Trong dự án `RunbookOps AI`, vì sao ta dùng cột chuẩn hoá cho `service_name` nhưng dùng `JSONB` cho `alert_labels`? Và vì sao truy vấn `alert_labels->>'env' = 'prod'` không ăn GIN `jsonb_path_ops` trong khi `@>` lại ăn?
4. **(Caching)** Trong Cache-Aside, khi có lệnh `UPDATE` vào database, vì sao nên **DELETE** cache key thay vì ghi đè (`SET`) giá trị mới vào cache? Nêu kịch bản lỗi nếu ghi đè.
5. **(Caching)** Phân biệt ngắn gọn 3 thảm hoạ *Cache Stampede*, *Cache Penetration*, *Cache Avalanche* và nêu đúng 1 cách khắc phục cho mỗi loại.
6. **(DDIA Ch.3)** So sánh cơ chế ghi và đánh đổi hiệu năng của **B-Tree** vs **LSM-Tree**, và giải thích vai trò của **Write-Ahead Log (WAL)** trong Postgres khi máy chủ đột ngột mất điện.
7. **(Postgres Indexes)** Với truy vấn `WHERE customer_id = $1 AND created_at >= $2 ORDER BY created_at DESC`, nên đánh composite index `(customer_id, created_at)` hay `(created_at, customer_id)`? Vì sao? Và index này có dùng được cho `WHERE created_at >= $2` (không lọc `customer_id`) không?
8. **(Postgres `EXPLAIN`)** Bạn vừa tạo Covering Index `CREATE INDEX ... ON orders(customer_id, created_at) INCLUDE (amount_cents)`, nhưng `EXPLAIN (ANALYZE, BUFFERS)` cho thấy `Index Only Scan` vẫn có `Heap Fetches: 1200`. Nguyên nhân là gì và lệnh nào khắc phục?
9. **(DB Scaling)** Liệt kê 4 bước cần ưu tiên thực hiện trước khi quyết định Shard Postgres. Nếu buộc phải Shard hệ thống multi-tenant, vì sao không nên chọn `created_at` làm shard key?
10. **(Async Queues & AI Resilience)** Nêu 2 điểm khác biệt chính giữa AWS SQS (Task Queue) và Kafka (Event Log). Trong `RunbookOps AI` (`M04`), vì sao ta retry với **exponential backoff + jitter** cho lỗi `429/503` nhưng **KHÔNG** retry cho lỗi `400/401`?

### Tiêu chí chấm tự kiểm tra (Mở xem CHỈ SAU KHI viết xong 10 câu!)
- **Câu 1 (1đ):** Nêu được *tail latency amplification*; xác suất tất cả 8 service đều nhanh là `0.99^8 ≈ 92.3%`, nên tỉ lệ chậm nhảy lên `~7.7%` (gần 8×).
- **Câu 2 (1đ):** L4 định tuyến theo TCP/IP+Port (nhanh, ít CPU) vs L7 đọc HTTP path/headers & TLS termination; `/healthz` kiểm tra DB sẽ gây restart dây chuyền (*cascading restarts*) khi DB lag nhẹ.
- **Câu 3 (1đ):** Cột chuẩn hoá đảm bảo ràng buộc/tốc độ lọc cố định, `JSONB` phù hợp labels động của Prometheus; `jsonb_path_ops` chỉ lập chỉ mục hash đường dẫn-giá trị cho toán tử containment `@>`, không hỗ trợ trích text `->>`.
- **Câu 4 (1đ):** Hai concurrent writes A và B có thể ghi DB theo thứ tự `A → B` nhưng `SET` cache theo thứ tự `B → A`, để lại dữ liệu cũ của A trong cache cho tới khi hết TTL.
- **Câu 5 (1đ):** Stampede (hot key hết hạn → singleflight/lock/early refresh); Penetration (ID không tồn tại → negative caching/Bloom filter); Avalanche (hết hạn đồng loạt → TTL jitter).
- **Câu 6 (1đ):** B-Tree sửa page tại chỗ (đọc p99 ổn định, random write I/O) vs LSM-Tree append tuần tự vào Memtable/SSTable (ghi nhanh, nhưng chịu chi phí compaction ảnh hưởng p99); WAL ghi tuần tự trước khi sửa trang B-Tree để replay phục hồi sau crash.
- **Câu 7 (1đ):** Chọn `(customer_id, created_at)` theo quy tắc *Equality before Range*; KHÔNG dùng hiệu quả cho `WHERE created_at >= $2` vì vi phạm *leftmost prefix*.
- **Câu 8 (1đ):** Visibility Map của Postgres chưa đánh dấu các trang là *all-visible* (do MVCC), buộc Postgres kiểm tra Heap; chạy `VACUUM orders` (hoặc tinh chỉnh `AUTOVACUUM`) để cập nhật Visibility Map xuống `Heap Fetches: 0`.
- **Câu 9 (1đ):** Query/index tuning, Connection pooling, Caching, Vertical scaling, Read Replicas (nêu đúng ≥ 4 bước); shard theo `created_at` đẩy 100% writes hiện tại vào 1 *hot shard* duy nhất.
- **Câu 10 (1đ):** SQS xoá message sau khi xử lý & hỗ trợ per-message retry/DLQ đơn giản vs Kafka là append-only log cho nhiều consumer group đọc độc lập & replay; Jitter tránh *retry storm* đồng bộ, còn `400/401` là lỗi client/auth cố định nên retry vô ích và đốt quota.

- **Tổng điểm Phần 3:** `__/10` *(Ngưỡng đạt Tháng 1: ≥ 7.5/10).*

---

## PHẦN 4: SO SÁNH BASELINE & ĐỀ XUẤT ĐIỀU CHỈNH CHO THÁNG 2 (W05–W08)

> *(Tháng 1 là cột mốc Baseline đầu tiên — điền xong bảng này và gửi kèm 3 file `tracker/` khi yêu cầu tạo Block Tuần 05–08!)*

### Bảng tổng hợp Baseline Tháng 1
| Hạng mục | Mục tiêu Tháng 1 | Kết quả thực tế Tháng 1 | Đạt / Chưa đạt |
|---|---|---|---|
| **Speaking 5' (Trung bình 4 tiêu chí)** | ≥ 3.0 / 5 | `__/5` *(C:_ / F:_ / V:_ / S:_)* | |
| **DSA Unseen (60 phút)** | ≥ 2 / 3 bài | `__/3` | |
| **Kiến thức Tự luận** | ≥ 7.5 / 10 | `__/10` | |
| **Tỉ lệ hoàn thành buổi học (24 buổi)** | ≥ 80% (≥ 19/24 buổi, tính cả bản 45') | `__/24` *(90': __ · 45': __)* | |
| **AI Project Milestones (M01–M04)** | Xong M01–M04 pass test + 4 ADRs | `__/4` | |

### Quy tắc đề xuất điều chỉnh cho Tháng 2 (Tự tích vào các mục khớp với kết quả của bạn)
- [ ] **Nếu Speaking < 3.0/5 hoặc Fluency < 3.0:** Giảm tải số bài DSA trong Tháng 2 xuống 1–2 bài/buổi, giữ cứng 30' Gemini Live mỗi tối và tăng thời lượng *Repeat-after-me* cho Top 3 lỗi phát âm lặp lại.
- [ ] **Nếu DSA < 2/3 bài hoặc > 40% bài trong `dsa-log.md` vượt mốc 25':** Chèn thêm 1 buổi ôn tập tổng hợp các pattern Tháng 1 (Sliding Window / Monotonic Stack) vào đầu Tuần 05 trước khi đi sâu Binary Search & Trees.
- [ ] **Nếu Tự luận < 7.5/10:** Đưa các câu sai (VD: `EXPLAIN`, Caching race, hoặc Sharding) thành chủ đề Feynman 3 phút trong 2 tuần đầu Tháng 2.
- [ ] **Nếu số buổi dùng bản rút gọn 45' > 35% (quá tải lịch làm việc):** Cân nhắc cố định 1 tối trong tuần ở mức 60 phút nhẹ nhàng hơn để bảo toàn năng lượng dài hạn 9–12 tháng.
- **Ghi chú tự nhận xét & yêu cầu điều chỉnh riêng cho Tháng 2:**
  - `...`
