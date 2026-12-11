---
title: "Chương 5: Con số “tốt” nghĩa là gì?"
datePublished: 2026-12-11T14:19:03.546Z
cuid: cmxj2nknf000002msdp2lc5e3
slug: ch-ng-5-con-s-t-t-ngh-a-l-g

---

## Một chữ tốt đứng một mình

Sáng thứ Tư, Minh gửi vào nhóm một dòng ngắn: “Validation vẫn tốt, chắc chưa cần đổi model.”

Tôi đọc nó hai lần. Sau , chúng tôi đã biết chữ *validation* có thể trỏ tới những quần thể khác nhau nếu phép chia không khóa theo vật thể, lô hay phiên. Nhưng tôi vẫn gần như bấm biểu tượng đồng ý. Một con số tốt thường khiến cuộc họp ngắn đi.

Linh không để cuộc họp ngắn như vậy.

“Tốt cho quyết định nào?” cô hỏi.

Minh mở laptop. “Cho việc máy báo đạt hay không đạt.”

“Ở cấp ảnh, cấp vật thể, hay cấp vị trí lỗi?”

Chúng tôi không thiếu công thức. Chúng tôi thiếu điều kiện để công thức có nghĩa.

## Bốn ô trước khi có phần trăm

Giả sử một đơn vị đánh giá đã được khóa: có thể là một ảnh, một vật thể hoặc một vùng lỗi. Ta cũng đã có reference label, chọn positive class và quy tắc biến score thành quyết định. Khi đó mỗi đơn vị rơi vào một trong bốn ô:

| Reference / quyết định | Âm | Dương |
|---|---:|---:|
| Âm | TN | FP |
| Dương | FN | TP |

Theo quy ước API được lưu trong hồ sơ, hàng là nhãn thật/reference và cột là nhãn dự đoán. `TP` là dương được phát hiện; `FN` là dương theo reference nhưng bị quyết định âm; `FP` là cảnh báo dương không khớp reference; `TN` là âm được loại đúng.

Từ bốn số đó, các tỷ lệ quen thuộc trả lời những câu khác nhau:

$$
\text{accuracy}=\frac{TP+TN}{TP+TN+FP+FN}
$$

$$
\text{precision}=\frac{TP}{TP+FP},\qquad
\text{recall}=\frac{TP}{TP+FN},\qquad
\text{specificity}=\frac{TN}{TN+FP}.
$$

Recall là tỷ lệ bắt được các đơn vị dương theo reference; specificity là tỷ lệ loại đúng các đơn vị âm; precision hỏi trong các cảnh báo dương có bao nhiêu đúng theo reference. Tài liệu scikit-learn 1.6.1 định nghĩa recall bằng `TP/(TP+FN)` và cho phép chỉ rõ `pos_label` cùng kiểu averaging.

Không tỷ lệ nào tự biết positive class là gì. Không tỷ lệ nào xác minh reference label. Không tỷ lệ nào tự chọn threshold hay nói một báo động giả tốn bao nhiêu phút của người vận hành. Vì vậy một bảng metric không thể đứng trước bảng định nghĩa nhiệm vụ.

## Threshold là chính sách

Model thường xuất một score `s(x)`, không phải một quyết định cuối cùng. Quy tắc đơn giản nhất là:

$$
\hat y=\mathbf{1}[s(x)\ge t],
$$

trong đó `t` là threshold. Giữ nguyên score nhưng đổi `t` có thể chuyển một số đơn vị từ âm sang dương. Khi đó TP, FN, FP và TN đổi theo; precision, recall và specificity cũng đổi.

Linh vẽ một đường ngang trên bảng score. “Threshold không phải thuộc tính bất biến của model,” cô nói. “Nó là chính sách nối score với hành động.”

Nếu bỏ sót một lỗi nghiêm trọng hơn nhiều so với gọi nhầm một sản phẩm đạt, threshold có thể cần thấp hơn. Nhưng đó chưa phải lệnh “ưu tiên recall” chung chung. Ta phải biết positive unit, reference-label policy, workload kiểm tra lại, prevalence và người chịu trách nhiệm cho chi phí.

Để nhìn thấy cơ chế mà không đụng dữ liệu dự án, tôi đọc artifact của một harness cục bộ. Script Python standard library chạy trên tám nhãn và score được hard-code; đó là dữ liệu mô phỏng. Lần chạy thật của harness thành công trên máy cục bộ, nhưng chỉ là observed harness evidence.

| Threshold | TP | FN | FP | TN | Precision | Recall | Specificity |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.50 | 3 | 1 | 2 | 2 | 0.6000 | 0.7500 | 0.5000 |
| 0.70 | 2 | 2 | 1 | 3 | 0.6667 | 0.5000 | 0.7500 |

Ở ngưỡng 0.70, precision và specificity tăng trong ví dụ này, còn recall giảm. Không có điều gì trong hai hàng nói rằng 0.70 tốt hơn 0.50 cho dự án; cả hai đều chỉ mô tả tám trường hợp được dựng sẵn. Kết quả quan sát này được đăng ký là E056, còn nhãn và score là E057.

Một triển khai tối thiểu có thể là:

```python
pred = score >= threshold
tp = sum(y == 1 and p for y, p in zip(labels, pred))
fn = sum(y == 1 and not p for y, p in zip(labels, pred))
fp = sum(y == 0 and p for y, p in zip(labels, pred))
tn = sum(y == 0 and not p for y, p in zip(labels, pred))
```

Đoạn code chỉ có ý nghĩa sau khi `labels` là reference labels cho cùng evaluation unit và `score` đến từ run/checkpoint đã truy được. Nếu không, phép đếm vẫn chạy nhưng không phải bằng chứng về hệ thống.

## Vì sao accuracy có thể ru ngủ

Minh hỏi: “Nếu accuracy cao thì chẳng phải ít lỗi sao?”

“Không nếu lớp dương hiếm,” Linh trả lời.

Nếu 99 trong 100 đơn vị là âm, một bộ phân loại luôn trả âm đạt 99% accuracy nhưng recall của lớp dương bằng 0. Đây không phải nghịch lý; accuracy đã cho lớp đa số quyền quyết định gần như toàn bộ tổng số. Macro average cho các lớp trọng số ngang nhau, còn weighted average theo support có thể bị lớp đa số chi phối. Tài liệu recall của scikit-learn cũng nêu các kiểu averaging này và lưu ý weighted recall trùng với accuracy.

Vì thế khi Minh viết “validation tốt”, chúng tôi cần biết ít nhất: positive class là gì, prevalence hoặc sampling frame là gì, metric nhị phân hay trung bình nhiều lớp, và split đang nhắm ảnh mới hay group mới. Một confusion matrix ở cấp ảnh không tự trả lời câu hỏi ở cấp vật thể.

## Calibration không phải threshold

Score 0.8 có thể được dùng để xếp hạng: các đơn vị có score cao hơn được kiểm tra trước. Nhưng nếu gọi nó là xác suất, ta đang hỏi câu khác: trong nhiều đơn vị có score gần 0.8, tỷ lệ dương theo reference có gần 0.8 không?

Trong ví dụ sư phạm này, chúng tôi gọi việc so score trung bình với tỷ lệ dương quan sát trong từng bin là một kiểm tra calibration thô; nó khác phép thresholding đang biến cùng score thành hành động nhị phân. Cách dựng hai bin này chỉ mô tả phép tính trong harness, không thiết lập một định nghĩa hay phương pháp calibration tổng quát.

Harness còn tính Brier score `0.181875` và ECE hai-bin xấp xỉ `0.10`. Đây là số quan sát trên tám input mô phỏng; hai bin bằng nhau không phải một nghiên cứu calibration, không có khoảng bất định và không ước lượng operating point của dự án.

Tôi ghi vào checklist: chỉ kiểm tra calibration nếu nhóm cần diễn giải score như rủi ro hoặc phân bổ nguồn lực theo xác suất. Dù có calibration, chúng tôi vẫn phải giữ split theo deployment unit và protocol reference label. Calibration không sửa được leakage hay nhãn sai.

## Chi phí nằm ngoài ma trận

An tham gia cuộc họp vào buổi chiều. Cô không hỏi công thức. Cô hỏi: “Khi nào tôi được phép nói với bên vận hành rằng hệ thống đủ dùng?”

Linh viết một hàm chi phí tổng quát:

$$
\text{Cost}=c_{FN}FN+c_{FP}FP+c_{TN}TN+c_{TP}TP.
$$

An chốt thời hạn, không chốt phần trăm: trước khi chọn threshold, nhóm phải khóa task output, positive unit, reference-label protocol, population, split, threshold-selection set và cost owner. Minh nhận việc truy prediction/run và class counts. Linh chuẩn bị schema báo cáo. Tôi giữ D001: chưa đổi CNN sang Swin.

Trên màn hình, chữ “tốt” vẫn còn trong dòng chat. Bên cạnh nó bây giờ là sáu ô trống: đơn vị, positive class, reference label, threshold, population và protocol. Chúng tôi chưa có metric dự án, chưa có false negative đã xác minh và chưa có lý do dùng một kiến trúc mới để che một phép đo chưa định nghĩa.

phần đang xét sẽ không bắt đầu bằng một benchmark. Nó sẽ bắt đầu bằng câu hỏi khó chịu hơn: nếu người khác chạy lại phép đo, họ có nhận được cùng một điều không?
