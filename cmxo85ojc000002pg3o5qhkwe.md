---
title: "Chương 38: Dự báo trong một hệ thống không bao giờ được phép ngừng hoạt động"
datePublished: 2026-12-15T04:51:57.397Z
cuid: cmxo85ojc000002pg3o5qhkwe
slug: predictive-healthcare-ch038
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Ba dấu giờ cùng ghi về một kết quả xét nghiệm, nhưng chúng trả lời ba câu hỏi khác nhau: kết quả mô tả lúc nào, lúc nào nó được công bố, và lúc nào hệ thống dự báo thực sự nhận được rồi xử lý xong. Linh đã hỏi về độ trễ và lúc hệ thống hỏng ở buổi trước. Hôm nay Nam và Huy trở lại, nên chúng tôi có thể lần theo câu hỏi đó từ dữ liệu đầu vào đến lúc phục vụ.

Tôi mở đầu bằng giới hạn của buổi làm việc. Chúng tôi sẽ dựng một thiết kế ứng viên trên giấy và tính bằng một nhật ký mô phỏng hoàn toàn. Không có hệ thống nào chạy, không có SLA hay giá trị watermark hoặc TTL triển khai nào được chọn. Hợp đồng thận tạm thời vẫn giữ nguyên.

## Một kết quả, ba dấu giờ

Huy chia bảng thành ba cột: thời điểm sự kiện, thời điểm sẵn có và thời điểm đến rồi xử lý tại hệ thống. Anh không cho phép chúng tôi dùng một cột thay cho cột khác. Nam vẽ trục thời gian bên dưới để chỉ ra thứ tự chúng có thể xuất hiện.

Chúng tôi bắt đầu với `Observation` trong FHIR R4. Trường `status` là bắt buộc. Phần tài liệu chúng tôi đối chiếu hiển thị các mã `registered`, `preliminary`, `final`, `amended` rồi bị cắt. Hướng dẫn được ghi nhận cho biết nếu không thể hoàn thành phép đo, chẳng hạn mẫu không đạt hoặc người hành nghề hủy lệnh, trạng thái nên chuyển thành `cancelled`; chi tiết nên được mã hóa trong `dataAbsentReason` hoặc `valueCodeableConcept`. Đoạn tài liệu bị cắt không đủ để suy ra toàn bộ danh sách mã hay thứ tự chuyển trạng thái. Quy tắc chỉ dùng bản ghi `final` trong ví dụ hôm nay là quy ước của chúng tôi, không phải yêu cầu của HL7.

Đồng hồ sự kiện nằm ở `effective[x]`. Trường này có cardinality `0..1`, nghĩa là có thể vắng mặt hoặc có một giá trị, với các dạng như `effectiveDateTime`, `effectivePeriod`, `effectiveTiming` hoặc `effectiveInstant`. Nó mô tả lúc giá trị được khẳng định là đúng. Với đối tượng sinh học, đó thường là thời điểm liên quan về sinh lý, như lúc lấy mẫu hay làm thủ thuật. Nguồn có thể không biết chính xác thời điểm ấy.

Đồng hồ thứ hai là `issued`, cũng có thể vắng mặt hoặc có một giá trị kiểu instant. Nó ghi ngày giờ phiên bản tài nguyên này được cung cấp cho người hành nghề. Đây là thời điểm gắn với phiên bản, không cho biết khi nào đường ống dự báo nhận và xử lý xong phiên bản đó. Muốn biết giá trị bắt đầu dùng được ở hệ thống, ta cần một trường hoặc quy tắc riêng.

Đó là suy luận thiết kế của chúng tôi từ hai trường có phạm vi khác nhau. Không thể lấy `effective[x]` làm thời điểm sẵn có. Một thời điểm từ nguồn cũng chưa chứng minh hệ thống dự báo đã nhận dữ liệu. Vì vậy, với phép nối tại mốc T, thiết kế phải kiểm rằng phiên bản và trạng thái được chọn đã được hệ thống nhận, xử lý thành công và sẵn dùng không muộn hơn T. `issued` một mình không đáp ứng điều kiện này. Chúng tôi cũng không gán nghĩa cho `meta.lastUpdated`, vì tài liệu đã đối chiếu trong phần này không xác minh trường đó.

Hai trường còn lại giúp mô tả nội dung quan sát. `category` phân loại quan sát ở mức cao. `code` là mã loại quan sát bắt buộc. Nếu `code` trùng với mã của một thành phần thì phần tử giá trị tương ứng không được xuất hiện. `dataAbsentReason` chỉ có mặt khi `value[x]` vắng mặt. Những quy tắc này mô tả tài nguyên, không quy định vận chuyển, thứ tự giao nhận hay bảo đảm giao hàng.

Nam nhìn ba cột rồi hỏi: “Vậy có lúc bản ghi đã được phát hành nhưng chưa tới tay hệ thống mình?”

“Đúng,” Huy đáp. “Và lúc nó tới, đồng hồ sự kiện vẫn có thể chỉ về quá khứ.”

## Watermark chỉ ước lượng dữ liệu đã đến

Trong xử lý dòng, đồng hồ hệ thống ghi thời gian xử lý một phần tử ở từng giai đoạn. Đồng hồ sự kiện ghi lúc sự kiện xảy ra theo dấu thời gian trên phần tử. Giữa hai mốc thường có độ trễ. Dữ liệu cũng có thể tới sai thứ tự hoặc không đều, nhất là khi qua các hệ thống trung gian hay máy chủ đóng dấu khác nhau.

Watermark là một ước lượng về lúc mọi dữ liệu thuộc một cửa sổ được kỳ vọng đã đến. Có thể hình dung nó như lời dự đoán “chắc sẽ không còn phần tử nào có dấu thời gian sớm hơn”. Vì đó là ước lượng, watermark không chứng nhận rằng quá khứ đã khép lại. Trong mô hình tài liệu, nguồn tạo watermark; mỗi tập dữ liệu có một watermark ước lượng độ đầy đủ, và nội dung được xem là đầy đủ khi watermark tiến tới vô cực.

Một phần tử được gọi là đến muộn nếu watermark đã đi qua cuối cửa sổ của nó mà phần tử vẫn xuất hiện. Người dùng có thể đặt khoảng trễ cho phép. Khi watermark vượt thời điểm lớn nhất của cửa sổ cộng khoảng trễ ấy, cửa sổ hết hạn và dữ liệu đến sau có thể bị loại. Cấu hình mặc định được mô tả phát kết quả khi ước tính mọi dữ liệu đã đến, rồi loại phần tử đến sau. Trong sách, tôi gọi lần phát đó là “đúng hạn” để tiện phân biệt. Đó là cách gọi của chúng tôi.

Bộ kích hoạt (trigger) quyết định cửa sổ phát kết quả khi nào. Trigger sớm phát trước khi dữ liệu đầy đủ, đổi độ trễ thấp lấy kết quả chưa hoàn chỉnh. Trigger có khả năng chạy muộn phát thêm sau khi watermark đi qua cuối cửa sổ, nhờ đó có thể tính cả dữ liệu tới trễ. Các trigger có thể dựa vào thời gian sự kiện, thời gian xử lý, số phần tử hoặc kết hợp các điều kiện. Mỗi lựa chọn đánh đổi độ đầy đủ, độ trễ và chi phí. Đây là khái niệm từ tài liệu, không phải mô tả hệ thống truyền phát mà chúng tôi đã dựng.

Phát sớm mua thời gian bằng dữ liệu chưa đầy; chờ muộn mua tính đầy đủ bằng thời gian chờ.

Để tự tính, tôi ghi quy tắc của bài tập. Kiểm tra dữ liệu trước. Sau đó khử trùng lặp theo mã sự kiện ổn định. Cuối cùng mới xét watermark. Với thời điểm xử lý τ, watermark minh họa là:

$$W(τ) = τ - 10\\text{ phút}$$

Sự kiện hợp lệ được xem là muộn theo quy tắc nếu thời điểm sự kiện nhỏ hơn `W(τ)` khi nó đến lần đầu. Trong bài tập, sự kiện muộn vẫn được áp dụng nhưng mang cờ. Mười phút là số đặt cho phép tính này, không phải cấu hình triển khai.

## Bảy lượt giao trong một buổi sáng

Nhật ký dưới đây có một thực thể, một đặc trưng số kiểu xét nghiệm và bảy lượt giao. Mọi giá trị và thời gian đều được đặt ra để dạy cách phân biệt đồng hồ. Không có dữ liệu người bệnh.

| Lượt | Mã | Sự kiện | Sẵn có | Đến nơi τ | Giá trị | Ghi chú |
|---|---|---|---|---|---|---|
| D1 | e1 | 10:00 | 10:04 | 10:04 | 1.0 | hợp lệ, `final` |
| D2 | e2 | 10:06 | 10:09 | 10:09 | 1.4 | hợp lệ, `final` |
| D3 | e2 | 10:06 | 10:09 | 10:11 | 1.4 | lặp lại của D2 |
| D4 | eX | thiếu | thiếu | 10:15 | ERR | hỏng, không phải số |
| D5 | e5 | 10:18 | 10:19 | 10:19 | 1.8 | hợp lệ, `final` |
| D6 | e3 | 10:12 | 10:20 | 10:20 | 2.0 | hợp lệ, `final` |
| D7 | e4 | 10:08 | 10:30 | 10:30 | 2.9 | hợp lệ, `final` |

R0 kiểm tra trước. D4 thiếu thời điểm sự kiện và có giá trị `ERR`, nên bị cách ly kèm lý do trước khi có thể đi vào phép tính watermark hay đặc trưng; không điền thay và không đưa hàng này vào đặc trưng. R1 khử lặp. D3 mang mã `e2` đã gặp ở D2, nên không được áp dụng lần nữa; lượt lặp chỉ được ghi nhận là bị chặn. Với năm sự kiện hợp lệ còn lại, R2 tính watermark như sau. Lề trong bảng bằng thời điểm sự kiện trừ watermark.

| Lượt | τ | W(τ) | Sự kiện | Lề | Phân loại sau độ ưu tiên |
|---|---|---|---|---|---|
| D1 e1 | 10:04 | 09:54 | 10:00 | +6 | đúng hạn, áp dụng |
| D2 e2 | 10:09 | 09:59 | 10:06 | +7 | đúng hạn, áp dụng |
| D3 e2 lặp | 10:11 | 10:01 | 10:06 | +5 | bị khử trùng lặp, không áp dụng lại |
| D4 eX | 10:15 | — | thiếu | — | cách ly tại R0, chưa tới bước watermark |
| D5 e5 | 10:19 | 10:09 | 10:18 | +9 | đúng hạn, áp dụng |
| D6 e3 | 10:20 | 10:10 | 10:12 | +2 | đúng hạn, áp dụng |
| D7 e4 | 10:30 | 10:20 | 10:08 | −12 | muộn theo quy tắc, áp dụng kèm cờ |

Các lề dương của e1, e2, e5 và e3 cho thấy chúng đúng hạn theo watermark. Lề −12 của e4 khiến nó là sự kiện muộn duy nhất trong năm sự kiện được áp dụng. D6 cho thấy vì sao phân loại này không đủ để quyết định giá trị đã dùng được hay chưa. e3 đúng hạn theo watermark nhưng chưa tới hệ thống trước 10:20.

Hai trục “muộn theo watermark” và “chưa sẵn có” vì thế phải được theo dõi riêng.

Thời gian từ sự kiện tới lúc sẵn có ở nguồn lần lượt là 4 phút với e1, 3 phút với e2, 1 phút với e5, 8 phút với e3 và 22 phút với e4. Đây là phép trừ giữa hai dấu giờ trong nhật ký, không phải kết quả đo từ một hệ thống thật.

Nam chỉ hai dấu giờ của e3. “Đúng hạn theo watermark không đồng nghĩa đã sẵn sàng ở hệ thống.”

Minh nhìn bảng phân loại. “Nếu e2 đến hai lần, ta có sáu lần áp dụng. Và nếu đã xử lý theo lúc đến, cứ bỏ qua cột sẵn có rồi lấy giá trị mới nhất theo thời điểm sự kiện, dữ liệu sẽ đầy đủ hơn.”

Linh viết phép kiểm số lượng trước khi trả lời. Bảy lượt giao gồm năm sự kiện duy nhất được áp dụng, một lượt trùng bị chặn và một hàng bị cách ly. Sự kiện muộn e4 là một trường hợp nằm trong năm sự kiện được áp dụng, không phải một nhóm loại trừ ngang hàng:

$$7 = 5 + 1 + 1$$

“Nếu đếm sáu lần áp dụng, anh đã tính D3 hai lần,” Linh nói. Minh sửa lời mình. “Một lượt giao lại không tạo ra lần áp dụng thứ hai. Còn lấy một giá trị chỉ vì nó có trong nhật ký thì chưa chắc hệ thống đã nhìn thấy nó.”

## Nối hồi cứu phải tái dựng điều hệ thống biết

Phép nối điểm-theo-thời-gian tái dựng đặc trưng tại một mốc trong quá khứ. Với mỗi hàng thực thể có thời điểm T, phép nối quét ngược từ T trong khoảng thời hạn hiệu lực (time-to-live, TTL) của đặc trưng. TTL được tính từ thời điểm của từng hàng thực thể, không tính từ lúc truy vấn được chạy. TTL ba mươi phút trong bài tập là một con số minh họa.

Mặc định được mô tả trong tài liệu chỉ ràng buộc thời điểm sự kiện. Nếu có cột thời gian tạo, cột này mặc định dùng để khử trùng lặp các hàng cùng thời điểm sự kiện, giữ hàng có thời gian tạo mới nhất. Nó không tự loại giá trị được tạo sau mốc thực thể. Vì vậy, một kết quả hồi cứu có thể chứa giá trị được điền bù sau đó.

Đó chính là con đường trong đề xuất đầu tiên của Minh: đúng theo đồng hồ sự kiện nhưng rò rỉ theo đồng hồ sẵn có.

Lọc thời gian tạo giúp loại kiểu rò rỉ ấy. Trong phép nối này, hàng có thời gian tạo rỗng bị loại khi bật bộ lọc. Một số kho ngoại tuyến không hỗ trợ tùy chọn đó và sẽ báo lỗi. Tuy nhiên, thời gian tạo ở nguồn chỉ là một phần của câu trả lời vận hành. Để nói hệ thống dự báo biết gì tại T, thiết kế phải yêu cầu đồng thời:

- thời điểm sự kiện không muộn hơn T;
- thời điểm công bố hoặc sẵn có ở nguồn không muộn hơn T;
- thời điểm dữ liệu đến hệ thống dự báo và được xử lý thành công không muộn hơn T;
- phiên bản và trạng thái được chọn là những gì hệ thống đã thấy tại T.

Điều kiện đến và xử lý là bổ sung cần thiết để tái dựng biên phục vụ. Trong nhật ký này, thời điểm sẵn có và thời điểm đến trùng nhau ở mọi sự kiện hợp lệ được áp dụng lần đầu. Vì thế, điều kiện bổ sung không đổi các kết quả đã tính, nhưng ví dụ chưa thử tình huống dữ liệu công bố trước T rồi đến hệ thống sau T. Nếu lịch sử nhận và xử lý không được lưu, không thể khẳng định phép nối hồi cứu tái dựng chính xác điều hệ thống biết.

Tài liệu mô tả bộ lọc thời gian tạo nhằm giữ giá trị điền bù khỏi dữ liệu huấn luyện và tái hiện điều cửa hàng trực tuyến đã phục vụ, với giả định thời gian tạo phản ánh thời điểm giá trị sẵn có trên tuyến. Tài liệu được đối chiếu không xác lập API, độ tươi hay bảo đảm phục vụ của cửa hàng đó. Cách nối trực tuyến trong bài tập dưới đây là quy tắc của sách.

Linh chọn ba mốc truy vấn, T = 10:10, 10:15 và 10:25. Ứng viên phải có thời điểm sự kiện không sau T, tuổi không quá TTL ba mươi phút. Trong biến thể có lọc, giá trị còn phải sẵn có ở nguồn và đã đến, xử lý tại hệ thống không muộn hơn T. Chọn sự kiện mới nhất; nếu hòa thời điểm sự kiện thì chọn bản sẵn có mới nhất. Trong nhật ký này không có trường hợp hòa. Kết quả trực tuyến được tính riêng theo thứ tự áp dụng lần đầu.

Linh dừng ở hai ô đầu của bảng. “Hai ô này, anh phải đọc cột sẵn có trước.”

| T | Có lọc sẵn có | Không lọc sẵn có | Trực tuyến theo lượt áp dụng |
|---|---|---|---|
| 10:10 | e2 = 1.4, tuổi 4 | e4 = 2.9, tuổi 2, dẫn rò rỉ +20 | e2 = 1.4, tuổi sự kiện 4 |
| 10:15 | e2 = 1.4, tuổi 9 | e3 = 2.0, tuổi 3, dẫn rò rỉ +5 | e2 = 1.4, tuổi sự kiện 9 |
| 10:25 | e5 = 1.8, tuổi 7 | e5 = 1.8, tuổi 7, — | e3 = 2.0, tuổi sự kiện 13 |

Ở 10:10, bộ lọc giữ e2 = 1.4. Không lọc thì chọn e4 = 2.9, dù e4 chỉ tới lúc 10:30, muộn hơn truy vấn hai mươi phút. Ở 10:15, bộ lọc vẫn chọn e2. Không lọc chọn e3 = 2.0, dù e3 chỉ tới lúc 10:20, muộn hơn năm phút. Đến 10:25, cả hai phép nối hồi cứu chọn e5 = 1.8.

Vậy bỏ lọc làm hai trong ba kết quả hồi cứu khác đi, tại 10:10 và 10:15. Hai kết quả ấy chứa thông tin tương lai so với hệ thống tại T. Minh nhìn lại đề xuất của mình. “Bảng đầy đủ hơn vì có cả hai giá trị kia, nhưng chỉ người dựng bảng sau này mới biết chúng. Lúc đó hệ thống chưa nhận được.”

Quy tắc trực tuyến của bài tập giữ giá trị được áp dụng gần nhất theo thứ tự xử lý. Tại 10:10 và 10:15, kết quả là e2 = 1.4. Tại 10:25, kết quả là e3 = 2.0. e3 đến lúc 10:20, sau e5 lúc 10:19, nên ghi đè e5 theo thứ tự xử lý. Nhưng thời điểm sự kiện của e3 là 10:12, cũ hơn thời điểm 10:18 của e5.

Hàng bị cách ly và lượt giao lặp không làm thay đổi hai kết quả trực tuyến đầu tiên.

So sánh trực tuyến với phép nối hồi cứu có lọc cho thấy một kết quả khác tại 10:25. Hai phần ba là phân kỳ do thiếu lọc sẵn có trong phép nối hồi cứu. Một phần ba là phân kỳ do ghi đè theo thứ tự xử lý ở đường trực tuyến. Hai tỷ lệ mô tả hai cơ chế riêng.

Tuổi đặc trưng tại mốc truy vấn bằng T trừ thời điểm sự kiện của giá trị thắng. Có lọc cho tuổi 4, 9 và 7 phút. Không lọc cho 2, 3 và 7 phút, nhưng hai giá trị đầu dẫn rò rỉ lần lượt 20 và 5 phút. Trực tuyến cho tuổi 4, 9 và 13 phút. TTL ba mươi phút không loại ứng viên nào. Không có hai ứng viên hòa thời điểm sự kiện, nên TTL và quy tắc phá hòa được khai báo nhưng chưa được kiểm tra bằng tình huống biên trong ví dụ này.

Nếu tính tuổi theo lúc đến thay vì lúc sự kiện, ba giá trị trực tuyến có tuổi lần lượt 1, 6 và 5 phút. Bởi vậy, ở 10:25, e3 vừa tới hệ thống năm phút trước nhưng mang giá trị của một sự kiện đã xảy ra mười ba phút trước.

Hai kết quả không lọc trông mới hơn hai và sáu phút nếu chỉ nhìn tuổi sự kiện, nhưng chúng dùng giá trị trước khi hệ thống có thể nhận. Nhật ký minh họa thứ tự và sự khác biệt giữa các đồng hồ. Nó không đo độ trễ, thông lượng hay SLA.

## Độ trễ, quá tải và đường lui

Tôi tách phần thiết kế khỏi phép tính nhật ký. Độ trễ đầu-cuối có thể được theo dõi bằng các khoảng từ sự kiện tới sẵn có, nạp và kiểm tra, tính đặc trưng, chấm điểm rồi phát cảnh báo. Mỗi khoảng là một ô cần đo, không phải con số đã có. Thông lượng bền vững bị giới hạn bởi giai đoạn chậm nhất khi có tải. Tuổi đặc trưng tại lúc chấm là một phép tính khác. Không thể cộng các nhãn giờ giả định trong nhật ký rồi gọi kết quả là ngân sách dịch vụ.

Nam đề nghị các quy tắc ứng viên cho đường ống. Dữ liệu lỗi được kiểm tra và cách ly trước mọi bước khác. Trong thiết kế hoàn chỉnh, huấn luyện hồi cứu và phục vụ phải dùng cùng một quy tắc điểm-theo-thời-gian: thời gian sự kiện, TTL, sẵn có ở nguồn, đến và xử lý tại hệ thống, cùng phiên bản đã thấy tại mốc. Mọi khác biệt còn lại phải được đo và ghi nhận rõ. Cột trực tuyến trong bài tập dùng thứ tự áp dụng như một quy tắc riêng có chủ ý, để lộ phân kỳ tại 10:25; nó chưa đáp ứng yêu cầu về một quy tắc chung. Khử trùng lặp dùng mã sự kiện ổn định để lượt giao lại không tạo lần áp dụng mới.

Khi tầng dưới không theo kịp, thiết kế phải chọn rõ giữa xếp hàng, loại bỏ việc ưu tiên thấp hoặc chuyển sang dự phòng. Xếp hàng không giới hạn hay loại bỏ âm thầm đều không chấp nhận được. Tín hiệu loại bỏ, thứ tự ưu tiên và thời gian giữ khóa khử lặp vẫn là các quyết định bỏ ngỏ.

Huy bổ sung những gì cần quan sát: bộ đếm phân loại lượt đến theo các nhóm loại trừ nhau; ước lượng watermark hiện hành; độ trễ theo từng giai đoạn; lý do cách ly; cờ sự kiện muộn; và lỗi phục vụ. Đẳng thức kiểm kê của nhật ký giúp không đếm hàng cách ly hay lượt lặp thành sự kiện được áp dụng. Ngưỡng cảnh báo vẫn chưa được đặt.

Chúng tôi ghi ba tình huống hỏng phục vụ. Chấm điểm vượt ngân sách thời gian chưa chọn thì phải báo lỗi nhìn thấy được bằng cờ và bộ đếm, không phát điểm số cũ như thể hiện hành. Đặc trưng vượt quy tắc độ tươi chưa chọn phải được đánh dấu cũ. Phiên bản đặc trưng và hợp đồng mô hình không khớp cũng phải làm lộ lỗi. Các chi tiết triển khai vẫn để trống.

Lan chờ đến phần dự phòng mới lên tiếng. “Nếu đường dự báo hỏng, chăm sóc tiêu chuẩn vẫn tiếp tục. Một kết quả đến muộn cũng không thể biện minh cho quyết định đã được đưa ra trước khi kết quả có mặt.”

Đó là nguyên tắc thiết kế của sách, không phải phê duyệt lâm sàng hay chính sách chăm sóc đã triển khai. Khi dự báo lỗi, bị từ chối hoặc quá cũ, hệ thống không phát điểm dự báo. Quy trình chăm sóc tiêu chuẩn tiếp tục bên ngoài đường ống dự báo. Chúng tôi chưa dựng hay đo một đường lui cụ thể; bảng này cũng không tự cấp phép ngưỡng hay hành động lâm sàng nào.

## Việc còn bỏ ngỏ

SLA chỉ là yêu cầu thiết kế cho tới khi có số đo. Ngưỡng phần trăm, ngân sách lỗi và thời gian đáp ứng còn để trống. Mười phút watermark và ba mươi phút TTL chỉ phục vụ phép tính mô phỏng. Chúng không phải khuyến nghị triển khai. Chưa có mô hình nào được chọn, nạp hay chạy. Hợp đồng thận tạm thời cùng hồ sơ nghiên cứu ứng viên vẫn giữ nguyên.

Các quyết định tiếp theo gồm watermark và TTL triển khai, quy tắc độ tươi, thời gian giữ khóa khử lặp, tín hiệu và thứ tự loại bỏ khi quá tải, ngăn xếp phục vụ, cùng trường thời gian thật cho từng luồng. Chúng tôi cần biết nguồn nào ghi từng mốc, phiên bản nào đã tới hệ thống và liệu có thể tái dựng trạng thái tại T hay không.

Nam khép sổ tay. “Phiên sau ta mổ từng ranh giới một.”

Huy đặt tay lên ba cột. “Bắt đầu từ đây. Đồng hồ nào được phép trả lời câu hỏi nào?”

“Và phải ghi lại lúc mình chưa biết,” tôi nói. Lần này, câu hỏi về thời gian đã có một khung để kiểm tra.

## Ghi chú thực thi

Các phép tính trong chương được chạy lại bằng Python 3 trên nhật ký mô phỏng bảy lượt. Không chạy FHIR server, Beam, Feast, kho đặc trưng hay ngăn xếp phục vụ. Không có số đo lâm sàng, độ trễ hoặc SLA. Mã nguồn minh họa thuộc kho riêng của tác giả, chưa công khai.

## Tài liệu tham khảo và đọc thêm

- HL7, [FHIR R4 Observation definitions](https://hl7.org/fhir/R4/observation-definitions.html) — định nghĩa `effective[x]` và `issued`.
- Akidau và cộng sự, [The Dataflow Model](https://doi.org/10.14778/2824032.2824076), xử lý dòng không biên, dữ liệu đến lệch thứ tự và đánh đổi giữa độ đúng, độ trễ, chi phí.
- Feast, [Point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) — phép nối hồi cứu, TTL và bộ lọc thời gian tạo. Tài liệu này không xác lập thời điểm đến và xử lý ở hệ thống phục vụ.
