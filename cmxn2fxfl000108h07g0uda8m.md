---
title: "Chương 18: Láng giềng, biên an toàn và chi phí lỗi"
datePublished: 2026-12-14T09:24:11.632Z
cuid: cmxn2fxfl000108h07g0uda8m
slug: ai-for-cybersecurity-son-45ch-v4-ch018
tags: ai, machine-learning, cybersecurity

---

Đầu giờ chiều thứ Sáu, Minh quay lại phòng mang theo câu tôi hỏi lại cậu buổi sáng: gần theo thước nào. Cậu muốn bắt đúng thứ tập dự đoán đã không thấy, kẻ đi ngang giả dạng lưu lượng lành, bằng cách nhìn những dòng cũ nằm gần nó. Worksheet của cậu có ba dòng, mỗi dòng là một cửa sổ hành vi với hai cột, số lần xác thực thất bại và số bytes gửi ra.

“Em định làm thế này,” cậu nói. “Dòng mới Q cần đánh giá. Nếu nó gần một dòng đã biết là tấn công thì đẩy lên trước.”

Phương hỏi ngay: “Đã biết là tấn công nằm ở đâu? Cột nhãn của ta chưa có dòng dương nào được xác nhận, S1 vẫn để trống.”

“Vậy em dựng số,” Minh đáp, và ghi chữ *bịa* lên đầu worksheet.

## “Gần” không có một đơn vị

| Dòng | failed_auths | bytes |
|---|---:|---:|
| Q | 8 | 2000 |
| A | 1 | 2100 |
| B | 9 | 2900 |

Tôi bảo cậu chọn láng giềng gần nhất của Q bằng tay, theo khoảng cách Euclid:

$$
d_2(x,z)=\sqrt{\sum_{j=1}^{m}(x_j-z_j)^2}.
$$

Ở đây $x$ và $z$ là hai dòng, $m$ là số cột đặc trưng. Minh bấm máy: $d(Q,A)$ khoảng 100,24, $d(Q,B)$ khoảng 900. “A gần hơn.” Cậu nhìn lại hai hàng. “Nhưng A chỉ có một lần thất bại. Trong phép tính này, chênh bảy lần thất bại gần như không tồn tại.”

Cậu đổi bytes sang kilobytes rồi tính lại: $d(Q,A)$ thành 7,0007 còn $d(Q,B)$ thành 1,3454. Láng giềng gần nhất đổi từ A sang B.

“Em vừa thay dữ liệu hay thay câu hỏi?” cậu hỏi.

“Thay cái thước,” tôi đáp. “Ba cửa sổ vẫn là ba cửa sổ đó.”

## Chuẩn hóa, và một dòng đến từ tương lai

Minh đề nghị đừng chọn đơn vị bằng cảm giác nữa mà đưa mỗi cột về số độ lệch chuẩn:

$$
\tilde x_j=\frac{x_j-\mu_j}{s_j},
$$

với $\mu_j$ là trung bình và $s_j$ là độ lệch chuẩn của cột $j$ trên một tập tham chiếu. Cậu lấy một bảng tham chiếu khác gồm bốn dòng T1(4; 2100), T2(8; 2900), T3(1; 1500), T4(3; 2500), và một dòng cần hỏi M(8; 2000). Trung bình là 4 lần và 2250 bytes, độ lệch chuẩn (chia cho số dòng) là 2,55 và 517,2. Sau chuẩn hóa, M cách T1 1,58 và cách T2 1,74. T1 gần hơn.

Nam chỉ vào worksheet. “Thêm một dòng nữa vào chỗ tính trung bình: 4 lần thất bại, 60 000 bytes. Cứ coi nó đến sau *cutoff*, mốc ta phải quyết định.”

Minh tính lại. Độ lệch chuẩn của bytes nhảy lên khoảng 23 105, cả cột bytes bị ép phẳng. M cách T2 chỉ còn 0,039, trong khi cách T1 là 1,75. “Láng giềng đổi, mà em không sửa T1, T2 hay M.”

“Một dòng em chưa được biết vừa quyết định hộ em,” Linh nói. Cô yêu cầu ghi cạnh mỗi cột hai trường: scaler_fit_scope, tức $\mu$ và $s$ được *fit*, nghĩa là tính ra, trên những dòng nào, và available_at, lúc giá trị ấy thật sự có. Quy tắc chung là không để dữ liệu kiểm tra tham gia bước fit của tiền xử lý.

Phương thêm cột entity. “Còn hai dòng gần nhau vì cùng một phiên bị tách đôi thì sao?” Minh ghi câu hỏi đó lại, để lúc chạy thử.

Đến đây cái thước gồm ít nhất bốn thứ: hàm khoảng cách, đơn vị và cách co giãn từng cột, cách xử lý ô thiếu, và tập dòng được đem ra làm tham chiếu. Hai dòng gần nhau theo thước ấy chưa cho biết chúng cùng nguyên nhân hay cùng người.

## kNN: để hàng xóm bỏ phiếu

**k-nearest neighbors** (kNN) không học một công thức. Nó giữ lại các điểm huấn luyện $(x_i,y_i)$; khi có điểm mới $x$, nó tìm tập $N_k(x)$ gồm $k$ điểm gần nhất rồi lấy nhãn chiếm đa số:

$$
\hat y(x)=\operatorname{mode}\{y_i:i\in N_k(x)\}.
$$

Có thể cho điểm gần nặng phiếu hơn, chẳng hạn $v_i=1/(d_2(x,x_i)+\varepsilon)$ với $\varepsilon$ nhỏ để khỏi chia cho 0. Thư viện scikit-learn có sẵn lựa chọn trọng số tỉ lệ nghịch với khoảng cách.

Trước khi Minh viết mã, tôi đưa cậu bốn điểm: U(0; 0) và V(2; 0) nhãn dương, W(0; 2) và Z(3; 3) nhãn âm, điểm cần hỏi là (1; 1). “Với k bằng 1 thì ra gì?”

“Dương,” cậu đáp, rồi tính đủ: U, V, W cùng cách đúng $\sqrt2$, Z cách $\sqrt8$. Cậu ngừng. “Ba điểm đồng hạng. Em vừa lấy U vì U đứng đầu danh sách.”

Cậu xếp lại danh sách cho W đứng trước và lập bảng:

| Thứ tự trong tệp | k = 1 | k = 2 | k = 3 |
|---|---|---|---|
| U, V, W, Z | dương | hai phiếu dương | 2 dương, 1 âm |
| W, U, V, Z | âm | hòa 1–1 | 2 dương, 1 âm |

Cùng bốn điểm, nhãn ở k = 1 đổi theo thứ tự dòng. Tài liệu scikit-learn cũng cảnh báo trường hợp này: nếu láng giềng thứ k và thứ k+1 cách đều mà khác nhãn, kết quả phụ thuộc thứ tự dữ liệu huấn luyện. Muốn kết quả không phụ thuộc cách xuất tệp thì phải viết ra luật phá hòa.

## Chạy thử có cả hai lớp

Lần này Minh dựng một thế giới đủ lớn để đếm được lỗi. Lớp 1 là “cần xem”, lớp 0 là còn lại. Số lần thất bại của lớp 0 rải quanh 3, lớp 1 quanh 6, cùng độ phân tán 1,5. Bytes của hai lớp rải y hệt nhau quanh 2000 với độ phân tán 600: cột ấy to về đơn vị và cậu cố ý để nó không mang tín hiệu. Tập huấn luyện có 60 dòng âm và 15 dòng dương, tập kiểm tra 200 âm và 50 dương, sinh từ seed cố định. Script chỉ dùng thư viện chuẩn của Python, không đọc log nào.

“Đoán đi,” tôi bảo. “Chuẩn hóa được lợi bao nhiêu?” Minh nghĩ thước đo sai chỉ làm mất vài ca. Rồi cậu chạy, scaler fit trên tập huấn luyện:

| Cách đo | k | Bắt được (trên 50) | Bỏ sót | Cờ nhầm (trên 200) |
|---|---:|---:|---:|---:|
| Đơn vị gốc | 1 | 8 | 42 | 43 |
| Đơn vị gốc | 5 | 8 | 42 | 17 |
| Đơn vị gốc | 15 | 0 | 50 | 0 |
| Chuẩn hóa | 1 | 30 | 20 | 19 |
| Chuẩn hóa | 5 | 25 | 25 | 7 |
| Chuẩn hóa | 15 | 18 | 32 | 3 |

Huy nhìn dòng thứ ba. “Cái này luôn nói không.” Đúng vậy: nó bỏ cả 50 ca, y như một bộ phân loại chẳng làm gì. Ở cả ba giá trị k, bản chuẩn hóa bắt được nhiều hơn bản đơn vị gốc. “Không phải vài ca,” Minh nhìn lại lời mình đoán. “Ở k = 5 là 8 so với 25.” Đó là trong thế giới Minh dựng để cột bytes chỉ gây nhiễu. Nó không nói chuẩn hóa lúc nào cũng giúp.

Minh đọc ba dòng chuẩn hóa theo chiều dọc. “k tăng thì cờ nhầm giảm từ 19 xuống 3, nhưng bỏ sót tăng từ 20 lên 32.” Với k = 1, mỗi điểm nhiễu tự làm chủ một vùng; với k = 15, lớp ít mẫu khó gom đủ tám phiếu. Cậu không chọn k. Chọn k theo bảng này là chỉnh mô hình trên chính tập kiểm tra.

“Giờ tới kẻ giả dạng,” tôi nói. Minh giữ nguyên tập huấn luyện, lấy 50 dòng dương trong tập kiểm tra và rút lại số lần thất bại của chúng đúng theo cách của lớp 0. Bản chuẩn hóa, k = 5, trước đó bắt được 25 dòng. Sau khi giả dạng, nó bắt được 0.

Phương nói nhỏ: “Vậy hàng xóm không cứu được dòng ấy.” Đúng như tôi ngờ buổi sáng: đặc trưng giống lành thì hàng xóm cũng lành. Đổi thước không tạo ra thông tin mà hai cột này không mang; muốn thấy phải có một nguồn khác.

## Hàng xóm là người quen

Câu hỏi của Phương về phiên bị tách đôi vẫn còn trên worksheet. Nam bổ sung: một phiên có thể sinh rất nhiều dòng gần trùng. Minh dựng 60 phiên, mỗi phiên 5 dòng nằm sát nhau, nhãn gán xen kẽ theo số thứ tự phiên, không dính gì tới đặc trưng. Không có gì để học, nên một phép đo trung thực phải quanh mức đoán mò.

Cậu chạy kNN với k = 1, chia theo hai cách:

| Cách chia | Đúng trên 75 dòng kiểm tra | Accuracy |
|---|---:|---:|
| Ngẫu nhiên theo dòng | 75 | 1,000 |
| Giữ nguyên cả phiên về một phía | 40 | 0,533 |

“Một trăm phần trăm trên dữ liệu không có gì,” Huy nói.

Khi chia theo dòng, gần như dòng kiểm tra nào cũng có anh em cùng phiên nằm trong tập huấn luyện, và anh em mang cùng nhãn. Phương ghi vào cột entity: chia theo phiên, thực thể hoặc chiến dịch trước, rồi mới tìm hàng xóm; không đủ hàng xóm hợp lệ thì trả “không đủ căn cứ”, không tự gắn âm.

## Cái giá dồn sang lúc hỏi

Nam hỏi chuyện của anh: “Huấn luyện gần như không tốn gì. Thế phục vụ thì sao?”

Cách làm thẳng nhất, brute force, so điểm mới với từng dòng đã lưu. Với $n$ dòng và $m$ đặc trưng, mỗi truy vấn tốn cỡ $O(nm)$, lưu trữ cũng cỡ $O(nm)$. Linh thay số giả định: một triệu dòng, 20 đặc trưng, 1000 truy vấn. Mỗi truy vấn đụng 20 triệu tọa độ, cả loạt là 20 tỷ, và riêng ma trận số thực 8 byte đã chiếm 160 MB. Đó là đếm phép tính, chưa phải độ trễ đo trên máy nào.

Viết thành mã giả, phần tốn nằm ở vòng lặp đầu:

```text
với mỗi dòng i đã lưu:           # n dòng
    d_i = khoảng cách(x, x_i)     # m tọa độ
lấy k dòng có d_i nhỏ nhất        # hòa thì theo luật đã ghi
trả về đa số nhãn              # k chẵn mà hòa: luật đã ghi, hoặc không kết luận
kèm khoảng cách và nguồn của từng hàng xóm
```

KD-tree và ball tree là hai cấu trúc chia không gian để bỏ qua bớt dòng. Theo tài liệu scikit-learn, khi số chiều nhỏ chúng có thể nhanh hơn nhiều; khi số chiều lớn, chi phí của KD-tree tiến gần brute force, có lúc còn chậm hơn. Nhiều chiều còn làm hỏng chính chữ *gần*. Minh rải 1000 điểm ngẫu nhiên đều, độc lập trong mỗi chiều, rồi chia khoảng cách xa nhất cho khoảng cách gần nhất tính từ một điểm hỏi:

| Số chiều | Gần nhất | Xa nhất | Xa nhất / gần nhất |
|---:|---:|---:|---:|
| 2 | 0,012 | 1,33 | 109,1 |
| 20 | 0,912 | 2,477 | 2,7 |
| 200 | 5,124 | 6,592 | 1,3 |

Ở 200 chiều, hàng xóm gần nhất chẳng gần hơn điểm xa nhất bao nhiêu. Dữ liệu thật có tương quan giữa các cột nên mức dồn sẽ khác, và phải đo.

Nam ghi một việc cần đo: độ trễ với đúng số chiều và lượng dữ liệu của mình, gồm cả dựng lại chỉ mục khi đổi đặc trưng.

## SVM: từ hàng xóm tới đường biên

Huy đẩy ghế. “Một ca hiếm mà hợp lệ nằm cạnh mấy ca xấu thì kNN cờ nó. Có cách nào không phải lục lại cả kho mỗi lần không?”

**Support vector machine** (SVM) tuyến tính tìm một đường thẳng, hay siêu phẳng khi nhiều chiều, $f(x)=w^Tx+b=0$, với nhãn $y_i$ là $+1$ hoặc $-1$. Vector $w$ quyết định hướng, $b$ dịch đường. Hai đường $f=+1$ và $f=-1$ tạo một dải gọi là lề (margin), rộng $2/\lVert w\rVert_2$. SVM muốn dải ấy rộng mà ít điểm vi phạm:

$$
\min_{w,b,\xi}\ \frac12\lVert w\rVert_2^2+C\sum_i\xi_i
$$

$$
\text{với}\quad y_i(w^Tx_i+b)\ge 1-\xi_i,\qquad \xi_i\ge 0.
$$

Biến bù $\xi_i$ (slack) đo điểm $i$ thiếu bao nhiêu để đứng đúng ngoài lề, và $C$ là giá của mỗi đơn vị thiếu. Ở nghiệm, $\xi_i=\max(0,1-y_if(x_i))$, gọi là hinge loss. Nếu ép mọi $\xi_i$ bằng 0 ta được lề cứng, chỉ giải được khi hai lớp tách hẳn.

Tôi cho Minh một đường có sẵn, $w=(1;1)$ và $b=-3$, cùng bốn điểm. Cậu tự điền:

| Điểm | x | y | f(x) | y·f(x) | ξ |
|---|---|---:|---:|---:|---:|
| P1 | (3; 2) | +1 | 2 | 2 | 0 |
| P2 | (2; 1,5) | +1 | 0,5 | 0,5 | 0,5 |
| P3 | (1; 1) | +1 | −1 | −1 | 2 |
| P4 | (0,5; 0,5) | −1 | −2 | 2 | 0 |

Rồi cậu đặt bốn điểm lên trục giá trị của $f$:

```text
   P4          P3                P2                P1
---+-----------+-----------+-----+-----+-----------+---------->  f(x)
   -2          -1          0           +1          +2
               |<--------- lề -------->|
```

“P2 đúng phía mà vẫn bị phạt,” cậu nói. “P3 sai phía, phạt nặng hơn.” Lề rộng $2/\sqrt2$, khoảng 1,4142. Phần $\tfrac12\lVert w\rVert^2$ bằng 1, tổng slack 2,5, nên mục tiêu là 1,25 khi $C=0{,}1$ và 26 khi $C=10$. Cùng một đường, $C$ lớn làm hai điểm vi phạm gần như là tất cả những gì đáng quan tâm.

Bài viết theo $w$, $b$, $\xi$ ở trên gọi là **bài gốc**. Cùng bài toán ấy viết lại được thành **bài đối ngẫu**: mỗi dòng huấn luyện $x_i$ nhận một hệ số $\alpha_i$ từ 0 đến mức $C$ của nó (không phải mức sai $\alpha$ hồi sáng), và dữ liệu chỉ còn xuất hiện qua tích vô hướng giữa các dòng. Giải xong, điểm mới được tính bằng

$$
f(x)=\sum_{i\in SV}\alpha_i\,y_i\,x_i^Tx+b.
$$

$SV$ là tập các dòng có $\alpha_i>0$, gọi là **support vector**. Chúng nằm trên mốc lề hoặc vi phạm nó; một điểm nằm đúng mốc vẫn có thể có $\alpha_i=0$. Với biên tuyến tính, gộp tổng lại được $w$, nên phục vụ chỉ cần $w$ và $b$. Đó là một nửa câu trả lời cho Huy.

## C, lề và trọng số lớp

SVM không bất biến theo đơn vị, nên tài liệu khuyên co giãn đặc trưng trước. Minh chuẩn hóa bằng tập huấn luyện, dùng đúng dữ liệu vừa chạy kNN. Cậu với tôi viết một bộ giải nhỏ bằng thư viện chuẩn: nó giải bài đối ngẫu theo lối **SMO**, mỗi bước chỉ chỉnh một cặp $\alpha_i$ cho tới khi không cải thiện được nữa. Linh đòi một phép kiểm trước khi nhìn kết quả: giá trị bài gốc và bài đối ngẫu phải gần như trùng nhau. Ở cả bốn lần chạy, chênh lệch dưới 0,001.

Cột chi phí dùng giá giả định cờ nhầm 1, bỏ sót 4. Dòng cuối nhân $C$ của lớp dương lên bốn lần:

| Cấu hình | Độ rộng lề | Support vector | Cờ nhầm | Bỏ sót | Chi phí |
|---|---:|---:|---:|---:|---:|
| C = 0,01 | 18,245 | 30 | 0 | 50 | 200 |
| C = 1 | 1,794 | 23 | 7 | 27 | 115 |
| C = 100 | 1,375 | 20 | 6 | 23 | 98 |
| C = 1, lớp dương ×4 | 1,804 | 35 | 16 | 10 | 56 |

Huy chỉ vào dòng đầu. “Lề rộng nhất bảng, và không bắt được gì.”

Minh gật. Ở giá $C$ ấy, vi phạm rẻ đến mức bộ giải giữ $w$ rất nhỏ, và mọi dòng kiểm tra đều bị đoán âm. Ở $C=1$, $w$ là (1,112; −0,075): trọng số của cột bytes gần 0.

Dòng cuối là chỗ chi phí đi vào **huấn luyện**. Đặt $C$ riêng cho mỗi lớp là việc tham số class_weight của SVC, lớp SVM trong scikit-learn, làm. Ở đây bỏ sót giảm từ 27 xuống 10 và cờ nhầm tăng từ 7 lên 16. “Anh nhận thêm chín dòng cờ nhầm để bớt mười bảy ca sót,” tôi nói với Huy. “Đáng hay không là giá của anh, chưa phải của bộ giải.”

Minh định ghi giá trị $f(x)$ thành “xác suất tấn công”. Linh chặn lại: SVM không trực tiếp cho xác suất; muốn có thì phải thêm một bước hiệu chuẩn. Minh đã qua chuyện này từ hôm qua, cậu gạch chữ ấy và viết *điểm số*.

“Đặt ca của anh Huy lên đường biên xem,” tôi bảo. Minh bịa một dòng hợp lệ mà thất bại nhiều: 8 lần, 2000 bytes, nhãn 0. Tôi đọc số, cậu tính. Ở $C=1$, $f=1{,}178$; với lớp dương ×4, $f=1{,}739$. Cả hai đều cờ, và kNN k = 5 cũng cờ với 0,8 phiếu dương.

“Vậy SVM không gỡ được ca của tôi,” Huy nói. Tôi đồng ý: đường biên chỉ thấy hai cột, mà trên hai cột đó ca hợp lệ này trông như lớp dương. Muốn tha nó phải có thêm thứ ngoài hai cột, chẳng hạn phiếu của tác vụ, được ghi trước lúc quyết định. Từ đường biên, Huy chỉ mang được về một việc: dòng bị cờ phải hiện kèm chỗ để người trực tra phiếu.

Cũng phép thử giả dạng lúc nãy: SVM ở $C=1$ từ 23 dòng bắt được còn 0, bản lớp dương ×4 từ 40 còn 2.

## Kernel: khi một đường thẳng không đủ

Nam hỏi: “Nếu lớp cần xem nằm lọt ở giữa thì kẻ đường kiểu gì?”

Đường thẳng chịu. **Kernel** thay mọi tích vô hướng $x_i^Tx_j$ trong bài đối ngẫu, và $x_i^Tx$ trong công thức $f$, bằng $K(x,z)=\phi(x)^T\phi(z)$, tức tích vô hướng sau một phép biến đổi $\phi$ mà ta không cần dựng ra. Loại hay dùng là RBF:

$$
K(x,z)=\exp\left(-\gamma\lVert x-z\rVert_2^2\right).
$$

$\gamma$ càng lớn, một điểm huấn luyện càng chỉ ảnh hưởng tới vùng sát nó. Minh thử một cặp có bình phương khoảng cách bằng 2: với $\gamma=0{,}5$, $K$ là 0,3679; với $\gamma=2$, còn 0,0183. Cũng hai điểm ấy, từ “khá giống” thành “gần như không liên quan”.

Cậu dựng dữ liệu hình tròn: điểm rải trong hình vuông, mỗi trục từ −2 đến 2; lớp dương là những điểm có tổng bình phương hai tọa độ dưới 1,5; mỗi nhãn có 10% khả năng bị lật. Hai trục cùng thang nên không chuẩn hóa. Có 80 dòng huấn luyện, 400 dòng kiểm tra trong đó 114 dương. $C=1$ cho mọi mô hình. “Cái nào không sai dòng huấn luyện nào là tốt nhất,” cậu đoán. Tôi đoán ngược: $\gamma$ quá lớn sẽ chỉ nhớ từng điểm một.

| Mô hình | Lỗi huấn luyện (trên 80) | Lỗi kiểm tra (trên 400) | Support vector |
|---|---:|---:|---:|
| Tuyến tính | 20 | 114 | 43 |
| RBF, γ = 0,01 | 20 | 114 | 42 |
| RBF, γ = 1 | 7 | 63 | 38 |
| RBF, γ = 100 | 0 | 110 | 80 |

Hai dòng đầu đoán âm cho mọi điểm kiểm tra. Dòng cuối học thuộc cả 80 dòng, kể cả nhãn bị lật, lấy cả 80 làm support vector, rồi sai 110 trên 400. Minh xóa câu vừa đoán.

“Vậy em lấy γ bằng 1,” cậu nói.

“Em vừa chọn nó bằng tập kiểm tra,” Linh đáp. Muốn chọn $C$ và $\gamma$ thì cần một phần validation riêng, chia theo thời gian và thực thể, còn tập kiểm tra chỉ mở một lần.

Tôi vẽ cho cậu một vòng tròn quanh mỗi support vector: $\gamma$ quyết định vòng ấy rộng bao nhiêu, $C$ quyết định một dòng sai được kéo biên mạnh đến đâu. Hai núm này phải chỉnh cùng nhau.

Lúc phục vụ, biên kernel không gộp được thành $w$: phải giữ các support vector và tính $K$ với từng cái, mỗi truy vấn cỡ $O(|SV|\,m)$. Công thức cùng dạng với $O(nm)$ của kNN, chỉ thay $n$ bằng số support vector. Lúc huấn luyện cũng trả giá theo số dòng. Tài liệu scikit-learn ghi bộ giải của SVC tốn từ cỡ số đặc trưng nhân $n^2$ tới số đặc trưng nhân $n^3$, tùy bộ đệm và dữ liệu. Nếu lưu đủ ma trận kernel cho 100 000 dòng thì có $10^{10}$ ô, tức 80 GB số thực 8 byte. Nam ghi thêm một dòng vào danh sách phải đo.

## Chi phí đặt ở đâu

Huy kéo bảng về phía mình. “Bảng nào cũng có cột chi phí. Lúc ba giờ sáng thì nó thành cái gì?”

Cách thứ hai để đưa giá vào là giữ nguyên mô hình và đổi **quyết định**. Với xác suất $p(x)$ rằng dòng là dương, chi phí kỳ vọng của một hành động $a$ là

$$
\mathbb E[L(a)\mid x]=p(x)\,L(a,1)+(1-p(x))\,L(a,0),
$$

trong đó $L(a,y)$ là giá khi làm $a$ mà nhãn thật là $y$. Nếu chỉ có hai hành động, xem hoặc bỏ qua, xem đúng và bỏ qua đúng giá 0, cờ nhầm giá $C_{FP}$, bỏ sót giá $C_{FN}$, thì nên xem khi

$$
p(x)>\frac{C_{FP}}{C_{FP}+C_{FN}}.
$$

Công thức này cần $p$ đã hiệu chuẩn. Giá 1 và 4 là giá dựng riêng cho bài hôm nay, không phải bảng giá giả định đã dùng với mô hình hôm qua. Với giá đó, vạch là 0,2.

Linh đặt ba hồ sơ giả định, coi như $p$ của chúng đáng tin:

| p | Chi phí nếu xem | Chi phí nếu bỏ qua | Lợi khi xem |
|---:|---:|---:|---:|
| 0,8 | 0,2 | 3,2 | 3,0 |
| 0,6 | 0,4 | 2,4 | 2,0 |
| 0,3 | 0,7 | 1,2 | 0,5 |

“Cả ba trên vạch,” Minh nói. Huy đáp: “Giả sử tối đó ca tôi chỉ còn một chỗ.” Khi đó ngưỡng không còn quyết định từng dòng độc lập được. Dưới đúng các giả định này, hồ sơ 0,8 được xem trước, hai hồ sơ kia **chờ**, và chờ không có nghĩa là lành. Huy sửa một ô trong worksheet: thay “ngưỡng” bằng “sức chứa hàng đợi, luật phân bổ, lối cho ca bị hoãn”.

Minh thử đổi vạch trên chính kNN chuẩn hóa, k = 5. Đòi quá nửa phiếu dương thì cờ nhầm 7, sót 25, chi phí 107. Chỉ đòi quá 0,2, tức ít nhất hai phiếu, thì cờ nhầm 16, sót 18, chi phí 88. “Nhưng 2 trên 5 phiếu không phải xác suất 0,4,” cậu tự ghi trước khi Linh kịp nói, “và em đang xem tập kiểm tra.”

Tôi tóm lại cho Minh: đổi mô hình lúc huấn luyện, hoặc đổi vạch lúc quyết định, đều là chọn xem ai chịu lỗi. Chỗ thứ ba là **lấy mẫu lại**: thay tỷ lệ dương trong tập huấn luyện. Nó làm mô hình học trên một tỷ lệ nền khác với lúc phục vụ, nên đọc điểm số phải tính đến chênh lệch đó. Cả ba cách đều không sửa được nhãn sai hay mẫu bị chọn lệch, cũng không tạo thêm giờ cho người trực.

Phương đặt tay lên thẻ S1. “Dòng này chưa có kết luận. Nó không được vào ô cờ nhầm, cũng không vào ô bỏ sót.”

## Bàn giao: một bảng có thể kiểm

Minh viết lại worksheet:

| Nhóm | Trường bắt buộc |
|---|---|
| Định nghĩa | đơn vị mục tiêu, nguồn và phiên bản nhãn, event time, cutoff, available_at |
| Thước đo | thứ tự và đơn vị cột, luật ô thiếu, hàm khoảng cách, scaler_fit_scope |
| Mô hình | k và luật phá hòa; hoặc kernel, C, γ, trọng số lớp |
| Tách dữ liệu | theo thời gian, rời nhau theo phiên và thực thể, validation riêng |
| Quyết định | bảng giá, hiệu chuẩn, sức chứa, luật phân bổ, lý do chưa kết luận, người chịu trách nhiệm, chỉ số để quay lui |

Nam nhận phần đo độ trễ và bộ nhớ. Linh giữ cách chia và hiệu chuẩn. Phương giữ nguồn gốc nhãn. Huy giữ bảng giá và sức chứa. Ô ngưỡng vẫn trống.

AEGIS vẫn là đề xuất chỉ đọc: chưa có ngưỡng, chưa phát cảnh báo, chưa được ghi hay phản ứng gì. Các bảng hôm nay chạy trên số Minh bịa; chúng cho thấy cơ chế, chưa cho biết kNN hay SVM hợp với dữ liệu của ta.

Huy không chọn cái nào. Anh cầm một thẻ lên: “Bộ kernel đẩy một dòng lên đầu hàng. Người trực hỏi vì sao. Tôi đọc cho họ 38 support vector kèm 38 hệ số à?”

Minh nhìn đường biên trên giấy, không trả lời được ngay. Tôi ghi câu hỏi cho buổi tới: một mô hình kể được đường đi của mình qua từng đặc trưng và từng ngưỡng, như một cây quyết định, có giúp người trực kiểm chứng tốt hơn, hay chỉ làm họ thấy chắc hơn?
