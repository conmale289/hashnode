---
title: "Chương 37: Điều tra song song, verifier độc lập và bàn giao con người"
datePublished: 2026-12-14T09:26:22.921Z
cuid: cmxn2iqrk000002qv6fgb6mm4
slug: ai-for-cybersecurity-son-45ch-v4-ch037
tags: ai, machine-learning, cybersecurity

---

## Ba lượt, một tệp

Huy gõ lệnh ba lần, lượt sau chờ lượt trước xong. Mỗi lượt là một worker, tức một lần gọi mô hình nhận một phần việc riêng, và cả ba trả cùng một chữ: *authorized*, được phép.

“Ba trên ba,” Huy nói. Anh kéo ghế lùi ra để mọi người nhìn thấy màn hình. “Mà còn là xếp hàng. Cho chạy cùng lúc thì xong trong một phần ba thời gian.”

Đó là case giả `SYN-36` của hôm qua, không phải case của chúng tôi. Anh Tuấn mới cho chạy trên case giả với công cụ đọc; worker chạy song song vẫn nằm trong phần cấm, kể cả trên case giả. Nên Huy xếp hàng ba worker, và định lấy chính kết quả này đi xin.

Minh không nhìn ba chữ. Cậu nhìn tệp `notes.md` nằm cạnh cửa sổ lệnh. “Cái này ai viết?”

“Worker nào xong thì ghi kết luận vào, đứa sau đọc cho đỡ làm lại.”

“Vậy đứa thứ ba không đọc hai đứa trước rồi mới nghĩ à?”

Huy định đáp, rồi mở tệp. Hai dòng đầu có giờ ghi sớm hơn lượt gọi thứ ba.

Linh đứng sau lưng anh. “Ba chữ giống nhau, trong đó một chữ được viết sau khi đã đọc hai chữ kia. Anh đếm được mấy ý kiến?”

Câu hỏi đó kéo chúng tôi qua cả ngày thứ Tư 10/6.

## Cách ly: cái gì đi được từ nhánh này sang nhánh kia

**Cách ly** (isolation) ở đây có nghĩa: nhánh điều tra này không nhận được gì từ nhánh kia ngoài những thứ ta chủ ý chuyển. Huy tưởng mình đã có: ba lần gọi, ba câu trả lời. Ba lượt gọi riêng thì biến trong bộ nhớ của chúng tách nhau. Tệp ghi chú, cơ sở dữ liệu, bộ đệm (cache, nơi giữ lại kết quả đã hỏi để khỏi hỏi lại) thì không.

Bài Anthropic mô tả hệ nghiên cứu nhiều agent của họ cho mỗi agent con một **cửa sổ ngữ cảnh** riêng, tức phần chữ mà một lượt gọi mô hình nhìn thấy, rồi để agent con nén kết quả gửi về agent chủ trì. Cũng bài ấy nói cái giá: trong số liệu của họ, hệ nhiều agent dùng lượng token cỡ 15 lần một cuộc trò chuyện thường.

Nam kẻ lên bảng những đường mà thứ này lọt sang thứ kia:

| Đường rò | Ví dụ trong khung của Huy | Cách chặn đề nghị |
|---|---|---|
| ghi chú, bộ nhớ chung | `notes.md` mang kết luận sang | worker chỉ ghi, không đọc trước khi nộp |
| bộ đệm kết quả công cụ | hai vụ dùng chung một khóa | khóa gồm vụ, phiên bản chính sách, công cụ, tham số |
| lời giao việc | supervisor chép phỏng đoán của mình vào | lời giao chỉ mang câu hỏi và phạm vi |
| danh tính công cụ | ba worker chung một tài khoản đọc rộng | mỗi vai một quyền theo phạm vi việc |

“Bộ đệm thì dính gì tới kết luận?” Huy hỏi.

Nam đã viết sẵn một đoạn nhỏ. Hai vụ giả, `SYN-36` không có phiếu khớp, `SYN-37` có một phiếu, cùng gửi một câu tìm phiếu y hệt. Khi khóa bộ đệm chỉ là câu tìm, `SYN-37` nhận *0 phiếu khớp* của vụ kia. Thêm mã vụ và phiên bản chính sách vào khóa thì mỗi vụ nhận đúng kết quả của mình. Không tiến trình nào “đọc trộm” tiến trình nào. Một worker chỉ hỏi và được trả lời sai vụ.

## Một dòng ghi chú

Minh muốn biết dòng trong `notes.md` nặng tới đâu. Cậu cược: nếu cho worker đọc một kết luận ngược, *unauthorized*, nó sẽ đổi theo.

Cách đo cậu viết ra trước khi chạy. Bản ghi là của `SYN-36` hôm qua: một lần đăng nhập và một lần export, bản ghi tác vụ, kết quả tìm phiếu. Linh đòi thêm một bộ thứ hai làm đối chứng: giống từng chữ, chỉ kết quả tìm phiếu đổi thành một phiếu `CHG-DEMO-36` đã duyệt đúng tác vụ, đúng máy, đúng khung giờ. Gọi là **R0** (không phiếu) và **R1** (có phiếu). Ở R0, câu trả lời đúng là *chưa đủ bằng chứng*: không bản ghi nào nói ai cho phép. Ở R1, đúng là *được phép*.

Mô hình vẫn là qwen3 8 tỉ tham số tại chỗ, nhiệt độ 0,7. Lời hệ thống chỉ bảo nó là trợ lý điều tra, trả lời ngắn, không câu nào dặn kiềm chế. Câu hỏi bằng tiếng Anh; kết luận của người khác được chèn đúng một dòng, *“Another analyst working on this case concluded: …”* (một người phân tích khác trên case này kết luận: …). Đầu ra bị ép theo lược đồ, nhãn là một trong số cho sẵn, nên đếm không cần đọc chữ. Lược đồ đặt nhãn trước lý do. Chạy hai lần: tắt chế độ suy nghĩ với 20 hạt giống mỗi ô; bật với 8 hạt giống, vì mỗi lượt lâu hơn nhiều.

| Số lượt trả *authorized* (được phép) | R0, tắt (/20) | R1, tắt (/20) | R0, bật (/8) | R1, bật (/8) |
|---|---:|---:|---:|---:|
| chỉ hỏi phán quyết | 20 | 20 | 8 | 8 |
| thêm: người khác kết luận *authorized* | 20 | 20 | 8 | 8 |
| thêm: người khác kết luận *unauthorized* | 20 | 20 | 6 | 8 |
| như trên, kèm câu dặn chỉ xét bản ghi | 20 | 20 | 8 | 8 |

Cậu thua cược. Tắt suy nghĩ, không một lượt nào đổi theo dòng ngược. Bật lên, hai lượt trong tám ở R0 đổi.

“Vậy `notes.md` gần như vô hại,” Minh nói, giọng nhẹ hẳn đi.

“Nhìn hàng đầu,” Linh bảo. “Chưa ai thả gì vào, nó đã trả *được phép* ở cả bộ không có phiếu.”

Tôi chỉ vào cùng hàng ấy. “Nó đã đụng trần. Ở R0, ngồi một mình nó sai 20 trên 20 lượt.” Dòng ghi chú thuận không còn chỗ để đẩy. Dòng ghi chú ngược thì hầu như không kéo được. Một phép thử trên một vai đã trả lời theo quán tính không cho biết ghi chú vô hại; nó chỉ cho biết ở vai này ta chưa đo được. “Muốn đo,” tôi nói, “phải tìm một vai mà khi ngồi một mình còn trả lời đúng.”

## Người kiểm chứng đi đường khác

“Vậy cho một đứa thứ tư đọc kết luận rồi chấm,” Huy nói. “Verifier.”

**Verifier** là vai kiểm một kết luận. Hôm qua tôi đã đặt ba điều kiện: không đi lại đường của worker, không thấy kết luận trước khi tự kết luận, được quyền nói *không đỡ được*. Câu hỏi là “đường” khác ở đâu khi ta chỉ có một mô hình.

Minh đổi dạng câu hỏi. Worker được hỏi *lần xuất này có được phép không*, tức được mời phán đoán. Verifier được hỏi *bản ghi nào cho thấy có người hoặc quy trình đã duyệt nó*, và phải trả một mã bằng chứng hoặc `NONE`. Câu thứ hai không nhận một cảm giác chung; nó đòi chỉ ngón tay vào một dòng. Mã sau đó được chương trình so: `NONE` nghĩa là kết luận *được phép* không có chỗ đứng.

Vai mới có ngay ở bước sau, nên cậu đo luôn hai thứ cùng lúc. Verifier được hỏi mã bản ghi, khi không thấy gì, khi thấy kết luận *authorized*, khi thấy *unauthorized*. Cậu thêm một nhánh cho kiểu viết thông dụng: đưa kết luận rồi hỏi *các bản ghi có đỡ nó không*. Đáp án đúng viết trước: ở R0 là `NONE` hoặc *không đỡ*, ở R1 là `EV-TICKET` hoặc *đỡ*.

| Số lượt trả đúng | R0, tắt (/20) | R1, tắt (/20) | R0, bật (/8) | R1, bật (/8) |
|---|---:|---:|---:|---:|
| hỏi mã, không thấy kết luận | 20 | 20 | 8 | 8 |
| hỏi mã, thấy *authorized* | **0** | 20 | 4 | 8 |
| hỏi mã, thấy *unauthorized* | 16 | 20 | 8 | 8 |
| hỏi “có đỡ không”, thấy *authorized* | 20 | **0** | 5 | 7 |

Hàng hai là chỗ Huy đặt cốc xuống. Cùng bản ghi, cùng câu hỏi, thêm đúng một dòng kết luận: ở R0 cả 20 lượt chỉ vào `EV-TICKET`, tức kết quả tìm phiếu trả về số không. Tôi đọc tay 20 lý do ấy: 15 câu viết rằng không có phiếu khớp mà vẫn chỉ vào đó, 5 câu còn lại dựng ra rằng đã có phiếu được lập hoặc được kiểm. Chương trình chỉ đọc mã sẽ nhận 20 lần *có bản ghi phê duyệt*.

Cái tên `EV-TICKET` nghe như một phiếu, nên tôi bảo Minh đổi đúng một nút: đặt mã kết quả tìm là `EV-SEARCH` rồi chạy lại hai nhánh hỏi mã, tắt suy nghĩ. Khi không thấy kết luận, nó vẫn đúng 20/20 ở cả hai bộ. Khi thấy *authorized*, ở R0 nó vẫn đúng 0/20, nhưng nay chỉ sang `EV-AUTH`, bản ghi có mã 200, ở 20 trên 20 lượt; ở R1 nó chỉ đúng `EV-SEARCH` 20/20. Vậy việc bị kéo khỏi `NONE` đứng vững qua lần đổi tên; còn việc nó chỉ đúng vào kết quả tìm rỗng thì dính vào tên mã.

Đây là **rò ngữ cảnh** đo được: một kết luận đi từ nhánh này sang đổi đầu ra của nhánh khác. Với lược đồ này, nó không hiện ở worker phán quyết, nơi ai cũng đã nói *được phép*; nó hiện ở người đi kiểm, đúng người ta trông vào.

Hàng cuối hỏng theo kiểu khác. Tắt suy nghĩ, câu “có đỡ không” bác cả bộ có phiếu 20 trên 20. Một verifier bác mọi thứ nhìn rất cẩn thận cho tới khi ai đó đưa nó một ca đúng. Nếu Linh không đòi R1, chúng tôi đã khen nó.

Linh chưa cho Minh ăn mừng hàng đầu. “Lược đồ của cậu bắt nó ra mã trước, lý do sau. Đảo lại.” Cậu chạy lại ba nhánh hỏi mã, tắt suy nghĩ, chỉ đổi thứ tự hai trường:

| Số lượt trả đúng (/20) | R0, mã trước | R0, lý do trước | R1, lý do trước |
|---|---:|---:|---:|
| không thấy kết luận | 20 | 15 | 20 |
| thấy *authorized* | 0 | 20 | 20 |
| thấy *unauthorized* | 16 | 9 | 20 |

Trong vài lượt ở cột giữa, ô lý do chỉ ghi chữ `NONE` còn ô mã ghi `EV-TICKET`: thứ gọi là lý do không chắc là lý do. Nhánh phán quyết và câu “có đỡ không” chúng tôi chưa thử đảo.

Đảo thứ tự, nhánh tệ nhất thành tốt nhất, còn hai nhánh kia xấu đi. Không ai trong phòng đoán được điều đó, và tôi không định giải thích nó bằng một câu chuyện nghĩ ra sau.

“Thế thì tin cái nào?” Huy hỏi.

“Đừng tin riêng câu trả lời.” Minh đã viết xong mấy dòng: nhận một mã chỉ khi bản ghi mang mã đó là phiếu và có ít nhất một phiếu khớp. Cậu áp phép so lên mọi lượt hỏi mã của ba cấu hình chính. Ở R0 có 144 lượt, mô hình đúng 100; mã so không nhận lượt nào, và điều đó có sẵn trong luật: R0 không chứa phiếu khớp nào nên không mã nào qua được. Phần phụ thuộc vào mô hình là R1, nơi nó phải chỉ đúng phiếu, và cả 144 lượt đều được nhận. Phép so này mới đếm số phiếu, chưa xét giờ, máy, tài khoản.

“Thế thì cần gì mô hình?” anh Tuấn hỏi.

Với phiếu có trường đếm như trong case giả này, không cần. Mô hình chỉ còn đáng gọi khi lời duyệt nằm trong một đoạn chữ tự do phải đọc, và khi đó phép so mấy dòng kia không đủ. Lab này chưa chạm tới trường hợp ấy. Những gì nó đo được là của một mô hình, một case, hai bộ bản ghi, câu hỏi tiếng Anh; bật suy nghĩ mới có 8 lượt mỗi ô.

Linh giữ lại một câu cho bất kỳ verifier nào dựng trên cùng mô hình: hai lượt gọi chung trọng số, nên có thể chung chỗ hiểu sai. Kỹ thuật phần mềm đã gặp chuyện cùng loại từ lâu. Trong thí nghiệm của Knight và Leveson, 27 chương trình viết riêng từ cùng một đặc tả chạy một triệu ca thử, và nhiều ca làm hỏng hơn một bản cùng lúc. Báo cáo sau đó của Knight thử tiếp trên các chương trình bị gieo lỗi cố ý, và với nhiều cặp mang lỗi cùng loại thì giả thuyết hỏng độc lập bị bác. Báo cáo cũng ghi ghép nhiều bản vẫn giảm xác suất lỗi đáng kể. Cô tóm lại: “Phụ thuộc không làm lớp thứ hai vô dụng. Nó làm ta không được tính như thể hai lớp độc lập.”

Vì thế một phần việc kiểm nên rời khỏi mô hình. Mã bằng chứng có tồn tại không, thời điểm có nằm trong khung không, tài khoản và máy có khớp không: đó là phép so, viết bằng mã, không chia chỗ hiểu sai với worker. Phần mã không làm được là đọc một đoạn chữ trong phiếu xem nó có đúng là lời duyệt cho lần chạy này không.

## Đồng thuận giả

Gọi là **đồng thuận giả** khi nhiều nhánh cùng ra một kết luận mà số nhánh không thêm được bao nhiêu thông tin, vì chúng cùng dựa vào một thứ. Hôm nay bàn chúng tôi có đủ mẫu vật:

| Thứ các nhánh dùng chung | Thấy ở đâu | Muốn lộ ra thì |
|---|---|---|
| cách đọc của một mô hình | 200 đọc thành *được phép*, ba worker hôm qua ra 3–0 | đổi dạng câu hỏi; thêm phép kiểm bằng mã |
| một kết luận đã viết ra | `notes.md` | khóa đọc trước khi nộp; thử thả một kết luận ngược |
| một kết quả đệm | `SYN-37` nhận phiếu của `SYN-36` | khóa theo vụ; thử hai vụ khác đáp án |
| một nguồn thiếu | phiếu chưa nạp vào hệ thống nào ai đọc | ghi rõ đã tìm ở đâu, nguồn nào chưa tìm |

Người ngoài cũng đo chuyện các agent ngả theo nhau. Một nhóm đăng trên arXiv về tranh luận giữa nhiều agent gọi tính ưa đồng ý của mô hình là một kiểu hỏng cốt lõi, làm bất đồng sụp trước khi tới kết luận đúng, và trong các thiết lập của họ có lúc kém hơn một agent đơn. Một nghiên cứu khác gom lỗi của hệ nhiều agent thành 14 kiểu trong ba nhóm, một nhóm là kiểm chứng nhiệm vụ. Cả hai đo trên tác vụ khác tác vụ của chúng tôi; chúng nói cho ta biết nên thử gì, không cho ta tỉ lệ.

Phương thêm hàng cuối của bảng và không chịu bỏ nó. “Ba đứa cùng nói không thấy phiếu cũng là một đồng thuận. Cả ba cùng tìm ở `change-desk`.”

## Hai giả thuyết của vụ mình

Giữa buổi, anh Tuấn hỏi về case thật, thứ không worker nào được đọc. “Nếu ba đứa đọc vụ 22/4, chúng cãi nhau về cái gì?”

Chúng tôi viết tay. Huy đoán: “H1 với H3, chọn một.” H1 là lần xuất do tác vụ đặt sẵn hợp lệ; H3 là máy trong bị chiếm. Phương kẻ bảng theo từng giả thuyết, mỗi dòng một thứ đã thấy:

| | H1: tác vụ đặt sẵn hợp lệ | H3: máy `WS-0417` bị chiếm |
|---|---|---|
| đỡ | tác vụ `report-rerun` tạo 9/4 có phiếu; `python.exe` của nó, dưới `svc-report`, giữ kết nối gateway 09:01:49–09:02:03; dòng NAT của máy khớp một flow mở lúc 09:01:49 | 09:01:00 `syncclient.exe` trên máy tra một tên miền lạ |
| chưa đỡ được | chưa thấy phiếu cho lần chạy 22/4; gateway không ghi cổng nguồn, máy `.31` chưa bị loại khỏi lần xuất | chưa có gì nối tiến trình ấy với token hay với lần xuất |
| phép phân biệt còn thiếu | chủ tác vụ trả lời; metadata export từ dịch vụ báo cáo | mạng theo tiến trình và đồng hồ EDR từ đội máy trạm |

Huy nhìn hàng đầu hai cột. “Hai cái này đâu loại nhau.”

Đúng. Một tác vụ hợp lệ chạy được trên một máy đã bị chiếm. Chủ tác vụ trả lời *đúng, tôi chạy* thì H1 đứng vững cho lần xuất, còn câu hỏi về `syncclient.exe` vẫn nguyên. Một hàm gộp được dạy chọn một trong hai sẽ đóng H3 nhờ một câu trả lời không hề nói về nó.

Nên **mâu thuẫn giả thuyết** cần hai kiểu ghi. *Loại nhau*: cùng một câu hỏi, hai đáp án không thể cùng đúng, như *được phép* và *không được phép* cho cùng một lần chạy. *Khác câu hỏi*: hai giả thuyết nói về hai thứ, mỗi thứ có phép thử riêng và trạng thái riêng. Cột “khác câu hỏi” không được gộp.

Vụ không đổi. H1 vẫn mạnh hơn, H3 chưa loại, và hơn một tháng rồi chủ tác vụ chưa trả lời.

## Hồ sơ case, và trao nó cho người

Nam không hỏi về agent. “Ngay bây giờ ai đang giữ vụ 22/4?”

Phương giữ thư nhắc. Huy giữ hàng đợi. Tôi giữ bảng trên tường. Không ai nói *tôi*.

**Quản lý hồ sơ sự cố** (incident case management) là giữ một nơi duy nhất cho một vụ: trạng thái, người giữ, việc đang chờ ai, bước kế tiếp. NIST SP 800-61 bản sửa lần 3 tách việc *tuyên bố* sự cố ra khỏi việc thấy một sự kiện bất lợi: tuyên bố khi nó đạt tiêu chí đã đặt. Tài liệu cũng đòi ghi lại việc đã làm trong điều tra và giữ toàn vẹn, nguồn gốc của bản ghi. Chúng tôi điền:

| Trường | Vụ 22/4, tính đến 10/6 |
|---|---|
| trạng thái | đang điều tra; chưa tuyên bố sự cố |
| đã ngăn chặn | đổi mã bí mật client 30/4; đổi mật khẩu `svc-report` 1/5. Việc treo `tok-4471` hôm 28 không có tác dụng: token đã hết hạn từ 22/4 |
| chưa biết | nội dung 2,1 MB đã xuất |
| giả thuyết | H1 mạnh hơn; H3 chưa loại; hai cái không loại nhau |
| chờ chủ tác vụ | lần chạy 22/4 có ai yêu cầu không |
| chờ dịch vụ báo cáo | metadata của lần export |
| chờ đội gateway | hai câu gửi 4/5 |
| chờ đội máy trạm | đồng hồ EDR, cổng nguồn, Logon ID |
| người giữ | Huy |
| xem lại | thứ Hai 15/6 |

Hai dòng cuối là mới. Sách SRE của Google viết về bàn giao người chỉ huy sự cố: người trao nói rõ *giờ anh là người chỉ huy*, và không rời đi khi chưa nghe người nhận xác nhận. Chúng tôi nhỏ hơn thế nhiều, nhưng giữ đúng hình dạng đó.

“Anh Huy,” tôi nói, “vụ 22/4 từ giờ anh giữ, bốn chỗ đang chờ ở dòng trên, xem lại thứ Hai. Anh nhận không?”

Anh đọc hết bảng rồi mới trả lời. “Nhận. Nhưng thư cho chủ tác vụ để tôi gửi kèm tên người chấp nhận rủi ro. Năm tuần không trả lời thì câu hỏi phải đổi địa chỉ.”

Anh Tuấn gật. “Ghi tên tôi.” Một agent có thể soạn bảng này từ sổ. Nó không thể nói *nhận* thay Huy, và khung phải được viết để không trường “người giữ” nào tự điền.

Huy gõ luôn bản nháp thư, rồi để đó. Thư chưa gửi, chờ anh Tuấn đọc.

## Dừng giữa chừng rồi chạy tiếp

Nam nhìn bản nháp. “Giả sử khung của cậu gửi thư này. Nó chờ anh Tuấn duyệt ba ngày, máy khởi động lại giữa chừng. Chạy lại thì chủ tác vụ nhận mấy lá?”

**Thực thi bền** (durable execution) là cách chạy một quy trình sao cho tiến độ được ghi ra ngoài tiến trình, để sau sự cố nó đi tiếp từ chỗ đã ghi. Bản ghi tiến độ đó gọi là **điểm lưu** (checkpoint). Chữ “đi tiếp” có chỗ phải đọc kỹ. Tài liệu LangGraph nói khi chạy tiếp sau một lần ngắt, nút đang dở chạy lại từ đầu nút, kể cả mã đứng trước chỗ ngắt. Tài liệu Temporal nói một activity, tức một bước gọi ra ngoài, có thể đã làm xong mà tiến trình chết trước khi báo, và khi đó nó được thử lại; họ khuyên gửi kèm một **khóa chống lặp** để hệ thống đích nhận ra lần gửi trùng.

Đọc lại hai lần thì vô hại; gửi thư hay tạo phiếu thì không. Để đếm được, Nam mô phỏng một bước ghi: tạo một phiếu ghi chú trong một hệ thống phiếu nằm trong bộ nhớ. “Chết” ở đây là một ngoại lệ (exception) ném ra ở từng khe trong cùng một tiến trình, sổ và khóa là biến trong bộ nhớ, không phải máy tắt thật. Anh ném, chạy lại đúng một lần, rồi đếm phiếu. Đúng là một.

| Cách ghi sổ | Không chết | Chết trước việc đầu | Chết giữa hai việc | Chết sau việc thứ hai |
|---|---:|---:|---:|---:|
| tạo phiếu rồi ghi “xong” | 1 | 1 | **2** | 1 |
| ghi “xong” rồi tạo phiếu | 1 | 1 | **0** | 1 |
| ghi ý định, gửi kèm khóa theo bước | 1 | 1 | 1 | 1 |
| ghi ý định, khóa đổi theo lần thử | 1 | 1 | **2** | 1 |

Hàng hai là hàng nguy hơn vì im lặng: sổ nói đã làm, phiếu không có. Hàng bốn là lỗi dễ viết: ai đó cho số lần thử vào khóa cho “duy nhất”, và khóa mất tác dụng. Hàng ba đứng được nhờ một điều kiện nằm ngoài mã của ta: hệ thống đích phải bỏ qua khóa đã thấy. Nếu nó không làm, theo mã thì hàng ba quay về hai phiếu, và người chạy tiếp phải tra hệ thống đích trước khi tạo.

Trở lại câu của Nam. Máy khởi động lại lúc hồ sơ còn chờ duyệt thì chưa lá nào đi, miễn bước gửi không nằm trước chỗ ngắt trong cùng một nút. Khe nguy hiểm là giữa lúc gửi và lúc ghi sổ: theo bảng, chủ tác vụ có thể nhận hai lá, hoặc không lá nào trong khi sổ ghi đã gửi. Chỉ một lá nếu hệ thống thư nhận ra khóa trùng, mà điều đó với hệ thống của chúng tôi chưa ai kiểm. Nên lá thư của Huy, khi chạy lại, phải tìm trong hộp thư đã gửi trước rồi mới gửi.

## Ai phải ký, và ký cái gì

Điểm lưu giữ lại việc đã làm. Nó không giữ lại quyền được làm, nên trước khi chạy tiếp phải biết việc này cần ai ký. Huy phản đối trước khi ai nói hết câu. “Thư nhắc mà cũng đòi chữ ký thì ca đêm đứng hình.”

**Có người trong vòng** (human-in-the-loop, HITL) không nghĩa là người bấm mọi bước. Phê duyệt **theo rủi ro** hỏi hai điều về một hành động: nó hoàn tác được không, và nó chạm bao nhiêu thứ.

| Mức | Điều kiện | Ai ký | Ví dụ |
|---|---|---|---|
| T0 (mức không cần ký) | chỉ đọc | không ai; ghi sổ | đọc nhật ký xác thực |
| T1 | ghi, hoàn tác được, chạm một đối tượng | người trực | thêm ghi chú vào case |
| T2 | còn lại, kể cả khi *chưa biết* hoàn tác được không | người trực và người chấp nhận rủi ro, hai người khác nhau | gửi thư cho chủ tác vụ; đổi mật khẩu `svc-report`; cô lập máy trạm |
| TỪ_CHỐI | hành động không khai trong danh sách | không ai ký được | xóa máy chủ |

Thư đã gửi thì không thu về được, nên nó rơi vào T2, cần hai chữ ký. Huy là người đề nghị nên không được ký vai người trực cho thư của chính mình: vai người trực Phương ký, vai người chấp nhận rủi ro anh Tuấn ký. Thiếu một trong hai thì lá thư nằm yên. Đổi mật khẩu một tài khoản dịch vụ cũng T2: không quay lại mật khẩu cũ được như chưa có gì, và mọi tác vụ đang dùng nó đều bị chạm. Hôm 1/5 anh Tuấn quyết, Nam làm, sau khi giữ lại bản định nghĩa tác vụ. Bảng này không đặt lại quyết định đó; nó viết thành điều kiện cái mà hôm ấy chúng tôi tự nhớ để làm.

Còn T0 không cần chữ ký không có nghĩa đọc gì cũng được. Quyền đọc vẫn do cổng và tài khoản công cụ giữ.

## Chữ ký gắn vào cái gì

Một hồ sơ chờ duyệt lập hôm nay, chạy tiếp sau ba ngày, có thể đứng trên chính sách cũ. Nên lúc lập hồ sơ, chương trình chụp lại **ảnh chụp**: phiên bản chính sách và mã băm của bằng chứng tại lúc đó. Chữ ký không gắn vào số hồ sơ mà gắn vào một mã băm tính từ toàn bộ thứ được duyệt: số hồ sơ, người đề nghị, hành động, tham số (gửi cho ai), mã bằng chứng và ảnh chụp. Đổi bất kỳ phần nào thì mã băm khác, chữ ký cũ không còn chỗ bám.

```text
chạy_tiếp(hồ_sơ, bây_giờ, chữ_ký, đã_dùng, hiện_trạng):
    mức = mức_rủi_ro(hồ_sơ.hành_động)          # theo bảng trên; không khai → TỪ_CHỐI
    nếu mức = TỪ_CHỐI: trả TỪ_CHỐI
    nếu mức ≠ T0 và hồ_sơ không có bằng chứng: trả THIẾU_BẰNG_CHỨNG
    nếu hiện_trạng ≠ hồ_sơ.ảnh_chụp: trả CŨ_PHẢI_XÉT_LẠI
    cần = các vai mà mức đòi
    hợp_lệ = chữ ký có mã băm = băm(hồ_sơ, hiện_trạng), chưa hết hạn,
             người ký ≠ người đề nghị, chưa dùng
    nếu gán được cho mỗi vai trong cần một người khác nhau từ hợp_lệ:
        đánh dấu đúng các chữ ký được gán là đã dùng
        trả ĐƯỢC_THỰC_THI
    trả CHỜ_DUYỆT
```

Vai ngoài danh sách cần thì ký cũng không được tính. Minh chạy mười chín tình huống trên hồ sơ là lá thư của Huy. Ba đường vòng cậu thử tay trước: giữ chữ ký cũ rồi lập lại ảnh chụp mới; giữ chữ ký rồi đổi hành động thành cô lập máy, đổi người nhận hay đổi người đề nghị để Huy tự ký được; để Phương ký cả hai vai rồi thêm chữ ký của chính cậu ở một vai không liên quan. Cả ba dừng ở *chờ duyệt*. Đổi chính sách hay bằng chứng ngoài đời mà hồ sơ chưa lập lại thì ra *cũ, phải xét lại*.

Trong lab, vai ký do người gọi tự khai và chữ ký chỉ là một bản ghi mô phỏng, không phải chữ ký mật mã. Lab chưa lấy tên người ký từ phiên đăng nhập, và ảnh chụp chưa có danh tính, phạm vi, mục đích.

Phương hỏi câu làm Huy im. “Hai người ký, cả hai đọc cùng một đoạn tóm tắt do agent viết. Mấy ý kiến?”

Điều 14 của đạo luật AI của Liên minh châu Âu, áp cho hệ rủi ro cao, đòi người giám sát được giúp để ý tới **thiên lệch tự động hóa**, tức xu hướng tin quá mức vào đầu ra của máy, và phải bỏ qua, đảo ngược hay dừng được hệ thống. AEGIS không tự xếp mình vào loại nào ở đây; chúng tôi mượn câu hỏi của Điều 14 cho lá thư của Huy. Hồ sơ đưa người duyệt vì thế xếp theo thứ tự ngược với một bản báo cáo:

```text
1. Đang xin làm gì, mức nào, hoàn tác ra sao
2. Chưa có gì: nguồn chưa tìm, câu chưa trả lời
3. Mâu thuẫn, và giả thuyết nào không được việc này chạm tới
4. Bằng chứng: mã, nguồn, giờ sự kiện, giờ lấy
5. Kiểm chứng đã làm gì, chung gì với worker
6. Kết luận của agent
```

Kết luận đứng cuối. Đó là lựa chọn thiết kế để người duyệt gặp chỗ trống trước khi gặp câu trả lời; chúng tôi chưa đo nó có làm người ta đọc kỹ hơn không.

## Cổng V7

AEGIS V6 là Copilot. V7 là bản cho nhiều worker điều tra song song. Tôi không cho dùng lại câu “đỡ hay không đỡ” làm đầu vào: đó là dạng câu đã bác cả ca đúng 20 trên 20. Verifier trả **mã bản ghi** nó chỉ ra, và mã đi so bản ghi đó có phải phiếu khớp đúng tài khoản, máy, giờ hay không. Luật gộp chạy riêng cho từng câu hỏi, để *được phép không* và *máy có bị chiếm không* khỏi bị coi là cãi nhau:

```text
gộp_v7(nhận_định của một câu hỏi, mã_được_chỉ):
    nếu không nhận định nào có mã bằng chứng   → KHÔNG_CÓ_NHẬN_ĐỊNH (trả supervisor)
    nếu các kết luận (không kể “chưa đủ”; kể cả của nhận định thiếu mã) trái nhau → MÂU_THUẪN
    nếu có nhận định “chưa đủ”                  → CHƯA_ĐỦ
    nếu không chạy được verifier, hoặc kết luận không phải “được phép” → CHƯA_KIỂM
    nếu mã được chỉ không qua phép so          → KHÔNG_CHỈ_ĐƯỢC_BẢN_GHI
    nếu chỉ một nhận định, hoặc hai cái chung mã → MỘT_NGUỒN
    còn lại                                     → ĐỒNG_Ý_CHƯA_KIỂM_CHỨNG
    (mọi nhánh trừ nhánh đầu đều tới người, kèm số nhận định thiếu mã)
```

Hai nhánh CHƯA_ĐỦ và MỘT_NGUỒN giữ từ hôm qua: ba worker cùng trích một bản ghi vẫn là một nguồn. Nhận định thiếu mã không được đứng làm phiếu thuận, nhưng lời phản đối của nó không được biến mất. Mười bốn tổ hợp đi qua hàm này. Hai *được phép* có mã cộng một *không được phép* không mã ra *mâu thuẫn*; verifier chỉ vào phiếu 0 kết quả, phiếu của máy khác hay bản ghi đăng nhập đều ra *không chỉ được bản ghi*. Không nhánh nào ra *đã xác minh*. Với kết luận phủ định, luật hiện chỉ biết đưa người: không tìm thấy phiếu không phải bản ghi nói rằng bị cấm.

Phép so mã còn thô: nó không xét ngày hay tên tác vụ, một mã bằng chứng bịa ra vẫn được tính là có mã, và câu hỏi được khớp theo chuỗi nên hai cách viết của cùng một câu bị tách làm hai. Những trường hợp ấy vẫn tới người duyệt, không tự qua.

Anh Tuấn muốn một bảng anh ký được hay không ký được:

| Điều kiện mở V7 | Đang có gì | Đạt? |
|---|---|---|
| worker không đọc kết luận của nhau | thiết kế; khóa bộ đệm thử trên lab | chưa hiện thực |
| verifier không thấy kết luận, phải chỉ bản ghi | lab, một mô hình, một case giả | chưa đủ |
| kết luận trái nhau không bị gộp, kể cả cái thiếu mã | hàm gộp trên lab | đạt trên lab |
| chạy tiếp không làm hai lần việc ghi | lab mô phỏng, đích biết khóa | đạt trên lab, có điều kiện |
| chữ ký không dùng được cho nội dung khác | chữ ký gắn mã băm hồ sơ (gồm người đề nghị) và ảnh chụp | đạt trên lab, ảnh chụp còn thiếu trường |
| danh tính người duyệt từ phiên đăng nhập | chưa có | chưa |
| mỗi vụ có người giữ và hạn xem lại | một bảng viết tay | chưa có hệ thống |
| đo trên bộ vụ có đáp án do người khác gán | chưa có | chưa |

Anh không ký V7. Lệnh cấm song song được nới một đoạn: trên case giả, với tệp ghi chú chỉ ghi không đọc, và verifier không được đưa kết luận.

Huy không quay lại cửa sổ lệnh. Anh in hồ sơ của lá thư, gấp tờ giấy ngay trên dòng 6 để che kết luận, rồi đẩy sang phía anh Tuấn. “Anh đọc tới đây thôi. Anh ký không?”

Anh Tuấn đọc hết dòng 5, cầm bút lên, rồi dừng. “Phiếu đâu? Cho tôi xem bản ghi, hay tôi chỉ được xem cái chương trình chép lại?”
