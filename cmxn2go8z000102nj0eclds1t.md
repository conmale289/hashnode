---
title: "Chương 23: Khi dữ liệu trôi — phát hiện thay đổi phân phối"
datePublished: 2026-12-14T09:24:46.373Z
cuid: cmxn2go8z000102nj0eclds1t
slug: ai-for-cybersecurity-son-45ch-v4-ch023
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c8794f25-3557-4105-8cbd-b38e9879f13c.png
tags: ai, machine-learning, cybersecurity

---

Sáng thứ Sáu 22/5, câu của Nam vẫn còn trên bảng, ngay dưới công thức đổi tỷ lệ nền: collector đổi định dạng hay người ta làm việc khác đi, nhãn thì về muộn, làm sao biết thang đo đã trôi.

Minh trả lời luôn: “Em theo dõi đầu vào và điểm của mô hình. Phân phối lệch quá một mức thì báo. Không cần nhãn.”

“Được,” Nam nói. “Tối qua tôi dựng mười hai tuần giả, rồi chép thành hai bản. Hai bản giống hệt nhau tới hết tuần 6. Từ ngày 43 mỗi bản hỏng theo một trong hai cách cậu vừa nghe. Đáp án tôi ghi ra giấy, bỏ vào phong bì này. Cậu chỉ được xem những thứ không cần nhãn.”

“Trước khi mở, tôi đoán một điều,” tôi nói. “Phép đo đầu vào sẽ không lộ cả hai rõ như nhau, và bản kín tiếng mới là bản đáng sợ.”

Luồng của anh mỗi ngày có 2.000 cửa sổ, 1% dương. Mỗi cửa sổ có hai đặc trưng $x_1$, $x_2$; dòng âm phân bố chuẩn quanh $(0;0)$, dòng dương quanh $(3;\,0{,}5)$, độ lệch chuẩn 1. Mô hình là một đường phân biệt tuyến tính khớp một lần trên dữ liệu kiểu cũ rồi **đứng yên**. Nó cho mỗi dòng một xác suất $p$, và dòng nào có $p>0{,}025$ thì bị cờ, đúng vạch của bảng giá mượn hôm qua. Tất cả, từ dữ liệu tới hai kiểu hỏng, là do chúng tôi đặt.

## Đo khoảng cách giữa hai tuần

Nam lấy bốn tuần đầu làm mốc tham chiếu, gọi tắt là “mốc”, rồi Minh so từng tuần sau đó với mốc.

“Bản A trông khác mốc hẳn,” cậu nói sau khi lướt qua các cột số.

“Khác là bao nhiêu?” Linh hỏi. “Ghi ra một số.”

Cô chọn khoảng cách **Kolmogorov–Smirnov** (KS). Gọi $F_{\text{mốc}}(v)$ là tỷ lệ mẫu trong mốc có giá trị không quá $v$, và $F_{\text{tuần}}(v)$ là tỷ lệ tương tự của tuần đang xét. KS là chỗ hai hàm ấy cách nhau xa nhất:

$$
D=\max_v\,\big|F_{\text{mốc}}(v)-F_{\text{tuần}}(v)\big| .
$$

Minh làm tay trên hai mẫu nhỏ có giá trị trùng: mốc $\{1,2,2,3,4\}$, tuần $\{2,3,3,4,5\}$.

| $v$ | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| $F_{\text{mốc}}$ | 0,2 | 0,6 | 0,8 | 1,0 | 1,0 |
| $F_{\text{tuần}}$ | 0,0 | 0,2 | 0,6 | 0,8 | 1,0 |

Chỗ xa nhất là $v=2$, nên $D=0{,}4$. Hai số 2 của mốc phải được đếm cùng một bước; đếm lần lượt từng số sẽ đẻ ra khoảng cách giả ở giữa. “0,4 là to,” Minh nói. Linh bảo cậu trộn mười giá trị lại rồi chia đôi theo mọi cách có thể: 252 cách, trong đó 144 cách cho $D\ge0{,}4$. Với năm mẫu mỗi bên, con số ấy chẳng nói gì.

“Vậy vạch báo phải phụ thuộc cỡ mẫu.” Linh viết ra thành một **kiểm định KS**. Giả thuyết không: hai mẫu rút từ cùng một phân phối liên tục, các quan sát độc lập với nhau. Dưới giả thuyết đó ta biết $D$ dao động tới đâu, và p-value là xác suất có một $D$ ít nhất lớn bằng $D$ đo được. Chọn mức 1% thì vạch là phân vị 99% của $D$. Ở đây mốc có 56.000 dòng, mỗi tuần 14.000. Script rút 10.000 cặp mẫu cỡ đó, chia bốn seed: phân vị 99% nằm trong 0,0149–0,0152, gộp lại là 0,0152. Cậu lấy 0,0152 làm vạch cho từng cột: $x_1$, $x_2$, và điểm $p$.

“Đừng tin chữ 1% quá,” cô dặn. Cửa sổ của cùng một máy hay một tài khoản không độc lập, nên trên log thật dao động lúc yên có thể rộng hơn. Và 18 lần so, mỗi lần 1%, thỉnh thoảng sẽ có một tiếng chuông suông, như hôm bàn p-value.

Cậu đo thêm **PSI** (Population Stability Index) vì bên quản trị rủi ro quen dùng. Chia mốc thành các khoảng, gọi $r_i$ là tỷ lệ mẫu mốc và $c_i$ là tỷ lệ mẫu của tuần trong khoảng $i$:

$$
\mathrm{PSI}=\sum_i (c_i-r_i)\ln\frac{c_i}{r_i} .
$$

Với hai khoảng, từ $(0{,}5;\,0{,}5)$ sang $(0{,}2;\,0{,}8)$, nó bằng $0{,}275+0{,}141=0{,}416$. Nó chính là KL đo cả hai chiều rồi cộng lại, nên vẫn vướng chuyện hôm bàn entropy: một khoảng trống là vô hạn, và đổi cách chia khoảng thì đổi số. Cậu chia mười khoảng theo thập phân vị của mốc và chốt trước khi nhìn tuần mới.

| Tuần 7–12 so với mốc | Bản A | Bản B |
|---|---|---|
| $D$ của $x_1$ | 0,148–0,160 | 0,007–0,013 |
| $D$ của điểm $p$ | 0,106–0,113 | 0,007–0,015 |
| PSI của $x_1$ | 0,43–0,47 | không quá 0,002 |
| Ô KS vượt vạch (3 cột × 6 tuần) | 12/18 | 0/18 |

“Bản A đổi, bản B không,” Minh nói. “Bên B cao nhất là 0,0147 ở tuần 9, vẫn dưới vạch.”

Nam mở phong bì. Bản A là collector: từ ngày 43, 30% số dòng mất $x_1$, và bộ đọc điền số 0 vào chỗ trống. Bản B là người ta làm khác đi: dòng dương chuyển từ quanh $(3;\,0{,}5)$ sang quanh $(0{,}5;\,3)$.

“B đổi?” Minh nhìn lại cột phải. “Kiểu dương đổi hẳn mà KS không thấy?”

## Vì sao bản B gần như vô hình

Linh viết luồng thành hai phần trộn lại: $F=(1-\pi)F_0+\pi F_1$, trong đó $\pi$ là tỷ lệ dương, $F_0$ và $F_1$ là hàm phân phối của riêng dòng âm và dòng dương. Nếu chỉ dòng dương đổi,

$$
F_{\text{mới}}(v)-F_{\text{cũ}}(v)=\pi\,\big(F_{1,\text{mới}}(v)-F_{1,\text{cũ}}(v)\big),
$$

mà hiệu trong ngoặc không bao giờ lớn hơn 1. Vậy khi $\pi=0{,}01$, KS thật của **bất kỳ** cột nào, kể cả điểm số, không thể quá 0,01: thấp hơn vạch 0,0152. Riêng $x_1$ ở đây, con số thật chỉ khoảng 0,008.

“Không phải do em chọn vạch dở,” Minh nói chậm.

“Hạ vạch xuống 0,01 thì sao?” Huy hỏi. Minh dò lại: tuần 5, lúc chưa có gì đổi, đã có $D=0{,}0114$ ở $x_1$. Hạ vạch là báo cả tuần yên.

“Vô hình ở cỡ mẫu này thôi,” Linh nói thêm. Vạch co lại khi mẫu lớn lên. Gộp cả sáu tuần đã đổi thành 84.000 dòng, vạch của $x_1$ xuống 0,0091, mà $D$ đo được là 0,0075, vẫn dưới. Nếu cả mốc lẫn phần đem so đều đủ lớn thì một độ lệch 0,008 rồi cũng lộ, đổi lại ta biết muộn hơn nhiều.

Huy chỉ vào con số duy nhất còn lại trên màn hình: số cờ. Ở bản B, nó đi từ chừng 87–91 một ngày ở tuần 5–6 xuống 70–78 ở tuần 7–12. “Ít cờ hơn. Tôi đọc là ít tấn công hơn.”

“Đó là một cách đọc, và có công thức cho nó,” tôi nói. Nếu **chỉ** tỷ lệ dương đổi, còn từng lớp giữ nguyên, thì tỷ lệ cờ $a$ là một hỗn hợp:

$$
a=\pi'\,\mathrm{TPR}+(1-\pi')\,\mathrm{FPR}
\quad\Longrightarrow\quad
\pi'=\frac{a-\mathrm{FPR}}{\mathrm{TPR}-\mathrm{FPR}} .
$$

TPR và FPR là tỷ lệ cờ trên dòng dương và trên dòng âm, đo trên dữ liệu có nhãn lúc trước. Đây là bản hai lớp của cách Lipton và cộng sự ước lượng khi nhãn chưa có: dùng ma trận nhầm lẫn cũ để giải ngược tỷ lệ lớp mới. Kiểu trôi này người ta gọi là **label shift**, đúng cái giả định nằm dưới công thức sửa xác suất hôm qua.

Minh thay số: TPR 0,897, FPR 0,0348. Tuần 7 của bản B có 78,1 cờ một ngày, tức $a\approx0{,}039$, ra $\pi'\approx0{,}0049$. “Tỷ lệ dương giảm một nửa. Em cắm số này vào công thức sửa, mọi xác suất tụt xuống, cờ còn ít hơn nữa.” Cậu dừng. “Tỷ lệ dương thật trong tuần đó là bao nhiêu?”

“0,0095,” Nam đáp. “Gần như không đổi. Recall của cậu thì từ 0,90 còn 0,23.”

Minh xóa con số vừa định cắm vào. Ước lượng không sai phép tính; nó sai giả định, và tự nó không báo điều đó. Lipton và cộng sự nói rõ từ đầu: không giả định gì về cách phân phối đổi thì bài toán không giải được. Bản A còn lộ, vì cùng phép giải cho ra $\pi'$ **âm**, từ −0,002 đến −0,007. Một tỷ lệ âm là bằng chứng giả định đã vỡ. Bản B cho một số dương, trông hợp lý, và sai.

“Vậy câu trả lời cho anh Nam,” Phương nói, “là đừng tự động sửa xác suất theo số cờ.”

## Cộng dồn từng ngày

Huy chưa bỏ số cờ. “Nó giảm thật. Cái chuông nào nghe được một mức giảm cỡ đó?”

Minh đổi số cờ mỗi ngày thành $z$: lấy số cờ trừ 87,2 rồi chia 8,0, là trung bình và độ lệch chuẩn của bốn tuần mốc. Luật một ngày là báo khi $|z|>3$. Tôi đề nghị thêm một bộ cộng dồn, **CUSUM**. Dạng bảng của nó giữ hai tổng, một cho phía tăng $S^+$ và một cho phía giảm $S^-$, cả hai bắt đầu từ 0:

$$
S^+_t=\max\big(0,\;S^+_{t-1}+z_t-k\big),\qquad
S^-_t=\max\big(0,\;S^-_{t-1}-z_t-k\big),
$$

và báo khi một tổng vượt $h$. Sổ tay thống kê của NIST gợi ý chọn $k$ bằng nửa độ dịch muốn bắt và $h$ quanh 4 đến 5. Ở đây Minh lấy $k=0{,}5$ (nhắm mức dịch một độ lệch chuẩn) và $h=5$.

“$k$ để làm gì?” Huy hỏi. “Cứ cộng hết $z$ vào không được à?” Minh trả lời bằng cách thay số trên bản B:

| Ngày | 43 | 44 | 45 | 46 | 47 | 48 | 49 | 50 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Số cờ | 70 | 83 | 83 | 77 | 71 | 88 | 75 | 78 |
| $z$ | −2,15 | −0,53 | −0,53 | −1,28 | −2,03 | 0,10 | −1,53 | −1,15 |
| $S^-$ | 1,65 | 1,68 | 1,71 | 2,48 | 4,01 | 3,41 | 4,44 | 5,09 |

Ngày 44, $z=-0{,}53$ chỉ đẩy tổng thêm 0,03: phần $k$ ăn gần hết dao động nhỏ. Ngày 48 cao hơn trung bình thì tổng lùi. Đến ngày 50 nó vượt 5. Luật một ngày phải đợi tới ngày 62, còn Page-Hinkley, chạy từ ngày 29, báo ở ngày 54.

Trên hình dưới đây, so đường liền với đường đứt sau vạch chấm ở ngày 43, rồi xem mỗi đường ở đồ thị dưới cắt mức $h=5$ lúc nào.

![Hai đồ thị theo ngày từ 29 đến 84 trên dữ liệu tổng hợp. Trên: số cờ mỗi ngày của bản đổi hành vi (đường liền) và bản collector làm mất x1 (đường đứt); từ ngày 43 cả hai tụt xuống, bản collector tụt sâu hơn, bản đổi hành vi còn lẫn trong dao động cũ. Dưới: tổng CUSUM phía giảm, bản collector vượt ngưỡng 5 gần như ngay, bản đổi hành vi leo chậm và vượt ở khoảng ngày 50.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c8794f25-3557-4105-8cbd-b38e9879f13c.png)

*Hình 23.1. Số cờ mỗi ngày và tổng CUSUM phía giảm cho hai kiểu thay đổi từ ngày 43. Dữ liệu tổng hợp, chạy cục bộ.*

Một lần chạy chưa nói được gì về báo giả. Minh lấy mẫu lại chuỗi số cờ 2.000 lần từ đúng hai tỷ lệ cờ trước và sau của bản B (4,34% và 3,68% số dòng), mỗi lần gồm 28 ngày làm mốc, 14 ngày yên và 14 ngày đã đổi.

| Cách báo | Báo giả trong 14 ngày yên | Bắt được, trong số lần chưa báo giả | Trung vị: ngày thứ mấy |
|---|---:|---:|---:|
| Một ngày, $\lvert z\rvert>3$ | 7,2% | 47,3% | 5 |
| CUSUM, $k=0{,}5$, $h=5$ | 6,7% | 97,9% | 5 |
| Page-Hinkley, $\delta=0{,}5$, $\lambda=5$ | 0,9% | 80,4% | 6 |

Cột thứ hai chỉ tính những lần chuông chưa kêu nhầm trong 14 ngày yên, vì mỗi lần chạy dừng ở tiếng chuông đầu. Với mức giảm nhỏ này, cộng dồn thấy được thứ mà luật một ngày bỏ lỡ hơn nửa số lần. Ba hàng không cùng mức báo giả, nên hàng cuối chưa so ngang được. Trung vị chỉ tính trên những lần bắt được.

**Page-Hinkley** là biến thể của CUSUM không cần biết trước trung bình: nó so mỗi quan sát với trung bình của mọi quan sát tính đến lúc đó. Với $\bar x_t$ là trung bình chạy ấy và $\delta$ là mức lệch được bỏ qua,

$$
m_t=m_{t-1}+(x_t-\bar x_t-\delta),\qquad M_t=\min_{i\le t} m_i,
$$

bắt đầu từ $m_0=0$, báo khi $m_t-M_t>\lambda$. Dạng này canh phía tăng; muốn canh số cờ giảm thì đưa $-z$ vào. Linh cho Minh một chuỗi bé để thấy mặt kia: ba số 0 rồi mười hai số 2, $\delta=0{,}5$, $\lambda=5$.

| $t$ | 3 | 4 | 5 | 6 | 9 | 12 | 15 |
|---|---:|---:|---:|---:|---:|---:|---:|
| $x_t$ | 0 | 2 | 2 | 2 | 2 | 2 | 2 |
| $\bar x_t$ | 0 | 0,5 | 0,8 | 1,0 | 1,33 | 1,5 | 1,6 |
| $m_t-M_t$ | 0 | 1,0 | 1,7 | 2,2 | 2,97 | 3,12 | 2,91 |

Trung bình chạy đuổi theo mức mới, phần cộng thêm teo dần rồi đổi dấu khi $\bar x_t$ vượt 1,5. Tổng đạt đỉnh 3,12, đi xuống, và không chạm 5. “Nó quen,” Minh nói. Trên bản B cũng vậy: khởi động bộ này đúng ngày 43 thì tới ngày 84 nó không kêu lần nào. Nam ghi: khởi động lại dịch vụ theo dõi là mất mốc, phải lưu trạng thái.

Huy chỉ vào bản A: luật một ngày kêu ngay ngày 43, hai bộ kia ngày 45. “Cú gãy to thì cộng dồn chỉ làm tôi chậm. Tôi giữ cả hai.”

## Cùng đầu vào, khác sự thật

“Cả ba cái chuông đều nghe thấy gì đó ở B vì số cờ có nhúc nhích,” Phương nói. “Nếu nó không nhúc nhích?”

Tôi đặt hai thế giới trên 10.000 dòng: cùng từng dòng đầu vào, cùng 575 dòng bị cờ. Thế giới trước có 80 cờ đúng và 20 ca sót. Thế giới sau có 30 cờ đúng và 70 ca sót. Precision từ 0,139 còn 0,052, recall từ 0,80 còn 0,30.

Hôm cắt theo thời gian, nhóm đã ghi định nghĩa: **concept drift** là thay đổi của phân phối đồng thời, $P_t(X,y)\ne P_{t+1}(X,y)$. Vì $P(X,y)=P(X)\,P(y\mid X)$, nguồn đổi có thể là riêng $P(X)$ (virtual drift), riêng $P(y\mid X)$ (actual drift), hoặc cả hai. Hai thế giới này giữ $P(X)$ và chỉ đổi $P(y\mid X)$: actual drift. Linh ghép cả hai bản của Nam vào cùng khung:

| Trường hợp | Cái gì đổi bên trong | Theo khung $P(X)$, $P(y\mid X)$ | Có phải tên hẹp nào không |
|---|---|---|---|
| Bản A, collector | mất $x_1$ ở cả hai lớp | đổi cả hai | lỗi chất lượng dữ liệu; không phải covariate shift, cũng không phải label shift |
| Bản B, hành vi | $p(x\mid y=1)$; tỷ lệ dương giữ nguyên | đổi cả hai ($P(X)$ đổi rất ít) | không phải covariate shift, cũng không phải label shift |
| Hai thế giới vừa đặt | nhãn sau cùng một đầu vào | chỉ $P(y\mid X)$: actual drift | không |

**Covariate shift** đòi $P(y\mid X)$ giữ nguyên, như lúc bàn tập dự đoán; **label shift** đòi $p(x\mid y)$ giữ nguyên. Ở bản A và B cả hai đòi hỏi đều hỏng.

Mọi phép đo chỉ đọc $X$ và điểm của mô hình đứng yên sẽ cho hai thế giới **đúng một kết quả**, vì đầu vào của phép đo giống nhau.

“Vậy em không cảnh báo được,” Minh nói. “Phải có nhãn.”

“Phải mua vài cái nhãn sớm,” Phương đáp. “Mỗi ngày lấy ngẫu nhiên 40 dòng **không** bị cờ, điều tra tay. Nó nhìn đúng chỗ mô hình bỏ qua.”

Minh tính trên bản B, giả sử người điều tra kết luận đúng và kịp. Tỷ lệ sót trong các dòng không cờ từ 0,11% lên 0,80%. Trong 14 ngày, tức 560 dòng, số ca dương kỳ vọng từ 0,6 lên 4,5. Nếu luật là “thấy từ 3 ca thì báo”, xác suất báo là 2,6% lúc yên và 83% sau khi đổi.

“Bốn mươi dòng, mười phút một dòng như mô phỏng hôm qua, là 400 phút mỗi ngày,” Huy nói. “Gần bảy giờ của một ghế. Ghế đó còn chưa đọc hết cờ.”

“Tức là giá của việc biết,” tôi nói. “Ít dòng hơn thì rẻ hơn và mù lâu hơn. Ghi cả hai cột cho anh Tuấn chọn.” Bảng giá anh đòi hôm qua còn trống; hàng này sẽ nằm trong đó.

## Khi nhãn về: đánh giá cuốn chiếu

Giả sử nhãn của mọi dòng đều về sau 14 ngày, một giả định rộng rãi hơn đời thật. Nam muốn huấn luyện lại. Linh hỏi trước: “Lịch huấn luyện lại đó, anh đo nó tốt tới đâu bằng cách nào?”

Hôm bàn thời gian, nhóm đã cắt một lần theo `label_available_at`. **Walk-forward** là lặp nhát cắt ấy theo dòng thời gian: đứng ở đầu mỗi tuần, chỉ học từ nhãn đã tồn tại, chấm đúng tuần đó, rồi bước sang tuần kế. Gama và cộng sự gọi cách chấm từng dòng trước khi học từ nó là prequential. Họ coi đó là một thủ tục đánh giá dành cho mô hình phải thích nghi.

```text
với mỗi tuần w từ 7 đến 12:
    nhãn đã đủ: các tuần 1 .. w-3          (trễ 14 ngày)
    khớp mô hình trên cửa sổ đã chọn trong các tuần đó
    cờ dòng của tuần w khi p > 0,025
    ghi recall và số cờ mỗi ngày
```

Minh chạy bốn lịch trên bản B: không học lại; học lại trên toàn bộ lịch sử có nhãn; chỉ trên bốn tuần có nhãn gần nhất; và một lịch gian, lấy mọi tuần trước $w$ như thể nhãn về ngay.

| Recall tuần | 7 | 8 | 9 | 10 | 11 | 12 | Trung bình |
|---|---:|---:|---:|---:|---:|---:|---:|
| Đứng yên | 0,23 | 0,22 | 0,16 | 0,20 | 0,25 | 0,17 | 0,21 |
| Toàn bộ lịch sử | 0,20 | 0,21 | 0,16 | 0,38 | 0,58 | 0,67 | 0,37 |
| Bốn tuần gần nhất | 0,20 | 0,24 | 0,18 | 0,53 | 0,86 | 0,90 | 0,48 |
| Gian: bỏ độ trễ | 0,23 | 0,36 | 0,47 | 0,66 | 0,75 | 0,76 | 0,54 |

Bảng nói hai việc: học lại không nhanh hơn được nhãn, và chọn cửa sổ là chọn nhớ cái gì. Ba tuần 7–9 không lịch trung thực nào khá lên: dữ liệu kiểu mới xảy ra rồi mà nhãn chưa về. Từ tuần 10 cửa sổ ngắn hồi nhanh hơn, vì nó quên kiểu cũ; đổi lại tuần 11 nó cờ 130 dòng một ngày, so với 77 của bộ đứng yên. Và nếu kiểu cũ quay lại, cửa sổ đã quên. Chúng tôi chưa thử cảnh ấy.

Nam chỉ hàng cuối. “Cái này đẹp nhất.”

“Nó dùng nhãn chưa tồn tại,” Linh đáp. Cô bảo Minh làm thêm cách quen tay: trộn cả mười hai tuần, chia ngẫu nhiên 80/20. Recall ra 0,78, kể cả khi chỉ chấm các dòng kiểm thử thuộc tuần 7–12. Cùng sáu tuần đó, lịch học toàn bộ lịch sử đúng độ trễ chỉ đạt 0,37.

## Ghi gì vào cổng V1

Huy đề xuất: bộ theo dõi báo thì AEGIS lùi về chỉ hiển thị, không tự đẩy dòng nào lên cho người trực. Linh chấp nhận với hai điều kiện: có hạn, và có người phải mở lại. “Còn ca thật nằm đúng lúc đó sẽ bị đọc muộn,” Huy nói thêm. “Cái giá ấy phải có tên người nhận.”

V1 là chạy bóng, nên lúc này không có gì để lùi; điều kiện đó dành cho V2. Minh viết vào bảng cổng, tất cả ở trạng thái đề xuất:

- V1 ghi mỗi ngày: số cờ, $D$ và PSI theo cột, CUSUM hai phía có lưu trạng thái, cùng luật một ngày.
- Ước lượng tỷ lệ nền từ số cờ chỉ được hiển thị kèm giả định; không tự sửa xác suất.
- Mẫu kiểm ngẫu nhiên trên dòng không cờ: cỡ và giờ công chờ người ký.
- Huấn luyện lại chỉ được nhận xét qua walk-forward đúng `label_available_at`.

Chưa bộ nào trong số này chạy trên log Asterion, và S1 vẫn chưa có nhãn để thử.

Minh đọc lại câu mình nói lúc sáng rồi gạch nửa sau. “Để báo thì đôi khi không cần nhãn. Để tin thang đo thì cần.”

Huy đứng nhìn hàng “bốn tuần gần nhất”. “Học lại chỉ xoay một đường thẳng trên hai cột do người chọn. Ngoài đời, nếu kiểu mới nằm ở *thứ tự* các sự kiện trong một phiên thì cột nào ghi?”

Không cột nào trong hai cột ấy. Muốn một mô hình tự dựng đặc trưng từ chuỗi, chúng tôi phải mở nó ra xem nó học bằng cách nào, bắt đầu từ một neuron, gradient và lan truyền ngược.
