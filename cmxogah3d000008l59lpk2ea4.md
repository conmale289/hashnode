---
title: "Chương 12. Phép chập nhìn gì"
datePublished: 2026-12-15T08:39:37.915Z
cuid: cmxogah3d000008l59lpk2ea4
slug: ch-ng-12-ph-p-ch-p-nh-n-g
tags: artificial-intelligence, machine-learning, healthcare

---

Minh nhắn tôi lúc 8 giờ 47 phút sáng: “Anh Sơn, em nghĩ em đã làm hỏng convolution.”

Tôi đang mở bản manifest còn dang dở của phần 11. Trên màn hình vẫn là những cột chúng tôi chưa dám gọi là sạch: object, acquisition, pixel transform, label provenance. ASCLEPIUS chưa có image model, chưa có score ảnh, và càng chưa có clinical result. Tin nhắn của Minh vì thế không thể là một lỗi nhỏ trong một sản phẩm đã sẵn sàng. Nó là lời mời bước vào căn phòng mà chúng tôi chưa được phép gọi tên là phòng chẩn đoán.

Minh xuất hiện với notebook trên tay và hai ô cửa sổ đặt cạnh nhau. Cùng một pattern synthetic, cùng shape sau bước chuẩn hóa trong fixture, nhưng khi dịch pattern một pixel, feature map đổi mạnh. Ở map thứ hai, response gần biên còn lớn hơn ở giữa.

“Em đổi framework à?” tôi hỏi.

“Chưa. Em chỉ đổi indexing trong notebook để kiểm tra. Nhưng nhìn nó giống như kernel thích biên. Hoặc em đảo kernel sai. Hoặc preprocessing sai. Hoặc…”

“Hoặc em đang hỏi một feature map câu hỏi mà nó không có quyền trả lời.” Lan đặt cốc nước xuống. “Đây là ảnh mô phỏng hay ảnh bệnh nhân?”

“Fixture tổng hợp.”

“Vậy câu trả lời đầu tiên phải là: nó đang phản ứng với input và cấu hình nào. Chưa phải nó nhìn thấy bệnh gì.”

Câu nói ấy kéo chúng tôi trở lại phần 11. Một tensor không tự sinh ra từ chữ “ảnh”. Trước đó là object, decoder, decoded samples, modality transform, window, normalization và một contract chưa khóa. Nếu hai tensor cùng kích thước nhưng khác đơn vị hoặc range, CNN có thể làm đúng phép tính trên hai thứ khác nhau về ý nghĩa. (Nguồn 109; 111; 112)

Tôi bảo Minh không sửa code vội. Chúng tôi viết lên bảng bốn câu: input là gì, operation là gì, output có shape nào, và con số này được phép nói tới đâu.


![Phần trên: ảnh 6×6 có một cạnh dọc, kernel 3×3 và feature map 4×4 với số cụ thể; cửa sổ được đánh dấu cho tổng tích bằng 6. Phần dưới: một ảnh tổng hợp 16×16 có vết sáng, bốn kernel 3×3 mà CNN nhỏ học được và bốn feature map tương ứng; trường nhìn tăng 3, 4 rồi 8 pixel qua conv, pool, conv.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c747620e-26fb-4e6a-b2f7-92ad34d36864.png)

*Hình 12. (a) Phép chập tính tay từng bước. (b) Bốn kernel CNN học được trên ảnh tổng hợp và feature map của một ảnh; trường nhìn của nơ-ron ở lớp thứ hai là 8×8 pixel. Ảnh là dữ liệu tổng hợp, không phải ảnh bệnh nhân.*

## Một feature map bắt đầu từ tensor

Trong ví dụ nhỏ, tôi dùng tensor một kênh

$$X \in \mathbb{R}^{C \times H \times W},$$

trong đó $C$ là số channel, $H$ là chiều cao và $W$ là chiều rộng. Khi có batch, nhiều thư viện dùng quy ước $(N,C,H,W)$: $N$ là số phần tử trong batch. Đó là convention của Conv2d được PyTorch mô tả trong API; cùng tài liệu mô tả phép toán 2D đơn giản bằng cross-correlation hợp lệ, không tự động đảo kernel như định nghĩa convolution toán học. (Nguồn 109)

“Vậy chữ convolution trong tên layer có thể không phải convolution theo nghĩa toán học?” Minh hỏi.

“Đúng. Ta phải đọc convention, không đọc tên.”

Tôi vẽ ma trận 4×4, mỗi ô là một số khác nhau để vị trí không thể bị che lấp:

$$X=\begin{bmatrix}1&2&3&4\\\\5&6&7&8\\\\9&10&11&12\\\\13&14&15&16\end{bmatrix}, \qquad K=\begin{bmatrix}1&2\\\\3&4\end{bmatrix}.$$

Kernel bất đối xứng rất hữu ích: nếu ta đảo nó, kết quả có thể đổi. Với valid cross-correlation, cửa sổ đầu tiên là góc trên trái. Ô output tương ứng là

$$Y_{0,0}=1\cdot1+2\cdot2+5\cdot3+6\cdot4=44.$$

Nếu gọi convolution theo nghĩa toán học, ta đảo kernel theo cả hai chiều:

$$K^{\mathrm{flip}}=\begin{bmatrix}4&3\\\\2&1\end{bmatrix}.$$

Cùng cửa sổ ấy cho

$$Y^{\mathrm{conv}}_{0,0}=1\cdot4+2\cdot3+5\cdot2+6\cdot1=26.$$

Không có phép nào “đúng” nếu chưa nói convention. Cái sai là gọi hai kết quả khác nhau bằng cùng một nhãn rồi chỉ kiểm tra shape. Cross-correlation và convolution có đảo kernel là hai phép mà fixture local của chúng tôi cố ý tách ra bằng kernel bất đối xứng. (Nguồn 106; 109; 114)

Minh ghi vào notebook: “cell-level trace trước framework comparison”.

Tôi thêm bias $b$ và activation vào sơ đồ, nhưng khoanh chúng bằng nét đứt: trong một layer đầy đủ, output có thể là $\phi(Y+b)$; ở đây ta phải biết bias và activation có được bật hay không. Cũng vậy với dtype, range, channel order, padding và stride. Một output số đẹp không cứu được một input contract mơ hồ.

## Cửa sổ trượt và những hình dạng bị biến đổi

Với kernel vuông kích thước $K$, padding mỗi phía $P$ và stride $S$, công thức chiều cao trong trường hợp đơn giản là

$$H_{out}=\left\lfloor\frac{H+2P-K}{S}\right\rfloor+1,$$

chiều rộng tương tự. Công thức này là arithmetic, không phải lời hứa rằng một pipeline production đã dùng đúng tham số. Output shape phụ thuộc input, kernel, padding và stride; pooling cũng có arithmetic riêng. (Nguồn 106; 109; 110)

Với $H=W=4$, kernel 2×2: valid, stride 1 cho 3×3; valid, stride 2 cho 2×2; padding 1, stride 1 cho 5×5; padding 1, stride 2 cho 3×3. Các bảng này là simulated để người đọc có thể tự tính.

Trong fixture conv_lab.py, lần chạy repository-local đã quan sát đúng các shape trên cùng shape của hai pooling 2×2, stride 2. Run dùng CPython 3.15.2, Python standard library, không network, exit status 0; artifact là artifact thí nghiệm cục bộ (Nguồn 113; 114) Điều đó chỉ nói fixture đã thực hiện những phép kiểm được cài đặt trên ma trận tổng hợp. Nó không nói framework khác, CNN production, dữ liệu y tế hay ASCLEPIUS đã đúng.

“Padding 1 nghĩa là thêm một vòng số 0?” Linh hỏi.

“Trong cấu hình zero padding này, đúng. Nhưng ‘same’ không phải câu thần chú. Nó là tên của một quy ước về kích thước, có thể phụ thuộc stride và cách thư viện phân bổ phần thêm. Ta phải ghi explicit padding hoặc đọc API.”

Padding làm output có thể giữ kích thước, nhưng đồng thời tạo những cửa sổ chứa số 0 ở biên. Một kernel phản ứng với thay đổi cạnh ảnh có thể đang phản ứng với pattern, với zero padding, hoặc với cả hai. Vì thế tôi yêu cầu Minh so sánh cùng input và kernel qua valid, zero padding và vị trí dịch vào giữa. Không được gọi ô sáng ở biên là tổn thương.

Stride là khoảng nhảy của cửa sổ. Stride 1 lấy mẫu dày hơn; stride 2 bỏ qua nhiều vị trí hơn và thường làm giảm spatial resolution. Pooling cũng là một phép lấy mẫu hoặc tóm tắt. Max pooling 2×2 giữ giá trị lớn nhất trong cửa sổ; average pooling lấy trung bình. MaxPool2d có các tham số như kernel, stride, padding, dilation và ceil mode ảnh hưởng output shape theo API. (Nguồn 110)

Tôi đặt hai cửa sổ cạnh nhau. Với max pooling, một số cực đại có thể sống sót; với average pooling, năng lượng bị phân tán. Cả hai đều có thể hữu ích, nhưng không có phép nào tự ban cho biểu diễn tính bất biến hoàn hảo đối với dịch một pixel. Một response đổi sau dịch có thể là hệ quả của sampling, pooling hoặc boundary, chưa phải bug và càng chưa phải kết luận về robustness. (Nguồn 106; 110; 112)

## Receptive field: vùng nhìn theo hình học

Minh vẽ một ô output rồi nối nó về input. Tôi nói: receptive field lý thuyết là tập vị trí input có thể ảnh hưởng tới một output theo kiến trúc. Với một conv 3×3 stride 1, mỗi ô nhìn vùng 3×3. Sau pool 2×2 stride 2, vùng nhìn mở rộng và khoảng cách giữa hai tâm receptive field, gọi là jump, tăng.

Cách truy hồi gọn là bắt đầu $r_0=1$, $j_0=1$. Với layer có kernel $k$ và stride $s$:

$$r_l=r_{l-1}+(k-1)j_{l-1}, \qquad j_l=j_{l-1}s.$$

Trong fixture mô phỏng chuỗi conv3-s1 → pool2-s2 → conv3-s1, trace observed là $r=3$ sau layer đầu, $r=4$ và $j=2$ sau pooling, rồi $r=8$ và $j=2$ sau conv cuối. (Nguồn 113; 114) Đây là kiểm tra hình học của chuỗi layer trong code fixture. $r=8$ không phải “vùng tổn thương rộng tám pixel”, cũng không phải bằng chứng rằng một model đã học một dấu hiệu lâm sàng.

Linh gạch chân chữ “theoretical”. Một công trình về effective receptive field phân biệt vùng lý thuyết với phân bố ảnh hưởng thực tế của gradient bên trong vùng. Research của chúng tôi chỉ xác nhận abstract của nguồn đó, nên không ghi các định lượng architecture cụ thể. (Nguồn 107)

“Có nghĩa là overlay receptive field chỉ cho biết nơi có thể ảnh hưởng?” cô hỏi.

“Đúng. Muốn biết mức ảnh hưởng thực tế cần model, weights, input và một phép đo phù hợp. Mà ngay cả heatmap gradient cũng cần được diễn giải trong contract của nó.”

Tôi quay lại anomaly của Minh. Feature map đổi khi pattern dịch một pixel không còn bí ẩn duy nhất. Nó có thể là response local đúng với shared weights, nhưng location đã thay đổi tương quan với biên; stride có thể lấy các cửa sổ khác; pooling có thể bỏ một cực đại; range có thể đổi toàn bộ tích vô hướng. Ta phải tách các giả thuyết bằng controls, không chọn câu chuyện thuận tai.

## Shared weights không phải shared meaning

Một convolutional kernel được áp dụng lặp lại trên các vị trí. Thay vì học một bộ trọng số riêng cho mọi pixel, layer tái sử dụng cùng kernel trong nhiều cửa sổ. Local connectivity giới hạn mỗi output vào một vùng; parameter sharing giảm số tham số và tạo khả năng nhận ra một pattern ở nhiều vị trí. Đây là nền tảng phương pháp luận của convolutional network. (Nguồn 111)

Tôi đặt cùng một patch synthetic ở góc trên trái, giữa và gần góc dưới phải. Nếu không có boundary và sampling khác nhau, cùng weights tạo cùng kiểu phép tính tại mỗi vị trí. Nhưng “cùng kiểu phép tính” không có nghĩa “cùng response”: padding thay đổi cửa sổ, stride thay đổi vị trí lấy mẫu, và các layer trước đó có thể tạo context khác nhau.

“Vậy một kernel edge-like đang tìm cạnh?” Minh hỏi.

“Nó đang tính tích vô hướng với những giá trị khiến nó phản ứng giống một detector cạnh trong ví dụ này. ‘Cạnh’ là mô tả hình học của response, không phải nhãn bệnh. Nếu weights được học, ta còn cần biết học từ dữ liệu nào, transform nào, label nào, split nào, và kiểm tra nuisance nào.”

Lan quay màn hình về phía tôi. “Và nếu label maturity chưa khóa, đừng dùng câu ‘kernel phát hiện bệnh’ dù đó chỉ là caption.”

Tôi sửa caption thành: “kernel tạo response dưới input, transform, weights và cấu hình cụ thể.” Một feature map là hàm của những thành phần ấy. (Nguồn 109; 111; 112)

## Nhiều channel, nhiều map, một lineage

Minh tưởng tượng tensor chỉ là một tấm ma trận xám. Tôi thêm các lát channel lên bảng. Nếu $C_{in}=3$, kernel của một output channel có shape tương ứng với 3 channel và kích thước không gian của kernel. Nó lấy tổng đóng góp qua channel, rồi tạo một map. Nếu có $C_{out}=16$, ta có 16 output maps, thường được xếp thành tensor $(N,16,H_{out},W_{out})$ theo NCHW.

“Ba channel là RGB à?”

“Không được tự suy ra. Channel semantics phải đến từ object contract. Với ảnh y tế, một channel có thể là frame, modality, window hoặc thứ khác theo thiết kế. Shape chỉ là hình học; nó không chứng minh đơn vị hay ý nghĩa.”

Tôi viết công thức nhiều channel để Minh thấy vì sao một feature map không chỉ là một cửa sổ phẳng:

$$Y_{n,o,p,q}=b_o+\sum_{c=1}^{C_{in}}\sum_{i=0}^{K_h-1}\sum_{j=0}^{K_w-1}W_{o,c,i,j}\cdot X_{n,c,pS+i-P,qS+j-P}.$$ 

Các chỉ số ngoài biên phải được xử lý theo policy padding; trong ví dụ zero padding, chúng trở thành số 0. $o$ là output channel, $c$ là input channel, còn $p,q$ là tọa độ không gian. Một output channel có cả một lát kernel cho từng input channel, cộng tất cả đóng góp rồi cộng bias riêng của nó. Vì vậy, khi $C_{in}=3$ và $C_{out}=16$, số map đầu ra là 16 chứ không phải ba; còn “ba” có ý nghĩa gì vẫn là câu hỏi của object contract.

Minh nhẩm: “Nếu quên một channel, shape có thể vẫn hợp lệ trong một đoạn code khác nhưng số học đã đổi.”

“Đúng. Và nếu tráo thứ tự channel, không nhất thiết có exception. Có thể chỉ có một representation khác.”

Đây là lý do test phải lưu cả shape lẫn thứ tự: $(N,C,H,W)$ không giống $(N,H,W,C)$ chỉ vì bốn con số giống nhau. Một phép transpose có thể tạo tensor hợp lệ về mặt kiểu nhưng sai về semantic. Trong fixture phần này, chúng tôi chỉ kiểm một kênh và không được nâng kết quả đó thành kiểm tra nhiều channel, batch hoặc framework kernel semantics. (Nguồn 113; 114)

Activation cũng cần được đặt đúng chỗ. Nếu convolution tạo $z$ rồi ReLU tạo $a=\max(0,z)$, hai map có thể có cùng shape nhưng khác giá trị và khác gradient. Một ô âm của $z$ bị ReLU đưa về 0; gradient qua ô đó, trong trường hợp đơn giản, bị chặn. Nếu người đọc chỉ nhìn map sau activation, họ không còn thấy toàn bộ response tuyến tính trước đó. Nếu chỉ nhìn map trước activation, họ lại có thể bỏ qua biến đổi mà layer thực sự truyền sang phần sau. Vì vậy visual artifact phải ghi tên layer và trạng thái activation, không chỉ ghi “feature map”.

Lan khoanh chữ “sau activation”. “Nếu caption bỏ mất chi tiết này, người đọc sẽ tưởng màu sắc là thuộc tính của ảnh.”

“Và họ sẽ quên rằng màu sắc chỉ là mã hóa số,” tôi nói. “Nếu chưa có semantic được duyệt, màu nóng không được đóng vai dấu hiệu bệnh.”

Minh hỏi về pooling. Tôi lấy một cửa sổ có bốn giá trị $[2,5;1,4]$. Max pooling cho 5; average pooling cho $3$. Hai phép đều trả về một số, nhưng chúng giữ lại thông tin khác nhau. Max giữ một cực đại và vị trí chọn của nó; average giữ tổng hợp của cả cửa sổ. Khi truyền ngược, max thường đưa gradient về vị trí đạt cực đại, còn average chia gradient theo các phần tử theo quy tắc trung bình. Đây là cơ chế của phép tính, không phải bằng chứng rằng vị trí cực đại “quan trọng lâm sàng”.

Tôi ghi thêm một cột vào bảng: “đã mất”. Sau stride hoặc pooling, spatial resolution nhỏ hơn có thể làm mất chi tiết vị trí. Context theo receptive field có thể tăng, nhưng tọa độ chính xác không tự được bảo toàn. Đây là trade-off kiến trúc cần đo theo intended use; không được gọi nó là ưu điểm tuyệt đối. (Nguồn 106; 110; 112)

## Một phép kiểm phải có đường quay về

Linh kéo anomaly ra khỏi notebook và đặt lên bảng dưới dạng một chuỗi biến đổi. Cột đầu là pattern synthetic. Cột thứ hai là phiên bản sau scale và offset. Cột thứ ba là tensor. Cột thứ tư là output của operation. Cột cuối là caption mà người đọc nhìn thấy. Cô nói: “Nếu chỉ lưu cột cuối, mọi lỗi upstream biến thành câu chuyện về model.”

Tôi đồng ý. Một kiểm tra lineage tối thiểu phải trả lời: input bytes hoặc fixture nào; decoder hoặc transform nào; dtype và range nào; channel order nào; kernel, bias, activation, padding và stride nào; weights version nào; output cell nào; và ai đặt tên cho visualization. Nếu không biết một mắt xích, trạng thái là unresolved. Không được lấp chỗ trống bằng một giả định có vẻ hợp lý.

Đây cũng là cách phân biệt một observed artifact với một simulated example. Output JSON của conv lab có command, môi trường, exit status và hash; vì vậy những con số summary của lần chạy được gọi là observed trong phạm vi artifact. Input matrix, kernel, target và epsilon vẫn là simulated vì chúng do fixture đặt. Cảnh Minh mang notebook, trái lại, là fictional. Ba lớp này có thể cùng xuất hiện trên một trang nhưng không được dùng lẫn vai trò. (Nguồn 113; 114)

Minh sửa phần đầu notebook thành ba nhãn lớn: fictional scene, simulated fixture, observed local run. Cậu thêm dòng “clinical meaning: not claimed”.

“Dòng đó không làm phép tính đúng hơn,” tôi nói.

“Nhưng làm người đọc khó nhầm hơn.”

“Đúng. Traceability không thay thế correctness, nhưng thiếu traceability thì correctness cũng không còn biết đang nói về cái gì.”

Tôi yêu cầu mỗi hình sau này có một chú thích nhỏ: tensor convention, shape, kernel size, padding, stride, dtype và nguồn của weights. Với hình receptive-field, phải ghi đây là vùng lý thuyết. Với heatmap activation, phải ghi layer và transform. Với bảng counterfactual, phải ghi đó là protocol nếu chưa có run artifact. Những chi tiết ấy hơi tẻ nhạt, nhưng chúng là phần khiến một hình có thể được kiểm tra lại thay vì chỉ được ngắm.

Đây là chỗ cảnh báo của Huy từ phần 11 trở lại, dù anh không có mặt trong phòng. Bytes có thể đi qua decoder, decoded samples, rescale, window, clipping và normalization trước khi thành tensor. Hai object có cùng $(C,H,W)$ vẫn có thể chứa range khác nhau. Nếu kernel linear, đổi scale và offset đổi response; nếu thêm ReLU, các response âm bị cắt. Shape pass không phải semantic pass.

Linh đề xuất fixture counterfactual: giữ pattern, đổi scale; giữ scale, đổi offset; giữ cả hai, thay clipping và normalization. Tôi ghi protocol vào bảng “cần chạy”, không ghi “đã chứng minh”. Vì input/object contract còn mở, mọi output của phép thử ấy vẫn là representation-only.

## Backpropagation: đường ngược của một con số

Minh muốn hiểu kernel đến từ đâu. Tôi vẽ một output scalar, mũi tên xuôi từ input qua cửa sổ và weights, rồi mũi tên ngược từ loss.

Với một cell đơn giản

$$y=\sum_{i,j}w_{i,j}x_{i,j}+b,$$

loss $L$ truyền gradient $\partial L/\partial y$ ngược lại. Chain rule cho

$$\frac{\partial L}{\partial w_{i,j}}=\frac{\partial L}{\partial y}x_{i,j}, \qquad \frac{\partial L}{\partial x_{i,j}}=\frac{\partial L}{\partial y}w_{i,j}.$$ 

Với nhiều output cells, cùng weight xuất hiện ở nhiều vị trí nên gradient theo weight là tổng đóng góp từ các cửa sổ dùng weight đó. Đó là mặt toán học của shared weights trong backpropagation. Pooling có đường truyền gradient khác nhau: max pooling thường truyền qua vị trí đạt cực đại trong cửa sổ, còn average pooling phân phối đóng góp theo quy tắc trung bình. Activation thêm đạo hàm của chính nó vào chuỗi chain rule. (Nguồn 111)

Tôi không kể chuyện training đã diễn ra. Fixture local chỉ dùng loss bình phương nửa tổng trên output 2×2, tính analytic kernel gradient rồi so với finite difference với $\epsilon=10^{-6}$. Maximum absolute error observed là khoảng $1.7062\times10^{-11}$, dưới ngưỡng $10^{-8}$ trong fixture. (Nguồn 113; 114) Đây là kiểm tra đạo hàm của code tại một điểm trên input tổng hợp; nó không chứng minh optimizer hội tụ, learned weights tốt, generalization, robustness hay clinical meaning.

Minh gật đầu, rồi hỏi câu nguy hiểm nhất bằng giọng vô tình: “Nếu gradient khớp, mình có thể tin feature map không?”

“Tin nó đã tính đúng phép tính được kiểm tra. Không tin nó tự giải thích target. Gradient check xác nhận một quan hệ số học; nó không biến label thành reference standard.”

Lan cười rất nhẹ. “Cuối cùng em đã hỏi đúng chủ ngữ.”

## Một map đẹp có thể kể sai câu chuyện

Chúng tôi đặt sáu giả thuyết cạnh nhau. H1 là indexing hoặc convention: kiểm từng cell với kernel bất đối xứng. H2 là padding: đổi policy nhưng giữ mọi thứ khác. H3 là stride/pooling: so sánh sampling và spatial resolution. H4 là range và normalization: giữ pattern, thay transform. H5 là shared weights và boundary: lặp patch ở nhiều vị trí. H6 là shortcut: xóa marker mô phỏng, dịch pattern, đổi nuisance factor và nhóm theo acquisition-like strata nếu fixture có metadata.

Các phép kiểm ấy chưa phải kết quả shortcut của ASCLEPIUS. Chúng là protocol phân biệt giả thuyết. Nguồn về visualization của convolutional networks hỗ trợ việc xem intermediate feature như một công cụ chẩn đoán behavior của model, nhưng không cấp clinical explanation, causal proof, calibration, fairness, performance hay utility. (Nguồn 108; 112)

Tôi viết ba cột: “đã biết”; “cần chạy”; “không được suy ra”. Đã biết là fixture đã kiểm shape, convention và gradient tại cấu hình của nó. Cần chạy là cell-level regression, transform sensitivity, nuisance ablation và visual lineage. Không được suy ra là kernel mang dấu hiệu bệnh, heatmap là label, hay local fixture là clinical validation.

Minh nhận cell-level và shape/config checks. Linh nhận nuisance, ablation và grouping questions. Lan giữ interpretation boundary. Tôi nhận việc nối input contract tới visual artifact. Tuấn, lúc ghé qua hỏi milestone, chỉ nghe được một câu: “Mốc hiện tại vẫn là representation review; nếu artifact thiếu, intake-audit review queue chưa đóng.”

Không ai chọn architecture chỉ vì một hình sáng.

## Từ tensor quay lại đối tượng

Tôi yêu cầu Minh vẽ lineage thành một dòng có mũi tên:

$$\text{object contract} \rightarrow \text{decoded/normalized tensor} \rightarrow \text{layer config + weights} \rightarrow \text{feature map} \rightarrow \text{interpretation boundary}.$$ 

Mỗi mũi tên phải giữ input hash, transform version, shape, dtype, range, config và environment khi có artifact thật. Nếu một field chưa biết, nó phải hiện là unresolved. Feature visualization có thể giúp phát hiện shape mismatch, preprocessing sensitivity hoặc boundary artifact; nó không thay reference standard, patient-level split, calibration, privacy review hay prospective study. (Nguồn 108; 112; 115)

Minh đóng notebook rồi lại mở ra. “Em vẽ heatmap đẹp hơn nhé?”

Lan không trả lời ngay. Cô chỉ vào hai ô activation đang đỏ rực ở mép ma trận. “Đẹp theo contract nào? Đỏ là giá trị lớn, hay là nhãn mà em muốn người khác tin?”

Tôi nhìn lại bảng trắng. Phép chập không có đôi mắt. Nó có cửa sổ, weights, stride, padding, channel, transform và một đường truyền gradient. Câu “nó nhìn gì” chỉ có nghĩa sau khi ta nói rõ input nào đi vào, layer nào tạo ra map, và điều gì đã được kiểm chứng.

Tôi giao cho Minh gói visual feature-map đầu tiên: receptive-field overlay, một trace cell-by-cell, bảng so sánh padding/stride, lineage diagram và ma trận nuisance-check. Tất cả phải gắn nhãn synthetic hoặc observed đúng artifact; màu sắc không được mang semantic bệnh học.

Rồi tôi chốt lại yêu cầu cho nhóm: trước khi chấp nhận cách diễn giải một nhãn phân loại, phải xem visual feature map như một phép kiểm representation, kèm receptive field và lineage từ input đến activation; nó không chứng minh nhãn đúng.

“Trước khi tin vào cách giải thích nhãn,” tôi nói, “hãy cho tôi xem feature map đang nhìn gì.”

## Tài liệu tham khảo

- **[106]** Dumoulin V, Visin F. A guide to convolution arithmetic for deep learning. arXiv:1603.07285v2, 11 Jan 2018. https://arxiv.org/abs/1603.07285; https://arxiv.org/pdf/1603.07285. Retrieved 2026-12-13; Sections 1.1, 1.2, 2.1-2.4, 3, 4.1, 5.1; PDF pages as recorded in chapter research. Technical report supporting convolution, padding, stride, pooling and receptive-field arithmetic. It does not validate a production implementation or clinical meaning. (nguồn).
- **[107]** Luo W, Li Y, Urtasun R, Zemel R. Understanding the Effective Receptive Field in Deep Convolutional Neural Networks. arXiv:1701.04128. https://arxiv.org/abs/1701.04128. Retrieved 2026-12-13; abstract verified. Supports distinguishing theoretical and effective receptive field; only abstract was verified, so quantitative architecture claims are out of scope. (nguồn).
- **[108]** Zeiler MD, Fergus R. Visualizing and Understanding Convolutional Networks. arXiv:1311.2901. https://arxiv.org/abs/1311.2901. Retrieved 2026-12-13; abstract verified. Supports visualization as a diagnostic aid for intermediate features; it is not clinical explanation or disease evidence. (nguồn).
- **[109]** PyTorch torch.nn.Conv2d documentation, release 2.15: https://docs.pytorch.org/docs/2.15/generated/torch.nn.Conv2d.html. Retrieved 2026-12-13; signature, NCHW convention and cross-correlation formula checked. Official API reference for Conv2d tensor convention, parameters and cross-correlation behavior; version-specific and not a run validation. (nguồn).
- **[110]** PyTorch torch.nn.MaxPool2d documentation, release 2.15: https://docs.pytorch.org/docs/2.15/generated/torch.nn.MaxPool2d.html. Retrieved 2026-12-13; signature and output-size description checked. Official API reference for max-pooling parameters and output shape; it does not establish invariance or clinical interpretation. (nguồn).
- **[111]** Goodfellow I, Bengio Y, Courville A. Deep Learning. MIT Press, 2016, Chapter 9, official open-access HTML: https://www.deeplearningbook.org/contents/convnets.html. Retrieved 2026-12-13; sections by chapter heading. Methodological reference for local connectivity, parameter sharing, pooling and backpropagation; it provides no ASCLEPIUS training or clinical evidence. (nguồn).
- **[112]** Inference: a feature map depends on input, weights, transform, padding, stride, activation and implementation; activation visualization is not a label, causal explanation, performance or clinical utility evidence. Retrieval limits remain for abstract-only sources. (suy luận).
- **[113]** Observed deterministic repository-local CPython standard-library run of conv_lab.py covering cross-correlation/convolution, shape checks, pooling, receptive-field recursion and analytic versus finite-difference gradients. Fixture observations only. (quan sát cục bộ từ thí nghiệm).
- **[114]** Fixture-defined input matrix, asymmetric kernel, padding/stride configurations, pooling windows, layer sequence, loss target and finite-difference epsilon. Educational inputs, not images, patients, labels or learned weights. (mô phỏng).
- **[115]** Proposed representation-only interpretation boundary requiring input/transform/weight lineage and separate nuisance, grouping, label, privacy and intended-use review before claims beyond synthetic implementation behavior. (suy luận).
