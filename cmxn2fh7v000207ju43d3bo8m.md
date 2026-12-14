---
title: "Chương 15: Thông tin, ngưỡng và đánh đổi"
datePublished: 2026-12-14T09:23:50.615Z
cuid: cmxn2fh7v000207ju43d3bo8m
slug: ai-for-cybersecurity-son-45ch-v4-ch015
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/f95fa402-2da8-4d20-af23-a027f221b9f3.png
tags: ai, machine-learning, cybersecurity

---

Minh gửi bảng lúc 8 giờ 17 sáng thứ Tư, 13/5. Chủ tác vụ report-rerun vẫn chưa trả lời, dịch vụ báo cáo vẫn chưa gửi metadata của lần export. Phương vừa nhắc cả hai, mỗi nơi một câu: lần chạy 22/4 có phiếu không, và export lúc 09:02 lấy những trường nào.

Ba cột màu xanh là `bytes_out`, `request_count` và `rare_domain_flag`. Cột thứ tư, `information_gain`, có giá trị 0,73 cạnh mỗi session.

“Hôm qua anh Nam hỏi cột nào mang thông tin mới,” Minh nói. “Em cộng ba tín hiệu lại. Cùng xuất hiện thì chắc chắn nhiều thông tin hơn.”

Bảng là bài tập dượt trên fixture của nhóm, tức bộ số tự đặt để tập, không phải log của vụ. Nam phóng to cột thời điểm sẵn sàng: với mốc cắt 08:00 của fixture, hai cột đầu đã đủ, cột thứ ba 08:06 mới có. Phương khoanh sáu dòng chưa nối được thực thể. Huy đặt cạnh dashboard một bảng khác: ngưỡng A đẩy 31 dòng vào hàng chờ, ngưỡng B đẩy 14 dòng. Cả hai đều ghi rõ là số giả định.

“Ba cột, hay ba lần kể cùng một chuyện?” Linh hỏi.

Tôi nhớ tới cột khoảng cách 8,4 trên dashboard hôm qua. Một con số có thể chính xác mà vẫn chưa biết nó đang nói về cái gì.

“Trước khi gọi nó là information gain, tức lượng bất định về một đích được giảm đi,” tôi nói, “ta cần biết một đơn vị là session hay cửa sổ theo thực thể, quần thể nào, mốc cắt nào và nhãn nào. Nếu không, 0,73 chỉ là tên gọi cho một phép cộng.”

## Covariance: cùng đi không có nghĩa là cùng nguyên nhân

Với các quan sát ghép cặp $x_i,y_i$, covariance mẫu là

$$
s_{xy}=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y}).
$$

Nó hỏi một câu hẹp: khi X lệch khỏi trung bình, Y có thường lệch cùng chiều hay ngược chiều trong mẫu này không? Đơn vị của nó là đơn vị X nhân đơn vị Y. Nếu X là số lần đăng nhập thất bại và Y là số byte, đổi Y từ byte sang kilobyte sẽ đổi độ lớn covariance. Vì vậy không nên so độ lớn covariance giữa những cặp khác thang đo.

Correlation chuẩn hóa covariance bằng hai độ lệch chuẩn:

$$
r_{xy}=\frac{s_{xy}}{s_xs_y},\qquad -1\le r_{xy}\le 1.
$$

Công thức chỉ dùng được khi cả hai độ lệch chuẩn khác 0. Nó không còn đơn vị và mô tả liên hệ tuyến tính trong mẫu. Nhưng $r=0$ không chứng minh độc lập. Với $x=(-1,0,1)$ và $y=x^2=(1,0,1)$, covariance mẫu đúng bằng 0 trong khi $y$ hoàn toàn do $x$ quyết định. Chiều ngược lại cũng hỏng: $r$ lớn không nói X gây ra Y, cũng không biến hai cột thành hai nguồn bằng chứng.

Minh muốn tính tay một lần. Cậu chép hai dãy sáu số tự đặt:

```text
auth_failures = [1, 2, 3, 4, 5, 6]
bytes_out     = [2, 3, 5, 4, 6, 8]
```

Tôi đã viết sẵn ba script nhỏ cho buổi này. Chúng chỉ tính trên số tự đặt và vài số đếm đã biết, không đọc log nào. Trước khi Nam chạy script thứ nhất, cậu làm trên giấy.

Trung bình là 3,5 và 4,67. Độ lệch của X là −2,5; −1,5; −0,5; 0,5; 1,5; 2,5. Nhân từng độ lệch với độ lệch tương ứng của Y rồi cộng lại được đúng 19. Chia cho $n-1=5$:

$$
s_{xy}=\frac{19}{5}=3{,}8
$$

$$
r_{xy}=\frac{3{,}8}{\sqrt{3{,}5\times 4{,}667}}\approx 0{,}94
$$

Nam chạy script thứ nhất: covariance 3,8, correlation 0,94025615268, chạy lần hai ra y hệt. Minh định viết “hai feature dư thừa”, rồi tự xóa: sáu dòng tự đặt không nói gì về chuyện đăng nhập thất bại gây ra lưu lượng đi ra.

Với nhiều feature, covariance nằm ngoài đường chéo của ma trận $\Sigma$, phương sai nằm trên đường chéo. Ma trận ấy chỉ có nghĩa khi các ô được tính trên cùng thứ tự feature, cùng đơn vị, cùng cửa sổ và cùng quần thể tham chiếu. Khoảng cách Mahalanobis hôm thứ Hai dùng nghịch đảo của nó: lấy ma trận của nhóm khác là đo theo thang của nhóm khác.

Nam thêm ba cột vào bảng: nguồn gốc dữ liệu, phiên bản biến đổi và đã sẵn sàng tại mốc cắt hay chưa. “Nếu hai cột cùng sinh từ một phép tổng hợp, correlation cao chỉ là chung tổ tiên. Nếu một cột đến sau mốc cắt, nó không được có mặt trong quyết định ở thời điểm đó.”

## Entropy và mutual information: biết X còn lại bao nhiêu bất định về Y

Entropy đo độ bất định của một biến, không đo độ nguy hiểm. Với biến rời rạc X có xác suất $p(x)$, entropy Shannon là

$$
H(X)=-\sum_x p(x)\log_b p(x).
$$

Log cơ số 2 cho đơn vị bit; log tự nhiên cho đơn vị gọi là nat. Entropy cao nghĩa là bất định trung bình cao theo không gian mẫu và cách mã hóa đã chọn. Nó không nghĩa là nhiều tấn công hơn hay kém an toàn hơn. Cách chia khoảng, cách gộp nhóm hiếm và bộ ước lượng (công thức tính từ mẫu) đều đổi được kết quả.

Minh đặt một phân phối bốn giá trị $p=(0{,}5;\ 0{,}25;\ 0{,}125;\ 0{,}125)$, cho

$$
\begin{aligned}
H(p)&=-\big(0{,}5\log_2 0{,}5+0{,}25\log_2 0{,}25\\
&\qquad+2\times 0{,}125\log_2 0{,}125\big)=1{,}75\ \text{bit}
\end{aligned}
$$

Fixture này không có biến đích là sự cố, nên 1,75 chỉ là entropy của một phân phối; gọi nó là mutual information giữa feature và sự cố là sai tên.

Nếu Y là biến đích, entropy có điều kiện là

$$
H(Y\mid X)=-\sum_{x,y}p(x,y)\log_b p(y\mid x),
$$

và mutual information là phần bất định trung bình của Y giảm đi khi biết X:

$$
\begin{aligned}
I(X;Y)&=H(Y)-H(Y\mid X)\\
&=\sum_{x,y}p(x,y)\log_b\frac{p(x,y)}{p(x)p(y)}.
\end{aligned}
$$

MI đối xứng nên không cho hướng nhân quả. MI của phân phối thật bằng 0 đúng khi X và Y độc lập, còn ước lượng trên mẫu thì có độ chệch và nhạy với cách chia khoảng, làm trơn, chọn mẫu và rò rỉ.

Tôi bảo Minh dựng bảng đếm trước, chưa được gọi hàm nào. Một trăm session tự đặt, X là cờ tên miền hiếm, Y là session được gán dương trong bài tập:

| | Y = 1 | Y = 0 | Tổng |
|---|---:|---:|---:|
| X = 1 | 8 | 12 | 20 |
| X = 0 | 2 | 78 | 80 |
| Tổng | 10 | 90 | 100 |

Tỷ lệ nền của Y là 0,1 nên $H(Y)\approx 0{,}469$ bit. Trong 20 session có cờ, tỷ lệ dương là 0,4, entropy 0,971 bit. Trong 80 session không cờ, tỷ lệ dương là 0,025, entropy 0,169 bit. Lấy trung bình theo tỷ trọng:

$$
H(Y\mid X)=0{,}2\times 0{,}971+0{,}8\times 0{,}169\approx 0{,}329
$$

$$
I(X;Y)\approx 0{,}469-0{,}329=0{,}140
$$

Script thứ hai in cùng ba con số. Trong bảng này, biết cờ làm bất định giảm khoảng 0,14 bit, tức gần ba mươi phần trăm của 0,469. Minh nhìn con số rồi nhìn lại 0,73 của mình. “Vậy ba cột thì được 0,42?”

![Đường cong entropy đạt 1 bit tại p bằng 0,5; ba điểm ở p bằng 0,025, 0,1 và 0,4.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/f95fa402-2da8-4d20-af23-a027f221b9f3.png)

*Hình 15.1. Entropy của biến hai giá trị và ba tỷ lệ dương trong bảng đếm.*

“Em chép cờ đó thành ba cột,” Linh đáp. “Rồi tính lại.”

Ba bản sao của cùng một cờ cho đúng 0,140 bit, không phải 0,420. Sau khi biết bản thứ nhất, bản thứ hai không còn gì để nói. Cộng điểm thông tin của từng cột chỉ hợp lệ trong những điều kiện mà ở đây chưa ai kiểm. `bytes_out` và `request_count` cùng được tính từ một nguồn log, nên chuyện một nguồn được đếm hai lần không xa vời.

Phương lật ngược lại: “Vậy cột nào đứng một mình không nói gì thì bỏ?” Linh viết hai bit độc lập, mỗi bit là 0 hoặc 1 với xác suất một nửa, nhãn là XOR của chúng: bằng 1 khi hai bit khác nhau. Mỗi bit đứng riêng cho MI bằng 0 với nhãn; hai bit cùng nhau cho đúng 1 bit. Một phiên đăng nhập ngoài giờ có thể bình thường, một thiết bị mới có thể bình thường, còn tổ hợp thì đáng xem. Vì thế cả việc cộng điểm lẫn việc loại cột theo điểm riêng đều có thể sai. Muốn biết một feature đóng góp gì, phải đo khi có và khi không có nó, cạnh những feature còn lại, trên dữ liệu ở thời điểm sau. Với các cột trùng nhau, bỏ từng cột sẽ cho đóng góp bằng 0, nên phải bỏ cả nhóm cùng nguồn.

### Mẫu nhỏ tự sinh ra thông tin

Linh còn một phản ví dụ. Hai đồng xu hoàn toàn độc lập, MI thật bằng 0. Nhưng nếu chỉ tung tám lần rồi thế tần suất vào công thức, ta hầu như luôn thấy vài ô lệch nhau. Script thứ hai không gieo số ngẫu nhiên; nó liệt kê mọi bảng 2×2 có thể, nhân mỗi bảng với xác suất của nó. Trung bình MI ước lượng là 0,124 bit với $n=8$ và 0,019 bit với $n=40$.

Con số 0,124 gần bằng “thông tin” 0,140 của cờ tên miền hiếm. Chúng ở hai cỡ mẫu khác nhau nên không so trực tiếp được, nhưng bài học rõ: một feature có hàng trăm giá trị hiếm, mỗi giá trị vài dòng, sẽ có MI đẹp dù chẳng biết gì. Định danh session là ví dụ cực đoan: trên tập huấn luyện nó giải thích nhãn hoàn hảo, ngoài tập đó nó vô dụng.

Minh xóa `information_gain`, thay bằng năm mục: định nghĩa đại lượng, không gian mẫu, bộ ước lượng, đơn vị đích và trạng thái đã đo hay chưa. Những dòng chưa nối, đến muộn hay mâu thuẫn không được âm thầm biến thành âm tính; Phương giữ nguồn gốc nhãn, Nam giữ mốc sẵn sàng.

### Hai trên sáu mươi hai

Trước giờ nghỉ, Huy kéo lại con số cả nhóm đã thuộc. “Hai trên sáu mươi hai. Máy nguồn của svc-report có entropy cao hay thấp?”

“Hôm qua em đã sửa mẫu số rồi,” Minh nói. “Sáu mươi hai lần có cả S1 lẫn những lần sau nó. Đứng ở mốc S1 chỉ có 47 lần: 46 từ rpt-sched-01, một từ WS-0417 là lần 9/4.” Cậu ngập ngừng rồi đoán tiếp: “Còn entropy thì cao. WS-0417 lạ thì bất định phải lớn.”

$$
\begin{aligned}
H&=-\Big(\tfrac{46}{47}\log_2\tfrac{46}{47}+\tfrac{1}{47}\log_2\tfrac{1}{47}\Big)\\
&\approx 0{,}149\ \text{bit}
\end{aligned}
$$

Trần của một biến hai giá trị là 1 bit. Thấp. Cái sai này có ích: entropy là bất định *trung bình* của cả phân phối; phân phối dồn gần hết về một máy nên trung bình rất ít bất ngờ. Cái “lạ” nằm ở **tự thông tin** của một lần quan sát, $-\log_2 p(x)$. Một lần từ WS-0417 là $\log_2 47\approx 5{,}55$ bit, một lần từ rpt-sched-01 chỉ khoảng 0,03 bit.

“Đêm thứ Hai ta đã thấy cùng một lần đăng nhập đổi số theo tập tham chiếu,” Nam nói, rồi chạy script thứ ba trên cả 62 lần để so. Entropy ra 0,206 bit và tự thông tin còn $\log_2 31\approx 4{,}95$ bit, vì S1 tự làm loãng mình; bỏ riêng S1 thì thành 5,93 bit, nhưng tập ấy vẫn chứa những lần đến sau. Minh giữ 5,55.

“Vậy là 5,55 bit thông tin về sự cố?” Minh hỏi.

“Về sự cố thì chưa có bit nào,” Phương nói. Muốn tính $I(\text{máy nguồn};\ \text{sự cố})$ phải có cột nhãn. Lần 9/4 có phiếu; S1 chưa ai kết luận, và cuộc điều tra đang chờ đúng câu trả lời của chủ tác vụ. Bảng đồng thời không dựng được khi cả lịch sử mới có một trường hợp được xác nhận trạng thái. Độ hiếm nói rằng S1 khác thói quen của svc-report. Nó không tách được H1, việc hợp lệ chạy qua tác vụ đặt sẵn, với H3, máy trong bị chiếm: cả hai đều sinh ra đúng một lần đăng nhập hiếm từ WS-0417. Lần 9/4 có phiếu là tiền lệ chạy lại hợp lệ từ máy đó, chưa phải tiền lệ của đường tác vụ.

Minh ghi vào sổ vụ: “độ hiếm: có; thông tin về nhãn: chưa đo được”.

## KL: khác nhau theo hướng nào, trên miền nào?

Nam đưa câu hỏi khác: tuần này phân phối có khác tuần trước không? Nhóm chưa cắt được hai cửa sổ thật, nên tập trên số tự đặt. KL, viết tắt của Kullback–Leibler divergence, lấy trung bình log của tỷ số hai xác suất, với trọng số theo phân phối đứng trước. Với hai phân phối P và Q trên cùng miền giá trị:

$$
\mathrm{KL}(P\Vert Q)=\sum_xP(x)\log\frac{P(x)}{Q(x)}.
$$

KL không đối xứng. Script thứ hai lấy $p$ ở trên, $q=(0{,}4;\ 0{,}3;\ 0{,}2;\ 0{,}1)$ và log cơ số 2: $\mathrm{KL}(p\Vert q)\approx 0{,}0507$ bit còn $\mathrm{KL}(q\Vert p)\approx 0{,}0536$ bit. Chênh lệch ở đây nhỏ, nhưng khi một phân phối gần như không có mặt ở nơi phân phối kia dày đặc thì hai chiều có thể cách nhau rất xa. Nếu P dương ở nơi Q bằng 0, giá trị là vô hạn. Muốn hỏi “tuần này đặt khối lượng ở đâu mà tuần trước không có”, hãy tính KL(tuần này ∥ tuần trước). Nam đặt 100 dòng mỗi tuần vào ba loại nguồn: tuần trước 90, 10, 0; tuần này 80, 10, 10. Loại thứ ba làm KL vô hạn. Cộng thêm 1 vào mọi ô ở cả hai tuần thì được 0,24 bit; cộng 0,01 thì được 0,86 bit. Làm trơn không tạo ra quan sát ở chỗ thiếu; nó là một quyết định mô hình hóa phải ghi lại.

Tôi viết lên bảng: tham chiếu nào, hiện tại nào, chiều nào, rồi mới tới con số. Nếu KL đổi sau khi tách các dòng đến muộn hay đổi cách làm trơn, kết luận đúng là kết quả nhạy với giả định, không phải kẻ tấn công đã làm dữ liệu trôi. Một phân phối thay đổi có thể do đợt triển khai mới, đổi cách ghi log, đổi thành phần người dùng hoặc đổi độ phơi nhiễm. “Vậy KL tăng thì em làm gì trước?” Minh hỏi. Nam trả lời: xem hai cửa sổ có cắt cùng một kiểu và đủ dòng không, rồi mới lần xem tuần đó đổi gì trong vận hành.

## P-value không phải xác suất giả thuyết đúng

Minh đưa một kết quả trên số tự đặt: trong 100 session của cửa sổ 1 có 20 session được gán dương, cửa sổ 2 có 10. Giả thuyết không (giả thuyết đem ra thử) là hai tỷ lệ bằng nhau. Khi đó hai nhóm được gộp lại để có tỷ lệ chung 0,15, và coi hiệu hai tỷ lệ phân bố gần chuẩn thì

$$
z=\frac{0{,}20-0{,}10}{\sqrt{0{,}15\times 0{,}85\times(1/100+1/100)}}\approx 1{,}9803.
$$

Script thứ nhất in p-value hai phía 0,047670. Nó cũng in khoảng Wald 95% (hiệu quan sát cộng trừ 1,96 lần sai số chuẩn) cho hiệu cửa sổ 1 trừ cửa sổ 2: từ 0,002 đến 0,198, với giả định hai nhóm độc lập. Sai số chuẩn ở đây không gộp, vì khoảng không giả định hai tỷ lệ bằng nhau như phép kiểm:

$$
\mathrm{SE}=\sqrt{\frac{0{,}2\times 0{,}8}{100}+\frac{0{,}1\times 0{,}9}{100}}=0{,}05
$$

“Vậy bác bỏ giả thuyết không?” Minh hỏi.

“Theo đúng đặc tả đã khai, có thể ghi bác bỏ ở mức 0,05,” tôi đáp. “Nhưng không có nghĩa xác suất giả thuyết không đúng là 4,8%, càng không phải xác suất sự cố. P-value là xác suất thấy một thống kê cực đoan ít nhất như vậy nếu giả thuyết không và quy trình lấy mẫu đúng. Nó cũng không phải cỡ hiệu ứng, và không nói gì về sức chứa của hàng chờ.”

Linh gạch chân chữ đặc tả. “Viết trước khi nhìn số,” cô nói: đang so đại lượng nào, trên đơn vị và quần thể nào, các dòng có độc lập không, ngưỡng ý nghĩa bao nhiêu, thử mấy lần thì dừng. Một trăm session của cùng một người dùng không phải một trăm quan sát độc lập. Và không bác bỏ được cũng không có nghĩa là không có thay đổi.

“Em thử một trăm feature rồi lấy cái có p nhỏ nhất thì sao?” Minh hỏi thật lòng; cậu đã định làm thế.

Nếu một trăm phép kiểm độc lập và mọi giả thuyết không đều đúng, xác suất có ít nhất một phép “có ý nghĩa” ở mức 0,05 là

$$
1-0{,}95^{100}\approx 0{,}994.
$$

Hiệu chỉnh Bonferroni, tức chia mức ý nghĩa cho số phép kiểm, đòi mỗi phép đạt $0{,}05/100=0{,}0005$. Nếu 0,047670 là p nhỏ nhất trong một trăm lần thử, nó không qua. Bonferroni thận trọng, nhất là khi các phép kiểm liên quan nhau, và cái giá là dễ bỏ sót hiệu ứng thật. Lựa chọn hiệu chỉnh nào phải được viết trước khi nhìn dữ liệu.

Khoảng tin cậy cũng cần đọc đúng. Theo cách hiểu tần suất, 95% là tính chất của thủ tục tạo khoảng qua nhiều lần lặp, không phải xác suất tham số nằm trong khoảng vừa thấy. Nếu độc lập hay cách lấy mẫu sai, con số 95% không cứu được kết luận. Khoảng từ 0,002 đến 0,198 nói rằng dữ liệu tương thích với cả một khác biệt gần như không đáng kể lẫn một khác biệt gần hai mươi điểm phần trăm.

## Ngưỡng và người phải gánh hàng chờ

Huy quay lại hai ngưỡng A và B. “Đừng cho tôi bit hay p-value. Cái nào ít đau hơn?”

Gọi $a$ là hành động, Y là kết cục. Chi phí kỳ vọng khi thấy $x$ là

$$
\mathbb{E}[L(a,Y)\mid x]=\sum_yP(Y=y\mid x)L(a,y).
$$

Trong đó $L(a,y)$ là giá phải trả khi làm $a$ mà sự thật là $y$. Ngưỡng là một điểm cắt trên phân bố điểm, chọn theo bảng giá đó và sức người; trung bình, khoảng cách hay p-value không tự đẻ ra nó.

Với hai hành động, cờ hay bỏ qua, và $p$ là xác suất dương đã hiệu chuẩn, cờ tốn $(1-p)C_{FP}$ còn bỏ qua tốn $pC_{FN}$. Nên cờ khi

$$
(1-p)\,C_{FP}<p\,C_{FN}
$$

$$
p>t^*=\frac{C_{FP}}{C_{FP}+C_{FN}}
$$

Giả định chi phí bằng 0 khi quyết định đúng và chi phí không đổi theo từng trường hợp. Chú ý điều kiện “đã hiệu chuẩn”: điểm 0,6 của một mô hình chưa chắc nghĩa là sáu phần mười dương.

Để tính tay được, Minh dựng 1.000 cửa sổ giả định của một ca, chia sáu nhóm điểm, trong đó có 40 cửa sổ dương.

| Điểm | Số cửa sổ | Dương thật | Tỷ lệ dương |
|---:|---:|---:|---:|
| 0,95 | 4 | 4 | 1,00 |
| 0,80 | 10 | 8 | 0,80 |
| 0,60 | 17 | 9 | 0,53 |
| 0,30 | 40 | 8 | 0,20 |
| 0,10 | 120 | 6 | 0,05 |
| 0,02 | 809 | 5 | 0,006 |

Cột tỷ lệ dương cho thấy điểm số chưa khớp xác suất: nhóm 0,30 thật ra chỉ dương 0,20. Huy đặt $C_{FP}=5$ và $C_{FN}=200$, đơn vị tùy ý, rồi bảo quét mọi ngưỡng. Vòng quét trong script thứ hai gọn như sau:

```text
nhóm = [(điểm, số cửa sổ, số dương)]   # sáu hàng ở bảng trên
với mỗi t trong sáu mức điểm:
    cờ     = các nhóm có điểm >= t
    dòng   = tổng số cửa sổ trong cờ
    TP     = tổng số dương trong cờ
    FP     = dòng - TP
    FN     = 40 - TP
    chi_phí = 5*FP + 200*FN
    in t, dòng, TP/dòng, TP/40, chi_phí
```

Chạy xong, nó in:

| Cờ từ điểm | Dòng phải xem | Precision | Recall | Chi phí |
|---:|---:|---:|---:|---:|
| 0,95 | 4 | 1,000 | 0,100 | 7200 |
| 0,80 | 14 | 0,857 | 0,300 | 5610 |
| 0,60 | 31 | 0,677 | 0,525 | 3850 |
| 0,30 | 71 | 0,408 | 0,725 | 2410 |
| 0,10 | 191 | 0,183 | 0,875 | 1780 |
| 0,02 | 1000 | 0,040 | 1,000 | 4800 |

Hai ngưỡng A và B ở đầu buổi chính là hàng 0,60 (31 dòng) và 0,80 (14 dòng). Chi phí thấp nhất lại là 1780, cờ từ điểm 0,10, với 191 dòng. Công thức cho $t^*=5/205\approx 0{,}024$: nhóm có tỷ lệ dương thật 0,05 nằm trên, nên được cờ; nhóm 0,006 nằm dưới. Hai cách khớp nhau vì cùng dùng tỷ lệ dương thật của từng nhóm, không dùng điểm thô.

“Ca của tôi xem được bốn mươi dòng,” Huy nói. Ràng buộc đó loại ngay điểm tối ưu trên giấy. Trong số các ngưỡng còn lại, tốt nhất là 0,60: 31 dòng, chi phí 3850. Trong các chính sách ngưỡng, phần chênh 2070 đơn vị là cái giá của sức chứa; lấp đủ 40 dòng bằng 9 dòng lấy từ nhóm 0,30 thì chi phí kỳ vọng còn khoảng 3526. Ngưỡng lại được chọn và chấm trên cùng 1.000 cửa sổ, nên 1780 là con số lạc quan. Khi giá và số đếm là thật, đó là loại con số nên đưa anh Tuấn lúc xin người, thay vì một biểu đồ precision.

![Hạ ngưỡng thì recall tăng, precision giảm; chi phí thấp nhất ở 0,10 nhưng ca chỉ xem hết được từ 0,60 trở lên.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5525dce5-df89-44a2-a864-03744e495d9b.png)

*Hình 15.2. Precision, recall và chi phí kỳ vọng theo ngưỡng trên 1.000 cửa sổ giả định.*

Linh đổi giá bỏ sót rồi quét lại. Với $C_{FN}$ bằng 20, 50, 200 và 1000, ngưỡng rẻ nhất lần lượt là 0,60; 0,30; 0,10; 0,02. Cùng một mô hình, cùng dữ liệu, bốn ngưỡng khác nhau. Trường hợp 20 còn hòa giữa hai ngưỡng 0,60 và 0,30, và chương trình giữ ngưỡng cao hơn; người vận hành nên biết quy tắc phá hòa ấy. “Con số 200 của tôi là đúng loại giá mà hôm qua ta ghi chờ anh Tuấn,” Huy nói. “Nó chưa có chủ thì A và B chỉ là phân tích độ nhạy.”

### Tỷ lệ nền đổi, precision đổi theo

Minh nhận ra công thức hôm qua:

$$
\text{precision}=\frac{\mathrm{TPR}\,\pi}{\mathrm{TPR}\,\pi+\mathrm{FPR}\,(1-\pi)}
$$

Ở đây $\pi$ là tỷ lệ nền, TPR là recall, FPR là tỷ lệ cửa sổ âm bị cờ nhầm. Lần này cậu dùng nó để hỏi ngưỡng sống được bao lâu. Giữ TPR 0,9 và FPR 0,05, cho $\pi$ lần lượt 0,1; 0,01; 0,001, precision là 0,667; 0,154; 0,018. “Vậy bảng chi phí của anh Huy chỉ đúng với 40 trên 1.000,” cậu nói. Đúng: ngưỡng chọn trên bộ đánh giá giàu dương sẽ ngập báo động nhầm khi tỷ lệ nền thật thấp hơn, nên tỷ lệ nền phải nằm trong đặc tả của ngưỡng.

### Ba hành động, và ngày đông nhất

Huy không chỉ có hai nút. Giả sử xem xét tốn cố định 5 và luôn bắt đúng, chặn nhầm tốn 50, bỏ sót tốn 200. Xem xét rẻ hơn bỏ qua khi $200p>5$; chặn rẻ hơn xem xét khi $50(1-p)<5$. Vậy bỏ qua dưới $p=0{,}025$, xem xét từ đó tới 0,9, chặn ở trên. Huy vẽ thành một thước:

```text
p:   0          0,025                  0,9          1
     |  bỏ qua  |       xem xét        |    chặn    |
```

Biên 0,025 khác 0,024 ở trên vì giá xem xét giờ là cố định, không phải giá báo nhầm. Giả định “xem xét luôn đúng” là giả định rộng rãi nhất trong đoạn này; một analyst lúc 3 giờ sáng không đạt được nó.

Sức chứa trung bình cũng lừa người. Một tuần giả định có số dòng mỗi ngày 30, 28, 35, 31, 29, 33 và 164, sức chứa 60 một ngày. Trung bình đúng 50, thoải mái dưới sức chứa. Nhưng ngày cuối để lại 104 dòng tồn. Những dòng tồn đó già đi, và nếu trong số đó có một trường hợp dương thì giá bỏ sót đã bắt đầu chạy dù hệ thống đã “cờ” nó.

Huy gõ bút vào thước ba hành động. “Vụ 22/4 cũng đang đứng đúng chỗ này. Chờ, hỏi thêm, hay đưa anh Tuấn quyết một bước mạnh hơn?” Không ai có $p$ đã hiệu chuẩn cho S1, nên không thế được vào biên 0,025 và 0,9. Nhưng khung thì dùng được. Leo thang nhầm kéo người khỏi việc khác và có thể làm chủ máy WS-0417 bị nghi oan. Chờ nhầm, nếu H3 đúng, là để một máy đang bị chiếm làm việc thêm vài ngày, trong khi phạm vi 2,1 MB vẫn chưa ai biết. Mỗi ô cần một người định giá; p-value không điền được ô nào. Linh kẻ lên bảng trắng hai cột, leo thang nhầm và chờ nhầm, để trống phần giá.

Bảng A/B của Huy được ghi lại tiêu đề: giả định tổn thất, độ nhạy khối lượng việc, chủ sở hữu, đường quay lui và phần cần định nghĩa. Nam hỏi thêm: ai được đổi ngưỡng lúc nửa đêm khi hàng chờ nổ? Huy đáp trưởng ca, có ghi lại. Linh phản đối: đổi ngưỡng tay làm hỏng mọi phép đo sau đó nếu không ghi phiên bản. Họ chốt rằng ngưỡng là cấu hình có phiên bản, không phải một thanh trượt trên dashboard.

## Một gradient nhỏ không biến dữ liệu xấu thành mục tiêu đúng

“Thay vì em cộng ba cột bằng tay, để mô hình tự học trọng số được không?” Minh hỏi. Được, nhưng trước hết phải xem nó học bằng cách nào. Tôi viết một hàm mất mát một biến. Gradient là đạo hàm của nó theo tham số $w$; $\eta$ là tốc độ học, tức cỡ bước:

$$
L(w)=\frac12(w-y)^2,\qquad \frac{\partial L}{\partial w}=w-y
$$

$$
w'=w-\eta\,(w-y)
$$

Cho $w=0$, $y=1$, $\eta=0{,}1$: gradient là −1 và $w$ thành 0,1. Minh kiểm bằng sai phân hữu hạn, nhích $w$ một đoạn $\epsilon$ hai phía rồi đo độ dốc:

$$
\frac{L(w+\epsilon)-L(w-\epsilon)}{2\epsilon}\approx\frac{\partial L}{\partial w}.
$$

Với $\epsilon=0{,}01$: $L(0{,}01)=0{,}49005$, $L(-0{,}01)=0{,}51005$, hiệu chia 0,02 đúng bằng −1.

Script thứ nhất làm thêm một bước logistic. Điểm số $z=wx+c$ được nén bởi $\sigma(z)=1/(1+e^{-z})$ thành xác suất $\hat p$; mất mát cross-entropy là

$$
\ell=-\big[y\ln \hat p+(1-y)\ln(1-\hat p)\big],
$$

có đạo hàm theo $w$ là $(\hat p-y)x$, theo hệ số chặn $c$ là $\hat p-y$. Với $x=2$, $y=1$, $w=c=0$: $\hat p=0{,}5$, mất mát 0,69314718056, hai gradient là −1 và −0,5; sau một bước $\eta=0{,}1$ thì $w=0{,}1$, $c=0{,}05$, $\hat p=0{,}562176500886$. Minh kiểm tay: $z=0{,}1\times2+0{,}05=0{,}25$, $\sigma(0{,}25)\approx0{,}5622$. Khớp. Một bước trên một điểm thì chưa phải huấn luyện.

Linh hỏi: “Nếu $y$ đến sau mốc cắt, hoặc chỉ có ở những session đã từng bị báo động, thì gradient đang tối ưu cái gì?”

Đạo hàm có thể hoàn toàn chính xác với một mục tiêu sai; bộ tối ưu có thể hội tụ đẹp vào một mục tiêu đã rò rỉ. Nếu chỉ session bị báo động mới được điều tra và gán nhãn, mô hình học lại thói quen của luật cũ: nơi luật không nhìn tới sẽ mãi mang nhãn trống, rồi bị coi là âm. Nên việc đầu tiên trước khi huấn luyện là hỏi nhãn từ đâu ra và đến lúc nào.

## Quyết định bị giới hạn, không bị ép buộc

Cuối buổi, Minh gửi lại báo cáo. Không còn một cột điểm thông tin đứng một mình:

| Mục | Người giữ |
|---|---|
| Ngữ cảnh phụ thuộc và dòng dõi feature | Minh |
| Đặc tả phép kiểm và độ bất định | Linh |
| Chạy lại và độ sẵn sàng tại mốc cắt | Nam |
| Trạng thái nhãn và thực thể | Phương |
| Giả định tổn thất và khối lượng việc | Huy |

AEGIS giữ A và B như bảng độ nhạy trong báo cáo chỉ để đọc: chưa chọn ngưỡng, chưa phát cảnh báo, chưa cách ly, chưa đưa mô hình nào vào dùng. Tôi giữ việc tổng hợp. Bảng tổn thất leo thang cho vụ 22/4 đi kèm báo cáo, ghi rõ ô nào còn trống, chờ anh Tuấn đọc.

Phương còn một mục đến hạn. Tên miền của S2 được thêm vào rule DNS tối 29/4 với hạn hai tuần, tức tới đúng hôm nay. “Hết hạn không làm nó đúng hơn hay sai đi,” cô nói. Cô ghi việc đứng tên mình: gỡ mục ấy, hoặc xin gia hạn qua phiếu thay đổi, kèm nguồn và hạn mới. Lúc tan họp việc này chưa làm, và AEGIS không tự gỡ gì.

Rời phòng, tôi nhìn dòng định nghĩa thông tin còn ghi “chưa đo trên dữ liệu vận hành”. Bước tiếp theo có thể là học có giám sát, và câu đầu tiên của nó vẫn là câu Linh vừa hỏi: nhãn lấy từ đâu.
