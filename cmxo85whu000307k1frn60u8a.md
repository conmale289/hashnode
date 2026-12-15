---
title: "Chương 40: Giá trị của một dự báo nằm ở những gì con người có thể làm tiếp theo"
datePublished: 2026-12-15T04:52:07.735Z
cuid: cmxo85whu000307k1frn60u8a
slug: predictive-healthcare-ch040
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

“Em cứ hỏi mô hình chính xác đến đâu. Em chưa hỏi cảnh báo có đến kịp lúc không.”

Buổi rà soát cuối cùng của chúng tôi diễn ra vào một buổi chiều thuộc những ngày cuối của tháng Mười năm 2026. Minh mở lại notebook và báo cáo đã gửi cho tôi vào buổi chiều đầu tiên. Trang đánh giá vẫn ghi accuracy gần 99%. Bên dưới là những ví dụ mà theo lời Minh kể khi ấy, Lan nhận xét rằng vài cảnh báo xuất hiện sau khi bác sĩ đã nhận ra bất thường.

Minh phóng to phần tạo đặc trưng. “Em lấy dữ liệu từ hồ sơ, rồi đưa vào bảng đánh giá. Lúc đó anh hỏi dữ liệu xuất hiện khi nào. Em đã trả lời nó đến từ đâu.”

Cậu đặt cạnh notebook một trục thời gian vừa vẽ. “Ở mỗi mốc dự báo, em cần biết phiên bản nào đã được nguồn công bố, đã đến hệ thống và được xử lý xong. Còn phải xem sự kiện có nằm trong khoảng quan sát cho phép không. Một kết quả đo từ trước mốc vẫn có thể đến sau mốc.”

Huy chỉ vào trục. “Và nếu không có lịch sử giao nhận, mình không thể khẳng định hồi cứu đã tái dựng đúng những gì hệ thống biết.”

Minh quay lại bảng chỉ số. “Ngay cả khi dữ liệu qua được phép kiểm ấy, em vẫn cần biết một hàng là gì, biến cố nào được cảnh báo trước, cảnh báo sớm bao lâu và có bao nhiêu lần làm phiền người nhận.”

Tôi nhớ câu hỏi cuối buổi trước của Lan. Nếu điểm số đúng mà không còn bước người an toàn nào tiếp theo, dự báo ấy đáng giá bằng gì?

Báo cáo đầu truyện thuộc câu chuyện hư cấu. Nhận xét về cảnh báo muộn là manh mối, chưa xác định được nguyên nhân. Rò rỉ thời gian, lịch phát điểm hay chân trời không khớp công việc đều là giả thuyết cần điều tra. PROMETHEUS vẫn chưa chọn tập dữ liệu, chưa huấn luyện trên dữ liệu thật và chưa được xác thực lâm sàng. Sơ đồ của chúng tôi vẫn nằm trên giấy.

## Đặt lại câu hỏi cho notebook

“Giả sử điểm kia xếp hạng tốt,” Linh nói. “Xếp hạng không cho biết xác suất có khớp tần suất xảy ra trong quần thể và khoảng thời gian đang xét không. Nó cũng không cho biết ngưỡng nào đáng dùng.”

Lan kéo báo cáo lại gần. “Nếu chỉ có điểm số, tôi chưa biết cần làm gì với nó. Trước hết phải biết nó nói về ai, biến cố nào, và người nhận còn đủ thời gian xem xét hay không.”

Chúng tôi từng dùng chữ “trở nặng” như thể đó là một kết cục duy nhất. Hợp đồng nghiên cứu tạm thời hiện xét tổn thương thận cấp mới phát giai đoạn ít nhất 1 trong sáu giờ. Nó thay ứng viên chuyển ICU ngoài kế hoạch trong phần việc từ đây vì có định nghĩa vận hành đầy đủ nhất trong các ứng viên đã bàn. Ứng viên chuyển ICU chưa bị bác. Hợp đồng thận còn phụ thuộc quyền dùng dữ liệu, giá trị nền, dấu thời gian kết quả, nước tiểu và cân nặng. Nếu không đủ điều kiện, nhóm phải xem lại tính khả thi và ghi rõ thay đổi.

Minh thêm vào trang câu hỏi của mình. “Điểm bất thường cũng chưa phải xác suất biến cố trong sáu giờ. Và một ngưỡng thử trong phát triển chưa phải chính sách cảnh báo.”

“Chính sách còn phải tính đến cảnh báo lặp,” Lan nói. “Một người được nhắc nhiều lần không đồng nghĩa nhiều biến cố được nhận ra sớm.”

Một dấu vết quy trình, như số lệnh trước mốc, có thể giúp chẩn đoán mô hình đang dựa vào đâu. Nó vẫn phải qua kiểm tra thời gian, so sánh khi bỏ đặc trưng ấy và đánh giá ở nơi khác. Khả năng tách nhóm trong một mẫu không biến nó thành bằng chứng sinh lý. Tương tự, một mô hình sâu hơn cần được so sánh theo tiêu chí đã định, cùng câu hỏi và cách chia dữ liệu phù hợp. Sự mới mẻ không tự trả lời được Lan.

## Những hướng đi còn phải chứng minh

Minh hỏi liệu những điều vừa học có khiến chúng tôi từ bỏ các hướng mới. Linh kéo bản kiến trúc lại giữa bàn. “Không. Chỉ cần mỗi hướng trả lời được câu hỏi nó hứa giải quyết, rồi chịu cùng phép kiểm về thời gian và bằng chứng.”

**Nguy cơ cá nhân hóa theo thời gian.** Đường cơ sở và quỹ đạo nguy cơ của từng người có thể bổ sung cho thông tin quần thể, còn mô hình sống sót cho phép đặt câu hỏi tại các mốc cập nhật. Muốn ghép hai ý, trước hết phải có dữ liệu được phép dùng để ước lượng nền và quỹ đạo, rồi kiểm tra hiệu chuẩn, lợi ích và gánh nặng của các lần cập nhật. Chúng tôi chưa thực hiện việc đó.

**Mô hình nền cho hồ sơ dọc.** Biểu diễn học từ chuỗi hồ sơ có thể là một điểm xuất phát để chuyển giao sang bài toán khác. Nhưng nhóm phải kiểm tra cách tiền huấn luyện, dữ liệu và khả năng chuyển sang bối cảnh mới, sau đó đánh giá riêng cho hợp đồng của mình. Chúng tôi chưa tải, chạy hay huấn luyện mô hình tiền huấn luyện nào.

**Học liên hợp.** Huy nêu một cách hình dung cơ chế trung bình liên hợp. Dữ liệu được giữ ở các máy khách, mỗi máy học cục bộ rồi gửi cập nhật để máy chủ tổng hợp. Trong ví dụ giả định, máy thứ nhất có 300 mẫu và vectơ trọng số \\(\\kern0pt w\_1=\[2,0\]\\), máy thứ hai có 100 mẫu và \\(\\kern0pt w\_2=\[0,2\]\\). Trọng số theo số mẫu lần lượt là \\(\\kern0pt 300/400=3/4\\) và \\(\\kern0pt 100/400=1/4\\), cộng bằng 1. Khi trung bình các vectơ theo trọng số ấy, kết quả là

$$\\frac{300w\_1+100w\_2}{400}=\[1{,}5; 0{,}5\].$$

Đây chỉ là phép tính minh họa, không phải lần huấn luyện. [McMahan và cộng sự](https://arxiv.org/abs/1602.05629) mô tả gộp cập nhật khi dữ liệu ở lại thiết bị. Giữ dữ liệu thô tại chỗ không tự bảo đảm riêng tư. Nếu áp dụng cho các cơ sở y tế, còn phải chứng minh sự sẵn sàng tham gia của các cơ sở, chi phí trao đổi cập nhật, cách xử lý dữ liệu khác biệt giữa họ, bảo vệ cập nhật, tuân thủ và hiệu năng ở bối cảnh dự kiến.

**Kết hợp nhiều loại dữ liệu.** Hình ảnh, chuỗi đo và hồ sơ có thể bổ sung cho nhau, nhưng mỗi nguồn phải được kiểm theo thời điểm thực sự dùng được tại cùng mốc dự báo. Nhóm sẽ cần so sánh đóng góp của từng nguồn và kiểm tra tình huống thiếu nguồn. Lợi ích của việc kết hợp vẫn cần được chứng minh, chưa có phương pháp ghép nào được chọn.

**Nhân quả và điều trị.** Lan hỏi nếu một dự báo khiến người chăm sóc thay đổi cách xử trí, kết quả sau đó còn trả lời cùng câu hỏi không. Một dự báo nguy cơ dưới cách chăm sóc đã quan sát không tự cho biết hiệu quả của việc đổi điều trị. [Van Geloven và cộng sự](https://doi.org/10.1007/s10654-020-00636-1) nhấn mạnh cần xác định câu hỏi dự báo liên quan thế nào tới điều trị sau mốc. Muốn ước lượng hiệu quả can thiệp, nhóm còn phải xác định đại lượng cần ước lượng, chiến lược nhận dạng và phương pháp phù hợp. Không được đưa chăm sóc xảy ra sau mốc vào đầu vào như thể đã biết từ trước.

**Học liên tục có kiểm soát.** Mô hình học từ dữ liệu mới có thể mất kiến thức cũ. Các hướng được bàn gồm phạt thay đổi trọng số, mở rộng kiến trúc và phát lại dữ liệu cũ. Để thấy đánh đổi giữa giữ kiến thức và học mới, Minh viết một ví dụ thuần toán. Gọi \\(\\theta\\) là tham số vô thứ nguyên và \\(\\lambda\\) là hệ số phạt vô thứ nguyên, nhiệm vụ cũ có điểm tối ưu tại \\(\\theta=0\\), nhiệm vụ mới tại \\(\\theta=2\\). Hàm mất mát giả định là

$$L(\\theta)=(\\theta-2)^2+\\lambda\\theta^2.$$

Với \\(\\lambda=1\\), điều kiện \\(2(\\theta-2)+2\\lambda\\theta=0\\) cho \\(\\theta^\*=1\\). Khi \\(\\lambda=0\\), nghiệm là \\(\\theta^\*=2\\). Trong ví dụ này, hệ số phạt giúp giữ tham số gần nghiệm cũ hơn, đổi lại không đạt tối ưu riêng của nhiệm vụ mới. Nó không chứng minh một thuật toán cụ thể tránh quên. [Tổng quan của Parisi và cộng sự](https://arxiv.org/abs/1802.07569) bàn về học liên tục và hiện tượng quên trên dòng dữ liệu thay đổi. Với ứng dụng lâm sàng, vẫn cần quy định dòng đánh giá, cách đo quên và nguy cơ đối với người bệnh.

**Giới hạn của y học chính xác.** Kết quả trung bình của một quần thể có thể không mô tả tốt từng người. Trong ví dụ nhóm nhỏ đã bàn, đổi một hàng làm accuracy đổi một phần mười. Đó là tính chất của mẫu minh họa, không phải hiệu ứng đo được ở bệnh nhân. Muốn xét hiệu quả điều trị khác nhau giữa các nhóm, cần nghiên cứu và phân tích phù hợp. Dữ liệu khác nhau giữa các cơ sở trong học liên hợp hay nhiệm vụ thay đổi trong học liên tục không đồng nghĩa với khác biệt hiệu quả điều trị.

## Một dự báo đáng giá khi nào?

Nam quay về đường đi từ điểm số tới người nhận. “Nếu dữ liệu quá cũ, xử lý lỗi hoặc điểm đến trễ, hệ thống phải báo rõ tình trạng đó. Không thể hiển thị điểm cũ như điểm hiện hành.”

Huy tiếp lời. “Và phải giữ dấu vết phiên bản, thời điểm nguồn công bố, thời điểm đến và xử lý, để kiểm lại thông tin đã thực sự có tại mốc.”

Lan trả lời câu hỏi của chính mình bằng một tình huống thiết kế. “Nếu một cảnh báo có thể tới đủ sớm để người phù hợp xem lại thông tin liên quan, đối chiếu tình trạng hiện tại và cân nhắc bước tiếp theo theo quy trình đã thống nhất, nó có thể có giá trị. Nếu người đó không có mặt, thông tin không đáng tin, hoặc không còn bước an toàn nào có thể làm, một điểm đúng trên báo cáo chưa đủ.”

Cô nói thêm rằng bước tiếp theo cụ thể, người nhận, thời gian cần thiết và cách xử trí đều phải được thiết kế, đánh giá và phê duyệt cùng những người liên quan. Chưa có ngưỡng hay hành động lâm sàng nào được chọn. Khi đường dự báo hỏng, phương án dự phòng trong thiết kế là chăm sóc thông thường tiếp tục, không phụ thuộc vào một điểm số giả vờ còn hiệu lực.

Linh đặt câu hỏi về bằng chứng. Trước khi đề nghị dùng một phiên bản, nhóm cần kiểm tra nội bộ, theo thời gian và tại nơi khác, rồi đánh giá tiến cứu và trong quy trình thực tế. Phân biệt khả năng xếp hạng, hiệu chuẩn, giá trị của chính sách, tác động tới công việc và kết cục giúp không nhầm một kết quả sớm với thành công lâm sàng. Cảnh báo dịch chuyển chỉ mở cuộc điều tra. Nó không tự chứng minh nguyên nhân hay cho phép tự huấn luyện lại.

Nếu có phiên bản mới, thiết kế đề xuất so sánh trong bóng, đánh giá độc lập trên dữ liệu không dùng để khớp hoặc chọn phiên bản, có người phê duyệt và giữ khả năng quay về bản trước. Người chịu trách nhiệm cuối cùng vẫn chưa được phân công. Đây là các yêu cầu cho tương lai, chưa phải quy trình đã vận hành.

Minh trở lại notebook. Cậu để nguyên con số gần 99%, rồi thêm ngay phía dưới một câu hỏi mới cho lần kiểm tra sau.

“Thông tin này có đến đủ sớm, đủ đáng tin và đủ hữu ích để một người có thể chọn bước tiếp theo phù hợp không?”

Lần này, cậu không viết câu trả lời sẵn.

## Tài liệu tham khảo và đọc thêm

- [McMahan và cộng sự — Communication-Efficient Learning of Deep Networks from Decentralized Data](https://arxiv.org/abs/1602.05629), trung bình liên hợp trên dữ liệu phân tán.
- [Rieke và cộng sự — The future of digital health with federated learning](https://doi.org/10.1038/s41746-020-00323-1), góc nhìn về học liên hợp trong y tế số.
- [Parisi và cộng sự — Continual Lifelong Learning with Neural Networks](https://arxiv.org/abs/1802.07569), tổng quan về học liên tục và quên kiến thức.
- [Van Geloven và cộng sự — Prediction meets causal inference](https://doi.org/10.1007/s10654-020-00636-1), vai trò của điều trị trong câu hỏi dự báo lâm sàng.
- [Kent và cộng sự — The PATH Statement](https://doi.org/10.7326/m18-3667), phân tích khác biệt hiệu quả điều trị trong thử nghiệm ngẫu nhiên.
