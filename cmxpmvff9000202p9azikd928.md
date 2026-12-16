---
title: "Chương 6: Hệ thống Đa tác tử và Orchestration"
seoTitle: "Chương 6: Hệ thống Đa tác tử và Orchestration"
seoDescription: "Hãy tưởng tượng bạn là trưởng phòng kỹ thuật có một nhân viên cực giỏi. Việc "tìm hiểu 40 câu hỏi độc lập về thị trường" — nhân viên đó làm tuần tự mất cả…"
datePublished: 2026-12-16T04:31:39.442Z
cuid: cmxpmvff9000202p9azikd928
slug: chuong-6-he-thong-da-tac-tu-va-orchestration
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7768d554-28db-4b12-a9a6-4f3a22ae1b84.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7768d554-28db-4b12-a9a6-4f3a22ae1b84.png
tags: orchestration, llm, ai-agents, multi-agent

---

> **Trong chương này** Chương trước cho bạn **một** agent có skill, tool và hook riêng. Chương này trả lời: khi một agent không đủ, làm sao **giao việc cho nhiều agent** mà không sinh hỗn loạn? Bạn sẽ học 10 pattern **orchestration** (điều phối) — từ supervisor-worker đến event-driven — kèm cách các agent trao đổi, cách chia việc thành DAG, cách xử lý xung đột và phục hồi lỗi, cách chạy đa runtime (Claude Code + Codex CLI), và hoàn thành capstone 3: Multi-Agent Software Engineering Harness.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Chọn đúng pattern orchestration cho một bài toán cụ thể, nêu rõ lý do vì sao pattern kia kém phù hợp.
- Thiết kế brief giao việc (delegation brief) đủ 4 thành phần để worker không làm trùng hoặc làm lạc.
- Phân rã một mục tiêu thành DAG task, chạy song song có giới hạn, và xử lý task bị lỗi.
- Viết một orchestrator supervisor-worker bằng Python (2 worker + handoff + recovery) kèm test.
- Giải thích khi nào **single-agent là đủ** và vì sao đa hoá sai cách lại tệ hơn.
- Điều phối nhiều runtime khác nhau qua adapter chuẩn hoá, có isolation bằng git worktree.

## Vì sao cần nhiều agent: phép thử đầu tiên

Hãy tưởng tượng bạn là trưởng phòng kỹ thuật có một nhân viên cực giỏi. Việc "tìm hiểu 40 câu hỏi độc lập về thị trường" — nhân viên đó làm tuần tự mất cả ngày. Bạn thuê thêm 3 người, mỗi người nhận 10 câu, làm đồng thời — xong trong 3 giờ. Đó là giá trị của đa tác tử: **song song hoá và phân chuyên**.

Nhưng nếu việc là "refactor 5 file auth đang dính chặt vào nhau" mà bạn giao cho 3 người cùng sửa? Họ đè lên file của nhau, mỗi người thiếu nhìn tổng thể, và bạn mất cả buổi gỡ xung đột. Đó là mặt trái: **chi phí phối hợp có thể ăn mất lợi ích**.

Số liệu thực nghiệm cho thấy cả hai mặt này đều đo được. Hệ multi-agent research của Anthropic (2025) tăng **+90,2 %** chất lượng so với single-agent trên bài đánh giá nghiên cứu của họ — nhưng tiêu **khoảng 15× token** so với một lượt chat đơn, và mức tiêu thụ token giải thích khoảng **80 %** phương sai hiệu năng<sup>[1]</sup>. Ở chiều ngược lại, nghiên cứu MAST khảo sát 7 hệ multi-agent tiên tiến và đo thất bại từ **41 % đến 86,7 %** tùy hệ — phần lớn lỗi nằm ở *thiết kế hệ thống* và *lệch đồng bộ giữa các agent*, không phải ở model<sup>[2]</sup>.

> **Định nghĩaOrchestration** (điều phối): việc một thành phần — agent hoặc code thường — quyết định **agent nào làm việc gì, theo thứ tự nào, và kết quả được gộp thế nào**. **Orchestrator** là thành phần làm việc đó; **worker** là agent nhận việc và trả kết quả.

Và trước khi học thêm bất cứ gì, ghi nhớ quy tắc số một:

> **Quy tắc chọn đơn giản nhất** Anthropic khuyến nghị: bắt đầu từ **một agent duy nhất**; chỉ thêm agent khi có lợi ích đo được — song song hoá nhiệm vụ độc lập, tách nhiễu context, hoặc review độc lập<sup>[1]</sup>. Mỗi agent thêm vào là thêm token, thêm điểm lỗi giao tiếp, thêm chỗ khó debug. **"Nhiều agent = tốt hơn" là anti-pattern phổ biến nhất của chương này.**

## 6.1 Bản đồ 10 pattern orchestration

### 6.1.1 Nhìn tổng quan trước khi đi sâu

Cách tốt nhất để không bị choáng là xếp các pattern theo hai trục: **độ phức tạp triển khai** (bao nhiêu cơ chế phải viết) và **khả năng kiểm soát luồng** (bạn kiểm soát thứ tự và nhánh rẽ chặt tới mức nào).

![Hình 6.1: Bản đồ 10 pattern orchestration theo trục độ phức tạp triển khai và khả năng kiểm soát luồng. Pattern màu cam (điều phối) và xanh dương (dòng chảy) ở vùng trái-phải cân bằng là nơi hầu hết hệ thống thực tế nên ở.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7768d554-28db-4b12-a9a6-4f3a22ae1b84.png align="center")

Nhìn hình 6.1, bạn thấy ba điều. Thứ nhất, **sequential pipeline** nằm góc trái: ít cơ chế, kiểm soát cao — không có lý do gì dùng cái phức tạp hơn khi quy trình của bạn thật sự là một chuỗi. Thứ hai, **event-driven** ở góc phải dưới: rất phức tạp, kiểm soát luồng thấp (luồng nằm rải rác trong các subscription) — đây là pattern dành cho hệ lớn đa runtime, không phải cho công việc hàng ngày. Thứ ba, nhóm **điều phối** (router, supervisor, hierarchical) và **graph-based** chiếm vùng giữa-phải: chúng tốn công nhưng đổi lại bạn suy luận được "còn gì chưa xong".

### 6.1.2 Bảng tra cứu 10 pattern

Bảng dưới đây là công cụ tra cứu khi thiết kế: đọc cột "Use case điển hình" trước, rồi kiểm tra cột "Rủi ro chính" để biết mình phải phòng cái gì.

| Pattern | Cấu trúc | Use case điển hình | Chi phí | Rủi ro chính |
| --- | --- | --- | --- | --- |
| Sequential pipeline | A → B → C | Quy trình có thứ tự cứng: plan → code → review | Thấp | Lỗi lan truyền; không song song |
| Parallel fan-out | 1 tách → N chạy đồng thời → merge | Nhiệm vụ con độc lập, cần tốc độ | ~N× token | Xung đột tài nguyên chung |
| Router-specialist | 1 router phân loại → 1 chuyên gia | Nhiều loại input, mỗi loại cần tool/prompt khác | Thấp | Phân loại sai = sai cả luồng |
| Supervisor-worker | 1 điều phối → N worker cùng cấp → tổng hợp | Task tách rời được, cần tổng hợp | Tùy số worker và độ dài ngữ cảnh | Orchestrator là bottleneck |
| Hierarchical | Supervisor có supervisor con | Hệ lớn, nhiều nhánh chuyên môn | Cao | Chậm, chồng lớp lỗi |
| Graph-based (LangGraph) | Đồ thị trạng thái, conditional edges, checkpoint | Luồng phức tạp, cần loop/human-in-the-loop | Trung bình–cao | Cấu hình phức tạp |
| Evaluator-optimizer | Generator ↔ Critic lặp | Có tiêu chí kiểm tra được (test pass, format đúng) | Vòng lặp lặp chi phí | Critic thiên lệch |
| Debate | N proposer → k vòng phản biện → judge | Câu hỏi có luận điểm tranh chấp | ~N×k vòng | Cùng model = cùng thiên kiến |
| Consensus (vote) | N độc lập → majority vote | Tăng độ chính xác đáp án đơn | N× mỗi câu | Giảm dần khi chạm trần task |
| Event-driven | Publish/subscribe qua event stream | Hệ to, đa runtime, cần decoupling | Vận hành cao | Khó debug, thứ tự sự kiện |

Ba pattern cuối nhóm "cải tiến" đáng chú ý vì chúng cải thiện *chất lượng câu trả lời* chứ không tổ chức *quy trình*. **Sample-and-vote** (lấy mẫu rồi bỏ phiếu) — nghiên cứu "More Agents Is All You Need" cho thấy với Llama2-13B trên GSM8K, accuracy tăng từ 0,35 lên 0,59 khi bỏ phiếu với N = 40, và khoảng **N ≈ 15** là model nhỏ bắt kịp model lớn chạy đơn<sup>[3]</sup>. **Debate** (tranh luận đa tác tử) — Du và cộng sự (arXiv preprint 2305.14325) cho thấy nhiều vòng phản biện cải thiện tính đúng đắn về fact và reasoning<sup>[4]</sup>. Cả hai đều là preprint/đã trình bày tại hội nghị, và đều có giới hạn chung: nếu các agent dùng chung một base model, chúng có thể **sai theo cùng một thiên kiến**.

### 6.1.3 Khi nào single-agent là đủ

Anthropic nêu rõ trong bài multi-agent research: nhiệm vụ cần **shared context** hoặc có **phụ thuộc chặt giữa các phần** — điển hình là hầu hết coding task — thì worker song song kém phù hợp<sup>[1]</sup>. Ví dụ bài toán từ research: refactor một module auth gồm 5 file dính chặt, 3 agent song song mỗi agent sửa 2 file — *không nên*. Tốt hơn: một agent sửa, một agent **review độc lập** (review hiệu quả vì reviewer không thấy quá trình viết, chỉ thấy kết quả).

> **Hiểu lầm phổ biến** "Subagent giúp tiết kiệm context." Quan điểm này đã cũ: các model hiện đại có context window lớn và compaction tự động. Ngày nay lý do chính đáng để tách subagent là **song song hoá**, **tách nhiễu** (worker đọc 20 trang tài liệu, chỉ trả về 3 dòng kết luận) và **review độc lập** — còn chi phí token thì luôn *tăng*<sup>[1]</sup>.

## 6.2 Agent communication và shared state

### 6.2.1 Ba cách trao đổi

Hai agent muốn "nói chuyện" với nhau có ba cách cơ bản, xếp theo mức độ khuyến nghị giảm dần cho hệ mới:

1. **Trả kết quả cô đọng qua orchestrator** (message passing): worker chạy trong context riêng, nén mọi thứ đã làm thành một tóm tắt trả về. Anthropic gọi các subagent là "intelligent filters" — bộ lọc thông minh, nén hàng trăm nghìn token đọc được thành vài trăm token findings<sup>[1]</sup>. Nhược điểm Anthropic gọi là **"game of telephone"**: mỗi lần chuyển tiếp qua lời tóm tắt, chi tiết mất dần.
2. **Artifact qua filesystem**: worker ghi kết quả ra **file** (`report.md`, diff.patch, result.json), orchestrator chỉ truyền **tham chiếu** ("đọc file /tmp/tasks/t3/result.json"). Đây là cách Anthropic khuyến nghị khi cần giữ chi tiết<sup>[1]</sup> — nó cũng chính là **artifact-driven execution**, nền tảng cho chương 7.
3. **Shared store** (blackboard): nhiều agent đọc/ghi cùng một không gian dữ liệu chung — file chung, database, hoặc event stream. OpenHands (trước là OpenDevin) hiện thực kiến trúc này: mọi action và observation của agent nằm trên một event stream theo thời gian<sup>[5]</sup>. Cách này linh hoạt cho hệ lớn nhưng sinh ra câu hỏi *ai được ghi cái gì, khi hai bên ghi đè nhau thì sao* — chính là chủ đề 6.2.3.

### 6.2.2 Handoff và subagent-return

Hai cơ chế trao đổi có tên riêng bạn sẽ gặp trong hệ thực tế:

- **Handoff** (chuyển giao, trong OpenAI Agents SDK): một trong ba primitive của SDK — agent A chuyển *toàn bộ quyền xử lý* cho agent B, kèm ngữ cảnh hội thoại. Sau handoff, A không còn tham gia<sup>[6]</sup>.
- **Subagent-return-summary** (trả tóm tắt, trong Claude Code): agent chính gọi **subagent** — một agent chạy trong context window riêng — và chỉ nhận về **tóm tắt kết quả**; mọi chi tiết trung gian ở lại trong context của subagent<sup>[7]</sup>.

Khác biệt cốt lõi: handoff là *chuyển quyền và chuyển context*; subagent-return là *tách context và nén kết quả*. Sơ đồ mermaid dưới đây vẽ luồng thứ hai, pattern được dùng nhiều nhất trong thực tế.

![Hai cách phối hợp khi chuyển quyền xử lý và khi subagent trả kết quả cho agent chính.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/43707cbe-0565-4fcd-bd30-2c550c1dc1a6.png align="center")

Lưu ý dòng "lưu plan vào memory": trong hệ multi-agent research của Anthropic, kế hoạch dài được ghi ra ngoài trước khi spawn subagent, vì context của lead có thể bị truncate khi vượt ngưỡng<sup>[1]</sup>.

### 6.2.3 Shared state và xung đột ghi

Khi agent dùng **shared state** (trạng thái chung — blackboard, file, DB), quy tắc sống còn là: **một người ghi, nhiều người đọc**, hoặc ghi vào **vùng riêng được phân bổ trước**.

![Các worker dùng chung trạng thái, cần phân quyền ghi và phát hiện cập nhật xung đột.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/dfd82b48-b782-4e2c-9a95-f30e3516917b.png align="center")

Sơ đồ trên là bản đồ tư duy; giờ đi vào cơ chế cụ thể. Ví dụ có số: hai worker A và B cùng ghi file `api.py` trong 10 phút. Worker A viết xong bản của nó lúc phút 10 (mất 30 phút công), worker B ghi đè lúc phút 12 — **toàn bộ công của A mất**. Ba phòng ngừa, xếp theo độ cứng:

1. **Phân vùng trong brief**: brief của A ghi rõ "chỉ được sửa `src/auth/`", brief của B "chỉ được sửa `src/billing/`". Rẻ nhất, áp dụng trước tiên.
2. **Git worktree**: tính năng của git cho phép nhiều working tree từ chung một repository (`git worktree add ../task-a main`); mỗi tree là thư mục riêng, không đè file của nhau, chia sẻ history<sup>[8]</sup>. Claude Code có flag `--worktree` cho run headless để tự tạo worktree<sup>[7]</sup>.
3. **Merge tuần tự do một bên duy nhất**: khi các nhánh phải gộp, chỉ orchestrator (hoặc một agent merge) thực hiện, và xử lý conflict tại đó — không bao giờ để hai worker tự ghi vào cùng nhánh.

## 6.3 Task decomposition, dependencies và scheduling

### 6.3.1 Phân rã mục tiêu thành DAG

**Task decomposition** (phân rã nhiệm vụ) là bước orchestrator chia nhiệm vụ lớn thành các subtask. Chất lượng của bước này quyết định chất lượng cả hệ: trong hệ research của Anthropic, việc brief chung chung khiến **3 subagent cùng đào một chủ đề** ("chip shortage") và trùng lặp công việc<sup>[1]</sup>.

**DAG** (Directed Acyclic Graph — đồ thị có hướng không chu trình) là cách biểu diễn phụ thuộc giữa các subtask: mỗi đỉnh là một task, mỗi mũi tên là "phải xong trước". "Không chu trình" nghĩa là không có vòng lặp A → B → A, nên bạn luôn tìm được thứ tự làm được.

Hình 6.2 dưới đây biểu diễn một DAG phân rã tính năng thành 6 subtask cùng vòng kiểm thử bao ngoài:

![Mục tiêu được chia thành các nhánh công việc độc lập trước bước tích hợp và xác minh.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/d6e4c047-0503-459d-b1be-8518ceab6422.png align="center")

**Đọc hình 6.2**: phần phân rã `Plan → T1..T6 → Integrator` là một **DAG** (không chu trình): task T1–T3 song song được ngay sau Plan vì bậc vào bằng 0; T4 và T6 phụ thuộc T1 nên phải chờ T1; T5 phụ thuộc T2 nên phải chờ T2. Chạy song song đúng nghĩa là: mọi node có bậc vào bằng 0 được chạy đồng thời; khi một node xong, giảm bậc vào của các node phụ thuộc và "giải phóng" node mới. Lưu ý nhánh lặp `I → D → F → I` nằm ở **vòng orchestrator bao ngoài** DAG (có giới hạn retry ≤ 2 lần) chứ không phá vỡ tính không chu trình của bản thân DAG phân rã.

**Tính thử bằng số**: 6 task, mỗi task 3 phút, integrator 2 phút. Tuần tự: 6 × 3 + 2 = 20 phút. Song song với **2 worker**: vì có 6 task và mỗi lượt chạy tối đa 2 task, số lượt tối thiểu về mặt toán học là `ceil(6 / 2) = 3` lượt — lượt 1 chạy T1, T2; lượt 2 chạy T3 và T4 (T4 đã sẵn sàng vì T1 xong); lượt 3 chạy T5, T6 (đều sẵn sàng vì T1, T2 đã xong) — tổng cộng 3 lượt × 3 phút + 2 phút integrator = **11 phút** (đạt đúng cận dưới 3 lượt cho 2 worker). Nhưng nếu 6 task thật ra *phụ thuộc chặt* (cùng sửa một module), DAG song song chỉ là ảo — đây là chỗ "song song luôn nhanh hơn" vỡ.

> **Hiểu lầm phổ biến** "Song song luôn nhanh hơn tuần tự." Không hề. **Race condition** (tình huống đua — kết quả phụ thuộc thứ tự thực thi), chi phí sync (đồng bộ), và dependency thật của task có thể làm tổng thời gian song song *tệ hơn* tuần tự. Chỉ song song hoá khi các task **độc lập thật** và chênh lệch thời gian bù đắp được chi phí phối hợp<sup>[1]</sup>.

### 6.3.2 Scheduling và delegation contract

**Scheduling** (lập lịch) quyết định task nào chạy kế tiếp, với bốn chính sách phổ biến:

| Chính sách | Cách chạy | Dùng khi |
| --- | --- | --- |
| Tuần tự | Một task một lúc, theo thứ tự plan | Task phụ thuộc chặt, cần debug dễ |
| Song song có giới hạn | Chạy đồng thời tối đa k task | Nhiều task độc lập, phải tôn trọng rate limit API và ngân sách token |
| Theo dependency | Node sẵn sàng (bậc vào = 0) mới chạy | Đã có DAG |
| Theo ưu tiên | Task giá trị cao/khó trước | Ngân sách có thể cạn giữa chừng |

**Delegation brief** (hợp đồng giao việc) — liên hệ trực tiếp với agent contract trong chương 5 — gồm **4 thành phần bắt buộc** theo kinh nghiệm của Anthropic<sup>[1]</sup>:

1. **Mục tiêu khách quan**: "tìm tất cả nơi gọi hàm `parse_token`", không phải "tìm hiểu về parsing".
2. **Định dạng output**: "trả JSON `[{file, line, snippet}]`", không phải "báo lại nhé".
3. **Hướng dẫn tool**: "dùng ripgrep, đừng mở từng file".
4. **Ranh giới nhiệm vụ**: "chỉ trong thư mục `src/`, đừng sửa gì".

Thiếu thành phần nào cũng sinh ra một loại thất bại đã đo được: thiếu ranh giới → worker sửa ngoài phạm vi và đụng chạm worker khác; thiếu mục tiêu rõ → trùng lặp công việc như 3 subagent đào cùng một chủ đề<sup>[1]</sup>.

## 6.4 State machine, graph orchestration và concurrency

### 6.4.1 State machine của run

**State machine** (máy trạng thái) mô tả mỗi task chỉ ở **đúng một trạng thái** tại mỗi thời điểm, và các **transition** (chuyển trạng thái) hợp lệ giữa chúng. Lợi ích là bạn trả lời được chính xác câu hỏi "còn gì chưa xong" — bằng cách đếm trạng thái, không bằng cách đoán.

![Trạng thái run chuyển từ chờ sang thực thi rồi hoàn tất, thất bại hoặc chờ phê duyệt.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/5d11cd32-1455-4004-8f67-61620b3137f9.png align="center")

Trạng thái `failed` ở đây không phải khi trời đánh — nó map thẳng vào các kết quả có thật của runtime: Claude Agent SDK trả `ResultMessage` với subtype `error_max_turns`, `error_max_budget_usd` hoặc `error_during_execution`, và những run này **có thể resume** với limit cao hơn<sup>[10]</sup>.

### 6.4.2 Graph-based orchestration: LangGraph

**Graph-based orchestration** khai báo luồng điều khiển như một **đồ thị trạng thái** thay vì để model tự do quyết định mỗi bước. Đại diện tiêu biểu là **LangGraph**: node là một agent hoặc một hàm, edge cố định hoặc **conditional** (điều kiện mới quyết định hướng rẽ), state được truyền qua graph và lưu trong **checkpoint store** — cho phép dừng giữa chừng, tiếp tục, hoặc chạy lại từ một điểm nào đó ("time-travel"), và pause tại node cụ thể cho human-in-the-loop<sup>[11]</sup>. Tài liệu LangGraph liệt kê ba kiến trúc chuẩn trên nền này: **supervisor**, **hierarchical team** (supervisor có supervisor con), và **network of agents** (bất kỳ agent nào cũng có thể chuyển giao cho agent khác — linh hoạt nhưng quyền quyết định phân tán)<sup>[9][11]</sup>.

Điểm khác biệt triết học so với supervisor-worker "thuần agent": LangGraph = framework **bạn tự chủ** loop và đồ thị; Claude Agent SDK = runtime **đóng gói sẵn** loop. Chọn cái nào tùy vào việc bạn cần kiểm soát chính xác từng nhánh (graph) hay cần tốc độ phát triển với hệ sinh thái có sẵn (SDK).

### 6.4.3 Concurrency: giới hạn, race, sync point

Chạy N worker đồng thời đụng ba vấn đề:

- **Giới hạn song song**: rate limit của API model, chi phí token (nhớ: multi-agent ≈ 15× token của chat<sup>[1]</sup>), và dependency thật của task. Giới hạn này phải là **deterministic control** của harness — semaphore/worker-pool trong code, không phải lời dặn "đừng chạy nhiều quá" trong prompt.
- **Race condition**: hai worker ghi chung tài nguyên. Cách ly ở 6.2.3 (phân vùng, worktree, merge tuần tự) chính là phòng race.
- **Sync point** (điểm đồng bộ): chỗ các nhánh song song phải gặp nhau trước khi đi tiếp — trong hình 6.2 là node Integrator. Quy tắc thực dụng: **càng ít sync point càng tốt**, vì mỗi sync point là chỗ worker nhanh phải chờ worker chậm, và chỗ lỗi của một nhánh chặn cả hệ.

### 6.4.4 Failure recovery: retry, fallback, dead-letter

**Failure recovery** (phục hồi sau lỗi) với ba tầng, tăng dần độ tốn kém:

1. **Retry với exponential backoff** (thử lại, khoảng chờ nhân đôi mỗi lần): dùng cho lỗi tạm thời — timeout, rate limit, network. Đây là mặc định của nền tảng durable execution như Temporal: activity lỗi được retry theo Retry Policy<sup>[12]</sup>.
2. **Fallback agent** (agent dự phòng): task thất bại trên runtime A → thử lại trên runtime B, hoặc giao cho một agent với prompt khác.
3. **Dead-letter** (thư chết): task thất bại hết số lần retry được ghi lại vào hàng đợi riêng để con người xem sau — **không để nó chặn các task khác**.

Và khi worker *chết hẳn giữa chừng* (process crash)? Câu trả lời là **durable execution**: nền tảng ghi **event history** append-only — chỉ thêm, không sửa; khi có worker mới, nó **replay** (phát lại) lịch sử sự kiện để dựng lại trạng thái, dùng kết quả đã ghi cho các bước đã xong, và chỉ chạy lại bước đang dở. Câu hỏi kiểm tra hiểu đúng: workflow 10 activity, activity #7 crash — bao nhiêu activity **đã hoàn thành** phải chạy lại? Đáp án: **0** — sáu bước đầu (#1–#6) dùng kết quả đã ghi, chỉ bước #7 đang dở được retry<sup>[12]</sup>. Điều kiện để replay được là code workflow phải **deterministic** — cấm dùng giờ hệ thống và số ngẫu nhiên trực tiếp trong workflow code<sup>[12]</sup>. Chủ đề này được đào sâu ở Chương 7; Chương 6 chỉ cần bạn nắm mô hình.

## 6.5 Evaluator-optimizer, debate, consensus, event-driven

### 6.5.1 Evaluator-optimizer loop

**Evaluator-optimizer** (đánh giá — tối ưu): một agent **sinh** sản phẩm, agent thứ hai **chấm** theo tiêu chí, lặp đến khi đạt. Đây là pattern "generator-critic" và nó ăn khớp với triết lý verify của Anthropic: bắt đầu bằng **rules cứng** (linter, type checker — deterministic, rẻ), rồi visual feedback, và **LLM-as-judge là lớp cuối** vì kém bền và tốn độ trễ<sup>[13]</sup>.

Cấu trúc vòng lặp trong harness của bạn nên là: worker sửa code → **chạy test thật** (rules cứng, không tốn LLM) → chỉ khi test pass rồi mới gọi evaluator LLM để chấm chất lượng. Đảo ngược thứ tự này — dùng LLM judge cho việc test làm được — là chỗ đốt tiền vô ích.

### 6.5.2 Debate và consensus

**Debate** (tranh luận): N agent đưa đáp án riêng, phản biện k vòng, một judge kết luận. Mạnh với câu hỏi có luận điểm tranh chấp; tốn ~N×k lượt model<sup>[4]</sup>.

**Consensus** (đồng thuận): đơn giản hơn — N agent độc lập trả lời, lấy đa số (**sample-and-vote**). Không phối hợp, không tranh luận, chỉ vote. Đường cong hiệu quả nghiên cứu được<sup>[3]</sup>: phần tăng lớn nhất nằm ở đầu (N từ 1 đến ~15–20), sau đó giảm dần vì model chạm trần độ khó của task. Tính thử với số từ research: Llama2-13B đơn đạt 0,35 trên GSM8K; với N ≈ 15 đạt mức Llama2-70B đơn (0,54), với chi phí 15 × ~235 token ≈ 3.500 token/câu — rẻ hơn nhiều so với đổi sang model lớn nếu chỉ cần nhích độ chính xác<sup>[3]</sup>.

> **Thử nghĩ xem** Hai hệ cùng dùng 5 agent để trả lời câu hỏi khách quan. Hệ A để 5 agent tranh luận 2 vòng rồi judge quyết. Hệ B để 5 agent độc lập trả lời rồi lấy đa số. Hệ nào rẻ hơn, và khi nào đáng trả thêm cho hệ A?
>
> Gợi ý" Hệ B rẻ hơn rõ (5 lượt đơn giản so với 5 × (2 vòng + judge) ≈ 15 lượt, chưa kể prompt tranh luận dài hơn). Hệ A chỉ đáng khi câu hỏi có **luận điểm cần bị vạch ra** — ví dụ đánh giá một chứng minh toán có lỗ hổng mà chỉ đại diện khác nhìn thấy. Với câu hỏi đơn giản có đáp án đúng/sai, vote là đủ; thêm tranh luận chỉ nhân thêm cơ hội cùng thiên kiến chung (nếu cùng base model)<sup>[4]</sup>.

### 6.5.3 Event-driven

**Event-driven orchestration**: các agent không gọi nhau trực tiếp mà **publish** (phát) sự kiện lên một stream chung và **subscribe** (đăng ký) các loại sự kiện mình quan tâm. Đây là mở rộng tự nhiên của event system / hooks đã học ở chương 2: hooks là callback chạy tại điểm cố định của vòng lặp *một* agent; event-driven là cùng tư tưởng áp cho *nhiều* agent và nhiều runtime.

Bài học lịch sử đáng nhớ: OpenHands từng xây trên EventStream pub/sub rồi **từ bỏ** nó ở v1 vì khó dùng, lỗi thread/async và không đảm bảo thứ tự message — chuyển sang conversation đồng bộ<sup>[5]</sup>. Bài học: event-driven giải bài toán decoupling cho hệ *lớn*, nhưng trả giá bằng việc **mất khả năng đọc thẳng thứ tự luồng** — khi bug xảy ra, bạn phải dựng lại kịch bản từ log sự kiện thay vì đọc một hàm tuần tự. Không dùng pattern này cho hệ nhỏ.

## 6.6 Multi-model routing và multi-runtime orchestration

### 6.6.1 Multi-model routing

**Multi-model routing** (định tuyến đa model): chọn model theo từng task — model mạnh cho việc khó, model rẻ cho việc thường. Đây là tầng trên của **model adapter** đã học ở chương 2. Ba chiến lược:

- **Theo loại nhiệm vụ**: subagent search dùng model nhanh/rẻ; agent viết code dùng model mạnh.
- **Theo chi phí (cascade)**: thử model rẻ trước; nếu confidence thấp hoặc test fail → leo lên model đắt.
- **Theo độ khó ước lượng**: Anthropic nhét quy tắc effort-scaling thẳng vào prompt — việc đơn giản 1 agent, so sánh 2–4 subagent, nghiên cứu phức tạp 10+<sup>[1]</sup>.

> **Hiểu lầm phổ biến** "Routing chỉ là chọn model rẻ nhất." Sai. Routing **sai** khi đánh giá độ khó task thấp: model rẻ fail, bạn phải chạy lại bằng model đắt — tổng chi phí còn cao hơn cứ dùng model đắt ngay từ đầu, cộng thêm thời gian. Routing chỉ có lời khi tỉ lệ task bị đánh giá sai đủ thấp và chênh giá đủ lớn.

### 6.6.2 Đa runtime: một harness, nhiều CLI agent

Đến đây bạn có thể tự hỏi: worker nhất định phải là "agent Claude Code" không? Không. **Runtime** (môi trường chạy agent — CLI/harness cụ thể) có thể hoán đổi, nếu bạn chuẩn hoá interface. Điều đó cho phép: chọn runtime theo loại việc, và fallback giữa các runtime khi một bên lỗi.

![Hình 6.3: Kiến trúc multi-runtime. Orchestrator không gọi trực tiếp các CLI mà gọi qua Runtime Adapter, đổi task chuẩn JSON thành lệnh riêng từng runtime; mỗi runtime chạy trong isolation riêng (worktree hoặc sandbox) và ghi kết quả về Artifact store dưới dạng JSON chuẩn.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/033dad49-6027-46b0-9f61-b94da5a226ed.png align="center")

Bốn nguyên tắc khi ghép runtime (tổng hợp từ research)<sup>[7][14]</sup>:

1. **Chuẩn hoá interface**: mỗi runtime có mô hình permission riêng — Claude Code dùng permission modes và allowlist tool (`--allowedTools`, `--permission-mode dontAsk`), còn Codex CLI dùng `--sandbox read-only|workspace-write|danger-full-access` với `--ask-for-approval on-request|never`<sup>[14]</sup>. Adapter biến task JSON chung thành lệnh đúng từng bên và parse kết quả về JSON chung.
2. **Isolation riêng mỗi runtime**: worktree hoặc container — không hai runtime cùng ghi một thư mục.
3. **Kết quả trao đổi qua artifact/JSON chuẩn**, không qua văn xuôi tự do.
4. **Một bên duy nhất thực hiện merge**; và quy tắc an toàn đặt ở **hook/deny-rule** (deterministic), không đặt ở prompt (non-deterministic)<sup>[7]</sup>.

Bảng dưới là nền để adapter quyết "runtime nào nhận việc nào":

| Runtime | Điểm mạnh | Loại task phù hợp | Giới hạn |
| --- | --- | --- | --- |
| Claude Code / Claude Agent SDK | Hệ sinh thái extension sâu nhất: subagent, skill, hook, MCP, compaction; budget flag bao cả subagent | Viết/sửa code đa bước, tác vụ cần skill + hook, orchestrator chính | Phụ thuộc endpoint Anthropic; phức tạp hơn để vận hành |
| Codex CLI | Sandbox OS-level (Landlock/Seatbelt) được đánh giá mạnh trong nhóm CLI; approval tiers rõ ràng | Task cần sandbox chặt, thay đổi file trong phạm vi có kiểm soát | Khóa mặc định vào endpoint OpenAI |
| CLI agent mã nguồn mở khác (OpenHands, mini-SWE-agent, …) | Thấp chi phí license, tuỳ biến sâu, một số có nền tảng hoàn chỉnh (OpenHands) | Task đặc thù, thử nghiệm, nghiên cứu | Chất lượng và độ an toàn phụ thuộc từng dự án; phải tự kiểm chứng trước khi tin |

Lưu ý tính trung thực: hàng cuối cố tình viết chung chung — khi bạn đưa một runtime cụ thể vào harness, tự đo benchmark của nó trên workload của bạn, đừng tin quảng cáo.

> **Ví dụ 6.1 — Orchestrator supervisor-worker song song hoàn chỉnh (Python, có test)**
>
> Bài toán: một supervisor nhận yêu cầu "sửa các test đang fail trong repo", phân rã, giao song song cho **2 worker** bằng `ThreadPoolExecutor(max_workers=2)`; nếu worker fail `max_attempts` lần thì chuyển sang fallback agent; mọi kết quả ghi artifact JSON. Code dưới đây dùng **fake LLM** (hàm chờ inject) để bạn chạy và test được không tốn tiền — trong thực tế, `worker_fn` là lời gọi `claude -p` hoặc API model.
>
> ```python
> from __future__ import annotations
> import json
> import tempfile
> from concurrent.futures import ThreadPoolExecutor
> from dataclasses import asdict, dataclass, field
> from enum import Enum
> from pathlib import Path
>
>
> class Status(str, Enum):
>     PENDING = "pending"
>     RUNNING = "running"
>     DONE = "done"
>     FAILED = "failed"
>     NEEDS_HUMAN = "needs_human"
>
>
> @dataclass
> class Task:
>     id: str
>     goal: str            # mục tiêu khách quan
>     output_format: str   # định dạng kết quả
>     boundary: str        # ranh giới: chỉ được đụng gì
>     tool_guidance: str = "dùng test runner, đọc log lỗi"
>     status: Status = Status.PENDING
>     attempts: int = 0
>     result: dict | None = None
>
>
> @dataclass
> class RunReport:
>     tasks: list[Task] = field(default_factory=list)
>     done: int = 0        # số task hoàn thành
>     failed: int = 0      # số task thất bại cuối cùng (không đếm từng lượt retry)
>     human: int = 0       # số task chuyển hàng đợi dead-letter cho người xử lý
>     retries: int = 0     # tổng số lượt lỗi phải thử lại
>
>
> def _run_one_task(
>     task: Task, worker_fn, fallback_fn, max_attempts: int, out: Path
> ) -> tuple[Task, int]:
>     """Chạy state machine cho 1 task trong worker thread riêng."""
>     retries = 0
>     while task.status not in (Status.DONE, Status.NEEDS_HUMAN):
>         used_fallback = task.attempts >= max_attempts
>         fn = fallback_fn if used_fallback else worker_fn
>         task.status = Status.RUNNING
>         task.attempts += 1
>         try:
>             task.result = fn(task)                      # handoff cho worker
>             if not task.result.get("fixed", False):
>                 raise ValueError(f"worker báo chưa sửa được: {task.result}")
>             task.status = Status.DONE
>         except Exception as exc:                        # failure recovery
>             total = max_attempts + 1                    # +1 cho fallback
>             if task.attempts >= total:                  # hết lượt
>                 task.status = Status.NEEDS_HUMAN        # dead-letter
>             else:
>                 task.status = Status.FAILED
>                 retries += 1
>             (out / f"{task.id}.error.json").write_text(
>                 json.dumps({"task": asdict(task), "error": str(exc)}, ensure_ascii=False),
>                 encoding="utf-8",
>             )
>     (out / f"{task.id}.json").write_text(
>         json.dumps(asdict(task), ensure_ascii=False), encoding="utf-8"
>     )
>     return task, retries
>
>
> def supervisor(
>     goal: str,
>     failing_tests: list[str],
>     worker_fn,
>     fallback_fn,
>     max_attempts: int = 2,
>     max_workers: int = 2,
>     artifact_dir: Path | None = None,
> ) -> RunReport:
>     """Phân rã goal thành 1 task mỗi test; chạy song song tối đa max_workers
>     worker; retry bằng worker_fn tối đa max_attempts lần, sau đó chuyển
>     handoff sang fallback_fn (thêm 1 lần)."""
>     tasks = [
>         Task(
>             id=f"t{i}",
>             goal=f"Sửa test {t} sao cho pass",
>             output_format='{"fixed": bool, "summary": str}',
>             boundary=f"chỉ file liên quan đến {t}",
>         )
>         for i, t in enumerate(failing_tests)
>     ]
>     out = artifact_dir or Path(tempfile.mkdtemp(prefix="harness-artifacts-"))
>     out.mkdir(parents=True, exist_ok=True)
>
>     report = RunReport(tasks=tasks)
>     with ThreadPoolExecutor(max_workers=max_workers) as pool:
>         futures = [
>             pool.submit(_run_one_task, task, worker_fn, fallback_fn, max_attempts, out)
>             for task in tasks
>         ]
>         for fut in futures:
>             task, retries = fut.result()
>             report.retries += retries
>             if task.status == Status.DONE:
>                 report.done += 1
>             else:
>                 report.failed += 1
>                 if task.status == Status.NEEDS_HUMAN:
>                     report.human += 1
>     return report
>
>
> # ---- Fake workers để test không cần LLM ----
> def ok_worker(task: Task) -> dict:
>     return {"fixed": True, "summary": f"đã sửa {task.goal}"}
>
>
> def flaky_worker(task: Task) -> dict:
>     if task.attempts == 1:                              # lần 1 fail
>         raise TimeoutError("model timeout")
>     return {"fixed": True, "summary": "lần 2 ok"}
>
>
> def hopeless_worker(task: Task) -> dict:
>     return {"fixed": False, "summary": "không tìm được nguyên nhân"}
>
>
> # ---- Test (pytest) — dùng tmp_path để không xả rác ra /tmp ----
> def test_all_success(tmp_path):
>     r = supervisor(
>         "fix", ["a_test.py", "b_test.py"], ok_worker, ok_worker, artifact_dir=tmp_path
>     )
>     assert r.done == 2 and r.failed == 0 and r.human == 0 and r.retries == 0
>
>
> def test_retry_then_success(tmp_path):
>     r = supervisor(
>         "fix", ["b_test.py"], flaky_worker, ok_worker, artifact_dir=tmp_path
>     )
>     assert r.done == 1 and r.failed == 0 and r.retries == 1 and r.human == 0
>
>
> def test_fallback_then_human(tmp_path):
>     r = supervisor(
>         "fix", ["c_test.py"], hopeless_worker, hopeless_worker,
>         max_attempts=1, artifact_dir=tmp_path,
>     )
>     assert r.done == 0 and r.failed == 1 and r.human == 1  # worker (lần 1) + fallback (lần 2) đều fail
> ```
>
> **Đọc code**: `Task` chính là delegation brief 4 thành phần; `ThreadPoolExecutor(max_workers=2)` giới hạn song song đúng 2 worker (deterministic concurrency control); `_run_one_task` lặp đúng state machine `PENDING → RUNNING → DONE/FAILED/NEEDS_HUMAN` cho từng task; `report.failed` đếm số **task thất bại cuối cùng**, còn `report.retries` đếm số lượt thử lại. Tầng recovery theo ba lớp của 6.4.4 — retry (`worker_fn`, tối đa `max_attempts` lần), fallback (`fallback_fn`, 1 lần), dead-letter (`NEEDS_HUMAN` + file `.error.json`). Chạy `pytest` với 3 test trên sẽ pass sạch sẽ và không để lại rác trên đĩa nhờ `tmp_path`. Đáng chú ý: test thứ ba đặt `max_attempts=1` để fallback chạy ngay lần 2 — tổng số lần chạy worker tối đa luôn là `max_attempts + 1`, đây là bất biến cần assert trong test thật của bạn.
>
> **Đo hiệu quả** (số minh hoạ từ research, không phải đo của code này): nếu 10 test fail độc lập, mỗi cái cần 2 phút tuần tự thì single-agent mất 20 phút; supervisor + 2 worker song song ≈ 10–11 phút, đổi lại token tăng khoảng 2–4× do mỗi worker có context riêng<sup>[1]</sup>.

### 6.6.3 Adapter đa runtime trong code

Mở rộng khung trên xuống tầng runtime thật: adapter là lớp biến task JSON thành lệnh CLI và parse ngược. Đoạn minh hoạ (không chạy được nếu máy bạn chưa cài CLI tương ứng — cấu trúc mới là phần bài học):

```python
import json
import subprocess

def run_claude(task: dict, worktree: str, max_turns: int = 20) -> dict:
    # Orchestrator đã tạo git worktree trước rồi → chỉ cần đặt cwd=worktree
    # (KHÔNG truyền thêm --worktree kẻo tạo worktree lồng bên trong worktree).
    # Nếu muốn Claude Code tự tạo worktree, hãy chạy từ repo chính và truyền --worktree.
    cmd = ["claude", "-p", task["goal"],
           "--output-format", "json", "--max-turns", str(max_turns)]
    out = subprocess.run(cmd, cwd=worktree, capture_output=True, text=True,
                         timeout=900, check=True)
    return json.loads(out.stdout)

def run_codex(task: dict, worktree: str) -> dict:
    cmd = ["codex", "exec", task["goal"],
           "--sandbox", "workspace-write", "--ask-for-approval", "never"]
    out = subprocess.run(cmd, cwd=worktree, capture_output=True, text=True,
                         timeout=900)
    return {"raw": out.stdout, "exit": out.returncode}
```

Hai hàm trả **hình dạng JSON khác nhau** — đó là lý do tầng adapter phải chuẩn hoá trước khi orchestrator đọc. Với Codex, flag sandbox và approval policy (`--sandbox`, `--ask-for-approval`) là những gì tài liệu chính thức công bố; kiểm tra `codex --help` của phiên bản bạn cài trước khi dùng<sup>[14]</sup>.

> **Ví dụ 6.2 — Cùng một task code-review chạy trên hai runtime**
>
> Bài toán: đánh giá một diff 200 dòng. Chạy **cùng brief** trên Claude Code (`claude -p "<brief>" --output-format json`) và trên Codex CLI, mỗi bên trong **worktree riêng**, thu kết quả JSON, rồi cho **evaluator** tổng hợp: lấy các phát hiện cả hai bên đều có (độ tin cậy cao), và các phát hiện chỉ một bên có (cần kiểm tra tay).
>
> Cách đánh giá: định lượng ba trục — **chất lượng** (số bug thật tìm được / số phát hiện sai), **chi phí** (token hoặc giá), **thời gian**. Quy tắc tổng hợp của evaluator: phát hiện trùng khớp giữa hai runtime được đánh "xác nhận chéo"; không trùng không có nghĩa là sai — chỉ là chưa được xác nhận. Đây là một mở rộng thực dụng của ý tưởng phản biện/đồng thuận đa tác tử (như nghiên cứu multi-agent debate của Du và cộng sự<sup>[4]</sup>): vì hai runtime dùng hai base model khác nhau nên nguy cơ cùng một thiên kiến thấp hơn so với debate trong cùng một model. Kết quả điển hình bạn nên kỳ vọng (minh hoạ, hãy tự đo trên workload của mình): hai runtime bắt phần lớn bug trùng nhau, mỗi bên có một vài phát hiện riêng, và chi phí chênh nhau theo giá model — ví dụ này đáng làm một lần để có số thực tế cho deployment của bạn.

## 6.7 Capstone 3: Multi-Agent Software Engineering Harness

### 6.7.1 Kiến trúc

Tổng hợp mọi mảnh của chương thành một hệ thống hoàn chỉnh, chạy được ngay trên máy bạn:

![Orchestrator chia task, worker tạo artifact, integrator ghép file và verifier kiểm tra.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/c284dc7b-bea5-48b4-a08d-611fc599b310.png align="center")

Phân vai: **Planner** là orchestrator phân rã; **Worker code/test/review** là supervisor-worker với worker code và test chạy **song song trong thư mục/worktree riêng** (phân vùng theo brief); **Worker review** chỉ đọc diff — review độc lập không thấy quá trình viết; **Integrator** là bên duy nhất gộp nhánh, xử lý conflict; **Evaluator** bọc quanh theo pattern evaluator-optimizer: test/lint chạy trước (deterministic), LLM judge sau.

### 6.7.2 Cấu trúc thư mục dự án `capstone3/`

```plaintext
capstone3/
├── briefs/
│   └── feature_brief.json    # Delegation brief 4 thành phần cho từng worker
├── orchestrator.py           # Bộ điều phối song song + integrator + verifier + report
├── test_orchestrator.py      # Bộ test pytest tự động (chạy không cần LLM)
└── out/                      # Tự tạo khi chạy: workdirs/, merged/, report.json
```

### 6.7.3 Mẫu Delegation Brief (`capstone3/briefs/feature_brief.json`)

Mỗi worker nhận một brief đủ **4 thành phần bắt buộc** — phân vùng file rõ ràng để không bao giờ đè nhau:

```json
{
  "feature": "discount-calculator",
  "tasks": [
    {
      "id": "code",
      "role": "worker-code",
      "goal": "Cài đặt hàm apply_discount(price, pct) trong src/discount.py",
      "output_format": "{\"files\": [\"src/discount.py\"], \"summary\": \"...\"}",
      "tool_guidance": "chỉ viết code thuần Python, không thêm dependency ngoài",
      "boundary": "chỉ được tạo/sửa file trong src/"
    },
    {
      "id": "test",
      "role": "worker-test",
      "goal": "Viết unit test cho apply_discount trong tests/test_discount.py",
      "output_format": "{\"files\": [\"tests/test_discount.py\"], \"summary\": \"...\"}",
      "tool_guidance": "dùng pytest, phủ cả trường hợp pct=0 và pct không hợp lệ",
      "boundary": "chỉ được tạo/sửa file trong tests/"
    }
  ]
}
```

### 6.7.4 Cài đặt Orchestrator chạy được (`capstone3/orchestrator.py`)

Đoạn code dưới đây hiện thực trọn vẹn luồng: **chạy 2 worker song song** (`ThreadPoolExecutor(max_workers=2)`) trên **thư mục cô lập riêng** (`workdirs/<task_id>/`) → **Integrator gộp tuần tự** vào `merged/` (và phát hiện conflict nếu hai worker đụng cùng file) → **Verifier chạy kiểm tra tất định** (`pytest` hoặc hàm kiểm tra) → **xuất** `report.json` đo tỉ lệ hoàn thành và thời gian wall-clock:

```python
# capstone3/orchestrator.py
from __future__ import annotations
import json
import shutil
import time
from concurrent.futures import ThreadPoolExecutor
from dataclasses import asdict, dataclass, field
from pathlib import Path
from typing import Callable


@dataclass
class Brief:
    id: str
    role: str
    goal: str
    output_format: str
    tool_guidance: str
    boundary: str


@dataclass
class WorkerResult:
    task_id: str
    status: str                  # "done" | "failed"
    workdir: str
    files: list[str] = field(default_factory=list)
    summary: str = ""
    error: str | None = None


def run_worker_isolated(
    brief: Brief, workdir: Path, worker_fn: Callable[[Brief, Path], list[str]]
) -> WorkerResult:
    """Chạy 1 worker trong thư mục cô lập riêng — không bao giờ ghi chung thư mục."""
    workdir.mkdir(parents=True, exist_ok=True)
    try:
        files = worker_fn(brief, workdir)
        return WorkerResult(
            task_id=brief.id,
            status="done",
            workdir=str(workdir),
            files=files,
            summary=f"Hoàn thành {brief.id} ({len(files)} file)",
        )
    except Exception as exc:
        return WorkerResult(
            task_id=brief.id,
            status="failed",
            workdir=str(workdir),
            error=str(exc),
        )


def integrate_sequentially(
    results: list[WorkerResult], merged_dir: Path
) -> tuple[list[str], list[str]]:
    """Integrator duy nhất gộp file từ các workdir vào merged_dir.
    Trả về (merged_files, conflicts)."""
    merged_dir.mkdir(parents=True, exist_ok=False)
    seen: dict[str, str] = {}
    conflicts: list[str] = []
    pending = []
    for res in results:
        if res.status != "done":
            continue
        root = Path(res.workdir).resolve(strict=True)
        for rel in res.files:
            p = Path(rel)
            if p.is_absolute() or ".." in p.parts or not p.name:
                conflicts.append(f"Đường dẫn không hợp lệ của {res.task_id}")
                continue
            src = root / p
            if (not src.is_file() or src.is_symlink() or
                    not src.resolve().is_relative_to(root)):
                conflicts.append(f"Nguồn ngoài phạm vi hoặc thiếu file: {p}")
                continue
            key = str(p)
            if any(p == q or q in p.parents or p in q.parents for q in map(Path, seen)):
                conflicts.append(f"Xung đột: {key}")
                continue
            seen[key] = res.task_id
            pending.append((src, merged_dir / p))
    if conflicts:
        return [], conflicts
    for src, dst in pending:
        dst.parent.mkdir(parents=True, exist_ok=True)
        with src.open("rb") as source, dst.open("xb") as target:
            shutil.copyfileobj(source, target)
    return sorted(seen.keys()), conflicts


def run_capstone_harness(
    briefs: list[Brief],
    out_dir: Path,
    worker_fn: Callable[[Brief, Path], list[str]],
    verifier_fn: Callable[[Path], tuple[bool, str]],
    max_workers: int = 2,
) -> dict:
    """Chạy trọn vòng: song song -> integrate tuần tự -> verify tất định -> report JSON."""
    t0 = time.monotonic()
    workdirs_root = out_dir / "workdirs"
    merged_dir = out_dir / "merged"
    if not briefs or len({b.id for b in briefs}) != len(briefs):
        raise ValueError("Cần ít nhất một task và ID duy nhất")
    if any(not b.id or Path(b.id).name != b.id or b.id == ".." for b in briefs):
        raise ValueError("ID phải là tên thư mục đơn")
    workdirs_root.mkdir(parents=True, exist_ok=False)
    # 1) Song song hoá có giới hạn (k = max_workers)
    with ThreadPoolExecutor(max_workers=max_workers) as pool:
        futures = [
            pool.submit(run_worker_isolated, b, workdirs_root / b.id, worker_fn)
            for b in briefs
        ]
        results = [f.result() for f in futures]

    # 2) Integrator duy nhất gộp tuần tự + phát hiện conflict
    merged_files, conflicts = integrate_sequentially(results, merged_dir)

    # 3) Verifier tất định (chạy test/lint thật trên merged_dir)
    if conflicts:
        verified, verify_msg = False, f"Phát hiện xung đột ghi: {conflicts}"
    elif any(r.status != "done" for r in results):
        verified, verify_msg = False, "Thiếu kết quả bắt buộc"
    else:
        verified, verify_msg = verifier_fn(merged_dir)

    done_count = sum(1 for r in results if r.status == "done")
    report = {
        "total_tasks": len(briefs),
        "done": done_count,
        "needs_human": len(briefs) - done_count + (1 if conflicts else 0),
        "merged_files": merged_files,
        "conflicts": conflicts,
        "verified": verified,
        "verify_detail": verify_msg,
        "wall_seconds": round(time.monotonic() - t0, 4),
        "workers": [asdict(r) for r in results],
    }
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "report.json").write_text(
        json.dumps(report, indent=2, ensure_ascii=False), encoding="utf-8"
    )
    return report
```

Kiểm thử nhanh bằng `pytest` (không cần gọi LLM thật — dùng fake worker ghi file mẫu và verifier kiểm tra code thật):

```python
# capstone3/test_orchestrator.py
from pathlib import Path
from capstone3.orchestrator import Brief, run_capstone_harness


def fake_worker(brief: Brief, workdir: Path) -> list[str]:
    if brief.id == "code":
        p = workdir / "src" / "discount.py"
        p.parent.mkdir(parents=True, exist_ok=True)
        p.write_text("def apply_discount(price, pct):\n    return price * (1 - pct / 100)\n",
                     encoding="utf-8")
        return ["src/discount.py"]
    p = workdir / "tests" / "test_discount.py"
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text("assert True\n", encoding="utf-8")
    return ["tests/test_discount.py"]


def deterministic_verifier(merged_dir: Path) -> tuple[bool, str]:
    ok = (merged_dir / "src" / "discount.py").is_file() and (
        merged_dir / "tests" / "test_discount.py"
    ).is_file()
    return ok, "Đủ file nguồn và file test" if ok else "Thiếu file sau khi gộp"


def test_capstone_end_to_end(tmp_path):
    briefs = [
        Brief("code", "worker-code", "Viết apply_discount", "json", "python thuần", "src/"),
        Brief("test", "worker-test", "Viết test", "json", "pytest", "tests/"),
    ]
    report = run_capstone_harness(briefs, tmp_path, fake_worker, deterministic_verifier)
    assert report["done"] == 2
    assert report["conflicts"] == []
    assert report["verified"] is True
    assert (tmp_path / "report.json").is_file()
```

### 6.7.5 Conflict resolution khi hai worker sửa cùng file

Kịch bản: worker code và worker test cùng phải thêm hàm vào `utils.py`. Ba lớp phòng thủ theo thứ tự chi phí tăng dần:

1. **Thiết kế brief tách trước**: planner phân vùng — code worker sửa `src/`, test worker chỉ tạo `tests/`. Đây là giải pháp miễn phí và nên luôn có.
2. **Worktree + merge tuần tự**: nếu không tách được, mỗi worker một worktree; integrator gộp lần lượt, resolve conflict bằng cách chạy test sau mỗi lần gộp (test là trọng tài khách quan).
3. **Phát hiện và chạy lại**: nếu brief mơ hồ đã để hai worker đụng nhau, integrator phát hiện trùng file (như danh sách `conflicts` trong `integrate_sequentially`), không ghi đè mù mà đẩy về orchestrator xử lý hoặc giao một task "merge" mới cho một worker duy nhất.

### 6.7.6 Đo gì để biết hệ tốt hơn single-agent

Bốn chỉ số, đo trên cùng workload: Các worker của [ThreadPoolExecutor](https://docs.python.org/3/library/concurrent.futures.html#threadpoolexecutor) dùng chung quyền tiến trình. Ví dụ giả định worker tin cậy, mỗi run dùng thư mục mới. Với mã bên ngoài, cô lập worker và chỉ đưa bản sao artifact đã kiểm tra vào bước tích hợp. Thử một worker lỗi dù các test còn lại đều xanh.

- **Tỉ lệ hoàn tất** — đo số task thành công trên tổng số task. Dải 41–86,7% thất bại của MAST thuộc bảy hệ được nghiên cứu<sup>[2]</sup>.
- **Chi phí token** — so trên cùng task, model và điều kiện dừng. Trong báo cáo của Anthropic, agent dùng khoảng 4× và hệ đa tác tử khoảng 15× token so với chat<sup>[1]</sup>. Hãy tính thêm chi phí mỗi task thành công.
- **Thời gian wall-clock** (`wall_seconds` trong `report.json`) — lợi ích chính của song song; so với single-agent tuần tự.
- **Tỉ lệ phải can thiệp tay** (`needs_human`) — càng thấp hệ càng tự chủ, nhưng không được gần 0 bằng cách giấu lỗi vào `cancelled`.

Ngưỡng quyết định giữ hệ multi-agent hay quay lại single-agent: chỉ đáng giữ khi (tỉ lệ hoàn thành tăng đủ) **và** (thời gian giảm đủ) **và** (chi phí tăng nằm trong ngân sách). Ba điều kiện cùng đúng — nếu chỉ một, hãy đơn giản hoá.

### 6.7.7 Tiêu chí nghiệm thu Capstone 3

- [ ] Có cấu trúc thư mục rõ ràng (`briefs/`, `orchestrator.py`, `test_orchestrator.py`) và delegation brief đủ 4 thành phần cho từng worker.
- [ ] Chạy được tối thiểu 2 worker song song (`ThreadPoolExecutor(max_workers=2)`), mỗi worker ghi trong thư mục/worktree cô lập riêng.
- [ ] Integrator gộp tuần tự một bên duy nhất và phát hiện được conflict khi hai worker sửa trùng file.
- [ ] Verifier tất định chạy kiểm tra trên kết quả đã gộp trước khi kết luận `verified: true`.
- [ ] Xuất được `report.json` đủ 4 chỉ số (`done`, `needs_human`, `conflicts`, `wall_seconds`).
- [ ] Bộ test `pytest` pass hoàn toàn bằng fake worker mà không tốn token LLM và không để lại file rác ngoài `tmp_path`.

> **Ghi nhớ một dòng cho capstone** Brief 4 thành phần + worktree cho người ghi + merge tuần tự một bên + test làm trọng tài + dead-letter cho thất bại — năm mảnh này đứng vững gần như mọi hệ multi-agent software engineering thực tế.

## Tóm tắt chương

- Multi-agent là công cụ chọn lọc: +90,2 % chất lượng nhưng ~15× token so với chat trong hệ research của Anthropic; thất bại 41–86,7 % ở các hệ MAS khảo sát bởi MAST — đa hoá là quyết định kiến trúc, không phải mặc định.
- 10 pattern xếp theo 2 trục phức tạp ↔ kiểm soát; bắt đầu từ sequential/parallel/router, chỉ lên graph/event-driven khi bài toán thật đòi hỏi.
- Trao đổi: trả tóm tắt qua orchestrator (subagent-return) hoặc artifact qua file; shared state cần quy tắc một-writer; handoff chuyển quyền, subagent tách context.
- Brief giao việc 4 thành phần (mục tiêu, format, tool, ranh giới) là thứ ngăn trùng lặp và xung đột.
- Phân rã thành DAG; song song hoá node bậc vào = 0 với giới hạn k; state machine chuẩn hoá vòng đời task; failure recovery = retry → fallback → dead-letter.
- Multi-model routing là đánh giá độ khó task, không phải chọn model rẻ; đa runtime cần adapter chuẩn hoá + isolation + artifact JSON + một bên merge duy nhất.
- Capstone 3: planner → worker song song (worktree) → integrator → evaluator, đo tỉ lệ hoàn thành, chi phí, thời gian, tỉ lệ can thiệp tay.

| Khái niệm | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| Orchestration | Điều phối ai làm gì, thứ tự nào | Supervisor giao 4 subagent song song |
| Supervisor-worker | 1 điều phối → N worker → tổng hợp | LeadResearcher của Anthropic |
| Handoff | Chuyển quyền + context cho agent khác | OpenAI Agents SDK handoffs |
| Subagent-return | Tách context, trả tóm tắt | Claude Code subagent |
| Delegation brief | Hợp đồng 4 thành phần khi giao việc | "Sửa test X, trả JSON, chỉ file Y" |
| DAG task | Đồ thị phụ thuộc, không chu trình | Plan → T1..T6 → Integrator |
| State machine | Task ở đúng 1 trạng thái tại 1 thời điểm | pending → running → done/failed |
| Dead-letter | Nơi chứa task thất bại để xem sau | Task fail 3 lần → hàng đợi human |
| Worktree | Nhiều working tree từ chung 1 repo | 2 worker song song trên cùng codebase |
| Runtime adapter | Chuẩn hoá lệnh/kết quả giữa các runtime | task JSON → `claude -p` hoặc `codex exec` |

## Tự kiểm tra

1. Nhiệm vụ của bạn là refactor một module gồm 5 file dính chặt với nhau. Có nên tách cho 3 agent song song mỗi agent sửa 2 file không? Vì sao?

   Không. Đây là ví dụ của research Anthropic: coding task có phụ thuộc chung context nên worker song song kém phù hợp — mỗi agent thiếu nhìn tổng thể và sinh xung đột ghi<sup>[1]</sup>. Phương án tốt: một agent sửa (trong worktree), một agent review độc lập trên kết quả cuối. Review hiệu quả vì reviewer không bị "nhiễm" quá trình viết.
2. Supervisor khác router-specialist ở điểm nào?

   Router chỉ **phân loại** yêu cầu và chuyển tiếp tới chuyên gia phù hợp rồi rút lui; supervisor còn **phân rã** nhiệm vụ lớn thành subtask, giao việc, **thu kết quả**, tổng hợp và có thể giao thêm vòng mới. Router là một nhánh; supervisor là một vòng lặp điều phối.
3. Trong `supervisor` ở Ví dụ 6.1 với `max_attempts=2`: worker fail 2 lần bằng `worker_fn`, lần thứ 3 dùng `fallback_fn` cũng fail. Task cuối ở trạng thái nào, tổng cộng đã chạy worker bao nhiêu lần?

   `NEEDS_HUMAN`, tổng cộng **3 lần chạy** (2 lần `worker_fn` + 1 lần `fallback_fn` — bất biến "tối đa `max_attempts + 1` lần"). Lần 3 fail với `attempts = 3 ≥ 2 + 1 = 3`, rẽ vào nhánh dead-letter: `NEEDS_HUMAN` + file `.error.json` chứa cả task và lỗi. Chi tiết dễ sai: nếu bạn chỉ so `attempts >= max_attempts` (thiếu +1 cho fallback), task sẽ bị kết luận `NEEDS_HUMAN` ngay sau lần 2 và **fallback chưa bao giờ được gọi** — đây là bug retry phổ biến nhất khi tự viết orchestrator, và là lý do test thứ ba của ví dụ dùng `max_attempts=1` để chạy được kịch bản fallback trong 2 lần.
4. Workflow durable execution có 10 activity, activity #7 crash. Bao nhiêu activity **đã hoàn thành** phải chạy lại khi có worker mới? Điều kiện nào để điều đó xảy ra?

   **0** activity đã hoàn thành phải chạy lại. Replay dựng lại trạng thái từ event history; các activity #1–#6 dùng kết quả đã ghi, worker mới chỉ retry bước #7 đang dở theo Retry Policy (exponential backoff)<sup>[12]</sup>. Điều kiện: code workflow phải **deterministic** — không dùng giờ hệ thống hay số ngẫu nhiên trực tiếp, vì replay phải dựng lại đúng cùng trạng thái.
5. Bạn định route 80 % task sang model rẻ. Theo hiểu lầm "routing chỉ là chọn model rẻ nhất", điều gì sẽ xảy ra nếu ước lượng độ khó của bạn sai nhiều?

   Task khó bị đánh giá là dễ → model rẻ fail → bạn phải chạy lại trên model đắt. Tổng chi phí = chi phí lần fail + chi phí lần đắt, **cao hơn** việc cứ dùng model đắt ngay từ đầu, cộng thêm thời gian và độ trễ. Routing chỉ có lời khi tỉ lệ đánh giá sai đủ thấp và chênh giá đủ lớn — cần đo, không đoán.
6. Hai worker song song trên cùng repo. Nêu ba biện pháp chống xung đột ghi, xếp theo chi phí tăng dần.

   (1) Phân vùng file trong delegation brief — mỗi worker chỉ được ghi vùng được giao;\
   (2) git worktree — mỗi worker một working tree riêng từ chung một repo, gộp sau;\
   (3) merge tuần tự do một bên duy nhất (integrator) thực hiện, chạy test sau mỗi lần gộp làm trọng tài. Biện pháp 1 nên luôn áp dụng vì miễn phí; 2 và 3 khi nhiệm vụ buộc phải chạm cùng vùng.
7. Vì sao review độc lập (agent review không thấy quá trình viết) thường hiệu quả hơn tự review trong cùng một agent?

   Ba lý do: reviewer có **context sạch** — không bị "mê hoặc" bởi logic đã quen thuộc khi viết; reviewer không tốn context của người viết (cách ly context như subagent); và khả năng nhìn một sản phẩm thành phẩm khác với khả năng sinh ra nó. Đây cũng là lý do nghiên cứu khuyến nghị review agent độc lập, và là một trong ba mục đích chính của subagent hiện đại (song song, tách nhiễu, review độc lập)<sup>[1][7]</sup>.

---

## Nguồn tham khảo

- \[1\] Anthropic — "How we built our multi-agent research system" (2025) — <https://www.anthropic.com/research/multi-agent-research-system>
- \[2\] Mert Cemri và cộng sự — "Why Do Multi-Agent LLM Systems Fail?" (MAST taxonomy, NeurIPS 2025 Datasets & Benchmarks; arXiv preprint arXiv:2503.13657) — <https://arxiv.org/abs/2503.13657>
- \[3\] Junyou Li và cộng sự — "More Agents Is All You Need" (arXiv preprint arXiv:2402.05120) — <https://arxiv.org/abs/2402.05120>
- \[4\] Yilun Du và cộng sự — "Improving Factuality and Reasoning in Language Models through Multiagent Debate" (arXiv preprint arXiv:2305.14325) — <https://arxiv.org/abs/2305.14325>
- \[5\] Robert Brennan (OpenHands) — "The Path to OpenHands v1" (2025) — <https://www.openhands.dev/blog/the-path-to-openhands-v1> ; Wang và cộng sự — OpenDevin paper (arXiv:2407.16741) — <https://arxiv.org/abs/2407.16741>
- \[6\] OpenAI — OpenAI Agents SDK (Python docs, handoffs) — <https://openai.github.io/openai-agents-python/>
- \[7\] Anthropic / Claude Code Docs — "Best practices for Claude Code" và "How Claude Code works" — <https://code.claude.com/docs/en/best-practices> ; <https://code.claude.com/docs/en/how-claude-code-works.md>
- \[8\] Git — "git-worktree Documentation" — <https://git-scm.com/docs/git-worktree>
- \[9\] LangChain — LangGraph multi-agent docs — <https://docs.langchain.com/oss/python/langchain/multi-agent>
- \[10\] Anthropic / Claude Code Docs — "Work with sessions" (Claude Agent SDK: resume, fork, error_max_turns, error_max_budget_usd) — <https://code.claude.com/docs/en/agent-sdk/sessions>
- \[11\] LangChain — LangGraph overview (checkpointing, interrupt, supervisor/hierarchical/network) — <https://docs.langchain.com/oss/python/langgraph/overview>
- \[12\] Temporal Technologies — "What is Durable Execution?" — <https://docs.temporal.io/durable-execution>
- \[13\] Anthropic — "Building agents with the Claude Agent SDK" (2025-09-29) — <https://claude.com/blog/building-agents-with-the-claude-agent-sdk>
- \[14\] OpenAI — "Codex CLI reference" (sandbox mode, approval policy) — <https://developers.openai.com/codex/cli/reference/> ; Anthropic — Claude Code headless/permission flags — <https://code.claude.com/docs/en/best-practices>