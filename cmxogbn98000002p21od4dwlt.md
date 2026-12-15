---
title: "Chương 22. Bệnh án dài hơn cửa sổ ngữ cảnh"
datePublished: 2026-12-15T08:40:32.582Z
cuid: cmxogbn98000002p21od4dwlt
slug: ch-ng-22-b-nh-n-d-i-h-n-c-a-s-ng-c-nh
tags: artificial-intelligence, machine-learning, healthcare

---

Minh gửi tôi một đường dẫn lúc 8 giờ 17, ngay trước buổi review. Tin nhắn chỉ có một câu: “Em cho cả bệnh án vào prompt rồi, nhưng bản tóm tắt vẫn nói bệnh nhân đang dùng thuốc đã dừng.”

Trên màn hình, bản tóm tắt ghép tiền sử tăng huyết áp của mẹ vào phần hiện tại, bỏ qua một câu phủ định, rồi mô tả lisinopril vừa đang dùng vừa đã dừng. Không có đường dẫn về đoạn nguồn.

Đây mới là một candidate output, chưa có source trace nào và vẫn phải giữ ở trạng thái chờ xác minh.

Tôi mở bản nháp Clinical Fact Store. Candidate `hypertension` còn `held`; assertion, experiencer và temporality vẫn cần bằng chứng. Minh nhìn bản summary.

“Em đã đưa toàn bộ hồ sơ vào prompt. Có khi cần tóm tắt tốt hơn?”

Lan hỏi: “Có token trong input, hay có câu trả lời dùng đúng token? Câu nào quay về được fact đã review?” Linh mở bảng context bytes và đoạn bị bỏ.

I001, sai lệch trong gói AI Scribe hư cấu từ các phần trước, vẫn chưa có first divergence. Không ai trong phòng biết lỗi bắt đầu ở ASR, gán lượt nói, ráp context, extraction, generation hay validation. Một văn bản đầu ra sai chưa chỉ ra nơi nó sai đầu tiên. Vì vậy, hôm nay chúng tôi không chẩn đoán nguyên nhân từ giọng văn trôi chảy.


![Trái: recall@2 là 5/8 khi cắt cố định và 8/8 khi cắt theo cấu trúc và thời gian, kèm khoảng tin cậy rộng vì chỉ có 8 truy vấn. Phải: ví dụ một truy vấn thuốc trong đó cắt cố định trả hai đoạn mâu thuẫn còn cắt theo cấu trúc thì không; mẫu số bằng 1 nên đây không phải một tỉ lệ.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/216a9599-a9d9-423a-80f8-765e661a16c6.png)

*Hình 22. Recall@2 (8 truy vấn tổng hợp) và một ví dụ xung đột thời gian. Mẫu số của xung đột chỉ bằng 1, nên hình trình bày nó như một ví dụ minh hoạ, không phải một tỉ lệ so sánh.*

## “Dài” là giới hạn nào?

Tôi viết lên bảng ba ký hiệu: tài liệu nguồn $D$, ngân sách đầu vào $L$, và context được ráp $C$. Cửa sổ ngữ cảnh là giới hạn số token mà một lần gọi cụ thể có thể nhận, theo cách định nghĩa của giao diện model. Nó không phải giới hạn độ dài của toàn bộ kho dữ liệu, cũng không phải lời bảo đảm rằng model đã hiểu mọi token được gửi.

Nếu tài liệu dài hơn $L$, một chính sách phải chọn, biến đổi hoặc truy hồi nội dung. Gọi phép chọn đó là $A(D,L)$. Có thể giữ phần đầu và cuối, chia thành chunk, tóm tắt theo tầng, truy hồi một số đoạn, hoặc dùng kiến trúc attention thưa. Mỗi chính sách làm thay đổi điều gì model có thể nhìn thấy và mối liên kết nào còn nguyên.

“Nhưng API báo nhận được prompt,” Minh nói.

“Điều đó chỉ xác nhận request nằm trong giới hạn của API,” Linh đáp. “Nó không xác nhận model dùng đều mọi vị trí. Trong các tác vụ multi-document question answering và truy hồi key-value được nghiên cứu, Liu và cộng sự thay đổi vị trí của bằng chứng trong context và ghi nhận một số model làm kém hơn khi thông tin nằm giữa, so với đầu hoặc cuối. Kết quả phụ thuộc model, benchmark và thiết lập của bài; nó cảnh báo rằng context length được chấp nhận không đồng nghĩa với sử dụng tin cậy mọi vị trí. Nó không cho ta tỷ lệ lỗi trong EHR hay bảo đảm cùng hiệu ứng trên model mới.” (Nguồn 231)

Tôi khoanh chữ “một số”. Bằng chứng vị trí là lý do phải kiểm thử, không phải lý do để đoán trước kết quả.

Linh viết thêm một dòng dưới công thức: `tokens in request ≠ evidence used correctly`.

Độ dài hồ sơ còn che giấu đơn vị cắt: một ghi chú, encounter hay lịch sử dọc? Nối tài liệu rồi cắt có thể giữ chữ nhưng làm mất quan hệ.

Để theo dõi các quyết định này, chúng tôi đi qua pipeline gồm nguồn bất biến, phân đoạn theo section, ráp context, Fact Store và write gate.

Một header như “Tiền sử bệnh” không phải đồ trang trí. Ngày ghi note khác ngày sự kiện; “đã dùng” khác “đang dùng”. i2b2 tách nhận diện event, biểu thức/chuẩn hóa thời gian và quan hệ thời gian thành các tác vụ riêng; điều đó không chứng minh model dài ngữ cảnh tự giải chronology (Nguồn 233).

Linh gõ: “event date, document date, encounter order”. “Hôm qua” chỉ chuẩn hóa được khi biết mốc; xóa mốc trước khi gọi model thì hậu xử lý không khôi phục được.

## Vì sao không gửi cả kho bệnh án?

Huy mở một sơ đồ pipeline. Bên trái là tài liệu bất biến có hash; kế đến là segment theo encounter và section; tiếp theo là candidate fact cùng span nguồn; rồi context bundle được chọn theo query; cuối cùng là Clinical Fact Store. Mỗi mũi tên giữ ID của đoạn, offset và phiên bản của bước xử lý.

“Nếu kho vẫn giữ toàn bộ hồ sơ, chẳng phải prompt có thể lấy lại khi cần sao?” Minh hỏi.

“Kho lưu và request là hai thứ khác nhau,” Huy nói. “Model không tự truy vấn phần chưa được gửi. Còn nếu ta nhét tất cả vào một request, ta tăng số token, chi phí và nhiễu. Chúng ta phải chỉ rõ phần nào được chọn, phần nào bị loại, và vì sao.”

Trong self-attention đầy đủ, mỗi vị trí tạo điểm tương đồng với mọi vị trí khác. Dạng scaled dot-product attention là:

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V.
$$

Ở đây $Q$ là ma trận query, $K$ là key, $V$ là value; $d_k$ là chiều của vector key trong từng head. Nếu có $L$ token, ma trận $QK^T$ có $L\times L$ điểm tương tác. Với mô hình Transformer tự-attention đầy đủ, phần chi phí thường được mô tả có thành phần xấp xỉ $O(L^2d)$, trong đó $d$ là chiều biểu diễn. Đây là phân tích độ phức tạp của phép tính, không phải dự báo thời gian đáp ứng chính xác cho mọi kernel, batching, phần cứng hay cách triển khai (Nguồn 235).

Ví dụ: tăng từ 4.096 lên 8.192 token làm số cặp tăng từ 16.777.216 lên 67.108.864, tức gấp bốn lần; từ 128 lên 4.096 là 1.024 lần. Đây là phép đếm cặp, không phải dự báo hóa đơn hay latency; kernel, batch, layer và phần cứng còn tác động.

Longformer kết hợp local window attention với vị trí global; khi cửa sổ cố định, scaling theo chiều dài chuỗi tuyến tính hơn full attention (Nguồn 236). Đổi lại, receptive field, global token và cửa sổ trở thành quyết định; bài báo không chứng minh phù hợp hơn cho EHR.

Dù dùng kiến trúc nào, cửa sổ lớn hơn vẫn không trả lời “đoạn nào là bằng chứng?”. Nó có thể thêm chi tiết, trùng lặp và nguồn mâu thuẫn. Sức chứa là đặc tính model; chọn bằng chứng là trách nhiệm pipeline.

## Chunking: ranh giới có thể cắt nghĩa

Minh trình bày prototype: chia văn bản thành khối cố định, tìm khối có nhiều từ trùng query rồi ghép hai khối đứng đầu. Cách này dễ tái lập nhưng ranh giới chunk không nhất thiết trùng với câu, section, encounter hay proposition.

Nếu “Không thấy sốt hiện tại” bị tách giữa hai chunk, model có thể thấy bệnh nhưng mất cue phủ định. Nếu chunk kết thúc ở “thuốc đó” còn chunk sau có tên thuốc, referent cũng mất. Overlap giúp ở biên nhưng không đủ cho mọi quan hệ, đồng thời lặp token và fact.

Chunk cần metadata: `document_id`, `encounter_id`, `section_id`, offset, document/event time, speaker/author và source hash. Khi cắt, giữ header, câu hoàn chỉnh và ghi đoạn rơi khỏi context. Đây là lựa chọn thiết kế của ASCLEPIUS, chưa phải chuẩn đã kiểm chứng trên hồ sơ thật.

Trong phép chạy local, fixture có tám evidence case được viết tay. So sánh một chiến lược chunk cố định, liền nhau, mỗi đoạn 120 ký tự, không overlap, lexical token overlap và top 2 với một context assembly giữ section, header và mốc thời gian. Nhánh structure-aware được cấp sẵn `section_id` đúng cho mỗi case — một nhãn oracle. Vì thế nhánh này kiểm tra lợi ích của việc bảo toàn section đã biết; nó không đo năng lực tự phát hiện section hoặc chất lượng retrieval có thể triển khai (Nguồn 237).

Recall ở đây rất hẹp: evidence span được chọn có xuất hiện nguyên văn trong nội dung đã chọn hay không. Trên tám case, fixed chunks chạm 5/8 span, structure-aware chạm 8/8, tức 0,625 và 1,0. Đây là kết quả fixture và top-k, không phải độ chính xác lâm sàng hay bằng chứng cấu trúc luôn thắng chunking (Nguồn 238).

Một truy vấn về trạng thái lisinopril cho thấy vì sao con số nhỏ này hữu ích để thiết kế phép thử. Hai chunk được chọn của nhánh thô có cả cue “currently active” và “stopped” nhưng bỏ marker cho biết reconciliation hôm nay supersede ghi chú trước. Theo định nghĩa toy của lab, đó là một temporal conflict trong một query: 1/1. Nhánh section-aware giữ mốc thứ tự và cue supersession, nên conflict theo đúng định nghĩa đó là 0/1. Mẫu số một query quá nhỏ để ước lượng tỷ lệ xung đột ở bất kỳ quần thể nào; nó chỉ làm lộ một failure mode có thể tái hiện trên fixture (Nguồn 239).

“Nhánh kia biết sẵn section đúng,” Minh nói. “Đây là so sánh không cân.”

“Đúng. Nó đo giữ cấu trúc khi ID đã có, không đo detector hay retriever,” Linh nói.

Hai output cùng có “hypertension”: một nói về mẹ trong HPI, một nói về bệnh nhân trong PMH. Retrieval theo từ khóa không đủ phân biệt experiencer. Nếu chỉ lấy tên bệnh mà mất “mother … not the patient”, `retrieval_hit(concept)` không suy ra `evidence_complete(fact)`.

## Retrieval: tìm đoạn, không tìm sự thật

Khi hồ sơ lớn hơn một context, retrieval chọn đoạn theo query. Lexical matching dễ giải thích nhưng có thể bỏ paraphrase; embedding có thể xếp cao một ghi chú ở thời điểm sai; filter theo section/ngày có thể loại nhầm khi metadata thiếu. Reranker chỉ xếp lại candidate đã tìm thấy, không phục hồi đoạn chưa vào candidate set.

RAG, trong mô tả của Lewis và cộng sự, nối một generator với một bộ nhớ phi tham số là dense index cùng retriever. Bài báo phân biệt RAG-Sequence, trong đó passage được xét ở cấp chuỗi sinh, và RAG-Token, cho phép passage điều kiện thay đổi theo token (Nguồn 232). Công trình ấy đánh giá các tác vụ NLP dựa tri thức, với Wikipedia làm nguồn ngoài. Nó giải thích một kiến trúc retrieval-augmented; nó không xác nhận rằng truy hồi EHR theo chiều dọc tìm đúng encounter, giữ được phủ định, giải quyết mâu thuẫn medication hay bảo đảm an toàn lâm sàng.

Clinical Fact Store cần log query, phạm vi thời gian, candidate IDs, filter, selected/dropped IDs, context hash và index version; bundle phải mang section, encounter, event time và source span. Nếu model không nêu được đoạn hỗ trợ, validator không dùng sự trôi chảy làm bằng chứng.

Lan lật đến câu “bệnh nhân đang dùng lisinopril”. “Nguồn nào? Note cũ nói dừng; đối chiếu hôm nay nói đang hoạt động; kế hoạch nói sẽ dùng ngày mai nếu xác nhận. Chúng không cùng thời điểm.”

Ngày tài liệu trong fixture là 10 tháng 4 năm 2025. “Hai ngày trước” quy về 8 tháng 4 năm 2025; “ngày mai” quy về 11 tháng 4. Sự kiện bốn năm trước ngày tài liệu quy về 10 tháng 4 năm 2021. Tôi kiểm tra các phép trừ ngày bằng Python trước khi đưa ví dụ vào sách. Đây là phép chuẩn hóa tương đối trong fixture, không phải cách diễn giải được xác nhận cho ngôn ngữ tự nhiên nói chung. Một câu mơ hồ về múi giờ, ngày nhập hồ sơ hay mốc lời nói phải giữ mơ hồ.

Các báo cáo challenge tách event, time expression và temporal relation (Nguồn 233). Hệ thống phải giữ `document_time` và `event_time`, cùng khoảng thời gian/trạng thái khi có căn cứ. “Historical” không có nghĩa “resolved”; “đã từng dùng” không tự nói thuốc hiện tại đã dừng.

## Coreference: đại từ cần một antecedent có căn cứ

Một bệnh án dài chứa đại từ, quan hệ thân nhân, thuốc lặp lại và nhiều episode. Coreference phải xét loại mention, ngữ cảnh, thời gian, vai trò người nói và antecedent; kéo thêm token không tự giải quyết nó.

Một hệ thống trên discharge summaries của i2b2 2011 phân loại coreference cho Person, Problem, Treatment và Test, dùng đặc trưng ngữ cảnh, thời gian/vị trí và tri thức ngoài (Nguồn 234). Nó không đại diện cho model hiện nay, tiếng Việt hay ASCLEPIUS.

Trong fixture, một câu cũ dùng “it” nói về lisinopril đã dừng từ năm 2020. Chọn đúng section giúp nhìn thấy tiền ngữ và ngày sự kiện trong cùng ngữ cảnh. Nhưng nếu hai thuốc cùng phù hợp, hoặc “it” có thể trỏ đến một điều trị hay một xét nghiệm, chúng ta không nên dùng độ gần theo văn bản như phán quyết. Recency là một heuristic: tiền ngữ gần thường đáng xem, nhưng có thể sai khi câu đổi chủ đề hoặc ghi chú trích dẫn người khác.

Clinical Fact Store cần tách `source_speaker_id`, `clinical_role`, `experiencer_id` và `antecedent_id`. “Bác sĩ nói mẹ tôi từng dùng thuốc đó” có người ghi, người được trích dẫn và người trải nghiệm. Một `subject` duy nhất sẽ xóa khác biệt. Antecedent mơ hồ thì giữ `unresolved`; similarity không phải xác nhận lâm sàng.

Lan yêu cầu giữ cả đoạn quanh đại từ và đoạn định danh ứng viên. “Chỉ có ‘thuốc đó’ hoặc chỉ có tên thuốc đều không đủ.” Huy ghi hai span cùng segment IDs và nguồn liên kết.

## Context assembly có nhận biết cấu trúc

Tôi chia sơ đồ pipeline thành các bước nhỏ. Đầu vào là nguồn bất biến $D$, kèm document ID và hash. Bộ segment giữ nguyên offset, tiêu đề, encounter và thứ tự. Bộ candidate xác định concept, proposition, cue, mention thời gian và antecedent có thể có. Context builder nhận query, token budget $L$, chính sách chọn và candidate IDs. Đầu ra là bundle có thứ tự, không chỉ là một đoạn prompt không thể giải thích.

Huy đề xuất bundle gồm: `source_hash`; `ordered_segment_ids`; document/encounter/section IDs; event và document time; `selected_ids` cùng `dropped_ids`; evidence spans với offsets và quoted text; context policy/version; `context_hash`; các stage version; trạng thái review và reason codes. Candidate fact vẫn mang assertion, experiencer, temporality, uncertainty, source speaker và write eligibility theo hợp đồng từ phần trước. Các trường mới không thay bốn thuộc tính lâm sàng ấy; chúng giúp biết chúng được ráp từ đâu.

Một bộ lắp context có thể làm theo thứ tự sau:

1. Làm rõ fact, người và khoảng thời gian trong query.
2. Giữ quyền truy cập, phạm vi bệnh nhân, encounter/document/event time và section.
3. Tạo, xếp hạng và khử trùng lặp candidate; mở rộng để lấy header, proposition, cue, antecedent và thông tin sửa đổi.
4. Đóng gói dưới $L$, ghi selected/dropped IDs, offsets, thứ tự, hash và kiểm span trong bytes thực gửi.
5. Nếu thiếu cue, xung đột thời gian hoặc coreference chưa adjudicate, gắn `held`/`unresolved`.

Đây là kiến trúc đề xuất, chưa phải thuật toán được chứng minh đúng. Context phải chứa proposition và cue cần thiết; span reachability chưa chứng minh semantic truth (Nguồn 237; 238; 239). Chunking, retrieval và cấu trúc có thể phối hợp, nhưng summary tầng chỉ an toàn khi từng mệnh đề trỏ xuống span nguồn và giữ uncertainty, negation, experiencer cùng thời gian.

## Bằng chứng, xung đột và cửa ghi

Hồ sơ có thể chứa mâu thuẫn thật, sửa đổi, hoặc hai câu cùng đúng ở thời điểm khác nhau. “Đã dừng ngày 8” và “đang hoạt động ngày 10” có thể là một chuỗi thay đổi, không nhất thiết là contradiction. Ngược lại, hai câu cho cùng ngày mà không có dấu supersession có thể chưa giải quyết. Pipeline phải phân biệt thời gian hiệu lực, thời gian ghi nhận, thứ tự xác nhận và độ tin cậy của nguồn theo policy. Không có một quy tắc tổng quát “lấy câu mới nhất” nếu ngày mới nhất là ngày nhập note cũ.

Fact cần provenance và review decision. Câu tổng hợp phải map về fact và spans hỗ trợ. Validator tách omission, unsupported addition, attribute change (`historical` thành `current`) và contradiction; đây là thiết kế, chưa phải detector đã đánh giá.

Lan đặt bút lên mục `write_eligibility`. “Đoạn đã truy cập được không đồng nghĩa với dữ kiện đã được xác nhận. Candidate unresolved vẫn ở ngoài ranh giới ghi.”

Tôi gật đầu. “Fact Store giữ candidate và đường về bằng chứng. Nó không phải một chỗ để hợp thức hóa suy luận của model.”

Huy cập nhật invariant: không câu nào qua write boundary nếu thiếu source span, thuộc tính hoặc review phù hợp. Mâu thuẫn và coreference chưa giải được giữ lại. Người nhận, SLA và workflow lâm sàng vẫn cần governance riêng; Lan giữ quyền định nghĩa intended meaning và hold boundary.

## Ta đã học được gì từ phép chạy nhỏ?

Linh mở lại bảng kết quả. Tám case. Recall@2 literal span reachability là 5/8 cho fixed 120-character chunks và 8/8 cho oracle section-aware assembly. Một query về conflict medication là 1/1 ở nhánh thô và 0/1 ở nhánh cấu trúc. Cả hai mẫu số nhỏ đều nằm ngay cạnh số đo, như giới hạn của chúng.

Fixture được viết tay, không có bệnh nhân, hồ sơ thật, model Transformer hay dịch vụ bên ngoài. Nhánh structure-aware nhận gold section IDs, nên 8/8 có lợi thế oracle. Phép chạy không tách riêng tác động của header, ngày, ordering hay retrieval, cũng không ước lượng hiệu năng triển khai (Nguồn 237; 238).

Conflict 0/1 không chứng minh nhánh cấu trúc giải mâu thuẫn nói chung; nó chỉ phản ánh query đơn lẻ có marker supersession và thứ tự. Lab không chạy model sinh câu, không đánh giá entailment, utility, safety, “Lost in the Middle”, latency hay chi phí.

“Vậy điều ta thực sự biết là fixed chunks đã làm mất ba evidence span trong tám case theo bộ đo của lab,” Minh nói.

“Đúng,” Linh đáp. “Và với một query, nó chọn hai cue đối lập mà không có dấu supersession. Câu tiếp theo phải là: vì sao? Ta xem các chunk IDs và vị trí. Đừng nhảy tới ‘model không hiểu bệnh án’.”

## Trở lại bản summary

“Bệnh nhân đang dùng lisinopril” không đủ căn cứ nếu chỉ lấy từ summary. Trong fixture, nguồn ngày 10 nói đang hoạt động; note trước nói dừng ngày 8; kế hoạch nói resume ngày 11 nếu xác nhận. Không thể gộp thành fact không có thời điểm.

Huy gỡ summary khỏi luồng nhập Fact Store. Context assembly xuất bundle có cấu trúc, hash và IDs; generation chỉ nhận frozen facts cùng evidence spans. Đây là quyết định kiến trúc provisional, chưa phải tích hợp hay phê duyệt.

Minh sửa câu trong note kỹ thuật của cậu từ “send full chart” thành “assemble, trace, hold”. “Em sẽ hiển thị section, ngày sự kiện và đoạn bị bỏ,” cậu nói. “Nếu fact không có đủ cue, em không để summary tự điền.”

Lan vẫn giữ candidate hypertension màu vàng trên bàn. Nó có thể là triệu chứng hiện tại của bệnh nhân, tiền sử của mẹ, hoặc hai proposition khác nhau ở hai section. Chúng tôi chưa có bằng chứng để chọn thay cô. “Cứ để held,” cô nói. “Dữ kiện chưa đủ thì hệ thống phải bảo toàn câu hỏi, không tự chọn câu trả lời.”

Tôi đóng file summary nhưng giữ manifest mở. I001 vẫn chưa được định vị. Chúng tôi có một phép chạy local nhỏ cho thấy ranh giới chunk ảnh hưởng đến khả năng giữ span trên fixture; chưa biết bất kỳ điều gì về nguyên nhân đầu tiên trong packet AI Scribe hư cấu. Context assembly trở thành một điểm đo và một component có contract, không phải câu trả lời sẵn.

Cuối buổi, Linh kéo một trang mới cạnh sơ đồ. “Trước khi thêm retrieval phức tạp,” cô nói, “ta có thể dựng baseline luật: section được định trước, cửa sổ từ khóa cố định, ngày tương đối chuẩn hóa, rồi hold nếu cue hoặc antecedent thiếu. Sau đó so với transformer trên một task hẹp.”

“Task nào?” tôi hỏi.

“Với từng query medication-status trong fixture đã adjudicate, chọn đúng evidence span cùng section và event date, rồi báo `current`, `historical` hay `future/conditional` theo các nhãn đã định. Ta đo span recall và exact match trên các case giữ riêng, không trộn thành một điểm ‘hiểu hồ sơ’.”

Linh gạch chân hai từ “giữ riêng”. “Giới hạn cũng phải ghi ngay: fixture nhỏ, synthetic, một kiểu ngôn ngữ có kiểm soát; baseline nhận section IDs có thể là oracle. Kể cả transformer thắng, nó chỉ thắng task và split ấy. Nó không chứng minh temporal reasoning tổng quát hay an toàn lâm sàng.”

Minh nhìn sơ đồ. “Vậy chương trình kế tiếp là kiểm xem biểu diễn fact giữ được các liên kết khi có nhiều fact và quan hệ giữa chúng?”

“Đúng,” tôi nói. “Ta đã biết cách context có thể làm rơi một đoạn. Còn phải biết khi hai đoạn được giữ lại, quan hệ nào có bằng chứng để nối chúng.”

Huy lưu context hash và danh sách dropped IDs. Lan giữ nguyên thẻ `held`. Bên cạnh nó, Linh đặt đề bài so sánh rule baseline với transformer cho task medication-status đã mô tả, cùng giới hạn của fixture oracle. Cuộc điều tra chuyển sang các liên kết giữa fact, trong khi root cause của I001 vẫn ở trạng thái chưa biết.

## Phòng thí nghiệm nhỏ: cắt đoạn và truy xuất

Trên tám truy vấn tổng hợp (thí nghiệm đi kèm trong thư mục `experiments`), cắt văn bản thành các đoạn 120 ký tự không chồng lấp tìm đúng đoạn bằng chứng ở top-2 trong 5/8 truy vấn; cắt theo cấu trúc, giữ tiêu đề mục và chuẩn hoá mốc thời gian, trúng 8/8. Với n = 8 khoảng tin cậy rất rộng và cần đọc kết quả như một minh hoạ. Trong một truy vấn về thuốc, hai đoạn cắt cố định ở top-2 chứa cả “đang dùng” lẫn “đã ngừng” mà không có dấu thay thế; phiên bản có cấu trúc trả về đúng đoạn. Mẫu số của phép đo xung đột này chỉ là 1, nên nó chỉ là một ví dụ cụ thể, chưa phải một tỉ lệ.

## Tài liệu tham khảo

- **[231]** Liu NF, Lin K, Hewitt J, Paranjape A, Bevilacqua M, Petroni F, Liang P. Lost in the Middle: How Language Models Use Long Contexts. arXiv:2307.03172v3 [cs.CL], 20 Nov 2023. https://arxiv.org/abs/2307.03172; PDF https://arxiv.org/pdf/2307.03172. Retrieved 2026-12-13; checked abstract, Fig. 1, §§2–3. Open-access study reports position sensitivity and middle-position degradation on evaluated long-context models and tasks. Supports a benchmark-specific warning, not clinical error rates, EHR performance, or every current model. (nguồn).
- **[232]** Lewis P et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. arXiv:2005.11401v4 [cs.CL], 12 Apr 2021. https://arxiv.org/abs/2005.11401; PDF https://arxiv.org/pdf/2005.11401. Retrieved 2026-12-13; checked abstract, §2, §§3–4. Primary paper describing RAG with a parametric generator and dense Wikipedia retrieval, including RAG-Sequence and RAG-Token. Does not validate EHR retrieval, chronology, clinical safety, or provenance guarantees. (nguồn).
- **[233]** Sun W, Rumshisky A, Uzuner Ö. Evaluating temporal relations in clinical text: 2012 i2b2 Challenge. JAMIA. 2013;20(5):806–813. DOI 10.1136/amiajnl-2013-001628. https://pmc.ncbi.nlm.nih.gov/articles/PMC3756273/; abstract, methods, results checked 2026-12-13. Challenge report describes distinct clinical event, temporal expression/normalization, and temporal-relation tasks on annotated discharge summaries. Not an evaluation of long-context LLMs or current clinical deployment. (nguồn).
- **[234]** Xu Y et al. A classification approach to coreference in discharge summaries: 2011 i2b2 challenge. JAMIA. 2013;20(5):823–831. DOI 10.1136/amiajnl-2012-001419. https://pmc.ncbi.nlm.nih.gov/articles/PMC3422828/; abstract, design, measurements, conclusions checked 2026-12-13. Reports a discharge-summary coreference system using Person, Problem, Treatment and Test categories and contextual/temporal features. Specific to the 2011 task and system; does not establish current long-context performance. (nguồn).
- **[235]** Vaswani A et al. Attention Is All You Need. arXiv:1706.03762v7 [cs.CL], 2 Aug 2023; originally NeurIPS 2017. https://arxiv.org/abs/1706.03762; PDF https://arxiv.org/pdf/1706.03762. Retrieved 2026-12-13; checked §3.2, Table 1, §4. Defines scaled dot-product attention and gives O(n²d) self-attention complexity in its comparison. Supports asymptotic reasoning, not exact runtime across implementations, kernels, hardware, and batch sizes. (nguồn).
- **[236]** Beltagy I, Peters ME, Cohan A. Longformer: The Long-Document Transformer. arXiv:2004.05150v2 [cs.CL], 2 Dec 2020. https://arxiv.org/abs/2004.05150; PDF https://arxiv.org/pdf/2004.05150. Retrieved 2026-12-13; checked abstract, §§2–3. Describes Longformer's local windowed plus task-motivated global attention and linear sequence-length scaling for its sparse design at fixed window. Does not establish universal superiority or clinical suitability. (nguồn).
- **[237]** Synthetic eight-case longitudinal fixture with sections, relative times, gold section IDs, and evidence spans. No patient or external data. Canonical fixture SHA-256: 6fdfe7b4504af5f4f7c6ac03fc34bac3b06cc606ce3779599f39b6d4a9890386. (mô phỏng).
- **[238]** Actual deterministic standard-library run: literal evidence-span recall@2 was 5/8 (0.625) for fixed 120-character chunks and 8/8 (1.0) for structure-aware assembly. The structured arm uses oracle section IDs. Fixture outcomes only, not model or clinical performance. (quan sát cục bộ từ thí nghiệm).
- **[239]** Actual toy medication-status query: top-2 raw chunks yielded the defined temporal-conflict result 1/1; structure-aware medication reconciliation yielded 0/1. Single-query synthetic diagnostic only; command, environment, exit status and hashes are recorded in chapters/chương tương ứng/experiment.md. (quan sát cục bộ từ thí nghiệm).
