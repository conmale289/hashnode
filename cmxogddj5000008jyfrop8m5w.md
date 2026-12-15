---
title: "Chương 38. Đánh giá trước khi tin"
datePublished: 2026-12-15T08:41:53.247Z
cuid: cmxogddj5000008jyfrop8m5w
slug: ch-ng-38-nh-gi-tr-c-khi-tin
tags: artificial-intelligence, machine-learning, healthcare

---

Tôi nhìn thấy chữ **validated** trước khi nhìn thấy bảng số.

Tuấn đã đặt nó ở giữa slide, màu xanh đậm, ngay trên một ảnh chụp màn hình giả lập của ASCLEPIUS. Bên dưới là các cột metric từ một cohort hồi cứu dùng cho buổi rehearsal. Linh ngồi bên cạnh, tay vẫn đặt trên bàn phím. Cô không tỏ vẻ tự hào cũng không lo lắng; chỉ có một cửa sổ terminal mở và một dòng chú thích nhỏ: `synthetic / protocol draft`.

“Slide này gửi khách hàng chiều nay được không?” Tuấn hỏi.

Lan kéo ghế lại gần màn hình. “Validated cho ai?”

Tuấn chớp mắt. “Cho mô hình.”

“Mô hình không phải người sử dụng,” Lan nói. “Đối chiếu với chuẩn nào? Trong khung thời gian nào? Và sau điểm quyết định nào thì output được phép thay đổi hành động?”

Tôi viết ba câu đó lên bảng. Chúng không làm bảng điểm biến mất. Chúng làm cho bảng điểm trở về đúng kích thước của nó.



![Population, exposure, outcome, time, contrast và analysis.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/030b5004-628a-4355-9007-2cb4e154c542.png)

*Hình 38. Các thành phần của estimand.*

## Một con số trả lời đúng câu hỏi nào?

Linh mở cohort rehearsal. Cô đã cố định một tập bản ghi tổng hợp, một nhãn nhị phân và một score trong khoảng từ 0 đến 1. Với một score $p_i$ và outcome $y_i\in\{0,1\}$, Brier score được định nghĩa là

$$
\mathrm{BS}=\frac{1}{n}\sum_{i=1}^{n}(p_i-y_i)^2.
$$

Nó đo sai số bình phương của xác suất dự đoán. Nếu mô hình nói $0{,}8$ và outcome là $1$, phần đóng góp là $(0{,}8-1)^2=0{,}04$; nếu nói $0{,}8$ nhưng outcome là $0$, phần đóng góp là $0{,}64$. Nhưng một giá trị Brier không tự nói cho ta biết threshold nào được dùng, outcome có trưởng thành chưa, hay bác sĩ sẽ làm gì với score.

Calibration hỏi một câu khác: trong nhóm mà mô hình dự đoán khoảng $0{,}8$, tần suất outcome có gần $0{,}8$ không? Với các bin $b$, một minh họa thường dùng là

$$
\mathrm{ECE}=\sum_b\frac{n_b}{n}\left|\overline{p}_b-\overline{y}_b\right|,
$$

trong đó $n_b$ là số mẫu trong bin, $\overline{p}_b$ là score trung bình và $\overline{y}_b$ là tỷ lệ outcome. Cả ba đại lượng đều phụ thuộc cohort, horizon, reference standard và label maturity. Calibration không đồng nghĩa với discrimination; một mô hình có thể xếp hạng tốt nhưng xác suất không đáng tin, hoặc có xác suất được hiệu chỉnh trong một quần thể nhưng không còn phù hợp sau khi workflow thay đổi. (Nguồn 372; 377)

Trong fixture tổng hợp của phòng lab, 120 ca được tạo với seed 3801. Nó cho Brier score mô phỏng là 0,220413 và ECE là 0,075941. Có 58 ca vượt ngưỡng minh họa 0,50; thời gian review trung bình được tạo ra là 61,103448 giây. Đây là số liệu **SIMULATED_SYNTHETIC** từ nhãn và thời gian review được phát minh, không phải đo lường trên người bệnh, nhân viên hay hệ thống thật. (Nguồn 378)

“Vậy có thể viết 0,075941 lên slide không?” Tuấn hỏi.

“Có,” Linh đáp, “nếu chú thích nói nó là fixture tổng hợp và câu hỏi là liệu output có được tính đúng không.”

Lan lắc đầu. “Không được để người đọc nghe thành ‘đã được hiệu chỉnh trong lâm sàng’.”

Tôi sửa tiêu đề thành: **Ví dụ mô phỏng cho protocol đánh giá tiền cứu**. Sau đó tôi gạch chữ “validated”.

## Khóa estimand trước khi nhìn thấy kết quả

Đánh giá tiền cứu bắt đầu trước khi thu thập kết quả. Nó phải khóa intended use: ai dùng hệ thống, trong bối cảnh nào, để quyết định việc gì, trên quần thể nào, ở thời điểm nào và trong horizon bao lâu. Cần ghi cả comparator, action, tiêu chí loại trừ, reference standard, cách xử lý nhãn không xác định và khi nào nhãn được coi là mature.

Ta có thể viết timeline cho từng record:

$$
\text{event}\rightarrow\text{available}\rightarrow\text{ingest}\rightarrow\text{prediction cutoff}\rightarrow\text{outcome horizon}\rightarrow\text{label maturity}.
$$

Một sự kiện xảy ra trước cutoff nhưng chỉ available sau cutoff vẫn không thể dùng như feature tại thời điểm dự đoán. Nếu random split đặt các bản ghi cùng một practice hoặc cùng một bệnh nhân ở cả train và test, con số có thể trông đẹp vì mô hình đã gặp dấu vết của tương lai hoặc của cùng môi trường. Temporal split, site split hay prospective validation không phải phép màu; chúng chỉ đặt ra điều kiện kiểm tra transport rõ ràng hơn.

Huy chỉ vào một trường dữ liệu trong rehearsal. “Timestamp event sớm hơn cutoff. Nhưng pipeline chỉ đẩy nó vào feature store sau cutoff.”

“Vậy đây là leakage?” Tuấn hỏi.

“Là một giả thuyết cần audit,” tôi nói. “Ta chưa có artifact audit để kết luận.”

Linh lập bảng gồm `event_time`, `available_time`, `ingest_time`, `cutoff_time`, `outcome_time` và `maturity_time`. Cô thêm các trạng thái `missing`, `not-collected`, `stale` và `denied` thành các cột riêng. Gộp chúng vào một giá trị null sẽ làm mất câu hỏi: dữ liệu không được thu thập, chưa tới nơi, đã cũ hay bị policy từ chối?

Protocol cũng cần định nghĩa uncertainty. Một point estimate không đủ để quyết định ở subgroup nhỏ hoặc vùng support thưa. Cần nêu denominator, khoảng bất định thích hợp, sự thiếu hụt follow-up, label delay, competing event và chính sách khi có nhiều lần xem kết quả hoặc nhiều subgroup. Đây là thiết kế kiểm tra được đề xuất, chưa phải kết quả của ASCLEPIUS. (Nguồn 372; 373; 377)

## Từ hiệu năng mô hình đến hiệu năng của con người

Lan không tranh luận với Brier score. Cô mở mock UI và diễn lại task.

“Nhận input. Mở context. Xem score và uncertainty. Tìm nguồn để xác minh. Quyết định. Ghi nhận hoặc escalate.” Cô đếm trên ngón tay. “Nếu output không đổi accuracy nhưng buộc người dùng mở thêm màn hình, success metric thuộc về ai?”

Workflow là một chuỗi hành động, không phải khoảng trống giữa prediction và outcome. Một evaluation có thể ghi time-on-task, interruption, queue, override, disagreement, omission, workload, near miss và safety event. Mỗi outcome phải có denominator, observation window, người sở hữu và quy tắc dừng. “Thời gian review trung bình” không có nghĩa nếu không biết ca nào được tính, ai review, có practice effect không, và thời gian thêm đó có làm chậm quyết định quan trọng không.

Silent evaluation có thể kiểm tra plumbing, coverage, latency, abstention và khả năng tạo nhãn trong tương lai khi output không tác động workflow. Nó không tự đo clinical utility, safety, human interaction hay patient benefit. (Nguồn 374; 377) Một usability study quan sát khả năng dùng giao diện. Một diagnostic accuracy study so sánh prediction với reference standard. Một prospective clinical evaluation xem hệ thống hoạt động trong bối cảnh lâm sàng. Impact study đặt câu hỏi rộng hơn về hành động, outcome và harm. Không được gọi một loại nghiên cứu bằng tên của loại khác.

Lan chỉ vào nút abstain trong mock UI. Nó nằm dưới vùng phải cuộn.

“Một người dùng có thể thấy score trước, rồi bỏ qua cảnh báo bất định,” cô nói. “Đó là vấn đề human factors. Nhưng nếu chưa có người dùng thật trong một protocol được phép, ta chỉ có một giả thuyết về giao diện.”

Đó là lý do DECIDE-AI hữu ích cho câu hỏi về mô tả hệ thống, workflow, human factors, safety, performance, errors và implementation; nó là reporting guideline cho đánh giá lâm sàng giai đoạn đầu, không phải giấy phép triển khai. (Nguồn 374)

## Checklist không phải bằng chứng

Tuấn đổi câu hỏi: “Nếu chúng ta điền đủ checklist thì đã có evidence chưa?”

“Có evidence về việc ta đã mô tả thiết kế đến đâu,” tôi nói. “Chưa có evidence rằng thiết kế đó đúng hoặc an toàn.”

TRIPOD+AI giúp buộc người viết mô tả intended purpose, participants, data source, outcome, predictors, missing data, validation, calibration, subgroup và vật liệu tái lập. PROBAST+AI đặt câu hỏi về risk of bias và applicability qua participants, predictors, outcome và analysis. CLAIM 2024 phù hợp hơn khi phạm vi là AI hình ảnh, với data partition, reference standard, preprocessing, evaluation và uncertainty. Các khung này làm cho thiếu sót dễ nhìn thấy; chúng không tạo ra clinical endpoint, không sửa reference standard yếu và không biến retrospective benchmark thành prospective validation. (Nguồn 372; 373; 375)

Một ma trận giúp giữ ranh giới:

| Claim muốn nói | Bằng chứng cần có | Trạng thái ASCLEPIUS |
|---|---|---|
| Mô hình xếp hạng trên cohort đã chọn | cutoff, nhãn, comparator, uncertainty | chỉ là benchmark rehearsal |
| Xác suất được calibration | outcome mature, horizon, cohort và support | chưa có clinical result |
| Người dùng làm việc an toàn hơn | protocol human factors, hành động và safety endpoint | chưa chạy |
| Có lợi ích cho bệnh nhân | prospective design phù hợp và endpoint lâm sàng | chưa có |
| Có thể tái lập | manifest, code, model, split, preprocessing và artifact | đang soạn protocol |

Reporting completeness là điều kiện để đọc một nghiên cứu; nó không phải kết luận của nghiên cứu. PROBAST+AI cũng là một appraisal về bias và applicability, không phải bộ máy cấp approval. CLAIM chỉ nên được dùng khi use case hình ảnh nằm trong phạm vi. CONSORT-AI chỉ có ý nghĩa nếu ASCLEPIUS đạt đến một thử nghiệm lâm sàng phù hợp, không phải cho fixture silent tổng hợp. (Nguồn 376)

## Reproducibility packet và phép kiểm có thể bác bỏ giả thuyết

Linh viết danh sách packet: cohort query, split manifest, preprocessing, model digest, feature availability cutoff, label definition và version, random seed, code, container, hardware, software, exclusions, deviations, metric definitions và hash của artifact. Một người khác phải biết con số đến từ cohort nào và vì sao từng bản ghi bị loại. Nhưng tái chạy được code không chứng minh nhãn là thật, reference standard là đúng hay clinical validity tồn tại.

Tôi chia các giả thuyết thành sáu phép kiểm:

1. Khóa protocol và estimand trước khi xem outcome.
2. Audit temporal availability để phát hiện leakage và nhãn chưa trưởng thành.
3. Phân tích retrospective với discrimination, calibration, support, missingness, subgroup và uncertainty theo comparator đã định trước.
4. Audit reference standard, adjudication, verification bias và spectrum.
5. Thiết kế silent evaluation hoặc human-factors study chỉ sau khi có authorization, purpose, retention và reviewer capacity.
6. Đóng gói reproducibility manifest và điều kiện stop trước khi diễn giải.

Tất cả là **đề xuất, chưa chạy**. Không có phép kiểm nào trong danh sách tạo ra kết quả clinical cho phần này. Một nghiên cứu tiền cứu cần ghi enrollment, missingness, label maturity, follow-up, deviations, analysis population và stopping rules trước khi nhìn outcome. Nếu tìm subgroup sau khi thấy kết quả, ta cần chính sách multiplicity và cách báo cáo minh bạch; nếu không, câu chuyện về subgroup rất dễ biến thành hậu kiểm chọn lọc.

Nam hỏi về rollback. Tôi nhắc lại điều đã thống nhất từ phần 37: một rollback tương thích phải gắn model, code hoặc image, runtime, preprocessing, feature schema và cutoff, calibration hoặc threshold, policy gateway, cache và consumer contract. Một cảnh báo thống kê không tự là hard stop. Một bundle/schema/unit mismatch đã được xác minh, input bị cấm nhưng chưa bị chặn, hoặc boundary safety/privacy bị phá vỡ có thể cần hold theo quyền hạn đã định trước. Đây là governance proposal của dự án, không phải luật lâm sàng phổ quát. (Nguồn 377)

Phương thêm một dòng vào packet: “Không thu raw payload nếu aggregate đủ cho mục đích.” Cô muốn biết trước ai được đọc, giữ bao lâu, và audit trail ghi gì. Một điều tra tốt cần provenance; một hệ thống có trách nhiệm lại phải giới hạn provenance theo consent, purpose và minimum necessary. Hai yêu cầu đó không tự hòa giải. Chúng phải được thiết kế cùng nhau.

## Slide được sửa

Tuấn nhìn khoảng trống trên slide.

“Nếu không được viết validated, tôi viết gì?”

Tôi trả lời: “Retrospective benchmark under protocol review.”

Linh thêm chú thích về fixture tổng hợp. Lan thêm intended use, reference standard, horizon và hold authority vào phần còn thiếu. Nam ghi owner cho latency và queue. Phương ghi điều kiện authorization. Huy giữ timeline availability. Không ai tuyên bố mô hình tốt hay xấu hơn sau cuộc họp; họ chỉ làm cho câu tuyên bố hẹp lại đúng bằng evidence đang có.

Milestone của ASCLEPIUS đổi từ “benchmark pass” thành **evidence protocol review**. Packet gửi architecture review tiếp theo sẽ gồm claim-to-evidence matrix, temporal audit plan, subgroup và workflow plan, reproducibility manifest, compatible release identity, owner và stop conditions. Chưa có launch, shadow thành công, recalibration, clinical approval, deployment hay rollback.

Trước khi đóng laptop, tôi để lại hai dòng trong biên bản, không sửa chữ nào:

`SUMMARY-17: disputed / unresolved / hold`  
`I001: unresolved`

Đánh giá trước khi tin không phải là tìm một con số đủ lớn để kết thúc cuộc họp. Nó là đặt đúng câu hỏi trước khi con số được phép làm thay đổi hành động. (Nguồn 377)

## Ví dụ làm việc: khoá estimand trước khi đọc kết quả

| Thành phần estimand | Câu hỏi phải chốt trước | Ví dụ cách viết trong protocol |
|---|---|---|
| Population | Đánh giá trên ai? | Người lớn nhập khoa nội, loại trừ hồ sơ thiếu mốc thời gian |
| Treatment/exposure | Can thiệp là gì, so với gì? | Cảnh báo của hệ thống so với không cảnh báo |
| Outcome | Kết quả đo bằng định nghĩa nào? | Sự kiện trong horizon đã định nghĩa, có chuẩn tham chiếu |
| Time + contrast | Khung thời gian và phép so sánh? | Chênh lệch tỉ lệ sự kiện trong 24 giờ |
| Analysis | Ước lượng nào, tập nào, thiếu dữ liệu xử lý sao? | Intent-to-treat theo lần cảnh báo đầu tiên |

## Tài liệu tham khảo

- **[372]** https://doi.org/10.1136/bmj-2023-078378; https://www.bmj.com/content/385/bmj-2023-078378 TRIPOD+AI statement (BMJ 2024;385:e078378): reporting guidance for clinical prediction models; reporting completeness does not establish validity, utility or safety. (nguồn).
- **[373]** https://doi.org/10.1136/bmj-2024-082505; https://www.probast.org/ PROBAST+AI (BMJ 2025;388:e082505): risk-of-bias and applicability appraisal across participants, predictors, outcomes and analysis; not prospective evidence or approval. (nguồn).
- **[374]** https://doi.org/10.1038/s41591-022-01772-9; https://www.nature.com/articles/s41591-022-01772-9 DECIDE-AI (Nature Medicine 2022;28:924–933): early-stage clinical evaluation reporting guidance including human factors, safety, performance and implementation; not deployment authorization. (nguồn).
- **[375]** https://doi.org/10.1148/ryai.240300; https://pmc.ncbi.nlm.nih.gov/articles/PMC11304031/ CLAIM 2024 Update (Radiology: Artificial Intelligence 2024;6(4):e240300): medical-imaging AI reporting checklist; completeness does not establish diagnostic accuracy or patient benefit. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Thông tin cũ ghi sai tạp chí và mã bài; CLAIM 2024 Update đăng ở Radiology: Artificial Intelligence 2024;6(4):e240300.*
- **[376]** https://doi.org/10.1038/s41591-020-1034-x CONSORT-AI extension (Nature Medicine 2020;26:1364–1374): reporting guidance for clinical trial reports involving AI interventions; applies only to a suitable clinical trial. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): DOI cũ không tồn tại; DOI đúng của CONSORT-AI đã được đối chiếu với trang Nature Medicine.*
- **[377]** Design inference: retrospective benchmark performance, reporting completeness, bias appraisal and prospective clinical utility are separate evidence questions; ASCLEPIUS has no prospective clinical result. (suy luận).
- **[378]** Deterministic synthetic silent-evaluation illustration, seed 3801, n=120; SHA-256 0ffd094bcb74a5cd11f7a5039ffea93724f2f9736f48e9b57668a47c5ca3311c. Invented outcomes and review times; not clinical, safety, utility or deployment evidence. (mô phỏng).
