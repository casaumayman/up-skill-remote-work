# P1-W02-D1 — DSA: Hashing (3) & Two Pointers (1)

## 1. Header
- **Mã buổi:** `P1-W02-D1`
- **Ngày:** `14/12/2026`
- **Thứ:** Thứ 2
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 02)
- **Chủ đề:** DSA — *Longest Consecutive Sequence*, *Valid Palindrome*, *Two Sum II - Input Array Is Sorted* (Pattern: Hash Set Sequence Start & Converging Two Pointers)
- **Nối mạch học:** Ôn lại *L4 vs L7 Load Balancer* từ `P1-W01-D4` (`10/12/2026`) & *Two Sum / Valid Anagram* (-7d: `07/12/2026`) → Chuẩn bị Feynman *Two Pointers* ở `P1-W02-D2` (`15/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** *Longest Consecutive Sequence* đạt O(n) time (không sort), *Valid Palindrome* và *Two Sum II* đạt O(n) time & O(1) space bằng TypeScript trong ≤ 45 phút.
2. **Giải thích được bằng tiếng Anh trong 3 phút** sự khác biệt giữa L4 và L7 Load Balancer, TLS termination và lý do tránh sticky sessions.
3. **Luyện sửa trực tiếp** toàn bộ Top 3 lỗi lặp lại từ *Active Drill Queue* trong `tracker/english-log.md` (rút ra từ Review Tuần 01).

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live và chép sẵn Top 3 lỗi trong **Active Drill Queue** ở đầu [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: load balancing and the two-pointers pattern. First, drill me on six technical phrases including my recurring mistakes. Then I'll explain L4 versus L7 load balancing for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Bắt buộc lồng 2–3 câu từ Active Drill Queue tuần 01)*:
  1. `"Two pointers eliminate nested loops by moving inward from both ends."` *(chú ý `e-LIM-i-nate`, `IN-ward`)*
  2. `"Because the array is sorted, we can shrink the search space deterministically."` *(chú ý `de-ter-min-IS-ti-cal-ly`)*
  3. `"We only start counting when the previous integer is missing from the set."`
  4. `"This gives us linear time complexity with constant auxiliary space."` *(chú ý `aux-IL-ia-ry`)*
  5. `[Câu 1 từ Active Drill Queue trong tracker/english-log.md]`
  6. `[Câu 2 từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W01-D4`):**
  - **Nhiệm vụ:** Giải thích trong 3 phút: **L4 vs L7 Load Balancing**, **TLS termination**, và **vì sao `/healthz` khác `/readyz`** (dùng ví dụ đời thường cổng bảo vệ vs lễ tân mở thư).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `layer-four`, `layer-seven`, `TLS termination`, `stateless tier`, `sticky sessions`, `connection draining`
  - **Câu gợi ý mở ý:**
    - *"Think of an L4 load balancer like a gate guard who only reads the envelope's IP and port."*
    - *"By contrast, an L7 load balancer acts like a receptionist who opens the HTTP request to route by URL path or headers."*
    - *"We keep application servers stateless so any instance can serve any request without sticky sessions."*
    - *"For Kubernetes or ECS health checks, liveness verifies the process is alive, while readiness checks whether it can safely accept traffic."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"How do you prevent dropped requests during a rolling deployment?"*
    2. *"What happens if your readiness probe fails across all instances at the same time?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và cập nhật `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W01-D1` — `07/12/2026`):** Nhẩm nhanh không nhìn code: (1) *Two Sum* 1-pass `Map` và thứ tự check trước insert; (2) *Valid Anagram* với Unicode. Đánh dấu đã ôn `+7d` trong `tracker/dsa-log.md`.
- **Ôn buổi 4 ngày trước (`P1-W01-D4` — `10/12/2026`):** Nhẩm lại 7 bước trình bày System Design theo đúng thứ tự.

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Bí quá 25 phút → xem ý tưởng lời giải, đóng lại, tự code lại bằng TypeScript, ghi ôn +3d. **Nói to bằng tiếng Anh khi code.**

#### Bài 1 (18 phút — Kết nối Hashing): Longest Consecutive Sequence (LeetCode 128)
- **Pattern:** Hash Set (Only Expand from Sequence Starts)
- **Khởi tạo TypeScript:**
  ```ts
  function longestConsecutive(nums: number[]): number {
    // Must run in O(n) time — do NOT sort!
  }
  ```
- **Gợi ý từng bước:**
  1. Nếu sort rồi đếm chuỗi liên tiếp sẽ mất O(n log n) — vi phạm ràng buộc O(n).
  2. Đưa tất cả số vào `Set<number>` để tra cứu O(1).
  3. **Mấu chốt O(n):** Làm sao để không đếm lại cùng một dãy nhiều lần? Chỉ bắt đầu vòng `while (set.has(curr + 1))` khi `!set.has(num - 1)` (tức `num` là **điểm bắt đầu** của một chuỗi!).
  4. *Mẹo tránh TLE:* Duyệt trên `for (const num of set)` thay vì duyệt trên `nums` gốc (tránh duyệt lặp lại các phần tử trùng).

#### Bài 2 (12 phút): Valid Palindrome (LeetCode 125)
- **Pattern:** Converging Two Pointers (`left = 0`, `right = s.length - 1`)
- **Khởi tạo TypeScript:**
  ```ts
  function isPalindrome(s: string): boolean {
    // Try O(1) extra space without allocating a cleaned copy string
  }
  ```
- **Gợi ý từng bước:**
  1. Tránh tạo chuỗi mới bằng `.replace(...)` nếu muốn O(1) extra space; viết 1 helper `isAlphaNum(code: number): boolean`.
  2. Bỏ qua ký tự không phải alphanumeric ở hai đầu bằng vòng `while (left < right && !isAlphaNum(...))`, sau đó so sánh chữ thường.

#### Bài 3 (15 phút): Two Sum II - Input Array Is Sorted (LeetCode 167)
- **Pattern:** Converging Two Pointers trên mảng đã sắp xếp
- **Khởi tạo TypeScript:**
  ```ts
  function twoSum(numbers: number[], target: number): number[] {
    // 1-indexed return! O(1) extra space.
  }
  ```
- **Gợi ý từng bước:**
  1. Đặt `left = 0`, `right = numbers.length - 1`.
  2. Tính `sum = numbers[left] + numbers[right]`:
     - Nếu `sum > target`: vì mảng tăng dần, giảm `right--` là cách duy nhất để giảm tổng.
     - Nếu `sum < target`: tăng `left++`.
  3. Đừng quên đề bài yêu cầu **1-indexed** (`[left + 1, right + 1]`).

#### Câu mẫu tiếng Anh để nói to khi giải
- *"Sorting would take O(n log n), which violates the linear-time constraint. Instead, I'll load everything into a `Set`."*
- *"Even though there's a nested `while` loop, each number is visited at most twice because we only expand from sequence starts, so overall time is O(n)."*
- *"Since the input is sorted, moving the left pointer increases the sum and moving the right pointer decreases it, giving us O(n) time and O(1) space."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Giải thích vì sao *Longest Consecutive Sequence* có vòng lặp lồng nhau nhưng vẫn là O(n), và khi nào chọn Two Pointers thay vì Hash Map cho bài *Two Sum*.
2. **Cập nhật tracker:**
   - Thêm 3 bài mới vào [tracker/dsa-log.md](../../tracker/dsa-log.md) với mốc ôn `+3d` (`17/12`), `+7d` (`21/12`), `+21d` (`04/01`).
   - Đánh dấu `P1-W02-D1` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] 3 lời giải TypeScript pass test: *Longest Consecutive Sequence* O(n), *Valid Palindrome* O(1) space, *Two Sum II* O(1) space.
- [ ] Log lỗi tiếng Anh ngày `14/12/2026` trong `tracker/english-log.md`.
- [ ] Cập nhật `tracker/dsa-log.md` (cả bài mới và dấu `+7d` của Tuần 01) + `tracker/progress.md` + 3 câu tóm tắt tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong *Longest Consecutive Sequence*, tại sao nếu lặp `for (const num of nums)` trên mảng chứa 100.000 số `1` giống nhau và dãy `[1..1000]` thì có thể thành O(n²), trong khi lặp trên `Set` lại an toàn O(n)?
2. Vì sao *Two Sum II* dùng Two Pointers đạt O(1) space nhưng không áp dụng được trực tiếp cho *Two Sum* ban đầu (chưa sort) nếu đề bắt trả về **index gốc**?
3. Bạn đã giảm được ít nhất 1 lỗi từ *Active Drill Queue* tuần trước trong phiên Gemini Live hôm nay chưa?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me ưu tiên Active Drill Queue (5') + Feynman L4 vs L7 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải **Bài 1 (Longest Consecutive Sequence)** và **Bài 3 (Two Sum II)** (bỏ Bài 2).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
