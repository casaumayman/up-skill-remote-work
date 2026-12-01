# P1-W01-D1 — DSA: Arrays & Hashing (1)

## 1. Header
- **Mã buổi:** `P1-W01-D1`
- **Ngày:** `07/12/2026`
- **Thứ:** Thứ 2
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 01)
- **Chủ đề:** DSA — Arrays & Hashing (1): *Contains Duplicate*, *Valid Anagram*, *Two Sum* (Pattern: Hash Map / Frequency Count)
- **Nối mạch học:** Buổi khởi động khoá học → Chuẩn bị giải thích *Hash Map & Two Sum* bằng tiếng Anh ở đầu buổi `P1-W01-D2` (`08/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** cả 3 bài *Contains Duplicate*, *Valid Anagram* và *Two Sum* bằng TypeScript đạt độ phức tạp tối ưu O(n) time (mỗi bài ≤ 15 phút, không bật AI autocomplete).
2. **Trình bày được bằng tiếng Anh trong 3 phút** bài giới thiệu bản thân (5 năm kinh nghiệm Mobile → Full-stack → AWS/DevOps) và giải thích trade-off thời gian/bộ nhớ của Hash Map.
3. **Ghi nhận được** tối thiểu 3 lỗi phát âm/ngữ pháp đầu tiên từ Gemini Live vào `tracker/english-log.md` và cập nhật đủ 3 bài vào `tracker/dsa-log.md`.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Dán hoặc lưu [templates/gemini-tutor-rules.md](../../templates/gemini-tutor-rules.md) vào Gemini Live.
- [ ] Mở LeetCode (chọn ngôn ngữ **TypeScript**) hoặc mở thư mục local `dsa-ts/` với `vitest` / `tsx`, **tắt hoàn toàn AI autocomplete**.
- [ ] Mở sẵn [tracker/english-log.md](../../tracker/english-log.md), [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: developer self-introduction and hash map trade-offs. First, drill me on five technical phrases I'll read to you. Then I'll introduce myself and explain how hash maps speed up lookups in 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Mở Gemini Live, đọc to đoạn mở đầu ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  Đọc cho tutor nghe hoặc yêu cầu tutor đọc từng câu sau rồi bạn nhại lại, chú ý âm cuối `/s/`, `/z/`, `/t/`, `/d/` và trọng âm:
  1. `"Hash maps provide constant-time lookup on average."` *(chú ý `/s/` ở `maps`, `lookups`, trọng âm `CON-stant`, `AV-er-age`)*
  2. `"We trade extra memory for faster time complexity."` *(chú ý `com-PLEX-i-ty`)*
  3. `"Checking membership in a set takes O of 1 time."` *(chú ý âm cuối `takes`)*
  4. `"I transitioned from mobile development to backend and DevOps."` *(chú ý `-ed` ở `transitioned`)*
  5. `"Let me walk you through the brute-force approach first."` *(chú ý cụm `walk you through`)*
  6. `"What happens if the input array contains duplicate values?"` *(chú ý âm cuối `contains`, `values`)*
- **10–25' — Feynman & Intro bằng tiếng Anh (3 phút nói + sửa top 3 lỗi + 2–3 follow-up):**
  - **Nhiệm vụ:** Vì là buổi đầu tiên, hãy nói **3 phút** gồm 2 phần: (a) 90 giây giới thiệu bản thân (5 năm kinh nghiệm từ Mobile/Frontend sang Node/Postgres/AWS/Docker/Prometheus & mục tiêu Senior Backend/Platform), (b) 90 giây giải thích Hash Map theo kiểu Feynman (*tủ gửi đồ đánh số theo tên → hàm băm ánh xạ key sang bucket → tra cứu O(1) thay vì quét từng ngăn O(n)*).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `constant-time lookup`, `time-space trade-off`, `hash collision`, `frequency counter`, `brute-force approach`, `edge case`
  - **Câu gợi ý mở ý:**
    - *"I'm a software engineer with around five years of experience across mobile, frontend, backend, and AWS infrastructure."*
    - *"Think of a hash map like a coat check counter where your ticket jumps straight to your jacket instead of scanning every hanger."*
    - *"In a nested loop, we compare every pair in O(n²) time, which doesn't scale well."*
    - *"By storing seen values in a hash map, we cut lookup time down to O(1) at the cost of O(n) extra space."*
  - **Follow-up dự phòng (nếu tutor chưa hỏi):**
    1. *"When can a hash map degrade from O(1) to O(n)?"*
    2. *"In JavaScript/TypeScript, why might you prefer `Map` over a plain object `{}`?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up. Please summarize my mistakes into Pronunciation, Grammar, and Natural Phrasing."* Chép ngay vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng (Khởi động buổi 1)
- Chưa có buổi -3 ngày / -7 ngày. Dùng 5 phút này tự nhẩm (không tra Google) độ phức tạp trung bình của các thao tác trong TypeScript:
  - `Array.prototype.includes` vs `Set.prototype.has`
  - `Array.prototype.push` vs `Array.prototype.shift`
  - `Map.prototype.get` / `Map.prototype.set`
  - `Array.prototype.sort` (Timsort trong V8: O(n log n) time).

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Bí quá 25 phút ở bất kỳ bài nào → dừng, xem ý tưởng lời giải, đóng lại, tự gõ lại hoàn chỉnh và đánh dấu ôn lại sau +3 ngày trong `tracker/dsa-log.md`. **Vừa code vừa nói to bằng tiếng Anh.**

#### Bài 1 (10 phút): Contains Duplicate (LeetCode 217)
- **Pattern:** Hash Set (Membership Check)
- **Khởi tạo TypeScript:**
  ```ts
  function containsDuplicate(nums: number[]): boolean {
    // Your implementation here
  }
  ```
- **Gợi ý từng bước:**
  1. Brute force: so sánh từng cặp `(i, j)` → O(n²).
  2. Cách 2: sort mảng rồi kiểm tra 2 phần tử kề nhau → O(n log n) time, O(1) hoặc O(log n) space.
  3. Tối ưu thời gian: duyệt 1 vòng, dùng `Set<number>` kiểm tra xem phần tử đã xuất hiện chưa.

#### Bài 2 (15 phút): Valid Anagram (LeetCode 242)
- **Pattern:** Frequency Counter (Hash Map / Fixed-size Array)
- **Khởi tạo TypeScript:**
  ```ts
  function isAnagram(s: string, t: string): boolean {
    // Your implementation here
  }
  ```
- **Gợi ý từng bước:**
  1. Guard clause đầu tiên: nếu `s.length !== t.length` thì trả về ngay điều gì?
  2. Thay vì sort cả 2 chuỗi O(n log n), hãy đếm tần suất từng ký tự của `s` tăng `+1` và của `t` giảm `-1`.
  3. Edge case phỏng vấn hay hỏi: nếu input chứa ký tự Unicode (không chỉ `a-z`) thì dùng `Map<string, number>` thay vì mảng 26 phần tử.

#### Bài 3 (20 phút — Trọng tâm): Two Sum (LeetCode 1)
- **Pattern:** Hash Map (Complement Lookup — 1 Pass)
- **Khởi tạo TypeScript:**
  ```ts
  function twoSum(nums: number[], target: number): number[] {
    // Your implementation here
  }
  ```
- **Gợi ý từng bước:**
  1. Với mỗi `nums[i]`, giá trị cần tìm là `complement = target - nums[i]`.
  2. Dùng `Map<number, number>` lưu `value -> index`.
  3. **Cẩn thận thứ tự:** Kiểm tra `map.has(complement)` **trước** hay **sau** khi `map.set(nums[i], i)`? Hãy thử với test case `nums = [3, 3], target = 6` và `nums = [3, 2, 4], target = 6`!

#### Câu mẫu tiếng Anh để nói to khi giải
- *"First, let me check edge cases: can the array be empty, or contain negative numbers or duplicates?"*
- *"The brute-force nested loop runs in O(n²) time. I can optimize this to O(n) time using a `Map` to store each value's index."*
- *"Notice I check for the complement before inserting the current element, so I never reuse the same index twice."*
- *"Overall time complexity is O(n), and space complexity is O(n) in the worst case."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh** (chốt bài học hôm nay, VD: mô tả Hash Map trade-off, sự khác nhau giữa kiểm tra trước/sau khi insert trong Two Sum, và 1 lỗi tiếng Anh bạn mới phát hiện).
2. **Cập nhật tracker:**
   - Điền 3 bài vào [tracker/dsa-log.md](../../tracker/dsa-log.md) với lịch ôn `+3d` (`10/12`), `+7d` (`14/12`), `+21d` (`28/12`).
   - Đánh dấu `P1-W01-D1` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] 3 lời giải TypeScript chạy pass toàn bộ test cases (không dùng AI autocomplete).
- [ ] Log lỗi tiếng Anh ngày `07/12/2026` trong `tracker/english-log.md`.
- [ ] 3 dòng bài DSA mới trong `tracker/dsa-log.md` + 3 câu tóm tắt bằng tiếng Anh + đánh dấu `tracker/progress.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Nếu mảng `nums = [3, 2, 4]` và `target = 6`, vì sao việc `map.set` trước khi kiểm tra `complement` sẽ trả sai `[0, 0]`?
2. Với *Valid Anagram*, khi nào bạn chọn mảng cố định độ dài 26 (`Int32Array(26)`) thay vì `Map<string, number>`, và trade-off là gì?
3. Bạn có thể giải thích bằng tiếng Anh trong 45 giây không ngập ngừng vì sao Two Sum dùng Hash Map đạt O(n) time và O(n) space không?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — đọc mở đầu (2') + 4 câu Repeat-after-me (5') + Intro & Hash Map 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Chỉ giải **Bài 3 (Two Sum)** và **Bài 2 (Valid Anagram)** bằng TypeScript, nói to tiếng Anh khi code (bỏ qua Bài 1).
- **40–45':** Viết 3 câu tóm tắt tiếng Anh + cập nhật `tracker/dsa-log.md` & `tracker/progress.md` (`[~]` bản 45').
