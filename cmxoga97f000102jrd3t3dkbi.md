---
title: "Chương 10. Ngưỡng của một cuộc gọi"
datePublished: 2026-12-15T08:39:27.748Z
cuid: cmxoga97f000102jrd3t3dkbi
slug: ch-ng-10-ng-ng-c-a-m-t-cu-c-g-i
tags: artificial-intelligence, machine-learning, healthcare

---

Minh nhắn vào nhóm lúc 8 giờ 17 phút: “Threshold 0.4 thắng.”

Tôi đọc câu ấy hai lần. Trên màn hình bên cạnh, một cửa sổ queue giả lập nhấp nháy mười thẻ cảnh báo. Một thẻ không có score đứng ngoài hàng như một người chưa được gọi tên.

“Thắng cái gì?” Lan hỏi từ phía cửa.

Minh quay lại. “Net benefit cao hơn ở vùng mình quan tâm. Em lọc 0.2, 0.4, 0.6, 0.8. 0.4 là điểm hợp lý nhất.”

Tuấn nhìn mười thẻ. “Nếu đây là một khoa trực, ai đọc thẻ thứ mười?”

“Điều dưỡng trực,” Minh đáp, chậm hơn. “Hoặc người được phân công.”

“Người nào?” Lan hỏi.

Câu hỏi làm bảng thiếu một cột. Sau phần trước, chúng tôi biết một score xếp hạng tốt chưa chắc là xác suất đáng tin. Bây giờ Minh đang cố biến một xác suất thành một cuộc gọi, nhưng giữa hai việc ấy còn cả một hành lang: ngưỡng, hành động, người chịu trách nhiệm, thời gian, tác hại và quyền được dừng lại. (Nguồn 79; 80)

Sơn trong tôi muốn chỉ vào đường cong và sửa chữ “thắng”. Nhưng tôi biết đó sẽ là cách nhanh nhất để biến workshop thành bài giảng. Tôi kéo ghế bên cạnh Minh.

“Ta coi đây là anomaly,” tôi nói. “Không phải kết luận. Hãy truy từ score đến queue.”

Linh bước vào với tập giấy có bốn chữ trên bìa: population, outcome, horizon, support. Lan đặt cốc nước xuống. Tuấn khóa cửa phòng họp. Không ai nói “launch”.


![Trái: net benefit của mô hình, của chiến lược can thiệp cho tất cả và của chiến lược không can thiệp ai theo ngưỡng xác suất từ 0,02 đến 0,60. Mô hình vượt can thiệp cho tất cả khi ngưỡng cao hơn vài phần trăm. Phải: chênh lệch net benefit giữa mô hình và chiến lược đơn giản nhất ở mỗi ngưỡng.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/893ddebb-c285-44a7-8b32-5216bafa38da.png)

*Hình 10. Decision curve từ mô hình logistic trên dữ liệu tổng hợp: net benefit đổi dương tính giả thành đơn vị ca đúng theo ngưỡng pₜ, và chỉ ra khoảng ngưỡng mà mô hình có ích hơn việc can thiệp cho tất cả hoặc không ai. Ngưỡng là quyết định lâm sàng; hình không chọn giúp.*

## Một đường cong không tự biết phải làm gì

Tôi viết lên bảng:

score → calibration → threshold → action → owner → feedback

“Phần trước ta dừng ở calibration,” tôi nói. “Calibration giúp ta hỏi score có gần tần suất outcome trong population và horizon đã định nghĩa không. Nhưng dù score được hiệu chỉnh tốt, nó vẫn không tự quyết định nên làm gì. Decision curve analysis, hay DCA, đặt câu hỏi về hậu quả của các quyết định ở những ngưỡng khác nhau.” (Nguồn 79; 80)

Lan khoanh chữ hậu quả. “Không phải cách chọn threshold tối ưu?”

“Không nếu ta chưa khóa action và trọng số lợi ích–tác hại. DCA là phép so sánh có điều kiện. Nó không thay Lan phê duyệt intended use, không tạo utility từ dữ liệu thiếu, và không biến đường cong hồi cứu thành bằng chứng triển khai.” (Nguồn 79; 80; 86)

DCA thường được trình bày bằng net benefit:

NB(p_t) = TP/N − (FP/N) × p_t/(1 − p_t)

TP là số trường hợp được dự đoán dương và outcome thật sự xảy ra; FP là số trường hợp được dự đoán dương nhưng outcome không xảy ra; N là số dòng đủ điều kiện; p_t là threshold probability, tức xác suất từ đó người ra quyết định chọn hành động. Tỷ số p_t/(1−p_t) là tỷ lệ trao đổi giả định: tại 0.20, một false positive được cân như 0.25 lần một true positive; tại 0.80, nó được cân như 4 lần. (Nguồn 79; 80)

Điểm quan trọng nằm trong chữ “giả định”. p_t không phải thuộc tính tự nhiên model phát hiện được. Nó mã hóa việc người ra quyết định đánh giá tác hại của hành động không cần thiết so với lợi ích của hành động đúng. Nếu hành động là gọi bác sĩ, harm có thể gồm gián đoạn, thời gian, cạnh tranh queue và kéo người khỏi việc khác. Nếu hành động là một can thiệp có rủi ro, harm khác hẳn. Cùng score và endpoint có thể cho đường cong khác khi action semantics hoặc trọng số thay đổi. (Nguồn 79; 80)

“Vậy 0.4 nghĩa là người bệnh có bốn mươi phần trăm nguy cơ?” Minh hỏi.

“Chỉ khi probability đã được định nghĩa và calibration phù hợp với population, outcome, horizon,” Linh nói. “Trong DCA, 0.4 còn là điểm trao đổi giả định. Hai nghĩa liên quan nhưng không đồng nhất.” (Nguồn 79; 80)

Tôi viết tiếp:

treat-none: NB = 0

treat-all: NB = prevalence − (1−prevalence) × p_t/(1−p_t)

“Treat-none” nghĩa là không ai nhận hành động đang xét. “Treat-all” nghĩa là mọi dòng đủ điều kiện đều nhận hành động ấy. Hai đường này là policy đối chứng, không phải model. Model chỉ đáng xem xét trong một vùng threshold nếu net benefit tốt hơn policy đối chứng dưới các giả định đã ghi.” (Nguồn 79; 80)

Lan không nhìn bảng. “Và nếu policy đối chứng đã có người chịu trách nhiệm, còn model chưa có?”

“Thì curve chưa đủ để đưa model vào workflow,” tôi nói. “Nó chỉ nói ta nên hỏi tiếp.”

Tôi quay lại bảng và thêm một dòng dưới pt: **action semantics**. Nếu hành động là “đưa vào danh sách để bác sĩ xem trong tám giờ”, TP không có cùng ý nghĩa với “gọi ngay trong năm phút”. Nếu outcome được đo ở ba mươi ngày nhưng review diễn ra trong ca hiện tại, khoảng thời gian giữa prediction và hành động phải được nói rõ. Nếu người dùng chỉ có quyền mở hồ sơ, còn quyền kê đơn thuộc người khác, “treat” trong công thức không nên bị đọc thành “đã điều trị”. (Nguồn 85)

Đây là lý do một đường cong có thể trông thuyết phục mà vẫn đặt sai câu hỏi. DCA cần một policy tương ứng với outcome và horizon; nếu chúng ta đổi hành động mà không đổi mô tả, cùng một TP có thể che những lợi ích và tổn hại hoàn toàn khác nhau. Lan gạch chân chữ review, rồi viết bên cạnh who, when, what next. (Nguồn 79; 80; 85; 86)

## Fixture không có bệnh nhân

Linh mở output lab phần 10 và đặt nhãn lớn: SYNTHETIC FIXTURE — NOT CLINICAL EVIDENCE. Script cục bộ phát minh 16 dòng, chia thành nhóm A/B và ca ngày/đêm. Mười bốn dòng có score; hai dòng score null được giữ lại để minh họa abstention. Không dòng nào là bệnh nhân, endpoint hay estimate của ASCLEPIUS. (Nguồn 89; 90)

“Ta tính đúng công thức, không kể câu chuyện lớn hơn dữ liệu,” Linh nói.

Ở p_t = 0.4, fixture có N = 14, TP = 5, FP = 5:

NB = 5/14 − (5/14) × 0.4/0.6

   = 0.3571429 − 0.2380952

   = 0.1190477 ≈ 0.119048

Trong cùng dòng scored, prevalence nhân tạo là 0.5:

NB_all = 0.5 − 0.5 × 0.4/0.6

       = 0.5 − 0.3333333

       ≈ 0.166667

Treat-none bằng 0. Vậy ở đúng fixture và threshold này, model có NB thấp hơn treat-all. (Nguồn 89; 90)

Minh ngả ra sau. “Nhưng ở 0.2 model là 0.392857, còn treat-all là 0.375.”

“Đúng. Ở 0.6, model là 0.071429, treat-all là -0.25, treat-none là 0. Ở 0.8, model là 0.142857, treat-none vẫn 0. Những con số đó kiểm tra arithmetic của fixture. Chúng không chọn 0.2 cho ASCLEPIUS, vì action, outcome, population, benefit–harm weights và support của ASCLEPIUS chưa khóa.” (Nguồn 89; 90)

Đó là khác biệt giữa phép tính chạy được và quyết định có thẩm quyền. Fixture cho thấy một đường có thể vượt policy đối chứng trong một khoảng threshold dưới assumptions của nó. Nó không ước lượng benefit thật, harm thật hay ngưỡng an toàn. (Nguồn 79; 80; 89; 90)

Linh chỉ mẫu số. “Score null không được nhét vào nhóm negative. Hai dòng bị loại khỏi N của DCA và đếm riêng: 2 trên 16, tức 12.5 phần trăm của fixture. Nhưng đây chỉ là bookkeeping. Ta chưa biết ai nhận handoff, trong bao lâu, và điều gì xảy ra nếu không có người nhận.” (Nguồn 89; 90)

Lan gật đầu. “Một hệ thống không được giấu việc nó không biết bằng cách ghi ‘no risk’.”

## Utility không nằm gọn trong một ô

Minh mở mock-up với các cột TP benefit, FP harm, FN harm và review minutes.

“Em thử utility có trọng số. Nếu false positive nặng gấp đôi thì threshold cao hơn có vẻ tốt.”

“Có vẻ,” Lan nhấn mạnh.

Tôi vẽ ma trận:

| Dự đoán / outcome | Outcome xảy ra | Outcome không xảy ra |
|---|---:|---:|
| Gọi review | lợi ích phát hiện sớm; chi phí review | gián đoạn, review không cần thiết, queue |
| Không gọi | bỏ sót hoặc trì hoãn | không tạo alert |
| Abstain/defer | chuyển sang quy trình khác | chuyển sang quy trình khác |

“DCA gộp nhiều thứ vào tỷ lệ trao đổi của threshold. Utility ledger có thể ghi lợi ích, harm, thời gian, độ trễ, escalation và abstain. Nhưng trọng số tự đặt chỉ là policy assumption, không phải utility lâm sàng đã đo.” (Nguồn 80; 86)

“Abstain có phải negative không?” Minh hỏi.

“Không. Nó là hành động khác,” Lan đáp. “Nếu thiếu dữ liệu, lineage hỏng hoặc support quá mỏng, hệ thống có thể chuyển cho người khác. Nhưng việc chuyển cũng có SLA, ownership và harm riêng.”

Tôi thêm:

không đủ điều kiện → abstain → handoff → acknowledged? → escalated?

Coverage là phần dòng đủ điều kiện để model phát score; nhưng coverage cao không tự tốt, coverage thấp không tự an toàn. Cần biết ai bị loại, vì sao, và gánh nặng được chuyển đến đâu. (Nguồn 86; 88)

Linh mở sensitivity: thay false-positive weight hoặc thêm alert cost 0.15 trên mỗi N làm utility giả định và thứ hạng operating point đổi. “Đây là minh họa policy-dependence, không phải chi phí một alert trong bệnh viện.” (Nguồn 89; 90)

Tuấn ghi candidate under specified assumptions, rồi gạch chữ optimal Minh đặt trong tiêu đề.

“Nếu bỏ chữ optimal, milestone còn gì?” anh hỏi.

“Protocol tốt hơn,” Linh nói. “Ta báo cáo assumptions, sensitivity, missingness, uncertainty và điều kiện dừng. Đó là tiến độ của bằng chứng.”

## Cảnh báo có trọng lượng

Minh nối một thẻ vào queue: encounter → alert → acknowledgement → review. Cậu thêm duplicate count, queue age và shift.

“Ở threshold 0.4, fixture có mười alert. Phân theo shift là tám ban ngày, hai ban đêm.”

“Capacity?” Tuấn hỏi.

“Chưa có.”

“Số người trực? Thẻ trùng? Thời gian đọc?”

“Chưa có.”

“Vậy đó là mười dòng output, không phải workload,” Lan nói.

Nghiên cứu về alert fatigue trong clinical decision support cho thấy workload, độ phức tạp và cảnh báo lặp lại cần được xem trong bối cảnh; không có giới hạn alert phổ quát. (Nguồn 84) Alert burden cần đo theo role, encounter, ca, queue, duplicate/cascade, acknowledgement, override, thời gian xử lý và missed/deferred review. (Nguồn 84; 86)

“Nếu giảm alert bằng cách tăng threshold, queue đẹp hơn,” Minh nói.

“Và false negative có thể tăng,” Linh đáp. “Không được tối ưu một số mà làm mất số khác.”

Tôi viết:

alert burden ≠ alert fatigue

ít alert hơn ≠ an toàn hơn

Muốn gọi cảnh báo hữu ích, ta cần biết nó đến đúng người không, có hành động nào sau đó, có bị trùng không, và nếu không xử lý thì hệ thống ghi nhận ra sao. Queue không có owner chỉ là danh sách đẹp. (Nguồn 84; 86)

Tuấn hỏi có thể đặt giới hạn mười alert mỗi ca không.

Lan lắc đầu. “Anh muốn một con số quản trị trước khi có quan sát. Hãy đặt câu hỏi: ca nào, vai trò nào, mức khẩn cấp nào, và điều gì xảy ra khi vượt capacity? Nếu vượt, model đổi threshold, routing hay abstain? Chưa thể chọn.”

## Fairness bắt đầu từ mẫu số

Linh chiếu bảng subgroup ở threshold 0.4. Trong fixture, nhóm A và B đều có 8 dòng eligible, mỗi nhóm một score null, nên mỗi nhóm scored_n = 7. A có 5 alert, B cũng 5; alert rate trên scored rows là 5/7 ≈ 0.714286. Nhưng confusion counts khác: A có TP=3, FP=2, TN=1, FN=1; B có TP=2, FP=3, TN=1, FN=1. Mỗi nhóm có 4 outcome dương trong 8 eligible. (Nguồn 89; 90)

“Nếu chỉ nhìn alert rate, ta sẽ nói parity,” Minh nói.

“Nếu chỉ nhìn một metric,” Linh đáp. “Một nhóm có thể có alert rate giống nhau nhưng false-positive burden, sensitivity, PPV, calibration, abstention hoặc queue delay khác nhau.”

Tôi viết:

eligible_n

scored_n

outcome_n

alert_n

“Mỗi tỷ lệ phải nói nó chia cho cái gì. Alert rate có thể chia cho eligible hoặc scored. Sensitivity chia trên outcome dương. PPV chia trên alert. Coverage chia trên eligible. Nếu score thiếu không phân bố ngẫu nhiên, chỉ nhìn scored rows có thể che rủi ro.” (Nguồn 82; 83; 85; 89)

Fairness trong healthcare không bắt đầu bằng metric đẹp; nó bắt đầu từ intended use, harm, label, proxy, missingness và cách tài nguyên được phân bổ. Một nghiên cứu về thuật toán quản lý sức khỏe cho thấy proxy healthcare spending có thể tạo chênh lệch khi nó không đo nhu cầu sức khỏe giống nhau giữa các nhóm; đổi sang thước đo nhu cầu phù hợp hơn làm thay đổi chênh lệch trong bối cảnh đó. Điều này không chứng minh ASCLEPIUS có cùng bias, nhưng nhắc ta kiểm tra label và proxy thay vì chỉ sửa threshold. (Nguồn 81)

“Có thể đòi calibration, PPV và error rate giống nhau cùng lúc không?” Tuấn hỏi.

“Không phải luôn,” Linh nói. “Khi base rate khác nhau, các tiêu chí fairness phổ biến có thể xung đột dưới điều kiện nhất định. Kết quả lý thuyết là cảnh báo về trade-off, không phải giấy miễn kiểm tra cho model.” (Nguồn 82; 83)

Lan chỉ màn hình. “Tôi cần biết ai được gọi, ai chờ, ai bị abstain, và ai gánh việc còn lại. ‘Công bằng’ không thể chỉ là hai tỷ lệ bằng nhau.”

Checklist của Linh thêm subgroup intersection, denominators, missing-score mechanism, support, uncertainty, base rate, severity và downstream action. Nếu subgroup quá ít support để ước lượng ổn định, kết luận đúng có thể là “chưa đủ evidence”, mở rộng thu thập hoặc không cho model hành động ở vùng đó; không phải điền một ô pass. (Nguồn 82; 83; 85)

## Mẫu số, base rate và đường cong dễ bị hiểu sai

Linh viết bốn mẫu số: eligible, scored, outcome và alert. Nếu 100 người eligible nhưng chỉ 80 người có score, alert rate trên 80 scored rows không thể đọc như tỷ lệ trên 100 người. Nếu label trưởng thành chỉ có ở 60 người, observed rate ấy cũng chưa là prevalence của toàn nhóm. Coverage, missingness và abstention phải được xem theo subgroup, ca, site và thời điểm. (Nguồn 85)

Tôi thêm vào decision contract: population/eligibility; outcome/reference standard/horizon; action/owner/SLA; harm; denominator/missingness/subgroup/uncertainty/stop rule. Nếu một ô trống, threshold sweep vẫn chạy được như phép toán, nhưng chưa là bằng chứng chọn operating point. (Nguồn 79; 80; 85; 86)

Calibration, prevalence, reference standard và action đều có thể làm đổi cách đọc curve. Treat-all đổi theo prevalence; TP/FN phụ thuộc reference standard; review danh sách, thông báo khẩn và defer có utility khác nhau dù confusion matrix giống nhau. DCA cung cấp khung so sánh consequences, không tự đặt clinical action. (Nguồn 79; 80)

Minh thêm action semantics, queue id, recipient role, timestamps và override reason vào harness. Một alert được acknowledge ngay và một alert nằm 45 phút trong queue đều chỉ là “một alert” trong tổng số, nhưng không cùng consequence; duplicate, thiếu escalation và ca thiếu người cần được đo theo context. (Nguồn 84; 86)

## Silent không có nghĩa là đã thử trên bệnh nhân

Tuấn muốn gọi bước kế tiếp là pilot. Lan sửa biên bản: candidate silent-mode evaluation.

“Silent mode tính và log output nhưng không hiển thị để thay đổi chăm sóc,” tôi nói. “Nó có thể giúp đo coverage, latency, dữ liệu thiếu, version lineage, process feasibility và cách output khớp workflow quan sát. Nó chưa cho bằng chứng benefit, outcome, safety impact hay utility của hành động mà hệ thống chưa được phép kích hoạt.” (Nguồn 86; 87; 88)

Linh vẽ hàng rào:

input đủ điều kiện → compute/log → no display → no action

                         ↓

                  label mature → analysis

Protocol prospective phải ghi intended use, eligibility, index time, outcome/horizon, version bất biến, input/output, human oversight, lỗi, privacy/access, monitoring, stop rule và analysis plan. DECIDE-AI, SPIRIT-AI và CONSORT-AI hỗ trợ mô tả; chúng không phải trial result, approval hay live care. (Nguồn 86; 87; 88)

Một silent run cần khóa version, eligibility, index time, feature availability, access control, privacy, timestamp, missing-input handling, latency, label maturation và analysis plan. Cần stop rule nếu output rò vào workflow, schema sai, lineage mất, latency nghẽn hệ thống hoặc dữ liệu vượt quyền dùng. Điều đó làm feasibility kiểm tra được, không biến silent mode thành clinical validation. **(Nguồn 86; 87; 88)**

Linh tách endpoint: feasibility gồm processing rate, latency, missing input, pipeline error, lineage và label maturity; clinical/workflow impact để riêng vì silent output không đổi hành vi. Nếu chuyển sang hiển thị, cần human oversight, training, monitoring, rollback và ghi nhận lỗi hoặc output unavailable. **(Nguồn 86; 87; 88)**

“Silent mode có đo alert burden không?” Minh hỏi.

“Chỉ đo được burden giả định hoặc process shadow. Nếu người thật không thấy alert, log count không phải workload quan sát.” (Nguồn 84; 86)

Linh chia prospective evaluation thành ba lớp trên giấy. Lớp thứ nhất là **data and execution**: dòng nào đủ điều kiện, input đến lúc nào, score có được tạo không, latency bao lâu, version nào chạy, missingness và abstention ra sao. Lớp thứ hai là **shadow workflow**: nếu alert được hiển thị trong tương lai, nó sẽ đi tới vai trò nào, có trùng với công việc hiện tại không, người dùng phải mở bao nhiêu màn hình, và escalation có owner không. Lớp thứ ba mới là **clinical consequence**: action có thay đổi không, outcome có trưởng thành đúng horizon không, benefit và harm được adjudicate thế nào. Silent mode chủ yếu cung cấp lớp thứ nhất và một phần quan sát chuẩn bị cho lớp thứ hai; không được lấy nó làm bằng chứng lớp thứ ba. (Nguồn 79; 80)

“Vậy prospective không chỉ là chạy cùng model trên dữ liệu mới?” Tuấn hỏi.

“Đúng,” tôi nói. “Nó là đóng băng protocol trước khi nhìn kết quả. Nếu ta thay threshold sau khi thấy queue, đổi label sau khi biết outcome, hoặc loại những ca khó mà không ghi lý do, ta đã thay câu hỏi. Protocol phải nêu population, index time, follow-up, xử lý censoring, missing score, subgroup, metrics, uncertainty, incident và stop rule trước.” (Nguồn 84; 86)

Lan thêm một ô vào sơ đồ: **human override**. Một người có thể bỏ qua alert vì nó không phù hợp, nhưng override không tự là failure; ngược lại, một alert được acknowledge chưa chắc đã dẫn tới review có chất lượng. Muốn hiểu workflow, cần giữ event sequence và lý do, không chỉ một cột nhị phân. (Nguồn 86; 87; 88)

Lan thêm: “Phải có stop rule trước khi bắt đầu. Nếu input sai, latency vượt giới hạn, hoặc output rơi ngoài support, ai dừng? Ai đọc incident? Ai bảo vệ dữ liệu?”

Phương không có mặt; chúng tôi không tự gán lời cho cô. Quyền truy cập, consent, audit trail và boundary dữ liệu vẫn cần owner review. (Nguồn 85; 86; 88)

Lan ký cạnh dòng no-display=true, rồi dừng bút. “Chữ ký này xác nhận ranh giới của protocol, không xác nhận model.”

“Chưa tác động chăm sóc” là thuộc tính của cách đánh giá, không phải bằng chứng output đúng; nó chỉ là điều kiện để học thêm mà không lén biến thí nghiệm thành can thiệp. **(Nguồn 86; 87; 88)**

## Quyết định duy nhất là chưa quyết định

Cuối buổi, bảng trắng đầy mũi tên và ô chưa điền. DCA có công thức. Fixture có output tái lập. Alert count có thể đếm. Subgroup table có denominator. Silent mode có boundary. Nhưng chưa có một ngưỡng được chọn.

Minh đổi dòng “0.4 thắng” thành: 0.4: candidate for analysis under fixture assumptions. Cậu không xóa con số; cậu đặt nó về đúng vị trí.

Lan đọc decision contract:

1. Chưa phê duyệt production model.
2. Chưa phê duyệt calibrator hoặc clinical probability.
3. Chưa phê duyệt threshold, alert policy hay action policy.
4. Không dùng synthetic output làm clinical, utility, workload hoặc fairness evidence.
5. Chỉ xem xét candidate silent-mode protocol sau khi khóa intended use, label, support, subgroup plan, ownership, stop rule và prospective analysis plan.

Mỗi dòng là claim về trạng thái dự án, không phải khẩu hiệu an toàn. (Nguồn 89; 90)

Tuấn hỏi phải báo cáo milestone thế nào. Tôi nói: “Báo rằng threshold không phải một con số đứng riêng. Nó là contract giữa probability, action, harm, workload, subgroup và owner. Deliverable tiếp theo là protocol để kiểm tra contract ấy, không phải winner.” (Nguồn 86; 87; 88)

Ngoài hành lang, Minh hỏi: “Vậy hôm nay em có làm đúng không?”

“Em làm đúng khi mang anomaly ra,” tôi nói. “Sai chỉ bắt đầu nếu em biến nó thành quyền gọi người.”

Huy chờ ở cuối hành lang. Anh không tham gia phần threshold; đó là chủ ý. Khi Tuấn vừa đóng biên bản, Huy đưa một yêu cầu hư cấu từ radiology: nhóm muốn mở rộng câu hỏi sang ảnh, bắt đầu bằng một thư mục DICOM được phép dùng.

“Có model ảnh rồi à?” Minh hỏi.

“Chưa,” Huy nói. “Tôi cần biết trước khi chạm dữ liệu: object nào, Study/Series nào, metadata acquisition và view nào, transfer syntax gì, provenance ra sao, de-identification ở đâu, và boundary read-only với PACS thế nào.”

Tôi nhìn lại bảng score → calibration → threshold → action → owner → feedback. Hình ảnh không phải lối tắt qua các cột ấy. Nó chỉ mở thêm nguồn input, với chuỗi provenance và những cách thất bại mới.

“Được,” tôi nói. “Phần tiếp theo bắt đầu từ object và metadata, không bắt đầu từ CNN.”

Huy ghi nhận handoff: radiology/DICOM — acquisition, Study/Series, pixel và metadata, transfer syntax, de-identification, provenance, read-only boundary. Không có image score, label, threshold hay deployment nào được giả định. (Nguồn 89; 90)

Chúng tôi rời phòng họp. Trên màn hình, thẻ cảnh báo thứ mười vẫn nằm trong queue giả lập, chưa được gán cho một con người nào. Lần đầu tiên trong buổi sáng, đó không còn là lỗi của bảng. Nó là câu hỏi mà hệ thống phải trả lời trước khi được phép gọi.

## Tài liệu tham khảo

- **[79]** Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. Medical Decision Making. 2006;26(6):565–574. Open-access full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC2577036/ (retrieved 2026-12-13). Checked abstract and pp. 565–568 for threshold probability/net benefit/treat-all/treat-none; pp. 568–572 for decision-curve construction; pp. 572–574 for interpretation and limitations. Primary methodological paper introducing DCA and net benefit based on clinical consequences. Supports threshold probability and policy comparisons; does not establish ASCLEPIUS utility, threshold, safety or clinical performance. (nguồn).
- **[80]** Vickers AJ, van Calster B, Steyerberg EW. Net benefit approaches to the evaluation of prediction models, molecular markers, and diagnostic tests. BMJ. 2016;352:i6. Open-access full text: https://www.bmj.com/content/352/bmj.i6 (retrieved 2026-12-13). Checked sections ‘Net benefit’, ‘Decision curves’ and ‘Extensions and limitations’, pp. 1–8. Open-access methodological review of net benefit and decision-curve approaches. Supports benefit–harm and strategy interpretation; not a prospective ASCLEPIUS evaluation and supplies no approved operating point. (nguồn).
- **[81]** Obermeyer Z, Powers B, Vogeli C, Mullainathan S. Dissecting racial bias in an algorithm used to manage the health of populations. Science. 2019;366(6464):447–453. Open-access author manuscript: https://escholarship.org/uc/item/6h92v832 and PDF https://escholarship.org/content/qt6h92v832/qt6h92v832.pdf (retrieved 2026-12-13). Checked abstract, Methods and Results on spending proxy, disparity and alternative need measure. Primary healthcare fairness study showing proxy/measurement bias in one population-management algorithm. Scope is the studied data/context; it does not prove a universal mechanism or ASCLEPIUS fairness status. (nguồn).
- **[82]** Chouldechova A. Fair prediction with disparate impact: a study of bias in recidivism prediction instruments. Big Data. 2017;5(2):153–163. Open-access preprint https://arxiv.org/abs/1610.07524; DOI https://doi.org/10.1089/big.2016.0047 (retrieved 2026-12-13). Checked §§2–4 and pp. 153–163 for predictive parity/error-rate parity and differing base rates. Formal fairness analysis of trade-offs among group calibration/predictive parity and error-rate criteria. Recidivism application, not healthcare; use only for the metric trade-off point. (nguồn).
- **[83]** Kleinberg J, Mullainathan S, Raghavan M. Inherent trade-offs in the fair determination of risk scores. arXiv:1609.05807 (2016). https://arxiv.org/abs/1609.05807 (retrieved 2026-12-13). Checked abstract and §3 theorem statements on calibration/error-rate balance under unequal base rates. Theoretical incompatibility result for commonly requested risk-score fairness conditions in some unequal-base-rate cases. Not healthcare validation and not a prescription for an ASCLEPIUS metric. (nguồn).
- **[84]** Ancker JS et al. Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system. BMC Medical Informatics and Decision Making. 2017;17:36. Open access: https://pmc.ncbi.nlm.nih.gov/articles/PMC5387195/ and https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-017-0430-8 (retrieved 2026-12-13). Checked Background, Methods, Results and Discussion, §§1–5. Primary workload/alert-fatigue study in a CDS setting. Supports measuring alert burden and context; no universal alert limit, causal claim for every role, or ASCLEPIUS workload evidence. (nguồn).
- **[85]** Algorithmic fairness in artificial intelligence for medicine and healthcare. Nature Biomedical Engineering. 2023. Open-access manuscript: https://pmc.ncbi.nlm.nih.gov/articles/PMC10632090/ (retrieved 2026-12-13). Checked sections on bias sources, fairness metrics and lifecycle/deployment. Healthcare-focused review framing fairness across data, objectives, evaluation and deployment. Not a prospective ASCLEPIUS audit and not evidence one metric is sufficient. (nguồn).
- **[86]** Vasey B et al. DECIDE-AI: new reporting guidelines to bridge the development-to-implementation gap in clinical artificial intelligence. Nature Medicine. 2022;28:924–933. Open-access author manuscript: https://ora.ox.ac.uk/objects/uuid:4878749e-831e-4962-abf9-5ce448b5620f/files/r3b591884t; DOI https://doi.org/10.1038/s41591-021-01229-5 (retrieved 2026-12-13). Checked items on early-stage evaluation, intended use, human factors, safety monitoring, performance and workflow. Reporting guideline for early-stage clinical evaluation of AI decision support. Supports prospective protocol/reporting requirements; not a trial result, validation or deployment authorization. (nguồn).
- **[87]** Cruz Rivera S et al. CONSORT-AI Extension. BMJ. 2020;370:m3164. Open access: https://pmc.ncbi.nlm.nih.gov/articles/PMC7490784/ and PDF https://www.bmj.com/content/370/bmj.m3164.full.pdf (retrieved 2026-12-13). Checked checklist items on AI input/output, version, human–AI interaction, errors and trial-arm use. CONSORT-AI reporting extension for completed trials involving AI interventions. Reporting guidance, not evidence of effectiveness or safety. (nguồn).
- **[88]** Cruz Rivera S et al. SPIRIT-AI Extension. BMJ. 2020;370:m3210. Open access: https://pmc.ncbi.nlm.nih.gov/articles/PMC7490785/ and PDF https://www.bmj.com/content/370/bmj.m3210.full.pdf (retrieved 2026-12-13). Checked checklist items on intended use, inputs/outputs, human oversight, training, erroneous/unavailable output and evaluation plans. Protocol-reporting extension for trials involving AI. Supports prospective protocol completeness; not a clinical result, clearance or proof silent mode is sufficient. (nguồn).
- **[89]** Stdout artifact from a deterministic repository-local CPython standard-library run of threshold_fixture.py. It observes implementation arithmetic on 16 invented rows: standard decision-curve net benefit versus treat-all/treat-none, utility and alert-cost sensitivity, subgroup bookkeeping, shift-level alert counts, and null-score abstention counts. It is not patient, cohort, clinical-performance, utility, safety, fairness or causal evidence. (quan sát cục bộ từ thí nghiệm).
- **[90]** The script invents all rows, scores, outcomes, subgroup labels, shifts, missing-score abstentions, thresholds, utility weights and alert costs. It defines an educational arithmetic fixture for DCA/treat-all/treat-none, burden sensitivity and denominators; no row represents a patient, clinical endpoint, ASCLEPIUS feature, staffing capacity, deployment event or healthcare performance estimate. (mô phỏng).
