---
title: "Chương 8: Kernel nhìn thấy gì?"
datePublished: 2026-12-11T14:21:36.392Z
cuid: cmxj2qujb000002mk545m4bsx
slug: ch-ng-8-kernel-nh-n-th-y-g

---

![Sơ đồ tính tích chập 2D giữa ma trận đầu vào 5×5 và kernel lọc biên dọc 3×3 tạo feature map 3×3](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2b891f66-665b-4067-8f31-aab7fe89a33a.png align="center")

*Ví dụ số học phép tích chập 2D trượt kernel 3×3 trên đầu vào 5×5 tạo feature map 3×3.*

Sáng thứ Hai, Minh gửi vào nhóm một crop vuông và một dòng chú thích: “Vết mảnh sát mép, sau resize khó thấy.” Tên file là F-19. Không có hash ảnh nguồn, phiên bản resize, prediction, checkpoint hay reference label.

“Nếu viết ‘resize làm mất vết’ thì sao?” Minh hỏi.

“Thì ta đang biến một lời nhớ lại thành kết luận,” Linh nói. “F-19 còn chưa có run để gọi là false negative.”

Tôi không thích câu trả lời ấy, vì nó không cho Minh một việc có thể chạy ngay. Nhưng nó đúng. Chúng tôi chưa thể kiểm tra ảnh thật, nên thu hẹp câu hỏi: trước khi một kernel học được gì, một phép lọc cục bộ thực sự làm gì với lưới pixel? Câu hỏi này không giải quyết F-19; nó giúp chúng tôi biết cần truy những trường nào khi có tensor và run.

## Một ô cửa sổ, không phải cả bức ảnh

Tôi vẽ một lưới 5 x 5 trên bảng. Một kernel 3 x 3 chỉ đặt lên chín ô mỗi lần. Nó tính một số, dịch sang phải một bước, tính số khác, rồi tiếp tục. Output tại một vị trí vì thế chỉ đọc một vùng lân cận: đó là **local connectivity**.

Với input một kênh `X` và kernel `K`, phép tính mà các thư viện học sâu thường gọi là convolution là **cross-correlation**:

```text
Y[i,j] = sum_u sum_v X[i+u, j+v] * K[u,v]
```

Kernel được giữ nguyên hướng. Trong convolution toán học theo định nghĩa cổ điển, kernel bị lật theo cả hai trục trước khi nhân rồi cộng. Nếu kernel đối xứng thì hai kết quả trùng nhau; nếu không, chúng có thể khác. `torch.nn.Conv2d` của PyTorch 2.15 ghi rõ phép toán là cross-correlation, dù tên lớp vẫn là “Conv2d”.

Để tính ô đầu tiên, tôi chọn ví dụ mô phỏng:

```text
X =       K =
0 0 0 0 0    -1  1  0
0 1 0 1 0    -1  1  0
0 1 1 1 0    -1  1  0
0 1 0 1 0
0 0 0 0 0
```

Với cửa sổ góc trên trái, chín phần tử của `X` nhân từng phần tử của `K`, rồi cộng: cột đầu đóng góp `0`, cột giữa đóng góp `2`, cột cuối đóng góp `0`, nên kết quả là `2`. Dịch cửa sổ sang phải tạo ô kế tiếp, vẫn dùng đúng kernel đó. Với padding bằng 0, stride 1 và không dilation, có ba vị trí theo chiều dọc và ba vị trí theo chiều ngang, nên output là 3 x 3. Đây chính là input và kernel mô phỏng được lưu trong harness; chúng không phải feature map của F-19.

Minh nhìn các ô lặp lại trên bảng. “Một bộ trọng số đi khắp ảnh?”

“Đúng. Đó là **weight sharing**,” tôi nói. “Ta không cấp một kernel riêng cho từng vị trí. Cùng kernel được áp dụng tại nhiều vị trí, nên số tham số không tăng theo chiều rộng và chiều cao của ảnh. Thiên kiến đi kèm là một pattern cục bộ có thể hữu ích dù xuất hiện ở nơi khác.”

Linh ngắt lời: “Thiên kiến, không phải bảo đảm bất biến dịch chuyển.”

Cô chỉ vào mép lưới. Padding, stride, các lớp sau và quy tắc quyết định cuối có thể khiến vị trí vẫn quan trọng. Một ví dụ pattern được đổi chỗ chỉ minh họa cơ chế dùng lại trọng số; nó không đo độ bền với crop, resize hay ánh sáng của model dự án.

## Từ một kênh đến nhiều kênh

Lưới trên bảng quá sạch. Ảnh thật thường có nhiều channel. Với input dạng `(N, C_in, H, W)`, một output channel không chỉ có một ma trận 2D; nó có một kernel cho mỗi input channel rồi cộng các đáp ứng lại, cộng thêm một bias. Viết gọn cho output channel `j`:

```text
Y[n,j] = bias[j] + sum_k cross_correlation(W[j,k], X[n,k])
```

Nếu `groups=1`, mỗi output channel có thể kết nối với toàn bộ input channel. Trọng số có dạng `(C_out, C_in, K_h, K_w)`. Vì vậy một lớp có nhiều output channel tạo ra nhiều feature map: mỗi map là một cách kết hợp khác nhau giữa lân cận không gian và các channel. `groups` thay đổi connectivity; depthwise là trường hợp đặc biệt với ràng buộc riêng.

Điều này giải thích vì sao nói “kernel 3 x 3” đôi khi thiếu: đó có thể chỉ là footprint không gian, còn bank trọng số thực tế còn mang chiều channel. Bias cũng là tham số theo output channel. Khi truy model-boundary, chúng tôi phải ghi cả số channel, thứ tự channel, shape và dtype; nếu chỉ biết ảnh vuông thì chưa biết phép tính thật.

“Vậy kernel đã biết cạnh hay vết chưa?” Minh hỏi.

“Chưa,” tôi đáp. Cross-correlation là forward operator. Kernel chỉ là tham số được điều chỉnh trong huấn luyện bằng loss và gradient; chương này chưa có checkpoint, loss hay gradient của dự án. Câu hỏi kernel học thế nào để chín chương sau trả lời.

## Ba núm điều khiển hình học

Tôi viết công thức theo từng chiều:

```text
H_out = floor((H_in + 2P - D*(K - 1) - 1) / S + 1)
W_out = floor((W_in + 2P - D*(K - 1) - 1) / S + 1)
```

`K` là kích thước kernel, `P` là padding, `S` là stride và `D` là dilation. Với tham số khác nhau theo chiều cao và rộng, mỗi biến có chỉ số riêng; công thức trên là trường hợp dùng cùng một giá trị. Đây là công thức đếm vị trí cửa sổ hợp lệ, không phải công thức chất lượng hay độ chính xác.

**Padding.** Với `P=1`, ta thêm một viền zero quanh lưới 5 x 5. Kernel vẫn có thể đặt tại vị trí mép, nhưng một phần cửa sổ lúc này là số 0 nhân với trọng số, không phải pixel thật. Padding có thể giữ kích thước khi các điều kiện phù hợp; nó không khôi phục thông tin đã bị crop hoặc resize mất.

**Stride.** Với `S=1`, cửa sổ dịch từng ô. Với `S=2`, nó dịch hai ô, bỏ qua các vị trí trung gian. Input 5 x 5, kernel 3 x 3, padding 1 cho:

```text
floor((5 + 2*1 - 1*(3-1) - 1)/2 + 1) = 3
```

Output là 3 x 3. Việc output nhỏ hơn không tự cho biết feature tốt hay xấu; nó chỉ nói ta đã lấy ít vị trí hơn.

**Dilation.** Dilation đặt khoảng cách giữa các điểm kernel. Với `D=2`, footprint hiệu dụng của kernel 3 x 3 là `2*(3-1)+1 = 5`: kernel chạm các điểm cách nhau một ô trong vùng 5 x 5. Trên input 5 x 5, padding 0 và stride 1, chỉ còn một vị trí:

```text
floor((5 + 0 - 2*(3-1) - 1)/1 + 1) = 1
```

Dilation nhìn span rộng hơn nhưng lấy ít điểm hơn trong span; nó không phải phép phóng to ảnh.

Harness local của chúng tôi chạy đúng bốn cấu hình trên lưới và kernel mô phỏng: `3 x 3` cho valid/stride 1, `5 x 5` cho padding 1/stride 1, `3 x 3` cho padding 1/stride 2 và `1 x 1` cho dilation 2. Lần chạy lặp cho stdout byte-identical, exit status bằng 0. Đây là quan sát của một harness CPU-only viết bằng standard library trên input mô phỏng, không phải metric hay feature map dự án.

Tôi đánh dấu cạnh zero bằng bút đỏ. Nếu không làm vậy, người đọc rất dễ tưởng một đáp ứng ở mép là tín hiệu thật. Với F-19, chúng tôi còn chưa biết pipeline dùng padding nào, resize nào, tensor layout nào, hay kernel nào. Mọi nhánh “resize làm mất vết”, “padding làm lệch vết” và “CNN không nhìn thấy vết” vẫn là giả thuyết cạnh tranh.

## Điều kernel không thể nói thay chúng ta

Minh đặt crop F-19 cạnh ma trận 5 x 5. Một bên là lời mô tả hư cấu về vết mảnh ở mép; bên kia là một phép tính hoàn toàn kiểm soát được. Hai thứ trông giống nhau ở trực giác “chi tiết nhỏ”, nhưng chúng không cùng địa vị bằng chứng.

Ví dụ toy chứng minh rằng một kernel cục bộ có thể được áp dụng nhiều lần, rằng channel có thể được trộn, và rằng padding, stride, dilation làm thay đổi vị trí cũng như shape output. Nó không chứng minh kernel thật của hệ thống có trọng số tương tự, không chứng minh ảnh đã đi qua resize cụ thể nào, và không chứng minh F-19 là false negative.

Linh mở bảng lineage:

```text
source bytes/hash -> transform/version -> tensor shape/dtype/range
-> checkpoint/run -> feature map/prediction -> reference label/decision rule
```

“Vậy ta đã biết vì sao máy bỏ sót chưa?”

Tôi đóng bảng bằng một câu hỏi mới. Kernel không tự sinh ra kiến thức từ tên gọi “convolution”. Nó nhận một input, tạo feature map theo các trọng số hiện có, rồi chờ loss nói cho nó biết sai ở đâu. Để sau sẽ lần theo forward, loss và gradient: bằng cách nào một con số lỗi quay ngược qua phép tính này để điều chỉnh kernel? Đó là bước tiếp theo, không phải kết luận đã có hôm nay.