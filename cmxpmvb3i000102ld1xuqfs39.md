---
title: "Chương 3: Kỹ thuật Ngữ cảnh và Bộ nhớ (Context & Memory Engineering)"
seoTitle: "Chương 3: Kỹ thuật Ngữ cảnh và Bộ nhớ (Context & Memory Engineering)"
seoDescription: "Context = bàn làm việc, không phải kho hàng.…"
datePublished: 2026-12-16T04:31:33.800Z
cuid: cmxpmvb3i000102ld1xuqfs39
slug: chuong-3-ky-thuat-ngu-canh-va-bo-nho-context-memory-engineering
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5074de3a-63d4-4644-b893-1135f0da0fed.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5074de3a-63d4-4644-b893-1135f0da0fed.png
tags: memory, llm, ai-agents, rag, context-engineering

---

> **Trong chương này** Chương trước bạn đã cài một harness với context assembly "thô": mỗi turn nối thêm dữ liệu rồi gọi model. Chương này trả lời câu hỏi kế tiếp: **cho vào context cái gì, bỏ ra cái gì, và khi nào?** Ngữ cảnh là nguyên liệu đắt và hữu hạn — bạn sẽ học phân bổ ngân sách token, nén và tóm tắt lịch sử (compaction), tiết lộ thông tin dần dần, cô lập ngữ cảnh qua sub-agent, truy xuất dữ liệu đúng chỗ cần (RAG), thiết kế bốn loại bộ nhớ, và chống bốn hỏng hóc làm hỏng context dài. Đây là nền tảng trực tiếp cho Chương 4, nơi Claude Code hiện thực tất cả các cơ chế này.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Phân bổ **ngân sách token (token budget)** cho một context đầy đủ: system prompt, tools, dữ liệu, lịch sử, output — với số cụ thể.
- Áp dụng bốn nhóm chiến lược của Anthropic: **compaction**, **structured note-taking**, **sub-agent isolation**, **tool result clearing**.
- Phân biệt và thiết kế bốn loại bộ nhớ: **working, episodic, semantic, procedural**.
- Xây một pipeline **RAG** nhỏ và biết khi nào nâng lên **Agentic RAG**.
- Nhận diện và phòng chống bốn hỏng hóc context: **poisoning, distraction, confusion, clash**, cùng **context drift** trong task dài.

Xuyên suốt chương này, hãy nhớ một phép so sánh.

**Context = bàn làm việc, không phải kho hàng.** <sup>[1]</sup>

Bàn của bạn chỉ rộng một mét vuông. Nếu chất lên đó toàn bộ file logs, dump của tool, 100 trang tài liệu — thì chính văn bản cần ký cũng bị che mất. Model cũng vậy: mọi token trong context đều "chiếm sự chú ý" (**magnetic attention cost** — chi phí hút chú ý của token), kể cả token vô dụng, và ảnh hưởng đến output.

Vậy nên chiến lược tổng quát của cả chương chỉ có một câu:

> Giữ trên bàn thứ đang dùng. Cất phần còn lại vào ngăn kéo (file trên đĩa, memory store). Nhớ đường lấy lại.

Mọi kỹ thuật phía dưới — compaction, note-taking, RAG, sub-agent — đều là một biến thể của câu này.

## 3.1 Context assembly và ngân sách token

### 3.1.1 Context assembly gồm những gì?

**Context assembly (lắp ráp ngữ cảnh)** là bước harness xây dựng chuỗi token gửi cho model ở *mỗi* lượt gọi. Ở Chương 2 bạn đã thấy nó hoạt động; giờ xem nó gồm gì. Một context đầy đủ của harness thực tế gồm:

1. **System prompt** — định danh, quy tắc nền, phong cách.
2. **Tool definitions** — tên, schema, mô tả của mỗi công cụ model được gọi.
3. **File quy tắc / memory** (procedural memory, xem §3.5) — ví dụ `CLAUDE.md`.
4. **Lịch sử hội thoại** — các turn cũ, kể cả kết quả tool.
5. **Dữ liệu truy xuất** — chunk RAG, nội dung file vừa đọc.
6. **Turn hiện tại** — tin nhắn người dùng + hướng dẫn cụ thể.

Tổng của sáu mục này phải nhỏ hơn **context window (cửa sổ ngữ cảnh)** — giới hạn số token model đọc được một lượt. Ví dụ Claude có window 200K token. "Token" là đơn vị phân mảnh văn bản của model; Chương 1 đã dạy tokenization. Quy ước chương này: 1K = 1.000 token, một trang văn bản thường ~500–800 token.

### 3.1.2 Ngân sách token: phép chia bắt buộc

**Context budgeting (phân bổ ngân sách ngữ cảnh)** là đặt trần token cho từng thành phần, sao cho:

$$\text{system} + \text{tools} + \text{memory} + \text{RAG} + \text{lịch sử} + \text{turn mới} + \text{output} \le \text{window}$$

Đọc thành lời: *tổng mọi thứ nạp vào cộng với không gian dự phòng cho output và reasoning phải không vượt cửa sổ*. Thành phần hay bị quên là **dự phòng output**: nếu context đã đầy nghẽn, model không còn chỗ để *viết* — mỗi token reasoning và mỗi câu trả lời đều tính vào cùng cửa sổ.

> **Ví dụ 3.1: Tính ngân sách cho agent đọc tài liệu** Agent của bạn có window **200K token**, dự phòng output/reasoning **8K**. Thành phần hiện tại:
>
> | Thành phần | Token |
> | --- | --- |
> | System prompt | 2K |
> | Tool definitions | 5K |
> | Ghi chú dự án (`CLAUDE.md`) | 1K |
> | Dữ liệu RAG (3 tài liệu PDF, 20K) | 20K |
> | Lịch sử hội thoại | 160K |
> | **Tổng input** | **188K** |
>
> Còn cho turn mới: $200 - 188 - 8 = 4$K token. Một câu hỏi của user + tool call kế tiếp rất dễ vượt 4K → **hết chỗ**, model bị cắt hoặc harness phải cắt bớt cái gì đó ngay lập tức.
>
> Hai quyết định hợp lý: (1) nén RAG từ 20K xuống 8K bằng cách chọn lọc chunk liên quan nhất thay vì nhồi cả tài liệu; (2) nén lịch sử 160K xuống ~40K (kỹ thuật ở §3.2). Sau hai động tác, tổng input còn $2 + 5 + 1 + 8 + 40 = \mathbf{56K}$ — cộng 8K dự phòng output, vẫn dư **136K** cho hàng chục turn nữa.

Và đây là hình ảnh trực quan của phép tính đó.

![Hình 3.1: Phân bổ ngân sách token trên window 200K — thanh xanh dương là ngữ cảnh "nhồi đầy" (188K input, chỉ còn ~4K cho turn mới), thanh xanh lá là ngữ cảnh đã chọn lọc (56K input, 8K dự phòng output, dư ~136K). Số liệu minh họa theo Ví dụ 3.1.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5074de3a-63d4-4644-b893-1135f0da0fed.png align="center")

Nhìn hình, hãy chú ý ba thanh to nhất: **Lịch sử** và **Dữ liệu RAG** là hai mục "ăn" ngân sách nhiều nhất — và cũng là hai mục dễ nén nhất. System prompt và tool definitions thì ngược lại: chiếm ít, nhưng tốn mỗi turn, nên đáng để cache (§3.6).

### 3.1.3 Prompt hierarchy: cái gì "nặng" hơn

Chỉ có ngân sách chưa đủ — thứ tự và vai trò của từng lớp cũng quan trọng. **Prompt hierarchy (phân cấp prompt)** là thứ bậc quyền lực giữa các lớp thông tin trong context. Anthropic phân layer như sau: <sup>[1]</sup>

| Lớp | Vai trò | Ví dụ |
| --- | --- | --- |
| System prompt | Hành vi nền, định danh | "Bạn là agent kỹ thuật..." |
| Tool definitions | Giao diện năng lực | schema của read_file, search |
| Memory / quy tắc dự án | Ràng buộc lâu dài | `CLAUDE.md`, `SKILL.md` |
| Lịch sử hội thoại | Bối cảnh sự việc | các turn trước |
| Turn hiện tại | Việc ngay bây giờ | "sửa bug này" |

Quy tắc thực hành: **instruction quan trọng hơn dữ liệu, dữ liệu quan trọng hơn ví dụ**. Nếu một quy tắc nhất thiết model phải tuân thủ trong mọi trường hợp, đừng để nó nằm trong một turn cũ giữa lịch sử — đặt nó ở lớp ổn định nhất (system hoặc file quy tắc) mà mọi turn đều thấy.

> **Hiểu lầm phổ biến** "Thêm thì tốt hơn." Sai. Mọi token đều có chi phí chú ý; một quy tắc bị lặp ở ba nơi sẽ tự mâu thuẫn nếu bản lặp trễ hơn có sửa đổi nhỏ — model không biết bản nào "đúng". Thay vì "ngắn gọn", hãy nhắm tới **ngưỡng rõ ràng (minimum viable clarity)**: tìm *lượng thông tin tối thiểu* giúp model hành xử đúng, không hơn. <sup>[1]</sup>

### 3.1.4 Chữ U: vị trí thông tin cũng quan trọng

Ngay cả khi đủ ngân sách, vị trí thông tin trong context vẫn quyết định model có *dùng được* nó không. Nghiên cứu **"Lost in the Middle"** (Liu et al., 2023) cho thấy khi đặt tài liệu chứa đáp án ở giữa một đống tài liệu, độ chính xác giảm đáng kể so với khi nó ở đầu hoặc cuối — đường cong chữ U: đầu tốt, giữa xấu, cuối tốt. <sup>[2]</sup>

Phép so sánh đời thường: người nghe chỉ nhớ mở đầu và kết thúc bài thuyết trình; điều quan trọng đặt giữa bài thì dễ bị "lọt thỏm".

Kết quả thực dụng ngay được:

- Đặt **instruction quan trọng nhất** ở đầu (system) và **nhắc lại tóm tắt** ở cuối (turn gần nhất).
- Với nhiều chunk RAG, xếp chunk liên quan nhất ở **đầu và cuối** danh sách, không phải giữa.
- Key-value retrieval (tìm needle) gần như hoàn hảo mọi vị trí — chữ U phụ thuộc task, không phải quy luật tuyệt đối. <sup>[2]</sup>

## 3.2 Compaction, note-taking và tool result clearing

Đến đây bạn đã biết *chọn cái gì vào*. Nhưng agent chạy dài — lịch sử phình ra mỗi turn. Phần này dạy ba cách để *thu hẹp*.

### 3.2.1 Compaction: gấp lại các trang cũ

**Compaction (nén ngữ cảnh)** là thay phần lịch sử cũ bằng **bản tóm tắt do model tự viết**, khi context gần chạm trần.

Trực giác: như chép tóm tắt cuộc họp rồi gấp lại các trang cũ của sổ tay. Rủi ro nằm ngay trong phép so sánh — **bản tóm tắt không giữ được mọi chi tiết**. Chi tiết ở đầu hội thoại thường biến mất đầu tiên; nếu task sau đó cần đúng chi tiết đó, model không thể phục hồi được từ trong context. <sup>[1][7]</sup>

Cơ chế compaction của Claude Code minh họa cách một harness production làm: kích hoạt tự động khi context chạm ngưỡng cấu hình được (`autoCompactWindow` — mặc định `auto`, do Anthropic tinh chỉnh theo từng model, ví dụ compact ở ~367K token trên model 1M), thay turn cũ bằng summary, và đánh dấu ranh giới compaction trong lịch sử. <sup>[7]</sup> Nhưng chiến lược mạnh hơn compaction thuần là **checkpoint ra file trước khi compact** rồi cho fresh context (ngữ cảnh mới sạch) đọc file đó — state sống ở filesystem chứ không chỉ trong context. Claude Code dùng đúng cách này với to-do lists và note files. <sup>[1][6]</sup>

Quy trình chuẩn một vòng compaction an toàn:

![Khi gần hết cửa sổ ngữ cảnh, lưu thông tin quan trọng, tóm tắt lịch sử và tiếp tục lượt mới.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/0bdc1d0f-fcea-4d72-a42e-ff5ef34ab4ff.png align="center")

> **Định nghĩa Fresh context** là context mới khởi tạo sau compaction, chứa: tóm tắt lịch sử + các file checkpoint. Lợi kép: (1) giải phóng hàng chục nghìn token; (2) "xả" các nhiễu đã tích lũy (§3.6 cho thấy vì sao đó là lợi ích riêng, độc lập với bộ nhớ).

Compaction có chi phí thật: bản summary được tạo bằng một lần gọi model trên toàn lịch sử cũ (190K input) — không cacheable vì prefix khác hẳn prefix cũ. Với giá input $3/M token, một lần compact chi ~$0.57. Đắt, nhưng rẻ hơn việc task chết vì hết context.

### 3.2.2 Structured note-taking: ghi ra giấy

**Structured note-taking (ghi chú có cấu trúc)** là harness cung cấp cho agent công cụ ghi nội dung ra file, và model tự chủ động ghi khi có điều đáng nhớ. Sau đó model đọc lại file theo nhu cầu thay vì giữ mọi thứ trong context. Anthropic gọi đây là "outsource to the filesystem". <sup>[1]</sup>

Ba loại ghi chú hay dùng trong Claude Code và harness cùng loại:

- **To-do list / task state** — đang làm đến đâu, còn gì chưa xong.
- **Note file per chủ đề** — ghi chú theo dự án, quyết định đã chốt.
- **Checkpoint file trước compaction** — "cuốn sổ có thể khôi phục".

Hai kiểu câu nói mà bạn sẽ nghe khi thiết kế này: *"Biên bản hội thoại là episodic, quy tắc phải là procedural"* (§3.5 sẽ đặt tên cho chúng). Nghĩa thực dụng: nếu model tự rút ra một quy tắc hoạt động tốt ("nên chạy test trước khi commit"), hãy *di* nó vào file quy tắc lâu dài (như `CLAUDE.md` ở Claude Code, sẽ đào sâu ở Chương 4) thay vì để nó chìm trong biên bản — vì biên bản sẽ bị compact vứt đi, còn file quy tắc không.

### 3.2.3 Tool result clearing: dọn mặt bàn

**Tool result clearing (xóa kết quả công cụ cũ)** là sau khi model đã *dùng* kết quả của một tool call (ví dụ nội dung file vừa đọc), harness có thể xóa/nén phần kết quả đó khỏi các turn sau, vì nó đã phục vụ xong mục đích. <sup>[1]</sup>

Đây là đòn giảm token chiếm ngân sách lớn nhất mà không mất quyết định nào: kết quả tool thường là mục to nhất trong lịch sử (một lần đọc file 5K token, x 20 lần = 100K), nhưng một khi model đã suy luận xong, chỉ cần giữ "đã đọc file X, kết luận Y" là đủ.

Ba kỹ thuật này hợp thành một bộ, có vai trò khác nhau:

| Kỹ thuật | Giảm cái gì | Khi nào dùng | Rủi ro |
| --- | --- | --- | --- |
| Compaction | Lịch sử cũ | Gần chạm trần | Mất chi tiết |
| Note-taking | State cần giữ lâu dài | Trước khi compact | Quên ghi → mất state |
| Tool result clearing | Kết quả tool đã dùng xong | Sau mỗi lần gọi tool | Xóa sớm → model mất bằng chứng |

## 3.3 Progressive disclosure và context isolation

### 3.3.1 Progressive disclosure: tủ hồ sơ có mục lục

**Progressive disclosure (tiết lộ dần dần)** là chỉ nạp vào context phần *mục lục* lúc khởi động, và nạp *nội dung đầy đủ* chỉ khi cần. Anthropic hiện thực 3 mức cho hệ thống skills: <sup>[8]</sup>

![Skill được nạp theo nhu cầu từ metadata đến hướng dẫn rồi tài liệu bổ sung.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/290b8b4f-167f-4cb3-a4ae-a18d18f6d14c.png align="center")

Ví dụ có số: bạn có 30 skills. Nếu nhồi toàn văn `SKILL.md` (mỗi cái ~5K token) vào context khởi động, bạn đốt 150K — quá nửa window 200K trước khi làm việc gì. Với 3 mức, bạn chỉ tốn 30 × ~40 token = ~1.2K token lúc khởi động, và chỉ nạp sâu vào skill thực sự được dùng. Đây là kỹ thuật được dùng trong chính Claude Code (Chương 4 chi tiết).

Phép so sánh: **tủ hồ sơ có mục lục**. Mục lục (metadata) luôn để trên bàn; cả hồ sơ chỉ mở khi cần; bên trong hồ sơ lại có mục lục con (reference files) nạp theo trang.

### 3.3.2 Context isolation: thực tập sinh đọc 100 trang, quản lý đọc 1

**Context isolation (cô lập ngữ cảnh)** là giao việc cho một **sub-agent** (tác tử phụ) chạy trong context riêng hoàn toàn, làm việc tìm kiếm sâu trong context của nó, rồi chỉ trả về **kết quả cô đọng** cho agent chính. <sup>[1]</sup>

Ẩn dụ Anthropic dùng: **CEO và thực tập sinh**. Thực tập sinh đọc cả 100 trang tài liệu, tổng hợp, và nộp cho CEO một trang tóm tắt. Giá trị: context của CEO không bị ô nhiễm bởi 100 trang — chính là phòng chống *confusion* và *distraction* của §3.6 bằng kiến trúc, không phải bằng kỹ thuật viết prompt.

![Agent chính giao việc đọc tài liệu cho subagent có ngữ cảnh riêng và chỉ nhận bản tóm tắt.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/6593acf0-1abb-49c5-8e4f-cef6a3c5deca.png align="center")

Lưu ý hai điều:

- **Giới hạn độ sâu**: sub-agent *không thấy* hội thoại chính — nó chỉ nhận task description và trả về kết quả. Điều này là tính năng, không phải hạn chế: bức tường đó chính là cách ly. Nhưng nó có nghĩa là bạn phải *viết task description tự đủ tốt* — sub-agent không có bối cảnh ngầm.
- **Chi phí**: mỗi sub-agent là một hội thoại mới, nên prefix cache dễ hết hạn giữa các lần gọi thưa (§3.6 và bẫy cache).

### 3.3.3 Bảng quyết định nhanh

Gom cả chương đến đây lại, đây là bảng tra cứu khi bạn thiết kế một harness:

| Tình huống | Chiến lược phù hợp | Lý do | Cạm bẫy |
| --- | --- | --- | --- |
| Context gần chạm trần | Compaction + checkpoint file trước | Giải phóng token, giữ state | Compact trước khi ghi file → mất state |
| Quy tắc lặp lại trong biên bản | Di vào file quy tắc (procedural) | Sống lâu, không bị compact | Để nó chìm trong turn cũ |
| Kết quả tool to, đã dùng xong | Tool result clearing | Giảm 30–60% lịch sử | Xóa sớm → mất bằng chứng suy luận |
| 30 skills nhưng chỉ dùng 1 | Progressive disclosure 3 mức | 1.2K thay vì 150K | Description kém → kích hoạt sai skill |
| Cần đọc 100 trang | Sub-agent isolation | Giữ context chính sạch | Task description nghèo → sub-agent đoán sai |
| Kho kiến thức lớn, câu hỏi hẹp | RAG (§3.4) | Chỉ nạp phần liên quan | Chunk kém → nhầm tài liệu |

## 3.4 RAG và Agentic RAG

### 3.4.1 RAG là gì, giải quyết vấn đề gì

**RAG (Retrieval-Augmented Generation — sinh có tăng cường truy xuất)** là pipeline: khi model cần kiến thức, harness *truy xuất* những đoạn văn bản liên quan nhất từ kho, rồi *chèn* vào prompt thay vì nhồi cả tài liệu.

Trực giác: thay vì mua cả thư viện mỗi lần cần tra một định nghĩa, bạn tra mục lục, lấy đúng trang cần.

Pipeline chuẩn gồm các bước: <sup>[9]</sup>

1. **Chunking (cắt đoạn)** — chia tài liệu thành đoạn 200–1000 token, overlap (chồng lấn) 10–20% để không cắt giữa câu.
2. **Embedding (nhúng)** — biến mỗi đoạn thành vector số học thể hiện ý nghĩa (Chương 1).
3. **Vector store** — lưu các vector để tìm "khoảng cách ý nghĩa".
4. **Retrieval (truy xuất)** — với câu hỏi, tìm top-k đoạn gần nhất về ý nghĩa.
5. **Rerank (xếp lại)** — dùng model nhỏ hơn (cross-encoder) đọc lại top-k và xếp lại theo liên quan.
6. **Inject** — chèn các đoạn được chọn vào prompt.

Một cải tiến phổ biến: **hybrid search (tìm kiếm lai)** — kết hợp **BM25** (thuật toán tìm kiếm từ khóa cổ điển, "sparse") với **dense retrieval** (tìm bằng embedding, "dense") rồi hợp nhất kết quả. Điểm quan trọng từ benchmark: **BM25 vẫn thắng dense retrieval trên một số corpus** (ví dụ tài liệu tài chính, hầu hết metric) — đừng giả định embedding luôn tốt hơn từ khóa. Và **cross-encoder reranking** là biện pháp cải thiện độ chính xác truy xuất (nDCG — một metric chuẩn của truy xuất, càng cao càng tốt) đáng tin cậy nhất khi đặt trên hybrid hoặc dense. <sup>[9]</sup>

### 3.4.2 Agentic RAG: pipeline biết tự sửa

RAG tĩnh làm tốt các câu hỏi khớp trực tiếp với từ trong tài liệu. Nhưng thực tế câu hỏi user hay *lệch*: dùng từ khác, quá ngắn, hoặc cần nhiều bước. **Agentic RAG (RAG có tác tử)** là pipeline mà model *chủ động* tham gia vào bước truy xuất thay vì chỉ nhận kết quả. Bốn kỹ thuật chính: <sup>[10]</sup>

- **Rewrite-Retrieve-Read**: model viết lại câu truy vấn trước khi tìm (query rewriting), rồi tìm, rồi đọc. Đơn giản, hiệu quả với câu hỏi viết kém.
- **HyDE**: model *giả định* câu trả lời trước, rồi dùng giả định đó làm truy vấn tìm kiếm — vì văn bản trả lời thường giống văn bản tài liệu hơn là câu hỏi ngắn.
- **CRAG (Corrective RAG)**: sau khi truy xuất, model *đánh giá chất lượng* các đoạn; nếu kém, fallback (rơi về) web search hoặc viết lại truy vấn và tìm lại. <sup>[10]</sup>
- **Self-RAG**: model sinh token *tự phản ánh* — quyết định có cần truy xuất không, và có dùng đoạn truy xuất được không. <sup>[10]</sup>

![Agentic RAG đánh giá bằng chứng rồi chọn truy vấn lại hoặc tổng hợp câu trả lời.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/424641a9-ca0d-4169-861a-c26542277ca8.png align="center")

### 3.4.3 Khi nào dùng RAG, khi nào không

RAG không phải vũ khí toàn năng. Bảng quyết định:

| Kho dữ liệu | Nên dùng | Lý do |
| --- | --- | --- |
| Kho nhỏ, có cấu trúc (schema DB, vài file config) | Tool trực tiếp | Tool đọc chính xác, không cần embedding |
| Kho lớn phi cấu trúc, câu hỏi tự do | RAG | Không thể nhồi cả kho |
| Kho lớn + câu hỏi phức tạp, nhiều bước | Agentic RAG | Cần tự sửa truy vấn, tự đánh giá |
| Kiến thức truyền miệng nội bộ (tribal knowledge) | RAG + metadata | Truy xuất theo mục lục trước, nạp sau |

### 3.4.4 Ví dụ thực hành: một pipeline RAG nhỏ bằng Python

Đây là một RAG hoàn chỉnh, chạy được không cần API key: BM25 bằng từ khóa (không embedding), đủ để minh họa cơ chế và chi phí.

```python
import re
import math
from collections import Counter

# 1. Corpus minh họa (thực tế: đọc từ tài liệu của dự án)
DOCS = [
    "Hàm `parse_log` đọc file log và trả về list các bản ghi dạng dict.",
    "Hàm `parse_log` hỗ trợ format JSON và plain-text, không hỗ trợ CSV.",
    "Kiến trúc harness gồm control loop, tool registry và context assembly.",
    "Muốn chạy test: `uv run pytest tests/ -x` từ thư mục gốc dự án.",
    "Policy bảo mật: không bao giờ ghi secret vào file trong thư mục repo.",
]

def tokenize(text: str) -> list[str]:
    return re.findall(r"\w+", text.lower())

def bm25_score(query_tokens, doc_tokens, k1=1.5, b=0.75):
    """BM25: khớp từ khóa, chuẩn hóa theo độ dài văn bản."""
    doc_len = len(doc_tokens)
    avg_len = sum(len(tokenize(d)) for d in DOCS) / len(DOCS)
    tf = Counter(doc_tokens)
    n_docs = len(DOCS)
    score = 0.0
    for t in query_tokens:
        df = sum(1 for d in DOCS if t in tokenize(d))
        idf = math.log((n_docs - df + 0.5) / (df + 0.5) + 1)
        f = tf.get(t, 0)
        score += idf * (f * (k1 + 1)) / (f + k1 * (1 - b + b * doc_len / avg_len))
    return score

def retrieve(query: str, top_k: int = 2) -> list[tuple[float, str]]:
    q = tokenize(query)
    scored = [(bm25_score(q, tokenize(d)), d) for d in DOCS]
    return sorted(scored, reverse=True)[:top_k]

# 2. Dùng trong harness: chèn top chunk vào prompt có kiểm soát ngân sách
def build_rag_context(query: str, max_total_tokens: int = 120) -> str:
    chunks = retrieve(query, top_k=2)
    selected, used_tokens = [], 0
    for i, (_, c) in enumerate(chunks):
        line = f"[chunk {i+1}] {c}"
        est_tokens = int(len(tokenize(line)) * 1.3)  # xấp xỉ: 1 từ ≈ 1.3 token
        if used_tokens + est_tokens > max_total_tokens:
            if not selected:
                selected.append(line + " [cảnh báo: vượt ngân sách chunk]")
            break  # cắt bớt chunk thừa thay vì crash chương trình
        selected.append(line)
        used_tokens += est_tokens
    return "\n".join(selected)

print(build_rag_context("parse_log hỗ trợ format nào?"))
# [chunk 1] Hàm `parse_log` hỗ trợ format JSON và plain-text, không hỗ trợ CSV.
# [chunk 2] Hàm `parse_log` đọc file log và trả về list các bản ghi dạng dict.
```

Lưu ý hai chi tiết kỹ thuật: (1) ta **giới hạn số chunk** (`top_k=2`) và **kiểm tra ngân sách token** ngay trong code — đúng tinh thần §3.1; (2) truy vấn "parse_log hỗ trợ format nào?" khớp hai chunk có cả từ khóa `parse_log` lẫn `format` — BM25 làm được vì câu hỏi dùng đúng từ tài liệu. Câu hỏi "cách đọc file log trả về gì" dùng từ khác ("đọc", "trả về") — BM25 sẽ yếu, và đây chính là lúc cần dense retrieval hoặc Rewrite-Retrieve-Read (§3.4.2).

**Chi phí pipeline này**: embedding + vector store + rerank đều là những lần gọi model/API. Một cách tính thô: nếu 1 chunk ~300 token, top_k=5, mỗi câu hỏi truy xuất nạp ~1.5K token vào prompt. Với 100 câu hỏi/ngày: 150K token truy xuất/ngày — rẻ so với nhồi cả kho (giả sử 200 tài liệu × 2K token = 400K token *mỗi* câu hỏi).

### 3.4.5 Kết nối với các kỹ thuật khác

RAG là một dạng **select** (chọn lọc) trong bốn công cụ sửa context (§3.6): chọn ra phần nhỏ nhất của kho lớn để đưa vào bàn làm việc. Nó phối hợp với: **progressive disclosure** (truy xuất theo mục lục trước, nạp chi tiết sau), và **context isolation** (sub-agent làm retrieval, chỉ trả kết quả về).

## 3.5 Bốn loại memory và kiến trúc MemGPT/Mem0

### 3.5.1 Phân loại: mượn từ sinh học

**Memory engineering (kỹ thuật bộ nhớ)** là thiết kế hệ thống *lưu* và *nạp* thông tin vượt qua biên giới một context window. Anthropic chia bộ nhớ agent thành bốn loại, mượn cách phân loại của sinh học trí nhớ người: <sup>[1]</sup>

| Loại memory | Định nghĩa | Hiện thực trong Claude Code | Hiện thực hệ thống khác |
| --- | --- | --- | --- |
| **Working** (bộ nhớ làm việc) | Nội dung hiện có trong context window của một lượt chạy | Chính context window | Context buffer của MemGPT |
| **Episodic** (bộ nhớ theo giai đoạn) | Ký ức về các sự việc đã xảy ra | Lịch sử hội thoại (JSONL), to-do lists, note files | Recall storage của MemGPT |
| **Semantic** (bộ nhớ ngữ nghĩa) | Tri thức thực tế nén thành fact | Memory files do agent ghi | Mem0, archival storage của MemGPT |
| **Procedural** (bộ nhớ quy trình) | Quy tắc, quy trình, kỹ năng | `CLAUDE.md`, `SKILL.md` | System prompt, các file rules |

Đọc bảng: working memory "tồn tại" ở đúng context window; episodic là *biên bản sự việc*; semantic là *fact* đã trích xuất; procedural là *cách làm việc*. Bốn loại có thể sống trên cùng một file, nhưng *vai trò* khác nhau quyết định nó được nạp khi nào và bị xử lý thế nào khi compaction.

### 3.5.2 MemGPT: RAM và ổ đĩa

**MemGPT** (Packer et al., 2023, sau này phát triển thành Letta) là kiến trúc bộ nhớ lấy ẩn dụ trực tiếp từ hệ điều hành: <sup>[4]</sup>

![MemGPT chuyển dữ liệu giữa cửa sổ ngữ cảnh, bộ nhớ hội thoại và kho lưu trữ.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/b788188b-0745-4faf-ae7c-7b91aad867ba.png align="center")

Điểm cốt lõi: model **tự quản lý paging** — tự quyết định nạp "trang" nào từ "ổ đĩa" vào "RAM" bằng cách gọi công cụ (giống hệ thống gọi syscall của OS). Kiến trúc này cho phép agent hoạt động vượt xa context window vật lý. Trong benchmark deep memory retrieval của paper, việc quản lý context ảo nâng độ chính xác từ baseline 32.1% lên 92.5%. <sup>[4]</sup>

### 3.5.3 Mem0: bộ nhớ ngoài với pipeline trích xuất

**Mem0** là một pipeline bộ nhớ ngoài chạy bên cạnh model, với hai phase: <sup>[5]</sup>

1. **Extraction** — sau mỗi lượt hội thoại, trích xuất những *fact* đáng nhớ từ hội thoại.
2. **Update** — quyết định thêm/cập nhật/xóa fact vào bộ nhớ dài hạn, tránh trùng lặp và mâu thuẫn.

Mem0 báo cáo trên benchmark LOCOMO (đo khả năng ghi nhớ hội thoại dài): độ chính xác +26% và **p95 latency 1.44s** so với **17.12s** của phương án nhồi full-context — tức giảm ~91% thời gian, vì model không phải đọc lại toàn bộ lịch sử. (Lưu ý: số liệu từ chính paper của Mem0; các phân tích độc lập có caveats về cách đọc LOCOMO.) <sup>[5]</sup>

Câu hỏi bạn sẽ gặp: Mem0 và Letta khác gì nhau? Gọn nhất: **Mem0 = memory layer ngoài** (API + vector store), **Letta = full agent framework** kế thừa MemGPT, với memory blocks mà model tự edit.

### 3.5.4 Thực hành nhỏ: episodic → semantic

Đây là dạng pipeline nhỏ nhất của Mem0, chạy thuần Python — trích xuất fact từ hội thoại và dùng lại:

```python
from dataclasses import dataclass, field

@dataclass
class SemanticMemory:
    """Fact trích xuất từ episodic, dùng lại sau nhiều turn."""
    facts: dict[str, str] = field(default_factory=dict)

    def extract(self, turn: str) -> None:
        # Thực tế: gọi model để trích xuất fact. Ở đây dùng quy tắc minh họa.
        low = turn.lower()
        if "tôi tên" in low:
            name = low.split("tôi tên")[-1].strip(" .,!:;").split()[0].strip(",").capitalize()
            self.facts["user_name"] = name
        if "ưu tiên" in low:
            self.facts["user_preference"] = low.split("ưu tiên")[-1].strip(" .!")

    def recall(self) -> str:
        if not self.facts:
            return ""
        return "Đã biết về user: " + "; ".join(f"{k}={v}" for k, v in self.facts.items())

mem = SemanticMemory()
# Turn 3: user giới thiệu bản thân (episodic — sẽ bị compact mất)
mem.extract("Tôi tên Lan, tôi ưu tiên code ngắn gọn có test.")
# Turn 10: sau 7 turn và một lần compaction, episodic đã mất
print(mem.recall())
# Đã biết về user: user_name=Lan; user_preference=code ngắn gọn có test
```

Giá trị này trả lời câu hỏi ở §3.2: **compaction không miễn phí** — nó mất episodic detail. Semantic memory là cách giữ lại *phần đáng nhớ* của episodic dưới dạng nén, sống sót qua compaction.

> **Hiểu lầm phổ biến** "Memory = lưu hội thoại lại." Sai — hội thoại chỉ là episodic. Semantic (fact) và procedural (quy trình) cần *trích xuất và cấu trúc riêng*, thường bằng một lần gọi model hoặc quy tắc, không phải bằng cách giữ lại log. <sup>[1]</sup>

## 3.6 Bốn hỏng hóc của context và cách phòng thủ

Đến đây là phần "phòng tránh". Drew Breunig (2025) đặt tên cho bốn hỏng hóc của context dài: <sup>[6]</sup>

| Hỏng hóc | Cơ chế | Cách chống |
| --- | --- | --- |
| **Poisoning** (đầu độc) | hallucination vào context, rồi bị model tự tham chiếu lặp lại — sai lầm tự củng cố | write (note-taking), validation, checkpoint + fresh context |
| **Distraction** (xao nhãng) | context quá dài, model dừng "suy nghĩ" và trông chờ câu trả lời có sẵn trong context | select, prune, tool result clearing |
| **Confusion** (rối) | quá nhiều nội dung không liên quan | select (RAG, metadata), tách sub-agent |
| **Clash** (mâu thuẫn) | các chỉ dẫn/ví dụ tương tự nhưng mâu thuẫn nhau → output không nhất quán | dọn dedup, kiểm tra prompt hierarchy |

Mỗi loại có ví dụ rất đời thường:

- **Poisoning** = tin giả vào sổ tay: model viết sai một fact vào note, rồi dùng chính note đó làm bằng chứng — sai lầm tự củng cố, khó phát hiện vì *mọi lượt sau đều thấy bằng chứng "hợp lệ"*.
- **Distraction** = bàn làm việc chất quá cao: model thấy mọi thứ cần *ngay đó*, nên ngừng suy luận độc lập và copy từ context. Window càng to, nguy cơ càng cao — trái với trực giác "window lớn = an toàn".
- **Confusion** = đọc dở một tài liệu và ngắt để đọc dở 5 tài liệu khác: model trả lời sai vì *đang ôm* nội dung không liên quan.
- **Clash** = hai quy tắc trong context mâu thuẫn: một bản nói "luôn chạy test", bản sau nói "chỉ chạy khi có yêu cầu" — model chọn bản nào tùy trạng thái, output bất định.

![Hình 3.2: Bản đồ bốn hỏng hóc context — mỗi hỏng hóc có cơ chế riêng (mũi tên ra giữa) và bộ phòng thủ riêng (mục phải). Poisoning cần validation và checkpoint; distraction cần dọn dẹp; confusion cần chọn lọc; clash cần đồng bộ quy tắc.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ea08db23-08c9-46ac-8396-19e6655d2b28.png align="center")

*Chú ý*: hình 3.2 nhấn mạnh mỗi hỏng hóc cần **phòng thủ khác nhau** — không có một đòn chung. Đây là điểm dễ nhầm nhất khi thiết kế: người ta hay thêm nhiều token "ngăn cản" (lời dặn "đừng nhầm lẫn") nhưng đó không phải phòng thủ cho *distraction* — ngược lại, thêm token làm distraction *tệ hơn*.

### 3.6.1 Bốn công cụ sửa: write, select, isolate, compress

Anthropic và Breunig gom các phòng thủ vào bốn động từ, khớp trực tiếp với các kỹ thuật đã học: <sup>[1][6]</sup>

| Động từ | Nghĩa | Kỹ thuật ở chương này |
| --- | --- | --- |
| **write** | Ghi ra ngoài context | Note-taking, checkpoint file, memory files |
| **select** | Chỉ nạp cái liên quan | RAG, metadata, tool result clearing |
| **isolate** | Tách riêng ngữ cảnh | Sub-agent, progressive disclosure |
| **compress** | Thu nhỏ cái đã có | Compaction, summary, tool result clearing |

### 3.6.2 Context drift: sai lệch mục tiêu trong task dài

**Context drift (trôi ngữ cảnh)** là hiện tượng agent *lệch khỏi mục tiêu ban đầu* sau nhiều turn — không phải vì "quên", mà vì mỗi turn model bị kéo nhẹ theo nội dung gần nhất trong context. Sau 30 turn, mục tiêu gốc chỉ còn là một dòng trong đống tool result. Nghiên cứu của Microsoft Research cũng cho thấy hiệu năng LLM suy giảm rõ rệt trong hội thoại nhiều lượt (multi-turn) khi thông tin bị dàn trải qua nhiều turn <sup>[3]</sup>. Đây là dạng *distraction* kéo dài theo thời gian.

Phát hiện và sửa:

- **Phát hiện** — đặt *mốc kiểm tra* (checkpoint): sau mỗi N turn, harness chèn một lượt "Đọc lại mục tiêu từ file plan, xác nhận mình còn đúng hướng không". Lệch phát hiện sớm rẻ hơn phát hiện muộn.
- **Sửa** — **re-anchor instruction (neo lại chỉ dẫn)**: chèn lại mục tiêu + ràng buộc ở *cuối* context (vị trí mạnh nhất theo lost-in-the-middle), hoặc đơn giản hơn: **fresh context** — restart từ checkpoint file, bỏ hết nhiễu.

![Agent đối chiếu tiến độ với mục tiêu trong file dự án để phát hiện lệch hướng.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/040f9086-2852-42e7-8699-7cce1ae5d7d4.png align="center")

### 3.6.3 Prompt caching: nhìn vào chi phí thật của context

**Prompt caching (bộ nhớ đệm prompt)** là kỹ thuật cache phần *prefix* của prompt (system prompt, tool definitions, documents) giữa các lượt gọi, để không phải trả giá input đầy đủ mỗi lần. Anthropic định giá: cache write 5 phút giá **1.25×** input, cache read chỉ **0.1×** (tiết kiệm 90%), TTL 1 giờ giá 2×; mỗi cache hit refresh TTL 5 phút. <sup>[11]</sup>

Ví dụ thực hành — agent gọi 100 lần/ngày, prefix 30K token, giá $3/M:

- **Không cache**: $100 \\times 30\\text{K} \\times $3/1\\text{M} = $9$/ngày.
- **Cache hit thường xuyên** (gọi mỗi 2 phút, TTL 5 phút luôn còn): lần đầu write 30K × 1.25 × $3/1M = $0.1125; 99 lần read 30K × 0.1 × $3/1M = $0.009/lần → tổng ≈ **$1.00/ngày**, tiết kiệm ~89%.
- **Cache miss mỗi lần** (gọi mỗi 10 phút, TTL đã hết): 100 lần write 1.25× → $11.25 — **đắt hơn cả không cache**. <sup>[11]</sup>

Đây là **bẫy sub-agent cache**: sub-agent gọi thưa dễ rơi vào kịch bản thứ ba. Đây là lý do bạn không tạo sub-agent tùy tiện — mỗi sub-agent là một prefix cache mới, tốn phí rebuild. <sup>[11]</sup>

## 3.7 Thực hành: hệ thống context cho harness dài hạn

Hai ví dụ trước đã cho bạn từng mảnh. Bài này gom lại thành một **context policy** hoàn chỉnh cho harness của Chương 2 — một agent kỹ thuật phần mềm chạy nhiều giờ.

### 3.7.1 Ví dụ thực hành: thiết kế context policy

Yêu cầu: agent đọc **3 tài liệu PDF** (~40K token) + làm việc trên **1 kho mã**. Window 200K, output headroom 8K.

**Bước 1 — Phân loại nội dung:**

| Nội dung | Loại | Cách xử lý |
| --- | --- | --- |
| System prompt + tool defs (7K) | Procedural | Luôn giữ, đặt prefix để cache |
| `CLAUDE.md` (1K) | Procedural | Luôn giữ |
| 3 PDF (40K) | Dữ liệu tham khảo | **Sub-agent isolation**: sub-agent đọc cả 3, chỉ trả 2K tóm tắt có trích dẫn |
| Kho mã | Dữ liệu động | **Progressive disclosure**: chỉ nạp file đang sửa |
| Lịch sử | Episodic | Compaction ở ngưỡng 90% |
| Fact rút ra (user name, quyết định chốt) | Semantic | Note file, extract sau mỗi turn |

**Bước 2 — Đặt ngưỡng và công cụ:**

- Compaction trigger: dùng > **180K** (90% window); trước khi compact, harness bắt model ghi checkpoint file `state.md` (to-do + quyết định + bằng chứng cần giữ).
- Sub-agent: 1 sub-agent "đọc tài liệu", 1 sub-agent "tìm kiếm mã"; task description phải tự đủ, không giả định bối cảnh ngầm.
- Tool result clearing: sau mỗi tool call mà model đã suy luận xong, nén kết quả thành 1 dòng "đã đọc file X, kết luận Y".

**Bước 3 — Đo:**

- Token mỗi turn: trước policy ~188K trung bình; sau policy ~70K (sub-agent gánh phần đọc PDF).
- Độ chính xác recall của memory: sau 10 turn, hỏi lại "quyết định chốt ở turn 3 là gì?" — có memory → đúng; không memory → sai hoặc bịa.
- Chi phí prefix (giá $3/M token): prefix 8K × 200 lần gọi/ngày = 1,6M token → giảm từ **$4,80/ngày** (không cache) xuống **~$0,48/ngày** khi cache hit đều (tiết kiệm ~90% chi phí prefix).

### 3.7.2 Code: context budgeter và tích hợp vào `assemble_context()` của Chương 2

Đây là code harness của Chương 2 cần thêm: một **context budgeter** kiểm tra ngân sách trước khi gọi model, và hàm `assemble_context()` thả thẳng vào `Harness` ở Chương 2 mà không phải sửa vòng lặp.

```python
import json
from dataclasses import dataclass

@dataclass
class ContextBudget:
    window: int = 200_000
    output_reserve: int = 8_000
    compaction_threshold: float = 0.90

    def report(self, usage: dict[str, int]) -> dict:
        """usage: {'system': ..., 'tools': ..., 'rag': ..., 'history': ...}"""
        input_total = sum(usage.values())
        free = self.window - self.output_reserve - input_total
        trigger = self.window * self.compaction_threshold
        actions = []
        if free < 0:
            actions.append("FATAL: vượt cả output reserve — dừng, compact ngay")
        elif input_total > trigger:
            actions.append("Compact: checkpoint ra file, tóm tắt lịch sử cũ")
        if usage.get("rag", 0) > 20_000:
            actions.append("Prune RAG: giảm top_k hoặc rerank chặt hơn")
        if usage.get("history", 0) > 100_000:
            actions.append("Tool result clearing: nén kết quả tool đã dùng xong")
        return {"input_total": input_total, "free_for_new_turn": free,
                "compaction_needed": free < 0 or input_total > trigger, "actions": actions}

b = ContextBudget(window=200_000, output_reserve=8_000, compaction_threshold=0.90)
print(b.report({"system": 2_000, "tools": 5_000, "notes": 1_000,
                "rag": 20_000, "history": 160_000}))
# {'input_total': 188000, 'free_for_new_turn': 4000,
#  'compaction_needed': True,
#  'actions': ['Compact: checkpoint ra file, tóm tắt lịch sử cũ',
#              'Tool result clearing: nén kết quả tool đã dùng xong']}
```

Bây giờ ta thực hiện đúng lời hứa ở Chương 2: nâng cấp hàm `assemble_context()` để dùng `ContextBudget` ngay bên trong `Harness.run()`. Người mới hãy đọc theo 4 bước:

1. **Ước lượng token** cho từng phần (system prompt, tool schemas, memory/ghi chú, lịch sử hội thoại).
2. **Hỏi** `budget.report(usage)` xem có sắp chạm trần không (`compaction_needed`).
3. **Nếu cần nén**, giữ trọn lượt cuối khi đã có tóm tắt lịch sử (ở hệ thống thật sẽ ghi checkpoint ra file trước rồi mới tóm tắt).
4. **Lắp request theo thứ tự tối ưu cache**: phần cố định (system + tool schemas) đặt đầu, phần thay đổi (memory + lịch sử) đặt sau.

```python
def estimate_tokens(text: str) -> int:
    """Ước lượng thô cho người mới: ~1.3 token mỗi từ."""
    return int(len(text.split()) * 1.3)


def assemble_context(
    system_prompt: str,
    registry,
    history: list[dict],
    memory_summary: str = "",
    budget: ContextBudget | None = None,
) -> list[dict]:
    """Thay thế trực tiếp cho assemble_context() ở Chương 2."""
    budget = budget or ContextBudget()
    tools_text = json.dumps(registry.schemas(), ensure_ascii=False)
    history_text = json.dumps(history, ensure_ascii=False, default=str)

    usage = {
        "system": estimate_tokens(system_prompt),
        "tools": estimate_tokens(tools_text),
        "notes": estimate_tokens(memory_summary),
        "history": estimate_tokens(history_text),
    }
    status = budget.report(usage)

    # Nếu gần chạm trần: giữ nguyên lượt cuối khi đã có tóm tắt
    trimmed_history = list(history)
    if status["compaction_needed"]:
        # Chỉ cắt tại đầu một lượt người dùng, giữ cả cặp gọi và trả kết quả.
        starts = [i for i, m in enumerate(history)
                  if m.get("role") == "user" and not m.get("tool_call_id")
                  and isinstance(m.get("content"), str)
                  and not m["content"].startswith("[tool_result]")]
        if len(starts) > 1 and memory_summary.strip():
            trimmed_history = history[starts[-1]:]

    # Phần cố định (system + tools) đặt đầu để tận dụng prompt caching
    prefix = system_prompt + "\nTools: " + tools_text
    if memory_summary:
        prefix += "\nMemory: " + memory_summary
    messages = [{"role": "system", "content": prefix}, *trimmed_history]
    total = estimate_tokens(json.dumps(messages, ensure_ascii=False, default=str))
    if total + budget.output_reserve > budget.window:
        raise ValueError("Vượt ngân sách. Lưu tóm tắt hoặc chia nhỏ đầu vào.")
    return messages
```

Hàm giữ chữ ký của Chương 2. Muốn tự rút gọn, bên gọi phải lưu và truyền `memory_summary` bao phủ các lượt cũ. Khi chưa có tóm tắt, hàm dừng nếu vượt trần. Cách đếm theo từ chỉ để minh họa, dễ sai với tiếng Việt và mã nguồn. Trước khi gửi thật, dùng [API đếm token](https://platform.claude.com/docs/en/build-with-claude/token-counting) trên cả messages, tools và system. Thử riêng trường hợp chỉ một tin quá lớn và một cặp gọi công cụ sát ranh giới cắt.

### 3.7.3 Bài lab: gây poisoning và sửa

Lab nhỏ, làm trên harness của Chương 2:

1. **Gây poisoning**: cho agent một note file có fact sai ("hàm `parse_log` hỗ trợ CSV"). Chạy 10 turn, agent sẽ tham chiếu fact sai và đưa lời khuyên sai — quan sát: model không nghi ngờ, vì note "làm bằng chứng".
2. **Sửa**: thêm validation khi ghi note — mỗi fact ghi vào note phải kèm trích dẫn nguồn (file, dòng). Chạy lại: agent ghi fact sai sẽ bị checkpoint validation từ chối, hoặc nếu đã vào note thì khi dùng, agent thấy trường `source` rỗng và tự nghi ngờ.
3. **Sửa sâu hơn**: khi phát hiện poisoning, chạy quy trình *fresh context*: ghi lại đúng fact (đã kiểm chứng từ nguồn) vào note mới, xóa note cũ, restart từ checkpoint.

Bài học: chống poisoning không phải "dặn model cẩn thận" — mà là **cấu trúc dữ liệu** buộc mọi fact có nguồn, và **quy trình** cho phép restart sạch.

## Tóm tắt chương

- **Context = bàn làm việc**: mọi token đều tốn sự chú ý; giữ trên bàn thứ đang dùng, cất phần còn lại vào ngăn kéo.
- **Ngân sách token** phải chừa output reserve; lịch sử và RAG là hai mục lớn nhất, dễ nén nhất.
- **Prompt hierarchy**: instruction > dữ liệu > ví dụ; thông tin quan trọng đặt đầu và cuối (chữ U của lost-in-the-middle).
- **Compaction không miễn phí**: mất chi tiết; luôn checkpoint ra file trước. Note-taking và tool result clearing bổ sung.
- **Progressive disclosure 3 mức**: metadata (1.2K cho 30 skills) thay vì nhồi toàn văn (150K).
- **Sub-agent isolation**: thực tập sinh đọc 100 trang, quản lý đọc 1 — chống pollution bằng kiến trúc.
- **RAG** = chunking → embedding → hybrid search → rerank → inject; **Agentic RAG** thêm rewrite, HyDE, CRAG, Self-RAG cho câu hỏi khó.
- **4 loại memory**: working / episodic / semantic / procedural; MemGPT hiện thực paging kiểu OS, Mem0 hiện thực pipeline trích xuất fact.
- **4 hỏng hóc**: poisoning / distraction / confusion / clash — mỗi cái cần phòng thủ khác nhau; write/select/isolate/compress là bốn động từ chữa.
- **Prompt caching**: tiết kiệm tới 89% khi hit đều; bẫy: sub-agent gọi thưa đắt hơn không cache.

**Bảng khái niệm — ý nghĩa — ví dụ:**

| Khái niệm | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| Context budgeting | Phân bổ token mỗi thành phần ≤ window | Ví dụ 3.1: 200K − 188K − 8K = 4K |
| Compaction | Thay lịch sử cũ bằng tóm tắt | Claude Code compact ở ngưỡng `autoCompactWindow` |
| Progressive disclosure | Mục lục luôn nạp, chi tiết khi cần | 30 skills: 1.2K thay vì 150K |
| Sub-agent isolation | Context riêng, trả kết quả cô đọng | CEO và thực tập sinh |
| RAG | Truy xuất đoạn liên quan thay vì nhồi cả kho | BM25 + rerank |
| Semantic memory | Fact trích xuất, sống sót qua compaction | Code §3.5.4 |
| Context poisoning | Hallucination tự củng cố qua context | Lab §3.7.3 |
| Prompt caching | Cache prefix, read 0.1× | $1 vs $9 mỗi ngày |

## Tự kiểm tra

1. Agent của bạn có window 200K, input đang 178K, output reserve 8K. Budgeter của bạn bắn cảnh báo nào, và bạn nên làm gì *trước* khi compact?

   Tổng input 178K, chưa vượt trigger 90% = 180K, nhưng free_for_new_turn = 200 − 178 − 8 = **14K** — rất sát. Cảnh báo: "gần chạm trần, chuẩn bị compact". Trước khi compact, việc bắt buộc là **checkpoint ra file** (note-taking): ghi to-do, quyết định đã chốt, bằng chứng cần giữ. Nếu compact trước khi ghi, những chi tiết này bị tóm tắt vứt mất — compaction không miễn phí, nó là tóm tắt có mất mát.
2. Vì sao đặt instruction quan trọng nhất ở đầu và cuối context thay vì ở giữa?

   Nghiên cứu "Lost in the Middle" (Liu et al., 2023) cho thấy model sử dụng thông tin ở *giữa* context kém hơn đáng kể so với ở đầu và cuối — đường cong chữ U. Với nhiều tài liệu, accuracy giảm mạnh khi tài liệu chứa đáp án ở vị trí giữa. Instruction ở giữa có nguy cơ "hiện diện nhưng không được dùng", nên đặt ở đầu (system prompt) và nhắc lại tóm tắt ở cuối (turn gần nhất).
3. Bạn có 40 skills, mỗi `SKILL.md` ~5K token. Hai phương án: (A) nhồi toàn văn vào context khởi động; (B) progressive disclosure 3 mức. Tính chi phí mức 1 của (B).

   (A) = 40 × 5K = **200K token** — chiếm **100% (tràn toàn bộ)** window 200K, không còn chỗ cho cả prompt lẫn output, thực chất agent chết trước khi làm việc.\
   (B) mức 1 chỉ nạp metadata (name + description, ~30–50 token/skill): 40 × ~40 = **~1.6K token**. `SKILL.md` toàn văn (mức 2) chỉ nạp khi skill được kích hoạt, reference files (mức 3) chỉ khi cần chi tiết. Tiết kiệm >99% token lúc khởi động.
4. Sub-agent cache trap xảy ra khi nào, và nó khiến chi phí như thế nào so với không dùng cache?

   Prefix cache có TTL 5 phút (mỗi cache hit refresh TTL). Sub-agent gọi *thưa* hơn TTL → mỗi lần gọi, cache đã hết, harness phải **cache write** lại toàn bộ prefix với giá 1.25×. Ví dụ: prefix 30K, giá $3/M, 100 lần gọi cách nhau 10 phút: 100 × 30K × 1.25 × $3/1M = **$11.25** — *đắt hơn* cả không cache ($9.00). Bài học: sub-agent chỉ đáng dùng khi gọi dày, hoặc chấp nhận phí rebuild như giá của context isolation.
5. Agent tự viết vào note file một fact sai ("hàm X hỗ trợ CSV"), và 10 turn sau vẫn dùng fact sai đó để trả lời. Đây là hỏng hóc nào, và hai tầng phòng thủ hiệu quả nhất là gì?

   Đây là **context poisoning** (đầu độc) — hallucination vào context rồi bị model tự tham chiếu, sai lầm tự củng cố. Hai tầng phòng thủ: (1) **validation ở điểm ghi** — mọi fact ghi vào note phải kèm trích dẫn nguồn (file, dòng), fact không nguồn bị từ chối hoặc đánh dấu đáng ngờ; (2) **checkpoint + fresh context** khi phát hiện — ghi lại đúng fact đã kiểm chứng vào note mới, xóa note cũ, restart từ checkpoint sạch. Lời dặn "cẩn thận" trong prompt *không* là phòng thủ đáng tin cậy — đây là vấn đề cấu trúc dữ liệu và quy trình.
6. Truy vấn user là "cách đọc file log trả về gì" nhưng tài liệu viết "hàm `parse_log` đọc file log và trả về...". BM25 truy xuất yếu. Bạn nâng cấp bằng kỹ thuật nào của Agentic RAG, và vì sao nó hoạt động?

   **Rewrite-Retrieve-Read**: model viết lại truy vấn trước khi tìm — chuyển "cách đọc file log trả về gì" thành "parse_log trả về" (dùng đúng từ vựng tài liệu), rồi truy xuất, rồi đọc. Hoạt động vì BM25 khớp *từ khóa* — vấn đề nằm ở khoảng cách từ vựng giữa câu hỏi và tài liệu, không phải ở kho. Với câu hỏi *khó hơn nữa* (câu trả lời phải giống văn bản tài liệu hơn là câu hỏi ngắn), dùng **HyDE**: model giả định câu trả lời trước rồi dùng giả định làm truy vấn.
7. Bốn loại memory (working/episodic/semantic/procedural) — lịch sử hội thoại JSONL thuộc loại nào, và vì sao không thể coi nó là memory hoàn chỉnh?

   JSONL hội thoại là **episodic** — biên bản sự việc đã xảy ra. Không thể coi nó là memory hoàn chỉnh vì: (1) episodic bị compaction cắt/tóm tắt, chi tiết mất vĩnh viễn; (2) nó không chứa *semantic* (fact đã trích xuất, sống sót qua compaction) và *procedural* (quy tắc, quy trình — cần được đưa vào file như `CLAUDE.md/SKILL.md` để mọi turn thấy); (3) để giữ tri thức, cần *trích xuất và cấu trúc riêng* — đúng vai trò của Mem0 (extraction + update) hoặc memory files.

---

## Nguồn tham khảo

- \[1\] Anthropic Engineering — Effective context engineering for AI agents — <https://www.anthropic.com/research/effective-context-engineering-for-ai-agents>
- \[2\] Nelson F. Liu et al. — Lost in the Middle: How Language Models Use Long Contexts — <https://arxiv.org/abs/2307.03172> (TACL 2024)
- \[3\] Microsoft Research — LLMs Get Lost in Multi-Turn Conversation — <https://arxiv.org/abs/2505.06120>
- \[4\] Charles Packer et al. — MemGPT: Towards LLMs as Operating Systems — <https://arxiv.org/abs/2310.08560>
- \[5\] Prateek Chhikara et al. — Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory — <https://arxiv.org/abs/2504.19413>
- \[6\] Drew Breunig — How Contexts Fail (and How to Fix Them) — <https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html>
- \[7\] Anthropic Docs — Compaction overview — <https://platform.claude.com/docs/en/build-with-claude/compaction>
- \[8\] Anthropic Docs — Skill authoring best practices (progressive disclosure) — <https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices>
- \[9\] From BM25 to Corrective RAG: Benchmarking Retrieval Strategies for Text-and-Table Documents — <https://arxiv.org/abs/2604.01733> (2026)
- \[10\] Shi-Qi Yan et al. — CRAG — <https://arxiv.org/abs/2401.15884>; Akari Asai et al. — Self-RAG — <https://arxiv.org/abs/2310.11511>
- \[11\] Anthropic Docs — Prompt caching — <https://platform.claude.com/docs/en/build-with-claude/prompt-caching>