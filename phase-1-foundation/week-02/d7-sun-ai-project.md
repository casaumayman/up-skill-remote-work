# P1-W02-D7 — AI Project (M02): Postgres Schema, Runbooks API & Structured Logging

## 1. Header
- **Mã buổi:** `P1-W02-D7`
- **Ngày:** `20/12/2026` (Chủ nhật)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 02)
- **Dự án:** **RunbookOps AI** — *AI Engineering Runbook & Incident Assistant*
- **Milestone:** `M02` — Thiết kế Postgres Schema (`runbooks`, `runbook_chunks`, `incidents`), xây REST API `POST/GET /runbooks` có Zod validation & structured logging (`pino`), viết **ADR-002** bằng tiếng Anh.
- **Nối mạch học:** Áp dụng trực tiếp bài học Relational vs `JSONB` từ `P1-W02-D2` (`15/12/2026`) → Làm nền cho `M03` (Markdown Parser & Idempotent Chunker) ở `P1-W03-D7` (`27/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Tạo và áp dụng được file SQL migration `001_initial_schema.sql`** trên Postgres 16 gồm 3 bảng `runbooks`, `runbook_chunks`, `incidents` kết hợp đúng cột chuẩn hoá và `JSONB` (metadata/labels) + GIN index.
2. **Xây dựng và test pass** 3 endpoint `POST /v1/runbooks`, `GET /v1/runbooks/:id`, `GET /v1/runbooks?service=...` bằng Fastify + Zod validation + Pino JSON logs có `requestId`.
3. **Viết xong `docs/adr/002-hybrid-relational-jsonb-schema.md`** bằng tiếng Anh giải thích lý do kết hợp cột chuẩn hoá và `JSONB`.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Chạy `docker compose up -d` trong repo `runbookops-ai/` và kiểm tra Postgres khỏe (`GET /readyz` trả 200).
- [ ] Đọc lại `docs/adr/001-tech-stack-and-architecture.md` và ghi chú lab `JSONB` ở `P1-W02-D2`.

---

## 4. Timeline chi tiết theo phút (90 phút)

### 0–10' — Chốt Data Model & API Contract
Thiết kế schema sạch ngay từ đầu để M03–M12 mở rộng tự nhiên (không phải đập đi làm lại):
```sql
-- db/migrations/001_initial_schema.sql
CREATE TABLE IF NOT EXISTS runbooks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug TEXT NOT NULL UNIQUE,
  title TEXT NOT NULL,
  service_name TEXT NOT NULL,
  severity_scope TEXT NOT NULL DEFAULT 'all',
  content_markdown TEXT NOT NULL,
  content_hash TEXT NOT NULL,
  metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS runbook_chunks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  runbook_id UUID NOT NULL REFERENCES runbooks(id) ON DELETE CASCADE,
  chunk_index INT NOT NULL,
  heading TEXT,
  content TEXT NOT NULL,
  token_count INT NOT NULL,
  embedding vector(1536), -- sẵn sàng cho M10 (pgvector)
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (runbook_id, chunk_index)
);

CREATE TABLE IF NOT EXISTS incidents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  external_fingerprint TEXT UNIQUE,
  service_name TEXT NOT NULL,
  severity TEXT NOT NULL,
  title TEXT NOT NULL,
  alert_labels JSONB NOT NULL DEFAULT '{}'::jsonb,
  raw_payload JSONB NOT NULL DEFAULT '{}'::jsonb,
  status TEXT NOT NULL DEFAULT 'open',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_runbooks_service ON runbooks(service_name);
CREATE INDEX IF NOT EXISTS idx_incidents_service_created ON incidents(service_name, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_incidents_labels_gin ON incidents USING GIN (alert_labels jsonb_path_ops);
```

### 10–65' — Triển khai từng bước (Implementation)

- [ ] **Task 1 (15') — Migration Script đơn giản & Reproducible:**
  - Lưu file `db/migrations/001_initial_schema.sql`.
  - Tạo script TypeScript `src/db/migrate.ts` (chạy bằng `npm run db:migrate`) đọc các file `.sql` theo thứ tự, lưu bảng `schema_migrations(filename PRIMARY KEY, applied_at)` để chạy lại nhiều lần vẫn idempotent!

- [ ] **Task 2 (30') — Runbooks Repository & Routes (`POST/GET /v1/runbooks`):**
  - Bật `pino` structured JSON logging trong Fastify (`logger: { level: env.LOG_LEVEL }`, tự gắn `reqId` cho mỗi request).
  - Validate body `POST /v1/runbooks` bằng Zod: `slug`, `title`, `serviceName`, `contentMarkdown`, `metadata?`.
  - Tính `contentHash = crypto.createHash('sha256').update(contentMarkdown).digest('hex')`.
  - `POST /v1/runbooks` thực hiện `INSERT ... ON CONFLICT (slug) DO UPDATE ... RETURNING *` (chuẩn bị cho idempotent ingestion ở M03).
  - `GET /v1/runbooks` hỗ trợ lọc theo `?service=billing&limit=20` (chặn `limit` tối đa 100) và dùng parameterized queries (`$1, $2`) để tuyệt đối chống SQL injection.
  - `GET /v1/runbooks/:id` trả `404` chuẩn JSON `{ error: "RUNBOOK_NOT_FOUND" }` khi không tìm thấy.

- [ ] **Task 3 (10') — Integration Tests bằng Vitest:**
  - Viết `test/runbooks.test.ts`:
    1. Tạo mới 1 runbook → trả `201` + `contentHash` hợp lệ.
    2. Gọi `GET /v1/runbooks/:id` → trả đúng dữ liệu đã lưu.
    3. Gửi payload thiếu `title` → trả `400` validation error rõ ràng.
    4. Gọi `GET /v1/runbooks?service=billing` → lọc đúng service.

### 65–75' — Verification (Kiểm chứng Definition of Done)
```bash
npm run db:migrate
npm run db:migrate # chạy lần 2 kiểm tra idempotency!
npx tsc --noEmit
npx vitest run
```
Chạy thử 1 lệnh `curl -X POST http://localhost:3000/v1/runbooks ...` và kiểm tra log JSON in ra console có trường `reqId`, `statusCode`, `responseTime`.

### 75–90' — Design Decision Note (ADR-002 bằng Tiếng Anh) & Git Commit
Viết `docs/adr/002-hybrid-relational-jsonb-schema.md` hoàn toàn bằng **tiếng Anh**:
- **Context:** Runbooks have stable operational attributes (`service_name`, `slug`), while Prometheus/Alertmanager alerts carry arbitrary dynamic key-value labels per team.
- **Decision:** Keep frequently filtered and relational fields as typed columns, store variable alert labels in `JSONB` indexed with `GIN (jsonb_path_ops)`, and enforce `ON DELETE CASCADE` between `runbooks` and `runbook_chunks`.
- **Alternatives Considered:** Pure EAV (Entity-Attribute-Value) tables vs storing the entire incident document in MongoDB.
- **Trade-offs:** GIN indexes add write overhead and disk footprint, which is acceptable because alert ingestion volume is modest compared to read/triage value; queries must use `@>` containment rather than `->>` to leverage the GIN index.

Commit lên Git (`git commit -m "feat: add initial postgres schema, migrations, and runbooks CRUD API"`) và cập nhật [tracker/progress.md](../../tracker/progress.md).

---

## 5. Định nghĩa "Xong" (Definition of Done)
- [ ] `npm run db:migrate` chạy idempotent trên Postgres 16 tạo đủ 3 bảng + indexes.
- [ ] `npx tsc --noEmit` và toàn bộ Vitest tests (`health` + `runbooks`) pass 100%.
- [ ] Log JSON có `reqId` hiển thị sạch, `ADR-002` đã viết bằng tiếng Anh và đã commit Git.

---

## 6. Tự kiểm tra (3 câu hỏi)
1. Vì sao ta thêm cột `content_hash` vào bảng `runbooks` ngay từ tuần này dù tuần sau mới làm chunker? *(Gợi ý: tránh gọi lại API Embeddings tốn tiền khi nội dung runbook không đổi!)*
2. Nếu một bảng bị `TRUNCATE` hoặc xoá 1 bản ghi trong `runbooks`, chuyện gì xảy ra với các dòng liên quan trong `runbook_chunks` và vì sao điều đó quan trọng cho hệ thống RAG?
3. Vì sao bạn phải đặt giới hạn tối đa cho `limit` (VD: ≤ 100) ở endpoint `GET /v1/runbooks`?

---

## 7. Phiên bản rút gọn 45 phút (Khi Chủ nhật bận)
- **0–30':** Áp dụng `001_initial_schema.sql` trực tiếp qua `psql` + implement `POST /v1/runbooks` và `GET /v1/runbooks/:id` với 1 smoke test pass.
- **30–45':** Viết nhanh 5 dòng `ADR-002` bằng tiếng Anh, commit Git và ghi chú phần `migrate.ts` sang đầu M03 trong `tracker/progress.md` (`[~]` bản 45').
