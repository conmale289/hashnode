---
title: "Chương 2: Khi chữ ký không lên tiếng"
datePublished: 2026-12-14T09:22:24.728Z
cuid: cmxn2dmy5000202o09mg8fbos
slug: ai-for-cybersecurity-son-45ch-v4-ch002
tags: ai, machine-learning, cybersecurity

---

## Món nợ tám giờ rưỡi

7:40 sáng 29/4/2026, Nam đã ngồi trước màn hình, bên cạnh là gói bánh quy rỗng. Anh đã ăn nó để thức tới nửa đêm, và gói tôi hứa đền thì tôi chưa mua.

“Bảy file nguồn so xong lúc 23:10 tối qua, trước khi xoay,” anh nói, không quay đầu. “Khớp cả bảy. Gói lưu trữ xong lúc nửa đêm, tôi đang giải ra chỗ trống để so với manifest.”

8:05, bảy dòng kiểm cuối cùng chạy qua không lỗi. 8:12, gói, hash của gói và kết quả so nằm trong ticket. 8:24 chị Hạnh trả lời một câu: *OI-1 đóng. Giữ bản sao theo thời hạn đã ghi.* Phương bóc nhãn *chờ OI-1* khỏi dòng DNS, dán thay bằng *bản sao khớp nguồn tại 23:10*. Chị không viết “dữ liệu đầy đủ”. Bản sao khớp nguồn không nói gì về những bản ghi forwarder, trạm chuyển log, có thể đã đánh rơi trước đó.

Huy đọc kết quả canh đêm trước khi ngồi xuống. Truy vấn lưu sẵn chạy mười lăm phút một lần từ 15:45 chiều qua tới 8:00 sáng nay: không lượt nào thấy `svc-report` đăng nhập từ máy lạ, không lời gọi nào mang `tok-4471`, không export nào từ `203.0.113.40`. “Đêm yên,” anh nói. “Yên trong ba điều kiện đó.”

Phần còn lại vẫn mở và có người giữ. Đội API gateway hẹn trả lời chủ token trong ngày 30. Phương đang xin lịch thay đổi ngày 9/4 và 22/4. Người analyst ca đêm đã đọc mù ba bản ghi bỏ định danh, bốn mươi lăm phút, rồi ghi một câu: *Chưa đủ để gọi là lạ; muốn biết token cấp cho ai.* Đội quản máy trạm, nơi Huy hỏi từ chiều 28 xem tiến trình nào trên `WS-0417` đã tra tên miền, chưa hồi âm.

Minh đứng bên bảng, tay cầm ly cà phê đã nguội. Cậu chỉ vào tên miền trong dòng S2, `k7q2x9m4tz81wpb3vd.sync-cdn.example.invalid`.

“Em tìm nó trong alert dashboard rồi. Không có gì. Vậy rule không thấy nó, đúng không anh?”

“Câu đó có ba giả định,” tôi đáp. “Cậu đang coi dashboard là đầu vào của rule, coi không có cảnh báo là không thấy, và ngầm coi S2 là xấu. Ta chưa được dùng cái nào trong ba.”

Huy kéo ghế lại. “Người trực đêm cần câu ngắn hơn.”

“Câu ngắn là câu hỏi đúng: **S2 đã đi tới đâu, và ở đó ai đã hỏi gì về nó?**”

## Ba đường đi của sự im lặng

H1, H2, H3 của hôm qua vẫn nằm ở góc bảng: thay đổi hợp lệ, lỗi dữ liệu, lạm dụng chưa bị bắt. Hôm nay câu hỏi hẹp hơn, chỉ về đường phát hiện của một bản ghi, nên tôi đặt nhãn khác để khỏi lẫn:

- **D1:** S2 đã tới detector, detector không coi nó là đáng báo, vì không có điều kiện nào hỏi tới hoặc vì bị suppression, tức danh sách tắt tiếng.
- **D2:** S2 rơi mất ở một chặng trước detector.
- **D3:** S2 tới detector nhưng ở dạng rule không đọc được, chẳng hạn trường bị đổi tên.

Đây là giả thuyết điều tra, chưa phải phát hiện. Tôi vẽ đường ống thành bốn ô, resolver (máy trả lời DNS), collector (chương trình gom và chuẩn hóa log), đầu vào của engine, tức phần mềm chạy rule, rồi đánh giá và hành động, cộng một mũi tên vòng về suppression.

Minh đề nghị viết dự đoán trước khi ai chạy truy vấn, để không đọc kết quả theo ý muốn. Tôi đưa bút cho cậu.

| Giả thuyết | Nếu đúng, sẽ thấy | Điều làm nó yếu đi |
|---|---|---|
| D1 | S2 ở đầu vào engine; rule đang bật không có điều kiện chạm tới, hoặc có mục suppression khớp | Không tìm được dấu vết S2 ở đầu vào engine |
| D2 | Có ở resolver, vắng ở một chặng sau: lệch số đếm, lỗi parse, hàng đợi đầy | Bản ghi liền mạch tới đầu vào engine |
| D3 | Đầu vào có S2 nhưng tên trường hay dạng giá trị khác thứ rule đọc | Trường và dạng giá trị đúng với thứ rule đọc |

“Nếu log đánh giá ghi *không khớp* thì là D3 ngay chứ?” Huy hỏi.

“Chỉ khi biết dòng đó nói về đúng S2, đúng phiên bản rule, và rule đọc trường nào. Không khớp vì cái tên không có trong danh sách là chuyện khác với không khớp vì rule đọc nhầm chỗ.”

Phương đặt một nhãn vàng cạnh D1: *indicator chưa xác minh*. “Tên mới không đồng nghĩa tên độc,” chị nói. “Muốn gọi nó độc, tôi cần nguồn tin, mức tin cậy và hạn dùng.”

## Chữ ký nhìn thấy đến đâu

Trong lúc chờ Nam kéo dữ liệu, Minh hỏi cái mà tôi đoán cậu đã nghĩ từ tối qua. “Rule viết kiểu gì mà một cái tên trông như thế lại lọt ạ?”

Huy mở danh mục rule. Ngày 22/4, chỉ có một rule đụng tới DNS: so tên được hỏi với danh sách tên đã biết là xấu. Anh chép ra bản rút gọn theo kiểu Sigma, một định dạng mô tả rule phát hiện dùng chung được giữa nhiều công cụ:

```yaml
title: DNS query khớp danh sách tên đã biết
id: 00000000-0000-4000-8000-000000000001
logsource:
  category: dns
detection:
  selection:
    query_name:
      - bad-updates.example.invalid
      - cdn-stat.example.invalid
  condition: selection
level: high
```

Tên rule, mã và hai tên miền trong đoạn này là giả định cho Asterion; danh sách thật dài hơn nhiều. Sigma quy định khung của rule, chẳng hạn tiêu đề bắt buộc và mã định danh tùy chọn; khung đó không cho rule thêm ngữ cảnh nào, cũng không bảo đảm engine có trường tương ứng. `query_name` ở đây là tên trường theo mapping của Asterion, không phải tên mà Sigma quy định. Huy đọc từng phần: `logsource` chọn loại log, `selection` nói trường nào so với cái gì, `condition` nói khi nào coi là trúng.

“Toàn bộ những gì rule này biết về một truy vấn DNS,” tôi nói, “là một trường: `query_name`. Và toàn bộ điều nó hỏi là: tên này có trong danh sách không.”

Đó là phát hiện theo chữ ký. Chữ ký là một mẫu ứng với mối đe dọa đã biết; phát hiện theo chữ ký so mẫu đó với sự kiện quan sát được. Nó rất hiệu quả với thứ đã biết và phần lớn bất lực trước thứ chưa biết, biến thể né tránh, hay chuỗi nhiều bước mà không bước nào đủ dấu hiệu khi đứng một mình.

Minh chau mày. “Vậy nếu kẻ xấu mua một tên miền mới tinh thì…”

“Danh sách không có nó. Rule làm đúng việc được giao và im lặng.”

## Truy theo một bản ghi

11:15, Nam có đủ quyền đọc. Anh đi từ đầu đường ống, mỗi chặng đọc một dòng thành tiếng.

Bản sao đóng băng của resolver có bản ghi S2. Forwarder có mẻ chứa nó. Ở collector, bản ghi đã chuẩn hóa mang mã sự kiện, tên máy và trường `query_name`, chữ thường, không dấu chấm cuối. Nam ngừng ở đó. “Đến đây liền mạch.”

“Đầu vào của rule đúng tên trường đó?” tôi hỏi.

Huy đã mở sẵn mapping của engine. “Đúng. `query_name` sang `query_name`.” Anh cuộn tiếp. “Danh sách IOC, tức indicator of compromise, phiên bản ngày 21/4: không có cái tên này. Suppression: không mục nào khớp tên miền hay `WS-0417`.”

“Còn log đánh giá?”

Huy ngồi im vài giây. “Engine chỉ ghi khi trúng. Không trúng thì không để lại gì.”

Minh tự cập nhật bảng, chậm rãi, sợ viết quá tay. D3 yếu đi đối với rule này: tên trường và dạng giá trị ở đầu vào đúng thứ rule đọc. D1 đổi hình: không phải bị tắt tiếng, mà ngày 22 không có điều kiện nào hỏi về một cái tên lạ. D2 thu hẹp còn một đoạn duy nhất, từ collector sang engine, vì không có dấu vết nào chứng minh engine đã nhận đúng bản ghi này.

Tuấn đã vào từ lúc nào, không mang laptop. “Nói cho tôi một câu.”

“Với rule đang bật hôm đó, có tới nơi hay không thì S2 cũng không sinh cảnh báo,” tôi nói. “Sự im lặng ấy không cho ta biết gì về việc cái tên xấu hay lành.”

“Vậy H3?”

“Đứng nguyên. Không mạnh lên, cũng không yếu đi.”

Anh gật đầu. “Còn token?”

“Vẫn treo, tài khoản vẫn mở. Phạm vi của lần export 2,1 MB chưa biết, và đội gateway chưa trả lời chủ token.”

“Ghi tên người giữ phần rủi ro còn lại,” Tuấn nói. Huy thêm một cột `owner` vào bảng.

## Đo lại bằng tay mình

Minh muốn chắc mình hiểu đúng chỗ rule dừng. Cậu viết một đoạn Python chạy trên máy, dùng bản chép tay của S2 và một danh sách hai tên giả, không phân giải DNS, không gửi gì ra mạng.

Ba lần đánh giá cho ba kết quả: với danh sách như đã triển khai, trường có mặt và không khớp; thêm đúng tên đó vào danh sách thì khớp; giữ tên trong danh sách nhưng đổi trường thành `dns_name` thì lại không khớp.

“Dòng hai là đối chứng,” cậu nói. “Nó cho thấy đường đọc trường thông, miễn là cái tên có trong danh sách. Dòng ba là D3 trông ra sao nếu nó xảy ra.”

Cậu chạy thêm đoạn thử cũ về chuẩn hóa, dùng một rule riêng mà tên của S2 đã được ghi sẵn: bản ghi mang tên viết hoa và có dấu chấm cuối, chế độ giữ trường thì khớp, chế độ đổi tên trường và chế độ bỏ trường thì không. Trường hợp quên đổi về chữ thường thì chưa có lượt chạy nào; tôi chỉ suy từ mã rằng phép so đúng chuỗi sẽ trượt.

“Vậy mình chứng minh được D3 không xảy ra?”

“Cậu chứng minh được cách rule này phản ứng với ba đầu vào cậu tự đặt. Còn chuyện engine thật đã nhận gì lúc 09:01 ngày 22 thì đoạn code không biết.” Cậu ghi dưới kết quả: *đối chứng, không phải bằng chứng vụ việc.*

Huy nhìn dòng thứ hai. “Ngay bây giờ tôi thêm tên đó vào danh sách được.”

“Được, và nó sẽ bắt lần hỏi tiếp theo của đúng tên đó,” tôi nói. “Phương phải cho nó nguồn và hạn trước. Một mục IOC không có nguồn thì sáu tháng sau không ai dám xóa.”

## CIA, threat và risk trên ba dòng này

Minh vừa lưu kết quả vừa hỏi: “Một câu hỏi DNS thì liên quan gì tới bảo mật dữ liệu ạ? Nó đâu đọc được gì.”

Câu đó đáng để rời bảng điều tra vài phút.

Ba thuộc tính nền của an toàn thông tin, theo cách FIPS 199 dẫn luật liên bang Mỹ, đều nói về việc bảo vệ. **Confidentiality** (bí mật) là giữ các giới hạn đã được cho phép về truy cập và tiết lộ. **Integrity** (toàn vẹn) là chống sửa đổi hoặc phá hủy không đúng phép, gồm cả việc bảo đảm tính xác thực và không chối bỏ. **Availability** (sẵn sàng) là truy cập và sử dụng được kịp thời, tin cậy.

Đặt vào ba dòng của ta. S3, lời gọi export, đặt câu hỏi confidentiality: dữ liệu khách có tới tay người không được phép không? Nếu ai đó sửa bản ghi S1 để đổi máy nguồn, đó là integrity. Nếu collector nghẽn và log mất, availability của khả năng quan sát bị ảnh hưởng, dù dịch vụ báo cáo vẫn chạy. S2 đứng một mình không chạm rõ vào thuộc tính nào; nó chỉ đáng chú ý nếu nối được với một trong ba.

Bốn từ tiếp theo hay bị dồn vào một câu.

**Threat** là hoàn cảnh hoặc sự kiện có khả năng gây tác động xấu qua hệ thống thông tin. Sự kiện đe dọa (threat event) do một **threat source** gây ra: nguồn đó là ý đồ cùng cách thức nhắm vào điểm yếu, hoặc một tình huống vô tình khai thác nó. Người vận hành gõ nhầm lệnh export toàn bộ khách hàng cũng là threat source, không cần ác ý. Phương gạch chân: “Một tên miền lạ chỉ là thứ quan sát được. Nó chưa cho ta nguồn, càng chưa cho ta ý đồ.”

**Vulnerability** là điểm yếu trong hệ thống, quy trình, kiểm soát hay cài đặt mà một threat source có thể khai thác. Ở vụ này có một ứng viên cụ thể để kiểm: nếu `tok-4471` là loại bearer và gateway nhận nó từ bất kỳ địa chỉ nào, thì ai cầm được chuỗi token cũng gọi được export.

“Vậy bearer token là vulnerability chưa ạ?” Minh chen vào.

“Chưa kết luận được,” tôi đáp. “Nếu gateway đúng là nhận nó từ bất kỳ đâu thì ta có chuyện để sửa; còn chữ *nếu* ấy phải hỏi đội gateway đã.”

**Threat scenario** là một chuỗi sự kiện đe dọa rời rạc, gắn với một hay nhiều nguồn, xếp theo thời gian và dẫn tới tác động xấu. Chuỗi S1, S2, S3 trông giống một kịch bản. Nhưng kịch bản là giả thuyết để kiểm, không phải giấy phép gọi ba dòng là một incident.

**Risk** đo mức một tổ chức bị một hoàn cảnh hay sự kiện đe dọa, thường là hàm của tác động xấu và khả năng xảy ra. NIST không bắt ta nhân hai số. Để nói chuyện tại bàn, tôi viết một thang nội bộ: khả năng đặt là 0,2, một giả định để minh họa chứ không ước lượng từ dữ liệu nào, tác động chấm trên thang 1 đến 5. Vì chưa biết export chứa gì, tác động phải ghi là một khoảng, từ 2 đến 5, và điểm thô thành 0,4 đến 1,0. Khoảng rộng ấy chính là lý do việc kiểm phạm vi dữ liệu đứng đầu danh sách.

“Vậy phát hiện nằm đâu trong đó?” Minh hỏi.

“Phát hiện chỉ tạo tín hiệu cho người xem. Nó không tính risk và không tuyên án.”

## Ba cách phát hiện, sáu chặng

Chữ ký mới là một cách. NIST SP 800-94, bản năm 2007 về hệ thống phát hiện và ngăn xâm nhập, chia thêm hai cách nữa.

**Phát hiện bất thường** so hoạt động với hồ sơ (profile) của trạng thái bình thường của người dùng, máy, kết nối hay ứng dụng. Hồ sơ tĩnh sẽ lỗi thời; hồ sơ động thì có thể bị kẻ tấn công dạy dần bằng những bước nhỏ; hoạt động hiếm mà lành tính, như một đợt bảo trì hằng tháng, dễ thành cảnh báo nhầm. Con số một trên bốn mươi bảy của Minh hôm qua là một hồ sơ tí hon thuộc loại này. Một ví dụ giả định khác: hồ sơ ghi một máy thường hỏi khoảng 30 tên miền mới mỗi ngày, ngưỡng đặt gấp ba. Ngày nó hỏi 120 tên mới thì cảnh báo kêu; một cái tên lạ đơn lẻ chỉ đưa 30 lên 31 và đi qua.

**Phân tích giao thức có trạng thái** (stateful protocol analysis) theo dõi phiên đang ở bước nào và so hành vi với cách giao thức được phép dùng ở bước đó: nó ghép request với response, biết người này đã đăng nhập chưa, biết lệnh nào không được đi trước lệnh nào. Khác với phát hiện bất thường, hồ sơ ở đây do nhà sản xuất dựng từ đặc tả giao thức, không học từ mạng của riêng ta. Cái giá là tốn tài nguyên để giữ trạng thái. Với vụ này, một bộ phân tích như thế có thể biết request export nhận mã 200. Nó vẫn không biết người gọi có được phép không.

Minh hỏi: “Nếu bật phát hiện bất thường cho tên miền, tỷ lệ kêu nhầm chỉ một phần trăm thôi thì có ổn không ạ?”

Cậu không đợi ai đáp mà mở notebook, nơi đã viết sẵn một phép đếm với số giả định: 100.000 truy vấn, trong đó 10 là xấu thật, rule bắt được 90% và kêu nhầm 1% phần lành. Kết quả là 9 cảnh báo đúng lẫn trong 1.000 cảnh báo nhầm, tức chưa tới 1% số cảnh báo đáng làm. Gọi theo tên, precision = TP/(TP+FP) = 9/1.009, còn recall = TP/(TP+FN) = 9/10. Rule bắt được phần lớn cái xấu mà cảnh báo vẫn hầu hết là nhầm, vì cái xấu quá hiếm: đó là hiệu ứng tỷ lệ nền (base rate). Huy đọc con số, rồi đọc lại. “Một phần trăm nghe thì nhỏ.”

Với một bản ghi, đường đi từ nguồn tới người có thể chia sáu chặng:

1. **Nguồn:** resolver, hệ xác thực, gateway, cảm biến trên máy ghi sự kiện.
2. **Vận chuyển và chuẩn hóa:** hàng đợi, forwarder, parser đưa bản ghi vào schema.
3. **Rule, chữ ký, nguồn tình báo:** điều kiện đánh giá trên trường đã nhận.
4. **Tương quan và ngữ cảnh:** nối đối tượng và cửa sổ thời gian, kèm tài sản, phiếu thay đổi.
5. **Bất thường và học máy:** so với hồ sơ đã học.
6. **Người phân tích và ứng phó:** xem, quyết định, phê duyệt.

Đây là cách tôi sắp để giảng, không phải kiến trúc bắt buộc. Điểm cần nhớ: chặng sau không khôi phục được trường đã mất ở chặng trước. Vì thế đánh giá một detector phải xem cả độ phủ, độ trễ, độ đầy đủ trường và khả năng kiểm toán, không chỉ tỷ lệ đoán đúng.

Sự im lặng cũng có nhiều loại, và Minh tự liệt kê chúng ra bảng: **không có cảnh báo** chỉ nói đầu ra cuối cùng trống; **không có đầu vào** là detector chưa nhận bản ghi; **không khớp** là đã đánh giá và điều kiện sai; **bị tắt tiếng** là có tín hiệu nhưng chính sách loại đi. Nếu engine chỉ ghi khi trúng, ba loại sau trông giống hệt nhau từ bên ngoài. Minh đổi tên cột `no alert` thành `output status`, rồi thêm `input status` và `evaluation status` đứng cạnh. Nhìn cột mới, cậu nói: “Chiều nay em mới biết mình chỉ có quyền điền cột đầu tiên.”

## Hợp đồng dữ liệu trước mô hình

15:30, Tuấn kéo ghế đến cuối bàn. Tôi viết dưới bảng truy vết: **Hợp đồng dữ liệu tối thiểu**.

“Đây là schema hay checklist?” anh hỏi.

“Là thỏa thuận giữa người phát log, đường ống, detector và người phân tích: mỗi bản ghi phải mang gì để hôm sau còn trả lời được câu hỏi hôm nay không trả lời nổi.”

Bản nháp gồm bảy nhóm:

| Nhóm | Trường chính | Câu hỏi nó trả lời |
|---|---|---|
| Định danh bản ghi | `event_id`, `source_id`, `raw_record_ref`, phiên bản schema và parser | Đây có đúng là S2 không? |
| Thời gian | `event_time`, `ingest_time`, trạng thái đồng hồ | Xảy ra lúc nào, đến lúc nào? |
| Đối tượng | tài khoản, máy, mã token, phiếu thay đổi | Nói về ai, về cái gì? |
| Quan sát | trường thô, trường chuẩn hóa, trạng thái thiếu | Thấy gì, thiếu gì? |
| Nguồn gốc | chuỗi biến đổi, manifest, hạn giữ, quyền xem | Tin được tới đâu? |
| Dòng dõi phát hiện | rule và phiên bản, trường đã đọc, kết quả đánh giá cả khi không khớp, suppression kèm người chịu trách nhiệm và hạn | Ai đã hỏi gì? |
| Chất lượng | trùng lặp, lỗi parse, lý do rơi bản ghi | Bản ghi nào đang yếu? |

Đây là đề xuất thiết kế của chúng tôi, không phải schema đang chạy ở Asterion. Dòng “cả khi không khớp” là Huy thêm vào sau chuyện sáng nay. Nam phản đối ngay: ghi mọi lần không khớp của mọi rule sẽ phình gấp nhiều lần. Họ thỏa thuận thử cách ghi số đếm theo rule và nguồn mỗi phút, kèm mẫu bản ghi, rồi đo dung lượng trước khi quyết.

Giữ nhiều hơn không tự nhiên tốt hơn: quyền xem, che dữ liệu và hạn giữ phải qua Tuấn. Hash chỉ cho biết file không đổi từ lúc băm, không cho biết bản ghi nào đã rơi trước đó.

Nam đã mở ticket cho đoạn còn hở giữa collector và engine, ghi luôn phép kiểm sẽ đóng nó: đếm bản ghi theo phút ở hai đầu và đối chiếu offset hàng đợi ngày 22, kèm đồng hồ resolver. Phương nhắn đội gateway ngay tại bàn, rồi ghi tên mình cạnh nguồn tin về tên miền và lịch thay đổi. Huy nhận số đếm đánh giá và đề xuất cho rule. Minh chụp lại bảng truy vết trước khi ai xóa. Tuấn gật khi thấy tên mình ở ô rủi ro chấp nhận, còn tôi giữ AEGIS V0 ở quyền chỉ đọc.

“Không thêm tên đó vào danh sách tối nay?” Huy hỏi.

“Thêm, nếu Phương ghi nguồn là *điều tra nội bộ, chưa xác minh* và hạn hai tuần, với hành động là báo cho người trực chứ không chặn. Cái giá là có thể thêm một cảnh báo vô hại.”

Tuấn ký vào phiếu thay đổi. Người sửa rule là Huy, AEGIS không tự sửa gì.

Trước khi tắt đèn, Minh nhìn lại dòng D2. “Còn một khúc từ collector sang engine.”

“Và một câu lớn hơn,” Nam nói, thu dọn gói bánh. “Một trăm hai mươi giây kia là đồng hồ sai hay đường ống chậm. Muốn trả lời, phải biết mỗi điểm quan sát thật sự nhìn thấy gì của một gói tin, một luồng kết nối, một câu hỏi DNS và một request HTTP.”
