---
title: "Chương 21. Không có nghĩa là không"
datePublished: 2026-12-15T08:40:26.620Z
cuid: cmxogbinx000002mb063258pk
slug: ch-ng-21-kh-ng-c-ngh-a-l-kh-ng
tags: artificial-intelligence, machine-learning, healthcare

---

Minh đặt một ô JSON lên màn hình rồi lùi ghế ra sau như thể cái ô ấy có thể phát nổ.

```json
{
  "concept": "hypertension",
  "surface_form": "tăng huyết áp"
}
```

Lan không nhìn dòng tiếp theo, vì không có dòng tiếp theo. Cô cầm bút, viết lên bảng bốn từ đã mang từ buổi review trước sang: **không — mẹ — đã từng — có thể**.

“Ai?” cô hỏi.

“Chưa biết,” Minh nói.

“Khi nào?”

“Chưa biết.”

“Khẳng định hay phủ định? Chắc đến đâu?”

Minh nhìn sang tôi. Tôi nhớ ô màu vàng ở cuối buổi trước: candidate `hypertension`, trạng thái `held`, bằng chứng chưa đủ. Chúng tôi đã đặt một trace plan từ audio, ASR, lượt nói, extraction, generation đến validation. Nhưng packet hư cấu không cho phép chỉ ra tầng đầu tiên làm nghĩa thay đổi. I001 vẫn là *root cause chưa xác định*. Không có gì trong ô JSON mới biến một gói thiếu artifact thành một lời giải.

“Em có thể thêm `assertion = affirmed` làm mặc định,” Minh nói. “Ít nhất schema sẽ đầy đủ.”

“Đầy đủ hình thức không làm đầy đủ ý nghĩa,” Lan đáp. “Nếu câu là ‘không có tăng huyết áp’, em vừa đổi phủ định thành bệnh. Nếu là ‘mẹ tôi có tăng huyết áp’, em vừa đổi mẹ thành bệnh nhân. Nếu là ‘đã từng’, em vừa kéo quá khứ vào hiện tại. Nếu là ‘có thể’, em vừa biến khả năng thành xác nhận.”


![Hai biểu đồ độc lập. Trái: tỉ lệ câu đúng hoàn toàn bộ năm thuộc tính, 1/8 khi chỉ nhận thực thể và 6/8 khi có phạm vi ngữ cảnh. Phải: số khẳng định sai rằng bệnh nhân hiện đang có bệnh, 9 so với 1, trên 10 thực thể mà đáng lẽ không được khẳng định.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/e6087d37-d462-4c0e-99ad-7e9d8052883a.png)

*Hình 21. Hai số đo khác bản chất nên vẽ riêng: (a) tỉ lệ câu đúng hoàn toàn, (b) số khẳng định sai trên 10 thực thể phủ định, người thân, quá khứ hoặc giả định. Chỉ 8 câu tự viết, nên khoảng tin cậy rất rộng; hình minh hoạ cơ chế, không phải đánh giá.*

## Một entity không phải một fact

Trong câu chuyện mô phỏng này, cả bốn câu đều có cùng bề mặt `tăng huyết áp`:

* “Bệnh nhân **không có** tiền sử tăng huyết áp.”
* “**Mẹ** bệnh nhân có tăng huyết áp.”
* “Bệnh nhân **đã từng** bị tăng huyết áp.”
* “**Có thể** bệnh nhân bị tăng huyết áp.”

Lan gọi từng câu là một *minimal pair* mở rộng: giữ concept, thay phần ngữ cảnh. Đây là ví dụ hư cấu, không phải nhãn vàng của bệnh nhân. Điều cần bảo vệ là bốn chiều khác nhau của một mệnh đề. `assertion` hỏi mệnh đề được khẳng định, phủ định, giả định hay điều kiện. `experiencer` hỏi ai có tình trạng ấy. `temporality` hỏi nó thuộc hiện tại, quá khứ, tương lai hay một thời điểm chưa xác định. `uncertainty` hỏi người nói có chắc hay chỉ nêu khả năng. Nghiên cứu i2b2/VA cũng tách concept extraction khỏi assertion và relation classification, với các lớp như present, absent, possible, conditional, hypothetical và vấn đề thuộc người khác (Nguồn 221).

“Vậy `hypertension` là gì?” Huy hỏi.

“Là span được nhận ra,” Linh nói. “Chưa phải kết luận về thế giới.”

Tôi viết lại object trên bảng:

```text
concept_id: hypertension
surface_form: tăng huyết áp
assertion_status: unknown
experiencer_type: unknown
temporality_status: unknown
uncertainty_status: unknown
evidence_span: chưa đủ
review_state: held
```

Một hệ thống có thể nhận đúng chuỗi chữ mà vẫn tạo sai fact nếu bỏ qua assertion hoặc experiencer (Nguồn 221). Lan khoanh `held`. Cô không gọi nó là `negative`; chưa biết không đồng nghĩa với phủ định, và `held` không phải một kết quả lâm sàng.

## Khi “không” cần một phạm vi

Minh đưa ra giải pháp đầu tiên: tìm token `không`, rồi gắn nhãn âm tính cho entity gần nhất. Tôi vẽ một dấu ngoặc dưới câu “Không thấy tăng huyết áp, nhưng đau ngực hiện tại.”

Nếu chỉ nhìn token, `không` nằm trước cả hai entity. Nhưng nó phủ lên `tăng huyết áp`, dừng trước liên từ “nhưng”; nó không phủ lên “đau ngực hiện tại”. Đây là quan hệ giữa cue, scope và proposition, không phải một boolean dán lên entity (Nguồn 220).

ConText là một cách cổ điển để nói rõ quan hệ đó. Nó dùng giá trị mặc định, trigger, pseudo-trigger và termination. Một condition có thể bắt đầu với mặc định không phủ định, gần bệnh nhân và gần hiện tại; trigger đổi các giá trị ấy thành phủ định, lịch sử, giả định hoặc người khác. Pseudo-trigger ngăn một chuỗi chữ trông giống cue nhưng không có chức năng ngữ cảnh. Termination chặn phạm vi ở ranh giới thích hợp (Nguồn 220). Nguồn này được xây dựng trên clinical reports, nên nó giúp ta hiểu cơ chế chứ không chứng minh luật ấy đã đúng cho tiếng Việt hội thoại hay AI Scribe.

Tôi vẽ thuật toán bằng bảy bước:

1. Tìm concept span và giữ offset.
2. Tìm các cue ứng viên trong cùng câu hoặc turn.
3. Xác định hướng của cue, phạm vi cục bộ và termination.
4. Loại pseudo-trigger hoặc trigger không áp dụng.
5. Gắn assertion với proposition mà scope thật sự bao phủ.
6. Giữ cue span cùng evidence span.
7. Nếu có hai attachment hợp lý, phát `unresolved` thay vì đoán.

“Còn câu hỏi?” Lan hỏi.

Tôi viết: “Có tăng huyết áp không?” Ở đây entity xuất hiện trong câu hỏi. Việc nhận ra bệnh không đủ để phát hiện bệnh nhân có bệnh. “Nếu huyết áp tăng, hãy gọi lại” còn là điều kiện hoặc giả định. Trong câu phối hợp, termination và clause boundary có thể làm hai entity nhận hai trạng thái khác nhau. Một luật cửa sổ cố định có thể đơn giản hơn, nhưng scope quá ngắn sẽ bỏ cue; scope quá rộng sẽ nuốt proposition kế bên. ConText báo cáo khác biệt này khi so sánh termination với cửa sổ giới hạn, nhưng giới hạn của báo cáo vẫn là corpus và annotation của nó (Nguồn 220).

Minh sửa object thành ba trường:

```text
assertion_status: absent
assertion_cue: "không"
assertion_scope: ["không", "có", "tiền sử", "tăng huyết áp"]
```

Lan lắc đầu. “Scope không nên là chuỗi em tự đoán rồi bỏ source. Ghi proposition span, cue type, hướng scope, termination và lý do adjudication. Nếu không reach được artifact gốc, trường đẹp này vẫn không đủ.”

## Người nói không phải người trải nghiệm

Huy mở trace giả của buổi trước. Nó có `speaker_A`, một nhãn vô danh. Lan chỉ vào câu “Mẹ tôi có tăng huyết áp.”

“Ai nói?” cô hỏi.

“speaker_A.”

“Ai có tăng huyết áp?”

“Mẹ của speaker_A.”

Huy thêm ba trường riêng biệt: `source_speaker_id`, `clinical_role`, `experiencer_id`. Speaker là người phát âm. Clinical role là vai trò của người đó trong cuộc gặp, nếu có căn cứ. Experiencer là người mà proposition nói tới. Không trường nào được tự động thay thế trường kia.

Một bác sĩ hỏi “Mẹ chị có tăng huyết áp không?” vẫn là lượt của bác sĩ; câu trả lời tiếp theo có thể là “Không, mẹ tôi không bị.” Nếu gộp hai turn, hệ thống có thể lấy câu hỏi làm khẳng định. Nếu coi `mẹ tôi` là patient, family history biến thành patient history. Assertion classification trong shared task lịch sử đã dành lớp cho vấn đề thuộc người khác; đó là lời nhắc rằng entity và quan hệ người trải nghiệm cần được biểu diễn tách (Nguồn 221).

Linh viết lên bảng: `other != patient`, `unknown != absent`.

Tôi thêm: `speaker_A != experiencer_id`.

Những dấu bằng bị gạch chéo. Mệnh đề “mẹ tôi có tăng huyết áp” có thể được lưu như `experiencer_type = family`, `experiencer_id = relation:mother`, trong khi source speaker vẫn là `speaker_A`. Nếu quan hệ gia đình chưa xác định, ta lưu `other` hoặc `unknown` theo chính sách adjudication; không lấp bằng patient chỉ vì resource đích cần một `subject`.

## “Đã từng” và “có thể” không cùng một trục

Linh chia bảng thành hai hàng. Hàng thứ nhất là thời gian: `recent`, `historical`, `future`, `hypothetical`, `unknown`. Hàng thứ hai là mức độ xác quyết: `asserted`, `uncertain`, `reported`, `unknown`.

“Đã từng bị” đổi thời gian tham chiếu,” cô nói. “Nó không nhất thiết nói người ấy vẫn đang bị. ‘Có thể’ đổi tình trạng xác quyết. Nó không phải xác suất model, không phải calibration, và không phải risk score.”

Tôi thử một câu: “Có thể bệnh nhân đã từng bị tăng huyết áp.” Nó có ít nhất hai cue. Một thuộc uncertainty, một thuộc temporality. Nếu lưu một nhãn `confidence = 0.7`, ta đã làm mất cả hai nguồn ngôn ngữ. Con số không nói cue nào tạo ra nó, ai nói, hay mốc thời gian nào được nhắc. `historical` không có nghĩa `resolved`; `possible` không có nghĩa `present`.

Minh hỏi: “FHIR có `verificationStatus`, vậy đẩy luôn vào `Condition` được không?”

FHIR R4 `Condition` có `clinicalStatus`, `verificationStatus`, `subject`, `onset`, `recordedDate`, `asserter` và `evidence`; các trường ấy giúp biểu diễn một resource đã được mô hình hóa (Nguồn 222). Nhưng `subject` không tự chứng minh câu nguồn nói về người đó, còn `asserter` không phải experiencer của proposition. `verificationStatus` cũng không tự giải quyết scope của “không” hay thời gian của “đã từng”.

`Provenance` có thể nối target với activity, agent, thời gian, policy và reason (Nguồn 223). Nó hữu ích để truy pipeline, model/config và reviewer, nhưng metadata không tự kiểm tra nghĩa lâm sàng. `ClinicalImpression` có status, statusReason, subject, assessor, findings và supporting information (Nguồn 224), song resource mapping không thay cho sentence-level context extraction. Nếu cần thêm modifier, FHIR cho phép extension, nhưng cơ chế extension không định nghĩa sẵn ontology negation hoặc experiencer (Nguồn 225).

Lan ghi một câu dưới bảng FHIR: “Map được không có nghĩa là hiểu được.”

## Fixture nhỏ, phép tính không nhỏ

Linh kéo file `ner_scope_lab.py` lên. Đây là tám câu do nhóm tự tạo: phủ định, gia đình, lịch sử, không chắc, giả định, phối hợp và các edge case. Không có patient data, corpus ngoài hay model. Gold tuple của fixture là:

```text
(concept, assertion, temporality, experiencer, certainty)
```

Mỗi record còn phải có `evidence_span`. Fixture và gold tuple là synthetic (Nguồn 226).

“Entity-only NER làm gì?” Minh hỏi.

“Nhận concept rồi mặc định affirmed, recent, patient, certain,” Linh nói. “Đó là baseline cố ý ngây thơ.”

“ConText-style?”

“Tìm cue, áp scope, giữ bốn thuộc tính, rồi mới tạo tuple. Đây là rule extractor nhỏ để kiểm behavior, không phải hệ thống clinical NLP.”

Tôi viết công thức exact match của cả tập câu:

$$
\mathrm{EM\ accuracy}=\frac{\#\{i:\hat{T}_i=T_i\}}{N}.
$$

Ở đây $T_i$ là tập tuple synthetic của câu thứ $i$, còn $\hat{T}_i$ là tập dự đoán. Một record đúng concept nhưng sai assertion vẫn làm câu đó không exact-match. Với tám câu, entity-only đúng hoàn toàn 1 câu, nên accuracy là $1/8=0.125$. Context-scope đúng 6 câu, nên $6/8=0.75$. Output quan sát cũng ghi entity-only có 9 false-positive affirmations, context-scope có 1 (Nguồn 227; 228).

“F1 đâu?” Minh hỏi.

“Ta phải nói rõ đơn vị,” Linh đáp. “Không thể lấy exact-match accuracy rồi gọi là F1.”

Trong một ví dụ synthetic đơn giản, giả sử có 4 tuple gold và hệ thống trả 3 tuple, trong đó 2 đúng. Khi đó $TP=2, FP=1, FN=2$. Precision là $2/(2+1)=0.667$, recall là $2/(2+2)=0.5$, và

$$
F1=2\frac{PR}{P+R}=2\frac{0.667\times0.5}{0.667+0.5}\approx0.571.
$$

Đó là phép tính minh họa đã được kiểm bằng Python, không phải metric của ASCLEPIUS. Với tuple đầy đủ, “present” sai thành “possible” là một false prediction dù concept đúng. Với entity-only, false-positive affirmation đếm một tuple affirmed không có trong gold; đó là chỉ báo hành vi của fixture, không phải prevalence hay clinical harm. Script còn kiểm các record đều có evidence span và bốn thuộc tính; validation schema pass không chứng minh semantic correctness (Nguồn 227; 228; 229).

Tôi chạy lại phép tính trong REPL, không dùng thư viện ngoài:

```python
tp, fp, fn = 2, 1, 2
p = tp / (tp + fp)
r = tp / (tp + fn)
f1 = 2 * p * r / (p + r)
print(round(p, 3), round(r, 3), round(f1, 3))
# 0.667 0.5 0.571
```

## Schema phải giữ được điều chưa biết

Minh hỏi: “Nếu đã biết entity nhưng chưa biết scope, sao không để các trường còn lại là `null` rồi cho downstream xử lý?”

“Vì `null` không nói lý do,” Huy trả lời. “Nó có thể là source bị cắt, hai cue xung đột, hay reviewer chưa adjudicate.”

Chúng tôi tách `unknown` của nghĩa khỏi `unresolved` của quy trình. `held` là trạng thái bảo vệ tại write boundary; nó không phải assertion. `rejected` là quyết định review; nó cũng không phải `negative`. `accepted` chỉ có nghĩa khi chính sách review thích hợp đã được áp dụng.

Bản contract của Huy có ba lớp:

```text
semantic: assertion, experiencer, temporality, uncertainty
provenance: artifact_id, turn_id, offsets, quoted_text, source_hash, stage_versions
governance: review_state, write_eligibility, reason_codes
```

`quoted_text` giúp người đọc thấy span; offsets giúp máy quay về artifact; hash giúp phát hiện source đã đổi. Nếu source biến mất, disposition đúng là `unlocalizable` hoặc `held`, không phải “có lẽ affirmed”. Span phải chứa đủ cue và proposition: “không”, “mẹ”, “đã từng” hoặc “có thể” tùy câu. Reachability là điều kiện cần, không phải bằng chứng semantic truth.

FHIR làm rõ một giới hạn khác. `Condition.subject` buộc resource có một chủ thể, nhưng hội thoại có thể nói về bệnh nhân, mẹ, con hoặc người chưa định danh. Nếu ép mọi candidate vào patient, mapping đã thực hiện quyết định semantic mà source chưa cho phép. `asserter` không thay cho `experiencer_id`; `evidence` không tự giữ cue và scope. Extension là cơ chế lưu thêm dữ liệu, không phải ontology negation hay experiencer (Nguồn 222; 225). Provenance nối object với pipeline và reviewer, nhưng traceability hỗ trợ kiểm tra chứ không thay semantic adjudication (Nguồn 223).

Linh đề nghị reason codes như `missing_span`, `scope_conflict`, `unknown_experiencer`, `temporal_attachment_uncertain`, `uncertainty_collapse_risk` và `source_hash_mismatch`. Đây là danh sách thiết kế, chưa phải taxonomy được phê duyệt. Candidate có `scope_conflict` không bị đổi thành `affirmed` chỉ vì downstream không nhận enum mới.

Chúng tôi ghi rõ điều không được suy ra từ experiment. Tỷ lệ 0.75 không phải xác suất đúng cho bệnh án. Chín false positive không phải số ca có hại. Evidence span pass validation không nói span bao phủ đúng proposition. F1 của ví dụ bốn tuple chỉ kiểm arithmetic. Một luật chạy tốt trên “mẹ bệnh nhân” không chứng minh nó hiểu mọi cách nói về gia đình hay chuyển speaker trong hội thoại tiếng Việt.

Điều này cũng giải thích vì sao exact-match tuple khắt khe nhưng hữu ích cho fixture. Nếu một câu có ba concept và chỉ một concept bị đổi experiencer, toàn bộ tập tuple của câu không còn giống gold. Ta mất một điểm exact match, đồng thời phải nhìn vào từng tuple để biết lỗi nằm ở đâu. Micro-precision và micro-recall có thể cho bức tranh khác, nhất là khi số concept giữa các câu không đều; macro-F1 lại cho mỗi câu trọng lượng ngang nhau. Không có metric nào tự chọn được đơn vị đánh giá đúng cho clinical use. Ở đây chúng tôi chỉ dùng exact match để buộc người đọc thấy rằng một entity đúng chưa đủ, và dùng ví dụ P/R/F1 để kiểm cách tính, không để xếp hạng hệ thống.

“Vậy tại sao chạy fixture?” Minh hỏi.

“Để làm contract có thể bác bỏ,” Linh nói. “Thay đúng cue mà output không đổi sẽ lộ lỗi cụ thể. Nó tạo câu hỏi tiếp theo có artifact, không tạo niềm tin vượt quá phạm vi.”

Tôi ghi thêm: mỗi phép kiểm phải nói input nào synthetic, output nào observed, và kết luận dừng ở đâu. E282 mô tả fixture; E283–E286 mô tả output, false-positive count, schema validation và tính lặp lại. Không record nào là patient evidence. Không bước nào xác định I001.

Kết quả output fixture là deterministic và hai lần chạy byte-identical; nó chỉ hỗ trợ implementation behavior trên tám câu invent, không ước lượng clinical NLP performance (Nguồn 229; 226; 230).

## Câu không được phép đoán

Minh đưa một câu khó hơn, cũng là câu hư cấu: “Mẹ tôi đã từng có thể bị tăng huyết áp, nhưng bác sĩ nói chưa rõ là ai.”

Không ai nói ngay nhãn đúng. “Mẹ tôi” có thể gắn với condition. “Đã từng” có thể phủ proposition kế tiếp. “Có thể” có thể nằm trong cùng proposition hoặc bị câu sau sửa bằng “chưa rõ”. “Ai” mở thêm một vấn đề về experiencer. Câu này được tạo để lộ giới hạn, không để biểu diễn một bệnh nhân.

Lan không cho Linh dùng trực giác làm gold label.

“Giữ nguyên quoted text, offset, turn và hash,” cô nói. “Cho candidate ra `unresolved`, reason codes là `scope_conflict`, `experiencer_attachment_uncertain`, `uncertainty_scope_uncertain`.”

Huy thêm `stage_versions` và `extraction_config`. Sơn thêm `source_artifact_id`, `source_speaker_id`, `clinical_role`, `review_state`. Không trường nào được dùng để che việc source artifact chưa đủ.

Đây là bounded context algorithm mà chúng tôi ghi vào design note: xác định concept; gom cue; giải scope cục bộ; bind experiencer; chuẩn hóa thời gian; giữ uncertainty; kiểm span reachability; rồi phát candidate hoặc hold. Nếu hai candidate mâu thuẫn, store phải giữ cả hai hoặc giữ một unresolved bundle. `negative` không xóa `unknown`; `accepted` không được suy ra từ JSON hợp lệ; `write_eligibility` cần reason codes và authority tương ứng. Đây là thiết kế đề xuất, không phải một hệ thống đã triển khai.

Linh chỉ vào bằng chứng. Evidence span phải trỏ tới artifact, turn và offset ký tự hoặc thời gian. Span chỉ chứa “tăng huyết áp” mà bỏ “không”, “mẹ”, “đã từng” hoặc “có thể” không đủ ngữ cảnh. Span đầy đủ vẫn có thể bị adjudicate là mơ hồ; reachability là điều kiện cần, không phải bằng chứng semantic truth.

## Cửa viết và cái tên của thành phần kế tiếp

Chúng tôi đóng băng fact candidate trước khi nói về generation. Một draft được phép nói gì phải phụ thuộc vào frozen fact JSON và tập evidence span. Bốn lỗi được tách ra:

* omission: câu bỏ mất thuộc tính đã biết;
* unsupported addition: câu thêm một điều không có trong fact;
* attribute change: `historical` thành `recent`, `other` thành `patient`, hoặc `possible` thành `affirmed`;
* contradiction: câu ngược với assertion hoặc evidence.

Một câu văn trôi chảy không sửa được span bị mất. Một `Condition.code` hợp lệ không làm câu nguồn thành chẩn đoán. Một Provenance record đầy đủ không tự biến nghi ngờ thành thật. FHIR có thể là đích biểu diễn sau này, nhưng không nên là nơi đầu tiên ép ambiguity thành một resource.

Huy kéo một khung mới sang cạnh pipeline.

“Clinical Fact Store,” anh nói.

Minh nhìn object ban đầu. “Nó lưu fact thay vì entity?”

“Nó lưu candidate fact có lineage,” Huy nói. “Mỗi candidate gồm `fact_id`, concept, assertion, experiencer, temporality, uncertainty, evidence span, source speaker và role tách biệt, source hash, stage versions, review state, write eligibility và reason codes. Có thể có nhiều candidate mâu thuẫn. Không candidate nào bị gộp chỉ vì cùng concept.”

Lan cầm bút viết invariant đầu tiên:

> Mọi candidate fact phải có evidence span chạm được source artifact, source turn và các cue cần thiết để đọc đúng nghĩa.

“Còn candidate hiện tại?” tôi hỏi.

“Held,” Lan nói. “Unresolved. Chưa được viết vào EHR hay FHIR. Không phải negative, không phải accepted.”

Tôi nhìn lại bốn từ trên bảng. “Không” cần scope. “Mẹ” cần experiencer. “Đã từng” cần thời gian. “Có thể” cần uncertainty. Chúng không phải phụ chú trang trí bên cạnh entity; chúng làm nên fact mà entity chỉ mới mở đầu.

I001 vẫn ở nguyên trạng: trace plan đã lập, root cause chưa biết. Chúng tôi chưa có artifact để chọn ASR, turn attribution, context assembly, extraction, generation hay validation là nơi đầu tiên sai. Fixture local chỉ cho thấy entity-only over-assert trên tám câu tổng hợp và rule extractor xử lý được phần lớn cue trong đúng fixture (Nguồn 230); nó không giải quyết packet hư cấu của Minh.

Sơn lưu handoff cho phần 22. Huy giữ bản phác Clinical Fact Store. Lan giữ thẻ vàng trên bàn.

“Store có thể bảo toàn một fact,” tôi nói.

“Nó không thể tự phát minh ra nghĩa,” Lan đáp.

Và chúng tôi mở cuộc điều tra tiếp theo từ đúng chỗ đó: evidence span trước, document structure và context dài sau.

## Phòng thí nghiệm nhỏ: phạm vi ngữ cảnh và khẳng định sai

Tám câu tổng hợp (thí nghiệm đi kèm trong thư mục `experiments`) cho thấy cái giá của việc bỏ qua ngữ cảnh. Một bộ chỉ nhận thực thể có bộ năm thuộc tính đúng hoàn toàn ở 1/8 câu và khẳng định sai “bệnh nhân hiện đang có bệnh” ở 9 trong 10 thực thể không đáng được khẳng định; thêm phạm vi ngữ cảnh đưa các con số về 6/8 và 1/10. `labs/l09_nlp_bert` lặp lại phép so sánh trên 36 câu: luật phạm vi đạt 1,00 với các mẫu câu đã thấy, nhưng chỉ 0,50 (12 khẳng định sai trên 36) khi câu được diễn đạt theo cách mới. Với tám hay 36 câu tự viết, đây là ví dụ phản chứng về cơ chế, không phải một đánh giá. Luật tốt trên mẫu câu quen và gãy khi cách nói đổi, và đó là lý do bước tiếp theo cần mô hình học được và một bộ kiểm tra độc lập.

## Tài liệu tham khảo

- **[220]** https://pmc.ncbi.nlm.nih.gov/articles/PMC2757457/; Harkema et al., ConText (2009), retrieved 2026-12-13, §§3.1.1–3.1.4, §§3.2–3.4 Verified open full text defines contextual defaults, trigger, pseudo-trigger and termination terms, scope direction and the ConText algorithm for negation, temporality and experiencer. Limitation: clinical reports, not conversational AI Scribe or Vietnamese. (nguồn).
- **[221]** https://pmc.ncbi.nlm.nih.gov/articles/PMC3168320/; Uzuner et al., i2b2/VA challenge (2011), retrieved 2026-12-13, Abstract, Introduction, Systems, Results, Conclusions Verified open full text separates concept, assertion and relation classification and defines present, absent, possible, conditional, hypothetical and someone-else-associated classes. Limitation: shared-task corpus, not a universal ontology or current conversational benchmark. (nguồn).
- **[222]** https://hl7.org/fhir/R4/condition.html; HL7 FHIR R4.0.1 Condition, retrieved 2026-12-13, Scope and Usage and field definitions Verified normative FHIR R4 page defines clinicalStatus, verificationStatus, subject, onset, recordedDate, asserter and evidence. Structure does not infer assertion scope, experiencer, source span or truth. (nguồn).
- **[223]** https://hl7.org/fhir/R4/provenance.html; HL7 FHIR R4.0.1 Provenance, retrieved 2026-12-13, §6.3.1 Verified normative FHIR R4 page defines provenance target, activity, agent, time, policy and reason for processes influencing a resource. Metadata does not validate clinical meaning. (nguồn).
- **[224]** https://hl7.org/fhir/R4/clinicalimpression.html; HL7 FHIR R4.0.1 ClinicalImpression, retrieved 2026-12-13, Scope and Usage and field definitions Verified normative FHIR R4 page defines status, statusReason, subject, effective/date, assessor, findings and supporting information. It does not replace sentence-level context extraction. (nguồn).
- **[225]** https://hl7.org/fhir/R4/extensibility.html; HL7 FHIR R4.0.1 Extensibility, retrieved 2026-12-13, Extensibility, Safety and Modifier Extensions Verified normative guidance supports explicit extensions for additional context and modifier semantics. Extension mechanics do not define a negation or experiencer ontology. (nguồn).
- **[226]** Invented eight-sentence minimal-pair and edge-case fixture with gold tuples for assertion, temporality, experiencer, uncertainty and scope. (mô phỏng).
- **[227]** Observed local run compares entity-only NER and a ConText-style scope extractor using exact-match tuple accuracy and per-case predictions. (quan sát cục bộ từ thí nghiệm).
- **[228]** Observed local run reports false-positive affirmation counts and explicit edge-case results; inputs are synthetic. (quan sát cục bộ từ thí nghiệm).
- **[229]** Observed local run validates records requiring evidence_span plus assertion, temporality, experiencer and uncertainty. (quan sát cục bộ từ thí nghiệm).
- **[230]** Observed deterministic output from the rerunnable standard-library script; inputs remain simulated and results support implementation behavior only. (quan sát cục bộ từ thí nghiệm).
