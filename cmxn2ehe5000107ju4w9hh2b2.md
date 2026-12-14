---
title: "Chương 8: Những ô trống trong log"
datePublished: 2026-12-14T09:23:04.174Z
cuid: cmxn2ehe5000107ju4w9hh2b2
slug: ai-for-cybersecurity-son-45ch-v4-ch008
tags: ai, machine-learning, cybersecurity

---

Minh gửi bảng lúc 22:14 tối thứ Hai, vài giờ sau buổi review packet-to-flow. Tiêu đề tin nhắn chỉ có một dòng: “Baseline có nên tin không?”

Tôi đọc trên điện thoại, trả lời một câu: “Sáng mai mang lên bảng.”

8:40 sáng thứ Ba, 5/5. Hộp thư vẫn chưa có trả lời của chủ tác vụ report-rerun, dịch vụ báo cáo chưa gửi metadata export, đội gateway chưa hồi âm. Minh chiếu bảng lên màn hình phòng họp: **fixture** cậu dựng tối qua, tám dòng viết cố định trong script lab, ba nguồn giả `auth`, `dns`, `proxy`. Cột `ts` trong script chỉ là số giây; trên bảng, Minh đọc nó là số giây sau 14:00 và chừa sẵn hai ô mười phút, 14:00–14:10 và 14:10–14:20.

| `event_id` | `source` | `entity` | `ts` (giờ chiếu) | `action` | `status` |
|---|---|---|---|---|---|
| `e001` | auth | alice | 100 (14:01:40) | login | success |
| `e002` | auth | alice | 110 (14:01:50) | mfa | success |
| `e003` | auth | alice | 120 (14:02:00) | role_change | success |
| `e004` | dns | alice | 130 (14:02:10) | query | success |
| `e005` | dns | alice | 140 (14:02:20) | query | **None** |
| `e006` | proxy | alice | 150 (14:02:30) | request | success |
| `e006` | proxy | alice | 150 (14:02:30) | request | success |
| `e007` | proxy | **None** | 160 (14:02:40) | request | success |

`proxy` có ba dòng nhưng theo khóa script khai (trùng cả sáu trường) chỉ là hai event, vì `e006` lặp nguyên. `e005` thiếu `status`, `e007` thiếu `entity`. Ô 14:10–14:20 không có dòng nào của nguồn nào: đúng loại khoảng mà Huy thường gọi là “không có gì xảy ra”. Đây là fixture event, chưa phải flow, nên ba trường contract hôm qua (lý do giữ, ngân sách mất mát, drill-down) chưa được thử ở đây. Bản trùng và ô trống cậu hứa đã có; record đến muộn thì chưa.

“Nếu count là sự thật,” Minh nói, “thì proxy tăng. Nếu ô trống là zero, thì DNS yên. Em tạo feature được ngay.”

“Cậu tạo được một câu chuyện ngay,” tôi nói. “Feature thì chưa.”

Hôm qua chúng tôi đã thấy packet-to-flow là một biểu diễn dẫn xuất: giữ một số khóa và bộ đếm, có thể làm mất thứ tự, khoảng cách và payload. Câu hỏi sáng nay lùi một bước: chi tiết mất trong phép gộp, hay chưa từng đến pipeline? Một record lặp có phải cùng event không? Một cửa sổ không có record là zero, hay chỉ là vùng chưa quan sát?

Tôi viết lên bảng năm giả thuyết, mỗi cái kèm chỗ nhìn thấy nó và phép phân biệt:

| Giả thuyết | Chỗ nhìn thấy trên bảng | Phép phân biệt |
|---|---|---|
| Hành vi thay đổi | `proxy` có ba dòng; fixture chỉ một cửa sổ có dữ liệu, chưa có mốc để nói “tăng” | chênh lệch còn lại sau ba phép dưới không |
| Thiếu dữ liệu, coverage hẹp | ô 14:10–14:20 trống | bộ đếm hoặc heartbeat (tín hiệu báo còn sống) của nguồn trong đúng ô đó |
| Bản trùng làm phồng count | hai dòng `e006` | so theo khóa khai trước, rồi đối chiếu định danh từ nguồn |
| Dữ liệu đến trễ | chưa dòng nào trên bảng | so giờ xảy ra với giờ kho nhận |
| Nhiều nguyên nhân cùng lúc | không ô nào tự nói được | chạy riêng từng phép, không gộp kết quả |

Huy khoanh ô “hành vi” rồi đặt bút xuống.

“Khoanh để nhớ,” anh nói. “Chưa phải kết luận.”

## Ô trống không phải là số không

Cột `coverage_state` hôm qua đã tách vài giá trị. Sáng nay chúng tôi đề nghị đặt mã cho chúng, thêm mấy mã mới, và ghi cho mỗi mã thứ phải nhìn thấy trước khi gán. Cột đầu là chữ dùng hôm qua.

| Hôm qua | Mã đề nghị | Nghĩa | Muốn gán thì cần thấy |
|---|---|---|---|
| có | `present` | đọc được giá trị | record gốc |
| mới | `0` | đã quan sát đúng phạm vi, đếm được không | bộ đếm và coverage của đúng phạm vi đó |
| nguồn không có: ghi trường rỗng | `null_observed` | nguồn thật sự ghi giá trị rỗng | record gốc |
| không áp dụng | `not_applicable` | trường không áp dụng cho loại record này | schema |
| không thu; nguồn không bao giờ sinh | `not_collected` | nguồn không thu trường hay record đó | hợp đồng xuất, cấu hình nguồn |
| bị lấy mẫu | `sampled_out` | bộ lấy mẫu bỏ record | cấu hình lấy mẫu |
| bị cắt | `truncated` | chỉ giữ được một phần nội dung | độ dài khai so với độ dài nhận, hoặc cấu hình cắt |
| mới | `dropped_transport` | mất trên đường truyền | bộ đếm hai đầu hoặc số thứ tự bị hở |
| parse hỏng | `parse_failed` | bytes đã tới nhưng không thành record hợp lệ: không đọc được, hoặc sai schema (thiếu trường bắt buộc) | dòng nằm trong khu cách ly (quarantine) |
| bị che | `redacted` | cố ý che | quy tắc che |
| mới | `expired` | đã hết hạn lưu, không còn để xem | chính sách lưu giữ |
| chưa biết | chưa xác định | chưa đủ để chọn dòng nào ở trên | ghi rõ còn thiếu gì |

Bảng này tồn tại để hai câu sau không bị đọc như một. “Không có đăng nhập” là kết luận về thế giới; “nguồn đăng nhập không gửi được record” là kết luận về quan sát.

Một cách thực dụng là đặt mỗi số cạnh một mẫu số: nguồn nào, điểm quan sát nào, cửa sổ nào, trường nào, chặng nào của pipeline. Gọi `declared` là số exporter (bộ xuất) khai đã phát và `received` là số collector (bộ thu) đếm được: `received=0` chỉ có nghĩa khi hai bộ đếm cùng loại đối tượng, cùng cửa sổ, cùng phạm vi.

### Ba cơ chế thiếu, và vì sao chúng quan trọng khi điền

Từ công trình của Rubin năm 1976, thống kê chia cơ chế làm một giá trị *trở nên* thiếu thành ba loại.

- **MCAR**, hoàn toàn ngẫu nhiên: xác suất thiếu không phụ thuộc gì cả. Đĩa collector lỗi làm rơi ngẫu nhiên một phần nghìn dòng; bỏ các dòng thiếu thì mẫu nhỏ đi nhưng không lệch thêm.
- **MAR**, ngẫu nhiên có điều kiện: khi đã biết những thứ *có* quan sát, xác suất thiếu không còn phụ thuộc phần không quan sát. Exporter hay bỏ `status` hơn khi tải CPU cao, tải được ghi lại, và nhóm tải nào cũng còn dòng có `status`; ước lượng theo nhóm tải có thể chữa được, điền theo trung bình chung thì dễ lệch.
- **MNAR**, không ngẫu nhiên: xác suất thiếu còn phụ thuộc phần không quan sát được. Kẻ chiếm endpoint tắt agent, nên đúng những giờ đáng ngờ thì không có log. Phép điền chỉ dựa trên phần còn lại, không thêm giả định hay nguồn ngoài, không khôi phục được điều đó.

Trong điều tra an ninh, MNAR là trường hợp đáng lo nhất và cũng khó chứng minh nhất. Linh đang ngồi buổi đánh giá mô hình ở phòng bên, đọc bảng qua màn hình chia sẻ, nhắn vào nhóm một dòng: “Đừng ai dán nhãn MAR hay MNAR như đọc ra từ bảng. Mô hình MNAR nào khớp dữ liệu quan sát được cũng có một mô hình MAR khớp y hệt, nên bảng không phân xử được; đó là giả định phải ghi ra.”

Thứ đo được là dữ liệu thiếu có dồn vào đâu không. Nam gõ thêm **bộ thiếu status**, số đặt tay, không thuộc fixture: mỗi ô là số dòng thiếu `status` trên số dòng đã tới.

| Nguồn | 14:00–14:10 | 14:10–14:20 |
|---|---:|---:|
| auth | 2/200 = 1,0% | 3/210 = 1,4% |
| dns | 4/400 = 1,0% | 90/300 = 30,0% |
| proxy | 5/500 = 1,0% | 6/480 = 1,25% |
| gộp | 11/1100 = 1,0% | 99/990 = 10,0% |

Đọc hàng gộp, ta tưởng cả hệ thống xấu đi; tách ra thì gần như toàn bộ phần tăng nằm ở `dns` của cửa sổ sau. Chênh lệch cỡ này khó khớp với MCAR, và chỉ ra chỗ phải xem trước: phiên bản exporter, cấu hình, parser, tải của `dns` trong đúng mười phút ấy. Nó không nói được là MAR hay MNAR, không chỉ ra nguyên nhân, và mù với những dòng không bao giờ tới: `dns` cửa sổ sau có 300 dòng thay vì 400, mà bảng này không biết đó là ít event hơn hay mất dòng.

Minh kéo ô trống cuối cửa sổ xuống một hàng rồi gõ `0`. Huy chặn tay cậu.

“Đừng điền khi chưa biết mẫu số.”

“Để em tính xem nó hại tới đâu,” Minh nói. Cậu bịa một **bộ điền 0**, bảy cửa sổ đã quan sát của một nguồn: 20, 22, 21, 19, 21, 20, 22 event, rồi coi cửa sổ thứ tám là không quan sát được. Cậu chấm bằng z-score, khoảng cách tới trung bình đo bằng độ lệch chuẩn (tổng thể), ngưỡng 3.

| Xử ô thứ tám | Baseline: trung bình / độ lệch chuẩn | z của ô thứ tám | z của một cửa sổ sau đó có 25 event |
|---|---|---:|---:|
| loại ra, gắn cờ chưa quan sát | 20,71 / 1,03 | không chấm | 4,16 |
| điền `0` | 18,13 / 6,92 sau khi số 0 lọt vào | −20,11 | 0,99 |

Lúc chấm ô thứ tám bằng bảy cửa sổ trước, số 0 cho z ≈ −20,11: một cảnh báo “mất lưu lượng” sinh ra hoàn toàn từ phép điền. Sau đó số 0 nằm trong baseline, kéo trung bình xuống, làm độ lệch chuẩn phình ra, và cửa sổ 25 event không còn vượt ngưỡng. Một phép điền vừa báo động giả, vừa che một cú vọt.

“Hay điền bằng ô liền trước, 22,” Minh nói, rồi tự dừng. “Không được. Nguồn có ngừng thật thì bảng vẫn vẽ nó đang chạy. Nhưng mô hình cần một giá trị để chạy.”

“Nếu buộc phải điền, chẳng hạn bằng trung vị 21,” tôi nói, “thì đi kèm `is_imputed=1`, và ô đó không vào baseline như một quan sát. Trên bảng điều tra, giá trị đúng nghĩa là ‘chưa xác định’.”

Imputation, tức điền giá trị thay cho ô thiếu (hằng số, trung bình, trung vị, hay chép ô liền trước), không khôi phục event đã mất; với MNAR nó còn che đúng thứ cần thấy. Nếu dùng, phải có cột đánh dấu ô đã điền (các bộ điền của scikit-learn có tùy chọn `add_indicator`, mặc định tắt), phạm vi fit và dấu vết kiểm toán.

Minh đổi ô ấy thành “chưa xác định”, thêm cột `coverage_scope`. Dãy số theo cửa sổ không còn liền mạch; khoảng trống bị tách khỏi baseline thay vì bị phủ bằng một đường phẳng. Cậu thêm `presence_status`, `reason_code`, `source`, `observation_scope`, rồi ba mốc `event_time`, `observed_time`, `ingest_time` từ bản contract hôm qua. “Cửa sổ baseline em đóng theo `event_time`, tạm thời,” cậu nói, và ghi lựa chọn ấy ở đầu bảng. Hai mốc kia vẫn đi theo record, để còn biết nó có đến trễ hay bị xếp nhầm cửa sổ không.

Ba mốc ấy không phải do nhóm tự nghĩ ra. OpenTelemetry, một chuẩn mô tả telemetry, tách `Timestamp` (lúc sự kiện xảy ra, theo đồng hồ nguồn) khỏi `ObservedTimestamp` (lúc hệ thống thu thập thấy nó); giao thức syslog (RFC 5424) có khối `timeQuality` để bên gửi tự khai đồng hồ đã đồng bộ chưa (`isSynced`) và độ chính xác nó tin là đúng (`syncAccuracy`), nên đó là lời khai chứ không phải phép đo của bên nhận. Chỉ giữ giờ xảy ra thì không biết record đến trễ bao lâu; chỉ giữ giờ kho nhận thì nó trôi sang cửa sổ khác.

Watermark, mốc hệ thống xử lý tự đặt để coi như dữ liệu đã đến tới đó, là chính sách tiến độ chứ không chứng minh rằng không còn event nào đến.

## Duplicate là một phán quyết có điều kiện

Nam kéo ghế lại gần. “`drop_duplicates` rồi tính lại được không?”

“Sau khi định nghĩa duplicate,” Phương nói.

Không có duplicate trừu tượng. Phải nói trùng theo khóa nào, sau chuẩn hóa nào, trong cửa sổ nào, ở partition (phần chia của hàng đợi hay kho) nào, tại chặng nào. Hàm `drop_duplicates` của pandas chỉ so những cột bạn chọn, mặc định là mọi cột, và mặc định giữ dòng đầu; chọn khóa nào là việc của người gọi.

“Cùng `event_id` thì chắc là một event chứ ạ?” Minh hỏi.

“Nếu một bên duy nhất cấp ID và không bao giờ dùng lại,” Phương đáp. “Cậu kiểm chưa?” Chưa: ID có thể bị tái sử dụng, hoặc hai namespace cùng sinh ra một số.

Phương chia các trường hợp: bản sao chính xác (trùng toàn bộ khóa đã khai, dù khóa đó là bytes gốc hay các trường đã parse); bản sao về nghĩa (khác byte, chuẩn hóa xong thì trùng); retry hoặc replay (cùng một event được gửi lại); va chạm của khóa yếu (hai event khác nhau ra cùng khóa); và ứng viên chưa phân loại. Loại thứ hai trông như sau:

```text
2026-05-05T14:08:11+07:00  user=Alice  action=login
2026-05-05T07:08:11Z       user=alice  action=login
```

So từng byte thì đây là hai dòng. Đổi giờ về UTC và hạ tên về chữ thường thì chúng trùng, nhưng phép hạ chữ chỉ đúng khi hệ thống xác thực thật sự không phân biệt hoa thường; đơn vị và địa chỉ cũng phải chuẩn hóa theo quy tắc ghi ra được. Bản ghi bị gộp giữ nhóm fingerprint (chuỗi tóm tắt tính từ các trường được chọn), `duplicate_of`, chặng phát hiện và quy tắc giữ dòng. Fingerprint giúp so sánh; nó không tự chứng minh identity.

Dedup cũng có cửa sổ. Cửa sổ quá ngắn giữ lại retry đến muộn và làm phồng count. Cửa sổ quá dài gộp hai hành vi hợp lệ, tốn state, che mất nhịp lặp thật. Số đặt tay: cửa sổ 60 giây, bản đầu của một event đến lúc 14:00:05, bản gửi lại đến lúc 14:01:35. Khoảng cách 90 giây lớn hơn cửa sổ, nên count thành 2. Nới cửa sổ lên 120 giây thì còn 1, nhưng hai lần bấm thật cách nhau 90 giây mà không có định danh riêng cũng bị gộp thành 1.

Phương gõ thêm hai dòng vào bản chiếu, ngoài tám dòng của script, rồi kéo chúng lên cạnh nhau. Cả hai mang payload `{"action":"login","result":"deny"}`. Dòng thứ nhất: `event_id=e17`, `observed_time=14:08:11`, `source=auth`. Dòng thứ hai: `event_id=e18`, `observed_time=14:08:14`, cùng nguồn, cùng payload.

“Nếu fingerprint là payload, đây là một bản trùng,” Minh nói.

“Nếu là hai lần thử đăng nhập,” Huy đáp, “thì xóa dòng thứ hai là xóa một tín hiệu.”

Nam mở cột identity tìm thứ cho phép gắn `duplicate_of=e17` vào `e18`, và không thấy. Fixture không có sequence của nguồn, không có bộ đếm retry, không có record nào ở điểm quan sát khác để đối chiếu. Phương ghi `identity_unresolved` chứ không ghi `duplicate`, giữ cả hai tham chiếu gốc, thêm `payload_fingerprint`, `event_id` và thời điểm quan sát. Count không giảm.

“Vậy cần gì thì mới quyết được?” tôi hỏi Minh.

Cậu nghĩ một lúc rồi đếm trên ngón tay. “Sequence number của nguồn, nếu nguồn cấp số lúc sinh event: hai số là hai event, một số là một. Bộ đếm retry hoặc cờ ‘đây là lần gửi lại’ của agent. Một request ID hay nonce do client sinh, cùng nhau thì là một yêu cầu gửi hai lần. Hoặc log phía máy chủ auth: nó ghi một lần từ chối hay hai.”

“Đó là phép kiểm tiếp theo,” tôi nói. “Không phải trạng thái cuối.” Minh ghi bốn trường đó vào cột “cần xin” cạnh `identity_unresolved`.

## Coverage cần tử số và mẫu số

Huy nhìn khoảng trắng cuối bảng. “Vậy ghi `no events` hay `no coverage`?”

“Ghi đúng phạm vi,” tôi nói. “Chưa quan sát trong scope này.”

Coverage không phải một con số: cùng một event có thể mang trạng thái khác nhau ở nguồn, exporter, đường truyền, collector, parser, kho và truy vấn.

Một công thức đơn giản là

$$
\mathrm{coverage}(s,w)=\frac{\mathrm{observed\_unique}(s,w)}{\mathrm{declared\_expected}(s,w)}.
$$

Ở đây $s$ là nguồn và $w$ là cửa sổ. Công thức chỉ có nghĩa khi tử số và mẫu số đếm cùng loại đối tượng, cùng biên cửa sổ, cùng nghĩa. Nếu `declared_expected` là số lần export còn `observed_unique` là event sau dedup, tỷ lệ vẫn tính được về số học nhưng không phải coverage của event.

Vài invariant, điều kiện phải luôn đúng, bắt được lỗi: dedup không được làm tăng số record; record bị loại phải có reason code; cùng input, schema và phiên bản phải cho cùng output; một khoảng hở sequence chỉ là dấu hiệu thiếu khi nghĩa của sequence, partition và reset đã được xác minh. Áp vào fixture: 8 dòng vào, 7 dòng ra, số record không tăng; nhưng dòng `e006` bị loại phải mang reason code, còn script lab mới đếm chứ chưa ghi mã. Không điều nào chứng minh mọi event đã được thu.

Phương không để bộ trạng thái dừng ở fixture. Chị mở bảng tóm tắt vụ Asterion cạnh bảng của Minh và chọn ba ô cả nhóm vẫn đọc bằng một chữ “không”.

Ô thứ nhất là flow của `198.51.100.31` sáng 22/4, để trống từ hôm 30/4. Minh gõ `not_collected` rồi tự xóa. “Mình không có căn cứ nói là nó không được thu,” cậu nói, và ghi `presence_status=expired`, `reason_code=retention_expired`. “Bản ghi chi tiết chỉ giữ bảy ngày, lệnh giữ lại hôm 28 chỉ lọc nguồn `.23`. Cũng không phải ‘không có kết nối’: nhật ký NAT ghi `.31` mở kết nối tới gateway lúc 09:01:58.” Phương thêm một dòng: vì thế `.31` vẫn chưa bị loại khỏi export.

Ô thứ hai là log của rule DNS ngày 22. Không có dòng nào ghi rule trúng tên miền của S2. “Không trúng thì em ghi `0` được không?” Minh hỏi. Phương lắc đầu. Danh sách của rule hôm đó vốn không có tên ấy, nên không trúng là điều chờ sẵn; nhưng engine chỉ ghi khi trúng: có dòng thì nói được là đã trúng, không có dòng thì tự nó không nói gì. Đoạn collector–engine chưa ai xác minh được, nên ngay cả việc query đã tới engine hay chưa cũng không biết. Cậu ghi `chưa xác định`, `reason_code=presence_only_source`.

Ô thứ ba là phiếu cho lần chạy report-rerun ngày 22/4. Bảng tóm tắt của Minh ghi “không có phiếu”. Phương gật một nửa: “Lịch thay đổi không có, đúng. Nhưng chủ tác vụ chưa trả lời, nên chưa loại được một phê duyệt nằm ngoài lịch.” Minh sửa dòng ấy thành “lịch thay đổi không có phiếu; chờ chủ tác vụ”, trạng thái `chưa xác định`, `reason_code=approval_outside_calendar_unchecked`.

Huy đọc ba dòng, rồi nói với Minh một câu cho ca trực: với ô thứ hai, ghi chú bàn giao không được viết “rule không bắn”, chỉ được viết “không có dòng trúng; đường tới engine chưa xác minh”. Không ô nào đổi kết luận: H1 (việc hợp lệ qua tác vụ đặt sẵn) và H3 (máy trong bị chiếm) vẫn đứng nguyên, phạm vi 2,1 MB vẫn chưa biết; bảng chỉ thôi nói “không” ở ba chỗ nó chưa có quyền nói.

## Đối chiếu qua nhiều tầng: một ví dụ tính tay

Nam dựng một bảng chặng, viết to ở góc: *tính tay*. Tôi hỏi Minh trước khi anh viết dòng nào: “Theo cậu, 12 và 10 có trừ cho nhau được không?”

“Được ạ, ra 2 lần gửi bị mất.”

“Cứ dựng hết bảng rồi xem,” tôi nói.

Đây là **ví dụ tính tay**, tách khỏi fixture dù mượn lại tên nguồn. Giả sử, trong cửa sổ 14:00–14:10 của nguồn `auth` tại một điểm quan sát, exporter khai báo 12 lần phát. Collector nhận 10 dòng thô. Trong đó có một dòng là bản gửi lại y nguyên của dòng thứ bảy (gọi là `r7`), nên sau dedup chính xác còn 9 ứng viên. Parser loại 1 dòng vì thiếu trường bắt buộc, còn 8 event được chấp nhận. Normalizer gắn 6 event vào thực thể `svc-a`, 2 event vào `unknown_entity`; truy vấn của cửa sổ chỉ thấy 5 event của `svc-a` vì một event đến sau watermark.

| Chặng | Tử số giữ được | Mẫu số cùng nghĩa | Phép đối chiếu |
|---|---:|---:|---:|
| exporter → collector | 10 nhận | 12 lần gửi khai báo | 10/12, chưa phải coverage event |
| dedup chính xác | 9 ứng viên duy nhất | 10 dòng thô | 1 retry bị loại |
| parser | 8 chấp nhận | 9 ứng viên | 1 `parse_failed` |
| phạm vi thực thể | 6 `svc-a` | 8 event chấp nhận | 2 `entity_unknown` |
| truy vấn lúc đóng cửa sổ | 5 thấy được | 6 event `svc-a` | 1 `late_out_of_window` |

Minh thử viết một phép kiểm ngay dưới bảng: `received - accepted`. Cậu lấy số khai báo `12` ở hàng exporter làm `received` (đúng ra `received` là 10), `8` ở hàng parser, và báo còn `4` record chưa giải thích.

Nam không để cậu ghi số 4 vào hàng `dropped`. “Bộ đếm của exporter đếm *lần gửi*, tính cả retry. Tôi từng đối soát đúng loại bộ đếm này. Tám là event sau dedup và parse. Cậu vừa trừ hai loại vật.”

Phép cân đối đúng xuất phát từ 10 dòng thô: $10 = 8 + 1 + 1$, tức 8 event chấp nhận, 1 retry bị gộp, 1 dòng lỗi schema. Còn $12 - 10 = 2$ lần gửi không thấy ở collector là câu hỏi riêng: hai lần gửi đó có thể là hai retry nữa của các event đã nhận, hoặc hai event chưa bao giờ tới. Bảng không biết. Lời đoán “mất 2” lúc đầu của Minh vì thế chưa đứng được: đó là hai lần gửi không thấy, chưa phải hai event mất.

Nếu ai đó lấy `5/12 = 0,417` và gọi là coverage của `svc-a`, họ đã chia event sau truy vấn cho số lần exporter thử gửi. Mỗi tỷ lệ chỉ nói về chặng của nó: `10/12` lần gửi tới collector, `8/9` ứng viên qua parser, `5/6` event `svc-a` thấy được trong truy vấn. Nếu tầng trước đếm retry còn tầng sau đếm event duy nhất, thì dừng đối chiếu và ghi là lệch mẫu số.

Minh khoanh `5/6`. “Em đưa tỷ lệ này vào baseline được chưa?”

“Chưa,” Nam nói. “Đây là số đặt tay. Còn một event đến muộn chưa xét, và chính sách xử lý lại chưa chọn, nên số 5 còn có thể đổi.” Phương giữ `raw_refs` của cả 10 dòng, kể cả retry và dòng lỗi.

Minh ghi dưới phép tính của mình: *lệch mẫu số*. Phép cân từ 10 dòng thô vẫn đứng; phép hỏng là `12 - 8`, một **phép kiểm thất bại** chứ không phải bốn record mất. Huy đổi trạng thái bảng thành chưa giải quyết, thêm hai cột hỏi mẫu số đếm gì và phạm vi có khớp không. Việc tiếp theo không phải chọn ngưỡng alert, mà là truy xem bộ đếm nào đếm retry, bộ đếm nào đếm event duy nhất.

“Còn dòng đến muộn mà tối qua cậu chưa dựng,” Nam nói, rồi đặt tên `e21` cho event đến muộn ở hàng cuối bảng. Nó là một trong sáu event `svc-a`, tức nằm trong mười dòng collector đã nhận, có `event_time=14:09:58` nhưng `ingest_time=14:11:03`, sau khi cửa sổ 14:00–14:10 đã đóng. Đó chính là event mà truy vấn không thấy.

Minh kéo nó sang cửa sổ kế để khỏi tính lại tổng, rồi kéo về. “Em vừa chọn đóng cửa sổ theo `event_time`,” cậu nói. “Alert phát lúc 14:10 dùng số 5, thì bảng phải cho thấy số ấy có thể đổi.”

Minh ghi hai dòng:

```text
e21 | source=auth | window=14:00–14:10 | collector=received | parser=accepted | query=late_out_of_window
visible(svc-a): 5 (đã phát lúc 14:10) -> 6 nếu xử lý lại (CHƯA ÁP DỤNG)
```

Nam ghi bên cạnh rằng chính sách xử lý lại chưa chọn. Record trễ không phải zero, cũng không phải một event của cửa sổ mới.

Gom theo nguồn × cửa sổ, ví dụ này chỉ có bộ đếm cho `auth` ở 14:00–14:10 (`declared` 12 lần gửi, `received` 10 dòng thô, `visible` 5 event `svc-a`). Mọi ô còn lại ghi *chưa có bộ đếm*, không phải 0; ô có số thì ghi *lệch mẫu số*, để không ai chia 5 cho 12.

Hai lỗi identity đi ngược chiều nhau. Gộp theo payload thì `e17` và `e18`, hai dòng có `event_id` khác nhau, thành một; nếu đó là hai lần thử thật, ta vừa gộp nhầm (*false merge*) và mất bằng chứng. Cửa sổ quá ngắn thì như ví dụ 60 giây ở trên: bản gửi lại bị đếm thành event mới (*false non-merge*) và count phồng. Vì vậy dòng gửi lại của `r7` được giữ, gắn `duplicate_of=r7` cùng lý do và chặng phát hiện; hai dòng chưa phân giải thì giữ cả hai, kèm fingerprint.

Đường xử lý có thể ngắn mà không mất lineage:

```text
for raw in input:
    row = wrap(raw_ref, source, observed_time, ingest_time, transform_version)
    key = (source, raw.bytes)        # trước khi parse
    if seen(key, dedup_window):
        emit(row, status="duplicate", duplicate_of=first_ref(key),
             reason="dedup_exact", stage="raw_dedup")
        continue
    remember(key, raw_ref)
    rec = parse(raw.bytes)          # None nếu không đọc được
    if rec is None or not schema_ok(rec):
        quarantine(row, reason="parse_failed"); continue
    row.event_time, row.entity = rec.event_time, resolve_entity(rec)
    flags = []
    if row.entity is None:             flags += ["entity_unknown"]
    if window_closed(row.event_time):  flags += ["late_out_of_window"]
    emit(row, status="accepted", reason_codes=flags)
    if not flags: add_to_feature(row)
```

Chỉ dòng không thành record hợp lệ, không đọc được hoặc sai schema, mới vào quarantine. Record trễ hay chưa phân giải được thực thể vẫn là `accepted`, mang reason code và chưa được cộng vào feature: `e21` và hai dòng `unknown_entity` đi đúng đường đó. Khóa tính trên bytes gốc nên dòng lỗi vẫn dedup được trước khi parse; nếu khóa lấy từ trường đã parse thì phải kiểm schema trước, kẻo trường lỗi cho khóa rỗng. Khóa bytes cũng gộp nhầm hai hành động thật có message giống hệt, không giờ, không ID; chỉ định danh từ nguồn mới gỡ được.

`seen` là state phải nuôi: mỗi khóa sống tới hết cửa sổ (TTL), và phải ghi rõ TTL tính theo `observed_time` hay `ingest_time`. Bộ nhớ cỡ số khóa mới mỗi giây × số giây của cửa sổ × kích thước một mục; tiến trình khởi động lại mà state không được lưu thì bản gửi lại lọt qua như event mới.

## Một lab nhỏ, một kết luận nhỏ

Nam mở terminal ở thư mục lab, nơi có script của chính tám dòng đã chiếu: `artifacts/missingness_duplicates_coverage_lab.py`.

```bash
python3 -I -B artifacts/missingness_duplicates_coverage_lab.py
```

Số đếm kỳ vọng được khai ngay trong code: `auth=3`, `dns=2`, `proxy=2`. Khóa trùng chính xác của script là sáu trường đã parse (`event_id`, `source`, `entity`, `ts`, `action`, `status`), khác khóa bytes trong đoạn mã trên.

Trước khi Nam chạy, Minh chỉ vào dòng khai báo kỳ vọng. “Coverage sẽ ra 1.0 cho cả ba nguồn,” cậu nói, “vì em đặt kỳ vọng đúng bằng số dòng còn lại sau dedup.”

Kết quả: 8 dòng thô, 7 dòng duy nhất sau dedup chính xác, 1 bản trùng bị loại; `proxy` giảm từ 3 xuống 2; 1 dòng thiếu `status`, 1 dòng thiếu `entity`; coverage so với tập kỳ vọng là 1.0 cho cả ba nguồn.

“Đúng như cậu vừa nói,” Phương bảo. “Phép chia chạy đúng. Nó không chứng minh nguồn nào không mất event.” Chị lấy luôn ba dòng thô của `proxy` chia cho kỳ vọng 2: ra 1,5, một “coverage” lớn hơn 1, dấu hiệu hai vế đang đếm hai thứ.

“Ô 14:10–14:20 thì sao?” Huy hỏi. Fixture gốc không có bộ đếm, nên ô ấy của nó vẫn là chưa xác định. Nam viết sẵn một biến thể bịa và không nói trước anh định dựng trường hợp nào: với mỗi nguồn, số thứ tự nguồn đã cấp tính đến 14:10 và 14:20 (mỗi event mới một số, gửi lại không tăng, không reset), một cờ heartbeat, và số event collector nhận trong cửa sổ.

| Nguồn | seq 14:10 | seq 14:20 | heartbeat | collector nhận |
|---|---:|---:|---|---:|
| auth | 3 | 7 | có | 0 |
| dns | 2 | 2 | có | 0 |
| proxy | 2 | — | không | 0 |

Luật phán viết trong script trước khi chạy: thiếu heartbeat hoặc thiếu một đầu bộ đếm thì chưa xác định; nguồn cấp nhiều số hơn số collector nhận thì thiếu ở collector; không cấp số nào và không nhận gì thì là 0 theo lời khai của nguồn.

Minh đoán: “`auth` mất bốn, `dns` không có gì, `proxy` cũng mất, vì nó im luôn.”

“Im không phải là một bộ đếm,” Phương nói. Nam chạy:

```bash
python3 -I -B artifacts/window_coverage_variant_lab.py
```

```text
auth window=14:10-14:20 emitted=4 heartbeat=True received=0 verdict=missing_at_collector
dns window=14:10-14:20 emitted=0 heartbeat=True received=0 verdict=zero_by_source
proxy window=14:10-14:20 emitted=None heartbeat=False received=0 verdict=undetermined
```

Cùng một khoảng trắng, ba phán quyết. Ở `auth`, biến thể cho thấy luật phán tách được thiếu ở collector: bốn event có số mà chưa tới, còn mất hẳn hay đến trễ thì phép này không tách. Ở `dns`, nó bị bác trong phạm vi lời khai của nguồn; hành động mà nguồn không ghi vẫn nằm ngoài tầm. Ở `proxy`, Minh đoán quá một bước. Heartbeat cũng không đủ một mình: `auth` còn sống mà vẫn hụt bốn. Nguồn không cấp số thì không có mẫu số kiểu này; phải xin một điểm quan sát độc lập để đối chiếu, không có thì ghi chưa xác định.

Cả hai lab đều không kiểm bản gần trùng, ID tái sử dụng, replay với timestamp khác, dữ liệu đảo thứ tự, lệch đồng hồ, sampling, mất gói, retry của collector, schema đổi, chuỗi rỗng thay cho null, nguồn ngừng phát hay coverage phát hiện. Lab đầu chỉ đếm `None`.

Tôi quay lại bảng năm giả thuyết. Trên fixture chỉ mới tách được một: bản trùng giải thích dòng thừa của `proxy` (3 xuống 2 theo khóa đã khai), nên con số 3 không đỡ được giả thuyết hành vi. Ô 14:10–14:20 vẫn chưa có bộ đếm hay heartbeat; biến thể chỉ kiểm luật phán trên đầu vào đặt tay, không phải bằng chứng cho ô của fixture; đến trễ mới chỉ có `e21` gõ tay; phép cho hành vi và cho nhiều nguyên nhân cùng lúc chưa chạy. Bộ thiếu status và bộ điền 0 chỉ minh họa hậu quả của thiếu dữ liệu, ví dụ tính tay minh họa mẫu số và đến trễ, chuỗi ngoại lai ở mục sau minh họa một nghi vấn về hành vi; không bộ nào phân xử gì cho fixture. Khóa sáu trường loại đúng bản sao ở đây, không vì thế mà thành identity của mọi hệ thống.

## Ngoại lai: đánh dấu trước, xử lý sau

Nam đưa thêm một chuỗi số bịa, đóng vai đúng thứ Minh định dựng làm baseline cho AEGIS, số event theo từng cửa sổ: 4, 5, 5, 6, 4, 5, 6, 5, 48. Xử số cuối thế nào sẽ quyết định baseline coi gì là bình thường. Minh định xóa 48 vì “nó phá biểu đồ”.

“Xóa thì biểu đồ đẹp, câu hỏi thì mất,” tôi nói. “Và tôi cá với cậu z-score thường sẽ không bắt được nó ở ngưỡng 3.”

Minh tính. Trung bình 9,78, độ lệch chuẩn (tổng thể) 13,53, nên 48 có $z \approx 2{,}82$, chưa vượt 3.

“Không phải xui,” tôi nói, rồi viết lên bảng. Với $n$ giá trị và độ lệch chuẩn tổng thể, không điểm nào có $|z|$ vượt $\sqrt{n-1}$ (bất đẳng thức Samuelson). Với $n=9$, trần là $\sqrt{8}\approx 2{,}83$; dùng độ lệch chuẩn mẫu thì trần là $(n-1)/\sqrt{n}=8/3\approx 2{,}67$. Số 48 đã gần chạm trần. Với chín cửa sổ, ngưỡng 3 không bao giờ bị vượt, dù điểm lạ lớn đến đâu: chính nó nới rộng thước đo dùng để xét nó. Số `-20,11` ở bộ điền 0 không vướng trần này vì ô được chấm không nằm trong bảy cửa sổ làm baseline.

Chứng minh ngắn: đặt $d_i = x_i - \bar{x}$ và $S=\sum_j d_j^2 = n\sigma^2$. Vì $\sum_j d_j = 0$ nên $d_i = -\sum_{j\ne i} d_j$; bất đẳng thức Cauchy–Schwarz cho $d_i^2 \le (n-1)\sum_{j\ne i} d_j^2 = (n-1)(S-d_i^2)$. Chuyển vế được $n\,d_i^2 \le (n-1)S$, tức $|d_i|/\sigma \le \sqrt{n-1}$.

Cách thứ hai dùng trung vị và MAD, trung vị của các khoảng cách tuyệt đối tới trung vị:

$$
M_i = \frac{0{,}6745\,(x_i - \tilde{x})}{\mathrm{MAD}}
$$

với $x_i$ là số event của cửa sổ $i$, $\tilde{x}$ là trung vị của cả chuỗi. Sổ tay thống kê của NIST dẫn công thức này, gợi ý coi $|M_i| > 3{,}5$ là ngoại lai *tiềm năng*, và khuyên không mặc nhiên xóa nó. Ở chuỗi của Nam, trung vị là 5, MAD là 1, nên 48 có $M \approx 29{,}0$. Trung vị và MAD gần như không nhúc nhích khi thêm một điểm cực đoan, nên không có trần kiểu Samuelson.

Điểm số chỉ nói 48 nằm xa phần còn lại, không nói vì sao. Giả sử soát theo khóa dedup thấy 40 trong 48 dòng là bản phát lại của retry: còn 8 event, $M \approx 2{,}02$, và điểm lạ là lỗi đường truyền. Nếu 48 dòng đều có identity riêng, nó vẫn là câu hỏi về hành vi hay cấu hình. Thứ tự làm việc: giữ raw value, gắn cờ `outlier_candidate` kèm phương pháp và ngưỡng, kiểm bản trùng, đơn vị, parser và coverage, rồi mới quyết định sửa, loại khỏi phép fit hay giữ nguyên. Với bản nháp AEGIS, điều đó nghĩa là cửa sổ 48 còn nguyên trên bảng, có cờ, và chưa được dùng để định ngưỡng. MAD bằng 0 thì công thức không dùng được.

Huy gạch dưới chữ *tiềm năng*. “Với tôi, một cửa sổ vọt lên có thể chính là thứ phải xem. Đừng để bước làm sạch ăn mất nó.”

## Bảng thay đổi trước khi feature xuất hiện

Huy không gọi đây là incident. Anh yêu cầu mọi alert về sau hiện quality status cạnh feature. Nam nhận thiết kế bộ đếm cho received, parsed, rejected, late và quarantine. Phương giữ tham chiếu nguồn và nhóm bản trùng. Minh đổi nhãn “không có record” thành “chưa quan sát trong scope này”.

Đề xuất hiện tại chỉ là hợp đồng điều tra: các trường trạng thái đặt sáng nay phải đi cùng feature khi feature được tạo. Dedup window, độ đầy đủ của từng nguồn và người vận hành vẫn chưa chọn. Câu Minh để lại hôm qua, flow trông thiếu hay thừa thì contract có còn nói được lý do không, mới được trả lời một nửa: nó có chỗ ghi lý do, còn flow thật và record đến muộn trên pipeline thì chưa thử.

Trước khi Minh tạo baseline, tôi thêm một dòng vào sổ tay: feature nào cũng phải nói nó được xây từ bao nhiêu quan sát, qua chặng nào, phần thiếu và phần lặp nằm ở đâu. Sáng nay bảng chưa trả lời được câu đó.
