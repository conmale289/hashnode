---
title: "Chương 36: Quyết định có điều kiện"
datePublished: 2026-12-11T23:09:58.451Z
cuid: cmxjlmc02000102l2bz467ivy
slug: ch-ng-36-quy-t-nh-c-i-u-ki-n

---

## Một câu trả lời không có người thắng

An đặt bản nháp báo cáo xuống giữa bàn. “Cuối sprint, nhóm sử dụng muốn biết mình đang làm gì. Tôi không muốn trả lời bằng một slide đầy dấu hỏi. Nhưng tôi cũng không muốn biến một hạn báo cáo thành lý do để đoán.”

Tôi nhìn tiêu đề: *Chọn CNN hay Swin?* Suốt nhiều chương, câu hỏi ấy kéo chúng tôi về phía kiến trúc. Nhưng đến lúc ký tên, nó vẫn giả định chỉ có hai đáp án, trong khi hồ sơ chưa xác nhận được điều kiện so sánh.

“Có thể ghi một quyết định mà không tuyên bố người thắng không?” An hỏi.

“Có,” Linh đáp. “Nhưng phải ghi chính xác đó là quyết định gì. Chưa có căn cứ đổi model không có nghĩa là đã chứng minh CNN tốt hơn, ngang bằng hoặc an toàn hơn.”

Minh gập cuốn sổ lại. “Và F-07, F-12, F-19 vẫn là những mảnh hồ sơ có nguồn gốc chưa đủ. Nếu ta gọi chúng là false negative rồi dùng chúng để chọn kiến trúc, ta đã lén đưa kết luận vào tên gọi.”

Huy không nhìn vào cột kiến trúc trên slide. Anh chỉ vào cột triển khai. “Target device, workload, batch, precision, latency percentile, peak memory. Chúng ta chưa có phép đo cho những điều kiện đó. MACs không tự biến thành thời gian chạy.”

Tôi sửa tiêu đề: *Quyết định nào được hồ sơ hiện tại hỗ trợ, và điều gì sẽ làm nó đổi?* Đó không phải cách né quyết định. Nó buộc chúng tôi chỉ rõ hành động, hậu quả và bằng chứng còn thiếu.

Trong hồ sơ hư cấu của dự án, CNN được mô tả là có validation “tốt”, còn một số lần thử khi đổi ánh sáng hoặc vị trí camera được kể là có miss. Nhưng task, đơn vị phân tích, nhãn tham chiếu, split, checkpoint và protocol chưa được xác minh đủ để so sánh. Các mã F-07, F-12, F-19 cũng thiếu những mảnh provenance khác nhau. Đây là trạng thái của câu chuyện, không phải quan sát thật hay kết quả nghiên cứu; chúng không chứng minh miss, shift, lỗi pipeline, hay nguyên nhân nào.

Linh kéo bảng trắng. “Ta cần bốn ngăn: điều có nguồn, suy luận, đề xuất kiểm tra, chưa đo.” Tôi thêm: “và ai được phép biến kết quả thành quyết định.”

## Quyết định dưới bất định

Một quyết định có thể mô tả bằng các hành động khả thi, những trạng thái chưa biết của thế giới và hậu quả khi mỗi hành động gặp mỗi trạng thái. Ở đây, hành động không chỉ là “CNN” hoặc “Swin”: có thể giữ cấu hình hiện hành trong khi điều tra; sửa hoặc xác minh pipeline, nhãn và đánh giá; tiếp tục thử một candidate Swin theo protocol; hoặc hoãn một rollout có kế hoạch. Các nhánh có thể nối tiếp nhau, không nhất thiết loại trừ nhau. Trạng thái chưa biết có thể liên quan dữ liệu, split, nhãn, tiền xử lý, điều kiện chụp, metric, kiến trúc hoặc tương tác giữa chúng. Chúng ta chưa biết xác suất nào gắn với từng trạng thái, cũng chưa có quyền tự gán chi phí bỏ sót hay trì hoãn thay cho người chịu hậu quả.

Expected utility thường được viết như tổng utility của kết quả nhân với xác suất tương ứng: EU(a) = Σₛ P(s)U(a,s), với hành động a, trạng thái s, xác suất P và utility U. Công thức có ích khi các đầu vào được nêu rõ; nó không đi tìm chúng hộ người ra quyết định. Ai xác định tập trạng thái? Ai chịu tổn thất? Một miss và một lần trì hoãn được định giá thế nào? Xác suất đến từ dữ liệu nào, và người có thẩm quyền có chấp nhận mô hình xác suất ấy không? Nếu chưa trả lời, một phép nhân chính xác đến sáu chữ số vẫn chỉ là giả định được viết bằng số.

“Vậy mình không dùng xác suất?” An hỏi.

“Không phải vậy,” Linh nói. “Ta không được gọi sự thiếu hiểu biết là 50/50. Nếu có xác suất đáng tin hoặc khoảng xác suất mà người liên quan chấp nhận, ta có thể tính theo các giả định đó, rồi xem lựa chọn có đổi khi giả định thay đổi không. Nếu chưa có, ghi ‘chưa biết’.”

Sensitivity analysis có thể cho biết kết luận đổi ở đâu khi xác suất hay chi phí thay đổi trong một khoảng có căn cứ; regret analysis so sánh mất mát tương đối giữa các kịch bản. Cả hai vẫn cần trạng thái, thước đo hậu quả và giả định được nêu rõ. Khi niềm tin hoặc sở thích chưa đầy đủ, expected utility không đảm bảo luôn có một thứ hạng duy nhất.

Tôi nhận ra trước đây mình đã dùng “đơn giản hơn” như lợi ích hiển nhiên. Nhưng đơn giản với ai—người bảo trì, Huy tích hợp thiết bị, hay người gán nhãn? Độ phức tạp có thể mô tả; nó đáng đổi lấy bao nhiêu chất lượng hay thời gian phải do người có trách nhiệm định nghĩa. Mô hình lựa chọn không thể nhận trách nhiệm thay họ.

“Ta có thể quyết định việc nào cần làm trước mà chưa chọn model,” tôi nói. “Nhưng cần biết chi phí và liệu thông tin thu được có thể đổi hành động.”

“Đó là giá trị thông tin,” Linh nói. “Kiểm tra rẻ không tự động là ưu tiên nếu không phân biệt được phương án. Kiểm tra đắt có thể đáng làm nếu đổi được hành động có hậu quả lớn—nhưng phải nêu điều kiện.”

## Pareto: loại điều bị trội, không chọn thay người

Khi nhiều mục tiêu không thể quy về một chi phí chung được mọi người chấp nhận, Pareto dominance giúp phần nào. Giả sử ta định hướng rõ từng mục tiêu—ví dụ muốn giảm rủi ro bỏ sót, thời gian suy luận, bộ nhớ và công sức bảo trì; đồng thời muốn tăng chất lượng đánh giá và khả năng đảo ngược quyết định. Một phương án A Pareto-dominates B nếu A không tệ hơn B ở mọi mục tiêu đã định nghĩa và tốt hơn B nghiêm ngặt ở ít nhất một. Các phương án khả thi không bị phương án nào khác trội tạo thành một Pareto frontier trong tập phương án đã khảo sát.

Frontier loại phương án kém hơn trên mọi trục đã chọn nhưng không chọn giữa các trade-off còn lại. Nó phụ thuộc tập candidate, mục tiêu và chiều tối ưu; bỏ sót mục tiêu có thể tạo dominance giả, còn uncertainty có thể làm ranking đổi. “Non-dominated” không có nghĩa tối ưu toàn cục hay an toàn. Tài liệu pymoo minh họa nghiệm không bị trội, nhưng không quyết định giá trị nào quan trọng với nhóm Chronicle.

Minh hỏi: “Nếu CNN nhanh hơn nhưng miss nhiều hơn, còn Swin có thể ngược lại, thì frontier chỉ nói cả hai còn đáng cân nhắc?”

“Đúng, nếu phép đo hợp lệ và hai chiều ấy đủ tin cậy,” tôi đáp. “Nhưng hiện ta còn chưa có số dự án để đặt lên đồ thị.”

Để thấy cơ chế, tôi viết một ví dụ **hoàn toàn mô phỏng**, không phải dữ liệu Chronicle. Giả sử có ba lựa chọn P, Q, R với hai mục tiêu cần tối thiểu hóa: một đại lượng chất lượng lỗi q và chi phí vận hành c. P = (4, 8), Q = (5, 6), R = (6, 9). P tốt hơn Q về q nhưng kém hơn về c, nên không dominate Q. Q tốt hơn R trên cả hai trục, vì vậy Q dominate R. Nếu không còn candidate nào khác, P và Q nằm trên frontier, còn R bị loại khỏi cân nhắc Pareto. Không thể từ đó tuyên bố P hay Q “tốt nhất”: điều đó cần ưu tiên của người ra quyết định hoặc ràng buộc bổ sung. Các số này chỉ minh họa phép so sánh; chúng không phải metric, ngưỡng hay kết quả của dự án.

“Và trong thực tế, mỗi điểm có sai số,” Linh thêm. “Một ranking mong manh có thể biến mất nếu tính uncertainty. Nên frontier cũng phải đi cùng khoảng ước lượng, protocol và phạm vi candidate.”

Tôi ghi lại: không gộp mục tiêu thành một điểm số chỉ để slide dễ đọc. Trọng số hay utility cần chủ thể, lý do và kiểm tra độ nhạy; nếu chưa thể định lượng, bảng định tính có giới hạn trung thực hơn điểm tổng hợp giả chính xác.

## Tiêu chí chấp nhận phải có trước kết quả

An lật lại trang báo cáo. “Nếu nhóm cho phép chạy tiếp, cái gì khiến ta dừng? Tôi không muốn sau khi thấy kết quả mới phát minh ra câu trả lời đúng.”

Đó là câu hỏi về acceptance criteria—tiêu chí chấp nhận gắn với yêu cầu cần xác minh. Sổ tay kỹ thuật hệ thống của NASA mô tả việc xác định tiêu chí chấp nhận cho từng requirement trong quy trình verification; nó không đưa ra metric hay threshold cho bài toán ML của chúng tôi. Một hướng dẫn FDA về thiết kế thích ứng trong thử nghiệm lâm sàng thảo luận kế hoạch và decision rules được xác định trước, đồng thời nêu các rủi ro của phương pháp không phù hợp và chi phí chuẩn bị. Đây chỉ là tương đồng về kỷ luật tiền định, không phải chuẩn triển khai ML hay nguồn threshold cho dự án.

Trước kết quả dùng để chọn lựa, protocol cần khóa câu hỏi/estimand, đơn vị độc lập, nhãn, nguồn dữ liệu, manifest/split, vai trò từng tập, metric chính, guardrail, nhóm có căn cứ, phương pháp bất định, threshold và người phê chuẩn, quy tắc dừng/falsify, xử lý thiếu dữ liệu, checkpoint, preprocessing và seed. Đổi tiêu chí sau khi xem kết quả phải được phiên bản hóa và gọi là exploratory. Tiền định giảm lựa chọn hậu nghiệm nhưng không chữa leakage, sampling bias, lỗi nhãn, multiplicity, cỡ mẫu thấp hay estimand sai.

Linh khoanh “đơn vị độc lập”. “Nhiều crop từ cùng vật thể không nhất thiết độc lập; tính như vậy có thể làm độ bất định nhỏ giả tạo.” Group schema chỉ dùng được nếu metadata tồn tại và nối được, không thể dựng nhóm ánh sáng/camera từ trí nhớ. Với nhóm ít mẫu, kết luận có thể là “chưa phân định”. Cũng phải tách quality gate khỏi deployability gate. Qua tiêu chí chất lượng không đủ để vận hành: workload, thiết bị, batch, precision, latency percentile, throughput, peak memory, giám sát, rollback và bảo trì cần yêu cầu riêng. Huy nhắc không suy latency từ FLOPs; benchmark phải gắn target device và đường đi dữ liệu. Ở đây target, workload và các ngưỡng đều chưa chốt.

## Từ chấp nhận đến canary—và quyền dừng

“Ngay cả khi qua test, chưa có nghĩa là thả toàn bộ traffic,” Huy nói. “Muốn nói canary thì phải biết ai theo dõi, cái gì kích hoạt dừng, và rollback có thực sự chạy được không.”

Canary là một hình thức phát hành giới hạn: bắt đầu với một phần nhỏ công việc hoặc phạm vi, theo dõi tín hiệu được chọn, rồi mở rộng, dừng hoặc quay lui theo quy tắc. Sổ tay SRE của Google mô tả canary trong quy trình release và việc theo dõi rollout/rollback tính năng có vấn đề; đây là thực hành bối cảnh cụ thể, không chứng minh canary sẽ bắt được mọi lỗi hay xác nhận hệ thống của chúng tôi sẵn sàng. Tài liệu AWS CodeDeploy mô tả các cấu hình chuyển traffic theo canary/linear/all-at-once và việc dừng deployment khi alarm gắn với deployment group kích hoạt. Đó là hành vi nền tảng theo cấu hình; một lệnh dừng không tự chứng minh rollback đã hoàn tất hoặc hệ thống đã trở lại trạng thái an toàn.

Kế hoạch canary cần cohort/exposure, cửa sổ, baseline/đối chứng, denominator, tín hiệu chất lượng và vận hành, độ trễ nhãn, alert owner, quyền dừng và trigger. Proxy không phải mục tiêu thật; nhãn trễ, lỗi hiếm, subgroup hiếm, drift chậm hay spillover có thể khiến lát traffic nhỏ bỏ lỡ vấn đề.

Monitoring không phải chứng nhận. NIST SP 800-137 nói về giám sát an ninh thông tin theo chiến lược/rủi ro, không phải hướng dẫn theo dõi model drift; dùng ở đây chỉ là analogy có giới hạn. Dashboard không bù được metric sai hoặc owner thiếu quyền. Rollback cần diễn tập; phụ thuộc artifact, schema và dữ liệu đã ghi, nó không nhất thiết đảo mọi tác động. Không có deployment, alarm, canary hay rollback nào đã chạy.

Minh chỉ vào hàng “sửa pipeline”. “Nếu audit provenance cho thấy so sánh cũ không dùng được, liệu đó có thành trì hoãn?”

“Chỉ nếu ta không đặt đầu ra và mốc xem xét,” An nói. “Và tôi chưa thể tự đặt threshold rủi ro thay người vận hành. Tôi cần hỏi họ hậu quả của miss, chi phí của chờ và giới hạn nào họ có thể chấp nhận.” Cô không tuyên bố chọn CNN hay Swin. Cô yêu cầu tôi ghi rõ phần nào hôm nay có thể ký, phần nào cần người sử dụng xác nhận, và ai giữ từng việc.

## Bản ghi quyết định đề xuất

Tôi thu gọn bảng trên màn hình. Đây là **bản ghi đề xuất trong cảnh hư cấu**, chưa được An hay một tổ chức thật phê chuẩn; không tạo deadline, ngưỡng, kết quả hoặc rollout.

| Mục | Trạng thái / hành động đề xuất | Chủ sở hữu đề xuất | Điều kiện xem lại |
| --- | --- | --- | --- |
| Chất lượng dữ liệu/đánh giá | Đề xuất xác minh task, unit, taxonomy, manifest, split, checkpoint và preprocessing; chưa chạy, chưa biết truy xuất thành công hay không | Minh (pipeline), Linh (protocol) | Sau khi có hồ sơ và quy tắc đánh giá được khóa |
| Quyết định rủi ro | Hỏi nhóm sử dụng về hậu quả miss/trì hoãn, quyền định threshold và constraints; không tự gán xác suất, utility hay ngưỡng | An điều phối người có thẩm quyền; người vận hành cần được hỏi | Khi ưu tiên và authority được ghi rõ; chưa có mốc lịch được xác lập |
| So sánh candidate | Chỉ đề xuất paired comparison/ablation sau khi task, split, metric, seeds, compute estimand và điều kiện được đăng ký; chưa chạy | Linh và Minh | Khi protocol đạt đồng thuận; kết quả có uncertainty đủ để phân biệt hoặc được ghi inconclusive |
| Khả năng vận hành | Đo trên target device/workload và rehearsal canary/rollback chỉ sau quality gate; hiện chưa có target, threshold, trigger hay rehearsal | Huy | Khi yêu cầu vận hành và quyền dừng được phê duyệt |
| Lựa chọn cuối | CNN, Swin, sửa pipeline/đánh giá, hoặc hoãn có kế hoạch vẫn là các nhánh mở; chưa có lựa chọn model | An chịu trách nhiệm truyền đạt quyết định sau khi có input của các owner | Khi bằng chứng hợp lệ, trade-off và người chịu hậu quả cùng được ghi nhận |

Bảng không phải kế hoạch đã ban hành. Nó tách đề nghị khóa protocol, truy xuất hồ sơ khỏi quyết định chưa thể làm: chọn model hoặc cho rollout. Deadline và threshold chưa xác lập. Quyết định quy trình có thể xem lại; triển khai khó đảo ngược hơn. Tính đảo ngược là một chiều để cân nhắc, không phải giấy phép thử thiếu kiểm soát.

Tôi ghi: “Không thay đổi model” chỉ có thể mô tả trạng thái chưa phê chuẩn thay đổi, không chứng minh CNN đạt tiêu chí. “Chưa đủ dữ liệu để chọn” cũng không nói mọi lựa chọn ngang nhau; hồ sơ chưa phân biệt được chúng theo tiêu chí chấp nhận.

Trước khi rời phòng, Linh hỏi câu tôi muốn giữ lại cho lần xem xét sau: “Bằng chứng nào thật sự làm ta đổi ý?” Tôi viết ba điều kiện, không viết kết quả: provenance xác nhận được task, unit, split và nhãn; một so sánh đã đăng ký trước, có controls thích hợp và uncertainty được báo cáo; phép đo target-device cùng kế hoạch giám sát/rollback được owner chấp nhận. Nếu các điều kiện ấy không phân biệt candidate, kết luận vẫn có thể là chưa phân định. Nếu chúng cho thấy protocol sai, sửa protocol trước khi kể câu chuyện về kiến trúc.

An gấp bản ghi lại. Không ai được một câu trả lời về người thắng. Nhưng chúng tôi đã có một câu trả lời hẹp hơn và có thể kiểm tra: điều gì được biết, điều gì chưa biết, ai cần xác nhận, và loại bằng chứng nào có thể đổi quyết định. Tôi đóng slide mang tên *CNN hay Swin?* rồi mở một tài liệu trống có tiêu đề *Điều kiện để quyết định*. Câu hỏi đầu tiên trong đó không phải “mô hình nào tốt hơn?” mà là: “Khi nào một phép so sánh đủ đáng tin để cho phép câu trả lời ấy có hậu quả?”