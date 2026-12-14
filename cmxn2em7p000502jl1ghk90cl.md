---
title: "Chương 9: Đặc trưng của một hành vi"
datePublished: 2026-12-14T09:23:10.441Z
cuid: cmxn2em7p000502jl1ghk90cl
slug: ai-for-cybersecurity-son-45ch-v4-ch009
tags: ai, machine-learning, cybersecurity

---

## Bốn lần đăng nhập, nhưng của ai?

Sáng thứ Tư, 6/5. Chủ tác vụ report-rerun vẫn chưa trả lời, metadata export vẫn chưa tới. Minh đặt cạnh cốc cà phê của tôi một tờ bảng nháp cho baseline, số gõ tạm để thử khuôn. Cột đầu ghi login_count; cột kế ghi new_ip. Dòng đầu có số 4 và số 1 khoanh bằng bút xanh. Hôm qua Huy đã đòi trạng thái chất lượng đứng cạnh con số; tờ này chưa có, cũng không có khóa thực thể hay cửa sổ thời gian.

“Bốn lần của ai?” tôi hỏi.

“Một tài khoản đăng nhập bốn lần.”

“Hay một token, một người, một máy dùng chung? Trong mười phút hay từ đầu ngày?”

Minh kéo ghế. “Nếu không biến log thành số, chúng ta không có gì đưa cho baseline.”

Câu trả lời đúng một nửa. Log khác nhau về schema, đơn vị, đồng hồ và chất lượng; nén chúng thành số trước khi nói số ấy đo gì chỉ làm sự mơ hồ trông gọn hơn. Feature là phép đo có chủ thể, khoảng thời gian, quy tắc chọn dữ liệu và thời điểm khả dụng.

Huy đã kéo ghế tới từ lúc nào. “Nếu đó là tài khoản dùng chung giữa người trực và một service account, con số 4 sẽ khiến tôi gọi nhầm người lúc ba giờ sáng.” Phương đặt laptop xuống đầu bàn. “Trong vụ ta chỉ biết `tok-4471` thuộc client `svc-report`. Chưa có bảng nào cho phép coi người, token và máy là một thực thể.” Nam vào sau cùng, mở lại sơ đồ pipeline.

Tôi kẻ lên bảng sáu cách một con số như thế có thể đổi mà ta đọc nhầm:

| Giả thuyết | Vì sao con số “4” hay “tăng” có thể xuất hiện | Phép phân biệt |
|---|---|---|
| G1 hành vi thay đổi | cùng một chủ thể làm nhiều hơn | còn chênh sau năm phép dưới không |
| G2 thực thể bị gộp | hai, ba chủ thể đếm chung một khóa | đếm lại theo user, token, host, service |
| G3 coverage hay pipeline đổi | nguồn gửi đủ hơn hoặc gửi lại | bộ đếm cùng phạm vi nguồn |
| G4 sai cửa sổ hoặc trường thời gian | biên, múi giờ, bản ghi trễ | tính lại theo biên và chính sách muộn đã ghi |
| G5 rò rỉ tương lai hoặc nhãn | cột chứa điều biết sau lúc chấm | soát thời điểm khả dụng từng cột |
| G6 mã hóa, chia tỷ lệ | thứ bậc giả, thang đo lệch | đổi phép mã hóa, xem kết quả đổi không |

Một biểu đồ đi lên không tự chọn được dòng nào.

## Từ event đến feature có phạm vi

Một record là dấu vết tại một nguồn và một thời điểm, không nhất thiết là toàn bộ hành vi. Tôi viết feature như một hàm nhiều tham số:

$$x = f(e, W, S, Q, V)$$

Ở đây $e$ là thực thể, $W$ là cửa sổ thời gian, $S$ là phạm vi nguồn cùng bộ lọc, $Q$ là chất lượng và coverage, $V$ là phiên bản phép biến đổi. Đổi bất kỳ tham số nào là đổi phép đo, dù tên cột giữ nguyên. Vì vậy một hàng feature nên giữ loại và khóa thực thể, mốc neo và cutoff (mốc muộn nhất của dữ liệu được phép dùng khi chấm), hai biên cửa sổ, tử số và mẫu số nếu có, phạm vi nguồn, trạng thái thiếu hoặc đến muộn, thời điểm khả dụng (`available_at`), phiên bản và lineage (nguồn gốc biến đổi, truy ngược được về record thô). Đây là khung thiết kế tôi đề nghị nhóm dùng, chưa phải schema được duyệt.

Cách ghi failed_auth_count(user-A, [09:00,09:10)) nói đủ ba thứ: đếm gì, của ai, trong khoảng nào. Ngoặc vuông lấy 09:00, ngoặc tròn loại 09:10, nên một event đúng 09:10 thuộc cửa sổ kế. Với các cửa sổ nối tiếp không chồng nhau, mỗi event chỉ được đếm một lần.

Một event feature mô tả một dòng. Một entity-window feature tóm tắt thực thể trong một khoảng. Một session feature mô tả chuỗi hoạt động theo quy tắc kết thúc phiên. Phép gộp giúp mô hình nhận được đầu vào cố định kích thước, nhưng nó vứt bỏ thứ tự: ba event dính nhau và ba event rải đều cho cùng một count. User, credential, token, device, process và service account không được âm thầm thay thế cho nhau khi ánh xạ chưa chắc; nếu cần, giữ nguyên trạng thái chưa phân giải.

Phương nhắc rằng ATT&CK mô tả Data Components là những thuộc tính hoặc giá trị cần cho việc phát hiện một kỹ thuật. Nó giúp hỏi đúng trường, nhưng không phải schema phổ quát và không chứng minh feature nào phát hiện được gì. Ta dùng nó để hỏi còn thiếu trường nào, rồi mới đặt tên cột.

## Cửa sổ không phải ranh giới tự nhiên

Huy không bị thuyết phục bởi ký hiệu. “Cứ lấy mười phút cho gọn. Ai quan tâm ngoặc nào.”

“Một loạt thử mật khẩu không biết đồng hồ của ta nằm ở đâu,” tôi đáp. Để khỏi cãi bằng cảm giác, Minh dựng một bộ dữ liệu bịa nhỏ: năm event của cùng một thực thể lúc 09:08:00, 09:09:00, 09:09:30, 09:10:10 và 09:11:00. Đây là năm event do chúng tôi đặt ra để thử quy tắc, không nói gì về tần suất tấn công thật.

Có ba cách cắt phổ biến. Cửa sổ tumbling dài 10 phút nối đuôi nhau, không chồng lấn. Cửa sổ sliding cũng dài 10 phút nhưng cứ 5 phút lại mở một cửa sổ mới, nên chúng chồng lên nhau. Cửa sổ session không có độ dài cố định: nó kéo dài cho tới khi thực thể im lặng quá một khoảng cho trước, ở đây là 300 giây. Bảng liệt kê các cửa sổ mở từ 09:00 đến 09:10; cửa sổ trượt mở lúc 08:55 không chứa event nào.

| Cách cắt | Cửa sổ | Count |
|---|---|---:|
| Tumbling | bắt đầu 09:00 và 09:10 | 3 và 2 |
| Sliding, bước 5 phút | bắt đầu 09:00, 09:05, 09:10 | 3, 5, 2 |
| Session, gap 300 giây | một phiên | 5 |

Cùng năm event, con số lớn nhất mà một luật ngưỡng nhìn thấy là 3, hoặc 5. Nếu Huy đặt ngưỡng “từ 4 trở lên thì xem”, cửa sổ tumbling im lặng còn hai cách kia kêu. Không cách nào đúng tuyệt đối. Sliding giảm khả năng một loạt bị chẻ đôi nhưng đếm một event nhiều lần, nên tổng các cửa sổ không còn bằng số event, và analyst có thể nhận hai cảnh báo cho một chuyện. Session bám theo nhịp của thực thể, nhưng một tiến trình gõ đều mỗi bốn phút sẽ giữ phiên mở mãi nếu không có thời lượng tối đa. Ở thời gian thực, session còn chỉ “đóng” sau khi đã chờ hết khoảng im lặng.

Huy xoa cằm. “Vậy đổi cửa sổ là đổi luật phát hiện.”

“Đúng. Và đổi cửa sổ giữa lúc huấn luyện với lúc chạy là đổi feature mà không ai nhìn thấy.”

## Lab cục bộ: một cửa sổ, hai thực thể

Tôi mở bản chạy của một bộ khác Minh viết từ trước buổi họp. Đó là sáu event viết sẵn, mang ngày 1/6 để không lẫn với mốc nào của vụ, không lấy từ hệ thống nào, và chỉ trả lời câu hỏi gom event theo thực thể và cửa sổ ra sao.

| Giờ (UTC) | Thực thể | Hành động | Kết quả |
|---|---|---|---|
| 09:01 | user-A | login | ok |
| 09:02 | user-B | login | ok |
| 09:04 | user-A | read | ok |
| 09:07 | user-B | read | ok |
| 09:09 | user-A | download | ok |
| 09:12 | user-A | login | denied |

Cửa sổ UTC là [2026-06-01T09:00, 2026-06-01T09:10). Sáu event thô, năm event đủ điều kiện; event của user-A lúc 09:12 bị loại. user-A có count 3, khoảng từ đầu đến cuối 480 giây, khoảng cách trung bình giữa các event 240 giây. user-B có count 2, khoảng từ đầu đến cuối 300 giây, khoảng cách trung bình 300 giây.

| Thực thể | Count | Đầu đến cuối | Khoảng cách trung bình |
|---|---:|---:|---:|
| user-A | 3 | 480 giây | 240 giây |
| user-B | 2 | 300 giây | 300 giây |

Minh kiểm bằng tay: ba event của user-A ở phút 1, 4 và 9, nên hai khoảng là 180 và 300 giây, trung bình 240. Với $n > 1$ event có $n-1$ khoảng. Một event duy nhất có độ dài 0 nhưng khoảng cách trung bình không xác định. Khi không có event nào mà phạm vi quan sát hợp lệ, count bằng 0, còn độ dài và khoảng cách thì không áp dụng; tự điền 0 sẽ biến “không có gì để đo” thành “event dồn dập”.

Từ vựng hành động của bộ này là download, login, read. Đếm theo hành động và đếm số loại hành động trả lời hai câu khác nhau; không cái nào tự nói là bình thường hay đáng ngờ.

## Bốn lần đăng nhập, mấy chủ nhân

Phương đề nghị làm đúng việc tôi hỏi ở đầu buổi. Minh bịa bốn dòng đăng nhập cùng tài khoản `acct-x`: hai dòng dùng token `tk-1` trên máy `PC-A` do một người thao tác; hai dòng dùng token `tk-2`, một trên `PC-B` và một trên `SRV-C`, do tác vụ tự động `job-x` thực hiện. Rồi cậu đếm theo bốn loại khóa. Tên đặt khác hẳn tên trong vụ, để không ai đọc nhầm thành manh mối.

| Khóa gom | Kết quả đếm |
|---|---|
| Tài khoản | acct-x: 4 |
| Token | tk-1: 2; tk-2: 2 |
| Host | PC-A: 2; PC-B: 1; SRV-C: 1 |
| Tác nhân | người: 2; job-x: 2 |

Không dòng nào bị sửa, chỉ khóa gom thay đổi. Con số 4 chỉ tồn tại ở cấp tài khoản. Nếu baseline của “một người” được học từ cấp tài khoản, hoạt động của `job-x` đã nằm sẵn trong đó.

“Vậy chọn khóa nhỏ nhất,” Minh nói.

“Khóa nhỏ quá thì lịch sử vụn ra. Token chỉ sống vài giờ thì lần nào chấm nó cũng gần như chưa có lịch sử,” Nam trả lời.

Tôi bảo cách tôi muốn là tính feature ở hơn một cấp, ghi rõ cấp trong tên, và lưu phiên bản bảng ánh xạ cùng thời gian hiệu lực của nó. Token được cấp lại ngày hôm nay không được kéo lịch sử của chủ cũ sang chủ mới.

## Event-time, observed-time và availability-time

Nam hỏi timestamp nào được dùng. Hai buổi trước đã tách giờ sự việc, giờ quan sát và giờ kho nhận; OpenTelemetry cũng phân biệt `Timestamp` với `ObservedTimestamp`. Điều mới ở đây là mốc khả dụng: tại lúc chấm điểm, pipeline thực sự đã có gì trong tay. Chính mốc ấy quyết định tập huấn luyện.

Một event xảy ra 09:08 nhưng vào kho lúc 09:13 thuộc cửa sổ [09:00,09:10) khi dựng lại lịch sử, nhưng chưa khả dụng cho lần chấm điểm lúc 09:10. Minh thử đúng tình huống ấy với bốn event bịa, trong đó event 09:08 đến lúc 09:13. Chấm tại 09:10, count là 3. Dựng lại lúc 10:00, count của cùng cửa sổ là 4.

```text
giờ sự việc    09:00 ------------- 09:08 -- 09:10 ----------- 09:13
cửa sổ         [-------------------------------)
event muộn                          xảy ra                     vào kho (available_at)
chấm sớm                                    cutoff 09:10: chưa thấy, count = 3
dựng lại 10:00                              đã về từ 09:13,   count = 4
```

Linh, từ đầu buổi chỉ đọc, ngẩng lên. “Đó là chỗ offline và online tách nhau. Nếu tập huấn luyện được dựng lại từ kho sau khi mọi thứ đã về, mô hình học trên số 4, còn lúc chạy nó chỉ thấy số 3.”

“Vậy đợi thêm năm phút,” Huy nói, rồi tự sửa: “Không. Cảnh báo của tôi cũng chậm năm phút.”

Đó đúng là đánh đổi. Watermark chỉ quyết định đợi bao lâu, như nhóm đã thống nhất. Với feature, có hai cách xử lý hợp lý: chấm sớm rồi chấm lại có đánh dấu phiên bản khi dữ liệu muộn về, hoặc đợi và công bố độ trễ. Trong cả hai cách, tập huấn luyện phải được dựng theo cùng quy tắc khả dụng với lúc chạy.

## Zero, thiếu, và mẫu số

Mẫu số và giá trị thiếu đã được bàn ở các buổi chuẩn bị baseline; giờ chúng phải thành trường của feature. Count 3 trong mười phút và count 3 trong hai phút quan sát được không phải cùng một cường độ. Rate là

$$r = \frac{c}{T_{\text{obs}}}$$

với $c$ là số event và $T_{\text{obs}}$ là thời gian nguồn thật sự được quan sát, không phải độ dài danh nghĩa của cửa sổ. Đủ 600 giây: 3 event trên 600 giây bằng 0,3 event mỗi phút. Chỉ 120 giây có coverage, và cả 3 event nằm trong phần đó: 1,5 event mỗi phút, gấp năm lần. Tử số phải lọc theo đúng những khoảng được quan sát đã dùng cho mẫu số; event ngoài các khoảng đó không được đếm vào rate. Không biết coverage: rate để trống. Ngay cả con số 1,5 cũng giả định phần không quan sát giống phần quan sát; giả định ấy sai nếu exporter chết đúng lúc máy bận.

Minh gom mấy quy tắc từ đầu buổi thành một hàm tính đúng một ô:

```text
feature_row(key, start, end, cutoff, covered):   # covered: số giây nguồn được quan sát
    inside = event của key có start <= event_time < end
    seen   = phần của inside có available_at <= cutoff
    nếu covered chưa biết: count = |seen|, rate = trống, status = coverage_missing
    nếu covered > end - start, hoặc covered == 0 mà seen không rỗng:
                           count = trống,  rate = trống, status = coverage_inconsistent
    nếu covered == 0:      count = trống,  rate = trống, status = not_observed
    ngược lại:             count = |seen|, rate = |seen| / covered * 60
                           status = complete nếu covered == end - start, không thì partial
```

Minh chạy hàm trên bốn event đến trễ ở trên với cutoff 09:10, rồi chủ yếu đổi tham số `covered` để đi qua từng nhánh; đây là phép thử mã, không mô phỏng một khoảng mất tín hiệu nào. Hàm chỉ nhận tổng số giây nên không tự lọc được tử số; người gọi phải lọc trước. Nó cho count 3 cả khi khai đủ 600 giây (`complete`, 0,3 mỗi phút) lẫn khi chỉ có 120 giây (`partial`, 1,5 mỗi phút). Khai 0 giây mà đã thấy 3 event, hoặc khai 601 giây cho cửa sổ 600 giây, là đầu vào tự mâu thuẫn: `coverage_inconsistent`. Chỉ khi không được quan sát giây nào và cũng không thấy event nào thì mới là `not_observed`, count để trống.

“Hai dòng cùng số 3 mà một dòng chỉ là cận dưới,” Huy nói. “Màn hình ca trực phải cho tôi thấy chữ `partial`.” Năm trạng thái (`coverage_missing`, `coverage_inconsistent`, `not_observed`, `complete`, `partial`) chỉ lo phần coverage; các mã `presence_status`, `reason_code` đặt hôm qua vẫn đi kèm, cùng nguồn, phiên bản biến đổi và lineage.

## Encoding: con số không được bịa thứ bậc

Để rule so được số ngay, Huy gõ login=1, download=2, read=3. Với các số ấy, khoảng cách từ login đến download là 1, còn đến read là 2, tức là mô hình được báo rằng login “giống download hơn read”. Chẳng ai định nói thế. One-hot biểu diễn login là [1,0,0], download [0,1,0], read [0,0,1], và khoảng cách giữa hai loại bất kỳ đều là $\sqrt{2} \approx 1{,}414$. Ordinal chỉ hợp khi miền giá trị có thứ tự được định nghĩa, như low < medium < high. User ID, cổng, mã ATT&CK và tên hành động không có thứ tự chỉ vì chúng được đổi thành số. scikit-learn có riêng `OrdinalEncoder` và `OneHotEncoder`, kèm tùy chọn cho category chưa gặp. Cách nào tốt cho dữ liệu của mình thì chưa ai đo.

Category mới cần một nhóm “chưa rõ”, một rổ gộp các giá trị hiếm, hoặc cờ riêng. Minh thử đưa hành động export vào từ vựng ba từ. Nếu bỏ qua giá trị lạ, vector là [0,0,0], trông giống hệt không có hành động nào. Thêm một ô dự phòng, nó thành [0,0,0,1]. Hashing tránh phải giữ từ vựng nhưng trả giá bằng va chạm: khi Minh băm sáu tên hành động vào bốn rổ (SHA-256 của tên, lấy 4 byte đầu làm số nguyên big-endian, rồi chia lấy dư cho 4), chúng chỉ chiếm ba rổ; login, read và delete rơi chung một rổ. Sáu tên vào bốn rổ thì va chạm là chắc chắn theo nguyên lý chuồng bồ câu; câu hỏi chỉ là va giữa những tên nào, và ở đây một hành động xóa trở nên không phân biệt được với đăng nhập.

Các cách khác cũng có giá. One-hot phình chiều khi định danh nhiều. Embedding, tức vector số ngắn mà mô hình học ra cho mỗi giá trị, cần một quy trình học riêng. Frequency encoding thay mỗi giá trị bằng tần suất nó xuất hiện trong dữ liệu dùng để tính, nên con số phụ thuộc vào thời kỳ và cohort (nhóm thực thể được xếp chung để so sánh) của dữ liệu ấy.

Boolean phải phân biệt false với chưa rõ, còn count và duration phải giữ đơn vị.

### Giờ trong ngày nằm trên một vòng tròn

Minh định đưa giờ vào một cột, 0 đến 23. Theo cột ấy, 23 giờ cách 0 giờ 23 đơn vị, xa hơn cả 12 giờ. Cách gỡ quen dùng là đặt giờ $h$ lên đường tròn bằng hai cột

$$\left(\sin\frac{2\pi h}{24},\ \cos\frac{2\pi h}{24}\right)$$

0 giờ thành (0; 1), 12 giờ thành (0; −1), 23 giờ thành (−0,259; 0,966). Khoảng cách từ 23 giờ tới 0 giờ còn 0,261, từ 12 giờ tới 0 giờ là 2. Đây vẫn chỉ là một lựa chọn: trong ví dụ dự báo nhu cầu xe đạp của scikit-learn, mô hình tuyến tính dùng sin/cos còn sai nhiều hơn dùng one-hot. Và “giờ” là giờ nào cũng phải ghi: 23:00 UTC là 6:00 sáng hôm sau ở văn phòng.

### Chia tỷ lệ cũng là một thứ được học

Số byte lớn hàng triệu đặt cạnh cờ 0/1 sẽ lấn át ở những mô hình dựa trên khoảng cách. Hai phép đổi thang quen thuộc là standardization, $(x-\mu)/\sigma$, và min-max, $(x-\min)/(\max-\min)$. Cả $\mu$, $\sigma$, $\min$, $\max$ đều là tham số tính từ dữ liệu. Tính các tham số ấy gọi là fit; phần dữ liệu dùng để học là train, phần giữ riêng để thử là validation và test. Minh bịa bốn giá trị huấn luyện 2, 4, 6, 8 và một giá trị kiểm thử 20:

| Tham số tính trên | 20 sau standardization | 20 sau min-max |
|---|---:|---:|
| chỉ train | 6,708 | 3,0 |
| cả train lẫn test | 1,897 | 1,0 |

Tính chung thì điểm lạ tự kéo thước đo về phía nó và trông bớt lạ. Tính trên train thì min-max có thể vượt khỏi [0, 1]; đó là thông tin, đừng lặng lẽ cắt đi. Vì vậy mọi bộ chia tỷ lệ, bộ từ vựng và bộ điền thiếu chỉ fit trên train, rồi áp nguyên sang validation, test và lúc chạy.

## Count, rate, inter-arrival và baseline hành vi

Count là điểm khởi đầu: số lần xác thực thất bại, số đích khác nhau, số tiến trình khởi chạy. Count phụ thuộc độ dài cửa sổ và exposure (lượng thời gian hay cơ hội thực sự được quan sát); 12 event đếm trong một giờ không so trực tiếp được với 12 event đếm trong một ngày. Số đích khác nhau cũng khác số event.

Nhịp được mô tả bằng khoảng cách tới event trước, trung bình hoặc trung vị khoảng cách, độ dài, giờ trong ngày và số loạt dồn.

Minh so ba chuỗi bịa. Hai chuỗi có ba event: một chuỗi ở giây 0, 10, 20, chuỗi kia ở giây 0, 240, 480. Count bằng nhau, khoảng cách trung bình là 10 giây và 240 giây. Chuỗi thứ ba có năm khoảng: bốn khoảng 60 giây rồi một khoảng 1800 giây. Trung bình là $(4 \cdot 60 + 1800)/5 = 408$ giây, trung vị là 60 giây. Một khoảng nghỉ trưa đủ kéo trung bình lên gần bảy lần. Trung vị bền hơn, nhưng lại giấu chính khoảng nghỉ ấy. Giữ cả hai cùng số khoảng quan sát, vì trung vị của hai khoảng không đáng tin bằng trung vị của hai trăm.

Feature hành vi đặt hoạt động hiện tại vào lịch sử của thực thể hoặc của cohort. Cách quen thuộc là z-score $z = (x - \mu)/\sigma$. Lịch sử bịa của mười cửa sổ trước là 1, 2, 2, 3, 2, 1, 2, 3, 2, 2; giá trị hiện tại là 4. Trung bình 2, độ lệch chuẩn tổng thể $\sqrt{0{,}4} \approx 0{,}632$, nên $z \approx 3{,}162$. Thay cửa sổ cuối bằng 30, chẳng hạn một đợt đồng bộ: trung bình lên 4,8, độ lệch chuẩn lên khoảng 8,424, và cùng giá trị 4 giờ có $z \approx -0{,}095$, tức là “thấp hơn thường lệ”. Một điểm duy nhất trong lịch sử đã che mất điều ta đang tìm.

Sáng qua cả nhóm đã thấy một giá trị lạ nằm trong baseline làm thước đo phình ra. Linh đề nghị đem luôn điểm trung vị/MAD dùng khi soát ngoại lai sang feature, với MAD là trung vị của các khoảng cách tuyệt đối tới trung vị:

$$z_r = 0{,}6745 \cdot \frac{x - \operatorname{median}}{\operatorname{MAD}}$$

Đây là công thức modified z-score mà sổ tay NIST dẫn. Với lịch sử nhiễm số 30, trung vị là 2, MAD là 0,5, điểm là 2,698, vẫn dưới ngưỡng gợi ý 3,5 mà NIST dẫn cùng công thức. MAD ở đây khác 0 chỉ vì một số 2 đã bị thay bằng 30. Nhưng với lịch sử sạch ban đầu, sáu trên mười giá trị bằng đúng 2, nên MAD bằng 0 và điểm không xác định. Lịch sử phẳng toàn số 2 làm cả hai công thức chia cho 0.

Minh nhíu mày. “Hôm qua em chép ‘MAD bằng 0 thì không dùng được’ mà cứ nghĩ đó là chuyện hiếm. Hóa ra dữ liệu càng đều càng dễ dính.”

“Số đếm nhỏ có rất nhiều giá trị trùng nhau,” tôi nói. Vì thế đặc tả phải viết sẵn đường lui khi mẫu số bằng 0: trả trạng thái không xác định kèm lý do, không nhét một epsilon vào mẫu để ra một con số khổng lồ.

new_ip, cột thứ hai trên tờ giấy của Minh, cũng là feature lịch sử. Cậu cho địa chỉ ip-b xuất hiện lần gần nhất trước hôm nay cách đây mười hai ngày. Nhìn lại bảy ngày, new_ip bằng 1. Nhìn lại ba mươi ngày, new_ip bằng 0. Với tài khoản vừa tạo, chưa có ngày lịch sử nào, câu trả lời là không xác định.

Huy hỏi nên lấy bảy hay ba mươi. Tài liệu Microsoft Sentinel UEBA cho mỗi loại hoạt động một lookback riêng: cờ “lần đầu người dùng thực hiện hành động” nhìn lại 180 ngày, còn cờ “người dùng ít khi thực hiện” chỉ nhìn 10 ngày. Đó là mô tả của nhà cung cấp, không chọn hộ chúng tôi con số nào. Nhóm quyết: khoảng nhìn lại nằm trong tên cột, `new_ip_7d` và `new_ip_30d` là hai feature, chưa bỏ cái nào.

“Lần đầu thấy” có thể do thực thể mới, nguồn vừa bật hoặc lịch sử thiếu. Giữ số event trước đó, độ dài lịch sử thật sự quan sát được, trạng thái coverage và khoảng nhìn lại, hoặc đánh dấu baseline chưa đủ.

## Leakage: câu trả lời đến sau cutoff

Huy đề nghị thêm một cột: “Kết luận của analyst. Ca trực nhìn một cái là biết, mà mô hình chắc cũng thích.”

“Lúc 09:10 cột ấy có gì?” tôi hỏi.

Huy nghĩ một giây. “Trống. Người ta xem xong mới ghi.” Anh tự gạch cột khỏi danh sách feature, chép sang phần dành cho nhãn.

Rò rỉ point-in-time xảy ra khi dùng event, dữ liệu làm giàu hay trạng thái chỉ xuất hiện sau thời điểm dự đoán. Event-time trước cutoff chưa đủ nếu nó chỉ khả dụng sau cutoff. Ghép theo thực thể mà bỏ thời gian hiệu lực có thể đưa trạng thái “tài khoản bị khóa” sau điều tra ngược về quá khứ. Rò rỉ nhãn gồm kết luận của analyst, mức nghiêm trọng cuối cùng, hành động ngăn chặn hay thẻ chỉ được thêm sau khi xem xét. Nếu mục tiêu là sự cố trong một chân trời tương lai, nhãn cuối không được là feature.

Bảng chia tỷ lệ ở trên là đường rò thứ hai, đi qua tiền xử lý: từ vựng, bộ điền thiếu, bộ chia tỷ lệ, chọn feature hay ngưỡng. Hướng dẫn scikit-learn khuyên chia train/test trước mọi bước tiền xử lý và chỉ fit trên train. Với dữ liệu an ninh, chúng tôi còn phải cân nhắc chia theo thời gian, thực thể và chiến dịch (nhóm event cùng thuộc một đợt hoạt động, không nên bị xé ra hai phía).

Trong bộ sáu event, lần từ chối của user-A lúc 09:12 nằm sau cutoff. Phép kiểm trong lab xác nhận nó không vào cửa sổ. Đưa nó vào vector 09:00–09:10 sẽ vi phạm ranh giới as-of, tức là dùng điều chưa biết tại thời điểm chấm; không có nhãn hay mô hình nào để đo tác động, và điều đó không chứng minh pipeline thật không rò rỉ.

## Không biến giả thuyết thành kết luận

Anh Tuấn ghé qua khi bảng đã kín. “Tóm lại, tôi có dùng được con số 4 để quyết định gì không?”

“Chưa,” tôi đáp, chỉ vào bảng sáu dòng đầu buổi. “Chưa dòng nào được kiểm trên dữ liệu thật. G2 có bảng khóa gom; G4 có ba cách cắt và event đến muộn; G5 có event 09:12, cột kết luận của Huy và bảng chia tỷ lệ; G6 có one-hot, hashing và giờ trên vòng tròn. G3 mới được chạm qua tham số `covered`, còn G1 chưa có minh họa nào. Phép kiểm thật đầu tiên tôi đề nghị là G2: lấy log đăng nhập của mình, đếm lại theo user, token, host và service.”

“Cái gì làm anh đổi ý?” anh Tuấn hỏi.

“Tôi đổi ý khi cùng một count vẫn đứng được sau khi gom đúng thực thể, chốt cửa sổ, đủ coverage và được so với lịch sử không chứa tương lai.”

Minh gạch dòng bút xanh. Số gõ tạm không truy về được record nào, nên cậu mượn bốn dòng `acct-x` để viết lại cho đủ trường:

| Trường | Dòng viết lại (ví dụ bịa) |
|---|---|
| Thực thể | tài khoản `acct-x` |
| Mốc neo, cutoff | chưa xác định |
| Cửa sổ | chưa xác định |
| login_count | 4 ở cấp tài khoản; theo token 2 và 2; theo host 2, 1, 1; theo tác nhân 2 và 2 |
| Tử số, mẫu số | 4 dòng; thời gian quan sát chưa biết, rate để trống |
| new_ip | chưa xác định (gạch số 1): không có địa chỉ, khoảng nhìn lại hay lịch sử |
| Phạm vi nguồn | bốn dòng Minh tự viết, không từ nguồn log nào |
| Coverage, đến muộn | `coverage_missing`; đến muộn chưa xác định |
| `available_at` | chưa xác định |
| Phiên bản biến đổi | đếm tay, bản nháp 0 |
| Lineage | bốn dòng đăng nhập ở bảng khóa gom |

Bốn lần ấy là của tài khoản, không phải của một người: hai lần do người thao tác, hai lần do `job-x`. Đó vẫn là giấy nháp, chưa phải schema của AEGIS.

Gập tờ giấy lại, Minh hỏi thêm một câu trước khi về: “Kể cả feature đúng hết, ai sẽ nói cho mô hình biết dòng nào là tấn công ạ?”
