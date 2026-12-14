---
title: "Chương 45: Bàn giao câu hỏi chưa có lời giải"
datePublished: 2026-12-14T09:27:16.037Z
cuid: cmxn2jvpw000202nshpcc9d5h
slug: ai-for-cybersecurity-son-45ch-v4-ch045
tags: ai, machine-learning, cybersecurity

---

## Thứ Hai, 15/6

Anh Tuấn chiếm ghế cuối bàn trước tất cả mọi người, máy gập lại, một quyển sổ mở. Huy vào sau, ôm tập hồ sơ 22/4: hôm nay đúng là ngày anh hẹn xem lại vụ. Phương, Nam, Linh ngồi dọc cạnh cửa. Vẫn phòng họp nhỏ ấy, nơi chiều 28/4 Minh mở laptop ra với ba bản ghi. Ghế thiếu một cái, Nam kéo thùng thiết bị cũ ra ngồi.

“Ai trình?” anh Tuấn hỏi lại câu hôm thứ Năm.

“Minh,” tôi nói. “Tôi dẫn buổi. Tôi được hỏi, không được trả lời hộ.”

Minh nhìn tôi như thể tôi vừa rút mất cái phao. Tôi giữ đúng lời được gần bốn mươi phút.

Cậu không mở sơ đồ. Cậu kẻ lên bảng ba cột: **đã chạy trên dữ liệu giả**, **mới vẽ**, **chạy rồi mà vẫn lọt**. “Hôm đầu anh Sơn bắt em tách *thấy*, *nghi*, *biết*,” cậu nói. “Hôm nay em tách cái hệ của mình.”

Anh Tuấn không nhìn bảng. “Tôi đọc ba cột sau. Trước hết: đêm nay có một lần export y như hôm 22. AEGIS làm gì?”

“Không làm gì ạ. Không dịch vụ nào của nó đang chạy.”

“Vậy hai tháng qua tôi có cái gì?”

## Đi theo một lần export

Minh đứng im một lúc. Tôi đã định mở miệng. Cậu lau cột giữa, vẽ một đường ngang, và đặt lên đó chính lần export anh vừa hỏi: log về, engine xét, mô hình chấm, thẻ in, người điều tra, đề xuất hành động, hệ chạy nền. “Giả sử mọi thứ mình đã thử đều được lắp vào. Nó đi qua từng chặng, và ở mỗi chặng em nói hai câu.”

| Chặng | Đã thử gì | Còn lọt, hoặc mới vẽ |
|---|---|---|
| Log về | giữ riêng giờ nguồn và giờ nhận; ô thiếu có trạng thái và lý do | đồng hồ NAT, flow, EDR chưa biết; gateway không ghi cổng nguồn |
| Engine xét luật | chưa thử gì thêm ngoài luật đang có | chỉ ghi khi trúng; bản ghi quyết định cho mọi dòng mới là mẫu |
| Mô hình chấm | trình nạp chặn các đòn đã thử từ thư mục gói, khi dấu duyệt cất ngoài | một mô hình không bao giờ báo, nếu được duyệt, vẫn nạp; không có luồng thật |
| Thẻ giải thích | do mã in, không xác suất cho nhóm nhiều đích | mới phác, chưa người trực nào dùng |
| Điều tra, kiểm chéo | nhiều worker và verifier trên case giả | V7, bản cho nhiều worker điều tra, chưa ký |
| Đề xuất hành động | hai chữ ký, phiếu do mã so trường | cổng tin hệ nguồn: phiếu giả lập thẳng trong hệ phiếu, khi không có phiếu khác, được thực thi |
| Chạy nền (V8), học lại rồi thay bản (V9) | vòng phục vụ mô phỏng, chốt canary | nhật ký viết lại cho khớp vẫn qua chốt; dịch vụ chưa có người nhận cuộc gọi đêm |

“Ô nào đã thử thì đỗ đúng bài của nó, còn có ô chưa thử gì,” Minh nói. “Nhưng câu anh cần là: người trực nhìn vào có hiểu đúng chuyện đã xảy ra không. Không ô nào kiểm câu ấy.”

Linh gật. “Cái đó có tên. Đừng tự đặt.”

Tên nó là **emergence**, tính trồi. NIST SP 800-160 mô tả thuộc tính trồi là thuộc tính chỉ có nghĩa khi gán cho cả khối, không gán được cho phần tử riêng nào, và kể an toàn, an ninh, độ tin cậy, khả năng chống chịu trong số đó. Tài liệu ấy nói thêm rằng trồi là hành vi sinh ra từ cách các phần tử ghép lại, ngoài tập hành vi của từng phần tử; có cái mong muốn, có cái không.

Nói bằng đồ của mình: dấu băm kiểm đúng byte, hàng vàng kiểm đúng số đếm, chốt canary kiểm đúng nhật ký nó được đưa. Ghép ba cái đúng ấy không tự ra một câu đúng về người ngồi sau `WS-0417`. Vì vậy **tư duy hệ thống** ở đây không phải vẽ thêm hộp. Nó là chọn một kết cục mình quan tâm, đi ngược từ đó qua mọi mối nối, và hỏi ở mỗi mối: giả định nào của chặng trước đang được chặng sau coi là đã kiểm? Thẻ chỉ được in khi điểm vượt ngưỡng, nên người đọc thẻ không thấy gì về những dòng nằm dưới. Cổng hai chữ ký so trường phiếu mà không biết ai ghi được vào hệ phiếu.

“Và không có điểm cuối,” Phương thêm, đọc từ máy mình. Cùng tài liệu viết rằng không hệ thống nào đem lại an ninh tuyệt đối, vì giới hạn của sự chắc chắn ở con người, bất định trong suốt vòng đời, và ràng buộc chi phí, thời hạn, tính khả thi.

Anh Tuấn gạch một dòng trong sổ. “Được. Không tuyệt đối. Vậy vụ của tôi tuyệt đối đến đâu?”

## Đến đâu rồi

Huy mở hồ sơ, nhưng không đọc. Anh đẩy nó sang cho Minh.

Cậu đọc chậm hơn lúc trình cái bảng. 09:00:00, `svc-report` đăng nhập từ `WS-0417`. 09:01:00, máy ấy tra một tên miền lạ; tiến trình tra là `syncclient.exe`, chạy dưới tài khoản người được cấp máy. 09:01:49, `python.exe` của tác vụ report-rerun, chạy dưới `svc-report`, mở kết nối tới gateway. 09:01:50, một token được cấp cho client `svc-report`, mã `tok-4471`. 09:02:00, export trả 200, 2,1 MB. Token hết hạn lúc 10:01:50 cùng ngày, sáu ngày trước khi chúng tôi treo nó.

“Đấy là phần có bản ghi,” Minh nói. “Bảng lúc đầu em xếp theo giờ pipeline nhận nên đặt truy vấn tên miền ra sau lần export. Chỗ đó xong rồi. Phần còn lại thì...” Cậu đếm. Không session nào nối lần đăng nhập với token. Dòng NAT và flow của `WS-0417` là một kết nối, nhưng gán lần xin token cho nó còn đứng trên đồng hồ NAT chưa ai xác minh. Gateway không ghi cổng nguồn, nên `198.51.100.31`, máy kia sau cùng NAT, chưa bị loại khỏi export. Không ai biết 2,1 MB ấy chứa gì. Lần chạy 22/4 chưa thấy phiếu. Cái tên miền không nằm trong luật hôm đó, và chưa gì nối nó với lần export.

“Sự cố hay không?” anh Tuấn hỏi.

“Chưa tuyên bố ạ. H1, tác vụ đặt sẵn chạy hợp lệ, vẫn mạnh hơn. H3, máy bên trong bị chiếm, chưa loại.”

“Đúng câu tuần trước.”

“Vâng. Nên em làm thêm một việc, tự làm, chưa ai soát.”

Năm mươi bốn ngày kể từ sáng 22/4. Nhóm có một danh sách món đang chờ: chủ tác vụ trả lời, người đã được nhắc nhiều lần mà im; metadata của lần export từ dịch vụ báo cáo; đồng hồ NAT và flow, phần Nam; hai câu gửi đội gateway; đồng hồ, cổng nguồn và Logon ID từ đội máy trạm. Riêng với chủ tác vụ còn một thư nhắc mới, gửi kèm tên người chấp nhận rủi ro, Huy soạn từ thứ Tư và chưa gửi vì chờ chữ ký. Chúng tôi nhắc nhau về danh sách này như thể khi đủ thì vụ tự khép. Minh hỏi câu mà tôi chưa hỏi: nếu mai cả năm món cùng về, câu nào *chốt được*?

## Những thế giới còn đứng được

Cách làm của cậu là liệt kê **thế giới khả dĩ**. Mỗi thế giới là một cách trả lời trọn vẹn cho các câu đang hỏi. Cậu viết hai câu:

- $A$: có người đủ quyền đã yêu cầu lần chạy 22/4;
- $C$: `WS-0417` lúc ấy đang bị người ngoài điều khiển.

Hai câu độc lập nhau nên có bốn thế giới, kể cả thế giới lần chạy được yêu cầu đàng hoàng trên một cái máy đã bị chiếm. Đó là lý do H1 và H3 không loại nhau. $C$ hẹp hơn H3: H3 nói về một máy bên trong, $C$ chỉ hỏi về `WS-0417`; máy `.31` mà bị chiếm thì không nằm trong câu này.

Huy đọc tới đây thì đưa tay. “Thế giới của cậu không có `.31`.”

Minh khựng lại, rồi thêm câu thứ ba, $B$: lời gọi export đi từ `.31` chứ không phải `.23`. Tám thế giới. Cậu chạy lại chương trình ngay tại bàn.

Sau đó tới phần cậu phải tự khai. Với mỗi món $i$ và mỗi thế giới $w$, cậu viết tập $R_i(w)$ những câu trả lời món ấy *có thể* đưa ra nếu thế giới đúng là $w$. Một bộ câu trả lời $o$ giữ lại:

$$K(o) = \{\, w \in W : o_i \in R_i(w) \text{ với mọi món } i \,\}.$$

Câu $q$ **chốt được** giá trị $v$ nếu có một bộ $o$ khiến $K(o)$ không rỗng và mọi thế giới trong đó đều cho $q = v$. “Chốt được” chỉ nói là có khả năng. Không phải sẽ chốt.

```
với mỗi bộ câu trả lời o (năm món, mỗi món hai câu: 32 bộ):
    K = các thế giới w mà mọi món i có o_i ∈ R_i(w)
    nếu K rỗng: bỏ qua
    với mỗi câu q: nếu mọi w trong K cho cùng giá trị v:
        ghi "q chốt được v"
```

Hai dòng khai đầu tiên dễ đọc. Chủ tác vụ, giả định là người có quyền, nhớ đúng và nói thật, đáp “tôi có yêu cầu” khi $A$ đúng và “không” khi $A$ sai. Metadata trả “giống lượt thường” hoặc “khác lượt thường”; cậu giả định một lượt chạy được yêu cầu thì luôn giống, còn lượt không được yêu cầu thì giống hay khác đều có thể.

Ba món còn lại, cậu khai rằng câu nào cũng có thể xuất hiện ở mọi thế giới. Nam phản đối: “Đồng hồ NAT quyết được máy nào xin token.”

“Máy nào *xin* ạ. Token kiểu bearer thì ai cầm cũng dùng được. Xin từ `.23` rồi chép sang máy khác vẫn gọi được, nên nó không đóng được $B$.” Đội gateway được hỏi về mốc giờ và phiên bản parser, không câu nào chạm tới ai được phép hay ai gọi. Đội máy trạm được hỏi về đồng hồ, cổng và mã phiên đăng nhập: chúng nối tiến trình với kết nối, còn kẻ điều khiển được máy thì làm cho tiến trình hợp lệ chạy được.

Linh đọc kỹ bảng khai. “Đây không phải phép đo. Máy chỉ lấy giao những gì cậu viết.”

“Vâng. Chị cãi từng dòng được, vì nó nằm ra đó.”

Chương trình ra bảng này.

| Cái gì đã về | $A$: được yêu cầu | $C$: máy bị chiếm | $B$: đi từ `.31` |
|---|---|---|---|
| chỉ chủ tác vụ | chốt được có hoặc không | không chốt | không chốt |
| chỉ metadata | chỉ chốt được “không” | không chốt | không chốt |
| chỉ một trong ba món còn lại | không chốt | không chốt | không chốt |
| cả năm cùng về | chốt được có hoặc không | **không chốt** | **không chốt** |

Phòng im. Huy kéo cái bảng về phía mình, dò dòng cuối hai lần.

“Khoan,” tôi nói chen, và thế là phá lời hứa. “Metadata là thứ duy nhất nói về dữ liệu. Tôi cược nó nặng nhất.”

“Hàng thứ hai ạ,” Minh đáp, mắt không rời bảng. “Nó chỉ bác được.”

Metadata vẫn nặng cho câu *cái gì đã ra ngoài*, câu không có trong tám thế giới này. Còn với câu được phép, một bản metadata trông bình thường không cho thêm gì.

“Còn một chỗ em sai lúc đầu,” Minh nói. Bản đầu chưa có dòng *K rỗng thì bỏ qua*. Chủ tác vụ đáp “có” mà metadata báo “khác” thì không thế giới nào sống sót: hai lời chọi nhau, nghĩa là một giả định sai hoặc một người nói sai. Nhưng “mọi thế giới trong một tập rỗng đều có $C$ sai” là một câu đúng về logic. Bản đầu vì thế in ra rằng cả ba câu chốt được cả hai chiều. Trong 32 bộ có 8 bộ rỗng kiểu ấy. “Em thấy nó bảo chứng minh được máy sạch nên biết là hỏng. Nếu nó chỉ sai ở cột $A$ thì chắc em tin.”

## Linh và Huy phá

Linh đi trước, vào dòng đầu. “Người ta nhớ nhầm. Chuyện đã gần tám tuần.”

Minh cho chủ tác vụ được đáp cả hai câu ở mọi thế giới. $A$ lúc ấy chỉ còn chốt được “không”, nhờ metadata.

Huy tiếp. “Người vận hành chạy bù cuối kỳ thì lấy khoảng khác. Được phép mà vẫn *khác*.” Cậu sửa dòng metadata. Cả ba cột trống.

“Vậy mọi hy vọng về câu được phép,” Huy nói, “treo trên việc ta tin một người nhớ đúng, và tin lượt hợp lệ nào cũng giống nhau.”

“Ghi luôn điều này,” Linh nói. “Cột trống là do dòng khai, không phải máy tìm ra.” Cột $A$ chỉ trống khi bỏ cả hai niềm tin vừa nói. $C$ trống vì dòng máy trạm được khai là không phân biệt gì. $B$ trống vì dòng gateway và dòng đồng hồ cũng khai như thế. Đổi một trong các dòng ấy là cột đổi.

Cột $C$ thì không cần Huy phá, nó trống sẵn. Minh cho tôi xem cậu đã thử thêm một món không ai xin: đem `WS-0417` ra xem. Giả sử phép xem không báo nhầm nhưng có thể sót. Kết quả: $C$ chốt được “có”, không bao giờ chốt được “không”. Máy sạch dưới mắt một người xem không phải máy sạch. Và phép xem ấy chỉ phủ `WS-0417`, không phủ `.31`.

“Trong danh sách của mình không có món nào như thế,” Phương nói chậm. Cô lật hồ sơ, rồi lật ngược lại. Chúng tôi đã xin đồng hồ của máy ấy, cổng của máy ấy, mã phiên trên máy ấy. Không món nào trong đó xin xem trên máy có gì không nên có. Bản EDR hôm 1/5 cho biết tiến trình nào gọi; nó không nói máy sạch.

Linh chưa xong với công cụ. Cô xóa một nhánh trong dòng khai của đội máy trạm, cái lỗi quên `else`: ở mọi thế giới máy sạch, món ấy không trả câu nào. Chương trình lập tức báo $C$ chốt được “có”. Minh đã phòng: một phép kiểm đòi mọi món ở mọi thế giới phải có ít nhất một câu trả lời hợp lệ, và nó từ chối bảng này. Cô sửa lại cho đủ nhánh nhưng khai sai: *“phiên đăng nhập khác” chỉ xảy ra khi máy bị chiếm*. Phép kiểm nhận. $C$ lại chốt được “có”.

“Hợp lệ về hình thức,” cô nói. “Sai về đời. Chương trình không biết người vận hành có thể tự đăng nhập chạy tay.”

“Nó cũng không biết câu thứ tư, nếu chưa ai nghĩ ra,” Huy nói. Anh vừa tự chứng minh điều đó một lần với `.31`.

Đó là chỗ tôi muốn Minh dừng lại lâu. Ba cột của buổi đầu vẫn là ba cột, chỉ có điều giờ cột *nghi* được viết ra hết cỡ, thành tám dòng, và cột *biết* là thứ còn đúng trong mọi dòng chưa bị gạch. Cái giá là danh sách dòng do người viết. Chắc chắn tới đâu cũng chỉ là chắc chắn bên trong danh sách ấy.

## Lá thư

Anh Tuấn nãy giờ không ghi gì. “Cậu đang bảo tôi đừng chờ?”

“Em bảo chờ cái gì thì được cái gì ạ.”

“Hôm thứ Tư tôi nói: đủ hai bản ghi gốc và câu truy vấn thì tôi ký, hoặc nói vì sao không. Anh Nam?”

Nam xoa gáy. “Chưa đưa. Nhật ký NAT ở thiết bị chỉ giữ mười bốn ngày, nên trên thiết bị dòng ngày 22 đã hết từ đầu tháng Năm, mà bản đóng băng chiều 28 không gồm nó. Tệp gốc hôm thứ Tư tôi nói tới có một dòng NAT, một dòng flow và phép nối tôi viết. Dòng NAT trong đó có đúng là bản tách từ thiết bị, kiểm được bằng hash, hay không thì tôi chưa xác nhận.”

Anh Tuấn nhìn anh một lúc, rồi quay sang bảng của Minh. “Tôi đòi hai bản ghi ấy vì không muốn ký lên một dòng NAT mà chưa thấy nó được nối từ đâu. Thư này có cần dòng đó không?” Huy lắc đầu. “Vậy bỏ nó ra. Điều kiện không được miễn. Dòng cần kiểm không còn nằm trong thứ tôi ký. Hai bản ghi, anh Nam vẫn nợ hồ sơ.” Anh chỉ vào cột $A$. “Còn thư, trong bảng này, là món duy nhất trả lời được câu được phép theo cả hai chiều. Tôi đã bắt nó đợi nhầm thứ.”

Phương mở hệ phiếu trước khi ai kịp đưa bút. Cô chạy đúng câu khai cho một lá thư: tìm phiếu theo tác vụ và ngày, không lọc thêm tài khoản hay máy, kẻo một phiếu ghi máy khác bị bỏ sót. Anh Tuấn kéo màn hình về phía mình, đọc lại điều kiện rồi đọc kết quả. Không phiếu nào trả về. Cô ghi vào hồ sơ hệ đã tìm, giờ vừa tìm và nơi chưa tìm. “Đây là *chưa thấy*,” cô nói. “Lịch thay đổi thì đã xem. Phê duyệt ngoài lịch thì chưa.” Thư sửa theo đúng câu ấy: ngày ấy có một lần chạy, chúng tôi chưa thấy phiếu trong hệ phiếu, người nhận có yêu cầu nó không, hoặc ai có thể đã yêu cầu. Không chữ *sự cố*, không tên người dùng máy, và gửi kèm quản lý của người ấy cùng tên người chấp nhận rủi ro.

Huy là người đề nghị. Phương ký vai người trực. Anh Tuấn ký, rồi giữ bút trên giấy thêm một nhịp. “Nếu người ta trả lời *có*, tôi đóng vụ được chưa?”

“Chốt được câu yêu cầu, nếu tin người ấy,” Minh nói. “Không nói gì về máy.”

“Vậy tôi không đóng vụ bằng một lá thư.”

Huy gửi. Không chương trình nào gửi hộ; anh bấm bằng tay, từ hộp thư của mình, và ghi giờ vào hồ sơ.

## Giao cho ai

“Câu cuối của tôi không phải về kỹ thuật,” anh Tuấn nói. “Mai anh Sơn nghỉ ốm thì tôi giao cái này cho ai?”

Minh nhìn tôi. Tôi nhìn ra cửa sổ.

Để trả lời mà không biến nó thành lời khen, Linh đề nghị mượn khung NICE, khung mô tả nhân lực an ninh mạng của NIST. Ở đó **Task** là hoạt động hướng tới mục tiêu của tổ chức, **Skill** là khả năng thực hiện một hành động quan sát được, còn **Competency** là cơ chế để tổ chức đánh giá người học, gồm tên, mô tả, cách đánh giá và các phát biểu Task, Knowledge, Skill đi kèm. Phần đáng mượn là *cách đánh giá*: ô nào không nói được đã xem cậu ấy làm gì thì không được điền. Bảng dưới là của chúng tôi, không phải của NICE.

| Việc | Đã quan sát | Mức đề nghị hôm nay |
|---|---|---|
| Dựng dòng thời gian từ nhiều nguồn | tự nhận ra bảng xếp theo giờ nhận | tự làm; người khác soát đồng hồ |
| Viết phép kiểm cho một cổng rồi tự phá | đã phá được cổng của mình; người khác vẫn tìm thêm lỗ | tự làm vòng đầu; không tự tuyên bố cổng đạt |
| Thiết kế nhãn và đánh giá | từng đề nghị gán lành cho vụ chưa đóng, bị chặn | làm cùng Linh |
| Trình một vụ cho người quyết | hôm nay, lần đầu | làm, có người ngồi cạnh |
| Trực một dịch vụ lúc đêm | chưa có dịch vụ | **chưa đánh giá**, khác với chưa đạt |

Huy đặt ngón tay lên hàng thứ hai. “Bản đầu viết *tự làm*. Cổng của cậu ấy còn lọt ở chỗ người khác tìm ra. Tự làm tới đâu?” Minh sửa thành câu trong bảng: tự viết, tự phá vòng đầu, không tự nói là đạt. Huy đọc lại rồi mới nhấc tay.

“Thiếu khóa, thu hồi, cô lập, ký,” anh Tuấn nói.

“Cái đó không phải kỹ năng ạ. Đó là quyền.”

“Đúng. Tôi cấp, và hôm nay tôi không cấp. Vậy tôi giao cho cả bảng này, không giao cho một người.”

Đúng ý tôi, nên lần này tôi giữ được lời. Linh thì chưa cho gấp sổ. “Bàn giao không phải chuyển một thư mục,” cô nói. “AI RMF 1.0, khung quản lý rủi ro AI của NIST, đòi ghi giới hạn hiểu biết của hệ và cách người ta giám sát đầu ra của nó. Nó cũng đòi ghi những rủi ro sẽ không đo, hoặc không đo được. Cái của mình đâu?”

Minh viết xuống dưới ba cột những thứ về ngày 22 mà chờ thêm không lấy lại được: cổng nguồn ở gateway, vì nó không ghi; nội dung lần export, vì gateway cũng không ghi; flow của `.31`, vì đã hết hạn giữ; việc engine đã xét truy vấn tên miền hay chưa, vì nó chỉ ghi khi trúng. Dòng NAT gốc cậu để riêng, ghi *chưa biết còn bản nào*.

Phần còn lại xếp theo một luật đơn giản: cái gì mất dần theo thời gian làm trước, cái gì chặn cái khác làm trước, và không việc nào không có tên. Mấy món đang chờ Huy nhận giữ, khỏi chép vào bảng.

| Thứ tự | Việc | Ai giữ | Coi là xong khi |
|---|---|---|---|
| 1 | tìm bản tách của dòng NAT; thử khôi phục bản đóng băng 28/4 | Nam | biết còn hay không; bản đóng băng dựng lại được, từng tệp khớp bản kê |
| 2 | kiểm phê duyệt ngoài lịch cho lần chạy 22/4 | Phương | ghi đã hỏi ai, xem ở đâu, thấy gì |
| 3 | soạn yêu cầu xem `WS-0417` | Phương soạn, anh Tuấn quyết | có văn bản nói xem gì, ai xem, người dùng máy được bảo vệ ra sao |
| 4 | người nhận cuộc gọi cho dịch vụ AEGIS; người phê SLO, tức mục tiêu mức dịch vụ | anh Tuấn | có tên |
| 5 | điều kiện còn thiếu của V7; sau đó mới tới nền chạy V8 và vòng học lại V9 | Huy, Minh; Nam, Linh | từng điều kiện có phép thử; V8, V9 chỉ mở sau việc 4 |

Phương dừng ở dòng ba. “Người ngồi sau máy đó chưa bị ai kết luận gì. Soạn thì tôi soạn. Chưa ai được chạm vào máy.” Anh Tuấn ghi nguyên câu. Dòng hai thì cô tự nhận trước khi ai hỏi: tìm thấy một phê duyệt là trả lời được câu được phép, còn không thấy thì chưa trả lời gì.

Dòng một là dòng Nam không cãi. Hôm 29 hash khớp; từ đó chưa ai trong những gì chúng tôi biết thử dựng lại bản ấy từ đầu.

“Nói cho khỏi lẫn,” Huy bảo, ngón tay trên dòng bốn. “Truy vấn tôi viết hôm 28 vẫn chạy, người trực SOC đêm đọc, thấy gì thì gọi chị Phương. Nó hỏi đúng bốn câu, và nó không phải AEGIS. Còn dịch vụ kia mà chạy thì đêm ai nhận?”

Anh Tuấn nhìn dòng ấy khá lâu. “Tôi nhận việc tìm người. Chưa có tên thì dịch vụ chưa chạy.”

Ngoài bảng, Minh ghi thêm bốn việc chưa xếp thứ tự, tất cả đều chưa xong:

- tên miền của S2: vì sao `syncclient.exe` hỏi nó và nguồn tin nào nói về nó; Phương giữ, hồ sơ chưa có kết quả.
- `198.51.100.31` là máy nào: tra trên bảng cấp phát ngày 22; Nam giữ, chưa có tên máy.
- hai phép so Linh còn nợ: luật đồ thị viết tay đối với Euler bản dự đoán (một mô hình đồ thị chấm cạnh chưa thấy), và một mô hình đọc ngữ cảnh đối với cách lấy trung bình vector từ; Linh giữ, chưa chạy.
- hai câu gửi đội gateway hôm 4/5, nghĩa của mốc 09:02:00 và phiên bản parser: Huy giữ, chưa hồi âm.

## Trà đá

Ba giờ chiều, mọi người đã đi. Minh quay lại phòng họp nhỏ với hai ly trà đá, đẩy một ly sang tôi.

“Phí tư vấn em trả trước.”

“Đắt không?”

“Một câu thôi ạ. Nếu người ta trả lời *có*, em ghi gì vào dòng máy?”

“Đúng cái đang có.”

“Chưa ai xem.”

“Ừ.”

“Rồi xem xong, không thấy gì?”

“Thì ghi không thấy gì, xem ở đâu, bằng cách nào, ai xem.”

Cậu xoay cái ly. “Vậy bao giờ vụ đóng?”

Tôi đã có sẵn ba câu nghe được và bỏ cả ba. “Tôi không biết,” tôi nói. “Có thể đến một ngày anh Tuấn quyết rằng thôi tìm. Đó là một quyết định, không phải một phát hiện, và người trình phải nói cho anh ấy biết anh ấy đang quyết khi còn mù ở đâu.”

“Người trình là em ạ?”

“Hôm nay là cậu.”

Minh mở hồ sơ vụ. Sau dòng giờ gửi thư chưa có gì. Cậu không đóng cửa sổ, chỉ kéo nó sang một bên, lấy bút và hỏi tôi, nếu là một người đọc hồ sơ này lần đầu, chưa nghe chúng tôi nói câu nào, thì tôi sẽ nghi thế giới nào chúng tôi quên chưa viết. Tôi cầm ly lên. Lần này đá còn nguyên, và tôi vẫn đang nghĩ.
