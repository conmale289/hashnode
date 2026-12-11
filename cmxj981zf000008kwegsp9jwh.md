---
title: "Chương 12: Bao xa là receptive field?"
datePublished: 2026-12-11T17:22:56.894Z
cuid: cmxj981zf000008kwegsp9jwh
slug: ch-ng-12-bao-xa-l-receptive-field

---

![Sơ đồ so sánh receptive field lý thuyết 7×7 qua ba lớp tích chập 3×3 với vùng tiếp nhận hiệu dụng tập trung ở tâm](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/6a2a07ae-8719-4c76-86ce-b18eab92ba43.png)

*Sự mở rộng receptive field lý thuyết qua ba lớp Conv 3×3 và phân bố Gaussian của receptive field hiệu dụng.*

Sáng 13 tháng 2, Minh đặt crop F-19 cạnh heatmap của ngày hôm trước. Crop chỉ còn một vết nhỏ ở giữa; ngoài mép phải là một cạnh sản phẩm và bóng đèn bị cắt ngang.

“Nếu lớp cuối chỉ gom vùng này,” Minh nói, “thì model có biết vết nằm trong cấu trúc nào không?”

Tôi mở notebook, rồi đóng lại. Heatmap không có tên layer, target, checkpoint hay run ID. Chúng tôi cũng chưa biết kiến trúc nào đã tạo ra nó. Linh nhìn qua vai tôi.

“Đừng tính trên F-19,” cô nói. “Ta chưa có input đầy đủ để nối phép tính với case.”

Câu hỏi vẫn có giá trị, nhưng phải đổi dạng: một activation ở sâu trong mạng *có thể* nhận ảnh hưởng từ vùng nào, và trên input cụ thể nó *thực sự* nhạy với vùng nào? Hai câu đó nghe gần nhau, nhưng không phải một.

## Vùng có thể ảnh hưởng

Receptive field (RF) lý thuyết là vùng input có đường truyền đồ thị tới một activation. Nó không nói rằng mọi pixel trong vùng đều có đóng góp đáng kể. Hãy tưởng tượng đặt ngón tay lên một ô của feature map cuối rồi lần ngược các kernel, stride và pooling về ảnh. Những pixel có thể đi qua chuỗi phép tính tạo thành vùng phụ thuộc danh nghĩa.

Để tính bằng tay, tôi ghi hai số cạnh mỗi lớp:

```text
j_0 = 1       # jump: khoảng cách giữa hai tâm kề nhau quy về input
r_0 = 1       # receptive field của một điểm input

r_l = r_{l-1} + (k_l - 1) d_l j_{l-1}
j_l = j_{l-1} s_l
```

`k` là kernel size, `s` là stride, `d` là dilation. Padding không làm công thức kích thước vùng nội tại tự nhiên hơn; nó quyết định phần nào của vùng rơi ra ngoài biên được thay bằng giá trị đệm, đồng thời ảnh hưởng tọa độ tâm. Công thức này là một phép suy dẫn hình học có điều kiện, không phải con số của CNN trong dự án.

### Worked example: ba lớp nhỏ

Minh đưa ra chuỗi toy trong artifact: `(k, s) = (3, 1), (2, 2), (3, 1)`, dilation đều bằng một.

```text
ban dau: r=1, j=1
lop 1:   r=1+(3-1)*1=3, j=1*1=1
lop 2:   r=3+(2-1)*1=4, j=1*2=2
lop 3:   r=4+(3-1)*2=8, j=2*1=2
```

Một điểm ở đầu ra cuối có RF lý thuyết dài 8 pixel trong chuỗi một chiều; hai điểm kề nhau cách nhau 2 pixel trên input vì lớp stride 2 đã tăng `jump`. Harness kiểm tra đúng `r=8`, `j=2`. Đây là quan sát toy lặp lại byte-identical, không phải graph hay checkpoint của project.

Trong ảnh hai chiều, cùng phép tính áp dụng theo từng trục nếu kernel vuông và stride giống nhau. Nhưng cần cẩn thận với shape: giảm feature-map từ `224 x 224` xuống `112 x 112` không có nghĩa mỗi activation chỉ “nhìn” một ô 2 x 2. Độ phân giải biểu diễn và vùng input có thể ảnh hưởng là hai đại lượng khác nhau. Pooling hoặc stride làm feature map thưa hơn, đồng thời làm `jump` lớn hơn; xếp nhiều convolution 3 x 3 liên tiếp mở rộng RF mà không nhất thiết đổi độ phân giải. VGG dùng chính kiểu xếp lớp và pooling này trong cấu hình được công bố; đó là thuộc tính của cấu hình VGG, không phải lời mô tả model của chúng tôi.

Dilation làm các điểm kernel cách xa nhau hơn. Với kernel 3 và dilation 2, phần đóng góp vào RF là `(3-1)*2`, trước khi nhân jump. Padding giữ hoặc điều chỉnh kích thước không gian theo quy ước API, nhưng vùng ở gần biên có thể đi qua các giá trị đệm thay vì pixel thật. Vì vậy một RF “8” chưa nói tất cả tám vị trí đều là nội dung ảnh hợp lệ.

Residual và shortcut mở thêm đường truyền. Ở một block residual, output có thể nhận tín hiệu từ nhánh biến đổi và nhánh identity; RF của output phải xét các đường này, không chỉ đường kernel dài nhất. Inception lại dùng các nhánh kernel và pooling khác kích thước để gom context ở nhiều scale. Những cơ chế này làm dependency graph phong phú hơn, nhưng không chứng minh model nào phù hợp với F-19.

## RF lý thuyết không phải vùng đang được dùng

Tôi chạy một toy khác trong cùng harness: hai lần tích chập tuyến tính với kernel đối xứng `[0.25, 0.5, 0.25]`. Support của ảnh hưởng dài năm vị trí, nhưng trọng lượng tuyệt đối tập trung ở vector:

```text
[0.0625, 0.25, 0.375, 0.25, 0.0625]
```

Ở ngưỡng 75% do harness khai báo, bán kính nhỏ nhất quanh tâm là 1, chứa khối lượng 0.875. Assertions chạy thành công, nhưng kernel, lớp và ngưỡng đều được bịa để dạy học.

Ví dụ này chỉ giúp tách hai câu:

1. **Nominal RF:** theo graph và phép tính kernel/stride/dilation, vùng nào có đường truyền tới activation?
2. **Effective influence:** trên input, checkpoint, target và layer đã khóa, vùng nào làm output thay đổi đáng kể khi đo bằng gradient hoặc perturbation?

Effective receptive field (ERF) không phải một con số tự có của kiến trúc. Gradient phụ thuộc input và scalar đích; occlusion phụ thuộc baseline, mask và cách chạy lại model. Nếu đổi target từ logit sang probability, đổi layer, checkpoint hoặc preprocessing, ta đã hỏi một câu khác. Đây chỉ là suy luận giới hạn từ toy, không phải đo ERF của CNN hay Swin.

Gradient có thể cho biết độ nhạy cục bộ, nhưng saturation hoặc triệt tiêu có thể làm một vùng ít gradient dù nó vẫn cần trong chế độ khác. Occlusion đo score delta sau một can thiệp; thay một vùng bằng zero có thể tạo ảnh ngoài phân phối, phá texture và đồng thời thay nhiều tín hiệu. Vì vậy delta không tự là quan hệ nhân quả trong dây chuyền.

Protocol tối thiểu phải khóa `input → transform → tensor → model/checkpoint/run → target scalar → layer → artifact`. Sau đó mới chọn các bán kính mask, baseline và control. Một control nền cùng diện tích, một input không defect, repeat cùng run và một ngưỡng chấp nhận được đăng ký trước sẽ giúp phân biệt thay đổi có cấu trúc với nhiễu phương pháp.

## Dịch chuyển, bất biến và biên ảnh

Minh viết lên bảng: “CNN có hiểu vị trí không?” Câu trả lời không thể là “có” hoặc “không” nếu bỏ qua phép biến đổi.

Với convolution rời rạc, chia sẻ trọng số tạo ra tính *equivariance* lý tưởng: nếu dịch input một lượng phù hợp và không đụng biên, feature có xu hướng dịch theo. Đó không phải invariance. Equivariance nghĩa là output biến đổi tương ứng với input; invariance nghĩa là output giữ nguyên dưới biến đổi. Pooling, stride, padding, resize và head làm điều kiện này phức tạp: dịch một pixel qua lớp stride 2 không nhất thiết dịch output đúng một pixel, còn padding tạo boundary condition khác giữa tâm ảnh và mép ảnh.

Một classifier có global pooling có thể bớt nhạy với tọa độ tuyệt đối, nhưng đó là tính chất của toàn operator và task. Detection hoặc segmentation lại cần giữ thông tin vị trí. Không được nói “CNN luôn translation-invariant”, cũng không được suy ra rằng CNN không thể học quan hệ xa. Các cấu hình như VGG với nhiều convolution/pooling và Inception với các nhánh đa tỉ lệ cho thấy kiến trúc có thể mở rộng context bằng những cách khác nhau; đó không phải bằng chứng cho model project.

## Phép thử nào sẽ phân biệt các giả thuyết?

Tiếp theo, giữ input, target, layer và baseline cố định rồi đo gradient hoặc score delta theo các vành context tăng dần. Một ablation giữ vết trung tâm nhưng che context, kèm mask ngẫu nhiên cùng diện tích và input control, có thể phân biệt các giả thuyết ấy trong protocol. Tuy nhiên nếu crop đã cắt mất cạnh hoặc transform chưa được nối, phép thử chỉ đo artifact của crop.

## Trở lại phòng họp

An bước vào đúng lúc Linh mở provenance card.

“Có thể đổi CNN không?” chị hỏi.

“Chưa,” tôi nói. “Một RF đủ rộng cũng không chứng minh model dùng đúng context. Một RF hẹp theo lý thuyết cũng chưa chứng minh Swin là lời giải.”

Tôi vẽ hai vòng tròn không đồng tâm: vòng ngoài là vùng *có thể* ảnh hưởng theo graph; vùng trong là phần *có bằng chứng* đang ảnh hưởng dưới một protocol cụ thể. Khoảng cách giữa chúng không phải lý do để đổi kiến trúc ngay. Nó là danh sách phép đo còn thiếu.

Ngày 13 tháng 2 kết thúc ở đó. Chúng tôi chưa biết F-19 cần context xa, chưa biết CNN hiện tại có RF nào, và chưa có quyền gọi một heatmap là lời giải. Nhưng câu hỏi đã sắc hơn: trước khi thử Transformer, phải biết giới hạn đến từ đường truyền kiến trúc, trọng số học được, dữ liệu, hay chính cách chúng tôi cắt và đo ảnh.

Chương sau sẽ không bắt đầu bằng một lời hứa về Swin. Nó bắt đầu bằng các họ CNN và những cách khác nhau để mở rộng context mà vẫn giữ được phép đo công bằng.
