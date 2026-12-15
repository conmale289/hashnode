---
title: "Chương 16. Nhịp tim có ký ức"
datePublished: 2026-12-15T08:40:00.921Z
cuid: cmxogaysy000007l48u5fhfty
slug: ch-ng-16-nh-p-tim-c-k-c
tags: artificial-intelligence, machine-learning, healthcare

---

![Trái: cửa sổ của trung bình trượt nhân quả chỉ dùng chỉ số t và các chỉ số trước, trung bình trượt căn giữa dùng cả t+1 là tương lai. Phải: thay đổi của đầu ra tại t khi đổi giá trị tại t+1: 0,000 với trung bình trượt nhân quả và IIR nhân quả, 0.333 với trung bình trượt căn giữa và 0.167 với IIR hai chiều.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/40ee71aa-bb21-46af-84e5-77364d02a8b6.png)

*Hình 16. Một bộ lọc căn giữa hoặc hai chiều dùng giá trị tương lai: đổi một mẫu sau thời điểm cắt làm đổi đầu ra tại thời điểm cắt, còn bộ lọc nhân quả thì không. Thí nghiệm xác định trên chuỗi tổng hợp.*

## Hai snapshot giống hệt nhau

Minh mở màn hình với hai hàng số đặt cạnh nhau. Mỗi hàng là một snapshot vital-sign synthetic: nhịp tim cuối cùng, giá trị cảnh báo, một nhãn trạng thái. Hai hàng giống nhau đến mức gần như nhàm chán — cùng nhịp cuối, cùng ngưỡng vượt, cùng cảnh báo. Rồi cậu mở phần waveform phía dưới mỗi snapshot.

Hàng thứ nhất có một đoạn trống trước thời điểm cảnh báo: vài giây không có mẫu nào. Hàng thứ hai trông mượt hơn hẳn đường kia, và cảnh báo của nó xuất hiện sớm hơn so với cửa sổ hiển thị. Còn một phiên bản thứ ba, nơi cùng waveform được lấy lại ở tần số lấy mẫu thấp hơn: những dao động nhanh bỗng trông như nhịp chậm.

“Em nghĩ model bỏ qua lịch sử,” Minh nói. “Snapshot chỉ có giá trị cuối, nên nó không nhớ gì cả.”

Tôi không phản đối trực giác ấy, nhưng từ phần 15 chúng tôi đã học được một thói quen: trước khi hỏi model nhìn xa bao nhiêu, phải hỏi input contract nói gì. Waveform này là synthetic, hai snapshot là trigger hư cấu cho buổi review; chưa có model ECG, bệnh nhân hay kết quả lâm sàng nào tồn tại. Vì vậy câu hỏi đầu tiên không phải “model nào”, mà là “tại thời điểm t₀, những mẫu nào đã sẵn sàng?”

Lan nhìn hai cảnh báo. “Ai nhận nó, và cảnh báo được tạo từ những mẫu nào? Nếu mẫu cuối cùng mới đến được sau khi cảnh báo đã hiển thị, tôi không gọi đó là prediction.”

Linh kéo bảng trắng. “Ta có ít nhất sáu giả thuyết cạnh tranh. Không chọn cái nào trước khi có phép kiểm.”

## Sáu nghi phạm trên bảng trắng

Linh viết theo cột, mỗi cột một giả thuyết và một dự đoán có thể thất bại:

- **H1 — Aliasing hoặc resampling sai làm đổi tín hiệu.** Nếu thành phần tần số cao bị gập xuống thấp khi lấy mẫu lại, hình dạng waveform có thể đổi mà không có mẫu nào “sai”. Nếu chỉ đổi nhãn thời gian mà giữ nguyên samples, H1 yếu.
- **H2 — Bộ lọc không nhân quả nhìn thấy tương lai.** centered moving average, normalization hai phía hay lọc forward-backward có thể đổi output tại t₀ khi thêm mẫu sau t₀.
- **H3 — Clock skew, delay hoặc alignment gán nhầm sự kiện.** Cùng displayed timestamp có thể đến từ các clock domain khác nhau, với offset, drift và out-of-order riêng.
- **H4 — Missingness hoặc forward-fill tạo quan sát giả.** Giá trị điền qua một gap không phải measurement; missingness quanh cảnh báo có thể mang thông tin về workflow.
- **H5 — Snapshot làm phẳng dynamics.** Hai chuỗi cùng giá trị cuối nhưng khác thứ tự, burst và pause cho cùng snapshot.
- **H6 — Label hoặc alert đến sau index time.** Feature mạnh chỉ xuất hiện khi outcome đã biết.

Minh nghiêng về H2 hoặc parser. “Đường mượt đẹp thế, chắc nó là đúng.”

“Đường mượt là một transform, không phải sự thật,” Linh nói. “Mọi transform phải khai information set: nó được phép nhìn tới đâu.”

Tôi gạch dưới từng dòng. Các giả thuyết này có thể cùng đúng một lúc; buổi hôm nay không cần một thủ phạm duy nhất. Nó cần một cách phân biệt chúng. Và để phân biệt, chúng tôi cần ba mảnh kiến thức nền: lấy mẫu, nhân quả của bộ lọc, và thời gian nhiều lớp.

## Chuyên khảo: lấy mẫu là một hợp đồng

Xét một tín hiệu liên tục x(t) được lấy mẫu đều với tần số f_s: mỗi 1/f_s giây một mẫu. Định lý lấy mẫu, ở phát biểu của Shannon cho tín hiệu băng giới hạn, nói rằng để khôi phục lý tưởng được tín hiệu thì tần số lấy mẫu phải lớn hơn hai lần tần số cao nhất của tín hiệu (Nguồn 147):

$$f_s > 2 f_{max}.$$

Một nửa f_s, tức f_s/2, được gọi là tần số Nyquist của hệ lấy mẫu. Điều kiện này có các giả định: tín hiệu băng giới hạn, lấy mẫu đều, và phương thức khôi phục phù hợp. Nó không nói gì về nhiễu, jitter, clipping hay lỗi acquisition của một thiết bị thật, và không chứng minh một bản ghi ECG nào đó sạch (Nguồn 147).

Điều gì xảy ra nếu vi phạm? Một thành phần sin có tần số f nằm trên Nyquist không biến mất; nó gập xuống và xuất hiện trong samples như một sin tần số thấp hơn (Nguồn 147; 148):

$$f_{\mathrm{fold}} = f-k f_s$$

$$f_{\mathrm{alias}}=|f-k f_s|$$

Trong đó k là số nguyên được chọn để tần số gập có đại diện phù hợp trong miền Nyquist; $f_{\mathrm{fold}}$ là tần số gập có dấu, còn $f_{\mathrm{alias}}$ là độ lớn không dấu. Đây là hiện tượng aliasing. Hai sin khác tần số có thể cho cùng chuỗi mẫu, và không phép xử lý sau lấy mẫu nào tách được chúng nữa — thông tin đã gập.

Chúng tôi không để ví dụ này ở mức khẩu hiệu. Fixture phần 16 đã chạy nó: lấy một cosin tần số 7 Hz tại $f_s = 10$ Hz. Nyquist là 5 Hz, nên 7 Hz vượt điều kiện. Với $k=1$, tần số gập có dấu là $f_{\mathrm{fold}}=7-1\cdot10=-3$ Hz, còn tần số alias theo độ lớn là $f_{\mathrm{alias}}=|7-1\cdot10|=3$ Hz, nằm trong dải cho phép. So sánh 20 mẫu của cosin 7 Hz với cosin tần số gập −3 Hz trên cùng lưới lấy mẫu, sai số tuyệt đối cực đại chỉ khoảng 9,99×10⁻¹⁵ — giới hạn sai số dấu phẩy động, tức hai chuỗi mẫu về bản chất là giống nhau (Nguồn 155; 157; 158; 159; 156). Minh chạy lại script để chắc chắn không ai gõ nhầm số. Đây là quan sát về fixture, không phải đo tín hiệu sinh lý (Nguồn 155; 160).

Hệ quả thực tế nằm ở bước downsample. Hạ 250 Hz xuống 125 Hz không phải bỏ bớt mẫu; nó là một thay đổi hợp đồng. Nếu trước đó tín hiệu chứa thành phần ở 90 Hz — dưới Nyquist 125 Hz của rate cũ nhưng trên Nyquist 62,5 Hz của rate mới — thì thành phần ấy sẽ gập vào quanh 35 Hz sau khi hạ rate, nếu không có bộ lọc chống aliasing (anti-alias low-pass) chạy trước khi bỏ mẫu (Nguồn 147; 148). Một replay đúng phải khai báo: sample rate nguồn, dt, phương pháp resample, bộ lọc anti-alias với cutoff và transition band, quy tắc biên, và rate đích. Resampling không thể khôi phục thông tin đã gập từ trước (Nguồn 147; 148).

Linh ghi các trường này vào manifest: sample_rate, dt, lead/channel, units, resampling method. “Nếu replay 250→125 Hz làm waveform đổi hình, đó là H1, chưa phải model failure,” cô nói. Trong fixture, phép kiểm proposed — chạy replay raw, anti-aliased và naive trên cùng tín hiệu biết trước tần số — vẫn để cột result là not run; cái đã chạy hôm nay chỉ là minh họa gập tần số ở trên.

## Chuyên khảo: bộ lọc có nhìn thấy ngày mai không

Giả thuyết H2 cần một cách nói chính xác về “nhìn thấy tương lai”. Ta định nghĩa: tại thời điểm cắt t₀ (cutoff), một transform là nhân quả (causal) nếu output tại mọi t ≤ t₀ chỉ phụ thuộc các mẫu x[n] với n ≤ t₀. Nếu output tại t₀ đổi khi ta thêm các mẫu sau t₀, transform đã rò rỉ temporal leakage.

Một lớp filter tuyến tính lớn có dạng difference equation nhân quả:

$$y[n] = \sum_{k=0}^{M} b_k x[n-k]$$

Output hiện tại là tổng có trọng số của mẫu hiện tại và M mẫu quá khứ — không có x[n+k] nào với k > 0. Đây là dạng mà các thư viện filter một chiều như scipy.signal.lfilter thực hiện: một filter số chạy dọc theo trục dữ liệu bằng phương trình sai phân hoặc trạng thái; việc giữ đúng ràng buộc online — không dùng mẫu chưa đến — là trách nhiệm của người gọi hàm (Nguồn 149). Lưu ý nhân quả không có nghĩa “sạch”: filter nhân quả vẫn có transient khởi tạo, độ trễ (delay) và edge effect cần khai báo (Nguồn 149).

Ngược lại, centered moving average lấy trung bình một cửa sổ đối xứng quanh vị trí hiện tại: nó dùng cả các mẫu tương lai trong bán kính cửa sổ. Một họ filter còn rõ hơn: zero-phase filtering chạy filter xuôi rồi chạy ngược (như scipy.signal.filtfilt), cho output zero phase nhưng nhìn thấy toàn bộ đoạn sau vị trí hiện tại trong lượt ngược, với edge handling khai báo riêng (Nguồn 150). Các transform này có chỗ đứng hợp pháp — trong phân tích mô tả offline, hoặc xử lý reference — nhưng đặt chúng trước một forecast hay cảnh báo tại t₀ là temporal leakage (Nguồn 150).

Cách kiểm gọi là prefix-invariance: chạy pipeline trên prefix kết thúc tại t₀, rồi chạy lại trên prefix cộng thêm một suffix tương lai; so sánh mọi output trong phần prefix. Chúng tôi chạy đúng phép kiểm này trong fixture phần 16, với vector baseline toàn số 0, cutoff tại index 10, và chỉ đổi một mẫu tương lai duy nhất ở index 11 từ 0 thành 1 (Nguồn 155; 160; 158):

- causal moving average rộng 3 và causal IIR (α = 0,5): delta tại cutoff bằng đúng 0,0 — output không đổi.
- centered moving average: delta tại cutoff bằng 0,3333333333333333 — bằng đúng 1/3, một phần ba cửa sổ.
- IIR hai chiều: delta tại cutoff bằng 0,16650390625.

Hai delta sau khác không, nên centered và hai chiều không đạt prefix-invariance trong fixture này (Nguồn 155; 157; 158; 159; 160). Con số 0,3333333333333333 minh họa cơ chế rất gọn: centered window bán kính 1 tại index 10 gồm các mẫu ở 9, 10, 11; đổi mẫu 11 làm trung bình đổi đúng một phần ba. Lọc hai chiều đổi ít hơn nhưng vẫn đổi, vì lượt ngược mang mẫu tương lai về vị trí cutoff.

Minh nhìn con số rồi nhìn đường mượt của mình. “Vậy replay thứ hai — cái cảnh báo sớm hơn — có thể chỉ là filter của em nhìn lén tương lai.”

“Có thể,” tôi nói. “Trong fixture, một mẫu tương lai đã đủ đổi output tại cutoff. Trên replay thật, đủ để đổi cả thời điểm cảnh báo. Đây là bằng chứng về transform, chưa phải về model nào.” Lưu ý ranh giới: E203 nói về implementation cụ thể trong fixture; một centered filter khác width hoặc một bidirectional filter khác alpha sẽ cho delta khác. Nhân quả là thuộc tính của cả cấu hình transform, không chỉ tên thuật toán (Nguồn 158; 160).

Linh thêm cột manifest mới: lookahead, filter state, initial condition, delay, edge policy. Lan hỏi câu duy nhất cô quan tâm: “Nếu filter trễ một chút, cảnh báo thuộc thời điểm nào? Tôi cần available time của output, không phải thời điểm người ta chạy nó.”

## Chuyên khảo: bốn đồng hồ trong một bản ghi

Giả thuyết H3 bắt đầu từ một nhận định thường gây bất ngờ: trong thiết kế ASCLEPIUS, chúng tôi đề xuất tách một bản ghi sinh hiệu thành ít nhất bốn loại thời gian, mỗi loại một semantics. Đây là policy thiết kế của dự án, không phải hợp đồng bốn đồng hồ đã được E193 chứng minh; E193 chỉ hỗ trợ việc đọc record, metadata và annotation theo sample index, còn alignment cụ thể vẫn phải kiểm tra theo từng bản ghi (Nguồn 154):

| Thời gian | Ý nghĩa |
|---|---|
| event time | sự kiện xảy ra trong hiện tượng được đo |
| device time | đồng hồ của thiết bị ghi nhận mẫu |
| ingest time | lúc hệ thống nhận được dữ liệu |
| available time | lúc mẫu thật sự dùng được cho pipeline |

Trong màn hình của Minh, hai cảnh báo có displayed timestamp giống hệt nhau — nhưng không ai hỏi timestamp ấy thuộc đồng hồ nào. Trong điều tra, offset cố định, drift, transport latency và out-of-order delivery là những khả năng cần kiểm tra; chúng không phải kết luận mà E193 tự chứng minh (Nguồn 154).

Linh dựng một marker synthetic với timestamp biết trước, và một phép kiểm proposed: ghi cả bốn cột thời gian cho từng mẫu, kiểm monotonicity, phát hiện duplicate và reorder, theo dõi offset theo thời gian. Nếu nhãn hay cảnh báo đổi khi các raw sample giữ nguyên, đó là dấu hiệu để điều tra temporal join, chưa phải kết luận về model (Nguồn 154). Trong replay thật, phép kiểm này vẫn là policy proposed; buổi hôm nay chúng tôi chỉ khóa quy tắc: giữ event/device/ingest/available time thành các cột riêng, và mọi alignment phải nói rõ hệ quy chiếu. Annotation của bản ghi waveform cũng vậy: một annotation đánh dấu tại sample index k chỉ quy đổi được t = k/f_s khi đồng hồ lấy mẫu đều và được khai báo đúng; record header, f_s, đơn vị, gain/baseline phải đi cùng một time base với annotation (Nguồn 153; 154).

“Một timestamp hiển thị không phải sự thật duy nhất,” tôi nói. “Đó là bốn sự thật khác nhau về cùng một mẫu.”

## Chuyên khảo: missingness không phải số 0

Còn lại H4. Khi một đoạn waveform trống, cách xử lý phổ biến nhất là điền. Minh đề nghị forward-fill: kéo giá trị cuối cùng qua gap. Linh đề nghị linear interpolation: nối hai đầu gap bằng đoạn thẳng. Cả hai đều cần một khung ký hiệu trước, vì “điền gì” không phải câu hỏi duy nhất.

Với mỗi vị trí t, ta định nghĩa mask missingness m_t: m_t = 1 nếu quan sát tại t thiếu, 0 nếu có. Và age của quan sát: Δt — khoảng thời gian từ lần quan sát gần nhất. GRU-D, trong bối cảnh chuỗi thời gian y khoa thiếu dữ liệu, mô hình hóa đồng thời giá trị quan sát được, mask missingness và elapsed time, với động cơ rằng missingness có thể liên quan đến quy trình chăm sóc và trạng thái bệnh nhân (Nguồn 151). Tức là: mask không phải rác để bỏ đi; nó có thể mang thông tin. Một phương pháp thống kê lâm sàng như multiple imputation nhấn mạnh khía cạnh khác: các giá trị điền nên phản ánh bất định của dữ liệu thiếu, thay vì được coi như dữ liệu đã biết chắc (Nguồn 152).

Hai quy tắc điền quen thuộc có tính nhân quả rất khác nhau. Forward-fill chỉ dùng quá khứ: tại giữa gap, nó lặp giá trị cuối, giữ nguyên output tại cutoff, nhưng có nguy cơ kéo một giá trị cũ vượt quá ý nghĩa vật lý của nó. Linear interpolation dùng cả hai đầu gap — kể cả đầu bên phải, nằm trong tương lai so với cutoff. Fixture phần 16 đo chính xác điều này: raw values là 10,0 ở index 0–4, thiếu ở index 5–6, 20,0 ở index 7, cutoff đặt tại index 5. Nội suy tuyến tính cho index 5 cho 13,333333333333332 — vì đoạn nối dùng bracket phải ở index 7, sau cutoff; forward-fill cho 10,0. Mask đánh dấu đúng index 5 và 6 (Nguồn 155; 157; 158; 159; 160). Nội suy là một quy ước giữa hai quan sát, không phải khôi phục sự thật; nó không nhìn thấy được sự kiện ngắn hơn gap và không nói được dropout đến từ sensor, chuyển động, workflow hay trạng thái bệnh nhân (Nguồn 151; 152).

“Vậy m_t có cứu nội suy không?” Minh hỏi.

“Không,” Linh nói. “Mask làm trạng thái thiếu trở nên quan sát được, nhưng nó không biến một phép nội suy hai phía thành nhân quả. Giá trị điền vẫn phải mang provenance và gap length đi theo.”

Tôi ghi quy tắc: mọi giá trị điền đi cùng mask m_t, Δt, gap length, quality flag và phương pháp imputation. Một gap limit được khai báo trước: vượt ngưỡng thì abstain hoặc hold, không điền thêm cho có. Và không được gán nhãn MCAR/MAR/MNAR cho fixture — cơ chế missingness của dữ liệu thật là một câu hỏi nghiên cứu riêng (Nguồn 151; 152).

## Snapshot, dynamics và những cặp matched

Các giả thuyết H1–H4 đã có phép kiểm trực tiếp; H5 và H6 cần một cách nhìn về chính snapshot đang gây tranh cãi. Linh tạo các cặp matched synthetic: hai chuỗi có cùng mean, cùng giá trị cuối, nhưng một chuỗi có burst rồi pause, chuỗi kia đảo thứ tự, hoặc có gap ở chỗ khác. Snapshot của Minh nhìn hai chuỗi này như một.

Điều đó chứng minh điều gì? Chỉ chứng minh snapshot là biểu diễn mất thông tin — các thống kê tóm tắt gộp lại có thể không phân biệt được dynamics. Nó chưa phải bằng chứng rằng model tuần tự sẽ tốt hơn: để nói vậy, cần cùng cutoff, cùng label, cùng horizon, cùng split theo thời gian, và so snapshot với window + mask + quality. Các phép audit end-to-end, prefix hash và matched pairs dưới đây là policy proposed của ASCLEPIUS; chúng được dùng để kiểm soát temporal integrity, không phải các yêu cầu đã được E190–E193 thiết lập như lý thuyết chung. Lan đặt điều kiện: “Trước khi nói performance, cho tôi target, reference và horizon. Cảnh báo này dự đoán cái gì, trong bao lâu, và theo chuẩn nào?” (Nguồn 151; 152; 154; 160)

H6 nối chặt với fit scope của preprocessing. Tôi vẽ toàn bộ dòng chảy lên bảng:

bytes → resample → filter → normalize → impute → window → label → split

Rồi đi qua từng bước với cùng một câu hỏi: bước này biết gì tại t₀? Normalize fit trên toàn bộ bản ghi thì đã nhìn tương lai. Impute bằng interpolation hai phía thì đã nhìn tương lai. Label construction dùng recorded time thay vì event time thì có thể gán nhãn vào sai thời điểm. Split không theo cutoff thời gian thì để feature hậu nghiệm lọt vào. Minh đề xuất một dấu vân tay bổ sung: prefix hash — hash các output của phần prefix sau mỗi lần replay; nếu hash đổi khi chỉ thêm suffix, pipeline có leakage ở bước nào đó (Nguồn 151; 152; 154; 160).

Từ đây, bản đồ quyết định của chúng tôi có năm nhánh, mỗi nhánh gắn một giả thuyết. Nếu sampling/shape contract sai, hold và sửa ingest/resampling, chưa đụng model. Nếu prefix-invariance thất bại, đó là transform leakage; chuyển sang nhánh causal/replay-safe, hoặc công khai tuyên bố pipeline là retrospective. Nếu chỉ alignment đổi cảnh báo, sửa event join và temporal split. Nếu chỉ imputation quyết định output, giữ mask/age/provenance và gap limit. Nếu snapshot không tách được các cặp matched trong khi pipeline sạch, mở điều tra biểu diễn time-window — chưa chọn RNN, TCN hay Transformer vội (Nguồn 151; 152; 154; 160).

## Lan đặt stop boundary

Cuối buổi, Lan gạch ra policy proposed của ASCLEPIUS về những gì review packet nên có trước khi bất kỳ cảnh báo nào được coi là prediction: raw waveform hoặc artifact reference được phép dùng; sample rate; các cột thời gian riêng biệt; mask missingness; transform và config hash; quality flag; uncertainty và coverage nếu có; reason for handoff và người nhận. “Nếu không chứng minh được availability tại cutoff, thì hold. Hold không phải điểm thấp — nó là trạng thái đúng khi thông tin chưa đủ,” cô nói. Đây là control dự kiến của dự án, được rút ra từ bài học temporal-integrity bounded của fixture và các nguyên tắc về mask, bất định, metadata; nó không phải quy định lâm sàng đã được các nguồn này chứng minh (Nguồn 151; 152; 154; 160).

Linh tổng kết các điều kiện khóa lại của hợp đồng ECG: index time và horizon phải được định nghĩa trước model; intended use online hay retrospective quyết định class filter được phép; clock authority phải được chọn; gap limit, recipient và SLA phải được thống nhất; target/reference/horizon quyết định thế nào là một cảnh báo đúng. Chưa có mục nào được phép để mặc định.

## Cửa phòng waveform lab

Trước khi rời phòng, Linh mở một thư mục mới trên máy: “Waveform lab, phần 17.” Cô dán một nhãn rõ vào README của thư mục: nguồn dữ liệu sẽ là một waveform synthetic hoặc nguồn công khai được phép, với provenance ghi rõ — nguồn, giấy phép, f_s, đơn vị, kênh. Bước đầu không phải model: raw signal và signal-quality.

Minh hỏi: “Vẽ luôn spectrogram được không? Nhìn phổ sẽ biết ngay có aliasing hay không.”

“Trước phổ, phải kiểm sampling và filter,” Linh nói. “Nếu lưới lấy mẫu sai hoặc filter nhìn tương lai, phổ chỉ vẽ lại chính lỗi ấy thật đẹp.”

Tôi nhìn hai snapshot còn mở trên màn hình. Một cái có gap, một cái được làm mượt, một cái bị lấy mẫu lại sai cách — và cả ba từng trông như model có vấn đề. Nhưng hợp đồng thời gian mới là thứ nói chuyện hôm nay: một mẫu có ký ức chỉ khi ta khai nó được nhớ những gì, từ khi nào, và bằng đồng hồ nào. Phải biết waveform được lấy mẫu thế nào, trước khi hỏi nó nói gì.

Trên màn hình, nhãn “provenance: synthetic” sáng bên cạnh nhãn “waveform lab”. Câu hỏi phân biệt nhiễu, aliasing và morphology sẽ đợi phiên làm việc với tín hiệu thật trên bàn lab — bắt đầu từ raw signal, và từ một bản khai báo mẫu chưa được viết.

## Tài liệu tham khảo

- **[147]** https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf, retrieved 2026-12-13, PDF p.10, §21, Eq.21 Shannon, ‘Communication in the Presence of Noise’ (1949), open PDF. States the ideal uniform-sampling reconstruction condition for a band-limited signal at a rate greater than twice its highest frequency. Limitations: theoretical assumptions; not ECG validation. (nguồn).
- **[148]** https://www.dspguide.com/ch3/2.htm and https://www.dspguide.com/ch3/4.htm, retrieved 2026-12-13, §§3.2–3.4 Smith, The Scientist and Engineer's Guide to DSP, open sampling/aliasing chapters. Explains Nyquist frequency and indistinguishable aliased sinusoids above the sampling limit. Limitation: educational reference, not clinical acquisition validation. (nguồn).
- **[149]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.lfilter.html, retrieved 2026-12-13, Notes and Examples Official SciPy lfilter documentation: linear digital filter along an axis using a difference-equation/state implementation. Caller must enforce the online availability boundary for causality. (nguồn).
- **[150]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.filtfilt.html, retrieved 2026-12-13, description, Notes, padtype/method Official SciPy filtfilt documentation: forward-backward filtering, zero phase, doubled effective order and edge handling. Future-sample use makes it unsuitable for a causal forecast transform unless explicitly restricted to offline analysis. (nguồn).
- **[151]** https://pmc.ncbi.nlm.nih.gov/articles/PMC5904216/, retrieved 2026-12-13, abstract and §§1–3, Eqs.1–8 Che et al., ‘Recurrent Neural Networks for Multivariate Time Series with Missing Values’ (2018), open PMC. GRU-D uses values, masks and elapsed time to model missingness in healthcare time series. Limitation: does not select an ASCLEPIUS ECG imputation threshold. (nguồn).
- **[152]** https://pmc.ncbi.nlm.nih.gov/articles/PMC3074241/, retrieved 2026-12-13, sections ‘What is multiple imputation?’ and ‘How does it work?’ White, Royston and Wood, ‘Multiple imputation using chained equations: Issues and guidance for practice’ (2011), open PMC. Explains multiple imputation as a way to reflect uncertainty from missing values rather than treating one filled dataset as known. Limitation: general clinical/statistical methodology, not an ECG interpolation validation or online threshold. (nguồn).
- **[153]** https://physionet.org/content/mitdb/1.0.0/, retrieved 2026-12-13, MIT-BIH database description Official PhysioNet MIT-BIH Arrhythmia Database description: 48 approximately half-hour two-channel records from 47 subjects, 360 samples/second/channel, 11-bit/10 mV digitization and approximately 110,000 expert-reviewed beat annotations. Limitations: historical dataset scope; not current clinical performance or ASCLEPIUS intended use. (nguồn).
- **[154]** https://wfdb.readthedocs.io/en/latest/wfdb.html, retrieved 2026-12-13, record and annotation I/O API documentation WFDB documentation for reading waveform records and sample-indexed annotations with record metadata. Actual alignment still requires inspecting each header, annotation file, units, gain/baseline and resampling transform. (nguồn).
- **[155]** Observed stdout from a deterministic repository-local CPython standard-library run. The artifact records aliasing, causal/noncausal filter cutoff comparisons, and missing-gap interpolation/forward-fill values. (quan sát cục bộ từ thí nghiệm).
- **[156]** Invented deterministic cosine samples at 7 Hz and -3 Hz with fs=10 Hz; the fixture encodes the folded-frequency formula and compares 20 samples. These are synthetic inputs, not physiologic measurements. (mô phỏng).
- **[157]** The aliasing fixture reports folded frequency -3.0 Hz and maximum absolute sample difference 9.992007221626409e-15, below the 1e-12 assertion threshold. (quan sát cục bộ từ thí nghiệm).
- **[158]** At cutoff index 10, changing future index 11 leaves causal moving-average and causal IIR deltas at 0.0, while centered moving-average delta is 0.3333333333333333 and bidirectional-IIR delta is 0.16650390625. (quan sát cục bộ từ thí nghiệm).
- **[159]** At a gap beginning at cutoff index 5, linear interpolation yields 13.333333333333332 using the post-cutoff bracket at index 7, forward-fill yields 10.0, and the missingness mask marks indices 5 and 6. (quan sát cục bộ từ thí nghiệm).
- **[160]** Bounded interpretation: the defined causal implementations preserve cutoff-time availability, while centered/bidirectional filtering and bracketed linear interpolation can depend on post-cutoff samples. The result is a temporal-integrity lesson for this fixture, not clinical or model evidence. (suy luận).
