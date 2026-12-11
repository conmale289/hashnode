---
title: "Chương 26: Bias vị trí tương đối"
datePublished: 2026-12-11T23:09:16.908Z
cuid: cmxjllfze000002p5hk233gcn
slug: ch-ng-26-bias-v-tr-t-ng-i

---

![Sơ đồ ánh xạ hiệu tọa độ tương đối trong cửa sổ 3×3 sang bảng tham số học được 5×5 cộng vào logit attention](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/f940c374-3de0-4f8f-89e5-710020ac2697.png)

*Ánh xạ hiệu tọa độ 2D trong cửa sổ sang bảng tham số học được Relative Position Bias B̂.*

Chín giờ rưỡi sáng thứ Năm, bảng trắng đã xóa sơ đồ dịch vòng hôm qua, chỉ còn ô vuông `2×2` đánh số `0, 1, 2, 3` cùng hai chấm màu giống hệt nhau. Tôi gõ đầu bút lên hàng đầu:

“Hôm qua mình khâu xong vách giữa các cửa sổ. Giờ nhìn ruột một cửa sổ `M×M`: tráo chỗ ô `1` và `2` mà không có tín hiệu vị trí thì $Q K^\top / \sqrt{d_h}$ làm gì?”

Với $X \in \mathbb{R}^{N \times C}$ ($N = M^2$) và ma trận hoán vị $P \in \lbrace 0, 1\rbrace ^{N \times N}$ ($X' = P X$), các phép chiếu $Q'=PQ, K'=PK, V'=PV$ đi theo từng token:

$$\operatorname{SoftMax}\left(\frac{Q' K'^\top}{\sqrt{d_h}}\right) V' = \operatorname{SoftMax}\left(P \frac{Q K^\top}{\sqrt{d_h}} P^\top\right) P V = P \  \operatorname{SoftMax}\left(\frac{Q K^\top}{\sqrt{d_h}}\right) V$$

“Nó **đồng biến theo hoán vị**,” tôi nói. “Attention thuần nội dung coi cửa sổ như **túi patch không thứ tự** (*bag of patches*) — hai điểm sát cạnh hay chéo góc nhận cùng điểm chú ý nếu đặc trưng giống nhau.”

Minh bật phản xạ từ hồi mổ ViT: “Sao phải cầu kỳ anh Sơn? Cộng thẳng bảng tọa độ tuyệt đối $E_{\text{pos}}$ một lần ở đầu vào như ViT, khỏi đụng từng block!”

Linh mở laptop, lắc đầu: “Cẩn thận Minh. Cộng $E_{\text{pos}}$ toàn ảnh phá **bất biến tịnh tiến 2D** — vết xước nhích một patch là đổi sạch tọa độ — lại buộc nội suy $E_{\text{pos}}$ mỗi khi đổi cỡ ảnh. Lát soi bảng Swin v1 cậu sẽ thấy gắn tọa độ tuyệt đối còn kéo định vị tụt dưới cả… không dùng vị trí.”

Minh đổi hướng ngay: “Vậy gói trong từng cửa sổ `M×M`: mỗi cặp `(i, j)` học riêng trên ma trận $B \in \mathbb{R}^{M^2 \times M^2}$!”

Huy viết hai số lên góc bảng: “Hộp `7×7` có `49` token. Ma trận tự do `49×49` tốn **`2.401` tham số/head**, còn số độ lệch tương đối chỉ là `13×13 = 169` — phình **`14,21` lần**. Tệ hơn: hai cặp cùng sang phải ở hai hàng khác nhau chẳng chia sẻ quy tắc tịnh tiến 2D nào!”

Minh gật gù: “Thua cả hai. Vậy Swin nén `2.401` cặp về `169` ô thế nào mà không mất hướng trái–phải, trên–dưới?”

## Eq. (4), song ánh chỉ số và bất bình đẳng gradient

Tôi viết **Eq. (4)** của Swin v1 — cộng **bias vị trí tương đối** trực tiếp vào logit trước `SoftMax` cho từng head ($Q, K, V \in \mathbb{R}^{M^2 \times d}$, $d = d_h = 32$):

$$\operatorname{Attention}(Q, K, V) = \operatorname{SoftMax}\left(\frac{Q K^\top}{\sqrt{d}} + B\right) V$$

Vì độ lệch có dấu $(\Delta y, \Delta x) = (r_i - r_j,\  c_i - c_j)$ dọc mỗi trục thuộc $[-(M-1),\  M-1]$, Swin tham số hóa bảng tra $\hat{B} \in \mathbb{R}^{(2M-1)\times(2M-1)}$ và lấy $B_{i,j} = \hat{B}[\Delta y + M - 1,\  \Delta x + M - 1]$. Cách này vừa **phá bất biến hoán vị có hướng** ($P B P^\top \neq B$, không ép $\hat{B}[\Delta y, \Delta x] = \hat{B}[-\Delta y, -\Delta x]$), vừa **bảo toàn bất biến tịnh tiến 2D cục bộ** (dịch cả query lẫn key đi $(t_y, t_x)$ giữ nguyên hiệu tọa độ, và một $\hat{B}$ phát sóng cho mọi cửa sổ).

Để tra 1D tức thời, Microsoft và Torchvision trải phẳng bằng công thức đóng:

$$\operatorname{idx}(i, j) = (\Delta y + M - 1)(2M - 1) + (\Delta x + M - 1) \in \bigl\lbrace 0, \dots, (2M-1)^2 - 1 \bigr\rbrace$$

Ánh xạ này mang **ba bất biến**: đường chéo chính trỏ ô tâm $\frac{(2M-1)^2 - 1}{2}$ (`4, 24, 84, 264` cho `M = 2, 4, 7, 12`); cặp phản xạ thỏa $\operatorname{idx}(i, j) + \operatorname{idx}(j, i) = (2M-1)^2 - 1$ (`8, 48, 168, 528`), tách rạch hướng $i \to j$ và $j \to i$; và ma trận có cấu trúc khối Toeplitz (BTTB). Trên cửa sổ `M = 2` (`0=(0,0), 1=(0,1), 2=(1,0), 3=(1,1)`, tâm `4`):

|Query \ Key|`0: (0,0)`|`1: (0,1)`|`2: (1,0)`|`3: (1,1)`|
|---|---|---|---|---|
|**`0: (0,0)`**|**`4`** `(0,0)`|`3` `(0,-1)`|`1` `(-1,0)`|`0` `(-1,-1)`|
|**`1: (0,1)`**|`5` `(0,+1)`|**`4`** `(0,0)`|`2` `(-1,+1)`|`1` `(-1,0)`|
|**`2: (1,0)`**|`7` `(+1,0)`|`6` `(+1,-1)`|**`4`** `(0,0)`|`3` `(0,-1)`|
|**`3: (1,1)`**|`8` `(+1,+1)`|`7` `(+1,0)`|`5` `(0,+1)`|**`4`** `(0,0)`|

Minh dò tay rồi bật cười: “Ồ ra thế! Cặp `0→1` và `2→3` cùng sang phải đều trỏ ô `3`, còn đi ngược `1→0` trỏ ô `5` (`3+5=8`) — vừa chia sẻ tịnh tiến vừa giữ rõ hướng!”

Huy vạch hai cột tách **tham số học được** với **buffer tĩnh**:
- **`nn.Parameter` (`relative_position_bias_table`):** `[(2M-1)², nH]`, khởi tạo `trunc_normal_(std=0.02)`, học theo gradient, **riêng từng head**, dùng chung mọi cửa sổ.
- **`register_buffer` (`relative_position_index`):** `int64` `[M², M²]`, tính một lần trong `__init__`, không học, dùng chung mọi head/cửa sổ và vẫn lưu mặc định trong `state_dict`.

Đoạn mã PyTorch dưới đây minh họa luồng dựng chỉ số, tra bảng và cộng bias *(chỉ minh họa sư phạm đối chiếu Microsoft/Torchvision `0.29`, không được chạy kiểm chứng, không phải benchmark phần cứng)*:

```python
import torch, torch.nn as nn

def build_relative_position_index(M: int) -> torch.Tensor:
    coords = torch.stack(torch.meshgrid(torch.arange(M), torch.arange(M), indexing="ij"))
    flat = torch.flatten(coords, 1)                                   # (2, M^2)
    rel = (flat[:, :, None] - flat[:, None, :]).permute(1, 2, 0).contiguous()
    rel[:, :, 0] += M - 1; rel[:, :, 1] += M - 1; rel[:, :, 0] *= 2 * M - 1
    return rel.sum(-1)                                                # (N, N)

class WindowBiasAttnSketch(nn.Module):
    def __init__(self, dim: int, M: int, num_heads: int) -> None:
        super().__init__()
        self.num_heads, self.scale = num_heads, (dim // num_heads) ** -0.5
        self.qkv, self.proj = nn.Linear(dim, dim * 3), nn.Linear(dim, dim)
        self.relative_position_bias_table = nn.Parameter(torch.zeros((2 * M - 1) ** 2, num_heads))
        nn.init.trunc_normal_(self.relative_position_bias_table, std=0.02)
        self.register_buffer("relative_position_index", build_relative_position_index(M))

    def forward(self, x: torch.Tensor, attn_mask: torch.Tensor | None = None) -> torch.Tensor:
        bw, n, c = x.shape                                            # (B*nW, N, C)
        q, k, v = self.qkv(x).reshape(bw, n, 3, self.num_heads, c // self.num_heads).permute(2, 0, 3, 1, 4).unbind(0)
        attn = (q * self.scale) @ k.transpose(-2, -1)                 # (B*nW, nH, N, N)
        bias = self.relative_position_bias_table[self.relative_position_index.view(-1)]
        attn = attn + bias.view(n, n, self.num_heads).permute(2, 0, 1).contiguous().unsqueeze(0)  # (1, nH, N, N)
        if attn_mask is not None:
            nw = attn_mask.shape[0]
            attn = (attn.view(bw // nw, nw, self.num_heads, n, n) + attn_mask.unsqueeze(1).unsqueeze(0)).view(bw, self.num_heads, n, n)
        return self.proj((attn.softmax(dim=-1) @ v).transpose(1, 2).reshape(bw, n, c))
```

Linh xoay laptop vào giữa bàn: “Đừng chỉ tin nhẩm tay. Tôi đã ghép kịch bản thuần Python xác định gồm **Check A–D** — dùng lại lưới `4×4×4` và trọng số đặt tay chưa huấn luyện hai hôm trước kèm bảng bias đặt tay, không ngẫu nhiên, không đụng ảnh hay dữ liệu xưởng. Mình kiểm chứng ngay.”

Mười giờ rưỡi, **Check A** hoàn tất: trên `M = 2` (`N=4, nH=2, d_h=2`) dưới hoán vị `π = [0, 2, 1, 3]` (`(0,1) ↔ (1,0)`), nhánh không bias đồng biến tuyệt đối (`output_max_abs = 0,0`, `l2 = 0,0`, `attn_max_abs = 0,0`), còn bias có hướng $\hat{B}$ phá đối xứng rõ (`output_max_abs = 0,213541281`, `l2 = 0,397798137`, `attn_max_abs = 0,593657092`; `24/24` cặp ngoài chéo bất đối xứng), trong khi bất biến tịnh tiến 2D đạt `max_diff = 0,0` trên `32 / 512 / 4.802` phép thử (`M = 2, 4, 7`). Bốn cỡ `M = 2, 4, 7, 12` có `0` vi phạm song ánh, đường chéo và tổng phản xạ:

|`M`|`N`|`B̂` `(2M-1)²`|`M⁴`|Chéo / Tổng|Nén (`Tiết kiệm`)|Đa bội tâm / kề-1 / góc (`Tỉ lệ`)|
|---:|---:|---:|---:|---|---:|---|
|`2`|`4`|`9` (`3×3`)|`16`|`4` / `8`|`1,7778×` (`43,7500%`)|`4 / 2 / 1` (`4:1`, `6,250000%`)|
|`4`|`16`|`49` (`7×7`)|`256`|`24` / `48`|`5,2245×` (`80,8594%`)|`16 / 12 / 1` (`16:1`, `0,390625%`)|
|**`7`**|**`49`**|**`169` (`13×13`)**|**`2.401`**|**`84` / `168`**|**`14,2071×` (`92,9613%`)**|**`49 / 42 / 1` (`49:1`, `0,041649%`)**|
|**`12`**|**`144`**|**`529` (`23×23`)**|**`20.736`**|**`264` / `528`**|**`39,1985×` (`97,4489%`)**|**`144 / 132 / 1` (`144:1`, `0,004823%`)**|

Huy chỉ kiểm toán Swin-T (`12` block, `{2,2,6,2}`, heads `{3,6,12,24}`, `138` block–head): “Bốn stage chỉ tốn `1.014 + 2.028 + 12.168 + 8.112 = 23.322` tham số học được — đúng **`0,082444%`** trong `28.288.354` tham số Torchvision `swin_t` (`0,080421%` của `29M`), thay vì `331.338` nếu học `M⁴` tự do! Buffer tĩnh chỉ là `28.812` số nguyên không học (`4.802 + 4.802 + 14.406 + 4.802`); lên `M = 12` tăng `3,130178×` thành `73.002` tham số (`+49.680`, `0,258064%`).”

Linh khoanh cột cuối **Check A**: “Khoan khen vội. Số cặp $(i, j)$ dùng chung ô $(\Delta y, \Delta x)$ bằng đúng $(M - |\Delta y|)(M - |\Delta x|)$ — khớp `0` sai lệch trên cả bốn cỡ `M`. Trong lan truyền ngược:”

$$\frac{\partial \mathcal{L}}{\partial \hat{B}[\Delta y, \Delta x]} = \sum_{(i, j):\  r_i - r_j = \Delta y,\  c_i - c_j = \Delta x} \frac{\partial \mathcal{L}}{\partial \operatorname{logit}_{i, j}}$$

“Ở `M = 7`, tâm `(0,0)` gom gradient từ **`49` cặp/cửa sổ**, kề 1 bước **`42` cặp**, còn mỗi góc cực đại `(±6, ±6)` chỉ nhận từ **`1` cặp duy nhất** (`0,041649%`, tỉ lệ **`49: 1`**; lên `M = 12` là **`144: 1`**, `0,004823%`). Bốn góc rìa ‘đói gradient’ và phương sai lớn hơn tâm rất nhiều — lát bàn kéo giãn bảng, chính chúng sẽ cắn ngược.”

## Chuyên hóa hướng, dịch vòng và ba bẫy im lặng

Mười một giờ mười lăm, Minh hỏi hai câu: “Bảng `B̂` riêng theo head có giúp hai head nhìn ngang–dọc khác nhau khi `Q, K` y hệt nhau không? Còn trong SW-MSA, cuộn vòng `torch.roll((-s, -s))` rồi mới tra chỉ số có làm loạn tọa độ không?”

Linh mở **Check B**. Khóa `Q, K` trùng khít trên `M = 2` (`content_logits_diff = 0,0`) và chỉ đổi bias (`±2,0` ngang/dọc), **Head 0** dồn **`0,773515194`** vào lân cận ngang (`0,014542642` dọc; tự chú ý `0,106131892`, chéo `0,105810272`), còn **Head 1** dồn **`0,777765631`** vào lân cận dọc (`0,013968512` ngang; `head0_vs_head1 max_abs = 0,772566286`, `L1 = 6,147179184`); ngược lại, dùng chung một bias làm hai head sụp về y hệt nhau (`0,0` / `0,0`).

Với SW-MSA, Huy giải thích: trong mọi tiểu vùng liên thông (`attn_mask == 0`), dịch vòng đẩy cả query lẫn key cùng một vector nên hiệu $(r_{\text{sh}}(i) - r_{\text{sh}}(j),\  c_{\text{sh}}(i) - c_{\text{sh}}(j))$ triệt tiêu độ dịch và khớp `100%` độ lệch gốc; cặp xuyên biên bị `attn_mask` khóa trước `SoftMax`. **Check B** xác nhận **`100,0%`** cặp hợp lệ trên `4×4 (M=2,s=1)`, `8×8 (M=4,s=2)` và `14×14 (M=7,s=3)` (`36/36`, `576/576`, `5.476/5.476`; `0` sai lệch) giữ nguyên độ lệch gốc, còn `100,0%` cặp xuyên biên (`28`, `448`, `4.128`) bị che. Theo thứ tự `(logits + B + attn_mask)` trước `SoftMax` trên `4×4` (`|B| ≤ 2,0`, `56` cặp che), `-inf` giữ rò rỉ **`0,0`**, `0` NaN, `row_sum_err = 1,110223e-16`; `-100,0` cho `3,731141e-43` và sai khác đầu ra `0,0`.

“Nhưng năm dòng chỉ số là ổ bẫy im lặng,” Huy hạ giọng. “Linh chạy **Check C** tiêm ba lỗi — cả ba đều `runtime_crash = false`!”

1. **Lỗi 1 — Quên `*= (2M - 1)` (va chạm băm):** Chỉ số lọt `[0, 4(M-1)]` không vượt mảng, nhưng mọi cặp cùng `Δy + Δx` đâm chung một ô. Ở `M = 2`: **`4/9 (44,4444%)`** ô chết, `7/9 (77,7778%)` độ lệch và **`14/16 (87,5%)`** cặp va chạm — ngang `(0,+1)` (ô `5`) đụng dọc `(+1,0)` (ô `7`) tại `3` (`L2 = 0,341714501`, `attn_max_abs = 0,772566286`). Ở `M = 4`: `36/49 (73,4694%)` ô chết, `254/256 (99,2188%)` cặp va chạm. Tới **`M = 7`**: **`144/169 (85,2071%)`** ô chết, `167/169 (98,8166%)` độ lệch và **`2.399/2.401 (99,9167%)`** cặp va chạm! Minh thốt lên: “Chín chín phẩy chín phần trăm cặp đâm nhau mà code chạy êm ru — thiếu unit test thì train cả tuần vẫn tưởng hội tụ!”
2. **Lỗi 2 — Quên `+= (M - 1)` (cuốn chỉ số âm):** Chỉ số âm cuốn modulo `(2M-1)²` về cuối mảng — ở `M` cố định vẫn đủ song ánh nên cực khó lộ, nhưng Check C chỉ rõ **`100,0%`** cặp (`16/16` ở `M=2`, `2.401/2.401` ở `M=7`) rơi sai ô ngữ nghĩa (`M2 L2 = 0,495547776`), kéo tâm `(0,0)` từ `84` ra `0`, ném `(0,-1)` ra `168` (nhảy `16,970563`) và `(-1,0)` ra `156` (`12,0`), gãy **`26/312 (8,3333%)`** cạnh lân cận 4-kết nối (`6/12 = 50,0%` ở `M=2`) — phá hỏng nội suy bi-cubic.
3. **Lỗi 3 — Cộng `B` *sau* `SoftMax` trên `4×4` SW-MSA:** Không lỗi shape, nhưng bảng bất đối xứng làm tổng hàng lệch **`0,85`** (`[0,6; 1,85]`), `64/128` trọng số âm (`min = -1,2`), **`56/56 (100,0%)`** cặp bị che rò tới `1,5` (`L2 = 3,889165009`); ngay cả bảng chuyên hướng tổng hàng `0,0` vẫn sinh `32/128` trọng số âm (`min = -2,0`) và `32/56` cặp rò tới `2,0` (`L2 = 6,895089504`).

Linh mở bảng **Swin v1 Table 4**, nhấn mạnh đây **chỉ là benchmark học thuật công bố** trên ImageNet-1K, COCO Cascade Mask R-CNN và ADE20K UperNet, không phải dữ liệu xưởng:

|Biến thể Swin-T *(benchmark học thuật)*|IN-1K top-1 / top-5 (%)|COCO `AP^box` / `AP^mask`|ADE20K `mIoU`|
|---|---:|---:|---:|
|`no pos.` (`QK^T/√d`)|`80,1` / `94,9`|`49,2` / `42,6`|`43,8`|
|`abs. pos.` (tuyệt đối kiểu ViT)|`80,5` / `95,2`|`49,0` / `42,4`|`43,2`|
|`abs.+rel. pos.` (gộp cả hai)|`81,3` / `95,6`|`50,2` / `43,4`|`44,0`|
|`rel. pos. w/o app.` (`SoftMax(B)V`)|`79,3` / `94,7`|`48,2` / `41,9`|`44,1`|
|**`rel. pos.` (Swin Eq. 4)**|**`81,3` / `95,6`**|**`50,5` / `43,7`**|**`46,1`**|

“Chỉ `23.322` tham số (`0,0824%`) mà `rel. pos.` vượt `no pos.` **`+1,2% / +1,3 / +1,1 / +2,3`** và vượt `abs. pos.` **`+0,8% / +1,5 / +1,3 / +2,9`**,” Linh chỉ ra. “Nghịch lý: `abs. pos.` nhích `+0,4%` phân loại nhưng **làm hại** COCO (`-0,2`) và ADE20K (`-0,6`), còn `abs.+rel. pos.` tụt `-2,1` ADE20K (`46,1 → 44,0`) — nên Swin loại hẳn tọa độ tuyệt đối. Bỏ sạch `QK^T/√d` (`rel. pos. w/o app.`) vẫn đạt `44,1` mIoU cao hơn `abs. pos.` (`43,2`), khác với phép thử ViT-B/16 5-shot ở Chương 21 (một thí nghiệm và thước đo khác, không so trực tiếp với mIoU: `0,61382` khi bỏ vị trí vs `0,64206 / 0,64001 / 0,64032` giữa 1D, 2D và tương đối).”

## Cố định `M` hay đổi `M`, méo bi-cubic và quyết định

Mười hai giờ hai mươi, Minh hỏi: “Nếu sau này ảnh cắt lớn hơn `224×224` — như `512×512` — bảng `13×13` có phải nội suy như ViT không?”

Huy tách đôi bằng **Check D**:
- **Tăng độ phân giải, *giữ cố định* `M = 7`:** Từ Stage 1 `56×56` (`64` cửa sổ trên `224²`) lên `512²` đệm `133×133` (`361` cửa sổ, gấp `5,640625×`), bảng `[169, 3]` và buffer `[49, 49]` **giữ nguyên `100%`** (`resize_required = false`, **`0/169 = 0,0%`** chưa thấy) — nạp thẳng checkpoint, chỉ đánh đổi tỉ lệ diện tích mỗi cửa sổ phủ hẹp lại.
- **Chủ động *đổi* `M` (`7 → 12` cho `384²`, `8 → 12..24`):** Nổ **lệch shape kép (`size mismatch`)** trên `relative_position_bias_table` (`169 → 529`) lẫn `relative_position_index` (`49×49 → 144×144`), buộc xóa buffer trước `strict=False` và nội suy bi-cubic 2D `F.interpolate(..., mode='bicubic', align_corners=False)`.

Linh nối **Check D** về cảnh báo `49: 1`: đổi `M = 7 → 12` tạo **`360/529 (68,0529%)`** ô chưa từng thấy lúc pretrain; đổi `M = 8 → 12, 16, 20, 24` vọt lên **`57,4669%`** (`304/529`), **`76,5869%`** (`736/961`), **`85,2071%`** (`1.296/1.521`) và **`89,8144%`** (`1.984/2.209`). Bi-cubic Keys thuần Python ($a = -0,75$, đồng nhất `0,0`, phân hoạch đơn vị `≤ 1,11e-15`, khả tách `≤ 4,44e-16`) phóng bảng tổng hợp `13×13` ($\hat{B} = 2,0\  e^{-0,5(\Delta y^2+\Delta x^2)} + 0,4\ \mathbb{I}(\Delta y=0,\Delta x=1)$) sang `23×23` kéo giãn tọa độ **`1,769231×`** (`False`) / **`1,833333×`** (`True`):
- Lân cận `1` bước (`Δ_new=+1`) lấy mẫu tại **`+0,565217`** / **`+0,545455`**, `+2` tại `+1,130435` / `+1,090909`, còn biên `+11` (`False`) chạm `+6,217391` vượt biên `+6` — kéo bốn góc đói gradient (`1/2.401` cặp) đại diện khoảng cách xa.
- Đỉnh `(0,0)` giữ `2,0`, nhưng tương phản hướng `0,40` tụt còn **`0,270962439` (`67,7406%`)** / **`0,261006762` (`65,2517%`)**, ringing `-0,012904091` / `-0,010025821` tại `(6,0)`, sai số toàn lưới **`L2 = 4,019772667`**, `max_abs = 1,169565225` tại `(0,+2)` (`False`) và **`L2 = 4,322908529`**, `max_abs = 1,222644325` (`True`); nội suy bảng **Lỗi 2** đẩy `(0,0)` lên **`2,116322605`** và `(0,-1)` lệch `0,14546862`.

Linh đối chiếu **Swin v2 Table 1** (*ngữ cảnh học thuật công bố*, chưa đi sâu kiến trúc thế hệ sau): chuyển bảng rời rạc pretrain ở `W8/I256` (`81,7%` top-1 ImageNet-1K) sang cửa sổ lớn mà **không fine-tune** rơi xuống **`79,4%`** (`W12/I384`, `-2,3`), **`77,2%`** (`W16/I512`, `-4,5`), **`73,2%`** (`W20/I640`, `-8,5`) và **`68,7%`** (`W24/I768`, **`-13,0` điểm**) — phải fine-tune mới đạt `82,7% / 83,0% / 83,2% / 83,2%`; trên ADE20K sau fine-tune vẫn tụt `45,8 → 44,5` (`W20 → W32`), mở động lực cho hàm vị trí liên tục ở thế hệ sau.

Linh khóa ranh giới: “Bốn Check đều là số học tổng hợp chưa huấn luyện, hai bảng bài báo chỉ là benchmark học thuật. Nguyên nhân gốc vẫn chưa xác định, lựa chọn mô hình để ngỏ, so sánh kiến trúc và kiểm định đóng góp chưa chạy, F-19 thiếu ảnh gốc, nhãn chuẩn, nhật ký dự đoán cùng hình học camera, và đo hộp suy luận xưởng vẫn chưa thực thi.”

Gần một giờ chiều, An vào phòng nghe tóm tắt gọn không công thức hay mã lệnh rồi hỏi thẳng:

“Chốt đúng cho phía xưởng nhé: nếu sau này đổi góc camera làm khung ảnh cắt to hơn mà giữ nguyên cỡ ô quan sát cục bộ thì cấu hình cũ vẫn chạy gọn không phải chỉnh phần vị trí? Còn muốn nới rộng cả cỡ ô quan sát để nhìn bao quát hơn trong một bước thì phải tính rủi ro sụt độ chính xác và công tinh chỉnh lại — không thể cắm vào là chạy đẹp ngay?”

“Đúng từng chữ ạ,” Huy đáp, “kèm bộ kiểm thử chặn ba lỗi lập trình im lặng.”

An ghi sổ: “Tốt — tôi có câu trả lời trung thực thay vì hứa bừa mô hình tự thích nghi mọi khung ảnh. Chưa chọn kiến trúc, chưa chạm thiết bị xưởng cho tới khi rõ trọn bộ khung đa tầng. Buổi tới còn mảnh nào?”

Tôi chỉ lại ô vuông trên bảng: “Ba buổi qua đã mở sạch ruột một khối Swin — chia cửa sổ, dịch vòng nối biên và đo khoảng cách lẫn hướng tương đối nội cửa sổ. Nhưng cả ba mới chạy trên **một độ phân giải cố định** trong một tầng. Để dựng kim tự tháp đa tỉ lệ, câu hỏi kế tiếp là: giữa hai tầng liên tiếp, mạng co nhỏ độ phân giải và mở rộng độ sâu biểu diễn thế nào để không rơi dấu vết mảnh mà vẫn giữ chi phí trong tầm kiểm soát?”

An gật đầu: “Duyệt. Buổi sau giải phẫu khớp nối giữa các tầng, vẫn giữ ngân sách từng bước.”

An rời phòng. Hộp `M×M` đã đủ vách nối biên lẫn thước đo vị trí tương đối — nhưng để bước sang kim tự tháp đa tỉ lệ, sáng mai chúng tôi phải mở khớp nối giữa hai tầng.

> **Ghi chú kiểm chứng:** **Check A–D** là thí nghiệm tổng hợp thuần Python xác định (`Python 3.15.2`), dùng đầu vào và bảng trọng số đặt tay chưa huấn luyện, không ngẫu nhiên, không phải dữ liệu dự án hay benchmark phần cứng, không đo F-19 hay chọn mô hình, và chưa triển khai gộp patch hay hàm vị trí liên tục của thế hệ sau.
