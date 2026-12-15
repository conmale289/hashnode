---
title: "Chương 01. Năm dòng trên bảng trắng"
datePublished: 2026-12-15T08:15:19.842Z
cuid: cmxoff7zp000102l2axeq2qcw
slug: ch-ng-01-n-m-d-ng-tr-n-b-ng-tr-ng
tags: artificial-intelligence, machine-learning, healthcare

---

Buổi chiều giữa tháng Tám năm 2026, tôi đang rà lại luồng tích hợp FHIR và trạng thái consent cho một sprint còn dang dở. Trên bàn, cốc cà phê đã nguội. Tôi định sửa nốt một ghi chú về cách hệ thống lưu bản nháp do AI sinh ra thì Teams bật lên.

Minh nhắn.

— Anh Sơn ơi, cứu em ca này với.

— Model nào lại đòi đổi nghề?

— AI Scribe anh ạ. Em sửa prompt mấy lần rồi, nhưng thỉnh thoảng nó vẫn thêm thông tin vào bệnh án.

— Thêm gì?

Minh gửi hai tệp mô phỏng. Tôi mở transcript ở cửa sổ bên trái, clinical summary ở bên phải. Trong transcript, bác sĩ hỏi bệnh nhân đã từng được chẩn đoán tăng huyết áp hay chưa. Bệnh nhân trả lời rằng chưa từng. Summary lại ghi bệnh nhân có tiền sử tăng huyết áp.

Tôi đọc lại hai dòng, rồi nhìn sang Minh.

— Em gọi lỗi này là gì?

— Hallucination. Model tự bịa ra ạ.

— Có thể. Nhưng hiện giờ mình mới biết đầu ra không khớp với transcript. “Hallucination” gọi tên một kiểu triệu chứng rộng, chưa chỉ ra chỗ nào trong đường ống đã đổi nghĩa.

Minh cười ngượng.

— Em đã thử sửa prompt.

— Vậy mình cần giữ lại prompt cũ trước khi sửa tiếp. Mang cả transcript gốc, output speech recognition, phần context đã ghép, prompt, cấu trúc trung gian và kết quả validation sang nhé.

Minh kéo ghế sang bàn tôi. Tôi đứng dậy, cầm bút và viết lên bảng:

> I have hypertension.
>
> I do not have hypertension.
>
> My mother has hypertension.
>
> My doctor suspects hypertension.

— Cả bốn câu đều có từ hypertension — Minh nói.

— Đúng. Nếu hệ thống chỉ lưu từ đó, nó đã giữ được thông tin gì?

Minh nhìn bảng thêm một lúc.

— Tên bệnh, có lẽ vậy.

— Nó giữ một mention. Chưa đủ để nói đó là bệnh của ai, đang được khẳng định hay phủ định, thuộc hiện tại hay quá khứ, chắc chắn hay mới là khả năng.

Tôi viết tiếp năm dòng. Entity. Assertion. Experiencer. Temporality. Uncertainty.

— Mình chưa biết lỗi ở đâu — tôi nói. — Nhưng mình biết cần hỏi câu hỏi nào trước.

![Bảng bốn dòng. Mỗi dòng gồm một câu của ca tổng hợp và claim được trích ra: 'Bệnh nhân không có ho' thành ho với polarity negated; 'Bệnh nhân có chóng mặt' thành chóng mặt, affirmed; 'Mẹ bệnh nhân có tiền sử tăng huyết áp' thành tăng huyết áp với experiencer family và temporality historical; câu về thuốc là một claim hiện tại của bệnh nhân. Các thuộc tính polarity, experiencer và temporality được tô nổi vì đổi nghĩa; nếu chỉ lấy từ khoá thì hai câu đầu bị hiểu sai.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/84978bd8-0286-4edb-8c59-f8f3156c12b3.png align="center")

*Hình 1. Cùng một câu chữ có thể là bệnh nhân có triệu chứng, không có, hay người thân có tiền sử: claim có phạm vi gồm concept cộng polarity, experiencer và temporality. Dữ liệu là ca tổng hợp qua bộ trích xuất dựa trên luật, không phải kết quả của mô hình học.*

## Một từ được nhắc đến chưa phải là một sự kiện về bệnh nhân

Trong xử lý ngôn ngữ, một entity mention là đoạn văn bản mà hệ thống nhận ra như một khái niệm, chẳng hạn “tăng huyết áp”. Clinical fact cần nhiều cấu trúc hơn một tên gọi. Nó phải giữ được mối quan hệ giữa khái niệm, câu đã nêu, người đang được nói tới, thời điểm và nguồn bằng chứng. Các hệ thống gán nhãn văn bản lâm sàng thường tách nhận diện concept khỏi phân loại assertion và quan hệ, bởi tìm thấy một bệnh trong câu không tự trả lời được bệnh đó đang hiện diện, vắng mặt hay thuộc về người khác. (Nguồn 4; 5)

Đây là khác biệt giữa **mention** và **fact**. Mention là một span trong văn bản. Fact là một biểu diễn có ngữ cảnh và provenance, tức dấu vết cho biết thông tin đến từ đâu và được biến đổi qua những bước nào. Trong ASCLEPIUS, tôi đề xuất bắt đầu bằng một bản ghi thiết kế như sau:

```text
ClinicalFact = (
    concept,
    assertion,
    experiencer,
    temporality,
    epistemic_status,
    evidence_span,
    source,
    provenance
)
```

Đây là mô hình dữ liệu nhóm đang đề xuất để phân tích bài toán. Nó không phải một ontology phổ quát, cũng không phải tên của một resource FHIR. Mỗi trường làm rõ một câu hỏi khác nhau. `concept` cho biết khái niệm được nhắc đến. `assertion` nói câu đang khẳng định, phủ định, nêu khả năng hay đặt điều kiện. `experiencer` cho biết thông tin thuộc bệnh nhân hay một người khác. `temporality` đặt sự kiện vào hiện tại, quá khứ hoặc một trạng thái thời gian khác. `epistemic_status` ghi mức độ chắc chắn được thể hiện trong ngôn ngữ. `evidence_span` trỏ về đoạn cụ thể hỗ trợ bản ghi. `source` và `provenance` ghi tài liệu cùng lịch sử tạo hoặc sửa đổi.

Năm câu trên bảng có thể cùng được nhận ra là nhắc đến hypertension, nhưng không thể thay thế nhau. Câu thứ hai phủ định bệnh ở người nói. Câu thứ ba nói về mẹ của người nói. Câu thứ tư ghi nhận một nhận định còn ở mức nghi ngờ. Nếu hệ thống gộp chúng thành cùng một giá trị, nó đã bỏ qua sự khác biệt nằm ngay trong câu. (Nguồn 3; 4; 9)

Một bảng nhỏ giúp nhìn thấy điều đó mà không cần đoán ý của model:

| Câu minh họa tổng hợp | Entity | Assertion | Experiencer | Temporality | Tình trạng nhận thức |
| --- | --- | --- | --- | --- | --- |
| I have hypertension. | hypertension | khẳng định | bệnh nhân | hiện tại | được phát biểu |
| I do not have hypertension. | hypertension | phủ định | bệnh nhân | hiện tại | được phát biểu |
| My mother has hypertension. | hypertension | khẳng định | người thân | hiện tại | được phát biểu |
| My doctor suspects hypertension. | hypertension | khả dĩ | bệnh nhân | hiện tại | chưa chắc chắn |

Các câu và nhãn trong bảng là ví dụ do tác giả tạo để giải thích cấu trúc. Chúng không được lấy từ hồ sơ bệnh nhân hay corpus lâm sàng. Khi xây một hệ thống thật, nhóm phải định nghĩa schema, bộ nhãn, quy tắc gán nhãn và quy trình xử lý bất đồng phù hợp với intended use. Một bài toán trích xuất từ ghi chú hồi cứu và một cuộc hội thoại có phân vai không mặc nhiên dùng chung một schema tốt nhất. (Nguồn 3; 4; 9)

## Phủ định có phạm vi

Từ “không” không hoạt động như một dấu trừ có thể gắn tùy ý vào danh từ gần nhất. Hệ thống cần xác định cue phủ định đang tác động lên concept nào, trong phạm vi câu hay mệnh đề nào, và liệu concept đó có được nhận diện đúng hay không.

NegEx là một thuật toán dùng các cụm từ phủ định cùng quy tắc phạm vi để nhận diện finding hay disease bị phủ định trong discharge summaries. Nó hữu ích để hiểu một baseline có thể được xây thế nào: tìm concept, kiểm tra cue ở vùng lân cận, rồi áp quy tắc để xác định phạm vi. Phương pháp được đánh giá trên ngữ liệu và danh mục khái niệm cụ thể. Nó không tự giải quyết người nói là ai, sự kiện xảy ra khi nào, câu có tính giả định ra sao, hay mọi cách diễn đạt phủ định trong hội thoại. (Nguồn 10)

ConText mở rộng cách tiếp cận cue và scope để phân loại thêm temporality và experiencer bên cạnh negation. Trong thiết lập được nghiên cứu, các trạng thái thời gian gồm recent, historical và hypothetical, còn experiencer phân biệt bệnh nhân với người khác. Các nhãn và hiệu năng đó thuộc phạm vi annotation cùng loại báo cáo của nghiên cứu. Đặc biệt, nhận biết historical status có thể cần thông tin ngoài một trigger đơn lẻ, và quy tắc không tự động chuyển tốt sang mọi loại tài liệu. (Nguồn 3)

Vì thế, thiết kế parser phải làm rõ ít nhất ba bước có thể sai riêng rẽ. Đầu tiên là phát hiện mention. Tiếp theo là nối mention với assertion cue và xác định scope. Cuối cùng là gán context như experiencer hoặc temporality. Nếu “không” bị mất ở bước nhận dạng tiếng nói, extractor chỉ nhìn thấy một câu khẳng định. Nếu cue còn nguyên nhưng scope bị tính sai, lỗi nằm ở phép phân tích ngữ cảnh. Nếu parser đúng mà generation đổi câu, điểm sai đầu tiên lại nằm muộn hơn. Các khả năng này cần được kiểm bằng trace, không thể suy ra từ summary cuối.

## Assertion, khả năng và bất định

Trong một số nhiệm vụ clinical NLP, assertion được gán thành các lớp như present, absent, possible, conditional, hypothetical hoặc associated with someone else. Việc tách các nhãn này thành task riêng cho thấy “đã tìm thấy concept” và “đã xác định trạng thái của concept” là hai bước khác nhau. Bộ nhãn đó là quy ước annotation cho nhiệm vụ và corpus được nghiên cứu, không phải bộ phân loại bắt buộc cho tất cả hệ thống. (Nguồn 4)

Tôi khoanh tròn chữ uncertainty trên bảng rồi gạch chân một lần.

— Cái này có phải confidence của model không anh? — Minh hỏi.

— Không nhất thiết. Có ít nhất hai thứ mình đang trộn. Một là câu nói thể hiện sự không chắc chắn, như “bác sĩ nghi ngờ”. Hai là mức bất định của chính bộ dự đoán. Câu đầu là thuộc tính ngữ nghĩa của lời ghi nhận. Câu sau là điều ta ước lượng về model và phải đánh giá riêng.

Một hệ thống có thể gán câu “bác sĩ nghi ngờ tăng huyết áp” vào assertion `possible` theo schema của dự án. Nhưng điều đó không nói model có xác suất 70%, 80% hay bất cứ con số nào cho bệnh lý. Muốn gọi output của model là xác suất có ý nghĩa, ta cần định nghĩa biến cố, tập kiểm tra và đánh giá calibration thích hợp. Nhãn ngôn ngữ trong corpus không thể được đổi tên thành calibrated probability chỉ vì cả hai đều có vẻ diễn tả sự không chắc chắn. (Nguồn 3; 4)

Đây là lý do tôi muốn lưu các trường riêng thay vì nén tất cả vào một điểm confidence. Một người đọc summary cần biết điều gì được phát biểu trong nguồn, điều gì là suy luận của hệ thống, và điều gì chưa đủ bằng chứng. Nếu một model trả về xác suất cho một nhãn, con số đó nên nằm trong output dự đoán có định nghĩa riêng, không ghi đè tình thái trong câu nguồn.

## Evidence span và dấu vết nguồn gốc

Summary cuối cùng thường ngắn hơn dữ liệu đầu vào. Nếu mỗi câu trong summary không thể trỏ về đoạn hỗ trợ, người review phải tự tìm lại trong một lượng văn bản lớn. Một `evidence_span` cho phép liên kết claim với đoạn transcript hoặc ghi chú cụ thể. Nó cũng giúp dựng test: assertion của fact có khớp với assertion trong evidence hay không, người trải nghiệm có giống nhau không, và bản tóm tắt có làm mất phủ định không.

Evidence span không tự chứng minh câu nguồn đúng. Nó chỉ cho biết output đang dựa vào đoạn nào. Cần phân biệt tính truy nguyên của nguồn với tính đúng của nội dung. Trong FHIR R4, Provenance mô tả hoạt động, agent và entity liên quan đến việc tạo, sửa, xóa hoặc ký một resource. Resource này giúp ghi lại nguồn gốc, nhưng không tự xác nhận rằng assertion lâm sàng trong resource là đúng. (Nguồn 7)

Trong kiến trúc của chúng tôi, một bản nháp do AI tạo phải giữ được ít nhất input reference, bước xử lý và phiên bản liên quan, evidence span, thời điểm tạo và trạng thái review. Một clinician có thể xem văn bản đề xuất cùng đoạn nguồn, chỉnh sửa hoặc từ chối trước khi nội dung đi tiếp vào hồ sơ. Đây là quyết định thiết kế của ASCLEPIUS đang được hình thành trong câu chuyện, không phải tuyên bố rằng FHIR Provenance đã cung cấp sẵn toàn bộ luồng phê duyệt.

Tôi vẽ một đường từ transcript tới summary, rồi đặt các ô nhỏ dưới từng đoạn:

```text
Audio → ASR transcript → normalized transcript → extracted facts
      → context assembly → generated summary → validation
      → clinician review → FHIR write boundary
```

Sơ đồ này là reference design cho cuộc điều tra, không phải sơ đồ của một hệ thống đã được triển khai. Ở mỗi mũi tên, nhóm cần biết dữ liệu đầu vào và đầu ra nào được lưu, phiên bản nào đã chạy, và biến đổi nào đã xảy ra. Khi gặp sai lệch, ta so sánh từng representation để tìm bước đầu tiên không còn bảo toàn ý nghĩa. Provenance cho biết ai hay thành phần nào đã tạo hoặc sửa resource; phép kiểm ngữ nghĩa vẫn phải đánh giá sự nhất quán giữa nội dung và bằng chứng.

## Sáu giả thuyết, chưa có thủ phạm

Minh hỏi tôi nghĩ lỗi nằm ở đâu. Tôi không trả lời ngay. Transcript và summary cho thấy một mâu thuẫn, nhưng chưa cho biết nó xuất hiện ở lớp nào. Tôi viết sáu giả thuyết vào lề bảng.

1. Speech recognition có thể đã đổi hoặc làm rơi từ phủ định.
2. Chunking hoặc context assembly có thể đã loại bỏ câu trả lời hay quan hệ giữa hai lượt nói.
3. Bộ trích xuất có thể đã nhận ra entity nhưng gán sai assertion, experiencer hoặc scope.
4. Prompt hay context assembly có thể trình bày dữ kiện theo cách mơ hồ hoặc sai thứ tự.
5. Generation có thể đã tạo một claim không được hỗ trợ dù đầu vào còn nguyên.
6. Validation hoặc ranh giới ghi hồ sơ có thể đã không chặn output mâu thuẫn.

Mỗi giả thuyết cần một phép kiểm có thể phân biệt nó với các khả năng còn lại. Với ASR, so transcript tham chiếu và output tại đúng span có từ phủ định, thay vì chỉ nhìn một chỉ số tổng quát. Với assembly, giữ lại dữ liệu ở từng bước cắt đoạn, truy xuất, sắp thứ tự và truncation. Với extraction, dùng minimal pairs để kiểm riêng mention, scope, assertion và experiencer. Với generation, đóng băng model, prompt và cấu hình rồi đối chiếu từng câu với evidence. Với validation, theo dõi output sai có bị chặn trước khi trở thành bản nháp được clinician duyệt hay dữ liệu được ghi hay không. Một nghiên cứu đánh giá ASR cho digital scribe trên 36 cuộc hội thoại chăm sóc ban đầu cho thấy sai số phiên âm và gán người nói có thể khác nhau giữa các mô hình. Kết quả đó thuộc corpus và điều kiện ghi âm của nghiên cứu, nên chỉ củng cố lý do phải kiểm ASR như một lớp riêng. Nó không xác định nguyên nhân của sự cố trong truyện. (Nguồn 11; 6)

Những khả năng ấy không loại trừ lẫn nhau. ASR có thể làm sai transcript, extraction có thể tiếp tục gắn sai context, rồi validation lại không bắt được mâu thuẫn. Ta cần tìm điểm sai lệch đầu tiên và tiếp tục kiểm tra các gate phía sau, thay vì buộc mọi lỗi vào một nhãn duy nhất.

NIST AI Risk Management Framework đưa ra các chức năng GOVERN, MAP, MEASURE và MANAGE như một khung tự nguyện để tổ chức việc quản trị rủi ro. Tôi dùng cách phân rã này như một lời nhắc rằng nhóm cần mô tả bối cảnh, xác định rủi ro, đo lường và quản lý chúng. Framework không phải chuẩn clinical NLP và cũng không chứng nhận hệ thống an toàn. (Nguồn 8)

## Một fixture nhỏ không trả lời thay cuộc điều tra

Ngoài tình huống hư cấu của Sơn và Minh, một fixture kỹ thuật độc lập dùng sáu câu tiếng Anh ngắn do tác giả tạo. Mỗi câu đều có từ `hypertension`, nhưng lần lượt diễn đạt khẳng định, phủ định, người thân, quá khứ, nghi ngờ và giả định. Script chỉ kiểm tra sự xuất hiện của chuỗi từ rồi trả lại entity. Các thuộc tính context trong output được gán thủ công, không phải dự đoán của mô hình.

Lần chạy cục bộ bằng Python standard library cho cùng một giá trị entity-only là `hypertension` ở cả sáu record, trong khi sáu tuple context vẫn phân biệt được. Đây là kết quả thực thi thật trên fixture tổng hợp. Nó kiểm tra một mệnh đề hẹp về mất thông tin trong biểu diễn chỉ chứa entity; nó không đo chất lượng extractor, không đánh giá model lâm sàng và không xác định nguyên nhân của sự cố AI Scribe hư cấu. (Nguồn 9)

Fixture làm rõ một lựa chọn representation trước khi xây model. Nếu đầu vào downstream chỉ có tên entity, các bước sau không thể khôi phục chắc chắn những khác biệt đã bị loại bỏ. Nhưng tuple context được gán nhãn bằng tay, câu ngắn và viết bằng tiếng Anh. Nó không cho biết parser sẽ xử lý scope phức tạp, coreference, lỗi nhận dạng tiếng nói hay bất đồng giữa annotator ra sao. Kết quả chỉ minh họa các record này.

## Từ bảng trắng đến phép đo có thể bảo vệ

Tôi quay lại hai cửa sổ ban đầu. Summary sai vẫn nằm đó. Chúng tôi chưa biết ASR có giữ nguyên câu trả lời không, chưa xem dữ liệu context đã ghép, cũng chưa thấy validation có những điều kiện gì. Vì vậy tôi không cho sửa thêm prompt trong lúc này. Nếu thay đổi input hoặc cấu hình trước khi lưu trace, ta sẽ mất một phần khả năng tái lập chính trạng thái lỗi.

— Em lưu lại toàn bộ từng bước nhé — tôi nói. — Đầu vào, transcript ASR, nội dung sau chuẩn hóa, facts đã trích, prompt đúng byte, output và quyết định validator. Gắn phiên bản cho mỗi bước. Mình tìm nơi đầu tiên ý nghĩa đổi, rồi mới chọn cách sửa.

Minh mở laptop và ghi việc cần làm. Tôi thêm vào bảng một câu ngắn: **bản nháp không tự trở thành fact**.

Đó là quyết định đầu tiên của ASCLEPIUS. Nội dung do AI tạo phải mang theo nguồn, context và trạng thái review trước khi có thể đi vào một workflow lâm sàng. Còn câu hỏi về summary kia vẫn mở. Phủ định đã mất ở transcript, bị gắn sai trong extraction, bị đảo khi generation, hay chỉ lọt qua một validator quá yếu? Chúng tôi cần trace trước khi biết.

## Tài liệu tham khảo

- **\[3\]** Harkema H, Dowling JN, Thornblade T, Chapman WW. ConText: An algorithm for determining negation, experiencer, and temporal status from clinical reports. Journal of Biomedical Informatics. 2009;42(5):839–851. <https://doi.org/10.1016/j.jbi.2009.05.002>. Full text: <https://pmc.ncbi.nlm.nih.gov/articles/PMC2757457/> (retrieved 2026-12-12), Methods §§3.1–3.5; Discussion. Primary method/evaluation source for context properties. Describes negation, temporality (recent, historical, hypothetical) and experiencer (patient/other) using trigger terms and scope. Authors report limits for historical status and portability; their six report types and annotations do not establish performance for conversational AI Scribe transcripts. (nguồn).
- **\[4\]** Uzuner Ö, South BR, Shen S, Duvall SL. 2010 i2b2/VA challenge on concepts, assertions, and relations in clinical text. Journal of the American Medical Informatics Association. 2011;18(5):552–556. <https://doi.org/10.1136/amiajnl-2011-000203>. Full text: <https://pmc.ncbi.nlm.nih.gov/articles/PMC3168320/> (retrieved 2026-12-12), Abstract and task descriptions. Task definition and annotated corpus description for clinical concept, assertion and relation extraction. Assertion labels include present, absent, possible, conditional, hypothetical and someone-else-associated. The shared-task annotation scheme is not a universal ontology or proof that these labels suffice for all workflows. (nguồn).
- **\[5\]** Roberts A, Gaizauskas R, Hepple M, Davis N, Demetriou G, Guo Y, Kola J, Roberts I, Setzer A, Tapuria A, Wheeldin A. The CLEF corpus: semantic annotation of clinical text. AMIA Annual Symposium Proceedings. 2007. PMID 18693834. <https://pubmed.ncbi.nlm.nih.gov/18693834/> (retrieved 2026-12-12), Abstract and annotation discussion. Clinical-text annotation reference supporting the distinction between text mentions and structured semantic annotations. The paper is not an evaluation of the fictional system or its proposed schema. Consult full text and exact terminology before making detailed claims. (nguồn).
- **\[6\]** Zhou L, Blackley SV, Kowalski L, et al. Analysis of Errors in Dictated Clinical Documents Assisted by Speech Recognition Software and Professional Transcriptionists. JAMA Network Open. 2018;1(3):e180530. <https://doi.org/10.1001/jamanetworkopen.2018.0530>. Full text: <https://pmc.ncbi.nlm.nih.gov/articles/PMC6203313/> (retrieved 2026-12-12), Abstract, Methods, Results and Discussion. Study of errors in dictated clinical documents and editing stages, including semantic error categories. It motivates treating ASR as a testable upstream component and retaining review; its workflow, sample and software are specific to the study and not directly generalizable to ambient scribe systems. (nguồn).
- **\[7\]** HL7 FHIR Release 4, Provenance resource, version 4.0.1. <https://hl7.org/fhir/R4/provenance.html> (retrieved 2026-12-12), Scope and Usage; Boundaries and Relationships. Normative reference for provenance as a record of activity, agents and entities involved in creating, revising, deleting or signing a resource, enabling investigation of origin and trustworthiness. FHIR Provenance does not itself validate the semantic truth of a clinical assertion. (nguồn).
- **\[8\]** National Institute of Standards and Technology. Artificial Intelligence Risk Management Framework (AI RMF 1.0). NIST AI 100-1. 2023. <https://doi.org/10.6028/NIST.AI.100-1> (retrieved 2026-12-12), §1 and Core functions GOVERN, MAP, MEASURE, MANAGE. Voluntary framework supporting a structured risk decomposition and measurement plan. It does not prescribe a clinical NLP architecture, certify a product, or substitute for clinical evaluation. (nguồn).
- **\[9\]** Stdout artifact from rerunning the local experiment output with Python standard library. Six handcrafted synthetic records produce one entity-only value and six manually assigned context tuples. This verifies only the fixture behavior, not a clinical model or the fictional incident. (quan sát cục bộ từ thí nghiệm).
- **\[10\]** Chapman WW, Bridewell W, Hanbury P, Cooper GF, Buchanan BG. A simple algorithm for identifying negated findings and diseases in discharge summaries. Journal of Biomedical Informatics. 2001;34(5):301–310. <https://doi.org/10.1006/jbin.2001.1029>. PubMed: <https://pubmed.ncbi.nlm.nih.gov/12123149/> (retrieved 2026-12-12), Abstract and Methods. Verified primary NegEx source. Describes regular-expression negation phrases, filtering false cues and limiting cue scope, evaluated on indexed findings in discharge summaries. It does not solve speaker attribution, general temporal reasoning, or arbitrary conversational context. DOI and bibliographic metadata verified against PubMed. (nguồn).
- **\[11\]** Tran BD, Mangu R, Tai-Seale M, Elston Lafata J, Zheng K. Automatic speech recognition performance for digital scribes: a performance comparison between general-purpose and specialized models tuned for patient-clinician conversations. AMIA Annual Symposium Proceedings. 2022;2022:1072–1080. PMID 37128439. <https://pmc.ncbi.nlm.nih.gov/articles/PMC10148344/> (retrieved 2026-12-12), Abstract, Methods and Results. Verified primary evaluation comparing four general-purpose and specialized ASR models on 36 primary-care conversations, reporting word error rates and word-level diarization error rates. Corpus and recording conditions bound the results. This source supports investigating ASR as a separate stage, not the fictional incident's root cause. Author, title, venue, year and PMID verified against PubMed and the linked full text. (nguồn).