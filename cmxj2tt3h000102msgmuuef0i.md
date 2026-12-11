---
title: "Chương 11: Bản đồ không phải lời giải"
datePublished: 2026-12-11T14:23:54.496Z
cuid: cmxj2tt3h000102msgmuuef0i
slug: ch-ng-11-b-n-kh-ng-ph-i-l-i-gi-i

---

![Sơ đồ phân cấp feature map qua 4 tầng mạng CNN từ ảnh đầu vào đến bản đồ ngữ nghĩa tầng sâu](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/17614b54-63b9-4908-bcf7-9cf9bbc84a90.png)

*Phân cấp đặc trưng từ biên cục bộ ở tầng nông đến ngữ nghĩa tổng thể ở tầng sâu.*

Sáng 12 tháng 2, Minh gửi cho tôi một ảnh chụp màn hình thay vì một đường dẫn artifact.

Ở giữa ảnh là một bề mặt kim loại xám. Một vệt đỏ chạy ngang góc trái, đúng gần chỗ cậu khoanh bằng bút vàng. Bên cạnh có dòng `activation map — defect?`.

“Anh thấy chưa?” Minh nói khi tôi bước vào phòng họp. “Model đang nhìn vào vết đó. Nếu map đỏ nằm trên defect thì ta biết nó bỏ sót vì representation yếu. Đổi model thôi.”

Tôi phóng to phần metadata. Tên layer trống. Target trống. Checkpoint, transform, run ID đều trống. Ảnh chỉ là crop F-19, không phải full input. Hồ sơ F-19 vẫn không có reference label, prediction hay quyết định threshold. Nó chưa phải false negative; nó chỉ là một clue hư cấu chưa nối được vào đường đi của model.

Linh kéo ghế lại gần. “Nếu che vùng đỏ mà score không đổi thì bản đồ vừa nói gì?”

Minh im lặng vài giây. Câu hỏi ấy làm đổi việc chúng tôi phải làm trong buổi sáng: không tìm một màu đỏ thuyết phục, mà tìm xem bản đồ đang trả lời câu hỏi nào, dưới điều kiện nào, và không trả lời được câu hỏi nào.

## Feature map không phải bản đồ chú thích

Trong VGG, các lớp tích chập 3x3 được xếp chồng để tạo biểu diễn sâu hơn; pooling làm giảm độ phân giải feature map trong khi mở rộng vùng đầu vào được tích lũy bởi các lớp sau. Đây là mô tả của kiến trúc VGG, không phải định luật rằng mọi CNN đều có cùng hierarchy.

Điều đó chưa biến activation thành lời giải thích. Một feature map là trạng thái bên trong của phép tính. Nó có thể chứa tín hiệu hữu ích, tín hiệu tương quan, shortcut của nền hoặc một phản ứng không được dùng đáng kể ở đầu ra. Nếu lấy một kênh rồi tô màu lên ảnh, tôi mới chỉ mô tả một phần trạng thái ở một lớp, không chứng minh lớp đó quyết định class score.

Tôi vẽ ba lưới lên bảng:

```text
ảnh đầu vào:       (3, 224, 224)
feature nông:      (64, 112, 112)
feature sâu:       (512, 14, 14)
```

Các shape này là sơ đồ minh họa, không phải trace của project. Một map `14 x 14` được đưa về `224 x 224` để overlay là một phép ánh xạ lên lưới lớn hơn; nó không tự khôi phục chi tiết đã mất trên lưới thô. Với Swin, các stage cũng tạo biểu diễn phân cấp: patch merging giảm số token không gian và tăng chiều kênh, còn window và shifted window tổ chức tương tác theo từng stage. Vì vậy một overlay đẹp không nói cho chúng tôi rằng model dự án đã dùng đúng stage, checkpoint hay transform nào.

“Vậy map có ích ở đâu?” Minh hỏi.

“Nó giúp đặt giả thuyết,” tôi nói. “Nhưng giả thuyết phải ghi rõ target, layer và input. Không có ba thứ đó, ta không biết mình vừa vẽ cái gì.”

## Một công thức có điều kiện

Để hiểu phần đó, hãy tạm xét một scalar đích `y^c`, chẳng hạn logit của class `c` trước softmax. Ở layer đích, activation kênh `k` là `A^k` có lưới `h x w`. Ta có thể lấy gradient của scalar đích theo từng ô:

$$
\frac{\partial y^c}{\partial A_{i,j}^k}
$$

Một công thức Grad-CAM-like thường dùng trung bình gradient theo không gian làm trọng số kênh:

$$
\begin{aligned}
\alpha_k^c &= \frac{1}{Z} \sum_i \sum_j \frac{\partial y^c}{\partial A_{i,j}^k}, \\
L^c &= \operatorname{ReLU}\!\left(\sum_k \alpha_k^c A^k\right).
\end{aligned}
$$

Trong đó `Z = h * w`, `alpha_k^c` nói mức gradient trung bình của scalar đích đối với kênh `k`, còn `L^c` là map thô sau tổng có trọng số và ReLU. Sau đó map thường được resize về kích thước input để quan sát. Công thức này là reconstruction sư phạm cho chương, không phải trích dẫn đã kiểm chứng từ paper Grad-CAM trong kho.

Điểm quan trọng nằm ở chữ “đích”. Nếu đổi từ logit class lỗi sang xác suất sau softmax, loss, hoặc một score khác, đạo hàm thay đổi. Nếu đổi target layer, activation shape và ngữ nghĩa map thay đổi. Nếu đổi checkpoint, transform, chế độ `train/eval` hoặc normalization, kết quả cũng là một attribution khác. Vì thế provenance tối thiểu phải giữ `source_hash`, transform, tensor shape, model/checkpoint/run, scalar đích và layer name.

Gradient còn là độ nhạy cục bộ dưới model và input đã khóa. Gradient nhỏ có thể xuất hiện do saturation hoặc triệt tiêu; gradient lớn không tự chứng minh feature đó là nguyên nhân trong thế giới thực. ReLU trong công thức chỉ giữ phần đóng góp dương theo quy ước đang dùng; nó không biến map thành nhãn defect.

Tôi viết lên đầu bảng:

```text
attribution(input, model, checkpoint, target, layer, transform)
```

Thay bất kỳ đối số nào, câu hỏi thay đổi.

## Một bản đồ nhìn đúng vẫn có thể sai

Minh muốn một ví dụ nhỏ đủ rõ để cả nhóm không tranh luận bằng trực giác. Tôi mở artifact cục bộ của . Harness Python tiêu chuẩn chạy trên hai feature map `2 x 2`, gradient khai báo, input và hệ số score được bịa sẵn. Nó tính một map Grad-CAM-like bằng trung bình gradient theo kênh, rồi tính occlusion một ô bằng cách thay ô đó bằng zero và đo chênh lệch score. Đây là phép thử an toàn trên máy cục bộ, không dùng checkpoint, dữ liệu hay target của project.

### Tính thử từng ô

Lấy case `aligned_signal`. Có hai feature-map channels, mỗi channel có shape `(2, 2)`; gradient tương ứng cũng có hai channel shape `(2, 2)`. Channel thứ nhất là

```text
A^1 = [[1, 0], [0, 0]],   d y / d A^1 = [[1, 1], [1, 1]]
```

Channel thứ hai là

```text
A^2 = [[0, 0], [0, 1]],   d y / d A^2 = [[0, 0], [0, 0]]
```

Vì `Z = 2 * 2 = 4`, hai trọng số channel là:

```text
alpha_1 = (1 + 1 + 1 + 1) / 4 = 1
alpha_2 = (0 + 0 + 0 + 0) / 4 = 0
```

Tổng có trọng số ở từng ô là `1*A^1 + 0*A^2`, tức

```text
[[1*1 + 0*0, 1*0 + 0*0],
 [1*0 + 0*0, 1*0 + 0*1]]
= [[1, 0], [0, 0]]
```

Tất cả giá trị đã không âm nên ReLU giữ nguyên map. Hot cell là `[0, 0]`, đúng với output `heatmap` của artifact. Cùng phép tính trên case deceptive vẫn có `alpha_1 = 1`, `alpha_2 = 0` và cùng map `[[1, 0], [0, 0]]`, dù score coefficients của case đó đặt độ nhạy ở ô `[1, 1]`. Đây là phép tính kiểm tra được từ tensors đã khai báo, không phải activation hay gradient của một model học được.

Trong case thứ nhất, ô nóng `[0, 0]` cũng là ô có occlusion delta `1.0`. Trong case thứ hai, heatmap vẫn y hệt và vẫn nóng ở `[0, 0]`, nhưng occlusion tại đó bằng `0.0`; delta lớn nhất `1.0` nằm ở `[1, 1]`. Hai kết quả này được ghi trong stdout và repeat byte-identical của harness.

Đây là một counterexample có chủ ý, không phải benchmark. Các tensor, gradient và score coefficient đều do chúng tôi khai báo. Nó chỉ cho thấy rằng một bản đồ có thể trông hợp lý trong phép tổng hợp đã chọn nhưng không trùng với độ nhạy của một phép can thiệp khác.

Tôi không nói “occlusion đã tìm ra nguyên nhân”. Khi che một vùng bằng zero, ảnh có thể ra ngoài phân phối; biên nhân tạo, texture bị phá hoặc nhiều tín hiệu bị đổi cùng lúc. Delta đo score thay đổi dưới intervention cụ thể, không tự động là hiệu ứng nhân quả của defect trong dây chuyền.

Điều này tạo ra ba tầng câu hỏi khác nhau:

1. **Attribution:** dưới target, layer và input đã chọn, gradient-weighted map ở đâu nổi bật?
2. **Perturbation:** nếu thay vùng theo baseline đã ghi, score đổi bao nhiêu?
3. **Causality:** trong thế giới của tác vụ, vùng đó có phải nguyên nhân của quyết định hay không?

Tầng sau không được suy ra chỉ bằng cách tô overlay lên ảnh.

## Protocol trước khi nhìn màu

Linh lấy notebook của Minh và biến nó thành một checklist. Với mỗi input, chúng tôi phải khóa:

```text
source hash -> transform -> tensor -> model/checkpoint/run
                       -> target scalar -> target layer -> map/output hash
```

Sau đó mới được xem map. Layer sensitivity phải được chạy trên các layer đã định trước, không chọn map đẹp nhất sau khi xem. Target sensitivity phải phân biệt logit, probability, loss và decision threshold. Với map transformer, cần ghi cách bỏ token đặc biệt nếu có và cách reshape token về grid; attention weights không được gọi là explanation chỉ vì chúng có hình dạng ma trận.

Phép kiểm tra occlusion tối thiểu cũng phải có protocol: giữ checkpoint và preprocessing, chọn baseline, tạo mask, chạy lại cùng scalar, ghi delta và ghi các trường hợp mask tạo input bất thường. So sánh ranking của delta với ranking của map chỉ trả lời câu hỏi về sự phù hợp giữa hai phép đo đã chọn. Nó không thay label, error metric, calibration hay lineage.

Chúng tôi còn cần negative control: vùng nền tương đương, input không có defect hoặc một mask được định trước. Cần lặp cùng input nếu muốn nói về stability. Nếu map đổi mạnh theo layer, target hoặc run, đó là kết quả cần báo cáo, không phải lý do để giữ lại tấm overlay dễ nhìn nhất.

## Trở lại F-19

An vào phòng khi Minh đang điền provenance card.

“Tôi cần câu trả lời cho sprint,” chị nói. “Heatmap này có đủ để đổi CNN không?”

“Không,” tôi đáp. “Nó chưa đủ để kết luận model nhìn đúng vùng, càng chưa đủ để nói F-19 là false negative.”

Tôi đóng ảnh heatmap lại. Màu đỏ đã trở về đúng vị trí của nó: một dấu hiệu để hỏi tiếp, không phải lời khai.

Câu hỏi tiếp theo không còn là “vùng đỏ có đúng không?”. Một vùng attribution nhỏ có thể nằm trong một vùng tiếp nhận lớn hơn; ngược lại, map coarse có thể che mất quan hệ giữa những vùng xa nhau. Muốn biết CNN có thể tiếp nhận ngữ cảnh bao xa, chúng tôi phải tính receptive field lý thuyết và phân biệt nó với effective receptive field. phần đang xét sẽ bắt đầu từ khoảng cách đó.
