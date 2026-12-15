---
title: "Chương 24: Những cánh cổng quyết định điều gì cần được ghi nhớ"
datePublished: 2026-12-15T04:50:51.995Z
cuid: cmxo84a2y000002pa6snlh3ja
slug: predictive-healthcare-ch024
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Câu hỏi trên mép trang

Sáng hôm sau, Minh đặt trang giấy hôm trước cạnh một tờ khác có ba cột: “đã đo”, “không có giá trị”, và “chưa biết có sẵn lúc dự báo hay không”. Trên trang cũ, cậu đã vẽ một ô nhận dữ liệu mới và một ô mang trạng thái từ bước trước. Câu hỏi ở cuối buổi trước vẫn còn đó: cỗ máy nên mang phần nào của quá khứ đi tiếp, giữ lại, hay bỏ?

“Nếu em thêm một cổng quên,” Minh nói, “thì cổng ấy cũng xử lý được khoảng trống chứ?”

Linh kéo ghế tới. “Cổng nào? Cổng của trạng thái, cờ cho biết có quan sát, hay điều kiện một bản ghi đã đến hệ thống?”

Câu hỏi của cô làm ba mũi tên trên giấy tách ra. Một cổng hồi quy là một phép tính học được từ đầu vào và trạng thái. Khoảng thời gian giữa hai bước là một đại lượng khác; nếu công thức không nhận nó, công thức không thể tự biết hai bước cách nhau vài phút hay vài ngày. Trạng thái quan sát cho biết một giá trị có được ghi nhận theo quy ước dữ liệu hay không. Còn availability hỏi liệu đúng phiên bản của bản ghi đã được hệ thống biết tại thời điểm dự báo. Chúng có thể cùng đi vào một thiết kế, nhưng không phải cùng một biến.

Tôi viết ba tiêu đề lên bảng: **gate**, **time**, **status**. Ở dưới cùng tôi thêm **eligibility**.

“Ta chưa biết chuỗi của PROMETHEUS là gì,” tôi nói. “Trước khi bàn chuyện giữ lại, phải biết thứ gì được phép bước vào.”

## Hai trạng thái trong một LSTM

Một cell hồi quy nhận một quan sát hiện tại và trạng thái từ bước trước, rồi áp dụng cùng một phép chuyển lặp đi lặp lại. LSTM bổ sung một trạng thái cell riêng bên cạnh hidden state. Cell state \\(\\kern0pt c\_t\\) tham gia đường giữ/thêm thông tin theo các cổng; hidden state \\(\\kern0pt h\_t\\) vừa giúp tính các cổng ở bước kế, vừa là đầu ra biểu diễn của bước hiện tại. Cả hai có thể cùng chiều \\(\\kern0pt H\\), nhưng không đồng nghĩa. Cách gọi “bộ nhớ” là trực giác về vai trò của cấu trúc, không phải bảo đảm rằng trạng thái đã lưu một sự thật lâm sàng hay phụ thuộc xa nào hữu ích.

Tôi chọn quy ước đơn giản để shapes không bị che khuất bởi layout thư viện. Xét một tầng, một hướng, không projection, dùng vector cột:

$$
x\_t\\in\\mathbb R^{D\\times1},\\qquad
h\_{t-1},h\_t,c\_{t-1},c\_t\\in\\mathbb R^{H\\times1}.
$$

Ở đây \\(\\kern0pt D\\) là số đặc trưng đầu vào tại bước \\(\\kern0pt t\\), \\(\\kern0pt H\\) là số hidden units, \\(\\kern0pt t\\) là chỉ số bước. Mỗi cổng và ứng viên cell cũng là vector \\(H\\times1\\). Dùng bốn affine map riêng, ta có:

$$
\\begin{aligned}
i\_t &= \\sigma(W\_{xi}x\_t+W\_{hi}h\_{t-1}+b\_i),\\\\
f\_t &= \\sigma(W\_{xf}x\_t+W\_{hf}h\_{t-1}+b\_f),\\\\
g\_t &= \\tanh(W\_{xg}x\_t+W\_{hg}h\_{t-1}+b\_g),\\\\
o\_t &= \\sigma(W\_{xo}x\_t+W\_{ho}h\_{t-1}+b\_o),\\\\
c\_t &= f\_t\\odot c\_{t-1}+i\_t\\odot g\_t,\\\\
h\_t &= o\_t\\odot\\tanh(c\_t).
\\end{aligned}
$$

\\(\\sigma(u)=1/(1+\\exp(-u))\\) áp dụng theo tọa độ; \\(\\tanh\\) cũng vậy. \\(\\odot\\) là phép nhân từng phần tử. Mỗi \\(W\_{x\*}\\in\\mathbb R^{H\\times D}\\), mỗi \\(W\_{h\*}\\in\\mathbb R^{H\\times H}\\), mỗi bias \\(b\_\*\\in\\mathbb R^{H\\times1}\\). Do đó từng tổng affine có shape \\(H\\times1\\), và các phép nhân theo tọa độ chỉ kết hợp các vector cùng shape.

Các chữ cái gợi một cách đọc: \\(\\kern0pt i\_t\\) định trọng số của ứng viên mới \\(\\kern0pt g\_t\\), \\(\\kern0pt f\_t\\) định trọng số của cell cũ \\(\\kern0pt c\_{t-1}\\), còn \\(\\kern0pt o\_t\\) điều tiết phần \\(\\tanh(c\_t)\\) xuất hiện trong hidden state. Vì sigmoid cho giá trị trong \\(\\kern0pt (0,1)\\), mỗi tọa độ của gate là hệ số trộn trong khoảng đó. Tuy vậy, phương trình không bảo đảm một gate sẽ mở hay đóng theo cách mà ta diễn giải bằng lời; đó vẫn là giá trị do tham số và dữ liệu đầu vào tạo ra.

Linh khoanh dòng cập nhật cell. “Đây là chỗ hai nhánh gặp nhau. Nếu \\(\\kern0pt f\_t\\) gần một ở một tọa độ, nhánh cũ được nhân gần nguyên vẹn; nếu nhỏ, đóng góp nhánh cũ nhỏ hơn. Nhưng \\(\\kern0pt i\_t\\) nhân ứng viên mới ở tọa độ đó. Ta không được nói có một công tắc toàn cục cho cả vector.”

Tôi viết shape nhỏ hơn dưới bảng: nếu \\(\\kern0pt D=3,H=2\\), thì \\(\\kern0pt W\_{xi}\\) là \\(2\\times3\\), \\(\\kern0pt W\_{hi}\\) là \\(2\\times2\\), \\(\\kern0pt x\_t\\) là \\(3\\times1\\), còn \\(\\kern0pt h\_{t-1}\\), mỗi gate và \\(\\kern0pt c\_t\\) đều \\(2\\times1\\). Tích nào không cho ra \\(2\\times1\\) là sai quy ước hoặc sai phép nhân. Phần mềm thường gộp bốn phép chiếu input thành khối \\(4H\\times D\\) và bốn phép chiếu hồi quy thành khối \\(4H\\times H\\), rồi tách thành bốn đoạn. Một số API lưu hai dải bias riêng cho hai nhánh; có thể gộp chúng để viết gọn forward, nhưng cách trình bày đó không đồng nghĩa số tham số hay cập nhật optimizer giống nhau.

Sơ đồ trên bảng cho thấy hai đường chạy song song. Cell state đi vào phép giữ/thêm của bước tiếp theo. Hidden state đi vào các affine map hồi quy và trở thành output của cell. Hai đường gặp nhau ở công thức \\(\\tanh(c\_t)\\) được nhân với output gate. Chia hai đường giúp mô tả cơ chế; nó không chứng minh gradient xa sẽ luôn ổn định, và không tự xác lập “ký ức dài” hữu ích cho một mục tiêu.


## Một GRU, một quy ước được ghi tên

“Còn GRU?” Minh hỏi. “Nó bỏ cell state riêng?”

“Trong dạng cơ bản ta đang viết, có một hidden state,” Linh đáp. “Nhưng phải ghi rõ phương trình. Tên cổng giống nhau chưa đủ.”

Tôi dùng quy ước của Cho và cộng sự. Vẫn dùng vector cột: \\(x\_t\\in\\mathbb R^{D\\times1}\\); \\(h\_{t-1},h\_t,r\_t,z\_t,\\tilde h\_t\\in\\mathbb R^{H\\times1}\\). Các ma trận input có shape \\(H\\times D\\), ma trận hồi quy \\(H\\times H\\), bias \\(H\\times1\\). Khi ấy:

$$
\\begin{aligned}
r\_t &= \\sigma(W\_{xr}x\_t+W\_{hr}h\_{t-1}+b\_r),\\\\
z\_t &= \\sigma(W\_{xz}x\_t+W\_{hz}h\_{t-1}+b\_z),\\\\
\\tilde h\_t &=
\\tanh\\!\\left(W\_{xg}x\_t+W\_{hg}(r\_t\\odot h\_{t-1})+b\_g\\right),\\\\
h\_t &= z\_t\\odot h\_{t-1}+(1-z\_t)\\odot\\tilde h\_t.
\\end{aligned}
$$

Ở đây \\(\\kern0pt r\_t\\) là reset gate, \\(\\kern0pt z\_t\\) là update gate theo tên thường gặp trong nguồn, và \\(\\tilde h\_t\\) là ứng viên. Trong đúng quy ước này, \\(\\kern0pt z\_t\\) nhân trạng thái cũ; \\(\\kern0pt 1-z\_t\\) nhân ứng viên mới. Nếu \\(\\kern0pt z\_t\\) gần một, nhánh cũ có trọng số cao hơn trong phép nội suy. Vì reset gate nhân \\(\\kern0pt h\_{t-1}\\) **trước** \\(\\kern0pt W\_{hg}\\), thứ tự phép tính là một phần của định nghĩa, không phải chi tiết trình bày có thể tùy tiện bỏ.

Có một khác biệt dễ bị bỏ qua khi chuyển từ bài báo sang thư viện. Tài liệu PyTorch 2.9 định nghĩa candidate của GRU là

$$
n\_t=\\tanh\\!\\left(W\_{in}x\_t+b\_{in}
+r\_t\\odot(W\_{hn}h\_{t-1}+b\_{hn})\\right),
$$

tức reset nhân nhánh hồi quy affine **sau** phép nhân \\(\\kern0pt W\_{hn}h\_{t-1}\\). Trong dạng Cho vừa ghi, reset nhân trạng thái trước phép nhân \\(\\kern0pt W\_{hg}\\). Với cùng một ma trận và cùng vector, nói chung
\\(W(r\\odot h)\\ne r\\odot(Wh)\\); vì vậy hai biểu thức không thể bị coi là một công thức đại số duy nhất chỉ vì cả hai cùng được gọi GRU.

PyTorch gộp các ma trận của ba cổng/ứng viên thành khối có chiều đầu là \\(\\kern0pt 3H\\). API cũng phân biệt chuỗi đầu ra với trạng thái cuối: mặc định, chuỗi dùng các trục thời gian–batch–đặc trưng; với `batch_first=True`, thứ tự thành batch–thời gian–đặc trưng. Trạng thái cuối vẫn giữ các trục tầng/hướng–batch–hidden, không đổi theo `batch_first`. Khi dùng một API cụ thể, phải kiểm tra cả phương trình lẫn các trục tensor của API đó.

“Vậy chữ update có thể làm người đọc đoán ngược?” Minh nói.

“Đúng. Hãy đọc phép nhân ở phương trình,” Linh đáp. “Tên là nhãn; phương trình cho biết nhánh nào được trọng số.”

Ta có thể kiểm tra phép nội suy bằng ví dụ vô hướng tự đặt. Lấy \\(\\kern0pt z=0.75\\), \\(\\kern0pt h\_{t-1}=0.60\\), \\(\\tilde h\_t=-0.20\\). Theo quy ước Cho:

$$
h\_t=0.75(0.60)+(1-0.75)(-0.20)
=0.45-0.05=0.40.
$$

Đây là phép tính minh họa trên số tự đặt: cổng \\(\\kern0pt z\\) đánh trọng số nhánh trạng thái cũ, không phải một phần trăm phổ quát của “ký ức” hay mức tin cậy lâm sàng.

## Đầu ra theo chuỗi: một nhãn hay một nhãn mỗi bước?

Cell tạo các trạng thái \\(h\_1,\\ldots,h\_T\\); nhiệm vụ quyết định cách đọc chúng. Với batch \\(\\kern0pt B\\), độ dài \\(\\kern0pt T\\), đầu vào batch-first \\(X\\in\\mathbb R^{B\\times T\\times D}\\), một tầng một hướng có thể trả chuỗi hidden \\(H\_{\\mathrm{seq}}\\in\\mathbb R^{B\\times T\\times H}\\).

Trong **sequence-to-one**, một đầu đọc \\(q:\\mathbb R^H\\to\\mathbb R^K\\) áp dụng lên trạng thái cuối hợp lệ của mỗi mẫu, cho \\(Y\\in\\mathbb R^{B\\times K}\\). “Cuối” cần gắn với đoạn dữ liệu có mặt tại prediction instant đã định nghĩa. Nếu các chuỗi có độ dài khác nhau, không được mặc định vị trí padding cuối là trạng thái cuối có nghĩa; cần dùng độ dài hợp lệ hoặc xử lý sequence tương ứng. Đầu ra này không tự định nghĩa outcome hay horizon.

Trong **sequence-to-sequence**, đầu đọc \\(\\kern0pt q\\) áp dụng ở từng bước, \\(\\kern0pt y\_t=q(h\_t)\\), tạo \\(Y\\in\\mathbb R^{B\\times T\\times K}\\). Loss có thể tính ở mọi bước hoặc một tập con. Nhãn, mask loss, mốc thời gian gắn nhãn và tính sẵn có của đầu vào vẫn phải được quy định ngoài kiến trúc cell.

Một tầng hai hướng còn cần thận trọng hơn trong dự báo online: biểu diễn tại một vị trí có thể nhận thông tin từ phần sau của chuỗi đầu vào. Muốn dùng ở một prediction instant, ta phải xác định chính xác chuỗi nào đã sẵn có tại instant ấy. Một shape hợp lệ không chứng minh điều kiện point-in-time đã được đáp ứng.

“Vậy một đầu ra cuối chuỗi không phải mặc nhiên là nguy cơ trong ngày tới,” Lan nói. Cô đã ngồi ở cuối bàn, nghe từ lúc tôi vẽ cổng.

“Đúng. Tác vụ, đơn vị dự báo, outcome, horizon và thời điểm chốt dữ liệu phải đứng ngoài cell. PC001 đã có định nghĩa ứng viên, nhưng vẫn cần xác nhận tính khả thi và các điều kiện dữ liệu.”

## Học được gate khác với thời gian trôi qua

Minh kéo trên bảng hai bản sao của cùng một bước. Ở cả hai, input và trạng thái cũ bằng nhau; chỉ khoảng cách giữa timestamp thay đổi.

“Nếu gap lớn hơn, cổng sẽ tự nhiên đóng hơn phải không?”

“Chỉ nếu nó nhận một thứ làm cho kết quả đó xảy ra,” Linh nói. “Một bước hồi quy chuẩn không biết đồng hồ.”

Một recurrence chuẩn tiến thêm một bước mỗi khi nhận phần tử tiếp theo. Nếu khoảng thời gian không được đưa vào input hay dùng trong công thức trạng thái, hai ví dụ có cùng input và state sẽ cho cùng phép cập nhật dù khoảng trống thực tế khác nhau. Đó là hệ quả của định nghĩa, không phải đánh giá rằng khoảng trống không quan trọng. Ta có thể thêm elapsed time như feature, hoặc sửa một trạng thái bằng hàm của thời gian, nhưng hai lựa chọn không giống nhau.

Để phân biệt, tôi viết một decay mũ minh họa:

$$
\\gamma(\\Delta)=\\exp(-\\Delta/\\tau),\\qquad
s^\\star=\\gamma(\\Delta)s.
$$

Ở đây \\(\\kern0pt s\\) là một đại lượng trạng thái được chọn rõ, \\(\\Delta\\ge0\\) là gap theo một đơn vị thời gian đã khai báo, \\(\\tau>0\\) là hằng số cùng đơn vị. Khi \\(\\Delta=0\\), \\(\\gamma=1\\); khi \\(\\Delta\\) tăng, \\(\\gamma\\) giảm. Nhưng công thức này chỉ giảm đúng \\(\\kern0pt s\\) mà người thiết kế đưa vào: dùng cho hidden state, cell state hay giá trị quan sát cũ là ba thiết kế khác nhau. Cổng sigmoid phụ thuộc trạng thái/input và một hệ số decay trực tiếp phụ thuộc thời gian cũng là hai cơ chế khác nhau.

Linh ghi bên cạnh: *reset ≠ decay*. Reset là ranh giới khởi tạo lại trạng thái theo một quy tắc. Decay biến đổi trạng thái theo một hàm thời gian. Carry truyền trạng thái cũ sang đoạn tiếp theo. Chọn cái nào đòi hỏi biết một sequence bắt đầu/kết thúc ở đâu; không thể suy từ một khoảng trống rằng phải reset, và cũng không thể xem carry qua ranh giới là vô hại.

### Ví dụ T-LSTM: giảm một thành phần đã định nghĩa

Time-aware LSTM của Baytas và cộng sự là một thiết kế cụ thể trong họ mô hình có xét thời gian. Trong thiết kế này, cell state cũ được tách thành một thành phần ngắn hạn qua phép biến đổi học được và một phần dư dài hạn:

$$
c^S\_{t-1}=\\tanh(W\_dc\_{t-1}+b\_d),\\qquad
c^L\_{t-1}=c\_{t-1}-c^S\_{t-1}.
$$

Với \\(c\_{t-1},c^S,c^L\\in\\mathbb R^{H\\times1}\\), \\(W\_d\\in\\mathbb R^{H\\times H}\\), \\(b\_d\\in\\mathbb R^{H\\times1}\\). Phương pháp dùng hàm thời gian \\(g(\\Delta\_t)\\) để điều chỉnh thành phần ngắn hạn, rồi ghép lại với phần dư:

$$
c^\\star\_{t-1}=c^L\_{t-1}+g(\\Delta\_t)c^S\_{t-1},
$$

Cell đã điều chỉnh \\(c^\\star\_{t-1}\\) thay cho cell cũ trong bước cập nhật LSTM tiếp theo. Bài báo gợi ý hai heuristic: \\(g(\\Delta)=1/\\Delta\\) cho khoảng thời gian ngắn và \\(g(\\Delta)=1/\\log(e+\\Delta)\\) cho khoảng dài. Chọn hàm nào còn phụ thuộc miền bài toán và thang thời gian.

Với \\(1/\\Delta\\), hệ số chỉ nhỏ hơn 1 khi \\(\\Delta>1\\), bằng 1 tại \\(\\Delta=1\\), lớn hơn 1 khi \\(0<\\Delta<1\\) và không xác định tại \\(\\Delta=0\\). Vì vậy, gọi nó là hệ số giảm đòi hỏi quy định thang đo và miền áp dụng; không thể đưa khoảng bằng zero vào biểu thức này. Với dạng thứ hai và \\(\\Delta\\ge0\\) đo bằng một đơn vị đã thống nhất, \\(0<g(\\Delta)\\le1\\): tại \\(\\Delta=0\\), \\(g=1/\\log(e)=1\\), nên thành phần ngắn hạn chưa bị giảm; khi \\(\\Delta\\) tăng, trọng số đó nhỏ đi. Đây là giả định mô hình hóa về state và thời gian, không phải định luật sinh lý hay lựa chọn đã xác nhận cho PROMETHEUS. Đổi ngày thành giờ mà không đổi thang đo làm thay đổi giá trị decay.

Lan nhìn phần \\(\\kern0pt c^S\\) rồi hỏi: “Ai xác định thành phần nào là ngắn hạn trong một hồ sơ bệnh?”

“Phép biến đổi ấy được học trong mô hình,” tôi nói. “Còn gọi thành phần đó là ngắn hạn là giả định của phương pháp. Cái tên không tự chứng minh rằng nó tương ứng một quá trình lâm sàng cụ thể.”

### GRU-D và ba kênh không nên gộp

GRU-D là một thiết kế cho chuỗi đa biến có giá trị thiếu, với các đại lượng được phân biệt rõ. Với biến \\(\\kern0pt j\\) tại bước \\(\\kern0pt t\\), \\(\\kern0pt m\_{tj}=1\\) nếu biến được quan sát theo quy ước của phương pháp, và \\(\\kern0pt m\_{tj}=0\\) nếu không; \\(\\delta\_{tj}\\) là thời gian từ lần quan sát trước gần nhất, có tính cả khoảng giữa các timestamp khi vẫn chưa quan sát lại. Đây là mask quan sát và elapsed time, không phải điều kiện record đã có mặt trong hệ thống vào prediction instant.

Trong GRU-D, hệ số suy giảm được học từ khoảng thời gian, với dạng

$$
\\gamma\_t=\\exp\\{-\\max(0,W\_\\gamma\\delta\_t+b\_\\gamma)\\}.
$$

Trong đó \\(\\delta\_t\\) là vector khoảng thời gian theo biến, \\(W\_\\gamma\\) và \\(b\_\\gamma\\) có shape tương ứng với đầu ra decay đã định nghĩa; với phép tính theo từng feature, các hệ số áp lên từng biến. Vì biểu thức trong mũ không âm sau phép \\(\\max\\), các hệ số thuộc \\(\\kern0pt (0,1\]\\). Bài báo dùng hai bộ decay riêng: một điều chỉnh input, một điều chỉnh hidden state.

Đối với input thiếu, GRU-D trộn lần quan sát gần nhất \\(\\kern0pt x\_{t'j}\\) với trung bình thực nghiệm \\(\\bar x\_j\\), dùng decay \\(\\gamma^x\_{tj}\\):

$$
\\tilde x\_{tj}
=m\_{tj}x\_{tj}+(1-m\_{tj})
\\left\[\\gamma^x\_{tj}x\_{t'j}+(1-\\gamma^x\_{tj})\\bar x\_j\\right\].
$$

Nếu có quan sát (\\(\\kern0pt m=1\\)), biểu thức trả về giá trị hiện tại. Nếu thiếu (\\(\\kern0pt m=0\\)), nó trộn giá trị cũ và mean theo hệ số decay. Một nhánh khác của GRU-D giảm hidden cũ thành \\(\\gamma^h\_t\\odot h\_{t-1}\\) trước recurrence. Mask \\(\\kern0pt m\_t\\) cũng đi trực tiếp vào các phép biến đổi affine của gate/candidate. Vì vậy “điền giá trị”, “đưa trạng thái quan sát vào mạng” và “giảm hidden state” là ba thao tác phân biệt được, dù cùng xuất hiện trong một kiến trúc.

Tôi dựng một bảng nhỏ trên giấy, dùng số tự đặt để nhìn rõ các kênh dữ liệu:

| Trạng thái | Giá trị biểu diễn sau khi điền | Mask quan sát | Gap sau cập nhật (đơn vị thời gian đã chọn) |
| --- | --- | --- | --- |
| Có quan sát hiện tại | 0 | 1 | 0 |
| Không có quan sát hiện tại | 0 | 0 | 2 |

Ở đây gap tính sau khi cập nhật bằng quan sát hiện tại. Đại lượng \\(\\delta\\) của GRU-D ở trên tính từ lần quan sát trước bước hiện tại, nên không mặc nhiên bằng cột gap này. Nếu chỉ lưu số 0, hai lịch sử bị nhập làm một. Giữ status và elapsed time thành kênh riêng làm chúng khác nhau trong biểu diễn. Ví dụ này chỉ nói về cấu trúc tensor, không xác định cơ chế thiếu dữ liệu ngoài đời.

Lan chỉ vào cột mask. “Nếu cờ đo có ích cho một bài toán, cũng chưa thể gọi nó là sinh lý. Có thể chính lịch chăm sóc làm thay đổi khi nào người ta đo.”

Đúng vậy. Việc đưa mask vào mạng không xác định liệu dữ liệu thiếu MCAR, MAR hay MNAR, cũng không chứng minh trạng thái quan sát có thể vận chuyển sang một quy trình khác. GRU-D dùng informative missingness như một hướng mô hình hóa trong các task được nghiên cứu; đó không phải kiểm định cơ chế thiếu của một bộ dữ liệu mới, cũng không phải chứng cứ về tiện ích lâm sàng.

### Eligibility là câu hỏi “đã biết chưa?”

Huy bước vào với một mẩu sơ đồ nguồn dữ liệu tổng quát, không gắn với hệ thống địa phương. “Có một timestamp của sự kiện và một timestamp khi kết quả sẵn sàng cho mô hình. Nếu sự kiện xảy ra trước mốc dự báo nhưng kết quả chỉ đến sau đó, mask quan sát xử lý thế nào?”

“Mask có thể mô tả trạng thái quan sát theo định nghĩa dữ liệu,” tôi nói. “Nhưng nó không thể làm cho một phiên bản chưa đến trở thành thông tin đã biết.”

Đặt \\(\\kern0pt t\_p\\) là prediction instant và \\(\\kern0pt a\_j\\) là available time của phiên bản record \\(\\kern0pt j\\). Điều kiện eligibility tối thiểu cho record đó là \\(a\_j\\le t\_p\\), cùng quy tắc provenance/version phù hợp. Event time, thời điểm ghi nhận, thời điểm ingest và thời điểm model-ready có thể khác nhau; chỉ kiểm tra event time không đủ để xác nhận dữ liệu đã sẵn có lúc dự báo. Cờ eligibility vì thế nằm ngoài cổng học được của RNN: nó quyết định dữ liệu có thể đi vào phép tính ở mốc đó hay không.

Minh nối thêm một ô ngoài hình vẽ: `available_time <= prediction_time`. “Vậy em phải giữ bốn thứ riêng: giá trị hoặc giá trị đã điền, trạng thái quan sát, elapsed time, và provenance/availability.”

“Và có thể cần nhiều trạng thái hơn một bit,” Lan nói. “Không có cơ hội đo, có cơ hội nhưng chưa có kết quả, đã quan sát, hoặc chưa rõ không nhất thiết cùng nghĩa.”

Tôi gạch dưới câu ấy. Một trường nhị phân chỉ có ý nghĩa sau khi định nghĩa cơ hội đo và quy trình ghi. Kể cả tensor có đủ value, mask và gap, nếu record tương lai vẫn lọt vào theo version hoặc thời điểm available, biểu diễn vẫn sai với câu hỏi point-in-time.

## Trở lại trang giấy

Linh quay lại các sơ đồ. Cô đề nghị mỗi đặc tả tuần tự tương lai phải ghi rõ \\(\\kern0pt B,T,D,H\\), trục nào là batch/time/feature, cách xử lý padding, và đầu ra gắn với chỉ số nào. “Không để ký hiệu \\(\\kern0pt H\\) vừa là số hidden units vừa là tensor hidden,” cô nói. “Cũng không để chữ reset làm nhiệm vụ của decay.”

Minh sửa trang giấy. Cậu xóa mũi tên nối “missing” với “forget gate”, rồi vẽ ba dòng riêng: gate/state, elapsed time, observation status. Ở ngoài khung, cậu thêm eligibility theo available time.

“Thế còn cái cổng nào ta dùng?” cậu hỏi.

“Chưa chọn,” tôi đáp. “Ta vừa thấy một số cách định nghĩa phép chuyển và các giả định chúng cần. Chưa có cohort nào để biết timestamp nào đáng tin, dữ liệu nào có cơ hội được đo, một chuỗi là event hay bin, trạng thái bắt đầu/reset/carry ở đâu, hay đầu ra nào thực sự phù hợp.”

Lan nói. “Và chưa có căn cứ để đổi một phép tính trong mạng thành một ý nghĩa ở giường bệnh.”

Tôi ghi hệ quả lên bảng như yêu cầu nghiên cứu: khai báo đơn vị thời gian và cách tính gap; định nghĩa status/cơ hội quan sát; lưu provenance và available time theo version; quy định state initialization, reset/carry và ranh giới sequence; xác định output alignment cùng objective trước khi bàn hiệu năng. Đó là các câu hỏi cần đặc tả, không phải cấu hình đã chọn.

PROMETHEUS vì vậy vẫn là một dự án nghiên cứu giả định: hợp đồng dự báo ứng viên PC001 chưa được xác nhận; nhóm chưa chọn tập dữ liệu, chưa huấn luyện mô hình và chưa chọn kiến trúc. Không có gì trong những phương trình hay ví dụ của phần này giải thích nguyên nhân báo cáo mở đầu hoặc cho phép kết luận về thiết kế hay hiệu quả của PROMETHEUS.

Minh gấp tờ giấy lại. Trên mặt ngoài, cậu viết hai câu hỏi, mỗi câu một dòng: “Đã quan sát chưa?” và “Mô hình đã biết chưa?”

“Lần sau,” cậu nói, “em muốn xem liệu attention có thể nối hai thời điểm xa nhau mà không bắt trạng thái đi qua từng bước.”

Tôi cất bản vẽ cổng vào tập hồ sơ chưa có nhãn kiến trúc. Câu hỏi ấy sẽ đưa chúng tôi sang một cách nhìn khác về quan hệ giữa các vị trí trong chuỗi.

## Tài liệu tham khảo và đọc thêm

- Hochreiter và Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735), 1997.
- Cho và cộng sự, [Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation](https://doi.org/10.3115/v1/d14-1179), 2014.
- Baytas và cộng sự, [Patient Subtyping via Time-Aware LSTM Networks](https://doi.org/10.1145/3097983.3097997), 2017.
- Che và cộng sự, [Recurrent Neural Networks for Multivariate Time Series with Missing Values](https://doi.org/10.1038/s41598-018-24271-9), 2018.
