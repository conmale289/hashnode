---
title: "Chương 32: Dữ liệu ít, pretrained có điều kiện"
datePublished: 2026-12-11T23:09:45.513Z
cuid: cmxjlm212000002t78sigdpxo
slug: ch-ng-32-d-li-u-t-pretrained-c-i-u-ki-n

---

Minh xoay laptop về phía An. Trên màn hình chỉ có một dòng cấu hình: pretrained=True.

“Nếu dữ liệu gán nhãn ít, mình bắt đầu từ weights có sẵn,” cậu nói. “Ít nhất khỏi học mọi thứ từ đầu.”

An nhìn đồng hồ phòng họp. Sprint còn một tuần. “Vậy ta có thể hứa nhánh này cho người vận hành không?”

Huy không nhìn màn hình. “Máy nào có file đó? Tên weights không phải file. Có checksum không? Máy đích có mạng không?”

Tôi đã định trả lời rằng kiến trúc sẽ quyết định phần lớn việc đó. Rồi tôi nhìn lại ô task. Chúng tôi vừa đồng ý chưa biết đầu ra cần là pass/fail, vị trí lỗi, vùng lỗi hay một chuỗi quyết định. Tôi xóa chữ “model” khỏi đầu bảng và viết hai cột: **có thể truy cập** và **tương thích với việc cần làm**. Cả hai đều trống.

## Tên weights không phải provenance

Transfer learning không phải một nút bật. Đó là quan hệ giữa một nguồn đã học và một nhiệm vụ đích: ta tái sử dụng một biểu diễn hay trạng thái tham số, rồi quyết định phần nào được giữ, phần nào được tối ưu lại. Một checkpoint là bytes cụ thể; tên thư viện hoặc alias chỉ là cách gọi. Muốn tái lập, cần ghi thư viện và phiên bản, kiến trúc, định danh weights, checksum, nguồn huấn luyện, giấy phép, cấu hình và preprocessing đi kèm.

Tài liệu Torchvision 0.29 phân biệt weights=None với các weight enum có tên; alias DEFAULT có thể phụ thuộc phiên bản. Với Swin_T_Weights.IMAGENET1K_V1, tài liệu gắn transform tương ứng, bao gồm resize, center crop, rescale và normalize theo metadata của weights đó. Đây là mô tả một lựa chọn trong phiên bản tài liệu ấy—không chứng minh máy Chronicle có file, được phép tải hay sử dụng, cũng không biến phép tiền xử lý đó thành hợp đồng đầu vào của camera.

Huy mở một bảng manifest mẫu. Source, version, hash, license, cache path, transform, channel order, dải pixel, kích thước đầu vào, cách load offline.

“Nếu thiếu một ô?” An hỏi.

“Ghi unknown,” Huy đáp. “Đừng đoán theo tên.”

Một file tồn tại cũng chưa đồng nghĩa file ấy dùng được: checksum xác nhận bytes, không chứng nhận nguồn gốc; provenance không chứng minh license; license không chứng minh tương thích với task; load thành công không chứng minh ích lợi. Từng câu hỏi cần bằng chứng riêng. Những điều này hiện đều là kế hoạch kiểm tra, không phải phát hiện về dự án.

## Frozen, fine-tuned và câu hỏi mỗi nhánh trả lời

Giả sử backbone nhận ảnh x và tạo biểu diễn z = fθ(x). Một task head gφ biến biểu diễn thành đầu ra; loss so đầu ra với nhãn để tạo gradient. Trong ví dụ mô phỏng, x có shape [B, 3, 224, 224], backbone tạo vector pooled z với shape [B, 768], và head phân loại tạo logits [B, K]. Các con số và shape này chỉ minh họa một hợp đồng tensor, **không phải cấu hình Chronicle**. Nếu task là detection hay segmentation, head, target, loss và hình học đầu ra khác nhau; cùng một backbone không tự mang theo taxonomy hoặc annotation đích.

**Frozen backbone / head-only.** Ta giữ θ cố định và học φ. Trong autograd, backbone thường không cần gradient; nhưng “đóng băng” vẫn phải xác định chính sách train/eval, thống kê BatchNorm, tham số affine của LayerNorm, optimizer và head nào học. Câu hỏi phù hợp là: biểu diễn hiện có hữu ích đến đâu với head và protocol đã khóa? Đây không phải phép thử đầy đủ khả năng thích nghi với miền đích.

**Partial unfreeze.** Ta mở một số stage/layer, thường với learning rate và quy tắc riêng, còn phần khác giữ nguyên. Nó đặt câu hỏi liệu thích nghi giới hạn có giúp biểu diễn dịch chuyển hay không. Phải đăng ký stage nào được mở trước khi xem test; nếu chọn stage sau khi nhìn test, đánh giá đã bị rò rỉ vào quyết định.

**Full fine-tuning.** Cả backbone lẫn head nhận cập nhật. Nhiều bậc tự do hơn có thể giúp thích nghi, nhưng với ít đơn vị độc lập có thể dễ khớp nhiễu hơn; kết quả còn tùy regularization, budget, seed, checkpoint selection và dữ liệu. Không có quy tắc phổ quát rằng fine-tune luôn hơn frozen hoặc ngược lại.

**From scratch.** Khởi tạo ngẫu nhiên là nhánh đối chứng riêng, không phải mặc định “thất bại”. Nó hỏi việc học từ dữ liệu đích với kiến trúc và ngân sách đã định sẽ ra sao. Muốn tách hiệu ứng pretraining khỏi khác biệt recipe, phải giữ cùng estimand và kiểm soát đầu vào, head, budget, seed policy, split cùng quy tắc chọn checkpoint. So một nhánh pretrained được tinh chỉnh nhiều lần với một nhánh random chỉ chạy một lần không cô lập được nguyên nhân chênh lệch.

“Vậy đóng băng có rẻ hơn không?” An hỏi.

“Có thể giảm lượng tham số cần cập nhật và bộ nhớ gradient,” Huy nói, “nhưng chưa thể suy ra latency triển khai. Forward vẫn chạy qua backbone.” Chúng tôi ghi chi phí huấn luyện và chi phí suy luận thành hai phép đo khác nhau, cả hai đều chưa đo.

Bốn nhánh—random, pretrained frozen, pretrained partial-unfreeze, pretrained full fine-tune—không phải bốn dự đoán đã được thử. Chúng trả lời các câu hỏi khác nhau. Nếu pretrained artifact không có hoặc không được phép dùng, đó là vấn đề khả dụng; scratch vẫn có thể được đăng ký làm baseline nhưng không vì thế mà thắng. Nếu task chưa rõ, chưa thể chọn head hoặc tuyên bố các nhánh tương đương.

## “Ít dữ liệu” phải có đơn vị

Ta cần định nghĩa data regime theo deployment unit và group: số mẫu và group, phân bố nhãn, số điều kiện/domain, phụ thuộc giữa ảnh, chất lượng và nguồn annotation, kích thước đầu vào. Nếu dữ liệu có ít group, độ nhạy theo split/seed quan trọng; nếu nhiều ảnh nhưng ít điều kiện, mô hình có thể tận dụng shortcut camera hay ánh sáng. Đây là rủi ro thiết kế cần kiểm tra, không phải mô tả dữ liệu dự án.

Augmentation cũng là giả định, không phải dữ liệu mới độc lập. Flip, crop, resize, blur, noise hay color jitter chỉ hợp lệ khi giữ nguyên nhãn và ý nghĩa đầu ra. Với detection/segmentation, ảnh và target phải biến đổi đồng bộ; crop có thể cắt mất vật thể, flip có thể đảo ý nghĩa hướng, còn màu sắc có thể chính là tín hiệu cần phát hiện. Phải ghi phép biến đổi, tham số/phân phối, nơi áp dụng, seed, thứ tự với normalize và lý do nhãn được giữ. Validation/test không nên bị biến đổi ngẫu nhiên ngoài condition đã đăng ký.

“Nếu thêm blur để giống xưởng thì đã kiểm tra domain shift chưa?” Minh hỏi.

“Chưa,” Linh nói. “Ta mới nêu giả thuyết về một condition.”

Shift phải được định nghĩa giữa các population hoặc điều kiện có provenance—chẳng hạn camera, lô, vị trí hay ánh sáng—không suy ra vì hai ảnh trông khác nhau. Domain generalization trên các domain tách biệt và thay đổi tỷ trọng subpopulation là những estimand khác nhau; không có metadata thì loại shift có thể chưa nhận diện được. Các benchmark ImageNet-C, ImageNet-V2 và WILDS cung cấp ngôn ngữ, bối cảnh và cảnh báo hữu ích, nhưng kết quả của chúng không phải bằng chứng shift hay robustness của Chronicle. Bền với một loại corruption cũng không chứng minh bền với loại khác.

Việc chọn augmentation, checkpoint, learning rate hay nhánh fine-tuning cũng là một phần của protocol. DomainBed nhấn mạnh rằng chọn mô hình bằng cách nhìn vào test domain biến test thành oracle; validation và điều kiện chọn phải được định trước. Ở đây chưa có test lock, domain field hay model selection rule nào được xác minh.

## Phép kiểm tra nhỏ, và điều nó không nói

Chúng tôi có một phép kiểm tra Python cục bộ với hai provenance record viết tay: một nhánh pretrained tổng hợp và một nhánh random. Nó xác nhận cấu trúc có các trường provenance cần thiết, hai kiểu khởi tạo tách biệt, transform được khai báo chung và nhánh random không mang checkpoint. Lệnh kết thúc mã 0 và output báo all_checks_pass: true.

Đây là **synthetic protocol check**, không chạy model và không đọc ảnh, nhãn, checkpoint hay dự đoán của dự án. Nó chỉ cho thấy assertion trên fixture tự tạo vượt qua; không xác thực checkpoint thật, license, tải offline, khả năng tương thích, transfer, accuracy, recall, loss, latency, memory hay lựa chọn model.

## Quay lại bảng hai cột

An hỏi tôi có thể đưa nhánh nào cho người vận hành. Tôi không chọn nhánh. Task và output/action vẫn chưa xác nhận; chưa biết head, taxonomy, loss, metric hay đơn vị đánh giá. Huy chưa xác minh bytes, checksum, license, cache và transform của bất kỳ checkpoint dự án nào. Linh chưa có group/domain và split để định nghĩa “ít” hoặc đánh giá chuyển miền. Dòng pretrained=True chỉ còn là một candidate branch trong notebook hư cấu, không phải bằng chứng rằng weights có sẵn.

Chúng tôi ghi các phụ thuộc cho lần sau: An xác nhận action/output; Minh truy nguồn đơn vị mẫu và transform thực tế; Linh khóa taxonomy, group, split và quy tắc bất định; Huy lập manifest chỉ cho artifact được phép dùng. Sau đó mới có thể đăng ký nhánh pretrained/random, freeze policy, budget, seed và evaluation condition. Chưa có quyết định mô hình nào phát sinh từ chương này.
