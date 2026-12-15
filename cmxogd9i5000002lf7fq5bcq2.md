---
title: "Chương 37. Khi dữ liệu đổi giọng"
datePublished: 2026-12-15T08:41:48.078Z
cuid: cmxogd9i5000002lf7fq5bcq2
slug: ch-ng-37-khi-d-li-u-i-gi-ng
tags: artificial-intelligence, machine-learning, healthcare

---

Tuấn đến muộn sáu phút, ôm chiếc laptop có miếng dán đã bong một góc. Cậu không xin lỗi. Cậu chỉ mở slide cuối của buổi review hôm trước.

“Healthy. Fast. Available.” Ba chữ nằm trên nền xanh, phía dưới là một hình dashboard schematic. Một đường phân phối màu cam lệch khỏi đường màu xám. Không có trục số, không có cohort, không có khoảng tin cậy. Chỉ có một mũi tên đỏ ghi: *possible drift*.

“Nếu đây là drift,” Tuấn nói, “ta rollback candidate trước khi nó đi xa hơn được không?”

Nam ngẩng khỏi sổ. “Rollback cái gì?”

“Model.”

“Endpoint vẫn healthy trên slide của cậu.”

“Healthy không nói feature có mới không, schema có đúng không, hay output đang đi vào queue nào.”

Tôi nhìn hình màu cam. Nó là một manh mối hư cấu trong buổi review hư cấu: một workflow intake vừa đổi biểu mẫu, thiết bị nhập liệu cũng đổi, và nhóm tưởng tượng rằng một feature có phân phối khác trước. Vài outcome còn chưa đủ thời gian theo dõi. Không ai có log thật để gọi đó là quan sát. Không ai biết đó là population đổi, cách đo đổi, pipeline đổi, nhãn đổi, hay nhiễu.

Lan khoanh tay. “Hiệu năng nào giảm? Trên ai? Theo outcome nào? Nhãn đã đủ trưởng thành chưa?”

Câu hỏi làm mũi tên đỏ trên slide nhỏ lại. Một cảnh báo có thể mở điều tra. Nó chưa phải phán quyết.


![Đường PSI theo 16 tuần của một đặc trưng mô phỏng, gần 0 trong tám tuần đầu, tăng từ tuần 9 và vượt ngưỡng 0,10 rồi 0,25; bên phải là cách đọc PSI và lưu ý rằng PSI chỉ báo đầu vào thay đổi chứ không cho biết mô hình sai đi.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/47221485-b4f7-4c35-adf5-0fc385a7a581.png)

*Hình 37. PSI của một đặc trưng mô phỏng theo tuần: gần 0 trước tuần 9, rồi vượt ngưỡng theo dõi và điều tra khi phân phối đầu vào dịch chuyển. PSI chỉ báo đầu vào đổi, không phải mô hình sai; ngưỡng 0,10 và 0,25 chỉ là quy ước. Mô phỏng tổng hợp.*

## Một đường phân phối không kể hết câu chuyện

Tôi viết lên bảng:

$$
P_t(X),\qquad P_t(Y),\qquad P_t(Y\mid X),\qquad P_t(X\mid Y)
$$

Ở đây $X$ là dữ liệu đầu vào tại thời điểm hoặc cohort $t$, còn $Y$ là outcome theo chuẩn tham chiếu đã định nghĩa. Bốn ký hiệu này không phải bốn tên khác nhau cho cùng một thứ.

Nếu $P_t(X)$ đổi, ta có thể đang thấy covariate shift hay data drift: tỷ lệ các giá trị đầu vào, mẫu thiếu, site, thiết bị hoặc mã hóa đã khác. Nếu $P_t(Y)$ đổi, prevalence hoặc prior có thể đã đổi. Trong một mô hình label shift đơn giản, người ta còn giả định $P(X\mid Y)$ giữ nguyên; đó là giả định cần nêu ra, không phải kết luận nhìn thấy từ dashboard. Concept drift nói về thay đổi trong quan hệ $P_t(Y\mid X)$ theo thời gian. Các thay đổi này có thể xảy ra cùng lúc. (Nguồn 363)

Một detector thường nhìn thấy một proxy: khoảng cách giữa hai cửa sổ, tỷ lệ missing, một mã mới, hay độ trễ của pipeline. Nó không tự biết cơ chế nào sinh ra proxy ấy. Nó càng không tự suy ra model đã hỏng hoặc bệnh nhân đã chịu harm. Các thách thức khi đưa AI vào tác động lâm sàng nằm trong cả đánh giá, vận hành, workflow và bối cảnh sử dụng; không có một ngưỡng drift phổ quát rút ra từ một con số. (Nguồn 364)

Để thấy vì sao, tôi dựng một ví dụ hoàn toàn synthetic trên bảng, không phải dữ liệu ASCLEPIUS và không phải kết quả thí nghiệm. Giả sử $X$ chỉ nhận 0 hoặc 1. Ở giai đoạn trước, $P(X=1)=0{,}2$; ở giai đoạn sau, $P(X=1)=0{,}8$. Nếu cả hai giai đoạn đều giữ $P(Y=1\mid X=1)=0{,}7$ và $P(Y=1\mid X=0)=0{,}1$, thì input đã đổi mạnh nhưng quan hệ conditional trong ví dụ không đổi. Tỷ lệ outcome biên đổi theo composition của $X$, song điều đó không chứng minh model mất validity. Ngược lại, giữ nguyên tỷ lệ $X$ mà đổi một trong hai xác suất conditional sẽ là một ví dụ synthetic cho concept shift.

Phép tính này chỉ minh họa cách suy luận. C37-B, kiểm tra schema, units, freshness, missingness, support và các khoảng reference, chưa chạy. Không có PSI, KS hay statistic nào được báo cáo. Nếu một test tương lai dùng distance, loại biến, cỡ mẫu, seasonality, repeated looks và multiple comparisons phải được định trước. Statistical detectability vẫn khác clinical relevance.

“Vậy đường cam không nói model sai?” Tuấn hỏi.

“Nó nói ta cần biết đường cam được tạo từ gì,” tôi đáp. “Nếu đơn vị đo đổi, feature mới chỉ có cùng tên. Nếu feature đến sau prediction cutoff, đó là vấn đề availability. Nếu form khiến một nhóm người không còn được quan sát, đó là selection. Nếu nhãn đổi nghĩa, calibration sau đó cũng không còn là phép đo cũ.”

Huy mở notebook. Cậu vẽ một timeline dài ngang bàn:

`event → ingest → available → prediction cutoff → outcome horizon → label mature`

“Mỗi mốc phải có version, source, unit và owner,” cậu nói. “Chúng ta chưa có timeline đó cho tín hiệu trong slide.”

Vì vậy C37-A là một inventory đề xuất: device, software, workflow, coding, schema, transform, feature store, model bundle và policy, kèm các mốc thời gian trên. Nó chưa định vị được I001. I001 vẫn **unresolved**; không được dùng drift để đoán first divergence hay gán nguyên nhân cho stage nào.

## Giám sát theo lớp

Nam xóa chữ *healthy* trên slide. “Một endpoint sống không có nghĩa là release khỏe.”

Tôi chia bảng thành bảy lớp:

1. **Bundle và hệ thống:** identity của model, code, runtime, config, queue, latency, error và version compatibility.
2. **Data contract:** schema, range, unit, source, freshness, event time, availability time, missing/not-collected/stale/denied.
3. **Input và support:** composition theo site, thời gian, thiết bị; phân phối và vùng dữ liệu ít hoặc chưa từng thấy.
4. **Outcome trễ:** performance và error chỉ trên outcome đúng horizon, reference standard và label đã mature.
5. **Calibration:** sự phù hợp giữa xác suất dự báo và tần suất outcome quan sát được.
6. **Strata:** site, subgroup, time và những nhóm có đủ support để ước lượng.
7. **Workflow và policy:** review delay, override, abstain, hold, disposition, audit và burden.

Các lớp có cadence, denominator, owner và hành động khác nhau. Input proxy có thể đến sớm nhưng gián tiếp. Outcome trực tiếp hơn nhưng đến trễ, có thể thiếu, bị censor hoặc chỉ xuất hiện ở những ca được chọn. Vì vậy kế hoạch monitoring phải tách hai loại tín hiệu này, ghi label maturity, support, uncertainty và owner trước khi diễn giải. Đây là suy luận thiết kế dựa trên các nguyên tắc lifecycle và quản trị rủi ro; không phải observed result của ASCLEPIUS. (Nguồn 365; 366; 367; 368)

Lan gạch chân *performance*. “Từ này chưa được phép nằm trên dashboard. Intended use, population, endpoint, horizon và reference standard còn chưa khóa.”

Tôi hiểu ý cô. Gọi một tín hiệu là “performance giảm” trước khi biết outcome nào, ai được đưa vào mẫu, và nhãn đã chín đến đâu là biến thiếu dữ liệu thành câu chuyện.

## Calibration không phải một đường cong đẹp

Linh lấy bút đỏ. “AUC chỉ trả lời câu hỏi xếp hạng tốt đến đâu. Nó không bảo xác suất 0,8 có nghĩa là khoảng 80 phần trăm outcome trong cohort và horizon ấy.”

Nếu các dự báo gần $q$ được gom trong một cohort đủ điều kiện, ý tưởng reliability là:

$$
E[Y\mid \hat p\approx q]\approx q.
$$

Dấu gần đúng này chỉ có ý nghĩa sau khi ta định nghĩa cohort, index time, outcome horizon, reference label, sampling, censoring, maturity và uncertainty. Calibration-in-the-large xem mức lệch tổng thể; calibration slope xem dự báo có quá cực đoan hay quá phẳng tương đối với outcome; reliability bins giúp nhìn trực quan nhưng nhạy với cách chia bin và số lượng mỗi bin. Brier score, với $p_i$ là xác suất dự báo, $y_i\in\{0,1\}$ là nhãn hợp lệ và $n$ là số outcome đã mature, là:

$$
\mathrm{BS}=\frac{1}{n}\sum_{i=1}^{n}(p_i-y_i)^2.
$$

Brier gộp calibration với refinement và chịu ảnh hưởng của prevalence. Nó không biến một cohort nhỏ, lệch hoặc chưa đủ follow-up thành sự thật. Calibration khác discrimination; một model xếp hạng ổn vẫn có thể đưa xác suất lệch. (Nguồn 367)

Linh viết thêm: *không đủ support = chưa xác định/hold*. (Nguồn 368)

“Nếu calibration lệch, recalibrate ngay?” Tuấn hỏi.

“Không tự động,” Linh nói. “Recalibration là thay đổi model hoặc config. Nó cần split và validation riêng, xem subgroup, site, time và hậu quả lên threshold. Nhãn chưa mature không cho phép sửa xác suất.”

C37-D, surveillance cho delayed-label performance và calibration, mới là đề xuất. Nó sẽ phải khóa target, horizon, maturity rule, metric convention, uncertainty và support trước khi xem bất kỳ con số nào. Chưa có calibration result, plot, pass/fail hay threshold nào của ASCLEPIUS.

## Alert là hợp đồng hành động

Phương hỏi dashboard sẽ lưu gì. “Tôi không duyệt việc thu gom payload thô chỉ vì một đường phân phối đổi.”

Thay vào đó, cô yêu cầu một investigation packet tối thiểu: version và bundle identity, aggregate theo purpose, schema/unit/missingness, feature lineage và time, label maturity, alert provenance, site/time strata nếu được phép, cùng hạn chế còn lại. Purpose, consent, retention, access và minimum necessary phải được định nghĩa trước. Lifecycle risk management cần measurement, documentation, accountability và response; nó không thay thế clinical protocol hay tạo ra authorization tự động. (Nguồn 365; 366)

Tôi viết công thức của một alert:

`signal → window/denominator/support → uncertainty → severity → owner → triage SLA → corroboration → action authority → audit → resume`

Một cảnh báo informational có thể yêu cầu theo dõi. Một cảnh báo investigate mở packet. Một hold có thể chặn phạm vi hoặc release. Một stop phải có safety, policy, privacy hoặc integrity boundary được định trước và người có quyền thực hiện. Threshold phải xét base rate, repeated looks, seasonality, false alarm, miss và khả năng triage. Không có con số nào được chốt trong buổi họp.

Nam nhận phần runbook. Cậu sẽ sở hữu đề xuất alert, severity và rollback drill; chưa có on-call hay SLO thật để báo cáo. C37-E, rà false alert trên synthetic data, cũng chưa chạy.

“PSI vượt ngưỡng thì rollback?” Tuấn hỏi lần nữa.

“Drift-only warning không đủ,” Nam đáp. “Trước hết phải xác nhận provenance, denominator, support và ảnh hưởng. Nếu schema sai, unit sai, bundle mismatch, input bị cấm mà không bị chặn, hoặc có safety boundary đã định nghĩa bị phá, đó là loại câu hỏi khác. Nếu outcome chưa mature, trạng thái phải là chưa xác định hoặc hold, không phải pass.”

## Shadow không phải bằng chứng lâm sàng

Đến đây Tuấn đổi slide. Cậu viết *shadow mode*.

Linh ngăn lại. “Shadow nghĩa gì?”

Có ít nhất hai nghĩa: replay offline trên dữ liệu đã lưu, và inference song song trên luồng tương lai nhưng không hiển thị output cho người ra quyết định. Không được gọi replay là shadow deployment. Một prospective silent run có thể cho biết coverage, latency, missingness, routing và disagreement với baseline trong luồng được chọn. Nếu output không ai nhìn thấy và không đi vào write/action path, nó không đo phản ứng của clinician, thay đổi hành vi, downstream action hay causal patient benefit. (Nguồn 369; 368)

Lan nhìn Tuấn. “Trước khi đề xuất shadow, khóa intended use, sampling, label capture, consent và purpose, retention, reviewer capacity, contamination control, stop rule và route khi có sự cố. ‘Chỉ shadow’ không phải giấy phép im lặng để thu thập dữ liệu.”

Tôi ghi C37-G vào mép bảng: **proposed, governance-gated, chưa chạy**. Không có candidate output nào được hiển thị. Không có shadow traffic nào tồn tại trong câu chuyện.

## Rollback phải kéo cả bó tương thích

Huy vẽ một hộp lớn, bên trong là nhiều hộp nhỏ:

`model + code/image + runtime + preprocessing + feature schema/cutoff + threshold/calibration + policy/gateway + cache/consumer`

“Rollback model tag thôi là chưa đủ,” cậu nói. “Bundle cũ phải nhận đúng schema, transform và downstream contract. Nếu đã có external side effect thì rollback không tự hoàn tác nó.”

Đây là đề xuất governance của nhóm, dựa trên nguyên tắc lifecycle và quản trị thay đổi; nó không phải universal clinical prescription. Kế hoạch thay đổi cần mô tả modification, protocol và impact assessment trong phạm vi phù hợp của guidance; guidance đó không phải blanket authorization cho continuous learning hay mọi healthcare AI. (Nguồn 370; 365; 366; 371)

Tôi chia quyết định thành hai nhánh. **Hard stop** có thể gồm mismatch đã xác minh, mất provenance, sai unit/schema, input bị cấm, boundary safety hoặc privacy bị phá, output actionable đi qua policy chưa review, hay severe signal đã có evidence đủ theo incident policy. **Statistical warning** cần endpoint, population, horizon, label maturity, minimum support, uncertainty, subgroup review, adjudication và owner. Một nhánh chưa đủ bằng chứng thì giữ hold, không tự động đổi model.

Rollback cũng không phải nút quay ngược thời gian. Queue đang xử lý, cache, consumer và side effect cần reconciliation riêng. Resume cần target identity, compatibility check, audit trail và người có quyền xác nhận. C37-H chưa chọn target, threshold hay authority; nó chỉ là bảng tiêu chí đề xuất.

## Từ dashboard đến evaluation plan

Buổi review kết thúc khi ánh sáng ngoài cửa sổ đã đổi. Tuấn xóa ba chữ màu xanh. Cậu thay bằng: *evaluation protocol cần khóa trước mọi shadow hoặc rollout*.

Lan giữ intended use, reference standard và quyền hold. Linh giữ label maturity, measurement confounding và calibration. Huy giữ timeline thiết bị, schema, availability và lineage. Phương giữ purpose, telemetry authorization, retention và access. Nam giữ alert ownership, compatible bundle và rollback drill.

Tôi viết deliverable tiếp theo thành một danh sách chưa được phê duyệt:

- intended use, population, site/time và comparator;
- endpoint, reference standard, index time, horizon, censoring và maturity;
- split, leakage control, feature availability cutoff và provenance;
- data quality, support, subgroup, calibration, discrimination và uncertainty;
- workflow utility, review burden, abstention, handoff và human factors;
- điều kiện prospective hoặc shadow, nếu governance cho phép;
- stop rule, alert severity, owner, escalation, change control và compatible rollback target.

Đó là C37-I: predeployment evaluation plan. Chưa có protocol được duyệt, chưa có evaluation, chưa có launch claim. Các kiểm tra C37-A đến C37-I đều chỉ là đề xuất, chưa chạy. (Nguồn 368)

Trước khi rời phòng, Tuấn hỏi tôi có nên đóng incident trên slide không. Tôi nhìn mũi tên đỏ. “Chưa. Nó là câu hỏi đang có cấu trúc tốt hơn. Ta chưa biết dữ liệu đổi giọng vì population, measurement, pipeline, label hay quan hệ outcome. Ta cũng chưa biết có harm nào.”

SUMMARY-17 vẫn **disputed/unresolved/hold**. Nó không trở thành fact, recommendation, order, MedicationRequest hay write nhờ một ẩn dụ drift. I001 vẫn **unresolved**; không có first divergence và không có root cause được gán. Live serving, shadow, recalibration, rollback, clinical evaluation, approval và deployment vẫn bị chặn.

Tôi đóng laptop. Công việc kế tiếp không phải bật hệ thống lên để xem nó có chạy không. Công việc kế tiếp là viết ra điều gì phải được chứng minh, trên cohort nào, với nhãn nào đã đủ trưởng thành, ai được quyền giữ hệ thống lại, và bó release nào có thể quay về mà không làm mất dấu những gì đã xảy ra.

## Ví dụ làm việc: tính một độ lệch phân phối bằng tay

Population Stability Index (PSI) cộng hai số hạng theo từng bin: với bin đầu, kỳ vọng `0.5` nhưng thực tế `0.4`; bin hai kỳ vọng `0.5`, thực tế `0.6`. PSI `= (0.4 − 0.5)·ln(0.4/0.5) + (0.6 − 0.5)·ln(0.6/0.5) ≈ 0.022 + 0.018 = 0.041`. Giá trị nhỏ cho thấy phân phối chưa dịch chuyển nhiều theo thước này — nhưng PSI chỉ đo một biến đã chọn. Các tỉ lệ 0.4/0.6 là số tự đặt để minh hoạ phép tính và tự kiểm chứng được từ hai số hạng trên. Nó không phát hiện nhãn sai, đổi định nghĩa hay thay đổi quy trình ghi nhận; đó là lý do monitoring trong phần này đi theo lớp, không dựa vào một con số.

## Tài liệu tham khảo

- **[363]** https://doi.org/10.1145/2523813 Gama et al., A Survey on Concept Drift Adaptation, ACM Computing Surveys 46(4), 2014. Survey of concept-drift definitions, detection and adaptation methods; not healthcare-specific validation or ASCLEPIUS evidence. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): DOI cũ không tồn tại; DOI đúng của bài khảo sát đã được đối chiếu với ACM Digital Library.*
- **[364]** https://doi.org/10.1186/s12916-019-1426-2 Kelly et al., Key challenges for delivering clinical impact with artificial intelligence, BMC Medicine 17, 195 (2019). Contextual evaluation and deployment perspective; no universal monitoring threshold or ASCLEPIUS result. (nguồn).
- **[365]** https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles FDA, Health Canada, MHRA Good Machine Learning Practice guiding principles (2021); lifecycle monitoring and human-AI performance guidance, not approval or an ASCLEPIUS protocol. (nguồn).
- **[366]** https://doi.org/10.6028/NIST.AI.100-1 NIST AI RMF 1.0 (2023), measurement, monitoring, documentation, accountability and response; voluntary framework, not clinical validation or a specific threshold. (nguồn).
- **[367]** https://doi.org/10.1186/s12916-019-1466-7 Van Calster et al., Calibration: the Achilles heel of predictive analytics, BMC Medicine 17, 230 (2019). Calibration concepts and distinction from discrimination; no ASCLEPIUS surveillance result. (nguồn).
- **[368]** Design inference to separate input/process proxy signals from outcome performance and calibration surveillance, requiring label maturity, support, uncertainty, subgroup/time context and an owner; untested ASCLEPIUS design. (suy luận).
- **[369]** https://doi.org/10.1038/s41591-022-01772-9 Vasey et al., DECIDE-AI reporting guideline, Nature Medicine 28, 924-933 (2022); early-stage clinical evaluation and workflow/human factors guidance, not proof of utility or safety. (nguồn).
- **[370]** https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence FDA Predetermined Change Control Plan guidance (2024); planned modifications and impact assessment in applicable device submissions, not blanket authorization for continuous learning. (nguồn).
- **[371]** Proposed fictional governance design separating hard safety/policy/version stops from statistical warnings and requiring a compatible known-good release bundle for rollback; not a universal rule or tested behavior. (suy luận).
