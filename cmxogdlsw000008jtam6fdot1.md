---
title: "Chương 40. Một hệ thống biết dừng"
datePublished: 2026-12-15T08:42:03.990Z
cuid: cmxogdlsw000008jtam6fdot1
slug: ch-ng-40-m-t-h-th-ng-bi-t-d-ng
tags: artificial-intelligence, machine-learning, healthcare

---

Sáng hôm sau architecture review, Tuấn đặt một tập tài liệu lên bàn cạnh bảng trắng. Trang đầu có dòng chữ lớn: **ASCLEPIUS pilot**.

Minh nhìn tiêu đề rồi nhìn tôi.

“Nếu gọi là pilot,” cậu nói, “mọi người sẽ đọc phần còn lại như thể đã có quyền chạy.”

Tuấn thở dài. “Tôi chỉ cần một milestone để báo cáo. Chúng ta đã có model card, data card, threat register và safety case.”

“Có tài liệu không đồng nghĩa có quyền hành động,” Lan nói. “Ai sẽ nhận output? Quyết định lâm sàng nào được phép dựa vào nó? Khi không có source span, ai giữ lại? Nếu người review đang quá tải thì hệ thống chuyển cho ai?”

Khoảng trống nằm ngay trên sơ đồ mà Minh mang tới. Có một mũi tên từ `abstain` sang hàng đợi review, rồi từ hàng đợi sang clinical action. Không có actor, không có release identity, không có điều kiện xác nhận và cũng không có đường quay lại khi release lệch với bản đã xem xét. Tôi khoanh mũi tên ấy.

“Câu hỏi của hôm nay,” tôi nói, “không phải ASCLEPIUS thông minh đến đâu. Là khi nó không được phép tự quyết định, nó bàn giao sự không chắc chắn cho đúng người như thế nào.”


![Các trạng thái INTAKE, ASR, NORMALIZE, EXTRACT, CONTEXT, GENERATE, VALIDATE nối tiếp nhau. Nhánh rẽ: thiếu đồng ý dẫn tới ABSTAINED; hết thời gian công cụ dẫn tới CONTEXT_RETRY rồi HELD nếu lặp lại; cố ghi hồ sơ dẫn tới HELD; VALIDATE chọn READY_FOR_CLINICIAN_REVIEW, REVIEW_REQUIRED, HELD hoặc ABSTAINED; REVIEW_REQUIRED kết thúc ở REVIEWED_DRAFT hoặc REJECTED_BY_REVIEWER. Quá ngân sách 12 bước từ một trong sáu giai đoạn ASR đến VALIDATE dẫn tới HELD. Không có công cụ ghi.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/05d93f5e-072a-4b42-ab21-08ac1e2a408c.png)

*Hình 40. Máy trạng thái của tác tử tóm tắt trong cài đặt tham chiếu: các trạng thái kết thúc, nhánh thử lại, điều kiện dừng khi hết ngân sách hoặc cố ghi hồ sơ, và đường đến người xem lại. Chỉ là nguyên mẫu trên dữ liệu tổng hợp.*

## Từ một output đến một trạng thái có trách nhiệm

Một output lâm sàng không nên được xem như một câu trả lời đơn lẻ. Gói tối thiểu phải giữ được candidate, evidence, uncertainty, intended-use scope, release identity, policy state và review state. (Nguồn 397) Một câu như “có nguy cơ” chỉ có nghĩa trong một population, tại một thời điểm, với dữ liệu đầu vào cụ thể và một hành động đã định nghĩa. Nếu thiếu các trường đó, câu trả lời có thể đúng về cú pháp nhưng không thể truy nguyên về trách nhiệm.

Sơn trên bảng trắng—tức là tôi, với vai trò người thiết kế chứ không phải người phê duyệt—vẽ các trạng thái:

```text
candidate
   │  preconditions: intended use, input contract, release identity
   ▼
verified_for_review ── mismatch ──► held ──► re-review
   │                                  │
   ├─ evidence insufficient ─► abstain ├─ owner unavailable ─► escalate
   ├─ reviewer decision ─────► human_dispositioned
   ├─ policy violation ──────► rejected
   ├─ stale context ──────────► expired
   └─ incident signal ────────► incident ──► contain / preserve / recover
```

Mỗi mũi tên cần precondition, actor, timestamp, policy version, reason code và audit artifact. (Nguồn 397; 394) `verified_for_review` chỉ nói rằng gói đủ điều kiện để một người có thẩm quyền xem xét trong phạm vi đã nêu. Nó không nói nội dung đúng, không nói người review phải chấp nhận, và càng không biến output thành lệnh lâm sàng.

Phương thêm một dòng dưới sơ đồ: **quyền truy cập không tự tạo quyền sử dụng**. Purpose, consent, access, retention và authorization phải được kiểm tra theo intended use. (Nguồn 392; 397) Một người có thể đọc được dữ liệu mà vẫn không được dùng dữ liệu ấy cho mục đích mới. Một hệ thống có thể gọi được API mà vẫn phải dừng vì consumer contract hoặc clinical authority chưa tồn tại.

Huy biến ý đó thành contract bàn giao: input schema, provenance, availability cutoff, terminology release, consumer, source location và trạng thái khi timeout. Nam thêm telemetry, queue age, policy deny, cache age, incident signal và fallback. Lan yêu cầu UI phải cho thấy source, uncertainty, missing context và out-of-scope use trước khi reviewer có thể chọn hold, reject hay accept for review.

## Ba lớp kiểm soát

Tôi chia lifecycle thành ba lớp để không nhầm một checklist với một hệ thống an toàn.

**Preventive controls** chặn đầu vào hoặc chuyển trạng thái sai: purpose/access gate, schema validation, feature availability cutoff, release compatibility và intended-use boundary. (Nguồn 390; 397) Chúng làm giảm khả năng đường đi sai được mở ra, nhưng không chứng minh rằng mọi đầu vào hợp lệ đều có ý nghĩa lâm sàng.

**Detective controls** tìm dấu hiệu bất thường: thiếu provenance, xung đột assertion, uncertainty không diễn giải được, drift, queue quá hạn, timeout, policy conflict và incident signal. (Nguồn 391; 394; 397) Phát hiện được vấn đề vẫn chưa phải xử lý được vấn đề; mỗi tín hiệu cần recipient, severity, escalation và bằng chứng được giữ lại.

**Recovery controls** làm hệ thống quay về trạng thái kiểm soát: hold, abstain, fallback, quarantine, escalation, preservation, compatible rollback prerequisite và re-review. (Nguồn 394; 397) Rollback kỹ thuật chỉ trả artifact về phiên bản trước; nó không tự khôi phục quyết định đã bị ảnh hưởng, năng lực review, consent hay niềm tin của workflow.

Nam hỏi: “Vậy nếu queue đầy thì retry bao nhiêu lần?”

“Không có con số chung,” tôi đáp. “Retry không được biến thiếu reviewer thành thành công giả. Khi queue vượt điều kiện đã định, trạng thái phải là hold hoặc escalate, có owner và lý do.”

Lan gật đầu. “Và không ai được gọi hold là lỗi của bác sĩ. Đó là một trạng thái có chủ ý khi hệ thống không thể cung cấp điều kiện để quyết định an toàn.”

## Bài kiểm tra bàn giao

Chúng tôi đọc từng claim qua sáu câu hỏi: dùng cho ai, hỗ trợ quyết định gì, bằng chứng có phạm vi nào, ai sở hữu, điều kiện nào phải đúng, và khi nào phải dừng. Lifecycle governance cần giữ intended use, dữ liệu đại diện, kiểm thử độc lập, hiệu năng người–AI và monitoring qua các giai đoạn; đây là nguyên tắc phát triển, không phải bằng chứng ASCLEPIUS đã được cấp phép. (Nguồn 390) NIST AI RMF giúp tổ chức GOVERN, MAP, MEASURE và MANAGE rủi ro; nó không thay thế đánh giá lâm sàng. (Nguồn 391) Hướng dẫn WHO nhấn mạnh trách nhiệm con người, an toàn, minh bạch và công bằng; nó cũng không phải validation hay approval. (Nguồn 392)

Từ đó, packet bàn giao phải có:

- intended use và out-of-scope use;
- claim/evidence/owner matrix;
- model card, data card, known failure modes và uncertainty reasons;
- release manifest gồm model, code/runtime, preprocessing, schema, prompt/template, terminology, threshold, policy, UI, cache và hashes;
- access, purpose, consent, retention, provenance và audit trail;
- human review protocol, source verification, queue, SLA, escalation và stop authority;
- telemetry, incident runbook, evidence preservation, fallback và rollback prerequisite;
- open questions, assumptions và điều kiện re-review.

Model card mô tả intended use, giới hạn và subgroup caveat; data card mô tả motivation, composition, collection, preprocessing và maintenance. (Nguồn 395; 396) Cả hai làm packet dễ kiểm tra hơn, nhưng không tự tạo ra reference standard, clinical utility hay bằng chứng workflow. Linh gạch dưới câu cuối cùng.

“Benchmark retrospective không thể tự trở thành prospective outcome,” cô nói. “Checker chạy được cũng không chứng minh người thật nhận output đúng lúc và đủ ngữ cảnh.”

Minh mở fixture cục bộ. Nó có hai record được bịa cho bài kiểm tra: một record hẹp, review-only, và một record rộng tự gọi là ready. Checker phân loại record hẹp là đủ điều kiện để xem xét thêm; record rộng bị nêu các thiếu sót về owner, scope và control trace, đồng thời phát ra `NO_APPROVAL_OR_DEPLOYMENT`. (Nguồn 400) Đây là observed behavior của synthetic fixture: hành vi của checker trên hai input tổng hợp, không phải production evidence, clinical evidence, safety result, readiness result, approval hay deployment.

“Vậy fixture chứng minh được gì?” Tuấn hỏi.

“Nó chứng minh đúng điều nó được viết để kiểm tra,” tôi nói. “Ranh giới của fixture. Không chứng minh ASCLEPIUS có các control ấy trong production, không đo latency, reliability, human factors, calibration, clinical utility, privacy, security, incident response hay rollback.”

Tuấn sửa tiêu đề trên bản báo cáo: **conditional design candidate for authorization review**.

## Con người trong vòng lặp phải có quyền thật

“Human-in-the-loop là đủ rồi,” một dòng cũ trong deck nói.

Lan xóa nó.

Con người chỉ là một control khi người đó có đủ context, thời gian, quyền truy cập nguồn, khả năng phản biện, reason code cho override hoặc hold và đường escalation. (Nguồn 390; 392; 399) Một giao diện chỉ đưa score hoặc recommendation mà che source, uncertainty, missing data và intended use có thể biến người review thành người hợp thức hóa output. Automation bias, alert fatigue, workload và trách nhiệm mơ hồ phải được đánh giá như rủi ro workflow riêng.

Lan viết một handoff tối thiểu:

```text
output → source/context → uncertainty → reviewer
       → accept / correct / hold / reject
       → acknowledgement → escalation
       → evidence preservation → stop authority
```

Nếu không có reviewer capacity, output không tự tìm ra người chịu trách nhiệm. Nếu source span thiếu, candidate không được nâng thành recommendation. Nếu release hash lệch packet đã review, state là `held`, reason là `identity_mismatch`, owner nhận escalation và artifact được bảo toàn để re-review. Nếu policy conflict hoặc incident signal xuất hiện, state đi vào `incident`, không đi thẳng tới fallback như thể chưa có sự kiện.

Tôi cố ý đặt hai mục quen thuộc ở góc bảng: `SUMMARY-17 — disputed / unresolved / hold` và `I001 — unresolved`. Không có packet lifecycle nào được phép dùng để suy ra nguyên nhân, thứ tự, recommendation, clinical fact hay release decision cho chúng. (Nguồn 397) Giữ một mục chưa biết ở trạng thái chưa biết là một hành động quản trị bằng chứng, không phải thất bại kể chuyện.

## Roadmap học tiếp

Linh đề xuất chia learning roadmap thành năm tầng.

**Tầng 0, preflight**, kiểm release identity, input contract, access, cutoff, provenance, source rendering, abstention, fallback và stop path. Đây là điều kiện trước khi xem xét một workflow; nó không phải kết quả triển khai.

**Tầng 1, rehearsal hoặc shadow**, chỉ đo trên dữ liệu được phép và không tạo clinical action: availability, latency, review burden, disagreement, queue behavior, false-alarm workload và trace completeness. (Nguồn 398) Những phép đo này cho biết hệ thống có thể quan sát được và người dùng có bị quá tải hay không; chúng chưa chứng minh utility hay patient benefit.

**Tầng 2, prospective evaluation**, phải khóa estimand, reference standard, comparator, subgroup, temporal/site split, human–AI interaction, endpoint, harm và analysis plan trước khi chạy; cần authorization riêng. (Nguồn 390; 398)

**Tầng 3, controlled change**, yêu cầu impact assessment cho thay đổi model, data, policy, UI hoặc integration; cần regression/equivalence check, trigger re-review và rollback target. (Nguồn 393; 398)

**Tầng 4, post-change learning**, đưa incident, near miss, override, abstention, equity signal và feedback vào backlog có owner. Dashboard không tự tạo causal evidence; drift cũng có thể xuất hiện trước khi nhãn outcome về đủ.

Nam hỏi liệu có thể gọi mọi tín hiệu là monitoring.

“Tách system signal khỏi clinical signal,” tôi nói. “Schema violation, timeout, queue age và provenance completeness thường đến sớm. Calibration drift, subgroup support, concept drift và outcome utility cần reference window, label delay, denominator, horizon, censoring và protocol định trước. Không có những thứ đó, một biểu đồ đẹp vẫn chỉ là biểu đồ.”

## Bàn giao, không phải khởi động

Cuối buổi, chúng tôi chia mọi năng lực thành ba bucket. Bucket thứ nhất là **supervised pilot candidate**: use case hẹp, review-only, read-only, source-linked, uncertainty-aware, có hold, fallback, stop owner và release identity; vẫn chờ authorization review. Bucket thứ hai là **handover contract**: trách nhiệm của clinical, governance, integration và operations, cùng tín hiệu và đường escalation tương ứng. Bucket thứ ba là **open backlog**: mọi câu hỏi chưa có bằng chứng hoặc chưa có owner, không được che bằng cụm “future work”.

Phương giữ governance hold. Lan giữ clinical hold. Huy giữ consumer contract và provenance. Nam giữ telemetry, incident và rollback prerequisites. Linh giữ evaluation gaps. Minh ghi lại mọi transition chưa được chứng minh. Tuấn báo milestone mới là “candidate for authorization review”.

Không ai ký launch. Không có downstream write, clinical action, prospective run, rollout, deployment, approval hay rollback được thực hiện hoặc tuyên bố. (Nguồn 397; 398; 400) Handover chỉ chuyển một gói điều kiện, bằng chứng và trách nhiệm sang vòng xem xét tiếp theo.

Khi mọi người rời phòng, tôi vẫn đứng trước bảng trắng. Hai mục `SUMMARY-17` và `I001` còn nguyên. Mũi tên từ `abstain` giờ có người nhận, lý do, đường escalation và nơi giữ artifact, nhưng nó chưa phải con đường tới một quyết định tự động.

Minh hỏi: “Thế khi nào mình xong?”

Tôi đóng laptop.

“Khi bằng chứng đủ cho đúng câu hỏi, người đúng có quyền quyết định, và hệ thống biết dừng trước khi nó vượt quá điều mình biết. Hôm nay chúng ta mới bàn giao được điều kiện để học tiếp.”

Đó là một kết thúc của investigation arc. Nó không phải kết thúc của các câu hỏi mở, và cũng không phải lời tuyên bố rằng ASCLEPIUS đã hoàn tất.

## Ví dụ bàn giao: checklist đóng gói một hệ thống biết dừng

| Hạng mục bàn giao | Trạng thái tối thiểu trước khi chuyển giao | Nếu thiếu |
|---|---|---|
| Phạm vi dùng và điều kiện dừng | Văn bản ngắn, có chủ sở hữu | Thu hẹp phạm vi hoặc giữ hold |
| Danh sách bằng chứng theo claim | Mỗi claim truy được về nguồn/artifact | Đánh dấu chưa xác định, không suy diễn |
| Quy trình sự cố và rollback | Bước kích hoạt, người trực, bản tương thích đã biết | Không coi là sẵn sàng vận hành |
| Câu hỏi mở và giới hạn | Liệt kê rõ điều chưa chứng minh | Chuyển thành backlog có chủ sở hữu |

## Phòng thí nghiệm nhỏ: máy trạng thái có điều kiện dừng

Bảng chuyển trạng thái của cài đặt tham chiếu có 23 cạnh và được kiểm tra bằng chính mã chạy chứ không vẽ tay. Sáu giai đoạn chính (từ ASR đến VALIDATE) đều có một cạnh đi ra HELD khi hết ngân sách (trạng thái thử lại CONTEXT_RETRY không có cạnh ngân sách riêng, nó bị giới hạn bởi đúng một lần thử lại); thiếu đồng ý dẫn tới ABSTAINED; hết giờ công cụ đi qua một lần thử lại rồi dừng ở HELD nếu còn lặp lại; kết quả của bước kiểm chứng là sẵn sàng cho bác sĩ xem lại, cần xem lại, giữ lại hoặc bỏ cuộc. Người xem lại (mô phỏng) chấp nhận hoặc từ chối bản nháp, và không có cạnh nào dẫn tới việc ghi vào hồ sơ. Điều này cho một hệ thống “biết dừng” một nghĩa cụ thể: mọi đường đi đều kết thúc ở một trạng thái được đặt tên, và không có đường nào vòng qua người xem lại. Nó không chứng minh hệ thống an toàn trong bệnh viện.

## Ký hiệu và thuật ngữ

| Thuật ngữ/ký hiệu | Ý nghĩa dùng trong sách |
|---|---|
| EHR / EMR | Hồ sơ sức khoẻ điện tử trong bệnh viện; EMR thiên về hồ sơ nội bộ, EHR nhấn mạnh chia sẻ liên thông |
| FHIR R4 | Chuẩn HL7 về tài nguyên và trao đổi dữ liệu y tế (Patient, Encounter, Observation, ...) |
| Index time (`t0`) | Mốc thời gian dự báo; chỉ thông tin đã có tại mốc này mới được dùng làm feature |
| Horizon (`H`) | Khoảng từ index time đến thời điểm outcome được xác định |
| Prevalence | Tỉ lệ outcome dương trong dân số đánh giá |
| Sensitivity / recall | Khả năng phát hiện ca dương thật |
| Specificity | Khả năng loại đúng ca âm thật |
| Precision | Trong các ca được đánh dấu dương, bao nhiêu là đúng |
| ROC-AUC / PR-AUC | Diện tích dưới đường cong ROC / Precision–Recall; PR nhạy hơn khi lớp dương hiếm |
| Calibration | Mức khớp giữa xác suất dự báo và tần suất quan sát |
| Brier score | Sai số bình phương trung bình giữa xác suất và outcome |
| Dice / IoU | Độ chồng lấp giữa mask dự đoán và mask tham chiếu |
| BM25 | Hàm xếp hạng truy hồi dựa trên tần suất từ và độ dài tài liệu |
| RAG | Sinh câu trả lời có truy hồi tài liệu liên quan trước khi sinh |
| Abstention | Từ chối dự báo/trả lời và chuyển phần việc cho người rà soát |
| Selective risk | Sai số chỉ tính trên phần được hệ thống nhận xử lý |
| CDSS | Hệ thống hỗ trợ quyết định lâm sàng |
| Provenance | Dấu vết nguồn gốc, phiên bản và chuỗi biến đổi của dữ liệu/kết quả |

## Hướng dẫn chạy lab cục bộ

Phần lớn thí nghiệm trong sách là script Python chỉ dùng thư viện chuẩn, chạy trên dữ liệu tổng hợp tự đặt trong script; chúng không đọc dữ liệu bệnh nhân và không gọi dịch vụ bên ngoài. Để tự chạy lại một lab, mở thư mục gốc của kho và chạy script tương ứng trong thư mục `experiments/` của chương đó, ví dụ chương về hiệu chỉnh xác suất dùng script trong thư mục thí nghiệm của phần 9. Đầu ra chuẩn (stdout) của script phải khớp (cùng SHA-256) với artifact đã lưu cạnh script khi dùng đúng phiên bản Python ghi trong mô tả thí nghiệm; một số artifact ghi rõ phiên bản Python 3.11, nên hãy dùng đúng phiên bản đó khi đối chiếu byte-for-byte, nếu không chỉ kỳ vọng sai khác ở metadata như số phiên bản runtime hoặc cách in số thập phân.

Việc chạy lại một fixture chỉ chứng minh hành vi của code trên dữ liệu tổng hợp đó. Nó không phải hiệu năng mô hình, không phải đánh giá lâm sàng và không mở bất kỳ quyền ghi hồ sơ hay triển khai nào. Các phép kiểm được ghi là “đề xuất, chưa chạy” trong chương là thiết kế để thảo luận và kiểm chứng sau này, không có đầu ra để đối chiếu.

## Tài liệu tham khảo

- **[390]** https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles Lifecycle principles for intended use, representative data, independent testing, human-AI performance and monitoring; not ASCLEPIUS clearance or evidence. (nguồn).
- **[391]** https://doi.org/10.6028/NIST.AI.100-1 NIST AI RMF 1.0 GOVERN/MAP/MEASURE/MANAGE framework; not clinical evaluation or legal determination. (nguồn).
- **[392]** https://www.who.int/publications/i/item/9789240029200 WHO AI-in-health ethics and governance guidance; not validation or approval evidence. (nguồn).
- **[393]** https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial FDA planned AI software change and impact-assessment guidance; does not imply ASCLEPIUS authorization. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Liên kết cũ trả về 404; trang hướng dẫn hiện ghi bản cuối tháng 8/2025.*
- **[394]** https://csrc.nist.gov/pubs/sp/800/61/r2/final NIST incident lifecycle guidance; clinical escalation, privacy and evidence-preservation adaptation remains necessary. (nguồn).
- **[395]** https://doi.org/10.1145/3287560.3287596 Model Cards proposal for intended use, out-of-scope use, subgroup performance and caveats; not clinical validation. (nguồn).
- **[396]** https://doi.org/10.1145/3458723 Datasheets for Datasets proposal for dataset motivation, composition, collection, preprocessing and maintenance; not proof of representativeness. (nguồn).
- **[397]** Proposed lifecycle and handover design inferred from E473-E479 and prior constraints; no live deployment or clinical authorization result. (suy luận).
- **[398]** Proposed staged roadmap from preflight through controlled change and post-change learning; no executed study is reported. (suy luận).
- **[399]** Proposed human-oversight contract with context, source verification, uncertainty, hold, escalation and authority; not observed human-factors evidence. (suy luận).
- **[400]** Observed local standard-library handover checker on two invented records; narrow record eligible for further review and broad record rejected with missing owners/scope/control findings. Gate explicitly emitted NO_APPROVAL_OR_DEPLOYMENT; supports fixture behavior only. (quan sát cục bộ từ thí nghiệm).
