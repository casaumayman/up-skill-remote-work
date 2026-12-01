# Lộ trình Tự học Senior Backend / Platform Engineer (AI-Focused) — Remote & Công ty Nước ngoài

Khoá học tự học 9–12 tháng được thiết kế riêng cho lập trình viên ~5 năm kinh nghiệm (TypeScript/Node.js, Postgres, AWS, Docker, CI/CD, Prometheus/Grafana), tối ưu cho lịch đi làm full-time (chỉ học buổi tối & cuối tuần) với **ưu tiên số 1 là khả năng nói và trình bày kỹ thuật bằng tiếng Anh**.

- **Ngày bắt đầu:** Thứ 2, `07/12/2026`
- **Mục tiêu đầu ra:** Đậu vị trí **Senior Backend / Platform Engineer** (có thế mạnh Production AI) tại công ty nước ngoài / remote trong 9–12 tháng.
- **Công cụ luyện nói chính:** Gemini Live (AI voice) đóng vai English Tutor (Thứ 2–5) và Interviewer (Thứ 7).
- **Project Production AI xuyên suốt:** **AI Engineering Runbook & Incident Assistant** (TypeScript + PostgreSQL/`pgvector` + Hybrid RAG + Evaluation Harness + OpenTelemetry/Langfuse Tracing + Token/Cost Tracking + Multi-Provider Fallback + Prometheus/Grafana).

---

## 1. Cấu trúc thư mục khoá học

```text
up-skill-remote-work/
├── README.md                  # Hướng dẫn vận hành khoá học, lịch tuần, quy tắc bền vững
├── 00-syllabus.md             # Lộ trình toàn khoá (4 giai đoạn → 36 tuần + chu kỳ ứng tuyển)
├── resources.md               # Danh sách sách, tài liệu, công cụ & tuần sử dụng
├── templates/
│   ├── gemini-tutor-rules.md  # Luật cố định (tiếng Anh) dán cho Gemini Live
│   ├── session-template.md    # Khung giáo án buổi tối trong tuần (90 phút + bản 45 phút)
│   ├── weekend-template.md    # Khung giáo án Thứ 7 (Mock + Review) & Chủ nhật (AI Project)
│   ├── weekly-review.md       # Phiếu review cuối tuần + bảng tự chấm điểm
│   └── star-story.md          # Khung viết & luyện câu chuyện STAR bằng tiếng Anh
├── tracker/
│   ├── progress.md            # Nhật ký hoàn thành từng buổi & mức đạt mục tiêu
│   ├── dsa-log.md             # Danh sách bài DSA, pattern & lịch ôn lặp lại (+3/+7/+21 ngày)
│   └── english-log.md         # Log lỗi phát âm, ngữ pháp, cách diễn đạt & số lần lặp
├── checkpoints/               # Bài kiểm tra cuối mỗi tháng (tạo theo từng block 4 tuần)
├── phase-1-foundation/        # Tháng 1–3 (W01–W12): Tiếng Anh, NeetCode ~70 bài, DDIA P1, Postgres
├── phase-2-system-design-ai/  # Tháng 4–6 (W13–W24): 12 bài SD kinh điển, Production AI, DDIA P2–3
├── phase-3-interview-prep/    # Tháng 7–8 (W25–W32): 8 STAR stories, Mock 3 vòng, Portfolio
└── phase-4-applications/      # Tháng 9+  (W33–W36+): CV số liệu, Apply luyện tay → Mục tiêu
```

> **Ghi chú triển khai theo block 4 tuần:** Giáo án từng buổi (`phase-*`) và bài kiểm tra (`checkpoints/`) được sinh theo từng block 4 tuần. Trước khi tạo block tiếp theo, hãy cập nhật đủ 3 file trong `tracker/` để điều chỉnh độ khó DSA và nhắm đúng các lỗi tiếng Anh lặp lại.

---

## 2. Lịch học cố định hằng tuần (90 phút/buổi)

### Giai đoạn 1 — Nền tảng (W01–W12 | 07/12/2026 – 28/02/2027)

| Ngày | Mã ngày | 30 phút đầu (0–30') | 60 phút sau (30–90') |
|---|---|---|---|
| **Thứ 2** | `D1` | Speaking với Gemini Live | Spaced Repetition (5') + **DSA** (45') + Tổng kết (10') |
| **Thứ 3** | `D2` | Speaking với Gemini Live | Spaced Repetition (5') + **Backend chuyên sâu (DDIA P1, Postgres)** (45') + Tổng kết (10') |
| **Thứ 4** | `D3` | Speaking với Gemini Live | Spaced Repetition (5') + **DSA** (45') + Tổng kết (10') |
| **Thứ 5** | `D4` | Speaking với Gemini Live | Spaced Repetition (5') + **System Design Foundations** (45') + Tổng kết (10') |
| **Thứ 6** | `D5` | **Nghỉ** (tuỳ chọn: nghe podcast kỹ thuật tiếng Anh) | — |
| **Thứ 7** | `D6` | **0–45':** Mock Interview với Gemini Live (Behavioral / SD mini) | **45–90':** Review tuần & tổng hợp lỗi tiếng Anh |
| **Chủ nhật** | `D7` | — | **0–90':** Xây dựng Project AI Production (Backend & Platform foundation) |

### Điều chỉnh nhịp tuần ở các giai đoạn sau (vẫn giữ nguyên khung 90 phút)

- **Giai đoạn 2 (W13–W24 — System Design + AI):**
  - Thứ 2 (`D1`): Giữ **DSA** (1 buổi/tuần để duy trì phản xạ & độ khó Medium/Hard).
  - Thứ 3 (`D2`): **DDIA Phần II & III** (Distributed Systems, Replication, Sharding, Streaming) & Production Backend.
  - Thứ 4 (`D3`): **AI Systems Engineering chuyên sâu** (RAG, Hybrid Search, Eval, Tracing, Cost Control, Fallback) — lý thuyết nối thẳng vào buổi thực hành Chủ nhật.
  - Thứ 5 (`D4`): **1 bài System Design kinh điển / tuần**, tự trình bày bằng tiếng Anh trong 45 phút.
- **Giai đoạn 3 (W25–W32 — Phỏng vấn):**
  - Thứ 2 (`D1`): Timed Coding Interview (tiếng Anh 100%).
  - Thứ 3 (`D2`): Xây & luyện **8 câu chuyện STAR** từ kinh nghiệm thực tế.
  - Thứ 4 (`D3`): Bảo vệ kiến trúc Project AI, Postgres/DDIA Q&A & live code review.
  - Thứ 5 (`D4`): Full System Design Mock (45 phút không xem ghi chú).
  - Thứ 7 (`D6`): Mock Interview luân phiên **3 vòng** (Coding / System Design / Behavioral).
- **Giai đoạn 4 (W33–W36+ — Ứng tuyển):**
  - Thứ 2 (`D1`): DSA Sharpening.
  - Thứ 3 (`D2`): CV số liệu tác động, LinkedIn, Referral Outreach & phân tích pipeline.
  - Thứ 4 (`D3`): Recruiter/Hiring Manager Screen & đàm phán lương remote.
  - Thứ 5 (`D4`): System Design bám sát công ty đã ứng tuyển.
  - Thứ 7 (`D6`): Mô phỏng vòng phỏng vấn thật / Debrief sau phỏng vấn.

---

## 3. Cách vận hành mỗi buổi học

### Trước khi bắt đầu khoá học (chỉ làm 1 lần)
1. Mở [templates/gemini-tutor-rules.md](templates/gemini-tutor-rules.md) và lưu làm hướng dẫn cố định (Saved Info / Gem) trong Gemini, hoặc ghim sẵn để dán vào đầu phiên Gemini Live.
2. Chuẩn bị môi trường local: Docker + Node.js 22+ + TypeScript (`tsx`, `vitest`) + Excalidraw (trình duyệt).
3. Đọc lướt [00-syllabus.md](00-syllabus.md) và [resources.md](resources.md).

### Quy trình mỗi buổi tối (90 phút)
1. **Chuẩn bị (≤ 5 phút):** Mở đúng file buổi học, kiểm tra 2–3 lỗi tiếng Anh lặp lại nhiều nhất trong [tracker/english-log.md](tracker/english-log.md), mở sẵn tool cần dùng (LeetCode/editor, Docker Postgres, hoặc Excalidraw).
2. **0–30' Speaking với Gemini Live:** Đọc to đoạn mở đầu phiên (≤ 60 từ) → Repeat-after-me (3–10') → Feynman tiếng Anh 3 phút + follow-up (10–25') → Yêu cầu tutor tổng kết 3 nhóm lỗi & chép ngay vào [tracker/english-log.md](tracker/english-log.md) (25–30').
3. **30–35' Ôn tập lặp lại ngắt quãng:** Ôn nhanh đúng bài/khái niệm của 3 ngày trước và 7 ngày trước.
4. **35–80' Nội dung chính:** Làm theo từng bước trong giáo án. Với DSA và System Design, **luôn nói to bằng tiếng Anh** như đang có interviewer ngồi trước mặt.
5. **80–90' Tổng kết:** Viết 3 câu tóm tắt bằng tiếng Anh, kiểm tra 3 câu tự kiểm tra, cập nhật [tracker/progress.md](tracker/progress.md) và [tracker/dsa-log.md](tracker/dsa-log.md) (nếu là buổi DSA).

---

## 4. Quy tắc học bền vững (6 nguyên tắc vàng)

1. **Ưu tiên số 1 là Tiếng Anh — Không bao giờ cắt bỏ hoàn toàn:** Nếu hôm đó quá bận hoặc mệt, dùng ngay mục **Phiên bản rút gọn 45 phút** trong giáo án. Phiên bản 45' luôn giữ tối thiểu 20 phút nói với Gemini Live.
2. **Quy tắc 25 phút cho DSA:** Khi giải một bài NeetCode, nếu bí quá **25 phút** không ra hướng đúng → dừng lại, xem ý tưởng/lời giải chuẩn, đóng lời giải lại, tự code lại bằng TypeScript, rồi ghi lịch làm lại sau **+3 ngày** và **+7 ngày** trong [tracker/dsa-log.md](tracker/dsa-log.md).
3. **Tách bạch việc dùng Claude Code:**
   - **KHÔNG** dùng AI autocomplete hoặc Claude Code để gợi ý/giải hộ bài DSA (Thứ 2, Thứ 4) — bạn cần tự luyện tư duy và code tay bằng TypeScript khi phỏng vấn.
   - **NÊN** dùng Claude Code như Senior Reviewer / Pair Programmer cho buổi Project AI Chủ nhật (tạo boilerplate, review ADR, viết test edge cases) — nhưng mọi quyết định kiến trúc bạn phải tự giải thích được bằng tiếng Anh.
4. **Học phải ra bằng chứng (Evidence-Based Learning):** Một buổi chỉ tính là `Hoàn thành` khi có đủ đầu ra (code chạy pass test, output `EXPLAIN ANALYZE`, sơ đồ Excalidraw, log lỗi tiếng Anh, 3 câu tóm tắt tiếng Anh) và trả lời được 3 câu tự kiểm tra.
5. **Vòng lặp sửa lỗi tiếng Anh:** Bất kỳ lỗi nào trong [tracker/english-log.md](tracker/english-log.md) đạt `Số lần lặp ≥ 2` phải được đưa vào phần *Repeat-after-me* (3–10') của buổi tiếp theo cho đến khi hết lặp lại trong 3 buổi liên tiếp.
6. **Quy tắc ngày nghỉ & dịp lễ (Chống burnout):** Thứ 6 là ngày nghỉ bắt buộc (nghe podcast là tuỳ chọn). Trong các tuần lễ lớn (ví dụ Tết Nguyên Đán tháng 02/2027) hoặc khi tăng ca nặng, bạn được phép chuyển cả tuần sang chế độ 45 phút hoặc tạm nghỉ 1 tuần rồi dời lịch — **duy trì đều 9 tháng quan trọng hơn cày kiệt sức 2 tuần**.

---

## 5. Về Project AI Production xuyên suốt (Chủ nhật)

**Tên dự án:** **RunbookOps AI** — *AI Engineering Runbook & Incident Assistant*

**Vì sao dự án này phù hợp tối đa với mục tiêu Senior Backend/Platform + AI:**
- Tận dụng trực tiếp nền tảng thực chiến của bạn: **TypeScript/Node.js, PostgreSQL, Docker, AWS, Prometheus, Grafana, Alertmanager**.
- Giải quyết bài toán thực tế mà mọi đội Platform/SRE nước ngoài đều hiểu và đánh giá cao: khi có alert từ Prometheus/Alertmanager, hệ thống tự truy vấn runbooks nội bộ (RAG Hybrid Search trên `pgvector` + Full-Text Search), đối chiếu metrics gần nhất, trả về chẩn đoán có trích dẫn nguồn, kèm kiểm soát chi phí và an toàn production.
- Phủ trọn bộ kỹ năng **Production AI Engineering** mà nhà tuyển dụng tìm kiếm ở cấp Senior:
  - **RAG chất lượng cao:** Chunking có cấu trúc, `pgvector` HNSW, Hybrid Search (BM25/FTS + Vector + RRF), citation grounding, refusal policy.
  - **Evaluation (Đánh giá tự động):** Golden dataset, Retrieval metrics (`Recall@K`, `MRR`), LLM-as-a-Judge tích hợp CI/CD.
  - **Tracing & Observability:** OpenTelemetry + Langfuse + Prometheus/Grafana dashboards (latency p95, error rate, fallback rate, cost per request).
  - **Cost Control & Resilience:** Token/cost accounting trên Postgres, per-tenant quota, semantic cache, multi-provider LLM fallback + circuit breaker.
