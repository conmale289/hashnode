---
title: "Chương 17: Khoảng tin cậy khi mô hình nói "chưa chắc""
datePublished: 2026-12-14T09:24:04.997Z
cuid: cmxn2fsb9000208k09lgt39re
slug: ai-for-cybersecurity-son-45ch-v4-ch017
tags: ai, machine-learning, cybersecurity

---

Sáng thứ Sáu, 15/5, Minh mang câu hỏi cuối buổi hôm trước trở lại, kèm câu trả lời của cậu. Trên màn hình là một dòng cậu muốn hiện cho analyst:

```text
điểm thô 0,05 | sau isotonic 0,02 | khoảng 95%: 0,0102 đến 0,0390
```

“Đây là cách mô hình nói chưa chắc,” cậu nói. “Dòng này có từ 1 đến gần 4% là tấn công.”

Huy đọc chậm từng số. “Bảng ấy có bốn trăm dòng điểm 0,05. Cả bốn trăm đều hiện đúng câu này?”

“Vâng.”

“Vậy khoảng ấy tính cho cái gì?” tôi hỏi.

Minh ngừng một chút. “Cho tỷ lệ 8 trên 400 của tập hiệu chuẩn.” Cậu tự thử tiếp: giữ tỷ lệ 2% nhưng giả sử đếm được 800 trên 40.000, khoảng Wilson co lại còn 0,0187 đến 0,0214.

“Dữ liệu nhiều gấp trăm, khoảng hẹp đi,” Linh nói. “Còn dòng analyst đang mở vẫn hoặc là tấn công, hoặc không. Khoảng của cậu chắc hơn về tỷ lệ của nhóm, chưa nói thêm gì về dòng này.”

Phương nhắc một điều nữa: bảng 8 trên 400 là số tự đặt. Trên dữ liệu của ta chưa hiệu chuẩn gì, và cột nhãn vẫn chưa có dòng dương nào được xác nhận. Minh ghi vào góc slide: *mọi số hôm nay là số dựng*.

“Thứ tôi muốn giới thiệu đổi câu hỏi,” tôi nói. “Thay vì gắn một khoảng quanh một tỷ lệ, ta trả về danh sách nhãn chưa loại được. Chọn trước một mức sai $\alpha$; danh sách dựng đúng quy trình sẽ chứa nhãn thật với xác suất ít nhất $1-\alpha$, với điều kiện điểm mới và dữ liệu calibration hoán đổi được cho nhau.”

Linh đẩy ghế lại gần. “Điều kiện đó là *exchangeability*, tính trao đổi được: hoán vị thứ tự các mẫu không làm đổi phân phối đồng thời của chúng. Log phiên làm việc theo thời gian rất dễ phá nó.”

Danh sách ấy gọi là **tập dự đoán** (prediction set), và tỷ lệ nó chứa nhãn thật gọi là **độ phủ** (coverage). Minh hỏi có phải đó là một khoảng tin cậy kiểu mới. “Không,” tôi đáp. “Thứ mô hình trả ra hôm nay là tập dự đoán, không phải khoảng tin cậy. Khoảng Wilson bao quanh một tỷ lệ; tập này liệt kê nhãn cho một dòng.”

## Từ một con số sang một tập nhãn

Tôi viết ký hiệu ra bảng trắng. Mô hình phân loại cho một đầu vào $x$ một vector $\hat p(\cdot \mid x)$ trên các nhãn. Bài tập này dùng ba nhãn: `benign`, `brute_force`, `lateral_movement` (đi ngang từ máy này sang máy khác trong mạng). Softmax, phép đổi ba điểm số thành ba số không âm có tổng bằng 1, cho ra thứ người ta hay gọi là xác suất. Hôm qua ta đã thấy một điểm thô 0,80 ứng với tỷ lệ dương 0,45 trên bảng dựng sẵn: hình dạng từ 0 đến 1 không tự bảo đảm tần suất.

Minh hỏi: “Vậy hiệu chuẩn và conformal khác nhau ở đâu?”

“Hiệu chuẩn sửa ánh xạ từ điểm sang xác suất, và vẫn trả về một con số cho mỗi dòng. Conformal không cố đoán xác suất cho dòng nào. Nó dựng một *tập* các nhãn còn được giữ lại, sao cho tính trên nhiều dòng, tập chứa nhãn thật với tỷ lệ đã chọn trước.”

Nam nhìn sang. “Tức là đầu ra không còn là một nhãn. Có thể là hai nhãn, ba nhãn, hoặc không nhãn nào.”

“Đúng,” tôi đáp. “Và Huy là người trả giá cho những tập dài.”

## Split conformal, từng bước

**Split conformal** là bản tách dữ liệu của phương pháp: một phần để huấn luyện, một phần riêng gọi là tập calibration (tập hiệu chuẩn) để đặt ngưỡng, và một phần kiểm tra không ai được nhìn khi làm hai việc trước.

Thứ nhất, chia dữ liệu có nhãn thành tập huấn luyện $\mathcal{D}_{\text{train}}$ và tập calibration $\mathcal{D}_{\text{cal}}$, rồi huấn luyện mô hình chỉ trên phần đầu. Với mỗi mẫu calibration $(x_i, y_i)$, tính một *điểm không tương hợp* (nonconformity score), số đo nhãn thật “lạc” tới đâu so với điều mô hình nói:

$$s_i = 1 - \hat p(y_i \mid x_i).$$

Điểm này lớn khi mô hình gán xác suất thấp cho nhãn thật, và ngưỡng $\hat q$ sẽ là phần tử thứ $\lceil (n+1)(1-\alpha) \rceil$ của các $s_i$ sắp tăng dần, với $n = |\mathcal{D}_{\text{cal}}|$. Ký hiệu $\lceil\cdot\rceil$ là làm tròn lên.

Thứ hai, chọn $\alpha$ trước khi nhìn kết quả và lấy ngưỡng theo công thức ấy. Chọn $\alpha$ sau khi xem tập kiểm tra là chỉnh đề cho vừa đáp án.

Thứ ba, với một điểm mới $x$, tập dự đoán là

$$C(x) = \{\, y : 1 - \hat p(y \mid x) \le \hat q \,\}.$$

Nếu dữ liệu mới và dữ liệu calibration trao đổi được, thì $\Pr\big(y \in C(x)\big) \ge 1 - \alpha$. Đây là kết quả hữu hạn mẫu, không cần giả định mô hình đúng. Điều phải giữ là mô hình đã cố định trước khi nhìn tập calibration.

```text
[huấn luyện]  -> mô hình (cố định từ đây)
[calibration] -> các s_i -> q_hat        (alpha chọn trước)
dòng mới x    -> giữ nhãn y nếu 1 - p_hat(y|x) <= q_hat
[kiểm tra]    -> đếm: nhãn thật nằm trong tập bao nhiêu lần
```

Minh dừng bút. “Vì sao lại đúng? Trông như phép màu.”

“Chỉ là đếm thứ hạng,” tôi nói. “Giả sử có $n$ điểm calibration và một điểm mới, tất cả trao đổi được, không trùng nhau. Khi đó thứ hạng của điểm mới trong $n+1$ giá trị có thể là bất kỳ số nào từ 1 đến $n+1$ với xác suất bằng nhau. Nhãn thật được giữ đúng khi điểm của nó không vượt giá trị thứ $k$ của tập calibration, tức là khi thứ hạng của nó không quá $k$. Xác suất ấy bằng

$$\frac{k}{n+1}, \qquad k = \lceil (n+1)(1-\alpha) \rceil,$$

và vì $k \ge (n+1)(1-\alpha)$ nên nó không nhỏ hơn $1-\alpha$. Điểm trùng nhau chỉ làm tập rộng thêm, không làm mất chiều “ít nhất”. Lập luận không dùng gì về mô hình, nhưng dùng hết vào giả định các thứ hạng đều như nhau. Mất giả định ấy là mất cả chứng minh.”

## Tính tay trên chín điểm

Để không ai phải tin công thức, tôi viết chín điểm calibration bịa đã sắp xếp:

0,04; 0,09; 0,13; 0,20; 0,27; 0,35; 0,52; 0,68; 0,81.

Với $\alpha = 0{,}2$: $k = \lceil 10 \cdot 0{,}8 \rceil = 8$, giá trị thứ tám là $\hat q = 0{,}68$. Với $\alpha = 0{,}1$: $k = 9$, $\hat q = 0{,}81$. Với $\alpha = 0{,}05$: $k = \lceil 9{,}5 \rceil = 10$, lớn hơn 9, không có phần tử thứ mười, nên $\hat q$ là vô cực.

Ở $\alpha = 0{,}2$, một nhãn được giữ khi $1-\hat p \le 0{,}68$, tức $\hat p \ge 0{,}32$. Minh làm từng dòng:

| Điểm | benign; brute_force; lateral | Tập dự đoán |
|---|---|---|
| x1 | 0,55; 0,37; 0,08 | benign, brute_force |
| x2 | 0,90; 0,07; 0,03 | benign |
| x3 | 0,40; 0,31; 0,29 | benign |
| x4 | 0,34; 0,33; 0,33 | cả ba nhãn |
| x5 | 0,30; 0,30; 0,40 | lateral_movement |

Huy chỉ vào x3 và x4. “Hai dòng này mô hình đều lưỡng lự. Một dòng ra một nhãn, dòng kia ra ba. Tôi phải hiểu sao?”

“Ngưỡng cắt cứng ở 0,32,” Linh đáp. “x3 có hai nhãn hụt đúng một chút. Tập một nhãn không có nghĩa là mô hình chắc. Nó chỉ có nghĩa là hai nhãn kia rơi dưới vạch.”

Ngưỡng cũng có thể loại hết nhãn, nhưng không ở vạch 0,32: ba số có tổng bằng 1 luôn có một số từ một phần ba trở lên. Muốn thấy tập rỗng phải có vạch cao hơn.

Minh viết lại công thức, rồi dừng ở chữ “không cần giả định mô hình đúng”. “Vậy nó không cần mô hình tốt?”

“Không cần đúng để giữ coverage, nhưng cần có ích để tập dùng được. Nếu $\hat p$ tệ, tập $C(x)$ sẽ rộng: mô hình phải liệt kê nhiều nhãn để giữ coverage. Lời hứa coverage không biến một mô hình kém thành mô hình tốt; nó đẩy cái kém ra thành độ rộng của tập.”

## Đoạn mã và chuyện mẫu hiếm

“Để em viết,” Minh nói. Cậu gõ phần lõi trước rồi xoay màn hình cho Linh soát:

```python
import math

def conformal_threshold(cal_scores, alpha):
    # cal_scores: danh sách s_i = 1 - p_hat(y_i | x_i) trên tập calibration
    n = len(cal_scores)
    k = math.ceil((n + 1) * (1 - alpha) - 1e-9)  # trừ sai số dấu phẩy động
    if k > n:
        return math.inf  # không đủ mẫu: mọi nhãn đều được giữ
    return sorted(cal_scores)[k - 1]

def prediction_set(p_hat_row, q_hat):
    # p_hat_row: dict {nhãn: xác suất}; trả về tập nhãn có s <= q_hat
    return {y for y, p in p_hat_row.items() if 1.0 - p <= q_hat}
```

Linh chỉ vào dòng `if k > n`. “Nếu n quá nhỏ, ta không thể chọn ngưỡng hữu hạn. Với α = 0,01 mà chỉ có năm mươi mẫu calibration, $(n+1)(1-\alpha) = 50{,}49$, làm tròn lên là 51, vượt n. Khi đó ngưỡng là vô cực và tập dự đoán chứa mọi nhãn. Trung thực, nhưng vô dụng.”

Giải điều kiện $k \le n$ cho thấy cần $n \ge 1/\alpha - 1$: ít nhất 9 mẫu cho $\alpha = 0{,}1$, 19 mẫu cho 0,05 và 99 mẫu cho 0,01. Đó mới là mức để ngưỡng tồn tại, chưa phải mức để nó ổn định.

“Tức là với log bảo mật hiếm, ta cần đếm số mẫu theo từng lớp, không chỉ tổng,” Minh nói.

## Thí nghiệm: trung bình đạt, lớp hiếm hụt

Huy hỏi ngay: “Vậy với α = 0,1, trung bình mỗi cảnh báo có mấy nhãn? Và trong số tấn công thật, bao nhiêu nằm trong tập?”

“Em dựng một thế giới bịa để đo,” Minh nói. Cậu viết tiếp, chỉ dùng thư viện chuẩn, không đọc log nào. Mỗi dòng là ba số nhiễu chuẩn; số ứng với lớp thật được cộng thêm một lượng tín hiệu; softmax trên ba số đóng vai mô hình. Dòng `giả_dạng` là cậu tự thêm: “Kẻ đi ngang sẽ cố trông giống người thường.”

```text
sinh_dòng(tỷ_lệ_lớp, tín_hiệu, giả_dạng):
    y = bốc một lớp theo tỷ_lệ_lớp    # benign, brute, lateral
    k = y
    nếu y = lateral và bốc trong [0,1) < giả_dạng: k = benign
    z = ba số chuẩn N(0,1); z[k] += tín_hiệu[k]
    trả về (đổi_thành_xác_suất(z), y)
gốc: tỷ_lệ_lớp (0,80; 0,15; 0,05), tín_hiệu (3,0; 2,5; 1,0)
     giả_dạng 0
một bộ sinh ngẫu nhiên seed 1701: cal 2000 dòng, rồi test 20000 dòng
q = conformal_threshold(điểm của cal, 0.1)
đo trên test: coverage chung và theo lớp, cỡ tập
theo lớp: q_c = conformal_threshold(điểm của cal có y = c, 0.1)
mô hình yếu (seed 1702): tín_hiệu chia đôi, cal và test mới
đổi thế giới (giữ q): một bộ sinh seed 1703 dùng chung;
    mỗi lần 20000 dòng, chỉ đổi một tham số so với gốc:
    (a) tỷ_lệ_lớp (0,60; 0,15; 0,25)
    (b) tín_hiệu (3,0; 0,8; 1,0)
    (c) giả_dạng 1
rút lại: một kho 20000 dòng (seed 1704); với n = 50 và 1000:
    khởi tạo một bộ sinh seed 1800+n, rồi lặp 200 lần:
        rút cal mới n dòng, tính q, đo phần kho được phủ
```

“Đoán trước đi,” tôi bảo. “Lateral được phủ bao nhiêu?” Minh nghĩ một lát. “Nó khó hơn, chắc tụt còn tám mươi lăm phần trăm. Lời hứa là chín mươi mà.” Rồi cậu chạy. Calibration có 1599 dòng benign, 306 brute_force và 95 lateral_movement.

Ngưỡng tính được là 0,458. Coverage chung 0,905, đúng như mong đợi. Số nhãn trung bình 0,931: 93,1% tập có một nhãn, 6,9% rỗng, không tập nào có hai nhãn. Rồi tách theo lớp: benign 0,939, brute_force 0,87, lateral_movement 0,469.

Minh nhẩm lại con số tám mươi lăm mình vừa đoán. Phòng im một lúc. “Hơn một nửa số lateral bị bỏ ngoài tập,” Huy nói, “mà dòng coverage chung vẫn báo chín mươi phần trăm.”

Không có gì sai trong phép tính. Bảo đảm là *biên*: trung bình trên toàn bộ phân phối, và lớp chiếm 5% gần như không kéo được trung bình. Nó cũng không phải bảo đảm *có điều kiện*, tức $1-\alpha$ cho riêng một đầu vào $x$ đang mở; loại bảo đảm ấy nói chung không đạt được nếu không thêm giả định.

“Vậy em tính ngưỡng riêng cho từng lớp,” Minh nói. Với mỗi nhãn $c$, cậu lấy các $s_i$ của riêng những mẫu có $y_i = c$, tính $\hat q_c$, và giữ nhãn $c$ khi $1 - \hat p(c \mid x) \le \hat q_c$. Linh gật: đó là conformal theo lớp, và coverage khi đó được hứa *trong từng lớp*, với cùng điều kiện trao đổi được bên trong lớp. Trên cùng dữ liệu, ba ngưỡng là 0,384; 0,548 và 0,84. Coverage theo lớp thành 0,903; 0,917 và 0,921. Số nhãn trung bình tăng lên 1,074, với 9,6% tập có hai nhãn và 2,2% còn rỗng.

Huy hỏi thêm: bao nhiêu dòng sẽ mang nhãn lateral trong tập, vì đó là dòng anh phải xem. Script chính chưa đếm số ấy. Minh viết thêm một script thứ hai, gọi lại đúng các hàm và seed cũ, đếm việc đó và vài phép tính mà Linh sẽ hỏi tới:

```text
với ngưỡng chung và ngưỡng theo lớp, trên test (seed 1701):
    đếm phần dòng có lateral trong tập
điểm_aps(p, y): cộng p từ lớn tới nhỏ, dừng khi vừa cộng y
    q từ cal, tập = {nhãn: điểm_aps(p, nhãn) <= q}
    biến thể "thêm một": giữ nhãn đến khi tổng chạm q, kể cả nó
luật Beta: l = floor((n+1)*0,1); đọc Beta(n+1-l, l)
phân vị có trọng số: xếp s tăng dần, cộng dồn w_i,
    chia cho (tổng w_i + w của dòng mới), dừng khi >= 1 - alpha
```

Kết quả đếm: dùng ngưỡng chung, 3,1% tập có lateral_movement; dùng ngưỡng theo lớp, 19,1%, trong khi lớp thật chỉ chiếm 4,9% tập kiểm tra. Nếu lớp lateral không có mẫu calibration nào thì ngưỡng là vô cực và 100% tập chứa nó.

“Cái giá là thêm nhiều dòng phải xem,” tôi nói với Huy, “và lớp hiếm quyết định ta cần bao nhiêu dữ liệu. 95 mẫu lateral đủ cho α = 0,1. Với α = 0,01, lớp ấy cần ít nhất 99.”

Đoạn mô hình yếu của script kiểm điều tôi nói lúc nãy: giảm mọi tín hiệu còn một nửa rồi calibrate lại. Coverage vẫn 0,901, nhưng số nhãn trung bình lên 1,504, 42,1% tập có hai nhãn và 4,2% có đủ ba. Lời hứa được giữ bằng cách nói “có thể là một trong hai” thường xuyên hơn.

Huy muốn biết vì sao ngưỡng chung bỏ lateral. Linh đổi ba ngưỡng thành vạch xác suất. $\hat q_c = 0{,}84$ nghĩa là lateral_movement được giữ khi $\hat p \ge 0{,}16$, còn ngưỡng chung 0,458 đòi $\hat p \ge 0{,}542$. Tín hiệu của lateral yếu nhất, nên mô hình ít khi cho nó con số lớn như vậy, trong khi ngưỡng chung chủ yếu do benign đông đảo quyết định. Ngưỡng theo lớp hạ vạch cho lớp khó và nâng vạch cho benign: $\hat q = 0{,}384$, tức $\hat p \ge 0{,}616$. Vạch 0,542 cũng là chỗ tập rỗng hiện ra: dòng x3 (0,40; 0,31; 0,29) không còn nhãn nào. Tập rỗng không có nghĩa là “an toàn”; nó nói không nhãn nào đạt mức mà nhãn thật thường đạt trên calibration, và quy trình phải ghi sẵn ai nhận dòng đó.

Linh đề nghị thử một hàm điểm khác, **APS** (adaptive prediction sets): cộng xác suất từ lớn tới nhỏ cho đến khi gặp nhãn đang xét, lấy tổng ấy làm $s$. Với x3, ba nhãn có điểm 0,40; 0,71 và 1,00. Trên thế giới bịa, ngưỡng APS là 0,977, nên x3 giữ benign và brute_force thay vì rỗng. Toàn tập kiểm tra: coverage 0,901, trung bình 1,467 nhãn, 8,6% tập vẫn rỗng, lateral được phủ 0,869. Biến thể “thêm một” để tránh tập rỗng thì phủ 1,000 nhưng trung bình 2,467 nhãn. Nó phủ dư vì không ngẫu nhiên hóa: nhãn vắt qua vạch lúc nào cũng được giữ, thay vì giữ theo một phép bốc thăm có xác suất vừa đủ. Hàm điểm không đổi lời hứa biên; nó đổi cách tập dài ra, và Huy trả tiền cho phần đó.

Minh hỏi sao không chia tiếp theo từng máy, từng phòng ban, từng giờ. “Được,” Linh nói, “nhưng mỗi ô cần mẫu của riêng nó. Ba lớp nhân hai mươi nguồn log là sáu mươi ngưỡng, và phần lớn ô lateral sẽ có không đủ chín mẫu.” Phân nhóm mịn hơn thì lời hứa sát với người dùng hơn, còn ngưỡng thì nhảy theo vài dòng dữ liệu hoặc thành vô cực. Nhóm nào được hứa riêng phải được chọn trước theo quyết định mà nó phục vụ, không phải sau khi thấy ô nào đẹp.

## Một ngưỡng, nhiều tập calibration

Nam hỏi điều ít ai hỏi. “Nếu tuần khác ta lấy một tập calibration khác, con số 90% có đứng yên không?”

“Không hẳn,” Linh đáp. Xác suất trong công thức tính trung bình trên cả cách rút tập calibration. Khi đã cầm một tập cụ thể, coverage của riêng nó có thể cao hoặc thấp hơn. Đoạn “rút lại” của script làm đúng việc đó: 200 tập calibration từ cùng thế giới bịa, mỗi ngưỡng đo trên một kho 20 000 dòng. Với 50 mẫu mỗi tập, coverage chạy từ 0,70 đến 0,976, trung bình 0,904, và 8,5% số lần dưới 0,85. Với 1000 mẫu, coverage nằm trong khoảng 0,872 đến 0,923, trung bình 0,9.

Linh bổ sung phần lý thuyết. Nếu điểm không trùng nhau, coverage biên còn có cận trên $1-\alpha+\frac{1}{n+1}$, tức 0,9196 với $n=50$. Còn với một tập calibration cụ thể, khi dữ liệu i.i.d. và điểm liên tục, coverage trên vô hạn dữ liệu kiểm tra tuân theo

$$\mathrm{Beta}(n+1-l,\; l), \qquad l=\lfloor (n+1)\alpha \rfloor .$$

Script thứ hai đã tính phân phối ấy: với $n=50$ là Beta(46, 5), 95% khối lượng nằm từ 0,808 đến 0,967, và xác suất dưới 0,85 là 11,2%; 200 lần rút cho 8,5%, lệch ở mức một mẫu 200 lần có thể lệch. Với $n=1000$, khoảng ấy co lại còn 0,881 đến 0,918.

Huy gõ ngón tay xuống bàn. “Vậy với 50 mẫu, tôi có thể đang chạy 70% mà tưởng là 90%.”

“Có thể. Trung bình vẫn đúng, còn ca của anh chỉ nhận một lần rút.”

Phía đo cũng có nhiễu. Coverage quan sát trên $m$ mẫu kiểm tra độc lập là một tỷ lệ, nên sai số chuẩn xấp xỉ

$$\mathrm{SE} = \sqrt{\frac{c(1-c)}{m}}.$$

Với coverage thật $c = 0{,}9$: $m = 10$ cho SE khoảng 0,095; $m = 95$ cho khoảng 0,031; $m = 1000$ cho khoảng 0,009. Một tuần có mười sự cố lateral, đo được 8/10, thì chưa nói được lời hứa đã vỡ. Đo được 4/10 thì khác. Công thức này giả định các mẫu độc lập; mười cảnh báo của cùng một chiến dịch gần với một mẫu hơn là mười, và khoảng dao động thật rộng hơn con số tính ra.

## Coverage và điều kiện trao đổi

Định lý cần điểm mới và calibration trao đổi được. Khi phân phối lúc dùng đã khác, con số $1-\alpha$ không còn được nó đỡ.

Linh nêu một ngoại lệ. Nếu chỉ phân phối đầu vào đổi, còn quan hệ giữa đầu vào và nhãn giữ nguyên (covariate shift), và ta biết tỷ số mật độ $w(x)$ giữa hai phân phối, thì có thể gán trọng số cho các điểm calibration. Trên chín điểm, giả sử ba điểm khó nhất và dòng mới đều có $w=2$, còn lại $w=1$: ngưỡng ở $\alpha=0{,}2$ tăng từ 0,68 lên 0,81. Kẻ giả dạng không thuộc trường hợp này, vì quan hệ giữa đặc trưng và nhãn đã đổi.

Phương hỏi: “Làm sao biết dữ liệu đã đổi trước khi có nhãn? Nhìn số nhãn trong tập được không?”

“Đáng thử,” tôi nói, vì độ rộng và tỷ lệ tập rỗng đo được mà không cần nhãn. Ba đoạn đổi thế giới trong script giữ nguyên ngưỡng 0,458. Minh chép kết quả thành bảng.

| Tình huống | Coverage | Số nhãn trung bình | Tỷ lệ rỗng | Coverage lớp bị ảnh hưởng |
|---|---:|---:|---:|---:|
| Như calibration | 0,905 | 0,931 | 6,9% | lateral 0,469; brute 0,87 |
| Lateral tăng lên 25% | 0,809 | 0,870 | 13,0% | lateral 0,461 |
| Tín hiệu brute_force yếu đi | 0,835 | 0,891 | 10,9% | brute 0,398 |
| Lateral giả dạng benign | 0,883 | 0,946 | 5,4% | lateral 0,011 |

Phương nhìn cột rỗng. Hai dòng giữa làm tỷ lệ tập rỗng tăng, nên một biểu đồ không cần nhãn sẽ nhúc nhích. Dòng cuối thì ngược lại. Ở đó kẻ đi ngang có đặc trưng giống hệt lưu lượng lành: gần như mọi trường hợp lateral bị bỏ sót, còn coverage chung chỉ tụt vài điểm, tập trông tự tin hơn: nhiều tập một nhãn hơn, ít tập rỗng hơn.

“Tức là bảng điều khiển sẽ đẹp lên đúng lúc ta bị qua mặt,” Phương nói chậm.

“Trong kịch bản Minh cố tình dựng ra, đúng vậy,” tôi đáp. “Độ rộng của tập là chuông báo cho một số kiểu trôi, không phải cho kiểu kẻ địch chủ động giả dạng. Đối thủ biết thích nghi không có nghĩa vụ giữ cho dữ liệu trao đổi được.”

Huy hỏi còn gì để bắt kiểu đó. Theo tôi, cần tới những thứ không đi qua đặc trưng đã bị giả: nhãn đến muộn, kiểm thử chủ động bằng kịch bản được phép, một nguồn bằng chứng khác. Ta đo coverage theo cửa sổ thời gian, theo nguồn log, theo lớp, và báo cáo khi nó lệch khỏi $1 - \alpha$. Với lớp hiếm, khoảng dao động của ước lượng phải đi kèm, vì mười sự cố trong một tuần không cho một tỷ lệ đáng tin.

Nam nói thêm điều anh đã nghĩ từ đầu: “Nếu lấy calibration ngẫu nhiên từ toàn bộ kho, nó sẽ chứa cả tương lai so với tập huấn luyện. Coverage sẽ đẹp nhưng sai.”

Linh gật đầu. “Nên thứ tự là huấn luyện, rồi calibration, rồi kiểm tra, theo thời điểm dữ liệu khả dụng. Và nếu tôi calibrate lại mô hình bằng isotonic, phải làm trên một phần dữ liệu khác với phần tính $\hat q$, để điểm không tương hợp của calibration và của dữ liệu mới được sinh ra như nhau.”

## Những đường phá tính trao đổi được

“Trước khi ai tin vào điều kiện ấy,” Linh nói, “kể xem nó vỡ ở đâu trong ca của mỗi người. Không chỗ nào hiện thành lỗi chương trình.”

Phương đi trước. “Cột nhãn của ta. S1 đang để trống. Nếu calibration chỉ lấy dòng đã có kết luận, những dòng như S1 vắng mặt. Còn nhãn đã có thì phần lớn đến từ cảnh báo được điều tra, tức cảnh báo từng được điểm cao. Tập ấy thiếu đúng những tấn công mô hình vốn bỏ qua.” Cô muốn một mẫu ngẫu nhiên được điều tra bất kể điểm số, có ghi xác suất dòng ấy được chọn.

Huy nói về nhãn đến muộn: giả sử một vụ tháng này sang tháng sau mới xác nhận, thì calibration của hôm nay toàn vụ dễ đóng. Nam nói về dòng gần trùng: một phiên sinh hàng trăm dòng, nửa vào calibration, nửa vào kiểm tra, coverage sẽ đẹp vì mô hình gặp lại người quen; phải chia theo phiên, thực thể hoặc chiến dịch và đếm đơn vị độc lập.

Minh tự nêu đường cuối: “Nếu em đổi α, đổi cách nhóm lớp, đổi đặc trưng đến khi bảng vừa mắt, tập kiểm tra đã thành một phần của huấn luyện.”

Nam biến những điều ấy thành yêu cầu vận hành. Mỗi ngưỡng được lưu cùng phiên bản mô hình, khoảng thời gian calibration, số mẫu theo lớp, $\alpha$ và quy tắc chia. Đổi mô hình mà giữ ngưỡng cũ là lỗi, vì các $s_i$ đã sinh ra từ một hàm khác; serving phải từ chối ghép hai phiên bản không khớp và trả về trạng thái không có tập dự đoán. Huy muốn trạng thái ấy hiện thành dòng chữ riêng, để analyst không đọc nó như tập rỗng, càng không đọc như “lành”.

## Quyết định cho AEGIS

Anh Tuấn vào cuối buổi, cầm theo bảng leo thang nhóm gửi hôm thứ Tư, phần giá vẫn trống. “Cái tập này có điền được ô nào không? Có cho tôi biết S1 là gì không?”

“Không,” Minh đáp trước tôi. “Em chưa có dòng dương nào để dựng ngưỡng. Chủ tác vụ report-rerun chưa trả lời, metadata export cũng chưa về.”

“Nếu mô hình sai, ai chịu?” anh Tuấn hỏi tiếp. “Và về lần export 22/4, tôi được nói gì?”

“Ai chịu thì chưa có người đứng tên,” tôi đáp. “Về lần export ấy, anh chỉ được nói điều đã biết và chưa biết; phạm vi 2,1 MB vẫn chưa biết, và không tập dự đoán nào trả lời được. Còn sau này nói về mô hình: nó đã đo gì, trên dữ liệu nào, cho lớp nào. Không được nói mỗi cảnh báo đúng với xác suất chín mươi phần trăm.”

Phương nhắc: trên dữ liệu của ta, lớp tấn công chưa có dòng nào được xác nhận, nên $n=0$ và theo đúng công thức, ngưỡng của lớp ấy là vô cực. Chúng tôi viết một quyết định ngắn, chưa phải kết quả:

- AEGIS chỉ được trả tập dự đoán khi có tập calibration nằm sau tập huấn luyện theo thời điểm khả dụng.
- Coverage phải được báo cáo theo cửa sổ thời gian, nguồn log và lớp, không chỉ trung bình.
- Giao diện analyst không dùng từ “đảm bảo” cho tới khi có kiểm tra độc lập được người được phân công ký.
- Số nhãn trung bình và tỷ lệ tập rỗng là chỉ số vận hành, Huy theo dõi cùng thời gian xử lý; chúng không thay cho việc đo coverage bằng nhãn.

Huy đọc lại và thêm một dòng bằng bút đỏ: “Nếu tập có hai nhãn hoặc rỗng, analyst phải xem gì trước?”

“Khi ngưỡng lateral hữu hạn: tập có lateral_movement hoặc rỗng thì vào hàng đợi có người xem. Khi nó vô cực, quy tắc ấy đẩy mọi dòng vào hàng đợi, nên hệ thống phải trả trạng thái không có tập,” tôi đáp. “Đó là đề xuất để anh phản biện; 19,1% trong thế giới bịa chưa nói gì về số giờ của anh. Còn điều ta nói được hôm nay: khoảng Wilson của Minh không cho biết một dòng là gì, và một tập dự đoán không đủ để nói hệ thống an toàn.”

Minh còn tiếc dòng cuối của bảng dịch chuyển. “Tập không thấy nó. Nếu thay vì xem điểm, em xem những dòng cũ nằm gần nó nhất thì sao?”

“Nếu nó giống hệt lưu lượng lành ở mọi đặc trưng, hàng xóm của nó cũng lành,” tôi nói. “Còn nếu nó khác ở một chiều mà mô hình bỏ qua, ta còn phải hỏi: gần theo thước nào?”
