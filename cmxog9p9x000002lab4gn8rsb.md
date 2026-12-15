---
title: "Chương 05. Đường cong đẹp và bệnh nhân vắng mặt"
datePublished: 2026-12-15T08:39:01.918Z
cuid: cmxog9p9x000002lab4gn8rsb
slug: ch-ng-05-ng-cong-p-v-b-nh-nh-n-v-ng-m-t
tags: artificial-intelligence, machine-learning, healthcare

---

Linh đặt một trang in xuống bàn phòng họp. Trên đầu trang là hai chữ số lớn, ROC-AUC 0,90. Bên dưới, cô khoanh bốn ô trong một confusion matrix. Ô false negative có năm dòng.

Tuấn vừa mở laptop để sửa slide tiến độ. Anh nhìn từ con số đầu trang xuống những dòng được khoanh. “Nếu AUC chín mươi phần trăm, tại sao bảng này lại bỏ sót nhiều người đến vậy?”

“Bảng này chưa nói về người thật,” Linh đáp. “Em tạo một fixture nhỏ để kiểm tra cách báo cáo. Nhưng câu hỏi về hai con số thì đúng.”

Lan kéo tờ giấy về phía mình. “Năm trường hợp trong mười positive là bao nhiêu người, và outcome được xác định thế nào?”

“Trong fixture này, đó là năm dòng synthetic trên mười dòng có nhãn positive,” Linh nói. “Không có bệnh nhân hay endpoint lâm sàng.”

Tôi đặt ngón tay lên chữ AUC. “Ta đang nhìn hai câu hỏi khác nhau. Một chỉ số tóm tắt thứ tự score qua nhiều ngưỡng. Confusion matrix cho biết chuyện gì xảy ra tại một ngưỡng cụ thể. Trước khi đổi model, ta cần biết chính xác bảng này tính gì.”

Tuần trước, chúng tôi đã gắn `0.82` trên mock-up nhãn “risk” thành một xác suất minh họa, không phải output của ASCLEPIUS. Linh không mang một kết quả mới từ hệ thống tới. Cô mang một phép kiểm nhỏ để thấy vì sao một chỉ số tổng thể không thể trả lời một mình câu hỏi về người bị bỏ sót.


![Ba phần. (a) Hai đường ROC gần như trùng nhau: AUC 0.847 ở tỉ lệ bệnh 1% và 0.853 ở 20%. (b) Hai đường precision–recall khác hẳn: average precision 0.111 ở 1% và 0.637 ở 20%, với đường chấm là mức ngẫu nhiên bằng tỉ lệ bệnh. (c) Giải thích: cùng phân phối điểm, chỉ khác tỉ lệ bệnh.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/b3a5c108-031f-4b39-b05b-6495e874e72c.png)

*Hình 5. Cùng một phân phối điểm, ROC-AUC gần như không đổi (0.847 so với 0.853) khi tỉ lệ bệnh đổi từ 1% sang 20%, nhưng average precision đổi từ 0.111 sang 0.637. Vì vậy ROC-AUC đẹp chưa đủ khi bệnh hiếm. Mô phỏng tổng hợp.*

## Đếm trước khi diễn giải

Với một bài toán phân loại nhị phân, confusion matrix đếm bốn trường hợp sau khi nhãn thật và dự đoán được so sánh tại một threshold:

| Nhãn thật | Dự đoán positive | Dự đoán negative |
|---|---:|---:|
| Positive | True positive (TP) | False negative (FN) |
| Negative | False positive (FP) | True negative (TN) |

TP là số positive được dự đoán đúng. FN là số positive bị xếp thành negative. FP là số negative bị xếp thành positive. TN là số negative được dự đoán đúng. Bốn ô này là các số đếm có điều kiện theo nhãn, score và threshold đã chọn. Một bảng như vậy mô tả một operating point. (Nguồn 48)

Từ các số đếm, ta tính được những tỷ lệ khác nhau. Nếu tổng số dòng là $N=TP+FP+FN+TN$, thì:

$$
\text{Accuracy}=\frac{TP+TN}{N}
$$

$$
\text{Sensitivity} = \text{Recall} = \frac{TP}{TP+FN}
$$

$$
\text{Specificity}=\frac{TN}{TN+FP}
$$

$$
\text{Precision}=\text{PPV}=\frac{TP}{TP+FP}.
$$

Mỗi mẫu số xác định câu hỏi của metric. Sensitivity hỏi trong số positive thật có bao nhiêu được tìm thấy. Specificity hỏi trong số negative thật có bao nhiêu được loại đúng. Precision hỏi trong số dự đoán positive có bao nhiêu positive thật. Accuracy hỏi trong toàn bộ dòng có bao nhiêu dự đoán đúng. Precision và PPV là cùng một tỷ lệ trong cách diễn đạt nhị phân này; recall và sensitivity cũng cùng một tỷ lệ. (Nguồn 48; 51)

“Vậy nếu hầu hết dòng đều negative, đoán negative liên tục vẫn có thể trông ổn?” Tuấn hỏi.

“Về accuracy, đúng,” tôi nói. “Nhưng nó không tìm ra positive nào.”

Hãy xét ngay fixture của Linh. Có 100 dòng giả định, trong đó 10 positive và 90 negative. Một dự đoán luôn negative sẽ đúng ở 90 dòng. Accuracy là 90/100, tức 90%, nhưng sensitivity là 0/10, tức 0%. Không có dự đoán positive, nên precision không xác định: mẫu số $TP+FP$ bằng không. Không thể gán precision bằng 0 rồi coi đó là giá trị đo được. (Nguồn 53; 54)

Đây là phép suy ra từ các số đếm của fixture, không phải hiệu năng của model. Nó cho thấy một số metric có thể kể câu chuyện hoàn toàn khác nhau trên cùng tập dữ liệu. Khi positive hiếm, tỷ lệ đúng tổng thể có thể chủ yếu phản ánh số negative đông hơn. Một báo cáo về mất cân bằng lớp vì thế cần cho biết prevalence và các metric theo lớp, chứ không chỉ một tỷ lệ gộp. (Nguồn 48; 53; 54)

Lan chỉ vào cột FN. “Với một outcome thật, mỗi false negative có thể mang hậu quả khác nhau. Nhưng từ mười dòng synthetic này, chúng ta không biết hậu quả của một ca bị bỏ sót.”

“Đúng,” tôi nói. “Metric đếm được sai khác giữa nhãn và dự đoán. Nó không tự nói quyết định tiếp theo là gì, cũng không định nghĩa mức bỏ sót nào có thể chấp nhận.”

## Một threshold, một ma trận

Score vector trong fixture là những giá trị ranking được nhập thủ công. Chúng không sinh từ model và không phải xác suất. Bộ dữ liệu có 10 positive và 90 negative. Chín score của positive nằm trên toàn bộ score negative; positive còn lại nằm thấp hơn tất cả negative. Không có score ties. Với cấu hình này, AUC-ROC bằng 0,90. (Nguồn 53; 54)

Ở threshold 0,95, quy tắc là dự đoán positive khi score lớn hơn hoặc bằng threshold. Kết quả là TP=5, FP=0, FN=5 và TN=90. Sensitivity bằng 5/10=0,50. Precision bằng 5/5=1,00. Specificity bằng 90/90=1,00. Accuracy bằng 95/100=0,95. Nghĩa là trong fixture, không có false positive tại điểm này, nhưng năm trong mười positive không được bắt lấy. (Nguồn 53; 54)

Ở threshold 0,50 trên cùng score vector, kết quả đổi thành TP=9, FP=20, FN=1, TN=70. Sensitivity tăng lên 9/10=0,90. Precision là 9/29, xấp xỉ 0,3103. Specificity là 70/90, xấp xỉ 0,7778. Accuracy là 79/100, tức 0,79. Threshold thấp hơn bắt được thêm bốn positive nhưng cũng đưa hai mươi negative sang predicted positive. (Nguồn 53; 54)

Tôi viết hai hàng cạnh nhau trên bảng:

| Threshold trong fixture | TP | FP | FN | TN | Sensitivity | Precision | Accuracy |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0,95 | 5 | 0 | 5 | 90 | 0,50 | 1,00 | 0,95 |
| 0,50 | 9 | 20 | 1 | 70 | 0,90 | 0,3103 | 0,79 |

Mọi con số trong bảng đều thuộc fixture synthetic viết tay. Chúng không mô tả ASCLEPIUS, bệnh nhân, clinical endpoint hay một threshold chăm sóc. (Nguồn 53; 54)

“Nhìn vào accuracy, threshold 0,95 thắng,” Tuấn nói.

“Nếu câu hỏi duy nhất là tỷ lệ dự đoán đúng trong fixture này,” tôi đáp. “Nhưng nó bỏ qua rằng threshold đó bỏ sót một nửa positive. Còn nếu chỉ nhìn sensitivity, threshold 0,50 có vẻ tốt hơn, nhưng precision thấp hơn và có hai mươi false positive. Không metric đơn lẻ nào chọn được hành động thay Lan.”

Linh gật đầu. “Em có thể viết đúng hơn là operating point 0,95 có sensitivity 0,50 trên fixture. ‘Tốt’ cần câu hỏi và hậu quả cụ thể.”

“Và trước khi có câu hỏi thật,” Lan nói, “đừng biến các hàng này thành một lời hứa về ca trực.”

Một threshold quyết định một quy tắc biến score thành nhãn dự đoán. Khi threshold thay đổi, TP, FP, FN và TN có thể thay đổi. Sensitivity, specificity, precision và accuracy tại threshold vì vậy là các metric phụ thuộc operating point. Muốn chọn threshold trong một workflow, cần biết intended use, outcome, population và hậu quả của từng loại sai sót. Fixture minh họa phép đếm, không giải quyết những lựa chọn ấy. (Nguồn 48; 53)

## ROC curve tóm tắt điều gì?

Một ROC curve không phải một confusion matrix. Nó được tạo bằng cách thay đổi threshold và vẽ true-positive rate theo false-positive rate. True-positive rate là sensitivity, $TP/(TP+FN)$. False-positive rate là $FP/(FP+TN)$, bằng một trừ specificity. Mỗi điểm trên curve tương ứng với một threshold và một cặp tỷ lệ. (Nguồn 48; 50)

ROC-AUC là diện tích dưới đường cong ROC theo quy ước tính diện tích đã chọn. Với ranking scores không có ties, có thể diễn giải nó như xác suất một positive được xếp score cao hơn một negative được chọn ngẫu nhiên từ cùng phân phối đánh giá. Diễn giải này liên quan đến khả năng phân hạng. Nó không cho biết score đã calibration hay chưa, không chọn một threshold vận hành và không quy đổi trực tiếp thành clinical benefit. (Nguồn 48; 50)

Trong fixture, 9 positive có score cao hơn toàn bộ 90 negative, còn 1 positive có score thấp hơn toàn bộ 90 negative. Do đó, trên 900 cặp gồm một positive và một negative, có 810 cặp mà positive được xếp cao hơn. Tỷ lệ là 810/900=0,90. Đây là cách nhìn theo cặp giải thích AUC của fixture; phép chạy tính bằng trapezoid trên ROC sweep cho giá trị 0,9000000000000001 do biểu diễn số thực. (Nguồn 53; 54)

Vậy AUC 0,90 có thể cùng tồn tại với sensitivity 0,50 tại threshold 0,95. AUC nhìn toàn bộ thứ tự score qua các ngưỡng; sensitivity tại 0,95 chỉ nhìn một điểm cụ thể. Một AUC cao không có nghĩa mỗi threshold đều bắt được nhiều positive, và cũng không cho biết số lượng false alert mà một workflow sẽ phải xử lý. Hướng dẫn mô hình dự báo mất cân bằng cảnh báo không nên dùng ROC-AUC đơn độc để diễn giải hiệu quả trên positive hiếm. (Nguồn 48; 53)

“AUC đẹp vẫn chưa trả lời được điều Lan hỏi,” Tuấn nói.

“Chính xác. Nó giúp mô tả ranking, không thay thế đánh giá operating point.” Tôi khoanh hai threshold bên bảng. “Nếu stakeholder cần biết ai nhận cảnh báo, ta phải báo count và precision ở một rule xác định.”

## Precision–recall nhìn vào positive

Precision–recall curve biểu diễn precision theo recall khi threshold thay đổi. Recall ở đây chính là sensitivity. Precision là tỷ lệ positive thật trong các dự đoán positive. Đường cong này làm lộ trực tiếp sự thay đổi giữa khả năng tìm được positive và độ tin cậy của nhóm được chọn là positive. Các bài phương pháp về phân loại mất cân bằng cho thấy PR view thường hữu ích khi positive hiếm, nhưng không khẳng định nó là thước đo tốt nhất cho mọi mục tiêu. (Nguồn 48; 49; 50)

Trong fixture, prevalence positive là 10/100=10%. Tại threshold 0,95, recall là 0,50 và precision là 1,00. Tại threshold 0,50, recall là 0,90 nhưng precision giảm còn 9/29, khoảng 0,3103. Cặp điểm này cho thấy trade-off trên fixture. Nó không nói precision sẽ giữ nguyên nếu đưa score vector sang một population có prevalence hoặc cách đo khác. (Nguồn 53; 54)

Average precision (AP) là một cách tóm tắt PR curve theo quy tắc stepwise: lấy precision tại mỗi mức recall mới xuất hiện khi lần lượt đưa các score vào theo thứ tự giảm dần, rồi tính tổng có trọng số theo phần tăng recall. Trong fixture này, score không ties. Chín positive đầu tiên xuất hiện trước mọi negative, mỗi lần precision vẫn là 1,00; positive cuối cùng xuất hiện sau toàn bộ 90 negative và có precision 10/100=0,10. Vì recall tăng từng bước 0,10, AP bằng $0,9\times1,00+0,1\times0,10=0,91$. (Nguồn 50; 53; 54)

Kết quả code ghi 0,9099999999999999 do số thực. Tài liệu và công cụ có thể dùng các quy tắc nội suy hoặc averaging khác nhau cho diện tích PR. Vì thế, báo cáo AP/AUPRC cần nêu rõ convention, prevalence và cách xử lý ties. Một con số “PR-AUC” không nên được so sánh mù quáng với một con số từ implementation khác nếu định nghĩa diện tích không giống nhau. Quan hệ giữa ROC và PR curve có thể được mô tả toán học, nhưng hai không gian nhấn vào câu hỏi khác nhau. (Nguồn 50)

Lan nhìn lại hai điểm. “Precision 1,00 ở threshold cao nghe rất yên tâm, nhưng nó đi cùng recall 0,50. Người dùng chỉ thấy alert sẽ không biết còn bao nhiêu positive không được đưa lên màn hình.”

“Vì vậy ta báo cả hai cùng các số đếm,” Linh nói. “Và phải nêu prevalence của population đánh giá.”

Precision phụ thuộc prevalence. Cùng sensitivity và specificity, PPV có thể đổi khi tỷ lệ outcome của population đổi. Ở fixture này, prevalence được dựng sẵn là 10%; nó không phải prevalence dự kiến cho ASCLEPIUS. Ngay cả sensitivity và specificity cũng có thể thay đổi theo bối cảnh, spectrum, reference standard, thiết bị hay quy trình đo. Một scenario synthetic không chứng minh được metric sẽ chuyển sang cohort khác. (Nguồn 41; 48; 53; 54)

Có thể thấy sự phụ thuộc đó bằng cách viết precision theo prevalence $\pi$, true-positive rate $TPR$ và false-positive rate $FPR$:

$$
\text{precision}=\frac{\pi\,TPR}{\pi\,TPR+(1-\pi)\,FPR}.
$$

Tử số là tỷ lệ toàn population vừa positive thật vừa được dự đoán positive. Mẫu số cộng thêm negative thật bị dự đoán positive. Trong fixture tại threshold 0,50, $\pi=0,10$, $TPR=0,90$ và $FPR=20/90\approx0,2222$, nên precision là $0,09/(0,09+0,20)\approx0,3103$, trùng với $9/29$. Công thức cho thấy vì sao một FPR có vẻ nhỏ vẫn cần được đọc cùng số negative và prevalence: phần $(1-\pi)FPR$ có thể lớn khi negative class đông. Đây vẫn là phép tính trên fixture synthetic, không phải một phép suy rộng sang cohort khác. (Nguồn 41; 48; 53; 54)

## Khoảng bất định và mẫu số nhỏ

Linh chỉ vào mẫu số của sensitivity: mười positive. “Mỗi thay đổi một dòng trong TP hoặc FN làm tỷ lệ này nhảy bao nhiêu?”

“Một phần mười,” tôi nói. Với $TP+FN=10$, chuyển một positive từ FN sang TP làm sensitivity đổi 0,10. Nếu chỉ báo 0,50 mà không nói mẫu số mười, người đọc khó thấy mỗi ca có ảnh hưởng lớn tới tỷ lệ.

Một metric tính trên validation sample là estimate. Confidence interval mô tả sampling uncertainty theo một estimator và thiết kế lấy mẫu cụ thể. Nó không sửa được bias, leakage, nhãn sai, sampling không đại diện hay việc đã dùng test set để chọn threshold. Với sensitivity và specificity, các tỷ lệ có mẫu số là số positive và số negative tương ứng; số positive ít có thể khiến estimate nhạy với một vài quan sát. Cần báo numerator, denominator và phương pháp interval thay vì để một CI tạo cảm giác chắc chắn hơn dữ liệu. (Nguồn 37; 48; 51)

Không tính confidence interval cho fixture này. Mười positive được viết tay để kiểm tra metric code, không lấy mẫu từ population nào. Không có protocol sampling nào giúp diễn giải một interval của chúng như uncertainty về một clinical model. DeLong et al. mô tả cách ước lượng covariance để so sánh các ROC curves có tương quan trên cùng cá thể; đó là một phương pháp cho một câu hỏi cụ thể, không phải công thức duy nhất cho mọi interval hoặc mọi metric. (Nguồn 52)

## Khi một con số gộp che mất nhóm

Lan hỏi Linh liệu có nên tách các dòng thành subgroup để xem metric khác nhau không.

“Không từ một fixture một trăm dòng,” Linh đáp. “Nếu em chia mười positive thành các nhóm nhỏ, mỗi nhóm còn quá ít để diễn giải. Em cũng không có population hay endpoint đã chốt.”

Một overall performance estimate có thể che variation giữa các subgroup hoặc site. Nhưng một phép chia chỉ hữu ích khi nhóm, outcome, metric và mục tiêu applicability được xác định trước và dữ liệu đủ để có estimate có ý nghĩa. Subgroup nhỏ thường cho interval rộng; nhiều lần thử phân nhóm sau khi xem kết quả làm tăng nguy cơ diễn giải quá mức. Khung PROBAST+AI yêu cầu xem participant/data source, predictors, outcome, analysis và applicability trong target population; nó không tự xác nhận fairness hay clinical utility của một hệ thống. (Nguồn 30)

Với một đánh giá ngoài mẫu, báo cáo estimate cùng uncertainty phù hợp ở toàn cohort và những subgroup liên quan đến câu hỏi sử dụng khi có đủ cơ sở. Cần nêu rõ nhóm nào đã định trước, mẫu số từng nhóm và giới hạn dữ liệu. Một chênh lệch nhỏ trên vài dòng không chứng minh model công bằng hay bất công; cũng không chứng minh tác hại lâm sàng. (Nguồn 55)

“Vậy ta không thêm một bảng subgroup cho có,” Tuấn nói.

“Đúng,” tôi đáp. “Ta ghi nó vào evaluation protocol cùng điều kiện cần để phân tích. Nếu dữ liệu chưa đáp ứng, ta báo giới hạn thay vì dựng ra kết luận.”

## Quyết định trước model phức tạp

Trên màn hình Tuấn vẫn còn slide về baseline. Anh xóa dòng “AUC 90%, đủ tốt cho demo” và thay bằng “synthetic metric fixture — minh họa cách đọc threshold”.

Linh đề nghị đóng băng metric set trước khi nhóm chạy baseline logistic regression đã được nêu ở label protocol. Không phải vì các metric trong fixture chọn được một model, mà vì protocol cần trả lời trước: outcome nào, population nào, prevalence nào, threshold nào, và câu hỏi đánh giá nào. Chúng tôi chưa có câu trả lời cuối cùng cho những mục đó.

Tôi ghi lại thứ tự phân tích cho nhóm: bắt đầu từ confusion counts tại các operating point đã định; báo prevalence, sensitivity/recall, specificity, precision và accuracy với denominator; dùng ROC/PR curve khi câu hỏi cần xem threshold sweep; nêu convention của AUC/AP; trình bày uncertainty và subgroup chỉ khi thiết kế cùng dữ liệu cho phép. Metric ranking không thay thế calibration, utility hay review lâm sàng. (Nguồn 37; 48; 49; 50)

Linh lưu output của fixture cùng script. Nó ghi 10 positive và 90 negative; AUC-ROC 0,90; AP 0,91; cùng ba threshold, gồm ngưỡng 1,01 để cho thấy trường hợp không có predicted positive và precision không xác định. Đây là phép chạy thật trên scores/labels do tác giả tự tạo, không phải model run. (Nguồn 53)

Lan gập sổ. “Tôi sẽ xem protocol khi biết outcome và người dùng dự kiến. Còn bảng này chỉ giúp nhóm không nhầm một đường cong với quyết định.”

Tuấn giữ lại slide, nhưng không giữ lại lời hứa về AUC. Ở dòng tiến độ, anh ghi “evaluation protocol” làm dependency cho baseline. Câu hỏi tiếp theo không phải model nào có đường cong đẹp hơn; trước hết, nhóm cần biết liệu dữ liệu đầu vào có thực sự tồn tại tại prediction time hay không.

Tôi nhìn lại tờ giấy của Linh. Năm dòng false negative không thuộc về bệnh nhân nào, nhưng chúng buộc chúng tôi đọc mẫu số trước khi đọc tiêu đề. Một ROC-AUC có thể hữu ích, miễn là biết nó đang tóm tắt điều gì và điều gì vẫn nằm ngoài phép đo đó.

## Tài liệu tham khảo

- **[30]** Moons KGM, Wolff RF, Riley RD, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. doi:10.1136/bmj-2024-082505. https://www.bmj.com/content/388/bmj-2024-082505 (retrieved 2026-12-12), Abstract, Step 1: Specify the intended purpose, and applicability discussion. Updated tool for assessing model development quality and evaluation risk of bias/applicability. Defines participant/data source, predictor, outcome and analysis domains and recommends intended-purpose framing with PICOTS. It is an appraisal tool and does not certify clinical utility or safety. (nguồn).
- **[37]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 1): from development to external validation. BMJ. 2024;384:e074819. doi:10.1136/bmj-2023-074819. https://www.bmj.com/content/384/bmj-2023-074819.full.txt (retrieved 2026-12-12), validation and temporal validation sections. Methodological guidance describing internal, temporal and external validation and the different questions they address. Warns against repeatedly trying partitions until a satisfactory estimate appears. Split choice must match the intended target population and use. (nguồn).
- **[41]** Altman DG, Bland JM. Diagnostic tests 2: Predictive values. BMJ. 1994;309(6947):102. doi:10.1136/bmj.309.6947.102. https://pmc.ncbi.nlm.nih.gov/articles/PMC2540558/ (retrieved 2026-12-12), article text and predictive-values explanation. Short methodological article defining predictive values as probabilities of target status given a test result and explaining their dependence on prevalence. Its diagnostic-test framing is introductory; it does not establish model performance or prevalence for ASCLEPIUS. (nguồn).
- **[48]** Luu J, Borisenko E, Przekop V, et al. Practical guide to building machine learning-based clinical prediction models using imbalanced datasets. Trauma Surg Acute Care Open. 2024;9:e001222. doi:10.1136/tsaco-2023-001222. https://tsaco.bmj.com/content/tsaco/9/1/e001222.full.pdf (retrieved 2026-12-12), sections Model evaluation, Table 1, and Conclusion. Practical clinical guide covering imbalanced outcome cohorts, confusion-matrix metrics, ROC-AUC, AUPRC/AP, calibration, threshold selection and resampling. Its illustrative cohort concerns trauma tracheostomy and study-specific results do not generalize to ASCLEPIUS or establish a universal metric ranking. (nguồn).
- **[49]** Saito T, Rehmsmeier M. The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. PLoS ONE. 2015;10(3):e0118432. doi:10.1371/journal.pone.0118432. https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432 (published 2015-03-04; retrieved 2026-12-12), Abstract, Introduction and Results. Methodological comparison of ROC and PR visualization for imbalanced binary classification. Explains how PR displays the fraction of true positives among positive predictions and argues it can be more informative in rare-positive settings; it does not imply PR is universally preferable or establish clinical utility. (nguồn).
- **[50]** Davis J, Goadrich M. The Relationship Between Precision-Recall and ROC Curves. Proceedings of the 23rd International Conference on Machine Learning (ICML). 2006:233–240. doi:10.1145/1143844.1143874. https://mlanthology.org/icml/2006/davis2006icml-relationship/ (retrieved 2026-12-12), theorem/results on mapping between ROC and PR spaces and discussion of interpolation/AUC. Primary methodological paper relating ROC and PR curve spaces, showing dominance correspondence and explaining differences in interpolation and area optimization. It does not equate the interpretations of AUROC and AUPRC or supply clinical cutoffs. (nguồn).
- **[51]** Altman DG, Bland JM. Diagnostic tests 1: sensitivity and specificity. BMJ. 1994;308(6943):1552. https://www.bmj.com/content/308/6943/1552 (retrieved 2026-12-12), sections on definitions and confidence intervals for proportions. Introductory statistics note defining sensitivity and specificity as conditional proportions and stating that confidence intervals can be calculated using standard proportion methods. It does not prescribe an interval estimator for all sample sizes or quantify performance in ASCLEPIUS. (nguồn).
- **[52]** DeLong ER, DeLong DM, Clarke-Pearson DL. Comparing the areas under two or more correlated receiver operating characteristic curves: a nonparametric approach. Biometrics. 1988;44(3):837–845. PMID 3203132. https://pubmed.ncbi.nlm.nih.gov/3203132/ (retrieved 2026-12-12), Abstract and methods summary. Primary methodological paper using generalized U-statistics to estimate covariance for comparison of correlated ROC curves evaluated on the same individuals. Its scope is correlated ROC-AUC comparison and should not be generalized as the only CI method for all metrics. (nguồn).
- **[53]** Output from running the local experiment output with Python 3.9.6 and the standard library on 100 handcrafted synthetic rows (10 positive, 90 negative) with fixed tie-free ranking scores. It computes ROC-AUC 0.90, stepwise average precision 0.91, confusion matrices for thresholds 0.95, 0.50, and 1.01, and the all-negative baseline. It validates only deterministic metric code on invented labels/scores; it is not model performance, calibrated probability, clinical evidence, a confidence interval, or subgroup analysis. (quan sát cục bộ từ thí nghiệm).
- **[54]** Invented binary labels and tie-free ranking scores for 100 teaching records, with 10 positives and 90 negatives. Scores were deliberately arranged to yield ROC-AUC 0.90 and stepwise average precision 0.91, while threshold 0.95 misses five positives. The fixture is designed to demonstrate metric behavior only; it is not a trained model, calibrated probability, patient cohort, or clinical performance estimate. (mô phỏng).
- **[55]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 2): how to undertake an external validation study. BMJ. 2024;384:e074820. doi:10.1136/bmj-2023-074820. https://www.bmj.com/content/384/bmj-2023-074820 (retrieved 2026-12-12), summary points and sections on external validation performance estimates and subgroups. Methodological guidance for external validation that recommends assessing overall predictive performance and ideally key subgroups, including calibration estimates with confidence intervals, when relevant to the validation question. The recommendations concern external validation designs and do not establish subgroup fairness or performance for ASCLEPIUS. (nguồn).
