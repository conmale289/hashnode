---
title: "Chương 19. Bất định không phải một màu"
datePublished: 2026-12-15T08:40:16.520Z
cuid: cmxogbav7000002p58s16gqlc
slug: ch-ng-19-b-t-nh-kh-ng-ph-i-m-t-m-u
tags: artificial-intelligence, machine-learning, healthcare

---

![Trái: tỉ lệ sai trên các ca đã trả lời giảm từ 0.140 khi trả lời mọi ca xuống 0.028 khi chỉ trả lời 20% ca tin cậy nhất. Phải: số ca chuyển cho người tăng tương ứng, từ 0 đến 80% số ca.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/e39df78d-d62e-40cc-816a-aee476ce23f6.png)

*Hình 19. Đường risk–coverage từ dữ liệu tổng hợp: từ chối những ca kém tin cậy nhất đưa tỉ lệ sai trên ca đã trả lời từ 0.140 xuống 0.028, nhưng chuyển tới 80% ca cho người. Hai đại lượng khác đơn vị nên vẽ ở hai trục riêng.*

## Ca trực chưa có người nhận

Minh đặt hai bản phác giao diện cạnh nhau trên màn hình. Bản thứ nhất là một trace lởm chởm với những chấm đỏ lặp lại. Bản kia là một hàng dự báo phẳng gần như tuyệt đối, trên thẻ ghi “vùng dữ liệu thưa”. Cả hai cùng có huy hiệu xanh: **độ tin cậy cao**.

Lan vẫn đứng bên chiếc ghế chưa kéo ra. Câu hỏi cô để lại từ buổi review trước chưa được trả lời: “Lúc ba giờ sáng, khoa chịu được bao nhiêu báo động sai, và ai nhận cuộc gọi?”

Cô chỉ vào hai bản vẽ. “Cái nào trong hai cái này đánh thức người trực?”

“Đây chỉ là mock-up,” Minh nói. “Em muốn cho thấy nếu có score thì—”

“Vậy tại sao cả hai đều nói tự tin?” Linh hỏi. Cô không nhìn Minh mà nhìn chiếc huy hiệu. “Trace nhiễu, vùng ít dữ liệu, thiếu gói tin, timestamp cũ. Chúng không thể có cùng một lý do chỉ vì UI dùng một màu.”

Tôi kéo bảng trắng lại gần. Buổi trước chúng tôi đã đặt các thành phần của forecasting contract—thời điểm dự báo, khoảng quan sát, khoảng đệm, chân trời, độ trưởng thành của nhãn và người nhận cảnh báo—nhưng chúng vẫn là yêu cầu thiết kế chưa được xác nhận bằng mô hình hay quy trình thật. Câu hỏi kế tiếp không thể là chọn màu cho confidence. Nó phải là: hệ thống không biết điều gì, vì sao nó không biết, và việc gì được phép xảy ra tiếp theo?

Minh phóng to huy hiệu. “Nếu em đổi sang ‘uncertain’ thì sao?”

“Chưa đủ,” Lan nói. “Tôi cần biết không chắc vì tín hiệu không đọc được, vì chưa từng thấy vùng này, hay vì bản thân kết cục dao động. Và nếu nó từ chối trả lời, ai chịu trách nhiệm?”

Ba khả năng ấy không phải ba mức trên một thanh trượt. Quá trình có thể tạo kết cục biến thiên dù đầu vào tốt; mô hình có thể thiếu bằng chứng về một miền; dữ liệu cũng có thể hỏng trước khi tới mô hình. Trộn chúng thành một số khiến giao diện gọn hơn nhưng câu hỏi kỹ thuật và trách nhiệm đều mờ đi. Phân biệt aleatoric với epistemic là khung khái niệm, không phải máy đọc nguyên nhân từ một dự báo; cách phân rã phụ thuộc mô hình xác suất và giả định đã chọn (Nguồn 192).

## Hai nguồn biến thiên, một phép phân rã có điều kiện

Gọi $Y$ là kết cục cần dự báo, $X$ là thông tin đầu vào và $\Theta$ là trạng thái mô hình chưa biết. Nếu mô tả dự báo bằng phân phối $p(Y,\Theta\mid X,D)$ với dữ liệu huấn luyện $D$, luật phương sai toàn phần cho biết:

$$
\operatorname{Var}(Y\mid X,D)=\mathbb{E}_{\Theta\mid X,D}[\operatorname{Var}(Y\mid X,\Theta,D)]+\operatorname{Var}_{\Theta\mid X,D}(\mathbb{E}[Y\mid X,\Theta,D]).
$$

Hạng trong kỳ vọng đo độ phân tán kết cục còn lại khi cố định mô hình $\Theta$ và đầu vào $X$. Trong nhiều cách dùng, đó là aleatoric: biến thiên có điều kiện, gồm cả nhiễu phụ thuộc đầu vào nếu được mô hình hóa. Hạng thứ hai đo sự khác nhau giữa kỳ vọng dự báo khi còn bất định về mô hình; thường được diễn giải như epistemic. Tên gọi không thay thế định nghĩa: cần nói rõ phân phối, điều kiện và lớp mô hình đang xem xét (Nguồn 192).

Luật phương sai là đồng nhất thức xác suất, nhưng áp nó vào hệ thống cụ thể không tự tạo một phép đo khách quan cho mọi dạng “không biết”. Nếu chỉ có mô hình dự báo điểm, không có phân phối kết cục và cũng không có phân phối hợp lý trên mô hình, không thể đọc hai hạng từ con số đầu ra. Likelihood Gaussian với phương sai theo $X$ khác phân loại Bernoulli, survival hay hồi quy phương sai cố định. Thay đổi họ mô hình, cách huấn luyện hoặc biểu diễn bất định có thể đổi phần nào được gọi là aleatoric và phần nào là epistemic. “Có thể giảm bằng dữ liệu” cũng có điều kiện: dữ liệu mới phải liên quan, đại diện cho miền thiếu hụt và được đo theo quy trình tương thích. Nhiễu nhãn, quy trình đo khác nhau, thiếu dữ liệu và lệch phân phối có thể tương tác; entropy cao không chẩn đoán được nguyên nhân (Nguồn 192).

Linh gạch dưới chữ *điều kiện*. “Nếu sensor lệch đơn vị, mô hình có thể rất nhất quán với dữ liệu đã bị đổi đơn vị. Độ phân tán thấp không cứu được mình.”

Minh dựa vào bàn. “Nhưng nhiều model dự báo gần nhau thì ít nhất ta biết chúng đồng thuận?”

“Biết chúng đồng thuận trong thiết kế ấy,” Linh nói. “Không đồng nghĩa biết chúng đúng.”

Cô chuyển câu hỏi từ “độ tự tin bao nhiêu?” sang “các mô hình nào được phép khác nhau, và dữ liệu nào có thể phân biệt chúng?”. Đó là hướng điều tra, chưa phải kết quả về người bệnh.

## Ensemble: bất đồng có ích, đồng thuận không phải chân lý

Deep ensemble là cách thực dụng để tạo một số dự báo từ những mạng huấn luyện độc lập, thường với khởi tạo và ngẫu nhiên hóa khác nhau nhưng cùng protocol. Với hồi quy, nếu thành viên $m$ cho trung bình dự báo $\mu_m(x)$, trung bình các $\mu_m$ là điểm tổng hợp và phương sai giữa chúng là một tín hiệu bất đồng. Nếu mỗi thành viên còn dự báo phân phối $p_m(y\mid x)$, phân phối hỗn hợp là trung bình các phân phối thành viên; độ phân tán bên trong mỗi phân phối và độ khác nhau giữa thành viên có thể được phân tích riêng theo luật phương sai toàn phần (Nguồn 193).

Nó không phải posterior Bayes chính xác chỉ vì có nhiều mạng. Các thành viên có thể chia sẻ dữ liệu, kiến trúc, tiền xử lý và nhãn; giả định chung ấy có thể làm chúng mắc cùng lỗi. Nếu tất cả chưa từng thấy cách mã hóa tại một cơ sở mới, đồng thuận không bảo đảm đầu ra còn ý nghĩa. Spread nhỏ không phải giấy chứng nhận in-distribution; spread lớn cũng không tự chỉ ra hành động phù hợp. Chi phí huấn luyện và suy luận thường tăng theo số thành viên. Kết quả benchmark tổng quát không chứng minh ensemble phát hiện mọi ca ngoài phân phối, hiệu chỉnh ở mọi miền hay cải thiện chăm sóc (Nguồn 193).

Trong phép tính có nhãn **fixture mô phỏng**, năm thành viên mỗi thành viên có năm draw xác định. Một hàng trong miền quen thuộc có phương sai trung bình trong thành viên 0,001176124999999997, phương sai giữa trung bình thành viên 0,0002709791999999997, tổng 0,0014471041999999993. Hàng data-poor/OOD được dựng với tương ứng 0,003042000000000002 và 0,0007008767999999987, tổng 0,0037428768000000007. Sai số phân rã cực đại trên fixture là 4,336808689942018e-18 (Nguồn 199; 200; 201). Đây là phép tính quan sát được cho các draw tạo bằng công thức trong lab; không phải kết quả mạng được huấn luyện, cũng không chứng minh phân rã lâm sàng.

Tôi vẽ hai chiếc hộp trên bảng. Trong mỗi hộp, draw rung quanh trung bình riêng; khoảng cách giữa trung bình các hộp tạo phần thứ hai. Nếu chỉ tạo các điểm trung bình khác nhau mà không có phân phối trong từng thành viên, ta chỉ đo bất đồng giữa thành viên, không thể gọi đó là ước lượng đầy đủ của biến thiên aleatoric. Muốn ước lượng thành phần trong mô hình cần cấu trúc likelihood và kiểm tra xem nó có biểu diễn đúng mục tiêu không. Fixture giữ hai phần bằng draw dựng sẵn; nó kiểm tra đồng nhất thức số học trên cấu trúc đó, không xác nhận ensemble học được sẽ tách đúng mọi nguồn bất định (Nguồn 193; 199; 200; 201).

“Vậy hình bên phải không thể nói ‘ít bất định’ chỉ vì nó phẳng,” Minh nói.

“Đúng hơn là mock-up ấy chưa cho biết bất định nào,” tôi đáp. “Nó cũng chưa cho biết có mô hình thật nào nhìn thấy vùng đó.”

Minh xóa chữ *độ tin cậy cao*. Cậu thay bằng ba nhãn tạm: **đầu vào cần kiểm tra**, **hỗ trợ dữ liệu chưa rõ**, **phân phối dự báo chưa được đánh giá**. Không nhãn nào được nối với cảnh báo.

## Split conformal: tập dự báo và giả định trao đổi

Linh chuyển sang một dải số trên giấy. “Ngay cả khi có uncertainty score, làm sao biết khoảng dự báo bao phủ đúng?”

Split conformal prediction giữ một tập calibration tách khỏi tập dùng để fit mô hình. Trong hồi quy đơn giản, fit bộ dự báo trên train, rồi tính điểm không phù hợp $s_i=|y_i-\hat f(x_i)|$ cho từng điểm calibration. Sắp xếp $n$ điểm thành $s_{(1)}\le\cdots\le s_{(n)}$. Với mức sai số mục tiêu $\alpha$, đặt

$$
k=\left\lceil(n+1)(1-\alpha)\right\rceil.
$$

Phân vị conformal lấy thống kê thứ tự hạng $k$; mức chỉ số chuẩn hóa tương ứng là $k/n$, không phải $k/(n+1)$. Với hồi quy điểm, khoảng có thể là $[\hat f(x)-q,\hat f(x)+q]$, với $q$ là điểm calibration ở hạng đó. Trong phát biểu hữu hạn mẫu chuẩn, nếu $k>n$ có thể hiểu ngưỡng là vô hạn; một hiện thực hữu hạn có thể chặn chỉ số mảng vào miền hợp lệ. Chặn chỉ số là chi tiết triển khai, không thay đổi công thức hạng hay giả định (Nguồn 194).

Trong **fixture mô phỏng**, $n=30$, $\alpha=0{,}20$, nên $k=\lceil31\times0{,}8\rceil=25$ và chỉ số chuẩn hóa $25/30$. Điểm absolute residual thứ 25 trong calibration là $q=0{,}30$. Khoảng minh họa là trung bình ensemble cộng trừ 0,30. Đây là phép dựng trên fixture, không phải khoảng hiệu chỉnh cho người bệnh. Python kiểm tra hạng, chỉ số và thống kê thứ tự; fixture ghi nhận coverage 27/30 (0,90) trên tập lặp trong miền và 6/30 (0,20) trên tập dịch chuyển (Nguồn 199; 200; 202). Các tỷ lệ hữu hạn ấy chỉ mô tả hai tập cụ thể (Nguồn 199; 200; 202).

Phát biểu lý thuyết quan trọng hơn con số minh họa. Nếu điểm calibration và điểm tương lai exchangeable (có thể hoán đổi) dưới cùng cơ chế lấy mẫu, split conformal cho bảo đảm coverage biên hữu hạn mẫu ít nhất mức danh định, xét đồng thời ngẫu nhiên của calibration và điểm mới. “Biên” nghĩa là trung bình trên phân phối các trường hợp, không phải mỗi bệnh nhân hay mỗi nhóm con được bảo vệ ở cùng tỷ lệ. Điều đó không nói xác suất một dự báo cụ thể đúng là 80%, không bảo đảm coverage có điều kiện theo từng vùng và không đánh giá utility lâm sàng (Nguồn 194).

Ở cơ sở mới, thời gian, thiết bị, prevalence, quy trình ghi nhận hay đơn vị trao đổi có thể khác. Bản ghi lặp cùng bệnh nhân hoặc cụm theo site khiến việc chia calibration ngẫu nhiên theo hàng không phù hợp với giả định đơn giản. Dịch chuyển covariate hoặc cơ chế tạo nhãn cũng có thể làm exchangeability không còn hợp lý. Coverage biên trên mẫu không chứng minh subgroup coverage, công bằng, áp dụng tương lai hay an toàn tại vùng dữ liệu thưa. Khoảng rộng có thể là dấu hiệu mơ hồ trên giao diện, nhưng chưa phải quy tắc từ chối đã kiểm định (Nguồn 194).

Lan chỉ vào đường biên vùng trên mock-up. “Nếu là nơi mới thì con số 0,30 này hứa điều gì?”

“Chỉ khi điều kiện tạo calibration và ca tương lai đủ tương thích với giả định,” Linh nói. “Mock-up không cho biết điều đó.”

Minh nhìn huy hiệu xanh đã bị xóa. “Conformal không biến vùng mới thành vùng đã biết.”

“Đúng,” tôi nói. “Nó biến giả định thành thứ ta có thể phát biểu và kiểm tra. Không làm giả định tự đúng.”

## Chọn lọc dự báo: risk luôn đi cùng coverage

Abstention thường được giới thiệu như van an toàn: dự đoán khi đủ căn cứ, từ chối ở phần còn lại. Nhưng “từ chối” chỉ mô tả quyết định của mô hình, chưa mô tả số phận trường hợp bị từ chối. Trong selective prediction, hàm chọn $g(x)\in\{0,1\}$ cho biết hệ thống phát dự báo hay không. Coverage là phần đầu vào được nhận theo phân phối đánh giá; selective risk là kỳ vọng loss trên những đầu vào đã nhận (Nguồn 195).

$$
\operatorname{Coverage}=\mathbb{E}[g(X)],\qquad
R_{\mathrm{sel}}=\mathbb{E}[\ell(Y,\hat f(X))\mid g(X)=1].
$$

Đường risk–coverage thay đổi khi thay selector hoặc ngưỡng: có thể từ chối thêm trường hợp để giảm lỗi trung bình ở phần được chấp nhận, nhưng coverage cũng giảm. Cả hai số phụ thuộc loss, phân phối đánh giá và chính sách chọn. Cần mô tả ai bị loại, lý do, nhóm nào gánh nhiều chuyển tuyến và chuyện gì xảy ra sau đó; chỉ báo risk trên phần được nhận có thể che mất gánh nặng ở phần bị loại (Nguồn 195; 199; 200; 203).

Đầu ra quan sát được của **fixture mô phỏng** dùng RMSE trên hàng được nhận, so với baseline chỉ lọc cờ chất lượng. Trong tập 30 hàng trong miền, baseline nhận đủ 30/30, coverage 100%, RMSE 0,1973322. Một cut point nhận 24/30 (80%): RMSE 0,1487027; giảm 0,0486295 RMSE và giảm 20 điểm phần trăm coverage. Cut point nhận 15/30 (50%): RMSE 0,0774597, giảm 0,1198725, nhưng coverage giảm 50 điểm; nhận 9/30 (30%): RMSE 0,0432049, giảm 0,1541273, coverage giảm 70 điểm (Nguồn 199; 200; 203).

Trên 30 hàng dịch chuyển, baseline nhận 25/30 (83,33%), RMSE 0,5328977. Các cut point nhận 20/30 (66,67%) với RMSE 0,4535251; 12/30 (40%) với 0,3481858; và 7/30 (23,33%) với 0,2695764. So baseline, coverage giảm tương ứng 16,67, 43,33 và 60 điểm; RMSE giảm 0,0793727, 0,1847119 và 0,2633214 (Nguồn 199; 200; 203). Python kiểm tra các chênh lệch baseline và RMSE đầu tiên; các giá trị khác được chép đúng output JSON của lần chạy đã ghi nhận (Nguồn 199; 200; 203).

Các số mô tả trade-off trong hai bộ fixture được thiết kế, không phải lợi ích lâm sàng, cũng không chứng minh ngưỡng nào đáng dùng. Trong miền, hạ coverage từ 100% xuống 30% đi kèm RMSE thấp hơn trên phần được nhận; ở miền dịch chuyển, RMSE cũng giảm khi nhận ít hơn, nhưng ngay cả coverage 23,33% vẫn có RMSE 0,2695764, cao hơn rõ mức 100% trong miền. Tập dịch chuyển có residual kết cục được cố ý cộng thêm 0,45 và năm hàng lỗi cờ chất lượng. So sánh chéo miền vì thế vừa phản ánh selector, vừa phản ánh cách fixture tạo khác biệt; không thể quy mọi delta cho một thuật toán uncertainty (Nguồn 199; 200; 203).

Lan viết dưới bảng: “Người bị từ chối?” Rồi cô đóng khung **25/30**. Năm hàng OOD bị quality flag luôn defer; các hàng khác defer theo spread. Output gán recipient “on-duty clinician”, nhưng đó chỉ là trường của policy fixture; không có queue hay người trực thật nào được liên hệ (Nguồn 200; 203).

“Trong thiết kế câu chuyện của chúng ta, người nhận dự kiến là tôi,” cô nói. “Tôi phụ trách intended use và quyền dừng. Điều đó không biến tôi thành bác sĩ trực lúc ba giờ sáng.”

Cô đề nghị luồng thiết kế ghi rõ: trạng thái **defer — cần xem xét đầu vào/hỗ trợ**, kèm lý do, provenance và timestamp; chuyển tới clinical review queue được chỉ định cho Lan; Lan xem hoặc định tuyến tới clinician có tên trong rota được phê duyệt; acknowledgement và disposition được ghi lại. Nhưng queue, rota tích hợp, SLA phản hồi và fallback ấy hiện chưa tồn tại. Đường dẫn tới clinician được chỉ định mới là thiết kế trên giấy, chưa cấu hình, kiểm thử hay triển khai. Nếu không có người nhận và đường xử lý được xác nhận, hệ thống phải ghi “không có đánh giá từ mô hình” và theo quy trình lâm sàng hiện có; ASCLEPIUS hiện chưa tích hợp quy trình ấy. Không được phát cảnh báo actionable, giả vờ chuyển ca hoàn tất hay biến abstain thành kết quả âm tính (Nguồn 200; 203).

Từ chối không thể là ô trống. Trong thiết kế có trách nhiệm, đó là trạng thái có lý do, bằng chứng đầu vào, provenance, thời điểm, người nhận dự kiến và trạng thái xác nhận. Nhưng ghi đủ trường không chứng minh quy trình an toàn. Cần kiểm tra năng lực tiếp nhận, ca không được xác nhận, trễ xử lý, fallback và cách gánh nặng phân bố. Nghiên cứu về giao tiếp uncertainty và “second opinion” nêu lý do để xem xét cách diễn đạt và trách nhiệm người dùng, nhưng không phải thử nghiệm chứng minh giao diện cụ thể cải thiện kết cục (Nguồn 196).

## Trước khi diễn giải bất định, hãy kiểm tra dữ liệu

Linh xoay ghế về phía màn hình. Ba badge “sensor không kết nối”, “gói tin chập chờn” và “không thu thập” trông hệt nhau. “Thiếu vì chưa đo, truyền thất bại hay dữ liệu hỏng thì cách khắc phục khác. Đừng bắt uncertainty score nói thay provenance.”

Các chiều chất lượng hồ sơ như đầy đủ, đúng, nhất quán, hợp lý và mới/cập nhật được thảo luận trong nghiên cứu phương pháp tái sử dụng dữ liệu EHR; chúng không tạo ra checklist phổ quát cho mọi mục đích (Nguồn 197). Linh đề xuất thứ tự triage trước khi diễn giải confidence:

1. Xác nhận nguồn, provenance và quyền sử dụng dữ liệu.
2. Kiểm tra timestamp, clock authority, thời điểm sẵn có và độ mới.
3. Kiểm tra đơn vị, miền giá trị hợp lý, schema, thiết bị và site.
4. Đo độ phủ mẫu, kiểu thiếu và khoảng trống packet; phân biệt “không đo” với “không truyền”.
5. Kiểm tra bản ghi trùng, thứ tự thời gian, phát lại transform và prefix.
6. Đọc cờ chất lượng tín hiệu cùng reason code hiện có.
7. Sau đó mới xem hỗ trợ dữ liệu và tóm tắt shift theo phân nhóm định trước.

Lỗi ở các bước đầu nên được thể hiện là đầu vào không hợp lệ hoặc không sẵn có, không chuyển thành “mô hình thiếu tự tin” như thể đó là chẩn đoán. Quality flag không phải nhãn bệnh, kết luận lâm sàng hay điểm epistemic tự động. Tổng quan chất lượng EHR ghi nhận nhiều chiều đánh giá; lựa chọn và định nghĩa vận hành phụ thuộc mục đích sử dụng (Nguồn 197). Kiểm tra shift cũng có giới hạn: phân bố giống nhau theo vài thống kê không chứng minh cơ chế sinh dữ liệu tương thích, còn disagreement của ensemble không phát hiện mọi shift (Nguồn 193; 197).

Minh mở hai sketch. “Trace nhiễu có thể do chất lượng đầu vào trước khi bàn aleatoric. Vùng nông thôn có thể là support, nhưng bản vẽ không chứng minh thiếu support.”

“Đúng,” Linh nói. “Ta có clue để đặt giả thuyết, không có log để tuyên bố kết luận.”

Tôi ghi bốn cột: **biến thiên kết cục**, **bất định mô hình**, **lỗi chất lượng**, **shift/hỗ trợ**. Chúng có thể cùng xuất hiện. Mục tiêu không phải ép ca vào đúng một hộp; là giữ lý do và bằng chứng đủ để chọn phép kiểm kế tiếp.

## Một biểu tượng đỏ không phải chính sách

Lan trở lại câu hỏi ban đầu. “Nếu hệ thống từ chối 21 trong 30 hàng ở điểm coverage 30%, ai theo dõi 21 hàng ấy?”

“Trong fixture ghi recipient là clinician trực,” Minh nói, lần này không làm con số nghe như thực tế. “Nhưng đó là nhãn giả lập. Ở dự án chưa có queue, rota, SLA hay fallback.”

“Vậy chưa có câu trả lời vận hành.” Lan xóa vòng tròn đỏ Minh vẽ quanh nút “escalate”. “Một nút không tạo ra người nhận. Nếu route không tồn tại, màn hình phải nói rõ chưa có đánh giá từ mô hình; không được để người dùng hiểu đó là bình thường.”

Tôi muốn biến lời cô thành ranh giới thiết kế: không chọn ngưỡng, không phát cảnh báo actionable và không giả định việc chuyển ca đã hoàn tất. Đó chưa phải chính sách được phê duyệt; chỉ là những gì hiện chưa thể tuyên bố. Không có mô hình ASCLEPIUS cho mục tiêu này, không có ngưỡng, clinical validation hay triển khai. Phép tính local chỉ là fixture tổng hợp; nguồn lý thuyết cho biết phương pháp và điều kiện, không lấp chỗ trống dự án (Nguồn 193; 194; 195; 200; 203).

Tuấn khép sổ. “Milestone tiếp theo không phải chọn màu confidence?”

“Không,” Lan nói. “Là định nghĩa cách kiểm chất lượng, cách báo risk cùng coverage, và đường đi của mỗi trường hợp bị từ chối. Nhưng chưa được gọi thiết kế là an toàn.”

Minh giữ lại hai mock-up như câu hỏi điều tra. Linh ghi các phép kiểm đề xuất: xem support theo site và thời gian; kiểm tra dữ liệu thiếu, freshness, đơn vị và transform; kiểm tra calibration theo protocol; báo risk–coverage cùng đặc tính ca bị loại; tabletop cho người nhận không phản hồi. Không phép kiểm mới nào chạy ở cuộc họp. Một selective curve không cho biết queue có đủ sức xử lý hay ai chịu thời gian chờ. Nghiên cứu selective classification định nghĩa và đánh giá risk–coverage trên benchmark ảnh; nó không đặt ngưỡng lâm sàng, chứng minh workload công bằng hay utility trong workflow bệnh viện (Nguồn 195).

Một nghiên cứu quan sát tại một ICU ghi nhận 2.558.760 alarm trong 31 ngày trên 461 người lớn và khảo sát alarm fatigue của monitor sinh lý (Nguồn 198). Con số đó nhắc rằng alarm burden là câu hỏi vận hành cần đo trong bối cảnh cụ thể. Nó không cho biết ASCLEPIUS nên phát bao nhiêu alarm, không phải false-alarm rate của AI, và không xác định ngưỡng cho khoa của Lan (Nguồn 198). Cô không cần thêm con số mượn từ nơi khác; cô cần biết ai được đánh thức, vì lý do gì, và ai sẽ không bị bỏ lại khi mô hình từ chối.

Ở cuối buổi, Minh mở lại task AI Scribe còn treo. Một fact trong bản ghi vẫn có thể sai trước cả khi bộ trích xuất nhìn thấy nó. “Nếu mình không biết audio hay transcript nào đáng tin, từ chối ở bước sau có đủ không?” cậu hỏi.

Tôi nhìn trace chưa được giải quyết ấy. Cùng nguyên tắc phải đi ngược dọc pipeline: đừng nâng câu nghe trơn tru thành fact nếu chưa biết bằng chứng nguồn; giữ uncertainty và chỉ rõ ai cần xem lại audio cùng transcript. Nhưng chúng tôi chưa biết lỗi bắt đầu ở nhận dạng tiếng nói, gán lượt nói, trích xuất, sinh câu hay bước xác thực.

Lan đậy bút. “Vậy lần tới, đừng mang cho tôi một câu trả lời tự tin. Mang theo đường đi của nó.”

Tôi ghi câu ấy bên cạnh task AI Scribe. Quy tắc từ chối giờ có hướng điều tra kế tiếp, nhưng chưa có nguyên nhân để khép lại.

## Tài liệu tham khảo

- **[192]** https://arxiv.org/abs/1703.04977; PDF https://arxiv.org/pdf/1703.04977; Kendall & Gal, What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?, arXiv:1703.04977v2 (2017), retrieved 2026-12-13, Abstract and §2 (uncertainty formulation); PDF metadata identifies v2 dated 2017-10-05 Verified arXiv metadata and downloaded PDF text. Distinguishes aleatoric uncertainty (observation noise, including input-dependent noise) from epistemic uncertainty (model uncertainty that can in principle be reduced with suitable data); develops formulations for semantic segmentation and depth regression. Limitation: computer-vision tasks; the distinction is conceptual and does not diagnose clinical failure modes or guarantee clinical safety. (nguồn).
- **[193]** https://arxiv.org/abs/1612.01474; PDF https://arxiv.org/pdf/1612.01474; Lakshminarayanan, Pritzel & Blundell, Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles, arXiv:1612.01474v3 (2017), retrieved 2026-12-13, Abstract, §§2–3; PDF metadata identifies v3 dated 2017-11-04 Verified arXiv metadata and downloaded PDF text. Proposes predictive uncertainty from ensembles of independently trained neural networks and evaluates predictive uncertainty/calibration on benchmark tasks. Limitation: ensemble spread is a practical signal, not an exact Bayesian posterior; training and inference cost scale with ensemble size; benchmark evidence does not establish reliable OOD detection, calibration or clinical benefit. (nguồn).
- **[194]** https://arxiv.org/abs/2107.07511; PDF https://arxiv.org/pdf/2107.07511; Angelopoulos & Bates, A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification, arXiv:2107.07511v6 (retrieved 2026-12-13; v6 dated 2022-12-07), §§2–3, split conformal construction and finite-sample coverage theorem Verified title/authors/version from the downloaded PDF and its split-conformal discussion. Under exchangeability of calibration and future examples, the finite-sample prediction set has marginal coverage at least the target level using the finite-sample-adjusted calibration quantile. Limitation: marginal rather than conditional or guaranteed subgroup coverage; ordinary guarantee relies on exchangeability and does not by itself cover arbitrary distribution shift; tutorial, not evidence of clinical utility. (nguồn).
- **[195]** https://arxiv.org/abs/1705.08500; PDF https://arxiv.org/pdf/1705.08500; Geifman & El-Yaniv, Selective Classification for Deep Neural Networks, arXiv:1705.08500v2 (2017), retrieved 2026-12-13, §§2–3 (selective classification/risk-coverage), §4 (experiments); PDF metadata identifies v2 dated 2017-06-01 Verified arXiv metadata and downloaded PDF text. Defines selective classification/reject option, coverage and selective risk and studies risk-coverage behavior and risk control for deep classifiers. Experiments include CIFAR and ImageNet. Limitation: image benchmark results do not establish clinical thresholds, healthcare workflow utility, equitable referral burden or performance under clinical shift. (nguồn).
- **[196]** https://pmc.ncbi.nlm.nih.gov/articles/PMC7785732/; Kompa, Snoek & Beam, Second opinion needed: communicating uncertainty in medical machine learning, npj Digital Medicine 4, article 4 (2021), DOI 10.1038/s41746-020-00367-3, retrieved 2026-12-13, full text (especially sections on uncertainty communication and second opinions) Verified PMC full-text article metadata (title, authors, journal and DOI) from the open HTML. Discusses uncertainty communication and the role of second opinions in medical machine learning. Limitation: perspective/review rather than a prospective controlled evaluation of a communication interface or patient outcomes; supports framing/design concerns, not causal effectiveness claims. (nguồn).
- **[197]** https://pmc.ncbi.nlm.nih.gov/articles/PMC3555312/; Weiskopf & Weng, Methods and dimensions of electronic health record data quality assessment: enabling reuse for clinical research, Journal of the American Medical Informatics Association 20(1) (2013), DOI 10.1136/amiajnl-2011-000681, retrieved 2026-12-13, full text (data-quality dimensions and assessment methods) Verified PMC HTML metadata (title, authors and DOI). Reviews methods and dimensions used to assess EHR data quality, including completeness, correctness, concordance, plausibility and currency. Limitation: methodological review; dimensions and operational definitions vary by use case, and the paper does not define a universal checklist or a clinical uncertainty score. (nguồn).
- **[198]** https://pmc.ncbi.nlm.nih.gov/articles/PMC4206416/; Drew et al., Insights into the Problem of Alarm Fatigue with Physiologic Monitor Devices, PLoS ONE 9(10) (2014), e110274, DOI 10.1371/journal.pone.0110274, retrieved 2026-12-13, Abstract, Results, §3d Open full-text observational study of physiologic monitor alarms in one ICU: 461 adults observed over 31 days; reports 2,558,760 alarms and analyzes annotated arrhythmia alarms and alarm fatigue. Limitation: a single institution, monitor system and study period; descriptive alarm evidence, not an AI alert threshold, universal false-alarm rate or prospective outcome evaluation. (nguồn).
- **[199]** Observed stdout from a deterministic local standard-library run of uncertainty_handoff_lab.py. It serializes the finite-fixture variance decomposition, split-conformal calculations, and selective risk/coverage tables. Inputs remain simulated; the observation covers only this implementation and run. (quan sát cục bộ từ thí nghiệm).
- **[200]** Invented deterministic fixture: 30 calibration rows, 30 in-distribution test rows, and 30 data-poor/OOD rows with x=1.5..2.4 and an added +0.45 outcome residual. Five OOD rows deliberately fail a synthetic quality flag. The five-member analytic ensemble and its row-dependent spread are constructed, not trained. No patient or external data is used. (mô phỏng).
- **[201]** Observed finite-fixture calculation of population variance over equally weighted member draws as mean within-member draw variance plus variance of member draw means. Maximum absolute decomposition residual is 4.336808689942018e-18, below the script's 1e-12 check. This verifies the arithmetic of the constructed draws only. (quan sát cục bộ từ thí nghiệm).
- **[202]** Observed calculation with n=30 and alpha=0.20: ceil((n+1)(1-alpha))=25, normalized index 25/30, calibration absolute-residual order statistic 0.30. The repeated in-distribution fixture records 27/30 coverage (0.90); the deliberately shifted fixture records 6/30 (0.20). These are fixture outcomes, not general coverage claims. (quan sát cục bộ từ thí nghiệm).
- **[203]** Observed synthetic policy results. In-distribution accepted counts are 9, 15, 24, and 30 of 30 (coverage 0.30, 0.50, 0.80, 1.00); accepted RMSE values are 0.04320493798938572, 0.07745966692414832, 0.1487027235796305, and 0.19733220720399394. Shifted accepted counts are 7, 12, 20, and 25 of 30 (coverage 0.2333, 0.40, 0.6667, 0.8333); accepted RMSE values are 0.26957638726607436, 0.3481857741685224, 0.45352508199657493, and 0.5328977387829675. Quality-fail rows are deferred, and all deferrals name an on-duty clinician (human reviewer) as the proposed toy recipient. Values are specific to the fixture and policy. (quan sát cục bộ từ thí nghiệm).
