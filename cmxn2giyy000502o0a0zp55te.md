---
title: "Chương 22: Chi phí của một cảnh báo"
datePublished: 2026-12-14T09:24:39.548Z
cuid: cmxn2giyy000502o0a0zp55te
slug: ai-for-cybersecurity-son-45ch-v4-ch022
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c588563f-0bdd-4ceb-9601-04d00d6d449f.png
tags: ai, machine-learning, cybersecurity

---

Sáng thứ Năm 21/5, câu hỏi của Huy vẫn nằm trên bảng, dưới dòng P3: một bộ “đúng 99%” thì mừng hay lo, và một cờ sai có cùng giá với một lần bỏ sót không.

“Cậu trả lời đi,” Huy bảo Minh.

“99% nào ạ?” Minh đã kẻ sẵn bốn hàng. “Hôm bàn nhãn em thấy bộ không bao giờ kêu vẫn đạt 98%. Sáng nay em cho 10.000 cửa sổ, 100 cửa sổ dương, rồi dựng bốn bộ cùng đúng 99%.”

Cách dựng của cậu là cho số bắt được và số cờ nhầm cùng bằng $k$. Khi đó số dòng bỏ sót là $100-k$, tổng số dòng sai luôn là 100. Giá thì cậu mượn của Huy hôm bàn ngưỡng, 5 và 200 đơn vị tùy ý, nhưng đổi một chỗ: 5 đơn vị trả cho **mỗi dòng được mở ra xem**, kể cả dòng đúng là dương, còn 200 trả cho mỗi dòng dương bị bỏ sót.

| Bắt được | Cờ nhầm | Bỏ sót | Accuracy | Precision | Recall | Phải xem | Chi phí |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 100 | 99% | không có | 0 | 0 | 20.000 |
| 20 | 20 | 80 | 99% | 50% | 20% | 40 | 16.200 |
| 50 | 50 | 50 | 99% | 50% | 50% | 100 | 10.500 |
| 100 | 100 | 0 | 99% | 50% | 100% | 200 | 1.000 |

Cả bảng này và mọi số chạy ở dưới đều đến từ một script thư viện chuẩn trên dữ liệu chúng tôi bịa.

“Ba hàng dưới cùng accuracy, cùng cả precision,” Minh nói, “mà chi phí chênh hơn mười lần. Nên em chưa mừng chưa lo. Em hỏi bốn ô.”

“Được. Còn ba chuyện nữa,” Huy đáp. “Chọn bộ nào, mang con số của nó sang chỗ tôi trực, và tôi đọc không xuể thì làm gì.”

Linh đẩy ba tấm thẻ sang cho Minh. “Mỗi câu một thẻ. Cậu ghi câu cậu sẽ trả lời ngay lúc này, rồi ghi luôn thấy gì thì phải rút lại.”

Ở đây π là tỷ lệ nền: phần dòng dương trong luồng được chấm, chữ nhóm dùng từ hôm bàn nhãn. Minh viết:

- **Thẻ chọn bộ:** lấy bộ có ROC-AUC cao hơn, 100 dòng đầu của nó sẽ nhiều ca thật hơn. Rút lại nếu bộ thua AUC thắng ở 100 dòng ấy.
- **Thẻ mang sang:** hôm bàn ngưỡng em đã thấy đổi π thì precision đổi, hôm bàn hiệu chuẩn chị Linh cũng dặn ánh xạ có thể lệch. Nhưng thứ tự các dòng y nguyên, nên vạch đặt trên xác suất chắc chỉ lệch ít. Rút lại nếu cùng vạch mà số cờ và chi phí lệch hẳn.
- **Thẻ đọc không xuể:** nâng vạch cho vừa sức là tốt nhất. Rút lại nếu có cách khác bắt kịp hạn nhiều ca hơn.

“Thẻ giữa cậu tự rào trước hai lần mà vẫn đặt cược,” tôi nói. “Tốt, vậy nó có thể sai.”

## Một cờ giá bao nhiêu

“Trước hết là giá,” tôi bảo. “Hôm bàn ngưỡng ta giả định người xem luôn đúng. Lúc ba giờ sáng thì không. Bỏ giả định ấy đi.” Rồi tôi viết lên bảng: gọi $p$ là xác suất dương đã hiệu chuẩn của một dòng, $C_R$ là giá một lần xem, $C_M$ là giá một ca bỏ sót, $s$ là xác suất người xem nhận ra ca dương khi đã mở nó. Giả sử thêm rằng xem một dòng âm thì không kết luận nhầm. Khi đó

$$
L_{\text{xem}}=C_R+p\,(1-s)\,C_M,\qquad L_{\text{bỏ}}=p\,C_M,
$$

và nên cờ khi $L_{\text{xem}}<L_{\text{bỏ}}$, tức là

$$
p>p^*=\frac{C_R}{s\,C_M}.
$$

Minh thay số với $C_R=5$, $C_M=200$. Người xem không bao giờ sót thì $p^*=0{,}025$. Người xem chỉ nhận ra bảy phần mười thì $p^*\approx0{,}0357$: mỗi lần mở dòng đáng giá ít đi, nên phải chắc hơn mới đáng mở.

“Ba giờ sáng có lúc tôi chẳng nhận ra gì,” Huy nói.

Minh thử $s=0{,}02$: $p^*=1{,}25$, lớn hơn 1, nên theo công thức không dòng nào đáng mở. “Lúc đó thứ phải sửa là cách xem, không phải ngưỡng.” Rồi cậu thử mép còn lại: đúng $p=0{,}025$ với $s=1$, hai vế đều bằng 5. Hai lựa chọn ngang giá; luật “lớn hơn” để dòng ấy không bị cờ, và cậu ghi luật đó ra giấy.

Nam nhắc đơn vị thật của $C_R$ là phút. Giả sử năm lần xem mất 5, 5, 5, 5 và 60 phút: trung vị là 5, trung bình là 16. Xếp ca theo trung vị thì thiếu người ngay.

## Đường ROC, đường PR và một cặp hòa

Hôm bàn nhãn, Linh đã xem trước hai đường này và để phần đầy đủ lại. Cô lấy ra mười dòng, ba dương, điểm xếp từ cao xuống:

| Điểm | 0,9 | 0,8 | 0,7 | 0,7 | 0,6 | 0,5 | 0,4 | 0,3 | 0,2 | 0,1 |
|---|---|---|---|---|---|---|---|---|---|---|
| Nhãn | + | − | + | − | − | − | + | − | − | − |

“Hạ ngưỡng dần qua từng mức điểm,” cô nói. “Mỗi mức cho một cặp TPR, tức recall, phần dòng dương bị cờ, và FPR, phần dòng âm bị cờ; nối lại là đường ROC, diện tích dưới nó là **ROC-AUC**.” Diện tích ấy có một cách đọc khác: lấy ngẫu nhiên một dòng dương và một dòng âm, xác suất dòng dương được điểm cao hơn, cặp bằng điểm tính một nửa.

Minh đếm theo cách đó. Dòng 0,9 thắng cả 7 dòng âm. Dòng dương 0,7 thua dòng 0,8, hòa dòng âm 0,7, thắng 5 dòng còn lại: 5,5. Dòng 0,4 thắng 3. Vậy $(7+5{,}5+3)/21\approx0{,}738$. Script tính diện tích bằng hình thang cũng ra 0,738.

Đường PR đặt precision cạnh recall. Con số tóm tắt chúng tôi dùng là **average precision** (AP): cộng precision ở từng mức ngưỡng, mỗi mức nhân với phần recall vừa tăng thêm,

$$
\mathrm{AP}=\sum_n (R_n-R_{n-1})\,P_n .
$$

Ở đây $P_n$, $R_n$ là precision và recall tại mức thứ $n$, $R_0=0$. scikit-learn định nghĩa AP đúng như vậy và không nối thẳng các điểm PR, vì nối thẳng có thể cho kết quả quá lạc quan.

“Sổ việc của ta ghi PR-AUC,” Nam hỏi. Tôi đáp: PR-AUC là tên chung cho diện tích dưới đường PR. AP tóm tắt diện tích ấy bằng cách cộng theo bậc, nên có thể khác con số PR-AUC tính bằng hình thang. Hôm nay chúng tôi báo AP, và ghi rõ là AP.

Recall chỉ tăng ở ba mức: 0,9 (precision 1), 0,7 (đã cờ 4 dòng, đúng 2) và 0,4 (cờ 7, đúng 3):

$$
\mathrm{AP}=\tfrac13\Big(1+\tfrac24+\tfrac37\Big)\approx0{,}643 .
$$

“Hai dòng cùng 0,7,” Phương nói. “Ai quyết dòng nào đứng trước? Thứ tự trong file à?”

Minh thử cả hai. Cho dòng dương đứng trước thì AP thành 0,698 và ROC-AUC 0,762; cho đứng sau thì 0,643 và 0,714. Cách làm đúng là coi cả nhóm bằng điểm như một bước, ra AP 0,643 và ROC-AUC 0,738, không để thứ tự file chọn hộ.

“Giờ nhân số dòng âm lên mười,” Linh bảo. Mỗi dòng âm chép thành mười, phân phối điểm trong từng lớp giữ nguyên. ROC-AUC vẫn 0,738. Ở mức 0,7, precision từ 0,5 còn 2/22; AP rơi xuống 0,387.

## Bộ thua lại thắng ở đầu hàng

Để thử thẻ chọn bộ, Minh bịa hai bộ chấm trên 100.000 cửa sổ. Cả hai cho dòng âm điểm chuẩn tắc quanh 0, độ lệch chuẩn 1. Bộ A cho dòng dương điểm quanh 2, cùng độ lệch. Bộ B thì lệch hẳn: chừng 40% dòng dương rất lộ, quanh 4, lệch 0,5; phần còn lại quanh 0,8, độ lệch chuẩn 1, gần lẫn vào nền.

| Bộ, tỷ lệ nền π | ROC-AUC | AP | Dương trong 100 dòng đầu | Dương trong 1.000 dòng đầu |
|---|---:|---:|---:|---:|
| A, π = 0,01 (1.000 dương) | 0,916 | 0,272 | 78 | 316 |
| B, π = 0,01 | 0,824 | 0,430 | 100 | 416 |
| A, π = 0,001 (100 dương) | 0,937 | 0,044 | 9 | 36 |
| B, π = 0,001 | 0,849 | 0,322 | 36 | 39 |

Chạy mười seed khác ở π = 0,01, ROC-AUC của A nằm trong 0,917–0,925, của B trong 0,818–0,842; trong 100 dòng đầu A có 67–78 ca thật, B có 97–100.

Minh gạch thẻ chọn bộ. “B kém hơn gần một phần mười AUC mà 100 dòng đầu toàn ca thật.”

“Sao ROC-AUC của A đổi từ 0,916 sang 0,937? Hôm bàn nhãn cô bảo nó không đổi theo tỷ lệ nền,” Huy hỏi.

“Kỳ vọng của nó không đổi, khi phân phối trong từng lớp giữ nguyên,” Linh đáp. Một lần đo chỉ có 100 dòng dương thì vẫn lắc; với cách dựng này, giá trị lý thuyết của A là 0,921. Còn AP thì rơi theo π, đúng như mười dòng lúc nãy.

![Hai đồ thị trên dữ liệu tổng hợp. Bên trái, đường ROC: bộ A nằm trên bộ B ở phần lớn trục, trừ đoạn FPR rất nhỏ nơi B vọt lên. Bên phải, đường precision–recall: ở recall thấp B cao hơn A rõ rệt, qua recall khoảng 0,47 thì A cao hơn; với π = 0,001 cả hai đường đều thấp xuống.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c588563f-0bdd-4ceb-9601-04d00d6d449f.png)

*Hình 22.1. Đường ROC và precision–recall của hai bộ chấm điểm ở hai tỷ lệ nền. Dữ liệu tổng hợp, chạy cục bộ.*

Đường liền là π = 0,01, đường đứt là π = 0,001. Nam dò ngón tay theo mép trái của đồ thị ROC. “Chỗ B thắng nằm gọn trong mấy phần trăm FPR đầu, mà đó là chỗ duy nhất ca trực với tới.”

“Với tới được thôi,” Linh chỉnh. “Muốn bắt quá nửa số dương thì đường PR nói A đỡ hơn. Bộ nào tốt còn tùy ta đọc được mấy dòng.” “Ghi vào thẻ cả số dòng,” tôi bảo Minh. “Không có số ấy thì câu ‘bộ nào hơn’ chưa phải một câu hỏi.” AP cũng không thay được việc đếm ở đúng số dòng mà ca trực đọc.

## Mang thang đo sang chỗ khác

Minh xin làm phần này trên A. Với hai phân phối chuẩn cùng độ lệch, xác suất đúng là một hàm logistic của điểm, nên có đáp án để đối chiếu; B không có dạng ấy. Cậu học một ánh xạ kiểu Platt như hôm bàn hiệu chuẩn, $p=\sigma(a\,u+b)$, biến điểm thô $u$ thành xác suất, trên 20.000 dòng riêng mà 10% là dương.

“Vì sao 10%?” Phương hỏi. Cậu giả định một kho đã gắn nhãn thường giàu dương hơn luồng thật. Phương không chịu nhận trọn: kho gom từ những dòng đã được cờ thì còn lệch cả *loại* dòng, không chỉ tỷ lệ. Minh ghi điều đó thành giả định phải kiểm, rồi nói bài này chỉ đổi tỷ lệ.

Linh hỏi bộ giải đã dừng đúng chỗ chưa. Cậu chạy Newton với dung sai $10^{-8}$ rồi $10^{-12}$: cùng $a\approx1{,}926$, $b\approx-4{,}132$, lệch nhau dưới $10^{-13}$. Đáp án theo cách dựng dữ liệu là $a=2$, $b\approx-4{,}197$; phần chênh là do mẫu, không phải do bộ giải.

Luồng phục vụ chỉ có π = 0,01. Elkan cho công thức đổi xác suất khi **chỉ tỷ lệ nền đổi**, còn phân phối bên trong từng lớp giữ nguyên:

$$
p'=\pi'\,\frac{p-p\,\pi}{\pi-p\,\pi+\pi'p-\pi\,\pi'} .
$$

Ở đây $\pi$ là tỷ lệ nền lúc học, $\pi'$ lúc dùng, $p$ và $p'$ là xác suất trước và sau khi sửa. Huy đòi một con số. Minh lấy bảng 1.000 cửa sổ hôm bàn ngưỡng, 40 dương, tức $\pi=0{,}04$, đem sang $\pi'=0{,}01$: một dòng $p=0{,}10$ còn $p'\approx0{,}0262$, vẫn trên vạch 0,025; một dòng $p=0{,}05$ còn 0,0126, xuống dưới.

Rồi cậu chấm 100.000 dòng π = 0,01 với vạch $p>0{,}025$:

| Cách đọc | Dòng bị cờ | Bắt được | Bỏ sót | Precision | Recall | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| giữ nguyên ánh xạ π = 0,10 | 40.862 | 958 | 42 | 0,023 | 0,958 | 212.710 |
| sửa theo tỷ lệ nền | 7.373 | 660 | 340 | 0,090 | 0,660 | 104.865 |
| đáp án dựng sẵn | 7.702 | 672 | 328 | 0,087 | 0,672 | 104.110 |
| không cờ dòng nào | 0 | 0 | 1.000 | không có | 0 | 200.000 |

Hàng đầu đắt hơn cả việc tắt máy. Minh cầm thẻ mang sang lên. “Em được dặn rồi mà vẫn tưởng lệch ít. Thứ tự đúng là y nguyên, nhưng ngưỡng không đặt trên thứ tự, nó đặt trên con số.” Cậu gạch thẻ.

“Sửa xong recall tụt từ 96 xuống 66%,” Huy nói.

“Vì với giá 5 và 200, ở 1% dương, mấy dòng kia không đáng tiền xem,” tôi đáp. “Anh không đồng ý thì sửa giá và ký tên vào giá, đừng sửa bằng cách giữ một xác suất sai.”

Anh chưa cãi giá. Anh chỉ vào số 7.373. “Trên 100.000 dòng là hơn bảy phần trăm. Ngày 5.000 cửa sổ thì tôi đọc bao giờ cho hết?”

## Ca trực

Nam vẽ hàng đợi nhỏ nhất có thể:

```text
mỗi cửa sổ đến: nếu p > ngưỡng, đưa vào hàng
khi người trực rảnh:
    lấy một dòng theo luật xếp (đến trước, hoặc p cao nhất)
    nếu không thể xong trong 240 phút kể từ lúc đến: bỏ qua, ghi "không kịp"
    ngược lại: xem 10 phút
```

Giả định, tất cả do chúng tôi đặt: 5.000 cửa sổ mỗi ngày rải ngẫu nhiên suốt 24 giờ, π = 0,01, một ghế trực liên tục, mỗi dòng 10 phút nên tối đa 144 dòng một ngày, người xem không sót ($s=1$, giả định rộng rãi nhất), chạy 60 ngày. Ngoài vạch 0,025, Minh chọn trên 100.000 dòng riêng một vạch “vừa sức”, $p>0{,}0689$, cho chừng 130 cờ một ngày.

| Vạch và luật xếp | Cờ/ngày | Đã xem/ngày | Recall trên giấy | Recall kịp hạn | Cờ không kịp | Chi phí/ngày |
|---|---:|---:|---:|---:|---:|---:|
| 0,025, đến trước | 373 | 144 | 0,681 | 0,258 | 61% | 8.175 |
| 0,025, p cao trước | 373 | 144 | 0,681 | 0,495 | 61% | 5.798 |
| vừa sức, đến trước | 126 | 126 | 0,472 | 0,472 | 0% | 5.935 |
| vừa sức, p cao trước | 126 | 123 | 0,472 | 0,468 | 2% | 5.955 |

“Cùng một bộ, cùng một vạch,” Huy đọc chậm, “trên giấy bắt 68%, ở ghế tôi còn 26%.” “Cậu sẽ đưa anh Tuấn số nào?” tôi hỏi. Minh nghĩ một lúc. “Cả hai, kèm hạn: 68% được cờ, 26% được đọc trong bốn giờ.” Huy gật. “Chỉ ghi số đầu thì đêm nào tôi cũng phải giải thích phần chênh.” Không xem gì thì mỗi ngày mất quanh 10.000.

Minh chỉ vào hàng hai. “Thẻ đọc không xuể cũng sai, ít ra ở đây: không nâng vạch, chỉ đổi thứ tự đọc, em được recall 0,495, còn vạch vừa sức đọc theo thứ tự đến là 0,472.” Hai seed khác cho 0,528 và 0,508 so với 0,501 và 0,488, cùng chiều. Phần hơn ấy nhỏ.

“Và 61% số cờ không ai mở,” Phương nói. “Chúng không lành. Chúng là chưa xem, và bảng phải ghi đúng chữ đó.”

Nam thêm một điều kiện của anh: xếp theo $p$ thì một kiểu việc bị mô hình chấm thấp có thể không bao giờ tới lượt. Chúng tôi chưa thử cảnh ấy. Huy đề nghị giữ vài chỗ cho dòng cũ nhất; Minh ghi vào mục đề xuất, chưa có số.

## Cổng cho V1 và V2

Anh Tuấn ghé vào khi Minh đang viết “p cao trước thắng”.

“Thắng ở đâu?” anh hỏi.

“Trong mô phỏng một ghế, dữ liệu em bịa,” Minh đáp, và xóa chữ thắng.

“Vậy tôi ký cái gì?”

Tôi chia đôi bảng. **AEGIS V1** là chạy bóng: chấm và ghi lại, không đẩy dòng nào vào hàng đợi của người trực. **AEGIS V2** mới được đưa cờ cho người, có trần số dòng. Cả hai chỉ đọc, không chặn, không cách ly.

| Cổng | Muốn qua phải có | Đo bằng | Người giữ | Hôm nay |
|---|---|---|---|---|
| V1 | đơn vị chấm, định nghĩa nhãn, chia theo thời gian và thực thể | sổ phiên bản | Phương, Linh | đề xuất |
| V1 | bốn ô, AP, ROC-AUC, số dương trong $k$ dòng đầu ($k$ là sức xem thật) | tập kiểm tra chưa dùng để chọn gì | Linh | chưa đo |
| V1 | tỷ lệ nền của luồng phục vụ, cách sửa xác suất, và hiệu chuẩn sau khi sửa (reliability diagram, Brier) | mẫu kiểm ngẫu nhiên, không chỉ dòng bị cờ | Phương | chưa đo |
| V2 | giá xem, giá bỏ sót, ngưỡng | bảng giá có chữ ký | anh Tuấn, Huy | trống |
| V2 | số ghế, phút trung bình, hạn, trần cờ, luật cho dòng không kịp | đo từ bản chạy bóng | Huy, Nam | chưa đo |
| V2 | cận dưới của recall đạt mức đã ký | số ca dương đã xác nhận | Linh, anh Tuấn | chưa có ca nào |
| V2 | điều kiện dừng và thử quay lui | diễn tập | Nam | chưa có |

“Hàng áp chót,” anh Tuấn nói. “Bắt đủ 20 trên 20 là 100% chứ?”

Linh lắc đầu. Nếu 20 ca là mẫu độc lập, không sót ca nào, thì cận dưới một phía 95% của recall là $0{,}05^{1/20}\approx0{,}861$. Muốn cận dưới đạt 0,95 cần ít nhất 59 ca mà không sót ca nào.

“Năm mươi chín ca tấn công đã xác nhận,” anh nói. “Ta đang có mấy?”

“Không ca nào,” Phương đáp. S1 vẫn chưa có nhãn. Lần chạy 22/4 vẫn chưa thấy phiếu, chủ tác vụ report-rerun chưa trả lời, metadata export từ dịch vụ báo cáo chưa về. Chúng tôi không chạy bộ nào trên S1. AEGIS vẫn là đề xuất chỉ đọc, chưa ngưỡng, chưa cảnh báo, và chưa cổng nào ở trên được qua.

Anh Tuấn gật, bảo Huy điền bảng giá trước, vì đó là thứ tiếp theo anh sẽ ký, rồi đi.

Huy lấy bút gạch dưới câu hỏi của chính mình. “Một cờ sai với một lần bỏ sót?”

“Không cùng giá,” Minh đáp. “Trong bảng của em là 5 với 200, nhưng đó là số mượn. Em còn phải nói cả giá của một cờ đúng mà không ai kịp mở.” Cậu xếp ba tấm thẻ lại, cả ba đã gạch, thẻ cuối kèm chữ “trên mô phỏng này”.

Nam vẫn đứng trước công thức của Elkan. “Cả chỗ sửa ấy sống bằng một câu: trong mỗi lớp, mọi thứ giữ nguyên. Giả sử tháng sau collector đổi định dạng, hoặc người ta làm việc khác đi. Nhãn thì về muộn. Làm sao ta biết thang đo đã trôi khi chưa có nhãn nào để đối chiếu?”
