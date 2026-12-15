---
title: "Chương 4: Những dữ liệu chưa từng được ghi lại"
datePublished: 2026-12-15T04:47:16.538Z
cuid: cmxo7znte000002pg8dsbbei1
slug: predictive-healthcare-ch004
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Buổi làm việc giữa tháng Mười bắt đầu bằng câu hỏi chúng tôi để ngỏ ở cuộc họp trước: nếu một phép đo xuất hiện trong hồ sơ, nó có thể đến muộn hơn thời điểm nó mô tả; vậy một ô trống thì nói được gì?

Minh mở một feature matrix do cậu tự dựng cho ví dụ tổng hợp. Ba hàng đại diện cho `SYN-A`, `SYN-B` và `SYN-C`. Bốn cột là bốn khoảng thời gian, mỗi ô biểu diễn trạng thái của tín hiệu tổng hợp `signal-X` trong khoảng tương ứng. Không có hồ sơ hay định danh người bệnh nào đứng sau các nhãn này, cũng không có chẩn đoán, đơn vị lâm sàng hay ngưỡng cảnh báo. Có ô chứa số, có ô chứa `?`, có ô để trống.

— Em biết ô nào thiếu — Minh nói. — Nhưng em không biết tất cả những ô đó có cùng nghĩa không.

Lan nghiêng người nhìn bảng.

— Một ô trống có thể là chưa có chỉ định đo. Nó cũng có thể là đã định đo nhưng chưa thực hiện, có kết quả nhưng hệ thống chưa nhận, hay chỉ là không nằm trong bản xuất này. Mình không được biến nó thành nhận định về tình trạng người bệnh.

Huy gật đầu. Anh từng được giao lần theo các timestamp ở buổi trước, nhưng worksheet hiện tại vẫn chỉ là bản nháp. Không ai trong phòng đã kiểm tra một hệ thống bệnh viện hay dữ liệu PROMETHEUS có thật.

— Cần tách điều mình quan sát được khỏi điều mình đoán về lý do — tôi nói. — Và tách cả hai khỏi giả định thống kê về cơ chế tạo ra dữ liệu thiếu.

Tôi viết lên bảng ba dòng: **trạng thái ghi nhận**, **cơ hội đo**, **giả định về missingness**. Bên dưới, tôi thêm một dòng nhỏ: **không suy ra sinh lý từ ô trống**.

## Ô trống không phải một trạng thái duy nhất

Trong một dữ liệu theo thời gian, “không có giá trị” có thể chỉ nhiều chuyện khác nhau. Một phép đo có thể chưa từng được lên lịch hoặc chỉ định; khi đó chưa chắc đã tồn tại một cơ hội đo hợp lệ. Một phép đo đã được chỉ định có thể chưa được thực hiện hoặc chưa hoàn tất. Một giá trị có thể đã được đo nhưng không được ghi nhận, truyền đi, ánh xạ đúng thuật ngữ, hoặc đưa vào bản xuất. Một kết quả có thể tồn tại ở nguồn nhưng chưa khả dụng ở cutoff của mô hình. Một quy tắc lọc hoặc ranh giới cửa sổ cũng có thể loại record khỏi feature matrix, dù nó đã hiện diện ở một bước khác của luồng dữ liệu.

Những khả năng ấy không đồng nghĩa với nhau. “Không có chỉ định”, “đã chỉ định nhưng chưa hoàn tất”, “có nhưng đến muộn”, “bị lọc”, và “không biết lý do” là các trạng thái thông tin khác nhau. Một ô trống trong bảng cuối có thể gom nhiều trạng thái thành cùng một ký hiệu nếu pipeline không giữ metadata. Bảng khi ấy cho biết giá trị không được hiển thị ở đó; nó chưa cho biết vì sao.

Minh chỉ vào một ô trắng cạnh `SYN-B`.

— Nếu em biến nó thành số 0, thuật toán ít nhất cũng đọc được.

— Đọc được không có nghĩa là hiểu đúng — Lan nói. — Số không có thể là một giá trị hợp lệ trong một bài toán nào đó. Nó cũng có thể khiến người xem nghĩ phép đo đã xảy ra và trả về zero. Ô này không cho ta biết một trong hai điều đó.

Lan không gán ý nghĩa lâm sàng cho `signal-X`; đó không phải biến lâm sàng mà chúng tôi có thể dùng để suy luận. Câu hỏi của chị là về biểu diễn: nếu không biết liệu có cơ hội đo hay không, thì `0` sẽ khẳng định nhiều hơn những gì bảng cho biết. Tôi đồng ý. Trong bản thiết kế, ta cần giữ riêng giá trị, trạng thái cơ hội/quan sát, và availability tại cutoff. Nếu lý do chưa biết, trạng thái phải giữ nguyên là unknown, không được điền bằng một câu chuyện tiện lợi.

Ta có thể đặt các trạng thái cạnh nhau mà không gộp chúng:

| Trạng thái khái niệm | Ta biết gì trong ví dụ? | Không thể kết luận gì từ trạng thái đó? |
|---|---|---|
| `available` | Có giá trị và nó được xem là sẵn sàng tại cutoff minh họa | Giá trị có ý nghĩa sinh lý hay lâm sàng gì |
| `not_ordered` | Ví dụ nói không có cơ hội đo hợp lệ đã biết | Vì sao không được chỉ định, hoặc người bệnh có cần đo hay không |
| `ordered_not_completed` | Có cơ hội đã biết nhưng chưa có giá trị sẵn sàng | Vì sao phép đo không hoàn tất |
| `recorded_but_late` | Giá trị có trong ví dụ nhưng chưa sẵn sàng tại cutoff | Nó có đến muộn trong một hệ thống thật nào không |
| `filtered` | Một quy tắc trích xuất giả định đã loại record | Quy tắc lọc có đúng, sai hay có hệ quả lâm sàng gì |
| `unknown` | Ví dụ không đủ thông tin để xác định cơ hội hoặc lý do | Có phép đo hay không, hoặc vì sao thiếu |

`filtered` là một khả năng cần bảo toàn nếu nguồn hoặc pipeline ghi nhận được việc lọc. Trạng thái này chưa được gán trong bảng availability ở phần sau. Bảng trạng thái ở trên chỉ làm rõ ý nghĩa của dữ liệu trong ví dụ, chưa đủ để đưa ra lời khuyên về xét nghiệm hay chăm sóc.

## Ba giả định thống kê không phải ba nhãn nhìn thấy trong heatmap

Sau khi chia trạng thái, ta mới có thể hỏi cách thống kê mô hình hóa missingness. Gọi \\(\\kern0pt Y\\) là dữ liệu đầy đủ mà ta muốn phân tích, \\(Y\_{\\mathrm{obs}}\\) là phần đã quan sát, và \\(\\kern0pt R\\) là chỉ báo phần nào bị thiếu. Trong cách nói phổ biến ngày nay:

- **MCAR** (missing completely at random): mẫu trạng thái thiếu độc lập với dữ liệu đầy đủ \\(\\kern0pt Y\\).
- **MAR** (missing at random): sau khi điều kiện hóa trên dữ liệu đã quan sát và các biến được đưa vào mô hình, trạng thái thiếu không còn phụ thuộc vào phần giá trị chưa quan sát.
- **MNAR** (missing not at random): trạng thái thiếu vẫn có thể phụ thuộc vào giá trị chưa quan sát, ngay cả sau khi điều kiện hóa trên phần đã quan sát.

Đây là giả định về quan hệ giữa quá trình thiếu và các biến của một phân tích đã xác định, chứ không phải loại sự kiện vận hành như “không có order” hay “record bị trễ”. MAR phụ thuộc vào những biến ta gọi là quan sát được và đưa vào điều kiện; nó không phải nhãn vĩnh viễn của một dataset. Một heatmap chỉ cho thấy hình dạng của các giá trị hiện diện hoặc vắng mặt. Tự nó không cho biết phần giá trị chưa thấy đã ảnh hưởng tới việc đo hay không.

Rubin năm 1976 trình bày điều kiện để cơ chế missingness có thể được bỏ qua trong suy luận likelihood trực tiếp hoặc Bayes khi dữ liệu missing at random (thuật ngữ bài viết cũng gắn với “observed at random”) và tham số của cơ chế thiếu tách biệt với tham số quan tâm. Tôi chỉ kiểm tra được abstract và thông tin thư mục của bài này trong lần nghiên cứu này, nên không dùng nó để khẳng định những chi tiết vượt quá phần abstract đã xác minh. Không nên viết rằng Rubin năm 1976 đã giới thiệu nguyên vẹn bộ ba nhãn MCAR/MAR/MNAR theo cách sách giáo khoa thường liệt kê ngày nay.

Các thảo luận phương pháp hiện đại giúp định nghĩa rõ hơn bộ ba thuật ngữ và nhấn mạnh việc phải nói rõ cấu trúc dữ liệu đầy đủ, dữ liệu quan sát và biến được điều kiện hóa. Các phương pháp như multiple imputation hay inverse-probability weighting có thể phù hợp trong những bài toán nhất định khi giả định và mô hình được nêu rõ; chúng không biến một giả định MAR thành điều được chứng minh từ dữ liệu. MNAR thường đòi hỏi giả định mô hình bổ sung hoặc phân tích độ nhạy, vì chỉ quan sát các giá trị còn lại thường không đủ để loại trừ cơ chế phụ thuộc vào phần chưa thấy. Đây là nền tảng phương pháp cho ước lượng trong các nghiên cứu dịch tễ; không có nghĩa một chiến lược cụ thể là tốt nhất cho mọi mô hình dự báo động, và càng không chứng minh ích lợi lâm sàng.

— Vậy nếu nhìn mấy ô này thành một cụm, mình vẫn không thể gọi chúng MAR hay MNAR? — Minh hỏi.

— Không chỉ từ pattern — tôi nói. — Phải định nghĩa bài toán, biết điều gì được đo, điều gì không, và nói rõ giả định. Một matrix có thể giúp đặt câu hỏi, chứ không trả lời thay cho quá trình tạo dữ liệu.

Huy bổ sung rằng “known opportunity” trong worksheet cũng chưa phải một sự thật về clinical workflow. Trong một hệ thống được nghiên cứu, biết một phép đo có được chỉ định hay không có thể đòi hỏi order history, trạng thái hủy, thông tin về thu thập và thời điểm trả kết quả. Nhưng trước khi có quyền truy cập và tài liệu thích hợp, các bước ấy chỉ là những vị trí cần hỏi trong đường dữ liệu, không phải mô tả những gì PROMETHEUS đã ghi.

## Cơ hội đo và quá trình quan sát

Một dòng biến mất trong ma trận không chỉ có thể nói về giá trị của phép đo; đôi khi nó còn phản ánh việc phép đo có được thực hiện vào thời điểm ấy hay không. **Informative presence** nói tới việc có mặt hoặc không có bản ghi tại một thời điểm mang thông tin liên quan tới dự báo. **Informative observation** mở rộng câu hỏi sang thời điểm, tần suất hoặc cường độ quan sát lặp lại. Đây là khái niệm về observation process — quá trình sinh ra các lần thăm khám, chỉ định và đo — chứ không phải lời giải thích tự động cho một ô trống cụ thể.

Một chỉ báo rằng có phép đo không nhất thiết là tín hiệu sinh lý. Nó có thể đi cùng quy trình, quyền tiếp cận, chính sách đo, mức độ thường xuyên của các lần tiếp xúc hoặc những khác biệt giữa bối cảnh. Nếu một mô hình khai thác kiểu quan sát, mối liên hệ đó có thể giúp dự đoán trong tập đánh giá cụ thể nhưng thay đổi khi quy trình đo, nhóm người bệnh hay chính sách tại nơi khác khác đi. Pattern dự báo không tự chứng minh quan hệ nhân quả, không nói người bệnh “khỏe hơn” khi ít đo hơn, và không đủ để đề xuất chăm sóc.

— Nếu tần suất đo có thông tin, ta có thể đưa luôn số lần đo vào? — Minh hỏi.

— Có thể xem đó là một ứng viên để đánh giá, nếu định nghĩa và mục đích cho phép — tôi đáp. — Nhưng phải biết count tính trên cửa sổ nào, record nào được tính, availability ra sao, và nó ổn định đến đâu. Không được gán cho nó nghĩa sinh lý chỉ vì nó tương quan với nhãn.

Thời gian từ lần đo gần nhất cũng là một ứng viên biểu diễn observation process. Nếu \\(\\kern0pt x\_{ik}(s)\\) là giá trị feature \\(\\kern0pt k\\) của đối tượng \\(\\kern0pt i\\) ở thời điểm \\(\\kern0pt s\\), một định nghĩa có thể là

$$
\\Delta\_{ik}(t) =
t-\\max\\{s\\mid s\\le t,\\;x\_{ik}(s)\\text{ đã khả dụng tại }t\\}.
$$

\\(\\Delta\\) có đơn vị thời gian phải ghi rõ — phút, giờ hoặc ngày — và cutoff \\(\\kern0pt t\\) phải nhất quán với prediction task. Tập trong phép lấy cực đại chỉ gồm những giá trị đã sẵn sàng cho model tại hoặc trước cutoff; một quan sát xuất hiện trong bản xuất về sau không được kéo ngược vào. Phải đặt thêm lookback hoặc freshness rule nếu ý nghĩa feature cần giới hạn tuổi dữ liệu. Nếu không có một thời điểm hợp lệ trong tập, kết quả là undefined hoặc một trạng thái thiếu được giữ riêng, không âm thầm gán bằng 0. Một \\(\\Delta\\) nhỏ chỉ nói lần quan sát gần hơn theo định nghĩa đó; nó không khẳng định một chỉ số sinh lý đang tốt hay xấu.

Một heatmap gọn có thể biểu diễn ba trạng thái: có giá trị, vắng giá trị tại cơ hội đã biết, và chưa rõ. Nhưng nếu nó chỉ giữ `1`, `0`, `?`, ta có thể làm mất lý do khác nhau đằng sau cùng một ký hiệu. Với ma trận của Minh, tôi yêu cầu giữ cả cột status. `not_ordered` và `unknown` đều không tạo ra \\(\\kern0pt R=0\\), nhưng chúng không thể bị gộp vào cùng một trạng thái cơ hội. `ordered_not_completed` và `recorded_but_late` có thể cùng trở thành \\(\\kern0pt R=0\\) tại cutoff minh họa vì đã biết có cơ hội nhưng chưa có giá trị khả dụng; cột status vẫn phân biệt chúng. Một record bị lọc cần một trạng thái riêng nếu pipeline biết việc đó đã xảy ra.

## Tạo \\(\\kern0pt R(t)\\) mà không tự suy diễn điều chưa biết

Đặt \\(\\kern0pt R\_{ijk}(t)\\) cho đối tượng \\(\\kern0pt i\\), bin thời gian \\(\\kern0pt j\\), feature \\(\\kern0pt k\\), xét tại cutoff \\(\\kern0pt t\\). Trong cách biểu diễn synthetic của phần này:

$$
R\_{ijk}(t)=
\\begin{cases}
1, & \\text{giá trị được ghi nhận và khả dụng tại }t;\\\\
0, & \\text{đã biết có cơ hội hợp lệ nhưng chưa có giá trị khả dụng tại }t;\\\\
\\mathrm{null}, & \\text{không có cơ hội đã biết hoặc cơ hội/lý do chưa rõ.}
\\end{cases}
$$

`null` là giá trị của chỉ báo rút gọn khi status là `not_ordered` hoặc `unknown`; đó là hai trạng thái khác nhau và cột status phải giữ chúng riêng. Heatmap trực quan hóa `not_ordered` bằng `∅` và `unknown` bằng `?`, để người đọc không nhầm không có cơ hội đã biết với lý do chưa rõ. `recorded_but_late` được giữ là status riêng, dù nó cho \\(\\kern0pt R=0\\) ở cutoff trước khi giá trị tới. Nếu một giá trị bị lọc, việc gán chỉ báo phụ thuộc vào câu hỏi: liệu feature có khả dụng cho model sau bộ lọc hay không, và ta biết gì về cơ hội đo. Vì thế, status và availability không nên bị suy ra từ nhau bằng một phép recode chung.

Trong ví dụ, mỗi đối tượng có bốn bin và một signal tổng hợp. Bảng dưới đây biểu diễn chỉ báo availability \\(\\kern0pt R\\) và đồng thời giữ hai ký hiệu cho trạng thái gốc. Cả `∅` và `?` đều tương ứng với `null` trong \\(\\kern0pt R\\) rút gọn, nhưng lần lượt biểu thị `not_ordered` và `unknown`.

| Subject | bin-1 | bin-2 | bin-3 | bin-4 |
|---|---:|---:|---:|---:|
| `SYN-A` | `1` | `0` | `1` | `?` |
| `SYN-B` | `∅` | `1` | `0` | `1` |
| `SYN-C` | `1` | `?` | `0` | `1` |

Đây không phải mẫu người bệnh, và không có “bình thường”, “bất thường” hoặc mức độ nặng nào trong bảng. Bên dưới mỗi ký hiệu cần giữ status cụ thể: `ordered_not_completed`, `recorded_but_late`, `not_ordered`, `unknown` hoặc `available`. Các bin không gắn ngày giờ lâm sàng, nên ta không được suy ra một nhịp đo thật. Tương tự, `R=0` không có nghĩa giá trị số học bằng zero; nó chỉ là trạng thái “cơ hội biết được, nhưng không có giá trị khả dụng” theo định nghĩa minh họa.



## Bù dữ liệu: thay đổi ma trận, không khôi phục sự thật

Các phương pháp xử lý missingness thường được nói như thể ta chọn một thao tác để “sửa” các ô trống. Nhưng một thao tác chỉ tạo ra một biểu diễn mới theo giả định của nó; nó không tái tạo phép đo chưa ghi. Ta cần hỏi thao tác đó dùng thông tin nào, có sử dụng các giá trị sau cutoff không, có thay đổi mẫu phân tích không, và có che mất trạng thái gốc không.

**Complete-case hoặc deletion** bỏ hàng, cửa sổ hoặc record có giá trị thiếu theo một quy tắc. Điều đó làm thay đổi tập được phân tích. Tác động phụ thuộc vào thiết kế, missingness assumption và estimand; không thể gọi nó luôn sai hay luôn an toàn. Nếu thiếu có cấu trúc theo nhóm hoặc thời điểm, phần còn lại có thể khác đối tượng/cửa sổ mà ta định nghiên cứu.

**Mean imputation** điền một thống kê từ các giá trị quan sát được. Cách điền đơn lẻ không cho biết giá trị thật là bao nhiêu và có thể làm thay đổi phân phối, quan hệ giữa biến hoặc độ bất định. Nếu trung bình được tính từ cả một chuỗi gồm những bin sau cutoff, rồi dùng nó để điền bin trước cutoff, thì phép xử lý đang dùng thông tin tương lai. Ngay cả khi trung bình được tính chỉ từ training data, điều đó cũng chưa làm phương pháp phù hợp cho mọi tác vụ; nó chỉ tránh một loại dùng lẫn tập.

**Forward fill** chép lần quan sát trước đó sang khoảng trống sau. Với dự báo tại cutoff, chỉ có thể dùng giá trị đã khả dụng trước đó, và phải định nghĩa giới hạn độ cũ: có thể là tối đa một số bin hoặc thời lượng cụ thể. Không có giới hạn, giá trị cũ có thể bị giữ quá lâu dù quá trình đo đã thay đổi. Chép lại không tạo ra lần đo mới; nó giữ một giá trị với quy tắc khác. Các ô `unknown` hay `not_ordered` không nên được lấp chỉ vì có ô bên cạnh mang số.

**Interpolation** ước tính giá trị giữa hai đầu mút. Nội suy tuyến tính giữa \\(\\kern0pt x\_a\\) tại \\(\\kern0pt t\_a\\) và \\(\\kern0pt x\_b\\) tại \\(\\kern0pt t\_b\\), với \\(\\kern0pt t\_a<t<t\_b\\), dùng:

$$
\\widehat{x}(t)=x\_a+\\frac{x\_b-x\_a}{t\_b-t\_a}(t-t\_a).
$$

Nếu \\(\\kern0pt t\_b\\) nằm sau prediction cutoff, đầu mút tương lai chưa sẵn sàng tại thời điểm dự báo. Nội suy hai phía khi đó không phải feature online hợp lệ ở cutoff cũ, dù nó có thể được tính trong một xử lý hồi cứu. Một nội suy nhân quả chỉ dùng điểm trước cutoff là một quy tắc khác và cần định nghĩa riêng; không được gọi hai cách là tương đương.

**Missingness indicator** giữ một bit hoặc trạng thái mô tả sự hiện diện/khả dụng. **Elapsed-time feature** biểu diễn thời gian kể từ lần quan sát cuối cùng. Cả hai có thể mang thông tin về observation process, nhưng ý nghĩa, cutoff, lookback và cách tính phải ghi rõ. Nếu cách đo đổi theo chính sách, thay đổi trang thiết bị, quy trình hoặc bối cảnh, quan hệ dự báo học được từ indicator cũng có thể đổi. Phân tích và xác thực cần đặt trong đúng intended use; một cột thiếu không tự biến thành lý do lâm sàng.

Không có phương pháp imputation nào được chọn cho chúng tôi chỉ bằng việc thấy một ma trận thưa. Lựa chọn phụ thuộc mục tiêu, dữ liệu sẵn có, thời điểm, giả định và protocol kiểm tra. Các phương pháp có thể được so sánh về sau trên dữ liệu được phép và định nghĩa outcome phù hợp; cho tới lúc đó, đây là các lựa chọn thiết kế, không phải khuyến nghị chăm sóc hay kết quả của PROMETHEUS.

## Một cách đưa trạng thái vào mô hình chuỗi

GRU-D là một kiến trúc cho chuỗi đa biến có dữ liệu thiếu. Ngoài mask cho biết biến nào được quan sát và khoảng thời gian từ lần quan sát trước, mô hình còn dùng cơ chế suy giảm đã học. Khi giá trị hiện tại vắng mặt, đầu vào được kéo dần từ giá trị quan sát gần nhất về trung bình thực nghiệm riêng của biến; trạng thái ẩn cũng được suy giảm theo khoảng thời gian. Đây là cách tổ chức đầu vào và trạng thái của mô hình, không phải cách khôi phục giá trị thật. Kết quả của bài báo chỉ thuộc các tập dữ liệu và tác vụ họ đánh giá, không chứng minh ích lợi lâm sàng hay khả năng chuyển sang nơi có quy trình đo khác.

Phân biệt này hữu ích vì “bù giá trị” và “mô tả quá trình quan sát” là hai việc. Một mask có thể nói model thấy hay không thấy một value; \\(\\Delta\\) có thể ghi thời gian từ lần quan sát khả dụng trước; phần điền có thể cung cấp một số đầu vào cho kiến trúc. Nếu ta gộp tất cả thành một số, khó biết model đang phản ứng với tín hiệu đo, tuổi giá trị hay lịch sử quan sát. Kể cả khi indicator cải thiện dự đoán trong một đánh giá cụ thể, điều đó không cho phép kết luận rằng tần suất đo gây ra outcome hoặc rằng có thể thay đổi quy trình đo để thay đổi nguy cơ.

## Giữ trạng thái trong bản thiết kế

Trong buổi họp tháng Mười của câu chuyện, chúng tôi dùng matrix để phân biệt status và bàn về các giả thuyết, nhưng chưa chạy demo hay tính kết quả thực nghiệm. Tôi đề nghị Minh giữ các status như một phần của ví dụ thiết kế. Lan nhắc rằng `not_ordered` không thể được diễn giải như một quyết định có chủ ý nếu ta chưa biết workflow; Huy thêm “filtered” vào danh sách cần truy nguồn nếu nguồn ghi nhận được trạng thái đó. Chúng tôi thống nhất rằng trước khi một indicator được xem là feature, cần định nghĩa cutoff, cơ hội đo, nguồn, phiên bản và ý nghĩa dự định.

## Quyết định còn giới hạn của nhóm

Chúng tôi rời cuộc họp với một thay đổi trong cách ghi dữ liệu, không phải một kết luận về người bệnh. Trong bản feature contract còn đang soạn, value, trạng thái cơ hội/quan sát, và thời điểm khả dụng/provenance sẽ là các trường riêng. Nếu một cell chưa rõ có cơ hội đo hay không, status sẽ là unknown. Nếu có giá trị nhưng đến sau cutoff, ta sẽ không đưa nó vào trạng thái trước đó. Nếu bản trích xuất đã lọc record, nhóm phải biết điều đó thay vì diễn giải nó thành “không đo”.

PC001 vẫn là đề xuất nghiên cứu chưa được kiểm tra với dataset hay clinical reviewer. Không có outcome, cohort, policy đo hay local schema nào được xác nhận. Ma trận của Minh chỉ minh họa các trạng thái do chúng tôi đặt ra; với dữ liệu thực, vẫn cần xác minh nguồn có lưu lịch sử chỉ định và các lần sửa kết quả hay không. Vì vậy, không có cơ sở để kết luận rằng một giá trị vắng mặt vì bệnh nhân ổn, vì nhân viên không đo, do pipeline làm mất, hay vì một đặc điểm sinh lý nào khác. Nguyên nhân gốc của các cảnh báo muộn cũng chưa được giải quyết.

Lan gấp worksheet.

— Trước khi so sánh hai mô hình, mình phải nói rõ mình đang dự báo biến cố nào, cho ai, ở thời điểm nào.

Đó là bước tiếp theo. Một cohort và outcome được định nghĩa sẽ cho biết cơ hội đo nào có ý nghĩa đối với nghiên cứu và cửa sổ nào đang được xét; chúng vẫn không cho phép biến ô trống thành chẩn đoán. Minh lưu matrix như ví dụ biểu diễn, Huy giữ danh sách mapping cần xác minh, còn tôi ghi rằng missingness methods sẽ được so sánh chỉ sau khi intended use và prediction contract được làm rõ.

Trên màn hình còn các ký hiệu `1`, `0`, `∅` và `?`. Giờ chúng tôi biết vì sao mỗi ký hiệu cần một definition, status gốc và nguồn. Chúng tôi chưa biết tại sao các phép đo bị thiếu trong một hệ thống cụ thể — và sẽ không giả vờ rằng heatmap có thể trả lời thay.

## Tài liệu tham khảo và đọc thêm

- Rubin, Inference and missing data (1976). https://doi.org/10.1093/biomet/63.3.581
- Seaman và cộng sự, What Is Meant by Missing at Random? (2013). https://doi.org/10.1214/13-STS415
- Sisk và cộng sự, Informative presence and observation in routine health data (2020). https://doi.org/10.1093/jamia/ocaa242
- Che và cộng sự, Recurrent Neural Networks for Multivariate Time Series with Missing Values (2018). https://doi.org/10.1038/s41598-018-24271-9
