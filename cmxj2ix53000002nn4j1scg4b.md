---
title: "Chương 2: Đường đi của một ảnh"
datePublished: 2026-12-11T14:15:26.491Z
cuid: cmxj2ix53000002nn4j1scg4b
slug: ch-ng-2-ng-i-c-a-m-t-nh

---

![Sơ đồ biến đổi hình dạng tensor từ ảnh thô HWC qua resize, chuẩn hóa, hoán vị kênh CHW đến batch NCHW](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/3562950a-75fa-4172-a9ee-b6d48c7ba68c.png)

*Đường đi tiền xử lý ảnh từ HWC uint8 sang tensor batch NCHW float32.*

## Một candidate chưa đủ để gọi là ảnh gốc

Thứ Sáu, 30-01-2026, Minh gọi cho tôi trước giờ họp. Cậu không gửi ảnh qua cửa sổ chat.

“Em có một đường dẫn tên là `validation_export/lot-b/scan_014.png`,” Minh nói. “Nhưng nó nằm trong thư mục người ta dùng để xem ảnh. Em chưa chứng minh được nó là frame gần camera nhất, càng chưa chứng minh nó là ảnh đã đi vào CNN.”

“Có prediction đi kèm không?”

“Có một ghi chú score trong notebook, nhưng timestamp không nối được với file này. Em không muốn ghép hai thứ chỉ vì chúng có cùng số thứ tự.”

Minh gửi một mảnh ghi chú hư cấu mà cậu vừa tìm được. Nó chỉ gồm ba dòng: một đường dẫn export, tên hàm `prepare_input`, và một dòng cấu hình dịch vụ có chữ `resize_short=224`. Không có hash file, mã request, checkpoint hay tensor dump. Huy, kỹ sư triển khai, tham gia cuộc gọi và nhìn mảnh ghi chú trên màn hình.

“Cái này chứng minh code có thể dùng resize cạnh ngắn,” Huy nói. “Nó không chứng minh request cũ đã chạy code đó. Service của anh có thể đã nhận một buffer khác sau bước export.”

Tôi mở bảng hôm qua. Lần đầu tiên, thay vì để mọi ô trắng, chúng tôi điền ba hàng có tên:

| Boundary | Điều candidate cho biết | Trạng thái bằng chứng |
|---|---|---|
| Nguồn → file | Có một đường dẫn export được Minh tìm thấy | candidate hư cấu, chưa có hash/join key |
| File → transform | Có tên hàm và một mảnh cấu hình `resize_short=224` | code/config hư cấu, chưa gắn với run |
| Transform → model | Không có tensor dump, request ID hoặc checkpoint | chưa biết |

Bảng chưa giải quyết được sự cố, nhưng nó đã ngăn một kết luận sai: “đã có ảnh validation và pipeline.”

## Camera, file và những nhãn dễ bị trộn

Minh muốn bắt đầu từ camera. Tôi đồng ý, nhưng thêm một điều kiện: chúng ta phải phân biệt vật mà camera xuất ra với vật mà người dùng mở trên màn hình. Ánh sáng đi qua quang học tới cảm biến; tín hiệu được tích lũy, khuếch đại và số hóa. Thiết bị có thể xử lý tiếp trong camera, truyền frame trong bộ nhớ, ghi raw/packed data hoặc xuất raster đã chuyển đổi. EMVA mô tả một mô hình tổng quát từ photon đến giá trị số; tài liệu camera Basler cho các ví dụ về Mono, Bayer, YCbCr/YUV, RGB/BGR, độ sâu bit và cách đóng gói. Các tài liệu này chỉ cho biết những khả năng kỹ thuật có thể tồn tại, không cho biết camera hư cấu của nhóm đã dùng khả năng nào.

“Vậy candidate PNG chỉ nói về một bản export,” Minh nói.

“Đúng, cho tới khi có record nối nó với frame hoặc request,” tôi đáp. “Và ngay trong ảnh export, ta còn phải biết decoder đọc nó ra sao.”

Định dạng pixel, ngữ nghĩa màu và thứ tự trục tensor là ba câu hỏi khác nhau. `BayerRG12p` mô tả một kiểu lấy mẫu/đóng gói; RGB hoặc BGR mô tả thứ tự thành phần màu; HWC hoặc CHW mô tả vị trí trục channel. Một mảng có shape `(3,H,W)` không tự chứng minh ba mặt phẳng là R, G, B theo thứ tự đó. Pillow cũng phân biệt mode/band như L, RGB, RGBA, CMYK và các mode có độ sâu khác nhau.

Tôi thêm một cột vào bảng:

| Boundary | Câu hỏi cần giữ riêng |
|---|---|
| File → decoded array | Format thật là gì? mode, orientation, channel order, bit depth và decoder/version nào? |
| Array → tensor | Trục là CHW hay HWC? channel mang nghĩa gì? dtype/range có được ghi không? |

Minh gạch dưới chữ **chưa biết**. Cậu nhớ lần thử có thể đã chỉnh gá camera và đèn, nhưng candidate không có trường capture metadata. Hồi ức ấy là lý do để tìm record, không phải bằng chứng record không tồn tại.

## Hợp đồng tensor: candidate đang thiếu gì?

Huy kéo mảnh cấu hình `resize_short=224` sang bên cạnh bảng. “Nếu service thật sự dùng nó, ít nhất output spatial sẽ có quy tắc. Nhưng tôi vẫn không biết input lúc gọi model là gì.”

Một ví dụ tensor tổng hợp làm hợp đồng này cụ thể hơn. Giả sử một ảnh đồ chơi HWC có shape `(2,2,3)`, dtype `uint8`, range `[0,255]`, và channel semantics RGB. Khi đổi đúng trục sang CHW, shape thành `(3,2,2)`; thêm batch một ảnh thành NCHW `(1,3,2,2)`. Nếu scale bằng cách chia 255, tensor float có cùng trục `(1,3,2,2)` nhưng range `[0,1]`. Shape và số phần tử không đổi sau scale, song dtype/range đã đổi. Đây là ví dụ cấu trúc tổng hợp, không phải ảnh hay kích thước dự án.

Đây là lúc chúng tôi cần một hợp đồng tensor đầy đủ. Tại boundary model, một tuple shape chưa đủ. Cần ghi:

- thứ tự và ý nghĩa trục, chẳng hạn `(N,C,H,W)`;
- channel là RGB, BGR, grayscale hay một biểu diễn khác;
- shape theo tên trục;
- dtype và range/đơn vị;
- các phép decode, crop, resize, cast, scale và normalize theo đúng thứ tự;
- checkpoint, runtime, device/precision và provenance của run.

PyTorch `Conv2d` mô tả input batched theo `(N,C,H,W)`. Torchvision 0.29 mô tả ảnh tensor theo `(C,H,W)` và batch theo `(N,C,H,W)`. Đây là quy ước của các API được dẫn. Axis order cũng khác với memory format và strides: cùng cách gọi trục không đủ để khẳng định cách dữ liệu nằm trong bộ nhớ.

Tôi hỏi Huy: “Trong service trace hiện có các trường nào?”

“Trong candidate này không có trace của request,” anh nói. “Config có tên transform, nhưng không có input hash, checkpoint hay tensor boundary. Nếu tôi lấp các ô còn lại bằng giá trị mặc định của service hiện tại, tôi sẽ biến config hôm nay thành bằng chứng cho prediction cũ.”

Huy cập nhật ngay hai hàng cuối của bảng ban đầu: ở `transform → tensor`, nhóm chỉ có tên hàm nên trạng thái vẫn là **code/config chưa gắn run**; ở `tensor → model`, shape, dtype/range, channel semantics, checkpoint và request ID đều là **chưa biết**. Candidate đủ để thiết kế trace kế tiếp, không đủ để kết luận hai đường khác nhau.

### Dtype, range và normalization

Một ảnh integer và một ảnh float có thể cùng shape nhưng mang miền giá trị khác. Torchvision 0.29 mô tả quy ước ảnh integer thường ở `[0, MAX_DTYPE]`, còn float image tensor ở `[0,1]`; đó là quy ước của bộ transform, không phải luật cho raw, HDR hay tensor tùy ý.

Nếu scale bằng `x/255`, ví dụ RGB tổng hợp `[255,128,0]` thành xấp xỉ `[1,0.502,0]`. Nếu chỉ để minh họa ta chọn `μ=[0.5,0.5,0.5]`, `σ=[0.25,0.25,0.25]`, phép chuẩn hóa

$$
y_c=\frac{x_c-\mu_c}{\sigma_c}
$$

cho `[2, 0.008, -2]`. Đây là tính tay trên dữ liệu tổng hợp, không phải mean/std của dự án. `Normalize` áp dụng theo channel; nếu tensor thực tế là BGR mà tham số được xếp theo RGB, phép tính vẫn hợp lệ về cú pháp nhưng gán sai ý nghĩa channel.

Minh nhìn vào candidate. “Dòng `resize_short=224` không nói gì về scale hay normalize.”

“Đúng. Và ‘224’ cũng chưa đủ nói resize thế nào,” tôi nói. Trong Torchvision 0.29, một số nguyên nhắm cạnh ngắn và giữ tỉ lệ, còn cặp `(h,w)` đặt cả hai chiều; interpolation, antialias và backend cũng ảnh hưởng kết quả. `CenterCrop` có quy tắc crop giữa và có thể padding zero nếu input nhỏ hơn. Vì vậy, “resize 224” không tái dựng được transform chain.

Để thấy vì sao cùng một kích thước đích vẫn có thể cho giá trị khác, lấy một trục nguồn tổng hợp có hai mẫu `[0,10]` tại tọa độ 0 và 1. Nội suy tuyến tính tại `t=0.25` cho `0.75×0+0.25×10=2.5`; lấy mẫu gần nhất có thể chọn mẫu 0. Tại `t=0.75`, nội suy tuyến tính cho `7.5`, còn lấy mẫu gần nhất có thể chọn 10. Đây là số tính tay, không phải output thư viện. API còn có quy tắc ánh xạ tọa độ, biên, làm tròn và antialias riêng; vì thế `resize_short=224` chưa xác định giá trị mà model sẽ nhận.

Thứ tự cũng quan trọng: crop trước rồi resize chỉ lấy mẫu lại vùng đã chọn; resize trước rồi crop có thể đưa các mẫu ngoài vùng cuối vào phép nội suy. Hai đường có thể cùng output shape nhưng khác trường không gian và giá trị tensor. Candidate hiện tại chỉ có tên tham số, nên chưa phân biệt được các khả năng này.

Tôi ghi vào bảng: **candidate có tham số tên resize; kích thước đích, interpolation, antialias, crop, dtype, scale, normalize và thứ tự vẫn chưa xác minh**. Minh không phản đối. Cậu mở notebook để tìm tiếp, nhưng không tìm thấy đoạn nào có request ID.

## Bảng lineage bắt đầu nói ngược lại với trực giác

Huy dùng chính candidate để hỏi theo thứ tự thực thi: “Ta có source ID hoặc hash không?”

“Chỉ có path export,” Minh đáp.

“Decoder và version?”

“Chưa có.”

“Tensor sát model và checkpoint?”

“Cũng chưa.”

Ba câu trả lời làm bảng tiến hóa thành một record duy nhất:

| Boundary | Trạng thái sau khi kiểm tra candidate | Artifact kế tiếp có thể phân biệt |
|---|---|---|
| Nguồn/frame → export | có path, không hash/join key | capture record hoặc source hash gắn cùng ID |
| Export → decoded array | chưa biết decoder/mode/version | decode trace có input hash và output contract |
| Decoded array → transform | có tên hàm và `resize_short=224`, chưa gắn run | transform version + ordered parameters trong request trace |
| Transform → tensor → model | chưa có tensor/checkpoint/request ID | model-boundary trace của một request mới |

“Vậy em có thể tìm bằng chứng lịch sử tới đâu thì tìm,” Minh nói. “Nếu không nối được score cũ, em sẽ không gọi trace mới là bản tái dựng của score ấy.”

Huy đồng ý thêm model-boundary logging cho một request mới: source hash/join key, transform version, checkpoint, named axes, shape, dtype/range và channel semantics. Code/config cho biết đường có thể chạy; artifact gắn với ca cho biết run cụ thể để lại gì; một đối chứng cùng source và checkpoint mới kiểm tra hai đường tương đương trong phạm vi protocol.

Nếu sau này có đủ hai đường, tiêu chí phải đặt trước: cùng source bytes/frame, cùng checkpoint và chế độ inference, cùng boundary tương ứng, cùng quy tắc so sánh và tolerance được chọn trước khi nhìn output. Nếu tensor khác, nhóm sẽ tìm boundary đầu tiên có thể truy nguyên rồi chỉ thay một yếu tố. Khác biệt không tự là nguyên nhân; tensor khớp mà output khác lại chuyển điều tra sang checkpoint, runtime, precision/device hoặc postprocessing.

## Kết quả của ngày hôm đó

Đến cuối cuộc gọi, chúng tôi không có root cause, không có mismatch và không có ảnh đã xác minh. Nhưng bảng không còn trống. Nó ghi được một candidate export, một mảnh code/config chưa gắn run, một sự vắng mặt cụ thể của request ID/checkpoint/tensor dump, và một câu hỏi kế tiếp có thể kiểm tra.

Minh nhận việc truy nguồn gần camera hơn và tìm khóa nối giữa frame, export, prediction và capture record. Huy nhận việc thêm model-boundary trace cho request mới và kiểm tra liệu service có thể ghi transform version, checkpoint, shape, dtype, range và channel semantics hay không. Tôi giữ nguyên quy tắc: không dùng trace mới để tái dựng lịch sử cũ nếu không có quan hệ provenance.

Khi Huy rời cuộc gọi, anh nhắn thêm một dòng: “Lần sau, cho tôi một request có trace hoặc ghi rõ là không có. Tôi cần biết tensor nào thật sự tới model.”

phần đang xét chưa xác nhận decoder, channel order, crop, resize, normalization, checkpoint, camera setting, mismatch hay nguyên nhân. Nó chỉ làm được một việc cần thiết hơn một phỏng đoán: biến một candidate mơ hồ thành một hồ sơ có giới hạn, rồi chỉ ra mắt xích đầu tiên mà chúng tôi chưa thể chứng minh.
