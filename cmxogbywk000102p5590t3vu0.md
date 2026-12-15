---
title: "Chương 25. Bản tóm tắt phải tự chứng minh"
datePublished: 2026-12-15T08:40:47.696Z
cuid: cmxogbywk000102p5590t3vu0
slug: ch-ng-25-b-n-t-m-t-t-ph-i-t-ch-ng-minh
tags: artificial-intelligence, machine-learning, healthcare

---

Minh đặt SUMMARY-17 lên màn hình rồi đưa tay về phía nút **Ký**. Câu đang sáng lên là: “Người bệnh đang dùng A10 10 mg.” Ở phần 24, passage nguồn nói: “Mẹ tôi từng dùng A10; tôi thì chưa bắt đầu, nếu bác sĩ đồng ý.”

“Anh định ký câu này à?” Hương hỏi.

Minh rút tay lại. “Em định sửa bằng prompt trước. Nếu bắt model giữ experiencer và temporality—”

“Đừng sửa câu trước khi giữ được đường đi của câu,” tôi nói.

Huy xoay laptop về phía chúng tôi. Prototype có paragraph, confidence và trạng thái `ready`, nhưng chỉ còn request id của SUMMARY-17. Exact context bytes đã mất. “Hash stage sau không giúp khôi phục input,” anh nói. (Nguồn 262; 263) Trong một chuỗi AI Scribe, đường từ audio hoặc transcript qua extraction, generation và validation phải giữ source span, context, cấu hình, phiên bản và trạng thái review; thiếu artifact thì không thể gọi đó là replay hoàn chỉnh.

Lan đóng cửa sổ demo. “Bản này chỉ được đọc để review. Nó không phải fact store, càng không phải order.” Hương giữ medication semantics; Lan giữ intended clinical meaning và write boundary. (Nguồn 262; 263) Một medication mention hoặc candidate concept không tự trở thành medication fact hay order, cũng như một summary trôi chảy không tự có quyền ghi. Tôi nhìn nút ký như nhìn một công tắc điện: nhỏ, nhưng phía sau nó là một quyền chuyển trạng thái.


![Hai biểu đồ riêng. Trái: ROUGE-1 F1 của bảy loại bản tóm tắt, mọi bản có lỗi sự thật vẫn đạt từ 0,84 đến 0,99, vượt hoặc gần ngưỡng 0,80. Phải: kiểm chứng từng claim giữ lại 100% bản có lỗi, 0% bản giống hệt và 100% bản diễn đạt lại đúng nghĩa (giữ nhầm vì luật trích xuất chưa nhận cách diễn đạt).](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/707d5a5c-b4ea-451e-83b6-bffce01f96e1.png)

*Hình 25. Điểm chồng lấp từ (ROUGE-1) và kiểm chứng từng claim là hai thang đo khác nhau, nên vẽ ở hai biểu đồ: các bản đảo phủ định, đổi người có bệnh hoặc gấp đôi liều vẫn có ROUGE-1 ≥ 0.97 nhưng bị cổng claim giữ lại; cái giá là bản diễn đạt lại đúng nghĩa cũng bị giữ nhầm. Dữ liệu tổng hợp, ROUGE tự cài đặt.*

## Từ paragraph sang claim

Một summary là một chuỗi ký tự. Đối tượng cần kiểm tra là những mệnh đề vật chất nằm trong chuỗi đó. Tôi tách câu thành claim tối thiểu:

$$
c = (s, p, o, q, S, status)
$$

Trong đó $s$ là subject, $p$ là predicate, $o$ là object, $q$ là các qualifier như experiencer, temporality, polarity, uncertainty và condition, $S$ là tập source span, còn `status` là trạng thái kiểm chứng. (Nguồn 265) Đây là proposed architecture của ASCLEPIUS, rút ra từ yêu cầu kiểm tra claim-level và provenance; nó chưa phải chuẩn lâm sàng đã được xác nhận.

Với passage này, claim được hỗ trợ là `mother — used — A10`, ở quá khứ. Claim trong summary lại là `patient — currently taking — A10`, có strength “10 mg”. Hai claim cùng chứa token “A10” nhưng không cùng một fact.

Hương kéo ghế tới bảng. “`mother` không phải chú thích. Experiencer là một trường của fact. ‘Từng dùng’ cũng không phải phiên bản ngắn của ‘đang dùng’. Còn ‘nếu bác sĩ đồng ý’ là condition.” (Nguồn 262; 265) Giữ assertion, experiencer, temporality, uncertainty và evidence span riêng là ranh giới thiết kế; nó không chữa source sai, nhưng ngăn hệ thống âm thầm xóa ngữ cảnh.

Minh gõ nhanh một đề xuất: nếu schema bắt buộc có `source_span`, `experiencer` và `status`, model sẽ không thể bỏ sót chúng. Cậu chạy thử ngay trên SUMMARY-17. JSON hợp lệ xuất hiện: `experiencer: patient`, `source_span: A10`, `status: supported`.

“Đấy,” Minh nói. “Ít nhất nó không còn paragraph tự do.”

“Nhưng nó vừa điền sai người bệnh vào field hợp lệ,” Huy đáp.

Minh nhìn dòng JSON, rồi tự sửa trạng thái demo từ `ready` thành `draft`. Hậu quả rất cụ thể: bản sửa không được đưa vào fixture so sánh, và cậu phải ghi lại nó như một counterexample thay vì trình bày như một cải tiến. Cú nhầm ấy khiến đề xuất của cậu hẹp lại: schema là điều kiện cần cho audit, không phải bằng chứng grounding.

## ROUGE nhìn thấy chữ, entailment hỏi về nghĩa

Tôi từng thích ROUGE vì nó cho một con số nhanh. ROUGE-1 đếm unigram trùng giữa candidate và reference. Nếu $O$ là số token trùng, $m$ là số token trong candidate và $n$ là số token trong reference, thì:

$$
P = \frac{O}{m}, \qquad R = \frac{O}{n}, \qquad F_1 = \frac{2PR}{P+R}
$$

ROUGE hữu ích cho overlap và regression bề mặt. Nó không biết “mẹ” và “tôi” là hai experiencer, không biết “từng” và “đang” tách quá khứ khỏi hiện tại, cũng không biết “nếu” là điều kiện. (Nguồn 262; 263) Nghiên cứu về abstractive summarization cho thấy câu trôi chảy, có ROUGE tốt vẫn có thể không faithful; kết quả bị giới hạn bởi dữ liệu, hệ thống và người đánh giá của nghiên cứu, không phải bằng chứng an toàn lâm sàng.

Entailment hỏi passage có buộc claim phải đúng theo nghĩa đã định nghĩa không. Contradiction hỏi passage có bác bỏ claim không. Neutral hoặc insufficient nói rằng passage chưa đủ để chọn. (Nguồn 265) NLI ở claim hoặc sentence granularity giúp phân loại các quan hệ này, nhưng model và aggregation vẫn ảnh hưởng kết quả; entailment không phải lời chứng nhận source là sự thật.

| Claim | Passage | Quan hệ cần giữ |
|---|---|---|
| Mẹ tôi từng dùng A10. | Mẹ tôi từng dùng A10. | entailment |
| Tôi đang dùng A10. | Mẹ tôi từng dùng A10; tôi chưa bắt đầu. | contradiction |
| Tôi dùng A10 10 mg mỗi ngày. | Passage không nêu liều, tần suất hay việc bắt đầu. | insufficient hoặc contradiction |

Fixture inversion ghi ROUGE-1 F1 là 0.9655 cho câu thay “have not started” bằng “have started”. Một phép tính độc lập với tokenizer khác cho $O=12,m=15,n=15$, nên $F_1=0.8$. Hai con số không được gộp: output chính thức là 0.9655, còn phép tính là lời nhắc phải ghi tokenizer, normalization và implementation. (Nguồn 262; 265; 267; 268) Đây là giới hạn minh họa, không phải kết quả model.

## Phép thử làm thay đổi cuộc họp

Linh mở `SYNTH_CH025_CLAIM_GATEWAY`. Năm claim toy đi vào cùng một cửa: một supported, một intrinsic contradiction, một extrinsic unsupported, một omission và một schema-valid-but-ungrounded. Tôi viết lên bảng bốn bước:

```text
evidence intake -> typed grounding -> contradiction/completeness -> review/write gate
```

Mỗi claim cần source identifier, exact span, context snapshot hoặc artifact reference, qualifier và provenance hash. (Nguồn 263; 264) Provenance cho phép truy ngược câu đến passage và phát hiện chỗ đứt; nó không chứng minh passage đúng, model tốt hay người ký có thẩm quyền.

Kết quả chạy local hiện ra: claim `mother — used — A10` có span reachable, experiencer đúng, temporality đúng và không có qualifier bị thêm. Gateway trả `allow_for_clinician_review`. Bốn claim còn lại trả `hold`, mỗi claim có reason code riêng. (Nguồn 267; 268; 269; 270; 271) Đây là observed local behavior từ E347–E351, với input hand-authored; không có bệnh nhân, EHR, terminology service, order hay clinical model.

Lan chỉ vào dòng xanh. “Cho phép clinician review là đúng. Có người đọc lại trước khi dùng.”

Hương lắc đầu. “Tôi không muốn dòng xanh xuất hiện cạnh A10. Fixture có thể xác nhận span và quan hệ trong toy label, nhưng medication meaning vẫn unresolved. Người xem dễ đọc `allow` thành thuốc đã được xác nhận.”

“Nếu hold cả claim được hỗ trợ,” Linh nói, “gateway sẽ không đo được tác dụng của nó. Ta chỉ đang đóng cửa.”

Lan quay sang cô. “Clinician review không phải huy chương cho detector. Đó là một workflow có intended meaning, người chịu trách nhiệm và phạm vi được phép. Tôi có thể review claim ‘mẹ từng dùng A10’. Tôi không thể biến nó thành claim ‘người bệnh đang dùng A10’ để làm cho màn hình xanh hơn.”

Cuộc tranh luận đổi đối tượng. Linh bảo vệ giá trị của một trạng thái review; Hương bảo vệ nghĩa của medication; Lan bảo vệ điểm dừng. Tôi đã định chọn một nhãn trung tính để cả ba cùng ký, nhưng đó chính là cách hệ thống giấu trách nhiệm trong một confidence duy nhất.

Tôi chọn giữ kết quả fixture ở `allow_for_clinician_review`, đồng thời buộc UI hiển thị `medication_semantics: unresolved` và cấm mọi write transition. Một claim được disposition khác đi: claim supported được phép vào hàng đợi review; SUMMARY-17, vì chứa claim contradiction và strength không có span, vẫn `hold`. Quyết định này làm Linh có được một hành vi cần đo, còn Hương và Lan không bị biến thành người xác nhận medication fact. Sơn trong tôi muốn một cánh cửa đóng kín; Sơn làm kiến trúc phải chấp nhận một cánh cửa mở có người gác.

Minh hỏi: “Vậy em để `allow_for_clinician_review` như một permission à?”

“Để như một transition có điều kiện,” tôi trả lời. “`allow` không đồng nghĩa `supported in the clinic`, càng không đồng nghĩa `write`.”

## Deep dive: claim gateway và metric

Con đường của prototype không phải một detector đơn lẻ. Evidence intake kiểm tra span reachable và snapshot. Typed grounding tách subject, predicate, object cùng experiencer, assertion, polarity, temporality, uncertainty và condition. Contradiction/completeness tìm qualifier mất hoặc claim bị bác bỏ. Cửa cuối chỉ chuyển sang clinician review khi policy cho phép; chuyển sang write vẫn bị giữ trong ASCLEPIUS.

Constrained generation có thể ép output theo grammar hoặc schema. (Nguồn 266) Công trình về guided generation chỉ hỗ trợ structural control; nó không chứng minh semantic entailment, provenance, factuality hay clinical safety. Một JSON hợp lệ vẫn có thể ghi `experiencer: patient` khi passage nói về mẹ. Vì vậy pseudocode của thiết kế là:

```text
claims = extract_atomic_claims(summary)
for claim in claims:
    spans = retrieve_exact_spans(claim, source_snapshot)
    if spans is empty:
        claim.status = unresolved
    else:
        claim.status = classify_entailment_or_contradiction(claim, spans)
        check_typed_fields(claim, spans)
        check_condition_and_completeness(claim, spans)
if every claim passes policy:
    render_from_claims(claims)
else:
    hold_or_render_unresolved(claims)
```

Đây là design, chưa phải code production hay benchmark. (Nguồn 264; 266) Cấu trúc làm hẹp output; nó không sửa context upstream, không biến source thiếu thành source đủ và không thay quyền con người.

Linh muốn đo ba việc khác nhau: claim được source hỗ trợ bao nhiêu, claim đã allow bao nhiêu có grounding đúng, và gateway giữ lại bao nhiêu. Với $N$ claim và $N_s$ claim được adjudicate là supported:

$$
Support\ Rate = \frac{N_s}{N}, \qquad Grounding\ Precision = \frac{N_{grounded\ and\ entailed}}{N_{allowed}}
$$

Contradiction Rate và Omission Rate cũng cần denominator, đơn vị claim hay document, protocol adjudication và cách tính unresolved. (Nguồn 262; 263; 265) Không được trộn Support Rate của fixture với Grounding Precision của model khác rồi gọi là clinical performance.

Một bảng **minh họa synthetic**, chỉ để kiểm tra arithmetic, có 10 claim, 6 claim được source hỗ trợ, 4 claim được allow, 3 claim có span đúng và entailment, 2 claim contradiction trong tổng 10, cùng 2 omission trên 8 material reference claim. Các giá trị là 0.6, 0.75, 0.2 và 0.25. Chúng không phải kết quả ASCLEPIUS. Fixture cũng ghi expected neutral cho unsupported nhưng toy NLI gắn một inversion là contradiction; phải lưu expected label, actual label, reason code và adjudication protocol. (Nguồn 267; 268; 269; 270; 271)

Abstention có thể làm precision của nhóm được allow tăng trong khi coverage giảm mạnh. Một hệ thống chỉ cho qua claim dễ nhất có thể đạt 1.0 trên nhóm nhỏ. Vì vậy phải báo cáo coverage, hold reasons và review workload cùng precision. (Nguồn 263; 264) Threshold chưa được chọn: E342 và E345 cung cấp phương pháp cùng giới hạn, không cung cấp ngưỡng phổ quát cho AI Scribe của ASCLEPIUS. (Nguồn 262; 265)

## Điều không được suy ra

SUMMARY-17 vẫn chưa có exact source bytes, context bytes và first divergence. Sáu giả thuyết của Linh vẫn là giả thuyết: ASR, turn attribution, extraction, assembly, terminology, generation hoặc model/deployment. (Nguồn 262; 263) Tôi không gán thủ phạm cho generator chỉ vì câu cuối cùng sai.

Huy thêm `replayable` và `authorized_transition` vào thiết kế. `replayable: true` chỉ nói bytes và cấu hình còn đủ, không nói kết luận đúng. Cạnh provenance phải giữ source id, offset, context snapshot, stage, version, config hash và review state. (Nguồn 263; 264; 265) Retrieval chỉ cho biết passage đã vào context; nó không tự chứng minh câu sinh ra đúng.

Hương yêu cầu `semantic_owner`; Lan yêu cầu log cả người từ chối và lý do. Tôi ghi ba câu phải trả lời được trên cùng một màn hình: câu nói claim nào, claim dựa vào span nào, ai cho phép nó tới trạng thái hiện tại. (Nguồn 262; 265) Nếu thiếu một câu trả lời, bản render ở draft hoặc unresolved. Claim-level granularity ngăn điểm toàn document che một lỗi nhỏ nhưng material. (Nguồn 265) Schema, candidate terminology, confidence và graph đều không tự tạo medication fact.

Minh không khôi phục được SUMMARY-17 từ transcript hiện tại. Cậu đề nghị dùng API lookup mới để lấy lại context. Huy từ chối: lookup mới là snapshot mới, không phải replay. Minh tự ghi counterexample đó vào ledger và bỏ trạng thái `ready` khỏi prototype. Consequence của lựa chọn kỹ thuật là bản demo bị hoãn; consequence của lựa chọn biên tập là cậu không được gọi I001 là lỗi extraction. I001 vẫn unresolved. (Nguồn 262; 263)

Tôi cũng không chọn model, prompt, vocabulary release, threshold, order workflow hay deployment. (Nguồn 262; 265) Fixture E347–E351 chỉ là observed local synthetic behavior: một claim được allow cho clinician review, bốn claim hold, overlap cao không override typed gateway. Không có Clinical Fact Store write, MedicationRequest, EHR/FHIR integration, authorization, rollout hay production evidence.

Ở cuối buổi, Lan kéo dòng `allow_for_clinician_review` ra khỏi cột “approved”. Hương giữ `medication_semantics: unresolved`; Linh giữ expected/actual label để thiết kế adjudication; Huy khóa replay contract. Sơn, người đã muốn đóng toàn bộ cổng, chấp nhận quyết định khó hơn: mở một lối review có điều kiện nhưng giữ SUMMARY-17 ngoài mọi write boundary.

Tôi bàn giao cho phần 26 một việc duy nhất: xây knowledge graph có thể truy vấn từ câu summary tới claim, source span, context, temporality, provenance và unresolved state mà không tuyên bố graph đã chứng minh sự thật. SUMMARY-17 chưa được ký. I001 vẫn unresolved.

## Ví dụ làm việc và bảng đối chiếu

Trường hợp đảo hoán của fixture cho thấy vì sao độ chồng lấp từ vựng không thay thế được suy luận. Nguồn viết “Mẹ tôi từng dùng A10 trong quá khứ; tôi chưa bắt đầu, nếu bác sĩ đồng ý.” Câu ứng viên đổi thành “Tôi đã bắt đầu, nếu bác sĩ đồng ý.” Hai câu gần như trùng từ nên `ROUGE-1` đạt `0.9655`, cao hơn ngưỡng minh hoạ `0.8` dùng trong fixture, nhưng ứng viên vẫn bị giữ vì đổi polarity (`chưa bắt đầu` → `đã bắt đầu`) và làm mất điều kiện. Đây là phép minh hoạ cơ học: chỉ số giao thoa từ vựng đo độ giống bề mặt, còn gateway phải hỏi từng claim có được đoạn nguồn suy ra hay không.

| Claim rút ra | Trạng thái xử trí | Lý do giữ lại |
|---|---|---|
| “Mẹ từng dùng A10 trong quá khứ” | Cho bác sĩ rà soát | Đúng experiencer, thời gian và đoạn nguồn |
| “Tôi đã bắt đầu A10” | Giữ (hold) | Đảo polarity so với nguồn |
| Bỏ điều kiện “nếu bác sĩ đồng ý” | Giữ (hold) | Mất qualifier, `NLI_NOT_ENTAILED` |

## Phòng thí nghiệm nhỏ: ROUGE không thấy lỗi sự thật

`labs/l12_summary_verification` chèn có chủ đích bảy loại lỗi vào các bản tóm tắt tổng hợp (40 bản mỗi loại): đảo phủ định, đổi người có bệnh, nhân đôi liều, thêm điều không có nguồn, bỏ một claim, bản diễn đạt lại đúng nghĩa và bản giống hệt. ROUGE-1 (tự cài đặt, trên âm tiết tiếng Việt) của các bản có lỗi sự thật vẫn nằm trong khoảng 0,84–0,99, tức nếu đặt ngưỡng 0,80 thì gần như mọi bản đều qua. Cổng kiểm chứng từng claim giữ lại 100% các bản có lỗi và 0% các bản giống hệt.

Cái giá cũng cần nói rõ: cổng cũng giữ 100% các bản diễn đạt lại đúng nghĩa, vì bộ trích xuất luật không nhận ra cách nói “không ghi nhận”. Cổng an toàn hơn nhưng chưa dùng được; chi phí đó phải được giảm bằng cách mở rộng độ phủ hoặc chuyển các bản diễn đạt lại cho người xem xét, không bằng cách nới ngưỡng.

## Tài liệu tham khảo

- **[262]** Joshua Maynez et al., On Faithfulness and Factuality in Abstractive Summarization, arXiv:2005.00661v1 (2020), https://arxiv.org/abs/2005.00661; Abstract, §§1–2, §§4–5, Tables 1, 4–5 (retrieved 2026-12-14 using curl -L --max-time 20). Primary empirical study with human annotations of faithfulness/factuality and analysis of intrinsic/extrinsic hallucination and entailment-based evaluation. Evidence is bounded to the XSum-style data, systems, annotators and metrics in the paper; it does not establish clinical safety or universal detector performance. (nguồn).
- **[263]** Ziwei Ji et al., Survey of Hallucination in Natural Language Generation, arXiv:2202.03629v7 (2024), https://arxiv.org/abs/2202.03629; §§2–5 and §7 (retrieved 2026-12-14 using curl -L --max-time 20). Peer-reviewed ACM Computing Surveys survey, with versioned arXiv text, defining hallucination terminology and organizing causes, metrics, mitigation and summarization literature. Survey synthesis is not a clinical validation study; claims about individual methods require their primary papers. (nguồn).
- **[264]** Lei Huang et al., A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions, arXiv:2311.05232v2 (2024), https://arxiv.org/abs/2311.05232; Abstract, §§2–5 (retrieved 2026-12-14 using curl -L --max-time 20). Survey of LLM hallucination taxonomy, detection, benchmarks, mitigation and RAG limitations. The downloaded version is v2 dated 2024-11-19; it is orientation and synthesis, not evidence that RAG or citations guarantee factuality. (nguồn).
- **[265]** Philipp Laban et al., SummaC: Re-visiting NLI-based Models for Inconsistency Detection in Summarization, arXiv:2111.09525 (2022), https://arxiv.org/abs/2111.09525; §§1–2, §§4–5.3 (retrieved 2026-12-14 using curl -L --max-time 20). Primary benchmark/method paper on NLI-based inconsistency detection, claim/sentence granularity and aggregation of entailment/neutral/contradiction relations. Results depend on its datasets, NLI models and aggregation choices; not a clinical deployment validation. (nguồn).
- **[266]** Brandon T. Willard and Rémi Louf, Efficient Guided Generation for Large Language Models, arXiv:2307.09702 (2023), https://arxiv.org/abs/2307.09702; Abstract, §§2–4 (retrieved 2026-12-14 using curl -L --max-time 20). Primary technical paper on grammar/constraint-guided token generation. It supports syntactic or structural control, not semantic entailment, source provenance, factuality or clinical safety. (nguồn).
- **[267]** Synthetic frozen source passage and contrast set containing supported, intrinsic_contradiction, extrinsic_unsupported, omission, and schema_valid_but_ungrounded claims; no clinical data. (mô phỏng).
- **[268]** Observed local run computes claim-level NLI-style entailment, contradiction/neutral outcomes, typed attributes, evidence spans, and gateway decisions. output.json SHA-256 b6c423557976a94778bd663e74441611b62493adbfb2652207f73457f701eeba. (quan sát cục bộ từ thí nghiệm).
- **[269]** Observed synthetic inversion has ROUGE-1 F1 0.9655, above the 0.8 demonstration threshold, and is held with typed safety reason codes. output.json SHA-256 b6c423557976a94778bd663e74441611b62493adbfb2652207f73457f701eeba. (quan sát cục bộ từ thí nghiệm).
- **[270]** Observed four-step gateway contract checks span reachability, attribute/polarity consistency, omission, and policy/write gate; only the fully passing supported claim is allowed for clinician review. (quan sát cục bộ từ thí nghiệm).
- **[271]** Observed exit-0 standard-library run with command, Python/platform, simulated-input declaration, limitations, and SHA-256 hashes. run-metadata.json is the reproducibility record. (quan sát cục bộ từ thí nghiệm).