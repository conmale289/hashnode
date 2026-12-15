---
title: "Chương 35. Cầu nối vào hồ sơ bệnh án"
datePublished: 2026-12-15T08:41:37.866Z
cuid: cmxogd1lw000102pjgqz76pu5
slug: ch-ng-35-c-u-n-i-v-o-h-s-b-nh-n
tags: artificial-intelligence, machine-learning, healthcare

---

Sáng đó, Huy đặt bốn thẻ lên bàn trắng: `outbox committed`, `gateway timeout`, `retry delivered`, `DICOM reference missing`.

“Một lỗi mạng,” Minh nói.

Nam xoay thẻ thứ hai lại. “Nếu response mất sau khi phía bên kia đã nhận write thì sao?”

Lan cầm bút đỏ, gạch chữ **updated** trên slide demo. “Chúng ta chưa biết hồ sơ đã cập nhật. Đừng để giao diện biết nhiều hơn bằng chứng.”

Tôi viết lên bảng: **chưa xác định ≠ failure**.

Đó là rehearsal cục bộ cho incident hư cấu INT-035. Một packet synthetic đã qua ranh giới review, nhưng quyền ghi vẫn chưa được cấp. Huy mô tả chuỗi dự kiến: service tạo `Observation` và `DiagnosticReport` candidate, lưu intent cục bộ, ghi event `clinical.write.requested`, rồi timeout tại gateway. Worker retry. Trong câu chuyện, gateway đã nhận request đầu nhưng response biến mất; request thứ hai gặp version conflict. Cùng lúc, thumbnail radiology có object candidate nhưng reference metadata không tới worker sau.

Trên màn hình có ba sự thật khác nhau: `accepted locally`, `unknown at EHR`, `held by policy`. Chúng là trạng thái của ba boundary, không phải ba cách nói về cùng một kết quả. (Nguồn 328; 347)

Phương hỏi: “Retry này còn thuộc purpose `care review` chứ? Hay một worker vô tình đẩy nó sang `research evaluation`?”

Không ai trả lời ngay. Câu hỏi đó nối phần trước với tầng mới: consent, purpose, tenant, field scope, transformation, retention và revocation phải đi cùng request qua cầu nối. Cầu nối có thể đưa một gói tin đến nơi khác; nó không được tự tạo quyền mới.


![Ba làn: ứng dụng cùng cơ sở dữ liệu, relay và hệ thống nhận. Ứng dụng ghi trạng thái và dòng outbox trong một giao dịch. Relay đọc dòng pending và gửi kèm khoá k1; hệ thống nhận xử lý nhưng ack bị hết giờ nên kết quả chưa biết. Relay gửi lại với cùng khoá k1, hệ thống nhận nhận ra k1 đã xử lý và trả kết quả cũ, relay nhận ack và đánh dấu đã gửi.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/48790fa2-99a6-4251-9978-e9578824414a.png)

*Hình 35. Transactional outbox: trạng thái và sự kiện được ghi nguyên tử; khi ack hết giờ, relay gửi lại với cùng khoá idempotency nên hệ thống nhận không xử lý hai lần. Sơ đồ trình tự minh hoạ, không phải log của hệ thống thật.*

## Một resource không phải một lời hứa

Huy mở bản vẽ FHIR. “FHIR cho ta resource, reference, bundle, interaction và version. Nhưng resource hợp lệ chỉ nói representation đáp ứng contract của FHIR. Nó không nói nội dung đó đúng về lâm sàng, consent còn hiệu lực hay hệ thống này có quyền ghi.” (Nguồn 339; 340; 345)

Trong FHIR R4, một transaction có thể gửi một `Bundle` kiểu transaction để server xử lý các entry theo semantics của transaction; batch có failure semantics khác. Bundle thường không mặc nhiên là transaction. (Nguồn 339) Đó là một phân biệt nhỏ trên giấy nhưng lớn trong incident: nếu client gọi một nhóm entry là “đã ghi” chỉ vì nó đã đóng gói chúng, client đã biến request representation thành kết quả.

Một entry có thể mang request method, URL, conditional interaction và resource. Resource có `id`, version và references; `DiagnosticReport` có thể liên quan đến `Observation`, còn `ImagingStudy` có thể trỏ đến study hình ảnh. `Provenance` có thể mô tả agent, activity, entity và thời điểm recorded của một target. (Nguồn 345; 346) Những trường này làm đường đi của dữ liệu dễ truy lại hơn. Chúng không phải giấy chứng nhận rằng agent đã được cấp quyền, assertion là đúng, hay clinical reviewer đã phê duyệt.

Tôi sửa packet của Huy thành một command rõ ràng hơn:

```text
command_id: logical-care-review-17
idempotency_key: scoped-key-17
tenant: synthetic-tenant
purpose: care-review
consent_version: consent-v3
field_scope: candidate-only
write_eligibility: false
correlation_id: int-035
```

`resource_id` chỉ định đối tượng. `command_id` định danh việc muốn làm. `event_id` sẽ định danh một lần phát event. `correlation_id` nối các trace. `idempotency_key` giúp server ứng dụng nhận ra những lần gửi lại cùng một logical command trong một scope. Chúng không nên bị dùng lẫn như một cái tên chung cho mọi thứ. (Nguồn 340; 341; 347)

Huy thêm `If-Match: W/"7"` vào bản cập nhật minh họa. ETag và version-aware interaction có thể giúp phát hiện client đang cập nhật trên phiên bản khác; chúng không khóa cả hệ thống phân tán, không hoàn tác side effect bên ngoài và không chứng minh clinical correctness. (Nguồn 340)

Lan chỉ vào `write_eligibility: false`. “Đây là dòng quan trọng nhất. FHIR success response, nếu có, vẫn không tự cấp clinical authority. Ở rehearsal này còn chưa có response thật.”

### FHIR integration nhìn từ một packet

Khi một hệ thống nối vào hồ sơ bệnh án, cần tách ít nhất bốn thời gian: thời điểm sự kiện lâm sàng được cho là xảy ra, thời điểm nội dung được authored hoặc issued, thời điểm hệ thống nhận được nó, và thời điểm integration phát event. Một timestamp duy nhất làm các câu hỏi khác nhau trông như một câu hỏi.

Một `Observation` candidate có thể chứa code, value và effective time. `DiagnosticReport` có thể tham chiếu các kết quả. `ImagingStudy` có thể mang định danh study và các series. Những reference ấy là quan hệ dữ liệu; chúng chưa trả lời liệu dữ liệu có thuộc đúng encounter, có bị de-identify, có được phép dùng cho purpose hiện tại, hay có đủ provenance để một người lâm sàng dựa vào hay không. (Nguồn 339; 345)

Bundle transaction có thể giúp server xử lý một tập interaction theo contract của server, nhưng không biến database cục bộ, FHIR server, broker và DICOM store thành một transaction phân tán duy nhất. Nếu FHIR commit rồi publisher chết, FHIR state và event state có thể khác nhau. Nếu gateway timeout, client không được suy ra remote failure chỉ từ việc thiếu response.

Tôi vẽ hai cột:

| Cục bộ biết | Chưa biết ở xa |
|---|---|
| command đã qua policy gate | remote request đã nhận chưa |
| domain intent đã commit | resource đã tạo hay update chưa |
| outbox row tồn tại | response có bị mất sau commit không |
| event có correlation id | downstream đã đọc hay chưa |

Minh nhìn bảng. “Vậy `accepted locally` chỉ là local fact.”

“Đúng,” tôi nói. “Và `unknown at EHR` là một evidence state riêng. Không được đổi nó thành failure để retry vô hạn, cũng không được đổi thành success để demo đẹp hơn.” (Nguồn 340; 341; 347)

## Khi một lần gửi có thể thành hai lần

Nam kéo ghế tới bảng và vẽ một đường:

```text
producer
   │
   ▼
local transaction ── domain row + outbox row
   │
   ▼
outbox publisher ── gateway ── remote system
   │                         │
   └──── reconciliation ◄────┘
```

Sự kiện trong thiết kế event-driven là thông báo rằng một điều đã xảy ra hoặc một command cần xử lý. Message delivery có thể được mô tả là at-most-once, at-least-once hoặc exactly-once trong phạm vi cơ chế cụ thể; side effect bên ngoài vẫn cần thiết kế riêng. (Nguồn 342; 343) Vì vậy cụm “exactly once” thường phải được thay bằng câu hỏi cụ thể: exactly once ở transport, ở handler, ở unique constraint, hay ở logical effect?

### Transactional outbox giải quyết một khoảng trống

Giả sử service cập nhật domain row rồi mới publish event. Nếu process chết giữa hai thao tác, database nói đã commit còn broker không biết event. Nếu publish trước rồi database rollback, consumer lại nhận tin về một state không tồn tại.

Transactional outbox đặt domain row và event intent trong cùng local transaction. Publisher sau đó đọc outbox và phát message. (Nguồn 342; 343) Nó làm nhỏ khoảng trống giữa commit cục bộ và việc ghi nhận rằng cần phát event. Nhưng outbox không làm remote FHIR write trở thành cùng transaction; không loại bỏ duplicate publish; không tự giữ ordering toàn hệ thống; không xử lý consent bị thu hồi sau khi row đã commit; và không tự tạo reconciliation.

Một envelope có thể cần `event_id`, `aggregate_id`, `aggregate_version`, `occurred_at`, `available_at`, producer version, schema version, tenant, purpose, consent version, correlation id, causation id và provenance pointer. Đó là đề xuất contract của nhóm, chưa phải artifact của một hệ thống đã chạy. Event có thể đến consumer hai lần, sai thứ tự, hoặc có sequence gap. Consumer cần dedupe theo event id, kiểm version theo aggregate, xử lý gap và có đường replay an toàn.

Nam ghi các trạng thái:

```text
prepared → authorized → outbox_committed → delivery_unknown
                                      ├── acknowledged
                                      ├── retryable
                                      ├── held
                                      └── permanent_failure
```

“Không phải mọi nhánh đều được retry,” anh nói. “`held`, `revoked`, `conflict` và `unknown` cần reason, owner, expiry và reconciliation. Retry chỉ hợp lý khi classification và purpose vẫn cho phép.”

Phương bổ sung một nhánh `policy_changed`. “Outbox commit hôm qua không giữ consent sống mãi. Retry hôm nay phải re-evaluate purpose, field allow-list, retention và revocation.” (Nguồn 328; 329; 330; 342)

Trong INT-035, Huy muốn retry ngay. Lan chặn lại: “Nếu response mất sau remote acceptance, retry mù có thể tạo resource thứ hai. Nếu version conflict là thay đổi của người dùng, blind overwrite có thể xóa ý nghĩa của thay đổi đó.”

HTTP method semantics giúp đặt câu hỏi đúng, nhưng một API healthcare vẫn cần application idempotency. RFC 9110 gọi một method idempotent khi nhiều request giống nhau có intended effect như một request; property đó không cấm log hoặc side effect phụ. POST và PUT có semantics khác nhau, nhưng RFC không tự định nghĩa generic `Idempotency-Key` hay business deduplication cho ta. (Nguồn 341)

Một idempotency store thực dụng cần scope của key, thời gian lưu, fingerprint payload và kết quả đã biết. Cùng key với payload khác phải thành mismatch và đi vào hold; nếu không, một key bị tái sử dụng có thể che một command khác. Event id không thay thế idempotency key: event id định danh message; key định danh logical operation. Resource id định danh representation ở đích; aggregate version giúp phát hiện thứ tự và xung đột.

Nam viết “chưa xác định” lên giữa hai mũi tên. “Khi timeout xảy ra, ta không biết request chưa tới, đã tới nhưng chưa commit, đã commit mà response mất, hay gateway đã nhận rồi nhưng downstream event mất. Chúng ta cần reconciliation query hoặc human review trong đúng purpose. Kết quả reconciliation cũng là một state transition có audit, không phải phép đoán.”

## DICOMweb không phải chiếc cầu tự động

Huy chuyển sang sơ đồ hình ảnh. FHIR `ImagingStudy` hoặc `DiagnosticReport` có thể tham chiếu một study hoặc kết quả, trong khi DICOM giữ Study, Series và Instance cùng metadata và object bytes. DICOMweb cung cấp các nhóm capability qua HTTP: QIDO-RS cho query, WADO-RS cho retrieve và STOW-RS cho store. (Nguồn 344)

“QIDO tìm cái gì,” Huy nói, “WADO lấy cái gì, STOW nhận cái gì. Nhưng các endpoint đó không tự cấp authorization, không tự chứng minh de-identification, không biến pixel thành `Observation`, và không làm FHIR reference trở thành provenance đầy đủ.”

Trong fixture minh họa, `ImagingStudy` trỏ tới Study UID. Một worker giữ Series UID nhưng mất Instance locator. Thumbnail candidate vẫn tồn tại trong local store, song downstream không thể biết nó thuộc object nào với đủ metadata. Lan yêu cầu hold.

“Không gọi retrieve để xem có đúng không?” Minh hỏi.

“Không có endpoint được cấp quyền,” Phương đáp. “Và ngay cả khi có, purpose của request phải bao phủ hành động đó. Reference thiếu không phải invitation để mở rộng quyền.”

C35-H được viết vào sổ: dựng fixture DICOMweb-like gồm Study/Series/Instance locator, metadata, pixel/object reference và FHIR reference; kiểm tra provenance, patient/encounter link và purpose tại từng hop. Đây là đề xuất, chưa chạy, không phải DICOM conformance test, PACS result hay safety finding.

## Version bảo vệ điều gì?

Tôi chia một bảng thành năm dòng:

| Thứ cần định danh | Nó bảo vệ câu hỏi nào? |
|---|---|
| logical command idempotency key | Đây có phải cùng một việc cần thực hiện lại? |
| event id | Đây có phải cùng một message đã phát? |
| resource id | Đối tượng ở đích là đối tượng nào? |
| aggregate/resource version | Tôi đang đọc và sửa trên phiên bản nào? |
| API/schema/model version | Contract và biến đổi nào tạo ra payload? |

ETag/`If-Match` giúp từ chối cập nhật nếu phiên bản hiện tại không còn là phiên bản mà client đã đọc. Nó bảo vệ optimistic concurrency, không bảo vệ semantic truth. Một version conflict phải chuyển tới reconciliation: đọc permitted state, xác định thay đổi cạnh tranh, rồi để rule hoặc người có thẩm quyền quyết định. Không được coi HTTP conflict là lỗi tạm thời để retry vô hạn.

Audit và provenance cũng có version riêng. Một audit event có thể ghi actor hoặc service, purpose, consent version, operation id, event id, resource và version, decision, reason, timestamp, correlation và hash/reference. FHIR AuditEvent và Provenance cung cấp mô hình để biểu diễn event và lineage; W3C PROV-DM cũng dùng entity, activity, agent và derivation cho provenance reasoning. (Nguồn 345; 346)

Nhưng audit trả lời “ai đã làm gì, trên phiên bản nào, trong context nào”. Nó không tự trả lời “payload có đúng”, “authorization có hợp pháp”, “resource có ý nghĩa lâm sàng”, hay “hệ thống đã an toàn”. Log đầy đủ cũng không biến một assertion thiếu nguồn thành fact.

Sơn nhìn tôi. “Vậy một provenance pointer không cứu được SUMMARY-17.”

“Không. Nó chỉ giúp ta biết cần tìm artifact nào, nếu artifact đó tồn tại và được phép truy cập.”

SUMMARY-17 vẫn disputed/unresolved/hold. I001 vẫn unresolved; integration incident này không chỉ ra first divergence của AI Scribe, càng không cho phép gán nguyên nhân cho ASR, diarization, extraction, generation, verifier, policy hay consent.

## Các kiểm tra chưa chạy

Linh đọc danh sách C35-A đến C35-J, rồi thêm chữ đỏ `proposed/not-run` ở đầu trang:

- C35-A dựng state machine synthetic, kiểm tra transition có reason, owner, expiry và correlation.
- C35-B replay cùng payload và cùng key qua timeout, duplicate và reordered response; kỳ vọng thiết kế là một logical write hoặc trạng thái cần reconciliation, chưa có quan sát.
- C35-C đổi key, business key, reference và payload fingerprint để phân biệt logical idempotency với transport identity.
- C35-D mô phỏng ETag/`If-Match` conflict và kiểm tra không overwrite hoặc blind retry.
- C35-E mô phỏng crash trước và sau publisher quanh local transaction/outbox.
- C35-F gửi duplicate, out-of-order và missing sequence tới consumer.
- C35-G thay consent version, purpose, allow-list, revocation và retention để kiểm retry không mở rộng scope.
- C35-H kiểm reference DICOMweb-like và FHIR imaging reference trên fixture synthetic.
- C35-I làm mất từng artifact trace AI Scribe để giữ I001 ở `unresolved/unlocalizable/hold`.
- C35-J kiểm audit linkage và missing-field handling; không gọi đó là proof của truth, authorization hay tamper resistance.

Không có command, output, metric, pass/fail, server response, duplicate rate, latency, safety result, compliance result hay approval nào được kể lại. (Nguồn 348)

## Một milestone nhỏ hơn nhưng thật hơn

Tuấn đứng ở cửa, hỏi slide “FHIR connected” có còn dùng được không.

Huy nhìn Lan. Lan nhìn packet.

“Đổi thành ‘candidate packet held hoặc awaiting reconciliation’,” tôi nói. “FHIR contract review chưa phải integration. DICOM reference map chưa phải PACS capability. Outbox row chưa phải remote write. Audit event chưa phải clinical truth.”

Nam chốt boundary tạm thời: policy/consent gate, command API, local transaction và outbox, remote adapter, reconciliation worker, read-only audit projection và clinical review queue. Trước load test hay live call, nhóm phải chốt idempotency scope, version conflict, replay, retention, owner của `delivery_unknown`, SLA reconciliation và cách revocation lan qua outbox đã commit.

Phương giữ câu hỏi về purpose: nếu retry xảy ra sau khi consent bị thu hồi, event còn được phát không; nếu đã phát, consumer nào phải hold; nếu cache còn bản sao, policy nào điều chỉnh việc đọc lại? Chúng tôi chưa có câu trả lời được phê duyệt.

Tôi xóa chữ **updated** khỏi slide. Còn lại một dòng đơn giản hơn:

> Cầu nối tốt phải chịu được việc không biết.

Nó phải lưu điều đã biết ở local boundary, điều chưa biết ở remote boundary, điều policy đã giữ lại, điều version đang xung đột, và artifact nào có thể giúp người có thẩm quyền quyết định bước tiếp. Nó phải đưa consent và purpose theo cùng command, event, retry, reconciliation và audit projection. (Nguồn 347; 348)

INT-035 kết thúc ở đó, trong một rehearsal không gọi hệ thống ngoài. SUMMARY-17 vẫn disputed/unresolved/hold. I001 vẫn unresolved. Không có hồ sơ nào được cập nhật, không có DICOM object nào được retrieve hoặc store, không có patient data, safety claim, compliance claim, human approval hay deployment. Chúng tôi chỉ thay một milestone quá lớn bằng một boundary có thể kiểm tra sau này.

## Ví dụ làm việc: thứ tự các bước khi một lần gửi có thể thành hai lần

| Bước | Hệ thống ghi nhận điều gì | Nếu bước này lỗi/timeout |
|---|---|---|
| 1. Local transaction | Trạng thái nghiệp vụ và sự kiện định gửi cùng nhau | Chưa gửi gì ra ngoài |
| 2. Relay với khoá idempotency | Một định danh gửi duy nhất cho mỗi ý định | Gửi lại dùng cùng khoá, phía nhận khử trùng |
| 3. Phía nhận xác nhận | Ack gắn với cùng khoá | Timeout ⇒ trạng thái vẫn `chưa rõ` |
| 4. Đối soát (reconciliation) | Tra cứu theo khoá trước khi quyết định gửi lại | Không tạo bản sao thứ hai |

## Tài liệu tham khảo

- **[328]** HL7 FHIR R4.0.1, Consent, https://hl7.org/fhir/R4/consent.html; §§6.2.1, 6.2.4–6.2.7 (retrieved 2026-12-14). FHIR Consent vocabulary for permissions/prohibitions, actors, actions, purposes, periods and security labels; not legal validity or clinical safety. (nguồn).
- **[329]** Regulation (EU) 2016/679 (GDPR), EUR-Lex, https://eur-lex.europa.eu/eli/reg/2016/679/oj; Arts. 5(1)(a)–(e), 6, 9, 25, 30 (retrieved 2026-12-14). Primary EU legal text for purpose limitation, minimisation, storage limitation, lawful bases, special categories, privacy by design and processing records; applicability unresolved. (nguồn).
- **[330]** U.S. HHS HIPAA Privacy Rule, 45 CFR Part 164, eCFR, https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164; Subpart E §§164.502, 164.506, 164.508, 164.514(d) (retrieved 2026-12-14). Official U.S. rule text for permitted uses, authorization and minimum necessary; scope-limited and not universal. (nguồn).
- **[339]** https://hl7.org/fhir/R4/http.html#transaction; https://hl7.org/fhir/R4/http.html#batch; https://hl7.org/fhir/R4/bundle.html#transaction FHIR R4 transaction, batch and transaction Bundle semantics; protocol contract only. (nguồn).
- **[340]** https://hl7.org/fhir/R4/http.html#versioning FHIR R4 concurrency management, ETag and version-aware interaction; not exactly-once or clinical correctness. (nguồn).
- **[341]** https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods; https://www.rfc-editor.org/rfc/rfc9110.html#POST; https://www.rfc-editor.org/rfc/rfc9110.html#PUT RFC 9110 HTTP idempotent methods and POST/PUT semantics; no generic business deduplication claim. (nguồn).
- **[342]** https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html Transactional outbox design guidance; not proof of end-to-end exactly-once. (nguồn).
- **[343]** https://kafka.apache.org/documentation/#semantics Kafka delivery semantics terminology; ASCLEPIUS does not select Kafka. (nguồn).
- **[344]** https://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.4.html; https://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.5.html; https://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.6.html DICOMweb WADO-RS, STOW-RS and QIDO-RS service concepts; no PACS or safety claim. (nguồn).
- **[345]** https://hl7.org/fhir/R4/auditevent.html; https://hl7.org/fhir/R4/provenance.html FHIR R4 AuditEvent and Provenance representation; not log integrity or authorization proof. (nguồn).
- **[346]** https://www.w3.org/TR/prov-dm/ W3C PROV-DM provenance vocabulary; conceptual model only. (nguồn).
- **[347]** Design inference separating HTTP idempotency, application deduplication, correlation and reconciliation; ASCLEPIUS behavior untested. (suy luận).
- **[348]** C35-A through C35-E proposed synthetic checks only; not run. (mô phỏng).
