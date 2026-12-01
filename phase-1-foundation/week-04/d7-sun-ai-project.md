# P1-W04-D7 — AI Project (M04): LLM Provider Adapter + Checkpoint Tháng 1 (Phần 2)

## 1. Header
- **Mã buổi:** `P1-W04-D7`
- **Ngày:** `03/01/2027` (Chủ nhật)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Cuối Tháng 1, Tuần 04)
- **Dự án & Kiểm tra:**
  - **Phần A (Chiều/Sáng — 90'):** **Checkpoint Tháng 1 — Phần 2** (3 bài DSA chưa làm trong 60' + 10 câu tự luận ngắn trong 30' theo [checkpoints/month-01.md](../../checkpoints/month-01.md)).
  - **Phần B (Tối — 60–90', hoặc rút gọn 45'):** **AI Project `M04`** — LLM Provider Interface (`LlmProvider`), Timeout, Exponential Backoff Retry with Jitter & Unit Tests giả lập lỗi `429 / 503 / timeout` + **ADR-004**.
- **Nối mạch học:** Chốt toàn bộ Tháng 1 → Dữ liệu tracker + kết quả Checkpoint sẽ được đọc trước khi sinh giáo án Block Tháng 2 (Tuần 05–08).

> **Lưu ý bền vững (Chống quá tải ngày Chủ nhật):** Nếu hôm nay chỉ có đúng 1 khung 90 phút, **ưu tiên làm trọn vẹn Phần A (Checkpoint Tháng 1 — Phần 2)** để đo lường chuẩn xác và chuyển Phần B (`M04` — bản rút gọn 45') sang tối Thứ 6 tuần sau hoặc ghép đầu `M05`! Nếu có 2 khung sáng + tối vào cuối tuần nghỉ lễ `03/01/2027`, làm đủ cả 2 phần.

---

## 2. Mục tiêu buổi học (Đo được)
1. **Hoàn thành nghiêm túc Checkpoint Tháng 1 (Phần 2)** đúng giới hạn thời gian: 60 phút cho 3 bài DSA chưa gặp (tắt AI autocomplete) + 30 phút cho 10 câu tự luận, tự chấm điểm theo rubric và điền đầy đủ vào `checkpoints/month-01.md` & `tracker/progress.md`.
2. **Xây dựng và test pass bằng Vitest** lớp `LlmClient` TypeScript với interface provider-agnostic (`generateText` / `embed`), `AbortController` timeout, và retry có **exponential backoff + full jitter** chỉ retry trên lỗi tạm thời (`429`, `5xx`, network error — KHÔNG retry trên `400/401`).
3. **Viết xong `docs/adr/004-llm-provider-abstraction-and-retries.md`** bằng tiếng Anh.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở [checkpoints/month-01.md](../../checkpoints/month-01.md), đồng hồ bấm giờ (60' cho DSA + 30' cho Tự luận) và tắt hoàn toàn AI autocomplete cho Phần A.
- [ ] Mở repo `runbookops-ai/` cho Phần B (`M04`).

---

## 4. Timeline chi tiết

### PHẦN A — Checkpoint Tháng 1 (Phần 2: 90 phút chuẩn kiểm tra)
- **0–60':** Giải **3 bài DSA chưa làm** trong Phần 2 của [checkpoints/month-01.md](../../checkpoints/month-01.md) bằng TypeScript (nói to bằng tiếng Anh khi giải, tuân thủ đúng đồng hồ đếm ngược, không tra đáp án trong lúc thi).
- **60–80':** Trả lời **10 câu tự luận ngắn** trong Phần 3 của [checkpoints/month-01.md](../../checkpoints/month-01.md) không mở tài liệu (mỗi câu 2–4 dòng ngắn gọn, đúng trọng tâm).
- **80–90':** Tự chấm điểm theo Rubric trong `checkpoints/month-01.md`, ghi kết quả vào bảng **Tổng hợp điểm Checkpoint theo Tháng** trong [tracker/progress.md](../../tracker/progress.md) và điền mục **Đề xuất điều chỉnh cho Tháng 2**.

---

### PHẦN B — AI Project `M04`: LLM Provider Adapter & Resilience (60–90 phút)

#### 0–10' — Thiết kế Interface TypeScript (Provider-Agnostic)
Mục tiêu: Code nghiệp vụ của `RunbookOps AI` **không bao giờ phụ thuộc cứng** vào SDK riêng của OpenAI hay Anthropic → dễ dàng chuyển sang Multi-Provider Fallback ở `M06` và Cost Accounting ở `M05`!
```ts
// src/llm/types.ts
export interface LlmGenerateRequest {
  systemPrompt: string;
  userPrompt: string;
  maxTokens?: number;
  temperature?: number;
}

export interface LlmUsage {
  inputTokens: number;
  outputTokens: number;
}

export interface LlmGenerateResponse {
  provider: 'anthropic' | 'openai' | 'mock';
  model: string;
  content: string;
  usage: LlmUsage;
  latencyMs: number;
}

export interface LlmProvider {
  readonly name: 'anthropic' | 'openai' | 'mock';
  generate(req: LlmGenerateRequest, signal: AbortSignal): Promise<LlmGenerateResponse>;
}
```

#### 10–55' — Implementation & Unit Tests
- [ ] **Task 1 (15') — Custom Error Classification (`src/llm/errors.ts`):**
  - Tạo `LlmError` với `statusCode?: number`, `retryable: boolean`, `provider: string`.
  - Quy tắc chuẩn production:
    - **Retryable (`true`):** `429 Too Many Requests`, `500`, `502`, `503`, `504`, `AbortError` (timeout), network `ECONNRESET`.
    - **Non-retryable (`false`):** `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `422 Unprocessable` (retry vô ích và chỉ đốt quota!).
- [ ] **Task 2 (20') — `ResilientLlmClient` (`src/llm/client.ts`):**
  - Bọc mỗi lần gọi bằng `AbortController` + `setTimeout(..., timeoutMs)` (VD: `timeoutMs = 15_000`) và nhớ `clearTimeout` trong `finally`.
  - Vòng lặp retry tối đa `maxRetries = 3` với **Full Jitter Exponential Backoff**:
    `delayMs = Math.floor(Math.random() * Math.min(maxDelayMs, baseDelayMs * 2 ** attempt))`.
  - Cho phép truyền hàm `sleep` (dependency injection) để unit test chạy trong **< 10ms** thay vì chờ sleep thật!
- [ ] **Task 3 (10') — Concrete Adapters + Mock Adapter (`src/llm/providers/`):**
  - Implement `MockLlmProvider` (trả về response giả lập kèm `usage` tokens để toàn bộ CI/test chạy không tốn 1 xu tiền API!).
  - Implement tối thiểu 1 HTTP adapter thật dùng `fetch` chuẩn của Node 22 (Anthropic Messages API hoặc OpenAI Chat/Responses API) nhận `AbortSignal` và đọc `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` tuỳ chọn từ env.
- [ ] **Task 4 (10') — Unit Tests (`test/llm-client.test.ts`):**
  1. Provider fail `429` hai lần rồi thành công ở lần 3 → trả kết quả hợp lệ, gọi đúng 3 lần.
  2. Provider fail `401 Unauthorized` → throw ngay ở lần 1 (KHÔNG retry!).
  3. Provider treo quá `timeoutMs` → bị `AbortSignal` huỷ và retry đúng số lần.

#### 55–75' — Verification, ADR-004 & Git Commit
```bash
npx tsc --noEmit
npx vitest run
```
Viết `docs/adr/004-llm-provider-abstraction-and-retries.md` bằng **tiếng Anh** (Context → Decision: vendor-agnostic interface + timeout + full-jitter backoff + strict retryable error classification → Alternatives: calling vendor SDK directly inside route handlers → Trade-offs: slight abstraction boilerplate now unlocks M05 cost middleware & M06 multi-provider fallback cleanly).

Commit Git (`git commit -m "feat: add vendor-agnostic LLM client with timeout and jittered backoff retries"`) và cập nhật [tracker/progress.md](../../tracker/progress.md).

---

## 5. Định nghĩa "Xong" (Definition of Done)
- [ ] Hoàn thành toàn bộ **Checkpoint Tháng 1** (Speaking + DSA + 10 câu tự luận) và điền đủ bảng tổng kết vào `tracker/progress.md` + `checkpoints/month-01.md`.
- [ ] `ResilientLlmClient` pass 3/3 unit test resilience (`429` retry, `401` fail-fast, timeout abort) + `tsc --noEmit` sạch + `ADR-004` bằng tiếng Anh đã commit.

---

## 6. Tự kiểm tra (3 câu hỏi)
1. Vì sao khi retry lỗi `429` từ LLM API ta phải thêm **Jitter** (ngẫu nhiên hoá thời gian chờ) thay vì dùng backoff cố định `1s → 2s → 4s`?
2. Chuyện gì sẽ xảy ra nếu code của bạn retry cả lỗi `400 Bad Request` (prompt vượt context window) hoặc `401 Unauthorized`?
3. Kết quả Checkpoint Tháng 1 cho thấy kỹ năng nào (Speaking / DSA / Postgres-DDIA / System Design) cần tăng thời lượng hoặc giảm độ khó ở Tháng 2?

---

## 7. Phiên bản rút gọn 45 phút (Cho riêng Phần B — M04, sau khi đã hoàn thành Phần A Checkpoint)
- **0–35':** Viết `LlmProvider` interface + `ResilientLlmClient` (timeout + retry với `429` vs `401`) + `MockLlmProvider` và 2 unit test pass (để HTTP adapter thật sang đầu `M05`).
- **35–45':** Viết 5 dòng `ADR-004` bằng tiếng Anh, commit Git và cập nhật `tracker/progress.md`.
