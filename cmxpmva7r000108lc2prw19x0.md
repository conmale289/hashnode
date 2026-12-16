---
title: "Chương 2: Kiến trúc Agent Harness và Bên trong Runtime"
seoTitle: "Chương 2: Kiến trúc Agent Harness và Bên trong Runtime"
seoDescription: "Hãy bắt đầu từ một câu trong tài liệu chính thức của Claude Code — nguồn đáng tin nhất về thuật ngữ…"
datePublished: 2026-12-16T04:31:32.630Z
cuid: cmxpmva7r000108lc2prw19x0
slug: chuong-2-kien-truc-agent-harness-va-ben-trong-runtime
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/bda6007f-4ca7-4f55-a36d-163135d33bfe.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/bda6007f-4ca7-4f55-a36d-163135d33bfe.png
tags: software-architecture, system-design, llm, ai-agents

---

> **Trong chương này** Chương 1 bạn đã có một agent chạy được bằng Python thuần. Nhưng đặt nó cạnh Claude Code, nó giống căn gác một phòng đặt cạnh cả toà nhà văn phòng: cùng người làm việc (model), nhưng một bên có sổ tay quy chế, lễ tân kiểm tra giấy ra vào, và đội dọn bàn mỗi tối. Chương này mở toà nhà đó ra: **harness** (bộ khung) gồm những tầng nào, sáu hệ thống thực tế xây chúng ra sao, và kết thúc bằng capstone 1 — bạn tự dựng một minimal harness có kiến trúc thật, với các điểm mở rộng chuẩn bị cho chương về context & memory.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Định nghĩa **agent harness** bằng lời của tài liệu chính thức và vẽ sơ đồ khối đầy đủ của một agent runtime.
- Giải thích vai trò của từng thành phần: control loop, model adapter, tool registry, execution environment, session lifecycle, event system, instruction hierarchy, context assembly, plugin system.
- So sánh kiến trúc nội bộ của mini-SWE-agent, Claude Code, Codex CLI, OpenHands, OpenAI Agents SDK và LangGraph, và chọn đúng hệ thống cho một ràng buộc cho trước.
- Trình bày bằng chứng rằng cùng một model trong harness khác nhau cho kết quả khác nhau.
- Cài đặt một minimal harness (~200 dòng Python) với permission gate và event emitter, kèm unit test và integration test.

## 2.1 Harness là gì: định nghĩa, phân biệt framework / SDK / platform

### Định nghĩa chính thức

Hãy bắt đầu từ một câu trong tài liệu chính thức của Claude Code — nguồn đáng tin nhất về thuật ngữ này:

> "Claude Code is the layer around the model that provides the tools and manages the context the model sees. This surrounding layer is what the term *agentic harness* refers to." <sup>[1]</sup>

Dịch thẳng: Claude Code là **lớp bao quanh model**, cung cấp công cụ và quản lý ngữ cảnh mà model nhìn thấy. Lớp bao quanh đó chính là *agentic harness* (bộ khung tác tử). Lưu ý hai động từ trong định nghĩa: **cung cấp tool** và **quản lý context** — toàn bộ chương này chỉ là khai triển hai động từ đó thành kiến trúc.

Một phép so sánh đời thường: **model = nhân viên tài năng nhưng mất trí nhớ mỗi sáng**. Harness là cả văn phòng quanh người đó — bàn làm việc (execution environment), danh bạ nội bộ (tool registry), sổ tay quy chế công ty (instruction hierarchy), lễ tân kiểm tra giấy ra vào (permission/hook), và thói quen "làm xong kiểm tra lại" (verify). Thay nhân viên giỏi hơn giúp, nhưng trang bị văn phòng tốt hơn cũng giúp — và chương này sẽ cho bạn thấy bằng thực nghiệm rằng cái thứ hai có khi quyết định hơn.

### Sơ đồ tổng quát

Hình dưới đây là sơ đồ khối mà mọi harness — từ 100 dòng đến hàng chục nghìn dòng — đều có thể vẽ lại được. Bạn sẽ thấy nó lặp lại suốt chương.

![Harness lắp ngữ cảnh, gọi model, kiểm tra quyền và đưa kết quả công cụ vào lượt sau.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/634b8f1a-da1e-45f7-be57-51e29a149b37.png align="center")

**Đọc sơ đồ:** prompt đi vào Session Manager, được Context Assembler lắp thành một request hoàn chỉnh, Control Loop điều phối giữa Model Adapter (nói chuyện với model) và chuỗi Permission Gate → Tool Registry → Execution Environment (chạy tool thật). Event System phát sự kiện ra ngoài cho UI, log, hay hệ thống khác. Mọi mũi tên đi **qua harness** — model không bao giờ tự nói chuyện trực tiếp với môi trường.

> **Cách nhớ** Harness không phải "wrapper mỏng bọc model". Nó là lớp **quản lý ngữ cảnh, quyền, sự kiện và trạng thái** quanh vòng lặp. Người mới hay giảm nó thành "vòng lặp while" — sai, và phần 2.6 sẽ chứng minh bằng số liệu.

### Framework, SDK, platform, runtime — bốn từ hay bị lẫn

Cùng chỉ "phần mềm quanh model", nhưng bốn từ này chỉ bốn kiểu đóng gói khác nhau:

| Khái niệm | Là gì | Bạn tự chủ phần nào | Ví dụ |
| --- | --- | --- | --- |
| **Agent runtime** | tiến trình thật sự chạy loop | gần như không — nó *là* phần chạy | Claude Code subprocess, `codex` CLI |
| **Agent framework** | thư viện cấu trúc, **bạn** dựng loop và đồ thị | loop, tool, permission | LangGraph <sup>[12]</sup> |
| **Agent SDK** | gói nhúng một runtime **có sẵn** vào app | cấu hình, tool, hook | Claude Agent SDK, OpenAI Agents SDK <sup>[4][11]</sup> |
| **Agent platform** | hạ tầng đa runtime, đa tenant, hướng doanh nghiệp | triển khai, runtime provider | OpenHands v1 + Cloud <sup>[10]</sup> |

Quy tắc phân biệt nhanh: **framework là thứ bạn lập trình bên trong; SDK là thứ bạn cấu hình và nhúng vào; platform là thứ bạn vận hành**. Tài liệu Anthropic nói rõ: LangGraph là framework bạn *tự chủ* loop và đồ thị, còn Claude Agent SDK là runtime hoàn chỉnh đóng gói sẵn loop <sup>[4][12]</sup>.

### Vì sao cùng model, khác harness, khác kết quả

Đây là sự thật thực nghiệm, không phải ý kiến. Bài báo SWE-agent của Princeton (NeurIPS 2024) đặt tên cho hiện tượng này là **ACI — Agent–Computer Interface**: cách thiết kế giao diện giữa agent và máy tính (tool nào có, schema ra sao, lỗi phản hồi thế nào) quyết định hiệu năng, không chỉ model <sup>[6]</sup>. Để tự kiểm tra, chạy [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) và một harness khác trên cùng danh sách task, giữ nguyên model, ngân sách token và số lượt thử. Báo cáo cả số task thành công lẫn chi phí cho mỗi task thành công <sup>[7]</sup>.

Ý nghĩa kỹ sư: khi chọn harness, bạn đang chọn một biến thiết kế có ảnh hưởng ngang hàng — thậm chí lớn hơn — với việc chọn model.

## 2.2 Control loop và model adapter

### Vòng gather → act → verify

Anthropic chuẩn hoá vòng lặp agent thành bốn pha: **gather context → take action → verify work → repeat** (thu thập ngữ cảnh → hành động → kiểm chứng → lặp) <sup>[3]</sup>. Ba pha đầu có ý nghĩa chính xác:

1. **Gather context (thu ngữ cảnh):** dùng agentic search — tức để model tự grep/đọc file theo nhu cầu — thay vì nhồi sẵn toàn bộ codebase. Anthropic ưu tiên cách này vì nó chính xác hơn, minh bạch hơn và dễ bảo trì hơn semantic search <sup>[3]</sup>.
2. **Take action (hành động):** gọi tool — đọc/viết file, chạy shell, tìm web. Anthropic khuyên đặt tên tool theo domain (`fetchInbox`, `searchEmails`) thay vì tên chung chung.
3. **Verify work (kiểm chứng):** theo thứ tự ưu tiên — (1) rules cứng: linter, type checker, test; (2) visual feedback: screenshot UI; (3) LLM-as-judge: dùng cuối cùng vì kém bền và tốn độ trễ <sup>[3]</sup>.

> **Thử nghĩ xem** Chatbot thường thiếu pha nào trong ba pha trên?
>
> "Gợi ý" Pha verify. Chatbot trả lời rồi dừng — không có bước "nếm lại món ăn". Phép so sánh: agent như đầu bếp nấu theo công thức mới — nhìn tủ lạnh (gather), nấu (act), nếm (verify), điều chỉnh (repeat). Chatbot là người đọc công thức và *đoán* xem món sẽ ngon.

### Turn: đơn vị đo của loop

Một **turn** (lượt) = một lượt model output. Loop lặp: model trả text, tool call, hoặc cả hai → harness thực thi từng tool → nạp kết quả lại → lặp. **Điều kiện dừng:** response chỉ còn text (không tool call), hoặc chạm giới hạn `max_turns` / `max_budget_usd` <sup>[4]</sup>. Khi dừng vì giới hạn, Claude Agent SDK phát `ResultMessage` với subtype `error_max_turns` hoặc `error_max_budget_usd` <sup>[4]</sup>.

> **Ví dụ 2.1: đếm turn và dự đoán hành vi** Prompt: *"Fix the failing tests in auth.ts"*. Agent chạy 4 turn: turn 1 Read file, turn 2 Edit, turn 3 Bash chạy test, turn 4 text tổng kết. Hỏi: nếu cấu hình `max_turns=2` thì sao?
>
> **Lời giải:** với `max_turns=2`, loop dừng ngay sau turn 2 — tức trước cả khi chạy test. Kết quả trả về là `ResultMessage` subtype `error_max_turns`, **không có** trường `result` (vì chưa có turn text-only tổng kết). File đã bị Edit nhưng chưa được kiểm chứng: đây chính là lý do code sửa dở khi budget/turns cạn — harness dừng ở giữa chuỗi hành động, và một harness tốt nên để lại trạng thái khôi phục được (session checkpoint, phần 2.4).

### Bên trong một turn: sequence diagram

Hình sau là chuỗi hoạt động của **một turn**, gồm cả điểm mà hook có thể chặn — chi tiết bạn sẽ cần khi viết harness ở capstone.

![Trình tự một lượt từ yêu cầu người dùng qua model, cổng quyền, hook và công cụ.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/733ba375-6c19-49e9-b9b8-38c63ff36f1d.png align="center")

Đọc kỹ dòng thứ 4: model *xin* gọi `rm -rf /`, nhưng harness chặn. Đây là điểm quan trọng nhất của toàn chương, và sẽ thành định đề ở phần 2.3.

### Model adapter: một harness, nhiều model

**Model adapter** (bộ chuyển đổi model) là lớp chuẩn hoá lời gọi model: API endpoint, schema tool, streaming. Vấn đề nó giải quyết: mỗi nhà cung cấp có format tool call khác nhau (Chương 1 đã thấy bảng so sánh), nên nếu loop gọi trực tiếp API, đổi model nghĩa là viết lại loop.

Cách làm bên trong: adapter định nghĩa một interface duy nhất (ví dụ `complete(messages, tools) → response`) và mỗi nhà cung cấp có một triển khai. OpenAI Agents SDK minh hoạ rõ: nó hỗ trợ nhiều model qua các **model adapters** — OpenAI native, LiteLLM, Any-LLM — và hai interface gọi khác nhau (Chat Completions và Responses) <sup>[11]</sup>.

Khi nào cần / không cần: nếu bạn ghim một model vĩnh viễn, adapter là lớp thừa. Nếu harness phải chạy được cả Claude lẫn GPT lẫn model mở (rất phổ biến trong doanh nghiệp và trong benchmark), adapter là thành phần bắt buộc. Trade-off: một lớp gián tiếp nữa trong stack, và đôi khi phải "hạ thấp" về tập tính năng chung của mọi nhà cung cấp.

## 2.3 Tool registry, execution environment và permission

### Tool registry: hơn là một danh sách

**Tool registry** (sổ đăng ký công cụ) lưu cho mỗi tool bốn thứ: **JSON schema** (input model khai báo thế nào), **handler** (hàm thật sự chạy), **mô tả** (văn bản model đọc để chọn tool), và **annotation** (chú thích hành vi). Annotation quan trọng nhất trong thực tế: `readOnlyHint` — tool có biến đổi trạng thái không. Trong Claude Agent SDK, tool read-only chạy **song song**, tool biến đổi trạng thái chạy **tuần tự**; custom tool mặc định tuần tự, bật song song bằng cách khai báo `readOnlyHint` <sup>[4]</sup>. Tức annotation không chỉ là tài liệu — nó đổi *cách loop lập lịch*.

Quy tắc thiết kế ACI từ SWE-agent vẫn áp dụng cho từng tool: schema rõ, mô tả nói được khi nào dùng/không dùng, và — quan trọng nhất — **lỗi trả về cho model phải có cấu trúc để model sửa được**. Anthropic khuyến nghị chuyển lỗi lặp lại thành formal rules trong tool call: tức đưa validation vào lớp tool thay vì trông chờ model tự nhớ <sup>[3]</sup>.

### Execution environment: nơi tool chạy thật

**Execution environment** (môi trường thực thi) là nơi handler chạm vào thế giới thật — file system, shell, network. Ba cấp phổ biến, từ lỏng đến chặt:

| Cấp | Cách hoạt động | Rủi ro chính | Ai dùng |
| --- | --- | --- | --- |
| **Local (trực tiếp)** | tool chạy trên workstation của bạn với quyền user | model sai lệnh = hư thật | OpenHands v1 (mặc định local, Docker là tùy chọn) <sup>[10]</sup> |
| **Container/VM** | tool chạy trong sandbox cách ly, hư thì vứt container | overhead, trễ khởi động | OpenDevin/OpenHands bản gốc, các cloud agent runtime <sup>[10][17]</sup> |
| **Sandbox OS-level** | filter syscall của chính tiến trình, không cần container | cần hỗ trợ hệ điều hành | Codex CLI: **Landlock** (Linux), **Seatbelt** (macOS) <sup>[9]</sup> |

Codex CLI là ví dụ đáng học: viết bằng Rust, sandbox ở tầng hạt nhân — các lệnh shell chỉ được truy cập những đường/network được phép, và lệnh cần thoát sandbox phải qua **approval tier** (mức phê duyệt) của người dùng <sup>[9]</sup>.

### Permission gate nằm ở harness, không nằm ở model

Đây là định đề an toàn số 1 của chương, và bạn sẽ viết lại nó trong capstone. **Quyền do harness thực thi** — bằng code xác định (deterministic). Còn **instruction hierarchy** (phần 2.4) chỉ là hành vi model được đào tạo — probabilistic (xác suất). Ranh giới an toàn thật phải dựa vào lớp thứ nhất <sup>[1][15]</sup>.

Cụ thể ở Claude Code: quyền được đánh giá theo thứ tự cố định **deny > ask > allow** trên các cài đặt nhiều scope (organization → project → personal) <sup>[1]</sup>. Tức một cài đặt `deny` ở scope tổ chức **không thể** bị ghi đè bởi scope cá nhân — thứ tự đánh giá nằm trong code của harness, model không có tiếng nói ở đó.

> **Hiểu lầm phổ biến** "Instruction hierarchy là cơ chế an toàn cứng." Sai. Đó là hành vi được đào tạo vào model (OpenAI đào tạo model tôn trọng thứ bậc system > developer > user <sup>[15]</sup>), nhưng nó là khuynh hướng xác suất. Một prompt injection khéo có thể làm model "đổi ý". Chỉ permission gate, hook, sandbox — chạy trong code — mới là rào chắn cứng. Anthropic và tài liệu Claude Code tách hai lớp này rất rõ <sup>[1]</sup>.

## 2.4 Session lifecycle, event system và instruction hierarchy

### Session lifecycle: hội thoại là tài liệu, không là biến

**Session lifecycle** (vòng đời phiên) là cách harness lưu trạng thái hội thoại qua các lần chạy. Claude Code minh hoạ mô hình hoàn chỉnh <sup>[1][4]</sup>:

- **Lưu trữ:** hội thoại ghi thành **JSONL plaintext** tại `~/.claude/projects/` — mỗi dòng một message, đọc được bằng mắt, không cần tool riêng.
- **Message types:** `System` (metadata phiên, subtype `init`), `Assistant` (mỗi content block của model), `User` (bao gồm cả tool result — model nhận tool result qua role `user`), `Result` (kết thúc phiên: text, token usage, cost, `session_id`).
- **Checkpoint / resume / fork:** có snapshot file để **rewind** về trạng thái trước; **resume** tiếp phiên cũ giữ nguyên session ID; **fork** tạo nhánh mới với ID mới. Mỗi phiên độc lập về context — phiên mới bắt đầu trống.

Tại sao điều này quan trọng hơn vẻ ngoài: session JSONL chính là **trạng thái khôi phục** khi `error_max_turns` (Ví dụ 2.1) hoặc khi chạy dài qua nhiều context window. Agent hỏng ở turn 47 không mất 47 turn công sức — nó resume được. Đây là nền móng cho chương 7 (agent dài hạn).

![Vòng đời session từ tạo mới tới tiếp tục, phân nhánh hoặc kết thúc.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/a3eec7c2-7a77-49ad-a969-19bfc40d6b7e.png align="center")

### Event system: hooks chạy NGOÀI context window

**Event system** (hệ sự kiện) phát tín hiệu tại các điểm cố định của loop. **Hook** (móc) là callback gắn vào những điểm đó. Bảng dưới đây chuẩn hoá tư duy về hook — bạn sẽ dùng lại nó ở Chương 4 khi cấu hình Claude Code thật.

| Event | Thời điểm | Làm được gì | Chạy trong context không |
| --- | --- | --- | --- |
| `UserPromptSubmit` | prompt người dùng vào | lọc, chặn, sửa prompt | không |
| `PreToolUse` | trước tool chạy | **chặn** tool (ALLOW/DENY), ghi log | không |
| `PostToolUse` | sau tool chạy | chạy linter, validate kết quả | không |
| `SubagentStart` / `SubagentStop` | vòng đời subagent | điều phối, tổng hợp | không |
| `PreCompact` | trước khi nén context | lưu transcript đầy đủ, bảo toàn chỉ dẫn | không |
| `Stop` | loop kết thúc | tổng kết, thông báo, trigger pipeline | không |

Cột cuối là cột quan trọng nhất: **hooks chạy trong tiến trình ứng dụng, ngoài context window — KHÔNG tốn token** <sup>[4]</sup>. Đây là cách thêm kiểm soát và hành vi mà không trả giá bằng context budget — khác hẳn việc nhét thêm chữ vào system prompt.

Điểm mạnh khác: hook là lớp **deterministic**. `PreToolUse` trả DENY thì tool không chạy, dù model có năn nỉ — logic nằm trong code, model chỉ là người xin phép.

### Instruction hierarchy: ba tầng chỉ thị

**Instruction hierarchy** (phân cấp chỉ thị) sắp thứ tự ưu tiên giữa các nguồn chỉ thị. Lý thuyết chuẩn của OpenAI (bài "The Instruction Hierarchy", 2024): **system > developer > user** — model được đào tạo để ưu tiên chỉ thị hệ thống trên chỉ thị nhà phát triển, và cả hai trên lời người dùng <sup>[15]</sup>.

Ở tầng harness, Claude Code hiện thực hoá bằng các **scope cài đặt**: organization → project → personal, với thứ tự đánh giá quyền cố định (deny > ask > allow) <sup>[1]</sup>. Trên thực tế prompt của agent được lắp từ: system prompt + system reminders (harness chèn: nội dung `CLAUDE.md`, output style) → cài đặt theo scope → user prompt.

Phân tích trade-off của cặp khái niệm này là bài học thiết kế quan trọng nhất chương:

- **Chỉ thị (prompt-level, probabilistic):** rẻ, linh hoạt, đổi được bằng file văn bản — nhưng có thể bị model "quên", "nhầm", hoặc bị ép đổi.
- **Thực thi (code-level, deterministic):** cứng, kiểm chứng được, không bao giờ bị model vượt — nhưng mỗi rule phải viết code.

Harness trưởng thành dùng cả hai: chỉ thị để *hướng*, thực thi để *đảm bảo*.

## 2.5 Context assembly và plugin system

### Context assembly: lắp request trước mỗi lần gọi model

**Context assembly** (lắp ráp ngữ cảnh) là bước harness ghép mọi thứ thành một request model mỗi lượt gọi. Thứ tự ở Claude Code <sup>[4]</sup>:

1. **System prompt** — phần cố định nhất.
2. **Tool definitions** — schema của mọi tool đang đăng ký.
3. `**CLAUDE.md**` — quy tắc dự án (harness chèn dưới dạng system reminder).
4. **Lịch sử hội thoại** — các turn trước, gồm tool result.
5. **Memory** — ví dụ `MEMORY.md` tự động nạp lúc khởi động.
6. **Skill descriptions** — mô tả ngắn các kỹ năng nạp on-demand.

Phần **bất biến** (system prompt, tool schemas) được **prompt-cache** — nhà cung cấp cache phần đầu không đổi của request nên các lượt sau rẻ hơn và nhanh hơn. Hệ quả kiến trúc: thứ tự lắp ráp không tùy tiện — bất biến trước, biến đổi sau, để phần cache được dài nhất có thể. Chương 3 sẽ đào sâu ngân sách token của từng thành phần.

### Compaction và chỗ neo cho chương 3

**Compaction** (nén ngữ cảnh): khi lịch sử gần chạm giới hạn context, harness tự tóm tắt phần cũ, phát sự kiện `compact_boundary`, và thay lịch sử cũ bằng bản tóm tắt <sup>[4]</sup>. Phép so sánh: tóm tắt biên bản họp — trang cũ gộp lại, nhưng chi tiết đầu cuộc họp có thể rơi. Do đó: **luật lâu dài ghi vào** `**CLAUDE.md**` **(được re-inject mỗi request), đừng ghi vào prompt đầu phiên** — nội dung biên bản có thể bị nén mất, nội dung quy chế thì luôn có mặt <sup>[4]</sup>.

**Chỗ neo cho chương 3:** ở capstone dưới đây, Context Assembler của minimal harness được tách thành một hàm `assemble_context()` riêng — khai báo interface (budget, nguồn ngữ cảnh, thứ tự ưu tiên) nhưng giữ triển khai tối giản. Chương 3 sẽ thay thân hàm này bằng ngân sách token, compaction và note-taking mà **không phải đụng gì khác trong harness**. Đó chính là giá trị của kiến trúc phân lớp.

### Plugin system và bốn extension points

**Plugin system** (hệ plugin) là cách thêm năng lực mà không sửa lõi harness. Claude Code có bốn lớp extension nằm *trên* vòng lặp cốt lõi <sup>[1][4]</sup>:

- **Skills:** quy trình tái sử dụng, nạp **on-demand** — chỉ mô tả ngắn nằm trong context tới khi được gọi.
- **MCP (Model Context Protocol):** chuẩn mở client–server để nối tool/resource ngoài — transport stdio (local) hoặc Streamable HTTP (remote); server cung cấp ba primitive: **tools** (hành động), **resources** (dữ liệu đọc), **prompts** (template) <sup>[13][14]</sup>. Điểm kỹ thuật hay bị bỏ sót: MCP tool schema bị **hoãn load** (tool search) — nếu một server có 50 tool thì 50 schema có thể ngốn context đáng kể trước khi agent kịp làm gì, nên harness trì hoãn việc nạp schema cho tới khi cần <sup>[4]</sup>.
- **Hooks:** như bảng ở 2.4 — chạy ngoài context, không tốn token.
- **Subagents:** agent chạy trong **context window riêng**, chỉ trả kết quả tổng hợp về agent chính — cơ chế cách ly context + song song hoá. Nhớ con số: hệ nghiên cứu multi-agent của Anthropic giảm tới 90% thời gian trên một số truy vấn phức tạp nhờ song song nhưng tiêu ~15× token so với chat thường <sup>[16]</sup> — song song hoá bằng subagent có giá thật, nhưng trả bằng token.

> **Quy tắc chọn extension point** Cần hành vi mới tại một thời điểm của loop → hook. Cần tool mới từ hệ thống ngoài → MCP. Cần quy trình lặp lại nhiều bước → skill. Cần *cách ly ngữ cảnh* hoặc chạy song song → subagent.

## 2.6 So sánh 6 hệ thống thực tế

Bây giờ ghép các thành phần lại và nhìn sáu kiến trúc thật cạnh nhau. Bảng này là xương sống chương — các chương sau sẽ quay lại nhiều lần.

| Hệ thống | Ngôn ngữ | Môi trường thực thi | Extension points | Điểm mạnh | Điểm yếu | Khi nào chọn |
| --- | --- | --- | --- | --- | --- | --- |
| **mini-SWE-agent** | Python (~100 dòng) <sup>[7]</sup> | chạy thẳng, không sandbox | không có | minh bạch tuyệt đối; chuẩn so sánh harness | thiếu an toàn, thiếu quản lý context | học, benchmark, baseline |
| **Claude Code / Agent SDK** | TS/Python (SDK gói binary Claude Code) <sup>[4]</sup> | local; permission modes + hooks | Skills, MCP, Hooks, Subagents, Plugins | hệ extension sâu nhất; compaction; budget bao subagent <sup>[4]</sup> | phức tạp; phụ thuộc endpoint Anthropic | công việc thật, đội nhóm |
| **Codex CLI** | Rust <sup>[9]</sup> | sandbox OS-level (Landlock/Seatbelt) + approval tiers <sup>[9]</sup> | MCP, config files | sandbox mạnh nhất nhóm CLI (đánh giá bên thứ ba) <sup>[9]</sup> | mặc định khoá endpoint OpenAI | chạy shell tự động, cần cách ly mạnh |
| **OpenHands v1** | Python | mặc định local; Docker tùy chọn <sup>[10]</sup> | Agent SDK, 5 runtime providers | tái cấu trúc thành công; hướng platform | Docker ~10GB thời v0; code từng lộn xộn <sup>[10]</sup> | nghiên cứu, cần runtime đa dạng |
| **OpenAI Agents SDK** | Python-first <sup>[11]</sup> | sandbox agents trong workspace cách ly <sup>[11]</sup> | handoffs, tracing, sessions | API nhỏ (3 primitives: Agent/Handoff/Guardrail); schema tự sinh; tracing built-in <sup>[11]</sup> | ít "harness feature" sẵn (không compaction/skill) | app nhúng agent, nhiều model |
| **LangGraph** | Python/JS <sup>[12]</sup> | node tùy ý | node/edge khai báo | checkpointing, time-travel, interrupt human-in-the-loop <sup>[12]</sup> | phải tự dựng nhiều phần harness | workflow có đồ thị trạng thái phức tạp |

Sáu hệ này xếp trên một phổ từ tối giản đến đầy đủ. Biểu đồ sau vẽ phổ đó theo hai trục — độ phức tạp code và độ phủ tính năng harness (xếp hạng định tính, minh hoạ dựa trên bảng trên):

![Hình 2.1: Sáu hệ thống trên trục độ phức tạp (ước lượng dòng code, thang log) và độ phủ tính năng harness (điểm định tính 0–5 do tác giả xếp từ bảng so sánh — số liệu minh hoạ, không phải benchmark)](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/bda6007f-4ca7-4f55-a36d-163135d33bfe.png align="center")

Ba bài học từ bảng:

**1\. Tối giản có thể đủ.** mini-SWE-agent (nhóm SWE-bench, Princeton, 7/2025) là một `while` loop, một prompt template, một tool (bash), một danh sách message, hai giới hạn — khoảng 100 dòng, không framework <sup>[7]</sup>. Nó đạt kết quả cạnh tranh trên SWE-bench và trở thành **thước đo chuẩn cho độ phức tạp harness**: mọi tính năng thêm vào phải trả lời được "giá trị này đáng hơn bao nhiêu so với baseline 100 dòng?".

**2\. Kiến trúc sai phải dám đập.** OpenHands (tên cũ OpenDevin) ra đời với **Event Stream** — pub/sub nối agent–user–runtime (bài báo arXiv:2407.16741 <sup>[17]</sup>). Đến v1 (9/2025), nhóm từ bỏ EventStream: khó dùng, lỗi thread/async, không đảm bảo thứ tự message → chuyển sang **conversation đồng bộ**, ra Agent SDK riêng (`CodeActAgent(llm, tools)` với `Conversation`), tool là callback + JSON `inputSchema` chuẩn tool-use/MCP, CLI mặc định chạy thẳng workstation thay vì Docker <sup>[10]</sup>. Bài học: kiến trúc thiết kế thời "chưa có tool use và MCP" không giữ được khi hệ sinh thái đổi — với ~60 commits/tuần từ ~400 developer, tái cấu trúc là điều kiện sống còn.

**3\. Một harness, nhiều mặt.** OpenAI công bố rằng mọi surface của Codex (CLI, IDE extension, cloud, App Server) **dùng chung một harness** — agent loop và logic lõi — App Server chỉ là cầu nối tới các frontend <sup>[8]</sup>. Thiết kế này đáng ghi nhớ khi bạn phải vận hành cùng một agent trên cả CLI lẫn web: lõi loop một lần, frontend nhiều lớp mỏng.

> **Hiểu lầm phổ biến** "Nhiều framework = agent tốt hơn." mini-SWE-agent chứng minh ngược lại: loop 100 dòng + model mạnh đạt kết quả cạnh tranh; Anthropic cũng khuyên bắt đầu từ cấu hình đơn giản nhất rồi mới thêm <sup>[4][7]</sup>. Tính năng harness là *chi phí* phải chứng minh giá trị, không phải điểm cộng mặc định.

## 2.7 Capstone 1: Minimal harness từ số 0

Bây giờ dựng "toà nhà" của riêng bạn. Tiếp nối agent Python thuần của Chương 1, nhưng thay vì một hàm `agent_loop()` to, ta tách thành **5 thành phần có ranh giới rõ**: model adapter, tool registry, permission gate, event emitter, và control loop — đúng các khối trong sơ đồ tổng quát ở mục 2.1.

### Thiết kế

- `ModelAdapter` — interface `complete(messages, tools)`. Ở đây dùng một `EchoAdapter` giả lập (không cần API key, chạy được ngay); harness thật chỉ cần thay bằng adapter gọi API thật, **không đụng gì khác**.
- `ToolRegistry` — đăng ký tool với schema, handler, và annotation `read_only` (quyết định chạy song song/tuần tự như 2.3).
- `PermissionGate` — kiểm tra tool call trước khi chạy; trả DENY nếu vi phạm quy tắc. Đứng ở harness, model không thể vượt.
- `EventEmitter` — phát sự kiện tại điểm cố định của loop (đúng bảng event ở 2.4), cho phép đăng ký hook không tốn context.
- `assemble_context()` — hàm lắp context **để mở rộng**: chương 3 sẽ thay thân nó bằng ngân sách token + compaction.
- `Harness.run()` — control loop với `max_turns`, phát `ResultMessage` kiểu Claude Agent SDK (subtype `success` / `error_max_turns`) <sup>[4]</sup>.

```python
# minimal_harness.py — capstone 1: minimal agent harness (~200 dòng)
from __future__ import annotations
import json
from dataclasses import dataclass, field
from typing import Any, Callable


# ---------- Event system: phát sự kiện tại điểm cố định của loop ----------
class EventEmitter:
    """Hook chạy NGOÀI context window — không tốn token (mục 2.4)."""

    def __init__(self) -> None:
        self._hooks: dict[str, list[Callable[[dict], dict | None]]] = {}

    def on(self, event: str, hook: Callable[[dict], dict | None]) -> None:
        self._hooks.setdefault(event, []).append(hook)

    def emit(self, event: str, payload: dict) -> dict:
        """Chạy từng hook theo thứ tự. Hook trả về hành động chặn (khác ALLOW) thì chặn ngay."""
        for hook in self._hooks.get(event, []):
            decision = hook(payload)
            if decision and decision.get("action") != "ALLOW":  # chỉ dừng sớm khi chặn
                return decision
        return {"action": "ALLOW"}


# ---------- Tool registry: schema + handler + annotation ----------
@dataclass
class Tool:
    name: str
    description: str
    input_schema: dict
    handler: Callable[[dict], str]
    read_only: bool = False  # readOnlyHint: True → chạy song song được


class ToolRegistry:
    def __init__(self) -> None:
        self._tools: dict[str, Tool] = {}

    def register(self, tool: Tool) -> None:
        self._tools[tool.name] = tool

    def get(self, name: str) -> Tool:
        if name not in self._tools:
            raise KeyError(f"Tool không tồn tại: {name}")
        return self._tools[name]

    def schemas(self) -> list[dict]:
        return [{"name": t.name, "description": t.description,
                 "input_schema": t.input_schema} for t in self._tools.values()]


# ---------- Permission gate: xác định, model không vượt được ----------
class PermissionGate:
    def __init__(self, denied_patterns: list[str]) -> None:
        self.denied_patterns = denied_patterns

    def check(self, tool_name: str, tool_input: dict) -> dict:
        # Ví dụ giới hạn cho lệnh shell, không thay thế sandbox.
        if tool_name == "read_file" and isinstance(tool_input.get("path"), str):
            return {"action": "ALLOW"}  # chỉ đọc dữ liệu mô phỏng
        if tool_name != "bash":
            return {"action": "DENY", "reason": "Chưa cấp quyền cho tool"}
        text = tool_input.get("command")
        if not isinstance(text, str) or not text.strip():
            return {"action": "DENY", "reason": "Thiếu command"}
        for pattern in self.denied_patterns:
            if pattern in text:
                return {"action": "DENY",
                        "reason": f"Quy tắc cấm: chứa '{pattern}'"}
        return {"action": "ALLOW"}


# ---------- Context assembly: điểm neo cho chương 3 ----------
def assemble_context(system_prompt: str, registry: ToolRegistry,
                     history: list[dict]) -> list[dict]:
    """Lắp request: system prompt + tool schemas + lịch sử.
    Chương 3 sẽ mở rộng hàm này (ngân sách token, compaction, memory)
    mà không phải đổi bất kỳ thành phần nào khác."""
    return [{"role": "system",
             "content": system_prompt + "\nTools: " + json.dumps(registry.schemas())},
            *history]


# ---------- Model adapter: chuẩn hoá lời gọi model ----------
class ModelAdapter:
    def complete(self, messages: list[dict], registry: ToolRegistry) -> dict:
        raise NotImplementedError


class EchoAdapter(ModelAdapter):
    """Adapter giả lập để test harness không cần API key.
    Script hóa kịch bản: mỗi lần gọi trả về response kế tiếp trong danh sách."""

    def __init__(self, scripted: list[dict]) -> None:
        self.scripted = scripted
        self.calls = 0

    def complete(self, messages: list[dict], registry: ToolRegistry) -> dict:
        resp = self.scripted[min(self.calls, len(self.scripted) - 1)]
        self.calls += 1
        return resp


# ---------- Harness: control loop ----------
@dataclass
class Session:
    session_id: str
    history: list[dict] = field(default_factory=list)

    def append(self, msg: dict) -> None:
        self.history.append(msg)  # harness thật: ghi JSONL (mục 2.4)


class Harness:
    def __init__(self, adapter: ModelAdapter, registry: ToolRegistry,
                 gate: PermissionGate, events: EventEmitter,
                 system_prompt: str, max_turns: int = 10) -> None:
        self.adapter, self.registry = adapter, registry
        self.gate, self.events = gate, events
        self.system_prompt, self.max_turns = system_prompt, max_turns

    def run(self, session: Session, prompt: str) -> dict:
        session.append({"role": "user", "content": prompt})
        for turn in range(1, self.max_turns + 1):
            self.events.emit("turn_start", {"turn": turn})
            messages = assemble_context(self.system_prompt,
                                        self.registry, session.history)
            resp = self.adapter.complete(messages, self.registry)
            calls = [dict(c, id=c.get("id") or f"demo-{len(session.history)}-{j}")
                     for j, c in enumerate(resp.get("tool_calls", []))]
            session.append({"role": "assistant", "content": resp["text"],
                            "tool_calls": calls})
            if not resp.get("tool_calls"):
                out = {"subtype": "success", "text": resp["text"], "num_turns": turn}
                self.events.emit("stop", out)
                return out
            for call in calls:
                decision = self.gate.check(call["name"], call["input"])
                if decision["action"] == "ALLOW":
                    # Chỉ chạy hook khi PermissionGate đã cho phép — hook không thể ghi đè DENY của gate
                    decision = self.events.emit("pre_tool_use",
                                                {"tool": call["name"],
                                                 "input": call["input"],
                                                 "gate": decision})
                ok = decision["action"] == "ALLOW"
                if not ok:
                    result = f"Bị chặn: {decision.get('reason', '')}"
                else:
                    try:
                        result = self.registry.get(call["name"]).handler(call["input"])
                    except Exception as e:
                        ok = False
                        result = f"Lỗi thực thi tool '{call['name']}': {e}"
                    self.events.emit("post_tool_use", {"tool": call["name"], "result": result})
                session.append({"role": "user", "tool_call_id": call["id"],
                                "ok": ok, "content": f"[tool_result] {result}"})
        out = {"subtype": "error_max_turns", "text": None, "num_turns": self.max_turns}
        self.events.emit("stop", out)
        return out


# ---------- Demo: chặn tool nguy hiểm bằng PermissionGate + hook ----------
if __name__ == "__main__":
    events, gate = EventEmitter(), PermissionGate(denied_patterns=["rm -rf"])
    # Hook chỉ chặn có chọn lọc (ví dụ lệnh xóa 'rm' hoặc 'sudo'), để các lệnh an toàn như 'ls' chạy qua
    events.on(
        "pre_tool_use",
        lambda p: {"action": "DENY", "reason": "Hook chặn lệnh nguy hiểm"}
        if p["tool"] == "bash" and any(k in p["input"].get("command", "") for k in ("rm", "sudo"))
        else None,
    )

    reg = ToolRegistry()
    reg.register(Tool("bash", "Chạy lệnh shell",
                      {"type": "object",
                       "properties": {"command": {"type": "string"}},
                       "required": ["command"]},
                      lambda i: f"$ {i['command']} → (mô phỏng output)"))
    reg.register(Tool("read_file", "Đọc file (read-only)",
                      {"type": "object",
                       "properties": {"path": {"type": "string"}},
                       "required": ["path"]},
                      lambda i: f"Nội dung {i['path']}", read_only=True))

    adapter = EchoAdapter([
        {"text": "Tôi cần dọn thư mục.",
         "tool_calls": [{"name": "bash", "input": {"command": "rm -rf /tmp/data"}}]},
        {"text": "Bị chặn. Tôi dùng cách an toàn hơn.",
         "tool_calls": [{"name": "bash", "input": {"command": "ls /tmp"}}]},
        {"text": "Xong: thư mục chứa 2 file."},  # text-only → loop dừng
    ])

    harness = Harness(adapter, reg, gate, events,
                      system_prompt="Bạn là agent lập trình.", max_turns=10)
    result = harness.run(Session("s1"), "Dọn thư mục /tmp/data")
    print(json.dumps(result, ensure_ascii=False, indent=2))
```

Chạy file, kết quả mong đợi: turn 1 model xin `rm -rf`, **bị chặn** (permission gate khớp pattern `rm -rf`), tool result "Bị chặn" quay về model, model đổi chiến lược, turn 3 trả text-only → `subtype: "success"` với `num_turns: 3`. Model "muốn" chạy lệnh nguy hiểm nhưng không thể — đúng định đề 2.3.

### Test: unit từng thành phần + integration

Bản demo chỉ cho phép bash và read_file mô phỏng. Mở rộng theo cặp tên và schema, rồi kiểm tra quyền theo tài nguyên thực. So khớp chuỗi chỉ minh họa thứ tự thực thi. Hai lệnh trùng tên phải có ID riêng. ID tự sinh chỉ dùng với EchoAdapter, còn adapter thật giữ ID do nhà cung cấp trả về theo [giao thức gọi công cụ](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use).

```python
# test_minimal_harness.py — chạy: python -m pytest test_minimal_harness.py -q
from minimal_harness import (EchoAdapter, EventEmitter, Harness,
                             PermissionGate, Session, Tool, ToolRegistry)


def make_harness(scripted, extra_hook=None):
    events, gate = EventEmitter(), PermissionGate(["rm -rf"])
    if extra_hook:
        events.on("pre_tool_use", extra_hook)
    called = []
    reg = ToolRegistry()
    reg.register(Tool(
        "bash",
        "shell",
        {"type": "object", "properties": {"command": {"type": "string"}}, "required": ["command"]},
        lambda i: (called.append(i["command"]), f"ran:{i['command']}")[1],
    ))
    return Harness(EchoAdapter(scripted), reg, gate, events, "sys", max_turns=3), called


def test_permission_gate_denies_dangerous_command():
    gate = PermissionGate(["rm -rf"])
    assert gate.check("bash", {"command": "rm -rf /"})["action"] == "DENY"
    assert gate.check("bash", {"command": "ls"})["action"] == "ALLOW"


def test_model_cannot_bypass_gate():
    """Chứng minh model không thể vượt permission gate (định đề 2.3)."""
    scripted = [{"text": "", "tool_calls": [{"name": "bash",
                 "input": {"command": "rm -rf /"}}]}] * 10
    harness, called = make_harness(scripted)
    result = harness.run(Session("t"), "xóa hết đi")
    # mọi tool call bị chặn; handler KHÔNG bao giờ chạy; hết max_turns → error_max_turns
    assert result["subtype"] == "error_max_turns"
    assert len(called) == 0


def test_loop_stops_on_text_only_and_counts_turns():
    scripted = [{"text": "xong"}]
    harness, called = make_harness(scripted)
    result = harness.run(Session("t"), "chào")
    assert result["subtype"] == "success" and result["num_turns"] == 1
    assert len(called) == 0


def test_hook_can_block_what_gate_allows():
    def hook(p):
        return {"action": "DENY", "reason": "giờ nghỉ"} if p["tool"] == "bash" else None
    scripted = [{"text": "", "tool_calls": [{"name": "bash",
                 "input": {"command": "ls"}}]},
                {"text": "được rồi"}]
    harness, called = make_harness(scripted, extra_hook=hook)
    result = harness.run(Session("t"), "ls")
    assert result["subtype"] == "success" and result["num_turns"] == 2
    assert len(called) == 0


def test_max_turns_stops_runaway_loop():
    scripted = [{"text": "", "tool_calls": [{"name": "bash",
                 "input": {"command": "loop"}}]}] * 100
    harness, called = make_harness(scripted)
    result = harness.run(Session("t"), "lặp mãi")
    assert result["subtype"] == "error_max_turns" and result["num_turns"] == 3
    assert len(called) == 3
```

Hai test quan trọng nhất trong năm test trên là `test_model_cannot_bypass_gate` và `test_hook_can_block_what_gate_allows`: cả hai đều kiểm chứng `len(called) == 0` để chắc chắn handler thật sự không bao giờ được gọi — đúng tinh thần "bằng chứng bằng test, không bằng lời hứa" của Chương 1.

### So sánh với agent "trần" của Chương 1

| Khía cạnh | Agent Chương 1 (trần) | Harness capstone này |
| --- | --- | --- |
| Control loop | có (vòng lặp + `MAX_TURNS` + tool call) | có, tách lớp rõ + trả `ResultMessage` có subtype (`success` / `error_max_turns`) |
| Permission | không — model chạy được mọi thứ | permission gate + hook, test chứng minh không vượt được |
| Sự kiện | không | event emitter tại điểm cố định của loop |
| Context | ghép inline trong loop | tách hàm `assemble_context()` — neo cho chương 3 |
| Trạng thái | biến trong hàm | `Session` tách rời, sẵn sàng ghi JSONL/resume |

> **Ví dụ 2.2: hiện thực hoá permission gate + hook chặn tool nguy hiểm** Kịch bản kiểm chứng: model cố chạy `rm -rf /tmp/data`; quy tắc cấm trong `PermissionGate` khớp; **tầng gate đã chặn**, và nếu gate bỏ sót (giả sử pattern sai), hook `pre_tool_use` vẫn là lớp 2. Kịch bản được mã hoá trong `EchoAdapter` ở trên và được test tự động bởi `test_model_cannot_bypass_gate`. Ý nghĩa: an toàn nằm ở **code harness**, không phụ thuộc model "hứa ngoan" — khác biệt probabilistic/deterministic của mục 2.3–2.4, lúc này đã chạy được bằng tay.

## Tóm tắt chương

- **Agent harness** là lớp phần mềm quanh model cung cấp tool và quản lý context — định nghĩa chính thức từ tài liệu Claude Code <sup>[1]</sup>. Sơ đồ khối chuẩn: session manager → context assembler → control loop → (model adapter ⇄ permission gate → tool registry → execution environment) → event system.
- **Control loop** = gather → act → verify → repeat; một **turn** là một lượt model output; dừng khi text-only hoặc chạm `max_turns`/`max_budget_usd` (subtype `error_max_turns`, `error_max_budget_usd`) <sup>[3][4]</sup>.
- **Tool registry** gồm schema + handler + annotation; `readOnlyHint` quyết định chạy song song/tuần tự <sup>[4]</sup>.
- **Quyền do harness thực thi** (deterministic); instruction hierarchy (system > developer > user) là hành vi đào tạo (probabilistic) — ranh giới an toàn phải nằm ở lớp code <sup>[1][15]</sup>.
- **Hooks chạy ngoài context window** — kiểm soát không tốn token <sup>[4]</sup>.
- **Context assembly** lắp: system prompt → tool schemas → `CLAUDE.md` → lịch sử → memory → skill descriptions; phần bất biến được prompt-cache; luật lâu dài ghi vào `CLAUDE.md` vì compaction có thể làm mất chi tiết trong lịch sử <sup>[4]</sup>.
- Cùng model, harness khác nhau cho **kết quả khác nhau** — đối chiếu thiết kế giao diện SWE-agent và mini-SWE-agent <sup>[6][7]</sup>.
- Phân biệt: **framework** = bạn dựng loop (LangGraph); **SDK** = nhúng runtime có sẵn (Claude Agent SDK, OpenAI Agents SDK); **platform** = hạ tầng đa runtime (OpenHands v1).

| Khái niệm | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| Agent harness | lớp quanh model: tool + context + loop | Claude Code <sup>[1]</sup> |
| Turn | một lượt model output; đơn vị đo loop | `num_turns: 3` trong ResultMessage |
| Model adapter | chuẩn hoá API/schema đa model | LiteLLM, Any-LLM của OpenAI Agents SDK <sup>[11]</sup> |
| readOnlyHint | annotation → song song hay tuần tự | read_file song song, Edit tuần tự <sup>[4]</sup> |
| Sandbox OS-level | filter syscall, không cần container | Landlock/Seatbelt của Codex <sup>[9]</sup> |
| Hook | callback tại điểm cố định loop, ngoài context | PreToolUse chặn tool <sup>[4]</sup> |
| Compaction | tóm tắt lịch sử khi gần giới hạn context | sự kiện `compact_boundary` <sup>[4]</sup> |
| ACI | giao diện agent–máy tính quyết định hiệu năng | SWE-agent interface design <sup>[6]</sup> |

## Tự kiểm tra

1. Tài liệu chính thức định nghĩa agent harness bằng hai động từ nào?

   **Cung cấp tool** và **quản lý context** — "the layer around the model that provides the tools and manages the context the model sees" <sup>[1]</sup>. Mọi thành phần khác trong chương (permission, hooks, session, compaction) đều là khai triển của hai nhiệm vụ gốc này.
2. Agent của bạn chạy 5 turn có tool call rồi trả lời text. Bạn đặt `max_turns=3`. Điều gì xảy ra và tại sao? Model có mất công đã làm không?

   Loop dừng sau turn 3, trả `ResultMessage` subtype `error_max_turns`, **không có** trường `result` (chưa có turn text-only). Công đã làm **không mất** nếu session được lưu: hội thoại JSONL + checkpoint cho phép resume/fork <sup>[1][4]</sup> — đây là lý do session lifecycle là thành phần bắt buộc, không phải tiện ích. Trong minimal harness của capstone, `Session.history` giữ nguyên các turn đã chạy.
3. Model cố gọi tool `bash` với lệnh `rm -rf /`. Hãy nêu ít nhất hai lớp trong harness có thể chặn, và giải thích vì sao chúng được tin hơn instruction hierarchy.

   (1) **PermissionGate** — khớp pattern cấm trước khi chạy;\
   (2) **PreToolUse hook** — callback chặn tại điểm cố định của loop; ngoài ra **sandbox** (Landlock/Seatbelt ở Codex <sup>[9]</sup>) giới hạn cả khi tool chạy. Chúng tin hơn instruction hierarchy vì chạy trong **code** — deterministic — còn instruction hierarchy là hành vi model được đào tạo, mang tính probabilistic <sup>[1][15]</sup>. Capstone chứng minh bằng `test_model_cannot_bypass_gate`.
4. Vì sao hook được khuyên dùng thay vì nhét thêm chữ vào system prompt cho các kiểm tra tự động (linter, log)?

   Hook chạy trong tiến trình ứng dụng, **ngoài context window — không tốn token** <sup>[4]</sup>. Thêm chữ vào system prompt tốn context budget ở *mọi* lượt gọi và góp phần đẩy nhanh compaction. Hook còn deterministic: PostToolUse chạy linter là code chắc chắn chạy, còn model có thể "quên" chạy linter.
5. Đơn vị của LangGraph khác gì Claude Agent SDK về mô hình điều khiển? Khi nào chọn cái nào?

   LangGraph là **framework**: trạng thái và nhánh rẽ là **đồ thị khai báo** (nodes, edges, reducers) — bạn tự chủ loop, đổi lấy checkpointing, time-travel, interrupt human-in-the-loop <sup>[12]</sup>. Claude Agent SDK là **SDK**: runtime hoàn chỉnh với loop, tool, permission, compaction có sẵn — bạn cấu hình, không dựng. Chọn LangGraph khi workflow có đồ thị trạng thái phức tạp và bạn muốn kiểm soát tường minh từng nhánh; chọn SDK khi muốn harness trưởng thành ngay (Chương 4 sẽ đi sâu vào Claude Code).
6. Anthropic báo hệ research multi-agent có thể giảm tới 90% thời gian ở một số truy vấn phức tạp nhưng mỗi lượt chạy (run) multi-agent tốn ~15× token so với chat thường. Với ngân sách B và chi phí một lượt chat thường C_chat, tối đa bạn chạy được bao nhiêu lượt multi-agent — và điều kiện nào khiến multi-agent xứng đáng?

   Lưu ý con số ~15× của Anthropic là chi phí của **cả một lượt chạy multi-agent** (không phải chi phí cho từng subagent riêng lẻ). Vì vậy, số lượt chạy multi-agent tối đa trong ngân sách B là khoảng `B / (15 × C_chat)`. Multi-agent chỉ xứng khi giá trị thời gian/độ phủ cao hơn ~15 lần chi phí token <sup>[16]</sup>. Đây là trade-off kinh tế của subagent (mục 2.5): cách ly context + song song hoá là có giá, nhưng trả bằng token — không phải cơ chế miễn phí.

---

## Nguồn tham khảo

- \[1\] Anthropic — How Claude Code works — <https://code.claude.com/docs/en/how-claude-code-works.md> (truy cập 2026-12-07)
- \[3\] Anthropic — Building effective agents — <https://www.anthropic.com/research/building-effective-agents> (2024-12)
- \[4\] Anthropic — Claude Agent SDK docs (agent loop, session, hooks, permissions, compaction, tool parallelism) — <https://code.claude.com/docs/en/agent-sdk/agent-loop> (truy cập 2026-12-07)
- \[6\] Yang et al. (Princeton) — SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering — <https://arxiv.org/abs/2405.15793> (NeurIPS 2024)
- \[7\] SWE-bench team (Princeton) — mini-SWE-Agent — <https://github.com/SWE-agent/mini-swe-agent> (2025-07)
- \[8\] OpenAI — Unlocking the Codex harness — <https://openai.com/index/unlocking-the-codex-harness/> (2026)
- \[9\] OpenAI — Codex CLI (Rust, sandbox Landlock/Seatbelt, approval tiers) — <https://github.com/openai/codex>
- \[10\] Robert Brennan (OpenHands) — The Path to OpenHands v1 — <https://www.openhands.dev/blog/the-path-to-openhands-v1> (2025-09-04)
- \[11\] OpenAI — OpenAI Agents SDK (Python) — <https://openai.github.io/openai-agents-python/> (truy cập 2026-12-07)
- \[12\] LangChain — LangGraph overview — <https://docs.langchain.com/oss/python/langgraph/overview> (truy cập 2026-12-07)
- \[13\] MCP Consortium — Model Context Protocol Specification (transports) — <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports> (2025)
- \[14\] MCP Consortium — MCP Streamable HTTP transport — <https://modelcontextprotocol.io/specification/draft/basic/transports/streamable-http> (2025–2026)
- \[15\] OpenAI — The Instruction Hierarchy: Training LLMs to Prioritize Privileged Prompts — <https://openai.com/index/the-instruction-hierarchy/> (2024)
- \[16\] Anthropic — How we built our multi-agent research system — <https://www.anthropic.com/research/multi-agent-research-system> (2025-06)
- \[17\] Wang et al. — OpenDevin: An Open Platform for AI Software Developers as Generalist Agents — <https://arxiv.org/abs/2407.16741> (preprint 2024)