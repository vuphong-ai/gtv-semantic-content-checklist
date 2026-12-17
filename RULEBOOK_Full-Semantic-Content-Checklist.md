# RULEBOOK — Full Semantic Content Standard (Cập nhật 11/12/2026)

> **Nguồn đồng bộ:** `Full Semantic Content Checklist - Verion 2 - update 16.4.2026.xlsx` + `content-production` (`de6dd84`, 11/12/2026: `SOP v4–v4.3` gộp 10/11/2026, `Gate GEO G-BÀI` 29/08/2026, `Non-Commodity v5` 07/12/2026, `Khung minh bạch AI 3 mức CP-N7` 11/12/2026) + `seo-production-main` (`semantic-content-audit` v2.4, `content-quality-lab` v1.3.0).

---

## 0. Cổng Chất Lượng Bắt Buộc (Hard Gates) & Cơ Chế Review

- **`P0` — Content Quality Gate (9 items trùng Outline/Writing):** Bài chưa đạt V-Pass ở bước Content thì **không đẩy sang Onpage** — trả về sửa trước.
- **`G-BÀI` — Gate GEO 4 item (ngang hàng `P0`, cài từ Outline, chấm ở Writing/Audit):** Fail bất kỳ 1/4 item = trả về:
  - **`GE-16`:** 100–150 từ đầu main content trả lời thẳng câu hỏi chính, **bỏ storytelling intro** (trừ narrative niche); bài informational chính có **Key-Facts table** (3–6 fact).
  - **`GE-17`:** 1 trang = 1 câu hỏi chính; map query fan-out theo **≤ 4 cluster** (không đuổi từng sub-query lẻ); trang gánh ≥ 2 câu hỏi chính/cluster ngoài Central Search Intent → **tách page theo QDP**. **Bỏ dải số từ / số heading cố định** — neo theo loại node + Section Benchmark đối thủ.
  - **`GE-18`:** Câu đầu sau mọi heading trả lời trực tiếp theo đúng pattern (định nghĩa / how-to / so sánh / yes-no), đủ E-A-V (`~40–75 từ` là mốc tham khảo, không ép cứng).
  - **`GE-19` — Chuẩn Chunk GTV (thay thế ngưỡng `≤ 375 từ` / cap token cũ):** Không cap số từ H2 section · `1 heading = 1 facet` tự đứng · **cấm đại từ hồi chỉ xuyên section** (*"như đã nói ở trên"*, *"phương pháp này"* trỏ về mục trước) · mỗi khối ý **`< ~200 từ`** (dài hơn → tách H3 hoặc đoạn mới, không cắt cụt) · heading tổ tiên có nghĩa (cấm *"Tổng quan"*, *"Kết luận"*, *"Phần 2"* rỗng) · mỗi câu tự đứng S-V-O đủ E-A-V.
- **`G-HE-01` — Human Effort Gate:** Bài `content template`, `pillar`, `hub`, `core section`, `quality node` và `YMYL` bắt buộc có `Human effort` + `E-E-A-T` ở hàng H1; riêng `pillar`, `hub`, `core section`, `quality node` phải có **`≥ 1` mục Human effort trạng thái `"Đã có"`** trước khi giao Writer.
- **`G-VOICE-01` — Voice Anchor Gate:** Bắt buộc đọc **2 bài mẫu đã duyệt** (`00-context/examples/full-article/`) trước khi viết draft (folder trống → dừng, không viết bằng giọng AI mặc định).
- **`G-BRIEF-01` & `G-PROV-01`:** Bắt buộc có **Media Brief** trước khi Humanize (bài không cần ảnh vẫn ghi brief nêu 0 ảnh); chạy kiểm dấu vết máy (`provenance_check.py`) sau mỗi phase viết/sửa bài.
- **Review 3 tầng (Mixed Strategy NE) & Cách chấm SOP v4:**
  - Writer Self-Check (100%) → SEO EX Verify (100%, ưu tiên khác người viết) → Lead Review **random 25–30%**.
  - Máy chấm phần cơ học trước: `outline_sheet.py lint` đạt **`0 LOI`** trước review. Điểm bài = **`10 − 2 × Chặn − 0,5 × Nên`** (thấp nhất 0).

---

## 1. Tầng 1A — Outline & Article Methodology (`P0` + `O1–O18`, chuẩn Google Sheet v4–v4.2)

> **Format chuẩn hiện hành:** Outline & AM làm trên **Google Sheet (cột A–Q)** đồng bộ qua `outline_sheet.py` + `gws` (ngừng dùng `outline-to-html` cho outline mới).
> - **Cột A–F:** `A` Định dạng (`H1 / Intro / H2 / H3 / Khối / FAQ / Outro / Supplemental`) · `B` Heading Name · `C` Ô AM theo nhãn chuẩn · `D` Data source (`fact — nguồn` hoặc `CẦN XÁC MINH:`) · `E` Yêu cầu hình (`<loại>: <mô tả>` + `Alt:`) · `F` Note (ranh giới scope, điều không viết, internal link, số lần nhắc brand, lý do `Vượt trần`).
> - **Cột G–Q:** Query path (URL SERP, keyword, volume, position, top 1, authority site).

### A. Outline Structure (`O1–O10`)
- **O1 — Search Intent & 3Cs:** Phân tích Top 10 SERP (Dominant / Fractured / Hybrid) theo 3Cs (*Content Type, Content Format, Content Angle*); nếu Hybrid thì Main thỏa intent chính, lồng ghép intent phụ tự nhiên theo Source Context.
- **O2 — Flow Main Content:** 9–10 heading đầu giải quyết trọn Macro Context và giữ **Same Predicate** xuyên suốt; ý lệch predicate đẩy sang Supplement.
- **O3 — Flow Open–Close:** Heading đầu và heading cuối có liên kết ngữ nghĩa (đồng nghĩa / trái nghĩa / vòng khép).
- **O4 — Contextual Vector:** Thứ tự heading có hướng đi logic rõ ràng và khớp 100% thứ tự đề cập trong Intro (Concordance).
- **O5 — Contextual Hierarchy:** H2 phản chiếu H1, H3/H4 mở rộng chi tiết từ H2 (Scope Containment — H3 không rộng hơn H2); heading tổ tiên phải mang nghĩa cụ thể (`GE-19`).
- **O6a — Authority & Source Context:** Đối chiếu authority site + Top 1 URL, đồng thời phản ánh góc nhìn/giá trị riêng của Source Context website.
- **O6b — Attribute Filtration (Query Analysis + RPP):** Export query từ Top 1 / Authority / Top 3 đối thủ, lọc thuộc tính theo RPP để không sót attribute MANDATORY.
- **O7 — K2Q (Keyword → Question):** Chuyển từ khóa sang dạng câu hỏi thật của người dùng khi SERP/PAA thể hiện question intent; map theo **≤ 4 cluster fan-out** (`GE-17`).
- **O8 — Coverage & Allocation *(SOP v4–v4.1)*:** Heading quan trọng có nhiều PQ và H3 hơn; tỷ lệ **Main / Supplemental = `60–80 / 20–40`** theo số từ dự kiến; có hàng mốc `Supplemental`. **Word count estimate là TRẦN:** H2 không có H3 con **`≤ 200 từ`** (muốn vượt bắt buộc ghi `Vượt trần: <lý do>` ở cột F).
- **O9 — RQ Decision:** Single-layer (1 Macro Context) dùng 1 RQ làm cầu sang Supplement; Multi-layer dùng 2–3 RQ làm ranh giới giữa các lớp.
- **O10 — Contextual Flow *(SOP v4)*:** Câu cuối cùng trong danh sách câu hỏi mỗi heading bắt buộc có dòng `"Chuyển sang <heading kế>: <ý nối>"` (không cần ghi tên kỹ thuật nối).

### B. Article Methodology — AM (`O11–O16`, SOP v4–v4.2)
- **O11 — Contextual Structure:** Ô AM điền mỗi nhãn 1 dòng: `Trình bày`, `Word count estimate`, `Câu mở`, `Câu hỏi cần trả lời (theo thứ tự)`, `Information gain`, `Human effort`, `Contextual phrase`; hàng H1 thêm `Information gain (cả bài)`, `Human effort (cả bài)`, `E-E-A-T` (4 dòng).
- **O12 — Layers & PQ Depth *(v4.1–v4.2)*:**
  - Mọi H2/H3 có `Câu mở` (L0) **dạng ý, không ngoặc kép** (`≤ 30 từ` — ghi ý trả lời thẳng + fact + hướng triển khai). Chỉ dùng `Câu mở (nguyên văn): "<câu>"` hoặc `cụm bắt buộc "<cụm>"` khi người dùng/SEO/brief yêu cầu.
  - `Câu hỏi cần trả lời` chính là PQ xếp theo thứ tự người đọc hỏi, gắn thẻ `[L1]–[L6]` cuối câu (`HIGH`: 3–5 PQ · `MEDIUM`: 1–2 PQ · `LOW`: 0–1 PQ). **Cấm nhãn cũ** (`L0:`, `Layers:`, `Mode A/B`, `PQ Pathway`) trong ô AM.
- **O13 — Media & Format Justify:** Dòng `Trình bày:` ghi rõ số đoạn/mục/cột bảng. Media ghi ở cột E theo **8 loại chuẩn** (`Ảnh chụp thật`, `Sơ đồ`, `Ảnh chụp màn hình`, `Infographic`, `Bảng dạng hình`, `Video`, `Khối tương tác`, `Ảnh đại diện`) + `Alt:`. Khối tương tác khi SERP chưa có công cụ dùng đường `(utility: người đọc tự <việc>; duyệt: <tên>)`.
- **O14 — EAV Granularity:** Entity & Attribute nằm trong câu hỏi, Value nằm sau dấu `→`; mỗi H2 Main có `≥ 1` câu hỏi đòi giá trị đo được; mọi fact có nguồn ở cột D (chưa kiểm ghi `CẦN XÁC MINH:`). YMYL ghi đủ tên nghiên cứu, năm, cỡ mẫu (`n=`).
- **O15 — Contextual Phrase / N-gram:** Dòng `Contextual phrase:` gồm 3–5 cụm trên 1 dòng cách nhau bởi dấu `;` (bắt buộc ở H2 Main, tùy chọn ở H3).
- **O16 — Information Gain & Human Effort:** Hàng H1 có đủ `Information gain (cả bài)`, `Human effort (cả bài)` (`đầu vào — ai cung cấp — heading — Đã có / Cần xin`) và 4 dòng `E-E-A-T`; mỗi H2 Main có dòng `Information gain:`. Bài phải thắng Top 1 tối thiểu **1–2/7 trục Information Gain**.

### C. Supplement, FAQ & Bài So Sánh (`O17–O18`, cập nhật 07/12/2026)
- **O17 — Contextual Bridge / RQ:** Cầu nối mượt từ Main → Supplement (thường dạng `How...` / Grouping question), đồng thời gắn kế hoạch internal link vào cột F.
- **O18 — Supplement, FAQ & Comparison Quality:**
  - **FAQ:** Chỉ giữ hàng FAQ khi **câu hỏi có thật và thân bài chưa trả lời** (không nhồi FAQ AI cuối trang).
  - **Bài `Best / Alternatives / Vs`:** Bắt buộc có 3 yếu tố: **(1)** bằng chứng dùng thật, **(2)** điểm sản phẩm/brand mình chưa bằng đối thủ, **(3)** nói rõ lập trường.

---

## 2. Tầng 1B — Content Writing & Editing (`W1–W21`, SOP v4–v4.3 + Non-Commodity v5)

### A. Semantic Writing (`W1–W9`)
- **W1 — General Summary (Intro) + `GE-16`:** Kết hợp ~60% **Extractive** (fact/EAV chính xác) + ~40% **Abstractive** (tổng hợp bằng lời writer); 100–150 từ đầu trả lời thẳng, bỏ storytelling intro; định nghĩa Central Entity; thứ tự mention = thứ tự H2 (Concordance); bài informational chính có **Key-Facts table** (3–6 fact).
- **W2 — Subordinate Text & Modality + `GE-18`:** Câu đầu sau mọi heading khớp đúng format heading (`How to X` → `Để X...`, `What is X` → `X là...`); đủ E-A-V (`~40–75 từ` tham khảo). Áp **5 mức Modality** khớp độ mạnh bằng chứng: `present` (fact) · `can/could/may` (nghiên cứu) · `should` (gợi ý) · `must` (an toàn YMYL) · `will` (hệ quả tất yếu). Mệnh đề `If` đặt sau câu chính; front-load entity/thuộc tính quan trọng.
- **W3 — Dẫn chứng & Be Certain:** Đặt nguồn trích dẫn **SAU claim** (`[Claim], theo [Source]`). Nguồn YMYL ghi đủ tên nghiên cứu, tác giả/tổ chức, năm, cỡ mẫu (`n=`); bài non-YMYL chỉ cần `[Claim], theo [Source]`, không nhồi `n=` thừa.
- **W4 — Số liệu & Ví dụ cụ thể:** Không dùng từ mơ hồ (*"khoảng"*, *"xấp xỉ"*). Danh từ số nhiều kèm ngay `≥ 3` ví dụ cụ thể; dùng serial comma chuẩn.
- **W5 — Define Entity & Set Context:** Xử lý 3 cấp (Define sâu / Set context ngắn / Mention) theo search journey — skip define ở trang Transactional/Navigational; không lặp định nghĩa giữa Intro và H2 *"X là gì?"* (chia trục khác nhau).
- **W6 — EAV Completeness & Unique-first L0:** Mỗi paragraph chính có `≥ 1` câu đủ **Entity + Attribute + Value** đo được (mục tiêu `≥ 3 EAV / 100 từ` ở Centerpiece + L0). Thứ tự câu trong 1 block L0: **Câu 1 Unique → Câu 2–3 Root → cuối Rare** (chỉ áp dụng intra-block, không đổi thứ tự H2).
- **W7 — Ngữ cảnh, 5C, Đồng nghĩa từ thường & Kỷ luật ngôn ngữ *(v4.3)*:** Đạt 5C (*Concise, Coherent, Confident, Contextual, Clear*); Word Proximity; không lặp 1 từ quá 3 lần liên tiếp; **bộ đồng nghĩa bắt buộc có ít nhất 1 từ thường** (không thay bằng từ Hán-Việt/Section 6). **Kỷ luật tiếng Việt:** cấm code-switch tiếng Anh cho từ thông thường; technical term thuộc whitelist dự án dùng song ngữ lần đầu, sau đó dùng thuần EN.
- **W8 — Semantic Media & Visual Context:** Media bổ sung ngữ cảnh đúng loại (8 loại chuẩn), **chữ quanh media vẫn phải tự đủ ý khi bỏ ảnh** (AI bots chủ yếu đọc HTML); ảnh quan trọng của brand có logo/linh vật thật, ảnh chụp cắt sát có khoanh chú thích.
- **W9 — Writing Style per Intent *(cập nhật 07/12/2026)*:** Văn phong khớp intent (hướng dẫn trực diện, review giọng trải nghiệm); bài so sánh/đánh giá phải **`data-driven, nói rõ lập trường`** (không viết trung lập nhạt nhòa).

### B. Anti-AI & Human Writing (`W10–W15`, SOP v4.3)
- **W10 — Nuke Words + Tier 3 Từ khó/Hán-Việt *(v4.3)*:** Cấm tuyệt đối Tier 1 (`0` lần); Tier 2 tối đa `1` lần. Bổ sung **Tier 3 từ khó/Hán-Việt** (Section 6 `nuke-words`): dùng từ thường thay từ khó khi đồng nghĩa; kiểm bằng `tu_kho_lint.py` (`≤ 20/1000 tiếng` đạt · `20–30` vàng · `> 30` đỏ).
- **W11 — Câu đầy đủ & Natural Prose:** Mọi câu đủ chủ–vị–bổ ngữ; cấm câu cụt cộc lốc. Ở bước Humanize bắt buộc soát lại cả `W10–W14` (không rút gọn quá tay làm mất chủ ngữ/vị ngữ).
- **W12 — Sentence Connection & Flow + `GE-19`:** Mạch câu `A → B → C` liên hoàn (phép nối, phép lặp, phép thế); không xóa trơn từ nối khi Humanize; đoạn cuối section dẫn chuyển tự nhiên nhưng **cấm hồi chỉ xuyên section**.
- **W13 — Độ dài câu theo ý *(SOP v4.3 — bỏ bucket cũ)*:** Mỗi câu mang một ý (1 EAV hoặc 1 nhận định kèm điều kiện/ví dụ); câu dài khi cần điều kiện/so sánh/liệt kê, câu ngắn khi chốt ý/nêu fact; trong đoạn ≥ 4 câu không dài bằng nhau (chênh `≤ 4` tiếng = lỗi "đoạn đều"). **Không còn quota `3–8 / 10–15 / 20–30` từ.** Hạn chế từ nối hàn lâm (tối đa 1 formal transition / 2–3 câu), ưu tiên từ nối khẩu ngữ tự nhiên.
- **W14 — Personality & Voice *(cập nhật 10/11/2026)*:** Xưng hô trực tiếp, nhịp đoạn đa dạng, không lặp cùng 1 mẫu câu mở đầu liên tiếp. **Bỏ quota "1–2 câu hỏi tu từ mỗi section".**
- **W15 — Experience & Human Touch *(SOP v4)*:** Giữ 8 pattern trải nghiệm thật (Temporal Markers, Specific Observations, Test Methodology, Comparative Experience, Transparent Limitations…); **mọi câu trải nghiệm ngôi thứ nhất phải truy được về 1 mục Human effort ở hàng H1** — không nguồn = effort giả → **Chặn**.

### C. Quality Assurance, Depth & Brand (`W16–W21`)
- **W16 — Featured Snippet:** Đối chiếu dạng FS hiện tại trên SERP; L0 có mật độ thông tin cao hơn và bold cụm trả lời chính (`40–60 từ` là heuristic). Lưu ý Google đã bỏ **FAQ rich result (07/05/2026)** và **HowTo rich result (09/2023)**.
- **W17 — Không lặp & Nhất quán:** Không định nghĩa lại entity đã define; số liệu đồng nhất xuyên suốt bài và toàn cụm SCN (fact của khách lấy từ **Kho tri thức `KB` Tier 0** trước, web sau).
- **W18 — Follow Outline & AM (`P0` Gate + `G-DRAFT-01`, SOP v4–v4.2):** Bám sát heading outline (**bất biến** — không tự thêm/bớt/đổi thứ tự); trả lời đủ mọi câu hỏi PQ đúng thứ tự bằng câu khẳng định (không chép nguyên câu hỏi vào bài); viết **`80–110%` trần word count** (`outline_sheet.py check-draft` = 0 LOI); giữ ý `Câu mở` và viết lại theo giọng bài mẫu.
- **W19 — Human Effort: Media & Evidence *(SOP v4)*:** Mọi mục Human effort `"Đã có"` phải xuất hiện đúng heading đã ghi; mọi fact trong bài truy được về cột D của outline / KB.
- **W20 — Parent Heading = General Summary:** H2 có nhiều H3 con → đoạn ngay dưới H2 phải tóm tắt tổng quan + preview đúng thứ tự H3.
- **W21 — Tone & Brand Voice:** Khớp giọng bài mẫu (`Voice Anchor Gate`), giữ nhất quán xưng hô từ đầu tới cuối bài; Humanize chỉ sửa surgical (không đổi heading, không đổi URL/anchor link, không xóa token `[IMG-XX]`, chỉ tăng số từ theo 3 ngoại lệ: `data-fix`, `clarity`, thêm nghĩa Việt/ví dụ số dễ hiểu).

---

## 3. Khung Minh Bạch AI 3 Mức (`CP-N7`, 11/12/2026) & Non-Commodity v5

| Mức | Phạm vi áp dụng | Quy định & Ranh giới |
|---|---|---|
| **Mức 1 · AI phụ trợ** | AI gom tài liệu, dựng AM, soát lỗi, làm công cụ Lớp A; người cung cấp Lớp B, sửa giọng và fact-check | Ghi tác giả thật và người duyệt thật. Không cần gắn nhãn "AI viết". |
| **Mức 2 · AI tổng hợp / dịch / bảng số lớn** | AI tổng hợp hàng trăm nguồn, dịch đa ngữ hoặc sinh bảng tra từ dữ liệu gốc doanh nghiệp | Thêm **1 dòng minh bạch cách làm**: *"Dữ liệu đo từ [nguồn], AI giúp tổng hợp và đội ngũ [tên] kiểm lại."* |
| **Mức 3 · CẤM CỨNG** | Tác giả ảo; **ảnh AI giả người thật / đội ngũ / văn phòng / khách hàng / sản phẩm thật**; số liệu bịa; review/seeding giấu nguồn | **Tuyệt đối không làm**, kể cả khi khách đề nghị. Báo Lead ngay. |

- **Cấu trúc 2 lớp Non-Commodity:** Bài mạnh cần cả **Lớp A** (công cụ, sơ đồ, bảng lọc, HTML sạch) và **Lớp B** (ảnh chụp thật, video chuyên gia, số tự đo, ca thực tế, tác giả thật).
- **3 làn sản xuất nội dung:** *(1) Từ nháp chuyên gia* (pillar, YMYL, bài đứng tên cá nhân, 3 tháng đầu site mới — 15–20%) · *(2) Outline chi tiết + AI viết + biên tập viên sửa 2 lượt* (supporting/cluster site đã có lịch sử ≥ 3 tháng — 50–60%) · *(3) Bài thông số từ KB đã duyệt* (sản phẩm/bảng tra — 20–30%).

---

## 4. Tầng 2 (Theo dự án) & Tầng 3 (Nâng cao / Audit)

- **Tier 2 (`T2-O1..O8`, `T2-W1..W7`) — bật tại Kickoff:**
  - *YMYL:* Bắt buộc evidence thực tế, byline + bio chuyên gia, nguồn uy tín.
  - *International / YMYL / Science:* Bắt buộc **Dual Measurement** (`70 lbs (31.75 kg)`).
  - *Dự án VN có thuật ngữ chuyên ngành:* Dùng **song ngữ** lần đầu xuất hiện.
  - *SCN > 10 bài:* Kiểm tra **SCN Consistency** (Central Entity + định nghĩa + anchor/IL theo hierarchy `Root → Seed → Node`).
  - *E-commerce / Visual Semantic:* Quy chuẩn Product Carousel, Comparison Table, Centerpiece & CTA placement.
- **Tier 3 (`T3-O1..O3`, `T3-W1..W5`) — Quality Nodes / Audit sâu:**
  - **Full Semantic Audit (thang 66 điểm — flagship `≥ 50/66`):** `Structural (12đ)` + `Semantic (12đ)` + `Writing Quality (16đ)` + `E-E-A-T (16đ)` + `Helpful Content (10đ)`.
  - **E-E-A-T theo Aleyda Solis (83 check, 02/11/2026):** Chấm 5 trạng thái — **tách rõ `CANNOT-VERIFY` khỏi `Does not meet`** (không chấm 0 điểm oan khi thiếu bằng chứng), ánh xạ tương thích về 26 điểm E-E-A-T + Helpful.
  - **2 lớp chấm riêng (không cộng vào 66đ):** **Humanness / AI-Pattern Detection (`/42`)** và **GEO Bộ BÀI (`/12`: `GE-16..GE-27`)**.
  - **Content Quality Lab (`v1.3.0`):** Đo effort thật (`original_data`, `first_hand`), chặn **claim rủi ro** (cam kết/hoàn tiền, tự phong `#1`/`hàng đầu`/`tốt nhất`, số không nguồn, số lệch bảng fact), kiểm an toàn khi `rewrite` (không làm rớt fact/query GSC đang có click), và chạy **Gate AI + Spam** (`AI01–04`, `CP01/04/07/09`).
  - **Cross-SCN Quality Gate:** Đọc liền tất cả đoạn L0 của `Root` + `Seed` tạo thành *super summary* mạch lạc, không mâu thuẫn.

---

## 5. Luật Cũ Đã Bãi Bỏ (Không Áp Dụng Nữa)

| Luật cũ | Chuẩn thay thế hiện hành |
|---|---|
| Cap section `≤ 375 từ` hoặc cap theo số token cố định | **Chuẩn chunk GTV (`GE-19`):** không cap H2; 1 heading = 1 facet tự đứng; khối ý `< ~200 từ` |
| Quota độ dài câu `W13` (`3–8 / 10–15 / 20–30` từ mỗi đoạn) | **Độ dài câu theo ý (`SOP v4.3`):** tránh câu cụt và đoạn đều (`tu_kho_lint.py`) |
| Viết sẵn `Câu mở` trong ngoặc kép trong AM | **Câu mở dạng ý `≤ 30 từ`, không ngoặc kép (`SOP v4.1`)** (trừ khi yêu cầu `Câu mở (nguyên văn):`) |
| Quota `3–8` / `5–10` internal link & `1–2` câu hỏi tu từ/section | **Bỏ quota cứng** — đặt theo cột F, ngữ cảnh và tự nhiên (`10/11/2026`) |
| Tối ưu FAQ / HowTo Schema để lấy Rich Result | Google đã gỡ HowTo (09/2023) và FAQ rich result (**07/05/2026**); chỉ giữ FAQ khi user thật sự hỏi |
| Đo Information Gain bằng độ lệch embedding | Bỏ (pilot 10/2026 AUC 0,52–0,55); thay bằng dấu hiệu **effort thật** (`original_data`, `first_hand`) |
