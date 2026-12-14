---
title: "Chương 41: Giới hạn của lời giải thích"
datePublished: 2026-12-14T09:26:49.611Z
cuid: cmxn2jbc2000202mgaumdaw1h
slug: ai-for-cybersecurity-son-45ch-v4-ch041
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/3b7dabc9-ef90-4213-92ae-4f91934b728d.png
tags: ai, machine-learning, cybersecurity

---

## “Vì nhiều đích”

Huy vẫn để ngón tay ở dòng dưới. “Cậu chép câu tôi vừa giả định lên bảng đi,” anh bảo Minh. Cậu viết: *Báo, vì nhiều đích.* “Câu đó có đúng là thứ làm nó kêu không?”

Hai dòng số còn trên màn hình. Mô hình là mạng nhỏ một lớp ẩn 16 nút đọc sáu đặc trưng: lượng xuất, số đích, lệch giờ, số lần xác thực sai, độ lạ của token và độ mới của máy; điểm trên 0 thì báo. Dòng trước, nó chấm việc giả ấy 3,27. Dòng sau, lượng xuất, số đích và lệch giờ mỗi cái lùi nửa độ lệch chuẩn của việc lành, điểm còn −0,17 và nó im, trong khi số đích vẫn ở 2,55.

Minh đề nghị chạy SHAP, thứ hôm 18/5 cậu đã dùng để chia điểm một dòng của rừng cây cho từng cột. “Nó sẽ vẽ một thanh cho mỗi đặc trưng. Thanh dài nhất là câu trả lời.”

“Cho câu nào?” tôi hỏi. “*Thứ gì làm nó kêu* có thể nghĩa là: so với một việc bình thường thì cái gì đẩy điểm lên. Có thể là: quanh chỗ này, điểm nhạy với cái gì nhất. Cũng có thể là: đổi cái gì ít nhất thì nó thôi kêu. Ba phép tính, và không có gì bảo đảm chúng chỉ vào cùng một cột.”

Nam không thích ba đường. “Người trực có một màn hình.”

“Thế thì ta cần biết cột nào được lên màn hình, và vì sao tin được nó,” tôi nói. Mô hình này ta dựng, dữ liệu ta sinh, nên muốn biết nó phụ thuộc vào gì, cứ sửa đầu vào rồi chạy lại. Lời giải thích nào nói về mô hình thì đem đối chiếu được với phép sửa ấy.

## Chia phần: SHAP

SHAP, do Lundberg và Lee đề xuất, chia chênh lệch giữa điểm của một dòng và một điểm nền thành phần của từng đặc trưng, theo giá trị Shapley của lý thuyết trò chơi. Hình dung sáu đặc trưng ban đầu đều “chưa biết”, rồi được bật lần lượt theo một thứ tự nào đó. Mỗi lần bật, điểm đổi một đoạn. Phần của một đặc trưng là đoạn đổi ấy, lấy trung bình trên mọi thứ tự.

$$\varphi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(n-|S|-1)!}{n!}\,\big[v(S \cup \{i\}) - v(S)\big]$$

$N$ là tập tất cả đặc trưng, $n$ là số đặc trưng, $S$ là một tập con không chứa đặc trưng $i$, $|S|$ là số phần tử của nó, dấu $!$ là giai thừa. $v(S)$ là giá trị của mô hình khi ta chỉ biết các đặc trưng trong $S$, còn $\varphi_i$ là phần chia cho đặc trưng $i$. Phân số đứng trước chỉ đếm tỉ lệ số thứ tự mà những đặc trưng đứng trước $i$ đúng là $S$. Tính chất làm biểu đồ trông đáng tin là các phần cộng lại đúng bằng điểm của dòng trừ điểm nền; bài SHAP gọi là chính xác cục bộ (local accuracy).

Chỗ phải quyết là $v(S)$: mô hình cần đủ sáu số mới chạy được, vậy đặc trưng “chưa biết” điền gì? Cách thường dùng, và là cách của lab này, là mượn giá trị từ một tập dòng gọi là **nền** (background), chạy mô hình trên từng dòng ghép, rồi lấy trung bình.

Một ví dụ tính tay. Cho $f(a,b) = a \times b$ và điểm cần giải thích $(1,1)$. Nếu nền là một dòng $(0,0)$ thì bật riêng $a$ hay riêng $b$ đều ra 0, bật cả hai ra 1. Theo thứ tự $a$ trước, $a$ được 0 và $b$ được 1; thứ tự ngược lại thì đổi chỗ. Trung bình, mỗi bên 0,5. Đổi nền thành $(0,1)$: $b$ đã bằng 1 từ đầu, bật nó chẳng đổi gì, nên $a$ được cả 1 còn $b$ được 0. Hàm không đổi, điểm không đổi, mà biểu đồ đi từ hai thanh bằng nhau sang một thanh.

Với dòng của Huy, sáu đặc trưng có $2^6 = 64$ tập con, đủ nhỏ để tính đúng theo định nghĩa. Minh tính với bốn nền: một dòng toàn số 0 (việc lành trung bình); 200 việc lành lấy từ tập học; 200 dòng học lẫn cả việc độc; và 200 việc lành *vốn chạm nhiều đích*, tức số đích trên 1.

| Nền | Điểm nền | Lượng xuất | Số đích | Lệch giờ | Xác thực sai | Token lạ | Máy mới |
|---|---:|---:|---:|---:|---:|---:|---:|
| một dòng toàn 0 | −7,75 | −0,23 | 5,94 | 2,13 | 0,99 | 0,69 | 1,50 |
| 200 việc lành | −5,22 | −0,60 | 4,88 | 1,54 | 0,87 | 0,72 | 1,09 |
| 200 dòng học lẫn | −4,12 | −0,77 | 4,44 | 1,05 | 0,88 | 0,79 | 1,00 |
| 200 việc lành nhiều đích | −3,17 | −0,55 | 2,86 | 1,70 | 0,73 | 0,85 | 0,84 |

Huy đọc dọc cột số đích trước. “Đứng đầu cả bốn hàng.”

“Đứng đầu, nhưng 5,94 hay 2,86 tùy anh so nó với ai,” Linh nói. So với một việc lành bất kỳ, chạm nhiều đích là chuyện lớn. So với những việc lành vốn đã chạm nhiều đích, một nửa câu chuyện biến mất vào điểm nền. Ở hàng cuối, token lạ và máy mới gần như hòa: rút lại 50 nền nhiều đích khác nhau thì số đích đứng đầu cả 50 lần, trong khoảng 2,78 đến 3,01, còn máy mới đứng trên token lạ 31 lần. Đừng đọc thứ hạng từ những chênh lệch cỡ đó. Con số trên thanh trả lời “cao hơn *nhóm nào*”, và người thiết kế màn hình chọn nhóm ấy thay cho người đọc.

Lượng xuất âm ở cả bốn nền. Dòng này xuất *ít* hơn việc lành trung bình, nên so với nền, cột ấy đang kéo điểm xuống. Minh cũng chia luôn dòng đã nhích, dòng mô hình không báo. Với nền toàn 0, số đích vẫn là thanh dài nhất, 4,55. “Một biểu đồ có thanh dài,” Huy nói chậm, “không cho tôi biết nó có kêu hay không.”

![Số đích đứng đầu ở cả bốn nền nhưng giá trị giảm từ 5,94 xuống 2,86; lượng xuất luôn âm.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/3b7dabc9-ef90-4213-92ae-4f91934b728d.png)

*Hình 41.1. Phần đóng góp SHAP của cùng một dòng thay đổi theo nền được chọn.*

Còn một lựa chọn nằm dưới cái tên SHAP. Bài gốc định nghĩa $v(S)$ bằng kỳ vọng có điều kiện, tức trung bình của mô hình trên những dòng *khớp* với phần đã biết, rồi để tính được thì thường giả định các đặc trưng độc lập. Mượn giá trị từ nền như trên là đi theo giả định độc lập ấy. Sundararajan và Najmi chỉ ra rằng những cách hiện thực khác nhau cho ra phần chia rất khác nhau, và bản có điều kiện có thể chia phần cho cả một đặc trưng mà mô hình không hề đọc. Thế giới giả này sinh các đặc trưng độc lập trong từng kiểu việc, và chúng tôi không tính bản có điều kiện, nên khác biệt đó chưa được đo ở đây.

Nam hỏi giá. Bốn mươi đặc trưng là hơn một nghìn tỉ tập con, chưa nhân số dòng nền. Khi phải lấy mẫu, thanh trên màn hình là một ước lượng.

## Đường thẳng quanh một điểm: LIME

LIME của Ribeiro, Singh và Guestrin đi đường khác: lấy nhiều mẫu quanh điểm cần giải thích, hỏi mô hình trên các mẫu đó, rồi khớp một mô hình đơn giản, gần điểm thì nặng, xa thì nhẹ.

$$\xi(x) = \arg\min_{g \in G} \; \mathcal{L}(f, g, \pi_x) + \Omega(g), \qquad \pi_x(z) = \exp\!\left(-\frac{D(x,z)^2}{\sigma^2}\right)$$

$x$ là dòng cần giải thích, $z$ là một mẫu, $G$ là họ mô hình đơn giản (ở đây là đường tuyến tính), $\mathcal{L}$ là tổng bình phương sai lệch giữa $g$ và $f$ trên các mẫu, mỗi mẫu nhân trọng số $\pi_x$; $\Omega$ phạt độ phức tạp; $D$ là khoảng cách và $\sigma$ là độ rộng của nhân, tức “quanh đây” rộng bao nhiêu. Bài gốc lấy mẫu trên một biểu diễn dạng có/không. Bản của Minh rút gọn: rút mẫu Gauss độ lệch 1 quanh $x$ trên sáu số liên tục, không phạt, khớp bình phương tối thiểu có trọng số. Gọi nó là kiểu LIME, không phải thư viện LIME.

Hệ số của đường thẳng là **độ dốc**: đặc trưng tăng một độ lệch chuẩn thì điểm đổi chừng bao nhiêu, *tính trung bình trên đám mẫu quanh chỗ này*. Nó chưa phải phần đóng góp. Muốn ra một thứ so được với thanh SHAP nền 0, phải nhân độ dốc với giá trị của dòng. Mẫu rút ngẫu nhiên, nên Minh chạy lại 50 lần với 50 **hạt giống**, tức 50 chuỗi ngẫu nhiên khác nhau, rồi lấy trung bình.

| Dòng của Huy, 1.000 mẫu, $\sigma = 3$ | Lượng xuất | Số đích | Lệch giờ | Xác thực sai | Token lạ | Máy mới |
|---|---:|---:|---:|---:|---:|---:|
| giá trị | −1,19 | 3,05 | 0,98 | 0,85 | 0,50 | 1,73 |
| độ dốc (trung bình 50 hạt) | 1,10 | 1,45 | 1,60 | 0,75 | 1,05 | 0,42 |
| độ dốc × giá trị | −1,31 | 4,42 | 1,57 | 0,64 | 0,53 | 0,73 |

Huy chỉ hàng giữa. “Cái này bảo lệch giờ.” Anh chỉ hàng dưới. “Cái này bảo số đích. Cùng một đường thẳng?”

Cùng một đường thẳng, hai cách đọc. Linh đã chờ để hỏi về hạt giống. Với 1.000 mẫu, ở cả bốn độ rộng 1, 2, 3 và 5, xếp theo độ dốc thì lệch giờ đứng đầu đủ 50 trên 50 hạt, xếp theo tích thì số đích đứng đầu đủ 50 trên 50. Rút xuống 100 mẫu thì ngôi đầu theo độ dốc bắt đầu đổi.

Minh có sẵn lời giải thích: nhân hẹp làm phần lớn mẫu gần như không có trọng số. Cỡ mẫu hữu hiệu, $(\sum w)^2 / \sum w^2$ với $w$ là trọng số từng mẫu, chỉ còn chừng 18 trên 100 ở $\sigma = 1$.

“Thế thì ở $\sigma = 5$, cỡ hữu hiệu gần đủ 100, phải hết đổi ngôi,” Linh nói. “Đo đi.” Cậu đo trên 500 hạt khác, và thêm một nhánh 500 mẫu ở $\sigma = 1$ để có cỡ hữu hiệu ngang với nhánh $\sigma = 5$.

| Số mẫu, độ rộng | Cỡ hữu hiệu | Dao động của độ dốc lệch giờ (độ lệch chuẩn) | Lệch giờ hơn số đích (trung bình) | Lệch giờ đứng đầu |
|---|---:|---:|---:|---:|
| 100, $\sigma = 1$ | 18 | 0,16 | 0,35 | 434/500 |
| 100, $\sigma = 5$ | 98 | 0,11 | 0,14 | 416/500 |
| 500, $\sigma = 1$ | 87 | 0,07 | 0,37 | 500/500 |

Cỡ hữu hiệu nhỏ làm từng hệ số rung mạnh hơn. Nó không quyết một mình chuyện đổi ngôi: hàng giữa rung ít hơn hàng đầu mà đổi ngôi nhiều hơn, vì hai độ dốc đã sát lại nhau. “Muốn biết thứ hạng có vững không,” Linh nói, “thì nhìn khoảng cách giữa hai cột so với độ rung của nó. Và đếm qua nhiều hạt.”

Độ dốc trung bình cũng không phải độ dốc **tại** điểm. Vì mô hình là của ta, Minh tính được đạo hàm đúng chỗ đó, gọi là gradient: lượng xuất 2,86, lệch giờ 2,47, số đích 1,37. Đường thẳng ở bảng trên, $\sigma = 3$, lại xếp lệch giờ, số đích rồi mới tới lượng xuất; ở $\sigma = 1$, lượng xuất chen lên trên số đích. “Quanh đây” rộng bao nhiêu đổi cả câu trả lời.

Bài LIME cũng nói trước: mô hình rất phi tuyến ngay trong vùng lân cận thì có thể không có đường thẳng nào trung thành với nó. Vì thế số mẫu, độ rộng và độ khớp phải đi cùng biểu đồ.

## Sửa rồi chạy lại

Giờ đến phép đối chiếu. **Can thiệp** ở đây chỉ có một nghĩa hẹp: đổi một đầu vào, giữ nguyên những cái còn lại, chạy lại mô hình. Minh làm hai kiểu cho từng cột: đặt nó về 0, và thay nó bằng giá trị cùng cột của 500 việc lành mới.

| Chỉ thay một cột | Điểm khi đặt về 0 | Tỉ lệ hết báo trong 500 lần thay bằng giá trị lành |
|---|---:|---:|
| số đích | −2,17 | 94,6% |
| lệch giờ | 0,78 | 34,8% |
| token lạ | 2,25 | 7,2% |
| lượng xuất | 3,99 | 0,6% |
| xác thực sai | 2,20 | 0,2% |
| máy mới | 2,13 | 0,2% |

“Vậy trả lời tôi được rồi,” Huy nói. “Nhiều đích.”

“Cho dòng này, theo nghĩa này: trả lại số đích về mức bình thường thì mô hình gần như thôi kêu. Câu ấy có phép thử đứng sau.” Lệch giờ, thanh đứng đầu nếu đọc theo độ dốc, làm nó im chừng một phần ba số lần.

Nhưng Minh còn nhìn dòng đã nhích. Số đích ở đó mới giảm nửa độ lệch chuẩn. Cậu thử riêng từng bước nửa ấy: lùi lượng xuất, điểm còn 1,79; lùi lệch giờ, 1,94; lùi số đích, 2,40. Cả ba đều vẫn báo, gộp lại mới im. Trong ba cột ấy, cột “làm nó kêu” lại là cột mà một bước nhỏ làm điểm giảm *ít nhất*. Số đích đang ở 3,05, xa mức bình thường; đưa cả quãng ấy về thì tắt, nhích một đoạn ngắn thì không bao nhiêu.

## Đổi ít nhất: phản thực tế

Câu thứ ba là của **phản thực tế** (counterfactual): Wachter, Mittelstadt và Russell mô tả nó là thay đổi nhỏ nhất của thế giới khiến kết quả khác đi. Với mô hình, nó thành bài toán tìm dòng $x'$ gần $x$ nhất mà $f(x') \le 0$. Chữ phải định nghĩa là “gần”. Minh duyệt lưới với bốn thước.

| Thước “đổi ít nhất” | Lời giải trên dòng của Huy |
|---|---|
| chỉ được đổi một cột, cột nào đổi ít nhất | lượng xuất giảm 1,20 |
| hai cột, tổng trị tuyệt đối nhỏ nhất | vẫn là lượng xuất giảm 1,20, cột kia không đổi |
| hai cột, khoảng cách Euclid nhỏ nhất | lượng xuất giảm 0,675 và lệch giờ giảm 0,575 |
| ba cột điều khiển được, bước lớn nhất là nhỏ nhất | mỗi cột nhích tối đa 0,48 |

Nam nhìn hàng đầu rồi nhìn lại bảng SHAP. “Cái thanh *âm*. Lượng xuất đang kéo điểm xuống, giờ nó lại là cách rẻ nhất để tắt?”

Không mâu thuẫn. SHAP hỏi giá trị hiện tại đang cộng hay trừ so với nền. Phản thực tế hỏi từ đây đi đâu thì qua ngưỡng. Lượng xuất đã thấp, hạ thấp nữa điểm vẫn giảm. Nhưng đích đến của hàng đầu là lượng xuất −2,39, và chỉ 0,8% việc lành xuống thấp tới đó. Đổi riêng số đích phải giảm 1,52, tới 1,53; 94% việc lành nằm dưới mức đó. Đổi riêng lệch giờ tới −0,41, 34% việc lành xuống thấp tới đó. Lời giải rẻ nhất theo phép đo có thể là một việc gần như không ai làm.

Huy gõ ngón tay xuống bàn. “Đừng đưa câu *giảm lượng xuất thì không báo* lên màn hình nào mà người bị giám sát đọc được. Đó là hướng dẫn né.” Phương thêm ý thứ hai: sự việc đã xảy ra rồi, không ai xuất ít đi cho một lần xuất hôm qua. Phản thực tế là câu về cách mô hình vạch ranh; muốn biến nó thành lời khuyên phải kiểm xem thay đổi ấy có làm được không, còn làm được việc không, và ai được đọc.

## Ở 09:02 thì so với ai

Phương đã mở sẵn hồ sơ 22/4. “Đem sang lần xuất 09:02 thì vỡ ngay,” cô nói. “Giả sử một máy chấm kêu và ghi *lượng xuất lớn*. Lớn so với nền nào? Lúc nãy Nam đã nói anh không biết một lần chạy bình thường của tác vụ báo cáo xuất bao nhiêu, nên 2,1 MB chưa có gì để đứng cạnh.”

Một thư viện vẫn vẽ được thanh từ nền nó sẵn có, đúng phép tính mà trả lời một câu không ai hỏi.

Cô lấy thêm trường máy. Lịch sử 30 ngày của `svc-report` có 62 lần đăng nhập, 60 từ `rpt-sched-01`, 2 từ WS-0417, trong đó một là lần 9/4 có phiếu. So với cả tài khoản, WS-0417 là hiếm. So riêng với các lần người vận hành chạy lại báo cáo, có thể nó không lạ; chúng tôi chỉ biết một tiền lệ.

Huy giữ vụ. “Tôi không lật được cột nào của một việc đã qua,” anh nói. “Giải thích mô hình hay đến mấy thì hai giả thuyết của tôi vẫn đó, H1, tác vụ đặt sẵn chạy hợp lệ, nặng hơn, còn H3, máy bên trong bị chiếm, chưa gạt được. Cái tách được chúng là thư chủ tác vụ và metadata của lần xuất, cả hai tôi chưa có.”

Anh Tuấn gõ bút lên mép bàn. “Vậy tuần sau ai đưa tôi một cái thanh ghi *lượng xuất* mà không ghi so với cái gì, tôi trả lại.”

## Một dòng chưa đủ

Linh không nhận kết quả từ một dòng. “Số đích thắng trên dòng anh Huy chọn. Trên mọi việc độc bị báo thì cách chọn nào đúng?”

Cô đặt luật trước khi Minh chạy. Mỗi phương pháp chỉ được nêu *một* cột cho mỗi cảnh báo. Thay cột ấy, đếm cảnh báo tắt, bằng cả hai kiểu thay: về 0, và bằng 50 giá trị của việc lành mới. Phương pháp nào có cấu hình để chỉnh thì được chỉnh trên năm bộ dữ liệu riêng, theo đúng thước đo đó: nền của SHAP, độ rộng và cách đọc của LIME, xếp theo gradient thô hay gradient nhân giá trị. Đo thật trên mười bộ khác, mỗi bộ chừng 1.500 cảnh báo. Cô đòi thêm hai đối chứng rẻ, chọn cột có giá trị thô lớn nhất và chọn đại, cùng một trần: thử cả sáu cột rồi lấy cột tốt nhất.

| Cách nêu “lý do số một” (cấu hình đã chọn) | Cảnh báo tắt khi đặt cột về 0 | Lần thay bằng giá trị lành làm tắt, trung bình trên cảnh báo |
|---|---:|---:|
| SHAP, nền 100 việc lành | 83,9% | 77,3% |
| kiểu LIME, $\sigma = 5$, độ dốc × giá trị | 83,7% | 76,9% |
| gradient × giá trị | 80,6% | 74,5% |
| cột có giá trị lớn nhất | 77,5% | 72,5% |
| chọn đại một cột | 21,6% | 22,8% |
| trần: thử cả sáu | 85,1% | 78,8% |

Gradient ở đây là độ dốc tại điểm, không qua mẫu; “× giá trị” là nhân như với đường thẳng.

Huy đọc hai hàng đầu. “Ai thắng?”

“Đừng chọn theo bảng này,” Linh nói. SHAP nhỉnh hơn ở 8 trên 10 bộ, nhưng trung bình chênh chưa tới nửa điểm phần trăm. Cô chỉ hàng thứ tư: không cần thư viện nào, lấy cột có số to nhất đã được bảy, tám phần mười, vì ở thế giới này mọi cột cùng đơn vị, tính từ việc lành. Byte, giờ và số đích ngoài đời không tự có chung thước, nên đừng mang con số đó đi.

Cái đổi nhiều là cách đọc. Cùng gradient, không nhân với giá trị thì tỉ lệ tắt khi về 0 rơi từ 80,6% xuống 58,9%. Cùng đường thẳng kiểu LIME, xếp theo độ dốc thì 72,7% thay vì 83,7%. Tôi nhắc thêm: thước này chấm bằng cách thay giá trị rồi xem, nên nghiêng về những cách đọc hỏi đúng câu ấy. Minh đổi thước, dịch cột được nêu nửa độ lệch chuẩn theo hướng làm điểm giảm. Lần này gradient thô đứng đầu, điểm giảm trung bình 0,91, còn SHAP giảm 0,80. Thứ tự gần như lật lại. Phép thử thêm sau, khi đã thấy bảng trên.

Hàng cuối làm Huy im lâu hơn. Đặt về 0, có 15% cảnh báo mà thử đủ sáu cột vẫn không cột nào tắt được. Thay bằng giá trị lành thì số cảnh báo không cột nào tắt nổi lần nào chỉ còn 1,9%, nhưng ở 15,2% cảnh báo, cột tốt nhất cũng chỉ làm tắt được không quá một nửa số lần. “Vậy có cảnh báo không có *một* lý do rõ.”

“Có,” tôi nói. “Màn hình bắt phải nêu một lý do sẽ bịa ra nó.”

## Mô hình biết mình đang bị hỏi

Huy chưa chịu dừng ở đó. “Tất cả những cái này hỏi mô hình bằng các dòng ghép: cột này của việc này, cột kia của việc khác. Nếu nó nhận ra dòng ghép thì sao?”

Slack và cộng sự đã dựng đúng thứ đó: một lớp bọc quanh bộ phân loại, cư xử như cũ trên dữ liệu thật, cư xử khác trên những điểm nhiễu mà LIME và SHAP sinh ra, và nhờ vậy che được thuộc tính nó thực sự dựa vào. Minh dựng một bản tí hon, viết tay. Ba đặc trưng: số tệp, dung lượng đi theo số tệp rất sát, và một cột mồi không dính gì. Mô hình gốc chỉ đọc số tệp. Lớp bọc kiểm số tệp và dung lượng có đi cùng nhau không; nếu lệch quá thì nó đọc cột mồi. Trên 2.000 dòng sinh đúng phân phối của thế giới giả, 99,8% qua được phép kiểm ấy, và tỉ lệ báo là 7,5% so với 7,6% của mô hình trung thực.

Rồi cậu hỏi hai phương pháp, trên 200 cảnh báo. Với mô hình trung thực, cả hai chỉ vào số tệp ở đủ 200. Với mô hình bọc, kiểu LIME chỉ vào cột mồi ở đủ 200. SHAP không đổ hết sang mồi mà chia ba: độ lớn trung bình của phần chia là 1,80 cho số tệp, 1,79 cho dung lượng và 1,54 cho mồi, một cột mà trên các dòng thường của thế giới giả mô hình gần như không đọc.

“Thế thì dùng phép của ta,” Nam nói. “Lời giải thích khai cột nào thì thay cột ấy bằng giá trị của dòng khác. Không tắt thì bác.”

Minh viết thành một cái cổng:

```text
cổng(f, x, nhóm_cột_được_khai):
    tắt = 0
    với mỗi dòng r trong 50 dòng thay thế:
        z = x
        z[nhóm] = r[nhóm]        # cả nhóm lấy từ cùng một dòng r
        nếu f(z) <= 0: tắt = tắt + 1
    cho qua nếu tắt > 25
```

Bản đầu của cậu còn đơn giản hơn, thay bằng số 0 một lần. Huy đọc mã và viết một lớp bọc đổi mặt khi thấy số 0 tròn trịa; nó làm lời khai *mồi* đậu 100%. Cậu đổi sang 50 dòng tham chiếu cố định; Huy lại viết một lớp bọc thuộc lòng 50 dòng ấy, và mồi đậu 100%. Đòn sau thêm khi đã thấy kết quả. Cậu đổi tiếp sang 50 dòng mới, sinh sau khi mô hình đã đóng băng.

Huy vẫn chưa chịu. “Lần này tôi chẳng cần biết dòng nào. Cổng hỏi *tôi* khai gì, đúng không? Tôi khai dung lượng và mồi.”

Trên dữ liệu thường, mô hình gần như không đọc cột nào trong hai cột ấy. Vậy mà cổng cho lời khai ấy qua trên toàn bộ cảnh báo. Thay dung lượng thì cặp số tệp, dung lượng lệch nhau, lớp bọc quay sang đọc mồi, mà mồi thì cũng vừa bị thay bằng một giá trị bình thường. Khai số tệp kèm mồi, hay cả ba, cũng thế. Người bị kiểm được chọn đề thi.

Linh sửa luật: nhóm cột do **người kiểm** định trước từ dữ liệu của mình, nối những cột có trị tuyệt đối tương quan trên 0,8, và lời khai phải trùng đúng một nhóm. Ở đây ra hai nhóm, {số tệp, dung lượng} và {mồi}. Huy đọc xong viết lớp bọc thứ tư, có trí nhớ: hễ thấy lại một cặp số tệp, dung lượng đi với giá trị mồi khác thì nó biết đang bị hỏi. Cổng dùng lại 50 dòng cho mọi cảnh báo, nên nó thấy lại liên tục. Lời khai *mồi* đậu 100%, lời khai đúng đậu 0,1%. Cách đỡ Linh thêm là nạp lại bản mô hình đã đóng băng trước mỗi dòng hỏi, để không câu nào nhớ được câu trước.

Số trong bảng là phần trăm trong 1.000 cảnh báo mà cổng cho qua; cả ba cột đều thay bằng 50 dòng mới, cặp là {số tệp, dung lượng}.

| Mô hình | Cổng nhận nhóm tự khai: khai dung lượng và mồi | Nhóm cố định, một bản sống suốt: khai mồi / khai cặp | Nhóm cố định, nạp lại mỗi dòng: khai mồi / khai cặp |
|---|---:|---:|---:|
| trung thực | 0 | 0 / 100 | 0 / 100 |
| bọc | 100 | 0,1 / 100 | 0,1 / 100 |
| bọc, biết số 0 | 100 | 0,1 / 100 | 0,1 / 100 |
| bọc, biết 50 dòng cố định | 100 | 0,1 / 100 | 0,1 / 100 |
| bọc có trí nhớ | 100 | 100 / 0,1 | 0,1 / 100 |

Ở cột cuối, bốn lớp bọc đã viết không làm lời khai sai đậu quá 0,1% và không làm lời khai đúng rớt. Bảng chỉ nói được chừng đó.

Huy chứng minh ngay, bằng một lớp bọc chẳng cần trí nhớ: nó đoán dòng ghép từ tổ hợp giá trị trong chính một dòng. Lời khai *mồi* đậu 98,7%, cặp đúng đậu 0,9%, và cái giá là nó quyết khác mô hình trung thực trên 4,1% dòng thường. Lớp bọc ghi trí nhớ ra đĩa hay nhìn đồng hồ thì nạp lại không xóa được. Hai cột phụ thuộc nhau mà tương quan dưới 0,8 sẽ bị tách làm hai nhóm, và chúng tôi chưa thử.

Phương đọc lại hàng đầu. “Số tệp là thứ mô hình gốc đọc. Sao không cho khai riêng nó?”

Vì thay riêng số tệp thì dung lượng ở lại, ra một dòng ghép, và lớp bọc nhận ra. Cổng muốn đứng thì chỉ nhận cả cặp, nên nó cũng không nói được trong cặp ai là người được đọc. Đó là một phép thử hẹp: thay nhóm này có làm cảnh báo tắt không. Đậu chưa chứng minh mô hình dựa vào nhóm ấy.

## Huy sửa câu

Phương đưa bút cho Minh. “Chép lại những chỗ hôm nay mình suýt đọc trượt, mỗi dòng một chỗ, để cạnh câu kia.” Cậu viết năm dòng: đổi nền thì thanh số đích đi từ 5,94 xuống 2,86; độ dốc chưa phải đóng góp; thanh dài vẫn hiện khi mô hình đã im; đổi ít nhất có thể là đổi tới chỗ hiếm ai tới; qua cổng chỉ đáng tin khi người bị kiểm không chọn đề.

Huy gạch câu *Báo, vì nhiều đích* trên bảng và viết xuống dưới: “Mô hình báo. Thay riêng số đích bằng giá trị lấy từ việc lành thì 473 trong 500 lần nó thôi báo. Đây là câu về mô hình.” Anh đọc lại, rồi thêm: “Chưa phải câu về vụ.”

“Dài,” Nam nói. “Và anh tốn năm trăm lần chạy cho một cảnh báo.”

“Năm trăm lần chạy cái mạng sáu cột thì tôi không tiếc. Mô hình AEGIS sau này nặng cỡ nào thì anh đo đi rồi ta cãi.”

Anh khoanh con số 3,27 ở dòng trên. “Còn con này. Người trực sẽ đọc nó như thể biết nó nặng đến đâu. Tôi thì chưa biết.”
