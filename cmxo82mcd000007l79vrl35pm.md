---
title: "Chương 21: Từ một Neuron đến mạng lưới dự báo"
datePublished: 2026-12-15T04:49:34.590Z
cuid: cmxo82mcd000007l79vrl35pm
slug: predictive-healthcare-ch021
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Câu hỏi mới sau những đường CUSUM

Cuối buổi tối cuối tháng Mười, tôi lau một nửa đường EWMA trên bảng nhưng để lại những con số ở mép phải. Chúng giống như một câu hỏi chưa chịu rời đi. Ở cuối buổi trước, những detector của chúng tôi đã cộng dồn theo thời gian bằng các thống kê được thiết kế riêng cho từng kênh. Minh đứng cạnh bảng, vẫn cầm chiếc bút xanh, kéo câu hỏi ấy sang phía mạng nơ-ron:

“Nếu detector đã biết tích lũy theo thời gian bằng thống kê thủ công, liệu một mạng có thể tự học việc tích lũy ấy trực tiếp từ các chuỗi không? Và nếu nó nói ra một xác suất, làm sao biết nó đã học chứ không chỉ tính một công thức?”

Tôi nhìn những dấu tích còn lại của CUSUM rồi vẽ chín ô trống.

“Ta chưa mở framework,” tôi nói. “Trước hết phải làm một mạng nhỏ đến mức mọi cạnh đều đọc được bằng mắt.”

Tôi chọn một bài toán có hai đầu vào, hai nút ẩn và một đầu ra. Trọng số, bias, nhãn và bốn mẫu dạy đều được đặt để kiểm tra bằng tay. Chúng không phải kết quả trên bệnh nhân hay hiệu năng của PC001.

Minh cười. “Lại thêm một ví dụ tách riêng nữa à?”

“Đúng, và phải ghi rõ ranh giới.” Tôi nhắc rằng bài này không dùng lại bốn điểm PCA, bốn hàng logistic, các thẻ cây quyết định hay chuỗi Phase I–monitoring vừa tính. Đây là một bài toán mới, do chúng tôi tự đặt ra để kiểm tra thuật toán và suy luận từ công thức. Những con số ấy không phải dữ liệu của bệnh nhân, cảm biến hay PC001; cũng không được gọi là hiệu chuẩn (calibration), benchmark hoặc ngưỡng chăm sóc.

Linh kéo ghế tới sát bảng. “Và quy ước shape trước khi tính. Nếu không, một phép chuyển vị nhỏ sẽ làm mọi dấu âm trông có vẻ hợp lý.”

Câu nói ấy là lý do tôi thích làm việc với Linh. Cô không cho phép chúng tôi bắt đầu bằng một thư viện rồi đoán xem nó đã làm gì.

## Từ perceptron đến neuron trơn

“Trước khi bàn chuyện tự học,” tôi nói, “ta cần một định nghĩa nhỏ để không đổi nghĩa giữa chừng.” Tên perceptron gắn với bài báo của Rosenblatt (1958); đây chỉ là dẫn chiếu thư mục, không phải dẫn lại nội dung bài báo. Ở đây chúng tôi tự định nghĩa mô hình ngưỡng làm điểm xuất phát: nhận vector `x`, tính tổng có trọng số và bias, rồi dùng ngưỡng để trả lời có/không. Riêng khi tách vai trò bias trong phép ngưỡng, tạm gọi tổng chưa có bias là `z=w^\top x`, điểm trước ngưỡng là

$$
z+b=w^\\top x+b.
$$

“Ta quy ước đầu ra là 1 khi `z+b>0` và 0 khi `z+b\le 0`,” Linh nói, “rồi suy ra ranh giới từ chính định nghĩa ấy.” Cô viết tiếp:

$$
z+b>0\\;\\Longleftrightarrow\\;w^\\top x+b>0,
\\qquad\\text{ranh giới: }w^\\top x+b=0.
$$

`w` là các trọng số, `b` là bias. Từ phương trình ranh giới, đặt `b=0` cho `w^\top x=0`, đi qua gốc; giữ `b` cho phép dịch ranh giới khỏi gốc khi `w` khác vector không. Đầu ra ngưỡng nhảy từ 0 sang 1 thay vì biến đổi trơn.

Từ đây tôi gọi cả điểm affine là `z=w^\top x+b`, giữ nó nhưng thay ngưỡng bằng một hàm kích hoạt trơn để dẫn đạo hàm:

$$
a=\\phi(z)=\\phi(w^\\top x+b).
$$

“Còn câu hỏi của Minh về học thì nằm ở chỗ này,” tôi nói. “Không chỉ cần có trọng số: ta cần đạo hàm để truyền tín hiệu cập nhật. Nếu mọi lớp đều tuyến tính, gom các ma trận lại vẫn chỉ cho một phép biến đổi tuyến tính; nếu có bias thì gom thành một ánh xạ affine. Phi tuyến mới mở ra các ranh giới cong và tương tác phức tạp hơn.”

Minh hỏi: “Vậy activation nào? Tôi muốn một lựa chọn mà ta có thể kiểm tra từng dấu.”

Tôi chia bảng thành ba cột.

### Sigmoid, tanh và ReLU

Sigmoid là

$$
\\sigma(z)=\\frac{1}{1+e^{-z}},
$$

đưa một số thực vào khoảng `(0,1)`, theo quy ước logistic để biểu diễn xác suất lớp 1 trong bài toán nhị phân. “Tôi chọn sigmoid ở cả hidden và output,” tôi nói. “Ta sẽ ghép output với BCE và tự dẫn đạo hàm của cặp đó.”

Để không biến trực giác thành khẩu hiệu, tôi dẫn đạo hàm ngay trên bảng:

$$
\\sigma'(z)=\\frac{e^{-z}}{(1+e^{-z})^2}
 =\\frac{1}{1+e^{-z}}\\left(1-\\frac{1}{1+e^{-z}}\\right)
 =\\sigma(z)(1-\\sigma(z)).
$$

Linh kéo dấu bằng cuối cùng sang cột kế. “Ở hai đầu, đạo hàm tiến về 0: `a` tiến về 1 thì `a(1-a)` tiến về 0; `a` tiến về 0 cũng vậy. Ta vừa tính được điều gì sẽ làm tín hiệu cập nhật yếu đi.”

ReLU đơn giản hơn:

$$
\\operatorname{ReLU}(z)=\\max(0,z).
$$

“Nó giữ phần dương và chặn phần âm,” Minh nói, lấy bút dò hai nhánh của `max`. “Vậy đạo hàm bằng 1 khi `z>0`, bằng 0 khi `z<0`; còn ngay tại 0 ta phải chọn quy ước.” Linh đặt cạnh đó hai giới hạn sigmoid vừa tính và nhắc tanh đối xứng quanh không. Cô gạch dưới nhánh âm của ReLU: một cập nhật có thể khiến neuron không còn kích hoạt trên các mẫu đang xét, nhưng một input âm riêng lẻ chưa đủ để gọi nó là dead-ReLU.

Tôi khoanh sigmoid ở cả hai lớp. “Giữ lựa chọn này để soát phép tính; ghi activation và đạo hàm tại từng nút. Bước kế tiếp là kiểm tra xem gradient có đúng shape khi quay về từng trọng số không.”

## Chốt quy ước shape

Tôi viết quy ước batch-first:

$$
X\\in\\mathbb{R}^{B\\times d},\\quad W\_1\\in\\mathbb{R}^{h\\times d},\\quad b\_1\\in\\mathbb{R}^{h},
$$
$$
Z\_1=XW\_1^\\top+\\mathbf 1\_Bb\_1^\\top,\\quad A\_1=\\phi(Z\_1),
$$
$$
W\_2\\in\\mathbb{R}^{k\\times h},\\quad b\_2\\in\\mathbb{R}^{k},\\quad Z\_2=A\_1W\_2^\\top+\\mathbf 1\_Bb\_2^\\top.
$$

“Mỗi hàng của `X` là một mẫu; mỗi hàng của `W1` là một neuron ẩn,” Linh nói. Với một mẫu, `d=2`, `h=2`, `k=1`: `x` có shape `(2,)`, `W1` là `(2,2)`, `b1` là `(2,)`, `w2` có thể ghi như vector `(2,)`, và đầu ra `z2`, `p` là scalar. Khi chuyển sang batch bốn mẫu, `X` là `(4,2)`, `Z1` và `A1` là `(4,2)`, còn `P` là `(4,1)`. Đây là quy ước thiết kế để kiểm tra phép nhân, không phải layout duy nhất; có thể dùng layout khác nếu nói rõ các phép chuyển đổi.

Minh gõ vào mép bảng: “Vậy tôi giữ vector `(2,)` trong phép tính tay; chỉ khi cần outer product mới viết tường minh thành cột và hàng.”

“Và bias?” Linh hỏi.

“Broadcast theo từng hàng mẫu,” Minh đáp, nhìn công thức `\mathbf 1_Bb_1^\top`. “Tôi sẽ ghi cùng layout, không để người đọc phải đoán.”

Minh ghi các giá trị:

```text
x  = [ 0.500000000, -0.500000000 ]^T, y = 1
W1 = [[ 0.100000000, -0.200000000 ],
      [ 0.300000000,  0.400000000 ]]
b1 = [ 0.100000000, -0.100000000 ]^T
w2 = [ 0.200000000, -0.300000000 ]
b2 =  0.100000000
eta =  0.500000000
```

“Chín tham số,” cậu nói.

“Bốn trong `W1`, hai trong `b1`, hai trong `w2`, một trong `b2`. Đếm trước khi học.”


### Forward: một mẫu đi qua mạng

Tôi viết `z1 = W1 x + b1`.

$$
\\begin{aligned}
z\_{1,1}&=0.1(0.5)+(-0.2)(-0.5)+0.1=0.25,\\\\
z\_{1,2}&=0.3(0.5)+0.4(-0.5)-0.1=-0.15.
\\end{aligned}
$$

Minh giữ bút ở hai kết quả. “Hai scalar từ hai hàng; tôi đưa từng số qua sigmoid trước khi nhân lớp sau.” Vậy `z1=[0.25,-0.15]^T`, và

$$
a\_1=\[\\sigma(0.25),\\sigma(-0.15)\]^T
   =\[0.562176500886,\\;0.462570154656\]^T.
$$

“Giữ nguyên `w2` và `b2`,” tôi nói. “Ta cần đi hết forward trước khi sửa bất kỳ tham số nào.” Đầu ra affine là

$$
z\_2=0.2(0.562176500886)-0.3(0.462570154656)+0.1
    =0.073664253780.
$$

Sigmoid lần nữa cho

$$
p=\\sigma(z\_2)=0.518407740184.
$$

Với nhãn `y=1`, binary cross-entropy của một mẫu là

$$
L=-\[y\\log p+(1-y)\\log(1-p)\]
  =-\\log(0.518407740184)
  =0.656993203146.
$$

Tôi gạch chân `p`, Minh khoanh `L` bên cạnh: một output và một giá trị objective để kiểm tra hướng cập nhật.

Minh nhìn con số gần 0.5. “Nếu tôi chỉ nhìn nó, tôi không biết trọng số nào tạo ra nó.”

“Đúng. Muốn biết tham số nào chịu trách nhiệm, ta đi ngược từ loss.”

Linh không cho tôi lật sang trang kế. “Và loss này đang nói điều gì?”

“Với `y=1`, nó phạt xác suất thấp,” Minh đáp, chỉ vào `-\log(p)`. “Nó không nói mạng đã tốt trên dữ liệu mới.”

“Đó là phạm vi của bài tính,” tôi nói. “Ta kiểm tra hướng của một bước cập nhật, không gắn cho con số `0.656993203146` một ý nghĩa ngoài bài toán đã định.”

## Backpropagation: chain rule có tên trên từng cạnh

Linh vẽ một mũi tên từ `L` về `p`, rồi từ `p` về `z2`. “Đừng viết ngay `p-y`. Hãy cho tôi thấy nó đến từ đâu.”

### Nút đầu ra

Với BCE một mẫu,

$$
\\frac{\\partial L}{\\partial p}=-\\frac{y}{p}+\\frac{1-y}{1-p},
\\qquad
\\frac{\\partial p}{\\partial z\_2}=p(1-p).
$$

Minh nối hai đạo hàm bằng một dấu nhân. “Tôi giữ `y` trong biểu thức trước, thay nhãn sau; như vậy mới biết chỗ nào triệt tiêu.” Cậu triển khai chain rule:

$$
\\begin{aligned}
\\frac{\\partial L}{\\partial z\_2}
&=\\left(-\\frac{y}{p}+\\frac{1-y}{1-p}\\right)p(1-p)\\\\
&=-y(1-p)+(1-y)p\\\\
&=-y+yp+p-yp\\\\
&=p-y.
\\end{aligned}
$$

Do đó

$$
\\delta\_2=\\frac{\\partial L}{\\partial z\_2}
=0.518407740184-1=-0.481592259816.
$$

“Dấu âm cho hướng kiểm tra,” Minh nói. “Ở điểm này, tăng score làm `p` lớn hơn sẽ làm loss giảm vì nhãn là 1.”

Linh chặn đầu bút đang hướng sang lớp ẩn. “Giữ nguyên điều kiện BCE + sigmoid cạnh `p-y`. Ta không được mang công thức đó sang một loss hay activation khác.”

Từ `z2 = w2·a1+b2`, ta có

$$
\\frac{\\partial L}{\\partial w\_2}=\\delta\_2 a\_1^T,
\\qquad
\\frac{\\partial L}{\\partial b\_2}=\\delta\_2.
$$

“Vậy hai gradient trọng số lấy thêm hai activation,” tôi nói, “còn bias nhận thẳng scalar `delta2`.” Minh ghi:

```text
grad_w2 = [-0.270739851477, -0.222770206105]
grad_b2 = -0.481592259816
```

### Quay về lớp ẩn

Mỗi phần tử `a1[i]` nhận gradient từ cạnh `w2[i]`, rồi đi qua đạo hàm sigmoid tại chính nó:

$$
\\delta\_1=(w\_2\\,\\delta\_2)\\odot a\_1\\odot(1-a\_1).
$$

Hai hệ số sigmoid là `0.246134082738` và `0.248599006678`. Vì thế,

$$
\\begin{aligned}
\\delta\_{1,1}&=0.2(-0.481592259816)(0.246134082738)=-0.023707253825,\\\\
\\delta\_{1,2}&=(-0.3)(-0.481592259816)(0.248599006678)=0.035917007224.
\\end{aligned}
$$

Đến dòng `W1`, Minh viết vội:

```text
grad_W1 = delta1 = [-0.023707253825, 0.035917007224]
```

“Xong,” cậu nói. “Hai hidden unit, hai số.”

Linh đặt bút xuống cạnh dòng đó. “Không xong. `W1` là `(2,2)`, nên gradient phải là `(2,2)`. Em vừa viết một vector `(2,)` vào chỗ của ma trận.”

Tôi kéo một ô vuông lên bảng. “Dừng cập nhật. Ta làm một phép kiểm tra có kiểm soát: giữ nguyên mọi giá trị, ghi shape của từng đại lượng, tính lại outer product rồi đối chiếu đủ bốn phần tử của `W1_new`.”

Minh gạch dòng sai. Linh chia một góc bảng thành ba cột, không để cậu chuyển ngay sang phép nhân:

| Đại lượng | Shape một mẫu | Shape batch bốn mẫu |
|---|---|---|
| `x` / `X` | `(2,)`, viết cột là `(2,1)` | `(4,2)` |
| `y`, `z2`, `p`, `delta2` | scalar | `(4,1)` |
| `W1`, `grad_W1` | `(2,2)` | `(2,2)` sau reduction |
| `b1`, `grad_b1` | `(2,)` | `(2,)` sau reduction |
| `z1`, `a1`, `delta1` | `(2,)` | `(4,2)` |
| `w2`, `grad_w2` | `(2,)`, viết hàng là `(1,2)` | `(1,2)` sau reduction |
| `b2`, `grad_b2`, `L` | scalar | scalar sau reduction |

“Em đã bỏ mất sự phụ thuộc vào từng input,” Linh nói. “Mỗi hàng `W1` lấy cả cột `x` để tạo một scalar. Hàng thứ nhất tạo `z1[0]`, hàng thứ hai tạo `z1[1]`; bias được cộng sau tích vô hướng, không cộng tùy tiện vào input trước khi nhân.”

“Vậy mỗi hệ số của hàng phải nhận thêm phần tử `x` tương ứng,” Minh nói. “Còn `b1` mới nhận đúng `delta1`.” Cậu viết lại từ `z1 = W1 x + b1`:

$$
\\frac{\\partial L}{\\partial W\_1}=\\delta\_1 x^T,
\\qquad
\\frac{\\partial L}{\\partial b\_1}=\\delta\_1.
$$

Để làm outer product, Minh viết `delta1` thành cột `(2,1)` và `x^T` thành hàng `(1,2)`, tạo ma trận `(2,2)`:

$$
\\frac{\\partial L}{\\partial W\_1}=
\\begin{bmatrix}
-0.023707253825(0.5)&-0.023707253825(-0.5)\\\\
0.035917007224(0.5)&0.035917007224(-0.5)
\\end{bmatrix} =
\\begin{bmatrix}
-0.011853626912&0.011853626912\\\\
0.017958503612&-0.017958503612
\\end{bmatrix}.
$$

“Đủ bốn phần tử, hai dấu ngược nhau trong từng hàng vì hai input trái dấu,” Minh nói. Tôi viết bên cạnh:

```text
grad_b1 = [-0.023707253825, 0.035917007224]^T
grad_W1 shape = (2,2)
grad_w2 shape = (2,)
```


“Giờ mới đọc graph ngược lại,” Linh nói. “`z2` phụ thuộc hai `a1`, hai `w2` và một bias. Mỗi `a1` phụ thuộc một hàng `W1`, một bias ẩn và cả hai phần tử `x`.”

Tôi quyết định dừng gradient ở chín tham số. `x` cố định nên không được cập nhật; đạo hàm theo `x` vẫn tồn tại nếu cần phân tích độ nhạy của loss theo input. Mỗi node đã có đạo hàm địa phương: BCE theo `p`, sigmoid theo `z2`, affine theo `w2` và `a1`, sigmoid theo `z1`, affine theo `W1` và `x`. Đó cũng là nguyên tắc reverse-mode automatic differentiation: ghi graph rồi đi ngược bằng chain rule, không phải một loại toán khác.

Minh dùng thước nối `delta2` với hai nhánh. “Dấu âm không truyền thành hai dấu âm: nhánh đầu nhân `w2[0]=0.2`, nhánh sau nhân `w2[1]=-0.3`. Tôi sẽ kiểm tra riêng từng nhánh, không chỉ loss cuối.”

“Và giữ layout hidden × input,” Linh nói. “Đổi sang input × hidden phải chuyển vị nhất quán; nhầm broadcast theo cột vẫn có thể cho một ma trận trông đẹp. Dùng tổng ở chỗ cần mean cũng đổi độ lớn gradient theo số mẫu.”

Tôi bảo Minh giữ một dòng kiểm tra bằng lời: BCE + sigmoid đã triệt tiêu các thừa số `p(1-p)`, không có phép triệt tiêu chung cho activation tùy ý. Đổi output sang tanh mà giữ `p-y` là sai với loss đã chọn; dùng MSE thay BCE cũng phải dẫn đạo hàm lại từ đầu.

“Tôi sẽ không trộn score với probability,” Minh nói, chỉ lại `z2=0.073664253780` và `p=0.518407740184`. Từ công thức sigmoid, ngưỡng 0.5 tương ứng `z2=0`; nhưng chọn threshold không phải bước bắt buộc của tối ưu BCE. Chúng tôi để việc chọn ngưỡng ngoài phép kiểm tra này.

### Một bước cập nhật

Mọi tham số dùng cùng quy tắc:

$$
\\theta\_{\\text{new}}=\\theta\_{\\text{old}}-\\eta\\nabla\_\\theta L,
\\qquad \\eta=0.5.
$$

Sau một bước trên đúng mẫu này, bảng của Minh ghi:

```text
W1_new = [[ 0.105926813456, -0.205926813456],
          [ 0.291020748194,  0.408979251806]]
b1_new = [ 0.111853626912, -0.117958503612]^T
w2_new = [ 0.335369925739, -0.188614896948]
b2_new =  0.340796129908
```

Linh đối chiếu từng ô với `W1_old-eta*grad_W1`, rồi mới đánh dấu cho Minh đi tiếp. Bốn ô của `W1_new` đều khớp, và shape vẫn `(2,2)`; `b1`, `w2`, `b2` cũng đã cập nhật theo đúng gradient riêng.

Minh hỏi: “Nếu có bốn mẫu thì cập nhật từng mẫu hay cộng gradient trước?”

## Chọn một lần cập nhật

Tôi viết ba định nghĩa cạnh câu hỏi của Minh. Với `N` mẫu và batch size `B`, ở đây full-batch là một lần cập nhật dùng gradient trên toàn bộ tập training; mini-batch dùng các tập con, còn stochastic theo nghĩa một-mẫu dùng một mẫu mỗi bước. Tên SGD cũng thường được dùng cho mini-batch, nên phải ghi batch size thay vì chỉ ghi tên optimizer. Theo quy ước chia một lượt đi qua tập training thành các batch không chồng lặp và cập nhật sau mỗi batch, số lần cập nhật suy ra là `\lceil N/B\rceil`: khi có nhiều batch, một epoch có nhiều lần cập nhật hơn một lần của full-batch. Đây là phép đếm theo quy ước, không phải so sánh nhiễu hay hiệu năng.

“Ta có bốn mẫu,” tôi nói, viết `N=4` cạnh lựa chọn batch. “Nếu `B=4`, `\lceil N/B\rceil=1`; một lượt cho một cập nhật. Giữ full-batch mean để biết chính xác phép nào đang soát.”

Minh chỉ vào bảng shape. “Mean ở đây chia gradient theo số mẫu, không đổi shape của `W1`; outer product vẫn tạo từng gradient ma trận trước khi reduction.”

Linh kéo tờ giấy có dòng bị gạch về giữa bàn. “Đúng. Shape trước, reduction sau.” Tôi giữ khởi tạo và kiến trúc cố định, rồi quyết định chuyển sang phép đếm chi phí thay vì mở thêm optimizer hay framework. “Chưa thêm lựa chọn nào; trước hết giữ nguyên bài toán vừa sửa được.”

## Chín tham số và chi phí của một bước

“Nếu sau này tăng kích thước, ta sẽ phải kiểm tra bao nhiêu thứ?” Minh hỏi. Tôi đưa cậu trở lại chín ô đầu buổi. Với `d=2`, `h=2`, `k=1`, số tham số là

$$
P=hd+h+kh+k=2\\cdot2+2+1\\cdot2+1=9.
$$

Linh chia góc bảng thành “theo dữ liệu” và “theo lần cập nhật”. Một sample có các affine chính với bậc chi phí `O(hd+kh)`, trong đó `d` là số chiều input, `h` là số nút hidden và `k` là số chiều output; ở đây là `O(2·2+1·2)`. Một batch `B` có chi phí affine bậc `O(B(hd+kh))`; với `N` mẫu, một epoch có chi phí theo dữ liệu bậc `O(N(hd+kh))`.

“Tôi sẽ không nhân số tham số với số epoch rồi gọi đó là kích thước mạng,” Minh nói. Cậu ghi tiếp: lưu activation trung gian cho backward có bậc `O(B(d+h+k))`; số bước cập nhật là `S=\lceil N/B\rceil` và số lần chạm vào vector tham số là bậc `O(SP)`. Đây là đếm từ shape, không phải đo thời gian.

Linh viết “arithmetic FLOPs?” bên cạnh bảng. “Muốn đếm được thì chốt rõ thứ bị loại ra.” Mỗi phép nhân, cộng hoặc trừ scalar được tính là một FLOP trong ba phần đã chọn: affine-forward là 12; analytic-backprop theo các công thức rút gọn là `1 (p-y) + 2 (grad_w2) + 8` (hai nhánh `delta1`, mỗi nhánh 3 phép nhân và 1 phép trừ) `+ 4` (outer product), tổng 15; parameter-update cho 9 tham số là 18.

Minh ghi: “**45 FLOPs chỉ là tổng phụ affine-forward (12) + analytic-backprop (15) + parameter-update (18), không phải tổng phép toán đầy đủ của một lượt forward/backward/update.** Phép đếm loại trừ toàn bộ số học khi đánh giá sigmoid/BCE: `exp`, `log`, chia/nghịch đảo, các phép cộng `1+exp(-z)` trong cả ba lần tính sigmoid, phép đổi dấu và mọi overhead của hàm phụ trợ BCE; copy/broadcast cũng không được tính.” Cậu giữ tổng phụ ấy làm checklist. Đưa mạng lên kích thước thật sẽ làm số nhân cộng tăng theo các chiều, còn chín tham số của ví dụ vẫn chỉ là chín tham số.

## Khi gradient im tiếng

Tôi quay lại ba cột activation. “Hai nhánh vừa có hệ số sigmoid gần nhau. Nếu phải nhân qua nhiều lớp thì sao?” Minh dùng chính đạo hàm đã dẫn, đặt `a=\sigma(z)`:

$$
a(1-a)=\\frac14-\\left(a-\\frac12\\right)^2\\le\\frac14=0.25.
$$

“Mỗi thừa số không âm và không vượt `0.25`, nên nhân `m` thừa số cho `\prod_{\ell=1}^{m}a_\ell(1-a_\ell)\le0.25^m`,” cậu nói. “Đó là trực giác vanishing gradient từ phép nhân qua các lớp sigmoid; chưa tính các trọng số và tổng các đường truyền, nên không phải kết luận gradient toàn mạng luôn giảm.”

Linh chọn giữ nguyên bộ khởi tạo hiện tại để làm mốc. Khởi tạo toàn số 0 khiến các neuron đối xứng nhận cùng đầu vào, cùng gradient và cùng update, không tự tách vai trò; trọng số rất nhỏ ở một lớp có thể làm gradient truyền về đầu vào của lớp ấy rất nhỏ, nên không thể mặc định khởi tạo càng nhỏ càng tốt. Các cảnh báo bão hòa sigmoid/tanh và dead-ReLU ở trên không được dùng để kết luận về ví dụ này; đây là những lý do để thiết kế phép kiểm tra tiếp theo. Chặn tích các hệ số sigmoid vừa viết là suy diễn đại số, không phải kết quả đo trên mạng.

“Tôi cũng sẽ không chọn cấu hình bằng cách nhìn lặp đi lặp lại đúng bốn mẫu,” Minh nói. Một MLP có đủ tự do có thể ghi nhớ một tập rất nhỏ; không có validation split hoặc cứ chọn cấu hình trên cùng các mẫu không cho phép đánh giá ngoài tập ấy. Dropout, L1/L2, early stopping hay normalization là các công cụ thiết kế cần protocol cụ thể, không tự biến dữ liệu nhỏ thành đại diện cho quần thể.

Tôi đặt ba lựa chọn lên bàn: learning rate, khởi tạo, kiến trúc. “Nếu sau vài bước loss vẫn cao, ta đổi cái nào trước?”

“Learning rate trước,” Minh nói. “Giữ khởi tạo và kiến trúc vừa kiểm tra, rồi đối chiếu objective. Nếu đổi cả ba thì không biết thay đổi nào có tác dụng.”

Linh gạch chân lựa chọn ấy, nhưng chưa ghi một kết quả. “Đó mới là kế hoạch kiểm tra. Chưa có đường cong nào ở đây để chọn hộ chúng ta.”

## Mạng phẳng nhìn thấy gì?

Minh xếp bốn điểm 2D thành hai cụm đối dấu. “Nếu tôi đổi thứ tự hai vị trí trong mỗi vector, mạng có biết chúng từng là hàng xóm theo thời gian không?”

“Không tự biết,” tôi nói. “Với MLP, mỗi vị trí đi vào như một feature theo đúng layout ta cung cấp. Mạng có thể học tương tác giữa các tọa độ, nhưng không được tặng sẵn khái niệm lân cận, thứ tự hay receptive field. Nếu một pattern quan trọng chỉ nằm trong một đoạn thời gian ngắn, việc flatten có thể làm mất cấu trúc mà ta muốn giữ.”

“Thử một chuỗi nhỏ,” Minh nói. Cậu viết hai vector bốn giá trị, không gắn chúng với tín hiệu nào:

```text
[1, 0, 0, 0]    [0, 0, 1, 0]
  vị trí 1–2      vị trí 3–4
```

“Cùng cặp `[1,0]`, chỉ khác chỗ xuất hiện. Nếu muốn dò nó ở cả hai chỗ bằng hidden unit riêng, mỗi unit nhìn đủ bốn đầu vào. Ta cần bốn trọng số đầu lớp cho detector thứ nhất và bốn trọng số khác cho detector thứ hai: tám trọng số, không có chia sẻ.”

Linh tính nhanh trên bảng: “`4+4=8`. Phép đếm đúng với hai detector độc lập. Còn nếu bắt chúng dùng chung hai trọng số của một detector cục bộ thì con số sẽ khác; MLP phẳng tự nó không áp đặt cách dùng chung ấy.”

Minh nhìn lại hai hàng trọng số. “Để tớ sửa kết luận: học pattern ở một vị trí không bảo đảm mạng nhận ra nó ở vị trí khác. Hai detector trong phép đếm này có trọng số riêng; MLP phẳng không tự buộc chúng học cùng một luật.”

“Có hai ý cần tách,” tôi nói. “Flattening cố định vẫn giữ thứ tự vị trí: mỗi vị trí là một tọa độ đầu vào riêng, nên danh tính vị trí còn đó. Nhưng nó không mã hóa tính cục bộ và không buộc các vị trí dùng chung một quy tắc; kiến trúc không nối các detector ấy với nhau.”

Tôi khép bút lại. “Vậy câu hỏi kế tiếp là làm sao đặt một quy tắc cục bộ dùng chung lên các vị trí dọc chuỗi.”

Lan không có mặt trong phần tính. Trước khi rời phòng, tôi nhận được tin nhắn của cô: “Một output trong `(0,1)` không phải chẩn đoán, ngưỡng chăm sóc hay bằng chứng trên bệnh nhân.” Tôi đọc dòng ấy rồi cất điện thoại.

Linh đứng dậy, nhìn phần bảng còn lại chưa xóa. “Vậy câu hỏi tiếp theo là làm sao một kernel nhìn một đoạn cục bộ mà không nhìn tương lai?”

Tôi đặt bút xuống. Câu hỏi về kernel và receptive field theo thời gian còn mở; chưa có gì ở đây chọn kiến trúc cho PROMETHEUS.

## Tài liệu tham khảo và đọc thêm

- Rumelhart, Hinton và Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0), 1986.
