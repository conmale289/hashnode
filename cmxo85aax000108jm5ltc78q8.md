---
title: "Chương 34: Cảnh báo càng nhiều chưa chắc bệnh viện càng an toàn"
datePublished: 2026-12-15T04:51:38.959Z
cuid: cmxo85aax000108jm5ltc78q8
slug: predictive-healthcare-ch034
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Sau buổi bàn về đặc trưng quy trình chăm sóc, Minh hỏi một điều còn bỏ ngỏ. Dòng cảnh báo lặp lại tốn bao nhiêu công sức mỗi người bệnh-ngày, khoảng dẫn là bao lâu, và ai sẽ làm gì khi nhận được cảnh báo?

Một dự báo đúng, xếp hạng tốt, thậm chí đã được xét hiệu chuẩn ở các buổi trước, vẫn có thể làm người trực quá tải nếu gửi cùng một tín hiệu mỗi giờ.

Hôm nay tôi không hỏi trước “mô hình có đúng không”. Tôi hỏi tiếng ồn đi kèm là bao nhiêu, rơi vào ai, và có hành động đã thống nhất chờ nó hay không.

Từ đây, hợp đồng AKI tạm thời thay cho ứng viên chuyển ICU trong phần việc tiếp theo vì AKI có định nghĩa vận hành đầy đủ nhất trong các ứng viên đã xét. Ứng viên ICU chưa bị bác bỏ. Hợp đồng hiện dùng mốc hằng giờ và chân trời sáu giờ, `(t, t+6]`. Nhãn có thể dương, âm hoặc không xác định. Phép đo đã xảy ra chưa đồng nghĩa kết quả đã sẵn sàng. Hôm nay chúng tôi không mở lại hợp đồng thận này.

Chúng tôi dùng sáu dòng thời gian giả định A–F để tính số lần cảnh báo, biến cố được báo trước, khoảng dẫn và lợi ích ròng. Mọi đối tượng, điểm số, biến cố và thời điểm đều là dữ liệu giả định, chỉ để tính tay.

| Đối tượng | Biến cố / quan sát | Giờ có nguy cơ | Điểm số khác 0.00 theo giờ |
|---|---|---:|---|
| A | biến cố `T=12` | 12 (`0..11`) | `2:0.25`, `7:0.35`, `8:0.40`, `9:0.40`, `11:0.15` |
| B | biến cố `T=18`, thêm mốc phụ `t=18` | 18 (`0..17`); phụ ngoài mẫu số | `17:0.05`; phụ `18:0.35` |
| C | biến cố `T=18` | 18 (`0..17`) | `14:0.12`, `16:0.08` |
| D | không biến cố, theo dõi đến giờ `32` | 32 (`0..31`) | `3:0.28`, `4:0.30`, `5:0.30`, `9:0.22`, `20:0.35` |
| E | không biến cố, theo dõi đến giờ `32` | 32 (`0..31`) | `6:0.18`, `25:0.12` |
| F | không biến cố, theo dõi đến giờ `32` | 32 (`0..31`) | mọi điểm số `0.00` |

Ba ngưỡng minh họa được đặt trước là `0.10`, `0.20`, `0.30`; giao cắt thô khi `score(t) >= pt`, dấu bằng cùng vào, nên hai mốc `0.30` của D vẫn qua ở `pt=0.30`. Chúng tôi không huấn luyện mô hình hay chọn ngưỡng cho dự án.

## Vì sao dự báo đúng vẫn có thể chôn vùi đội ngũ

Tôi dừng lại để đọc nền đúng phạm vi. [Vickers và Elkin](https://doi.org/10.1177/0272989x06295361) chỉ ra rằng AUC tập trung vào độ chính xác dự đoán, còn các thước đo độ chính xác không chứa thông tin về hậu quả; vì vậy AUC không cho biết mô hình có đáng dùng hay mô hình nào tốt hơn khi phải quyết định. Một mô hình có độ đặc hiệu cao hơn nhưng độ nhạy thấp hơn một chút vẫn có thể có AUC cao hơn mà lại là lựa chọn kém hơn nếu âm tính giả hại hơn nhiều dương tính giả. Cùng bài báo giữ giới hạn ngược lại: phân tích đường cong quyết định không thay thế độ nhạy/độ đặc hiệu; các thước đo độ chính xác vẫn thiết yếu ở giai đoạn đầu, và phương pháp phải chứng minh độ chính xác hợp lý đồng thời chứng minh cải thiện quyết định.

Cách chương này dùng hai ý đó là một lập luận thiết kế, không phải phát hiện mới: lớp chất lượng dự đoán là cần nhưng chưa đủ; lớp workflow còn gồm số lần nổ, nổ lặp, sai chỗ trên mỗi người bệnh-ngày, phân bố khoảng dẫn, hành động gắn kèm và tải người trực. Tối ưu ngưỡng theo cửa sổ hay thứ hạng mà bỏ qua các số này là chọn điểm vận hành mù hậu quả.

Một mô hình có thể xếp đúng người nguy cơ cao hơn và nổ đúng trước biến cố. Nhưng nếu nó nổ mỗi giờ trên cùng một người, nổ quá sớm không gắn hành động đã thống nhất, hoặc nổ đúng giờ biến cố như ghi chú muộn, thì “đúng” trên bảng vẫn thành ca trực ngập tiếng chuông không mang thêm quyết định. Ngoài chất lượng dự đoán, chúng tôi còn phải hỏi có bao nhiêu cảnh báo gây gián đoạn và ai phải xử lý chúng.

## Mệt mỏi cảnh báo: điều tổng quan đo được và chưa đo được

Tổng quan của Ray và cộng sự định nghĩa mệt mỏi cảnh báo là việc chối bỏ cảnh báo do quá nhiều hoặc không liên quan, đồng thời nói tiêu chí xác định sự có mặt hay vắng mặt của hiện tượng còn được định nghĩa kém. Trong 22 nghiên cứu được đưa vào, thước phổ biến nhất là số lượng cảnh báo 12/22, tỷ lệ ghi đè 10/22 và tỷ lệ chấp nhận 10/22.

Khoảng trống nằm cạnh độ phổ biến đó: chỉ một bài báo báo cáo định nghĩa vận hành của mệt mỏi cảnh báo; số lượng và ghi đè thường là đại diện thay thế, chưa có tài liệu đánh giá chúng có thực sự cấu thành mệt mỏi hay không, và thiếu thước đã xác thực khiến chưa rõ nên can thiệp vào đâu. Vì vậy, số lần nổ trong ví dụ chỉ là gánh nặng đếm được, không phải phép đo mệt mỏi.

Độ phù hợp cũng ít hiện ra trong nhật ký. Tổng quan ghi rằng tính phù hợp của ghi đè ít được báo cáo; khi được xác định, nó dựa vào người đánh giá lâm sàng dùng tiêu chí từ nghiên cứu trước hoặc hướng dẫn, hoặc dùng phương pháp không được báo cáo. Chỉ ba nghiên cứu báo cáo tỷ lệ ghi đè phù hợp/không phù hợp. Ví dụ hôm nay không có phản hồi thật, nên không được gán “phù hợp” cho lần nổ chỉ vì điểm cao.

Quá tải nhận thức, giảm nhạy cảm và mất lòng tin chỉ là các cơ chế được đề xuất cho vai trò của cảnh báo quá nhiều hoặc không liên quan. Tổng quan suy đoán chúng cần thời gian tích lũy để hiện thành suy giảm đáp ứng phù hợp; đây không phải chuỗi nhân quả đã được chứng minh cho dự án.

Đề xuất đo của chính Ray và cộng sự cũng là giả thuyết cần kiểm chứng, không phải thước đã thành lập: tìm một suy giảm có ý nghĩa thống kê và bền vững theo thời gian trong tỷ lệ đáp ứng phù hợp so với nền đã lập, sau khi kiểm soát các yếu tố quyết định khác của gắn kết. Bài báo không gán ngưỡng giảm phần trăm nào.

Tôi viết trên bảng: *số lượng là gánh nặng; mệt mỏi là câu hỏi khác*. Năm lần nổ chỉ cho phép nói năm lần nổ. Muốn nói mệt mỏi phải có đáp ứng, độ phù hợp, nền và thời gian — những thông tin mà bộ dữ liệu giả định này cố ý không cung cấp.

Nghiên cứu ngoại trú của [Ancker và cộng sự](https://doi.org/10.1186/s12911-017-0430-8) ghi nhận mức chấp nhận giảm khi nhận nhiều cảnh báo lặp lại. Nghiên cứu đó xét cảnh báo thuốc và nhắc việc, không đo kết cục bệnh nhân. Không thể chuyển kết quả ấy trực tiếp sang hệ thống dự báo của chúng tôi.

## Đề xuất ngưỡng thấp nhất

Minh viết `pt = 0.10` ở góc bảng, chưa gạch.

“Đừng chọn cao rồi sót,” Minh nói. “Ở 0.10 ta bắt được C lúc 14 giờ, điểm 0.12, trước biến cố bốn giờ, và còn có cảnh báo trên E. Nhưng ta còn bỏ sót ai?”

Tôi hỏi tiếp. “Ta cần nói rõ mình muốn bắt hết mốc, cảnh báo hay biến cố.”

“Ít nhất là C. Nhưng tôi muốn xem có bỏ sót ai và phải trả giá bằng bao nhiêu cảnh báo.”

Tôi để đề xuất của anh đứng cạnh câu hỏi ở cuối buổi trước. Buổi này đặt hai câu đó lên cùng bàn cân bằng số đếm.

## Mỗi phép đếm trả lời câu hỏi nào?

Linh mở bút đỏ và đọc đơn vị trước kết luận: “Mẫu số là ai? Số biến cố là ba, hàng dương là mười tám, lần nổ là đơn vị thứ ba. Ba đơn vị, ba câu chuyện.”

Trước khi xem kết quả, tôi ghi rõ quy tắc đếm. Với biến cố tại giờ `T`, một cảnh báo đủ điều kiện phải đến ở mốc nguyên giờ `T-6 <= t < T`. Độ nhạy cấp biến cố là số biến cố có ít nhất một cảnh báo đủ điều kiện chia cho tổng số biến cố, tức `3`. Cảnh báo ngoài cửa sổ là sai chỗ. Tổng thời gian có nguy cơ chia 24 cho mẫu số người bệnh-ngày: `(12+18+18+32+32+32)/24 = 144/24 = 6`. Mốc phụ của B tại `t=T` minh họa cảnh báo muộn. Nó không thuộc thời gian có nguy cơ hay tập hàng tính lợi ích ròng, nên được báo riêng. Khoảng dẫn là `T − t_nổ_đủ_điều_kiện_đầu_tiên`. Cảnh báo đầu tiên tại hoặc sau `T` là muộn, có khoảng dẫn `<=0` và không được tính là bắt trước hạn. Không có cảnh báo là sót.

Quy tắc chặn lặp được đặt trước khi tính: riêng từng đối tượng và ngưỡng, giao cắt thô tại `t` nổ thật khi chưa có lần nổ trước, hoặc `t − t_nổ_gần_nhất >= 4` giờ nguyên so với lần nổ gần nhất — đúng bốn giờ là đủ. Bị chặn vẫn ghi nhật ký ẩn và không đặt lại đồng hồ; chỉ lần nổ thật mới đặt lại đồng hồ.

Linh đọc cột thô. Ở `pt=0.10`: A `[2,7,8,9,11]`, B `[18]`, C `[14]`, D `[3,4,5,9,20]`, E `[6,25]`, F `[]`; tổng **14**. Ở `pt=0.20`: A `[2,7,8,9]`, B `[18]`, C `[]`, D `[3,4,5,9,20]`, E/F `[]`; tổng **10**. Ở `pt=0.30`: A `[7,8,9]`, B `[18]`, C `[]`, D `[4,5,20]`, E/F `[]`; tổng **7**.

Cô gõ hai hàng A và D: “Mười bốn không phải mười bốn người bệnh. Ở ngưỡng thấp nhất, D một mình năm lần, A năm lần. Đây là dòng lặp lại.”

## Chặn bớt tiếng chuông

Tôi quyết định bốn phép kiểm trước số tiếp theo: độ nhạy cấp biến cố và danh sách khoảng dẫn có/không chặn lặp, giữ muộn và sót; sai chỗ trên mỗi người bệnh-ngày với mẫu số 6; áp dụng quy tắc chặn lặp bốn giờ; và lợi ích ròng trên hàng mốc cùng can thiệp cho tất cả/không can thiệp cho ai ở cả ba ngưỡng để đọc ngưỡng như đánh đổi hại.

Linh đọc cột đã nổ. Ở `pt=0.10`: A `[2,7,11]` (8,9 bị chặn), B `[18]`, C `[14]`, D `[3,9,20]` (4,5 bị chặn), E `[6,25]`, F `[]`; tổng **10**. Ở `pt=0.20`: A `[2,7]`, B `[18]`, C `[]`, D `[3,9,20]`, E/F `[]`; tổng **6**. Ở `pt=0.30`: A `[7]`, B `[18]`, C `[]`, D `[4,20]` (5 bị chặn), E/F `[]`; tổng **4**. Giảm so với thô là **4/4/3**.

Xét mốc biên của A `7→11` ở `pt=0.10`: `11−7=4`, đúng bốn giờ nên đủ điều kiện. Viết `>4` thay vì `>=4` có thể đổi kết quả; cần quyết định có tính dấu bằng trước khi xem kết quả.

Độ nhạy cấp biến cố giống hệt ở hai chính sách trong ví dụ này — chặn lặp chỉ cắt các lần lặp sau lần đủ điều kiện đầu tiên — là `2/3` ở `pt=0.10`, `1/3` ở `pt=0.20`, `1/3` ở `pt=0.30`.

Nếu tính cả mốc phụ B, số cảnh báo sai chỗ chia cho sáu người bệnh-ngày có nguy cơ, không chặn → chặn: `3/2` (9/6) → `7/6` ở `0.10`; `7/6` → `5/6` ở `0.20`; `2/3` → `1/2` ở `0.30`. Nếu loại mốc phụ B khỏi tử số để cùng phạm vi với thời gian có nguy cơ, các tỷ lệ thô → chặn tương ứng là `8/6=4/3 → 6/6=1`, `6/6=1 → 4/6=2/3`, và `3/6=1/2 → 2/6=1/3`. B có một lần báo muộn riêng ở mỗi ngưỡng, trước và sau chặn. Các tỷ số trước đó tính cả B trong tử số nên chỉ là tổng minh họa chia cho thời gian có nguy cơ, không phải tỷ lệ cùng phạm vi. Theo đối tượng ở cột chặn, tính cả B: `0.10` có A 1 (giờ 2 quá sớm), B 1 (18), C 0, D 3, E 2, F 0; `0.20` có A 1, B 1, C 0, D 3, E 0, F 0; `0.30` có A 0, B 1, C 0, D 2, E 0, F 0.

Minh nhìn ngưỡng của mình: “Nó bắt thêm C, đổi lại có nhiều cảnh báo sai chỗ nhất trên mỗi người bệnh-ngày.”

Linh nói: “Và vẫn không bắt B đúng hạn. Mười tám hàng dương và ba biến cố là hai mẫu số khác nhau.”

Danh sách khoảng dẫn giữ mọi biến cố. Ở `0.10`: A được bắt, khoảng dẫn 5 (`7→12`); C được bắt, khoảng dẫn 4 (`14→18`); B muộn, khoảng dẫn 0 tại `t=T`. Trung bình trên được bắt là `(5+4)/2=9/2`, `n_detected=2`. Ở `0.20` và `0.30`: A khoảng dẫn 5; B muộn 0; C sót không nổ; trung bình trên được bắt là 5, `n_detected=1`.

Tôi khoanh `9/2` và `n=2`. “Trung bình tăng lên 5 khi ngưỡng tăng không nghĩa là sớm hơn: C khoảng dẫn 4 rời tập được bắt, để lại một mình A, trong khi B muộn và C sót bị loại khỏi trung bình. Đọc trung bình không kèm danh sách là đọc nửa bảng.”

Minh tự gạch cụm “bắt hết”, rồi sửa lại. “Tôi đã nhầm số lần cảnh báo với số biến cố. Ngưỡng này bắt thêm C, nhưng chỉ bắt 5/18 hàng dương và 2/3 biến cố. Nhiều cảnh báo hơn không đồng nghĩa với bắt được nhiều biến cố hơn.” Chúng tôi chưa chọn ngưỡng thay thế.


## Ngưỡng thể hiện sự đánh đổi như thế nào?

Tôi viết công thức chậm, vì nó đổi câu hỏi từ ngưỡng đúng kỹ thuật sang tỷ lệ hại sẵn sàng đánh đổi. Ngưỡng xác suất `pt` nằm trong khoảng `0<pt<1`. Nó biểu diễn điểm mà người ra quyết định cân nhắc ngang nhau giữa điều trị và không điều trị. Cân bằng hai loại hại cho `FN harm/FP harm=(1-pt)/pt`. Tại `pt=10%`, tỷ số là chín. Đây là giả định đánh đổi của phép tính, chưa phải kết luận cho dự án. Trọng số sai dương `pt/(1-pt)` tại `0.10/0.20/0.30` lần lượt là `1/9`, `1/4`, `3/7`. Ba giá trị chỉ dùng trong ví dụ.

Công thức chuẩn hóa một thật-dương thành 1, sai-dương thành `−pt/(1−pt)`, cho `NB = TP/n − (FP/n)·pt/(1−pt)`; ở gốc `n` là số bệnh nhân, TP/FP đếm bệnh nhân. Phương án không can thiệp cho ai (treat-none) cho `NB=0`; phương án can thiệp cho tất cả (treat-all) đặt mọi người vào phía dương tính, và phần mở rộng được Vickers và Elkin nêu trừ thêm một hạng tử TestHarm — hại toàn thể của việc thu lấy xét nghiệm/dự báo tự thân, tính bằng đơn vị thật-dương — khỏi lợi ích ròng, chỉ đặt tên và ý nghĩa này mà không gán giá trị số nào.

Đây là điểm lợi ích ròng minh họa cấp hàng mốc, không phải lợi ích ròng cấp bệnh nhân. Các hàng cùng người phụ thuộc nhau. Đánh giá lợi ích lâm sàng cần định nghĩa lợi ích cấp bệnh nhân, xử lý phụ thuộc và báo cáo bất định theo cụm người bệnh. Phép thích nghi của sách như sau: ví dụ không có một kết quả nhị phân duy nhất mỗi đối tượng, nên đơn vị là hàng đã đánh giá với `n=129` (POS 18 + NEG 111; NEITHER 15 và mốc phụ B bị loại tường minh). Hàng là TP khi POS và `score>=pt`; FP khi NEG và `score>=pt`. Chặn lặp không vào NB, vì NB đếm hàng phân loại chứ không đếm lần nổ; phép đếm theo đối tượng với `n=6` là một đơn vị khác, không được trộn vào bảng đánh đổi này.

D, E và F có các mốc dự báo từ 0 đến 31 và được theo dõi đến giờ 32. Với mỗi người, các mốc 27..31 chưa có đủ sáu giờ theo dõi nên thuộc nhóm không xác định.

Linh đọc mẫu số: “129 hàng từ sáu đối tượng. Đừng gọi là 129 bệnh nhân độc lập; 18 hàng dương là ba biến cố, mỗi biến cố sáu hàng theo cửa sổ sáu giờ.”

Lợi ích ròng tính trên đơn vị đó: ở `pt=0.10`, mô hình `37/1161 ≈ 0.031869`, treat-all `17/387 ≈ 0.043928`, treat-none `0`; ở `pt=0.20`, mô hình `1/86 ≈ 0.011628`, treat-all `−13/172 ≈ −0.075581`, treat-none `0`; ở `pt=0.30`, mô hình `4/301 ≈ 0.013289`, treat-all `−69/301 ≈ −0.229236`, treat-none `0`; prevalence đã đánh giá là `6/43` (18 POS / (18+111) trên `n=129` hàng mốc đã đánh giá, 15 NEITHER bị loại), nên treat-all có lợi ích ròng bằng 0 đúng tại `pt` bằng prevalence (`6/43 ≈ 0.1395`) trong khi treat-none có lợi ích ròng bằng 0 ở mọi `pt` — tức hai đường treat-all và treat-none cắt nhau tại prevalence.

Không nên đọc các giá trị này như một bảng xếp hạng. Treat-all cao hơn ở `0.10` và âm ở hai ngưỡng cao hơn là số học của đơn vị hàng và trọng số hại trên ví dụ sáu đối tượng; không suy thành khuyến nghị treat-all, mô hình thắng, hay ngưỡng tối ưu. Mọi NB là điểm tính tay không khoảng bất định.

Để vẽ đường cong quyết định: chọn `pt`, phân loại `score>=pt`, tính TP/FP và NB, đổi `pt` và lặp lại, vẽ NB theo `pt` cùng treat-all và đường ngang treat-none; cần xét thêm độ không chắc chắn và ảnh hưởng của nó lên đường cong. Nếu nối ba điểm đã tính bằng đoạn thẳng, đó chỉ là cách trình bày. Nó không cho biết giá trị ở ngưỡng trung gian hay tạo ra dải bất định.


Linh đặt ba thước đo cạnh nhau: độ nhạy hàng thô `5/18`, `1/6`, `1/6`; độ nhạy hàng đã nổ sau chặn `1/6`, `1/18`, `1/18`; độ nhạy biến cố `2/3`, `1/3`, `1/3`. Cùng nhật ký, ba đơn vị cho ba số, vì một biến cố có sáu hàng dương và một đối tượng dai dẳng có nhiều giao cắt, trong khi biến cố được bắt chỉ đếm một lần ở tử số biến cố.

## Những đánh đổi còn lại

Minh hỏi có nên chia thành tầng thấp/trung/cao gắn phản ứng khác nhau thay vì một ngưỡng. Đó là một ý tưởng thiết kế cần xem xét. Mỗi biên tầng nếu dùng như quyết định hành động/không hành động tương ứng một `pt` và một cách đọc tỷ lệ hại riêng; không ngưỡng tầng hay hành động kèm theo nào có nguồn hay được chọn, và thêm tầng là thêm biên phải biện minh, có thể thêm lần nổ ở tầng giữa. Hôm nay một ngưỡng đã đủ lộ bài học: chọn điểm vận hành là chọn tỷ lệ hại và gánh nặng.

Có ba đánh đổi cần giữ cùng các con số. Thứ nhất, chặn lặp có thể trì hoãn lần báo tiếp theo nếu điểm giảm rồi tăng lại trong bốn giờ. Lần báo của A ở giờ 2 giữ đồng hồ đến giờ 6, nên giao cắt lúc 7 vẫn được phát. Một lần tăng lại sớm hơn có thể bị chặn. Nhật ký các giao cắt bị chặn giúp nhìn thấy độ trễ này. Thứ hai, người có điểm cao dai dẳng vẫn có thể nhận cảnh báo sau khi hết thời gian chặn. D báo ở `3,9,20`, còn E báo ở `6,25` tại ngưỡng thấp. Ít cảnh báo hơn theo quy tắc này chưa chứng minh mệt mỏi giảm hay an toàn tăng. Thứ ba, trung bình khoảng dẫn có thể che mất B, luôn báo muộn, và C, bị bỏ sót ở ngưỡng cao. Số cảnh báo sai chỗ cũng chỉ đếm lần báo trên mỗi người bệnh-ngày. Nó không đo thời gian gián đoạn hay công sức xử lý. B có một lần báo, nhưng lần đó không được tính là bắt biến cố vì xảy ra đúng giờ biến cố.

## Cảnh báo đến tay ai?

Lan đưa cuộc trao đổi trở lại công việc của người trực.

“Được bắt ở đây nghĩa là nổ trong cửa sổ thời gian,” cô nói. “Không nghĩa là có hành động đã thống nhất. Một cảnh báo đủ điều kiện vẫn có thể không có bước tiếp theo gắn kèm; khi đó nó chuyển lao động sang người trực.”

Ý của Lan là cảnh báo không hành động được là lần nổ đúng cửa sổ nhưng không có hành động kèm theo đã thống nhất; vấn đề của nó nằm sau tiếng nổ, khác sai chỗ và muộn vì thời điểm nổ có thể đúng mà phần việc tiếp theo vẫn thiếu.

Lan chỉ B: “Nổ đúng giờ biến cố là muộn, không còn khoảng dẫn.” Chỉ A: “Nổ giờ 7, khoảng dẫn năm. Giờ bảy đó ai làm gì đã thống nhất trước? Ví dụ không trả lời; đừng để chữ được bắt trả lời thay.”

Lan đặt một tình huống: “Lúc ba giờ sáng, ai xử lý dòng lặp lại, bằng hành động gì đã thống nhất, và lấy từ đâu trong ca trực? Nếu không có hành động gắn kèm, hệ thống đang gửi tín hiệu lâm sàng hay chuyển gánh nặng sang người trực — và ai chịu trách nhiệm quyết định phần đó?”

Câu hỏi của Lan đưa các con số trở lại công việc còn thiếu trong ca trực.

Minh hỏi: “Vậy hạ ngưỡng bắt thêm C vẫn sai?”

Tôi nói: “Bảng trả lời một phần: nó bắt thêm C, có chặn lặp còn 1 lần sai chỗ mỗi người bệnh-ngày có nguy cơ, cộng một cảnh báo muộn của B được báo riêng ở chính ngưỡng đó, vẫn cao nhất trong ba ngưỡng có chặn, và mười lần nổ. Phần hành động bảng này không có quyền trả lời.”

Linh nhắc lại mẫu số: “Sáu người bệnh-ngày là 144 mốc giả định chia 24, đủ so ba ngưỡng trên cùng ví dụ. Nó không đo ca đêm thật, thời gian xử lý một lần nổ, hay lần nổ thứ mười trong ca đã có chín lần.”

Từ ví dụ, chúng tôi có một cách xem xét chính sách: tách giao cắt thô khỏi lần phát sau chặn, đọc độ nhạy biến cố cùng số báo sai và giữ cả biến cố muộn hoặc sót trong danh sách khoảng dẫn. Điểm lợi ích ròng cấp hàng giúp minh họa phép đánh đổi, nhưng chưa đo lợi ích lâm sàng. Không ngưỡng, cửa sổ chặn, tầng hay hành động nào được chọn cho dự án; hợp đồng thận tạm thời giữ nguyên.

Ở cuối bảng còn một câu hỏi về thiết kế hệ thống. Linh hỏi: “Ai giám sát chính sách cảnh báo? Khi nào hệ thống nên tạm ngừng khuyến nghị, và khi nào chuyển sang phương án dự phòng đã thống nhất thay vì phát thêm điểm số?”

Minh nối thêm: “Hiệu chuẩn và độ không chắc chắn nằm trước hay sau bước phát cảnh báo trong chuỗi đó?”

Câu hỏi ca đêm của Lan vẫn mở ở đó. Hai câu hỏi ấy dẫn chúng tôi sang việc thiết kế đường đi của cảnh báo.

## Ghi chú thực thi

Các phép tính dùng dữ liệu giả định. Mã kiểm tra của tác giả nằm trong kho riêng, chưa công khai. Đây không phải nhật ký cảnh báo thực tế hay kết quả huấn luyện mô hình.

## Tài liệu tham khảo và đọc thêm

- Vickers AJ, Elkin EB. [Decision Curve Analysis: A Novel Method for Evaluating Prediction Models](https://doi.org/10.1177/0272989x06295361), 2006.
- Ancker JS và cộng sự. [Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system](https://doi.org/10.1186/s12911-017-0430-8), 2017.
