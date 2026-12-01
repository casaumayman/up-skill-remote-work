# P1-W03-D6 — Mock Interview #3 (Behavioral: Production Bug & Ownership) + Review Tuần 03

## 1. Header
- **Mã buổi:** `P1-W03-D6`
- **Ngày:** `26/12/2026` (Thứ 7)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 03)
- **Hình thức Mock hôm nay:** Behavioral Interview (luân phiên với SD Mini Tuần 02)
- **Chủ đề Mock:** Xử lý sự cố Production nghiêm trọng, Debug hệ thống khó & Tinh thần Ownership (tập kể theo khung STAR ngắn)
- **Nối mạch học:** Rèn kể chuyện sự cố thật bằng tiếng Anh (đặt nền cho kho 8 STAR stories ở GĐ 3) → Rút ra Top 3 lỗi tiếng Anh cho Tuần 04 trước kỳ **Checkpoint Tháng 1**.

---

## 2. Mục tiêu buổi học (Đo được)
1. **Trả lời được 3 câu hỏi Behavioral** trong 40 phút với Gemini Live theo đúng cấu trúc **STAR** (Situation → Task → Action → Result + Reflection) hoàn toàn bằng tiếng Anh.
2. **Đạt điểm ≥ 3.0/5** (hoặc tăng so với Mock #1 Behavioral ngày `12/12/2026`) ở tiêu chí **Answer Structure** và **Clarity**.
3. **Hoàn tất Weekly Review Tuần 03**, cập nhật *Active Drill Queue* trong `tracker/english-log.md` và ôn `+3d` bài *Sliding Window (2)*.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live (đã áp dụng [templates/gemini-tutor-rules.md](../../templates/gemini-tutor-rules.md)).
- [ ] Chuẩn bị nháp nhanh 3 gạch đầu dòng (chỉ từ khoá, KHÔNG viết thành văn đọc thuộc lòng) về:
  1. Một bug/sự cố production khó nhất bạn từng xử lý (VD: lỗi DB/Lambda/Docker/deploy/monitoring).
  2. Một lần bạn chủ động phát hiện và khắc phục vấn đề trước khi khách hàng báo lỗi (Ownership).
- [ ] Mở [tracker/english-log.md](../../tracker/english-log.md), [tracker/dsa-log.md](../../tracker/dsa-log.md) và [templates/weekly-review.md](../../templates/weekly-review.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you are my Senior Engineering Manager interviewer at an international remote tech company. Run a 40-minute behavioral interview focused on production incidents, debugging tough bugs, and technical ownership. Probe me on root cause, my personal role, and preventive actions. Don't correct me mid-interview. At the end, score me 1 to 5 on Clarity, Fluency, Technical Vocabulary, and Answer Structure."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–45': Mock Interview #3 với Gemini Live (Vai Interviewer)
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–38' — Phỏng vấn Behavioral (35 phút):**
  Tập trả lời mỗi câu trong **2.5 – 3 phút** theo khung *Hook (1 câu) → Situation → Task → Action (dùng "I") → Result (có số liệu) → What I'd do differently*:
  1. *"Tell me about the toughest production outage or bug you've ever debugged. How did you isolate the root cause?"*
  2. *"Tell me about a time you noticed a hidden reliability or performance risk that nobody asked you to fix, and you took ownership of it."*
  3. *"Tell me about a mistake you made in production. What happened, and how did you prevent it from happening again?"* *(Nhắc nhở: công ty nước ngoài cực thích ứng viên nhận trách nhiệm thẳng thắn, blameless postmortem, và biến lỗi thành guardrail tự động trong CI/CD hoặc alert!)*
  4. **Hỏi ngược interviewer (1–2 câu):**
     - *"How does your team run incident postmortems and track follow-up action items?"*
- **38–45' — Chấm điểm & Debrief (So sánh với Mock #1 & Mock #2):**
  - **Clarity (Rõ ràng):** `__/5` *(Mock #1: `__` · Mock #2: `__`)*
  - **Fluency (Trôi chảy):** `__/5` *(Mock #1: `__` · Mock #2: `__`)*
  - **Technical Vocabulary (Từ vựng kỹ thuật):** `__/5` *(Mock #1: `__` · Mock #2: `__`)*
  - **Answer Structure (Cấu trúc câu trả lời):** `__/5` *(Mock #1: `__` · Mock #2: `__`)*
  - Chép Top 3 lỗi/gợi ý phrasing tự nhiên vào `tracker/english-log.md`.

---

### 45–90': Review Tuần 03 & Tổng hợp Lỗi Tiếng Anh
- **45–65' — Điền Phiếu Weekly Review Tuần 03** theo [templates/weekly-review.md](../../templates/weekly-review.md).
- **65–80' — Tổng hợp lỗi tiếng Anh lặp lại (`tracker/english-log.md`):**
  - Cập nhật `Active Drill Queue` cho Tuần 04 (tuần cuối Tháng 1 trước Checkpoint!).
  - Chú ý đặc biệt các lỗi thì quá khứ (`-ed`, *past tense*) — rất hay mắc khi kể chuyện Behavioral!
- **80–90' — Kiểm tra DSA Spaced Repetition & Progress:**
  - Ôn nhanh miệng (+3d) 2 bài từ `P1-W03-D3` (`23/12`): *Longest Repeating Character Replacement* (`len - maxFreq <= k`) và *Permutation in String* (`matches === 26`).
  - Đánh dấu `+3d` trong [tracker/dsa-log.md](../../tracker/dsa-log.md) và cập nhật `P1-W03-D6` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Bảng điểm 4 tiêu chí Mock #3 so sánh với Mock #1 & #2 + ghi chú 3 cải thiện.
- [ ] Phiếu Weekly Review Tuần 03 hoàn chỉnh.
- [ ] `Active Drill Queue` mới cho Tuần 04 trong `tracker/english-log.md` + cập nhật `dsa-log.md` & `progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Khi kể về sự cố production, bạn có giữ được thì quá khứ (*past tense*) nhất quán suốt câu chuyện không, hay bị nhảy lộn sang thì hiện tại?
2. Câu chuyện lỗi production của bạn có chốt bằng **hệ thống phòng ngừa bền vững** (alert, automated test, runbook, CI check) thay vì chỉ "tôi sẽ cẩn thận hơn" không?
3. Nhìn lại 3 tuần qua, lỗi phát âm/ngữ pháp nào đã giảm rõ rệt và lỗi nào vẫn lì lợm nhất cần dồn lực ở Tuần 04?

---

## 8. Phiên bản rút gọn 45 phút (Khi Thứ 7 bận)
- **0–25':** Mock rút gọn 2 câu (*Toughest production bug* + *Mistake in production*) + 5' chấm điểm 4 tiêu chí.
- **25–45':** Điền nhanh 3 câu trong `weekly-review.md`, cập nhật `english-log.md` & `progress.md` (`[~]` bản 45').
