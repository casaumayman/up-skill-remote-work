# P1-W01-D4 — System Design Foundations: Networking, DNS, TLS & Load Balancing

## 1. Header
- **Mã buổi:** `P1-W01-D4`
- **Ngày:** `10/12/2026`
- **Thứ:** Thứ 5
- **Giai đoạn:** Giai đoạn 1 — Nền tảng (Tháng 1, Tuần 01)
- **Chủ đề:** System Design Foundations — DNS, HTTP/2, TLS Termination, L4 vs L7 Load Balancing, Health Checks & Khung trình bày 7 bước
- **Nối mạch học:** Ôn lại *Bucket Sort / Hash Grouping* từ `P1-W01-D3` (`09/12/2026`) & *Two Sum* (-3d: `07/12/2026`) → Chuẩn bị cho *Mock #1* (`12/12/2026`) và Feynman *L4 vs L7 Load Balancer* ở `P1-W02-D1` (`14/12/2026`).

---

## 2. Mục tiêu buổi học (Đo được)
1. **Giải thích được bằng tiếng Anh trong 3 phút** cách giải *Top K Frequent Elements* đạt O(n) bằng Bucket Sort và so sánh với cách dùng Sort / Heap.
2. **Vẽ được trên Excalidraw và trình bày bằng tiếng Anh** trọn vẹn đường đi của 1 HTTPS request từ client → DNS → CDN → Load Balancer (L4 vs L7, TLS termination) → Backend pool.
3. **Áp dụng được khung 7 bước System Design** vào bài mini *Multi-AZ Web API Gateway & Load Balancing* và trả lời được 3 câu hỏi xoáy về failure modes (LB single point of failure, sticky sessions, health check flap).

---

## 3. Chuẩn bị trước (≤ 5 phút)
- [ ] Mở Gemini Live + rà lỗi lặp lại trong [tracker/english-log.md](../../tracker/english-log.md).
- [ ] Mở **Excalidraw** (`https://excalidraw.com/`) trên trình duyệt.
- [ ] Mở [tracker/progress.md](../../tracker/progress.md) và [tracker/dsa-log.md](../../tracker/dsa-log.md).

---

## 4. Đoạn mở đầu phiên Gemini Live (Tiếng Anh, ≤ 60 từ — đọc to)

> "Today you're my English speaking tutor for software interviews. Topic: bucket sort and load balancing fundamentals. First, drill me on six networking and algorithm phrases. Then I'll explain how bucket sort solves Top K Frequent Elements for 3 minutes. Let me finish, correct my top 3 mistakes, and make me repeat them."

---

## 5. Timeline chi tiết theo phút (90 phút)

### 0–30': English Speaking với Gemini Live
- **0–3' — Khởi động:** Đọc to đoạn mở đầu phiên ở Mục 4.
- **3–10' — Repeat-after-me (Phát âm & Ngữ điệu):**
  *(Ghép thêm lỗi có `Số lần lặp ≥ 2` từ `tracker/english-log.md`)*:
  1. `"A layer-seven load balancer inspects HTTP headers and routes requests by URL path."` *(chú ý âm cuối `inspects`, `headers`, `routes`)*
  2. `"A layer-four load balancer forwards TCP packets with lower latency and less CPU overhead."`
  3. `"Terminating TLS at the load balancer offloads encryption work from backend instances."` *(chú ý `TER-mi-na-ting`, `en-CRYP-tion`)*
  4. `"Active health checks automatically drain traffic from unhealthy nodes."` *(chú ý `un-HEALTH-y`)*
  5. `"Sticky sessions hurt horizontal scalability when one instance receives uneven load."` *(chú ý `hor-i-ZON-tal`, `un-E-ven`)*
  6. `[Chèn 1–2 câu từ tracker/english-log.md]`
- **10–25' — Feynman bằng tiếng Anh (3 phút giải thích kiến thức buổi trước `P1-W01-D3`):**
  - **Nhiệm vụ:** Giải thích bài **Top K Frequent Elements** bằng Bucket Sort trong 3 phút (ví dụ đời thường: xếp thí sinh vào các ô điểm từ 1 đến `n` thay vì sắp xếp danh sách → bước đếm tần suất → mảng buckets độ dài `n + 1` → duyệt ngược).
  - **Thuật ngữ / cụm từ bắt buộc dùng (6 cụm):**
    - `frequency map`, `bucket sort`, `bounded frequency`, `linear time`, `reverse traversal`, `trade-off`
  - **Câu gợi ý mở ý:**
    - *"First, I count how many times each number appears using a hash map in linear time."*
    - *"Because no element can appear more than `n` times, the frequency range is strictly bounded."*
    - *"Instead of sorting, I place elements into buckets indexed by frequency and scan backward until I have `k` items."*
  - **2–3 câu follow-up kiểu interviewer:**
    1. *"What if `k` is very small, like 3, and we are processing an unbounded stream of events? Would bucket sort still work?"*
    2. *"What is the worst-case space complexity of your bucket sort approach?"*
- **25–30' — Chốt log tiếng Anh:** Nói *"Wrap up"* và ghi vào `tracker/english-log.md`.

---

### 30–35': Ôn tập lặp lại ngắt quãng
- **Ôn buổi 3 ngày trước (`P1-W01-D1` — `07/12/2026`):** Nhìn đề **Two Sum** (không mở code) — gõ nháp hoặc đọc to toàn bộ logic 1-pass TypeScript trong 2 phút và cập nhật dấu đã ôn `+3d` vào `tracker/dsa-log.md`!
- **Ôn buổi `P1-W01-D2` (`08/12/2026`):** Nhẩm nhanh 3 trụ cột DDIA Ch.1 (*Reliability, Scalability, Maintainability*) và công thức tính xác suất dính tail latency khi fan-out.

---

### 35–80': Nội dung chính — System Design Foundations (45 phút)

#### Phần A: Feynman nhanh — L4 vs L7 Load Balancing & TLS Termination (10 phút)
- **Ví dụ đời thường:**
  - **L4 Load Balancer (TCP/UDP — VD: AWS NLB):** Giống nhân viên bảo vệ ở cổng toà nhà chỉ nhìn phong bì ngoài (IP + Port) rồi chuyển thẳng vào thang máy — cực nhanh, xử lý hàng triệu kết nối/giây, không mở thư đọc nội dung.
  - **L7 Load Balancer (HTTP/HTTPS — VD: AWS ALB / Nginx / Envoy):** Giống lễ tân mở phong bì đọc nội dung (URL `/api/v1/search`, HTTP header, JWT/cookie) để chia đúng phòng ban, nén gzip, chặn rate limit — thông minh hơn nhưng tốn CPU hơn vì phải giải mã TLS (*TLS termination*).
- **Kết nối kinh nghiệm AWS của bạn:** Bạn đã dùng API Gateway & VPC — hãy so sánh trực tiếp AWS ALB (L7) vs NLB (L4) và cách triển khai Multi-AZ active-active để Load Balancer không trở thành Single Point of Failure (SPOF).

#### Phần B: Tự trình bày Mini System Design bằng tiếng Anh theo Khung 7 bước (35 phút — Vẽ trên Excalidraw)
**Đề bài luyện khung:** *"Design the ingress and load-balancing tier for a globally accessed SaaS API handling 50,000 requests/second with 99.99% availability."*

Tự nói to bằng tiếng Anh và vẽ trực tiếp trên Excalidraw theo đúng nhịp thời gian (giống phỏng vấn thật):
1. **Requirements (4'):**
   - Functional: Route `/api/auth/*`, `/api/billing/*`, `/api/search/*` tới đúng service pools; hỗ trợ HTTPS & WebSocket.
   - Non-functional: 50k RPS peak, p99 ingress overhead < 20ms, 99.99% availability (không có SPOF), zero-downtime deploy.
2. **Back-of-the-envelope Estimation (4'):**
   - 50,000 RPS × ~4 KB/response ≈ 200 MB/s ≈ 1.6 Gbps egress.
   - Nếu mỗi Node.js/TS container chịu ổn định 1,000 RPS → cần ~50–65 containers (có headroom 30% cho AZ failover).
3. **Core APIs / Routing Rules (3'):**
   - Path-based routing + `/healthz` (liveness) vs `/readyz` (readiness — kiểm tra DB pool).
4. **Data / State Model (3'):**
   - Nguyên tắc **Stateless API tier**: không lưu session trong RAM của từng instance (đẩy session/token ra Redis hoặc JWT) để tránh *sticky sessions*.
5. **High-Level Architecture (8'):**
   - Vẽ luồng: `Client → Route 53 (GeoDNS + Health Check) → CDN/WAF (CloudFront) → Multi-AZ L7 ALB (TLS termination) → Auto-Scaling Stateless Backend Pool (across 3 AZs) → Postgres Primary + Read Replica`.
6. **Deep Dive (8'):**
   - Chọn **1 điểm xoáy sâu:** *Zero-downtime deployment & Graceful Shutdown* (deregistration delay / connection draining: nhận `SIGTERM` → `/readyz` trả 503 → chờ in-flight requests hoàn tất → tắt process).
   - Chọn **thuật toán chia tải:** Round Robin vs Least Connections vs Weighted (vì sao *Least Connections* hợp hơn khi thời gian xử lý request chênh lệch lớn?).
7. **Trade-offs & Bottlenecks (5'):**
   - L4 (NLB) vs L7 (ALB); TLS termination ở LB vs end-to-end mTLS nội bộ; DNS TTL thấp (failover nhanh) vs cao (giảm lookup latency).

#### Các câu Interviewer hay hỏi xoáy (tự trả lời to bằng tiếng Anh)
1. *"What happens if the Load Balancer itself goes down?"* *(Gợi ý: Multi-AZ managed LB fleet + DNS health checks / Anycast IP / Active-Passive VIP với Keepalived cho on-prem).*
2. *"Why is `/readyz` different from `/healthz`, and what breaks if `/healthz` checks the database?"* *(Gợi ý: nếu DB giật 3 giây mà liveness check fail, orchestrator sẽ restart đồng loạt toàn bộ containers → cascading failure!)*
3. *"When would you actually choose an L4 Load Balancer over an L7 Load Balancer?"* *(Gợi ý: ultra-low latency, non-HTTP protocols, WebSockets/gRPC pass-through quy mô cực lớn, cần static IP).*

---

### 80–90': Tổng kết (10 phút)
1. **Viết 3 câu tóm tắt bằng tiếng Anh:** Tóm tắt khác biệt L4 vs L7, lý do tránh sticky sessions, và phân biệt `/healthz` vs `/readyz`.
2. **Cập nhật tracker:**
   - Đánh dấu `P1-W01-D4` trong [tracker/progress.md](../../tracker/progress.md).
   - Kiểm tra xem bài ôn `+3d` của `Two Sum` đã đánh dấu trong [tracker/dsa-log.md](../../tracker/dsa-log.md) chưa.

---

## 6. Đầu ra / Bằng chứng hoàn thành
- [ ] File ảnh/link sơ đồ Excalidraw luồng `Client → DNS → CDN → Multi-AZ LB → Stateless App Tier`.
- [ ] Log lỗi tiếng Anh trong `tracker/english-log.md` + 3 câu tóm tắt tiếng Anh.
- [ ] Cập nhật `tracker/progress.md` và mốc ôn `+3d` trong `tracker/dsa-log.md`.

---

## 7. Tự kiểm tra (3 câu hỏi)
1. Bạn có thể liệt kê đủ 7 bước của khung trình bày System Design theo đúng thứ tự mà không nhìn ghi chú không?
2. Vì sao tuyệt đối không nên kiểm tra kết nối Database bên trong endpoint liveness (`/healthz`), mà chỉ nên kiểm tra trong readiness (`/readyz`)?
3. Nếu một server bị treo chậm (chứ không chết hẳn), thuật toán *Round Robin* gặp vấn đề gì so với *Least Connections*?

---

## 8. Phiên bản rút gọn 45 phút (Khi hôm nay bận)
- **0–20':** Gemini Live rút gọn — đọc mở đầu (2') + 4 câu Repeat-after-me (5') + Feynman Bucket Sort 3' + sửa top 3 lỗi (10') + chốt log (3').
- **20–40':** Vẽ nhanh sơ đồ High-Level trên Excalidraw và nói to tiếng Anh 2 phần: *L4 vs L7 trade-offs* và *Graceful Shutdown + `/readyz` vs `/healthz`*.
- **40–45':** Viết 3 câu tóm tắt tiếng Anh + cập nhật `tracker/progress.md` (`[~]` bản 45').
