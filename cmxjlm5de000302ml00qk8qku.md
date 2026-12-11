---
title: "Chương 33: FLOPs không phải thời gian"
datePublished: 2026-12-11T23:09:49.863Z
cuid: cmxjlm5de000302ml00qk8qku
slug: ch-ng-33-flops-kh-ng-ph-i-th-i-gian

---

![Sơ đồ phân tích các yếu tố memory-bound, compute-bound, batch và bảng so sánh độ phức tạp giữa CNN, ViT và Swin](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/e02cb63f-cb65-478f-a139-0bbf6d31bfc5.png)

*Phân tách độ phức tạp tính toán lý thuyết và ba nhóm yếu tố chi phối độ trễ thực tế khi đánh giá mô hình.*

An mở cuộc họp sprint bằng một câu hỏi tưởng như chỉ cần nhìn vào bảng tính.

“Nếu ứng viên Swin có ít FLOPs hơn CNN, ta có thể báo với bên vận hành rằng nó sẽ phản hồi nhanh hơn không?”

Minh đã mở sẵn hai cột. Một cột là số tham số, cột kia là MACs. Cậu kéo con trỏ qua một dòng rồi dừng lại.

“Em mới có con số lý thuyết,” Minh nói. “Chưa chốt checkpoint và cũng chưa biết chạy ở đâu.”

Huy ngả người về phía màn hình. “Chạy ở đâu là câu hỏi đầu tiên. Thiết bị nào, runtime nào, precision nào, batch bao nhiêu? Và em đang tính từ lúc nào đến lúc nào?”

Tôi nhìn sang An. “Response time” có thể là thời gian model xử lý một tensor đã nằm trên accelerator. Nó cũng có thể là thời gian đọc ảnh, decode, resize, copy lên thiết bị, suy luận, copy kết quả về và hậu xử lý. Hai con số ấy cùng mang đơn vị mili giây nhưng trả lời hai câu hỏi khác nhau.

Linh ghi lên bảng: **model-only**, **end-to-end**, **throughput**, **p50**, **p95**.

“Nếu chưa biết người vận hành cần một ảnh riêng lẻ hay một dòng ảnh theo lô,” cô nói, “thì chữ *nhanh* chưa có nghĩa đo được.”

An không cố điền vào chỗ trống. “Vậy hôm nay ta có thể nói gì?”

Tôi quay bảng tính lại. “Ta có thể định nghĩa phép đo. Ta chưa thể chọn model từ một con số FLOPs.”

## Một bảng tính có thể đúng mà vẫn chưa trả lời được câu hỏi

### Tham số, phép toán và byte không phải cùng một đại lượng

**Tham số (parameters)** là các giá trị học được trong graph. Với một convolution có kernel `k_h × k_w`, `C_in` kênh vào và `C_out` kênh ra, số trọng số thường là:

`k_h × k_w × C_in × C_out`,

cộng bias nếu lớp đó có bias. Với một lớp tuyến tính, phần trọng số là `C_in × C_out`, cũng có thể cộng bias. Cách đếm phải nói rõ có tính bias, affine parameters của normalization, embedding, head và các trọng số dùng chung hay không.

Con số này không cho biết chính xác bao nhiêu byte sẽ nằm trong bộ nhớ lúc chạy. Cùng một số tham số có thể được lưu ở `float32`, `float16` hoặc dạng lượng tử hóa. Khi suy luận còn có bản sao host/device, bộ đệm tạm và workspace của kernel. Khi huấn luyện lại có activation phục vụ backprop, gradient và trạng thái optimizer. Vì vậy “ít tham số hơn” chỉ là một mô tả về graph và lưu trữ theo một quy ước; nó không tự đồng nghĩa với “ít bộ nhớ đỉnh hơn”.

**MAC (multiply-accumulate)** và **FLOP** là cách kế toán công việc số học theo graph và shape. Một tài liệu có thể đếm một phép nhân cộng là một MAC; tài liệu khác gọi nó là hai FLOPs. Một phép tính còn có thể loại hoặc bao gồm bias, activation, normalization, softmax, reshape và copy. Nếu không ghi quy ước, hai con số cùng mang nhãn FLOPs có thể không so sánh được.

Ví dụ, một convolution tạo tensor đầu ra có `H_out × W_out × C_out` phần tử. Nếu mỗi phần tử dùng `k_h × k_w × C_in` MAC, số MAC cho một mẫu, bỏ qua bias, là:

`H_out × W_out × C_out × k_h × k_w × C_in`.

Đó là lượng phép toán được suy ra từ cấu hình. Nó chưa phải thời gian. Nó chưa tính trực tiếp số lần kernel được khởi chạy, dữ liệu phải di chuyển bao xa, layout có cần đổi hay không, accelerator có kernel tối ưu cho shape đó hay không, hay chương trình có phải đồng bộ giữa các phần hay không.

### Activation memory là câu chuyện về thời gian sống

Với một tensor có `B × elements` phần tử và `b` byte mỗi phần tử, ước lượng thô của tensor là:

`B × elements × b` byte.

Nhưng peak activation memory không phải tổng tĩnh của mọi tensor trong graph. Nó phụ thuộc tensor nào còn sống cùng lúc, nhánh residual giữ lại gì, attention tạo buffer nào, phép `permute` có tạo bản sao không, kernel yêu cầu workspace bao nhiêu, allocator giữ lại bao nhiêu và runtime có lưu intermediate cho backward hay không. Một ước lượng từ shape nên được ghi là **estimated activation bytes**; counter của allocator trong một lần chạy là một đại lượng khác, có phạm vi và định nghĩa riêng.

Đặc biệt, attention và window partition có thể thay đổi hình dạng trung gian dù số tham số của model không đổi. Một graph có ít tham số nhưng có tensor tạm lớn ở batch hoặc resolution đã chọn vẫn có thể chịu áp lực bộ nhớ. Ngược lại, một graph có nhiều tham số nhưng dùng kernel hợp nhất và layout thuận lợi có thể có hành vi khác. Chúng ta không được chọn một lời giải thích trước khi có workload và trace.

### FLOPs thấp không bảo đảm latency thấp

Latency là thời gian trôi qua của một request trong một boundary đã định nghĩa. Với **model-only**, boundary có thể bắt đầu khi input đã ở device và kết thúc khi output model sẵn sàng. Với **end-to-end**, boundary có thể bao gồm decode, preprocessing, host-to-device, model, device-to-host và postprocessing.

Một graph có ít FLOPs có thể chậm hơn trong một môi trường cụ thể nếu nó tạo nhiều kernel nhỏ, dùng layout chuyển đổi, đọc và ghi nhiều dữ liệu, hoặc rơi vào đường fallback của runtime. Một graph có nhiều FLOPs có thể dùng GEMM lớn được tối ưu tốt. Dtype, batch, compiler, driver, fusion, cache, launch overhead, synchronization và phần cứng đều có thể làm thay đổi quan hệ giữa kế toán graph và wall-clock. Đây là các giả thuyết cần kiểm tra trên workload đã khóa, không phải lời giải thích cho sự cố Chronicle hiện tại.

Các bảng throughput trong paper Swin hay metadata của thư viện có thể giúp ta đọc một architecture card. Chúng thuộc model, resolution, implementation, phần cứng và protocol của nguồn đó. Chúng không phải phép đo trên thiết bị Chronicle.

### Latency, throughput và phần đuôi của phân phối

**Throughput** là lượng công việc hoàn tất mỗi đơn vị thời gian, chẳng hạn samples/second, dưới batch và concurrency đã đăng ký. Nó không luôn là nghịch đảo của latency một request. Batching có thể tăng mức sử dụng phần cứng và throughput nhưng làm một request chờ lâu hơn; pipeline overlap có thể thay đổi sản lượng; queueing có thể làm p95 tăng dù thời gian model-only ổn định.

**p50** là trung vị của các mẫu theo protocol. **p95** là percentile thứ 95 của cùng phân phối. Cần ghi rõ mẫu là iteration hay request, có loại warmup không, cửa sổ đo là gì, concurrency và arrival pattern ra sao, percentile dùng phương pháp nào. p95 của một benchmark tuần tự khép kín không tự trở thành p95 của một dịch vụ có tải thực. Một số tối thiểu hoặc một mean duy nhất không thay thế được phân phối.

Một ví dụ hoàn toàn **MÔ PHỎNG / KHÔNG PHẢI DỮ LIỆU DỰ ÁN**: giả sử graph A được kế toán là 40 đơn vị FLOPs và graph B là 60 đơn vị. Nếu A cần nhiều lần launch và đọc lại buffer, ta có thể *giả định* A mất 1,8 ms còn B mất 1,2 ms trong một môi trường tưởng tượng. Hai số mili giây này chỉ minh họa khả năng logic; chúng không phải kết quả chạy, không đại diện cho CNN hay Swin, và không cho phép suy ra ranking nào của Chronicle. Muốn biến câu hỏi thành bằng chứng, ta phải chạy cùng boundary, cùng input, cùng precision, cùng device và lưu raw samples.

## Profiler giải thích một phép đo; nó không thay thế phép đo

Huy đề nghị tách hai việc. Trước hết là timing có overhead thấp để đo wall-clock theo boundary vận hành. Sau đó mới lấy một số iteration đã chọn để profiling operator/kernel.

Profiler có thể giúp tìm kernel nào chạy, tensor shape nào được dùng, copy hoặc `permute` nằm ở đâu, có synchronization hay idle gap không, allocation và peak live tensor xuất hiện thế nào, có fallback hay fusion không. Nhưng profiler thường có overhead và thay đổi lịch chạy. Vì thế phải ghi version và cấu hình profiler, phạm vi capture, warmup, stack/shape/memory flags và overhead quan sát được. Trace chẩn đoán không được trộn vào latency steady-state như thể nó là cùng một phép đo.

Ba lớp bằng chứng nên được đặt cạnh nhau:

1. **Graph accounting:** parameters, MACs/FLOPs và activation bytes ước lượng, với quy ước rõ.
2. **Operator/kernel trace:** thời gian, kernel, copy, allocation và memory activity trong run có profiling.
3. **Request measurements:** raw latency, p50, p95 và throughput trên boundary đã đăng ký.

Nếu một trace cho thấy layout conversion chiếm thời gian, ta có một lời giải thích cho run đó. Ta chưa có định luật cho mọi backend. Nếu profiler không thấy memory pressure, điều đó cũng chỉ có nghĩa là công cụ và phạm vi ấy chưa cho thấy tín hiệu; allocated, reserved và driver allocation có thể là các phạm vi khác nhau.

## Measurement contract cho phần cứng đích

Tôi thay bảng so sánh bằng một manifest có các ô bắt buộc:

| Nhóm | Cần khóa trước khi đo | Trạng thái Chronicle |
|---|---|---|
| Workload | task/output, input shape, layout, preprocessing, dtype, batch, concurrency | **UNKNOWN / NOT RUN** |
| Artifact | implementation/version, checkpoint hash, provenance, license, FLOP/MAC convention | **UNKNOWN / NOT RUN** |
| Environment | device, memory, OS, driver, framework/runtime/compiler, threads/streams | **UNKNOWN / NOT RUN** |
| Timing | warmup, synchronization, boundary, repetitions, raw samples, percentile method | **PROPOSED / NOT RUN** |
| Memory | allocated/reserved/workspace definitions, scope, precision, batch | **PROPOSED / NOT RUN** |
| Service | arrival/load model, deadline, failure rule, throughput unit | **UNKNOWN / NOT RUN** |

Protocol đề xuất gồm các bước sau.

1. Khóa deployment unit và output contract. Xác minh model implementation, checkpoint, transform và checksum; pretrained, random và các nhánh fine-tune phải là các manifest riêng.
2. Ghi chính xác hardware, accelerator, memory, OS, driver, runtime, compiler, thread/stream, precision và điều kiện clock/thermal nếu có thể quan sát.
3. Tách model-only khỏi end-to-end. Nếu câu hỏi là vận hành, ghi riêng preprocess, transfer, inference và postprocess.
4. Warm up theo rule đã đăng ký để loại startup, JIT và cache initialization khỏi steady-state; ghi số warmup và điều kiện synchronization.
5. Đo từng iteration/request trong số repetition đã định, lưu raw samples và metadata. Tính p50/p95 theo phương pháp đã ghi; throughput dùng cùng cửa sổ đo và đơn vị rõ.
6. Lặp lại qua session hoặc run độc lập khi cần đánh giá run-to-run variation. Lưu command, environment, exit status, model hash và checksum artifact.
7. Đo peak allocated, reserved và workspace theo định nghĩa runtime. Không gọi một con số activation tính từ shape là peak allocator memory.
8. Profile một cửa sổ riêng để chẩn đoán kernel và memory. Giữ trace cùng overhead và giới hạn diễn giải.

Phép kiểm tra tổng hợp cục bộ của chương này chỉ xác nhận rằng một fixture metadata có warmup, repetition, unit, boundary, p50/p95 method, điều kiện so sánh và trường `latency_source = measurement_required`. Artifact báo `all_checks_pass = true`, `checks = 11`, `performance_measured = false`. Đây là **observed local synthetic check**; nó không chạy model, không đọc project data, không đo phần cứng, không tạo latency, throughput, p50, p95, memory hay model ranking.

## Quay lại câu hỏi của An

Minh sửa tiêu đề cột từ “speed” thành “operation estimate”. Cậu thêm một ghi chú: “FLOPs chỉ có ý nghĩa cùng graph, shape và counting convention.”

Huy để trống các ô target device và runtime. “Khi nào có deployment contract, em mới điền hardware manifest. Nếu chưa, mọi con số latency đều là số của một câu hỏi khác.”

Linh gạch chân hai dòng: `p50/p95 của request` và `throughput ở batch/concurrency đã đăng ký`. An hỏi liệu nhóm có thể hứa model nào nhanh hơn không.

“Chưa,” tôi nói. “Ta chưa biết task và output cần gì, chưa có checkpoint đã xác minh, chưa có thiết bị hay boundary. Hôm nay ta chỉ có thể hứa rằng khi đủ điều kiện, phép đo sẽ phân biệt được dự đoán từ graph với kết quả chạy.”
