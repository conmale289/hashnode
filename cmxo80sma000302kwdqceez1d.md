---
title: "Chương 9: Một bệnh nhân trong không gian nhiều chiều"
datePublished: 2026-12-15T04:48:09.429Z
cuid: cmxo80sma000302kwdqceez1d
slug: predictive-healthcare-ch009
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2d6ff5c0-743a-43c7-856b-d2e542c92e3a.png
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Hai trục chưa có ý nghĩa

Trên bảng vẫn còn hai trục Linh vẽ ở cuối buổi họp trước. Một trục ngang, một trục dọc, giao nhau gần giữa bảng. Cạnh đó là câu hỏi Minh ghi lại: “Dự báo điều gì?”

Minh đặt laptop xuống bàn.

— Nếu sau này mỗi lượt dự báo là một điểm, ta có thể nói hai điểm gần nhau nghĩa là hai trường hợp giống nhau không?

— Giống nhau về điều gì? — tôi hỏi.

— Về dữ liệu. Có lẽ về trạng thái bệnh nhân.

Lan ngẩng lên.

— Em vừa chuyển từ “điểm gần” sang “trạng thái bệnh nhân”. Em cho chị xem các tọa độ đó là gì đã.

Minh cười, hơi ngượng.

— Hiện giờ thì chưa có tọa độ thật. Em đang hỏi về cách biểu diễn.

— Tốt. Vậy ta giữ câu hỏi ở mức hình học trước — tôi nói. — Một điểm chỉ có nghĩa theo những trục ta đã chọn, đơn vị ta dùng và phép đo khoảng cách ta áp dụng.

Linh viết lên bảng bốn cặp số. Cô đặt nhãn G0 cạnh hai dòng đầu và G1 cạnh hai dòng sau.

| Hàng dựng | \\(\\kern0pt x\_1\\) | \\(\\kern0pt x\_2\\) | Nhãn hiển thị |
|---|---:|---:|---|
| A | 1 | 2 | G0 |
| B | 2 | 1 | G0 |
| C | 3 | 4 | G1 |
| D | 4 | 3 | G1 |

— Bốn hàng này là toàn bộ ví dụ — cô nói. — Không phải bệnh nhân, không phải chỉ số sinh học, cũng không phải kết quả của một mô hình. Ta cần một hình đủ nhỏ để tự kiểm tra từng phép tính.

Lan chỉ vào cột nhãn.

— Còn G0 và G1?

— Chỉ để tô màu cho hình — Linh đáp. — Không đi vào phép tính PCA.

Tôi gật đầu. Trong PROMETHEUS, PC001 vẫn chưa có biến đầu vào được chọn, chưa có tập dữ liệu hay vector nào để so sánh. Bốn hàng của Linh là một cấu trúc toán học được dựng riêng cho cuộc họp. Chúng giúp ta kiểm tra hình học, không nói điều gì về một người bệnh hay một dự báo thật.

## Từ số đơn đến điểm trong không gian

Một số như \\(\\kern0pt 7\\) là một đại lượng vô hướng. Một danh sách có thứ tự như \\(\\kern0pt (1,2)\\) là một vector hai chiều. Nếu mỗi hàng là một ví dụ và mỗi cột là một tọa độ, bốn hàng của Linh tạo thành ma trận:

$$
X=
\\begin{bmatrix}
1&2\\\\
2&1\\\\
3&4\\\\
4&3
\\end{bmatrix}
\\in\\mathbb{R}^{4\\times 2}.
$$

Ký hiệu \\(\\mathbb{R}^{4\\times2}\\) cho biết ma trận có bốn hàng và hai cột. Mỗi hàng \\(\\mathbf{x}\_i\\in\\mathbb{R}^{2}\\) là một vector, mỗi cột là một tọa độ. Trong bài toán học máy, ta thường tổng quát hóa thành \\(\\kern0pt n\\) ví dụ với \\(\\kern0pt p\\) đặc trưng, nên \\(X\\in\\mathbb{R}^{n\\times p}\\). Nếu dữ liệu còn có trục thời gian, có thể dùng tensor \\(X\\in\\mathbb{R}^{n\\times T\\times p}\\): \\(\\kern0pt n\\) ví dụ, \\(\\kern0pt T\\) thời điểm hoặc khoảng thời gian, \\(\\kern0pt p\\) đặc trưng mỗi thời điểm. Tên gọi “tensor” ở đây nhấn mạnh cấu trúc nhiều trục; nó không tự nói dữ liệu có ý nghĩa gì.

Trong một hệ thống thật, trước khi tạo ma trận cần định nghĩa từng cột: giá trị đó biểu diễn gì, đơn vị nào, được tạo bằng phép tính nào, lúc nào đã sẵn có, và xử lý ra sao nếu không có phép đo. Nếu hai cột đổi chỗ, vector đã mang nghĩa khác. Nếu một giá trị được cập nhật sau thời điểm dự báo mà ta đưa ngược vào lịch sử, biểu diễn ấy không còn khớp với thông tin hệ thống thật sự có lúc đó. Tính đúng của hình học phụ thuộc vào tính đúng của dữ liệu đầu vào, chứ không chỉ vào phép nhân ma trận.

Linh kẻ một mũi tên từ bảng sang trục tọa độ.

— Với ví dụ này, một hàng thành một điểm. Nhưng nếu hai cột là hai đơn vị đo khác nhau thì khoảng cách giữa các điểm có thể bị chi phối bởi cột lớn hơn.

— Chính xác — tôi nói. — Trước khi nói hai điểm gần hay xa, ta phải hỏi gần theo quy tắc nào.

## Khoảng cách là một lựa chọn

Gọi hai vector là \\(\\mathbf{x},\\mathbf{y}\\in\\mathbb{R}^p\\). Khoảng cách Euclid, hay chuẩn \\(\\kern0pt L\_2\\), là độ dài đường thẳng giữa hai điểm:

$$
d\_2(\\mathbf{x},\\mathbf{y})
=\\|\\mathbf{x}-\\mathbf{y}\\|\_2
=\\sqrt{\\sum\_{j=1}^{p}(x\_j-y\_j)^2}.
$$

Khoảng cách Manhattan, hay chuẩn \\(\\kern0pt L\_1\\), cộng độ lớn chênh lệch trên từng trục:

$$
d\_1(\\mathbf{x},\\mathbf{y})
=\\|\\mathbf{x}-\\mathbf{y}\\|\_1
=\\sum\_{j=1}^{p}|x\_j-y\_j|.
$$

Chúng dùng cùng tọa độ nhưng tổng hợp khác nhau. \\(\\kern0pt L\_2\\) bình phương từng chênh lệch rồi lấy căn, nên một sai khác lớn có ảnh hưởng mạnh hơn. \\(\\kern0pt L\_1\\) cộng độ lớn tuyến tính, và trong một số bài toán tối ưu có thể ít bị một tọa độ rất lớn chi phối hơn. Cả hai vẫn phụ thuộc đơn vị và tỷ lệ các trục. Không có chuẩn nào tự mang ý nghĩa “giống nhau” cho mọi mục đích.

Với hai vector khác không, cosine similarity so sánh góc giữa chúng:

$$
\\operatorname{cos}(\\mathbf{x},\\mathbf{y})
=\\frac{\\mathbf{x}^{\\mathsf T}\\mathbf{y}}
{\\|\\mathbf{x}\\|\_2\\|\\mathbf{y}\\|\_2}.
$$

Cosine distance thường được định nghĩa là \\(1-\\operatorname{cos}(\\mathbf{x},\\mathbf{y})\\). Nếu một vector là bội số dương của vector kia, hướng của chúng trùng nhau nên độ tương đồng cosine bằng 1, dù độ lớn có thể rất khác. Do đó, cosine nhấn mạnh hướng so với gốc tọa độ và bỏ qua một phần thông tin về độ lớn. Nếu một vector bằng không, mẫu số bằng không và biểu thức này không được định nghĩa như trên.

Ta thử hàng A và C:

$$
\\mathbf{x}\_A=(1,2),\\qquad
\\mathbf{x}\_C=(3,4),\\qquad
\\mathbf{x}\_C-\\mathbf{x}\_A=(2,2).
$$

Vậy \\(d\_2(A,C)=\\sqrt{2^2+2^2}=\\sqrt8\\approx2{,}83\\), còn \\(\\kern0pt d\_1(A,C)=|2|+|2|=4\\). Tích vô hướng là \\(1\\cdot3+2\\cdot4=11\\); độ dài hai vector lần lượt là \\(\\sqrt5\\) và \\(\\kern0pt 5\\), nên cosine similarity bằng \\(11/(5\\sqrt5)\\approx0{,}984\\). Các con số đều chính xác theo phép tính, nhưng chúng chỉ mô tả hai vector trừu tượng này.

Minh nhìn vào biểu đồ.

— Nếu đổi \\(\\kern0pt x\_1\\) từ mét sang centimet, hai điểm có thay đổi không?

— Điểm được ghi bằng con số khác — Linh nói. — Nhưng đại lượng vật lý có thể vẫn như cũ. Điều quan trọng là phép đo khoảng cách ngây thơ sẽ coi các con số mới là tọa độ trực tiếp.

Để thấy độ nhạy, ta nhân tọa độ \\(\\kern0pt x\_1\\) của mọi điểm với 100, giữ nguyên \\(\\kern0pt x\_2\\). Chênh lệch A–C khi đó là \\(\\kern0pt (200,2)\\). Khoảng cách Euclid trở thành:

$$
\\sqrt{200^2+2^2}=\\sqrt{40004}\\approx200{,}01.
$$

Trước phép đổi, nó xấp xỉ \\(\\kern0pt 2{,}83\\). Vị trí tương đối theo nghĩa đời thường chưa hề được bàn đến; ta chỉ thay cách ghi một trục, nhưng hình học của \\(\\kern0pt L\_2\\) đã thay đổi rất nhiều. Nếu các cột có thang số khác nhau, một trục có thể lấn át khoảng cách chỉ vì đơn vị hoặc biên độ số học.

Điều này không chứng minh phải luôn chuẩn hóa dữ liệu. Nếu một độ lớn lớn hơn thật sự mang thông tin cần thiết cho mục tiêu, ép các trục về cùng độ lệch chuẩn cũng thay đổi câu hỏi. Chuẩn hóa là quyết định về trọng số tương đối, không phải nút “sửa dữ liệu” trung tính.

## Chuẩn hóa và những thống kê được học

Một phép biến đổi thường dùng là z-score theo từng cột:

$$
z\_{ij}=\\frac{x\_{ij}-\\mu\_j}{\\sigma\_j},
$$

trong đó \\(\\mu\_j\\) là trung bình của cột \\(\\kern0pt j\\), \\(\\sigma\_j\\) là độ lệch chuẩn dùng cho cột đó. Sau khi trừ trung bình, cột được định tâm quanh 0; sau khi chia cho độ lệch chuẩn, một đơn vị mới tương ứng với một độ lệch chuẩn theo mẫu dùng để ước lượng. Kết quả không tự trở thành phân phối chuẩn, và hai cột chuẩn hóa cũng không nhất thiết độc lập.

Trong ví dụ bốn điểm, trung bình mỗi cột đều bằng \\(\\kern0pt 2{,}5\\), và phương sai mẫu hai cột đều bằng \\(\\kern0pt 5/3\\). Chia cả hai cột cho cùng độ lệch chuẩn sẽ không đổi hướng tương đối giữa chúng; đó không phải ví dụ để chứng minh chuẩn hóa luôn sửa được khoảng cách. Nó chỉ cho thấy công thức áp dụng từng cột, còn hiệu ứng phụ thuộc vào số liệu và lựa chọn biến đổi.

Trong quy trình dự báo, trung bình và độ lệch chuẩn phải được ước lượng trên phần dữ liệu huấn luyện. Ta lưu chúng lại, rồi áp dụng đúng các số ấy cho dữ liệu kiểm định hoặc dữ liệu đến sau. Nếu tính lại trung bình từ tập kiểm định, thông tin của tập đó đã ảnh hưởng đến phép biến đổi trước khi đánh giá. Với PCA cũng vậy: các trục chính phải được học trên tập huấn luyện rồi dùng để biến đổi tập giữ lại, không tái ước lượng trên từng tập theo cách làm rò rỉ thông tin.

Chuẩn hóa cũng có thể khuếch đại một cột có phương sai rất nhỏ. Nếu cột đó chủ yếu là nhiễu đo lường, chia cho độ lệch chuẩn nhỏ có thể khiến nhiễu nhận trọng số lớn. Ngoại lệ cũng có thể kéo trung bình và độ lệch chuẩn. Với cột hằng số, \\(\\sigma\_j=0\\), phép chia không xác định; cần quy ước xử lý hoặc loại cột theo một quy trình được định nghĩa, chứ không thể giả vờ mẫu số khác không. Các quyết định này phụ thuộc dữ liệu huấn luyện và mục tiêu, chưa thể chọn cho PC001 khi chưa có tập dữ liệu hay đặc trưng.

## Hiệp phương sai nhìn thấy hướng biến động chung

Tôi quay lại ma trận của Linh. Trước khi tìm trục mới, ta cần đo hai cột biến thiên cùng nhau ra sao. Gọi \\(\\bar{x}\_j\\) là trung bình mẫu của cột \\(\\kern0pt j\\). Ma trận đã trừ trung bình, thường gọi \\(\\kern0pt X\_c\\), có được bằng cách lấy mỗi cột của \\(\\kern0pt X\\) trừ đi trung bình cột ấy. Với \\(\\kern0pt n\\) hàng và \\(\\kern0pt p\\) cột:

$$
X\_c\\in\\mathbb{R}^{n\\times p},
\\qquad
S=\\frac{X\_c^{\\mathsf T}X\_c}{n-1}\\in\\mathbb{R}^{p\\times p}.
$$

Ma trận \\(\\kern0pt S\\) là ma trận hiệp phương sai mẫu. Chia cho \\(\\kern0pt n-1\\) là quy ước dùng ở đây để ước lượng hiệp phương sai tổng thể từ các hàng được xem như mẫu độc lập, cùng phân phối, với phương sai hữu hạn. Nếu mục tiêu chỉ là mô tả chính xác một tập hữu hạn đã quan sát, có thể dùng một quy ước mẫu số khác như \\(\\kern0pt n\\); điều quan trọng là nêu rõ phép tính. Trong ví dụ này, bốn hàng là tập dựng để minh họa, nên \\(\\kern0pt n-1=3\\) là lựa chọn ước lượng được khai báo, không phải phát biểu rằng các điểm đại diện cho người hay quần thể nào.

Các trung bình là \\(\\kern0pt (2{,}5,2{,}5)\\), nên:

$$
X\_c=
\\begin{bmatrix}
-1{,}5&-0{,}5\\\\
-0{,}5&-1{,}5\\\\
0{,}5&1{,}5\\\\
1{,}5&0{,}5
\\end{bmatrix}.
$$

Khi nhân \\(X\_c^{\\mathsf T}X\_c\\), tổng bình phương của mỗi cột bằng \\(\\kern0pt 5\\), còn tổng tích chéo bằng \\(\\kern0pt 3\\). Do đó:

$$
S=\\frac{1}{3}
\\begin{bmatrix}5&3\\\\3&5\\end{bmatrix}
=\\begin{bmatrix}5/3&1\\\\1&5/3\\end{bmatrix}.
$$

Hai phần tử trên đường chéo là phương sai mẫu từng cột; hai phần tử ngoài đường chéo đều là hiệp phương sai mẫu. Tương quan mẫu ở đây là \\(\\kern0pt 1/(5/3)=0{,}6\\): cùng biến thiên dương, nhưng không hoàn hảo. Đây là phép tính trên đúng bốn hàng của ví dụ, không phải ước lượng quan hệ trong một tập bệnh nhân.

Ma trận hiệp phương sai còn giúp nói rõ vì sao khoảng cách Euclid có thể đếm lặp một hướng biến động. Với tọa độ tương quan, thay đổi đồng thời trên hai trục có thể là cùng một hướng thông tin. Euclid vẫn cộng bình phương trên từng tọa độ như thể các trục trực giao, nên một hướng chung có thể đóng góp nhiều lần. Điều đó không biến Euclid thành sai: nó cho thấy cách đo phụ thuộc vào cách biểu diễn và câu hỏi ta muốn trả lời.

## Mahalanobis và hình học có tính đến hiệp phương sai

Một khoảng cách có thể điều chỉnh theo độ lớn và cấu trúc hiệp phương sai là Mahalanobis. Đối với hai vector \\(\\mathbf{x},\\mathbf{y}\\) và ma trận hiệp phương sai khả nghịch \\(\\Sigma\\):

$$
d\_M^2(\\mathbf{x},\\mathbf{y})
=(\\mathbf{x}-\\mathbf{y})^{\\mathsf T}
\\Sigma^{-1}(\\mathbf{x}-\\mathbf{y}).
$$

Lấy căn bậc hai cho khoảng cách \\(\\kern0pt d\_M\\). Nếu so sánh một điểm với trung bình \\(\\boldsymbol{\\mu}\\), dùng \\(\\mathbf{x}-\\boldsymbol{\\mu}\\) thay cho hiệu hai điểm. Ma trận nghịch đảo làm thay đổi trọng số theo phương sai và hiệp phương sai trong mẫu tham chiếu. Công thức cần ma trận khả nghịch; nếu có cột dư thừa tuyến tính hoặc ít hàng hơn số chiều, ma trận có thể không khả nghịch. Khi đó phải chọn một cách xử lý được biện minh, như giảm chiều hoặc ước lượng có điều chuẩn; không thể âm thầm dùng nghịch đảo như thể luôn tồn tại.

Trong ví dụ, định thức của \\(\\kern0pt S\\) là \\(\\kern0pt 16/9\\), nên:

$$
S^{-1} =
\\begin{bmatrix}
15/16&-9/16\\\\
-9/16&15/16
\\end{bmatrix}.
$$

Hiệu A–C có thể lấy \\(\\kern0pt (2,2)\\) hoặc \\(\\kern0pt (-2,-2)\\); vì biểu thức bậc hai đối xứng, kết quả như nhau. Với \\(\\Delta=(2,2)\\):

$$
d\_M^2
=\\Delta^{\\mathsf T}S^{-1}\\Delta
=3.
$$

Trong khi \\(\\kern0pt d\_2^2=8\\), Mahalanobis cho \\(\\kern0pt 3\\), vì ma trận tham chiếu đã tính đến sự biến thiên chung trên hai tọa độ. Không nên so trực tiếp 3 với 8 như hai đại lượng cùng thang; công thức khác nhau. Quan trọng hơn, giá trị đó không phải xác suất, rủi ro, điểm bất thường y tế hay mức độ giống nhau về mặt lâm sàng. Nó chỉ là kết quả của một ma trận hiệp phương sai cụ thể trên dữ liệu được chọn.

Minh nhìn lại hai điểm trên bảng.

— Vậy Mahalanobis cần một nhóm tham chiếu. Nếu nhóm đó thay đổi, hình học cũng thay đổi?

— Đúng — Linh đáp. — Và với số hàng nhỏ hoặc ma trận gần suy biến, nghịch đảo có thể nhạy với một vài điểm. Điều chỉnh theo hiệp phương sai không loại bỏ câu hỏi “so sánh theo mục đích nào?”

Lan khoanh vùng quanh hai điểm A và C rồi dừng bút.

— Trong ví dụ toán học thì ta biết tọa độ do mình tự đặt. Nếu có hồ sơ thật, ai quyết định hai giá trị đó có cùng ý nghĩa để đưa vào khoảng cách?

Không ai trả lời ngay. Đó là câu hỏi về nguồn dữ liệu, đơn vị, phép đo và ngữ cảnh, không thể suy ra từ một phép nghịch đảo ma trận.

## PCA: xoay hệ tọa độ để giữ nhiều phương sai nhất

Linh kẻ một đường chéo qua đám điểm.

— Nếu các cột biến động cùng hướng, ta có thể biểu diễn lại theo một trục đi qua vùng biến động lớn nhất. Phần còn lại nằm trên một trục vuông góc.

Đó là trực giác của phân tích thành phần chính, PCA. Ta bắt đầu với ma trận đã định tâm \\(\\kern0pt X\_c\\) và chọn một vector đơn vị \\(\\mathbf{v}\\). Mỗi hàng được chiếu lên vector này bằng tích vô hướng. Phương sai các điểm chiếu bằng:

$$
\\operatorname{Var}(X\_c\\mathbf{v})
=\\mathbf{v}^{\\mathsf T}S\\mathbf{v},
\\qquad
\\|\\mathbf{v}\\|\_2=1.
$$

Ta muốn tìm hướng đơn vị làm phương sai chiếu lớn nhất. Dùng nhân tử Lagrange cho ràng buộc \\(\\mathbf{v}^{\\mathsf T}\\mathbf{v}=1\\):

$$
\\mathcal{L}(\\mathbf{v},\\lambda)
=\\mathbf{v}^{\\mathsf T}S\\mathbf{v}
-\\lambda(\\mathbf{v}^{\\mathsf T}\\mathbf{v}-1).
$$

Đạo hàm theo \\(\\mathbf{v}\\) bằng 0 cho:

$$
S\\mathbf{v}=\\lambda\\mathbf{v}.
$$

Vì thế hướng cực đại là vector riêng ứng với trị riêng lớn nhất của ma trận hiệp phương sai. Những vector riêng kế tiếp tạo thành các thành phần vuông góc, theo thứ tự trị riêng giảm dần. Một trị riêng cho biết phương sai theo hướng thành phần tương ứng.

Với ma trận dựng của chúng ta, hai vector riêng đơn vị và trị riêng là:

$$
\\mathbf{v}\_1=\\frac{1}{\\sqrt2}\\begin{bmatrix}1\\\\1\\end{bmatrix},
\\quad \\lambda\_1=\\frac83;
\\qquad
\\mathbf{v}\_2=\\frac{1}{\\sqrt2}\\begin{bmatrix}1\\\\-1\\end{bmatrix},
\\quad \\lambda\_2=\\frac23.
$$

Có thể kiểm tra trực tiếp \\(S\\mathbf{v}\_1=(8/3)\\mathbf{v}\_1\\) và \\(S\\mathbf{v}\_2=(2/3)\\mathbf{v}\_2\\). Tổng phương sai là tổng trị riêng, \\(\\kern0pt 8/3+2/3=10/3\\). Tỷ lệ phương sai được giữ lại bởi thành phần thứ nhất là:

$$
\\frac{\\lambda\_1}{\\lambda\_1+\\lambda\_2}
=\\frac{8/3}{10/3}=0{,}8.
$$

Nghĩa là nếu chỉ giữ PC1, phép chiếu bảo toàn 80% tổng phương sai của đúng bốn điểm đã dựng, theo ma trận hiệp phương sai và quy ước ở trên. Nó không có nghĩa 80% “thông tin y tế”, 80% khả năng dự báo hay 80% giá trị lâm sàng được giữ lại.

Nếu ta xếp \\(\\kern0pt k\\) vector riêng được chọn thành ma trận \\(V\_k\\in\\mathbb{R}^{p\\times k}\\), điểm chiếu là:

$$
T=X\_cV\_k\\in\\mathbb{R}^{n\\times k}.
$$

Khi \\(\\kern0pt k=p\\) và các vector tạo thành một cơ sở trực chuẩn, phép xoay vẫn giữ đủ tọa độ, chỉ biểu diễn chúng theo trục mới. Khi \\(\\kern0pt k<p\\), ta bỏ các hướng còn lại. Khi ấy, tái dựng xấp xỉ là \\(\\widehat{X}\_c=TV\_k^{\\mathsf T}\\); thành phần sai khác \\(X\_c-\\widehat{X}\_c\\) là thông tin hình học đã bỏ trong phép nén. PCA chọn các hướng theo phương sai, không theo nhãn, tác động nhân quả hay tầm quan trọng đối với một kết quả cụ thể.

Hình của Linh cho thấy hệ quả cụ thể. PC1 đi theo \\((1,1)/\\sqrt2\\). Điểm A, sau khi trừ trung bình, là \\(\\kern0pt (-1{,}5,-0{,}5)\\), nên tọa độ chiếu bằng \\(-\\sqrt2\\). Điểm B là \\(\\kern0pt (-0{,}5,-1{,}5)\\), cũng chiếu thành \\(-\\sqrt2\\). Tương tự, C và D cùng chiếu thành \\(+\\sqrt2\\). Nếu chỉ giữ trục PC1, A và B trở thành cùng một điểm một chiều; C và D cũng vậy. Phép chiếu xóa khác biệt giữa các cặp này, dù hình ban đầu có thể phân biệt chúng. Nhãn G0/G1 không tham gia vào phép tính.

![Ô trái: hai điểm A, B thuộc nhóm G0 và C, D thuộc nhóm G1, hai trục cùng tỷ lệ, có đường chéo PC1. Ô phải: điểm PC1, A và B trùng nhau tại trừ căn hai, C và D trùng nhau tại căn hai; độ lệch dọc chỉ để tách nhãn.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2d6ff5c0-743a-43c7-856b-d2e542c92e3a.png)

*Bốn tọa độ hai chiều được dựng để minh họa PCA; nhãn nhóm chỉ để hiển thị. Khi chiếu lên PC1, A trùng điểm với B và C trùng điểm với D.*


Hình dùng cùng bốn tọa độ đã cho. Các phép chiếu có thể kiểm tra bằng cách thay từng tọa độ vào vector PC1 ở trên.

## Ghi chú thực thi

Hình và các kết quả dùng bốn tọa độ trên đã được kiểm tra bằng một chương trình Python tiêu chuẩn chạy cục bộ ngày 12/12/2026, ngoài cuộc họp hư cấu tháng 10. Lệnh chạy dùng kho mã riêng của tác giả, chưa công khai. Phép chạy chỉ kiểm tra các phép tính được mã hóa trên bốn điểm giả lập, không phân tích dữ liệu PROMETHEUS hay dữ liệu bệnh nhân.

## Điểm gần cho một mục tiêu cụ thể

Minh quay lại câu hỏi ban đầu.

— Vậy nếu điểm gần trên hình, ta chỉ có thể nói gần theo các trục và quy tắc đã chọn.

— Đúng — tôi nói. — Nếu bỏ chiều, có thể ta còn làm cho những điểm khác nhau trở nên trùng nhau. Nếu chuẩn hóa, trọng số lại đổi. Nếu dùng Mahalanobis, ta đưa một ma trận tham chiếu vào định nghĩa khoảng cách. Mỗi lựa chọn trả lời một câu hỏi hình học nhất định.

Lan quay lại nhìn hình.

— Và không lựa chọn nào tự nói hai người có cùng tình trạng hay cần cùng một hành động.

— Đúng. Để nói về ý nghĩa lâm sàng, trước hết phải có biến thật, đơn vị, nguồn, thời điểm sẵn có, cách xử lý giá trị thiếu và người có chuyên môn phù hợp để diễn giải. Chúng ta chưa có những điều đó cho PC001.

Tôi ghi một danh sách bên cạnh ma trận: tên và thứ tự từng tọa độ; đơn vị; cách biến đổi; dữ liệu dùng để học tham số biến đổi; quy tắc cho thiếu hoặc chưa sẵn có; và mục tiêu mà phép đo khoảng cách hay phép chiếu được dùng để hỗ trợ. Nếu một mô hình tương lai cần phép chuẩn hóa hoặc PCA, các tham số phải được học trong phần huấn luyện rồi áp dụng nhất quán cho dữ liệu giữ lại. Các giá trị đến muộn không thể đi vào vector của một thời điểm dự báo trước khi chúng sẵn có.

Đó là một hợp đồng biểu diễn tối thiểu, chưa phải danh sách đặc trưng, chuẩn hóa hay số chiều được chọn. PC001 vẫn là một đề xuất nghiên cứu, không có vector đặc trưng, ngưỡng, mô hình hay quyết định lâm sàng. Bốn hàng trên bảng chỉ giúp chúng tôi nhìn thấy các lựa chọn toán học trước khi gắn chúng vào dữ liệu nào khác.

Minh lấy bút viết \\(f(\\mathbf{x})\\) ở phần bảng còn trống.

— Bây giờ ta biết \\(\\mathbf{x}\\) có thể là một vector. Nếu cần một điểm nguy cơ minh bạch, bước kế tiếp là chọn hàm nào biến vector ấy thành xác suất — nếu có dữ liệu và mục tiêu được định nghĩa.

Tôi nhìn lại hai trục ban đầu. Chúng không còn trống, nhưng cũng chưa trở thành dữ liệu của một bệnh nhân. Trước khi nói rằng hai điểm giống nhau, ta phải nói chúng được đặt ở đâu, theo đơn vị nào và cho câu hỏi nào.

## Tài liệu tham khảo và đọc thêm

- Jolliffe và Cadima, *Principal component analysis: a review and recent developments* (2016), về thành phần chính và phương sai. https://doi.org/10.1098/rsta.2015.0202
