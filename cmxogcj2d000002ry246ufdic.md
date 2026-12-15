---
title: "Chương 30. Câu trả lời có quyền từ chối"
datePublished: 2026-12-15T08:41:13.805Z
cuid: cmxogcj2d000002ry246ufdic
slug: ch-ng-30-c-u-tr-l-i-c-quy-n-t-ch-i
tags: artificial-intelligence, machine-learning, healthcare

---

Tin nhắn của Minh đến lúc 8 giờ 17, ngay khi tôi đặt tay lên tay nắm cửa phòng họp.

> `insufficient evidence`

“Card đã biết từ chối rồi,” cậu viết thêm. “Nhưng nó phải gửi cho ai?”

Candidate card của ASCLEPIUS có dòng tóm tắt, vài nguồn tham chiếu, màu vàng cho trạng thái review, nhưng `recipient`, `queue` và `deadline` đều trống. Ở phần trước, một badge `fused` đã che giấu modality nào được dùng và modality nào bị từ chối. Bây giờ chữ “hold” cũng đang che giấu công việc phía sau nó.

Lan đặt cốc cà phê xuống. “Một câu chung như vậy không nói được phải tìm nguồn mới, xin quyền truy cập, đối chiếu xung đột hay báo lỗi hệ thống.”

Phương không ngồi xuống ngay. Cô đọc lại ba ô trống, rồi lấy bút đỏ gạch dưới `recipient`. “Đừng điền tên người trực gần nhất để làm wireframe đẹp hơn. Nếu ảnh bị từ chối vì purpose, tôi không thể giả định người đầu tiên trong danh bạ có quyền xem phần còn lại.”

Minh xoay laptop về phía cô. “Em chỉ muốn card không kết thúc bằng một màu vàng.”

“Vậy hãy cho nó một hành động hợp lệ,” Phương nói. “Hành động đó phải nói được ai có thể nhận, vì sao họ được nhận, và nếu không ai đủ điều kiện thì chuyện gì xảy ra.”

Khoảng trống trên card vì thế biến thành câu hỏi của buổi họp: không phải làm thế nào để hệ thống trả lời nhanh hơn, mà làm thế nào để một lần từ chối không biến mất giữa giao diện và trách nhiệm.



![Biểu đồ cột: 10 ca đối chứng sạch đều sẵn sàng cho bác sĩ xem; 150 lần chạy có lỗi chèn gồm 60 cần xem lại, 80 bị giữ và 10 bỏ cuộc, không ca nào sẵn sàng. Bên phải liệt kê từng kịch bản lỗi và số lần chạy dẫn tới mỗi kết cục.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/b8b7f650-d746-4cdc-8842-a8173a1e764b.png)

*Hình 30. Disposition là quyết định có người nhận phần việc còn lại: trong cài đặt tham chiếu, 60 lần chạy có lỗi chuyển cho người xem, 80 bị giữ, 10 bỏ cuộc và không lần nào đến mức sẵn sàng; 0/10 ca sạch bị giữ nhầm. Lỗi chèn có chủ đích trên dữ liệu tổng hợp.*

## Từ confidence badge đến disposition

Tôi tách hai việc thường bị trộn. Candidate có thể mang uncertainty. Policy layer quyết định candidate đủ điều kiện cho intended use hay phải giữ lại. Human reviewer, trong phạm vi được cấp, mới tạo disposition của con người. `abstain` vì thế là một trạng thái có lý do và hậu quả vận hành, không phải một confidence score thấp (Nguồn 314; 315; 316; 317).

Selective classification cho phép hệ thống reject một phần input. Risk khi đó phải được xem cùng coverage của phần được nhận, thay vì chỉ báo accuracy trên toàn bộ tập (Nguồn 316; 317). Nhưng coverage không cho ta ngưỡng lâm sàng. Ngưỡng phải gắn intended use, reference standard, chi phí sai, năng lực người nhận và quy tắc handoff. ASCLEPIUS chưa có những thứ đó.

Tôi viết lên bảng:

```text
answer  → candidate support, còn reviewable
review  → cần người xem với context đầy đủ
abstain → chưa được trả lời trong intended use
```

Lan gạch chân `reviewable`. “Đừng gọi answer là fact. Tôi phải thấy nguồn đã dùng, nguồn không dùng và lý do hệ thống dừng.”

Chúng tôi thay `insufficient_evidence` bằng reason code có cấu trúc: `missing_source`, `permission_denied`, `stale`, `alignment_ambiguous`, `cross_modal_conflict`, `provenance_break`, `unsupported_intent`, `system_unavailable`. Reason phải mô tả điều kiện kiểm được và bước tiếp theo, chứ không chỉ là câu chữ cho giao diện (Nguồn 314; 315; 327). `permission_denied` không được retry bằng cách lách quyền; `stale` cần cutoff hoặc nguồn mới; `conflict` cần evidence packet; `system_unavailable` cần status và escalation.

Một citation cũng chưa đủ. Retrieval relevance và citation/generation fidelity là hai câu hỏi khác nhau (Nguồn 318). Locator nhưng stale, incomplete hoặc không được phép dùng vẫn không mở khóa câu trả lời. Candidate cần freshness, authorization, completeness và contradiction state.

## Một packet đi qua các trạng thái

Để không biến state machine thành sơ đồ trang trí, Linh lấy một packet hoàn toàn tổng hợp viết lên bảng. Đây là worked example để kiểm tra phép tính và invariant; nó chưa chạy trong queue thật và không đại diện cho bệnh nhân, model hay clinical performance.

Packet `S-17` có `reason=permission_denied`, `uncertainty=0.18`, `urgency=medium`, một `idempotency_key` duy nhất và `transition_version=0`. Vì nguồn cần thiết không được phép dùng, policy không cho packet đi tới `answer`. Nó đi qua chuỗi tối thiểu:

```text
candidate(v0)
  --policy: permission_denied--> held(v1)
  --registry: no permitted recipient--> escalated(v2)
  --audit sink unavailable--> escalation_required(v3)
```

Ở mỗi mũi tên, chúng tôi kiểm bốn invariant: (1) không có transition nào làm mất reason hoặc evidence gap; (2) không có state nào tạo recommendation, order hay write; (3) `transition_version` tăng đúng một lần và một idempotency key không tạo hai work item; (4) audit failure không được ghi là `resolved`. Vì vậy `S-17` ở `escalation_required` vẫn giữ `permission_denied`, owner rỗng, attempt count là 1 và `next_action=governance_escalation`; đây là trạng thái kiểm được của thiết kế tổng hợp, không phải kết quả vận hành.

Linh đặt ngón tay lên nhánh cuối. “Nhánh này không phải phần trang trí của sơ đồ. Nếu audit sink hỏng mà state vẫn đi tiếp, một synthetic check phải bắt được việc đó trước khi chúng ta bàn về queue.” Cô viết `expected transition` cạnh từng mũi tên, rồi khoanh những chỗ còn thiếu event clock và retry semantics. “Tôi chưa chạy gì cả. Nhưng nếu chưa khóa những điều kiện này, cũng chưa có lý do để gọi một packet là đã được bàn giao.”

Lan khoanh ô `resolved`. “Nếu không còn evidence mới thì trạng thái cuối cũng không có nghĩa là câu trả lời đúng.” Huy thêm một kiểm tra khác: Task nếu được dùng để bao gói review vẫn là một FHIR resource có references, status và constraints cần implementation profile; profile đó phải nói rõ reference nào được phép, lifecycle nào hợp lệ và host nào chịu trách nhiệm. Tên `completed` của Task chỉ kết thúc work item theo contract ấy, không chứng minh nội dung clinical đúng.

Tôi thêm một bảng risk–coverage nhỏ bên cạnh. Giả sử một evaluation fixture có 10 input tổng hợp: 6 input được nhận (`answer` hoặc `reviewable`), trong đó 1 sai theo reference standard giả định; 4 input bị abstain vì thiếu hoặc bị từ chối evidence. Khi đó coverage là $6/10=0.60$, selective risk trên phần được nhận là $1/6\approx0.167$, còn tỷ lệ abstain là $4/10=0.40$. Nếu policy nhận thêm một input đang hold và input đó sai, coverage thành $0.70$ và selective risk thành $2/7\approx0.286$. Con số thay đổi vì tập được nhận thay đổi; nó không tự cho biết clinical utility, ngưỡng an toàn hay người nào phải nhận case (Nguồn 316; 317). Các số này chỉ là arithmetic trên fixture giả định, không phải measurement của ASCLEPIUS.

“Vậy invariant mới là thứ chúng ta có thể test trước,” Minh nói.

“Đúng,” tôi đáp, “còn risk là thứ phải test với reference standard, intended use và recipient thật trước khi gọi là evidence.”

## Recipient không phải là một chức danh

Huy mở bảng có các cột `role`, `scope`, `capability`, `service`, `shift`, `escalation_authority`, `purpose`.

“Route cho `doctor` chẳng nói được doctor nào, service nào, có được xem evidence này không, và có quyền làm gì với packet.”

Minh kéo một dòng mới vào wireframe: `nearest_on_call`. “Nếu chưa có registry thật, ít nhất mình có thể route theo người trực gần nhất để không làm case đứng yên?”

Phương đóng laptop của cậu lại, không mạnh tay nhưng đủ để câu đề xuất dừng ở đó. “Không. ‘Gần nhất’ là thuộc tính vị trí, không phải quyền truy cập hay năng lực adjudicate. Với `permission_denied`, route sai còn làm lộ purpose và evidence gap.”

Tôi thêm `recipient_registry`. Recipient hợp lệ cần capability phù hợp với reason, scope phù hợp với purpose, trạng thái sẵn sàng trong fixture, và không có conflict theo policy. Nếu không có recipient, candidate vẫn `held`, kèm `no_valid_recipient`; nó không tự gửi cho người gần nhất (Nguồn 314; 315; 322; 327). Huy bổ sung rằng registry phải trả về một quyết định có thể truy nguyên, không chỉ một tên hiển thị. Linh biến tranh luận thành các nhánh fixture: recipient hợp lệ, không có recipient, permission không khớp và retry sau khi registry thay đổi.

Để không lẫn trách nhiệm, chúng tôi tạm ghi một mapping conceptual lên bảng; đây là thiết kế, không phải danh sách người được cấp quyền:

| Bước | Thành phần chịu trách nhiệm | Được làm | Không được làm |
|---|---|---|---|
| policy gate | AI/policy service | tạo reason, giữ candidate, đề xuất route | adjudicate clinical conflict, write/order |
| registry/queue | integration workflow | kiểm capability/scope, tạo một work item, giữ lineage | tự cấp quyền, coi `queued` là đã review |
| human review | reviewer trong scope | xem packet, yêu cầu evidence, ghi rationale | biến hold thành fact nếu thiếu căn cứ |
| escalation/audit | governance boundary | giữ case khi không có recipient hoặc audit lỗi | ghi `resolved` khi không có dấu vết |

Bảng này trả câu hỏi của Minh về “ai nhận” bằng một chuỗi điều kiện, không bằng một chức danh. Nó cũng cho Phương một chỗ để kiểm purpose và access trước khi Lan phải nhìn vào reviewer context.

AI có thể đề xuất route trong registry. AI không tự cấp quyền, adjudicate clinical conflict, ký fact hay đóng hold như human decision. Lan cần thấy vì sao case đến với cô; Phương cần thấy purpose và access decision; Huy cần giữ manifest và lineage.

Minh hỏi có thể tự gọi CDS Hook để đẩy cảnh báo không. CDS Hooks mô tả EHR gọi dịch vụ trong context rồi nhận cards, suggestions hoặc system actions; card có source và link (Nguồn 324). Nhưng hook không tự định nghĩa queue owner, SLA, escalation rota hay audit policy. Một card là integration surface, chưa phải workflow. Trong phần này chúng tôi không gọi hook thật và không gửi action thật.

## Queue và lần chạm không được lặp lại

Linh hỏi: “Retry hai lần thì sao? Một case có thể hiện hai lần trong hàng đợi.”

Queue item cần `case_surrogate`, `reason_codes`, `urgency_class`, `created_at`, `available_at`, `dependency`, `owner`, `attempt_count`, `idempotency_key`, `correlation_id` và `transition_version`. FIFO không đủ cho item đang chờ evidence, item đã có owner và item sắp hết hạn. Priority phải là policy đã đăng ký, không phải số model tự phát (Nguồn 322; 327). Idempotency key chống duplicate; transition token ngăn hai reviewer cùng claim.

Tôi vẽ:

```text
candidate → held → routed → queued → claimed → reviewing → resolved
                    │         │         ├→ needs_more_evidence
                    │         └→ rerouted ├→ rejected
                    └→ escalated           └→ abstain_confirmed
queued/claimed → expired → escalated
```

Mỗi chuyển trạng thái phải có actor hoặc service, reason, policy version và timestamp. `resolved` chỉ nói workflow có disposition; không nói recommendation đúng và không cấp quyền ghi hồ sơ.

FHIR R4 `Task` có thể biểu diễn một review request với intent, status, priority, owner, input, output và vòng đời handoff (Nguồn 325). Huy đặt một khung Task lên bảng rồi ghi “envelope”. Task chứa công việc review; nó không phải clinical order. `completed` không phải evidence recommendation đúng.

## SLA là một dòng thời gian

Ô `deadline` đã có giao diện trước khi có hợp đồng. SLA cần event bắt đầu, clock, timezone, pause/resume reason, holiday rule nếu có, deadline, cửa sổ escalation và terminal state. Đây là workflow contract, chưa phải cam kết chăm sóc (Nguồn 322; 323; 327).

Phương xóa con số deadline mà Minh vừa đặt vào mock-up. “Nếu chưa thống nhất event bắt đầu và purpose của thời gian này, con số chỉ tạo cảm giác đã cam kết.” Linh nối `queued_at` với `claimed_at`, rồi đánh dấu `needs_more_evidence` là một nhánh cần điều kiện resume chứ không phải một khoảng trống để tự động trừ giờ. Lan giữ lại một câu trên card: `deadline applies to review workflow, not clinical outcome`. Chúng tôi không chọn một SLA thật; chúng tôi chỉ làm rõ điều gì phải được định nghĩa trước khi một chiếc đồng hồ có ý nghĩa.

```text
detected_at → held_at → queued_at → claimed_at → escalated_at → resolved_at
```

Bắt đầu ở `detected_at` có thể đo cả thời gian packet chưa được tạo; bắt đầu ở `queued_at` có thể làm mất permission wait. Pause vì `needs_more_evidence` phải ghi actor, reason và điều kiện resume. Clock skew và business/calendar clock phải được khóa trước synthetic check.

Alert fatigue làm bài toán khó hơn. Văn liệu EHR phân biệt số lượng alert, override và hiệu quả; override là tín hiệu cần phân tích, không tự động là lỗi người dùng (Nguồn 319; 320; 321). Nếu mọi abstention đều notification, recipient sẽ học cách bỏ qua. Monitoring tương lai phải tách queue age, acknowledgement, review time, override reason, escalation failure và reviewer disagreement. Chưa có metric nào được đo.

## Fallback không được biến thành lời khuyên

Phương viết bốn tình huống: không recipient, queue unavailable, SLA sắp hết, audit sink lỗi.

Fallback tối thiểu là status packet: case surrogate, reason, evidence gap, uncertainty, routing state, dependency failure và bước escalation được policy cho phép. Nó không chọn modality bị deny, không dùng stale evidence như hiện tại, không suy diễn từ output cũ, không tạo recommendation, MedicationRequest, order hay EHR/FHIR mutation.

“Còn audit sink lỗi?” Minh hỏi.

Tôi xóa chữ `close`. Không có dấu vết thì không thể chứng minh đã xử lý. Trạng thái phải là `escalation_required` hoặc terminal state do governance định nghĩa.

FHIR Provenance mô tả target, recorded time, agent, entity, activity và reason cho lineage (Nguồn 326). Nó giúp chúng tôi nghĩ về card, evidence bundle, reviewer action và override. Nhưng Provenance không chứng minh clinical content đúng, recipient có năng lực hay policy đã tuân thủ. Hash và locator giúp tái dựng đường đi; chúng không biến source bị từ chối thành source được phép.

Audit event đề xuất chỉ giữ surrogate case ID, correlation ID, input manifest hashes, purpose-bound locator, reason, policy/version, identity, role, queue, timestamp, transition version, override và disposition. Nội dung denied không được sao chép vào payload. Đây là workflow integrity, không phải chứng nhận clinical truth.

## Human review không phải nút approve

Lan yêu cầu card có intended use, nguồn đã dùng, nguồn không dùng và reason, evidence locator, freshness/authorization/completeness, conflict state, uncertainty và policy version.

“Tôi cần lựa chọn ngoài approve: no claim, request more evidence, reject scope, escalate conflict. Mỗi lựa chọn phải có rationale.”

Minh quay lại wireframe ban đầu và xóa nút `approve`. Cậu thay nó bằng bốn lựa chọn của Lan, đồng thời đưa `owner`, `next_action` và `deadline status` lên cùng mặt card. “Nếu em không đặt được một lựa chọn hợp lệ, card vẫn đang ép người dùng chọn.”

Lan gật đầu, nhưng chỉ vào `owner`. “Owner rỗng phải là trạng thái nhìn thấy được, không phải lỗi hiển thị.” Phương thêm `purpose` và `access decision`; Huy thêm locator và correlation ID; Linh ghi lại các trường đó như điều kiện của fixture, chưa phải output đã chạy. Nhờ vậy phần kỹ thuật quay về câu hỏi ban đầu: một hold chỉ có giá trị khi người đọc biết nó đang chờ điều gì, ai có thể tiếp tục, và vì sao hệ thống chưa được phép nói thêm.

DECIDE-AI nhấn mạnh setting, workflow, người dùng, failure modes, human factors và monitoring khi đánh giá sớm AI decision support (Nguồn 322). CONSORT-AI yêu cầu mô tả input/output, human–AI interaction và xử lý lỗi (Nguồn 323). Vì vậy reviewer phải biết mình được phép làm gì, thấy evidence nào, khi nào cần second review và khi nào phải dừng.

Tôi chia vai trò trong fixture: `reviewer` kiểm packet; `clinical_adjudicator` xử lý conflict trong scope; `governance_escalation` xử lý purpose, access hoặc policy exception. Override cần actor, role, reason có cấu trúc và timestamp. Synthetic check tương lai sẽ kiểm separation of duties, no-recipient, duplicate task, expired SLA, permission denied và audit-sink failure. Tất cả là `proposed/not-run`.

## Điều chúng tôi chưa được phép kết luận

“Vậy SUMMARY-17 được chuyển cho ai?” Minh hỏi.

“Chưa biết,” tôi nói. “Và đó là thông tin quan trọng nhất mà card đang nói thật.”

SUMMARY-17 vẫn `disputed/unresolved/hold`. I001 vẫn chưa có first divergence hay root cause. Không có clinical fact, recommendation, MedicationRequest, order, EHR/FHIR mutation, queue activation, SLA result hay deployment. E395–E396 và E408 là guidance; E397–E404 là vocabulary, method và giới hạn đánh giá; E405–E407 mô tả semantics interface/resource. Không nguồn nào là bằng chứng ASCLEPIUS đã an toàn, hiệu quả, compliant hay sẵn sàng triển khai (Nguồn 314; 315; 316; 317; 318; 319; 320; 321; 322; 323; 324; 325; 326; 327).

Quyết định duy nhất của buổi họp là policy design ở review-only boundary: ASCLEPIUS có thể tạo hold packet, reason code và route candidate trong registry đã định nghĩa; người có thẩm quyền mới adjudicate; fallback chỉ giữ status và escalation. Chưa có recipient, queue, SLA hay reviewer thật.

Ngoài cửa, Minh hỏi nếu audit sink lỗi trong lúc escalation thì ai chịu trách nhiệm. Tôi khoanh `escalation_required`.

“Câu hỏi đó chưa được đóng,” tôi nói. “Nhưng từ giờ nó cũng không được phép biến mất.”

## Ví dụ làm việc: bảng risk–coverage để thảo luận ngưỡng

Để cuộc họp không tranh luận trừu tượng về “ngưỡng bao nhiêu”, hãy đặt các con số tổng hợp cạnh nhau. Khi hệ thống chỉ nhận 9 trong 30 truy vấn chắc chắn nhất (coverage `0.3`), sai số trên phần được nhận là `0.043`; khi nhận hết 30 (coverage `1.0`), sai số là `0.197` trên cùng fixture. Phần việc bị từ chối không biến mất — nó chuyển thành hàng đợi cho người rà soát. Quyết định ngưỡng vì thế là quyết định phân bổ việc và chấp nhận rủi ro, không phải thuộc tính suy ra từ một điểm số.

| Coverage | Sai số trên phần được nhận (`RMSE`) | Việc chuyển người rà soát |
|---:|---:|---:|
| 0.3 | 0.043 | 21 |
| 0.5 | 0.077 | 15 |
| 0.8 | 0.149 | 6 |
| 1.0 | 0.197 | 0 |

Các con số trên được lấy từ fixture selective-prediction đã kiểm chứng của phần 19 (coverage và RMSE trên phần được nhận); chúng minh hoạ đánh đổi, không phải hiệu năng lâm sàng.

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