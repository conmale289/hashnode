---
title: "Chương 03. Nhãn đến từ đâu"
datePublished: 2026-12-15T08:38:52.324Z
cuid: cmxog9hva000102p653c46yvw
slug: ch-ng-03-nh-n-n-t-u
tags: artificial-intelligence, machine-learning, healthcare

---

Đầu tháng Chín, Tuấn gửi tôi một ảnh chụp bảng tiến độ. Dòng “risk score trên dashboard” được tô xanh, bên cạnh là ngày demo. Dòng mô tả kỹ thuật chỉ có một từ tiếng Anh: deterioration.

“Anh cho em một con số trước thứ Sáu được không?” Tuấn hỏi khi chúng tôi ngồi trong phòng họp nhỏ. “Bên đối tác muốn thấy hướng đi. Em không cần nó hoàn hảo.”

Tôi không nhìn ngày trên bảng. Tôi nhìn chữ deterioration.

“Nguy cơ của điều gì, ở nhóm nào, tính từ thời điểm nào?” tôi hỏi. “Và con số ấy sẽ giúp ai làm việc gì?”

Tuấn dựa lưng vào ghế. Anh không hề đòi nhóm bỏ qua an toàn. Anh cần biết một yêu cầu có thể chuyển thành công việc nào để báo lại tiến độ. “Anh nói rõ hơn đi.”

“Chúng ta chưa có đại lượng cần đo, vậy mà đã xin một con số.” Tôi mở bảng trắng. “Nếu tôi chọn cách hiểu thay cả nhóm ngay bây giờ, chúng ta có thể hoàn thành dashboard rất đúng hạn và trả lời sai câu hỏi.”

Linh mang laptop tới, mở hai truy vấn cô chuẩn bị từ cùng một tập dữ liệu mô phỏng. Một truy vấn đánh dấu encounter có escalation order. Truy vấn kia đánh dấu encounter có chuyển ICU. Cô chưa chạy chúng trên dữ liệu nghiên cứu nào. Hai đoạn SQL chỉ cho thấy một từ rộng như “xấu đi” có thể được chuyển thành hai quy tắc trích xuất khác nhau.

Lan nhìn hai dòng điều kiện. “Hai việc này có thể liên quan, nhưng không phải cùng một kết cục. Nếu score hiện lên, người dùng định làm gì với nó?”

Câu hỏi ấy không thể được trả lời bằng SQL. Lan là bác sĩ trong nhóm, và ý nghĩa lâm sàng của outcome thuộc phạm vi chuyên môn của cô. Phần việc của tôi là giúp nhóm biến câu hỏi đã thống nhất thành một phép đo rõ ràng, có thể kiểm tra và tái lập. Một mô hình không thể chọn ý nghĩa lâm sàng thay chúng tôi.

“Chưa ai nói rõ hành động,” Tuấn đáp. “Tôi nghĩ đây chỉ là demo kỹ thuật.”

“Vậy ta có thể demo cách kiểm tra một định nghĩa,” Lan nói. “Đừng gọi nó là risk score cho đến khi biết nó dự báo điều gì.”

Tôi viết lên bảng bốn từ: **người nào, sự kiện nào, lúc nào, trong bao lâu**. Chúng không phải phần trang trí quanh một thuật toán. Chúng là các thành phần của câu hỏi dự báo.


![Trục thời gian một ngày. Lactate được lấy lúc 9h10 (event time) nhưng kết quả chỉ hiện lúc 14h30 (availability time). Dự báo được đưa ra lúc t0 bằng 12h; cửa sổ dự báo kéo dài từ 12h đến 20h. Vì availability 14h30 sau t0, không được dùng lactate làm feature dù event time nằm trước t0.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/6b9353db-32fe-45e2-ab8b-41c763f5c852.png)

*Hình 3. Hợp đồng thời gian: feature hợp lệ khi availability time ≤ t₀, không chỉ event time ≤ t₀. Ví dụ giả định: xét nghiệm lấy lúc 9h10 nhưng khả dụng 14h30 nên không được dùng cho dự báo lúc 12h. Sơ đồ minh hoạ, không phải dữ liệu thật.*

## Một mô hình bắt đầu từ câu hỏi sử dụng

Trước khi tạo nhãn, nhóm cần xác định intended use: ai sẽ dùng output, trong bối cảnh nào, để hỗ trợ quyết định nào, và người dùng phải làm gì khi thông tin thiếu hoặc mâu thuẫn. Cần xác định population, thời điểm dự báo, outcome, khoảng thời gian dự báo và setting. PROBAST+AI dùng những chiều như vậy để đóng khung mục đích và đánh giá participant/data source, predictor, outcome cùng analysis. Công cụ này giúp thẩm định nguy cơ bias và applicability, không chứng nhận clinical utility hay safety của một hệ thống. (Nguồn 30)

TRIPOD+AI hướng dẫn báo cáo nghiên cứu phát triển hoặc đánh giá clinical prediction model dùng regression hay machine learning. Báo cáo đầy đủ giúp độc giả hiểu cohort, predictor, outcome và phân tích; bản thân hướng dẫn báo cáo không chứng minh mô hình có ích, an toàn hoặc phù hợp với triển khai. (Nguồn 31)

Ta có thể viết intended use bằng một câu trước khi bàn thuật toán. Chẳng hạn: “Ở nhóm người bệnh X trong bối cảnh Y, tại thời điểm T, hệ thống ước lượng khả năng xảy ra outcome Z trong khoảng H để hỗ trợ người dùng U cân nhắc hành động A, với các trường hợp B chuyển sang review.” Đây là khung câu hỏi, không phải tuyên bố lâm sàng. Nếu nhóm chưa thể điền một ô, đó là một phần chưa biết của bài toán.

Population cũng không chỉ là một danh sách hàng trong bảng. Ai đủ điều kiện tham gia? Một người cần có encounter nào? Có loại trừ dữ liệu không đủ thời gian quan sát, những lần chăm sóc ngoài setting dự kiến, hay trường hợp không thể xác định index time không? Những lựa chọn ảnh hưởng đến câu hỏi mà kết quả có thể trả lời. Một cohort chỉ mô tả đúng quy tắc đã tạo ra nó; cohort đó không tự động đại diện cho mọi người bệnh.

Lan gạch dưới dòng “người dùng”. “Nếu người dùng là bác sĩ trực, score phải đến trước lúc họ quyết định. Nếu nó xuất hiện sau khi outcome đã được ghi, dù mô hình phân loại chính xác dữ liệu quá khứ đến đâu, nó cũng không trả lời câu hỏi này.”

“Đúng,” tôi nói. “Prediction time không thể được chọn bằng cách nhìn từ outcome quay ngược lại.”

Một nghiên cứu về dự báo trên chuỗi thời gian lâm sàng cho thấy lựa chọn index dựa trên thông tin outcome có thể làm đánh giá lạc quan trong các nhiệm vụ và dữ liệu cụ thể mà tác giả phân tích. Kết quả của bài không phải benchmark cho ASCLEPIUS. Điều nó cho ta là một phép cảnh giác: phải định nghĩa mốc dự báo độc lập với việc đã biết outcome hay chưa. (Nguồn 34)

## Nhãn là một quy tắc đo

“Nhưng nếu trong hệ thống có trường chuyển ICU thì sao?” Linh hỏi. “Truy vấn rất gọn.”

“Gọn là thuộc tính của truy vấn,” Lan nói. “Không phải bằng chứng rằng nó đo đúng điều chúng ta muốn.”

Một nhãn outcome thường là kết quả của quy tắc đo áp dụng lên hồ sơ. Có thể dùng một phép đo, một tổ hợp sự kiện, một mã, một order, hoặc adjudication của người đánh giá. Các chuẩn tham chiếu khác nhau có thể phân loại tình trạng đích khác nhau; sai phân loại outcome có thể ảnh hưởng ước lượng mô hình và cách diễn giải hiệu năng. “Ground truth” vì thế cần được hiểu là chuẩn tham chiếu cụ thể của nghiên cứu, với nguồn, quy tắc và giới hạn, thay vì một sự thật tuyệt đối nằm sẵn trong cột dữ liệu. (Nguồn 32; 33)

Nếu nhóm chọn một escalation order, cần gọi đúng đó là một proxy dựa trên hành động được ghi nhận. Order có thể phụ thuộc thực hành, quy trình và cách ghi nhận của cơ sở. Nếu chọn chuyển ICU, phải định nghĩa loại chuyển nào, thời điểm nào, và xử lý những record thiếu thông tin ra sao. Nếu dùng adjudication, protocol cần nói người đánh giá được xem nguồn nào, tiêu chí là gì và bất đồng được xử lý ra sao. Phần này chưa chọn endpoint cho ASCLEPIUS.

Hai truy vấn của Linh giúp nhìn thấy vấn đề. Cùng một hồ sơ minh họa có thể thỏa quy tắc “order được tạo” mà không thỏa “chuyển ICU”; hoặc ngược lại tùy định nghĩa và chuỗi sự kiện. Không cần chạy cohort để biết hai câu hỏi khác nhau. Nhưng chỉ một protocol cụ thể mới cho phép định lượng mức khác biệt trên dữ liệu phù hợp.

“Vậy nhãn không phải thứ mình tìm thấy nguyên vẹn trong database,” Tuấn nói.

“Đúng hơn, ta định nghĩa điều muốn đo, rồi xác định hồ sơ ghi nhận nó ra sao,” tôi đáp. “Khi phép ghi nhận có sai số, nhãn có thể không khớp hoàn toàn với trạng thái mà ta quan tâm.”

Một nghiên cứu phát triển mô hình trên EHR primary care so sánh các lựa chọn chuẩn bị dữ liệu và định nghĩa outcome, đồng thời nêu giới hạn vì không có reference standard trong tập dữ liệu của nghiên cứu. Kết quả của nghiên cứu ấy không cho biết label noise của một cohort khác. Nó nhắc ta phải ghi rõ cách outcome được định nghĩa và giới hạn xác nhận của nó. (Nguồn 36)

Với mỗi candidate label, tôi đề nghị Linh ghi ít nhất: sự kiện được tính là outcome; nguồn xác nhận; ngày hiệu lực; điều kiện biên; những trường hợp loại trừ; ai có quyền adjudicate; và mức không chắc chắn còn lại. Một truy vấn có thể tái lập vẫn cần những thông tin ấy để người khác hiểu nó đang đo gì.

## Index time và prediction horizon

Tôi vẽ một đường ngang lên bảng, ghi 08:00 ở đầu. “Đây là index time, ký hiệu $t_0$. Tại mốc này, mô hình được phép dùng những gì đã sẵn có để đưa ra dự báo.”

“Còn horizon?” Linh hỏi.

“Khoảng từ mốc dự báo đến thời điểm ta muốn biết outcome có xuất hiện hay không. Gọi độ dài khoảng đó là $H$.”

Ta có thể biểu diễn outcome nhị phân như sau:

$$
Y_i(t_0,H) =
\begin{cases}
1, & \text{nếu quy tắc sự kiện được xác nhận trong } (t_0, t_0+H], \\
0, & \text{nếu theo dõi đủ đến } t_0+H \text{ và sự kiện không xảy ra}, \\
\text{chưa xác định}, & \text{nếu không quan sát đủ để kết luận}.
\end{cases}
$$

Ở đây $i$ là đơn vị dự báo đã định nghĩa, chẳng hạn một người bệnh hoặc một encounter; $t_0$ là index time; $H$ là prediction horizon. Quy tắc sự kiện phải được viết riêng. Khoảng mở ở đầu và đóng ở cuối có nghĩa event đúng tại $t_0$ không được xem là event tương lai trong horizon, còn event đúng tại $t_0+H$ được tính. Đây là quy ước toán học cần ghi rõ để các nhóm không xử lý ranh giới theo những cách khác nhau. (Nguồn 34; 35)

$Y_i$ là outcome được quy tắc gán sau khi quan sát, không phải xác suất do mô hình dự báo. Mô hình có thể tạo một ước lượng như $\hat{p}_i = P(Y_i=1 \mid X_i)$, nhưng chỉ khi bài toán, dữ liệu và phương pháp cho phép diễn giải nó như xác suất. Một biến nhị phân trong training table không tự biến thành xác suất, và một output tự tin không chứng minh calibration.

Trong ví dụ tổng hợp trên bảng, index time là 08:00 ngày 3 tháng Chín và horizon kéo dài 24 giờ. Một sự kiện xảy ra lúc 10:00, được ghi nhận lúc 11:00. Event time trả lời sự kiện được cho là xảy ra khi nào; recorded time cho biết hồ sơ ghi nhận khi nào. Nếu hệ thống dự báo lúc 08:00, bản ghi chỉ được tạo lúc 11:00 không thể được xem như predictor đã sẵn có lúc 08:00, dù nó mô tả sự kiện lúc 10:00. Feature cũng cần một availability time để dựng lại thông tin mô hình có thể nhìn thấy tại prediction time. (Nguồn 13; 34)

“Đây chính là lý do hợp đồng ingest của Huy giữ cả thời điểm sự kiện lẫn thời điểm dữ liệu sẵn có,” tôi nói. “Nếu chúng ta chỉ lưu một timestamp rồi gọi nó là thời gian, sau này không còn cách chắc chắn để tái dựng cutoff.”

Cách chọn horizon thay đổi câu hỏi. “Outcome trong sáu giờ” và “outcome trong hai ngày” không thể hoán đổi chỉ vì cả hai dùng cùng một event rule. Horizon cần liên hệ với intended use và khoảng thời gian người dùng có thể hành động. Một horizon rất dài có thể trộn nhiều giai đoạn chăm sóc khác nhau; một horizon quá ngắn có thể không khớp thời điểm can thiệp. Không có một giá trị mặc định đúng cho mọi dự báo. Nghiên cứu thời gian nói trên minh họa sự phụ thuộc giữa index, horizon và cách đánh giá trong những task cụ thể, chứ không quyết định horizon cho ASCLEPIUS. (Nguồn 30; 34)

## Khi không thấy sự kiện

Tôi thêm ba dòng vào timeline.

- **Ca A:** dự báo 08:00, event lúc 10:00, được ghi lúc 11:00, theo dõi qua hết horizon.
- **Ca B:** dự báo 08:00, không có event theo định nghĩa trong dữ liệu, theo dõi đầy đủ tới hôm sau.
- **Ca C:** dự báo 08:00, không thấy event, nhưng dữ liệu kết thúc lúc 20:00 cùng ngày.

Ca A là positive nếu event thỏa quy tắc và thuộc khoảng đã định. Ca B có thể là observed negative nếu nguồn theo dõi đủ để áp dụng quy tắc đến hết horizon. Ca C là censored hoặc chưa quan sát đủ theo protocol, không tự động là negative. Censoring nói rằng thời gian quan sát không cho biết đầy đủ outcome cần thiết; cách xử lý phụ thuộc câu hỏi nghiên cứu và thiết kế phân tích. (Nguồn 35)

“Nhưng nếu người đó rời bệnh viện lúc 20:00 thì sao?” Tuấn hỏi.

“Ta biết hồ sơ ở đây kết thúc lúc 20:00,” Lan nói. “Ta không thể suy ra từ đó rằng người ấy không có biến cố ở nơi khác.”

“Tốt,” tôi nói. “Vậy trạng thái dữ liệu phải nói đúng điều ta biết. Nếu quy tắc nghiên cứu cần follow-up đủ 24 giờ, ta phải có nguồn quan sát đáp ứng điều kiện đó, hoặc giữ outcome chưa xác định theo một policy được viết trước.”

Trong survival analysis, censoring được dùng để biểu diễn thời điểm outcome chưa thể biết trọn vẹn trong thời gian quan sát. Khái niệm này không tự chọn policy cho cohort của chúng ta. Nếu outcome có thể bị ngăn xảy ra bởi một competing event, mô hình và phép validation cần tính đến cấu trúc cạnh tranh đó. Khi ấy, mục tiêu có thể là cumulative incidence tại một horizon cụ thể, và cách đo calibration hay discrimination cũng cần phù hợp. Đây là một nhánh phương pháp riêng, chưa được chọn cho ASCLEPIUS. (Nguồn 39)

Điều nguy hiểm là biến “không thấy trong phần dữ liệu hiện có” thành “không xảy ra”. Khi đó nhãn gộp hai trạng thái: âm tính đã được theo dõi đủ và trạng thái chưa biết. Model sẽ học từ sự nhập nhằng ấy như thể nó là sự thật chắc chắn. Đó là một lựa chọn phân loại của nhóm, không phải thuộc tính hiển nhiên của record.

## Feature cutoff và leakage

Tôi kẻ vạch dọc tại 08:00. Bên trái là những thông tin được phép làm feature theo quy tắc hiện tại. Bên phải là những gì xảy ra hoặc trở nên sẵn có sau đó.

“Chỉ cần event time trước cutoff là được chứ?” Linh hỏi.

“Chưa đủ. Ta còn phải biết khi nào dữ liệu xuất hiện trong hệ thống mà mô hình dùng.”

Một giá trị đo lúc 07:30 nhưng được nhập lúc 09:00 có thể mang event time trước $t_0$, song chưa sẵn có cho dự báo lúc 08:00. Ngược lại, một order tạo lúc 07:00 có thể được cập nhật sau đó. Data contract cần giữ nghĩa của timestamp và version để cohort có thể tái tạo thông tin khả dụng tại cutoff. Nếu predictor lấy dữ liệu hậu index hoặc một proxy outcome được tạo sau đó, đánh giá có thể rò rỉ thông tin tương lai.

Fixture tổng hợp của chúng tôi có năm encounter viết thủ công. Script phân loại một event trong horizon là positive, một trường hợp theo dõi đủ nhưng không có event trong horizon là observed negative, và trường hợp theo dõi 12 giờ là censored/unobserved. Khi chạy, output ghi nhận một positive, ba observed negatives, một censored/unobserved. Encounter `SYN-E05` có feature chỉ sẵn có sau index. `SYN-P01` xuất hiện ở cả hai phía train và test trong phép chia minh họa theo hàng. Đây là kết quả quan sát được của script trên fixture tổng hợp, không phải phép đo cohort EHR hay ước lượng mức leakage trong thực tế. (Nguồn 38)

“Chúng ta vừa thấy ba lỗi dễ bỏ sót trong một bảng nhỏ,” tôi nói. “Horizon quyết định nhãn; thời gian quan sát quyết định có thể kết luận âm tính hay không; và cách chia có thể đặt cùng một người ở hai tập.”

Linh nhìn output. “Nhưng một row split vẫn có thể phù hợp nếu đơn vị deployment là encounter mới của bệnh nhân đã biết?”

“Đúng. Phép chia phải khớp câu hỏi đánh giá. Nếu muốn ước lượng khả năng tổng quát sang bệnh nhân chưa thấy, cần ngăn encounter của cùng bệnh nhân lọt vào cả train và test. Nếu muốn kiểm tra dữ liệu tương lai, split theo thời gian trả lời một câu hỏi khác. Nếu cần chuyển sang cơ sở khác, site split có thể phù hợp khi có dữ liệu đa site. Chúng không phải các biến thể để thử đi thử lại rồi chọn metric đẹp nhất.”

Một đánh giá theo thời gian có thể cho biết model được phát triển trên giai đoạn trước hoạt động ra sao ở một giai đoạn sau trong cùng nguồn; nó không tự loại trừ bệnh nhân lặp nếu không thêm quy tắc nhóm. Đánh giá theo site nhắm câu hỏi chuyển giao giữa cơ sở, và cũng cần kiểm tra khác biệt về population, predictor và outcome. Các hướng dẫn validation nhấn mạnh cần xác định trước câu hỏi và tránh thử nhiều phân hoạch cho tới khi tìm được kết quả thuận mắt. Trong các bản ghi y khoa có nhiều quan sát của cùng một người, tách theo patient giúp tránh việc những lần chụp liên quan lọt sang cả train và test; nguồn minh họa này tập trung vào radiology, nên nguyên tắc cần được áp dụng theo cấu trúc đơn vị dữ liệu của từng bài toán. (Nguồn 30; 37; 40)

Trong fixture, mã bệnh nhân `SYN-P01` hiện ở hai split. Đó là một overlap có thể kiểm trực tiếp, không phải bằng chứng rằng mô hình sẽ đạt kết quả sai bao nhiêu. Muốn quyết định split, trước hết phải biết hệ thống được kỳ vọng dùng trên encounter, bệnh nhân hay site nào, trong tương lai nào.

## Hồ sơ nhãn trước khi có mô hình

Lan khoanh vùng bảng trắng. “Tôi vẫn chưa đồng ý một outcome nào. Tôi muốn đề xuất một intended use có thể đánh giá rồi xem event nào thực sự trả lời được.”

“Đó là thứ tự đúng,” tôi nói. “Chúng ta chưa có quyền gọi một cột là sự thật chỉ vì query chạy được.”

Tôi đề nghị tạo một label specification phiên bản hóa. Nó sẽ ghi intended use và population; điều kiện đủ chuẩn và loại trừ; đơn vị dự báo; $t_0$; horizon; event rule; reference standard; nguồn và thời gian follow-up; policy cho censoring hoặc dữ liệu thiếu; feature availability cutoff; quy tắc split; phiên bản query; ngày trích xuất; và cách ghi các trường hợp bất đồng. Nếu một field chưa được nhóm quyết định, ghi rõ là chưa quyết định. Không dùng metric để quay lại chọn endpoint sau khi xem kết quả.

Tuấn nhìn lịch demo. “Vậy đến thứ Sáu mình trình bày được gì?”

“Ta có thể trình bày vì sao chưa có một score có thể diễn giải, cùng một ví dụ synthetic cho thấy nhãn thay đổi theo quy tắc,” tôi nói. “Đó là tiến độ kỹ thuật có thể kiểm chứng. Còn score cần một câu hỏi được clinical team xác nhận.”

Anh gạch chữ “risk score” khỏi milestone, thay bằng “label protocol review”. “Tôi sẽ giải thích đây là dependency, không phải một lần trễ vì model.”

Linh đề nghị đóng băng một cohort tổng hợp sau khi nhóm thống nhất quy tắc, rồi dùng logistic regression làm baseline. “Chưa chạy model,” cô nói. “Em muốn protocol cố định trước khi có performance để khỏi bị kết quả kéo về một lựa chọn tiện.”

“Được,” tôi nói. “Ghi cohort, query, mốc trích xuất, split và mọi giới hạn. Sau đó ta mới bàn baseline.”

Chúng tôi chưa chọn endpoint, chưa huấn luyện model và chưa có bằng chứng clinical benefit. Minh vẫn đang thu trace của AI Scribe; buổi họp về prediction không giải đáp nguyên nhân lỗi summary ban đầu. Trên bảng còn hai câu hỏi: ai sẽ dùng dự báo, và sự kiện nào đủ ý nghĩa để giúp họ hành động? Lần này, cả nhóm hiểu rằng câu trả lời phải đến trước con số.

## Tài liệu tham khảo

- **[13]** HL7 FHIR Release 4, version 4.0.1: Patient https://hl7.org/fhir/R4/patient.html (Scope and Usage); Encounter https://hl7.org/fhir/R4/encounter.html §§8.11.1–8.11.2; Observation https://hl7.org/fhir/R4/observation-definitions.html elements effective[x], issued, encounter, dataAbsentReason and value[x] (retrieved 2026-12-12). Normative/version-specific FHIR resource definitions for patient identity, encounter context/lifecycle, observation time and result availability, and one representation for missing expected value. Resource semantics do not guarantee source completeness, clinical validity or population of optional elements. (nguồn).
- **[30]** Moons KGM, Wolff RF, Riley RD, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. doi:10.1136/bmj-2024-082505. https://www.bmj.com/content/388/bmj-2024-082505 (retrieved 2026-12-12), Abstract, Step 1: Specify the intended purpose, and applicability discussion. Updated tool for assessing model development quality and evaluation risk of bias/applicability. Defines participant/data source, predictor, outcome and analysis domains and recommends intended-purpose framing with PICOTS. It is an appraisal tool and does not certify clinical utility or safety. (nguồn).
- **[31]** Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. doi:10.1136/bmj-2023-078378. https://www.bmj.com/content/385/bmj-2023-078378 (retrieved 2026-12-12), Abstract and scope. Reporting guideline for clinical prediction model studies using regression or machine learning. Reporting completeness does not itself demonstrate efficacy, clinical utility or safety. (nguồn).
- **[32]** Wolff RF, Moons KGM, Riley RD, et al. PROBAST: A Tool to Assess the Risk of Bias and Applicability of Prediction Model Studies. Ann Intern Med. 2019;170(1):51–58. doi:10.7326/M18-1376. Explanation and Elaboration: https://www.probast.org/wp-content/uploads/2020/02/aime201901010-m181377.pdf (retrieved 2026-12-12), Outcome domain, pp. 9–12 of PDF. Explains outcome/reference standard options including single measure, composite outcome and expert consensus, and how outcome classification error may bias model estimates and performance. PROBAST+AI is the later updated tool. (nguồn).
- **[33]** Moons KGM, de Groot JAH, Bouwmeester W, et al. Critical Appraisal and Data Extraction for Systematic Reviews of Prediction Modelling Studies: The CHARMS Checklist. PLoS Med. 2014;11(10):e1001744. doi:10.1371/journal.pmed.1001744. https://pmc.ncbi.nlm.nih.gov/articles/PMC4196729/ (retrieved 2026-12-12), outcome definition/measurement and reference standard sections. Checklist for systematic-review appraisal and data extraction. Notes that different reference standards may classify target status with different accuracy and affect comparability; it is not a clinical endpoint standard. (nguồn).
- **[34]** Sherman E, Gurm H, Balis U, Owens S, Wiens J. Leveraging Clinical Time-Series Data for Prediction: A Cautionary Tale. arXiv:1811.12520. 2018. https://arxiv.org/abs/1811.12520 (retrieved 2026-12-12), §§1, 3.1–3.2, 4.1, 5. Preprint study using MIMIC-III mortality and hypokalemia tasks. Defines prediction time and horizon and demonstrates that outcome-dependent indexing can yield unrealistically optimistic evaluation in its specific tasks. Results are dataset- and protocol-specific and do not generalize as ASCLEPIUS benchmarks. (nguồn).
- **[35]** McHugh ML, et al. Survival Analysis. StatPearls. NCBI Bookshelf NBK560604. https://www.ncbi.nlm.nih.gov/books/NBK560604/ (retrieved 2026-12-12), Definition/Introduction and Censoring sections. Introductory medical overview of censoring as incomplete knowledge of event time/outcome at the end of observation and its implications. It does not prescribe a study-specific cohort policy or provide a full competing-risk treatment. (nguồn).
- **[36]** van Os HJA, Kanning JP, Wermer MJH, Chavannes NH, Numans ME, Ruigrok YM, van Zwet EW, Putter H, Steyerberg EW, Groenwold RHH. Developing Clinical Prediction Models Using Primary Care Electronic Health Record Data: The Impact of Data Preparation Choices on Model Performance. Front Epidemiol. 2022;2:871630. doi:10.3389/fepid.2022.871630. https://pmc.ncbi.nlm.nih.gov/articles/PMC10910909/ (retrieved 2026-12-12), Abstract, Outcome Definition, Results and Strengths and Limitations. Dutch primary-care EHR cardiovascular prediction case study comparing outcome-definition and missing-data choices. Outcome-definition choices affected calibration in this study; the authors lacked a reference standard for the outcome in their dataset. Findings do not establish label quality or effect size in other tasks/populations. (nguồn).
- **[37]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 1): from development to external validation. BMJ. 2024;384:e074819. doi:10.1136/bmj-2023-074819. https://www.bmj.com/content/384/bmj-2023-074819.full.txt (retrieved 2026-12-12), validation and temporal validation sections. Methodological guidance describing internal, temporal and external validation and the different questions they address. Warns against repeatedly trying partitions until a satisfactory estimate appears. Split choice must match the intended target population and use. (nguồn).
- **[38]** Output from running the local experiment output with Python 3.9.6 and the standard library on five handcrafted synthetic encounters. It demonstrates one positive, three observed negatives, one censored/unobserved label, a feature available only after index time, and patient SYN-P01 appearing in both illustrative row splits. This verifies deterministic fixture behavior only, not endpoint validity, clinical data quality, leakage prevalence, or model performance. (quan sát cục bộ từ thí nghiệm).
- **[39]** van Geloven N, Giardiello D, Bonneville EF, et al. Validation of prediction models in the presence of competing risks: a guide through modern methods. BMJ. 2022;377:e069249. doi:10.1136/bmj-2021-069249. https://www.bmj.com/content/377/bmj-2021-069249 (retrieved 2026-12-12), sections on cumulative incidence and performance measures. Methodological guide to validating time-to-event prediction models with competing events. Defines cumulative incidence over a prediction horizon and explains that competing events must be accounted for in performance measures. Its methods address validation of specific competing-risk prediction targets and do not select an endpoint or estimand for ASCLEPIUS. (nguồn).
- **[40]** Rouzrokh P, Khosravi B, Faghani S, et al. Mitigating Bias in Radiology Machine Learning: 1. Data Handling. Radiol Artif Intell. 2022;4(5):e210290. doi:10.1148/ryai.210290. https://pmc.ncbi.nlm.nih.gov/articles/PMC9533091/ (retrieved 2026-12-12), § Step 3: Data Splitting, Leakage between Datasets. Radiology-focused methodological review explaining that repeated images or studies from the same patient across training and test splits can cause leakage and recommending patient-level separation. The article notes that principles may apply to other data types while the appropriate grouping depends on data structure and evaluation target. (nguồn).
