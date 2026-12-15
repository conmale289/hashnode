---
title: "Chương 37: Khi dữ liệu và bệnh nhân không còn giống ngày hôm qua"
datePublished: 2026-12-15T04:51:52.238Z
cuid: cmxo85kju000008kx9sp03xns
slug: predictive-healthcare-ch037
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Tôi cũng giữ lại câu hỏi Linh để lại từ buổi trước: “Khi dữ liệu và người bệnh không còn giống hôm qua — quần thể đổi, quy trình đo đổi, hay chính quan hệ trong dữ liệu đổi — ta sẽ nhận ra thay đổi trước khi một điểm tổng đẹp lại giấu nó bằng cách nào?” Câu hỏi hôm nay nối thêm một vế: một quy tắc cố định tụt hiệu năng ở kỳ sau thì cái gì đã đổi, và bộ giám sát nào, ở độ trễ nào, có thể báo cho ta trước khi hành động?

Buổi trao đổi diễn ra vào tháng 10 năm 2026, sau phiên so sánh các mức bằng chứng. “Nếu accuracy giảm ở kỳ sau thì huấn luyện lại ngay được không?” Minh hỏi.

Tôi không gạch câu hỏi ấy. Tôi để nó đứng trên góc bảng để các con số cuối buổi tự trả lời. “Giảm vì quy tắc kém đi ở từng nhóm, hay vì kỳ này có nhiều người thuộc nhóm vốn khó dự báo hơn?” Linh hỏi lại. Hai khả năng có thể cho cùng một con số tổng. Cách xử lý chưa chắc giống nhau. Chúng tôi dùng một quy tắc cố định và vài bảng đếm nhỏ để xem các tín hiệu cho biết được đến đâu. Lan giữ im lặng suốt phần số học; cô chỉ lên tiếng khi câu chuyện chạm vào ranh giới lâm sàng.

PROMETHEUS là dự án hư cấu chưa được xác thực lâm sàng, chưa chọn tập dữ liệu hay huấn luyện trên dữ liệu thật. Hợp đồng dự báo tổn thương thận cấp tạm thời vẫn giữ nguyên.

Trước mọi con số, tôi ghi rõ phần còn bỏ trống: các ô giám sát, chế áp và dự phòng vẫn để trống có chủ ý; người quyết định cuối cùng chưa có tên; hôm nay không ai tự điền ngưỡng, cửa sổ hay người phê duyệt. Hợp đồng thận tạm thời không được mở lại.

Chúng tôi đặt ra bốn khả năng. H1 là hỗn hợp đầu vào đổi trong khi quan hệ với nhãn giữ nguyên. H2 là chính quan hệ nối đầu vào với nhãn đổi. H3 là tỷ lệ lớp đổi trong khi phân phối đầu vào theo từng lớp giữ nguyên. H4 là cách đo và ghi nhận đổi ngay cả khi người bệnh không đổi. Ba khả năng đầu là các trường hợp thuần để học cách phân biệt; H4 là hướng điều tra nguồn gốc dữ liệu. Đây là các bậc thang giảng dạy, không phải lời hứa rằng thay đổi thực tế sẽ đến riêng rẽ và ngăn nắp. Trong thực tế, nhiều yếu tố có thể thay đổi cùng lúc.

## Phân loại dịch chuyển và drift thật–ảo

Tôi gọi đầu vào là X, nhãn là Y, và phân phối của chúng là P. Khi tập huấn luyện và tập kiểm tra có phân phối chung khác nhau, \\(P\_{tr}(X,Y)\\ne P\_{tst}(X,Y)\\), [Moreno-Torres và cộng sự](https://doi.org/10.1016/j.patcog.2011.06.019) gọi đó là dịch chuyển phân phối (dataset shift). Nguồn cũng ghi nhận nhiều tên khác, từ concept drift đến thay đổi môi trường hay điểm gãy. Ở đây chúng tôi dùng dịch chuyển phân phối (dataset shift) theo nghĩa rộng này. Phần kết luận của nguồn còn dùng nghĩa hẹp hơn cho phần dư không thuộc các loại cụ thể.

Muốn hiểu cái gì đổi, ta có thể tách phân phối chung theo hai hướng. Trong khung X–Y, nhãn được mô hình hóa là phụ thuộc đầu vào. Khi đó phân phối chung phân tích thành \\(P(Y\\mid X)P(X)\\). Trong khung Y–X, nhãn được mô hình hóa là nguyên nhân của đầu vào, nên phân phối chung phân tích thành \\(P(X\\mid Y)P(Y)\\). Nguồn lấy chẩn đoán y học làm ví dụ cho hướng thứ hai, với bệnh là nhãn và triệu chứng là đầu vào. Cách nhìn ấy chưa chứng minh bài toán thận của nhóm thuộc hướng Y–X.

Bảng sau ghi các trường hợp thuần theo đề xuất của nguồn. Chẳng hạn, covariate shift chỉ đổi \\(\\kern0pt P(x)\\), trong khi quan hệ \\(P(y\\mid x)\\) giữ nguyên. Label shift đi theo hướng phân tích còn lại. Nó đổi \\(\\kern0pt P(Y)\\), nhưng giữ \\(P(X\\mid Y)\\). Concept shift thuần đổi một trong hai quan hệ điều kiện, còn thành phần kia đứng yên. Nguồn gọi đây là dạng khó xử lý nhất.

| Loại | Khung | Thành phần đổi | Thành phần giữ nguyên |
|---|---|---|---|
| Dataset shift | cả hai | chung \\(\\kern0pt P(X,Y)\\) | Không yêu cầu |
| Covariate shift | X–Y | \\(\\kern0pt P(X)\\) | \\(P(Y\\mid X)\\) |
| Prior / label shift | Y–X | \\(\\kern0pt P(Y)\\) | \\(P(X\\mid Y)\\) |
| Concept shift thuần | X–Y | \\(P(Y\\mid X)\\) | \\(\\kern0pt P(X)\\) |
| Concept shift thuần | Y–X | \\(P(X\\mid Y)\\) | \\(\\kern0pt P(Y)\\) |

Thuật ngữ chưa hoàn toàn thống nhất. Nguồn ghi nhận covariate shift từng được gọi là population drift, từng được định nghĩa qua biến tiềm ẩn với \\(P(Y\\mid X,t\_1)\\ne P(Y\\mid X,t\_2)\\), và có những định nghĩa không tương đương. Phần kết luận của nguồn viết label shift với \\(P\_{tst}(Y)\\ne P\_{tr}(Y)\\) nhưng \\(P\_{tst}(Y\\mid X)=P\_{tr}(Y\\mid X)\\). Cách đó không tương đương với định nghĩa trong bảng. Khi \\(\\kern0pt P(Y)\\) đổi và \\(P(X\\mid Y)\\) giữ nguyên, \\(P(Y\\mid X)\\) nói chung đổi theo Bayes.

Một cách nhìn khác theo dõi thay đổi qua thời gian. [Gama và cộng sự](https://doi.org/10.1145/2523813) khảo sát concept drift, tức thay đổi liên quan đến quan hệ giữa đầu vào và đích dự báo. Phân phối chung tại hai thời điểm có thể khác nhau, \\(p\_{t\_0}(X,Y)\\ne p\_{t\_1}(X,Y)\\). Tỷ lệ tiên nghiệm \\(\\kern0pt p(Y)\\), điều kiện theo lớp \\(p(X\\mid Y)\\) và hậu nghiệm \\(p(Y\\mid X)\\) đều có thể thay đổi. Hai câu hỏi thực dụng là thay đổi có ảnh hưởng quyết định dự báo không và có thể thấy nó từ đầu vào mà chưa có nhãn không. Xét riêng mục tiêu dự báo, chỉ thay đổi chạm tới quyết định mới cần đặt vấn đề thích ứng.

Drift thật là \\(P(Y\\mid X)\\) đổi, dù \\(\\kern0pt P(X)\\) có đổi hay không. Thay đổi này có thể làm hiệu chuẩn, ranh giới hoặc quyết định đổi, tùy mức thay đổi, ngưỡng và chi phí quyết định. Chẳng hạn, xác suất ở hai tầng lần lượt đổi từ 0,2 và 0,8 thành 0,3 và 0,7, nhưng ngưỡng 0,5 vẫn cho cùng hai lớp. Nếu quy tắc luôn dự báo lớp 0 và hai tầng có trọng số bằng nhau, accuracy vẫn là 1/2 trước và sau thay đổi. Một thước hiệu năng tổng hợp ổn định cũng không loại trừ drift thật. Drift thật không đòi \\(\\kern0pt p(X)\\) đứng yên, khác dạng thuần ở trên đòi yếu tố còn lại đứng yên. Khi nói concept drift, ta phải nói rõ khung nào.

Drift ảo là \\(\\kern0pt P(X)\\) đổi trong khi \\(P(Y\\mid X)\\) giữ nguyên. Khảo sát liệt kê cách dùng khác của virtual drift: thay đổi bề ngoài do biểu diễn thiếu, đổi phân phối làm ranh giới dịch, đổi không chạm khái niệm mục tiêu, hoặc temporary drift. Ở đây nó chọn nghĩa là \\(\\kern0pt P(X)\\) đổi. Population drift thì tên bao quát cho thay đổi quần thể được lấy mẫu trong tương lai so với quần thể thiết kế, gồm nhiều dạng drift. Vì vậy hai thuật ngữ không đồng nghĩa.

Điều này ảnh hưởng cách giám sát. Chỉ nhìn phân phối đầu vào không đủ để xác định mọi thay đổi của \\(P(Y\\mid X)\\). Xử lý drift thật thường cần phản hồi hiệu năng, trong khi theo dõi tiên nghiệm, drift ảo hay điểm lạ thường không cần nhãn. Nhãn có thể đến trễ hoặc vắng mặt. Khảo sát tập trung vào drift thật và không bao quát các phương pháp phát hiện thay đổi từ \\(\\kern0pt p(X)\\).

Thích ứng cũng có nhiều hình thức. Huấn luyện lại dựng mô hình mới từ dữ liệu đã thu thập, còn cập nhật tăng dần điều chỉnh mô hình từng bước. Cập nhật có thể theo chu kỳ hoặc dựa vào tín hiệu từ bộ phát hiện. Thay thế toàn bộ mô hình là phản ứng mạnh nhất. Chúng tôi chưa chọn bộ phát hiện hay ngưỡng nào.

## Năm nhãn của sách, và nguồn gây dịch chuyển

Tôi ánh xạ năm nhãn của dự án, ghi nhãn nào có nguồn, nhãn nào là của sách. Covariate drift đổi \\(\\kern0pt P(X)\\) nhưng giữ \\(P(Y\\mid X)\\), ứng với virtual drift theo nghĩa đã chọn. Label drift đổi \\(\\kern0pt P(Y)\\) nhưng giữ \\(P(X\\mid Y)\\), tức thay đổi tiên nghiệm trong cách phân tích của khảo sát. Concept drift đổi quan hệ điều kiện, trong đó \\(P(Y\\mid X)\\) trong khung X–Y tương ứng với drift thật, còn \\(P(X\\mid Y)\\) trong khung Y–X là dạng thuần trong nguồn phân loại. Mỗi lần dùng phải nói rõ đang dùng khung nào, và dịch chuyển đầu vào (data drift) chỉ là ô chung phía đầu vào của sách, khác ô chung dịch chuyển phân phối (dataset shift) của nguồn.

Model drift là tên làm việc của sách, không phải thuật ngữ được hai nguồn trên định nghĩa. Nó mô tả rủi ro của một mô hình cố định trên phân phối mới. Gọi \\(\\kern0pt f\\) là mô hình, \\(\\kern0pt L\\) là hàm mất mát, còn \\(\\kern0pt P\\) là phân phối chung của đầu vào và nhãn. Khi đó rủi ro là

$$
R(f;P)=\\mathbb{E}\_{(X,Y)\\sim P}\[L(f(X),Y)\].
$$

Nếu giữ nguyên \\(\\kern0pt f\\) nhưng phân phối \\(\\kern0pt P\\) đổi, rủi ro có thể thay đổi. Đây là nhãn cho hệ quả của dịch chuyển, không phải một loại phân tích phân phối thứ sáu.

Calibration drift cũng là khung của sách mang từ buổi hiệu chuẩn trước, không được hai nguồn định nghĩa. Nghĩa làm việc của sách là ánh xạ giữa xác suất dự báo và tần suất quan sát thay đổi theo thời gian. Điều này có thể biểu hiện qua hệ số chặn hoặc độ dốc hiệu chuẩn, kể cả khi thứ hạng dự báo không đổi. Tôi gắn nhãn sách tại chỗ. Cả hai nguồn đều không định nghĩa khái niệm này. Hệ quả cho ví dụ hôm nay được nêu ở bảng sau. Quy tắc chỉ phát lớp thì không có xác suất để tính độ lệch hiệu chuẩn tổng thể.

Nguồn phân loại nói các nguyên nhân là yếu tố có thể dẫn tới dịch chuyển, không phải bản thân dịch chuyển. Hai nguyên nhân chính là lệch chọn mẫu và môi trường không đứng yên. Mẫu huấn luyện thiên lệch có thể không đại diện cho nơi triển khai, từ đó tạo covariate shift, prior shift hoặc dịch chuyển phân phối (dataset shift) rộng hơn. Môi trường thay đổi có thể làm đổi \\(\\kern0pt P(X)\\) hay \\(P(Y\\mid X)\\) trong khung X–Y, và \\(\\kern0pt P(Y)\\) hay \\(P(X\\mid Y)\\) trong khung Y–X.

Đây là các giả thuyết điều tra của sách, chưa phải kết quả đo ở bệnh viện. Quần thể có thể đổi theo người đến, hỗn hợp ca, nguồn nhập hoặc thành phần khoa. Trong khung Y–X, thay đổi ấy có thể làm \\(\\kern0pt P(Y)\\) đổi. Khi trộn các nhóm, \\(\\kern0pt P(X)\\) cũng có thể đổi. Kết quả phụ thuộc vào yếu tố nào được giữ cố định nên phải kiểm tra trên dữ liệu đã xác minh.

Chính sách đo cũng có thể thay đổi theo thứ được đo, nhóm được đo và tần suất đo. Khi dữ liệu ghi nhận thay đổi nhưng \\(P(Y\\mid X)\\) giữ nguyên, đó có thể là covariate shift hay drift ảo. Nếu \\(P(X\\mid Y)\\) đổi trong dữ liệu đã ghi, có thể xem đó là concept shift theo khung Y–X. Một tín hiệu đầu vào không phân biệt được thay đổi quần thể với thay đổi quy trình đo. Muốn biết khả năng nào phù hợp, cần kiểm tra việc đặt lệnh và ghi nhận.

## Đếm tay ở kỳ tham chiếu và ba biến thể thuần

Linh dựng bốn bảng, mỗi bảng gồm 40 hàng giả định. Đầu vào X∈{0,1} là biến trừu tượng, còn Y∈{0,1} không phải kết quả thận. Quy tắc cố định dự báo Ŷ=X, không huấn luyện lại. Nhãn kỳ tham chiếu được cho bởi \\(P(Y=1\\mid X=0)\\)=1/5 và \\(P(Y=1\\mid X=1)\\)=3/5, chứ không do quy tắc dự báo sinh ra.

Gọi a, b, c, d lần lượt là số hàng (X0,Y0), (X0,Y1), (X1,Y0), (X1,Y1) trong bảng 2×2. Quy tắc đúng ở hai ô a và d. Accuracy là tỷ lệ dự báo đúng, sensitivity là tỷ lệ phát hiện đúng trong lớp dương, còn specificity là tỷ lệ nhận đúng trong lớp âm.

Linh đọc các ô kỳ tham chiếu. a=24, b=6, c=4, d=6, tổng N=40. Có 10 hàng mang X=1, nên \\(\\kern0pt P(X=1)\\)=10/40=1/4. Có 12 nhãn dương, nên prevalence \\(\\kern0pt P(Y=1)\\)=12/40=3/10.

Trong từng tầng, \\(P(Y=1\\mid X=0)\\)=6/30=1/5 và \\(P(Y=1\\mid X=1)\\)=6/10=3/5. Nhìn theo nhãn, \\(P(X=1\\mid Y=0)\\)=4/28=1/7 và \\(P(X=1\\mid Y=1)\\)=6/12=1/2.

Accuracy=(24+6)/40=3/4. Sensitivity=6/12=1/2, còn specificity=24/28=6/7. Vì Ŷ=X, tỷ lệ dự báo dương là 1/4. Tỷ lệ đúng lần lượt là 24/30=4/5 ở tầng X=0 và 6/10=3/5 ở tầng X=1.

Bảng covariate thuần có a=8, b=2, c=12, d=18. Có 10 hàng X=0 và 30 hàng X=1, nên \\(\\kern0pt P(X=1)\\)=30/40=3/4. Bộ đầu vào nhận ra thay đổi này mà chưa cần nhãn. Các tỷ lệ điều kiện vẫn là 2/10=1/5 và 18/30=3/5.

Accuracy giảm xuống (8+18)/40=13/20, tức giảm 1/10. Trong từng tầng, tỷ lệ đúng vẫn là 4/5 và 3/5. Linh tính lại accuracy theo trọng số mới, (1/4)(4/5)+(3/4)(3/5)=1/5+9/20=13/20. Tầng X=1 có tỷ lệ đúng thấp hơn và nay chiếm phần lớn hơn.

Các hệ quả khác là prevalence 20/40=1/2, sensitivity 18/20=9/10 và specificity 8/20=2/5. “Tỷ lệ đúng trong từng tầng vẫn vậy. Anh cần biết thêm gì trước khi chọn huấn luyện lại?” Linh hỏi Minh.

Bảng concept thuần có a=15, b=15, c=9, d=1. Tổng hàng X=0 và X=1 vẫn là 30 và 10, nên \\(\\kern0pt P(X=1)\\)=10/40=1/4. Bộ đầu vào không nhận ra thay đổi.

Các tỷ lệ điều kiện đổi mạnh. \\(P(Y=1\\mid X=0)\\) tăng từ 1/5 lên 15/30=1/2. \\(P(Y=1\\mid X=1)\\) giảm từ 3/5 xuống 1/10. Accuracy là (15+1)/40=2/5, thấp hơn kỳ tham chiếu 7/20. Tỷ lệ đúng theo hai tầng là 1/2 và 1/10, nên phép tính có trọng số cho (3/4)(1/2)+(1/4)(1/10)=3/8+1/40=2/5. Prevalence 16/40=2/5 là hệ quả của các ô đếm.

Đây là dạng thuần X–Y trong phân loại của nguồn và là drift thật trong khảo sát. Bảng này cho thấy accuracy giảm sau khi nhãn trưởng thành; bộ theo dõi đầu vào một mình không thấy được thay đổi này, chỉ phản hồi hiệu năng sau khi nhãn trưởng thành mới làm lộ nó. Ở trường hợp khác, accuracy có thể giữ nguyên dù quan hệ theo tầng đổi, nên cần kiểm tra thêm các điều kiện và thước đo theo tầng. “Chỉ nhìn độ rơi thì chưa biết thành phần nào đã thay đổi,” Minh nói.

Bảng label thuần có a=12, b=13, c=2, d=13. Có 14 nhãn âm và 26 nhãn dương, nên prevalence=26/40=13/20. Điều kiện theo lớp giữ nguyên, \\(P(X=1\\mid Y=0)\\)=2/14=1/7 và \\(P(X=1\\mid Y=1)\\)=13/26=1/2.

Vì Ŷ=X, sensitivity vẫn là 1/2 và specificity là 6/7. Accuracy=(12+13)/40=5/8. Linh kiểm tra lại bằng cách tách theo lớp, \\(\\mathrm{accuracy}=\\pi\\cdot\\mathrm{sensitivity}+(1-\\pi)\\cdot\\mathrm{specificity}=(13/20)(1/2)+(7/20)(6/7)=13/40+12/40=5/8\\).

Prevalence làm accuracy đổi dù \\(P(X\\mid Y)\\), sensitivity và specificity giữ nguyên. Theo Bayes, \\(\\kern0pt P(X=1)=15/40=3/8\\), \\(P(Y=1\\mid X=0)=13/25\\) và \\(P(Y=1\\mid X=1)=13/15\\). Minh tự gạch câu “accuracy tụt thì retrain ngay”, nhưng để lại nét chữ trên bảng. “Độ rơi mở cuộc điều tra. Nó không phải lệnh huấn luyện lại,” Minh nói, sửa câu hỏi ban đầu.

## Bảng giám sát và ranh giới của Lan

Linh kẻ bảng tổng hợp tỷ lệ đầu vào \\(\\kern0pt P(X=1)\\), prevalence và accuracy. Mỗi ô giữ cả tử số lẫn mẫu số. Các số liên quan đến nhãn được tính hồi cứu sau khi nhãn trưởng thành, chỉ để minh họa phép tính chứ không phải tín hiệu đã sẵn sàng trong thời gian thực.

| Bảng | Đầu vào | Prevalence | Accuracy |
|---|---|---|---|
| Tham chiếu | 10/40=1/4 | 12/40=3/10 | 30/40=3/4 |
| Covariate | 30/40=3/4, Δ+1/2 | 20/40=1/2, Δ+1/5 | 26/40=13/20, Δ−1/10 |
| Concept | 10/40=1/4, Δ0 | 16/40=2/5, Δ+1/10 | 16/40=2/5, Δ−7/20 |
| Label | 15/40=3/8, Δ+1/8 | 26/40=13/20, Δ+7/20 | 25/40=5/8, Δ−1/8 |

Bảng cho thấy covariate shift làm tín hiệu đầu vào đổi ngay. Accuracy cũng giảm, nhưng mức giảm được giải thích trọn bằng thay đổi trọng số giữa hai tầng. Concept làm hiệu năng rơi nặng nhất trong khi đầu vào đứng yên tuyệt đối. Bộ theo dõi đầu vào riêng lẻ sẽ bỏ sót trường hợp này. Label không tách bằng cột đầu vào — cột đó cũng dịch chuyển như hệ quả — mà tách bằng cột nhãn, vì prevalence đổi trong khi \\(P(X\\mid Y)\\), sensitivity và specificity giữ nguyên. Cả ba biến thể đều làm accuracy giảm, nên riêng độ giảm chưa quyết định cách ứng phó. Trong bài toán nhị phân này, ba tỷ lệ cùng tổng mẫu đủ khôi phục bảng đếm. Cụ thể, nếu \\(\\kern0pt N\\) là tổng số hàng và \\(\\kern0pt d\\) là số hàng \\(\\kern0pt (X=1,Y=1)\\) thì

$$
d=\\frac{N\\cdot\\mathrm{accuracy}-N+N\\cdot P(X=1)+N\\cdot P(Y=1)}{2}.
$$

Từ \\(\\kern0pt d\\) và các tổng hàng, tổng cột suy ra ba ô còn lại. Với đầu vào nhiều chiều, ba chỉ số tổng hợp không xác định được các phân phối điều kiện. Khi đó cần kiểm tra sâu hơn theo tầng và tìm hiểu nguồn dữ liệu. Không ô nào mang ngưỡng. Đổi/không đổi là mô tả so với tham chiếu đóng băng trên số giả định.

Tôi ghi giới hạn ngay dưới bảng. Ba biến thể chỉ đổi một yếu tố để giảng dạy. Khi nhiều yếu tố cùng đổi, ta gặp dịch chuyển phân phối (dataset shift) tổng quát và cần điều tra thay vì ghép máy móc với một mẫu có sẵn. Các loại drift có thể đồng xuất hiện và tổ hợp của chúng có thể ảnh hưởng ranh giới quyết định.



Có một giới hạn về hiệu chuẩn. Độ lệch hiệu chuẩn tổng thể (calibration-in-the-large) không tính được ở mọi biến thể. Quy tắc chỉ phát lớp Ŷ∈{0,1}, không phát p̂, nên không có gì để trung bình so tần suất quan sát. Tỷ lệ dự đoán dương 1/4, 3/4, 1/4, 3/8 bằng tỷ lệ đầu vào vì Ŷ=X, không được đổi tên thành lượng hiệu chuẩn. Không ECE, chặn, dốc hay đường cong nào rút từ ví dụ này.

“Nếu thực hành đặt lệnh và ghi nhận trên khoa đổi, con số như được ghi đã đổi trước khi người bệnh đổi — đó là bối cảnh quy trình lâm sàng cần điều tra, không phải phán quyết từ bảng này,” Lan nói. Cô không chấm phân số nào và cũng không xác nhận ngưỡng hay lựa chọn dự án. Nhận xét ấy đưa chúng tôi trở lại giả thuyết thay đổi quy trình đo. Báo động đầu vào cần kéo theo việc kiểm tra nguồn gốc lệnh đo và ghi nhận trước khi kết luận quần thể đổi. Ô đếm một mình không cho biết khả năng nào đã xảy ra.

## Từ tín hiệu đến quyết định

Tôi đề xuất bốn nhóm theo dõi cho một phiên bản có định danh, so với kỳ tham chiếu đã đóng băng. Đây là thiết kế của nhóm, chưa phải quy trình đang chạy hay một thủ tục do các nguồn quy định.

Nhóm đầu tiên nhìn vào đầu vào. Ta có thể theo dõi tỷ lệ hoặc trung bình của đặc trưng, giá trị thiếu, tần suất đặt lệnh và số cảnh báo dự kiến. Có thể xem từng đặc trưng, theo tầng hoặc tổng thể ngay khi dữ liệu đến, chưa cần nhãn.

Nhóm thứ hai nhìn vào nhãn sau khi kết quả trưởng thành. Ta đếm biến cố và tóm tắt đầu vào theo lớp. Tín hiệu này phải chờ hết chân trời dự báo cùng thời gian xác nhận, nên trước đó còn mù.

Nhóm thứ ba nhìn vào hiệu năng của phiên bản cố định trên cửa sổ có nhãn. Ta theo dõi khả năng phân biệt và hiệu chuẩn, đồng thời cần đủ biến cố để diễn giải. Năm câu hỏi vẫn phải được giữ riêng, gồm khả năng phân biệt (discrimination), hiệu chuẩn (calibration), lợi ích ra quyết định (utility), hiệu quả khi dùng (effectiveness) và kết cục (outcomes). Cả nhóm nhãn lẫn nhóm hiệu năng đều chạy theo đồng hồ trễ của nhãn.

Nhóm cuối cùng nhìn vào quy trình. Ta ghi số cảnh báo dự kiến, số bị chế áp, số thực sự hiển thị, cùng phản hồi hoặc ghi đè của người dùng. Số cảnh báo dự kiến có thể có ngay, nhưng phản ứng của con người chỉ có ý nghĩa khi đầu ra đã được hiển thị.

Mỗi nhóm có cách báo động nhầm riêng. Với đầu vào, cửa sổ và ngưỡng cố định là một đánh đổi giữa phát hiện nhanh với báo động giả. Kiểm tra nhiều đặc trưng và nhiều cửa sổ làm số báo động tăng. Cửa sổ nhỏ khiến tỷ lệ dao động hơn. Với nhãn, độ trễ làm mẫu hiệu dụng nhỏ và prevalence dễ nhảy. So sánh cửa sổ chưa trưởng thành có thể tạo thay đổi giả do cắt cụt. Với hiệu năng, mỗi biến cố trong cửa sổ ít biến cố có thể làm chỉ số nhảy mạnh. Với quy trình, khối lượng cảnh báo có thể tăng do hỗn hợp người bệnh, nhân sự hay chính sách, ngay cả khi quan hệ với nhãn không đổi. Vì vậy, báo động khối lượng cho biết gánh nặng và tính toàn vẹn của quy trình, chứ không chẩn đoán được loại dịch chuyển.

Mỗi tỷ lệ cần ghi tử số, mẫu số, số biến cố và kỳ đo. Tín hiệu đầu vào và tín hiệu cần nhãn phải được đọc trên hai đồng hồ riêng.

Khi có báo động, bước đầu là điều tra. Ta cần xác định thành phần nào đổi trong \\(\\kern0pt P(x)\\), \\(\\kern0pt P(y)\\), \\(P(x\\mid y)\\) hay \\(P(y\\mid x)\\), cửa sổ nào bị ảnh hưởng, số đếm nào đứng sau tín hiệu, phiên bản nào tạo ra dự báo và dữ liệu đánh giá có tách khỏi dữ liệu dùng để huấn luyện và chọn mô hình hay không. Một chỉ số thay đổi không tự cho phép huấn luyện lại hoặc triển khai.

Nếu đầu vào đổi nhưng \\(P(y\\mid x)\\) giữ nguyên sau khi nhãn trưởng thành, cần kiểm tra nguồn dữ liệu và chính sách đo. Phiên bản hiện hành vẫn được giữ dưới rà soát. Tín hiệu đầu vào hoặc accuracy 13/20 chưa đủ lý do để huấn luyện lại.

Nếu prevalence đổi trong khi \\(P(x\\mid y)\\), sensitivity và specificity giữ nguyên, nhóm có thể xem xét hiệu chuẩn lại xác suất hoặc thay ngưỡng. Con số accuracy 5/8 chưa đủ để tự động làm việc đó. Mọi ứng viên vẫn cần chạy trong bóng và được đánh giá độc lập.

Nếu \\(P(y\\mid x)\\) đổi, hiệu chuẩn hay đổi ngưỡng có thể là ứng viên, tùy mục tiêu và dữ liệu. Đổi ngưỡng không khôi phục quan hệ xác suất cũ, dù đôi lúc có thể khôi phục quyết định mong muốn. Huấn luyện lại hoặc quay lại phiên bản trước cũng là các phương án cần xem xét. Không thể chọn giữa chúng chỉ bằng tên loại drift hay độ giảm của một chỉ số.

Trong phép chạy **trong bóng**, ứng viên và phiên bản hiện hành chấm dữ liệu mới đã xác minh mà cả hai chưa dùng để huấn luyện. Đầu ra ứng viên được ghi theo ca nhưng không hiển thị. Trước khi đưa ứng viên vào sử dụng, cần so sánh kết quả trong bóng và đánh giá độc lập trên dữ liệu tách khỏi quá trình huấn luyện và chọn mô hình, theo đúng loại kết luận dự định đưa ra. Số liệu trong bóng không chứng minh phản ứng người dùng, sự phù hợp quy trình, hiệu quả hoặc kết cục vì đầu ra chưa được ai nhìn thấy.

Nhật ký cần giữ định danh phiên bản để kết quả được quy về đúng tạo tác. Triển khai, đưa bản hiệu chuẩn lại vào dùng hay quay lại phiên bản cũ đều cần người có thẩm quyền phê duyệt. Hồ sơ quyết định cần có dữ liệu đã xác minh, kết quả điều tra, so sánh trong bóng và đánh giá độc lập. Điều kiện quay lui phải được thống nhất trước. Người phê duyệt cuối cùng và giá trị kích hoạt vẫn chưa được chọn.

Lan nhắc ranh giới chăm sóc. “Nếu không có điểm dự báo, hoặc điểm bị từ chối, đến muộn hay đã cũ, chăm sóc tiêu chuẩn vẫn phải tiếp tục. Kết quả đến sau không thể biện minh cho quyết định đã đưa ra trước khi có nó.” Đây là nguyên tắc dự phòng của sách. Quy trình chăm sóc cụ thể chưa được thiết kế hay đo lường.

“Nhãn đến sau, còn đầu vào có thể đến muộn hoặc hệ thống có thể ngừng trả lời. Khi ấy bộ giám sát nhìn thấy gì, và chăm sóc tiếp tục thế nào?” Linh hỏi.

Tôi chưa có câu trả lời cho đường ống. Bộ giám sát, ngưỡng, cửa sổ, nhóm con, người phê duyệt, cách ứng phó, giá trị kích hoạt, đặc trưng, mô hình và tập dữ liệu vẫn cần được chọn hoặc thiết kế; không mục nào được coi là đã chọn hôm nay. Hợp đồng dự báo thận tạm thời vẫn giữ nguyên. Câu hỏi còn lại là thời gian thực sẽ xử lý độ trễ của đường ống, hỏng độ tin cậy, và việc dự phòng ra sao khi hệ thống đến muộn hoặc ngừng trả lời. Tôi để câu hỏi đó trên phần bảng còn trống và chưa gắn vào nó thiết kế độ trễ, độ tin cậy hay dự phòng nào; câu hỏi dẫn chúng tôi sang buổi tiếp theo.

## Ghi chú thực thi

Các phép tính trong cảnh được kiểm tra lại bằng Python 3 trên bốn bảng giả định, không dùng dữ liệu người bệnh. Bản ghi nghiên cứu ghi lệnh `.venv\Scripts\python.exe books/predictive-healthcare/chapters/ch037/drift_monitors_from_scratch.py` chạy từ gốc kho tác giả, dùng thư viện chuẩn và thoát mã 0. Lần chạy đó tái tạo các accuracy cùng phân rã ở trên. Mã nguồn nằm trong kho riêng của tác giả, chưa công khai. Không có drift thật nào được phát hiện, mô hình nào được khớp hay huấn luyện lại.

## Tài liệu tham khảo và đọc thêm

- [Moreno-Torres và cộng sự, *A unifying view on dataset shift in classification*](https://doi.org/10.1016/j.patcog.2011.06.019) — phân loại dịch chuyển phân phối.
- [Gama và cộng sự, *A survey on concept drift adaptation*](https://doi.org/10.1145/2523813) — thay đổi quan hệ đầu vào–đích và chiến lược thích ứng.
- [Davis và cộng sự, *Detection of calibration drift in clinical prediction models*](https://doi.org/10.1016/j.jbi.2020.103611) — phát hiện thay đổi hiệu chuẩn để hỗ trợ cập nhật.
