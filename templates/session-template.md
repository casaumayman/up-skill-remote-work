# [MÃ BUỔI — VD: P1-W01-D1] — [CHỦ ĐỀ BUỔI HỌC]

## 1. Header
- **Mã buổi:** `P1-WXX-DX`
- **Ngày:** `DD/MM/YYYY`
- **Thứ:** Thứ [2 / 3 / 4 / 5]
- **Giai đoạn:** Giai đoạn [1 / 2 / 3 / 4] — [Tên giai đoạn]
- **Chủ đề:** [Tên chủ đề cụ thể]
- **Nối mạch học:** Ôn lại kiến thức từ `[MÃ BUỔI TRƯỚC]` → Chuẩn bị cho `[MÃ BUỔI SAU]`

---

## 2. Mục tiêu buổi học (Đo được)
> 2–3 mục tiêu đo được, bắt đầu bằng động từ hành động (Giải được..., Giải thích được..., Chạy và đo được..., Viết được...). Không dùng mục tiêu mơ hồ kiểu "hiểu về...".

1. [Mục tiêu 1 — có tiêu chí đo cụ thể, VD: Giải được bài X bằng pattern Y trong ≤ 20 phút và đạt O(n) time]
2. [Mục tiêu 2 — có tiêu chí nói tiếng Anh cụ thể, VD: Giải thích bằng tiếng Anh trong 3 phút vì sao Z giúp...]
3. [Mục tiêu 3 — nếu có]

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live (đã áp dụng [gemini-tutor-rules.md](gemini-tutor-rules.md)).
- [ ] Kiểm tra 2–3 lỗi lặp lại gần nhất trong [tracker/english-log.md](../tracker/english-log.md) để chèn vào phần Repeat-after-me.
- [ ] Mở công cụ/tài liệu buổi học: [LeetCode + editor TS / Docker Postgres + `psql` / Excalidraw / Chương sách cụ thể].

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "[Viết tối đa 60 từ tiếng Anh nêu rõ: vai trò tutor, chủ đề hôm nay, danh sách cụm từ cần drill, phần Feynman 3 phút, yêu cầu để nói hết rồi sửa tối đa 3 lỗi quan trọng nhất và bắt lặp lại.]"

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Mở Gemini Live, đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  Tutor đọc từng câu/cụm từ dưới đây, bạn nhại lại và để tutor sửa âm cuối, trọng âm, ngữ điệu. *(Ưu tiên ghép thêm 2 lỗi có `Số lần lặp ≥ 2` từ `tracker/english-log.md`)*:
  1. `"[Thuật ngữ / Câu kỹ thuật 1]"`
  2. `"[Thuật ngữ / Câu kỹ thuật 2]"`
  3. `"[Thuật ngữ / Câu kỹ thuật 3]"`
  4. `"[Thuật ngữ / Câu kỹ thuật 4]"`
  5. `"[Thuật ngữ / Câu kỹ thuật 5]"`
  6. `"[Từ/Câu lấy từ tracker/english-log.md có số lần lặp ≥ 2]"`
- **10–25' — Feynman bằng tiếng Anh (3 phút nói + sửa tối đa 3 lỗi + 2–3 câu follow-up):**
  - **Nhiệm vụ:** Giải thích kiến thức buổi trước (`[Chủ đề buổi trước]`) trong **3 phút** theo khung *Ví dụ đời thường → Khái niệm cốt lõi → Ví dụ kỹ thuật*. Để tutor nghe hết rồi mới sửa tối đa 3 lỗi lớn nhất và bắt nói lại câu đã sửa.
  - **Thuật ngữ / cụm từ bắt buộc dùng (5–8 cụm):**
    - `term 1`, `term 2`, `term 3`, `term 4`, `term 5`, `term 6`
  - **Câu gợi ý mở ý (3–5 câu mẫu):**
    - *"At a high level, [concept] solves the problem of..."*
    - *"Think of it like [everyday analogy]..."*
    - *"In production, the main trade-off is between [X] and [Y]."*
    - *"If we skip this, the failure mode would be..."*
  - **2–3 câu follow-up kiểu interviewer (dự phòng nếu cần nhắc tutor hỏi):**
    1. *"[Follow-up question 1]"*
    2. *"[Follow-up question 2]"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up. Please summarize my mistakes into Pronunciation, Grammar, and Natural Phrasing."* Chép ngay vào [tracker/english-log.md](../tracker/english-log.md).

---

### 30–35': Ôn tập lặp lại ngắt quãng (Spaced Repetition)
- **Ôn lại buổi 3 ngày trước (`[MÃ BUỔI]`):** [Nêu chính xác 1 bài DSA / 1 câu SQL / 1 khái niệm cần tự nhớ lại không nhìn note trong 2 phút].
- **Ôn lại buổi 7 ngày trước (`[MÃ BUỔI]`):** [Nêu chính xác 1 bài DSA / 1 khái niệm cần tự giải thích lại trong 2–3 phút].

---

### 35–80': Nội dung chính (45 phút)

> *(Tùy loại buổi học sẽ điền đúng 1 trong 3 khung sau:)*

- **Nếu là buổi DSA:**
  - **Bài 1 (Chính):** [Tên bài NeetCode 150] — Pattern: `[Tên pattern]`
  - **Bài 2 (Chính / Mở rộng):** [Tên bài NeetCode 150] — Pattern: `[Tên pattern]`
  - **Gợi ý từng bước (KHÔNG đưa lời giải sẵn):** Hint 1 (brute force) → Hint 2 (bottleneck) → Hint 3 (data structure / invariant).
  - **Quy tắc 25 phút:** Bí quá 25 phút → xem ý tưởng lời giải → đóng lại → tự code lại bằng TypeScript → ghi lịch làm lại vào `tracker/dsa-log.md`.
  - **Nói to bằng tiếng Anh khi code (mẫu câu):**
    - *"Let me first clarify the input constraints and edge cases..."*
    - *"A brute-force approach would take O(n²); we can optimize this to O(n) using..."*
    - *"Let me dry-run this with a small example to verify pointer boundaries."*

- **Nếu là buổi Backend (DDIA / Postgres) hoặc AI Systems:**
  - **Giải thích Feynman ngắn (10'):** Ví dụ đời thường → Khái niệm → Ví dụ kỹ thuật.
  - **Phần đọc cụ thể (10'):** [Tên sách/tài liệu, chương/mục cụ thể].
  - **Bài thực hành chạy local trên Docker Postgres / Node TS (25'):** Các lệnh SQL / script cụ thể để chạy, đo lường (`EXPLAIN (ANALYZE, BUFFERS)`, `pg_locks`, benchmark...) và ghi lại kết quả.

- **Nếu là buổi System Design:**
  - **Đề bài:** [Mô tả ngắn gọn bài toán].
  - **Khung trình bày 7 bước (45' tự nói tiếng Anh + vẽ Excalidraw):**
    1. Requirements (Functional & Non-functional — 5')
    2. Back-of-the-envelope Estimation (5')
    3. Core APIs (5')
    4. Data Model & Storage (5')
    5. High-Level Architecture (10')
    6. Deep Dive (10')
    7. Trade-offs & Bottlenecks (5')
  - **Các câu interviewer hay hỏi xoáy:** [3–4 câu hỏi Senior-level].

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh** (chốt ý chính học được hôm nay & 1 trade-off quan trọng).
2. **Cập nhật tracker:**
   - Đánh dấu tiến độ trong [tracker/progress.md](../tracker/progress.md).
   - *(Nếu buổi DSA)* Ghi bài tập, thời gian và lịch ôn `+3d / +7d / +21d` vào [tracker/dsa-log.md](../tracker/dsa-log.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Log lỗi tiếng Anh hôm nay đã cập nhật vào `tracker/english-log.md`.
- [ ] [File code TypeScript pass test / Output `EXPLAIN ANALYZE` / Ảnh sơ đồ Excalidraw / Ghi chú kỹ thuật].
- [ ] 3 câu tóm tắt bằng tiếng Anh + đã đánh dấu `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. [Câu hỏi kiểm tra trực tiếp Mục tiêu 1]
2. [Câu hỏi kiểm tra trực tiếp Mục tiêu 2]
3. [Câu hỏi về trade-off hoặc edge case ở mức Senior]

---

## 8. Phiên bản rút gọn 45 phút (Dùng khi hôm đó bận / tăng ca)
> **Nguyên tắc:** Không bao giờ bỏ Speaking tiếng Anh.
- **0–20':** Gemini Live rút gọn — đọc mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Nội dung chính tối giản — [VD: chỉ giải Bài 1 DSA / chỉ chạy 1 query lab Postgres cốt lõi / chỉ vẽ High-Level + 1 Deep Dive trên Excalidraw].
- **40–45':** Viết 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (ghi chú `45m abridged`).
