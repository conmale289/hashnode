---
title: "Chương 26. Mạng của những điều đã biết"
datePublished: 2026-12-15T08:40:52.800Z
cuid: cmxogc2uv000008id0jku2xso
slug: ch-ng-26-m-ng-c-a-nh-ng-i-u-bi-t
tags: artificial-intelligence, machine-learning, healthcare

---

Màn hình ký SUMMARY-17 vẫn mở, nhưng nút **Sign** đã chuyển sang màu xám từ cuối buổi review trước. Minh đặt claim ledger xuống bàn, cạnh một cốc cà phê đã nguội.

“Em đã thêm đường dẫn từ câu tóm tắt tới claim,” cậu nói. “Từ claim tới passage cũng có. Nhưng nếu anh hỏi *ai* được nhắc tới, *khi nào*, và đoạn văn đó còn ở đâu, câu trả lời là… tùy dòng.”

Tôi phóng to một bản ghi. Ở giữa bảng là `A10`, chung quanh nó là những mũi tên dày đặc. Một mũi tên đọc như thể người bệnh đang dùng thuốc. Mũi tên khác dẫn tới passage: “Mẹ tôi từng dùng A10; tôi thì chưa bắt đầu, nếu bác sĩ đồng ý.” Câu thứ hai là mảnh ghép hư cấu của cuộc điều tra này; nó chưa giải quyết SUMMARY-17.

Hương khoanh tay. “A10 ở đây là một surface mention. Nó chưa phải MedicationStatement, càng chưa phải MedicationRequest. Nếu graph làm ba thứ đó thành một node thuốc, nó chỉ làm lỗi dễ nhìn hơn.”

Lan nhìn sang Minh. “Và nếu thiếu người nói, thời gian với điều kiện, tôi không thể biết màn hình đang hỏi tôi xác nhận điều gì.”

Minh thở ra. “Vậy ta đang truy vấn sự thật hay truy vấn đường đi của một claim?”

“Hôm nay,” tôi nói, “ta thiết kế đường đi. Đừng gọi nó là sự thật trước khi có bằng chứng để gọi như vậy.”


![Claim, source span, encounter, agent và review state liên kết bằng cạnh có kiểu.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/45c8c6ce-231f-4da5-9c9a-0a2ef620855d.png)

*Hình 26. Assertion graph.*

## Từ bảng phẳng đến assertion node

Một bảng claim phẳng thường bắt đầu rất hợp lý: `subject`, `predicate`, `object`. Nó trả lời câu “giá trị là gì?”. Nhưng một assertion lâm sàng còn có experiencer, polarity, temporality, uncertainty, condition, evidence và trạng thái review. Khi các trường ấy bị ép vào một dòng hoặc bị bỏ qua, hai câu có cùng subject và object có thể bị nhập làm một dù chúng nói về hai người khác nhau hoặc hai thời điểm khác nhau. (Nguồn 262; 265; 263)

Ta có thể viết mô hình tối thiểu như sau:

```text
Claim {
  subject, predicate, object,
  experiencer, temporality,
  assertion, uncertainty, condition,
  status
}
```

`subject` là thực thể được nói tới; `experiencer` là người trải nghiệm hoặc sở hữu sự kiện; `predicate` là quan hệ; `object` là đích của quan hệ. `assertion` có thể là affirmed, negated, hypothetical hoặc conditional. `temporality` cần biểu diễn quá khứ, hiện tại, tương lai hay không biết. `status` là trạng thái của chính claim trong workflow, chẳng hạn `supported`, `contradicted`, `insufficient` hoặc `unresolved`. Đây là thiết kế suy ra cho ASCLEPIUS, không phải một chuẩn lâm sàng mới. (Nguồn 273; 274; 275; 276; 277)

Trong SUMMARY-17, một node duy nhất `patient–takes–A10` là quá nghèo. Ta cần ít nhất hai assertion node:

```text
a1: experiencer=mother, subject=mother,
    predicate=used, object=A10,
    temporality=past, assertion=affirmed

a2: experiencer=speaker, subject=speaker,
    predicate=started, object=A10,
    temporality=present, assertion=negated,
    condition=if clinician approves
```

Đây là biểu diễn cho ví dụ hư cấu, không phải kết quả trích xuất. Summary hiện tại nói “người bệnh đang dùng A10 10 mg” vẫn là một claim cần đối chiếu; graph không được tự chọn `a1` hay `a2` làm câu trả lời.

Minh viết nhanh một bản JSON. Hương chỉ vào trường `object`.

“Đừng nhét source span vào đó. Source span không phải thuộc tính của thuốc.”

“Vậy để ở đâu?”

“Một node evidence span. Có context snapshot, locator, hash và trạng thái còn truy cập được hay không.”

Huy tiếp lời: “Rồi node artifact và activity. Một cạnh `DERIVED_FROM` phải cho biết stage, version, config, input hash và output hash. URI tới một file không thay thế bytes của snapshot.”

Đó là khác biệt giữa một graph có vẻ truy vết được và một graph có thể bắt đầu replay. Provenance path có thể nối câu đã render về source span, context snapshot, hoạt động trích xuất, hoạt động review và agent; nó không chứng minh source đúng, model an toàn hay claim đã được adjudicate. (Nguồn 275; 276; 277)

## Property graph và RDF triples

Property graph cho phép ta có node với label và property, relationship có kiểu và property. Với đội tích hợp, cách này thuận tiện để đi theo một đường: từ `RenderedSentence` tới `Claim`, rồi tới `EvidenceSpan` và `ReviewActivity`. (Nguồn 272)

Ví dụ giản lược:

```text
(sentence)-[:EXPRESSES {offset: 12}]->(claim)
(claim)-[:SUPPORTED_BY {locator: "p3:18-42"}]->(span)
(claim)-[:DERIVED_FROM {stage: "extract", version: "v?"}]->(artifact)
(claim)-[:REVIEWED_BY {decision: "hold"}]->(review)
```

Ưu điểm là traversal tự nhiên và metadata nằm ngay trên cạnh. Nhược điểm là label, property và semantics có thể thay đổi theo ứng dụng. Hai nhóm dùng cùng chữ `patient` chưa chắc dùng cùng class; một cạnh `related_to` càng không tự nói quan hệ đó có ý nghĩa gì.

RDF biểu diễn phát biểu bằng triple subject–predicate–object. Các graph và named graph cho phép tổ chức tập triple; entailment phụ thuộc semantics và regime được chọn, chứ không phải mọi đường nối trong giao diện đều là suy luận đúng. (Nguồn 273; 278)

RDF-style triple cho ví dụ trên có thể là:

```text
:a1 :hasSubject :mother .
:a1 :hasPredicate :used .
:a1 :hasObject :A10 .
:a1 :hasTemporality :past .
:a1 :hasAssertion :affirmed .
```

`a1` là assertion node. Không có node này, hai assertion cùng subject–predicate–object nhưng khác thời gian hoặc polarity dễ bị collapse. Việc dùng assertion node là reification theo nhu cầu ứng dụng: ta biến một phát biểu thành thực thể để gắn qualifier, evidence và provenance. Nó không làm phát biểu thành đúng.

Property graph và RDF không phải hai nhãn để chọn theo sở thích. Property graph giúp traversal và metadata cạnh dễ đọc; RDF cùng ontology và query semantics giúp các predicate có vocabulary rõ hơn. ASCLEPIUS cần ghi rõ representation, vocabulary version, dataset snapshot và entailment regime trước khi diễn giải kết quả query. (Nguồn 273; 278; 279)

Huy vẽ thêm một hộp ngoài graph: `FHIR Provenance`. Anh giải thích rằng resource này có thể ghi target, recorded, agent, entity, activity và các trường liên quan. Nó là hợp đồng provenance ở mức resource. Nó không tự cung cấp source-span semantics cho từng atomic claim, không biến `wasDerivedFrom` thành truth, và không cấp quyền ghi MedicationRequest. (Nguồn 274; 262; 275; 277)

## Ontology alignment: nối tên không phải nối nghĩa

Hương lấy hai tấm thẻ: `Medication mention` và `MedicationStatement`.

“Nếu terminology service trả về cùng một concept candidate,” cô nói, “điều đó không có nghĩa câu đang nói về việc người bệnh đã dùng thuốc. Một candidate có thể nằm trong câu phủ định, trong lịch sử của mẹ, hoặc trong đề xuất có điều kiện.”

Ontology alignment là việc khai báo mapping giữa các vocabulary hoặc class, kèm version, hướng mapping, phạm vi và bằng chứng. OWL cung cấp class, property, individual và semantics để mô tả tri thức; nó không tự chọn mapping đúng cho A10 trong câu hư cấu của ta. (Nguồn 274)

Vì vậy graph phải giữ các tầng:

```text
surface mention
  -> concept candidate
  -> typed interpretation
  -> MedicationStatement? / MedicationRequest?
```

Mỗi mũi tên là một assertion hoặc activity có provenance. Không được biến mũi tên thành đồng nhất tuyệt đối. `MedicationRequest` còn mang intended action và workflow authority; nó không thể được tạo chỉ vì graph thấy một tên thuốc. (Nguồn 262; 263)

Linh mở notebook, rồi đóng lại. “Em có thể thiết kế ontology/type-boundary check,” cô nói, “nhưng chưa chạy. Không có kết quả graph, không có threshold và không có model winner.”

“Ghi rõ điều đó,” tôi nói. “Một kế hoạch kiểm không phải observation.”

## Temporal và provenance graph

Một timestamp duy nhất là cái bẫy dễ chịu. Với một claim, ta cần phân biệt ít nhất ba thời gian: thời điểm sự kiện lâm sàng xảy ra, thời điểm artifact được tạo hoặc cập nhật, và khoảng hiệu lực của claim. Một passage có thể kể một sự kiện quá khứ; bản transcript được tạo hôm nay; bản claim có thể vẫn đang chờ review. RDF phân biệt dataset hoặc graph theo thời gian thay đổi, nhưng reference time của domain phải do application contract quy định. (Nguồn 275; 276; 279)

Trong graph, ta có thể ghi:

```text
(event)-[:OCCURRED_AT]->(past_time)
(artifact)-[:GENERATED_AT]->(capture_time)
(claim)-[:VALID_DURING]->(interval)
(review)-[:DECIDED_AT]->(review_time)
```

PROV-O/PROV-DM cung cấp ngôn ngữ cho entity, activity, agent, generation, usage, derivation, association và attribution. Một đường `source snapshot → extraction activity → candidate claim → review activity → rendered sentence` là lineage có thể kiểm tra. Nhưng provenance chỉ ghi quan hệ dẫn xuất; nó không adjudicate nội dung. (Nguồn 275; 276)

Linh yêu cầu thêm một cạnh `CONTRADICTS`. Cô đặt hai assertion cạnh nhau, không chọn assertion mới hơn.

“Nếu chúng ta overwrite claim cũ bằng claim mới nhất,” cô nói, “ta đã xóa đúng thứ cần điều tra. Contradiction là quan hệ giữa các assertion, không phải một cờ khiến assertion kia biến mất.”

Tôi ghi vào contract: mọi assertion đối nghịch vẫn truy vấn được; `unresolved` là trạng thái có nghĩa; thiếu context hoặc lineage bắt buộc phải tạo `hold`/`insufficient`, không được âm thầm rơi xuống `false`.

## SPARQL: query được đường đi, không query được chân lý

Với RDF, SPARQL mô tả graph pattern. Một basic graph pattern tìm các binding phù hợp; conjunction ghép pattern; `FILTER` loại binding theo điều kiện; `OPTIONAL` giữ binding chính ngay cả khi pattern bổ sung không khớp. (Nguồn 278)

Truy vấn ngược, ở dạng pseudocode, có thể là:

```sparql
SELECT ?claim ?span ?context ?activity ?reviewer WHERE {
  ?sentence :expresses ?claim .
  OPTIONAL { ?claim :supportedBy ?span .
             ?span :hasContext ?context . }
  OPTIONAL { ?claim :derivedFrom ?activity . }
  OPTIONAL { ?claim :reviewedBy ?reviewer . }
  FILTER (?sentence = :SUMMARY17_sentence)
}
```

Nếu `?span` không có binding, đó là một thiếu hụt cần báo cáo. Nó không giống với một binding rỗng được coi như “không cần source”. Query result chỉ nói pattern khớp trong dataset với semantics đã chọn. Nếu bật RDFS hoặc OWL entailment, có thể có binding suy ra; nếu simple entailment, chỉ triple phù hợp trực tiếp được xét. Dataset snapshot, vocabulary version và regime phải nằm trong query context. (Nguồn 278)

Một query khác tìm contradiction:

```sparql
SELECT ?claimA ?claimB ?reason WHERE {
  ?claimA :contradicts ?claimB .
  ?claimA :hasStatus ?statusA .
  ?claimB :hasStatus ?statusB .
  OPTIONAL { ?claimA :contradictionReason ?reason }
}
```

Nếu query trả về hai node, ta biết graph giữ một quan hệ contradiction. Ta chưa biết node nào đúng, người review nào đúng, hay source có bị thiếu bytes. Query không thể thay adjudication.

Lan nhìn pseudocode. “Nếu câu này đi vào màn hình review, tôi cần thấy recipient, intended use và hành động được phép. `reviewedBy` không đồng nghĩa với `authorizedToWrite`.”

“Đúng,” tôi nói. “Workflow state và clinical fact là hai lớp khác nhau.” (Nguồn 277; 262)

## Structural completeness và semantic completeness

Minh viết một hàm kiểm tra:

```text
required_fields ⊆ present_fields
```

Nếu đúng, record đạt structural completeness: có đủ trường bắt buộc, kiểu dữ liệu hợp lệ, các cạnh tối thiểu tồn tại và hash có định dạng đúng. Đây là điều kiện cần để chạy tiếp.

Nhưng structural completeness không phải semantic completeness. Một graph có đủ `subject`, `predicate`, `object`, `experiencer`, `temporality`, `source_span` và `review_state` vẫn có thể gán nhầm người mẹ thành người bệnh; source span có thể trỏ sai đoạn; ontology mapping có thể lệch class; `present` có thể được hiểu theo nhầm reference time. (Nguồn 273; 274; 275)

Ta có thể mô tả ba tầng:

1. **Structural:** record và lineage có đủ thành phần theo contract.
2. **Semantic:** assertion có được passage hỗ trợ, mâu thuẫn hay chỉ chưa đủ thông tin.
3. **Authorization:** ai được phép chuyển trạng thái hoặc ghi vào workflow nào.

Không có phép toán tập hợp nào biến tầng một thành tầng hai. Cũng không có query graph nào tự cấp tầng ba. Từ đó, coverage graph không phải accuracy; một visualization đầy node không phải proof; một provenance edge không phải clinical truth. (Nguồn 273; 275; 278)

Linh viết lên bảng bốn nhãn: `supported`, `contradicted`, `insufficient`, `unresolved`.

“Các phép kiểm đề xuất,” cô nói, “là round-trip typed claim, xóa lần lượt experiencer hoặc context, giữ cả hai assertion mâu thuẫn, kiểm tra replay khi đổi một byte, và kiểm tra temporal query. Nhưng tất cả hiện là proposed. Chưa có graph experiment result.”

Huy thêm một dòng: “Và nếu context bytes không còn, kết quả phải là `not localizable`, không phải root cause.”

Tôi gạch chân dòng đó. SUMMARY-17 vẫn disputed/unresolved. I001 vẫn chưa có first divergence. E347–E351 chỉ là hành vi bounded của fixture tổng hợp ở phần trước; chúng không trở thành bằng chứng graph, hiệu năng model hay an toàn lâm sàng chỉ vì được nối vào graph. (Nguồn 262; 263; 267; 268; 269; 270; 271)

## Bản hợp đồng tạm thời

Cuối buổi, Minh trình bày graph draft. Hương sửa boundary thuốc. Huy thêm snapshot hash, stage, config và version. Linh thêm protocol version cho adjudication. Lan thêm `hold` khi thiếu qualifier, recipient hoặc authority.

Tôi ghi quyết định trên bảng trắng:

```text
Graph purpose: claim + source + context + provenance representation
Required: typed assertion, temporal scope, experiencer, contradiction,
          exact span, snapshot/hash, derivation and review state
Allowed result: query path, missing-link report, review handoff
Not established: truth, root cause, model performance, write, order, deployment
```

Đó là một contract đề xuất, không phải production decision. Nó cho phép ta hỏi “đường đi thiếu ở đâu?” mà không giả vờ đã trả lời “ai sai?”. Nó giữ được hai assertion đối nghịch để người có thẩm quyền xem xét. Nó cũng buộc nhóm nhìn thấy rằng provenance không thể phục hồi artifact đã mất và ontology không tự giải quyết ambiguity.

Minh gom laptop. “Vậy bước sau là chạy round-trip?”

“Bước sau là khôi phục và đóng băng những artifact được phép kiểm tra,” Huy nói. “Nếu không có bytes, ta ghi rõ không localize được.”

Lan tắt màn hình ký. “Và SUMMARY-17 vẫn không được ký, không được chuyển thành clinical fact, không được tạo MedicationRequest.”

Tôi gửi handoff gồm claim graph contract, danh sách edge metadata, các phép kiểm chưa chạy và những artifact cần phục hồi. Căn phòng yên hơn sau khi các mũi tên trên bảng được đặt tên đúng. Chúng tôi chưa tìm ra nguyên nhân của I001; chỉ có một cách tốt hơn để biết phần nào vẫn mất.

Linh đứng ở cửa, quay lại hỏi: “Nếu sau này graph giữ được hết tín hiệu, nó có học được gì vượt baseline không, hay chỉ làm lỗi dễ nhìn thấy hơn?”

Tôi không trả lời thay dữ liệu chưa tồn tại. Câu hỏi đó đi cùng chúng tôi sang phần tiếp theo.

## Ví dụ làm việc và bảng đối chiếu

Một assertion có thể được viết thành bộ ba có kiểu rồi mới được phép vào đồ thị. Ví dụ tổng hợp: chủ thể là câu khẳng định “bệnh nhân đang dùng A10”, cạnh `thời gian hiệu lực` trỏ tới mốc hiện tại, và cạnh `nguồn` trỏ tới đúng đoạn văn đã trích. Nếu thiếu cạnh nguồn hoặc nhãn thuộc tính còn `chưa xác định`, node vẫn tồn tại nhưng ở trạng thái chờ rà soát — đồ thị ghi nhận điều chưa biết thay vì lấp nó bằng suy đoán.

| Thành phần | Giá trị minh hoạ | Ý nghĩa kiểm tra |
|---|---|---|
| Node khẳng định | “Đang dùng A10” | Đối tượng được truy vấn |
| Cạnh thời gian | Hiệu lực tại mốc hiện tại | Tách quá khứ khỏi hiện tại |
| Cạnh nguồn | Đoạn văn gốc + phiên bản | Truy ngược được về bằng chứng |
| Trạng thái | Chờ rà soát khi thiếu nhãn | Không tự thăng thành sự thật |

## Tài liệu tham khảo

- **[262]** Joshua Maynez et al., On Faithfulness and Factuality in Abstractive Summarization, arXiv:2005.00661v1 (2020), https://arxiv.org/abs/2005.00661; Abstract, §§1–2, §§4–5, Tables 1, 4–5 (retrieved 2026-12-14 using curl -L --max-time 20). Primary empirical study with human annotations of faithfulness/factuality and analysis of intrinsic/extrinsic hallucination and entailment-based evaluation. Evidence is bounded to the XSum-style data, systems, annotators and metrics in the paper; it does not establish clinical safety or universal detector performance. (nguồn).
- **[263]** Ziwei Ji et al., Survey of Hallucination in Natural Language Generation, arXiv:2202.03629v7 (2024), https://arxiv.org/abs/2202.03629; §§2–5 and §7 (retrieved 2026-12-14 using curl -L --max-time 20). Peer-reviewed ACM Computing Surveys survey, with versioned arXiv text, defining hallucination terminology and organizing causes, metrics, mitigation and summarization literature. Survey synthesis is not a clinical validation study; claims about individual methods require their primary papers. (nguồn).
- **[265]** Philipp Laban et al., SummaC: Re-visiting NLI-based Models for Inconsistency Detection in Summarization, arXiv:2111.09525 (2022), https://arxiv.org/abs/2111.09525; §§1–2, §§4–5.3 (retrieved 2026-12-14 using curl -L --max-time 20). Primary benchmark/method paper on NLI-based inconsistency detection, claim/sentence granularity and aggregation of entailment/neutral/contradiction relations. Results depend on its datasets, NLI models and aggregation choices; not a clinical deployment validation. (nguồn).
- **[267]** Synthetic frozen source passage and contrast set containing supported, intrinsic_contradiction, extrinsic_unsupported, omission, and schema_valid_but_ungrounded claims; no clinical data. (mô phỏng).
- **[268]** Observed local run computes claim-level NLI-style entailment, contradiction/neutral outcomes, typed attributes, evidence spans, and gateway decisions. output.json SHA-256 b6c423557976a94778bd663e74441611b62493adbfb2652207f73457f701eeba. (quan sát cục bộ từ thí nghiệm).
- **[269]** Observed synthetic inversion has ROUGE-1 F1 0.9655, above the 0.8 demonstration threshold, and is held with typed safety reason codes. output.json SHA-256 b6c423557976a94778bd663e74441611b62493adbfb2652207f73457f701eeba. (quan sát cục bộ từ thí nghiệm).
- **[270]** Observed four-step gateway contract checks span reachability, attribute/polarity consistency, omission, and policy/write gate; only the fully passing supported claim is allowed for clinician review. (quan sát cục bộ từ thí nghiệm).
- **[271]** Observed exit-0 standard-library run with command, Python/platform, simulated-input declaration, limitations, and SHA-256 hashes. run-metadata.json is the reproducibility record. (quan sát cục bộ từ thí nghiệm).
- **[272]** Neo4j, Graph database concepts — Getting Started, https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/; sections on nodes, relationships, properties and labels (retrieved 2026-12-14 using curl -L). Vendor documentation describing property-graph vocabulary; supports node/relationship/property representation, not a benchmark or technology selection. (nguồn).
- **[273]** W3C, RDF 1.1 Concepts and Abstract Syntax, W3C Recommendation 25 February 2014, https://www.w3.org/TR/rdf11-concepts/; §§1.1, 1.5–1.7, 3–4 (retrieved 2026-12-14 using curl -L). Normative RDF 1.1 definitions of triples, graph datasets, named graphs and entailment boundaries; does not define clinical truth or provenance. (nguồn).
- **[274]** W3C, OWL 2 Web Ontology Language Primer (Second Edition), W3C Recommendation 11 December 2012, https://www.w3.org/TR/owl2-primer/; §§1–4 and §8.2 (retrieved 2026-12-14 using curl -L). OWL 2 classes, properties, individuals, formal semantics and reasoning; does not select a healthcare vocabulary or validate a clinical mapping. (nguồn).
- **[275]** W3C, PROV-O: The PROV Ontology, W3C Recommendation 30 April 2013, https://www.w3.org/TR/prov-o/; §§2–3 (retrieved 2026-12-14 using curl -L). Normative provenance entities, activities, agents and qualified relations; provenance does not itself establish derived-claim truth. (nguồn).
- **[276]** W3C, PROV-DM: The PROV Data Model, W3C Recommendation 30 April 2013, https://www.w3.org/TR/prov-dm/; §§1–5 (retrieved 2026-12-14 using curl -L). Provenance data model for usage, generation, derivation, association and attribution; does not adjudicate SUMMARY-17. (nguồn).
- **[277]** HL7, FHIR R4, Provenance resource, https://hl7.org/fhir/R4/provenance.html; scope/usage and Provenance element definitions (retrieved 2026-12-14 using curl -L). FHIR R4 resource-level provenance contract; does not supply atomic source-span semantics, graph entailment or write authorization. (nguồn).
- **[278]** W3C, SPARQL 1.1 Query Language, W3C Recommendation 21 March 2013, https://www.w3.org/TR/sparql11-query/; §§1–2, §5, §6 (retrieved 2026-12-14 using curl -L). Normative RDF graph-pattern, optional matching, filtering and solution-mapping semantics; query matches do not prove factual correctness. (nguồn).
- **[279]** W3C, RDF 1.1 Concepts and Abstract Syntax, https://www.w3.org/TR/rdf11-concepts/; §§1.5–1.6 (retrieved 2026-12-14 using curl -L). RDF change-over-time and multiple-graph distinctions; temporal event validity and artifact generation time require an application contract. (nguồn).