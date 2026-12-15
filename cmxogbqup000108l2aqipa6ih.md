---
title: "Chương 23. BERT đọc gì trong ghi chú"
datePublished: 2026-12-15T08:40:37.283Z
cuid: cmxogbqup000108l2aqipa6ih
slug: ch-ng-23-bert-c-g-trong-ghi-ch
tags: artificial-intelligence, machine-learning, healthcare

---

Linh vừa mở bảng thử nghiệm thì Hương kéo ghế lại gần màn hình.

“Trước khi gọi đây là bài toán nhận diện thuốc,” chị nói, “hãy cho tôi biết nhãn của chị có nghĩa gì.”

Trên bảng, Linh đã viết tiếp ý tưởng từ buổi review trước: giữ nguyên một nhiệm vụ hẹp, so sánh bộ quy tắc tường minh với một bộ mã hóa Transformer có biểu diễn ngữ cảnh. Cùng một cụm `lisinopril`, nhưng đặt lần lượt trong câu “đang dùng”, “đã ngừng”, “mẹ tôi từng dùng”, “nếu xác nhận thì bắt đầu ngày mai”. Câu hỏi của cô không phải mô hình nào thông minh hơn; là liệu phần ngữ cảnh có giúp phân biệt các lớp đã định nghĩa trước hay không, khi quy tắc và mô hình nhìn cùng một đầu vào.

“Nếu nhãn là ‘có tên thuốc’ thì ta chỉ đang kiểm tra từ vựng,” Hương nói. “Nếu nhãn là ‘đơn thuốc hợp lệ’ thì đó là một khẳng định khác hẳn.”

Tôi ghi hai cụm ấy thành hai cột cách nhau một đường kẻ. Chúng tôi đã rời phần trước với nguyên tắc giữ span nguồn, mốc thời gian và trạng thái chờ; không có lý do nào để một biểu diễn vector được miễn những ràng buộc đó. I001, sai lệch trong gói AI Scribe hư cấu, vẫn chưa có first divergence. Một representation có vẻ phù hợp cũng không cho biết lỗi bắt đầu ở đâu trong pipeline.

Hương đề nghị trước hết phân biệt “mention trong ghi chú”, “thuốc được mô tả là hiện dùng”, “thuốc đã ngừng”, “thuốc dị ứng”, “kế hoạch có điều kiện”, “thuốc của người khác” và “không đủ căn cứ”. Chị khoanh riêng trường hợp “đơn hợp lệ”: nó không được suy ra chỉ từ một tên thuốc hay một nhãn do mô hình dự đoán. Nếu câu thiếu nguồn, thời điểm hoặc phần phủ định, chị muốn để unresolved thay vì bắt người gán nhãn đoán.

Đó là quyền chuyên môn của Hương trong bài toán này: chị xác định các phân biệt medication cần thiết và có quyền từ chối adjudicate một trường hợp không đủ ngữ cảnh. Lan vẫn giữ quyền quyết định ý nghĩa lâm sàng dự định và ranh giới write-gate đã thiết lập; Linh thiết kế phép so sánh; còn tôi phải giữ kết quả mô hình ở đúng vai trò candidate. Chúng tôi chưa có nhãn được chốt hay phép so sánh được chạy.


![Bốn phần. (a) WordPiece trên từ vựng đồ chơi: metformin thành me, ##t, ##formin; thiếu mảnh ##to thì metoprolol thành mã UNK (từ lạ). (b) Bộ mã hoá hai khối self-attention học bằng che từ. (c) Cosine của từ 'lạnh' giữa các ngữ cảnh: 1,00 với embedding tĩnh, 0.57, 0.53 trong cùng loại ngữ cảnh và 0.31 giữa hai loại. (d) Luật phạm vi đạt 1,00 trên mẫu đã thấy nhưng 0,50 trên diễn đạt mới, trong khi chỉ nhận thực thể đạt 0,17.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ad573b27-89a3-4738-aa05-ac25adae9850.png)

*Hình 23. Từ token đến biểu diễn theo ngữ cảnh: WordPiece phụ thuộc từ vựng, bộ mã hoá nhỏ được huấn luyện bằng MLM cho cùng một từ nhiều vectơ khác nhau theo ngữ cảnh. Đây là mô hình đồ chơi trên dữ liệu tổng hợp, chỉ minh hoạ cơ chế.*

## Từ một từ thành nhiều mảnh

Trước khi Transformer nhìn văn bản, tokenizer biến chuỗi ký tự thành token. Một cách phổ biến trong họ BERT là WordPiece: nó có một kho đơn vị con và tìm cách biểu diễn từ bằng các mảnh trong kho. Token đầu có thể viết bình thường; mảnh tiếp theo thường được đánh dấu `##` để chỉ rằng nó tiếp nối cùng một từ. Nếu từ không thể ghép theo luật tokenizer và vocabulary đã định, cách xử lý tùy tokenizer: có thể thành `[UNK]`, hoặc được phân rã theo một chiến lược khác. Không có một vocabulary WordPiece chung cho mọi BERT. (Nguồn 240)

Vì vậy, “từ” và “token” không đồng nghĩa. Một từ quen thuộc có thể là một token; một thuật ngữ hiếm hoặc dạng viết tắt có thể thành vài mảnh. Tác động tính toán khá trực tiếp: với cùng giới hạn token, phân mảnh nhiều làm chuỗi dài hơn và có thể đẩy bớt nội dung khác ra ngoài. Tác động biểu diễn tinh tế hơn: các mảnh có thể giúp mô hình ghép được dạng chưa gặp nguyên xi, nhưng không bảo đảm rằng nó đã học được nghĩa chuyên môn của toàn từ. (Nguồn 240)

Nhóm nghiên cứu nhỏ trong fixture cục bộ minh họa điều này bằng hai vocabulary hoàn toàn tự tạo. Với đúng vocabulary đồ chơi ấy, `hypertension` được tách thành `hy`, `##per`, `##ten`, `##sion`, còn `lisinopril` thành `li`, `##si`, `##no`, `##pril`. Vocabulary đồ chơi kiểu clinical giữ mỗi từ đó thành một mảnh; với `mg/dL`, `q.d.`, `HTN` và `SOB`, vocabulary tổng quát đồ chơi trả `[UNK]`. Đó là hành vi của đúng các bảng từ do tác giả fixture dựng nên, không phải phép đo tokenizer phổ biến hay một kết luận rằng clinical vocabulary luôn tốt hơn. (Nguồn 244; 245; 246)

*Fertility* là số mảnh trung bình trên một từ với tokenizer và tập văn bản xác định; cần nêu cách tiền xử lý và từ nào được tính. Fertility cao có thể báo vocabulary không khớp, nhưng không đo độ chính xác hay hiểu biết y khoa. (Nguồn 240)

### BIO không tự căn chỉnh sau tokenization

Trong nhận diện thực thể, nhãn thường được gắn theo từ: `B-DRUG` bắt đầu một span thuốc, `I-DRUG` tiếp tục span, `O` là ngoài thực thể. Khi tokenizer tách một từ thành nhiều subword, người thiết kế phải quy định nhãn ở cấp token. Một lựa chọn thông dụng là gán nhãn từ cho subword đầu tiên, rồi bỏ qua các subword tiếp theo khi tính loss bằng ignore index (chẳng hạn `-100` trong một số thư viện). Lựa chọn khác là lan nhãn theo luật nhất quán—ví dụ `B-DRUG` ở mảnh đầu và `I-DRUG` ở các mảnh sau. Hai chính sách không thể trộn tùy tiện: đầu ra phải được quy về span từ gốc và metric phải dùng cùng cách căn chỉnh. (Nguồn 240)

Ví dụ, với `[li, ##si, ##no, ##pril]` và nhãn từ `B-DRUG`, chính sách đầu tiên có nhãn cho `[B-DRUG, -100, -100, -100]`; khi giải mã, span phải nối về offset của cả từ. Chính sách lan nhãn có thể dùng `[B-DRUG, I-DRUG, I-DRUG, I-DRUG]`. Cả hai đều khả thi nếu căn chỉnh và metric nhất quán. Với entity nhiều từ, từ tiếp theo có thể bắt đầu bằng `I-DRUG`; quy ước cho các mảnh con vẫn phải rõ. Sai lệch một vị trí có thể tạo lỗi tiền xử lý giả dạng lỗi mô hình.

Fixture phần này dùng chính sách giữ nhãn ở subword đầu và `-100` ở continuation. Trong vocabulary general tự tạo, hai ví dụ có phân mảnh nên có continuation bị bỏ qua; vocabulary clinical tự tạo giữ hai từ ấy thành một mảnh mỗi từ. Đây chỉ là kiểm tra code và bảng từ nhân tạo. (Nguồn 244; 245; 246; 247)

Với một tác vụ medication, NER chỉ trả lời “span nào có vẻ là tên thuốc” nếu nhãn được thiết kế như vậy. Để phân biệt phủ định, experiencer, temporality hoặc trạng thái nguồn, cần nhãn/task tương ứng, có thể là phân loại assertion, quan hệ, hoặc một cấu trúc nhiều trường. Thêm một encoder không tự thêm semantics vào ontology nhãn. (Nguồn 240)

## BERT: từ embedding đầu vào đến ngữ cảnh

BERT là một Transformer encoder nhiều lớp, pretrained trên văn bản không gán nhãn rồi có thể fine-tune cho tác vụ downstream. “Hai chiều” ở đây nghĩa là mỗi vị trí trong encoder có thể được biểu diễn dựa trên ngữ cảnh ở cả bên trái lẫn bên phải, khác mô hình ngôn ngữ chỉ dự đoán theo một hướng. Nó không có nghĩa BERT xác định đúng quan hệ, ai là người trải nghiệm, hay sự kiện nào hiện hành. (Nguồn 240)

Sau tokenization, mỗi vị trí có một ID token. BERT chuyển ID thành vector token embedding, cộng với positional embedding để mã hóa vị trí; cấu hình gốc còn dùng segment/type embedding cho cặp câu. Có thể viết gọn đầu vào vị trí thứ i là:

$$
x_i = e_i^{\mathrm{token}} + e_i^{\mathrm{position}} + e_i^{\mathrm{segment}}.
$$

Ở đây mỗi thành phần có chiều ẩn d; một chuỗi n token tạo tensor đầu vào kích thước n × d (bỏ qua batch). Token đặc biệt như `[CLS]` và `[SEP]` đánh dấu cấu trúc theo cách BERT gốc quy định. Các biến thể thực tế có thể khác chi tiết về cách đóng gói, nhưng không nên nhầm vector đầu vào với “ý nghĩa cuối cùng”: qua mỗi lớp encoder, vector được cập nhật dựa trên các token khác. (Nguồn 240)

Ở một attention head, các vector ẩn X được chiếu thành query Q, key K và value V. Với n vị trí, chiều key d_k và chiều value d_v, ta có Q,K kích thước n × d_k, V kích thước n × d_v. Điểm tương đồng QKᵀ tạo ma trận n × n; chia cho căn bậc hai d_k giúp giữ độ lớn điểm số thích hợp trước softmax. Trọng số softmax mỗi hàng tổng bằng một, rồi trộn các value:

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^{\mathrm{T}}}{\sqrt{d_k}}\right)V.
$$

Trực giác: vị trí dùng query để so khớp key, rồi tổng hợp value theo trọng số. Nhiều head làm các phép chiếu song song. Attention weight là thành phần phép tính, không phải giải thích nhân quả hay bảng quan hệ y khoa. (Nguồn 240)

Trong BERT, sublayer attention và feed-forward dùng residual connection cùng LayerNorm; dạng giản lược là `LN(x + Sublayer(x))`. Residual tạo nhánh truyền trạng thái, còn LayerNorm chuẩn hóa theo chiều ẩn tại mỗi vị trí. Công thức này lược bỏ chi tiết như dropout và thứ tự implementation. (Nguồn 240)

Qua nhiều lớp, representation tại một vị trí phụ thuộc chuỗi xung quanh. Trong fixture, static lookup của `lisinopril` giữ nguyên `[0.25, -0.5]` ở ba ngữ cảnh. Phép attention toy cho scalar khác nhau với `started`, `stopped` và `allergy`: khoảng 0.483, -0.313 và 1.298. Đây là số cố định tự chọn, không phải embedding học được hay kết quả lâm sàng. (Nguồn 244; 245; 246; 247)

Sự phân biệt quan trọng là giữa embedding tĩnh và biểu diễn contextual. Một embedding tĩnh tra một vector theo mục từ (hoặc một cách xử lý token cố định); nó không đổi chỉ vì câu xung quanh thay đổi. Representation contextual ở lớp cuối của encoder phụ thuộc token đầu vào và vị trí; cùng một token có thể có vector khác khi câu khác. Các vector đó là tọa độ trong không gian học được, không phải định nghĩa từ điển, chẩn đoán hoặc fact đã xác minh. (Nguồn 240)

### Masked language modeling và loss

BERT tiền huấn luyện bằng masked language modeling (MLM): chọn một tập vị trí từ đầu vào và yêu cầu mô hình dự đoán token gốc ở các vị trí được chọn, dùng ngữ cảnh hai phía. Trong recipe BERT gốc, 15% vị trí WordPiece được chọn để dự đoán. Trong số vị trí đã chọn, 80% bị thay bằng `[MASK]`, 10% bị thay bằng token ngẫu nhiên, 10% giữ nguyên token gốc; nhãn mục tiêu vẫn là token ban đầu. Tỷ lệ 80/10/10 áp dụng có điều kiện trong nhóm vị trí được chọn, không phải tỷ lệ trên toàn bộ chuỗi. (Nguồn 240)

Nếu M là tập vị trí được chọn, z_i là điểm số từ vựng tại vị trí i và y_i là token gốc, loss MLM là cross-entropy trung bình trên các vị trí ấy:

$$
\mathcal{L}_{\mathrm{MLM}}=-\sum_{i\in M}\log p_{\theta}(x_i\mid x_{\mathrm{corrupt}}).
$$

Ở đây `x_corrupt` là chuỗi sau biến đổi, θ là tham số mô hình; `p_θ` lấy xác suất token đúng từ vocabulary. Các vị trí không được chọn không đóng góp vào loss MLM cơ bản. Mục tiêu khôi phục token không chứng minh câu đúng, thuốc còn hoạt động hay người nói đang kê đơn. (Nguồn 240)

BERT gốc còn dùng Next Sentence Prediction (NSP): với cặp câu A và B, bài toán phân loại xem B có thật sự tiếp theo A trong corpus hay không; trong dữ liệu tạo cặp của paper, một nửa là cặp tiếp theo thực, một nửa lấy câu ngẫu nhiên khác. Paper báo cáo objective này cùng MLM trong pretraining. Có nghiên cứu sau này thay hoặc bỏ NSP trong cấu hình khác; vì vậy nên nói chính xác “BERT gốc dùng NSP”, không khẳng định mọi encoder hậu duệ đều vậy. (Nguồn 240)

Sau pretraining, một task head có thể lấy trạng thái `[CLS]` cho phân loại chuỗi, hoặc các trạng thái token cho token classification. Với phân loại chuỗi nhị phân chẳng hạn, head tuyến tính có thể tính logits `W h_[CLS] + b`, rồi tối ưu cross-entropy theo nhãn downstream. Fine-tuning cập nhật trọng số theo task và tập huấn luyện đã gán nhãn. Một kết quả tốt trên nhãn “mention thuốc” chỉ hỗ trợ task đó; muốn phân biệt active, historical, negated, other experiencer hay conditional plan, các nhãn và quy trình adjudication phải biểu diễn các phân biệt ấy. (Nguồn 240)

## Vì sao các mô hình y sinh khác nhau

“Mô hình y tế” không phải một miền thống nhất. BERT gốc được huấn luyện trên BooksCorpus và Wikipedia. BioBERT tiếp tục pretrain từ checkpoint BERT trên PubMed abstracts và toàn văn PMC, rồi được nghiên cứu cho biomedical NER, relation extraction và question answering. Những kết quả của bài BioBERT là trên bộ dữ liệu và thiết lập biomedical text mining được nêu trong bài; không phải xác nhận hiệu năng trên ghi chú bệnh viện. (Nguồn 240; 241)

ClinicalBERT trong bài của Alsentzer và cộng sự có các biến thể tiếp tục pretrain trên ghi chú MIMIC-III: một biến thể trên nhiều loại note, một biến thể trên discharge summaries. Bài đánh giá trên clinical NER, MedNLI và de-identification. Tác giả báo cáo lợi thế ở một số task, nhưng không phải tất cả; trong các thiết lập de-identification được khảo sát, BERT tổng quát và BioBERT vượt ClinicalBERT. MIMIC là ICU của một cơ sở, nên bản thân nguồn dữ liệu không chứng minh transfer sang bệnh viện hoặc note type khác. (Nguồn 242)

Chi tiết de-identification trong nghiên cứu đó đáng để lưu ý. Note dùng cho pretraining thay thông tin định danh bằng các sentinel PHI tokens, trong khi dữ liệu task de-identification thay bằng tên giả tổng hợp nhất quán. Hai kiểu văn bản sau xử lý khác nhau; một mô hình có thể khai thác đặc điểm bề mặt liên quan quy trình tạo dữ liệu thay vì tín hiệu mà người đánh giá muốn đo. Đây là nguy cơ shortcut/artifact cần kiểm tra, không phải bằng chứng sentinel cụ thể đã gây ra toàn bộ kết quả. Không nên khái quát rằng mọi phương pháp khử định danh tạo cùng một artifact. (Nguồn 242)

PubMedBERT đặt câu hỏi khác: thay vì chỉ tiếp tục pretrain từ mô hình tổng quát, có thể pretrain từ đầu với vocabulary/corpus biomedical. Gu và cộng sự huấn luyện PubMedBERT từ đầu trên PubMed abstracts và đánh giá trên BLURB, bộ benchmark biomedical. Bài báo cáo kết quả tốt hơn các mô hình đối chiếu trên phần lớn tác vụ được khảo sát, nhưng có ngoại lệ và biến thiên ở một số tập nhỏ. Nhóm tác giả cũng phân biệt biomedical literature với clinical notes; phạm vi PubMedBERT paper không chứng minh ưu thế trên ghi chú lâm sàng. (Nguồn 243)

Không thể xếp hạng trực tiếp ba tên model từ các bài khác nhau: corpus, vocabulary, task và split khác nhau. Benchmark chỉ trả lời câu hỏi cụ thể trong giao thức của nó; số liệu ấy không so sánh medication status của ASCLEPIUS. (Nguồn 241; 242; 243)

## Quy tắc và contextual encoder: phép so sánh cần gì

Một bộ quy tắc tường minh có thể là baseline nghiêm túc. Ví dụ, nó có thể bắt các mẫu phủ định, cụm “đã ngừng”, từ chỉ thời gian và section, rồi đưa trường hợp xung đột vào hàng chờ. Lợi thế là giả định được nhìn thấy và dễ truy dấu; nhược điểm là biến thể cú pháp, tham chiếu xa và từ vựng chưa liệt kê có thể lọt. Encoder có khả năng kết hợp tín hiệu phân tán trong chuỗi, nhưng cũng có thể học template, chữ ký section hoặc artifact. Chưa có cơ sở để nói bên nào thắng trong ASCLEPIUS: phép so sánh trong brief là đề xuất, chưa chạy.

Linh đề xuất đóng băng trước nhãn và tập ví dụ. Hai nhánh phải thấy cùng các trường, cùng source context, cùng train/test cases và cùng quyền abstain. Tách dữ liệu theo họ template/paraphrase chứ không chỉ chia ngẫu nhiên các câu gần giống; nếu cùng mẫu câu lọt vào hai phía, mô hình có thể nhận diện khuôn hơn là xử lý ngữ cảnh. Sau đó kiểm tra minimal pair: giữ tên thuốc, đổi một cue đã adjudicate; thử bỏ cue; thêm shortcut diagnostic chỉ dùng tên thuốc hoặc section. Báo lỗi theo lớp, ma trận nhầm lẫn và abstention cùng với metric gộp. Đây là kế hoạch thử nghiệm, chưa phải kết quả quan sát. (Nguồn 240; 242; 243)

Hương sửa một hàng trong bảng nhãn. “`current-mentioned` không đồng nghĩa với `valid-order`. Câu ‘nếu xác nhận ngày mai thì bắt đầu’ là tương lai có điều kiện, không phải đơn hiện tại. ‘Mẹ tôi đang dùng’ không phải medication của người viết.” Chị yêu cầu cột source speaker, experiencer, thời gian và loại phát ngôn được giữ riêng. Với một câu thiếu antecedent hoặc không rõ người được nói đến, chị đánh `unresolved`. “Tôi không muốn tạo nhãn chắc chắn chỉ để bảng metric đẹp hơn.”

Điều đó thay đổi thiết kế: “mention” có thể là một task span; trạng thái assertion là task khác; quan hệ người-thuốc và thời gian cần schema tương ứng; “đơn hợp lệ” nằm ngoài những gì một mention classifier có quyền xác lập. Hương không chọn kiến trúc và không cần làm vậy. Chị quyết định những phân biệt chuyên môn nào không được xóa khỏi nhãn. (Nguồn 240; 242; 243)

Fixture local ở đây chỉ kiểm tra tokenizer/BIO/attention toy; không huấn luyện BERT hay benchmark rule-vs-transformer. Một phép thử synthetic, dù có grouped split, vẫn không đại diện viết tắt, lỗi ghi chép, xung đột nguồn hay prevalence trong ghi chú thật. (Nguồn 244; 245; 246; 247)

## Domain shift, shortcut và khử định danh

Fine-tuning không xóa khác biệt giữa phân phối huấn luyện và nơi dự định sử dụng. Văn phong, loại note, cơ sở, thời điểm và khử định danh đều có thể đổi. Pretraining trên literature không tự đại diện ghi chú lâm sàng; ICU một nơi không tự đại diện phòng khám nơi khác. Các nghiên cứu trên đặt giới hạn kết luận, không cho con số transfer của ASCLEPIUS. (Nguồn 241; 242; 243)

Shortcut learning là nguy cơ khi một tín hiệu dễ như mẫu template, ký hiệu section, cách thay tên giả, nguồn tài liệu hay độ dài câu tương quan với nhãn trong dữ liệu. Model có thể đạt điểm tốt bằng tín hiệu đó nhưng suy giảm khi môi trường đổi. Cần kiểm tra split theo nguồn hoặc họ mẫu, counterfactual, cue ablation và đánh giá lỗi trên dữ liệu có quy trình tạo khác. Kết quả de-identification trong bài ClinicalBERT nêu một mismatch quan sát được giữa pretraining và task data; việc gọi nó là một khả năng shortcut cần kiểm chứng là cách diễn đạt thận trọng. (Nguồn 242)

Artifact khử định danh là giả thuyết cần probe/ablation, không phải kết luận nhân quả về một model. Phần này không truy cập MIMIC hay ghi chú thật; mọi thử nghiệm lâm sàng cần quyền truy cập và bảo vệ riêng. (Nguồn 242)

Đánh giá nên tách cơ sở, thời gian, loại note, cách khử định danh và ngôn ngữ; mỗi split phải nói rõ câu hỏi nào được kiểm tra và quần thể nào còn vắng mặt. Đây là khuyến nghị thiết kế, không phải kết quả thực nghiệm của các bài trên. (Nguồn 241; 242; 243)

## Representation không phải fact

Tôi quay lại sơ đồ Fact Store. Ở đầu pipeline là source span bất biến và metadata; ở giữa là token IDs rồi contextual hidden states; phía sau có thể là task head sinh candidate label. Các tầng ấy không đồng nhất. Vector không tự mang trường `assertion`, `experiencer`, `temporality`, `uncertainty` hay `provenance`; nếu hệ thống cần các trường ấy, nhãn và kiến trúc downstream phải biểu diễn chúng, rồi validator phải đối chiếu lại với nguồn. (Nguồn 240)

Representation là biểu diễn số, không phải kết luận đã adjudicate. Nhãn “có thuốc” không cấp quyền tạo đơn, xác nhận thuốc đang dùng hoặc ghi đè lịch sử. (Nguồn 240; 242; 243)

Linh thêm cột “evidence span returned”; candidate không nối được về đoạn hỗ trợ không thể thành fact đã review. Hương giữ unresolved các câu mơ hồ về experiencer, trạng thái hay kế hoạch. Lan giữ nguyên write boundary: representation arm chỉ đưa candidate và bằng chứng cho quy trình có thẩm quyền xem xét.

Tôi hỏi Linh liệu so sánh có thể trả lời I001. Cô lắc đầu. “Không, vì hiện chưa có first divergence. Ta có thể thiết kế một tác vụ mới, nhưng kết quả của nó không chỉ ngược về bước gây lỗi trong pipeline cũ.” Câu đó để lại chỗ trống trên sơ đồ. BERT có thể được nghiên cứu như một representation arm; nó không phải kính hiển vi nhìn ngược thời gian. I001 vẫn mở.

Hương đóng bảng nhãn bằng một nét gạch dưới `valid-order`, chưa cho phép nó trở thành outcome của task. “Ngay cả khi hệ thống nhận ra đúng tên và hiểu câu đang nói đến ai, nó vẫn phải biết khái niệm thuốc nào, nguồn nào, trạng thái nào, theo từ điển phiên bản nào. Đừng để nó biến một drug mention thành một đơn thuốc hợp lệ.”

Linh ghi câu hỏi ấy vào đầu trang tiếp theo: làm sao nối bề mặt tên thuốc với khái niệm chuẩn, giữ phiên bản và provenance, mà không đánh tráo mention với trạng thái? Đó là việc của terminology linkage. Chúng tôi chưa chọn câu trả lời.

## Phòng thí nghiệm nhỏ: một từ, nhiều vectơ

`labs/l09_nlp_bert` huấn luyện bằng PyTorch một bộ mã hoá Transformer rất nhỏ (hai khối, bốn đầu, d = 32, vốn từ 37) bằng che từ (MLM) trên 10 câu tổng hợp; loss giảm từ 4,05 xuống 0,007 và mô hình dự đoán đúng từ bị che trên các câu đã huấn luyện. Cùng một từ “lạnh” nhận một vectơ duy nhất từ embedding tĩnh (cosine 1,00 giữa mọi ngữ cảnh) nhưng nhận các vectơ khác nhau sau bộ mã hoá: cosine 0,57 giữa các ngữ cảnh cùng triệu chứng, 0,53 giữa các ngữ cảnh cùng môi trường và 0,31 giữa hai loại ngữ cảnh. Phần WordPiece chỉ ra cách một từ như “metoprolol” bị cắt thành me, ##to, ##pro, ##lol và trở thành [UNK] khi từ vựng thiếu mảnh “##to”. Đây là minh hoạ cơ chế trên mô hình đồ chơi; nó không nói gì về chất lượng của một mô hình ngôn ngữ y sinh.

## Tài liệu tham khảo

- **[240]** Devlin J, Chang M-W, Lee K, Toutanova K. BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. arXiv:1810.04805v2 [cs.CL], 24 May 2019. https://arxiv.org/abs/1810.04805 ; PDF https://arxiv.org/pdf/1810.04805 (retrieved 2026-12-14 with curl -L --max-time 20; PDF text extracted and checked). §§3.1–3.4 (PDF pp. 3–5): pretraining corpora, MLM/NSP, input/output representations and fine-tuning. Primary source defining BERT's deep bidirectional Transformer encoder, masked language modeling and downstream fine-tuning setup. Supports architectural/objective claims only; benchmark results are not clinical-note validation or evidence of clinical fact extraction. (nguồn).
- **[241]** Lee J et al. BioBERT: a pre-trained biomedical language representation model for biomedical text mining. Bioinformatics. 2020;36(4):1234–1240. DOI: 10.1093/bioinformatics/btz682. arXiv:1901.08746, https://arxiv.org/abs/1901.08746 ; PDF https://arxiv.org/pdf/1901.08746 (retrieved 2026-12-14 with curl -L --max-time 20; PDF text extracted and checked). §§2.1/Table 1 (corpus); §§3–4, Tables 6–8 (tasks/results). Primary BioBERT paper describing continued pretraining on PubMed abstracts and PMC full text and evaluation on biomedical NER, relation extraction and QA datasets. Results are benchmark- and setup-specific; they do not establish performance on clinical notes or in clinical workflow. (nguồn).
- **[242]** Alsentzer E et al. Publicly Available Clinical BERT Embeddings. Proceedings of the 2nd Clinical Natural Language Processing Workshop, 2019, pp. 72–78. ACL Anthology W19-1909; arXiv:1904.03323v3 [cs.CL], 20 Jun 2019. https://arxiv.org/abs/1904.03323 ; PDF https://arxiv.org/pdf/1904.03323 (retrieved 2026-12-14 with curl -L --max-time 20; PDF text extracted and checked). §§3–4, Tables 1–3; §5 Limitations & Future Work (PDF pp. 2–5). Primary report of ClinicalBERT variants pretrained on MIMIC-III notes, evaluated on clinical NLP and de-identification tasks. Authors report task-dependent results, discuss mismatch between sentinel-PHI pretraining text and synthetic-name de-identification task text, and state MIMIC notes come from one institution's ICU. Supports these scoped limitations, not universal domain-shift behavior, causal shortcut attribution, external validation, or ASCLEPIUS performance. (nguồn).
- **[243]** Gu Y et al. Domain-Specific Language Model Pretraining for Biomedical Natural Language Processing. ACM Transactions on Computing for Healthcare. 2021;3(1), Article 2. DOI: 10.1145/3458754. arXiv:2007.15779v6 [cs.CL], 16 Sep 2021. https://arxiv.org/abs/2007.15779 ; PDF https://arxiv.org/pdf/2007.15779 (retrieved 2026-12-14 with curl -L --max-time 20; PDF text extracted and checked). §§2.1–3 (domain/benchmark scope); §§4–5, Tables 2–7 (comparisons/results). Primary PubMedBERT study comparing biomedical-domain pretraining strategies on BLURB. Reports advantages for PubMedBERT from-scratch on most studied tasks with exceptions and run variability noted; explicitly separates biomedical literature from clinical notes and focuses its benchmark on biomedical tasks. Does not establish universal superiority, clinical-note transfer or deployment utility. (nguồn).
- **[244]** Hand-authored toy vocabularies, synthetic word/tag inputs, and fixed attention values for demonstrating code paths only; not a corpus, trained model, or clinical evidence. Script SHA-256 aa389274d6766eb8f31620457c88f178aeb5f56d1ab42098ab1ac0b94fac9f3a. (mô phỏng).
- **[245]** Actual successful local execution of the synthetic fixture under Python 3.15.2; output records vocabulary tokenizations, BIO/subword labels, static vectors, attention weights and outputs, assertions, and limitations. SHA-256 c289d4db27bfdcb623f675255fce8d55396b3c2ccaa7d0b55f96ada19ce9c217. Observed code behavior only. (quan sát cục bộ từ thí nghiệm).
- **[246]** Rerunnable Python standard-library implementation used to generate captured output; observed code artifact only. SHA-256 aa389274d6766eb8f31620457c88f178aeb5f56d1ab42098ab1ac0b94fac9f3a. (quan sát cục bộ từ thí nghiệm).
- **[247]** stderr captured from the actual run is empty (exit status 0); SHA-256 e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855. (quan sát cục bộ từ thí nghiệm).
