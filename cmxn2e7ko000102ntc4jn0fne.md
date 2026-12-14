---
title: "Chương 6: Bản đồ dữ liệu đầu tiên"
datePublished: 2026-12-14T09:22:51.470Z
cuid: cmxn2e7ko000102ntc4jn0fne
slug: ai-for-cybersecurity-son-45ch-v4-ch006
tags: ai, machine-learning, cybersecurity

---

8:30 sáng thứ Hai, 4/5. Chủ tác vụ report-rerun nghỉ phép tới hôm nay; hộp thư chưa có gì từ người đó. Dịch vụ báo cáo hẹn trả metadata export trong ngày làm việc đầu tiên, tức hôm nay; thư cũng chưa tới. Mật khẩu `svc-report` thì Nam đã đổi chiều 1/5, sau khi đội máy trạm xuất bản sao tác vụ.

Nam và Huy ngồi sẵn ở bàn họp, Linh kéo ghế xuống cuối bàn, Phương trả thư ở bàn bên. Minh xoay laptop về phía tôi. Trên màn hình là bản nháp data contract, tức bản quy định mỗi trường dữ liệu tên gì, nghĩa gì và được phép trống khi nào. Cậu nhận làm sau buổi ca trực lễ, và mặt sau tờ in hôm nọ đã thành bảng.

“Từ hôm 28 em biết dashboard sắp theo ingest time, còn hiệu hai mốc thì trộn thời gian chờ với lệch đồng hồ,” cậu nói. “Cái em chưa biết là contract ghi ‘tin được đồng hồ này tới đâu’ và ‘dòng này nối được với dòng kia bằng gì’ vào trường nào.”

“Vậy hôm nay làm đúng hai việc đó,” tôi nói, rồi ghi lên bảng ba câu hỏi: ai tạo ra giá trị này, biến đổi nào đã chạm vào nó, và nó đủ chắc để so với giá trị nào khác.

## Mốc này của ai

Hai mốc thì cả nhóm đã quen: giờ sự việc theo nguồn khai và giờ kho nhận. Hôm nay thêm mốc ở giữa, lúc collector, chương trình đi gom log, nhìn thấy dòng đó. OpenTelemetry gọi mốc đầu là Timestamp, mốc giữa là ObservedTimestamp. Elastic Common Schema (ECS) cũng tách ba mốc (@timestamp, event.created, event.ingested) và chỉ nêu thứ tự của chúng như điều kỳ vọng “trong điều kiện bình thường”. Nạp bù dữ liệu cũ (backfill), phát lại (replay) hay đồng hồ lệch đều làm thứ tự ấy đảo được.

Nam chỉ vào dòng ingest_time trên màn hình. “Tôi gặp hoài: agent chỉ đóng đúng một mốc, lúc nó đọc được dòng log. Có loại còn lấy mốc đó đè lên khi không đọc nổi giờ của nguồn. Một năm sau có người đổi nhãn nó thành ingest_time cho khớp dashboard.”

“Vậy agent chỉ đóng một mốc thì đừng gọi mốc đó là giờ kho,” tôi nói. Minh ra bảng vẽ ba cột, mỗi mốc kèm chủ của nó:

```text
NGUỒN PHÁT               COLLECTOR              KHO TRUNG TÂM
đồng hồ nguồn            đồng hồ collector      đồng hồ kho
source_time_raw          observed_time          ingest_time
timezone_or_offset
      |
      |  parser + transform_version (ghi kèm parse_status, source_ref)
      v
event_time_utc   (giá trị dẫn xuất, không thay bản gốc)
```

Ba cột đứng riêng: không mốc nào được tính ra từ mốc kia. Mũi tên duy nhất đi từ chuỗi giờ của nguồn và offset, tức độ chênh so với UTC, tới giá trị đã quy đổi.

### Chuỗi đọc được chưa phải đồng hồ đúng

“Nguồn ghi đúng định dạng là tin được chứ anh?” Minh hỏi. Chưa. RFC 3339 chỉ quy định cách viết một mốc: ngày, giờ, rồi `Z` cho UTC hoặc offset như `+02:00`. Syslog theo RFC 5424 cho bên gửi tự khai thêm phần timeQuality, rằng đồng hồ của nó có đang đồng bộ không. Đó là lời khai, không phải phép đo.

Quy đổi offset cũng vậy. `10:02:00+02:00` và `08:02:00Z` là cùng một mốc, nhưng phép đổi không sửa một đồng hồ chạy nhanh hai phút. Phép trừ ingest cho event time cũng không tự tách lệch đồng hồ khỏi thời gian chờ. 120 giây của S2 chỉ gỡ được nhờ hai thứ nằm ngoài phép trừ: nhật ký đồng bộ giờ của resolver và nhật ký forwarder, Nam đưa ra hôm 30.

“Thế cột độ tin phải ghi cả *ai nói* lẫn *đo lúc nào*,” Minh nói. Cậu gõ bốn trường: `clock_status`, `clock_bound` (sai tối đa bao nhiêu), `clock_basis` (căn cứ: nguồn tự khai, nhật ký đồng bộ đã xem, hay không có gì) và `clock_checked_at` (khoảng giờ mà nhật ký đó phủ). Nghĩ thêm, cậu nhân bộ ấy lên ba lần, mỗi mốc một bộ, vì ba đồng hồ là của ba chủ. Không biết múi giờ thì để trống, không đoán từ IP hay vị trí văn phòng.

## Schema và phép biến đổi có thể kiểm toán

Schema đặt tên và kiểu cho các trường. Có những schema làm sẵn: Open Cybersecurity Schema Framework (OCSF) 1.4.0 chẳng hạn có `time` đã chuẩn hóa, `raw_data` giữ dữ liệu như nhận từ nguồn, và ghi phiên bản schema trong `metadata`. Dùng nó không làm đồng hồ đúng hơn, bản ghi đủ hơn hay máy được nhận diện chính xác hơn. Vì vậy bản nháp giữ `source_ref` (con trỏ về bản ghi gốc), chuỗi gốc được phép giữ, và phiên bản phép biến đổi.

Để Minh thấy việc làm sạch đổi nghĩa thế nào, tôi bịa hai dòng từ hai nguồn khác schema, không dính gì tới vụ:

```text
A (đăng nhập):  ts=15/01/2026 15:02:00  tz=+07:00  user=svc-demo  result=0
B (API):        time=2026-01-15T08:02:03Z  client_id=svc-demo  status=200
tài liệu nguồn A: result=0 nghĩa là thành công; tz là offset của ts
```

| Dòng, phiên bản | event_time_utc | Chủ thể | Kết quả | parse_status |
|---|---|---|---|---|
| A, v1 | `15:02:00Z` | `account=svc-demo` | `0` | `ok` |
| B, v1 | `08:02:03Z` | `account=svc-demo` | `200` | `ok` |
| A, v2 | `08:02:00Z` | `user_account:svc-demo` | `success` | `ok` |
| B, v2 | `08:02:03Z` | `oauth_client:svc-demo` | `success` | `ok` |

Bản v1 bỏ qua trường `tz`, nên lời gọi API hiện ra trước lần đăng nhập gần bảy giờ. Nó còn đổ `user` và `client_id` vào một cột `account`, thế là phép join bằng nhau tự nối hai thứ mà đồ thị của Minh hôm 30 đã ghi *không có khóa nối*. Cả hai dòng vẫn `ok`: trạng thái đó chỉ nói parser đọc được. Bản v2 sửa giờ, tách loại chủ thể, dịch mã kết quả theo bảng của từng nguồn, và không ghi đè dòng v1; mỗi kết quả mang `transform_version` và `source_ref` của nó.

“Còn event ID?” Minh hỏi.

“Nguồn có ID với nghĩa rõ thì giữ cả không gian tên của nó. Ta tự sinh thì ghi cách sinh. Hai dòng giống timestamp và message chưa phải một event. Chưa phân biệt được gửi lại (retry) với hai việc độc lập thì ghi *duplicate candidate*, đừng xóa.”

## Năm dòng thử

Minh mở bộ kiểm cậu viết, chạy trên năm dòng cố định trong script (bộ dữ liệu thử này sau đây gọi là fixture). Ngày 1/6 trong đó là ngày giả tùy ý, không phải ngày nào của vụ. Phần cậu muốn tôi xem là chỗ quy đổi:

```python
def normalize_utc(value):
    parsed = datetime.fromisoformat(value.replace("Z", "+00:00"))
    if parsed.tzinfo is None:
        raise ValueError("timezone offset required")
    return parsed.astimezone(timezone.utc)
```

```text
python3 -I -B artifacts/event_time_quality_lab_v2.py
```

“Bản đầu em ghi đè giá trị UTC lên chuỗi gốc, offset `+02:00` mất luôn,” cậu nói. “Bản này giữ `event_time` nguyên văn, thêm `event_time_utc`, và sắp theo kiểu thời gian chứ không theo chuỗi.” Bộ kiểm đòi event_id, source, event_type, event_time, ingest_time. Ba dòng qua; một dòng sai cú pháp thời gian và một dòng thiếu event_id bị từ chối với lỗi riêng.

| Record | Event-time sau quy đổi UTC | Ingest-time |
|---|---|---|
| syn-001 (nguồn ghi `10:02:00+02:00`) | 08:02:00 | 08:05:00 |
| syn-002 | 08:03:00 | 08:03:30 |
| syn-003 | 08:04:00 | 08:04:10 |
| syn-004 | bị từ chối: event_time sai cú pháp | 08:06:00 |
| (thiếu event_id) | 08:07:00 | 08:07:05 |

Theo event_time, thứ tự là syn-001, syn-002, syn-003; theo ingest_time là syn-002, syn-003, syn-001. “Em đặt giờ để nó đảo,” Minh nói trước khi ai kịp khen. Đúng vậy: bài này kiểm bộ kiểm, không phát hiện gì về thế giới. Hai dòng bị loại không vào phép sắp nhưng vẫn phải hiện trong báo cáo chất lượng.

### Khi thời gian chỉ xác định được một khoảng

Nam muốn một danh sách: “Ca trực cần một thứ tự để bắt đầu. Sort theo lúc kho nhận thì ai cũng mở cùng một dòng đầu.” Huy đáp: “Được cho bàn giao. Nhưng ba giờ sáng người ta sẽ đọc nó thành thứ tự hành vi.”

Với giờ khai báo $e$ và sai số tối đa $u$ so với cùng một chuẩn, A chắc chắn trước B khi

$$
e_A + u_A < e_B - u_B
$$

Lấy syn-001 và syn-002, gán thêm sai số tôi đặt là ±2 s và ±1 s: 08:02:02 đứng trước 08:02:59, so được. Nếu sai số của syn-001 là ±90 s thì khoảng của nó kéo tới 08:03:30, chồng lên syn-002, và thứ tự trở lại chưa xác định. Khi hai khoảng giao nhau, hoặc một bên không có sai số nào để khai, dữ kiện đó không quyết định được thứ tự. Đây là thứ tự bộ phận: có cặp so được, có cặp không. So được hay không là chuyện của *hai* bản ghi, không phải tính chất của một bản ghi.

Minh sửa bản nháp. Quy tắc sắp mặc định, `sort_rule`, là ingest time rồi event ID để phá hòa. Cạnh đó, `ordering_status` của mỗi dòng ghi kết quả so với dòng liền trước theo thứ tự hiển thị, kèm ID dòng ấy: trước, sau, hay chưa xác định.

### Muộn so với cái gì

Rule hôm 1/5 đã buộc cả nhóm định nghĩa *bản ghi trễ*: tới sau khi cửa sổ thời gian chứa nó đã đóng. Hệ xử lý luồng đóng cửa sổ bằng watermark $W$, một mốc tuyên bố rằng không còn event nào có timestamp nhỏ hơn hoặc bằng $W$ sẽ đến. Apache Flink, một hệ như thế, có chiến lược tính $W$ từ timestamp lớn nhất đã thấy, trừ đi một khoảng lệch thứ tự cho phép $B$ do người cấu hình chọn. Mã nguồn bản 1.20 trừ thêm 1 ms: $W = t_{max} - B - 1\,\text{ms}$.

Một bản ghi có timestamp không lớn hơn $W$ là *đi sau watermark*, nhưng chưa chắc bị bỏ. Flink chỉ bỏ nó khỏi một cửa sổ khi cửa sổ ấy đã bị $W$ vượt qua, cộng cả allowed lateness, khoảng ân hạn cấu hình thêm sau giờ đóng. Với cửa sổ trượt, một bản ghi nằm trong nhiều cửa sổ chồng nhau, nên nó có thể lỡ cửa sổ cũ mà vẫn vào cửa sổ mới hơn.

Lấy lại ví dụ giả định của rule: đăng nhập 09:00, export 09:02:03, cửa sổ tới 09:10, $B$ = 120 giây. Giả sử một nguồn khác đã đẩy $t_{max}$ tới 09:05:00 trước khi export tới. $W$ là 09:02:59,999: bản ghi export đi sau watermark, nhưng cửa sổ chưa đóng, nên vẫn được tính.

Với ba dòng hợp lệ của fixture, nạp theo thứ tự ingest và giả sử $W$ cập nhật sau từng dòng: khi syn-001 (08:02:00) tới, $t_{max}$ đã là 08:04:00. $B$ = 60 giây cho $W$ = 08:02:59,999, syn-001 đi sau nó; $B$ = 150 giây cho 08:01:29,999, không. Với $B$ = 60 giây và cửa sổ một phút [08:02, 08:03) thì syn-001 lỡ; với cửa sổ năm phút [08:00, 08:05) thì nó vẫn vào kết quả. Khi nhiều nguồn chạy song song, nguồn chậm nhất giữ watermark lại.

Chờ lâu hơn cho thêm cơ hội nhận dòng đảo thứ tự, đổi lại kết quả ra muộn hơn và hệ phải giữ nhiều dữ liệu dở dang hơn. Apache Beam, một công cụ cùng loại, cũng nói rõ watermark ước đoán vẫn có thể bị dữ liệu muộn đi sau. Không cách nào phục hồi một bản ghi chưa từng được thu, hay sửa một đồng hồ lệch.

Huy hỏi: số đếm của một cửa sổ đổi sau khi ca trực đã đọc thì ai chịu trách nhiệm. Anh Tuấn, lúc này đã gọi vào loa trên bàn, không chọn con số $B$: “Cho tôi biết ai cần kết quả nhanh, sửa lại thì hậu quả gì, và ai chấp nhận cách xử lý bản ghi đến muộn.” Cách xử lý bản ghi muộn để mở. Một đợt đứt của forwarder không đại diện cho độ trễ thường ngày, nên không lấy nó để chọn $B$.

### Thứ tự lạ: kiểm cái gì

Nam viết bốn giả thuyết, mỗi cái một phép kiểm:

- Đồng hồ lệch: nhật ký đồng bộ giờ của nguồn, hoặc khai báo kiểu timeQuality.
- Hàng đợi hay retry: mốc của từng chặng, độ dài hàng đợi, bộ đếm retry.
- Parser hay chuẩn hóa: chạy lại đúng `transform_version` đã ghi trên chuỗi gốc rồi so với giá trị đã lưu.
- Trùng hay phát lại: cùng event_id hoặc số thứ tự (sequence) của nguồn trong cùng không gian tên. Bản phát lại có thể mang ID mới, khi đó so source_ref và nội dung, và chỉ gắn *duplicate candidate*.

Minh chỉ lại dòng A của tôi. “Chạy lại v1 thì ra đúng `15:02:00Z`, khớp giá trị đã lưu. Phép kiểm này cho qua một giá trị sai.”

“Đúng, nên còn bước sau: so kết quả với tài liệu của nguồn. `15:02` ở `+07:00` phải là `08:02Z`.” Chạy lại chỉ bắt được chỗ giá trị lưu không do quy tắc ấy sinh ra. Chuỗi gốc khác giá trị chuẩn hóa là chuyện bình thường; khác với quy tắc nguồn công bố mới đáng nghi.

Rồi cậu thay danh sách tên trường bằng một bảng, vì một cái tên chưa nói được kiểu, bắt buộc hay không, và được phép nhận giá trị nào:

| Trường | Kiểu, bắt buộc | Giá trị hoặc nghĩa |
|---|---|---|
| `source_ref` | chuỗi, bắt buộc | con trỏ tới bản ghi gốc |
| `source_time_raw`, `timezone_or_offset` | chuỗi, khi nguồn có | nguyên văn |
| `event_time_utc` | thời điểm, tùy | dẫn xuất; trống nếu không biết offset |
| `observed_time` | thời điểm, tùy | giờ collector |
| `ingest_time` | thời điểm, bắt buộc | giờ kho |
| bộ `clock_*`, mỗi mốc một bộ | tùy | `clock_status`: `synced`, `unsynced`, `unchecked` |
| `parse_status` | bắt buộc | `ok`, `failed` |
| `schema_version`, `transform_version` | chuỗi, bắt buộc | phiên bản contract và phép biến đổi |
| `join_keys` | danh sách, tùy | mỗi khóa: loại, không gian tên, giá trị, mạnh hay yếu |
| `coverage_state` (theo từng trường) | bắt buộc | có, nguồn không có, chưa biết, parse hỏng, bị che, không thu, bị lấy mẫu, không áp dụng |
| `ordering_status` | theo cặp, tùy | trước, sau, chưa xác định; kèm ID dòng đem so |

“Sau này đổi thì sao?” Huy hỏi. Minh ghi dưới bảng: thêm một trường không bắt buộc thì tăng phiên bản phụ; đổi nghĩa hay đơn vị của trường cũ thì tăng phiên bản chính, và bản ghi cũ giữ nguyên số phiên bản của nó.

## Bản đồ trên chính vụ của mình

Trước khi điền, tôi đính chính một câu của chính mình hôm 1/5. Tôi đã nói trên `WS-0417` có sẵn hai thứ để mượn: mật khẩu tài khoản và mã bí mật của client. Mật khẩu thì nằm trong tác vụ. Còn mã bí mật trên máy ấy là điều chưa phép kiểm nào thấy. Nó chỉ suy ra từ việc lần xin token nhiều khả năng đi từ `.23`, nên chỉ được ghi là *có thể có một bản sao, chưa kiểm*.

“Giờ điền cho ngày 22,” tôi nói. “Bắt đầu từ một dòng có thật trong hồ sơ.”

Phương đọc lại bản ghi cấp token nhận hôm 30. Minh gõ nó thành hai nửa, giữ nguyên nửa trên, chỉ trích các trường cần:

```text
gốc (trích): time=2026-04-22T09:01:50+07:00  client_id=svc-report
            jti=tok-4471  source_ip=203.0.113.40
chuẩn hóa:  event_time_utc = 2026-04-22T02:01:50Z
            chủ thể  = oauth_client:svc-report
            join_keys = (jti, bên cấp token, tok-4471, mạnh)
                        (địa chỉ NAT, mạng văn phòng, 203.0.113.40, yếu)
```

`jti` là mã riêng của token, gateway ghi lại nguyên văn khi token được dùng, nên là khóa mạnh. Địa chỉ NAT thì cả văn phòng dùng chung. Tên máy cũng phải chuẩn hóa: NAT viết `198.51.100.23`, EDR viết `WS-0417`. Nối hai cách viết ấy bằng bảng cấp phát địa chỉ *của ngày 22*, bảng Nam đã tra hôm 30; còn `198.51.100.31` chưa có tên máy trong những gì nhóm đang giữ. Nam ghi việc tra địa chỉ ấy trên cùng bảng ngày 22 vào phần còn mở của mình; thư sắp gửi đội máy trạm không hỏi về máy đó. Rồi cả nhóm điền tiếp, mỗi nguồn đã chạm tới S1–S3 một hàng, ô đồng hồ chỉ ghi cái đã có người xem:

| Nguồn | Mốc đang có | Đồng hồ (kiểm 30/4) | Khóa hoặc thực thể | `transform_version` |
|---|---|---|---|---|
| Hệ xác thực (S1) | đăng nhập 09:00:00, trễ 4 s | lệch dưới 1 s | tài khoản, máy; Logon ID chưa xin được | chưa ghi |
| Resolver (S2) | truy vấn 09:01:00, trễ 120 s | quanh −0,4 s | địa chỉ máy, tên được hỏi | chưa ghi |
| Log cấp token | 09:01:50 | lệch dưới 1 s | client_id, jti, địa chỉ NAT | chưa ghi |
| Gateway (S3) | export 09:02:00, trễ 5 s | lệch dưới 1 s | jti, địa chỉ NAT; không cổng nguồn | chưa ghi |
| Nhật ký NAT | `.23` 09:01:49, `.31` 09:01:58 | chưa ghi | địa chỉ và cổng trong, ngoài | chưa ghi |
| EDR của `WS-0417` | 09:00:00 tới 09:02:03 | chưa kiểm | tài khoản, tiến trình, máy | chưa ghi |
| Flow `.23` tới gateway | 09:01:49 tới 09:02:03 | chưa ghi | địa chỉ, cổng, giao thức | chưa ghi |

Cột cuối trống cả bảy hàng: chưa nguồn nào cho biết bản ghi của nó qua parser phiên bản nào.

Minh dừng ở hàng NAT, ngón tay đặt trên chữ *chưa ghi*. “Anh ơi, câu ‘lần xin token nhiều khả năng đi từ `WS-0417`’ đứng trên hàng này.”

Cậu lên bảng viết lại lập luận chiều 30. Token được cấp lúc 09:01:50 theo đồng hồ phía cấp, sai dưới 1 giây, tức giờ thật nằm giữa 09:01:49 và 09:01:51. NAT ghi `.23` mở kết nối lúc 09:01:49, *trước* lúc cấp, và `.31` lúc 09:01:58, *sau* lúc cấp. “Không phải một phép so. Hai. Muốn gán cho `.23` thì nó phải mở trước, và `.31` phải mở sau. Cùng một đồng hồ NAT, nên nó lệch thì hai mốc trượt cùng nhau.”

Cậu kẻ bảng, thử từng mức lệch:

| Đồng hồ NAT so với giờ thật | `.23` mở so với lúc cấp | `.31` mở so với lúc cấp |
|---|---|---|
| chậm từ 2 giây trở lên | chắc chắn sau | chắc chắn sau |
| chậm dưới 2 giây | chưa quyết được | chắc chắn sau |
| đúng giờ, tới nhanh 7 giây | trước | sau |
| nhanh trên 7, dưới 9 giây | chắc chắn trước | chưa quyết được |
| nhanh từ 9 giây | chắc chắn trước | chắc chắn trước |

Chỉ dòng thứ ba cho đủ cả hai vế: đồng hồ NAT không được chậm so với giờ thật, và không được nhanh quá 7 giây. Chậm từ hai giây là câu ấy đổ hẳn, vì không máy nào trong hai máy còn mở kết nối trước lúc cấp.

Huy nhíu mày. “Tôi cứ nhớ là chỉ cần nó đừng nhanh quá.”

“Em cũng vậy, vì `.23` mở trước có một giây nên nhìn như hiển nhiên,” Minh nói. EDR hôm 1/5 cũng cho thấy `python.exe` mở kết nối lúc 09:01:49, nhưng đó là thêm một đồng hồ chưa kiểm, và nó cũng chỉ gắn với token bằng giờ. Nhật ký ghi tròn giây, phần lẻ không có, nên mỗi ngưỡng còn xê dịch cỡ một giây. Khoảng 0 đến 7 giây vì thế mới là điều kiện cần; tính cả phần lẻ thì chỉ từ 1 đến 6 giây nhanh mới chắc. Một đồng hồ NAT đúng giờ rơi đúng mép, nên riêng nhật ký đồng bộ có thể vẫn chưa đủ để chốt `.23` mở trước lúc cấp.

Linh hỏi sang ba hàng cuối: “NAT, EDR, flow cùng ghi 09:01:49. Ba đồng hồ khớp nhau tới giây, chưa đủ à?”

“Chỉ đủ nếu ba bản ghi là một kết nối,” Minh đáp chậm, vừa nghĩ. “Mà em đang coi chúng là một *vì* chúng khớp giờ. Muốn khỏi đi vòng tròn thì nối bằng cổng nguồn trước, rồi mới đem giờ ra so.” Cậu quay sang Nam. “Hai bản ghi có cổng, anh đang giữ cả, đúng không?”

Nam mở dòng NAT đầy đủ và dòng flow được giữ lại từ hôm 28, đặt cạnh nhau, dò từng chữ số. “Cổng trong của NAT trùng cổng nguồn của flow. Địa chỉ, đích cũng trùng. Một kết nối.”

Vậy là đồng hồ NAT và đồng hồ bộ xuất flow được buộc vào nhau: cả hai ghi lúc mở là 09:01:49. Nếu mốc của cả hai đúng là lúc bắt tay, chúng lệch nhau không quá một hai giây. “Thế thì chỉ cần tìm được nhật ký đồng bộ của một trong hai,” Minh nói, “là chặn được độ lệch của cái kia, rộng thêm một hai giây.” Với dòng EDR, cậu chưa làm được: phần anh Huy đọc hôm 1/5 không nhắc cổng. Và mọi phép nối này đều ở phía trong. Ranh giới NAT–gateway vẫn chỉ có giờ, vì gateway không ghi cổng nguồn.

Phương hỏi dòng NAT ấy đang đọc từ đâu. “Trên thiết bị,” Nam đáp. Thiết bị chỉ giữ mười bốn ngày, tức bản ghi ngày 22 còn chừng hai hôm, mà bản đóng băng chiều 28 không gồm nó. Anh ghi việc tách riêng dòng ấy kèm hash. Tới lúc tan họp tôi chưa thấy bản tách, nên chưa được coi là đã lưu.

Đó là chỗ tôi muốn AEGIS học được từ cậu: khóa trước, đồng hồ sau. Hai ứng viên của export vẫn nguyên, `.31` vẫn chưa bị loại khỏi export, không giả thuyết nào đổi. Thứ mới là câu về lần xin token giờ mang theo điều kiện hai phía, ghi được thành chữ.

Huy hỏi ca đêm nay có phải đổi gì không. Chưa. Truy vấn canh vẫn báo khi một lần cấp token tra NAT ra máy không phải `rpt-sched-01`; anh ghi thêm rằng phép tra đó cũng ghép theo giờ, nên tên máy nó trả về là ứng viên để người trực kiểm, chưa phải kết luận.

### Ô trống nghĩa là gì

Phương cầm bút. “Mấy chỗ trống này không cùng một loại. Đừng để ai đọc thành một.” Đồng hồ EDR là *chưa biết*, đã vào danh sách chờ từ 1/5 mà chưa có trả lời. Đồng hồ NAT và flow cũng *chưa biết*, nhưng nhóm chưa hề hỏi, nên việc phải làm là gửi yêu cầu. Còn cổng nguồn ở gateway là *không thu*: với bản ghi ngày 22, xin bao nhiêu lần cũng không có. Gom hết thành null thì người đọc sau không biết nên chờ, nên gửi thư, hay nên sửa cấu hình ghi log. Đó là việc của `coverage_state`. Dòng bị parser từ chối cũng phải được giữ kèm lý do, số lượng, `source_ref`, ở nơi có kiểm soát truy cập.

Linh chỉ con số 3/5 của fixture: tỷ lệ chỉ có nghĩa khi nêu mẫu số là nguồn nào, khoảng giờ nào, phiên bản schema nào. Gộp các nguồn lại thì một nguồn đủ giờ sẽ che một nguồn không có giờ.

### Thư gửi đi

Việc chia theo chủ nguồn. Nam giữ thiết bị NAT và bộ xuất flow, nên anh tự tìm nhật ký đồng bộ của hai thứ đó quanh sáng 22, cùng tài liệu nói mốc trong mỗi bản ghi là lúc nào; nhật ký còn hay không thì anh chưa biết. Việc kiểm đồng hồ EDR nằm trong danh sách chờ từ 1/5, nên Minh viết thành thư gửi đội máy trạm và kèm ba câu hỏi: bản ghi kết nối có giữ cổng nguồn không, mốc của nó là lúc gọi kết nối hay lúc ghi log, và đã lấy được Logon ID của S1 chưa, thứ cậu xếp vào danh sách chờ hôm 1/5. Phương duyệt câu chữ để thư chỉ hỏi về bản ghi, không hỏi về người dùng máy. Nam cũng gửi đội gateway, bên giữ log export, hai câu: mốc 09:02:00 là lúc nhận request hay lúc trả xong, và parser phiên bản nào sinh ra bản ghi.

Anh Tuấn nhắn qua chat: gửi được. Phương ghi từng yêu cầu, giờ gửi và người trả lời vào ticket; hướng dẫn ứng phó sự cố của NIST khuyên ghi lại thao tác điều tra và giữ nguồn gốc dữ liệu thu được.

Minh lưu bản nháp với nhãn “đề xuất, chưa duyệt”. Cậu không sửa dữ liệu nguồn, không dịch đồng hồ nào.

Trước khi đứng dậy, Nam kéo lên sơ đồ cũ về đường đi từ packet đến flow record. “Chiều nay xem tiếp chỗ này: khi nhiều packet thành một flow, phần nào còn lại, phần nào bị gộp. Bằng chứng ‘bậc megabyte’ của `.23` nằm trong đúng loại record đó.”

Ba ô đồng hồ NAT, EDR và flow vẫn trống trên bảng. Bản đồ chưa trả lời gì về ngày 22; nó cho biết phải xin gì và xin ai. AEGIS vẫn là bản nháp chỉ đọc.
