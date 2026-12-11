---
title: "Chương 1: Chạm vào triệu chứng"
datePublished: 2026-12-11T14:13:18.383Z
cuid: cmxj2g69r000002q35dlugm5s
slug: ch-ng-1-ch-m-v-o-tri-u-ch-ng

---

![Sơ đồ tách ảnh màu 4×4 pixel thành ba ma trận cường độ kênh Red, Green, Blue trong khoảng 0 đến 255](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/cf7dc80d-467f-4041-85a1-680834132e9f.png align="center")

*Biểu diễn ảnh số thành ba kênh cường độ R, G, B và ma trận pixel 4×4.*

## Tin nhắn lúc task còn dang dở

Thứ Năm, 29-01-2026, tôi đang khép một task sprint còn dở thì điện thoại sáng lên. Tin nhắn của Minh chỉ có một dòng: “Anh ơi, em gặp vấn đề này chưa biết giải quyết ra sao…”

Tôi gọi lại. Minh nói CNN hiện tại có validation mà nhóm vẫn xem là tốt, nhưng trong một lần thử nội bộ khi ánh sáng và vị trí camera thay đổi, có vẻ mô hình bỏ sót lỗi bề mặt. Cậu chưa gửi ảnh, nhãn, dự đoán, ngưỡng quyết định hay cách tính validation. “Có vẻ” là mức chính xác duy nhất tôi có thể dùng lúc đó. Chúng tôi cũng chưa biết từ *lỗi* đang chỉ một nhãn cho cả sản phẩm, một vùng cần khoanh hay từng pixel trên bề mặt.

“Hay mình thử Transformer?” Minh hỏi.

Tôi hiểu phản xạ ấy. Kiến trúc mới tạo cảm giác rằng ta đang hành động. Nhưng đề xuất đó chưa chứng minh CNN là nguyên nhân. Điều kiện chụp, đường xử lý ảnh, nhãn, cách chia dữ liệu, metric, ngưỡng quyết định và giới hạn mô hình đều còn là khả năng; thiếu mẫu, protocol và log nên chưa có cơ sở xếp hạng chúng. Đây là suy luận từ chính những dấu vết đang vắng mặt trong cảnh hư cấu, không phải kết quả phân tích pipeline.

Tôi hỏi chính xác điều gì đã đổi trong lần thử.

“Em nhớ là lúc đó bên thử có chỉnh lại gá camera và đèn,” Minh đáp. “Nhưng em không chắc bản ghi thu nhận có giữ mấy thông tin ấy không. Em phải lục lại.”

Chi tiết ấy có ích về mặt vận hành: thay vì hỏi chung chung “ảnh có khác không?”, chúng tôi có hai trường cần tìm—cấu hình gá và cấu hình chiếu sáng—cùng câu hỏi liệu chúng có được gắn với từng ảnh hay không. Nhưng đó chỉ là hồi ức chưa kiểm chứng của Minh trong câu chuyện, không phải phát hiện rằng metadata đã mất hoặc pipeline đã thay đổi.

Tôi mở một trang mới, ghi ba dòng: **ảnh vào**, **câu trả lời ra**, **đường đi ở giữa**. Nếu không nói chính xác ba thứ ấy, chúng tôi có thể đổi model mà vẫn giữ nguyên một câu hỏi sai.

## Ảnh không phải một khối bí ẩn

Ảnh số có thể được xem như một lưới vị trí, mỗi vị trí chứa một hoặc nhiều giá trị. Vị trí mẫu trong lưới thường được gọi là pixel. Pixel không tự nói rằng nó là vết xước, vết lõm hay nền tốt; ý nghĩa đó đến từ nội dung, cách gán nhãn và câu hỏi mà hệ thống phải trả lời.

Với ảnh xám đơn giản, mỗi vị trí có một giá trị. Một cách biểu diễn màu phổ biến dùng ba thành phần đỏ, lục và lam—RGB. Ta có thể hình dung pixel màu là một bộ ba số. Tuy nhiên, tên RGB chưa cho biết toàn bộ biểu diễn: thứ tự lưu, kiểu số, dải giá trị, cách giải mã và phép chuyển đổi từ camera vẫn phải được xác minh trong pipeline cụ thể. Việc ảnh nhìn đúng màu trên màn hình không chứng minh tensor đi vào model dùng đúng thứ tự channel hoặc đúng dải số.

Để mô tả cấu trúc ấy, ta đặt tên cho các trục:

- **H** (*height*): số hàng pixel, tức chiều cao;
- **W** (*width*): số cột pixel, tức chiều rộng;
- **C** (*channel*): số kênh giá trị tại mỗi vị trí;
- **N**: số ảnh trong một batch.

Một ảnh RGB cao `H`, rộng `W` có thể được lưu theo **HWC**: hàng, cột, channel. Cùng các giá trị đó cũng có thể được tổ chức theo **CHW**: channel, hàng, cột. Khi thêm một nhóm ảnh, **NHWC** và **NCHW** đặt trục batch ở đầu nhưng đặt channel ở vị trí khác nhau. Tên trục mô tả cách đánh chỉ số, không mô tả ý nghĩa nghiệp vụ của ảnh.

Trong API `torch.nn.Conv2d` của PyTorch 2.15, input có batch được mô tả theo N, C, H, W. Đó là quy ước của API và phiên bản được dẫn, không phải quy luật bắt buộc cho mọi thư viện, tệp ảnh hay camera.

### Theo dõi một toy image qua các trục

Để thấy phép đổi trục mà không lẫn với dự án, tôi dùng một ảnh RGB đồ chơi cao hai pixel, rộng ba pixel. Trong HWC, shape là `(2, 3, 3)`: hai hàng, ba cột, ba channel.

Hàng đầu chứa ba pixel đỏ `(255, 0, 0)`, lục `(0, 255, 0)` và lam `(0, 0, 255)`. Hàng thứ hai là `(10, 20, 30)`, `(40, 50, 60)`, `(70, 80, 90)`. Đây là dữ liệu tổng hợp trong dải `[0,255]`, không được chụp từ sản phẩm hay camera nào.

Đổi sang CHW nghĩa là gom cùng một channel thành một mặt phẳng:

- mặt phẳng đỏ: `[255, 0, 0]` và `[10, 40, 70]`;
- mặt phẳng lục: `[0, 255, 0]` và `[20, 50, 80]`;
- mặt phẳng lam: `[0, 0, 255]` và `[30, 60, 90]`.

Ba mặt phẳng, mỗi mặt phẳng `2×3`, tạo shape `(3, 2, 3)`. Không giá trị nào bị sửa; chỉ vị trí của các trục thay đổi.

Ta có thể viết chính xác ánh xạ ấy bằng chỉ số:

```text
chw[c, h, w] = hwc[h, w, c]
```

Nếu thêm batch chỉ có một ảnh:

```text
nchw[0, c, h, w] = chw[c, h, w]
```

Shape khi đó là `(1, 3, 2, 3)`: một ảnh, ba channel, hai hàng, ba cột.

Đây không phải thao tác “duỗi phẳng rồi ép lại” tùy ý. Một phép reshape có thể giữ nguyên số phần tử mà ghép sai giá trị vào channel. Ví dụ, số `255` ở `hwc[0,0,0]` phải đến đúng `chw[0,0,0]`; số `20` ở `hwc[1,0,1]` phải đến `chw[1,1,0]`. Chỉ nhìn tổng cộng 18 số hoặc nhìn shape đích là chưa đủ. Ta cần kiểm tra ánh xạ tọa độ, một vài giá trị biết trước, hoặc phép đổi ngược.

Artifact của chương thực hiện đúng bài toán nhỏ đó bằng Python thuần: tạo danh sách HWC tổng hợp, chuyển sang CHW, thêm batch NCHW, rồi kiểm tra shape, range và khả năng đổi ngược. Run ghi `PASS` trên Python 3.15.2, CPU, không dùng NumPy hay PyTorch. Quan sát này chỉ xác nhận bookkeeping của danh sách đồ chơi; nó không kiểm tra giải mã ảnh, chuẩn hóa, CNN hay dữ liệu dự án.

Quy tắc tổng quát vẫn dễ tính. Ảnh RGB cao 5, rộng 7 có thể có HWC `(5,7,3)` hoặc CHW `(3,5,7)`. Hai ảnh như vậy tạo NHWC `(2,5,7,3)` hoặc NCHW `(2,3,5,7)`. Nếu một toán tử chờ NCHW nhưng nhận NHWC, nó có thể đọc `H` như số channel, đọc `W` như chiều cao, rồi từ chối shape hoặc tính trên ý nghĩa trục sai, tùy toán tử.

Shape đúng cũng chưa bảo đảm nội dung số đúng. Hoán đổi đỏ và lam, đổi `uint8` sang số thực, chia cho một hằng số, crop, resize hoặc normalize đều có thể cho tensor có shape hợp lệ nhưng giá trị khác. Vì vậy, câu hỏi kỹ thuật không dừng ở “shape là gì?” mà phải gồm “giá trị này được tạo ra ở bước nào, theo quy ước nào?”.

### Quay lại cuộc gọi: cần xin dấu vết nào?

Tôi đọc lại ba dòng trên trang. Phần vừa phân tích đã biến chữ *ảnh* thành một yêu cầu cụ thể hơn: với mỗi ca Minh gọi là bỏ sót, chúng tôi cần biết đâu là ảnh gần nguồn nhất có thể truy xuất, đâu là tensor ngay trước model, shape theo tên trục nào, kiểu dữ liệu và dải giá trị gì, và những phép biến đổi nào nằm giữa chúng.

“Em có giữ ảnh gốc không, hay chỉ còn ảnh đã export để xem?” tôi hỏi.

“Em chưa dám nói,” Minh đáp. “Có thư mục của lần thử, nhưng phải đối chiếu code và file mới biết cái nào là đầu ra camera, cái nào đã qua bước xử lý.”

Câu trả lời không xác nhận bất kỳ mismatch nào. Nó chỉ loại bỏ một cách làm ẩu: chúng tôi sẽ không lấy ảnh hiển thị trong một thư mục rồi mặc định đó là đúng tensor mà CNN đã nhận. Minh nhận việc tìm đường dẫn ảnh, code phiên bản liên quan và trường metadata nếu có. Tôi thêm một yêu cầu: chọn một ca validation và một ca thử nội bộ có thể truy nguyên, không cần gom một bảng lớn trước khi biết mình đang so sánh gì. Việc kiểm tra sẽ là: hai ảnh đi qua các bước nào, mỗi bước nhận và trả shape/range gì, và dấu vết về gá camera hay ánh sáng có còn gắn được với ảnh không. Đây mới là yêu cầu cho lần kiểm tra sau, chưa phải một test đã chạy.

## “Bỏ sót” thuộc loại câu trả lời nào?

Ngay cả khi lần được đường đi ảnh, chúng tôi vẫn chưa biết model phải trả lời ở mức nào. Cùng một bề mặt, ba tác vụ thường gặp tạo ba loại đầu ra khác nhau.

**Phân loại (classification)** gán nhãn hoặc điểm số cho toàn ảnh hay toàn đối tượng: chẳng hạn *đạt* hoặc *lỗi*. Một quy tắc dùng score và threshold có thể biến điểm số thành quyết định. Nhưng nhãn toàn ảnh không tự chỉ vị trí vết lỗi.

**Phát hiện đối tượng (object detection)** trả lời có vùng nào cần quan tâm và vùng ấy ở đâu, thường bằng hộp giới hạn, nhãn và điểm số. Hộp giúp định vị tương đối nhưng không mô tả chính xác đường biên từng pixel.

**Phân đoạn (segmentation)** tạo nhãn theo vị trí không gian, thường dưới dạng mask cho biết pixel nào thuộc nền hay vùng lỗi. Mask có thể biểu diễn hình dạng chi tiết hơn, nhưng đòi hỏi mục tiêu và nhãn tương ứng; nó không mặc nhiên tốt hơn nếu thao tác thực tế chỉ cần quyết định đạt/lỗi.

Ba tác vụ không phải ba bậc trên một thang “thông minh”. Chúng trả lời các câu hỏi khác nhau và cần cách gán nhãn, định nghĩa lỗi, đơn vị đánh giá khác nhau. Trong classification, “bỏ sót” có thể là một ảnh lỗi bị quyết định thành đạt. Trong detection, nó có thể là một vùng không có hộp phù hợp. Trong segmentation, nó có thể là vùng pixel lỗi không xuất hiện trong mask. Suy luận này dựa trên chính sự khác nhau giữa các đầu ra được tài liệu hóa; nó không xác định dự án đang dùng tác vụ nào.

Tôi hỏi Minh: “Lần thử ấy, người xem nói máy bỏ sót vì cả sản phẩm bị báo đạt, hay vì màn hình không chỉ ra đúng chỗ?”

“Em chỉ nhận lại câu là bỏ sót,” cậu nói. “CNN hiện tại xuất score cho ảnh, nhưng em chưa chắc bên vận hành kỳ vọng chỉ một quyết định hay còn cần vị trí để kiểm lại.”

Đó là một phân biệt quan trọng. Thông tin về score là mô tả hư cấu Minh nhớ lại, chưa có cấu hình hay output để kiểm chứng; còn yêu cầu của người vận hành vẫn bỏ ngỏ. Nếu nhu cầu chỉ là quyết định toàn sản phẩm, chúng tôi cần hỏi nhãn toàn ảnh được định nghĩa ra sao và threshold nào biến score thành quyết định. Nếu họ cần tìm vết để kiểm lại, một score toàn ảnh có thể chưa đủ dù classification đúng theo nhãn của nó. Nếu họ cần diện tích hay đường biên, câu hỏi lại khác. Chúng tôi chưa được phép chọn detection hay segmentation chỉ vì chúng cung cấp đầu ra chi tiết hơn.

Kiến thức về taxonomy vì vậy tạo ra yêu cầu thứ hai, tách khỏi yêu cầu pipeline. Minh sẽ xin đúng mô tả thao tác từ người phụ trách thử nội bộ: khi hệ thống báo kết quả, người vận hành cần **quyết định**, **vị trí**, hay **mask**? Đồng thời cậu sẽ tìm schema nhãn hiện có: nhãn nằm ở cấp ảnh, hộp hay pixel; từ *bỏ sót* được đối chiếu với trường nào. Chỉ khi hai câu trả lời khớp nhau, chúng tôi mới biết cần tính false negative ở đơn vị gì và mẫu nào phải đưa vào hồ sơ.

## Giữ các lời giải thích cạnh tranh

Trang ghi chú lúc này có hai nhánh kiểm tra rõ hơn, nhưng chưa có nguyên nhân. Tôi cô đọng các khả năng thành bốn cụm thay vì kéo dài một danh sách lỗi tưởng tượng.

**Điều kiện thu nhận và đường xử lý** là cụm thứ nhất. Hồi ức về việc chỉnh gá và đèn khiến metadata của từng ca đáng tìm; shape, channel, dtype, range, crop, resize và normalize khiến đường từ file đến tensor đáng truy vết. Chưa điều nào chứng minh condition shift hay pipeline mismatch đã xảy ra.

**Nhãn và định nghĩa tác vụ** là cụm thứ hai. Nếu “lỗi” không được định nghĩa nhất quán, hoặc người vận hành cần vị trí trong khi model chỉ trả score toàn ảnh, đổi backbone không tự giải quyết độ lệch giữa câu hỏi và câu trả lời.

**Cách đánh giá** là cụm thứ ba: train/validation được chia theo ảnh, sản phẩm, lô hay phiên chụp; metric nào được gọi là tốt; threshold nào được dùng; một điểm tổng hợp có che nhóm lỗi quan trọng không. Chúng tôi chưa có bằng chứng về leakage, split sai hay threshold không phù hợp—chỉ có các trường cần truy xuất trước khi diễn giải chữ *tốt*.

**Mô hình và huấn luyện** là cụm cuối. CNN hiện tại có thể chưa học được tín hiệu cần thiết trong cấu hình ấy; cũng có thể kiến trúc không phải nút thắt. Chưa có phép đối chứng nào tách khả năng này khỏi dữ liệu, mục tiêu, pipeline hay quy tắc quyết định. Nhiều yếu tố có thể cùng tồn tại.

Transformer vẫn nằm trên bàn như một ứng viên, nhưng không còn là bước đầu tiên. Một kiến trúc khác không tự sửa metadata thiếu, nhãn lệch mục tiêu hoặc tensor bị diễn giải sai; ngược lại, chưa có gì chứng minh CNN hiện tại đủ tốt. Vì thế chúng tôi tạm hoãn verdict kiến trúc, không phải quyết định giữ CNN hay loại Transformer.

## Handoff

Trước khi cúp máy, tôi đọc lại hai gói việc để tránh biến chúng thành một yêu cầu mơ hồ.

Minh sẽ chọn các trường hợp có thể truy nguyên trong phạm vi dự án hư cấu và mang theo: tham chiếu tới ảnh gần nguồn nhất còn giữ được; prediction/score và nhãn hiện có nếu tìm thấy; phiên bản code hoặc cấu hình đã xử lý ảnh; các trường về lần chụp, gá camera và ánh sáng nếu chúng thực sự được ghi. Cậu sẽ không điền phần thiếu bằng trí nhớ. Song song, cậu sẽ xin một câu mô tả đầu ra mà người vận hành cần và schema nhãn đang dùng.

Tôi sẽ chuẩn bị bảng truy vết cho từng bước: tên bước, input, output, shape kèm tên trục, dtype, range, phép biến đổi, artifact hoặc cấu hình chứng minh. Sau đó mới truy cách tạo split, metric và threshold. Nếu không tìm thấy một trường, chúng tôi ghi *không có dấu vết* thay vì suy ra nó đã không tồn tại. Nếu tìm thấy hai đường xử lý, chúng tôi mới thiết kế phép so sánh có kiểm soát; còn nếu chỉ có một đường, giả thuyết mismatch phải chịu khả năng bị bác bỏ.

Minh nhắc lại rằng cậu vẫn muốn thử Transformer. Tôi nói tôi cũng không loại hướng ấy, nhưng lần thử chỉ có ý nghĩa khi đầu vào, đầu ra và phép đo đủ rõ để kiến trúc mới có thể thất bại một cách có thông tin.

Chúng tôi kết thúc bằng một quyết định thủ tục: chưa đổi kiến trúc; trước hết dựng hồ sơ của một ca có thể truy nguyên. Câu hỏi tôi giao lại cho Minh không còn là “CNN hay Transformer?”, mà là: **từ lúc camera ghi hình đến lúc score xuất hiện, ảnh ấy đã đi qua chính xác những bước nào—và ở mỗi bước còn artifact nào để chứng minh?**