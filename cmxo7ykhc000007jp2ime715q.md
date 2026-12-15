---
title: "Chương 1: Một dự báo đến quá muộn"
datePublished: 2026-12-15T04:46:25.545Z
cuid: cmxo7ykhc000007jp2ime715q
slug: predictive-healthcare-ch001
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/03860bd6-87e1-48f0-b4de-4dce1996ab0b.png
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Một buổi chiều giữa tháng Mười năm 2026, tôi đang sửa nốt bản thiết kế cho sprint thì điện thoại rung lên.

Tin nhắn của Minh hiện trên màn hình:

— Anh Sơn ơi, em có một kết quả khá thú vị. Anh xem giúp em với.

— Lần này lại model nào đạt accuracy 99% à?

— Dạ, gần như thế thật anh.

Tôi bật cười. Minh có thói quen mở đầu bằng một con số đủ lớn để buộc người nghe phải nhìn vào notebook. Cậu gửi cho tôi một báo cáo đánh giá mô hình dự báo nguy cơ bệnh nhân trở nặng trong một khoảng thời gian xác định. Bảng chỉ số trông đẹp: accuracy gần 99% trong báo cáo hư cấu ấy, ROC-AUC cao, loss giảm đều. Đó là chi tiết của câu chuyện PROMETHEUS, không phải kết quả từ một thí nghiệm hay bệnh viện có thật.

Tôi kéo báo cáo sang màn hình lớn. Ở cuối trang có vài ví dụ Minh đánh dấu để hỏi ý kiến. Mô hình dự báo đúng rằng bệnh nhân sẽ có diễn biến xấu, nhưng một số cảnh báo xuất hiện sau khi bác sĩ đã nhận ra tình trạng bất thường.

— Em đã cho chị Lan xem chưa?

— Rồi anh. Chị ấy bảo vài cảnh báo đến muộn. Lúc hệ thống báo thì bác sĩ đã để ý bệnh nhân rồi.

Lan không ở trong cuộc gọi. Tôi chỉ có phần tóm tắt của Minh; tôi chưa thấy dữ liệu, quy trình lâm sàng hay cách Lan đánh giá những ví dụ ấy. Trong câu chuyện, nhận xét của chị là một manh mối về workflow, không phải bằng chứng về mô hình hoặc một kết luận lâm sàng.

Tôi rời tay khỏi bàn phím.

— Em định nghĩa bài toán này như thế nào?

Minh gửi thêm một đoạn mô tả dữ liệu. Tôi đọc qua rồi hỏi:

— Tại thời điểm mô hình đưa ra dự báo, các feature này đã có trong hệ thống chưa?

— Dạ, em lấy chúng từ hồ sơ bệnh nhân.

— Anh không hỏi em lấy ở đâu. Anh hỏi chúng xuất hiện lúc nào.

Minh im lặng một lúc. Tôi mở phần tạo feature trong notebook. Có một số kết quả xét nghiệm gần thời điểm biến cố. Một số trường có thể được ghi nhận sau khi bác sĩ bắt đầu can thiệp. Nhưng “gần thời điểm” không đồng nghĩa với “sau thời điểm dự báo”, và khả năng nhìn thấy một trường đáng ngờ không cho phép tôi kết luận nó đã gây ra điểm số cao.

Tôi đứng lên, cầm bút và vẽ một đường ngang trên bảng trắng.

Ở giữa, tôi đánh dấu một điểm. Bên trái là những gì hệ thống có thể đã biết. Bên phải là tương lai — hoặc ít nhất là những gì hệ thống chưa biết vào khoảnh khắc đó.

— Nếu mô hình dùng thông tin từ bên phải, dù accuracy có đẹp đến đâu, chúng ta chưa chứng minh được nó dự báo từ quá khứ.

Minh nhìn lên.

— Temporal leakage?

— Có thể. Nhưng mình chưa biết. Có thể bài toán đang nhận diện một sự kiện đã bắt đầu. Có thể dữ liệu đến sau thời điểm dự báo. Cũng có thể cảnh báo đúng nhưng cadence hoặc horizon không khớp workflow. Tối nay đừng đổi kiến trúc. Mình kiểm tra xem “dự báo” ở đây có nghĩa gì trước.

Tôi viết lên bảng ba cụm từ: **Observation Window**, **Prediction Time**, **Prediction Horizon**. Dưới đó, tôi thêm hai từ nữa: **Outcome** và **Lead Time**.

Bản báo cáo vẫn mở trên màn hình. Con số của nó chưa đổi. Câu hỏi chúng tôi cần trả lời thì đã khác.

## Bốn việc khác nhau ẩn sau một nhãn

Trong một notebook, ta có thể lấy một hàng, chạy hàm `predict`, rồi nhận được một nhãn hoặc một con số. Nhưng việc máy tính trả lời một câu hỏi không tự nói câu hỏi đó được đặt vào lúc nào. Một bộ phân loại có thể gán nhãn cho ví dụ mà ta đưa vào; bản thân từ “classification” chưa cho biết ví dụ ấy được dựng từ thông tin trước biến cố, trong lúc biến cố đang diễn ra hay sau khi mọi thứ đã kết thúc. Cách phân biệt trong phần này là quy ước làm việc cho điều tra của chúng tôi, không phải nỗ lực áp đặt một định nghĩa duy nhất cho mọi lĩnh vực.

**Classification** (phân loại) trả lời: “Ví dụ này thuộc lớp nào?” Ta có thể đưa một vector feature \\(\\kern0pt x\\) vào hàm \\(\\kern0pt f\\) và nhận nhãn \\(\\hat y\\), hoặc xác suất dự đoán \\(\\hat p\\). Phép toán không chứa sẵn lịch sử tạo ra \\(\\kern0pt x\\). Nếu mỗi ví dụ là bản tóm tắt cuối cùng của một encounter, ta vẫn phân loại được — nhưng chưa chắc đã mô phỏng được điều hệ thống biết ở một thời điểm trước đó.

**Detection** hoặc **recognition** (phát hiện hoặc nhận biết) trả lời: “Tình trạng hay sự kiện này đã hiện diện chưa?” Ví dụ, một bộ phát hiện có thể nhận ra rằng tín hiệu đang vượt ngưỡng hiện tại. Trong một số ứng dụng, detection vẫn rất hữu ích; điểm cần làm rõ là nó không tự động tương đương với lời cảnh báo về một outcome chưa xảy ra.

**Prediction** (dự báo một outcome tương lai) trả lời một câu hỏi có gắn với thời điểm: “Từ những thông tin có sẵn lúc này, outcome nào có thể xuất hiện trong một khoảng tương lai đã định?” Muốn diễn giải câu trả lời, ta phải nêu được thời điểm ra dự báo, đối tượng, dữ liệu đầu vào, outcome và khoảng nhìn về phía trước. Những lựa chọn này cũng ảnh hưởng đến việc cách dựng ví dụ có phù hợp với intended use hay không.

**Forecasting** thường nói đến việc ước lượng giá trị tương lai của một đại lượng theo thời gian, chẳng hạn giá trị tiếp theo của một chuỗi. Forecast một chỉ số sinh hiệu và ước lượng xác suất một biến cố lâm sàng là hai đầu ra khác nhau. Có thể dùng forecasting làm thành phần của một hệ thống dự báo biến cố, nhưng một dự báo giá trị không tự biến thành dự báo outcome.

Hãy hình dung một nhiệt kế đo nhiệt độ ở thời điểm \\(\\kern0pt t\\). Nếu câu hỏi là “giá trị hiện tại có vượt ngưỡng không?”, ta đang phân loại trạng thái tại thời điểm đó. Nếu câu hỏi là “nhiệt độ đã bắt đầu tăng chưa?”, ta có thể đang làm detection xu hướng hiện tại. Nếu câu hỏi là “trong sáu giờ tới có xảy ra outcome được định nghĩa trước không?”, ta đang đặt một bài toán prediction. Nếu ta ước lượng đường nhiệt độ trong sáu giờ tới, ta đang làm forecasting một chuỗi giá trị. Cùng một bộ dữ liệu có thể phục vụ những câu hỏi khác nhau; nhãn cuối cùng trong bảng không quyết định câu hỏi nào đang được trả lời.

Khi Minh nói “model dự báo nguy cơ”, tôi muốn biết nó làm phép nào trong bốn phép đó, chứ không chỉ biết hàm Python tên gì. Thông tin về outcome có thể bị đưa vào quá trình học hoặc đánh giá theo cách không được phép. [Davis và cộng sự](https://pmc.ncbi.nlm.nih.gov/articles/PMC10746313/) đề xuất một khung để xét khi nào một feature gây lo ngại về label leakage: nhịp phát dự báo, góc nhìn của dự báo và phạm vi áp dụng đều ảnh hưởng đến câu trả lời. Lịch dự báo và mục đích sử dụng quyết định thông tin nào phù hợp tại mỗi thời điểm. Vì vậy, temporal leakage là giả thuyết đáng kiểm tra, nhưng không phải cái nhãn để dán lên mọi feature liên quan đến điều trị.

## Đặt bài toán lên một trục thời gian

Một prediction cần một chiếc đồng hồ tham chiếu. Ta gọi thời điểm hệ thống phải đưa ra ước lượng là **Prediction Time**, hay \\(\\kern0pt t\\). Tại \\(\\kern0pt t\\), mô hình chỉ được dùng thông tin đã sẵn có theo intended use. Phần lịch sử được phép nhìn lại gọi là **Observation Window**. Nếu độ dài cửa sổ là \\(\\kern0pt W\\), ta có thể biểu diễn khoảng quan sát là:

$$
\[t-W,\\ t\].
$$

Khoảng thời gian tương lai mà ta quan tâm là **Prediction Horizon**, ký hiệu \\(\\kern0pt H\\):

$$
(t,\\ t+H\].
$$

Hai đầu mút không chỉ là ký hiệu trang trí. Dấu ngoặc vuông bên trái nói rằng, trong thiết kế này, ta cho phép lấy dữ liệu ở đúng mốc bắt đầu lịch sử; dấu ngoặc vuông bên phải của horizon nói rằng outcome tại \\(\\kern0pt t+H\\) vẫn được tính. Dấu ngoặc tròn ở \\(\\kern0pt t\\) nhắc rằng outcome đã xảy ra đúng trước hoặc tại mốc dự báo không còn là outcome tương lai của dự báo đó. Khi dùng những quy ước này, ta phải ghi chúng vào hợp đồng để người khác có thể tái tạo cùng một tập ví dụ.

**Outcome** là sự kiện hoặc trạng thái mà mô hình phải ước lượng. Một outcome như “trở nặng” quá rộng nếu không nói rõ điều kiện, thời điểm, cách xác nhận và trường hợp nào được xem là ngoài phạm vi. **Lead time** là độ dài từ lúc một cảnh báo được đưa ra đến mốc tham chiếu của outcome. Mốc tham chiếu cần nói rõ: thời điểm biến cố được ghi nhận, thời điểm bác sĩ nhận ra, hay thời điểm một quyết định được ghi vào hệ thống có thể khác nhau. Lead time dương chưa đủ chứng minh cảnh báo hữu ích; nó chỉ có ý nghĩa khi outcome, lịch dự báo và hành động dự kiến được định nghĩa cùng nhau.

Để gom những lựa chọn đó thành một bài toán, ta có thể mô tả mỗi ví dụ bằng landmark \\(\\kern0pt t\\), tập thông tin cho phép \\(\\mathcal{F}\_t\\), horizon \\(\\kern0pt H\\), và biến outcome:

$$
Y\_{t,H} =
\\begin{cases}
1, & \\text{nếu outcome đã định nghĩa xảy ra trong }(t,t+H\],\\\\
0, & \\text{nếu outcome không xảy ra trong khoảng đó và trạng thái quan sát cho phép kết luận.}
\\end{cases}
$$

Vế thứ hai cần thận trọng. Một bệnh nhân rời khỏi quan sát, được xuất viện, hoặc gặp một biến cố cạnh tranh trước khi horizon kết thúc không phải lúc nào cũng có thể gán nhãn 0 một cách mặc định. PC001 — hợp đồng dự báo dự thảo của PROMETHEUS — để những trường hợp này ở trạng thái cần định nghĩa theo dataset và estimand trước khi huấn luyện. Nó chỉ là một thiết kế nghiên cứu đang được xem xét, không phải protocol lâm sàng hay cho phép dùng mô hình trên người bệnh.

Nếu đầu ra là xác suất, mục tiêu có thể được viết:

$$
\\hat p\_t = \\widehat{P}\\!\\left(Y\_{t,H}=1 \\mid \\mathcal{F}\_t\\right).
$$

Ký hiệu \\(\\widehat{P}\\) nhắc rằng đây là xác suất do mô hình ước lượng, không phải outcome đã biết. \\(\\mathcal{F}\_t\\) là thông tin được phép dùng và có sẵn ở mốc \\(\\kern0pt t\\), còn \\(\\kern0pt Y\_{t,H}\\) nói về outcome trong tương lai. Công thức này chưa nói cách học xác suất, liệu nó đã calibration chưa, có phù hợp với cohort nào, hoặc có thể dùng để ra quyết định gì. Nó chỉ làm lộ ra cấu trúc câu hỏi mà notebook cần trả lời.

Một cách hiểu nghiêm ngặt hơn là xem \\(\\mathcal{F}\_t\\) như “mọi thứ hệ thống được phép biết vào lúc \\(\\kern0pt t\\)”, chứ không chỉ là các giá trị nằm trong bảng về sau. Với từng feature \\(\\kern0pt j\\), ta cần ít nhất phân biệt thời điểm sự kiện hoặc phép đo có hiệu lực với thời điểm giá trị trở nên khả dụng. Với các phép đo và quan sát hồi cứu nằm trong Observation Window, một kiểm tra đơn giản là:

$$
\\text{eligible}(x\_j,t) =
\\mathbf{1}\\!\\left(
\\text{event\\\_time}\_j \\in \[t-W,t\]
\\ \\land\\
\\text{available\\\_time}\_j \\le t
\\right).
$$

Hàm chỉ báo \\(\\mathbf{1}(\\cdot)\\) bằng 1 khi cả hai điều kiện đúng. Trong hệ thống thật, kiểm tra còn có thể cần phiên bản record, provenance, quy tắc sửa dữ liệu và timestamp cụ thể của nền tảng. Công thức ở đây là khung để hỏi đúng câu hỏi; nó không chứng minh rằng một EHR cụ thể lưu timestamp theo đúng cách này. Một kế hoạch tương lai vẫn có thể là đầu vào hợp lệ nếu hệ thống đã biết kế hoạch đó tại \\(\\kern0pt t\\) và intended use cùng Prediction Contract cho phép dùng nó; không thể loại bỏ mọi feature liên quan đến điều trị theo một quy tắc chung, vì tính phù hợp còn tùy thời điểm và mục đích dự báo. Nếu dựng ví dụ quanh outcome thay vì quanh mốc dự báo phù hợp với mục đích sử dụng, phép đánh giá có thể không còn phản ánh câu hỏi mà hệ thống cần trả lời. Đây là điều nhóm phải kiểm tra khi thiết kế ví dụ. [Sherman và cộng sự](https://pmc.ncbi.nlm.nih.gov/articles/PMC5977714/) làm việc này trên một bộ dữ liệu ICU công khai với hai tác vụ, và cho thấy cách chọn thời điểm dự báo có thể đổi đáng kể cả hiệu năng đo được lẫn giá trị sử dụng; họ khuyến nghị đánh giá bằng mốc tham chiếu không phụ thuộc vào outcome.

### Một ví dụ về thời điểm khả dụng

Giả sử — hoàn toàn để minh họa — hệ thống được yêu cầu phát điểm số lúc 14:00. Observation Window dài một giờ, tức là từ 13:00 đến 14:00, và horizon kéo dài đến 20:00. Một phép đo có `event_time = 13:40`, nhưng kết quả chỉ xuất hiện trong hệ thống lúc 14:20. Nếu ta chỉ nhìn `event_time`, phép đo có vẻ nằm trong quá khứ. Nhưng lúc 14:00, bộ phận dự báo chưa thể đọc kết quả đó; do vậy giá trị không thuộc thông tin sẵn có cho dự báo lúc 14:00. Một record khác có event time 13:50 và availability time 13:52 có thể qua được hai điều kiện thời gian của ví dụ này. Đây là ví dụ đồng hồ giả định, không mô tả bệnh nhân, quy trình xét nghiệm hay hệ thống bệnh viện thật.

Điều này cũng cho thấy vì sao “em lấy từ hồ sơ bệnh nhân” chưa trả lời câu hỏi của tôi. Hồ sơ có thể được xem nhiều ngày sau khi encounter kết thúc. Nó có thể chứa dữ liệu đã bổ sung, hiệu chỉnh, xác nhận hoặc nhập muộn. Một bản ghi có timestamp lâm sàng trước \\(\\kern0pt t\\) không nhất thiết có nghĩa là giá trị đã sẵn sàng cho phần mềm tại \\(\\kern0pt t\\). Huy sẽ giúp chúng tôi tách các mốc thời gian đó khỏi nhãn chung chung “thời gian”; còn ở đây, điều cần giữ lại chỉ là điều kiện point-in-time: feature phải tồn tại trong thông tin hệ thống có thể sử dụng tại thời điểm dự báo.

### Tại sao một feature đáng ngờ chưa phải bằng chứng leakage

Một feature gắn với điều trị hoặc với quy trình chăm sóc có thể xuất hiện gần outcome. Điều đó khiến nó đáng được xem xét, nhưng chưa đủ để kết luận nó sai. Ý nghĩa của feature phụ thuộc vào intended use, thời điểm có mặt, quan hệ của nó với outcome và việc hệ thống dự kiến hoạt động trước hay sau một quyết định chăm sóc. Một biến có thể hợp lệ trong một công cụ tổng hợp thông tin sau khi bác sĩ đã đánh giá bệnh nhân, nhưng không hợp lệ cho một cảnh báo được tuyên bố sẽ phát trước sự kiện. Nói cách khác, ta không thể lập danh sách “cấm mọi biến điều trị” rồi xem đó là kiểm soát leakage. Phải xét nhiệm vụ cụ thể và timeline cụ thể.

Tôi viết lên bảng: `event`, `measurement`, `recorded`, `available`, `ingested`. Tôi chưa biết hệ thống trong câu chuyện lưu chúng thành cột riêng hay gộp vài mốc. Tôi cũng chưa biết notebook của Minh lọc theo cột nào. Việc này chưa thể giải quyết bằng một thuật toán phức tạp hơn. Trước hết phải truy nguyên record.

## Điều gì mà accuracy không kể

Accuracy là tỷ lệ ví dụ được gán đúng nhãn theo một quy tắc phân loại đã chọn. Nó không tự mô tả thời gian lead, số lần cảnh báo lặp, xác suất có hiệu chỉnh hay việc một cảnh báo đến đủ sớm cho intended use. Nếu ví dụ được lập từ cửa sổ chồng lấn, nhiều cửa sổ từ cùng một người bệnh còn có thể phụ thuộc lẫn nhau; khi đó câu hỏi “mỗi hàng đúng hay sai?” không nhất thiết tương ứng với câu hỏi “bao nhiêu biến cố được cảnh báo trước?”. Cách đo cần khớp với unit of prediction và outcome.

Để thấy một giới hạn cơ bản, hãy lấy một ví dụ số học tưởng tượng gồm 100 hàng: một hàng dương và 99 hàng âm. Một quy tắc luôn dự đoán “âm” sẽ đúng trên 99 hàng, vì thế accuracy bằng \\(\\kern0pt 99/100=0.99\\). Nhưng quy tắc này bỏ qua hàng dương duy nhất. Đây chỉ là phép tính minh họa trên số đếm giả định; nó không phải benchmark, thống kê bệnh viện hay kết quả mô hình.

Ví dụ đó không chứng minh accuracy vô dụng. Accuracy có thể trả lời một câu hẹp nếu lớp, đơn vị phân tích và chi phí lỗi đã được nêu. Nó không thay thế những câu hỏi còn lại. Với cảnh báo sớm, ta cần biết cảnh báo có được phát trước biến cố hay không và bao nhiêu biến cố được cảnh báo trước. Ta cũng cần đo số cảnh báo không đi kèm biến cố trong khoảng đã định, kiểm tra hiệu chuẩn xác suất và xem khối lượng cảnh báo có phù hợp với quy trình làm việc hay không. Các câu hỏi ấy cần metric và thiết kế đánh giá tương ứng, không thể suy ra từ một con số tổng hợp.

Vì vậy, khi đọc “accuracy gần 99%” trong báo cáo hư cấu của Minh, tôi không gạt con số đi, nhưng cũng không coi nó là bằng chứng về khả năng cảnh báo sớm. Nó chỉ là một thuộc tính của phép đánh giá mà chúng tôi chưa hiểu rõ. Tôi cần biết tập ví dụ được tạo ra thế nào, mỗi hàng tương ứng với cửa sổ, encounter, người bệnh hay event nào, và mốc dự báo đặt ở đâu. Nếu mốc tham chiếu được chọn dựa trên outcome, phép đánh giá có thể đặt câu hỏi khác với câu hỏi của hệ thống khi vận hành.

## Kiểm tra một quy tắc bằng dữ liệu tổng hợp

Chúng tôi chưa có notebook thật để kiểm tra. Thay vì dựng lại điều chưa biết, tôi muốn đặt một phép thử nhỏ hơn mà nhóm có thể thực hiện sau: liệu phép lọc theo availability có loại bỏ một giá trị đo trước \\(\\kern0pt t\\) nhưng chỉ xuất hiện sau \\(\\kern0pt t\\) hay không?

Tôi phác thảo một bộ dữ liệu minh họa gồm bốn record. Prediction Time đặt ở giờ 6; Observation Window dài 24 giờ, nên khoảng đó bắt đầu tại giờ \\(\\kern0pt -18\\). Hai record — `heart_rate` và `blood_pressure` — có event time và availability time trước giờ 6. `serum_marker` có event time ở giờ 5 nhưng chỉ available ở giờ 7. `escalation_order` có cả event time lẫn availability sau giờ 6. Tên, giá trị, đơn vị và timestamp đều là dữ liệu giả định chỉ để kiểm tra logic.

Minh ghi lại yêu cầu cho một script Python dùng thư viện chuẩn: với mỗi record, kiểm tra event time có nằm trong observation window hay không, event có ở tương lai so với prediction time hay không, và giá trị đã available chưa. Script cần có assertion để kiểm tra danh sách bao gồm và loại trừ theo rule. Trong buổi chiều ấy, đó mới là thiết kế kiểm tra; chúng tôi chưa chạy thử, chưa có output và chưa biết gì thêm về notebook hư cấu. Nó cũng chỉ có thể kiểm tra quy tắc trên ví dụ, không phải pipeline lâm sàng hay performance của một mô hình.

Khi Minh chuyển bản phác thảo thành đầu việc, tôi nhắc rằng mỗi dòng phải giữ riêng event time và availability time. Nếu gộp hai mốc ấy thành một cột thì phép kiểm sẽ không phân biệt được điều chúng tôi muốn điều tra.

![Trục thời gian: cửa sổ quan sát trong quá khứ kết thúc tại mốc dự báo 14:00, chân trời tương lai kết thúc lúc 20:00. Một phép đo giả định lúc 13:40 chỉ sẵn có lúc 14:20, sau mốc dự báo; biến cố minh họa xảy ra lúc 16:00.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/03860bd6-87e1-48f0-b4de-4dce1996ab0b.png)

*Dự báo lúc 14:00 chỉ được dùng dữ liệu đã sẵn có tại thời điểm đó. Trong ví dụ giả định này, phép đo lúc 13:40 đến 14:20 mới sẵn có; biến cố minh họa lúc 16:00 nằm trong chân trời sáu giờ.*


Đây là một bước kiểm tra có phạm vi hẹp. Ta có thể viết rule sai dù hiểu đúng bài toán, và có thể viết rule đúng cho một ví dụ nhưng vẫn chọn sai outcome, cohort hoặc timestamp thực tế. Phép thử được đề xuất này chưa xác nhận giả thuyết nào về notebook của Minh. Nó giúp chúng tôi đặt câu hỏi liệu quy tắc lọc có giữ riêng “thời điểm đo” và “thời điểm hệ thống biết kết quả” khi hai mốc khác nhau hay không.

## Trở lại với báo cáo

Tôi quay về màn hình. Minh vẫn chờ một câu trả lời xem có nên đổi model không.

— Anh nghĩ mình phải xem các timestamp trước — tôi nói. — Chưa kết luận leakage. Trước hết lập danh sách: cột nào đại diện cho điều gì, lúc nào giá trị có thể được đọc, và prediction time trong báo cáo được định nghĩa ra sao.

— Còn mấy cảnh báo đến muộn?

— Ghi lại từng mốc. Model phát lúc nào? Outcome được tính từ lúc nào? Bác sĩ nhận ra hay bắt đầu hành động khi nào? Nếu mình không tách được những mốc đó, “đúng nhưng muộn” chỉ là mô tả chưa đủ để đánh giá.

Tôi nhắn Lan xin lịch để cùng thống nhất câu hỏi workflow. Không phải để yêu cầu chị xác nhận một giải pháp, mà để hiểu mốc nào có ý nghĩa với nhóm chăm sóc và mốc nào chỉ có trong dữ liệu. Tôi cũng nhờ Huy kiểm tra xem các record có tách measurement time, recording time, availability time và ingestion time hay không. Minh nhận việc liệt kê feature cùng timestamp mà notebook đang dùng. Cả ba nhiệm vụ đều là điều tra, chưa phải lời khẳng định về nguyên nhân.

Một dự báo lâm sàng cần có câu trả lời cho những câu hỏi cụ thể: mô hình dự báo outcome nào, cho ai, tại thời điểm nào, từ những dữ liệu nào, outcome được xác định ra sao, và kết quả sẽ được dùng vào việc gì. Khi outcome chưa xảy ra trong horizon, nhưng thông tin ở phía sau prediction time đã lọt vào feature, điểm số có thể vẫn cao mà câu hỏi không còn là dự báo như dự định. Ngược lại, khi mọi feature đều sẵn có đúng lúc, điều đó vẫn chưa chứng minh mô hình có khả năng phân biệt người bệnh, hiệu chỉnh xác suất, tổng quát hóa hay giúp workflow. Một kiểm tra về thời gian chỉ giải quyết một phần của chuỗi lập luận.

PROMETHEUS lúc này chưa có mô hình được chọn, dataset được xác minh hay outcome đã được Lan đánh giá. PC001 là bản hợp đồng dự thảo: nó đề xuất nghiên cứu một outcome, một cadence, một cửa sổ quan sát và một horizon, nhưng các lựa chọn vẫn phải được đối chiếu với nguồn dữ liệu thực tế và ý nghĩa lâm sàng. Chúng tôi không huấn luyện mô hình chính chỉ vì đã điền các trường vào một JSON.

Minh mở một bảng tính mới để ghi timestamp. Huy trả lời rằng anh cần xem data contract trước khi khẳng định ý nghĩa các trường. Trên bảng trắng, đường ranh giữa quá khứ và tương lai vẫn còn đó, nhưng các điểm dữ liệu bên trái chưa được xác nhận.

Tôi đóng báo cáo. Câu đầu tiên của dự án không còn là “mô hình nào tốt hơn?”. Nó là: khi một bệnh nhân xuất hiện trong hồ sơ như một hàng dữ liệu, ta đã làm mất những phần nào của câu chuyện theo thời gian?

## Tài liệu tham khảo và đọc thêm

- Kaufman và cộng sự, Leakage in data mining (2012). https://doi.org/10.1145/2382577.2382579
- Kapoor và Narayanan, Leakage and the reproducibility crisis in machine-learning-based science (2023). https://doi.org/10.1016/j.patter.2023.100804
