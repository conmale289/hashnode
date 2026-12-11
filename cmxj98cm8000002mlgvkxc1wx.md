---
title: "Chương 15: DenseNet và nhóm tích chập"
datePublished: 2026-12-11T17:23:10.642Z
cuid: cmxj98cm8000002mlgvkxc1wx
slug: ch-ng-15-densenet-v-nh-m-t-ch-ch-p

---

Huy đẩy architecture card sang giữa bàn họp. Cột tiêu đề ghi “nhẹ hơn”, bên dưới là DenseNet, grouped convolution và MobileNet. Anh đang cần một cấu hình để chuẩn bị phép đo trên thiết bị tại điểm kiểm tra; không có model nào được chọn, và cũng chưa có phép đo latency hay memory trên thiết bị ấy.

“Nhẹ theo nghĩa nào?” anh hỏi. “Tôi cần biết tensor nào còn sống khi xử lý ảnh tiếp theo.”

Minh nhìn vào card. Anh muốn làm điều gì đó hữu hình trước khi nhóm lại mở hướng Swin. “Ít tham số thì thường dễ chạy hơn.”

Linh gạch dưới chữ *thường*. “Bốn cột,” cô nói. “Tham số, phép tính, thời gian và bộ nhớ. Cái nào em đang hứa?”

Tôi nhận ra mình cũng sắp nhập chúng làm một. Chương trước đã để lại yêu cầu đo projection, activation memory và latency, nhưng không tạo ra verdict nào cho kiến trúc mới. F-19 vẫn thiếu ảnh nguồn đầy đủ, dự đoán, nhãn và khóa để nối với lần chạy; root cause vẫn chưa biết. Những đường cong Minh từng đem đến cũng thiếu provenance để gọi là suy giảm. Tôi viết bốn đại lượng riêng lên bảng. **Tham số** đếm các giá trị học được của mô hình. **Mult-adds** đếm phép nhân-cộng theo một quy ước và một shape cụ thể. **Latency** là thời gian thực hiện dưới một protocol và backend cụ thể. **Peak memory** là lượng bộ nhớ cao nhất được giữ đồng thời trong một phạm vi đo. Hai số đầu có thể đếm từ cấu hình; hai số sau cần chạy và đo trong điều kiện đã khóa. Ít mult-adds không tự chứng minh ít latency hay ít bộ nhớ.

Minh mở sơ đồ dense block. Tôi theo các mũi tên vào một lớp. ResNet ở chương trước cộng nhánh biến đổi với đường tắt; phép cộng đòi hai tensor có shape tương thích. DenseNet làm việc khác: mỗi lớp ghép các feature map trước đó dọc theo trục kênh, rồi đưa toàn bộ tensor ghép vào phép biến đổi tiếp theo. Nếu gọi đầu vào block là `x₀`, lớp thứ `l` tạo `xₗ = Hₗ([x₀, …, xₗ₋₁])`. Dấu ngoặc vuông ở đây là phép nối kênh, không phải cộng. Vì vậy lớp thứ `l` có `l` đầu vào trực tiếp ở cấp đồ thị, tính cả `x₀`; toàn block `L` lớp có `L(L+1)/2` cạnh như vậy.

Điểm khác biệt dễ bỏ qua nằm ở hình dạng. Giả sử mọi feature map cùng chiều cao và rộng. Cộng hai tensor không làm tăng số kênh; nối `C₁` và `C₂` kênh sẽ tạo tensor `C₁+C₂` kênh. Với mỗi lớp, `Hₗ` cơ bản dùng batch normalization, ReLU rồi convolution `3×3`; mỗi lớp tạo `k` feature map mới. `k` được gọi là growth rate. Nếu block bắt đầu với `k₀` kênh, lớp `l` nhận `k₀ + k(l−1)` kênh. Growth rate nhỏ giới hạn phần mới được thêm vào mỗi bước, nhưng không làm biến mất những feature đã tích lũy: lớp sau nhìn thấy các kênh cũ lẫn phần mới.

Tôi vẽ một ví dụ nhỏ hơn lab: đầu vào có 64 kênh, growth rate 32. Lớp đầu đọc 64 và thêm 32, nên sau nó tensor ghép có 96 kênh. Lớp kế tiếp đọc 96, lại thêm 32, cho 128. Sáu lớp lần lượt nhận 64, 96, 128, 160, 192 và 224 kênh; đầu ra cuối có 256 kênh trước transition. Tất cả các lớp vẫn giữ cùng lưới không gian trong ví dụ này. Đây là phép suy ra shape từ cấu trúc, không phải kết quả đánh giá một DenseNet trên dữ liệu dự án.

Trong sơ đồ, reuse có nghĩa cụ thể: lớp sau có thể tiếp cận trực tiếp feature do lớp trước tạo ra, thay vì chỉ nhận một trạng thái đã biến đổi qua chuỗi dài. Tác giả DenseNet nêu luồng thông tin và gradient cùng reuse feature như động cơ thiết kế; một thí nghiệm trong bài dùng độ lớn trọng số làm chỉ báo gián tiếp cho reuse ở một cấu hình. Điều đó không chứng minh mọi cấu hình sẽ tổng quát hóa tốt hơn khi dữ liệu ít, cũng không chứng minh kiến trúc sẽ sửa lỗi ánh sáng trong dự án này. Các kết quả về hiệu quả tham số của bài báo thuộc những benchmark và cấu hình cụ thể mà họ so sánh.

“Vậy block càng dày thì activation càng nhiều?” Huy hỏi.

“Có thể phải giữ nhiều feature để nối về sau,” tôi trả lời, rồi tự sửa: “Nhưng số phần tử của tensor không phải peak memory đo được.” DenseNet mô tả ghép feature map thành tensor cho lớp kế tiếp, và bài báo cảnh báo cách cài đặt ngây thơ có thể tốn bộ nhớ GPU. Bộ nhớ đỉnh còn phụ thuộc tensor nào sống đồng thời, có tạo bản sao khi ghép hay không, dtype, lịch tính toán và workspace của backend. Muốn biết peak memory cần profile đúng đường chạy; chỉ nhìn số kênh không đủ.

## Growth rate, bottleneck và transition

Growth rate quyết định phần tăng thêm ở mỗi lớp, còn tổng độ rộng của block tăng dần. Đó là một cách đổi kết nối sâu lấy các bước thêm feature tương đối hẹp. Nó không có nghĩa mỗi lớp rẻ như lớp đầu: khi đầu vào `C` tăng, convolution `3×3` cần nhiều kết nối đầu vào hơn. Với `k` kênh đầu ra mới, không tính bias, số trọng số là `3×3×C×k = 9Ck`; trên lưới đầu ra `H×W`, số mult-add theo quy ước đếm một tích và phép cộng tích lũy là `9CkHW`.

DenseNet-B đặt một convolution `1×1` trước convolution `3×3`. Trong mô tả của paper, chuỗi là BN → ReLU → `1×1` → BN → ReLU → `3×3`; lớp `1×1` tạo `4k` kênh trung gian, và lớp `3×3` tạo `k` feature map mới. Gọi `C` là số kênh đã ghép ở đầu lớp, thì phần tham số convolution là `C(4k) + 9(4k)k`; mult-add là số đó nhân `HW`. Ý tưởng bottleneck là hạn chế bề rộng mà kernel `3×3` phải xử lý. `1×1` vẫn có giá của nó, và đầu ra mới vẫn phải ghép vào block.

Với `k₀=64`, `k=32`, bottleneck có `4k=128` kênh. So với đầu vào của các lớp lần lượt là 64, 96, 128, 160, 192 và 224, dải trung gian này rộng hơn hai lớp đầu, bằng lớp thứ ba, rồi hẹp hơn từ lớp thứ tư. Vì thế trong cấu hình nhỏ này, bottleneck không giảm chiều rộng trước `3×3` ở mọi lớp. Cấu hình này chỉ minh họa tại sao không nên biến tên “bottleneck” thành bảo đảm rằng một block cụ thể sẽ rẻ hơn.

Sau một dense block, transition có thể đổi độ phân giải và số kênh: BN, convolution `1×1`, rồi average pooling `2×2`. DenseNet-C áp dụng compression ratio `θ<1`, đưa `m` kênh xuống `floor(θm)`; paper dùng `θ=0.5` trong cấu hình được nêu. Khi kết hợp bottleneck với compression, tên gọi là DenseNet-BC. Những lựa chọn này thay đổi shape giữa các block, nên không thể suy cost toàn mạng chỉ từ growth rate của một block.

## Ba cách nối trong convolution

Huy khoanh một lớp `3×3` thông thường trên card. Với `M` kênh vào và `N` kênh ra, mọi kênh vào có thể đóng góp vào mọi kênh ra. Với kernel cạnh `Dₖ`, số trọng số là `Dₖ²MN`. Nếu lưới đầu ra vuông cạnh `D_f`, mult-adds là `Dₖ²MN D_f²`, theo quy ước không tính riêng bias, normalization, activation hay chi phí di chuyển dữ liệu. Đây là dense connectivity bên trong một convolution, khác với dense connectivity giữa các lớp của DenseNet.

Grouped convolution chia kết nối thành `g` nhóm. `C_in` và `C_out` phải chia hết cho `g`; mỗi nhóm đọc `C_in/g` kênh và sinh `C_out/g` kênh, rồi đầu ra nhóm được ghép theo kênh. Với `g=1`, ta trở lại phép nối đầy đủ. Shape trọng số trong API PyTorch là `(C_out, C_in/g, kH, kW)`. Chia nhóm giảm số kết nối được học và lượng phép tính theo cùng tỷ lệ trong cấu hình đồng đều, nhưng mỗi nhóm không trực tiếp trộn thông tin với các kênh ở nhóm khác trong chính phép convolution ấy. Một lớp khác hoặc phép trộn bổ sung có thể cần đảm nhiệm việc đó.

Depthwise convolution là trường hợp `groups=C_in`; nếu `C_out=K·C_in`, có `K` filter cho mỗi kênh đầu vào. Depthwise-separable convolution kiểu MobileNet v1 dùng multiplier một: một bộ lọc không gian `3×3` riêng cho mỗi kênh để lọc cục bộ, tiếp đó là convolution pointwise `1×1` để trộn các kênh tại từng vị trí. Hai bước có BN và ReLU trong kiến trúc mô tả. Tách phép lọc không gian khỏi phép trộn kênh tạo ra cấu trúc khác với convolution chuẩn, và việc thay thế là một lựa chọn kiến trúc; số phép tính thấp hơn không đảm bảo giữ cùng accuracy.

Với một lưới vuông cạnh `D_f`, convolution chuẩn `Dₖ×Dₖ` tốn `Dₖ²MN D_f²` mult-adds. Depthwise-separable multiplier một tốn `Dₖ²M D_f² + MN D_f²`. Tỷ số giữa hai vế là `1/N + 1/Dₖ²`. Công thức chỉ so phần convolution trên cùng lưới đầu ra; không bao gồm các lớp phụ, normalization, activation, lưu lượng bộ nhớ hay đặc tính của kernel trên phần cứng.

MobileNet v1 còn đưa vào hai núm điều chỉnh. Width multiplier `α` nhân số kênh vào và ra; phần depthwise tỷ lệ tuyến tính theo `α`, còn pointwise tỷ lệ gần `α²`. Vì pointwise thường chiếm phần lớn phép tính trong mô hình được báo cáo, `α²` có thể xấp xỉ tổng mult-add trong điều kiện mô hình hóa đó. Resolution multiplier `ρ` thu nhỏ cạnh bản đồ đặc trưng lý tưởng, nên chi phí convolution theo diện tích tỷ lệ `ρ²`, trong khi số tham số convolution không đổi nếu chỉ giảm resolution. Làm tròn kênh, kích thước đầu vào và các lớp khác có thể khiến toàn mạng lệch khỏi phép xấp xỉ.

Ở cấu hình MobileNet v1 mà paper báo cáo, bảng phân bổ 94,86% mult-adds và 74,59% tham số cho convolution `1×1`; depthwise `3×3` chiếm 3,06% mult-adds. Đó là tỷ trọng của một mô hình cụ thể, không phải định luật cho mọi mạng. Paper cũng lưu ý phép tính ít không tự tạo ra một implementation nhanh; cách ánh xạ toán tử, chẳng hạn qua GEMM/im2col, ảnh hưởng kết quả. Vì vậy card cần cột latency riêng, được đo trên backend và thiết bị mục tiêu.

## Bảng số học của lab

Sau cuộc họp, tôi và Minh xem artifact của phép chạy cục bộ. Đây là phép đếm bằng Python thư viện chuẩn trên kích thước tổng hợp, không chạy convolution kernel. Cấu hình convolution dùng batch một, `M=N=64`, lưới `56×56`, kernel `3×3`, stride một và padding giữ lưới. Grouped dùng `g=4`; separable dùng depthwise multiplier một rồi pointwise `64→64`. Quy ước đếm mỗi trọng số một mult-add ở mỗi vị trí đầu ra, tính đủ kernel kể cả biên; bỏ bias, BN, ReLU và transition. Các số dưới đây là kết quả quan sát từ stdout của run đã lưu, và lần chạy lặp có stdout giống từng byte.

| Cấu hình | Tham số | Mult-adds |
|---|---:|---:|
| Conv chuẩn `3×3` | 36.864 | 115.605.504 |
| Grouped `g=4` | 9.216 | 28.901.376 |
| Depthwise `3×3` | 576 | 1.806.336 |
| Pointwise `1×1` | 4.096 | 12.845.056 |
| Tổng depthwise-separable | 4.672 | 14.651.392 |

Ta có thể kiểm lại dòng chuẩn bằng tay: `3×3×64×64 = 36.864` trọng số; lưới có `56×56 = 3.136` vị trí; `36.864×3.136 = 115.605.504` mult-adds. Grouped bốn nhóm có một phần tư kết nối trong cấu hình này, nên `9.216` trọng số và `28.901.376` mult-adds. Separable cộng `576` trọng số depthwise với `4.096` pointwise, được `4.672`; nhân theo lưới cho `14.651.392` mult-adds. Các dòng đều là phép tính convolution; không phải latency.

Lab cũng đếm DenseNet sáu lớp với `k₀=64`, `k=32`, cùng lưới `56×56`. Không bottleneck, tổng là **248.832 tham số** và **780.337.152 mult-adds**. Có bottleneck `1×1→4k`, tổng thành **331.776 tham số** và **1.040.449.536 mult-adds**. Cả hai có cùng số kênh concat ở từng bước vì growth rate và số lớp không đổi.

“Bottleneck tốn hơn?” Minh hỏi. Đúng trong cấu hình lab cụ thể này. Với lớp đầu vào `C`, dạng thường có `9Ck` trọng số; dạng bottleneck có `4Ck + 36k²`. Hiệu là `4Ck + 36k² − 9Ck = k(36k−5C)`. Bottleneck tốn nhiều hơn khi `C < 36k/5`; với `k=32`, ngưỡng là `230,4` kênh, cao hơn mọi đầu vào từ 64 đến 224 trong block. Bởi vậy việc thêm phép `1×1` không được bù lại bởi mức giảm kernel `3×3`, và tổng bottleneck cao hơn. Đây là giải thích cho `k₀`, `k`, `L` cụ thể đang xét, không phải kết luận tổng quát rằng bottleneck luôn đắt hơn: khi độ rộng đầu vào và cấu hình thay đổi, bất đẳng thức có thể đổi chiều.

Các tensor concat trên lưới `56×56` lần lượt có số phần tử trước lớp là **200.704, 301.056, 401.408, 501.760, 602.112, 702.464**; sau lớp tương ứng là **301.056, 401.408, 501.760, 602.112, 702.464, 802.816**. Hai block có cùng những số này. Tổng của một con số phần tử chưa cho biết chính xác byte peak: cần dtype, vòng đời các tensor, bản sao, workspace và cách backend thực thi.

Linh đọc bảng không nói “cấu hình tốt nhất”. Cô yêu cầu bổ sung điều kiện để đi tiếp. Một phép thử chất lượng cần xác định đơn vị triển khai, nhóm độc lập phù hợp như vật thể/lô/phiên chụp, split không rò nhóm, metric, threshold policy, nhóm ánh sáng có metadata và mức cải thiện tối thiểu trước khi xem kết quả. Cần giữ tiền xử lý, seed policy và chọn checkpoint có thể đối chiếu. Nếu sai khác chi phí và sai khác chất lượng cùng xuất hiện giữa hai block, kết luận chỉ thuộc về hai cấu hình được thử; không thể gán riêng nhân quả cho một kết nối nếu các yếu tố khác cũng đổi. Phép thử đó hiện chưa chạy.

Huy thêm vào card hai phạm vi latency: model-only và end-to-end. Protocol trên thiết bị còn phải khóa backend, dtype, batch, warmup, số lần lặp, driver, tiền xử lý và phạm vi đo bộ nhớ. Peak memory phụ thuộc các tensor sống đồng thời, bản sao khi concat và workspace; latency phụ thuộc đường kernel thực tế và chi phí ngoài model nếu đo end-to-end. Không có phép đo nào trong lab này cho biết độ chính xác, latency, peak memory hay năng lượng của dự án. Các con số tham số và mult-add cũng không xác nhận dự án hiện dùng hay phù hợp với kiến trúc nào.

## Quyết định có điều kiện

An hỏi nhóm sẽ cam kết điều gì trong sprint. Tôi nói: “Ta hoàn thành phần đếm có thể tái lập, tiếp tục truy lineage cho F-19, rồi chỉ mở so sánh trên dữ liệu khi khóa được split và protocol.” An gạch khỏi bản cập nhật cụm “đã tìm ra model nhẹ”. Minh nhận việc rà lại architecture card thành các trường riêng: tham số, mult-adds, model-only latency, end-to-end latency và peak memory. Huy giữ điều kiện triển khai: ứng viên phải qua cả yêu cầu chất lượng lẫn ngân sách thiết bị. Linh giữ quyền xem xét estimand và falsifier trước khi chạy.

Khi Minh nhìn cột “điều kiện chụp” còn trống, anh hỏi liệu vấn đề tiếp theo có thể không nằm ở việc giảm thêm kênh, mà ở cách phân bổ tầm quan trọng giữa các kênh theo từng ảnh. Tôi ghi câu hỏi đó cho chương sau: thử cơ chế tái cân bằng kênh với đối chứng và nhóm ánh sáng được xác định trước. Nó là hướng điều tra mới, không phải lời giải đã biết cho F-19.
