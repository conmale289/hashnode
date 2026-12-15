---
title: "Chương 7: Khi xác suất thay đổi theo bằng chứng"
datePublished: 2026-12-15T04:47:59.247Z
cuid: cmxo80krr000008jm42rla9dq
slug: predictive-healthcare-ch007
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Lan vẫn đứng cạnh bảng trắng sau khi cuộc họp về những đường biến thiên cá nhân đã kết thúc. Trên bảng còn hai dãy số giả lập của buổi trước. Cô không nhìn vào chúng nữa mà nhìn vào ô nhỏ tôi đã viết ở góc: “biến cố hiếm”.

— Nếu cảnh báo hiện lên, thì thường có nghĩa là biến cố sẽ xảy ra không? — cô hỏi.

Minh đặt chiếc máy tính bảng xuống bàn. Cậu không mang theo một báo cáo hay mô hình mới; lần này chỉ là một câu hỏi về cách đọc kết quả.

— Nếu độ nhạy cao thì phần lớn ca có biến cố sẽ được báo trước — cậu nói. — Em nghĩ có thể người nghe sẽ hiểu là cảnh báo dương tính khá đáng tin.

— “Phần lớn ca có biến cố” và “phần lớn cảnh báo có biến cố” có vẻ gần nhau — Lan nói. — Nhưng chúng ta đang hỏi hai câu khác nhau phải không?

Tôi gật đầu. Cô đã chỉ đúng chỗ cần tách. Trong một bài toán dự báo nhị phân, độ nhạy hỏi kết quả của phép phân loại khi đã biết trạng thái biến cố; giá trị dự báo dương hỏi trạng thái biến cố khi đã biết kết quả dương. Đổi thứ tự điều kiện là đổi câu hỏi, dù cả hai đều dùng cùng những từ “dương tính” và “biến cố”.

— Ta có thể bắt đầu bằng một bảng đếm trước khi viết ký hiệu — tôi nói. — Nhưng phải ghi rõ đây là bài toán giả lập. Chúng ta chưa có một tỷ lệ biến cố hay một hiệu năng nào của PROMETHEUS để điền vào đó.

Tôi xóa phần góc bảng và kẻ một hình chữ nhật. Ở trên cùng, tôi ghi “10.000 trường hợp trừu tượng”. Bên dưới, hai nhánh: “có biến cố trong chân trời đã định” và “không có biến cố trong chân trời ấy”. Chúng tôi chưa điền số ngay. Trước hết phải quyết định bảng này đang đếm điều gì.

## Trước hết, ta đang đếm xác suất nào?

Trong xác suất, ta thường bắt đầu với một không gian mẫu: tập hợp những kết quả mà bài toán cho phép. Một biến cố là một tập con của không gian đó. Nếu ký hiệu \\(\\kern0pt D\\) là biến cố mục tiêu “sự kiện xảy ra trong chân trời dự báo đã định”, thì \\(\\neg D\\) là phần bù: sự kiện không xảy ra trong chân trời ấy, theo quy tắc xác định trạng thái đã chọn. Ký hiệu \\(\\kern0pt T+\\) chỉ kết quả dương của một bộ phân loại nhị phân cố định; \\(\\kern0pt T-\\) là kết quả âm.

Ta có \\(\\kern0pt D\\) và \\(\\neg D\\) không giao nhau, và trong một bài toán đã xác định đầy đủ trạng thái, chúng bao phủ không gian đang xét. Tương tự, nếu bộ phân loại luôn trả một trong hai nhãn, \\(\\kern0pt T+\\) và \\(\\kern0pt T-\\) cũng phân hoạch kết quả đầu ra. Đây là một mô hình hóa đơn giản. Trong dữ liệu thực, có thể có nhãn chưa biết, theo dõi chưa đầy đủ hoặc trường hợp không thể phân loại; khi ấy phải định nghĩa cách xử lý chúng trước khi giả vờ rằng mọi quan sát nằm trong một trong bốn ô.

Xác suất của một biến cố \\(\\kern0pt A\\), viết \\(\\kern0pt P(A)\\), là tỷ lệ hoặc mức độ khả dĩ mà ta gán cho \\(\\kern0pt A\\) trong một mô hình xác suất xác định. Nếu \\(\\kern0pt A\\) và \\(\\kern0pt B\\) cùng xảy ra, xác suất giao \\(P(A\\cap B)\\) mô tả phần không gian mẫu thỏa mãn đồng thời cả hai. Xác suất có điều kiện \\(P(A\\mid B)\\) trả lời một câu hỏi khác: trong số các trường hợp mà \\(\\kern0pt B\\) đã xảy ra, phần nào cũng có \\(\\kern0pt A\\)? Khi \\(\\kern0pt P(B)>0\\), định nghĩa là

$$
P(A\\mid B)=\\frac{P(A\\cap B)}{P(B)}.
$$

Mẫu số không phải đồ trang trí. Nó xác định ta đang chia cho nhóm nào. Nếu đặt \\(\\kern0pt A=T+\\) và \\(\\kern0pt B=D\\), ta hỏi trong số người có biến cố, bao nhiêu người được bộ phân loại đánh dấu dương. Nếu đặt \\(\\kern0pt A=D\\) và \\(\\kern0pt B=T+\\), ta hỏi trong số kết quả dương, bao nhiêu trường hợp có biến cố. Hai phân số có thể dùng cùng tử số \\(P(D\\cap T+)\\), nhưng mẫu số khác nhau: \\(\\kern0pt P(D)\\) ở câu thứ nhất và \\(\\kern0pt P(T+)\\) ở câu thứ hai.

Tôi viết hai biểu thức song song:

$$
\\underbrace{P(T+\\mid D)}\_{\\text{độ nhạy}}
\\qquad\\qquad
\\underbrace{P(D\\mid T+)}\_{\\text{giá trị dự báo dương, PPV}}.
$$

— Em đang nghĩ theo hướng “đã có biến cố thì mô hình có bắt được không” — Minh nói. — Còn câu Lan hỏi là “đã có cảnh báo rồi thì biến cố có xảy ra không”.

— Đúng — Linh nói, bước tới bảng. — Nếu ta không ghi mẫu số, một báo cáo rất dễ đặt hai con số cạnh nhau rồi khiến người đọc tưởng chúng trả lời cùng việc.

Độ nhạy là \\(P(T+\\mid D)\\): tỷ lệ kết quả dương trong những trường hợp có biến cố. Độ đặc hiệu là \\(P(T-\\mid\\neg D)\\): tỷ lệ kết quả âm trong những trường hợp không có biến cố. PPV là \\(P(D\\mid T+)\\): tỷ lệ có biến cố trong các kết quả dương. NPV là \\(P(\\neg D\\mid T-)\\): tỷ lệ không có biến cố trong các kết quả âm. Các tên gọi này thường xuất hiện cùng nhau, nhưng chúng có hai hướng điều kiện khác nhau.

Minh quay máy tính bảng về phía chúng tôi.

— Vậy câu “độ nhạy 80%” có nghĩa là tám trong mười cảnh báo sẽ đúng không?

— Không — tôi đáp. — Nó có nghĩa là tám trong mười trường hợp có biến cố được đánh dấu dương, dưới đúng quần thể, định nghĩa biến cố, chân trời và ngưỡng phân loại dùng để tính con số ấy. Câu “trong các cảnh báo dương, tám trong mười sẽ có biến cố” là PPV. Muốn suy ra câu sau, ta cần biết thêm có bao nhiêu trường hợp có biến cố và có bao nhiêu trường hợp không có biến cố, cùng tỷ lệ dương trong từng nhóm.

Lan khoanh vào chữ “đúng”.

— Và “có biến cố” phải được biết bằng một cách đáng tin. Nếu nhãn còn mơ hồ, phép chia chính xác đến mấy vẫn trả lời câu hỏi sai.

Tôi ghi nhận ý đó ở lề. Một phép tính Bayes không tự tạo ra một nhãn đúng, một mẫu đại diện hay một quy trình theo dõi đầy đủ. Nó chỉ nối những xác suất đã được định nghĩa với nhau.

## Bảng hai nhân hai: mẫu số trở nên nhìn thấy

Để bàn về cách tính, hãy dùng một tập hợp giả định gồm 10.000 trường hợp trừu tượng, không chồng lấn. Mỗi trường hợp được xếp vào đúng một phía của biến cố trong cùng một chân trời. Ta đặt tỷ lệ biến cố là 1%, độ nhạy là 80%, độ đặc hiệu là 95%. Ba con số đầu vào này chỉ minh họa phép tính. Chúng không phải tỷ lệ hay hiệu năng được đo ở bệnh viện hoặc mô hình nào.

Một phần trăm của 10.000 là 100. Vậy trong phép dựng này có 100 trường hợp \\(\\kern0pt D\\), và 9.900 trường hợp \\(\\neg D\\). Độ nhạy giả định 80% nghĩa là 80% trong 100 trường hợp biến cố được gắn nhãn \\(\\kern0pt T+\\): \\(100\\times0{,}80=80\\). Hai mươi trường hợp còn lại là âm tính giả \\(\\kern0pt T-\\): \\(\\kern0pt 100-80=20\\).

Độ đặc hiệu giả định 95% nghĩa là 95% trong 9.900 trường hợp không biến cố được gắn \\(\\kern0pt T-\\): \\(9.900\\times0{,}95=9.405\\). Năm phần trăm còn lại bị gắn \\(\\kern0pt T+\\), tức 495 dương tính giả: \\(9.900\\times0{,}05=495\\). Cộng theo hàng, \\(\\kern0pt 80+20=100\\), \\(\\kern0pt 9.405+495=9.900\\); tổng cả bảng là 10.000. Các phép cộng này kiểm tra rằng bốn ô khớp với giả định đã nêu.

| Kết quả giả định | Có biến cố \\(\\kern0pt D\\) | Không có biến cố \\(\\neg D\\) | Tổng |
|---|---:|---:|---:|
| Dương \\(\\kern0pt T+\\) | 80 (dương tính thật) | 495 (dương tính giả) | 575 |
| Âm \\(\\kern0pt T-\\) | 20 (âm tính giả) | 9.405 (âm tính thật) | 9.425 |
| Tổng | 100 | 9.900 | 10.000 |

**Bảng 7.1.** Bảng đếm giả định để minh họa phép tính xác suất; mọi số đếm và tỷ lệ đều được đặt ra cho ví dụ. Đây không phải dữ liệu PROMETHEUS, đoàn hệ, quan sát độc lập theo mốc giờ hay kết quả mô hình.

Linh chỉ vào mẫu số của từng chỉ số:

— Độ nhạy chia cho 100, tất cả trường hợp có biến cố. PPV chia cho 575, tất cả kết quả dương. Không thể lấy 80 chia cho cùng một mẫu số rồi gọi đó là cả hai chỉ số.

Cô viết:

$$
\\text{Độ nhạy}=\\frac{TP}{TP+FN}=\\frac{80}{80+20}=80\\%.
$$

$$
\\text{Độ đặc hiệu}=\\frac{TN}{TN+FP}
=\\frac{9.405}{9.405+495}=95\\%.
$$

$$
\\text{PPV}=\\frac{TP}{TP+FP}
=\\frac{80}{80+495}=\\frac{80}{575}\\approx13{,}9\\%.
$$

$$
\\text{NPV}=\\frac{TN}{TN+FN}
=\\frac{9.405}{9.405+20}=\\frac{9.405}{9.425}\\approx99{,}8\\%.
$$

Trong ví dụ này, độ nhạy 80% không đồng nghĩa với “80% cảnh báo đúng”. PPV khoảng 13,9% vì câu hỏi về cảnh báo dương chia cho tổng số cảnh báo dương, trong đó có cả 80 dương tính thật lẫn 495 dương tính giả. NPV cao cũng là kết quả của chính các giả định trong bảng, không phải bằng chứng rằng một cảnh báo âm có thể bảo đảm an toàn cho bất cứ người nào.

— Số 495 trông lớn so với 80 — Minh nói. — Nhưng nó đến từ nhóm 9.900 không có biến cố, vốn lớn hơn nhiều nhóm 100 có biến cố.

— Đúng. Tỷ lệ dương tính giả chỉ là 5% trong nhóm không biến cố, nhưng 5% của 9.900 vẫn là 495 — Linh đáp. — Đây là lý do tỷ lệ nền tham gia vào PPV.

Linh không nói rằng 495 cảnh báo sẽ xảy ra trong một hệ thống thật. Cả 10.000 trường hợp lẫn các tỷ lệ đều là giả định toán học. Ta chỉ có thể kết luận rằng nếu cùng lúc chấp nhận các đầu vào ấy trong cùng một phép dựng, bốn ô và các phân số sẽ có những giá trị đã tính.

## Bayes: đảo chiều câu hỏi bằng quy tắc xác suất

Ta có thể viết lại PPV bằng định nghĩa xác suất có điều kiện:

$$
P(D\\mid T+)=\\frac{P(D\\cap T+)}{P(T+)}.
$$

Tử số là xác suất vừa có biến cố vừa có kết quả dương. Từ quy tắc nhân xác suất, \\(P(D\\cap T+)=P(T+\\mid D)P(D)\\). Vì vậy:

$$
P(D\\mid T+)=\\frac{P(T+\\mid D)P(D)}{P(T+)}.
$$

Nhưng \\(\\kern0pt P(T+)\\) vẫn cần được khai triển. Mọi kết quả dương thuộc về một trong hai trường hợp: biến cố có xảy ra hoặc không xảy ra. Do đó, theo quy tắc xác suất toàn phần:

$$
P(T+)=P(T+\\cap D)+P(T+\\cap\\neg D).
$$

Áp dụng quy tắc nhân cho từng phần:

$$
P(T+)=P(T+\\mid D)P(D)+P(T+\\mid\\neg D)P(\\neg D).
$$

Đặt \\(\\pi=P(D)\\) là xác suất nền của biến cố trong quần thể và chân trời đang xét; \\(\\operatorname{Se}=P(T+\\mid D)\\) là độ nhạy; \\(\\operatorname{Sp}=P(T-\\mid\\neg D)\\) là độ đặc hiệu. Khi bộ phân loại luôn trả dương hoặc âm, \\(P(T+\\mid\\neg D)=1-\\operatorname{Sp}\\). Thay vào biểu thức PPV:

$$
\\operatorname{PPV}
=P(D\\mid T+)
=\\frac{\\operatorname{Se}\\,\\pi}
{\\operatorname{Se}\\,\\pi+(1-\\operatorname{Sp})(1-\\pi)}.
$$

Mẫu số gồm hai con đường tạo ra kết quả dương: dương tính thật từ nhóm \\(\\kern0pt D\\), và dương tính giả từ nhóm \\(\\neg D\\). Đây là quy tắc Bayes trong hình thức phù hợp với bảng hai nhân hai.

Với bảng giả định, phần dương tính thật trên toàn bộ 10.000 là \\(\\kern0pt 80/10.000=0{,}008\\), còn phần dương tính giả là \\(\\kern0pt 495/10.000=0{,}0495\\). Tổng xác suất dương là \\(\\kern0pt 575/10.000=0{,}0575\\). Chia phần giao \\(\\kern0pt 0{,}008\\) cho tổng \\(\\kern0pt 0{,}0575\\) cho kết quả \\(0{,}008/0{,}0575\\approx0{,}1391\\), tức khoảng 13,9%.

Ta cũng có thể tính PPV bằng cách thế trực tiếp các tỷ lệ giả định:

$$
\\frac{0{,}80\\times0{,}01}
{0{,}80\\times0{,}01+(1-0{,}95)(1-0{,}01)}
=\\frac{0{,}008}{0{,}008+0{,}0495}
=\\frac{0{,}008}{0{,}0575}
\\approx0{,}1391.
$$

Các mẫu số ở đây rất cụ thể: \\(\\kern0pt 0{,}01\\) là xác suất biến cố giả định trước khi xét kết quả; \\(\\kern0pt 0{,}008\\) là khối lượng xác suất vừa có biến cố vừa dương; \\(\\kern0pt 0{,}0495\\) là khối lượng xác suất không biến cố nhưng vẫn dương. Nếu thay đổi quần thể, cách chọn thời điểm dự báo, chân trời, ngưỡng phân loại hoặc cách xác định biến cố, những đầu vào có thể cần thay đổi.

NPV được suy ra theo chiều âm:

$$
\\operatorname{NPV}=P(\\neg D\\mid T-)
=\\frac{\\operatorname{Sp}(1-\\pi)}
{(1-\\operatorname{Se})\\pi+\\operatorname{Sp}(1-\\pi)}.
$$

Ở tử số là phần vừa không biến cố vừa âm; mẫu số cộng thêm các trường hợp âm tính giả từ nhóm có biến cố. Với ví dụ, \\(0{,}95\\times0{,}99=0{,}9405\\); phần âm tính giả là \\(0{,}20\\times0{,}01=0{,}002\\). Do vậy \\(0{,}9405/(0{,}9405+0{,}002)=0{,}9405/0{,}9425\\approx0{,}9979\\). Một lần nữa, đó là kết quả của các giả định, không phải một kết luận lâm sàng.

Tôi viết dưới bảng:

> “Độ nhạy: trong nhóm có biến cố, bao nhiêu phần trăm cho kết quả dương?”
>
> “PPV: trong nhóm kết quả dương, bao nhiêu phần trăm có biến cố?”

Đây là cách đọc hữu ích để giữ đúng mẫu số. Cùng một bộ số liệu có thể được hỏi theo cả hai hướng, nhưng không có phép đảo đơn giản nào cho phép bỏ qua tỷ lệ nền. Một giá trị như 80% chỉ nói được điều gì khi biết nó đang điều kiện trên nhóm nào.

## Xác suất nền và giới hạn vận chuyển

Lan nhìn con số 13,9% rồi hỏi:

— Nếu ta giữ độ nhạy và độ đặc hiệu ở mức đã giả định, nhưng biến cố ít phổ biến hơn nữa, điều gì xảy ra với PPV?

Trong công thức, giảm \\(\\pi\\) làm giảm phần \\(\\operatorname{Se}\\pi\\) ở tử số; đồng thời làm tăng trọng lượng tương đối của nhóm không biến cố trong mẫu số. Nếu giữ nguyên hai tỷ lệ có điều kiện, PPV giảm khi xác suất nền giảm. Theo công thức NPV, trong cùng điều kiện, phần không biến cố chiếm tỷ trọng lớn hơn và NPV tăng. Đây là hệ quả đại số khi cố định độ nhạy và độ đặc hiệu, không phải bằng chứng rằng hai tỷ lệ ấy sẽ giữ nguyên khi chuyển mô hình sang một cơ sở, quần thể hay quy trình khác.

— Vậy ta không thể lấy một tỷ lệ chung của bệnh viện rồi thế vào đây? — Minh hỏi.

— Không thể tùy tiện — tôi nói. — \\(\\pi\\) phải thuộc đúng đơn vị và chân trời mà ta đang dự báo. Nếu ta đếm người, mẫu số là người. Nếu ta đếm lần khám, mẫu số là lần khám. Nếu thiết kế dùng các mốc dự báo mỗi giờ, một người có thể đóng góp nhiều mốc; khi ấy ta phải định nghĩa chính xác mốc nào đủ điều kiện, sự kiện nào được gán cho mốc đó, và theo dõi đến đâu.

Một tỷ lệ biến cố tính theo năm cho bệnh nhân nhập viện không tự động bằng xác suất biến cố trong một cửa sổ sáu giờ ở các landmark đủ điều kiện. Hai phép tính có thể khác đơn vị, thời gian theo dõi và quy tắc loại trừ. Với PC001, các yếu tố này chưa được đưa vào một đoàn hệ có dữ liệu; vì vậy không có tỷ lệ nền để điền vào công thức.

Linh bổ sung:

— Và nếu cùng một người tạo nhiều mốc giờ, những hàng đó có thể phụ thuộc nhau. Bảng 10.000 trường hợp của ta chỉ là các trường hợp trừu tượng, tách biệt cho mục đích đếm. Không nên gọi nó là 10.000 landmark độc lập của PROMETHEUS.

Tôi gạch chân chữ “trừu tượng”. Đó là giới hạn quan trọng của hình minh họa. Ta có thể dùng số đếm để dạy cách chia và cách Bayes kết nối các điều kiện, nhưng không thể lặng lẽ biến chúng thành dữ liệu lâm sàng, ước lượng tần suất hay benchmark.

Độ nhạy và độ đặc hiệu cũng không phải hằng số tự nhiên của tên một mô hình. Chúng được ước lượng dưới một định nghĩa đích, một mẫu, một quy trình xác định nhãn và một ngưỡng. Khi những điều ấy đổi, tỷ lệ quan sát được có thể đổi. Bayes cho ta phép nối chính xác giữa các xác suất đầu vào trong mô hình; nó không chứng minh các xác suất ấy đã được đo đúng, có thể vận chuyển sang nơi khác, được hiệu chỉnh, hoặc đem lại lợi ích trong chăm sóc.

## Cùng một cập nhật dưới dạng odds

Linh viết lên cạnh bảng hai chữ “odds” và “xác suất”.

— Ta có thể diễn đạt cập nhật bằng odds để nhìn phần bằng chứng đóng góp riêng không? — cô hỏi.

Được. Nếu xác suất trước khi thấy kết quả là \\(\\pi=P(D)\\), odds trước bằng xác suất biến cố chia cho xác suất không biến cố:

$$
\\text{prior odds}=\\frac{\\pi}{1-\\pi}.
$$

Likelihood ratio dương so sánh xác suất nhận kết quả dương khi có biến cố với xác suất nhận kết quả dương khi không có biến cố:

$$
LR^+=\\frac{P(T+\\mid D)}{P(T+\\mid\\neg D)}
=\\frac{\\operatorname{Se}}{1-\\operatorname{Sp}}.
$$

Quy tắc odds cho cùng kết quả như Bayes:

$$
\\text{posterior odds}
=\\text{prior odds}\\times LR^+.
$$

“Posterior” chỉ có nghĩa là sau khi cập nhật bằng kết quả đã thấy; nó không hàm ý xác suất chắc chắn, chẩn đoán, hay quyết định điều trị.

Trong ví dụ giả định, odds trước là \\(\\kern0pt 0{,}01/0{,}99=1/99\\). \\(\\kern0pt LR^+=0{,}80/(1-0{,}95)=0{,}80/0{,}05=16\\). Sau kết quả dương, odds là \\((1/99)\\times16=16/99\\). Đổi odds thành xác suất bằng \\(\\kern0pt o/(1+o)\\), với \\(\\kern0pt o\\) là odds sau cập nhật:

$$
\\frac{16/99}{1+16/99}
=\\frac{16/99}{115/99}
=\\frac{16}{115}
\\approx0{,}1391.
$$

Kết quả trùng với PPV lấy từ bảng: \\(80/575=16/115\\approx13,9\\%\\). Hai cách biểu diễn không phải hai bằng chứng độc lập; chúng là hai đường viết cùng phép tính.

Nếu kết quả là âm, likelihood ratio âm là:

$$
LR^-=\\frac{P(T-\\mid D)}{P(T-\\mid\\neg D)}
=\\frac{1-\\operatorname{Se}}{\\operatorname{Sp}}.
$$

Với những giả định đang dùng, \\(LR^-=0{,}20/0{,}95\\approx0{,}2105\\). Ta có thể nhân odds trước với \\(\\kern0pt LR^-\\) rồi đổi về xác suất nếu muốn tìm xác suất biến cố sau kết quả âm. Cách tính ấy tương ứng với \\(1-\\operatorname{NPV}\\) trong cùng bài toán hai trạng thái, không biến một kết quả âm thành bảo đảm rằng biến cố không thể xảy ra.

Minh xem lại phép biến đổi.

— Vậy likelihood ratio đo mức thay đổi của odds do kết quả, còn PPV vẫn phụ thuộc vào odds trước.

— Chính xác — tôi nói. — Một \\(\\kern0pt LR^+\\) lớn không thể tự nó cho biết xác suất sau xét nghiệm nếu ta chưa biết xác suất trước và chưa chắc các tỷ lệ có điều kiện phù hợp với quần thể đó.

Không có \\(\\kern0pt LR^+\\) nào được biết cho PC001. Số 16 chỉ thuộc ví dụ giả định vừa dựng. Ta không có cơ sở để gọi đó là sức mạnh bằng chứng của PROMETHEUS, hay gán ý nghĩa cho một tín hiệu ngoài bảng.

## Tín hiệu dương không phải là quyết định

Lan quay lại câu hỏi mở đầu:

— Nếu một nhóm nghiên cứu sau này tính được PPV, con số đó sẽ tự nói cho bác sĩ biết phải làm gì không?

— Không. PPV mô tả một xác suất có điều kiện dưới một thiết kế và dữ liệu xác định — tôi nói. — Nó không chọn ngưỡng hành động, không cân bằng hậu quả của bỏ sót với hậu quả của cảnh báo không cần thiết, và không chứng minh một quy trình có thể vận hành an toàn.

Một hệ thống hỗ trợ quyết định cần nhiều câu hỏi khác ngoài xác suất: ai là người nhận thông tin, ở thời điểm nào, có thể làm gì tiếp theo, cảnh báo có trùng lặp không, điều gì xảy ra khi dữ liệu thiếu hoặc dịch vụ lỗi, và ai chịu trách nhiệm xem xét. Những câu hỏi ấy thuộc một chính sách và quy trình được đánh giá riêng; bảng Bayes không quyết định thay cho nhóm lâm sàng.

— Vì thế em sẽ không ghi “cảnh báo dương nghĩa là nguy cơ cao” chỉ vì một bảng minh họa cho ra 13,9% — Minh nói.

— Cũng không ghi “âm tính là an toàn” dựa vào 99,8% — Lan thêm vào. — Ta chưa có ước lượng nào cho hệ thống, và ngay cả xác suất đã ước lượng cũng chưa phải chỉ dẫn chăm sóc.

Tôi không sửa câu nào trên bảng. Chúng tôi đã đi từ một câu nói nghe có vẻ hiển nhiên — “độ nhạy cao thì cảnh báo thường đúng” — đến việc xác định rõ hai điều kiện và hai mẫu số. Nhưng phép tính chỉ giải quyết phần toán học của một câu hỏi được định nghĩa. Nó không khép lại khoảng trống dữ liệu của chúng tôi.

PC001 vẫn là ứng viên nghiên cứu sơ bộ: chưa có tập dữ liệu hay đoàn hệ được chọn, chưa có mô hình huấn luyện, chưa có độ nhạy, độ đặc hiệu, PPV, NPV, likelihood ratio hoặc calibration đo được, chưa có ngưỡng và cũng chưa có đánh giá lâm sàng. Những con số của phần này chỉ dùng để diễn giải xác suất. Không có phần mềm hay mô hình nào được chạy; các phép tính trong bảng được thực hiện bằng tay từ đầu vào giả định.

## Một liên hệ còn bỏ ngỏ

Minh thu chiếc máy tính bảng lại.

— Nếu sau này một đặc trưng thường xuất hiện trước biến cố, nó có thể giúp dự báo ngay cả khi ta không biết nó gây ra biến cố — cậu nói.

— Có thể — Linh đáp. — Nhưng một đặc trưng thứ ba cũng có thể làm cả hai thứ cùng xuất hiện. Ta cần vẽ rõ những mũi tên giả định trước khi kể một câu chuyện nhân quả.

Lan nhìn bảng hai nhân hai.

— Hôm nay ta đã tách “có liên quan đến cảnh báo” khỏi “xác suất biến cố sau cảnh báo”. Lần tới, tôi muốn tách “cùng xuất hiện” khỏi “gây ra”.

Tôi đặt bút xuống cạnh chữ \\(\\kern0pt D\\). Một xác suất có điều kiện mô tả mối liên hệ theo câu hỏi ta đã đặt; nó không tự xác định cơ chế tạo ra mối liên hệ ấy. Nếu một biến được ghi nhận thường đi cùng kết quả, ta vẫn phải hỏi liệu quan hệ đó có bị một nguyên nhân chung, cách chọn mẫu, hoặc quá trình quan sát làm lệch hay không. Chưa có đặc trưng nào được chọn cho PC001, nên đây mới là hướng điều tra, không phải kết luận.

Linh bắt đầu vẽ một nút thứ ba ở phía trên, giữa hai ô. Cuộc họp chuyển sang câu hỏi khác: nếu đặc trưng và biến cố cùng xuất hiện, điều gì còn có thể đứng phía sau cả hai?

## Tài liệu tham khảo và đọc thêm

- Altman và Bland, *Diagnostic tests 2: predictive values* (1994), về giá trị tiên đoán dương và âm. https://doi.org/10.1136/bmj.309.6947.102
