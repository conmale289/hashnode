---
title: "Chương 39. Bàn kiến trúc không có phép màu"
datePublished: 2026-12-15T08:41:58.328Z
cuid: cmxogdhe1000208l2709ihqmx
slug: ch-ng-39-b-n-ki-n-tr-c-kh-ng-c-ph-p-m-u
tags: artificial-intelligence, machine-learning, healthcare

---

Tuấn chiếu slide màu xanh ngay sau khi mọi người ngồi xuống. Ở giữa slide là một câu ngắn: **ASCLEPIUS sẵn sàng cho mọi khoa**.

Tôi không nhìn vào chữ “sẵn sàng” trước. Tôi nhìn vào các dấu kiểm phía dưới: scribe, retrieval, ảnh, tín hiệu, risk score, agent, FHIR. Mỗi dấu kiểm đến từ một packet khác nhau, một câu hỏi khác nhau, một thời điểm khác nhau. (Nguồn 379; 380; 386)

“Validated cho ai?” Lan hỏi.

Tuấn quay lại. “Cho hệ thống.”

“Hệ thống không có quyền quyết định,” cô nói. “Người nào dùng? Để quyết định việc gì? Nếu output sai, ai có quyền dừng?”

Linh mở cửa sổ terminal. “Benchmark ở phần 38 chỉ trả lời một phần câu hỏi về dữ liệu hồi cứu. Nó chưa trả lời workflow, clinical endpoint hay readiness.” (Nguồn 386; 387)

Tôi xóa chữ màu xanh trên bảng. Cuộc họp bắt đầu từ một khoảng trắng.



![Claim gốc: hệ thống đủ an toàn trong phạm vi pilot chỉ để bác sĩ xem lại. Ba lập luận: mô hình làm đúng trong phạm vi khai báo, lỗi được phát hiện và giới hạn khi vận hành, con người giữ quyền dừng. Mỗi lập luận có một bằng chứng và một ô trạng thái nêu rõ bằng chứng nào đã có trong sandbox tổng hợp và bằng chứng nào chưa có.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c530a6f2-e863-463c-8385-ab400db1a96a.png)

*Hình 39. Safety case tách claim, lập luận và bằng chứng, và ghi rõ trạng thái từng bằng chứng. Mọi trạng thái trong hình là sandbox tổng hợp hoặc chưa có: hình chỉ ra cần thêm gì, không khẳng định an toàn. Sơ đồ cấu trúc.*

## 1. Một claim phải có biên giới

Architecture review thường bị hiểu nhầm là cuộc thi chọn sơ đồ đẹp nhất. Với một hệ thống y tế, nó phải làm một việc khó hơn: buộc câu tuyên bố nhỏ lại cho tới khi bằng chứng có thể kiểm tra được.

Một safety case có thể ghi theo chuỗi:

$$
\text{claim}\rightarrow\text{argument}\rightarrow\text{evidence}\rightarrow\text{assumption}\rightarrow\text{control}\rightarrow\text{owner}\rightarrow\text{stop condition}.
$$

“Pilot review-only có thể được chuẩn bị” là một claim khác hoàn toàn với “an toàn cho mọi khoa”. GMLP nhấn mạnh intended use, dữ liệu đại diện, kiểm tra độc lập, human-AI performance và monitoring trong vòng đời phát triển; những nguyên tắc ấy không phải giấy phép hay bằng chứng rằng ASCLEPIUS đã an toàn. (Nguồn 379) NIST AI RMF cung cấp các nhóm GOVERN, MAP, MEASURE và MANAGE để tổ chức trách nhiệm, bối cảnh, phép đo và quản trị liên tục; nó cũng không thay thế đánh giá lâm sàng. (Nguồn 380)

Tôi vẽ một bảng năm cột:

| Claim | Evidence | Assumption | Owner | Điều kiện dừng |
|---|---|---|---|---|
| Hỗ trợ một tác vụ review hẹp | protocol và artifact đúng phạm vi | user, population, decision đã khóa | Lan và Sơn | thiếu nguồn, uncertainty hoặc reviewer |
| Output có thể truy nguyên | provenance, source span, release identity | nguồn được phép dùng | Huy | mất lineage hoặc schema mismatch |
| Có thể vận hành có giám sát | runbook, alert, audit, fallback | đủ reviewer và escalation | Nam | queue, latency hoặc alert không kiểm soát |
| Dữ liệu được dùng đúng mục đích | purpose, authorization, retention | access policy có hiệu lực | Phương | deny, consent hoặc purpose mismatch |

“Bảng này chưa làm hệ thống an toàn,” Lan nói. “Nó chỉ làm cho ta biết mình đang tuyên bố điều gì.”

Đó chính là giá trị của nó. Model card có thể mô tả intended use, out-of-scope use, hiệu năng theo nhóm và caveat; nó là tài liệu minh bạch về model, không phải safety case hay clinical validation. (Nguồn 384) Data card có thể ghi nguồn, thành phần, quy trình thu thập, preprocessing, mục đích, bảo trì và bias; tài liệu đầy đủ không tự chứng minh dữ liệu đại diện hay phù hợp lâm sàng. (Nguồn 385)

## 2. Tháo sơ đồ thành các đường biên

Huy đứng dậy, lấy bút xanh. Anh vẽ lại kiến trúc thành các vùng rời nhau: data plane, control plane, safety gateway, observability và human handoff. Giữa mỗi vùng là một đường biên tin cậy.

Data plane nhận nguồn và context. Control plane giữ policy, identity, version và quyền. Safety gateway kiểm tra những gì được đi tiếp, những gì phải abstain hoặc hold. UI trình bày output cùng source và uncertainty. EHR consumer chỉ nhận những gì contract cho phép; pilot đầu tiên không tự ghi EHR và không tạo order. Đây là thiết kế đề xuất, chưa phải authorization. (Nguồn 379; 386; 387)

“Retry ở đâu?” Nam hỏi.

Huy thêm mũi tên vòng về queue. “Nếu timeout rồi retry, consumer có thể nhận hai message. Nếu cache giữ context cũ, output vẫn có vẻ hợp lệ nhưng không còn đúng cutoff.”

Threat model vì vậy phải bao gồm lỗi không độc hại: stale data, late data, schema mismatch, timeout, retry, queue overload và drift. Nó cũng phải xét misuse như prompt hoặc context injection, permission leakage và telemetry chứa dữ liệu nhạy cảm. NIST SP 800-154 khuyến nghị bắt đầu từ dữ liệu, tác động, attack surface và threat scenario; cách làm đó giúp nhóm hỏi asset nào bị ảnh hưởng và barrier nào cần có. (Nguồn 381; 388) MITRE ATLAS cung cấp từ vựng về các kỹ thuật adversarial machine learning để tạo giả thuyết; việc mapping không chứng minh hệ thống đã bị tấn công. (Nguồn 382)

Huy ghi mỗi threat theo sáu câu hỏi: asset là gì, entry point ở đâu, harm có thể xảy ra thế nào, signal nào phát hiện được, ai containment, và khi nào phải hold. “Có log” chưa đủ. Một record điều tra cần correlation, release, source hoặc context hash, policy version, actor, thời điểm và access purpose trong phạm vi được phép.

Tôi thêm một cột thứ bảy: **còn biết gì chưa?**

Một architecture review tốt không che phần chưa biết bằng màu xanh. Nó đặt phần chưa biết vào backlog, gán owner và quyết định điều kiện nào phải hoàn tất trước khi mở rộng.

## 3. Safety case không thay người chịu trách nhiệm

Lan chọn một use case hẹp: output chỉ hỗ trợ một reviewer đã được đào tạo trong một workflow đã định nghĩa. Output phải có nguồn để xác minh, có uncertainty, có nút abstain, và có fallback thủ công. Nó không thay clinician, không tự ghi EHR và không tạo hành động lâm sàng.

“Bây giờ viết hazard,” cô nói.

Lan phân biệt ba loại barrier. Preventive control ngăn dữ liệu hoặc action không hợp lệ đi vào. Detective control phát hiện output thiếu nguồn, release không khớp hoặc queue bất thường. Recovery control đưa workflow về trạng thái an toàn: hold, fallback, quarantine release và escalation. (Nguồn 386; 388)

Incident response phải có chuẩn bị, detection và analysis, containment, recovery rồi post-incident activity; đó là cấu trúc của NIST SP 800-61, nhưng khi áp dụng cho y tế cần thêm patient safety, clinical escalation, privacy và bảo toàn evidence. (Nguồn 383) Một runbook chưa diễn tập chỉ là kế hoạch. Một rollback target chưa được chứng minh chỉ là tên của một artifact.

Phương hỏi: “Ai được đọc raw payload khi điều tra?”

“Người cần biết để xử lý,” Huy nói.

“Cần biết phải ghi trong policy,” Phương đáp. “Provenance không cho phép ta thu gom mọi thứ.”

Sự căng thẳng đó không phải lỗi của bảng. Một hệ thống cần đủ trace để điều tra, đồng thời giới hạn dữ liệu theo purpose, authorization, retention và minimum necessary. Người sở hữu từng barrier phải được ghi rõ: Lan giữ clinical hold; Phương giữ purpose, access và retention; Huy giữ integration và lineage; Nam giữ serving, telemetry và rollback; Sơn tổng hợp architecture nhưng không thay quyền chuyên môn của họ.

## 4. Thử mô hình bằng một packet tổng hợp

Minh mở lab cục bộ. Fixture chỉ dùng standard library và các trường được phát minh: claim scope, hazard control, release identity, stop owner và hold state. Nó không truy cập patient data, EHR, model endpoint, production traffic hay mạng.

Lần chạy quan sát được tạo ra các findings: thiếu owner, scope mismatch, control trace chưa đầy đủ, release identity mismatch, thiếu stop owner và unresolved hold. Fixture có một case toy hoàn chỉnh được đánh dấu `eligible_for_further_review`, còn case thiếu trường bị đánh dấu `hold`. (Nguồn 389)

Minh nhìn tôi. “Vậy packet production của mình có các gap đó à?”

“Không,” tôi nói. “E472 chỉ chứng minh checker phản ứng thế nào với input tổng hợp mà nó được đưa vào. Nó không chứng minh ASCLEPIUS production có gap, không chứng minh threat, không chứng minh readiness và không phải incident finding.” (Nguồn 389)

Tôi viết lên bảng:

**E472 = observed synthetic fixture behavior. Không phải production evidence.**

Đây là phân biệt nhỏ nhưng quyết định. Một phép chạy thật trên dữ liệu giả vẫn là quan sát thật về chương trình và input giả. Nó không biến input giả thành hệ thống thật. Case toy “đủ trường” cũng chỉ là điều kiện để checker đi qua; nó không phải permission để pilot hay deploy.

Minh sửa nhãn trong packet từ “pass” thành “eligible for further review”. Lan gật đầu. Từ ngữ không thay thế control, nhưng từ ngữ sai có thể làm người đọc tưởng control đã được chứng minh.

## 5. Model card, data card và checklist đứng ở đâu?

Linh mở model card. Cô thêm intended use, out-of-scope use, release identity, denominator, split, uncertainty, subgroup support và failure modes. Vào data card, cô thêm availability cutoff, provenance, consent và purpose, label maturity, reference standard, missingness, site/time support, retention và access restriction.

“Điền đủ rồi có approval chưa?” Tuấn hỏi.

“Chưa,” tôi nói. “Ta có evidence rằng hồ sơ được mô tả đầy đủ hơn. Ta chưa có evidence rằng output đúng, workflow an toàn hay patient outcome tốt.”

Checklist và reporting framework làm thiếu sót dễ nhìn thấy. Chúng không tạo ra clinical endpoint, không sửa reference standard, không chứng minh utility. Claim, population, decision, horizon và action threshold vẫn phải được khóa trước. (Nguồn 379; 380; 384; 385)

Release identity cũng phải rộng hơn model digest. Nó gồm model, code/runtime, preprocessing, feature schema và availability cutoff, prompt hoặc context contract, terminology, threshold hoặc calibration, policy gateway, UI, cache, consumer contract và artifact hashes. Khi một thành phần đổi, nhóm phải biết có cần impact assessment, test mới, re-review và rollback hay không. (Nguồn 386; 387)

Nam hỏi: “Nếu gateway fail-open thì sao?”

“Đó là hazard,” Lan nói. “Không phải một cảnh báo trang trí.”

## 6. Incident tabletop và quyền giữ hold

Phương phát cho mỗi người một thẻ synthetic: source bị thiếu, feature stale, permission bị deny, retry tạo duplicate, queue quá tải và output không được hỗ trợ bởi context. Đây là tabletop đề xuất, không phải incident đã xảy ra.

Nam phải chỉ ra alert và runbook. Huy chỉ ra contract và lineage. Lan nói khi nào reviewer dừng. Phương nói artifact nào được giữ và ai được truy cập. Tôi ghi residual risk, không sửa câu chữ để biến nó thành zero.

Một tabletop chỉ cho thấy nhóm có thể diễn tập một kịch bản được viết ra; nó không đo response time, không chứng minh safety và không chứng minh rollback. (Nguồn 383; 388) Nếu không có owner hoặc signal, barrier đó đi vào blocked backlog. Nếu chỉ có người nói “sẽ kiểm tra sau”, nó chưa phải control.

SUMMARY-17 vẫn giữ nguyên: **disputed / unresolved / hold**. I001 vẫn **unresolved**. Không ai dùng architecture diagram, fixture hay incident tabletop để suy ra first divergence, root cause, order hoặc recommendation. (Nguồn 386; 389)

Lan nhìn hai dòng ấy một lúc lâu. “Giữ hold cũng là một quyết định,” cô nói. “Nhưng nó phải là quyết định có quyền hạn và điều kiện xem xét, không phải một cách né câu hỏi.”

## 7. Từ lời hứa rộng đến pilot hẹp

Tuấn mở lại slide. “Tôi cần một câu có thể gửi đi.”

Chúng tôi thay câu màu xanh bằng:

**ASCLEPIUS chưa có cơ sở cho claim sẵn sàng mọi khoa. Nhóm đang chuẩn bị một pilot review-only hẹp, có giám sát, với safety case và điều kiện dừng cần khóa trước.**

Pilot đó chỉ có thể tiếp tục chuẩn bị khi intended use, user, population, decision boundary, source verification, abstention, reviewer capacity, authorization, audit, escalation, stop authority, compatible release identity và rollback target được xác định. Đây là candidate thiết kế có điều kiện, chưa phải approval. (Nguồn 379; 380; 386; 387)

Các capability ngoài phạm vi giữ ở research, prototype hoặc blocked. Không có launch, shadow success, recalibration, clinical approval, deployment hay rollback trong quyết định này.

Linh thêm vào packet một ma trận claim-to-evidence. Nam thêm alert routing và queue budget. Huy thêm availability cutoff và consumer contract. Phương thêm purpose, retention và access. Lan thêm reviewer capacity, clinical hold và fallback. Mỗi dòng có owner và câu hỏi mở.

Tôi nhìn slide cuối cùng. Nó ít dấu kiểm hơn, nhưng mỗi dấu kiểm có địa chỉ để kiểm tra. Kiến trúc không tạo ra phép màu; nó tạo ra những nơi mà một người có thể nói “dừng” trước khi lỗi đi xa hơn.

Trước khi đóng máy, tôi giữ nguyên hai dòng trong biên bản:

`SUMMARY-17: disputed / unresolved / hold`  
`I001: unresolved`

Sự trưởng thành của ASCLEPIUS hôm đó không nằm ở việc nhóm tuyên bố đã sẵn sàng. Nó nằm ở việc nhóm biết claim nào chưa được phép nói, barrier nào chưa có owner, và pilot nào chỉ đáng chuẩn bị khi quyền dừng được viết rõ. (Nguồn 379; 380; 386; 388)

## Ví dụ làm việc: tách safety case thành claim, lập luận và bằng chứng

| Tầng | Nội dung phải ghi | Bằng chứng còn thiếu thì sao |
|---|---|---|
| Top-level claim | “An toàn trong phạm vi pilot đã định nghĩa” | Chưa đủ phạm vi thì thu hẹp claim |
| Lập luận mô hình | Hiệu năng trên dân số và protocol đã chốt | Thiếu external validation thì giữ ở mức thử nghiệm |
| Lập luận vận hành | Giám sát, rollback, incident response | Chưa có người trực thì không mở phạm vi |
| Con người giữ quyền dừng | Ai được giữ hold và bằng chứng nào | Không có người nhận thì hệ thống dừng |

## Tài liệu tham khảo

- **[379]** https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles Regulator-authored lifecycle principles for intended use, representative data, independent testing, human-AI performance and monitoring; not ASCLEPIUS clearance or authorization. (nguồn).
- **[380]** https://doi.org/10.6028/NIST.AI.100-1 NIST AI RMF 1.0 governance, mapping, measurement and management framework; not clinical evaluation or legal determination. (nguồn).
- **[381]** https://csrc.nist.gov/pubs/sp/800/154/ipd (bản dự thảo công khai ban đầu; không có bản "final") NIST data-centric threat-modeling guidance; does not establish ASCLEPIUS threat likelihood or residual risk. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Liên kết cũ trả về 404; đã thay bằng trang SP 800-154 hiện có.*
- **[382]** https://atlas.mitre.org/ MITRE ATLAS adversarial machine-learning tactics and techniques knowledge base; threat vocabulary is not evidence an attack occurred. (nguồn).
- **[383]** https://csrc.nist.gov/pubs/sp/800/61/r2/final NIST incident-handling lifecycle guidance; requires adaptation for clinical safety, privacy and escalation. (nguồn).
- **[384]** https://doi.org/10.1145/3287560.3287596 Model Cards for Model Reporting proposal covering intended use, out-of-scope use, subgroup performance and caveats; not safety case or clinical validation. (nguồn).
- **[385]** https://doi.org/10.1145/3458723 Datasheets for Datasets proposal covering dataset motivation, composition, collection, preprocessing, uses and bias; documentation does not prove suitability. (nguồn).
- **[386]** Proposed safety-case structure of claim, argument, evidence, assumption, control, owner and stop condition; not certification or approval. (suy luận).
- **[387]** Proposed narrow review-only pilot and release-identity/change-control contract; no live deployment, rollback drill or human-factors result. (suy luận).
- **[388]** Proposed threat register covering data, model, context, interface, identity, integration, monitoring and human factors; not an observed threat assessment. (suy luận).
- **[389]** Observed local standard-library checker on invented synthetic review packets; exit 0, findings include missing owner, scope mismatch, incomplete control trace, release identity mismatch, missing stop owner and unresolved hold. Supports fixture behavior only, not production gaps or readiness. (quan sát cục bộ từ thí nghiệm).
