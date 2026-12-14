---
title: "Chương 44: Từ notebook đến nền tảng và cải tiến có kiểm soát"
datePublished: 2026-12-14T09:27:09.666Z
cuid: cmxn2jqtb000102ns01mr05w8
slug: ai-for-cybersecurity-son-45ch-v4-ch044
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/4a98d54f-23a2-4d3c-bd36-6be1c7431818.png
tags: ai, machine-learning, cybersecurity

---

## Đêm thứ Bảy

Trình nạp, phép lùi, bảng giám sát vẫn là vài tệp trên máy Minh. Tôi đứng ở bảng. Nam kéo ghế lại: “Gom chúng thành một dịch vụ, chạy nền, đọc hàng đợi, chấm, ghi bản ghi quyết định. Chết thì có **trình giám sát** dựng lại.” Trình giám sát là một chương trình khác, việc duy nhất là canh tiến trình kia.

“Chết là một kiểu,” Huy nói. “Còn treo?”

Đã quá trưa thứ Năm. Huy kể từng cách hỏng: tiến trình thoát; còn đó nhưng kẹt; trình nạp từ chối gói; đĩa đầy. “Dựng lại chữa được mấy cái?”

“Ba,” Nam đáp. “Trừ đĩa đầy.”

“Gói hỏng thì dựng lại mấy lần nó mới lành?”

Trình nạp làm đúng việc của nó là từ chối, trình giám sát làm đúng việc của nó là dựng lại, và hai việc đúng ấy quay vòng suốt đêm.

Nam mở tài liệu Kubernetes, nền chạy **container** (gói chứa chương trình cùng mọi thứ nó cần, chạy cô lập). Ở đó sự canh chừng tách làm ba **probe**, tức phép thử định kỳ. *Startup*: đã khởi động xong chưa; chưa xong thì hai phép kia không chạy, trượt quá hạn thì container bị khởi động lại. *Liveness*: còn sống không; trượt quá số lần cho phép cũng bị khởi động lại. *Readiness*: có nên nhận việc không; trượt thì bị rút khỏi nơi nhận lưu lượng nhưng không bị khởi động lại. Tài liệu cảnh báo liveness đặt sai có thể gây sụp dây chuyền, và mô tả liveness đạt khi bản thân ứng dụng khỏe, còn readiness kiểm thêm các dịch vụ phía sau.

Từ đó chúng tôi suy ra một luật: hỏng kiểu mà khởi động lại không chữa được thì không được làm liveness trượt. Minh đã phác sẵn một luật liveness, và nó phạm đúng điều ấy. Cậu cho liveness nhìn mốc “vừa xử lý xong một sự kiện”, hoặc hàng đợi trống. Gói bị từ chối thì dịch vụ đứng yên, hàng đợi đầy, mốc cũ dần, và nó bị dựng lại.

Cậu mô phỏng một giờ, mỗi giây một sự kiện, so luật ấy với luật theo **nhịp tim**: một mốc được cập nhật mỗi vòng lặp quay, kể cả vòng cố ý đứng chờ.

| Số lần khởi động lại trong một giờ | theo tiến độ | theo nhịp tim |
|---|---:|---:|
| tiến trình thoát | 1 | 1 |
| vòng lặp kẹt | 1 | 1 |
| gói bị từ chối | 116 | 0 |
| đĩa đầy từ phút thứ mười | 96 | 0 |

Đây là đồng hồ ảo, chưa phải cụm thật; Kubernetes còn giãn dần khoảng cách giữa các lần khởi động lại, mô phỏng không tính. Hình dạng thì rõ: nhịp tim vẫn bắt được vòng kẹt mà không quay vòng với hai lỗi kia. Nam viết lại vòng phục vụ:

```
khởi động: chạy vòng lặp ngay, rồi nạp gói bằng trình nạp đã duyệt
    bị từ chối → "đứng yên"; startup vẫn đạt vì vòng lặp đang quay
    tua lại đủ một cửa sổ để dựng bộ đếm, bỏ trùng theo mã sự kiện
lặp:
    cập nhật nhịp tim
    nếu đứng yên: readiness trượt, báo người trực, không kéo
    nếu còn giữ một sự kiện chưa ghi được: ghi lại
        vẫn không được: readiness trượt, báo người trực, không kéo
        được: commit, thôi giữ
    kéo sự kiện; mã chưa có trong bộ đếm thì mới cộng; chấm
    mã chưa có trong sổ thì ghi quyết định
    ghi được hoặc đã có: commit; ghi không được: giữ sự kiện đó
liveness: nhịp tim còn mới
báo động, không khởi động lại: hàng đợi còn mà lâu không xử lý xong sự kiện nào
```

Chỉ “không commit” thì chưa đủ: con trỏ đọc đã đi qua sự kiện, lần commit của sự kiện sau sẽ vượt luôn qua nó. Vì vậy vòng lặp giữ nó lại và ghi cho được rồi mới đi tiếp.

Dòng “tua lại” là do Huy hỏi: “Bộ chấm đếm số lần đăng nhập sai. Dựng nó dậy thì nó đếm từ đâu?” Nam định giữ bộ đếm trong bộ nhớ: khởi động lại là mất, còn offset đã commit thì không quay về. Minh chạy mười luồng sự kiện giả, khởi động lại ở giữa, so 1.030 quyết định trong mười phút sau đó với số đếm đúng.

| Sau khi dựng lại | Số đếm sai | Cảnh báo bị sót | Cảnh báo thừa |
|---|---:|---:|---:|
| đọc tiếp từ chỗ commit, bộ đếm rỗng | 598 | 62 | 0 |
| tua lại 600 giây, không bỏ trùng | 78 | 0 | 5 |
| tua lại 600 giây, bỏ trùng theo mã sự kiện | 0 | 0 | 0 |

“Đĩa,” Huy nhắc. Nam lấy con số 8,6 GB một ngày lúc sáng, giả định ổ còn trống 200 GB, chia ra khoảng 23 ngày. Anh ghi một báo động đĩa sớm, và để trống số ngày báo trước, vì số ấy phụ thuộc người trực đến được máy trong bao lâu.

“Còn khi đứng yên, cảnh báo đi đâu?” Phương hỏi.

“Đường suy giảm đã chốt sáng nay: quy tắc tĩnh chạy tiếp, màn hình ghi rõ mô hình đang tắt,” tôi nói. Đường đó chưa ai viết.

## Notebook đúng, dịch vụ khác

Linh chưa cho qua. “Gói có băm cấu hình chuẩn hóa. Nó không băm đoạn mã *tính ra* đặc trưng. Dịch vụ đếm bằng bộ đếm, notebook thì quét cái bảng đã gom đủ. Hai đoạn mã, một cái tên đặc trưng.”

Hiện tượng này có tên. Bộ quy tắc học máy của Google gọi **training-serving skew** là chênh lệch hiệu năng giữa lúc huấn luyện và lúc phục vụ, khuyên lưu lại đặc trưng đã dùng lúc phục vụ để huấn luyện, dùng chung mã giữa hai đường khi có thể, và đo độ lệch ấy. Muốn vậy cần một chỗ ta gọi là **feature registry**: mỗi đặc trưng một định nghĩa, một phiên bản, cả hai đường đọc từ đó.

Tôi viết định nghĩa trước. Với tài khoản $a$ tại lúc $t$, đặc trưng là số sự kiện đăng nhập sai khác nhau, xảy ra trong 600 giây gần nhất, và đã tới nơi:

$$c(a,t) = \left|\{\, \mathrm{id}(e) : \mathrm{acc}(e)=a,\; t-600 < \tau(e) \le t,\; \alpha(e) \le t \,\}\right|,$$

với $\tau(e)$ là giờ sự kiện xảy ra, $\alpha(e)$ là giờ nó tới, $\mathrm{id}(e)$ là mã sự kiện. Điều kiện $\alpha(e)\le t$ là phép nối đúng thời điểm đã dùng khi bàn rò rỉ. Luật đồ chơi: $c \ge 10$ thì cảnh báo.

Minh dựng mười luồng giả, mỗi luồng 40 tài khoản trong sáu giờ, khoảng 3.600 điểm ra quyết định, có sự kiện đến muộn, bản giao lại, hai tài khoản chỉ khác nhau chữ hoa. Cậu viết năm bản tính, mỗi bản sai đúng một chỗ.

| Bản tính | Số đếm lệch | Quyết định đổi chiều | Cảnh báo thừa, so với số cảnh báo đúng |
|---|---:|---:|---:|
| notebook: quét bảng cuối, bỏ qua giờ tới | 9,8% | 0,57% | 6,5% |
| bộ đếm không bỏ trùng | 5,7% | 0,26% | 3,0% |
| cửa sổ lấy cả mép ($\ge$ thay vì $>$) | 0,44% | 0,011% | 0,13% |
| gộp tài khoản không phân biệt hoa thường | 4,1% | 0,47% | 5,3% |
| lấy cửa sổ theo giờ tới thay vì giờ xảy ra | 7,8% | 0,21% | 2,4% |

“Đổi chiều chưa tới sáu phần nghìn,” Nam nói. “Sống được.”

“Sáu phần nghìn của cái gì?” Huy hỏi. “Của mọi điểm, hay của số cảnh báo người trực phải đọc?”

Cột cuối trả lời. Khoảng 79% điểm có số đếm từ năm trở xuống, chỉ 8,8% đạt ngưỡng; chia cho số cảnh báo đúng thì tỉ lệ lớn lên nhiều. Trên mười luồng này cả năm bản chỉ *thêm* cảnh báo, không bỏ sót cái nào. “Cứ mười lăm cảnh báo đúng, notebook lại tự nghĩ thêm một cái,” Huy nói. Con số ấy không chuyển sang hệ thật được: tần suất đến muộn và giao lại là do Minh đặt.

## Hàng vàng

Nam muốn một cái chốt ngay ở readiness: một số **hàng vàng**, mỗi hàng là vài bản ghi đầu vào kèm đáp án đúng, dịch vụ phải tính đúng mới được kéo sự kiện.

Minh viết tay ba hàng: một sự kiện giao hai lần, một sự kiện đến muộn, một sự kiện nằm đúng mép cửa sổ. Linh đề nghị đối chứng: bốc ngẫu nhiên 5, 20 hoặc 100 điểm, đáp án lấy từ một bản tham chiếu viết riêng. Bảng là xác suất có ít nhất một hàng lệch đáp án, trung bình mười luồng.

| Lỗi | ngẫu nhiên 5 | 20 | 100 | ba hàng viết tay |
|---|---:|---:|---:|:--:|
| quét bảng cuối | 40% | 87% | gần 100% | bắt |
| không bỏ trùng | 25% | 69% | 99,6% | bắt |
| mép cửa sổ | 2% | 8% | 35% | bắt |
| gộp hoa thường | 19% | 56% | 98% | **lọt** |
| cửa sổ theo giờ tới | 33% | 80% | gần 100% | bắt |

Một trăm hàng ngẫu nhiên vẫn để lọt lỗi mép cửa sổ gần hai phần ba số lần; lỗi hoa thường thì không ai viết hàng cho nó. “Bốn trên năm” cũng không phải sức thật của hàng viết tay: người viết ba hàng cũng là người cài năm lỗi, và hàng mép cửa sổ còn được sửa trong lúc làm. Chúng tôi lấy cả hai loại.

Cổng của Nam ngắn: hàng nào có $|\text{kết quả} - \text{đáp án}| > 0$ thì từ chối, hết hàng thì nhận. “Để em thử phá,” Minh nói. Một bản tính luôn trả NaN, “không phải một số”, được nhận, vì phép so lớn hơn với NaN luôn sai, đúng cái bẫy Huy đã dùng vào ngưỡng hồi sáng. Tập hàng rỗng cũng được nhận. Người nộp tự sinh đáp án bằng bản lỗi của mình cũng thế.

Cổng hai của cậu giữ dấu của tập hàng ở phía người duyệt, đòi ít nhất ba hàng, băm tệp mã chính, đòi kết quả là số nguyên. Linh đọc rồi hỏi: “Mã của người nộp chạy ở đâu?”

Trong cùng tiến trình với cổng. Cô gõ một hàm hai dòng: nhìn lên khung gọi, lấy biến `row` cổng đang cầm, trả về `row['expected']`. Cổng nhận. Băm thêm bao nhiêu tệp cũng vậy, vì đáp án nằm ngay trong tầm tay đoạn mã đang bị kiểm. Cổng ba chạy mã ở **tiến trình khác**, chỉ gửi đầu vào, giữ đáp án và phép so ở phía mình.

| Đòn | Cổng một | Cổng hai | Cổng ba |
|---|---|---|---|
| tập hàng rỗng, đáp án tự nộp, hoặc trả NaN | nhận | chặn | chặn |
| sau khi duyệt, tráo bằng mã thuộc lòng đáp án | nhận | chặn | chặn |
| đọc đáp án từ khung gọi | nhận | **nhận** | chặn |
| đọc tệp hàng vàng trên đĩa | nhận | **nhận** | **nhận** |
| mã thuộc lòng đáp án, được người duyệt ký | nhận | **nhận** | **nhận** |
| tệp phụ trợ không được băm, hỏng việc bỏ trùng với mã sự kiện lớn | nhận | **nhận** | **nhận** |

Tách tiến trình chỉ tách bộ nhớ: tiến trình con vẫn đọc được tệp mà người chạy cổng đọc được, nên còn cần một hộp cát chặn đĩa và mạng. Mã thuộc lòng trả đúng mọi hàng, nhìn từ ngoài không khác mã đúng. Tệp phụ trợ nằm ngoài cái được băm, và hàng vàng dùng mã sự kiện nhỏ nên vẫn đúng. Cả ba cổng cũng chỉ kiểm một hàm thuần, tức hàm mà đầu ra chỉ phụ thuộc đầu vào: chúng không nói gì về bộ đếm sống trong dịch vụ.

Câu “đưa gói nào lên” giờ cũng rộng ra. Bản kê sáng nay có năm tệp; một bản phát hành còn phải ghim định nghĩa đặc trưng, ảnh mã phục vụ, dấu của tập hàng vàng. Những thứ ấy đòi lẫn nhau. Đặt một bộ ràng buộc giả: mô hình m8 → đặc trưng f8, lời nhắc p8; p8 → chỉ mục i8. Lùi riêng mô hình từ m9 về m8 là phá hai ràng buộc; lần theo từng cái thì chỉ mục, thứ mô hình không hề nhắc tên, cũng phải lùi. Nam viết luôn một thủ tục lùi: bắt đầu từ thành phần cần lùi, đổi theo mọi thứ nó đòi, và khi một thành phần bị đòi đổi lần thứ hai thì dừng, gọi người. Không có luật dừng ấy, một vòng ràng buộc mâu thuẫn sẽ làm nó chạy mãi. Thủ tục cũng chỉ lùi được cái đã khai.

## Câu trả lời nhớ sẵn

Thẻ tốn công tính nên Nam định nhớ sẵn trong một **bộ đệm**, tra bằng khóa gồm tài khoản và câu hỏi. Trước mắt nó phục vụ **triage**, bước phân loại ban đầu một cảnh báo.

Phương đang đọc lại hồ sơ cho buổi rà vụ thứ Hai, ngẩng lên: “Thử trên vụ mình xem. Thẻ cho lần đăng nhập S1 của svc-report từ WS-0417 kéo theo cái gì?”

Minh lục trí nhớ: token, tên miền lạ, tiến trình tra nó.

“Tiến trình ấy chạy dưới tài khoản của người được cấp máy. Người đó chưa bị ai kết luận gì, tên chúng ta còn không ghi. Thẻ dựng để triage sự cố nói về tài khoản ấy. Sau này có người hỏi cùng câu để đánh giá nhân sự thì sao?”

“Bộ đệm trả nguyên thẻ,” tôi nói. “Người hỏi nhận thứ được dựng cho quyền và mục đích của người khác.”

Cô bắt thử bốn yêu cầu bịa về một tài khoản quản trị, từ hai **tenant**, tức hai bên thuê dùng chung hệ, với hai mục đích. Khóa chỉ có tài khoản và câu hỏi làm hai yêu cầu của bên B nhận lời giải thích dựng từ dữ liệu bên A. Thêm tenant thì hết lẫn bên, còn một yêu cầu nhân sự nhận nội dung triage. Thêm mục đích thì cả hai về không.

Nam nối bốn trường bằng dấu gạch đứng. Minh gõ mục đích `triage|x`, tài khoản `y`: khóa trùng từng ký tự với khóa của yêu cầu `triage` cho tài khoản `x|y`. Mã hóa cả danh sách thành JSON, mỗi trường có ranh giới riêng, thì hết trùng. Khóa không mang mã gói thì sau khi lùi vẫn phát câu trả lời của gói vừa gỡ. Phương chưa xong: “Thẻ S1 dựng hôm nay. Mai hai bản gốc NAT và flow mà anh Nam còn nợ về tới. Người trực mở lại thì thấy gì?” Khóa có đủ tenant, mục đích, tài khoản, câu hỏi và mã gói vẫn y nguyên khi vụ có bằng chứng mới, tức là phát thẻ cũ. Khóa phải mang thêm số phiên bản của hồ sơ bằng chứng. Quyền của người hỏi có được kiểm lại lúc trúng bộ đệm hay không, chúng tôi chưa dựng.

## Mất cái gì, trong bao lâu

Phương chưa gấp hồ sơ. “Hôm 28 ta đóng băng nguồn, hôm 29 hash khớp. Đã ai thử *khôi phục* một bản chưa?”

Nam nhìn tôi. “Chưa ai thử trong những gì tôi biết,” tôi nói. Hash khớp cho biết tệp đang nằm đó đúng là tệp đã chép, không cho biết khi đĩa ấy hỏng thì còn gì.

Theo bảng thuật ngữ của NIST, **RPO** là mốc thời gian mà dữ liệu phải khôi phục được về tới sau sự cố, nói gọn là chịu mất bao nhiêu; **RTO** là khoảng thời gian hệ được phép nằm ở giai đoạn khôi phục trước khi tổ chức bị tổn hại đáng kể. Nam đặt số hoàn toàn giả định: kho bằng chứng cần 40 phút, registry 10, chính sách 5, chỉ mục dựng lại 90 phút nhưng phải đợi kho bằng chứng, dịch vụ chấm 10 phút sau khi registry, chính sách và chỉ mục đã xong. Làm lần lượt mất 155 phút; song song hết mức cũng không dưới 140, vì chuỗi dài nhất là kho, chỉ mục, dịch vụ. Tối ưu registry không bớt được phút nào.

“Còn chạy hai bản cho chắc?” Huy hỏi. “Cả hai ăn chung một thứ thì được bao nhiêu?” Hai bản, mỗi bản sẵn sàng 99% và hỏng độc lập, cho $1-0{,}01^2 = 0{,}9999$. Cùng dựa vào một thành phần sẵn sàng 99,5% thì còn khoảng 0,9949, thấp hơn chính thành phần chung. Chưa ai chọn RTO, RPO nào cho AEGIS.

## Nhãn từ đâu ra

Gần cuối buổi, Minh mở chuyện cậu để dành. “Cải tiến thì phải học lại, nhãn lấy từ cảnh báo analyst đã đóng. Vụ 22/4, H1, tức tác vụ đặt sẵn chạy hợp lệ, đang mạnh hơn. Em gán lành luôn cho đủ dữ liệu được không?”

“Không,” Huy nói ngay. “Tôi giữ vụ đó. Nó chưa đóng.”

“H3, một máy bên trong bị chiếm, chưa loại,” Phương thêm. “Cậu gán lành, mô hình sau học rằng một phiên như thế là bình thường. Nếu H3 đúng, cậu vừa dạy nó bỏ qua đúng cái ta đang tìm.”

“Vậy em để ra ngoài.”

“Để ra ngoài cũng là một chọn lựa,” tôi nói. “Xem nó làm gì với mô hình sau.”

Sculley và cộng sự ở Google gọi đây là **vòng phản hồi trực tiếp**: mô hình tác động lên chính việc chọn dữ liệu huấn luyện tương lai của nó; bài viết nói có thể giảm bằng một lượng ngẫu nhiên hóa, hoặc cách ly một phần dữ liệu khỏi ảnh hưởng của mô hình.

Tôi đề nghị lượng ngẫu nhiên ấy: mỗi tuần trong 100 suất xem, giữ 80 cho điểm cao nhất, bốc 20 từ phần còn lại. Huy nhăn mặt vì mất 20 suất. Minh dựng thế giới giả: lịch sử 20.000 sự kiện đủ nhãn, chỉ một kiểu việc độc; sau đó xuất hiện kiểu thứ hai, lộ ở một đặc trưng khác, tức nửa phần trăm sự kiện đổi cách làm. Tám tuần, mỗi tuần 5.000 sự kiện, 1% độc chia đều hai kiểu, học lại hằng tuần. Cuối cùng mô hình báo 2% cao điểm nhất của một tuần mới 100.000 sự kiện, và ta đếm nó bắt được bao nhiêu mỗi kiểu. Mô hình là hồi quy logistic bốn đặc trưng. Hàng ngẫu nhiên mang **trọng số nghịch đảo xác suất**: 20 suất đại diện cho khoảng 4.900 hàng, nên mỗi hàng được nhân khoảng 246. Minh chạy mười hạt. Linh chạy lại bằng mười hạt khác: kiểu mới bắt trung bình từ 27% tụt còn 19%. Hai người chạy tiếp bốn lô 100 hạt; bảng dưới là lô đầu.

| Cách lấy nhãn | Bắt kiểu mới, trung bình | thấp nhất – cao nhất | hạt gần như mù (dưới 4%) | Bắt kiểu cũ |
|---|---:|---:|---:|---:|
| phần không xem coi là lành | 1,8% | 0,4 – 3,2% | 100/100 | 80% |
| chỉ học từ hàng đã xem | 1,8% | 0,4 – 3,2% | 100/100 | 80% |
| 80 cao nhất + 20 ngẫu nhiên, có trọng số | 24% | 0,2 – 72% | 38/100 | 61% |
| 80 + 20 ngẫu nhiên, không trọng số | 1,8% | 0,4 – 3,6% | 100/100 | 80% |
| biết hết nhãn (không làm được ngoài đời) | 29% | 24 – 35% | 0/100 | 65% |

Mô hình báo 2% số sự kiện, nên mù hẳn cũng bắt được quanh 2% do tình cờ. Hai dòng đầu đúng là mù; gán lành hay bỏ ra ngoài, ở thế giới này, gần như không khác nhau.

Dòng cuối không phải trần. Nó biết hết nhãn nhưng vẫn phải chia 2% cảnh báo cho hai kiểu. Ở 34 trên 100 hạt, dòng có trọng số bắt kiểu mới cao hơn cả hạt tốt nhất của dòng cuối, đổi bằng việc bỏ bớt kiểu cũ, có hạt chỉ còn 13%. Tôi đã nghĩ 20 suất ngẫu nhiên sẽ kéo mô hình về. Trung bình 24% nghe như được; cột “gần như mù” nói rằng hơn một phần ba số lần thì không. Con số 24% cũng không chắc: bốn lô 100 hạt cho trung bình từ 18% đến 24%, mù từ 38 đến 45.

Linh tính phần may rủi. Mỗi tuần có khoảng 25 hàng kiểu mới trong khoảng 4.920 hàng còn lại, bốc 20. Xác suất suốt tám tuần không bốc trúng hàng nào là $(1-25/4920)^{160} \approx 0{,}44$, cùng cỡ với 38 hạt mù. Bỏ trọng số thì có trúng cũng chẳng ăn thua: trung bình cả tám tuần chỉ khoảng 3 hàng kiểu mới tới tay người xem, đặt cạnh hai vạn hàng cũ.

“Vậy 20 suất của tôi mua được gì?” Huy hỏi.

“Một cách *biết* mình đang bỏ sót, nếu chờ đủ lâu,” Linh nói. “Muốn 95% là bốc trúng ít nhất một hàng thì cần chừng 30 tuần ở tỉ lệ này. Không phải một cách chữa.”

Chúng tôi chốt ở mức thiết kế: mỗi nhãn ghi nó đến bằng đường nào và với xác suất bao nhiêu; chưa biết thì để chưa biết, không thành số không; bản học lại chỉ là ứng viên. Vụ 22/4 đứng ngoài tập huấn luyện cho tới khi có người đóng nó bằng bằng chứng.

## Bản mới đứng cạnh bản cũ

Ứng viên trước hết **chạy bóng** (shadow): bản đang phục vụ, **champion**, vẫn quyết định; bản ứng viên, **challenger**, chấm cùng sự kiện và chỉ ghi. Sau đó là **canary**: cho ứng viên quyết định thật trên một phần nhỏ lưu lượng, có chốt dừng. Chốt đầu tiên của Nam: tỉ lệ lần gọi chấm thất bại không quá 10%, p95 độ trễ (mức mà 95% yêu cầu nhanh hơn) không quá 180 ms; đạt thì thăng bản đang mang alias `candidate`.

Huy không cần ai mời, Minh ngồi vào cạnh anh. Chốt hai của Minh đòi: bộ định tuyến, không phải ứng viên, giữ danh sách mã yêu cầu đã giao, ít nhất 20; nhật ký có đúng từng mã ấy một lần; mỗi hàng mang đúng dấu của gói được đo; lỗi là 0 hoặc 1; độ trễ hữu hạn, không âm; không có độ trễ tức là quá hạn, tính là lỗi và là 1.000 ms; và thăng đúng cái dấu đã đo.

Huy gõ thêm hai đầu vào, chín hàng chậm 50 giây ghi là không lỗi, và một mã giao bị lặp. Chốt vừa viết để lọt cả hai, vì nó chỉ coi là quá hạn khi độ trễ *trống* và không đòi mã duy nhất. Một độ trễ là số nguyên dài bốn trăm chữ số còn làm nó văng lỗi thay vì trả lời. Bản sửa đòi thêm mã không lặp, và cứ chậm hơn 1.000 ms là quá hạn, nhật ký ghi gì cũng vậy.

| Đầu vào | Chốt một | Chốt hai đã sửa |
|---|---|---|
| ứng viên tốt | thăng | thăng |
| 6 lỗi trên 20 | chặn | chặn |
| không có hàng nào, hoặc mọi yêu cầu quá hạn | thăng | chặn |
| độ trễ NaN hoặc âm, thiếu trường lỗi | thăng | chặn |
| xóa hàng hỏng, lặp một hàng tốt, hàng của ứng viên trước | thăng | chặn |
| 200 hàng, 20 lỗi, thêm 9 hàng chậm 50 giây ghi là không lỗi | thăng | chặn |
| danh sách giao lặp một mã, nhật ký lặp một hàng | thăng | chặn |
| alias bị trỏ sang bản chưa đo sau khi đo | thăng bản chưa đo | thăng bản đã đo |
| nhật ký viết lại nhất quán, sáu lỗi ghi thành 0 | thăng | **thăng** |
| bộ định tuyến chỉ giao việc dễ | thăng | **thăng** |

Hai dòng cuối thì khác: đầu vào của chốt giống hệt ứng viên tốt tới từng ký tự, nên không hàm nào đọc riêng nhật ký phân biệt được; muốn chặn phải đổi người được ghi nhật ký và người được chọn lưu lượng.

Linh còn một đòn không cần sửa byte nào: chạy lại. Một bản có tỉ lệ lỗi thật $r$ qua chốt “tối đa 2 lỗi trên 20” với xác suất $p(r)=\sum_{k=0}^{2}\binom{20}{k}r^k(1-r)^{20-k}$; thử $t$ lần với hàng mới, độc lập, thì xác suất có một lần xanh là $1-(1-p)^t$. Với $r=15\%$, gấp rưỡi ngưỡng, một lần qua được 40%, ba lần 79%, năm lần 93%.

“Bấm năm lần là gần như chắc qua,” Minh nói chậm.

![Với tỷ lệ lỗi 15 phần trăm, xác suất qua là 40 phần trăm sau một lần và 93 phần trăm sau năm lần.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/4a98d54f-23a2-4d3c-bd36-6be1c7431818.png)

*Hình 44.1. Xác suất một gói có ít nhất một lần qua chốt khi được thử lại nhiều lần.*

Ghi “mỗi dấu gói chỉ đo một lần” chặn được người bấm lại. Đổi một byte thì có dấu mới và lượt mới, nên còn phải đếm số ứng viên đã nộp và ai nộp. Phần này mới là ý định. Công cụ triển khai cũng có trạng thái không xanh không đỏ: Argo Rollouts gọi kết quả ấy là *inconclusive* và tạm dừng chờ người. Chốt của Nam cũng cần nó: thiếu hàng không phải là đạt.

## Đo dịch vụ, và ai quyết khi hết ngân sách

Anh Tuấn ghé lúc bốn giờ, nghe Nam kể ba probe, rồi hỏi: “Tôi biết nó tốt hay xấu bằng con số nào?”

Sách thực hành SRE của Google khuyên **SLI** là tỉ số giữa số sự kiện tốt và tổng số sự kiện; **SLO** là mục tiêu cho tỉ số đó trong một khoảng thời gian; **ngân sách lỗi** là 100% trừ SLO. Chúng tôi đề nghị một SLI: phần sự kiện được ghi quyết định đủ trường trong 60 giây kể từ lúc tới, mẫu số là mọi sự kiện đã tới. Kể cả cái quá hạn, vì trong một mẫu 20 độ trễ bịa, p95 là 245,3 ms; thêm bốn yêu cầu quá hạn 1.000 ms thì p95 là 1.000 ms. Bỏ chúng khỏi mẫu là bảng điều khiển đẹp lên đúng khi dịch vụ tệ đi.

Với mục tiêu 99% trong 28 ngày, một đợt 5% xấu tiêu ngân sách nhanh gấp $0{,}05/0{,}01 = 5$ lần mức vừa đủ, gọi là **burn rate** 5. Kéo dài ba giờ, lưu lượng đều, nó ăn khoảng 2,2% ngân sách; kéo mãi thì hết sau khoảng 134 giờ.

“Hết thì sao?” Anh Tuấn hỏi đúng câu Huy định hỏi.

“Phải có một chính sách viết trước, nói làm gì và ai làm, ví dụ đóng băng thay đổi cho tới khi dịch vụ về trong mục tiêu. Người làm chủ SLO phải đủ quyền đổi tốc độ ra tính năng lấy độ tin cậy.”

“Người đó là tôi,” anh nói. “Nhưng lộ dữ liệu chéo bên thuê thì đừng đưa vào ngân sách nào. Một lần là dừng.” Rồi anh hỏi ai trực đêm và người đó được trả thêm không. Cả hai câu không ai trả lời được.

## Đoạn văn máy viết

Phương lật tới mẫu thẻ. Thẻ do mã in; chỗ duy nhất còn cho mô hình ngôn ngữ là đoạn tùy chọn dưới thẻ, ghi “chưa kiểm”, không được mang con số riêng. “Anh đổi lời nhắc của đoạn ấy,” cô nói với Nam, “rồi cho qua hàng vàng, chạy bóng, canary, xanh hết. Đoạn đó đã được kiểm chưa?”

Nam định đáp rồi thôi. Hàng vàng so một số nguyên. Canary đếm lần gọi hỏng và độ trễ. Không chốt nào đọc câu văn. Còn cổng trích dẫn hôm qua chỉ kiểm hình thức: 16 trên 17 câu trả lời chứa câu đọc ngược một phép thử vẫn qua cả ba mức.

“Vậy bản đầu khỏi sinh đoạn ấy,” tôi nói. “Đoạn ấy chỉ là tùy chọn, lúc hai giờ sáng nó là thêm một thứ phải trực, và ta chưa có cách nói nó đúng. Ai muốn bật lại thì vẫn nhãn ‘chưa kiểm’, không con số, và mỗi lần đổi lời nhắc hay tên mô hình là một bản phát hành ghi trong bản kê.” Nam gạch mô hình ngôn ngữ khỏi bản đầu. Phần vận hành vừa gạch ấy người ta hay gọi là LLMOps; khi mô hình được gọi công cụ thì thành AgentOps, và quyền công cụ cũng phải nằm trong bản kê. Phần chung cho học máy là MLOps, gồm cả kiểm định, phục vụ, giám sát và siêu dữ liệu.

## Trả lời câu hỏi đầu

Trời xế. Nam trả lời Huy, chia làm hai phần. Đã chạy được trên máy Minh, tất cả bằng dữ liệu giả: mô phỏng vòng phục vụ và bộ đếm, hàng vàng, khóa bộ đệm, chốt canary, thử nghiệm nhãn. Mới nằm trên bảng: dịch vụ thật, probe trên cụm, báo đĩa, đường suy giảm, hộp cát cho cổng, giới hạn lượt canary, SLO, lịch trực.

“Đêm thứ Bảy này ai gõ lệnh?” Huy hỏi lại.

“Không ai,” tôi nói. “Vì không có gì đang chạy. AEGIS vẫn chỉ đọc, và V7 còn chưa được ký. Theo cách đánh số của ta, nền chạy vẽ chiều nay sẽ là V8, vòng học lại là V9. Trước khi có thứ gì tự chạy lúc hai giờ sáng, phải có tên người nhận cuộc gọi, và một người đã thử đánh thức hệ từ bản sao lưu.”

Huy gật, rồi quay về việc của anh. “Thứ Hai tôi xem lại vụ. Cả chiều nay có gì đổi H1 hay H3 không?”

“Không.”

Anh Tuấn đứng ở cửa, máy đã cầm trên tay. “Tuần này các anh đưa tôi nhiều thứ ‘đã thử’ và nhiều thứ ‘mới vẽ’. Tôi muốn một buổi ngồi xem cả hai, từ đầu tới cuối, kèm những câu các anh chưa trả lời được. Ai sẽ trình?”

Cả phòng nhìn về phía Minh, và cậu đang nhìn tôi.
