---
title: "Chương 10: Nhãn đến từ đâu"
datePublished: 2026-12-14T09:23:17.281Z
cuid: cmxn2erip000002qbcdlc95ng
slug: ai-for-cybersecurity-son-45ch-v4-ch010
tags: ai, machine-learning, cybersecurity

---

Minh nhắn tôi lúc 8 giờ 47 sáng thứ Năm, 7/5: “Em đã chốt label. Chạy baseline được chưa?”

Đó là câu trả lời cậu tự tìm cho câu hỏi cậu để lại trước khi về hôm qua: ai nói cho mô hình biết dòng nào là tấn công.

Tôi mở cửa phòng họp thì Huy, Phương, Nam và Linh đã ngồi quanh bàn, còn cậu đã chiếu một bảng 12.000 dòng lên màn hình. Tiêu đề màu xanh ghi `suspicious = 240`, `benign = 11.760`, như thể hai chữ ấy đã được khắc sẵn vào dữ liệu. Minh đứng cạnh laptop, tay vẫn cầm cốc cà phê chưa uống.

“Nếu chạy được,” cậu nói, “chiều nay mình có thể cho AEGIS V0 một con số đầu tiên.”

Bảng là bản xuất hàng đợi SOC từ đầu tháng 4, Huy xuất cho cậu hôm qua theo yêu cầu, đã gộp các dòng tiếng vọng như hôm 1/5. Phương đã cho chạy bước giả danh trước khi bàn giao: tên người dùng thay bằng mã, tên máy giữ lại vì Linh cần nó để chia theo thực thể. Phương ghi ngay cạnh cột rằng tên máy vẫn là định danh gián tiếp, vì mỗi máy trạm gắn với một người dùng, như `WS-0417`; bảng chỉ dùng trong nhóm, và trước khi đi đâu khác cột ấy phải được băm có khóa. Hộp thư sáng nay vẫn không có gì mới từ chủ tác vụ report-rerun hay từ đội gateway; vụ ngày 22 vẫn ở chỗ cũ.

Tôi kéo ghế ngồi xuống. “Trước khi chọn thuật toán, cậu cho tôi biết nhãn này là kết luận về hành vi, hay là dấu vết của người đã nhìn vào hành vi?”

Minh mở tab metadata. Trong 240 dòng dương tính, 180 đến từ rule `R7` của hàng đợi (trùng mã với resolver R7, hai thứ khác nhau), 40 từ disposition của analyst, 20 từ một cột ghi chú mà người rà hàng đợi gắn tay sau ngày 28/4, khi cả nhóm bắt đầu nói về chuỗi S1–S3.

Huy khoanh tay. “`benign` ở đây nghĩa gì?”

“Không bị escalation,” Minh đáp.

“Thế traffic chưa vào hàng đợi thì sao? Lúc ba giờ sáng, analyst chỉ thấy thứ đã được chọn. Không thấy không có nghĩa là sạch.”

Phương kéo laptop của Minh về phía mình. “Để tôi xem một dòng trong số hai mươi.”

Cô chọn dòng đầu tiên, mở các trường. `label = 1`. `source_ref` trỏ tới biên bản thảo luận chiều 28/4, mục “các tín hiệu giống S1–S3”. `evidence_ref` trống. `closed_at` có giá trị, `reason_code` ghi “tương tự chuỗi đang điều tra”.

“Nhãn này trỏ tới một cuộc họp,” Phương nói, “không trỏ tới bằng chứng. Và cuộc họp đó chưa kết luận chuỗi S1–S3 là sự cố. Đến hôm nay vẫn chưa. Một dòng được gắn dương tính vì *giống* một thứ chưa được gọi là sự cố thì là gì?”

Không ai trả lời. Cô mở thêm hai dòng nữa: cùng một kiểu `source_ref`, cùng ô `evidence_ref` trống. Một indicator có thể làm ta mở case; nó chưa tự thành incident, và một ghi chú họp càng không.

Linh lấy bút vẽ một mũi tên từ “toàn bộ traffic” vào một cái hộp nhỏ tên “hàng đợi”, rồi từ đó sang “đã xem”, “nhãn” và “mô hình”. Bên ngoài hộp, cô để một vùng trắng.

“Chỉ phần được chọn mới có nhãn,” Linh nói, “thì ta không có mẫu ngẫu nhiên của traffic. Ta có lịch sử của chính sách chọn.”

Nam mở file pipeline. “Bảng nhãn cũng thiếu `available_at` và `label_version`. Minh, cậu còn tính `alert_count_7d` tới `closed_at` phải không?”

Minh gật, rồi ngẩng lên rất nhanh. “Em nghĩ case đã đóng là thông tin tốt nhất.”

“Tốt nhất cho câu hỏi nào?” tôi hỏi.

Cậu không trả lời. Tôi viết lên bảng: **điều gì đã có thể biết tại thời điểm dự đoán?**

## Một nhãn là một hồ sơ, không phải một bit

Trong một hệ thống phòng thủ, `label = 1` có thể nghĩa là: có rule hit; đã mở case; analyst tin là đáng điều tra; đã được xét xử là incident; hoặc có bằng chứng trong một khoảng thời gian tương lai. Chúng không cùng là target. Một nhãn dùng được phải nói rõ đơn vị là event, entity-window, phiên hay chiến dịch; positive nghĩa gì; negative nghĩa gì; “chưa xác định” và `unreviewed` có được giữ không; ai hay hệ thống nào tạo nhãn; dựa trên bằng chứng nào; tạo lúc nào và khả dụng lúc nào; phiên bản quy tắc nào; có bất đồng hay sửa hồi tố không.

Đó là label provenance: dòng đời của nhãn. Một label ledger tối thiểu:

| Trường | Câu hỏi cần trả lời |
|---|---|
| `label_value`, `label_definition` | Bit này trả lời target nào, trong horizon nào? |
| `source_ref`, `annotator_or_rule` | Ai hoặc quy tắc nào tạo ra nó? |
| `created_at`, `available_at` | Khi nào được tạo, khi nào pipeline dùng được? |
| `evidence_ref`, `reason_code` | Dựa trên chứng cứ nào, vì lý do nào? |
| `label_version` | Chính sách nào đang có hiệu lực? |
| `confidence`, `adjudication_status` | Có bất đồng, có xem xét độc lập chưa? |

Ghi lại cách thu thập, tiền xử lý, gán nhãn, người gán và giới hạn là cách làm cho nguồn gốc *có thể bị chất vấn*, không phải giấy chứng nhận nhãn đúng. Dòng Phương vừa mở là ví dụ: ledger không làm nó sai hay đúng, nhưng nó cho thấy ngay ô `evidence_ref` trống. Ledger cũng không biến “chưa ai mở ticket” thành negative; nó chỉ cho thấy hàng ấy chưa được xem.

Phương đề nghị tách bốn trạng thái: `positive`, `negative`, “chưa xác định”, `unreviewed`. Tôi thêm `conflicted` cho trường hợp hai nguồn hợp lệ bất đồng. Ép ba trạng thái cuối vào một cột 0 là xóa thông tin về độ phủ của quy trình xem xét.

## Khi tín hiệu yếu được gọi nhầm là sự thật

Rule R7, khớp threat-intel, mức ưu tiên ticket, kết quả sandbox hay “đã được analyst xem” đều là tín hiệu tạo ứng viên. Một weak label hữu ích vì rẻ và phủ rộng; nó yếu vì là proxy cho target, có điều kiện kích hoạt riêng và có thể nhiễu. Các hàm gán nhãn có thể xung đột; một phương pháp weak supervision học độ tin cậy và tương quan của chúng, nhưng đầu ra vẫn không tự thành sự thật độc lập.

Tôi viết ba hàm. Mỗi hàm trả 1 (positive), 0 (negative) hoặc −1 (không có ý kiến):

```text
L1(x) = 1 nếu rule R7 bắn; ngược lại -1
L2(x) = 1 nếu khớp threat-intel; ngược lại -1
L3(x) = 1 nếu analyst kết luận incident; 0 nếu kết luận không phải; -1 nếu chưa xem
```

Với một hàng R7 không bắn, có khớp threat-intel và analyst kết luận không phải incident, ta lưu vector `[-1, 1, 0]` thay vì ghi ngay một bit.

### Label model làm gì, và không làm gì

“Gộp lại bằng đa số là xong?” Minh hỏi.

“Thử đi.”

Với `[-1, 1, 0]`, bỏ phiếu đa số giữa các hàm có ý kiến cho một phiếu 1, một phiếu 0: hòa. Linh viết thêm một giả định lên bảng: trên một tập tham chiếu đã xét xử, độ chính xác của L1, L2, L3 lần lượt là 0,6; 0,7; 0,95. Ba con số ấy đọc là: trên một tập cân bằng hai lớp, khi hàm đã lên tiếng thì nó đúng với xác suất $a$. L1 và L2 chỉ biết nói 1 hoặc im; ta giả định thêm, cho đơn giản, rằng sự im lặng không mang thông tin gì, dù ngoài đời một rule không bắn cũng là một dấu hiệu. Nếu các hàm sai độc lập với nhau khi đã biết nhãn thật, và hai lớp ngang nhau trước khi nghe ý kiến, thì mỗi hàm có trọng số bằng log-odds của độ chính xác, $w = \ln\frac{a}{1-a}$: L1 được 0,41, L2 được 0,85, L3 được 2,94. Hàm nói 1 cộng trọng số, hàm nói 0 trừ trọng số, hàm nói −1 bỏ qua, rồi tổng $s$ đi qua hàm sigmoid $\sigma(s) = 1/(1+e^{-s})$:

$$
P(y=1 \mid [-1,1,0]) = \sigma(0{,}85 - 2{,}94) = \sigma(-2{,}10) \approx 0{,}11
$$

Đa số thì hòa; vote có trọng số nghiêng hẳn về negative vì người duy nhất nói 0 là nguồn đáng tin nhất.

Hàng thứ hai, `[1, 1, -1]`: R7 bắn, threat-intel khớp, chưa có analyst. Đa số nói 1. Vote có trọng số cho $\sigma(0{,}41 + 0{,}85) \approx 0{,}78$.

Con số này đứng trên tiền nghiệm 0,5. Đổi tiền nghiệm thành 0,02, bằng tỷ lệ dương trên bảng của Minh, tức cộng thêm $\ln(0{,}02/0{,}98) \approx -3{,}89$ vào tổng, thì 0,78 còn khoảng 0,07.

Huy nhìn hai hàng ấy một lúc rồi hỏi: “R7 lấy danh sách từ đâu?”

“Từ chính feed threat-intel,” Nam nói.

Thì L1 và L2 không phải hai quan sát độc lập. Phép cộng trọng số ở trên đếm cùng một bằng chứng hai lần. Nếu coi chúng là một nguồn có độ chính xác của riêng L2, hàng thứ hai chỉ còn khoảng 0,70.

“Còn ba con số 0,6, 0,7, 0,95 lấy ở đâu?” Minh hỏi.

Linh đáp rằng ở đây cô đặt ra. Một label model như Snorkel ước lượng được độ chính xác và tương quan của các hàm mà không cần nhãn đúng, bằng cách học từ chỗ chúng đồng ý và chỗ chúng cãi nhau; phần phụ thuộc như L1–L2 cần được đưa vào mô hình, nếu không sẽ đếm đúp. “Ước lượng ấy đứng trên giả định của mô hình,” cô nói thêm. “Muốn biết nhãn đầu ra có precision, recall bao nhiêu thì mình vẫn phải có một tập đã xét xử để đo.”

Tôi tách hai giả thuyết. N1: nhãn phản ánh đúng target khi định nghĩa và provenance đầy đủ. N2: nhãn chủ yếu là tín hiệu proxy. Phép kiểm: lấy mẫu phân tầng theo `label_source`, `rule_version`, nhóm thực thể và phạm vi quan sát, rồi truy bằng chứng từng dòng. Nếu khi xét xử, tỷ lệ được xác nhận của dương tính từ R7 xấp xỉ tỷ lệ của dương tính từ analyst, N1 đứng. Nếu phần lớn dương tính từ R7 không qua được xét xử, hoặc tỷ lệ dương tính nhảy đúng lúc đổi `rule_version` trong khi hành vi nền không đổi, N2 thắng.

Giả thuyết thứ ba, N3, khó chịu hơn: nhãn phản ánh ai đã được chọn để xem.

```text
traffic --> detector / chính sách hàng đợi --> tập đã xem --> disposition --> nhãn
                  ^              |                                            |
                  |              +--> ngoài hàng đợi: chưa có nhãn            v
                  +------------- điểm / rule đời sau <------------------- huấn luyện
```

Nếu chỉ alert được nâng cấp mới có disposition, phần ngoài hàng đợi không phải negative; nó là vùng chưa biết. Nếu mô hình đời trước quyết định cái gì được xem, dữ liệu huấn luyện củng cố vùng mô hình cũ đã biết và bỏ qua vùng nó chưa biết. Phép kiểm cho N3: lấy một mẫu ngẫu nhiên *ngoài* hàng đợi, xét xử độc lập, rồi ước lượng tỷ lệ dương tính ở đó. Một dương tính được xác nhận đã đủ cho thấy “chưa xem = negative” sai với hàng ấy; câu khó là sai bao nhiêu, so với một mức chấp nhận phải chốt trước khi lấy mẫu. Nếu cận trên của tỷ lệ nằm dưới mức đó, N3 yếu đi, dù không biến mất. Một dấu hiệu nữa: tỷ lệ nhãn dương đổi theo phiên bản điểm số trong khi traffic không đổi. Lấy mẫu kiểu nào cũng cần duyệt về quyền riêng tư và chi phí, vì xét xử một mẫu ngẫu nhiên nghĩa là mở dữ liệu của những người chưa bị nghi.

Linh muốn phép kiểm ấy có số. Giả sử, chỉ để tính, mỗi dòng hàng đợi là một thực thể-cửa sổ đã được xem, và ngoài hàng đợi có 500.000 thực thể-cửa sổ trong cùng giai đoạn. Lấy ngẫu nhiên 400, xét xử, thấy 2 dương: tỷ lệ ước lượng 0,5%. Mỗi hàng ngoài hàng đợi được chọn với xác suất $400/500.000$, nên theo trọng số nghịch xác suất chọn, một hàng trong mẫu đại diện cho 1.250 hàng; 2 dương thành ước lượng 2.500 dương ngoài hàng đợi. Nếu cả 240 dương trong hàng đợi đều đúng, hàng đợi chỉ bắt khoảng $240/(240+2.500) \approx 0{,}09$ số dương.

“Chín phần trăm?” Minh đặt cốc xuống. “Vậy là mình bỏ sót hơn chín phần mười?”

“Nếu các số giả định đúng, và chưa chắc đến thế,” Linh đáp. Hai dương trên 400 là quá ít. Với tỷ lệ mẫu $\hat{p} = 2/400$, cỡ mẫu $n = 400$ và $z = 1{,}96$, khoảng tin cậy Wilson 95% là

$$
\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}
$$

cho chừng 0,14% đến 1,8%, tức khoảng 690 đến 9.000 dương, và tỷ lệ bắt của hàng đợi có thể ở bất cứ đâu giữa 0,03 và 0,26.

Nếu mẫu không có dương nào, cận trên 95% xấp xỉ $3/n$: với 400 hàng là 0,75%, vẫn có thể là 3.750 dương bị bỏ sót. Muốn khoảng chỉ còn ±0,25 điểm phần trăm quanh 0,5% thì cần chừng 3.000 hàng được xét xử, với điều kiện tỷ lệ thật quanh 0,5%; nếu nó ở cận trên 1,8% thì cần khoảng 10.900. Huy bảo con số 3.000 ấy phải đi cùng số phút analyst cho mỗi hàng khi đem đi xin duyệt.

### Hai người cùng gán, đồng ý bao nhiêu là đủ?

Linh đưa một ví dụ: hai analyst độc lập gán cùng 100 hàng. Cả hai ghi positive ở 4 hàng, chỉ người thứ nhất ở 6 hàng, chỉ người thứ hai ở 2 hàng, cả hai ghi negative ở 88 hàng. Tỷ lệ đồng ý thô $p_o = 0{,}92$. Nghe cao, nhưng người thứ nhất ghi positive 10% và người thứ hai 6%, nên nếu gán độc lập theo đúng tỷ lệ ấy họ đã trùng nhau $p_e = 0{,}1 \cdot 0{,}06 + 0{,}9 \cdot 0{,}94 = 0{,}852$. Cohen's kappa trừ phần trùng ngẫu nhiên:

$$
\kappa = \frac{p_o - p_e}{1 - p_e} = \frac{0{,}92 - 0{,}852}{0{,}148} \approx 0{,}46
$$

Kappa so nhãn giữa hai người gán, không so mô hình với sự thật. Trong 12 hàng có ít nhất một người ghi positive, họ chỉ cùng ghi 4. Huy hỏi: “Hai người ấy có mở cùng feed threat-intel không?” Linh nói ví dụ của cô không cho biết, và đó là câu phải hỏi trước khi tin vào sự đồng ý: hai người đọc cùng một nguồn có thể cùng sai. Kappa thấp là lý do để xem lại định nghĩa nhãn, không phải để lấy đa số rồi đi tiếp.

## Mất cân bằng: con số đẹp có thể không nói gì

Minh viết lên bảng $240 / 12.000 = 2\%$. Huy lắc đầu: “Hai phần trăm của những gì đã được gắn nhãn, theo một chính sách gắn nhãn mà mình vừa thấy có vấn đề.”

Giả sử một tập 100 hàng, 2 positive. Một classifier luôn trả negative:

| | Thật positive | Thật negative |
|---|---:|---:|
| Dự đoán positive | TP = 0 | FP = 0 |
| Dự đoán negative | FN = 2 | TN = 98 |

Accuracy $= (TP + TN) / 100 = 98\%$. Recall $= TP / (TP + FN) = 0 / 2 = 0$. Precision không có dự đoán positive nào để tính.

Mất cân bằng không chứng minh dataset sai. Nó nói metric phải đi cùng lớp, prevalence và mẫu số của nhóm. Precision $TP/(TP+FP)$ và recall $TP/(TP+FN)$ đổi theo ngưỡng và quần thể. Trong SOC, false positive còn là khối lượng công việc: cùng một precision có thể chấp nhận được hoặc không, tùy số alert mỗi ca.

Hiệu ứng tỷ lệ nền thì Minh đã tự tính một lần, hôm bàn về phát hiện bất thường: rule bắt 90%, kêu nhầm 1%, mà hơn 99% cảnh báo vẫn là nhầm. Lần này cậu cần cùng phép tính ấy dưới dạng công thức, để thay con số 2% vào. Giả sử một bộ phát hiện có recall 0,9 và false positive rate $FP/(FP+TN) = 0{,}01$, giữ nguyên ở mọi môi trường (một giả định mạnh). Với $\pi$ là prevalence (tỷ lệ positive thật trong quần thể được chấm):

$$
\mathrm{precision} = \frac{0{,}9\,\pi}{0{,}9\,\pi + 0{,}01\,(1-\pi)}
$$

Khi $\pi = 2\%$, precision khoảng 0,647. Khi $\pi = 0{,}1\%$, còn khoảng 0,083: trong 100 nghìn hàng có 90 cảnh báo đúng và 999 cảnh báo sai. Cùng một bộ phát hiện, hàng đợi của Huy khác hẳn.

### ROC và PR: một lời xem trước

Linh chỉ nhắc trước một điều, để dành phần đầy đủ cho lúc đánh giá mô hình. Đường ROC vẽ TPR (chính là recall) theo FPR, cả hai tính *trong từng lớp*, nên không đổi khi chỉ prevalence đổi còn phân phối điểm trong từng lớp giữ nguyên; precision trộn hai lớp, nên đường PR phụ thuộc prevalence qua đúng công thức trên. “Bộ phát hiện vừa rồi là cùng một điểm ROC ở cả hai môi trường,” cô nói, “nhưng là precision 0,647 ở môi trường này và 0,083 ở môi trường kia.”

Minh đề xuất class weight. Công thức `balanced` của scikit-learn là $w_c = n / (K\,n_c)$, với $n$ số hàng, $K$ số lớp, $n_c$ số hàng của lớp $c$. Trên bảng của cậu, $w_{+} = 12000/(2 \cdot 240) = 25$ còn $w_{-} \approx 0{,}51$: một hàng dương nặng bằng 49 hàng âm trong hàm mất mát. Hai mươi dòng trỏ tới biên bản họp, mỗi dòng cũng được khuếch đại đúng như thế. Trọng số không sửa nhãn.

Class weight, oversampling hay chỉnh ngưỡng chỉ đổi cách học hoặc cách quyết định. Cân bằng lại tập train không làm tập test tự đại diện cho triển khai; test phải giữ prevalence mục tiêu hoặc ghi rõ cách lấy mẫu. Huy gạch chân “analyst sẽ làm gì lúc 3 giờ sáng?” cạnh công thức.

## Leakage bắt đầu trước khi model được gọi

Linh quay lại cột `closed_at`. Với mỗi mốc dự đoán $t$, phải hỏi feature nào đã *khả dụng* tại $t$, không chỉ event nào có `event_time ≤ t`. Nhãn có thể được xác định sau horizon; disposition, khóa tài khoản, kết quả điều tra và các tổng được cập nhật sau case không được lọt vào feature tại mốc dự đoán. Dùng thông tin chưa khả dụng khi dự đoán là leakage. Hôm qua Huy đã tự gạch cột kết luận của analyst khỏi danh sách feature. Hôm nay cùng thứ ấy quay lại qua cửa sau, trong một tổng tính tới lúc đóng case.

Một dòng thời gian:

```text
      09:40                  10:00                              14:00
--------+----------------------+----------------------------------+---------
  cửa sổ đóng           mốc dự đoán t                   analyst gán incident
<- feature: available_at <= t  | sau t: không được làm feature ->
```

Nhãn lúc 14:00 có thể là target nếu protocol nói target được biết sau horizon. Nhưng `closed_at`, `case_outcome` hay `analyst_confidence` lúc 14:00 không phải feature có sẵn lúc 10:00. `alert_count_7d` tính tới `closed_at` của Minh rơi đúng vào đây.

Leakage còn nằm trong cách chia. Chia ngẫu nhiên có thể để cùng thực thể, cùng chiến dịch, bản trùng hay feature đã fit trên toàn bộ dữ liệu xuất hiện ở cả train và test. Chia theo thời gian gần với câu hỏi “dự đoán tương lai”, nhưng tự nó không loại chồng lấn thực thể, chồng lấn chiến dịch, tổng tương lai hay nhiễm từ tiền xử lý. Phải chốt muốn tổng quát sang đâu: thực thể mới, chiến dịch mới, hay tương lai của thực thể cũ.

Linh ghi lại thêm một rủi ro để thiết kế sau, khi bàn cách chia: nhãn của một dòng train ngày 30/4 với horizon bảy ngày chỉ được biết vào 7/5, nên nếu tập test bắt đầu 1/5 thì thông tin của tuần test chảy ngược vào nhãn train; cần một khoảng đệm (gap, Linh gọi tắt là embargo) dài bằng horizon giữa hai tập, train đến 30/4 thì test từ 8/5.

```text
train: ... 30/4 | gap: 1/5 ...... 7/5 | test: 8/5 ...
            30/4 + horizon 7 ngày = 7/5, lúc nhãn của dòng train cuối mới biết
```

Một checklist ngắn trước khi chia:

1. Xác định mốc dự đoán, horizon của target và đơn vị dự đoán.
2. Với từng feature, kiểm `available_at ≤ cutoff`; lưu tham chiếu gốc và phiên bản biến đổi.
3. Tách “chưa xác định”, `unreviewed`, `conflicted` khỏi negative.
4. Như đã làm với feature hôm qua: fit imputer, encoder, scaler trên train, chọn ngưỡng trên validation; không chạm test.
5. Chọn cách chia theo thời gian, thực thể hay chiến dịch theo câu hỏi; chừa khoảng đệm bằng horizon; báo chồng lấn và độ phủ.

## Một fixture nhỏ để kiểm tra ý nghĩa của `available_at`

Tôi mở một lab nhỏ viết bằng thư viện chuẩn Python: sáu đối tượng tự đặt, không mạng, không mô hình. Cửa sổ của cả sáu đối tượng đóng lúc 09:00 ngày 20/4, một ngày và giờ đặt ra cho lab, không thuộc vụ. Đầu vào là bảy nhãn ứng viên:

| Đối tượng | Nhãn, nguồn | `available_at` |
|---|---|---|
| `acct-A` | 0, weak rule | 09:05 |
| `acct-A` | 1, analyst case (đã xét xử) | 09:30 |
| `acct-B` đến `acct-E` | mỗi đối tượng một nhãn 0, weak rule | 09:10, 09:15, 09:20, 09:25 |
| `acct-F` | 1, analyst case | 10:30 |

Phép ghép chỉ có vài dòng:

```text
với mỗi đối tượng, tại as_of = 10:00:
    ứng viên = các nhãn có window_end <= available_at <= as_of
    nếu không còn ứng viên: label = trống
    ngược lại: ưu tiên nhãn đã xét xử; cùng hạng thì lấy nhãn mới nhất
    giữ kèm label_source, label_strength, available_at, phiên bản nguồn
```

Nam hỏi vì sao có vế đầu. “Nhãn có trước khi cửa sổ đóng thì sao lại loại?”

“Vì một nhãn viết khi hành vi của cửa sổ chưa xong chỉ nói được về một phần cửa sổ,” tôi nói. Vế sau thì quen: nhãn chưa có tại `as_of` thì không được dùng.

Nam chỉ vào chữ `available_at`. “Đó là lúc nạp, không phải lúc viết. Nhãn viết 08:50, nạp 09:05 thì sao?”

Nó lọt. Vế đầu vì thế chỉ là kiểm xấp xỉ. Muốn chặn đúng, phải lọc thêm `created_at`, hoặc mốc dữ liệu mà người gán đã nhìn tới, không sớm hơn `window_end`. Lab này không có trường ấy, và cũng không có hàng nào thử vế đầu: bỏ nó đi, kết quả không đổi.

Trước khi chạy, tôi bảo Minh đoán. Cậu nhìn bảng nhãn một lúc: “`acct-F` không có nhãn, vì analyst gán lúc 10:30. `acct-A` lấy nhãn case chứ không lấy rule.”

Kết quả: năm đối tượng có nhãn, một positive và bốn negative. `acct-A` có weak rule ghi 0 lúc 09:05 và analyst case ghi 1 lúc 09:30, nên chính sách chọn case. `acct-F` chỉ có nhãn analyst lúc 10:30, nên tại 10:00 vẫn chưa có nhãn. Cả bốn negative đều đến từ weak rule; theo đúng tiêu chuẩn vừa bàn, chúng chưa phải negative đã xác nhận.

Minh đoán đúng cả hai, và cậu hiểu vì sao điều đó không có gì đáng mừng: lần chạy chỉ cho thấy chính sách ghép làm đúng điều nó được viết ra để làm. Con số 1/5 không phải prevalence. Điều đáng giữ là nếu bỏ `available_at`, pipeline nhìn thấy nhãn của `acct-F` trong khi đang giả vờ đứng ở 10:00; và nếu gộp weak rule với case đã xét xử thành một bit mà không giữ `label_source`, `label_strength`, người đọc không còn biết bit ấy từ đâu ra.

## Trở lại phòng họp: quyết định cho AEGIS V0

Minh xóa chữ `benign` trong tiêu đề cột, thay bằng `label_status`. Cậu thêm các trạng thái `positive`, `negative`, “chưa xác định”, `unreviewed`, `conflicted`; thêm `available_at`, `label_version`, `source_ref`, `evidence_ref` và `adjudication_status`. Hai mươi dòng trỏ tới biên bản họp, cậu chuyển sang “chưa xác định” với `reason_code = tham chiếu thảo luận, không có bằng chứng`.

“Em vẫn muốn chạy baseline,” cậu nói, “nhưng giờ em hiểu baseline trên nhãn nào mới là câu hỏi trước.”

Phương nhận label ledger và truy nốt 17 dòng hậu nghiệm còn lại. Huy nhận phần đã xem với chưa xem và khối lượng công việc theo chính sách hàng đợi. Linh nhận bất đồng giữa người gán, kiểm mốc dự đoán và câu hỏi chồng lấn thực thể hay chiến dịch. Nam giữ thời điểm khả dụng, biên dữ liệu trễ và phiên bản biến đổi. Minh sở hữu taxonomy và phiên bản của nhãn; tôi giữ architecture review và điều kiện promote.

Tôi ghi ADR đề xuất: AEGIS V0 giữ label contract, provenance ledger và checklist leakage ở chế độ chỉ đọc. Chưa promote nhãn nào. Chưa gộp “chưa xác định” vào negative. Chưa chia ngẫu nhiên để né câu hỏi. Baseline và cách chia theo thời gian, theo thực thể chờ đến khi contract đủ rõ. N1, N2, N3 đều chưa phân xử. Huy sẽ chạy phép lấy mẫu ngoài hàng đợi cho N3, nhưng chỉ sau khi Phương duyệt phần quyền riêng tư và mức chấp nhận được chốt. Anh Tuấn không có mặt; ADR nằm ở trạng thái chờ anh ấy đọc, chưa có chấp nhận rủi ro nào được ghi.

Khi chúng tôi rời phòng, Minh hỏi: “Nếu chia theo thời gian mà điểm tụt, đó là hành vi trôi, chính sách nhãn đổi, hay leakage vừa bị loại?”

“Chưa biết,” tôi đáp. “Nhưng giờ có ledger để hỏi đúng câu. Nếu điểm tụt đúng ở mốc đổi `label_version` thì nghi chính sách nhãn trước.”

Huy tắt màn hình. “Và nhớ đo số phút analyst phải dùng. Một mô hình điểm đẹp mà làm hàng đợi dài hơn vẫn là một quyết định tệ.”
