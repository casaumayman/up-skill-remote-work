# P1-W04-D6 — Checkpoint Tháng 1 (Phần 1: Speaking 5') + Tổng Kết Tháng 1

## 1. Header
- **Mã buổi:** `P1-W04-D6`
- **Ngày:** `02/01/2027` (Thứ 7)
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Cuối Tháng 1, Tuần 04)
- **Hình thức:** **Checkpoint Tháng 1 — Phần 1 (Speaking 5 phút + Interviewer Follow-up)** & **Monthly Review Tháng 1**
- **Tài liệu đề kiểm tra:** [checkpoints/month-01.md](../../checkpoints/month-01.md)
- **Nối mạch học:** Đo lường thực chất tiến bộ tiếng Anh sau 4 tuần đầu tiên → Chốt thống kê lỗi tháng 1 trong `tracker/english-log.md` để tinh chỉnh giáo án Block Tháng 2 (W05–W08).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích mạch lạc trong đúng 5 phút liên tục bằng tiếng Anh** 1 chủ đề kỹ thuật bất kỳ của Tháng 1 (bốc thăm ngẫu nhiên từ 6 chủ đề trong `checkpoints/month-01.md`) và trả lời 4–5 câu follow-up sâu từ Gemini Live.
2. **Đạt điểm tổng kết Speaking Tháng 1** trên 4 tiêu chí (`Clarity`, `Fluency`, `Technical Vocabulary`, `Answer Structure`) và đối chiếu rõ delta so với Mock #1 (`12/12/2026`).
3. **Hoàn tất bảng thống kê lỗi Tháng 1** trong `tracker/english-log.md`, cập nhật bảng Pattern yếu trong `tracker/dsa-log.md` và điền kết quả Phần 1 vào `tracker/progress.md`.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở [checkpoints/month-01.md](../../checkpoints/month-01.md) (chỉ xem **Phần 1 — Speaking 5 phút**, KHÔNG xem trước 3 bài DSA của ngày mai!).
- [ ] Bốc thăm ngẫu nhiên 1 số từ 1 đến 6 (VD: dùng `shuf -i 1-6 -n 1` trên terminal) để chọn đúng 1 chủ đề thi Speaking 5 phút.
- [ ] Mở Gemini Live (đã áp dụng [templates/gemini-tutor-rules.md](../../templates/gemini-tutor-rules.md)), mở Excalidraw (nếu muốn vẽ nháp minh hoạ khi nói) và đồng hồ bấm giờ 5 phút.

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you are my Staff Engineer interviewer for my Month 1 checkpoint. I'll explain [TOPIC] for 5 minutes uninterrupted. Then ask five tough senior follow-ups on trade-offs and failure modes. At the end, score me 1 to 5 on Clarity, Fluency, Technical Vocabulary, and Answer Structure, plus top 3 weaknesses."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–45': Checkpoint Tháng 1 (Phần 1) — Speaking 5' + Deep-Dive Q&A với Gemini Live
- **0–3' — Bốc thăm & Khởi động:** Chạy chọn ngẫu nhiên 1 chủ đề trong Phần 1 của [checkpoints/month-01.md](../../checkpoints/month-01.md), đọc to đoạn mở đầu ở Mục 4 (thay `[TOPIC FROM DRAW]` bằng tên chủ đề vừa bốc).
- **3–8' — Trình bày độc thoại 5 phút (Không nhìn note!):**
  - Áp dụng cấu trúc: *1-sentence overview (30s) → Everyday Feynman analogy (60s) → Core mechanism & technical details (120s) → Production trade-offs & real lab numbers (90s)*.
- **8–35' — Trả lời 5 câu Follow-up xoáy (27 phút):**
  - Trả lời như trong buổi phỏng vấn thật: tạm dừng 3–5 giây suy nghĩ nếu cần (*"That's a great question—let me think for a second about the trade-off here..."*) thay vì nói ậm ừ rời rạc.
- **35–45' — Chấm điểm & Ghi nhận Checkpoint Speaking Tháng 1:**
  - **Chủ đề đã bốc:** `[...]`
  - **Clarity (Rõ ràng):** `__/5` *(Mock #1: `__` → Delta: `+/-__`)*
  - **Fluency (Trôi chảy):** `__/5` *(Mock #1: `__` → Delta: `+/-__`)*
  - **Technical Vocabulary (Từ vựng kỹ thuật):** `__/5` *(Mock #1: `__` → Delta: `+/-__`)*
  - **Answer Structure (Cấu trúc câu trả lời):** `__/5` *(Mock #1: `__` → Delta: `+/-__`)*
  - Yêu cầu tutor tóm tắt 3 lỗi lặp lại lớn nhất và ghi vào `tracker/english-log.md`.

---

### 45–90': Monthly Review Tháng 1 & Tổng hợp Tracker
- **45–60' — Weekly Review Tuần 04** theo [templates/weekly-review.md](../../templates/weekly-review.md).
- **60–75' — Tổng kết Tháng 1 trong `tracker/english-log.md`:**
  - Điền hàng **Tháng 1 (W01–W04)** ở cuối file `tracker/english-log.md` (*Top lỗi phát âm / Top lỗi ngữ pháp / Top mẫu câu cần tự nhiên hơn*).
  - Làm mới *Active Drill Queue* chuẩn bị cho Tuần 05.
- **75–85' — Tổng kết Tháng 1 trong `tracker/dsa-log.md`:**
  - Điền số bài đã làm và tỉ lệ tự giải ≤ 25' cho 4 pattern của Tháng 1 (*Arrays & Hashing, Two Pointers, Sliding Window, Stack / Monotonic Stack*).
  - Ôn nhanh miệng (+3d) bài `P1-W04-D3` (*Daily Temperatures* & *Car Fleet*).
- **85–90' — Cập nhật [tracker/progress.md](../../tracker/progress.md):**
  - Ghi điểm Speaking Tháng 1 vào bảng **Tổng hợp điểm Checkpoint theo Tháng** và đánh dấu `P1-W04-D6`.

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Điểm 4 tiêu chí Speaking 5' của Checkpoint Tháng 1 + so sánh delta với Mock #1.
- [ ] Hàng tổng kết **Tháng 1** đã điền đầy đủ trong `tracker/english-log.md` và 4 dòng pattern đầu tiên trong `tracker/dsa-log.md`.
- [ ] Cập nhật `tracker/progress.md` và phiếu review Tuần 04.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. So với ngày đầu tiên (`07/12/2026`), bạn có duy trì được 5 phút nói liên tục mà không bị bí từ hoàn toàn hay phải dịch thầm từng từ không?
2. Bạn đã nhận diện rõ pattern DSA nào trong 4 pattern Tháng 1 còn chậm hoặc hay dính lỗi edge case để ưu tiên ôn trong Tháng 2 chưa?
3. Nhịp học 90 phút buổi tối suốt 4 tuần qua có bền vững với công việc full-time của bạn không (số buổi 90' vs bản 45')?

---

## 8. Phiên bản rút gọn 45 phút (Khi Thứ 7 bận)
- **0–25':** Thi Speaking 5' trọn vẹn + 2 câu follow-up (15') + chấm 4 tiêu chí (5'). *(Không cắt phần 5 phút độc thoại!)*
- **25–45':** Điền nhanh hàng tổng kết Tháng 1 trong `english-log.md`, `dsa-log.md` và `progress.md` (`[~]` bản 45').
