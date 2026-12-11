---
title: "Chương 34: Ai bị bỏ sót, ở điều kiện nào?"
datePublished: 2026-12-11T23:09:56.443Z
cuid: cmxjlmah3000007l0d544h3or
slug: ch-ng-34-ai-b-b-s-t-i-u-ki-n-n-o

---

An nhắn tôi trước giờ review: “Nếu điểm chung vẫn tốt, ta có thể biết ai đang bị bỏ sót không?”

Khi tôi bước vào phòng họp, Linh đã mở một bảng tính còn gần như trắng. Cột đầu ghi “điều kiện”; cột kế tiếp là “số mẫu”; sau đó là “false negative”. Không hàng nào có giá trị.

Minh nhìn vào màn hình. “Nếu mình biết ca nào ánh sáng xấu hoặc camera lệch, em có thể tách ra xem.”

“Nếu những trường đó có trong manifest,” Linh nói. “Và nếu đơn vị mình đang đếm là đúng.”

Tôi đã định nói “worst group” — nhóm tệ nhất — nhưng dừng lại. Chúng tôi chưa xác nhận task là phân loại, phát hiện hay phân đoạn; thậm chí chưa đăng ký một tập test. Gọi một nhóm là tệ nhất lúc này sẽ khiến một phép phân tích chưa tồn tại nghe như phát hiện.

An kéo ghế. “Vậy ta cần làm gì để không bỏ sót người chịu rủi ro, mà cũng không kể một dao động nhỏ thành sự thật?”

Đó là câu hỏi đúng hơn. Không ai trong phòng biết nhóm nào yếu. Trước khi trả lời, chúng tôi phải hiểu vì sao một con số gộp có thể che khuất khác biệt — và tại sao nhìn đủ nhiều lát cắt cũng có thể tạo ra những câu chuyện ngẫu nhiên.

## Một điểm tổng hợp có thể che điều gì

Metric aggregate gom nhiều đơn vị đánh giá thành một con số. Cách gộp quyết định tiếng nói của mỗi nhóm. Nếu tính accuracy trên toàn bộ mẫu, mỗi mẫu có trọng số ngang nhau; nhóm đông thường ảnh hưởng nhiều hơn nhóm ít mẫu. Nếu tính metric riêng cho từng nhóm rồi lấy trung bình, ta cho mỗi nhóm trọng số ngang nhau dù quy mô rất khác. Hai phép tính trả lời hai câu hỏi khác nhau.

Hãy xét ví dụ tính tay, hoàn toàn **minh họa / không phải dữ liệu dự án**. Có 1.000 trường hợp âm tính, trong đó 990 trường hợp được dự đoán đúng; có 10 trường hợp dương tính, trong đó chỉ 5 được phát hiện. Accuracy là `(990 + 5) / 1010`, xấp xỉ `98,5%`. Nhưng recall của lớp dương là `TP / (TP + FN) = 5 / 10 = 50%`. Điểm tổng quan cao không trả lời đầy đủ câu hỏi về bỏ sót lớp hiếm. Các con số được đặt ra để kiểm tra phép tính, không ám chỉ loại lỗi, tỷ lệ hay kích thước dữ liệu của Chronicle.

### Pooled, macro và worst-group

Giả sử các đơn vị được chia thành những nhóm đã định nghĩa. **Pooled** metric gộp các dự đoán hoặc counts trước khi tính metric; ở classification, đây thường tương ứng với micro aggregation. **Macro** metric tính riêng metric từng nhóm rồi lấy trung bình không trọng số giữa các nhóm. **Worst-group** báo giá trị thấp nhất trong số nhóm đã đăng ký.

Với recall, công thức cho nhóm `g` là:

$$
\operatorname{recall}_g = \frac{\mathrm{TP}_g}{\mathrm{TP}_g + \mathrm{FN}_g}
$$

Trong đó `TP_g` là số đơn vị dương tính trong nhóm `g` được phát hiện, còn `FN_g` là số dương tính bị bỏ qua. Nếu nhóm không có đơn vị dương tính, mẫu số bằng 0 và recall không xác định. Không được lặng lẽ gán nó thành 0 hoặc 1; quy tắc báo cáo nhóm không có positive phải được ghi trước. API metric cũng không quyết định thay ta positive class, threshold, evaluation unit hay cách gộp.

Macro recall có thể làm rõ câu hỏi “một nhóm điển hình được đối xử thế nào?” Pooled recall trả lời “trong các positive được gom lại, tỷ lệ phát hiện là bao nhiêu?” Worst-group giúp chú ý đến lát cắt yếu nhất trong bộ đã định nghĩa. Nhưng worst-group đặc biệt nhạy với mẫu ít, nhiễu nhãn và lựa chọn group. Mỗi báo cáo cần kèm `n`, số positive/negative liên quan, số group có dữ liệu và số group không thể tính metric. Một giá trị 1/1 không có cùng độ chắc chắn với 900/1000, dù tỷ lệ có thể trông đẹp hơn.

## Nhóm nào là nhóm có ý nghĩa?

Linh xoay màn hình về phía Minh. “Camera, ca, lô, vị trí, loại lỗi — cái nào có trong dữ liệu? Cái nào gắn với câu hỏi vận hành?”

Minh không trả lời ngay. “Em biết ảnh có thông tin nguồn ở vài pipeline, nhưng chưa rà lineage của tập này.”

Tôi ghi ba cột: **đơn vị đánh giá**, **group**, **điều kiện mục tiêu**. Một ảnh, crop, vật thể, phiên chụp hay lô sản xuất có thể là đơn vị hợp lý tùy task. Những crop từ cùng một vật thể không nhất thiết độc lập. Một group có thể là camera, ca, lô, vị trí hoặc điều kiện ánh sáng, nhưng chỉ khi đó là metadata được truy xuất và định nghĩa phù hợp với câu hỏi; chúng ta không thể suy ra group từ một file name tùy tiện.

Phân biệt thêm hai estimand. Muốn biết model hoạt động ra sao trên **domain chưa thấy**, cần giữ domain test tách khỏi training/model selection. Muốn biết điều gì xảy ra khi **tỷ trọng các nhóm đã thấy thay đổi**, câu hỏi là subpopulation shift. Cả hai đều có thể cần group-aware reporting, nhưng không phải cùng một tuyên bố tổng quát hóa. WILDS và DomainBed cung cấp bối cảnh phương pháp cho những khác biệt này; chúng không cho biết Chronicle có domain nào, và không chứng minh có shift trong dự án.

Định nghĩa group sau khi xem kết quả cũng rủi ro: có thể vô tình đặt ranh giới quanh đúng vài lỗi nổi bật. Vì vậy manifest, group rule, primary contrasts và cách xử lý missing metadata cần được đóng băng trước khi mở test. Nếu có một nhóm được tìm ra sau đó, ta vẫn có thể điều tra nó — nhưng phải gọi là khám phá exploratory và cần bằng chứng độc lập để xác nhận.

## Bất định khi nhóm nhỏ hoặc phụ thuộc nhau

Linh thêm một cột “số group độc lập”. “Mẫu” không luôn đồng nghĩa với đơn vị độc lập. Nếu mười crop đến từ cùng một vật thể, coi chúng như mười quan sát độc lập có thể làm độ bất định trông nhỏ hơn thực tế. Khi các hàng phụ thuộc theo object, session, batch hay camera, đơn vị resampling cần phản ánh cấu trúc đó — thường là group/cluster, nếu estimand và sampling design phù hợp.

Confidence interval (khoảng tin cậy) mô tả bất định của một estimator dưới các giả định sampling và phương pháp tính cụ thể. Nó không phải xác suất nhãn đúng, không sửa được bias trong cách thu thập, và không chứng minh model an toàn. Một khoảng bootstrap theo cluster có thể hữu ích nếu có đủ cluster độc lập; với rất ít cluster, bootstrap cũng thiếu thông tin và có thể cho kết quả bất ổn. Hãy báo số cluster, phương pháp interval, seed/resampling rule, resample không xác định nếu có, cùng giới hạn của số nhóm.

Trong ví dụ recall, `5/10` là điểm ước lượng chứ không phải sự thật chính xác của một population lớn hơn. Có thể tính interval nhị thức như Wilson nếu đơn vị đủ gần độc lập và cách lấy mẫu hợp lý. Nhưng nếu các positive tập trung trong hai lô liên quan, giả định độc lập từng ảnh không còn phù hợp; một interval row-level hẹp hơn không làm bằng chứng mạnh hơn. Không tồn tại một loại CI duy nhất đúng cho mọi metric, group structure và target population.

## Threshold và calibration không phải cùng một câu hỏi

Với classifier xuất một score, threshold `t` có thể định nghĩa quyết định positive khi `score ≥ t`. Đổi threshold thường đổi số false negative và false positive. Nhưng threshold phù hợp phụ thuộc cost và action: một cảnh báo dẫn đến kiểm tra thủ công khác với quyết định loại sản phẩm tự động. Chọn threshold theo test rồi báo metric trên chính test sẽ dùng test để tối ưu quyết định, làm mất vai trò đánh giá độc lập. Threshold nên được chọn trên validation theo quy tắc đã đăng ký, rồi giữ nguyên khi đánh giá test.

**Calibration** hỏi một câu khác: nếu hệ thống đưa ra xác suất, các dự đoán quanh mức ấy có tương ứng với tần suất outcome quan sát được không? Reliability diagram, Brier score hay log loss có thể giúp khảo sát calibration tùy mục đích và thiết kế. Recall tại một threshold hỏi về tỷ lệ positive được tìm thấy; calibration hỏi về ý nghĩa của các xác suất. Có model phân biệt tốt nhưng calibration lệch, hoặc calibration tương đối phù hợp mà recall ở operating threshold vẫn không đạt yêu cầu. Với subgroup nhỏ, các bin của reliability plot thưa; phải hiển thị counts và tránh đọc dao động thành quy luật. Calibration mapping cũng phải fit trên validation, không fit trên test.

## Nhiều subgroup, nhiều cơ hội thấy một khác biệt

Minh đề nghị “tách camera, ánh sáng, ca, vật liệu, góc chụp, rồi xem nhóm nào có nhiều lỗi nhất”. Ý tưởng hữu ích để khám phá, nhưng nếu ta lật qua nhiều group, metric, threshold và seed rồi chỉ giữ lại khác biệt lớn nhất, sẽ có nhiều cơ hội bắt gặp một dao động ngẫu nhiên. Đó là multiplicity/selection problem; không có nghĩa mọi gap quan sát được đều giả, nhưng cách tìm kiếm phải được tính đến khi diễn giải.

Một cách làm thực dụng là đăng ký trước một primary metric và một số ít subgroup contrast có lý do vận hành; công bố counts và uncertainty cho tất cả phép so đã định; đánh dấu các lát cắt mới nảy ra sau khi xem dữ liệu là exploratory; rồi tìm xác nhận trên dữ liệu/test độc lập. Nếu cần kiểm soát family-wise error hoặc false discovery rate, chọn phương pháp theo mục tiêu suy luận. Hiệu chỉnh multiplicity không sửa được group definition sai, label bias, thiếu dữ liệu hay test leakage.

Và không chọn kiến trúc bằng cách nhìn worst-group trên test rồi quay lại sửa model cho đến khi con số vừa ý. Khi đó test đã trở thành validation. Model-selection strategy phải được định nghĩa trước; DomainBed bàn về các protocol domain generalization và rủi ro chọn theo test domain, nhưng không dự đoán CNN hay Swin sẽ tốt hơn trong dự án này.

## Một subgroup gap chưa nói nguyên nhân

Ngay cả khi sau này có gap đáng tin, nó chưa tự giải thích vì sao xảy ra. Khác biệt có thể đi cùng số mẫu ít, group không cân bằng, ảnh lặp cùng nguồn, label ambiguity, điều kiện thu nhận, threshold, hoặc hành vi model. Đây là các đường điều tra cạnh tranh, chưa phải kết luận về Chronicle. Nghiên cứu về human label uncertainty và annotation ambiguity nhắc ta rằng nhãn có thể phản ánh diễn giải chủ quan hoặc hướng dẫn chưa rõ; chúng chỉ tạo lý do để audit, không phải bằng chứng nhãn sản phẩm trong dự án sai.

Một audit có thể lấy mẫu miss và matched controls theo quy tắc đã định, kiểm tra provenance và để người adjudicate xem ảnh/định nghĩa nhãn mà không bị dẫn dắt quá mức bởi prediction. Cần lưu bất đồng và cách xử lý ambiguous/ignore. Nhưng audit nhãn là một nhánh bằng chứng riêng; không thay thế metric model và không được dùng để âm thầm sửa test sau khi biết kết quả.

## Quay lại bảng trống

Linh đổi tên bảng thành “protocol cần đăng ký”, rồi điền các cột chưa có câu trả lời: task/deployment unit; group source và group count; primary metric và positive unit; threshold/calibration rule; split/test lock; uncertainty unit; label review. Không có con số nào được thêm vào.

“Nếu người vận hành hỏi nhóm nào yếu nhất?” An hỏi.

“Ta chưa thể nêu tên một nhóm,” Linh nói. “Chưa có group definition hay kết quả.”

Minh gật đầu, nhưng vẫn giữ câu hỏi camera và ánh sáng trong danh sách cần truy xuất. “Nếu metadata còn đó, em muốn xem nó. Nếu không có, phải nói rõ điều đó cũng là giới hạn.”

Tôi nhìn dòng “điều kiện dừng”. Chúng tôi chưa biết task, positive unit, cost của false negative hay ai chịu trách nhiệm khi cảnh báo xuất hiện. Một ngưỡng kỹ thuật tách khỏi hành động vận hành sẽ chỉ tạo vẻ chính xác.

An mang theo câu hỏi sang buổi kế tiếp: làm sao biến đánh đổi kỹ thuật thành lựa chọn và điều kiện dừng mà người vận hành có thể hiểu? Lần này, ít nhất chúng tôi biết phải hỏi điều gì trước khi đưa ra một con số.
