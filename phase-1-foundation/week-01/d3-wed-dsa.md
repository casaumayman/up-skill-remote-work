# P1-W01-D3 — DSA: Arrays & Hashing (2)

## 1. Header
- **Mã buổi:** `P1-W01-D3`
- **Ngày:** `09/12/2026`
- **Thứ:** Thứ 4
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 01)
- **Chủ đề:** DSA — Arrays & Hashing (2): *Group Anagrams*, *Top K Frequent Elements* *(+ mở rộng: Product of Array Except Self)*
- **Nối mạch học:** Ôn lại *Scalability & p99 latency* từ `P1-W01-D2` (`08/12/2026`) & *Valid Anagram/Two Sum* từ `P1-W01-D1` (`07/12/2026`) → Chuẩn bị giải thích *Bucket Sort trong Top K Frequent* ở `P1-W01-D4` (`10/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải được** *Group Anagrams* (đạt O(m · k) với signature tần suất) và *Top K Frequent Elements* (đạt O(n) bằng Bucket Sort) bằng TypeScript trong ≤ 45 phút mà không bật AI autocomplete.
2. **Giải thích được bằng tiếng Anh trong 3 phút** vì sao p99 latency quan trọng hơn average latency và hiện tượng *tail latency amplification*.
3. **Phân tích chính xác** độ phức tạp Time/Space theo cả 2 biến (`m` = số chuỗi, `k` = độ dài chuỗi) khi nói to bằng tiếng Anh.

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live và rà 2 lỗi lặp lại trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở LeetCode (TypeScript) / editor local, tắt AI autocomplete.
- [ ] Mở sẵn [tracker/dsa-log.md](../../tracker/dsa-log.md) và [tracker/progress.md](../../tracker/progress.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: scalability, tail latency, and grouping data with hash maps. First, drill me on six technical phrases. Then I'll explain why p99 latency matters more than average latency for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Nhớ chèn lỗi có `Số lần lặp ≥ 2` từ `tracker/english-log.md`)*:
  1. `"We can group anagrams using a character-frequency signature as the hash key."` *(chú ý `SIG-na-ture`, `AN-a-grams`)*
  2. `"Sorting each string takes O of k log k, which adds overhead for long strings."` *(chú ý `O-ver-head`)*
  3. `"Using bucket sort brings the time complexity down from O of n log n to linear time."` *(chú ý `LIN-e-ar`)*
  4. `"Tail latency gets amplified when one request fans out to multiple services."` *(chú ý `AM-pli-fied`, âm cuối `services`)*
  5. `"Let's double-check whether the frequency array needs a delimiter to avoid collisions."` *(chú ý `de-LIM-i-ter`, `col-LI-sions`)*
  6. `[Chèn 1–2 câu từ tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi trước `P1-W01-D2`):**
  - **Nhiệm vụ:** Giải thích trong 3 phút: *Fault vs Failure*, vì sao **p99 latency** quan trọng hơn average, và *tail latency amplification* (kèm ví dụ đời thường đi ăn nhóm 10 người + con số `avg` vs `p99` bạn đo trên Postgres hôm qua!).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `fault-tolerant`, `tail latency`, `ninety-ninth percentile`, `outliers`, `fan-out`, `bottleneck`
  - **Câu gợi ý mở ý:**
    - *"In production monitoring, average latency can be misleading because a few extreme outliers get smoothed out."*
    - *"Imagine ten friends ordering food together—the table can't finish until the slowest dish arrives."*
    - *"Similarly, when an API fans out to downstream services, tail latency gets amplified."*
    - *"In my Postgres lab yesterday, average latency was around eighty milliseconds, but p99 spiked over two seconds."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"If your API p99 suddenly jumped from 150ms to 2 seconds while p50 stayed flat, what would you investigate first?"*
    2. *"How does Twitter's fan-out problem illustrate the trade-off between write load and read latency?"*
- **25–30' — Chốt log tiếng Anh:** Yêu cầu *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 2 ngày trước (`P1-W01-D1` — `07/12`):** Không mở code, tự vẽ lại trong đầu hoặc nhẩm nhanh giải thuật 1-pass `Two Sum` và edge case `[3, 3], target = 6`.
- **Ôn buổi hôm qua (`P1-W01-D2` — `08/12`):** Nhớ lại tên extension Postgres theo dõi top query chậm nhất (`pg_stat_statements`) và tên 2 cột thời gian (`mean_exec_time`, `total_exec_time`).

---

### 35–80': Nội dung chính — DSA (45 phút, TypeScript)

> **Quy tắc 25 phút:** Nếu bí quá 25 phút → xem ý tưởng, đóng lại, tự gõ lại bằng TypeScript, ghi ôn lại +3 ngày. **Nói to tiếng Anh khi code.**

#### Bài 1 (20 phút): Group Anagrams (LeetCode 49)
- **Pattern:** Hash Map with Canonical Key (Sorting vs Frequency Signature)
- **Khởi tạo TypeScript:**
  ```ts
  function groupAnagrams(strs: string[]): string[][] {
    // Your implementation here
  }
  ```
- **Gợi ý từng bước:**
  1. Hai chuỗi là anagram khi nào? Khi cùng một "chữ ký chuẩn" (canonical key).
  2. Cách 1 (đơn giản): sort từng chuỗi làm key → O(m · k log k), với `m = strs.length`, `k = max length`.
  3. Cách 2 (tối ưu Senior): đếm tần suất 26 chữ cái thường (`count = new Array(26).fill(0)`) rồi ghép thành chuỗi key có **delimiter** (VD: `count.join('#')`). *Tự hỏi:* Vì sao thiếu dấu `#` lại gây va chạm key (VD: `[1, 11]` vs `[11, 1]`)?

#### Bài 2 (25 phút): Top K Frequent Elements (LeetCode 347)
- **Pattern:** Frequency Map + Bucket Sort (O(n) Time)
- **Khởi tạo TypeScript:**
  ```ts
  function topKFrequent(nums: number[], k: number): number[] {
    // Your implementation here
  }
  ```
- **Gợi ý từng bước:**
  1. Bước 1: Dùng `Map<number, number>` đếm tần suất mỗi số trong O(n).
  2. Bước 2 (cách chưa tối ưu): Sort entries theo tần suất giảm dần → O(n log n) (hoặc Min-Heap kích thước `k` → O(n log k)).
  3. Bước 3 (tối ưu O(n) — Bucket Sort): Tần suất lớn nhất của 1 số trong mảng độ dài `n` tối đa là bao nhiêu? Chính là `n`! Vậy tạo mảng `buckets: number[][]` có kích thước `n + 1`, trong đó `buckets[freq]` chứa danh sách các số xuất hiện đúng `freq` lần. Sau đó duyệt ngược từ `n` về `1` lấy đủ `k` phần tử!

#### Bài mở rộng (Chỉ làm nếu xong 2 bài trên dưới 35 phút): Product of Array Except Self (LeetCode 238)
- **Pattern:** Prefix & Suffix Products (O(n) time, không dùng phép chia `/`, O(1) extra space ngoài mảng kết quả).
- **Gợi ý:** Pass 1 đi từ trái sang phải điền tích các phần tử bên trái vào `res[i]`; Pass 2 đi từ phải sang trái giữ 1 biến `suffix` nhân dần vào `res[i]`.

#### Câu mẫu tiếng Anh để nói to khi giải
- *"Let `m` be the number of strings and `k` be the maximum string length."*
- *"Instead of sorting each string in O(k log k), I can build a 26-element frequency signature joined with a delimiter like `#` to prevent key collisions."*
- *"Since any element's frequency is bounded by the array length `n`, I can use bucket sort to avoid O(n log n) sorting."*
- *"Let me trace the reverse loop through the buckets to ensure we stop immediately once we collect `k` elements."*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt cách tránh va chạm key bằng delimiter, lý do Bucket Sort đạt O(n) trong Top K Frequent, và 1 cụm từ tiếng Anh hay nhất buổi hôm nay.
2. **Cập nhật tracker:**
   - Thêm *Group Anagrams*, *Top K Frequent Elements* (và *Product of Array Except Self* nếu đã làm) vào [tracker/dsa-log.md](../../tracker/dsa-log.md) với mốc ôn `+3d` (`12/12`), `+7d` (`16/12`), `+21d` (`30/12`).
   - Đánh dấu `P1-W01-D3` trong [tracker/progress.md](../../tracker/progress.md).

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] Lời giải TypeScript pass test cho *Group Anagrams* (O(m·k)) và *Top K Frequent Elements* (O(n)).
- [ ] Cập nhật `tracker/english-log.md`, `tracker/dsa-log.md`, `tracker/progress.md`.
- [ ] 3 câu tóm tắt bằng tiếng Anh.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Trong *Group Anagrams*, hãy đưa ra một ví dụ cụ thể chứng minh `count.join('')` (không có delimiter) sẽ nhóm nhầm hai chuỗi không phải anagram!
2. Trong *Top K Frequent Elements*, khi nào Min-Heap kích thước `k` (O(n log k)) tốt hơn Bucket Sort (O(n)) về mặt bộ nhớ? *(Gợi ý: nghĩ về trường hợp stream vô hạn hoặc `n` cực lớn trong khi số phần tử phân biệt ít)*
3. Bạn có thể giải thích lưu loát bằng tiếng Anh trong 60 giây sự khác nhau về độ phức tạp giữa cách Sort và cách Bucket Sort không?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — đọc mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman p99 latency 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Giải duy nhất **Bài 2 (Top K Frequent Elements)** bằng cách Bucket Sort O(n) (chuyển *Group Anagrams* sang ôn cuối tuần).
- **40–45':** Viết 3 câu tóm tắt tiếng Anh + cập nhật tracker (`[~]` bản 45').
