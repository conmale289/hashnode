---
title: "Chương 16: Dữ liệu sinh hiệu không bao giờ đứng yên"
datePublished: 2026-12-15T04:49:12.349Z
cuid: cmxo82567000202mdevy3gvwv
slug: predictive-healthcare-ch016
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5ef5edd9-65d4-4768-ae13-e51ed80ae07e.png
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Minh đặt lên bàn tôi một bản phác thảo: bốn chấm xanh, bốn chấm cam, cách đều theo thứ tự hàng. Nhưng dưới hình, cậu ghi hai dãy thời điểm khác nhau.

— Em vẽ theo số thứ tự trước — cậu nói. — Rồi mới nhận ra trên giấy thì cả hai lịch trông giống nhau.

Trên màn hình vẫn còn mẫu trace từ cuộc rà soát clocks với version dữ liệu. Bản vẽ không phải extract hay dữ liệu bệnh nhân; Minh tự đặt các điểm để hỏi điều cần biết trước khi chọn mô hình: khi phép đo không xuất hiện cùng nhịp, ta lưu lịch sử thế nào?

— Nếu dùng hàng số 0, 1, 2, 3 thì khoảng cách giữa các lần đo bị mất — Minh nói. — Em muốn giữ dấu thời gian ngay từ đầu.

Tôi gật đầu. Đây không phải dấu hiệu về báo cáo accuracy cũ hay lời giải thích cho cảnh báo hư cấu. Nó mở ra bài toán biểu diễn: giữ thứ tự, thời gian, đơn vị và trạng thái quan sát mà không giả định mọi biến được đo cùng lúc.

## Khi số hàng giả làm đồng hồ

Ta có thể bắt đầu với một đại lượng duy nhất. Gọi chuỗi đơn biến là các cặp thời điểm và giá trị \\(\\kern0pt (t\_i,x\_i)\\), sau khi đã xác định timestamp nào có ý nghĩa cho câu hỏi đang xét. Với nhiều đại lượng, ta nói đến chuỗi đa biến, nhưng từ “đa biến” chỉ nói rằng có nhiều kênh; nó không nói rằng tất cả các kênh có cùng số phép đo, cùng khoảng cách hay cùng timestamp. Đơn vị cũng thuộc về từng biến: một giá trị tính bằng beats/min không thể âm thầm dùng chung trục số với một giá trị tính bằng mmol/L.

Trong bài tập của Minh, các nhãn `HR`, `beats/min` và các số 70, 80, 90 chỉ là ký hiệu giáo dục được tự đặt. Chúng không phải giá trị bệnh nhân, khoảng tham chiếu hay lịch đo của một bệnh viện. Giữ đúng ranh giới ấy giúp ta dùng ví dụ đủ cụ thể để tính toán mà không ngụ ý rằng đã biết điều gì về sinh lý thật.

Minh viết cùng một dãy giá trị hai lần:

| Chỉ số hàng \\(\\kern0pt i\\) | 0 | 1 | 2 | 3 |
| --- | ---: | ---: | ---: | ---: |
| Giá trị tự đặt \\(\\kern0pt x\_i\\) (beats/min) | 70 | 80 | 90 | 80 |
| Lịch đều \\(\\kern0pt t\_i\\) (phút) | 0 | 10 | 20 | 30 |
| Lịch không đều \\(\\kern0pt t\_i\\) (phút) | 0 | 5 | 25 | 30 |

Ở hai dòng thời gian, cùng các giá trị và cùng phép trừ theo hàng tạo ra dãy \\(\\kern0pt \[10,10,-10\]\\). Nhưng các khoảng thời gian liền kề lại khác nhau. Với lịch đều, các gap là \\(\\kern0pt \[10,10,10\]\\) phút; với lịch kia, chúng là \\(\\kern0pt \[5,20,5\]\\). Nhìn riêng vào chỉ số hàng, ta không thể biết dãy thứ hai có một khoảng dài gấp bốn lần khoảng bên cạnh. Hình đầu giữ hai cách đọc ấy cạnh nhau: bên trái là thứ tự hàng, bên phải là trục phút. Các điểm vẫn là điểm rời rạc; hình không nối chúng thành một diễn biến liên tục.

![Hai panel cùng dải HR 65–95 beats/min. Panel trái đặt bốn điểm theo chỉ số hàng 0–3 nên cách đều. Panel phải đặt hai bộ giá trị trên trục 0–40 phút: lịch đều xanh ở 0,10,20,30; lịch không đều cam ở 0,5,25,30. Không có đường nối giữa các điểm.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5ef5edd9-65d4-4768-ae13-e51ed80ae07e.png)

*Cùng bốn giá trị HR tự đặt, (70, 80, 90, 80) beats/min, tạo hai lịch: đều tại phút 0, 10, 20, 30 và không đều tại phút 0, 5, 25, 30. Trục số thứ tự làm hai lịch trông cách đều; trục phút giữ các khoảng 5/20/5 nhìn thấy được. Hình vẽ điểm quan sát rời rạc, không nối chúng thành quỹ đạo.*


Nếu các thời điểm đã sắp thứ tự là \\(t\_1,\\ldots,t\_n\\), khoảng cách giữa hai quan sát liền nhau được định nghĩa là

$$
\\Delta t\_i=t\_i-t\_{i-1}, \\qquad i=2,\\ldots,n.
$$

Với dữ liệu thời gian hợp lệ trong ví dụ, ta cần \\(\\kern0pt t\_i>t\_{i-1}\\) để gap dương; timestamp trùng đòi hỏi một quy tắc xử lý va chạm, còn thứ tự giảm thường cho thấy đầu vào chưa được sắp theo clock đã chọn. Không nên chia cho một khoảng bằng không hoặc lặng lẽ gộp hai bản ghi có cùng khóa. Đây là điều kiện của phép tính, chưa phải quy tắc xử lý cho một nguồn dữ liệu cụ thể.

Một chuỗi được lấy mẫu đều nếu khoảng cách cố định \\(\\Delta\\) lặp lại theo thời gian, có thể viết \\(t\_i=t\_0+i\\Delta\\) khi bắt đầu đánh số từ 0. Khi đó ta định nghĩa tần số lấy mẫu

$$
f\_s=\\frac{1}{\\Delta}.
$$

Nếu \\(\\Delta\\) tính bằng phút, \\(\\kern0pt f\_s\\) có đơn vị phút nghịch đảo; nếu dùng giây thì đơn vị là giây nghịch đảo. Nó không phải một con số trần tách khỏi đơn vị thời gian. Với lịch đều trong bảng, \\(\\Delta=10\\) phút nên \\(\\kern0pt f\_s=1/10\\) mỗi phút. Với lịch có gap 5, 20, 5 phút, không có một \\(\\Delta\\) duy nhất mô tả mọi khoảng; gán cho nó một tần số lấy mẫu đều chính xác sẽ xóa mất thông tin không đều mà ta vừa giữ lại.

Linh bước qua cạnh bàn, nhìn vào cách tôi ghi chữ “tốc độ”.

— Nếu nói tốc độ lấy mẫu trung bình, mẫu số là khoảng nào?

Đó là câu hỏi quan trọng. Tên gọi “tốc độ” thường che giấu một quy ước đếm. Nếu chỉ muốn tốc độ trên span giữa hai điểm đầu và cuối, với ít nhất hai quan sát, ta có thể định nghĩa

$$
r\_{\\mathrm{span}}=\\frac{n-1}{t\_n-t\_1}.
$$

Tử số là số khoảng giữa các mốc, không phải số mốc. Một đại lượng khác có thể là số điểm thuộc một cửa sổ đã khai báo chia cho độ dài cửa sổ:

$$
r\_{\[a,b\]}=\\frac{\\#\\{i:a\\le t\_i\\le b\\}}{b-a},\\qquad b>a.
$$

Ở đây ví dụ dùng hai đầu mút đóng để đếm điểm, nhưng mẫu số vẫn là độ dài \\(\\kern0pt b-a\\). Nếu khoảng được định nghĩa theo quy ước nửa mở, tập điểm đếm có thể khác. Các đại lượng này là định nghĩa với mẫu số và quy tắc endpoint được nói rõ, không phải một “tốc độ thực” duy nhất do dãy tự khai báo.

Trên lịch đều từ phút 0 đến phút 30, ba gap cho \\(r\_{\\mathrm{span}}=3/30=1/10\\) mỗi phút. Nếu đếm cả bốn điểm trong cửa sổ ngoài \\(\\kern0pt \[0,40\]\\), ta cũng được \\(\\kern0pt 4/40=1/10\\) mỗi phút. Hai con số trùng nhau do lựa chọn cụ thể. Đổi cửa sổ ngoài thành \\(\\kern0pt \[0,30\]\\), vẫn đếm cả hai đầu, thì \\(\\kern0pt r\_{\[0,30\]}=4/30=2/15\\), trong khi span rate vẫn là \\(\\kern0pt 3/30=1/10\\). Kết quả bằng nhau ở một cửa sổ không biến hai công thức thành một. Chỉ số hàng không có đơn vị thời gian nên không thể tự nói rằng ba bước tương ứng ba phút hay ba giờ.

Tôi trở lại phép tính ban đầu. Sai phân theo hàng \\(\\kern0pt x\_i-x\_{i-1}\\) nói mức thay đổi giữa hai giá trị; nó chưa nói thời gian đã trôi qua. Nếu muốn tính một secant giữa hai endpoint quan sát, ta chia cho gap:

$$
s\_i=\\frac{x\_i-x\_{i-1}}{t\_i-t\_{i-1}}.
$$

Với HR tự đặt và gap tính bằng phút, đơn vị của \\(\\kern0pt s\_i\\) là \\((\\mathrm{beats/min})/\\mathrm{min}\\). Trên lịch đều, ba secant lần lượt là \\(\\kern0pt \[1,1,-1\]\\) theo đơn vị ấy; trên lịch không đều, chúng là \\(\\kern0pt \[2,1/2,-2\]\\). Phép chia này mô tả độ dốc trung bình giữa hai đầu mút, không đo đạo hàm tức thời, không tái dựng đường ở giữa, và không được gọi là tốc độ sinh lý đã quan sát.

Đó là lý do biểu diễn theo hàng không đủ: nó giữ thứ tự, nhưng không thời lượng nếu thiếu timestamp hoặc quy tắc suy ra. Mảng `[70, 80, 90, 80]` không cho biết clock, đơn vị, nguồn hay trạng thái đo. “Mỗi bước” có thể là chỉ số hoặc khoảng thật; tên `time_series` không bổ sung thông tin ấy.

## Một lịch sử nhiều biến không phải một đồng hồ chung

Huy kéo bản trace của buổi trước lại gần và dùng bút khoanh ba cột giờ.

— Mình phải giữ riêng lúc sự kiện có hiệu lực, lúc được phát hành, và lúc hệ thống có thể dùng nó. Nếu gộp chúng lại, tên trường sẽ quyết định hộ mình một việc mà nguồn chưa xác nhận.

Trong các hệ thống dữ liệu lâm sàng, một quan sát, một báo cáo kết quả và thời điểm hệ thống thực sự có thể truy cập phiên bản ấy có thể mang những ý nghĩa thời gian khác nhau. Phạm vi các khái niệm được ghi nhận trong tài liệu đã đọc không xác nhận rằng một timestamp địa phương cụ thể tương ứng hoàn hảo với từng nghĩa đó. Vì thế, ví dụ này dùng ba trường riêng làm provenance; nó không định nghĩa schema chuẩn và cũng không khẳng định đã xác minh clock của PROMETHEUS.

Hãy mô tả mỗi sự kiện bằng ít nhất một mã biến, một timestamp theo clock đã khai báo, một giá trị và đơn vị. Với biến \\(\\kern0pt j\\), ký hiệu các bản ghi là \\(\\kern0pt (t\_{ij},x\_{ij},u\_j)\\). Chỉ số \\(\\kern0pt j\\) chọn kênh; \\(\\kern0pt i\\) đếm các sự kiện của riêng kênh đó. Khi nhiều biến có lịch riêng, \\(\\kern0pt n\_j\\) có thể khác nhau. Muốn so sánh hai bản ghi theo thời điểm, cần so timestamp của chúng, chứ không thể kết luận chúng đồng thời chỉ vì cùng đứng ở hàng 2 trong hai danh sách.

Minh đưa một ví dụ tổng hợp khác lên bảng. Bốn sự kiện HR có thời điểm hiệu lực ở phút 0, 5, 25, 30; hai sự kiện của một kênh lab minh họa có thời điểm 2 và 18. Nhãn HR dùng beats/min, còn lab dùng mmol/L. Để giữ provenance, từng sự kiện trong ví dụ cũng có issued time và available time riêng. Các số, nhãn và clock đều được dựng để dạy về cấu trúc; chúng không phải đơn vị hoặc cadence đã được kiểm chứng trong một hệ thống bệnh viện.

Một biểu diễn là danh sách sự kiện:

| ID tự đặt | Biến | Thời điểm hiệu lực (phút) | Giá trị và đơn vị | Phát hành (phút) | Khả dụng (phút) |
| --- | --- | ---: | --- | ---: | ---: |
| HR1 | HR | 0 | 70 beats/min | 1 | 2 |
| HR2 | HR | 5 | 80 beats/min | 6 | 7 |
| L1 | lab | 2 | 4 mmol/L | 9 | 12 |
| HR3 | HR | 25 | 90 beats/min | 26 | 27 |
| L2 | lab | 18 | 6 mmol/L | 24 | 28 |
| HR4 | HR | 30 | 80 beats/min | 31 | 32 |

Danh sách này không buộc hai kênh phải chung nhịp lấy mẫu. Nếu cần bảng chữ nhật, có thể tạo trục \\(\\tau\_1<\\cdots<\\tau\_T\\) từ hợp timestamp đã chọn rồi quy định cách đặt biến vào hàng/cột. Ví dụ lấy hợp đã sắp xếp của thời điểm hiệu lực: \\(\\kern0pt \[0,2,5,18,25,30\]\\), tạo matrix \\(T\\times p=6\\times2\\). Cột có chung trục thời gian nhưng đơn vị HR và lab vẫn khác nhau.

Tại một hàng \\(\\tau\_k\\), một biến có thể được đo đúng ở thời điểm ấy, hoặc không có sự kiện tương ứng. Vì thế, ô không quan sát không nên tự động mang số 0. Có thể biểu diễn mặt nạ quan sát \\(\\kern0pt M\\) bằng 1 nếu có phép đo gốc đúng thời điểm, bằng 0 nếu không. Một lược đồ rõ ràng giữ giá trị vắng mặt riêng với số 0:

$$
X\_{kj}=
\\begin{cases}
x\_{ij},& t\_{ij}=\\tau\_k,\\\\
\\bot,& \\text{không có phép đo đúng thời điểm},
\\end{cases}
\\qquad
M\_{kj}=\\mathbf{1}\\{\\exists i:t\_{ij}=\\tau\_k\\}.
$$

Ở đây \\(\\bot\\) là ký hiệu “không có quan sát đúng tại ô”, còn \\(\\kern0pt M\_{kj}\\) chỉ ghi nhận sự có mặt của quan sát. Với \\(\\kern0pt p\\) biến, \\(\\kern0pt X\\) có dạng \\(T\\times p\\) nhưng các giá trị thuộc đơn vị riêng theo cột; nếu phải lưu trong một tensor số học thuần, hệ thống cần một quy ước mã hóa giá trị vắng mặt mà không nhầm nó với dữ liệu số. Mặt nạ vẫn là một mảng cùng hình dạng, có phần tử 0 hoặc 1. Các ký hiệu này là một lược đồ bài học, không phải lựa chọn feature hay alignment cho PC001.

Linh và tôi cùng xếp sự kiện theo vị trí trong hai danh sách: HR1 đi với L1, HR2 với L2. Những cặp ấy có thời điểm hiệu lực lần lượt \\(\\kern0pt (0,2)\\) và \\(\\kern0pt (5,18)\\) phút. Cùng vị trí không có nghĩa cùng thời điểm. Nếu ta dựng ma trận bằng cách ghép “đo thứ nhất với đo thứ nhất”, hình chữ nhật có thể khiến người đọc tưởng phép đo xảy ra đồng bộ trong khi nguồn chỉ cho thấy các mốc khác nhau. Bất kỳ ma trận chung nào vì thế cần công bố quy tắc tạo hàng, clock, thứ tự cột, xử lý trùng thời điểm và trạng thái từng ô.

![Hai lane sự kiện HR và lab có trục chung 0–40 phút; vòng tròn là effective, hình vuông outline là issued, hình vuông đặc là available, tại các tọa độ riêng. Bóng vàng đánh dấu (5,25). Bảng sáu hàng union time hiển thị HR/lab exact value, mask, display value và elapsed minutes; nó phân biệt null, quan sát mới và giá trị carry. Có 4/6 quan sát HR, 2/6 lab, 5 ô carry và một ô lab trước lần quan sát đầu tiên.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/9531c720-beb6-487d-9a19-827d26879d63.png)

*Các sự kiện tự đặt giữ HR (beats/min) và lab (mmol/L) trên lịch riêng; effective, issued và available có marker phút riêng. Khoảng (5,25) là lựa chọn minh họa theo effective time. Bảng dưới lấy union-time (0,2,5,18,25,30): exact value/mask tách khỏi display carry và thời gian trôi qua; ô carry luôn mask 0. Hàng đầu lab chưa có prior event nên value và elapsed đều vắng. Matrix hiển thị hồi cứu theo effective time, không phải ma trận feature khả dụng tại cutoff hay lựa chọn PC001.*


Ở phút 18, ma trận exact-time có HR vắng mặt và lab bằng 6. Có thể thêm một cột hiển thị riêng cho HR bằng cách mang giá trị HR gần nhất về phía trước: khi ấy ô HR hiển thị 80, nhưng nó vẫn trỏ về sự kiện HR2 ở phút 5. Mask của ô ấy vẫn là 0; nó không trở thành phép đo mới tại phút 18. Trong cùng hàng, tuổi của giá trị HR được tính là 18−5=13 phút; với lab vừa được quan sát, elapsed là 0. Ở phút 0, chưa có sự kiện lab trước đó, nên cả giá trị hiển thị lẫn thời gian từ lần đo trước đều vắng mặt, chứ không phải 0 phút.

Phân biệt bốn thứ giúp tránh nhầm lẫn:

1. Giá trị quan sát được tại chính hàng hiện tại.
2. Mask nói rằng có hay không có quan sát gốc tại hàng.
3. Giá trị được mang sang để tiện hiển thị, vẫn kèm ID sự kiện nguồn.
4. Thời gian đã trôi qua từ một quan sát trước đó, nếu nó được tính theo một quy tắc tường minh.

Chúng không thể thay thế nhau. Số 0 có thể là phép đo; ô vắng mặt không có quan sát đúng thời điểm. Carry là giá trị cũ, elapsed là thời lượng. Mask 0 không giải thích vì sao chưa đo hay phân biệt “chưa đo” với “không áp dụng”.

Ngay cả khi ta lưu sự kiện theo thời gian hiệu lực, dữ liệu ấy chưa chắc đã sẵn sàng cho một quyết định trực tuyến. Quy tắc carry trong hình tra sự kiện mới nhất có effective time không muộn hơn hàng và dùng nó để minh họa. Nó cố tình không xét issued/available time. Vì thế đây là dựng hình hồi cứu, không phải “giá trị có thể biết được ở thời điểm dự báo”. Để tái dựng dữ liệu tại một thời điểm đã chọn, ta phải kiểm tra clock khả dụng phù hợp và lineage của từng phiên bản theo câu hỏi đã định nghĩa. Chỉ đồng bộ hóa trục thời gian không đủ để xác định dữ liệu đã khả dụng hay chưa.

Trong code của ví dụ, \\(\\kern0pt E\\) là số sự kiện, \\(\\kern0pt V\\) số biến và \\(\\kern0pt T\\) số timestamp hàng chung. Dò sự kiện trùng bằng set/dict dựa trên cặp biến–thời điểm; sau đó sắp hợp timestamp, mất \\(O(E\\log E)\\). Implementation minh họa duyệt input để chia sự kiện theo từng biến, tốn \\(\\kern0pt O(VE)\\), rồi với mỗi hàng và mỗi biến quét danh sách của biến để tìm sự kiện gần nhất trước hoặc tại hàng. Tổng bước dựng ma trận là \\(\\kern0pt O(TE)\\) trong code này. Không có chỉ mục thời gian hoặc thuật toán tối ưu được tuyên bố; đây là phân tích thao tác cụ thể trên chương trình đã đọc, không phải benchmark, độ phức tạp của mọi cách dựng ma trận, hay lời hứa về tốc độ production.

Một thiết kế có thể giữ danh sách sự kiện gốc làm dữ liệu chính, rồi sinh bảng chữ nhật theo nhu cầu. Danh sách giữ lại thời điểm và thông tin truy xuất nguồn gốc của từng sự kiện. Ma trận thuận tiện cho thuật toán cần tensor. Tuy nhiên, việc tạo lưới, chia khoảng, gộp bản ghi trùng, mang giá trị cũ sang hàng sau hay xử lý ô trống đều đưa thêm giả định và cần được ghi lại. Với schema chưa xác nhận, nhóm chưa chọn cách nào cho PC001.

## Khoảng trống giữa hai phép đo

Minh dùng bút đen chấm hai điểm ở \\(\\kern0pt (0,70)\\) và \\(\\kern0pt (30,80)\\), rồi nối chúng bằng một đường thẳng.

— Đường này nhìn hợp lý.

— Nó là một giả định hữu ích để vẽ — tôi nói. — Nhưng chính hai điểm không chứng minh đoạn nối đã xảy ra.

Ta có thể viết hai đường giả định:

$$
z\_A(t)=70+\\frac{t}{3},
\\qquad
z\_B(t)=70+\\frac{t}{3}+12\\frac{t}{30}\\left(1-\\frac{t}{30}\\right).
$$

Các công thức áp dụng trên đoạn từ 0 đến 30 phút trong bài tập. Cả hai bằng 70 tại đầu đoạn và 80 tại cuối đoạn. Ở phút 15, đường A cho 75 còn đường B cho 78. Nếu chỉ có hai endpoint, không có quan sát nào trong ví dụ quyết định đường nào nằm giữa. Nét đứt trong hình nhắc rằng đây là hai path được gán để minh họa, không phải quỹ đạo sinh lý đo được, khoảng tin cậy hay nội suy đã xác minh.

![Đồ thị HR beats/min theo phút 0–30. Hai đường đứt nét xanh và cam theo công thức giả định cùng gặp tại các marker quan sát (0,70) và (30,80). Ở phút 15, đường A là 75 và B là 78. Chú giải nói rõ chỉ endpoint là observation; các đường bên trong là assumed formulas.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/229eb35b-07cf-49fb-a4de-024c1ed3e73d.png)

*Hai đường đa thức được giả định đi qua cùng hai điểm tự đặt, (0,70) và (30,80) beats/min, nhưng khác nhau ở phút 15 (75 so với 78). Chỉ hai marker đậm ở endpoint là quan sát; đường đứt là path giả định, không phải phép nội suy đã xác minh hay đường sinh lý được đo. Các khoảng trống không chọn duy nhất một path hoặc noise decomposition.*


Ta có thể mô tả rất đơn giản một phép đo giả định:

$$
x\_i=z(t\_i)+\\varepsilon\_i.
$$

Trong ký hiệu này, \\(\\kern0pt x\_i\\) là giá trị quan sát, \\(\\kern0pt z(t\_i)\\) là thành phần nền ta giả định tại thời điểm đó, và \\(\\varepsilon\_i\\) là phần dư quan sát so với thành phần ấy. Ba đại lượng phải cùng đơn vị. Công thức chỉ tách hai phần theo một giả định bài học; nó không nói rằng dữ liệu y tế thực sự tuân theo luật cộng này, cũng không chỉ định một phân phối nhiễu.

Ngay cả với đúng hai giá trị quan sát 70 và 80, có thể gán phần nền \\(\\kern0pt (70,80)\\) và phần dư \\(\\kern0pt (0,0)\\); cũng có thể gán phần nền \\(\\kern0pt (68,78)\\) cùng phần dư \\(\\kern0pt (2,2)\\). Cả hai cách cộng đều tái tạo cùng endpoints. Nếu không có thêm dữ liệu và assumptions, quan sát không tự xác định duy nhất phần nào là nền, phần nào là nhiễu, hoặc path giữa các lần đo. Ta không suy ra Gaussianity, independence, stationarity, độ chính xác của thiết bị, sai số xét nghiệm hay nguyên nhân sinh lý từ bài tập này.

Lan đã nghe chúng tôi bàn về những con số tự đặt. Cô chỉ vào hình:

— Miễn là đường nối không biến thành câu chuyện về một bệnh nhân. Hai điểm trong ví dụ không cho mình biết một diễn biến lâm sàng.

Đó là giới hạn cần giữ. Một sơ đồ có thể làm lộ ra câu hỏi toán học mà nó không trả lời. “Giá trị kế tiếp cách bao lâu?” là câu hỏi về timestamps. “Điều gì xảy ra giữa hai phép đo?” là câu hỏi khác, đòi hỏi dữ liệu hoặc giả định khác. “Vì sao khoảng cách đó xuất hiện?” lại là câu hỏi về quy trình tạo dữ liệu. Không nên lấp khoảng trống bằng một cơ chế nghe hợp lý như chuyển động, artifact, thay đổi thiết bị, xét nghiệm hay can thiệp; không có bằng chứng ở đây để chọn nguyên nhân nào.

## Quy tắc lưu trước khi chọn thuật toán

Tôi viết ở cuối trace một yêu cầu hẹp: giữ event-level record với danh tính biến, timestamp và clock, giá trị, đơn vị, trạng thái quan sát và provenance. Nếu cần ma trận, phải ghi rõ trục hàng, thứ tự cột, phép ánh xạ sự kiện vào ô, cách xử lý xung đột và cách phân biệt observation với giá trị được tạo ra. Availability cần được bảo toàn riêng với event/effective time. Đây là yêu cầu cho lần kiểm tra schema sau, không phải tuyên bố rằng PROMETHEUS đã hỗ trợ những trường ấy hay rằng chúng ta đã chọn alignment.

Minh đọc lại mấy dòng rồi mở notebook của mình.

— Vậy em giữ danh sách sự kiện nguyên bản, còn bảng chung để thành một view có quy tắc?

— Đúng. Trước tiên ta cần biết nguồn có những clock và provenance nào. Khi biết câu hỏi phân tích, ta mới biện minh được phép biến đổi nào. Nếu dựng một matrix, nó phải nói rõ đang làm gì với từng hàng.

Huy ghi chú cạnh trường “available” rằng chưa xác minh semantics của bất kỳ hệ thống cụ thể nào. Linh yêu cầu lưu đơn vị và quy ước tính rate cùng kết quả. Lan nhắc rằng hình minh họa không phải đánh giá lâm sàng. Mỗi người giữ một phần việc riêng: integration xác minh lineage và clock; nghiên cứu nêu các phép biến đổi; người phụ trách lâm sàng xác định câu hỏi và ý nghĩa khi dữ liệu thật được cho phép. Không ai trong phòng có cơ sở để lấp các ô chưa biết bằng suy đoán.

Với PC001, chúng tôi chưa chọn biến dự báo, cadence, grid, phép gộp, imputation, feature, ngưỡng hay hành động. Dataset vẫn chưa có; mô hình chưa được huấn luyện; kiến trúc còn ở phiên bản khái niệm. Những câu hỏi về nguồn, clock, outcome, dân số và quy trình đánh giá vẫn mở. Bản trace này không giải thích nguyên nhân của báo cáo ban đầu, cũng không đóng các câu hỏi điều tra còn lại.

Minh đặt cạnh nhau hai bản vẽ: một có bốn chấm nằm đều trên hàng, một giữ khoảng trống dài giữa phút 5 và 25. Ở trang kế, cậu để trống vùng giữa hai mốc thay vì tự nối đường. Tôi nhìn vùng trắng ấy như một ghi chú đúng chỗ: dữ liệu cho ta biết điều gì đã được ghi, nhưng không tự kể toàn bộ câu chuyện của khoảng thời gian chưa quan sát.

Nếu một phép đo mới đến chậm, hoặc một giá trị hiển thị đã cũ, ta còn có thể mô tả trạng thái hiện tại bằng cách nào mà không giả vờ rằng mọi điểm đều mới? Câu hỏi về smoothing và những gì hệ thống có thể biết theo thời gian còn nằm phía trước; ở đây, điều cần giữ lại là khoảng trống vẫn thuộc về biểu diễn, ngay cả khi nó chưa có câu trả lời.

## Ghi chú thực thi

Ngoài cuộc trao đổi hư cấu cuối tháng Mười, ngày 13 tháng Mười Hai năm 2026 theo UTC, nhóm đã chạy một phép kiểm cục bộ trên dữ liệu tự đặt. Lệnh dưới đây được chạy trong kho mã riêng của tác giả, mã nguồn chưa công khai:

```powershell
.venv\Scripts\python.exe books/predictive-healthcare/experiments/ch016/run.py
```

Đó là CPython 3.12.9 trên Windows 11, dùng thư viện chuẩn của Python; mã con thực hiện các kiểm tra. Lần chạy kết thúc với exit status 0, stderr rỗng và 102 check/assertion thành công. Một lần chạy lại trực tiếp mã con tạo stdout byte-identical với artifact đã lưu. Đây là bằng chứng về việc code xác định chạy trên chính bộ dữ liệu minh họa đã cố định, không phải một quan sát từ bệnh viện hay thí nghiệm về hiệu quả lâm sàng.

Phép kiểm H1 giữ bốn giá trị không đổi, rồi so lịch đều và lịch 5/20/5 phút. Nó xác nhận phép trừ theo hàng giống nhau còn gap và secant khác nhau. H2 dựng lưới hợp sáu thời điểm cho hai biến, kiểm mask đúng tại các sự kiện gốc, giữ năm ô carry ở mask 0, và giữ ô lab trước lần quan sát đầu tiên là vắng mặt. Chương trình cũng từ chối timestamp trùng cho cùng biến khi chưa khai báo quy tắc gộp, từ chối unit không khớp, và tách một số 0 được đo khỏi null. H3 kiểm hai công thức cùng endpoint nhưng khác giá trị giữa đoạn và hai phép gán nền/phần dư cho cùng quan sát. Những kết quả cụ thể này do input tự đặt quyết định; chúng không xác thực một cấu trúc lâm sàng.

Chương trình dùng `Fraction` của thư viện chuẩn để tính phân số chính xác cho các secant, rate và giá trị path của ví dụ. Việc chọn phân số tránh sai lệch làm tròn trong các kiểm tra số học nhỏ này; nó không làm dữ liệu trở thành đo lường chính xác về sinh lý. Với một ví dụ khác dùng thời gian thực, độ chính xác cần được xem xét theo đơn vị, cách ghi timestamp và yêu cầu của ứng dụng. Code chỉ kiểm một tập các điều kiện đã viết; 102 check không phải 102 bệnh nhân, không phải 102 thí nghiệm độc lập và không cho biết chất lượng của một hệ thống xử lý dữ liệu thực tế.

NumPy, SciPy, pandas, scikit-learn, Matplotlib và PyTorch vắng mặt trong môi trường dò; không cài package. Không chạy dữ liệu bệnh nhân, kiểm schema/cadence, đo chính xác thiết bị/assay, chọn imputation, filtering, DFT/FFT, forecasting, huấn luyện hay so sánh PC001; không ước lượng noise law. SVG/XML đã qua source check, nhưng ảnh render và MathML tích hợp vẫn chưa được kiểm tra.

## Tài liệu tham khảo và đọc thêm

- Che và cộng sự, Recurrent Neural Networks for Multivariate Time Series with Missing Values (2018). https://doi.org/10.1038/s41598-018-24271-9
