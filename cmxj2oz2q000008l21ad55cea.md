---
title: "Chương 6: Biên bản điều tra"
datePublished: 2026-12-11T14:20:08.970Z
cuid: cmxj2oz2q000008l21ad55cea
slug: ch-ng-6-bi-n-b-n-i-u-tra

---

## Dấu tích không cùng loại

Sáng thứ Năm, 05-02-2026, tôi mở thư mục điều tra để chuẩn bị biên bản cho An. Có ba dòng nằm cạnh nhau: tin nhắn hư cấu “validation vẫn tốt”, output của harness ở chương trước, và một mảnh config chưa nối được với request hay checkpoint nào.

Minh nhìn qua vai tôi. “Gộp vào mục đã kiểm tra đi. Ít nhất mình có tiến triển.”

Linh kéo ghế lại. “Dấu kiểm đó xác nhận source, một lần chạy, hay chỉ xác nhận chúng ta đã nhìn thấy nó?”

Tôi chưa trả lời. Ba dòng đều trông cụ thể, nhưng một dòng là lời kể, một dòng là output thật của một run trên input dựng sẵn, còn dòng cuối chỉ là candidate artifact. Nếu ghi chung, chúng tôi sẽ biến suy luận thành quan sát trước khi kịp kiểm tra.

## Một giả thuyết phải có đường bị bác bỏ

Linh không cho chúng tôi bắt đầu bằng model. Cô viết lên bảng:

> Nếu cơ chế M đúng trong population P với protocol Q, phép thử T phải quan sát dấu hiệu S dưới control C. Nếu S không xuất hiện, hạ mức tin cậy của giả thuyết; nếu T không đủ phân biệt, ghi `inconclusive`.

Đây không phải công thức biến suy luận thành sự thật. Nó buộc người viết phải nói trước dấu hiệu nào có thể làm mình đổi ý.

Chúng tôi lập hypothesis ledger:

| Mã | Giả thuyết | Observable | Test/control | Falsifier | Trạng thái |
|---|---|---|---|---|---|
| H-data | Capture/transform tạo khác biệt | tensor contract lệch theo source | source-linked input, transform cố định | tensor khớp dưới control | chưa chạy |
| H-label | Reference label/taxonomy không ổn định | disagreement theo policy/version | adjudication record | label policy nhất quán | chưa rõ |
| H-split | Group/time dependence | overlap hoặc shift có cấu trúc | split manifest | không overlap dưới định nghĩa đã khóa | chưa chạy |
| H-threshold | Cùng score nhưng decision rule khác | confusion counts đổi theo `t` | threshold sweep trên tập chọn riêng | protocol không cho phép so | chưa chạy |
| H-model | Architecture/optimization là nguyên nhân | khác biệt sau mọi control | controlled model comparison | control không giữ được | chưa chạy |

Các giả thuyết có thể cùng đúng. Một phép chạy không cho thấy H-model không có nghĩa H-data sai. Nếu metadata thiếu, kết luận đúng có thể chỉ là `inconclusive`.

## Control để không đổ lỗi nhầm

Một controlled comparison không chỉ ghi tên hai model. Nó phải giữ input/source, split manifest, transform version, task unit, label policy, threshold policy, compute budget, seed, environment và command. Nếu đổi model cùng lúc với preprocessing và checkpoint, chênh lệch cuối cùng không có một nguyên nhân duy nhất.

Control âm có thể là permutation label hoặc input được thiết kế không chứa tín hiệu mục tiêu; control dương là tín hiệu đã biết để kiểm tra harness. Cả hai phải được ghi là control, không được biến thành dữ liệu vận hành. Không thấy khác biệt cũng chưa chứng minh không có nguyên nhân nếu sample, power hoặc phép đo chưa đủ.

Minh hỏi: “Vậy phải khóa mọi thứ trước khi chạy à?”

“Khóa những thứ cần để diễn giải,” Linh nói. “Còn cái chưa khóa thì ghi là chưa rõ, không giấu nó trong chữ ‘baseline’.”

## Tái lập không phải lời hứa bitwise

Chúng tôi phân biệt hai câu hỏi. **Repeatability** ở đây là cùng setup và người chạy lặp lại có cho output tương tự hay không. **Reproducibility** rộng hơn: người khác có đủ source, code/config, environment và protocol để kiểm tra cùng kết quả hay không. Đây là cách dùng trong biên bản này, không phải tuyên bố rằng mọi ngành dùng hai từ hoàn toàn giống nhau.

Tôi mở harness của chương này. Script standard library dùng mười hai record số nguyên được dựng sẵn, cố định bốn record làm test, chạy cùng seed/config hai lần rồi hash JSON chuẩn hóa. Cùng seed tạo ra stdout byte-identical; seed khác tạo digest khác. Đây là kết quả quan sát trên input mô phỏng, không phải chứng minh dự án có thể tái lập hay model ổn định.

Điểm quan trọng nằm ở hồ sơ quanh output: command, môi trường, stderr, exit status và hash được lưu cùng artifact. “PASS” của assertion chỉ chứng minh script hoàn thành điều kiện đã viết; nó không chứng minh giả thuyết khoa học, không chứng minh split đúng và không biến record mô phỏng thành project evidence.

## Biên bản có thể nói “chưa biết”

An đến trước giờ chốt. “Biên bản này cho tôi quyết định đổi model chưa?”

“Chưa,” tôi nói. “Nó cho ta biết điều kiện để một baseline sau đó có thể được so sánh.”

Minh nhận việc chuẩn bị artifact cho baseline ở chương sau. Linh giữ quyền duyệt falsifier và schema evidence. Huy vẫn chưa có model-boundary trace; chúng tôi không cho anh biết một kết quả chưa tồn tại. An nhận một mốc có điều kiện thay vì phần trăm được bịa.
