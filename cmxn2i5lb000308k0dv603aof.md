---
title: "Chương 33: Một chỉ báo không phải sự thật"
datePublished: 2026-12-14T09:25:55.519Z
cuid: cmxn2i5lb000308k0dv603aof
slug: ai-for-cybersecurity-son-45ch-v4-ch033
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/33e4e342-4c54-46be-81ce-99ae3c0f9e5c.png
tags: ai, machine-learning, cybersecurity

---

## Ba cột còn trống

Sáng thứ Năm 4/6, trang giấy của Huy vẫn kẻ ba cột: ai viết, thấy lúc nào, còn đúng tới bao giờ. Anh đẩy nó vào giữa bàn.

“Tôi hỏi lại,” anh nói. “Một báo cáo ghi đúng tên miền của S2. Tôi chặn không?”

“Trùng từng ký tự thì chặn chứ anh,” Minh nói. “`k7q2x9m4tz81wpb3vd.sync-cdn.example.invalid`. Chuỗi như thế không trùng tình cờ được.”

Chuỗi ấy là thứ chúng tôi đã thấy bằng log của mình: máy `WS-0417` tra nó lúc 09:01 ngày 22/4. Rule DNS hôm đó đọc một danh sách **IOC**, chỉ báo xâm phạm, không có tên này trong đó, nên nó im. Hôm đọc rule, Huy muốn thêm luôn, còn tôi đòi Phương cho nó nguồn và hạn trước. Hơn một tháng sau, chúng tôi vẫn chưa nói được “nguồn và hạn” là những ô nào.

Linh ngồi đối diện, mở sổ. Phương đặt hai tấm thẻ xuống. “Chưa ai gửi cho ta báo cáo nào như thế. Hai thẻ này tôi bịa, để cãi cho rõ trước khi có thẻ thật.”

Thẻ A: tổ chức X viết, người của họ thấy tên miền ấy hoạt động ngày 18/4, công bố ngày 25/4. Thẻ B: một bản tin tổng hợp Y, công bố ngày 2/6, chép lại A, không ghi ngày thấy.

Minh cầm thẻ B. “Mới hai hôm. Còn nóng.”

“Cái gì mới hai hôm?” tôi hỏi.

Cậu nhìn lại thẻ, rồi đặt nó xuống. Tờ bản tin mới hai hôm. Lần nhìn thấy đứng sau nó đã 47 ngày, và muốn biết điều đó phải lần sang thẻ A.

Tôi viết lên bảng hai câu hỏi mà Huy đang gộp làm một. *Hôm nay có nên chặn tên này không?* hỏi về bây giờ. *Sáng 22/4 ta có thể đã biết gì?* hỏi về lúc đó. Câu thứ nhất được dùng mọi thứ đang có trên bàn. Câu thứ hai chỉ được dùng những gì đã tới tay ta trước 09:01. Thẻ A công bố ngày 25/4, nên dù lần thấy của X là 18/4, nó không thể là lý do để trách rule hôm đó.

## Một chỉ báo mang theo những gì

“Ba cột của anh, người ta có chuẩn cho rồi,” Phương nói với Huy. Cô mở đặc tả **STIX**, thứ Nam từng hỏi sao không dùng cho đỡ phải tự viết nghĩa: một ngôn ngữ để viết thông tin mối đe dọa thành các đối tượng máy đọc được.

Đối tượng **Indicator** chứa một mẫu để dò, kèm `valid_from`, bắt buộc, là lúc bắt đầu được coi là chỉ báo hợp lệ, và `valid_until`, không bắt buộc. Bỏ trống `valid_until` thì đặc tả không đặt giới hạn muộn nhất nào.

Cô chép ra một Indicator bịa, với tên miền cũng bịa:

```json
{
  "type": "indicator",
  "spec_version": "2.1",
  "id": "indicator--11111111-1111-4111-8111-111111111111",
  "created": "2026-04-25T00:00:00Z",
  "modified": "2026-04-25T00:00:00Z",
  "pattern": "[domain-name:value = 'example.invalid']",
  "pattern_type": "stix",
  "valid_from": "2026-04-18T00:00:00Z",
  "confidence": 70
}
```

`pattern` là điều kiện để dò, `pattern_type` nói nó viết theo cú pháp nào. Không có `valid_until`.

“Tức là theo chuẩn, chỉ báo không hạn là hợp lệ,” Huy nói. “Danh sách sáu tháng không ai dám xóa nằm ngay trong đó.”

Cột “ai viết” là `created_by_ref`. Bên đó có thể ghi `confidence`, số nguyên từ 0 tới 100, là mức họ tin vào độ đúng dữ liệu của chính họ; không ghi thì mức tin là chưa nêu. Họ có thể đặt `revoked` để rút lại. Người khác không được sửa đối tượng của họ, chỉ được tạo đối tượng mới và nên nối về bản gốc bằng quan hệ `derived-from`. Đối tượng còn có thể mang `object_marking_refs`, trỏ tới nhãn đánh dấu áp lên nó, chẳng hạn điều kiện được chia sẻ tiếp.

Cột “thấy lúc nào” nằm ở đối tượng khác, **Sighting**: một lời khẳng định rằng ai đó đã thấy thứ được mô tả, với `first_seen`, `last_seen` và nơi thấy, đều không bắt buộc.

“Còn `created` thì sao? Đối tượng nào cũng có,” Minh hỏi.

“Lúc đối tượng được tạo,” Phương nói. “Không phải lúc người ta nhìn thấy gì. Và còn một đồng hồ nữa.” Cô mở **TAXII**, giao thức qua HTTPS để lấy các đối tượng ấy về từ những bộ sưu tập trên máy chủ. Tham số `added_after` lọc theo lúc đối tượng được *thêm vào máy chủ*, và đặc tả nói rõ nó không liên quan gì tới ngày giờ ghi bên trong đối tượng.

Nam vừa vào, nghe đúng câu đó. “Vậy nếu pipeline của ta đóng dấu lúc tải về, ta có thêm cái thứ tư.”

Huy gạch cột “thấy lúc nào” và viết lại thành bốn dòng.

| Mốc giờ | Trả lời câu hỏi | Thẻ A | Thẻ B |
|---|---|---|---|
| thấy tận mắt | hành vi diễn ra khi nào | 18/4 | không ghi |
| công bố | bên viết đưa ra khi nào | 25/4 | 2/6 |
| lên máy chủ | bộ sưu tập nhận khi nào | thẻ không có | thẻ không có |
| tới tay ta | ta dùng được từ khi nào | ta chưa nhận | ta chưa nhận |

“Hai dòng dưới của thẻ bịa để trống là đúng,” Phương nói. “Điền vào là ta tự sinh ra lịch sử.”

## Cạnh của một đồ thị biết giờ

Minh muốn đưa hai thẻ vào đồ thị vụ. Một **knowledge graph** ở đây chỉ là đồ thị mà mỗi cạnh có kiểu (ai *tra*, ai *nói*, ai *chép*), có nguồn, và có lúc cạnh ấy tới tay ta. Gọi $G_t$ là phần đồ thị gồm các cạnh đã tới trước mốc $t$. Ví dụ, bản ghi S2 xảy ra lúc 09:01:00 nhưng nằm trong hàng đợi của forwarder và đến pipeline lúc 09:03:00. Vậy $G_{09:02}$ chưa có cạnh ấy, dù sự việc đã xảy ra.

Cậu kẻ bảng, coi như hai thẻ tới tay ta đúng ngày công bố, một giả định rộng rãi.

| Cạnh | Nguồn | Tới tay ta | Trong $G$ lúc 22/4 09:02? | Trong $G$ sáng nay? |
|---|---|---|---|---|
| `WS-0417` tra tên miền | log của ta | 22/4 09:03 | không | có |
| X nói tên miền hoạt động | thẻ A (bịa) | 25/4 | không | có |
| Y chép X | thẻ B (bịa) | 2/6 | không | có |
| S3 ứng với T1550.001, *nếu H3* | Phương | 4/6 | không | có |

Cạnh cuối là thứ Phương thêm vào. **ATT&CK**, cái tên cô từng nhắc khi hỏi còn thiếu trường nào, là kho tri thức về hành vi của kẻ tấn công. Ở đó *tactic* là lý do họ làm một việc và *technique* là cách làm. T1550.001, Application Access Token, tả việc dùng token truy cập bị lấy cắp thay cho thông tin đăng nhập. Nó gần khúc cuối của đường H3 cô muốn đọc hôm qua.

“Em nối thẳng S3 vào T1550.001 được không?” Minh hỏi. “Có token, có gọi API.”

“Cậu vừa nối thì người đọc đồ thị hiểu là gì?” tôi hỏi.

Cậu nghĩ một lúc. “Là token bị lấy cắp.”

Gọi export bằng `tok-4471` thì việc hợp lệ cũng làm y như vậy. Mã technique không thêm được quan sát nào; nó đặt tên cho một cách giải thích. Hôm qua ta gọi cách hành động của kẻ tấn công là TTP; một IOC là thứ để dò, còn technique là tên của một cách làm. Nên cạnh đó mang chữ *nếu H3*, không có kiểu “đã thấy”, và mất đi nếu H3 bị loại.

## Mười bản chép

Huy vẫn chưa được trả lời. “Giả sử mai có mười tờ cùng nói tên miền ấy. Mười tờ thì tôi chặn chứ?”

Linh lấy một ví dụ bằng số đặt tay. Trước khi đọc gì, cứ cho một tên miền bất kỳ lọt tới bàn này có xác suất xấu 10%, tức tỉ số cược 1 ăn 9. Và một nguồn lên tiếng làm cược tăng 4 lần. Một nguồn: 4 ăn 9, xác suất $4/13 \approx 0{,}31$. Hai nguồn **độc lập**: 16 ăn 9, khoảng 0,64. Còn nếu đem mười tờ nhân vào như mười nguồn độc lập thì cược là $4^{10}$ ăn 9, xác suất 0,99999.

“Mà mười tờ cùng chép một người,” cô nói, “thì con số đúng vẫn là 0,31.”

Muốn biết là trường hợp nào phải giữ **lineage**, đường dây bản nào chép từ bản nào. Số tờ tự nó không nói.

## Điểm số già đi

“Được, một nguồn, 0,31. Sang tuần thì còn bao nhiêu?” Nam hỏi. “Tên miền bị bỏ, bị người khác mua lại.”

Cách hay gặp là cho điểm **suy giảm** theo tuổi. Dạng quen nhất dùng chu kỳ bán rã $h$: điểm gốc $c_0$, sau $a$ ngày còn $c_0 \cdot 2^{-a/h}$. Lấy $c_0 = 80$, $h = 7$. Tính tuổi của thẻ B từ ngày công bố, 2 ngày, được khoảng 65,6. Tính từ lần thấy tận mắt ở thẻ A, 47 ngày, được 0,76. Cùng một công thức, chỉ đổi đồng hồ.

Huy nhún vai. “Tôi thì cuối cùng cũng phải đặt ngưỡng: trên 40 thì chặn.”

“Thế thì viết thẳng ra,” Linh nói. $80 \cdot 2^{-a/7} \ge 40$ đúng khi và chỉ khi $a \le 7$. Tổng quát, điểm qua ngưỡng $\tau$ đúng khi $a \le h \log_2 (c_0/\tau)$. Với quyết định có/không, suy giảm mũ cộng ngưỡng chính là một **TTL**, hạn sống cố định, dài ngắn theo điểm gốc: 80 điểm sống 7 ngày, 60 điểm sống khoảng 4,1 ngày. Còn tên miền, địa chỉ IP và hash không chết cùng một nhịp; bản thảo của Iklody dẫn dưới đây nhận xét hash tệp thường không đổi theo thời gian, khác với địa chỉ. Một TTL chung cho mọi loại vì thế đã sai từ đầu. Đường cong mượt chỉ còn tác dụng khi đem xếp hạng nhiều chỉ báo có điểm gốc khác nhau.

Phương đưa ra một đường cong khác, trong bản thảo năm 2018 của Iklody và đồng tác giả, viết cho nền tảng chia sẻ MISP:

$$\text{score} = \text{base} \cdot \left(1 - \left(\frac{t}{\tau}\right)^{1/\delta}\right),$$

với $t$ là thời gian từ lần sighting cuối, $\tau$ là lúc điểm về 0, $\delta$ chỉnh độ cong. Ví dụ của họ: điểm gốc 80, $\tau$ là 7 ngày, muốn điểm còn một nửa sau 48 giờ, nên chọn $\delta = 0{,}55$.

Minh bấm máy tính để theo cho kịp, rồi bấm lại. “Em ra 71,8, không phải 40.”

Cậu đúng. Với $\delta = 0{,}55$, số mũ là $1/0{,}55$, và điểm chỉ còn một nửa sau khoảng 115 giờ. Muốn một nửa ở giờ thứ 48 thì $\delta$ phải gần 1,81; 0,55 là giá trị của số mũ $1/\delta$. Một chỗ đảo nghịch trong bản thảo, và ai chép tham số từ ví dụ sẽ giữ chỉ báo lâu hơn mình tưởng.

“Vậy đồng hồ nào, hạn bao lâu?” Huy hỏi. “Tôi cần số, không cần hình dạng đường cong.”

## Thử trên một kho chỉ báo giả

Chúng tôi không có kho chỉ báo nào biết chắc ngày từng cái hết đúng. Minh dựng một kho giả để hỏi một câu hẹp: tính tuổi từ đồng hồ nào thì ít chặn nhầm đồ đã chết hơn.

Mỗi chỉ báo còn đúng từ ngày 0 tới một ngày chết bốc ngẫu nhiên, trung bình 14 ngày. Một người thấy tận mắt nó vào một ngày bất kỳ trong quãng sống. Bản gốc và trung bình ba bản chép công bố sau lần thấy đó, mỗi bản trễ ngẫu nhiên, trung bình 14 ngày. Bản chép không mang thông tin mới. Rồi ta hỏi tại một ngày ngẫu nhiên trong 28 ngày sau bản công bố đầu, chỉ được đọc những bản đã ra trước ngày đó.

Linh đặt luật chấm trước khi ai chạy. Mọi cách xếp chỉ báo phải chặn đủ 80% số **còn đúng**, rồi mới so: trong những thứ đã chặn, bao nhiêu phần đã hết đúng. “Không thì cách nào chặn ít cũng trông giỏi.” Để làm được thế, ngưỡng của mỗi cách được chọn bằng chính đáp án: ta biết cái nào còn đúng. Ngoài đời không ai có đáp án đó, nên đây là phép so các đồng hồ, không phải cách đặt ngưỡng. Chẳng hạn cứ 1.000 chỉ báo có khoảng 156 còn đúng; giữ 80% nghĩa là phải chặn trúng 125 cái. Nếu để gom đủ mà một cách phải chặn 442 cái, thì 317 cái, hay 71,7%, là chặn nhầm đồ đã chết.

Ba cách được so: **bốc thăm**, không nhìn gì, làm đối chứng; tuổi tính từ **ngày công bố** mới nhất; tuổi tính từ **ngày thấy** ghi trong các bản. Minh cho chạy nhiều độ trễ công bố, mỗi mức 20 lần sinh.

| Trễ công bố trung bình | Bốc thăm | Theo ngày công bố | Theo ngày thấy |
|---:|---:|---:|---:|
| 0 ngày | 76,5% | 58,3% | 58,3% |
| 1 ngày | 77,6% | 60,9% | 60,7% |
| 3 ngày | 79,1% | 65,3% | 63,6% |
| 7 ngày | 81,5% | 72,0% | 67,6% |
| 14 ngày | 84,4% | 78,1% | 71,7% |
| 30 ngày | 88,2% | 83,6% | 76,4% |
| 60 ngày | 91,8% | 88,2% | 80,3% |

![Mô phỏng trên chỉ báo giả. Phần đã hết đúng trong số chỉ báo bị chặn, theo độ trễ công bố từ 0 tới 60 ngày. Theo ngày công bố: 58,3 tới 88,2 phần trăm. Theo ngày thấy: 58,3 tới 80,3. Bốc thăm: 76,5 tới 91,8.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/33e4e342-4c54-46be-81ce-99ae3c0f9e5c.png)

*Hình 33.1. Phần chỉ báo đã hết đúng trong số bị chặn, theo độ trễ công bố. Mô phỏng trên chỉ báo giả.*

Trên hình, hai đường ngày công bố và ngày thấy gần như dính nhau tới mức 3 ngày, rồi từ mức 7 ngày trở đi nở hẳn ra.

Cột cuối thắng là điều đoán được từ cách sinh: ngày thấy là thông tin gốc, ngày công bố là thông tin ấy cộng nhiễu. Cái đáng xem là thắng bao nhiêu. Công bố ngay hay trễ một ngày thì gần như không đáng. Trễ hai tuần, bằng tuổi thọ trung bình, thì chênh hơn sáu điểm.

Huy chỉ vào chính cột ấy. “Gần bảy mươi hai phần trăm thứ bị chặn là đã chết. Đó là cách *tốt* à?”

“Tốt hơn hai cột kia, trong kho này,” tôi nói. “Kho có nhiều đồ chết vì ta hỏi muộn so với tuổi thọ; đổi khung hỏi là con số đổi theo. Nhưng ở đây, tuổi một mình không đủ để tự động chặn gì cả.”

Linh cho thêm một cách chấm: tờ nào được nhiều bản nói tới thì chặn trước. Ở thiết lập ban đầu (trễ 14 ngày) nó ra 85,7%, kém bốc thăm một chút, và không mức quét nào nó hơn được bốc thăm. Kho này dựng để bản chép không mang gì mới, và càng để lâu càng nhiều bản chép. Nó không nói được gì về nhiều nguồn độc lập, thứ chúng tôi chưa mô phỏng.

## Khi bản tin không ghi ngày thấy

Minh quay lại thẻ B. “Ngoài đời nhiều tờ sẽ trống ô này. Em đặt luật an toàn: không ghi ngày thấy thì coi như cũ nhất, chặn sau cùng.”

“Cậu đoán nó ra sao?”

“Kém ngày thấy đầy đủ, nhưng vẫn hơn ngày công bố. Ít ra em không tin ngày giả.”

Cách tôi đem so cùng là: thiếu ngày thấy thì lấy tạm ngày công bố của chính tờ đó. Cả hai chạy với một giả định: bản gốc không ghi thì bản chép cũng không, vì người chép không biết hơn người viết. Trễ 14 ngày, đổi tỉ lệ chỉ báo mà bản gốc thiếu ngày:

| Chỉ báo thiếu ngày thấy | Thiếu thì lấy ngày công bố | Thiếu thì coi là cũ nhất |
|---:|---:|---:|
| 0% | 71,7% | 71,7% |
| 10% | 73,0% | 76,6% |
| 25% | 74,7% | 84,4% |
| 50% | 77,0% | 84,4% |
| 100% | 78,1% | 84,3% |

Chỉ nhìn ngày công bố là 78,1%. Từ 25% thiếu trở lên, luật “an toàn” của cậu tệ hơn cả cách không hề đọc ngày thấy, và không hơn gì bốc thăm.

Lý do nằm ở luật chấm. Khi một phần tư chỉ báo không có ngày, số còn lại không chứa đủ 80% đồ còn đúng. Luật của Minh phải chặn hết nhóm có ngày, rồi bốc trong nhóm trống. Ở hàng cuối không tờ nào có ngày, nên nó chỉ còn là bốc thăm, còn cách lấy tạm trở thành đúng cách theo ngày công bố.

“Không biết ngày không có nghĩa là cũ,” Phương nói. Ô trống là ô trống. Cậu đã biến nó thành một con số, con số tệ nhất, rồi xếp hạng theo đó.

Linh nhìn cột giữa. “Cách lấy tạm cũng đang mòn. Hơn ngày công bố 6,4 điểm khi đủ ngày, 3,4 khi thiếu một phần tư, 1,1 khi thiếu một nửa.”

Với trễ 7 ngày, ba con số ấy là 4,4, rồi 2,0, rồi 0,3. Khi ba phần tư trống, cách lấy tạm không còn hơn, có cấu hình còn kém ngày công bố gần hai điểm: trộn hai loại ngày vào một hàng đợi làm tờ trống ngày trông mới hơn tờ có ngày.

Nam hỏi về hạn sống. “Cứ đặt bảy ngày cho gọn được không?”

Minh đặt TTL 7 ngày tính từ ngày thấy, giữ nguyên trễ 14 ngày, và chỉ đổi tuổi thọ thật của chỉ báo, thứ người đặt hạn không nhìn thấy.

| Tuổi thọ trung bình thật | Giữ được bao nhiêu chỉ báo còn đúng | Phần đã chết trong số bị chặn |
|---:|---:|---:|
| 3 ngày | 90,1% | 88,0% |
| 14 ngày | 41,5% | 51,5% |
| 60 ngày | 21,1% | 21,6% |

Cùng một chữ “bảy ngày” là ba chính sách khác nhau. Với loại chết nhanh, nó giữ gần hết nhưng phần lớn thứ nó chặn đã chết. Với loại sống lâu, nó bỏ sót gần bốn phần năm.

Linh bắt cậu quét nốt trước khi ai chép vào sổ. Cậu đổi dạng phân phối tuổi thọ, số bản chép, khung hỏi và mức phải giữ. Cậu cho người ta thấy sớm hơn, muộn hơn, và cho một số bản “chép” thật ra là lần thấy mới.

Một điều đứng yên: khi mọi bản đều ghi ngày thấy, trung bình của cách theo ngày thấy không kém cách theo ngày công bố ở cấu hình nào đã chạy.

Độ lớn thì không đứng yên. Đòi giữ 95% thay vì 80%, phần hơn còn chưa tới hai điểm. Cho mọi chỉ báo cùng một tuổi thọ cố định, nó lên hơn ba chục điểm.

“Vậy tôi được quyền nói gì?” Huy hỏi.

“Đúng chừng này,” tôi nói. “Trong kho giả mà bản chép không mang gì mới, và khi mọi bản đều ghi ngày thấy, tính tuổi từ ngày thấy không tệ hơn tính từ ngày công bố.”

“Hơn bao nhiêu thì còn tùy,” tôi nói tiếp. “Tuổi thọ mũ trung bình hai tuần, giữ 80%: trễ công bố 14 ngày thì hơn 6,4 điểm, 7 ngày thì 4,4. Một nửa số chỉ báo trống ngày thì chỉ còn khoảng một điểm hoặc ít hơn. Trống nhiều hơn nữa thì tôi không hứa gì. Còn hạn bao nhiêu ngày thì kho giả không cho được, vì tuổi thọ là thứ chúng tôi tự đặt. Ngoài đời, ta chỉ thấy lúc một chỉ báo *còn* bị nhìn thấy, hiếm khi thấy lúc nó chết.”

## Chặn là một hành động, không phải một sự thật

Huy gấp tay. “Cuối cùng vẫn là tôi bấm.”

“Vậy đừng hỏi nó đúng không,” tôi nói. “Hỏi sai thì mất gì.” Gọi $p$ là xác suất tên miền còn độc hại. Chặn nhầm tốn $C$, bỏ lọt tốn $M$. Chặn có lợi khi chi phí kỳ vọng của nó, $(1-p)C$, nhỏ hơn của việc không chặn, $pM$, tức khi $p > C/(C+M)$. Chặn một tên chẳng phục vụ gì, gỡ được trong một phút, cứ cho $C = 1$, $M = 4$: ngưỡng là 0,2. Nếu đó là tên mà một dịch vụ đang dùng, $C = 20$: ngưỡng lên khoảng 0,83. Cùng con số 0,31 của Linh, một bên chặn, một bên không.

“Con 0,31 đó là bịa,” anh nói.

“Bịa,” tôi nói. “Mà nếu thẻ A có ghi `confidence` 70 thì đó cũng chưa phải $p$. Nó là mức tin của người viết, chưa ai đối chiếu xem trong mười lần họ ghi 70 thì mấy lần đúng.”

Cái chúng tôi làm được hôm nay hẹp hơn: hành động rẻ và đảo ngược được thì đi trước với bằng chứng mỏng, có hạn gỡ và có người chịu trách nhiệm gỡ; hành động đắt thì chờ người đọc.

## Tình báo mối đe dọa và vòng của nó

Phương gõ ngón tay lên hai tấm thẻ. “Cái này mới là nguyên liệu, chưa phải tình báo.” Theo NIST, **threat intelligence** là thông tin về mối đe dọa đã được gom, biến đổi, phân tích, diễn giải hoặc làm giàu để có đủ bối cảnh cho việc ra quyết định. Một tên miền nằm trơ trong danh sách chưa qua bước nào ngoài gom.

Con đường đi tới đó thường được vẽ thành một vòng. Có nhiều mô hình chia pha khác nhau; nhóm về tình báo mối đe dọa của FIRST chọn sáu pha: định hướng, thu thập, xử lý, phân tích, phổ biến, phản hồi. Cô bắt chúng tôi đặt tên miền S2 vào từng pha.

| Pha | Việc phải làm | Với S2 sáng nay | Còn thiếu |
|---|---|---|---|
| Định hướng | nói rõ phục vụ quyết định nào | câu hỏi của Huy: chặn không | người ký quyết định |
| Thu thập | lấy và giữ bản gốc, lúc nhận | chưa có báo cáo thật | nguồn |
| Xử lý | tách chỉ báo, ghi các mốc | làm tay trên thẻ bịa | parser |
| Phân tích | lineage, mâu thuẫn, mức chắc | ví dụ 0,31 | $p$ đã đối chiếu |
| Phổ biến | đưa đúng người, kèm điều chưa biết | chưa đưa ai | màn hình |
| Phản hồi | ghi người dùng đã làm gì, đúng hay nhầm | chưa có | dữ liệu để chọn hạn |

“Vòng” là vì pha cuối sửa pha đầu. Với chúng tôi, phản hồi cũng là nơi duy nhất sinh ra dữ liệu để một ngày nào đó chọn hạn và kiểm $p$.

Tôi chốt cho AEGIS: mỗi mục thông tin ngoài đi qua đủ sáu pha đó, với ba điều kiện. Ngày thấy và ngày công bố nằm ở hai ô; thiếu ngày thấy thì được xếp tạm theo ngày công bố, nhưng màn hình phải nói đó là ngày công bố, và ta đếm tỉ lệ ô trống. Câu hỏi về quá khứ chỉ đọc $G_t$ của lúc đó. Và không điểm nào tự bấm chặn. H1 và H3 đứng nguyên. Không thẻ nào trên bàn là chuyện đã xảy ra.

Huy điền ba cột cho thẻ B. Ai viết: Y. Còn đúng tới bao giờ: không ghi. Tới cột giữa, anh định chép “2/6”.

Phương giữ cổ tay anh, gạch ô đó và viết *không ghi*. Rồi cô đẩy cả hai thẻ sang cho Minh.

“Khi tờ thật tới, nó sẽ không gọn bốn dòng thế này,” cô nói. “Nó dài hàng chục trang, và câu cho biết ai thấy, thấy hôm nào, nằm đâu đó bên trong. Cậu phải chỉ cho tôi đúng câu đó, đừng kể lại.”

Minh xoay tấm thẻ trong tay. “Kho của chị có bao nhiêu báo cáo dài như thế?”
