---
title: "Chương 4: Danh tính không chỉ là tên người dùng"
datePublished: 2026-12-14T09:22:37.238Z
cuid: cmxn2dwm0000002pc8avwbgzf
slug: ai-for-cybersecurity-son-45ch-v4-ch004
tags: ai, machine-learning, cybersecurity

---

## Một trang cho anh Tuấn

16:30 ngày 30/4, anh Tuấn đứng ở cửa với áo khoác còn trên vai. “Năm giờ rưỡi tôi phải nói chuyện với ban giám đốc. Tôi không đọc được bảng tám cột của các bạn. Một người dùng, một dòng thời gian, có được không?”

Công cụ dashboard đã làm sẵn nửa việc: nó có nút gộp theo trường `user`. Huy bấm thử. `svc-report`, `WS-0417`, `tok-4471` và `203.0.113.40` rút thành một thẻ, tiêu đề là tên một người, vì máy trạm ấy được cấp cho một người. Trông gọn đến đáng ngờ.

Minh đứng bật dậy. “Anh đừng gửi cái đó. Gateway chỉ biết địa chỉ cổng NAT, mà sau cổng đó sáng nay có hai máy. Còn tên trên thẻ lấy từ bảng cấp máy, không phải từ bản ghi nào của ngày 22.”

Huy nhấc tay khỏi chuột. “Ừ. Tên đó mà vào slide thì tối nay có người bị gọi.”

Tuấn nhìn Minh một lúc. “Vậy cho tôi phiên bản đúng.”

“Phiên bản đúng tách hai loại đường,” tôi nói. “Đường liền là quan hệ có bản ghi nguồn nói thẳng. Đường đứt là suy ra từ địa chỉ và giờ. Người đọc thấy ngay chỗ nào đang đoán.”

Máy của Phương kêu. Đội gateway gửi nhật ký cấp token.

## Câu trả lời cho câu hỏi từ ngày 28

Chị chiếu nó lên, đọc từng trường:

```text
time=2026-04-22T09:01:50+07:00  event=token_issued
grant_type=client_credentials   client_id=svc-report
jti=tok-4471                    scope=report:export
expires_in=3600                 source_ip=203.0.113.40
```

Không ai nói gì một lúc. Rồi Minh đọc trước, từng ý một.

Token thuộc client `svc-report`: đây là điều bản ghi cấp nói, không còn là cậu đoán. Nó được cấp theo luồng client credentials, tức một chương trình tự xưng bằng mã bí mật của chính nó để xin token, không có ai đăng nhập ở bước này. Vì thế token không mang mã phiên nào để nối về lần đăng nhập S1 lúc 09:00. Địa chỉ xin token là cổng NAT, mười giây trước lời gọi export.

Nam đặt cạnh đó nhật ký NAT: kết nối của `WS-0417` tới gateway mở lúc 09:01:49, một giây trước khi token được cấp. Máy kia, `198.51.100.31`, mở lúc 09:01:58, sau thời điểm cấp. “Lần xin token nhiều khả năng đi từ `WS-0417`,” anh nói. “Lần export thì chưa chắc, cả hai kết nối đều mở trước 09:02.”

Phương vẫn đang nhìn dòng thứ năm. “Ba nghìn sáu trăm giây.”

Tôi tính theo chị: cấp lúc 09:01:50 ngày 22, hết hạn 10:01:50 cùng ngày.

Chiều 28, tôi đề nghị treo `tok-4471` và viết hẳn một đoạn cân nhắc cái giá. Lúc đó token đã chết được sáu ngày.

“Tôi đề nghị treo mà không hỏi hạn,” tôi nói, và ghi đúng câu đó vào ticket. “Việc treo không làm hại gì, cũng không bảo vệ được gì. Thứ còn sống là mã bí mật của client: ai giữ nó thì xin được token mới bất cứ lúc nào.”

Tuấn đã cởi áo khoác. “Mã đó đang nằm đâu?”

Phương gọi người quản IAM, hệ thống quản lý danh tính và quyền. Mười phút sau có ba câu trả lời. Mã bí mật nằm trong cấu hình máy chạy báo cáo `rpt-sched-01`. Chính sách cho phép người vận hành dùng `svc-report` và mã đó trên máy trạm khi cần chạy lại báo cáo, với điều kiện có phiếu thay đổi. Lịch thay đổi: ngày 9/4 có phiếu chạy lại báo cáo, ngày 22/4 không tìm thấy phiếu nào. Nam bổ sung từ bản sao log xác thực: trước S1 không có lần đăng nhập hỏng nào của `svc-report`.

Minh cập nhật bảng giả thuyết. Lần 9/4 trong baseline của cậu nay có phiếu, nên nó là tiền lệ hợp lệ, không còn là dấu hỏi. Ngày 22 thì chưa: thiếu phiếu không chứng minh là trái phép, nhưng H1 không được dùng tiền lệ để tự nhận phần của mình. H3 có thêm một đường cụ thể: một bản sao mã bí mật nằm trên máy trạm.

“Đổi mã bí mật,” Huy nói. “Ngay.”

“Đổi ngay thì lượt báo cáo 18:00 hỏng nếu `rpt-sched-01` chưa được cập nhật,” Nam đáp. “Cho tôi chạy xong lượt đó rồi đổi, 18:30 xong.”

Tuấn hỏi tôi. Tôi nói cái giá cả hai phía: chờ thì mã cũ sống thêm khoảng một tiếng rưỡi; đổi ngay thì mất một lượt báo cáo khách đang chờ. Truy vấn canh được thêm điều kiện thứ tư từ bây giờ: bất kỳ lần cấp token nào cho `svc-report` mà tra NAT ra máy trong không phải `rpt-sched-01` thì gọi Phương.

“Đổi sau 18:00,” Tuấn nói. “Nam làm, Phương xác nhận, ghi giờ. Nhật ký cấp token đưa vào diện giữ lại cùng ba nguồn kia.” Người đổi là người, không phải AEGIS; bản nháp của chúng tôi vẫn chỉ đọc.

## Ai là ai

Tuấn còn bốn mươi phút. Minh vẫn băn khoăn chữ *ai*. “`svc-report` có phải user không anh?”

“Nó là gì tùy cậu hỏi ở tầng nào.” Phương viết lên bảng hai đường:

```text
người -> tài khoản -> authenticator -> phiên -> request
chương trình/dịch vụ -> mã bí mật hoặc khóa -> token -> request
```

**Principal** là chủ thể mà hệ thống nhận diện để gán quyền và ghi nhận hoạt động; nó có thể là người, dịch vụ, ứng dụng hay workload. **Account** là đối tượng được quản lý trong một hệ thống. **Credential** là thứ dùng để chứng minh. Thiết bị là một đối tượng khác nữa. Tên đăng nhập chỉ là một thuộc tính, có thể đổi, trùng hoặc tái sử dụng.

Linh hỏi Minh: “Trong bảng của cậu, `WS-0417` trả lời câu nào?”

“Máy nào,” cậu nói, sau một nhịp. “Không trả lời ai.”

Huy gõ bút lên chữ `user` trên thẻ dashboard đã đóng. “Vậy xóa trường này đi được chưa?”

“Giữ, nhưng đổi thành `entity_type` và `entity_ref`,” tôi nói. “Và mỗi đường nối mang theo lý do.”

## Authentication không phải authorization

Tuấn hỏi câu của người sắp đi họp: “Đăng nhập thành công, token hợp lệ, trả 200. Vậy lần export đó được phép?”

“Ba việc khác nhau,” Minh đáp. Tôi để cậu nói hết. Authentication xác nhận bên đang xưng danh nắm được authenticator gắn với một tài khoản. Authorization quyết định chủ thể đó có được làm hành động này, trên tài nguyên này, theo policy và ngữ cảnh này không. Còn mã 200 nói request được xử lý thành công ở mức HTTP.

“Thế cái policy của mình nói gì?”

Người quản IAM gửi bản tóm tắt: client `svc-report` được cấp scope `report:export`, hết. Không có điều kiện về giờ, địa chỉ nguồn hay số bản ghi.

“Vậy về mặt hệ thống, gateway làm đúng,” tôi nói. “Ai cầm mã bí mật thì được phép theo máy. Được phép theo quy định của công ty là câu hỏi khác, và quy định đòi phiếu thay đổi.”

Tuấn viết hai dòng vào sổ, cầm áo khoác. Ra tới cửa anh quay lại: “Thẻ một người dùng ban nãy, xóa đi. Đừng để ai chụp màn hình.”

## Bốn mã trở lại thành đồ thị

Khi anh đi rồi, Minh vẽ lại. Lần này cậu kẻ hai kiểu đường.

```text
client:svc-report ====> token:tok-4471          (nhật ký cấp token)
token:tok-4471    ====> request:S3              (log gateway)
account:svc-report ===> host:WS-0417  lúc S1    (log xác thực)
host:WS-0417      ----> yêu cầu cấp tok-4471    (NAT, lệch 1 giây)
host:WS-0417      ----> request:S3              (NAT, một trong hai ứng viên)
host:198.51.100.31 ---> request:S3              (NAT, ứng viên còn lại)
S1                ----- không có khóa nối ----- token
```

“Đường đôi là có bản ghi nói thẳng,” cậu giải thích. “Đường đơn là em suy từ địa chỉ và giờ. Dòng cuối là chỗ em muốn nối nhất mà không nối được: tài khoản trùng tên, giờ sát nhau, nhưng đăng nhập là một sự kiện và cấp token cho client là một sự kiện khác.”

Linh gật đầu. “Cột trạng thái cạnh trong bài thử của tôi đặt tên là `confidence` đấy.” Cô mở đoạn chương trình nhỏ cô viết từ trước: vài bản ghi tổng hợp in ra JSON, một lần authentication thành công, một quyết định authorization từ chối vì thiếu scope, một cạnh token tới người dùng được nguồn khẳng định, một cạnh thiết bị tới người dùng chưa xác minh. “Tên trường sai. Giá trị là nhãn loại, không phải xác suất. Đổi thành `evidence_status`.”

## Ghi chú kỹ thuật: identity, token và phân giải thực thể

### Một token JWT mở ra

Không phải token nào cũng đọc được. Token **opaque** chỉ là chuỗi ngẫu nhiên; muốn biết nó còn dùng được không, resource server hỏi máy chủ cấp qua **introspection** và nhận lại trạng thái `active` cùng metadata. Token dạng **JWT** tự mang nội dung, gồm header, payload và chữ ký, ghép bằng dấu chấm và mã hóa base64url. Giải mã không phải giải mật: ai cầm chuỗi cũng đọc được. Một ví dụ giả định, không phải token của vụ này:

```json
{"alg": "ES256", "typ": "at+jwt", "kid": "key-2026-04"}
{"iss": "https://idp.example.invalid",
 "sub": "svc-demo", "client_id": "svc-demo",
 "aud": "https://api.example.invalid",
 "scope": "report:export",
 "iat": 1776823310, "exp": 1776826910,
 "jti": "tok-demo-1"}
```

`iss` là bên phát hành, `sub` là chủ thể trong không gian tên của bên đó, `aud` là bên được định nhận, `exp` là hạn, `iat` giờ cấp, `jti` mã token. Các claim này đều do định dạng cho phép chứ không tự bắt buộc, và đọc được chúng chưa chứng minh gì. Cùng một `sub` ở hai issuer hay hai tenant có thể là hai chủ thể khác nhau.

Resource server nên kiểm theo thứ tự, dừng ở bước đầu tiên hỏng:

1. Chọn khóa theo issuer đã tin cậy và `kid`; chỉ chấp nhận thuật toán nằm trong danh sách cấu hình sẵn, không tin `alg` do token tự khai.
2. Kiểm chữ ký.
3. `iss` đúng bên phát hành.
4. `aud` đúng dịch vụ này.
5. `exp`, `nbf` so với giờ hiện tại, cộng một dung sai nhỏ cho đồng hồ lệch.
6. `scope` hoặc quyền đủ cho hành động.
7. Nếu cần thu hồi có hiệu lực nhanh: tra danh sách thu hồi hoặc introspection.

Minh cài đúng sáu bước đầu cho một token thử ký bằng HMAC (HS256, vì thư viện chuẩn làm được; hệ thật nên dùng thư viện được bảo trì). Token đúng được nhận; quá hạn 30 giây vẫn được nhận vì dung sai 60 giây; sau sáu ngày bị từ chối vì hết hạn; sai `aud`, `alg` bằng `none` và payload bị sửa đều bị từ chối, mỗi cái ở đúng bước của nó. Dòng sáu ngày là `tok-4471` phiên bản đồ chơi.

### Bearer, thu hồi và vòng đời

Token **bearer** dùng được bởi bất kỳ ai cầm nó, trong những điều kiện resource server chấp nhận; lộ token là lộ quyền, và việc cầm token không chứng minh người thật nào đang dùng. Vì vậy không chép token vào báo cáo và không phát lại để "thử". Những cách ràng token với khóa của client (mTLS, DPoP) làm token bị lấy cắp khó dùng hơn.

OAuth có điểm cuối thu hồi token; SCIM định nghĩa việc tạo, sửa, xóa tài khoản giữa các hệ thống. Hai việc này trả lời câu hỏi khác nhau, và yêu cầu thu hồi không tự bảo đảm mọi nơi đang nhận token dừng ngay, nhất là khi token tự chứa được kiểm tại chỗ.

Với `tok-4471`, hạn một giờ giới hạn thiệt hại của một token bị lộ, nhưng không giới hạn gì nếu mã bí mật của client bị lộ.

### Xác thực: yếu tố, mức bảo đảm, phiên

Yếu tố xác thực thuộc ba loại: điều bạn biết (mật khẩu), vật bạn có (khóa phần cứng, điện thoại), đặc điểm của bạn (sinh trắc). Đa yếu tố là hai loại khác nhau trở lên. NIST SP 800-63B-4 chia ba mức: AAL1 cho phép một yếu tố; AAL2 đòi chứng minh hai yếu tố khác nhau và phải có lựa chọn chống phishing; AAL3 đòi khóa mật mã không xuất ra được, chống phishing, cùng hai yếu tố. Mã bí mật của client không thuộc thang này theo cách của con người: chẳng có ai bấm điện thoại cho một job chạy lúc nửa đêm. Thay vào đó người ta giữ nó trong kho bí mật, xoay định kỳ, hoặc thay bằng khóa bất đối xứng.

Sau xác thực, máy chủ tạo **phiên** (session) và giao cho trình duyệt một bí mật gắn phiên, thường là cookie. Phiên kế thừa mức bảo đảm của lần xác thực sinh ra nó và không được coi là cao hơn. **Access token** thì dành cho việc gọi API thay mặt ai đó hoặc thay mặt chính client. **SSO** cho một lần đăng nhập dùng cho nhiều ứng dụng; OpenID Connect là lớp danh tính phổ biến đặt trên OAuth để làm việc đó, còn bản thân OAuth là chuyện ủy quyền.

### Quyền: RBAC, ABAC, ít nhất có thể

**RBAC** gán quyền cho vai, rồi gán vai cho chủ thể:

```text
role report_runner: cho phép export trên report
svc-report có role report_runner
```

**ABAC** quyết định bằng thuộc tính của chủ thể, đối tượng, hành động và môi trường so với policy. Cùng quyết định đó, viết theo thuộc tính:

```text
allow export nếu
  subject.client_id = "svc-report"
  và resource.type = "report"
  và env.source_host = "rpt-sched-01"
  và (env.change_ticket còn hiệu lực hoặc env.time trong lịch chạy)
```

Hai dòng cuối là điều RBAC ở trên không nói được và là điều Asterion đã viết trong quy định nhưng chưa đưa vào máy. **Least privilege** là chỉ cấp quyền cần cho công việc: scope hẹp, hạn ngắn, giới hạn nơi gọi. Zero Trust đặt tài nguyên làm trung tâm và đưa mỗi quyết định truy cập qua điểm quyết định và điểm thực thi; tên kiến trúc không bảo đảm một triển khai cụ thể đã làm đúng.

### Phân giải thực thể

**Entity resolution** là việc đề xuất hoặc xác lập rằng nhiều bản ghi nói về cùng một thực thể. Nó đổi đơn vị mà ta gọi là hành vi. NIST SP 800-63A-4 dùng các từ *resolution*, *validation*, *verification* cho một việc khác: xác minh danh tính người khi đăng ký. Đừng mượn nó làm thuật toán nối log.

**False merge** là nhập hai thực thể làm một, chẳng hạn vì chung địa chỉ NAT, trùng bí danh, tên máy dùng lại. **False split** là chẻ một thực thể thành nhiều, vì đổi tên, xoay token, mất không gian tên. Cái đầu làm baseline phình ra và gán hành vi của dịch vụ cho người; cái sau làm tần suất giảm giả và sinh nhiều cảnh báo rời rạc.

Ví dụ tính tay: bốn bản ghi, nhãn đúng là {r1, r2} và {r3, r4}, tức hai cặp dương. Bộ phân giải trả {r1, r2, r3} và {r4}, tức ba cặp. Chỉ (r1, r2) đúng: TP = 1, FP = 2, FN = 1. Precision = TP/(TP+FP) = 1/3, recall = TP/(TP+FN) = 1/2. Khi chưa có nhãn đúng, đổi quy tắc nối rồi xem kết luận nào đổi theo chỉ cho biết kết luận phụ thuộc giả định nào, không cho biết giả định nào đúng.

Mỗi cạnh trong đồ thị cần: loại quan hệ, không gian tên, bản ghi nguồn, khoảng hiệu lực, lúc ta quan sát, phiên bản ánh xạ, và trạng thái `authoritative`, `candidate`, `conflicted` hoặc `expired`. Phải giữ riêng khoảng hiệu lực và lúc quan sát, nếu không điều tra quá khứ sẽ gán chủ hiện tại cho sự kiện cũ. Một điểm tương đồng 0,92 chưa hiệu chuẩn không xác lập hai bản ghi là một. Đây là thiết kế của chúng tôi, không phải chuẩn giao thức.

```text
với mỗi quan sát:
    giữ (bản ghi thô, nguồn, tenant, event_time, ingest_time)
    rút định danh có kiểu, kèm issuer và không gian tên
    sinh cạnh ứng viên bằng khóa tường minh
    gắn nguồn, khoảng hiệu lực, phiên bản ánh xạ
    xếp trạng thái cạnh
    cần người xem trước khi quy trách nhiệm hay hành động
```

## Sau 18:30

Nam đổi mã bí mật lúc 18:34, sau khi lượt 18:00 xong. Phương đọc cấu hình mới của `rpt-sched-01`, xác nhận, ghi giờ. Anh Tuấn nhắn từ phòng họp đúng một chữ: *Nhận.*

Minh chưa về. Cậu đang nhìn dòng cuối của đồ thị. “Nếu `WS-0417` xin token lúc 09:01:49, thì trên máy đó có một chương trình đã làm việc đó. Chương trình nào, ai cho nó chạy?”

“Đó là câu nhật ký mạng không trả lời được,” tôi nói. “Phải hỏi cái máy.”

Huy đã gửi yêu cầu cho đội quản máy trạm từ chiều 28. Họ hẹn sáng mai, kèm một lời than về việc phải đi làm ngày lễ. Tôi hiểu họ.
