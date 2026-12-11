---
title: "Chương 35: Phiên phản biện thiết kế"
datePublished: 2026-12-11T23:09:57.427Z
cuid: cmxjlmb7q000102t7fctbg0a2
slug: ch-ng-35-phi-n-ph-n-bi-n-thi-t-k

---

Mai đặt laptop lên bàn, nối cáp trình chiếu rồi chỉ vào tiêu đề: “Swin tốt hơn CNN”. Cô được An mời riêng cho phiên review; không thuộc nhóm thường trực, chưa chạy mô hình và chỉ biết hồ sơ được gửi. Tôi, Sơn, ngồi đối diện với cuốn sổ mở sẵn. Quạt điều hòa làm góc agenda lay động, con trỏ nhấp nháy sau chữ “hơn”.

“Câu này mô tả điều đã đo, hay điều anh muốn kiểm tra?” Mai hỏi.

Tôi định nói đó là giả thuyết, nhưng chữ trên slide không giống giả thuyết. Minh xoay màn hình: cấu hình CNN validation trông khả quan; vài lời kể về miss khi ánh sáng hay vị trí đổi khác chưa có prediction, denominator hay provenance để đối chiếu. Tôi nhìn sơ đồ Swin và nghĩ shifted windows có thể giúp. Linh nhắc split, đơn vị đánh giá và threshold chưa đăng ký. Huy hỏi: nếu candidate đắt hoặc chậm hơn thì “tốt hơn” theo nghĩa nào?

An ghi ba việc: quyết định cần hỗ trợ, rủi ro khi sai, người chịu trách nhiệm ngưỡng. Mai gạch “tốt hơn”, không gạch khả năng kiến trúc mới có ích. Cô viết các giả thuyết cạnh nhau: architecture tạo khác biệt; split/pipeline làm lệch so sánh; nhãn, unit hay threshold tạo miss; hoặc lợi ích không ổn định theo seed/shift hay không đáng chi phí. “Chưa có dữ liệu để chọn,” cô nói. “Nhưng có thể thiết kế phép so sánh để các khả năng để lại dấu vết khác nhau.”

## Trước ablation: ta đang ước lượng điều gì?

Linh kéo ghế tới bảng. Trước ablation, cô yêu cầu định nghĩa **đơn vị so sánh** và **estimand**. Đơn vị so sánh là gì được ghép cặp và tính vào đối chiếu: chẳng hạn một lần huấn luyện theo seed trên cùng split, checkpoint được chọn theo quy tắc đã khóa, rồi dự đoán trên cùng evaluation set; hoặc một lượt suy luận của workload cố định trên thiết bị đích. Không thể coi mọi ảnh liên quan là quan sát độc lập nếu câu hỏi nói về vật thể, phiên chụp hay lô. Unit còn quyết định cách ước lượng bất định: biến động giữa seed khác biến động giữa ảnh.

Estimand là đại lượng đích cần ước lượng, kèm điều kiện và phép tổng hợp. Ví dụ **đề xuất, chưa đăng ký**: chênh lệch recall tại threshold cố định giữa CNN và Swin trên cùng các unit độc lập thuộc population vận hành được định nghĩa, theo protocol huấn luyện/checkpoint đã khóa, kèm bất định qua seed chọn trước. Nó không phải “model nào tốt hơn nói chung”. Nếu ưu tiên miss ở một điều kiện chụp, estimand có thể là chênh lệch recall tại điều kiện ấy; nếu cần hiệu quả tổng thể, metric gộp phải nêu cách cân trọng số. Metric, population, threshold, protocol và aggregation không rõ thì một con số không định nghĩa được estimand.

Unit đánh giá của ứng dụng khác unit lặp thí nghiệm. Nhiều ảnh có thể thuộc cùng vật thể, vật thể cùng lô, lô cùng ca. Chia ảnh của một vật thể qua train/test có thể khiến mô hình gặp dấu hiệu gần trùng; tính khoảng tin cậy như mọi ảnh độc lập có thể làm độ chính xác biểu kiến quá lạc quan. Quy tắc group/split phải theo deployment question, không chọn sau khi xem kết quả. Pooled, macro và worst-group cũng trả lời câu khác nhau: nhóm đông thường chi phối gộp tổng thể, worst-group nhạy với nhóm ít mẫu. Cần khóa cách đọc trước khi so model.

An hỏi: “Nếu đã dùng test để chọn threshold, test còn là đánh giá cuối độc lập không?” Linh lắc đầu. Dữ liệu góp vào lựa chọn không thể được trình bày như phép đánh giá độc lập. Cần tách phát triển, chọn cấu hình/threshold và đánh giá cuối theo protocol phù hợp. Split được phê duyệt chưa có; Linh để trống trên bảng thay vì điền tên tập tưởng tượng.

Mai yêu cầu ghi biến kiểm soát và điều có thể làm attribution sụp đổ. Bảng sau **hoàn toàn giả định: bản nháp protocol, không phải kết quả hay kế hoạch đã phê duyệt**. Điều giữ cố định phụ thuộc estimand; nếu so gói triển khai, kết luận chỉ áp dụng cho gói đó.

| Contrast giả định | Giữ cố định | Thay đổi | Điều bác bỏ/suy yếu attribution kiến trúc |
|---|---|---|---|
| CNN và Swin cho cùng mục tiêu | manifest, group split, nhãn, preprocessing, resolution, threshold/checkpoint, ngân sách, seed set | họ kiến trúc theo recipe định trước | lineage/split không tương đương; nhãn sửa làm mất chênh lệch; kết quả bất ổn theo seed; threshold/ngân sách khác |
| Ablation một thành phần Swin | dữ liệu, pipeline, lịch huấn luyện, phần còn lại của model, seed | đúng một thành phần | đổi thêm resolution, augmentation, optimizer hay bước chạy; tương tác chưa được xét |
| Gói candidate so baseline triển khai | workload, tập/nhãn, quy tắc quyết định, thiết bị, tiêu chí sản phẩm | gói thay đổi được mô tả | không thể quy lợi ích của cả gói riêng cho Swin |

Điều kiện bác bỏ không phải một kiểm định duy nhất. Ablation dựng contrast có kiểm soát để xem thành phần nào đi cùng thay đổi. Nếu cùng lúc đổi window, resolution, augmentation, optimizer và thời lượng, quan sát chỉ nói về gói, không cô lập thành phần. Thiết kế factorial có thể ước lượng hiệu ứng và tương tác theo kế hoạch, nhưng không sửa được split sai, nhãn lỗi hay thiếu power.

Minh chỉ “ngân sách huấn luyện”: “Cùng epoch có công bằng nếu CNN hội tụ nhanh hơn không?” Điều cố định tùy estimand. Cùng epoch hỏi hiệu quả theo lượt dữ liệu; cùng compute hỏi trong ngân sách tính toán; cùng thời gian hỏi deadline; latency p99 hỏi trải nghiệm triển khai. Đây là các contrast riêng, không thể gọi tất cả là một phép so trung tính. Chọn ngân sách sau khi thấy bên nào có lợi làm đổi câu hỏi.

“Vậy chưa tranh luận kiến trúc,” tôi nói, xóa mũi tên “Swin → cải thiện” và viết “candidate → câu hỏi cần đăng ký”. Mỗi người phải chỉ ra điều gì có thể khiến mình sai.

## Lặp lại được không đồng nghĩa đúng

Linh mở checklist: manifest, unit/group, split, preprocessing, seed, checkpoint, code/môi trường, metric, threshold và artifact. Không có giá trị dự án nào được điền; đây là trường cần khóa, không phải bằng chứng các lần chạy đã diễn ra.

“Nếu chạy lại ra cùng điểm, đã chứng minh Swin tốt hơn chưa?” Minh hỏi.

“Chưa. Ta biết cách kiểm tra lại phép chạy ấy,” Linh đáp. “Nếu cùng vật thể lọt vào train/test hoặc nhãn sai, ta có thể tái tạo rất ổn định câu trả lời cho câu hỏi sai.” Reproducibility hỗ trợ kiểm tra quy trình, không tự bảo đảm split, nhãn hay population hợp lệ.

Mai nhắc từ “miss” chưa nói rõ unit, threshold hay checkpoint. Không thể biến lời kể thành tỷ lệ lỗi. Linh chốt trình tự: xác định unit/group; khóa manifest/split; truy xuất preprocessing, checkpoint, nhãn; đăng ký metric và threshold. Nếu lineage cho thấy unit liên quan lọt qua partition, xử lý trước architecture. Nếu sạch, so sánh mới có cơ sở.

## Miss, matched control và giới hạn attribution

Minh hỏi liệu miss tập trung ở ánh sáng thấp có phải shift hay lỗi model. Chưa có bảng mẫu xác nhận; đây chỉ là giả thuyết của hồ sơ hư cấu. Trước hết phải biết “ánh sáng thấp” là metadata tin cậy hay nhận xét bằng mắt, rồi đăng ký nhóm và quy tắc chọn mẫu.

Matched control có thể đối chiếu miss với trường hợp phát hiện tương đồng theo đặc trưng định trước, nhưng không chứng minh nguyên nhân. Nếu camera, ca và độ chắc nhãn cùng khác, không thể quy lỗi riêng cho ánh sáng. Cặp đối chứng định hướng audit, không thay evaluation đại diện. Slice được phát hiện sau khi rà nhiều nhóm là khám phá, cần xác nhận độc lập hoặc theo protocol định trước.

Minh đề nghị heatmap. Mai hỏi nó phân xử giả thuyết nào. Attribution có thể gợi vùng ảnh được phương pháp chỉ định, nhưng không chứng minh nguyên nhân miss hay quan hệ nhân quả. Cần định nghĩa perturbation/audit phù hợp và xác nhận thay đổi có ý nghĩa với task. Toy lab tổng hợp trong sách chỉ minh họa cơ chế, không nói model Chronicle chú ý gì.

Linh đề xuất audit nhãn không nhìn prediction nếu có thể, lưu phiên bản/lý do adjudication, khóa threshold/post-processing rồi mới phân tích slice. Nhãn bất đồng thì hoãn kết luận model; khác biệt chỉ do threshold là operating point, không phải hiệu ứng architecture. Không mẫu nào được adjudicate trong cuộc họp. An nhắc hệ thống còn cần quy tắc chuyển cho người hoặc từ chối khi không chắc; chưa policy hay ngưỡng nào được chốt.

## Đo chi phí: workload định nghĩa câu hỏi

Huy thêm cột “FLOPs”: nếu candidate đạt metric nhưng chậm, có phải thắng? MACs đếm phép nhân-cộng theo quy ước graph/kích thước đầu vào, tức lượng tính danh nghĩa; peak VRAM là đỉnh bộ nhớ trong điều kiện đo; latency là thời gian giữa hai ranh giới đã định trên workload và hệ thống. Chúng không thay thế nhau: VRAM không nói một ảnh mất bao lâu, MACs không trực tiếp dự đoán thời gian.

Model-only timing có thể cô lập suy luận; end-to-end còn gồm tiền xử lý, truyền dữ liệu và dịch vụ tùy ranh giới. Phải ghi clock bắt đầu/kết thúc, backend, phần cứng, phần mềm và concurrency. Kernel, memory traffic, layout, fusion, compiler, launch overhead và dtype khiến cùng MACs có thể cho latency khác; MACs thấp không bảo đảm chạy nhanh hơn.

“Workload là một ảnh hay cả dòng sản xuất?” An hỏi. Resolution đổi lượng xử lý; batch lớn có thể tăng throughput nhưng không nhất thiết giảm latency yêu cầu tương tác. Dtype FP32/FP16/BF16 có thể đổi tốc độ và bộ nhớ, cần kiểm tra chất lượng số học. Benchmark batch lớn không trả lời trực tiếp deployment batch 1; burst và queueing cũng cần mô phỏng nếu thuộc tình huống dùng. Nếu quy kiến trúc, giữ dtype và preprocessing ngang nhau; nếu so cấu hình triển khai thực tế với dtype khác, phải gọi đó là so hệ thống, không phải architecture thuần.

Warm-up có thể loại khởi tạo khỏi steady-state, nhưng nếu production thường khởi động nguội thì startup latency là câu hỏi riêng. Accelerator bất đồng bộ cần đồng bộ đúng điểm để đồng hồ CPU không dừng trước khi tác vụ xong; đồng bộ mỗi request lại có thể phá nhịp throughput. Protocol phải mô tả warm-up, synchronization, repeats và trạng thái được mô phỏng.

p50 là trung vị; p95/p99 mô tả đuôi chậm và có thể quan trọng với hạn thời gian, nhưng cần đủ mẫu ổn định. Throughput đo lượng công việc mỗi thời gian và có thể tăng trong khi latency từng request xấu đi. Peak VRAM trả lời mức bộ nhớ đỉnh theo workload; MACs lượng tính danh nghĩa; percentile thời gian phân phối latency của workload đo. Batch, resolution và concurrency có thể đổi peak VRAM; vì thế cần báo riêng thay vì gộp thành “nhanh”.

Huy ghi: “device + workload + dtype + batch + warm-up/sync + ranh giới timing + repeats”. Giữ raw samples và báo percentile là protocol đề xuất, không phải project benchmark đã chạy.

Mai hỏi nhóm chọn ngân sách nào: cùng epoch, thời gian, compute hay latency p99 trên thiết bị đích? Chưa ai có thẩm quyền điền. An phải chốt mục tiêu, Huy không muốn dựng target giả. Target device, workload và ngưỡng chấp nhận vẫn chưa đăng ký; không có thứ hạng latency hay bộ nhớ giữa CNN/Swin.

## Model card: khai báo phạm vi và điều chưa biết

An hỏi model card có đủ để vận hành dựa vào không. Mai nói nó làm thông tin hiện rõ, không phải chứng nhận an toàn. Card nên ghi intended use, người dùng/bối cảnh, quy trình đánh giá, dữ liệu, metric, điều kiện liên quan, giới hạn, rủi ro và phiên bản model/checkpoint. Đây là tài liệu minh bạch cho quyết định, không chứng minh năng lực ngoài điều kiện đánh giá.

“Intended use” cần cụ thể hơn “kiểm tra bề mặt”: task, đầu vào, vai trò người xem lại và quyết định hệ thống được phép hỗ trợ. “Out of scope” ghi vật liệu, camera, resolution, điều kiện hay quyết định chưa xác minh. Đánh giá trên ảnh tĩnh qua một pipeline không tự mở rộng sang video, thiết bị khác hay tự động hành động. Đây là taxonomy cần điền, không phải năng lực project đã chứng minh.

Card cần nêu population/unit, split, preprocessing, metric/threshold, cách chọn checkpoint, seed, phiên bản nhãn, nguồn dữ liệu và điều kiện đo. Factors subgroup/shift có thể gồm camera, lô, ca, vị trí, ánh sáng, bề mặt, quy trình nhãn, chất lượng ảnh và thay đổi theo thời gian — chỉ phân tích khi metadata đáng tin và có lý do. Báo denominator/positive; group không có positive khiến recall không xác định. Subgroup ít mẫu không thành kết luận chắc chắn.

## Đường rollout có thể đảo ngược

Tôi nhìn mũi tên từ checkpoint thẳng sang production. Huy gạch nó, viết “đề xuất, chưa chạy”: “Canary chỉ có ích nếu biết ai xem tín hiệu nào và điều gì khiến ta quay lại.”

Hợp đồng rollout **được đề xuất xem xét, chưa phê duyệt hay thực thi** gồm: (1) canary giới hạn exposure theo cohort/workload định trước; (2) monitoring có nguồn dữ liệu và hành động; (3) owner/lịch/escalation; (4) rollback trigger và đường lui. Tín hiệu có thể gồm input validity, metadata thiếu, score/alert distribution, human override, service error, latency p50/p95/p99, và hiệu năng group khi ground truth đến. Metric trễ phải được gọi là trễ, không giả làm real-time.

An sẽ chốt owner sản phẩm; Huy đề xuất theo dõi dịch vụ; Linh cách đọc metric/denominator; Minh đường truy xuất mẫu/nhãn. Đây là phân công hư cấu được đề xuất, không phải monitoring đã dựng. Trigger phải đăng ký trước, đo được và gắn cửa sổ: ví dụ vi phạm constraint latency/availability, lỗi serving hoặc alert bất thường; không đặt số ngưỡng khi chưa có yêu cầu và baseline.

Rollback cần checkpoint và preprocessing cũ còn truy cập, schema tương thích, dependency được kiểm tra, người có quyền kích hoạt. Rehearsal có thể kiểm tra đường về trước canary nhưng chưa diễn ra. Nếu chỉ khôi phục model file mà không khôi phục pipeline, đường lui không hoàn chỉnh. Canary, monitoring, owner, trigger và rehearsal đều là đề xuất; chưa có cảnh báo hay kết quả vận hành.

Mai quay lại slide. “Ta bác bỏ ‘Swin tốt hơn CNN’ chưa?”

“Bác bỏ việc trình bày nó như kết luận,” tôi nói. “Chưa có cơ sở kết luận architecture tạo khác biệt; điều đó không chứng minh hai kiến trúc tương đương.”

Linh sẽ hoãn nếu unit/split không đạt quy tắc; Minh xử lý lineage nhãn/threshold trước attribution; tôi không gán lợi ích gói cho Swin; Huy yêu cầu workload và constraint đúng; An không gọi test đã dùng để chọn là đánh giá cuối độc lập. Đây là tiêu chí tương lai, không phải kết quả.

Linh nhắc dù chênh lệch cùng dấu qua seed cũng cần báo độ lớn và bất định. Quy tắc seed lỗi hay mức chênh lệch có ý nghĩa phải chọn trước theo rủi ro, không theo model có lợi; ở đây chưa đặt ngưỡng thống kê hay practical significance.

“Ngày mai ta phân loại điều đã biết, suy luận, đề xuất kiểm tra và chưa đo,” An nói. “Thiếu đường về nguồn thì con số chưa vào slide.” Tôi nhìn khoảng trắng: target device chưa chọn, unit cần khóa, owner ngưỡng chưa ghi tên. Không có người thắng, nhưng câu hỏi kế tiếp đã rõ: hồ sơ nào đủ sạch để so sánh bắt đầu, và ai sẽ chốt tiêu chí trước khi thấy đáp án?
