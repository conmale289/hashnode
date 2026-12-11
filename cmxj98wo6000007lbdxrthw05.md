---
title: "Chương 20: Nhiều đầu, nhiều đường"
datePublished: 2026-12-11T17:23:36.633Z
cuid: cmxj98wo6000007lbdxrthw05
slug: ch-ng-20-nhi-u-u-nhi-u-ng

---

![Sơ đồ Multi-Head Attention chia đầu vào thành nhiều head tính toán song song, ghép Concat và chiếu tuyến tính W_O](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d24036b2-ba78-4454-939c-146931f026dd.png)

*Kiến trúc Multi-Head Self-Attention tách không gian đặc trưng thành nhiều head song song rồi ghép nối.*

Minh đến trước tôi mười phút và đã chiếm nửa bảng trắng. Ba ô vuông tượng trưng cho ba token, hai thẻ giấy ghi “cùng đặc trưng” và “lân cận” nằm ở hai góc đối diện. Cậu nối một mũi tên vào ô giữa rồi quay lại.

“Một hàng trọng số chỉ là một cách trộn,” Minh nói. “F-19 dường như cần cả hai cue. Nếu vậy, một head làm sao đủ?”

Huy đặt laptop lên bàn, không nhìn vào hai thẻ. “Đừng gọi nó là nhiều đầu trước khi biết tensor đi đâu.”

Linh dán nhãn **FICTIONAL SCENE — TOY, NOT F-19** cạnh bảng. An bước vào sau cùng và hỏi câu ngắn nhất: “Sau mỗi phép kiểm, ai phải làm gì khác?”

## Từ một hàng trọng số đến nhiều kênh tương tác

Nhu cầu của Minh khiến phần toán có chỗ đứng. Với chuỗi X gồm n token, mỗi head thứ i tạo ba phép chiếu học được:

$$
Q_i = X W_i^Q, \qquad K_i = X W_i^K, \qquad V_i = X W_i^V.
$$

Sau đó head tính $A_i = \operatorname{softmax}(Q_i K_i^\top / \sqrt{d_k})$ và $O_i = A_i V_i$. Nhiều head chạy song song, ghép các output rồi chiếu qua $W^O$. Trong cấu hình được mô tả ở nguồn gốc, $h = 8$, $d_{\text{model}} = 512$ và $d_k = d_v = d_{\text{model}} / h = 64$.

Tôi viết shape thành một đường đi, vì đây là nơi trực giác “mỗi head là một quan hệ” thường vượt quá bằng chứng:

| Biểu thức | Hình dạng (Shape) |
| :--- | :--- |
| $X$ | $(n, d_{\text{model}})$ |
| $Q_i, K_i$ | $(n, d_k)$ |
| $V_i$ | $(n, d_v)$ |
| $A_i$ | $(n, n)$ |
| $O_i = A_i V_i$ | $(n, d_v)$ |
| $\operatorname{Concat}(O_i)$ | $(n, h \cdot d_v)$ |
| $\operatorname{Concat}(O_i) W^O$ | $(n, d_{\text{model}})$ |

$K_i^\top$ đổi $(n, d_k)$ thành $(d_k, n)$, nên tích điểm có $(n, n)$: mỗi hàng là một query, mỗi cột là một key. Nhân $A_i$ với $V_i$ trả về một vector value cho từng query. Khi $h \cdot d_v = d_{\text{model}}$, $W^O$ đưa chuỗi về chiều ban đầu. Đây là suy dẫn từ quy tắc nhân ma trận và công thức multi-head, không phải lời cam kết rằng head đã học một nhãn ngữ nghĩa cố định.

Trong implementation, batch thêm một trục; view có an toàn hay không còn phụ thuộc thứ tự trục và layout. PyTorch 2.15 chia embed_dim thành embed_dim//num_heads, nên cấu hình chuẩn yêu cầu chia hết; batch_first chỉ đổi layout, còn average_attn_weights quyết định trả weight trung bình hay từng head. Đó là giới hạn API cụ thể, không phải định luật cho mọi thư viện.

Huy bắt tôi đọc lại thuật toán như một chương trình, vì trong code, một phép transpose đặt sai chỗ có thể làm một sơ đồ đúng biến thành một tensor khác:

```python
for i in heads:
    Q_i = X @ WQ_i
    K_i = X @ WK_i
    V_i = X @ WV_i
    S_i = Q_i @ transpose(K_i) / sqrt(d_k)
    A_i = row_softmax(mask(S_i))
    O_i = A_i @ V_i
Y = concat(O_1, ..., O_h) @ WO
```

Nếu có batch, X thường là $(b, n, d_{\text{model}})$ và các phép nhân được broadcast trên b; nếu API đặt sequence trước batch, thứ tự trục thay đổi nhưng hợp đồng feature vẫn phải được giữ. Mask, nếu có, đi vào score trước softmax; nó không làm mất yêu cầu rằng từng hàng của $A_i$ là một phân phối trên các key còn được phép nhìn. Tôi không thêm mask vào toy vì mục tiêu của Check A là kiểm selector và concat, không phải mô phỏng một attention policy khác.

Phần “nhiều đầu” vì thế không phải tám bản sao độc lập của một câu trả lời đã hoàn tất. Mỗi đầu có projection riêng, nhưng $W^O$ trộn các output sau concat. Một pattern có thể bị đầu khác bù, khuếch đại hoặc triệt tiêu ở phép chiếu cuối. Ngay cả khi hai ma trận $A_i$ khác nhau, output cuối vẫn là kết quả của cả chuỗi projection–weighted sum–concat–projection. Đó là lý do Linh yêu cầu provenance của output và ablation, thay vì chỉ lưu ảnh heatmap.

Một cách kiểm shape nhanh là đặt số cụ thể vào từng dòng. Với $n = 3$, $d_{\text{model}} = 4$, $h = 2$, $d_k = d_v = 2$, mỗi head tạo $A_i$ 9 phần tử và $O_i$ 6 phần tử; concat có 12 phần tử, còn output qua $W^O$ có 12 phần tử. Không có phần tử nào biến mất trong reshape đúng; chỉ có cách nhóm các feature thay đổi. Nếu h=3 trong cùng cấu hình, 4/3 không nguyên nên phép chia equal-head không còn định nghĩa. Huy đánh dấu đây là lỗi hợp đồng shape phải báo sớm, trước khi kernel chạy.

Minh cầm bút đỏ, định ghi “head 1 = cue đặc trưng, head 2 = cue vị trí”. Linh chặn lại: động cơ của multi-head là cho phép các không gian biểu diễn khác nhau; đó là motivation, không phải bảo đảm specialization. Attention weight là hệ số của weighted sum, không tự động là feature importance hay giải thích nhân quả. Một heatmap trung bình còn có thể che mất khác biệt giữa các head.

## Check A — toy khác biệt, giả thuyết chưa được chứng minh

Huy mở kết quả lab đã chạy trên máy trước cuộc họp. Dòng đầu của stdout ghi rõ: **hand-set synthetic construction; no training; not project data; does not measure F-19 or choose an architecture.**

Construction đặt $n = 3$, $d_{\text{model}} = 4$, $h = 2$, $d_k = d_v = 2$, với

```text
X = [[2,0,0,1],
     [0,2,1,0],
     [1,1,2,2]],   W^O = I_4.
```

Head 1 dùng hai feature đầu; head 2 dùng hai feature cuối. Các logits chưa scale lần lượt là [[4,0,2],[0,4,2],[2,2,2]] và [[1,0,2],[0,1,2],[2,2,8]]. Sau scale bằng $\sqrt{2}$ và softmax theo hàng, sáu hàng đều có tổng 1 với sai số cực đại 0.0; hai ma trận weight khác nhau với max absolute difference 0.6387303418923063.

Các output $O_1$, $O_2$ có shape (3,2). Ghép từng hàng rồi nhân $W^O$=$I_4$ trả về (3,4); hàng đầu là [1.7225, .2775, 1.2920, 1.4359].

Minh nhìn con số khác biệt rồi quay sang bảng. “Vậy hai head thấy hai cue.”

“Trong selector mà chúng ta đặt tay,” Linh nói. Cô kéo thẻ “specialization” xuống dưới nhãn “hypothesis”. “Không có optimizer, checkpoint, ảnh hay ablation.”

Lần này Minh không tranh luận. Cậu xóa câu “mỗi head là một quan hệ”, mở một trang mới trong protocol và viết **falsifiable sweep spec**: trục thứ nhất là khoảng cách giữa hai cue; trục thứ hai là loại quan hệ cần giữ (cùng đặc trưng, lân cận, hoặc AND của cả hai). Mỗi ô phải có cùng preprocessing, split, decision rule, occlusion từng cue, translation control và boundary/interior control. Cậu ghi rõ đó là kế hoạch, chưa chạy.

Đó là thay đổi đầu tiên của dự án: Check A không mở architecture comparison; nó biến trực giác của Minh thành một phép thử có thể bác bỏ.

## Check B — reshape, tham số và một chướng ngại không nằm trong công thức

Huy lấy ma trận số nguyên 3×4, view thành (2,3,2), rồi reshape về (3,4). Round-trip khớp exact; cấu hình $d_{\text{model}}$=4,h=3 bị reject vì không chia hết.

Tôi tách parameter arithmetic khỏi runtime. Khi $d_k$=$d_v$=$d_{\text{model}}$/h, bốn projection Q, K, V và $W^O$ có tổng $4d_{\text{model}}^2$ weights; nếu mỗi projection có bias thì thêm $4d_{\text{model}}$. FFN hai linear có $2\,d_{\text{model}}\,d_{\text{ff}}$ weights và $d_{\text{ff}}+d_{\text{model}}$ bias. Đây là phép đếm dưới giả định equal-head, không phải benchmark framework.

Với $d_{\text{model}}$=512,h=8,$d_{\text{ff}}$=2048, stdout ghi MHA 1,048,576 weights và 2,048 bias; FFN 2,097,152 weights và 2,560 bias; cộng lại 3,145,728 không bias hoặc 3,150,336 có bias. Các số chưa gồm gain/bias của LayerNorm. Toy $d_{\text{model}}$=4,h=2,$d_{\text{ff}}$=8 cho MHA 64/80, FFN 64/76, block 128/156 không bias/có bias.

MHA weights vẫn là 1,048,576 ở h=1,2,4,8,16 dưới giả định đó. Nhưng mỗi $A_i$ vẫn là $(n, n)$, softmax vẫn phải chạy, kernel và memory traffic vẫn phụ thuộc layout, dtype, batch, backend và phần cứng. Dense attention có complexity $O(n^2 d)$, FFN position-wise có $O(n\,d\,d_{\text{ff}})$; Big-O không phải mili-giây và cũng không phải peak memory.

Để không nhầm số, tôi tách một block thành ba lớp chi phí. Lớp thứ nhất là tham số được lưu: bốn ma trận vuông khi các projection ghép thành một linear lớn. Lớp thứ hai là activation tạm thời: Q, K, V, score và A, trong đó score/A có thể chứa n×n cho mỗi head hoặc được kernel xử lý theo tile. Lớp thứ ba là thời gian di chuyển và thực thi trên backend. Hai model có cùng số weights vẫn có thể dùng kernel khác, materialize score khác, hoặc giữ tensor sống lâu hơn. Đây là lý do Huy không chấp nhận cột “cost” đơn độc trong architecture card.

Một phiên bản pseudocode của block làm rõ thứ tự:

$$
\begin{aligned}
z_0 &= X, \\
z_1 &= z_0 + \operatorname{MSA}(\operatorname{LN}(z_0)) \qquad (\text{pre-norm}), \\
z_2 &= z_1 + \operatorname{MLP}(\operatorname{LN}(z_1)).
\end{aligned}
$$

hoặc, với post-norm:

$$
\begin{aligned}
z_1 &= \operatorname{LN}\bigl(z_0 + \operatorname{MSA}(z_0)\bigr), \\
z_2 &= \operatorname{LN}\bigl(z_1 + \operatorname{MLP}(z_1)\bigr).
\end{aligned}
$$

Cả hai đều trả $(n, d_{\text{model}})$ ở mỗi dòng nếu các nhánh residual giữ đúng chiều. Khác biệt nằm ở thời điểm chuẩn hóa và đường truyền qua block, không nằm ở một phép reshape bí mật. Chúng tôi chỉ dùng toy để kiểm shape và identity; không dùng nó để dự đoán gradient, hội tụ hay chất lượng.

Huy gạch chân hai cột trong checklist: **parameter arithmetic** và **device measurement**. Anh thêm một hàng bắt buộc theo từng h: token count, model-only latency, end-to-end latency, peak memory, warmup, dtype và backend. Trạng thái của hàng là **blocking prerequisite — not measured**.

An định mở architecture comparison rồi dừng tay. “Không có hàng đo này thì không thêm attention vào bảng so sánh.”

Chướng ngại lộ ra khi Minh kéo hồ sơ F-19 cạnh bảng. Hai cue được mô tả là “xa”, nhưng file chỉ còn một crop/theo pattern được nhớ lại; hồ sơ thiếu full image, source unit, prediction/run, reference label và capture metadata. Manifest có time/camera ở một số dòng, nhưng nhiều dòng trống hoặc không join được. Khoảng cách để lập trục sweep không thể suy ra từ một crop. Một câu hỏi vì thế vẫn mở: capture geometry của F-19 có thật sự đặt hai cue ở mức sweep hay không, và metadata nào còn thiếu?

Minh thử điền một giá trị khoảng cách từ trí nhớ rồi tự xóa. Linh ghi trong ledger: **sweep chưa thể schedule khi geometry metadata thiếu/incomplete**. Cô yêu cầu Huy truy lại metadata của phiên và các trường liên kết còn dùng được; nếu trường liên kết không dùng được, protocol phải giữ ô empty/unrecorded, không nội suy. Minh giữ spec, nhưng đổi trạng thái từ “ready” thành “blocked on geometry”.

Tôi thấy rõ sự khác nhau giữa hai loại “chưa có”. Chưa có latency là một phép đo chưa chạy, có thể mở bằng protocol thiết bị. Chưa có geometry là thiếu đầu vào định nghĩa phép đo; chạy sweep lúc này chỉ tạo ra số cho một câu hỏi khác. An ghi điều đó vào sprint note để không ai gọi chậm tiến độ là kết quả âm tính.

## Technical deep dive — encoder block mà không biến thành lời hứa

Từ đây chúng tôi dọn bớt lời thoại và đọc cùng một sơ đồ. Residual có dạng y=x+F(x), nên hai nhánh phải cùng shape $(n, d_{\text{model}})$; khi F(x)=0, phép cộng là identity. Transformer gốc đặt LayerNorm sau residual: LayerNorm(x + Sublayer(x)).

ViT dùng pre-norm ở dạng z' = MSA(LN(z)) + z, rồi z_out = MLP(LN(z')) + z'. Swin V2 mô tả một cấu hình residual-post-norm trong setting scale của nó và gắn nhận xét stability với setting ấy; không được biến nó thành luật “post-norm luôn tốt” hay “pre-norm luôn xấu”.

LayerNorm trong định nghĩa chuẩn chuẩn hóa từng token theo trục feature của chính token đó. Với x=[1,2,3,6], gain 1, bias 0, epsilon 0, mean là 3, population variance 7/2, normalized vector xấp xỉ [-1.0690,-.5345,0,1.6036]. Đây là suy dẫn số học; ở đây không đối chiếu bài báo gốc về LayerNorm nên không dùng nó để tuyên bố training stability.

Check C thay token thứ hai trong một batch. LayerNorm của token thứ nhất không đổi, max diff 0.0; construction BatchNorm theo feature làm token thứ nhất đổi với max diff 2.0. Kết quả chỉ phân biệt axis và thống kê của construction.

Tôi viết công thức LayerNorm đầy đủ một lần rồi gạch phần lặp: với token x có d feature, mu = (1/d) sum_j $x_j$, var = (1/d) sum_j ($x_j$-mu)^2, và đầu ra là gamma_j ($x_j$-mu)/sqrt(var+epsilon) + beta_j. BatchNorm trong construction lấy thống kê qua một trục khác, nên thay token này có thể đổi chuẩn hóa của token kia. “Theo feature” hay “theo batch” là câu hỏi về axis và population, không phải tên gọi trang trí.

LayerNorm cũng không tự tạo thông tin vị trí. Nó chỉ biến đổi các feature đã có trong từng token. Nếu hai token bị hoán vị trước attention và không có positional term, các phép tính vẫn có thể hoán vị theo cùng cách; đó là lý do câu hỏi về ảnh và vị trí được đẩy sang buổi sau, thay vì cố giải bằng normalization.

FFN position-wise áp dụng cùng hai linear map cho từng vị trí: $d_{\text{model}}$ → $d_{\text{ff}}$ → $d_{\text{model}}$. Transformer gốc dùng ReLU; ViT dùng GELU. Vì mỗi hàng được xử lý riêng, MLP trộn feature/channel trong token; attention mới tạo đường token-to-token qua ma trận $(n, n)$. Đây là mô tả theo shape của cấu hình, không phải khẩu hiệu cho mọi module.

Trong code, FFN có thể viết ngắn như W2 @ activation(W1 @ x + b1) + b2, nhưng cùng W1,W2 được dùng cho mọi hàng của X. Vì vậy phép tính có thể vectorize thành $(n, d_{\text{model}})$ → (n,$d_{\text{ff}}$) → $(n, d_{\text{model}})$, dù ý nghĩa position-wise vẫn giữ nguyên. Attention thực hiện trộn giữa các hàng trước; FFN thực hiện biến đổi từng hàng sau đó. Nếu một implementation chèn convolution, gating hoặc token mixer khác, phải cập nhật mô tả thay vì gán nhãn MLP theo thói quen.

Residual làm cho output của nhánh phụ có chỗ quay về input. Khi F nhỏ hoặc bằng không, đường identity vẫn tồn tại; khi F học được biến đổi hữu ích, hai nhánh cộng theo từng feature. Nhưng cộng được không có nghĩa là thông tin đã được dùng đúng: shape preservation là điều kiện để xếp block, không phải tiêu chí đủ cho accuracy hay robustness.

Check D xác nhận x+0=x, block pre-norm toy giữ (3,4)→(3,4), và MLP có token-independence diff 0.0 cùng permutation diff 0.0. Shape preservation cho phép stack các block; nó không chứng minh accuracy, stability, learned specialization hay F-19.

Huy thêm một cảnh báo cạnh các con số: một ablation head-count trong nguồn thuộc context English–German, dataset, recipe và metric cụ thể; không được trích nó thành số head tối ưu cho dây chuyền của chúng tôi.

Lab chính và lần chạy lặp khớp byte-for-byte; exit status và cmp đều 0, môi trường ghi Python 3.15.2. Điều này xác nhận artifact local tái lập được, không xác nhận model đã học hay dự án đã đo. Các token, selector, $W^O$, batch normalization và MLP weights đều hand-set; không training, không project data.

## Check C và D đổi kế hoạch đọc bằng chứng

Linh không để Check C kết thúc ở câu “LayerNorm khác BatchNorm”. Cô mở một biểu mẫu **per-head provenance/acceptance rule** gắn thẳng vào F-19 investigation. Nếu sau này có attention thật, mỗi hàng phải ghi checkpoint, source/input hash, transform, token count, layer, chế độ trả weight (averaged hay per-head), target scalar và run. Để gọi một head “specialized”, phải đăng ký ablation làm mất cue tương ứng và một control cho cue còn lại; nếu không, verdict là **inconclusive**. Quy tắc này kế thừa giới hạn rằng weight không tự là causal explanation.

An đọc biểu mẫu, rồi quyết định việc của buổi sau: agenda chỉ hỏi **ảnh sẽ được biến thành chuỗi token và thông tin vị trí được giữ thế nào?** Cô từ chối thêm attention vào comparison cho tới khi ba checklist tồn tại: geometry/join của Minh–Huy, provenance/acceptance của Linh, và latency/memory theo head của Huy. Đó là quyết định phạm vi, không phải patch hay positional result.

An còn tách hai loại bảng mà trước đây chúng tôi hay trộn: bảng kiến thức ghi công thức, shape và giới hạn; bảng quyết định ghi owner, artifact bắt buộc, trạng thái và điều kiện dừng. Check A đi vào bảng kiến thức cùng một sweep falsifier chưa chạy. Check B đi vào bảng quyết định với latency/memory bị chặn. Check C đi vào hồ sơ provenance của Linh. Check D chỉ cho phép ghi “block có thể giữ shape” và không cho phép ghi “block sẽ chữa F-19”. Cách phân tầng này giúp một con số đúng chỗ không tự leo lên thành kết luận sai chỗ.

## Bị chặn ở đúng chỗ

Cuối buổi, Minh treo bản spec mới cạnh bảng cũ. Trục sweep đã rõ nhưng ô đầu tiên vẫn bị khóa bởi geometry metadata thiếu. Huy gửi một ticket truy metadata phiên, camera và transform; không có số đo latency nào được điền thay. Linh đính acceptance rule vào hồ sơ F-19 và đánh dấu mọi kết luận specialization tương lai phải có provenance. An khóa agenda bằng một câu hỏi duy nhất.

Tôi chụp lại bảng. Câu hỏi còn lại không phải “nhiều head có sửa được lỗi không?”, mà là: **ảnh sẽ đi vào chuỗi token ra sao, và vị trí của các token được giữ bằng cách nào?**

Chúng tôi rời phòng mà không có architecture verdict. Có một sweep không thể lập lịch, một protocol thiết bị bị chặn, một rule falsifier đã có chủ, và một câu hỏi đủ cụ thể để bắt đầu ngày mai.
