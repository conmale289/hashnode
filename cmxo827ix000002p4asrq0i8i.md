---
title: "Chương 17: Những biến động nằm sau đường biểu diễn"
datePublished: 2026-12-15T04:49:15.371Z
cuid: cmxo827ix000002p4asrq0i8i
slug: predictive-healthcare-ch017
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/491d51ab-93a9-4989-888f-a37f57ea05ab.png
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Minh đặt máy tính xuống bàn tôi và mở một hình vẽ cậu tự dựng. Đường nối các điểm đã dịu đi; những góc gấp gần như biến mất. Trên trục ngang là chỉ số hàng, còn trong ghi chú bên cạnh là những khoảng thời gian không đều nhau. Tôi nhận ra câu hỏi từ buổi trước vẫn còn nguyên: một đường nhìn có vẻ liên tục đang nói điều gì về các phép đo, và điều gì chỉ do cách chúng ta nối chúng?

“Em làm mượt đường này để nhìn xu hướng,” Minh nói. “Nhưng nếu em đặt kết quả ở giữa cửa sổ thì có phải nó đại diện đúng thời điểm đó không?”

Tôi chưa trả lời. Với một chuỗi đã ghi xong, người vẽ có thể nhìn cả trước lẫn sau một điểm. Với một hệ thống phải đưa ra thông tin tại thời điểm hiện tại, phía sau chưa tồn tại. Tôi nhờ Minh đổi trục ngang từ số hàng sang thời gian của bản phác thảo, rồi đánh dấu một đường cắt tại thời điểm hệ thống giả định phải tính toán. Không có bản trích xuất lâm sàng mới trong cuộc họp ấy; hình của Minh chỉ là một phác thảo giáo dục được dựng ra cho câu hỏi này.

“Ta cần hỏi hai việc riêng,” tôi nói. “Công thức đã dùng những mẫu nào? Và từng mẫu ấy đã thực sự sẵn sàng cho hệ thống lúc nào?”

Linh kéo ghế lại gần, mở phần ghi chú. Huy nhìn trục thời gian. Lan ngồi xuống sau cùng, nghe hết câu hỏi trước khi góp ý: “Và đừng gọi phần bị làm mượt là nhiễu chỉ vì nó khiến hình khó nhìn hơn.”

Đó là ranh giới hợp lý để bắt đầu. Một phép lọc có thể tạo ra đường biểu diễn dễ đọc hơn; riêng việc ấy không chứng minh rằng nó giữ lại phần quan trọng, loại bỏ đúng phần không quan trọng, hay phù hợp với một quyết định lâm sàng. Trong PROMETHEUS, chúng tôi vẫn chưa biết nguyên nhân của báo cáo dự báo ban đầu, cũng chưa có kênh dữ liệu, cadence hay phép tiền xử lý nào được lựa chọn.

## Từ hàng dữ liệu đến thời gian lấy mẫu

Ở buổi trước, chúng tôi đã thấy rằng số thứ tự của một bản ghi không đo được thời gian đã trôi qua. Vì vậy, trước khi viết một bộ làm mượt, ta phải nói rõ khi nào một chỉ số \\(\\kern0pt n\\) tương ứng với một thời điểm. Với lưới đều giả định, ta đặt

$$
t\_n=t\_0+n\\Delta,\\qquad f\_s=\\frac{1}{\\Delta},
$$

trong đó \\(\\kern0pt t\_n\\) và \\(\\Delta\\) có đơn vị giây, còn \\(\\kern0pt f\_s\\) là tốc độ lấy mẫu tính bằng mẫu trên giây, hay hertz. Chỉ số \\(\\kern0pt n\\) là số nguyên không có đơn vị. Nếu khoảng cách giữa hai quan sát thực tế thay đổi, một bước trong mảng không còn tương đương một khoảng thời gian cố định. Ta cần giữ thời gian gốc, hoặc mô tả tường minh phép đưa dữ liệu về lưới đều cùng các quy tắc cho giá trị thiếu và thời điểm khả dụng. Không có quy tắc nào được ngầm sinh ra chỉ bởi lệnh “làm mượt”.

Điều này dẫn đến một câu hỏi khác: nếu ta lấy mẫu quá thưa, liệu làm mượt sau đó có thể phục hồi mọi biến động đã xảy ra giữa các mẫu không? Không thể khẳng định như vậy nếu chỉ nhìn các điểm rời rạc. Theo [DSP Guide về định lý lấy mẫu](https://www.dspguide.com/ch3/2.htm), việc tái tạo chính xác phụ thuộc vào điều kiện lấy mẫu. Phần mở đầu bốn trang đầu của bài giảng MIT về lấy mẫu mà chúng tôi đã đọc cũng chỉ nêu mệnh đề có điều kiện: tín hiệu liên tục phải giới hạn băng thông, các mẫu phải cách đều, và tốc độ lấy mẫu phải lớn hơn nghiêm ngặt hai lần tần số cao nhất. Trong các điều kiện lý tưởng ấy, bộ lọc thông thấp lý tưởng có thể tái tạo tín hiệu. Đây không phải chứng minh đầy đủ, không bảo đảm tái tạo chính xác từ một bản ghi hữu hạn có nhiễu, và cũng không mô tả một kênh lâm sàng cụ thể.

Ta có thể thấy sự nhập nhằng bằng một đẳng thức không cần biến đổi Fourier. Với lưới có \\(\\kern0pt f\_s=1\\) Hz, xét hai hàm cos:

$$
c\_1(t)=\\cos(2\\pi f\_1t),\\qquad
c\_2(t)=\\cos(2\\pi(f\_1+f\_s)t),\\qquad f\_1=\\frac18\\ \\mathrm{Hz}.
$$

Tại các thời điểm lấy mẫu \\(\\kern0pt t\_n=n/f\_s\\), ta có

$$
c\_2(t\_n)=\\cos\\left(2\\pi f\_1n/f\_s+2\\pi n\\right)=c\_1(t\_n),
$$

vì \\(\\kern0pt n\\) là số nguyên. Hai công thức liên tục khác nhau nhưng cho cùng giá trị tại mọi điểm trên lưới này. Bản thân các mẫu không cho biết công thức nào đã sinh ra chúng; cần thêm giả định hoặc thông tin ngoài chuỗi mẫu. Một bộ làm mượt số học được áp dụng sau khi lấy mẫu cũng không thể khôi phục sự khác biệt đã mất chỉ từ các giá trị giống nhau.

![Hai đường cos liên tục có tần số 1/8 Hz và 9/8 Hz được vẽ trên cùng trục thời gian giây; các dấu mẫu tại n=0…7 với Δ=1 s trùng nhau. Chú giải ghi fs=1 Hz và phân biệt đường công thức với mẫu rời rạc.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/491d51ab-93a9-4989-888f-a37f57ea05ab.png)

*Hai hàm cos tự đặt có f1=1/8 Hz và f2=f1+fs=9/8 Hz cho cùng dấu mẫu trên lưới đều Δ=1 s, fs=1 Hz. Đường liên tục là công thức minh họa; các dấu là giá trị mẫu tính từ chính hai công thức. Hình không đại diện tín hiệu lâm sàng.*


Minh nhìn hình rồi bỏ ý định nội suy thêm đường giữa các dấu. “Vậy nếu mình không biết đồng hồ lấy mẫu thực sự là gì, thì một cửa sổ ba hàng cũng chưa hẳn là ba giây.”

“Đúng. Và ngay cả khi bước lưới đã biết, còn phải phân biệt lúc một giá trị có hiệu lực với lúc hệ thống nhận được nó,” Huy nói. Cậu nhắc đến một bản ghi giả định có thời điểm hiệu lực là giây thứ hai nhưng chỉ khả dụng ở giây thứ tư. Ví dụ đó không ánh xạ vào trường dữ liệu của một hệ thống thật; nó giúp ta thấy vì sao thứ tự chỉ số không đủ.

## Nhiễu là một giả định, không phải nhãn mặc định

Để bàn về phép làm mượt, ta cần đặt tên cho những đại lượng. Gọi \\(\\kern0pt x\[n\]\\) là chuỗi hữu hạn quan sát được. Trong một ví dụ được dựng, ta có thể viết \\(x\[n\]=s\[n\]+\\epsilon\[n\]\\), với \\(\\kern0pt s\[n\]\\) là thành phần được chỉ định làm tín hiệu tham chiếu, còn \\(\\epsilon\[n\]\\) là nhiễu hay nhiễu động theo cách phân rã đã chọn. Phép viết này không chứng minh rằng một dữ liệu thật được tạo bởi hai thành phần ấy, càng không cho biết nguồn vật lý nào gây ra biến động. Mô tả thống kê của một chuỗi hữu hạn cũng không tự động là mô hình của quá trình sinh ra nó.

Để định nghĩa tỉ số tín hiệu trên nhiễu, hay SNR, trước hết cần xác định mốc tham chiếu. Với các chuỗi trong ví dụ, chúng tôi dùng mốc không và công suất trung bình bình phương trên tập chỉ số \\(\\kern0pt I\\):

$$
P\_v(I)=\\frac{1}{|I|}\\sum\_{n\\in I}v\[n\]^2,\\qquad
\\mathrm{SNR}(I)=\\frac{P\_s(I)}{P\_\\epsilon(I)},\\qquad
\\mathrm{SNR}\_{\\mathrm{dB}}(I)=10\\log\_{10}\\mathrm{SNR}(I).
$$

Các giá trị có đơn vị au (arbitrary units); công suất có đơn vị \\(\\mathrm{au}^2\\), nên tỉ số SNR không thứ nguyên. Hệ số 10 dùng cho tỉ số công suất. Đây là một định nghĩa được khai báo cho ví dụ, không phải đánh giá SNR của bệnh nhân. Nếu công suất nhiễu bằng không, tỉ số không được âm thầm chặn ở một giá trị tiện lợi; phải báo theo quy ước rõ ràng là vô hạn hoặc chưa xác định.

Linh muốn tách hai ý thường bị nhập làm một. Với các nhiễu ngẫu nhiên có kỳ vọng không, đôi một không tương quan và cùng phương sai \\(\\sigma^2\\), trung bình của \\(\\kern0pt W\\) mẫu có phương sai

$$
\\operatorname{Var}\\!\\left(\\frac1W\\sum\_{k=0}^{W-1}\\epsilon\[n-k\]\\right)
=\\frac{1}{W^2}\\sum\_{k=0}^{W-1}\\sigma^2
=\\frac{\\sigma^2}{W}.
$$

Đẳng thức dựa vào các giả định nêu trên. Nếu các mẫu tương quan, phương sai đổi theo thời gian, chuỗi không dừng, có thiếu mẫu, hoặc quy tắc ở biên thay đổi, phép rút gọn này không còn tự động đúng. Hơn nữa, làm giảm biến thiên của nhiễu giả định không đồng nghĩa với giữ nguyên thành phần tín hiệu: chính cửa sổ cũng làm thay đổi tín hiệu.

Trong bài toán minh họa, chúng tôi dùng một bước sạch \\(\\kern0pt s=\[0,0,0,0,4,4,4,4\]\\) au và một nhiễu động xác định \\(\\epsilon=\[1,-1,1,-1,1,-1,1,-1\]\\) au. Tổng quan sát là \\(x=s+\\epsilon\\). Dãy luân phiên ấy không phải mẫu ngẫu nhiên, không ước lượng luật nhiễu nào, và không đại diện sinh lý. Nó cho phép kiểm tra phép tính theo những quy tắc đã tuyên bố.

Để tính toán có thể so sánh, Linh giữ cùng tập chỉ số \\(I=\\{3,4,5,6\\}\\) khi xem đầu ra các bộ lọc. Trên toàn bộ tám chỉ số, SNR đầu vào theo định nghĩa trên là 8, hay khoảng 9.0309 dB. Trên cùng tập \\(\\kern0pt I\\), SNR thô là 12, hay khoảng 10.7918 dB; đây là số bổ sung để đối chiếu cùng miền. Không thể so SNR thô tính trên tám điểm với các SNR lọc tính trên bốn điểm như thể phần chênh lệch là mức cải thiện, vì tập hỗ trợ khác nhau.

![Bốn ô chung trục n=0…7, Δ=1 s và au: bước sạch, nhiễu luân phiên tự đặt, tổng x=s+ε, rồi các đầu ra MA trễ, MA tâm và EMA được ghi nhãn riêng. Các điểm biên chưa xác định hiện là khoảng trống, không phải số 0 hay giá trị đệm. Chú giải ghi rõ toàn bộ dữ liệu đều do chúng tôi tự tạo.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/8316b5f7-ac25-4aef-ac56-07dd081b9b3e.png)

*Bước sạch s(n), nhiễu xác định ε(n), tổng x(n), cùng các đầu ra MA trễ W=3, MA tâm W=3 và EMA α=1/2 theo dữ liệu tự đặt. Các cạnh chưa đủ dữ liệu được để trống; đơn vị giá trị là au và trục thời gian là giây. Đây là minh họa số học, không phải phép so hạng bộ lọc.*


## Trung bình trượt: cửa sổ nằm ở đâu?

Với độ rộng nguyên dương \\(\\kern0pt W\\), trung bình trượt lùi (trailing moving average) tại \\(\\kern0pt n\\) lấy mẫu hiện tại và các mẫu trước đó:

$$
y\_{\\mathrm{trail}}\[n\]=\\frac1W\\sum\_{k=0}^{W-1}x\[n-k\],\\qquad n\\ge W-1.
$$

Trong ví dụ, \\(\\kern0pt W=3\\). Đầu ra tại \\(\\kern0pt n=3\\) tính từ \\(\\kern0pt x\[1\],x\[2\],x\[3\]\\). Ở đầu chuỗi chưa đủ ba giá trị, nên ta để đầu ra chưa xác định, không điền số không, lặp biên hay âm thầm lấy trung bình trên số lượng ít hơn. Mỗi lựa chọn khởi động như vậy tạo ra một thuật toán khác. Chuỗi đầu ra giữ chiều dài \\(\\kern0pt N=8\\), nhưng hai vị trí đầu là null.

Trung bình tâm (centered moving average) độ rộng lẻ \\(\\kern0pt W=2m+1\\) dùng láng giềng ở cả hai phía:

$$
y\_{\\mathrm{center}}\[n\]=\\frac1W\\sum\_{k=-m}^{m}x\[n+k\].
$$

Với \\(\\kern0pt W=3\\), đầu ra gắn nhãn tại \\(\\kern0pt n=3\\) cần \\(\\kern0pt x\[2\],x\[3\],x\[4\]\\). Nếu đường cắt dự đoán ở \\(\\kern0pt T=t\_3\\), mẫu \\(\\kern0pt x\[4\]\\) nằm sau đường cắt. Kết quả có thể được gắn nhãn tại tâm ba giây khi ta nhìn lại một bản ghi đã hoàn tất, nhưng nó không thể sẵn sàng ở thời điểm ba giây nếu mẫu thứ tư chưa đến. Nhãn thời gian của kết quả và thời điểm khả dụng là hai thứ khác nhau.

![Trục thời gian tính bằng giây đánh dấu n=0 đến n=5 và đường cắt T=t3=3 s. Cửa sổ MA trễ tại n=3 tô các mẫu n=1,2,3; cửa sổ MA tâm tại n=3 tô n=2,3,4. Mẫu n=4 nằm sau đường cắt. Đồ thị tách nhãn đầu ra tại tâm khỏi thời điểm khả dụng sau khi mẫu n=4 đến.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/2541b6fd-3c0a-4fc3-a14d-e8f9e9868789.png)

*Lịch cửa sổ W=3 trên lưới minh họa Δ=1 s: MA trễ tại n=3 chỉ cần các mẫu n=1,2,3; MA tâm tại n=3 còn cần mẫu n=4. Nhãn tâm t=3 s không làm kết quả tâm khả dụng ở thời điểm đó; thời điểm khả dụng sớm nhất là lúc đầu vào cuối cùng của cửa sổ đến.*


Trong lần chạy đã ghi nhận với dữ liệu P1, hai chuỗi giữ nguyên giá trị qua chỉ số 0–3 nhưng thay đổi phần đuôi. Đầu ra MA lùi và EMA trước hoặc tại điểm cắt không đổi; độ lệch tuyệt đối lớn nhất được ghi nhận bằng 0. Đầu ra MA tâm gắn nhãn \\(\\kern0pt n=3\\) đổi từ khoảng 1.6667 sang 4.6667 vì cửa sổ chứa chỉ số 4. Kiểm tra này xác nhận hành vi của các công thức đã cài với đúng dữ liệu tự tạo; nó không xác định bộ lọc mà mô hình ban đầu từng dùng.

Về kiến trúc thuật toán, MA lùi là FIR (finite impulse response): đầu ra dùng số hữu hạn mẫu đầu vào và không cần hồi tiếp từ đầu ra cũ. Cách cộng trực tiếp cần cỡ \\(\\kern0pt O(W)\\) phép toán cho mỗi đầu ra; một biến thể tổng trượt có thể cập nhật bằng cách bỏ mẫu cũ, thêm mẫu mới, cần số thao tác cố định mỗi bước nhưng phải quản lý trạng thái và khởi động đúng. Đây là số đếm thao tác theo cách cài đặt, không phải số đo thời gian chạy hay tuyên bố hiệu năng.

## EMA: trạng thái nhớ lùi

Trung bình trượt hàm mũ (exponential moving average, EMA) giữ một trạng thái tóm tắt lịch sử:

$$
y\[n\]=\\alpha x\[n\]+(1-\\alpha)y\[n-1\],\\qquad 0<\\alpha\\le1.
$$

Trong ví dụ, trạng thái ban đầu được đặt \\(\\kern0pt y\[-1\]=x\[0\]\\) và \\(\\alpha=1/2\\). Cần để ý quy ước này: triển khai khác có thể khởi tạo từ không, từ trung bình một đoạn khởi động, hoặc chưa xuất đầu ra trong giai đoạn làm nóng. Kết quả ban đầu khi ấy khác nhau. Với quy ước trên, khai triển truy hồi cho thấy đóng góp của mẫu cũ giảm theo lũy thừa:

$$
y\[n\]=\\alpha\\sum\_{j=0}^{n}(1-\\alpha)^{n-j}x\[j\]+(1-\\alpha)^{n+1}y\[-1\].
$$

Số hạng cuối là ảnh hưởng trạng thái ban đầu. Khi \\(\\alpha\\) gần 1, trọng số hiện tại lớn; khi \\(\\alpha\\) nhỏ, trạng thái cũ tồn tại lâu hơn. Với lưới đều, có thể bàn về độ dài nhớ theo số bước. Nếu muốn biểu diễn suy giảm theo thời gian thực với khoảng cách không đều, một mô hình giả định có thể đặt \\(\\alpha\_i=1-e^{-\\Delta t\_i/\\tau}\\), với \\(\\Delta t\_i\\) và \\(\\tau\\) cùng đơn vị thời gian. Cách đặt này mã hóa một giả định suy giảm hàm mũ; nó không phải hiệu chỉnh đúng cho mọi quy trình lấy mẫu không đều, không bù cho quan sát vắng mặt, và chưa được chọn cho PROMETHEUS.

EMA là bộ lọc đệ quy: ở mỗi bước dùng mẫu mới và trạng thái trước. Theo mảng chỉ số, nó không cần mẫu tương lai. Nhưng điều ấy chỉ trả lời câu hỏi “có đọc chỉ số lớn hơn không?”. Nó chưa cho biết mẫu đã tới hệ thống chưa, phiên bản nào tồn tại tại mốc dự đoán, hay liệu tham số EMA đã được chọn mà không nhìn vào tập kiểm tra tương lai hay chưa.

## Từ phương trình sai phân đến bộ lọc

Một bộ lọc số có thể được mô tả bằng phương trình sai phân: đầu ra hiện tại là tổ hợp các đầu vào hiện tại/quá khứ và, nếu có hồi tiếp, các đầu ra trước đó. Cần khai báo rõ hệ số, trạng thái, quy tắc biên và dạng chuẩn hóa. Với quy ước mẫu thường dùng, nếu hệ số mẫu đầu của mẫu số là \\(\\kern0pt a\_0\\), ta chia toàn bộ phương trình cho \\(\\kern0pt a\_0\\) để chuẩn hóa; không được để hệ số đó ngầm khác 1 mà vẫn dùng công thức đã chuẩn hóa. Bộ lọc FIR chỉ có nhánh hữu hạn đầu vào; IIR (infinite impulse response) có hồi tiếp và trạng thái có thể tiếp tục ảnh hưởng về sau.

Tài liệu API SciPy 1.14.1 mô tả `lfilter` như một bộ lọc FIR/IIR theo phương trình sai phân, với một cài đặt dạng trực tiếp II chuyển vị. Tài liệu cũng nêu trạng thái trễ đầu vào và đầu ra: có thể cung cấp trạng thái ban đầu, nhận lại trạng thái cuối, còn khi không cung cấp thì giả định trạng thái nghỉ ban đầu. Tài liệu khuyến nghị các tầng bậc hai trong nhiều bài toán lọc vì có ít vấn đề số học hơn. Đây là mô tả API, không phải bằng chứng rằng môi trường của chúng tôi đã cài hay chạy SciPy.

`filtfilt` lọc xuôi rồi ngược trên cùng bản ghi. Dùng thông tin ở cả hai phía của mỗi điểm, nó tạo đáp ứng pha không và bậc kết hợp gấp đôi bậc bộ lọc ban đầu. Tài liệu mô tả các cách xử lý hai đầu chuỗi bằng kéo dài tín hiệu hoặc phương pháp Gustafsson, đồng thời cảnh báo rằng các hiệu ứng quá độ ở biên nói chung không thể tránh. Đây là phép xử lý ngoại tuyến trên bản ghi đã có; lượt đi ngược đọc các mẫu sau chỉ số hiện tại. Chúng tôi không chạy SciPy để kiểm tra một cài đặt cụ thể.

Đặc biệt, lọc xuôi-ngược dùng cả phần sau của chuỗi đã cung cấp. Có ích cho một số phân tích hậu nghiệm, nhưng kết quả ấy không phải trực tiếp một đặc trưng có sẵn tại thời điểm quyết định ban đầu. Với dữ liệu hữu hạn, quy tắc đệm và trạng thái biên cũng ảnh hưởng các điểm đầu/cuối. Việc đường vẽ trơn hơn không loại bỏ các hệ quả này.

## Thành phần chậm có phải drift?

Trong một ví dụ khác, ta đặt một đường cơ sở minh họa \\(\\kern0pt b\[n\]=10+0.5n\\) au và bộ làm mượt bậc nhất:

$$
l\[-1\]=b\[0\],\\qquad l\[n\]=\\beta l\[n-1\]+(1-\\beta)b\[n\],\\quad \\beta=\\frac12.
$$

Sau đó định nghĩa phần dư \\(\\kern0pt h\[n\]=b\[n\]-l\[n\]\\), vì vậy \\(\\kern0pt b\[n\]=l\[n\]+h\[n\]\\) theo đúng định nghĩa. Trên ví dụ, track \\(\\kern0pt l\\) đi từ 10 lên khoảng 13.0039; phần dư ở chỉ số cuối khoảng 0.4961 au. Đây là phân rã số học của một ramp được gán trước, không phải phép ước lượng baseline bệnh nhân. Khởi tạo \\(\\kern0pt l\[-1\]=b\[0\]\\) khiến phần dư tại bước đầu bằng không; thay trạng thái khởi tạo sẽ đổi đoạn đầu.

![Ba đường trên các trục n=0…7 và au: ramp tự đặt b(n), track thông thấp l(n) với khởi tạo l(-1)=b(0), và phần dư h(n). Nhãn beta=1/2 và h=b-l nhấn mạnh phép phân rã được định nghĩa, không phải phân loại sinh lý.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/68093a61-18ec-4e9b-94ca-d8a584d0a1c6.png)

*Phân rã minh họa của b(n)=10+0.5n au bằng truy hồi thông thấp với β=1/2, l(-1)=b(0), và phần dư h(n)=b(n)-l(n). Các thành phần thỏa b=l+h theo định nghĩa; việc gọi xu hướng thực là drift hay tín hiệu cần bằng chứng khác.*


Gọi \\(\\kern0pt l\\) là thành phần thông thấp và \\(\\kern0pt h\\) là thông cao chỉ mô tả vai trò tương đối của phép phân rã đã định nghĩa trong ví dụ. Nếu một xu hướng chậm trong dữ liệu thật là trôi nền của cảm biến, loại bỏ nó có thể hữu ích; nếu nó mang thông tin quan trọng, phép trừ ấy cũng có thể làm mất tín hiệu cần giữ. Chỉ từ đường cong, ta không thể gắn nhãn chắc chắn “drift” hay “sinh lý”. Cần bằng chứng về thiết bị, quy trình thu thập, mục tiêu và cách sử dụng. Lan gạch dưới chữ “có thể” trong bản ghi.

Một lọc thông thấp thường giữ biến thiên chậm hơn tương đối so với biến thiên nhanh; lọc thông cao làm suy giảm phần chậm và nhấn phần biến thiên nhanh hơn theo thiết kế. Nhưng đáp ứng phụ thuộc hệ số, trạng thái, lưới thời gian và tín hiệu. Khởi động, cạnh cửa sổ hữu hạn, sự thiếu dữ liệu, và lựa chọn điều kiện đầu đều để lại dấu vết. Không có độ trễ phổ quát áp dụng cho mọi bộ lọc, mọi tần số, mọi dạng tín hiệu và mọi tiêu chí phát hiện. Với MA đối xứng, nhãn tâm và khả dụng có quan hệ dễ đếm; với đáp ứng bước của MA lùi hay EMA, vị trí “đã phản ứng” còn phụ thuộc vào ngưỡng hoặc tiêu chí ta chọn.

## Tính nhân quả không thay thế tính khả dụng

Huy trở lại bản phác thảo của Minh, lần này viết hai cột cạnh nhau: `effective_time` và `available_time`. Với mỗi bản ghi phiên bản \\(\\kern0pt i\\), một cổng as-of tối thiểu có thể biểu diễn là

$$
I\_i(T)=\\mathbf{1}\\{\\operatorname{event\\\_eligible}\_i(T)\\land a\_i\\le T\\},
$$

trong đó \\(\\kern0pt a\_i\\) là lúc phiên bản thực sự khả dụng và \\(\\kern0pt T\\) là thời điểm dự đoán. Ví dụ có một bản ghi giả định hiệu lực ở giây 2 nhưng khả dụng ở giây 4. Theo phép so sánh đã khai báo, nó bị loại ở \\(\\kern0pt T=3\\) và đủ điều kiện ở \\(\\kern0pt T=4\\). Phép kiểm tra ấy chỉ kiểm tra cổng thời gian đơn giản trong mã; nó không quy định cách phát lại phiên bản đến muộn, không chứng minh đồng hồ nguồn thật, và không xác nhận một ánh xạ trường cụ thể.

Vì thế, ta cần phân biệt ba lớp. Thứ nhất là nhân quả theo chỉ số: phép tính tại \\(\\kern0pt n\\) không lấy mẫu ở chỉ số lớn hơn. Thứ hai là tính khả dụng theo thời điểm: mọi phiên bản đầu vào phải thực sự sẵn sàng tại cutoff theo quy tắc nguồn đã biết. Thứ ba là ranh giới học: chuẩn hóa, chọn tham số hay quyết định bộ lọc cần được ước lượng bên trong phần dữ liệu phát triển phù hợp, không dùng tương lai giữ lại để điều chỉnh. Qua được lớp thứ nhất không chứng minh hai lớp còn lại.

Một đầu ra MA tâm có thể mang nhãn tại \\(\\kern0pt t\_n\\) nhưng cần mẫu đến \\(\\kern0pt t\_{n+1}\\) với cửa sổ ba điểm. Một đầu ra MA lùi vẫn có thể sai thời điểm nếu một trong các bản ghi “quá khứ” của nó đến muộn. Một chuẩn hóa được tính trên toàn bộ chuỗi có thể nhìn thấy phân bố tương lai dù từng phép biến đổi riêng lẻ chỉ dùng giá trị hiện tại. Do đó, thời gian hiệu lực, thời gian khả dụng, phiên bản, trạng thái bộ lọc và ranh giới fit đều cần được truy vết.

Minh đọc lại trục thời gian trong bản vẽ, xóa nhãn “đã làm mượt tại thời điểm này” rồi thay bằng hai nhãn: thời điểm mà giá trị được gắn vào và thời điểm muộn nhất cần chờ đầu vào. Cậu không chọn một bộ lọc; cậu ghi một yêu cầu cho lần kiểm tra dữ liệu tiếp theo: cần biết lưới thời gian, cách xử lý thiếu và đến muộn, trạng thái khởi tạo, quy tắc cạnh, và thời điểm từng phiên bản sẵn sàng.

Lan giữ lại câu hỏi về ý nghĩa của xu hướng chậm. Linh ghi rằng mọi so sánh sau này phải khai báo chung tập hỗ trợ và đại lượng tham chiếu. Tôi thêm một dòng vào yêu cầu kỹ thuật: tính nhân quả của công thức không thay thế kiểm tra khả dụng đầu vào tại thời điểm dự đoán. Chúng tôi vẫn chưa biết dữ liệu nào đã tạo nên báo cáo ban đầu, nguyên nhân cảnh báo muộn là gì, hay một phép lọc nào có ích cho bài toán thật. PC001 vẫn là thiết kế nghiên cứu; cadence, kênh, đặc trưng, ngưỡng và hành động lâm sàng đều chưa được chọn.

Khi mọi thứ trong một chuỗi đã được thu thập, đường biểu diễn có thể được vẽ từ đầu đến cuối. Hệ thống dự báo thì không có đặc quyền ấy: nó phải hành động bằng phần thông tin đã đến. Linh khép tập ghi chép lại với câu hỏi tiếp theo—liệu cấu trúc tần số có cho ta thêm điều gì ngoài cách nhìn theo thời gian? Chúng tôi để câu hỏi đó ở đúng vị trí của nó, bên kia đường cắt.

## Ghi chú thực thi

Ngày 13 tháng 12 năm 2026, ngoài dòng thời gian hư cấu của nhóm, các ví dụ P1–P4 được chạy bằng CPython 3.12.9 và thư viện chuẩn Python trên Windows 11. Lệnh dưới đây được chạy trong kho mã riêng của tác giả, mã nguồn chưa công khai:

```text
.venv/Scripts/python.exe books/predictive-healthcare/experiments/ch017/run.py --fixture books/predictive-healthcare/experiments/ch017/fixture.json
```

Lần chạy cuối hoàn tất thành công; cả 18 điều kiện kiểm tra đều đạt và không có thông báo lỗi. Một lần chạy lại độc lập cho kết quả trùng với đầu ra đã lưu. Đây là kết quả kiểm chứng phép tính trên đầu vào tổng hợp, không phải bằng chứng lâm sàng hay kết quả của câu chuyện tháng Mười.

Trên tập \\(I=\\{3,4,5,6\\}\\), SNR thành phần sau khi lọc lần lượt là 56 cho MA lùi, 92 cho MA tâm và xấp xỉ 60.2704 cho EMA; các giá trị dB tương ứng khoảng 17.4819, 19.6379 và 17.8010. RMSE được báo là sai số của **thành phần sạch sau lọc so với bước sạch ban đầu** trên cùng chỉ số: lần lượt khoảng 1.4907, 0.9428 và 1.1456 au. Đây không phải RMSE của tổng quan sát đã lọc so với tín hiệu sạch, cũng không phải sai số khử nhiễu tổng thể. Các phép tính là số học của những chuỗi được gán, không phải ước lượng độc lập về hiệu quả nhiễu. Vì hỗ trợ giống nhau nhưng mục tiêu đại lượng khác nhau, không gộp chúng thành một điểm số và không chọn phương pháp thắng cuộc.

Theo chính cài đặt trực tiếp được chạy, MA lùi và MA tâm cần cỡ \\(\\kern0pt O(NW)\\) phép cộng cho một chuỗi dài \\(\\kern0pt N\\) với cửa sổ \\(\\kern0pt W\\); EMA và truy hồi thông thấp cần cỡ \\(\\kern0pt O(N)\\); các chỉ số RMSE/SNR tính trên \\(\\kern0pt |I|\\) điểm cần cỡ \\(\\kern0pt O(|I|)\\). Mã giữ các mảng chiều dài \\(\\kern0pt N\\), nên bộ nhớ làm việc cho mỗi chuỗi cỡ \\(\\kern0pt O(N)\\), ngoài kết quả được tuần tự hóa. Đây là phân tích thao tác và lưu trữ của mã cụ thể, không phải benchmark. Với \\(\\kern0pt N=8\\), \\(\\kern0pt W=3\\), không có kết luận hiệu năng đáng kể nào được rút ra.

Không có NumPy, SciPy hay thư viện khoa học nào được chạy; không có gói nào được cài. Không có DFT/FFT, fit mô hình, dữ liệu bệnh nhân, dữ liệu PC001 hay kết quả render nào tham gia. Hình SVG và công thức ở đây chưa được kiểm tra trong một bản render MathML/HTML thực tế. Các kết quả được giữ trong phạm vi của dữ liệu tổng hợp và lần chạy chuẩn thư viện đã ghi nhận.

## Tài liệu tham khảo và đọc thêm

- Roberts, Control Chart Tests Based on Geometric Moving Averages (1959). https://doi.org/10.1080/00401706.1959.10489860
- NIST/SEMATECH, EWMA Control Charts. https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm
