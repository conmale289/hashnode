---
title: "Chương 25: Dịch cửa sổ, che phần thừa"
datePublished: 2026-12-11T23:09:11.939Z
cuid: cmxjllc4y000002mlekbi62co
slug: ch-ng-25-d-ch-c-a-s-che-ph-n-th-a

---

![Sơ đồ ba bước của Shifted Window gồm phân vùng dịch cửa sổ, dịch vòng cyclic shift và ma trận Attention Mask](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/380e2167-73bd-4268-ae6d-64a624cedf78.png)

*Cơ chế dịch cửa sổ SW-MSA bằng Cyclic Shift kết hợp ma trận Attention Mask chặn tương tác sai vùng.*

Chín giờ rưỡi sáng thứ Tư, bảng trắng vẫn còn lưới `2×2` cửa sổ với vạch đỏ Minh vẽ cắt ngang vách hai ô trưa qua, con số `0,0` đóng khung đậm và ba cái khóa Huy ghi ở góc phải: phá bức tường giữa các cửa sổ mà **không** dùng cửa sổ trượt phân tán bộ nhớ, **không** quay lại attention toàn cục bậc hai, và **không** sinh cửa sổ lẻ kích cỡ lôm côm làm vỡ phép tính theo lô.

Minh đặt ly trà đá xuống, cầm bút xanh vẽ bộ đường nét đứt dịch phải–dưới nửa cửa sổ đè lên lưới cũ:

“Gọn mà anh Sơn! Khối đầu chia thẳng, khối sau dịch đường kẻ nửa cửa sổ — vạch đỏ nằm gọn giữa ô mới ngay! Mấy mảnh sát cạnh với góc thì đệm `0` lên `M×M` rồi che ô đệm đi, gom một batch là xong!”

Huy gõ đầu bút vào nét xanh:

“Đếm ô đi Minh. Lưới `2×2 = 4` cửa sổ dịch nửa ô thành `3×3 = 9` — phình **`2,25×`** (`+125%`), trong đó **`55,56%`** là token đệm rác! Stage 3 Swin-T (`14×14, M = 7`) cũng đúng `2×2` cửa sổ, chạy `6` khối ở bản nhỏ và `18` khối ở bản lớn. Mới bước đầu đã đụng khóa thứ ba rồi.”

Ngòi bút xanh dừng lại, mở đúng đề bài buổi sáng: vừa kéo vách cũ vào giữa ô mới, vừa giữ nguyên số lượng và kích cỡ lô cửa sổ.

## Cặp luân phiên W-MSA/SW-MSA và bẫy phình cửa sổ

Trong Swin Transformer v1 (Liu et al., ICCV 2021), lời giải nằm ở **cặp khối liên tiếp** luân phiên cấu hình chia cửa sổ. Khối chẵn `l` chạy **W-MSA** chia đều từ `(0, 0)`; khối lẻ `l + 1` chạy **SW-MSA** (*Shifted Window MSA*) dịch đường chia đi $(s_H, s_W) = (\lfloor M/2 \rfloor, \lfloor M/2 \rfloor)$ (`s = 3` với `M = 7`, `s = 2` với `M = 4`, `s = 1` với `M = 2`) theo **Eq. (3)**:

$$\hat{z}^{l} = \operatorname{W-MSA}\bigl(\operatorname{LN}(z^{l-1})\bigr) + z^{l-1}, \qquad z^{l} = \operatorname{MLP}\bigl(\operatorname{LN}(\hat{z}^{l})\bigr) + \hat{z}^{l}$$

$$\hat{z}^{l+1} = \operatorname{SW-MSA}\bigl(\operatorname{LN}(z^{l})\bigr) + z^{l}, \qquad z^{l+1} = \operatorname{MLP}\bigl(\operatorname{LN}(\hat{z}^{l+1})\bigr) + \hat{z}^{l+1}$$

Vì luân phiên từng cặp, mọi độ sâu stage trong họ Swin v1 đều chẵn — `{2, 2, 6, 2}` ở Swin-T và `{2, 2, 18, 2}` ở Swin-S/B/L. Với `1 ≤ s ≤ M - 1`, mọi đường biên cũ rơi lọt vào ruột cửa sổ dịch mới; chọn `s = ⌊M/2⌋` đặt biên cũ vào giữa (hoặc lệch ít nhất khi `M = 7` lẻ: `M - s = 4` ô bên trái/trên và `s = 3` ô bên phải/dưới).

Tuy nhiên, cắt trực tiếp lưới dịch (*naive shifted partition*) đẩy số cửa sổ từ $\lceil h/M \rceil \times \lceil w/M \rceil$ lên $(\lceil h/M \rceil + 1) \times (\lceil w/M \rceil + 1)$ với tối đa **6 kích thước khác nhau (tính theo số token mỗi cửa sổ)** khi `M` lẻ (3 khi `M` chẵn): lõi `M×M`, bốn dải biên `M×s, M×(M-s), s×M, (M-s)×M` và bốn góc. Đệm `0` mọi mảnh nhỏ lên `M×M` gây lãng phí nặng khi lưới thu nhỏ. **Check A** kiểm toán độ phình trên 7 cấu hình lưới tổng hợp:

|Cấu hình `(H×W)`|`(M,s)`|Cửa sổ đều|Dịch ngây thơ|Phình (`+%`)|Token thực vs đệm|Rác padding|
|---|---|---:|---:|---:|---:|---:|
|Toy `4×4`|`(2,1)`|`4`|`9`|**`2,2500×`** (`+125%`)|`16` vs `36`|`20` (**`55,56%`**)|
|Bài báo `8×8`|`(4,2)`|`4`|`9`|**`2,2500×`** (`+125%`)|`64` vs `144`|`80` (**`55,56%`**)|
|Stage 1 `56×56`|`(7,3)`|`64`|`81`|**`1,2656×`** (`+26,56%`)|`3.136` vs `3.969`|`833` (**`20,99%`**)|
|Stage 2 `28×28`|`(7,3)`|`16`|`25`|**`1,5625×`** (`+56,25%`)|`784` vs `1.225`|`441` (**`36,00%`**)|
|Stage 3 `14×14`|`(7,3)`|`4`|`9`|**`2,2500×`** (`+125%`)|`196` vs `441`|`245` (**`55,56%`**)|
|`512×512` đệm `133×133`|`(7,3)`|`361`|`400`|**`1,1080×`** (`+10,80%`)|`17.689` vs `19.600`|`1.911` (**`9,75%`**)|
|Stage 4 không khóa `7×7`|`(7,3)`|`1`|`4`|**`4,0000×`** (`+300%`)|`49` vs `196`|`147` (**`75,00%`**)|

Đối chiếu **ngữ cảnh benchmark học thuật công bố trên GPU V100** của Swin v1 Table 4–5 (**không** phải số đo hộp suy luận xưởng): `shifted window (cyclic)` đạt **`755 / 437 / 278 FPS`** trên Swin-T/S/B (`S1–S4`: `3,0 / 1,9 / 1,3 / 1,0 ms`), nhanh hơn **`+12,69%` (~`13%`) / `+17,79%` (~`18%`) / `+17,80%` (~`18%`)** so với `shifted window (padding)` (`670 / 371 / 236 FPS`, `S1–S4`: `3,3 / 2,3 / 1,9 / 2,2 ms`) — Swin-S/B lợi nhiều hơn do có `18` block ở Stage 3 (còn `S4 = 2,2 ms` phản ánh mức phình `1 → 4` nếu ép dịch lưới `7×7`). So với `w/o shifting` (`770 / 444 / 280 FPS`), bản cyclic chỉ chậm hơn `0,71%–1,95%` trên V100 để đổi lấy `+1,1%` ImageNet top-1, `+2,8` COCO box AP, `+2,2` COCO mask AP và `+2,8` ADE20K mIoU.

Minh gãi đầu nhận thua: “Bỏ phương án đệm biên. Vậy làm sao vừa dịch vách vào giữa vết xước vừa giữ tròn `n_H × n_W` cửa sổ đều?”

## Dịch vòng, bản đồ 9 vùng và định lý đẳng cấu

Mười giờ sáng, tôi vẽ sơ đồ ba mảng **`A, B, C`** (Hình 4 Swin v1) lên bảng. Thay vì mở rộng lưới rồi đệm `0`, Swin **cuộn vòng bản đồ đặc trưng sang góc trên-trái đi `(-s, -s)`** bằng `torch.roll(x, shifts=(-s, -s), dims=(1, 2))`. Ô `(r_sh, c_sh)` sau dịch nhận token từ tọa độ gốc:

$$(r_{\text{orig}},\; c_{\text{orig}}) = \bigl((r_{\text{sh}} + s) \bmod H,\;\; (c_{\text{sh}} + s) \bmod W\bigr)$$

Góc trên-trái **`A`** (`r < s, c < s`) cuộn xuống góc dưới-phải; dải trái **`B`** (`r ≥ s, c < s`) cuộn sang cạnh phải; dải trên **`C`** (`r < s, c ≥ s`) cuộn xuống cạnh dưới. Chạy `window_partition` 6 chiều lên lưới đã cuộn thu ngay **đúng `n_win = n_H·n_W` cửa sổ đều `M×M`** cỡ `(B·n_win, M², C)`.

Minh reo lên: “Đẹp quá! Cuộn xong vẫn tròn `4` cửa sổ `2×2`, cứ đưa thẳng vào W-MSA như hôm qua là xong!”

Huy chặn ngay: “Nhìn `W3` kìa Minh — cậu vừa nhét cả bốn góc xa nhất của ảnh vào chung một hộp! Không dựng vách ngăn thì mép trên trộn mép dưới, mép trái trộn mép phải. Còn quên cuộn ngược `(+s, +s)` trước `+ z^l`, shape `(B, H, W, C)` vẫn khớp im re nhưng `100%` tọa độ lệch pha!”

Vì vậy, đường ống chuẩn của **SW-MSA** (Microsoft và Torchvision) đi đủ **năm bước**:
1. **Dịch vòng thuận:** `shifted_x = torch.roll(x, shifts=(-s, -s), dims=(1, 2))` trên `NHWC` `(B, H, W, C)`.
2. **Chia cửa sổ đều:** `window_partition(shifted_x, M)` → `(B·n_win, M², C)`.
3. **Mặt nạ 9 vùng:** gán nhãn `0..8` vào `img_mask` `(1, H, W, 1)` theo ba lát cắt dưới-phải `(slice(0,-M), slice(-M,-s), slice(-s,None))`; chia thành `mask_windows` `(n_win, M²)`, lấy hiệu từng cặp `mask_windows.unsqueeze(1) - mask_windows.unsqueeze(2)` → `attn_mask` `(n_win, M², M²)` điền **`0,0`** (cùng vùng) và **`-100,0`** (hoặc `-inf`, khác vùng).
4. **Cộng mask TRƯỚC `softmax`:** tách `(B·n_win, h, M², M²)` thành `(B, n_win, h, M², M²)`, cộng broadcast `attn_mask` `(1, n_win, 1, M², M²)` vào $QK^\top/\sqrt{d_h}$ rồi gọi `softmax` (nhân `0/1` sau softmax làm tổng hàng `< 1`, phá chuẩn hóa).
5. **Ghép cửa sổ và dịch ngược:** `window_reverse` rồi `torch.roll(..., shifts=(+s, +s), dims=(1, 2))` khôi phục tọa độ gốc **trước** cắt đệm và cộng `+ z^l`.

Từ đây có **Định lý Đẳng cấu**: trên lưới chia hết `H = n_H M, W = n_W M` (`n_H, n_W ≥ 2`, `0 < s < M`), `n_H n_W` cửa sổ gồm `(n_H-1)(n_W-1)` cửa sổ lõi vùng `0` (không mask), `n_H-1` cửa sổ biên phải `{1,2}` (`2` tiểu vùng), `n_W-1` cửa sổ biên dưới `{3,6}` (`2` tiểu vùng), và `1` cửa sổ góc `{4,5,7,8}` (`4` tiểu vùng). Cộng số tiểu vùng độc lập trên `n_H + n_W - 1` cửa sổ có mask và phần lõi:

$$(n_H - 1)(n_W - 1)\cdot 1 + (n_H - 1)\cdot 2 + (n_W - 1)\cdot 2 + 1\cdot 4 = (n_H + 1)(n_W + 1)$$

Vậy với `-inf` (và xấp xỉ độ chính xác máy với `-100,0` ở logit thường), **SW-MSA dịch vòng + mặt nạ 9 vùng đẳng cấu 100% với chạy riêng `(n_H+1)(n_W+1)` tiểu vùng kích cỡ khác nhau** mà không thêm cửa sổ đệm nào.

Soi trên lưới `4×4 (M = 2, s = 1)`: `img_mask` có hàng `0–1 = [0,0,1,2]`, hàng `2 = [3,3,4,5]`, hàng `3 = [6,6,7,8]`:

|Cửa sổ|Vùng|Tọa độ gốc `(r, c)`|Hợp lệ / Che|Vai trò mặt nạ|
|---|---|---|---|---|
|**`W0`**|`[0,0,0,0]`|`(1,1),(1,2),(2,1),(2,2)`|`16/16` (`0`)|Ôm giao điểm chữ thập 4 cửa sổ cũ — nối `(1,1)` với `(1,2),(2,1),(2,2)`|
|**`W1`**|`[1,2,1,2]`|`(1,3),(1,0),(2,3),(2,0)`|`8/16` (`8`)|Nối dọc từng mép phải/trái; chặn `c=3` trộn `c=0`|
|**`W2`**|`[3,3,6,6]`|`(3,1),(3,2),(0,1),(0,2)`|`8/16` (`8`)|Nối ngang từng mép dưới/trên; chặn `r=3` trộn `r=0`|
|**`W3`**|`[4,5,7,8]`|`(3,3),(3,0),(0,3),(0,0)`|`4/16` (`12`)|Chỉ giữ đường chéo `0,0`, chặn `75%` cặp giữa 4 góc|

Tổng `4×4` có **`36/64` (`56,25%`)** cặp hợp lệ và **`28/64` (`43,75%`)** bị che (y hệt `8×8`: `576/1.024 = 56,25%`). Khi `M = 7, s = 3` lẻ, các mảnh biên **bất đối xứng** (`M - s = 4` vs `s = 3`): trên Stage 3 `14×14`, 9 vùng chứa `49, 28, 21, 28, 16, 12, 21, 12, 9` token — dải biên ghép `28/21` (`1.225` hợp lệ / `1.176` che = `48,98%`), góc ghép `16/12/12/9` (`625` / `1.776` = `73,97%`), tổng **`5.476/9.604` (`57,02%`)** hợp lệ và `42,98%` bị che; lên Stage 2 `28×28` đạt `77,01%` (`29.584/38.416`) và Stage 1 `56×56` đạt `88,13%` (`135.424/153.664`).

Đoạn mã PyTorch sau tóm tắt cơ chế trên *(chỉ minh họa sư phạm đối chiếu Microsoft và Torchvision `0.29`, không được chạy kiểm chứng và không phải benchmark phần cứng)*:

```python
import torch

def build_sw_mask(H: int, W: int, M: int, s: int, device=None) -> torch.Tensor:
    img_mask = torch.zeros((1, H, W, 1), device=device)
    slices = (slice(0, -M), slice(-M, -s), slice(-s, None))
    cnt = 0
    for hs in slices:
        for ws in slices:
            img_mask[:, hs, ws, :] = cnt; cnt += 1
    mw = window_partition(img_mask, M).view(-1, M * M)        # (n_win, M^2)
    mask = mw.unsqueeze(1) - mw.unsqueeze(2)                  # (n_win, M^2, M^2)
    return mask.masked_fill(mask != 0, -100.0).masked_fill(mask == 0, 0.0)

def sw_msa_step(x: torch.Tensor, M: int, s: int, qkv_attn_fn, attn_mask=None):
    # x: (B, H, W, C) đã chia hết M; khóa s = 0 khi kích thước <= M
    B, H, W, C = x.shape
    shifted = torch.roll(x, shifts=(-s, -s), dims=(1, 2)) if s > 0 else x
    attn_win = qkv_attn_fn(window_partition(shifted, M), attn_mask=attn_mask)
    out = window_reverse(attn_win, M, H, W)
    return torch.roll(out, shifts=(s, s), dims=(1, 2)) if s > 0 else out
```

Huy chỉ ra khác biệt thực tế giữa hai thư viện: Microsoft tính tĩnh `attn_mask` trong `__init__` vào `register_buffer` (cho kích thước cố định), còn Torchvision `0.29` đệm động phải–dưới `(pad_H, pad_W)`, dựng mask động, chạy reverse roll rồi cắt `x[:, :H, :W, :].contiguous()`.

Phần hai của **Check A** đối chứng trực tiếp trên `(1, 4, 4, 4), M = 2, s = 1, h = 2, d_h = 2`: **Nhánh 1** chạy tường minh `9` cửa sổ con biến thiên kích thước (`1×1, 1×2, 2×1, 2×2`), **Nhánh 2** chạy `4` cửa sổ lô `2×2` (`roll(-1,-1)` + `attn_mask` + `roll(+1,+1)`). Sai số tổng hàng softmax là `1,11e-16`, còn sai khác cực đại giữa hai nhánh — cả tiểu lớp SW-MSA lẫn trọn khối Pre-LN + GELU MLP, dưới cả `-inf` và `-100,0` — bằng đúng **`0,0`**.

Minh bật cười: “Không có phép màu nào — vẫn tính đúng `9` tiểu vùng, chỉ là gói khéo vào `4` hộp vuông đều rồi dựng vách `-100` bằng mặt nạ!”

## Phá bức tường 0,0, ba lỗi im lặng và khóa biên

Mười một giờ, Linh tới bàn kiểm chứng vết xước đỏ hôm qua trên đúng lưới `(1, 4, 4, 4)`, bộ trọng số 2 lớp đặt tay (`M = 2, s = 1, h = 2, d_h = 2, d_ff = 16, eps = 1e-5`) và nhiễu loạn đan dấu **`[+5, -5, +5, -5]`** tại `(1, 1)` (tránh bất biến tịnh tiến hằng số Pre-LN).

**Check B** đối chứng trực tiếp:
- **`(W-MSA, W-MSA)`** lặp nguyên bức tường hôm qua: `(1,1) = 10,342615`, `(1,0) = 0,443139`, còn **`(1,2) = (2,1) = (2,2) = 0,0`** (`4/16` ô).
- **`(W-MSA, SW-MSA)`** (`-inf` và `-100,0` lệch `0,0`) phá sạch vách ngăn: ngang **`(1,2) = 0,083036`**, dọc **`(2,1) = 0,021931`**, chéo bốn góc **`(2,2) = 0,054766`**, phủ đúng **`9/16` (`56,25%`)** ô vùng 2-hop `(0..2, 0..2)` (thêm `(0,2) = 0,097927`, `(2,0) = 0,033251`), còn cả **`7/16`** ô ngoài tầm giữ **`0,0` tuyệt đối**.
- Kiểm chứng góc cuộn vòng trên 1 lớp `SW-MSA` đơn lẻ theo yêu cầu của Linh: nhiễu `(0, 0)` (vùng `8` của `W3`, tự dịch `10,189373`) giữ góc đối diện `(3, 3)` (vùng `4` chung hộp `W3`) và `15` ô còn lại bằng **`0,0`** dưới cả `-inf` lẫn `-100,0`.

Ở **Check D**, một cặp `(W-MSA, SW-MSA)` thống nhất **`100%`** biên ngang (`4/4, 8/8, 14/14, 392/392`), **`100%`** biên dọc và **`100%`** giao điểm 4 góc trong cửa sổ lõi không mask (`1/1, 1/1, 1/1, 49/49`) trên `4×4..56×56`, mở vùng tiếp cận 2 bước từ `M²` lên **`9/16`** (`4×4`), **`36/64`** (`8×8`), **`100–121/196`** (TB `110,25`, `14×14`) và **`100–196/3.136`** (TB `172,27`, `56×56`).

Huy chuyển ngay sang **Check C** trên `(1, 4, 4, 4), M = 2, s = 1`: “Phải đo xem ba lỗi lập trình hay gặp nhất phá code im lặng cỡ nào.”

1. **Lỗi 1 — Quên `attn_mask`:** mở trái phép **`28/64` (`43,75%`)** cặp (`[0, 8, 8, 12]`, riêng `W3` **`75,0%`**); nhiễu `(0,0)` rò **`0,045184`** sang góc đối diện `(3,3)` (thêm `0,022259` sang `(3,0)` và `0,054139` sang `(0,3)`), sai số L2 toàn lưới **`3,088552`**.
2. **Lỗi 2 — Quên reverse roll `(+1, +1)` trước `+ z^l`:** giữ nguyên shape **`[1, 4, 4, 4]`** không lỗi runtime nhưng lệch pha **`16/16` (`100,0%`)** tọa độ (`(0,0)` cộng nhầm vào `(1,1)`), sai số L2 **`4,993750`** (`max_abs_err = 1,294335`).
3. **Lỗi 3 — Đảo dấu dịch thuận `(+1, +1)` với lát cắt dưới-phải:** vừa mở trái phép **`20` cặp** (`12` ở `W0` không mask, rò `0,045184` từ `(0,0) → (3,3)`), vừa khóa oan **`20` cặp hợp lệ** (`12` ở `W3`, đưa `(1,1) → (1,2)` về **`0,0`**).

Linh nhìn dòng `-100.0` trong mã tham chiếu rồi hỏi: “Microsoft và Torchvision đều dùng **`-100,0`** thay vì **`-inf`**. Nếu một đầu attention bùng nổ logit thì mặt nạ đó thủng ở ngưỡng nào?”

Ở dải logit thường, `-100,0` an toàn cho FP16 vì $e^{-100} \approx 3,72 \times 10^{-44}$ tròn về `0,0` mà tránh rủi ro `0 · (-inf)`. Nhưng xét hai khóa có chênh lệch logit $\Delta = s_{\text{masked}} - s_{\text{valid}}$, rò rỉ tuân theo $w_{\text{leak}}(\Delta) = \frac{1}{1 + e^{100 - \Delta}}$ — **Check C** đo trực tiếp:

|Chênh lệch logit `Δ`|`0`|`20`|`80`|`90`|`95`|`100`|
|---|---:|---:|---:|---:|---:|---:|
|`w_leak` với `-100,0`|`3,72e-44`|`1,80e-35`|`2,06e-09`|`4,54e-05`|`6,69e-03`|`0,50`|
|`w_leak` với `-inf` (`NaN = Không`)|`0,0`|`0,0`|`0,0`|`0,0`|`0,0`|`0,0`|

Khi `Δ = 95..100`, `-100,0` rò từ `0,67%` lên `50%`, còn `-inf` giữ **`0,0`** mà không bao giờ sinh `NaN` vì đường chéo chính luôn thỏa `attn_mask[w, i, i] == 0,0` — mọi hàng đều còn ít nhất `1` khóa mở (tối thiểu `1, 4, 9, 9, 9` khóa từ `4×4` tới `56×56`).

Cuối cùng, **Check D** chốt khóa biên **Stage 4 (`7×7, M = 7`)**: lưới chỉ còn `1` cửa sổ toàn cục; cố để `s = 3` qua `img_mask` 9 vùng sẽ cắt nát nó thành 4 mảnh giả `{4:16, 5:12, 7:12, 8:9}` và **chặt oan `1.776/2.401` (`73,97%`)** cặp hợp lệ (chỉ giữ `625/2.401 = 26,03%`). Microsoft chặn bằng `min(H, W) <= M ⇒ shift_size = 0` giữ trọn `100%`; Torchvision `0.29` còn sao chép `shift_size.copy()` rồi khóa **độc lập từng trục** (`window_size[i] >= pad_dim`), nên trên lưới chữ nhật `7×14`, Torchvision đặt `[0, 3]` giữ `3.626/4.802` cặp hợp lệ so với `[0, 0]` của Microsoft — nhưng Huy nhắc thêm rằng trên ảnh không chia hết, mặt nạ 9 vùng của Torchvision không tách riêng các ô đệm `0` phải–dưới khỏi các ô thật kề cạnh trong cùng tiểu vùng biên trước lúc cắt ngược.

Huy gập sổ, hiếm khi gật đầu dứt khoát thế: “Tới đây ba cái khóa hôm qua mới thực sự qua bài — biết cả phép toán lẫn đủ bẫy im lặng để viết kiểm thử chặn trước.”

## Ranh giới kiểm chứng, câu hỏi trong cửa sổ và bước tiếp theo

Mười hai giờ bốn lăm, tôi cùng Linh ghi ranh giới **Check A–D**: kịch bản thuần Python xác định trên `Python 3.15.2`, lưới tổng hợp và trọng số đặt tay chưa huấn luyện, không randomness, không phải dữ liệu dự án hay benchmark phần cứng, cố ý chưa cài bias vị trí tương đối hay gộp patch.

Linh khóa trạng thái dự án: số liệu V100 chỉ là ngữ cảnh học thuật; nguyên nhân gốc vẫn chưa xác định, lựa chọn mô hình để ngỏ, so sánh kiến trúc và kiểm định đóng góp chưa chạy, F-19 thiếu ảnh gốc, nhãn chuẩn, nhật ký dự đoán cùng hình học camera, còn đo hộp suy luận xưởng vẫn chưa thực thi.

Nhưng khi rà lại đầu ra `W0`, tôi khựng lại, chỉ bốn ô chung một hộp:

“Khoan đã… Ba khóa nối biên giữa các cửa sổ xong rồi. Nhưng nhìn *bên trong* một cửa sổ `M×M` xem: $QK^\top/\sqrt{d_h}$ chỉ so nội dung từng cặp token. Nếu tráo chỗ hai token trong cùng cửa sổ `7×7`, biểu thức đó **bất biến theo hoán vị**, mà Swin lại không gắn mã hóa vị trí tuyệt đối như ViT. Hai token chung ô làm sao biết đứa nào bên trái, bên phải, sát vách hay chéo góc theo độ lệch $(\Delta y, \Delta x)$?”

An bước vào đúng lúc đó. Tôi tóm tắt gọn kết quả mà không nhắc công thức hay mã lệnh. Cô nhìn vạch đỏ trên bảng rồi nhìn sang Huy:

“Tôi nắm hai điểm nghiệp vụ rồi: nhóm đã rõ cách khâu liền đường nối giữa các ô để vết lỗi vắt biên không bị cô lập mà vẫn giữ lô tính toán gọn đều; đồng thời thấy rõ rủi ro vận hành nếu sơ sẩy bước trả ngược tọa độ thì hệ thống không báo sập mà âm thầm lệch vị trí lỗi — rất đáng khóa vào danh sách kiểm thử bắt buộc.”

“Đúng ạ chị An,” Huy đáp. “Và sáng nay vẫn là kiểm chứng tổng hợp, chưa chạm dữ liệu hay thiết bị xưởng.”

An gật đầu: “Giữ đúng ngân sách từng bước, chưa chọn kiến trúc. Nếu còn mắt xích cách mô hình phân biệt khoảng cách và hướng tương đối giữa các điểm chung một ô, buổi sau các cậu giải phẫu trọn phần đó rồi báo lại. Từng viên gạch một.”

An rời phòng. Tôi xóa bảng nháp, chỉ giữ bốn chấm tọa độ trong một ô vuông đơn. Bức tường `0,0` giữa các cửa sổ đã bị hạ gọn, nhưng bên trong từng ô vuông ấy mô hình vẫn chưa có thước đo vị trí tương đối — nút thắt của buổi tới.
