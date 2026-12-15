---
title: "Chương 08. Rừng cây trong phòng trực"
datePublished: 2026-12-15T08:39:17.289Z
cuid: cmxoga14r000102nhg0effey5
slug: ch-ng-08-r-ng-c-y-trong-ph-ng-tr-c
tags: artificial-intelligence, machine-learning, healthcare

---

Minh đặt notebook xuống bàn như người đặt một quân cờ có thể làm đổi cả ván.

“Nếu feature có ngưỡng,” cậu nói, “đường thẳng sẽ không bao giờ bắt được.”

Trên bảng trắng, nửa sơ đồ logistic tôi vừa lau vẫn còn một đường cong sigmoid và ba mũi tên ghi snapshot, cutoff, loss. Tôi nhìn notebook. Tiêu đề của nó là một câu khẳng định hơi sớm: Tree ensemble — better baseline.

“Better theo cái gì?” tôi hỏi.

“Theo metric.”

“Metric trên split nào?”

Minh dừng lại.

Linh đang ngồi cạnh cửa sổ, tay vẫn giữ bút đỏ trên bản comparison contract của phần trước. “Notebook chưa khóa seed, tuning scope, early stopping hay preprocessing,” cô nói. “Cũng chưa nói feature được materialize lúc nào.”

Huy xoay màn hình laptop về phía chúng tôi. “Một cột timestamp có thể là feature tuyệt vời nếu câu hỏi là hồi cứu. Nó là đường tắt nếu câu hỏi là dự báo tại thời điểm index. Cùng tên cột, hai thế giới.”

Minh tựa lưng. “Nhưng nếu cây thắng sau khi khóa hết thì sao?”

Lan vừa bước vào, nghe được câu cuối. Cô đặt cốc cà phê xuống, không mở máy. “Thắng việc xếp hạng nguy cơ, thắng việc ước lượng xác suất, hay thắng việc tạo ra một cảnh báo? Ba thứ đó không tự đổi thành cùng một hành động.”

Tuấn nhìn đồng hồ rồi nhìn bảng. “Tôi cần một deliverable có thể giải thích với khách hàng. Không phải một điểm số đẹp rồi tuần sau phát hiện nó dùng dữ liệu đến từ tương lai.”

Câu hỏi của Minh vì thế đổi hình. Không còn là “cây hay logistic?”, mà là: nếu một ensemble tăng metric, làm sao biết nó thấy cấu trúc phi tuyến, thấy một đường tắt của dữ liệu, hay chỉ may mắn trên một lần chia? Tôi viết ba cột: H1 — tín hiệu phi tuyến, H2 — leakage/availability/data, H3 — overfit/metric variance.

Đó là tình huống hư cấu của buổi họp, không phải một phát hiện trên cohort. Đến thời điểm này, ASCLEPIUS chưa có endpoint được Lan duyệt, chưa có target population, horizon hay action policy. Quyết định D008 vẫn yêu cầu mọi feature có cutoff, availability semantics và lineage có thể audit; D009 yêu cầu protocol tái lập trước khi so sánh candidate. (Nguồn 56; 62)


![Sáu ô. Ô đầu là cấu trúc cây độ sâu 2. Năm ô còn lại là bề mặt quyết định trên dữ liệu hai chiều tổng hợp hình hai nửa vầng trăng: cây độ sâu 2 cho ranh giới thô; cây không cắt tỉa đạt train 1.00 nhưng test thấp hơn rừng; rừng 200 cây làm mượt ranh giới; boosting 10 vòng còn thô và 150 vòng chi tiết hơn.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/16243f0f-2d02-410a-9735-265d0f596b83.png)

*Hình 8. Cùng một tập tổng hợp, ba cách dùng cây: một cây nông, bagging (rừng) giảm phương sai, boosting sửa sai tuần tự. Độ chính xác test trên 300 hàng tổng hợp chỉ chênh vài điểm phần trăm, nên hình này minh hoạ cơ chế chứ không xếp hạng thuật toán.*

## Một cái cây phát ra gì?

Hãy tạm rời căn phòng và nhìn vào cơ chế nhỏ nhất. Decision tree phân loại không vẽ một đường thẳng duy nhất qua toàn bộ không gian feature. Nó hỏi liên tiếp những câu hỏi dạng “x_j ≤ s phải không?”, mỗi câu chia tập dữ liệu thành hai nhánh. Ở lá, nó giữ phân bố lớp của những điểm đã rơi vào đó. Với hai lớp, nếu có 7 mẫu dương và 3 mẫu âm, đầu ra tự nhiên của lá là tỷ lệ lớp dương 7/10, hoặc một quyết định 0/1 nếu ta áp dụng quy tắc ngưỡng. Tỷ lệ đó là thống kê của lá; không nên tự gọi nó là xác suất đã calibration. (Nguồn 70)

Một node tinh khiết có mọi mẫu cùng lớp. Một node lẫn có cả hai lớp. Hai cách đo impurity thường gặp là Gini và entropy:

$$G(t)=1-\sum_{k=1}^{K}p_{k|t}^{2},\qquad H(t)=-\sum_{k=1}^{K}p_{k|t}\log p_{k|t}.$$ 

Ở đây t là node, K là số lớp, và p(k|t) là tỷ lệ lớp k trong node. Với một split chia node cha thành trái và phải, impurity sau split là

$$I_{split}=\frac{n_L}{n_t}I(L)+\frac{n_R}{n_t}I(R),\qquad Gain=I(t)-I_{split}.$$ 

Cây tìm ngưỡng và feature làm giảm impurity theo tiêu chí đã chọn. Đây là objective xây dựng cây, không phải phép đo “feature gây ra bệnh gì”. (Nguồn 70)

### Ví dụ tính tay: chỉ là một mô hình minh họa

Giả sử một node có 10 dòng, 6 nhãn 1 và 4 nhãn 0. Gini của node là

$$G(t)=1-(0.6^2+0.4^2)=0.48.$$ 

Một ngưỡng chia ra nhánh trái có 4 dòng, gồm 4 dương; nhánh phải có 6 dòng, gồm 2 dương và 4 âm. Gini trái bằng 0. Gini phải là 1-(2/6)^2-(4/6)^2=4/9. Impurity có trọng số sau split là

$$I_{split}=\frac{4}{10}0+\frac{6}{10}\frac{4}{9}=0.2667,\qquad Gain=0.48-0.2667=0.2133.$$ 

Một ngưỡng khác có thể cho gain lớn hơn. Cây không “hiểu” nguyên nhân; nó chọn phân hoạch hữu ích cho objective và dữ liệu được đưa vào. Khi depth tăng, các lá có thể nhỏ đến mức ghi nhớ những dao động riêng của tập huấn luyện. Giới hạn depth, số mẫu tối thiểu ở lá, minimum impurity decrease và pruning là các nút điều khiển capacity. (Nguồn 70)

Có một chi tiết nhỏ nhưng quan trọng trong câu “lá phát ra xác suất”. Nếu lá chứa 20 dòng và có 5 dòng dương, quy tắc đơn giản nhất phát ra 0.25. Nhưng con số ấy chỉ là tỷ lệ thực nghiệm trong node. Nó chịu ảnh hưởng của cách cây chia dữ liệu, kích thước lá, mất cân bằng lớp, smoothing nếu implementation có dùng, và population đã tạo ra node đó. Một lá chứa hai mẫu, cả hai đều dương, có tỷ lệ 1.0 nhưng không vì thế mang cùng mức tin cậy với lá chứa 200 mẫu và 200 mẫu dương. (Nguồn 70)

Trong một hệ thống dự báo, ta còn phải phân biệt ba phép biến đổi thường bị nói gộp. Cây tạo ra một score hoặc class probability theo quy ước của model. Một bước calibration có thể học ánh xạ từ score sang xác suất phù hợp hơn với dữ liệu đánh giá. Sau đó, một policy mới quyết định score hoặc probability nào tạo cảnh báo, cần review, hoặc abstain. Ba bước này có thể dùng những tập dữ liệu và mục tiêu khác nhau. Không được nhìn thấy leaf rate rồi nhảy thẳng tới “gọi bác sĩ”. (Nguồn 53; 55)

Boundary của cây là bậc thang: mỗi vùng được tạo bởi các điều kiện rẽ nhánh. Điều này cho phép tương tác kiểu “A cao và B thấp” mà một logistic đơn giản không biểu diễn trực tiếp nếu chưa thêm feature tương tác. Nhưng “có khả năng biểu diễn” không đồng nghĩa “đã tìm thấy tín hiệu thật”; nó chỉ nói hypothesis space rộng hơn. (Nguồn 70)

Minh kéo ghế lại. “Vậy cây sâu hơn là tốt hơn nếu dữ liệu có nhiều ngưỡng?”

“Không,” Linh đáp. “Nó là câu hỏi về bias, variance và protocol. Cây sâu có thể giảm bias trên dữ liệu huấn luyện, đồng thời làm dự đoán nhạy hơn với mẫu và nhiễu.”

Tôi viết thêm một dòng: leaf output ≠ clinical action. Lan gật đầu.

## Từ một cây đến một khu rừng

Một cây đơn lẻ có thể biến động: thay vài dòng trong dữ liệu, các split đầu tiên có thể đổi, kéo theo toàn bộ phần dưới. Bagging tạo nhiều mẫu bootstrap — lấy mẫu có hoàn lại từ tập huấn luyện — rồi fit một learner trên mỗi mẫu. Với hồi quy, các dự báo thường được trung bình; với phân loại, có thể vote hoặc trung bình xác suất của các cây. (Nguồn 65)

Nếu các cây có sai số không hoàn toàn giống nhau, trung bình chúng thường làm giảm phần variance. Nhưng bootstrap không làm mất leakage, không sửa label sai, không tạo đại diện cho site chưa thấy và không biến target mơ hồ thành endpoint. (Nguồn 56; 65)

Tại sao trung bình lại có thể giúp? Gọi sai số của cây thứ b là e_b. Nếu mọi cây có variance σ² và tương quan sai số gần như ρ, variance của trung bình gần với

$$Var\left(\frac{1}{B}\sum_b e_b\right)=σ^2\left(ρ+\frac{1-ρ}{B}\right).$$

Khi B tăng, phần không tương quan giảm; phần tương quan không biến mất. Đây là trực giác, không phải giấy phép để thêm vô hạn cây hay bỏ qua data problem. Nếu mọi cây cùng nhìn một proxy sai, cả khu rừng có thể đồng thuận rất tự tin về cùng một đường tắt. Random feature subsampling có thể làm giảm tương quan, nhưng cũng có thể khiến một feature quan trọng không được xét ở một số node. (Nguồn 65; 55; 66)

Bootstrap cũng tạo ra một câu hỏi về trọng số quan sát. Một mẫu có thể xuất hiện nhiều lần trong bootstrap sample, trong khi một số mẫu bị bỏ lại cho cây đó. Những dòng bị bỏ lại được gọi là out-of-bag đối với thành viên tương ứng. Gộp dự báo out-of-bag có thể là chẩn đoán tiện dụng, nhưng nó vẫn nằm trong cơ chế resampling của cùng nguồn dữ liệu. Nó không trả lời liệu model có hoạt động ở thời gian tương lai, bệnh nhân mới, site mới hay workflow có thay đổi hay không. (Nguồn 55; 66)

Random forest thêm một lớp ngẫu nhiên: ở mỗi split, cây chỉ nhìn một tập con feature ứng viên. Mục tiêu trực giác là làm các cây bớt tương quan, để rừng không lặp lại cùng một lỗi ở mọi thành viên. Out-of-bag rows có thể tạo một kiểm tra nội bộ hữu ích, nhưng vẫn trả lời một câu hỏi nội bộ của dữ liệu đã có; nó không thay patient-level, temporal hoặc external validation. (Nguồn 55; 66)

Nếu f_b(x) là dự báo của cây thứ b, một rừng hồi quy đơn giản có dạng

$$\hat f_{RF}(x)=\frac{1}{B}\sum_{b=1}^{B}f_b(x).$$

Với phân loại, ta có thể trung bình p_b(y=1|x) rồi mới áp dụng một quy ước ngưỡng. Ngưỡng đó chưa tồn tại trong ASCLEPIUS, vì action policy chưa được Lan phê duyệt. Một output có thứ tự tốt có thể vẫn calibration kém; một output calibration tốt trong một population vẫn chưa nói nó có ích cho action nào. (Nguồn 53; 55)

## Boosting: sửa phần còn thiếu, từng bước

Bagging huấn luyện các cây tương đối độc lập rồi gộp. Gradient boosting đi theo hướng khác: learner sau được xây để sửa phần loss mà ensemble hiện tại còn chưa giải thích. Một biểu diễn trừu tượng là

$$F_m(x)=F_{m-1}(x)+\nu h_m(x),$$

trong đó h_m là learner mới, ν là learning rate, và learner này xấp xỉ negative gradient của loss tại các điểm huấn luyện. Với squared error, negative gradient có thể nhìn như residual; với loss khác, “residual” phải được hiểu theo gradient của loss chứ không nhất thiết là hiệu số thô. (Nguồn 71)

Số vòng M, depth của learner, learning rate, subsampling, regularization và early stopping cùng tạo thành capacity. Learning rate nhỏ thường cần nhiều vòng hơn; nhiều vòng hoặc cây quá sâu có thể làm model bám nhiễu. Không có quy tắc rằng boosting luôn hơn random forest. Một implementation cụ thể còn có policy về missing value, split xấp xỉ, categorical feature, threading và serialization; gọi tên “boosting” chưa đủ để mô tả hành vi vận hành. (Nguồn 71)

Có thể nhìn boosting như một ngân sách sửa sai. Ở vòng đầu, ensemble có một dự đoán nền. Ở vòng sau, nó ưu tiên vùng mà đạo hàm của loss còn lớn. Nếu learner mới quá mạnh, nó có thể sửa cả nhiễu; nếu quá yếu hoặc learning rate quá nhỏ với số vòng quá ít, nó chưa đủ capacity để biểu diễn cấu trúc. Vì vậy learning curve theo số vòng không chỉ là một hình đẹp: nó phải đi cùng quy tắc dừng được khóa trước và một validation portion không bị dùng lại vô hạn lần. (Nguồn 71)

Trong classification, “residual” cũng cần được nói cẩn thận. Với binary cross-entropy, gradient phụ thuộc vào prediction hiện tại và nhãn; nó không đơn giản là khoảng cách y - ŷ theo nghĩa của squared error. Một implementation viết tay có thể dùng residual như phép minh họa, nhưng không nên gọi nó là cùng thuật toán với thư viện production. Cần ghi objective, link/output scale, tree learner, shrinkage, subsampling, seed và điều kiện dừng. (Nguồn 71)

Một phép kiểm hữu ích là vẽ cả training curve và validation curve theo depth hoặc số vòng. Nếu training loss tiếp tục giảm còn validation loss bắt đầu tăng, đó là dấu hiệu capacity đang đi quá xa trong protocol ấy; nó chưa tự chỉ ra vì sao. Cùng hình dạng có thể xuất hiện do label noise, split không đại diện, duplicate giữa partition hoặc preprocessing bị fit sai phạm vi. Đó là lý do H3 không được dùng để che khuất H2. (Nguồn 65; 66; 53; 37; 34)

## Worked example — chỉ dùng quan sát E099 và mô tả synthetic E100

Phần này là ví dụ được gắn nhãn rõ. E100 mô tả một fixture tự tạo gồm 64 dòng trên lưới signal_a, signal_b, nhãn theo luật XOR ngưỡng, thêm duplicate_a là bản sao chính xác của signal_a, rồi chia cố định 40 dòng train và 24 dòng test. E099 là output quan sát được từ một lần chạy cục bộ deterministic bằng CPython 3.15.2, Python standard library, seed 20261213, exit status 0. Không dòng nào là bệnh nhân, feature ASCLEPIUS, endpoint lâm sàng hay traffic triển khai. (Nguồn 63; 64)

Trong fixture ấy, cây depth 1 đạt accuracy test 0.375; depth 2 và depth 4 đạt 1.0; rừng 31 cây depth 2 đạt accuracy test 0.875 và log loss 0.369227197163102. Boosting 12 stump đạt accuracy test 0.5 và log loss 13.815510557964773. Đây là chẩn đoán của luật XOR và split cố định, không phải bảng xếp hạng mô hình healthcare. (Nguồn 63; 64)

Điều đáng học không phải “depth 2 thắng”, mà là vì sao depth 1 không thể tạo đủ hai ngưỡng để biểu diễn XOR, trong khi depth 2 có thể ghép hai điều kiện. Nó cũng cho thấy một rừng bootstrap không nhất thiết khớp đúng cây đơn trên một split nhỏ, và boosting với cấu hình cụ thể có thể học rất ít. Khi đổi dữ liệu, loss, seed, split hoặc implementation, các con số có thể đổi. (Nguồn 63; 64)

Fixture còn ghi impurity importance của forest cho ba feature signal_a, signal_b, duplicate_a là [0.0, 0.47837098358838115, 0.5216290164116189]; permutation log-loss increases là [0.0, 0.6469969441215406, 0.5903736868736964]. Vì duplicate_a sao chép signal_a, việc hai cách đo chia điểm khác nhau là điều dễ hiểu trong chính fixture này: xáo trộn một bản sao vẫn có thể để bản sao kia mang thông tin. Nó không cho biết feature nào là nguyên nhân. (Nguồn 63; 64)

Minh nhìn bảng số. “Nếu tôi trình bày accuracy 1.0, người nghe sẽ nhớ con số đó.”

“Và quên rằng 64 dòng là dữ liệu bịa để tạo XOR,” tôi nói. “Đó là lý do phạm vi evidence phải đi cùng con số.”

## Một comparison contract có thể đọc được

Tôi yêu cầu Minh viết mỗi run thành một bản ghi, không phải một con số rời. Bản ghi phải chứa snapshot identifier, thời điểm cutoff, định nghĩa label, horizon, quy tắc loại censored rows, split identifier, seed, phiên bản code, preprocessing artifact, hyperparameters, số dòng từng partition và metric convention. Với mỗi prediction, phải biết nó được tạo từ feature snapshot nào và model artifact nào. Nếu không truy ngược được từ metric tới input và code, “reproducible” chỉ là một tính từ. (Nguồn 34; 37; 55)

Linh phản đối việc gộp tất cả thành một mean. Cô muốn thấy từng fold và seed, số positive/negative, confusion counts, khoảng bất định hoặc cách ước lượng chúng, cùng subgroup được định trước. Một mean cao có thể che một fold thất bại hoàn toàn. Ngược lại, một mean thấp với variance lớn có thể cho thấy protocol chưa đủ dữ liệu để phân biệt candidate. Không có công thức tóm tắt nào biến uncertainty thành một chi tiết trang trí. (Nguồn 53; 37; 55)

Huy thêm một cột lineage cho từng feature: source system, event time, materialization time, transform version, missingness meaning và rule “available before prediction”. Cùng một biến có thể có giá trị null vì chưa xảy ra, vì hệ thống không nhận được, hoặc vì một downstream process chưa đồng bộ. Nếu ba tình trạng ấy bị gộp, model có thể học pipeline thay vì hiện tượng cần dự báo. (Nguồn 56; 62; 65; 34; 37)

Lan xem bản mẫu rồi khoanh output. “Tôi cần biết model trả rank, probability, alert hay abstention,” cô nói. “Nếu chưa biết, đừng gọi nó là decision support.” Câu nói ấy làm rõ vì sao calibration và threshold phải để sau nhưng không thể quên: chưa chọn intended use thì chưa thể chọn metric cuối cùng hay loss của hành động. (Nguồn 53; 55; 63)

## Bias, variance và cái bẫy của một metric

Bias có ít nhất hai nghĩa dễ bị trộn. Bias của mô hình là sai lệch do hypothesis space hoặc quy ước học không đủ diễn đạt cấu trúc cần thiết. Bias của dữ liệu, label hoặc sampling là sai lệch của chính quá trình quan sát. Thêm một ensemble có thể xử lý một phần variance của learner mà không sửa bias của nhãn hay của population. (Nguồn 65; 66)

Variance cũng có hai lớp. Estimator variance nói dự báo thay đổi ra sao khi dữ liệu huấn luyện thay đổi. Metric variance nói con số đánh giá thay đổi ra sao theo fold, seed, prevalence, số mẫu và cách chọn threshold. Một AUC, accuracy hay log loss duy nhất không cho biết thay đổi đến từ tín hiệu phi tuyến, từ split thuận lợi, hay từ việc thử nhiều candidate rồi chỉ giữ winner. (Nguồn 53; 37)

Vì thế comparison harness của Minh không được nhận input là “model cần thắng”. Nó phải nhận cùng snapshot, cùng label/reference standard, cùng cutoff, cùng split convention, cùng preprocessing fit scope, cùng metric và kế hoạch uncertainty. Tuning chỉ được nhìn phần dành cho tuning; test không phải bảng điều khiển để chọn hyperparameter. (Nguồn 34; 37)

Linh viết protocol thành checklist:

1. baseline prevalence/majority và logistic đã khóa;
2. single tree với depth được định trước;
3. forest/boosting với search space nhỏ, seed và fold được ghi;
4. train–validation gap, calibration placeholder, subgroup output và confusion counts;
5. feature availability, lineage, duplicate và near-duplicate audit;
6. phân phối theo fold/seed, không chỉ best score.

Huy thêm một ô: “split trả lời generalization question nào?” Random split giữa các dòng không tự trả lời câu hỏi new patient, future time period hay new site. Lan thêm ô cuối: “output này hỗ trợ hành động nào, và khi nào phải abstain?” Ô ấy vẫn để trống. (Nguồn 55; 37)

## Importance không phải nguyên nhân

Impurity hoặc gain importance cộng mức giảm impurity do feature tạo ra tại các node, thường có trọng số theo số mẫu đi qua node. Nó là thuộc tính của cây đã fit và quy tắc split. Feature có nhiều điểm chia, scale hoặc cardinality thuận lợi có thể được ưu tiên; correlated features có thể chia attribution hoặc che lấp lẫn nhau. (Nguồn 66; 67)

Permutation importance hỏi một câu khác: nếu xáo trộn feature trên một tập scoring đã chỉ định, score của model thay đổi bao nhiêu? Nếu feature tương quan với feature khác, model có thể vẫn lấy cùng thông tin từ feature còn lại, khiến importance của feature bị xáo trộn trông thấp. Kết quả phụ thuộc scoring set, số lần lặp và seed. Nó không phải effect size, causal effect hay lý do lâm sàng. (Nguồn 66; 67)

SHAP cũng không phá được ranh giới đó. Nó phân bổ output của model thành baseline cộng các đóng góp theo giá trị coalition đã chọn. Nhưng baseline là phân phối background nào, feature dependence được xử lý theo semantics nào, output là log-odds hay probability, và các feature tương quan được phép cùng xuất hiện trong coalition ra sao — mỗi lựa chọn có thể đổi attribution. (Nguồn 68; 69)

Nếu hai feature gần như là hai cách đo cùng một tín hiệu, attribution riêng của chúng không ổn định không nhất thiết là bug. Nó nói rằng câu hỏi “feature nào chịu trách nhiệm?” không có câu trả lời duy nhất dưới dữ liệu đó. SHAP giải thích cách một model phân bổ dự báo theo một quy ước; nó không chứng minh nguyên nhân, không xác nhận fairness, không thay reference standard, và không biến score thành clinical justification. (Nguồn 68; 69)

Minh hỏi: “Vậy có nên bỏ explanation?”

“Không,” Lan nói. “Nên ghi explanation đang trả lời câu hỏi nào, trên population nào, với background nào. Và đừng đưa một attribution vào hồ sơ bệnh nhân như thể nó là cơ chế bệnh sinh.”

## Chi phí của một khu rừng

Trong notebook, thêm cây chỉ là thêm một vòng lặp. Trong hệ thống, mỗi cây làm tăng artifact size, thời gian nạp, memory và số nhánh cần serialize/version. Depth lớn làm đường suy luận dài hơn; nhiều cây làm inference và explanation nặng hơn. Những con số latency và memory của ASCLEPIUS chưa được đo, nên không được kể như kết quả. (Nguồn 65; 66)

Operational review phải hỏi: model có deterministic với seed và runtime đã khóa không; artifact có tương thích khi nâng thư viện không; feature snapshot có tái tạo được không; cold start và retry có làm trễ workflow không; monitor drift theo feature, output và missingness ra sao; rollback trỏ về artifact nào; explanation có chậm hơn inference không; và ai có quyền dừng model?

Một cây dễ vẽ chưa chắc calibration tốt. Một forest khó đặt lên bảng trắng chưa chắc không audit được. Một boosting model có metric cao chưa chắc vừa với latency, memory, review workload hay action policy. Complexity không chỉ là số phép tính; nó còn là số giả định, số artifact và số đường phải kiểm soát khi có sự cố. (Nguồn 65; 66)

Tuấn gạch tiêu đề notebook Tree ensemble — better baseline. Minh đổi thành Evidence-conditioned comparison harness.

“Tôi sẽ không chạy để chứng minh forest thắng,” cậu nói. “Tôi sẽ chạy để biết H1, H2 hay H3 được ủng hộ đến đâu.”

Linh giữ bản contract. Huy nhận availability và lineage review. Lan giữ ô output/action còn trống. Không ai chọn random forest hay boosting làm production model. Chúng tôi cũng không kết luận logistic misspecified chỉ vì một fixture có cây depth 2 đạt điểm cao hơn. (Nguồn 63)

Tôi nhìn lại ba cột trên bảng. Cây có thể học ngưỡng. Rừng có thể làm giảm sự phụ thuộc vào một cây. Boosting có thể sửa phần loss còn lại. Nhưng trước khi những khả năng ấy trở thành bằng chứng, chúng phải đi qua snapshot đúng thời điểm, label được định nghĩa, split khớp câu hỏi, uncertainty, calibration và kiểm tra vận hành.

Câu hỏi của phần tiếp theo vì thế không phải “mô hình nào có điểm cao nhất?”. Nó là câu hỏi Lan đã để trống trên bảng: khi một output được gọi là xác suất, ta biết nó đáng tin đến đâu — và nó được phép dẫn tới hành động nào?

## Phòng thí nghiệm nhỏ: cây, rừng và boosting trên dữ liệu hai vầng trăng

Mô phỏng này (`labs/l02_trees`) dùng 300 điểm huấn luyện và 300 điểm kiểm tra tổng hợp. Mục tiêu là nhìn thấy ranh giới quyết định thay vì chỉ đọc một con số. Cây độ sâu 2 có ba luật cắt và đạt 0,907 trên tập huấn luyện, 0,883 trên tập kiểm tra. Cây không cắt tỉa đạt 1,000 khi huấn luyện nhưng chỉ 0,877 khi kiểm tra: nó nhớ cả nhiễu. Rừng 200 cây bỏ phiếu đạt 0,900; boosting 10 vòng đạt 0,883 và 150 vòng cũng 0,883 trong khi độ chính xác huấn luyện tăng từ 0,913 lên 1,000.

Chênh lệch giữa các mô hình chỉ khoảng 5 đến 7 mẫu trên 300 (tối đa 2,3 điểm phần trăm), nên chưa đủ để xếp hạng: khi huấn luyện lại cây không cắt tỉa trên 50 mẫu bootstrap, độ chính xác kiểm tra dao động quanh 0,867 với độ lệch chuẩn 0,022. Điều bài học này chỉ ra là cơ chế: bagging làm ranh giới mượt hơn bằng cách lấy trung bình nhiều cây không ổn định, boosting thêm từng cây để sửa lỗi còn lại, và cả hai không tự biến thành bằng chứng cho một bài toán lâm sàng. Dữ liệu là tổng hợp, một seed.

## Tài liệu tham khảo

- **[34]** Sherman E, Gurm H, Balis U, Owens S, Wiens J. Leveraging Clinical Time-Series Data for Prediction: A Cautionary Tale. arXiv:1811.12520. 2018. https://arxiv.org/abs/1811.12520 (retrieved 2026-12-12), §§1, 3.1–3.2, 4.1, 5. Preprint study using MIMIC-III mortality and hypokalemia tasks. Defines prediction time and horizon and demonstrates that outcome-dependent indexing can yield unrealistically optimistic evaluation in its specific tasks. Results are dataset- and protocol-specific and do not generalize as ASCLEPIUS benchmarks. (nguồn).
- **[37]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 1): from development to external validation. BMJ. 2024;384:e074819. doi:10.1136/bmj-2023-074819. https://www.bmj.com/content/384/bmj-2023-074819.full.txt (retrieved 2026-12-12), validation and temporal validation sections. Methodological guidance describing internal, temporal and external validation and the different questions they address. Warns against repeatedly trying partitions until a satisfactory estimate appears. Split choice must match the intended target population and use. (nguồn).
- **[53]** Output from running the local experiment output with Python 3.9.6 and the standard library on 100 handcrafted synthetic rows (10 positive, 90 negative) with fixed tie-free ranking scores. It computes ROC-AUC 0.90, stepwise average precision 0.91, confusion matrices for thresholds 0.95, 0.50, and 1.01, and the all-negative baseline. It validates only deterministic metric code on invented labels/scores; it is not model performance, calibrated probability, clinical evidence, a confidence interval, or subgroup analysis. (quan sát cục bộ từ thí nghiệm).
- **[55]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 2): how to undertake an external validation study. BMJ. 2024;384:e074820. doi:10.1136/bmj-2023-074820. https://www.bmj.com/content/384/bmj-2023-074820 (retrieved 2026-12-12), summary points and sections on external validation performance estimates and subgroups. Methodological guidance for external validation that recommends assessing overall predictive performance and ideally key subgroups, including calibration estimates with confidence intervals, when relevant to the validation question. The recommendations concern external validation designs and do not establish subgroup fairness or performance for ASCLEPIUS. (nguồn).
- **[56]** Output from running the local experiment output with CPython 3.11.15 and the standard library on 12 handcrafted synthetic encounters. The fixed pre-index rule yields TP=4, FP=2, FN=2, TN=4. A prohibited post-index reconciliation field constructed from the synthetic target yields perfect counts by construction and is rejected for all 12 rows by the availability audit. This observes deterministic fixture behavior only. It is not trained-model, patient, clinical-performance, calibration, uncertainty, fairness or utility evidence. (quan sát cục bộ từ thí nghiệm).
- **[62]** Output from the deterministic local logistic-regression gradient fixture with CPython 3.15.2 and the Python standard library. On six handcrafted synthetic rows and three fixed parameters, the analytic gradient and central finite-difference gradient have maximum absolute error 1.8947847457706501e-10, below the declared tolerance 1e-08, and the fixture exits pass. This observes implementation consistency at one fixed synthetic input only; it is not cohort, patient, clinical-performance, calibration, utility, safety, fairness or causal evidence. (quan sát cục bộ từ thí nghiệm).
- **[63]** Output from a deterministic repository-local CPython 3.15.2 standard-library run of tree_ensemble_fixture.py. On 64 invented rows generated by a two-threshold XOR rule, the fixed split contains 40 training and 24 test rows. Single-tree depth 1 has test accuracy 0.375, depths 2 and 4 have 1.0, a 31-member depth-2 bootstrap forest has test accuracy 0.875 and test log loss 0.369227197163102, and the 12-stage stump booster has test accuracy 0.5. The forest impurity and permutation importance values differ across an exact duplicate feature pair. These are deterministic fixture diagnostics only, not patient, cohort, clinical-performance, calibration, utility, safety, fairness or causal evidence. (quan sát cục bộ từ thí nghiệm).
- **[64]** The script invents a 64-row grid, XOR threshold labels, a fixed random train/test split, an exact duplicate feature, bootstrap samples, and educational tree/ensemble implementations. No row represents a patient, clinical endpoint, ASCLEPIUS feature, deployment event, or healthcare performance estimate. (mô phỏng).
- **[65]** Breiman L. Bagging Predictors. Machine Learning 24 (1996), pp. 123–140, retrieved 2026-12-13 from https://www.stat.berkeley.edu/~breiman/bagging.pdf; checked PDF pp. 1–3 (definition and motivation), p. 16 (class-probability averaging), and pp. 12–15 (why bagging works/limitations). Directly retrieved primary paper for bootstrap aggregation, voting/averaging and the variance/stability rationale. It is methodological theory only; it does not establish calibration, clinical utility, fairness or external validity. (nguồn).
- **[66]** Breiman L. Random Forests. Machine Learning 45 (2001), pp. 5–32, retrieved 2026-12-13 from https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf; checked PDF pp. 6–8 (definition, convergence and generalization framing), pp. 15–17 (bagging/OOB), and pp. 26–28 (variable importance). Directly retrieved primary paper for randomized tree ensembles, bootstrap/OOB reasoning, strength/correlation discussion and original importance measures. It does not establish healthcare performance or causal importance. (nguồn).
- **[67]** Strobl C, Boulesteix A-L, Zeileis A, Hothorn T. Bias in random forest variable importance measures: illustrations, sources and a solution. BMC Bioinformatics 8:25 (2007), retrieved 2026-12-13 from https://pmc.ncbi.nlm.nih.gov/articles/PMC1796903/; checked HTML sections Background, Methods, ‘Random forest variable importance measures’, ‘The Gini importance’, and ‘The permutation accuracy importance’. Open-access methodological analysis of bias in random-forest importance under predictor scale/cardinality and correlation. It is not patient or ASCLEPIUS evidence and does not make importance causal. (nguồn).
- **[68]** Lundberg SM, Lee S-I. A Unified Approach to Interpreting Model Predictions. NeurIPS 30 (2017), pp. 4765–4774, retrieved 2026-12-13 from https://proceedings.neurips.cc/paper_files/paper/2017/file/8a20a8621978632d76c43dfd28b67767-Paper.pdf; checked PDF §2 ‘Additive Feature Attribution Methods’, Definition 1 (p. 4766), and §3/Theorem 1 (pp. 4767–4768). Directly retrieved SHAP paper for additive attribution, coalition semantics and uniqueness under stated properties. It does not establish causal effects, calibration, fairness or clinical justification. (nguồn).
- **[69]** Janzing D, Minorics L, Blöbaum P. Feature relevance quantification in explainable AI: A causal problem. AISTATS 2020, PMLR 108:1548–1558, retrieved 2026-12-13 from https://proceedings.mlr.press/v108/janzing20a/janzing20a.pdf; checked PDF abstract, §2 (pp. 1549–1551), and §3 (pp. 1551–1553) on causal/interventional relevance. Directly retrieved methodological paper distinguishing predictive attribution from causal feature relevance. It contains no healthcare deployment evidence. (nguồn).
- **[70]** scikit-learn User Guide, ‘1.10 Decision Trees’, retrieved 2026-12-13 from https://scikit-learn.org/stable/modules/tree.html; checked HTML headings ‘1.10.1 Classification’, ‘1.10.2 Regression’, ‘1.10.3 Tree algorithms: ID3, C4.5, C5.0 and CART’, and ‘1.10.7 Mathematical formulation’. Open technical documentation cross-check for CART-style recursive partitioning, impurity criteria, leaf outputs and capacity/pruning terminology. Documentation is theory/implementation guidance, not clinical evidence. (nguồn).
- **[71]** scikit-learn User Guide, ‘1.11.2 Gradient-boosted trees’ and ‘1.11.3 Gradient Boosting regression’, retrieved 2026-12-13 from https://scikit-learn.org/stable/modules/ensemble.html; checked HTML headings on additive stagewise fitting, learning rate, number of estimators, subsampling, tree depth and early stopping. Open technical documentation cross-check for gradient-boosted tree capacity and regularization controls. It does not show that boosting improves ASCLEPIUS or any clinical outcome. (nguồn).
