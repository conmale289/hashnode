---
title: "Chương 34. Consent đi cùng dữ liệu"
datePublished: 2026-12-15T08:41:32.949Z
cuid: cmxogcxu1000302madmecd1u6
slug: ch-ng-34-consent-i-c-ng-d-li-u
tags: artificial-intelligence, machine-learning, healthcare

---

Sáng hôm đó, Huy đặt ba thẻ lên bàn trắng. Cùng một resource, cùng một source locator, nhưng ba dòng chữ khác nhau: care review — research evaluation — audit replay.

Minh nhìn thẻ đầu tiên rồi nhìn consent reference trong packet. “Consent đã có mà. Vậy cho phép đọc chứ?”

Phương không nhìn cậu. Cô khoanh vào chữ đã có. “Đã có cho việc gì?”

Câu hỏi làm căn phòng yên đi. Sau workshop của phần trước, chúng tôi đã biết một citation có thể trỏ sai span, một policy pass không phải sự thật, và một bounded packet không phải clinical adjudication. Bây giờ cùng một vấn đề quay lại ở tầng dữ liệu: một record có thể hữu ích cho nhiều mục đích, nhưng tính hữu ích không tự biến thành quyền sử dụng.

Lan kéo ghế lại gần. “Nếu request không nói rõ ai đọc, đọc trường nào, vì mục đích gì và trong khoảng thời gian nào, thì đừng gọi đó là một access decision. Gọi đúng tên: một request chưa đủ điều kiện.”

Tôi ghi câu hỏi lên góc bảng: Consent phải đi cùng dữ liệu như thế nào để purpose, quyền truy cập, biến đổi, thời hạn và audit không bị rơi mất ở mỗi handoff?


![Bảng năm mục dữ liệu nhân ba yêu cầu. Yêu cầu của PA cho mục đích care_summary chỉ qua với ghi chú chăm sóc của PA; dữ liệu nghiên cứu của PA bị chặn vì ngoài phạm vi mục đích, ghi chú của bệnh nhân khác bị chặn vì other_patient, mục ngày tương lai bị chặn vì future. Yêu cầu research của PA bị chặn vì không có đồng ý. Mọi yêu cầu liên quan PC bị chặn vì đồng ý đã bị thu hồi.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c6c56efd-2ed0-4273-80c3-85214eab1ae1.png)

*Hình 34. Mục đích là một phần của quyết định truy cập: một mục dữ liệu chỉ được dùng khi đúng bệnh nhân, còn đồng ý cho mục đích đó, nằm trong phạm vi mục đích của mục và không ở tương lai. Mỗi ô là kết quả của hàm chính sách trong mã tham chiếu; không đại diện cho một hồ sơ đồng ý hay quy định thật.*

## Consent không phải một con dấu

FHIR Consent cung cấp vocabulary có thể biểu diễn subject, actor hoặc role, action, purpose, period, provision và security label.(Nguồn 328) Nhưng đó là mô hình trao đổi và biểu diễn; nó không tự quyết định consent có hiệu lực pháp lý trong một jurisdiction cụ thể. Các yêu cầu về purpose limitation, minimisation, storage limitation và hồ sơ xử lý cũng phụ thuộc phạm vi pháp lý và chính sách tổ chức.(Nguồn 329)

Vì vậy, trong ASCLEPIUS, consent là một điều kiện có cấu trúc, còn authorization là quyết định policy tại thời điểm request. Hai thứ liên quan nhưng không đồng nhất.

Một consent-aware data contract tối thiểu cần giữ:

| Trường | Câu hỏi |
|---|---|
| subject/resource_scope | Dữ liệu hoặc phạm vi nào đang được nói tới? |
| actor/role | Ai hoặc nhóm vai trò nào là recipient? |
| purpose/intended_use | Request phục vụ chăm sóc, evaluation, research hay audit? |
| action | Đọc, derive, export, transform hay delete? |
| tenant và field scope | Được phép trong tenant nào, trên những trường nào? |
| effective_period và revocation | Khi nào có hiệu lực, hết hạn hoặc bị thu hồi? |
| consent_reference/version | Policy choice truy về bản ghi và phiên bản nào? |
| de_identification_state | Dữ liệu đã biến đổi ra sao, còn linkage nào? |
| retention_class | Artifact được giữ theo lớp và sự kiện nào? |
| allowed/prohibited_output | Kết quả nào được tạo, kết quả nào bị cấm? |
| owner và audit_correlation_id | Ai chịu trách nhiệm và nối sự kiện thế nào? |

Một field bị bỏ trống không nên bị biến thành allow do hệ thống đoán ý. Nhưng consent_missing cũng cần được giữ khác với permission_denied, consent_expired, consent_revoked, not_found và not_comparable. Các trạng thái này dẫn đến hành động điều tra khác nhau; gộp chúng thành một kết quả rỗng sẽ làm mất nguyên nhân.(Nguồn 328; 330; 332)

Huy sửa packet. resource_id vẫn còn, nhưng cạnh nó xuất hiện purpose, field_allow_list, consent_version, revocation_state và correlation_key.

Minh chỉ vào identifier. “Nếu giữ patient identifier thì lineage dễ hơn.”

“Dễ nối hơn,” tôi nói. “Không có nghĩa là được đọc hơn. Identifier là thuộc tính được bảo vệ, không phải giấy phép.”

## Purpose đi trước truy vấn

Purpose limitation có một hệ quả kỹ thuật: quyền đọc source không tự truyền sang mọi cách tái sử dụng source.(Nguồn 328; 329; 330) Cùng một role researcher có thể được phép xem aggregate đã giảm trường cho evaluation, nhưng không được đọc raw note của tenant khác. Cùng một record có thể có clinical view, research view và audit view khác nhau.

Hãy xem một Observation hư cấu:

    source: Observation/fixture-17
    purpose: research-evaluation
    fields: code, value, effective_time, coarse_site
    prohibited: direct_identifier, free_text, export_to_clinical_write
    retention_class: derived-evaluation

View cho care review có thể cần resource và field khác. View cho audit replay có thể cần policy version, transform metadata và hash tham chiếu, nhưng không cần copy raw clinical content vào log. Ba view cùng trỏ về một nguồn mà vẫn có recipient, field allow-list, output và retention khác nhau.

Đó là privacy by design ở dạng contract: hỏi trước “ai được làm gì với trường nào trong ngữ cảnh nào?”, sau đó mới cho phép data plane di chuyển. Control plane giữ policy, consent, reason code, owner và audit context. Data plane nhận đúng phần dữ liệu policy cho phép. Đây là thiết kế được đề xuất, không phải bằng chứng ASCLEPIUS đã đạt compliance.(Nguồn 329; 332; 338)

### RBAC dựng khung, ABAC thu hẹp

RBAC bắt đầu bằng role-permission matrix. clinician-reviewer có thể đọc clinical view; researcher đọc derived view; auditor đọc audit metadata; service derive bounded artifact. Mỗi dòng đều phải bị giới hạn bởi tenant, purpose, field và action.

Matrix này chỉ là khung. ABAC thêm thuộc tính của subject, object, action và environment: tenant, resource hoặc field sensitivity, purpose, consent state, encounter relationship, thời gian, device assurance, data class và emergency status.(Nguồn 331; 333) Một role đúng nhưng tenant sai vẫn phải bị từ chối hoặc hold. Một consent đúng nhưng purpose không khớp cũng vậy.

Có thể mô hình hóa quyết định như D = P(subject, action, resource, environment, consent-policy context). D không phải confidence score. Nó là kết quả có kiểu: allow_read, allow_derived, deny, hold hoặc escalate, kèm reason_codes, obligations, next_step, policy_version và audit metadata.

Phương thêm một quy tắc: deny hoặc conflict không được âm thầm nhường chỗ cho allow. Thuộc tính bắt buộc bị thiếu phải chuyển sang hold hoặc escalate theo policy đã biết. Pre-call authorization khóa tool, tenant, purpose, resource, field và action trước khi gọi. Post-call validation kiểm tra output không vượt field allow-list, không biến derived view thành raw export và không thêm quyền write. Access decision cũng không tạo ra clinical approval.(Nguồn 332; 338)

“Vậy researcher.read không đủ,” Minh nói.

“Nó chỉ nói role đó tồn tại,” Phương đáp. “Nó chưa nói request này hợp lệ.”

Các kiểm tra C34-A đến C34-C dự kiến sẽ replay consent matrix, role matrix và từng thuộc tính ABAC trên fixture synthetic. Tất cả đều đề xuất, chưa chạy. Không có pass/fail, metric hay access decision quan sát được để kể lại.

## De-identification không phải cục tẩy

Huy hỏi liệu research evaluation có thể nhận dữ liệu đã de-identify rồi tự do xử lý không.

Tôi vẽ bốn lớp: direct identifiers; quasi-identifiers; sensitive attributes; và linkage material như bảng ánh xạ, key hoặc auxiliary data.

De-identification là một trạng thái và một quy trình có threat model, method, version, field transformation, disclosure scope, residual risk và utility loss. HHS mô tả Safe Harbor và Expert Determination trong phạm vi HIPAA; NIST nhấn mạnh rủi ro liên kết, dữ liệu phụ trợ và đánh đổi utility.(Nguồn 334; 335) Không nguồn nào ở đây cho phép tôi nói anonymous forever, và không có phép kiểm re-identification nào đã chạy cho ASCLEPIUS.

Một cách giải thích đơn giản là k-anonymity: với mỗi equivalence class E tạo bởi quasi-identifiers được chọn, điều kiện là |E| >= k. Nhưng điều kiện này không tự chống background knowledge, attribute disclosure hay linkage với bảng phụ. Generalization và suppression có thể giảm linkability nhưng làm mất utility. Tokenization hoặc pseudonymization có thể giữ khả năng nối có kiểm soát; khi đó key holder vẫn là một trust boundary.

Traceability không đòi hỏi log raw identifier. Contract có thể giữ input hash, output hash, transform version, field map, reason, owner và policy reference. Metadata ấy giúp biết output được sinh từ đâu và bằng biến đổi nào, trong khi key và raw content nằm ở boundary khác. Lineage cho thấy đường biến đổi; nó không chứng minh dữ liệu đúng, consent hợp lệ hay clinical safety.(Nguồn 335; 332; 338)

Lan đặt câu hỏi khó hơn: “Nếu consent bị thu hồi sau khi feature đã derive thì feature còn được dùng không?”

Không có câu trả lời chung được phép điền sẵn. Câu trả lời phải đến từ dependency graph và policy đã được tổ chức chọn: source, working copy, derived feature, cache, export và downstream packet nào nằm trong scope thu hồi. Nếu fan-out không chứng minh được, trạng thái an toàn của reference design là hold hoặc escalate, không phải silent allow. C34-D, C34-E và C34-G chỉ là kiểm tra đề xuất trên dữ liệu synthetic; chưa có deletion hay propagation result.

## Retention có nhiều đồng hồ

Nam vẽ một đường thời gian: collect → use → derive → share → review → expire/revoke → delete hoặc hold.

Rồi anh tách nó thành sáu dòng: raw input, derived artifact, consent record, policy decision, audit event và de-identification map. “Một TTL cho tất cả,” anh nói, “sẽ hoặc giữ raw quá lâu, hoặc xóa mất thứ cần để điều tra.”

Retention class cần có start event, expiry hoặc review criterion, owner, deletion method, downstream dependency và hold exception. Clinical/source data, derived feature, consent proof, policy version, audit record, backup và legal hold không mặc nhiên có cùng thời hạn. GDPR có các nguyên tắc storage limitation và các ngoại lệ liên quan đến erasure, nhưng tài liệu ở đây không cung cấp một thời hạn lâm sàng chung cho mọi nơi.(Nguồn 336) Các yêu cầu audit và activity review cũng không biến thành một lịch retention duy nhất cho mọi medical record.(Nguồn 337)

Audit event tối thiểu cần actor hoặc service identity, role, purpose, resource/field scope, consent và policy version, decision, reason, timestamp, correlation key và obligations. Event có thể tham chiếu bằng hash hoặc classification thay vì nhúng raw payload, nếu policy cho phép. Audit trail giúp truy nguyên hệ thống đã quyết định gì và vì sao; nó không chứng minh policy đủ về pháp lý, hệ thống an toàn lâm sàng hay đã triển khai.(Nguồn 332; 337; 338)

Phương khoanh vào khoảng trống trên bảng: governance registry.

Registry phải chỉ ra policy owner, data owner, privacy/security reviewer, clinical owner khi có liên quan, escalation recipient, exception expiry, review cadence và change control. Emergency access cũng phải là nhánh policy được đăng ký trước: actor, reason, minimum necessary fields, tenant/resource scope, expiry, owner, notification, retrospective review và stop condition. Cờ emergency=true không được thành cửa hậu bỏ qua logging, purpose, tenant boundary hay post-call validation.

Nhóm chúng tôi có thể viết C34-F, C34-H, C34-I và C34-J để kiểm retention dependency, typed-state round trip, emergency branch và conflict giữa consent, policy, purpose và human disposition. Nhưng những kiểm tra đó đề xuất, chưa chạy. Không có fixture run, deletion proof, SLA, compliance finding hay approval.

## Packet đi tiếp như thế nào

Cuối buổi, Huy thay integration packet bằng một contract purpose-bound. Mỗi handoff mang theo consent context, policy version, de-identification state, retention class và correlation key. Policy engine trả decision, reason, obligations, next step, expiry và audit metadata. not_found không bị đổi thành permission_denied; revoked không bị đổi thành expired; chưa xác định và conflict giữ nguyên để human xử lý.

Tuấn hỏi milestone integration có còn giữ được không.

“Chưa phải integration,” tôi nói. “Milestone kế tiếp là protocol review cho data contract, policy registry, field allow-list, de-identification boundary, retention dependency graph và revocation replay.”

Minh đóng laptop. Lần này cậu không hỏi có thể giữ identifier để làm cho mọi thứ dễ hơn không. Cậu hỏi: “Nếu provenance cần xem lại, owner nào được mở phần nào, cho purpose nào, trong thời hạn nào?”

Đó là tiến bộ nhỏ nhưng thật trong câu hỏi. Không phải kết quả thực nghiệm; chỉ là một boundary đã được diễn đạt rõ hơn.

Tôi ghi hai dòng cuối vào packet:

Consent không đi sau dữ liệu; nó là một phần của đường đi dữ liệu.

SUMMARY-17 vẫn disputed/unresolved/hold. Nó không được nâng thành clinical fact, recommendation, MedicationRequest, order hay write. I001 vẫn unresolved; chúng tôi chưa có first divergence và không gán root cause cho ASR, diarization, extraction, generation, verifier, policy, integration hay consent. Mọi L34/C34 check vẫn đề xuất, chưa chạy. Không có clinical result, human approval, compliance conclusion hay deployment claim.(Nguồn 328; 329; 330; 331; 332; 334; 335; 336; 337; 338)

## Ví dụ làm việc: bảng quyết định consent theo mục đích

| Mục đích của truy vấn | Consent bao phủ | Quyết định của cổng cổng dữ liệu | Lý do ghi trong nhật ký |
|---|---|---|---|
| Chăm sóc trực tiếp cho bệnh nhân đã đồng ý | Có, đúng phạm vi | Cho phép trong phạm vi tối thiểu | Mục đích khớp, trường dữ liệu khớp |
| Nghiên cứu đào tạo mô hình | Chưa có consent nghiên cứu | Chặn ngay cả khi dữ liệu nhìn thấy được | “Thấy được” khác “được phép dùng” |
| Đã rút consent | Không còn hiệu lực | Chặn và đánh dấu chờ xử lý theo chính sách lưu trữ | Rút đồng thuận phải lan đến truy vấn mới |
| Không rõ phạm vi | Chưa xác định | Giữ ở trạng thái chờ làm rõ | Không suy diễn quyền từ sự im lặng |

## Tài liệu tham khảo

- **[328]** HL7 FHIR R4.0.1, Consent, https://hl7.org/fhir/R4/consent.html; §§6.2.1, 6.2.4–6.2.7 (retrieved 2026-12-14). FHIR Consent vocabulary for permissions/prohibitions, actors, actions, purposes, periods and security labels; not legal validity or clinical safety. (nguồn).
- **[329]** Regulation (EU) 2016/679 (GDPR), EUR-Lex, https://eur-lex.europa.eu/eli/reg/2016/679/oj; Arts. 5(1)(a)–(e), 6, 9, 25, 30 (retrieved 2026-12-14). Primary EU legal text for purpose limitation, minimisation, storage limitation, lawful bases, special categories, privacy by design and processing records; applicability unresolved. (nguồn).
- **[330]** U.S. HHS HIPAA Privacy Rule, 45 CFR Part 164, eCFR, https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164; Subpart E §§164.502, 164.506, 164.508, 164.514(d) (retrieved 2026-12-14). Official U.S. rule text for permitted uses, authorization and minimum necessary; scope-limited and not universal. (nguồn).
- **[331]** NIST SP 800-162, Guide to Attribute Based Access Control, https://doi.org/10.6028/NIST.SP.800-162; §§2–4 (2014; retrieved 2026-12-14). ABAC subject/object/action/environment attribute model; guidance, not healthcare certification. (nguồn).
- **[332]** NIST SP 800-53 Rev. 5, https://doi.org/10.6028/NIST.SP.800-53r5; AC-2, AC-3, AC-6, AU-2, AU-3, AU-6, AU-12 (retrieved 2026-12-14). Security/privacy controls for access enforcement, least privilege and audit; mapping is not security or compliance evidence. (nguồn).
- **[333]** NISTIR 7316, Assessment of Access Control Systems, https://csrc.nist.gov/pubs/ir/7316/final; §§2–3 (2006; retrieved 2026-12-14). RBAC roles, permissions and assignment vocabulary; not healthcare consent or sufficient authorization alone. (nguồn).
- **[334]** HHS OCR, Guidance Regarding Methods for De-identification of PHI, https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html; de-identification, Expert Determination and Safe Harbor sections (retrieved 2026-12-14). HIPAA de-identification methods; not zero re-identification risk or universal privacy compliance. (nguồn).
- **[335]** NIST SP 800-188, De-Identifying Government Datasets, https://doi.org/10.6028/NIST.SP.800-188; §§2–4 (2023; retrieved 2026-12-14). Risk and governance guidance for de-identification and utility; not clinical release approval. (nguồn).
- **[336]** GDPR, EUR-Lex, https://eur-lex.europa.eu/eli/reg/2016/679/oj; Arts. 5(1)(e), 17, 30 (retrieved 2026-12-14). Storage limitation, erasure exceptions and processing records; not a universal clinical retention period. (nguồn).
- **[337]** HIPAA Security Rule, 45 CFR §§164.308(a)(1)(ii)(D), 164.312(b), 164.316, eCFR URL in E411 (retrieved 2026-12-14). Activity review, audit controls and documented policies; no universal medical-record retention period. (nguồn).
- **[338]** NIST AI RMF 1.0, https://doi.org/10.6028/NIST.AI.100-1; pp. 1–5, 17–21 (2023; retrieved 2026-12-14). Voluntary AI governance and lifecycle risk-management framework; not clinical validation, approval or compliance evidence. (nguồn).
