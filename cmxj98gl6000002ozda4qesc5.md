---
title: "Chương 16: Kênh nào đáng chú ý?"
datePublished: 2026-12-11T17:23:15.786Z
cuid: cmxj98gl6000002ozda4qesc5
slug: ch-ng-16-k-nh-n-o-ng-ch

---

![Sơ đồ khối Squeeze-and-Excitation gồm Global Average Pooling, MLP bottleneck và phép nhân trọng số theo kênh](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/3671bb2d-f7f3-41aa-98ab-95a7433ee755.png)

*Cơ chế tái cân bằng kênh Squeeze-and-Excitation (SE Block) kết hợp tổng hợp toàn cục và trọng số kênh.*

Ngày 20 tháng 2 năm 2026, Minh không mở đầu cuộc họp sprint bằng một slide về Swin. Anh mở architecture card của F-19, kéo tới cột “điều kiện chụp”, rồi đặt ngón tay lên một ô trống.

“Nếu cùng một loại vết đi qua hai điều kiện chiếu sáng,” anh nói, “có thể các kênh đặc trưng cần được tăng giảm khác nhau theo từng ảnh. Ta có thể thử một cơ chế tái cân bằng kênh trước khi nói tới một kiến trúc hoàn toàn mới.”

Anh nói “có thể”, không nói “F-19 là như vậy”. Hồ sơ vẫn chỉ có crop đánh dấu, không có ảnh đầy đủ, prediction, nhãn tham chiếu, checkpoint hay khóa nối với lần chạy. Tôi ghi điều kiện đó lên bảng.

“Đây là một gate phụ thuộc đầu vào, một mạng lớn hơn, hay chỉ là cách dữ liệu đổi mà ta chưa đối chiếu?” tôi hỏi.

Linh kéo ghế lại gần. “Muốn biết, trước hết phải tách ba việc. Một là cơ chế có thể làm gì. Hai là nó tốn bao nhiêu. Ba là nó có giúp dữ liệu của ta không. Đừng dùng câu trả lời của việc thứ nhất để nhảy sang việc thứ ba.”

## Từ bản đồ đặc trưng đến một vector gate

Ta bắt đầu từ một tensor đặc trưng `U` có kích thước `H×W×C`. Mỗi kênh là một mặt phẳng không gian; cùng một kênh có thể phản hồi với một hướng cạnh, một kết cấu hoặc một tổ hợp đã học. Squeeze-and-Excitation (SE) tạo một mô tả toàn cục bằng cách lấy trung bình theo hai trục không gian cho từng kênh: `z_c = (1/(H·W)) Σ_i Σ_j u_c(i,j)`. Sau bước này, mỗi kênh còn một số vô hướng; vị trí cụ thể đã bị nén đi.

Minh vẽ bốn ô vuông lên bảng rồi thu mỗi ô thành một chấm. “Nếu kênh thứ ba có các giá trị cao ở nhiều vị trí, `z_3` cao. Nhưng ta không còn biết chúng nằm ở đâu.”

Đúng vậy. Squeeze không phải phép tìm một pixel quan trọng nhất, cũng không phải bản đồ attribution. Nó là một thống kê tóm tắt để một phần nhỏ của mạng có thể nhìn thấy cường độ tổng thể của các kênh. Vì descriptor này phụ thuộc vào `U`, hai ảnh đi qua cùng checkpoint có thể cho hai vector `z` khác nhau.

Excitation nhận `z` và tạo lại một vector có `C` phần tử. Với reduction ratio `r`, hai lớp fully connected tạo bottleneck `C → C/r → C`:

```text
s = sigmoid(W₂ · ReLU(W₁ z))
```

ReLU cho phi tuyến ở nút thắt; sigmoid đưa mỗi phần tử đầu ra về khoảng từ 0 tới 1. `W₁` nén số chiều, `W₂` mở lại về số kênh ban đầu. Các gate không bị buộc phải chọn đúng một kênh: nhiều kênh có thể cùng được tăng hoặc giảm. `r` càng lớn thì bottleneck càng hẹp, thường ít trọng số hơn nhưng có thể giới hạn năng lực của phép tái mã hóa.

Huy hỏi: “Vậy mỗi ảnh có một bộ trọng số mới à?”

“Không,” tôi đáp. “`W₁` và `W₂` là trọng số học được, giữ nguyên sau khi huấn luyện. Cái thay đổi theo ảnh là `z`, rồi `s` được tính từ `z`. Đây là hàm của đầu vào dùng chung một tham số, không phải một bảng trọng số được tải lại cho từng ảnh.”

Bước cuối scale từng mặt phẳng: `ũ_c(i,j) = s_c · u_c(i,j)`. Một scalar của kênh được áp dụng tại mọi vị trí của kênh đó. Paper gọi đây là channel-wise recalibration và channel attention; xét đúng phép toán, SE không tạo ma trận tương tác giữa mọi vị trí hay token, không tự thực hiện spatial self-attention. Nó tổng hợp thông tin không gian vào `z`, rồi điều chỉnh cường độ theo kênh.

Đây là lý do tôi gạch chân chữ *theo kênh*, không viết “mô hình biết chỗ nào đáng chú ý”. Một gate 0,8 cho kênh không nói vị trí nào trong mặt phẳng đáng tin hơn; nó chỉ nhân cả mặt phẳng với 0,8 ở bước scale. Cách đặt block cũng là lựa chọn kiến trúc: paper mô tả vị trí sau biến đổi trong VGG, Inception và nhánh residual, chứ không có một vị trí duy nhất đúng cho mọi mạng.

Minh nhìn lại card. “Nếu cơ chế chỉ thay cường độ kênh, nó vẫn có thể hữu ích khi điều kiện chụp đổi.”

“Có thể,” Linh nói. “Nhưng câu đó là giả thuyết. Cơ chế đầu vào-phụ thuộc không đồng nghĩa với robustness.”

## Đếm trước khi hứa

Minh đề nghị dựng một script Python thuần thư viện chuẩn ngay trong buổi họp. Anh muốn nhìn thấy đường đi squeeze → excitation → scale và đếm đúng chi phí trước khi xin một ablation. Chúng tôi kiểm tra cấu hình tay, không dùng dữ liệu dự án, rồi chạy script. Stdout của lần chạy thành công được lưu trong artifact; một lần chạy lặp cho stdout giống từng byte, với `cmp` trả mã 0.

Với một stage có `N_s` block, mỗi block có `C_s` kênh, hai FC không tính bias cần `2 C_s²/r` trọng số. Cộng mọi stage, overhead trọng số là

`(2/r) · Σ_s N_s · C_s²`.

Nếu FC có bias, mỗi block cộng thêm `C_s/r + C_s`; đó là tham số, không phải trọng số. Phân biệt này quan trọng khi đọc architecture card: “weights” và “parameters including bias” không phải cùng một cột.

Với cấu hình ResNet-50-like `(N,C) = (3,256), (4,512), (6,1024), (3,2048)`, script cho các số sau. Ở `r=4`, có **10,059,776 weights** và **18,880 bias**; `r=8` có **5,029,888 weights** và **16,992 bias**; `r=16` có **2,514,944 weights** và **16,048 bias**; `r=32` có **1,257,472 weights** và **15,576 bias**. Đây là phép đếm số nguyên trên cấu hình giả định, không phải kích thước đã xác nhận của model dự án.

Tôi kiểm tra một block nhỏ hơn để tránh bị mê hoặc bởi tổng lớn. Với `C=256, r=16`, bottleneck có 16 đơn vị. Hai ma trận FC có `256×16 + 16×256 = 8,192 weights`; bias là `16+256=272`, nên tổng tham số gồm bias là **8,464**. Trên feature map `14×14×256`, phép scale cần **50,176** phép nhân scalar. Hai FC cần **8,192 MAC mỗi ảnh** theo quy ước đang dùng.

Huy lấy bút tính đối chứng: một convolution `3×3`, từ 256 kênh tới 256 kênh, trên lưới `14×14`, stride một và padding giữ kích thước, có `14×14×256×256×9 = 115,605,504 MAC`. Con số này làm phần FC của SE trông rất nhỏ trong phép đếm đó, nhưng không được đọc thành “SE chắc chắn nhanh”. Pooling, scale, kernel backend, bộ nhớ và đường đi quanh model chưa nằm trong tỷ lệ đơn giản ấy.

Linh khoanh bốn từ trên bảng: **parameters**, **MAC/FLOPs**, **latency**, **peak memory**. Parameters là số giá trị học được. MAC/FLOPs là quy ước đếm phép toán trên shape cụ thể; FLOPs còn tùy việc một phép nhân và một phép cộng được đếm riêng hay gộp. Latency là thời gian dưới protocol, backend, dtype, batch, warmup và thiết bị cụ thể. Peak memory là đỉnh bộ nhớ của phạm vi đo, phụ thuộc vòng đời tensor, bản sao và workspace. Hai cột đầu có thể tính từ cấu hình; hai cột sau cần chạy và đo.

Paper SENet có một phép đo thật trong điều kiện của họ: forward+backward minibatch 256 trên server tám NVIDIA Titan X là 190 ms cho ResNet-50 và 209 ms cho SE-ResNet-50; CPU inference ở 224×224 là 164 ms và 167 ms. Đó là timing của phần cứng và protocol được báo trong paper, không phải latency của thiết bị ở điểm kiểm tra.

Huy thêm một dòng vào card: “Không suy latency từ MAC.” Anh cũng ghi “chưa đo peak memory”. Lab hôm nay không tải model, không chạy kernel convolution, không đo accuracy, latency, peak memory hay năng lượng của dự án.

## Nhìn thấy gate, nhưng không gán công lao cho nó

Check B của script dùng tensor tổng hợp `C×H×W = 4×4×4`, mỗi mặt phẳng kênh hằng với giá trị 1, 2, 3, 4. `r=2`; các ma trận `W₁`, `W₂` và bias bằng 0 được đặt tay, chưa huấn luyện. Với gain 1, descriptor là `[1,2,3,4]`, ReLU ở bottleneck là `[1,4]`, gate là **[0.731059, 0.982014, 0.268941, 0.017986]**. Với gain 1,5, descriptor thành `[1.5,3,4.5,6]`, ReLU là `[1.5,6]`, gate thành **[0.817574, 0.997527, 0.182426, 0.002473]**.

Artifact ghi nhãn nguyên văn: **“simulated mechanism illustration, untrained hand-set weights; not evidence of benefit, not project data”**. Hai hàng này chỉ cho thấy một hàm gate cố định nhận descriptor khác thì trả gate khác. Chúng không cho thấy mạng đã học gate hữu ích, không cho thấy illumination chỉ đổi biên độ feature, và không nói gì về F-19.

Minh nhìn các số rồi cười: “Kênh bốn bị giảm mạnh.”

“Trong đồ chơi này,” Linh sửa. “Ta đã chọn `W₂` để nó như vậy. Nếu đổi trọng số tay, kết quả đổi. Nếu huấn luyện trên dữ liệu khác, phân bố gate có thể khác nữa.”

Tôi ghi thêm một cảnh báo: sigmoid nằm trong đoạn từ 0 đến 1 ở ví dụ, nhưng ý nghĩa của một gate không phải nhãn nguyên nhân. Nó là một trung gian của checkpoint và input cụ thể. Muốn nói kênh nào đóng góp cho quyết định, vẫn cần target, layer, run, control và provenance; một vector gate tự nó không phải chứng minh nhân quả.

## “Mạng lớn hơn” là một can thiệp khác

Minh chuyển sang EfficientNet vì muốn biết liệu đề xuất SE có bị lẫn với việc tăng quy mô model. Trong compound scaling, ta giữ một baseline rồi điều chỉnh đồng thời depth, width và resolution theo một núm `φ`: `d=α^φ`, `w=β^φ`, `r=γ^φ`. Vì chi phí convolution xấp xỉ tuyến tính theo depth, bình phương theo width và bình phương theo resolution, FLOPs được mô hình hóa gần `d·w²·r²`; paper đặt ràng buộc `α·β²·γ² ≈ 2` để mỗi bước tài nguyên xấp xỉ gấp đôi.

Với các hệ số tìm cho baseline EfficientNet-B0 trong paper, `α=1.2`, `β=1.1`, `γ=1.15`, tích là **1.92027**, gần 2 chứ không bằng đúng 2. Tính trên số thực trước khi làm tròn cấu hình, Check C cho `φ=0` factor 1; `φ=1` factor **1.92027**; `φ=2` **3.68744**; `φ=3` **7.08087**. Ở mốc resolution lý tưởng 224, các giá trị gần nhất là 224, 258, 296 và 341 pixel.

Tính trực tiếp `(1.2×1.1²×1.15²)^3` cho giá trị 7.080874 trước khi làm tròn.

Compound scaling là cách phân bổ tài nguyên giữa ba chiều trên một baseline. Nó không phải gate tùy từng ảnh. `φ` được chọn ở cấp cấu hình model; ảnh đầu vào không làm `φ` đổi trong lúc inference. EfficientNet-B0 cũng là một baseline cụ thể gồm MBConv và SE, được tối ưu theo mục tiêu FLOPs/accuracy trong thiết lập paper; tác giả nói rõ FLOPs không đồng nhất với latency phần cứng. Hệ số không phải hằng số tối ưu cho mọi kiến trúc, dataset hay thiết bị.

Tôi viết một ví dụ bằng lời để giữ hai ý tưởng khỏi trộn vào nhau. Nếu ta tăng `φ` từ 1 lên 2, toàn bộ cấu hình có thể sâu hơn, rộng hơn và nhận ảnh độ phân giải cao hơn theo các multiplier đã chọn. Cùng một ảnh đi qua model `φ=2` vẫn dùng các trọng số của model đó; không có vector gate mới được suy ra từ ảnh để thay đổi số lớp hoặc số kênh của model trong lúc chạy. Ngược lại, trong SE, shape của backbone không đổi giữa hai ảnh; chỉ các hệ số `s` trong lần forward hiện tại đổi theo descriptor.

Minh ghi hai cột “can thiệp ở cấp model” và “điều kiện hóa ở cấp input”. Một phép so sánh compound scaling phải hỏi: tăng tài nguyên có mua được accuracy hoặc robustness nào trong cùng protocol không? Một phép so sánh SE phải hỏi: với cùng backbone và recipe, gate theo input có đạt estimand đã khóa không? Nếu thay cả `φ` lẫn SE cùng lúc, ta không còn biết khác biệt đến từ chiều sâu, độ rộng, độ phân giải hay gate. Đây là lý do Linh yêu cầu các arm ablation chỉ khác ở SE và tách mọi thử scaling thành một câu hỏi khác.

Tôi cũng ghi chú về sự hấp dẫn của các con số phần trăm. Paper báo SE-ResNet-50 từ khoảng 3,86 lên 3,87 GFLOPs ở cấu hình 224×224 và thêm xấp xỉ 2,5 triệu trọng số; đó là báo cáo của cấu hình paper, không phải overhead đã đo trên architecture card của chúng tôi. Số timing 190/209 ms trên tám Titan X và 164/167 ms CPU càng nhắc rằng cùng một phép toán có thể có chi phí khác trên backend khác. Khi Huy profile thiết bị, anh sẽ phải khóa cả phạm vi đo: model-only không bao gồm decode và resize; end-to-end thì có. Không được đặt hai số ấy cạnh nhau như cùng một loại latency.

Huy hỏi liệu có thể coi `φ=3` là “gấp tám lần thời gian”. “Không,” tôi nói. `2^φ` chỉ là mốc xấp xỉ tài nguyên theo mô hình FLOPs của paper. Làm tròn số kênh, số lớp và resolution làm model thật lệch khỏi số lý tưởng; kernel, backend và memory traffic lại quyết định thời gian chạy.

## Đề xuất phép thử, chưa phải kết quả

Linh mở một tài liệu trống và đặt tên cho can thiệp trước khi đặt tên cho metric. Baseline phải khóa backbone, preprocessing, optimizer và schedule, batch, seed list, quy tắc chọn checkpoint, split theo đơn vị triển khai, threshold và protocol. Các arm chỉ khác ở SE: thêm tại stage 2, stage 3, stage 4, và stages 2–4 nếu ngân sách cho phép. `r=16` là điểm bắt đầu để kiểm tra, không phải giá trị tối ưu được mặc định.

“Falsifier của tôi đi trước kết quả,” Linh nói. “Đăng ký mức cải thiện tối thiểu có ý nghĩa. Báo metric chính và metric theo từng condition slice đã định trước, bất định theo đơn vị độc lập. Nếu khoảng bất định của khác biệt theo condition loại trừ mức tăng tối thiểu, hoặc chất lượng tăng nhưng vượt ngân sách latency/memory đã khóa, giả thuyết ‘SE có lợi cho dự án trong điều kiện này’ không đạt.”

An hỏi bản cập nhật sprint sẽ hứa gì. Tôi trả lời: “Hứa một protocol có thể bác bỏ giả thuyết, không hứa một điểm accuracy.” Huy giữ việc profile model-only và end-to-end latency, peak memory trên thiết bị đích với dtype, batch, warmup, repetitions, preprocessing, driver và phạm vi memory được khóa. Minh giữ việc truy lineage và architecture card. Linh giữ quyền đánh dấu kết quả là không phân định nếu provenance hoặc metadata thiếu.

Chúng tôi đã học được một phân biệt hữu ích: SE cho CNN một cách tạo descriptor toàn cục rồi tái cân bằng cường độ theo kênh; compound scaling phối hợp depth, width và resolution để dựng các cấu hình lớn hơn. Cả hai đều làm khẩu hiệu “CNN chỉ nhìn cục bộ” trở nên quá thô, nhưng không trả lời tại sao validation của dự án khác với những ca bị gọi là bỏ sót. Không có số nào trong lab nói SE sẽ sửa F-19.

Khi cuộc họp gần kết thúc, Minh lại nhìn ô “điều kiện chụp” còn trống. “Nếu validation và điều kiện nội bộ không cùng loại,” anh nói, “thì ta đang hỏi gate sai câu hỏi.”
