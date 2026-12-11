---
title: "Chương 27: Gộp patch, mở rộng biểu diễn"
datePublished: 2026-12-11T23:09:21.831Z
cuid: cmxjlljqr000102p5hvv1f4zc
slug: ch-ng-27-g-p-patch-m-r-ng-bi-u-di-n

---

![Sơ đồ Patch Merging lấy mẫu xen kẽ 2×2, ghép 4 nhóm kênh thành 4C và chiếu tuyến tính giảm còn 2C](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/dbc68ba6-f69d-473a-9f11-498e9850cd18.png)

*Phép Patch Merging gom nhóm 2×2 không gian thành 4C kênh rồi chiếu tuyến tính xuống 2C kênh.*

Sáng thứ Sáu, tôi đến phòng họp trước mọi người. Trên bảng trắng vẫn còn bốn dấu chấm từ buổi hôm qua: một ô vuông nhỏ, hai mũi tên ngược chiều và dòng chữ Linh viết bằng mực đỏ: “Giữ `M` không có nghĩa là giữ nguyên độ phân giải.”

Minh đặt cốc cà phê xuống bàn.

“Chúng ta đã làm cho các patch nói chuyện được với nhau trong cửa sổ,” cô nói. “Nhưng ảnh kiểm tra không chỉ có một cỡ. Vết xước mảnh và vùng lỗi rộng cần những thang đo khác nhau. Giữa hai tầng, ta gộp cái gì và bỏ cái gì?”

Huy mở laptop, không trả lời ngay. Anh vẽ một lưới `4×4`, khoanh bốn ô thành từng nhóm `2×2`, rồi ghi bên cạnh: `H×W×C → H/2×W/2×2C`.

“Đừng gọi là ‘bỏ’ trước khi đếm,” anh nói. “Bốn ô không biến mất. Chúng đi vào bốn nhóm kênh, sau đó mới có một phép chiếu học được.”

Đó là điểm bắt đầu của Patch Merging.

## Một khớp nối không được phép làm mất dấu vết

Ta xét tensor ở định dạng minh họa `NHWC`,

$$
X\in\mathbb{R}^{B\times H\times W\times C}.
$$

Với `H` và `W` chẵn, Patch Merging lấy bốn lát không chồng lấn:

```text
x0 = X[:, 0::2, 0::2, :]   # trên-trái
x1 = X[:, 1::2, 0::2, :]   # dưới-trái
x2 = X[:, 0::2, 1::2, :]   # trên-phải
x3 = X[:, 1::2, 1::2, :]   # dưới-phải
```

Mỗi lát có shape `B×H/2×W/2×C`. Nối ở chiều kênh cho ta

$$
U=\operatorname{concat}(x_0,x_1,x_2,x_3)
\in\mathbb{R}^{B\times H/2\times W/2\times4C}.
$$

Điều quan trọng nằm ở phép đếm: `H/2 × W/2 × 4C = H × W × C`. Trước chuẩn hóa và chiếu, không có phần tử nào bị vứt bỏ. Bốn vị trí trong mỗi ô vuông `2×2` được đổi từ chiều không gian sang các nhóm kênh. Sau đó Swin v1 áp dụng `LayerNorm(4C)`, rồi `Linear(4C, 2C, bias=False)`:

$$
\widetilde U=\operatorname{LN}_{4C}(U),
\qquad
Y=\widetilde U W_{red}^{\mathsf T},
\qquad
Y\in\mathbb{R}^{B\times H/2\times W/2\times2C}.
$$

Minh nhìn vào bốn lát.

“Vậy `4C` là chỗ giữ lại cả bốn patch, còn `2C` là ngân sách biểu diễn sau khi học?”

“Đúng,” tôi nói, “nhưng phải thêm một chữ: ‘trước khi chiếu’. Không được suy ra rằng đầu ra giữ nguyên toàn bộ thông tin. Ma trận `W_red` có thể học trung bình, cạnh ngang, cạnh dọc hoặc tổ hợp chéo; nó cũng có thể học cách loại bỏ tín hiệu. Tính không mất mát chỉ đúng cho bước gom–nối trước `LN` và `Linear`.”

Ở đây, LayerNorm không phải chi tiết trang trí. Nếu bỏ nó, phép `2×2` rồi `Linear(4C→2C)` có thể viết tương đương một `Conv2d` kernel `2`, stride `2`, không bias, với các trọng số được sắp lại. Nhưng `LayerNorm(4C)` chuẩn hóa từng vector ghép trước khi chiếu: nó phụ thuộc vào thống kê của bốn ô và các kênh đi cùng vị trí siêu-patch. Vì vậy toàn bộ khối Swin không còn chỉ là một convolution tuyến tính cố định. Nó là một phép đổi tọa độ không gian–kênh, chuẩn hóa theo mẫu, rồi nén có học.

Huy gạch chân một dòng khác: “không chồng lấn”. Patch Merging không tự nhìn qua ranh giới giữa hai khối `2×2`. Việc đưa thông tin qua ranh giới đã được đảm nhiệm bởi các block W-MSA/SW-MSA trước và sau điểm nối. Nếu ta trông chờ riêng Patch Merging phát hiện một vết kéo dài đúng qua đường biên của hai siêu-patch, ta đang giao cho nó một nhiệm vụ nó không có.

## Từ một lưới thành kim tự tháp

Với patch stem `4×4` và `C=96`, các stage có thể được đọc như một chuỗi:

| Stage | Lưới ở ảnh `224×224` | Kênh | Stride hiệu dụng | Số phần tử kích hoạt |
|---|---:|---:|---:|---:|
| 1 (`C2`) | `56×56` | `96` | `4` | `301.056` |
| 2 (`C3`) | `28×28` | `192` | `8` | `150.528` |
| 3 (`C4`) | `14×14` | `384` | `16` | `75.264` |
| 4 (`C5`) | `7×7` | `768` | `32` | `37.632` |

Mỗi lần giảm mẫu, số token giảm bốn lần nhưng số kênh tăng hai lần. Vì thế tổng số phần tử kích hoạt giảm hai lần:

$$
\frac{H}{2}\frac{W}{2}(2C)=\frac12HWC.
$$

Đó là ý nghĩa của biểu diễn phân cấp: tầng đầu giữ lưới dày và thông tin định vị tốt; tầng sâu có ít token hơn nhưng mỗi token mang vector rộng hơn và có trường nhìn hiệu dụng lớn hơn. Các đầu ra `C2, C3, C4, C5` có thể cung cấp cho FPN, U-Net hoặc decoder dense prediction những thang đo khác nhau. Đây là khác biệt kiến trúc quan trọng so với ViT đơn tỉ lệ: ViT-B/16 giữ một lưới `14×14` và chiều ẩn `D=768` qua các block; nó không tự sinh ra cả bản đồ `H/4`, `H/8` lẫn `H/32`.

“Vậy Swin thắng ViT trong dự án?” Minh hỏi.

Linh ngẩng lên khỏi bảng ghi chú.

“Chưa được phép nói thế. Ta mới nói về khả năng cung cấp feature map. Chưa có split hợp lệ cho F-19, chưa có đối chiếu với CNN trên cùng dữ liệu, chưa đo latency hay bộ nhớ trên hộp xưởng.”

Câu trả lời của cô làm căn phòng bớt phấn khích, và vì thế đáng tin hơn.

Một bẫy khác nằm ở tên gọi stage. Trong bài báo, Patch Merging thường được vẽ ở đầu Stage 2, 3, 4. Trong mã Microsoft classification, nó là `downsample` ở cuối `BasicLayer` của Stage 1, 2, 3. Torchvision đặt các mô-đun tương ứng ở `features[2]`, `features[4]`, `features[6]`. Đồ thị tính toán vẫn là

```text
Stem → Stage 1 → PM1 → Stage 2 → PM2 → Stage 3 → PM3 → Stage 4
```

nhưng hook lấy đặc trưng có thể sai. Nếu lấy đầu ra sau `downsample` rồi gọi nó là `C2`, ta đã trượt cả một bậc: bản đồ `H/4` biến mất, còn thứ được gắn nhãn `C2` thực ra ở `H/8`. Với mô hình nối vào FPN, đây là lỗi hợp đồng shape, không phải lỗi đặt tên vô hại.

## CNN không chỉ có một kiểu giảm mẫu

Huy viết năm dòng trên bảng để ngăn chúng tôi nói “CNN downsampling” như thể đó là một phép duy nhất.

`MaxPool 2×2` không có tham số và chọn cực đại trong mỗi kênh. Nó có thể giữ một điểm lóa mạnh nhưng làm mất dấu vết mảnh nằm cạnh nó. `AvgPool 2×2` giữ trung bình cố định; một tín hiệu đơn vị trên nền phẳng trở thành `0,25`. Shortcut `1×1, stride=2` của ResNet rẻ hơn nhưng chỉ lấy một phần tư vị trí không gian trước khi chiếu. `3×3, stride=2` chồng lấn vùng nhìn, giữ nhiều tương tác biên hơn nhưng trả giá bằng nhiều phép tính và tham số.

Patch Merging khác ở chỗ nó đưa cả bốn ô vào vector `4C` trước khi chiếu. Ma trận `W_red` có thể học cả thành phần thông thấp lẫn hiệu có hướng, thay vì bị khóa vào max, average hoặc một vị trí lấy mẫu duy nhất. Nhưng nó cũng có giới hạn: các khối `2×2` không chồng lấn và không tự trộn qua biên.

Tôi khoanh chữ “có thể” trong câu vừa nói. Khả năng biểu diễn không phải bảo đảm mô hình sẽ học đúng bộ lọc mong muốn, càng không phải bằng chứng nó giải quyết ca lỗi của chúng tôi. Đó là một thuộc tính của không gian hàm và cách nối tensor; chất lượng cần thí nghiệm trên dữ liệu hợp lệ.

## Một kế toán nhỏ nhưng có ích

Ở chuyển tiếp thứ `k`, đặt `C_k=2^{k-1}C_0`, lưới đầu vào là `H_1/2^{k-1} × W_1/2^{k-1}`. Phần tuyến tính có

$$
P_{lin}(k)=(4C_k)(2C_k)=8C_k^2.
$$

Do đó số tham số tuyến tính tăng `1:4:16` qua ba lần chuyển. LayerNorm chỉ có `8C_k` tham số, tăng `1:2:4`.

Số MAC của phép chiếu ở đầu ra là

$$
\frac{H_1W_1}{4^k}\,8(2^{k-1}C_0)^2
=2H_1W_1C_0^2.
$$

Hai thừa số triệt tiêu nhau: ít token hơn đúng lúc vector đầu vào rộng hơn. Với `C=96` ở `224×224`, mỗi trong ba phép chiếu có `57.802.752` MAC theo quy ước một multiply–accumulate; tổng phần tuyến tính là `173.408.256` MAC. Ở `384×384` và `512×512`, tổng tăng theo diện tích ảnh, lần lượt khoảng `0,5096G` và `0,9060G` MAC cho ba phép chuyển. Đây là kế toán suy ra từ shape, không phải phép đo thời gian chạy.

Tôi hỏi Huy liệu “MAC bằng nhau” có nghĩa latency bằng nhau không.

“Không,” anh đáp ngay. “Kernel, layout, cache, padding, framework và thiết bị có thể làm latency khác nhau. Đừng đổi một đẳng thức đại số thành tuyên bố hiệu năng.”

## Khi chiều lẻ bước vào phòng

Ảnh thực tế không hứa chia hết cho `32`. Nếu một stage có `H` hoặc `W` lẻ, hai dòng cắt `0::2` và `1::2` không cùng kích thước.

Có hai họ hành vi tham chiếu. Bản Microsoft classification dùng:

```python
assert H % 2 == 0 and W % 2 == 0
```

Nó dừng rõ ràng. Torchvision và bản object-detection của Microsoft đệm số `0` ở cạnh dưới hoặc phải trước khi cắt lát, rồi cho đầu ra `ceil(H/2) × ceil(W/2)`. Với ảnh `300×300`, sau patch stem là `75×75`; PM1 đệm thành `76×76`, ra `38×38`, rồi PM2 ra `19×19`, PM3 lại đệm thành `20×20` và ra `10×10`.

Padding làm pipeline chạy được, nhưng không làm các ô biên trở thành dữ liệu thật. Ở góc, một đến ba trong bốn khe `x0…x3` có thể là số không nhân tạo. LayerNorm trên vector `4C` vì thế nhìn thấy thống kê khác ở biên. Nếu nhiệm vụ nhạy với lỗi sát mép ảnh, đây là điều phải kiểm thử, không được ẩn sau chữ “tự động pad”.

Minh hỏi: “Cắt cụt hàng cuối có đơn giản hơn không?”

“Đơn giản cho code, nguy hiểm cho bằng chứng,” Linh đáp. “Một lưới `75×75` mất `149` token nếu vứt hàng và cột cuối. Nếu vết lỗi nằm đúng đó, pipeline có thể sạch sẽ nhưng câu trả lời đã biến mất.”

## Ba lỗi chạy rất êm

Bẫy đầu tiên là dùng `view(B, H//2, W//2, 4*C)` thay cho bốn lát có bước nhảy. Tổng số phần tử khớp nên shape hợp lệ, nhưng với layout row-major, code gom bốn token liên tiếp trên cùng một hàng thay vì bốn token trong ô vuông `2×2`. Trên lưới `4×4`, khối đầu tiên sai sẽ là cả hàng `0`, không phải bốn tọa độ `(0,0),(1,0),(0,1),(1,1)`. Đây là lỗi hình học có thể không ném exception.

Bẫy thứ hai là đảo `x1` và `x2`, dùng thứ tự hàng-trước `[x0,x2,x1,x3]` trong khi mã tham chiếu dùng thứ tự cột-trước `[x0,x1,x2,x3]`. Train từ đầu, một phép hoán vị nhất quán có thể được hấp thụ vào trọng số. Nhưng khi nạp checkpoint chính thức, shape vẫn khớp và `strict=True` vẫn có thể thành công, trong khi các kênh cạnh ngang–dọc đã bị tráo. Đây là lý do unit test phải kiểm tra tọa độ và hợp đồng checkpoint, không chỉ kiểm tra shape.

Bẫy thứ ba là xử lý chiều lẻ bằng cách cắt đến `H//2*2, W//2*2`. Code chạy, nhưng mất toàn bộ hàng cuối và cột cuối. Với lưới `5×5`, mất `9/25` token; với `75×75`, mất `149/5625`. Padding có chủ ý và cắt cụt im lặng không phải hai cách viết tương đương: một cách giữ vị trí biên bằng giá trị sentinel đã biết, cách kia xóa quan sát.

Checklist Huy ghi vào ticket triển khai chỉ có bốn dòng: kiểm tra lát `2×2` bằng tọa độ; khóa thứ tự `[x0,x1,x2,x3]`; kiểm tra shape sau padding; và test round-trip/hook cho `C2..C5`. Tôi thêm dòng thứ năm: mọi con số từ toy hoặc suy luận phải mang nhãn, không được đưa vào báo cáo F-19.

## Trở lại câu hỏi của nhóm

Cuối buổi, An ghé qua. Cô không hỏi công thức; cô hỏi câu mà ngày mai sẽ phải nói với người vận hành.

“Nếu khung cắt thay đổi, lớp này có tự thích nghi không?”

Huy trả lời theo hai trường hợp. Giữ nguyên quy tắc Patch Merging và chỉ tăng kích thước ảnh có thể dẫn tới các lưới khác nhau, với padding biên cần được kiểm thử. Nhưng nếu đổi toàn bộ hợp đồng shape, thứ tự checkpoint hoặc cách trích feature, không có lý do để hứa “cắm vào là chạy đúng”.

Tôi nói thêm: “Và chúng ta chưa biết nó có cải thiện F-19. Chưa có ảnh gốc, nhãn chuẩn, log dự đoán hay hình học camera đủ để trả lời.”

An ghi lại, rồi hỏi liệu nhóm đã chọn Swin chưa.

Khi An rời đi, Minh nhìn bốn tầng trên bảng. Tôi thấy câu hỏi đã đổi hình dạng: không còn là “Swin có tốt hơn không?”, mà là “mỗi tầng đang mua thêm loại thông tin nào, với giá bao nhiêu, và làm sao chứng minh trên dữ liệu đúng?”

Patch Merging không phải một chiếc máy nghiền. Nó là khớp nối: đổi bốn vị trí thành bốn nhóm kênh, chuẩn hóa, rồi nén có học; giảm token để đi sâu, tăng channel để không biến tầng sâu thành một bản sao nghèo nàn của tầng nông. Khớp nối ấy mở đường cho bảng kiến trúc đầy đủ của Swin-T ở chương sau. Nhưng trước khi ráp cả cỗ máy, chúng tôi phải nhớ điều Linh viết dưới cùng bảng trắng:

> Shape đúng chỉ chứng minh tensor đi qua được. Nó chưa chứng minh thông tin đúng, checkpoint đúng, hay quyết định đúng.

*Phạm vi chứng cứ: chương không thực hiện lab và không tuyên bố F-19, hiệu năng, latency, VRAM hay lựa chọn kiến trúc. Các phép tính MAC/tham số và ví dụ padding là suy luận từ shape hoặc đối chiếu mã nguồn tham chiếu; benchmark học thuật được nhắc chỉ là bối cảnh văn liệu.*
