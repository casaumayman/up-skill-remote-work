# P1-W03-D3 — DSA: Sliding Window (2)

## 1. Header
- **Mã buổi:** `P1-W03-D3`
- **Ngày:** `23/12/2026`
- **Thứ:** Thứ 4
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 03)
- **Chủ đề:** DSA — Sliding Window (2): *Longest Repeating Character Replacement*, *Permutation in String* *(+ mở rộng: Minimum Window Substring)*
- **Nối mạch học:** Ôn lại *B-Tree vs LSM-Tree & WAL* từ `P1-W03-D2` (`22/12/2026`) & *3Sum / Container With Most Water* (-7d: `16/12/2026`) → Chuẩn bị Feynman *Frequency Map trong Sliding Window* ở `P1-W03-D4` (`24/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** *Longest Repeating Character Replacement* và *Permutation in String* bằng TypeScript đạt O(n) time (dùng mảng tần suất 26 chữ cái) trong ≤ 45 phút, không bật AI autocomplete.
2. **Giải thích được bằng tiếng Anh trong 3 phút** vì sao B-Tree index giúp query nhanh hơn, so sánh B-Tree vs LSM-Tree và nêu vai trò của WAL (có dẫn chứng số liệu thật từ lab 1M rows hôm qua!).
3. **Phân biệt và áp dụng đúng** 2 biến thể Sliding Window: cửa sổ **cố định** (*fixed-size*, Bài 2) và cửa sổ **co giãn** (*variable-size*, Bài 1).

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + kiểm tra *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: database B-tree indexing and sliding window frequency maps. First, drill me on six technical phrases. Then I'll explain why B-tree indexes speed up queries and compare B-trees with LSM-trees for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"A fixed-size sliding window shifts one step right by adding the incoming character and removing the outgoing one."` *(chú ý `IN-com-ing`, `OUT-go-ing`)*
  2. `"We maintain a running count of matching character frequencies so each step stays O of 1."` *(chú ý `FRE-quen-cies`)*
  3. `"The number of replacements needed equals the window length minus the highest frequency."` *(chú ý `re-PLACE-ments`, `E-quals`)*
  4. `"Because the alphabet size is fixed at twenty-six, the frequency array uses constant space."`
  5. `"Postgres skips an index when selectivity is too low because sequential disk reads beat random page lookups."`
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W03-D2`):**
  - **Nhiệm vụ:** Giải thích trong 3 phút: **Vì sao B-Tree index giúp query nhanh hơn** (ví dụ mục lục nhiều tầng → 1M rows chỉ sâu 3 tầng → giảm từ quét hàng nghìn page xuống vài page), **vai trò của WAL**, và **so sánh nhanh B-Tree vs LSM-Tree**. *(Nhớ trích số liệu bạn tự đo hôm qua!)*
  - **Thuật ngữ / cụm từ bắt buộc dùng (7 cụm):**
    - `B-tree`, `tree depth`, `sequential scan`, `write-ahead log`, `LSM-tree`, `compaction`, `selectivity`
  - **Câu gợi ý mở ý:**
    - *"Think of a B-tree like a multi-level book index where each 8 KB page holds hundreds of sorted keys."*
    - *"In my one-million-row Postgres lab yesterday, the B-tree was only three levels deep, cutting query time from [X]ms down to [Y]ms."*
    - *"Unlike B-trees, LSM-trees append writes sequentially for higher write throughput, trading off background compaction overhead."*
    - *"Postgres also logs every change to the WAL first so an unexpected crash never corrupts index pages."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"Why didn't Postgres use your index on the `status` column when querying `status = 'paid'`?"*
    2. *"What are the downsides of putting B-tree indexes on every single column of a write-heavy table?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W02-D3` — `16/12/2026`):** Nhẩm nhanh không nhìn code: 2 điểm skip duplicate trong *3Sum* và chứng minh greedy của *Container With Most Water*. Đánh dấu `+7d` trong `tracker/dsa-log.md`.
- **Ôn buổi 2 ngày trước (`P1-W03-D1` — `21/12/2026`):** Tự nhắc lại edge case `"abba"` của *Longest Substring Without Repeating Characters*.

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Hai bài hôm nay thuộc nhóm Medium rất hay gặp ở vòng sàng lọc công ty nước ngoài. Nếu bí quá 25 phút ở 1 bài → xem ý tưởng, đóng lại, tự code lại hoàn chỉnh và ghi ôn `+3d`. **Nói to bằng tiếng Anh khi code.**

#### Bài 1 (23 phút): Longest Repeating Character Replacement (LeetCode 424)
- **Pattern:** Variable-Size Sliding Window + Frequency Count (`windowLen - maxFreq <= k`)
- **Khởi tạo TypeScript:**
  ```ts
  function characterReplacement(s: string, k: number): number {
    // Only uppercase English letters 'A'-'Z' -> Int32Array(26)
  }
  ```
- **Gợi ý từng bước:**
  1. Xét một cửa sổ `[left, right]` độ dài `len = right - left + 1`. Để biến cả cửa sổ thành cùng 1 ký tự tốn ít phép thay thế nhất, bạn nên giữ lại ký tự nào? Chính là ký tự xuất hiện **nhiều nhất** (`maxFreq`)!
  2. Số ký tự phải thay thế là `len - maxFreq`. Vậy cửa sổ **hợp lệ** khi và chỉ khi: `len - maxFreq <= k`.
  3. Khi `len - maxFreq > k`, giảm tần suất `s[left]` và tăng `left++`.
  4. **Chi tiết hay bị hỏi xoáy:** Tại sao khi thu hẹp `left++`, ta **không cần** tính lại `maxFreq` (giữ nguyên `maxFreq` lịch sử lớn nhất) mà kết quả vẫn chính xác và giảm được O(26·n) về đúng O(n)? *(Vì ta chỉ quan tâm đến cửa sổ DÀI HƠN kỷ lục cũ; muốn cửa sổ dài hơn thì `maxFreq` bắt buộc phải vượt kỷ lục cũ!)*

#### Bài 2 (22 phút): Permutation in String (LeetCode 567)
- **Pattern:** Fixed-Size Sliding Window (`windowSize = s1.length`) + `matches` Counter (O(n))
- **Khởi tạo TypeScript:**
  ```ts
  function checkInclusion(s1: string, s2: string): boolean {
    // Return true if any permutation of s1 is a substring of s2
  }
  ```
- **Gợi ý từng bước:**
  1. Guard clause: nếu `s1.length > s2.length` → `false`.
  2. Một chuỗi con của `s2` là hoán vị của `s1` khi và chỉ khi nó có **đúng độ dài `s1.length`** và có **bảng tần suất 26 chữ cái giống hệt `s1`**.
  3. Cách 1 (đơn giản, O(26 · n)): trượt cửa sổ cố định kích thước `s1.length`, mỗi bước cộng ký tự mới vào, trừ ký tự vừa rời cửa sổ, rồi so sánh 2 mảng 26 phần tử.
  4. Cách 2 (tối ưu O(n) chuẩn): duy trì biến `matches` (đếm bao nhiêu chữ cái trong 26 chữ cái hiện có `s1Count[i] === s2Count[i]`). Khi `matches === 26` → trả về `true` ngay lập tức!

#### Bài mở rộng (Chỉ làm nếu còn dư thời gian hoặc luyện thêm cuối tuần): Minimum Window Substring (LeetCode 76 — Hard)
- **Pattern:** Variable-Size Sliding Window + `have === need` Counter.
- **Gợi ý:** Tương tự Bài 2 nhưng mở rộng `right` cho tới khi thoả đủ tất cả ký tự của `t` (`have === need`), rồi thu hẹp `left` liên tục để tìm cửa sổ ngắn nhất.

#### Câu mẫu tiếng Anh để nói to khi giải
- *"A window is valid if `windowLength - maxFreq <= k`, because we keep the most frequent character and replace the rest."*
- *"We don't even need to decrement `maxFreq` when shrinking, since a smaller `maxFreq` can never produce a longer valid window than our best result."*
- *"For Permutation in String, the window size is fixed to `s1.length`. Tracking a `matches` counter out of 26 letters avoids scanning the entire array at each step."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt điều kiện `len - maxFreq <= k` trong Bài 1, cách biến `matches` giúp Bài 2 đạt O(n) thực sự, và sự khác nhau giữa fixed-size vs variable-size window.
2. **Cập nhật tracker:**
   - Thêm 2 bài (và Bài 3 nếu làm) vào [tracker/dsa-log.md](../../tracker/dsa-log.md) (`+3d`: `26/12`, `+7d`: `30/12`, `+21d`: `13/01`).
   - Đánh dấu `P1-W03-D3` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Lời giải TypeScript pass test cho *Longest Repeating Character Replacement* và *Permutation in String*.
- [ ] Cập nhật `tracker/english-log.md`, `tracker/dsa-log.md`, `tracker/progress.md` + 3 câu tóm tắt tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong *Longest Repeating Character Replacement*, bạn có thể giải thích ngắn gọn vì sao không cần cập nhật giảm `maxFreq` khi dịch `left++` không?
2. Trong *Permutation in String*, khi cập nhật tần suất ký tự đi vào cửa sổ, hãy chỉ ra 2 điều kiện chính xác để tăng `matches++` hoặc giảm `matches--` (rất dễ nhầm nếu giảm `matches` khi trước đó vốn đã không khớp!).
3. Giữa *Sliding Window* và *Two Pointers*, điểm nhận diện đề bài nào báo hiệu bạn nên nghĩ ngay đến *Sliding Window*? *(Gợi ý: contiguous subarray / substring)*

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman B-Tree vs LSM-Tree 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải duy nhất **Bài 1 (Longest Repeating Character Replacement)** hoàn chỉnh bằng TypeScript (chuyển *Permutation in String* sang Thứ 7).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
