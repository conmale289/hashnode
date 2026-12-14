---
title: "Chương 12: Hợp đồng dữ liệu AEGIS"
datePublished: 2026-12-14T09:23:32.171Z
cuid: cmxn2f303000102qbabjd23fq
slug: ai-for-cybersecurity-son-45ch-v4-ch012
tags: ai, machine-learning, cybersecurity

---

Sáng thứ Hai, 11/5, Minh đặt ba tờ giấy lên bàn họp, nơi Nam, Phương, Linh và Huy đã ngồi sẵn. Mỗi tờ là một payload tổng hợp cậu in từ một nguồn giả lập. Cậu đã viết một bộ chuyển đổi cho ba nguồn ấy từ chiều thứ Sáu, sau buổi rà soát đánh giá. Chín giờ, lời nhắc Phương đặt hôm thứ Sáu kêu lên; hộp thư vẫn vậy: chủ tác vụ report-rerun chưa trả lời, metadata của lần export ngày 22/4 chưa về.

“Bộ chuyển đổi đã qua schema,” cậu nói. “Dashboard đủ dòng. Ta chạy baseline được chưa?”

Tôi nhìn bảng xanh trước, rồi nhìn payload gốc bên cạnh. Cùng tên `timestamp`: một dòng chú thích là lúc sự kiện xảy ra, dòng khác là lúc collector nhận được, dòng thứ ba là lúc hồ sơ được tạo. `confidence` ở bản thứ nhất là `source_asserted`; ở bản thứ hai là một số thập phân. `status=closed` một nơi nghĩa là case đóng, nơi khác nghĩa là parser đã đóng khung thông điệp.

“Qua lớp nào?” tôi hỏi. “Và đủ cho việc gì?”

Minh không trả lời ngay. Câu hỏi ấy nối thẳng với buổi đánh giá hôm trước: một con số đánh giá chỉ có nghĩa khi biết đại lượng cần ước lượng, thời điểm thông tin có sẵn, thực thể được đếm và nguồn gốc của dữ liệu. Nếu thứ Sáu chúng tôi còn cãi nhau về accuracy của một mô hình, thì hôm nay phải hỏi accuracy đó được tính trên những dòng nào, và ai đã quyết định dòng nào được vào.

## Bốn chiếc đồng hồ

Nam kéo ghế, mở bút. “Hôm thứ Sáu ta có `event_time`, `created_at`, `available_at` và `label_available_at`, thêm `ingest_time` khi dựng lại ba sự kiện ngày 22/4,” anh nói. “Ba tờ này ghi thêm `observed_at`. Nhiều khả năng đó là tên phía nguồn cho mốc mà contract của ta đặt là `observed_time` từ hôm 4/5; producer còn phải xác nhận.” Anh vẽ bốn mốc của một bản ghi lên một trục giả định, giờ tự đặt cho buổi sáng, không dính gì tới các mốc 09:00 của ngày 22/4.

`event_time` là lúc sự việc xảy ra theo nguồn ghi nhận; `observed_time` là lúc sensor hay collector nhìn thấy nó; `ingest_time` là lúc pipeline nhận; `available_at` là lúc bản ghi đã chuẩn hoá xong và một mô hình thật sự đọc được. Còn `created_at`, “lúc hồ sơ được tạo” trên tờ thứ ba, là mốc của hệ sinh ra hồ sơ; khi chưa biết hệ nào ghi, nó chưa thay được mốc nào trong bốn mốc kia và không lên trục này. Bốn mốc này gần nhau đến mức người ta dùng lẫn, cho tới ngày một hàng đợi tắc hay một máy lệch đồng hồ.

Lấy một bản ghi có sự kiện lúc 09:00, collector thấy lúc 09:03, pipeline nhận lúc 09:04, chuẩn hoá xong lúc 09:11, và một dự đoán có thời điểm cắt 09:05:

```text
giờ      09:00       09:03                           09:11
trục     E-----------O---I---|-----------------------A
                             ^ mốc cắt 09:05
E = event_time, O = observed_time, I = ingest_time (09:04), A = available_at
```

Ba mốc đầu nằm trước mốc cắt, mốc thứ tư nằm sau. Bản ghi mô tả quá khứ nhưng chưa phải thông tin có tại thời điểm dự đoán.

Với quy tắc hôm thứ Sáu, một bản ghi $r$ chỉ được dùng cho quyết định tại thời điểm cắt $T$ khi

$$
\mathrm{available\_at}(r) \le T.
$$

Minh gật. “Cái này em biết rồi.”

“Vậy bộ chuyển đổi của em lọc theo cột nào?” Nam hỏi.

Minh mở mã, cuộn một lúc. “Ba payload này không có `available_at`. Em lấy `event_time` thế vào cho dashboard có một cột thời gian.”

“Thế thì quy tắc nằm trên bảng, không nằm trong mã,” Nam nói. Phương thêm: “Nguồn không gửi thì để trống và ghi là trống. Đừng lấy mốc khác đắp vào.”

Chỗ thế cột ấy chính là rò rỉ thời gian nhóm đã gọi tên hôm thứ Sáu, chui lại qua cửa bộ chuyển đổi: không cột nhãn nào bị lộ, không lỗi nào được ném ra, chỉ điểm đánh giá có thể đẹp hơn mức đáng được.

“Thêm một bẫy nữa,” Nam nói. Anh viết mốc cắt đầy đủ là `09:05:00+00:00`, rồi viết dưới nó `08:58:00-01:00`. “Dòng này trước hay sau mốc cắt?”

“Trước,” Minh đáp ngay. “Tám giờ năm mươi tám.”

Nam gõ hai phép so vào máy. So như chuỗi ký tự, nó đứng trước mốc cắt, đúng như Minh nói. So như thời điểm, nó là 09:58 theo giờ chuẩn, muộn hơn mốc cắt 53 phút. Đây là ca Minh về sau đưa vào lab của cậu, dòng in ra là `as_text=True as_time=False`. Minh nhăn mặt: cậu đã đọc chữ số, không đọc múi giờ. Mọi phép so thời gian phải đọc ra thời điểm có múi giờ rồi mới so.

## Một chữ, nhiều trạng thái

Phương chỉ vào `confidence`. “Đừng gọi chuỗi đó là xác suất. Không có hiệu chuẩn thì `source_asserted` chỉ là trạng thái nguồn.”

Hiệu chuẩn ở đây có nghĩa cụ thể: trong những bản ghi được gán 0,9, khoảng chín phần mười phải đúng khi kiểm lại bằng một nhãn độc lập. Một nguồn gửi chữ “cao” hay số 0,9 theo quy tắc cứng chưa hứa điều đó. Cô mở bản nháp từ điển trường và đọc tên các cột: field, meaning, type, unit, time basis, allowed null, producer, availability, owner, version, privacy class. “Đổi tên `confidence` thành `evidence_status`,” cô nói, “có thể là sửa nghĩa, không phải sửa văn phong.”

Đúng lúc ấy Linh hỏi: “`entity_id=null` là chưa quan sát được, chưa nối được, hay bản ghi này không có thực thể?”

Huy nhìn bảng khối lượng việc. “Nếu bộ chuyển đổi biến cả ba thành một giá trị chung, analyst sẽ phải xem bao nhiêu hàng? Và mẫu số nào đang được tính?”

“Cột `coverage_state` từ hôm 4/5 và bảng mã hôm 5/5 vẫn giữ,” Phương nói. “Cổng chấm điểm chỉ cần một cách nhìn thô hơn, và phải nói nó ánh xạ về đâu.” Chúng tôi viết sáu trạng thái, gắn cho từng trường chứ không cho cả dòng:

| Trạng thái ở cổng | Nghĩa | Mã đã đề nghị hôm 5/5 |
|---|---|---|
| `null` | ô rỗng, chưa ghi lý do | `null_observed` nếu chính nguồn ghi rỗng; không thì chưa xác định |
| chưa rõ | có điều để biết, chưa xác định được là gì | chưa xác định |
| `not-observed` | không có quan sát nào về trường này | `not_collected`, `dropped_transport` hay mã khác tùy bằng chứng |
| không áp dụng | loại bản ghi này không có trường đó | `not_applicable` |
| `conflicted` | nhiều khẳng định không thể đúng cùng lúc | chưa có trong bảng mã, đề nghị thêm |
| `zero` | đã quan sát, giá trị bằng không | `0` |

“Câu thứ ba của em là `not_applicable`,” Phương nói với Linh. Gộp các trạng thái vào một ô làm tỷ lệ nhận đẹp hơn nhưng làm mất đúng câu hỏi người điều tra cần trả lời.

Hậu quả số học rất cụ thể. Giả sử năm máy, cần tính số lần đăng nhập thất bại trung bình. Ba máy quan sát được 0, 4 và 6. Một máy không gửi trường này. Một máy có hai nguồn mâu thuẫn. Trung bình trên phần quan sát được là

$$
\bar{x}_{\text{obs}} = \frac{0+4+6}{3} = 3{,}33.
$$

Nếu lấp hai ô trống bằng 0, ta được

$$
\bar{x}_{\text{lấp}} = \frac{0+4+6+0+0}{5} = 2.
$$

Con số sau không phải ước lượng thận trọng hơn. Nó là khẳng định rằng hai máy kia không có lần thất bại nào, một khẳng định không nguồn nào đưa ra. Con số đầu cũng không vô can: nó ngầm coi hai máy thiếu giống ba máy còn lại. Vì thế báo cáo đúng phải đi kèm cả hai phần: trung bình 3,33 trên 3 trong 5 máy.

## Hợp đồng dữ liệu trả lời bốn câu hỏi

Một schema nói bản ghi phải có hình dạng nào. JSON Schema cung cấp các từ khóa kiểm cấu trúc như `type`, `required`, `enum`, và đặc tả của nó nói thẳng rằng kiểm cấu trúc có thể chưa đủ để ứng dụng dùng đúng một số giá trị. Đồng hồ đúng, thực thể đúng, nguồn đáng tin hay bản ghi đủ làm feature đều nằm ngoài những từ khóa ấy.

Vì vậy, chúng tôi viết hợp đồng của AEGIS thành bốn lớp:

1. **Phong bì và cấu trúc:** định danh bản ghi, nguồn, phiên bản schema và payload; kiểm tra đọc được, trường bắt buộc, kiểu, tập giá trị cho phép và trường lạ.
2. **Ngữ nghĩa:** ý nghĩa, đơn vị, không gian tên thực thể, mốc thời gian làm chuẩn, độ sẵn sàng, ràng buộc giữa các trường và chính sách nhãn. Một bản ghi có thể đúng cấu trúc mà vẫn mâu thuẫn về nghĩa.
3. **Chất lượng và dòng dõi:** độ phủ nguồn, độ tươi, trùng lặp, đến muộn, đầy đủ nguồn gốc, phiên bản bộ biến đổi, phiên bản parser và lý do thiếu.
4. **Đủ điều kiện:** việc nào được nhận bản ghi, mẫu số là gì, và xử lý nào.

Phong bì có chuẩn sẵn cũng không xóa được lớp nào. CloudEvents bắt buộc bốn thuộc tính `id`, `source`, `specversion` và `type`; `specversion` là phiên bản của chính đặc tả CloudEvents, không phải của payload, còn schema của payload được chỉ riêng, ví dụ qua thuộc tính tùy chọn `dataschema`.

Sáu xử lý ở lớp bốn là đề nghị của chúng tôi, luôn gắn với một việc cụ thể:

| Xử lý | Nghĩa | Ai làm gì tiếp | Dùng cho việc đó? |
|---|---|---|---|
| `accept` | đủ cho việc này | không ai phải xem | có |
| `accept_with_limits` | đủ nếu ghi kèm phần thiếu | người đọc báo cáo thấy giới hạn | có, kèm giới hạn |
| `needs_review` | một người quyết được sau khi xem hay bổ sung | analyst xem, rồi chấm lại dòng | chưa |
| `quarantine` | trễ so với mốc cắt, hoặc mâu thuẫn | giữ riêng; chủ nguồn hay pipeline tìm nguyên nhân | không; dòng trễ không quay lại mốc cắt cũ |
| `reject` | sai cấu trúc | giữ bản gốc, ghi `parse_failed`, trả lỗi cho bên phát | không |
| `duplicate` | cùng khóa với dòng đã thấy | giữ tham chiếu, không đếm lần hai | không |

Luồng kiểm là:

```text
phong bì gốc, không sửa
        -> đọc cú pháp
        -> kiểm cấu trúc
        -> bản ghi chuẩn hóa + dòng dõi biến đổi
        -> kiểm ngữ nghĩa và bất biến
        -> báo cáo chất lượng
        -> quyết định đủ điều kiện theo từng việc
```

Mỗi bước giữ mã lỗi, phiên bản hợp đồng và tham chiếu về bản gốc. Qua lớp cấu trúc không được tự động biến thành đủ điều kiện chấm điểm.

Minh chỉ tờ thứ ba. “`status=closed` là chuỗi, nằm trong tập cho phép. Nó qua.”

“Qua lớp một,” Phương đáp. “Sang lớp hai em phải trả lời cái gì đã đóng: case hay khung thông điệp. Em không trả lời được thì dòng đó không được dùng làm ‘case đã đóng’.”

Điều kiện đủ vì thế phụ thuộc vào việc sử dụng. NIST AI RMF, một khung tự nguyện, nêu các kết quả cần đạt, trong đó mục đích sử dụng dự kiến, giới hạn hiểu biết của hệ thống và giới hạn khái quát hoá được ghi lại; chuyện biến các kết quả đó thành một cổng nhận bản ghi theo từng việc là thiết kế của chúng tôi, không phải điều khung ấy quy định.

Huy muốn biết khi một bản ghi phạm nhiều lỗi thì kết luận nào thắng. Tôi viết thứ tự ấy thành hàm, quy tắc đầu tiên khớp thì quyết định:

```text
decide(r, việc, khoá_đã_thấy):
    bắt buộc là chuỗi: source, event_id, event_time, available_at
    nếu một trường bắt buộc thiếu hoặc không phải chuỗi   -> reject
    nếu có failed_logins mà không phải số nguyên >= 0
       (chuỗi "7", True đều tính là sai)                  -> reject
    nếu (source, event_id) đã thấy                        -> duplicate
    ghi nhớ (source, event_id)
    nếu entity_state = conflicted
       hoặc available_at < event_time (so theo thời điểm) -> quarantine
    thiếu = entity trống hoặc failed_logins trống
    nếu việc = báo cáo nhìn lại:
        thiếu -> accept_with_limits, ngược lại -> accept
    nếu available_at > mốc cắt                            -> quarantine
    thiếu -> needs_review, ngược lại -> accept
```

Với cùng định nghĩa từng điều kiện và cùng thứ tự đọc dòng, hai người cài đặt độc lập sẽ ra cùng một kết quả. Thứ tự đọc có ý nghĩa: trong hai bản sao, dòng đến sau mới là `duplicate`. Ở mục sau, Minh chép đúng đoạn trên thành một hàm riêng để so với lab mười hai dòng.

Một chi tiết nhỏ Minh suýt bỏ qua khi tự viết hàm kiểm: trong Python, `True` cũng là một số nguyên. Nếu kiểm tra kiểu quá rộng, một cờ đúng sai sẽ trở thành “một lần đăng nhập thất bại”. Vì thế hàm có một ca thử riêng đưa `True` vào `failed_logins`, và ca đó phải ra `reject`.

### Một bản ghi đi qua hợp đồng

Phương dán lên bảng một bản ghi tự viết để cả nhóm cùng đi qua từng lớp; nó dùng tên trường nội bộ của bộ ví dụ, và ngày 12/12 trong đó là ngày giả định:

```text
{
  "event_id": "evt-17",
  "event_time": "2026-12-12T09:00:00Z",
  "available_at": "2026-12-12T09:11:00Z",
  "source": "gateway-feed",
  "schema_version": "1.0",
  "entity": {"namespace": "case", "id": null},
  "payload": {"severity": 3, "message": "connection reset"}
}
```

Đây là một hình dạng riêng, có `entity` và `payload` lồng nhau; nó không nằm trong lab mười hai dòng, nơi các trường nằm phẳng. Schema của nó, viết theo từ khóa JSON Schema:

```text
{"type": "object",
 "required": ["event_id", "event_time", "available_at", "source",
              "schema_version", "entity", "payload"],
 "additionalProperties": false,
 "properties": {
   "event_id": {"type": "string"},      "event_time": {"type": "string"},
   "available_at": {"type": "string"},  "source": {"type": "string"},
   "schema_version": {"enum": ["1.0"]},
   "entity": {"type": "object", "required": ["namespace", "id"]},
   "payload": {"type": "object", "required": ["severity"],
     "properties": {"severity": {"type": "integer", "enum": [1,2,3,4,5]}}}}}
```

Minh chạy ba bản ghi qua một bộ kiểm tối giản cậu tự viết, chỉ hiểu năm từ khóa đang dùng, không phải thư viện JSON Schema đầy đủ. `evt-17` qua. `evt-18`, bản sao mang `severity` là chuỗi `"3"` và thêm trường `debug`, bị chặn với hai mã `/payload/severity: type` và `/debug: additionalProperties`. `evt-19` qua schema dù `available_at` là 08:00, trước `event_time` một giờ. Schema này không so hai trường với nhau; lớp ngữ nghĩa phải làm việc đó.

Với `evt-17`, tại mốc cắt 09:05 thì `available_at` là 09:11; thực thể chưa được nối; `message` là văn bản tự do, và mọi trường một parser rút ra từ nó là diễn giải, không phải sự thật nền. Cách xử lý hợp lý trong ví dụ là `accept_with_limits` cho một báo cáo nhìn lại, nhưng `quarantine` cho việc chấm điểm đúng tại thời điểm. Cùng một bản ghi, hai việc, hai quyết định.

Nhãn cũng đi theo quy tắc hôm thứ Sáu: chưa có ở mốc cắt thì không thành âm tính chỉ vì sự kiện xảy ra trước đó. Một phiếu điều tra mở lúc 10:00 không cho hệ thống lúc 09:05 biết `evt-17` lành hay độc, nên pipeline đánh giá ghi mốc cắt, thời điểm nhãn có sẵn, phiên bản ánh xạ và mẫu số.

### Khi bản ghi chỉ là một dòng chữ

“Còn log không có trường nào thì hợp đồng kiểm cái gì?” Huy hỏi. Minh gõ bốn dòng tự đặt:

```text
09:00:10 auth: Failed password for u1
09:00:20 auth: Failed password for u1
09:00:30 auth: authentication failure; user=u1
09:00:40 auth: Accepted password for u1
```

và một biểu thức chính quy chỉ biết hai câu:

```text
^\S+ auth: (Failed|Accepted) password for (\S+)$

parse(raw):
    nếu raw khớp mẫu -> {raw, parser_version, state=parsed, outcome, user}
    ngược lại        -> {raw, parser_version, state=unparsed, outcome=trống, user=trống}
```

Lab in ra ba dòng `parsed`, dòng thứ ba `unparsed`, và số lần thất bại của `u1` đọc được là 2; khoảng 2 đến 3 chỉ đúng khi giả định mỗi dòng chưa đọc ứng với nhiều nhất một lần thử. Một dòng kiểu “message repeated N times” sẽ phá giả định ấy. Một parser lặng lẽ bỏ dòng không khớp sẽ báo đúng con số 2 và không để lại dấu vết gì rằng câu chữ đã đổi. Vì vậy hợp đồng cho dữ liệu phi cấu trúc giữ ba thứ: chuỗi gốc, phiên bản parser và trạng thái `unparsed`. Số dòng `unparsed` theo nguồn đi thẳng vào báo cáo chất lượng.

## Đem mười hai bản ghi ra thử

“Đừng chọn cấu hình xanh nhất,” Linh nói. “Ghi mẫu số, độ phủ, độ tươi, trùng lặp, đến muộn, tỷ lệ chưa nối được và khối lượng việc theo từng nguồn và nhóm.”

Minh chán cãi nhau bằng lời. Cậu viết một chương trình nhỏ bằng thư viện chuẩn của Python, chạy cục bộ trên một bộ mười hai bản ghi tự dựng từ hai nguồn `gateway` và `case`, rồi chạy lại lần hai để so từng byte; hai lần trùng khít. Lỗi được cấy có chủ ý, nên các con số dưới đây là hành vi của bộ quy tắc trên bộ ví dụ, không phải tỷ lệ lỗi của nguồn nào.

Bộ dữ liệu có: ba dòng sạch; một dòng đến lúc 09:11; một dòng thiếu thực thể và bản sao của chính nó; ba dòng thiếu thực thể khác; một dòng không quan sát được số lần thất bại; một dòng ghi số đó dưới dạng chuỗi `"7"`; một dòng có hai khẳng định thực thể mâu thuẫn. Mốc cắt là 09:05. Cùng mười hai dòng ấy được hỏi cho hai việc. Trạng thái thực thể trong bộ này chỉ nói về trường thực thể; dòng thiếu số lần thất bại không ghi lý do, nên số ấy chỉ là `null`.

Trước khi Minh bấm chạy, tôi chỉ lên bảng: “Theo đoạn mã mình vừa viết, giữa hai việc chỉ dòng đến muộn được đổi cách xử lý. Cậu chạy xem mã của cậu có nói thế không.”

| Xử lý | Báo cáo nhìn lại | Chấm điểm nghiêm tại mốc cắt |
|---|---:|---:|
| `accept` | 4 | 3 |
| `accept_with_limits` | 5 | 0 |
| `needs_review` | 0 | 5 |
| `quarantine` | 1 | 2 |
| `reject` | 1 | 1 |
| `duplicate` | 1 | 1 |
| Tổng | 12 | 12 |

Hàm Minh chép từ pseudocode cho ra đúng bảng này, không dòng nào lệch với lab ở cả ba lượt chạy. Dòng đến muộn được nhận cho báo cáo nhưng bị giữ lại khi chấm điểm. Dòng chuỗi `"7"` bị loại ở cả hai. Dòng mâu thuẫn bị cách ly ở cả hai. Tôi đoán sai: sáu dòng đổi cách xử lý, không phải một. Ngoài dòng đến muộn, năm dòng thiếu thực thể hay thiếu số lần thất bại được báo cáo nhận kèm giới hạn nhưng phải chờ người xem khi chấm điểm. Huy nhìn cột phải: năm dòng cần người xem trong số mười hai. “Lúc 3 giờ sáng,” anh nói, “năm trên mười hai là một ca trực không ngủ.”

## Bộ chuyển đổi làm xanh dashboard

Đó là lúc Minh nói ra phần còn lại về bộ chuyển đổi sáng nay. “Ngoài chỗ thế `event_time`, mã của em còn điền `unassigned` vào chỗ thiếu thực thể và điền 0 vào chỗ thiếu số lần thất bại. Vì vậy dashboard mới đủ dòng.” Cậu gọi đó là chế độ tương thích và chép hai phép điền ấy vào lab; chỗ thế cột thời gian thì lab không mô phỏng. “Trên mười hai dòng nó nhận thêm năm,” cậu nói, “độ phủ vẫn đủ, vì ô nào cũng có giá trị.”

Lab có một quy tắc báo động minh họa: một thực thể đạt tổng từ 10 lần thất bại trở lên. Huy khoanh tay. “Tôi cá là nó sẽ báo động một người không tồn tại.”

Minh chạy lại việc chấm điểm trên cùng mười hai dòng.

Gọi $N=12$ là số bản ghi đầu vào và $A$ là số được nhận. Tỷ lệ nhận và độ phủ thực thể là

$$
\text{tỷ lệ nhận}=\frac{A}{N},\qquad \text{độ phủ}=\frac{\#\{\text{dòng được nhận có thực thể do nguồn cung cấp}\}}{A}.
$$

Chế độ nghiêm, tức cột phải của bảng trên: $A=3$, tỷ lệ nhận $3/12 = 0{,}25$, độ phủ $3/3 = 1$. Chế độ tương thích: $A=8$, tỷ lệ nhận $8/12 \approx 0{,}667$. Nếu đếm mọi ô khác rỗng, độ phủ vẫn là $8/8 = 1$. Nếu chỉ đếm thực thể do nguồn thật sự cung cấp, độ phủ còn $4/8 = 0{,}5$. Trung bình số lần thất bại trên các dòng được nhận đi từ 3,33 xuống 2,75.

Minh đoán đúng một nửa: đếm ô thì độ phủ vẫn đủ. “Tỷ lệ nhận tăng gần ba lần,” Linh nói, “còn một nửa số dòng được nhận không biết thuộc về ai.” Tổng tỷ lệ có thể đẹp lên trong khi độ phủ và khối lượng điều tra xấu đi, khi giá trị mặc định che mất phần thiếu.

Điều tệ nhất nằm ở bước cộng theo thực thể. Ở chế độ nghiêm, không thực thể nào đạt. Ở chế độ tương thích, bốn dòng vô chủ với 3, 4, 3 và 2 lần dồn vào cùng một chiếc tên `unassigned`, thành 12, và hệ thống báo động một “người dùng” không tồn tại, đúng như Huy cá.

Minh im khá lâu. “Em tưởng mình đang làm cho pipeline đỡ gãy.”

“Em làm cho nó khỏi kêu,” Huy nói, không gay gắt. “Rồi nó kêu sai chỗ.”

Chiếc đồng hồ cũng cho một kết quả tương tự. Với người dùng `u1`, nếu lọc theo `event_time`, tổng số lần thất bại trước mốc cắt là 5. Nếu lọc theo `available_at`, tổng là 0, vì dòng mang 5 lần đó đến lúc 09:11. Một feature huấn luyện theo cách thứ nhất và phục vụ theo cách thứ hai sẽ cho mô hình hai thế giới khác nhau mà vẫn cùng một tên cột.

## Schema tiến hóa: đọc được chưa chắc hiểu đúng

Nam muốn đi tiếp. Anh đề xuất phiên bản hai thêm trường mới và khai giá trị mặc định. Trong Avro, hai chiều đọc khác nhau: bản đọc cũ bỏ qua trường mà bản ghi mới có thêm; còn bản đọc mới gặp dữ liệu cũ thiếu trường thì dùng mặc định, và báo lỗi nếu không có mặc định. Protobuf giữ trường chưa biết khi truyền bằng định dạng nhị phân, nhưng đánh mất chúng khi chuyển sang JSON hoặc khi mã chép từng trường sang thông điệp mới. Cả hai cơ chế trả lời câu hỏi đọc được hay không. Ý nghĩa, độ sẵn sàng hay không gian tên thực thể có giữ nguyên hay không là câu hỏi khác.

Để thấy khoảng cách đó, Minh dựng một cặp phiên bản. Cả hai đều có trường `timestamp` kiểu chuỗi. Phiên bản một ghi lúc sự kiện xảy ra, 09:00. Phiên bản hai ghi lúc pipeline nhận, 09:04. So kiểu dữ liệu không thấy khác biệt nào. So từ điển ngữ nghĩa thấy ngay mốc làm chuẩn đã đổi, và một cửa sổ kết thúc lúc 09:03 đếm được một sự kiện ở phiên bản một, không đếm được gì ở phiên bản hai. Nhưng lab chỉ thấy vì fixture khai mốc làm chuẩn của cả hai phiên bản. Nếu producer đổi mà không khai lại, từ điển cũng im. Khi đó phải bắt từ dữ liệu: gửi qua producer một sự kiện tổng hợp có giờ biết trước rồi so giờ trả về. Đó là việc của bộ ví dụ chuẩn, và chưa ai chạy nó trên nguồn thật.

Phương lập bảng đề xuất cho các loại thay đổi:

| Thay đổi | Có thể đọc? | Câu hỏi ngữ nghĩa còn lại | Cách xử lý |
|---|---|---|---|
| thêm `observed_at` | thường có thể | producer định nghĩa mốc nào, có đúng là `observed_time` không? | `needs_review` |
| thêm trường có mặc định | có thể | mặc định là quan sát hay điền thay? | `accept_with_limits` |
| đổi tập giá trị chữ thành số | tùy consumer | miền và thứ tự có giữ nghĩa? | `quarantine` |
| đổi nghĩa của `timestamp` | có thể | lúc xảy ra hay lúc nhận? | `needs_review` |
| đổi không gian tên `entity_id` | có thể | phạm vi khóa và phiên bản ánh xạ? | `quarantine` |

Một phép kiểm hợp đồng phải chạy bộ ví dụ chuẩn của cả hai phiên bản, so đầu ra đã chuẩn hóa, kiểm điều consumer đang trông đợi, rồi mới bàn ngày ngừng hỗ trợ và đường quay lui.

“Sao không dùng luôn chuẩn có sẵn cho đỡ phải tự viết nghĩa?” Nam hỏi. Phương mở ghi chú. Kho JSON Schema của STIX tự ghi rằng schema của họ không đủ để kết luận một đối tượng STIX 2.1 là hợp lệ, ví dụ không kiểm được `modified` phải không sớm hơn `created`. Quy ước ngữ nghĩa của OpenTelemetry cho tên chung của thao tác và dữ liệu; dùng đúng tên không chứng minh sensor đã phủ đủ. “Mượn được từ vựng,” cô nói, “không mượn được câu trả lời nguồn của mình ghi mốc nào.”

Nam còn một lab cũ hơn, năm bản ghi tự dựng, thư viện chuẩn, hai lần chạy giống hệt. Ở phiên bản hai, ba bản ghi cũ thành “hợp lệ” vì được điền `confidence` bằng 0,9; phiên bản một nhận 3 và loại 2, còn phiên bản ba đòi `severity` là chữ trong khi dữ liệu vẫn mang số nên không nhận bản ghi nào. Linh khoanh số 0,9. “Ai chọn số này?” “Tôi gõ tay,” Nam đáp. Một hằng số gõ tay đã làm ba bản ghi qua cửa; nó không cho biết thêm trường nào là an toàn.

## Ba tờ giấy chưa nói điều gì

Về các nguồn, thứ duy nhất trong tay vẫn là ba tờ giấy của Minh: cùng tên trường, khác chú thích. Dashboard đủ dòng thì một phần đã rõ, do bộ chuyển đổi điền vào; còn vì sao ba nguồn lệch nhau thì chưa. Chúng tôi ghi các cách giải thích kèm phép phân biệt cho từng cách, tất cả chưa chạy trên producer thật:

| Nếu nguyên nhân là | Phép phân biệt | Kết quả sẽ ủng hộ nó |
|---|---|---|
| lỗi cú pháp, kiểu | kiểm cấu trúc trên bản gốc, trước bộ chuyển đổi | phần lệch bị loại ngay ở lớp một |
| khác nghĩa | gửi sự kiện tổng hợp giờ biết trước qua từng nguồn | qua cấu trúc nhưng trả về mốc khác |
| mặc định che phần thiếu | chạy lại chế độ nghiêm và tương thích | tỷ lệ nhận và độ phủ do nguồn tách nhau |
| đổi phiên bản | bộ ví dụ chuẩn trên hai phiên bản | đầu ra chuẩn hoá khác nhau |
| mất, trễ, trùng | báo cáo theo nguồn và cửa sổ | schema xanh, số đến muộn hay trùng tăng |

Nhiều nguyên nhân có thể chồng nhau, nên mỗi lần chỉ đổi một biến. Mười hai dòng tự dựng cho thấy cơ chế có thể xảy ra; chúng không cho biết nó đang xảy ra ở đâu.

## Ba câu hỏi ngày 22/4 vẫn không có chỗ đặt

Trước khi ký, tôi bảo Phương thử chính bảng bốn lớp lên bản ghi mà cả nhóm thuộc lòng: dòng export S3 của gateway. Không cần dữ liệu mới, chỉ cần đọc lại những gì đã biết từ cuối tháng 4.

Cô điền từng cột. Cấu trúc: đủ, dòng có token `tok-4471`, mã trả lời 200, kích thước 2,1 MB, mốc sự kiện 09:02:00, trễ 5 giây. Ngữ nghĩa: đủ để đặt lời gọi lên dòng thời gian. Chất lượng: đồng hồ gateway đã kiểm ngày 30/4, lệch dưới 1 giây. Rồi cô dừng ở lớp cuối.

“Đủ điều kiện cho việc dựng dòng thời gian thì có,” cô nói. “Cho câu hỏi phạm vi dữ liệu thì không, và không có bộ chuyển đổi nào cứu được.”

| Câu hỏi của vụ | Bản ghi hiện có | Còn thiếu gì | Xử lý cho câu hỏi ấy |
|---|---|---|---|
| Dữ liệu nào đã ra? | 200, 2,1 MB ở gateway | nội dung hoặc định danh tập dữ liệu, số dòng | `needs_review`: chờ metadata export |
| Lời gọi đi từ kết nối nào sau NAT? | địa chỉ `203.0.113.40` | cổng nguồn: ở gateway là `không thu` | `needs_review`: phải tìm ở nguồn khác |
| Đăng nhập S1 có dẫn tới lời gọi bằng token không? | `tok-4471` ở gateway; tài khoản `svc-report` ở bản ghi cấp token | Logon ID (S1 tới tiến trình) và cổng nguồn ở máy trạm (tiến trình tới lần xin token) | `needs_review`: chờ đội máy trạm |

Dòng thứ ba không đòi một “mã phiên” trong token: token cấp theo client credentials không mang mã phiên nào nối về S1, điều ấy đã rõ từ hôm xem bản ghi cấp. Cổng nguồn phía máy trạm và Logon ID cũng không phải ý mới. Minh đã gửi hai câu đó, cùng câu hỏi đồng hồ EDR, cho đội máy trạm từ hôm 4/5, và chưa có hồi âm.

Minh nhìn cột thứ ba khá lâu. “Nếu hợp đồng này có trước ngày 22 thì nguồn đã phải gửi những thứ đó.”

“Hợp đồng không tạo ra dữ liệu đã không được ghi,” Phương nói. “Nó chỉ làm cho chỗ trống có tên, để lần sau nguồn biết phải gửi gì.” Một bản ghi qua hết lớp cấu trúc vẫn có thể không trả lời được câu hỏi mà vụ việc cần; điều kiện đủ phải được định nghĩa theo câu hỏi, không theo bản ghi.

Không ô nào trong bảng nghiêng về H1, việc hợp lệ chạy qua tác vụ đặt sẵn, hay H3, máy trong bị chiếm. Phương bổ sung các trường này vào những câu đã gửi: chủ tác vụ (lần chạy 22/4 có phiếu không), dịch vụ báo cáo (định danh tập dữ liệu và số dòng), đội gateway (hai câu cũ, thêm câu còn nguồn nào giữ cổng nguồn) và đội máy trạm (nhắc lại thư 4/5).

## Quyết định AEGIS

Minh xóa dòng “qua schema thì nhận”. Thay vào đó cậu ghi: bản gốc đi cùng bản chuẩn hóa; từ điển ngữ nghĩa có chủ sở hữu, phiên bản và độ sẵn sàng; các trạng thái thiếu không được tự hợp nhất; chế độ nghiêm và chế độ tương thích phải báo cùng một phần thiếu; báo cáo chất lượng có mẫu số và khối lượng việc; mọi thay đổi schema đi qua bộ ví dụ chuẩn, phép kiểm với consumer, lịch ngừng hỗ trợ và đường quay lui.

Về cách đánh giá chính hợp đồng này, Linh đề nghị đừng đo bằng tỷ lệ nhận. Với mỗi việc và mỗi nguồn, ghi đủ sáu ô xử lý, độ phủ theo thực thể do nguồn cung cấp, số dòng đến muộn và số giờ analyst cho hàng chờ. Với mỗi quy tắc, giữ ít nhất một ví dụ phải qua và một ví dụ phải bị chặn, để một lần sửa mã không lặng lẽ mở cửa. Cách này vẫn có giới hạn: bộ ví dụ chỉ bắt được những kiểu hỏng mà ai đó đã nghĩ tới. Một producer đổi đơn vị từ giây sang mili giây, giữ nguyên tên và kiểu, sẽ lọt qua kiểm kiểu; bất biến về miền giá trị chỉ bắt được khi số mới vượt ra ngoài miền.

Tôi ký vào bản thiết kế với một điều kiện: AEGIS V0 chỉ đọc dữ liệu và ghi lại cách xử lý đề xuất cho từng dòng; nó không tự sửa bản ghi, không tự chọn chính sách, không đưa mô hình vào dùng, không bật cảnh báo hay hành động ứng phó, và chữ `accept` không phải là phê duyệt schema hay chấp nhận rủi ro. Anh Tuấn không có mặt, nên không có phê duyệt quản trị nào được ghi thêm.

Minh viết câu hỏi ở cuối bảng: “Ai sở hữu nghĩa của trường khi producer và consumer bất đồng?” Phương nói người phát dữ liệu định nghĩa, người dùng dữ liệu được quyền từ chối, và cả hai phải ký vào cùng một phiên bản từ điển. Quy tắc hôm 4/5 đã nói đổi nghĩa hay đơn vị của trường cũ thì tăng phiên bản chính; Nam bảo nếu lần nào tăng cũng phải đủ hai chữ ký thì mất cả tuần. “Một tuần,” Huy đáp, “so với một quý đuổi theo người dùng tên `unassigned`.” Không ai thắng hẳn. Họ giữ quy tắc phiên bản cũ; việc còn phải viết là ai ký cho phiên bản chính, và làm sao phát hiện một lần đổi nghĩa mà không ai khai.

Huy thêm một dòng vào bảng: “Lần tới báo cả độ phủ lẫn số bản ghi analyst phải xử lý.”

Đến trưa, thư nhắc của Phương vẫn chưa có hồi âm. Minh gom bảng lại và hỏi bước tiếp theo. Những dòng đã qua hợp đồng cho chấm điểm, cậu muốn biến mỗi phiên thành một hàng số để so với nhau, giữ nguyên các ô chưa rõ và `conflicted` thay vì lấp. “Tối nay em thử,” cậu nói. Tôi bảo cậu cứ thử, miễn cột nào cũng mang theo mốc sẵn sàng của nó.
