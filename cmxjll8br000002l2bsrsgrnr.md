---
title: "Chương 24: Cửa sổ đầu tiên của Swin"
datePublished: 2026-12-11T23:09:07.000Z
cuid: cmxjll8br000002l2bsrsgrnr
slug: ch-ng-24-c-a-s-u-ti-n-c-a-swin

---

![Sơ đồ chia feature map 8×8 thành 4 cửa sổ 4×4 thực hiện Window Attention song song và ghép ngược lại](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/4b4d1bc5-50b1-4be0-a1fb-b14231c576f3.png)

*Phân vùng lưới đặc trưng thành các cửa sổ M×M không chồng lấn trong W-MSA và giới hạn giao tiếp qua biên.*

Chín giờ rưỡi sáng thứ Ba, bảng trắng di động vẫn còn vệt mờ cột `14×14 × 768` của ViT-Base chiều qua. Tôi kẻ vạch dọc chia đôi bảng: bên trái là một cột phẳng duy nhất tỉ lệ `1/16` của ViT-Base, giữ nguyên qua mọi tầng; bên phải là bốn bậc thang thu nhỏ của Swin-T từ `56×56 × 96` xuống `28×28 × 192`, `14×14 × 384`, `7×7 × 768`, kèm lưới ô `7×7` trên bậc đầu.

Minh cầm cà phê đứng sát lại, mắt sáng lên: “Patch `4×4` mịn gấp bốn lần ViT-B/16, có đủ bốn nấc `1/4, 1/8, 1/16, 1/32` hệt ResNet để gắn đầu phát hiện hay phân đoạn! Trên lưới `56×56`, cắt `64` cửa sổ `7×7` chạy riêng giảm ngay `64` lần bộ nhớ ma trận attention. Chỉ chia cửa sổ đều là vừa có đa tỉ lệ kiểu CNN vừa có Transformer nhẹ rồi còn gì.”

Cậu rút bút xanh định viết nhanh dưới góc bảng: `windows = x.reshape(B * nH * nW, M * M, C)`. Huy vừa kéo ghế đã gõ hai ngón tay lên bàn:

“Dừng bút Minh. Gọi thẳng `reshape` trên `(B, H, W, C)` chạy êm không văng lỗi đâu — nhưng mỗi ‘cửa sổ’ bị xé thành các dải hàng ngang kéo dọc chiều rộng ảnh, hỏng sạch lân cận 2D. Với lại nếu ảnh là `512×512`, tầng đầu `128×128` chia `7` dư `2` — hai cột thừa cậu nhét đâu?”

Ngòi bút xanh khựng lại. Nhát chặn của Huy kéo cả nhóm vào đúng đầu việc An giao cuối chiều qua: mổ xẻ viên gạch chia cửa sổ đầu tiên của Swin trước khi bàn bất kỳ mô hình nào.

## Kim tự tháp bốn tầng, song ánh phân vùng cửa sổ và hợp đồng đệm biên

Trong Swin Transformer v1 (Liu et al., ICCV 2021), khác ViT cắt ngay patch `16×16`, ảnh RGB qua **Patch Partition `4×4`** không chồng lấn (`4×4×3 = 48` giá trị trên lưới `H/4 × W/4`), rồi qua **Linear Embedding** chiếu sang chiều ẩn `C` (`C = 96` ở **Swin-T**) kèm `LayerNorm` — tương đương `nn.Conv2d(3, C, kernel_size=4, stride=4)` theo sau bởi đổi trục `NHWC` và `LayerNorm` trong mã nguồn Microsoft và Torchvision. Xương sống gồm **4 stage phân cấp** (`H/4, H/8, H/16, H/32`; kênh `C, 2C, 4C, 8C`), khớp bộ tỉ lệ VGG/ResNet để gắn trực tiếp FPN hay U-Net (bước giảm phân giải `2×`, tăng kênh `2×` giữa các stage sẽ giải phẫu riêng ở buổi sau). Swin-T đặt `depths = [2, 2, 6, 2]` (`12` khối), `num_heads = [3, 6, 12, 24]` giữ cố định `d_h = C_s/h_s = 32`, `M = 7`, tỉ lệ mở rộng MLP `4`, và đọc đầu ra bằng **Global Average Pooling** trên Stage 4 thay cho `CLS`.

Mốc tham khảo công bố (không phải dữ liệu hay phần cứng xưởng): Table 1(a) bài báo ghi Swin-T `224×224` khoảng `29M` tham số, `4,5G` FLOPs, `755,2 img/s` (V100), `81,3%` ImageNet-1K top-1; Torchvision `0.29` (`swin_t`, `IMAGENET1K_V1`) ghi `28.288.354` tham số, `4,49` GFLOPS, `min_size = 224×224`, `acc@1 = 81,474%`, `acc@5 = 95,776%`, `108,2 MB`, `Resize(232, BICUBIC) → CenterCrop(224)`.

Cho đầu vào `(B, 3, 224, 224)` với `M = 7`, hợp đồng kích thước 4 stage trải ra gọn gàng:

|Stage|Tỉ lệ|Lưới `(h,w)`|`hw`|`C_s`|Khối|Heads (`d_h`)|`n_win`|Shape `(B,h,w,C_s)`|Sau chia cửa sổ|
|---|---:|---:|---:|---:|---:|---:|---:|---|---|
|Stage 1|`4×`|`56×56`|`3.136`|`96`|`2`|`3` (`32`)|**`64`**|`(B,56,56,96)`|`(64B,49,96)`|
|Stage 2|`8×`|`28×28`|`784`|`192`|`2`|`6` (`32`)|**`16`**|`(B,28,28,192)`|`(16B,49,192)`|
|Stage 3|`16×`|`14×14`|`196`|`384`|`6`|`12` (`32`)|**`4`**|`(B,14,14,384)`|`(4B,49,384)`|
|Stage 4|`32×`|`7×7`|`49`|`768`|`2`|`24` (`32`)|**`1`**|`(B,7,7,768)`|`(1B,49,768)`|

Vì `224 = 32×7`, cả bốn lưới đều chia hết cho `M = 7`; riêng Stage 4 chỉ còn đúng **`1` cửa sổ** nên trùng khít global MSA trên `49` token.

Để chia `(B, H, W, C)` (`H = n_H·M`, `W = n_W·M`) thành lô cửa sổ mà giữ nguyên ô vuông `M×M`, **`window_partition`** bắt buộc tách 6 chiều rồi hoán vị trục: `view(B, n_H, M, n_W, M, C)` → **`permute(0, 1, 3, 2, 4, 5)`** → `.contiguous().view(B·n_win, M², C)`. Phép nghịch **`window_reverse`** dùng lại chính `permute(0, 1, 3, 2, 4, 5)` (tự nghịch đảo) để khôi phục `(B, H, W, C)`. Song ánh tọa độ chính xác giữa `(b, r, c)` và `(idx_win, t)` là:

$$w_r = \lfloor r/M \rfloor,\; w_c = \lfloor c/M \rfloor,\; u = r \bmod M,\; v = c \bmod M,\quad \text{idx\_win} = (b\,n_H + w_r)n_W + w_c,\; t = uM + v$$

Nếu bỏ `permute` mà gọi thẳng `reshape(B·n_win, M², C)`, thứ tự bộ nhớ hàng ngang (*row-major*) sẽ gom `M²` phần tử nối tiếp dọc hàng rộng `W` thay vì ô vuông 2D — không hề báo lỗi shape.

Khi `(H, W)` không chia hết cho `M` (như `512×512` trên ADE20K cho Stage 1 là `128×128`), chú thích 4 của Swin v1 và Torchvision `swin_transformer.py` dùng **đệm 0 phải–dưới**: `pad_r = (M - W % M) % M`, `pad_b = (M - H % M) % M` (dấu `% M` ngoài cùng tránh đệm thừa `M` cột khi đã chia hết), `F.pad(x, (0, 0, 0, pad_r, 0, pad_b))` trên `NHWC`, chạy W-MSA (với `attn_mask = None` khi `shift_size = [0, 0]`), rồi cắt ngược `x[:, :H, :W, :].contiguous()` sau `window_reverse`.

Đoạn mã PyTorch dưới đây minh họa hợp đồng trên *(chỉ minh họa sư phạm đối chiếu Microsoft/Torchvision, không phải benchmark phần cứng)*:

```python
import torch, torch.nn.functional as F

def pad_and_partition(x: torch.Tensor, M: int):
    B, H, W, C = x.shape
    pad_r, pad_b = (M - W % M) % M, (M - H % M) % M
    if pad_r > 0 or pad_b > 0:
        x = F.pad(x, (0, 0, 0, pad_r, 0, pad_b))
    _, Hp, Wp, _ = x.shape
    nH, nW = Hp // M, Wp // M
    win = x.view(B, nH, M, nW, M, C).permute(0, 1, 3, 2, 4, 5).contiguous().view(-1, M * M, C)
    return win, H, W, Hp, Wp

def reverse_and_unpad(win: torch.Tensor, M: int, H: int, W: int, Hp: int, Wp: int):
    nH, nW = Hp // M, Wp // M
    B = win.shape[0] // (nH * nW)
    x = win.view(B, nH, nW, M, M, -1).permute(0, 1, 3, 2, 4, 5).contiguous().view(B, Hp, Wp, -1)
    return x[:, :H, :W, :].contiguous()
```

**Check A** (kiểm chứng số học xác định trên lưới tổng hợp mã hóa tọa độ, không randomness, trọng số chưa huấn luyện) xác minh:
- Trên `(1, 4, 4, 2), M = 2`: `window_partition` 6 chiều gom chuẩn 4 ô `2×2` (`W0 = [(0,0),(0,1),(1,0),(1,1)]` … `W3 = [(2,2),(2,3),(3,2),(3,3)]`), `window_reverse` sai số **`0,0`**. Ngược lại, `reshape` ngây thơ giữ shape `[4, 4, 2]` nhưng cắt thành 4 dải ngang `1×4` (`W0 = [(0,0),(0,1),(0,2),(0,3)]` …), làm sai **`8/16` ô (`50,0%`)** và hỏng cả **`4/4` cửa sổ**.
- Lưới `5×5` (`M = 2`) đệm lên `6×6` (`9` cửa sổ, `11/36 = 30,56%` ô đệm), cắt ngược sai số **`0,0`**; `56×56` (`M = 7`) cho `pad_b = pad_r = 0`; Stage 1 của `512×512` (`128×128, M = 7`) đệm `pad_r = pad_b = 5` lên `133×133`, **`361` cửa sổ** với **`1.305/17.689 = 7,38%`** ô đệm (`+7,97%` so với `16.384` ô thật).

**Check D** soi cửa sổ biên trên `5×5 → 6×6` (`M = 2`, 2 head, `attn_mask = None`, `qkv_bias = None`, `row_err = 1,11e-16`): cửa sổ nội `W0` có khối lượng chú ý vào ô đệm bằng `0,0`, nhưng ở cửa sổ góc `W8` gồm 1 ô thật `(4, 4)` và 3 ô đệm `0`, do `exp(0) = 1 > 0`, softmax không mask rò rỉ trung bình **`73,63%`** trọng số sang 3 ô đệm (**`0,7471`** Head 0, **`0,7254`** Head 1), hạ tự chú ý của `(4, 4)` xuống `0,2637`; nếu `QKV` có bias, ô đệm còn bơm thêm vector bias vào ô thật cạnh mép trước lúc cắt ngược.

Minh gãi đầu đặt bút: “Thua trắng vụ `reshape`. Giữ nguyên shape mà hỏng nửa số ô trong cả bốn cửa sổ thì tìm lỗi cả tuần không ra. Nhưng khóa xong 6 chiều với đệm biên rồi thì cửa sổ đều vẫn giảm tính toán cực mạnh ở mọi tầng đúng không anh?”

## W-MSA, phương trình độ phức tạp và kế toán qua bốn tầng

Huy chỉ lên chữ **W-MSA**. Khối Swin dùng cửa sổ đều giữ khung **Pre-LN**, hai đường residual và **MLP hai lớp GELU** như ViT, chỉ thay global MSA bằng attention độc lập trên từng cửa sổ `M×M` (trong Swin đầy đủ, khối này luân phiên với một khối nối biên ở tầng sau và có thêm bias vị trí tương đối — hai phần sẽ mổ xẻ riêng):

$$\hat{z}^{l} = \operatorname{W-MSA}\bigl(\operatorname{LN}(z^{l-1})\bigr) + z^{l-1}, \qquad z^{l} = \operatorname{MLP}\bigl(\operatorname{LN}(\hat{z}^{l})\bigr) + \hat{z}^{l}$$

Trên tensor `(B·n_win, M², C)`, W-MSA tính $A = \operatorname{softmax}(QK^\top / \sqrt{d_h})$ cỡ `(B·n_win, h_s, M², M²)` độc lập cho từng cửa sổ rồi ghép trả lưới 2D qua `window_reverse`. So với *sliding-window attention* — nơi mỗi pixel truy vấn đòi tập key lân cận khác nhau gây truy cập bộ nhớ phân tán — trong W-MSA **cả `M²` truy vấn cùng cửa sổ dùng chung một tập key duy nhất**, chạy gọn thành một lượt batched GEMM. Trên V100 của bài báo (Table 5, chỉ là ngữ cảnh văn liệu), Stage 1 Swin-T tốn `122,5 ms` (sliding window thường) hoặc `7,6 ms` (kernel tùy biến) so với `2,8 ms` cho cửa sổ không dịch.

Tôi viết cạnh nhau **Eq. (1)** và **Eq. (2)** của Liu et al. (đếm **MACs** cho `B = 1` ở riêng module MSA/W-MSA, bỏ qua SoftMax theo chú thích 3 và **chưa tính** hai lớp MLP tốn thêm `8hwC²` ở cả hai phía):

$$\Omega(\text{MSA}) = 4hwC^2 + 2(hw)^2 C \qquad \text{(1)}, \qquad \Omega(\text{W-MSA}) = 4hwC^2 + 2M^2 hw C \qquad \text{(2)}$$

Hạng tử chiếu tuyến tính `Q, K, V, W^O` giữ nguyên **`4hwC²`** (cũng như MLP `8hwC²` không đổi); W-MSA chỉ hạ phần tương tác cặp từ bậc hai `2(hw)²C` xuống tuyến tính `2M²hwC` khi `M` cố định — giảm đúng tỉ số `hw / M² = n_win` cho phần tương tác lẫn số phần tử ma trận `A`.

**Check B** kế toán chính xác 4 stage Swin-T `224×224` (`M = 7, B = 1`, 1 lớp) và mở rộng Stage 1 lên `448×448`, `512×512`:

|Cấu hình (`h×w`, `C`, `h_s`, `n_win`)|Chiếu `4hwC²`|Tổng MSA (MACs)|Tổng W-MSA (MACs)|Tỉ số MACs|`A` FP32 MSA|`A` FP32 W-MSA|Tỉ số `A`|
|---|---:|---:|---:|---:|---:|---:|---:|
|Stage 1 (`56×56`, `96`, `3`, `64`)|`115.605.504`|`2.003,83M`|`145.108.992` (`145,11M`)|**`13,81×`**|`112,55 MiB`|`1,76 MiB`|**`64×`**|
|Stage 2 (`28×28`, `192`, `6`, `16`)|`115.605.504`|`351,63M`|`130.357.248` (`130,36M`)|**`2,70×`**|`14,07 MiB`|`0,88 MiB`|**`16×`**|
|Stage 3 (`14×14`, `384`, `12`, `4`)|`115.605.504`|`145,11M`|`122.981.376` (`122,98M`)|**`1,18×`**|`1,76 MiB`|`0,44 MiB`|**`4×`**|
|Stage 4 (`7×7`, `768`, `24`, `1`)|`115.605.504`|`119,29M`|`119.293.440` (`119,29M`)|**`1,00×`**|`0,22 MiB`|`0,22 MiB`|**`1×`**|
|Stage 1 `448×448` (`112×112`, `256`)|`462.422.016`|`30.673,99M`|`580,44M`|**`52,85×`**|`1.800,75 MiB`|`7,03 MiB`|**`256×`**|
|Stage 1 `512×512` (`128→133`, `361`)|`603,98M` *(đệm `652,09M`)*|`52.143,59M`|`818,51M`|**`63,71×`**|`3.072,00 MiB`|`9,92 MiB`|**`309,70×`**|

Ba điểm sửa thẳng trực giác “giảm đều ở mọi tầng”:
1. **Bất biến kim tự tháp:** mỗi lần xuống stage, `hw` giảm `4×` còn `C²` tăng `4×`, nên **`4hwC² = 115.605.504` (`115,61M`) MACs** và MLP **`8hwC² = 231.211.008` (`231,21M`) MACs** giữ nguyên tuyệt đối qua cả 4 stage.
2. **Mạnh ở tầng nông, tắt về `1,00×` ở tầng sâu:** tại Stage 1, phần bậc hai chiếm `94,23%` trong MSA nên W-MSA cắt `92,76%` (`13,81×` MACs, `64×` bộ nhớ `A`), đưa phần chiếu trở lại chiếm `79,67%`; tới Stage 4, tỉ trọng chiếu lên `96,91%` và mức giảm về `1,00×`.
3. **Đòn bẩy ở ảnh lớn:** tại `512×512` (đệm `133×133`, `361` cửa sổ), 1 bản sao `A` FP32 của global MSA phình tới **`3.072,00 MiB` (`3,00 GiB`)**, còn W-MSA đệm chỉ cần **`9,92 MiB`** (`309,70×` bộ nhớ, `63,71×` MACs).

Huy khoanh đỏ dòng MLP `231,21M` nằm ngoài Eq. (1)–(2): “Giữ hai cái phanh: công thức này bỏ SoftMax và MLP nặng gấp đôi phần chiếu, còn MACs hay MiB trên bảng **không** đổi thẳng ra mili-giây hay peak VRAM trên hộp suy luận xưởng — tốc độ thật còn dính băng thông bộ nhớ, `.contiguous()` và kernel thiết bị.”

Minh gật gù, định ghi tóm tắt cạnh bảng — rồi chợt khựng tay ngay giữa lưới ô vuông.

## Điểm mù vách cửa sổ của W-MSA thuần

Mười một giờ mười lăm, Linh vừa tới bàn thì Minh cầm bút đỏ vạch một vết xước mảnh chạy ngang qua vạch chia hai cửa sổ liền kề.

“Anh Sơn, chị Linh, khoan đã… Hai ô sát hai bên vạch này trên ảnh thật chỉ cách một bước patch. Nếu W-MSA chỉ cho token cùng ô nhìn nhau, thế chồng hai hay sáu lớp liên tiếp thì hai đầu vết xước có trao đổi được không?”

Tôi viết ngay dưới nét đỏ: gom token theo từng cửa sổ, ma trận tương tác toàn lưới $A_{\text{equiv}} \in \mathbb{R}^{hw \times hw}$ của W-MSA thuần có dạng **khối-chéo tuyệt đối** — mọi phần tử ngoài `n_win` khối `M²×M²` đều bằng `0`:

$$A_{\text{equiv}} = \operatorname{diag}\!\bigl(A^{(0)},\; A^{(1)},\; \dots,\; A^{(n_{\text{win}}-1)}\bigr)$$

Linh nối mắt xích quyết định: `LayerNorm` và `MLP` tác động **độc lập từng token (*position-wise*)**, còn tích của bao nhiêu ma trận khối-chéo cùng phân vùng vẫn là khối-chéo. Chồng `2`, `6` hay `100` khối `W-MSA + LN + MLP` thuần cố định, hai ô sát vách `(r, M - 1)` và `(r, M)` vẫn bị ngăn cách tuyệt đối:

$$\frac{\partial z_{\text{out}}(r, M)}{\partial z_{\text{in}}(r, M - 1)} = \mathbf{0}$$

Chúng chỉ gặp lại muộn hơn ở các stage sâu khi chi tiết mảnh đã bị gộp thô.

**Check C** kiểm chứng trên **2 lớp Pre-LN `W-MSA + GELU MLP` thuần** (`(1, 4, 4, 4), M = 2, h = 2, d_h = 2, d_ff = 16, shift_size = 0`, trọng số đặt tay chưa huấn luyện):
- Sai số tổng hàng đạt **`1,11e-16`** ở cả hai lớp; ma trận `16×16` tương đương Lớp 1 có **`0` phần tử khác `0` ngoài khối chéo**.
- Nhiễu loạn tại ô biên `(1, 1)` thuộc Window 0 dùng vector đan dấu **`[+5, -5, +5, -5]`** thay vì `[+5, +5, +5, +5]` vì `Pre-LN` trừ trung bình kênh nên bất biến với tịnh tiến hằng số (`LN(x + c·1) = LN(x)`, sai khác chẩn đoán `1,82e-15`).
- Sau 2 lớp, các ô Window 0 lệch mạnh — `(1, 1) = 10,3426`, **`(1, 0) = 0,4431`**, `(0, 0) = 0,4297`, `(0, 1) = 0,4206` — còn hàng xóm sát vách **`(1, 2) = 0,0`**, **`(2, 1) = 0,0`** và cả **12 ô thuộc Windows 1–3 lệch đúng `0,0`**.
- Đối chứng **1 lớp global MSA** cùng trọng số Lớp 1 (`row_err = 2,22e-16`): `(1, 2)` lệch **`0,0317`**, `(2, 1)` lệch **`0,0917`**, nhỏ nhất trên 12 ô ngoài Window 0 là **`0,0118 > 0`**.

Linh mở **Table 4–5** của Swin v1: Liu et al. nêu rõ W-MSA thiếu kết nối qua cửa sổ làm hạn chế sức biểu diễn, và bảng ablation Swin-T đối chiếu `w/o shifting` với `shifted windows`:

|Cấu hình Swin-T *(ngữ cảnh công bố Table 4–5, Swin v1)*|ImageNet top-1|COCO `AP^box`|COCO `AP^mask`|ADE20K `mIoU`|V100 FPS|
|---|---:|---:|---:|---:|---:|
|`w/o shifting` *(chỉ dùng W-MSA đều)*|`80,2%`|`47,7`|`41,5`|`43,3`|`770`|
|`shifted windows` *(có nối thông biên)*|`81,3%` (`+1,1%`)|`50,5` (`+2,8`)|`43,7` (`+2,2`)|`46,1` (`+2,8`)|`755`|

“Ghi rõ trên biên bản,” Linh nói, “số ImageNet, COCO, ADE20K và V100 này chỉ là kết quả học thuật trên phần cứng khác, không phải dữ liệu xưởng. Nhưng nó khớp con số `0,0` vừa đo: thiếu giao tiếp biên hụt mạnh ở tác vụ định vị (`-2,8` box AP, `-2,8` mIoU), còn đánh đổi tốc độ V100 rất nhỏ (`770` xuống `755` FPS).”

Minh thở hắt, cười tự giễu nhìn nét đỏ bị cắt đôi: “Sập luôn kỳ vọng đầu sáng của em. Cửa sổ đều cứu chi phí rất mạnh ở tầng đầu, nhưng tự dựng vách tường kín bưng ngay giữa vết xước.”

## Ranh giới kiểm chứng và đề bài cho bước tiếp theo

Trước buổi họp ngắn với An, tôi ghi ranh giới kiểm chứng cho toàn bộ **Check A–D**: kịch bản thuần Python xác định trên `Python 3.15.2`, dùng lưới tổng hợp mã hóa tọa độ và trọng số đặt tay chưa huấn luyện, không randomness, không phải dữ liệu dự án hay benchmark phần cứng, và cố ý chưa cài dịch cửa sổ, mặt nạ che biên, bias vị trí tương đối hay gộp patch.

Linh khóa nguyên trạng thái dự án: nguyên nhân gốc chưa xác định, lựa chọn mô hình để ngỏ, so sánh kiến trúc và kiểm định đóng góp trên dữ liệu dự án chưa chạy, F-19 vẫn thiếu ảnh gốc, nhãn chuẩn, nhật ký dự đoán cùng hình học camera, còn đo đạc hộp suy luận xưởng vẫn chưa thực thi.

Một giờ chiều, An ghé nghe tóm tắt mười phút. Không hỏi công thức hay tensor, cô nhìn thẳng vào nét bút đỏ cắt vạch chia ô:

“Tôi hiểu đúng rủi ro vận hành chưa nhé: chia ảnh thành từng ô nhỏ cố định giúp đỡ đội chi phí khi soi ảnh nét, nhưng nếu giữ lưới ô đứng yên thì vết xước dài vắt qua ranh giới hai ô sẽ bị cắt làm hai nửa mù nhau?”

“Đúng tuyệt đối chị An ạ,” tôi đáp. “Hai điểm sát hai bên đường kẻ qua bao nhiêu lớp cửa sổ cố định đi nữa vẫn có truyền thông tin trực tiếp bằng không.”

An gật đầu gọn: “Nếu rủi ro bỏ sót ở vết lỗi vắt biên còn đó thì chưa thể hào hứng sớm với kiểu chia ô cố định được. Tôi giữ ngân sách kiểm chứng từng bước nhỏ, chưa chọn mô hình hay đụng dữ liệu xưởng. Câu hỏi kế tiếp là gì?”

Huy gập sổ, nêu ba ràng buộc: “Làm sao để hai cửa sổ sát vách giao tiếp trực tiếp qua ranh giới giữa hai lớp liên tiếp — mà **không** quay lại cửa sổ trượt truy cập bộ nhớ phân tán chậm chạp, **không** quay lại attention toàn cục bậc hai, và **không** sinh hàng loạt cửa sổ lẻ kích cỡ không đều làm vỡ phép tính theo lô?”

An ghi một dòng rồi chốt: “Buổi tới các cậu giải mã đúng cách phá bức tường giữa các cửa sổ trong ba ràng buộc đó rồi báo lại đánh đổi.”

Cô rời đi, tôi lau bảng nháp nhưng giữ lại nét đỏ cắt ngang hai ô vuông. Viên gạch đầu tiên của Swin đã lộ đủ hai mặt — đa tỉ lệ gọn nhẹ ở tầng nông, đi kèm bức tường `0,0` ngay trên đường biên. Phá bức tường ấy mà vẫn giữ gọn phép tính theo lô là nút thắt của buổi tới.
