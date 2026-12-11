---
title: "Chương 19: Bộ ba Q, K, V"
datePublished: 2026-12-11T17:23:31.415Z
cuid: cmxj98smc000108jtdzwk8vmd
slug: ch-ng-19-b-ba-q-k-v

---

![Sơ đồ biến đổi hình dạng tensor Q, K, V, phép nhân QK chuyển vị chia căn d_k, ma trận Softmax và nhân với V](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7c1299d7-1564-466c-94a8-480c95618808.png)

*Luồng tính Scaled Dot-Product Attention từ bộ ba Q, K, V đến ma trận trọng số Softmax và đầu ra Z.*

Ngày 25 tháng 2, tôi bước vào phòng họp với cây bút bảng trắng đã gần cạn mực. Cuối buổi hôm trước, An đã yêu cầu chúng tôi tính một tương tác token-to-token trước khi dùng chữ “Transformer” thêm lần nào nữa.

Minh đã chờ sẵn. Anh viết ba hàng lên bảng:

~~~
X = [[1,0], [0,1], [1,1]]
~~~

“Ba token,” anh nói. “Hai chiều. Nếu attention giúp nối hai dấu hiệu xa, tôi muốn thấy nó làm gì với từng hàng.”

“Tôi không bàn một cái nhãn,” tôi đáp. “Ta tính phép toán. Xong mới xem phép toán cho phép nói đến đâu.”

Linh đặt một tờ giấy cạnh bảng. Trên đầu trang cô viết **TOY — KHÔNG PHẢI F-19**. Huy mở terminal, còn An vẫn đứng cạnh cửa.

“Sau phép tính, ta sẽ đổi kiến trúc chứ?” An hỏi.

“Không,” Linh nói. “Ta chưa có full input, prediction, reference label hay geometry để biến F-19 thành một phép đo.”

An kéo ghế ngồi xuống thay vì đứng ở cửa. Cô mở trang sprint gate, gạch một đường dưới chữ *fixed budget*. “Một phép tính có thể làm rõ cơ chế,” cô nói, “nhưng không được tự cấp ngân sách cho một kiến trúc chưa được so sánh.” Tôi ghi câu đó vào sổ, cạnh ngày 25-02-2026, để khỏi biến sự tò mò thành cam kết.

Minh nhìn công thức còn trống. “Vậy ít nhất ta biết attention có thể ghép ngữ cảnh thế nào.”

## Trọng số rồi mới đến câu chuyện

Minh chỉ vào ba hàng. “Output của attention là gì? Một nhãn cho mỗi token?”

“Không ở phép toán này,” tôi nói. “Trước hết là một tổng có trọng số của các value. Trọng số phụ thuộc mức tương thích giữa query và key.” Công thức scaled dot-product là

$$
\operatorname{Attention}(Q, K, V) = \operatorname{softmax}\!\left(\frac{Q K^\top}{\sqrt{d_k}}\right) V
$$

Đây là phương trình nguồn dùng cho scaled dot-product attention; ma trận trọng số sau softmax trộn các hàng của V để tạo output.

Huy viết shape bên lề. “Nếu số query khác số key thì sao?”

Gọi `n_q` là số query, `n_k` là số key/value, `d_k` là chiều query/key và `d_v` là chiều value. Khi đó `Q` có shape `(n_q,d_k)`, `K` là `(n_k,d_k)`, `V` là `(n_k,d_v)`. Tích `QKᵀ` và ma trận trọng số `A` có shape `(n_q,n_k)`; phép `AV` trả về `(n_q,d_v)`. Các shape theo sau trực tiếp từ quy tắc nhân ma trận. Vì softmax chạy trên từng hàng, mỗi phần tử của A không âm và mỗi hàng cộng thành một; do đó mỗi output là tổ hợp lồi các value rows.

Huy khoanh hai chiều giữa `K` và `V`. “Chúng phải có cùng số hàng.”

“Đúng. Mỗi key có value tương ứng. Query hỏi, key tạo điểm tương thích, value cung cấp thứ được trộn.” Tôi viết ba động từ dưới ba chữ cái. “Ẩn dụ chỉ giúp nhớ vai trò; nó không thay cho phép nhân.”

Linh hỏi: “Ví dụ này dùng key/value từ cùng tập với query chứ?”

Tôi gật đầu. Trong self-attention, Q, K, V lấy từ cùng một nguồn. Trong cross-attention, query có thể đến từ một chuỗi khác còn key và value cùng đến từ nguồn được truy vấn. Nguồn mô tả attention decoder–encoder theo cách đó; mask có thể đặt logit của kết nối bị cấm thành `−∞` trước softmax.

Minh nhìn ba token. “Nhưng chữ Q, K, V từ đâu ra? Đây đâu phải ba thứ có sẵn trong ảnh.”

Ở một lớp học được, các ma trận chiếu tuyến tính tạo chúng, thường viết gọn `Q=XW_Q`, `K=XW_K`, `V=XW_V` trong trường hợp self-attention. Ví dụ hôm nay đặt cả ba ma trận chiếu bằng identity, nên `Q=K=V=X`. Lựa chọn đó giúp phép tính nhìn thấy rõ, nhưng không đại diện cho projection đã học hay embedding dự án.

Linh thêm ba nhãn vào giấy: **nguồn**, **suy dẫn**, **construction**. “Phương trình có nguồn. Shape là ta suy ra từ phép nhân. Còn ba token này là dữ liệu minh họa đặt tay.” Cách chia ấy làm tôi yên tâm hơn cái vẻ chính xác của bốn chữ số thập phân sắp xuất hiện.

Huy gõ một phiên bản giả mã tối giản vào terminal, không dùng thư viện tensor:

~~~
scores = matmul(Q, transpose(K)) / sqrt(d_k)
weights = row_softmax(scores)
output = matmul(weights, V)
~~~

“Ba dòng này là toàn bộ đường đi của ví dụ,” anh nói. “`row_softmax` phải trừ giá trị lớn nhất của hàng trước khi lấy mũ nếu muốn ổn định số; phép trừ ấy chỉ là dịch đều nên không đổi kết quả toán học.”

Linh gõ đầu vào và đầu ra cạnh nhau. “Nhớ rằng giả mã không nói có projection, bias, mask hay positional term. Mỗi thứ đó là một hợp đồng khác.” Tôi ghi chú: script của chúng tôi tính các construction đã khóa, không phải một API hoàn chỉnh và không phải pipeline ảnh.

Huy không chịu bỏ qua chuyện số học. “Nếu một logit là 800, `exp(800)` có thể làm tràn số. Ta vẫn muốn cùng ma trận A.”

Anh sửa giả mã thành:

~~~
m = max(scores[row])
weights[row] = exp(scores[row] - m) / sum(exp(scores[row] - m))
~~~

Trừ `m` khỏi cả hàng chỉ là dịch đều, nên theo tính chất shift invariance, A không đổi trong toán học. Trong số thực hữu hạn, cách này giữ các số mũ ở miền dễ tính hơn. “Vậy implementation có một chi tiết an toàn,” Huy kết luận, “nhưng shape và ý nghĩa của value vẫn như cũ.”

Linh yêu cầu thêm một kiểm tra bằng mắt: sau softmax, không được có trọng số âm, và nếu mask một cột thì cột đó phải bằng không. Cô không gọi đó là proof của một kernel tối ưu; chỉ là acceptance rule cho lab toy. Chúng tôi ghi hai điều kiện ấy ngay dưới dòng `row_softmax`, rồi mới cho script chạy tiếp.

## Từ QKᵀ đến một hàng trọng số

“Tính hàng đầu,” Minh nói. “Đừng nhảy thẳng đến softmax.”

Vì Q=K=X, query đầu là `[1,0]`. Lấy tích vô hướng với ba key `[1,0]`, `[0,1]`, `[1,1]`, ta được các logit `1,0,1`. Làm tương tự với từng query:

~~~
QKᵀ = [[1,0,1],
       [0,1,1],
       [1,1,2]]
~~~

Shape là `(3,3)`: ba hàng query đối chiếu với ba key. “Mỗi con số là điểm tương thích theo dot product,” tôi nói. “Chưa phải xác suất, cũng chưa phải quyết định.”

Huy hỏi vì sao phải chia cho căn bậc hai của `d_k`. “Ở đây căn hai. Nhưng nếu embedding rộng hơn, vì sao phép toán lại đổi?”

Nguồn đưa ra lý do: dot product có thể trở nên lớn về độ lớn khi `d_k` lớn, làm softmax dồn vào vùng rất nhọn với gradient nhỏ; scale bằng `1/√d_k` nhằm hạn chế điều đó. Một cách nhìn toán học cho lý do này cần nêu đủ giả định: nếu từng thành phần của q và k độc lập, có mean 0 và variance 1, thì `Var(q·k)=d_k`. Các phương sai của từng tích cộng lại theo giả định độc lập. Khi chia dot product cho `√d_k`, variance của logit được scale về 1 dưới chính giả định đó. Đây không phải khẳng định về mọi vector đã học; tương quan hoặc variance khác sẽ đổi kết quả.

Linh chỉ vào terminal. “Check D là gì?”

Huy xoay màn hình. Script đã liệt kê chính xác các vector ±1 trong construction của nó. Với `d_k` lần lượt là 1, 2, 4, 6, variance của tích vô hướng là đúng 1, 2, 4, 6; variance sau scale là 1 ở cả bốn dòng. Đó là enumeration bằng Fraction dưới construction ±1 độc lập, không phải kiểm tra embedding của model.

Quay lại ví dụ, `d_k=2`, nên ta chia từng logit cho `√2`:

~~~
S = QKᵀ/√2
  = [[0.7071, 0.0000, 0.7071],
     [0.0000, 0.7071, 0.7071],
     [0.7071, 0.7071, 1.4142]]
~~~

“Scale giữ nguyên thứ tự ở từng hàng này,” tôi nói, “nhưng thay khoảng cách mà softmax nhìn thấy.” Linh không để tôi chuyển qua bước sau. Cô yêu cầu mọi người đoán trước hàng đầu: hai điểm bằng nhau, điểm giữa thấp hơn; vì vậy hai đầu phải có trọng số bằng nhau.

Softmax của một hàng `s` tính `exp(s_j)` chia cho tổng mũ của cả hàng. Áp dụng từng hàng, làm tròn bốn chữ số:

~~~
A = [[0.4011, 0.1978, 0.4011],
     [0.1978, 0.4011, 0.4011],
     [0.2483, 0.2483, 0.5035]]
~~~

Huy cộng ba số hàng đầu bằng máy tính. “Một. Hàng hai cũng một. Hàng ba cũng một.”

Mỗi hàng trọng số không âm và có tổng 1; chúng là phân phối trên các vị trí key trong ví dụ. Nhưng Linh gạch chữ “phân phối” rồi thêm: “Không có nghĩa là xác suất token nào là lỗi.” Cô đúng. Nó chỉ là trọng số dùng để trộn value theo phép toán.

“Giờ nhân V,” Minh nói.

Vẫn lấy `V=X`, nên hàng đầu của output là `0.4011[1,0] + 0.1978[0,1] + 0.4011[1,1]`. Kết quả là `[0.8022,0.5989]`. Nhân đủ ba hàng:

~~~
O = AV = [[0.8022, 0.5989],
          [0.5989, 0.8022],
          [0.7517, 0.7517]]
~~~

Check A trong lab trả đúng shape `QKᵀ/A=(3,3)`, `AV=(3,2)`, hàng trọng số tổng 1 và các số đã viết. Đây là kết quả quan sát được từ script deterministic, không phải output của model được huấn luyện.

Minh nhìn hàng đầu. “Token một giữ nhiều thông tin từ chính nó và token ba, ít hơn từ token hai.”

“Trong construction này và với identity projection,” Linh sửa. “Ta chỉ đặt được một câu hẹp như vậy.”

Tôi xóa mũi tên mình vừa vẽ nối token một với token ba. Điểm bằng nhau cho thấy sự tương đồng trong không gian toy, không nói quan hệ xa nào có ý nghĩa cho vết lỗi. Minh thôi ghi “attention chắc chắn sửa F-19” vào bảng nháp. “Tôi rút câu đó,” anh nói. “Ta vẫn chưa biết F-19 có cần ghép hai cue hay không.”

## Softmax có thể đổi giọng rất nhanh

Linh đặt một câu hỏi khác: “Nếu tôi cộng cùng một hằng số vào mọi logit của một hàng, trọng số đổi không?”

Không. Vì cả tử và mẫu của softmax cùng nhân với `exp(c)`, số hạng đó triệt tiêu. Tính chất dịch hàng này không đồng nghĩa với việc thay đổi chênh lệch giữa các logit.

Check B cộng 3 vào mọi phần tử hàng đầu, rồi báo max-abs-diff `0.0` giữa hai hàng trọng số. Linh đánh dấu nó là kiểm tra số của một tính chất toán học, không phải thí nghiệm về dữ liệu.

Huy chỉ hệ số scale. “Còn nhân cả hàng với 4?”

“Phân phối nhọn hơn,” tôi nói. Nhân logits với hệ số lớn hơn tương đương giảm temperature: giá trị lớn nổi trội hơn; hệ số nhỏ hơn làm phân phối phẳng hơn. Ở construction hiện tại, khi scale các logits hàng đầu lần lượt 0.5, 1, 2, 4, 8, trọng số lớn nhất tăng `0.3701 → 0.4991`, còn entropy giảm `1.0859 → 0.7048`. Các con số đúng như stdout; chúng chỉ mô tả hàng toy này.

Linh khoanh từ “nhọn”. “Nhọn không có nghĩa đúng.”

Khi logit lớn hơn hẳn các logit còn lại, softmax có thể bão hòa gần một-hot; những thành phần nhỏ có gradient rất thấp. Masking là trường hợp cực hạn cho một kết nối bị cấm: đặt logit thành `−∞` cho trọng số đúng bằng 0 theo định nghĩa softmax, và hai logit còn lại bằng nhau cho hàng `[0.5,0,0.5]`. Trong triển khai số, giá trị rất âm hữu hạn có thể dùng thay thế tùy API.

Script xác nhận mask giữa cho weight đúng `0.0`. Linh gạch dưới “không phải quan hệ đúng”. Một hàng nhọn có thể phản ánh chênh lệch score; bản thân nó không chứng minh score đó mang ý nghĩa cần thiết, càng không chứng minh mô hình giải đúng một ca bề mặt.

## Thứ tự token không tự xuất hiện

Huy kéo ba hàng trên bảng theo thứ tự `[token3, token1, token2]`. “Nếu đổi thứ tự, attention có nhận ra vị trí không?”

Nếu cùng hoán vị hàng của X và không thêm thông tin vị trí, Q, K, V cũng đổi hàng theo. Logit trở thành `P(QKᵀ)Pᵀ`, ma trận trọng số đổi tương ứng, và output trở thành `P(AV)`. Đây là permutation equivariance: kết quả đổi thứ tự cùng input; phép tính không tự tạo khái niệm “đầu tiên” hay “bên trái”.

Check C cho max difference `0.0` giữa `Attention(PX)` và `P·Attention(X)` trong toy không vị trí. Khi cộng một hạng vị trí cố định `[[1,0],[0,1],[1,1]]`, độ lệch lớn nhất thành `0.6102898`; phép thử đã phá tính equivariance đó bằng construction hand-set.

“Vậy muốn xử lý ảnh, phải đưa vị trí vào?” Minh hỏi.

“Nếu kiến trúc không có recurrence hay convolution để mang thông tin thứ tự/vị trí, cần đưa thông tin vị trí vào theo cách nào đó,” tôi nói. Đó là lý do positional information xuất hiện trong các mô hình token; cách mã hóa cụ thể là chuyện khác. ViT là một ví dụ cầu nối: ảnh được trải thành các patch token, chiếu sang embedding và cộng thông tin vị trí; ở đây chỉ cần biết patch tạo token, chưa học ViT.

An nhìn những mũi tên đã bị xóa. “Thế Swin?”

“Ở Swin có thêm relative-position bias `B` trong công thức window attention,” tôi đáp. “Ta để chi tiết đó lại sau; không cần gắn nó vào ba token hôm nay.”

## Hóa đơn của một ma trận

Huy xoay terminal về phía chúng tôi. “Nếu số token tăng, tôi cần biết cái giá. Đây có phải latency không?”

Không. Với self-attention có `n` token, tạo `QKᵀ` cần bậc `O(n²d_k)` phép tính theo kích thước phép nhân, còn ma trận trọng số có `n×n` phần tử cần được lưu hoặc xử lý. Đây là thuộc tính đồ thị và số học của phép toán. Latency trên thiết bị còn phụ thuộc projection, phép nhân AV, bộ nhớ, kernel, batch, dtype, backend và phần cứng. Không có phép suy từ `O(n²d_k)` sang số mili giây của hệ thống.

“Token count của chúng ta?” Huy hỏi.

“Chưa đo,” tôi đáp. “Cả latency lẫn memory của kiến trúc chưa đo. Ba token ở đây không phải thiết kế model.”

Tôi ghi bên mép bảng hai dòng ngắn: PyTorch 2.15 `MultiheadAttention` mô tả query/key/value shape theo sequence length, embedding và tùy chọn `batch_first`; đó là quy ước API của phiên bản được ghi trong nguồn, không phải ký hiệu phổ quát. Dòng sau nhắc lại rằng ma trận bias tương đối của Swin được hoãn. Không ai mở thêm slide.

## Bốn checks, một ranh giới

Huy nhấn Enter. Script in dòng trạng thái, rồi shape, ma trận, row sums và output. Chúng tôi đã có bốn checks cục bộ: worked example, tính chất softmax, hoán vị token và enumeration variance. Check A cho đúng các số QKᵀ, softmax và AV đã tính; Check B cho shift difference `0.0`, temperature và mask; Check C cho permutation difference `0.0` rồi `0.6102898` khi thêm vị trí; Check D cho variance dưới construction ±1. Tất cả là hand-set synthetic construction, không training, không dữ liệu dự án, không đo F-19 và không chọn kiến trúc.

Tệp stdout được so với lần chạy lặp và hai bản khớp byte: stdout cmp exit `0`; stderr cmp exit `0`, hai stderr rỗng. Hai lần chạy đều exit `0`, môi trường ghi Python 3.15.2. Điều đó hỗ trợ khả năng tái lập đầu ra byte-for-byte trong môi trường này, không xác nhận tính đúng đắn khoa học ngoài các assertion và cũng không biến toy thành project evidence.

Minh cuộn terminal lên lại ma trận A. “Vậy đây là câu trả lời cho việc attention trộn gì, không phải bằng chứng rằng nó sẽ giải ca kia.”

“Chính xác,” Linh nói. “F-19 vẫn thiếu những thứ cần để đánh giá. Các câu hỏi còn mở của hồ sơ chưa được đóng. Geometry audit và project sweep vẫn chưa chạy.”

An gập sổ. “Cố định phạm vi. Hôm nay không chọn CNN, ViT hay Swin.”

Tôi nhìn ba hàng trên bảng. Một query tạo một hàng trọng số; cả ma trận A có một hàng cho mỗi query. Với một head, mỗi query được trộn theo một ma trận đó, một kiểu quan hệ tại một lần. Nhưng nếu bài toán cần nhiều kiểu quan hệ đồng thời thì sao?

Minh đặt bút xuống. “Làm sao biểu diễn vài quan hệ cùng lúc?”
