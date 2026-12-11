---
title: "Chương 30: Thiết kế phép so công bằng"
datePublished: 2026-12-11T23:09:36.496Z
cuid: cmxjllv1z000302p5dnb46w6f
slug: ch-ng-30-thi-t-k-ph-p-so-c-ng-b-ng

---

Sáng thứ hai, An gửi vào kênh nhóm một câu ngắn: “Có thể cho tôi biết CNN hay Swin tốt hơn trước cuối sprint không?”

Minh đã mở sẵn notebook. Trên màn hình là hai cột trống, tiêu đề một bên là CNN, bên kia là Swin. “Nếu cùng ảnh,” cậu nói, “chạy lại một vòng là biết.”

Linh không nhìn vào hai cột. Cô nhìn dòng chữ *cùng ảnh*.

“Cùng file hay cùng vật thể?”

Minh im một nhịp. Pipeline camera của nhóm thường cắt nhiều ảnh từ một vật thể và một phiên chụp. Tên file khác nhau, nhưng nguồn của chúng có thể là một. Tôi nhớ lại buổi sáng hôm qua: hai cách reshape trong block Swin đều có cùng shape; chúng tôi đã phải giữ cả hai vì chưa có sentinel phân xử. Shape giống nhau chưa đủ. Hôm nay, “cùng ảnh” cũng chưa đủ.

Tôi viết lên bảng: **CNN hay Swin tốt hơn — theo câu hỏi nào?**

“Em cần một cái tên model,” An nói trong cuộc gọi. “Người vận hành cần biết bước tiếp theo.”

“Muốn một cái tên đáng tin,” Linh đáp, “trước hết phải đăng ký cái mà cái tên ấy sẽ trả lời.”

Không có ai phản đối. Nhưng cũng chưa ai muốn bỏ một buổi sáng để định nghĩa chữ *công bằng*.

## Khi một so sánh không còn trả lời câu hỏi ban đầu

Một so sánh có kiểm soát không phải là làm cho hai mô hình giống hệt nhau. Nó là thay đổi biến mà ta muốn nghiên cứu, giữ hoặc khai báo các biến khác, rồi xác định trước đại lượng cần ước lượng. Đại lượng đó là **estimand**: ví dụ, chênh lệch recall giữa hai model family trên các vật thể chưa xuất hiện trong train, tại một ngưỡng false-positive đã khóa; hoặc thời gian đầu ra end-to-end trên thiết bị đích với batch một. Hai câu hỏi ấy có thể dùng cùng hai kiến trúc nhưng là hai protocol khác nhau.

Nếu câu hỏi là “khi chỉ thay model family, endpoint thay đổi bao nhiêu?”, ta cần một nhánh controlled architecture comparison. Nếu câu hỏi là “checkpoint nào có sẵn và chạy được trong dây chuyền?”, đó là checkpoint/ecosystem comparison. Một nhánh có thể hữu ích hơn trong thực tế, nhưng không được gọi nhầm là bằng chứng kiến trúc.

Tôi khoanh hai câu hỏi trên bảng. Minh kéo cột Swin sát cột CNN.

“Vậy baseline đầu tiên là cùng dữ liệu, cùng transform, cùng budget, chỉ đổi model.”

“Đúng,” Linh nói, “nếu đó là estimand chính. Nhưng phải viết rõ *cùng dữ liệu* nghĩa là gì.”

### Đơn vị quan sát và group-aware split

Một hàng trong manifest không nhất thiết là một quan sát độc lập. Nó có thể là ảnh đầy đủ, crop, vật thể, phiên chụp hoặc lô kiểm tra. Trước khi chia tập, nhóm phải xác định đơn vị triển khai mà endpoint muốn nói tới và tạo manifest bất biến có `sample_id`, `source_unit_id`, `group_id`, nhãn, provenance, metadata chụp và hash đầu vào.

`group_id` gom những mẫu có thể chia sẻ thông tin: cùng vật thể, phiên chụp, scene, lô, camera hoặc điều kiện khác đã được đăng ký. Không thể suy ra group đáng tin chỉ từ tên file. Nếu một vật thể có mười crop, tách chín crop vào train và một crop vào test có thể khiến test trông như dữ liệu mới dù nguồn thị giác đã xuất hiện trong train. Đây là ví dụ minh họa tổng hợp, không phải quan sát của dự án.

Linh vẽ một hộp quanh mười crop.

“Nếu estimand là tổng quát hóa sang vật thể chưa thấy, group phải rời nhau giữa train, validation và test. Nếu estimand là chịu được camera mới, group có thể là camera hoặc phiên vận hành. Nếu muốn hỏi phân bố điều kiện đã thấy nhưng tỷ trọng đổi, phải gọi đúng là subpopulation shift, không gọi là unseen-domain generalization.”

Validation được dùng để chọn threshold, hyperparameter và checkpoint theo quy tắc đã đăng ký. Test bị khóa cho tới khi các lựa chọn đó hoàn tất. Các chiến lược chọn model theo domain phải được khai báo trước; chọn cấu hình vì nhìn thấy test là một dạng test-domain oracle, làm mất ý nghĩa của đánh giá độc lập.

Tôi thêm vào bảng ba ô: **đơn vị**, **group**, **test khóa**. Bên dưới, tôi ghi một dòng chưa thể điền: *đơn vị độc lập thật sự là ảnh, vật thể, lô, camera hay phiên chụp?*

### Input parity không có nghĩa là cùng một câu lệnh resize

Huy đặt checklist triển khai cạnh bảng. “Cùng ảnh” còn phải đi qua cùng một hợp đồng input: kênh và thứ tự kênh, decode, orientation, bit depth, aspect ratio, crop hoặc pad, kích thước, interpolation, range và normalization. Pipeline phải được version hóa và hash. Thống kê mean/std nếu fit từ dữ liệu thì chỉ được fit trên train.

Minh nhìn lại notebook. “Nếu Swin dùng recipe của checkpoint còn CNN dùng transform cũ?”

“Thì em đang đổi cả checkpoint và preprocessing,” Huy nói. “Không sai nếu đó là câu hỏi em đăng ký. Sai là gọi phần chênh lệch ấy là kiến trúc.”

Tài liệu torchvision 0.29 mô tả một recipe cụ thể cho `Swin_T_Weights.IMAGENET1K_V1`: resize cạnh ngắn tới 232 bằng bicubic, center crop 224, rescale về `[0,1]` và normalize theo thống kê ImageNet. Đó là thuộc tính của weight enum và phiên bản đã nêu, không phải quy định phổ quát cho ảnh của nhóm. Nếu giữ recipe để tôn trọng checkpoint, phải giữ nó ở một protocol riêng hoặc áp dụng policy đã đăng ký cho cả nhánh phù hợp. Không được đổi crop sau khi xem test.

Tôi viết thêm: **input tensor giống nhau — policy được khai báo — transform không âm thầm đổi**.

### Pretrained status là thông tin đầu vào

Một model khởi tạo ngẫu nhiên và một model bắt đầu từ weights đã pretrain không nhận cùng lượng thông tin. `weights=None` và một weight enum được pin theo phiên bản trả lời hai câu hỏi khác nhau. Vì vậy, “CNN random đấu với Swin pretrained” không phải controlled architecture comparison.

Protocol phải ghi builder, package/version, commit hoặc source hash, cấu hình, head, số tham số theo convention đã chọn, checkpoint identifier/hash, nguồn pretraining, license, layer được train và transform đi kèm. Có thể đăng ký hai nhánh: cả hai pretrained với provenance rõ ràng; hoặc cả hai random initialization để hỏi về học từ đầu. Nếu nhóm cần đánh giá checkpoint có sẵn, ghi riêng nó là câu hỏi triển khai.

Minh gạch chữ *pretrained?* trên cột Swin.

“Thế còn cùng số epoch?”

“Cũng chưa chắc cùng budget,” tôi nói. Một epoch, số example đã thấy, optimizer updates, FLOPs, wall-clock và energy là những ngân sách khác nhau. Cùng epoch có thể không cùng số update; cùng wall-clock lại trả lời câu hỏi về tốc độ đạt chất lượng hơn là công bằng theo số bước.

Budget cần khóa optimizer, effective batch, examples seen, steps/epochs, augmentation, scheduler, learning-rate search, early stopping, checkpoint selection, số lần thử hyperparameter và wall-clock cap nếu có. Nếu muốn so “chất lượng dưới cùng compute” và “chất lượng dưới cùng thời gian”, đó là hai estimand hoặc hai cell đã đăng ký. Không chọn recipe thắng sau khi nhìn test.

## Phép so sánh được đăng ký trước

Linh yêu cầu chúng tôi ngừng nói “benchmark” và lập một protocol. Tôi ghi bản tối thiểu sau đây. Nó là thiết kế; chưa có cell nào chạy.

| Cell | Chỉ thay đổi | Câu hỏi | Falsifier |
|---|---|---|---|
| A — baseline | model family/config đã đăng ký | Chênh lệch endpoint dưới cùng protocol là bao nhiêu? | lineage, split hoặc biến ẩn chưa khóa |
| B — initialization | cả hai pretrained hoặc cả hai random | Chênh lệch có phụ thuộc thông tin khởi tạo không? | kết luận đảo khi status đổi |
| C — geometry | một policy crop/resize/pad | Input geometry có tạo chênh lệch không? | chênh lệch mất hoặc đảo theo policy |
| D — group robustness | split/subgroup đã đăng ký | Kết luận có giữ trên group/camera khác không? | random split tốt nhưng group split suy giảm |
| E — deployment budget | budget/backend đã đăng ký | Có đáp ứng ràng buộc thật không? | lợi thế chỉ tồn tại ở budget/device không công bằng |

### Seed, metric và bất định

Huy hỏi: “Chạy một seed được không?”

“Được cho smoke test,” Linh nói, “không đủ cho bất định.”

Danh sách seed phải được đăng ký trước và dùng cùng cho hai nhánh. Cần ghi seed của initializer, data shuffle, augmentation, sampler, DataLoader generator và các nguồn ngẫu nhiên khác; cùng deterministic settings, worker count, backend, package, driver và thiết bị. Mỗi run cần manifest hash, split hash, checkpoint hash, config, command, stdout/stderr, exit status và checkpoint được chọn.

Metric chính phải khớp task, positive unit và chi phí lỗi. Accuracy tổng không trả lời tự động câu hỏi bỏ sót. Có thể cần recall, precision, confusion matrix, F1, average precision hoặc metric khác, nhưng phải nêu aggregation theo row hay group, macro/micro/weighted, threshold lấy từ đâu và metric nào là primary. API chỉ định nghĩa cách tính; nó không tự quyết định metric nào phù hợp với vận hành.

Threshold là một phần của decision rule. Chọn nó trên validation hoặc tuning set, khóa lại, rồi áp dụng trên test. Nếu test được dùng để tìm threshold rồi báo cáo như đánh giá độc lập, test đã không còn độc lập.

Bất định cũng phải theo đúng đơn vị. Nếu nhiều crop cùng group phụ thuộc nhau, bootstrap từng row sẽ làm cảm giác chắc chắn tăng giả tạo. Protocol đề xuất lưu score theo từng seed và từng group, tổng hợp chênh lệch CNN−Swin ở mức group khi pairing hợp lệ, và ghi số group cùng phương pháp khoảng bất định. Bất định do seed, do lấy mẫu group và do nhãn không phải một thứ. Nếu có nhiều người gán nhãn, sự bất đồng có thể là thông tin cần audit; nếu chỉ có một nhãn, ghi giới hạn thay vì coi nhãn là chân lý tuyệt đối.

An quay lại cuộc gọi. “Tôi cần biết câu trả lời nào có ích cho người vận hành. Nếu recall cao hơn nhưng bỏ sót false negative đắt hơn, ta xử lý thế nào?”

Không ai có thể chọn threshold thay cô. Cô và người vận hành phải xác nhận positive class, chi phí false negative/false positive, primary endpoint và ngưỡng quyết định trước khi test được mở. Đó là một câu hỏi sản phẩm và vận hành, không phải phần còn thiếu của một bảng metric.

### Latency không nằm trong số FLOPs

Huy khoanh một dòng khác: “Đừng lấy MACs để hứa latency.”

Deployment benchmark là protocol riêng nhưng phải dùng cùng input/output boundary. Ghi target device, OS/driver, framework và backend, precision, batch, warm-up, số repetition, synchronization point, concurrency, compiler flags và cách đo peak memory. Báo p50/p95 latency, throughput và phạm vi memory: weights, activation, allocator peak, preprocessing hay end-to-end.

Nếu một bên tính cả preprocessing còn bên kia chỉ tính model forward, hai con số không cùng endpoint. Nếu một bên chạy batch một trên target box và bên kia chạy GPU notebook, đó là hai môi trường. Nếu chưa có artifact thực tế, không có latency hay memory nào để báo cáo; không suy ra chúng từ bảng paper, MACs hoặc toy tensor.

Huy để trống các cột `device`, `dtype`, `batch`, `warmup`, `sync`, `p50`, `p95`, `peak memory`. “Khi có hộp đo,” anh nói, “tôi mới điền.”

## Một quyết định có thể bị bác bỏ

Tôi gom các thẻ H1–H6 trên bảng:

- H1: khác biệt còn lại sau khi khóa population, split, input, provenance, budget, seed và endpoint là ứng viên hiệu ứng model.
- H2: random image split hoặc leakage theo group tạo ảo giác.
- H3: crop, resize, pad hoặc normalization thay đổi cue.
- H4: pretrained status hoặc training budget mang lợi thế.
- H5: metric hoặc threshold không khớp chi phí lỗi.
- H6: device, backend, batch, dtype hoặc boundary đo tạo ra chênh lệch triển khai.

Mỗi giả thuyết có falsifier. Nếu chênh lệch biến mất khi group split được khóa, ta ưu tiên giải quyết split. Nếu đổi transform làm kết luận đảo, ta không được gọi đó là thắng lợi ổn định của kiến trúc. Nếu chất lượng tương đương nhưng một model không đạt memory hoặc latency, decision rule có thể giữ model hiện tại. Nếu provenance của checkpoint, task unit hoặc nhãn không đủ, hoãn benchmark là một kết quả đúng của điều tra.

Minh tự nhận cell C. Cậu sẽ truy source unit của các crop trước khi muốn nhìn score. “Em vẫn muốn biết Swin có ích không,” cậu nói, “nhưng giờ em muốn biết câu hỏi đó có đang được đặt lên cùng dữ liệu không.” Linh giữ test set chưa mở. Huy chờ xác nhận target box. An nhận một câu trả lời có điều kiện thay vì một tên model.

Tôi xóa mũi tên từ *validation score* sang *Swin?* và thay bằng ba ô trống: **đơn vị — endpoint — budget**.

Ở cuối bảng, tôi viết câu hỏi bàn giao cho chương sau: **Nhóm đang giải quyết classification, hay một nhiệm vụ cần định vị hoặc segmentation?** Trước khi so CNN với Swin, chúng tôi còn phải biết output đúng là gì và nhãn đại diện cho đơn vị nào.
