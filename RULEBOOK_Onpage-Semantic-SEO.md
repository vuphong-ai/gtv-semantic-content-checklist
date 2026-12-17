# RULEBOOK — Onpage Semantic SEO (`P0–P23`, Tier 2/3 & AX GEO Extension)

> **Nguồn đồng bộ:** `Checklist_Onpage_Semantic_SEO - Final.xlsx` (v5.3) + `SOP 08 Onpage` (`seo-production-main`, vá `P8/P14/P16/P17/P18` 29/08–02/09/2026) + `tier-1-geo.md` v2.0.2 + `semantic-html-optimization` v1.4 (05/11/2026) + `semantic-content-audit` v2.4 (02/11/2026) + `Khung minh bạch AI 3 mức CP-N7` (11/12/2026).

---

## 0. Content Quality Gate (`P0`) & Quy Tắc Chấm Điểm

- **Nguyên tắc cứng (`P0`):** **Không tối ưu Onpage** nếu bài viết chưa đạt V-Pass ở bước Content (9 items chất lượng Outline/Writing + Gate GEO `G-BÀI`). Chưa pass `P0` → trả về bộ phận Content sửa trước.
- **Thang điểm vận hành:** Tier 1 (`P1–P23` → **`/23`**) · Tier 2 bật lúc Kickoff (`+8` → **`/31`**) · Tier 3 Quality Node/Flagship (`+8` → **`/39`**) · **AX Extension (GEO)** chấm riêng, không cộng vào `/39`.
- **Audit trang cũ:** Chạy từ Tier 1 → 3; nếu 1 tier có **`≥ 3` item FAIL** thì dừng ở tier đó để sửa nền trước.
- **Review 3 tầng:** Self-check 100% → SEO EX verify → Lead kiểm random 25–30%.

---

## 1. Tầng 1 — 23 Tiêu Chí Thuần Onpage (`P1–P23`, chấm `/23`)

### A. Chuẩn Bị & Meta Tags (`P1–P5`)
- **P1 — URL Structure:** Ngắn `3–5` từ, gạch ngang (`-`), không dấu/ID thừa, chứa từ khóa volume cao nhất, đúng folder topical map.
- **P2 — Title Tag:** `50–60` ký tự; từ khóa chính trong `3` từ đầu; mang **Main Predicate** khớp query cluster; **Title ≠ H1 ≠ URL** (bổ trợ nhau, không lặp y hệt).
- **P3 — Meta Description:** `150–160` ký tự, chứa 1–2 từ khóa tự nhiên + nêu rõ câu trả lời/facet chính + CTA tăng CTR (không ép tỷ lệ keyword).
- **P4 — CTR Optimization:** Title tạo hook (số cụ thể, năm hiện tại, tính từ mạnh); Meta đóng vai trò "sell" (giá trị/so sánh/CTA), không lặp ý Title; đối chiếu Top 5–10 SERP.
- **P5 — H1 Optimization:** Duy nhất `1` H1/trang (`60–70` ký tự); đặt **Macro Context**, **cùng predicate với Title**, chứa Salient Entity và bao trùm toàn bộ H2 bên dưới.

### B. Heading & Contextual Vector (`P6–P7`)
- **P6 — Keyword & Variations trong Headings:** H2 mang attribute chính của Central Entity (**không nhồi keyword chính vào mọi H2**); dời **semantic variations** xuống H3/H4, mỗi sub-heading thêm `≥ 1` entity chuyên sâu mới; giữ H1 sạch/exact.
- **P7 — Word Order, K2Q & Subordinate:** Đưa entity lên đầu heading; dùng **K2Q** (Definitional / Grouping / Comparative / Process) khi query có question intent; câu đầu ngay sau heading khớp đúng format câu hỏi.

### C. Semantic Keywords & Content Body (`P8–P16`)
- **P8 — Topical Coverage & Attributes *(bỏ khái niệm LSI)*:** Audit Top 10 SERP → phủ đủ mọi **attribute/entity MANDATORY** của consensus + **`≥ 1` attribute Information Gain**. Chấm theo attribute, **không chấm theo `%` từ khóa/LSI của tool** — đây là yếu tố onpage hiệu quả nhất.
- **P9 — EAV Density & Semantic Writing Quality:** Verify và bổ sung trực tiếp trên CMS thực tế để mỗi paragraph có `≥ 1` câu **EAV (Entity–Attribute–Value)** đo được; viết tự nhiên, không Nuke Words/từ khó dày đặc.
- **P10 — Distribution Semantics & Variations:** Tách bạch **Macro terms** (xuyên suốt toàn bài) và **Micro terms** (chỉ nằm đúng section liên quan, mỗi H2 có bộ ngữ nghĩa riêng, không tràn sang mục khác).
- **P11 — Word Relationships (5 loại):**
  1. *Synonyms* (`≥ 3–4` biến thể tự nhiên, có từ thường)
  2. *Hypernym – Hyponym* (nhóm lớn ở Intro, liệt kê chi tiết ở H3/H4)
  3. *Meronym – Holonym* (thành phần cấu tạo)
  4. *Antonyms* (chủ yếu ở Supplement / Open–Close, quan trọng với YMYL)
  5. *Co-hyponyms* (thực thể cùng cấp)
- **P12 — Word Co-occurrence & Proximity:** Đặt `Entity + Attribute` cùng 1 câu; dùng **Anchor Segments** và Context Qualifiers nối ý giữa các câu.
- **P13 — N-gram Optimization (Phrase-level):** Mỗi section H2 có bộ bi-gram / tri-gram đặc trưng riêng; tách macro n-gram ≠ micro n-gram (không chấm mật độ `%`).
- **P14 — Bold Policy *(vá 29/08/2026)*:** Dùng thẻ **`<strong>`** để nhấn câu trả lời trọng tâm + 2–3 biến thể từ khóa; **cấm dùng `<b>`**; không bold thuật ngữ trần; dùng `<em>` cho từ ngoại. **Không áp quota cứng số lần bold** (mốc tham khảo wiki: ~5–8 `<strong>` / 1.800 từ).
- **P15 — Featured Snippet Optimization:** Đối chiếu dạng FS hiện tại trên SERP; L0 có mật độ thông tin `≥` top-0, bold phần trả lời (mốc `~40–60 từ / 320 ký tự` là heuristic).
- **P16 — Keyword Positions *(vá 2026)*:** Đặt Central Entity + keyword chính tự nhiên trong **100 chữ đầu** (câu trả lời chính); đoạn 2 dùng synonyms. **Không bắt buộc nhồi keyword ở 100 chữ cuối hay trong mọi H2.**

### D. Link & Bridge (`P17–P18`, bỏ quota cứng)
- **P17 — Contextual Bridge & Internal Link:** Có cầu nối (`How` / `RQ`) từ Main → Supplement; justify `1–3` câu trước khi đặt link; anchor = seed query hoặc biến thể trang đích; ưu tiên đặt ở Supplement (Main chỉ đặt ở vùng `MC1–MC5` cho phép). **Không áp quota cứng số lượng internal link.**
- **P18 — Trích Nguồn & External Link:** **Nêu tên nguồn ngay trong câu**; **không áp quota cứng số external link** — chỉ đặt link ngoài khi người đọc thực sự cần mở trang nguồn; tuyệt đối không link đối thủ; dùng `<blockquote>` chuẩn và gắn `rel="nofollow"` với link affiliate/không tin cậy.

### E. Hình Ảnh (`P19–P20`)
- **P19 — Image File Naming:** Tên file tả đúng nội dung ảnh (`3–5` cụm, tên riêng viết đủ), gạch ngang (`-`), viết thường, không dấu.
- **P20 — Alt, Caption, Tech & Minh bạch AI:** Alt text tả đúng ảnh (`Entity + Attribute + Action + context`, không nhồi keyword); Caption ≠ Alt (bổ sung thông tin); ưu tiên `.webp` **`< 150KB`**, ảnh inline max `1200px`, có `loading="lazy"` (trừ ảnh LCP above-the-fold) và khai báo rõ `width`/`height`. **Cấm cứng ảnh AI giả người thật, đội ngũ, văn phòng, khách hàng hoặc sản phẩm thật** (`CP-N7` Mức 3).

### F. Technical, Semantic HTML & Experience (`P21–P23`)
- **P21 — Clean Code & Semantic HTML5 *(v1.4, 05/11/2026)*:** Dùng chuẩn HTML5 (`<main>` weight chính, `<article>`, `<section>`, `<figure>`, `<time>`), không lạm dụng `<div>`, không nhảy cấp heading (`H1→H3`), dùng `<strong>`/`<em>` theo đúng ngữ nghĩa; kiểm ARIA/keyboard sau khởi tạo; **0 comment quy trình / footprint AI lọt ra view-source**.
- **P22 — Function Web, Mobile UX & Creative Function:** Test thực tế CTA, form, TOC, bộ lọc trên cả Desktop & Mobile (function hỏng = tín hiệu âm); nếu SERP top có interactive tool (calculator, quiz, bộ lọc) hoặc có đường `utility` được duyệt → đề xuất build tương ứng.
- **P23 — Prompt Tối Ưu Onpage 2 Bước:** Step 1 Extract (macro, micro, entities, attributes, n-grams, facts Top 10) → Step 2 Audit coverage (đủ attribute MANDATORY? variations? n-gram unique?) và bổ sung phần thiếu.

---

## 2. Tầng 2 (`T2-P1..P6`) & Tầng 3 (`T3-P1..P7`) — Nâng Cao / Quality Nodes

- **Tier 2 (bật tại Kickoff):**
  - `T2-P1` YMYL Title/Meta Qualifier (không overclaim) + Author Schema.
  - `T2-P2` Visual Semantic Structure: Centerpiece `≥ 60%`, H1 `36px+` above the fold.
  - `T2-P3` Dual Measurement (2 đơn vị đo).
  - `T2-P4` E-commerce Format (Product Carousel, Comparison Table, bộ lọc thuộc tính).
  - `T2-P5` Original Media E-E-A-T (ảnh chụp thật/sơ đồ gốc có logo/chú thích, không dùng ảnh AI giả thật).
  - `T2-P6` SCN Consistency (đồng nhất entity, định nghĩa, anchor xuyên cụm).
- **Tier 3 (Quality Nodes / Cạnh tranh cao):**
  - `T3-P1` **Information Gain & UX:** Attribute/fact/dữ liệu gốc mà Top 3 chưa có, original data, công cụ tương tác.
  - `T3-P2` **Schema nâng cao:** `sameAs`, `mainEntityOfPage`, `additionalType`. *Guardrail:* Schema giúp rõ thực thể/rendering, **không mặc định tăng AI citation**; lưu ý Google đã gỡ **FAQ rich result (07/05/2026)** và **HowTo rich result (09/2023)**.
  - `T3-P3` **Core Web Vitals:** `LCP < 2.5s` · **`INP < 200ms`** · `CLS < 0.1`.
  - `T3-P4` **People-first / E-E-A-T Audit:** Thang **66 điểm** ánh xạ từ **83 check Aleyda Solis** (`CANNOT-VERIFY` tách khỏi `Does not meet`) + kiểm `original_data`/`first_hand` & chặn claim rủi ro (`cam kết`, `#1`/`hàng đầu`, số không nguồn) qua `content-quality-lab`.
  - `T3-P5` **N-gram Advanced:** Unique per section, front-load, tối ưu AI Search (không chấm density).
  - `T3-P6` **UX & UI:** Visual hierarchy, câu S-V-O một ý một câu, heatmap (lưu ý Flesch chỉ áp dụng cho tiếng Anh).
  - `T3-P7` **Proper Word Sequence 5 tầng:** Subordinate Match · Front-load entity đầu câu · Same PoS trong list · Anchor Sequence nhất quán · Active/Passive đúng trọng tâm.

---

## 3. AX Extension — AI Search & GEO (`AX1–AX7`, chấm riêng ngoài `/39`)

> Ánh xạ trực tiếp sang **Canonical GEO Checklist (`tier-1-geo.md` v2.0.2)**; 4 item **`G-BÀI`** (`GE-16, 17, 18, 19`) là gate cứng mỗi bài.

| Mã | Map GEO | Tiêu chuẩn kiểm tra |
|---|---|---|
| **AX1** | `GE-19` | **Chunk Self-Containment:** Chuẩn chunk GTV (không cap số từ H2; `1 heading = 1 facet` tự đứng; L0 `~40–75 từ` tham khảo; khối ý `< ~200 từ`; cấm hồi chỉ xuyên section; heading tổ tiên có nghĩa; mỗi câu S-V-O đủ E-A-V). |
| **AX2** | `GE-16` | **Front-Load Value:** 100–150 từ đầu main content = answer-first, bỏ storytelling intro; giá trị cốt lõi nằm trong **30% đầu trang**; bài informational chính có **Key-Facts table**. |
| **AX3** | `GE-27` | **AIO Counter-Positioning:** So với AI answer hiện tại → phủ facts còn thiếu (đạt Core Source) và align format AI ưa thích (quote nguồn · số liệu có nguồn + năm · cite sau claim). |
| **AX4** | `GE-07` | **Canonical & Index Hygiene:** Canonical tự trỏ, không noindex nhầm, đã index, featured image indexed, không chặn nhầm search bots (`OAI-SearchBot`, `PerplexityBot`, `Bingbot`). |
| **AX5** | `GE-25` | **Blur Test 50%:** Ảnh chụp màn hình làm mờ 50% vẫn nhận ra topic + chức năng chính của trang; thông tin quyết định không giấu trong tab/accordion yêu cầu click mới tải DOM. |
| **AX6** | `GE-23` | **Passage Verifiability:** Mỗi claim quan trọng nằm dưới heading khớp cluster, phát biểu bằng **1 câu quotable** dùng đúng từ vựng câu trả lời kỳ vọng để vượt pha verify citation của AI. |
| **AX7** | `GE-17` | **Heading / Title / Meta ↔ Cluster Fan-out:** Gom fan-out thành **`≤ 4` cluster**; mỗi cluster thuộc Central Search Intent có `≥ 1` heading khớp câu hỏi con; **Title + Meta + URL slug** mang từ vựng cluster; cluster ngoài CSI tách sang page khác (QDP). |

**Trọng tâm theo AI Engine:**
- **ChatGPT:** Early Query Confirmation + Intent Alignment + Section Connectivity (lọc ứng viên qua Title + Snippet + URL trước khi mở trang).
- **Google AI Mode:** General → Specific + Early Query Answer + Section Connectivity (retrieval ở mức passage).
- **AI Overviews & Perplexity:** Phủ đều cả độ đầy đủ fact, dẫn chứng có nguồn/năm và cấu trúc bảng/list dễ trích xuất.
