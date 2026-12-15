---
title: "Chương 09. Hiệu chỉnh trước khi cảnh báo"
datePublished: 2026-12-15T08:39:23.021Z
cuid: cmxoga5lj000002jr299sdidw
slug: ch-ng-09-hi-u-ch-nh-tr-c-khi-c-nh-b-o
tags: artificial-intelligence, machine-learning, healthcare

---

Minh gửi bảng qua kênh chung lúc 8 giờ 12 phút sáng, kèm một câu ngắn: “Hai model gần như xếp cùng thứ tự.”

Tôi mở file trên màn hình phòng họp. Ở giữa bảng, một cột score dày những số 0.8. Minh đã tô vàng chúng, như thể màu sắc có thể biến một output thành lời hứa.

“Vậy các ca 0.8 có tần suất outcome là bao nhiêu?” Lan hỏi.

Minh quay sang cô. “Khoảng tám mươi phần trăm?”

“Tôi hỏi tần suất quan sát được,” Lan nói. “Cùng population, cùng endpoint, cùng horizon. Không phải điều con số làm ta liên tưởng.”

Căn phòng yên đi. Tuấn còn đang nhìn lịch demo trên điện thoại; Linh kéo ghế đến gần bảng trắng. Sau phần trước, chúng tôi đã giữ logistic, random forest và boosting ở vai trò candidate. Chưa có model winner, chưa có endpoint được Lan duyệt và cũng chưa có action policy. Bảng của Minh là một dấu hỏi mới, không phải câu trả lời.

Tôi viết hai dòng:

**Xếp hạng có đúng không?**

**Con số có mang nghĩa tần suất không?**

Hai câu nhìn gần nhau trên màn hình, nhưng chúng không phải một câu. **(Nguồn 72; 74)**


![Ba biểu đồ. Reliability diagram: điểm thô nằm xa đường chéo vì tự tin quá mức, điểm sau Platt và isotonic bám đường chéo hơn. Histogram: điểm thô dồn vào hai đầu. ECE giảm từ khoảng 0.139 xuống khoảng 0.012 sau Platt trong khi AUC gần như không đổi.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5c538ed4-74c2-4c81-855b-4afb8eee2c11.png)

*Hình 9. Điểm thô tự tin quá mức (ECE ≈ 0.139); Platt và isotonic học trên tập hiệu chỉnh rồi đánh giá trên tập test tách biệt (ECE ≈ 0.012 và 0.015). Dữ liệu tổng hợp; kích thước chấm tỉ lệ số hàng trong bin.*

## Một score biết xếp hàng chưa chắc biết đếm

Giả sử một hệ thống đặt người có nguy cơ cao lên đầu danh sách. Nếu người có outcome thường nằm trước người không có outcome, ta nói hệ thống có khả năng phân biệt hoặc ranking tốt hơn theo một thước đo nào đó. AUC là một cách tóm tắt khả năng xếp hạng theo các ngưỡng; nó không trả lời câu hỏi nhóm được gán 0.8 có xảy ra outcome với tần suất gần 0.8 hay không. **(Nguồn 72; 74)**

Calibration đặt câu hỏi khác: trong những dự đoán gần một giá trị p, tỷ lệ outcome quan sát được có gần p không? Đây là mệnh đề theo nhóm và theo bối cảnh. Nó cần population, reference standard, index time, horizon và quy tắc follow-up rõ ràng. Một cá nhân có score 0.8 không nhận được lời bảo đảm rằng outcome sẽ xảy ra; diễn giải hợp lý hơn là, nếu điều kiện thiết kế được giữ và nhóm đủ hỗ trợ, các dự đoán quanh 0.8 có tần suất trung bình gần 80%. **(Nguồn 72; 74)**

“Thế bảng này đang trả lời câu nào?” Lan hỏi.

“Ranking,” Minh nói, lần này chậm hơn. “Chưa phải probability.”

Linh mở comparison manifest. “Và trước khi hỏi calibration, ta còn phải khóa target, cửa sổ dự báo, thời điểm feature có mặt, cách xử lý censoring, split và prevalence convention. Nếu thay population hoặc horizon, cùng một số có thể mất nghĩa.” **(Nguồn 72; 74)**

Tuấn ngẩng lên. “Nói cách khác, milestone không thể là ‘đã có probability’.”

“Đúng,” tôi nói. “Milestone là một calibration evidence package. Sau đó mới có thể ngồi bàn threshold.”

Minh sửa tiêu đề notebook từ “Probability dashboard” thành “Raw-score comparison and calibration protocol”. Cậu thêm các trường model version, raw score, calibration method, calibration-set provenance và fit scope. Một thay đổi nhỏ trong manifest làm cả bảng bớt giống sản phẩm đã sẵn sàng.

## Reliability diagram: nhìn khoảng cách thay vì nhìn đường đẹp

Tôi vẽ một trục vuông. Trục ngang là mean predicted probability; trục dọc là observed event frequency. Đường chéo từ góc trái dưới lên góc phải trên là lý tưởng: nhóm dự đoán trung bình 0.2 có tỷ lệ outcome 0.2, nhóm 0.8 có tỷ lệ 0.8. Reliability diagram thường được tạo bằng cách chia các dự đoán thành bins, rồi đặt mỗi bin tại trung bình dự đoán và tần suất outcome của bin. **(Nguồn 73; 74)**

Minh hỏi: “Chia bao nhiêu bins?”

“Đó không phải chi tiết trang trí,” Linh đáp. “Bin quá rộng sẽ che hình dạng sai lệch. Bin quá hẹp thì mỗi điểm có quá ít quan sát. Phải báo cả quy tắc bin, count và độ bất định.”

Để thấy vấn đề, chúng tôi dùng một bảng **synthetic/illustrative** nhỏ, không phải ASCLEPIUS:

| Bin | Số dòng | Mean prediction | Observed frequency |
|---|---:|---:|---:|
| 0.0–0.2 | 10 | 0.10 | 0.30 |
| 0.4–0.6 | 12 | 0.54 | 0.50 |
| 0.8–1.0 | 8 | 0.94 | 0.625 |

Ở bin cuối, điểm nằm dưới đường chéo: dự đoán trung bình 0.94 nhưng observed frequency chỉ 0.625. Tuy vậy, tám dòng không cho phép ta kể câu chuyện chắc chắn về mọi ca có score cao. Một reliability diagram là mô tả có điều kiện, không phải giấy chứng nhận an toàn. **(Nguồn 72; 73; 74)**

Các summary như ECE lấy độ lệch calibration của từng bin rồi gộp theo trọng số; MCE chú ý độ lệch lớn nhất. Chúng hữu ích để so sánh trong một protocol, nhưng phụ thuộc binning và không thể thay thế đường cong, count, uncertainty hoặc inspection theo subgroup. Một scalar đẹp có thể che một bin rỗng, một bin có rất ít ca, hoặc hai sai lệch ngược chiều triệt tiêu nhau. **(Nguồn 73; 74)**

Lan khoanh bin 0.8–1.0. “Nếu tôi nhìn một con số 0.94 ở đây, tôi sẽ cần biết tám ca đó là ai trong thiết kế nghiên cứu, outcome được xác định thế nào và ai chịu trách nhiệm khi support biến mất. Đừng biến đường chéo thành quyền ra lệnh.”

Calibration cũng có thứ bậc. Calibration-in-the-large hỏi mức trung bình dự báo có khớp event rate tổng thể không; intercept là một cách mô tả sai lệch trung bình. Calibration slope hỏi mức độ cực đoan của dự báo: slope nhỏ hơn một thường gợi ý score quá cực đoan, còn slope lớn hơn một thường gợi ý score quá dè dặt. Một đường cong linh hoạt xem xét quan hệ giữa prediction và observed frequency mà không ép nó phải là đường thẳng. Strong calibration là yêu cầu mạnh hơn nữa, gần với việc xác suất đúng trong mọi cấu hình feature và thường khó kiểm chứng bằng dữ liệu hữu hạn. **(Nguồn 72)**

Intercept gần 0 và slope gần 1 vì thế chưa đủ để tuyên bố mọi vùng đều calibrated. Kích thước mẫu, số event, phân bố score và support trong từng vùng vẫn quyết định độ tin cậy của đường cong. Một gợi ý cỡ mẫu từ tài liệu phương pháp không phải ngưỡng phổ quát để phê duyệt ASCLEPIUS. **(Nguồn 72)**

## Brier score không phải một lời phán đơn

Tôi viết công thức lên bảng:

$$BS=\frac{1}{N}\sum_{i=1}^{N}(p_i-y_i)^2.$$

Ở đây, $N$ là số quan sát, $p_i$ là xác suất dự báo của dòng thứ $i$, còn $y_i\in\{0,1\}$ là outcome theo quy tắc đã khóa. Nếu dự báo 0.8 cho outcome 1, phần đóng góp là $(0.8-1)^2=0.04$. Nếu dự báo 0.8 cho outcome 0, phần đóng góp là $(0.8-0)^2=0.64$. Brier càng nhỏ thì tổng sai số bình phương càng nhỏ trong cùng convention và cùng tập đánh giá. **(Nguồn 74)**

Murphy-style decomposition thường viết:

$$BS\approx Reliability-Resolution+Uncertainty.$$

Reliability đo độ lệch giữa prediction trung bình và frequency trung bình trong các nhóm; resolution đo các nhóm tách khỏi event rate chung đến đâu; uncertainty là $\bar y(1-\bar y)$, phụ thuộc base rate. Dấu “xấp xỉ” ở đây có chủ ý: khi tính bằng bins, identity phụ thuộc cách nhóm và Brier thực tế vẫn giữ biến thiên của từng prediction bên trong bin. **(Nguồn 74; 75)**

Linh cầm bút. “Đừng gọi mọi dòng trong decomposition là một định nghĩa duy nhất. Ta phải ghi convention.”

Trong fixture local, convention được khóa rõ: năm equal-width bins trên [0,1];

$$Reliability=\sum_b\frac{n_b}{N}(\bar p_b-\bar y_b)^2,$$

$$Resolution=\sum_b\frac{n_b}{N}(\bar y_b-\bar y)^2,$$

$$Uncertainty=\bar y(1-\bar y).$$

Đây là **decomposition synthetic theo equal-width binning**, không phải một chân lý tự do khỏi estimator. **(Nguồn 78)**

### Một phép tính có thể kiểm tra bằng tay

Để không nhầm công thức với kết quả lâm sàng, hãy lấy bốn dòng **synthetic**:

| i | $p_i$ | $y_i$ | $(p_i-y_i)^2$ |
|---:|---:|---:|---:|
| 1 | 0.20 | 0 | 0.04 |
| 2 | 0.30 | 1 | 0.49 |
| 3 | 0.70 | 1 | 0.09 |
| 4 | 0.80 | 0 | 0.64 |

Tổng là 1.26, nên $BS=1.26/4=0.315$. Event rate là $\bar y=0.5$, vì vậy uncertainty bằng $0.5(1-0.5)=0.25$. Nếu gom hai dòng đầu vào bin thấp và hai dòng sau vào bin cao, mean prediction của hai bin lần lượt là 0.25 và 0.75; observed frequency lần lượt là 0.5 và 0.5. Reliability bằng

$$\frac{2}{4}(0.25-0.5)^2+\frac{2}{4}(0.75-0.5)^2=0.0625,$$

resolution bằng 0 vì cả hai bin có frequency đúng bằng event rate chung. Với convention này, $Reliability-Resolution+Uncertainty=0.3125$, không đúng bằng Brier 0.315. Phần chênh 0.0025 là residual do bên trong bin các prediction không đồng nhất. **(Nguồn 78)**

Chênh lệch nhỏ ấy là bài học, không phải lỗi cần giấu. Nếu dùng một decomposition binned để kết luận calibration, report phải ghi bin rule và residual. Một Brier thấp hơn có thể đến từ resolution cao hơn, uncertainty khác đi hoặc trade-off giữa các thành phần; không thể đọc một số đơn độc như “calibration tốt hơn” hay “đủ an toàn để đặt threshold”. **(Nguồn 74; 75)**

## E115: phòng thí nghiệm nhỏ, giới hạn lớn

Sau khi khóa bảng trắng, Minh chạy fixture của chương. Đây là một phép chạy cục bộ deterministic, chỉ dùng standard library. Script tạo 120 dòng được phát minh, chia thành bốn cửa sổ, mỗi cửa sổ 30 dòng. Cửa sổ 1–2 là calibration set, cửa sổ 3 là evaluation, cửa sổ 4 là drift check. Không dòng nào là bệnh nhân hay cohort ASCLEPIUS. **(Nguồn 77)**

E115 ghi nhận output JSON từ lần chạy thực tế; E116 mô tả dữ liệu, nhãn, raw-score rule, drift bonus và implementation giáo dục được phát minh trong fixture. Vì vậy các số sau chỉ chứng minh hành vi của một chương trình local trên input synthetic, không chứng minh lý thuyết healthcare hay hiệu năng của ASCLEPIUS. **(Nguồn 77; 78)**

Trên cửa sổ evaluation synthetic, raw score có AUC 0.7723 và Brier 0.2127. Platt/sigmoid có cùng AUC 0.7723 nhưng Brier 0.1972. Isotonic cho AUC 0.6853 và Brier 0.2633. Reliability bins của raw score dao động: bin 0.4–0.6 có mean prediction khoảng 0.485 nhưng observed frequency 0; bin 0.8–1.0 có mean khoảng 0.922 và frequency 0.7. Đó là những quan sát của fixture, không phải bảng kết quả model thật. **(Nguồn 77)**

Tại sao Platt giữ AUC trong lần chạy này? Vì nó dùng ánh xạ sigmoid đơn điệu. Nếu $z$ là raw logit, calibrator có dạng:

$$q=\sigma(az+b)=\frac{1}{1+e^{-(az+b)}}.$$

Khi $a>0$, thứ tự của các $z$ được giữ. Nhưng “giữ thứ tự” không có nghĩa mapping sẽ có cùng Brier ở mọi population; nó chỉ nói mục tiêu của mapping là đổi scale xác suất, không phải sắp lại danh sách. **(Nguồn 73; 74)**

Isotonic cũng học một mapping đơn điệu nhưng dạng piecewise-constant. Nó sắp các raw score, gán các giá trị outcome, rồi gộp các block vi phạm điều kiện không giảm bằng pooled-adjacent-violators. Hình dung kết quả như một cầu thang: linh hoạt hơn sigmoid khi biến dạng calibration không theo một chữ S đẹp, nhưng có thể tạo bậc lớn và overfit nếu calibration support nhỏ. **(Nguồn 73; 74)**

Kết quả isotonic trong fixture kém hơn Platt không phải bằng chứng Platt luôn thắng. Nó chỉ là một lần chạy với 60 dòng fit, một pattern nhãn, một cách chia và một holdout. Ngược lại, isotonic giữ thứ tự kém hơn raw trong output vì các giá trị trùng nhau tạo ties; đó cũng là lý do phải report ranking sau mapping thay vì giả định mọi implementation sẽ bảo toàn AUC hoàn toàn. **(Nguồn 77; 78)**

## Calibration split: nơi một lỗi nhỏ biến thành ảo giác lớn

“Nếu model đã fit xong,” Minh hỏi, “ta lấy prediction rồi fit calibrator trên toàn bộ data được không?”

“Không nếu cùng data đó còn được dùng để báo cáo như test,” Linh nói. “Calibrator sẽ học từ chính những sai lệch mà ta dùng để đánh giá nó.”

Pipeline tối thiểu cần tách vai trò: training data fit model; calibration data fit tham số Platt hoặc isotonic; untouched evaluation/test data đánh giá model và calibrator; temporal hoặc site holdout hỏi khả năng duy trì ý nghĩa ngoài cửa sổ đã dùng. Cross-validation có thể tạo prediction ngoài-fold cho bước calibration, nhưng không xóa nhu cầu ghi rõ fold, fit scope, model version và dữ liệu nào đã được nhìn thấy. **(Nguồn 74)**

E115 kiểm tra đúng một điều hẹp: calibrator chỉ fit trên cửa sổ 1–2, không fit trên cửa sổ 3–4. Field calibration_not_fit_on_evaluation_or_drift là true. Điều đó làm artifact tái lập được, nhưng không biến 60 dòng synthetic thành đủ cỡ mẫu, không xác nhận endpoint, không xử lý censoring, không có subgroup và không tạo ra clinical utility. **(Nguồn 77; 78)**

Linh thêm vào harness một manifest bắt buộc: raw_score, calibrated_score, model hash, calibrator hash, calibration rows, split rule, bin convention, count mỗi bin, event rate, intercept, slope và uncertainty. Nếu thiếu một trường, report phải nói “chưa đủ evidence” thay vì để dashboard tự điền màu xanh.

Lan đồng ý, nhưng gõ thêm một dòng: action_policy = not approved.

## Ranking, calibration và action là ba đường ray

Tôi vẽ một sơ đồ ba tầng. Tầng một là model output: score thô, logit hoặc probability theo quy ước của model. Tầng hai là calibration: một mapping được fit trên dữ liệu riêng để làm cho nghĩa tần suất của output phù hợp hơn với population và horizon cụ thể. Tầng ba là policy: ngưỡng gọi, xem lại, điều trị, trì hoãn hay abstain. Policy còn cần utility, workload, harm, human oversight và trách nhiệm. Calibration không tự sinh ra policy. **(Nguồn 72; 74)**

Một model có ranking tốt nhưng score quá cực đoan có thể cần recalibration. Một model có reliability diagram đẹp trong một cửa sổ vẫn có thể không hữu ích nếu action gây quá nhiều false alarm. Một Brier thấp có thể che subgroup calibration xấu. Vì vậy comparison report phải đặt ranking summary cạnh reliability, Brier, slope/intercept, support, subgroup và câu hỏi hành động — không dùng AUC để thay thế calibration, cũng không dùng calibration để thay thế utility. **(Nguồn 72; 74)**

Có thể hình dung calibration hierarchy như bốn câu hỏi nối tiếp nhau. Câu hỏi đầu tiên, calibration-in-the-large, chỉ hỏi toàn bộ mặt bằng: trung bình các dự báo có khớp tỷ lệ biến cố hay không? Một intercept lệch dương có thể nói rằng hệ thống đang dự báo cao hơn event rate chung. Câu hỏi thứ hai là slope: các score có bị kéo quá xa về 0 và 1 không? Slope nhỏ hơn 1 thường là dấu hiệu dự báo quá cực đoan, nhưng nó không cho biết sai lệch nằm ở đoạn nào của trục.

Câu hỏi thứ ba cần đường cong linh hoạt: ở mỗi vùng score, observed frequency đi theo hình dạng nào? Một đường cong chữ S, đường cong gãy hoặc một vùng bị đảo chiều có thể cho cùng một intercept và slope gần đẹp. Câu hỏi thứ tư — strong calibration — đòi hỏi tham vọng rất lớn: xác suất phải có nghĩa khi xét đến mọi cấu hình thông tin dùng để dự báo. Với dữ liệu hữu hạn, ta thường chỉ có thể kiểm tra những lát cắt được định trước, không thể dùng một biểu đồ để chứng minh điều kiện mạnh ấy. **(Nguồn 72)**

Vì vậy Linh thêm một cột “support” bên cạnh mọi metric. Support không chỉ là tổng số dòng. Nó là số dòng có outcome đã biết trong cửa sổ, số event và non-event, số ca theo site hoặc subgroup, cùng độ rộng của vùng score đang được diễn giải. Một bin có mean prediction 0.8 nhưng chỉ có ba dòng không mang cùng thông tin với một bin có hàng trăm dòng. Khi label trễ, mẫu số tạm thời còn có thể thay đổi; đường cong hôm nay không nên được đóng dấu là kết luận cuối cùng. **(Nguồn 72)**

“Nếu sau calibration, 0.8 gần 80% hơn,” Tuấn nói, “tôi có thể gọi đó là sẵn sàng demo không?”

“Demo giáo dục được,” Lan trả lời. “Demo lâm sàng thì còn thiếu intended use, threshold, workload, benefit-harm và đường lui. Một số đúng hơn không tự cấp quyền cho một workflow.”

## Drift: cùng score, nghĩa khác

Minh chuyển sang cửa sổ 4 trong output. Fixture giữ nguyên raw score và calibrator, nhưng thêm drift bonus vào luật nhãn synthetic. Event rate cửa sổ 3 là 0.4667; cửa sổ 4 là 0.7. Với Platt, Brier cửa sổ 3 là 0.1972 và cửa sổ 4 là 0.2004. Reliability bins cũng đổi: ở bin thấp 0.0–0.2, observed frequency từ 0 lên 0.4; ở bin cao 0.8–1.0, từ 0.6667 lên 1.0. Đây là hành vi của fixture invented, không phải drift đã xảy ra trong ASCLEPIUS. **(Nguồn 77; 78)**

Drift trong một hệ thống thật có nhiều hình dạng. Prevalence hoặc case mix thay đổi có thể làm calibration-in-the-large lệch. Cách đo, coding, thiết bị hoặc workflow thay đổi có thể làm phân bố feature và score đổi. Model drift có thể đến từ pipeline, version hoặc lỗi serving. Label/follow-up drift có thể chỉ là outcome đến muộn, reference standard đổi hoặc tỷ lệ missing tăng. Không nên gọi mọi thay đổi là “model hỏng”. **(Nguồn 72; 76)**

Nguồn phương pháp mô tả calibration drift như một vấn đề đã được nghiên cứu trong healthcare, và population shift có thể dẫn tới nhu cầu cập nhật intercept hoặc chiến lược updating. Điều đó không nói ASCLEPIUS đang drift, cũng không quyết định tần suất recalibration. **(Nguồn 72; 76)**

Linh đề xuất một bảng theo thời gian, site và subgroup: event rate, số prediction, số event, calibration-in-the-large/intercept, slope, reliability diagram, Brier khi đủ follow-up, và khoảng bất định. Nếu label của quý này chưa đến, ô đó phải ghi “chưa quan sát”, không ghi “calibrated”.

Nam cũng muốn phân biệt hai loại cảnh báo. Một cảnh báo chất lượng dữ liệu có thể xuất hiện khi missingness, timestamp, coding hoặc coverage lệch khỏi vùng đã kiểm chứng; nó không nên bị trộn với cảnh báo “model calibration giảm”. Một cảnh báo calibration cần biết outcome đã trưởng thành chưa, có đủ support chưa, và drift quan sát được có lặp lại qua các cửa sổ hay chỉ là dao động ngẫu nhiên. Chỉ sau khi những câu hỏi ấy được trả lời mới nên mở issue recalibration.

Linh ghi thêm một quy tắc: mọi monitoring snapshot phải lưu raw score và calibrated score cùng lúc. Nếu chỉ lưu xác suất sau mapping, ta không còn biết sự thay đổi đến từ model, calibrator hay population. Cũng phải lưu version của mapping; một dashboard đổi đường cong vì deploy calibrator mới mà không đổi tên version sẽ tạo ra lịch sử không thể audit. Những trường đó chưa phải action policy, nhưng chúng làm cho cuộc điều tra tương lai có điểm bắt đầu.

Recalibration vì thế chỉ là một candidate remediation. Có thể sửa intercept khi base rate đổi; có thể fit lại mapping; có thể điều tra label, feature availability, site hoặc serving trước khi chạm calibrator. Mỗi lựa chọn cần holdout, quyền phê duyệt và kế hoạch quay lui. **(Nguồn 72; 74; 76)**

## Bốn giả thuyết không bị ép thành một kết luận

Chúng tôi dựng lại bảng điều tra. **H1 — lệch scale:** rank tương tự, diagram lệch có hệ thống, calibrator cải thiện trên holdout chưa nhìn thấy. Khi ấy H1 được ủng hộ có điều kiện; calibrator phải được lưu như artifact riêng, không biến thành model mới.

**H2 — population hoặc prevalence shift:** random split trông ổn nhưng temporal/site holdout lệch. Khi ấy câu hỏi đầu tiên là population, horizon, measurement và base rate, không phải isotonic hay Platt “thắng”. **H3 — leakage hoặc thiếu support:** score cực đoan nhờ feature hậu index, label lỗi, duplicate hoặc bin quá nhỏ. Calibrator không sửa được nguyên nhân. **H4 — metric artifact:** Brier thay đổi vì resolution, uncertainty hoặc binning; đường cong đẹp vì vài điểm ít ca. Cần report convention và uncertainty trước khi diễn giải.

Linh gạch chân chữ **chưa đủ evidence**. Đó không phải câu né tránh; nó là kết quả đúng khi protocol chưa phân biệt được các giả thuyết. **(Nguồn 72; 73; 74)**

Tuấn mở lịch. “Tôi đặt threshold workshop với Lan vào thứ Năm. Agenda là calibration evidence, utility và workload assumptions, subgroup safeguards, abstention.”

“Không có launch,” Lan nói.

“Không có launch,” Tuấn xác nhận.

Minh nhìn lại cột 0.8. Lần này cậu không tô vàng. Cậu thêm ghi chú: “meaning conditional on population, horizon, reference standard and monitoring.”

Tôi đóng bảng comparison. Hai model vẫn có thể xếp gần cùng thứ tự. Một calibrator có thể làm con số dễ hiểu hơn trên một holdout cụ thể. Một cửa sổ sau có thể làm nghĩa của con số thay đổi. Chưa điều nào trong số đó trả lời câu hỏi Lan sẽ đặt ở buổi workshop: khi biết score đáng tin đến đâu, operating point nào — nếu có — đáng để clinical team review?

Đó là câu hỏi của phần tiếp theo. Không phải câu hỏi model nào thắng, mà là một con người có thể chịu được hành động nào, với bằng chứng nào, và hệ thống phải dừng ở đâu.

## Phòng thí nghiệm nhỏ: hiệu chỉnh một điểm số quá tự tin

Trong `labs/l03_calibration`, một điểm số tổng hợp có xếp hạng khá (AUC 0,748) nhưng quá tự tin: trên 3.000 hàng kiểm tra, các dự đoán dồn chủ yếu về đầu thấp (bin thấp nhất có 1.702 trong 4.000 hàng), và với bin dự đoán thấp nhất, xác suất trung bình dự đoán chỉ 0,026 trong khi tần suất quan sát được là 0,173. Sai số hiệu chỉnh kỳ vọng (ECE, 10 bin đều) là 0,139. Sau khi co lại logit bằng Platt scaling, ECE xuống 0,012; hồi quy đẳng hướng (isotonic) cho 0,015. AUC gần như không đổi (0,748 → 0,748 và 0,747), vì hiệu chỉnh đơn điệu giữ thứ tự xếp hạng; chênh lệch nhỏ còn lại đến từ việc gộp các điểm số khác nhau thành cùng một giá trị (chỉ còn 60 điểm số phân biệt), tạo ra các cặp hoà.

Hai việc này khác nhau: AUC hỏi “có xếp đúng thứ tự không”, còn hiệu chỉnh hỏi “con số 0,3 có nghĩa là khoảng ba trong mười không”. Một mô hình có thể tốt ở việc đầu và tệ ở việc sau. Bin dự đoán cao có ít hàng hơn nên đường hiệu chỉnh ở đó nhiễu hơn; hiệu chỉnh trên tập này không bảo đảm hiệu chỉnh ở một bệnh viện khác.

## Tài liệu tham khảo

- **[72]** Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. Calibration: the Achilles heel of predictive analytics. BMC Medicine. 2019;17:230. https://bmcmedicine.biomedcentral.com/articles/10.1186/s12916-019-1466-7 and https://pmc.ncbi.nlm.nih.gov/articles/PMC6515566/ (retrieved 2026-12-13), PDF pp. 1–5, 7. Open-access methodological perspective defining calibration-in-the-large/mean, weak, moderate and strong calibration, discussing calibration curves, sample-size caveats, external validation, updating and population shifts. It is not clinical evidence for ASCLEPIUS and does not establish a universal sample-size threshold or action policy. (nguồn).
- **[73]** Guo C, Pleiss G, Sun Y, Weinberger KQ. On Calibration of Modern Neural Networks. PMLR 70 (2017), pp. 1321–1330. https://proceedings.mlr.press/v70/guo17a.html and https://proceedings.mlr.press/v70/guo17a/guo17a.pdf (retrieved 2026-12-13), §§2, 4.1, 5. Open-access primary methodological paper defining reliability diagrams and binned ECE/MCE and describing histogram binning, isotonic regression and Platt scaling. Its experiments concern non-clinical datasets and do not validate ASCLEPIUS. (nguồn).
- **[74]** scikit-learn User Guide 1.16 Probability calibration, version 1.10.0 documentation, https://scikit-learn.org/stable/modules/calibration.html (retrieved 2026-12-13), §§1.16–1.16.2. Technical documentation cross-check for calibration curves/reliability diagrams, Brier/log-loss decomposition, independent calibration data, cross-validation, sigmoid/isotonic methods and the ranking-metric caveat. It is not clinical evidence or a deployment policy. (nguồn).
- **[75]** Murphy AH. A new vector partition of the probability score. Journal of Applied Meteorology. 1973;12(4):595–600. Publisher landing page https://journals.ametsoc.org/view/journals/apme/12/4/1520-0450_1973_012_0595_anvpot_2_0_co_2.xml (retrieved 2026-12-13); decomposition cross-checked in E110. Foundational source associated with the Brier/probability-score partition into reliability, resolution and uncertainty. Publisher PDF access was restricted during retrieval; use E110 for the directly verified implementation convention. (nguồn).
- **[76]** Davis SE, Lasko TA, Chen G, Siew ED, Matheny ME. Calibration drift in regression and machine learning models for acute kidney injury. American Journal of Epidemiology. 2018;187(8):1663–1671. https://pubmed.ncbi.nlm.nih.gov/29361026/ and https://pmc.ncbi.nlm.nih.gov/articles/PMC5764205/ (retrieved 2026-12-13); abstract/index checked. Healthcare-specific study showing calibration drift is a studied monitoring problem. Full text was blocked by an anti-bot challenge in this session, so numerical results, methods and detailed conclusions are not imported. (nguồn).
- **[77]** Output from a deterministic repository-local CPython standard-library run of calibration_fixture.py. The fixture creates 120 invented rows across four synthetic time windows, fits Platt and isotonic mappings only on windows 1–2, evaluates ranking/reliability/Brier summaries on window 3, and evaluates an invented base-rate shift in window 4. This observes implementation behavior only; it is not patient, cohort, clinical-performance, calibration, utility, safety, fairness or causal evidence. (quan sát cục bộ từ thí nghiệm).
- **[78]** The script invents all 120 rows, raw scores, labels, four time windows, calibration/evaluation split, deterministic drift bonus, and educational Platt/isotonic implementations. The equal-width five-bin decomposition convention is declared in code and output. No row represents a patient, clinical endpoint, ASCLEPIUS feature, deployment event, or healthcare performance estimate. No clinical evidence is implied. (mô phỏng).
