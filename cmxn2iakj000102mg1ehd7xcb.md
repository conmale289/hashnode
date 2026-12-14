---
title: "Chương 34: Tìm kiếm có căn cứ và câu trả lời có trích dẫn"
datePublished: 2026-12-14T09:26:01.921Z
cuid: cmxn2iakj000102mg1ehd7xcb
slug: ai-for-cybersecurity-son-45ch-v4-ch034
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/824a14bd-0b44-49a8-9a25-11e9b2a5625b.png
tags: ai, machine-learning, cybersecurity

---

## Không tờ nào được đánh dấu

Phương xoay màn hình về phía Minh trước khi cậu kịp ngồi: một thư mục báo cáo mối đe dọa cô lưu dần, cuộn mãi không hết. Câu cậu hỏi hôm qua, kho của chị có bao nhiêu báo cáo dài, cô không đáp bằng một con số. “Đủ để không ai đọc lại được,” cô nói. “Và không tờ nào được ai đánh dấu câu nói ngày thấy. Cậu muốn kiểm công cụ thì phải có đáp án trước.”

Huy, người trực phát hiện, đứng tựa cửa. “Tôi không cần đọc thư mục ấy. Tôi gõ một tên miền, tôi muốn ba thứ: ai thấy, thấy hôm nào, câu nào nói thế. Không có thì nói không có.”

Tôi viết hai việc lên bảng. Tìm ra đúng đoạn. Rồi trả lời sao cho người khác kiểm được câu trả lời bằng chính đoạn đó. Kiểu hệ thống ghép hai việc ấy có tên là **RAG**, sinh văn bản có truy xuất: một bộ tìm kiếm lấy ra các đoạn, một mô hình ngôn ngữ đọc chúng và viết câu trả lời. Bài đặt tên cho nó nối một mô hình sinh với chỉ mục Wikipedia qua một bộ truy xuất, và báo cáo câu chữ ra đúng sự thật hơn mô hình chỉ dựa vào tham số của mình trên các tác vụ họ đo. Câu đó nói “hơn”, không nói “đúng”.

“Ta chưa có kho thật có đáp án,” tôi nói, “nên dựng kho giả. Tên miền giả, ngày giả, tổ chức giả.”

Minh lo phần dựng. Mỗi báo cáo đúng mười câu theo một khung, tiếng Anh vì phần lớn báo cáo cô đọc là tiếng Anh. Đây là một tờ, lược bớt câu đệm:

```text
[1] Threat report R-00007 from Orrin CERT.
[2] Published on 14 May 2026.
[3] In this campaign the attackers steal browser cookies from a bank.
[4] The loader contacts 7hq2mzk4ra.sync-cdn.example.invalid to fetch its configuration.
    ...
[7] Our sensors saw the same host resolving on 18 March 2026.
[8] Registration records for that host date from 3 February 2026.
```

Linh, người lo đánh giá, đặt điều kiện trước khi cậu sinh. Ba loại chia đều: có ngày thấy; có câu **phủ định** kèm ngày (“did not see … on”); không hề có lần thấy tận mắt. Trong mỗi loại, một nửa câu về việc thấy nhắc lại tên miền, một nửa chỉ viết “the same host”. Tờ nào cũng có ngày công bố và ngày đăng ký tên miền, để hai thứ đó làm mồi như nhau ở mọi loại.

Tên miền giả dùng chung đuôi `sync-cdn.example.invalid` với tên của S2, thứ `WS-0417` tra sáng 22/4, để chúng giống nhau tới mức khó chịu. Riêng tên của S2 không nằm trong kho. Kho cho các câu hỏi đầu có 120 tờ, mỗi loại bốn mươi.

## Hai cách tìm

Trước khi tìm phải cắt. Một **đoạn** (chunk) là mẩu văn bản mà chỉ mục lưu và trả về; cắt ở đâu là quyết định của người dựng. Cấu hình Minh chọn trước khi xem kết quả: cửa sổ ba câu, trượt từng câu một, nên đoạn đầu là câu 1–3, đoạn kế là 2–4. Mỗi tờ ra tám đoạn, cả kho 960.

Cách tìm thứ nhất dựa vào chữ. **Chỉ mục đảo** ghi cho mỗi từ danh sách các đoạn chứa nó, nên câu hỏi chỉ phải mở vài danh sách thay vì đọc cả kho. Điểm thường dùng là **BM25**, họ hàng với TF-IDF Minh đã dùng: từ hiếm nặng hơn, lặp lại nhiều lần thì phần thưởng giảm dần, đoạn dài bị hiệu chỉnh.

$$\text{BM25}(q,d)=\sum_{w\in q}\text{IDF}(w)\cdot\frac{f_{w,d}\,(k_1+1)}{f_{w,d}+k_1\left(1-b+b\,\dfrac{|d|}{\text{avgdl}}\right)}$$

với $f_{w,d}$ là số lần từ $w$ xuất hiện trong đoạn $d$, $|d|$ độ dài đoạn, avgdl độ dài trung bình, và $\text{IDF}(w)=\ln\bigl(\frac{N-n_w+0{,}5}{n_w+0{,}5}+1\bigr)$ với $n_w$ đoạn chứa từ đó trong $N$ đoạn. Hai hằng số do người dùng đặt: $k_1$ (ở đây 1,2) quyết định phần thưởng cho việc lặp lại bão hòa nhanh hay chậm, $b$ (ở đây 0,75) là mức phạt độ dài. Trong kho 960 đoạn, tên miền của một tờ viết “the same host” chỉ nằm trong 3 đoạn, nên IDF của nó là $\ln(957{,}5/3{,}5+1)\approx 5{,}6$; chữ “on” giả sử nằm trong 600 đoạn chỉ được $\ln(360{,}5/600{,}5+1)\approx 0{,}47$. Một lần khớp tên miền nặng bằng hơn chục lần khớp chữ thường.

Cách thứ hai dựa vào **embedding**. Hôm thứ Tư mỗi từ có một vector và đoạn là trung bình của chúng. Lần này một mô hình đã huấn luyện sẵn đọc cả câu và trả ra một vector duy nhất; Sentence-BERT là cách dựng phổ biến: huấn luyện để hai câu cùng nghĩa ra hai vector gần nhau, rồi so bằng cosine, khỏi phải cho mô hình đọc từng cặp. Máy của Minh có sẵn bản nhỏ all-MiniLM-L6-v2: 384 chiều, cắt bỏ phần quá 256 mảnh từ. Đoạn dài nhất trong kho này 164 mảnh, nên không đoạn nào bị cắt ngầm.

Kiểu hai bộ mã hóa riêng, một cho câu hỏi một cho đoạn, cũng là lõi của DPR (Dense Passage Retrieval). Ở đó bộ truy xuất vector *được huấn luyện* bằng cặp câu hỏi và đoạn, và ở 20 đoạn đầu nó hơn BM25 9 đến 19 điểm trên phần lớn các bộ hỏi đáp của bài. Ngoại lệ là SQuAD, các tác giả cho là vì người đặt câu hỏi đã đọc đoạn trước và dùng lại chữ của nó, BM25 thắng. Mô hình Minh dùng thì không được huấn luyện thêm gì cho an ninh.

## Câu đúng nằm xa tên miền

Câu hỏi đầu tiên đúng kiểu của Huy: *On which date was X seen resolving?* Được tính là tìm đúng khi trong 5 đoạn đầu có một đoạn chứa **cả** câu nói về việc thấy **lẫn** tên miền; thiếu tên thì người đọc không biết “the same host” là ai. Chỉ hai loại báo cáo có ngày được hỏi. Đối chứng bốc thăm không quá 8%. Số là trung bình năm lần sinh kho.

| Cách cắt | BM25, câu nhắc lại tên | Vector, câu nhắc lại tên | BM25, “the same host” | Vector, “the same host” |
|---|---:|---:|---:|---:|
| Từng câu | 100% | 99% | 0% | 0% |
| Ba câu trượt | 100% | 94% | 0% | 0% |
| Năm câu rời | 100% | 90% | 0% | 0% |
| Cả tờ | 100% | 89% | 100% | 30% |

Minh nhìn hai cột số không. “Mô hình ngữ nghĩa cũng không nối được ‘the same host’ với tên miền?”

“Nó có được thấy tên miền đâu,” tôi nói. Tên ở câu 4, lần thấy ở câu 7. Cửa sổ ba câu không bao giờ chứa cả hai, cắt năm câu rời thì nhát cắt rơi đúng giữa. Vậy hai cột “the same host” ở ba hàng đầu suy được từ khung trước khi chạy; các con số còn lại thì không.

“Vậy cắt cả tờ,” Huy nói.

Cả tờ thì BM25 lấy đủ. Vector thì không: 89% với câu nhắc lại tên, 30% với “the same host”. Một vector phải gánh mười câu; tên miền là một chuỗi ngẫu nhiên lọt giữa chúng. Rồi Nam, người giữ hạ tầng, hỏi chuyện kho lớn lên. Minh sinh 480 và 1.920 tờ, vẫn cửa sổ ba câu: với câu nhắc lại tên, BM25 đứng ở 100%, vector đi từ 94% xuống 77% ở 1.920 tờ. Càng nhiều tên na ná, một vector càng khó giữ đúng từng ký tự.

Cách sửa không cần mô hình ngôn ngữ: lúc nạp, rút tên miền trong cả tờ bằng mẫu chuỗi và gắn vào **mọi đoạn** của tờ ấy làm trường lọc. Lọc theo trường đó rồi xếp bằng BM25, câu về việc thấy nằm trong 5 đoạn đầu ở mọi câu hỏi, kể cả “the same host”. Đừng đọc số ấy quá, tôi nói với Minh, vì hai lẽ. Sau khi lọc chỉ còn vài đoạn của một tờ, nên 5 đoạn đầu gần như là cả tờ; đoạn đứng đầu tiên chỉ đúng một nửa số lần, đúng những tờ nhắc lại tên. Và mỗi tờ giả chỉ có một tên miền, nên “the same host” không thể là ai khác. Tờ thật nêu ba tên thì gắn cả ba vào mọi đoạn không cho biết lần thấy thuộc tên nào. Đoạn trả về cũng không tự mang tên. Tôi ghi: *tìm bằng mẩu nhỏ, đọc bằng tờ cha, định danh đi theo dạng trường*.

## Khi câu hỏi đổi chữ

Phương cần loại câu hỏi khác: không có tên miền, chỉ có hành vi. “Báo cáo nào tả kẻ lấy mã phiên trình duyệt của một bên cho vay?” Minh dựng 120 tờ bằng đúng mọi tổ hợp của 5 hành vi, 6 thứ bị lấy và 4 loại nạn nhân, nên tờ nào cũng có 12 tờ hàng xóm chỉ khác nó một vế. Mỗi vế có hai cách nói; một nửa số tờ dùng cách này, nửa kia dùng cách kia. Bảng và số dưới đây là trường hợp câu hỏi được đặt bằng cách nói *không* phải của tờ cần tìm, đoạn vẫn là cửa sổ ba câu.

“Đổi chữ thì BM25 chết, embedding sống,” Minh cược. “Nó hiểu nghĩa.”

Vế đầu đúng: BM25 không đưa được tờ cần tìm vào 5 báo cáo đầu ở câu nào. Vector được 14%, so với chừng 4% nếu bốc bừa.

Linh đọc danh sách trả về. Tờ đứng đầu gần như lần nào cũng là tờ viết theo *đúng cách nói của câu hỏi*: vector làm thế ở 99% số câu hỏi. “Thử một kho mà không tờ nào dùng cách nói thứ hai,” cô nói. Minh cho cả 120 tờ nói cùng một kiểu rồi hỏi bằng kiểu kia. Ở kho đối chứng ấy vector được 66%. Vậy nó có bắt được cách nói khác, *khi trong kho không có ai khớp chữ tốt hơn*.

“Thư mục của chị nhiều khả năng đầy những tờ khớp chữ một nửa,” Linh nói với Phương. “Nhưng đó là đoán. Chưa ai đếm.”

Linh cũng chưa cho kết luận. “Đối thủ công bằng của embedding không phải BM25 trơ. Analyst biết từ đồng nghĩa thì sao?”

Minh thêm danh sách đồng nghĩa vào câu hỏi trước khi đưa cho BM25, và nói trước một điều: danh sách ấy chính là từ điển mà bộ sinh dùng, nên bản đủ là trần trên, không analyst nào có sẵn. Với cửa sổ ba câu, bản đủ cả 15 cặp được 99% ở kho trộn và 100% ở kho đối chứng. Bản chỉ có một nửa được 39% ở kho trộn, vẫn hơn 14% của vector; ở kho đối chứng thì ngang vector. Cắt từng câu thì khác hẳn: ở kho đối chứng vector vượt xa BM25 nửa danh sách, còn kho trộn thì ngược lại. Embedding đáng giá ở đâu tùy cách cắt, tùy kho có ai khớp chữ, và tùy người hỏi biết bao nhiêu từ đồng nghĩa.

Cỡ đoạn cũng đổi kết quả. Ở kho đối chứng, vector được 93% khi cắt từng câu, 66% với ba câu, 26% khi để cả tờ; ở kho trộn thì cỡ nào cũng chỉ quanh 10 đến 14%. Muốn nối tên miền với ngày thì cần cả tờ; tìm hành vi, khi không bị chữ khác giành mất, thì mẩu nhỏ lợi hơn. Đó là lý do nữa để tách mẩu dùng tìm khỏi tờ dùng đọc.

## Hợp nhất hai danh sách

Cách hiển nhiên là dùng cả hai. **Tìm kiếm lai** (hybrid) lấy danh sách của BM25 và của vector rồi gộp. Hai loại điểm không cùng đơn vị, nên **RRF**, hợp nhất theo nghịch đảo thứ hạng, chỉ nhìn thứ hạng:

$$\text{RRF}(d)=\sum_{r}\frac{1}{k+\text{rank}_r(d)}$$

Bài gốc cố định $k=60$ sau một thử nghiệm dò và báo cáo RRF hơn hệ đơn tốt nhất trên ba trong bốn bộ dữ liệu từ TREC, chuỗi đánh giá hệ truy xuất thông tin.

Tôi tính một ví dụ. Tờ đúng đứng hạng 1 ở vector và hạng 40 ở BM25, vì BM25 không thấy chữ nào đáng kể: $1/61+1/100\approx 0{,}0264$. Một tờ sai đứng hạng 5 ở cả hai: $2/65\approx 0{,}0308$. Tờ sai lên trên. Bên không thấy gì vẫn có lá phiếu nặng đủ để kéo lệch.

Đó đúng là điều xảy ra. Ở kho đối chứng, RRF được 20% trong khi một mình vector 66%. Ở câu hỏi tên miền với đoạn ba câu, BM25 đã 100% và RRF cũng 100%. Với đoạn là cả tờ, tính chung hai kiểu viết, RRF 78% trong khi BM25 một mình 100%.

![Mô phỏng. Tỉ lệ tìm đúng báo cáo trong 5 báo cáo đầu khi câu hỏi đổi chữ. Có báo cáo khác dùng đúng chữ câu hỏi: BM25 0%, vector 14%, RRF 0%. Đối chứng không báo cáo nào dùng chữ ấy: BM25 3%, vector 66%, RRF 20%.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/824a14bd-0b44-49a8-9a25-11e9b2a5625b.png)

*Hình 34.1. Tìm đúng báo cáo trong 5 báo cáo đầu khi câu hỏi đổi chữ. Mô phỏng trên 120 báo cáo giả.*

Con số 20% ấy không phải hằng số. Trên đúng các câu đổi chữ ở kho đối chứng, hạ $k$ xuống 1 thì RRF lên 49%, giữ $k=60$ mà chỉ gộp 10 đoạn đầu mỗi danh sách thì được 46%. Minh quét cả lưới, tức chạy lại với từng cặp $k$ từ 1 tới 100 và độ sâu từ 10 tới 200: không cặp nào vượt một mình vector. Lượt quét như thế trên câu hỏi tên miền thì không nói được gì, vì ở đó BM25 đã đúng hết hoặc sai hết. Kết luận của tôi hẹp: trên kho này, ở các cấu hình đã chạy, gộp không hơn được bên giỏi hơn.

“Thế sao ai cũng làm lai?” Minh hỏi.

“Vì lúc chạy thật cậu không biết trước câu nào thuộc loại nào,” tôi nói. Lai là bảo hiểm, và bảo hiểm có giá. Ở đây ta biết một thứ rẻ hơn: câu hỏi có chứa định danh hay không. Có tên miền, hash, mã phiếu thì lọc theo trường trước. Đó là thiết kế tôi muốn đo tiếp, chưa phải điều đã đo.

## Đọc lại mười tờ đầu

Bước thường gặp tiếp theo là **xếp hạng lại** (rerank): bộ tìm nhanh lấy ra vài chục ứng viên, một mô hình đắt hơn đọc câu hỏi *cùng với* từng ứng viên rồi xếp lại. Nogueira và Cho dùng BERT kiểu đó, gọi là cross-encoder. ColBERT đi giữa, giữ vector cho từng từ và so chúng lúc hỏi.

Trên máy không có cross-encoder. Minh lấy mô hình ngôn ngữ chạy tại chỗ, qwen3 cỡ 8 tỉ tham số, đưa nó mười tờ đầu theo vector, mỗi tờ một đoạn, xáo thứ tự, và bảo chọn một. Đây là một thế thân, không phải cross-encoder, và chỉ chạy một lượt trên một kho.

| 120 câu hỏi đổi chữ | Tờ đúng nằm trong 10 ứng viên | Vector đứng đầu đúng | Mô hình chọn đúng |
|---|---:|---:|---:|
| Kho trộn | 45 | 0 | 0 |
| Kho đối chứng | 94 | 38 | 64 |

Ở kho đối chứng, đọc kỹ hơn đáng tiền: từ 38 lên 64, với trần là 94 vì tờ không nằm trong mười ứng viên thì không ai cứu được. Ở kho trộn, tờ đúng có mặt 45 lần mà mô hình không chọn đúng lần nào. Trong 45 lần đó, 42 lần nó chọn một tờ dùng đúng chữ câu hỏi nhưng chỉ khớp hai trong ba vế. 

“Mô hình ngôn ngữ cũng bám chữ,” Minh nói.

“Mô hình thuê ngoài chắc đọc giỏi hơn,” Huy nói.

“Chắc,” tôi nói. “Chưa đo.”

Kết quả này của mô hình này, cỡ này, với lời nhắc này. Tôi cũng không suy sang cross-encoder đã huấn luyện cho việc xếp hạng.

## Ba mươi bảy nghìn vector

Nam hỏi giá. “Mỗi câu hỏi nhân với mọi vector à?”

Ở cỡ này quét hết vẫn được. 5.000 tờ cắt ba câu, bỏ đoạn trùng, còn 37.280 đoạn; mỗi vector 384 số 4 byte, cả bảng chừng 57 MB. Khi lớn hơn, người ta dùng **cơ sở dữ liệu vector**: kho lưu vector cùng trường kèm theo, có chỉ mục tìm láng giềng *gần đúng*. Chỉ mục phổ biến, **HNSW**, là đồ thị nhiều tầng: tầng trên thưa, nhảy xa; xuống dần thì dày, đi gần; mỗi bước chuyển sang nút gần câu hỏi hơn. Một họ khác, IVF, chia vector thành ngăn và chỉ mở vài ngăn gần nhất.

HNSW có hai núm chính: $M$, mỗi nút nối bao nhiêu cạnh, và $ef$, lúc tìm giữ bao nhiêu ứng viên. Thước đo là **tỉ lệ tìm lại** (recall): trong 10 láng giềng *thật*, tính bằng quét toàn bộ, chỉ mục trả ra được bao nhiêu phần.

| $ef$ lúc tìm | $M=8$ | $M=16$ |
|---|---:|---:|
| 10 | 53% | 76% |
| 50 | 72% | 91% |
| 400 | 85% | 98% |

“Gần đúng nghĩa là có lúc đoạn cần tìm không hề tới tay mô hình,” Huy nói.

“Và không ai báo cho anh,” tôi nói. Với câu hỏi về S2, thứ đáng sợ là đúng tờ duy nhất nêu tên ấy rơi vào phần sót. Tên miền phải đi đường khớp chính xác, không đi đường gần đúng.

Phương hỏi chuyện khác: có báo cáo chỉ được một nhóm đọc, và câu hỏi về ngày 22/4 chỉ được dùng thứ đã tới tay ta lúc đó. Cách làm vội là tìm 10 đoạn rồi bỏ đoạn không được phép, gọi là **lọc sau**. Minh cho ngẫu nhiên một phần đoạn được phép.

| Phần kho người hỏi được đọc | Lọc sau: còn lại trong 10 | Lọc trong lúc tìm: tỉ lệ tìm lại |
|---|---:|---:|
| 50% | 4,9 | 94% |
| 10% | 0,9 | gần 100% |
| 1% | 0,1 | gần 100% |

($M=16$, $ef=50$; câu hỏi là trộn tên miền và hành vi, trên văn bản dựng theo khuôn.) Người chỉ được đọc 1% kho gần như luôn nhận trang trắng, dù đoạn hợp lệ có đó. Tài liệu pgvector bản 0.8.7 cũng cảnh báo bộ lọc áp sau bước quét chỉ mục gần đúng có thể trả ít dòng hơn yêu cầu, và cho bật chế độ quét tiếp tới khi đủ, có trần số dòng được duyệt; tài liệu bản mới hơn ghi từ 1.0 chế độ ấy bật sẵn cho HNSW. Bảng trên là lọc sau của thư viện hnswlib ở $ef=50$, **không** quét tiếp; đừng đọc nó là hành vi của một cơ sở dữ liệu cụ thể. Khi phần được phép quá nhỏ, quét thẳng riêng phần ấy vừa rẻ vừa chính xác. Tệ hơn trang trắng là lọc *sau khi* mô hình đã đọc. Quyền và mốc thời gian phải nằm trong truy vấn. Tôi không để chúng trong lời nhắc.

## Câu trả lời phải có chỗ để chỉ

Tìm xong mới tới viết. Nam đã dựng sẵn một khung gõ câu hỏi nối vào qwen3 trên máy của nhóm, để ai cũng thử được. Minh yêu cầu qwen3 trả lời bằng **đầu ra có cấu trúc**: một đối tượng JSON theo lược đồ cho trước gồm `status` (`found` hoặc `not_found`), `date`, `passage_id`, `quote`. Công cụ chạy mô hình tại chỗ ràng câu trả lời theo lược đồ, và chính tài liệu của nó vẫn khuyên kiểm lại.

Một trăm hai mươi câu hỏi tên miền, bốn mươi mỗi loại, chạy một lượt trên một kho, bốn điều kiện: không đưa đoạn nào; đưa 5 đoạn từ tìm kiếm lai; đưa cả tờ đúng (coi như truy xuất hoàn hảo); và đưa cả tờ đúng nhưng lược đồ **bắt buộc** có ngày, bỏ `not_found`. Bốn điều kiện dùng cùng một chỉ dẫn về thế nào là lần thấy, trừ điều kiện không đoạn nào. “Đúng” là nêu đúng ngày khi có lần thấy, và nói không tìm thấy khi không có.

| Đúng, trên 40 câu mỗi loại | Không đoạn | 5 đoạn | Cả tờ | Cả tờ, bắt buộc có ngày |
|---|---:|---:|---:|---:|
| Có ngày thấy | 0 | 20 | 38 | 40 |
| Chỉ có phủ định | 40 | 22 | 29 | 0 |
| Không có lần thấy | 40 | 23 | 37 | 0 |

Không được đưa gì thì mô hình nói không tìm thấy ở cả 120 câu. Nó không bịa, và cũng không giúp được gì.

Cột 5 đoạn phải đọc cùng truy xuất: ở mỗi loại, đoạn chứa cả câu về việc thấy lẫn tên miền chỉ tới tay nó trong 20 câu, đúng những tờ nhắc lại tên. Với loại có ngày, 20 câu ấy đúng hết. Trong 20 câu thiếu đoạn, nó bỏ 13 lần và vẫn đưa một ngày sai 7 lần.

Cột cả tờ là truy xuất hoàn hảo mà vẫn sai. Ở loại phủ định, 11 lần nó đọc một câu “did not see …” rồi báo ngày trong câu ấy là ngày thấy.

Cột cuối là thứ Huy đọc hai lần: cả 80 câu không có đáp án đều nhận được một ngày. Nhưng cột ấy đổi hai thứ một lúc, lời nhắc (bỏ lối thoát, bảo “nêu ngày ấy”) và lược đồ (bỏ `not_found`). Linh bắt chạy tách.

| Trên 80 câu không có đáp án | Số câu nhận một ngày |
|---|---:|
| Lời nhắc và lược đồ đều còn lối thoát (cột “Cả tờ”) | 14 |
| Chỉ lời nhắc ép, lược đồ còn `not_found` | 51 |
| Chỉ lược đồ bắt buộc ngày, lời nhắc còn lối thoát | 61 |
| Cả hai | 80 |

Mỗi thay đổi một mình đã đủ đẩy số câu nhận ngày từ 14 lên quá nửa; cả hai cùng lúc mới ra 80. Khi chỉ đổi lược đồ, không còn ô `status`, nên ở 18 câu mô hình từ chối đúng bằng cách viết `not_found` vào ô ngày; 1 câu JSON hỏng, 61 câu còn lại nhận một ngày. JSON vẫn đúng lược đồ ở những câu đọc được. Cái lược đồ bảo đảm là hình dạng.

“Mỗi câu trả lời có trích dẫn mà,” Minh nói. “Mình kiểm trích dẫn.”

Minh viết năm phép kiểm bằng mã, không dùng mô hình: số đoạn được trích có thật; câu trích nằm nguyên văn trong đoạn; ngày trả lời nằm trong câu trích; đoạn chứa tên miền được hỏi; câu trích không có chữ phủ định.

| Câu trả lời sai bị chặn, theo thứ tự kiểm | 5 đoạn | Cả tờ | Bắt buộc có ngày |
|---|---:|---:|---:|
| Đoạn được trích có thật | 0 | 0 | 0 |
| Câu trích nguyên văn | 0 | 0 | 0 |
| Ngày nằm trong câu trích | 0 | 2 | 16 |
| Đoạn chứa tên miền | 11 | 0 | 0 |
| Câu trích không có chữ phủ định | 12 | 11 | 40 |
| **Lọt qua cả năm** | **19** | **1** | **24** |
| Tổng câu sai có đưa ra ngày | 42 | 14 | 80 |

Không câu nào bị chặn oan. Nhưng hai phép kiểm mà người ta hay nghĩ tới trước, đoạn có thật và câu trích nguyên văn, không bắt được câu nào: mô hình trích rất chuẩn những câu không chứng minh được điều nó nói. Phép chặn phủ định hiệu quả vì người viết nó biết kho sinh dùng những chữ phủ định nào; văn thật không tử tế thế. Thứ lọt nhiều nhất là một ngày có thật, trong một câu trích có thật, nói về chuyện khác.

Tôi vẫn biến nó thành điều kiện loại, vì đó là tiêu chí nghiệm thu tối thiểu: câu trả lời không trỏ được tới một đoạn có thật chứa định danh được hỏi, kèm câu trích nguyên văn có chứa ngày, thì không được hiện như đã tìm thấy. Qua được điều kiện ấy chưa phải là bằng chứng rằng nó đúng.

## Đánh giá một câu trả lời

“Đúng hay sai” cả câu thì thô. Cách người ta làm là tách câu trả lời thành **mệnh đề nhỏ nhất**. “Orrin CERT thấy X phân giải ngày 18/3” gồm ba: có lần thấy, ngày 18/3, người thấy là Orrin CERT. Nếu nguồn chứng minh được hai, độ chính xác là $2/3$. FActScore làm đúng việc tách ấy cho văn bản dài. Với trích dẫn có hai câu hỏi ngược chiều: mệnh đề nào cũng có trích dẫn làm căn cứ chưa, và trích dẫn nào cũng chứng minh được đúng mệnh đề nó gắn vào chưa. Khi người chấm bốn công cụ tìm kiếm sinh câu trả lời, trung bình chỉ khoảng một nửa số câu được trích dẫn chứng minh trọn, và ba phần tư số trích dẫn có căn cứ cho câu nó gắn vào. Bộ đo ALCE thấy điều tương tự trên một tập của họ ngay cả với mô hình tốt nhất.

Người chấm thì đắt. RAGAS và các bộ tương tự dùng chính mô hình ngôn ngữ để chấm: câu trả lời có bám đoạn không, đoạn có liên quan không, không cần đáp án mẫu. Công trình về mô hình làm giám khảo thấy nó đồng ý với người ở mức cao, đồng thời ghi các thiên lệch theo vị trí và độ dài. Đó là chấm hội thoại mở, không phải chấm chứng cứ. Linh bảo cứ đo giám khảo trước khi tin nó: 160 cặp đoạn và mệnh đề, bốn loại mỗi loại 40, cũng một lượt.

| Mệnh đề đưa cho giám khảo | Đáp án đúng | qwen3 nói “có căn cứ” |
|---|---|---:|
| Ngày thấy, kèm đúng câu thấy | có căn cứ | 40/40 |
| Ngày công bố bị gọi là ngày thấy | không | 40/40 |
| Câu gốc nói *không* thấy | không | 0/40 |
| Đoạn nói về tên miền khác | không | 0/40 |

“Phủ định nó bắt hết,” Minh nói, hơi ngạc nhiên, vì cùng mô hình ấy lúc trả lời đã trượt chính kiểu này. Còn ngày công bố bị gọi là ngày thấy thì nó gật cả 40 lần. Linh gộp bảng: đúng 120 trên 160. Bỏ loại thứ hai ra khỏi bộ thử, giám khảo này được điểm tuyệt đối.

Cô đặt bút xuống. “Một con số ‘độ bám đoạn 0,9’ mà không nói giám khảo nào, đo trên loại lỗi nào, thì tôi không đọc.”

## Khi câu hỏi cần cả đống tờ

Huy hỏi thêm: “Có bao nhiêu bên *tự* thấy tên ấy, còn bao nhiêu chỉ chép?” Không đoạn nào chứa câu trả lời. Lấy 5 đoạn đầu thì mười bản chép chiếm hết chỗ.

**GraphRAG** làm việc trước khi ai hỏi: mô hình ngôn ngữ rút thực thể và quan hệ từ từng đoạn thành đồ thị, thuật toán Leiden chia đồ thị thành cụm, mỗi cụm được viết sẵn một bản tóm tắt; khi hỏi, từng tóm tắt trả lời một phần rồi gộp lại. Bài của họ nhắm câu hỏi bao quát cả kho, báo trả lời đầy đủ và đa dạng hơn RAG thường trên hai kho chừng một triệu token, chấm chủ yếu bằng mô hình; không đo tỉ lệ bịa.

Câu của Huy về S2 hẹp hơn thế, chỉ cần lần theo các cạnh. Trên đồ thị hai thẻ bịa hôm qua: X **thấy** tên miền; Y **chép** X. Đi ngược cạnh chép từ mọi bên nói về tên đó, chỉ còn X là nguồn gốc: hai tờ, một nguồn. Cái giá nằm ở khâu rút cạnh. Giả sử mỗi cạnh rút đúng với xác suất 0,9, độc lập: đường hai cạnh đúng cả hai là $0{,}9^2=0{,}81$, đường bốn cạnh chỉ $0{,}66$. Một cạnh “chép” bị sót biến một bản chép thành nhân chứng độc lập, đúng con số 0,99999 hôm qua. Cạnh nào cũng phải mang câu gốc sinh ra nó. Chúng tôi chưa dựng đồ thị từ kho giả, nên tôi không hứa gì về GraphRAG.

## Cái gì được đưa lên màn hình

“Tối nay tôi trực,” Huy nói. “Một tên miền lạ hiện lên. Tôi có được gõ nó vào khung của anh Nam không, hay không?”

“Được, khi thư mục của Phương đã nạp, và chỉ để tìm câu gốc,” tôi nói. “Không phải để nhận kết luận.” Phần tra cứu của AEGIS sau khung ấy sẽ rút định danh thành trường lúc nạp và lọc quyền, lọc mốc thời gian ngay trong lúc tìm. Tìm bằng mẩu nhỏ, đọc bằng tờ cha. Câu hỏi có định danh đi đường khớp trường; câu tả hành vi đi BM25 và vector, hai danh sách để riêng cho người đọc thấy đoạn nào do đâu ra. Câu trả lời nào cũng kèm câu gốc cạnh ngày, qua được điều kiện loại, và được phép nói không tìm thấy. Giám khảo mô hình chưa được loại hay duyệt gì. Đó là thiết kế; con số của hôm nay ở lại trong kho giả.

“Thế S2 thì ra gì?”

“Trong kho giả thì không ra gì, vì Minh cố ý không cho tên ấy vào,” Phương nói. “Thư mục của tôi chưa được nạp. Cái tôi biết là chưa ai gửi cho ta tờ nào nêu nó. Đừng nghe thành tên ấy sạch.”

Nam vẫn để khung mở. Anh dán thử dòng cấp token của `tok-4471`, dòng có địa chỉ ra ngoài của văn phòng, rồi dừng trước phím Enter. “Đêm nay nó chạy trên máy này,” anh nói. “Nhưng lúc nãy Huy bảo mô hình thuê ngoài chắc đọc giỏi hơn. Đổi một dòng cấu hình là chữ này đi ra khỏi công ty. Còn nếu giữ tại chỗ, thì một tờ do người ngoài viết vẫn nằm chung một lời nhắc với dữ liệu của ta, và mô hình không biết dòng nào là của ai.”

Tuấn, người ký chấp nhận rủi ro, đã đứng sau lưng Nam từ lúc nào. “Ai được bấm?” anh Tuấn hỏi. “Và bấm thì gửi đi đâu, anh ghi ở chỗ nào cho tôi ký?”

Tôi chưa có chỗ nào để chỉ. Cả buổi sáng chúng tôi đòi mô hình chỉ ra câu gốc cho từng điều nó nói, còn câu của Tuấn thì chưa có một dòng nào trả lời.

“Huy,” tôi nói, “nạp xong thư mục vẫn chưa đủ. Chưa mở, cho tới khi câu anh Tuấn hỏi có chỗ để ký.”

Huy nhìn cái khung thêm một lúc rồi nhún vai, kéo ghế sang cạnh Phương để tìm bằng mắt. Nam xóa dòng token khỏi ô nhập. Con trỏ vẫn nhấp trong ô trống.
