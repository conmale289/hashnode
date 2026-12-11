---
title: "Chương 22: Attention tốn ở đâu?"
datePublished: 2026-12-11T17:23:52.062Z
cuid: cmxj998lg000002o53ssrab0h
slug: ch-ng-22-attention-t-n-u

---

![Biểu đồ so sánh ma trận tương tác dày đặc của Global MSA với ma trận khối đường chéo và đường cong độ phức tạp của Window MSA](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d70dd71e-dad9-4557-9fe9-37c06e0489af.png)

*So sánh cấu trúc ma trận tương tác và đường cong tăng trưởng lý thuyết giữa Global MSA O(N²) và Window MSA O(N·M²).*

Hai giờ chiều thứ Bảy, tầng bốn yên ắng hẳn. Huy vào phòng họp kính trước tôi năm phút, đặt hai ly cà phê đá rồi mở ảnh bảng trắng hôm qua. Anh khoanh đỏ hai con số: `196` và `576`.

“Hôm qua mới đếm cổng vào,” Huy gõ bút vào số `576`. “Chị An hỏi nếu giữ camera độ phân giải cao ở cùng cỡ `P`, nhịp dây chuyền và hộp suy luận có gánh nổi không. Chưa mổ encoder thì nói gì cũng là đoán.”

Tôi vừa vẽ khung `ViT-Base` thì Minh gõ cửa thò đầu vào, tay kẹp cuốn sổ nháp bề rộng vết xước theo pixel. “Em ghé lấy cục sạc, xin nghe mười phút nhé,” Minh nói. “Nếu thu ô xuống `8×8` cho vết xước mảnh khỏi chìm, phần attention `O(N²)` có ăn sạch máy ngay từ đầu không?”

“Ngồi xuống kiểm luôn,” Huy kéo ghế. “Đừng vội tin câu cửa miệng ‘`O(N²)` luôn ăn hết máy’. Ngược lại, thấy bảng tham số hôm qua tăng êm mà tưởng tăng độ phân giải chỉ đắt thêm chút đỉnh thì cũng chết dở.”

Trước khi tính, Huy chốt hai quy ước ở mép bảng:

1. **`1 MAC = 2 FLOPs`:** một phép nhân–cộng (`MAC`) bằng đúng `2 FLOPs`; nhân ma trận `(m×k)@(k×n)` tốn `m·k·n` MACs (`2mkn` FLOPs). Gọi MACs là “FLOPs” sẽ lệch đúng `2×`.
2. **`N = hw + 1` so với `N = hw`:** ảnh `H×W×C` chia đều cho `P` tạo `hw = HW/P²` patch; chuẩn ViT thêm `CLS` nên `N = hw + 1`, còn dạng không `CLS` chỉ có `N = hw`.

“Xong hai quy ước này mới tính,” Huy mở terminal. “Mấy thứ sắp viết là kế toán đại số và script đếm phép tính, chưa phải số đo máy xưởng.”

## Phân rã phép nhân ma trận trong một khối encoder

Tôi lấy **ViT-Base** làm chuẩn đối chiếu: **`L = 12` tầng**, **`D = 768`**, **`h = 12` head** (`d_h = D/h = 64`), **MLP ẩn `3.072 = 4D`** (`r = 4`), khoảng `86M` tham số. Mỗi khối Pre-LN gồm một nhánh Multi-Head Self-Attention (`MSA`) kế thừa `Attention(Q,K,V) = softmax(QKᵀ/√d_k)V` và `W^O` của Transformer gốc, tiếp theo là MLP hai lớp kẹp GELU, chạy trên chuỗi `(N, D)` với `B = 1`.

Đi theo hình dạng tensor qua đúng một khối: đầu vào `(N, D)` sau LayerNorm được chiếu thành `Q, K, V` mỗi ma trận `(N, D)` rồi tách thành `h` head cỡ `(h, N, d_h)`; tích `QKᵀ` tạo ma trận điểm `S` cỡ `(h, N, N)`, qua scale và softmax thành trọng số `A` cùng kích thước `(h, N, N)`; phép trộn `AV` trả về `(h, N, d_h)`, ghép lại thành `(N, D)` rồi đi qua chiếu `W^O` và nối tắt thứ nhất; nhánh MLP mở rộng `(N, D) → (N, 4D) → (N, D)` qua GELU và nối tắt thứ hai. Sáu phép nhân ma trận chính phân rã như sau:

|Thành phần (`B=1`)|Shape|MACs|FLOPs|Bậc|
|---|---|---:|---:|---|
|Chiếu `Q,K,V`|`(N×D)@(D×3D)`|`3ND²`|`6ND²`|`O(N)`|
|`S = QKᵀ` (`h` head)|`h×[(N×d_h)@(d_h×N)]`|`N²D`|`2N²D`|`O(N²)`|
|`O = AV` (`h` head)|`h×[(N×N)@(N×d_h)]`|`N²D`|`2N²D`|`O(N²)`|
|Chiếu `W^O`|`(N×D)@(D×D)`|`ND²`|`2ND²`|`O(N)`|
|**Tổng MSA**|—|**`4ND²+2N²D`**|**`8ND²+4N²D`**|Hỗn hợp|
|**MLP (`D→4D→D`)**|`2×[4ND²]`|**`8ND²`**|**`16ND²`**|`O(N)`|
|**Tổng 1 khối**|—|**`12ND²+2N²D`**|**`24ND²+4N²D`**|`2ND(6D+N)`|

Bốn hệ quả đại số rút thẳng từ bảng này:

- **Khớp Swin phương trình (1):** Bỏ `CLS` (`N = hw`) và đổi `D → C`, phần MSA thành `4hwC² + 2(hw)²C` — khớp chính xác `Ω(MSA)` của Swin v1 (chú ý phương trình ấy chỉ tính MSA, chưa cộng MLP `8hwC²`, và chú thích 3 lược bỏ SoftMax).
- **Bất biến theo số head `h`:** Vì `h·d_h = D`, tổng `2·h·N²·d_h = 2N²D` không đổi khi thay `h` ở `D` cố định.
- **Trọng số encoder bất biến theo `N`, chiếu patch bất biến theo `P`:** Mỗi khối có `12D² = 7.077.888` trọng số matmul (`84.934.656` cho 12 khối, cộng bias/LN/patch/vị trí/head thành `~86M`), đứng im dù ảnh `224` hay `1024`. Chiếu patch đầu vào tốn `H·W·C·D` MACs (`115.605.504` tại `224×224×3`, dưới `0,7%` 12 khối ở `P = 16`), độc lập với `P`.
- **Thành phần phi-matmul bị lược:** Scale + SoftMax trên `h×N×N` tốn `~5hN²` phép phần tử — bằng `5/(4d_h) ≈ 1,95%` FLOPs bậc hai khi `d_h = 64`; LayerNorm, GELU, bias và nối tắt đều cỡ `O(ND)`, ít FLOP nhưng không miễn phí về băng thông bộ nhớ.

Bên ngoài câu chuyện, chúng tôi đã chạy script kế toán Python thuần xác định (stdlib thuần, không huấn luyện, không dữ liệu dự án). Ở **Check A**, bộ đếm từng MAC trong vòng lặp lồng nhau trên khối Pre-LN ViT đồ chơi đặt tay (`N = 5, D = 6, h = 2, d_h = 3, d_ff = 24`, không bias) khớp sai số `0` với công thức: `QKV = 540`, `QKᵀ = 150`, `AV = 150`, `W^O = 180` (MSA `1.020`), `MLP = 1.440`, tổng `2.460` MACs (`4.920` FLOPs). Quét `h = 1, 2, 3, 6` giữ cố định `300` MACs bậc hai, `2.460` MACs cả khối và `432` trọng số, còn số phần tử ma trận attention `h·N²` tăng tuyến tính `25 → 50 → 75 → 150`.

## Khi nào `O(N²)` mới lật bàn về tính toán?

Hai giờ rưỡi, tôi viết ba điểm cắt đại số cho `D = 768` dưới bảng: `2N²D` bằng chiếu MSA (`4ND²`) tại **`N = 2D = 1.536`** (`3.623.878.656` MACs), bằng MLP (`8ND²`) tại **`N = 4D = 3.072`** (`14.495.514.624` MACs), và bằng toàn phần tuyến tính (`12ND²`) tại **`N = 6D = 4.608`** (`32.614.907.904` MACs).

“Tận `4.608` token phần bậc hai mới bằng nửa block?” Minh nhíu mày.

Huy chiếu bảng **Check B** (số nguyên chính xác cho ViT-Base `L=12, D=768, h=12, MLP=3.072, B=1`, `1 GMAC = 10⁹ MACs`, `1 GFLOP = 2×GMAC`):

|`(H×W, P)`|`N`|`4ND²`|`2N²D`|`8ND²`|12L GMAC / GFLOP|`2N²D`/Block (MSA)|Hệ số|
|---|---:|---:|---:|---:|---:|---:|---:|
|`224, P=16` (+CLS)|`197`|`464,8M`|`59,6M`|`929,6M`|`17,45 / 34,89`|`4,10%` (`11,37%`)|`1,00×`|
|`224, P=16` (no CLS)|`196`|`462,4M`|`59,0M`|`924,8M`|`17,36 / 34,71`|`4,08%` (`11,32%`)|`0,99×`|
|`384, P=16` (+CLS)|`577`|`1,36G`|`511,4M`|`2,72G`|`55,14 / 110,29`|`11,13%` (`27,31%`)|`3,16×`|
|`512, P=16` (+CLS)|`1.025`|`2,42G`|`1,61G`|`4,84G`|`106,42 / 212,85`|`18,20%` (`40,02%`)|`6,10×`|
|`1024, P=16` (+CLS)|`4.097`|`9,67G`|`25,78G`|`19,33G`|`657,37 / 1.314,73`|`47,06%` (`72,73%`)|`37,68×`|
|`224, P=8` (+CLS)|`785`|`1,85G`|`946,5M`|`3,70G`|`78,03 / 156,06`|`14,56%` (`33,82%`)|`4,47×`|
|`384, P=8` (+CLS)|`2.305`|`5,44G`|`8,16G`|`10,88G`|`293,70 / 587,41`|`33,34%` (`60,01%`)|`16,83×`|
|`512, P=8` (+CLS)|`4.097`|`9,67G`|`25,78G`|`19,33G`|`657,37 / 1.314,73`|`47,06%` (`72,73%`)|`37,68×`|
|`1024, P=8` (+CLS)|`16.385`|`38,66G`|`412,37G`|`77,31G`|`6.340,06 / 12.680,12`|`78,05%` (`91,43%`)|`363,38×`|

Minh khựng lại ngay dòng đầu. “Khoan — ở `224×224, P=16`, phần bậc hai chỉ có **`4,10%`** thôi à? Riêng MLP đã ăn **`63,93%`**, cộng chiếu tuyến tính **`31,97%`** là gần `96%`?” Cậu bật cười, tự gạch chéo dòng giả định đầu tiên trong sổ. “Em bị hớ nặng rồi.”

“Kiểm nhẩm là thấy ngay,” tôi chỉ lên bảng. “Với `N = 197, D = 768`, chiếu MSA là `4 × 197 × 768² ≈ 464,8M`, MLP gấp đôi lên `929,6M`, còn `2 × 197² × 768` mới có `59,6M`; cộng lại ra `1,454` tỉ MAC mỗi khối, nhân mười hai tầng thành `17,45 GMAC`. Bỏ `CLS` (`N = 196`) cũng chỉ lệch `7.681.536` MACs mỗi khối (`0,53%`). Nhưng nhìn nửa dưới bảng đi.”

Huy chỉ sang nhóm `P = 8`. Vì `N` tỉ lệ nghịch với `P²` — đúng lý do bài ViT loại bỏ self-attention cấp pixel — giảm nửa `P` làm số patch nhân bốn. Ảnh `512×512, P = 8` chạm đúng `N = 4.097` và trùng hệt tải tính toán của `1024×1024, P = 16` (**`657,37 GMAC`, gấp `37,68×`**), còn `1024×1024, P = 8` vọt tới **`6.340,06 GMAC` (`363,38×`, bậc hai `78,05%`)** — trong khi trọng số 12 khối vẫn bất động ở `84.934.656`.

Minh thở hắt ra, liếc lại dòng `384×384, P = 16` (`N = 577`): “Vậy giữ `P = 16` ở `384×384` thì compute mới tăng `3,16×`, tuyến tính vẫn gần `89%`. Nghe cũng chưa quá ghê, anh Huy nhỉ?”

Huy lắc đầu ngay, cầm bút xanh tiến sang nửa phải bảng. “Chỉ nhìn MACs là dính bẫy thứ hai. Bộ nhớ ma trận attention không đợi tới `N = 4.608` mới nổ đâu.”

## Đồng hồ cắt thứ hai: Bộ nhớ ma trận attention

Huy viết công thức dung lượng cho **một** ma trận attention tường minh (eager) `A = softmax(S)` ở một tầng:

$$\text{Mem}(A) = B \cdot h \cdot N^2 \cdot b \quad (\text{bytes; } b=4 \text{ cho fp32, } b=2 \text{ cho fp16/bf16})$$

Dùng đơn vị nhị phân (`1 MiB = 2²⁰ B`, `1 GiB = 2³⁰ B`), biểu thức này lộ ra **hai khác biệt sống còn so với MACs**:

1. **Tăng tuyến tính theo số head `h`:** Giữ cố định `D`, nhân đôi `h` không đổi `2N²D` MACs nhưng **nhân đôi ngay bộ nhớ `A`**. Trong Check C tại `N = 1.025, D = 768`, đổi `h = 6 → 12 → 24` giữ nguyên `1.613.760.000` MACs bậc hai còn `A` (`1L, B=1, fp32`) nhảy gấp đôi từng nấc: **`24,05 → 48,09 → 96,19 MiB`**.
2. **Điểm cắt bộ nhớ đến sớm hơn compute tới `18×`:** Vì $\text{Mem}(A)/\text{Mem}(z) = N/d_h$ và $\text{Mem}(A)/\text{Mem}(\text{MLP}_{4D}) = N/(4d_h)$, với `d_h = 64`, `A` bằng tensor token `z` ngay tại **`N = 64`** (`196.608 B`) và vượt cả tensor ẩn `4D` của MLP ngay tại **`N = 256`** (`3.145.728 B`) — sớm gấp `18` lần mốc compute `4.608`.

Huy tách rõ hai chế độ eager: khi **suy luận** (`no_grad`/`inference_mode`), các tầng chạy tuần tự nên đỉnh bộ nhớ attention chỉ giữ `1×`–`2×` một tầng (gấp đôi nếu `S` và `A` cùng tồn tại trước khi giải phóng `S`). Còn khi **huấn luyện eager** không checkpointing hay recomputation, autograd phải giữ `A` (chưa tính mặt nạ dropout, kích hoạt tuyến tính, trọng số, gradient, optimizer) xuyên qua **cả `L = 12` tầng × batch `B`**.

Bảng **Check C** cho một ma trận `A` đơn lẻ (`h=12, L=12`):

|`(H×W, P)`|`N`|`1L,B=1` fp32 (MiB)|`1L,B=1` fp16 (MiB)|`12L,B=32` fp16 (GiB)|`12L,B=32` fp32 (GiB)|`A/z`|`A/MLP_4D`|Hệ số|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|`224, P=16`|`197`|`1,78`|`0,89`|`0,33`|`0,67`|`3,08×`|`0,77×`|`1,00×`|
|`384, P=16`|`577`|`15,24`|`7,62`|`2,86`|`5,72`|`9,02×`|`2,25×`|`8,58×`|
|`512, P=16`|`1.025`|`48,09`|`24,05`|`9,02`|`18,04`|`16,02×`|`4,00×`|`27,07×`|
|`1024, P=16`|`4.097`|`768,38`|`384,19`|`144,07`|`288,14`|`64,02×`|`16,00×`|`432,51×`|
|`224, P=8`|`785`|`28,21`|`14,10`|`5,29`|`10,58`|`12,27×`|`3,07×`|`15,88×`|
|`384, P=8`|`2.305`|`243,21`|`121,61`|`45,60`|`91,20`|`36,02×`|`9,00×`|`136,90×`|
|`512, P=8`|`4.097`|`768,38`|`384,19`|`144,07`|`288,14`|`64,02×`|`16,00×`|`432,51×`|
|`1024, P=8`|`16.385`|`12.289,50`|`6.144,75`|`2.304,28`|`4.608,56`|`256,02×`|`64,00×`|`6.917,68×`|

*(Dòng không CLS `N = 196` cho `1,76 MiB` ở `1L, B=1, fp32` và `0,33 GiB` ở `12L, B=32, fp16`.)*

Minh hạ bút. “Ở `384, P=16`, MACs mới tăng `3,16×` mà `A` đã vọt `8,58×`, gấp `2,25×` tensor MLP. Lên `512, P=8` hay `1024, P=16`, một tầng `fp32` đã `768 MiB`, train batch `32` `fp16` đội lên `144 GiB`!”

“Còn `1024, P=8` vượt `12 GiB` cho đúng một tầng ảnh đơn và `2.304 GiB` cho train `fp16`, chưa đếm phần còn lại của mô hình,” Huy đáp gọn.

## Cạm bẫy cài đặt, FlashAttention và ranh giới “MACs không phải độ trễ”

“Khoan đã,” tôi hỏi ngược lại. “Thư viện hiện đại giờ đâu bắt buộc tạo trọn ma trận `N×N` ngoài bộ nhớ chính nữa?”

“Đúng một nửa — và nửa còn lại là chỗ rất dễ sập bẫy,” Huy đáp.

Trước hết là **cạm bẫy `need_weights=True` của `torch.nn.MultiheadAttention`**. Tài liệu PyTorch 2.15 nêu rõ lớp này chỉ mở đường gọi `scaled_dot_product_attention()` (SDPA) tối ưu khi đặt tường minh **`need_weights=False`**; mặc định `need_weights=True` buộc cấp phát và trả về `attn_output_weights` cỡ `(N_batch, L, S)` hoặc `(N_batch, num_heads, L, S)` khi `average_attn_weights=False` (PyTorch dùng `N` cho batch, `L, S` cho độ dài chuỗi). Các builder `vit_b_16` đến `vit_h_14` trong Torchvision 0.29 cũng phụ thuộc phiên bản và backend, không tự bảo đảm bộ nhớ hay tốc độ trên máy đích.

Tôi ghi nhanh đoạn mã tự chứa chốt công thức kế toán cùng công tắc `need_weights=False` *(chỉ minh họa sư phạm, không phải benchmark phần cứng)*:

```python
import torch, torch.nn as nn

def vit_block_cost(N: int, D: int = 768, h: int = 12, B: int = 1, b: int = 2):
    proj, quad, mlp = 4 * N * D * D, 2 * N * N * D, 8 * N * D * D
    tot = proj + quad + mlp
    return {"macs": tot, "flops": 2 * tot, "quad_pct": 100.0 * quad / tot,
            "eager_A_mib": (B * h * N * N * b) / (1024 ** 2)}

mha = nn.MultiheadAttention(768, 12, batch_first=True)
x = torch.randn(1, 577, 768)  # B=1, N=577 (384x384, P=16 + CLS)
with torch.inference_mode():
    _, w_none = mha(x, x, x, need_weights=False)  # Mở đường gọi SDPA tối ưu
    _, w_mat = mha(x, x, x, need_weights=True, average_attn_weights=False)
```

Thứ hai là **FlashAttention** (Dao et al., NeurIPS 2022): bằng **chia khối (tiling)** từng mảnh `Q, K, V` vào **SRAM** trên chip, tính **online softmax** cuốn chiếu — chỉ giữ cực đại đang chạy và mẫu số chuẩn hóa theo từng hàng để hiệu chỉnh lại đầu ra bộ phận mỗi khi nạp thêm khối `K, V` mới — và **recomputation** ở lượt backward, thuật toán tính **exact attention** mà không ghi ma trận `N×N` ra HBM, hạ bộ nhớ HBM từ `O(N²)` xuống **`O(N)`** và giảm mạnh I/O. Trong mô hình minh họa của **Check C** (không phải phép đo GPU), một khối tile `64×64` mỗi head gồm `4.096` phần tử = **`16,0 KiB`** (`fp32`) hay **`8,0 KiB`** (`fp16`), nhỏ hơn **`4.098×`** so với `32,02 MiB` (`fp16`) của một head đầy đủ tại `N = 4.097` (chưa tính bộ đệm `Q/K/V` và thống kê online-softmax).

“Nhưng đừng hiểu nhầm,” Huy gõ vào `2N²D`. “FlashAttention là **exact attention**. Nó dọn nút thắt HBM `O(N²)`, chứ **không xóa một MAC nào trong `2N²D`**!” Ở `1024, P=8`, `6.340 GMAC` vẫn nguyên đó, và việc SDPA vào được FlashAttention hay rơi về nhánh `Math` `O(N²)` còn tùy GPU, dtype (`fp16/bf16` vs `fp32`) và mask trên thiết bị đích.

Cuối cùng, **MACs/bytes không đồng nhất với độ trễ thực tế**. Các phép phi-matmul như SoftMax (`~1,95%` FLOPs bậc hai), LayerNorm, GELU hay `permute` dễ nghẽn băng thông bộ nhớ nếu không gộp kernel. Văn liệu gốc chứng minh cả hai chiều: Vaswani et al. thấy dot-product attention nhanh và gọn bộ nhớ hơn additive attention dù độ phức tạp lý thuyết tương tự nhờ nhân ma trận BLAS tối ưu; ngược lại, Swin v1 dẫn chứng các kiến trúc sliding-window trước đó có accuracy/FLOPs hơi nhỉnh hơn ResNet nhưng truy cập bộ nhớ đắt khiến **độ trễ thực tế lớn hơn đáng kể**. Muốn biết hộp suy luận xưởng đáp ứng hay không, vẫn phải đo thật trên máy đích.

## Phiên chốt hai mươi lăm phút và bước tiếp theo

Ba giờ ba mươi lăm, Linh và An vào phòng. Tôi tóm gọn bảng trong năm phút: ảnh nhỏ `224×224` tốn chủ yếu ở MLP và phép chiếu; tăng độ phân giải hoặc giảm `P` làm bộ nhớ eager chạm trần trước compute rất xa rồi cả hai bùng theo `N²`; tiling cứu HBM `O(N²)` nhưng không xóa bậc hai về phép tính.

Minh gập sổ hỏi ngay: “Vậy nếu xưởng phải giữ độ phân giải cao soi vết xước mảnh thì global attention bất lợi rồi. Tuần tới mình chuyển sang tìm kiến trúc thay thế luôn nhé?”

Linh cầm bút đen kẻ ba cột ở mép bảng: **Nguồn tài liệu** — **Kế toán đại số tổng hợp** — **Bằng chứng dự án (chưa chạy)**.

“Khoan nhảy cóc,” Linh chặn lại. “Cậu mới chứng minh global attention đắt theo `N²` khi `N` lớn. Cậu chưa đo kích thước lỗi thật trên ảnh nguồn, chưa biết xưởng cần độ phân giải nào, chưa đo một mili-giây nào trên hộp suy luận, và chưa chứng minh kiến trúc khác ít bỏ sót hơn trên đúng đơn vị quan sát. F-19 tới giờ vẫn thiếu ảnh gốc, nhãn chuẩn, nhật ký chạy và hình học camera.” Tôi ghi thêm dưới cột ba: nguyên nhân gốc vẫn chưa xác định, lựa chọn mô hình vẫn mở, phép so sánh kiến trúc trên dữ liệu dự án vẫn chưa chạy.

Trước khi xóa bảng, tôi chỉ vào manh mối ngắn ở góc dưới, ghép từ gợi ý vùng lân cận cỡ `r` (`O(r·n·d)`) của Vaswani et al. và đối chiếu công thức độ phức tạp trong Swin v1: nếu giới hạn mỗi token chỉ tương tác trong cửa sổ cục bộ cố định `M×M`, số hạng tương tác giảm từ `2N²D` xuống **`2M²ND`** — tuyến tính theo `N`. Trong **Check D** (chỉ kiểm công thức thuần túy với `M = 7, D = 768`, giữ nguyên `4ND² + 8ND²`, bỏ qua tính chia hết biên lưới và **chưa triển khai cơ chế cửa sổ nào**), tỉ số `2M²ND / 2N²D = 49/N` giảm phần tương tác `4,0×` tại `N = 196` (tổng khối `0,969×`), `20,90×` tại `N = 1.024` (`0,827×`), và **`83,59×`** tại `N = 4.096` (`0,535×`), giữ cố định `75.264` MACs/token (`1,05%` khối). Tôi đóng khung rõ đó mới chỉ là manh mối công thức — nhóm chưa xem thông tin đi qua biên cửa sổ ra sao.

An nhìn bảng một lượt rồi mở sổ lịch, giọng dứt khoát:

“Tốt, sáng thứ Hai tôi có cơ sở báo thẳng bên xưởng rằng không thể tự ý nâng độ phân giải camera mà không trả giá nặng về phần cứng — nhưng cũng nói rõ ta chưa kết luận thiết bị hiện tại đạt hay trượt nhịp dây chuyền khi chưa đo thật. Tuần tới tôi chưa duyệt đổi kiến trúc hay mở gói tối ưu lớn. Trước khi bàn có cần thu hẹp vùng nhìn hay không, Sơn với Minh dựng một thí nghiệm nhỏ, kiểm soát chặt đầu vào trong vài ngày để kỹ sư nhìn tận mắt các mảnh ảnh đang ghép thông tin ra sao, và bản đồ đó thực sự cho biết được gì, không biết được gì.”

Huy gật đầu, ghi thêm một dòng riêng cho phần việc của anh: chuẩn bị sẵn danh mục điều kiện đo trên hộp suy luận xưởng — từ warmup, batch, kiểu dữ liệu tới đỉnh VRAM — để đến lúc cần đối chiếu phần cứng sẽ đo thẳng thay vì đoán từ số MAC.

Phiên chốt kết thúc lúc bốn giờ. Toàn bộ con số hôm nay dừng đúng ranh giới một mô hình kế toán đại số tổng hợp cho ViT-Base và khối đồ chơi đặt tay — tách bạch khỏi độ trễ, đỉnh VRAM máy xưởng, dữ liệu bề mặt hay phán quyết chọn mô hình. Tắt màn hình xong, tôi gạch đầu dòng việc thứ Hai vào sổ: dựng một thí nghiệm attention nhỏ có đầu vào cố định, khóa chặt từng kích thước tensor và kiểm chứng bản đồ attention trung thực tới đâu trước khi bước tiếp sang hướng giới hạn vùng tương tác.
