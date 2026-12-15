---
title: "Chương 8: Những biến số tưởng chừng có liên quan"
seoDescription: "Câu hỏi trên bảng
Linh giữ nguyên ba vòng tròn trên bảng từ cuối buổi họp trước. Hai vòng đầu là X và Y; vòng thứ ba, Z, nằm phía trên chúng. Cô chưa nối mũi tên nào.
— Nếu mai này một đặc trưng"
datePublished: 2026-12-15T04:48:04.161Z
cuid: cmxo80oju000202kw7he269mx
slug: predictive-healthcare-ch008
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/a9070b56-4594-479f-87a7-2d14ebe934dd.png
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Câu hỏi trên bảng

Linh giữ nguyên ba vòng tròn trên bảng từ cuối buổi họp trước. Hai vòng đầu là *X* và *Y*; vòng thứ ba, *Z*, nằm phía trên chúng. Cô chưa nối mũi tên nào.

— Nếu mai này một đặc trưng nào đó đi cùng kết quả cần dự báo, ta sẽ gọi nó là tín hiệu hay nguyên nhân? — Lan hỏi.

Minh xoay cây bút trong tay.

— Nếu nó giúp mô hình dự báo tốt, em sẽ muốn hiểu nó giải thích điều gì.

— “Giải thích” có thể mang hai nghĩa — tôi nói. — Em muốn biết nó giúp dự đoán người khác ra sao, hay muốn biết điều gì sẽ thay đổi nếu ta can thiệp vào nó?

Minh ngừng xoay bút.

— Em đang gộp hai câu hỏi đó lại.

— Một sự gộp rất dễ mắc — Linh nói. — Nhưng nếu ta trả lời nhầm, phần còn lại có thể được tính toán rất đẹp mà vẫn không trả lời câu hỏi cần biết.

Tôi nhìn lại hai nút \\(\\kern0pt X\\) và \\(\\kern0pt Y\\). Trong ví dụ tổng quát của buổi họp này, \\(\\kern0pt X\\) chỉ một biến được ghi nhận và \\(\\kern0pt Y\\) là một kết quả cần mô tả hoặc dự báo. Chúng chưa đại diện cho đặc trưng hay kết cục cụ thể nào của PROMETHEUS. \\(\\kern0pt Z\\) cũng chỉ là một biến giả định có thể liên quan đến cả hai. Không có tập dữ liệu trong phòng để tính một mối liên hệ, càng không có căn cứ để chọn một cơ chế nhân quả.

Lan kéo ghế sát bàn hơn.

— Vậy bắt đầu bằng điều gì ta thật sự nhìn thấy được.

Đó là điểm khởi đầu tốt: trước hết phân biệt một phép tóm tắt thống kê với câu chuyện ta muốn kể về nó.

## Hiệp phương sai: hai biến cùng lệch về phía nào?

Giả sử ta quan sát \\(\\kern0pt n\\) cặp giá trị \\(\\kern0pt (x\_i,y\_i)\\). Trung bình mẫu của chúng là \\(\\bar{x}\\) và \\(\\bar{y}\\). Hiệp phương sai mẫu được định nghĩa:

$$
s\_{xy}=\\frac{1}{n-1}\\sum\_{i=1}^{n}(x\_i-\\bar{x})(y\_i-\\bar{y}).
$$

Với một tổng thể xác suất, định nghĩa tương ứng là:

$$
\\operatorname{Cov}(X,Y)
=\\operatorname{E}\\left\[(X-\\mu\_X)(Y-\\mu\_Y)\\right\],
$$

trong đó \\(\\mu\_X=\\operatorname{E}\[X\]\\), \\(\\mu\_Y=\\operatorname{E}\[Y\]\\). Hiệp phương sai lấy tích của hai độ lệch khỏi trung bình rồi lấy trung bình kỳ vọng; trong công thức mẫu, mẫu số \\(\\kern0pt n-1\\) là quy ước ước lượng hiệp phương sai tổng thể không chệch khi các cặp được lấy mẫu độc lập, đồng phân phối với phương sai hữu hạn. Nếu dùng toàn bộ hữu hạn đối tượng cần mô tả thay vì ước lượng tổng thể lớn hơn, phép chia cho \\(\\kern0pt n\\) cũng có thể phù hợp, nhưng phải nêu rõ đang dùng quy ước nào.

Tích \\((x\_i-\\bar{x})(y\_i-\\bar{y})\\) dương khi hai giá trị cùng ở trên trung bình hoặc cùng ở dưới trung bình. Nó âm khi một giá trị nằm trên trung bình còn giá trị kia nằm dưới. Những tích dương lớn và âm lớn sẽ cộng lại; hiệp phương sai là bản tóm tắt hướng cùng biến thiên ấy.

Đơn vị của hiệp phương sai là tích đơn vị của \\(\\kern0pt X\\) và \\(\\kern0pt Y\\). Nếu \\(\\kern0pt X\\) tính bằng mét còn \\(\\kern0pt Y\\) tính bằng giây, đơn vị của hiệp phương sai là mét-giây. Nếu đổi thang đo, chẳng hạn chuyển mét sang centimet, hiệp phương sai cũng đổi theo. Bởi thế, độ lớn của nó không thuận tiện để so sánh giữa những cặp biến có đơn vị khác nhau.

Hiệp phương sai cũng chỉ gói gọn một phần của cấu trúc dữ liệu. Một con số không nói cho ta biết các điểm nằm trên đường thẳng, tạo thành đường cong, hay bị chi phối bởi một vài điểm xa phần còn lại. Hãy luôn xem biểu đồ phân tán hoặc kiểm tra hình dạng dữ liệu trước khi đọc một con số tóm tắt như thể nó là toàn bộ mối quan hệ.

Minh ghi “cùng biến thiên” bên cạnh \\(\\kern0pt s\_{xy}\\).

— Vậy nếu hiệp phương sai dương, hai biến tăng cùng nhau?

— Trung bình thì tích độ lệch có xu hướng dương — tôi đáp. — Nhưng câu đó chưa cho biết bao nhiêu, chưa nói quan hệ tuyến tính tốt đến đâu, và không cho biết biến nào đi trước hay gây ra biến nào.

Linh nối một mũi tên hai chiều giữa \\(\\kern0pt X\\) và \\(\\kern0pt Y\\), rồi gạch mũi tên ấy đi.

— Với một bảng quan sát, sự đối xứng là tính chất của phép tóm tắt. Đừng biến nó thành mũi tên thời gian.

## Pearson: chuẩn hóa để đọc liên hệ tuyến tính

Hệ số tương quan Pearson chuẩn hóa hiệp phương sai bằng độ lệch chuẩn của hai biến:

$$
r\_{XY}=\\frac{s\_{xy}}{s\_xs\_y},
$$

trong đó \\(\\kern0pt s\_x\\) và \\(\\kern0pt s\_y\\) là độ lệch chuẩn mẫu. Nếu hai biến có phương sai dương, ta cũng có thể viết công thức tổng thể:

$$
\\rho\_{XY}
=\\frac{\\operatorname{Cov}(X,Y)}{\\sigma\_X\\sigma\_Y}.
$$

Vì tử số và mẫu số cùng đổi theo đơn vị, hệ số Pearson không có đơn vị. Với cách tính thông thường, giá trị của nó nằm trong đoạn \\(\\kern0pt \[-1,1\]\\). Gần \\(\\kern0pt +1\\) tương ứng với liên hệ tuyến tính dương mạnh trong mẫu; gần \\(\\kern0pt -1\\) tương ứng với liên hệ tuyến tính âm mạnh; gần 0 cho biết không thấy xu hướng tuyến tính rõ theo hệ số này.

Ở đây cần nhấn mạnh chữ *tuyến tính*. Pearson đo mức độ các điểm nằm gần một đường thẳng theo hướng tăng hoặc giảm. Nó không đo mọi dạng phụ thuộc. Chẳng hạn, nếu \\(\\kern0pt X\\) phân bố đối xứng quanh 0 và \\(\\kern0pt Y=X^2\\), giá trị lớn của \\(\\kern0pt X\\) theo cả hai phía đều đi cùng \\(\\kern0pt Y\\) lớn. Mẫu hình có thể cong rõ rệt, trong khi các tích lệch dương và âm triệt tiêu khiến tương quan Pearson bằng 0 trong tổng thể đối xứng. Trong ví dụ đối xứng ấy, tương quan tổng thể bằng 0 dù hai biến phụ thuộc nhau. Còn nếu \\(\\kern0pt r=0\\) được tính từ một mẫu, ta chỉ biết hiệp phương sai mẫu bằng 0. Điều đó không chứng minh tương quan tổng thể bằng 0 hay hai biến độc lập.

Các điểm ngoại lệ cũng có thể kéo đường thẳng và làm đổi đáng kể \\(\\kern0pt r\\). Vì thế, người phân tích nên nhìn biểu đồ, kiểm tra cách thu thập và xem liệu một số điểm có ảnh hưởng quá lớn hay không. Hệ số có thể đúng theo phép tính mà diễn giải vẫn sai nếu mẫu dữ liệu bị chọn lọc, giá trị bị ghi sai, hoặc các cặp quan sát không đại diện cho câu hỏi.

Linh xoay bảng về phía Minh.

— Nếu dùng Pearson, ta đã nói chính xác điều gì?

— Một con số tóm tắt liên hệ tuyến tính giữa hai biến đã đo trong tập dữ liệu cụ thể — Minh trả lời. — Chưa phải quan hệ theo thời gian, chưa phải nguyên nhân.

— Đúng. Và chưa phải bằng chứng rằng đặc trưng có ích cho dự báo ngoài mẫu — tôi nói. — Điều đó cần một bài toán dự báo, thời điểm dự báo, dữ liệu sẵn có lúc đó và một đánh giá phù hợp.

## Spearman: liên hệ đơn điệu qua thứ hạng

Có những quan hệ không nằm gần đường thẳng nhưng vẫn tăng hoặc giảm có trật tự. Ta có thể thay giá trị gốc bằng thứ hạng của chúng rồi tính tương quan Pearson trên các thứ hạng. Hệ số đó là tương quan hạng Spearman, thường ký hiệu \\(\\rho\_s\\). Nếu giá trị bị trùng, hạng thường được gán theo quy ước xử lý đồng hạng; vì vậy công thức rút gọn không có hạng trùng không phải lúc nào cũng áp dụng.

Với các thứ hạng \\(\\kern0pt R(X\_i)\\) và \\(\\kern0pt R(Y\_i)\\), có thể biểu diễn:

$$
\\rho\_s=\\operatorname{Corr}(R(X),R(Y)).
$$

Spearman tóm tắt mức độ quan hệ đơn điệu: khi thứ hạng của một biến tăng, thứ hạng của biến kia có xu hướng tăng hoặc giảm theo một chiều. [Tài liệu SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.spearmanr.html) mô tả nó là một thước đo phi tham số về tính đơn điệu, với hệ số trong \\(\\kern0pt \[-1,1\]\\). “Phi tham số” ở đây không có nghĩa là không có giả định hay không cần xem dữ liệu; nó nhấn mạnh rằng diễn giải không dựa trên một đường quan hệ tuyến tính giữa các giá trị gốc như cách thường gắn với Pearson.

Minh nhìn lên hai công thức.

— Vậy Spearman chịu được mọi ngoại lệ?

— Không nên kết luận như thế. Chuyển sang hạng có thể làm giảm ảnh hưởng của khoảng cách số quá lớn giữa các điểm, nhưng thứ hạng vẫn có thể đổi vì dữ liệu sai, cách lấy mẫu hay một ngoại lệ làm đảo vị trí tương đối. Chọn Spearman không xóa được vấn đề thiết kế.

Pearson và Spearman đều mô tả liên hệ quan sát. Không hệ số nào tự xác định chiều mũi tên nhân quả; cũng không hệ số nào chứng minh cơ chế hay bảo đảm rằng mối liên hệ sẽ giữ nguyên ở một nhóm khác. Ta cần thêm thiết kế, ngữ cảnh, thời điểm và kiểm tra tính khái quát nếu câu hỏi là dự báo cho dữ liệu mới.

## Dự báo và can thiệp là hai câu hỏi khác nhau

Lan khoanh tròn chữ “dự báo”.

— Hãy giả sử sau này ta thấy \\(\\kern0pt X\\) giúp dự báo \\(\\kern0pt Y\\). Điều đó có nghĩa là nếu thay đổi \\(\\kern0pt X\\), \\(\\kern0pt Y\\) cũng đổi?

— Không nhất thiết. Dự báo và giải thích nhân quả có thể cùng dùng dữ liệu, nhưng chúng đặt ra những mục tiêu khác nhau — tôi nói. — Dự báo hỏi liệu thông tin có sẵn có giúp đoán một kết quả mới trong quần thể mục tiêu hay không. Câu hỏi nhân quả hỏi điều gì sẽ xảy ra với kết quả dưới một can thiệp được định nghĩa rõ, nếu các điều kiện nhận diện phù hợp.

Ta có thể viết hai đại lượng khác nhau:

$$
P(Y=y\\mid X=x)
\\qquad\\text{và}\\qquad
P(Y=y\\mid \\operatorname{do}(X=x)).
$$

Biểu thức thứ nhất là xác suất có điều kiện quan sát: trong các trường hợp có \\(\\kern0pt X=x\\), \\(\\kern0pt Y=y\\) xảy ra với tần suất hay xác suất nào, theo phân bố dữ liệu đang xét. Biểu thức thứ hai là đại lượng can thiệp trong một mô hình nhân quả: điều gì sẽ xảy ra nếu ta đặt \\(\\kern0pt X\\) vào giá trị \\(\\kern0pt x\\) theo một can thiệp được định nghĩa, rồi xem phân bố của \\(\\kern0pt Y\\). Ký hiệu \\(\\operatorname{do}(X=x)\\) không phải một cách viết trang trí cho điều kiện hóa. Nó biểu đạt một câu hỏi can thiệp khác.

Hai đại lượng có thể trùng trong một số thiết kế và dưới một số giả định. Nhưng ta không được đồng nhất chúng chỉ vì hệ số tương quan cao, một mô hình dự báo tốt, hay một sơ đồ có mũi tên. Cần xác định can thiệp có ý nghĩa gì, quần thể nào được nhắm đến, kết quả được đo ra sao, thứ tự thời gian là gì, và các giả định nhận diện có đáng tin hay không. Các thiết kế ngẫu nhiên, dữ liệu quan sát cùng mô hình và giả định phù hợp, hay các chiến lược nhận diện khác trả lời những bài toán khác nhau; không có một công thức hiệu chỉnh chung áp dụng cho mọi bối cảnh.

Một biến không gây ra kết quả vẫn có thể hữu ích cho dự báo nếu nó được biết đúng lúc, phản ánh một mẫu hình ổn định trong quần thể mục tiêu và qua được đánh giá ngoài mẫu. Ngược lại, một yếu tố có vai trò nhân quả có thể không phải biến dự báo tốt nhất nếu dữ liệu đo nó kém hoặc không sẵn có tại thời điểm cần dự báo. Vì vậy, “có ích để dự báo” không đồng nghĩa “là nguyên nhân”, còn “có cơ chế nhân quả hợp lý” cũng không tự chứng minh khả năng dự báo.

Lan gật đầu.

— Vậy nếu mục tiêu của PROMETHEUS là ước lượng nguy cơ trong tương lai, ta không cần giả vờ rằng mỗi biến dự báo đều là nguyên nhân. Nhưng nếu muốn nói một can thiệp làm giảm nguy cơ, ta cần một câu hỏi khác và bằng chứng khác.

— Đúng. Hiện tại ta còn chưa có biến \\(\\kern0pt X\\) cụ thể để ước lượng bất cứ mối liên hệ nào — tôi nói.

## DAG: vẽ giả định, không vẽ phát hiện

Tôi viết “DAG” lên đầu bảng. Đồ thị có hướng không chu trình (directed acyclic graph, DAG) là một cách biểu diễn giả định về các quan hệ có hướng giữa biến. “Có hướng” nghĩa là mũi tên thể hiện chiều mà mô hình nhân quả đề xuất; “không chu trình” nghĩa là không có đường mũi tên đi theo một vòng kín quay lại chính nút ban đầu trong cùng đồ thị. Một DAG không phải bản đồ tương quan được thuật toán tự động khám phá, mà là cách làm rõ cấu trúc mà người phân tích đang giả định.

Trong hình dưới, \\(\\kern0pt Z\\) là nguyên nhân chung giả định của \\(\\kern0pt X\\) và \\(\\kern0pt Y\\). Ở cấu trúc thứ hai, \\(\\kern0pt S\\) là một collider giả định: hai mũi tên cùng đi vào \\(\\kern0pt S\\). Cả hai hình đều là ví dụ khái niệm; chúng không phải đồ thị được học từ PROMETHEUS.

![Hai sơ đồ: X <- Z -> Y biểu diễn nguyên nhân chung; X -> S <- Y biểu diễn biến va chạm. Cả hai là giả định, và điều kiện hóa theo S mở đường đi qua biến va chạm.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/a9070b56-4594-479f-87a7-2d14ebe934dd.png)

*Hai cấu trúc nhân quả giả định: nguyên nhân chung và điều kiện hóa trên collider. Các mũi tên là giả định minh họa, không phải cấu trúc được học từ PROMETHEUS.*


Trong sơ đồ trái, đường \\(X\\leftarrow Z\\rightarrow Y\\) là một đường nối \\(\\kern0pt X\\) và \\(\\kern0pt Y\\) qua nguyên nhân chung \\(\\kern0pt Z\\). Nếu \\(\\kern0pt Z\\) làm thay đổi cả \\(\\kern0pt X\\) và \\(\\kern0pt Y\\), ta có thể quan sát thấy liên hệ giữa \\(\\kern0pt X\\) và \\(\\kern0pt Y\\), dù không có mũi tên trực tiếp \\(X\\rightarrow Y\\). Nếu câu hỏi là hiệu ứng nhân quả của \\(\\kern0pt X\\) lên \\(\\kern0pt Y\\), đường này có thể tạo ra liên hệ không do tác động của \\(\\kern0pt X\\). Đó là lý do phải xác định các nguyên nhân chung có thể có và cách chúng được đo.

Có thể thêm vào sơ đồ một mũi tên \\(X\\rightarrow Y\\), nếu đó là một giả thuyết riêng. Khi ấy, \\(\\kern0pt X\\) và \\(\\kern0pt Y\\) có thể liên quan qua tác động trực tiếp của \\(\\kern0pt X\\), qua nguyên nhân chung \\(\\kern0pt Z\\), hoặc qua cả hai. Dữ liệu quan sát một mình không cho ta biết chính xác mũi tên nào nên thêm; các mũi tên đại diện cho kiến thức miền và giả định cần biện hộ.

Ở sơ đồ phải, hai mũi tên hội tụ tại \\(\\kern0pt S\\):

$$
X\\rightarrow S\\leftarrow Y.
$$

Trong đồ thị cơ bản này, đường từ \\(\\kern0pt X\\) đến \\(\\kern0pt Y\\) qua \\(\\kern0pt S\\) bị chặn khi chưa điều kiện hóa trên \\(\\kern0pt S\\) hay một hậu duệ phù hợp của nó. Nếu ta chỉ phân tích những trường hợp có \\(\\kern0pt S=1\\), hoặc đưa \\(\\kern0pt S\\) vào điều kiện, đường có thể mở và tạo ra liên hệ giữa \\(\\kern0pt X\\) và \\(\\kern0pt Y\\) trong tập được chọn, ngay cả khi chúng không liên hệ trong toàn bộ quần thể theo cấu trúc giả định. Vì thế, chọn mẫu hoặc kiểm soát biến không phải thao tác trung tính trong mọi đồ thị.

Linh cầm bút, vẽ thêm một ô vuông quanh \\(\\kern0pt S=1\\).

— Ta có thể vô tình chỉ nhìn những trường hợp đã được chọn vào phân tích, rồi tưởng sự liên hệ xuất hiện trong ô vuông là tính chất của cả quần thể.

— Hoặc điều chỉnh cho mọi biến có sẵn, rồi tự mở một đường mà trước đó không mở — tôi nói. — Có biến là nguyên nhân chung, có biến nằm trên đường trung gian của tác động, có biến là collider, có biến là hậu duệ của collider. Vai trò của chúng phụ thuộc câu hỏi và đồ thị. Không có quy tắc “đưa tất cả vào mô hình” an toàn cho mọi mục tiêu nhân quả.

Điều đó không có nghĩa mọi giới hạn mẫu đều tạo collider bias, cũng không có nghĩa ta phải bỏ mọi điều chỉnh. Ta phải hỏi biến nào khiến một trường hợp được quan sát hoặc đưa vào mẫu, quan hệ nào có trước theo thời gian, và ta đang ước lượng đại lượng nào. Một sơ đồ giúp nhìn rõ các giả định và hệ quả của chúng; nó không kiểm chứng các giả định thay cho dữ liệu và kiến thức miền.

## Khi tổng thể và từng nhóm kể hai câu chuyện

Linh viết “Easy” và “Hard” ở hai dòng bên trái bảng. Tôi hỏi cô định minh họa điều gì.

— Cùng một bảng có thể đổi chiều khi gộp nhóm — cô đáp. — Nhưng nếu chỉ gọi đó là “nghịch lý” rồi kết luận nhóm nào là nguyên nhân, ta vẫn chưa biết gì về cơ chế.

Để kiểm tra phép tính ngay trên bảng, chúng tôi dựng một ví dụ không liên quan đến y tế: hai phương pháp làm các bài tập dễ và khó. Mọi con số ở đây là **số liệu giả lập bằng phép dựng tay**, chỉ dùng để minh họa mẫu số và tỷ lệ. Chúng không phải kết quả của thử nghiệm, dữ liệu quan sát, hay lời khuyên chọn phương pháp.

| Nhóm bài tập | Phương pháp A | Phương pháp B |
|---|---:|---:|
| Dễ | 18/20 = 90% | 72/90 = 80% |
| Khó | 63/90 = 70% | 6/10 = 60% |
| Gộp | 81/110 ≈ 73,6% | 78/100 = 78,0% |

Trong từng nhóm, A có tỷ lệ thành công cao hơn B: 90% so với 80% ở nhóm dễ, và 70% so với 60% ở nhóm khó. Nhưng khi cộng số đếm, A có \\(\\kern0pt 18+63=81\\) thành công trên \\(\\kern0pt 20+90=110\\) lượt, xấp xỉ 73,6%. B có \\(\\kern0pt 72+6=78\\) thành công trên \\(\\kern0pt 90+10=100\\) lượt, bằng 78%. Tỷ lệ gộp vì vậy cao hơn ở B.

Sự đảo chiều xuất hiện vì tỉ trọng lượt làm bài dễ và khó khác nhau giữa hai phương pháp. A có \\(\\kern0pt 20/110\\) lượt thuộc nhóm dễ, còn B có \\(\\kern0pt 90/100\\) lượt thuộc nhóm dễ. Các mẫu số không phân bố giống nhau giữa hai cột. Bảng không nói phương pháp nào sẽ tốt hơn nếu áp dụng trong một tình huống cụ thể, cũng không giải thích vì sao một người được giao bài dễ hay khó.

Ta có thể thấy rõ phép gộp là trung bình có trọng số. Với một nhóm \\(\\kern0pt g\\), đặt \\(\\kern0pt p\_{Ag}\\) là tỷ lệ thành công của A trong nhóm đó và \\(\\kern0pt w\_{Ag}\\) là phần số lượt của A thuộc nhóm đó. Khi ấy:

$$
p\_A=\\sum\_g w\_{Ag}p\_{Ag},\\qquad \\sum\_g w\_{Ag}=1.
$$

Tương tự cho B, nhưng các trọng số \\(\\kern0pt w\_{Bg}\\) có thể khác \\(\\kern0pt w\_{Ag}\\). Vì vậy, ngay cả khi \\(\\kern0pt p\_{Ag}>p\_{Bg}\\) trong từng nhóm, không có bảo đảm rằng \\(\\kern0pt p\_A>p\_B\\) sau khi dùng hai bộ trọng số khác nhau. Sự khác biệt giữa so sánh có điều kiện theo nhóm và so sánh biên trên toàn bộ mẫu là vấn đề cấu thành phép tính, không phải phép màu hay lỗi cộng số.

Hiện tượng quan hệ biên và quan hệ trong các tầng khác nhau thường được gọi chung là nghịch lý Simpson, dù cách dùng thuật ngữ thay đổi giữa các tài liệu. Điểm quan trọng cho cuộc điều tra của chúng tôi không phải gắn nhãn cho nhanh. Một bảng gộp và bảng phân tầng có thể phù hợp với nhiều cấu trúc nhân quả khác nhau; một sự đảo chiều không tự nó chứng minh có nhiễu, không chọn ra biến cần hiệu chỉnh, và không xác định hiệu ứng can thiệp. Tùy câu hỏi và cấu trúc, so sánh biên hoặc có điều kiện mới là đại lượng phù hợp.

Minh chỉ vào dòng “Khó”.

— Nếu đây là dữ liệu thật, ta cần biết vì sao số lượt ở từng nhóm lại khác như vậy trước khi so sánh tổng?

— Đúng. Và “dữ liệu thật” vẫn chưa đủ — Linh nói. — Ta phải biết cách nhóm được tạo, ai được đưa vào, và câu hỏi nào muốn trả lời. Một phân tầng có thể làm rõ khác biệt về thành phần; phân tầng sai biến hoặc sai mục tiêu cũng có thể làm lệch câu trả lời.

Lan nhìn những chữ “Dễ” và “Khó”.

— Ví dụ này không nói gì về bệnh nhân hay chăm sóc.

— Không nói gì cả — tôi đáp. — Nó chỉ cho thấy các mẫu số và thành phần nhóm có thể làm thay đổi một tỷ lệ gộp. Chúng ta không được chuyển kết quả của bảng dựng này sang y tế.

## Từ biểu đồ sang câu hỏi điều tra

Tôi viết một danh sách ngắn dưới hai sơ đồ:

1. Ta muốn mô tả, dự báo hay ước lượng tác động của một can thiệp?
2. Quần thể mục tiêu, đơn vị phân tích, biến phơi nhiễm hoặc can thiệp và kết quả được định nghĩa thế nào?
3. Thứ tự thời gian giữa các biến ra sao; biến nào có thể là nguyên nhân chung, biến trung gian, collider hoặc yếu tố chọn mẫu?
4. Tập dữ liệu được hình thành bằng cách nào, ai không được quan sát, và một trường hợp được chọn vào phân tích vì lý do gì?
5. Nếu muốn diễn giải nhân quả, thiết kế và giả định nào có thể nhận diện đại lượng cần ước lượng; những giả định nào phải được kiểm tra hoặc thảo luận với chuyên gia miền?

Đây không phải danh sách kiểm tra để tự động chứng minh nguyên nhân. Nó buộc nhóm phải phát biểu câu hỏi và giả định trước khi diễn giải một hệ số hay chọn biến điều chỉnh. Một bảng có thể cho thấy hai thứ cùng xuất hiện; nó không tự vẽ được mũi tên của cơ chế tạo ra chúng.

— Còn dự báo? — Minh hỏi.

— Cũng cần định nghĩa quần thể, thời điểm, thông tin sẵn có và cách đánh giá — tôi nói. — Chỉ khác là ta không cần khẳng định mỗi tín hiệu dự báo là nguyên nhân. Một biến có thể có giá trị dự báo mà không có vai trò can thiệp trực tiếp, miễn là mối liên hệ đó ổn định và được kiểm tra trong mục tiêu dự báo cụ thể.

Lan đặt nắp bút lên bàn.

— Và bất kể là dự báo hay nhân quả, một con số không tự trở thành một chỉ dẫn chăm sóc.

— Đúng. Trước khi nói về ứng dụng, phải biết con số trả lời câu hỏi gì và nó dựa trên dữ liệu nào.

Tôi ghi lại rằng PC001 chưa có biến \\(\\kern0pt X\\) được chọn, chưa có liên hệ \\(\\kern0pt X,Y\\) được quan sát và chưa có giả thuyết nhân quả nào được xác nhận. Chúng tôi không có dữ liệu để tính hiệp phương sai, Pearson, Spearman hay một so sánh phân tầng. Phần này không chạy thử nghiệm phần mềm; bảng “Dễ/Khó” chỉ là số liệu được dựng bằng tay.

Minh xóa chữ “giải thích” ở cạnh nút \\(\\kern0pt X\\), rồi viết bên dưới hai câu hỏi riêng: “Dự báo điều gì?” và “Can thiệp vào đâu?”

— Trước khi gắn nhãn cho một biến — cậu nói — ta phải biết ta đang cố trả lời câu nào.

Linh bước sang phần bảng còn trống, nơi cô đã phác một trục ngang và một trục dọc.

— Buổi tới, ta sẽ thử biểu diễn mỗi đối tượng bằng nhiều tọa độ — cô nói. — Khi đó, khoảng cách giữa hai điểm sẽ phụ thuộc vào cách ta định nghĩa các chiều.

Tôi nhìn lại những nút chưa có tên thực tế. Chúng tôi đã có cách nói rõ hơn về những gì một liên hệ không thể chứng minh. Bước tiếp theo là hiểu cách các phép đo biến thành một điểm trong không gian, mà không nhầm tọa độ với lời giải thích về nguyên nhân.

## Tài liệu tham khảo và đọc thêm

- Greenland, Pearl và Robins, *Causal Diagrams for Epidemiologic Research* (1999), về sơ đồ nhân quả và kiểm soát nhiễu. https://doi.org/10.1097/00001648-199901000-00008
- Shmueli, *To Explain or to Predict?* (2010), về mục tiêu giải thích và dự báo. https://doi.org/10.1214/10-STS330
