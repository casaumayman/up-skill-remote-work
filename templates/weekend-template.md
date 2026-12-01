# Template Buổi Cuối Tuần (Thứ 7 & Chủ Nhật — 90 phút/buổi)

---

## PHẦN A: THỨ 7 — MOCK INTERVIEW + REVIEW TUẦN (`P<X>-W<XX>-D6`)

### 1. Header
- **Mã buổi:** `P<X>-W<XX>-D6`
- **Ngày:** `DD/MM/YYYY` (Thứ 7)
- **Giai đoạn:** Giai đoạn [1 / 2 / 3 / 4]
- **Hình thức Mock hôm nay:** [Behavioral / System Design / Coding *(từ GĐ 3)*]
- **Chủ đề Mock:** [Tên chủ đề cụ thể]

### 2. Mục tiêu buổi học (Đo được)
1. Hoàn thành trọn vẹn phiên mock interview 45 phút bằng tiếng Anh với Gemini Live mà không chuyển sang tiếng Việt.
2. Nhận đủ điểm chấm 1–5 trên 4 tiêu chí (`Clarity`, `Fluency`, `Technical Vocabulary`, `Answer Structure`) và rút ra tối đa 3 lỗi tiếng Anh lặp lại cần ưu tiên sửa tuần sau.
3. Hoàn tất phiếu review tuần theo [weekly-review.md](weekly-review.md) và cập nhật lịch điều chỉnh tuần tới.

### 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live (đã áp dụng [gemini-tutor-rules.md](gemini-tutor-rules.md)).
- [ ] Mở Excalidraw (nếu vòng System Design) hoặc editor TypeScript trống không bật AI autocomplete (nếu vòng Coding).
- [ ] Mở [tracker/english-log.md](../tracker/english-log.md) và [templates/weekly-review.md](weekly-review.md).

### 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)
> "Today you are my Senior Backend interviewer at an international remote tech company. Run a 40-minute [behavioral / system design / coding] interview on [topic]. Ask tough follow-up questions about trade-offs and impact. Don't correct my English mid-interview. At the end, score me 1 to 5 on Clarity, Fluency, Technical Vocabulary, and Answer Structure with top fixes."

### 5. Timeline chi tiết theo phút (90 phút)

#### 0–45': Mock Interview với Gemini Live (Vai Interviewer)
- **0–3':** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–38':** Phỏng vấn chính thức (35 phút) dựa trên danh sách câu hỏi dưới đây:
  1. `[Câu hỏi mở / Đề bài chính]`
  2. `[Câu hỏi đào sâu về kỹ thuật / trade-off / failure mode]`
  3. `[Câu hỏi về tác động / quy mô / phối hợp nhóm]`
  4. `[Câu hỏi ngược: 1–2 câu bạn hỏi lại interviewer bằng tiếng Anh]`
- **38–45':** Debrief & Chấm điểm 1–5 theo 4 tiêu chí:
  - **Clarity (Rõ ràng):** `_/5`
  - **Fluency (Trôi chảy):** `_/5`
  - **Technical Vocabulary (Từ vựng kỹ thuật):** `_/5`
  - **Answer Structure (Cấu trúc câu trả lời):** `_/5`
  - Ghi lại 3 điểm cần cải thiện ngay vào `tracker/english-log.md`.

#### 45–90': Review Tuần & Tổng hợp Lỗi Tiếng Anh
- **45–65':** Điền phiếu review theo [templates/weekly-review.md](weekly-review.md).
- **65–80':** Quét toàn bộ [tracker/english-log.md](../tracker/english-log.md) trong tuần → tăng cột `Số lần lặp` cho lỗi trùng, chọn ra **Top 3 lỗi lặp lại nhiều nhất** để ghim vào phần *Repeat-after-me* tuần sau.
- **80–90':** Kiểm tra [tracker/dsa-log.md](../tracker/dsa-log.md) (các bài đến hạn ôn `+3d / +7d`) và cập nhật [tracker/progress.md](../tracker/progress.md).

### 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Bảng điểm 4 tiêu chí mock interview + ghi chú feedback.
- [ ] Phiếu weekly review hoàn chỉnh (lưu ngay trong file buổi D6 hoặc cuối mục ghi chú).
- [ ] Top 3 lỗi tiếng Anh lặp lại đã đánh dấu trong `tracker/english-log.md`.

### 7. Phiên bản rút gọn 45 phút (Khi Thứ 7 bận)
- **0–25':** Mock rút gọn 1 câu hỏi chính + 2 follow-up + chấm 4 tiêu chí (5').
- **25–45':** Điền nhanh 3 câu trong `weekly-review.md` và cập nhật `english-log.md` + `progress.md`.

---

## PHẦN B: CHỦ NHẬT — PROJECT AI PRODUCTION (`P<X>-W<XX>-D7`)

### 1. Header
- **Mã buổi:** `P<X>-W<XX>-D7`
- **Ngày:** `DD/MM/YYYY` (Chủ nhật)
- **Giai đoạn:** Giai đoạn [1 / 2 / 3 / 4]
- **Dự án:** **RunbookOps AI** — *AI Engineering Runbook & Incident Assistant*
- **Milestone:** `M<XX>` — [Tên cột mốc cụ thể]

### 2. Mục tiêu buổi học (Đo được)
1. [Đầu ra kỹ thuật chạy được cụ thể, VD: Implement endpoint X chạy pass integration test trên Docker Postgres].
2. [Đầu ra đo lường / vận hành, VD: Xuất được metric Y trên `/metrics` hoặc đo được Recall@5 trên 20 câu test].
3. Viết được 1 ghi chú **Design Decision (ADR ngắn)** bằng tiếng Anh giải thích *lựa chọn & trade-off* của tuần này.

### 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Chạy `docker compose up -d` và kiểm tra các service khỏe (`postgres`, `prometheus`, `grafana`...).
- [ ] Mở repo `runbookops-ai` và xem lại ghi chú ADR tuần trước.

### 4. Timeline chi tiết theo phút (90 phút)
- **0–10' — Scope & Design Check:** Đọc lại mục tiêu Milestone, chốt giao diện TypeScript / schema trước khi viết code. *(Có thể dùng Claude Code để review thiết kế, không phó mặc quyết định kiến trúc).*
- **10–65' — Implementation (Task cụ thể):**
  - [ ] Task 1: [...]
  - [ ] Task 2: [...]
  - [ ] Task 3: [Viết unit/integration test hoặc script benchmark kiểm chứng]
- **65–75' — Verification (Kiểm tra Definition of Done):** Chạy test, kiểm tra log/metric/DB thực tế.
- **75–90' — Design Decision Note (Tiếng Anh) & Git Commit:**
  - Viết 5–8 dòng tiếng Anh vào `docs/adr/` hoặc `CHANGELOG.md` theo khung: *Context → Decision → Alternatives Considered → Trade-offs / Failure Modes*.
  - Commit code sạch lên Git và cập nhật [tracker/progress.md](../tracker/progress.md).

### 5. Định nghĩa "Xong" (Definition of Done)
- [ ] Code TypeScript compile sạch (`tsc --noEmit`), không có lỗi lint nghiêm trọng.
- [ ] Test hoặc lệnh kiểm chứng (`curl` / `vitest` / SQL query / k6) chạy thành công và lưu bằng chứng output.
- [ ] Có tối thiểu 1 commit sạch và 1 đoạn Design Decision viết bằng tiếng Anh.

### 6. Tự kiểm tra (3 câu hỏi)
1. Nếu interviewer hỏi *"Why did you design [component] this way instead of [alternative]?"*, bạn có trả lời trôi chảy bằng tiếng Anh trong 60 giây được không?
2. Thành phần vừa làm sẽ hỏng như thế nào (failure mode) khi tải tăng 10× hoặc LLM API bị timeout/429?
3. Có thể tái lập toàn bộ thay đổi hôm nay trên máy sạch chỉ bằng `docker compose up` và 1 lệnh test không?

### 7. Phiên bản rút gọn 45 phút (Khi Chủ nhật bận)
- **0–35':** Chỉ hoàn thành **Task 1 (cốt lõi)** chạy được end-to-end ở mức tối thiểu (MVP slice) + 1 test smoke.
- **35–45':** Viết 3–4 câu Design Decision bằng tiếng Anh + commit + ghi phần còn dở sang đầu tuần sau trong `tracker/progress.md`.
