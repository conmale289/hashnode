---
title: "Chương 36. Kiến trúc sau buổi demo"
datePublished: 2026-12-15T08:41:42.693Z
cuid: cmxogd5bm000108idbt6bh8eh
slug: ch-ng-36-ki-n-tr-c-sau-bu-i-demo
tags: artificial-intelligence, machine-learning, healthcare

---

Tuấn gửi ảnh chụp màn hình vào nhóm lúc 8 giờ 17 phút. Trên ảnh, một ô màu xanh mang tên `Model Service` nằm giữa hai mũi tên. Bên dưới là ba chữ: `healthy`, `fast`, `available`.

“Có thể trình bày milestone này không?” cậu hỏi khi mọi người vừa ngồi xuống phòng review.

Nam không nhìn vào ô màu xanh. Anh hỏi: “Digest nào đang chạy?”

Tuấn phóng to màn hình. “Model version hiện ở góc phải.”

“Tôi hỏi container digest.”

Huy lật trang ghi chú của buổi demo. “Feature được đọc lúc nào? Từ online path hay bản materialized? Availability cutoff ở đâu?”

Phương hỏi tiếp: “Purpose của request là gì? Consent version nào? Khi feature thiếu thì gateway giữ lại hay service tự điền default?”

Lan khoanh ba chữ xanh bằng bút đỏ. “`Healthy` của pod không nói output phù hợp intended use. `Fast` không nói review queue có kịp xử lý. `Available` càng không phải clinical availability.”

Tôi mở lại tấm bảng của phần trước. Ở cuối bảng vẫn còn chuỗi `policy/consent gate → command API → transaction/outbox → remote adapter → reconciliation → audit projection → clinical review queue`. “Sau buổi demo,” tôi nói, “chúng ta phải trả lời service này là gì, ai sở hữu nó, và lúc nào nó phải dừng.”

Không ai gọi đó là incident thật. Đây là rehearsal hư cấu với các clue synthetic. Không có endpoint ASCLEPIUS nào được gọi. Nhưng câu hỏi đủ thật để buộc chúng tôi bỏ một hộp lớn trên slide và thay nó bằng các boundary có thể chịu trách nhiệm.


![Sơ đồ sáu giai đoạn ASR, chuẩn hoá, trích xuất, dựng ngữ cảnh, sinh tóm tắt, kiểm chứng, dẫn tới hai kết cục READY cho bác sĩ xem lại hoặc HOLD/ABSTAIN, cùng lớp nhật ký băm và ngân sách. Biểu đồ b: khi đủ lớp bảo vệ 0 ca lỗi đến READY; bỏ attestation 10, bỏ kiểm lại đồng ý 10, bỏ grounding 5, bỏ corroboration 50 trên 150 lần chạy có lỗi. Biểu đồ c: oracle định vị đúng 150/150, bất biến 120/150 và 30 ca không xác định.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/75d5be4c-5e75-4e5b-8407-01245d7a656e.png)

*Hình 36. Kiến trúc tham chiếu ASCLEPIUS đã chạy trong sandbox, kèm kết quả bỏ từng lớp bảo vệ và định vị giai đoạn lỗi đầu tiên trên 150 lần chạy có lỗi chèn có chủ đích. Mã dựa trên luật, dữ liệu tổng hợp; không phải triển khai sản xuất hay bằng chứng an toàn lâm sàng. Tách biệt với điều tra SUMMARY-17/I001 chưa giải quyết.*

## Một hộp không phải là một kiến trúc

Tôi chia bảng thành ba mức zoom của C4. C4 là cách mô tả kiến trúc từ context đến container rồi component; nó giúp nhóm cùng nhìn vào hệ thống ở các mức chi tiết khác nhau. Nó là notation để nói rõ quan hệ, trust boundary, ownership và failure state. Nó không phải bằng chứng rằng hệ thống đã deploy hay an toàn. (Nguồn 349; 351; 359)

Ở mức **system context**, ASCLEPIUS đứng giữa người dùng được ủy quyền, workflow review, hệ thống dữ liệu được phép truy cập và các dịch vụ quản trị. Mũi tên vào không chỉ mang payload. Nó mang actor, tenant, resource, field scope, purpose, consent version, thời gian hiệu lực và correlation id. Mũi tên ra không phải “clinical answer”; nó là candidate, abstention, hold hoặc một gói để người có thẩm quyền xem xét.

Ở mức **container**, tôi tách các trách nhiệm:

```text
user/workflow
      │
      ▼
purpose + consent + policy gateway ───────┐
      │                                   │
      ▼                                   ▼
versioned feature contract          review/write boundary
      │                                   ▲
      ▼                                   │
data plane: feature service → model serving → output validation
      │                    │               │
      └───────────────► observability ◄────┘

control plane: registry, promotion, config, rollout, rollback
```

Data plane phục vụ request. Control plane quản lý artifact, cấu hình, promotion và rollout. Safety gateway giữ purpose, consent, scope, provenance, readiness, uncertainty và quyền chuyển candidate sang review. Observability plane thu trace, metric, log và audit event trong payload được phép. Registry giữ identity và metadata của release. Review/write boundary quyết định candidate có được chuyển thành hành động hay vẫn giữ hold.

Ở mức **component**, request validator kiểm schema và availability cutoff; feature retriever lấy đúng view; model adapter nạp đúng artifact; output validator kiểm kiểu, missingness và điều kiện abstain; policy check quyết định trạng thái; response writer tạo audit-safe response; rollback controller chọn một bundle đã biết. Mỗi component cần owner, contract và failure state. “Service healthy” không được trở thành câu trả lời thay cho tất cả các câu hỏi đó.

Huy chỉ vào một mũi tên trong sơ đồ. “Feature service có quyền quyết định consent không?”

“Không,” Phương đáp. “Nó có thể thi hành contract được gateway truyền vào. Nó không được tự phát minh purpose mới.”

Đó là ranh giới kế thừa từ integration review. Feature store, registry hay model server không được cấp thêm quyền chỉ vì chúng nằm ở giữa đường đi. Một response hợp lệ về schema cũng không nâng SUMMARY-17 ra khỏi `disputed/unresolved/hold`; một trace nhiều span cũng không tìm ra first divergence của I001.

## Đường đi của một request

Nam viết chuỗi lên bảng:

```text
authenticate/authorize theo purpose
  → validate schema và availability cutoff
  → retrieve feature có freshness/lineage
  → nạp immutable release bundle
  → infer
  → validate output, uncertainty, abstention
  → safety/policy boundary
  → reviewable response và audit-safe trace
```

Một model artifact chỉ là phần trọng số hoặc gói thực thi của model. Nó chưa bao gồm preprocessing, feature definition, tokenizer, threshold, runtime hay policy. Vì thế một request trace phải nối được model digest, image digest, source commit, preprocessing version, feature view/schema, threshold và policy version. Đây là proposed release identity, chưa phải identity của một deployment đang chạy. (Nguồn 350; 352; 353; 356; 360)

“Health check đặt ở đâu?” Tuấn hỏi.

Nam trả lời bằng ba dòng. Liveness trả lời process còn đáp ứng hay không. Readiness trả lời instance có thể nhận traffic theo điều kiện được định nghĩa hay không. Semantic check, nếu có, cần kiểm một đường đi tối thiểu qua bundle, schema và policy. Readiness hoặc liveness của workload không tự chứng minh model output đúng, feature còn tươi hay safety gateway đã cho phép hành động. (Nguồn 350; 351; 356)

Cũng vậy với HTTP 200. Nó có thể nói request đã nhận được response ở tầng transport. Nó không nói inference dùng đúng feature snapshot, output không stale, uncertainty đủ thấp, hay candidate đã được clinician phê duyệt.

Nam vẽ một queue trước model adapter. Với concurrency hữu hạn, request có thể chờ trong queue; service time của model chỉ là một phần của thời gian người dùng thấy. Feature fan-out, connection pool, cache miss, replica startup, downstream timeout và policy check đều có thể chiếm timeout budget. Batching đôi khi cải thiện hiệu quả phần cứng nhưng có thể tăng waiting time hoặc làm phức tạp deadline. Không có benchmark ASCLEPIUS nào ở đây để chọn CPU, GPU, batch size, replica count hay threshold latency.

“Autoscaling theo request count thì sao?” Tuấn hỏi.

“Nó chỉ nhìn thấy một tín hiệu,” Nam nói. “Nếu feature store đã bão hòa, thêm replica model chỉ làm nhiều request cùng chờ. Nếu registry pull chậm trong cold start, số replica mong muốn không biến thành capacity ngay.”

Đây là lý do data plane và control plane cần tách nhau. Control plane có thể nói desired state là ba replica; nó không biến dependency bên ngoài thành ba dependency khỏe mạnh.

## Feature store không phải nguồn sự thật

Huy đưa ra hai dòng có cùng tên feature `recent_measurement`.

```text
online:  value=7.2, event_time=10:03, available_time=10:04
offline: value=7.2, event_time=10:03, available_time=10:11
cutoff: 10:05
```

“Nếu huấn luyện hoặc đánh giá dùng availability cutoff,” anh nói, “dòng offline lúc 10:05 chưa được phép nhìn thấy bản ghi chỉ available lúc 10:11. Event đã xảy ra trước cutoff không có nghĩa feature đã available trước cutoff.”

Với mỗi feature $x_i$, contract nên giữ source, event time, availability time, cutoff $t$, transform version, freshness và policy decision. Điều kiện thời gian quan trọng là `available_time ≤ t`; chỉ có `event_time ≤ t` là chưa đủ. Một giá trị đến muộn nhưng được backfill về quá khứ có thể tạo lookahead nếu historical retrieval không tôn trọng availability.

Feature store có thể cung cấp feature definition, historical retrieval, online serving và metadata thời gian. Nó không tự chứng minh source system là clinical truth, không tự giải quyết identity linkage, consent, missingness, retention, leakage, hidden upstream transformation hay ý nghĩa lâm sàng. (Nguồn 353; 354; 361) Lineage chỉ mạnh bằng những record và identity key đã được ghi; một đồ thị lineage đầy đủ về mặt hình thức vẫn có thể bỏ sót transformation ngoài hệ thống.

Phương bổ sung bốn trạng thái cho ô feature: `missing`, `not-collected`, `stale`, `denied`.

“Đừng gộp chúng thành null,” cô nói. “Missing vì chưa thu thập khác denied vì purpose không cho phép đọc. Stale khác với không tồn tại. Nếu policy không cho fallback, cả hai đều phải đi vào hold, nhưng reason và owner khác nhau.”

Online/offline parity vì vậy là một check phải làm, không phải giả định được thừa kế từ cùng một feature name. C36-C đề xuất dùng cùng input synthetic, cùng cutoff và cùng transform để so sánh order, missingness, freshness và default. C36-D đề xuất mô phỏng stale read, partial outage, high fan-out, point-in-time lookup failure, backfill và permission denied. Cả hai đều **đề xuất, chưa chạy**; chưa có parity result, freshness metric hay clinical utility.

Tôi viết lên bảng: `feature store ≠ consent engine; feature store ≠ source-of-truth certificate`.

Huy gật đầu. “Nếu feature service tự điền default âm thầm, model vẫn có thể trả output. Nhưng output đó không còn nói cùng câu hỏi với input ban đầu.”

## Registry, container và một release unit có thể quay lại

Tuấn mở registry demo. Tag `production` trỏ tới một model version. Tôi hỏi nếu tag bị đổi thì rollback dùng gì.

“Version cũ?” cậu đáp.

“Tên version hay digest?” Nam hỏi.

Một tag là pointer có thể thay đổi. Một rollback có ý nghĩa cần biết digest của model artifact và tương thích của toàn bộ bundle. Registry có thể lưu version, alias, run metadata, metrics, parameters và artifacts tùy công cụ; metadata đã ghi không tự chứng minh dataset bất biến, code environment tái tạo được, metric đúng hay clinical validation đã có. (Nguồn 352; 353; 355)

Chúng tôi viết release bundle tối thiểu:

```text
model artifact digest
code/source commit + container image digest
runtime/dependency lock/base image reference
preprocessing + tokenizer version
feature view + schema + availability contract
threshold/uncertainty/abstention config
policy/gateway version
evaluation reference + owner + expiry
```

Bundle này là design proposal. Chưa có artifact thật, registry promotion hay image được build.

Registry promotion có thể mô tả bằng các trạng thái `candidate → validated → canary → approved → retired`, nhưng mỗi trạng thái cần điều kiện và người sở hữu. `validated` không phải `approved`; `canary` không phải clinical utility; `retired` không đồng nghĩa artifact đã bị xóa. C36-E đề xuất mô phỏng immutable digest, schema compatibility, evaluation reference, owner, expiry và rollback target. Alias mutation hoặc metadata mismatch phải bị chặn trong thiết kế. Chưa có artifact nào được promote.

Container đóng gói runtime, dependency và entrypoint theo một image. OCI manifest và digest giúp tham chiếu nội dung theo địa chỉ bất biến; Kubernetes Deployment và probe mô tả workload lifecycle, desired state và routing/restart theo semantics của orchestrator. Những cơ chế đó không tự bảo đảm dependency không có vấn đề, accelerator cho kết quả tương đương, dữ liệu đúng, model phù hợp population hay rollback an toàn. (Nguồn 351; 356)

Lan hỏi: “Nếu build hai lần từ cùng lockfile và base digest, ta đã chứng minh reproducibility chưa?”

“Chỉ sau khi chạy check và định nghĩa byte nào cần giống,” Nam nói. “Ngay cả khi image giống, source data, feature store, clock, external service và policy vẫn có thể khác.”

C36-F đề xuất build synthetic image hai lần, kiểm runtime, dependency, model loading, accelerator fallback, readiness và metadata kiểu SBOM. Check chưa chạy; không có claim reproducibility.

## Scale không chỉ là thêm replica

Nam thay ảnh dashboard bằng một bảng trống. “Một SLO tốt bắt đầu từ hành vi người dùng và safety boundary,” anh nói. “Không bắt đầu từ CPU.”

Chúng tôi tách các tín hiệu có thể cần đo:

| Tầng | SLI cần định nghĩa | Failure cần giữ riêng |
|---|---|---|
| Request | acceptance, timeout, queue time, latency percentile | client error, dependency timeout, overload |
| Feature | freshness, completeness, availability cutoff | missing, stale, denied, point-in-time failure |
| Serving | model load, inference time, output validity | cold start, saturation, invalid output |
| Safety | policy decision, abstention, hold | denied, unresolved, consent conflict |
| Human boundary | review latency, queue age, reconciliation | overdue, unassigned, escalation |
| Audit | trace linkage, required metadata completeness | sampled, missing, purpose violation |

Availability không nên gộp `held`, `abstained`, `policy denied` và technical error vào một con số “success”. Một request bị hold đúng policy có thể là hành vi an toàn, nhưng vẫn là một trạng thái user-visible cần báo cáo riêng. Một endpoint trả nhanh nhưng review queue tồn đọng có thể đạt một SLI kỹ thuật mà không đạt mục tiêu workflow.

SLO là target của một SLI được định nghĩa trong policy; error budget là phần sai lệch được chấp nhận theo policy đó. Đây là khung quản trị reliability, không phải giá trị đã đo của ASCLEPIUS và không phải giấy phép vượt safety gate. (Nguồn 357)

Nam đề xuất tách latency thành queue, feature retrieval, inference, output validation và downstream response. Anh không điền percentile hay ngưỡng. “Chúng ta chưa có workload, deadline, intended use, review capacity hay owner. Điền số lúc này chỉ tạo ra cảm giác chính xác.”

Linh thêm drift vào bảng, nhưng không cho đặt một alert chung tên `model bad`. Population, prevalence, coding, workflow, missingness và serving change là các giả thuyết khác nhau. Calibration cần label đủ trưởng thành; subgroup, site và time context cần được giữ. Một drift alert không tự cho phép recalibration, rollout hay rollback. C36-J đề xuất synthetic replay tách các thay đổi này. Chưa có clinical benchmark hay drift result.

## Observability không biến trace thành sự thật

Tôi vẽ một trace đi qua gateway, feature service, model adapter, policy check và review queue. Mỗi span có thể gắn correlation id, model digest, feature view, schema, image và policy version nếu metadata đó được phép ghi. OpenTelemetry cung cấp mô hình cho trace và metrics; nó không bảo đảm mọi span đều được thu, sampling không bỏ mất context, attribute không chứa dữ liệu quá scope, hay telemetry chứng minh quan hệ nhân quả. (Nguồn 358; 359)

Phương chặn tôi ở ô `patient_id`.

“Trace để điều tra không có nghĩa được đem toàn bộ định danh lâm sàng vào log,” cô nói. “Observability phải giữ metadata tối thiểu, purpose-safe, retention đúng và correlation đủ để người có quyền tìm artifact cần thiết.”

Audit event cũng cần được tách khỏi clinical assertion. Nó có thể ghi service nào gọi, purpose nào, policy version nào, artifact nào và quyết định hold hay allow. Nó không biến output thành fact, không chứng minh authorization hợp lệ và không đóng I001. Một log có đủ field vẫn có thể ghi lại một quyết định sai.

Lan nhắc lại câu của phần trước: “Review queue không phải thùng rác của mọi failure.”

Mỗi hold cần reason, owner, expiry và đường xử lý. `feature denied`, `bundle mismatch`, `output abstained`, `review overdue` và `remote outcome unknown` không nên bị gom thành một nhãn `error`. Nếu không tách chúng, dashboard không nói được hệ thống đang thiếu dữ liệu, thiếu quyền, thiếu capacity hay thiếu người quyết định.

## Rollout và rollback phải quay lại cả bundle

Tuấn đề xuất canary. Lan hỏi canary đo cái gì.

“Traffic nhỏ hơn,” Tuấn nói.

“Đó là một điều kiện triển khai. Không phải reference standard.”

Shadow có thể chạy candidate song song mà chưa đưa output vào workflow; blue/green có thể chuyển traffic giữa hai môi trường. Nhưng cả hai không tự chứng minh clinical utility, calibration, reference-standard agreement hay human-AI team performance. Một rollout chỉ là một control action trong một intended-use review lớn hơn.

Nam viết chữ `rollback` rồi gạch dưới hai lần. “Nếu chỉ đổi model digest, feature view vẫn mới. Nếu đổi cả feature, preprocessing vẫn mới. Nếu đổi policy, consumer async có thể vẫn hiểu schema mới. Cache có thể giữ candidate cũ. In-flight request có thể đã qua gateway. External side effect có thể đã được phát ra.”

Rollback an toàn hơn khi chọn lại một compatible bundle đã biết: model, code/image, preprocessing, feature view/schema, tokenizer, threshold, policy, cache behavior và downstream consumer contract. Nó không tự hoàn tác một write bên ngoài. Nếu compatibility hoặc evidence thiếu, trạng thái đúng là hold và chuyển cho người có thẩm quyền.

“Previous version” vì vậy phải là digest và compatibility record đã biết, không phải alias `production` ở thời điểm hiện tại. C36-H đề xuất mô phỏng bad canary, partial rollout, in-flight request, cache, asynchronous consumer và rollback failure. Chưa có rollback drill, rollback success hay deployment result.

## Những giả thuyết chưa có kết luận

Sơn liệt kê các giả thuyết H36-A đến H36-I: serving saturation; stale hoặc missing feature; registry alias không bất biến; container/runtime khác; bottleneck ở dependency khi scale; rollback thiếu thành phần; SLO đo sai tầng; population/practice drift; và demo bị diễn giải quá mức. Chúng là các hướng điều tra cạnh tranh. Clue trong rehearsal không phải production log.

Linh đọc danh sách kiểm tra:

- C36-A: review C4 ở context, container và component, với owner, contract, trust boundary, purpose và failure state.
- C36-B: nối model, preprocessing, feature schema, threshold, policy, image digest và source commit trong một synthetic trace.
- C36-C: kiểm parity online/offline theo availability cutoff.
- C36-D: mô phỏng stale, partial outage, fan-out, backfill và denied feature.
- C36-E: mô phỏng registry promotion và alias mutation.
- C36-F: kiểm container build, runtime, loading và readiness.
- C36-G: lập fault matrix cho queue, cold start, replica loss, feature saturation và downstream timeout.
- C36-H: diễn tập rollback của compatible bundle.
- C36-I: viết SLI/SLO, owner, budget, action và consent-safe payload.
- C36-J: replay drift/practice change with label maturity and boundary preservation; no output converts SUMMARY-17 into fact or uses serving trace to infer I001.

“Tất cả đề xuất, chưa chạy,” Linh nói. “Không pass, không fail, không metric.”

Tôi ghi nguyên câu đó vào biên bản. Các nguồn kiến trúc, registry, container, feature store, SRE và telemetry chỉ hỗ trợ vocabulary và design reasoning; chúng không phải bằng chứng ASCLEPIUS đã triển khai, đạt SLO, an toàn, tuân thủ hay sẵn sàng lâm sàng. (Nguồn 362)

## Milestone nhỏ hơn

Cuối buổi, Tuấn sửa slide. Ô màu xanh `Model Service` biến thành một sơ đồ có ba lớp:

```text
source/policy gate
  → versioned feature contract
  → data plane: feature + serving
  → output validation/abstention
  → human review/write boundary

control plane: registry + promotion + config + rollback
observability plane: trace + metrics + audit + drift review
```

Bên cạnh sơ đồ, cậu viết: **reference architecture và failure contracts đang chờ review**.

Đó là milestone khiêm tốn hơn, nhưng đúng hơn. Chúng tôi chưa có live serving, load test, canary, clinical evaluation, rollback, deployment hay approval. Chưa biết SLO nào phù hợp với intended use. Chưa biết feature store nào đủ point-in-time retrieval, freshness, lineage và purpose filtering. Chưa biết runtime, accelerator, consumer hay cache sẽ giữ semantics ra sao khi đổi bundle.

Phương giữ câu hỏi về retry sau revocation. Huy giữ câu hỏi về source và availability của feature. Nam giữ owner của queue, dependency saturation và rollback. Lan giữ quyền hold. Linh giữ câu hỏi về population, practice, label maturity và drift.

SUMMARY-17 vẫn **disputed/unresolved/hold**. Không architecture diagram nào tự nâng nó thành clinical fact, recommendation, order hay write. I001 vẫn **unresolved**. Không serving trace, metric, rollback hypothesis hay drift signal nào trong phần này xác định first divergence hoặc root cause của nó.

Tôi nhìn lại slide cũ. Ba chữ xanh đã bị xóa. Thay vào đó là ba trạng thái: `known`, `unknown`, `held`.

Một kiến trúc trưởng thành không chỉ biết cách trả lời khi mọi dependency đều sẵn sàng. Nó còn phải giữ đúng purpose khi feature bị denied, giữ đúng identity khi registry đổi alias, giữ đúng boundary khi model abstain, và giữ nguyên sự không biết khi rollback không thể chứng minh tương thích. Đó là điều C4 giúp chúng tôi nhìn thấy: mỗi mũi tên đều có một người sở hữu, một contract, một giới hạn và một cách dừng. Các giới hạn ấy vẫn đang chờ được kiểm tra.

## Phòng thí nghiệm nhỏ: ASCLEPIUS tham chiếu và một điều tra tổng hợp

Phần này mô tả một cài đặt tham chiếu hẹp đã chạy trong sandbox (`labs/l14_asclepius`), không phải một triển khai sản xuất. Sáu giai đoạn (ASR mô phỏng, chuẩn hoá, trích xuất, dựng ngữ cảnh, sinh tóm tắt, kiểm chứng) chạy trên 10 ca tổng hợp. Mười ca đối chứng không lỗi đều đến mức sẵn sàng cho bác sĩ xem lại với nội dung đúng (0 lần giữ nhầm). Sau đó 15 kịch bản lỗi có tài liệu (13 lỗi đơn và 2 tổ hợp) được chèn vào các giai đoạn khác nhau, mỗi kịch bản 10 ca, tổng cộng 150 lần chạy có lỗi; không ca nào đến mức sẵn sàng khi đủ lớp bảo vệ.

Cuộc điều tra này tên SYN-INV-001 và hoàn toàn tách biệt với SUMMARY-17 và I001: hai trường hợp đó vẫn chưa có nguyên nhân và không được gán nguyên nhân từ đây. Hai bộ truy vết first-divergence cho kết quả khác nhau. Bộ “oracle”, cần một lần chạy sạch để so sánh, định vị đúng giai đoạn lỗi đầu tiên cho cả 150 ca; bộ “bất biến”, không cần lần chạy sạch và là bộ có thể mang sang thực tế, định vị đúng 120 ca và trả “không xác định” cho 30 ca, tất cả là lỗi ASR thầm lặng (sai chữ số liều và mất phủ định). Những ca đó được giữ lại để người xem xét nhưng không định vị được nếu thiếu một tín hiệu độc lập ở mức âm thanh. Bỏ từng lớp bảo vệ cho thấy vai trò của chúng: bỏ attestation hoặc kiểm tra lại đồng ý làm 10 ca lỗi đi qua, bỏ grounding làm 5 ca đi qua, bỏ corroboration làm 50 ca đi qua. Validator chạy lại cùng bộ trích xuất nên không thấy được lỗi chung của cả hai; người xem trong thí nghiệm là mô phỏng và không có đường ghi vào hồ sơ.

## Tài liệu tham khảo

- **[349]** https://kserve.github.io/website/docs/concepts/architecture KServe control/data plane and inference service architecture; no ASCLEPIUS deployment or performance claim. (nguồn).
- **[350]** https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/architecture.html Triton inference requests, model repository, versions and backends; product semantics only. (nguồn).
- **[351]** https://kubernetes.io/docs/concepts/overview/working-with-objects/; https://kubernetes.io/docs/concepts/architecture/controller/ Kubernetes desired/current state and reconciliation concepts; orchestration semantics only. (nguồn).
- **[352]** https://mlflow.org/docs/latest/ml/model-registry/; https://mlflow.org/docs/latest/ml/tracking/ MLflow model versions, aliases, metadata, runs and artifacts; no reproducibility or clinical claim. (nguồn).
- **[353]** https://www.tensorflow.org/tfx/guide/mlmd ML Metadata artifacts, executions, contexts and lineage queries; recorded graph only. (nguồn).
- **[354]** https://docs.feast.dev/getting-started/concepts Feature store online/offline and historical retrieval concepts; no source-truth or consent claim. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Ba liên kết cũ trả về 404; trang khái niệm hiện hành có mô tả online/offline store và point-in-time.*
- **[355]** https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning MLOps validation, metadata, registry, deployment and monitoring guidance; no ASCLEPIUS SLO evidence. (nguồn).
- **[356]** https://github.com/opencontainers/image-spec/blob/main/manifest.md; https://kubernetes.io/docs/concepts/workloads/controllers/deployment/; https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/ OCI digests and Kubernetes workload/probe semantics; no rollback safety claim. (nguồn).
- **[357]** https://sre.google/sre-book/service-level-objectives/; https://sre.google/sre-book/embracing-risk/ SRE SLI/SLO and error-budget concepts; no ASCLEPIUS measurements or release permission. (nguồn).
- **[358]** https://opentelemetry.io/docs/specs/otel/trace/; https://opentelemetry.io/docs/specs/otel/metrics/ OpenTelemetry trace and metric data models; no collection or observability result claim. (nguồn).
- **[359]** https://doi.org/10.6028/NIST.AI.100-1; pp. 1–5, 17–21 and GOVERN/MAP/MEASURE/MANAGE NIST AI RMF lifecycle governance guidance; no approval or deployment evidence. (nguồn).
- **[360]** Proposed separation of data/control/registry/observability/safety planes and release identity bundle; untested. (suy luận).
- **[361]** Feature stores and lineage graphs do not by themselves establish source truth, freshness, consent propagation or correctness. (suy luận).
- **[362]** C36-A through C36-J proposed synthetic checks only; not run. (mô phỏng).
