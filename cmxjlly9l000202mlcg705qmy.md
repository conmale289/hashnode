---
title: "Chương 31: Từ phân loại sang kiểm tra"
datePublished: 2026-12-11T23:09:40.654Z
cuid: cmxjlly9l000202mlcg705qmy
slug: ch-ng-31-t-ph-n-lo-i-sang-ki-m-tra

---

Sáng thứ ba, An gửi lại cho tôi một ảnh chụp bảng trắng của ngày hôm trước. Ở giữa bảng là mũi tên tôi đã gạch đi: `validation score → Swin?`. Bên dưới, bằng bút xanh, tôi viết ba ô mới: **đơn vị — endpoint — budget**.

“Em cần một câu trả lời để nói với vận hành,” An nhắn. “CNN hay Swin tốt hơn?”

Minh đang mở một export cũ trên màn hình. Cột cuối chỉ có `pass` hoặc `fail`, mỗi dòng là một crop. Anh nói: “Nếu chỉ cần chặn sản phẩm lỗi thì phân loại là đủ. Cho một score, đặt threshold, xong.”

An không nhìn vào score. Cô phóng to một ảnh minh họa trong cuộc trao đổi hư cấu với người vận hành: cùng một tấm ảnh có hai vùng nghi ngờ ở hai vị trí khác nhau.

“Nếu máy nói fail,” cô hỏi, “người ta phải nhìn ở đâu để sửa?”

Minh im lặng. Cái `fail` cấp ảnh có thể ngăn một sản phẩm đi tiếp, nhưng nó không nói vùng nào cần lau, kiểm tra hay loại bỏ. Huy, đang chờ ở cuộc gọi, hỏi ngay câu khác: “Nếu trả thêm box hoặc mask, payload và failure state sẽ đổi. Tôi chưa có output contract để đo latency hay memory.”

Linh mở sổ. “Vậy đừng bắt đầu bằng model. Bắt đầu bằng việc hệ thống phải trả lời câu hỏi nào.”

Tôi viết lên bảng bốn dòng: `có gì trong ảnh?`, `ở đâu có từng vật thể?`, `pixel nào thuộc vùng cần kiểm tra?`, và `cần cả chuỗi output?` Tên gọi “kiểm tra bề mặt” không trả lời được dòng nào. Đó là anomaly của buổi sáng: tên của công việc rộng hơn đầu ra mà một quyết định vận hành cần.

## Một ảnh, ba hợp đồng

Hãy gọi một đơn vị đã được xác định rõ là $x$. Nó có thể là ảnh đầy đủ, crop, vật thể, lô hoặc phiên chụp; ở thời điểm này nhóm chưa biết đơn vị độc lập của dự án là gì. Classification học một hàm tạo ra nhãn hoặc điểm số cho $x$:

$$
f(x) \rightarrow (\hat y, s),
$$

trong đó $\hat y$ là lớp dự đoán và $s$ là score. Với bài toán nhị phân, quyết định vận hành thường có dạng $s \ge t$, nhưng $t$ không phải thuộc tính tự nhiên của model. Nó là một phần của decision rule và phải được chọn trên population, split và chi phí lỗi đã đăng ký. Một score không có threshold, positive unit và trạng thái `invalid/unknown` chưa phải một hợp đồng hoàn chỉnh.

Classification có thể trả lời “đơn vị này thuộc lớp nào?” Nó không tự trả lời “vùng nào trong đơn vị tạo ra nhãn đó?”. Một ảnh có hai vùng lỗi vẫn có thể chỉ sinh ra một nhãn `defect`, và một nhãn đúng cấp ảnh vẫn có thể không hành động được nếu người vận hành cần vị trí.

Detection thay đổi đầu ra thành một tập có số phần tử biến thiên:

```text
{ class, score, box }_1, { class, score, box }_2, ...
```

Mỗi `box` phải có quy ước: tọa độ tuyệt đối hay chuẩn hóa, biên inclusive hay half-open, xử lý vật thể chạm mép, bị che hoặc bị cắt, và cách biểu diễn “không phát hiện”, “ảnh không hợp lệ” hay “chưa đủ thông tin”. Nhãn cũng phải có `instance_id` hoặc một quy tắc để nói hai box cùng trỏ đến một vật thể hay hai vật thể khác nhau.

Detection vì vậy có thể hỗ trợ câu hỏi “ở đâu có từng vật thể?” Nhưng box chỉ là hình chữ nhật. Nó có thể quá thô với một vết mảnh, vùng chồng lấn hoặc lỗi chiếm một phần nhỏ của vật thể. Một prediction được xem là khớp ground truth cũng cần quy tắc matching, thường dựa trên độ chồng lấn hình học đã đăng ký; không thể lấy một con số IoU bất kỳ rồi gọi đó là tiêu chuẩn của mọi detector.

Segmentation đi sâu hơn: thay vì một box, model tạo nhãn theo pixel hoặc một mask cho từng instance. Với semantic segmentation, mỗi pixel thuộc một class; hai vùng cùng class có thể không được tách thành hai instance. Với instance segmentation, mỗi object có class, score và mask riêng. Hợp đồng lúc này phải khóa kích thước mask, mapping class-index, `void/ignore`, biên mơ hồ, vùng ngoài phạm vi và chính sách overlap.

Linh khoanh `mask` trên bảng. “Nếu diện tích hay đường biên quyết định bước sửa chữa, box chưa đủ. Nhưng mask cũng không tự nhiên tốt hơn. Nó đòi hỏi nhiều công gán nhãn hơn, và mỗi pixel ở biên cần một quy tắc.”

Những phân biệt này là kiến thức kỹ thuật, không phải phát hiện về dự án. Nguồn Swin v1 mô tả các biểu diễn phân cấp và khả năng kết nối với các framework dự đoán dày như FPN hoặc U-Net, nhưng điều đó chỉ cho biết một hướng thiết kế có thể dùng; nó không chứng minh F-19 cần dense prediction hay Swin sẽ thắng CNN. Các bảng COCO và ADE20K trong cùng bài là kết quả của dataset, framework, checkpoint, recipe và phần cứng của bài báo; chúng không thể trở thành số đo Chronicle.

## Vì sao nhiều tỉ lệ chưa phải một detector

Minh hỏi: “Nếu cần box hoặc mask thì feature pyramid giải quyết phần đó à?”

“Nó cung cấp nguyên liệu,” tôi nói, “không tự cung cấp hợp đồng.”

Trong một backbone phân cấp, ta có thể nhận các feature map:

```text
P2: (B, C2, H/4,  W/4)
P3: (B, C3, H/8,  W/8)
P4: (B, C4, H/16, W/16)
P5: (B, C5, H/32, W/32)
```

Các ký hiệu trên là shape minh họa, **SIMULATED / NOT PROJECT DATA**. $B$ là batch, $(H,W)$ là kích thước không gian đầu vào, $C_l$ là số kênh và stride là tỷ lệ giảm độ phân giải. Mức có stride nhỏ giữ nhiều chi tiết vị trí hơn; mức có stride lớn thường mang trường nhìn và ngữ nghĩa rộng hơn. Một vết nhỏ có thể biến mất nếu chỉ dùng feature quá thô, trong khi chỉ dùng feature nông có thể thiếu ngữ cảnh để phân biệt lỗi với nền.

Một feature pyramid kiểu top-down thường chiếu các mức về số kênh tương thích bằng lateral projection, phóng to mức sâu hơn rồi hợp nhất với mức nông hơn. U-Net cũng dùng ý tưởng nối skip giữa encoder và decoder. Nhưng muốn gọi đó là đầu ra dùng được, ta phải ghi cụ thể stage nào nối vào head, interpolation và padding ra sao, target được biến đổi cùng ảnh thế nào, và output cuối có shape gì.

Swin v1 tạo biểu diễn phân cấp bằng patch merging: số token giảm khi đi sâu và độ sâu kênh tăng; bài báo nêu đó là lý do kiến trúc có thể cung cấp các mức cho dense prediction. Tuy vậy, một backbone có nhiều stage chưa phải detector hay segmenter. Nếu phía sau chỉ có global pooling và classifier thì output vẫn là classification. Cụm từ “multi-scale” không được phép thay thế cho sơ đồ head/decoder và tensor contract.

Huy vẽ ba payload cạnh nhau:

```text
classification:       (B, K)
detection:             N biến thiên × (class, score, x1, y1, x2, y2)
semantic segmentation: (B, K, H_out, W_out)
instance segmentation: N biến thiên × (class, score, box, mask)
```

“Tôi cần cả `no_detection`, `invalid_input` và `insufficient_information`,” anh nói. “Nếu tất cả bị ép thành score bằng không, downstream sẽ không biết đó là không có lỗi hay service không thể kết luận.”

Tôi ghi bên cạnh: **output shape là đề xuất, chưa phải shape pipeline**. Chúng tôi chưa có checkpoint, graph hay manifest để điền các giá trị thực tế.

## Annotation đi trước loss

Minh mở danh sách crop. “Nhưng chúng ta đã có nhãn pass/fail ở vài nơi.”

“Nhãn gắn với ảnh, crop hay vật thể?” Linh hỏi.

Minh nhìn tên file rồi dừng lại. Tên file không cho biết hai crop có xuất phát từ cùng một vật thể hoặc cùng một phiên chụp. Một nhãn cấp crop không thể tự biến thành box; càng không thể tự biến thành mask. Chúng tôi để trường đó là `unknown`.

Annotation contract tối thiểu nên có `sample_id`, `source_unit_id`, `group_id`, geometry ảnh, task, taxonomy version, label unit, class, `instance_id` nếu có, box hoặc mask nếu có, `uncertain`, `ignore`, `out_of_scope`, visibility, provenance annotator, adjudication status và hash của annotation. Đây là schema cần đăng ký, không phải tuyên bố rằng dự án đã có các trường ấy.

Với classification, phải nói rõ single-label hay multi-label, label là cấp ảnh hay crop, và “không chắc” có được phép đi vào training/evaluation không. Với detection, phải khóa class map, box convention, object bị che/cắt, crowd và duplicate policy. Với segmentation, phải khóa kích thước mask, ignore value, biên và instance ID. Nếu nhiều người gán nhãn, cần đăng ký consensus hoặc label distribution trước khi xem test prediction.

Nghiên cứu về annotation không đồng nhất và nhãn mơ hồ biện minh cho việc audit nhiều phán đoán, lỗi và subjectivity. Nó không chứng minh nhãn Chronicle đang nhiễu. Vì vậy Linh không điền một tỷ lệ agreement tưởng tượng và cũng không gọi bất kỳ ca nào là model false negative.

Loss nối với target, còn metric nối với quyết định. Với single-label classification, cross-entropy là một khung thường gặp; với multi-label, sigmoid/BCE là một khung khác. Detection thường tách thành phần phân loại và hồi quy box, nhưng assignment positive/negative, box parameterization, IoU hoặc quality rule và normalization phải được chỉ rõ. Segmentation có thể dùng per-pixel classification và một thành phần nhạy với vùng/biên, nhưng `Dice loss` trong training không tự đồng nghĩa với Dice score trong evaluation. Những khung này là lựa chọn thiết kế cần nguồn và protocol cụ thể; hiện chưa có nguồn chuyên biệt để chọn một công thức canonical cho dự án.

Metric cũng phải đi theo task. Classification cần khóa positive unit, threshold, macro/micro/weighted averaging và aggregation theo group. Detection cần khóa một prediction có được match một ground truth hay không, ngưỡng hoặc dải IoU, averaging theo class, crowd/ignore và giới hạn số prediction. Segmentation cần khóa pixel nào được tính, background, void/ignore, macro hay micro và boundary convention. Một mAP hay mIoU thiếu các điều kiện ấy không đủ để so hai model.

Tôi viết một dòng dưới bảng: **loss thấp không phải endpoint; metric cao không tự là utility**. Nếu người vận hành cần biết vị trí để sửa, accuracy cấp ảnh có thể che mất lỗi định vị. Nếu chỉ cần chặn sản phẩm, mask chi tiết có thể làm tăng công annotation và payload mà không đổi quyết định. Đó là trade-off của task và action, chưa phải lợi thế của CNN hay Swin.

## Một kiểm tra nhỏ, và ranh giới của nó

Để tránh lẫn ba schema trong lúc bàn, chúng tôi có một kiểm tra cục bộ không phụ thuộc thư viện. Script nhận các field name được viết tay cho classification, detection và segmentation, rồi kiểm tra identity, failure state, geometry riêng của task và sự khác biệt giữa ba contract. Lần chạy kết thúc với exit status 0 và `all_checks_pass: true`. Đây là **OBSERVED LOCAL SYNTHETIC CHECK**, không phải project benchmark. Nó chỉ chứng minh rằng các schema mô phỏng thỏa các assertion do chính schema đặt ra. Nó không nói task nào phù hợp, annotation nào đúng, model nào tốt, hay accuracy, recall, IoU, Dice, latency, memory và throughput là bao nhiêu. Việc chọn validation policy cũng phải khóa trước; không được dùng test set để chọn mô hình rồi gọi kết quả độc lập. Transform đầu vào cần được đăng ký rõ kênh, hình học, nội suy, range và normalization trước khi so sánh.

Huy gật đầu. “Vậy check này là cổng hình thức trước khi chạy, không phải bằng chứng để mở comparison.”

“Đúng,” tôi nói. “Và nó cũng không biến feature pyramid, loss hay metric thành thứ đã có trong pipeline.”

## Đóng câu hỏi “CNN hay Swin?”

An gọi cho người vận hành. Cô không hỏi “model nào tốt hơn”, mà hỏi: “Khi thấy lỗi, anh cần biết có lỗi hay cần biết sửa ở đâu?” Câu trả lời trong cảnh hư cấu chưa được chốt thành yêu cầu dự án. Nó chỉ cho thấy câu hỏi downstream phải đứng trước bảng model.

Tôi lập ma trận điều tra:

| Nếu quyết định cần | Contract tối thiểu cần xác nhận | Cổng tiếp theo |
|---|---|---|
| pass/fail hoặc triage tổng thể | đơn vị label, taxonomy, threshold, uncertain/invalid | mở classification protocol sau khi khóa split/group |
| biết lỗi ở đâu và đếm từng instance | class, box convention, instance, matching, ignore | thiết kế detection head và metric riêng |
| biết diện tích, hình dạng hoặc vùng sửa | mask geometry, biên, void/ignore, overlap | lập annotation budget và segmentation protocol |
| nhiều bước liên tiếp | lineage giữa các head, contract và metric riêng cho từng bước | đăng ký estimand multi-stage, không trộn score |

Linh khóa test set. Minh nhận việc truy xem nhãn hiện tại gắn với crop hay source object. Huy chờ payload và failure policy trước khi viết deployment harness. An mang về câu hỏi cho vận hành. Tôi gạch lần nữa dòng `CNN hay Swin?` và viết ba dòng mới:

```text
task       = unknown
annotation = proposed
action     = cần xác nhận
```

Chúng tôi chưa chạy model nào. Chưa có lý do để chọn CNN, cũng chưa có lý do để chọn Swin. Điều đã thay đổi chỉ là câu hỏi đã trở nên có thể kiểm tra: trước khi so architecture, phải biết hệ thống cần trả về một nhãn, một tập box, một mask, hay một chuỗi output; phải biết annotation nào làm căn cứ; và phải biết hành động nào mà metric đại diện. Câu trả lời vận hành vẫn chưa có. Nhưng lần này, chúng tôi biết chính xác vì sao chưa thể bịa ra nó.
