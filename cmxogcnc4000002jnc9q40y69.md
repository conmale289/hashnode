---
title: "Chương 31. Quyết định không nằm trong model"
datePublished: 2026-12-15T08:41:19.314Z
cuid: cmxogcnc4000002jnc9q40y69
slug: ch-ng-31-quy-t-nh-kh-ng-n-m-trong-model
tags: artificial-intelligence, machine-learning, healthcare

---

Tin nhắn của Tuấn đến lúc 8 giờ 04, trước khi tôi kịp mở cửa phòng architecture review.

> **Một quyết định duy nhất.** Slide cần cho thấy ASCLEPIUS nên khuyến nghị gì.

Minh đã đợi sẵn trong phòng họp. Trên màn hình là một case card hư cấu: risk score ở mức cao, một image finding không chắc chắn, và note summary viết rằng không thấy dấu hiệu đáng kể. Ba ô có ba timestamp khác nhau. Ảnh mang trạng thái permission_denied; note thì cũ hơn context mà card đang dùng. Ở góc phải, Minh đặt một nút màu xanh: **Recommend**.

“Em chỉ cần một kết luận để Tuấn đưa vào review,” Minh nói. “Nếu hiển thị cả ba trạng thái, người dùng sẽ bị quá tải.”

Lan nhìn qua màn hình rồi nhìn sang tôi. “Gộp theo chuẩn nào? Và nếu badge sai, ai chịu trách nhiệm cho việc gộp?”

Phương bước vào sau cùng. Cô nhìn dòng quyền truy cập bên dưới hình ảnh.

“Ảnh bị từ chối quyền xem,” cô nói. “Đừng để giao diện biến permission_denied thành not_found. Không thấy được không có nghĩa là không có.”

Tôi đóng slide của Tuấn lại. Trong phòng chỉ còn bảng trắng và câu hỏi mà các model riêng lẻ không thể trả lời: khi những output khác semantics, khác thời điểm và khác quyền sử dụng, ai được phép biến chúng thành một việc phải làm?



![Decision map, card có evidence và human action có rationale.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d8d4b685-c1c2-4a74-80cb-5b70d2d874f0.png)

*Hình 31. Từ candidate đến hành động của con người.*

## Cái tên “decision support” không phải là quyền quyết định

Tôi viết ba lớp lên bảng:

    model candidate → policy eligibility → human disposition

“Candidate chỉ là score thôi à?” Minh hỏi.

“Không. Candidate có thể là score, finding, summary, retrieval passage hoặc cảnh báo chất lượng dữ liệu. Nhưng nó vẫn là thứ được đề xuất cho một mục đích đã định nghĩa. Nó chưa phải fact, chưa phải order, và chưa phải quyết định của người có thẩm quyền.”

Intended user, intended use và cách thông tin được cung cấp là một phần của ranh giới Clinical Decision Support; một design packet vì thế phải nói rõ ai nhận output, dùng ở điểm nào của workflow, input nào được phép, output nào được sinh ra và hành động nào bị cấm (Nguồn 314). Quyền tự chủ, an toàn, minh bạch và accountability phải xuất hiện trong cách hệ thống phân chia trách nhiệm, không phải được thêm sau khi giao diện đã chọn xong (Nguồn 315).

Tôi sửa bảng thành:

    context hợp lệ
      → candidate có provenance
        → policy gate: intended use, freshness, permission, conflict
          → card/task cho người đúng phạm vi
            → human disposition có rationale
              → audit và boundary riêng cho order/write

Đó là một vòng lặp sociotechnical, không phải đường ống model-in, answer-out. Context, thời điểm, quyền truy cập và người nhận có thể làm thay đổi ý nghĩa vận hành của cùng một score (Nguồn 314; 315; 322; 323; 327). Model có thể tạo candidate; policy có thể giữ hoặc định tuyến; chỉ một human trong intended workflow và scope phù hợp mới tạo disposition lâm sàng. Đây là design principle của chúng tôi, không phải validation của ASCLEPIUS.

## Quyết định map: từ candidate đến điểm dừng

Chúng tôi gọi sơ đồ mới là **decision map**, không gọi là recommendation engine.

    Context event
      ↓
    Candidate outputs: score | finding | summary | evidence links
      ↓
    Eligibility/policy gate: use | freshness | permission | conflict
      ├─ pass → reviewable support card
      ├─ missing/stale → hold: request evidence
      ├─ denied → hold: access/governance path
      ├─ conflicting → review: adjudication path
      └─ unsupported intent → stop: no claim
                       ↓
    scoped human disposition: accept | override | defer |
                              request_more_evidence | escalate
                       ↓
    audit → separate order/write boundary

missing nghĩa là dữ liệu chưa được thu thập hoặc không có trong context. permission_denied nghĩa là dữ liệu có thể tồn tại nhưng actor hiện tại không được xem. stale nghĩa là timestamp hoặc freshness policy không còn phù hợp. conflicting nghĩa là các candidate không thể được coi là nhất quán. parse_failure là lỗi xử lý. not_comparable là hai output không cùng target hoặc semantics. Các trạng thái ấy không được collapse thành negative chỉ để card có màu xanh (Nguồn 314; 315; 318; 327).

“Ảnh có nhưng timestamp cũ?” Minh hỏi.

“Đó là stale, không phải denied. Hai lý do khác nhau, owner khác nhau, hành động tiếp theo khác nhau.”

Selective prediction cung cấp cách nghĩ risk–coverage: risk của những case được nhận phải được đọc cùng coverage của phần được nhận, thay vì dùng một con số toàn cục để ngụ ý mọi case đều phù hợp (Nguồn 316; 317). Nhưng risk–coverage không cho chúng tôi clinical threshold. Chúng tôi chưa chọn threshold, chưa có reference standard, chưa có recipient thật và chưa đo utility.

$$
\operatorname{coverage}(\tau)=\frac{|\{x:g(x)\ge\tau\}|}{|\mathcal{D}|},
\qquad
\operatorname{risk}(\tau)=\Pr(\hat y\ne y\mid g(x)\ge\tau).
$$

Ở đây g(x) là điều kiện để một input được nhận, τ là ngưỡng của policy fixture, còn D là tập input đã định nghĩa. Công thức chỉ nói rằng đổi gate sẽ đổi tập case được nhận và do đó đổi risk có điều kiện. Nó không biến τ thành ngưỡng lâm sàng, không thay thế intended use, và không nói ai phải xử lý phần bị từ chối (Nguồn 316; 317). H31-A và H31-B chỉ là proposed checks; chưa có stdout, metric, human comprehension hay clinical result.

## Card phải giữ conflict nhìn thấy được

Minh xóa badge “best signal”, thay bằng bảng:

| Modality | Trạng thái | Thời điểm/version | Điều card được phép nói |
|---|---|---|---|
| Risk score | candidate | model version, generated time | Đưa vào review nếu intended use phù hợp |
| Image finding | permission denied | locator bị giới hạn | Không dùng như negative evidence |
| Note summary | stale và mâu thuẫn | source timestamp cũ | Giữ để truy vết, không adjudicate |

“Bảng này dài,” Minh nói.

“Nhưng nó trả lời câu hỏi mà badge giấu,” Lan đáp. “Tôi cần biết output nào đã được dùng, output nào không thể dùng, và vì sao.”

Một citation hoặc retrieval passage cũng không tự trở thành bằng chứng đầy đủ. Retrieval relevance và fidelity của citation/generation là hai việc cần đánh giá riêng; locator không chứng minh source mới, được phép sử dụng, bao phủ toàn bộ claim hay giải quyết mâu thuẫn (Nguồn 318). Card phải tách used, unavailable, denied, stale, conflicting và not_found.

    output        : candidate nào đang được trình bày?
    source        : modality, locator, version, timestamp là gì?
    evidence_gap  : cái gì thiếu, bị deny, cũ hoặc mâu thuẫn?
    policy_reason : rule/version nào giữ hoặc route card?
    allowed_action: reviewer được làm gì trong scope này?
    stop_condition: điều gì cấm tiếp tục hoặc cấm write?

Explanation không phải câu “model tin rằng”. Nó phải giúp người có quyền review biết ranh giới của việc họ đang nhìn. DECIDE-AI đặt setting, workflow, người dùng, failure modes, human factors và monitoring vào phần cần mô tả khi đánh giá sớm AI decision support (Nguồn 322). CONSORT-AI yêu cầu làm rõ input, output, tương tác người–AI và cách xử lý lỗi trong báo cáo can thiệp có AI (Nguồn 323). Hai hướng dẫn không chứng minh card hữu ích; chúng nhắc rằng output không thể được đánh giá tách khỏi cách người dùng gặp nó.

## CDS card không phải là lệnh

Huy vẽ một đường dọc trên bảng, chia integration boundary khỏi clinical action boundary.

“CDS Hooks-style service có thể nhận context/prefetch rồi trả cards, suggestions, actions và links,” anh nói. “Nhưng card không tự cấp owner, SLA, escalation rota, consent hay quyền ghi hồ sơ.”

CDS Hooks 2.0 mô tả service discovery, context, cards, suggestions, system actions và links; đó là contract tích hợp, không phải authority của tổ chức lâm sàng (Nguồn 324). Phần này chỉ vẽ boundary theo kiểu đó: không gọi service thật, không để host thật thực thi action.

    summary: candidate và source state không nhất quán
    indicator: warning
    detail: risk candidate có provenance; image denied; note stale/conflicting
    source: risk locator; image permission_denied
    suggestion: Request more evidence (review_only)

Suggestion ở đây là hành động được trình bày để host hoặc người dùng cân nhắc trong contract; nó không phải order. Detail giải thích trạng thái, không chứng nhận candidate đúng. Source là đường truy vết trong phạm vi được phép, không phải giấy chứng nhận causality.

FHIR R4 Task có thể biểu diễn intent, priority, owner, input, output và lifecycle của một work item (Nguồn 325). Task có thể bao lấy việc “hãy review packet này”, nhưng completed chỉ nói work item đã đi tới trạng thái đó theo contract; nó không nói recommendation đúng, reviewer đúng, hay order được phép tạo.

| Lớp | Có thể làm | Không được suy ra |
|---|---|---|
| Model | tạo candidate và evidence link | clinical truth, authority |
| Policy | kiểm gate, hold, route, stop | clinical adjudication |
| Card/Task | trình bày và theo dõi review work | order, truth, approval |
| Human trong scope | accept, override, defer, request evidence, escalate | mọi quyết định đều đúng |
| Order/write boundary | xử lý bước được ủy quyền riêng | tự động kế thừa từ card |

Một card có thể yêu cầu người có thẩm quyền xem candidate. Một Task có thể theo dõi việc review. Cả hai không được nhảy qua bước authorized human action để tạo MedicationRequest, order hay write. Hương chỉ vào chữ medication trong slide cũ: mention có provenance vẫn không phải medication order.

## Override không phải tiếng ồn

Tuấn gửi tin nhắn: “Nếu reviewer cứ override, có phải model quá kém không? Có thể giảm alert bằng cách bắt buộc accept?”

“Không được bắt buộc accept để làm đẹp metric,” Lan trả lời.

Alert burden là thuộc tính của workload, độ phức tạp, timing và repeated alerts. Nghiên cứu alert fatigue xem các yếu tố ấy trong ngữ cảnh cụ thể; chúng không cung cấp SLA hoặc capacity chung cho ASCLEPIUS (Nguồn 319; 321). Nghiên cứu về override cho thấy override có nhiều lý do, nên một click override không tự động đồng nghĩa model sai hay người dùng sai (Nguồn 320). Alert-fatigue review coi đây là vấn đề patient safety và human factors, nhưng không biến mọi setting thành một con số dùng được ở nơi khác (Nguồn 319; 320; 321; 322; 323).

    disposition: accept | override | defer | request_more_evidence | escalate
    actor       : identity, role, scope
    reason      : structured reason + optional note
    context     : card version, policy version, evidence state
    timestamp   : created, acknowledged, reviewed
    next step   : owner hoặc explicit no-next-step reason

Override có thể xảy ra vì alert duplicate, timing không phù hợp, thiếu context, evidence stale, intended use không đúng, policy quá rộng, hoặc reviewer có thông tin được phép mà candidate không có. Không lý do nào tự chứng minh clinical correctness. Nhưng nếu không ghi lý do, tổ chức không phân biệt được model error, workflow mismatch và permission problem.

Linh viết: repeated alerts, time-to-review, acknowledgement, override reason, defer reason, reviewer disagreement, escalation failure, queue age.

“Evaluation matrix tương lai,” cô nói. “Không phải kết quả.”

H31-G là alert-burden fixture đề xuất. Nếu sau này chạy, input synthetic, priority policy, duplicate rule và artifact phải được khóa trước. Không được gọi số đếm trong fixture là workload lâm sàng. Một model có metric tốt trên retrospective test vẫn chưa trả lời được reviewer có hiểu output, đủ context, quyền hành động và fallback hay không (Nguồn 322; 323; 327).

## Governance nằm trong decision map

Phương đổi màu bút. “Rule permission_denied thì route chưa phải governance. Ai có purpose để xem? retention bao lâu? policy exception do ai phê duyệt? audit chứa gì mà không sao chép dữ liệu bị deny?”

| Câu hỏi governance | Trường cần khóa trước evaluation | Nếu chưa khóa |
|---|---|---|
| Intended use | user, context, input/output, allowed action | unsupported intent → stop |
| Authority | role, capability, scope, purpose, separation of duties | no valid recipient → hold/escalate |
| Evidence | locator, freshness, permission, conflict, version | evidence gap → review/abstain |
| Lifecycle | monitoring, incident, rollback, owner, review cadence | chưa có deployment claim |

Good Machine Learning Practice nêu intended use, dữ liệu đại diện, test độc lập, human–AI team performance và monitoring trong lifecycle (Nguồn 327). Đây không phải clearance, safety case hay bằng chứng ASCLEPIUS đã sẵn sàng.

FHIR Provenance hỗ trợ lineage qua target, recorded, agent, entity, activity và reason nhưng không tự chứng minh truth, authorization, competency hay policy compliance (Nguồn 326). Audit event có thể giữ case surrogate, correlation ID, actor/role, purpose, policy/card version, locator hoặc hash được phép, state transition, reason, timestamp, disposition và next owner. Nếu source bị deny, audit giữ trạng thái và locator được phép; không copy nội dung bị từ chối vào payload.

Linh mở file protocol, nhưng không chạy lệnh nào. H31-C sẽ kiểm explanation completeness; H31-D sẽ thay context hook và freshness; H31-E sẽ tạo disposition với role và rationale; H31-F sẽ giữ invariant no-write giữa suggestion và order; H31-H sẽ thử separation of duties. Tất cả là đề xuất, chưa chạy; chưa có implementation output, pass/fail, human comprehension hay clinical result.

## Bản đồ cuối cùng trên bảng trắng

Gần trưa, Tuấn quay lại. “Slide có thể trả lời một quyết định chưa?”

Tôi xoay bảng về phía anh. Ở giữa là câu:

> **Model tạo candidate. Policy tạo điều kiện. Người có thẩm quyền tạo disposition. Audit làm cho trách nhiệm có thể truy lại.**

Bên dưới là sáu stop condition:

1. Không rõ intended use hoặc workflow point → không claim.
2. Source denied, stale, thiếu hoặc not_comparable → hold với reason, không biến thành negative.
3. Candidate mâu thuẫn → review/adjudication path, không chọn modality “tự tin nhất” bằng mắt.
4. Không có recipient đúng scope → giữ hold hoặc escalation, không route theo người gần nhất.
5. Override/defer không có actor, role và rationale → không đóng disposition.
6. Card/suggestion không tạo order/write; mọi clinical action cần boundary authorization riêng.

“Vậy slide không nói model khuyến nghị gì,” Tuấn nói.

“Nó nói khi nào model được phép xuất hiện như một candidate, khi nào phải dừng, và ai có thể làm bước tiếp theo,” tôi đáp. “Đó là decision map. Không phải một quyết định lâm sàng giả vờ duy nhất.”

SUMMARY-17 vẫn disputed/unresolved/hold. I001 vẫn chưa có first divergence hay root cause. Risk score, image finding và note summary chỉ là fictional clues; chúng không xác định modality nào đúng. Không có queue activation, alert deployment, recipient thật, SLA result, human review, clinical finding, recommendation, MedicationRequest, order, FHIR/EHR write, live CDS Hooks call hay deployment. E395–E408 chỉ cung cấp nguồn cho intended use, governance, selective prediction, retrieval distinction, alert/human-factors evaluation, interface semantics, provenance và lifecycle principles; chúng không phải evidence rằng ASCLEPIUS an toàn, hiệu quả, compliant hay ready (Nguồn 314; 315; 316; 317; 318; 319; 320; 321; 322; 323; 324; 325; 326; 327).

Tuấn định ghi “ready for partner review”, rồi dừng bút.

“Viết là ‘ready as a boundary and question set’,” tôi nói. “Không phải ready to deploy.”

Minh tháo nút **Recommend** khỏi card. Huy giữ lại đường ranh giữa suggestion và order. Phương khoanh purpose và access. Lan để trống ô owner, vì chưa có registry thật. Linh ghi ở cuối protocol: chưa chạy.

Khi mọi người rời phòng, trên bảng vẫn còn mũi tên đi từ policy đến human disposition, rồi dừng trước order boundary. Câu hỏi kế tiếp không còn là làm sao cho nhiều agent cùng trả lời. Nó là làm sao cấp cho mỗi agent đúng tool, đúng role và đúng stop condition—một câu hỏi hẹp hơn, nhưng không dễ hơn.

## Tài liệu tham khảo

- **[314]** U.S. Food and Drug Administration, Clinical Decision Support Software, FDA guidance page, https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software; guidance and CDS criteria (retrieved 2026-12-14 using curl -L --max-time 30). CDS concepts and intended user/use factors; does not classify or clear ASCLEPIUS. (nguồn).
- **[315]** World Health Organization, Ethics and Governance of Artificial Intelligence for Health, 2021, https://www.who.int/publications/i/item/9789240029200; executive summary and recommendations (retrieved 2026-12-14 using curl -L --max-time 30). Health-AI governance guidance on autonomy, safety, transparency, accountability and human responsibility; not performance or approval. (nguồn).
- **[316]** Cynthia S. J. Geifman and Ran El-Yaniv, Selective Classification for Deep Neural Networks, arXiv:1705.08500, https://arxiv.org/abs/1705.08500; abstract and method sections (retrieved 2026-12-14 using curl -L --max-time 30). Selective prediction and risk conditional on accepted cases; not a clinical threshold or safety guarantee. (nguồn).
- **[317]** Ran El-Yaniv and Yair Wiener, On the Foundations of Noise-Free Selective Classification, JMLR 11, 2010, https://www.jmlr.org/papers/v11/el-yaniv10a.html; §§1–4 (retrieved 2026-12-14 using curl -L --max-time 30). Theoretical selective classification and risk-coverage framing under stated assumptions; not healthcare workflow evidence. (nguồn).
- **[318]** Patrick Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, NeurIPS 2020, https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html; abstract and methods (retrieved 2026-12-14 using curl -L --max-time 30). Primary RAG architecture source; not clinical evidence or abstention validation. (nguồn).
- **[319]** Ari B. Ancker et al., Effects of Workload, Work Complexity, and Repeated Alerts on Alert Fatigue in a Clinical Decision Support System, BMC Medical Informatics and Decision Making 17, 2017, Article 36, DOI 10.1186/s12911-017-0430-8, https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-017-0430-8; abstract, methods and results (retrieved 2026-12-14 using curl -L --max-time 30). Workload, complexity and repeated-alert study; supports workload considerations but is setting-specific and not a universal SLA. (nguồn).
- **[320]** J. van der Sijs et al., A Variety of Reasons for Medication-Related Clinical Decision Support Alert Overrides, JAMIA 13(4), 2006, 416–423, DOI 10.1197/jamia.M2077, https://doi.org/10.1197/jamia.M2077; full article (retrieved 2026-12-14 using curl -L --max-time 30). Qualitative alert-override reasons; supports recording reasons, not a general policy. (nguồn).
- **[321]** Deborah Sendelbach and Carol Funk, Alert Fatigue: A Patient Safety Concern, AACN Advanced Critical Care 24(4), 2013, 378–386, DOI 10.1097/NCI.0b013e3182a903f4, https://pubmed.ncbi.nlm.nih.gov/24153208/; review and abstract (retrieved 2026-12-14 using curl -L --max-time 30). Alert-fatigue review and human-factors concern; not chapter-specific workload measurement. (nguồn).
- **[322]** M. Vasey et al., DECIDE-AI, Nature Medicine 28, 2022, 924–933, DOI 10.1038/s41591-022-01772-9, https://www.nature.com/articles/s41591-022-01772-9; guideline items on setting, workflow, human factors and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Early-stage AI decision-support evaluation reporting guidance; not clinical effectiveness evidence. (nguồn).
- **[323]** Xiaoxuan Liu et al., CONSORT-AI Extension, Nature Medicine 26, 2020, 1364–1374, DOI 10.1038/s41591-020-1034-x, https://www.nature.com/articles/s41591-020-1034-x; checklist items on input/output, human interaction and errors (retrieved 2026-12-14 using curl -L --max-time 30). AI clinical-trial reporting extension; not safety evidence. (nguồn).
- **[324]** HL7 International, CDS Hooks 2.0, https://cds-hooks.hl7.org/2.0/; service discovery, prefetch, cards, suggestions, actions and links (retrieved 2026-12-14 using curl -L --max-time 30). Normative CDS Hooks invocation/card contract; does not define queue ownership, SLA or complete audit policy. (nguồn).
- **[325]** HL7 International, FHIR R4 Task, https://hl7.org/fhir/R4/task.html; definition, status, intent, priority, owner, restriction, input and output (retrieved 2026-12-14 using curl -L --max-time 30). Normative task lifecycle and ownership resource; completed status does not prove recommendation correctness. (nguồn).
- **[326]** HL7 International, FHIR R4 Provenance, https://hl7.org/fhir/R4/provenance.html; target, recorded, agent, entity, activity and reason (retrieved 2026-12-14 using curl -L --max-time 30). Normative provenance/audit resource; not truth, authorization or competency certificate. (nguồn).
- **[327]** U.S. FDA, Health Canada and UK MHRA, Good Machine Learning Practice for Medical Device Development: Guiding Principles, 2021, https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles; intended use, representative data, independent testing, human-AI performance and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Regulator-authored lifecycle principles; not clearance or ASCLEPIUS safety evidence. (nguồn).