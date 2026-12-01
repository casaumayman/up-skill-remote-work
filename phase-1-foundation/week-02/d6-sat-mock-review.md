# P1-W02-D6 — Mock Interview #2 (System Design Mini: Caching) + Review Tuần 02

## 1. Header
- **Mã buổi:** `P1-W02-D6`
- **Ngày:** `19/12/2026` (Thứ 7)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 02)
- **Hình thức Mock hôm nay:** System Design Mini (Focused Architecture Discussion — luân phiên với Behavioral Tuần 01)
- **Chủ đề Mock:** Thiết kế chiến lược Caching & High Availability cho Read-Heavy Configuration / Runbook API
- **Nối mạch học:** Kiểm chứng thực chiến toàn bộ kiến thức Networking/LB (W01-D4), Data Models (W02-D2), Caching (W02-D4) bằng tiếng Anh → Rút ra điểm cần sửa cho Tuần 03.

---

## 2. Mục tiêu buổi học (Đo được)
1. **Trình bày được trọn vẹn 40 phút** System Design Mini bằng tiếng Anh với Gemini Live (có cấu trúc rõ ràng: Requirements → High-Level → Deep Dive → Trade-offs) mà không phải dịch qua tiếng Việt.
2. **Cải thiện hoặc giữ vững** điểm 4 tiêu chí (`Clarity`, `Fluency`, `Technical Vocabulary`, `Answer Structure`) so với điểm baseline Mock #1 (`12/12/2026`).
3. **Hoàn tất Weekly Review Tuần 02**, cập nhật Top 3 lỗi vào *Active Drill Queue* trong `tracker/english-log.md` và ôn lại `+3d` bài *3Sum* & *Container With Most Water*.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live (đã áp dụng [templates/gemini-tutor-rules.md](../../templates/gemini-tutor-rules.md)).
- [ ] Mở **Excalidraw** trống (KHÔNG mở sơ đồ cũ của Thứ 5 để luyện vẽ lại từ đầu).
- [ ] Mở [tracker/english-log.md](../../tracker/english-log.md), [tracker/dsa-log.md](../../tracker/dsa-log.md) và [templates/weekly-review.md](../../templates/weekly-review.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you are my Staff Engineer interviewer at a remote tech company. Run a 40-minute system design discussion on caching and scaling a read-heavy API backed by PostgreSQL. Probe me on cache invalidation, stampedes, and failure modes. Don't correct my English mid-interview. At the end, score me 1 to 5 on Clarity, Fluency, Technical Vocabulary, and Answer Structure."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–45': Mock Interview #2 với Gemini Live (Vai Interviewer)
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–38' — Phỏng vấn System Design Mini (35 phút):**
  Chủ động dẫn dắt như một ứng viên Senior (đừng chờ interviewer mớm từng bước!):
  1. **Làm rõ đề bài (5'):** Hỏi ngược interviewer về Read/Write ratio, SLA/p99 latency, mức độ chấp nhận stale reads, kích thước payload & lượng traffic.
  2. **Kiến trúc tổng thể (10'):** Vẽ nhanh `Client → CDN → L7 LB → Stateless API → Redis → Postgres` và giải thích luồng đọc/ghi.
  3. **Trả lời sâu các câu xoáy (15'):**
     - *"Walk me through what happens when a record is updated. Why delete vs overwrite the cache?"*
     - *"A viral incident causes 50,000 requests/second to hit one expired runbook key. How do you protect Postgres?"*
     - *"What if the Redis cluster goes completely dark during peak traffic?"*
     - *"Where would you store flexible metadata—normalized columns or JSONB—and how would that affect your queries?"*
  4. **Hỏi ngược interviewer (5'):** Chuẩn bị 1–2 câu hỏi kỹ thuật ngắn bằng tiếng Anh.
- **38–45' — Chấm điểm & Debrief (So sánh với Mock #1):**
  - **Clarity (Rõ ràng):** `__/5` *(Mock #1: `__/5`)*
  - **Fluency (Trôi chảy):** `__/5` *(Mock #1: `__/5`)*
  - **Technical Vocabulary (Từ vựng kỹ thuật):** `__/5` *(Mock #1: `__/5`)*
  - **Answer Structure (Cấu trúc câu trả lời):** `__/5` *(Mock #1: `__/5`)*
  - Chép Top 3 lỗi / góp ý vào `tracker/english-log.md`.

---

### 45–90': Review Tuần 02 & Tổng hợp Lỗi Tiếng Anh
- **45–65' — Điền Phiếu Weekly Review Tuần 02** theo [templates/weekly-review.md](../../templates/weekly-review.md) (so sánh tiến bộ từng cột với Tuần 01).
- **65–80' — Tổng hợp lỗi tiếng Anh lặp lại (`tracker/english-log.md`):**
  - Kiểm tra 3 lỗi trong *Active Drill Queue* tuần 01: lỗi nào đã sạch 3 buổi liên tiếp thì đánh dấu `[Đã khắc phục]`, thay bằng lỗi mới có `Số lần lặp ≥ 2`.
- **80–90' — Kiểm tra DSA Spaced Repetition & Progress:**
  - Ôn nhanh miệng (+3d) bài từ `P1-W02-D3` (`16/12`): *3Sum* (vì sao cần `(a, b) => a - b` & 2 điểm skip duplicate) và *Container With Most Water*.
  - Đánh dấu `+3d` trong [tracker/dsa-log.md](../../tracker/dsa-log.md) và hoàn tất `P1-W02-D6` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Sơ đồ Excalidraw vẽ mới trong lúc mock + Bảng điểm 4 tiêu chí so sánh với Mock #1.
- [ ] Phiếu Weekly Review Tuần 02 hoàn chỉnh.
- [ ] Cập nhật `Active Drill Queue` trong `tracker/english-log.md`, dấu `+3d` trong `tracker/dsa-log.md`, và `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong lúc mock System Design, bạn có chủ động đặt câu hỏi làm rõ yêu cầu (requirements) trước khi lao vào vẽ kiến trúc không?
2. Khi bị interviewer hỏi xoáy về failure mode (Redis down / Stampede), bạn có trình bày theo cấu trúc *Vấn đề → Giải pháp → Trade-off* không?
3. Điểm nào trong 4 tiêu chí tiếng Anh hiện đang thấp nhất để bạn ưu tiên cải thiện ở Tuần 03?

---

## 8. Phiên bản rút gọn 45 phút (Khi Thứ 7 bận)
- **0–25':** Mock System Design rút gọn 20' (Requirements + High-level + 1 Deep dive về Cache Invalidation/Stampede) + 5' chấm điểm 4 tiêu chí.
- **25–45':** Trả lời nhanh 3 câu trong `weekly-review.md`, cập nhật `english-log.md` và `progress.md` (`[~]` bản 45').
