# P1-W03-D7 — AI Project (M03): Markdown Runbook Parser, Chunker & Idempotent Ingestion

## 1. Header
- **Mã buổi:** `P1-W03-D7`
- **Ngày:** `27/12/2026` (Chủ nhật)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 03)
- **Dự án:** **RunbookOps AI** — *AI Engineering Runbook & Incident Assistant*
- **Milestone:** `M03` — Xây dựng Markdown Runbook Parser, Deterministic Chunker theo heading + giới hạn độ dài có overlap, và luồng **Idempotent Ingestion** trong Postgres Transaction (dựa trên `content_hash`) + viết **ADR-003** bằng tiếng Anh.
- **Nối mạch học:** Nối tiếp bảng `runbooks` & `runbook_chunks` của `M02` (`20/12/2026`) → Tạo dữ liệu chunk sạch cho `M04` (LLM Provider Adapter) ở `P1-W04-D7` và Embeddings (`M10`) sau này.

---

## 2. Mục tiêu buổi học (Đo được)
1. **Viết và kiểm thử pass 100% bằng Vitest** hàm thuần TypeScript `chunkRunbookMarkdown(markdown, opts)` tách runbook theo heading Markdown (`##`, `###`), giữ ngữ cảnh heading, tôn trọng ngưỡng ký tự/token tối đa + overlap, và **không cắt nát giữa khối code ` ``` `** khi có thể.
2. **Triển khai được luồng Ingestion Idempotent** trong 1 Postgres Transaction trên `POST /v1/runbooks`: nếu `content_hash` không đổi thì **bỏ qua re-chunk** và trả `status: "unchanged"`; nếu nội dung thay đổi thì xoá chunks cũ & chèn chunks mới nguyên tử (*atomic*).
3. **Viết xong `docs/adr/003-idempotent-markdown-chunking.md`** bằng tiếng Anh (150–250 từ) giải thích chiến lược chunking & idempotency.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Khởi động `docker compose up -d` trong repo `runbookops-ai/`.
- [ ] Tạo 2–3 file runbook mẫu thực tế (VD: `fixtures/runbooks/postgres-high-cpu.md`, `fixtures/runbooks/redis-oom.md`) có cấu trúc `## Symptoms`, `## Diagnostic Commands` (chứa code block bash/SQL), `## Mitigation`.

---

## 4. Timeline chi tiết theo phút (90 phút)

### 0–10' — Thiết kế Contract cho Chunker & Ingestion Transaction
Chốt interface TypeScript trước khi code:
```ts
export interface RunbookChunkDraft {
  chunkIndex: number;
  heading: string | null;
  content: string;
  tokenCount: number; // ước lượng nhanh ~ Math.ceil(content.length / 4) hoặc word-based ở M03
}

export interface ChunkOptions {
  maxChars: number;     // VD: 1200 (~300 tokens)
  overlapChars: number; // VD: 150 (~35–40 tokens)
}
```
> **Tư duy Production AI:** Nếu cắt ngây thơ bằng `slice(0, 1000)` trên runbook kỹ thuật, bạn sẽ cắt đôi câu lệnh `kubectl` hoặc câu SQL `EXPLAIN`, khiến LLM đọc thiếu cờ quan trọng! Tách theo heading Markdown trước, sau đó mới chia nhỏ đoạn dài (có overlap) là bước nâng chất lượng RAG rõ rệt nhất ngay từ giai đoạn nền tảng.

### 10–65' — Triển khai từng bước (Implementation)

- [ ] **Task 1 (25') — Pure Function `src/ingestion/chunker.ts`:**
  - Tách tài liệu Markdown thành các section theo heading (`#`, `##`, `###`) nhưng **bỏ qua dấu `#` nằm bên trong code fence ` ``` `** *(chú ý: bash comments `# restart service` bên trong code block không phải heading!)*.
  - Với mỗi section, gắn tiêu đề heading vào đầu chunk (`### ${heading}\n\n${body}`) để mỗi chunk tự đứng độc lập có ngữ cảnh.
  - Nếu section vượt `maxChars`, tách theo đoạn (`\n\n`) với cửa sổ trượt có `overlapChars` *(ứng dụng vui: giống hệt Sliding Window bạn vừa học tuần này!)*.
  - Tính `tokenCount` ước lượng nhất quán (`Math.ceil(text.length / 4)`).

- [ ] **Task 2 (20') — Atomic & Idempotent Ingestion trong `src/runbooks/service.ts`:**
  - Khi nhận `POST /v1/runbooks`:
    1. Mở 1 client từ `pool.connect()` và chạy `BEGIN`.
    2. Kiểm tra bản ghi hiện tại theo `slug` với `SELECT id, content_hash FROM runbooks WHERE slug = $1 FOR UPDATE`.
    3. Nếu đã tồn tại và `existing.content_hash === newHash`: `COMMIT` và trả về `200 { id, ingested: false, status: "unchanged", chunkCount }`.
    4. Nếu chưa có hoặc `content_hash` đã thay đổi: upsert `runbooks`, `DELETE FROM runbook_chunks WHERE runbook_id = $1`, bulk `INSERT` toàn bộ chunks mới, rồi `COMMIT`!
    5. Trong `catch (err)`: `ROLLBACK` và `finally { client.release(); }`.

- [ ] **Task 3 (10') — Unit & Integration Tests (`test/chunker.test.ts`, `test/ingestion.test.ts`):**
  - Unit test chunker:
    1. Không hiểu nhầm comment `# ...` trong khối ` ```bash ` là heading.
    2. Section dài được tách thành nhiều chunk có overlap và không vượt quá `maxChars` đáng kể.
  - Integration test trên Postgres Docker:
    1. Post cùng 1 runbook 2 lần liên tiếp → lần 1 trả `ingested: true` + tạo N chunks; lần 2 trả `ingested: false`, `status: "unchanged"`, số lượng chunk giữ nguyên.
    2. Sửa 1 dòng trong markdown rồi post lại cùng `slug` → cập nhật `content_hash`, thay mới toàn bộ chunks sạch sẽ trong 1 transaction.

### 65–75' — Verification (Kiểm chứng Definition of Done)
```bash
npx tsc --noEmit
npx vitest run
```
Chạy ingest 2 file runbook mẫu trong `fixtures/runbooks/` và truy vấn Postgres xác nhận bảng `runbook_chunks` có đầy đủ `heading`, `chunk_index`, `token_count`.

### 75–90' — Design Decision Note (ADR-003 bằng Tiếng Anh) & Git Commit
Viết `docs/adr/003-idempotent-markdown-chunking.md` bằng **tiếng Anh**:
- **Context:** Re-ingesting unchanged runbooks from Git/CI pipelines would waste embedding API costs and risk inconsistent partial chunk updates if a failure happens mid-write.
- **Decision:** Use SHA-256 `content_hash` comparison inside a Postgres transaction (`SELECT ... FOR UPDATE`) to make ingestion idempotent, paired with a heading-aware Markdown chunker that ignores `#` inside fenced code blocks.
- **Alternatives Considered:** Fixed-size character splitting without Markdown awareness; overwriting chunks outside a transaction.
- **Trade-offs & Future Work:** Character-based token estimation (`chars / 4`) is fast and dependency-free for Phase 1, though less exact than a real tokenizer; we will revisit exact token counting and semantic/recursive tuning when benchmarking RAG retrieval in Phase 2 (W13).

Commit Git (`git commit -m "feat: add markdown-aware runbook chunker and idempotent transactional ingestion"`) và cập nhật [tracker/progress.md](../../tracker/progress.md).

---

## 5. Định nghĩa "Xong" (Definition of Done)
- [ ] `chunkRunbookMarkdown` pass toàn bộ unit tests (bao gồm edge case `# comment` trong code block).
- [ ] `POST /v1/runbooks` chạy idempotent trong transaction (`BEGIN / COMMIT / ROLLBACK`), không tạo duplicate chunks khi gọi lặp lại.
- [ ] `npx tsc --noEmit`, `npx vitest run` pass 100%, có 2 runbook mẫu đã ingest vào DB, hoàn tất `ADR-003` và đã commit Git.

---

## 6. Tự kiểm tra (3 câu hỏi)
1. Chuyện gì xảy ra nếu 2 CI pipeline đồng thời gọi `POST /v1/runbooks` cho cùng 1 `slug` mà bạn **không** bọc transaction / khoá dòng (`FOR UPDATE`)?
2. Tại sao việc gắn tên `heading` (VD: `## Mitigation`) vào đầu mỗi chunk lại giúp cải thiện độ chính xác khi tìm kiếm RAG sau này?
3. Nếu sau này 1 runbook dài 50 KB và quá trình gọi API tạo Embedding mất 3 giây, bạn có nên giữ Postgres transaction mở trong suốt 3 giây gọi HTTP ra ngoài không? *(Gợi ý: KHÔNG! Đó là lý do ở M09 ta sẽ tách bước embedding sang Async Worker bằng `SKIP LOCKED`!)*

---

## 7. Phiên bản rút gọn 45 phút (Khi Chủ nhật bận)
- **0–30':** Hoàn thiện `chunkRunbookMarkdown` (tách heading + bảo vệ code block) với 2 unit test pass + tích hợp `content_hash` check đơn giản vào `POST /v1/runbooks`.
- **30–45':** Viết 5 dòng `ADR-003` bằng tiếng Anh, commit Git và cập nhật `tracker/progress.md` (`[~]` bản 45').
