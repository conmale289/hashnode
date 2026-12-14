---
title: "Chương 7: Từ packet đến flow"
datePublished: 2026-12-14T09:22:57.760Z
cuid: cmxn2ecfm000007ju2zbt79hu
slug: ai-for-cybersecurity-son-45ch-v4-ch007
tags: ai, machine-learning, cybersecurity

---

Chiều 4/5, sau bữa trưa. Minh đưa lên màn hình sáu dòng packet: thời điểm, địa chỉ, cổng, cờ TCP, độ dài và vài byte dữ liệu. Ô bên cạnh, dành cho bảng flow, còn trống.

“Em định gom để baseline chạy nổi,” Minh nói. “Trong sáu dòng này, em thấy từng nhịp cách nhau và hai payload giống hệt nhau. Gom xong rồi thì analyst nhìn dòng flow còn biết được gì?”

Nam đã khoanh con số dung lượng trên bảng trắng; Huy nhìn vào cột `PA`; Phương kéo cửa sổ provenance xuống cuối, nơi bản nháp AEGIS từ sáng vẫn ghi `source_ref`, `event_time_utc` và `ordering_status`.

“Câu hỏi không phải flow tốt hơn packet hay không,” tôi nói. “Câu hỏi là flow đủ cho câu hỏi nào, và đã bỏ gì để trả lời những câu hỏi khác.”

Sáu packet ấy Minh khai báo ngay trong script của cậu: không pcap, không giao diện capture, không kết nối mạng. Flow thật của văn phòng thì cả phòng đã thấy hôm 30/4: của `198.51.100.23` chỉ còn chiều đi, của `198.51.100.31` đã hết hạn giữ, và chưa ai mở cấu hình exporter.

Nam xoay màn hình về phía mình. “Gom được thì ta giảm số dòng phải giữ và đẩy ít dữ liệu hơn qua bước feature. Nhưng exporter bỏ một field là analyst tưởng không có hiện tượng. Mà gom thì giảm bao nhiêu, mất bao nhiêu, tôi chưa đo.”

“Em muốn kiểm phép gom và sổ ghi mất mát (loss ledger), không mô phỏng exporter, tức thiết bị hay phần mềm xuất bản ghi flow,” Minh nói.

“Trước khi chạy, cậu đoán record sẽ *không* trả lời được câu gì?” tôi hỏi.

Minh nghĩ một lúc, rồi viết lên góc bảng: *không nói được p003 với p004 là một hay hai thứ*. Viết xong cậu mới bấm chạy.

Sáu packet ra hai flow, tổng số packet của các flow vẫn là sáu. Record TCP có năm packet, 560 byte, bắt đầu ở 1.000.000 µs và kết thúc ở 1.000.600 µs; record UDP có một packet, 82 byte. Ở phần trường được giữ, `tcp_flags_seen` là `PA`, `S`, `SA`.

Huy chỉ vào cột ấy. “Người trực lúc ba giờ sáng không mở script của cậu. Để trần thế này, họ đọc ba giá trị thành trình tự bắt tay. Giải nghĩa ngay cạnh cột đi.”

`P` là PSH (đề nghị chuyển dữ liệu lên ứng dụng ngay), `A` là ACK (xác nhận đã nhận); `PA` nghĩa là hai cờ cùng xuất hiện trên ít nhất một packet được gom. `S` và `SA` là SYN, và SYN cùng ACK. Aggregate chỉ giữ *tập* cờ đã thấy, nên nó không cho biết packet nào mang cờ nào, theo thứ tự nào, hay bắt tay có hoàn tất đúng quy trình không. Minh thêm một dòng chú thích cạnh cột, đúng như Huy đòi.

Huy chỉ tiếp vào hai payload giống nhau của p003 và p004 trong input. “Cậu đừng gọi cái này là retransmission, tức gói truyền lại.”

Minh sửa ô trong bảng thành *hai marker giống nhau, identity chưa xác định*. Record TCP không giữ payload, nên hai packet ấy không phân biệt được. Lời đoán trên góc bảng đúng, nhưng Minh tự ghi thêm: đúng vì script được viết như vậy, không phải vì lần chạy phát hiện ra gì.

## Sổ mất mát cũng phải được kiểm

Minh đọc lại loss ledger trong output, rồi dừng.

“Sổ này thiếu một dòng,” cậu nói. “Nó chỉ ghi ‘mất timestamp từng packet’ khi trong một flow có hai packet trùng mốc thời gian. Fixture không có cặp nào trùng, nên sổ bỏ sót đúng mất mát hiển nhiên nhất. Năm packet có năm mốc, record chỉ còn mốc đầu và mốc cuối.”

“Danh sách trường bị loại thì vẫn có nó,” Phương nói, chỉ vào phần dưới output.

“Thì hai danh sách đang nói hai điều khác nhau về cùng một lần chạy.”

Nam hỏi thêm một câu, giọng của người đã từng phải đối soát hóa đơn băng thông: “560 là byte gì?”

Minh mở lại code. Script cộng `frame_len`, độ dài cả khung lớp 2, tính luôn header Ethernet. Trong IPFIX, chuẩn của IETF để xuất bản ghi flow, bộ đếm `octetDeltaCount` đếm octet của IP header cộng IP payload, không có header lớp 2. Cùng một luồng, hai cách đếm cho hai con số khác nhau; ai lấy 560 so với một bộ đếm IPFIX sẽ thấy chênh mà không hiểu vì sao.

Minh không sửa file cũ. Cậu chép sang một bản mới, sửa điều kiện để ledger ghi mất timestamp từng packet cho mọi flow có hơn một packet, đổi tên trường thành `frame_byte_count` kèm một dòng ghi đơn vị, và thay dòng in “ASSERT … retransmission … =TRUE” (in ra mà không có phép kiểm nào phía sau) bằng hai phép kiểm thật: không giá trị payload nào xuất hiện trong flow record, và ledger của flow TCP có dòng mất timestamp từng packet. Câu về p003, p004 cậu hạ thành một dòng NOTE.

Chạy lại: hai phép kiểm qua, ledger của flow TCP giờ có dòng `per_packet_timestamp`, các con số khác giữ nguyên. Chạy lần nữa, output trùng từng byte.

“Một bảng kê mất mát cũng là code,” tôi nói. “Nó sai được như mọi đoạn code khác.”

## Một flow không phải là một phiên hoàn chỉnh

Packet là quan sát rời rạc tại một điểm. Flow là thứ được tạo ra khi các packet có thuộc tính chung được gom lại trong một khoảng thời gian. IPFIX gọi nơi quan sát là Observation Point, gọi các trường dùng để gom là Flow Key, và tách Metering Process (nhận quan sát, cập nhật record, quyết định khi nào record hết hạn) khỏi quá trình export.

Huy chống tay lên bàn. “Nếu flow chỉ là bản tóm tắt, sao dùng nó để tìm burst, mấy đợt lưu lượng dồn dập?”

“Để tìm *một số* loại burst,” tôi đáp. “Tổng byte, tổng packet và độ dài hoạt động giữ được khối lượng và khung thời gian đầu cuối. Hình dạng burst, khoảng cách giữa các packet, thứ tự cờ thì có thể mất.”

Đó là nén có mất mát. Ta ánh xạ một chuỗi packet $P=(p_1,\ldots,p_n)$ vào record $F=g(P)$. Nếu $g$ chỉ giữ key, số packet, tổng byte, mốc đầu/cuối và vài tập thuộc tính, nhiều chuỗi khác nhau cho cùng một $F$. Ví dụ ngay trên bàn: dời p004 từ 1.000.500 sang 1.000.450 µs, hoặc thay p004 bằng một packet khác nội dung nhưng cùng độ dài và cờ, record TCP không đổi một ký tự. Khi có $P\ne P'$ mà $g(P)=g(P')$, không thuật toán nào nhìn riêng $F$ mà khôi phục chắc được thứ tự, payload hay nguyên nhân khác nhau giữa hai chuỗi.

## Deep dive: aggregation giữ và bỏ điều gì?

### Khóa, chiều và biên thời gian

Flow key quen thuộc nhất là 5-tuple: protocol, địa chỉ nguồn và đích, cổng nguồn và đích. RFC 7011 nói rõ 5-tuple gom các packet của *một chiều* trên một socket. Profile (bộ cấu hình của exporter) khác có thể thêm interface, VLAN, tenant. NetFlow v9 định nghĩa flow là chuỗi packet một chiều; script của Minh gộp hai chiều vào chung một bộ đếm là lựa chọn của script, và với cách ấy bất đối xứng gửi/nhận bị mất. Gộp hai chiều không bắt buộc phải mất như thế: IPFIX có Biflow, một record giữ bộ đếm chiều đi bằng phần tử thường và chiều về bằng phần tử “đảo chiều” riêng. NAT, đóng gói lồng (tunnel) và vị trí quan sát có thể khiến cùng một hoạt động hiện thành nhiều key.

Bên trong exporter, việc gom là một bảng tra theo key, thường gọi là flow cache. Minh chép lên bảng bản rút gọn:

```text
với mỗi packet p đến lúc t:
  với mỗi record r trong cache:
    nếu t - r.last >= idle:          export(r, "idle")
    không thì nếu t - r.first >= active:  export(r, "active")
  r = cache[key(p)]        # chưa có thì tạo mới, r.first = t
  r.last = t;  r.packets += 1;  r.bytes += p.len;  r.flags |= p.flags
  nếu p mang FIN hoặc RST:           export(r, "end")
# export: gửi record đi rồi xóa khỏi cache
```

Bản này chỉ xét hết hạn khi có packet tới; exporter thật còn hết hạn theo đồng hồ và không quét cả cache cho từng packet. NetFlow v9 nêu các dịp xuất record: thấy kết thúc TCP (FIN, RST), flow im quá một khoảng, flow kéo dài được báo cáo đều đặn, hoặc exporter bị ép vì thiếu bộ nhớ hay bộ đếm sắp tràn. Active timeout phục vụ dịp thứ ba: không có nó, một kết nối kéo dài hàng giờ chỉ hiện ra khi đã xong. IPFIX có phần tử riêng cho hai khoảng timeout và cho lý do kết thúc flow (`flowEndReason`); định nghĩa phần tử không ấn định con số timeout cho ai.

Inactive timeout thì Minh đã tự thử trưa 30/4: khoảng nghỉ gần 40 giây, timeout 15 giây cho mỗi chiều hai dòng, 60 giây cho mỗi chiều một dòng. Phần cậu chưa thử là active timeout trên một luồng không nghỉ. Một record bị chia không có nghĩa là có phiên ứng dụng mới; ngược lại, key quá rộng có thể nhập những hoạt động không nên gộp.

Vì thế `first_ts` và `last_ts` không nên đọc như hai mốc tuyệt đối khi chưa biết nghĩa: thời điểm quan sát packet đầu/cuối, thời điểm exporter gán, hay đã làm tròn. Thời điểm export, lúc collector nhận và lúc kho trung tâm ingest lại là những mốc khác nữa, đúng chuyện sáng nay đã đặt tên.

### Template, và câu hỏi đang treo về bản ghi của .23

Data record không tự mô tả cấu trúc của nó. Cả NetFlow v9 lẫn IPFIX gửi riêng một template: mã template, rồi danh sách trường theo thứ tự, mỗi trường một mã và một độ dài. NetFlow v9 nhờ vậy cho exporter chọn tập trường cần xuất. IPFIX đặt cho mỗi trường một Information Element có tên, kiểu và nghĩa riêng. Với giá trị lấy từ packet mà có thể đổi trong cùng flow, mặc định export giá trị của packet đầu tiên, trừ khi định nghĩa phần tử nói khác; bộ đếm thì cộng dồn. Một cột tên `tcp_flags` hay `timestamp` chưa nói đủ.

Để khỏi nói suông, Minh tự dựng một template tổng hợp mã 256 và một data record, viết bằng hex:

```text
template 256: (8,4) (12,4) (11,2) (2,4) (1,4) (136,1)     # (mã phần tử, số byte)
data:         c000020a c0000214 01bb 0000001e 00000bb8 02
giải mã:      8   sourceIPv4Address         192.0.2.10
              12  destinationIPv4Address    192.0.2.20
              11  destinationTransportPort  443
              2   packetDeltaCount          30
              1   octetDeltaCount           3000
              136 flowEndReason             2 (active timeout)
```

Cậu cho collector giả cầm một template bị đảo chỗ hai bộ đếm rồi đọc lại đúng những byte ấy: ra 30 byte và 3.000 packet, không một lỗi nào được báo.

Template vắng thì không giải mã được; template sai thì có thể ra giá trị sai nghĩa. IPFIX còn có Options Template cho dữ liệu *về* bộ đo và bộ xuất, và header mỗi message mang Sequence Number đếm data record, để collector phát hiện record đã mất trên đường. IPFIX chuẩn hóa cách mô tả phần tử nhưng không buộc mọi Metering Process chọn cùng key hay cùng tập phần tử; pipeline nào parse thành cột `bytes` rồi bỏ mã phần tử và template thì không ai kiểm lại được nữa.

Huy nghe đến đó thì cắt ngang. “Vậy bản ghi .23 mình đang giữ. 761 gói, 41.322 byte. Trường nào trong đó cho biết nó có lấy mẫu hay không?”

Nam lắc đầu chậm. “Ghi chép vận hành nói bộ xuất văn phòng không lấy mẫu. Đó là lời của tài liệu bàn giao. Hôm 28 tôi giữ lại theo bộ lọc nguồn `.23` và xuất ra các cột mình cần; template và options record (bản ghi kèm mô tả cấu hình, chẳng hạn cách lấy mẫu) đi kèm có được giữ không thì tôi chưa mở.”

Câu đó làm tôi phải nhận một điều. Trưa 30/4 chính tôi đã nói 761 gói là số đếm đủ vì bộ xuất không lấy mẫu, và căn cứ duy nhất là tài liệu bàn giao ấy. Tôi sửa ghi chú của mình trên bảng: *không lấy mẫu: theo tài liệu bàn giao, chưa xác minh bằng template hay options record*.

“Còn 718 gói dài đúng 52 byte,” Huy hỏi tiếp, “thì lấy từ đâu? Flow chỉ có tổng.”

“Không phải từ bộ đếm của record,” Nam nói. “Giao diện collector gắn thêm cho mỗi record một cột phân bố độ dài gói, dạng độ dài và số gói. Ô của record ấy có `52: 718` cạnh vài độ dài khác, và tôi xuất cả cột đó. Exporter gửi nó bằng một phần tử riêng hay collector tự tính từ nguồn nào, tôi chưa tra.”

“Và 41.322 byte là octet IP hay byte khung?” Minh hỏi, vẫn còn nóng chuyện 560. Rồi cậu tự tính trên lề bảng. Gói 52 byte mà là độ dài khung Ethernet thì sau 14 byte header khung, gói IP chỉ còn 38 byte, nhỏ hơn 20 byte header IPv4 cộng 20 byte header TCP tối thiểu. Còn tính ở lớp IP thì 20 cộng 20, cộng 12 byte cho tùy chọn timestamp kèm hai byte đệm NOP đứng trước, ra đúng 52: chính điều Linh nói hôm 30/4. Cậu thử tiếp với bộ đếm byte: nếu 41.322 là byte khung, riêng 718 gói ấy đã chiếm $718 \times 66 = 47.388$ byte, vượt cả tổng. Tính ở lớp IP thì $718 \times 52 = 37.336$, còn 3.986 byte cho 43 gói kia, trung bình chừng 93 byte một gói, không có gì vô lý.

“Vậy cả cột độ dài lẫn bộ đếm byte đều nghiêng mạnh về đếm từ header IP trở đi,” Nam nói. “Với điều kiện điểm quan sát là Ethernet, và cột độ dài với bộ đếm mô tả cùng 761 gói. Hai điều kiện đó phải chờ template mới xác nhận được.”

### Lấy mẫu và cắt gói

Lấy mẫu (sampling) là chọn một tập con từ luồng packet quan sát được. Thành phần làm việc chọn gọi là selector. Packet được chọn không tự mang dấu hiệu rằng nó được chọn; muốn diễn giải bộ đếm cần biết thuật toán chọn, khoảng hay xác suất, quần thể, và selector đứng ở đâu. Mục đích của tập mẫu là ước lượng tính chất của phần không được chọn: nó không cho biết chắc từng packet bị bỏ là gì, chỉ cho ước lượng thống kê khi biết cách chọn. Hôm 30/4 Minh đã thấy nhân một mẫu 1 trên 4 lên cho ra số byte nhảy từ vài trăm tới vài nghìn. Chiều nay điều cần thêm là chỗ đứng của selector: chọn trước metering thì flow là bản tóm tắt của mẫu; tạo flow xong mới chọn record để export thì nghĩa lại khác.

PSAMP, bộ chuẩn của IETF cho việc chọn và báo cáo packet, liên quan nhưng không đồng nghĩa với flow export. Report của nó có thể chỉ giữ một đoạn packet, chẳng hạn header, và đi kèm report interpretation để người nhận hiểu cách chọn. Cột `coverage_state` Minh viết sáng nay đã tách *bị lấy mẫu*, *không thu*, *bị che*, *parse hỏng* và *chưa biết*; với flow và packet report còn phải thêm *bị cắt*. Không trạng thái nào nên thành một ô null.

### Số học của một fixture nhỏ

Để khỏi tranh luận bằng cảm giác, tôi chép fixture lên bảng:

| Packet | Protocol | Hướng | Thời điểm (µs) | Dài khung (byte) | Thuộc tính |
|---|---|---|---:|---:|---|
| p001 | TCP | client → server | 1.000.000 | 74 | SYN |
| p002 | TCP | server → client | 1.000.200 | 74 | SYN-ACK |
| p003 | TCP | client → server | 1.000.400 | 146 | payload A |
| p004 | TCP | client → server | 1.000.500 | 146 | payload A |
| p005 | TCP | server → client | 1.000.600 | 120 | response |
| p006 | UDP | client → DNS | 2.000.000 | 82 | query |

Khóa đã chuẩn hóa (canonical: xếp hai đầu theo một thứ tự cố định để hai chiều ra cùng một key) gom p001–p005 thành một flow TCP và p006 thành một flow UDP. Phép cộng: $74+74+146+146+120=560$ byte khung; thời lượng $1.000.600-1.000.000=600$ µs. Record TCP làm mất thứ tự p001…p005, mốc và khoảng cách của từng packet, nội dung payload, và do đó không cho biết hai payload A là truyền lại hay hai yêu cầu giống nhau. Số sequence và trạng thái cửa sổ TCP thì fixture ngay từ đầu không có.

Tổng byte và số packet được bảo toàn với aggregator này, không phải với mọi exporter. Record giữ `src_ip_set` và `dst_ip_set`, nhưng khi hai chiều đã gộp chung bộ đếm, tập endpoint không nói packet nào đi hướng nào.

Phương đặt một phép thử bằng lời: “Một packet không có trong collector. Nó bị selector bỏ qua, hay chưa từng tới điểm quan sát?” Chỉ từ flow record thì không trả lời được. Thiếu có nhiều đường: không được thấy, bị chọn bỏ, report bị cắt, export mất, template giải mã lỗi, collector chưa nhận, parser phía sau từ chối. Mỗi đường ảnh hưởng khác nhau tới coverage và mẫu số.

### Provenance và feature retention

Data contract vì vậy không chỉ đăng ký `bytes`, `packets` và `duration`. Lớp quan sát dẫn xuất cần tham chiếu exporter, domain và điểm quan sát, mã và phiên bản template, profile, chính sách key và chiều, active/inactive timeout, cấu hình selector, trạng thái cắt packet, các mốc export/collect/ingest, phiên bản parser, tham chiếu bản ghi gốc và lineage của phép biến đổi.

Nam phân biệt hai lần gộp mà nhóm hay gọi chung một chữ “aggregation”. Metering gom packet thành flow theo key và thời gian; feature job sau đó gom flow theo thực thể và theo cửa sổ. Chiều đã gộp mất ở bước đầu thì bước sau không tính lại được. Một feature như `bytes_per_entity_5m` vì thế phải nói ánh xạ thực thể nào, cửa sổ cố định hay trượt, mốc thời gian nào, biên đóng hay mở, record muộn xử lý ra sao, bộ đếm đã hiệu chỉnh theo sampling chưa.

## Trở lại bảng trắng: ba dòng flow, mấy kết nối?

Minh viết thêm một script, lần này là flow cache ở trên với input tổng hợp, rồi chỉ chiếu bảng record. Cùng một key, từ 192.0.2.10 tới cổng 443, có ba dòng: giây 250–279, 280–309 và 310–319, với 30, 30 và 10 packet.

Huy nhìn chừng vài giây. “Người trực lúc ba giờ sáng thấy ba dòng này sẽ ghi: máy đó kết nối lại ba lần trong hơn một phút để kéo dữ liệu.”

“Ba record chưa phải ba kết nối, và một key với bộ đếm chưa nói ai kéo gì, để làm gì,” Phương nói. “Record không chứng minh danh tính, ý định, quyền hạn hay nhân quả.”

Nam viết năm cách giải thích cho dấu hiệu “ba dòng” ấy. Tôi bảo anh thêm cột phép phân biệt, trên cùng một input.

| | Cách giải thích | Phép phân biệt |
|---|---|---|
| F1 | Có ba kết nối thật, record che mất chi tiết | Drill-down packet: có bắt tay hay đóng kết nối ở hai chỗ ngắt không |
| F2 | Key hoặc timeout cắt một luồng | Giữ nguyên input, đổi timeout: số record đổi theo |
| F3 | Sampling, mất hoặc trùng làm lệch | So tổng packet của record với số packet ở điểm quan sát |
| F4 | Flow vẫn đủ cho câu hỏi thô (volume; fan-out, tức số đích khác nhau từ một nguồn) | So tổng trên record với tổng trên packet |
| F5 | Bước cửa sổ phía sau tạo thêm điểm lạ | Tính feature theo từng packet, rồi theo mốc của record |

“Đoán trước,” tôi nói. “Đổi active timeout từ 30 lên 120 giây thì còn mấy dòng?”

“Một,” Minh đáp, ghi số 1 lên bảng rồi mới chạy lại. Ra một record, 70 packet, 7.000 byte, từ giây 250 tới 319. Hai record đầu của lần chạy 30 giây mang lý do *active timeout*, giống cái byte `02` cậu vừa giải mã; dòng thứ ba chỉ dừng vì input hết. F2 đứng được. F1 không: mở packet trong input, chúng đi đều mỗi giây, chỉ có cờ ACK, không SYN hay FIN ở hai chỗ ngắt. F3 cũng không, tổng packet hai lần đều là 70, đúng bằng input. Vì script do chính Minh viết, đáp án đã nằm sẵn trong input; cái được kiểm là phép phân biệt có chỉ ra đúng nó không.

F4 và F5 cần thêm một phép tính. Hai cửa sổ 5 phút là [0, 300) và [300, 600) giây; luồng vắt qua ranh.

| Cách tính `bytes_per_entity_5m` | Cửa sổ 1 | Cửa sổ 2 |
|---|---:|---:|
| Theo từng packet | 5.000 | 2.000 |
| Active 30 s, xếp record theo mốc đầu | 6.000 | 1.000 |
| Active 30 s, xếp record theo mốc cuối | 3.000 | 4.000 |
| Active 120 s, theo mốc đầu | 7.000 | 0 |
| Active 120 s, theo mốc cuối | 0 | 7.000 |

Tổng luôn là 7.000, nên câu hỏi “tổng bao nhiêu” flow trả lời được. Câu hỏi “trong 5 phút nào” thì cả bốn cách xếp record đều lệch so với cách tính theo packet. Timeout chẻ số record, còn cách xếp record vào cửa sổ làm volume nhảy chỗ.

“Flow vẫn đáng,” Nam nói. “70 dòng packet thành 3 dòng record; nếu mỗi dòng cỡ tương đương thì giảm hơn hai mươi lần, còn cỡ dòng thật tôi chưa đo. Nhưng muốn cam kết con số 5 phút cho ai thì tôi phải biết timeout và cách chia byte của record vào cửa sổ.”

Huy gật. “Còn câu hỏi về truyền lại hay thứ tự thì cho tôi drill-down xuống packet, hoặc một feature liên quan sequence.”

Tôi ghi quyết định: đăng ký feature theo câu hỏi, không theo sự tiện lợi của record. Với volume và fan-out, flow có thể là đầu vào nếu contract giữ coverage, timeout và provenance. Với thứ tự packet, payload, truyền lại hay burst rất ngắn, phải giữ tham chiếu bản gốc hoặc nguồn mức packet, không có thì đánh dấu không hỗ trợ.

Rồi tôi bảo Minh đem bảng ấy áp vào chính bản ghi `.23`, chia ba nhóm: giữ, mất, chưa biết.

Cậu làm thành tiếng. *Giữ*, trong chính record: key `.23` tới gateway cổng 443, gồm cả cổng nguồn Nam dùng sáng nay để nối với dòng NAT, mốc 09:01:49 đến 09:02:03, bộ đếm 761 gói và 41.322 byte. *Mất*: cả chiều về, thứ lẽ ra đếm thẳng lượng dữ liệu `.23` nhận, vì bộ lọc nguồn đã bỏ nó; payload; thứ tự gói. *Chưa biết*: nguồn gốc cột phân bố độ dài cho ra `52: 718`, tức phần tử nào của exporter hay phép tính nào của collector; template và metadata sampling của bản ghi; 41.322 byte có đúng là octet IP như phép tính vừa rồi gợi ý không; record có bị timeout cắt không, kiểm bằng `flowEndReason` của record và cấu hình active/idle timeout của bộ xuất nếu còn; đồng hồ bộ xuất lệch bao nhiêu so với giờ thật, việc Nam còn đang tìm nhật ký.

“Vậy ‘bậc megabyte’ đứng trên cái gì?” tôi hỏi.

“Trên số gói 52 byte của chiều đi, đọc như số ACK,” Minh nói, “và trên nhịp ACK của hệ điều hành, thứ mình chưa biết. Không đứng trên bộ đếm byte. Con số 718 lại đứng trên hai điều kiện chưa kiểm: bản ghi không lấy mẫu, và cột phân bố độ dài đếm đúng từng gói của chính record ấy. Sai một trong hai thì 718 không còn là số ACK thật.”

Không ai sửa câu “bậc megabyte” trên bảng. Phương chỉ viết thêm bên cạnh: *dựa trên đếm gói 52 byte chiều đi; chưa có metadata sampling của bản ghi; chưa rõ nguồn gốc cột phân bố độ dài*. Nam ghi việc của mình: tìm xem template và options record của bộ xuất văn phòng ngày 28 còn trong collector không, cột phân bố độ dài lấy từ phần tử nào, và `flowEndReason` của record .23.

Anh Tuấn vào phòng đúng lúc Minh dán nhãn lên bảng flow: `derived / scoped / uncertain`.

“Ai sở hữu timeout?” anh hỏi.

“Chưa chốt,” tôi nói. “Đó là câu hỏi mở, không phải ô trống để điền bằng một con số đẹp.”

Anh gật, hỏi thêm một câu rồi đi: thư sáng nay đã có ai trả lời chưa. Chưa: chủ tác vụ vẫn im, dịch vụ báo cáo chưa gửi metadata export, đội máy trạm và đội gateway chưa hồi âm.

Minh sửa data contract. Cạnh mỗi feature, cậu thêm ba trường: lý do giữ, ngân sách mất mát, tham chiếu drill-down. Cạnh mỗi flow, cậu giữ tham chiếu bản gốc nếu được phép; không có thì ghi *absent*, không ghi *empty*. Hai lab nhỏ kiểm được phép gộp và phép cắt theo timeout trên dữ liệu tự đặt; chúng không mô hình hóa sampling, NAT, phân mảnh, mất gói, lỗi đồng hồ hay thay đổi schema.

Còn một thứ cả hai lab chưa đụng tới là dữ liệu bẩn. Minh nhận dựng tối nay một fixture có bản trùng, ô trống và record đến muộn, để xem lúc một flow trông thiếu hay thừa thì contract có còn nói được lý do không.
