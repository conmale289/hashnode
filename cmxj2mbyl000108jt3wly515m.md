---
title: "Chương 4: Một phép chia có thể nói dối"
datePublished: 2026-12-11T14:18:05.691Z
cuid: cmxj2mbyl000108jt3wly515m
slug: ch-ng-4-m-t-ph-p-chia-c-th-n-i-d-i

---

## Ô trống trong bảng

Sáng thứ Ba, 03-02-2026, Minh gửi cho tôi một ảnh chụp màn hình của bảng dossier. Ba dòng F-07, F-12 và F-19 vẫn nằm đó, nhưng cột mới mà Linh yêu cầu—`source_group`—trống cả ba.

“Em tìm trong export rồi,” Minh nói khi chúng tôi đứng cạnh bảng trắng. “Có `image_id`, có thời gian ghi file, nhưng không có `object_id`. Ghi chú về lần đổi gá và đèn chỉ nằm trong tin nhắn cũ.”

Tôi đã định viết vào đầu bảng: *có thể leakage*. Linh đặt bút xuống trước khi tôi kịp làm vậy.

“Leakage của cái gì, Sơn? Ảnh mới, vật thể mới, hay lô mới?”

Câu hỏi khiến tôi xóa hai chữ vừa viết. Chúng tôi đã dành ba chương để không gọi một ca là false negative khi thiếu reference label, prediction và decision rule. Bây giờ cũng không thể gọi một phép chia là sai trước khi biết nó đang cố đo điều gì.

## Ảnh không phải lúc nào cũng là đơn vị độc lập

Một ảnh là đơn vị lưu trữ. Nó chưa chắc là đơn vị độc lập để lấy mẫu.

Giả sử một sản phẩm được chụp bốn góc. Bốn tệp có thể khác pixel nhưng cùng chia sẻ hình dạng vật lý, nền, ánh sáng, gá, thời điểm và nhãn. Nếu ba ảnh vào train và ảnh thứ tư vào validation, validation đang hỏi: “Mô hình xử lý một góc nhìn mới của nhóm đã gặp một phần ra sao?” Câu hỏi khác hẳn: “Mô hình xử lý một vật thể chưa từng xuất hiện ra sao?”

Gọi là **group** khi ta gom các quan sát có chung đơn vị nguồn liên quan tới mục tiêu triển khai: vật thể, lô, phiên chụp, bệnh nhân, site hoặc một đơn vị khác. Gọi là **dependence** khi biết một quan sát làm thay đổi thông tin ta có về quan sát kia. Dependence không tự động là lỗi phần mềm. Nó trở thành vấn đề khi phép chia giả định các ảnh độc lập trong khi target population lại là nhóm mới.

Đây là chỗ từ **estimand** hữu ích. Estimand là đại lượng mà phép đo nhắm tới, kèm quần thể, đơn vị và điều kiện. Random image split có thể nhắm tới ảnh mới từ một pool nơi group đã xuất hiện trong train. Group-aware split nhắm tới ảnh thuộc group chưa thấy. Time-aware split nhắm tới dữ liệu sau một mốc thời gian. Ba phép đo có thể đều đúng, nhưng trả lời ba câu hỏi triển khai khác nhau.

Train dùng để fit tham số. Validation thường được dùng để chọn checkpoint, hyperparameter hoặc threshold. Test chỉ nên được dùng cho đánh giá cuối theo protocol đã khóa. Nếu nhìn validation nhiều lần rồi sửa quyết định, con số không còn là một quan sát độc lập của lựa chọn đó nữa. Điều quan trọng không phải thuộc lòng ba tên tập, mà là ghi rõ population và protocol cạnh mọi metric.

## Một probe nhỏ, không phải benchmark

Tôi muốn một ví dụ có thể kiểm tra bằng tay, nhưng không muốn dùng dữ liệu dự án. Vì vậy tôi đọc artifact harness cục bộ mà nhóm đã chạy: Python standard library, CPU, 48 record hard-code, 12 group, mỗi group bốn ảnh. Mỗi ảnh mang một fingerprint nhóm và nhãn của group. Đây là input mô phỏng; lần chạy là observed harness evidence, không phải quan sát dự án.

Predictor trong probe không phải CNN hay Swin. Nó chỉ làm việc sau: nếu fingerprint của group đã thấy trong train, trả lại nhãn đã nhớ; nếu chưa thấy, dùng nhãn đa số của train. Với random image split, 7 group giao giữa train và test; cả 12 fingerprint test đều đã xuất hiện trong train. Lookup đạt 12/12. Với group-aware split, G10–G12 được giữ nguyên ở test, không có group overlap; predictor chỉ đúng 4/12 khi rơi về nhãn đa số. Các số này là kết quả quan sát của harness trên dữ liệu mô phỏng, không phải accuracy hay leakage rate của dự án.

Điều probe cho thấy không phải “group-aware luôn tốt hơn”. Nó cho thấy một predictor có thể trông hoàn hảo khi được phép nhớ dấu vết group, và cùng predictor đó thất bại khi target là group chưa biết. Hai split dùng 36 ảnh train và 12 ảnh test nhưng estimand đã đổi.

Một cách mô tả bằng ký hiệu là:

$$
\hat{m}_{image}=\frac{1}{|T|}\sum_{i\in T} \mathbf{1}[\hat y_i=y_i],
$$

trong đó test image có thể thuộc group đã xuất hiện trong train; còn group-aware đặt điều kiện `group(T) ∩ group(train) = ∅`. Công thức trung bình không đổi, nhưng tập mục tiêu và quan hệ giữa các mục tiêu đổi. Vì vậy không thể nhìn hai accuracy rồi kết luận một con số “thật” hơn nếu chưa nói deployment cần ảnh mới hay group mới.

Probe cũng có giới hạn. Fingerprint ở đây hoàn hảo, nhãn cố định theo group và fallback rất đơn giản. Dữ liệu thật có thể có nhiều mức tương quan, group definition sai, group size không đều hoặc shift theo camera. Probe chứng minh một cơ chế có thể xảy ra; nó không chứng minh cơ chế đó đã xảy ra trong hệ thống hư cấu.

## Truy nguồn trước khi buộc tội

Từ bảng ấy mới có thể kiểm tra overlap: group nào xuất hiện ở train và validation, fingerprint nào có quan hệ gần trùng, split được tạo trước hay sau khi xem các ca tranh chấp. Nếu deployment thật sự lặp lại cùng vật thể, group-aware theo vật thể có thể đo sai mục tiêu. Nếu deployment luôn gặp lô mới, random image split có thể quá lạc quan. Nếu dữ liệu tiến theo thời gian, timestamp và quy tắc cắt mốc mới là điều cần khóa.

Minh phản đối: “Cùng camera đâu có nghĩa cùng vật thể.”

“Đúng,” Linh nói. “Nên ta không gán group từ cảm giác. Ta định nghĩa group, truy join key, rồi báo cáo phần không nối được.”

Tôi thêm một kiểm tra âm tính: nếu không có overlap, quay lại giả thuyết về ánh sáng, nhãn, threshold và pipeline. Nếu không có manifest đủ để join, kết luận là *inconclusive*, không phải “không leakage”.

## Quyết định tạm thời

Buổi chiều, An hỏi chúng tôi có đổi CNN sang Swin trong sprint này không. Tôi trả lời bằng checklist thay vì tên model:

- Khóa deployment unit: ảnh, vật thể, lô, phiên hay thời gian.
- Ghi population và split rule cạnh metric.
- Giữ nguyên preprocessing, checkpoint policy, threshold và evaluation unit khi so các split.
- Chỉ gọi một ca là false negative khi có reference label, prediction/run và decision rule.

Chưa có bằng chứng dự án bị leakage. Chưa có lý do dùng validation hiện tại để chọn Swin. Quyết định D001—chưa đổi kiến trúc—vẫn giữ nguyên; việc cần làm tiếp theo là truy manifest và khóa task output, positive unit cùng metric.

Rời phòng họp, tôi nhìn lại ô `source_group` còn trống. Một phép chia không nói dối chỉ vì nó cho con số cao; nó nói dối khi chúng ta quên hỏi con số đang đại diện cho ai. phần đang xét sẽ phải trả lời một câu hẹp hơn nhưng khó tránh hơn: “tốt” nghĩa là tốt trên đơn vị nào, với cái giá nào khi bỏ sót?
