# P1-W02-D3 — DSA: Two Pointers (2)

## 1. Header
- **Mã buổi:** `P1-W02-D3`
- **Ngày:** `16/12/2026`
- **Thứ:** Thứ 4
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 02)
- **Chủ đề:** DSA — Two Pointers (2): *3Sum*, *Container With Most Water* (Duplicate Skipping & Greedy Pointer Movement)
- **Nối mạch học:** Ôn lại *Relational vs JSONB* từ `P1-W02-D2` (`15/12/2026`) & *Group Anagrams / Top K Frequent* (-7d: `09/12/2026`) → Chuẩn bị Feynman *3Sum duplicate handling* ở `P1-W02-D4` (`17/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** *3Sum* đạt O(n²) time không trùng bộ ba và *Container With Most Water* đạt O(n) time / O(1) space bằng TypeScript trong ≤ 45 phút.
2. **Giải thích được bằng tiếng Anh trong 3 phút** khi nào dùng cột chuẩn hoá vs `JSONB` trong Postgres và nêu được ví dụ `@>` vs `->>` từ lab hôm qua.
3. **Chứng minh được bằng lời (tiếng Anh)** vì sao di chuyển con trỏ ở thanh ngắn hơn trong *Container With Most Water* không bao giờ bỏ sót đáp án tối ưu.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + kiểm tra *Active Drill Queue* trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: relational versus JSONB data models and two-pointer optimization. First, drill me on six technical phrases. Then I'll explain when to use normalized columns versus JSONB in Postgres for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép 1–2 câu từ Active Drill Queue trong `tracker/english-log.md`)*:
  1. `"Sorting first lets us reduce 3Sum to repeated two-pointer scans."` *(chú ý `re-PEATED`, âm cuối `scans`)*
  2. `"We skip duplicate values to avoid returning identical triplets."` *(chú ý `i-DEN-ti-cal`, `TRIP-lets`)*
  3. `"Moving the taller wall inward can never increase the container area."` *(chú ý `CON-tain-er`, `AR-e-a`)*
  4. `"Because area is bounded by the shorter line, we greedily advance that pointer."` *(chú ý `GREED-i-ly`, `ad-VANCE`)*
  5. `"In JavaScript, default array sort compares elements lexicographically, so we must pass a numeric comparator."` *(chú ý `com-PAR-a-tor`)*
  6. `[Chèn 1–2 câu từ Active Drill Queue trong tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi `P1-W02-D2`):**
  - **Nhiệm vụ:** Giải thích **Relational vs Document (`JSONB`) trong PostgreSQL** trong 3 phút (ví dụ đời thường hồ sơ bệnh án kẹp bìa vs bảng tra cứu → *data locality* & *schema-on-write* vs *schema-on-read* → kết quả lab GIN index `@>` vs `->>`).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `normalized schema`, `data locality`, `many-to-many`, `schema-on-write`, `GIN index`, `sequential scan`
  - **Câu gợi ý mở ý:**
    - *"For core entities with strict relationships, normalized tables protect data integrity and support efficient joins."*
    - *"For variable metadata like Prometheus alert labels, PostgreSQL JSONB gives us schema flexibility without adding a separate NoSQL database."*
    - *"One production gotcha I observed in my lab: a GIN index with `jsonb_path_ops` accelerates the `@>` containment operator, whereas `->>` falls back to a sequential scan."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"What is the write-performance and disk-size trade-off of adding a GIN index on a JSONB column?"*
    2. *"When would you extract a JSONB field out into its own real relational column?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 7 ngày trước (`P1-W01-D3` — `09/12/2026`):** Không mở code, tự nhẩm trong 2 phút: (1) *Group Anagrams* O(m·k) key delimiter; (2) *Top K Frequent* Bucket Sort O(n). Đánh dấu `+7d` trong `tracker/dsa-log.md`.
- **Ôn buổi 2 ngày trước (`P1-W02-D1` — `14/12/2026`):** Tự nhẩm lại điều kiện `left++` / `right--` trong *Two Sum II*.

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Bí quá 25 phút → xem ý tưởng, đóng lại, tự code lại bằng TypeScript, ghi lịch ôn `+3d`. **Nói to bằng tiếng Anh khi code.**

#### Bài 1 (25 phút — Kinh điển phỏng vấn): 3Sum (LeetCode 15)
- **Pattern:** Sort + Fix One Element + Converging Two Pointers + Duplicate Skipping
- **Khởi tạo TypeScript:**
  ```ts
  function threeSum(nums: number[]): number[][] {
    // Watch out: nums.sort((a, b) => a - b) — NEVER bare nums.sort()!
  }
  ```
- **Gợi ý từng bước:**
  1. Sort mảng tăng dần bằng `nums.sort((a, b) => a - b)` *(bẫy kinh điển JS/TS: `.sort()` không có comparator sẽ sort kiểu chuỗi `[-1, -2, 1]`!)*.
  2. Duyệt `i` từ `0` đến `n - 3`:
     - Tối ưu sớm: nếu `nums[i] > 0`, liệu còn tìm được 3 số tổng bằng 0 không?
     - **Bỏ trùng ở `i`:** nếu `i > 0 && nums[i] === nums[i - 1]` → `continue`.
  3. Với mỗi `i`, chạy *Two Sum II* trên đoạn `[i + 1, n - 1]` tìm tổng `-nums[i]`.
  4. **Bỏ trùng khi tìm thấy đáp án:** sau khi push `[nums[i], nums[left], nums[right]]`, dịch `left++` (và bỏ qua các `nums[left]` trùng nhau) và `right--` (bỏ qua các `nums[right]` trùng nhau).

#### Bài 2 (20 phút): Container With Most Water (LeetCode 11)
- **Pattern:** Greedy Converging Two Pointers
- **Khởi tạo TypeScript:**
  ```ts
  function maxArea(height: number[]): number {
    // O(n) time, O(1) space
  }
  ```
- **Gợi ý từng bước:**
  1. Công thức diện tích: `area = Math.min(height[left], height[right]) * (right - left)`.
  2. Bắt đầu từ chiều rộng lớn nhất: `left = 0`, `right = height.length - 1`.
  3. **Tư duy chứng minh (rất hay bị interviewer hỏi xoáy):** Nếu `height[left] < height[right]`, tại sao ta **phải** dịch `left++` chứ không dịch `right--`?
     - Vì chiều cao bị giới hạn bởi thanh ngắn hơn (`height[left]`). Nếu dịch `right--`, chiều rộng *chắc chắn giảm*, còn chiều cao *không bao giờ vượt quá* `height[left]` → diện tích chắc chắn không thể tăng! Do đó loại bỏ `left` hiện tại là hoàn toàn an toàn.

#### Câu mẫu tiếng Anh để nói to khi giải
- *"In TypeScript, I must pass a numeric comparator `(a, b) => a - b` because default sort converts numbers to strings."*
- *"Once `nums[i]` is positive, no triplet starting at `i` can sum to zero, so I can break early."*
- *"To guarantee unique triplets without using a string-keyed Set, I skip duplicates at the outer index `i` and after recording a match on the inner pointers."*
- *"In Container With Most Water, shifting the taller line inward strictly shrinks the width while the bottleneck height remains capped by the shorter line."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt 2 vị trí cần bỏ trùng trong *3Sum*, chứng minh 1 câu cho *Container With Most Water*, và nhắc nhở bẫy `.sort()` trong JS/TS.
2. **Cập nhật tracker:**
   - Thêm *3Sum* và *Container With Most Water* vào [tracker/dsa-log.md](../../tracker/dsa-log.md) (`+3d`: `19/12`, `+7d`: `23/12`, `+21d`: `06/01`).
   - Đánh dấu `P1-W02-D3` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Lời giải TypeScript pass test cho *3Sum* (không dùng Set để lọc trùng) và *Container With Most Water* O(n).
- [ ] Cập nhật `tracker/english-log.md`, `tracker/dsa-log.md`, `tracker/progress.md`.
- [ ] 3 câu tóm tắt bằng tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong *3Sum*, chuyện gì xảy ra với input `[0, 0, 0, 0]` nếu bạn quên skip duplicate ở `left`/`right` bên trong?
2. Nếu `height[left] === height[right]` trong *Container With Most Water*, ta dịch `left++` hay `right--` có làm mất đáp án tối ưu không? Vì sao?
3. Độ phức tạp bộ nhớ (Space Complexity) của *3Sum* là O(1) hay O(log n) / O(n) (không tính mảng output) — và phụ thuộc vào yếu tố nào của ngôn ngữ?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Relational vs JSONB 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải duy nhất **Bài 1 (3Sum)** hoàn chỉnh không sai duplicate (chuyển *Container With Most Water* sang ôn Thứ 7).
- **40–45':** 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
