---
title: "Chương 15. Cửa sổ trên một bức ảnh"
datePublished: 2026-12-15T08:39:54.053Z
cuid: cmxogatj2000002k8abhbhesh
slug: ch-ng-15-c-a-s-tr-n-m-t-b-c-nh
tags: artificial-intelligence, machine-learning, healthcare

---

![Bốn phần. (a) Lưới token 8×8 với cửa sổ 4×4 thường và cửa sổ dịch 2. (b) Nhãn vùng gốc sau cyclic shift: cửa sổ dưới phải chứa bốn vùng. (c) Mặt nạ attention 256 cặp của cửa sổ dưới phải, 192 cặp bị chặn. (d) Chuỗi tensor: 16×16×1, patch embed 8×8×16, stage 1 8×8×16, patch merging 4×4×32, stage 2 4×4×32. Chi phí attention giảm 4 lần so với toàn cục.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7400e447-3b55-45f3-8c0b-485bef450174.png)

*Hình 15. Cơ chế Swin trên lưới nhỏ: cửa sổ dịch cho token ở hai cửa sổ cũ nhìn thấy nhau, mặt nạ chặn các cặp không cùng vùng gốc sau cyclic shift, patch merging làm lưới thô dần và tăng kênh. Mặt nạ và tensor lấy từ mã đã chạy; mặt nạ được kiểm bằng attention tính trực tiếp theo vùng.*

## Một mask có thể thiếu thứ gì?

Sau khi demo segmentation bị hoãn, Minh không mang đến một điểm số mới. Cậu mang hai overlay đặt cạnh nhau trên màn hình: một mask synthetic vẫn có đường viền khá đẹp nhưng nuốt mất một vật thể nhỏ gần mép; fixture còn lại giữ gần như cùng texture cục bộ, chỉ đổi quan hệ giữa hai vùng cách xa nhau.

“Em nghĩ receptive field là nghi phạm,” Minh nói. “Nếu CNN nhìn từng vùng quá cục bộ, nó không biết hai vùng kia liên quan.”

Tôi mở manifest trước khi nhìn màu mask. Từ phần 14, chúng tôi đã biết một output hợp lý không tự chứng minh input đang ở đúng miền. Cũng vậy, một lỗi có vẻ “thiếu context” chưa chứng minh attention sẽ sửa được nó. Hai fixture này là trigger hư cấu cho architecture review; chưa có ảnh bệnh nhân, clinical target, model ASCLEPIUS hay kết quả so sánh thật.

Lan chỉ vào vật thể nhỏ. “Nếu patch đầu vào đã làm mất biên, attention có quan hệ với cái gì?”

Linh kéo bảng trắng lại gần và viết bảy dòng: thiếu quan hệ xa; mất chi tiết do patch; vị trí không được biểu diễn đúng; capacity hoặc recipe thắng thay cho attention; lỗi ở biên window; domain, label hoặc pipeline mới là nguyên nhân; và một output nhìn tự tin nhưng không đủ support để handoff.

“Một triệu chứng không nói nguyên nhân,” Linh nói. “Ta cần các cặp matched, shape audit và cùng protocol.”

Tuấn nhìn lịch milestone. “Vậy review này có chọn ViT hay Swin không?”

“Chưa,” tôi nói. “Nó chỉ được phép trả lời câu hỏi nào cần trả lời trước khi chọn.”

## Từ kernel cục bộ đến những mảnh ảnh

Convolution bắt đầu bằng một cửa sổ nhỏ trượt trên ảnh. Với kernel 3×3, một output tại vị trí (i,j) kết hợp vùng lân cận quanh vị trí ấy. Trong phép tính minh họa bị giới hạn này, những lớp kế tiếp mở rộng receptive field lý thuyết theo một quy tắc có thể kiểm bằng tay; nhưng receptive field lý thuyết và việc mô hình thật sự dùng tín hiệu trong vùng ấy là hai mệnh đề khác nhau (Nguồn 106; 107).

Một ví dụ đủ nhỏ để kiểm bằng tay: bắt đầu bằng một pixel có receptive field rộng 1. Mỗi lớp convolution 3×3, stride 1, không pooling, thêm 2 pixel vào mỗi chiều. Sau lớp thứ nhất, kích thước là 1+2=3; sau lớp thứ hai là 3+2=5; sau lớp thứ ba là 5+2=7. Python xác nhận chuỗi này là 1,3,5,7. Nếu chèn pooling stride 2, cách cộng phải nhân với jump hiện tại; không được dùng công thức rút gọn của ví dụ stride một. Đây là shape reasoning, chưa phải bằng chứng CNN sẽ thất bại trên D_long.

Minh vẽ một hình vuông nhỏ ở góc bảng. “Vậy ta tăng số lớp?”

“Có thể,” Linh đáp, “nhưng khi đó resolution, padding, compute và chi tiết biên cùng đổi. H1 phải so CNN hiện tại với một control có receptive field lớn hơn, còn H4 phải hỏi liệu capacity hoặc training recipe mới là thứ tạo ra khác biệt.”

ViT đi vào từ một cửa khác. Một ảnh có chiều cao H, chiều rộng W, số kênh C được chia thành patch vuông P×P. Mỗi patch có P²C giá trị, được flatten rồi chiếu tuyến tính vào vector kích thước D. Với phép chia hết, số patch là

$$N=\frac{H}{P}\frac{W}{P}=\frac{HW}{P^2}.$$

Với ảnh 224×224 và P=16, N=224/16×224/16=14×14=196. Với fixture 8×8 và P=2, N=4×4=16. Tôi kiểm cả hai bằng Python; kết quả không phụ thuộc vào cách viết phân số (Nguồn 137). Nếu có padding hoặc H,W không chia hết cho P, phải ghi quy tắc làm tròn và kích thước sau padding. Minh phát hiện một overlay trước đó dùng tọa độ ảnh gốc nhưng đọc token map sau padding. Một sai lệch nhỏ trong chỉ số có thể trông như lỗi attention.

Tokenization làm một việc hữu ích: biến lưới thành sequence để mỗi phần tử có thể tham gia vào phép tính chung. Nó cũng trả giá: chi tiết bên trong một patch không còn là các token riêng. Một vật thể nhỏ hơn patch, hoặc nằm đúng trên ranh giới giữa hai patch, có thể bị trộn vào vector patch và các kênh chiếu. Đây là lý do H2 cần sweep resolution và patch size, cùng strata cho vật thể nhỏ và biên; không thể nhìn một heatmap rồi tuyên bố chi tiết được bảo toàn (Nguồn 137).

Fixture local của nhóm là một phép kiểm hẹp. Script tạo grid tổng hợp 8×8, cắt P=2 và serialize thành 16 token; các vector bốn chiều là feature deterministic do người viết đặt, không phải embedding học từ ảnh. Run local observed ghi token đầu và cuối có giá trị trung bình tương ứng 0,0859375 và 0,9296875, row sum của softmax trong khoảng rất sát 1. Những điều đó mô tả implementation và fixture, không phải hành vi của một ViT (Nguồn 141; 143; 144; 142).

Lan khoanh vật thể nhỏ. “Nếu patch size thay đổi, hãy ghi cả output shape, mapping ngược về ảnh, boundary stratum và lý do review. Tôi không nhận câu ‘attention nhìn thấy nó’ khi không biết token nào chứa nó.”

Minh thêm vào manifest: input shape, channels, patch size, padding, token grid, config hash, normalization và provenance. Cậu không còn chỉ lưu mask cuối.

## Một token hỏi toàn bộ những token khác

Sơn ghi ba chữ lớn: Q, K, V.

Một sequence token X được chiếu thành query, key và value. Với một head, Q∈R^(N×d_k), K∈R^(N×d_k) và V∈R^(N×d_v). Tích QKᵀ có shape N×N: hàng i, cột j là mức tương hợp giữa query của token i và key của token j. Chia cho √d_k giúp scale điểm số trước softmax; attention của head là

$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V.$$ 

Softmax được áp theo từng hàng, nên các trọng số của một query cộng lại bằng 1 trong số học lý tưởng. Tôi dùng một vector 16 điểm số deterministic để kiểm: sau khi trừ maximum trước khi lấy mũ, tổng row là 1.0 trong Python. Điều này kiểm công thức và ổn định số học của ví dụ, không nói trọng số ấy “giải thích” ảnh (Nguồn 136; 141; 143).

Minh hỏi: “Vì sao phải chia căn?”

Nếu Q và K có nhiều chiều độc lập, tích vô hướng có phương sai tăng theo d_k. Khi điểm số quá lớn, softmax dễ bão hòa; khi quá nhỏ, phân bố có thể phẳng. Hệ số 1/√d_k là một thiết kế scale trong Transformer, không phải bảo đảm calibration. Trong ví dụ d_k=16, √d_k=4. Python xác nhận đúng giá trị này.

Multi-head attention không phải một attention duy nhất có tên mới. Với h head, mỗi head có các phép chiếu riêng, tính attention ở không gian con rồi nối các output lại và chiếu lần cuối. Nếu model có d_model=64 và h=4, một cách chia đều cho d_k=d_v=64/4=16; scale mỗi head là 4. Các head có thể học những quan hệ khác nhau theo dữ liệu và objective, nhưng “có nhiều head” không tự chứng minh một head đang nắm quan hệ lâm sàng nào (Nguồn 136).

Sau attention, encoder thường đặt residual connection, normalization và một MLP theo block. Những thành phần này giữ gradient và biến đổi biểu diễn; chúng cũng thêm tham số, memory traffic và các confound khi so với CNN. Nếu ViT được huấn luyện bằng recipe khác, có pretraining khác hoặc capacity khác, một chênh lệch không thể được gán nhân quả cho việc mỗi token nhìn xa (Nguồn 136; 139).

Giá của cái nhìn toàn cục nằm trong ma trận N×N. Với head dimension cố định, score matrix và việc nhân với V tăng theo O(N²d) ở mức attention; Transformer gốc nêu trade-off quadratic theo độ dài sequence và path ngắn giữa các vị trí (Nguồn 136). Trong fixture complexity của nhóm, ảnh 224×224, P=16 cho N=196, nên số cặp score toàn cục là 196²=38.416. Đây là phép đếm cặp, không phải latency. Python kiểm 38.416; nó không đo GPU, projection, memory traffic hay runtime (Nguồn 145).

Patch nhỏ làm N tăng theo 1/P². Nếu giữ 224×224 mà đổi P=16 thành P=8, token count thành 28×28=784, lớn gấp bốn; số cặp toàn cục thành 784²=614.656, lớn gấp mười sáu. Tôi ghi kết quả này lên bảng vì nó cho thấy vì sao “giữ chi tiết bằng patch nhỏ” không phải quyết định miễn phí. Đây vẫn là suy ra số học từ công thức, không phải báo cáo memory của ASCLEPIUS (Nguồn 137; 145).

Lan nhìn con số 614.656. “Và nếu vì sợ chậm mà đội quay lại patch lớn?”

“Thì H2 phải đứng cạnh H1,” tôi nói. “Quan hệ xa và spatial detail là hai câu hỏi. Không được giải một câu bằng cách âm thầm bỏ câu kia.”

## Vị trí không tự xuất hiện trong sequence

Nếu chỉ đưa cho encoder một túi token, hai token có cùng content nhưng đổi chỗ có thể bị đối xử giống nhau về cấu trúc sequence. Position embedding được cộng vào token để đưa thông tin vị trí vào biểu diễn; ViT dùng patch sequence và positional embedding trong thiết kế của mình (Nguồn 137).

Đây là điểm Minh muốn biến thành một checkbox. Linh không cho phép. “Vị trí nào? Tọa độ pixel, thứ tự row-major, khoảng cách spacing, orientation, hay vị trí tương đối trong window?”

Crop, resize và spacing có thể làm cùng một chỉ số token tương ứng với vùng vật lý khác nhau. Absolute position có thể phụ thuộc resolution và nội suy; relative position diễn tả chênh lệch giữa token; window-relative position thêm một hệ quy chiếu địa phương. Không có lựa chọn nào mặc định phù hợp với mọi ảnh, mọi modality hoặc mọi task. H3 vì thế cần matched pairs: giữ content, đổi translation hoặc crop; ghi spacing và orientation; rồi quan sát output, không chỉ điểm aggregate (Nguồn 137; 139).

Tôi vẽ hai lưới giống nhau, một lưới dịch sang phải. Nếu target bất biến theo translation nhưng preprocess cắt mất mép, thay đổi output có thể đến từ crop chứ không phải positional encoding. Nếu spacing đổi mà tensor shape giữ nguyên, model có thể nhận cùng một ma trận số nhưng ý nghĩa vật lý khác. Input contract phải nói điều đó trước architecture.

ViT cũng không phải lời hứa rằng dữ liệu ít là đủ. Nghiên cứu representation trên benchmark cho thấy tầng thấp và tầng cao có thể chịu ảnh hưởng khác nhau bởi quy mô pretraining; representation lớn và tầng cao trong setup nghiên cứu cần nhiều dữ liệu hơn để giống full-data representation (Nguồn 139). Kết quả ấy là bằng chứng phương pháp ngoài y khoa. Nó không cho ta một ngưỡng cohort, không chứng minh clinical generalization, và không biến fixture nhỏ thành dữ liệu đủ.

DeiT đưa distillation token vào cùng class token và patch tokens; token này học tín hiệu từ teacher trong một chiến lược teacher–student, với soft hoặc hard distillation tùy thiết kế (Nguồn 140). Đó là một candidate để nghiên cứu data efficiency, không phải giấy chứng nhận teacher đúng, student calibrated, hay nhãn y khoa đủ. Teacher có thể truyền bias; split theo patient hoặc study, external validation và subgroup analysis vẫn là các câu hỏi riêng.

Tuấn gạch chữ “data-efficient” trên slide. “Từ này dễ bị nghe thành ‘cần ít dữ liệu hơn cho bệnh viện’.”

“Vậy bỏ nó khỏi phần quyết định,” Lan nói. “Giữ nó trong danh sách giả thuyết có điều kiện.”

## Cửa sổ toàn cục và cửa sổ trượt

Swin bắt đầu bằng một thỏa hiệp khác. Thay vì để mọi token trong feature map tương tác với mọi token ở mọi layer, nó chia thành các window không chồng lấn và chạy window multi-head self-attention, W-MSA. Ở block kế tiếp, partition được shift để các window mới cắt qua biên cũ; đó là shifted-window MSA, SW-MSA. Patch merging giữa các stage tạo biểu diễn phân cấp. Paper mô tả cách này để chi phí attention tăng tuyến tính theo kích thước ảnh trong setup của kiến trúc, trong khi vẫn tạo liên kết giữa các window qua các block kế tiếp (Nguồn 138).

Tôi viết một ký hiệu ngắn: feature map có N token, window có M×M token. Nếu mỗi token chỉ score với các token trong window, số cặp trong abstraction là

$$N M^2,$$

thay vì N² của global attention. Với N=196 và M=7, 196×49=9.604, so với 38.416; tỷ lệ đếm là 4. Python kiểm cả hai phép nhân và tỷ lệ. Nhưng đây chỉ là cặp score: chi phí projection, số stage, patch merging, constants, memory access và phần cứng chưa được tính (Nguồn 145; 138).

Minh đặt một cửa sổ 2×2 lên token grid 4×4 của fixture. Sau cyclic shift âm 2 pixel, tức âm 1 token, có bốn window 2×2 token. Mask ngăn những cặp token không thuộc cùng vùng trước shift tương tác trong window mới. Run observed dựng mask ngay trên token grid, kiểm tra kích thước 4×4 khớp block attention, và ghi row sum sau mask vẫn là 1; mask đầu tiên có 12 entry token bị tắt (Nguồn 141; 143; 144). Con số 12 là trạng thái của fixture và coordinate system token, không phải định luật về mọi Swin implementation.

“Tại sao phải shift?” Minh hỏi.

Nếu window luôn đứng yên, các token ở hai phía biên có thể không gặp nhau trong cùng một block. Shift làm partition kế tiếp cắt qua biên trước, mở một đường giao tiếp cục bộ theo tầng. Nhưng đó không phải global attention ngay từ layer đầu. Một token chỉ nhận context theo đường đi của các block, stage và phép merging; boundary, padding, shape và mask đều có thể tạo hành vi khác nhau (Nguồn 138).

Lan đặt vật thể nhỏ đúng trên boundary. “Nếu nó mất ở bước đầu, những block sau có thể khôi phục thông tin không?”

“Không nên giả định,” Linh nói. “Phải tạo D_small-boundary, đổi patch/window và độ phân giải, rồi lưu cả mapping. Nếu chỉ có một heatmap trông đẹp, chưa đủ.”

Ở bảng so sánh, Linh để trống cột result. Các hàng là D_local, D_long, D_small-boundary, near-shift, novel-OOD và pipeline-fault. Cột bên cạnh ghi long-range pair, detail, shape contract, support/OOD, uncertainty, parameter, FLOP, memory, latency và handoff. Mọi ô có số đều phải chờ run artifact; mọi kết quả dự đoán được đánh dấu proposed.

Minh đề nghị ghi shape flow như một đường đi có thể replay: ảnh đầu vào $C\times H\times W$ thành patch tensor $(H/P)\times(W/P)\times(P^2C)$, rồi thành $N\times D$. Nếu thêm class token, sequence thành $(N+1)\times D$; nếu thêm distillation token, thành $(N+2)\times D$. Với ví dụ 224×224/P=16, patch tokens là 196; thêm class token là 197, thêm distillation token là 198. Python kiểm hai phép cộng này. Những con số nhỏ ấy quan trọng vì một mask hoặc positional table lệch một token có thể vẫn chạy mà gắn output vào sai vùng.

Trong Swin, shape không chỉ đổi ở chiều sequence. Window partition biến feature map thành các nhóm $M^2$ token; sau một stage, patch merging thường gom lân cận để giảm chiều cao và chiều rộng, đồng thời tăng số kênh theo quy tắc của implementation. Vì vậy phải lưu shape ở từng stage, window size, shift, padding và attention mask. “Có 4 window” trong fixture 4×4 token không có nghĩa mọi ảnh 4×4 đều có cùng mask: boundary policy và cách serialize có thể khác. Tôi yêu cầu output của replay ghi cả index token trước và sau partition, để reviewer không phải đoán từ một ảnh màu.

Linh thêm một kiểm tra âm tính: cố ý đổi thứ tự token hoặc normalization trong nhánh pipeline-fault. Nếu model output vẫn giống hệt, đó không phải robustness; có thể là test chưa tác động đến đường đi, hoặc output head đang bỏ qua thông tin bị đổi. Nếu output đổi, cũng chưa biết lỗi nằm ở architecture hay contract. Chỉ khi manifest, input bytes, transform, tensor range, token order và config hash được đối chiếu, nhóm mới được phép gọi đó là dấu vết của mismatch. Đó là lý do replay đứng trước benchmark.

Tuấn hỏi tại sao phải ghi FLOP nếu người dùng cuối chỉ thấy thời gian chờ. Tôi trả lời rằng FLOP là một control xấp xỉ, không phải latency. Hai model cùng FLOP có thể khác memory access, kernel fusion, batch size, precision và hardware. Ngược lại, một model có nhiều score pair hơn vẫn có thể chạy nhanh hơn trong một runtime cụ thể. Vì vậy protocol cần báo cả công thức, tensor shape, precision, hardware, batch, warm-up, số lần lặp và percentile latency nếu sau này thật sự đo. Hiện tại tất cả các cột runtime vẫn là not run.

## Một protocol công bằng hơn một khẩu hiệu

H1 nói CNN thiếu quan hệ xa. Để kiểm, nhóm cần matched pairs trong đó texture cục bộ giống nhau nhưng quan hệ giữa hai vùng thay đổi. Phải đặt CNN hiện tại cạnh CNN có receptive field lớn hơn và candidate attention, cùng snapshot, target, split, augmentation, seed policy, stopping rule và compute budget. Nếu chỉ attention thắng trong một fixture mà model có nhiều tham số hơn, H4 vẫn chưa được phân biệt. Đây là một design inference cho protocol, không phải kết quả đã chạy (Nguồn 137; 138; 139; 141).

H2 nói tokenization làm mất chi tiết. Nhóm sweep patch size hoặc resolution, chia lỗi theo object size và boundary, kiểm shape và aliasing. H3 nói vị trí không phù hợp. Nhóm dùng translation, crop, spacing và orientation pairs. H5 nói window là trade-off cục bộ–toàn cục. Nhóm đặt object qua window boundary, vẽ đường đi qua W-MSA/SW-MSA và so với global attention ở toy size an toàn. H6 nói domain, label hoặc pipeline mới là nguyên nhân. Mọi model phải nhận cùng replay manifest và cùng các domain strata của phần 14.

Linh viết hoa chữ **three questions**: long-range dependency, preservation of spatial detail, robustness under shift. “Không dùng một aggregate score để trả lời cả ba. Cũng không dùng attention visualization để trả lời uncertainty.”

Minh đề xuất hiện confidence bên cạnh attention map. Lan lắc đầu. “Một màu sáng không phải probability. Probability cũng không tự là support. Review packet phải có raw input, output, provenance, model/config, domain state, quality/OOD state, reason-to-review và người nhận.”

Tôi nối với phần 14: fixture shifted-site đã cho thấy một số lỗi vẫn đi cùng tín hiệu uncertainty thuận lợi; những record ấy chỉ nói về fixture synthetic, không nói architecture vision nào. Vì vậy phần 15 không được xóa bài học bằng một model mới. Score, uncertainty và support chỉ tạo candidate state continue, review, request-better-input hoặc hold; Lan mới xem workflow meaning. Chưa có threshold, PACS, clinical label, clinical reference hay deployment.

Tuấn sửa milestone ngay trong biên bản: “architecture comparison protocol pending shape/detail/domain/uncertainty artifacts.” Cậu hỏi nếu shape replay mismatch thì sao.

“Hold comparison, quay về contract,” tôi đáp.

“Nếu D_long cải thiện nhưng D_small-boundary kém?”

“Ghi trade-off. Candidate được giữ để review detail, không gọi là winner.”

“Nếu mọi model cùng kém ở novel-OOD?”

“Mở lại câu hỏi domain shift của phần 14. Architecture chưa giải quyết nó.”

Không ai nói ASCLEPIUS đã tìm thấy model tốt nhất. Chính sự không có kết luận đó là kết quả đúng của buổi họp: chúng tôi đã biến một trực giác về receptive field thành một chuỗi phép kiểm có thể thất bại, và giữ quyền dừng khi bằng chứng không đủ. Vì thế trạng thái của dự án sau buổi review chỉ là candidate protocol pending evidence (Nguồn 135; 141; 146).

## Cửa sổ kế tiếp

Cuối buổi, Minh mở một waveform ECG synthetic trên màn hình thử nghiệm. Hai đoạn tín hiệu cách nhau nhiều nhịp. Một timestamp bị thiếu; một cảnh báo đến muộn so với cửa sổ hiển thị.

“Em chỉ muốn minh họa,” cậu nói. “Nếu ảnh hỏi một token nhìn xa bao nhiêu, ECG hỏi một mẫu nhìn ngược bao nhiêu thời gian?”

Sơn nhìn waveform rồi nhìn manifest. “Và nếu sampling rate đổi, timestamp lệch, hoặc missingness không ngẫu nhiên, còn là cùng một câu hỏi không?”

Lan khép laptop. “Đừng gọi một cửa sổ thời gian là context cho đến khi biết nó đang đo thời gian nào.”

Trên màn hình, nhịp tiếp theo đến muộn một chút. Chúng tôi chưa có mô hình ECG, chưa có signal contract, cũng chưa có lý do để mang kết luận của ảnh sang chuỗi thời gian. Nhưng câu hỏi đã đổi hình: từ việc một token nhìn qua bao nhiêu patch, sang việc một mẫu phải nhìn ngược bao nhiêu thời gian — và điều gì xảy ra khi chính thời gian bị khuyết.

## Phòng thí nghiệm nhỏ: cửa sổ dịch và mặt nạ attention

`labs/l06_vit_swin` cài đặt từ đầu một ViT nhỏ (5.586 tham số) và một mô hình kiểu Swin (15.314 tham số) cho bài toán phát hiện tổn thương tổng hợp. Trên 400 ảnh kiểm tra cả hai đạt 0,9925; trên bài toán dễ này không có khác biệt nào để diễn giải. Phần có giá trị nằm ở các phép kiểm cơ chế. Với lưới token 8×8 và cửa sổ 4×4, attention toàn cục cần 4.096 cặp token còn attention theo cửa sổ cần 1.024 cặp, giảm bốn lần. Sau khi dịch cửa sổ hai token và cuộn vòng (cyclic shift), cửa sổ dưới phải chứa token từ bốn vùng gốc; mặt nạ chặn 192 trong 256 cặp của cửa sổ đó, và kết quả có mặt nạ trùng với attention tính trực tiếp theo từng vùng (sai khác tối đa 1,2×10⁻⁷). Patch merging đưa lưới từ 8×8×16 xuống 4×4×32.

Đây là kiểm tra tính đúng của cơ chế trên dữ liệu tổng hợp, không phải so sánh hiệu năng giữa hai họ mô hình.

## Tài liệu tham khảo

- **[106]** Dumoulin V, Visin F. A guide to convolution arithmetic for deep learning. arXiv:1603.07285v2, 11 Jan 2018. https://arxiv.org/abs/1603.07285; https://arxiv.org/pdf/1603.07285. Retrieved 2026-12-13; Sections 1.1, 1.2, 2.1-2.4, 3, 4.1, 5.1; PDF pages as recorded in chapter research. Technical report supporting convolution, padding, stride, pooling and receptive-field arithmetic. It does not validate a production implementation or clinical meaning. (nguồn).
- **[107]** Luo W, Li Y, Urtasun R, Zemel R. Understanding the Effective Receptive Field in Deep Convolutional Neural Networks. arXiv:1701.04128. https://arxiv.org/abs/1701.04128. Retrieved 2026-12-13; abstract verified. Supports distinguishing theoretical and effective receptive field; only abstract was verified, so quantitative architecture claims are out of scope. (nguồn).
- **[135]** Bounded interpretation from E164–E167: the random split overstates this fixture's shifted-site result; the named intensity/contrast augmentation does not improve this shifted-site fixture; and low ensemble variance does not prevent every wrong prediction. The augmentation observation is fixture-specific because acquisition shift was not augmented and there is no independent cohort. (suy luận).
- **[136]** https://arxiv.org/abs/1706.03762; PDF https://arxiv.org/pdf/1706.03762, retrieved 2026-12-13, pp.2-3 (§1-2), pp.5-7 (Table 1, §4), p.10 (§7) Vaswani et al., ‘Attention Is All You Need’ (2017). Retrieved with curl -L --max-time 20 and inspected with pdftotext -layout. Defines self-attention over sequence positions, presents Transformer, reports full self-attention O(n^2·d), constant sequential operations and constant maximum path length in Table 1, and discusses restricted attention. Limitations: NLP sequence-transduction experiments; not image or clinical evidence; architecture-level complexity does not establish medical performance, safety or deployment cost. (nguồn).
- **[137]** https://arxiv.org/abs/2010.11929; PDF https://arxiv.org/pdf/2010.11929, retrieved 2026-12-13, p.1 (abstract), pp.3-5 (§3.1), p.8 (§6.3) Dosovitskiy et al., ‘An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale’ (2020). Specifies patch tokenization, N = HW/P^2, linear projection, positional embeddings, limited image structure, and sequence-length trade-off as patch size decreases; reports attention distance analogous to CNN receptive-field size. Limitations: large-scale benchmark/pretraining and transfer study, not medical imaging; results do not establish clinical data sufficiency, interpretability or external validity. (nguồn).
- **[138]** https://arxiv.org/abs/2103.14030; PDF https://arxiv.org/pdf/2103.14030, retrieved 2026-12-13, pp.1-2 (abstract, §1, Fig.2), p.4 (§3.1, Eq.3) Liu et al., ‘Swin Transformer: Hierarchical Vision Transformer using Shifted Windows’ (2021). Describes local non-overlapping window attention, shifted partitioning for cross-window connections, hierarchical patch merging and linear complexity with image size in its setup; defines W-MSA and SW-MSA. Limitations: ImageNet/COCO/ADE20K benchmark and architecture study; metrics and efficiency do not transfer automatically to medical images, 3D data, scanner shift or clinical workflows. (nguồn).
- **[139]** https://arxiv.org/abs/2108.08810; PDF https://arxiv.org/pdf/2108.08810, retrieved 2026-12-13, p.1 (abstract), pp.4-5 (§3-4), pp.9-10 (Fig.12, §5.2) Raghu et al., ‘Do Vision Transformers See Like Convolutional Neural Networks?’ (2021). Analyzes ViT/CNN representations, early global aggregation, residual feature propagation and dataset-scale effects; Fig.12 reports higher layers/larger representations require more pretraining data to match full-data representations in the studied setup. Limitations: representation analysis on image-classification benchmarks, not medical validation; CKA/attention-distance findings are not causal explanations or clinical interpretability evidence. (nguồn).
- **[140]** https://arxiv.org/abs/2012.12877; PDF https://arxiv.org/pdf/2012.12877, retrieved 2026-12-13, p.1 (abstract), pp.6-7 (§4, Fig.2) Touvron et al., ‘Training data-efficient image transformers & distillation through attention’ (DeiT, 2020; ICML 2021 version). Presents ImageNet-only training, teacher-student distillation token, and soft/hard distillation; the token is added alongside class and patch tokens and learns from teacher outputs through attention. Limitations: ImageNet benchmark and method study, not clinical or medical-image evidence; teacher errors/bias, leakage, calibration, subgroup behavior and external validity remain untested. (nguồn).
- **[141]** Observed stdout artifact from a deterministic repository-local CPython standard-library run of attention_lab.py. The run computes patch tokenization, scaled dot-product self-attention, local windows, shifted-window masks, softmax row sums and illustrative pair-score counts. Inputs are synthetic; only this implementation's calculations and serialized output are observed. (quan sát cục bộ từ thí nghiệm).
- **[142]** Invented 8x8 scalar grid and deterministic four-dimensional patch features with P=2, yielding N=(H/P)(W/P)=16 tokens. The grid and token values are educational synthetic inputs, not an image, patient data, clinical signal, learned embedding or model output. (mô phỏng).
- **[143]** Observed fixture calculations: global and window attention softmax row sums range from 0.9999999999999999 to 1.0. The 8x8/P=2 fixture has 4 windows of 4 tokens after the deterministic cyclic shift; these values verify normalization and partitioning in this implementation only. (quan sát cục bộ từ thí nghiệm).
- **[144]** Observed shifted-window fixture: cyclic shift is -2 pixels (-1 token), the first 4x4 token-grid window mask contains 12 masked token-pair entries, and masked attention rows still sum to 1.0. This is a small masking fixture, not evidence about Swin model accuracy or behavior. (quan sát cục bộ từ thí nghiệm).
- **[145]** Observed arithmetic comparison for a 224x224, P=16 example: N=196, global pair-score count N^2=38416, and window pair-score count N*M^2=9604 for M=7 tokens per side, a 4.0 ratio in this count. Constants, projections, memory traffic and hardware runtime are intentionally not measured. (quan sát cục bộ từ thí nghiệm).
- **[146]** Bounded interpretation from E180-E184: patch tokenization turns a grid into N tokens; global pairwise attention grows with N^2 while fixed-size window attention grows with N*M^2 in the stated score-count abstraction; and shifted-window masking can preserve normalized rows after disallowing cross-region pairs. These are mathematical/implementation conclusions for the defined fixture, not claims of clinical utility or trained-model performance. (suy luận).
