# Day 15 — Phần B: Chọn Hướng Chuyên Sâu

**Pathway:** B — Nâng cấp role hiện tại (AI hoá nghề đang làm)
**Role hiện tại:** IT Engineer trong môi trường BIM/MEP (Revit automation, vtool-revit MCP)
**Track đang nghiêng về:** T3 — AI Engineering

---

## B1 · Research thị trường tương lai

### Nghề / kỹ năng đang tăng nhanh

- **AI Agent & agentic workflow** là xu hướng tăng trưởng số 1 tại Việt Nam 2026 (65,2% IT chuyên gia dự đoán — ITviec 2025–2026). Roles mới xuất hiện: "LLM Engineer", "RAG Developer", "AI Platform Architect", "Agent/Prompt Engineer".
- **AI Engineering roles tăng 438% từ đáy** (từ 2.776 → 14.937 vị trí mở tính đến March 2026 — Trueup/Lenny's Newsletter). AI PM cũng tăng 465%.
- **Agentic BIM** đang hình thành: từ 2026–2030, AEC firms bắt đầu tự xây agent và áp dụng vào dự án — duct routing, clash detection, parametric scheduling sẽ bị AI automation trước tiên (AEC Magazine, 2026).
- **Generative AI & LLM fine-tuning / RAG** xếp thứ 2 trong Top 5 xu hướng công nghệ tại Việt Nam 2026 (54,6%).

### Nghề / kỹ năng đang khan (cầu vượt cung)

- **AI Engineer (Kỹ sư trí tuệ nhân tạo)** là vị trí khó tuyển số 1 ngành IT phần mềm Việt Nam 2026 (12,2% — ITviec).
- **Bridge Engineer / Solution Architect** (kỹ sư cầu nối tech–business) xếp thứ 2–3 — đây chính là profile của người biết cả BIM domain lẫn AI tooling.
- **DevOps & CI/CD** (Docker, Kubernetes) là kỹ năng chuyên môn được tuyển dụng nhiều nhất (53,1%) — khan vì hầu hết AI engineers chưa thạo infra.

### Điều bất ngờ / năng lực đang bị định giá lại

- **Domain expertise + AI tooling = lợi thế không thể copy nhanh.** BIM engineers hiểu MEP system, IFC standards, LOD logic — đây là context mà AI model cần nhưng hiếm người vừa có domain vừa biết build agent. Đây là "moat" thật sự.
- **Salary uplift lên đến 56%** cho engineers có AI skills (PwC 2025 Global AI Jobs Barometer). AI Engineer tại Việt Nam: $1.200–$5.000/tháng — cao hơn đáng kể so với BIM Engineer thuần.
- **"Frontier Professionals"** — nhóm 16% người dùng AI tạo giá trị vượt trội — không phải người dùng AI nhiều nhất, mà là người biết *thiết kế, điều phối và giám sát* cả hệ AI (Microsoft Work Trend Index 2026). Vai trò dịch chuyển từ "tạo ra câu trả lời" → "đánh giá · tinh chỉnh · sở hữu".

### Một câu tổng kết

> **Thị trường 2026 thưởng cho người biết kết hợp domain expertise sâu (BIM/MEP) với khả năng xây và vận hành AI agent — không phải người chỉ dùng AI như một tool.**

---

## B2 · Research Role 2 chiều

**Role chọn research:** AI/Automation Engineer trong AEC/BIM context  
*(kết hợp từ các JD thật: BIM Automation Developer, AI Success Engineer, Forward Deployed Engineer)*

### Bên ngoài — Role này đòi hỏi gì

Từ 2–3 JD thật (OpenAI AI Success Engineer, Arup BIM Automation, AEC AI Integration):

| Kỹ năng / Năng lực | Mức độ xuất hiện trong JD |
|---|---|
| Python scripting + API integration | Rất cao (core skill) |
| LLM/Agent framework (LangChain, RAG, MCP) | Cao — đang tăng nhanh |
| Domain knowledge (AEC/MEP/BIM) | Cao — differentiator |
| Revit API / Dynamo / parametric workflow | Cao trong AEC-specific JD |
| Prompt engineering & eval | Trung bình–cao |
| Docker / cloud deploy / CI-CD | Trung bình |
| Communication & stakeholder management | Cao — đặc biệt ở "Forward Deployed" roles |

**Mức seniority kỳ vọng:** Mid–Senior. JD thường yêu cầu 2–4 năm kinh nghiệm có artifact thật (demo chạy được, pipeline deployed, không chỉ prototype).

**Portfolio kỳ vọng:** ít nhất 1–2 system chạy production-grade, trace/eval documented, không phải chỉ Jupyter notebook.

### Bên trong — Đối chiếu với bản thân (từ Phase 1)

**Đã chạm ở Phase 1:**

- Xây vtool-revit MCP integration — agent thật, tool calling thật, chạy trong môi trường production Revit ✓
- Thiết kế skill-based pipeline (ctn-arange-tag, tn-arange-tag) — có cấu trúc SKILL.md, versioning, validation logic ✓
- Làm việc với LLM API, prompt engineering, tool schema, trace ReAct ✓
- Hiểu MEP domain sâu (pipe forbidden zone, leader orthogonal, tag grouping logic) — context AI không có sẵn ✓
- Docker, n8n automation workflow ✓

**Cần đào sâu:**

- RAG pipeline với domain data (IFC, BIM data store) — chưa có artifact
- Eval & guardrails cho Revit agent — chưa có golden set / LLM-judge
- Multi-agent coordination (supervisor-worker) trong AEC context — đang là single-agent
- Cloud deploy + observability cho MCP tool — chưa có monitoring

**Chưa có:**

- Fine-tuning / LoRA với domain-specific data (Revit API docs, MEP standards)
- GraphRAG cho knowledge base tiêu chuẩn kỹ thuật (TCVN, ASHRAE)

**Phần công việc có năng lượng:**

Xây agent chạy thật trong Revit → thấy tag tự sắp xếp đúng → debug trace → tối ưu algorithm. Đây là loại việc cho năng lượng cao nhất.

**Phần muốn né:** Thuần documentation, slide deck, họp stakeholder không có output kỹ thuật.

### Một câu kết

> Role này nghiêng rõ về **T3 — AI Engineering**, vì nó đòi hỏi xây và vận hành agent/pipeline thật, không phải quản lý sản phẩm hay hạ tầng thuần — và đây cũng là phần mình đang có nền tảng + hứng thú rõ nhất.

---

## B3 · Track Decision Memo

---

### TRACK DECISION MEMO — Day 15

**Họ tên:** *(điền tên)*
**Pathway:** B — Nâng cấp role hiện tại

---

#### ① ĐỊNH HƯỚNG — Job/role hướng tới

| Job | Kỹ năng cần (từ JD thật) |
|---|---|
| BIM AI Automation Engineer | Python, Revit API, LLM agent, MCP, RAG, eval |
| AI/Automation Engineer (AEC firm) | Agent framework, domain expertise, cloud deploy, stakeholder comm |
| Forward Deployed AI Engineer | Python, LLM integration, workflow design, client-facing problem solving |

---

#### ② ĐỐI CHIẾU BẢN THÂN — từ Phase 1

**Những việc đã làm được (liệt kê tự do):**
- Xây vtool-revit MCP integration từ đầu — agent thật, tool calling thật
- Thiết kế skill pipeline có cấu trúc rõ (SKILL.md, versioning v1→v6, validation)
- Implement GROUP-FIRST algorithm với PipeForbiddenZone collision detection
- Debug trace ReAct, đọc tool call log, tối ưu từng iteration
- Docker, n8n workflow, Google Apps Script license server
- Hiểu MEP domain: pipe slope, leader orthogonal, tag grouping, drainage hydraulics

**Loại công việc cho năng lượng, muốn làm tiếp:**
Xây agent + debug logic + nhìn hệ thống tự chạy đúng trong môi trường thật.

---

#### ③ KỸ NĂNG MÌNH ĐỊNH PHÁT TRIỂN TỚI

- **RAG pipeline** cho BIM/MEP domain data (IFC, tiêu chuẩn kỹ thuật)
- **Eval & guardrails** cho Revit agent (golden set, LLM-judge, RAGAS)
- **Multi-agent** supervisor-worker trong AEC context

**Gap lớn nhất:** Chưa có eval factory cho Revit automation — chưa đo được chất lượng output agent một cách systematic. Build artifact này sẽ thấy tiến bộ rõ nhất.

---

#### ④ QUYẾT ĐỊNH TRACK

**Track chọn: T3 — AI Engineering**

**Vì:**
- Phase 1 tạo ra artifact thật (MCP tool, skill pipeline) — đây là tín hiệu prereq rõ nhất cho T3
- Domain BIM/MEP là "moat" — hiếm AI engineer nào có context này, tạo ra lợi thế không thể copy nhanh
- Loại việc ở T3 (xây agent, debug, tối ưu system) là loại việc cho năng lượng cao nhất
- Thị trường: AI Engineer là vị trí khó tuyển số 1 tại Việt Nam 2026; salary uplift lên đến 56%

**Track cân nhắc nhưng KHÔNG chọn: T2 — Data & Infrastructure**

Lý lẽ mạnh nhất cho T2: hạ tầng (Docker, cloud, CI/CD) là nền bắt buộc cho mọi AI system production — không có T2, T3 không scale. Tuy nhiên, không chọn vì: phần việc thuần infra (on-call, SLA monitoring, FinOps) ít cho năng lượng hơn phần xây agent; và T3 đã chạm đủ T2 basics qua Docker + deploy.

**Dấu hiệu sẽ khiến xem lại lựa chọn:**
Nếu 6 tháng nữa artifact T3 mình xây không ai dùng được vì thiếu nền infra (agent xfail liên tục do thiếu monitoring, không deploy được production) → sẽ cần ưu tiên T2 song song.

---

#### ⑤ ĐỊNH HƯỚNG & CHUẨN BỊ — ghi ngay

**Định hướng tiếp theo:**
1. Xây RAG pipeline cho BIM knowledge base — artifact đầu tiên của Phase 2
2. Thêm eval layer vào vtool-revit pipeline — golden set + LLM-judge cho tag arrangement
3. Nghiên cứu multi-agent pattern: tách supervisor (quyết định strategy) khỏi worker (execute Revit tool calls)
4. Document lại artifact Phase 1 thành portfolio readable — trace, before/after screenshot, benchmark

**Câu hỏi còn mở:**
- Revit API có thể làm data source cho RAG không, hay cần IFC export pipeline trước?
- Khi nào thật sự cần multi-agent trong BIM context — 1 supervisor đủ chưa hay cần domain-specific workers?
- Guardrail cho Revit agent nên check ở layer nào: prompt level, tool call level, hay output validation?

---

*Hoàn thành: Day 15 — Phase 1 Retrospective & Track Decision*
