---
title: "Chương 32: Máy đọc log và báo cáo có ngữ cảnh"
datePublished: 2026-12-14T09:25:47.834Z
cuid: cmxn2hzo4000008l806c2bofm
slug: ai-for-cybersecurity-son-45ch-v4-ch032
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5d808327-bead-4987-a9db-e3f13bb2fe54.png
tags: ai, machine-learning, cybersecurity

---

## Chữ được khoanh

Sáng thứ Tư 3/6, dòng cấp token vẫn nằm trên bàn, vòng bút của Minh quanh chữ `client_id` từ hôm qua:

```text
time=2026-04-22T09:01:50+07:00  event=token_issued
grant_type=client_credentials   client_id=svc-report
jti=tok-4471                    scope=report:export
expires_in=3600                 source_ip=203.0.113.40
```

“Em nghĩ cả tối,” cậu nói. “Chương trình phải biết trước tên trường. Bảo nó tìm `client_id=` rồi lấy phần đứng sau.”

Phương đặt cốc xuống. “Bản phát hành sau họ đổi thành `cid` thì sao?”

“Thì nó không thấy gì.”

“Còn biết cách khác không?” tôi hỏi.

Cậu đếm trên đầu ngón tay. Biết vị trí: trường ấy đứng thứ mấy trong dòng. Biết hình dạng giá trị: công ty có sổ đăng ký các ứng dụng được xin token, giá trị nào nằm trong sổ thì lấy. Hoặc giữ một bảng bí danh, `client_id` và `cid` là một.

Tôi giao cho cậu dựng một nguồn giả cùng kiểu, bốn client, rồi phá nó theo bốn cách: đổi tên khóa, xáo thứ tự trường, thêm trường `requested_by` cũng chứa tên một client, và cách tôi quan tâm nhất là dùng lại tên cũ cho nghĩa mới, `client_id` giờ là ứng dụng gọi hộ còn chủ thể thật chuyển sang `subject`. Đây là dòng bịa; đội gateway chưa đổi gì mà ta biết. “Sổ đăng ký sống qua cả bốn,” Minh nói trước khi chạy. “Nó không dựa vào tên hay chỗ.”

Mỗi ô là số dòng trên 1.000 cho kết quả đúng, để trống, hoặc sai mà không báo.

| Cách lấy khóa | Không đổi | Đổi tên | Xáo thứ tự | Thêm `requested_by` | Dùng lại tên |
|---|---|---|---|---|---|
| Theo tên `client_id` | 1000 đúng | 1000 trống | 1000 đúng | 1000 đúng | 1000 sai |
| Theo vị trí | 1000 đúng | 1000 đúng | 159 đúng, 841 sai | 1000 sai | 1000 sai |
| Theo tên, có bí danh `cid` | 1000 đúng | 1000 đúng | 1000 đúng | 1000 đúng | 1000 sai |
| Theo sổ đăng ký | 1000 đúng | 1000 đúng | 1000 đúng | 1000 trống | 1000 trống |

“Em cược trật,” Minh nói.

Sổ đăng ký không sai dòng nào, nhưng ở hai thay đổi cuối nó thấy hai cái tên đều hợp lệ và chịu. Linh xem mã rồi bảo bảng này chẳng đo gì cả: mỗi ô suy được từ định nghĩa trước khi chạy. Cô đúng. Giá trị của nó là bắt chúng tôi viết ra từng cách tựa vào giả định nào.

Phương gõ vào cột cuối. “Ba cách đầu trả về một tên ứng dụng khác, trông hoàn toàn bình thường. Người bị ghi vào hồ sơ là ứng dụng gọi hộ.”

Câu trả lời cho chữ được khoanh, vì thế, dài hơn một tên trường. Chương trình phải biết *nguồn nào, phiên bản nào, trường nào mang nghĩa gì*, và biết điều đó từ bên sinh ra log, vì trên dòng ở cột cuối có thêm trường `subject`, nhưng không gì trên dòng nói `client_id` đã đổi nghĩa. Hôm 4/5 ta gửi đội gateway câu hỏi parser phiên bản nào sinh ra bản ghi; tới hôm qua vẫn chưa có trả lời.

Huy kéo ghế. “Trong lúc chờ họ thì ca đêm làm gì?”

“Chạy hai cách cùng lúc, theo tên và theo sổ,” tôi nói. “Hai bên khác nhau, kể cả một bên trống, thì không nối, giữ dòng gốc và đếm. Số đó nhảy lên sau một đợt phát hành là tín hiệu để người mở ra đọc.” Cái giá thấy ngay trên bảng: ở cột `requested_by`, cách theo tên đúng mà ta vẫn dừng.

## Khi cả câu chữ đổi

Huy đưa ra thứ khó hơn: log xác thực không có khóa nào, chỉ có câu. **Parsing** là tìm trong các câu ấy phần cố định, gọi là **template**, và phần biến đổi, tức tham số. Nó khác tách token, việc chỉ cắt chuỗi thành mảnh. Drain là một parser chạy trực tuyến, gom dòng vào mẫu bằng một cây có độ sâu cố định. Minh không cài Drain. Cậu viết bản thô hơn nhiều để nhìn cho rõ một núm vặn: hai dòng cùng số token, tỉ lệ vị trí giống nhau đạt **ngưỡng** thì chung một mẫu, chỗ khác nhau thành `<*>`.

Cậu sinh bốn loại dòng: đăng nhập thất bại, đăng nhập thành công, đổi bí mật client, thu hồi bí mật client. Rồi một “bản phát hành” viết lại riêng câu thất bại, từ `auth failure for user u07 from …` thành `sign-in rejected : principal u07 origin …`. Cột giữa đếm số dòng trên 400 bị gom chung mẫu với loại khác, trung vị qua 20 lần sinh.

| Ngưỡng | Số mẫu trước phát hành | Dòng gom nhầm | Mẫu mới sau phát hành |
|---:|---:|---:|---:|
| 0,3 và 0,5 | 2 | 188,5 | 1 |
| 0,6 | 3 | 95 | 1 |
| 0,7 | 4 | 0 | 1 |
| 0,8 | 86 | 0 | 48,5 |
| 0,9 | 348,5 | 0 | 276 |

Ngưỡng thấp thì “failure” và “success” chui vào chung một mẫu, mất đúng chữ quan trọng nhất. Ngưỡng cao thì hỏng kiểu kia: hai câu thất bại bảy token, khác cả tên lẫn địa chỉ, chỉ giống 5/7, khoảng 0,71, nên từ 0,8 chúng không còn tự gom được với nhau và số mẫu nhảy vọt. Trên bốn loại dòng này, 0,7 đẹp. Kể cả ở đó, một câu viết lại vẫn là một mẫu mới: cùng một sự kiện, hai mã.

“Mã mới thì sao?” Huy hỏi. “Ai đọc mã?”

Mô hình đọc. **DeepLog** đổi mỗi dòng thành mã mẫu rồi cho một LSTM, loại mạng hôm 29/5, đoán mã kế tiếp từ vài mã trước. Mã thật không nằm trong $g$ mã được đoán cao nhất thì bị coi là bất thường; tham số của dòng được xét bằng một phần riêng. Một mã chưa hề có lúc huấn luyện thì không nằm trong danh sách đoán. Giả sử một phiên có 20 sự kiện, mỗi sự kiện độc lập thuộc loại bị viết lại với xác suất 0,1. Phần phiên dính ít nhất một mã lạ là

$$1-0{,}9^{20}\approx 0{,}878.$$

“Gần chín phần mười số phiên,” Huy nói chậm. “Vì người ta sửa một câu chữ.”

Chuyện này không chỉ có trên bảng. Bài LogRobust kể rằng ở một dịch vụ trực tuyến họ nghiên cứu, tới phiên bản mới nhất thì 30,3% mẫu log đã đổi. Cách của họ là thay mã bằng **vector ngữ nghĩa** dựng từ các chữ trong mẫu, để một mẫu viết lại vẫn nằm gần mẫu cũ. Trên dữ liệu Hadoop mà họ tự cấy thay đổi, tỉ lệ cấy tăng từ 5% lên 20% thì F1 giảm từ 0,96 xuống 0,89.

Linh thêm một bài khác, của Le và Zhang, đem năm mô hình ra đo lại. Trên bộ BGL, F1 của DeepLog là 0,927 khi dữ liệu huấn luyện được chọn ngẫu nhiên và 0,426 khi cắt theo thời gian; đổi parser thì riêng DeepLog trên bộ này gần như đứng yên, 0,425 tới 0,427, còn LogAnomaly chạy từ 0,483 tới 0,700.

“Cắt theo thời gian thì tương lai mới có mã lạ,” cô nói. “Trộn ngẫu nhiên là cho mô hình xem trước bản phát hành sau.”

## Báo cáo không dùng chữ của mình

Phương cần việc khác. Cô muốn hỏi một kho báo cáo mối đe dọa: đoạn nào tả chuyện *lấy bí mật của một ứng dụng rồi tự xin token*? Giới phân tích gọi cách hành động kiểu đó là **TTP** (chiến thuật, kỹ thuật và thủ tục). Đó chưa phải điều ta biết đã xảy ra hôm 22/4; nó là một đường của H3 mà cô muốn đọc xem người khác tả ra sao.

Minh gõ câu hỏi, “attacker stole client_secret to request access_token”. Một đoạn viết “intruder lifted the app_credential to mint bearer_token” nói đúng chuyện ấy mà không chung từ khóa nào với câu hỏi.

Cách đơn giản nhất để biến một đoạn thành số là **bag-of-words**, túi từ: mỗi từ trong từ vựng một ô, ghi số lần nó xuất hiện. Với từ vựng [admin, attacker, used, not], câu “admin used secret not attacker” thành [1, 1, 1, 1]. Câu đảo, “attacker used secret not admin”, cũng thành [1, 1, 1, 1]. Mọi phép tính chỉ nhìn túi sẽ cho hai câu cùng một điểm, dù chúng buộc tội hai người khác nhau.

Chúng tôi không có kho báo cáo đủ lớn có nhãn, nên cậu sinh một kho giả bằng tiếng Anh, đúng thứ tiếng phần lớn báo cáo cô đọc. Mỗi câu lắp từ khung và các nhóm từ đồng nghĩa: năm cách gọi kẻ tấn công, năm động từ lấy cắp, năm cách gọi bí mật, năm động từ xin, năm cách gọi token. Có hai phần tách nhau. **Kho nền** là 3.000 câu để công cụ học từ; phần đem chấm là 200 đoạn khác, gồm 20 đoạn đúng, 15 đoạn **người nhà** (cùng khung nhưng chủ ngữ là admin, engineer, pipeline và động từ là rotated, renewed), 15 đoạn **phủ định** (“there is no sign that …”), còn lại nói chuyện khác. Một phần năm kho nền là câu cho biết mỗi vai còn làm gì khác, kẻ tấn công gửi thư lừa, người vận hành mở phiếu. Phương chỉ có thì giờ đọc 20 đoạn đầu.

Bốn cách xếp hạng:

- **Từ khóa:** analyst liệt kê trước hai từ cho mỗi nhóm; đoạn khớp càng nhiều nhóm càng đứng trên.
- **TF-IDF:** túi từ có trọng số như hôm 28/5, so với túi từ của câu hỏi bằng cosine. Từ không có trong kho nền thì bỏ.
- **Vector học:** giải thích ngay dưới.
- **Vector ngẫu nhiên:** đối chứng, mọi thứ giống vector học nhưng mỗi từ nhận một vector bốc ngẫu nhiên.

Vector học, hay **embedding**, gán cho mỗi từ một dãy số sao cho từ hay đứng giữa những hàng xóm giống nhau thì có dãy số gần nhau. Bản của cậu đếm trong kho nền từ nào đứng cách từ nào không quá ba chỗ, rồi đổi số đếm thành $\max\bigl(0,\ \ln\frac{p(w,c)}{p(w)\,p(c)}\bigr)$, tức đôi $w, c$ đi với nhau nhiều hơn mức tình cờ bao nhiêu; chẳng hạn $p(w,c)=0{,}01$ và $p(w)=p(c)=0{,}05$ cho $\ln 4\approx 1{,}39$. Bảng thu được có một hàng một cột cho mỗi từ. Phân tích giá trị suy biến (SVD) tóm nó lại còn 20 con số mỗi từ, giữ lại phần lớn nhất của cấu trúc trong bảng, nên hai từ có hàng giống nhau ra hai dãy gần nhau. Vector của một đoạn là trung bình các vector từ có trọng số IDF, và điểm của đoạn là cosine giữa vector đó với vector của câu hỏi.

Kho nền còn một thông số tôi bảo cậu để lộ ra: **độ phủ**, mỗi nhóm năm từ thì kho nền từng thấy mấy từ. Từ nằm trong câu hỏi luôn có mặt, nên độ phủ 1 nghĩa là chỉ biết đúng từ của câu hỏi, không đồng nghĩa nào. Mặc định là 3.

Lần chạy đầu đẹp ngay.

| Đoạn đúng trong 20 đoạn đầu | Từ khóa | Vector học |
|---|---:|---:|
| Độ phủ 1 | 10,3 | 13,3 |
| Độ phủ 3 | 9,3 | 15,3 |
| Độ phủ 5 | 9,7 | 19,9 |

Linh không nhìn số, cô đọc mã sinh. “Đoạn phủ định nào cũng mở đầu bằng ‘there is no sign that’ hay câu tương tự. Đoạn đúng và đoạn người nhà thì vào thẳng việc. Công cụ chỉ cần né đoạn có phần mở đầu là né được mười lăm cái bẫy.”

Cô muốn mọi đoạn, loại nào cũng vậy, đều có một cụm mở, và cụm khẳng định chỉ khác cụm phủ định ở chữ phủ định: “there is a sign that” đối “there is no sign that”.

“Cân lại thì phần hơn của vector sẽ teo,” tôi nói trước khi cậu chạy, “và đoạn phủ định sẽ leo lên. Trung bình vector không có chỗ nào để ghi chữ ‘no’ đang phủ lên cái gì.”

Minh viết kho sinh mới, chạy lại cả bốn cách, và lần này thêm một cột chấm trên ba khung câu mà kho nền chưa từng thấy. Ba cột giữa là khung đã thấy.

| Cách xếp hạng (độ phủ 3, trung bình 20 lần sinh) | Đúng | Người nhà | Phủ định | Đúng, khung mới |
|---|---:|---:|---:|---:|
| Từ khóa | 10,2 | 2,5 | 7,2 | 10,3 |
| TF-IDF | 8,8 | 3,8 | 6,7 | 9,3 |
| Vector học | 10,8 | 3,9 | 5,3 | 10,2 |
| Vector ngẫu nhiên | 3,5 | 2,0 | 3,8 | 4,2 |

Từ 15,3 xuống 10,8, đoạn phủ định từ chưa tới một lên 5,3. Hơn từ khóa nửa đoạn, và trên khung mới thì kém một phần mười. Lần chạy đầu chủ yếu đo một kẽ hở trong kho sinh.

Phương không cần biết vì sao. “Tôi đọc 20 đoạn, chín đoạn là bẫy.” Ba cách đầu đều đưa cho cô chừng chín tới mười rưỡi đoạn đổ tội cho người nhà hoặc đoạn nói chuyện đã *không* xảy ra.

“Vậy nó chẳng học được gì?” Huy hỏi.

Có học. Nó bỏ xa vector ngẫu nhiên. Và khi Minh rút hết bẫy khỏi 200 đoạn, vector học đưa lên 19,9 đoạn đúng trong 20, từ khóa 13,4.

Linh hỏi ngay: “13,4 là với mấy từ analyst liệt kê?” Vẫn hai từ mỗi nhóm. Cậu cho liệt kê ba: từ khóa lên 18,2, trên khung câu lạ là 18,3, còn vector ở khung lạ chỉ 17,9. Bốn, năm từ thì từ khóa gần như lấy đủ 20. Vector học tìm đoạn *cùng đề tài* rất khá khi người hỏi nghèo từ; người hỏi kể được đủ cách gọi thì không cần nó. Còn chuyện ai làm, và có làm không, bảng trên cho thấy nó trả lời kém.

![Đoạn đúng trong 20 đoạn đầu theo độ phủ trên kho cân bằng. Từ khóa: 9,8; 10,2; 9,0. Vector học trên khung đã thấy: 9,1; 10,8; 12,6. Vector học trên khung mới: 3,9; 10,2; 11,9.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/5d808327-bead-4987-a9db-e3f13bb2fe54.png)

*Hình 32.1. Số đoạn đúng trong 20 đoạn đầu theo độ phủ, kho cân bằng. Dữ liệu tổng hợp, chạy cục bộ.*

Linh bắt cậu quét các núm của kho giả trước khi ai viết kết luận, mỗi lần đổi một núm, trên cả khung cũ lẫn khung mới.

Ở kho có bẫy, phần hơn của vector không bền: trong 32 cấu hình khác nhau, nó hơn từ khóa ở khoảng một nửa với khung đã thấy (17) và chưa tới một nửa với khung lạ (13), nhiều nhất cũng chỉ 3,8 đoạn. Có mức nó gãy hẳn, như khi chỉ còn 5 chiều hoặc cửa sổ đếm thu về một từ.

Ở kho không bẫy, ngoài số từ analyst liệt kê, nó còn cần kho nền đã gặp từ hai từ mỗi nhóm, ít nhất 20 chiều và cửa sổ từ ba. Thiếu một thứ là có khung nó thua. Còn khi hàng đợi quá ngắn hay đoạn đúng quá nhiều thì hai bên cùng chạm trần. Hai mươi chiều và cửa sổ ba là lựa chọn đầu tiên của Minh, không chọn từ tập kiểm định nào.

Tôi đọc kết quả cho bảng quyết định đúng ở mức ấy. Trên kho giả dựng từ vài khung câu này, khi không có bẫy, analyst chỉ liệt kê được một hai từ mỗi nhóm, và ba điều kiện vừa kể đều đủ, vector học gom đề tài hơn từ khóa. Liệt kê được từ ba trở lên thì từ khóa thu hẹp khoảng cách hoặc hơn, nhất là trên câu lạ. Lẫn bẫy vào thì chúng tôi không có cơ sở bảo vector hơn.

Phương vẫn hỏi chuyện người nhà. Khi kho chấm chỉ có 5 đoạn đúng, vector học lấp 7,8 chỗ bằng đoạn người nhà và 8,9 chỗ bằng đoạn phủ định. Câu tách vai giúp ở phía người nhà: không có câu nào thì 6,6 đoạn người nhà lọt vào, tỉ lệ 10% còn 4,5, từ 20% tới 70% nằm giữa 3,6 và 4,1. Trong kho nền, “admin” và “attacker” đứng vào cùng những chỗ, và phần câu nói chúng khác nhau chỉ đẩy được tới đó.

Minh muốn biết riêng về phủ định. Cậu lấy 2.000 cặp cùng một lõi câu, chỉ khác chữ phủ định ở cụm mở. Vector học chấm câu khẳng định cao hơn ở 1.994 cặp.

“Thế là nó đọc được chữ ‘no’,” cậu nói.

“Thử câu không có cụm mở nào,” tôi bảo.

Câu trần thắng câu khẳng định ở cả 2.000 cặp. Gắn thêm cụm mở, kể cả cụm khẳng định, điểm đã tụt; cụm có “no” tụt thêm một chút. Một chút ấy đủ thắng khi hai câu chung lõi, không đủ khi lõi khác nhau, nên bảng trên vẫn có hơn năm đoạn phủ định trong 20.

Linh còn đòi một phép kiểm: fit IDF và vector trên kho nền *cộng* 200 đoạn đem chấm, thứ không được phép. Rò rỉ thường làm điểm đẹp lên. Ở đây, chỗ nào kho nền nghèo từ thì điểm lại sập: ở độ phủ 1, vector học rơi từ 9,1 xuống 0,7, TF-IDF cũng mất gần một nửa. Bỏ các từ xuất hiện dưới 50 lần trước khi dựng vector thì vector trở lại 9,1, còn TF-IDF không được cứu bằng cách đó. Cậu nghi thủ phạm là từ rất hiếm, thứ phép đổi số đếm ở trên cho điểm rất lớn, nhưng chưa tách được phần của IDF.

## Đọc theo ngữ cảnh

“Trung bình thì mất thứ tự,” Minh nói. “Hôm 29/5 mình có attention hỏi cả cửa sổ. Dùng cho chữ được không?”

Được, và đó là lõi của **Transformer**. Công thức vẫn là cái hôm đó: điểm $s_j = q^\top k_j/\sqrt{d_k}$, softmax thành trọng số, context là tổng các value. Khác một điều, mỗi từ có query riêng. Lấy hai câu của túi từ, và chỉ xét chữ “used” hỏi hai ứng viên chủ ngữ. Đặt tay: nhờ thông tin vị trí, key của từ đứng ngay trước nó được $s=2$, từ đứng sau chữ “not” được $s=0$; value của “admin” là $(1,0)$, của “attacker” là $(0,1)$. Trọng số ra $e^2/(e^2+1)\approx 0{,}88$ và $0{,}12$. Trong câu “admin used … not attacker”, “used” nhận $(0{,}88;\ 0{,}12)$; câu đảo nhận $(0{,}12;\ 0{,}88)$. Túi từ không tách được hai câu, phép trộn này thì tách được. Nhưng các con số ấy do tôi đặt. Mô hình thật có học ra query và key như thế không là chuyện của huấn luyện.

**BERT** tiền huấn luyện phần đó bằng cách che một số token rồi bắt mô hình đoán từ ngữ cảnh cả hai phía; bản gốc còn thêm bài đoán xem câu sau có nối câu trước không. Che chữ “stole” trong một câu, mô hình gán cho đáp án xác suất 0,2 thì chịu mất mát $-\ln 0{,}2\approx 1{,}61$; gán 0,9 thì còn 0,11. **LogBERT** đem đúng trò che ấy sang chuỗi mã log: che vài mã, mã thật không nằm trong $g$ ứng viên đầu thì tính là lạ, và thêm một mục tiêu kéo các phiên bình thường về gần một tâm chung. Nó vẫn đọc mã mẫu, nên câu chuyện mã mới sau phát hành chưa biến mất chỉ vì đổi mô hình; LogBERT được báo cáo trên ba bộ HDFS, BGL, Thunderbird, không phải trên thay đổi phiên bản của chúng tôi.

Nam hỏi giá. “Ai chạy, trên máy nào, chậm bao nhiêu?”

Sáng nay không ai chạy. Minh chưa huấn luyện Transformer nào, và Linh nhận thêm vào món nợ hôm qua: một mô hình ngữ cảnh đối trung bình vector, chấm trên khung câu mới, có đoạn người nhà và cặp phủ định.

“Chưa có số thì tôi không cấp máy,” anh nói.

## Cái gì được phép đi tiếp

Tôi chốt cho bản vẽ AEGIS. Dòng gốc giữ nguyên. Mỗi trường lấy ra phải kèm nguồn, phiên bản ánh xạ và cách lấy; hai cách lấy khác nhau thì trường để trống và được đếm. Bản ghi `client_id=svc-report` đang có vẫn dùng như cũ, vì người đã đọc dòng gốc, còn nghĩa của nó trên bản phát hành sau thì chưa ai hứa. Mẫu log mới được gắn nhãn *mới*, không gắn nhãn *bất thường*. Với báo cáo, điểm tương đồng chỉ quyết định đoạn nào được người đọc trước; màn hình hiện câu gốc, và không đoạn nào tự thành bằng chứng cho vụ. Công cụ nào muốn được dùng phải đo trên kho có bẫy cân hai phía và có câu khác khung câu học. H1 và H3 đứng nguyên; không dòng nào sáng nay là dữ kiện mới về ngày 22.

Huy đã mở sẵn sổ ca. Anh không hỏi về parser.

“Giả sử mai công cụ của Phương đẩy lên đầu một báo cáo ghi đúng tên miền lạ của S2,” anh nói. “Tôi chặn luôn chứ?”

Phương hỏi lại ba câu: ai viết, họ thấy tên ấy lúc nào, và lời đó còn đúng tới bao giờ.

Huy kẻ ba cột lên trang giấy, nhìn bản ghi của mình một lượt, rồi nhận ra không trường nào trong đó điền được vào cột nào.
