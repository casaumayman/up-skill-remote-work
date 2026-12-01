# P1-W03-D1 — DSA: Sliding Window (1)

## 1. Header
- **Mã buổi:** `P1-W03-D1`
- **Ngày:** `21/12/2026`
- **Thứ:** Thứ 2
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 03)
- **Chủ đề:** DSA — Sliding Window (1): *Best Time to Buy and Sell Stock*, *Longest Substring Without Repeating Characters* (Pattern: Variable-Size Sliding Window)
- **Nối mạch học:** Ôn lại *Caching Strategies* từ `P1-W02-D4` (`17/12/2026`) & *Longest Consecutive / Two Sum II* (-7d: `14/12/2026`) → Chuẩn bị Feynman *Sliding Window invariant* ở `P1-W03-D2` (`22/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** *Best Time to Buy and Sell Stock* (≤ 15 phút) và *Longest Substring Without Repeating Characters* (≤ 25 phút) bằng TypeScript đạt O(n) time, không dùng AI autocomplete.
2. **Giải thích được bằng tiếng Anh trong 3 phút** Cache-Aside vs Write-Through, lý do DELETE key khi invalidate, và cách chặn Cache Stampede.
3. **Diễn đạt chính xác bằng tiếng Anh** bất biến (*window invariant*) lúc mở rộng `right` và thu hẹp `left` khi vừa viết code vừa giải thích.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + xem **Active Drill Queue** mới cập nhật sau Review Tuần 02 trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: caching strategies and sliding window algorithms. First, drill me on six technical phrases including my recurring mistakes. Then I'll explain cache-aside versus write-through and how to prevent cache stampedes for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Bắt buộc lồng 2 câu từ Active Drill Queue của Review Tuần 02)*:
  1. `"The sliding window expands on the right and shrinks from the left whenever the invariant breaks."` *(chú ý `in-VAR-i-ant`, âm cuối `expands`, `shrinks`, `breaks`)*
  2. `"Each character enters and leaves the window at most once, guaranteeing linear time."` *(chú ý `guar-an-TEE-ing`)*
  3. `"Storing the last seen index lets the left pointer jump directly past duplicates."`
  4. `"We track the running minimum price so far to compute maximum profit in one pass."`
  5. `[Câu 1 từ Active Drill Queue trong tracker/english-log.md]`
  6. `[Câu 2 từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W02-D4`):**
  - **Nhiệm vụ:** Giải thích trong 3 phút: **Cache-Aside vs Write-Through**, tại sao nên **DELETE** thay vì `SET` cache khi cập nhật DB, và cách xử lý **Cache Stampede** + **Cache Avalanche**.
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `cache-aside`, `cache miss`, `stale data`, `invalidation`, `thundering herd`, `TTL jitter`
  - **Câu gợi ý mở ý:**
    - *"Think of cache-aside like checking a sticky note on the fridge before opening a heavy cookbook."*
    - *"On a database write, deleting the cache key is safer than overwriting it because concurrent writes can race out of order."*
    - *"To stop a thundering herd when a hot key expires, we can use singleflight coalescing or randomized TTL jitter."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"If you use negative caching to stop cache penetration, what happens when a previously missing ID actually gets created?"*
    2. *"How would you measure whether your caching layer is actually helping in production?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W02-D1` — `14/12/2026`):** Nhẩm lại không nhìn code: (1) *Longest Consecutive Sequence* O(n) check `!set.has(num - 1)`; (2) *Two Sum II* 1-indexed two pointers. Đánh dấu `+7d` trong `tracker/dsa-log.md`.
- **Ôn buổi 4 ngày trước (`P1-W02-D4` — `17/12/2026`):** Kể nhanh 3 cách xử lý 3 thảm hoạ cache (*Stampede / Penetration / Avalanche*).

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Bí quá 25 phút → xem ý tưởng lời giải, đóng lại, tự gõ lại bằng TypeScript, ghi ôn `+3d`. **Nói to bằng tiếng Anh trong suốt lúc giải.**

#### Bài 1 (15 phút): Best Time to Buy and Sell Stock (LeetCode 121)
- **Pattern:** Sliding Window (2 con trỏ `buy`/`sell` hoặc tracking running minimum)
- **Khởi tạo TypeScript:**
  ```ts
  function maxProfit(prices: number[]): number {
    // O(n) time, O(1) space
  }
  ```
- **Gợi ý từng bước:**
  1. Ta chỉ được bán **sau** ngày mua (`left < right`).
  2. Nếu `prices[right] < prices[left]`, bạn vừa tìm được một điểm mua rẻ hơn nữa! Hãy dịch `left = right` ngay lập tức.
  3. Ngược lại, cập nhật `best = Math.max(best, prices[right] - prices[left])`.
  4. Edge case: mảng giảm dần liên tục `[7, 6, 4, 3, 1]` phải trả về `0` (không giao dịch), không trả số âm!

#### Bài 2 (30 phút — Trọng tâm Sliding Window): Longest Substring Without Repeating Characters (LeetCode 3)
- **Pattern:** Variable-Size Sliding Window + Hash Set / Last-Seen Index Map
- **Khởi tạo TypeScript:**
  ```ts
  function lengthOfLongestSubstring(s: string): number {
    // O(n) time, O(min(n, alphabet)) space
  }
  ```
- **Gợi ý từng bước:**
  1. **Window Invariant:** Mọi ký tự nằm trong đoạn `[left, right]` đều **duy nhất** (không trùng lặp).
  2. Cách 1 (dùng `Set<string>` — rất dễ giải thích khi phỏng vấn):
     - Mở rộng `right` từ `0` đến `s.length - 1`.
     - Trong khi `window.has(s[right])`, xoá `s[left]` khỏi `window` và tăng `left++`.
     - Thêm `s[right]` vào `window` và cập nhật `maxLen = Math.max(maxLen, right - left + 1)`.
  3. Cách 2 (nâng cấp dùng `Map<string, number>` lưu vị trí xuất hiện cuối):
     - Khi gặp ký tự trùng ở `prevIdx`, nhảy thẳng `left = Math.max(left, prevIdx + 1)` — **cẩn thận:** vì sao phải dùng `Math.max(left, prevIdx + 1)` thay vì gán thẳng `left = prevIdx + 1`? Hãy test với chuỗi `"abba"`!

#### Câu mẫu tiếng Anh để nói to khi giải
- *"My sliding window invariant is that every character between `left` and `right` is unique."*
- *"Whenever `s[right]` breaks the invariant, I shrink the window from the left until the duplicate is removed."*
- *"With a last-seen index map, I take `Math.max(left, prevIdx + 1)` so `left` never moves backward on stale indices like in the input `'abba'`."*
- *"Even with an inner `while` loop, both `left` and `right` only move forward, so the time complexity is strictly O(n)."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt bất biến của Sliding Window, lý do vòng `while` bên trong vẫn là O(n), và edge case `"abba"` khi dùng `Map`.
2. **Cập nhật tracker:**
   - Thêm 2 bài vào [tracker/dsa-log.md](../../tracker/dsa-log.md) (`+3d`: `24/12`, `+7d`: `28/12`, `+21d`: `11/01`).
   - Đánh dấu `P1-W03-D1` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] 2 lời giải TypeScript pass test: *Best Time to Buy and Sell Stock* và *Longest Substring Without Repeating Characters* (thử viết cả bản `Set` và kiểm tra edge case `"abba"`).
- [ ] Cập nhật `tracker/english-log.md`, `tracker/dsa-log.md` (cả bài mới và dấu `+7d`), `tracker/progress.md` + 3 câu tóm tắt tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Với chuỗi `"abba"`, điều gì xảy ra ở ký tự `'a'` cuối cùng nếu bạn viết `left = map.get(ch)! + 1` mà quên `Math.max(left, ...)`?
2. Tại sao Space Complexity của *Longest Substring Without Repeating Characters* thường được viết là `O(min(n, m))` thay vì chỉ `O(n)`? (`m` là gì?)
3. Bạn có thể chứng minh bằng tiếng Anh trong 30 giây vì sao 2 vòng lặp lồng nhau (`for right` + `while left`) vẫn chỉ tốn O(n) tổng thời gian?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Caching 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải duy nhất **Bài 2 (Longest Substring Without Repeating Characters)** hoàn chỉnh bằng TypeScript (bỏ qua Bài 1).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
