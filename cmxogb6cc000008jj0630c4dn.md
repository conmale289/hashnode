---
title: "Chương 18. Dự báo trước thời điểm xấu đi"
datePublished: 2026-12-15T08:40:10.660Z
cuid: cmxogb6cc000008jj0630c4dn
slug: ch-ng-18-d-b-o-tr-c-th-i-i-m-x-u-i
tags: artificial-intelligence, machine-learning, healthcare

---

## Một lời cảnh báo đến quá muộn

Sáng hôm sau buổi signal-quality gate, Minh xuất hiện trước giờ họp với vẻ mặt của người vừa tìm thấy một mảnh ghép cuối cùng. Cậu mở laptop, kéo một đường score màu cam lên màn hình. Đường ấy nhô lên trước một vạch đỏ mà script gọi là “onset của xấu đi”.

“AUROC khoảng 0,93,” Minh nói. “Model sequence chạy qua đêm. Nó cảnh báo sớm.”

Tuấn ngồi thẳng lại. “Vậy milestone forecasting đóng được chưa?”

Tôi nhìn đường màu cam, rồi nhìn Lan. Cô không nhìn màn hình.

“Sớm bao lâu?” Lan hỏi.

Minh chớp mắt. “Dạ… trước onset.”

“Ai nhận cảnh báo? Nhận ở phút nào? Có đủ thời gian làm gì không?”

Ba câu hỏi ấy làm đường cam mất vẻ thuyết phục. phần 17 đã dạy chúng tôi rằng một biểu diễn đẹp không tự trở thành sự thật về tín hiệu. Phần này bắt đầu ở chỗ khó hơn: một score đúng là có thể dùng toàn bộ dữ liệu quá khứ, vẫn đạt metric đẹp, nhưng không trả lời được một hợp đồng dự báo cụ thể.

Linh kéo manifest ra. “Có một vấn đề nữa. Một số stream kết thúc trước khi đủ follow-up. Script đang gán chúng là negative.”

Minh im lặng vài giây. “Em viết phần label. Em quét pattern quanh onset rồi gán cửa sổ.”

“Quanh onset là bao xa?” tôi hỏi.

“Tùy episode.”

Tôi cầm bút. Trên bảng trắng, tôi viết một dòng: **trước khi chọn model, phải định nghĩa “trước”**.

## Hợp đồng của một thời điểm

Một dự báo online không phải thuộc tính của một dòng dữ liệu. Nó là thuộc tính của cặp $(episode,t_0)$: episode nào, và tại thời điểm nào hệ thống được phép nói. Từ bài học về index time ở phần 3, availability ở phần 6 và prefix ở phần 16, chúng tôi chuyển các ràng buộc ấy thành một hợp đồng sequence-to-label.

- $t_0$ là index time, thời điểm hệ thống phát score.
- $W$ là observation window, độ dài lịch sử được dùng: $[t_0-W,t_0]$.
- $L$ là buffer hoặc lead-time bảo vệ. Khoảng $(t_0,t_0+L]$ không được dùng làm feature và chưa được tính là horizon.
- $H$ là prediction horizon. Theo quy ước của lab, event thuộc $(t_0+L,t_0+L+H]$ được gán positive nếu reference standard cho phép.

Lead time của một cảnh báo thật không phải khoảng từ lúc score bắt đầu nhích lên. Nó là khoảng từ lúc alarm rule phát cảnh báo, sau threshold, cadence và confirmation đã đăng ký, tới onset của event. Nếu chỉ đánh dấu “đường cam tăng”, chúng ta đang đo một ấn tượng thị giác, không đo khả năng hành động.

Ví dụ trong fixture có $t_0=10$, $W=4$, $L=2$, $H=3$. Cửa sổ quan sát là $[6,10]$, buffer kéo từ sau $10$ tới $12$, còn horizon là $(12,15]$. Vì vậy event ở 10, 11 hoặc 12 không phải positive của horizon này; event ở 13, 14 hoặc 15 thì là positive theo đúng biên đã công bố (Nguồn 185; 186). Đây là kết quả tính trên fixture tổng hợp, không phải ví dụ bệnh nhân (Nguồn 185; 189).

Tôi khoanh hai đầu mút. “Nếu một script khác dùng $[t_0+L,t_0+L+H)$ thì event ở 12 sẽ được tính. Hai script có thể cùng gọi là horizon ba đơn vị nhưng tạo nhãn khác nhau. Biên không phải chi tiết trình bày.”

Prefix-invariance là phép thử tối thiểu: giữ nguyên mọi giá trị đến $t_0$, thay đổi toàn bộ suffix sau $t_0$, output tại $t_0$ không được đổi. Trong lab, hai suffix khác nhau cho cùng prefix feature, chênh lệch 0.0 và cờ prefix_invariant=true (Nguồn 186). Điều đó chỉ xác nhận implementation fixture; nó chưa chứng minh mọi pipeline, filter, normalization hay imputation của ASCLEPIUS không nhìn trộm tương lai.

Linh dừng ở cột maturity: “Em thấy 14 cửa sổ của cùng episode; bốn cửa sổ cuối chưa đủ $L+H$ nhưng đang bị gán negative, và hai cửa sổ trước lọt cả train lẫn test.” Cô chuyển bốn dòng thành *censored/chưa xác định* và đổi kiểm tiếp theo thành maturity audit trước group split. Phát hiện không chứng minh leakage, nhưng đổi thứ tự điều tra: nhãn và đơn vị split không được tự tạo đáp án.

### Khi cửa sổ biết trước đáp án

Các nghi phạm chính của AUROC đẹp là window chạm outcome, index time bị chọn quanh onset, cửa sổ cùng episode lọt vào train và test, normalization fit trên toàn stream, stream thiếu follow-up bị gán negative, lead time tính từ score thay vì alarm, và “xấu đi” chưa có reference standard độc lập.

Mỗi nghi phạm cần một kiểm phân biệt. Linh nhận relabel có gap, audit maturity và group split; Minh nhận replay prefix và manifest transform; Lan giữ quyền hold target nếu reference chưa rõ. Chúng tôi không được nhìn confusion matrix rồi chọn lời giải thích ưa thích.

Hậu quả của window leakage rất cụ thể. Nếu onset nằm trong $[t_0-W,t_0]$, model có thể làm tốt nhiệm vụ detection: nhận biết event đã bắt đầu. Nhưng product lại nói prediction: dự báo event chưa xảy ra. Một gap không làm dữ liệu thần kỳ tốt hơn; nó làm câu hỏi khớp với lời hứa.


![Ba phần. (a) Hai đường Kaplan–Meier theo nhóm với khoảng tin cậy và dấu kiểm duyệt, đường chấm là đường thật. (b) Ước lượng S(t) toàn mẫu: Kaplan–Meier bám đường thật, còn cách bỏ hẳn bệnh nhân kiểm duyệt giảm về gần 0 (0,009 tại ngày 30 so với thật 0,136). (c) Số còn nguy cơ và hệ số hazard Cox 2.33 so với thật 2.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/b8f7065f-4d67-4990-b283-043506d8bc7b.png)

*Hình 18b. Thời gian đến biến cố có kiểm duyệt: Kaplan–Meier dùng thông tin của bệnh nhân bị kiểm duyệt đến lúc họ rời quan sát, còn cách loại họ làm S(t) sai nặng. Mô phỏng với kiểm duyệt độc lập; kiểm duyệt thật (tử vong, chuyển viện, ra viện) có thể mang thông tin. Dữ liệu tổng hợp.*

## Từ “chưa thấy” đến sống sót

Linh đặt lên bàn một danh sách stream kết thúc sớm. “Record này chưa có event trong phần đã quan sát,” cô nói. “Nhưng cũng chưa đủ lâu để biết nó sẽ không có event trong horizon.”

Tôi viết hai cột: **không event trong follow-up** và **không đủ follow-up**. Cột thứ hai không thể bị ép thành số 0.

Trong survival analysis, $T$ là thời điểm event, còn chỉ báo event cho biết event đã được quan sát hay chưa. Nếu một record mất khỏi quan sát trước khi event xuất hiện, thời gian được biết chỉ là thời điểm tiếp xúc cuối; đó là right-censoring (Nguồn 181; 183). Nó không nói event không xảy ra. Survival function là

$$S(t)=P(T>t),$$

tức xác suất event chưa xảy ra sau thời điểm $t$. Hazard $h(t)$ mô tả nguy cơ xảy ra trong một khoảng rất nhỏ, có điều kiện rằng đối tượng còn ở risk set ngay trước khoảng đó. Hazard không phải xác suất sống sót và cũng không tự trở thành ngưỡng cảnh báo.

Với dữ liệu rời rạc theo các mốc thời gian, ta có thể nghĩ hazard tại bin $j$ là xác suất event trong bin đó, có điều kiện chưa event trước bin. Mô hình khi ấy có thể tạo nhiều hazard theo thời gian thay vì một nhãn nhị phân duy nhất. Nhưng cách biểu diễn mới không sửa được reference standard mơ hồ, availability sai hay censoring informative. Survival giải quyết follow-up không trọn vẹn; nó không ban cho target một ý nghĩa lâm sàng.

Kaplan–Meier xây survival từ risk set. Nếu tại thời điểm event $t_i$ có $d_i$ event trong $n_i$ người còn trong risk set,

$$\hat S(t)=\prod_{t_i\le t}\left(1-\frac{d_i}{n_i}\right).$$

Với fixture 12 record và $\tau=10$, các factor event table lần lượt là $11/12$, $10/11$, $7/8$ và $5/6$. Python kiểm tra tích bằng $175/288=0{,}6076388888888888$. Cùng fixture, coi mọi record censored là 0 cho survival estimate $0{,}6666666666666667$; loại record censored cho $0{,}5555555555555556$; Kaplan–Meier cho $0{,}6076388888888888888$ (Nguồn 187). Chênh lệch ở đây được tính so với latent truth do fixture bịa ra, không phải độ bias của một quần thể hay nguy cơ lâm sàng (Nguồn 187; 189).

“Vậy dùng KM là xong?” Minh hỏi.

“Không,” tôi nói. “Nó dùng đúng thông tin censoring dưới giả định phù hợp. Nếu cơ chế bị censoring liên quan tới nguy cơ theo cách không được mô hình hóa, ước lượng vẫn có thể sai. Và KM không cho biết alarm nên gửi lúc nào.”

Minh mở notebook. “Vậy em drop các record chưa đủ maturity để metric sạch hơn?”

Linh chỉ vào bốn dòng vừa đổi: “Drop làm thay đổi risk set.” Minh bỏ ý định drop cho baseline và ghi nhánh censoring rõ ràng; chưa xác định không được gọi là negative. Lan đặt hold: chưa có recipient nào nhận score cho đến khi event rule, maturity policy và đơn vị alarm được duyệt. Việc tiếp theo là audit censoring và split, không phải tune model.

C-index hỏi thứ tự event có phù hợp thứ tự risk dự báo không; đây là metric ranking, không phải calibration, utility hay burden (Nguồn 181; 183). Model có C-index tốt vẫn có thể cảnh báo quá nhiều hoặc quá muộn.


![Sơ đồ hai lớp chập nhân quả kích thước 3 với dilation 1 và 2. Đầu ra tại t=15 phụ thuộc vào đúng 7 chỉ số đầu vào từ 9 đến 15 (tô vàng); các chỉ số sau t bị tách ra vì chưa xảy ra. Trường hấp thụ R = 1 + (k−1)·tổng dilation = 7, được kiểm bằng nhiễu loạn đầu vào.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/12103484-6d0c-46f2-9289-536c0eac7479.png)

*Hình 18. Mỗi đầu ra của chập nhân quả giãn nở chỉ nhìn quá khứ: hai lớp k = 3 với dilation 1 và 2 cho trường hấp thụ 7, và phép nhiễu loạn đo đúng 7 chỉ số phụ thuộc, không chỉ số tương lai nào.*

## Ba cách nhìn vào cùng một chuỗi

Sau khi khóa hợp đồng, chúng tôi mới được phép nói về kiến trúc. Không kiến trúc nào tự giải quyết label contract. D048 vẫn yêu cầu một protocol so sánh chung; hiện chưa có artifact cho phép chọn winner.

### GRU: ký ức có cổng

Giả thuyết còn mở: state có giữ mẫu hình qua gap dài mà không biến tuổi observation thành tín hiệu giả. Protocol cố định mask, timestamp-age và transform; GRU chỉ được so sánh khi ba thứ ấy giống nhau giữa các ứng viên.

RNN đọc chuỗi theo thứ tự. Ở mỗi thời điểm, state mang một phần lịch sử sang bước tiếp theo. Trực giác của GRU là đừng bắt state phải nhớ hoặc quên mọi thứ bằng cùng một nút. Update gate $z_t$ quyết định mức giữ state cũ; reset gate $r_t$ quyết định mức lịch sử cũ được đưa vào candidate state. Một dạng biểu diễn thường gặp là

$$z_t=\sigma(W_zx_t+U_zh_{t-1}+b_z),$$

$$r_t=\sigma(W_rx_t+U_rh_{t-1}+b_r),$$

$$\tilde h_t=\tanh(W_hx_t+U_h(r_t\odot h_{t-1})+b_h),$$

$$h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde h_t.$$

Tùy quy ước đặt tên, hai hệ số có thể đảo vai trò trong tài liệu; điều cần giữ là có một cơ chế cập nhật và một cơ chế reset. Cho và cộng sự mô tả update gate như cơ chế giữ hidden state trước đó, reset gate như cơ chế kiểm soát việc bỏ qua state cũ; các cổng cho phép học phụ thuộc ở nhiều thang thời gian (Nguồn 179). Nguồn đó nghiên cứu machine translation, không phải deterioration forecasting. Vì vậy chúng tôi chỉ mượn cơ chế, không mượn kết quả hay tuyên bố GRU tốt hơn LSTM.

Nếu input có shape $(B,T,F)$, trong đó $B$ là batch, $T$ là số bước trong cửa sổ và $F$ là số feature tại mỗi bước, GRU có thể trả state cuối shape $(B,D)$ rồi qua head để dự báo. Nhưng “state cuối” không làm biến mất missingness, timestamp irregularity hay drift. Mask và tuổi của observation phải đi cùng input; transform vẫn chỉ được fit trong phạm vi được phép.

Minh bảo vệ baseline GRU vì “ít moving parts hơn”. Linh hỏi state cuối có gói padding không. Cậu kiểm loader, thấy câu trả lời phụ thuộc độ dài batch; Minh đổi lựa chọn thành GRU có mask và age channel, ghi thêm test padding. Giả thuyết của GRU là ký ức có ích sau gap, không phải bằng chứng nó thắng.

### TCN: lịch sử bằng receptive field

Câu hỏi còn mở của TCN: bảy bước có đủ thời gian thật cho $L+H$ hay chỉ đủ bảy chỉ số. Protocol sẽ dịch $R$ sang phút sau khi khóa sampling; nếu không khớp, config này bị hold.

Temporal convolution cho mỗi output tại $t$ chỉ nhìn các input không muộn hơn $t$ nếu padding là causal. Với kernel size $k$ và dilation $d$, một lớp có các dependency cách nhau $d$. Một lớp có nhiều dilation sẽ mở rộng lịch sử mà không cần recurrence. Với các lớp dilation $d_l$, receptive field trong cấu hình được dùng ở đây là

$$R=1+(k-1)\sum_l d_l.$$

Một lớp causal có công thức

$$y[t]=\sum_{i=0}^{k-1}w_i x[t-d\cdot i].$$

Không có $x[t+1]$ trong tổng. Với $k=3$ và dilations $[1,2]$, $R=1+(3-1)(1+2)=7$. Audit local cho output index 8 ghi dependencies $[2,3,4,5,6,7,8]$; khi perturb các input tương lai 10 và 11, output trước suffix không đổi (Nguồn 188). Đây là kiểm bounded cho code và config ấy, không phải chứng minh an toàn của model healthcare bất kỳ.

Bai, Kolter và Koltun mô tả causal constraint và dilation; benchmark của họ là sequence tổng quát, không phải deterioration forecasting (Nguồn 180). TCN có receptive field rõ, nhưng nếu $R$ ngắn hoặc padding/filter/normalization dùng suffix, công thức trên giấy không cứu được pipeline.

Receptive field là lời hứa về ký ức, không phải về hiểu biết: bảy vị trí được phép góp phần chưa chắc chứa đủ thông tin để phân biệt một event, và nếu sampling không đều, bảy bước chưa chắc là bảy phút. Vì vậy $R$ phải được dịch sang đơn vị thời gian thật trong contract.

Lan khoanh cột recipient: “Nếu $R$ chưa đổi được sang thời gian và chưa qua prefix test, candidate này chưa có người nhận.” TCN bị giữ ở trạng thái hold; Linh kiểm sampling-clock trước khi Minh benchmark. Phần khảo sát kết thúc ở đó, và chúng tôi trở lại phòng với một quyết định cụ thể.

### Attention: chọn phần lịch sử có mặt nạ

Attention tính độ tương hợp giữa query và key rồi trộn value. Với scaled dot-product attention,

$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}+M\right)V.$$ (Nguồn 190)

Trong causal mask, phần tử $M_{t,s}$ bị đặt thành $-\infty$ khi $s>t$. Softmax khi đó gán trọng số bằng 0 cho vị trí tương lai (Nguồn 190). Trực giác: tại thời điểm $t$, mỗi query chỉ được phép gọi những mảnh lịch sử đã tồn tại. Với sequence-to-label dùng cả cửa sổ đã kết thúc ở $t_0$, mask còn cần khớp với index time; không được vô tình dùng các mốc sau $t_0$ vì chúng có sẵn trong file retrospective. E237 là nguồn machine translation, nên chỉ hỗ trợ cơ chế và phương trình này, không phải kết quả healthcare hay định lý về pipeline của chúng tôi; dạng có mặt nạ $+M$ là tổng quát hóa, không nguyên văn trong nguồn.

Attention có thể giúp nhìn xa và biểu diễn quan hệ không cục bộ, nhưng không tự xử lý missingness hay chứng minh causality của data loader. Padding mask loại key padding khỏi attention, còn causal/attention mask chặn các vị trí theo quan hệ query-key; đó là hai việc khác nhau (Nguồn 191). Với E238, mô tả này chỉ đúng trong API PyTorch 2.9 được dẫn; đó là hành vi version-specific, không phải chuẩn attention mang tính quy phạm. Vì thế chúng tôi ghi cả hai mask, timestamp và available time trong manifest.

Trong code, causal mask thường là ma trận $T\times T$. Vị trí hàng $t$, cột $s$ được phép nếu $s\le t$; với padding, còn phải loại những vị trí không phải observation thật. Một lỗi tinh vi là tạo mask đúng cho tensor nhưng lấy mean hoặc normalization trước khi áp mask. Một lỗi khác là batch các cửa sổ có độ dài khác nhau rồi dùng vị trí padding như một quan sát có giá trị zero. Những lỗi ấy không hiện ra từ sơ đồ attention. Chúng phải có test suffix, test padding và test missingness riêng.

GRU có thể xử lý mask và timestamp, TCN có thể nhận mask như kênh, attention có thể hạ trọng số vùng nghèo; không điều nào tự tạo uncertainty đã hiệu chỉnh. Vì vậy uncertainty và selective prediction để cho phần tiếp theo.

Giả thuyết của attention là quan hệ xa giúp ích sau khi mask đúng, nhưng chưa biết trọng số có ổn định qua gap hay chỉ phản chiếu padding artifact. Giống TCN, attention bị hold: chỉ vào protocol sau test suffix và padding trên cùng split; chưa ai nhận alarm từ nó.

Ba kiến trúc tạo ba cách mang ký ức: GRU qua state và gate, TCN qua receptive field, attention qua trọng số trên các vị trí được phép. Câu hỏi trước model là input có cùng semantics hay không. Cùng $T$ không có nghĩa cùng thời gian thực nếu sampling, gap và missingness khác nhau. Chúng tôi chưa chọn kiến trúc; protocol chỉ còn ba giả thuyết phải kiểm, không có winner.

## Cảnh báo không chỉ là một con số

Tuấn quay lại con số AUROC. “Nhưng nếu model xếp hạng tốt thì chẳng phải ta chọn threshold sau sao?”

“Threshold là một phần của hệ thống,” Lan đáp. “Không phải dấu chấm trên đường ROC. phần 10 đã dạy chúng ta điều đó một lần; lần này nó quay lại trong ngôn ngữ của chuỗi.”

Một threshold, cadence và quy tắc confirmation biến score thành alarm. Khi horizon dài hơn, một event có thể nằm trong nhiều cửa sổ; nếu phát một alarm ở mỗi cửa sổ, cùng một episode tạo nhiều cuộc gọi. Nếu cho phép suppression sau alarm đầu tiên, burden lại phụ thuộc vào suppression interval. Vì vậy phải báo alarms trên đơn vị vận hành đã chọn, chẳng hạn mỗi stream hoặc patient-day, cùng định nghĩa đếm.

Một nghiên cứu cutoff hồi cứu đơn tâm về dự báo deterioration ghi nhận cutoff lấy từ ROC có thể vượt tần suất báo động làm việc được; giới hạn workload làm thay đổi sensitivity và time-to-first-prediction. Bài đó nêu benchmark 3–10 alarms/100 patient-days và ví dụ MAES 255 so với 219 phút, nhưng không biến các số đó thành ngưỡng phổ quát hay kết quả triển khai (Nguồn 182). Một quan sát ICU khác ghi nhận 2.558.760 alarms trong 31 ngày, khoảng 187 audible alarms mỗi giường mỗi ngày; 88,8% trong một nhóm arrhythmia alarms được annotate là false positive (Nguồn 184). Những con số ấy cho thấy burden là ràng buộc đo được, không cho ASCLEPIUS một ngân sách sẵn có.

Lan yêu cầu chúng tôi viết một bảng nhỏ cho từng candidate threshold, dù chưa được phép điền số. Cột đầu là số episode theo dõi; cột thứ hai là cadence; cột thứ ba là quy tắc gộp các alarm liên tiếp; cột cuối là recipient và hành động khả dĩ. Một score có thể được tính mỗi phút nhưng chỉ tạo một cuộc gọi sau hai lần xác nhận. Khi đó “số prediction” và “số alarm” là hai đại lượng khác nhau. Nếu không tách chúng, nhóm có thể báo một metric rất sạch trong khi người trực nhận một chuỗi thông báo lặp.

Tôi cũng ghi rõ đơn vị thời gian. Nếu $t_0$ theo phút mà event reference theo giờ, việc làm tròn timestamp có thể đẩy onset qua biên $L$ hoặc $H$. Một observation window có đủ độ dài trên giấy vẫn thiếu thông tin nếu clock của sensor và clock của event không cùng authority. Đây là lý do manifest cần timestamp gốc, timezone hoặc quy ước monotonic, độ trễ ingestion và available time. Causality không chỉ là chọn một lớp neural có chữ “causal”.

Một protocol hợp lý phải tách ba câu hỏi. Câu thứ nhất: score có xếp hạng episode theo nguy cơ không? Câu thứ hai: xác suất score có được hiệu chỉnh ở một horizon cụ thể không? Câu thứ ba: sau threshold và suppression, người nhận có thể làm gì trước event? C-index, calibration và alarm utility trả lời những phần khác nhau. Gộp chúng thành “accuracy” làm mất chính điều Lan đang bảo vệ.

Linh viết vào bảng: “score tăng” không phải “alarm”. Sơn thêm: “alarm sớm” không phải “lead time hữu ích”. Lan thêm cột recipient.

## Manifest trước model

Minh sửa câu trong notebook từ “early warning” thành “candidate score at $t_0$”. Cậu ghi rõ AUROC 0,93 chỉ là clue hư cấu của cảnh, không phải observed evidence. Linh mở một nhánh lab nhưng không chạy thêm phép kiểm; cô ghi chúng là proposed_not_run.

Chúng tôi chốt forecasting contract ở mức design requirement:

Đây là khóa thiết kế, chưa phải dấu xác nhận rằng bài toán đã sẵn sàng cho người bệnh.

1. Index time phải được lấy độc lập với onset; mỗi feature có available time không muộn hơn $t_0$.
2. Observation window $[t_0-W,t_0]$, buffer $L$ và horizon $(t_0+L,t_0+L+H]$ phải nằm trong label config có version.
3. Prefix replay phải được chạy cho feature, transform và output; suffix không được đổi output của prefix.
4. Reference standard và event rule phải được Lan giữ quyền duyệt; pattern injected không được tự gọi là deterioration.
5. Record chưa đủ maturity cho $L+H$ phải mang trạng thái censored/chưa xác định theo policy, không mặc định negative.
6. Split phải theo episode và theo thời gian phù hợp với claim generalization; cửa sổ của cùng episode không được rơi tùy tiện vào hai phía.
7. Alarm rule phải ghi threshold, cadence, confirmation, suppression, recipient và đơn vị alarm rate trước khi nói về early warning.

Đây là hợp đồng, chưa phải model, threshold hay clinical validation. Như ranh giới đã nêu khi giới thiệu fixture, E232–E235 là artifact observed của local synthetic lab; E236 chỉ xác nhận input simulated (Nguồn 185; 186; 187; 188; 189). Các phép kiểm tương lai sẽ cần command, environment, hashes, split manifest và giới hạn diễn giải.

Tuấn sửa milestone từ “chọn sequence model” thành “khóa contract và chạy các phép kiểm phân biệt”. Minh chấp nhận rằng script của mình mới là detection pipeline gắn nhãn quanh onset. Linh xếp ba việc đầu tiên: relabel với gap, audit censoring, và replay prefix.

Lan vẫn đứng trước bảng trắng. Cô không hỏi model nào nhanh hơn, cũng không hỏi AUROC có thể làm tròn thành bao nhiêu. Cô chỉ khoanh recipient và alarm rule.

“Trước khi nói độ chính xác,” Lan nói, “hãy nói xem khoa chịu được bao nhiêu báo động sai — nhất là những cuộc gọi lúc ba giờ sáng?”

Tôi ghi câu hỏi ấy xuống cuối manifest. Nó mở ra bài toán tiếp theo: khi dữ liệu nghèo, model tự tin đến mức nào, và hệ thống có được quyền im lặng hay không.

Trong phòng chỉ còn tiếng bàn phím. Câu hỏi ấy không yêu cầu một con số được đoán trước; nó yêu cầu một phép đo mà khoa có thể chịu trách nhiệm. Chúng tôi đóng laptop, giữ model ở trạng thái candidate, và để contract dẫn đường cho lần kiểm tiếp theo.

## Phòng thí nghiệm nhỏ: kiểm duyệt và hai cách đọc sai

`labs/l08_temporal_survival` mô phỏng 600 bệnh nhân có thời gian đến biến cố theo phân bố mũ, hai nhóm với hazard ratio thật bằng 2, và khoảng 26% bị kiểm duyệt độc lập. Ước lượng Kaplan–Meier bám sát đường sống sót thật của cả mẫu trộn; cách đơn giản là loại bỏ những bệnh nhân bị kiểm duyệt làm S(t) tụt về gần 0 (0,009 tại ngày 30 so với 0,136 thật). Mô hình Cox cho hazard ratio 2,33 (khoảng tin cậy 95%: 1,91–2,83).

Giả định then chốt là kiểm duyệt độc lập với nguy cơ. Trong dữ liệu thật, bệnh nhân rời quan sát vì tử vong, chuyển viện hoặc xuất viện, và những lý do đó có thể mang thông tin; mô phỏng này không chứng minh Kaplan–Meier an toàn trong trường hợp đó. Phần phòng thí nghiệm cũng kiểm tra tính nhân quả của chập giãn nở: với hai lớp kích thước 3 và dilation 1, 2, đầu ra tại thời điểm 15 phụ thuộc đúng bảy chỉ số 9–15 và nhiễu loạn ở tương lai không làm đổi đầu ra.

## Tài liệu tham khảo

- **[179]** https://arxiv.org/abs/1406.1078; PDF https://arxiv.org/pdf/1406.1078; Cho et al., Learning Phrase Representations using RNN Encoder-Decoder for Statistical Machine Translation, arXiv:1406.1078 (2014), retrieved 2026-12-13, Section 2.3, Eqs. (5)-(8), Figure 2 GRU hidden-unit semantics: update gate retains prior hidden state; reset gate controls ignoring prior state; separate gates can capture different time scales. Verified by downloading the PDF and reading the cited equations. Limitation: evaluation is statistical machine translation, not healthcare forecasting; cite only for mechanism. (nguồn).
- **[180]** https://arxiv.org/abs/1803.01271; PDF https://arxiv.org/pdf/1803.01271; Bai, Kolter and Koltun, An Empirical Evaluation of Generic Convolutional and Recurrent Networks for Sequence Modeling, arXiv:1803.01271 (2018), retrieved 2026-12-13, Sections 3.1-3.3, Eq. (2), Figure 1 Causal sequence constraint y_t uses x_0..x_t and not future inputs; TCN uses causal convolution and dilation, with per-layer effective history (k-1)d. Verified from the PDF. Limitation: generic sequence benchmarks, not clinical deterioration; no label/censoring guidance and no ASCLEPIUS model choice. (nguồn).
- **[181]** https://arxiv.org/abs/1606.00931; PDF https://arxiv.org/pdf/1606.00931; Katzman et al., DeepSurv, arXiv:1606.00931; BMC Med Res Methodol 18:24 (2018), DOI 10.1186/s12874-018-0482-1, retrieved 2026-12-13, Sections 2.1-2.2, Eqs. (1)-(2), Section 4.1 Defines x, event time T, event indicator E, right-censoring, survival S(t), hazard, Cox partial likelihood/risk set and C-index; notes that discarding censored data as ordinary missing data can bias a model. Verified from PDF. Limitation: DeepSurv is static-covariate treatment recommendation; numeric results are not transferable. (nguồn).
- **[182]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13413000/; Determining a Clinically Applicable Cutoff in AI Algorithms for Predicting Clinical Deterioration, J Clin Med (2026), DOI 10.3390/jcm15145753, retrieved 2026-12-13, Abstract, Methods 2.4, Sections 3.3-3.5, Discussion/Limitations Retrospective single-center cutoff study: ROC-derived cutoffs can exceed workable alarm frequency; workload-constrained cutoff changes sensitivity and time-to-first-prediction. The paper reports a 3-10 alarms/100 patient-days benchmark and MAES examples 255 versus 219 minutes, while explicitly limiting generalization and noting no deployment outcome evaluation. Verified from open HTML. Limitation: not a universal threshold, not prospective, composite outcome dominated by ICU transfer. (nguồn).
- **[183]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13004506/; Online tutorial on survival analysis for biomarker discovery, PLOS Computational Biology (2025), DOI 10.1371/journal.pcbi.1014046, retrieved 2026-12-13, tutorial scope and time-to-event/censoring sections Open-access methods tutorial used as an architecture-independent source for time-to-event outcomes and censored observations. Limitation: biomarker-discovery examples; no early-warning threshold or sequence-model claim. Specific equations must be rechecked against full text before use. (nguồn).
- **[184]** https://pmc.ncbi.nlm.nih.gov/articles/PMC4206416/; Drew et al., Insights into the Problem of Alarm Fatigue with Physiologic Monitor Devices, PLoS ONE (2014), DOI 10.1371/journal.pone.0110274, retrieved 2026-12-13, Abstract/Results, Introduction, Section 3d UCSF ICU observation: 461 adults, 2,558,760 alarms, 381,560 audible (~187/bed/day), 88.8% of 12,671 annotated arrhythmia alarms false positives, and 93% of 168 true VT alarms not sustained long enough to warrant treatment. Verified from open HTML. Limitation: one ICU system in 2013; descriptive operational evidence, not a universal alarm threshold. (nguồn).
- **[185]** Observed stdout artifact from the deterministic repository-local standard-library run of forecasting_contract_lab.py. It records the synthetic forecasting contract with observation window [t0-W,t0], lead/buffer L, horizon (t0+L,t0+L+H], boundary label examples, and a prefix replay whose output is unchanged after suffix perturbation. Only these implementation calculations are observed; all fixture inputs are simulated. (quan sát cục bộ từ thí nghiệm).
- **[186]** Observed fixture calculation for the time contract and prefix-invariance check: with t0=10, W=4, L=2, H=3, recorded intervals are observation [6,10], buffer [10,12], and horizon [12,15] under the declared notation; suffix perturbation leaves the prefix feature unchanged with difference 0.0 and prefix_invariant=true. This demonstrates interval and implementation behavior only. (quan sát cục bộ từ thí nghiệm).
- **[187]** Observed finite-fixture comparison of right-censored handling at tau=10. The output reports survival estimates 0.6666666666666667 when censored is treated as zero, 0.5555555555555556 after dropping censored records, and 0.6076388888888888 with Kaplan–Meier using the recorded S_hat(t)=product_i(1-d_i/n_i) event table. Differences are relative to the fixture latent event times, not population bias or clinical risk. (quan sát cục bộ từ thí nghiệm).
- **[188]** Observed causal dilated-convolution audit for kernel size k=3 and dilations [1,2]. The output records R=1+(k-1)sum(d_l)=7, dependencies [2,3,4,5,6,7,8] for output index 8, no_future_access=true after perturbing indices 10 and 11, and dependency_span_matches_R=true. This is bounded to the implementation and configuration in the synthetic lab. (quan sát cục bộ từ thí nghiệm).
- **[189]** Synthetic inputs used by the lab: 12 invented latent event times, follow-up/censoring times, sequence values, and convolution weights. The script and output label these inputs simulated; they are not patient records, clinical labels, or a trained predictor. (mô phỏng).
- **[190]** https://arxiv.org/abs/1706.03762; PDF https://arxiv.org/pdf/1706.03762; Vaswani et al., Attention Is All You Need, arXiv:1706.03762v7 [cs.CL] 2 Aug 2023, retrieved 2026-12-13, Eq. (1) Section 3.2.1, Section 3.1 decoder masking paragraph, Section 3.2.3, footnote 4 Scaled dot-product attention is Attention(Q,K,V)=softmax(QK^T/sqrt(d_k))V (Eq. 1). Section 3.1 says decoder self-attention prevents positions from attending to subsequent positions; Section 3.2.3 says illegal connections are masked by setting the corresponding softmax inputs to -infinity, yielding zero post-softmax weight. Verified by downloading the arXiv PDF and reading the cited sections; arXiv abs page and PDF header confirm v7. Limitation: machine-translation paper, not healthcare forecasting; padding is not discussed; chapter's +M masked form is a generalization not stated verbatim; scaling rationale is an author explanation, not a theorem. (nguồn).
- **[191]** https://pytorch.org/docs/2.9/generated/torch.nn.MultiheadAttention.html; official PyTorch torch.nn.MultiheadAttention.forward documentation, source links tagged v2.9.1, retrieved 2026-12-13, parameter descriptions key_padding_mask, attn_mask, is_causal and method merge_masks Official API reference distinguishes key_padding_mask (N,S), which marks key elements to ignore as padding, from attn_mask (L,S) or (N*num_heads,L,S), which prevents attention to selected positions; it documents causal masking via is_causal and separately describes the two mask shapes and their combination in merge_masks. Verified from the live official docs page. Limitation: PyTorch 2.9 API behavior is library/version-specific, not a normative attention standard; backend behavior can vary; no timestamp, missingness, or clinical semantics are established. (nguồn).
