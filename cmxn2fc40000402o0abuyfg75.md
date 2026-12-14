---
title: "Chương 14: Xác suất, phân phối và base rate"
datePublished: 2026-12-14T09:23:43.993Z
cuid: cmxn2fc40000402o0abuyfg75
slug: ai-for-cybersecurity-son-45ch-v4-ch014
tags: ai, machine-learning, cybersecurity

---

## Dòng 8,4 trên dashboard

Chín giờ sáng thứ Ba, 12/5, Phương, người giữ phần nguồn gốc dữ liệu và quyền riêng tư, đặt điện thoại xuống bàn họp. Cô vừa nhắc thêm chủ tác vụ report-rerun, dịch vụ báo cáo, đội gateway và đội máy trạm. Định nghĩa tác vụ đã xuất từ 1/5, nhưng chủ tác vụ chưa trả lời ai chạy lại báo cáo ngày 22/4, dịch vụ báo cáo vẫn nợ metadata của lần export 2,1 MB.

“Vẫn im,” cô nói. “Vụ ngày 22 đứng nguyên chỗ cũ.”

Minh không ngẩng lên. Cậu đã mở lại dashboard của đêm qua. Cột distance giờ nằm trong khung thử nghiệm, và một dòng thử còn sáng: distance = 8,4. “Đêm qua anh bảo cần tỷ lệ nền, rồi tần suất ở cả nhóm có vấn đề lẫn nhóm vô hại,” cậu nói. “Em chưa có cái nào, nên em thử ghi một con số trước.” Cậu gõ vào ô ghi chú: *P nguy hiểm = 0,8?*

“Khoan,” tôi nói.

“Em chỉ đặt câu hỏi thôi.”

“Vậy câu hỏi là xác suất của biến cố nào?”

Minh nhìn màn hình. “Xác suất session này đáng lo.”

Linh, người lo phần đánh giá và thống kê, ngồi xuống cạnh cậu. “Session hay entity-window, tức một thực thể gom trong một cửa sổ thời gian?” cô hỏi. “Và ‘đáng lo’ là incident, hành vi độc hại, hay một dòng cần analyst xem?”

Huy bên phát hiện kéo một chiếc ghế trống lại gần. “Nếu là một dòng cần xem, tôi cần biết bao nhiêu dòng sẽ rơi vào hàng đợi lúc ba giờ sáng.” Nam, người giữ hạ tầng và pipeline, đang đứng cạnh bảng trắng.

Trên bảng trắng vẫn còn những chữ của đêm qua: chưa xác định, conflicted, late, not eligible. Tôi viết thêm năm dòng: $A$ là giả thuyết hoặc biến cố đích; $B$ là tín hiệu, chẳng hạn một rule trên distance; $U$ là đơn vị đích (session, entity-window, lần đăng nhập); $D$ là mẫu số, tức quần thể được đếm; $t$ là mốc cắt và horizon.

“Một con số chỉ thành xác suất khi không gian kết quả, đơn vị, điều kiện quan sát và mẫu số được nói ra,” tôi nói. “Distance 8,4 vẫn là distance. Nó chưa có giấy phép tự xưng là probability.”

Minh xóa dấu hỏi sau 0,8, nhưng chưa xóa dòng.

## Probability không phải nhãn nguy hiểm

Gọi tập mọi kết quả có thể có của một quy trình quan sát là không gian mẫu $\Omega$. Một biến cố $A$ là tập con của $\Omega$, và $P(A)$ là phần khối lượng xác suất của tập đó. Ba tiên đề rất ngắn: $P(A) \ge 0$, $P(\Omega) = 1$, và với các biến cố đôi một rời nhau, xác suất của hợp bằng tổng các xác suất. Phần khó trong an ninh mạng thường nằm trước công thức: $\Omega$ gồm những đơn vị nào, do sensor nào thấy, trong cửa sổ nào, ở trạng thái khả dụng nào.

Nếu $X$ là số lần đăng nhập lỗi trong một entity-window thì $X$ là biến ngẫu nhiên rời rạc, với $p_X(x) = P(X = x)$ và tổng các khối bằng một. Với biến liên tục, xác suất tại đúng một điểm bằng 0; xác suất chỉ có nghĩa trên một khoảng, $P(a \le X \le b) = \int_a^b f_X(x)\,dx$, và mật độ $f_X(x)$ không phải là xác suất. Hàm phân phối tích lũy $F(x) = P(X \le x)$ dùng được cho cả hai loại.

Minh nhíu mày. “Vậy mật độ có thể lớn hơn 1?”

“Có. Một phân phối đều trên đoạn dài 0,1 giây có mật độ 10 ở mọi điểm trong đoạn. Diện tích vẫn bằng 1.”

Một histogram trộn session với entity-window là hai câu hỏi dán vào một trục. Phương chia các hàng thành đã quan sát, không quan sát được, “chưa xác định”, `conflicted` và `late`. “Hàng chưa có dữ liệu tại mốc cắt,” cô nói, “đừng cho nó chạy vào ‘không phải A’ chỉ vì ô nhãn đang trống.”

Nam gật đầu. “`event_time` là lúc sự kiện được nói là xảy ra. `available_at` là lúc pipeline có thể biết nó. Ta đã trả giá cho khác biệt đó từ hồi S2 vào trễ 120 giây.”

Một bản ghi xảy ra trước mốc cắt nhưng chỉ xuất hiện sau mốc cắt có thể giúp điều tra lịch sử, nhưng không được lén thành thông tin đã có lúc quyết định. Một thực thể chưa resolve không nên vừa nằm trong tử số của thực thể này vừa nằm trong mẫu số của thực thể khác. Dữ liệu đi qua một chuỗi quần thể:

~~~text
quan sát thô
→ hợp lệ cấu trúc
→ hợp lệ ngữ nghĩa
→ khả dụng tại mốc cắt
→ thực thể đủ điều kiện
→ có nhãn
→ đã review
~~~

Mỗi mũi tên làm rơi một phần, và mỗi tỷ lệ phải nói rõ mẫu số của chính bước đó. Cuối buổi, nhóm sẽ đếm thử một bảng để thấy tỷ lệ đổi ra sao.

## Mũi tên có điều kiện

Minh dựng bảng bốn ô cho $A$ và $B$:

| | A xảy ra | A không xảy ra |
|---|---:|---:|
| B xuất hiện | TP | FP |
| B không xuất hiện | FN | TN |

“Đây là chỗ em hay đảo mũi tên,” cậu nói.

“Nhiều người làm vậy.” Tôi viết định nghĩa: nếu $P(B) > 0$ thì $P(A \mid B) = P(A \cap B)/P(B)$. Đổi vai $A$ và $B$ rồi so hai đẳng thức, ta được $P(A \mid B)\,P(B) = P(B \mid A)\,P(A)$. Hai xác suất có điều kiện chỉ bằng nhau khi $P(A) = P(B)$, hoặc khi $A$ và $B$ không bao giờ cùng xảy ra (cả hai bằng 0); nói chung chúng khác nhau. $P(B \mid A)$ là sensitivity (còn gọi là recall), xác suất thấy tín hiệu khi giả thuyết đúng. $P(A \mid B)$, còn gọi là precision hay PPV, là điều analyst thật sự muốn biết. Bốn ô trong bảng là số đếm true positive, false positive, false negative và true negative.

$$
P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B \mid A)\,P(A) + P(B \mid \neg A)\,P(\neg A)}
$$

Ở đây $\neg A$ là "A không xảy ra", và $P(B \mid \neg A)$ là false-positive rate (FPR). Hai biến cố độc lập nghĩa là $P(A \cap B) = P(A)P(B)$. Hai cột feature nằm cạnh nhau không làm chúng độc lập; chúng có thể cùng sensor, cùng thực thể, hoặc cùng một lỗi parser.

Minh gõ nhanh vào notebook. “Tuần trước em đã gặp công thức precision theo prevalence. Prevalence 0,1%, recall 0,9, FPR 0,01 thì precision còn khoảng 0,08.”

“Đúng là nó,” Linh nói. “Prevalence là tỷ lệ nền, còn precision chính là $P(A \mid B)$ trong quần thể đã chọn. Hôm nay mình viết nó theo cách dễ cộng dồn bằng chứng hơn.”

Gọi odds của một biến cố là tỷ số giữa xác suất xảy ra và không xảy ra, $P/(1-P)$: xác suất 0,2 là odds 1 ăn 4, tức 0,25. Chia công thức Bayes cho chính nó với $\neg A$ thay vào chỗ $A$, mẫu số $P(B)$ triệt tiêu (cần $P(A) < 1$ và $P(B \mid \neg A) > 0$ để các tỷ số có nghĩa):

$$
\underbrace{\frac{P(A \mid B)}{P(\neg A \mid B)}}_{\text{posterior odds}} = \underbrace{\frac{P(A)}{P(\neg A)}}_{\text{prior odds}} \times \underbrace{\frac{P(B \mid A)}{P(B \mid \neg A)}}_{\text{likelihood ratio}}
$$

Likelihood ratio $\mathrm{LR}$ là thứ tín hiệu mang tới; prior odds là thứ quần thể mang tới. Với con số tuần trước: $\mathrm{LR} = 0{,}90/0{,}01 = 90$, prior odds $= 0{,}001/0{,}999 \approx 0{,}001001$, posterior odds $\approx 0{,}0901$, nên $P(A \mid B) = 0{,}0901/1{,}0901 \approx 0{,}0826$. Một tín hiệu nhân odds lên 90 lần vẫn để posterior dưới 10%, vì odds ban đầu chỉ khoảng một phần nghìn.

Dạng odds còn cho thấy một cái bẫy. Nếu có hai tín hiệu, người ta muốn nhân hai LR với nhau. Phép nhân ấy chỉ đúng khi hai tín hiệu độc lập có điều kiện theo từng giả thuyết: khi đã biết $A$ đúng (hoặc sai), thấy tín hiệu này không làm đổi xác suất thấy tín hiệu kia. Hai rule đọc cùng một trường log thì khó mà coi là độc lập. Trường hợp cực đoan, rule thứ hai chỉ là bản sao của rule thứ nhất: posterior đúng vẫn là 0,083, nhưng nhân $90 \times 90$ cho posterior odds khoảng 8,1, tức xác suất 0,89.

Bayes là quy tắc cập nhật. Nó không tạo ra prior đúng, likelihood đúng hay nhãn đúng. Nếu mẫu đã được một detector chọn trước, tỷ lệ $A$ trong mẫu ấy không phải base rate của quần thể nơi hệ thống sẽ chạy. Nếu analyst chỉ xem các alert thì những đơn vị không alert chưa hề được kiểm, và “không có alert” không có nghĩa là “không có $A$”.

## Đoán trước rồi mới chạy

Trên máy của tôi có một lab nhỏ viết bằng thư viện chuẩn Python: quần thể tự đặt 10.000 đơn vị, sensitivity 0,90, false-positive rate 0,05, hai base rate 1% và 10%. Lab đếm bảng bốn ô và tính posterior theo công thức, rồi so hai cách.

Tôi chiếu phần lõi của hai script, viết gọn:

~~~pseudocode
bảng_bốn_ô(N, base, sens, fpr):
    có_A = làm_tròn(N × base);   không_A = N − có_A
    TP = làm_tròn(có_A × sens);      FN = có_A − TP
    FP = làm_tròn(không_A × fpr);    TN = không_A − FP
    trả TP, FN, FP, TN, TP + FP, TP / (TP + FP)

odds(p) = p / (1 − p)
posterior(prior, LR):
    o = odds(prior) × LR
    trả o / (1 + o)
~~~

“Trước khi chạy,” tôi nói, “mỗi người đoán posterior.”

Minh dùng dạng odds ngay trên giấy. $\mathrm{LR} = 0{,}90/0{,}05 = 18$. Base rate 1% cho prior odds $1/99$; nhân 18 được $18/99 \approx 0{,}182$; đổi về xác suất được $18/117 \approx 0{,}154$. “Khoảng 15%.”

Huy khoanh tay. “Base rate tăng mười lần thì hàng thật trong hàng đợi cũng tăng mười lần. Tôi đoán chừng một nửa số dòng positive là thật.”

Minh tính tiếp: prior odds $1/9$, nhân 18 được 2, xác suất $2/3$.

Rồi tôi chạy.

| Base rate | TP | FN | FP | TN | Tổng positive | Posterior |
|---:|---:|---:|---:|---:|---:|---:|
| 1% | 90 | 10 | 495 | 9.405 | 585 | 0,153846 |
| 10% | 900 | 100 | 450 | 8.550 | 1.350 | 0,666667 |

Lab thứ nhất đếm ra bảng trên. Lab thứ hai, viết để kiểm dạng odds, cho posterior odds 0,181818 và 2,0, đổi về xác suất khớp tới chữ số thứ sáu. Hàng đầu vẽ thành cây tần số thì thấy vì sao 90% bắt đúng chỉ còn 15%:

~~~text
10.000 đơn vị (base rate 1%)
├── 100 có A
│   ├── 90 có B          (TP)
│   └── 10 không có B    (FN)
└── 9.900 không có A
    ├── 495 có B         (FP)
    └── 9.405 không có B (TN)

Có B: 90 + 495 = 585   →   P(A | B) = 90 / 585 ≈ 0,154
~~~

Minh đúng cả hai. Huy sai theo một cách có ích, và anh là người đầu tiên đọc ra vì sao. “TP tăng mười lần, nhưng FP lại giảm từ 495 xuống 450, vì số đơn vị sạch ít đi. Tổng positive chỉ tăng 2,3 lần. Posterior tăng 4,3 lần chứ không phải mười.”

“Và đó là lý do posterior không tỷ lệ thuận với base rate,” Linh nói. “Posterior odds thì tỷ lệ thuận với prior odds. Xác suất thì không.”

Huy gõ ngón tay lên số 1.350. “Còn với tôi thì chỗ này mới quan trọng: cùng một detector, hàng đợi gấp hơn hai lần chỉ vì quần thể đổi. Chưa ai đo capacity, thời gian review hay loss.”

## Hiếm không có nghĩa là đáng ngờ

Minh nhìn bảng một lúc rồi kéo lại truy vấn của ngày đầu tiên: 62 lần đăng nhập thành công của `svc-report` trong ba mươi ngày, 60 từ `rpt-sched-01`, 2 từ `WS-0417`.

“Còn 6,78 đêm qua thì sao?” cậu hỏi trước. “Nó đo S1 lệch bao nhiêu độ lệch chuẩn so với tập tham chiếu,” tôi nói. “Nó không phải $B$, cũng không phải likelihood. $B$ chỉ là việc đăng nhập đến từ `WS-0417`.”

“Hồi đó em nói ba phần trăm là bất thường,” cậu nói, “rồi bị hỏi ngược lại: trong hai lần ấy có S1 không. Em phải bỏ S1 và cả những lần sau nó. Còn lại một trên bốn mươi bảy, lần 9/4.”

Tôi nhắc hai cách giải thích còn để ngỏ: H1, tác vụ hợp lệ chạy qua lịch đặt sẵn, và H3, máy trong bị chiếm. “Bây giờ đặt nó vào bảng bốn ô,” tôi nói. “$B$ là ‘lần đăng nhập `svc-report` đến từ `WS-0417`’. $1/47 \approx 0{,}021$ ước lượng cái gì?”

Cậu nghĩ một lúc. “$P(B)$ trong quá khứ. Không phải $P(\text{máy bị chiếm} \mid B)$.”

“Và trong quá khứ ấy, lần duy nhất có $B$ là lần 9/4, có phiếu chạy lại báo cáo. Đó là một tiền lệ chạy lại hợp lệ đi từ `WS-0417`, chưa phải một lần quan sát đường ‘tác vụ đặt sẵn’ mà H1 mô tả. Nó nhắc ta đừng đặt $P(B \mid H_1)$ bằng 0, chứ không cho biết giá trị.”

Linh nói thêm: “Muốn Bayes cho S1 thì cần hai likelihood: $P(B \mid H_1)$ và $P(B \mid H_3)$, rồi một prior cho $H_3$, mà còn phải coi hai giả thuyết ấy là đủ, điều ta chưa chứng minh. Nhóm chưa có con số nào trong đó. Một ví dụ hợp lệ trên một lần xuất hiện thì gần như không nói gì về tần suất.”

Hai lần trên 62 còn mỏng về số đếm. Lab tính lại: $2/62 \approx 0{,}032$; bớt một lần thành $1/61 \approx 0{,}016$, thêm một lần thành $3/63 \approx 0{,}048$. Chỉ một sự kiện bớt đi hay thêm vào đã đổi tỷ lệ chừng một nửa. Một tỷ lệ mỏng như thế cần đi kèm khoảng bất định. Khoảng Wilson 95% cho tỷ lệ $\hat p = k/n$, với $z \approx 1{,}96$, là

$$
\frac{\hat p + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat p(1-\hat p)}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}
$$

Với 2/62, một lab nhỏ tôi viết riêng theo công thức Wilson cho khoảng từ 0,9% đến 11%. Con số 2/62 gồm cả S1, nên đây chỉ minh họa một số đếm mỏng, không phải khoảng cho baseline 1/47. Công thức coi mỗi lần đăng nhập là một phép thử độc lập cùng xác suất; log đăng nhập theo lịch khó thỏa điều đó, nên hãy đọc khoảng này như cận dưới của sự mơ hồ, không phải cam kết.

Minh vẫn muốn một con số. Tôi mở lưới giả định trong đầu ra của lab thứ hai, ghi rõ trên đầu bảng là không ước lượng gì. Mỗi ô là `posterior(prior, LR)` cho $H_3$:

| Prior / LR | 1 | 2 | 4,5 | 10 |
|---:|---:|---:|---:|---:|
| 1% | 0,010 | 0,020 | 0,043 | 0,092 |
| 5% | 0,050 | 0,095 | 0,191 | 0,345 |
| 20% | 0,200 | 0,333 | 0,529 | 0,714 |

Các mức LR 1, 2, 4,5 và 10 là giả định tôi chọn tùy ý để trải từ “không nói gì” tới “khá mạnh”. Cột LR = 1 trả lại đúng prior: một tín hiệu xảy ra như nhau dưới hai giả thuyết thì không dời niềm tin chút nào. Đi dọc cột 4,5, cùng một tín hiệu cho 0,043 hay 0,529 tùy điểm xuất phát.

“Vậy kết luận có thể là bất cứ đâu từ một phần trăm tới bảy mươi phần trăm,” Minh nói.

“Kết luận là công thức không chọn hộ ta,” tôi đáp. “Nó chỉ ra những thứ còn thiếu: prior, LR của `WS-0417` và LR của việc chưa thấy phiếu. Hai tín hiệu ấy lại khó độc lập. Một lần chạy lại thủ công, hợp lệ hay không, đều có thể vừa đi qua `WS-0417` vừa thiếu phiếu. Nhân hai LR lại là đếm một bằng chứng hai lần.”

Phương gõ nhẹ lên điện thoại. “Muốn ước lượng hai likelihood ấy thì phải biết những lần chạy lại thủ công đi từ máy nào, có phiếu không. Chủ tác vụ có thể biết. Log đang có trong tay thì không đủ.”

Không ai cập nhật niềm tin về H1 hay H3 trong buổi sáng ấy. Minh ghi vào ledger: $B$ đã định nghĩa, $P(B)$ lịch sử là $1/47$ trước S1, $P(B \mid H_1)$ chưa biết nhưng không được đặt bằng 0, $P(B \mid H_3)$ chưa có, prior chưa có.

## Distribution không phải một cái cột trung bình

Linh chuyển sang bảng trắng với dãy mô phỏng $[1, 1, 1, 1, 1, 9]$. Trung bình mẫu là $\bar{x} = \frac{1}{n}\sum_i x_i = 14/6 \approx 2{,}33$, còn median là 1. Một đỉnh kéo mean khỏi phần đông. Nhưng median không luôn “đúng hơn”: nếu loss là sai lệch tuyệt đối, median là đại lượng cực tiểu hóa nó; nếu loss là sai số bình phương, mean mới là đại lượng ấy; nếu chi phí lưu trữ tăng tuyến tính theo byte, tổng (tức mean nhân $n$) mới là thứ phải trả.

Phương sai quần thể là $\sigma^2 = E[(X - \mu)^2]$. Phương sai mẫu thường dùng $s^2 = \frac{1}{n-1}\sum_i (x_i - \bar{x})^2$. Mean và độ lệch chuẩn cùng đơn vị với $X$; phương sai có đơn vị bình phương. Báo cáo trộn phương sai quần thể với phương sai mẫu sẽ cho một con số trông chính xác nhưng không cùng đại lượng.

Median là quantile bậc 0,5. Có thể định nghĩa $Q(q) = \inf\{x : F(x) \ge q\}$, tức giá trị nhỏ nhất mà tại đó CDF đã đạt $q$. Trên mẫu hữu hạn, implementation phải khai báo quy ước nội suy. P95 và P99 phụ thuộc cỡ mẫu, giá trị trùng, dữ liệu thiếu, trọng số, cửa sổ và phương pháp quantile.

Lab đầu tiên cũng tóm tắt một mẫu độ trễ bịa gồm 16 điểm, đơn vị millisecond: 1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 7, 8, 9, 10, 60.

Script dùng nội suy tuyến tính, và mọi số quantile dưới đây theo đúng quy ước này:

~~~pseudocode
quantile(x, q):
    s = sắp_tăng(x)                    # chỉ số từ 0
    vị_trí = (n − 1) × q
    lo = làm_tròn_xuống(vị_trí);  hi = làm_tròn_lên(vị_trí)
    trả s[lo] + (vị_trí − lo) × (s[hi] − s[lo])
mean = tổng(x) / n
~~~

Kết quả: mean 8,125, median 4,5, p90 9,5, p95 22,5, p99 52,5. Theo định nghĩa $\inf$ ở trên, median của chính mẫu này là 4 chứ không phải 4,5, vì đã có 8 trên 16 điểm không vượt quá 4. Giá trị 60 kéo mean lên gần gấp đôi median. Với 16 điểm, p95 và p99 chỉ là nội suy giữa 10 và 60: vị trí $15 \times 0{,}95 = 14{,}25$ cho $10 + 0{,}25 \times 50 = 22{,}5$, vị trí $14{,}85$ cho $10 + 0{,}85 \times 50 = 52{,}5$. Không request nào trong mẫu mất 22,5 hay 52,5 ms, và đổi đúng một điểm cuối là đổi cả hai số.

“60 là outlier,” Minh nói, ý là một giá trị nằm xa phần còn lại.

“60 là một giá trị ở đuôi của mẫu tự đặt,” Linh sửa. “Gọi nó là tấn công thì cần bằng chứng khác. Nó có thể là batch job, timeout, sensor đếm trùng, hay một quần thể khác lẫn vào.”

## Robust không có nghĩa là xóa điều khó chịu

Median, IQR (khoảng tứ phân vị) và MAD (median của độ lệch tuyệt đối so với median) thường ít nhạy với vài giá trị cực đoan hơn mean và phương sai. $\mathrm{IQR} = Q_3 - Q_1$; $\mathrm{MAD} = \mathrm{median}(|x_i - \mathrm{median}(X)|)$. Robust z-score có thể viết $z_r = (x - \mathrm{median})/(c \cdot \mathrm{MAD})$, trong đó hằng số $c$ phải được khai báo; $c \approx 1{,}4826$ làm MAD xấp xỉ độ lệch chuẩn khi dữ liệu gần chuẩn. Phần script dùng để so hai thước đo:

~~~pseudocode
sd = căn_bậc_hai( tổng (x_i − mean)^2 / (n − 1) )      # độ lệch chuẩn mẫu
z(v) = (v − mean) / sd
med = quantile(x, 0,5)
MAD = quantile([ |x_i − med| ], 0,5)
IQR = quantile(x, 0,75) − quantile(x, 0,25)
z_robust(v) = (v − med) / (1,4826 × MAD)          # MAD = 0: dừng, ghi trạng thái
~~~

Nam, người đã quen đặt alert theo z-score trên dashboard hạ tầng, đoán trước khi tôi mở phần còn lại của đầu ra: “Điểm 60 nằm xa thế thì z cổ điển phải cỡ mười mấy.”

Đầu ra trả lời:

| Đại lượng | Đủ 16 điểm | Bỏ điểm 60 |
|---|---:|---:|
| Mean | 8,125 | 4,67 |
| Độ lệch chuẩn mẫu | 14,10 | 2,85 |
| Median | 4,5 | 4 |

| Trên 16 điểm | $z$ cổ điển | Robust $z$ |
|---|---:|---:|
| Điểm 60 | 3,68 | 14,97 |
| Điểm 10 | 0,13 | 1,48 |

Với quy ước nội suy của lab, $Q_1 = 2{,}75$, $Q_3 = 7{,}25$, IQR = 4,5 và MAD = 2,5. Một điểm đã tự thổi phồng thước đo dùng để phát hiện nó. Hiện tượng đó gọi là masking.

“Masking thật,” Nam nói, gạch chữ “mười mấy” trên giấy của mình rồi viết lại bên cột robust. “Tôi đoán đúng con số, sai công thức.”

Điểm 10 cho thấy mặt kia. Mẫu số của robust $z$ là $1{,}4826 \times 2{,}5 \approx 3{,}71$, nhỏ hơn nhiều so với 14,10, nên một điểm khá bình thường cũng trông “xa” hơn. Ngưỡng mượn từ $z$ cổ điển không dùng lại được. Nếu MAD bằng 0, chẳng hạn khi hơn nửa mẫu trùng một giá trị, pipeline phải có chính sách riêng; không được chia cho 0 rồi lặng lẽ cắt giá trị.

Winsorization thay các giá trị vượt biên bằng giá trị biên; trimming loại một phần quan sát. Cả hai đều đổi đại lượng được ước lượng và có thể che mất tín hiệu, nên báo cáo phải ghi quy tắc, phạm vi fit và tỷ lệ bị tác động. RobustScaler của scikit-learn dùng ước lượng robust hơn cho tâm và độ trải, mặc định là median và IQR; quantile transform dựa trên thứ hạng, ít chịu ảnh hưởng của outlier hơn nhưng làm méo khoảng cách và tương quan. Thư viện mô tả phép biến đổi, không chọn chính sách cho AEGIS.

“Vậy dashboard đang hiện độ trễ trung bình,” Nam nói, “tôi đặt thêm median và p95 cạnh nó, ghi luôn quy ước quantile.”

Robust cũng không phải áo giáp trước ô nhiễm có chủ đích kiểu chậm và ít một (low-and-slow), trước concept drift (quan hệ trong dữ liệu đổi theo thời gian) hay trước hỗn hợp quần thể thay đổi. Kẻ tấn công kiên nhẫn có thể đẩy median đi dần. Với thực thể có lưu lượng rất khác nhau, tóm tắt có trọng số và không trọng số trả lời hai câu hỏi khác nhau.

Hai lab chính sáng nay đều chạy bằng thư viện chuẩn, không mạng, trên số tự đặt, và chạy lại cho đầu ra giống từng byte. Các phép kiểm nội bộ của chúng yếu theo một cách cần nói thẳng: posterior theo Bayes khớp với PPV đếm từ bảng, mà cả hai cùng suy ra từ ba tham số chúng tôi đặt. Sự khớp ấy bắt lỗi số học, không kiểm được tham số.

## Expected value: trung bình của mất mát

Huy đặt hai tấm thẻ lên bàn. Trên thẻ là hai điểm vận hành, tức hai cách đặt ngưỡng chưa có thật. Thẻ A đưa 40 dòng mỗi ngày vào review và kỳ vọng bỏ sót một trường hợp thật. Thẻ B đưa 15 dòng nhưng kỳ vọng bỏ sót ba. Cả hai thẻ đều là số anh tự đặt.

“Chọn cái nào?” anh hỏi.

“Chưa đủ thông tin. Ta cần loss.”

Với outcome rời rạc, $E[X] = \sum_x x\,P(X = x)$. Với hành động $a$ và outcome $Y$, loss kỳ vọng là $E[L(a, Y) \mid \text{thông tin hiện có}]$. Loss là cái giá phải trả cho một cặp hành động và kết cục, có thể gồm phút analyst, độ trễ, cô lập nhầm, leo thang và tác động của một lần bỏ sót.

Tôi viết lên bảng: giả sử mỗi dòng tốn 6 phút analyst, và gọi $M$ là chi phí một lần bỏ sót quy ra phút. Khi đó loss kỳ vọng của A là $40 \times 6 + 1 \cdot M = 240 + M$, của B là $15 \times 6 + 3M = 90 + 3M$. A tốt hơn khi và chỉ khi $240 + M < 90 + 3M$, tức $M > 75$.

Huy bật cười. “Bảy mươi lăm phút. Một lần bỏ sót xuất dữ liệu mà chỉ đáng hơn một tiếng của analyst thì tôi không biết ai dám ký.”

“Chính vì thế con số $M$ không phải của tôi hay của anh,” tôi nói. “Nó là chính sách. Anh Tuấn là người phải viết nó ra.”

Tính tuyến tính của kỳ vọng, $E[aX + bY] = aE[X] + bE[Y]$, vẫn đúng khi $X$ và $Y$ phụ thuộc nhau. Nhưng kỳ vọng có thể che rủi ro ở đuôi: hàng đợi trung bình 40 dòng không nói gì về ngày có 400 dòng, và một nhóm nhỏ chịu loss rất lớn có thể biến mất trong trung bình.

Ngưỡng, nếu sau này có, là một điểm vận hành trên phân phối score cộng với một chính sách quyết định. Nó không phải thuộc tính tự nhiên của distance, mean hay percentile. Mỗi ứng viên phải đi kèm số dòng review dự kiến, số hàng chưa xác định, độ trễ, giả định về báo nhầm và bỏ sót, người sở hữu và đường quay lui. Khi chưa có loss hay capacity baseline, trạng thái đúng là `needs_definition`.

## Khi mẫu số thay đổi câu chuyện

Minh dựng ngay một bảng 200 session, toàn số giả định, không dính gì tới 47 lần đăng nhập của vụ. Có 12 session mang tín hiệu. Nam gạch các bản ghi `late`, Phương tách các thực thể chưa resolve, Linh tách các hàng chưa ai xem:

| Mẫu số | Số session | Có tín hiệu | Tỷ lệ |
|---|---:|---:|---:|
| Đã quan sát | 200 | 12 | 6,0% |
| Khả dụng tại mốc cắt | 180 | 12 | 6,7% |
| Thực thể đã resolve | 150 | 12 | 8,0% |
| Đã được analyst xem | 40 | 12 | 30,0% |

Bảng cố ý giữ đủ 12 tín hiệu qua mọi bước; dữ liệu thật không hứa điều đó, và nếu tử số rơi theo thì tỷ lệ có thể đi xuống. Dòng cuối cao vọt vì trong bảng này analyst xem mọi session có tín hiệu trước, rồi chỉ xem thêm 28 session khác. Cả cột tỷ lệ là $P(B)$, chưa phải base rate của $A$.

“Tỷ lệ có tín hiệu đổi vì hành vi đổi à?” Minh hỏi.

“Chưa biết,” Linh nói. “Có thể chỉ vì quần thể đổi.”

Base rate luôn gắn với đơn vị đích và mẫu số. Tỷ lệ trên lần đăng nhập khác tỷ lệ trên entity-window; tỷ lệ trên alert khác tỷ lệ trên incident. Chọn mẫu theo alert rồi dùng alert làm mẫu số để ước lượng prevalence incident là selection bias, tức lệch do cách chọn mẫu. Nhãn do analyst review có độ phủ, độ trễ, bất đồng và trôi chính sách.

Sommer và Paxson nêu những chỗ làm phát hiện xâm nhập khó hơn nhiều bài toán machine learning khác: lỗi rất đắt, thiếu dữ liệu huấn luyện, khoảng cách giữa một điểm lệch và điều người vận hành cần làm, lưu lượng biến thiên rất lớn, và đánh giá khó làm cho đúng. Đó là giới hạn cho cách suy luận, không phải bằng chứng rằng mọi hệ thống đều thất bại.

Tôi yêu cầu Minh viết denominator ledger, một sổ ghi mẫu số: đơn vị đích, quần thể, giả định base rate, khả dụng, cách chọn mẫu, trôi, khối lượng công việc. Nam thêm watermark, mốc mà pipeline coi là đã nhận đủ dữ liệu tới đó. Phương thêm namespace và phiên bản ánh xạ thực thể. Huy thêm đã review, cách ly, “chưa xác định” và `late`.

## Dòng 8,4 còn sáu đường đi

Trên bảng, nhóm ghi sáu nhánh cho dòng 8,4, mỗi nhánh một phép phân biệt và một người nhận:

| Nhánh | Phép phân biệt | Kết quả sẽ ủng hộ nó | Người nhận |
|---|---|---|---|
| P1: hành vi đổi thật | so CDF thực nghiệm theo thời gian và theo thực thể, giữ nguyên phép biến đổi | độ lệch còn nguyên qua các lát cắt | Linh |
| P2: chỉ do thang đo, covariance hay một đỉnh | đổi scaler, bỏ từng feature | 8,4 sụp khi bỏ hay co một trục | Linh |
| P3: base rate thấp làm PPV thấp | đếm bảng bốn ô trên các đơn vị đã được xét | phần lớn dòng có tín hiệu hóa ra không có $A$ | Huy |
| P4: mẫu số, độ phủ hay thực thể | đếm lại qua từng bước, tách unresolved, conflicted, late | tỷ lệ đổi theo mẫu số khi dữ liệu thô không đổi | Minh, Phương |
| P5: cohort, cửa sổ, chính sách nhãn dịch chuyển | replay theo mốc cắt với từng phiên bản | kết quả đổi theo phiên bản hay cửa sổ | Nam |
| P6: đọc score thành chắc chắn, quên khối lượng việc | bảng quyết định cho từng điểm vận hành | số dòng review vượt sức hoặc lựa chọn đổi theo loss | Huy |

Huy chỉ vào P3. “Chưa có nhãn thì tôi đếm bằng gì?” “Chưa đếm được,” tôi đáp. “Vì thế nó còn là việc phải làm.”

Không phép kiểm nào tự đóng một nhánh; nó chỉ dời niềm tin dưới điều kiện đã công bố. Cho tới khi có đầu ra được lưu lại, mỗi dòng là một việc được giao chứ chưa phải một quan sát.

## Từ score đến probability là một bước riêng

Minh trỏ vào một hàm sigmoid trong notebook cũ. “Nếu score được map vào khoảng 0 đến 1 thì thành probability chưa?”

“Không tự động.”

Sigmoid là hàm nén một số thực bất kỳ vào khoảng từ 0 đến 1. Một score, thứ hạng hay distance có thể được biến đổi như vậy mà không có ngữ nghĩa xác suất. Một mô hình hiệu chỉnh tốt thì trong nhóm được nó gán khoảng 0,8, khoảng 80% thật sự thuộc lớp dương. Nếu 100 dòng được gán 0,8 mà chỉ 30 dòng là thật, con số 0,8 đang nói sai. Muốn gọi là probability phải có đích và horizon, quần thể tham chiếu, quy trình hiệu chỉnh trên tập tách khỏi tập fit, chia theo thời gian và thực thể, phân tích reliability và độ bất định, và theo dõi trôi. Hiệu chỉnh tốt trên quần thể cũ có thể sai khi base rate hoặc chính sách chọn mẫu đổi; dạng odds vừa cho thấy vì sao: đổi prior odds là đổi posterior, dù LR giữ nguyên.

Vì vậy dashboard mới của Minh có nhiều cột hơn: `signal`, `population`, `base_rate_assumption`, `availability_status`, `entity_status`, `denominator`, `posterior_assumption`, `workload_estimate`, `disposition`, `not_run`. Cột `posterior_assumption` nói phép tính phụ thuộc vào giả định nào. Cột `not_run` nói phép kiểm nào chưa có kết quả, chứ không nói “không có rủi ro”.

## Cột 8,4 được trả về đúng kích thước

Minh xóa dòng *P nguy hiểm = 0,8?* và thay bằng:

```text
signal=distance 8.4 (metric và tập tham chiếu chưa ghi)
population=undefined
base_rate_assumption=none
availability_status=undetermined
entity_status=unresolved
denominator=undefined
posterior_assumption=not_defined
workload_estimate=none
disposition=needs_definition
not_run=P1..P6
```

“Vậy distance không vô dụng?” cậu hỏi.

“Không. Nó hữu ích khi câu hỏi của nó rõ: khoảng cách giữa những biểu diễn nào, trong reference nào, với mốc cắt và trạng thái chất lượng nào. Xác suất cũng cần đủ từng ấy thứ, thêm đơn vị, mẫu số và tỷ lệ nền.”

AEGIS vẫn chỉ đọc: buổi này chưa cho phép ngưỡng, cảnh báo, phản ứng hay chấp nhận rủi ro nào. Tôi ghi thêm vào ADR một dòng chờ anh Tuấn: giá trị $M$ của một lần bỏ sót là quyết định của người chấp nhận rủi ro, không phải của người viết công thức.

Cuối buổi chiều Phương mở hộp thư lần nữa. Không có gì từ chủ tác vụ, dịch vụ báo cáo cũng chưa gửi metadata export. Minh nhìn dòng ledger về `WS-0417` một lúc lâu rồi không sửa chữ nào.

“Em vẫn chưa có con số nào để sửa,” cậu nói.

“Vì chưa có bằng chứng mới,” tôi đáp. “Để trống là đúng.”

Tôi viết dòng cuối dưới bảng:

> Trước khi hỏi “tín hiệu này có xác suất gì?”, hãy hỏi “xác suất của điều gì, trên những đơn vị nào, trong mẫu số nào, tại thời điểm nào, với cái giá nào nếu sai?”

“Còn một câu,” Nam nói, tay vẫn cầm bút. “Khi nhiều feature cùng lên tiếng, làm sao biết cái nào mang thông tin mới, cái nào chỉ lặp lại?”
