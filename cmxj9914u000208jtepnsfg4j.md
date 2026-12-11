---
title: "Chương 21: Chia ảnh thành patch"
datePublished: 2026-12-11T17:23:42.434Z
cuid: cmxj9914u000208jtepnsfg4j
slug: ch-ng-21-chia-nh-th-nh-patch

---

![Sơ đồ kiến trúc Vision Transformer từ chia ảnh thành patch, chiếu tuyến tính, cộng mã hóa vị trí đến Transformer Encoder và MLP Head](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/03abdeba-fa38-42c6-9ef9-51a3b62ea9f4.png)

*Luồng xử lý của Vision Transformer từ chia ảnh thành patch, mã hóa vị trí đến chuỗi Transformer Encoder.*

Minh mở laptop lúc 09:10, phóng to hai vùng “manh mối xa” trên mảnh ảnh cắt F-19 rồi hỏi:

“Nếu Transformer chỉ nhận chuỗi, nó biết patch nào ở góc nào bằng cách nào? Đổi chỗ p1 với p4 thì mô hình có nhận ra không?”

Linh dán giấy nhớ ngay mép màn hình: **MẪU BỆNH ÁN HƯ CẤU — thiếu ảnh gốc, nhãn chuẩn và nhật ký chạy; không phải bằng chứng mô hình**. “Đơn vị quan sát còn chưa đủ ảnh gốc,” cô nhắc. “Dùng ví dụ dựng tay để hiểu cơ chế thôi, đừng biến nó thành lời giải cho F-19.”

Huy kéo bảng trắng lại gần. “Bắt đầu bằng kích thước. Đừng bắt đầu bằng chữ ViT.”

Tôi ghi đường đi lên mép bảng: ảnh → patch → vector phẳng → embedding → class token và vị trí → encoder. An chốt ranh giới trước khi chúng tôi tính: “Mỗi đoạn kỹ thuật phải quay về một quyết định hoặc câu hỏi cụ thể. Hôm nay không mở cuộc chọn kiến trúc.”

## Ảnh không tự biến thành chuỗi

Tạm khép F-19 lại, xét ảnh channel-last `X ∈ R^(H×W×C)` chia thành các ô không chồng lấn cạnh `P`. Khi `H` và `W` chia hết cho `P`, số patch là `N = (H/P)(W/P) = HW/P²`. Mỗi patch có `P²C` phần tử; trải phẳng theo thứ tự khai báo cho ma trận `X_p ∈ R^(N×(P²C))`. ViT chiếu mỗi hàng bằng ma trận học được `E ∈ R^((P²C)×D)` thành chuỗi `N×D`.

Minh viết lưới đồ chơi `4×4×1` lên bảng:

```text
X = [[ 1,  2,  3,  4],
     [ 5,  6,  7,  8],
     [ 9, 10, 11, 12],
     [13, 14, 15, 16]]
```

Với `P = 2`, quét raster theo hàng và trải phẳng `[trên-trái, trên-phải, dưới-trái, dưới-phải]` cho `N = 4` patch:

```text
p1 = [ 1,  2,  5,  6],   p2 = [ 3,  4,  7,  8]
p3 = [ 9, 10, 13, 14],   p4 = [11, 12, 15, 16]
```

“Một kênh thì thứ tự trục ẩn mất,” Huy cắt ngang. “Kiểm luôn tensor `[4, 4, 2]` đi.”

Với bố cục channel-last `[H, W, C]`, channel đổi nhanh nhất tại mỗi tọa độ nên mỗi patch `2×2×2` dài `P²C = 8`. Trên mẫu `4×4×2` tăng dần trong lab cục bộ, patch đầu trả về đúng `[1, 2, 3, 4, 9, 10, 11, 12]`. Đổi sang channel-first mà không sửa phép trải phẳng sẽ tạo embedding khác từ cùng mảng byte; vì vậy layout là một phần của hợp đồng đầu vào.

Điểm dễ vỡ nằm ở kích thước không chia hết, như `H = 5, W = 3, P = 2`. “Camera ngoài xưởng không tự chiều theo bội số của 16,” Huy nói. “Cắt bớt hay đệm thêm đều làm đổi ảnh; phải khai báo chính sách, đừng để vòng lặp tự nuốt phần dư.”

Ta có ba lựa chọn: cắt phần dư, đệm tới kích thước chia hết, hoặc định nghĩa ô biên riêng. Khi đệm tường minh, `H' = ceil(H/P)P`, `W' = ceil(W/P)P` và số patch thành `(H'/P)(W'/P)`; còn stride nhỏ hơn hoặc lớn hơn `P` tạo chồng lấn hoặc khe hở, khác hợp đồng `HW/P²`. Trong Check A của lab, nhánh kiểm đã từ chối `5×3`, còn nhánh minh họa đệm `0` cạnh dưới và phải thành `6×4`, thu `N = 6` với 9 ô đệm. An giữ chính sách cắt/đệm của camera là câu hỏi mở.

## Từ patch tới embedding

Tôi chọn ma trận chiếu nguyên, không bias, shape `4×3`:

```text
E = [[1, 0, 1],
     [0, 1, 1],
     [1, 0, 0],
     [0, 1, 0]]
```

Nhân `X_p` kích thước `(4, 4)` với `E` kích thước `(4, 3)` cho bốn embedding `(4, 3)`:

```text
p1E = [ 6,  8,  3],   p2E = [10, 12,  7]
p3E = [22, 24, 19],   p4E = [26, 28, 23]
```

Trong mô hình thật, `E` được học; nếu cài đặt dùng `Linear` có bias, phải đếm bias riêng khỏi công thức không bias của bài ViT.

Huy chỉ sang `Conv2d`. Một lớp tích chập với kernel `[D, C, P, P]`, stride `P`, padding `0` và dilation `1` tương đương đại số với phép chiếu patch khi thứ tự channel, hai trục không gian, trọng số kernel và thứ tự trải phẳng khớp nhau. Trong Check B của lab, kernel `[3, 1, 2, 2]` dựng từ các cột của `E` khớp chính xác bốn vector trên; nhưng khi đảo thứ tự không gian của kernel, vector đầu lập tức sai thành `[8, 6, 11]`.

Phép `unfold` trượt cửa sổ `P×P` thành các cột rồi nhân trọng số, giúp soi trực tiếp thứ tự phần tử thay vì gộp như `Conv2d`. Vì `Conv2d` và `F.unfold` nhận channel-first `(B, C, H, W)` còn định nghĩa của nhóm là channel-last `row, col, channel`, reshape thẳng `E` mà quên hoán vị trục sẽ sai trong im lặng. Tương đương đại số cũng không bảo đảm cùng độ trễ, bộ nhớ hay sai số làm tròn trên mọi backend.

Script Python thuần in nhãn giữ ranh giới: **hand-set synthetic construction; no training; not project data; does not measure F-19 or choose an architecture.**

“Python thuần thì thấy từng vòng lặp,” Huy nhắc. “Sang PyTorch mà đảo nhầm một trục `permute` là code vẫn chạy êm dù sai embedding.”

Tôi viết đoạn PyTorch tự chứa sau để chốt phép đổi trục giữa nhân ma trận, `F.conv2d` và `F.unfold` (chỉ minh họa đại số, không phải benchmark và không tạo artifact của lab):

~~~python
import torch
import torch.nn.functional as F

B, H, W, C, P, D = 1, 4, 4, 1, 2, 3
assert H % P == 0 and W % P == 0

x = torch.arange(1, 17, dtype=torch.float32).reshape(B, H, W, C)
E = torch.tensor([[1.0, 0.0, 1.0], [0.0, 1.0, 1.0],
                  [1.0, 0.0, 0.0], [0.0, 1.0, 0.0]])

patches = x.unfold(1, P, P).unfold(2, P, P)
patches = patches.permute(0, 1, 2, 4, 5, 3).reshape(B, -1, P * P * C)
by_matrix = patches @ E

weight = E.reshape(P, P, C, D).permute(3, 2, 0, 1).contiguous()
by_conv = F.conv2d(x.permute(0, 3, 1, 2), weight, stride=P)
by_conv = by_conv.flatten(2).transpose(1, 2)

by_unfold = F.unfold(x.permute(0, 3, 1, 2), kernel_size=P, stride=P)
by_unfold = by_unfold.reshape(B, C, P, P, -1).permute(0, 4, 2, 3, 1)
by_unfold = by_unfold.reshape(B, -1, P * P * C) @ E

assert torch.equal(by_matrix, by_conv) and torch.equal(by_matrix, by_unfold)
~~~

Dòng `assert H % P == 0 and W % P == 0` chặn việc bỏ sót phần dư trong im lặng nếu đổi kích thước ảnh. Vì `F.unfold` trả cửa sổ theo channel-first, ta phải đổi trục về `row, col, channel` trước khi nhân `E`. Lưu ý `torch.equal` chỉ đạt vì `x` và `E` là số nguyên nhỏ chính xác trong `float32`; với trọng số thực tổng quát, thứ tự cộng khác nhau giữa các kernel tạo sai số làm tròn nhỏ nên phải dùng `torch.allclose`.

## Class token, pooling và hình dạng encoder

Từ chuỗi `N×D`, ViT ghép thêm class token học được (`CLS`) vào đầu chuỗi làm vector đại diện ảnh. Với `c = [100, 100, 100]`, bốn patch tạo chuỗi `(5, 3)`. Bảng vị trí có cùng shape `(N+1, D)` để cộng trực tiếp, tạo đầu vào encoder `(N+1, D)`.

Linh bước lên bảng, kẻ hai cột: **CLS readout** và **Global Average Pooling (GAP)**. “Đừng ghi CLS luôn tốt hơn,” cô nói. “Phụ lục D.3 bài ViT kể lúc đầu thử trung bình các patch thấy kém hẳn, nhưng truy lại là do learning rate. Chỉnh learning rate phù hợp thì trên ViT-B/16, CLS và GAP cho kết quả tương đương.”

Hai cách đọc khác nhau ở đường truyền gradient: gắn bộ phân loại lên hàng CLS cuối đưa gradient thẳng vào trạng thái class rồi lan ngược qua self-attention; còn GAP lấy trung bình các patch cuối nên phân bổ đều gradient về từng patch. Nhánh nào hội tụ tốt hơn còn phụ thuộc chuẩn hóa, khởi tạo, lịch học và dữ liệu thật. Tôi ghi lên bảng: muốn chọn readout phải đăng ký đủ mô hình, dữ liệu, learning rate và metric; bài thử đồ chơi hôm nay không được đóng lựa chọn đó.

## Vị trí: điều attention không tự biết

Thiếu thành phần vị trí và không dùng mask phá đối xứng, self-attention có tính permutation-equivariant: hoán vị token đầu vào thì các hàng đầu ra cũng chỉ hoán vị đúng theo phép đổi chỗ ấy. Tích vô hướng tự nó không biết “góc trên trái” hay “góc dưới phải”, nên Transformer phải đưa thông tin vị trí vào biểu diễn khi cần cấu trúc thứ tự.

Trong Check C của lab cục bộ, chúng tôi đặt bảng vị trí `Epos` shape `5×3` (hàng 0 cho class token) rồi cộng vào `[c; p1E; p2E; p3E; p4E]` để được `z`:

```text
Epos = [[0,0,0], [0,1,0], [0,0,1], [1,0,0], [1,1,0]]
z    = [[100,100,100], [6,9,3], [10,12,8], [23,24,19], [27,29,23]]
```

Đổi chỗ `p1` và `p4`: ở vị trí 1, `p4E = [26, 28, 23]` nhận `[0, 1, 0]` thành `[26, 29, 23]`; ở vị trí 4, `p1E = [6, 8, 3]` nhận `[1, 1, 0]` thành `[7, 9, 3]`. Chuỗi sau hoán vị là:

```text
z_swapped = [[100,100,100], [26,29,23], [10,12,8], [23,24,19], [7,9,3]]
```

Chúng tôi chạy cả hai nhánh qua cùng một head dot-product attention đặt tay không mask với `Q = K = (1/100)I`, `V = I`, hệ số `1/sqrt(3)`. Để kiểm tra equivariance công bằng, ta phải áp cùng phép hoán vị lên đầu ra gốc rồi mới so với đầu ra sau swap, đồng thời kiểm riêng hàng CLS và trung bình patch. Kết quả quan sát từ lượt chạy tách bạch hoàn toàn:

- **Nhánh `no_position`**: `permutation_max_abs_diff = 0.0`, `class_row_max_abs_diff = 0.0`, `mean_pool_max_abs_diff = 0.0`. Trong khi đó, so hai ma trận chưa hoán vị lại hàng lại cho `unpermuted_max_abs_diff ≈ 4.779343`—chứng minh so sánh hàng chưa hoán vị không hề kiểm tra equivariance.
- **Nhánh `with_position`**: trên đúng ba thước đo đối xứng ấy, đầu ra thực sự phá vỡ equivariance với `permutation_max_abs_diff ≈ 0.102920`, `class_row_max_abs_diff ≈ 0.045489`, và `mean_pool_max_abs_diff ≈ 0.016305` (độ lệch chưa hoán vị `4.761472` chỉ ghi để minh bạch). Cộng `Epos` không chỉ đổi ma trận đầu vào mà làm lệch thực sự đầu ra attention, dịch cả hàng CLS lẫn trung bình patch.

Minh cúi sát terminal, suýt chỉ vào số `4.779` rồi dừng lại lúc tôi giải thích phép so sánh sau hoán vị.

“Suýt nữa tôi nhìn nhầm bốn phẩy bảy,” cậu bật cười. “Hóa ra bỏ vị trí thì đổi góc trên trái với dưới phải, cả đầu ra sau hoán vị, hàng CLS lẫn trung bình patch đều giữ `0.0`. Cộng `Epos` vào, dù mới một head đặt tay, lệch đối xứng lên `0.1029`, CLS dịch `0.0455`, trung bình patch dịch `0.0163`. Câu hỏi hồi chín giờ mười có cơ chế rõ rồi—chỉ là chưa biết kiểu mã hóa nào hợp ảnh xưởng.”

Về các biến thể vị trí, ViT dùng bảng learned 1-D theo thứ tự raster: gọn khi cộng vào chuỗi nhưng nén khoảng cách 2-D thành chỉ số 1-D, khiến cuối hàng trên kề đầu hàng dưới. Transformer gốc giới thiệu sinusoidal encoding xác định theo sin/cos:

$$
\operatorname{PE}(\text{pos}, 2i) = \sin\!\left(\frac{\text{pos}}{10000^{2i / d_{\text{model}}}}\right), \qquad \operatorname{PE}(\text{pos}, 2i+1) = \cos\!\left(\frac{\text{pos}}{10000^{2i / d_{\text{model}}}}\right).
$$

Các tần số đa thang giúp không cần học bảng; khả năng ngoại suy chuỗi dài hơn là động cơ của tác giả chứ không phải bảo đảm phổ quát, và công thức không tự biến chỉ số 1-D thành tọa độ 2-D. Ngoài ra còn có mã hóa tuyệt đối 2-D và vị trí tương đối (đưa khoảng cách cặp token vào điểm attention).

Minh quay sang Linh: “Vậy bài ViT dùng 1-D là đủ, khỏi cần 2-D hay relative à?”

Linh gõ vào tiêu đề Table 8 trên máy tính bảng: “Đọc đủ điều kiện đã: **ViT-B/16**, **ImageNet 5-shot linear**. Cột Default/Stem ghi bỏ vị trí `0.61382`, 1-D `0.64206`, 2-D `0.64001`, relative `0.64032`; các cột Every Layer và Every Layer-Shared cũng có bộ số riêng. Bảng đó cho thấy thiếu vị trí thì tụt rõ trong thiết lập ấy, còn các kiểu có vị trí sát nhau—không phải định luật cho ảnh kiểm tra bề mặt.”

## Đổi resolution và đếm đúng thứ cần đếm

Nếu giữ `P` mà tăng độ phân giải khi fine-tune, chuỗi patch dài hơn bảng vị trí cũ. ViT nội suy 2-D bảng learned position theo lưới ảnh gốc và tách riêng hàng vị trí của class token.

Thao tác gồm bốn bước: tách hàng class; reshape phần còn lại từ `(h·w)×D` thành `h×w×D`; đưa `D` làm trục channel để nội suy bilinear độc lập trên từng chiều (mỗi điểm đích là tổ hợp trọng số bốn điểm lân cận); rồi đổi về channel-last, trải phẳng raster và nối lại hàng class. Vì thư viện khác nhau về căn góc, trục độ dài 1 và chống răng cưa, chỉ ghi “nội suy 2-D” chưa đủ tái lập. Trong Check D của lab, nội suy bilinear giữ góc từ `2×2` gồm `[[0, 10], [20, 30]]` sang `3×3` cho:

```text
[[ 0,  5, 10],
 [10, 15, 20],
 [20, 25, 30]]
```

Bốn góc giữ nguyên, class position đứng riêng. Ba dòng PyTorch sau đối chiếu đúng quy ước căn góc này (chỉ kiểm quy ước bảng vị trí, không biến đổi pixel ảnh và không chứng minh fine-tune tốt hơn):

~~~python
import torch
import torch.nn.functional as F

pos = torch.tensor([[[[0.0, 10.0], [20.0, 30.0]]]])  # shape (1, 1, 2, 2)
pos_3x3 = F.interpolate(pos, size=(3, 3), mode="bilinear", align_corners=True)
~~~

Tham số `align_corners=True` khóa hai đầu lưới mới trùng lưới cũ nên tái tạo đúng bảng `3×3` trên.

Tiếp theo, tôi phân rã tham số đầu vào của **ViT-Base** (`D = 768`, `C = 3`) thành ba phần: chiếu patch `P²C×D`, vector CLS `D`, và bảng vị trí `(N+1)×D` (khớp Check D của lab):

| Ảnh, `P` | `N` | `P²C` | Chiếu `E` | CLS | Vị trí `(N+1)D` | Tổng phụ (không bias) | Có bias (`+768`) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `224×224×3`, `16` | `196` | `768` | `589,824` | `768` | `151,296` (`197×768`) | `741,888` | `742,656` |
| `224×224×3`, `32` | `49` | `3,072` | `2,359,296` | `768` | `38,400` (`50×768`) | `2,398,464` | `2,399,232` |
| `384×384×3`, `16` | `576` | `768` | `589,824` | `768` | `443,136` (`577×768`) | `1,033,728` | `1,034,496` |

Ba hàng cho thấy sự đánh đổi ngược chiều giữa `P` và `N`: tăng `P` từ `16` lên `32` trên `224×224` giảm `N` bốn lần (`196 → 49`) và kéo bảng vị trí xuống `38,400`, nhưng tăng `P²C` bốn lần (`768 → 3,072`) đẩy lớp chiếu `E` lên `2,359,296`. Ngược lại, giữ `P = 16` và nâng lên `384×384` giữ nguyên `E = 589,824`, nhưng đẩy `N` lên `576` và bảng vị trí lên `443,136`.

Huy khoanh đỏ cột tổng phụ: “Chưa cộng encoder blocks, LayerNorm, head hay optimizer—và tham số không phải độ trễ chạy máy.”

Minh nhìn vào hai dòng `P = 16` và `P = 32`: “Nếu vết xước mảnh cỡ vài pixel mà cắt ô `P = 32`, chi tiết dễ chìm vào nền. Về phía ảnh, tôi nghiêng về `P` nhỏ.”

Huy phản bác ngay: “Giảm nửa `P` là số token `N` nhân bốn. Tham số chiếu giảm thật, nhưng chuỗi dài gấp bốn lần, cách xếp bộ nhớ đổi hẳn, mà phần tính trong encoder còn chưa đếm. Trên hộp suy luận ngoài xưởng, ít tham số hơn không có nghĩa chạy nhanh hơn.”

“Cả hai mới là giả thuyết,” Linh cắt lời. “Muốn chọn `P`, phải dựa trên kích thước lỗi thật của ảnh nguồn, chốt metric bỏ sót theo đúng đơn vị quan sát và đặt giao thức thử ngang bằng—không đoán từ lưới 4×4.”

An ghi cả hai hướng `P` nhỏ và `P` lớn vào cột câu hỏi mở: “Tôi giữ nguyên hai phương án trên bảng. Chưa có dữ liệu gốc, hình học camera và phép đo thiết bị thì không khoanh mặc định.”

## Dữ liệu không phải khẩu hiệu

Minh hỏi vì sao bài ViT nhấn mạnh pre-training dữ liệu lớn. Linh đọc đúng bối cảnh bài báo: CNN có tính cục bộ và translation equivariance, còn Transformer chuẩn có ít inductive bias đặc thù ảnh hơn ngoài bước tách patch. Họ khảo sát ImageNet (`~1,3` triệu ảnh / `1.000` lớp), ImageNet-21k (`~14` triệu / `21.000` lớp) và JFT (`~303` triệu / `18.000` lớp): trên dữ liệu cỡ vừa thiếu chính quy hóa mạnh, ViT kém ResNet tương đương; bức tranh mới đổi ở quy mô tiền huấn luyện rất lớn.

An gạch dưới “chỉ là bối cảnh từ bài báo”: không thể suy ra F-19 cần tập kiểu JFT, ViT luôn thắng CNN hay CNN luôn có inductive bias tốt hơn cho bài toán của chúng tôi.

## Dừng ở đúng ranh giới

Tôi chụp bảng trắng khóa ranh giới sáng nay. Lab cục bộ đã làm rõ đường đi từ `H×W×C` sang `N×(P²C)`, chiếu thành `N×D`, ghép class token và cộng vị trí thành `(N+1)×D`, đồng thời chứng minh bố cục trục, tính chia hết, chính sách biên và vị trí đều thuộc hợp đồng kỹ thuật. Sáng nay không xác định patch nào mang manh mối F-19, không đo độ chính xác, độ trễ hay bộ nhớ, không chốt CLS/GAP, mã hóa vị trí hay lựa chọn CNN, ViT, Swin. Trên bảng điều tra, nguyên nhân gốc F-19 vẫn chưa đủ dữ kiện kết luận, lựa chọn mô hình để mở, phép so sánh kiến trúc trên dữ liệu dự án chưa chạy, và các câu hỏi về hình học camera, dữ liệu gốc, đối chứng hai manh mối cùng giao thức đo thiết bị vẫn giữ nguyên chủ sở hữu.

Trước khi rời phòng, An dừng mắt ở dòng `384×384` với `N = 576` rồi hỏi Huy:

“Nếu xưởng muốn giữ camera độ phân giải cao hơn để đỡ mất chi tiết mà vẫn dùng cùng cỡ patch, nhịp kiểm tra trên dây chuyền và ngân sách phần cứng hiện tại có gánh nổi không?”

Huy gõ đầu bút vào con số `576`. “Bảng tham số đầu vào này chưa trả lời được đâu, An. Tăng độ phân giải mà giữ `P` sẽ kéo dài chuỗi `N`, còn phần ngốn tài nguyên thật sự nằm ở tương tác giữa các token trong encoder. Chiều mai tôi với Sơn sẽ tách chi phí tính toán và bộ nhớ theo `N`, `D` và độ phân giải trước khi bàn phần cứng.”

An gật đầu, khép sổ tay lại. Nhóm đã nắm rõ ảnh biến thành chuỗi token mang vị trí ra sao; bài toán kế tiếp là cái giá phải trả khi chuỗi ấy dài ra.
