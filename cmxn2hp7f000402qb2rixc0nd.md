---
title: "Chương 30: Thông điệp qua nhiều nút và liên kết chưa thấy"
datePublished: 2026-12-14T09:25:34.283Z
cuid: cmxn2hp7f000402qb2rixc0nd
slug: ai-for-cybersecurity-son-45ch-v4-ch030
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/0c44ae13-cf56-4864-99b1-eb54eef32b73.png
tags: ai, machine-learning, cybersecurity

---

## Nét đứt gửi gì

Sáng thứ Hai 1/6, tờ đồ thị hôm thứ Sáu vẫn còn nguyên: mười hai đỉnh, mười tám cạnh, bốn nét đứt. Bên mép, Minh đã vẽ thêm cái máy mới tưởng tượng của Nam và câu tôi hỏi cậu trước khi về: cạnh `candidate` gửi gì sang hàng xóm.

“Em muốn trả lời bằng số,” cậu nói. “Mỗi đỉnh có một vector thuộc tính. Em cho đúng một con số: tên miền của S2 bằng 1, mười một đỉnh còn lại bằng 0. Rồi để các đỉnh hỏi hàng xóm.”

Huy đặt cốc cà phê xuống. “Con số đó ở đâu ra?”

“Em gán tay. Để xem nó đi tới đâu.”

“Vậy đừng gọi nó là điểm nghi ngờ,” tôi nói. “Gọi là giọt mực. Ta xem mực loang theo cạnh nào.”

## Truyền thông điệp

Một lớp **truyền thông điệp** (message passing) làm ba việc ở mỗi đỉnh $v$: mỗi hàng xóm $u$ tạo một thông điệp, các thông điệp được gộp lại, rồi đỉnh cập nhật vector của mình.

$$h_v^{(l+1)}=U_l\Big(h_v^{(l)},\ \mathrm{AGG}_{u\in N(v)}\,M_l\big(h_v^{(l)},h_u^{(l)},e_{uv}\big)\Big)$$

$h_v^{(l)}$ là vector của $v$ sau $l$ lớp, $N(v)$ là tập hàng xóm, $e_{uv}$ là thuộc tính của cạnh, $M_l$ tạo thông điệp, $U_l$ cập nhật. AGG là tổng, trung bình hay cực đại, tức một phép không phụ thuộc thứ tự liệt kê hàng xóm. Mạng nơ-ron đồ thị (**GNN**) là vài lớp như vậy xếp chồng, với $M_l$ và $U_l$ có trọng số học được. Sau $L$ lớp, một đỉnh chỉ có thể nhận thông tin từ các đỉnh cách nó không quá $L$ cạnh.

Bản đơn giản nhất không học gì: số mới của một đỉnh là trung bình của chính nó và các hàng xóm. `WS-0417` có sáu hàng xóm, một là tên miền, nên sau lớp một nó được $1/7\approx0{,}143$. Export S3 lúc đó vẫn bằng 0. Sang lớp hai, export lấy trung bình của năm số: chính nó, gateway, token, `WS-0417` và máy `198.51.100.31` (gọi tắt là `.31`). Chỉ `WS-0417` khác 0, nên export được $0{,}143/5\approx0{,}029$.

Minh chạy ba bản đồ thị, mỗi bản ba lớp:

| Sau | Đỉnh | Đủ 18 cạnh | Chỉ `authoritative` | Chỉ đi theo chiều mũi tên |
|---|---|---:|---:|---:|
| 2 lớp | export S3 | 0,029 | 0 | 0 |
| 2 lớp | `.31` | 0 | 0 | 0 |
| 3 lớp | export S3 | 0,032 | 0,011 | 0 |
| 3 lớp | `.31` | 0,019 | 0,017 | 0 |

![Trích từ đồ thị của vụ: mực từ tên miền S2 tới export S3 bằng đường hai cạnh qua một nét đứt, hoặc đường ba cạnh toàn nét liền qua gateway.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/0c44ae13-cf56-4864-99b1-eb54eef32b73.png)

*Hình 30.1. Hai đường từ tên miền S2 tới export S3. Vụ việc hư cấu.*

Phương đọc dòng đầu. “Hai lớp nói export có dính tới tên miền. Dính qua đâu?”

“Qua cạnh ‘máy gửi?’,” Minh đáp. “Bỏ nét đứt thì hai lớp không tới. Phải ba lớp, đi vòng tên miền, máy, gateway, export.”

“Còn `.31`?” cô hỏi. “Máy đó liên quan gì tới tên miền?”

Cậu lần ngón tay. Sau ba lớp, `.31` nhận mực qua gateway, cái đỉnh mọi kết nối đều đi qua. Không bản ghi nào nói `.31` đã tra tên đó.

Cột cuối làm cậu ngạc nhiên hơn. Trên tờ giấy, mũi tên chạy từ bên làm tới thứ bị chạm, nên tên miền chỉ có mũi tên đi vào. Cho thông điệp đi đúng chiều ấy thì giọt mực không rời khỏi nó.

Huy gõ tay lên bảng. “Một nét đứt đổi kết quả, chiều mũi tên đổi kết quả. Ai chọn?”

“Người dựng đồ thị,” tôi nói. “Mô hình chỉ thấy ma trận ta đưa. Nên cạnh nào được gửi, gửi chiều nào, trạng thái gì phải được ghi cạnh con số, như ta đã ghi luật cắt đỉnh máy hôm thứ Sáu.”

## GCN: chia theo bậc ở cả hai đầu

**GCN** (graph convolutional network) là một lớp truyền thông điệp cụ thể:

$$H^{(l+1)}=\sigma\big(\hat D^{-1/2}\hat A\,\hat D^{-1/2}H^{(l)}W^{(l)}\big),\qquad \hat A=A+I$$

Mỗi hàng của $H$ là vector một đỉnh. $\hat A$ là ma trận kề đã thêm **self-loop** để đỉnh giữ được thông tin của mình, $\hat D$ là ma trận đường chéo chứa bậc theo $\hat A$, $W^{(l)}$ là trọng số học được, $\sigma$ là hàm phi tuyến, ví dụ ReLU giữ số dương và đưa số âm về 0. Thông điệp từ $u$ tới $v$ bị chia cho $\sqrt{d_u d_v}$, nên một đỉnh rất đông bạn không đổ cả tiếng nói của mình sang mỗi người.

Tính tay trên hình sao bốn đỉnh: $b$ nối $a$, $c$, $d$. Giọt mực ở $a$, coi $W=1$. Bậc kể cả self-loop là $d_a=2$, $d_b=4$. Sau một lớp, $a$ được $1/\sqrt{2\cdot2}=0{,}5$, $b$ được $1/\sqrt{2\cdot4}\approx0{,}354$, còn $c$ và $d$ bằng 0. Nếu dùng trung bình thường thì $b$ chỉ được $1/4$.

“Vậy chọn cách chuẩn hóa cũng là chọn ai nói to,” Minh nói.

Đúng. Công thức này giả định cạnh vô hướng, vì $\hat A$ đối xứng. Trên đồ thị có chiều của vụ, ta phải quyết định có thêm cạnh ngược hay không trước khi dùng nó.

## Đỉnh mới đến sáng mai

Nam chỉ cái máy Minh vẽ bên mép. “Câu của tôi hôm thứ Sáu. Node2Vec không có hàng cho nó. Cái này thì sao?”

**GraphSAGE** học cách gộp chứ không học một vector riêng cho từng đỉnh, nên đỉnh chưa từng thấy vẫn tính được vector từ thuộc tính của nó và của hàng xóm. Bản hay dùng với phép trung bình ghép hai nửa, chính mình và hàng xóm:

$$h_v'=\sigma\Big(W\cdot\big[\,h_v \,\Vert\, \mathrm{MEAN}_{u\in N(v)}\,h_u\,\big]\Big)$$

$\Vert$ là nối hai vector. Bài gốc còn nêu một biến thể lấy trung bình gộp cả $v$ rồi nhân một ma trận, gần với GCN.

“Gateway có hàng trăm hàng xóm thì sao?” Nam hỏi.

GraphSAGE rút đều một số hàng xóm cố định ở mỗi lớp để chi phí mỗi lô không phình ra. Cái giá tính được: một đỉnh có 100 hàng xóm, trong đó đúng một đỉnh lạ, rút 10 không hoàn lại thì xác suất thấy đỉnh lạ là $10/100$. Chín lần trong mười, vector của gateway không mang gì về nó.

## Cạnh giúp được bao nhiêu

Linh đã nghe đủ công thức. “Trước khi nói hàng xóm có ích, cho tôi xem một đồ thị biết đáp án, và cho tôi xem nó thua khi nào.”

Minh dựng 400 đỉnh chia bốn nhóm, mỗi cặp cùng nhóm nối với xác suất 0,06, khác nhóm 0,005. Mỗi đỉnh có bốn thuộc tính mang một tín hiệu yếu về nhóm của nó. Khi học chỉ có 40 đỉnh được gắn nhãn, và 100 đỉnh vắng hẳn cùng mọi cạnh của chúng, đến lúc chấm mới xuất hiện. Mọi mô hình đều hai lớp, cùng số vòng học. Cô đòi ba đối chứng: chỉ thuộc tính của đỉnh, chỉ bậc, và cùng mô hình nhưng cạnh bị **xáo**, tức đổi chéo từng cặp cạnh sao cho mỗi đỉnh giữ nguyên bậc.

| Cách | Đỉnh có mặt khi học | Đỉnh mới đến |
|---|---:|---:|
| Chỉ thuộc tính của đỉnh | 0,423 | 0,390 |
| Chỉ bậc | 0,252 | 0,240 |
| GraphSAGE ghép hai nửa | 0,762 | 0,760 |
| GraphSAGE trung bình gộp cả mình | 0,929 | 0,930 |
| GCN | 0,929 | 0,925 |
| GraphSAGE ghép, cạnh xáo | 0,425 | 0,435 |
| GCN, cạnh xáo | 0,319 | 0,335 |

Độ chính xác, trung vị mười seed; bốn nhóm đều nhau nên đoán bừa được khoảng 0,25.

“Vậy là GNN hơn,” Minh nói.

“Hơn khi cạnh nói đúng về nhóm,” cô đáp. “Nhìn hai dòng cuối.”

GCN trên cạnh xáo thua cả bản không dùng cạnh ở chín trong mười seed. Cùng bậc, cùng thuộc tính, cùng mô hình; thứ bị đổi là ai nối với ai. Hai mô hình này còn làm được việc Node2Vec không làm: đỉnh mới có thuộc tính là có vector. Nhưng nếu nó đến mà chưa có cạnh nào, GraphSAGE ghép chỉ còn 0,405 và GCN còn 0,495. Hai chi tiết của lab cần nói: các dòng GraphSAGE gộp đủ mọi hàng xóm, không lấy mẫu và không chuẩn hóa độ dài vector như thuật toán gốc; còn dòng chỉ bậc đếm bậc trên đồ thị đầy đủ, kể cả cạnh tới 100 đỉnh giữ ngoài.

Một dòng trong bảng tôi không giải thích được. Hai bản GraphSAGE khác nhau ở chỗ có giữ riêng thuộc tính của mình hay không, mà chênh nhau gần 0,17. Bản ghép có gấp đôi số trọng số, có thể 40 nhãn là quá ít cho nó, nhưng chúng tôi chưa kiểm, và Minh ghi đúng như thế.

Cậu muốn xếp thêm lớp. Để tách riêng ảnh hưởng của độ sâu, cậu bỏ phần học giữa các lớp: nhân thuộc tính với ma trận chuẩn hóa $k$ lần rồi mới học một lớp tuyến tính.

| $k$ | 0 | 1 | 2 | 4 | 8 | 16 | 64 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Độ chính xác | 0,476 | 0,785 | 0,932 | 0,968 | 0,969 | 0,969 | 0,240 |

Ở $k=64$, kết quả rơi về mức đoán bừa. Li và cộng sự chỉ ra phép tích chập của GCN là một dạng làm trơn, và xếp nhiều lớp có thể làm các đỉnh trở nên không phân biệt được (**over-smoothing**). Đồ thị này chịu được tới 16 lần nhân. Con số đó thuộc về nó, không phải về đồ thị đăng nhập của ai.

## GAT: để mô hình chọn nghe ai

“Một đỉnh đông hàng xóm như gateway nghe ai cũng như ai thì tiếng lạ sẽ chìm,” Phương nói. “Cho nó tự chọn được không?”

**GAT** (graph attention network) học một điểm cho mỗi cạnh rồi chuẩn hóa trên hàng xóm của đỉnh nhận:

$$e_{vu}=\mathrm{LeakyReLU}\big(a^{\top}[Wh_v\Vert Wh_u]\big),\quad \alpha_{vu}=\frac{\exp e_{vu}}{\sum_{k\in N(v)}\exp e_{vk}},\quad h_v'=\sigma\Big(\sum_{u\in N(v)}\alpha_{vu}Wh_u\Big)$$

$a$ là vector trọng số học được; LeakyReLU giống ReLU nhưng để lọt một phần nhỏ số âm; $N(v)$ gồm cả $v$. Phép softmax chỉ chạy trên hàng xóm, gọi là **mask**: cạnh không có trong đồ thị thì không được nghe. Nhiều **head** là nhiều bộ $(a, W)$ chạy song song rồi ghép hoặc lấy trung bình.

Lấy lại hình sao, giả sử đỉnh $b$ chấm $a$ được 2 và ba đỉnh kia, kể cả nó, được 0. Softmax cho $a$ khoảng 0,711, mỗi đỉnh còn lại 0,096. Bốn điểm bằng nhau thì mỗi đỉnh 0,25, quay về trung bình.

“0,711,” Huy đọc. “Đưa lên màn hình là người ta hiểu ‘71% nguyên nhân nằm ở cạnh này’.”

Phương lắc đầu, chỉ $c$ và $d$. Hai đỉnh ấy có vector giống hệt nhau, nên lớp GAT này luôn cho chúng hai trọng số bằng nhau. Cô thử một can thiệp bằng tay mà lớp không tự sinh ra: chuyển hết phần của $c$ sang $d$. Đầu ra của $b$ không đổi một chữ số. “Đầu ra không buộc bảng trọng số phải là bảng nào,” cô nói. “Thế thì đừng đọc ngược từ bảng ra nguyên nhân.”

Trọng số chú ý cho biết lớp này chia phần nghe ra sao. Muốn nói một cạnh ảnh hưởng tới điểm số thì phải bỏ cạnh đó, tính lại và so, với phép bỏ được định trước. Chúng tôi chưa huấn luyện GAT nào; phần này chỉ là phép tính.

## Nhiều loại cạnh, nhiều mốc giờ

Đỉnh export nhận từ `tok-4471`, từ gateway, và từ hai cạnh ‘máy gửi?’. Gộp cả bốn vào một trung bình là coi “dùng cho” và “có thể là” như nhau. **R-GCN** cho mỗi loại quan hệ $r$ một ma trận riêng:

$$h_v'=\sigma\Big(W_0h_v+\sum_{r}\sum_{u\in N_r(v)}\frac{1}{c_{v,r}}W_rh_u\Big)$$

$N_r(v)$ là hàng xóm theo quan hệ $r$, $c_{v,r}$ là hằng số chuẩn hóa, ví dụ số hàng xóm đó. Trong bài gốc, loại quan hệ gồm cả chiều, nên cạnh đi và cạnh về có trọng số khác nhau.

“Vậy đặt $W$ của ‘máy gửi?’ bằng 0 là tắt được nét đứt,” Minh nói.

“Đặt được,” Linh nói. “Để nó tự học thì nó học theo nhãn, không theo việc cạnh đó đã được xác nhận hay chưa. Cái nào cũng phải ghi là mình chọn.”

Phương hỏi thẳng: “Hôm 30/4, mô hình này sẽ thấy gì về export?”

Minh phải trả lời bằng chuyện thời gian. Các cạnh từ EDR có giờ sự kiện ngày 22/4 nhưng đến tay ta ngày 1/5. Có ba cách dựng, cho ba đồ thị khác nhau:

| Cách dựng | Cạnh được đưa vào | Chỗ sai nếu dùng nhầm |
|---|---|---|
| Ảnh chụp hiện tại | mọi cạnh đang biết | chấm quá khứ bằng điều mai mới biết |
| Theo `event_time` | sự kiện đã xảy ra trước mốc | gồm cả bản ghi chưa về |
| Theo `available_at` | bản ghi đã tới trước mốc | thiếu việc đã xảy ra mà chưa thấy |

“Chỉ hàng cuối trả lời được câu của chị,” cậu nói. Bản ghi đến muộn tạo ra một phiên bản đồ thị mới, không sửa phiên bản cũ. Ngoài cách cắt thành ảnh chụp còn có các mô hình xử lý dòng sự kiện liên tục; Temporal Graph Networks chẳng hạn giữ một bộ nhớ cho mỗi đỉnh và cập nhật theo sự kiện. Chúng tôi không chạy loại này.

“Mỗi bản ghi muộn là một phiên bản mới,” Nam nói. “Vậy tôi phải tính lại bao nhiêu đỉnh, mất bao lâu?”

“Chưa đo,” tôi đáp, và ghi câu đó để ngỏ.

## Liên kết chưa thấy

“Vụ sau sẽ không có nhãn,” Huy nói. “Đường đi mới thì chưa ai gán nhãn cho nó.”

Đổi câu hỏi. Thay vì “đỉnh này thuộc loại nào”, hỏi “cạnh này có hợp với những gì đã thấy không”. **Link prediction** cho mỗi cặp một điểm số; với GNN, bộ mã hóa tạo vector cho hai đầu rồi một **bộ giải mã** chấm cặp đó, ở đây là tích vô hướng $z_u\cdot z_m$. R-GCN dùng một bộ giải mã khác theo quan hệ. Điểm thấp nghĩa là cạnh lạ so với mô hình, chưa nghĩa là độc hại.

Công ty của lab lần này có tám phòng, mỗi phòng 25 người và 8 máy riêng, thêm 16 máy chung; bốn tuần lịch sử, một tuần cần xét. Thỉnh thoảng người ta vẫn đăng nhập sang máy phòng khác vì việc thật. Minh so năm cách chấm:

- **độ phổ biến**: máy càng nhiều người dùng thì điểm càng cao;
- **đường ba bước**: đi từ người qua một máy họ đã dùng, sang một người khác cũng dùng máy đó, rồi tới máy đích, có chia theo bậc;
- **đếm cùng phòng**: bao nhiêu đồng nghiệp cùng phòng đã dùng máy;
- **GNN chỉ đồ thị** và **GNN có phòng** (thêm thuộc tính phòng), đều là GCN hai lớp học cách đoán lại những cạnh lịch sử bị giấu đi. Cả hai cấp cho mỗi người, mỗi máy một hàng số học riêng, nên khác với mục đỉnh mới ở trên, chúng không chấm được một người hay máy chưa có mặt lúc học.

Linh hỏi GNN được chỉnh tới đâu. Cậu đã thử 24 cấu hình trên bốn seed riêng, chọn một cho mỗi bản, rồi mới chấm trên hai mươi seed khác. Ba cách kia không có gì để chỉnh. Cấu hình thắng của bản chỉ đồ thị nằm ở mép lưới thử, nên có thể nó chưa được chỉnh đủ.

Thước đo là **AUC**: rút một cạnh thật sự xuất hiện ở tuần năm và một cặp không xuất hiện, xác suất cạnh thật được điểm cao hơn; 0,5 là đoán bừa. Cặp “không xuất hiện” gọi là **mẫu âm**, và cách rút nó cũng là một lựa chọn: rút đều trong các máy người đó chưa dùng, hoặc rút máy đông người thường xuyên hơn.

| Cách chấm | Mẫu âm rút đều | Mẫu âm theo độ phổ biến |
|---|---:|---:|
| Độ phổ biến | 0,605 | 0,519 |
| Đường ba bước | 0,737 | 0,700 |
| Đếm cùng phòng | 0,754 | 0,715 |
| GNN chỉ đồ thị | 0,649 | 0,646 |
| GNN có phòng | 0,686 | 0,672 |

Minh nhìn hai dòng cuối khá lâu. Với mẫu âm rút đều, đếm cùng phòng hơn GNN có phòng ở cả hai mươi seed. Đây là GCN nhỏ, một bộ giải mã đơn giản, 24 cấu hình; cậu không được viết “GNN thua”, chỉ được viết các bản này thua phép đếm này trên công ty này.

Đổi mẫu âm thì độ phổ biến mất gần hết phần hơn đoán bừa. Nó phân biệt được máy đông với máy vắng, và mẫu âm mới không cho nó làm thế nữa. Với dữ liệu động, Poursafaei và cộng sự cũng cho thấy cách rút mẫu âm thông thường có thể làm bài toán trông dễ hơn, và đề xuất những cách rút khó hơn.

## Cạnh test lọt vào đường truyền

“Giờ làm hỏng nó đi,” Linh nói. “Cho đồ thị truyền tin thấy luôn tuần năm.”

Đó là lỗi dễ mắc khi dựng một đồ thị từ cả file log rồi mới chia train, test. Trọng số của GNN không học lại; chỉ đồ thị dùng lúc chấm có thêm cạnh. Cô đòi thêm một cột: vẫn để lọt, nhưng rút đúng cạnh đang chấm ra, để biết phần tăng đến từ đâu.

| Cách chấm | Đúng mốc cắt | Lọt cả tuần năm | Lọt, trừ cạnh đang chấm |
|---|---:|---:|---:|
| Độ phổ biến | 0,605 | 0,660 | 0,602 |
| Đường ba bước | 0,737 | 0,977 | 0,712 |
| Đếm cùng phòng | 0,754 | 0,760 | 0,760 |
| GNN chỉ đồ thị | 0,649 | 0,724 | 0,647 |
| GNN có phòng | 0,686 | 0,842 | 0,686 |

AUC với mẫu âm rút đều, trung vị hai mươi seed. Ở cột cuối chỉ cặp dương được rút cạnh đang chấm; cặp âm vốn không có cạnh để rút và được chấm trên đồ thị lọt đầy đủ.

Huy huýt khẽ. Đúng mốc cắt, đường ba bước thua phép đếm cùng phòng ở mười bảy trong hai mươi seed. Để lọt, nó thắng cả hai mươi.

“Lỗi này không chỉ thổi điểm,” Linh nói. “Nó đổi người thắng.”

Cột cuối cho biết vì sao. Rút cạnh đang chấm ra thì phần tăng của đường ba bước và của hai GNN biến mất: chúng đang được cho xem đáp án. Phép đếm cùng phòng gần như không đổi ở cả ba cột, vì nó không tính chính người đang xét.

Cô đề một phép kiểm cho pipeline thật: cài vào dữ liệu một cạnh giả có `available_at` sau mốc cắt; điểm của bất kỳ cặp nào đổi vì nó thì dừng.

## Đường tấn công chưa có nhãn

Không cần nhãn tấn công để xếp hàng theo độ lạ. Với mỗi cạnh mới của một người, lấy tỉ lệ máy họ chưa từng dùng có điểm cao hơn cạnh đó, rồi cộng theo người. Minh chọn một tài khoản, xóa các đăng nhập mới hợp lệ của riêng nó trong tuần năm, rồi thêm đúng hai máy nó chưa từng vào, theo một trong hai kiểu: máy của phòng khác, hoặc máy của chính phòng nó. Tài khoản quản trị đi vá máy được gạt ra bằng phiếu, như hôm thứ Sáu. Cậu đặt thêm hai luật không cần mô hình: đếm cạnh mới, và đếm cạnh mới ngoài phòng.

| Cách xếp hạng | Máy phòng khác: hạng trung vị (vào top 5) | Máy cùng phòng: hạng trung vị (vào top 5) |
|---|---:|---:|
| Đếm cạnh mới | 16 (0) | 16 (0) |
| Đếm cạnh mới ngoài phòng | 2,5 (20) | 115 (0) |
| Độ lạ theo độ phổ biến | 10 (4) | 7,5 (6) |
| Độ lạ theo đường ba bước | 3 (11) | 75 (0) |
| Độ lạ theo đếm cùng phòng | 2 (18) | 73,75 (0) |
| Độ lạ theo GNN chỉ đồ thị | 6,5 (9) | 82 (0) |
| Độ lạ theo GNN có phòng | 4,5 (11) | 75 (0) |

Hạng trong 199 tài khoản, hai mươi seed; số trong ngoặc là số seed vào top 5.

“Kiểu thứ hai thì gần như mù,” Huy nói.

Ở máy cùng phòng, bốn cách dựa trên cấu trúc hoặc phòng ban đặt tài khoản bị chiếm quanh giữa bảng, và luật ngoài phòng đẩy nó xuống 115. Một cạnh trông giống việc đồng nghiệp vẫn làm thì điểm “hợp” của nó cao, đúng như thiết kế. Riêng độ phổ biến kéo được lên hạng 7,5. Tôi đoán vì máy riêng của phòng ít người dùng hơn máy chung nên bị coi là lạ hơn, nhưng đó là đoán, chưa tách.

Ở máy phòng khác, không cách chấm nào hơn rõ một luật viết trong một dòng: độ lạ theo đếm cùng phòng ngang ngửa, hai bản GNN kém hơn. Công ty này do chính chúng tôi dựng theo phòng ban, nên luật theo phòng ban được lợi từ cách dựng.

## Con số này chắc tới đâu

Phương hỏi một câu ngắn. “Một cạnh bị chấm là lạ, chạy lại thì nó còn lạ không?”

Minh giữ nguyên dữ liệu và cấu hình GNN có phòng trên năm công ty, chạy mỗi công ty năm lần. Lần đầu cậu đổi seed huấn luyện, và Linh chặn: seed đó quyết cả ba thứ, trọng số khởi tạo, cạnh nào bị giấu mỗi vòng và mẫu âm nào được rút. Cậu tách hai luồng số ngẫu nhiên rồi chạy thêm bản chỉ đổi khởi tạo. Độ lạ nằm từ 0 tới 1; với mỗi cạnh mới, lấy lần cao nhất trừ lần thấp nhất. Cậu cũng lấy mười cạnh lạ nhất của mỗi lần; mẫu số ở cột cuối là số cạnh từng lọt vào ít nhất một trong năm danh sách.

| Đổi giữa năm lần | Độ chênh trung vị | Một phần mười cạnh chênh từ | Cạnh top 10 không có ở đủ năm danh sách |
|---|---:|---:|---:|
| Chỉ khởi tạo | 0,055 | 0,25 | 55 trên 80 |
| Cả seed huấn luyện | 0,122 | 0,414 | 96 trên 105 |

“Đỡ hơn, nhưng vẫn nhiều,” Huy nói chậm. “Đưa mười cạnh cho analyst, chỉ đổi khởi tạo thì khoảng nửa danh sách không trụ được qua cả năm lần. Đổi cả seed huấn luyện thì khoảng tám trên mười.”

“Của cấu hình này,” tôi đáp. “Nếu đưa lên màn hình thì phải đưa kèm độ chênh, và có ngưỡng để mô hình nói ‘không biết’. Ngưỡng ấy ta chưa đặt.”

## AEGIS V5, trên giấy

Tuấn vào lúc gần trưa. Trước khi viết dòng mới dưới V3 và V4, tôi phải trả lời câu của sáng nay: cạnh `candidate` có được gửi không. Tôi không chọn hộ analyst. V5 tính hai lần, một lần có cạnh `candidate`, một lần không, và hiện cả hai. Trên đồ thị vụ, sau hai lớp, hai cách tính cho đỉnh export lần lượt 0,029 và 0.

| Phiên bản | Thêm gì | Ghi kèm | Không được làm |
|---|---|---|---|
| V5 | chạy bóng điểm liên kết làm chú thích cho cạnh mới, tính có và không có cạnh `candidate` | phiên bản đồ thị, mốc cắt, hai điểm, độ chênh giữa các lần huấn luyện | mở dòng hàng đợi, đổi trạng thái `candidate`, chặn hay khóa |

Tuấn chưa nhìn dòng V5. Anh đọc con số 96 trên 105 còn trên bảng. “Tôi thêm một điều. Cạnh nào không đứng được trong danh sách qua cả năm lần huấn luyện thì không lên màn hình, kể cả làm chú thích.”

“Như vậy hôm nay gần như màn hình trống,” Minh nói.

“Thì để trống.”

Muốn V5 rời khỏi giấy thì mỗi người còn giữ một điều kiện. Linh nhận phép thử cạnh giả sau mốc cắt. Huy đòi phép đếm đơn giản chạy song song cùng mốc cắt, để biết mô hình thêm được gì. Phương đòi mỗi điểm truy ngược được về những cạnh đã gửi thông điệp, còn Nam giữ phần chi phí. Chưa mục nào xong, và chưa có GNN nào chạy trên log của Asterion.

“Kể cả muốn cũng chưa học được,” Phương nói. “Lịch sử ta có là 30 ngày đăng nhập của đúng một tài khoản `svc-report`, 62 lần. Chừng đó quá hẹp cho một GNN. Còn chủ tác vụ thì mô hình nào cũng không trả lời thay.”

Huy nhắc luôn trạng thái vụ: H1, tác vụ đặt sẵn chạy hợp lệ, vẫn mạnh hơn, còn H3, máy bên trong bị chiếm, chưa loại. Hai câu gửi đội gateway hôm 4/5, mốc 09:02:00 là lúc nhận request hay lúc trả xong và parser phiên bản nào sinh ra bản ghi, tới giờ vẫn chưa có hồi âm.

Minh chưa cất tờ đồ thị. Cậu đổi chỗ hai nhãn giờ trên đó, ghi S2 lúc 09:00 và S1 lúc 09:01, rồi chạy lại ba lớp. Các con số giống hệt.

“Phép trung bình không đọc giờ,” cậu nói. “Ai trước ai sau, nó không biết.”

Tôi kéo ghế lại cạnh cậu. “Sáng mai mang theo dãy sự kiện của phiên. Ta đặt nó cạnh đồ thị.”
