---
title: "Chương 3: Mẫu lỗi hay ảnh lỗi?"
datePublished: 2026-12-11T14:17:08.745Z
cuid: cmxj2l40v000102org7clbntf
slug: ch-ng-3-m-u-l-i-hay-nh-l-i

---

## Ba tấm thẻ không cùng một câu hỏi

Sáng thứ Hai, 02-02-2026, Minh đặt lên bàn ba tấm thẻ giấy. Mỗi thẻ ứng với một ca hư cấu trong gói review cậu tự chọn.

“Em không gọi đây là ba false negative nữa,” Minh nói. “Em gọi chúng là ba ca đang bị ai đó gọi là bỏ sót.”

Thẻ thứ nhất, mã `F-07`, có một đường dẫn export và ghi chú của người vận hành: *“máy báo đạt, nhưng tôi thấy có vết.”* Không có score, request ID hay run của model. Thẻ thứ hai, `F-12`, có trường nhãn `pass` trong bản export, bên cạnh một ghi chú tay: *“vệt đổi màu, chưa rõ có tính lỗi không.”* Không có phiên bản taxonomy hay tên người gán. Thẻ thứ ba, `F-19`, chỉ có một ảnh crop nhỏ được đánh dấu `defect`; không có toàn ảnh, cũng không có prediction.

Tôi hỏi cùng một câu cho cả ba: “Ca này đang được đo ở cấp nào?”

Minh lắc đầu. Với `F-07`, người vận hành có thể đang phản ánh một vết trên sản phẩm; với `F-12`, vấn đề có thể là định nghĩa ranh giới của lỗi; với `F-19`, crop có thể đã lấy mất ngữ cảnh. Ba tình huống trông giống nhau khi bị gọi là “bỏ sót”, nhưng chưa chắc cùng một loại sự kiện.

Chúng tôi lập một hồ sơ cho từng ca, với các cột tách biệt: **nguồn ảnh**, **báo cáo vận hành**, **raw label**, **reference label sau review**, **prediction/run**, **đơn vị tác vụ**, **taxonomy version**, **người review**, và **điều còn chưa biết**. Chỉ riêng việc tách các cột đã làm chữ “false negative” chậm lại.

## Nhãn là một bản ghi, không phải vật lý

Trong một hệ thống học có giám sát, nhãn là một bản ghi được tạo theo hướng dẫn, mục tiêu và một thời điểm. Nó không phải bản sao trực tiếp của sự vật. Có ít nhất ba lớp cần phân biệt:

1. **Hiện tượng ngoài đời:** vết xước, vết lõm, đổi màu hoặc một điều kiện bề mặt nào đó.
2. **Quan sát trong một view:** điều có thể thấy từ camera, ánh sáng, tiêu cự, crop và độ phân giải của lần chụp ấy.
3. **Bản ghi nhãn:** quyết định được mã hóa bởi người hoặc quy trình, theo taxonomy và policy cụ thể.

Một bản ghi nhãn có thể sai, mơ hồ hoặc đúng theo guideline nhưng không phản ánh đúng hiện tượng. Vì vậy, cần giữ **raw annotation**—điều người gán đã ghi—tách khỏi **reference label** được dùng để đánh giá sau khi có adjudication. Nếu hai thứ bị trộn, ta không biết mình đang tranh luận về hiện tượng, về guideline hay về một lần sửa nhãn.

Tài liệu về datasheet dữ liệu nhấn mạnh việc mô tả ý nghĩa nhãn, thông tin thiếu, lỗi/nhiễu và quy trình labeling. Đó là checklist tài liệu hóa, không phải một taxonomy chuẩn cho mọi bài toán.

Với bài toán bề mặt, một taxonomy thực dụng phải trả lời trước:

- Hệ thống cần quyết định **đạt/không đạt**, một **họ lỗi**, **mức độ**, **vị trí**, hay **mask**?
- Một ảnh có thể có nhiều lỗi không, và nhãn là single-label hay multi-label?
- `uncertain`, `ignore`, `out-of-scope` và `unusable` có phải là trạng thái hợp lệ không?
- Tiêu chí thị giác nào phân biệt các lớp, và tiêu chí nào thuộc hậu quả nghiệp vụ?

Không có câu trả lời phổ quát. Một taxonomy có thể phù hợp cho kiểm tra phân loại nhưng không đủ cho segmentation. Nếu người vận hành cần khoanh vùng còn model chỉ trả một score toàn ảnh, việc sửa nhãn theo hướng “đạt/không đạt” có thể che mất yêu cầu thực tế.

### Dựng taxonomy mà không ép mọi thứ vào một nhãn

Từ *taxonomy* nghe có vẻ như một danh sách tên, nhưng danh sách chỉ hữu ích khi mỗi nhãn dẫn tới một quyết định nhất quán. Với một bộ kiểm tra minh họa, ta có thể cần phân biệt họ dấu hiệu, subtype, mức độ nghiêm trọng và hành động vận hành. Những trục ấy không nhất thiết loại trừ nhau: một ảnh có thể chứa hai dấu hiệu, trong khi mức độ và quyết định loại bỏ là các thuộc tính khác. Ép tất cả vào một lớp duy nhất sẽ làm mất thông tin; dùng multi-label lại đòi hỏi quy tắc rõ cho từng nhãn và cách đánh giá từng nhãn. Đây là lựa chọn thiết kế phụ thuộc nhiệm vụ, không phải taxonomy chuẩn được một bài báo áp đặt cho mọi dây chuyền.

Một bản nháp hữu ích giữ riêng các trạng thái `positive`, `negative`, `uncertain`, `ignore`, `out-of-scope` và `ungradable` nếu quy trình thật cần chúng. `uncertain` nói rằng người gán chưa thể quyết định theo bằng chứng hiện có; `ignore` thường là chỉ thị xử lý trong một quy trình huấn luyện/đánh giá; `out-of-scope` nói mẫu nằm ngoài phạm vi định nghĩa. Chúng không thể bị gộp thành negative mà không đổi ý nghĩa của mẫu số. Datasheet dữ liệu khuyến nghị ghi ý nghĩa nhãn, phần thiếu, lỗi/nhiễu và cách labeling; nghiên cứu về nhãn mơ hồ cho thấy hướng dẫn không chính xác, diễn giải chủ quan hoặc chất lượng ảnh có thể góp phần tạo bất đồng. Các nguồn này gợi câu hỏi cần ghi, chứ không xác nhận taxonomy cho dự án của chúng tôi.

Cũng phải giữ phiên bản. Nếu `hairline` ở phiên bản đầu được gộp vào `surface-mark` ở phiên bản sau, phép đổi có thể là nhiều-một; raw label cũ cần được bảo toàn cùng quy tắc ánh xạ. Nếu một nhãn mới tách từ nhãn cũ, không thể suy ra subtype chỉ từ nhãn tổng. Khi mục tiêu nghiệp vụ là hành động đạt/không đạt, taxonomy thị giác chi tiết có thể là phương tiện giải thích; khi mục tiêu cần vị trí, một nhãn cấp ảnh không thay được tọa độ, hộp hay mask.

### Quay lại ba thẻ

Với `F-07`, báo cáo của người vận hành là một **manh mối vận hành**, chưa phải reference label. Nó cho biết có người kỳ vọng một kết quả khác, nhưng không cho biết positive unit, lỗi thuộc lớp nào hoặc model đã nhận ảnh nào.

`F-12` buộc chúng tôi viết taxonomy trước khi tranh luận đúng/sai. “Vệt đổi màu” có thể là lỗi, có thể là biến thiên bề mặt được chấp nhận, hoặc có thể là ảnh không đủ rõ. Nếu guideline không có quy tắc cho vùng biên này, hai người nhìn cùng ảnh vẫn có thể gán hai nhãn khác nhau mà không ai vi phạm quy trình.

`F-19` cho thấy một lỗi khác: ảnh crop có thể đủ để minh họa nhưng không đủ để tái tạo quyết định. Nếu không có toàn ảnh, metadata nguồn và prediction đi kèm, ta không biết crop có phải input model đã nhận hay chỉ là ảnh người review dùng để ghi chú.

## Đồng thuận không đồng nghĩa chân lý

Khi có nhiều người gán nhãn, một câu hỏi tự nhiên là họ đồng ý bao nhiêu. Với hai reviewer và nhãn rời rạc, **raw observed agreement** đơn giản là tỷ lệ mục có cùng nhãn:

$$
p_o = \frac{\text{số mục hai người gán giống nhau}}{\text{tổng số mục}}.
$$

Nếu hai người cùng gán 5 trong 6 mục, `p_o = 5/6`. Đó là một mô tả hữu ích nhưng chưa cho biết đồng thuận có vượt mức ngẫu nhiên hay không. Các hệ số hiệu chỉnh cơ hội như Cohen’s kappa hay alpha có giả định riêng; lựa chọn hệ số phụ thuộc đơn vị annotation, số lớp, cách chọn mẫu và thiết kế reviewer. Một survey về inter-coder agreement nhấn mạnh rằng agreement coefficient không tự chứng minh validity: nhãn có thể đồng thuận cao vì mọi người cùng hiểu sai guideline, hoặc cùng gặp một view thiếu thông tin.

Một phép tính toy đã chạy trong artifact của chương minh họa phần số học. Với sáu nhãn tổng hợp, ma trận nhầm lẫn có `TP=2`, `FN=1`, `FP=1`, `TN=2`; recall là `2/3`; hai mảng reviewer tổng hợp đồng ý `5/6`. Đây là kết quả thực của lần chạy cục bộ trên các mảng giả định được hard-code, nhưng không phải kết quả annotation dự án, benchmark hay đầu ra model. Sáu phần tử chỉ đủ để kiểm tra phép cộng và cách xếp ô.

Để review có ý nghĩa, nên ghi trước:

- đơn vị annotation là ảnh, instance, vùng hay pixel;
- reviewer có thấy prediction không, có thấy nhãn của nhau không;
- guideline/taxonomy version nào được dùng;
- ai adjudicate khi bất đồng;
- các trường `uncertain/ignore` được xử lý thế nào.

Nếu reviewer thấy kết quả model trước khi gán nhãn, họ có thể bị neo vào prediction. Nếu họ thảo luận trước khi ghi nhãn độc lập, “đồng thuận” có thể là đồng thuận sau ảnh hưởng xã hội, không phải hai quan sát độc lập. Cả hai thiết kế đều có thể dùng, nhưng phải được nêu và không được gọi là cùng một loại bằng chứng.

## False negative là một kết luận có điều kiện

Trong binary classification, nếu positive class đã được chọn, ta có thể viết ma trận nhầm lẫn với hàng là reference label và cột là prediction. Với quy ước của scikit-learn 1.6.1, hàng `i` là lớp thật `i`, cột `j` là lớp dự đoán `j`. Khi đó:

$$
\text{recall} = \frac{TP}{TP+FN}.
$$

Một false negative là một đơn vị reference-positive nhưng quyết định của model là negative theo threshold/rule đã định. Nếu chưa biết positive class, threshold, prediction rule hoặc reference label, chưa thể tính FN một cách trung thực.

Cùng từ “bỏ sót” thay đổi nghĩa theo đơn vị đánh giá. Với **classification cấp ảnh**, mỗi ảnh có reference dương/âm đã được xác lập; FN là ảnh reference-positive mà quy tắc dự đoán đã khóa cho kết quả âm. Với nhiều lớp, phải nói rõ lớp nào đang được xem là positive theo cách one-vs-rest; với multi-label, từng nhãn có thể có quyết định riêng. Nếu hệ thống trả về box, mask hoặc một cấu trúc dự đoán khác thay vì một quyết định cấp ảnh, nhóm phải đăng ký một protocol riêng cho đơn vị, quy tắc ghép và cách tính; không được lấy công thức binary cấp ảnh áp vào output đó theo thói quen. Tài liệu API có thể phân biệt các dạng output, nhưng không tự chọn protocol đánh giá cho dự án.

Confusion matrix là phép đếm sau khi đã khóa các điều kiện ấy. Với nhãn hàng theo reference `[0,1]` và cột theo prediction `[0,1]`, ma trận tổng quát là `[[TN, FP], [FN, TP]]`: ô hàng reference-positive/cột predicted-negative là FN. Cách bố trí hàng thật, cột dự đoán là quy ước được tài liệu scikit-learn 1.6.1 nêu; khi đổi thứ tự lớp hoặc thư viện, cần đọc nhãn trục thay vì đoán theo vị trí. Recall của lớp dương là `TP/(TP+FN)`. Nó chỉ có nghĩa khi positive class, reference policy, đơn vị, tập được tính và quy tắc ra quyết định đều rõ.

Các đơn vị và protocol đánh giá khác nhau tạo ra những mẫu số khác nhau, nên không được hoán đổi các con số giữa chúng. `uncertain`, `ignore`, out-of-scope và trường hợp không đủ provenance phải có chính sách đưa vào/loại khỏi phép đếm từ trước. Nếu quyết định dựa score, threshold phải cố định cho phép đánh giá đã định; nếu nhìn các ca tranh chấp rồi chọn threshold tốt nhất cho chính chúng, phép đo bị điều chỉnh theo tập đã xem.

Ba thẻ của Minh vì vậy chưa đủ điều kiện để trở thành ba FN:

- `F-07` thiếu prediction/run và reference label;
- `F-12` thiếu quy tắc taxonomy cho vùng biên;
- `F-19` thiếu toàn ảnh, provenance và prediction.

Chúng vẫn hữu ích. Chúng chỉ ra rằng câu hỏi “model có bỏ sót không?” phải được tách thành “theo đơn vị nào, với reference nào, dưới quyết định nào, trên cùng một ca nào?”

## Review mẫu không thay thế đánh giá tập

Minh đã chọn ba ca vì chúng gây tranh luận. Cách chọn ấy hợp lý để tìm lỗ hổng taxonomy và provenance, nhưng không đại diện cho toàn bộ ảnh trong validation hay vận hành. Ba ca không có mẫu số population, không có sampling frame và có thể gồm các trường hợp gần nhau. Vì thế, chúng không cho phép ước lượng false-negative rate, prevalence hay recall.

Một review cấp mẫu có thể trả lời:

- Ca này có đủ provenance để kiểm tra không?
- Nhãn đang dùng có rule rõ không?
- Hai reviewer có bất đồng ở đâu và vì sao?
- Nếu có prediction, quyết định âm đến từ score, threshold hay postprocessing?
- Cần thêm view, adjudication hay dữ liệu mới?

Nó không thể trả lời một mình: “Model hiện tại tốt đến đâu?” Muốn trả lời câu sau, cần population, đơn vị lấy mẫu, split và protocol đánh giá. Đó là lý do câu hỏi tiếp theo không phải “chọn CNN hay Swin”, mà là “các ca này thuộc những nhóm nguồn nào và được chia vào split ra sao?”

## Linh đặt câu hỏi về đơn vị

Buổi chiều, Minh gửi Linh bản nháp taxonomy và ba hồ sơ. Linh đọc một lúc rồi hỏi:

“Đơn vị quan sát của từng ảnh là gì? Chúng đến từ cùng một vật thể, cùng một lô hay cùng một phiên chụp không? Và chúng nằm ở split nào?”

Không ai trả lời ngay được. Đó không phải một câu hỏi thống kê trang trí. Chúng tôi chưa có bằng chứng leakage, cũng chưa biết các ảnh có liên hệ nguồn với nhau hay không. Câu hỏi của Linh chỉ mở một audit về **đơn vị nguồn** và split provenance trước khi nhóm diễn giải metric.

Trước khi kết thúc, chúng tôi chốt ba việc:

1. Không gọi ca nào là false negative nếu thiếu reference label, đơn vị, prediction/run hoặc decision rule.
2. Giữ raw label, reference label, báo cáo vận hành và prediction trong các cột riêng.
3. Chuyển sang audit source unit và split provenance trước khi dùng bất kỳ metric tổng hợp nào.

Quyết định chưa đổi kiến trúc vẫn giữ nguyên. Chúng tôi chưa biết model có bỏ sót thật hay không, chưa biết taxonomy có ổn định hay không, và chưa biết split có vấn đề hay không. Nhưng chữ “bỏ sót” đã được thay bằng một bộ câu hỏi kiểm tra được.
