---
title: "Chương 28: Giải phẫu một Swin-T"
datePublished: 2026-12-11T23:09:26.840Z
cuid: cmxjllnm4000202p52qpnewy8
slug: ch-ng-28-gi-i-ph-u-m-t-swin-t

---

![Sơ đồ kiến trúc 4 stage của Swin-T từ H/4 đến H/32 cùng chi tiết hai khối W-MSA và SW-MSA nối tiếp](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/b54270e6-30b5-49c5-8010-5a9a83ca3aef.png)

*Kiến trúc phân cấp 4 tầng của Swin-T và cấu trúc luân phiên một cặp khối W-MSA và SW-MSA.*

Sáng thứ Bảy, tôi mang bảng shape của hôm qua vào phòng họp. Bốn dòng vẫn còn nguyên: `56² → 28² → 14² → 7²`. Minh đã khoanh chúng bằng bút xanh, còn Huy mở hai cửa sổ mã nguồn có cách đặt tên khác nhau cho cùng một đoạn đường.

“Nếu tôi nói ‘chạy Swin-T’,” Minh nói, “anh sẽ hỏi tôi đang nói đến cái nào?”

“Ít nhất phải hỏi patch size, số kênh, depth, head, window, input và phiên bản,” Huy đáp. “Tên ngắn không phải architecture card.”

Linh đặt một tờ giấy trắng giữa bàn. Cô chia nó thành ba cột: `source`, `inference`, `project observation`.

“Cột cuối hôm nay để trống,” cô nói. “Không có checkpoint, ảnh, thiết bị hay run log nào được phép tự xuất hiện chỉ vì chúng ta cần một kết luận.”

Đó là cách chúng tôi bắt đầu ráp một Swin-T cụ thể: bằng một hợp đồng có thể kiểm toán, không bằng một nhãn model.

## Từ ảnh đến kim tự tháp

Swin v1 bắt đầu bằng patch embedding không chồng lấn `4×4`. Với ảnh minh họa `224×224`, phép chiếu đầu tiên tạo lưới `56×56` và chiều kênh cơ sở `C=96`. Sau đó mạng đi qua bốn stage. Ba lần Patch Merging giảm mỗi chiều không gian hai lần và tăng channel hai lần.

| Vị trí | Lưới | `N` | Kênh | Stride | Depth | Heads | `d_h` |
|---|---:|---:|---:|---:|---:|---:|---:|
| Stage 1 (`C2`) | `56×56` | 3.136 | 96 | 4 | 2 | 3 | 32 |
| Stage 2 (`C3`) | `28×28` | 784 | 192 | 8 | 2 | 6 | 32 |
| Stage 3 (`C4`) | `14×14` | 196 | 384 | 16 | 6 | 12 | 32 |
| Stage 4 (`C5`) | `7×7` | 49 | 768 | 32 | 2 | 24 | 32 |

Card này dùng `depths=[2,2,6,2]`, `heads=[3,6,12,24]`, window side `M=7` và MLP ratio `4`. Hai block liên tiếp luân phiên W-MSA và SW-MSA. Ở đây “window” không phải một cửa sổ trượt mới cho từng pixel; đó là các ô `7×7` không chồng lấn trong một block, rồi cách chia được dịch ở block kế tiếp để các vùng lân cận có cơ hội giao tiếp.

### Một block đi qua tensor như thế nào?

Trước khi tính chi phí, tôi ghi rõ ký hiệu. `B` là số ảnh trong batch; `H,W` là chiều cao và rộng của lưới token; `C` là số channel của mỗi token; `N=H×W`; `h` là số head; và `d_h=C/h` là số channel mỗi head. Ví dụ đồ chơi dưới đây chỉ minh họa cách nhóm, không phải output của dự án: với `B=1, H=W=4, C=8, M=2`, lưới có `N=16` token và được chia thành bốn window, mỗi window có `M²=4` token.

Trong Swin v1, một block giữ shape tổng thể `[B,H,W,C]` và đi theo thứ tự pre-norm sau (các phép reshape chỉ đổi cách nhìn, không đổi số phần tử):

```text
X                         [B,H,W,C]
 ├─ LN → W-MSA hoặc SW-MSA [B,H,W,C]
 │    ├─ shift nếu là SW-MSA; partition → [B·nW, M², C]
 │    ├─ Q,K,V              [B·nW, h, M², d_h]
 │    ├─ QKᵀ                 [B·nW, h, M², M²]
 │    ├─ + shift mask (SW) → softmax → ·V
 │    └─ merge + projection  [B,H,W,C]
 └─ + X                     [B,H,W,C]   (residual 1)
Y = X + MSA(LN(X))
 ├─ LN                      [B,H,W,C]
 ├─ MLP: C → 4C → C         [B,H,W,4C] → [B,H,W,C]
 └─ + Y                     [B,H,W,C]   (residual 2)
Z = Y + MLP(LN(Y))
```

Ở W-MSA, các ô `M×M` là các nhóm không chồng lấn. Ở SW-MSA, lưới được dịch theo `shift_size` trước khi partition; một window sau dịch có thể chứa token đến từ các vùng khác nhau của lưới tuần hoàn. Shift mask được cộng vào logits `QKᵀ` trước softmax để những cặp chỉ gặp nhau do thao tác cuộn không được attention xuyên qua biên nhân tạo; nó đổi mẫu kết nối, không đổi shape của `QKᵀ` hay của output. Sau attention, reverse shift đưa lưới về cùng hệ tọa độ trước residual. Hai block luân phiên W-MSA rồi SW-MSA, nên sự giao tiếp qua biên được tạo ra qua block kế tiếp, không phải bằng cách làm một cửa sổ `7×7` chồng lấn ở mọi vị trí.

Đây là thứ tự **pre-norm của Swin v1**: `LN → attention → projection → residual`, rồi `LN → MLP → residual`. Tôi không đưa residual post-normalization của Swin v2 vào sơ đồ này; v2 là family/version riêng với các thay đổi đã nêu ở phần sau. Với Stage 1, chẳng hạn, `H=W=56`, `C=96`, `h=3`, nên `d_h=32`; mỗi window attention làm việc với `[B·64,49,96]` trước khi tách thành `[B·64,3,49,32]`. `56/7=8`, vì thế có `8×8=64` window. Shape `56×56×96` vẫn còn nguyên sau cả hai residual; Patch Merging của stage kế tiếp mới chuyển nó thành `28×28×192`.

Tôi viết thêm `N·C` bên cạnh mỗi hàng: `301.056`, `150.528`, `75.264`, `37.632` phần tử mỗi mẫu. Token giảm bốn lần, channel tăng hai lần, nên volume activation giảm hai lần. Huy nhìn các con số rồi lắc đầu.

“Đây là số phần tử,” anh nói. “Chưa phải peak memory. Workspace, permute, kernel và dtype vẫn còn.”

Linh gạch chân câu đó. Shape cho ta biết hợp đồng biểu diễn; nó không tự đo tài nguyên của một thiết bị.

## Một block tốn gì?

Huy muốn biết tại sao Stage 3 có nhiều block nhất nhưng không được phép kết luận giản đơn rằng nó “là phần đắt nhất”. Ta đặt `N=H×W`, `C` là số channel và `M` là cạnh window.

Trong một block, QKV và output projection có tổng xấp xỉ `4NC²` MAC. Với MLP ratio 4, hai phép chiếu `C → 4C → C` có `8NC²` MAC. Hai phép nhân của attention trong từng window, `QKᵀ` và `AV`, có `2M²NC` MAC. Bỏ qua bias, LayerNorm, SoftMax, mask và các phép elementwise nhỏ hơn, ta được:

```text
MAC_block ≈ 12 N C² + 2 M² N C
```

Vế đầu là các phép chiếu theo channel; vế sau là tương tác token trong window. Với `M` cố định, phần tương tác tăng tuyến tính theo `N`, khác với global attention có hạng tử theo `N²`. Nhưng công thức này là kế toán theo shape. Nó không phải lời hứa về latency: reshape, permute, cache, launch kernel, compiler, driver, batch và dtype đều có thể thay đổi kết quả thực tế.

Số head không làm thay đổi tổng `C` khi `h·d_h=C`; trong card này `d_h=32` ở cả bốn stage. Head chia không gian channel thành các phần để tính attention và làm thay đổi bảng bias, mask cùng chi phí triển khai. Vì vậy không thể đọc “24 heads” ở Stage 4 như một tuyên bố rằng stage ấy chắc chắn nhanh hơn hoặc chậm hơn Stage 3.

Tôi nhân công thức với depth và lập bảng trên bảng trắng:

| Stage | `N,C,depth` | MAC block | MAC cả stage |
|---|---|---:|---:|
| 1 | `3136, 96, 2` | 376,320,000 | 752,640,000 |
| 2 | `784, 192, 2` | 361,568,256 | 723,136,512 |
| 3 | `196, 384, 6` | 354,192,384 | 2,125,154,304 |
| 4 | `49, 768, 2` | 350,504,448 | 701,008,896 |

Stage 3 có tổng lớn nhất trong bảng vì sáu block vẫn đủ lớn sau khi `N` giảm. Nhưng “nhiều block nhất”, “nhiều MAC nhất” và “nhiều tham số nhất” là ba câu hỏi khác nhau. Mỗi Patch Merging, theo cùng quy ước và kích thước chẵn, có phần chiếu `8C²` tham số và `8C²·(N/4)` MAC; ba phép chiếu trong card này mỗi phép có 57,802,752 MAC. Cùng cộng stem, classifier và các phần nhỏ, phép tính đại số cho tổng khoảng `4.4906G`.

Con số `4.49 GFLOPS` cũng xuất hiện trong metadata Torchvision 0.29 cho weight Swin-T, cùng số tham số chính xác `28,288,354`. Bài báo làm tròn cấu hình này thành khoảng `29M` và `4.5G` trong điều kiện tham chiếu của họ. Tôi viết “reference” bên cạnh cả hai.

### Parameter ledger: gần đúng theo stage, total theo implementation

Lần này Linh không cho tôi viết một con số tổng rồi gọi đó là phép cộng độc lập. Với block v1 ở channel `C`, ledger hình thức là: QKV `3C²` và projection `C²`, MLP `2·C·4C=8C²`, tức phần linear `12C²`; thêm bias của các linear nếu implementation dùng bias, hai LayerNorm với `4C` tham số affine, và bảng relative-position bias có kích thước phụ thuộc `h` và `M`. Vì vậy số block dưới đây là **xấp xỉ theo implementation convention**, không phải một claim rằng mọi code có đúng cùng tensor phụ.

| Stage | Blocks | Ước tính/block | Ước tính các block | Patch Merging sau stage |
|---|---:|---:|---:|---:|
| 1 (`C=96,h=3`) | 2 | `≈112,347` | `≈224,694` | `≈8·96² + 8·96 = 74,496` |
| 2 (`C=192,h=6`) | 2 | `≈445,878` | `≈891,756` | `≈8·192² + 8·192 = 296,448` |
| 3 (`C=384,h=12`) | 6 | `≈1,776,492` | `≈10,658,952` | `≈8·384² + 8·384 = 1,182,720` |
| 4 (`C=768,h=24`) | 2 | `≈7,091,928` | `≈14,183,856` | — |

Cộng các hàng block cho khoảng `25,959,258` tham số; ba Patch Merging cho khoảng `1,553,664` theo công thức projection `8C²` cộng affine LayerNorm `8C`. Stem, norm cuối và classifier còn phụ thuộc số kênh ảnh, cách khai báo bias, số lớp và implementation; chẳng hạn một classifier ImageNet `768→1000` có thêm `769,000` tham số. Đây là ledger để chỉ ra thành phần và quy ước, không phải phép đo hoặc một bản tái tạo được đảm bảo khớp mọi builder.

Torchvision 0.29 công bố **28,288,354** tham số cho weight enum Swin-T được đặt tên trong metadata của nó. Con số này chỉ được gắn với implementation/weight enum đó; nó không phải tổng mà chương tự đo trên dự án. Cộng các hàng block, ba Patch Merging và classifier ở trên với stem (4,704 tham số convolution và 192 tham số LayerNorm) và norm cuối (1,536 tham số) cho đúng 28,288,354; các hàng block đã gồm bias, LayerNorm và bảng relative-position bias.

“Vậy hộp của chúng ta chạy được trong bao lâu?” Huy hỏi.

“Chưa biết,” Linh trả lời. “Chúng ta chưa có hộp, protocol, batch, backend hay input thật trong hồ sơ chương này.”

Câu trả lời nghe nhỏ hơn con số 4.49G, nhưng chính nó bảo vệ ý nghĩa của con số đó.

## Ba cách vẽ, một forward graph

Minh mở bài báo, Huy mở mã Microsoft, còn tôi xem tài liệu Torchvision. Bài báo vẽ Patch Merging ở đầu stage tiếp theo. Microsoft đặt `downsample` ở cuối `BasicLayer` của ba stage đầu. Torchvision trình bày `features` như một chuỗi phẳng xen kẽ stem, stage và merge.

Các cách tổ chức đó có thể mô tả cùng một forward graph:

```text
Stem → Stage 1 → PM1 → Stage 2 → PM2 → Stage 3 → PM3 → Stage 4 → Head
```

Nhưng chúng không cho phép ta đoán chỉ số module giữa các phiên bản. Nếu downstream cần `C2..C5`, điểm lấy output phải là sau mỗi stage và trước Patch Merging kế tiếp. Gắn nhãn output sau PM1 là `C2` sẽ làm lệch cả stride lẫn channel.

Huy ghi vào architecture card những ô còn trống: layout tensor, policy với kích thước lẻ, input crop, dtype, backend, device, checkpoint version và quy ước cost. Với `224×224`, các stage chia hết cho window 7. Điều đó chỉ xác nhận ví dụ này. Nó không xác nhận ảnh xưởng sẽ có kích thước phù hợp. Một implementation có thể `assert` kích thước chẵn; implementation khác có thể pad cạnh dưới/phải. Padding giúp forward tiếp tục nhưng số đệm sẽ đi qua các phép chuẩn hóa và làm thay đổi hình học biên. Cắt cụt để ép chẵn lại xóa quan sát; hai policy không thể được xem như tương đương.

Minh khoanh một dòng trong checklist: “test sentinel cho thứ tự lát, window và hook”.

“Shape đúng vẫn có thể sai hình học,” cô nói. “Một `reshape` gom scanline thay vì ô `2×2` vẫn có thể chạy.”

“Và checkpoint vẫn có thể load nếu ta tráo nhóm kênh ngang/dọc mà shape không đổi,” Huy thêm.

Chúng tôi không gọi đó là lỗi đã xảy ra. Đó là các failure mode cần kiểm tra trong chương sau.

## T, S, B, L không phải bảng xếp hạng

Minh muốn ghi thêm các biến thể để khỏi nhầm tên. Tôi chỉ ghi các trường cần thiết:

| Biến thể | `C` đầu | Depth | Heads | Window | Điều kiện báo cáo |
|---|---:|---|---|---:|---|
| T | 96 | `{2,2,6,2}` | `{3,6,12,24}` | 7 | `29M / 4.5G`, `224²` |
| S | 96 | `{2,2,18,2}` | `{3,6,12,24}` | 7 | `50M / 8.7G`, `224²` |
| B | 128 | `{2,2,18,2}` | `{4,8,16,32}` | 7 | `88M / 15.4G`, `224²` |
| L | 192 | `{2,2,18,2}` | `{6,12,24,48}` | 7 | `197M / 103.9G`, `384²` |

Đây là các số tham chiếu học thuật của bài báo, không phải accuracy hay throughput của dự án. Hàng L còn dùng resolution khác, nên không được đặt cạnh T như thể chỉ có capacity thay đổi. Bảng này giúp đọc skeleton và ngân sách; nó không trả lời biến thể nào phù hợp dây chuyền.

Tôi cũng ghi một đường biên nhỏ cho Swin v2. V2 là family/version riêng, với các thay đổi như scaled cosine attention, continuous relative position bias dạng log-spaced và residual post-normalization trong bối cảnh scaling. Những thay đổi đó không được ghép vào card v1 chỉ vì cùng mang tên Swin. Builder `swin_v2_t` trong thư viện cũng không biến nó thành checkpoint thay thế trực tiếp.

## Câu trả lời có điều kiện

Đến trưa, architecture card tạm thời đã đủ rõ để dựng một forward tối giản ở chương sau: v1, patch `4×4`, `C=96`, depths `{2,2,6,2}`, heads `{3,6,12,24}`, window 7, MLP ratio 4, input minh họa `224²`, stage outputs trước merge và cost convention được ghi rõ. Nó đủ rõ để kiểm tra tensor contract. Nó chưa đủ bằng chứng để chọn model.

An ghé qua khi chúng tôi đang chụp lại bảng.

“Tôi có thể nói với nhóm vận hành rằng Swin-T sẽ sửa F-19 không?”

“Chưa,” tôi nói. “Chúng ta mới biết cách mô tả một cấu hình và những gì phải đo. Chưa có dữ liệu, checkpoint dự án, latency, VRAM, accuracy hay attribution.”

Bàn giao cho chương sau là một danh sách kiểm tra, không phải quyết định thay model: dựng graph tối giản trên input được phép, xác nhận shape từng stage, kiểm tra hook trước/sau Patch Merging, khóa version và checkpoint contract. Mọi phép đo trên dữ liệu hoặc phần cứng xưởng vẫn cần một run được cấp quyền và artifact lưu dấu. Cho tới lúc đó, `4.49G` chỉ là một con số trong sổ kế toán; nó chưa phải tốc độ của bất kỳ dây chuyền nào.
