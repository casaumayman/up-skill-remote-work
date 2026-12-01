# P1-W04-D1 — DSA: Stack (1)

## 1. Header
- **Mã buổi:** `P1-W04-D1`
- **Ngày:** `28/12/2026`
- **Thứ:** Thứ 2
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 04)
- **Chủ đề:** DSA — Stack (1): *Valid Parentheses*, *Min Stack*, *Evaluate Reverse Polish Notation* (Pattern: LIFO Stack & Auxiliary State Tracking)
- **Nối mạch học:** Ôn lại *Database Scaling & Sharding* từ `P1-W03-D4` (`24/12/2026`), *Two Sum / Valid Anagram* (-21d: `07/12`) & *Sliding Window (1)* (-7d: `21/12`) → Chuẩn bị Feynman *Min Stack O(1)* ở `P1-W04-D2` (`29/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** cả 3 bài *Valid Parentheses* (≤ 10'), *Min Stack* (≤ 18') đạt O(1) mọi thao tác, và *Evaluate Reverse Polish Notation* (≤ 17') bằng TypeScript mà không dùng AI autocomplete.
2. **Giải thích được bằng tiếng Anh trong 3 phút** lộ trình scale Postgres (Read Replicas, Read-your-own-writes, khi nào mới nên Sharding & tránh chọn shard key sai).
3. **Luyện sửa trực tiếp** 3 lỗi tiếng Anh trong *Active Drill Queue* (ưu tiên sửa thì quá khứ và âm cuối từ Review Tuần 03).

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + xem **Active Drill Queue** trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: database scaling and stack data structures. First, drill me on six technical phrases including my past mistakes. Then I'll explain read replicas, replication lag, and horizontal sharding trade-offs for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 2 câu từ Active Drill Queue của Review Tuần 03)*:
  1. `"A stack follows last-in, first-out order, which fits nested matching and expression evaluation."` *(chú ý `e-val-u-A-tion`, `NEST-ed`)*
  2. `"By storing the running minimum alongside each value, getMin executes in constant time."` *(chú ý `EX-e-cutes`, `a-LONG-side`)*
  3. `"In JavaScript, Math.trunc truncates division toward zero, whereas Math.floor rounds toward negative infinity."` *(chú ý `TRUN-cates`, `in-FIN-i-ty`)*
  4. `"Don't forget to verify the stack is empty at the end so unclosed brackets fail."` *(chú ý `un-CLOSED`, `BRACK-ets`)*
  5. `[Câu 1 từ Active Drill Queue trong tracker/english-log.md]`
  6. `[Câu 2 từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W03-D4`):**
  - **Nhiệm vụ:** Giải thích trong 3 phút: **Thứ tự nâng cấp trước khi Shard**, **Read Replicas & Read-your-own-writes**, và **vì sao chọn `tenant_id` thay vì `created_at` làm shard key**.
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `vertical scaling`, `read replica`, `replication lag`, `read-your-own-writes`, `hot partition`, `consistent hashing`
  - **Câu gợi ý mở ý:**
    - *"Sharding is a last resort because it breaks simple cross-shard joins and ACID transactions."*
    - *"When using asynchronous read replicas, a user might miss their own recent write due to replication lag."*
    - *"We avoid sharding by timestamp because all new writes would pile onto a single hot shard."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"How would you handle one giant enterprise customer that generates 30% of your writes on a `tenant_id`-sharded database?"*
    2. *"Why is `hash(key) % N` painful when scaling from 4 to 5 database shards?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W03-D1` — `21/12/2026`):** Nhẩm nhanh không nhìn code *Longest Substring Without Repeating Characters* (invariant + edge case `"abba"`). Đánh dấu `+7d` trong `tracker/dsa-log.md`.
- **Ôn mốc +21d (`P1-W01-D1` — `07/12/2026`):** Tự kiểm tra 60 giây: bạn còn giải nhẩm *Two Sum* & *Valid Anagram* trong tích tắc không? Đánh dấu `+21d` trong `tracker/dsa-log.md`!

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Bí quá 25 phút → xem ý tưởng, đóng lại, tự gõ lại bằng TypeScript, ghi ôn `+3d`. **Nói to bằng tiếng Anh khi code.**

#### Bài 1 (10 phút): Valid Parentheses (LeetCode 20)
- **Pattern:** LIFO Stack + Closing-to-Opening Lookup Map
- **Khởi tạo TypeScript:**
  ```ts
  function isValid(s: string): boolean {
    // O(n) time, O(n) space
  }
  ```
- **Gợi ý từng bước:**
  1. Dùng bảng ánh xạ đóng → mở: `const pairs: Record<string, string> = { ')': '(', ']': '[', '}': '{' }`.
  2. Gặp ngoặc mở → `push`; gặp ngoặc đóng → kiểm tra `stack.pop() === pairs[ch]`.
  3. **Edge cases:** Chuỗi lẻ độ dài, chuỗi bắt đầu bằng ngoặc đóng `"]"`, và cuối vòng lặp phải trả `stack.length === 0` (tránh trường hợp `"((("` trả nhầm `true`!).

#### Bài 2 (18 phút — Thiết kế cấu trúc dữ liệu): Min Stack (LeetCode 155)
- **Pattern:** Dual Stack (hoặc Tuple Stack `[val, currentMin]`) đạt **O(1)** cho `push`, `pop`, `top`, `getMin`
- **Khởi tạo TypeScript:**
  ```ts
  class MinStack {
    constructor() {}
    push(val: number): void {}
    pop(): void {}
    top(): number { return 0; }
    getMin(): number { return 0; }
  }
  ```
- **Gợi ý từng bước:**
  1. Nếu chỉ lưu 1 biến `minVal`, khi `pop()` đúng phần tử nhỏ nhất đó ra thì ta không biết giá trị nhỏ thứ nhì là gì trong O(1)!
  2. Mấu chốt: mỗi tầng của stack chỉ cần nhớ **"giá trị nhỏ nhất từ đáy stack lên tới đúng tầng này là bao nhiêu"**.
  3. Dùng 2 mảng song song (`stack: number[]`, `minStack: number[]`) hoặc 1 mảng cặp `{ val: number; min: number }[]`.
  4. *Tối ưu không gian nhẹ:* Với 2 stack, chỉ push vào `minStack` khi `val <= currentMin` (cẩn thận dấu `<=`, KHÔNG phải `<` — hãy tự giải thích vì sao với input push `0, 1, 0` rồi pop!).

#### Bài 3 (17 phút): Evaluate Reverse Polish Notation (LeetCode 150)
- **Pattern:** Operand Stack
- **Khởi tạo TypeScript:**
  ```ts
  function evalRPN(tokens: string[]): number {
    // Watch out for operand order (- and /) AND truncation toward zero!
  }
  ```
- **Gợi ý từng bước:**
  1. Gặp số → `Number(token)` rồi `push`.
  2. Gặp toán tử `+`, `-`, `*`, `/` → pop 2 số ra: **chú ý thứ tự!** Số pop ra đầu tiên là `b` (toán hạng phải), số pop ra thứ hai là `a` (toán hạng trái) → tính `a - b` và `a / b`!
  3. **Bẫy JS/TS kinh điển với số âm:** Đề yêu cầu chia nguyên **làm tròn về 0** (*truncate toward zero*, VD: `6 / -132 = 0`, `-7 / 2 = -3`). Trong JS/TS phải dùng `Math.trunc(a / b)` — **KHÔNG dùng `Math.floor(a / b)`** vì `Math.floor(-3.5) === -4`!

#### Câu mẫu tiếng Anh để nói to khi giải
- *"In MinStack, a single scalar variable fails on `pop()`, so I store the running minimum at each stack depth."*
- *"If I optimize `minStack` to only push new minimums, I must use `<=` rather than `<` to handle duplicate minimums correctly."*
- *"In Evaluate RPN, notice operand order matters for subtraction and division: the first popped value is the right operand `b`, and I use `Math.trunc` to truncate negative division toward zero."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt cách `MinStack` đạt O(1) `getMin()`, vì sao cần dấu `<=` khi nén `minStack`, và bẫy `Math.trunc` vs `Math.floor` trong TypeScript.
2. **Cập nhật tracker:**
   - Thêm 3 bài vào [tracker/dsa-log.md](../../tracker/dsa-log.md) (`+3d`: `31/12`, `+7d`: `04/01`, `+21d`: `18/01`).
   - Đánh dấu `P1-W04-D1` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] 3 lời giải TypeScript pass test: *Valid Parentheses*, *Min Stack*, *Evaluate RPN*.
- [ ] Cập nhật `tracker/english-log.md`, `tracker/dsa-log.md` (cả bài mới và dấu `+7d` / `+21d`), `tracker/progress.md` + 3 câu tóm tắt tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong *Min Stack*, điều gì bị hỏng với chuỗi lệnh `push(0), push(1), push(0), pop(), getMin()` nếu bạn dùng điều kiện `val < currentMin` thay vì `val <= currentMin` cho `minStack`?
2. Trong *Evaluate RPN*, tại sao `Math.floor(-7 / 2)` sai kết quả so với yêu cầu đề bài và phải thay bằng hàm nào trong JS/TS?
3. Trong *Valid Parentheses*, nếu có người hỏi bạn xử lý thêm cặp dấu nháy đơn `'...'` (ngoặc mở và ngoặc đóng giống hệt nhau) thì logic Stack thay đổi thế nào?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman DB Scaling 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải **Bài 2 (Min Stack)** và **Bài 3 (Evaluate RPN)** (bỏ qua Bài 1).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
