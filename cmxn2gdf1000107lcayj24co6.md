---
title: "Chương 21: Chiều không gian lớn và biên một lớp"
datePublished: 2026-12-14T09:24:32.339Z
cuid: cmxn2gdf1000107lcayj24co6
slug: ai-for-cybersecurity-son-45ch-v4-ch021
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/50f252a8-8647-4316-850d-bdd4f0eb0c41.png
tags: ai, machine-learning, cybersecurity

---

Sáng thứ Tư 20/5, Minh chiếu một bảng làm việc rộng hơn màn hình. Bên cạnh calls và MB là số phiên, số endpoint, lỗi xác thực, giờ lệch, rồi vài chục cột cậu liệt kê mà chưa biết có dùng không. Mỗi cột là một **chiều**: một cửa sổ giờ giờ đây là một điểm trong không gian có bấy nhiêu trục.

“Câu em hỏi hôm qua,” cậu nói. “Thêm cột thì ‘hàng xóm gần’ còn nghĩa gì, và nếu nén cột hay vẽ biên thì mất gì. Em đoán trước được ba chuyện.”

“Ghi lên bảng rồi hãy chạy,” Linh bảo. “Ghi cả số hiệu, lát nữa còn gạch.”

Minh viết: **P1**, điểm L (một cửa sổ api gửi nhiều MB hơn thường lệ) vẫn bị cờ dù thêm bao nhiêu cột nhiễu, vì độ lệch 12 MB của nó (32 thay vì quanh 20) vẫn nằm nguyên đó. **P2**, giữ nhiều thành phần PCA hơn thì bắt được nhiều hơn. **P3**, hai kiểu biên một lớp sẽ trả lời giống nhau trên năm điểm thử.

“Và vẫn không có nhãn,” Phương nhắc. S1 chưa có nhãn, và chúng tôi không có tập cửa sổ tấn công sạch, đã xác nhận, để dạy máy lớp thứ hai. Thứ dạy được chỉ là một lớp: tập tham chiếu gọi là bình thường, mà không ai bảo đảm nó sạch.

Tôi thêm bảng thứ hai, bốn cách cậu có thể mất một thứ:

| Giả thuyết | Sẽ thấy gì nếu đúng | Phép thử hôm nay |
|---|---|---|
| H-loãng: cột không mang tín hiệu làm khoảng cách mất sức phân biệt | điểm của L chìm dần khi thêm cột | thêm cột nhiễu, giữ nguyên L |
| H-nén: nén cột vứt mất hướng cần nhìn | lệch một cột, sau khi nén trông bình thường | nén rồi đo lại |
| H-hình: biên giả định sai hình dạng dữ liệu | hai biên chấp nhận hai vùng khác hẳn | vẽ cả hai vùng |
| H-ống: cờ hay không cờ do khâu dữ liệu | hỏng một cột thì kết quả đổi | bỏ trống MB rồi chấm |

Dữ liệu vẫn là số bịa: hai cohort api và batch với đúng tham số hôm qua, năm điểm G, L, H, B, A, nhưng sinh lại bằng seed khác, nên điểm số không so từng chữ số với hôm qua được. Lab chỉ dùng thư viện chuẩn của Python; mọi thuật toán trong đó là bản cài để học, không phải scikit-learn.

| Điểm | Cohort | (calls, MB) | Vai Minh gán khi dựng |
|---|---|---|---|
| G | api | (400, 600) | xa mọi thứ, cần xem |
| L | api | (200, 32) | chỉ xa so với api, cần xem |
| H | batch | (20, 800) | tác vụ bảo trì hợp lệ của Huy |
| B | batch | (85, 400) | batch bình thường, hơi thưa |
| A | api | (202, 20,5) | cần xem, nhưng hai cột này không mang dấu vết |

## Thêm cột, bớt tương phản

“Làm tay trước,” tôi bảo. Ba cửa sổ trên hai cột đã chuẩn hóa: $u=(0,0)$, $v=(0{,}2;\,0)$, $w=(2,0)$. w cách u đúng mười lần v cách u. Giờ thêm tám cột, u toàn 0, v và w đều bằng 1.

Minh bấm: $d(u,v)=\sqrt{0{,}04+8}=2{,}835$, $d(u,w)=\sqrt{4+8}=3{,}464$. “Mười lần còn 1,22 lần. Tám cột ấy chẳng nói gì về chuyện em hỏi mà chiếm gần hết khoảng cách.”

Người ta gọi các rắc rối kiểu này, khi số chiều tăng, là **lời nguyền số chiều** (curse of dimensionality). Phần liên quan tới hàng xóm được Beyer và cộng sự phát biểu gọn: dưới một lớp điều kiện khá rộng, khi số chiều tăng, khoảng cách tới điểm gần nhất tiến sát khoảng cách tới điểm xa nhất. Chính bài đó cũng chỉ ra có những loại dữ liệu chiều cao không bị như vậy, nên đây không phải định luật cho mọi bảng.

“Vì sao lại sát nhau?” Huy hỏi. Tôi viết trường hợp đơn giản nhất: $d$ cột nhiễu độc lập, mỗi cột phân bố chuẩn trung bình 0, phương sai 1. Với hai dòng bất kỳ, mỗi cột góp vào bình phương khoảng cách một lượng có trung bình 2 và phương sai 8, nên

$$
E\big[D^2\big]=2d,\qquad \mathrm{sd}\big[D^2\big]=\sqrt{8d}.
$$

Trung bình tăng theo $d$, độ dao động chỉ tăng theo $\sqrt d$. L lệch 12 MB, tức $12/1{,}5=8$ độ lệch chuẩn của api, nên nó cộng thêm khoảng $8^2=64$ vào $D^2$. Cậu tự chia:

| Số cột nhiễu | 8 | 50 | 200 | 1000 |
|---|---:|---:|---:|---:|
| $\sqrt{8d}$ | 8 | 20 | 40 | 89,4 |
| $64/\sqrt{8d}$ | 8 | 3,2 | 1,6 | 0,72 |

“Ở 1.000 cột,” Minh nói chậm, “tám sigma của em nhỏ hơn độ dao động tự nhiên của khoảng cách.”

Phần chạy làm đúng việc đó trên cohort api, tham chiếu 800 dòng. Điểm của một dòng là trung bình khoảng cách tới 20 hàng xóm gần nhất, ngưỡng là phân vị 99% trên 300 dòng hiệu chuẩn, và chỉ cờ khi điểm *lớn hơn hẳn* ngưỡng. “Tương phản” là $(D_{\max}-D_{\min})/D_{\min}$ nhìn từ L. Mỗi mức nhiễu khác 0 được sinh lại mười lần; cột điểm và ngưỡng ghi lần đầu, cột tương phản là trung bình các lần.

| Cột nhiễu | Điểm L / ngưỡng (lần đầu) | L bị cờ | Tương phản |
|---:|---|---|---:|
| 0 | 5,71 / 0,88 | 1/1 | 1,335 |
| 8 | 6,82 / 3,33 | 10/10 | 1,074 |
| 50 | 10,23 / 9,30 | 10/10 | 0,643 |
| 200 | 19,09 / 19,18 | 5/10 | 0,294 |
| 1000 | 43,02 / 43,99 | 3/10 | 0,122 |

Linh gạch P1. Ở 200 cột, cờ của L là chuyện tung đồng xu; cột MB vẫn y nguyên, chỉ bị chìm.

“Bài học là xóa cột?” Nam hỏi.

“Là mỗi cột phải có lý do để ngồi đó,” tôi đáp. Nhiễu ở đây do chúng tôi bơm vào nên biết nó vô ích. Trên dữ liệu thật, không cột nào tự khai mình là nhiễu. Minh bèn đề nghị để máy chọn hộ: nén lại.

## PCA: giữ phương sai, không giữ nguyên nhân

**PCA** (phân tích thành phần chính) tìm những hướng vuông góc trong không gian cột, sao cho hướng đầu có phương sai lớn nhất, hướng sau lớn nhất trong phần còn lại; nó trừ trung bình nhưng không tự chỉnh thang của từng cột. Nói bằng ma trận: lấy dữ liệu $X$ đã trừ trung bình, mỗi hàng một cửa sổ, **ma trận hiệp phương sai** (covariance) là

$$
\Sigma=\frac{1}{n-1}X^\top X .
$$

Ô trên đường chéo là phương sai từng cột, ô ngoài đường chéo nói hai cột đi cùng nhau ra sao. Các thành phần là **vector riêng** của $\Sigma$, phương sai dọc mỗi hướng là **trị riêng** $\lambda$ tương ứng. Giữ $k$ hướng đầu, xếp thành $W_k$, thì một điểm $x$ được nén, dựng lại, và đo phần rơi mất:

$$
z=W_k^\top(x-\mu),\qquad \hat x=\mu+W_kz,\qquad e(x)=\lVert x-\hat x\rVert^2 .
$$

$e(x)$ là **sai số tái tạo**.

“Cho tôi con số,” Huy nói. Bốn điểm $(3,0)$, $(-3,0)$, $(0,1)$, $(0,-1)$. Minh tính: trung bình 0, phương sai $x$ là $18/3=6$, của $y$ là $2/3$, hiệp phương sai 0. Một thành phần là trục $x$, giữ $6/6{,}667=90\%$ phương sai. Rồi cậu đưa hai điểm lạ vào: $(10,0)$ có $e=0$, còn $(0,4)$ có $e=16$.

“Điểm xa nhất lại được chấm là hoàn hảo,” Linh nói. “Nó nằm đúng trên trục giữ lại.”

Cậu thử tiếp hai chỗ mép. Ghi $y$ bằng đơn vị nhỏ hơn 1.000 lần, số to lên 1.000 lần: hướng đầu quay sang $y$ và giữ 99,999% phương sai. Còn nếu bốn điểm là $(\pm1,0)$, $(0,\pm1)$ thì hai phương sai **bằng nhau**, hướng nào cũng là “thành phần đầu”; sai số của $(3,0)$ có thể là bất cứ số nào từ 0 tới 9 tùy thư viện phá thế hòa ra sao.

“Phương sai to là vì đơn vị, vì hòa, vì tenant lớn,” Phương nói. “Không chỗ nào trong đó có chữ nguyên nhân.”

Minh vẫn muốn giữ quy tắc quen: giữ đủ thành phần cho 95% phương sai. Tôi cho cậu sáu cột đã chuẩn hóa. Bốn cột calls, MB, phiên, endpoint cùng chạy theo một “tải” ẩn; hai cột lỗi xác thực và giờ lệch dao động độc lập. Ba điểm thử, đơn vị là độ lệch chuẩn: *ngày bận* (bốn cột tải đều +4), *chỉ MB* +4, *chỉ lỗi xác thực* +4.

Máy in ra trị riêng 3,72; 1,00; 1,00; 0,10; 0,09; 0,09. Hướng đầu gần như chia đều trên bốn cột tải; hướng hai và ba gần như chỉ gồm hai cột độc lập.

Cậu đo sai số tái tạo, ngưỡng là phân vị 99% trên 1.000 dòng hiệu chuẩn:

| | $k=1$ (62,0% phương sai) | $k=3$ (95,3%) |
|---|---|---|
| ngưỡng | 9,42 | 1,00 |
| ngày bận | 0,05 | 0,02 |
| chỉ MB | 12,13, **cờ** | 12,13, **cờ** |
| chỉ lỗi xác thực | 15,85, **cờ** | 0,004, qua |

Minh nhìn ô cuối một lúc. “Em giữ *thêm* và mất nó.” P2 bị gạch. Ở $k=3$, cột lỗi xác thực đã nằm trong phần được giữ, nên dựng lại nó quá khéo và sai số chẳng còn gì.

“Vậy nó đi đâu?” Huy hỏi. Vào trong mặt phẳng giữ lại, nơi phải đo bằng thước khác: khoảng cách chia theo phương sai từng hướng, $T^2=\sum_{i\le k} z_i^2/\lambda_i$. Với *chỉ lỗi xác thực* ở $k=3$, $T^2=15{,}82$ vượt ngưỡng 11,01. *Ngày bận* thì sai số gần 0 nhưng $T^2$ quanh 17, vượt ngưỡng ở cả $k=1$ lẫn $k=3$. Hai thước nhìn hai phía của cùng một phép chiếu; đem một thước đi trực là để hở phía kia. Còn “ngày bận” đáng xem hay chỉ là ngày bận, không thước nào trả lời.

Linh thêm một điều kiện trước khi ai đó chép công thức vào pipeline: trung bình, thang đo và $W_k$ chỉ được học trên tập tham chiếu trước thời điểm chấm. Học trên cả dòng thời gian là cho quá khứ xem trước tương lai, đúng kiểu rò rỉ đã bàn khi chia train/test.

## Hiệp phương sai và một lõi đáng tin

“Em bỏ nén, giữ đủ cột, nhưng đo khoảng cách có tính tương quan,” Minh nói. Đó là **khoảng cách Mahalanobis**, giống $T^2$ nhưng trên toàn không gian:

$$
d_M^2(x)=(x-\mu)^\top\Sigma^{-1}(x-\mu).
$$

Trên bốn điểm lúc nãy: $(10,0)$ được $100/6=16{,}7$, $(0,4)$ được $16/(2/3)=24$. Euclid bảo điểm đầu xa hơn hẳn (100 so với 16); Mahalanobis bảo ngược lại, vì dọc $y$ dữ liệu vốn chẳng mấy khi nhúc nhích.

Nam cắt ngang: “1.000 cột, 800 dòng api thì sao?” Thì $\Sigma$ có hạng tối đa 799, không nghịch đảo được, và công thức trên chưa có nghĩa. Muốn dùng phải bớt cột hoặc co $\Sigma$ về một dạng ổn định hơn; ít dòng hơn cột không phải thứ chỉnh bằng ngưỡng.

Phương đẩy sang chỗ cô lo từ hôm qua. “$\mu$ và $\Sigma$ học từ tập tham chiếu. Tập đó bẩn thì sao?”

Cậu làm trên năm số 0, 1, 2, 3, 100. Trung bình 21,2; phương sai kiểu chia $n-1$ là 1941,7; điểm 100 được $d_M^2=78{,}8^2/1941{,}7=3{,}2$. Một mình nó kéo tâm và nở độ rộng đủ để trông không xa lắm. Giờ chỉ lấy **lõi** 4 điểm có phương sai nhỏ nhất, $\{0,1,2,3\}$: trung bình 1,5, phương sai $5/3$, và 100 được $d_M^2\approx5821$.

Đó là ý của **Minimum Covariance Determinant** (MCD): tìm tập con chiếm tỷ lệ $h$ số dòng mà ma trận hiệp phương sai của chúng có định thức nhỏ nhất, tức đám gọn nhất, rồi lấy tâm và hình dạng từ đó. Scikit-learn dùng thuật toán FastMCD, có thêm bước hiệu chỉnh và cân lại trọng số. Bản của Minh chỉ có phần lõi:

```text
lặp 60 lần: lấy ngẫu nhiên 3 dòng, tính tâm và hiệp phương sai
    lặp: chọn h dòng có d_M nhỏ nhất → tính lại tâm, hiệp phương sai
    tới khi tập h dòng không đổi
giữ lần có định thức nhỏ nhất
ngưỡng: phân vị 99% điểm của dữ liệu hiệu chuẩn (thay cho bước hiệu chỉnh)
```

“Giả định nằm ở chữ *một* đám,” Linh nói. MCD làm cho tâm bớt bị dòng lạ kéo đi, nhưng hình nó vẽ ra vẫn là một ellipse. Scikit-learn cũng nói thẳng rằng `EllipticEnvelope`, công cụ dựng trên MCD, giả định dữ liệu Gaussian.

## One-Class SVM: một vùng không cần là ellipse

“Còn cái vẽ biên quanh lớp bình thường?” Minh hỏi. **One-Class SVM** của Schölkopf và cộng sự dùng một **kernel** (hàm chấm độ giống của hai điểm); ở đây là RBF, $k(x,y)=e^{-\gamma\lVert x-y\rVert^2}$. Hai điểm cách nhau 1 đơn vị chuẩn hóa giống nhau 0,951 khi $\gamma=0{,}05$, 0,607 khi $\gamma=0{,}5$, và 0,007 khi $\gamma=5$.

Trước công thức, ba chữ: $n$ là số dòng tham chiếu; $\nu$ là núm người dùng đặt trong khoảng $(0,1]$; $\rho$ là mức ngưỡng mô hình học ra.

Kernel ứng với một phép đổi $\phi$ sang không gian đặc trưng. Trong đó, bài toán là tách dữ liệu tham chiếu khỏi gốc tọa độ, cho phép một số dòng $i$ lọt sai phía một đoạn $\xi_i$:

$$
\min_{w,\xi,\rho}\ \tfrac12\lVert w\rVert^2+\frac{1}{\nu n}\sum_i\xi_i-\rho,\qquad w\cdot\phi(x_i)\ge\rho-\xi_i,\ \ \xi_i\ge0 .
$$

Giải qua bài toán đối ngẫu thì mỗi dòng tham chiếu nhận một trọng số $\alpha_i$ trong $[0,\,1/(\nu n)]$, tổng bằng 1, và

$$
f(x)=\sum_i\alpha_i\,k(x_i,x)-\rho .
$$

$f<0$ là ngoài vùng. Dòng có $\alpha_i>0$ gọi là **support vector**. Với $\rho\ne0$, $\nu$ là chặn trên của tỷ lệ dòng tham chiếu nằm ngoài và chặn dưới của tỷ lệ support vector. Nó không phải tỷ lệ tấn công.

Huy bảo hai công thức chưa cho anh thấy gì. Tôi đưa trường hợp nhỏ nhất: hai điểm tham chiếu ở 0 và 1, $\gamma=0{,}5$, $\nu<1$ (ở đúng $\nu=1$ thì $\rho$ không xác định duy nhất). Đối xứng nên $\alpha=(0{,}5;\,0{,}5)$. Minh tính $\rho$ bằng chính tổng kernel tại điểm 0: $0{,}5(1+0{,}607)=0{,}803$. Tại 0,5 cậu được $f=+0{,}079$, trong vùng. Tại 2 được $f=-0{,}432$, ngoài. Tại đúng 0 hoặc 1, $f=0$: nằm **trên** biên, và theo luật $f<0$ thì không bị cờ.

Bộ giải trong lab chuyển dần trọng số giữa hai dòng một lần, tới khi không cặp nào còn cải thiện được. Bản đầu chọn cặp quá đơn giản và dừng quá sớm; bản hai cố định dòng thứ nhất rồi chọn dòng thứ hai theo mức giảm ước tính của hàm mục tiêu, và chỉ dừng khi độ vi phạm dưới $10^{-9}$. Cậu kiểm nó bằng tính chất của $\nu$: với $\nu=0{,}01$, tham chiếu gộp, $\gamma=0{,}5$, tỷ lệ ngoài vùng là 0,006 và tỷ lệ support vector 0,013, đúng hai phía của 0,01.

## Cùng dữ liệu, hai vùng khác hẳn

Giờ mới tới P3. Tham chiếu gộp 1.000 dòng trên hai cột calls, MB đã chuẩn hóa; mọi bộ dùng chung luật ngưỡng phân vị 99% của 1.000 dòng hiệu chuẩn. Cột cuối đếm cờ trên 2.000 dòng bình thường mới (api 1.600, batch 400).

| Bộ chấm | G | L | H | B | A | Cờ thừa (api, batch) |
|---|---|---|---|---|---|---|
| Mahalanobis thường | cờ | qua | cờ | cờ | qua | 0, 11 |
| MCD, $h$ = 75% | cờ | qua | cờ | cờ | qua | 0, 18 |
| MCD, $h$ = 90% | cờ | qua | cờ | cờ | qua | 0, 20 |
| One-Class SVM, $\nu$ = 0,01, $\gamma$ = 0,05 | cờ | qua | cờ | qua | qua | 2, 13 |
| One-Class SVM, $\nu$ = 0,01, $\gamma$ = 0,5 | cờ | qua | cờ | qua | qua | 5, 12 |
| One-Class SVM, $\nu$ = 0,01, $\gamma$ = 5 | cờ | qua | cờ | qua | qua | 1, 13 |

“Lệch nhau đúng ở B,” Minh nói. “Em sai một điểm thôi.”

“Cậu mới hỏi năm điểm,” tôi đáp. “Hỏi cả bản đồ đi.”

Cậu in lưới: trục dọc là MB, trục ngang là calls từ 0 tới 440, mỗi ký tự một ô 10 calls. Dấu `#` là cả MCD ($h$ = 75%) lẫn SVM ($\gamma$ = 0,5) chấp nhận, `m` chỉ MCD, `s` chỉ SVM, dấu chấm là cả hai từ chối.

```text
 660 .............................................
 620 .............................................
 580 .............................................
 540 .............................................
 500 .............................................
 460 .............................................
 420 .....ssss....................................
 380 mmm#######mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 340 mmm#######mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 300 mmm#######mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 260 mmm#######mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 220 mmm#######mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 180 mmmm#####mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 140 mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
 100 mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
  60 mmmmmmmmmmmmmmmmmmm###mmmmmmmmmmmmmmmmmmmmmmm
  20 mmmmmmmmmmmmmmmmmm#####mmmmmmmmmmmmmmmmmmmmmm
```

Cả phòng im một lúc. SVM vẽ hai hòn đảo, quanh batch và quanh api. MCD chấp nhận gần như cả nửa dưới bản đồ, kể cả ô 0 calls, 140 MB, nơi không cohort nào ở gần.

![SVM chấp nhận hai vùng nhỏ quanh batch và api; MCD chấp nhận gần cả nửa dưới bản đồ.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/50f252a8-8647-4316-850d-bdd4f0eb0c41.png)

*Hình 21.1. Vùng được MCD và One-Class SVM chấp nhận trên cùng tham chiếu gộp.*

“Ellipse này học từ *api* mà,” Nam nói. “Sao rộng thế?”

Minh in điểm hiệu chuẩn. Lõi 750 dòng của MCD toàn api, nên nó đo mọi thứ bằng thước api: 800 dòng api hiệu chuẩn cao nhất 15,5, còn dòng batch xa nhất hơn 117 nghìn. Phân vị 99% của 1.000 dòng cho phép 10 dòng nằm trên, và cả 10 là batch. Ngưỡng thành 75.862. L được 76,6, cao hơn mọi dòng api hiệu chuẩn, và vẫn qua.

“Lõi thì bền,” Linh nói. “Ngưỡng thì bị đúng cái đám nó bỏ ra quyết định.”

Vậy tách cohort. Cậu học lại riêng api 800 dòng, riêng batch 200 dòng: cả sáu bộ cờ G, L, H, cả sáu cho A qua, và với ngưỡng hiệu chuẩn không bộ nào còn cờ B. P3 đúng trở lại.

“Vậy tách,” Linh nói. Nam không chịu. “Lúc chấm, ai bảo máy dòng này là api? Nếu nhìn lưu lượng mà đoán, một tài khoản api bỗng gửi 300 MB sẽ được xếp vào batch và đi qua cửa của batch.”

“Thì gán cohort từ trước, theo thứ tài khoản được đăng ký để làm, không theo cửa sổ đang chấm.”

“Ai giữ sổ đó? Đổi việc mà quên sửa thì cả nhóm bị chấm bằng thước sai.” Không ai chỉ được chỗ nào ghi cột ấy cho dữ liệu thật. Linh giữ đề xuất tách, Nam giữ điều kiện: chưa có nguồn cohort và người chủ của nó thì chưa bật. Minh ghi cả hai, không gộp thành một.

Huy để ý cột $\gamma$. “Ba dòng gần y nhau, vậy chọn đại?” Minh đổi sang đếm theo đúng biên $f<0$, không qua hiệu chuẩn. Ở batch riêng, $\gamma=5$ gạt 211 trên 400 dòng bình thường mới; ở api riêng là 466 trên 1.600. Biên ôm sát từng dòng đã học và coi người mới là kẻ lạ. Ngưỡng hiệu chuẩn che chuyện đó đi: cùng mô hình chỉ còn 6 và 25 cờ.

“Còn một chuyện,” Minh nói. Ở api, 1.022 trong 1.600 dòng mới có $|f|<10^{-5}$, tức nằm sát ranh giới; đếm những dòng thấp hơn $-10^{-5}$ thì chỉ còn 225 thay vì 466. Số đếm theo dấu ở đây rất nhạy với độ chính xác của bộ giải, và bản đầu của cậu đã đưa ra một con số khác hẳn.

“Nếu bảng chỉ ghi ‘One-Class SVM’,” Huy nói, “tôi không biết mình đang trực cái nào.”

Rồi đến câu hỏi của Phương. Trộn 30 dòng quanh (400, 600) vào tham chiếu như hôm qua, chấm lại G:

| Bộ chấm | G |
|---|---|
| Mahalanobis thường | cờ |
| MCD, $h$ = 75% | cờ |
| SVM, $\nu$ = 0,01, $\gamma$ = 0,5 | **qua** |
| SVM, $\nu$ = 0,05, $\gamma$ = 0,5 | **qua** |

30 trên 1.030 là 2,9%, thấp hơn $\nu=0{,}05$, nên Minh tưởng hàng cuối bảng ($\nu=0{,}05$) sẽ gạt được đám lạ. Không: $\nu$ chỉ chặn *bao nhiêu* dòng được nằm ngoài, không chọn hộ *dòng nào*. Đám 30 dòng đứng sát nhau, kernel thấy đó là một vùng đông như mọi vùng khác. Trang hướng dẫn scikit-learn cũng ghi One-Class SVM nhạy với ngoại lệ trong tập học. MCD thì loại cả 30 dòng ấy khỏi lõi, vì nó chỉ tin một đám. Cũng chính giả định đó làm hỏng bản đồ lúc nãy.

“Sao bản thường cũng không bị che?” Phương hỏi. Cậu in thêm: nó *có* bị che một phần. $d_M^2$ của G tụt từ 949,7 xuống 32,5 khi 30 dòng làm tương quan calls–MB từ −0,96 còn −0,29. Ngưỡng hiệu chuẩn cũng tụt, từ 22,2 xuống 6,3, nên G vẫn nằm trên. Qua lọt hay không còn tùy đám lạ nằm đâu và đông bao nhiêu; một lần này không chứng minh bản thường chịu được dữ liệu bẩn.

## Ngoài phân phối

“Có chữ nào cho ‘mô hình không nên trả lời’ không?” Phương hỏi.

**OOD** (out-of-distribution, ngoài phân phối): đầu vào không giống phân phối mà mô hình đã học từ đó, nên câu trả lời của mô hình cho nó chưa được gì bảo đảm. Nó là phát biểu về quan hệ giữa một dòng và một tập tham chiếu, không phải về ý đồ của ai.

Minh bảo đã có bộ phân loại thì xem nó tự tin bao nhiêu. Tôi viết một bộ phân loại đồ chơi $z=u_1+0{,}5u_2$, xác suất $\sigma(z)$. Tại $u=(2,4)$, $z=4$, $p=0{,}982$. Kéo ra xa mười lần theo đúng hướng đó, $u=(20,40)$, $z=40$, $p$ cách 1 chừng $4\times10^{-18}$. “Đi theo hướng làm $z$ tăng thì càng xa nó càng chắc,” cậu nói. Hendrycks và Gimpel dùng xác suất softmax lớn nhất làm mốc cơ sở để phát hiện OOD trên mạng nơ-ron, và cũng cho thấy mốc ấy có thể bị vượt qua; ví dụ tuyến tính này cho thấy một chỗ nó hỏng hẳn. Vì vậy kiểm “đầu vào có quen không” phải là phép đo riêng trên đầu vào, như mấy thước sáng nay.

Nam đưa phép thử H-ống. “Collector mất cột MB, ai đó điền 0. Dòng api (200, 0).” Minh đoán cờ đỏ rực. Kết quả với ba bộ học gộp (Mahalanobis, MCD, SVM): **qua cả ba**. Học riêng api thì **cờ cả ba**. Trong thang gộp, 20 MB chẳng là bao so với độ rộng do batch tạo ra.

“Cái máy không cờ,” Huy nói, “mà dữ liệu thì hỏng.” Nam viết luật đề xuất: thiếu cột bắt buộc thì trả “chưa đủ dữ liệu” kèm tên cột, *trước* khi chấm; không điền 0 rồi để biên quyết định. Từ chối trả lời như thế cũng tạo việc, nên phải đếm và có người nhận.

## Mất cái gì

Tôi bảo Minh khép bảng đầu buổi theo tên.

“**H-loãng**: có thật trong lab, L từ 10/10 xuống 3/10 khi cột nhiễu lên 1.000. **H-nén**: có thật, $k=3$ giữ 95,3% phương sai mà sai số bỏ sót *chỉ lỗi xác thực*; thêm $T^2$ thì bắt lại, với sáu cột và nhiễu đẹp của mình. **H-hình**: có thật, hai biên đồng ý bốn trong năm điểm mà vẽ hai bản đồ khác hẳn. **H-ống**: có thật, nhưng ngược chiều em đoán: khi học gộp, cột hỏng đi lọt.” Cậu nhìn ba dự đoán. “P1 sai ở chiều cao, P2 sai, P3 chỉ đúng khi tách cohort.”

Cậu nối thêm vào bảng trường hôm qua:

| Trường thêm | Ví dụ từ hôm nay |
|---|---|
| cột nào, vì sao có mặt | danh sách, phiên bản, cột mới chưa chứng minh ích |
| phép nén | học trên cửa sổ nào, $k$; ghi cả sai số lẫn $T^2$ |
| giả định của biên | một ellipse (MCD, $h$) hay vùng kernel ($\nu$, $\gamma$) |
| ngưỡng | đặt trên cohort nào; dòng nào nằm trên nó |
| từ chối chấm | cột thiếu, người nhận |

Huy đặt tấm thẻ “hiếm nhưng hợp lệ” cạnh màn hình. H bị cờ ở mọi bộ, gộp hay tách. “Không biên nào sáng nay đọc được phiếu thay đổi.”

Phương cầm bút viết thêm vào hàng “từ chối chấm” một chữ: phiếu. Rồi cô gạch đi. Thiếu phiếu không làm dòng ấy khỏi phải chấm; nó làm dòng ấy phải ở lại trạng thái chưa rõ sau khi đã chấm.

Vụ của chúng tôi vẫn đứng ở đó: lần chạy 22/4 chưa thấy phiếu, chủ tác vụ report-rerun chưa trả lời, metadata export từ dịch vụ báo cáo chưa về. Chúng tôi không chạy bộ chấm nào trên S1. AEGIS vẫn chỉ đọc; chưa phương pháp nào được chọn, chưa ngưỡng, chưa cảnh báo.

“Bộ nào cũng đẻ ra cờ thừa,” Huy nói tiếp, gõ vào cột cuối bảng sáu bộ. “Hôm qua cậu nhân ra giờ công. Giờ giả sử có người mang tới một bộ ‘đúng 99%’. Tôi mừng hay lo? Một cờ sai và một lần bỏ sót có cùng giá không?”

Minh mở miệng định trả lời, rồi lấy bút ghi câu đó lên bảng, ngay dưới dòng P3.
