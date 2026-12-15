---
title: "Chương 5: Đóng khung một bài toán dự báo lâm sàng"
datePublished: 2026-12-15T04:47:19.513Z
cuid: cmxo7zq3p000102p41zboac29
slug: predictive-healthcare-ch005
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Tờ biểu mẫu nằm giữa bàn họp, bên cạnh bản PC001 Minh vừa in. Phần đầu đã có tên PROMETHEUS, nhưng ô “vấn đề cần giải quyết” vẫn ghi một câu rộng đến mức có thể chứa gần như mọi thứ: *dự báo bệnh nhân trở nặng*.

Lan đọc dòng ấy lần nữa.

— Nếu tôi ký vào đây, tôi đang đồng ý với điều gì?

Minh nghiêng người nhìn màn hình.

— Mô hình sẽ cảnh báo trước khi bệnh nhân cần chuyển lên ICU.

— “Cần chuyển” là lúc nào? — Lan hỏi. — Khi bác sĩ nhận ra tình trạng thay đổi, khi quyết định chuyển được ghi, hay khi bệnh nhân đến ICU?

Minh không trả lời ngay. Trên bản PC001, chúng tôi đã viết “first unplanned ICU transfer”, nhưng mới là một lựa chọn thiết kế. Chưa có bộ dữ liệu, chưa có từ điển dữ liệu, chưa ai xác minh trường nào ghi thời điểm quyết định và trường nào ghi thời điểm đến nơi.

Tôi xoay tờ biểu mẫu về phía mình. Sau bốn buổi điều tra, nhóm đã phân biệt được dữ liệu xảy ra lúc nào, được ghi lúc nào, và có thể dùng lúc nào. Nhưng chúng tôi vẫn chưa chốt thứ mà mô hình được yêu cầu dự báo.

— Vậy hôm nay ta chưa hỏi mô hình nào tốt hơn — tôi nói. — Ta hỏi chính xác một dự báo là gì.

Linh lấy bút. Cô không viết tên thuật toán. Cô kẻ ba cột lên bảng: **đối tượng**, **thời điểm**, **biến cố**.

— Nếu ba cột này còn mơ hồ, mọi chỉ số sau đó đều trả lời một câu hỏi khác nhau — cô nói.

Lúc ấy, tôi không còn xem prediction contract như một biểu mẫu thủ tục. Nó giúp chúng tôi định nghĩa bài toán trước khi bắt đầu chọn dữ liệu, dựng nhãn và phát triển mô hình.

## Một hợp đồng dự báo gồm những gì?

Một clinical prediction contract mô tả dự báo định phục vụ mục đích nào, áp dụng cho ai, tại thời điểm nào, dựa trên phần thông tin nào, và nhắm tới biến cố nào trong khoảng tương lai nào. Nó cũng quy định cách xác định ai đủ điều kiện, điều gì xảy ra khi theo dõi kết thúc, và kết quả được đánh giá ra sao. Những mục này tương ứng với các câu hỏi về người tham gia, nguồn dữ liệu, predictor, outcome, và phân tích mà hướng dẫn báo cáo và công cụ thẩm định mô hình yêu cầu người nghiên cứu làm rõ.

Một bản mô tả đầy đủ không chứng minh mô hình hữu ích. Chúng tôi vẫn cần dữ liệu phù hợp, đánh giá lâm sàng và bằng chứng về tác động.

Để đặt bài toán toán học, ký hiệu \\(\\kern0pt i\\) là một bệnh nhân và \\(\\kern0pt t\\) là một thời điểm dự báo. Gọi \\(\\mathcal{F}\_i(t)\\) là toàn bộ thông tin hợp lệ có thể biết được ở thời điểm \\(\\kern0pt t\\), sau khi áp dụng quy tắc availability đã bàn ở các buổi trước. Với biến cố \\(\\kern0pt E\\), và chân trời dự báo \\(\\kern0pt H\\), câu hỏi nhị phân có thể viết:

$$
Y\_i(t;H)=
\\begin{cases}
1, & \\text{nếu biến cố đủ điều kiện xảy ra trong }(t,t+H\],\\\\
0, & \\text{nếu theo dõi đủ để xác định biến cố không xảy ra trong khoảng đó},\\\\
\\text{chưa xác định theo contract}, & \\text{nếu không thể phân loại hợp lệ.}
\\end{cases}
$$

Một mô hình nếu được phát triển sau này có thể ước lượng

$$
\\Pr\\!\\left(Y\_i(t;H)=1\\mid\\mathcal{F}\_i(t),\\ i,t\\text{ đủ điều kiện}\\right).
$$

Ký hiệu ấy chưa nói rằng xác suất đã được hiệu chỉnh, chưa nêu ngưỡng hành động, và cũng chưa hàm ý rằng người bệnh cần một can thiệp. Nó chỉ làm rõ đối tượng của một ước lượng tương lai. Các thành phần của contract quyết định cách tạo \\(\\kern0pt Y\\), \\(\\mathcal{F}\\), và tập các mốc đủ điều kiện.

Tôi viết dưới phương trình một dòng: **dự báo là ước lượng về một mục tiêu đã định nghĩa; hành động là một chính sách riêng**.

Lan gật đầu.

— Và ở đây, chính sách hành động chưa tồn tại.

## Chốt quần thể trước khi đếm nhãn

PC001 hiện mô tả một quần thể giả định: người lớn đang nằm viện ngoài ICU. Mỗi trường hợp được xét tại các mốc giờ cố định, miễn là còn đủ điều kiện. Nhưng “người lớn” theo quy tắc tuổi nào, khu điều trị nào được tính, một encounter bắt đầu và kết thúc ở đâu, cần có bao nhiêu lịch sử trước mốc dự báo, và bệnh nhân có thể quay lại sau khi xuất viện hay không — tất cả vẫn cần tài liệu của nguồn dữ liệu và đánh giá chuyên môn.

— Mình có thể dùng điều kiện “đang ở ward” từ trường location không? — Minh hỏi.

Huy xoay cây bút giữa các ngón tay.

— Có thể đặt đó thành yêu cầu. Còn trường nào thể hiện vị trí tại mỗi thời điểm, cập nhật trễ bao lâu, và có bao phủ mọi lần chuyển khu hay không thì phải xem data dictionary cùng luồng sự kiện. Hiện tôi chưa xem hệ thống nguồn nào của PROMETHEUS.

Trong contract, điều kiện đủ tiêu chuẩn không phải là một lời mô tả chung; nó phải có thể áp dụng vào từng landmark bằng thông tin hợp lệ tại mốc đó. Nếu không thể xác định bệnh nhân đang ở ngoài ICU tại \\(\\kern0pt t\\), ta không thể âm thầm xem họ là eligible chỉ vì bảng dữ liệu có một dòng. Các quy tắc tuổi, encounter, vị trí, lịch sử tối thiểu, và mốc sau biến cố phải được ghi rõ khi có căn cứ.

Tôi chia bảng thành hai nhóm: **đã đề xuất** và **chưa thể kết luận**. Ở nhóm đầu là adult non-ICU ward, mốc hàng giờ, cửa sổ 24 giờ, chân trời 6 giờ, và lần chuyển ICU ngoài kế hoạch đầu tiên. Ở nhóm sau là định nghĩa nguồn cho từng từ: “adult”, “ward”, “unplanned”, “first”, và cả “available”.

Đây là phân biệt quan trọng. Một lựa chọn trong bản thiết kế không biến thành dữ kiện chỉ vì nó được viết dưới dạng JSON. Mục tiêu nghiên cứu và tiêu chí eligibility quyết định quần thể mà xác suất có thể áp dụng tới; khi chúng còn là placeholder, ta chưa biết estimand của mình một cách đầy đủ.

## Đơn vị dự báo: bệnh nhân tại một landmark

Một hàng dữ liệu không nhất thiết bằng một người. Trong PC001, đơn vị dự báo dự kiến là **một bệnh nhân tại một landmark hàng giờ**. Vì vậy, cùng một người có thể tạo nhiều đơn vị dự báo:

$$
u\_{i,k}=(i,\\ e\_i,\\ t\_{i,k}),
$$

trong đó \\(\\kern0pt i\\) là mã bệnh nhân, \\(\\kern0pt e\_i\\) là encounter, còn \\(\\kern0pt t\_{i,k}\\) là landmark thứ \\(\\kern0pt k\\) của người đó. Cửa sổ quan sát là \\(\[t-24\\text{ giờ},t\]\\); chân trời outcome là \\((t,t+6\\text{ giờ}\]\\). Điểm cuối cửa sổ quan sát chạm đúng landmark. Chân trời bắt đầu sau landmark, nhờ vậy một sự kiện đúng tại \\(\\kern0pt t\\) không bị tính vào tương lai theo định nghĩa này. Các mốc được giữ như đề xuất của PC001, chưa phải kết quả xác nhận rằng nguồn dữ liệu hỗ trợ lấy mẫu hàng giờ.

### Ví dụ thời gian giả định

Hãy tưởng tượng, chỉ để minh họa, một người có các landmark đủ điều kiện tại 09:00, 10:00 và 11:00. Không có dữ liệu bệnh nhân thật trong ví dụ này.

| Landmark | Cửa sổ quan sát | Chân trời dự báo |
|---|---|---|
| 09:00 | 09:00 hôm trước đến 09:00 | (09:00, 15:00] |
| 10:00 | 10:00 hôm trước đến 10:00 | (10:00, 16:00] |
| 11:00 | 11:00 hôm trước đến 11:00 | (11:00, 17:00] |

Các chân trời chồng lấp. Nếu một sự kiện xảy ra lúc 14:00, nó nằm trong cả ba khoảng dự báo của ví dụ. Ba hàng ấy không phải ba người độc lập; chúng cùng chia sẻ lịch sử, đặc điểm cá nhân và có thể cùng tham chiếu một biến cố. Cách đặt mốc cũng ảnh hưởng đến câu hỏi được trả lời: dự báo tại 09:00 là một dự báo khác với dự báo tại 11:00, vì tập thông tin tại hai thời điểm khác nhau. 

Sự phụ thuộc này có hệ quả khi chia dữ liệu. Nếu cửa sổ 09:00 của một bệnh nhân vào tập huấn luyện còn cửa sổ 10:00 của cùng người đó vào tập kiểm tra, mô hình đã nhìn thấy các hàng liên quan rất gần nhau ở cả hai phía của phép chia. Điểm kiểm tra khi ấy không còn đại diện cho hiệu năng trên những bệnh nhân chưa từng thấy theo cách mà phép chia ngẫu nhiên theo hàng gợi ý. Vì vậy, nguyên tắc thiết kế của PC001 là giữ mọi landmark của một bệnh nhân trong cùng một phân vùng. 

Điều đó vẫn chưa làm cho đánh giá trở nên hoàn chỉnh. Chia theo bệnh nhân hạn chế rò rỉ giữa các hàng cùng người; chia theo thời gian đặt câu hỏi về giai đoạn tương lai; đánh giá ngoài nguồn đặt câu hỏi về nơi hoặc quần thể khác. Ba kiểu đánh giá không thể thay thế cho nhau. Mẫu nhỏ, số biến cố hạn chế, hoặc cấu trúc dữ liệu cụ thể cũng có thể khiến một cách chia đơn giản lãng phí thông tin hay cho ước lượng thiếu chính xác. Chọn chiến lược validation phải khớp với câu hỏi vận chuyển nào ta muốn trả lời và dữ liệu có thể hỗ trợ gì.

Minh nhìn ba hàng giả định trên bảng.

— Vậy mình không thể xáo trộn tất cả các hàng rồi chia 80–20?

— Không thể coi đó là mặc định an toàn — tôi đáp. — Trước hết phải giữ nhóm theo bệnh nhân. Sau đó mới quyết định có thêm holdout theo thời gian hay nguồn ngoài hay không. Các tỷ lệ cụ thể để sau khi biết dữ liệu và cỡ mẫu.

Linh ghi bên cạnh: **không ấn định tỷ lệ split trước khi biết cohort**. Mỗi quyết định đánh giá cần giải thích câu hỏi mà nó nhắm tới.

## Biến cố, cách xác định biến cố, và chuẩn tham chiếu

“Bệnh nhân trở nặng” nghe có ý nghĩa, nhưng chưa phải một nhãn có thể tái lập. Trong PC001, nhóm tạm chọn một biến cố thao tác được hơn: lần chuyển đầu tiên từ ward không thuộc ICU sang ICU, được coi là ngoài kế hoạch, với thời điểm đến ICU nằm trong chân trời dự báo.

Định nghĩa này gồm ít nhất bốn việc riêng:

1. Xác định sự kiện chuyển khu nào được tính là chuyển từ ward sang ICU.
2. Xác định “first” tính trong encounter nào hay toàn bộ giai đoạn theo dõi nào.
3. Xác định tiêu chí và nguồn thông tin cho “unplanned”.
4. Xác định timestamp là thời điểm ra quyết định, bắt đầu vận chuyển, đến ICU, hay thời điểm ghi nhận trong hệ thống.

Nếu timestamp được chọn là ICU arrival, nó mô tả thời điểm đến nơi theo nguồn đã định nghĩa; tự nó không khẳng định khi nào bác sĩ nhận ra thay đổi, khi nào quyết định chuyển được đưa ra, hay thời điểm cảnh báo còn có ích. Một outcome có thể được ghi nhận rõ ràng nhưng vẫn chỉ là proxy cho khái niệm rộng hơn mà nhóm ban đầu muốn nghiên cứu. Cách thu thập và đánh giá outcome cũng là một phần riêng của chất lượng nghiên cứu mô hình, không thể được thay thế bởi tên gọi nhãn.

Lan kéo ghế sát bảng.

— Tôi có thể giúp đánh giá ý nghĩa lâm sàng của một định nghĩa khi biết quy trình và nguồn. Nhưng hiện chưa có quy trình để xem, và tôi chưa phê duyệt việc dùng ICU arrival làm đại diện cho “trở nặng”.

— Vậy reference standard của mình là gì? — Minh hỏi.

— Chưa xác lập — Lan nói. — Một mốc thời gian trong cơ sở dữ liệu không tự nhiên trở thành chuẩn tham chiếu. Ta cần biết nó được tạo ra như thế nào, được ai xác nhận, và nó đại diện cho câu hỏi nào.

Tôi thêm hai hàng vào bảng: **event occurrence** và **outcome ascertainment**. Dòng thứ nhất hỏi biến cố nào đã xảy ra theo định nghĩa; dòng thứ hai hỏi nguồn nào và quy trình nào cho phép chúng ta biết điều đó. Reference standard là cách xác định outcome được chấp nhận cho câu hỏi cụ thể. Chúng có thể trùng nhau trong một thiết kế đơn giản, nhưng không nên mặc định rằng chúng đồng nhất.

Đến đây, câu hỏi về cảnh báo muộn ở đầu dự án vẫn chưa được giải quyết. Ngay cả khi sau này xác minh được một lần chuyển ICU, kết quả đó cũng không chứng minh rằng nhãn hiện có phản ánh đúng thời điểm lâm sàng mà một cảnh báo cần dự đoán. Định nghĩa outcome trước giúp phân biệt dự báo sự kiện tương lai với nhận diện một quá trình đã bắt đầu; nó chưa phát hiện nguyên nhân trong notebook của Minh.

## Nhãn dương, nhãn âm, và theo dõi chưa đủ

Với một outcome nhị phân trong cửa sổ sáu giờ, trường hợp dương có thể định nghĩa là một biến cố đủ tiêu chuẩn được xác nhận trong \\((t,t+6\\text{ giờ}\]\\). Nhưng một trường hợp không có biến cố được ghi trong bảng chưa chắc là âm. Để gán âm, dữ liệu phải cho phép xác định rằng người đó được theo dõi đủ theo estimand đã chọn, không chỉ là ta không nhìn thấy một sự kiện trong phần dữ liệu còn lại. Việc xác định ai tham gia, predictor nào có sẵn, outcome được đo thế nào và phân tích ra sao là các phần cốt yếu khi báo cáo và thẩm định mô hình dự báo.

Một vài trường hợp cho thấy vì sao PC001 chưa thể điền một nhãn máy móc:

- Nếu bệnh nhân xuất viện trước khi hết sáu giờ, câu hỏi “chuyển ICU trong chân trời khi còn ở bệnh viện” khác câu hỏi “chuyển ICU ở bất kỳ nơi nào trong sáu giờ”. Nguồn dữ liệu có thể không quan sát được phần sau xuất viện.
- Nếu tử vong trước khi chuyển ICU, nó có thể là competing event cho một estimand về chuyển ICU trước tử vong; khi đó, mã 0 gộp tử vong với trường hợp không có biến cố quan tâm, dù hai trạng thái khác nhau. Nếu câu hỏi và dữ liệu theo dõi khác, cách xử lý cũng có thể khác.
- Nếu người bệnh chuyển sang một khu khác, mất dấu theo dõi, hoặc vị trí không rõ, ta phải xác định liệu đó là competing event, censoring trước khi hết horizon, hay thiếu dữ liệu.

**Censoring** trước khi hết horizon để lại trạng thái outcome chưa biết; **competing event** là một biến cố quan sát được trước outcome quan tâm, làm thay đổi khả năng xảy ra hoặc diễn giải xác suất của outcome đó. Trong đánh giá fixed-horizon, gộp competing event vào mã 0 có thể trộn “không có outcome quan tâm đến cuối khoảng” với “biến cố khác xảy ra trước”; gộp censoring sớm vào mã 0 lại giả vờ biết một trạng thái chưa được quan sát. Cách phân loại discharge, death, other transfer hoặc unknown location phụ thuộc estimand, nguồn và độ dài theo dõi. Bài viết phương pháp về validation khi có competing risks cũng phân biệt các trạng thái và yêu cầu cách tính risk/performance phản ánh censoring lẫn competing events; nó không chọn thay nhóm ta cách phân loại cho PC001. Các hướng dẫn báo cáo và thẩm định nhắc phải mô tả người tham gia, outcome và phân tích, nhưng không tự giải quyết lựa chọn estimand này.

Trên bảng, Linh viết ba nhánh cạnh một landmark:

- **event quan tâm được xác nhận trong horizon**;
- **đủ quan sát, không có event theo định nghĩa**;
- **không đủ thông tin để gán một trong hai nhãn trên theo estimand**.

Nhánh thứ ba quan trọng. Nếu ta ép nó vào lớp âm, mô hình sẽ được chấm trên một sự chắc chắn mà dữ liệu không cung cấp. Nếu ta loại nó đi, ta cần mô tả số lượng và lý do loại khi có dữ liệu thật, rồi đánh giá liệu loại bỏ ấy có làm thay đổi quần thể mục tiêu hay không. Hiện tại không có cohort để đếm nhánh nào, và chúng tôi không tạo một con số giả để lấp chỗ trống.

## Từ contract đến evaluation plan

Khi mỗi trường của contract rõ ràng, nhóm mới có thể lập evaluation plan có thể diễn giải. Nếu một tập dữ liệu được lựa chọn hợp lệ trong tương lai, hồ sơ nghiên cứu cần nêu nguồn và phiên bản dữ liệu, sơ đồ cohort, tiêu chuẩn eligibility và exclusions, cách tạo mỗi landmark, quy tắc availability cho feature, cách ascertain outcome, số người và biến cố, cùng phương pháp validation. Báo cáo phải tách model development khỏi internal validation và external validation; một nhãn “test set” đơn lẻ không cho biết câu hỏi nào đã được trả lời.

Với các landmark lặp lại, độ bất định không nên được tính như thể mọi hàng đều độc lập nếu cấu trúc phân tích không hỗ trợ giả định ấy. Contract PC001 đề xuất đánh giá ở các cấp patient, encounter và event khi phù hợp, xử lý sự phụ thuộc giữa mốc giờ, và dùng khoảng bất định phù hợp với thiết kế. Các chỉ số như discrimination và calibration trả lời những câu hỏi khác nhau; lead time, event sensitivity, số cảnh báo trên patient-day và workload sẽ chỉ được báo cáo nếu định nghĩa vận hành và dữ liệu thật sự cho phép. Không có giá trị hiệu năng nào được giả định trước trong contract.

Minh chỉ vào dòng “patient-grouped partitions”.

— Cứ giữ theo bệnh nhân là giải quyết xong leakage chứ?

— Nó giải quyết một rủi ro cụ thể trong cách chia — Linh nói. — Nó không nói mô hình sẽ hoạt động trong năm sau hoặc ở bệnh viện khác.

Chúng tôi ghi rõ ba câu hỏi: mô hình ước lượng ra sao trên dữ liệu phát triển; nó có ổn định trong quần thể tương tự nhưng chưa dùng để fit hay không; và nó có chuyển sang thời gian hoặc nguồn khác không. Internal validation, temporal evaluation và external validation không phải ba tên cho cùng một phép thử. Kế hoạch cần nêu lựa chọn nào được thực hiện, vì sao, và giới hạn nào còn lại. Cách chia dữ liệu phải tính đến cấu trúc và cỡ mẫu, đồng thời khớp với quần thể mà nhóm muốn đánh giá.

Một câu hỏi nữa nằm ở phía trước mọi dự định huấn luyện: **liệu lượng thông tin và số biến cố có đủ cho mục tiêu phát triển mô hình không?** Câu trả lời không thể suy từ tổng số hàng landmark, bởi nhiều hàng có thể đến từ cùng bệnh nhân. Cũng không thể dùng một quy tắc đếm biến cố duy nhất thay cho tính toán phù hợp với mục tiêu, số tham số dự kiến và hiệu năng cần ước lượng. Kế hoạch cỡ mẫu cần xét quần thể đích, predictor và outcome thực tế. Ở đây ta chưa biết số người, số sự kiện, hay thậm chí nguồn dữ liệu; vậy chưa thể tuyên bố đủ cỡ mẫu hoặc chọn mô hình.

## Ý định sử dụng quyết định giới hạn an toàn

Trước khi kết thúc, tôi quay lại ô “intended use”. PC001 ghi rõ: nghiên cứu phương pháp và giáo dục. Không dùng để chẩn đoán, triage, điều trị, chuyển ICU, trấn an, hay hiển thị cho quyết định chăm sóc. Không có ngưỡng cảnh báo. Không có quyền thay thế quan sát chuẩn hoặc đánh giá của bác sĩ.

— Nếu không có action, dự báo này để làm gì? — Minh hỏi.

— Để nghiên cứu xem một định nghĩa và dữ liệu có thể hỗ trợ ước lượng một outcome cụ thể tới đâu — tôi nói. — Bước ấy không tự biến thành lợi ích lâm sàng. Nếu sau này câu hỏi là có nên hiện cảnh báo cho ai đó, ta cần một contract khác: ai nhận, lúc nào, mức nào, quy trình phản hồi ra sao, và đánh giá cả tác động lẫn nguy cơ.

Lan bổ sung:

— Một con số xác suất không phải chỉ dẫn chăm sóc. Nếu một nghiên cứu sau này tiến đến quy trình thực tế, người chịu trách nhiệm chuyên môn vẫn phải được xác định rõ.

Mô tả rõ outcome, người tham gia và phân tích giúp người đọc hiểu nghiên cứu đang trả lời câu hỏi nào. Điều đó không thay thế phê duyệt lâm sàng hay bằng chứng rằng một can thiệp giúp bệnh nhân. Một bản hợp đồng đủ trường cũng không xác nhận mức an toàn hay khả năng triển khai.

Tôi thêm hàng cuối: **abstain / không đưa ước lượng** nếu bệnh nhân hoặc landmark ngoài phạm vi đã xác minh, dữ liệu bắt buộc đến trễ hoặc không hợp lệ, phiên bản mô hình hay provenance không xác định, hoặc đầu vào vượt khỏi miền đã đánh giá. Các điều kiện cụ thể còn là thiết kế nghiên cứu, chưa phải tính năng đã triển khai. Một hệ thống không nên tạo vẻ chắc chắn khi chính điều kiện áp dụng chưa được đáp ứng.

## Quyết định của buổi họp

Tôi gom các dòng chưa thống nhất vào một khung màu xám:

| Thành phần | PC001 đang đề xuất | Điều còn phải xác minh |
|---|---|---|
| Intended use | Nghiên cứu phương pháp; không dùng cho chăm sóc | Governance, quyền truy cập và phê duyệt cần thiết |
| Population | Người lớn ở ward ngoài ICU | Định nghĩa tuổi, khu, encounter, lịch sử tối thiểu và exclusions |
| Prediction unit | Một bệnh nhân tại mỗi landmark giờ | Nguồn có đủ thời gian/vị trí để xác định landmark không |
| Observation window | \\(\\kern0pt \[t-24h,t\]\\) | Tính khả thi, độ phủ và độ mới của dữ liệu |
| Horizon | \\(\\kern0pt (t,t+6h\]\\) | Phù hợp với câu hỏi và độ phân giải sự kiện |
| Outcome | Lần chuyển ICU ngoài kế hoạch đầu tiên | Định nghĩa planned/unplanned, timestamp, ascertainment, reference standard |
| Follow-up | Chưa chốt estimand cho censoring/competing events | Discharge, death, other transfer, unknown location, loss to follow-up |
| Evaluation | Nhóm theo patient; cân nhắc holdout thời gian nếu khả thi | Dataset, cỡ mẫu, phụ thuộc landmark, mục tiêu transport |
| Action | Không có hành động lâm sàng | Bất kỳ workflow tương lai nào cần contract và governance riêng |

Bảng này cho thấy những quyết định còn thiếu. Sau khi tìm được nguồn dữ liệu, nhóm vẫn phải kiểm tra lại từng đề xuất. Các tài liệu phương pháp có thể gợi ý những gì cần định nghĩa và báo cáo. Nguồn dữ liệu và chuyên môn lâm sàng mới có thể xác định PC001 có thực hiện được hay phải sửa.

Minh khép notebook.

— Em sẽ chưa chạy lại model. Nhưng em muốn chuẩn bị code tạo landmark để khi có cohort thì kiểm tra.

— Em có thể viết pseudocode hoặc test bằng bộ dữ liệu minh họa có nhãn rõ — tôi nói. — Nhưng đừng gọi nó là kết quả dự báo, và đừng cho rằng một ví dụ chứng minh outcome thật tồn tại.

Huy nhận phần liệt kê metadata cần hỏi khi có nguồn được phê duyệt: encounter, location theo thời điểm, timestamp chuyển, thời điểm có thể sử dụng, trạng thái sự kiện và phiên bản/correction. Lan sẽ đánh giá định nghĩa outcome khi có tài liệu vận hành để xem. Linh giữ các phương án estimand và đánh giá mở cho đến khi biết follow-up thực tế. Không ai chọn một nhãn dễ tính hơn chỉ vì nó thuận tiện.

Chúng tôi giữ PC001 như một **ứng viên**, ghi rõ các trường chưa giải quyết, và xác định các điều kiện cần làm rõ trước khi huấn luyện: cần nguồn dữ liệu được phép sử dụng; cohort có thể tái tạo; outcome và ascertainment có thể biện minh; quy tắc thời điểm sẵn có; estimand cho biến cố cạnh tranh; và đánh giá lâm sàng cùng governance phù hợp. Chưa có thử nghiệm nào ở đây để tuyên bố chạy được; notebook không được huấn luyện và mọi kết quả vẫn chưa tồn tại.

Lan nhìn lại bảng.

— Ta đã hỏi “cho ai” và “biến cố nào”. Nhưng khi có nhóm người rồi, một giá trị chung có thể có ý nghĩa rất khác với từng người.

Tôi ghi câu ấy vào mép bảng. Sau khi biết mình đang dự báo điều gì và cho ai, câu hỏi kế tiếp là cách mô tả biến thiên giữa những người đủ điều kiện — và vì sao “bình thường” không phải lúc nào cũng là một con số duy nhất.

## Tài liệu tham khảo và đọc thêm

- van Geloven và cộng sự, Validation of prediction models in the presence of competing risks (2022). https://doi.org/10.1136/bmj-2021-069249
