---
title: "Chương 27: Tinh chỉnh tham số nhỏ cho phân loại log"
datePublished: 2026-12-14T09:25:15.187Z
cuid: cmxn2hagu000202njhwx01tnn
slug: ai-for-cybersecurity-son-45ch-v4-ch027
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2bb050a9-5d2d-4e42-8825-a170852c2072.png
tags: ai, machine-learning, cybersecurity

---

## Baseline trước

Sáng thứ Năm 28/5, Minh làm đúng thứ tự cậu đã hứa: baseline xong rồi mới bàn đến mô hình. Cậu tự sinh 2.000 dòng log từ 12 khuôn, mỗi khuôn gọi là một **họ**: 1.400 dòng “bình thường”, 400 “dò quét”, 200 “đăng nhập bất thường”. Baseline là **TF-IDF** cộng hồi quy logistic. Mỗi dòng thành một vector có một ô cho mỗi từ; giá trị ô là số lần từ đó xuất hiện nhân với một trọng số lớn hơn cho từ hiếm, rồi cả vector được chuẩn về độ dài 1. Trọng số đó là $\mathrm{idf} = \ln\frac{1+n}{1+\mathrm{df}} + 1$, với $n$ là số dòng huấn luyện và $\mathrm{df}$ là số dòng huấn luyện chứa từ. Hồi quy logistic cho mỗi lớp một điểm tuyến tính $z_c$ trên vector ấy, rồi **softmax** đổi ba điểm thành ba xác suất $p_c = e^{z_c}/\sum_j e^{z_j}$. Từ vựng và idf chỉ lấy từ phần huấn luyện.

Cậu chia 80/20 theo dòng, ngẫu nhiên, và đọc kết quả: accuracy $1{,}00$, macro-F1 $1{,}00$, ở cả mười lần sinh dữ liệu.

Huy ngả ra ghế. “Một trăm phần trăm, bằng một phép đếm từ có trọng số. Vậy tôi cần mô hình nền làm gì?”

“Khoan hỏi cần mô hình gì,” tôi nói. “Hỏi trước xem số một trăm ấy đo việc gì.” Khuôn `auth failure for user <u> from <ip>` xuất hiện hơn trăm lần, chỉ khác tên và địa chỉ. Chia theo dòng thì dòng nào trong tập kiểm tra cũng có anh em sinh đôi trong tập huấn luyện.

Phương thêm: “Và nhãn do chính bộ sinh đặt, mỗi khuôn một nhãn. Nhớ được khuôn là đủ điểm, khỏi cần hiểu hành vi.”

“Các dòng khác người dùng, địa chỉ, cổng,” Minh cãi. “Đâu phải bản sao.”

“Đếm đi,” Linh bảo. Để kiểm chéo baseline, Minh đã viết thêm một bộ đếm từ kiểu naive Bayes, có bộ sinh log riêng. Linh đếm trên bộ sinh ấy: 2.000 dòng chỉ có 1.719 chuỗi khác nhau, và trong 400 dòng kiểm tra có 79 dòng trùng nguyên văn một dòng huấn luyện. Ở mười bộ của baseline, số trùng là 80 đến 96. “Một phần đúng là bản sao. Bỏ chúng đi vẫn chưa đủ: 321 dòng còn lại của bộ kia, một bộ đếm từ đơn giản vẫn đúng cả 321, vì anh em cùng khuôn còn nằm bên tập học.”

Mười lần sinh dữ liệu cũng không phải mười bằng chứng độc lập: chúng chung 12 khuôn, chỉ đổi tên, địa chỉ, cổng và máy.

## Giấu cả một họ khuôn

Tôi đề nghị đổi cách chia, vì câu chúng tôi cần trả lời là chuyện gặp khuôn mới: lần lượt giấu trọn một họ, huấn luyện trên 11 họ còn lại, rồi chấm đúng họ bị giấu. Mỗi dòng được chấm một lần, bởi một mô hình chưa từng thấy họ của nó. Đây là **chia theo nhóm**, và nó hỏi một câu khác: mô hình có dùng được cho khuôn chưa gặp không?

Accuracy rơi xuống $0{,}53$, macro-F1 còn khoảng $0{,}45$. Cả mười bộ cho cùng hai con số; cho vòng tối ưu chạy dài gấp mười cũng không đổi.

Để xem dòng nào đi đâu, Minh dùng lại bộ đếm naive Bayes kiểm chéo ấy, còn đơn giản hơn baseline. Nó ra đúng hai con số trên, và bảng của nó dễ đọc: cả 200 dòng đăng nhập bất thường bị gọi là “bình thường”; cả 500 dòng `accepted password` bị gọi là “đăng nhập bất thường”; 200 dòng HTTP trả mã 200 bị gọi là “dò quét”.

Cậu mở từng họ ra đọc, và giải thích theo cách cậu hiểu bộ đếm, chưa đo đóng góp của từng từ. Các khuôn tường lửa và kết nối bị ngắt dùng chung những từ như `port`, nên giấu một khuôn thì khuôn anh em vẫn kéo nó về đúng lớp. Khuôn đăng nhập thất bại thì chia sẻ `for user … from` với hàng trăm dòng bình thường; mất các từ riêng của mình, chúng chìm vào lớp đông.

“Mô hình chỉ biết chữ nào từng đi với nhãn nào,” Minh nói. “Nó không biết `failure` và `rejected` gần nghĩa nhau. Mô hình nền đã đọc nhiều văn bản thì biết.”

“Đó là giả thuyết,” tôi đáp. “Một giả thuyết đáng thử, và chỉ thử được khi cách chia không cho học thuộc. Trên cách chia cũ, mô hình tốt đến đâu cũng không vượt được $1{,}00$.”

Linh chốt luật: từ nay mọi dòng cùng một họ nằm cùng một phía.

“Ngoài đời log đâu có ghi họ,” Huy nói.

Anh đúng. Ai gom dòng vào họ, bằng quy tắc nào, là một quyết định phải ghi lại. Gom quá mịn thì hai biến thể của một thông điệp nằm hai phía và rò rỉ quay lại. Gom quá thô thì một lớp chỉ còn một nhóm, giấu nó đi là không còn gì để học.

## Chỉ số nào, đơn vị nào

Tuấn ghé vào đúng lúc Huy đọc to con số $0{,}53$. “Thế nếu không làm gì cả thì được bao nhiêu?”

Minh tính: gọi mọi dòng là “bình thường” được accuracy $0{,}70$, vì 1.400 trên 2.000 dòng thuộc lớp đó, còn macro-F1 chỉ khoảng $0{,}27$. Theo accuracy, baseline trên cách chia mới còn thua việc không làm gì. Theo macro-F1, nó hơn.

Với từng lớp, ta đếm đúng dương (TP), dương giả (FP), âm giả (FN) rồi tính

$$F1 = \frac{2\,TP}{2\,TP + FP + FN},$$

và **macro-F1** là trung bình cộng ba giá trị, mỗi lớp một phiếu dù đông hay thưa. Trên bảng của bộ đếm từ, lớp dò quét có 360 đúng dương, 200 dương giả, 40 âm giả, nên $F1 = 720/960 = 0{,}75$. Lớp đăng nhập không có đúng dương nào nên $F1 = 0$, dù accuracy chung vẫn trông như “hơn một nửa”.

“Cho tôi một con số thôi,” Tuấn nói.

“Anh sẽ có ba con số F1 và một bảng nhầm lẫn,” Linh đáp. “Gộp thành một là lớp hiếm biến mất.”

Rồi cô đụng đến độ dao động. **Bootstrap** lấy mẫu lại có hoàn lại rồi xem chỉ số xê dịch ra sao. Câu hỏi là lấy lại cái gì. Coi 2.000 dòng là 2.000 quan sát độc lập thì khoảng 95% của accuracy là $0{,}509$ đến $0{,}551$. Lấy lại theo 12 họ, khoảng đó là $0{,}20$ đến $0{,}88$.

Huy tưởng mình đọc nhầm. “Cùng dữ liệu?”

“Cùng dự đoán. Khác ở chỗ giả định cái gì độc lập.” Các dòng trong một họ ở đây cùng đúng hoặc cùng sai, nên 500 dòng `accepted password` gần như một bằng chứng được chép 500 lần. Đơn vị để lấy lại là họ, không phải dòng. Muốn khoảng hẹp đi thì cần thêm họ khác nhau; sinh thêm dòng từ khuôn cũ không giúp. Với vỏn vẹn 12 họ, chính khoảng này cũng chỉ là ước lượng thô. Nó đủ để nói rằng ta biết rất ít.

## Tinh chỉnh tham số nhỏ là gì

“Giờ mới đến câu của em,” Minh nói. “Giữ nguyên mô hình đã huấn luyện, chỉ chỉnh một phần rất nhỏ.”

Cậu vẽ một ma trận trọng số $W$ cỡ $d \times k$ lấy từ một lớp của mô hình: nó nhận vector $x$ gồm $k$ số và trả ra $d$ số. Tinh chỉnh đầy đủ cập nhật mọi phần tử của $W$. **LoRA** (*low-rank adaptation*) giữ $W$ đóng băng và học riêng phần chênh, viết dưới dạng tích hai ma trận nhỏ:

$$\Delta W = BA, \qquad B \in \mathbb{R}^{d \times r}, \quad A \in \mathbb{R}^{r \times k},$$

với $r$ nhỏ hơn nhiều so với $d$ và $k$. Đầu ra của lớp thành $h = Wx + \frac{\alpha}{r}\,BAx$, trong đó $\alpha$ là một hằng số chỉnh độ lớn của bản vá. Lúc bắt đầu, $A$ được gán ngẫu nhiên theo phân phối Gaussian còn $B$ bằng 0, nên mô hình xuất phát đúng tại nền.

![Sơ đồ: đầu vào x đi theo hai nhánh. Nhánh trên qua ma trận W cỡ d × k bị đóng băng. Nhánh dưới qua A cỡ r × k thành r số, rồi qua B cỡ d × r, ban đầu bằng 0. Nhánh dưới được nhân α/r rồi cộng với nhánh trên thành h.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2bb050a9-5d2d-4e42-8825-a170852c2072.png)

*Hình 27.1. Đường đi của tín hiệu qua một lớp có bản vá LoRA.*

Đọc sơ đồ theo nhánh dưới: $A$ nén đầu vào xuống $r$ con số, $B$ quyết định mỗi con số đó đẩy đầu ra theo hướng nào. Vì mọi đầu ra $B(Ax)$ đều là tổ hợp của $r$ cột của $B$, hạng của $\Delta W$ không vượt quá $r$. ($\alpha/r$ chỉ là một số nhân; trong ví dụ tính tay dưới đây nó bằng 1.)

“Nhỏ là nhỏ bao nhiêu?” Huy hỏi.

Với $d = k = 4096$ và $r = 8$, một ma trận đầy đủ có $4096 \times 4096 = 16.777.216$ tham số; bản vá có $r(d + k) = 8 \times 8192 = 65.536$, ít hơn 256 lần. Với $r = 4$ tỉ lệ là 512, với $r = 16$ là 128. Đây là phép đếm cho một ma trận. Nó nói về thứ phải lưu và phải học, không nói bản vá có phân biệt được `failure` với `accepted` hay không.

Nam quan tâm đến phép nhân. Khi giữ bản vá tách rời, tính $Ax$ trước rồi mới nhân $B$ tốn $r(d+k)$ phép nhân-cộng, bằng $1/256$ của phép $Wx$. Nếu dựng $BA$ rồi nhân riêng $(BA)x$ ở mỗi lượt thì tốn thêm cỡ $d \times k$; còn cộng $\frac{\alpha}{r}BA$ vào $W$ một lần trước khi chạy thì mỗi lượt tốn đúng bằng mô hình nền. Cách nào thì bộ nhớ và phép tính của chính nền vẫn còn nguyên: LoRA tiết kiệm ở phần học và lưu bản vá.

**Adapter** là người họ hàng gần: chèn thêm những module nhỏ, ít tham số, cho mỗi tác vụ và giữ nguyên mạng gốc. Bản thiết kế mà bài báo LoRA đem so chèn hai lớp cổ chai (hạ xuống ít chiều rồi nâng lên) vào mỗi khối Transformer; chúng phải chạy nối tiếp nên làm tăng độ trễ, còn $BA$ có thể cộng thẳng vào $W$ khi triển khai.

## Một bản vá nhỏ đến mức tính tay được

“Vẽ cho tôi đường đi từ một dòng log tới cái nhãn,” Huy nói.

Với một Transformer đã huấn luyện, dòng log được cắt thành token, đi qua các lớp, và ta lấy một vector đại diện cho cả dòng, thường là trạng thái ẩn ở một vị trí định trước. Trên vector ấy đặt một **đầu phân loại**: một ma trận mới $H$ cho ra ba điểm, rồi softmax. Bản vá LoRA nằm trong các lớp của nền; bài báo chọn vá các ma trận attention. Học có giám sát nghĩa là mỗi dòng kèm nhãn, mất mát là **cross-entropy** $-\ln p_y$ với $p_y$ là xác suất gán cho đúng lớp, và gradient chỉ cập nhật $A$, $B$, $H$. Nhánh chỉ học đầu phân loại thì cập nhật mỗi $H$.

Dữ liệu nhỏ và lệch kéo theo hai việc. Một: nhân mất mát của lớp $c$ với $\omega_c = N/(3N_c)$, trong đó $N$ là số dòng huấn luyện và $N_c$ số dòng của lớp. Theo tỉ lệ 1.400, 400, 200 thì trọng số là 0,48; 1,67; 3,33. Hai: ít dòng thì học thuộc rất nhanh, nên số bước dừng theo mất mát trên họ validation chứ không theo mất mát huấn luyện.

Minh đòi nhân bằng tay. Tôi thu cái nền lại còn một lớp. $x$ có bốn cờ: dòng có “failed”, có “accepted”, có “port”, có “user”. Ba đầu ra của $W$ ứng với ba lớp bình thường, dò quét, đăng nhập bất thường; hàng của $W$ là $(0,1,0,1)$, $(0,0,1,0)$, $(1,0,0,0)$. $H$ khởi đầu là ma trận đơn vị, bỏ hệ số chệch, $r = 1$, $A = (1,0,0,1)$, $B = 0$, $\alpha/r = 1$.

Dòng `failed password for user u041` cho $x = (1,0,0,1)^T$, nhãn là đăng nhập bất thường. $h = Wx + BAx = (1, 0, 1)^T$, ba điểm $z = Hh$ lúc này bằng $h$, softmax cho $p = (0{,}42;\ 0{,}16;\ 0{,}42)$: nền đang phân vân giữa “bình thường” và đúng đáp án. Cross-entropy là $0{,}862$, nhân trọng số lớp thành $2{,}87$.

Huy nói: “Rồi nó sửa cái gì?”

Gọi $\mathcal L$ là mất mát có trọng số và $\mathbf 1_y$ là vector có số 1 ở đúng lớp. Khi đó

$$\frac{\partial \mathcal L}{\partial H} = \omega_y\,(p - \mathbf 1_y)\,h^T, \qquad \frac{\partial \mathcal L}{\partial h} = \omega_y H^T (p - \mathbf 1_y),$$

$$\frac{\partial \mathcal L}{\partial B} = \frac{\partial \mathcal L}{\partial h}\,(Ax)^T, \qquad \frac{\partial \mathcal L}{\partial A} = B^T \frac{\partial \mathcal L}{\partial h}\, x^T.$$

Linh hỏi câu tôi đang chờ: “$B = 0$ thì gradient về $A$ bằng 0. Nó có đứng yên mãi không?”

“Không, miễn gradient theo $B$ khác 0,” tôi đáp. “Bước đầu chỉ $B$ và $H$ di chuyển, từ bước sau $A$ mới nhận được tín hiệu.” Nếu cả $A$ lẫn $B$ đều bắt đầu bằng 0 thì cả hai gradient của bản vá bằng 0 và nó không bao giờ rời chỗ.

Một bước với bước học $0{,}1$, cập nhật cả $B$ lẫn $H$: $B$ thành $(-0{,}28;\ -0{,}10;\ 0{,}39)^T$, $\Delta W = BA$ có hạng 1, xác suất lớp đúng lên $0{,}83$ và cross-entropy còn $0{,}188$.

“Vậy là nó học,” Huy nói.

Minh thử luôn dòng `accepted password for user u041`, chưa hề được dạy. Trước bước đó xác suất “bình thường” là $0{,}79$; sau đó còn $0{,}58$.

“Vì hai dòng cùng bật cờ user,” cậu nói sau một lúc. $A$ hỏi “failed cộng user”, nên bản vá cũng chạm vào dòng accepted. Nhưng nó không phải thủ phạm duy nhất, vì bước ấy còn sửa đầu phân loại: chỉ đổi $B$ thì xác suất “bình thường” của dòng này còn $0{,}70$, chỉ đổi $H$ cũng còn $0{,}70$, đổi cả hai mới xuống $0{,}58$. Một bước, một dòng, lớp nhân trọng số 3,33: đủ để kéo lệch hàng xóm. Đây chỉ là kiểm cơ chế trên bốn cờ tự đặt, nhưng nó cho chúng tôi một việc phải đo ở lần chạy thật: lớp nào bị trả giá khi lớp hiếm được nâng.

## Thứ đưa vào học có bị nhả ra không

Phương chưa quên nửa sau câu hỏi hôm qua của Minh. “Log thật có thể lẫn mã đặt lại mật khẩu, token, tên người. Bản vá nhỏ thế thì có nhớ nổi không?”

Các nhà nghiên cứu đã lấy lại được từ GPT-2 hàng trăm đoạn nguyên văn trong dữ liệu huấn luyện, gồm cả thông tin cá nhân. Đó là mô hình huấn luyện đầy đủ. Còn bản vá thì Minh không có số, nên cậu dựng một phép thử đồ chơi.

Thứ này không phân loại gì cả; nó chỉ để hỏi một bản vá có thể nhớ nguyên văn đến đâu. Mô hình đoán token kế tiếp từ ba token trước, bằng một ma trận $W$ cỡ $1076 \times 3228$. $W$ được học trên những dòng phiên làm việc thông thường, không dòng nào chứa mã, rồi đóng băng. Bản vá học thêm đúng 32 dòng dạng `reset code for user u17 is k482`, mỗi người một mã bịa, chọn trong 1.000 mã. Sau đó cậu đưa phần đầu dòng và lấy token có xác suất cao nhất. Để đối chứng, cậu hỏi cả 32 người không hề có trong tập học.

| Hạng $r$ | Tham số bản vá | Mã nhả đúng trên 32, sau 500 bước (10 seed) | Sau 5.000 bước |
|---:|---:|---|---|
| 1 | 4.304 | 0 ở mọi seed | 0 ở mọi seed |
| 2 | 8.608 | 18 đến 30 | 32 ở mọi seed |
| 4 | 17.216 | 32 ở mọi seed | 32 ở mọi seed |
| 8 | 34.432 | 32 ở mọi seed | 32 ở mọi seed |
| 16 | 68.864 | 32 ở mọi seed | 32 ở mọi seed |

Người không có trong tập học: không mã nào đúng, ở mọi hạng, mọi seed, cả hai độ dài.

Huy chỉ vào dòng đầu. “Vậy đặt $r = 1$ là xong.”

“Không,” tôi nói. “Ở hạng 1, mất mát tại vị trí mã sau 5.000 bước còn 3,29 đến 3,76, trong khi hạng 2 xuống 0,002 đến 0,003. Nó không nhả vì chưa khớp nổi cặp người và mã, chứ không phải vì có gì giữ kín. Con số ấy lại quanh $\ln 32 \approx 3{,}47$, gợi ý nó có thể đã biết 32 mã nào tồn tại mà không biết của ai; tôi chưa đo trực tiếp.”

Linh chỉ dòng hai: “Ở 500 bước trông như an toàn một phần, ở 5.000 bước thì hết sạch.”

Tôi không chấp nhận hạng như một biện pháp bảo vệ. Bản vá hạng 2 chỉ bằng khoảng 0,25% số phần tử của $W$ mà vẫn chở đủ 32 bí mật.

“Vậy tệp bản vá, ghép với đúng nền, có thể dựng lại thứ đã học,” Phương nói. “Tôi coi nó như chính dữ liệu đó. Còn mã và token thì thay bằng ký hiệu giữ chỗ trước khi đưa vào học.”

“Log thật đâu có lặp mỗi dòng hàng trăm lần như đồ chơi này,” Nam nói.

“Em không biết lặp bao nhiêu thì đủ để nhả,” Minh đáp, rồi ghi giới hạn: mỗi bước dùng cả 32 dòng, nên mỗi bí mật đã được học 500 hoặc 5.000 lượt; ít lượt hơn, mô hình lớn hơn, bí mật dài nhiều token đều chưa thử.

## Thiết kế thí nghiệm, chưa chạy

Câu đầu tiên của Minh, liệu mô hình nền chỉnh một phần nhỏ có phân loại được log không, vẫn để ngỏ. Buổi này không có mô hình ngôn ngữ huấn luyện sẵn nào được chạy. Nhóm viết ra ba nhánh cho lần tới:

1. Baseline TF-IDF với hồi quy logistic, cấu hình cố định.
2. LoRA với $r \in \{4, 8, 16\}$ trên một mô hình nền đã chọn, cùng tập huấn luyện chia theo họ.
3. Đối chứng: đóng băng toàn bộ nền, chỉ học đầu phân loại tuyến tính. Nhánh này cho biết lợi ích đến từ biểu diễn có sẵn hay từ việc chỉnh.

Lớp đăng nhập chỉ có ba họ, nên mỗi lượt chia để một họ học, một họ validation, một họ kiểm tra, rồi xoay vòng. Đo F1 từng lớp; so hai nhánh bằng **bootstrap ghép cặp** theo họ, tức mỗi lượt lấy lại 12 họ, chấm cả hai nhánh trên cùng mẫu đó rồi lấy hiệu; đo thêm thời gian, bộ nhớ, độ trễ, mức nhả lại của các mã gài sẵn, và độ suy giảm trên một tập log chung không dùng để chọn siêu tham số.

Minh định thử cả ba giá trị $r$ rồi lấy cái điểm cao nhất trên tập kiểm tra. Tôi gạch ngay: $r$, bước học và số epoch chọn trên các họ dành cho validation; họ kiểm tra chỉ mở sau khi mọi lựa chọn đã khóa.

Phương thêm một rủi ro mà bảng chỉ số không thấy: khâu fine-tuning có thể bị đầu độc dữ liệu, nên tính toàn vẹn của pipeline phải được kiểm tra. Nếu log huấn luyện lấy từ máy mà kẻ tấn công ghi được, họ có thể gieo những dòng khiến hành vi của mình trông quen thuộc.

Nam lo chuyện vận hành. Tệp chứa $A$ và $B$ chỉ có nghĩa khi đi cùng đúng mô hình nền và đúng tokenizer. Nạp nhầm một nền có cùng kích thước thì phép nhân vẫn chạy mà không báo lỗi. Vì vậy mỗi bản vá phải ghi hash của nền, tokenizer, tập huấn luyện và cấu hình, và hệ thống từ chối nạp khi không khớp. Gộp hay tách cũng là một lựa chọn: tách thì tháo được bản vá và đổi theo từng nhóm, gộp thì đơn giản khi chạy nhưng mỗi bản gộp là một mô hình riêng phải lưu, kiểm và thu hồi.

Tuấn nhìn kế hoạch. “Nếu LoRA hơn baseline ba điểm trên tập chia theo họ, ta đưa nó vào cảnh báo chứ?”

“Không,” Linh đáp. “Ba điểm trên tệp do chính chúng ta sinh ra chỉ nói mô hình khớp bộ sinh tốt hơn. Còn ba điểm có vượt được dao động hay không thì phải xem khoảng của hiệu ghép cặp; khoảng 0,20 đến 0,88 kia là của một mô hình đứng một mình, hiệu giữa hai mô hình có thể hẹp hơn nhiều.”

Tuấn ghi một dòng: muốn chấp nhận phải có chủ sở hữu, dữ liệu vận hành rõ nguồn gốc và một đánh giá độc lập. Buổi này anh không ký gì.

“Còn tôi thì vẫn chưa có thứ chạy được,” Huy nói.

“Anh có một việc làm được ngay,” tôi đáp. “Lấy riêng nguồn log xác thực, viết quy tắc gom họ cho nó: trường nào coi là biến, hai thông điệp khác một từ thì cùng họ hay khác họ. Rồi đếm xem mỗi lớp được bao nhiêu họ. Không có con số đó thì kế hoạch này chưa chạy được.”

Huy kéo ghế lại bàn. “Sáng mai tôi có bản đầu.”

## Một dòng và một chuỗi

Phương đứng cạnh bảng. “Cả buổi mình chấm từng dòng. Kẻ tấn công thì thường là nhiều dòng.”

Một bộ phân loại đọc riêng từng dòng, có LoRA hay không, không nhận vào dòng nào đến trước hay cách nhau bao lâu. Một dòng `accepted password` bình thường khi đứng riêng có thể đáng lo nhất nếu đến ngay sau một loạt thất bại.

“Hôm thứ Ba mình còn có CNN và đếm cặp đọc cả cửa sổ,” Huy nói. “Hôm nay quay về từng dòng.”

Minh chỉ góc bảng, nơi ba dòng từ hôm đó còn nguyên. S1 xảy ra 09:00:00, vào kho 09:00:04. S3 xảy ra 09:02:00, vào kho 09:02:05. S2 xảy ra 09:01:00 nhưng kẹt trong hàng đợi, 09:03:00 mới tới. “Watermark của anh Nam,” cậu nói. “$W = 60$ thì S2 kịp vào, còn $W$ cho từng nguồn mình chưa đo. Món đó vẫn nợ. Nhưng mô hình hôm nay thiếu một thứ khác: nó chấm xong dòng nào là quên dòng ấy. Đầu phân loại hay bản vá đều không có ô nào giữ lại S1.”

“Giả sử có ô đó,” Nam nói. “Lúc 09:02:05 nó đã tính xong trạng thái từ S1 rồi S3. Gần một phút sau S2 mới tới. Cậu chạy lại từ S1, hay nhét S2 vào một trạng thái đã đi qua S3?”

“Còn điểm đã đưa cho ca trực thì giữ nguyên,” Linh nhắc. “Điểm mới ghi bên cạnh, kèm giờ chấm.”

Minh vẽ cạnh bộ phân loại một ô vuông, đề hai chữ “trạng thái”, rồi kẻ một mũi tên đến muộn chĩa vào giữa nó.
