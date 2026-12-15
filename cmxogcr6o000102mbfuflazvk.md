---
title: "Chương 32. Những agent có quyền hạn hẹp"
datePublished: 2026-12-15T08:41:24.361Z
cuid: cmxogcr6o000102mbfuflazvk
slug: ch-ng-32-nh-ng-agent-c-quy-n-h-n-h-p
tags: artificial-intelligence, machine-learning, healthcare

---

Nam chiếu trace lên màn hình lúc 9 giờ 17. Không có màu đỏ, không có tiếng chuông. Chỉ có hai dòng JSON giống nhau đến mức đáng ngại.

review-task-17 xuất hiện hai lần dưới cùng một correlation_key. Một attempt kết thúc ở timeout; attempt kia, trong bản mô phỏng, tiếp tục từ một response mà nó không biết đã được ghi nhận ở đâu.

“Em gọi đây là bug retry,” Minh nói.

Nam lắc đầu. “Anh chưa gọi tên nguyên nhân. Anh chỉ thấy hai lần thử và một câu hỏi: logical task là cái gì?”

Tôi kéo ghế lại gần màn hình. Incident này là một trigger hư cấu/synthetic do nhóm đặt ra để điều tra, không phải outage quan sát từ hệ thống thật. Chúng tôi chưa có service production, CDS Hooks call, FHIR server, patient data, model run, alert activation, clinical result, hospital approval hay deployment. Các sơ đồ và bảng trong phần này là reference design; những kiểm tra được nhắc đến đều đề xuất, chưa chạy.

ASCLEPIUS vừa rời khỏi câu hỏi của phần 31: model candidate, policy gate và human disposition phải tách nhau thế nào. Bây giờ Tuấn muốn chia decision map thành nhiều agent để chuẩn bị architecture review. Một agent đọc context. Một agent truy xuất dữ liệu. Một agent dựng card. Một agent chuyển review handoff.

Tuấn nhìn hai dòng trace. “Nếu chia nhỏ, ít nhất chúng ta phải biết mỗi agent được phép làm gì.”

“Và được phép dừng ở đâu,” Lan nói, vừa bước vào.


![Sơ đồ bộ điều khiển với ngân sách 12 bước chỉ được gọi hai công cụ chỉ đọc (read_consent, search_record); công cụ ghi vào hồ sơ không tồn tại nên yêu cầu ghi bị chặn và dừng ở HOLD; mọi chuyển trạng thái được ghi vào nhật ký băm chuỗi 23 sự kiện, sửa một sự kiện bị phát hiện tại seq 3. Bảng bốn lỗi điều khiển: đồng ý bị thu hồi dừng ABSTAIN, hết giờ một lần phục hồi và sẵn sàng cho bác sĩ xem lại, hết giờ liên tục dừng HOLD, cố ghi dừng HOLD.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/1633ad62-e681-42dd-a45e-c92291ba03c6.png)

*Hình 32. Ranh giới của tác tử trong cài đặt tham chiếu: chỉ hai công cụ đọc, không có công cụ ghi, ngân sách bước, thử lại có giới hạn và dừng an toàn; bảng bên dưới là kết cục của bốn lỗi điều khiển được chèn có chủ đích. Nguyên mẫu trên dữ liệu tổng hợp.*

## Một agent không phải là một nhân viên có toàn quyền

Minh mở bản phác thảo đầu tiên. Ở giữa là một ô lớn tên Clinical Agent. Bên trái có toàn bộ patient bundle; bên phải có recommend, create task, retry retrieval và write result.

“Em định để một agent điều phối,” cậu nói. “Nó có đủ dữ liệu thì sẽ ít phải hỏi lại.”

“Ít hỏi lại không phải là một yêu cầu an toàn,” Phương nói. Cô lấy bút đỏ khoanh quanh patient bundle. “Patient identifier không phải authorization. Một context đầy đủ về mặt kỹ thuật có thể thừa về purpose, role, tenant và consent.”

Tôi xóa ô lớn, thay bằng bốn ô nhỏ: workflow context → scoped retrieval agent → candidate preparation agent → clinical safety gateway → review card / hold / escalate.

Một agent, trong thiết kế này, không phải model biết làm việc. Nó là một thành phần workflow có input schema, tool contract, quyền hạn, transition, giới hạn retry và stop condition. Intended use, user, input, output và allowed action phải được định nghĩa cùng nhau; đó là các phần của ranh giới decision support (Nguồn 314; 327). Autonomy, safety, transparency và accountability phải gắn vào việc phân chia trách nhiệm, chứ không thể suy ra từ việc model trả về JSON hợp lệ (Nguồn 315; 327).

Tôi viết state machine tối thiểu:

received → scoped → retrieved → candidate → gateway_checked → reviewable_support / request_more_evidence / escalate / hold → terminal

Scope hoặc purpose mismatch đi về hold. Denied, stale, malformed hoặc conflict cũng vậy, trừ khi policy fixture chỉ rõ một escalation. Các trạng thái này là trạng thái workflow fixture, không phải nhãn lâm sàng. reviewable_support không có nghĩa reviewer sẽ đúng; completed trong một work item cũng không có nghĩa recommendation đúng.

“Vậy retry retrieval nằm ở đâu?” Minh hỏi.

“Trong contract của tool,” Nam đáp. “Không nằm trong trí tưởng tượng của agent.”

## Ít quyền nhất, nhưng không chỉ ít dữ liệu

Phương yêu cầu chúng tôi viết tool-permission matrix trước khi viết prompt.

| Thành phần | Input được phép | Tool/resource | Side effect | Retry budget | Stop condition |
|---|---|---|---|---|---|
| Context agent | hook, role, purpose, tenant, scope, correlation key | không đọc resource ngoài scope | none | 0 | thiếu identity/scope |
| Retrieval adapter | resource references đã được scope | FHIR R4 read/search theo contract | none | hữu hạn, giữ nguyên key | denied, stale, malformed, conflict |
| Candidate agent | representation + provenance/state | không có write tool | review-envelope only | 0 | thiếu source, uncertainty hoặc policy |
| Gateway | candidate, state, policy version | policy check, audit event | không có order/write | không retry tự do | unsupported action, missing role |
| Review handoff | review envelope đã qua gate | Task-like item trong fixture | không tạo order | theo logical-task key | không có owner/role |

Least privilege có ít nhất năm chiều: data scope, tool scope, action scope, freshness/time scope và retry budget. Một role label đơn độc không đủ. Agent retrieval nhưng nhận cả tenant khác vẫn là quá quyền. Agent chỉ được read nhưng không có freshness boundary vẫn có thể đưa dữ liệu cũ vào card. Agent không có write tool nhưng tự retry không giới hạn vẫn có thể làm workflow phát sinh nhiều handoff.

Huy mở tài liệu integration, nhưng không gọi endpoint nào. “Ta khóa vào FHIR R4.0.1 cho ví dụ. read và search mô tả cách lấy representation theo contract. Chúng không nói resource đúng cho use case, mới nhất theo ý nghĩa lâm sàng, hay được phép dùng cho purpose này.” (Nguồn 1)

Context tối thiểu phải chứa hook/workflow point, actor role, purpose, tenant, patient/resource scope, freshness boundary, consent/policy reference, correlation/idempotency key và allowed action. patientId hoặc resource reference không tự cấp quyền truy cập. Đây là schema minh họa, chưa chạy và chưa đại diện cho một authorization policy đã phê duyệt. FHIR Consent chỉ nhắc chúng tôi phải định nghĩa purpose, policy và authority; không cho phép suy ra compliance của ASCLEPIUS (Nguồn 22; 314; 327).

## FHIR trả về resource không có nghĩa là bằng chứng đã sẵn sàng

Minh muốn retrieval adapter trả về data hoặc null để candidate agent dễ xử lý.

“Không,” Huy nói. “null xóa mất lý do.”

Anh thay schema bằng bốn phần: representation (resource hoặc redacted/empty); state (fresh, stale, not_found, permission_denied, parse_failure, contradictory, not_comparable); provenance (locator, version/lastUpdated nếu được phép, source hash); policy (purpose, decision, redaction reason, policy version).

permission_denied không được biến thành not_found, và not_found cũng không được biến thành negative evidence. stale không phải absent; parse_failure không phải “không có bệnh”; contradictory không phải một giá trị có thể trung bình hóa. Các trạng thái này có owner và bước tiếp theo khác nhau (Nguồn 1; 314; 327).

| State retrieval | Card được phép nói | Gateway dự kiến |
|---|---|---|
| fresh và comparable | nguồn đã dùng, version/freshness và uncertainty | có thể xem xét candidate |
| stale | dữ liệu cũ trong cửa sổ policy fixture | hold hoặc request thêm evidence |
| permission_denied | nguồn không khả dụng vì quyền | hold/escalate, không suy ra âm tính |
| not_found | không nhận được resource theo contract | request thêm evidence, không suy ra âm tính |
| contradictory | conflict state và locator được phép | hold/escalate để review |
| parse_failure | lỗi representation, không phải clinical finding | hold |

Bảng này chưa phải kết quả của L32-B. L32-B chỉ là retrieval matrix được đề xuất; chưa có fixture run, stdout, metric hay pass/fail. Nó giúp tránh một lỗi tư duy: coi HTTP response là bằng chứng dữ liệu đã đủ dùng.

FHIR Provenance có thể nối target, recorded, agent, entity, activity và reason để lineage event truy lại được (Nguồn 21; 326). Nhưng provenance không phải truth certificate, không cấp authorization và không biến resource sai thành đúng. Huy ghi thêm: retrieval response là input có provenance; candidate là inference có policy metadata.

## Card dừng trước order

Huy vẽ một CDS Hooks-style card: summary là candidate cần review; indicator là warning; detail ghi resource A fresh, resource B stale, resource C denied; source là locator/version trong phạm vi được phép; suggestion là Request more evidence (review-only).

“Nếu suggestion là Create review task, host có thể biến nó thành order không?” Minh hỏi.

Lan quay lại. “Đừng để danh từ quyết định thay cho contract. Card là presentation của candidate và trạng thái review. Suggestion là proposed interaction. Nó không tự là order, diagnosis, clinical fact hay quyền ghi.”

CDS Hooks 2.0 mô tả discovery, hook context/prefetch, cards, suggestions, system actions và links; spec không tự cấp queue ownership, SLA, consent, escalation rota, clinical authority hay quyền host thực thi mọi action (Nguồn 2; 324). Card của ASCLEPIUS chỉ chứa review envelope. Mọi order hoặc FHIR/EHR write phải là boundary riêng, có human transition được ủy quyền trong intended workflow. Phần này không tạo write payload và không gọi host thật.

“Còn một Task?” Tuấn hỏi.

Huy viết focus, owner, status và priority lên bảng. FHIR R4 Task có thể biểu diễn work item với intent, status, priority, owner, input, output và lifecycle (Nguồn 325). Nhưng Task-like item chỉ nói có một việc review đang được theo dõi. completed không nói candidate đúng, người review đúng, hay order đã được phép. Nó cũng không phải đường tắt để agent có clinical authority.

Phương thêm một đường khác: Provenance-like audit event. Nó nối candidate với resource version, agent, policy và transition; nó không phán quyết clinical truth.

## Clinical safety gateway: chiếc phễu không làm phép màu

Linh mở bảng protocol. “Em muốn tạo test matrix,” cô nói, “nhưng chưa cho ai gọi là đã test.”

Chúng tôi thống nhất gọi lớp giữa candidate và card là clinical safety gateway của reference design. Nó không phải feature có sẵn của CDS Hooks hay FHIR. Nó là policy layer ASCLEPIUS đề xuất để làm điều kiện dừng thành explicit.

identity/scope → purpose/permission → freshness/temporal context → schema/provenance → conflict/uncertainty → action boundary → idempotency/retry → reviewable / hold / request_more_evidence / escalate

Gateway phải fail closed khi không biết. “Không biết” không có nghĩa bệnh nhân âm tính; nó có nghĩa hệ thống chưa đủ điều kiện để chuyển candidate qua boundary tiếp theo. reviewable_support chỉ là nhãn policy trong fixture. Nó không phải clinical recommendation, safety result hay evidence rằng reviewer sẽ hành động đúng.

L32-A đến L32-G được đề xuất để kiểm context contract, retrieval state, card fields, adversarial gateway path, retry/idempotency, Task/Provenance serialization và human-boundary tabletop. Tất cả đều đề xuất, chưa chạy; không có metric, pass/fail, human acceptance, clinical result hoặc workflow result. H32-A đến H32-H vẫn là giả thuyết.

Lan chỉ vào permission_denied. “Nhánh này phải giữ nguyên lý do. Nếu đổi thành not_found, người review sẽ tưởng dữ liệu không tồn tại. Nếu đổi thành negative, chúng ta đã tạo một kết luận không có trong input.”

Phương gật đầu. “Audit của deny không được làm lộ nội dung bị deny. Chỉ giữ decision, policy version, role, purpose và reason đã redacted trong phạm vi được phép.”

Gateway làm rõ policy boundary và đường dừng. Nó không biến thiết kế thành hệ thống đã an toàn.

## Retry không được tạo thêm quyền

Nam trở lại với hai task trên màn hình. “Có ba khái niệm cần tách: một logical task, nhiều attempt, và các transition đã commit.”

Incident synthetic có thể được biểu diễn như sau: logical task K17 có attempt 1 retrieve rồi timeout; attempt 2 giữ nguyên scope và purpose, nhận response; deduplication đối chiếu K17 cùng transition key; audit ghi attempt 2 nhưng không tạo task K18.

Idempotency key giúp nhiều lần gửi cùng một logical request được nhận diện như cùng một work item trong contract. Deduplication giúp tránh ghi cùng transition hai lần. State machine giúp kiểm tra transition nào hợp lệ. Nhưng ba thứ đó không tự chứng minh exactly-once trong hệ thống phân tán, không chứng minh availability và không chứng minh clinical safety (Nguồn 1; 314; 327).

Nam ghi các invariant đề xuất: retry giữ correlation_key, actor role, purpose, scope và policy version; retry không tăng action scope và không biến review-only thành write; một logical task không có hai terminal transition cùng loại; timeout, malformed response, missing role và gateway exception đi về hold/escalate; attempt được audit riêng với logical task.

Chưa có invariant nào được chạy. Chúng là điều kiện mà L32-D và L32-E có thể kiểm trong lab local synthetic nếu protocol được phê duyệt. Không có FHIR server, queue, EHR hay third-party system nào trong phần này.

Audit envelope cần phân biệt logical task với attempt, retrieval response với candidate inference, policy decision với human disposition và provenance event với truth certificate. Có thể giữ source_locator, source_hash nếu được phép, policy_version, actor_role, reason, timestamp, attempt_id và transition_key. Audit tốt làm cho replay đặt được câu hỏi đúng; nó không làm kết luận ban đầu đúng hơn.

## Hai agent cùng gật đầu vẫn có thể cùng sai

Minh đề xuất một reviewer agent. Nếu agent dựng card và agent kiểm tra card cùng đồng ý, cậu nói, có lẽ nhóm giảm được escalation.

Linh lấy cùng fixture conflict. Cô cho cả hai agent nhìn representation thiếu source thứ hai nhưng không nói phần nào đã bị deny. Hai agent tạo cùng candidate.

Minh cười. “Thấy chưa?”

Lan không cười. “Chúng cùng dùng một blind spot.”

Agreement giữa nhiều agent không loại bỏ shared retrieval failure, common policy bug, unsupported context hay assumption sai. Nếu dùng agent thứ hai, output cần giữ disagreement, evidence trace và uncertainty; majority vote không mặc nhiên là clinical adjudication (Nguồn 314; 315; 322; 323). L32-G chỉ là tabletop contract cho accept, override, defer và request_more_evidence với role và rationale. Nó chưa phải human study, clinical review hay workflow validation.

Tôi sửa nhãn từ agent quyết định thành agent prepares a bounded review packet. Packet đưa ra context đã scope, retrieval states, candidate, source locators, uncertainty, policy reason, allowed next step và stop condition. Nó làm cho người có thẩm quyền thấy rõ việc gì đã xảy ra và việc gì chưa xảy ra; nó không thay con người tạo disposition.

## Bàn giao không phải là sẵn sàng tích hợp

Tuấn muốn ghi trên slide: ASCLEPIUS ready for integration.

“Không,” tôi nói. “Ghi reference design ready for protocol review.”

Lan đọc lại các boundary: không có order, write, alert, queue activation, live CDS Hooks call, FHIR Task hay Provenance record thật, partner approval hoặc deployment. Phương giữ consent, purpose, access và governance cho phần 34. Linh giữ evidence verification, policy engine và human approval cho phần 33. Nam giữ retry, observability và failure containment ở mức thiết kế.

Chúng tôi chốt workflow: context → scoped retrieval → candidate → safety gateway → card / hold / escalate → scoped human disposition → audit.

Một agent được cấp ít context nhất đủ cho nhiệm vụ; tool chỉ có quyền đúng contract; gateway quyết định candidate được hiện diện hay phải dừng; retry không tạo quyền mới hoặc logical task mới; audit nối các transition. Đó là safety constraint provisional, không phải deployment policy, clinical validation hay workflow approval.

Nam đề nghị mô phỏng lại hai task trong lab local. Linh ghi ngay bên cạnh: đề xuất, chưa chạy. Incident retry giúp đặt đúng câu hỏi về commit boundary, deduplication và stop condition; nó chưa cho phép kết luận root cause production.

Trước khi rời phòng, Minh hỏi: “Vậy agent đã giải quyết được SUMMARY-17 chưa?”

“Chưa,” Lan nói. “Card, retrieval và provenance không biến một tranh chấp thành sự thật.”

Tôi đóng bảng. SUMMARY-17 vẫn disputed/unresolved/hold. I001 vẫn unresolved, chưa có first divergence hay root cause. Không có agent nào được phép dùng một retry thành công, một card đẹp hay sự đồng thuận của agent khác để vượt qua những dòng đó.

Điều chúng tôi có thể bàn giao chỉ là một giới hạn rõ hơn: agent được quyền chuẩn bị, kiểm tra và dừng trong phạm vi hẹp. Câu hỏi tiếp theo là bằng chứng nào đủ để policy engine và một người có thẩm quyền cho phép hành động. Chúng tôi để câu hỏi ấy trên bảng cho phần 33; consent, purpose, access và governance vẫn mở cho phần 34.

### Ranh giới bằng chứng

Các nguồn FHIR R4.0.1, FHIR Provenance, FHIR Consent, CDS Hooks 2.0, FHIR Task, tài liệu về intended use/human factors và GMLP chỉ hỗ trợ semantics, nguyên tắc thiết kế và vocabulary được trình bày ở đây (Nguồn 314; 327)–(Nguồn 314; 315; 322; 323). Chúng không phải bằng chứng rằng ASCLEPIUS an toàn, hiệu quả, compliant, clinically useful hay ready. Tất cả agent, trace, card, fixture, gateway và incident trong chương là hư cấu/synthetic design; L32-A–L32-G và H32-A–H32-H đều đề xuất, chưa chạy. Không có live integration, clinical result, deployment hay human approval (Nguồn 1; 21; 22; 314; 315; 324; 325; 326; 327).

## Phòng thí nghiệm nhỏ: bốn lỗi điều khiển của một tác tử chỉ đọc

Trong cài đặt tham chiếu `labs/l14_asclepius`, bộ điều khiển chỉ có hai công cụ (`read_consent`, `search_record`), không có công cụ ghi, ngân sách 12 bước và đúng một lần thử lại. Bốn lỗi điều khiển được chèn có chủ đích: khi đồng ý bị thu hồi, tác tử dừng ngay ở INTAKE và bỏ cuộc (ABSTAIN) trước khi chạy giai đoạn nào; công cụ hết giờ một lần thì được thử lại và bản tóm tắt tiếp tục tới mức sẵn sàng cho bác sĩ xem lại; hết giờ liên tục thì dừng ở HOLD thay vì đoán kết quả; một yêu cầu ghi vào hồ sơ bị chặn và dừng ở HOLD. Ở một lần chạy riêng (một ca có lỗi bỏ phủ định), mọi chuyển trạng thái đi vào một nhật ký băm chuỗi gồm 23 sự kiện; sửa sự kiện có số thứ tự 3 (đếm từ 0, tức sự kiện thứ tư) bị phát hiện đúng tại đó. Đây là nguyên mẫu review-only trên dữ liệu tổng hợp.

## Tài liệu tham khảo

- **[1]** HL7 FHIR R4.0.1 specification, https://hl7.org/fhir/R4/ (retrieved 2026-12-12) Normative R4 resource model and RESTful interoperability specification. Validate each resource/profile assertion against the exact R4 section used in a chapter. (nguồn).
- **[2]** HL7 CDS Hooks 2.0, https://cds-hooks.hl7.org/2.0/ (retrieved 2026-12-12) Published hook-based CDS interoperability specification. Use the exact release and hook definitions selected by the integration. (nguồn).
- **[21]** HL7. FHIR R4 Provenance, §§6.3.1–6.3.2. https://hl7.org/fhir/R4/provenance.html (retrieved 2026-12-12). Normative R4 semantics for activity, agent, entity and target/version trace; provenance supports investigation and does not validate truth. (nguồn).
- **[22]** HL7. FHIR R4 Consent, §§6.2.1, 6.2.4–6.2.6. https://hl7.org/fhir/R4/consent.html (retrieved 2026-12-12). R4 Trial Use resource and policy/purpose scope; legal effect and authority depend on policy domain and jurisdiction. (nguồn).
- **[314]** U.S. Food and Drug Administration, Clinical Decision Support Software, FDA guidance page, https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software; guidance and CDS criteria (retrieved 2026-12-14 using curl -L --max-time 30). CDS concepts and intended user/use factors; does not classify or clear ASCLEPIUS. (nguồn).
- **[315]** World Health Organization, Ethics and Governance of Artificial Intelligence for Health, 2021, https://www.who.int/publications/i/item/9789240029200; executive summary and recommendations (retrieved 2026-12-14 using curl -L --max-time 30). Health-AI governance guidance on autonomy, safety, transparency, accountability and human responsibility; not performance or approval. (nguồn).
- **[322]** M. Vasey et al., DECIDE-AI, Nature Medicine 28, 2022, 924–933, DOI 10.1038/s41591-022-01772-9, https://www.nature.com/articles/s41591-022-01772-9; guideline items on setting, workflow, human factors and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Early-stage AI decision-support evaluation reporting guidance; not clinical effectiveness evidence. (nguồn).
- **[323]** Xiaoxuan Liu et al., CONSORT-AI Extension, Nature Medicine 26, 2020, 1364–1374, DOI 10.1038/s41591-020-1034-x, https://www.nature.com/articles/s41591-020-1034-x; checklist items on input/output, human interaction and errors (retrieved 2026-12-14 using curl -L --max-time 30). AI clinical-trial reporting extension; not safety evidence. (nguồn).
- **[324]** HL7 International, CDS Hooks 2.0, https://cds-hooks.hl7.org/2.0/; service discovery, prefetch, cards, suggestions, actions and links (retrieved 2026-12-14 using curl -L --max-time 30). Normative CDS Hooks invocation/card contract; does not define queue ownership, SLA or complete audit policy. (nguồn).
- **[325]** HL7 International, FHIR R4 Task, https://hl7.org/fhir/R4/task.html; definition, status, intent, priority, owner, restriction, input and output (retrieved 2026-12-14 using curl -L --max-time 30). Normative task lifecycle and ownership resource; completed status does not prove recommendation correctness. (nguồn).
- **[326]** HL7 International, FHIR R4 Provenance, https://hl7.org/fhir/R4/provenance.html; target, recorded, agent, entity, activity and reason (retrieved 2026-12-14 using curl -L --max-time 30). Normative provenance/audit resource; not truth, authorization or competency certificate. (nguồn).
- **[327]** U.S. FDA, Health Canada and UK MHRA, Good Machine Learning Practice for Medical Device Development: Guiding Principles, 2021, https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles; intended use, representative data, independent testing, human-AI performance and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Regulator-authored lifecycle principles; not clearance or ASCLEPIUS safety evidence. (nguồn).