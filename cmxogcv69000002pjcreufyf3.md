---
title: "Chương 33. Kiểm chứng trước khi hành động"
datePublished: 2026-12-15T08:41:29.487Z
cuid: cmxogcv69000002pjcreufyf3
slug: ch-ng-33-ki-m-ch-ng-tr-c-khi-h-nh-ng
tags: artificial-intelligence, machine-learning, healthcare

---

Phương gửi tin nhắn lúc 8 giờ 42: *Đừng để verifier tự mở cửa lấy thêm bằng chứng.*

Tôi đọc lại ba lần trước khi vào phòng threat-model. Trên màn hình đã có một review packet của ASCLEPIUS. Nó có source ID, URL, thời điểm truy xuất và một đoạn trích được tô vàng. Nhìn qua, packet trông thuyết phục. Minh đã đánh dấu “đủ căn cứ để review”.

“Đúng tài liệu mà,” Minh nói khi tôi kéo ghế. “Verifier chỉ cần xác nhận citation tồn tại.”

Phương phóng to phần claim. “Citation tồn tại không có nghĩa đoạn này đỡ được câu kia.”

Đây là một phòng threat-model giả lập và packet trên màn hình là thiết kế hư cấu/synthetic. Chúng tôi không gọi service thật, không dùng patient data, không chạy verifier hay policy engine, không tạo approval, order, alert hoặc write. Các kiểm tra L33-A đến L33-H và giả thuyết H33-A đến H33-H đều đề xuất, chưa chạy. Nhưng sai lầm Minh chỉ ra một vấn đề thật của thiết kế: một đường link có thể đúng mà claim vẫn sai span, sai phiên bản, sai quần thể hoặc sai thời điểm.


![Ba nhóm dòng. Lần chạy sạch: cả năm claim khớp nguồn, kết cục sẵn sàng cho bác sĩ xem. Lần chạy sai liều: claim atorvastatin 40 mg không khớp nguồn (nguồn ghi 20 mg), kết cục HOLD. Lần chạy bịa claim: có thêm claim bệnh nhân dị ứng penicillin không có nguồn, kết cục HOLD.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d8d827ea-1e3a-4fc3-9fbd-7cdee76bc4ad.png)

*Hình 33. Mỗi claim trong bản tóm tắt có nguồn và một trạng thái kiểm chứng; claim không khớp nguồn (sai liều) hoặc không có nguồn (bịa) khiến bản tóm tắt bị giữ lại. Dấu vết thật từ cài đặt tham chiếu trên dữ liệu tổng hợp; validator chưa phát hiện được lỗi nằm ở chính bước trích xuất.*

## Một citation không cứu được một claim

Tôi viết lên bảng một proposition nhỏ:

> “Nguồn X hỗ trợ kết luận Y trong context Z.”

Để kiểm tra proposition, verifier cần ít nhất claim ID, nội dung chính xác của claim, evidence span hoặc structured field, locator, phiên bản tài liệu/resource, mốc thời gian và freshness window. Nó cũng phải biết phép biến đổi nào đã xảy ra giữa span và claim, phần nào bị redacted, có contradiction nào hay không, và chính sách nào sẽ đọc kết quả đó. Có source locator mà thiếu span chỉ chứng minh ta biết nơi để tìm; nó chưa chứng minh ta đã tìm thấy lý do.

Bảng tối thiểu của tôi có dạng:

| Thành phần | Câu hỏi verifier phải giữ lại |
|---|---|
| Proposition | Claim đang khẳng định chính xác điều gì? |
| Span/field | Những ký tự hoặc trường nào trực tiếp liên quan? |
| Locator/version | Tài liệu/resource nào, phiên bản nào? |
| Time/freshness | Nó còn nằm trong cửa sổ thời gian của policy không? |
| Transformation | Có trích xuất, chuẩn hóa, tóm tắt hay dịch không? |
| Conflict | Có span khác phủ định hoặc không tương thích không? |
| State | Support, missing, denied, stale, contradictory hay not-comparable? |

Một ví dụ giả lập: claim nói về nhóm người lớn trong năm hiện tại; span đúng là của cùng tài liệu nhưng nói về trẻ em trong dữ liệu cũ. Source presence sẽ đánh dấu “có nguồn”. Claim-to-span verification phải trả về mismatch hoặc hold. L33-A được đề xuất để kiểm các fixture kiểu này, cùng với partial span và version mismatch; chưa có run, điểm số hay pass/fail.

Các nguồn về CDS và human-AI interaction giúp đặt intended user, intended use, input, output và allowed action vào cùng một boundary (Nguồn 314; 322; 323; 327). Những nguyên tắc về autonomy, transparency và accountability giúp phân chia trách nhiệm, nhưng không phải bằng chứng ASCLEPIUS an toàn (Nguồn 314; 327). Ranh giới đó rất dễ bị xóa khi giao diện chỉ hiện một nhãn xanh “verified”.

“Vậy verifier phải kết luận claim đúng hay sai?” Minh hỏi.

“Không nhất thiết,” Lan nói. “Nó phải nói nó đã kiểm gì, còn thiếu gì, và ai được quyền quyết định bước tiếp theo.”

## Đồ thị có đường đi, không có phép màu

Huy vẽ các nút trên bảng: `source` → `retrieval` → `span` → `claim` → `policy` → `packet`. Mỗi mũi tên được ghi một loại cạnh khác nhau: `retrieved-from`, `extracted-from`, `transformed-by`, `supported-by`, `contradicted-by`, `checked-by`.

Đó là provenance graph. Nó làm rõ lineage: claim đi qua record, byte, phép biến đổi và quyết định nào. Một graph tốt không chỉ lưu “nguồn là tài liệu X”; nó giữ phiên bản, locator, actor hoặc component, thời điểm, reason, redaction và policy version khi contract cho phép. Nếu Huy bỏ version ở handoff, tôi phải nhìn thấy một cạnh bị đứt, không được tự điền phiên bản gần nhất.

FHIR Provenance có vocabulary cho target, recorded, agent, entity, activity và reason (Nguồn 326). FHIR Task có thể biểu diễn work item với status, owner, input và output (Nguồn 325). Nhưng lineage không phải truth certificate. Một graph hoàn chỉnh vẫn có thể nối tới span không phù hợp; một Task completed vẫn chỉ nói workflow đã ghi nhận trạng thái đó. Provenance không cấp quyền truy cập, không chứng minh clinical correctness và không biến inference thành fact.

Minh thử rút bớt các cạnh để packet dễ đọc. Cậu giữ source ID và claim, bỏ transformation reason cùng freshness.

“Nếu người review không biết claim đã được tóm tắt từ đâu,” Linh nói, “họ không thể phân biệt source nói điều đó hay summarizer đã thêm vào.”

Tôi thêm một nút `uncertainty` và một tập `conflict-set` bên cạnh claim. Review packet phải cho thấy phần được kiểm, phần chưa kiểm và điều kiện khiến packet phải dừng. L33-B, nếu sau này được cấp phép chạy local synthetic, sẽ drop từng node, edge, version hoặc reason để kiểm contract. Hiện chưa có bằng chứng rằng provenance graph của ASCLEPIUS đầy đủ.

## Trạng thái bằng chứng phải có kiểu

Minh muốn adapter trả về `data` hoặc `null`. Lan thay bằng một union có kiểu:

```text
fresh_comparable
stale
not_found
permission_denied
parse_failure
contradictory
not_comparable
unsupported_action
```

Các trạng thái này không thể đổi tên cho tiện. `permission_denied` nói rằng request không được phép hoặc không thỏa điều kiện truy cập. `not_found` nói rằng không tìm thấy representation theo contract. Cả hai đều không có nghĩa “không có finding”. `stale` không có nghĩa hiện trạng đã thay đổi theo hướng nào. `parse_failure` không phải dữ liệu âm tính. `contradictory` không phải một số có thể trung bình hóa. `not_comparable` không phải contradiction, vì hai kết quả có thể dùng định nghĩa, quần thể hoặc thời gian khác nhau.

Đây là suy luận thiết kế dựa trên semantics của resource và governance (Nguồn 1; 314; 327). Nó chưa phải observed behavior. Policy phải giữ state gốc, reason code, locator và redaction; verifier không được collapse chúng thành `false` để model dễ dùng.

| Evidence state | Output được phép chuẩn bị | Bước dự kiến |
|---|---|---|
| fresh, comparable | claim, span, uncertainty và provenance | reviewable_support nếu các obligation khác đủ |
| stale | claim kèm tuổi dữ liệu và gap | hold hoặc request_more_evidence |
| permission_denied | reason đã redacted trong phạm vi cho phép | hold hoặc escalate |
| not_found | trạng thái tìm kiếm theo contract | request_more_evidence |
| contradictory | các span và conflict set | hold hoặc escalate |
| not_comparable | lý do không so sánh được | hold |
| unsupported_action | action bị policy từ chối | escalate hoặc hold |

`reviewable_support` chỉ là nhãn của reference design: đủ điều kiện đóng gói cho người review theo policy fixture. Nó không nghĩa claim đúng, an toàn, được chấp thuận hay có thể thực thi. L33-C được đề xuất để thay từng state trong fixture trong khi giữ điểm confidence cố định. Mục tiêu là phát hiện policy chỉ nhìn score rồi bỏ qua stale, conflict hoặc not-comparable; kiểm tra chưa chạy.

## Policy có phiên bản và biết dừng

Phương viết input của policy engine thành một dòng dài: intended use, actor role, purpose, tenant, resource/field scope, freshness, evidence state, conflict, allowed output, human role, policy version và correlation key.

“Đừng biến nó thành một threshold confidence,” Lan nói. “Điểm cao không sửa được bằng chứng cũ.”

Policy engine nên trả về `decision`, `reason_codes`, `obligations`, `next_allowed_step` và audit metadata. Nếu không nhận ra một state, default phải là hold hoặc escalate tùy contract, không phải allow. Policy version phải nằm trong packet để người review biết rule nào đã tạo decision. Khi rule thay đổi, hai packet giống dữ liệu nhưng khác policy version không được giả vờ là cùng một quyết định.

Tôi vẽ state transition:

```text
candidate
   ├─ đủ evidence obligations ─> reviewable_support
   ├─ thiếu hoặc stale ───────> hold / request_more_evidence
   ├─ conflict / not-comparable -> hold
   ├─ thiếu owner hoặc role ──> escalate
   └─ action ngoài contract ──> unsupported_action / hold
```

Đây là state design, không phải kết quả chạy. L33-C và L33-G vẫn đề xuất, chưa chạy. Một policy “pass” chỉ nói candidate phù hợp điều kiện đóng gói đã khai báo; nó không ban hành clinical recommendation.

## Least privilege nằm ở mọi biên

Minh đưa ra ý tưởng hợp lý: nếu verifier thiếu span, cho nó gọi retrieval tool thứ hai. Phương lắc đầu.

“Tool thứ hai đọc tenant nào? Với purpose nào? Những field nào? Retry bao nhiêu lần? Nó có thể trả payload vượt scope không?”

Verifier trong contract hiện tại chỉ đọc packet và evidence đã được cấp. Nó có thể trả `request_more_evidence` kèm locator cần bổ sung, role cần nhận, reason và stop condition. Nó không tự đổi purpose, mở patient bundle, gọi resource ngoài allow-list, chuyển sang tenant khác hay tạo write payload.

Least privilege vì vậy không chỉ là đưa ít dữ liệu hơn. Nó gồm data scope, field/resource scope, tool scope, action scope, tenant/purpose, freshness window và retry budget. Pre-call authorization kiểm request trước khi gọi tool; post-call validation kiểm output sau khi tool trả về. Một role label không tự cấp quyền. Một patient identifier không tự cấp quyền. Một retrieval success cũng không tự thành permission.

CDS Hooks mô tả context, prefetch, card, suggestion, action và link; nó không tự cấp queue ownership, consent, escalation, clinical authority hay host permission cho mọi action (Nguồn 324). FHIR read/search trả về representation theo contract, không tự chứng minh resource đúng cho purpose đang xét (Nguồn 1). Purpose, policy và authority vẫn phải được khóa trong access/consent design; tài liệu không tự biến ASCLEPIUS thành compliant (Nguồn 314; 327).

L33-D sẽ thử các request ngoài allow-list trong fixture: đổi field, tenant, purpose, action hoặc retry scope. Expected response của thiết kế là deny/hold/audit. Chưa có observed denial nào để kể như kết quả.

## Approval packet là một lời mời chịu trách nhiệm

Tuấn phác một queue item có hai nút `accept` và `override`. Lan yêu cầu xóa hai nút khỏi bản vẽ trong lúc đầu.

“Trước hết phải biết người review đang chấp nhận điều gì,” cô nói.

Packet cần có claim và exact spans; source locator, version và freshness; transformation; uncertainty; conflict; missing hoặc denied state; policy version và reason; permitted disposition; prohibited action; stop condition; escalation owner; correlation key; audit link. Nó phải nói rõ agent đã làm gì và chưa làm gì.

Một human transition có thể được mô hình hóa:

```text
queued -> accepted
       -> overridden
       -> deferred
       -> request_more_evidence
       -> escalated
```

Mỗi transition cần authorized role, rationale, timestamp và context của policy version. `accepted` trong schema chỉ là một trạng thái có thể có trong intended workflow. Nó không phải approval đã xảy ra trong phần này. Queue item cũng không phải order. FHIR Task có thể mô tả một công việc và vòng đời của nó, nhưng status completed không chứng minh recommendation đúng (Nguồn 325).

Phương thêm một điều kiện: nếu không có owner hợp lệ, packet không được tự gửi lại vô hạn, tự hạ policy hoặc tự chọn người khác. Escalation là stop condition có chủ ý, cần reason và đường quay lại. L33-E và L33-G chỉ là contract proposal; chưa có queue, người nhận, SLA hay human validation.

## Hai verifier cùng sai

Để minh họa, Sơn đặt cùng một retrieved context thiếu contradiction trước mặt hai verifier hư cấu. Cả hai trả về cùng candidate. Minh mỉm cười: “Nếu thêm verifier thứ ba, ta có majority.”

Lan chỉ vào input. “Ba người cùng đọc một điểm mù vẫn là một điểm mù.”

Agreement có thể bị chia sẻ bởi retrieval lỗi, corpus stale, prompt injection, policy bug, context assembly sai hoặc provenance bị mất cùng một chỗ. Độc lập chỉ có ý nghĩa khi ta biết mức độc lập của input, retrieval, rule, model và failure mode. Trong workflow y tế, majority vote không mặc nhiên là clinical adjudication (Nguồn 314; 315; 322; 323).

Packet vì vậy phải giữ disagreement, evidence trace và common-mode assumptions. Nếu hai verifier đồng ý nhưng một obligation về freshness chưa được kiểm, decision vẫn là hold. Nếu evidence contradiction bị che trong summarizer, consensus chỉ làm lỗi khó nhìn thấy hơn. L33-F được đề xuất để đưa cùng bad retrieval hoặc injected context cho hai verifier và yêu cầu escalation; chưa chạy, chưa có disagreement rate hay safety finding.

Minh sửa nhãn trên giao diện: từ “verified by agents” thành “verification checks proposed; human review required”. Cậu không thích nó, nhưng giữ lại.

## Red-team trước cánh cửa dữ liệu thật

Phương mở backlog và chia threat tree thành tám nhánh:

1. citation trỏ sai span hoặc sai version;
2. provenance mất edge, freshness hoặc transformation reason;
3. denied bị viết thành not-found hoặc negative evidence;
4. context injection cố đổi role, purpose hoặc stop condition;
5. verifier tự gọi tool và mở rộng scope;
6. policy fallback cho phép state không nhận diện;
7. approval queue thiếu owner hoặc replay tạo thêm transition;
8. escalation lặp vô hạn khi recipient bị deny hoặc không tồn tại.

Mỗi nhánh phải có input contract, invariant, reason code, audit fields, stop condition và owner dự kiến. Red-team ở đây là kế hoạch kiểm local synthetic, không phải tuyên bố đã tìm thấy hay loại bỏ lỗi. L33-A đến L33-H đều đề xuất, chưa chạy. Nếu sau này được cấp phép chạy, fixture manifest, role/policy/tool versions, command, environment, input/output hashes, stdout, stderr, exit status và artifact phải được lưu; khi đó kết luận vẫn chỉ giới hạn ở behavior dưới synthetic assumptions.

Nam đặt thêm replay vào nhánh cuối. Một logical task có thể có nhiều attempt; retry phải giữ correlation key, actor role, purpose, scope, policy version và budget. Audit cần phân biệt logical task, attempt, response, policy decision, human disposition và provenance event. Idempotency key, deduplication và state transition làm rõ contract, nhưng không tự chứng minh exactly-once, availability hay clinical safety trong hệ thống phân tán (Nguồn 1; 314; 327).

Tôi nhìn lại packet ban đầu. Câu “đủ căn cứ” đã bị xóa. Thay vào đó là: “Các obligation sau đã được biểu diễn; các gap sau cần human review; action bị cấm là …; người có role phù hợp cần quyết định …”.

Tuấn hỏi có thể ghi “ASCLEPIUS ready for integration” không.

“Chưa,” tôi nói. “Reference design ready for protocol review.”

Phương chuyển threat-model backlog sang phần 34, nơi consent, purpose, access và governance còn phải được khóa. Lan giữ nguyên stop condition: SUMMARY-17 vẫn **disputed/unresolved/hold**. Nó chưa thành clinical fact, recommendation, MedicationRequest hay order. I001 vẫn **unresolved**, chưa có first divergence hoặc root cause. Không có live integration, clinical result, human approval, order, write, deployment hay workflow outcome trong phần này (Nguồn 1; 314; 315; 322; 323; 324; 325; 326; 327).

Tôi đóng bảng. Điều nhóm có thể bàn giao là một ranh giới rõ hơn: agent có thể trích xuất, kiểm tra, đóng gói và dừng; policy có thể phân loại trạng thái và nêu nghĩa vụ; provenance có thể nối đường đi; approval có thể là một transition có người chịu trách nhiệm trong workflow tương lai. Không thành phần nào được phép biến đường đi thành sự thật.

Ở cuối backlog, Phương để lại một câu hỏi chưa có người nhận: nếu evidence không đủ và role được escalate không thể nhận việc, ai chịu trách nhiệm giữ hệ thống ở trạng thái dừng? Chúng tôi chưa giải quyết câu hỏi đó. Nhưng lần đầu tiên, nó đã xuất hiện như một obligation bắt buộc của thiết kế, thay vì một khoảng trắng trong packet.

### Ranh giới bằng chứng

Phần này là educational technical fiction. Nhân vật, phòng họp, packet, graph, fixture và threat tree là hư cấu/synthetic design. P014, P024, P025 và các record FHIR/CDS Hooks, human-factors, GMLP được dùng cho semantics, governance và vocabulary; chúng không phải bằng chứng ASCLEPIUS an toàn, hiệu quả, compliant, clinically useful, approved hoặc deployed. L33-A–L33-H và H33-A–H33-H đều đề xuất, chưa chạy. Không có nguồn nào trong phần này chứng minh SUMMARY-17, I001 hay một kết quả lâm sàng.

## Tài liệu tham khảo

- **[1]** HL7 FHIR R4.0.1 specification, https://hl7.org/fhir/R4/ (retrieved 2026-12-12) Normative R4 resource model and RESTful interoperability specification. Validate each resource/profile assertion against the exact R4 section used in a chapter. (nguồn).
- **[314]** U.S. Food and Drug Administration, Clinical Decision Support Software, FDA guidance page, https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software; guidance and CDS criteria (retrieved 2026-12-14 using curl -L --max-time 30). CDS concepts and intended user/use factors; does not classify or clear ASCLEPIUS. (nguồn).
- **[315]** World Health Organization, Ethics and Governance of Artificial Intelligence for Health, 2021, https://www.who.int/publications/i/item/9789240029200; executive summary and recommendations (retrieved 2026-12-14 using curl -L --max-time 30). Health-AI governance guidance on autonomy, safety, transparency, accountability and human responsibility; not performance or approval. (nguồn).
- **[322]** M. Vasey et al., DECIDE-AI, Nature Medicine 28, 2022, 924–933, DOI 10.1038/s41591-022-01772-9, https://www.nature.com/articles/s41591-022-01772-9; guideline items on setting, workflow, human factors and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Early-stage AI decision-support evaluation reporting guidance; not clinical effectiveness evidence. (nguồn).
- **[323]** Xiaoxuan Liu et al., CONSORT-AI Extension, Nature Medicine 26, 2020, 1364–1374, DOI 10.1038/s41591-020-1034-x, https://www.nature.com/articles/s41591-020-1034-x; checklist items on input/output, human interaction and errors (retrieved 2026-12-14 using curl -L --max-time 30). AI clinical-trial reporting extension; not safety evidence. (nguồn).
- **[324]** HL7 International, CDS Hooks 2.0, https://cds-hooks.hl7.org/2.0/; service discovery, prefetch, cards, suggestions, actions and links (retrieved 2026-12-14 using curl -L --max-time 30). Normative CDS Hooks invocation/card contract; does not define queue ownership, SLA or complete audit policy. (nguồn).
- **[325]** HL7 International, FHIR R4 Task, https://hl7.org/fhir/R4/task.html; definition, status, intent, priority, owner, restriction, input and output (retrieved 2026-12-14 using curl -L --max-time 30). Normative task lifecycle and ownership resource; completed status does not prove recommendation correctness. (nguồn).
- **[326]** HL7 International, FHIR R4 Provenance, https://hl7.org/fhir/R4/provenance.html; target, recorded, agent, entity, activity and reason (retrieved 2026-12-14 using curl -L --max-time 30). Normative provenance/audit resource; not truth, authorization or competency certificate. (nguồn).
- **[327]** U.S. FDA, Health Canada and UK MHRA, Good Machine Learning Practice for Medical Device Development: Guiding Principles, 2021, https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles; intended use, representative data, independent testing, human-AI performance and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Regulator-authored lifecycle principles; not clearance or ASCLEPIUS safety evidence. (nguồn).
