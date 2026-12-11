---
title: "Chương 23: Một thí nghiệm attention nhỏ"
datePublished: 2026-12-11T17:23:57.398Z
cuid: cmxj99coy000102lc2bi13qh7
slug: ch-ng-23-m-t-th-nghi-m-attention-nh

---

Gần hai giờ chiều thứ Hai, An nhắn vào kênh nhóm: buổi báo cáo sáng nay với phía xưởng diễn ra êm thấm, đội vận hành đồng ý chưa nâng độ phân giải camera và chưa vội đổi mô hình khi chưa đo kiểm đủ. Ở góc bàn kỹ thuật, Minh kéo bảng trắng di động lại, vẽ lưới `2×2` đánh số `p1..p4` cạnh vòng tròn `CLS`:

“Đợt trước soi bản đồ nhiệt trên CNN phải lần ngược gradient nên dễ lệch. Còn khối ViT có sẵn ma trận `A` tính thẳng ở lượt đi tới luôn,” Minh gõ bút vào `CLS`. “Em dựng khối đồ chơi bốn ô cộng `CLS` cố định, nhìn hàng `CLS` sáng ô nào là biết ngay ô nào kéo đầu ra — sạch như phim X-quang.”

Huy đi ngang cầm bình nước liền dừng lại, liếc bảng ba giây rồi đặt bình xuống. “Khoan tô màu vội. Trước khi vẽ bản đồ nào, cậu khóa đủ đường đi kích thước tensor qua khối Pre-LN đã. Với lại nếu gọi `nn.MultiheadAttention` của PyTorch để lấy trọng số, cậu có biết mặc định nó đang âm thầm lấy trung bình cộng tất cả các head trước khi trả về không?”

Minh khựng lại. “Trộn sạch các head vào một bảng à?”

“Đúng,” Huy kéo ghế ngồi xuống. “Không bật đúng cờ thì bản đồ cậu tưởng là phim X-quang đã bị ép phẳng ngay từ dòng gọi hàm — chưa kể phải tách rõ lúc soi cơ chế với lúc suy luận tối ưu.”

Tôi mở sổ theo đúng đầu việc An giao cuối tuần trước: dựng một thí nghiệm attention tối giản có đầu vào cố định, khóa chặt từng kích thước tensor và kiểm chứng bản đồ attention chứng minh được gì — và **không** chứng minh được gì.

## Khối Pre-LN ViT tối giản, hợp đồng 12 bước và bẫy trung bình hóa head

Trong Vision Transformer (Dosovitskiy et al., ICLR 2021), ảnh `x ∈ R^{H×W×C}` được cắt thành `N_p = HW/P²` patch `P×P`, chiếu tuyến tính về chiều ẩn `D` không đổi, ghép token `CLS` ở đầu và cộng `E_pos` thành `z_0 ∈ R^{N×D}` (`N = N_p + 1`). Mỗi khối encoder `l = 1…L` dùng bố cục **Pre-LN** cùng MLP hai lớp kẹp **GELU**, và đầu ra phân loại đọc từ `CLS` ở tầng cuối:

$$z'_l = \operatorname{MSA}\bigl(\operatorname{LN}(z_{l-1})\bigr) + z_{l-1}, \qquad z_l = \operatorname{MLP}\bigl(\operatorname{LN}(z'_l)\bigr) + z'_l, \qquad y = \operatorname{LN}\bigl(z_L^0\bigr)$$

Đặt $u = \operatorname{LN}(z_{l-1}) \in \mathbb{R}^{N \times D}$. Theo Phụ lục A của ViT và định nghĩa Scaled Dot-Product / Multi-Head Attention của Vaswani et al. (2017), từng head $m \in \{1,\dots,h\}$ ($d_h = D/h$) chiếu $[q_m, k_m, v_m] = u\,U_{qkv}^{(m)}$ ($U_{qkv}^{(m)} \in \mathbb{R}^{D \times 3d_h}$), tính $A_m = \operatorname{softmax}(q_m k_m^\top / \sqrt{d_h})$ (chia $\sqrt{d_h}$ ngăn bão hòa softmax), trộn $\operatorname{SA}_m(u) = A_m v_m$, rồi nối $h$ head và chiếu qua $W^O$: $\operatorname{MSA}(u) = [\operatorname{SA}_1;\dots;\operatorname{SA}_h]W^O$. Khác Transformer gốc dùng **Post-LN** ($\operatorname{LN}(x + \operatorname{Sublayer}(x))$) và **ReLU**, bố cục **Pre-LN** và **GELU** của ViT giữ đường tắt $+ z_{l-1}$ đi thẳng qua các tầng không bị ép qua `LayerNorm` trên thân chính.

Huy cùng tôi chốt **hợp đồng 12 bước kích thước tensor** cho một khối Pre-LN ViT (`B`, `N`, `D = h·d_h`, `d_ff = 4D`):

|Bước|Phép toán|Shape đầu ra|Bất biến kiểm chứng|
|---:|---|---|---|
|0–1|`z_{l-1}` → `u = LN(z_{l-1})`|`(B, N, D)`|Cố định input; chuẩn hóa độc lập theo trục `D`|
|2|Chiếu & tách head `Q, K, V`|`(B, h, N, d_h)`|`D == h * d_h`; reshape rồi hoán trục `(1, 2)`|
|3|`S = QKᵀ / √d_h`|`(B, h, N, N)`|Tích vô hướng có scale giữa từng cặp `(i, j)`|
|4|`A = softmax(S, dim=-1)`|`(B, h, N, N)`|**Row-stochastic:** `0≤A≤1`, `∑_j A[b,m,i,j]=1`; cột tự do; `A≠Aᵀ`|
|5|`H = AV`|`(B, h, N, d_h)`|`H[b,m,i] = ∑_j A[b,m,i,j] V[b,m,j]`|
|6–7|`C = Concat(H)` → `O = C W^O (+ b^O)`|`(B, N, D)`|Khớp đẳng thức phân rã cộng theo head và token `j`|
|8–9|`z'_l = O + z_{l-1}` → `u' = LN(z'_l)`|`(B, N, D)`|Đường identity `+ z_{l-1}` tách biệt với `O`|
|10–11|`M = MLP(u')` (GELU) → `z_l = M + z'_l`|`(B, N, D)`|MLP độc lập từng token; đầu ra đồng hình `(B, N, D)`|

Bước 4 cho thấy `A` luôn **ngẫu nhiên theo hàng (row-stochastic)**, nhưng tổng mỗi cột **không** buộc bằng `1` và nói chung `A ≠ Aᵀ`. Còn Bước 6–7, khi tách $W^O = [W_1^O;\dots;W_h^O]$ ($W_m^O \in \mathbb{R}^{d_h \times D}$), cho một **đẳng thức cộng chính xác**:

$$O_i = \sum_{m=1}^{h} \sum_{j=1}^{N} A_{m,i,j}\,\bigl(V_{m,j} W_m^O\bigr) + b^O$$

Huy mở tài liệu PyTorch 2.15 cho `torch.nn.MultiheadAttention`: `batch_first` mặc định `False` (`True` cho `(N_batch, L, E)`); `need_weights` mặc định `True` (giữ để trích trọng số, trái với `False` mở đường SDPA tối ưu); và **`average_attn_weights` mặc định `True`** trả về trung bình mọi head `(N_batch, L, S)` thay vì từng head `(N_batch, num_heads, L, S)` khi đặt `False`.

Tôi ghi lớp PyTorch khóa hợp đồng này *(chỉ minh họa sư phạm API PyTorch 2.15, không phải benchmark phần cứng)*:

```python
import torch, torch.nn as nn

class MinimalPreLNViTBlock(nn.Module):
    def __init__(self, dim: int = 8, num_heads: int = 2, mlp_dim: int = 32):
        super().__init__()
        self.ln1, self.ln2 = nn.LayerNorm(dim), nn.LayerNorm(dim)
        self.msa = nn.MultiheadAttention(dim, num_heads, batch_first=True)
        self.mlp = nn.Sequential(nn.Linear(dim, mlp_dim), nn.GELU(), nn.Linear(mlp_dim, dim))

    def forward(self, z: torch.Tensor):
        u = self.ln1(z)
        o, a_heads = self.msa(u, u, u, need_weights=True, average_attn_weights=False)
        _, a_avg   = self.msa(u, u, u, need_weights=True, average_attn_weights=True)
        assert a_heads.shape == (z.size(0), self.msa.num_heads, z.size(1), z.size(1))
        assert a_avg.shape == (z.size(0), z.size(1), z.size(1))
        assert torch.allclose(a_heads.sum(dim=-1), torch.ones_like(a_heads.sum(dim=-1)), atol=1e-6)
        z_prime = o + z
        return self.mlp(self.ln2(z_prime)) + z_prime, a_heads, a_avg
```

Cả Transformer gốc (Vaswani et al., 2017, Hình 3–5) lẫn ViT (Mục 4.5, Hình 7/11, Phụ lục D.7) đều cho thấy các head cùng tầng có thể phân hóa mạnh: ở các tầng thấp của ViT, có head có `attention distance` rất nhỏ (gom cục bộ như tích chập sớm) đứng cạnh head gom toàn ảnh, trước khi mở rộng dần ở tầng sâu. Trung bình hóa mọi head sẽ xóa nhòa cấu trúc này.

Bên ngoài câu chuyện, chúng tôi chạy một script Python thuần xác định (Python `3.15.2`, không randomness, đầu vào trực giao Walsh-Hadamard, trọng số đặt tay chưa huấn luyện). Trong **Check A** (`B=1, N=5 [CLS, p1..p4], D=8, h=2, d_h=4, d_ff=32, L=2`, Pre-LN `eps=1e-5`, GELU `erf`), toàn bộ 17 tensor trung gian ở hai tầng và đầu ra `y = LN(z_2[0])` (`[1, 8]`) khớp 100% shape. Sai số tổng hàng đạt `0,0` (L1) và `1,11e-16` (L2); đẳng thức phân rã cộng theo head đạt **`5,55e-17`** ở cả hai tầng. Tổng cột L1 lệch mạnh khỏi `1`: Head 0 `[0,4668; 2,4656; 1,1340; 0,4668; 0,4668]`, Head 1 `[0,4866; 0,4866; 0,4866; 0,9281; 2,6121]` (**`max_col_sum_dev = 1,6121`**, $\max|A-A^\top| = 0{,}8349$). Ở hàng `CLS` tầng 1, **Head 0** dồn **`0,9015`** vào `p1` (bốn token còn lại `0,0246`), **Head 1** dồn **`0,9179`** vào `p4` (còn lại `0,0205`), nhưng **`A_avg`** (`average_attn_weights=True`) ép phẳng xuống **`0,4610`** và **`0,4712`**, che sạch chuyên môn hóa từng head.

Minh gật gù: “Trung bình thế này hỏng thật. Vậy em soi riêng từng head. Nếu trong một head có ô chiếm bảy, tám mươi phần trăm trọng số `α`, thì ô ấy chắc chắn kéo `O_CLS` mạnh nhất rồi chứ?”

## Phản chứng chuẩn vector giá trị: trọng số cao nhất không đồng nghĩa tác động lớn nhất

Đúng lúc đó, Linh bưng ly trà đi tới, gõ ngón tay thẳng vào cụm $(V_{m,j} W_m^O)$ trên bảng trắng.

“Đợt trước soi bản đồ nhiệt trên CNN mình cũng tưởng màu nóng nhất là chỗ kéo quyết định mạnh nhất đấy Minh,” Linh nói gọn. “Cậu mới đọc nửa phép nhân thôi: cậu mới nhìn hệ số vô hướng `A_{ij}`, còn cái vector `V_j W^O` phía sau dài gấp mấy chục lần hay ngắn gần bằng không thì bản đồ trọng số có nói đâu?”

Đó là phát hiện cốt lõi của Kobayashi et al. (EMNLP 2020, *"Attention is Not Only a Weight"*): vì đầu ra attention là tổng vector $\sum_j \alpha_{ij}\,f(x_j)$ (với $f(u_j) = V_j W^O$), đóng góp thực của token $j$ mang biên độ $\alpha_{ij}\|f(u_j)\|_2$. Phân tích trên BERT cho thấy các token đặc biệt như `[CLS]` hay dấu câu thường có $\alpha_{ij}$ rất cao nhưng chuẩn $\|f(x_j)\|$ cực nhỏ — hoạt động như “van xả” (*no-op sink*) để thỏa tổng hàng softmax bằng `1` hơn là mang nội dung quyết định. Ngoài chuẩn vector, phép cộng còn chịu hiệu ứng **triệt tiêu theo hướng (signed cancellation)**: hai vector đóng góp lớn nhưng ngược dấu vẫn có thể tự triệt tiêu nhau khi cộng vào $O_i$.

Trong **Check B** (`B=1, N=5, D=4, h=1, W^O = 0,5·H_4`, trọng số đặt tay chưa huấn luyện), đẳng thức $O_{\text{CLS}} = \sum_j \alpha_{\text{CLS},j}(V_j W^O)$ khớp $\|O_{\text{CLS}}\|_2 = 0{,}8627$ ở sai số **`5,55e-17`**, nhưng thứ hạng bị **đảo mạnh**:

|Token `j`|Logit $S_{\text{CLS},j}$|Raw $\alpha_{\text{CLS},j}$|Hạng raw|$\Vert V_j W^O\Vert_2$|$\Vert \alpha_{\text{CLS},j}(V_j W^O)\Vert_2$|Hạng thực|
|---|---:|---:|---:|---:|---:|---:|
|`p2`|`+3,0000`|**`0,7344`**|**#1**|`0,0800`|`0,0588`|**#2**|
|`p4`|`+1,8000`|`0,2212`|**#2**|**`4,0000`**|**`0,8848`**|**#1** (`15,06×` `p2`)|
|`CLS`|`0,0000`|`0,0366`|#3|`0,4000`|`0,0146`|#4|
|`p3`|`-1,8000`|`0,0060`|#4|`4,0000`|`0,0242`|#3|
|`p1`|`-3,0000`|`0,0018`|#5|`0,0800`|`0,0001`|#5|

`p2` dẫn đầu tuyệt đối về raw $\alpha = \mathbf{0{,}7344}$, nhưng vì $\|V_{p2} W^O\|_2 = 0{,}0800$ nên đóng góp hiệu dụng chỉ `0,0588` và gần trực giao với $O_{\text{CLS}}$ (**$\cos = \mathbf{0{,}0679}$**). Ngược lại, `p4` chỉ đứng nhì ở raw $\alpha = \mathbf{0{,}2212}$, nhưng nhờ $\|V_{p4} W^O\|_2 = \mathbf{4{,}0000}$, đóng góp thực vọt lên **`0,8848`** (**gấp `15,06×` lần `p2`**) và kéo hướng $O_{\text{CLS}}$ gần như trùng khít (**$\cos = \mathbf{0{,}9975}$**), đảo mạnh thứ hạng từ `p2 > p4 > CLS > p3 > p1` thành `p4 > p2 > p3 > CLS > p1`.

Minh nhìn hai cột hạng đảo ngược rồi bật cười khẽ. “Thảo nào… `p2` sáng `73%` hóa ra chỉ là van xả của softmax, còn `p4` `22%` lại kéo đứt đầu ra. Y hệt hồi trước mình nhìn màu đỏ trên bản đồ nhiệt CNN rồi tự tin khoanh lỗi.” Cậu nheo mắt hỏi ngược: “Thế trọng số attention toàn là nhiễu vô nghĩa à? Mình soi làm gì?”

“Đừng nhảy sang thái cực kia,” Linh chặn ngay. “Sai số tái tạo vừa rồi là `5,55e-17` — $\alpha_{ij}$ thật sự điều khiển tỉ lệ pha trộn `V_j W^O`, không phải nhiễu rời rạc. Chỉ là đọc mình nó mà quên chuẩn vector và các chặng phía sau thì lệch hoàn toàn.”

## Dòng residual hai lớp, Attention Rollout và cuộc tranh luận “Attention is not (not) Explanation”

Ba giờ chiều, tôi vẽ thêm tầng thứ hai lên bảng. Trong khối Pre-LN thật, sau $O_i$ còn đường tắt $+ z_{l-1}$, `LayerNorm` và `MLP (GELU)`; lên tầng hai, mỗi token đã bị trộn nên không còn ánh xạ 1–1 với patch ảnh đầu vào.

Vì thế, khi vẽ bản đồ từ `CLS` về ảnh gốc (Hình 6 và Hình 14), tác giả ViT không dùng raw `A` đơn lẻ mà áp dụng **Attention Rollout** của Abnar & Zuidema (ACL 2020) — *lưu ý chi tiết tra cứu gốc: chú thích Hình 6 trong bài ViT trỏ sang Phụ lục D.7 (vốn nói về Attention Distance), còn mô tả Attention Rollout thực tế nằm ở Phụ lục D.8*. Để tính cả đường tắt identity $I$ song song với trung bình head $A_{\text{avg}}^{(l)}$, Rollout trộn `0,5 / 0,5` rồi nhân đệ quy qua các tầng (cùng đề xuất **Attention Flow** kiểu *max-flow*, cả hai đạt tương quan tốt hơn raw attention khi so với ablation và input-gradient):

$$\tilde{A}^{(l)} = 0{,}5\,A_{\text{avg}}^{(l)} + 0{,}5\,I, \qquad R^{(0)} = I, \qquad R^{(l)} = \tilde{A}^{(l)}\,R^{(l-1)}$$

Nhưng đặt cạnh khối Pre-LN ViT, Rollout vẫn mang bốn giới hạn cứng: cố định tỉ lệ `0,5 / 0,5` bất chấp tỉ số chuẩn thực $\|\operatorname{MSA}(\operatorname{LN}(z))\|/\|z\|$; lấy trung bình mọi head; mù trước `V`, `W^O`, triệt tiêu dấu, `LayerNorm` và `MLP (GELU)`; đồng thời không phụ thuộc lớp dự đoán (*class-agnostic*) và dễ bị làm phẳng khi sâu.

Điều này nối thẳng với cuộc tranh luận bình duyệt 2019–2020: Vaswani et al. (2017) vốn chỉ nói thận trọng rằng self-attention *“could yield more interpretable models”*; **Jain & Wallace (NAACL-HLT 2019 — *"Attention is not Explanation"*)** trên các tác vụ NLP (chủ yếu RNN + attention) chỉ ra tương quan yếu với gradient/leave-one-out và tồn tại phân bố đối nghịch cho dự đoán tương đương; **Serrano & Smith (ACL 2019 — *"Is Attention Interpretable?"*)** đặt trọng số về `0` trên mô hình phân loại văn bản và kết luận độ lớn attention chỉ là chỉ báo nhiễu, không an toàn tuyệt đối; còn **Wiegreffe & Pinter (EMNLP-IJCNLP 2019 — *"Attention is not not Explanation"*)** phản biện phủ định tuyệt đối bằng **4 phép kiểm chẩn đoán** (*uniform-weights*, phương sai *random seed*, *frozen-weights*, huấn luyện đối nghịch *end-to-end*), kết luận attention chỉ hữu ích khi kèm đối chứng chẩn đoán chứ không phải lời giải thích nhân quả độc lập. Linh ghi rõ lưu ý chuyển miền: các bài 2019–2020 chủ yếu kiểm thử trên NLP (RNN/BERT/GPT-2), nhưng các rào cản đại số — mù chuẩn `V W^O`, triệt tiêu dấu, đường tắt Pre-LN và phi tuyến `LN/MLP` — áp dụng trực tiếp cho ViT.

**Check C** kiểm chứng trên Pre-LN ViT 2 lớp (`N=5, D=8, h=2, d_ff=32, L=2`, sai số tổng hàng Rollout `2,22e-16` / `1,11e-16`), đối chiếu raw L1, raw L2 và Rollout với phép can thiệp xóa từng patch đầu vào ($z_0[j] \leftarrow \mathbf{0}$) đo $\Delta_j = \|y_{\text{orig}} - y_{\text{erased}}(j)\|_2$ ở **chế độ chính** (`wo_scale=1,0, mlp_amp_scale=0,65`) và **chế độ identity-residual chi phối** (`wo_scale=0,02, mlp_amp_scale=0,0`):

|Patch|Chính L1 `A_avg`|Chính L2 `A_avg`|Chính Rollout `R`|Chính Xóa $\Vert \Delta y\Vert_2$|Res-Dom L1|Res-Dom L2|Res-Dom Rollout|Res-Dom Xóa $\Vert \Delta y\Vert_2$|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|`p1`|`0,0314` (#3)|**`0,5480`** (#1)|`0,1656` (#3)|`0,3997` (#3)|`0,0314` (#3)|**`0,9608`** (#1)|**`0,2584`** (#1)|`0,4336` (#1)|
|`p2`|**`0,7636`** (#1)|`0,1030` (#4)|**`0,2620`** (#1)|`0,5712` (#2)|**`0,7636`** (#1)|`0,0008` (#4)|`0,2016` (#3)|`0,1502` (#2)|
|`p3`|`0,0314` (#4)|`0,1033` (#3)|`0,1732` (#2)|`0,2757` (#4)|`0,0314` (#4)|`0,0008` (#3)|`0,2165` (#2)|`0,0004` (#4)|
|`p4`|`0,1423` (#2)|`0,1425` (#2)|**`0,0949`** (#4)|**`3,0203`** (#1)|`0,1423` (#2)|`0,0367` (#2)|`0,0551` (#4)|`0,0580` (#3)|

*(Cột `CLS` có `R[CLS,CLS] = 0,3044` ở chế độ chính và `0,2684` ở chế độ đối chứng.)* Ở **chế độ chính**, L1 chọn `p2` (`0,7636`), L2 chọn `p1` (`0,5480`), Rollout chọn `p2` (`0,2620`) và đẩy `p4` xuống **chót #4 (`0,0949`)**, nhưng xóa token thực tế lại chứng minh **`p4` tác động mạnh nhất (`3,0203`)** — vượt xa `p2` (`0,5712`), `p1` (`0,3997`) và `p3` (`0,2757`). Còn ở **chế độ identity-residual chi phối** (`wo_scale=0,02`), L1 `A_avg` **giống hệt từng bit (`0,0`)**, L2 còn sắc hơn (`p1 = 0,9608`), nhưng tỉ số $\|O_l[\text{CLS}]\|/\|z_{l-1}[\text{CLS}]\|$ tụt xuống **`0,0195`** (L1) và **`0,0065`** (L2) (so với `0,9736` / `0,1098`), $\cos(y, \operatorname{LN}(z_0[\text{CLS}]))$ vọt lên **`0,9998`** (so với `0,3138`), và độ lệch xóa token cực đại sụp **`6,97×`** xuống **`0,4336`**.

Linh khép nắp bút: “Chốt nguyên tắc nhé. Bản đồ attention — dù tách head hay Rollout — chỉ là **công cụ chẩn đoán cơ chế**, y hệt kỷ luật bản đồ nhiệt CNN trước đây. Muốn nói tác động thực, phải đi kèm phản chứng: tách head, xem chuẩn vector, kiểm tỉ lệ residual và thử che hoặc biến đổi đầu vào.” Minh gật đầu, chép gọn bốn phép kiểm vào sổ.

## Đầu ra đơn tỉ lệ cố định của ViT, ranh giới dự án và câu hỏi từ xưởng

Ba giờ bốn mươi, Huy mở **Check D** — kiểm toán shape qua cả 12 tầng `ViT-Base` (`L=12, D=768, h=12, d_h=64, d_ff=3.072, P=16`, không triển khai cơ chế cửa sổ nào): tại **`224×224, P=16`**, mọi tầng `l = 1…12` đều giữ cứng `[1, 197, 768]` (`14×14` patch + `CLS`, bản đồ 2D bỏ `CLS` `[1, 768, 14, 14]`, tỉ lệ duy nhất `1/16`); tại **`384×384, P=16`**, cả 12 tầng đều giữ cứng `[1, 577, 768]` (`24×24`, bản đồ 2D `[1, 768, 24, 24]`, vẫn `1/16`) với `D = 768` bất biến.

“Sạch đến mức hơi đáng ngại cho ảnh xưởng,” Huy gõ vào số `1/16`. “ViT từ đầu tới cuối chỉ chạy trên một lưới đơn tỉ lệ, không tạo kim tự tháp nhiều độ phân giải như CNN.”

Linh khóa ranh giới dự án lên bảng: toàn bộ phép kiểm chiều nay dùng đầu vào tổng hợp đặt tay và trọng số chưa huấn luyện — không dùng ảnh xưởng, không đo độ chính xác hay tỉ lệ bỏ sót, không đo hộp suy luận xưởng và không động tới F-19 (vẫn thiếu ảnh gốc, nhãn chuẩn, nhật ký dự đoán và hình học camera). Nguyên nhân gốc vẫn chưa xác định, lựa chọn mô hình vẫn để ngỏ, và phép so sánh kiến trúc trên dữ liệu dự án vẫn chưa chạy.

Ba giờ bốn lăm, An ghé nghe chốt ngắn cuối chiều, xác nhận thí nghiệm gọn trong ngân sách rồi chuyển câu hỏi bên xưởng nêu lúc sáng:

“Lỗi bề mặt trên dây chuyền không cùng một cỡ — có lỗi là vết xước rất mảnh, có lỗi loang cả mảng rộng. Nếu giai đoạn sau xưởng muốn khoanh đúng vị trí vết lỗi cho công nhân kiểm lại thay vì chỉ báo đạt hay lỗi cả ảnh, thì kiểu mô hình các cậu đang mổ xẻ hôm nay có xử lý được nhiều cỡ lỗi cùng lúc mà không đội chi phí lên quá mạnh không?”

Tôi nối câu hỏi của An với phần đặt vấn đề mở đầu trong văn liệu Transformer thị giác phân cấp (Liu et al., ICCV 2021): khác với từ ngữ đồng nhất kích thước, thực thể thị giác biến thiên tỉ lệ rất mạnh trên độ phân giải cao. ViT thuần vừa gánh chi phí attention toàn cục bậc hai, vừa chỉ xuất bản đồ đơn tỉ lệ thô cố định (`1/16`), nên kém thuận lợi khi gắn vào khung phát hiện hay phân đoạn đa tỉ lệ như FPN hoặc U-Net.

“Giữ ViT thuần thì vướng cả hai vế đó, chị An ạ,” tôi đáp. “Nhưng có một hướng Transformer thị giác xây bản đồ đặc trưng phân cấp nhiều tỉ lệ và thu hẹp tương tác attention về từng cửa sổ cục bộ để giữ chi phí trong tầm kiểm soát.”

An gật đầu: “Vậy chưa vội chọn model hay thử trên dữ liệu xưởng. Buổi tới các cậu mổ xẻ viên gạch đầu tiên của hướng đó xem nó chia khung ảnh và giữ vị trí ra sao, rồi báo lại phần đánh đổi.”

Nắng chiều đã ngả vàng ngoài kính tầng bốn. Trên bảng trắng, hình bốn ô `p1..p4` của Minh đứng cạnh bảng đảo thứ hạng và con số `1/16` khoanh đỏ. Thí nghiệm nhỏ hôm nay không chọn kiến trúc nào — nhưng đã gỡ xong ảo tưởng coi bản đồ attention là phim X-quang độc lập, và đặt đúng câu hỏi cho buổi kế tiếp: làm sao chia ảnh vào cửa sổ cục bộ đầu tiên cho một Transformer nhiều tỉ lệ mà không đánh mất cấu trúc không gian.
