---
title: "Chương 1: Nền tảng AI Agent: Từ AI/ML/Deep Learning đến Agent đầu tiên"
seoTitle: "Chương 1: Nền tảng AI Agent: Từ AI/ML/Deep Learning đến Agent đầu tiên"
seoDescription: "Hãy tưởng tượng bạn thuê được một trợ lý siêu tài năng: đọc nhanh hơn mọi người, viết văn hay, biết ít nhất cả một thư viện. Nhưng có một điều kiện rất lạ…"
datePublished: 2026-12-16T04:30:20.883Z
cuid: cmxpmtqtw000102rr21w1f5fd
slug: chuong-1-nen-tang-ai-agent-tu-ai-ml-deep-learning-den-agent-dau-tien
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5a06e83f-036e-453e-9b01-5965706dd399.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5a06e83f-036e-453e-9b01-5965706dd399.png
tags: artificial-intelligence, machine-learning, deep-learning, llm, ai-agents

---

> **Trong chương này** Bạn sẽ đi từ con số 0: **AI** là gì, **Machine Learning**, **Deep Learning**, **Generative AI** và cuối cùng là **LLM (Large Language Model)** — nguyên liệu của mọi AI agent. Chúng ta sẽ mổ xẻ một lượt gọi model ra tới từng token, tính được tiền, hiểu vì sao model "bịa" (hallucination), và tự tay xây một agent hoàn chỉnh gọi được 2 công cụ bằng Python thuần — không framework, không thư viện agent nào. Agent này là viên gạch nền cho toàn bộ kiến trúc agent harness bạn sẽ xây ở chương 2.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Vẽ và giải thích được chuỗi phân tầng AI ⊃ Machine Learning ⊃ Deep Learning ⊃ Generative AI ⊃ LLM, chỉ ra điểm khác nhau của từng tầng kèm ví dụ.
- Mô tả bằng trực giác bốn khối của pipeline Transformer: tokenization, embeddings, self-attention, dự đoán token kế tiếp.
- Ước tính được số token của một đoạn văn bản, tính được chi phí một lượt gọi API ở ba mức model, và nêu hai giới hạn của context window.
- Phân biệt prompt engineering, agent loop, feedback loop; giải thích nguyên nhân hallucination và nêu 3 cách giảm nó.
- Chạy được một agent hoàn chỉnh (`run_agent_loop`) gọi ít nhất 2 tool bằng Python thuần, và giải thích từng dòng của vòng lặp đó.

## 1.1 Người trợ lý mất trí nhớ — bài toán của cả cuốn sách

Hãy tưởng tượng bạn thuê được một trợ lý siêu tài năng: đọc nhanh hơn mọi người, viết văn hay, biết ít nhất cả một thư viện. Nhưng có một điều kiện rất lạ trong hợp đồng lao động:

- Mỗi sáng tỉnh dậy, anh ta **không nhớ gì** đã xảy ra hôm qua.
- Anh ta **chỉ nhận việc bằng những gì bạn trao trong tay** lúc đó — vài trang giấy, không hơn.
- Mọi thứ anh ta "biết" ngoài việc đó... không chắc là đúng. Anh ta kể rất thuyết phục, nhưng thi thoảng **bịa** chi tiết một cách hoàn hảo.

Bạn có từ chối thuê không? Chưa vội. Thay vào đó hãy hỏi: *với một trợ lý như vậy, mình cần tổ chức công việc ra sao để anh ta làm được việc thật?* Bạn sẽ: viết chỉ dẫn thật rõ, cho anh ta công cụ tra cứu thật (điện thoại, sổ ghi chép), lập quy trình "ra lệnh → anh ta xin dữ liệu → bạn nạp kết quả → anh ta tiếp tục", và luôn kiểm tra thành phẩm.

Câu trả lời cho câu hỏi này chính là toàn bộ ngành **Agent Harness Engineering (kỹ thuật khung vận hành agent)** — nội dung của cả cuốn sách. Và "trợ lý mất trí nhớ" đó là LLM. Trước khi tổ chức công việc cho anh ta, bạn phải hiểu chính xác anh ta vận hành ra sao. Đó là việc của chương này.

## 1.2 Bản đồ AI: AI → ML → Deep Learning → Generative AI → LLM

### 1.2.1 Tại sao cần bản đồ phân tầng

Người mới thường dùng "AI", "ChatGPT", "LLM" thay cho nhau. Điều đó gây hại thực tế khi thiết kế hệ thống: nếu bạn nghĩ "LLM = cơ sở dữ liệu tri thức" bạn sẽ nhồi câu hỏi vào và tin câu trả lời; nếu bạn hiểu LLM là *máy dự đoán token* (giải thích ở mục 1.3) bạn sẽ thiết kế hoàn toàn khác — gắn nó với dữ liệu thật và công cụ thật. Phân tầng sau đây là bản đồ định hướng cho cả cuốn sách.

**Phép so sánh:** giống như "Giao thông ⊃ Ô tô ⊃ Xe ô tô điện ⊃ Xe điện tự lái" — mỗi tầng là tập con của tầng trên, nhỏ hơn nhưng cụ thể hơn. Xe điện tự lái *là* ô tô điện, nhưng ô tô điện không phải tự lái được.

![Hình 1.1: Phân tầng AI — mỗi tầng là tập con của tầng trên, kèm ví dụ công nghệ đại diện và điều gì nằm ngoài từng tầng. Sơ đồ khái niệm dựa trên phân loại trong tài liệu Hugging Face LLM Course.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5a06e83f-036e-453e-9b01-5965706dd399.png align="center")

| Tầng | Định nghĩa ngắn | Ví dụ | Cái gì nằm NGOÀI tầng này |
| --- | --- | --- | --- |
| **AI** (Artificial Intelligence — trí tuệ nhân tạo) | Máy thực hiện nhiệm vụ đòi hỏi trí tuệ con người: nhận diện, suy luận, ngôn ngữ <sup>[8]</sup> | Cờ vua viết quy tắc tay, lọc thư rác theo luật cứng | Tất cả phần mềm thông thường (tính lương, CRUD — bốn thao tác tạo, đọc, sửa, xóa dữ liệu cơ bản) — không cần "trí tuệ" |
| **Machine Learning** (học máy) | Học quy luật từ dữ liệu thay vì được lập trình quy tắc tường minh <sup>[8]</sup> | Dự đoán giá nhà, hệ thống gợi ý, lọc thư rác học từ dữ liệu | Cờ vua quy tắc tay: có "thông minh" nhưng không học từ dữ liệu |
| **Deep Learning** (học sâu) | ML dùng mạng nơ-ron nhiều lớp; mỗi lớp biến đổi biểu diễn (representation) của dữ liệu <sup>[8]</sup> | Nhận diện ảnh, nhận dạng giọng nói | Cây quyết định, hồi quy tuyến tính: học từ dữ liệu nhưng không phải mạng nơ-ron sâu |
| **Generative AI** (AI sinh) | Deep Learning học phân phối của dữ liệu rồi **sinh ra** nội dung mới (văn bản, ảnh, âm thanh) thay vì chỉ phân loại <sup>[8]</sup> | Sinh ảnh (Midjourney), sinh nhạc, chatbot | Máy phân loại ảnh "mèo/chó": học sâu nhưng chỉ gán nhãn, không sinh nội dung |
| **LLM** (Large Language Model — mô hình ngôn ngữ lớn) | Generative AI huấn luyện trên kho văn bản khổng lồ, dự đoán token kế tiếp <sup>[8]</sup> | Claude, GPT-4 <sup>[7]</sup>, Gemini | Model sinh ảnh, model sinh nhạc: GenAI nhưng không phải ngôn ngữ |

> **Định nghĩa LLM (Large Language Model)** là mô hình deep learning được huấn luyện trên lượng văn bản khổng lồ với mục tiêu duy nhất: **dự đoán token kế tiếp** trong một chuỗi. Mọi khả năng khác — viết code, dịch thuật, suy luận — đều là hệ quả của mục tiêu tưởng như tầm thường này.

### 1.2.2 Ba cách máy học (trực giác)

Bên trong tầng Machine Learning có ba kiểu học, bạn chỉ cần trực giác lúc này:

- **Học có giám sát (supervised learning)**: cho máy xem hàng nghìn ví dụ *kèm đáp án* ("ảnh này là mèo", "email này là rác") — như học với gia sư có đáp án sẵn.
- **Học không giám sát (unsupervised learning)**: cho máy dữ liệu không nhãn, tự tìm cấu trúc ("nhóm khách hàng này giống nhau") — như tự phân loại hồ sơ mà không có hướng dẫn.
- **Học tăng cường (reinforcement learning)**: máy tự hành động, nhận **thưởng/phạt**, học cách hành động tốt hơn — như luyện xe đạp: ngã là phạt, đi được là thưởng. Kiểu học này sẽ quay lại quan trọng ở mục reasoning (mục 1.6.1).

### 1.2.3 LLM không phải cơ sở dữ liệu tri thức

Đây là điểm phân biệt quan trọng nhất của cả mục này. LLM **không lưu** các mẩu tri thức như bảng trong database để "tra". Nó lưu **quy luật thống kê** của ngôn ngữ: cho chuỗi trước, token nào thường đến sau. Điều này giải thích cùng lúc ba hiện tượng bạn sẽ gặp suốt sự nghiệp:

1. Model trả lời sai lịch sử, số liệu — vì nó không "tra", nó "đoán từ quy luật".
2. Model giỏi cả những việc không ai dạy tường minh (viết thơ, làm toán) — vì quy luật ngôn ngữ chứa cả logic lẫn phong cách.
3. Model cập nhật kiến thức mới chỉ khi bạn **cho nó trong context** — vì thứ duy nhất nó nhìn thấy là chuỗi bạn gửi vào.

> **Cách nhớ** LLM là **người đọc cuốn sổ bồi đắp hành nghề**, không phải **người cầm cuốn sổ**. Người đọc sổ nhớ được *quy luật* của nghề; muốn dữ liệu hôm nay, bạn phải đưa giấy vào tay họ.

## 1.3 Transformer bằng trực giác: token, embedding, attention

**Transformer (bộ biến đổi)** là kiến trúc mạng nơ-ron mà mọi LLM hiện đại đều dựa trên, ra đời trong bài báo "Attention Is All You Need" của Vaswani và cộng sự năm 2017 <sup>[5]</sup>. Một lượt xử lý văn bản của Transformer gồm 4 bước. Ta đi từng bước, mỗi bước trả lời câu hỏi *tại sao nó tồn tại*.

### 1.3.1 Tokenization: máy không đọc chữ, máy đọc số

**Vì sao tồn tại:** mạng nơ-ron chỉ làm toán trên số. Chữ, tiếng Việt, emoji — tất cả phải biến thành số trước khi model nhìn thấy được.

**Giải quyết vấn đề gì:** trước Transformer, người ta chia văn bản theo từ — nhưng gặp từ mới ("supercalifragilistic") là bế tắc, và tiếng Việt/Trung/Phần Lan có hàng trăm nghìn biến thể từ. Giải pháp: chia văn bản thành các **token** — các mảnh rời *giữa từ* lẫn *trong từ* — bằng thuật toán nén văn bản phổ biến **BPE (Byte-Pair Encoding — mã hóa ghép cặp byte)**: khởi đầu từ các ký tự đơn, lặp đi lặp lại gộp cặp ký hiệu xuất hiện thường xuyên nhất thành một ký hiệu mới <sup>[8]</sup>. Kết quả là một bộ từ vựng cố định (GPT-2 có khoảng 50.000 token <sup>[8]</sup>; các model hiện đại vào khoảng 100.000–200.000). Từ quen ("xin chào") thành 1–2 token; từ lạ bị cắt thành nhiều mảnh nhỏ; và vì có fallback xuống mức byte, tokenizer **không bao giờ** gặp ký tự nào nó không xử được.

**Hoạt động nội bộ:** bước đầu tiên của pipeline là bảng tra cứu: mỗi token ID → một hàng trong bảng embedding (mục 1.3.2). Bộ từ vựng cố định nghĩa là kích thước bảng cố định — không thể thêm từ mới mà không huấn luyện lại.

**Khi nào bạn cần quan tâm:** ngay lập tức — vì token là **đơn vị tính tiền** và **đơn vị đo bộ nhớ**. Một token không phải một từ: tiếng Anh trung bình ~1,3 token/từ; tiếng Việt với dấu thường tốn hơn một chút <sup>[4]</sup>.

> **Ví dụ 1.1: Đếm token cho một prompt thật và tính tiền** Bạn có một prompt gồm: system prompt 1.200 từ, lịch sử hội thoại 2.500 từ, câu hỏi mới 300 từ — tổng 4.000 từ tiếng Anh.
>
> 1. Ước tính token: 4.000 từ × 1,3 ≈ **5.200 token**.
> 2. Chi phí input với Claude Sonnet 4 (3 USD/một triệu token input, 15 USD/một triệu token output <sup>[4][9]</sup>): 5.200 / 1.000.000 × 3 = **0,0156 USD** ≈ 1,6 cent một lượt.
> 3. Nếu agent chạy 20 vòng như vậy mỗi giờ, 8 giờ/ngày (160 lượt/ngày): 160 × 0,0156 ≈ **2,50 USD/ngày** chỉ cho input của model này.
> 4. Đổi sang Claude Haiku 3.5 (0,80 USD/MTok input <sup>[4][9]</sup>): cùng khối lượng ~0,00416 USD/lượt, ~0,67 USD/ngày — **rẻ hơn gần 4 lần**. Bài học đầu tiên của agent engineering: *chọn model theo task, không chọn model theo thương hiệu.*

![Hình 1.2: Tương quan độ dài văn bản ↔ số token ↔ chi phí input ở ba mức model. Đường liền là số token (ước tính 1,3 token/từ tiếng Anh), đường đứt là chi phí một lượt gọi. Đơn giá tham khảo theo bảng giá Claude trong tài liệu Anthropic. Mọi mốc là ước tính minh họa.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ae572e82-740f-4b23-a80d-16c14a29f2ce.png align="center")

### 1.3.2 Embedding: tọa độ của ý nghĩa

**Vì sao tồn tại:** con số token ID (ví dụ "chó" = 4.512) thuần túy không mang ngữ nghĩa — ID 4.512 và 4.513 ("mèo") không hề "gần nhau" về nghĩa. Model cần một biểu diễn mà *các từ gần nghĩa nằm gần nhau*.

**Giải quyết vấn đề gì:** mỗi token được ánh xạ thành một **embedding** — vector số thực (dãy số) có 768 đến hơn 12.000 chiều <sup>[8]</sup>. Trong không gian này, "chó" và "mèo" nằm gần nhau; "chó" và "cấu trúc pháp lý" nằm xa nhau. Hình dung: **bản đồ thành phố của ý nghĩa** — mỗi từ một căn nhà, từ đồng nghĩa ở hai căn kế nhau.

**Hoạt động nội bộ:** embedding không do người thiết kế tay — nó được **học** trong quá trình huấn luyện: từ nào thường xuất hiện trong ngữ cảnh giống nhau sẽ bị đẩy gần nhau. Sau lớp embedding, các Transformer block liên tục **biến đổi** vector này, từ "nghĩa từ vựng" dần thành "nghĩa trong ngữ cảnh câu".

### 1.3.3 Self-attention: mỗi token "lắng nghe" các token khác

**Vì sao tồn tại:** trong câu "Con mèo đuổi con chuột vì nó đói", chữ "nó" chỉ mèo hay chuột? Để hiểu, mỗi token cần "nhìn" **tất cả** token khác trong context và tự quyết định cái nào quan trọng cho mình.

**Giải quyết vấn đề gì:** các kiến trúc cũ (RNN) đọc tuần tự, nên quên dần phần đầu của văn bản dài. Self-attention cho phép **mọi token nhìn thẳng mọi token khác trong một bước** — đây là phát kiến cốt lõi của bài báo 2017, đúng như tên gọi "Attention Is All You Need" <sup>[5]</sup>.

**Hoạt động nội bộ — công thức attention:**

$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

Đọc thành lời: "Nhân truy vấn với khoá để chấm điểm mức liên quan, chuẩn hóa bằng softmax thành tỷ lệ quan tâm, rồi trộn nội dung theo tỷ lệ đó." Giải thích từng ký hiệu:

- $Q$ (query — truy vấn): "token này muốn biết gì?" — vector của token đang xử lý.
- $K$ (key — khoá): "mỗi token khác có gì để khớp với truy vấn đó?"
- $V$ (value — giá trị): "nội dung của mỗi token, sẽ bị trộn lại theo mức liên quan."
- $QK^T$: chấm điểm mọi cặp (truy vấn, khoá) — ma trận mức liên quan.
- $\sqrt{d_k}$: chia cho căn bậc hai của số chiều $d_k$ của vector khoá. **Vì sao:** khi mỗi vector có nhiều chiều ($d_k$ lớn), tích vô hướng $QK^T$ (tổng của $d_k$ phép nhân) tự nhiên có phương sai và độ lớn tăng mạnh, đẩy hàm softmax vào vùng phẳng/bão hòa khiến mô hình khó học tiếp — chia cho $\sqrt{d_k}$ giúp giữ các điểm số trong dải cân bằng.
- softmax: biến dãy điểm thành phân phối xác suất (tổng = 1) — "tỷ lệ quan tâm".

Thực tế mỗi Transformer block chạy **nhiều attention song song** (multi-head), mỗi "đầu" chuyên theo một loại quan hệ: đầu này theo cú pháp, đầu kia theo quan hệ đại từ — danh từ (từ "nó" chỉ ai), đầu nữa theo nghĩa. Mô hình hiện đại xếp hàng chục block như vậy chồng lên nhau <sup>[5]</sup>.

### 1.3.4 Output distribution và temperature: máy đếm xác suất

Sau các block, model cho ra **phân phối xác suất trên toàn bộ từ vựng** cho token kế: "token tiếp theo có 34% là 'một', 12% là 'cái', 7% là 'trong'…". Model *sinh* văn bản bằng cách rút mẫu (sampling) từ phân phối này, rồi lặp lại. **Temperature (nhiệt độ, ký hiệu $T$)** điều chỉnh cách rút mẫu — công thức:

$$p_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$$

Đọc thành lời: "lấy điểm số $z_i$ của mỗi token chia cho nhiệt độ $T$, rồi chuẩn hóa thành xác suất." Giải thích:

- $z_i$: điểm thô model gán cho token thứ $i$ (logit).
- $T$ nhỏ (tiến về 0): chênh lệch điểm được **khuếch đại** → model gần như luôn chọn token điểm cao nhất (greedy) — dẫn chuyện theo kịch bản.
- $T = 1$: giữ nguyên phân phối model học được — sáng tạo vừa phải.
- $T$ lớn hơn 1: phân phối bị **làm phẳng** → token ít chắc chắn cũng có cơ hội — dẫn chuyện tự do hơn.

> **Hiểu lầm phổ biến** Temperature là **núm chỉnh độ ngẫu nhiên**, không phải **nút sửa sai**. Hạ về 0 không xoá được hallucination (mục 1.6.2) — phân phối model học được vẫn gán xác suất cho phát biểu sai; T=0 chỉ khiến model chọn cùng một câu sai mỗi lần chạy. Nhiệm vụ có đáp án duy nhất (trích xuất JSON từ hóa đơn): dùng T=0. Nhiệm vụ cần đa dạng (tiêu đề marketing A/B): T≈0,8–1,0.

## 1.4 LLM inference và context window

### 1.4.1 Tự hồi quy: sinh từng token một

**Inference (suy luận)** là giai đoạn chạy model để sinh output (đối lập training — giai đoạn học). LLM inference mang tính **tự hồi quy (autoregressive)**: sinh **một token một bước**, mỗi bước dựa trên toàn bộ chuỗi đã sinh trước đó <sup>[5]</sup>. "Câu trả lời" bạn nhận được thực ra là hàng trăm lần gọi nội bộ: dự đoán → nối vào chuỗi → dự đoán tiếp.

**Hệ quả kỹ thuật quan trọng:** lỗi tích luỹ. Token thứ 50 sai lệch nhẹ sẽ nằm trong ngữ cảnh của token 51, 52… Model rất giỏi "cứu vớt" câu văn hợp lý, nên lỗi nhỏ thường bị phủ bằng lời giải thích thêm — đây là một trong những nguyên nhân hallucination ở chuỗi dài.

**KV cache:** bạn có thể nghĩ mỗi bước phải tính lại toàn bộ chuỗi từ đầu (tốn $O(n^2)$). Thực tế server lưu **KV cache** — tensor Key và Value của mọi token đã xử lý ở mọi layer — để mỗi bước chỉ tính cho token mới, giảm về $O(n)$ <sup>[4]</sup>. **Phép so sánh:** phiên dịch viên ghi chú từng câu đã nghe thay vì nghe lại cả cuộc họp từ đầu mỗi lần. KV cache giúp server, không giúp bạn: API vẫn là **stateless** — bạn phải gửi lại toàn bộ hội thoại mỗi lượt (mục 1.4.3).

### 1.4.2 Context window: bàn làm việc hữu hạn

> **Định nghĩaContext window (cửa sổ ngữ cảnh)** là số token tối đa **một request** có thể chứa — tính cả prompt lẫn output. Đây là "bộ nhớ làm việc" của model trong một lượt gọi <sup>[1][4]</sup>.

**Vì sao tồn tại:** cơ chế self-attention cho mọi token nhìn mọi token khác → số cặp attention tăng bình phương theo độ dài → bộ nhớ và thời gian tăng theo. Window là giới hạn kỹ thuật của trao đổi này.

**Trực giác:** context window là **bàn làm việc hữu hạn**. Model chỉ thấy những gì đang đặt trên bàn. Thứ gì quá dài phải được tóm tắt hoặc xếp vào ngăn kéo — và thiết kế ngăn kéo đó là cả một ngành (Context Engineering, chương 3).

**Tốc độ tăng trưởng:** năm 2019 GPT-2 có ~1.000 token; năm 2023 GPT-4 ra mắt với 32.000 <sup>[12]</sup>; năm 2024 Gemini 1.5 Pro đạt 1 triệu, các model thế hệ 2024–2026 phổ biến ở mức 1 triệu và có model đạt tới 10 triệu token <sup>[10][11]</sup>. Tức là **~10.000 lần trong khoảng 7 năm** — nhưng, như tiếp theo, window lớn không đồng nghĩa bộ nhớ hữu dụng lớn.

![Hình 1.3: Chất lượng trả lời theo vị trí của thông tin trong context — pattern chữ U đặc trưng của hiện tượng "lạc ở giữa" (lost in the middle). Biểu đồ minh họa theo xu hướng của nghiên cứu Liu et al. 2023.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7ee2c2de-1d2a-4d62-bd7d-2b0bc81dfa48.png align="center")

### 1.4.3 Ba cạm bẫy của context window

1. **"Lạc ở giữa" (lost in the middle):** nghiên cứu Liu et al. 2023 cho thấy model trả lời chính xác nhất khi thông tin nằm ở **đầu hoặc cuối** context, và bỏ sót nhiều nhất khi nó nằm ở **giữa** — bất kể window có bao nhiêu token <sup>[14]</sup>. Window 200K không có nghĩa là 200K token đều được dùng chất lượng như nhau. Giới hạn kỹ thuật ≠ bộ nhớ hữu dụng. Đây là tiền đề trực tiếp của context engineering bạn sẽ học ở chương 3.
2. **Chi phí tăng tuyến tính với chiều dài lịch sử:** mỗi lượt gọi phải gửi lại **toàn bộ** hội thoại (API stateless). Lịch sử càng dài, mỗi vòng sau càng đắt.
3. **Định nghĩa tool cũng chiếm chỗ:** khai báo tool trong request được tính như input token <sup>[2]</sup> — mục 1.5.2–1.5.3 sẽ thấy rõ.

> **Ví dụ 1.2: Tích lũy context làm chi phí phình ra như thế nào** Agent của bạn dùng 1 tool `get_weather` (khai báo ~150 token). Vòng lặp gồm 1 user prompt 500 token và 3 lượt model, mỗi lượt model trả về một tool call (~50 token) và nhận một tool_result 100 token.
>
> | Lượt | Context gửi đi | Ghi chú |
> | --- | --- | --- |
> | 1 | 500 + 150 = **650** | prompt + khai báo tool |
> | 2 | 650 + 50 + 100 = **800** | \+ tool_use + tool_result của lượt 1 |
> | 3 | 800 + 50 + 100 = **950** | lịch sử chỉ tăng, không bao giờ giảm |
>
> Tổng token input phải tính tiền: 650 + 800 + 950 = **2.400 token**. Với Claude Sonnet 4 (3 USD/MTok input <sup>[4][9]</sup>): ≈ **0,0072 USD** chỉ cho input của 3 vòng — và dư địa context còn lại trừ đi 950 token sau vòng 3. Chìa khoá: **context tích lũy nhân chi phí theo số vòng** — vòng agent càng nhiều, chi phí càng lệch khỏi trực giác "3 lượt = 3 × 650".

## 1.5 Structured output và tool calling

### 1.5.1 Structured output: ép model trả JSON đúng schema

**Vì sao tồn tại:** chương trình gọi model cần **dữ liệu có cấu trúc** để xử lý tiếp. Nhưng model sinh văn xuôi — và văn xuôi phải được parse, parse là nơi nảy sinh lỗi.

**Giải quyết vấn đề gì:** **JSON Schema** là cách mô tả cấu trúc dữ liệu ("object có 2 trường: `city` là string, `temp_c` là number"). **Structured output** là chế độ API nơi nhà cung cấp dùng **constrained decoding** (giải mã bị ràng buộc) — chặn từng token model được phép sinh tại mỗi bước — để **đảm bảo** output khớp schema, thay vì chỉ *nhờ* model trong prompt <sup>[3]</sup>. Phân biệt quan trọng:

- **Prompt-only** ("hãy trả JSON nhé…"): best-effort, vẫn thỉnh thoảng sai — dùng khi "thường xuyên đúng" là đủ <sup>[13]</sup>.
- **Native structured output** (tham số API riêng): đảm bảo schema — dùng khi hệ thống phía sau bắt buộc đúng <sup>[3][13]</sup>.

Lưu ý thực tế: schema dùng feature JSON Schema mà nhà cung cấp chưa hỗ trợ sẽ bị từ chối — luôn kiểm tra danh sách feature trong tài liệu của nhà cung cấp <sup>[3]</sup>.

### 1.5.2 Tool calling: model phát lệnh, không thi hành

**Vì sao tồn tại:** LLM dừng ở mốc cắt tri thức (knowledge cutoff — thời điểm dữ liệu huấn luyện kết thúc): không tra được dữ liệu hôm nay, không chạy được code, không đọc được file của bạn, không nhớ giữa hai request, và không chắc chắn về điều nó "biết". **Tool calling (gọi công cụ / function calling)** cho model **phát lệnh** để phần mềm của bạn làm những việc đó.

**Giải quyết vấn đề gì:** thay vì *cố nhớ* (và dễ bịa), model *xin dữ liệu thật*. Thay vì *suy đoán* kết quả tính toán, model *yêu cầu* chạy thật rồi đọc kết quả.

**Hoạt động nội bộ — điểm quan trọng nhất của chương này:**

> **Model không bao giờ tự chạy tool.** Khi model muốn dùng công cụ, nó không thực thi gì cả — nó chỉ trả về một khối có cấu trúc: *"hãy gọi hàm X với tham số Y"*. Việc chạy hàm là 100% trách nhiệm của **code client của bạn** — phần mềm gọi API. Model dừng lại, chờ; bạn chạy; bạn gửi kết quả về; model tiếp tục <sup>[1][2]</sup>.

**Phép so sánh:** model là **nhà quản lý phát lệnh**, không phải người thi hành — như chủ nhà ra yêu cầu cho trợ lý; trợ lý (code của bạn) làm và báo lại. Quy tắc thực hành: nếu bạn đang viết regex để trích "quyết định" khỏi văn xuôi của model, thì quyết định đó lẽ ra phải là một tool call <sup>[1]</sup>.

**Vòng lặp tool ở lớp API (Anthropic Messages API)** <sup>[1]</sup>:

1. Request chứa `model`, `max_tokens`, `messages` (role `user`/`assistant`), và `tools` — mỗi tool có `name`, `description`, `input_schema` (JSON Schema).
2. Model muốn gọi tool → response có `stop_reason: "tool_use"` và trong `content` có block `{type: "tool_use", id, name, input}`.
3. App của bạn thực thi tool, đóng gói kết quả thành `{type: "tool_result", tool_use_id, content}` trong **một user message** tiếp theo.
4. Gửi lại **toàn bộ hội thoại** + `tools`.
5. Lặp `while stop_reason == "tool_use"`; thoát khi `stop_reason` là `end_turn` (xong việc), `max_tokens`, `stop_sequence`, `refusal` hoặc `pause_turn` <sup>[1]</sup>.

Một response có thể chứa **nhiều** `tool_use` block (parallel tool calls) — bạn phải chạy cả các tool và gửi về **một** message chứa đủ các `tool_result` với `tool_use_id` tương ứng; thiếu block nào, request tiếp theo sẽ lỗi validation <sup>[1]</sup>.

### 1.5.3 So sánh cách các nhà cung cấp đặt tên

| Nhà cung cấp | Tên khái niệm | Định dạng tool call | Điểm lưu ý |
| --- | --- | --- | --- |
| Anthropic (Claude) | Tool use | Block `tool_use` / `tool_result` trong `content`; điều khiển vòng bằng `stop_reason` <sup>[1]</sup> | `tool_result` nằm trong một user message; nhiều block trong 1 response phải trả đủ `tool_use_id` |
| OpenAI (GPT) | Function calling | Item `function_call` với `call_id`; gửi về `function_call_output` dạng string <sup>[2]</sup> | Khuyến nghị `strict: true` (schema thêm `additionalProperties: false`, mọi field nằm trong `required`); hàm không trả gì vẫn gửi chuỗi `"success"` |
| Cả hai | `tool_choice` | `auto` / `required` / ép một hàm cụ thể / `none` | Định nghĩa tool **tính vào context window và bị tính tiền như input token** <sup>[2]</sup>; nên bắt đầu ≤ ~20 tool, dùng tool nạp trễ khi nhiều hơn |

Bản chất vòng lặp **giống hệt nhau** ở hai nhà cung cấp: model phát lệnh có cấu trúc → app chạy → app nạp kết quả → lặp. Chỉ tên trường và điều khiển dừng khác nhau. Học tốt một cái là đọc hiểu cái kia trong 10 phút.

## 1.6 Reasoning, hallucination và agent loop đầu tiên

### 1.6.1 Chain-of-thought: khi nào nên để model "nghĩ"

**Chain-of-thought (chuỗi suy nghĩ)** là việc model sinh ra các bước suy luận bằng lời trước khi đưa đáp án. **Reasoning model** (model suy luận) — như các dòng o-series của OpenAI hay model có chế độ "thinking" — được huấn luyện bằng reinforcement learning với phần thưởng kiểm chứng được (đáp án toán/code đúng hay sai là đo được), nên nó tự sinh chuỗi suy nghĩ dài, và **lượng tính toán lúc suy luận (test-time compute) tăng theo độ khó của bài**. Khác biệt với chat model thường:

| Tiêu chí | Chat model | Reasoning model |
| --- | --- | --- |
| Output | Trả lời trực tiếp | Chuỗi suy nghĩ dài trước câu trả lời |
| Huấn luyện | Học có giám sát + phản hồi con người | RL với phần thưởng kiểm chứng được (toán, code) |
| Chi phí/thời gian | Cố định trên mỗi token | Test-time compute tăng theo độ khó |
| Nên dùng khi | Hỏi–đáp, tóm tắt, trích xuất, routing | Bài nhiều bước, lập luận phức tạp |

**Quyết định của agent engineer:** dùng reasoning model cho mọi task là lãng phí — classification/routing dùng model nhỏ (như Claude Haiku 3.5 ở mức 0,80 USD/MTok input <sup>[4][9]</sup>); reasoning tokens vẫn được tính billing, cần cân bằng giữa "suy nghĩ kỹ" và chi phí/độ trễ.

### 1.6.2 Hallucination: thuộc tính, không phải bug

**Hallucination (ảo giác)** là output trôi chảy, tự tin, nhưng không đúng ngữ cảnh được cung cấp (intrinsic) hay không đúng sự thật (extrinsic) <sup>[7]</sup>.

**Tại sao nó sinh ra — nguyên nhân sâu nhất:** mục tiêu huấn luyện của LLM là dự đoán token *hợp lý nhất về mặt thống kê*. "Hợp lý" và "đúng sự thật" trùng nhau phần lớn thời gian — đó là lý do model hữu ích — nhưng **không trùng nhau hoàn toàn**. Model **không có trạng thái "tôi không biết"**: với câu hỏi ngoài khả năng, phân phối của nó vẫn gán xác suất cao cho một câu trả lời trông rất đáng tin. Giống **người kể chuyện giỏi bịa chi tiết rất hợp lý** — hợp lý ≠ đúng.

**Ba cách giảm hallucination (đều không triệt tiêu hoàn toàn):**

1. **Grounding (neo vào dữ liệu thật):** cho model dữ liệu/tool thật để tra — câu trả lời dựa trên đoạn văn bạn cung cấp thay vì "trí nhớ" thống kê. Tool calling và RAG (chương 3) là hai hình thức grounding.
2. **Cho phép trả lời "không chắc":** thiết kế trong prompt/tool một lối thoát ("nếu không tìm thấy trong dữ liệu, hãy nói vậy") — chống lại xu hướng mặc định "đoán cho có".
3. **Verify (kiểm chứng độc lập):** đánh giá đầu ra bằng eval định kỳ (chương 8), hoặc thêm một bước kiểm tra thứ hai trong vòng agent.

> **Hiểu lầm phổ biến** "Hạ temperature về 0 là hết hallucination." Sai — temperature chỉ chỉnh độ ngẫu nhiên của sampling, phân phối sai vẫn ở nguyên đó. Sai số tần suất thấp vẫn xảy ra ở T=0.

### 1.6.3 Agent loop: gather → act → verify

**Agent (tác tử)** là một hệ thống nơi LLM **tự quyết định** gọi công cụ nào, theo thứ tự nào, và khi nào dừng — khác chatbot một lượt hỏi–đáp. **Agent loop (vòng lặp agent)** là cấu trúc vận hành của nó, bản chất là vòng lặp tool calling ở mục 1.5.2, mở rộng thành ba pha:

- **Gather (thu thập):** quyết định cần biết gì → gọi tool lấy dữ liệu.
- **Act (hành động):** dùng dữ liệu đã có → thực hiện bước tiếp theo (gọi tool khác, tính toán, sinh kết quả).
- **Verify (kiểm chứng):** so kết quả với yêu cầu; thiếu thì quay lại Gather.

**Feedback loop (vòng phản hồi)** là nguyên lý bao trùm: **kết quả thực thi quay lại làm ngữ cảnh** của lượt model kế tiếp. Điều này giải thích vì sao agent mạnh hơn một prompt lớn: mỗi vòng, model nhận dữ liệu **mới** từ thế giới thật, chứ không phải đoán mò trong đầu. Lịch sử ReAct: Yao et al. (2022) đặt tên pattern này **ReAct** — Reason (suy nghĩ) → Act (hành động) → Observation (quan sát) — xen kẽ trong trace, giúp giảm hallucination vì suy luận được neo vào quan sát thực <sup>[6]</sup>. Lưu ý: ReAct là **pattern trong paper**, không phải framework cần cài — tool calling API hiện đại đã hiện thực cùng cơ chế <sup>[1][6]</sup>.

![Agent thu thập ngữ cảnh, gọi công cụ và xác minh kết quả trước khi trả lời.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/305c4000-c6aa-413f-8d4e-77b78fc2d6a3.png align="center")

*Sơ đồ vòng lặp agent: đường màu vàng là "app thực thi tool" — khối duy nhất model không tự làm được; đường đứt thể hiện nhiều tool call trong một response. Dựa trên mô tả agentic loop trong tài liệu Anthropic <sup>[1]</sup> và pattern ReAct <sup>[6]</sup>.*

## 1.7 Xây agent đầu tiên không framework (Python thuần)

Giờ đến phần thực hành quan trọng nhất: **xây agent hoàn chỉnh bằng Python thuần** — chỉ HTTP client + JSON, không framework. Lý do không dùng framework ngay: bạn cần nhìn thấy vòng lặp bằng xương bằng thịt trước khi framework che nó đi. Mọi framework agent (chương 2 trở đi) đều là sự trang trí quanh vòng lặp này.

Agent mẫu: **trợ lý hỏi thời tiết** với 2 tool — `get_weather` (dữ liệu thời tiết giả lập) và `convert_unit` (đổi độ C sang độ F). Câu hỏi phức hợp: *"Thời tiết Hà Nội hiện tại là bao nhiêu độ C, quy đổi sang độ F là bao nhiêu, và có nên mang ô không?"* — agent phải gọi `get_weather`, rồi **tự quyết định** có cần `convert_unit` hay không (khi người dùng hỏi cả hai đơn vị).

```python
# agent.py — agent hỏi-thời-tiết, Python thuần, không framework.
# Đặt ANTHROPIC_API_KEY và ANTHROPIC_MODEL trong môi trường trước khi chạy.
import json
import os
import urllib.error
import urllib.request

API_URL = "https://api.anthropic.com/v1/messages"
HEADERS = {
    "x-api-key": os.environ["ANTHROPIC_API_KEY"],
    "anthropic-version": "2023-06-01",
    "content-type": "application/json",
}
MODEL = os.environ["ANTHROPIC_MODEL"]
MAX_TURNS = 8          # chặn vòng lặp vô hạn: tối đa 8 lượt model


# ---------- Bước 1: Định nghĩa tool — mỗi tool = tên + mô tả + JSON Schema ----------

TOOLS = [
    {
        "name": "get_weather",
        "description": "Lấy thời tiết hiện tại của một thành phố. Trả về tên thành phố, nhiệt độ (độ C) và tình trạng trời.",
        "input_schema": {
            "type": "object",
            "properties": {"city": {"type": "string", "description": "Tên thành phố, ví dụ 'Hà Nội'"}},
            "required": ["city"],
        },
    },
    {
        "name": "convert_unit",
        "description": "Đổi đơn vị nhiệt độ. Hỗ trợ: c_to_f (độ C sang độ F).",
        "input_schema": {
            "type": "object",
            "properties": {
                "value": {"type": "number"},
                "conversion": {"type": "string", "enum": ["c_to_f"]},
            },
            "required": ["value", "conversion"],
        },
    },
]


# ---------- Bước 2: Thân thi hành tool — code THẬT chạy phía app, model không tự chạy ----------

def execute_tool(name: str, args: dict) -> str:
    """Chạy tool theo tên, trả kết quả dạng chuỗi (sẽ được nạp vào tool_result)."""
    try:
        if name == "get_weather":
            # Thay bằng API thời tiết thật (Open-Meteo...) trong môi trường thật.
            data = {"city": args["city"], "temp_c": 28.4, "condition": "Có mây, khả năng mưa 35%"}
            return json.dumps(data, ensure_ascii=False)
        if name == "convert_unit":
            if args["conversion"] != "c_to_f":
                return json.dumps({"error": f"chưa hỗ trợ phép đổi {args['conversion']}"})
            return json.dumps({"fahrenheit": round(args["value"] * 9 / 5 + 32, 1)})
        return json.dumps({"error": f"tool không tồn tại: {name}"})
    except Exception as e:                       # tool chết → trả lỗi CÓ CẤU TRÚC, không crash
        return json.dumps({"error": f"lỗi khi chạy {name}: {e}"})


# ---------- Bước 3: Gọi model — một hàm request thuần HTTP có xử lý lỗi ----------

def call_model(messages: list) -> dict:
    body = {
        "model": MODEL,
        "max_tokens": 1024,                       # bắt buộc với Messages API
        "system": "Bạn là trợ lý thời tiết. Trả lời ngắn gọn, dùng tiếng Việt.",
        "messages": messages,
        "tools": TOOLS,                           # khai báo tool TÍNH vào context (xem mục 1.4.3)
    }
    req = urllib.request.Request(API_URL, json.dumps(body).encode(), HEADERS, method="POST")
    try:
        with urllib.request.urlopen(req, timeout=60) as resp:
            return json.loads(resp.read().decode("utf-8"))
    except urllib.error.HTTPError as e:
        detail = e.read().decode("utf-8", errors="replace")
        raise RuntimeError(f"Lỗi HTTP {e.code} từ API: {detail}") from e
    except urllib.error.URLError as e:
        raise RuntimeError(f"Lỗi kết nối mạng tới API: {e.reason}") from e
    except json.JSONDecodeError as e:
        raise RuntimeError(f"API trả về JSON không hợp lệ: {e}") from e


# ---------- Bước 4: AGENT LOOP — trái tim của mọi agent ----------

def run_agent_loop(user_prompt: str) -> str:
    messages = [{"role": "user", "content": user_prompt}]

    for turn in range(MAX_TURNS):                 # chống vòng lặp vô hạn
        try:
            response = call_model(messages)
        except RuntimeError as e:
            return f"[dừng sớm do lỗi API] {e}"

        stop = response["stop_reason"]

        if stop == "end_turn":                    # điều kiện dừng CHÍNH: model xong việc
            return "".join(b.get("text", "") for b in response["content"])
        if stop != "tool_use":                    # max_tokens / refusal / ... → thoát an toàn
            return f"[dừng sớm: stop_reason={stop}] " + \
                   "".join(b.get("text", "") for b in response["content"])

        # Model phát lệnh → APP chạy tool (model không tự chạy!)
        tool_results = []
        for block in response["content"]:
            if block["type"] == "tool_use":
                result = execute_tool(block["name"], block["input"])
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block["id"],   # ghép kết quả về đúng lệnh phát ra
                    "content": result,
                    "is_error": "error" in json.loads(result),
                })

        # Gửi lại TOÀN BỘ hội thoại: history cũ + response model + tool_result (1 user message)
        messages.append({"role": "assistant", "content": response["content"]})
        messages.append({"role": "user", "content": tool_results})

    return "[dừng: chạm MAX_TURNS — có thể agent đang lặp vô hạn]"


# ---------- Chạy ----------
if __name__ == "__main__":
    print(run_agent_loop(
        "Thời tiết Hà Nội hiện tại là bao nhiêu độ C, quy đổi sang độ F là bao nhiêu, và có nên mang ô không?"
    ))
```

Trước khi chạy, chọn ID model còn hoạt động trong tài khoản và đặt biến `ANTHROPIC_MODEL`. Kiểm tra [lịch ngừng hỗ trợ của Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations) nếu gặp lỗi model. Giữ khóa API ngoài mã nguồn. Để thử ngoại tuyến, thay `call_model` bằng hàm lần lượt trả hai phản hồi `tool_use` rồi một phản hồi `end_turn`. Kiểm tra mỗi `tool_result` mang đúng ID và đánh dấu `is_error` khi thiếu tham số.

Kết quả chạy (mã hoá bản ghi luồng, giá trị tool là dữ liệu giả lập):

```plaintext
[turn 1] stop_reason=tool_use → get_weather({"city": "Hà Nội"})
[turn 2] stop_reason=tool_use → convert_unit({"value": 28.4, "conversion": "c_to_f"})
[turn 3] stop_reason=end_turn
→ "Hà Nội hiện 28,4°C (khoảng 83,1°F), trời có mây với khả năng mưa 35%. Bạn nên mang ô để phòng hờ."
```

Đọc kỹ luồng chạy — đây là toàn bộ bí mật của ngành:

1. **Turn 1:** model nhận câu hỏi, không biết thời tiết → phát `tool_use` cho `get_weather`, **dừng**.
2. **App chạy tool** (dòng `execute_tool` — code của bạn, không phải model), nạp `tool_result` vào user message kế tiếp.
3. **Turn 2:** model đọc kết quả 28,4°C → *tự quyết định* cần đổi đơn vị vì câu hỏi yêu cầu cả độ F → phát `tool_use` thứ hai.
4. **App chạy lại**, nạp kết quả. **Turn 3:** model có đủ dữ liệu → `stop_reason = "end_turn"` → trả lời cuối. Bạn **không hề viết logic "gọi tool nào theo thứ tự nào"** — model tự quyết; code của bạn chỉ vận hành vòng lặp.

### 1.7.1 Xử lý lỗi: ba cạm bẫy bắt buộc phải xử lý

Mã trên đã xử lý sẵn ba lỗi kinh điển — hãy hiểu vì sao từng cái tồn tại:

- **Tool chết:** `execute_tool` bắt exception và trả `{"error": ...}` **dưới dạng tool_result hợp lệ**, không crash. Model đọc được thông báo lỗi và tự điều chỉnh (đổi tham số, chọn tool khác) — đó là feedback loop hoạt động trong cả trường hợp lỗi.
- **JSON hỏng hoặc lỗi mạng/HTTP:** trong `call_model`, cả `urlopen` lẫn `json.loads` đều nằm trong `try/except` để báo lỗi rõ ràng thay vì crash đột ngột. Khi mở rộng lên sản phẩm thật, các lỗi HTTP tạm thời (như 429 quá tải hay 5xx) nên được thử lại với **backoff** (chờ tăng dần giữa các lần thử lại, ví dụ 1 giây → 2 giây → 4 giây) thay vì dừng vòng lặp ngay.
- **Vòng lặp vô hạn:** model đôi khi lặp cùng tool call (đặc biệt temperature cao, hoặc task mơ hồ). `MAX_TURNS` là chốt an toàn bắt buộc của mọi agent loop — không có nó, một lượt chạy hỏng vừa mất tiền vừa treo hệ thống.

### 1.7.2 Bài tập mở rộng

1. Thêm tool thứ ba `get_forecast(city, days)` trả dự báo 3 ngày; đặt câu hỏi yêu cầu agent so sánh "hôm nay vs ngày mai" và quan sát số vòng tăng thế nào, chi phí input tăng thế nào (dùng ví dụ 1.2 để tính).
2. Thêm **bước verify**: sau `end_turn`, kiểm tra câu trả lời có chứa con số giống con số tool_result trả về không; nếu không, nạp một user message "câu trả lời lệch với dữ liệu tool, hãy kiểm tra lại" và chạy thêm một vòng.
3. Đếm token thật: dùng tokenizer API của nhà cung cấp để xác nhận ước lượng "1,3 token/từ" lệch bao nhiêu với tiếng Việt trên model bạn dùng.

## Tóm tắt chương

- **AI ⊃ Machine Learning ⊃ Deep Learning ⊃ Generative AI ⊃ LLM** — mỗi tầng là tập con, nhỏ hơn và cụ thể hơn <sup>[8]</sup>.
- LLM là **máy dự đoán token kế tiếp**, không phải cơ sở dữ liệu tri thức; mọi khả năng đều là hệ quả của mục tiêu này <sup>[8]</sup>.
- Pipeline một lượt inference: **tokenize (BPE) → embed → self-attention → phân phối token kế → rút mẫu theo temperature**, lặp tự hồi quy cho tới khi hết output <sup>[5][8]</sup>.
- **Context window** là giới hạn cứng mỗi request; chất lượng dùng context suy giảm ở **giữa** (lost in the middle) trước khi chạm giới hạn <sup>[4][14]</sup>; chi phí input **tích luỹ theo chiều dài lịch sử × số vòng**.
- **Tool calling:** model chỉ **phát lệnh** có cấu trúc (`tool_use`), app của bạn **thực thi** và nạp `tool_result`; vòng lặp `while stop_reason == "tool_use"` là agent loop <sup>[1][2]</sup>.
- **Hallucination** là hệ quả của objective "hợp lý thống kê", chỉ giảm được bằng grounding + cho phép trả lời "không chắc" + verify; temperature không phải nút sửa sai <sup>[7]</sup>.
- Agent hoàn chỉnh = **agent loop + tool registry + executor phía client** — không cần framework.

| Khái niệm | Ý nghĩa | Ví dụ trong chương |
| --- | --- | --- |
| Token | Đơn vị nhỏ nhất model đọc/sinh, đơn vị tính tiền | 4.000 từ ≈ 5.200 token |
| Context window | Bộ nhớ làm việc hữu hạn của một request | 200K token Claude; lost in the middle |
| Temperature | Núm chỉnh độ ngẫu nhiên sampling | T=0 cho trích xuất, T≈1 cho sáng tạo |
| Tool calling | Model phát lệnh, app thi hành | `tool_use` → `tool_result` |
| Agent loop | Vòng model↔tool tự quyết dừng | `run_agent_loop` Python thuần |
| Hallucination | Output hợp lý nhưng sai, giảm không triệt tiêu | Model "biết" thời tiết mà không tra tool |

## Tự kiểm tra

1. Một agent dùng 2 tool (khai báo tổng 250 token), user prompt 400 token, vòng lặp chạy 4 lượt model, mỗi lượt sinh 1 tool call 40 token và nhận 1 tool_result 80 token. Tổng token input phải tính tiền là bao nhiêu?

   ??? success "Đáp án" - Lượt 1: 400 + 250 = 650 - Lượt 2: 650 + 40 + 80 = 770 - Lượt 3: 770 + 40 + 80 = 890 - Lượt 4: 890 + 40 + 80 = 1.010 - Tổng = 650 + 770 + 890 + 1.010 = **3.320 token**. Điểm mấu chốt: context **tích lũy** — mỗi lượt gửi lại toàn bộ lịch sử, nên tổng là dãy cộng dồn, không phải 650 × 4.
2. Tại sao "hạ temperature về 0" không triệt tiêu hallucination? Nêu một cách giảm hallucination thực sự.

   ??? success "Đáp án" Temperature chỉ điều chỉnh **cách rút mẫu** từ phân phối: T→0 khiến model luôn chọn token điểm cao nhất, nhưng **phân phối đó vẫn gán xác suất cao cho phát biểu sai** — vì mục tiêu huấn luyện là tính hợp lý thống kê, không phải đúng sự thật. Lỗi tần suất thấp vẫn xảy ra ở T=0, và còn lặp lại y hệt mỗi lần chạy. Cách giảm thực sự: **grounding** — cho model dữ liệu/tool thật để tra (như tool `get_weather` trong agent mẫu) thay vì dựa vào "trí nhớ" thống kê; kết hợp cho phép trả lời "không chắc" và bước verify độc lập. Chỉ giảm được, không triệt tiêu hoàn toàn.
3. Trong `run_agent_loop`, ai thực thi hàm `get_weather`? Điều gì xảy ra nếu bạn quên nạp `tool_result` cho một `tool_use` block trong response?

   ??? success "Đáp án" **App của bạn** (code Python client) thực thi — model không bao giờ tự chạy tool; nó chỉ trả về block `{type: "tool_use", id, name, input}` và dừng ở `stop_reason = "tool_use"`. Nếu quên nạp `tool_result` cho một block: request tiếp theo sẽ **lỗi validation** từ API — mỗi `tool_use` id phải có đúng một `tool_result` tương ứng trong user message kế tiếp <sup>[1]</sup>. Khi response chứa nhiều tool_use block, bạn phải nạp đủ cả các tool_result trong **một** user message.
4. Agent nào sau đây là "agent" đích thực theo nghĩa của chương này: (a) chatbot trả lời 1 lượt với prompt cực tốt; (b) hệ thống nơi model tự quyết định gọi tool nào, theo thứ tự nào, và tự dừng khi xong việc?

   ??? success "Đáp án" (b). Tiêu chí phân biệt là **vòng lặp tool calling tự quyết**: agent = model ↔ tool lặp nhiều vòng, model tự chọn tool và tự quyết dừng (`stop_reason = "end_turn"`); chatbot một lượt hỏi–đáp dù prompt hay đến đâu vẫn là một lượt gọi — không có vòng lặp thì đó là workflow, không phải agent.
5. Vì sao thông tin đặt ở **giữa** context thường bị model dùng kém hơn dù chưa chạm giới hạn window? Hệ quả thiết kế cho bạn là gì?

   ??? success "Đáp án" Đây là hiện tượng **lost in the middle** (Liu et al. 2023): độ chính xác có pattern chữ U theo vị trí — tốt ở đầu và cuối context, kém nhất ở giữa <sup>[14]</sup>. Window lớn chỉ là **giới hạn kỹ thuật**, không phải bộ nhớ hữu dụng đều nhau. Hệ quả thiết kế: đặt chỉ dẫn quan trọng ở **đầu** (system prompt) và kết luận/dữ liệu mới nhất ở **cuối**; tóm tắt hoặc bỏ bớt phần giữa — vấn đề này được hệ thống hoá thành context engineering ở chương 3.
6. Trong ví dụ 1.2, nếu agent chạy 10 vòng thay vì 3 (cùng cấu trúc 1 tool call/result mỗi vòng), tổng token input gần bằng bao nhiêu so với trực giác "10 × 650 = 6.500"?

   ??? success "Đáp án" Dãy cộng dồn: 650, 800, 950, 1.100, … mỗi vòng tăng 150 token. Tổng 10 vòng = 10 × 650 + 150 × (0+1+…+9) = 6.500 + 150 × 45 = **13.250 token** — hơn **gấp đôi** trực giác "10 × 650". Trực giác tuyến tính luôn đánh giá thấp chi phí vòng agent vì quên tích luỹ lịch sử; đây là lý do chương 3 dạy context budgeting và chương 10 dạy đo token consumption.

### Mối nối sang chương 2

Agent của bạn giờ chạy được — nhưng nó sống một mình: không có lớp quản lý session, không có hệ thống nạp/xả context, không có phân quyền tool, không có ghi log, không có cách kiểm thử. **Tất cả những thứ "quanh" vòng lặp đó chính là agent harness** — và chương 2 sẽ mổ xẻ kiến trúc harness, bắt đầu bằng việc phân tách runtime, control loop và tool registry trong chính agent bạn vừa viết.

---

## Nguồn tham khảo

- \[1\] Anthropic — How tool use works (Claude Platform Docs) — <https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works>
- \[2\] OpenAI — Function calling guide — <https://developers.openai.com/api/docs/guides/function-calling>
- \[3\] Anthropic — Structured outputs (Claude Platform Docs) — <https://platform.claude.com/docs/en/build-with-claude/structured-outputs>
- \[4\] Anthropic — Models overview (Claude Platform Docs; bảng giá, context window, tỷ lệ token/từ) — <https://platform.claude.com/docs/en/models/overview>
- \[5\] Vaswani et al. — Attention Is All You Need — arXiv:1706.03762 / NeurIPS 2017 — <https://arxiv.org/abs/1706.03762>
- \[6\] Yao et al. — ReAct: Synergizing Reasoning and Acting in Language Models — arXiv:2210.03629 (Princeton & Google) — <https://arxiv.org/abs/2210.03629>
- \[7\] OpenAI — GPT-4 Technical Report (MMLU 86.4%, HumanEval pass@1 67%) — <https://cdn.openai.com/papers/gpt-4.pdf>
- \[8\] Hugging Face — Tokenizer summary / LLM Course ch.6 (BPE, WordPiece, Unigram; vocab GPT-2 ~50.000) — <https://huggingface.co/docs/transformers/tokenizer_summary>
- \[9\] Anthropic — Pricing (Claude Platform Docs; cache read 2,5–10% giá input) — <https://platform.claude.com/docs/en/about-claude/pricing>
- \[10\] Hidekazu Konishi — LLM Context Window Growth Timeline — <https://hidekazu-konishi.com/entry/llm_context_window_growth_timeline.html>
- \[11\] elvex — AI Context Window Comparison 2026 — <https://elvex.ai/blog/context-length-comparison-ai-models-2026>
- \[12\] OpenAI — Introducing GPT-4 (32k context tại launch, 14/3/2023) — <https://openai.com/index/gpt-4/>
- \[13\] Anthropic — Increase output consistency (prompt engineering vs structured outputs) — <https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency>
- \[14\] Liu et al. — Lost in the Middle: How Language Models Use Long Contexts — arXiv:2307.03172 (Stanford) — <https://arxiv.org/abs/2307.03172>