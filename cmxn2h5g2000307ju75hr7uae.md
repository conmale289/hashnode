---
title: "Chương 26: Nén mà không quên — autoencoder và latent space"
datePublished: 2026-12-14T09:25:08.664Z
cuid: cmxn2h5g2000307ju75hr7uae
slug: ai-for-cybersecurity-son-45ch-v4-ch026
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/09d493ce-f965-4c98-aabe-534e0c8720aa.png
tags: ai, machine-learning, cybersecurity

---

## Học hay chép

Sáng thứ Tư 27/5, câu Minh bỏ lại hôm qua vẫn nằm trên bảng: không có nhãn thì tám bộ lọc học cái gì, và bắt mạng dựng lại chính cửa sổ nó vừa đọc thì nó học được điều đáng giá hay chỉ học chép.

“Em nghĩ ra cách thử rồi,” Minh nói. “Cho mạng đọc cửa sổ, ép nó đi qua một chỗ thật hẹp, rồi bắt nó viết lại cửa sổ. Không cần ai gán nhãn, vì đáp án chính là đầu vào. Cửa sổ nào nó viết lại sai nhiều thì em đưa anh Huy xem.”

Kiểu mạng đó tên là **autoencoder**. Nó gồm **encoder** $f_\phi$ biến đầu vào $x$ thành một **mã** $z$ ngắn hơn hoặc bị ràng buộc theo cách nào đó, và **decoder** $g_\theta$ dựng lại đầu vào từ mã:

$$
z=f_\phi(x),\qquad \hat x=g_\theta(z).
$$

$\phi$ là trọng số của encoder, $\theta$ của decoder. Không gian chứa các mã gọi là **latent space**. Khi $z$ có ít chiều hơn $x$, chỗ hẹp đó gọi là **bottleneck**. Huấn luyện là chỉnh $\phi,\theta$ để giảm một hàm mất mát giữa $x$ và $\hat x$, vẫn bằng lan truyền ngược và Adam như mạng hôm thứ Hai.

![Sơ đồ: cửa sổ 8 ô, mã one-hot thành 64 số 0/1, đi qua encoder thành mã z gồm H số, rồi qua decoder thành 8 phân phối, mỗi ô một phân phối.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/09d493ce-f965-4c98-aabe-534e0c8720aa.png)

*Hình 26.1. Kiến trúc autoencoder dùng trong lab.*

“Máy không biết chữ ‘tấn công’,” Huy nói. “Vậy điểm cao nghĩa là gì?”

“Nghĩa là viết lại kém, theo cái nó đã học từ tập cửa sổ mình đưa,” tôi đáp. “Chỉ thế. Nối ‘viết lại kém’ với ‘đáng xem’ là một giả thuyết, phải thử.”

Linh đưa bút cho Minh. “Ghi đoán trước.” Cậu viết ba dòng. **D1**: mã càng hẹp thì càng bắt được nhiều chuỗi lạ. **D2**: mã rộng bằng đầu vào thì mạng chỉ chép, cái gì cũng viết lại được. **D3**: chuỗi tấn công lúc nào cũng bị điểm cao, vì mạng chưa từng học nó.

## Chấm một lần viết lại

Trước khi huấn luyện phải nói “viết lại sai bao nhiêu” là số gì, và câu trả lời phụ thuộc loại đầu vào.

Với cột số đã chuẩn hóa, lựa chọn thường gặp là sai số bình phương trung bình (**MSE**); với cờ 0/1 được mô hình hóa là Bernoulli, decoder xuất xác suất $\hat p_j$ và dùng binary cross-entropy (**BCE**):

$$
L_{\mathrm{MSE}}=\frac1d\sum_{j=1}^{d}(x_j-\hat x_j)^2,\qquad
L_{\mathrm{BCE}}=-\frac1d\sum_{j=1}^{d}\left[x_j\ln\hat p_j+(1-x_j)\ln(1-\hat p_j)\right].
$$

Cùng một lần đoán $x=(0,1,1)$, $\hat x=(0{,}2;\,0{,}7;\,0{,}4)$ cho MSE $=(0{,}04+0{,}09+0{,}36)/3=0{,}163$ và BCE $=-(\ln 0{,}8+\ln 0{,}7+\ln 0{,}4)/3=0{,}499$. Hai số ở hai thang khác nhau, không đem so với nhau được.

Cửa sổ token thì mỗi ô chọn đúng một trong tám loại. Đầu ra hợp với nó là một **softmax** cho từng ô, tức tám số dương cộng lại bằng 1, và mất mát là cross-entropy: điểm của cửa sổ là $s(x)=-\sum_{i=1}^{8}\ln \hat p_i(x_i)$, với $\hat p_i(x_i)$ là xác suất decoder gán cho token thật ở ô $i$. Một ô mà token thật được gán xác suất 0,9 góp 0,105; được gán 0,05 thì góp 3,0. Đặt MSE lên số thứ tự của token thì vô nghĩa: token số 7 không “gần” token số 6 hơn token số 1.

Nam hỏi về dòng log thật: số MB, cờ lỗi, tên tiến trình và cả chỗ trống cùng nằm một dòng. “Mỗi loại một đầu ra và một mất mát,” tôi đáp, “rồi chọn trọng số cộng chúng lại. Trọng số đó đổi thì thứ hạng cửa sổ có thể đổi.” Lab hôm nay chỉ có token nên tránh được việc đó, chứ không giải quyết nó.

## Nén bằng đường thẳng và mặt cong

“Nén rồi dựng lại, đo phần rơi mất,” Phương nói. “Chẳng phải PCA hôm thứ Tư tuần trước sao?”

Đúng một phần. Nếu decoder tuyến tính và mất mát là MSE, một autoencoder có mã hẹp hơn đầu vào, khi học tới nơi, trải ra cùng không gian con mà PCA tìm. Mọi thứ Minh thấy hôm đó vẫn còn nguyên: điểm $(10,0)$ nằm xa nhất nhưng đúng trên trục được giữ nên sai số 0, còn $(0,4)$ bị 16.

Thêm hàm kích hoạt vào hai nửa thì mã không còn bị buộc phải là tọa độ trên một mặt phẳng. Người ta hình dung dữ liệu quan sát tụ quanh một mặt cong ít chiều trong không gian nhiều chiều, gọi là **manifold**: autoencoder cố học tọa độ trên mặt đó, và người ta kỳ vọng điểm nằm xa mặt thì dựng lại kém. Đây là giả định về dữ liệu. “Xa mặt đã học” và “nguy hiểm” là hai tính chất khác nhau.

“Mặt đó được vẽ từ những gì cậu cho mạng xem,” tôi bảo Minh. “Trong đó lẫn chuỗi xấu thì sao, lát nữa phải thử.”

## Phép thử

Lab tự sinh cửa sổ 8 ô, từ vựng tám token. Có bốn “quy trình” bình thường, ví dụ `login_ok read read list read write read logout`; mỗi ô có 10% bị thay bằng một token bất kỳ. Encoder là một lớp ReLU cho ra mã $z$ gồm $H$ số, decoder là một lớp tuyến tính rồi softmax. Đầu vào là $8\times 8=64$ số 0/1. Bộ tối ưu là Adam, bước 0,01, mỗi lô 20 cửa sổ.

Mỗi seed học 600 cửa sổ, 60 epoch. Ngưỡng là phân vị 99% điểm của 1.000 cửa sổ hiệu chuẩn bình thường, cờ khi điểm lớn hơn hẳn, đúng luật đã dùng với bài hàng xóm. Sau đó chấm bốn rổ, mỗi rổ 1.000 cửa sổ:

| Rổ | Là gì | Dùng để hỏi |
|---|---|---|
| Bình thường mới | cùng bốn quy trình | báo nhầm nền |
| Tấn công dựng | `auth_fail` ba lần, `login_ok`, `dns_rare`, `api_export` hai lần, `logout`; cũng nhiễu 10% | có bắt không |
| Quy trình mới | một chuỗi export hợp lệ xen `read`, không có trong tập học | Huy phải xem gì thêm |
| Ngẫu nhiên | tám token rút đều | mạng có chép không |

Thêm một thước: **ô dựng lại đúng**, tỷ lệ ô mà token xác suất cao nhất trùng token thật. Trên rổ ngẫu nhiên không có cấu trúc nào để học, nên tỷ lệ cao ở đó nghĩa là mạng đang chép đầu vào sang đầu ra.

```text
với mỗi H trong {2, 4, 16, 64}, mỗi seed trong 10 seed:
    học θ, φ trên 600 cửa sổ: giảm trung bình s(x)
    t = phân vị 99% của s trên 1.000 cửa sổ hiệu chuẩn
    với mỗi rổ: tỷ lệ cửa sổ có s > t, tỷ lệ ô dựng đúng
```

“Baseline?” Linh hỏi.

Ba phép đếm, học trên đúng 600 cửa sổ đó, cùng luật ngưỡng: tần suất token **theo từng vị trí**; tần suất cặp liền nhau (bigram); và **cửa sổ học gần nhất**, điểm bằng số ô khác nhau. Cả ba không huấn luyện gì. Phép đếm theo vị trí được biết rằng ô thứ nhất là đầu quy trình; autoencoder cũng được biết điều đó, vì mỗi ô của nó có đầu vào riêng.

Trước khi tin kết quả, Minh so gradient trong mã với sai phân trên một phần trọng số; lệch lớn nhất dưới $10^{-8}$. Cậu cũng cho mọi mạng học tiếp tới 120 epoch để xem con số ở 60 có đứng yên không.

## Kết quả

Trung vị 10 seed, dữ liệu tổng hợp:

| Cách chấm | Ô đúng: bình thường | Ô đúng: ngẫu nhiên | Cờ: ngẫu nhiên | Cờ: tấn công dựng, trung vị (thấp–cao) | Cờ: quy trình mới, trung vị (thấp–cao) |
|---|---:|---:|---:|---|---|
| Autoencoder, $H=2$ | 0,909 | 0,159 | 98,2% | 99,9% (90,9–100) | 16,1% (4,3–88,7) |
| Autoencoder, $H=4$ | 0,906 | 0,195 | 34,6% | 93,8% (2,8–99,9) | 11,3% (0,5–88,6) |
| Autoencoder, $H=16$ | 0,972 | 0,442 | 88,8% | 99,4% (30,0–99,9) | 12,3% (3,0–87,5) |
| Autoencoder, $H=64$ | 0,993 | 0,677 | 75,0% | 89,5% (6,8–99,1) | 2,4% (0,5–8,2) |
| Đếm theo vị trí | — | — | 98,3% | 100% (99,9–100) | 11,3% (5,7–35,0) |
| Bigram | — | — | 77,2% | 99,6% (98,3–99,9) | 28,5% (26,5–87,2) |
| Cửa sổ gần nhất | — | — | 99,2% | 100% (99,7–100) | 88,1% (35,5–90,9) |

Trên cửa sổ bình thường mới, mọi dòng cờ từ 0,3% đến khoảng 1,4%.

![Biểu đồ cột cho H = 2, 4, 16, 64. Trung vị bắt chuỗi tấn công đều cao nhưng khoảng giữa các seed rất rộng, nhất là H = 4 và H = 64. Cửa sổ ngẫu nhiên bị cờ ít nhất ở H = 4, trung vị khoảng 35%. Quy trình mới hợp lệ có trung vị thấp, riêng H = 2, 4, 16 có seed lên gần 90%.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/52cf1c98-28c6-423d-9ddb-539c4a1cc096.png)

*Hình 26.2. Tỷ lệ cửa sổ vượt ngưỡng theo cỡ mã H. Dữ liệu tổng hợp, chạy cục bộ.*

Minh đọc cột thứ hai trước. “Token ngẫu nhiên thì đoán bừa đúng một phần tám. $H=2$ được 0,159, gần như không chép. $H=64$ được 0,677.”

“Cột thứ nhất cũng nói điều đó, mà rõ hơn,” Linh bảo. Mỗi ô bị thay bằng token rút đều với xác suất 0,1, và một phần tám số lần thay lại trúng token cũ, nên ô thật sự lệch khỏi quy trình chiếm $0{,}1\times 7/8=0{,}0875$. Nhiễu ở mỗi ô độc lập với các ô khác. Một mạng chỉ biết quy trình nào đang chạy thì đúng nhiều nhất trung bình 0,9125 số ô. $H=2$ và $H=4$ đứng ngay dưới trần đó. $H=16$ (0,972) đã vượt, $H=64$ được 0,993: nó viết lại được cả những ô nhiễu, nghĩa là token của ô nhiễu đã đi qua mã sang đầu ra. Đó là chép.

**D2 đúng một nửa.** Mạng rộng có chép, nhưng không chép trọn: trên cửa sổ ngẫu nhiên nó đúng 0,677 số ô chứ không phải 1. Giáo trình Goodfellow cảnh báo đúng hai đường dẫn tới chuyện này: mã rộng bằng hoặc hơn đầu vào, hoặc encoder và decoder quá mạnh, thì autoencoder có thể chép mà không rút ra gì hữu ích.

Cột “cờ: ngẫu nhiên” không đo được mức chép. $H=4$ gần như không chép mà chỉ cờ 34,6% cửa sổ toàn rác, tức để lọt phần lớn. Một cách giải thích, chúng tôi chưa kiểm: ngưỡng là đuôi 1% của chính mạng đó, mạng nào viết lại kém vài cửa sổ bình thường thì ngưỡng bị đẩy cao. Dù vì sao, đây là một cách hỏng của ngưỡng trên sai số tái tạo: thứ chưa từng thấy không tự động vượt ngưỡng.

**D1 sai.** Trung vị cột tấn công không đi theo $H$: $H=4$ thấp hơn $H=2$ và $H=16$. Đáng ngại hơn là cái ngoặc. Với $H=4$, seed tệ nhất chỉ bắt 2,8% chuỗi tấn công, seed tốt nhất 99,9%. Cùng kiến trúc, cùng cách sinh dữ liệu, khác khởi tạo và mẫu.

“Một lần chạy thì tôi được cái nào trong khoảng đó?” Huy hỏi.

“Không biết trước,” Minh đáp. “Muốn biết phải có chuỗi tấn công để thử, mà thật thì mình không có.”

Cậu mở phần học tiếp tới 120 epoch.

| Trung vị (thấp–cao) | Cờ tấn công, 60 epoch | Cờ tấn công, 120 epoch | Cờ quy trình mới, 60 | Cờ quy trình mới, 120 |
|---|---|---|---|---|
| $H=2$ | 99,9% (90,9–100) | 99,7% (2,1–100) | 16,1% (4,3–88,7) | 9,4% (0,9–36,3) |
| $H=4$ | 93,8% (2,8–99,9) | 80,8% (1,4–99,7) | 11,3% (0,5–88,6) | 10,1% (0,1–90,4) |
| $H=16$ | 99,4% (30,0–99,9) | 99,4% (29,6–100) | 12,3% (3,0–87,5) | 11,9% (3,2–84,2) |
| $H=64$ | 89,5% (6,8–99,1) | 89,1% (6,0–98,8) | 2,4% (0,5–8,2) | 1,9% (0,5–9,4) |

$H=16$ và $H=64$ gần như đứng yên. $H=4$ thì không, và $H=2$, dòng trông ổn nhất ở 60, giữ trung vị nhưng có seed tụt từ 90,9% xuống 2,1%. Con số của các mạng hẹp còn phụ thuộc chỗ dừng, mà chỗ dừng thì chúng tôi chọn trước khi nhìn, không có tập validation.

Còn dòng Huy để ý là “đếm theo vị trí”. Nó không huấn luyện, bắt từ 99,9% trở lên ở mọi seed, và cờ quy trình mới ngang các mạng hẹp. Lab này dễ cho nó: dữ liệu vốn là mẫu cố định theo vị trí cộng nhiễu độc lập. Trên bài này, autoencoder chưa cho chúng tôi lý do nào để bỏ phép đếm.

“Cột cuối là việc của tôi,” Huy nói. “Quy trình export mới, hợp lệ. Mạng hẹp thì có seed bắt tôi xem gần chín phần mười số cửa sổ đó, mạng rộng thì tha gần hết. Vậy tôi muốn nó giỏi hay dở?”

“Em đoán mạng rộng tha là vì chép được,” Minh nói. Đó mới là giả thuyết.

Câu đó không có đáp án trong điểm số. Điểm chỉ tách được theo ô: tám số hạng $-\ln \hat p_i$ cho biết ô nào bị viết lại kém, để người trực mở đúng dòng log. Nó không cho biết vì sao dòng đó khác, và ai được phép làm việc đó.

Minh quay sang câu cuối của mình hôm qua. “Vậy nó học được điều đáng giá không? Ở $H=2$, nó viết lại đúng 90,9% ô của cửa sổ bình thường mới mà gần như không chép cửa sổ ngẫu nhiên. Em hiểu là nó đã học bốn quy trình.”

“Trong lab này, với encoder nối đầy đủ,” tôi nói. “Còn câu về tám bộ lọc tích chập của cậu: chúng tôi chưa chạy bản tích chập, nên bộ lọc sẽ học gì khi phải dựng lại thì vẫn để ngỏ.”

## Đổi cách ép: khử nhiễu và mã thưa

“Thu hẹp mã không phải cách duy nhất chống chép,” tôi nói. **Denoising autoencoder** làm hỏng đầu vào thành $\tilde x$ rồi bắt mạng dựng lại bản sạch, tức giảm $L\big(x,\,g_\theta(f_\phi(\tilde x))\big)$. Chép nguyên $\tilde x$ sang đầu ra giờ bị phạt. Trong lab, mỗi ô của đầu vào lúc học bị thay ngẫu nhiên với xác suất 0,3, kể cả khi trùng token cũ.

**Sparse autoencoder** giữ mã rộng nhưng phạt việc bật nhiều đơn vị, chẳng hạn $L+\lambda\sum_i\lvert z_i\rvert$. Với ReLU, phạt này đẩy nhiều $z_i$ về đúng 0. Lab dùng $\lambda=0{,}3$ và chặn độ dài mỗi cột trọng số decoder ở 4, để mạng không lách bằng cách thu nhỏ $z$ rồi phóng to decoder.

| $H=64$ | Ô đúng: ngẫu nhiên | Đơn vị bật | Cờ tấn công, 60 epoch | Cờ tấn công, 120 epoch | Cờ quy trình mới, 60 |
|---|---:|---:|---|---|---|
| Thường | 0,677 | 59,1 | 89,5% (6,8–99,1) | 89,1% (6,0–98,8) | 2,4% (0,5–8,2) |
| Khử nhiễu | 0,330 | 30,2 | 96,0% (75,0–99,4) | 93,7% (6,0–99,5) | 2,8% (0,1–9,7) |
| Thưa | 0,284 | 3,8 | 100% (98,2–100) | 100% (98,7–100) | 27,8% (8,7–89,8) |

Cả hai bớt chép rõ rệt, và ở 120 epoch tỷ lệ ô đúng ngẫu nhiên vẫn vậy. Độ ổn định thì khác. Ở 60 epoch khử nhiễu trông ít phụ thuộc seed; ở 120, seed tệ nhất của nó chỉ còn 6,0%, ngang bản thường. Trong lab này chỉ bản thưa giữ được, và nó trả giá ở cột quy trình mới. Dòng khử nhiễu cũng không ủng hộ câu Minh đoán: chép ít hơn hẳn mà vẫn chỉ cờ 2,8% quy trình mới, nên riêng chuyện chép chưa giải thích được vì sao mạng rộng tha. Hai giá trị 0,3 được đặt một lần, không dò, nên bảng này không xếp hạng hai kỹ thuật. Và nhiễu khi khử nhiễu là một giả định: nếu thứ bị làm hỏng lại đúng là tín hiệu cần thấy, ta đang dạy mạng bỏ qua nó.

## Dạy nhầm

Phương đọc lại chữ “bình thường” trong bảng rổ. “600 cửa sổ học của em sạch vì em sinh ra chúng. Ngoài đời tôi chỉ biết là chưa ai cờ chúng. Nếu kẻ đó đã ở trong ấy thì sao?”

Minh trộn thêm vào tập học 6 cửa sổ của chính chuỗi tấn công, khoảng 1%, rồi thử 30. Ngưỡng vẫn lấy trên tập hiệu chuẩn sạch.

| Tỷ lệ chuỗi tấn công bị cờ (trung vị) | Học sạch | Lẫn 6 | Lẫn 30 |
|---|---:|---:|---:|
| Autoencoder, $H=4$ | 93,8% | 0,2% | 3,4% |
| Đếm theo vị trí | 100% | 100% | 98,3% |
| Bigram | 99,6% | 92,7% | 8,7% |
| Cửa sổ gần nhất | 100% | 2,5% | 1,7% |

Sáu cửa sổ là đủ. Ở cả mười seed, mạng lẫn 6 cửa sổ bắt không quá 9,8% chuỗi tấn công. Mạng viết lại đúng 79% số ô của chuỗi tấn công, trong khi học sạch chỉ 9,5%, nên điểm tụt xuống dưới ngưỡng: với nó chuỗi đó đã thành một quy trình thứ năm. Phép đếm theo vị trí chịu được vì thêm ít mẫu như vậy đổi tần suất ở từng ô không nhiều; “cửa sổ gần nhất” thì chỉ cần một bản đã lưu là tha cả họ.

**D3 cũng sai**, theo hai đường: có seed học sạch vẫn gần như không bắt, và chỉ 1% tập học lẫn chuỗi đó là cả mười seed gần như bỏ qua nó.

Chuyện autoencoder đôi khi dựng lại cả mẫu bất thường không riêng của lab này: Gong và cộng sự nêu đúng điểm đó khi đề xuất một biến thể có bộ nhớ, rằng mạng có khi tổng quát tốt đến mức tái tạo tốt cả bất thường và làm lọt.

“Còn một trường hợp không cần nhiễm bẩn,” tôi nói, chỉ vào dòng S3 cũ trên mép bảng. Giả sử ai đó cầm một token dịch vụ hợp lệ và chạy đúng một quy trình export quen thuộc. Cửa sổ token của họ trùng cửa sổ của tác vụ thật, nên mọi hàm chỉ đọc cửa sổ đó, kể cả autoencoder, cho hai bên cùng một điểm. Muốn tách phải có thứ nằm ngoài token: máy nào, phiên nào, có phiếu hay không. Đây là suy luận về đầu vào, không phải điều chúng tôi biết về S3.

## VAE: mã là một phân phối

“Autoencoder cho mỗi cửa sổ một điểm mã,” Linh nói, “nhưng không cho tôi một cái nền để hỏi mã này lệch bao xa. Tôi muốn có nền.”

Ý của bản cô muốn thử: thay vì ghim mỗi cửa sổ vào một điểm, mạng đặt cho nó một đám nhỏ trong latent space, và bị phạt khi đám đó rời xa một đám nền chung. **Variational autoencoder** (VAE) không cho encoder xuất một mã, mà xuất một phân phối trên mã: trung bình $\mu$ và phương sai $\sigma^2$ cho từng chiều,

$$
q_\phi(z\mid x)=\mathcal N\big(\mu(x),\,\mathrm{diag}\,\sigma^2(x)\big),\qquad z=\mu+\sigma\odot\epsilon,\quad \epsilon\sim\mathcal N(0,I).
$$

Công thức thứ hai là **reparameterization**: phần ngẫu nhiên nằm trong $\epsilon$, nên gradient vẫn đi ngược được qua $\mu$ và $\sigma$. Gọi $p_\theta(x)$ là xác suất mô hình gán cho cả cửa sổ $x$; nó khó tính trực tiếp, nên mục tiêu cần làm lớn là một chặn dưới của $\log p_\theta(x)$, gọi là ELBO:

$$
\mathrm{ELBO}=\mathbb E_{q_\phi(z\mid x)}\big[\log p_\theta(x\mid z)\big]-\mathrm{KL}\big(q_\phi(z\mid x)\,\Vert\,\mathcal N(0,I)\big).
$$

![Sơ đồ VAE: encoder 32 ReLU xuất mu và log phương sai, z bằng mu cộng sigma nhân nhiễu epsilon, decoder 32 ReLU dựng lại; loss gồm lỗi tái tạo cộng beta lần KL.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/6ce0b2d0-f981-411d-aa52-9866f013feb1.png)

*Hình 26.3. Kiến trúc VAE dùng trong lab.*

Hạng đầu là tái tạo. Hạng sau kéo phân phối của mã về chuẩn tắc, và với Gaussian chéo nó có dạng đóng

$$
\mathrm{KL}=\frac12\sum_i\big(\mu_i^2+\sigma_i^2-\ln\sigma_i^2-1\big).
$$

Minh tính thử $\mu=(0{,}2;\,-0{,}1)$, $\sigma^2=(1;\,0{,}5)$: chiều đầu góp $\tfrac12(0{,}04+1-0-1)=0{,}02$, chiều sau $\tfrac12(0{,}01+0{,}5+0{,}693-1)=0{,}102$, tổng $\mathrm{KL}\approx 0{,}122$. KL đo phân phối mã của cửa sổ này lệch khỏi phân phối nền bao nhiêu, tính bằng nat (đơn vị khi dùng $\ln$). Nó không phải khoảng cách đối xứng, cũng không phải xác suất.

Lab đảo dấu để thành mất mát cần giảm, và thêm một hệ số:

$$
\mathcal L=-\ln p_\theta(x\mid z)+\beta\,\mathrm{KL}\big(q_\phi(z\mid x)\,\Vert\,\mathcal N(0,I)\big),
$$

với $z$ rút một lần cho mỗi lượt học; $\beta=1$ là đúng ELBO đổi dấu. Mạng có cỡ 64-32-2-32-64, tức mã hai chiều.

“Núm nào ở đây?” Nam hỏi.

“$\beta$,” Minh đáp. Bowman và cộng sự, khi làm VAE cho câu văn, mô tả một cách hỏng: mô hình đưa $q(z\mid x)$ về đúng phân phối nền, KL bằng 0, và decoder làm việc không cần mã. Người ta gọi đó là **posterior collapse**. Cậu chạy bốn giá trị, và lúc chấm thì lấy $z=\mu$, không rút nhiễu.

| $\beta$ | Cross-entropy trên cửa sổ bình thường | KL (nat) | Cờ tấn công theo cross-entropy | Cờ quy trình mới |
|---:|---:|---:|---|---:|
| 0,1 | 3,66 | 4,40 | 99,2% (8,1–99,8) | 6,2% |
| 1 | 3,58 | 1,96 | 100% (99,7–100) | 25,5% |
| 4 | 8,92 | 0,0005 | 100% (99,7–100) | 13,1% |
| 10 | 8,95 | 0,00001 | 100% (99,7–100) | 13,2% |

Ở $\beta=4$ và 10, KL gần như biến mất và cross-entropy nhảy từ khoảng 3,6 lên 8,9: mã không còn chở thông tin đáng kể nào, mạng chỉ còn đoán theo từng vị trí. Vậy mà cột tấn công vẫn đẹp. Ba con số của dòng $\beta=4$ (tấn công 100%, quy trình mới 13,1%, ngẫu nhiên 98,2%) đi sát dòng đếm theo vị trí (100%, 11,3%, 98,3%).

“Nghĩa là em có thể khoe một VAE bắt 100% mà thực ra nó đã hỏng,” Minh nói chậm.

“Nên phải in KL ra cạnh điểm,” Linh đáp. Cô cũng bắt cậu thử chấm bằng riêng KL: ở $\beta=1$ trung vị bắt 87,9%, nhưng có seed chỉ 2,6%. Cross-entropy, KL và tổng của chúng là ba điểm số khác nhau; đổi điểm số là đổi thứ người trực nhìn thấy.

Rồi tới phần 120 epoch, và nó không đứng yên:

| Trung vị (thấp–cao) | 60 epoch | 120 epoch |
|---|---|---|
| $\beta=0{,}1$: cross-entropy bình thường | 3,66 | 4,38 |
| $\beta=0{,}1$: cờ tấn công theo cross-entropy | 99,2% (8,1–99,8) | 88,3% (2,0–99,1) |
| $\beta=1$: cờ tấn công theo cross-entropy | 100% (99,7–100) | 100% (97,6–100) |
| $\beta=1$: cờ tấn công theo KL | 87,9% (2,6–100) | 54,4% (0,3–99,3) |
| $\beta=4$: cờ tấn công theo cross-entropy | 100% (99,7–100) | 100% (99,9–100) |
| $\beta=10$: cờ tấn công theo cross-entropy | 100% (99,7–100) | 100% (99,9–100) |

Đứng vững nhất lại là hai cấu hình đã sụp.

## Còn lại gì

Nam hỏi cái nào đưa vào AEGIS. “Chưa cái nào,” tôi nói. Không có gì được duyệt, AEGIS vẫn chỉ đọc. Vào danh sách so sánh, Minh chỉ ghi thêm hai việc mà các lần trước chưa có: chủ động trộn mẫu đáng ngờ vào tập “bình thường” để xem điểm sụp ở tỷ lệ nào, và với VAE thì in KL cạnh điểm.

Phương chỉ vào việc thứ nhất. “Trộn thử thì biết mạng nhạy tới đâu. Nó không cho em biết tập thật đang lẫn gì.”

Minh gật, rồi gạch chân câu đó mà không viết được dòng trả lời.

Cậu nhìn lại lệnh chạy lab. “Cả buổi nay mạng nào của em cũng học từ con số không, trên 600 cửa sổ. Ngoài kia có những mô hình đã đọc rất nhiều văn bản rồi. Nếu em giữ nguyên một mô hình như vậy, chỉ thêm và chỉnh một phần rất nhỏ tham số, nó có phân loại được dòng log không? Tốn bao nhiêu, và thứ em đưa vào học có bị nó nhả ra không?”

“Phân loại thì phải có nhãn,” Phương nhắc.

“Vâng. Nhãn em sẽ lại phải tự sinh,” Minh nói. “Mà dữ liệu tự sinh dễ nghiêng về một phía, như bài hôm nay nghiêng về phép đếm. Lần này em viết baseline trước, rồi mới mở mô hình ra.”
