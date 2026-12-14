---
title: "Chương 43: Từ luồng sự kiện đến registry mô hình"
datePublished: 2026-12-14T09:27:03.764Z
cuid: cmxn2jm9e000202qv7koy2ydf
slug: ai-for-cybersecurity-son-45ch-v4-ch043
tags: ai, machine-learning, cybersecurity

---

## Tệp thứ ba

Sáng thứ Năm, cái tệp trống Minh bắt đầu gõ hôm trước đã thành một thư mục. Nam ngồi với cậu từ sớm, và trên màn hình là năm tệp: mô hình, bộ hiệu chuẩn, ngưỡng, dòng nền của lời giải thích, mẫu thẻ. Bên cạnh là tệp thứ sáu, *manifest*, tức bản kê: tên từng tệp kèm dấu SHA-256 của nó.

“Giờ đổi mô hình là chép đè năm tệp,” Nam nói. “Xong.”

Huy chưa ngồi xuống. “Trong lúc cậu chép thì cảnh báo vẫn về chứ? Cậu chép tới tệp thứ nhất, một dòng tới. Nó được chấm bằng cái gì?”

“Mô hình mới, bộ hiệu chuẩn cũ. Vài giây.”

“Vài giây đó nó đưa cho tôi con số nào?”

Minh có sẵn hai gói để trả lời. **Gói A** là mô hình hôm trước cùng bộ Platt của chính nó, phép sửa thang đo học hôm 14/5 và khớp lại hôm qua, ở tỉ lệ độc 1%. **Gói B** là mô hình huấn luyện đối kháng cùng bộ Platt của nó. Cậu lấy lại dòng điểm 3,27 và cho chạy đủ bốn cách ghép.

| Dòng ví dụ | Bộ hiệu chuẩn của A | Bộ hiệu chuẩn của B |
|---|---:|---:|
| Mô hình A, điểm 3,27 | 50% | 71% |
| Mô hình B, điểm 2,67 | 36% | 52% |

Hai ô trên đường chéo là hai gói đúng, 50% và 52%, gần nhau tới mức không ai để ý khi đổi. Hai ô còn lại là gói lai, không ai từng đánh giá: 71% và 36%. Bảng hôm trước ghi 51% cho dòng này vì sửa bằng cách cộng hằng; ở đây là bộ Platt, nên ra 50%. Hôm qua nhóm đã đo trên cả một dải điểm rằng mượn bộ hiệu chuẩn của mô hình khác có thể làm xác suất lệch mà không có gì kêu. Bảng này là cùng chuyện đó thu vào một dòng, và nó xảy ra ngay trong lúc chép tệp.

“Tắt hệ thống, chép, bật lại,” Nam đề nghị.

“Được, nếu cậu nói cho tôi biết những dòng tới lúc đang tắt đi đâu,” Huy đáp.

## Dòng chảy không chờ

Linh vẽ cái chỗ những dòng ấy nằm. Trong Apache Kafka, loại hàng đợi mà Nam định dùng, sự kiện được ghi vào một **topic**, mỗi topic chia thành nhiều **partition**. Partition là một chuỗi chỉ nối thêm vào cuối, mỗi sự kiện mang một số thứ tự gọi là **offset**, và thứ tự chỉ được bảo đảm bên trong một partition. Chương trình đọc, gọi là **consumer**, không xóa gì. Nó giữ một con số cho biết đã đọc tới đâu, thỉnh thoảng ghi con số ấy ra chỗ bền. Việc ghi đó là **commit**.

“Vậy tắt thì sự kiện vẫn nằm đó,” Nam nói. “Bật lại đọc tiếp.”

“Đọc tiếp từ chỗ commit cuối, không phải từ chỗ cậu dừng tay,” Linh đáp.

Đó là chỗ tài liệu thiết kế của Kafka nói rõ. Xử lý xong rồi mới commit thì khi sập giữa hai việc, sự kiện được đọc và xử lý lại; gọi là **ít nhất một lần** (at-least-once), và là bảo đảm Kafka cho theo mặc định. Commit trước rồi mới xử lý thì sập giữa chừng là mất việc. Consumer còn được phép tự tua về offset cũ để đọc lại. Nam đã dựng sẵn một phản ví dụ nhỏ: mười hai lần đăng nhập sai của hai tài khoản, quy tắc kêu khi một tài khoản sai từ mười lần, commit mỗi năm sự kiện và giết tiến trình sau mười sự kiện. Tài khoản chỉ sai tám lần bị đếm thành mười ba.

Cách chữa quen thuộc là làm cho việc xử lý **idempotent**: áp một sự kiện hai lần cho cùng trạng thái như áp một lần, $f(f(s,e),e)=f(s,e)$, với $s$ là trạng thái và $e$ là sự kiện. “Đặt cờ cho tài khoản này” thỏa điều đó. “Cộng một vào số lần sai” thì không, trừ khi nhớ được $e$ đã cộng rồi. Nhớ bằng một mã sự kiện do nguồn sinh ra, đi cùng sự kiện suốt đường.

Minh gật. “Vậy bộ chấm ghi quyết định theo mã sự kiện. Đọc lại thì trùng mã, bỏ.”

“Đọc lại sau khi đã đổi gói thì sao?” Phương hỏi.

Câu này cậu chưa nghĩ tới, và tôi cũng chưa. Điểm của một sự kiện không còn là thuộc tính của riêng sự kiện, nó là thuộc tính của cặp sự kiện và gói. Minh dựng phép thử. Một luồng 100.000 sự kiện giả, 1% độc. Một khối 2.000 sự kiện đã được gói A chấm, nhưng tiến trình chết trước khi commit; khi nó sống lại thì gói B đã ở đó, và 2.000 sự kiện được chấm lần nữa. Mười bộ dữ liệu, mười cặp mô hình. Để đối chiếu, cậu làm thêm một gói B khác loại: cùng công thức huấn luyện như A, chỉ khác khởi tạo, gần với việc huấn luyện lại định kỳ, có điều ở đây dữ liệu học y nguyên, chỉ hạt khởi tạo và thứ tự lô khác đi.

| Trên 2.000 sự kiện được giao lại, trung bình 10 bộ | B là mô hình đối kháng | B chỉ khác khởi tạo |
|---|---:|---:|
| A báo, B không | 11,7 (9–16) | 15,6 (2–34) |
| B báo, A không | 27,3 (11–37) | 14,6 (3–34) |
| Giữ quyết định đầu tiên theo mã sự kiện: số cảnh báo | 86,7 | 86,7 |
| Khóa gồm cả mã sự kiện và mã gói: số bản ghi cảnh báo | 189,0 | 172,4 |
| Ghi đè bằng quyết định sau: số cảnh báo | 102,3 | 85,7 |

Trong ngoặc là bộ thấp nhất và cao nhất. Huy đọc hai hàng đầu hai lượt. “Huấn luyện lại y công thức mà ba chục quyết định đổi chiều?”

“Cộng hai chiều thì bộ nào cũng có, từ 19 đến 45,” Minh đáp sau khi mở từng bộ. Ở ranh giới quanh ngưỡng, hai lần khởi tạo vạch hai đường hơi khác nhau, và chỉ cần thế.

Ba hàng dưới là ba cách lưu. Ghi đè thì cảnh báo A đã phát biến khỏi sổ, có thể đúng cái người trực đang mở. Khóa theo cả gói thì một sự kiện hiện thành hai cảnh báo. Giữ cái đầu thì sổ ổn định, nhưng chỉ trả lời được “lúc đầu hệ quyết gì”.

“Tôi muốn cái đầu,” Huy nói. “Cái tôi đã đọc thì đừng đổi dưới tay tôi. Muốn chấm lại bằng gói mới thì ghi vào một cột khác, có tên gói.”

“Vậy giữ cái đầu,” tôi nói. “Nhưng giữ đầu nghĩa là gói hỏng chấm trước thì quyết định hỏng nằm lại trong sổ. Cho nên cột chấm lại không phải đồ trang trí: mỗi lần thu hồi một gói, phải chạy lại đúng những sự kiện nó đã chấm và đưa chỗ đổi chiều cho người trực xem.”

Nam hỏi sao không bật chế độ đúng một lần của Kafka cho xong. Kafka có giao dịch và có chế độ idempotent cho **producer**, tức chương trình ghi sự kiện vào topic; chúng giúp việc ghi vào chính Kafka không bị nhân đôi; còn với hệ đích bên ngoài, tài liệu nói muốn đúng một lần thì thường phải có hệ đích phối hợp, chẳng hạn lưu offset cùng chỗ với kết quả. Một tin nhắn gửi cho người trực không rút lại được bằng giao dịch nào của hàng đợi.

Còn một lý do khiến chuyện đổi gói giữa dòng không hiếm: hàng đợi thường có tồn. Lấy số giả định: 500 sự kiện mỗi giây, sáu partition tải đều, bốn consumer mỗi cái xử lý 120. Trong một nhóm consumer, mỗi partition chỉ giao cho đúng một consumer, nên sáu partition chia thành 2, 2, 1, 1. Mỗi partition nhận khoảng 83 sự kiện mỗi giây. Consumer giữ hai phải nuốt khoảng 167, làm được 120, dư khoảng 47; hai consumer như vậy để tồn tăng khoảng 93 sự kiện mỗi giây. Hai consumer kia rảnh tay mà không gánh hộ được, nên con số lớn hơn nhiều so với phần tổng công suất bị thiếu, là 20. Sự kiện nằm trong đống tồn được chấm bằng gói đang chạy lúc nó được *đọc*, có thể không phải gói đang chạy lúc nó *xảy ra*. Đồng hồ nào tính, hàng đợi nào trễ, nhóm đã cãi từ hồi dựng watermark, mốc mà trước đó hệ coi như sự kiện đã đến đủ. Cái mới hôm nay là trên mỗi quyết định phải có thêm một mốc nữa: lúc chấm, và chấm bằng gì.

## Ngày 22 không để lại dòng nào

Phương xin bảng một lát. “Tôi muốn thử câu này lên vụ của mình,” cô nói. “S2 ngày 22, truy vấn tên lạ lúc 09:01. Ai đó sáu tháng sau hỏi: hệ đã xét nó chưa, xét bằng bản luật nào, ra gì?”

Huy không cần mở hồ sơ. “Engine chỉ ghi khi trúng. Luật hôm đó không có tên ấy trong danh sách, nên không trúng, nên không có gì. Còn đoạn từ collector sang engine thì tôi đã ghi là không xác minh được nữa.”

“Tức là ta biết luật *đáng lẽ* làm gì nếu nhận được dòng đó. Ta không có chỗ nào ghi là nó đã làm.”

“Đúng. Cái đó tôi mất từ hôm 30/4 rồi.”

Minh thử gỡ cho nhẹ. “Mô hình thì khác. Cảnh báo nào cũng có thẻ, thẻ có ghi bản mô hình.”

“Còn dòng không cảnh báo?” Phương hỏi. “S2 là dòng không cảnh báo.”

Cậu nhìn lại mẫu thẻ. Theo thiết kế, thẻ chỉ được in khi điểm vượt ngưỡng. Với dòng dưới ngưỡng, thư mục của cậu cũng im y như engine hôm 22.

Nam chỉ phản đối chuyện ghi hết. “Năm trăm sự kiện một giây là 43,2 triệu dòng một ngày. Hai trăm byte mỗi dòng thì khoảng 8,6 GB một ngày, chưa nén.” Năm trăm và hai trăm là giả định của anh, phần còn lại là phép nhân.

“Đắt thì giữ ngắn ngày, hoặc giữ bản rút,” Phương đáp. “Nhưng đó là chọn thời hạn, có người chọn và ký tên. Chỉ ghi cảnh báo cũng là chọn thời hạn, bằng không, mà chẳng ai biết mình đã chọn.”

Huy đọc các trường cho Minh chép: mã sự kiện; partition và offset; giờ xảy ra, giờ nhận, giờ chấm; mã gói; điểm; ngưỡng; báo hay không. Phương thêm dấu của bộ tiền xử lý. Huy nghĩ một chút rồi thêm một dòng cho lần chấm lại: không sửa bản ghi cũ, nối bản mới.

“Cái này không cứu được ngày 22,” anh nói. “Không đổi được gì ở H1 hay H3.” H1 vẫn là tác vụ đặt sẵn chạy hợp lệ, H3 vẫn là một máy bên trong bị chiếm.

“Không,” Phương đồng ý. “Để lần sau câu hỏi ấy có chỗ tra.”

## Cái tên và cái dấu

“Mã gói” là gì thì phải nói cho chặt. Trong notebook, “mô hình v3” là một cái tên, và tên thì ai cũng đặt lại được. **Registry** là nơi giữ các phiên bản có đánh số cùng thông tin đi kèm. Model Registry của MLflow chẳng hạn giữ mỗi mô hình với các phiên bản, thẻ gắn, lai lịch dẫn về lần chạy đã sinh ra nó, và **alias**: một cái tên trỏ tới một phiên bản, như `champion`, đổi được sang phiên bản khác để đổi cái đang phục vụ.

Alias tiện chính vì đổi được. Vì thế thứ ghi vào bản ghi quyết định không thể là alias. Trang tài liệu tôi đọc cũng không mô tả phép kiểm toàn vẹn nào cho tệp của một phiên bản, nên phần ấy nhóm tự làm, và hôm nay chưa dùng MLflow: chỉ có thư mục, bản kê, và một **dấu duyệt**, là SHA-256 của chính bản kê, được cất ở ngoài thư mục gói. Người duyệt duyệt cái dấu đó. Sửa một tệp rồi viết lại bản kê thì dấu duyệt không khớp nữa.

Minh huấn luyện hai lần từ cùng một hạt: hai tệp mô hình trùng từng byte trên máy này; máy hay thư viện khác thì chưa thử.

Trong lúc tôi nói về registry, Nam đã viết xong trình nạp. Nó đọc bản kê, với mỗi tệp được kê thì băm lại và so, khớp hết thì nạp. Anh còn chừa một tiện ích cho người trực: nếu trong thư mục có tệp `threshold.override.json` thì lấy ngưỡng ở đó.

Huy kéo ghế lại. “Tôi phá được chứ?”

## Phá trình nạp

Tôi đặt một luật cho cả hai bên: mỗi đòn đổi một thứ, bắt đầu lại từ gói A đã duyệt, rồi nhìn hai điều, trình nạp có nhận không, và với dòng 3,27 nó trả ra điểm nào, xác suất nào, báo hay không. Minh viết thêm bản thứ hai của trình nạp bên cạnh bản của Nam, để mỗi đòn đi qua cả hai.

```
nạp_v2(thư_mục, dấu_duyệt, tiền_xử_lý_đang_chạy):
    k = byte của manifest.json
    đòi sha256(k) == dấu_duyệt
    đòi k là đối tượng JSON, k.files là danh sách tên và băm
    đòi k.schema_version == "1"
    đòi tên trong k.files == {model, calibrator, threshold, reference, card}
    đòi tệp trong thư mục == đúng năm tệp ấy + manifest.json
    đọc năm tệp; đòi băm từng tệp == băm trong k
    đòi calibrator.model_sha256 == băm của model
    đòi sha256(tiền_xử_lý_đang_chạy) == k.preprocess_sha256
    đòi mọi trọng số hữu hạn; |b0| <= 10; 0 < b1 <= 5; -2 <= ngưỡng <= 2
    trả đúng những byte đã băm      # bản đầu đọc lại đĩa ở đây, xem đòn tráo bên dưới
chấm(byte_đã_trả, dòng)            # không nhận thư mục, không đọc đĩa, không có ghi đè
```

Hai số `b0`, `b1` nằm trong tệp bộ hiệu chuẩn là đường Platt hôm qua viết lại: $\text{sigmoid}(b_1 s + b_0)$, tức `b1` là hệ số dốc $a$, `b0` là hằng $b$.

| Đòn | Bản của Nam (chỉ so băm tệp được kê) | Bản thứ hai |
|---|---|---|
| không đổi gì | nhận: 3,27; 50%; báo | nhận: như bên |
| thay tệp mô hình | chặn | chặn |
| thay mô hình và viết lại bản kê | nhận: 2,67; 36% | chặn (dấu duyệt) |
| thay bộ hiệu chuẩn, xóa mục của nó khỏi bản kê | nhận: 71% | chặn |
| bản kê với danh sách tệp rỗng | nhận: 2,67; 36% | chặn |
| thêm tệp ghi đè ngưỡng, không có trong bản kê | nhận: không báo | chặn |
| phiên bản bản kê lạ (“9”) | nhận | chặn |
| đổi hệ số chuẩn hóa cột số đích, nằm ngoài gói | nhận: điểm −0,03; không báo | chặn |

Bản của Nam chặn đúng một đòn. Nam đọc hàng danh sách rỗng và chửi thề khẽ: vòng lặp so băm chạy qua không mục nào, không mục nào sai, nên “mọi tệp đều khớp”. Hai hàng làm Huy im là hai hàng ghi *không báo*. Ở đó chẳng có con số sai nào để ai nghi: không có cảnh báo.

Linh chỉ vào cột phải. “Cậu có thấy bốn đòn viết lại bản kê, bản hai đều chặn ngay ở dấu duyệt không? Các phép kiểm phía sau chưa chạy lần nào.” Minh làm lại ba đòn xóa mục, danh sách rỗng và phiên bản lạ, lần này coi như gói hỏng đã được duyệt. Phép đòi đủ tên tệp chặn hai đòn đầu, phép đòi phiên bản chặn đòn thứ ba. Giờ các dòng ấy mới có lý do để ở đó.

Huy còn mấy đòn nữa.

Đòn thứ nhất, anh đợi trình nạp kiểm xong rồi mới tráo tệp mô hình. Cả hai bản đều nhận mô hình bị tráo, vì cả hai kiểm xong lại đọc đĩa lần nữa. Sửa bản hai để nó trả đúng những byte đã băm thì dòng 3,27 giữ nguyên 3,27. Huy chưa buông: vẫn khe thời gian ấy, anh thả tệp ghi đè ngưỡng vào. Bản hai lúc đó còn để hàm chấm tự ngó tệp ghi đè trên đĩa, nên nó nạp gói sạch rồi tắt báo dòng ấy: hai đòn đã viết ghép lại là lọt. Minh bỏ hẳn tiện ích ghi đè khỏi đường bản hai, cho hàm chấm chỉ nhận byte đã băm. Chạy lại, dòng vẫn báo; bản của Nam thì vẫn im.

Đòn thứ hai, anh cho người duyệt ký những gói có nội dung vô nghĩa: ngưỡng là NaN (“không phải một số”, giá trị mà phép so lớn hơn nào với nó cũng trả về sai), ngưỡng một tỷ, hệ số dốc âm, bản kê là một mảng rỗng. Bản của Nam nhận ba gói đầu, hai gói ngưỡng không báo, gói dốc âm báo với xác suất 0,2%; gói mảng rỗng làm nó văng lỗi giữa chừng. Bản hai từ chối cả bốn. Nhưng kiểm miền chỉ chặn giá trị ngoài khoảng nhóm tự đặt: hệ số dốc 0,01 nằm trong khoảng, được ký, được nạp, và xác suất dòng ấy còn 4,1%. Kiểm miền cũng không chạm tới trọng số ngoài việc đòi chúng hữu hạn: một mô hình trọng số bằng 0 với độ chệch âm rất lớn, nếu được duyệt, vẫn nạp và không bao giờ báo. Chỗ đó chưa chặn. Một bản kê JSON lồng rất sâu cũng làm trình nạp văng lỗi thay vì từ chối có lý do.

Đòn thứ ba, anh đem mô hình A đi với bộ hiệu chuẩn của B, sửa trường `model_sha256` trong bộ hiệu chuẩn cho đúng A, rồi nộp cho người duyệt như một gói mới. Người duyệt ký cái dấu. Cả hai bản nhận, ra 71%. Đòn cuối, anh ghi đè luôn chỗ cất dấu duyệt. Cả hai bản nhận.

“Trường `model_sha256` là lời tự khai,” anh nói. “Ai đóng gói thì gõ được. Chỗ cất dấu mà người đóng gói ghi được thì dấu chỉ là thêm một tệp của anh ta.”

Trình nạp sau khi sửa chặn được những đòn đã thử từ phía thư mục gói, kể cả thả tệp ghi đè sau khi kiểm, chừng nào dấu duyệt nằm ngoài tầm tay người sửa thư mục. Nó băm cấu hình chuẩn hóa, không băm mã chấm điểm hay phiên bản thư viện; đổi hai thứ đó chúng tôi chưa thử. Mẫu thẻ được băm cùng gói, nhưng lab không dựng thẻ, nên chưa nói được gì về thứ người trực sẽ thấy trên màn hình.

## Một kỳ thi có đáp án

Linh muốn chặn đòn thứ ba bằng một thứ không tin lời khai nào. Giữ một tập cảnh báo có nhãn, khóa lại. Gói mới muốn lên thì phải chấm tập đó, và xác suất trung bình nó nói ra không được lệch quá 0,05 so với phần độc thật. Bộ hiệu chuẩn đi nhầm mô hình thì phải trật ở đây. Cô viết ngưỡng 0,05 và 0,10 xuống trước khi Minh chạy.

Phép đo phải công bằng hai phía: tính cả lần cổng đuổi oan bộ hiệu chuẩn của chính mô hình, không chỉ lần nó bắt được bộ mượn. Mười bộ dữ liệu, mỗi bộ rút 50 tập cho mỗi cỡ.

| Tỉ lệ bị loại, ngưỡng 0,05 | 500 nhãn | 2.000 nhãn | 10.000 nhãn |
|---|---:|---:|---:|
| bộ của chính mô hình (cao nhất trong ba mô hình) | 0,4% | 0% | 0% |
| mô hình đối kháng mượn bộ của A | 3,4% | 0,6% | 0% |
| mô hình khởi tạo khác mượn bộ của A | 22,4% | 17,2% | 13,4% |

Linh đọc hàng giữa rồi đọc lại tên hàng. Mô hình đối kháng là trường hợp hôm trước làm xác suất ở dải 3,0–3,5 tụt trung bình 17 điểm. Cổng của cô cho nó qua gần như luôn, và cho thêm nhãn thì nó qua *chắc hơn*, vì nhiễu bớt đi còn trung bình thật chỉ lệch khoảng 0,02. Ở ngưỡng 0,10 thì cả hai loại bộ mượn gần như không bao giờ bị loại.

“Tôi nghĩ nó phải trật,” cô nói. “Để xem lệch nằm ở đâu.” Cô bảo Minh chia cảnh báo theo dải điểm và giữ nguyên dấu của độ lệch. Phép này làm sau khi đã thấy bảng trên, nên chỉ để giải thích, không để chọn ngưỡng mới.

| Dải điểm của cảnh báo | 0–1 | 1–2 | 2–3 | 3–4 | trên 4 |
|---|---:|---:|---:|---:|---:|
| phần cảnh báo nằm trong dải (mô hình đối kháng) | 58,5% | 25,1% | 10,7% | 4,5% | 1,2% |
| bộ mượn: xác suất nói ra trừ phần độc thật (điểm phần trăm) | +1,2 | −0,7 | −11,0 | −23,7 | −20,3 |
| bộ của chính nó | +0,4 | +1,4 | −0,3 | −5,9 | −5,3 |

Có hai việc cùng làm lệch trung bình nhỏ đi. Hơn tám phần mười cảnh báo nằm ở hai dải thấp, nơi bộ mượn gần như đúng, nên 24 điểm ở dải 3–4 bị pha loãng. Và một phần thừa ở dải thấp nhất trừ bớt phần thiếu ở trên. Muốn biết việc nào nặng hơn, Minh chạy cổng thứ hai cộng độ lệch tuyệt đối của từng dải theo cỡ dải, không cho dấu triệt nhau. Độ lệch của bộ mượn đối kháng tăng từ khoảng 0,02 lên khoảng 0,037: triệt dấu che gần một nửa. Vẫn dưới 0,05, vì pha loãng. Cổng mới cũng phải chịu đúng phép đo hai phía như cổng cũ:

| Cổng cộng theo dải, ngưỡng 0,05 | 500 nhãn | 2.000 nhãn | 10.000 nhãn |
|---|---:|---:|---:|
| bộ của chính mô hình (cao nhất trong ba) | 2,4% | 0% | 0% |
| mô hình đối kháng mượn bộ của A | 24,6% | 3,4% | 0,2% |
| mô hình khởi tạo khác mượn bộ của A | 25,4% | 19,4% | 12,6% |

Ở 500 nhãn nó đuổi được bộ mượn đối kháng một phần tư số lần, nhưng là nhờ nhiễu lấy mẫu đẩy qua vạch, và cũng nhiễu ấy bắt đầu đuổi oan bộ đúng. Hàng khởi tạo khác thì ở cả hai cổng đều là trung bình che mất hình: với 2.000 nhãn ở cổng đầu, một bộ dữ liệu bị loại mọi lần, hai bộ khoảng hơn một phần ba số lần, bảy bộ không lần nào.

Ở 10.000 nhãn, khoảng cách giữa bộ đúng và bộ mượn đủ rộng để trông như đặt được một ngưỡng ở giữa. “Đó là con số ta chọn sau khi đã nhìn đáp án,” Linh nói. Muốn dùng thì viết ngưỡng ra trước, thử trên dữ liệu chưa đụng tới.

Phương hỏi 10.000 cảnh báo có nhãn thì ở đâu ra, khi Huy đóng được trăm cái mỗi tháng là may. Thứ nhóm rút ra hẹp hơn thứ Linh muốn: đừng trông vào một kỳ thi sau đóng gói để biết bộ hiệu chuẩn thuộc về ai. Để một lần chạy duy nhất sinh ra cả mô hình lẫn bộ hiệu chuẩn và tự ghi hai dấu, do một tiến trình mà người nộp gói không gõ tay vào được. Phần đó mới là đề xuất, chưa dựng.

## Lùi

Breck và cộng sự ở Google xếp khả năng lùi mô hình nhanh và an toàn vào danh sách phép thử cho một hệ học máy đem vận hành, và khuyên người trực tập thao tác đó vì nó là thủ tục lúc khẩn cấp.

Nam bảo lùi thì có gì: trỏ alias về số cũ. Minh viết phép lùi có ba cửa: gói đích phải có trong nhật ký những gói từng lên; nó phải qua lại đủ trình nạp bản hai, kể cả cấu hình chuẩn hóa *đang chạy hôm nay*; và nhật ký phải khớp với một dấu đầu chuỗi, tức băm dồn mọi dòng của nhật ký, cất ở ngoài.

Gói A nguyên vẹn thì lùi được. Gói chưa từng lên, hay gói cũ đã bị sửa tệp, thì bị chặn. Huy đổi cấu hình chuẩn hóa như thể đội dữ liệu đã cập nhật nó sau khi A nghỉ, rồi bảo lùi: chặn. Anh nối thêm một dòng giả vào nhật ký: không có dấu đầu chuỗi thì gói giả lên; có dấu cất ngoài thì chặn; sửa được cả nhật ký lẫn dấu thì lại lên.

Phương thì hỏi về gói đã từng lên rồi mới biết là hỏng, như gói ghép nhầm bộ hiệu chuẩn ở đòn ba. Minh chạy: nó có trong nhật ký, dấu khớp, cấu hình khớp, và phép lùi đưa nó lên lại. Ba cửa trả lời “đây có đúng là thứ từng chạy không”, không trả lời “thứ đó có tốt không”. Muốn thế cần thêm một danh sách thu hồi mà phép lùi phải đọc; nhóm chưa dựng.

Huy không thích hàng cấu hình đổi. “Ba giờ sáng, gói mới đang báo bậy, máy bảo không cho lùi. Tôi làm gì?”

“Phải có đường thứ hai viết sẵn,” tôi nói. “Mặc định là tắt cảnh báo của mô hình, chạy quy tắc tĩnh đã duyệt, và ghi rõ hệ đang chạy suy giảm. Người trực làm được một mình. Còn lùi cả cấu hình chuẩn hóa theo gói thì chỉ khi người giữ dữ liệu xác nhận dữ liệu đang tới vẫn khớp cấu hình cũ, vì lùi nó khi nguồn đã đổi đơn vị là tự dựng lại đòn cuối trong bảng.”

Lùi cũng không thu hồi được gì đã phát. Những cảnh báo gói hỏng đã đẩy ra, và những dòng nó đã cho qua, chỉ tìm lại được bằng cách tra bản ghi quyết định theo mã gói. Nam nghe tới đó thì thôi cãi chuyện 8,6 GB.

## Cái gì kêu khi không có nhãn

Đổi gói là việc có người bấm. Dữ liệu đổi thì không ai bấm. Huy muốn biết màn hình nào sáng khi đội tài sản bật kiểm kê, việc Phương nêu hôm trước.

Công cụ không mới: **PSI**, tổng theo từng ngăn của $(q_i-p_i)\ln(q_i/p_i)$, với $p_i$ là tỉ phần ở cửa sổ tham chiếu và $q_i$ ở cửa sổ đang xem, mà nhóm đã tính tay khi bàn chuyện dịch chuyển phân phối. Cái mới là theo thiết kế, tham chiếu thuộc về gói: khóa cùng lúc duyệt, đổi gói thì đổi tham chiếu. Lab chưa làm bước khóa ấy: nó rút tham chiếu ngay trong chương trình từ gói A, còn tệp dòng nền trong gói thì chưa được dùng.

Minh không lấy một ngưỡng quen tay. Cậu rút 1.000 cửa sổ từ dữ liệu không đổi gì và đặt ngưỡng ở phân vị 99 của chính chúng, cho PSI; với tỉ lệ cảnh báo thì lấy hai đầu 0,5%. Rồi với mỗi thay đổi, cậu đếm phần cửa sổ vượt ngưỡng.

| Phần cửa sổ bị kêu, cỡ 2.000 / 20.000 sự kiện | PSI của điểm | PSI của cột số đích | tỉ lệ cảnh báo |
|---|---:|---:|---:|
| kiểm kê 2% việc lành | 2% / 24% | 8% / 96% | 4% / 54% |
| kiểm kê 10% | 81% / 100% | 100% / 100% | 87% / 100% |
| đổi sang mô hình đối kháng | 100% / 100% | 1% / 1% | 22% / 87% |
| chỉ đổi bộ hiệu chuẩn | 1% / 1% | 1% / 1% | 1% / 1% |
| việc độc biết né | 1% / 2% | 1% / 1% | 2% / 23% |

Con số quanh 1–2% là mức báo oan đã định sẵn, tức không thấy gì. Kiểm kê nhỏ lọt qua cửa sổ ngắn, và cột đầu vào thấy nó sớm hơn điểm. Đổi mô hình không đụng tới cột đầu vào, nên cột ấy không thể báo. Còn ở hàng cuối, mọi việc độc đều được phép né bằng cách nhích mỗi đặc trưng kẻ tấn công điều khiển được tối đa 0,5 độ lệch chuẩn để hạ điểm. Nhưng việc độc chỉ chiếm 1% sự kiện. PSI không thấy gì, và chỉ tỉ lệ cảnh báo ở cửa sổ dài nhúc nhích, trong chưa tới một phần tư số cửa sổ.

Hàng “chỉ đổi bộ hiệu chuẩn” thì không phải phát hiện: điểm thô không đi qua bộ hiệu chuẩn, nên ba cột ấy không thể nhúc nhích. PSI trên chính xác suất thì kêu ở mọi cửa sổ, *nếu* tham chiếu được lấy từ gói cũ. Tham chiếu do chính gói mới sinh ra lúc đăng ký thì gói sai tự so với mình: giám sát trôi không kiểm được thứ đã sai từ ngày duyệt.

Nếu lấy ngưỡng 0,1 mà nhiều người quen miệng, thì với kiểm kê 30% việc lành, PSI trung bình của điểm mới được 0,09. Ngưỡng phải đo trên cỡ cửa sổ sẽ dùng, và có người đứng tên.

Huy xin thêm hai bộ đếm không cần thống kê gì: số sự kiện đến sau watermark, và số bản giao lại bị bỏ vì trùng mã.

## Ai chạy đêm thứ Bảy

Gần trưa, Minh đếm lại những thứ đang có: một trình nạp đã bị đánh và sửa, một phép lùi, một bảng giám sát với những ô mù đã biết tên, một mẫu bản ghi quyết định chưa hệ nào ghi. Tất cả sống trong vài tệp trên một máy. Không có cụm Kafka, không có registry nào đang chạy, AEGIS vẫn chỉ đọc.

Huy nghe hết rồi hỏi: “Sáng giờ mấy thứ này chạy lần nào?”

“Mỗi lần cậu Minh gõ lệnh,” Nam đáp.

“Đêm thứ Bảy ai gõ? Tiến trình chết thì ai dựng lại, đĩa đầy 8,6 GB một ngày thì ai biết, trình nạp từ chối thì chuông reo ở máy ai?”
