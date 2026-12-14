---
title: "Chương 3: Đường đi của một gói tin"
datePublished: 2026-12-14T09:22:30.666Z
cuid: cmxn2driu000002nt87x44zle
slug: ai-for-cybersecurity-son-45ch-v4-ch003
tags: ai, machine-learning, cybersecurity

---

## Đọc theo cột nào

30/4 là ngày nghỉ, nhưng vụ còn mở nên anh Tuấn xin mỗi mảng một người trực. 8:50, Huy chuyển vào kênh điều tra ảnh dashboard mà analyst ca đêm chụp, ghép các dòng ngày 22/4, kèm một câu: *Ảnh này sắp theo ingest time, đừng ai đọc thứ tự từ đây. Nhìn nó thì tưởng S3 trước S2.*

Minh trả lời trước cả tôi: *Vâng anh. Theo event time thì S2 09:01:00, S3 09:02:00. S2 đến pipeline 09:03:00, S3 đến 09:02:05.*

Huy thả một dấu tích. Tôi không phải thêm gì và đi pha trà.

Khi tôi quay lại, cả nhóm đã vào phòng. Có thêm Linh, AI research engineer phụ trách đánh giá và thống kê; Tuấn mời cô tham gia từ hôm nay để xem dữ liệu nào đủ tốt cho những mô hình về sau. Cô ngồi cuối bàn, mở sổ, chưa nói gì.

“Thứ tự theo event time,” tôi nói, “chỉ đáng tin bằng cái đồng hồ đã viết ra nó. Nam?”

Nam đã làm từ tối qua. Anh chiếu nhật ký đồng bộ giờ của resolver: trong khoảng 8:30 đến 9:30 ngày 22, độ lệch so với máy chủ thời gian quanh âm 0,4 giây. Máy xác thực và gateway cũng đồng bộ, lệch dưới một giây. Rồi anh chiếu tiếp nhật ký forwarder: mất kết nối tới collector lúc 09:00:31, nối lại lúc 09:02:58, sau đó đẩy hết hàng đợi trên đĩa.

Minh cộng nhẩm. “Vậy bản ghi 09:01:00 nằm chờ tới gần 09:03.”

“Và đến nơi lúc 09:03:00,” Nam nói. “Một trăm hai mươi giây của cậu là thời gian đứng xếp hàng. Còn S3 vẫn vào lúc 09:02:05 vì log gateway đi đường khác, không qua forwarder của resolver.”

Câu hỏi treo từ hai hôm trước khép lại được một nửa. Đồng hồ resolver không phải thủ phạm; độ trễ khớp với một đoạn forwarder đứt kết nối. Vì thế DNS thật sự đi trước lời gọi export khoảng sáu mươi giây; sai số là gộp từ hai đồng hồ, resolver và gateway, mỗi bên lệch dưới một giây. H2, giả thuyết lỗi dữ liệu, yếu đi ở phần thời gian. Phần ánh xạ máy với người thì chưa ai kiểm.

Phương gạch một đường lên bảng. “Đi trước sáu mươi giây vẫn chưa phải là gây ra.”

“Đúng. Gần nhau về giờ chỉ cho một cạnh ứng viên,” tôi viết **cạnh ứng viên ≠ cạnh định danh**. “Muốn nối hai bản ghi, cần một khóa chung có nguồn.”

## Đi theo một gói tin từ WS-0417

Minh nhìn sơ đồ mạng treo tường. “Em muốn hiểu một thứ cho tử tế. Máy `WS-0417` tra một cái tên rồi nói chuyện với gateway thì thật ra có những gì đi ra khỏi nó, và ai ghi lại cái gì?”

“Tốt. Ta đi theo nó.” Tôi vẽ từng chặng, và ở mỗi chặng hỏi Nam một câu: ai đứng đây, và người đó viết gì xuống?

**Chặng một, hỏi tên.** Chương trình trên máy không tự đi hỏi khắp Internet. Nó đưa câu hỏi cho stub resolver của hệ điều hành, phần này chuyển tới resolver đệ quy của công ty, ở đây là R7. Nếu R7 còn câu trả lời trong cache và chưa hết TTL (thời gian sống của bản ghi), nó trả luôn; nếu không, nó đi hỏi lần lượt các máy chủ có thẩm quyền. Cache cũng có ngay trên máy trạm. Vì vậy một cảm biến không thấy truy vấn chỉ có nghĩa là truy vấn không đi qua nó trong khoảng đã xem.

“R7 ghi gì về S2?” tôi hỏi.

“Tên được hỏi, loại bản ghi A, máy hỏi, câu trả lời `192.0.2.77`,” Nam đọc. “Không ghi tiến trình nào trên máy đã hỏi.”

Khi chép hồ sơ này ra, tôi đã thay mọi tên miền và địa chỉ của vụ bằng giá trị giữ chỗ dành riêng cho tài liệu: các dải `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` và đuôi tên `.invalid`. Tên thật mà R7 ghi lại trả về một địa chỉ thật; còn một tên đuôi `.invalid` thì ngoài đời được phép coi là luôn nhận câu trả lời NXDOMAIN, nên đừng ai đem tên trong sách đi tra.

**Chặng hai, mở kết nối.** Có địa chỉ rồi, máy bắt tay ba bước với đích: gửi SYN, nhận SYN-ACK, gửi ACK. Sau đó TCP chuyển một dòng byte có thứ tự, chia thành nhiều đoạn, truyền lại đoạn nào rơi. Bộ xuất flow của mạng văn phòng, loại không lấy mẫu, ghi một kết nối từ `198.51.100.23` tới `192.0.2.77`, cổng 443, bắt đầu 09:01:00, kéo hơn hai giây. Bản ghi chi tiết của bộ này chỉ được giữ bảy ngày; dòng này còn vì chiều 28, lúc mở vụ, Nam đã đặt lệnh giữ lại mọi flow có địa chỉ nguồn `198.51.100.23` từ 8:30 tới 9:30 ngày 22.

Minh chỉ vào dòng đó. “Vậy đây là kết nối tới cái tên kia.”

“Là kết nối tới địa chỉ mà cái tên đã trả về, ngay sau đó,” tôi sửa. “Flow không ghi tên. Nối được bằng địa chỉ trả lời cộng giờ thì mạnh hơn chỉ giờ, nhưng nhiều tên có thể cùng trỏ một địa chỉ.”

Huy gật. “Analyst ca đêm mà thấy flow thiếu `qname` là ghi ngay *mất DNS*. Tôi gặp kiểu phiếu đó mỗi tuần.”

Nam mở hợp đồng xuất của bộ flow: địa chỉ, cổng, giao thức, số gói, số byte, cờ TCP, thời điểm đầu và cuối. “Không có trường nào cho tên. Không phải mất, là chưa bao giờ có.”

**Chặng ba, ra khỏi công ty.** Gateway API nằm phía ngoài. Trước khi tới đó, gói tin qua thiết bị NAT, nơi nhiều địa chỉ bên trong đi chung một địa chỉ ngoài. Thiết bị đổi cả địa chỉ nguồn lẫn cổng nguồn để còn biết trả lời về cho ai.

Đây là câu hỏi Minh đã gửi đi từ chiều 28. Nam trả nó: bảng tài sản và cấu hình NAT ghi `203.0.113.40` là địa chỉ ra của mạng văn phòng. Bảng cấp phát địa chỉ ngày 22 ghi `198.51.100.23` đúng là `WS-0417`.

Phương ngẩng lên. “Vậy export đi từ trong nhà.”

“Đi qua cổng của nhà,” tôi nói. “Ai trong nhà?”

Nam kéo nhật ký NAT. Nó được giữ mười bốn ngày, nên ngày 22 vẫn còn. Trong khoảng 09:01:45 đến 09:02:05, có hai máy trong mở kết nối tới gateway cổng 443: `198.51.100.23` lúc 09:01:49 và `198.51.100.31` lúc 09:01:58.

“Cổng nguồn?” Huy hỏi ngay.

“NAT có. Gateway không ghi.”

Huy ngả ra ghế. Gateway chỉ biết `203.0.113.40`; không có cổng nguồn thì không thể ghép dòng S3 vào đúng một trong hai kết nối.

Minh chưa chịu. “Còn bộ flow ở chặng hai thì sao anh? Phản hồi 2,1 MB phải hiện ra ở chiều về của đúng một trong hai kết nối: vài nghìn gói ở một bên, bên kia ít. Đâu cần cổng nguồn.”

Đó là phép phân biệt rẻ nhất trên bàn, và cậu tới trước tôi. Nam tra ngay, đọc kết quả thành hai nửa.

Nửa thứ nhất: không có dòng flow nào của `198.51.100.31` ngày 22. Bản ghi chi tiết đã hết hạn giữ từ hôm 29, và lệnh giữ lại hôm 28 chỉ nhắm địa chỉ của S1.

Nửa thứ hai mới làm cả phòng im. Của `198.51.100.23` chỉ còn chiều đi. Flow là một chiều; dòng chiều về mang địa chỉ nguồn là gateway, nên bộ lọc “nguồn là `.23`” đã bỏ qua nó. Dòng còn lại: từ `.23` tới gateway cổng 443, 09:01:49 đến 09:02:03, 761 gói, 41.322 byte, trong đó 718 gói dài đúng 52 byte.

“Năm mươi hai byte là gói không chở dữ liệu,” Linh nói. “Header IP, TCP và tùy chọn timestamp. Toàn ACK?”

“Phần lớn,” tôi nói. TCP khuyến nghị bên nhận gửi ACK ít nhất sau mỗi hai đoạn đầy. Bảy trăm mười tám ACK, nếu đúng nhịp đó, ứng với cỡ một nghìn bốn trăm đoạn đầy, mỗi đoạn chừng 1.450 byte khi có timestamp, tức cỡ 2 MB đi ngược về `.23`. Nhưng nhịp ACK tùy hệ điều hành và card mạng; có máy gộp nhiều đoạn mới ACK một lần. Con số này chỉ cho bậc độ lớn: `.23` đã nhận dữ liệu cỡ megabyte từ gateway trong mười bốn giây ấy. Nó không đo được 2,1 MB, không biết dữ liệu đó trả cho request nào, và không nói gì về `.31`.

Minh viết kết luận bằng từng chữ: request export nhiều khả năng xuất phát từ mạng văn phòng; ứng viên là hai máy, trong đó có `WS-0417`; flow cho thấy `WS-0417` nhận lượng dữ liệu cùng bậc với phản hồi export, nhưng không có dữ liệu tương ứng của máy kia để so; chưa chọn được. Nam sửa lệnh giữ lại: từ nay lọc theo cả hai chiều, và giữ cả các máy cùng cổng NAT trong cửa sổ điều tra.

Đó là dịch chuyển thật đầu tiên của sáng nay. Kịch bản một người ngoài Internet cầm token gọi thẳng vào gateway yếu hẳn đi. H3 không vì thế mà biến mất: máy trong nhà bị chiếm cũng đi ra bằng đúng cổng này.

Tuấn hỏi từ cửa: “Sao gateway không ghi cổng nguồn?”

“Vì chưa ai cần cho tới hôm nay,” Nam nói. Anh mở một phiếu thay đổi.

**Chặng bốn, nội dung.** Trên kết nối TCP, hai bên bắt tay TLS rồi mới gửi HTTP. Với TLS 1.3, từ sau thông điệp ServerHello phần bắt tay đã được mã hóa, và dữ liệu về sau chỉ hai đầu đọc được, dù độ dài không bị che, trừ khi hai đầu chủ động đệm thêm. Vì thế cảm biến trên đường không thấy `POST /v1/export`; chính gateway, đầu bên kia của TLS, mới ghi được method, đường dẫn và mã 200. Mã 200 nói request đã thành công theo nghĩa của method HTTP; nó không nói bao nhiêu bản ghi khách hàng nằm trong phản hồi, cũng không nói người gọi được phép.

Linh nhìn lại bốn dòng trên bảng. “Bốn chặng, bốn người ghi, bốn bộ trường khác nhau. Nếu sau này học mô hình từ bảng ghép, ô trống do *không có trường* và ô trống do *mất bản ghi* sẽ trông như nhau, trừ khi ta ghi lý do.”

## Con số 67

Minh kéo laptop về phía mình. “Em viết chương trình dựng đúng bốn thứ đó từ một request giả. Không mở socket, không tra DNS.”

Đầu ra gồm header IPv4 và TCP tổng hợp dài 40 byte kèm ghi chú độ dài phần dữ liệu là 67, một bộ năm trường của flow, một câu hỏi DNS và metadata HTTP. Request giả của cậu là ba dòng:

```text
GET /synthetic/report HTTP/1.1      30 byte + CRLF 2
Host: api.example.invalid           25 byte + CRLF 2
(dòng trống)                         0 byte + CRLF 2
```

Linh nheo mắt. “Đếm lại con số 67. Trong code cậu viết `\r\n` thành bốn ký tự chữ, không phải hai byte xuống dòng.” Có ba chỗ xuống dòng, mỗi chỗ dư hai byte; cộng cột bên phải thì request thật dài 61.

Minh im một lúc. “Nó chạy không lỗi.”

“Chạy không lỗi chỉ nói chương trình đã làm đúng thứ cậu viết,” Linh đáp, rồi hỏi tiếp: “Trường Total Length trong header cậu dựng là 40?”

“Vâng. Em dựng header không, không có dữ liệu.”

“Vậy ghi thế. Đừng để người đọc tưởng gói 40 byte chở được 61 byte.”

Cậu sửa chú thích. Cả hai lỗi nằm trong một bài tập dạy học, không chạm tới dữ liệu vụ việc, nhưng tôi thấy cậu mở lại bảng truy vết và đọc từng ô số như thể ai đó cũng sẽ đếm lại.

## Ghi chú kỹ thuật: từ gói tin tới bản ghi

### Lớp bọc và kích thước

Một request HTTPS đi trên Ethernet được bọc từ trong ra ngoài:

```text
+---------------------------------------------------------------+
| Ethernet 14 B | IPv4 20 B | TCP 20 B | bản ghi TLS | FCS 4 B |
|                                      |  header 5 B           |
|                                      |  HTTP đã mã hóa       |
|                                      |  tag xác thực         |
+---------------------------------------------------------------+
```

Kích thước 20 byte là của header IPv4 và TCP không có tùy chọn; kết nối thật thường có thêm tùy chọn TCP như timestamp. Với MTU 1500 byte, phần dữ liệu TCP tối đa mỗi gói là 1500 trừ 40, tức 1460 byte, và ít hơn khi có tùy chọn. Một response 2,1 MB vì thế cần ít nhất khoảng 1.440 đoạn (2,1 × 10^6 / 1460), nhiều hơn khi có tùy chọn TCP và phần bọc của bản ghi TLS.

Các trường header người điều tra hay cần:

| Trường | Ở đâu | Dùng để |
|---|---|---|
| Địa chỉ nguồn, đích | IP | Chuyển datagram giữa hai máy |
| TTL | IP | Số chặng còn được đi; lộ phần nào khoảng cách |
| Total Length | IP | Kích thước cả datagram |
| Cổng nguồn, đích | TCP | Phân biệt kết nối và dịch vụ |
| Sequence, acknowledgment | TCP | Giữ thứ tự, phát hiện phải truyền lại |
| Cờ SYN, ACK, FIN, RST | TCP | Mở, xác nhận, đóng, ngắt kết nối |

Chuỗi 40 byte mà chương trình của Minh in ra đọc được theo đúng bảng này: `45 00 00 28` là IPv4 với header 20 byte và Total Length 40; `40 06` là TTL 64, giao thức 6 (TCP); `c0 00 02 0a` và `c6 33 64 14` là `192.0.2.10` và `198.51.100.20`; `c9 3a 01 bb` là cổng 51514 tới 443; byte cờ `18` là PSH cùng ACK. Đây là các trường tổng hợp, không nhất quán như gói thật, chẳng hạn cờ ACK bật mà số acknowledgment bằng 0.

IP chỉ lo chuyển datagram theo địa chỉ; thứ tự và truyền lại là việc của TCP. Kết nối đóng bình thường bằng FIN ở mỗi chiều, còn RST ngắt ngay. Một đoạn không tương ứng với một message HTTP, và số gói quan sát được gồm cả gói truyền lại.

HTTP/3 đi trên QUIC, chạy trên UDP, nên không có bắt tay TCP ở trên; khi đọc flow phải biết mình đang xem giao thức nào.

### Đường phân giải tên

```text
ứng dụng -> stub resolver -> resolver đệ quy (R7) -> root -> TLD -> máy chủ thẩm quyền
              [cache]             [cache]
```

Một message DNS gồm Header, Question, Answer, Authority và Additional; Question mang QNAME, QTYPE, QCLASS. Không phần nào tự mang tên người dùng hay tiến trình. Log ở R7 thấy câu hỏi của máy trạm; log ở máy chủ thẩm quyền chỉ thấy R7. Trình duyệt hay ứng dụng dùng DNS qua HTTPS có thể không đi qua R7 chút nào.

### NAT và DHCP

NAPT, tức NAT kèm đổi cổng, ánh xạ (địa chỉ trong, cổng trong) thành (địa chỉ ngoài, cổng ngoài). Muốn quy một kết nối ở phía ngoài về máy trong cần: địa chỉ ngoài, **cổng ngoài**, đích, và thời điểm, tra trong nhật ký NAT; rồi dùng bảng cấp phát DHCP để đổi địa chỉ trong thành máy tại đúng thời điểm đó. Thiếu cổng ngoài thì chỉ thu được tập ứng viên, như hai máy sáng nay. Địa chỉ DHCP được cấp theo hạn thuê có thời hạn, và có thể được cấp lại cho máy khác sau đó. Vì vậy bảng cấp phát phải tra đúng thời điểm, không tra theo ngày hôm nay.

### Flow: gom gói thành dòng

Theo IPFIX, flow là tập gói đi qua một điểm quan sát trong một khoảng thời gian và có chung một số thuộc tính; bộ năm địa chỉ nguồn, địa chỉ đích, cổng nguồn, cổng đích, giao thức là khóa hay gặp. Flow thường một chiều, nên một cuộc trao đổi sinh ít nhất hai dòng.

Bộ xuất quyết định khi nào một dòng kết thúc. NetFlow v9 mô tả bốn trường hợp: thấy FIN hoặc RST; im quá một khoảng (inactive timeout); flow dài được xuất định kỳ (active timeout); hoặc bộ xuất cạn tài nguyên. Cùng một lưu lượng, cấu hình khác cho ra số dòng khác.

Trong giờ nghỉ trưa, Minh tự kiểm điều này bằng một bài tập trên gói tổng hợp, không dùng dữ liệu vụ việc nào. Mười hai gói giả: bắt tay, request, response, nghỉ gần 40 giây, rồi một trao đổi nữa và đóng. Inactive timeout 15 giây cho bốn flow, mỗi chiều hai dòng; timeout 60 giây cho hai flow: chiều đi 7 gói, 970 byte, chiều về 5 gói, 3.419 byte.

Ở đường truyền lớn, bộ xuất hay chỉ lấy mẫu 1 trên N gói, rồi nhân kết quả với N. Cũng trưa đó, Minh thử N bằng 4 và đổi vị trí bắt đầu. Cả bốn lần đều ước lượng đúng 12 gói, nhưng số byte ước lượng nhảy từ 624 tới 7.468, trong khi giá trị thật là 4.389. Mười hai gói là quá ít để ước lượng; với hàng triệu gói sai số tương đối nhỏ đi, nhưng một kết nối ngắn vẫn có thể lọt hoàn toàn khỏi mẫu. Vắng flow dưới sampling không phải vắng kết nối. Bộ xuất ở văn phòng Asterion không lấy mẫu, nên 761 gói của `.23` sáng nay là số đếm đủ; còn việc vắng flow của `.31` có lý do khác hẳn: hết hạn giữ.

`duration = t_end − t_start` là phép trừ đúng theo đồng hồ của bộ xuất; nó không phải thời gian của một tác vụ nghiệp vụ, và byte đếm ở lớp IP không phải kích thước file được export.

### TLS 1.3 còn để lộ gì

Người quan sát trên đường vẫn thấy địa chỉ, cổng, thời điểm, số gói, độ dài (trừ phần hai đầu chủ động đệm). Tên máy chủ được client gửi trong phần mở rộng SNI của ClientHello; với TLS 1.3 thông thường phần này vẫn đọc được trên đường, trừ khi hai đầu dùng Encrypted Client Hello (ECH), cơ chế mã hóa ClientHello bằng khóa công khai của máy chủ. Chứng chỉ máy chủ trong TLS 1.3 nằm sau ServerHello nên đã mã hóa. Method, đường dẫn, header và thân HTTP chỉ đọc được ở hai đầu hoặc ở proxy được cấu hình giải mã.

### HTTP: request, response và mã 200

Một message HTTP/1.1 gồm dòng đầu, các dòng trường header, một dòng trống, rồi thân (nếu có); mỗi dòng kết thúc bằng CRLF, tức hai byte `0d 0a`. Dòng đầu của request là method, khoảng trắng, đích, khoảng trắng, phiên bản; client HTTP/1.1 phải gửi trường `Host`. Dòng đầu của response là phiên bản, mã trạng thái, và một cụm chữ mô tả tùy chọn. Request giả của Minh vì vậy dài 30 + 2 + 25 + 2 + 2 = 61 byte; dòng trống cuối cùng là thứ báo hết phần header.

```text
POST /v1/export HTTP/1.1          <- dòng request (minh họa, không phải log vụ việc)
Host: api.example.invalid
Authorization: Bearer <token>     <- quyền nằm ở đây, không nằm ở mã trạng thái
                                  <- dòng trống
HTTP/1.1 200 OK                   <- dòng trạng thái của response
Content-Type: application/json
                                  <- dòng trống, rồi thân 2,1 MB
```

Mã 200 là kết luận của máy chủ về request theo nghĩa của method; quyết định có cho phép hay không đã xảy ra trước đó, ở bước kiểm token và policy. Một request do policy cấu hình quá rộng cho qua, hay được máy cho phép mà trái quy định công ty, vẫn nhận 200 như thường. Trên đường truyền, toàn bộ khối trên nằm trong bản ghi TLS; gateway, đầu cuối của TLS, mới ghi được dòng request và mã trạng thái.

### Mỗi phép quan sát được gì

| Quan sát | Có thể ghi | Không tự cho biết |
|---|---|---|
| Bắt gói | header, cờ, độ dài, thời điểm; nội dung nếu được phép lưu | người, tiến trình, gói đi đường khác |
| Flow | khóa, thời gian, số gói và byte | tên miền, URI, ranh giới message |
| DNS | tên, câu trả lời, mã kết quả, máy hỏi | tiến trình, ý đồ, phần được trả từ cache máy trạm |
| Gateway, proxy | method, đường dẫn, mã trạng thái | kết quả nghiệp vụ, ai cầm token |
| NAT | ánh xạ địa chỉ và cổng theo thời gian | tiến trình nào trên máy trong |

Telemetry luôn đánh đổi giữa chất lượng, số lượng, độ kịp thời, dung lượng và quyền riêng tư. Giữ toàn bộ gói tin vừa đắt vừa đụng tới nội dung của người dùng; chúng tôi chỉ cân nhắc việc đó cho một trường hợp được duyệt, có hạn giữ và danh sách người xem.

## Bảng cuối ngày

Buổi chiều, Huy quay lại đoạn còn hở của D2. Bộ đếm của engine không lưu tới ngày 22, chỉ còn tổng theo giờ, và tổng theo giờ không chỉ ra được một bản ghi. Anh ghi: *không xác minh được nữa*, rồi mở phiếu để từ nay ghi số đếm theo phút.

Minh viết lại bảng trạng thái:

| Câu hỏi | Sáng nay biết thêm | Còn thiếu |
|---|---|---|
| 120 giây là gì | Forwarder đứt kết nối; đồng hồ resolver lệch dưới 1 giây | Vì sao forwarder đứt |
| `203.0.113.40` | Cổng NAT của văn phòng | Máy nào gửi S3: hai ứng viên |
| Flow tới gateway | `.23` nhận dữ liệu cỡ megabyte 09:01:49–09:02:03 (chỉ còn chiều đi) | Flow của `.31` đã hết hạn giữ; không so được |
| Ánh xạ máy | `198.51.100.23` là `WS-0417` ngày 22 | Người ngồi sau máy lúc đó không thuộc phạm vi câu hỏi này |
| S2 | Trả về `192.0.2.77`, có kết nối 443 ngay sau | Tiến trình nào tra và nối |
| S2 tới engine | Không còn bộ đếm đủ mịn | Không xác minh được |
| `tok-4471` | Vẫn treo | Chủ, giờ cấp, hạn: chờ đội gateway |
| Lịch thay đổi 9/4 và 22/4 | Chưa có gì mới | Phương chờ người giữ lịch trả lời |
| Tên miền của S2 trong danh sách theo dõi | Từ lúc Huy thêm tối 29/4 chưa trúng lượt nào | Phương chờ nguồn tin |

Phương thêm một dòng dưới bảng: quyền xem nhật ký NAT chỉ cấp cho hai người trong vụ này, vì nó cho thấy máy nào nói chuyện với ai.

Minh đề xuất thêm vào bản nháp AEGIS V0 các trường `capture_point` (quan sát ở đâu), `field_presence` (nguồn có nhiệm vụ ghi trường đó không), sampling, độ tin cậy thời gian và khóa dùng để nối. Cậu cũng đổi cách ghi ô trống: `not-recorded` khi nguồn không xuất trường, `dropped` khi có bằng chứng một bước đã bỏ, `redacted` khi bị che, còn *chưa rõ* khi chưa phân biệt được.

Đến 16:10, đội gateway nhắn: trong nửa tiếng nữa sẽ gửi nhật ký cấp token. Huy đóng dashboard. “Ai sở hữu token,” anh nói, không ra câu hỏi.

Anh Tuấn thì nhắn đúng điều tôi đoán trước: *Năm rưỡi tôi họp ban giám đốc. Trước đó tôi cần một bức tranh một trang: ai đã làm gì. Gộp được thì gộp.*

Tôi kẻ trên trang giấy trắng hai cột, *đã biết* và *chưa biết*, rồi ghi dòng đầu tiên vào cột thứ hai: *ai*.
