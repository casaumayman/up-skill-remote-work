# P1-W04-D3 — DSA: Stack (2 — Monotonic Stack)

## 1. Header
- **Mã buổi:** `P1-W04-D3`
- **Ngày:** `30/12/2026`
- **Thứ:** Thứ 4
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 04)
- **Chủ đề:** DSA — Stack (2): *Daily Temperatures*, *Car Fleet* (Pattern: **Monotonic Stack** — Next Greater Element)
- **Nối mạch học:** Ôn lại *Postgres Composite/Partial/Covering Indexes* từ `P1-W04-D2` (`29/12/2026`), *Sliding Window (2)* (-7d: `23/12`) & *Group Anagrams/Top K* (-21d: `09/12`) → Chuẩn bị Feynman *Monotonic Stack* ở `P1-W04-D4` (`31/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** *Daily Temperatures* đạt O(n) time (Monotonic Decreasing Stack) và *Car Fleet* đạt O(n log n) time bằng TypeScript trong ≤ 45 phút mà không dùng AI autocomplete.
2. **Giải thích được bằng tiếng Anh trong 3 phút** quy tắc *Equality-before-Range* của Composite Index, lợi ích của Partial Index, và lý do Index-Only Scan cần Visibility Map (`VACUUM`) trong Postgres.
3. **Chứng minh được bằng lời (tiếng Anh)** vì sao mỗi phần tử chỉ được `push` và `pop` tối đa 1 lần trong Monotonic Stack (amortized O(n)).

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + kiểm tra *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: advanced PostgreSQL indexing and monotonic stacks. First, drill me on six technical phrases. Then I'll explain composite, partial, and covering indexes with EXPLAIN ANALYZE for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"A monotonic decreasing stack resolves every waiting element as soon as a warmer day arrives."` *(chú ý `mon-o-TON-ic`, `de-CREAS-ing`)*
  2. `"We store indices rather than raw values so we can directly compute the day difference."` *(chú ý `IN-di-ces` = `/ˈɪndɪsiːz/`)*
  3. `"Each element is pushed and popped at most once, giving amortized O of n runtime."` *(chú ý `AM-or-tized`)*
  4. `"Sorting cars from closest to the target downward lets us merge slower fleets cleanly."`
  5. `"If a trailing car arrives sooner than the fleet ahead, it merges into that fleet."` *(chú ý `TRAIL-ing`, `MER-ges`)*
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W04-D2`):**
  - **Nhiệm vụ:** Giải thích trong 3 phút: **Composite Index** (*leftmost prefix & equality-before-range*), **Partial Index**, và **Covering Index (`INCLUDE`) + Visibility Map** kèm số đo thật từ lab `orders_1m` hôm qua!
  - **Thuật ngữ / cụm từ bắt buộc dùng (7 cụm):**
    - `leftmost prefix`, `equality before range`, `partial index`, `covering index`, `index-only scan`, `visibility map`, `heap fetches`
  - **Câu gợi ý mở ý:**
    - *"Think of a composite index like a phone book sorted by last name then first name—it can't jump directly by first name alone."*
    - *"When querying `customer_id = X AND created_at >= Y`, putting the equality column first dramatically reduces scanned buffers."*
    - *"Adding `INCLUDE (amount_cents)` lets Postgres answer the query from the index alone, as long as `VACUUM` has updated the visibility map."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"Why shouldn't we add every column of the table into the `INCLUDE` clause of an index?"*
    2. *"What is the difference between `Buffers: shared hit` and `Buffers: shared read` in `EXPLAIN (ANALYZE, BUFFERS)`?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W03-D3` — `23/12/2026`):** Nhẩm nhanh không nhìn code: điều kiện hợp lệ `len - maxFreq <= k` trong *Character Replacement* và biến `matches` trong *Permutation in String*. Đánh dấu `+7d` trong `tracker/dsa-log.md`.
- **Ôn mốc +21d (`P1-W01-D3` — `09/12/2026`):** Tự kiểm tra 60 giây: delimiter `#` trong *Group Anagrams* và Bucket Sort O(n) trong *Top K Frequent*. Đánh dấu `+21d` trong `tracker/dsa-log.md`.

---

### 35–80': Nội dung chính — DSA: Monotonic Stack (45 phút, TypeScript)

> **Giải thích Feynman siêu nhanh về Monotonic Stack (3 phút trước khi code):**
> Hãy tưởng tượng các ngày nhiệt độ xếp hàng chờ tìm "ngày nóng hơn đầu tiên ở phía sau". Những ngày chưa tìm được ngày nóng hơn sẽ ngồi chờ trong một hàng ghế (**Stack**) — luôn giữ trật tự **nhiệt độ giảm dần** (nếu ngày mới ấm hơn người ngồi ở đầu ghế, người đó lập tức có đáp án và đứng dậy ra khỏi hàng!). Nhờ vậy không bao giờ phải quay lại so sánh vô ích.

> **Quy tắc 25 phút:** Bí quá 25 phút → xem ý tưởng, đóng lại, tự gõ lại hoàn chỉnh, ghi ôn `+3d`. **Nói to tiếng Anh khi code.**

#### Bài 1 (20 phút): Daily Temperatures (LeetCode 739)
- **Pattern:** Monotonic Decreasing Stack (lưu **index**, tìm *Next Greater Element*)
- **Khởi tạo TypeScript:**
  ```ts
  function dailyTemperatures(temperatures: number[]): number[] {
    // O(n) time, O(n) space
  }
  ```
- **Gợi ý từng bước:**
  1. Khởi tạo mảng kết quả `ans = new Array(temperatures.length).fill(0)` và `stack: number[] = []` lưu **chỉ số ngày** chưa tìm được ngày nóng hơn.
  2. Duyệt `i` từ `0` đến `n - 1`:
     - Trong khi `stack.length > 0 && temperatures[i] > temperatures[stack[stack.length - 1]]`:
       - Pop `prevIdx = stack.pop()!`.
       - Gán `ans[prevIdx] = i - prevIdx`!
     - Push `i` vào `stack`.
  3. Những chỉ số còn sót lại trong `stack` sau vòng lặp không có ngày nào nóng hơn → `ans` đã khởi tạo sẵn `0`!

#### Bài 2 (25 phút): Car Fleet (LeetCode 853)
- **Pattern:** Sort by Position Descending + Monotonic Stack of Arrival Times
- **Khởi tạo TypeScript:**
  ```ts
  function carFleet(target: number, position: number[], speed: number[]): number {
    // O(n log n) time, O(n) space
  }
  ```
- **Gợi ý từng bước:**
  1. Xe không thể vượt nhau! Nên xe nào ở **gần đích `target` nhất** sẽ quyết định tốc độ cho các xe phía sau nó.
  2. Ghép cặp `[position[i], speed[i]]` và sort **giảm dần theo `position`** (từ gần đích ra xa đích).
  3. Tính thời gian tới đích (dùng số thực, KHÔNG làm tròn nguyên!): `time = (target - pos) / spd`.
  4. Duyệt từng xe theo thứ tự từ gần đích ra xa đích:
     - Nếu `time` của xe phía sau **nhỏ hơn hoặc bằng (`<=`)** thời gian của đoàn xe ngay trước nó (`stack[stack.length - 1]`), xe phía sau sẽ **đuổi kịp và nhập thành cùng 1 đoàn** → KHÔNG tạo đoàn mới!
     - Nếu `time > stack[stack.length - 1]` (hoặc stack rỗng) → xe này chạy chậm hơn, không thể đuổi kịp → push `time` vào `stack` (tạo 1 đoàn mới!).
  5. Kết quả là `stack.length`! *(Thậm chí có thể tối ưu bộ nhớ O(1) thay stack bằng 1 biến `slowestTime`!)*

#### Câu mẫu tiếng Anh để nói to khi giải
- *"Whenever we see 'next greater' or 'how many days until warmer', a monotonic stack is my first candidate."*
- *"Storing indices instead of temperatures lets me both look up the temperature and compute `i - prevIdx` in O(1)."*
- *"In Car Fleet, sorting from closest to `target` backward ensures each car's arrival time is already finalized before checking cars behind it."*
- *"Notice I keep floating-point division `(target - pos) / spd` because integer truncation would wrongly merge distinct fleets."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt tín hiệu nhận diện bài toán Monotonic Stack, vì sao lưu `index` trong *Daily Temperatures*, và vì sao phải sort giảm dần theo `position` trong *Car Fleet*.
2. **Cập nhật tracker:**
   - Thêm 2 bài vào [tracker/dsa-log.md](../../tracker/dsa-log.md) (`+3d`: `02/01`, `+7d`: `06/01`, `+21d`: `20/01`).
   - Đánh dấu `P1-W04-D3` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] 2 lời giải TypeScript pass test: *Daily Temperatures* O(n) và *Car Fleet* O(n log n).
- [ ] Cập nhật `tracker/english-log.md`, `tracker/dsa-log.md` (cả bài mới và dấu `+7d`/`+21d`), `tracker/progress.md` + 3 câu tóm tắt tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong *Daily Temperatures*, vòng `while` lồng trong vòng `for` nhìn giống O(n²) — bạn chứng minh thế nào rằng tổng số bước là O(n)?
2. Trong *Car Fleet*, nếu hai xe đến đích **đúng cùng một thời điểm** (`time === leadTime`), đề bài tính là 1 đoàn hay 2 đoàn? Điều đó quyết định dấu `<` hay `<=` ra sao?
3. Kể tên thêm 1 bài toán thực tế hoặc bài LeetCode khác sử dụng mẫu *Next Greater / Smaller Element* (Monotonic Stack).

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Postgres Indexes 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải duy nhất **Bài 1 (Daily Temperatures)** hoàn chỉnh bằng TypeScript (chuyển *Car Fleet* sang ôn cuối tuần).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
