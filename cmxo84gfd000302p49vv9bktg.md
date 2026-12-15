---
title: "Chương 26: Một bệnh nhân, hàng nghìn sự kiện và một Transformer"
datePublished: 2026-12-15T04:51:00.239Z
cuid: cmxo84gfd000302p49vv9bktg
slug: predictive-healthcare-ch026
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Tôi mở buổi làm việc bằng một câu hỏi còn lại từ lần trước. Attention nhận các vectơ. Nhưng trong hồ sơ sức khỏe điện tử, đầu vào thường bắt đầu bằng nhãn mã như một mã chẩn đoán hay thủ thuật. Nhãn ấy chưa phải con số để đem nhân với nhãn khác.

Minh viết lên bảng:

```text
Visit 1: [A] [B]        Visit 2: [C] [A]
```

“Cùng một mã `A` xuất hiện hai lần,” cậu nói. “Ta tra cùng một hàng trong bảng embedding, vậy hai lần xuất hiện có nhất thiết thành cùng một vectơ không?”

Linh đề nghị kiểm tra phép cộng thay vì đoán. “Nếu chỉ có mã, hiệu giữa hai vectơ phải bằng không. Nếu lần xuất hiện còn mang thông tin về visit hay vị trí, hiệu phải cho thấy phần ngữ cảnh ấy.”

Tôi ghi thêm một câu hỏi để lát nữa quay lại: liệu hai vectơ gần nhau có nói lên điều gì về quan hệ lâm sàng giữa hai mã không?

## Từ nhãn mã đến vectơ của lần xuất hiện

Các con số dưới đây là một ví dụ giảng dạy mới. `A`–`F` là nhãn mã được đặt tay cho hai visit của một bệnh nhân giả định. Có bốn lần xuất hiện, chiều `d = 4`, và không có đơn vị, tần suất, nhãn kết cục hay vectơ đã học. Mục đích là theo dõi phép tra bảng và phép cộng ngữ cảnh.

Tôi viết các bảng đã chọn cho ví dụ:

```text
code_emb (6 × 4):
A [1.0, 0.0, 0.5, 0.0]    B [0.8, 0.2, 0.0, 0.1]    C [0.9, 0.3, 0.1, 0.0]
D [0.0, 0.9, 0.0, 0.4]    E [0.0, 0.0, 1.0, -0.5]   F [-0.6, 0.3, 0.8, 0.7]
pos_emb (4 × 4):
P0 [0.0, 0.1, 0.0, 0.0]   P1 [0.1, 0.0, 0.1, 0.0]
P2 [0.0, 0.0, 0.0, 0.1]   P3 [0.0, 0.1, 0.0, 0.0]
V1 [0.2, 0.0, 0.0, 0.1]   V2 [-0.1, 0.3, 0.2, 0.0]
age[AGE-BUCKET-1] [0.1, 0.1, 0.0, 0.2]
```

Dãy có thứ tự toàn cục `0..3`: `A` ở hạng 0 và `B` ở hạng 1 của Visit 1, tiếp theo là `C` ở hạng 0 và `A` ở hạng 1 của Visit 2. Thứ tự này chỉ là quy ước sắp xếp phần tử trong ví dụ, không phải thứ tự sự kiện lâm sàng. Cả hai visit dùng chung một bucket tuổi giả định. Linh ghi kích thước để tránh lỗi cộng nhầm: bảng mã `6×4`, bảng vị trí `4×4`, ma trận kết quả `4×4`. Mỗi hàng cần đủ mã, vị trí, visit và age.

Trước khi tính, tôi nêu ba đơn giản hóa. Phép cộng bốn thành phần là quy ước giảng dạy, chưa được xác minh là thao tác trong hai bài được nhắc bên dưới. Vectơ age dùng chung cho cả bệnh nhân để cô lập hiệu ứng visit, chứ không phải cách chia tuổi thực tế. Bảng vị trí lặp chu kỳ ba nên `P3 = P0`; đây là đặc điểm của ví dụ, không phải mã hóa sin/cos. Ví dụ cũng không có `CLS` hay `SEP`, và mỗi visit có vectơ riêng `V1` hoặc `V2`.

### Một lỗi chép làm lộ vai trò của visit

Minh tính hàng đầu tiên từng thành phần một:

```text
code[A]             = [1.0, 0.0, 0.5, 0.0]
+ P0                = [1.0, 0.1, 0.5, 0.0]
+ V1                = [1.2, 0.1, 0.5, 0.1]
+ age[AGE-BUCKET-1] = [1.3, 0.2, 0.5, 0.3]  ≡ S_A@V1
```

Linh đối chiếu bốn thành phần. Minh tính hai hàng tiếp theo, rồi chép nhầm hàng đầu cho lần `A` thứ hai. “Cùng mã `A` thì cùng vectơ chứ nhỉ?” cậu hỏi.

Hình dạng ma trận vẫn đúng: bốn hàng, mỗi hàng bốn số. Vì vậy kiểm tra kích thước không phát hiện lỗi. Danh sách thành phần thì có ích hơn. Hàng cuối được gắn `V2`, nhưng số vừa chép dùng `V1`.

Minh tính lại:

```text
S_A@V2 = [1.0,0.0,0.5,0.0] + [0.0,0.1,0.0,0.0]
       + [-0.1,0.3,0.2,0.0] + [0.1,0.1,0.0,0.2]
       = [1.0, 0.5, 0.7, 0.2]
```

Lần xuất hiện thứ hai là `[1.0, 0.5, 0.7, 0.2]`. Linh lấy hiệu:

```text
S_A@V2 − S_A@V1 = [−0.3, 0.3, 0.2, −0.1] = V2 − V1
```

Nói tổng quát, hiệu phải là `(P3 − P0) + (V2 − V1)`. Ở ví dụ này, `P3 = P0` nên phần vị trí triệt tiêu. Mã `A` và bucket tuổi cũng giống nhau ở hai hàng, vì vậy chỉ còn `V2 − V1`. Minh sửa nhận định ban đầu: “Hàng mã giống nhau. Vectơ của hai lần xuất hiện thì không.”

Hai hàng còn lại được tính như sau:

```text
S_B@V1 = [0.8,0.2,0.0,0.1]+[0.1,0.0,0.1,0.0]+[0.2,0.0,0.0,0.1]+[0.1,0.1,0.0,0.2]
       = [1.2, 0.3, 0.1, 0.4]
S_C@V2 = [0.9,0.3,0.1,0.0]+[0.0,0.0,0.0,0.1]+[-0.1,0.3,0.2,0.0]+[0.1,0.1,0.0,0.2]
       = [0.9, 0.7, 0.3, 0.3]
```

Theo đúng thứ tự `A, B, C, A`, ma trận đầu vào là `X ∈ R^(4×4)` với các hàng `[1.3,0.2,0.5,0.3]`, `[1.2,0.3,0.1,0.4]`, `[0.9,0.7,0.3,0.3]` và `[1.0,0.5,0.7,0.2]`.

Đổi quy ước cũng đổi kết quả. Nếu bỏ age dùng chung, đổi chu kỳ vị trí, thêm token phân tách hoặc gán lại visit, hàng tổng và hiệu giữa chúng đều có thể thay đổi. Các con số chỉ có nghĩa trong bộ điều kiện đã khai. Chúng chưa cho biết ngữ cảnh có ích cho dự báo hay thành phần nào phù hợp với dự án.

### Cosine đo góc, không đo ý nghĩa lâm sàng

Linh giới thiệu cosine để so hướng của hai vectơ:

$$
\\cos(u,v)=\\frac{u\\cdot v}{\\lVert u\\rVert\\,\\lVert v\\rVert},\\quad
u\\cdot v=\\sum\_k u\_kv\_k,\\quad
\\lVert u\\rVert=\\sqrt{\\sum\_k u\_k^2},
$$

với `‖u‖ > 0` và `‖v‖ > 0`. Nếu một vectơ bằng không thì mẫu số bằng không, cosine không xác định. Đại lượng này chỉ so hướng trong không gian số đang dùng.

Minh tính cặp khác mã `A@V1` và `C@V2`:

```text
u=[1.3,0.2,0.5,0.3], v=[0.9,0.7,0.3,0.3]
u·v = 1.17+0.14+0.15+0.09 = 1.55
‖u‖²=1.69+0.04+0.25+0.09=2.07,  ‖u‖=1.438749
‖v‖²=0.81+0.49+0.09+0.09=1.48,  ‖v‖=1.216553
cos = 1.55/(1.438749×1.216553) = 0.8855552615
```

Vậy `cos(S_A@V1,S_C@V2)=0.8855552615`, với tích vô hướng `1.55`, tổng bình phương `2.07` và `1.48`. Với hai lần xuất hiện của cùng mã `A`, tích vô hướng là `1.81`, tổng bình phương là `2.07` và `1.78`, chuẩn là `1.438749` và `1.334166`. Cosine bằng `0.9429385711`.

Trong các số đã chọn, hai lần xuất hiện của `A` gần hướng nhau hơn cặp `A` và `C`. Kết quả này không cho biết visit ít quan trọng hơn, không đo liên quan lâm sàng, và không xếp hạng mã trong một mô hình thật.

Minh thử một phép tra hàng xóm. Cậu che `C` ở Visit 2 rồi so embedding mã thuần với các mã còn lại `{A,B,D,E,F}`. Linh nhắc rằng vị trí, visit và age không tham gia phép so sánh này. Hạng đầu là `B`:

```text
code[C]·code[B]=0.78
‖code[C]‖²=0.91, ‖code[B]‖²=0.69
‖code[C]‖=0.953939, ‖code[B]‖=0.830662
cos(code[C],code[B])=0.78/(0.953939×0.830662)=0.9843495819
```

Thứ hạng đủ năm ứng viên là `B 0.984350`, `A 0.890734`, `D 0.287380`, `E 0.093761`, `F −0.308569`.

“B gần C vì chính ta đã chọn các hàng số như vậy,” Linh nói. “Phép kiểm cho thấy cách tính hàng xóm hoạt động. Nó chưa phải phép khám phá quan hệ.”

Lan tham gia sau phần số học: “Hai mã gần nhau trong bảng số không vì thế mà gần nhau về lâm sàng. Hình phân tích trong một bài báo cũng chỉ phản ánh dữ liệu và phân tích của bài báo đó.”

Tôi ghi nhận giới hạn này. Một hình embedding hay attention không tự chứng minh quan hệ lâm sàng hoặc nhân quả cho người bệnh trong câu chuyện.

## Tra cứu embedding và cộng ngữ cảnh

Mã EHR là nhãn thuộc một từ vựng hữu hạn. Embedding lookup dùng nhãn để chọn một hàng trong bảng, mỗi hàng có `d` số. Phép tra cứu không nhân hay trừ trực tiếp các nhãn. Trong ví dụ, sau khi tra hàng mã, ta cộng các thành phần ngữ cảnh theo quy ước để tạo vectơ cho từng lần xuất hiện. Một mã lặp lại vẫn tra cùng hàng mã; visit hoặc vị trí có thể làm vectơ cuối khác đi.

Với `n` phần tử, ma trận kết quả có kích thước `n×d`. Tra từng bảng cho toàn dãy cần `O(n·d)` lượt lấy số theo cách đếm này. Cộng bốn thành phần cần ba phép cộng vectơ cho mỗi hàng, tức `3·n·d` phép cộng vô hướng. Khi `n=d=4`, con số là `3×4×4=48`. Đây là phép đếm cho bước cộng trong ví dụ, không phải số đo thời gian hay bộ nhớ. Nó chưa tính phép chiếu, mạng feed-forward, batch hoặc đệm. Đổi độ dài dãy làm đổi số hàng; đổi `d` làm đổi bề rộng bảng. Hai vectơ khác chiều không thể cộng.

## Hai cách biểu diễn EHR trong BEHRT và Med-BERT

Hai bài cùng chuyển nhãn mã thành vectơ, nhưng không dùng cùng một cách tổ chức chuỗi. Các chi tiết dưới đây là mô tả và kết quả trong chính bài báo, không phải lựa chọn đã chốt cho PC001.

### BEHRT: chuỗi chẩn đoán, tuổi và ranh giới visit

BEHRT bắt đầu từ CPRD. Nhóm tác giả lọc hồ sơ đủ điều kiện liên kết bệnh viện và đạt chuẩn chất lượng, rồi chỉ giữ người có ít nhất năm visit; sau các bước đó còn khoảng 1,6 triệu người. Họ ánh xạ Med Code sang Read Code, loại mã thủ thuật, rồi ánh xạ ICD-10 cấp bốn và Read Code sang 301 mã chẩn đoán Caliber. Chuỗi được sắp theo thời gian. Tác giả bỏ những visit không có chẩn đoán, thêm `CLS` ở đầu lịch sử và `SEP` giữa các visit.

Mô hình đã chạy chỉ dùng chẩn đoán và tuổi. Bài báo bàn đến thuốc, phép đo và thủ thuật như những loại khái niệm EHR có thể đưa vào, nhưng chúng không phải đầu vào của lần chạy được mô tả; mã thủ thuật đã bị loại ở tiền xử lý. Lớp embedding BEHRT kết hợp bốn loại thông tin: mã bệnh, vị trí trong chuỗi, tuổi và segment. Vị trí được xác định trước theo quy tắc Transformer gốc, do tác giả lo embedding vị trí học yếu khi độ dài chuỗi phân bố lệch. Hai vectơ segment có thể là `A` hoặc `B` và được học để giúp phân biệt visit. Tuổi được gắn với visit/chẩn đoán nhằm đưa vào tín hiệu thời gian và mốc tuổi có thể so sánh giữa người bệnh. Mô hình Transformer tiền huấn luyện hai chiều, điều kiện hóa trên ngữ cảnh trái và phải ở mọi tầng.

Phần bài nhóm đã đọc không xác nhận cách gán `A`/`B` cụ thể cho từng visit, độ phân giải hay cách chia bucket tuổi, hoặc phép cộng nguyên văn bốn vectơ theo từng tọa độ. Các chi tiết đó vẫn chưa xác minh; phép cộng trong ví dụ của chúng ta chỉ là quy ước dạy học.

BEHRT được đánh giá trên ba tác vụ: dự đoán mã ở visit kế tiếp (T1), dự đoán bệnh xuất hiện trong sáu tháng (T2) và trong mười hai tháng (T3). Người bệnh được chia ngẫu nhiên thành tập huấn luyện, kiểm định và kiểm tra theo tỷ lệ `80/10/10`. Với T1, mỗi người có một cặp đầu vào–đầu ra và đầu ra là vectơ đa nhãn gồm 301 bệnh ở visit tiếp theo. Với T2 và T3, tác giả chỉ giữ hồ sơ còn đủ sáu hoặc mười hai tháng dữ liệu theo dõi; số người lần lượt là 699 nghìn, 391 nghìn và 342 nghìn cho T1, T2, T3.

Trước các tác vụ dự báo, BEHRT được tiền huấn luyện bằng Masked Language Modeling. Tác giả chọn ngẫu nhiên 15% mã bệnh; trong số mã được chọn, 80% đổi thành `[MASK]`, 10% đổi thành một mã bệnh ngẫu nhiên, còn 10% giữ nguyên. Precision của bài toán này là `0.6597`, tính với ngưỡng `0.5` rồi lấy trung bình trên mọi nhãn và mọi người bệnh. Đây là điểm của bài toán tiền huấn luyện trên cohort tác giả, không phải độ chính xác lâm sàng.

Tác giả báo cáo Average Precision Score (APS) và AUROC, tính từng người trước rồi lấy trung bình trên người bệnh. Kết quả trong Bảng 1 của bài là:

| Tác vụ BEHRT | APS | AUROC |
|---|---:|---:|
| Visit kế tiếp | 0.462 | 0.954 |
| Bệnh trong 6 tháng | 0.525 | 0.958 |
| Bệnh trong 12 tháng | 0.506 | 0.955 |

Abstract báo mức cải thiện tuyệt đối `8,0–10,8%` về Average Precision trên gần 1,6 triệu người và 301 tình trạng. Trong phần mô tả cấu hình, tác giả báo 6 tầng, 12 attention head, intermediate size 512 và hidden size 288; mỗi mã bệnh được ánh xạ thành vectơ 288 chiều. Đây là cấu hình nghiên cứu của họ, không phải khuyến nghị cho PROMETHEUS. Phần bài nhóm đã đọc không xác minh độ dài chuỗi tối đa, cách cắt chuỗi hay padding của BEHRT.

### Med-BERT: embedding cho mã, thứ tự trong visit và visit

Med-BERT dùng ba embedding đầu vào: mã chẩn đoán, thứ tự tương đối của mã trong một visit (serialization), và vị trí visit trong chuỗi. Tác giả không dùng `CLS`/`SEP` ở đầu vào: họ cho rằng visit embedding đã tách visit, còn một token `CLS` duy nhất sẽ làm mất nhiều thông tin khi chuỗi EHR dài. Thay vào đó, một lớp feed-forward lấy trung bình đầu ra của các visit để biểu diễn cả chuỗi. Phần bài nhóm đã đọc không mô tả embedding tuổi cho Med-BERT; mức pooling chính xác ở mã hay visit cũng chưa rõ ngoài mô tả trung bình đầu ra các visit.

Thứ tự mã trong visit được xếp theo ba dấu hiệu: chẩn đoán có mặt lúc nhập viện; chẩn đoán xuất hiện trong thời gian nằm viện hoặc chỉ ở giai đoạn thanh toán; rồi đến mức ưu tiên do cơ sở dữ liệu Cerner cung cấp. Nhóm tác giả lưu ý ưu tiên này có thể không phải thứ hạng hoàn hảo. Họ chỉ thấy lợi ích rất hạn chế so với xáo thứ tự mã, nên gọi cách xếp hiện tại là một chỗ giữ chỗ cho nghiên cứu tiếp theo, chưa phải thứ tự đáng tin về mặt lâm sàng.

Từ vựng Med-BERT là mã chẩn đoán ICD-9 và ICD-10. Bảng cohort của tác giả ghi 82.603 mã trong pretraining, 26.427 cho DHF-Cerner, 13.071 cho PaCa-Cerner và 7.002 cho PaCa-Truven. Abstract và Bảng 2 báo 28.490.650 người trong tập pretraining, còn Bảng 1 ghi 20 triệu. Bài báo không giải thích chênh lệch này; không nên coi hai con số là tương đương.

Med-BERT dùng hai mục tiêu pretraining. Masked LM dự đoán mã từ ngữ cảnh: với mã được chọn, xác suất thay bằng `[MASK]` là 80%, bằng mã ngẫu nhiên là 10%, và giữ nguyên là 10%. Tác vụ cấp người bệnh dự đoán liệu lịch sử có từng có một lượt nằm viện dài hơn bảy ngày hay không; tác giả giản lược mục tiêu này về cấp người bệnh thay vì dự đoán cho từng visit. Họ nói nhãn của hai tác vụ có thể tạo tự động từ hồ sơ, không cần gán nhãn thủ công. Phần Implementation Details lại nói chỉ che một mã chẩn đoán mỗi người; phần bài nhóm đã đọc không giải thích đầy đủ cách câu này khớp với quy tắc 80/10/10, nên tôi giữ cả hai mô tả mà không tự hợp nhất.

Các cohort đánh giá gồm suy tim ở người bệnh đái tháo đường trong Cerner (DHF-Cerner), ung thư tụy trong Cerner (PaCa-Cerner) và ung thư tụy trong Truven (PaCa-Truven). Bảng 2 ghi lần lượt 672.647, 29.405 và 42.721 người. Mỗi tác vụ có 5.000 người kiểm tra; tập huấn luyện đầy đủ có 50 nghìn người cho DHF-Cerner và 20.000 cho mỗi cohort PaCa. Tác giả đánh giá bằng AUC và thử ba hướng: thêm Med-BERT vào GRU, Bi-GRU hoặc RETAIN; so với embedding t-W2V; và xem hiệu quả khi giảm số mẫu tinh chỉnh. Mỗi cỡ mẫu nhỏ được lấy mẫu bootstrap ngẫu nhiên 10 lần, rồi báo AUC trung bình và độ lệch chuẩn.

Abstract tóm tắt mức tăng AUC lần lượt là `2,67–3,92%`, `3,20–7,12%` và `2,02–4,71%` cho GRU, Bi-GRU và RETAIN. Ở phần kết quả chi tiết, tác giả báo trên DHF-Cerner rằng Bi-GRU và RETAIN vốn đã vượt 80 AUC với 50 nghìn mẫu vẫn tăng hơn 2,5 điểm khi thêm Med-BERT. Với PaCa-Cerner, họ mô tả mức tăng khoảng 3–7%. Với PaCa-Truven, phần kết quả ghi mức tăng `2,02–4,02%` và AUC trung bình thấp hơn PaCa-Cerner. Đây là các lát cắt khác nhau của báo cáo, không nên gộp thành một mức tăng chung hay ngoại suy sang cohort khác.

Ví dụ đọc trực tiếp từ Bảng 3: trên DHF-Cerner, AUC của GRU tăng từ `78,85` lên `82,77` khi thêm Med-BERT. Bảng dùng thang 0–100. Đây là chênh lệch trong cohort và cách đánh giá của bài, không phải dự báo mức tăng ở nơi khác.

Ở thử nghiệm ít mẫu, abstract nói 300–500 mẫu tinh chỉnh có thể đạt mức tương đương mô hình không pretraining dùng số mẫu lớn gấp mười lần. Kết quả chi tiết cho DHF-Cerner ghi GRU không có Med-BERT khó vượt AUC `0,65` khi dưới 2.000 mẫu; thêm Med-BERT đưa GRU tới `0,75` với 500 mẫu. Ở PaCa-Cerner, Bi-GRU + Med-BERT đạt `0,75` với 300 mẫu. RETAIN là ngoại lệ không ổn định: dưới 500 mẫu ở DHF-Cerner và tại 100 mẫu ở PaCa-Cerner, các đường sai số chồng lấn mạnh; một điểm PaCa-Cerner còn giảm nhẹ. Tác giả cho rằng RETAIN có thể đã nắm được một số đặc trưng nhờ hai tầng self-attention, còn các tham số bổ sung làm việc tinh chỉnh khó hơn. Họ nêu đây là một giải thích có thể, không phải nguyên nhân đã được chứng minh.

Med-BERT báo cấu hình 6 tầng, 6 attention head mỗi head 32 chiều, hidden/embedding dimension 192, learning rate `5e-5`, dropout `0.1` và maximum sequence length 512. Cách xử lý chuỗi dài hơn 512 không được mô tả trong phần bài đã đọc. Các tham số này mô tả cấu hình nghiên cứu của tác giả.

Tự giám sát ở đây có nghĩa mục tiêu học được rút từ bản ghi: mã bị che được dự đoán từ ngữ cảnh, còn thuộc tính nằm viện dài được tạo từ ngày nhập viện và xuất viện. Nhóm Med-BERT nêu động cơ rằng mô hình học sâu thường cần cohort lớn, trong khi một số bài toán có ít dữ liệu hoặc ít nhãn và việc chia sẻ dữ liệu còn vướng quản trị. Họ thử tiền huấn luyện trên kho dữ liệu lớn rồi tinh chỉnh cho nhiệm vụ cụ thể. BEHRT cũng gọi biểu diễn sau MLM là bộ trích xuất đặc trưng EHR có thể dùng tiếp sau khi huấn luyện bổ sung. Đây là động cơ và cách diễn giải của tác giả; hiệu quả phụ thuộc vào nhiệm vụ, cohort và thiết lập đánh giá.

Nhóm Med-BERT nhận xét cách BEHRT tính AUC khác cách thường thấy và khó so với nghiên cứu trước. Bài BEHRT mô tả cụ thể rằng APS và AUROC được tính theo từng người rồi lấy trung bình. Tôi giữ đây là nhận xét của nhóm Med-BERT về BEHRT, không biến nó thành kết luận rằng một bên đúng hơn trong mọi hoàn cảnh.

| Tiêu chí | BEHRT | Med-BERT | Giới hạn cần đọc cùng |
|---|---|---|---|
| Đơn vị đầu vào | Mã chẩn đoán theo vị trí; visit là tập mã; có `CLS`/`SEP`; bỏ visit không chẩn đoán | Mã ICD trong chuỗi visit; không có `CLS`/`SEP` ở đầu vào | Đây là lựa chọn biểu diễn của từng bài |
| Mã đã dùng | 301 mã Caliber; loại mã thủ thuật | Mã chẩn đoán ICD-9 và ICD-10; từ vựng 82.603 mã ở bảng cohort | Thuốc, thủ thuật và phép đo chưa phải đầu vào đã chạy trong hai mô hình được mô tả |
| Embedding | Bệnh + vị trí + tuổi + segment | Mã + serialization + visit | Phép cộng nguyên văn từng tọa độ chưa được xác minh trong phần đã đọc của cả hai bài |
| Thời gian | Tuổi gắn với visit/chẩn đoán; cách chia bucket chưa rõ | Không có tuổi hay độ dài khoảng giữa visit; dùng vị trí tương đối | Med-BERT thừa nhận có thể mất thông tin thời gian |
| Thứ tự trong visit | Vị trí toàn cục trong dãy | Xếp theo trạng thái lúc nhập viện, thời điểm trong đợt nằm viện/thanh toán, rồi ưu tiên Cerner | Med-BERT báo lợi ích hạn chế so với xáo thứ tự và gọi cách này là chỗ giữ chỗ |
| Corpus pretraining | Khoảng 1,6 triệu người trong CPRD sau lọc | 28.490.650 người theo Abstract/Bảng 2/Phụ lục; Bảng 1 ghi 20 triệu | Nguồn không giải thích chênh lệch giữa hai con số của Med-BERT |
| Mục tiêu pretraining | Masked LM chọn 15% mã bệnh rồi dùng tỷ lệ 80/10/10 | Masked LM 80/10/10 và dự đoán người bệnh từng có đợt nằm viện dài hơn 7 ngày | Nhãn được tạo từ bản ghi, không cần annotation thủ công theo mô tả Med-BERT |
| Đánh giá downstream | T1/T2/T3 với APS và AUROC tính theo từng người rồi lấy trung bình | DHF/PaCa trên GRU, Bi-GRU, RETAIN và Med-BERT riêng; dùng AUC | Không xếp APS/AUROC và AUC thành một bảng thành tích chung |
| Độ dài và pooling | Độ dài tối đa, cắt chuỗi và padding chưa xác minh | Độ dài tối đa 512; feed-forward lấy trung bình đầu ra các visit | Cách xử lý chuỗi dài hơn 512 và chi tiết pooling chưa rõ |

Hai lưu ý về phạm vi tên gọi cũng rất cụ thể. Ở kết luận BEHRT, từ “foundation” nói về các sản phẩm phụ của mô hình có thể hỗ trợ tiền xử lý hoặc công cụ trực quan hóa trong tương lai; phần bài nhóm đã đọc không dùng nó theo nghĩa hiện đại của “foundation model”. Còn Med-BERT phiên bản được mô tả chỉ dùng đầu vào chẩn đoán ICD; tác giả nêu thời gian, thuốc, thủ thuật và xét nghiệm là các nguồn muốn bổ sung sau này.

## Những giới hạn cần giữ trong đầu

### Mã chưa thấy, thời gian và ranh giới visit

Khác biệt từ vựng giữa site là có thật trong các cohort được báo: Med-BERT có 82.603 mã ở pretraining nhưng 7.002 mã ở PaCa-Truven. BEHRT cũng ghi nhận quá trình ánh xạ sang Caliber không bao phủ được mọi mã; tác giả muốn cải thiện mapping để giữ độ bao phủ mà vẫn giảm nhiễu. Cách hai mô hình xử lý mã mới hoặc UNK không được mô tả trong phần bài đã đọc. Vì vậy không thể mặc định một mã chưa từng thấy sẽ được ánh xạ sang một vectơ có nghĩa.

Tần suất mã hiếm và nguy cơ mô hình học thuộc đồng xuất hiện cũng chưa được kiểm tra trong ví dụ này. Ví dụ không có tần suất và không huấn luyện mô hình, nên không thể đo xem mô hình có dựa chủ yếu vào tần suất thay vì cấu trúc chuỗi hay không. Một baseline chỉ dùng tần suất là ý tưởng nên cân nhắc trong nghiên cứu sau, nhưng chưa được chạy ở đây.

Vị trí trong dãy không phải thời gian trôi qua. Med-BERT nói họ không đưa độ dài khoảng giữa visit vào và thừa nhận vị trí tương đối có thể làm mất thông tin thời gian. BEHRT đưa tuổi vào embedding, nhưng độ phân giải tuổi chưa được xác minh trong phần bài đã đọc. Trong ví dụ, age dùng chung và chỉ số toàn cục chỉ đếm phần tử. Hai visit không có bucket tuổi khác nhau. `P3 = P0` còn làm lặp vị trí theo chu kỳ. Vì vậy ma trận `X` không minh họa được sự khác biệt giữa khoảng tuổi thật.

Cần phân biệt ít nhất ba trường hợp: không có visit hay cơ hội đo, có visit nhưng không có mã thuộc từ vựng, và thông tin chưa đến được hệ thống. BEHRT bỏ các visit không có chẩn đoán; đó là ví dụ cụ thể cho việc “không xuất hiện trong dãy” không nhất thiết nghĩa là “không có visit”. Hai mã liền nhau trong dãy có thể cách xa nhau về thời gian thật; hai mã cách nhau nhiều vị trí có thể gần nhau về tuổi. Ví dụ này không có hai bucket tuổi nên không minh họa các tình huống ấy bằng age.

Gộp, tách hoặc bỏ visit sẽ làm đổi thành phần visit của các phần tử liên quan và toàn bộ `X`. BEHRT tuần tự hóa ranh giới bằng `SEP`, còn Med-BERT không dùng token phân cách ở đầu vào và dựa vào visit embedding. Những lựa chọn này khác nhau; chúng không cho phép coi ranh giới visit là một chi tiết định dạng vô hại.

### Hai chiều không thay thế lọc thời điểm khả dụng

Đây là yêu cầu thiết kế cho dự báo theo mốc thời gian, tách khỏi mô tả thực nghiệm của hai bài. Biểu diễn hai chiều có thể trộn thông tin từ các vị trí đứng sau một token. Điều đó chỉ dùng được nếu dãy đã được cắt tại mốc dự báo và mọi mã đã được lọc theo thời điểm khả dụng trước khi đưa vào attention.

Danh mục nguồn chưa xác minh cách hai bài xử lý thời điểm từng mã trở nên khả dụng, nên không thể kết luận về rò rỉ từ thông tin đó.

Mặt nạ theo chỉ số chỉ chặn những vị trí được quy định trong dãy. Nó không thay thế bộ lọc point-in-time. Nếu một kết quả được đo trước mốc nhưng chỉ được xử lý hoặc biết sau mốc, vị trí quá khứ không làm nó khả dụng. Đệm phải được loại riêng, và mỗi hàng attention phải còn ít nhất một điểm hữu hạn. “Đã cắt dãy tại mốc” trả lời phần tử nào được đưa vào; “đã biết tại mốc chưa” cần kiểm tra riêng.

Cosine embedding mã thuần bỏ ngữ cảnh. Cosine của vectơ tổng vẫn chỉ là góc trong không gian số được tạo theo quy ước. Một biểu đồ embedding hay attention tự nó không xác lập quan hệ lâm sàng.

## Điều còn bỏ ngỏ cho PROMETHEUS

Tôi ghi một biểu diễn ứng viên để khảo sát tiếp: vectơ lần xuất hiện bằng vectơ mã cộng ngữ cảnh theo quy ước đã khai. Đây chưa phải lựa chọn kiến trúc. Phép cộng trong ví dụ chỉ phục vụ giảng dạy. Quy tắc segment và age bucketing của hai bài chưa được xác minh đầy đủ trong danh mục nguồn; chỉ số không đo thời gian trôi qua; các hàng xóm trong ví dụ không mang ý nghĩa lâm sàng.

Từ vựng, chiều `d`, thành phần biểu diễn, bucket tuổi, quy tắc visit, cách xử lý mã chưa thấy, độ dài dãy và horizon cho PC001 vẫn chưa được chốt.

Minh hỏi: “Khoảng cách thật giữa hai visit vẫn chưa được đưa vào đâu cả?”

“Đúng,” tôi đáp. “Hôm nay ta cô lập được hiệu ứng visit trong một phép cộng nhỏ. Cách mã hóa thời gian trôi qua và độ phân giải cần thiết vẫn còn mở.”

Lan hỏi câu cuối: “Nếu ta tính risk score ở một mốc cố định, chuyện gì xảy ra khi bệnh nhân rời nghiên cứu trước khi kết quả kịp được quan sát?”

Đó là câu hỏi tiếp nối sang chương về kiểm duyệt và phân tích thời gian đến biến cố.

## Ghi chú thực thi

Các số học trong ví dụ được tính lại bằng Python 3 từ các vectơ ghi trong chương. Không dùng dữ liệu bệnh nhân thật, không tải hay chạy mô hình BEHRT/Med-BERT đã huấn luyện, và không dùng thư viện ngoài. PROMETHEUS vẫn là dự án hư cấu, chưa chọn tập dữ liệu, chưa huấn luyện trên dữ liệu thật và chưa được xác thực lâm sàng.

## Tài liệu tham khảo và đọc thêm

- [Yikuan Li et al., BEHRT: Transformer for Electronic Health Records](https://doi.org/10.1038/s41598-020-62922-y). Bài báo về biểu diễn EHR và dự báo tình trạng ở lần khám tương lai.
- [Laila Rasmy et al., Med-BERT: pretrained contextualized embeddings on large-scale structured electronic health records for disease prediction](https://doi.org/10.1038/s41746-021-00455-y). Bài báo về tiền huấn luyện embedding ngữ cảnh trên EHR có cấu trúc.
