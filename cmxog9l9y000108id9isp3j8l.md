---
title: "Chương 04. Một xác suất chưa phải lời khuyên"
datePublished: 2026-12-15T08:38:56.739Z
cuid: cmxog9l9y000108id9isp3j8l
slug: ch-ng-04-m-t-x-c-su-t-ch-a-ph-i-l-i-khuy-n
tags: artificial-intelligence, machine-learning, healthcare

---

Buổi sáng sau cuộc họp về label protocol, Tuấn gửi một bản phác dashboard qua nhóm chat. Ở góc màn hình có một ô lớn ghi `0.82`, bên dưới là dòng nhỏ “risk”. Anh muốn dùng nó trong buổi demo nội bộ cuối tuần, như một cách cho mọi người thấy nhóm vẫn đang xây một hệ thống dự báo dù chưa thể khóa outcome.

Tôi gọi Linh vào phòng họp. Lan đã ngồi ở đó, bút còn mở trên cuốn sổ. Tuấn cắm laptop vào màn hình.

“Con số này từ đâu?” tôi hỏi.

“Mock-up thôi,” anh đáp. “Tôi lấy đại một giá trị để minh họa. Nếu để trống, người xem lại nghĩ chúng ta chưa có gì.”

“Vậy mình phải giúp họ hiểu đúng cái ô đó,” Lan nói. “Một người nhìn thấy 0.82 sẽ làm gì tiếp theo?”

Tuấn nhìn lại mock-up. “Trong demo thì có lẽ họ chỉ hỏi score nghĩa là gì.”

“Thế thì ta nên trả lời câu hỏi ấy trước khi để con số chiếm cả màn hình.” Tôi kéo ghế tới bảng trắng. “Một số xác suất có thể mô tả mức độ tin vào một outcome dưới các giả định nhất định. Nó chưa tự nói người dùng phải làm gì.”

Tôi gạch một đường dưới chữ `0.82`. Hôm trước, câu hỏi của chúng tôi là outcome nào được dự báo và trong horizon bao lâu. Câu hỏi mới nối tiếp ngay sau đó: khi đã có một dự báo xác suất, xác suất ấy được hình thành thế nào, và điều gì cho phép biến nó thành một hành động?


![Bên trái: 10000 người sàng lọc, 100 có bệnh; 90 dương tính thật, 10 âm tính giả, 495 dương tính giả, 9405 âm tính thật; trong 585 ca dương tính chỉ 90 ca có bệnh (khoảng 0.154). Bên phải: giá trị tiên đoán dương tăng theo tỉ lệ mắc trước xét nghiệm và theo độ đặc hiệu; điểm ví dụ nằm ở prevalence 1%.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/fb79b6b7-2799-4d22-a82e-1e802eb72532.png)

*Hình 4. Cùng độ nhạy 0.90 và độ đặc hiệu 0.95, xác suất có bệnh sau khi dương tính chỉ khoảng 0.154 khi prior là 1%: prior kéo posterior. Các con số là ví dụ tự đặt để minh hoạ phép tính.*

## Prior, likelihood và posterior

Giả sử $Y$ là một outcome nhị phân, chẳng hạn outcome được định nghĩa là xảy ra hoặc không xảy ra trong một khoảng thời gian cụ thể. Gọi $X$ là thông tin quan sát được tại thời điểm dự báo. Xác suất có điều kiện $P(Y\mid X)$ trả lời câu hỏi: trong những trường hợp có thông tin $X$, tỷ lệ hoặc xác suất của outcome $Y$ là bao nhiêu theo mô hình xác suất đang xét.

Bayes theorem liên hệ xác suất sau khi quan sát $X$ với xác suất trước đó và khả năng quan sát $X$ trong từng lớp:

$$
P(Y\mid X)=\frac{P(X\mid Y)P(Y)}{P(X)}.
$$

Trong bài toán hai lớp, mẫu số được khai triển thành:

$$
P(X)=P(X\mid Y)P(Y)+P(X\mid \neg Y)P(\neg Y).
$$

$P(Y)$ là prior probability, hay xác suất trước khi đưa bằng chứng $X$ vào phép tính. $P(X\mid Y)$ là likelihood của bằng chứng trong những trường hợp có outcome. $P(Y\mid X)$ là posterior probability sau khi cập nhật bằng chứng. Ba đại lượng có quan hệ với nhau nhưng không thể thay thế cho nhau. (Nguồn 41)

“Vậy sensitivity là $P(X\mid Y)$?” Linh hỏi.

“Nếu $X$ ở đây có nghĩa test cho kết quả dương, đúng. Sensitivity là xác suất test dương trong nhóm có outcome. Câu hỏi khác là trong số những người nhận kết quả dương, bao nhiêu người thực sự thuộc nhóm outcome? Đó là positive predictive value, hay PPV, tức $P(Y\mid X)$.” Tôi viết hai mũi tên trên bảng, một mũi từ outcome sang test result, một mũi ngược lại.

Nhầm hai chiều điều kiện là nhầm câu hỏi. Sensitivity cao không tự có nghĩa rằng phần lớn kết quả dương là thật. PPV còn phụ thuộc prevalence, tức tỷ lệ outcome trong population đang xét. Cùng một sensitivity và specificity nhưng prevalence khác thì PPV có thể khác. (Nguồn 41)

Một mô hình dự báo cũng không nhất thiết là một xét nghiệm nhị phân. Nó thường trả một score liên tục, rồi người thiết kế hoặc workflow áp một rule để chia vùng hành động. Nhưng khi muốn diễn giải score như xác suất, câu hỏi về điều kiện, population và prevalence vẫn quan trọng. Nếu chưa xác định cohort, outcome và horizon như ở buổi trước, ta chưa có nền để gọi một score cụ thể là nguy cơ của ai trong thời gian nào.

“Cho em một ví dụ mà nhìn ra được chuyện base rate,” Tuấn nói. Anh đã mở tab sửa dashboard, không còn nhìn con số 0.82 nữa.

Tôi chọn ví dụ bằng tần số tự nhiên thay vì bắt đầu bằng phân số. Toàn bộ con số tiếp theo là giả định tổng hợp để kiểm tra số học, không phải prevalence, xét nghiệm hay hiệu năng của ASCLEPIUS.

## Một bảng đếm giả định

Hãy tưởng tượng 10.000 trường hợp không gắn với bệnh nhân thật. Ta giả định prevalence của outcome là 1%, sensitivity của một bộ phân loại là 90%, và specificity là 95%. Những giá trị này chỉ là đầu vào minh họa. Chúng không được ước lượng từ dữ liệu lâm sàng. (Nguồn 47)

Một phần trăm của 10.000 là 100 trường hợp thuộc outcome. Còn 9.900 trường hợp không thuộc outcome.

- Trong 100 trường hợp có outcome, sensitivity 90% cho 90 kết quả dương thật và 10 âm tính giả.
- Trong 9.900 trường hợp không có outcome, specificity 95% cho 9.405 kết quả âm thật.
- Năm phần trăm còn lại của nhóm âm tính là 495 kết quả dương giả.

Ta có thể đặt các con số vào bảng:

| Trạng thái giả định | Kết quả dương | Kết quả âm | Tổng |
|---|---:|---:|---:|
| Outcome có mặt | 90 | 10 | 100 |
| Outcome không có mặt | 495 | 9.405 | 9.900 |
| Tổng | 585 | 9.415 | 10.000 |

Trong ví dụ này, tổng số kết quả dương là $90+495=585$. PPV bằng tỷ lệ kết quả dương thật trong tất cả kết quả dương:

$$
\operatorname{PPV}=\frac{90}{90+495}=\frac{90}{585}\approx 0.1538=15.38\%.
$$

Con số này khác 90% sensitivity. 90% trả lời “trong nhóm có outcome, bao nhiêu kết quả dương?”. Khoảng 15.38% trả lời “trong nhóm nhận kết quả dương, bao nhiêu trường hợp có outcome?” Hai câu hỏi đảo hướng điều kiện, nên không có gì mâu thuẫn khi giá trị khác nhau. (Nguồn 46; 47)

Có thể kiểm tra cùng phép tính bằng công thức Bayes. Gọi test positive là $X$. Ta có $P(X\mid Y)=0.90$, $P(Y)=0.01$, và $P(X\mid\neg Y)=1-0.95=0.05$. Khi đó:

$$
P(Y\mid X)=
\frac{0.90\times 0.01}
{(0.90\times 0.01)+(0.05\times 0.99)}
=\frac{0.009}{0.0585}
\approx 0.1538.
$$

Mẫu số là xác suất nhận kết quả dương từ cả hai cách: có outcome và test dương, hoặc không có outcome nhưng test dương. Trong 10.000 trường hợp, hai nhánh ấy lần lượt là 90 và 495. Công thức và bảng đếm cho cùng kết quả. Bài học ở đây là phép tính phụ thuộc vào giả định prevalence, sensitivity và specificity; thay một giả định sẽ thay posterior. (Nguồn 41; 46)

“Vậy nếu population khác, cùng test có thể dẫn đến một PPV khác?” Tuấn hỏi.

“Đúng. Nếu giữ sensitivity và specificity cố định mà tăng prevalence, tỷ lệ dương thật trong các kết quả dương thường tăng. Nếu giảm prevalence, kết quả dương giả có thể chiếm tỷ trọng lớn hơn. Vì vậy PPV không thể được chuyển từ một quần thể sang quần thể khác mà không xem lại base rate và các điều kiện áp dụng.” (Nguồn 41)

Ta kiểm tra điều đó bằng một phép tính thứ hai, vẫn chỉ trên 10.000 trường hợp giả định. Lần này prevalence là 10%, còn sensitivity và specificity vẫn lần lượt là 90% và 95%. Có 1.000 trường hợp thuộc outcome, trong đó 900 cho kết quả dương thật. Trong 9.000 trường hợp còn lại, 5% hay 450 cho kết quả dương giả. Tổng số kết quả dương là 1.350, nên PPV bằng $900/1{,}350=2/3$, khoảng 66.67%. Hai kịch bản giữ nguyên sensitivity và specificity nhưng thay prevalence từ 1% lên 10%; PPV tăng từ khoảng 15.38% lên 66.67%. Đây là so sánh phép tính trên hai bộ giả định, không phải bằng chứng rằng một mô hình hay phép đo cụ thể sẽ giữ được cùng độ nhạy và độ đặc hiệu ở hai quần thể. (Nguồn 46; 47)

Sự phụ thuộc ấy không có nghĩa sensitivity và specificity luôn bất biến giữa các nhóm hay bối cảnh. Chúng cũng có thể thay đổi theo spectrum của bệnh, thiết bị, cách lấy mẫu, tiêu chí outcome hoặc cách triển khai. Bảng đếm chỉ giữ chúng cố định để cô lập ảnh hưởng của prevalence. Nó không mô tả mọi nguồn thay đổi có thể có.

Tôi gõ nhẹ vào ô `0.82` trên mock-up. “Chỉ nhìn số này, ta chưa biết prior là gì, outcome được định nghĩa ra sao, mẫu nào đã dùng để hiệu chỉnh nó, hoặc người dùng nên làm gì. Nếu gọi nó là xác suất, phải có căn cứ để diễn giải nó theo cohort và horizon tương ứng.”

Minh bước vào giữa câu chuyện, mang theo một ly cà phê. “Nếu model ghi 0.8 thì có phải cứ mười người giống vậy sẽ có tám người gặp outcome không?”

“Đó là cách diễn giải ta kỳ vọng từ một dự báo xác suất đã được calibration tốt trong population phù hợp,” tôi đáp. “Nhưng con số output đơn lẻ không chứng minh điều đó. Calibration phải được kiểm tra bằng cách so các xác suất dự đoán với tần suất outcome quan sát trên dữ liệu đánh giá thích hợp, theo định nghĩa outcome và horizon đã khóa. Một guideline thẩm định model có thể yêu cầu xem xét calibration, nhưng không xác nhận calibration của bất kỳ model cụ thể nào.” (Nguồn 42)

“Và nếu chưa có model hay cohort?” Lan hỏi.

“Ta không thể nói output đó phản ánh xác suất thực tế. Ta chỉ có thể trình bày nó như giá trị minh họa nếu ghi rõ giả định.”

Minh gật đầu, rồi nhìn lại dòng `risk` trên màn hình. “Thế 0.82 này không nên đứng một mình.”

“Ít nhất cần nói rõ nó là gì, thuộc outcome nào, trong horizon nào, dành cho population nào và căn cứ nào cho cách diễn giải.”

## Xác suất không tự chọn hành động

Lan kéo bảng về phía mình. “Ngay cả khi xác suất được calibration, ai quyết định điều gì xảy ra khi score vượt một ngưỡng?”

Đó là ranh giới giữa dự báo và quyết định. Dự báo mô tả một phân phối bất định về outcome theo thông tin đầu vào và model. Quyết định chọn hành động dựa trên những gì xảy ra nếu chọn từng hành động. Expected utility hoặc expected loss là cách biểu diễn cấu trúc đó.

Gọi $a$ là một hành động, $y$ là một trạng thái outcome, và $L(a,y)$ là loss khi hành động $a$ được chọn trong trạng thái $y$. Với thông tin $x$, expected loss của hành động là:

$$
R(a\mid x)=\sum_y P(y\mid x)L(a,y).
$$

Nếu mục tiêu là giảm tổn thất kỳ vọng, ta chọn hành động có $R(a\mid x)$ nhỏ nhất. Nếu dùng utility thay cho loss, ta chọn hành động có utility kỳ vọng lớn nhất. Xác suất cung cấp một phần của phép tính; hậu quả của các hành động cung cấp phần còn lại. Một con số xác suất không chứa sẵn trọng số đạo đức, lâm sàng, vận hành hay chi phí nguồn lực. (Nguồn 43)

Tôi đề nghị dùng một mô hình hai lựa chọn rất nhỏ để nhìn rõ điều kiện của ngưỡng. Lựa chọn thứ nhất là “chuyển người review”, lựa chọn thứ hai là “không phát cảnh báo”. Đây chỉ là nhãn hành động trừu tượng trong ví dụ, không phải khuyến cáo chăm sóc.

Đặt $p=P(Y=1\mid x)$. Giả sử review nhầm một trường hợp không có outcome chịu loss $C_{FP}$; bỏ sót outcome khi không phát cảnh báo chịu loss $C_{FN}$. Trong ví dụ giản lược này, loss của hai quyết định đúng bằng 0. Ta có:

$$
R(\text{review}\mid x)=(1-p)C_{FP},
$$
$$
R(\text{no alert}\mid x)=pC_{FN}.
$$

Chọn review khi loss kỳ vọng của nó thấp hơn:

$$
(1-p)C_{FP}<pC_{FN}.
$$

Khai triển vế trái:

$$
C_{FP}-pC_{FP}<pC_{FN}.
$$

Cộng $pC_{FP}$ hai vế rồi chia cho tổng loss dương $C_{FP}+C_{FN}$:

$$
p>\frac{C_{FP}}{C_{FP}+C_{FN}}.
$$

Trong ví dụ số học, giả sử $C_{FP}=2$ và $C_{FN}=8$ đơn vị trừu tượng. Ngưỡng suy ra là $2/(2+8)=0.2$. Đây là kết quả toán học từ một loss table được giả định, không phải threshold y tế. (Nguồn 46; 47)

Tôi viết bên dưới công thức một danh sách các giả định: chỉ có hai hành động; chỉ có hai outcome; quyết định đúng có loss bằng không; loss sai là hằng số; xác suất $p$ có thể được diễn giải cho trường hợp đang xét; và không có chi phí nguồn lực riêng ngoài các loss đã ghi. Mỗi giả định làm bài toán gọn hơn, nhưng cũng có thể loại mất yếu tố quan trọng của workflow.

Trong một hệ thống thực, chuyển review có thể tiêu tốn thời gian chuyên gia, tạo thêm thông báo, làm gián đoạn công việc hoặc khiến người dùng bỏ qua cảnh báo sau này. Hành động xử trí có thể có nhiều hơn hai mức. Hậu quả của bỏ sót không giống nhau ở mọi tình huống. Tác động có thể phụ thuộc vào thời điểm, độ tin cậy của dữ liệu, mức độ nghiêm trọng và khả năng can thiệp. Những yếu tố đó phải được xác định bởi người có thẩm quyền và nghiên cứu phù hợp, không thể thay bằng hai hằng số 2 và 8.

Decision curve analysis là một phương pháp đánh giá prediction models theo net benefit ở một dải threshold probabilities, so với các chiến lược như hành động cho tất cả hoặc không hành động cho ai. Nó giúp đặt model trong một quyết định được nêu rõ, với trade-off giữa false positive và false negative. Phương pháp này không tự tìm ra threshold đúng khi action, population và hậu quả còn chưa xác định; nó cũng không thay thế đánh giá triển khai phù hợp. (Nguồn 43)

“Em muốn threshold nào?” Tuấn hỏi Lan.

“Chưa có câu trả lời,” cô nói. “Tôi chưa biết score nhắm outcome nào, ai sẽ thấy nó, họ có thể làm gì, và số lượng review sẽ ảnh hưởng ca trực ra sao. Nếu tôi nêu một con số lúc này, mọi người có thể nhầm nó là một khuyến nghị.”

“Tôi không cần cô chọn ngưỡng trong buổi này,” tôi nói. “Ta chỉ cần bảo vệ ranh giới giữa output mô hình và hành động. Sau khi xác định intended use, outcome và workflow, nhóm mới có thể cùng phân tích lợi ích, tác hại và chi phí. Threshold là một quyết định thiết kế có điều kiện, không phải hằng số của Bayes.” (Nguồn 43)

## Khi hệ thống nên chuyển lượt

“Thế còn trường hợp xác suất cao nhưng dữ liệu đầu vào thiếu?” Minh hỏi.

Ta có thể xây một hành động thứ ba: abstain, hay từ chối đưa ra kết luận tự động và chuyển sang review. Trong selective prediction, hệ thống chỉ đưa output cho một phần trường hợp đáp ứng điều kiện tin cậy đã thiết kế; phần còn lại được chuyển tiếp hoặc để người có chuyên môn đánh giá. Điều này tạo trade-off giữa coverage, hiệu năng đo được và chi phí handoff. Việc thêm nút “review” không chứng minh rằng policy an toàn. Cần định nghĩa trường hợp nào kích hoạt abstention, ai nhận ca, họ nhận được thông tin gì và cách đánh giá cả những trường hợp đã chuyển. (Nguồn 44)

Một output có thể cần dừng lại khi thiếu predictor thiết yếu, timestamp không cho phép xác định availability, evidence mâu thuẫn, hoặc dữ liệu rõ ràng nằm ngoài điều kiện đã đánh giá. Những ví dụ này là các lựa chọn thiết kế cần được làm cụ thể cho một hệ thống; chúng không phải policy đã được kiểm chứng cho ASCLEPIUS.

Lan chỉ vào mock-up. “Nếu công cụ đưa ra một gợi ý, người dùng phải có thể xem cơ sở của nó. Tôi cũng cần biết trường hợp nào được chuyển tới ai.”

Tôi đồng ý. Hướng dẫn Clinical Decision Support Software của FDA Hoa Kỳ nêu các tiêu chí liên quan tới việc chuyên gia y tế có thể độc lập xem xét cơ sở của một số khuyến nghị, gồm intended use, người dùng và population, input, phương pháp phát triển và validation, cùng thông tin về những gì đã biết và chưa biết. Đây là hướng dẫn gắn với phạm vi pháp lý và chức năng cụ thể tại Hoa Kỳ; việc nhắc tới nó không quyết định phân loại pháp lý của ASCLEPIUS. (Nguồn 45)

Lan không nói mọi workflow có người review đều an toàn. Cô hỏi ai có thời gian đọc căn cứ, ai chịu trách nhiệm khi nội dung mâu thuẫn, và hệ thống ghi lại điều gì sau khi người dùng bỏ qua hoặc sửa gợi ý. Đó là các câu hỏi về tổ chức công việc và quản trị, không được giải quyết chỉ bằng xác suất.

“Vậy 0.82 trong màn hình của anh là một placeholder,” tôi nói với Tuấn. “Nếu để nguyên, nó phải được ghi rõ là illustrative. Không gắn nhãn risk của bệnh nhân, không mô phỏng một bệnh cụ thể, không có nút hành động đi kèm.”

Tuấn sửa chữ dưới con số thành “Illustrative probability — giả định giáo dục; intended use và outcome chưa xác định”. Anh gỡ màu đỏ khỏi ô score. “Nhìn ít giống sản phẩm hơn, nhưng ít gây hiểu sai hơn.”

“Prototype không nhất thiết phải giả vờ đã biết điều ta chưa biết,” Lan nói. “Tôi có thể review cách trình bày này nếu người xem thấy ngay giới hạn và không có quyết định chăm sóc tự động.”

Sự đồng ý đó chỉ áp dụng cho mock-up giáo dục trong câu chuyện. Nó không phải phê duyệt lâm sàng, bằng chứng clinical utility hay quyết định cho phép triển khai. Không có model thật phía sau con số, không có cohort đã khóa, và cũng chưa có probability được calibration. (Nguồn 47)

## Con số quay lại đúng vị trí

Trước khi rời phòng, Linh mở script phép tính đã chạy trên các hằng số giả định. Output ghi 90 true positive, 10 false negative, 495 false positive và 9.405 true negative. PPV là khoảng 15.38%; ngưỡng trong mô hình hai hành động là 0.2. Các giá trị trùng với phép tính trên bảng. (Nguồn 46)

Lần chạy này chỉ xác nhận chương trình thực hiện đúng phép nhân và phép chia với đầu vào được nhập. Nó không tạo model, không đo prevalence, sensitivity hay specificity, không kiểm tra calibration, không định lượng harm, và không ước lượng utility. Hai ví dụ ấy trả lời hai câu hỏi nhỏ: Bayes cập nhật bằng chứng ra sao khi prior đã được nêu, và loss giả định tạo ra threshold nào trong một bài toán tối giản. Chúng không trả lời workflow nào phù hợp cho một population lâm sàng.

Tuấn lưu một ảnh mock-up trong bộ slide demo, không ghi nó là kết quả của hệ thống. Nhóm thống nhất rằng nếu tiếp tục trình bày, caption phải giữ nguyên giả định và quyền review của con người. Lan đồng ý xem bản prototype như một tài liệu giải thích, với điều kiện mọi quyết định luôn được mô tả là hỗ trợ chứ không phải chẩn đoán.

Tôi quay lại milestone của tuần. Chúng tôi vẫn chưa biết outcome nào có ý nghĩa cho một intended use cụ thể, hoặc người dùng tương lai sẽ có thể hành động theo cách nào. Khi những lựa chọn ấy còn mở, xác suất chỉ là phần giữa của một lập luận. Nó cần một câu hỏi được định nghĩa trước, bằng chứng cho cách diễn giải, và một người chịu trách nhiệm cho hành động sau đó.

Trên màn hình, ô `0.82` vẫn còn. Nhưng dòng chữ bên dưới không còn là `risk`.

## Tài liệu tham khảo

- **[41]** Altman DG, Bland JM. Diagnostic tests 2: Predictive values. BMJ. 1994;309(6947):102. doi:10.1136/bmj.309.6947.102. https://pmc.ncbi.nlm.nih.gov/articles/PMC2540558/ (retrieved 2026-12-12), article text and predictive-values explanation. Short methodological article defining predictive values as probabilities of target status given a test result and explaining their dependence on prevalence. Its diagnostic-test framing is introductory; it does not establish model performance or prevalence for ASCLEPIUS. (nguồn).
- **[42]** Moons KGM, Wolff RF, Riley RD, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. doi:10.1136/bmj-2024-082505. https://www.bmj.com/content/388/bmj-2024-082505 (retrieved 2026-12-12), analysis domain/calibration and intended-purpose sections. Appraisal tool addressing prediction-model development/evaluation and calibration as an analysis-domain concern. It does not certify a particular model's calibration, usefulness, or safety. (nguồn).
- **[43]** Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. Med Decis Making. 2006;26(6):565–574. doi:10.1177/0272989X06295361. https://pmc.ncbi.nlm.nih.gov/articles/PMC2577036/ (retrieved 2026-12-12), introduction, decision thresholds, net benefit formulation and discussion. Primary methodological article introducing decision curve analysis and net benefit over threshold probabilities, connecting threshold to relative consequences of false-positive and false-negative decisions. The method evaluates strategies under a defined action and assumptions; it does not determine a universal clinical threshold. (nguồn).
- **[44]** Kompa B, Snoek J, Beam AL. Second opinion needed: communicating uncertainty in medical machine learning. npj Digit Med. 2021;4:4. doi:10.1038/s41746-020-00367-3. https://www.nature.com/articles/s41746-020-00367-3 (published 2021-01-05; retrieved 2026-12-12), sections on communicating uncertainty and selective prediction/abstention. Perspective on uncertainty estimation and communication in medical ML, including selective prediction with a reject/abstain option and human second opinion. It is not clinical trial evidence of a safe or effective abstention policy. (nguồn).
- **[45]** U.S. Food and Drug Administration. Clinical Decision Support Software: Guidance for Industry and Food and Drug Administration Staff. September 28, 2022. https://www.hhs.gov/guidance/sites/default/files/hhs-guidance-documents/FDA/Guidance-Clinical-Decision-Software.pdf (retrieved 2026-12-12), § IV and § V.C, criteria for independent review of basis for recommendations. United States regulatory guidance discussing clinical decision support functions and information enabling health professionals to independently review recommendation basis, including intended use, population, inputs, methods, validation, and knowns/unknowns. Regulatory status is function- and context-specific; the document does not classify ASCLEPIUS. (nguồn).
- **[46]** Output from running the local experiment output with Python 3.11.15 and the standard library. On two hypothetical 10,000-case scenarios it computes counts and PPV for prevalence 1% and 10% while sensitivity and specificity remain 90% and 95%, plus a simplified threshold 0.2 from loss units 2 and 8. This verifies arithmetic in the script only; it does not evaluate a model, clinical population, prevalence, sensitivity, specificity, calibration, workflow, or utility. (quan sát cục bộ từ thí nghiệm).
- **[47]** Fictional educational scenario with a placeholder score of 0.82 and two explicitly hypothetical 10,000-case examples using prevalence 1% and 10%, sensitivity 90%, specificity 95%, plus false-positive/false-negative loss units 2 and 8. These invented values are not patient data, a clinical test/model, estimates, or recommendations. The fictional ASCLEPIUS project has no model behind the placeholder. (mô phỏng).
