---
title: "Chương 29: Một block tối giản chạy được?"
datePublished: 2026-12-11T23:09:31.563Z
cuid: cmxjllr95000102ml3ngc5re2
slug: ch-ng-29-m-t-block-t-i-gi-n-ch-y-c

---

Sáng 8 tháng Ba, Minh đặt hai bản reshape cạnh nhau. Cả hai, theo phép tính tay của anh, đều tạo tensor shape (8, 16, 3). Trên màn hình là lưới 8×8 được chia thành cửa sổ 4×4. “Nhìn shape thì đều ổn,” anh nói. “Nhưng một bản có thể tráo vị trí.”

Hôm trước, architecture card Swin-T đã giúp chúng tôi hiểu được graph và kích thước stage trên giấy, nhưng chưa đủ để chọn mô hình hay giải thích F-19. Câu hỏi hôm nay nhỏ hơn: hợp đồng tensor tối thiểu nào khiến test có thể phát hiện sai hình học, chứ không chỉ sai kích thước?

Linh kéo ghế lại: “Test nào sẽ đỏ nếu ta cố tình làm sai?” Chúng tôi chưa có kết quả để xác nhận. Việc cần làm là định nghĩa phép phân biệt, rồi nói rõ nó chưa được thực thi.

## Từ lưới thành cửa sổ

Chọn layout nội bộ NHWC cho ví dụ: x có shape (B,H,W,C), lần lượt là batch, chiều cao, chiều rộng và kênh. Đây là quy ước của phép tính, không phải khẳng định mọi implementation dùng layout này ở mọi điểm. Gọi M là cạnh cửa sổ; trước tiên giả sử H và W chia hết cho M. Số cửa sổ mỗi ảnh là nW=(H/M)(W/M). Sau partition, tensor có shape (B*nW, M*M, C): mỗi cửa sổ là một phần tử batch, chứa M² token, mỗi token có C kênh.

Một cách dựng là reshape thành (B,H/M,M,W/M,M,C), hoán vị trục để gom chỉ số cửa sổ, rồi flatten hai trục cửa sổ thành batch. Reverse phải đảo đúng thứ tự này. Ví dụ B=2, H=W=8, M=4, C=3 cho tám cửa sổ tổng cộng, mỗi cửa sổ 16 token; kết quả trung gian là (8,16,3), reverse trở lại (2,8,8,3). Đây là đại số của contract, chưa phải kết quả thực thi.

Minh muốn tạo sentinel từ tọa độ (b,h,w,c), sao cho mỗi vị trí có dấu riêng. So sánh từng giá trị sau partition rồi reverse có thể phát hiện tráo hàng/cột dù shape vẫn đúng. Shape đúng chỉ cho biết số trục và kích thước phù hợp; không chứng minh token vẫn đại diện vị trí ban đầu. Sai thứ tự có thể khiến attention coi hai điểm xa nhau như hàng xóm, trong khi mọi phép nhân sau đó vẫn chạy. Sentinel là test thứ tự, không phải phép đo chất lượng mô hình.

## QKV, head và logits

Gọi X là cửa sổ sau LayerNorm, shape (B*nW, M², C). Phép chiếu tuyến tính tạo Q, K, V, thường qua projection gộp 3C rồi tách. Với h head và C chia hết cho h, chiều mỗi head là d=C/h. Tách và chuyển trục cho Q, K, V shape (B*nW,h,M²,d). Từng head nhân Q với chuyển vị K, rút gọn chiều d, rồi chia căn bậc hai của d; logits có shape (B*nW,h,M²,M²).

Trong Swin v1, relative-position bias được cộng theo vị trí tương đối trong cửa sổ; ở block shifted còn có attention mask. Softmax theo trục key tạo trọng số, trọng số nhân V, các head được ghép và output projection đưa về (B*nW,M²,C). Đây là shape contract suy ra từ phép chiếu và nhân ma trận, không phải output đã quan sát của code.

## Listing contract: từ BHWC đến block

```python
# PROPOSED / NOT RUN — requires PyTorch; no result is implied.
import torch
from torch import nn

def window_partition(x, M):                 # x: (B,H,W,C), H,W % M == 0
    B, H, W, C = x.shape
    assert H % M == 0 and W % M == 0
    return (x.view(B, H // M, M, W // M, M, C)
             .permute(0, 1, 3, 2, 4, 5).contiguous()
             .view(B * (H // M) * (W // M), M * M, C))

def window_reverse(w, M, B, H, W, C):
    nW = (H // M) * (W // M)
    assert H % M == 0 and W % M == 0 and w.shape == (B*nW, M*M, C)
    return (w.view(B, H // M, W // M, M, M, C)
             .permute(0, 1, 3, 2, 4, 5).contiguous()
             .view(B, H, W, C))

def relative_index(M):
    p = torch.stack(torch.meshgrid(torch.arange(M), torch.arange(M), indexing="ij"))
    p = p.flatten(1)
    d = p[:, :, None] - p[:, None, :] + (M - 1)
    return d[0] * (2*M - 1) + d[1]              # (M²,M²)

class MiniSwinV1Block(nn.Module):
    def __init__(self, C, heads, M=4, shift_size=0, mlp_ratio=4):
        super().__init__()
        assert C % heads == 0 and 0 <= shift_size < M
        self.C, self.heads, self.M, self.shift = C, heads, M, shift_size
        self.norm1, self.norm2 = nn.LayerNorm(C), nn.LayerNorm(C)
        self.qkv, self.proj = nn.Linear(C, 3*C), nn.Linear(C, C)
        hidden = int(mlp_ratio * C)
        self.mlp = nn.Sequential(nn.Linear(C, hidden), nn.GELU(), nn.Linear(hidden, C))
        self.relative_bias = nn.Parameter(torch.zeros((2*M-1)**2, heads))
        self.register_buffer("relative_index", relative_index(M), persistent=False)

    def forward(self, x):                         # explicit BHWC
        B, H, W, C = x.shape
        assert C == self.C and H % self.M == 0 and W % self.M == 0
        shortcut = x
        z = self.norm1(x)
        if self.shift:
            z = torch.roll(z, shifts=(-self.shift, -self.shift), dims=(1, 2))
        windows = window_partition(z, self.M)      # (B*nW,M²,C)
        q, k, v = self.qkv(windows).chunk(3, dim=-1)
        d = C // self.heads
        q = q.view(-1, self.M*self.M, self.heads, d).transpose(1, 2)
        k = k.view(-1, self.M*self.M, self.heads, d).transpose(1, 2)
        v = v.view(-1, self.M*self.M, self.heads, d).transpose(1, 2)
        logits = (q @ k.transpose(-2, -1)) * (d ** -0.5)
        bias = self.relative_bias[self.relative_index].permute(2, 0, 1)
        logits = logits + bias.unsqueeze(0)       # (B*nW,heads,M²,M²)
        if self.shift:
            img = torch.zeros((1, H, W, 1), device=x.device, dtype=torch.long)
            hs = (slice(0, -self.M), slice(-self.M, -self.shift), slice(-self.shift, None))
            label = 0
            for h in hs:
                for w in hs:
                    img[:, h, w, :] = label; label += 1
            mask = window_partition(img, self.M).squeeze(-1)
            mask = (mask[:, None, :, None] != mask[:, None, None, :])
            mask = mask.repeat(B, 1, 1, 1)
            logits = logits.masked_fill(mask, torch.finfo(logits.dtype).min)
        attn = logits.softmax(dim=-1)
        windows = (attn @ v).transpose(1, 2).reshape(-1, self.M*self.M, C)
        z = window_reverse(self.proj(windows), self.M, B, H, W, C)
        if self.shift:
            z = torch.roll(z, shifts=(self.shift, self.shift), dims=(1, 2))
        z = shortcut + z
        return z + self.mlp(self.norm2(z))

# Focused proposed fixtures (NOT RUN):
B, H, W, C, M, heads = 1, 8, 8, 8, 4, 2
sentinel = torch.arange(B*H*W*C).view(B, H, W, C)
assert torch.equal(window_reverse(window_partition(sentinel, M), M, B, H, W, C), sentinel)

shift = 2
labels = torch.zeros((1, H, W, 1), dtype=torch.long)
for i, h in enumerate((slice(0,-M), slice(-M,-shift), slice(-shift,None))):
    for j, w in enumerate((slice(0,-M), slice(-M,-shift), slice(-shift,None))):
        labels[:, h, w, :] = i * 3 + j
ids = window_partition(labels, M).squeeze(-1)
allowed = ids[:, :, None] == ids[:, None, :]
assert torch.equal(allowed, allowed.transpose(-1, -2))
assert (~allowed).any() and allowed.any()
assert allowed[0, 0, 0]
assert (~allowed[-1]).any()  # explicit forbidden pair in the shifted window
assert not torch.equal(allowed, torch.ones_like(allowed))  # negative control: no mask

block = MiniSwinV1Block(C, heads, M, shift_size=shift)
out = block(torch.randn(B, H, W, C))
assert out.shape == (B, H, W, C)
```

Ở negative control, `ones_like(allowed)` biểu diễn việc bỏ mask: nó cho phép mọi cặp trong cửa sổ. Assertion cuối chỉ kiểm tra topology fixture có thực sự chứa cặp bị cấm; nó chưa chứng minh output của attention thay đổi, vì listing chưa được chạy. Với block, đường đi là `BHWC → roll → partition → QKV/head → QKᵀ/√d + bias + mask → softmax·V → reverse → unroll → residual/MLP`; shape cuối cùng được kiểm tra sau cả hai residual.

## Shift, mask và biên giả

Swin luân phiên W-MSA và SW-MSA. Ở shifted block, lưới đặc trưng được cyclic roll trước khi partition; sau attention và reverse partition, roll ngược để về lưới ban đầu. Cách này thay đổi nhóm token cùng cửa sổ giữa block mà vẫn giữ số nhóm đều. Nhưng cyclic roll đưa hai mép đối diện sát nhau về mặt chỉ số dù không phải láng giềng thật. Mask ngăn attention qua các đường biên giả ấy. Bài báo mô tả cơ chế và mục đích, không chứng thực cách mã hóa mask riêng của ta.

Test mask nên kiểm tra topology thay vì chỉ shape. Gán region ID theo các vùng sau dịch, xác định cặp query/key nào hợp lệ, rồi kiểm tra cặp chỉ kề nhau do wrap-around bị chặn trong khi cặp cùng vùng được giữ. Nếu dùng additive mask, cần kiểm tra giá trị và broadcasting theo window/head/query/key. Negative control có thể cố tình bỏ mask, đảo quy ước hoặc đổi offset; test cần đủ nhạy để phát hiện. Đây là test design suy luận, chưa chạy. Để kết luận output query không bị vùng cấm ảnh hưởng, fixture phải cô lập đường ảnh hưởng; nếu không, projection hoặc đường khác làm nhiễu.

Với block thường shift_size=0. Với shifted block phải khai báo miền 0≤shift_size<M, hướng roll và thứ tự đảo. Shift rồi unshift bảo toàn lưới không chứng minh mask đúng. Kích thước không chia hết cho M là câu hỏi riêng: hoặc từ chối bằng assert, hoặc padding rồi unpad theo policy khai báo. Padding đổi biên; không thể mặc nhiên coi tương đương với reference.

## Residual và MLP

Dạng pre-norm của block v1 có thể viết: z=x+Attention(LN(x)); y=z+MLP(LN(z)). Residual cộng đầu vào với nhánh đã biến đổi; vì vậy layout và shape phải tương thích. MLP thường mở rộng số kênh ở lớp ẩn rồi chiếu về C để phép cộng cuối giữ shape. Nguồn mô tả norm, residual và W-MSA/SW-MSA; dropout, stochastic depth, bias, cấu hình và chi tiết khác phải được xác định theo implementation, không được ngầm gán cho toy block.

Huy ghi bên lề: “Cùng shape không có nghĩa cùng block.” Muốn nói parity, cần khóa implementation/version, cấu hình, weights, conventions và tolerance. Torchvision 0.29 docs xác định API theo version và liên kết implementation; tài liệu đó không chứng minh toy code khớp. Ngay cả parity cục bộ cũng không xác nhận toàn Swin-T, checkpoint, preprocessing hay hành vi trên ảnh dự án.

Trong lần thử cục bộ, bước kiểm tra phụ thuộc dùng Python 3.15.2 nhưng import PyTorch thất bại vì thiếu module torch; exit status là 1. Do đó script test contract không được gọi. Đây là quan sát về môi trường duy nhất, không phải kết quả block pass/fail và không nói gì về mô hình hay dữ liệu dự án. File Python được viết ra cũng không biến code chưa chạy thành bằng chứng.

Các expected invariants trong kế hoạch là kỳ vọng chưa kiểm chứng. Không có pass, parity, ảnh dự án, checkpoint, accuracy, latency hay phép so CNN/Swin. Để có observation cần môi trường tương thích, command, version, cấu hình, input, stdout, stderr, exit status và artifact thực tế; kết luận vẫn chỉ giới hạn trong case chạy.
