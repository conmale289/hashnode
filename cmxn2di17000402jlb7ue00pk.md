---
title: "Chương 1: Câu hỏi về điều bình thường"
datePublished: 2026-12-14T09:22:18.359Z
cuid: cmxn2di17000402jlb7ue00pk
slug: ai-for-cybersecurity-son-45ch-v4-ch001
tags: ai, machine-learning, cybersecurity

---

## 1\. Ba bản ghi và một ly trà đá

Ở Asterion Systems, Minh là kỹ sư junior tôi đang kèm; cậu nhắn xin mười phút rồi ôm laptop vào phòng họp nhỏ lúc 14:08 chiều 28/4. Nhóm đang phác AEGIS V0, trong đó `svc-report` gọi `POST /v1/export` để lấy báo cáo chứa tên khách hàng, mã hợp đồng và số tiền giao dịch. Bỏ sót một lần gọi có thể làm dữ liệu khách đi mất; buộc tội nhầm thì một đồng nghiệp ngồi sau `WS-0417` phải gánh hậu quả.

"Anh Sơn, em có ba bản ghi. Không rule phát hiện nào bắn cảnh báo, nhưng em thấy lạ."

"Ngồi đi, thám tử Minh," tôi đẩy ly trà sang. "Phí tư vấn tôi trả trước."

Rà soát quý sáng nay, cậu thấy một lời gọi export ngày 22/4, rồi lần sang log đăng nhập và DNS quanh 09:00. Bảng tóm tắt trên dashboard chỉ hiện giờ, nguồn và hành động. Tôi đánh số cho dễ gọi:

- **S1, auth**: tài khoản dịch vụ `svc-report` đăng nhập thành công từ máy trạm `WS-0417`.
- **S2, dns**: máy `WS-0417` tra tên `k7q2x9m4tz81wpb3vd.sync-cdn.example.invalid`, một chuỗi trông như gõ bừa bàn phím.
- **S3, api**: lời gọi `POST /v1/export` dùng token mang mã `tok-4471` (log chỉ ghi mã định danh, không ghi giá trị bí mật).

"Đọc liền mạch, đăng nhập, rồi export, rồi máy mới tra cái tên kia, em thấy giống một cuộc tấn công," Minh nói tiếp. "Em định đề xuất dựng anomaly detection cho cả ba nguồn, làm mảnh đầu tiên của AEGIS."

AEGIS V0 mới là bản nháp tôi mở để nhóm ghi được nguồn, thứ tự và chỗ chưa biết trước khi đặt detector lên trên. Minh muốn detector tìm những lệch chuẩn; tôi muốn nó không học nhầm thứ tự của dashboard.

"Trước khi nói đến thuật toán, cho tôi hỏi: lạ so với cái gì?"

"So với... bình thường?"

"Bình thường của ai, trong khoảng nào, trên máy nào?" Tôi cầm bút lên bảng, chữ xấu đến mức Nam từng hỏi tôi có dùng thuật toán nén không, và kẻ ba cột: **thấy**, **nghi**, **biết**.

Minh điền cột "thấy" và "nghi", rồi giành bút, viết xuống góc bảng: *Việc: dựng timeline theo thứ tự dashboard.*

"Còn cột 'biết' thì em có một dòng. Sáng nay em tra lịch sử đăng nhập: ba mươi ngày qua, `svc-report` vào từ `WS-0417` đúng hai lần."

"Hai là con số đếm được, ở cột này. Giờ có việc gấp hơn: log thô của DNS giữ bao lâu?"

"Retention, tức thời gian giữ trước khi xóa, là bảy ngày, anh. Xoay vòng lúc nửa đêm."

Tôi đếm trên đầu ngón tay. "Vậy ngày 22 là ngày cũ nhất còn giữ, 00:00 đêm nay bị xóa."

Minh hơi tái mặt. "Kéo dài thì phải đổi cấu hình, qua chị Hạnh duyệt. Có lối khẩn: việc hoàn tác được thì làm trước, nhưng phải được duyệt trước bốn giờ chiều. Quá giờ thì phải trả về bảy ngày và xóa bản sao tạm, vì giữ thêm log có định danh mà không ai duyệt là vi phạm."

"Vậy mình có hai hạn. Bốn giờ là hạn xin chữ ký. Lỡ nó thì nửa đêm vẫn mất ngày 22. Còn chưa đầy hai tiếng."

## 2\. Đóng băng trước, tranh luận sau

14:15. Tôi bật loa ngoài gọi Nam, người giữ pipeline log của nhóm, tức đường ống gom log từ các nguồn về kho.

"Nam, tôi cần nhờ một việc hơi gấp. Cậu đang ăn gì đó à?"

"Bánh quy," Nam nói, miệng còn nhai. "Nghe giọng anh là biết chiều nay tôi không ăn hết gói này."

"Tôi đền gói khác. Ba nguồn auth, API và DNS: cậu kéo dài retention, sao ra một bản đóng băng không ai được sửa, chụp lại cấu hình collector, chương trình đi gom log, cùng bảng ánh xạ trường đang chạy, rồi tính hash bản sao và ghi vào ticket." Tôi quay sang Minh: "Hash là dấu vân tay số của file, sửa một byte là nó đổi."

"Ba nguồn, không chỉ DNS?" Nam hỏi.

"DNS sắp hết hạn, nhưng thiếu một trong ba thì sau này không đối chiếu được."

"Vậy là ba cái hash. Quy định của chị Hạnh: ticket muốn được duyệt phải đính hash đủ cả ba nguồn."

"Cậu cho DNS chạy trước."

"Nó nặng nhất, tôi chưa dám hứa giờ. Kéo retention thì làm được ngay, nhưng chưa ai duyệt."

"Gọi nó đúng tên: thay đổi khẩn, hoàn tác được. Minh soạn ticket xin duyệt."

"Chạy đây."

Minh chờ Nam cúp máy mới hỏi: "Trong bản sao có định danh của đồng nghiệp và tài khoản. Bốn giờ mà chị Hạnh không duyệt thì người đang giữ nó là em ạ?"

"Ticket ghi tên tôi là người đề nghị. Không được duyệt thì mình trả cấu hình, xóa bản sao và ghi lại là đã xóa. Còn trong hai tiếng này chỉ Nam, cậu và tôi được đọc. Giữ thêm còn hoàn tác được, xóa thì không."

## 3\. Chữ "sự cố"

14:31, Minh kéo ghế sang cạnh tôi. "Ticket cho chị Hạnh đây, anh xem giúp em trước khi gửi."

Tiêu đề viết: **"\[Sự cố\] Nghi ngờ lộ token svc-report, cần đóng băng log"**.

"Tôi chỉ vướng hai chữ đầu," tôi nói.

"SOC là đội trực an ninh, em biết mà. Em để chữ đó để ticket vào hàng đợi của họ và được duyệt nhanh; họ sẽ tự lọc xem đáng mở không mà anh."

"Ở đây chữ 'sự cố' không chỉ là mức gấp. Nó kích hoạt luồng ứng phó: gọi trực ban, báo quản lý, và việc đầu tiên người ta hay làm là khóa tài khoản. Hai lượt báo cáo mỗi ngày dừng theo, còn chủ máy `WS-0417` có người đến hỏi thăm trước giờ tan ca."

Minh rút tay khỏi phím Enter. "Em tưởng nó chỉ là mức gấp."

"Để đặt tên cho đúng, nhìn từng dòng. S1 là gì?"

"Một lần đăng nhập."

"Một **event**: điều quan sát được, và gần như tất cả vô hại. Còn cái tên dài ở S2?"

"Cái đó thì đáng ngờ."

"Đáng ngờ đủ để gọi là **indicator**, dấu hiệu cho thấy một incident có thể đã xảy ra hoặc đang xảy ra. Chữ 'có thể' phải giữ. Còn muốn gọi S3 là **incident** thì cậu phải chỉ ra cái gì bị vi phạm hoặc sắp bị: ai đó export mà không được phép chẳng hạn. Dòng nào trên bảng nói thế?"

"Không dòng nào."

Nam, được thêm vào bản nháp, nhắn chen: *Nói gọn, incident là chữ làm điện thoại sếp reo.*

Cậu gõ lại tiêu đề: **"Đóng băng log để phục vụ đánh giá: đang điều tra, có indicator chưa xác minh"**, rồi thêm: *Chưa kết luận sự cố; đóng băng nhằm bảo toàn bằng chứng, có thể hoàn tác.*

"Gửi đi," tôi nói.

15:02 chị Hạnh, người duyệt thay đổi của Asterion, trả lời qua chat: *Đã nhận. Việc kéo retention tôi ghi là thay đổi khẩn; sẽ duyệt chính thức trước 16:00 khi ticket có hash đủ ba nguồn.*

## 4\. Hai trên bao nhiêu

Ticket vào hàng đợi, và hai người đọc thấy tên `svc-report` liền sang: Huy, kỹ sư phát hiện cấp cao, và chị Phương, phụ trách tình báo mối đe dọa và ứng phó sự cố. Huy ngồi sát cửa, đặt cuốn runbook in ra lên đùi. "Đừng biến cái này thành thứ đánh thức ca đêm."

Phương cầm bút đỏ, viết sau mỗi dòng trong cột "thấy" tên nguồn và mấy chữ *chưa xem bản gốc*. "Đừng ghi tên người lên đây. `WS-0417` có người ngồi sau nó."

Huy nhìn dòng của Minh ở cột "biết". "Hai lần. Hai trên bao nhiêu?"

Minh kéo truy vấn ra đếm. "Sáu mươi hai lần đăng nhập thành công trong ba mươi ngày tính tới giờ. Sáu mươi lần từ `rpt-sched-01`, máy chạy báo cáo, ngày hai lượt. Hai lần từ `WS-0417`. Khoảng ba phần trăm. Vậy là bất thường rồi, đúng không anh?"

"Trong hai lần đó có S1 không?"

Cậu cuộn lên, tai đỏ dần. "Có... Em lấy chính cái đang xét làm tiền lệ cho nó."

"Bỏ nó ra. Bỏ cả những gì xảy ra sau nó."

"Trước S1, trong khoảng đó, còn đúng một lần từ `WS-0417`, ngày 9/4. Một trên bốn mươi bảy."

"Giờ câu 'lạ so với cái gì' có đủ chủ ngữ rồi," tôi nói, và viết lên bảng: *với* `svc-report`*; xét máy nguồn; ba mươi ngày qua, chỉ phần trước thời điểm đang xét, tức hơn ba tuần*. "Đó là baseline: mô tả điều vẫn thường xảy ra với một đối tượng cụ thể trong một khoảng cụ thể. Anomaly là chỗ lệch khỏi nó. Đổi đối tượng hay đổi khoảng thì cùng một dòng log có thể từ lạ thành quen."

"Ví dụ nếu `WS-0417` là máy người vận hành vẫn dùng để chạy lại báo cáo cuối tháng?" Minh hỏi.

"Thì nhìn một tháng thấy hiếm, nhìn một năm thấy đều như vắt chanh. Log đăng nhập không tự kể ngữ cảnh đó. Phải đi hỏi: lịch thay đổi, chủ máy, chủ tài khoản. Lần 9/4 làm gì?"

"Em không biết ạ. Lịch bảo trì em chưa mở."

Huy gõ ngón tay lên bìa runbook. "Vậy đừng vội gọi nó là tiền lệ. Lỡ hôm đó cũng là người lạ, cậu vừa dạy hệ thống coi kẻ trộm là người quen."

Minh ghi lại, rồi quay sang tôi. "Thế tối nay mình khóa `svc-report` cho chắc? Cái tên miền kia trông bẩn lắm."

"Trông bẩn so với cái gì?" Câu của chính tôi quay lại, cậu cười méo. "CDN đàng hoàng cũng đẻ ra tên ngẫu nhiên. Hình dạng cái tên chỉ đáng để mình đi hỏi: trước đó đã ai tra nó chưa, máy nào khác tra, nó trả về địa chỉ gì, bên tình báo biết gì. Chưa câu nào có người hỏi."

Ba giả thuyết lên bảng. Minh đặt H1: một thay đổi hợp lệ, như triển khai hay bảo trì. Nam nhắn H2: lỗi dữ liệu, như log đến trễ, đồng hồ lệch, ánh xạ nhầm máy với người. Tôi viết H3: lạm dụng mà rule hiện tại chưa bắt được, dù là tài khoản, token, máy `WS-0417` đã bị chiếm, hay tên miền kia là hạ tầng độc. "Ba cái không loại trừ nhau. Mình đi tìm bằng chứng đẩy được từng cái lên hay xuống."

Minh chưa buông. "Em nghĩ sự việc xấu thật chắc rất hiếm, còn detector thì hay kêu. Vậy cảnh báo nào kêu cũng dễ là báo nhầm."

"Ý cậu đứng được nếu tỷ lệ sự việc xấu đủ thấp, mà thấp đến đâu thì chưa có số. Và có một việc phải làm trước khi quyết đêm nay. Một tiếng rồi mình cãi nhau trên bản tóm tắt. Chị Phương viết đúng, chưa ai xem bản gốc, kể cả tôi. Cậu mở ba bản ghi thô, nhờ chị Phương truy log API còn giữ, tìm bốn thứ. Mỗi dòng mang những giờ nào. Trường nào có mặt ở hơn một dòng: phiên, mã token, địa chỉ, tên máy. Từ ngày 22 tới giờ `tok-4471` được gọi lúc nào, từ đâu. Lần export hôm đó trả mã gì, bao nhiêu byte."

"Còn khóa tài khoản?"

"Tạm thời không, vì khóa là dừng hai lượt báo cáo mỗi ngày. Chữ 'tạm' hết hạn khi bốn câu kia có trả lời."

Phương đã mở console gateway. Huy gập runbook: "Tôi chờ. Mong là chờ ngắn hơn ca đêm."

## 5\. Một trăm mười lăm giây trên bảng

15:12. Minh đang chép giờ từ ba bản ghi thô thì dừng tay. "Anh Sơn, mỗi dòng có hai giờ. Em bấm vào tiêu đề cột xem dashboard sắp theo gì." Giọng cậu lạc đi. "Nó sắp theo ingest time, giờ pipeline nhận được bản ghi. Thứ tự 'đăng nhập, export, rồi DNS' em kể lúc đầu là thứ tự đến nơi."

Cả tiếng vừa rồi tôi mặc định cột đó là giờ sự việc xảy ra, mà chưa mở bản gốc nào.

Cậu kẻ lại lên bảng, giờ ngày 22/4:

| Bản ghi | Nguồn ghi lúc (event) | Đến pipeline (ingest) | Trễ |
| --- | --- | --- | --- |
| S1, auth | 09:00:00 | 09:00:04 | 4 s |
| S2, dns | 09:01:00 | 09:03:00 | 120 s |
| S3, api | 09:02:00 | 09:02:05 | 5 s |

Cậu sắp theo cột event: S1, S2, S3. Theo cột ingest: S1, S3, S2. "Theo giờ nguồn ghi, S2 đi trước S3 sáu mươi giây. Nhưng đường đi của nó trễ hơn S3 một trăm mười lăm giây, 120 trừ 5. Trễ thêm 115 mà chỉ đi trước 60, nên nó đến sau S3 năm mươi lăm giây."

Tôi viết **115 > 60** lên bảng. Minh lấy giẻ, nhìn dòng *dựng timeline theo thứ tự dashboard* do chính tay mình viết, và xóa nó đi.

Nam nhắn: *DNS đi qua forwarder, trạm chuyển log, có hàng đợi trên đĩa, hay nghẽn.*

"Nghẽn đúng 09:00 hôm 22, hay nghẽn nói chung?" Phương hỏi.

*Chưa biết. Tôi chưa có metric hàng đợi hôm đó.*

"Còn đồng hồ resolver, máy trả lời DNS?" chị quay sang tôi. "120 giây đó là trễ thật à?"

"Chưa chắc. Đó là giờ pipeline trừ giờ resolver tự ghi. Resolver chạy chậm chín mươi giây thì trễ thật chỉ còn ba mươi, và DNS thật ra xảy ra lúc 09:02:30, sau API. Còn nếu nó chạy nhanh quá một phút, DNS có thể đã đứng trước cả đăng nhập."

Minh nhìn bảng như nhìn kẻ phản bội. "Vậy thứ tự đúng là gì ạ?"

"Nếu đồng hồ auth và API đúng, mà hai cái đó cũng chưa ai kiểm, thì đăng nhập trước export. DNS đứng đâu phải chờ kiểm đồng hồ resolver."

Cậu quay lại bản thô, dò tiếp câu thứ hai, đọc nửa chừng thì ngừng. "Anh... cột địa chỉ bảng tóm tắt không hiện. S1 đến từ 198.51.100.23. Cái export đến từ 203.0.113.40."

Phương đặt bút đỏ xuống. "Cái gì nối S3 với hai dòng kia?"

Minh dò từng trường. "Auth ghi `svc-report`. DNS ghi tên máy. API chỉ ghi token và địa chỉ." Cậu nuốt khan. "Không có gì ạ. Chỉ có giờ gần nhau. `tok-4471` thuộc `svc-report` là em tự đoán."

"Có thể đoán đúng," tôi nói. "Địa chỉ kia có thể là cổng NAT, nơi nhiều máy công ty đi chung ra ngoài, có thể là một máy khác hẳn, token có thể thuộc một tích hợp chẳng liên quan."

15:21, Phương đọc từ màn hình của chị. "Log gateway còn giữ bắt đầu từ 00:00 ngày 22. Trong đó `tok-4471` có đúng một lời gọi, chính là S3. Export từ 203.0.113.40 bằng token khác: tôi đã tìm, không có. S3 trả 200, 2,1 MB. Gateway không ghi nội dung, nên phạm vi dữ liệu là chưa xem được. Trước ngày 22 thì log xoay mất rồi, không phải 'không có'."

"Vậy mình đã có mã trả lời và kích thước, nhưng chưa biết dữ liệu nào đi ra," tôi nói. "Minh, mở metadata của export và hồ sơ endpoint: kiểm response status, size, và data scope; ghi rõ cái nào biết, cái nào chưa. Đây là việc quyết định mức ảnh hưởng, không phải thủ tục sau cùng."

"Dữ liệu đã đi ra," Minh nói. "Mình thu hồi token luôn chứ ạ?"

"Đã trả ra, được phép hay không thì chưa biết. Tôi đề nghị treo chứ đừng hủy: gần bảy ngày qua nó không có lời gọi nào khác, nên treo ít khả năng làm gãy việc gì, và mở lại được. Cái giá: một việc chạy theo tháng sẽ lỗi, còn nếu có người đang dùng nó thì họ biết mình để ý. Cho tới khi Minh kiểm xong phạm vi, không khóa tài khoản là một quyết định chấp nhận rủi ro; impact vẫn chưa biết." Tôi gõ đúng mấy câu đó vào ticket, gắn anh Tuấn, quản lý an ninh. Bốn phút sau anh trả lời: *Treo. Ghi giờ, chủ token xuất hiện thì xem lại. Tài khoản giữ nguyên.*

"Còn đêm nay ai canh?" Huy hỏi, rõ là hỏi cho ca của người mình.

Chúng tôi chốt tại bàn. Huy viết một truy vấn lưu sẵn trên log auth và gateway, chạy mười lăm phút một lần, lọc theo giờ pipeline nhận để bản đến trễ không lọt. Người trực SOC đêm đọc kết quả, thấy một trong ba thứ thì gọi chị Phương. Một, `svc-report` đăng nhập từ máy không phải `rpt-sched-01`; nền là một trong bốn mươi bảy. Hai, bất kỳ lời gọi nào mang `tok-4471`, kể cả bị từ chối. Ba, bất kỳ export nào từ 203.0.113.40. Hai điều sau được thêm ngay vì token và IP chưa nối được với nhau; không cần chờ một lần đăng nhập mới page. Tôi ghi cả việc kiểm response status, size và data scope của S3 vào danh sách trước ca đêm.

Huy đọc lại một lượt. "Ba giờ sáng vẫn hiểu."

## 6\. Kế hoạch đổi hình

15:30. "Em hỏi bên API gateway," Minh nói, "xem `tok-4471` cấp cho ai, lúc nào, hết hạn khi nào, và 203.0.113.40 có phải cổng ra của mình không."

"Câu trả lời đổi được gì?"

"Token của dịch vụ khác thì S3 rời chuỗi. Token cấp đúng cho phiên đăng nhập ở S1, đi qua cổng công ty, thì chuỗi đứng, còn lại câu hỏi có ai được phép làm không. Của `svc-report` mà địa chỉ không ai nhận thì H3 nặng lên."

"Hỏi thêm hai câu," Huy nói. "`svc-report` có được phép đăng nhập từ máy trạm không. Và trước S1 có lần đăng nhập hỏng nào không."

Nam nhắn: *Ánh xạ sai thì là H2, phần đó tôi lo. Tôi xem luôn đồng bộ giờ của resolver.*

Phương nhận tra lịch thay đổi ngày 9/4 và 22/4, rồi tới tên miền: log DNS còn giữ có ai khác tra không, nó trả về địa chỉ nào, nguồn tình báo của chị nói gì. Chị cũng nhắc: dòng chưa rõ collector thì chưa vào hồ sơ. Huy nhận tìm xem rule nào đã đánh giá ba bản ghi, và xin bên quản máy trạm cho biết tiến trình nào trên `WS-0417` đã tra cái tên đó, nếu máy có ghi.

Minh đề xuất thêm một người chưa nghe giả thuyết nào đọc ba bản ghi đã bỏ định danh. Tôi ghi vào ticket: một analyst ca đêm, bốn mươi lăm phút.

15:41, điện thoại tôi rung. Nam: *Hash auth và API xong. Quy trình lưu trữ bắt buộc chạy script đóng các file DNS thành một gói rồi hash gói. Bước đó không phải lựa chọn của tôi; bỏ nó thì hồ sơ không đúng procedure. Qua năm giờ mới xong.*

Minh buông bút. "Mẫu ticket có đúng một ô hash cho mỗi nguồn, nghĩa là phải chờ gói. Quá bốn giờ là bản sao bị xóa, nửa đêm mất ngày 22."

"Ô trong mẫu không phải người duyệt. Đọc lại đúng chữ chị ấy viết."

Cậu mở lại tin nhắn. "'Khi ticket có hash đủ ba nguồn.' Chị không viết hash của gói. Bản sao DNS là bảy file rời, mình hash từng file được không ạ?"

Tôi chuyển câu hỏi cho Nam. *Được, vài phút là có bảy cái. Nhưng hai việc đọc cùng một ổ đĩa, gói sẽ xong muộn thêm, tôi đoán chừng hai chục phút.*

"Gói đằng nào cũng lỡ bốn giờ," tôi nói. "Cho nó muộn thêm để có bảy hash kịp giờ. Cậu vẫn chạy đủ script; mình chỉ thêm một bước đọc. Minh ghi tên, kích thước, hash từng file vào manifest, tức tờ kê, và nói thẳng trong ticket là gói chưa xong. Đủ hay không là chị Hạnh quyết."

"Bảy file là toàn bộ DNS rồi ạ?"

"Toàn bộ những gì mình đã sao. Forwarder mà đánh rơi bản ghi trước đó thì manifest không biết. Còn bản sao có khớp nguồn không thì phải so trước khi nguồn xoay."

*Tôi so hash bảy file trên nguồn trước nửa đêm,* Nam nhắn. *Không so được thì tôi ghi "chưa so".*

Nam chạy ngày 22 trước. Mấy phút sau, bảy dòng nằm trong ticket, kèm hash của chính tờ manifest.

## 7\. AEGIS V0, một bản nháp

15:52, sớm tám phút, chị Hạnh trả lời: *Duyệt có điều kiện. Manifest phủ cả bảy file, tôi coi là đủ hash cho DNS. Gói lưu trữ và hash của nó là việc còn nợ số 1 (OI-1): Nam đính kèm trước 08:30 sáng mai; cùng kết quả giải gói và so từng file với manifest. Thiếu hoặc lệch, tôi xem lại việc giữ bản sao.*

Nam nhắn: *Tối nay tôi ở lại canh job. Anh nợ thêm gói bánh.* Phương dán nhãn *chờ OI-1* lên dòng DNS trong hồ sơ.

Tôi tạo trang mới tên **AEGIS V0** và viết: *Bản nháp phạm vi dữ liệu và bằng chứng, chỉ đọc. Chưa có detector. Không buộc tội ai, không tự sửa gì. Việc của V0: đặt giờ nguồn ghi và giờ pipeline nhận cạnh nhau, ghi nguồn cho từng ô, để trống chỗ chưa biết.*

Minh đọc qua vai tôi. "Em tưởng đề xuất anomaly detection của em bị bỏ."

"Cậu vừa làm nó bằng tay. Detector mà học từ dashboard hôm nay thì học luôn thứ tự bị đảo. V0 lo cái nền đó trước, detector của cậu đứng lên trên."

Cậu đổi tiêu đề timeline thành **"Ba event cần điều tra, chưa xác thực"**.

Minh đọc lại cột "biết": *với* `svc-report`*,* `WS-0417` *xuất hiện một lần trong bốn mươi bảy lần đăng nhập trước S1; ngữ cảnh lần đó chưa rõ. Log cả ba nguồn đã được giữ. Giờ nguồn ghi cho thứ tự khác dashboard, còn chờ kiểm đồng hồ. Trong log gateway còn giữ,* `tok-4471` *chỉ có một lời gọi, trả 200; token đang treo. Chưa có gì nối S3 với* `svc-report`*.*

"Lúc hai giờ em nghĩ cột này sẽ có chữ 'bị tấn công'," cậu nói. "Giờ nó toàn chỗ trống có tên."

Cậu chỉ vào cái tên miền dài. "Mai anh Huy mở rule. Giả sử không dòng nào nhắc tới cái tên này. Khi đó 'không bắn' là rule đã thấy nó mà cho qua, hay rule chưa từng thấy nó?"

Tôi đặt ly trà xuống. Câu đó hơn mọi thứ tôi viết chiều nay. "Đã thấy mà cho qua thì mình xét logic của rule. Còn nếu log resolver không đổ vào engine, hay trường tên miền không ai đọc, thì sự im lặng chẳng nói gì về H3. Mai bắt đầu từ đó: đi theo bản ghi S2, từ resolver tới rule."

Nam nhắn: *Gói DNS vẫn đang chạy.* Tôi cầm ly trà lên. Đá đã tan hết, trà nhạt như nước ốm. Tôi uống nốt, vì đã trả tiền rồi.

---

## Ghi chú kỹ thuật (ngoài truyện)

Nguồn chính là NIST SP 800-61 Rev. 3, thay thế Rev. 2.

### 1\. SOC làm gì với một dòng "lạ"

Việc của SOC (trung tâm điều hành an ninh) gồm bốn phần: nhận tín hiệu, triage, điều tra, và quyết định có tuyên bố incident hay không. Rev. 3 nêu việc xem xét các sự kiện có khả năng bất lợi từ giám sát liên tục, rồi tuyên bố khi incident đã xảy ra; gửi cảnh báo tới SOC và người ứng phó; đưa ngữ cảnh như danh mục tài sản vào phân tích. Triage là xem nhanh để quyết bỏ, theo dõi hay điều tra, gấp đến đâu.

### 2\. Event, indicator, incident

**Event** là điều gì quan sát được trong hệ thống hoặc mạng; **adverse event** là event có hậu quả tiêu cực. **Incident** theo Rev. 2 là vi phạm hoặc đe dọa sắp vi phạm chính sách an ninh máy tính, chính sách sử dụng chấp nhận được hoặc thực hành an ninh chuẩn; truyện dùng cách này vì gọn.

**Indicator** là dấu hiệu cho thấy một incident có thể đã xảy ra hoặc đang xảy ra; ngay cả indicator chính xác cũng chưa chắc có nghĩa đã có incident.

### 3\. Baseline, anomaly, ngữ cảnh

NIST gọi việc đo đặc trưng của hoạt động được kỳ vọng để dễ nhận ra thay đổi là profiling; phần đo được thường gọi là baseline. Xét một trường hợp đếm cụ thể. Chọn đối tượng u (tài khoản, máy...), đặc trưng v, thời điểm đang xét t, và cửa sổ W kết thúc ngay trước t. Gọi N là số sự kiện của u trong W, và n là số trong đó mang đặc trưng v:

> p = n / N.

Anomaly là quan sát lệch khỏi baseline quá mức nhóm chọn theo chi phí báo nhầm và bỏ sót. Theo suy luận của tác giả, cặp tài khoản và máy hiếm như trong truyện chưa nói gì về ác ý và chưa phải incident; ngữ cảnh mới quyết định đọc nó theo giả thuyết nào. Số liệu trong truyện là giả định: 62 lần đăng nhập thành công trong 30 ngày, 60 từ rpt-sched-01 và 2 từ WS-0417; trước S1, 1 lần từ WS-0417 trên 47 lần đăng nhập.

**Ví dụ ngưỡng (số giả định).** Nhóm chọn báo khi N ≥ 30 và p &lt; 0,05. Tài khoản u có N = 200 lần đăng nhập, máy X chiếm n = 4: p = 0,02, báo. Nếu n = 14 thì p = 0,07, im. Hạ ngưỡng xuống 0,01 thì trường hợp đầu cũng im. Thử trên log cũ, đếm số cảnh báo người trực phải đọc mỗi ngày rồi mới chọn.

**Ba chỗ dễ sai.**

- Không cắt cửa sổ tại t thì sự kiện đang xét và mọi thứ sau nó lọt vào n, N. Khi t lùi về quá khứ, dữ liệu còn lại ngắn hơn tên gọi "30 ngày", nên ghi độ dài thật.
- N = 0 hoặc quá nhỏ: trả về "chưa đủ dữ liệu", đừng trả về số 0.
- Một job theo lịch chiếm gần hết mẫu. Giả định 40 lượt theo lịch và 4 lượt tay, trong đó 1 lượt từ máy X: gộp chung p = 1/44, chỉ xét lượt tay p = 1/4. Tách tầng hoặc đếm theo ngày, và nói rõ đã chọn gì.

**Giới hạn và cách kiểm.** Cửa sổ ngắn không thấy việc lặp theo quý. Baseline nhiễm nặng hơn: tiền lệ thực ra là kẻ xâm nhập thì lần sau trông quen. NIST lưu ý với phần lớn cách profiling khó phát hiện chính xác, nên dùng như một trong nhiều kỹ thuật. Kiểm bằng cửa sổ dài hơn nếu còn log, và đối chiếu từng lượt trong n với lịch thay đổi.

### 4\. Event time, ingest time và đồng hồ

Giống một lá thư có ngày viết và ngày bưu điện nhận: event time e là mốc nguồn ghi lúc sự việc xảy ra; ingest time g là mốc pipeline nhận được:

> lag = g − e.

Cho A xảy ra trước B (e_A &lt; e_B). Vì g = e + lag, bản ghi B đến trước A đúng khi

> lag_A − lag_B > e_B − e_A.

Nếu vế trái nhỏ hơn vế phải, thứ tự được giữ; nếu bằng nhau, kết quả phụ thuộc bộ sắp xếp. Khi e_A = e_B, bản có lag nhỏ hơn đến trước; nếu hai lag cũng bằng nhau thì hai cách sắp cho kết quả như nhau.

Trong bảng của truyện, mốc giờ lấy từ lab synthetic, lag là phép trừ tính tay, và chỉ cặp (S2, S3) thỏa điều kiện. Lab chỉ xác nhận hai thứ tự khác nhau, không tính lag hay điều kiện này. Ba sự kiện đặt tay chỉ minh họa, không đại diện cho telemetry thật.

**Đồng hồ lệch.** NIST khuyến nghị đồng bộ đồng hồ các máy, vì giờ khai báo không nhất quán làm việc tương quan sự kiện khó hơn. Giả sử pipeline đúng giờ và resolver chậm δ giây (δ âm là nhanh). Giờ thật của sự kiện là e + δ, trễ thật là lag − δ: số đo trộn trễ đường truyền với độ lệch. Trễ thật không thể âm, nên δ không vượt quá lag đo được; điều đó chặn chiều "chạy chậm", còn chiều "chạy nhanh" thì số liệu này không chặn. Phải tìm trạng thái đồng bộ giờ quanh thời điểm đó.

### 5\. Trình tự và sợi nối

Rev. 3 nêu việc xác định trình tự sự kiện khi phân tích incident (truyện chưa tuyên bố incident nên chỉ mượn phương pháp), và tương quan thông tin từ nhiều nguồn, chẳng hạn bằng SIEM.

SIEM là hệ thống gom log nhiều nguồn để tìm kiếm và chạy luật tương quan; SOAR tự động hóa các bước ứng phó đã định sẵn. Theo suy luận của tác giả, gần nhau về giờ chưa chứng minh cùng một chuỗi hành động; cần một thuộc tính nối. Phần dưới là kiến thức kỹ thuật chung và lập luận của tác giả, không lấy từ NIST.

**Token là gì.** Token là mẩu dữ liệu máy chủ chấp nhận thay mật khẩu. Nó được cấp sau một lần đăng nhập, hoặc cấp thẳng cho một dịch vụ đã cấu hình sẵn, và đi kèm từng yêu cầu. Với loại *bearer*, máy chủ chỉ kiểm token còn hạn, chưa bị thu hồi và đủ quyền: ai cầm được thì gọi được, từ máy khác, không đăng nhập lại. Vì thế canh đăng nhập thôi không thấy token bị lấy cắp.

**Các sợi nối, từ chặt đến lỏng.**

| Thuộc tính | Nối được | Bẫy |
| --- | --- | --- |
| Nhật ký cấp token: mã token, tài khoản, phiên, hạn | lời gọi API với phiên đăng nhập | nhật ký đã xoay; mã được dùng lại |
| Mã phiên (session) | các dòng trong một phiên | nguồn không ghi hoặc cắt ngắn |
| Mã yêu cầu (request id) | gateway với dịch vụ phía sau | dịch vụ không truyền tiếp |
| Tài khoản | rất rộng | tài khoản dịch vụ dùng chung |
| Địa chỉ IP, kèm bảng DHCP và log NAT | địa chỉ với máy vào đúng lúc đó | cấp lại địa chỉ; nhiều máy chung NAT |

**Cách nối.** Chọn khóa chung, chuẩn hóa cách viết, kiểm thời gian: token được cấp trước lời gọi và còn hạn, tính cả đồng hồ lệch. Đếm kết quả khớp: không có thì để rời, hơn một thì ghi "mơ hồ", đừng chọn dòng hợp ý.

**Ví dụ giả định**, dữ liệu bịa riêng, không phải log trong truyện:

```text
auth  10:00:00  account=svc-demo session=ses-41 host=PC-07 ip=192.0.2.10
issue 10:00:02  token=tok-demo-7 account=svc-demo session=ses-41 exp=11:00:02
api   10:05:00  token=tok-demo-7 ip=192.0.2.99 POST /v1/export
```

`api.token` khớp `issue.token`, `issue.session` khớp `auth.session`, và 10:05 nằm trong hạn. Kết luận được: token của lời gọi được cấp cho phiên đăng nhập đó. Chưa kết luận được ai gọi: địa chỉ khác nhau.

Trường hợp không nối được: dòng cấp là `token=tok-demo-8 account=svc-demo session=- grant=client_credentials`, tức cấp thẳng cho một dịch vụ. Không có phiên để lần về. Trùng tài khoản và sát giờ vẫn chưa đủ, nên để rời và đi hỏi dịch vụ nào giữ khóa xin token. Còn nếu không tìm thấy dòng cấp nào thì ghi "chưa biết", không ghi "không liên quan".

### 6\. Giữ bằng chứng: hash nói được gì

Theo Rev. 3, RS.AN-06 nói việc ghi lại thao tác điều tra phải giữ tính toàn vẹn và nguồn gốc của các ghi chép. RS.AN-07 nói điều tương tự cho dữ liệu và metadata của incident được thu thập, và gắn việc đó với quy trình bảo quản bằng chứng cùng chính sách lưu giữ của tổ chức. Đoạn đó không bàn hash hay manifest; phần sau là lập luận của tác giả.

Hash trùng chỉ cho thấy file không đổi từ lúc băm, nếu manifest và giá trị đối chiếu được giữ ngoài tầm sửa của người sửa được file. Nó không cho thấy bản sao giống nguồn khi chưa so, nguồn ghi đúng, hay không có bản ghi rơi trước khi sao.

Vì vậy phép kiểm tối thiểu gồm: băm từng file ở nguồn, so từng cặp với bản sao, đối chiếu tập tên file để bắt file thiếu hoặc thừa, rồi ghi hash của manifest vào ticket. Đoạn lệnh dưới đây giả định mỗi ngày một file, nằm trong hai thư mục `nguon/` và `saoluu/`; hãy thử trên file giả trước khi dùng cho bằng chứng.

```sh
(cd nguon && shasum -a 256 *) > nguon.sha256          # manifest tại nguồn
(cd saoluu && shasum -a 256 -c ../nguon.sha256)       # so từng file với bản sao
diff <(ls nguon) <(ls saoluu) && echo "tập tên trùng"  # bắt file thiếu hoặc thừa
shasum -a 256 nguon.sha256                            # hash của manifest, ghi vào ticket
for f in nguon/*; do echo "$f"; head -n 1 "$f"; tail -n 1 "$f"; done
```

Vòng lặp cuối chỉ in dòng đầu và dòng cuối; nó chỉ gợi ý khoảng phủ khi file đã sắp theo event time. Với log đến trễ, phải quét trường thời gian để lấy giá trị nhỏ nhất và lớn nhất, không suy ra từ hai dòng biên. Nếu có gói lưu trữ, giải ra chỗ trống, chạy `shasum -c` với manifest, đạt rồi mới ghi hash của gói. Ghi thêm số file, khoảng ngày thực sự phủ, ai sao, lúc nào, từ đâu. File đang còn được ghi phải được chốt hoặc so theo tiền tố đã ghi rõ kích thước và thời điểm; nếu nguồn xoay mất mà chưa so thì ghi "chưa so". Số file và khoảng ngày là kiểm tra riêng, vì hash không biết gì về bản ghi đã rơi trước khi sao.

### 7\. "Không bắn" nói gì

Rev. 3 lưu ý sự kiện có khả năng bất lợi nhiều đến mức phải lọc, độ trung thực không đều, và bất thường có thể lành tính hoặc độc hại. Tác giả suy ra: "không cảnh báo" chỉ mô tả điều detector đã đánh giá trên dữ liệu nó nhận, dưới cấu hình hiện có, không chứng minh là không có mối đe dọa. Trước khi đọc sự im lặng đó, kiểm ba thứ: log nguồn có tới engine không, rule có đọc đúng trường không, rule có được đánh giá trong khoảng thời gian đó không.

Chiều ngược lại, như Minh lo: sự việc xấu hiếm và detector hay nhầm thì phần lớn cảnh báo có thể là báo nhầm.

### Quay lại bàn họp

Ticket "đang điều tra" vì mới có indicator (mục 2). Con số Minh đếm lại là p của mục 3, cắt trước sự kiện đang xét. Phép so trên bảng là điều kiện đảo thứ tự ở mục 4. S3 chưa nối được là mục 5, manifest và câu "chưa so" là mục 6, câu hỏi "không bắn" là mục 7.