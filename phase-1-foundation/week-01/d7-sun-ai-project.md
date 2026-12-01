# P1-W01-D7 — AI Project (M01): Scaffold `RunbookOps AI` + Docker Stack + ADR-001

## 1. Header
- **Mã buổi:** `P1-W01-D7`
- **Ngày:** `13/12/2026` (Chủ nhật)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 01)
- **Dự án:** **RunbookOps AI** — *AI Engineering Runbook & Incident Assistant*
- **Milestone:** `M01` — Khởi tạo dự án TypeScript (Fastify + Zod + Vitest), Docker Compose (Postgres 16 + `pgvector` + Prometheus), và viết **ADR-001** bằng tiếng Anh.
- **Nối mạch học:** Tận dụng kinh nghiệm Docker/Prometheus & Postgres 16 từ `P1-W01-D2` → Làm nền cho `M02` (Schema & Ingestion API) ở `P1-W02-D7` (`20/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Khởi chạy thành công bằng 1 lệnh `docker compose up -d`** stack hạ tầng local gồm **Postgres 16 (`pgvector/pgvector:pg16`)** (đã kích hoạt extension `vector` và `pg_stat_statements`) và **Prometheus**.
2. **Xây dựng và kiểm thử được** API TypeScript (Fastify + Zod config validation) với 2 endpoint `/healthz` (liveness) và `/readyz` (readiness kiểm tra kết nối Postgres thật), chạy pass 100% test bằng `vitest`.
3. **Viết xong file `docs/adr/001-tech-stack-and-architecture.md`** (150–250 từ bằng tiếng Anh) giải thích lý do chọn TypeScript + Postgres/`pgvector` thay vì tách riêng vector database ở giai đoạn đầu.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Tạo thư mục project mới `runbookops-ai/` (nên tách repo riêng hoặc đặt trong thư mục dự án cá nhân để sau này pin lên GitHub làm portfolio chính!).
- [ ] Kiểm tra phiên bản `node -v` (≥ 22), `docker compose version`.
- [ ] *(Tuỳ chọn)* Mở Claude Code hỗ trợ tạo boilerplate, nhưng **tự kiểm soát mọi thiết kế & tự viết ADR-001 bằng tiếng Anh**.

---

## 4. Timeline chi tiết theo phút (90 phút)

### 0–10' — Chốt cấu trúc dự án & Architecture Scope
Chốt cấu trúc tối giản, sạch chuẩn production (modular monolith):
```text
runbookops-ai/
├── docker-compose.yml
├── infra/
│   ├── postgres/init.sql
│   └── prometheus/prometheus.yml
├── docs/
│   └── adr/
│       └── 001-tech-stack-and-architecture.md
├── src/
│   ├── config/env.ts         # Zod env schema
│   ├── db/pool.ts            # pg Pool
│   ├── app.ts                # buildApp() tách riêng để test dễ
│   └── server.ts             # start + graceful shutdown (SIGTERM/SIGINT)
├── test/
│   └── health.test.ts
├── package.json
└── tsconfig.json
```

### 10–65' — Triển khai từng bước (Implementation)

- [ ] **Task 1 (15') — Docker Compose (`pgvector:pg16` + Prometheus):**
  Tạo `docker-compose.yml` và `infra/postgres/init.sql`:
  ```sql
  -- infra/postgres/init.sql
  CREATE EXTENSION IF NOT EXISTS vector;
  CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
  ```
  ```yaml
  # docker-compose.yml (gợi ý khung chuẩn)
  services:
    postgres:
      image: pgvector/pgvector:pg16
      environment:
        POSTGRES_USER: runbookops
        POSTGRES_PASSWORD: localdevpassword
        POSTGRES_DB: runbookops
      ports: ["5433:5432"] # tránh đụng container pg-course ở cổng 5432
      command: >
        postgres
        -c shared_preload_libraries=pg_stat_statements
        -c pg_stat_statements.track=all
      volumes:
        - pgdata:/var/lib/postgresql/data
        - ./infra/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
      healthcheck:
        test: ["CMD-SHELL", "pg_isready -U runbookops -d runbookops"]
        interval: 5s
        timeout: 3s
        retries: 5

    prometheus:
      image: prom/prometheus:latest
      ports: ["9090:9090"]
      volumes:
        - ./infra/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      extra_hosts:
        - "host.docker.internal:host-gateway"

  volumes:
    pgdata:
  ```

- [ ] **Task 2 (25') — Fastify + TypeScript + Graceful Shutdown:**
  - Khởi tạo `package.json`, cài `fastify`, `pg`, `zod` và devDeps `typescript`, `tsx`, `vitest`, `@types/node`, `@types/pg`.
  - Tạo `src/config/env.ts` dùng `zod` kiểm tra `PORT` và `DATABASE_URL` ngay khi khởi động (fail-fast nếu thiếu biến môi trường).
  - Tạo `src/app.ts` cung cấp:
    - `GET /healthz` → trả `200 { status: "ok" }` (KHÔNG gọi DB — áp dụng đúng bài học `P1-W01-D4`!).
    - `GET /readyz` → chạy `SELECT 1` qua `pg.Pool`; trả `200 { status: "ready", db: "up" }` hoặc `503` nếu DB lỗi.
  - Tạo `src/server.ts` lắng nghe `SIGTERM` / `SIGINT` để đóng Fastify và `pool.end()` êm ái (*graceful shutdown*).

- [ ] **Task 3 (15') — Automated Test bằng Vitest:**
  - Viết `test/health.test.ts` sử dụng `app.inject()` kiểm tra:
    1. `GET /healthz` luôn trả `200`.
    2. `GET /readyz` trả `200` khi Postgres đang chạy.
    3. `GET /readyz` trả `503` khi mock DB query throw error (chứng minh không sập tiến trình).

### 65–75' — Verification (Kiểm chứng Definition of Done)
Chạy bộ lệnh xác nhận thực tế:
```bash
docker compose up -d
docker compose exec postgres psql -U runbookops -d runbookops -c "\dx"
npx tsc --noEmit
npx vitest run
```
Đảm bảo trong output `\dx` hiện đủ cả `vector` và `pg_stat_statements`.

### 75–90' — Design Decision Note (ADR-001 bằng Tiếng Anh) & Git Commit
Viết `docs/adr/001-tech-stack-and-architecture.md` hoàn toàn bằng **tiếng Anh** theo đúng 4 mục:
- **Context:** Why we are building `RunbookOps AI` (helping on-call engineers triage Prometheus alerts using internal runbooks).
- **Decision:** TypeScript (Fastify) modular monolith + PostgreSQL 16 with `pgvector` for both relational data and vector embeddings.
- **Alternatives Considered:** Separate Python FastAPI service + dedicated vector DB (Pinecone/Qdrant).
- **Trade-offs & When to Revisit:** Keeping relational metadata, transactional job queues, and vector indexes in one ACID database eliminates dual-write consistency bugs and lowers operational complexity up to ~1M chunks; we would reconsider a dedicated vector store if corpus size exceeds tens of millions of vectors or demands independent vector scaling.

Commit sạch lên Git (`git commit -m "chore: scaffold runbookops-ai with pgvector, prometheus, and ADR-001"`) và cập nhật [tracker/progress.md](../../tracker/progress.md).

---

## 5. Định nghĩa "Xong" (Definition of Done)
- [ ] `docker compose up -d` chạy khỏe cả Postgres (`vector` + `pg_stat_statements`) lẫn Prometheus.
- [ ] `npx tsc --noEmit` và `npx vitest run` pass 100% (3/3 test cases).
- [ ] File `docs/adr/001-tech-stack-and-architecture.md` hoàn chỉnh bằng tiếng Anh và đã commit Git.

---

## 6. Tự kiểm tra (3 câu hỏi)
1. Nếu interviewer hỏi *"Why did you use PostgreSQL with `pgvector` instead of Pinecone or Qdrant?"*, bạn có thể trả lời ngắn gọn trong 60 giây bằng tiếng Anh dựa trên ADR-001 không?
2. Chuyện gì sẽ xảy ra với container của bạn nếu bỏ qua bước `pool.end()` khi nhận `SIGTERM` trong lúc có nhiều request đang chạy?
3. Vì sao ta tách hàm `buildApp()` khỏi `server.ts` thay vì gọi `app.listen()` trực tiếp trong cùng 1 file?

---

## 7. Phiên bản rút gọn 45 phút (Khi Chủ nhật bận)
- **0–30':** Hoàn tất `docker-compose.yml` (`pgvector:pg16` chạy được `\dx`) + `src/app.ts` có `/healthz` và `/readyz` (tạm để Prometheus và unit test `503` sang đầu tuần sau).
- **30–45':** Viết bản ngắn 5–6 dòng của `ADR-001` bằng tiếng Anh, commit Git và cập nhật `tracker/progress.md` (`[~]` bản 45').
