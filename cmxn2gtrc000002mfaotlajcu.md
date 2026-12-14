---
title: "Chương 24: Neuron, gradient và lan truyền ngược"
datePublished: 2026-12-14T09:24:53.492Z
cuid: cmxn2gtrc000002mfaotlajcu
slug: ai-for-cybersecurity-son-45ch-v4-ch024
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2b6bd06e-e6fb-4377-b629-0a7ee292cbce.png
tags: ai, machine-learning, cybersecurity

---

## Một cột cho thứ tự

Sáng thứ Hai 25/5, Minh đã viết sẵn hai dòng lên bảng, ngay dưới câu Huy bỏ lại hôm thứ Sáu. Dấu chấm là ô trống, A là một lần xác thực thất bại, D là một lần tra tên miền hiếm, P là một lần gọi export:

```text
..ADP....
..PAD....
```

“Em thêm cột là xong,” cậu nói. “Vị trí sự kiện đầu, vị trí cuối, khoảng cách nhỏ nhất và lớn nhất.”

Tôi bảo cậu điền. Cả hai dòng có một A, một D, một P; sự kiện đầu ở ô 2, cuối ở ô 4, tính từ 0; mọi khoảng cách bằng 1. Hai hàng số trùng nhau hoàn toàn. Một phép gộp đã cho hai cửa sổ cùng một vector thì mô hình đứng sau không còn gì để tách chúng ra.

“Thì thêm cột ‘A đứng trước D’,” Minh nói.

“Cột đó tách được cặp này,” tôi đáp. “Cậu viết nó vì đã nhìn thấy mẫu. Kiểu mới anh Huy lo là kiểu chưa ai nhìn thấy để mà đặt tên cột.”

Huy kéo ghế. “Vậy cho tôi xem cái máy tự đặt cột. Và nó tốn gì.”

Linh đòi chốt dữ liệu trước. Ca Asterion chưa có lấy một dòng dương được xác nhận, nên mọi thứ hôm nay là do chúng tôi sinh bằng code: cửa sổ 10 ô, một mẫu ba sự kiện liền nhau, và mỗi ô ngoài mẫu có 15% khả năng chứa một sự kiện ngẫu nhiên. Lớp dương có đúng thứ tự A → D → P. Lớp âm có ba sự kiện ấy theo một trong năm thứ tự còn lại, và không chỗ nào trong cửa sổ có A-D-P liền nhau. Hai lớp dùng cùng một rổ sự kiện, nên đếm không giúp được gì. Đó là chủ ý.

## Một neuron là thứ cậu đã chạy

Đơn vị tính nhỏ nhất của mạng, gọi là **neuron**, nhận một vector $x$, tính tổng có trọng số rồi đưa qua một **hàm kích hoạt** $\phi$:

$$
h=\phi\left(w^{\top}x+b\right).
$$

Lấy $\phi$ là sigmoid thì đây chính là logistic regression Minh đã huấn luyện hôm 14/5. Một neuron chỉ dựng được một đường biên phẳng. Linh cho bài nhỏ nhất làm lộ điều đó: hai cờ 0/1, “đăng nhập từ máy lạ” và “dùng tài khoản dịch vụ”, với quy ước giả định là chỉ khi **đúng một** cờ bật mới đáng xem. Đây là XOR.

Minh thử bằng vét cạn: 729 bộ $(w_1,w_2,b)$ trên lưới từ −2 đến 2, bước 0,5. Bộ tốt nhất đúng 3 trên 4 trường hợp. Lưới chỉ là minh họa; lý do nằm trong bốn bất đẳng thức. Muốn đúng cả bốn thì cần $b<0$, $w_1+b>0$, $w_2+b>0$ và $w_1+w_2+b<0$. Cộng hai bất đẳng thức giữa được $w_1+w_2+b>-b>0$, trái với cái cuối.

Cách ra khỏi đó là đặt một lớp neuron ở giữa. Hàm kích hoạt quen dùng cho lớp giữa là **ReLU**, $\phi(a)=\max(0,a)$. Hai đơn vị đặt tay, $h_1=\max(0,x_1+x_2)$ và $h_2=\max(0,x_1+x_2-1)$, cộng một đầu ra $h_1-2h_2-0{,}5$, cho bốn điểm $-0{,}5;\ 0{,}5;\ 0{,}5;\ -0{,}5$: đúng cả bốn.

Xếp các lớp như thế được **MLP** (multilayer perceptron):

$$
a^{(l)}=W^{(l)}h^{(l-1)}+b^{(l)},\qquad h^{(l)}=\phi\left(a^{(l)}\right).
$$

Bỏ $\phi$ đi thì nhiều lớp nhân ma trận gộp lại vẫn là một phép nhân ma trận cộng một vector, và đường biên lại phẳng. Lớp giữa chính là chỗ “cột mới” được tạo ra: mỗi đơn vị ẩn là một cột mà không ai đặt tên.

## Sai số đi ngược

“Không ai đặt tên thì ai chỉnh nó?” Huy hỏi. “Nhãn chỉ nằm ở đầu ra.”

Với một neuron, Minh đã biết đáp án: đạo hàm của mất mát log theo logit $z$ (tổng trước sigmoid) là $\hat y-y$, rồi nhân với đầu vào. Trọng số của đơn vị ẩn thì không có sai số riêng. Chain rule cho nó một phần sai số của đầu ra. Với đầu ra $z=\sum_j v_jh_j+c$:

$$
\delta=\hat y-y,\qquad \delta_j=\delta\,v_j\,\mathbf 1[a_j>0].
$$

$\delta_j$ là sai số quy về đơn vị ẩn $j$. Đơn vị ấy góp bao nhiêu vào đầu ra ($v_j$), và nó có đang mở hay không ($a_j>0$). Gradient của hàng trọng số ẩn là $\delta_j x$, của bias ẩn là $\delta_j$, của $v_j$ là $\delta h_j$. **Lan truyền ngược** (back-propagation) là tính các số này một lượt từ đầu ra về đầu vào và dùng lại kết quả trung gian. Nó chỉ là cách lấy gradient; việc đổi trọng số thuộc về bộ tối ưu.

Tôi đặt số cho Minh: $x=(1;2)$, $y=1$, hai đơn vị ẩn có hàng trọng số $(0{,}5;\,-0{,}25)$ và $(-0{,}75;\,0{,}25)$, bias $(0{,}25;\,0{,}1)$, đầu ra $v=(1;\,-1)$, $c=-0{,}2$.

![Sơ đồ tính trên ví dụ bịa. Chiều xuôi: đầu vào 1 và 2; đơn vị ẩn một có a bằng 0,250 và h bằng 0,250; đơn vị ẩn hai có a bằng âm 0,150 nên h bằng 0; đầu ra có z bằng 0,050 và xác suất 0,512. Chiều ngược: sai số đầu ra âm 0,488 truyền nguyên về đơn vị một, đơn vị hai nhận 0.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2b6bd06e-e6fb-4377-b629-0a7ee292cbce.png)

*Hình 24.1. Chiều xuôi và chiều ngược trên một mạng hai đơn vị ẩn. Ví dụ số tự đặt.*

Trên hình, đọc số xanh từ trái sang để có dự đoán, rồi số đỏ từ phải về. Gradient của hàng trọng số thứ nhất là $(-0{,}4875;\,-0{,}9750)$; cả hàng thứ hai lẫn bias của nó bằng 0. Minh nhích từng tham số trong chín tham số một đoạn $\pm10^{-6}$ và đo độ dốc bằng sai phân: lệch so với công thức dưới $10^{-6}$. Một bước $\eta=0{,}1$ đưa $z$ từ 0,05 lên 0,398, $\hat y$ từ 0,512 lên 0,598, mất mát từ 0,668 xuống 0,514.

Cả quá trình học chỉ là lặp chỗ đó:

```text
khởi tạo trọng số ngẫu nhiên nhỏ
lặp mỗi epoch (một lượt qua cả tập học):
    g = 0
    với mỗi cửa sổ (x, y):
        xuôi:   a = W x + b ; h = ReLU(a) ; p = sigmoid(v·h + c)
        ngược:  d = p - y ; d_j = d * v_j * [a_j > 0]
        cộng vào g: d*h cho v, d cho c, d_j*x cho hàng W_j, d_j cho b_j
    cập nhật tham số theo g / số cửa sổ
```

Huy chỉ vào ô xám. “Đơn vị hai chết rồi?”

“Mới im với một dòng này,” tôi nói. “Gọi là chết khi nó âm với mọi dòng đang học: ReLU ở phía âm có độ dốc 0, nên gradient không tới được để kéo nó dậy.”

Minh hỏi sang chuyện khác. “Khởi tạo tất cả bằng nhau cho công bằng được không?” Cậu cho 16 đơn vị ẩn cùng một giá trị ban đầu rồi học 100 bước. Sau đó cả 16 hàng trọng số vẫn là một hàng. Giống nhau từ đầu thì nhận cùng gradient và mãi giống nhau; khởi tạo ngẫu nhiên là để phá thế đối xứng ấy.

Cậu cũng hỏi sao lớp giữa không dùng luôn sigmoid. Độ dốc của sigmoid cao nhất là 0,25 tại $z=0$, còn 0,105 tại $z=2$, 0,0066 tại $z=5$. Bốn lớp sigmoid nối nhau, ngay ở điểm tốt nhất, góp một tích độ dốc không quá 0,0039, chưa tính trọng số.

## Đếm, duỗi phẳng, hay trượt

Giờ tới dữ liệu chuỗi. Minh mã hóa mỗi ô thành ba bit (A, D, P), duỗi 10 ô thành 30 số, đưa vào MLP có 16 đơn vị ẩn: $30\times16+16+16+1=513$ tham số.

Tôi đề nghị thêm một đối thủ. Một **bộ lọc** $k$ chỉ nhìn ba ô liền nhau, rồi trượt cùng bộ trọng số ấy dọc cửa sổ:

$$
s_t=b+\sum_{i=0}^{2}\sum_{c=1}^{3}k_{i,c}\,x_{t+i,c}.
$$

Đầu ra của bộ lọc là giá trị lớn nhất của $\max(0,s_t)$ trên mọi $t$ từ 0 đến 7: không đệm, nên chỉ có tám vị trí đủ ba ô. Thư viện gọi phép trượt này là tích chập (convolution), và mạng dựng từ nó là CNN một chiều. Gradient đi ngược về đúng vị trí đã thắng phép lấy max. Tám bộ lọc và một đầu ra cần $8\times 9+8+8+1=89$ tham số. Mốc so sánh là logistic trên ba số đếm, 4 tham số.

Mỗi mô hình học 200 cửa sổ, 200 lần cập nhật bằng Adam (một bộ tối ưu, nói kỹ ở dưới), rồi thi trên 1.000 cửa sổ mới. Linh không nhận một lần chạy: mỗi dòng là trung vị của 20 seed, kèm thấp nhất và cao nhất. Seed đổi cả dữ liệu lẫn trọng số ban đầu. Lịch là 180 bước với cỡ bước 0,02, rồi khởi động lại Adam cho 20 bước cuối với 0,002. Trong 20 bước nhỏ ấy, mất mát học của mọi lần chạy đổi không quá 0,003.

| Accuracy trên cửa sổ mới | Đếm (4) | MLP (513) | Bộ lọc (89) |
|---|---:|---:|---:|
| Mẫu ở bất kỳ ô nào | 0,503 (0,472–0,520) | 0,932 (0,899–0,958) | 0,995 (0,975–1,000) |
| Học mẫu bắt đầu ở ô 0–3, thi ô 4–7 | 0,493 (0,459–0,527) | 0,403 (0,332–0,483) | 0,986 (0,889–1,000) |

Đếm đứng quanh 0,5 như đã định. MLP, không ai bảo nó thứ tự là gì, tự đạt 0,93. Đó là câu trả lời cho Huy: cột về thứ tự được học ra từ nhãn.

Hàng dưới khác hẳn. MLP vẫn đúng 100% tập học, rồi sang các ô muộn thì thấp hơn cả tung đồng xu. Trọng số của nó gắn với từng ô: học mẫu ở ô 1 không dạy gì cho ô 6. Vì sao nó xuống **dưới** 0,5 thì chúng tôi chưa truy. Bộ lọc dùng một bộ trọng số ở mọi ô nên mang được mẫu sang chỗ mới; phần đó do kiến trúc cho sẵn. Một giả định cài vào kiến trúc từ trước khi thấy dữ liệu như vậy gọi là **inductive bias**; ở đây là “mẫu cục bộ ở đâu cũng là mẫu ấy”. Phần đo được là nó phân loại đúng, dù có seed chỉ đạt 0,889.

“Có lúc vị trí mới là thứ tôi cần,” Huy nói. “A-D-P ngay ô đầu sau khi đổi mật khẩu khác với A-D-P lúc nào đó.”

Minh sinh bài thứ ba: cả hai lớp đều có A-D-P đúng thứ tự, dương khi nó bắt đầu ở ô 0, âm khi bắt đầu từ ô 3 trở đi. Lấy max thì vứt mất $t$, nên theo sơ đồ, bộ lọc phải đoán mò. Cậu chạy: MLP 0,999, bộ lọc 0,992.

“Sơ đồ nói max không giữ vị trí,” Linh bảo. “Con số nói khác. Tìm xem nó lọt vào bằng đường nào.”

Minh liệt kê các cửa sổ ba ô. Một bộ lọc bắt “A ở ô giữa, D ở ô cuối” chỉ bật được khi trước A còn ít nhất một ô. Mẫu nằm ở ô 0 không bao giờ làm nó bật, trừ khi nhiễu tình cờ dựng thêm một cặp A-D ở chỗ khác. Vậy max không cần giữ $t$: chỉ việc bộ lọc ấy **có** bật hay không đã nói mẫu có nằm sát đầu hay không. Đó mới là một cách giải thích. Để thử, cậu cho cửa sổ trượt quấn vòng, hết ô 9 thì nối sang ô 0, tức là xóa hai cái mép. Accuracy còn 0,499 (0,476–0,525).

“Max bỏ vị trí,” cậu ghi, “nhưng mép thì không.” Linh thêm một dòng bên cạnh: đừng tin một tính bất biến chỉ vì sơ đồ hứa; dựng đối chứng.

## Cùng một mạng, sáu cách đi

Nam nãy giờ chỉ quan tâm một việc. “Chạy lại tháng sau có ra cùng mô hình không?”

“Cùng seed, cùng dữ liệu, cùng máy thì lab chạy lại cho tệp số giống từng byte,” Minh đáp. “Đổi seed thì không: ở bảng trên MLP dao động từ 0,899 đến 0,958. Còn tháng sau dữ liệu đã khác, nên chuyện giống từng byte không hứa gì cho anh.”

Rồi cậu giữ nguyên MLP và bài đầu, chỉ đổi cách cập nhật và cỡ bước $\eta$. “Xuống dốc thường” là trừ $\eta$ lần gradient. Gọi $\theta$ là một tham số bất kỳ của mạng và $g_t$ là gradient của nó ở bước $t$. **Momentum** cộng dồn thêm 0,9 lần hướng đi trước đó:

$$
b_t=0{,}9\,b_{t-1}+g_t,\qquad \theta_t=\theta_{t-1}-\eta\,b_t.
$$

**Adam** giữ trung bình trượt $m_t$ của gradient và $r_t$ của bình phương gradient, bù phần lệch do cả hai bắt đầu từ 0, rồi chỉnh bước cho từng tham số:

$$
m_t=0{,}9\,m_{t-1}+0{,}1\,g_t,\qquad r_t=0{,}999\,r_{t-1}+0{,}001\,g_t^2,
$$

$$
\hat m_t=\frac{m_t}{1-0{,}9^t},\quad \hat r_t=\frac{r_t}{1-0{,}999^t},\quad \theta_t=\theta_{t-1}-\eta\,\frac{\hat m_t}{\sqrt{\hat r_t}+10^{-8}}.
$$

Bình phương và căn tính riêng trên từng tham số. Mỗi dòng 20 seed, 200 lần cập nhật.

| Cách cập nhật | $\eta$ | Seed đạt mất mát học < 0,1 | Accuracy test (trung vị) |
|---|---:|---:|---:|
| Xuống dốc thường | 0,02 | 0/20 | 0,569 |
| Xuống dốc thường | 0,5 | 20/20 | 0,895 |
| Xuống dốc thường | 20 | 0/20 | 0,500 |
| Momentum | 0,1 | 20/20 | 0,911 |
| Adam | 0,02 | 20/20 | 0,931 |
| Adam | 1 | 1/20 | 0,601 |

Hàng đầu chưa hỏng, nó chưa tới: trung vị mất mát còn 0,67, sát mức 0,69 của việc luôn nói 0,5. Hàng thứ ba thì hỏng hẳn. Cả 20 seed kết thúc với **mọi** đơn vị ẩn im trên mọi cửa sổ học; mạng trả một số cố định cho mọi đầu vào. Đó là đơn vị chết anh Huy hỏi, chết cả lớp.

“Cái tôi trực được là một dòng log ghi mất mát và số đơn vị im sau mỗi lần học,” Huy nói. “Mạng chết mà vẫn trả điểm thì ba giờ sáng không ai biết.” Bảng này không xếp hạng ba bộ tối ưu: chúng tôi không dò $\eta$ công bằng cho từng cái.

## Thuộc lòng, và dropout

Linh bóp tập học còn 40 cửa sổ, nới lớp ẩn lên 32 đơn vị (1.025 tham số). Đây là quá khớp đã gặp ở bảng $\lambda$, giờ trên một mạng. Cả 20 seed đúng 100% tập học; trên 1.000 cửa sổ mới, trung vị 0,696.

Minh đề xuất **dropout**: khi học, mỗi lần đưa một cửa sổ qua mạng thì tắt ngẫu nhiên từng đơn vị ẩn với xác suất $p$, để các đơn vị bớt dựa dẫm vào nhau. Đơn vị còn lại được nhân $1/(1-p)$; khi dùng thật thì không tắt gì. Ví dụ $h=(0{,}8;\,0{,}4;\,0;\,0{,}2)$, $p=0{,}5$, rút được mặt nạ $(1;0;1;1)$: lớp sau nhận $(1{,}6;\,0;\,0;\,0{,}4)$. Nhân hai là để giá trị kỳ vọng của mỗi đơn vị không đổi. Cậu thử thêm phạt L2, cái hạng $\lambda$ đã quen, lần này phạt cả bias.

| Biến thể, học 40 cửa sổ | Accuracy học | Accuracy test | Mất mát test |
|---|---:|---:|---:|
| Không gì cả | 1,000 | 0,696 | 2,12 |
| Dropout 0,2 | 1,000 | 0,691 | 2,33 |
| Dropout 0,5 | 1,000 | 0,687 | 2,67 |
| L2, $\lambda=0{,}01$ | 1,000 | 0,660 | 0,87 |
| L2, $\lambda=0{,}1$ | 0,875 | 0,570 | 0,68 |

Không biến thể nào hơn “không gì cả” về accuracy trung vị. Dropout 0,5 hơn ở 5 seed, kém ở 15. L2 mạnh hạ mất mát test nhưng làm mạng đoán tệ đi.

“Dropout hỏng à?” Minh hỏi.

“Trên bài này, 40 cửa sổ, cấu hình này, nó không cứu,” tôi nói. Bài báo của Srivastava và cộng sự báo cáo nó giảm quá khớp rõ trên các bộ dữ liệu của họ. Một kết quả ở đó không phải lời hứa cho chỗ này.

Cậu mở đường cong. Nét đứt là tập học, nét liền là một tập validation 200 cửa sổ, tách riêng khỏi 1.000 cửa sổ thi.

![Đường mất mát theo epoch, trung vị 20 seed, dữ liệu tổng hợp. Với cả hai cấu hình, mất mát trên tập học về gần 0 trong khoảng 50 epoch. Trên tập validation, mất mát chỉ giảm nhẹ ở khoảng epoch 10 rồi tăng: không dropout lên khoảng 2,1, dropout 0,5 tăng chậm hơn lúc đầu nhưng vượt lên khoảng 2,7 ở epoch 300.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/247d576f-fabb-46ca-b2b8-8b2b4e97636c.png)

*Hình 24.2. Mất mát theo epoch trên tập học và tập validation, có và không dropout. Dữ liệu tổng hợp, chạy cục bộ.*

“Dừng ở đáy đường liền,” Minh nói. Đó là **early stopping**. Trên cấu hình không dropout, cậu cho mỗi seed dừng ở đáy validation của chính nó, chỉ ghi ở epoch 1 rồi mỗi 10 epoch; điểm dừng trung vị là epoch 10. Trung vị mất mát test còn 0,687, nhưng accuracy cũng chỉ 0,604, thấp hơn khi học hết 300 epoch. Mạng dừng sớm nói rất dè: 0,687 gần như mức luôn đoán 0,5. Chọn theo mất mát được một mạng ít nói sai to hơn, không được một mạng phân biệt tốt hơn.

Huy hỏi cái gì thì cứu. Minh giữ nguyên mạng, không dropout, chỉ thêm cửa sổ học: 40 cho 0,696, 100 cho 0,843, 200 cho 0,930, 400 cho 0,974.

“Tức là phải mua nhãn,” Huy nói. “Mà ca Asterion vẫn chưa có dòng dương nào để mua,” Phương nói.

## Ghi gì lại

Tuấn không dự, nên không có gì được duyệt. AEGIS vẫn chỉ đọc. Minh viết bốn dòng đề xuất cho bất kỳ mạng nào muốn vào so sánh sau này:

- Đứng cạnh baseline đếm, trên cùng cách chia theo thời gian và thực thể đã chốt.
- Báo cáo trung vị và khoảng qua nhiều seed, kèm mất mát học và số đơn vị im.
- Chọn $p$, $\lambda$, số epoch trên validation; tập thi chỉ mở sau đó.
- Nếu nói mạng học được thứ tự hay bỏ qua vị trí, phải có đối chứng: xáo thứ tự, hoặc xóa mép.

Linh khoanh chữ “mép” ở dòng cuối. Bộ lọc hôm nay rộng ba, nên nó chỉ nhìn ba ô; chồng thêm một lớp rộng ba nữa thì nhìn được $1+2+2=5$.

Minh nhìn lại hai dòng A-D-P trên bảng. “Ở đây mỗi ô cách nhau đều. Log thật thì một ô là một sự kiện hay một giây? Một sự kiện đến muộn thì nằm ở ô nào? Và ở hai đầu chuỗi, em đệm gì để mép không mách nước?”

Không câu nào trong đó có đáp án từ cửa sổ 10 ô tự sinh. Muốn trả lời phải đặt bộ lọc lên một chuỗi log có dấu thời gian, và xem nó được phép nhìn tới đâu.
