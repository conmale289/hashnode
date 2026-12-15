---
title: "Chương 28. Người trợ lý biết dẫn nguồn"
datePublished: 2026-12-15T08:41:03.228Z
cuid: cmxogcawg000002nt1mvg2i2h
slug: ch-ng-28-ng-i-tr-l-bi-t-d-n-ngu-n
tags: artificial-intelligence, machine-learning, healthcare

---

Sáng hôm ấy, tôi đến phòng họp sớm hơn mọi người và thấy ba tấm thẻ cạnh bàn phím của Minh. Cả ba đều có dòng đầu `SUMMARY-17 — A10`. Một thẻ giữ đúng identifier nhưng nói về tài liệu cũ. Một thẻ dùng từ khác nhưng gần nghĩa. Thẻ thứ ba thuyết phục nhất chỉ thiếu một thứ nhỏ trên màn hình: bytes nguồn để mở lại.

“Em đã xếp candidate passages,” Minh nói khi bước vào. “Nếu đưa cho model, nó có thể viết được câu trả lời.”

Linh nhìn ba thẻ. “Đang tìm bằng chứng, hay đang tìm một câu nghe đúng?”

Câu hỏi nối thẳng với buổi review phần 27. Khi ấy graph chỉ được giữ ở ranh giới retrieval và review: candidate node, locator, hash, uncertainty, hold. Nó không được tự sinh clinical fact. Retrieval hôm nay đứng trước cái bẫy tương tự: passage xếp cao không phải sự thật; câu có citation chưa chắc được citation nâng đỡ.

SUMMARY-17 vẫn disputed, unresolved và đang bị giữ. I001 vẫn chưa có first divergence hay root cause. Tôi không hỏi candidate nào thắng. Tôi hỏi: “Passage này cho phép ta nói chính xác câu nào?”


![Sơ đồ bảy bước: truy vấn, BM25 cùng dense LSA trên toàn kho, hợp nhất RRF, lọc chính sách khi duyệt danh sách đã xếp hạng, ưu tiên bản mới, cổng bỏ cuộc, top-k kèm nguồn. Biểu đồ b: recall@1 sau lọc chính sách theo bốn loại truy vấn; truy vấn diễn đạt lại thất bại ở mọi bộ xếp hạng. Biểu đồ c: không lọc trả về 93 đến 94 mục của bệnh nhân khác trên 35 truy vấn, có lọc chính sách trả về 0.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/13bf3c0c-3a24-41b5-9a35-5a803565b1a0.png)

*Hình 28. Đường truy xuất RAG của phòng thí nghiệm: hợp nhất BM25 và dense bằng RRF rồi lọc chính sách khi duyệt danh sách xếp hạng, cổng bỏ cuộc. Kết quả trên kho tổng hợp cho thấy bộ lọc chính sách loại bỏ rò rỉ, còn truy vấn diễn đạt lại vẫn thất bại với mọi bộ xếp hạng; 35 truy vấn, không kết luận về chất lượng.*

## Từ từ khóa đến vector

Minh viết `A10 hiện tại bệnh nhân đang dùng?` lên bảng rồi chia ba cột: lexical, dense, hybrid.

### BM25

BM25 là hàm xếp hạng dựa trên term frequency, inverse document frequency và chuẩn hóa độ dài. Nó hữu ích với mã thuốc, mã xét nghiệm, section title và identifier. Term hiếm có sức phân biệt lớn hơn; lặp lại được saturation; tài liệu dài không thắng chỉ vì có nhiều cơ hội chứa query (Nguồn 290).

$$
\operatorname{BM25}(q,d)=\sum_{t\in q}\operatorname{IDF}(t)\frac{f(t,d)(k_1+1)}{f(t,d)+k_1(1-b+b\frac{|d|}{\operatorname{avgdl}})}.
$$

Ở đây $f(t,d)$ là số lần term $t$ xuất hiện, $|d|$ là độ dài passage, `avgdl` là độ dài trung bình, còn $k_1,b$ điều khiển saturation và length normalization. Công thức cho ta biết passage có dấu vết từ vựng nào dưới một cấu hình nào; nó không bảo đảm assertion, experiencer, temporality, consent hay quyền ghi hồ sơ (Nguồn 290; 298; 300).

Passage chứa `A10` có thể là lịch sử, phủ định, người thân, ví dụ hoặc bản ngoài purpose. Tôi ghi: `H1 — BM25 giữ identifier; proposed/not-run.`

### Dense/DPR

Minh vẽ hai encoder. Một nhận query, một nhận passage; mỗi bên trả vector. Dense Passage Retrieval dùng dual encoder đưa câu hỏi và đoạn văn vào cùng không gian rồi tìm các đoạn gần nhau (Nguồn 291). Dense retrieval có thể bắt paraphrase, nhưng vector không tự biết “before” khác “now”, “mother” khác “patient”, “rule out” khác “confirmed”, hay tài liệu được tìm kiếm có được phép dùng không. DPR không tự giữ temporality, contradiction, citation span hoặc permission (Nguồn 291; 292).

Linh khoanh thẻ thứ hai: “Semantic collision. Cùng chủ đề không có nghĩa cùng assertion.”

Tôi thêm vào candidate schema: `query_hash`, `encoder_version`, `index_version`, `document_id`, `span_locator`, `source_hash`, `available_at`, `purpose`, `access_decision`. Thiếu locator hoặc không mở được bytes thì `not-localizable/hold`, không lấp bằng memory của model.

### Hybrid và reranking

Hybrid có thể hợp nhất top-$k_l$ từ BM25 và top-$k_d$ từ dense, rồi reranker đọc sâu hơn trong candidate set. Reranker không thể phục hồi passage đã bị loại ở bước trước. Vì vậy phải khóa cùng corpus snapshot, candidate budget, availability cutoff, split, query set và metric. Đánh giá cần tách recall@k, evidence-span coverage, contradiction recall, source/section correctness, missing-lineage rate và latency. BEIR cho thấy không có phương pháp thắng mọi miền; TREC nhấn mạnh judged relevance và metric convention của collection cụ thể (Nguồn 292; 294; 293).

“BM25 + DPR + reranker = answer,” Minh viết, rồi gạch `answer`.

“Candidate pipeline,” cậu sửa. “Answer là quyền khác.”

## Corpus có mục đích

Phương vào phòng cùng các tập giấy màu. Xanh là tài liệu được phép tìm kiếm cho câu hỏi nghiên cứu; vàng chỉ dùng cho mục đích nội bộ; đỏ ngoài scope hoặc không rõ quyền.

“Index tất cả có thể làm metric đẹp hơn,” cô nói, “nhưng trộn khả năng tìm thấy với quyền sử dụng.”

Mỗi document cần source identity, version, source type, section, intended purpose, consent/access scope, effective time, available time và artifact hash. Được phép tìm kiếm không mặc nhiên được phép huấn luyện, sinh câu trả lời, chuyển cho người khác hoặc ghi hồ sơ (Nguồn 298; 299). HIPAA Privacy Rule là baseline về use/disclosure, không phải implementation specification hay bằng chứng compliance của ASCLEPIUS (Nguồn 298). WHO nêu autonomy, safety, transparency, accountability và equity, nhưng không chứng nhận model hay corpus cụ thể an toàn (Nguồn 299).

Huy chỉ vào `available_at`: “Sau cutoff thì passage chưa tồn tại đối với hệ thống.” Phương nói: “Role bị deny thì retriever trả deny, không trả score.”

Chúng tôi đề xuất fixture synthetic gồm guideline-like passage, note-like passage, bản khác version, passage ngoài purpose và artifact thiếu bytes. Allowlist, cutoff, hash và role access đều `proposed/not-run`; chưa có privacy audit hay clinical result.

## RAG không xóa hallucination

Tôi vẽ:

```text
corpus policy → versioned index → candidates → rerank/context
→ generator → atomic claim/citation audit → answer-for-review hoặc hold
```

RAG kết hợp parametric memory của generator với non-parametric memory từ index (Nguồn 293). Nhưng context trong prompt không đồng nghĩa câu được context entail. Model có thể thêm qualifier, trộn source, bỏ phủ định hoặc biến summary thành assertion mới.

Ví dụ synthetic: Passage A viết “A10 đã bị ngừng trước lần khám hiện tại ở người bệnh.” Passage B viết “Mẹ của người bệnh từng dùng A10 trong toa cũ.” Query hỏi người bệnh hiện dùng A10 không? BM25 có thể thích A10; dense có thể thích B; hybrid đưa cả hai; reranker đặt A đầu. Câu trả lời vẫn phải kiểm subject, experiencer, temporality và polarity.

Hương chặn lại: “Medication mention không phải MedicationStatement, càng không phải MedicationRequest hay order.” RAG output của ASCLEPIUS chỉ là candidate/evidence package cho review; không phải clinical fact, recommendation, write payload, order hay deployment authorization (Nguồn 293; 299; 300). FDA CDS guidance nhấn mạnh intended use và cơ sở để người dùng xem xét khuyến nghị, không phải clearance hoặc safety evidence của chúng tôi (Nguồn 300).

## Citation fidelity

Lan không chấp nhận một câu “có citation”. Cô yêu cầu bóc câu thành atomic claims. Nếu câu nói “A10 đã được ngừng ở bệnh nhân hiện tại”, citation phải chứa đúng subject, action, object và time.

Ta cần tách bốn tầng: retriever tìm source; selector chọn source/span; span entail claim gồm qualifier, polarity, experiencer và temporality; policy cho phép đưa claim vào answer-for-review. FActScore gợi ý đánh giá ở mức atomic fact, nhưng không phải clinical validation (Nguồn 295; 293). Citation có thể đúng URL nhưng sai version, đúng document nhưng sai span, hoặc đúng span nhưng câu thêm quan hệ nguồn không nói.

Fixture đề xuất có `supported`, `contradicted`, `unsupported`, `temporally-wrong`, `wrong-experiencer`, `missing-qualifier` và `source-mixed`. Lưu claim text, source ID, span locator, version, entailment state và reason code. Nếu câu gom hai source mà không gắn được từng mệnh đề, hold. SUMMARY-17 là challenge case cho quy tắc, không phải reference answer.

Retrieval evaluation cũng không phải answer evaluation. Qrels phải khóa corpus snapshot, candidate universe, relevance, hard negatives, cutoff và metric. Split có thể cần theo source, template, patient-surrogate hoặc time; random split dễ làm passage gần trùng lọt hai phía. Chunking phải kiểm section boundary, phủ định, temporal anchor và selected/dropped lineage. Ở answer, audit citation precision, coverage, unsupported addition, contradiction, omission và source mixing. Exact match hoặc fluency không chứng minh faithfulness.

Chúng tôi chưa chạy BM25, dense, hybrid, reranker, generator hay evaluator. Không có score. Chỉ một artifact thật với command, input, output, environment, exit status và hash mới được gọi là local fixture observation; nó vẫn không tự thành clinical performance.

## Abstention và risk-coverage

“Nếu retrieval không chắc, threshold bao nhiêu?” Minh hỏi.

“Chưa đặt. Trước hết phải biết không chắc là gì và ai nhận phần việc còn lại.”

Selective classification xem prediction cùng reject theo coverage và risk của case được nhận. Reject option cũng là tradeoff giữa chi phí error và chi phí từ chối (Nguồn 296; 297). Trong RAG y tế, confidence score không rõ calibration không thể là safety gate duy nhất.

Các state đề xuất: `answerable-for-review`, `insufficient-evidence`, `contradictory`, `out-of-purpose`, `not-localizable`, `stale/outside-cutoff`, `needs-human-review`. Mỗi defer cần query hash, corpus snapshot, candidates, evidence gap, reason code, uncertainty, provenance và hold state. Recipient, queue, rota, SLA, acknowledgement và fallback chưa cấu hình. Abstention không phải negative result và không tự là safety mechanism (Nguồn 296; 297; 299; 300).

Phương khóa `purpose` và `access_decision`; Huy giữ bytes, hash, snapshot, cutoff; Minh nhận protocol cùng budget; Linh giữ chunking, split, leakage; Lan giữ citation review; Hương giữ ranh giới medication.

Thẻ dense gần nhất bị loại khỏi answer-for-review vì sai thời điểm. Thẻ BM25 giữ identifier nhưng cần span và permission. Thẻ thứ ba thiếu bytes nên chỉ có thể `not-localizable/hold`.

Đó không phải retrieval result. Đó là quyết định không vượt quá điều chúng tôi biết. SUMMARY-17 vẫn unresolved vì contradiction và provenance thiếu. I001 vẫn unresolved vì chưa biết first divergence. Không có graph/RAG/clinical/deployment result, write hay order; chỉ có candidate evidence/review packet và các check `proposed/not-run` (Nguồn 293; 299; 300).

Khi mọi người rời phòng, Minh hỏi còn phải thêm gì vào pipeline.

“Một cửa,” tôi nói. “Không dẫn được từ câu đến đúng span, đúng version, đúng purpose và đúng reviewer thì cửa đó không mở.”

Handoff tiếp theo là nhiều giác quan. Nhưng trước khi ảnh, tín hiệu và văn bản được hợp nhất, mỗi mảnh vẫn phải biết thuộc về ai, có hiệu lực khi nào và được phép dùng để làm gì.

## Ví dụ làm việc: BM25, dense và hợp nhất hạng

Xét hai passage ứng viên cho truy vấn về A10. Passage A chứa đúng mã `A10` hai lần nhưng nói về mẹ của bệnh nhân; Passage B diễn đạt “thuốc huyết áp hiện tại” không chứa mã nhưng đúng bệnh nhân và đúng thời điểm. BM25 xếp A trước vì khớp từ khoá hiếm; dense xếp B trước vì gần nghĩa. Nếu hợp nhất hạng bằng Reciprocal Rank Fusion với hằng số `k = 60`: A hạng (1, 3) được `1/61 + 1/63 ≈ 0.0323`, B hạng (2, 1) được `1/62 + 1/61 ≈ 0.0325` — B nhỉnh hơn một chút, nhưng cả hai vẫn phải qua kiểm tra span, thời gian và quyền trước khi được dùng. Bài học là hợp nhất hạng chỉ sắp xếp lại ứng viên; nó không adjudicate experiencer hay polarity.

| Tầng | Câu hỏi phải trả lời | Nếu sai thì giữ lại ở đâu |
|---|---|---|
| BM25 / dense | Passage nào khớp truy vấn? | Chưa vào được danh sách ứng viên |
| Rerank theo span | Đoạn nào thực sự nâng đỡ mệnh đề? | Giữ ở trạng thái chưa đủ bằng chứng |
| Policy + consent | Passage có được phép dùng cho việc này? | Chặn trước khi sinh câu trả lời |
| Generation + audit | Từng claim có entail từ span không? | Giữ hoặc chuyển người rà soát |

## Phòng thí nghiệm nhỏ: truy xuất có lọc chính sách

Phòng thí nghiệm `labs/l11_rag` dựng một kho tổng hợp 105 đoạn và 35 truy vấn do tác giả viết với đáp án biết trước. Không lọc theo đồng ý và mục đích, mỗi bộ xếp hạng trả về 93–94 mục thuộc bệnh nhân khác trên 35 truy vấn; bộ lọc chính sách (đúng bệnh nhân, đồng ý, mục đích, thời gian) đưa con số này về 0. Bộ lọc chạy sau khi xếp hạng, khi duyệt xuống danh sách; thống kê điểm của BM25 vẫn được tính trên cả kho, nên thiết kế chặt hơn là lọc trước khi tính điểm, điều mà cài đặt tham chiếu chưa làm. Sau khi lọc, mã định danh và xét nghiệm mới nhất được tìm đúng ở top-1 với cả BM25, dense và RRF; truy vấn gọi tên thuốc đúng từ chỉ được recall@1 là 0,0 (BM25), 0,2 (dense) và 0,2 (RRF); khi lấy ba kết quả đầu thay vì một và thêm ưu tiên bản mới, RRF đạt 1,0. Số 3 ở đây là cỡ danh sách trả về, không liên quan hằng số 60 của RRF. Truy vấn diễn đạt lại thuốc hiện dùng thất bại ở mọi cấu hình (0,0). Bộ “dense” ở đây là TF-IDF cộng SVD, một mô hình yếu thay cho embedding thần kinh, nên kết quả đó không nói gì về embedding thật. Cổng bỏ cuộc dựa trên độ trùng từ từ chối đúng 40 trong 50 truy vấn không có đáp án; bộ dense không có cổng không từ chối truy vấn nào.

## Tài liệu tham khảo

- **[290]** Stephen Robertson and Hugo Zaragoza, The Probabilistic Relevance Framework: BM25 and Beyond, Foundations and Trends in Information Retrieval 3(4), 2009, DOI 10.1561/1500000019, https://www.nowpublishers.com/article/Details/INR-019; §§3–4 and Eq. (7)–(9) (retrieved 2026-12-14 using curl -L --max-time 30). Primary BM25 relevance framework; supports ranking mechanics, not truth, clinical relevance or ASCLEPIUS performance. (nguồn).
- **[291]** Vladimir Karpukhin et al., Dense Passage Retrieval for Open-Domain Question Answering, EMNLP 2020, ACL Anthology 2020.emnlp-main.550, https://aclanthology.org/2020.emnlp-main.550/; §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Primary DPR dual-encoder retrieval method; scope does not establish clinical provenance, permission filtering or ASCLEPIUS performance. (nguồn).
- **[292]** Nandan Thakur et al., BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models, NeurIPS 2021, arXiv:2104.08663, https://arxiv.org/abs/2104.08663; Abstract and §§2–5 (retrieved 2026-12-14 using curl -L --max-time 30). Heterogeneous zero-shot retrieval benchmark; supports evaluation design and domain sensitivity, not clinical use. (nguồn).
- **[293]** Patrick Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, NeurIPS 2020, arXiv:2005.11401, https://arxiv.org/abs/2005.11401; Abstract and §§2–3 (retrieved 2026-12-14 using curl -L --max-time 30). Primary RAG architecture source; does not establish citation entailment, clinical validity or safety. (nguồn).
- **[294]** Jeffrey Dalton et al., TREC Deep Learning Track, Proceedings of TREC 2019, NIST SP 500-331, https://trec.nist.gov/pubs/trec28/trec2019.html; overview and evaluation materials (retrieved 2026-12-14 using curl -L --max-time 30). Passage retrieval evaluation and judged relevance materials bounded to TREC collections and judgments. (nguồn).
- **[295]** Sewon Min et al., FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation, EMNLP 2023, ACL Anthology 2023.emnlp-main.741, https://aclanthology.org/2023.emnlp-main.741/; Abstract and §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Atomic fact support evaluation method; not clinical validation. (nguồn).
- **[296]** Yonatan Geifman and Ran El-Yaniv, Selective Classification for Deep Neural Networks, NeurIPS 2017, arXiv:1705.08500, https://arxiv.org/abs/1705.08500; Abstract and §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Selective classification and risk-coverage framing; no healthcare abstention threshold or safety guarantee. (nguồn).
- **[297]** C. K. Chow, On Optimum Recognition Error and Reject Tradeoff, IEEE Transactions on Information Theory 16(1), 1970, DOI 10.1109/TIT.1970.1054416, https://ieeexplore.ieee.org/document/1054416; paper (retrieved 2026-12-14 using curl -L --max-time 30). Decision-theoretic reject option and error/reject tradeoff; costs must be specified and are not a clinical workload policy. (nguồn).
- **[298]** U.S. Department of Health and Human Services, 45 CFR Part 164, Subpart E—Privacy of Individually Identifiable Health Information, eCFR, https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E; §§164.502 and 164.506 (retrieved 2026-12-14 using curl -L --max-time 30). U.S. HIPAA Privacy Rule uses/disclosures baseline; not implementation specification or ASCLEPIUS compliance evidence. (nguồn).
- **[299]** World Health Organization, Ethics and Governance of Artificial Intelligence for Health, 2021, https://www.who.int/publications/i/item/9789240029200; Executive summary and recommendations (retrieved 2026-12-14 using curl -L --max-time 30). Health-AI governance guidance on autonomy, safety, transparency, accountability and equity; not model validation. (nguồn).
- **[300]** U.S. Food and Drug Administration, Clinical Decision Support Software, Draft Guidance, 2022, https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software; intended use and independent review sections (retrieved 2026-12-14 using curl -L --max-time 30). CDS guidance on intended use and reviewable recommendation basis; not clearance or ASCLEPIUS safety evidence. (nguồn).