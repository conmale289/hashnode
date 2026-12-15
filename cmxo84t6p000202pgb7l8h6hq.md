---
title: "Chương 29: Khi Neural Network học về thời điểm xảy ra biến cố"
datePublished: 2026-12-15T04:51:16.785Z
cuid: cmxo84t6p000202pgb7l8h6hq
slug: predictive-healthcare-ch029
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Khi quan hệ giữa đặc trưng và nguy cơ không còn là đường thẳng

Trong buổi cuối tháng 10 năm 2026, Minh quay lại câu hỏi từ lần trước. Nhóm đã dùng mô hình Cox để xem ai còn trong tập nguy cơ tại mỗi thời điểm có biến cố. Minh muốn biết chuyện gì xảy ra khi quan hệ giữa đặc trưng và nguy cơ trở nên phi tuyến, thay đổi theo thời gian, hoặc khi chính giá trị đặc trưng thay đổi trong quá trình theo dõi.

Linh đặt điều kiện trước khi chúng tôi đổi mô hình. “Nếu muốn so sánh hai cách trả lời cùng một câu hỏi, ta phải giữ định nghĩa biến cố, cách ghi kiểm duyệt và biến cố cạnh tranh, cùng chân trời dự báo.”

Hôm nay chúng tôi thử nới lớp hàm, rồi xem đầu ra và cách đánh giá thay đổi thế nào. PROMETHEUS là dự án hư cấu, chưa chọn tập dữ liệu hay huấn luyện trên dữ liệu thật. Nhóm chưa chọn kiến trúc, đặc trưng, chân trời, ngưỡng hay hành động cho dự án.

Tôi đặt ra bốn chủ thể U, V, W, Z để tính tay. Mỗi người có thời gian quan sát `y`, cờ biến cố `δ` và điểm nguy cơ `f̂`. Ở đây `δ=1` là biến cố được quan sát, `δ=0` nghĩa là theo dõi dừng trước khi quan sát được biến cố, còn gọi là kiểm duyệt. Điểm càng cao được quy ước là nguy cơ càng cao. Các thời gian và điểm đều khác nhau, đơn vị thời gian tùy ý.

| Chủ thể | `y` | `δ` | `f̂` quy ước | Tổng khối lượng 3 bin | Dư sau bin 3 |
|---|---:|---:|---:|---:|---:|
| U | 2 | 1 | 9/10 | 7/10 | 3/10 |
| V | 3 | 0 | 7/10 | 3/5 | 2/5 |
| W | 5 | 1 | 2/5 | 7/10 | 3/10 |
| Z | 6 | 1 | 4/5 | 3/5 | 2/5 |

Hai cột cuối tóm tắt một bảng xác suất khác, chia theo hai nguyên nhân và ba khoảng thời gian, hay ba bin. Tôi sẽ mở từng ô ở phần sau. Cặp `(y, δ)` dùng để đánh giá một loại biến cố, còn bảng xác suất minh họa hai nguyên nhân cạnh tranh giả định. Điểm, xác suất và trọng số đều được gán để học cách tính, không phải đầu ra của một mạng đã học.

Thời gian của W và Z vượt quá ba bin vẫn hợp lệ. Bảng xác suất chỉ dự báo trong ba bin. Chỉ số C dùng toàn bộ thời gian quan sát, còn Brier được tính tại `t=2`, nằm trong chân trời.

## Đưa mạng nơron vào mô hình Cox

“Thay phần tuyến tính bằng mạng được không?” Minh hỏi. Cậu viết lại mô hình buổi trước, `h(t|x) = h0(t)exp(x'β)`. Ở đây `x` là hồ sơ đặc trưng, `β` là các hệ số và `h0(t)` là hazard nền chung tại thời điểm `t`. Hazard là mức biến cố tức thời với điều kiện người đó còn trong tập nguy cơ.

Đó là trực giác của [DeepSurv](https://doi.org/10.1186/s12874-018-0482-1), một mạng nơron trong mô hình Cox với giả định hazard tỉ lệ. Trong cách viết dưới đây, `λ` cũng chỉ hazard, còn `hθ(x)` là điểm do mạng với tham số `θ` tạo ra.

`λ(t|x) = λ0(t)·exp(hθ(x))`

Điểm này có thể phụ thuộc phi tuyến vào hồ sơ. Để học tham số, mất mát vẫn dựa trên partial likelihood của Cox. Khi các thời điểm biến cố không hòa nhau như trong ví dụ của chúng tôi, negative log partial likelihood là

`l(θ) := − Σ_{i: Ei=1} ( hθ(xi) − log Σ_{j∈ℜ(Ti)} exp(hθ(xj)) )`

`Ti` là thời gian quan sát của người `i`, `Ei=1` đánh dấu biến cố được quan sát, còn `ℜ(Ti)` là tập người vẫn có nguy cơ ngay trước thời điểm đó. Mỗi biến cố đóng góp một số hạng. Baseline chung triệt tiêu trong tỉ số như ở buổi trước, và mạng không tự thay đổi quy tắc lập tập nguy cơ.

Minh hỏi liệu mạng có cho tỉ số hazard thay đổi theo thời gian. Với hai hồ sơ cố định, phép chia cho thấy

`λ(t|x1)/λ(t|x2) = exp(hθ(x1) − hθ(x2))`

Vế phải không có `t`. Quan hệ giữa điểm và đặc trưng có thể cong, nhưng tỉ số hazard giữa hai hồ sơ cố định vẫn không đổi theo thời gian. Đó là giới hạn của dạng tỉ lệ này. Nếu giả định ấy không phù hợp, làm mạng sâu thêm không tự giải quyết được.

Cột `f̂` trong bảng chỉ gồm những điểm được gán có hình thức giống đầu ra một nút. Chúng tôi chưa tối ưu `θ` và chưa chọn kiến trúc.

## Một bảng xác suất theo thời gian và nguyên nhân

Minh đề xuất cách khác. “Thay vì một điểm, tại sao không cho mỗi người một bảng xác suất biến cố ở từng khoảng?”

Ý tưởng ấy thay đổi hình dạng đầu ra. [DeepHit](https://doi.org/10.1609/aaai.v32i1.11842) học trực tiếp phân phối thời gian biến cố và hỗ trợ các nguyên nhân cạnh tranh. Trong ví dụ giảng dạy này, tôi dùng softmax chung để chia khối lượng cho các ô nguyên nhân và bin. Đây là quy ước tính tay của ví dụ, không phải mô tả đã xác minh về cách DeepHit xử lý kiểm duyệt.

Phần dư là `S(3)`, không phải xác suất kiểm duyệt. Việc V dừng quan sát được ghi riêng bằng `δ=0`.

| Chủ thể–nguyên nhân | Bin 1 `(0,1]` | Bin 2 `(1,2]` | Bin 3 `(2,3]` | Tổng nguyên nhân |
|---|---:|---:|---:|---:|
| U, k=1 | 1/10 | 2/10 | 1/10 | 2/5 |
| U, k=2 | 0 | 1/10 | 2/10 | 3/10 |
| V, k=1 | 1/10 | 1/10 | 1/10 | 3/10 |
| V, k=2 | 1/10 | 1/10 | 1/10 | 3/10 |
| W, k=1 | 0 | 1/10 | 1/10 | 1/5 |
| W, k=2 | 1/10 | 2/10 | 2/10 | 1/2 |
| Z, k=1 | 0 | 0 | 1/10 | 1/10 |
| Z, k=2 | 2/10 | 2/10 | 1/10 | 1/2 |

Mỗi ô là xác suất vô điều kiện, tính từ đầu chân trời, cho một nguyên nhân và một bin. Bốn người có cách phân bổ khác nhau, nhưng đều có tổng khối lượng tới hết bin 2 bằng `2/5`. Do đó `S(2) = 3/5` cho cả bốn. Chúng tôi chọn như vậy để thấy rõ phép tính Brier phía sau.

Một điểm kiểu DeepSurv tự nó cho thứ tự, chưa cho xác suất tại một chân trời. Muốn có xác suất theo thời gian cần thêm bước, chẳng hạn dùng hazard nền. Buổi này chúng tôi không làm bước chuyển đó.

## Đọc CIF và hazard từ cùng một bảng

Linh đọc bảng U thành tiếng. Với nguyên nhân 1, xác suất tích lũy lần lượt là `1/10`, `1/10 + 2/10 = 3/10` và `3/10 + 1/10 = 2/5`. Với nguyên nhân 2, các mức tương ứng là `0`, `0 + 1/10 = 1/10` và `1/10 + 2/10 = 3/10`. Tổng sáu ô là `7/10`, còn `3/10` chưa rơi vào nguyên nhân nào trong ba bin.

Hàm tỉ lệ tích lũy, hay CIF, cộng khối lượng của một nguyên nhân đến hết bin đang xét. Với `yk,s(x)` là khối lượng của nguyên nhân `k` ở bin `s` cho hồ sơ `x`, ta có

`F̂k(t|x) = Σ_{s≤t} yk,s(x)`

Xác suất chưa có biến cố nào là `S(t) = 1 − F̂1(t) − F̂2(t)`. Với U, ba mức lần lượt là `1 − 1/10 − 0 = 9/10`, `1 − 3/10 − 1/10 = 3/5` và `1 − 2/5 − 3/10 = 3/10`. Giá trị cuối khớp cột dư, và mỗi bin đều thỏa `F̂1 + F̂2 + S = 1`. Cộng tương tự cho những người còn lại, chúng tôi có bảng sau.

| Chủ thể | `F̂1(1), F̂1(2), F̂1(3)` | `F̂2(1), F̂2(2), F̂2(3)` | `S(1), S(2), S(3)` |
|---|---|---|---|
| U | 1/10, 3/10, 2/5 | 0, 1/10, 3/10 | 9/10, 3/5, 3/10 |
| V | 1/10, 1/5, 3/10 | 1/10, 1/5, 3/10 | 4/5, 3/5, 2/5 |
| W | 0, 1/10, 1/5 | 1/10, 3/10, 1/2 | 9/10, 3/5, 3/10 |
| Z | 0, 0, 1/10 | 1/5, 2/5, 1/2 | 4/5, 3/5, 2/5 |

“Mẫu số của hazard là gì?” Linh hỏi. Khối lượng ở bảng trên tính từ đầu chân trời. Hazard rời rạc của nguyên nhân `k` trong bin `s` chỉ xét những người chưa có biến cố trước bin đó.

`hk(s|x) = yk,s(x) / S(s−1|x)`, với `S(0|x) = 1` và `S(s−1|x) > 0`. Nếu xác suất chưa biến cố đã bằng 0, hazard ở bin sau không xác định bằng phép chia này.

Với U, mẫu số lần lượt là `1`, `9/10` và `3/5`. Phép chia cho `h1 = (1/10, 2/9, 1/6)` và `h2 = (0, 1/9, 1/3)`. Tổng hazard của mỗi bin lần lượt là `1/10`, `1/3` và `1/2`.

| Bin | `h1(s)` của U | `h2(s)` của U | Tổng |
|---:|---:|---:|---:|
| 1 | `(1/10)/1 = 1/10` | `0/1 = 0` | 1/10 |
| 2 | `(2/10)/(9/10) = 2/9` | `(1/10)/(9/10) = 1/9` | 1/3 |
| 3 | `(1/10)/(3/5) = 1/6` | `(2/10)/(3/5) = 1/3` | 1/2 |

Dựng ngược được các giá trị `S(1)=9/10`, `S(2)=(9/10)(2/3)=3/5` và `S(3)=(3/5)(1/2)=3/10`. Các kết quả khớp với cách cộng từ CIF. Linh chỉ vào `2/9`. Khối lượng `2/10` và hazard `2/9` cùng nói về nguyên nhân 1 tại bin 2 của U, nhưng có mẫu số khác nhau.

Minh hỏi cách học từ dạng bảng. Trong bài báo, DeepHit ghép hai hạng mất mát: hạng hợp lý chung cho thời điểm và nguyên nhân biến cố, cùng hạng xếp hạng dựa trên CIF theo từng nguyên nhân. Hạng đầu xử lý kiểm duyệt bằng cách chấm khối lượng của biến cố đã quan sát; với người bị kiểm duyệt, nó dùng xác suất chưa có biến cố nào tới thời điểm dừng. Hạng sau so nguy cơ CIF của cùng một nguyên nhân ở các cặp mà thứ tự có thể so sánh được. Dạng tổng quát được viết là `LTotal = L1 + L2`; trọng số giữa các nguyên nhân trong `L2` điều chỉnh mức ưu tiên cho từng nguyên nhân. Đây là mô tả mất mát trong bài báo, không phải lựa chọn hay phép tối ưu chúng tôi thực hiện trong ví dụ.

## Chỉ số C đếm những cặp nào?

Tôi quay lại `f̂` và `(y, δ)`. Điểm có xếp đúng thứ tự thời gian không? Minh liệt kê đủ sáu cặp và tuyên bố “Sáu cặp so sánh được, đúng thứ tự bốn, C = 4/6 = 2/3.”

Linh đọc định nghĩa trước kết quả. Cặp **so sánh được** khi chủ thể có thời gian thấp hơn đã có biến cố, tức `yj > yi ∧ δi = 1`. Cặp so sánh được là **concordant**, hay đúng thứ tự, khi chủ thể đó được điểm cao hơn, tức `f̂i > f̂j ∧ yj > yi`. C là tỉ số concordant trên so sánh được. Các thời gian và điểm đều phân biệt. Trường hợp hòa cần quy tắc riêng, không được xét ở đây.

| Cặp | Thấp hơn | So sánh được? | Phán quyết |
|---|---|---|---|
| U–V | U `2, δ=1` | có | concordant `9/10 > 7/10` |
| U–W | U `2, δ=1` | có | concordant `9/10 > 2/5` |
| U–Z | U `2, δ=1` | có | concordant `9/10 > 4/5` |
| V–W | V `3, δ=0` | không | loại: thấp hơn bị dừng |
| V–Z | V `3, δ=0` | không | loại: thấp hơn bị dừng |
| W–Z | W `5, δ=1` | có | discordant `2/5 < 4/5` |

Có bốn cặp so sánh được, ba cặp đúng thứ tự và một cặp sai thứ tự, nên `C = 3/4`.

Minh sửa phép đếm. “V dừng ở 3 nên tôi không biết thứ tự biến cố của V với W hay Z. Nhưng V vẫn tham gia cặp U–V vì U đã có biến cố trước khi V dừng.”

Tập cặp được chọn phụ thuộc kiểm duyệt. Harrell C có thể bị lệch, trong một số bối cảnh theo hướng lạc quan khi kiểm duyệt tăng, nhưng chiều và mức lệch không cố định. Nếu bỏ một trong ba cặp đúng ở bảng mà giữ cặp sai, tỉ lệ còn `2/3`. Nếu bỏ cặp sai và giữ cả ba cặp đúng, tỉ lệ là `3/3`. Đây là phép minh họa việc chọn cặp, chưa phải ước lượng độ lệch quần thể. [Uno và cộng sự](https://doi.org/10.1002/sim.4154) chỉ ra C-statistic thông thường có thể phụ thuộc phân phối kiểm duyệt và đề xuất một ước lượng khác.

C cũng không phù hợp nếu câu hỏi chính là hiệu suất trong một khoảng thời gian cụ thể; khi đó cần một thước theo mốc như AUC tích lũy/động. C không trực tiếp cho biết chất lượng xác suất tại một mốc. Chỉ thay giá trị điểm mà giữ thứ tự có thể giữ nguyên C, dù mức xác suất sau chuyển đổi thay đổi.

Một lựa chọn là C dùng IPCW, trọng số nghịch đảo xác suất còn được quan sát, theo cách của Uno. Các cặp được gán trọng số từ phân phối kiểm duyệt ước lượng. Phải khai khoảng đánh giá `[0, τ]` sao cho xác suất còn được quan sát `Ĝ` dương trong phạm vi cần dùng. Trong ví dụ tài liệu được đối chiếu, `Ĝ` được ước lượng từ kết quả huấn luyện đưa vào. Việc dùng trọng số còn đòi hỏi giả định độc lập thích hợp giữa kiểm duyệt và biến cố, có điều kiện theo những gì mô hình `Ĝ` đã xét. Nếu người rời theo dõi khác biệt có hệ thống, giả định đó cần được kiểm tra và bảo vệ.

Với nhiều nguyên nhân cạnh tranh, DeepHit báo cáo thêm Ctd theo từng nguyên nhân. Ở thời điểm xảy ra biến cố nguyên nhân `k` của người `i`, thước này so `F̂k(s(i)|x(i))` với `F̂k(s(i)|x(j))` ở người `j` có thời gian dài hơn; cặp chỉ được tính nếu người kia chưa có biến cố và chưa bị kiểm duyệt tới mốc đó. Vì vậy Ctd dùng CIF của nguyên nhân và một tập cặp được xác định riêng, không thể mặc nhiên thay bằng Harrell C đơn-sự-kiện.

## Brier tại một thời điểm hỏi điều gì?

“C cho thứ tự. Nếu tôi muốn biết xác suất tại một mốc có sát kết quả không?” Minh hỏi.

Linh chọn Brier phụ thuộc thời gian. Với mỗi người, ta so xác suất còn không biến cố tới `t` với trạng thái tương ứng, lấy bình phương sai lệch rồi tính trung bình có trọng số. Ký hiệu `π̂(t|x)` là xác suất còn không biến cố, `Ĝ` là xác suất còn được quan sát ước lượng và `I` là chỉ thị bằng 1 khi điều kiện trong ngoặc đúng, bằng 0 nếu không.

`BS^c(t) = (1/n) Σ_i [ I(yi ≤ t ∧ δi=1)·(0 − π̂(t|xi))² / Ĝ(yi) + I(yi > t)·(1 − π̂(t|xi))² / Ĝ(t) ]`

Nhánh đầu so với 0 khi biến cố đã xảy ra tới `t`. Nhánh sau so với 1 khi người đó được theo dõi quá `t` mà chưa có biến cố. Người bị kiểm duyệt tại hoặc trước `t` không thuộc hai nhánh. Các mẫu số phải dương và cách xử lý đồng thời biến cố, kiểm duyệt cần được khai rõ. [Graf và cộng sự](https://doi.org/10.1002/(sici)1097-0258(19990915/30)18:17/18%3C2529::aid-sim274%3E3.0.co;2-5) đề xuất thước sai số kiểu Brier cho xác suất sống còn có tính đến kiểm duyệt ngẫu nhiên.

Tại `t=2`, bốn người đều có `π̂(2|x)=S(2|x)=3/5`. Tôi gán `Ĝ(2)=3/4` để tính, không ước lượng giá trị này từ dữ liệu. U có biến cố đúng tại 2, còn V, W, Z đều được quan sát quá 2.

| Chủ thể | Nhánh tại `t=2` | Số hạng | Đóng góp (`n=4`) |
|---|---|---:|---:|
| U `2,δ=1` | sự kiện tới `t`: `(0−3/5)²/(3/4)` | 12/25 | 3/25 |
| V `3,δ=0` | quá `t`: `(1−3/5)²/(3/4)` | 16/75 | 4/75 |
| W `5,δ=1` | quá `t`: `(1−3/5)²/(3/4)` | 16/75 | 4/75 |
| Z `6,δ=1` | quá `t`: `(1−3/5)²/(3/4)` | 16/75 | 4/75 |

Trung bình `(1/4)(12/25 + 3·16/75) = 7/25`.

Ở ví dụ này, Brier so hai trạng thái kết quả quanh cùng một xác suất `3/5`. Chỉ số C lại so thứ tự người theo `f̂` trên toàn dải thời gian. Một điểm nguy cơ chưa chuyển thành xác suất không thể đưa trực tiếp vào công thức Brier.

## Chọn thước theo câu hỏi và loại biến cố

Minh hỏi về một thước phân biệt tại mốc cụ thể. Với AUC tích lũy/động tại `t`, trường hợp là người có biến cố tới `t`, còn đối chứng là người còn không biến cố sau `t`. AUC này đo khả năng phân biệt tại mốc, không đo hiệu chuẩn. Cách tính có thể dùng IPCW và cần mốc nằm trong phạm vi thời gian quan sát thích hợp của dữ liệu dùng ước lượng trọng số.

IBS tích phân Brier trên một dải thời gian để có một số tổng. Việc chọn dải là một phần của định nghĩa phép đánh giá. Một dải lấy theo phần trăm trong ví dụ tài liệu không trở thành quy tắc chung.

Hiệu chuẩn đặt thêm câu hỏi khác. Nếu dự báo nguy cơ tới `t` là 10%, tần suất biến cố quan sát được ở những người có dự báo như vậy có phù hợp không? Kiểm duyệt khiến việc ước lượng tần suất ấy cần được xử lý. Chúng tôi chưa vẽ đường hiệu chuẩn hay tính độ dốc trong buổi này.

Các công thức C và Brier vừa tính dùng một loại biến cố và một hàm sống sót. Khi có biến cố cạnh tranh, coi chúng như kiểm duyệt thông thường có thể đổi đại lượng cần đánh giá. Khi có biến cố cạnh tranh, cần xác định rõ thước đánh giá, tập cặp được so sánh và CIF mục tiêu. Không thể mặc định các thước theo nguyên nhân tương đương với Harrell C. Brier hay AUC theo nguyên nhân cũng cần xác định lại mục tiêu `F̂k(t)`, trường hợp, đối chứng và trọng số. [Hướng dẫn đánh giá mô hình với biến cố cạnh tranh](https://doi.org/10.1136/bmj-2021-069249) đặt các thước phân biệt, hiệu chuẩn và sai số trong bối cảnh này.

## Chi phí tính và điều kiện dữ liệu

Linh hỏi thêm chi phí nếu tính trực tiếp. Bảng mỗi người có `K×T` ô, ở đây là `2×3=6`, cộng một số dư. Cộng dồn mọi CIF và `S` cần `O(K·T)` thao tác mỗi người. Liệt kê mọi cặp cho C có chi phí `O(n²)` theo cách đếm này, Brier một mốc cần `O(n)`, còn tính IBS ngây thơ qua `m` mốc cần `O(n·m)`.

Mạng sâu cũng không tự xóa rò rỉ thông tin tương lai hay tránh khớp quá mức. Lịch sử đưa vào dự báo vẫn phải có sẵn tại thời điểm dự báo, còn thời gian và trạng thái cần được ghi đúng. Đây là yêu cầu thiết kế, chưa phải kết quả kiểm tra trên dữ liệu thật.

“Mạng sâu không cứu được một định nghĩa kết cục kém,” Minh nói. Tôi đồng ý. Nó cho thêm khả năng biểu diễn, nhưng ta vẫn cần kiểm chứng câu hỏi và dữ liệu.

## Cập nhật dự báo khi có thêm lịch sử

Câu hỏi đầu buổi của Minh còn một vế. Nếu đặc trưng thay đổi sau khi bắt đầu theo dõi, làm sao cập nhật dự báo?

Một khung để suy nghĩ là landmarking, dự báo tại một mốc. Chọn mốc `L`, giữ những người còn được quan sát và chưa có biến cố tại `L`, rồi dùng lịch sử có sẵn tới mốc để dự báo khoảng tiếp theo `(L, L+h]`. Lặp lại ở mốc sau cho phép dùng lịch sử mới. [Van Houwelingen](https://doi.org/10.1111/j.1467-9469.2006.00529.x) mô tả việc khớp mô hình trên những người còn nguy cơ tại mốc để cập nhật dự báo động. Ở đây chúng tôi chỉ minh họa cách lập hàng, chưa bàn một thủ tục, likelihood hay phần mềm cụ thể.

Đặt `L=2` và khoảng dự báo là bin 3 `(2,3]`. V, W, Z thỏa `y>2`. U đã có biến cố tại 2 nên không còn trong nhóm chưa biến cố quá mốc. Các giá trị dưới đây được lấy từ bảng đã gán ở đầu buổi.

| Hàng `L=2` | Tới 2: `F̂1(2), F̂2(2), S(2)`; `f̂` | `(2,3]` |
|---|---|---|
| V | `1/5, 1/5, 3/5`; `7/10` | dừng tại 3: không biến cố quan sát được trong bin 3, giữ cờ dừng tại chân trời |
| W | `1/10, 3/10, 3/5`; `2/5` | không biến cố bin 3 (sự kiện ở 5) |
| Z | `0, 2/5, 3/5`; `4/5` | không biến cố bin 3 (sự kiện ở 6) |

Cả ba hàng đều không ghi nhận biến cố trong bin 3. Với V, điều đó vẫn đi cùng cờ dừng theo dõi tại 3, không cho biết chuyện gì xảy ra sau đó. Ba hàng này giúp đọc cách lập bài toán, không chứng minh chất lượng dự báo.

Một hướng khác là joint modeling, mô hình hóa đồng thời diễn biến của dấu hiệu theo thời gian và thời gian sống còn. Chúng tôi chỉ nhắc tên ở mức khái niệm, chưa bàn cấu trúc, giả định hay cách khớp mô hình. Chữ “động” trong AUC tích lũy/động nói về cách chọn đối chứng sau một mốc đánh giá, không tự có nghĩa là dự báo được cập nhật bằng lịch sử mới.

Lan nhìn lại hai kết quả trên bảng. “Nếu sau này các anh có cả thứ tự lẫn xác suất, chừng đó đã giúp quyết định chăm sóc chưa?”

“Chưa,” tôi đáp. Xếp hạng và xác suất chưa được hiệu chuẩn không chứng minh lợi ích lâm sàng. Ngay cả khi tính được các thước trên dữ liệu thật, nhóm vẫn phải xem chúng liên quan thế nào tới quyết định và hậu quả chăm sóc.

Minh trở lại câu hỏi về xác suất. “Một đường cong trông gọn có thể xếp hạng tốt. Nhưng nếu tần suất không khớp và ta không biết nó bất định đến đâu, dựa vào đâu để tin con số?”

Đó là việc cho buổi sau. Chúng tôi sẽ tách khả năng phân biệt khỏi hiệu chuẩn, rồi xem cần nói gì về độ không chắc chắn.

## Tài liệu tham khảo và đọc thêm

- Katzman và cộng sự, [DeepSurv](https://doi.org/10.1186/s12874-018-0482-1).
- Lee và cộng sự, [DeepHit](https://doi.org/10.1609/aaai.v32i1.11842).
- Uno và cộng sự, [C-statistics với dữ liệu sống còn bị kiểm duyệt](https://doi.org/10.1002/sim.4154).
- Graf và cộng sự, [sai số dự báo xác suất sống còn](https://doi.org/10.1002/(sici)1097-0258(19990915/30)18:17/18%3C2529::aid-sim274%3E3.0.co;2-5).
- Van Geloven và cộng sự, [đánh giá mô hình khi có biến cố cạnh tranh](https://doi.org/10.1136/bmj-2021-069249).
