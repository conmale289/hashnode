---
title: "Chương 36: Một mô hình tốt trong phòng thí nghiệm chưa chắc hữu ích trong bệnh viện"
datePublished: 2026-12-15T04:51:48.863Z
cuid: cmxo85hyh000002qjduqp2ebg
slug: predictive-healthcare-ch036
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Một con số nội bộ đẹp có thể khiến cả phòng họp nhẹ nhõm. Nhưng nó nói được gì về một khoa khác, một tháng khác, hay về việc người bệnh có được chăm sóc tốt hơn? Câu hỏi ấy còn trên bảng từ buổi trước. Buổi trao đổi nối tiếp lần cả nhóm dựng đường cảnh báo chín giai đoạn vào tháng 10 năm 2026. Hôm nay, Minh muốn trả lời nhanh bằng một con số.

“Train đúng mười tám trên hai mươi, kiểm tra nội bộ đúng mười sáu trên hai mươi. Hai kết quả khá sát nhau. Ta có thể nói mô hình đã sẵn sàng để thử trong bệnh viện không?”

Tôi hỏi anh hai điều. Hai mươi hàng ấy là những ai? Và bốn lỗi nằm ở đâu trong mười sáu dự đoán đúng?

## Trước hết, xem mô hình đã được chấm trên dữ liệu nào

Linh mở bảng số đếm. Tám mươi hàng giả lập trong bài tập được chia thành bốn phần tách biệt: Train, Internal, Temporal và External, mỗi phần có hai mươi hàng. Trong mỗi phần, mười mã đầu thuộc nhóm A, mười mã sau thuộc nhóm B. Các nhóm và nhãn đều do chúng tôi dựng để học cách đọc kết quả. Chúng không đại diện cho nhóm dân số hay người bệnh thật.

Nhãn đích là \\(Y\\in\\{0,1\\}\\). Tín hiệu đầu vào là \\(F\\in\\{0,1\\}\\). Quy tắc đã được cố định trước khi đếm là \\(\\kern0pt Score=F\\), và dự đoán dương khi \\(\\kern0pt Score=1\\). Nói gọn, dự đoán bằng chính tín hiệu \\(\\kern0pt F\\). Không có mô hình nào được huấn luyện trên Train và quy tắc này không học tham số từ Train. Nhãn \\(\\kern0pt Y\\) cũng không phải kết quả tổn thương thận cấp.

Trong phần Internal, nhóm A có năm dự đoán dương đúng và năm dự đoán âm đúng. Cả mười hàng đều đúng. Nhóm B có ba dự đoán dương đúng, hai biến cố bị bỏ sót, hai báo động giả và ba dự đoán âm đúng. Nhóm B đúng sáu trên mười. Gộp hai nhóm, ta được mười sáu trên hai mươi, tức \\(\\kern0pt 0{,}80\\). Bốn lỗi của B vẫn nằm trong con số tổng ấy.

“Vậy 0,80 không hề nói mọi nhóm đều đạt 0,80,” Linh nhắc. “Nó là kết quả của mười trên mười ở A và sáu trên mười ở B.”

Với B, mẫu số cũng quyết định độ nhạy của con số. Nhóm có năm biến cố và năm trường hợp không biến cố. Chỉ cần một hàng đổi từ đúng sang sai, accuracy đổi \\(\\kern0pt 1/10=0{,}10\\), từ \\(\\kern0pt 0{,}60\\) thành \\(\\kern0pt 0{,}50\\) hoặc \\(\\kern0pt 0{,}70\\). Nếu một biến cố đổi từ bỏ sót sang phát hiện, sensitivity đổi \\(\\kern0pt 1/5=0{,}20\\). Một trường hợp không biến cố đổi từ báo động giả sang âm đúng cũng làm specificity đổi \\(\\kern0pt 1/5=0{,}20\\). Phần trăm nhóm con vì thế cần đi cùng số hàng và số biến cố.

Ở Temporal, phần dữ liệu thuộc một kỳ sau trong cùng bối cảnh giả lập, tổng cộng đúng mười hai trên hai mươi, hay \\(\\kern0pt 0{,}60\\). A đúng tám trên mười, B đúng bốn trên mười. So với Internal, cả hai nhóm đều giảm hai hàng trên mười. Ở External, bối cảnh giả lập đã đổi. Tổng đúng còn mười trên hai mươi, hay \\(\\kern0pt 0{,}50\\). A đúng sáu trên mười, giảm thêm hai hàng so với Temporal. B vẫn đúng bốn trên mười.

Ba phép so sánh cho ba tín hiệu khác nhau. Internal cho thấy khoảng cách A–B đã có ngay trong cùng kỳ. Temporal cho thấy cả hai nhóm cùng giảm ở kỳ sau. External cho thấy mức giảm khác nhau giữa hai nhóm khi bối cảnh đổi.

Linh viết lại toàn bộ số đếm. TP là dương tính thật, FN là âm tính giả, FP là dương tính giả và TN là âm tính thật. Cột “Đúng/tổng” cho biết tử số và mẫu số trực tiếp. Ba cột cuối lần lượt là accuracy (tỷ lệ dự đoán đúng), sensitivity (độ nhạy) và specificity (độ đặc hiệu).

| Phân hoạch | Nhóm | TP | FN | FP | TN | Đúng/tổng | Accuracy | Sensitivity | Specificity |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Train | A | 5 | 0 | 0 | 5 | 10/10 | 1,00 | 5/5 | 5/5 |
| Train | B | 4 | 1 | 1 | 4 | 8/10 | 0,80 | 4/5 | 4/5 |
| Train | ALL | 9 | 1 | 1 | 9 | 18/20 | 0,90 | 9/10 | 9/10 |
| Internal | A | 5 | 0 | 0 | 5 | 10/10 | 1,00 | 5/5 | 5/5 |
| Internal | B | 3 | 2 | 2 | 3 | 6/10 | 0,60 | 3/5 | 3/5 |
| Internal | ALL | 8 | 2 | 2 | 8 | 16/20 | 0,80 | 8/10 | 8/10 |
| Temporal | A | 4 | 1 | 1 | 4 | 8/10 | 0,80 | 4/5 | 4/5 |
| Temporal | B | 2 | 3 | 3 | 2 | 4/10 | 0,40 | 2/5 | 2/5 |
| Temporal | ALL | 6 | 4 | 4 | 6 | 12/20 | 0,60 | 6/10 | 6/10 |
| External | A | 3 | 2 | 2 | 3 | 6/10 | 0,60 | 3/5 | 3/5 |
| External | B | 2 | 3 | 3 | 2 | 4/10 | 0,40 | 2/5 | 2/5 |
| External | ALL | 5 | 5 | 5 | 5 | 10/20 | 0,50 | 5/10 | 5/10 |

Trong mỗi hàng A hoặc B có năm \\(\\kern0pt Y=1\\) và năm \\(\\kern0pt Y=0\\). Mỗi hàng ALL có mười nhãn dương và mười nhãn âm. Các số đếm còn có tính đối xứng: TP bằng TN, FN bằng FP. Bởi vậy sensitivity, specificity và accuracy bằng nhau trong cả mười hai hàng. Đây là hệ quả của cách dựng bảng cân bằng, không phải quy luật chung và cũng không phải tỷ lệ biến cố của một quần thể.

Minh nhìn lại lời vừa nói rồi tự sửa. “Tổng nội bộ 0,80 che mất B. Tôi không thể dùng riêng nó để nói đã sẵn sàng.”

Một nguy cơ khác là cùng một người xuất hiện ở cả hai phía của phép chia, hoặc dữ liệu đánh giá đã góp phần vào huấn luyện, tinh chỉnh siêu tham số hay chọn mô hình. Khi đó, kết quả có thể phản ánh việc mô hình đã gặp người ấy hoặc đã được lựa chọn theo chính phần đánh giá. Bài tập này loại khả năng đó bằng thiết kế: các mã hàng tách biệt và quy tắc không được học từ dữ liệu đánh giá. Điều này không kiểm tra được nguy cơ ấy trong một nghiên cứu thật.

Điểm \\(\\kern0pt F\\) trong bài tập chỉ có hai giá trị, 0 và 1. Nó không cho ta xác suất để đánh giá calibration (hiệu chuẩn). Tuy vậy, điểm nhị phân vẫn cho phép tính diện tích dưới đường cong ROC (ROC AUC) khi xử lý đúng các cặp hòa. Trong nhóm Internal gộp, 8 trong 10 ca dương được chấm 1 và 2 ca dương được chấm 0. Trong 10 ca âm, 2 được chấm 1 và 8 được chấm 0. Như vậy, trong 100 cặp dương–âm, 64 cặp được xếp đúng và 32 cặp hòa. Mỗi cặp hòa đóng góp nửa điểm, nên AUC là \\((64+0{,}5\\times32)/100=0{,}80\\). Đây chỉ là thứ hạng rất thô của điểm hai mức. Bài tập không phát xác suất và không đánh giá hiệu chuẩn.

## Sáu bậc đánh giá, sáu câu hỏi khác nhau

TRIPOD+AI mô tả kiểm định nội bộ là đánh giá hiệu năng trên cùng quần thể phát triển mô hình. Các cách làm gồm chia dữ liệu train–test, kiểm định chéo (cross-validation) và bootstrap (lấy mẫu lặp). Dữ liệu đánh giá cần tách khỏi dữ liệu dùng để huấn luyện, tinh chỉnh và chọn mô hình. Người tham gia không nên xuất hiện ở cả hai phía, và dữ liệu đánh giá nên đại diện cho quần thể dự định sử dụng.

Từ những câu hỏi đó, tôi dùng một thang sáu bậc do cuốn sách xây dựng. Các tên gọi và thứ tự dưới đây là khung sư phạm của chúng tôi, không phải thang sáu cấp do TRIPOD+AI công bố.

| Bậc | Câu hỏi | Chưa trả lời được | Bẫy cần tránh |
|---|---|---|---|
| 1. Kiểm định nội bộ (Internal) | Hiệu năng ra sao trên cùng quần thể hoặc quá trình sinh dữ liệu, với người tham gia tách khỏi dữ liệu phát triển? | Kỳ sau, bối cảnh khác, tính hữu dụng hay kết quả | Người tham gia trùng giữa huấn luyện, tinh chỉnh, chọn mô hình và đánh giá; tách hàng nhưng cùng người |
| 2. Kiểm định theo thời gian (Temporal) | Quy tắc đã cố định còn hoạt động ở kỳ sau trong cùng bối cảnh không? | Bối cảnh khác hoặc việc dùng sống | Tinh chỉnh theo kỳ đánh giá; ước lượng tiền xử lý trên cả hai kỳ |
| 3. Kiểm định ngoài (External) | Hiệu năng có giữ ở bối cảnh hoặc quần thể khác không? | Hữu dụng tại nơi triển khai hay hiệu quả với người bệnh | Tinh chỉnh theo mẫu ngoài; người tham gia trùng; ước lượng tiền xử lý trên cả hai phía |
| 4. Chạy tiến cứu không hiển thị (Prospective silent) | Khi chạy theo thời gian thật nhưng không hiển thị, đầu vào, độ sẵn sàng và số cảnh báo có giống điều ta dự kiến? | Phản ứng người dùng, đồng thuận, gián đoạn quy trình, an toàn khi dùng, hiệu quả hay kết quả | Đọc số chạy câm như bằng chứng dùng sống; sửa phiên bản trong lúc vẫn gọi là quan sát độc lập |
| 5. Thử trong quy trình thật (Live workflow) | Khi đầu ra được hiển thị, người dùng có nhận, hiểu, hành động, ghi đè hay bỏ qua ra sao? Lỗi và thay đổi nào xảy ra? | Lợi ích về kết quả người bệnh | Không ghi phiên bản; xem đồng thuận là bằng chứng hệ thống đúng |
| 6. Đánh giá tác động lâm sàng (Clinical impact) | Dùng hệ thống có làm thay đổi quyết định và kết quả so với không dùng không? | Tính đúng vĩnh viễn ở mọi phiên bản và bối cảnh | Gán kết quả cho điểm số trong khi màn hình, chính sách, nhân sự hay hành động cũng đổi |

Ba bậc đầu kiểm tra quy tắc có giữ được hiệu năng trong cùng quá trình sinh dữ liệu, ở kỳ sau, hay ở bối cảnh khác. Mỗi phép thử chỉ nói về kỳ hoặc bối cảnh đã đánh giá. Chúng không cho biết hệ thống có được dùng đúng, có đổi quyết định hay cải thiện sức khỏe hay không.

Để phép đánh giá còn độc lập, người tham gia không được trùng giữa các phần dữ liệu. Nếu một người đóng góp hai hàng rồi mỗi hàng bị chia sang một phía, mã hàng tuy khác nhưng người tham gia vẫn trùng. Tương tự, nếu phương pháp điền giá trị thiếu, bộ chuẩn hóa hoặc bộ chọn đặc trưng được ước lượng trên cả dữ liệu phát triển lẫn đánh giá trước khi chia, thông tin của phía đánh giá đã lọt vào quá trình phát triển. TRIPOD+AI yêu cầu báo cáo sự tách biệt và khác biệt giữa các bộ dữ liệu; những ví dụ rò rỉ tiền xử lý này là lập luận thiết kế của sách, không phải tên mục riêng trong hướng dẫn.

Ba bậc cuối hỏi những điều dữ liệu hồi cứu không thể trả lời. Chạy prospective silent đưa hệ thống vào luồng dữ liệu thật nhưng giấu đầu ra, nên có thể đo đầu vào, độ sẵn sàng và số cảnh báo theo thời gian. Vì người dùng không thấy cảnh báo, phép thử ấy không đo cách họ phản ứng hay có làm theo hay không. Live workflow quan sát việc hiển thị và sử dụng trong quy trình thật. Clinical impact đi xa hơn để xem quyết định và kết quả có đổi so với cách chăm sóc không dùng hệ thống hay không. Chạy câm là bước thiết kế do sách đề xuất. DECIDE-AI hướng tới báo cáo đánh giá sống giai đoạn sớm, gồm quy trình, thời điểm, an toàn, yếu tố con người, thay đổi hệ thống và mức độ khớp giữa người dùng với hệ thống.

Khi thiết kế bước hiển thị sau này, cần làm rõ ai nhận đầu ra và với vai trò gì, ai giữ quyết định cuối, và người dùng ghi nhận bất đồng hoặc ghi đè ra sao. Đây là các câu hỏi thiết kế còn mở cho PROMETHEUS, không phải kết quả đã quan sát. Trước khi diễn giải số chạy câm, phiên bản cần được giữ ổn định; nếu dữ liệu kỳ chạy được dùng để sửa phiên bản, kỳ đó không còn là đánh giá độc lập của cùng một quy tắc.

## Một thước đo không thể trả lời mọi câu hỏi

Discrimination (khả năng phân biệt) hỏi mô hình xếp người có kết quả và người không có kết quả tốt đến đâu. Với kết cục nhị phân, các thước thường gặp là c-statistic hay AUC. Với dữ liệu thời gian–sự kiện, thường dùng c-index. Những thước này nói về thứ hạng. Chúng không tự cho biết xác suất dự báo có khớp với tần suất quan sát, ngưỡng hành động có phù hợp, quy trình có hoạt động hay người bệnh có tốt lên không.

Calibration (hiệu chuẩn) hỏi các giá trị mô hình ước lượng có khớp với kết quả quan sát không. Có thể xem điều đó bằng đồ thị, với giá trị ước lượng trên trục hoành, kết quả quan sát trên trục tung và một đường cong mềm. Đồ thị hiệu chuẩn và độ dốc hiệu chuẩn là hai ví dụ. Một mô hình có thứ hạng tốt vẫn có thể cho xác suất lệch. Một mô hình có xác suất khớp cũng có thể không phân biệt được ai.

Clinical utility (tính hữu ích lâm sàng) hỏi việc dùng mô hình có thể mang lại lợi ích trong một quyết định cụ thể hay không. Phân tích đường cong quyết định (decision curve analysis) là một ví dụ được nêu trong TRIPOD+AI. Khi báo cáo hiệu năng, cần giải thích vì sao chọn từng thước đo hoặc biểu đồ. Lợi ích ròng tính hồi cứu vẫn dựa trên các giả định về ngưỡng và hệ quả. Nó chưa quan sát người dùng thật sự hành động.

Hai khái niệm tiếp theo là cách cuốn sách phân biệt câu hỏi thiết kế. Clinical effectiveness (hiệu quả trong quy trình lâm sàng) hỏi đầu ra khi được dùng trong quy trình dự định có làm thay đổi quyết định hoặc quy trình như mong muốn không. Patient outcomes (kết quả sức khỏe) hỏi người bệnh có tốt hơn và liệu thay đổi ấy có thể quy cho việc dùng hệ thống không. Quyết định thay đổi không đồng nghĩa kết quả tốt hơn.

“Nếu AUC tăng, nghĩa là hệ thống hữu ích hơn chứ?” Minh hỏi.

“AUC chỉ trả lời chuyện xếp hạng,” Linh nói. “Nó không cho biết hiệu chuẩn, ngưỡng, quy trình hay kết quả.”

Tương tự, hiệu chuẩn tốt không thể tạo thay đổi chăm sóc nếu không ai nhìn thấy hoặc hành động theo đầu ra. Và hiệu năng hồi cứu tốt chưa phải bằng chứng về lợi ích lâm sàng. TRIPOD+AI là hướng dẫn báo cáo, không phải quy trình phát triển mô hình hay công cụ phê duyệt chất lượng. Hoàn thành các mục báo cáo không tự bảo đảm nghiên cứu tốt. Một mô hình cũng không giữ danh hiệu “đã kiểm định” bất kể phiên bản, thời gian và bối cảnh.

Vậy Internal \\(\\kern0pt 0{,}80\\) bảo vệ được lời khẳng định nào? Chỉ lời này: trong hai mươi hàng Internal giả lập thuộc cùng kỳ, lớp dự đoán \\(\\kern0pt F\\) khớp nhãn \\(\\kern0pt Y\\) ở mười sáu hàng. Bảng theo nhóm cho biết cả bốn lỗi đều nằm ở nhóm B. Kết quả ấy không nói được gì về kỳ sau, bối cảnh khác, quyết định của người dùng hay sức khỏe người bệnh.

## Nhóm con cần có tử số, mẫu số và bất định

Linh quay lại hàng B. “Mười hàng là ít để một phần trăm đứng vững,” cô nói. “Ta phải cho người đọc biết nó dao động ra sao khi dữ liệu còn ít.”

Trong khung thiết kế của cuốn sách, báo cáo nhóm con cần nêu cách tiếp cận công bằng, lý do lựa chọn, ước lượng hiệu năng cùng khoảng tin cậy, cỡ mẫu và số biến cố. Tính đại diện không tự bảo đảm công bằng. TRIPOD+AI là hướng dẫn báo cáo nghiên cứu phát triển và đánh giá mô hình dự báo, không phải thang đo chất lượng hay công cụ phê duyệt.

Hướng dẫn làm rõ các điểm này ở nhiều mục: mục 14 yêu cầu mô tả cách tiếp cận công bằng và lý do; phần thuật ngữ giải thích công bằng là tránh phân biệt đối xử dựa trên tuổi, chủng tộc/dân tộc, giới tính hay tình trạng kinh tế-xã hội. Mục 23a yêu cầu báo cáo ước lượng hiệu năng kèm khoảng tin cậy cho các nhóm con then chốt. Mục 20b yêu cầu mô tả cỡ mẫu, số biến cố và khác biệt giữa các nhóm dân số trong từng nguồn hoặc bối cảnh. Mục 25 yêu cầu diễn giải vấn đề công bằng theo mục tiêu nghiên cứu và nghiên cứu trước. Nếu dữ liệu đánh giá không đại diện quần thể đích, ước lượng hiệu năng ở nhóm con có thể lệch; có đại diện tốt vẫn chưa đủ để bảo đảm công bằng.

Trong mười hàng của B có năm biến cố. Một hàng làm accuracy thay đổi \\(\\kern0pt 0{,}10\\); một biến cố làm sensitivity thay đổi \\(\\kern0pt 0{,}20\\). Vì vậy, báo cáo một tỷ lệ nhóm mà thiếu số hàng và số biến cố sẽ che mất độ nhạy của nó với từng quan sát. Với nghiên cứu thật, cần kèm khoảng tin cậy cho ước lượng. Bài tập này không tính khoảng tin cậy và cũng không đề xuất ngưỡng cỡ mẫu tối thiểu từ mười hàng giả lập.

Những nhãn A và B ở đây không đại diện cho thuộc tính xã hội hay lâm sàng nào. Bảng chỉ cho thấy vì sao cần xem nhóm con bên cạnh kết quả tổng. Nó không đánh giá tính công bằng của một hệ thống thật, và chúng tôi không gán một công thức đo công bằng cụ thể nào cho TRIPOD+AI.

## Điểm thăm dò ngoài miền quan sát

Minh hỏi: “Nếu công cụ giải thích cho biết mô hình dựa vào đặc trưng nào thì sao? Ta có thể dùng nó để kiểm tra kết luận không?”

Hãy hình dung hai đặc trưng giả lập \\(\\kern0pt u\\) và \\(\\kern0pt v\\), không mang ý nghĩa lâm sàng. Ở cả hai bối cảnh trong ví dụ, dữ liệu quan sát chỉ nằm trong \\(u\\in\[0,2\]\\) và \\(v\\in\[0,2\]\\). Một hàng nằm tại \\(\\kern0pt (1,1)\\). Một phép thăm dò lại có thể tạo điểm \\(\\kern0pt (3,1)\\), ngoài miền quan sát theo \\(\\kern0pt u\\), hoặc \\(\\kern0pt (1,-1)\\), ngoài miền theo \\(\\kern0pt v\\).

Hai điểm ấy giúp thấy một giới hạn đơn giản. Nếu lời giải thích được tính trên các đầu vào ngoài miền quan sát, nó mô tả cách quy tắc phản ứng với các điểm đó. Nó không tự cho biết quy tắc vận hành trên dữ liệu thật. Việc tạo các điểm thăm dò có thể hữu ích để đặt câu hỏi, nhưng không biến lời giải thích thành bằng chứng nhân quả, bằng chứng công bằng trên dữ liệu thật hay bằng chứng an toàn lâm sàng.

Ví dụ này là phép suy luận trên hai khoảng đã dựng. Nó không chạy LIME hay SHAP, cũng không tạo kết quả giải thích cho PROMETHEUS.

Một nghiên cứu của Slack và cộng sự cho thấy vì sao cần thận trọng với loại giải thích này. LIME và SHAP tạo các điểm nhiễu quanh đầu vào rồi xem dự đoán đổi ra sao. Những điểm đó có thể nằm ngoài phân bố dữ liệu thật. Nhóm tác giả dựng một lớp “giàn giáo” nhận ra điểm ngoài phân bố: trên các điểm nhiễu, bộ phân loại bắt chước một quy tắc vô hại; trên dữ liệu thật, nó giữ nguyên hành vi thiên lệch của bộ phân loại gốc. Nhờ vậy, giải thích hậu kiểm có thể trông vô hại dù dự đoán trên dữ liệu thật vẫn dựa vào đặc trưng nhạy cảm.

Thử nghiệm dùng COMPAS, Communities and Crime và German credit, với bộ phân loại thiên lệch được dựng tổng hợp; đó không phải dữ liệu y tế và không cho biết PROMETHEUS sẽ hành xử thế nào. Trong cấu hình SHAP có một đặc trưng tấn công, giải thích bị dịch khỏi đặc trưng nhạy cảm ở 100% điểm giữ ngoài của Communities and Crime, 84% của COMPAS và 85% của German credit. Khi dùng hai đặc trưng tấn công, việc đẩy đặc trưng nhạy cảm khỏi vị trí đầu trong xếp hạng kém thành công hơn: tỷ lệ là 67% với COMPAS và 71% với Communities and Crime. Bài báo liên hệ mức giảm với tính “đúng cục bộ” của SHAP: các phân bổ phải cộng thành chênh lệch giữa dự đoán của điểm đang xét và dự đoán trung bình trên phân bố nền; khi không có một đặc trưng trội, phần đóng góp trải ra nhiều đặc trưng. Đây là sức chống chịu một phần trong cấu hình đó, không phải bảo đảm SHAP miễn nhiễm với tấn công.

## Từ chạy câm đến tác động lên người bệnh

Lan nhìn lại hai hàng tổng và B. “Nếu dữ liệu thật cho thấy một nhóm có kết quả kém hơn con số chung, đó là câu hỏi cần nhóm lâm sàng xem xét. Nhưng B ở đây chỉ là nhãn giả lập. Tôi không thể đưa ra nhận định lâm sàng từ bảng này.”

Ở bước chạy câm, hệ thống có thể chạy trên dữ liệu đến theo thời gian thật và ghi lại đầu vào, độ sẵn sàng, điểm số cùng các cảnh báo sẽ phát hoặc bị chế áp. Đầu ra không hiển thị cho bác sĩ. Vì thế, chạy câm giúp đo gánh nặng cảnh báo giả định và hành vi dữ liệu trong luồng thật. Nó không cho biết bác sĩ có nhận, hiểu hay làm theo cảnh báo, cũng không chứng minh an toàn khi sử dụng, hiệu quả hay cải thiện kết quả.

Nếu chạy câm tiếp tục thay đổi phiên bản, mỗi kết quả không còn mô tả cùng một hệ thống. Nếu kết quả trong kỳ chạy được dùng để sửa phiên bản đang quan sát, kỳ đó cũng không còn độc lập với quá trình phát triển. Khi đầu ra được hiển thị trong một quy trình thật, cần ghi phiên bản, lỗi, thay đổi và phản ứng của người dùng. Người dùng chỉ có thể phản ứng với đầu ra họ thực sự nhìn thấy.

Minh nhìn lại đề nghị ban đầu. “Vậy từ 0,80 ta không thể nhảy thẳng sang dùng trong bệnh viện.”

“Đúng,” tôi nói. “Ta còn phải hỏi hệ thống có giữ được hiệu năng, có phù hợp với quy trình, và có cải thiện kết quả hay không. Đó là các câu hỏi riêng.”

Kết quả đánh giá hồi cứu không đồng nghĩa với hiệu quả lâm sàng đã được chứng minh. Sáu bậc trong chương là khung thiết kế để giữ các câu hỏi ấy tách biệt. Các thước discrimination, calibration và clinical utility cũng trả lời những câu khác nhau với clinical effectiveness và patient outcomes.

Đối với PROMETHEUS, hợp đồng tổn thương thận cấp vẫn là hợp đồng tạm thời đang dùng trong phần việc này, thay cho ứng viên chuyển ICU ngoài kế hoạch vì hiện có định nghĩa vận hành đầy đủ nhất. Ứng viên chuyển ICU chưa bị bác bỏ. Chương này không chọn mô hình, đặc trưng, ngưỡng, nhóm con hay phương án triển khai. Các ô về giám sát, điều kiện không đưa ra điểm dự báo (abstain), phương án dự phòng và người ra quyết định cuối cùng vẫn để trống. Bài tập giả lập không có dữ liệu bệnh nhân thật, mô hình đã huấn luyện hay bằng chứng lâm sàng.

Linh khép buổi bằng câu hỏi chưa có đáp án: “Nếu quần thể, quy trình đo hoặc quan hệ trong dữ liệu đổi, làm sao nhận ra trước khi một con số tổng đẹp lại che mất chuyện đó?”

## Ghi chú thực thi

Các số đếm trong bảng được tính lại từ TP, FN, FP và TN. Quy tắc kiểm tra của chương đã chạy trong kho mã riêng của tác giả với `.venv\Scripts\python.exe`; lần chạy thoát mã 0 và các kiểm tra trên bộ số liệu giả lập đều đạt. Đây là xác minh số học cho 80 mã hàng tách biệt, không phải huấn luyện mô hình, kiểm định lâm sàng hay xác minh PC001. Mã nguồn chưa được công khai.

## Tài liệu tham khảo và đọc thêm

- Collins và cộng sự. [Evaluation of clinical prediction models (part 1): from development to external validation](https://doi.org/10.1136/bmj-2023-074819). BMJ, 2024.
- Collins và cộng sự. [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378). BMJ, 2024.
- Vasey và cộng sự. [Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI](https://doi.org/10.1038/s41591-022-01772-9). Nature Medicine, 2022.
- Riley và cộng sự. [Evaluation of clinical prediction models (part 2): how to undertake an external validation study](https://doi.org/10.1136/bmj-2023-074820). BMJ, 2024.
- Slack và cộng sự. [Fooling LIME and SHAP: Adversarial Attacks on Post hoc Explanation Methods](https://doi.org/10.1145/3375627.3375830). Proceedings of AIES, 2020.
