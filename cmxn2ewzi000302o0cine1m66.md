---
title: "Chương 11: Hai chiếc đồng hồ"
datePublished: 2026-12-14T09:23:24.383Z
cuid: cmxn2ewzi000302o0cine1m66
slug: ai-for-cybersecurity-son-45ch-v4-ch011
tags: ai, machine-learning, cybersecurity

---

Sáng thứ Sáu, 8/5, Minh đặt hai bản in lên bàn họp trước khi tôi kịp tháo áo khoác. Bản thứ nhất có một con số khá đẹp. Bản thứ hai thấp hơn.

“Em chọn bản nào để bắt đầu baseline?” cậu hỏi.

Tôi nhìn hai tiêu đề: `random_split` 0,6625 và `temporal_entity_split` (thời gian, entity mới) 0,604167. Minh lấy hai con số từ một lab tổng hợp cục bộ tôi dựng cho buổi review AEGIS V0, không phải từ baseline trên bảng SOC; bên dưới cậu ghép thêm vài dòng fixture minh họa. Một tài khoản, `acct-17`, và một chiến dịch giả lập, `campaign-4`, nằm ở cả hai phía của bản thứ nhất. Một nhãn chỉ xuất hiện sau thời điểm dự đoán trong bản thứ hai. Ở mép giấy, Phương đã khoanh mốc đổi `label_version`; Huy ghi thêm một chữ: `queue`.

Phương ngồi ở đầu bàn, laptop mở hộp thư. Tối qua cô đã nhắc lại ba nơi, mỗi nơi một việc: chủ tác vụ report-rerun (lần chạy 22/4 có phiếu không), dịch vụ báo cáo (metadata của lần export 2,1 MB) và đội gateway (hai câu gửi hôm 4/5 về mốc 09:02:00 và phiên bản parser). “Chưa ai trả lời,” cô nói, rồi gập màn hình xuống một nửa.

“Trước khi chọn,” tôi nói với Minh, “điểm này đang trả lời câu hỏi nào?”

Minh ngập ngừng. Cậu vẫn giữ thói quen của những buổi chạy thử đầu tiên: có một con số thì dễ thảo luận hơn không có con số nào. Nhưng điểm số không tự nói nó đang đo khả năng dự đoán tương lai của những entity đã biết, khả năng đi tới entity chưa thấy, hay chỉ khả năng nhận ra những dấu vết đã có mặt ở cả hai phía.

Nam xoay laptop về phía chúng tôi. “Hôm qua mình đã tách `created_at` khỏi `available_at`. Hôm nay đặt cả bộ cạnh nhau: cùng một dòng có ít nhất bốn mốc thời gian,” anh nói. “`event_time`: việc xảy ra lúc nào. `created_at`: bản ghi được tạo lúc nào. `available_at`: pipeline có thể cung cấp nó lúc nào. Còn `label_available_at` là `available_at` của riêng nhãn: khi nào pipeline dùng được nhãn ấy.”

Anh viết lên bảng:

```text
event_time          14:12
prediction_cutoff   14:15
created_at          14:17
available_at        14:18
label_available_at  14:41
```

“Nếu dự đoán tại 14:15,” Nam nói, “event này đã xảy ra, nhưng nhãn 14:41 chưa tồn tại trong thế giới thông tin của mô hình. Nó là ‘chưa xác định tại cutoff’, hoặc bị loại theo một quy tắc đã công bố. Nó không tự biến thành negative.”

Hôm qua cả nhóm đã tách “chưa xác định”, `unreviewed` và `conflicted` khỏi `negative`, đã ghi vào checklist một khoảng đệm (gap), gọi tắt là embargo, bằng horizon của nhãn, và đã thấy `closed_at` có thể là một cửa sau đi ngược thời gian. Bảng của Nam hôm nay không dạy lại những điều ấy. Nó hỏi một câu hẹp hơn: khi chia train và test theo thời gian, ta đặt dao cắt lên chiếc đồng hồ nào.

## Ba sự kiện ngày 22/4 trên hai trục

Huy là người kéo câu hỏi về vụ cũ. “Mình đã bị chiếc đồng hồ thứ hai cắn một lần rồi,” anh nói, và viết ba dòng dưới bảng của Nam.

| Sự kiện | `event_time` | Trễ ingest | `ingest_time` |
|---|---|---:|---|
| S1: svc-report đăng nhập từ WS-0417 | 09:00:00 | 4 s | 09:00:04 |
| S2: truy vấn DNS tên miền lạ | 09:01:00 | 120 s | 09:03:00 |
| S3: export API bằng tok-4471 | 09:02:00 | 5 s | 09:02:05 |

Ba con số trễ là thứ chúng tôi đã đo từ cuối tháng 4: S2 trễ vì hàng đợi forwarder, đồng hồ resolver đúng trong khoảng một giây. Hồi ấy câu hỏi là rule tương quan có bắt được chuỗi hay không. Hôm nay Huy hỏi khác: nếu ai đó dựng một tập đánh giá từ dữ liệu ngày 22/4, ba sự kiện sẽ rơi vào phía nào.

Tôi bảo Minh đoán trước khi tính. Cậu nhìn bảng một lúc. “Theo `event_time` thứ tự là S1, S2, S3. Theo `ingest_time` thì S3 lên trước S2.”

“Giờ đặt dao cắt lúc 09:02:30,” tôi nói. Mốc ấy tôi chọn để minh họa, không phải mốc của hệ thống nào.

```text
             09:00               09:01               09:02               09:03
event_time   S1                  S2                  S3        |
ingest_time   S1                                      S3       |         S2
                                                               ^ mốc cắt 09:02:30
```

(Vẽ theo tỷ lệ, mỗi ký tự khoảng 3 giây.)

Minh đếm. Theo `event_time`, cả ba sự kiện đều trước 09:02:30, nên cả chuỗi nằm trọn một phía. Theo `ingest_time`, S1 (09:00:04) và S3 (09:02:05) nằm trước dao, còn S2 (09:03:00) rơi sang phía sau. Một bản chụp dữ liệu lấy “mọi thứ đã ingest trước 09:02:30” sẽ có lần đăng nhập và lần export, nhưng không có truy vấn DNS nằm giữa hai việc đó.

“Vậy cắt theo ingest là sai?” Minh hỏi.

“Cắt theo ingest là đúng nếu câu hỏi là ‘lúc 09:02:30 hệ thống đã thấy gì’,” tôi đáp. “Đó chính là `available_at`. Nó sai khi cậu dùng nó để xếp thứ tự hành vi. Một feature ‘có DNS lạ trong 90 giây trước export’ tính theo ingest sẽ trả 0 cho S3, vì S2 chưa tới. Tính theo event thì trả 1, nhưng chỉ được phép dùng khi S2 đã khả dụng.”

Phương mở lại hộp thư, nhìn rồi lắc đầu. Không có gì đổi về vụ ngày 22: giả thuyết việc hợp lệ chạy qua tác vụ đặt sẵn vẫn mạnh hơn, khả năng một máy bên trong bị chiếm vẫn chưa bị loại, và bảng này không thêm bằng chứng cho bên nào. Nó chỉ thêm một điều kiện: mọi bản dựng lại dòng thời gian của vụ, kể cả tập đánh giá sau này, phải ghi rõ trục đã dùng. Nam ghi điều đó vào sổ vụ.

## Dao cắt đặt trên trục nào

Temporal split đặt dữ liệu huấn luyện trước dữ liệu đánh giá theo một trục thời gian đã định nghĩa. Viết tối giản:

$$
T_{train} = \{i: t_i < c_{train}\},\qquad
T_{test} = \{i: t_i \ge c_{test}\},
$$

trong đó $t_i$ là thời điểm được chọn cho hàng $i$, còn $c_{train} \le c_{test}$ là hai mốc cắt; đoạn giữa là khoảng đệm (embargo). Với horizon của nhãn là $h$, ví dụ hôm qua có $h = 7$ ngày, $c_{train}$ là đầu ngày 1/5 và $c_{test}$ là đầu ngày 8/5, nên $c_{test} - c_{train} = h$. Nhãn vẫn có thể về trễ hơn horizon, vì vậy mỗi hàng train còn phải qua điều kiện `label_available_at` $\le c_{test}$.

`TimeSeriesSplit` của scikit-learn chia theo thứ tự và có tham số `gap`, là số mẫu bị bỏ ở cuối mỗi tập train, không phải một khoảng thời gian. Với 100 hàng mỗi ngày, `gap=700` ứng với 7 ngày; nếu lưu lượng tụt còn 40 hàng mỗi ngày, cùng con số ấy thành 17,5 ngày. Muốn đệm đúng theo horizon thì cắt bằng mốc thời gian. Tài liệu ấy cũng không tự kiểm entity overlap, thời điểm nhãn khả dụng hay leakage của tiền xử lý.

Điều bảng S1–S3 vừa cho thấy là $t_i$ không mặc nhiên là `event_time`. Có ít nhất ba lựa chọn, mỗi lựa chọn là một estimand khác, tức đại lượng mà phép đánh giá định đo: trên quần thể nào, với thông tin có tại thời điểm nào.

| Trục $t_i$ | Câu hỏi đánh giá | Rủi ro nếu chọn nhầm |
|---|---|---|
| `event_time` | mô hình đoán đúng hành vi xảy ra sau mốc không? | feature được tính bằng bản ghi chưa đến tại mốc |
| `available_at` | với những gì hệ thống đã thấy, mô hình làm được gì? | xé chuỗi hành vi như S2 và S3 |
| `label_available_at` | học từ nhãn đã biết tại mốc, mô hình làm được gì trên các nhãn về sau? | test lệch theo độ trễ nhãn: event cũ có nhãn chậm trộn vào, event mới chưa có nhãn thì vắng |

Vì vậy mỗi field cần một dòng trong sổ:

| Trường | Câu hỏi point-in-time | Nếu chưa trả lời được |
|---|---|---|
| `event_time` | sự kiện thuộc cửa sổ nào? | giữ độ bất định thời gian |
| `available_at` | feature có thể được phục vụ lúc nào? | không dùng như đã biết |
| `label_available_at` | nhãn đã tồn tại tại cutoff chưa? | “chưa xác định tại cutoff” hoặc loại theo protocol |
| transform version | phép biến đổi fit trên tập nào? | fit lại trong train fold |

Hướng dẫn của scikit-learn khuyên chia train/test trước mọi bước tiền xử lý và không gọi `fit` trên dữ liệu test. Kaufman và cộng sự định nghĩa leakage là việc đưa vào mô hình thông tin về mục tiêu mà lẽ ra không được phép có khi khai phá; chỉ ghi chữ “temporal” lên bảng chưa trả lời được điều ấy. Với dữ liệu an ninh, chúng tôi truy luồng thông tin tới từng field và từng bước pipeline.

Linh gõ bút lên ô `label_available_at`. “Nhãn trong ví dụ của Nam đến sau event 29 phút. Nếu một aggregate ‘số lần bị đóng case trong 24 giờ tới’ được tính cho dòng 14:12, nó là hậu nghiệm, dù tên feature nghe rất bình thường.”

## Entity split hỏi một câu khác

Linh cầm bản in lên. “`acct-17` ở cả train và test. `campaign-4` cũng vậy, nếu khóa campaign của fixture đúng. Random split đang đo gì? Tổng quát hóa cho entity đã thấy, hay khả năng nhớ một mã?”

Entity/group split đặt các hàng cùng một group vào cùng một phía. Group có thể là account, device, host, tenant, campaign, case lineage hoặc duplicate family; chọn khóa nào phụ thuộc estimand và đơn vị phụ thuộc. Muốn biết mô hình đi tới entity chưa từng thấy, test phải chứa group không có trong train. Muốn biết mô hình phục vụ entity đã biết ở thời gian sau, entity overlap là một phần của estimand, miễn là nói rõ.

Ví dụ nhỏ do nhóm tự đặt:

| Hàng | event time | entity | campaign | nhãn có tại cutoff | vai trò |
|---|---:|---|---|---:|---|
| a | 1 | E1 | K1 | có | ứng viên train |
| b | 2 | E1 | K1 | có | không đưa vào test entity mới |
| c | 3 | E2 | K2 | có | ứng viên test |
| d | 4 | E3 | K1 | có | campaign chồng lấn, báo riêng |

Nếu random shuffle đưa a vào train và b vào test, mô hình có thể học tín hiệu gắn với E1 hoặc K1. Nếu split theo entity đưa E1 trọn vào train và E2 trọn vào test, câu hỏi đã thành tổng quát hóa sang entity mới. Nếu K1 vẫn nằm hai phía, câu hỏi vẫn chưa phải campaign mới.

Tài liệu scikit-learn nói rõ cách nhóm mẫu là chuyện của miền dữ liệu: khi nhiều mẫu cùng một bệnh nhân, mã bệnh nhân là group, và fold kiểm phải gồm group không có mặt trong fold huấn luyện. Với AEGIS, pipeline phải báo số group mỗi phía, overlap của entity, campaign và case lineage, chữ ký trùng lặp, nhóm `unknown_entity` và mapping version.

Phương thêm một câu, giọng chậm: “Và đừng gom S1 với tok-4471 thành một entity chỉ vì chúng cách nhau hai phút. Gateway không ghi cổng nguồn, không có session nối chúng. Mapping chưa chắc thì giữ trạng thái chưa chắc.”

“Và điểm đo ở chỗ này chưa chắc đúng ở chỗ khác,” Linh nói. Cô dẫn Sommer và Paxson: traffic mạng biến thiên mạnh ngay trong cùng một mạng, và kết luận rút từ một môi trường nhỏ không khái quát được sang quy mô lớn hơn. Cùng một accuracy trên hai cohort khác nhau không nhất thiết là cùng một năng lực.

## Một thí nghiệm nhỏ, và phép so sánh bị trộn

Để bảng trắng không biến thành benchmark, tôi mở lại lab đã cho hai con số trên bản in, chạy trên dữ liệu hoàn toàn tổng hợp: seed `20261212`, 60 entity, mỗi entity 20 event, tổng 1.200 dòng. Mô hình logistic tự cài gồm intercept, một feature `x` và one-hot entity. Nhãn được sinh bằng Bernoulli với propensity theo entity, và từ `t >= 12` logit được cộng thêm 0,75 để tạo drift nhân tạo. Mô hình chấm một hàng của entity $e$ bằng

$$
\hat{p} = \sigma(w_0 + w_1 x + w_e), \qquad \sigma(z) = \frac{1}{1 + e^{-z}}.
$$

Entity không có trong train giữ $w_e = 0$ từ lúc khởi tạo: với nó, mô hình chỉ còn $w_0$ và $x$. Huấn luyện bằng SGD 80 epoch, learning rate 0,04; hàng được gọi positive khi $\hat{p} \ge 0{,}5$. Nhãn được rút Bernoulli với xác suất

$$
p = \sigma(-0{,}15 + \alpha_e + 0{,}8x + 0{,}75 \cdot 1[t \ge 12] + \varepsilon),
$$

trong đó $\alpha_e$ rút đều trên $[-1{,}8;\ 1{,}8]$ một lần cho mỗi entity, còn $x$ trên $[-1; 1]$ và $\varepsilon$ trên $[-0{,}35;\ 0{,}35]$ rút cho từng hàng.

| Cách chia | Accuracy | Số train | Số test | Entity test đã thấy trong train |
|---|---:|---:|---:|---:|
| random | 0,6625 | 960 | 240 | 60 |
| temporal + entity mới | 0,604167 | 576 | 96 | 0 |

Chênh lệch là 0,058333, khoảng 5,8 điểm phần trăm.

Minh định viết “entity overlap làm điểm tăng 5,8 điểm”. Linh chặn lại. Hai dòng khác nhau cùng lúc ở nhiều thứ: số mẫu train, 12 entity được chọn để test, giai đoạn trước hay sau drift, và việc entity test đã được thấy hay chưa. Một hiệu số không tách được bốn thứ ấy. Test nhánh thứ hai chỉ có 96 dòng với 41,7% positive: bộ đoán luôn trả negative đã đạt 58,3%, nên 60,4% gần như không hơn gì.

Chúng tôi chạy thêm hai phép kiểm: lặp random split với 20 lần xáo, và bỏ one-hot entity.

| Accuracy | Có one-hot entity | Không one-hot |
|---|---:|---:|
| random, trung bình 20 lần xáo | 0,682 | 0,585 |
| random, thấp nhất – cao nhất | 0,638 – 0,729 | 0,525 – 0,650 |
| temporal + entity chưa thấy | 0,604 | 0,625 |

Trên random split, có one-hot cao hơn không one-hot khoảng 10 điểm phần trăm: ở fixture này, khi entity lặp lại giữa train và test, mô hình tận dụng được identity. Trên entity chưa thấy, trọng số one-hot của chúng bằng 0 nên lợi thế ấy biến mất. Phép bỏ feature nói được về cơ chế đã lập trình; con số 5,8 ban đầu thì không.

Lab không đo prevalence thật hay workload, và hai lớp của fixture cân hơn nhiều so với bảng 2% dương hôm qua; nó chỉ cho thấy chương trình làm gì trên đúng input này.

## Bốn ô, ba lời đoán

Linh vẫn chưa hài lòng. “Bảng vừa rồi vẫn trộn thời gian với identity. Giữ nguyên một tập train, rồi chấm trên bốn cohort: entity đã thấy hoặc chưa thấy, trước hoặc sau drift.”

Nam viết lại phép chia trong mười phút. Tập train lấy từ entity 0–47 ở `t < 12`; mỗi lần lặp giữ 80%, tức 460 dòng, để train, và 116 dòng còn lại làm cohort “đã thấy, trước drift”. Ba cohort kia cố định: entity 48–59 trước drift (144 dòng), entity 0–47 sau drift (384 dòng), entity 48–59 sau drift (96 dòng). Lặp 20 lần với 20 seed chia khác nhau. Ngoài accuracy, Nam in thêm tỷ lệ positive thật của từng cohort, accuracy của bộ đoán hằng tốt nhất, và điểm dự đoán trung bình.

Trước khi chạy, tôi bảo mỗi người viết một dòng lên bảng.

Minh viết: “Drift ăn phần lớn. Test sau `t = 12` mà.”

Linh viết: “Identity ăn phần lớn. Bỏ one-hot thì khoảng cách đã thấy/chưa thấy biến mất.”

Tôi viết: “Drift sẽ gần như không hiện trên accuracy. Nó hiện ở khoảng cách giữa điểm trung bình và tỷ lệ positive.”

Nam chạy. Kết quả, trung bình 20 lần chia:

| Cohort | Accuracy, có one-hot | Accuracy, không one-hot | Hằng tốt nhất | Positive thật | Điểm TB, có one-hot |
|---|---:|---:|---:|---:|---:|
| đã thấy, trước drift | 0,684 | 0,569 | 0,526 | 0,499 | 0,509 |
| chưa thấy, trước drift | 0,594 | 0,576 | 0,632 | 0,368 | 0,496 |
| đã thấy, sau drift | 0,676 | 0,584 | 0,633 | 0,633 | 0,509 |
| chưa thấy, sau drift | 0,620 | 0,607 | 0,583 | 0,417 | 0,514 |

Lời đoán của Minh bị bác. Giữ nguyên trạng thái entity, đi từ trước sang sau drift chỉ đổi accuracy −0,8 điểm với entity đã thấy và +2,6 điểm với entity chưa thấy. Giữ nguyên giai đoạn, khoảng cách đã thấy/chưa thấy là 9,1 điểm trước drift và 5,7 điểm sau drift.

Lời đoán của Linh đứng được. Không có one-hot, bốn cohort nằm trong khoảng 0,569–0,607, và cohort đã thấy trước drift còn thấp hơn cohort chưa thấy trước drift. Huy chỉ vào cột hằng tốt nhất: “Hàng thứ hai. Có one-hot, mô hình được 0,594, còn đoán luôn negative được 0,632. Ở cohort này, mô hình thua một hằng số.”

Linh nhắc thêm rằng cohort đã thấy, trước drift chỉ có 116 dòng: qua 20 lần chia, accuracy có one-hot của nó chạy từ 0,603 đến 0,776. Con số 9,1 là trung bình, không phải một hằng số của fixture.

Lời đoán của tôi đúng một nửa, và nửa còn lại mới đáng giá. Với entity đã thấy, trước drift, điểm trung bình 0,509 khớp tỷ lệ positive 0,499. Sau drift, điểm trung bình vẫn 0,509 trong khi tỷ lệ positive đã lên 0,633: mô hình thiếu khoảng 0,12, mà accuracy gần như không nhúc nhích. Nhưng Linh chỉ sang hàng thứ hai: entity chưa thấy, trước drift, cũng lệch 0,13 theo chiều ngược lại, 0,496 so với 0,368, mà ở đó không có drift nào. Lệch ở đó đến từ thành phần cohort: 12 entity mới có tỷ lệ positive 0,368, thấp hơn hẳn mức khoảng 0,5 của tập train. Cột điểm trung bình so với positive thật chỉ là calibration-in-the-large; calibration đầy đủ phải xét theo từng khoảng điểm. Khoảng lệch giữa điểm và tỷ lệ là một tín hiệu, nhưng tự nó không phân biệt được thời gian với thành phần cohort. Chỉ khi so cùng một nhóm entity qua hai giai đoạn, như hàng một với hàng ba, nó mới chỉ về thời gian.

Minh xóa dòng của mình, không vội. “Vậy cái làm điểm temporal tụt trong bảng đầu là entity mới, không phải drift.”

“Ở fixture này, với mô hình này, và với đúng 12 entity 48–59,” Linh nói. “Mình chưa lặp phép chọn 12 entity đó. Ở dữ liệu thật thì phải đo lại cả bốn ô.”

## Đừng gọi mọi điểm tụt là drift

Linh viết lên bảng một đẳng thức. Lu và cộng sự định nghĩa concept drift tại thời điểm $t$ là sự thay đổi của phân phối đồng thời, $P_t(X, y) \ne P_{t+1}(X, y)$, và tách nó qua

$$
P_t(X, y) = P_t(X)\,P_t(y \mid X).
$$

Từ đó có ba nguồn: chỉ $P(X)$ đổi, mà các tác giả gọi là virtual drift vì ranh giới quyết định không đổi; chỉ $P(y \mid X)$ đổi, gọi là actual drift vì ranh giới đổi; hoặc cả hai. Trong fixture, `x` được rút đều trên $[-1, 1]$ và propensity của mỗi entity cố định suốt 20 bước, nên $P(X)$ không đổi; khoản +0,75 trên logit từ `t >= 12` chỉ đổi $P(y \mid X)$. Đó là drift loại thứ hai, theo đúng cách chương trình được viết.

“Thế thì phải thấy trên accuracy chứ,” Minh nói.

“Ranh giới thật dịch đi, nhưng mô hình và ngưỡng 0,5 vẫn đứng chỗ cũ,” tôi đáp, rồi bảo Nam tách accuracy của cohort đã thấy thành hai phần: số câu đúng trong các hàng bị gọi positive và trong các hàng bị gọi negative, cùng chia cho tổng số hàng.

| Entity đã thấy | Hàng bị gọi positive | Đúng positive / tổng | Đúng negative / tổng | Accuracy |
|---|---:|---:|---:|---:|
| trước drift | 53,6% | 35,9% | 32,5% | 68,4% |
| sau drift | 53,6% | 42,3% | 25,4% | 67,6% |

Tỷ lệ hàng bị gọi positive gần như không đổi. Nhóm được gọi positive thêm khoảng 6 điểm câu đúng, nhóm bị gọi negative mất khoảng 7 điểm, accuracy chỉ lệch 0,8 (hàng “sau” cộng không khớp 0,1 do làm tròn). Đó là bù trừ ở fixture này, không phải quy luật: với mức dịch hay ngưỡng khác, hai phần có thể không triệt nhau.

Nam bổ sung điều làm cả nhóm im một lúc. Muốn đo $P(y \mid X)$ đổi, cần nhãn. Mà nhãn chỉ có tại `label_available_at`. Một bộ theo dõi drift dựa trên lỗi hay độ lệch hiệu chuẩn phải đợi nhãn của các hàng sau thay đổi, nên chậm ít nhất bằng độ trễ nhãn. Bộ theo dõi chỉ nhìn $P(X)$ tại `available_at` không phải đợi, nhưng không thấy drift chỉ đổi $P(y \mid X)$ như trong lab; phân phối điểm của một mô hình đứng yên cũng chỉ là hàm của $X$. Hai chiếc đồng hồ lại xuất hiện, lần này trong chính việc giám sát.

Linh vẽ bốn nhánh từ chữ *suy giảm*, và lần này mỗi nhánh đi kèm một phép kiểm:

| Nhánh | Điều gì đổi | Phép kiểm để phân biệt |
|---|---|---|
| Hành vi | phân bố hành vi, hoặc quan hệ giữa feature và target | cùng nhóm entity, cùng label policy, hai giai đoạn: xem feature, tỷ lệ positive trên tập tham chiếu, độ lệch điểm và tỷ lệ |
| Policy, phiên bản nhãn | cùng hành vi nhận nghĩa khác khi taxonomy, queue, rule, đường xét duyệt đổi | cố định phiên bản, hoặc gán lại một mẫu theo cả hai phiên bản |
| Cohort, độ phủ | tenant, ca trực, severity, nguồn, tỷ lệ thiếu hay được review | báo mẫu số theo cohort; so trong cùng cohort |
| Gỡ leakage | bỏ `closed_at`, aggregate tương lai, transform fit ngoài train | chấm cùng test, có và không có từng feature bị nghi |

Bốn nhánh có thể cùng xảy ra. Chồng lấn entity hay campaign cũng có thể làm ước lượng gốc cao giả, nên khi tách group, điểm giảm mà không có gì ngoài đời đổi.

Phương chỉ vào hàng thứ hai. Trên fixture, `label_version=v1` sang `v2` trùng lúc queue đổi từ `R7` sang `R7+priority`. “Là manh mối. Chưa phải bằng chứng policy làm điểm tụt.” Cô dặn thêm: không trộn “chưa xác định”, `unreviewed` với `negative` cho đủ mẫu. Hàng thứ ba thì bảng bốn ô đã cho một ví dụ thu nhỏ: thành phần entity đổi, điểm và tỷ lệ lệch nhau dù thời gian chưa đổi. Còn điểm giảm sau khi gỡ leakage nói rằng ước lượng cũ được cấp thông tin tương lai, chưa nói mô hình hỏng thêm hay hành vi đổi.

Huy không thêm nhánh mà thêm một cột vào báo cáo. “Với cùng ngưỡng, số hàng analyst phải đọc, thời gian mỗi hàng và số hàng chưa review có thể đổi. Một metric không nói workload thì chưa nói đủ về ca trực.” Ví dụ 98% accuracy với recall bằng 0 hôm qua vẫn còn trên tường: tài liệu scikit-learn cũng lưu ý accuracy thường có thể cho ước lượng thổi phồng trên dữ liệu mất cân bằng, và đưa ra balanced accuracy, trung bình recall của các lớp. Với AEGIS, prevalence, confusion counts, precision/recall, calibration và workload phải đi cùng mẫu số và cohort.

Linh chốt cách báo cáo: mỗi cách chia ghi riêng phiên bản nhãn, cohort, loại trừ, độ phủ, số hàng “chưa xác định”/`unreviewed`/`conflicted`, calibration, workload và độ bất định. Không ai được chọn cách chia có điểm đẹp nhất rồi gọi nó là sự thật. NIST AI RMF, ở nhóm MEASURE 2, yêu cầu ghi lại tập test, metric và công cụ, đo trong điều kiện giống nơi triển khai, và ghi giới hạn khái quát hoá; vì thế evaluation contract chứa cả metadata, không chỉ metric.

## Quyết định của AEGIS

Minh sửa bản contract. Cột đầu tiên không còn là `score`; nó là `estimand`. Theo sau là:

- trục thời gian của split, lý do chọn trục, prediction cutoff;
- phân công split, khóa group và mapping version;
- nguồn và phiên bản nhãn, `available_at`;
- mẫu số, độ phủ, độ lệch giữa điểm và tỷ lệ theo cohort;
- workload và các trạng thái chưa giải quyết.

“Để em chạy lại sau khi khóa hết,” cậu nói.

“Chưa phải chạy lại,” tôi đáp. “Trước hết phải biết mình sẽ gọi kết quả ấy là gì, và viết ra điều mình đoán. Ba dòng trên bảng được viết trước khi Nam bấm chạy, nên khi một lời đoán sai, không ai kể lại cho khớp được.”

Chúng tôi chốt thiết kế đánh giá chỉ đọc cho AEGIS V0: temporal split theo estimand dự đoán tương lai, với trục thời gian ghi rõ; split theo entity hoặc campaign khi câu hỏi là tổng quát hóa sang group mới; kiểm overlap, trùng lặp và thời điểm khả dụng; phân tầng theo phiên bản nhãn; báo cohort, độ phủ, mẫu số, calibration và workload. Mô hình chưa được promote, chưa có ngưỡng, chưa có hành động cảnh báo. Anh Tuấn vắng mặt, nên bản thiết kế nằm chờ anh đọc như ADR hôm qua.

Minh thu hai bản in. “Vậy lần tới câu hỏi không phải là điểm bao nhiêu?”

“Mà là điểm ấy thuộc về chiếc đồng hồ nào, entity nào, policy nào, và bao nhiêu phần traffic đã thực sự được nhìn thấy.”

Huy quay lại lấy bút, thêm vào contract hai dòng cuối: `analyst_time` và `unreviewed_exposure`. Trước khi ra về, Phương đặt lời nhắc chín giờ sáng thứ Hai để gửi lại câu hỏi cho chủ tác vụ report-rerun nếu cuối tuần vẫn im lặng.

Minh còn đứng lại. “Nếu cùng policy, cùng độ phủ, cùng nhóm entity mà điểm vẫn giảm, mình biết hành vi nào đã đổi không?”

“Chưa,” tôi nói. Cậu ghi câu đó ở mép bảng, ngay dưới ba dòng S1, S2, S3 mà không ai muốn xóa.
