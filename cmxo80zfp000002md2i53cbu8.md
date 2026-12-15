---
title: "Chương 11: Những nhánh cây dẫn đến một dự báo"
datePublished: 2026-12-15T04:48:18.215Z
cuid: cmxo80zfp000002md2i53cbu8
slug: predictive-healthcare-ch011
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Minh mang đến một xấp thẻ giấy khi tôi đang lau phần bảng còn vết bút log-odds. Chiều tháng Mười đã xuống thấp ngoài cửa kính. Minh giữ lại câu hỏi từ buổi trước, nhưng lần này muốn đặt nó lên bàn bằng những thứ có thể di chuyển được.

— Nếu tác dụng của một điều kiện đổi theo điều kiện còn lại, em muốn nhìn thấy chỗ nó đổi. Một đường thẳng khó cho em cảm giác đó.

Tôi dành một vùng bảng mới, ghi “Mô phỏng — toàn bộ hàng và nhãn tự đặt”. Bộ thẻ này độc lập với bốn tọa độ dùng cho PCA và bốn hàng dùng cho logistic regression trước đó. Hai cột đầu vào là X1, X2 trừu tượng; y là nhãn do chúng tôi đặt, không phải outcome bệnh nhân. Các bản sao tọa độ vẫn là thẻ riêng có trọng số bằng nhau; mã R chỉ để đối chiếu, không làm đầu vào.

| Thẻ tự đặt | X1 | X2 | y tự đặt |
| --- | ---: | ---: | ---: |
| R01 | 0 | 0 | 0 |
| R02 | 0 | 1 | 1 |
| R03 | 0 | 1 | 1 |
| R04 | 0 | 1 | 1 |
| R05 | 0 | 1 | 1 |
| R06 | 0 | 1 | 1 |
| R07 | 1 | 0 | 1 |
| R08 | 1 | 0 | 1 |
| R09 | 1 | 1 | 0 |
| R10 | 1 | 1 | 0 |
| R11 | 1 | 1 | 0 |
| R12 | 2 | 0 | 1 |

Linh kéo bốn thẻ đại diện cho các góc về phía mình: `(0,0):0`, `(0,1):1`, `(1,0):1`, `(1,1):0`. Tôi nối hai góc mang nhãn 0 rồi nối hai góc mang nhãn 1. Hai đoạn gặp nhau ở `(0.5,0.5)`. Với score affine, score tại trung điểm bằng trung bình score hai đầu. Nếu cả hai điểm lớp 0 ở dưới một ngưỡng còn cả hai điểm lớp 1 ở trên, cùng một trung điểm phải đồng thời ở hai phía. Vì vậy một ranh giới affine trên hai đặc trưng gốc không tách hoàn hảo bảng này; thêm đặc trưng tương tác sẽ đổi bài toán biểu diễn.

— Vậy thử hỏi từng câu — Minh nói. Anh chia thẻ theo X1 rồi định chia tiếp theo X2.

Tôi giữ tay Minh lại ở câu hỏi đầu tiên. Chúng tôi biết quy tắc đã dùng để đặt nhãn, nhưng thuật toán chỉ được nhìn bảng. Muốn hiểu cây học thế nào, phải cho nó một tiêu chí chọn câu hỏi, rồi chịu trách nhiệm về câu hỏi nó chọn.

## Đo sự pha trộn trong một nút

Một cây quyết định nhị phân kiểu CART chia không gian đặc trưng thành hai miền bằng một đặc trưng và một ngưỡng. Mỗi miền con lại được xét để chia tiếp; quá trình ấy là phân hoạch đệ quy. Nút trong chứa câu hỏi, cạnh chứa kết quả của câu hỏi, lá chứa dự đoán. Một đường từ gốc đến lá kết hợp các điều kiện đã đi qua, nên câu hỏi thứ hai được hiểu trong miền do câu hỏi thứ nhất tạo ra.

Linh đếm bốn thẻ nhãn 0, tám thẻ nhãn 1. Đó là phân bố cần đo trước khi nghĩ đến một lá đẹp. Gọi p là tỷ lệ nhãn 1 trong nút. Chúng tôi dùng entropy nhị phân:

$$
h(p)=-p\\log\_2p-(1-p)\\log\_2(1-p),
\\qquad 0\\log\_2 0=0.
$$

Entropy bằng zero ở nút thuần, bằng một bit ở nút chia đều hai lớp. Cơ số 2 là quy ước của bài tập để đơn vị là bit; tài liệu hướng dẫn cây ghi dạng log nhưng không ấn định cơ số trong công thức được đối chiếu. Đổi cơ số nhất quán chỉ nhân mọi entropy và entropy gain với cùng một hằng số dương, không đổi thứ hạng split. Ở đây entropy mô tả phân bố nhãn trong nút, không đo bất định lâm sàng của một người.

Gini impurity cũng đo sự pha trộn ấy, bằng một thước khác:

$$
g(p)=1-p^2-(1-p)^2=2p(1-p).
$$

Với nhiều lớp, công thức là \\(1-\\sum\_k p\_k^2\\), trong đó \\(\\kern0pt p\_k\\) là tỷ lệ lớp k. Nút thuần có Gini zero; nút nhị phân cân bằng có Gini \\(\\kern0pt 1/2\\). Gini không mang đơn vị bit. Hai tiêu chí cùng khuyến khích các nhóm thuần hơn nhưng không vì thế mà luôn xếp mọi phép chia giống nhau.

Tại gốc của bảng tự đặt, \\(\\kern0pt p=8/12=2/3\\):

$$
H\_0=-\\frac23\\log\_2\\frac23-\\frac13\\log\_2\\frac13
=0.918295834054\\text{ bit},
$$
$$
G\_0=1-\\left(\\frac4{12}\\right)^2-\\left(\\frac8{12}\\right)^2
=\\frac49=0.444444444444.
$$

Các số thập phân trong phép tính tay được làm tròn đến mười hai chữ số; phân số và biểu thức theo h giữ nguyên ý nghĩa chính xác.

Minh đặt R12 cách hẳn những thẻ khác.

— Hỏi X1 có lớn hơn 1.5 không thì bên này thuần ngay.

— Còn bên kia? — Linh hỏi.

Mười một thẻ vẫn nằm trên bàn. Muốn chấm một phép chia, phải tính cả hai phía. Với n thẻ ở cha, \\(\\kern0pt n\_L,n\_R\\) ở hai con, impurity con có trọng số là

$$
W\_I=\\frac{n\_L}{n}I\_L+\\frac{n\_R}{n}I\_R.
$$

Entropy information gain là \\(IG=H\_{\\mathrm{cha}}-W\_H\\); độ giảm Gini là \\(\\Delta\_G=G\_{\\mathrm{cha}}-W\_G\\). Tối đa hóa mức giảm tương đương tối thiểu hóa impurity con có trọng số tại cùng một nút. Dùng trung bình không trọng số sẽ cho một lá đơn tiếng nói ngang cả nhánh lớn.

## Chấm đủ ba câu hỏi ở gốc

Với đặc trưng số, cách tìm split đang xét sắp các giá trị phân biệt rồi lấy trung điểm của từng cặp kề nhau làm ứng viên. X1 có `{0,1,2}`, nên có `0.5,1.5`; X2 có `{0,1}`, nên có `0.5`. Đó là toàn bộ ba ứng viên không rỗng tại gốc của bảng. Quy ước trái là \\(X\_j\\le t\\), phải là \\(\\kern0pt X\_j>t\\). Trung điểm đại diện một khoảng trống giữa các giá trị, không được chọn từ ý nghĩa chăm sóc.

Tôi đặt tên chúng A, B, C để Linh có thể kiểm từng cột mà không nhầm câu hỏi.

**A: X1 ≤ 0.5.** Trái có R01–R06, số đếm lớp \\(\\kern0pt (n\_0,n\_1)=(1,5)\\); phải có R07–R12, số đếm \\(\\kern0pt (3,3)\\). Do đó:

$$
H\_L=h(5/6)=0.650022421648,\\quad H\_R=1,
\\qquad G\_L=5/18,\\quad G\_R=1/2.
$$
$$
W\_H^A=\\frac6{12}h(5/6)+\\frac6{12}\\times1
=0.825011210824,
\\quad IG\_A=0.093284623230\\text{ bit}.
$$
$$
W\_G^A=\\frac6{12}\\frac5{18}+\\frac6{12}\\frac12
=\\frac7{18},\\qquad
\\Delta\_G^A=\\frac49-\\frac7{18}=\\frac1{18}.
$$

Cả hai phía vẫn chứa hai nhãn. A chưa giải xong bảng, nhưng đã giảm mức pha trộn trung bình.

**B: X1 ≤ 1.5.** Trái là R01–R11, số đếm \\(\\kern0pt (4,7)\\); phải chỉ có R12, số đếm \\(\\kern0pt (0,1)\\). Nhánh thuần có cả entropy lẫn Gini bằng zero. Nhánh còn lại có

$$
H\_L=h(7/11)=0.945660304601,
\\qquad G\_L=\\frac{56}{121}.
$$
$$
W\_H^B=\\frac{11}{12}h(7/11)+\\frac1{12}\\times0
=0.866855279217,
\\quad IG\_B=0.051440554837\\text{ bit}.
$$
$$
W\_G^B=\\frac{11}{12}\\frac{56}{121}
=\\frac{14}{33},\\qquad
\\Delta\_G^B=\\frac49-\\frac{14}{33}=\\frac2{99}.
$$

Một con thậm chí có entropy cao hơn cha vẫn có thể đi cùng mức giảm chung dương. Điều cần so là trung bình có trọng số của hai con. Ở B, hệ số \\(\\kern0pt 11/12\\) giữ mười một thẻ còn lại trong phép chấm; lá đơn không đủ đưa B vượt A.

Minh kéo R12 trở lại sát bảng số. Anh gạch vòng tròn quanh chữ “thuần” rồi thay bằng “thuần ở một nhánh”.

**C: X2 ≤ 0.5.** Trái có R01, R07, R08, R12, số đếm \\(\\kern0pt (1,3)\\); phải có tám thẻ còn lại, số đếm \\(\\kern0pt (3,5)\\):

$$
H\_L=h(3/4)=0.811278124459,
\\quad H\_R=h(5/8)=0.954434002925,
$$
$$
G\_L=3/8,\\qquad G\_R=15/32.
$$
$$
W\_H^C=\\frac4{12}h(3/4)+\\frac8{12}h(5/8)
=0.906715376770,
\\quad IG\_C=0.011580457285\\text{ bit},
$$
$$
W\_G^C=\\frac4{12}\\frac38+\\frac8{12}\\frac{15}{32}
=\\frac7{16},\\qquad
\\Delta\_G^C=\\frac49-\\frac7{16}=\\frac1{144}.
$$

| Split trên bảng tự đặt | Entropy con có trọng số (bit) | IG (bit) | Gini con có trọng số | Giảm Gini |
| --- | ---: | ---: | ---: | ---: |
| A: X1 ≤ 0.5 | 0.825011210824 | 0.093284623230 | 7/18 | 1/18 |
| B: X1 ≤ 1.5 | 0.866855279217 | 0.051440554837 | 14/33 | 2/99 |
| C: X2 ≤ 0.5 | 0.906715376770 | 0.011580457285 | 7/16 | 1/144 |

Phép tính tay xếp A trước B trước C theo cả hai tiêu chí trên đúng bảng này.


## Hỏi lại trong từng miền

Tôi đánh số gốc ở depth 0; mỗi cạnh tăng độ sâu một đơn vị. Sau A, Minh hỏi `X2 ≤ 0.5` trong từng nhóm sáu thẻ. Bên trái tách R01 khỏi R02–R06. Bên phải tách R07, R08, R12 khỏi R09–R11. Bốn lá theo thứ tự trái sang phải có số lượng `1,5,3,3`, nhãn `0,1,1,0`, đều thuần. Quy tắc đặt nhãn là XOR của hai điều kiện `X1>0.5` và `X2>0.5`: y bằng 1 khi đúng một điều kiện đúng. Chúng tôi công bố quy tắc để kiểm bài tập, không đưa nó vào làm feature.

— X2 ở gốc trông kém nhất, nhưng xuống đây lại giải hết — Minh nói.

Đó là điểm phải tính lại ở mỗi nút. Trong miền X1 thấp, X2 cao đi với nhãn 1; trong miền X1 cao, X2 cao đi với nhãn 0. Câu hỏi giống nhau, miền áp dụng khác nhau.

Ở con phải vẫn còn ứng viên `X1 ≤ 1.5`. Nó tạo các nhóm \\(\\kern0pt (3,2)\\) và \\(\\kern0pt (0,1)\\), cho \\(\\kern0pt W\_H=(5/6)h(2/5)=0.809125495379\\) và \\(\\kern0pt W\_G=2/5\\). Split X2 đưa cả hai về zero, nên thắng. Bên trái chỉ còn một ứng viên không rỗng là X2. Đây là tính lại trên tập con, không tái sử dụng thứ hạng ở gốc.

Linh yêu cầu thêm một cột: đóng góp của từng split vào toàn bộ bảng. Công thức weighted impurity decrease theo quy ước API là

$$
\\Delta=\\frac{N\_t}{N}\\left(I\_t-
\\frac{N\_L}{N\_t}I\_L-\\frac{N\_R}{N\_t}I\_R\\right).
$$

N là tổng số mẫu, \\(\\kern0pt N\_t\\) là số mẫu tại nút đang xét; nếu dùng sample weight, các số đếm ấy được thay bằng tổng trọng số tương ứng. Gain cục bộ nằm trong ngoặc; hệ số \\(\\kern0pt N\_t/N\\) mới cho đóng góp theo toàn cây. Tham số `min_impurity_decrease` của API dùng đại lượng đã nhân hệ số này.

Mỗi con của A chứa \\(\\kern0pt 6/12\\) số thẻ. Hai đóng góp entropy là \\(\\kern0pt 0.325011210824\\) và \\(\\kern0pt 0.5\\) bit. Với Gini, chúng là \\(\\kern0pt 5/36\\) và \\(\\kern0pt 1/4\\). Linh cộng:

$$
0.093284623230+0.325011210824+0.5
=0.918295834054,
$$
$$
\\frac1{18}+\\frac5{36}+\\frac14=\\frac49.
$$

Tổng trở về impurity gốc vì toàn bộ lá của bảng tự đặt đã thuần. Đây là kiểm tra số học, chưa phải đánh giá khả năng dự báo.

## Từ phép tính tay đến mã đã chạy

Đoạn mã sau được trích và rút gọn từ chương trình đầy đủ. Các hàm phụ trợ được định nghĩa trong tệp nguồn, nên đoạn trích không chạy độc lập.

```python
def entropy(rows):
    n = len(rows)
    if not n:
        return 0.0
    value = 0.0
    for count in counts(rows):
        if count:  # quy uoc 0*log2(0) = 0
            p = count / n
            value -= p * math.log2(p)
    return value

def gini(rows):
    if not rows:
        return 0.0
    n0, n1 = counts(rows)
    return 1.0 - (n0 / len(rows))**2 - (n1 / len(rows))**2

def thresholds(rows, feature):
    values = sorted({row[feature] for row in rows})
    return tuple((a + b) / 2 for a, b in zip(values, values[1:]))

def all_candidates(rows, criterion):
    result = []
    for feature in FEATURES:  # chi X1, X2; khong co id hay y
        for threshold in thresholds(rows, feature):
            gain, left, right = split_gain(
                rows, feature, threshold, criterion)
            result.append(dict(feature=feature, threshold=threshold,
                               gain=gain, left=left, right=right))
    return tuple(result)

def grow(rows, criterion, max_depth=None, min_samples_leaf=1, depth=0):
    node = Node(depth=depth, rows=tuple(rows), prediction=majority_label(rows))
    n0, n1 = counts(rows)
    if n0 == 0 or n1 == 0:
        return node
    if max_depth is not None and depth >= max_depth:
        return node
    candidate = best_split(rows, criterion, min_samples_leaf=min_samples_leaf)
    if candidate is None or candidate['gain'] <= 1e-15:
        return node
    node.feature, node.threshold = candidate['feature'], candidate['threshold']
    node.left = grow(candidate['left'], criterion, max_depth,
                     min_samples_leaf, depth + 1)
    node.right = grow(candidate['right'], criterion, max_depth,
                      min_samples_leaf, depth + 1)
    return node
```

Trong bản đầy đủ, `split_gain` tính impurity cha trừ trung bình impurity con có trọng số. `best_split` lọc điều kiện số mẫu mỗi lá rồi giữ ứng viên có gain lớn nhất; hòa trong dung sai `1e-15` thì giữ ứng viên trước theo thứ tự feature và midpoint. Lá chọn lớp đa số, hòa thì chọn 0. Log chạy ghi rõ hai dòng:

```text
root split (entropy)=X1<=0.5 gain=0.093284623230
root split (gini)=X1<=0.5 gain=0.055555555556
```

Đây là kết quả chương trình trên dữ liệu đã mã hóa, khớp phép tính tay ở gốc.

Cả hai lần dựng cây với `max_depth=2`, `min_samples_leaf=1` đều ghi bốn lá. Log ghi đúng các nhóm R01; R02–R06; R07,R08,R12; R09–R11, với số đếm lớp \\(\\kern0pt (1,0),(0,5),(0,3),(3,0)\\). Hai nút depth 1 đều hỏi X2; cây có ba nút trong và bốn lá.


Lần chạy entropy không giới hạn độ sâu cũng ghi `leaf count=4` và `singleton leaves=['R01']`. Nó không mọc thêm nhánh: bốn lá ở depth 2 đã thuần nên dừng. So sánh này cho thấy lá đơn tồn tại cả khi đặt depth 2 lẫn khi bỏ giới hạn; không được kể thành cây sâu hơn đã tạo nhiều lá hơn hoặc đã làm hiệu năng giảm. Không có train/test split trong lần chạy này.

## Dừng ở đâu, bỏ nhánh nào?

Trở lại bàn thẻ, Minh giữ R01 giữa hai ngón tay.

— Cây có đúng quy tắc mình đặt, nhưng một nhánh chỉ được đỡ bằng một thẻ.

Đó là điểm hữu ích của ví dụ khi nói về overfitting. Cây quá phức tạp có thể học những chi tiết riêng của mẫu thay vì cấu trúc có thể dùng cho dữ liệu mới; impurity huấn luyện thấp không đủ xác nhận khả năng tổng quát hóa. Lá đơn là một dấu hiệu cần xem xét, không phải phép đo overfitting. Muốn kết luận về sai số ngoài mẫu cần một thiết kế đánh giá thích hợp; lần chạy này chỉ cho thấy cấu trúc dễ làm ta tin quá mức.

Các điều kiện dừng giải quyết những câu hỏi khác nhau. `max_depth` giới hạn số tầng được đi xuống. `min_samples_split` yêu cầu nút cha có đủ mẫu để xét tách; `min_samples_leaf` yêu cầu từng con sau tách có đủ mẫu. Đặt `min_samples_split=2` vẫn có thể sinh lá một mẫu. Các giới hạn này cùng ngưỡng giảm impurity kiểm soát tăng trưởng ngay khi dựng cây, thường gọi là pre-pruning. Chương trình minh họa trên có kiểm purity, depth, min-leaf và gain dương; nó không triển khai riêng tham số min-split hay ngưỡng giảm impurity toàn cây như API.

Linh xếp ba lựa chọn bằng phép tính tay. Nếu dừng ở depth 1, lá trái đoán 1; lá phải hòa 3–3, quy ước đoán 0. Có bốn thẻ không khớp nhãn. Depth 2 cho bốn lá thuần. Nếu yêu cầu `min_samples_leaf=2`, B bị loại ngay vì cô lập R12; sau A, con trái cũng không được tách vì sẽ cô lập R01. Con phải vẫn tách được, để lại một thẻ không khớp ở lá trái \\(\\kern0pt (1,5)\\). Những số này là đối chiếu trên bảng tự đặt, không phải các lần chạy bổ sung hay phép chọn tham số đã thẩm định.

— Hoặc dựng rồi gộp nhánh trái lại? — Minh hỏi.

Đó là ý tưởng post-pruning: cân nhắc bỏ một nhánh sau khi cây đã được dựng. Cost-complexity pruning điều khiển đánh đổi giữa mức khớp và độ phức tạp của cây; API được đối chiếu cung cấp `ccp_alpha`, mặc định 0.0 không pruning, để điều khiển Minimal Cost-Complexity Pruning. Ở đây chúng tôi chỉ dùng khái niệm và ngữ nghĩa tham số ấy. Bản preview CART hỗ trợ phân hoạch và impurity decrease; phần pruning chỉ xuất hiện trong mục lục, không đủ cho một dẫn xuất đầy đủ. Chương trình stdlib không chạy post-pruning và không tìm alpha tối ưu.

Tôi yêu cầu Minh ghi cạnh phương án gộp nhánh: bớt hai lá thành một lá, nhưng phải chấp nhận không khớp một thẻ. Một lựa chọn có giá, dù giá ấy hiện chỉ được tính trên giấy.

## Đổi một nhãn, đổi câu hỏi đầu

Linh lấy một tờ giấy khác, ghi “Bản sao perturbation — không thay bảng gốc”. Cô đổi riêng R02 từ nhãn 1 sang 0. Gốc bản sao thành \\(\\kern0pt (5,7)\\), entropy \\(\\kern0pt h(7/12)=0.979868756651\\), Gini \\(\\kern0pt 35/72\\). Phép tính tay cho:

| Split trên bản sao tự đặt | IG (bit) | Giảm Gini |
| --- | ---: | ---: |
| A | 0.020720839624 | 1/72 |
| B | 0.068674396131 | 25/792 |
| C | 0.042776048498 | 1/36 |

Cả hai tiêu chí chuyển sang B, cô lập R12. Đây là minh họa độ nhạy trên một bản sao được thiết kế, không phải bootstrap hay kết quả trong log chạy. R02 lúc này còn có nhãn khác R03–R06 dù cùng tọa độ `(0,1)`; cây tất định chỉ dùng X1, X2 không thể tách các thẻ trùng đầu vào đó thành các dự đoán khác nhau bằng tăng depth.

Minh nhìn lại câu hỏi đầu vừa đổi. Chỉ một thẻ được sửa trên bản sao, nhưng các thẻ khác cũng sẽ đi qua một cấu trúc khác nếu dựng lại.

Greedy search chọn split tốt nhất ngay tại nút đang xét; nó không tối ưu đồng thời mọi cấu trúc cây có thể có trong tương lai. Cây có thể nhạy với biến động nhỏ của dữ liệu. Hai giới hạn này được tài liệu nêu cho phương pháp; ví dụ gốc của chúng tôi không chứng minh greedy thất bại, vì A thực sự dẫn đến cây thuần ở depth 2.

Để thấy hệ quả của câu hỏi đầu, tôi ép B trên bảng gốc bằng một sơ đồ tính tay riêng. Ở con trái, lượt tiếp theo chọn `X1 ≤ 0.5`. Khi dừng ở depth 2, ba lá có số đếm \\(\\kern0pt (1,5),(3,2),(0,1)\\), còn ba thẻ không khớp đa số. Muốn biểu diễn hết quy tắc cần thêm tầng. Một lá thuần sớm không nói hộ chi phí của những bước sau.

— Nếu đưa mã R vào thì nhớ được từng thẻ — Minh nói, rồi tự dừng ở chữ “nhớ”.

Tôi cho giả định ấy đi đến cuối: nếu coi mã duy nhất là đặc trưng categorical và cho một split nhiều nhánh theo từng mã, ta có mười hai lá đơn, impurity có trọng số zero, entropy gain bằng \\(\\kern0pt H\_0\\). Đó là ghi nhớ tên thẻ; phép chia giả định này không thuộc ba ứng viên CART nhị phân đã tính. Feature có nhiều giá trị cũng đặt ra câu hỏi về nhiều cơ hội thử threshold, nhưng bảng hiện tại không đo một thiên lệch tổng quát nào của loại feature đó.

Linh đẩy tờ bản sao sang một góc riêng. Cô muốn giữ cả hai bảng để lần sau còn phân biệt được cái đã thay đổi với cái chúng tôi chỉ tưởng là thay đổi.

## Chi phí và ranh giới của một chiếc lá

Với d đặc trưng và m hàng tại một nút, cách quét ngây thơ trong mã chấm mỗi candidate bằng cách duyệt lại hàng. Có tối đa bậc \\(\\kern0pt dm\\) candidate, nên phần chấm có thể lên tới \\(\\kern0pt O(dm^2)\\), cộng chi phí tạo giá trị phân biệt và sắp xếp. Một cách triển khai khác sắp từng feature rồi cập nhật bộ đếm lớp khi quét, đạt \\(O(dm\\log m)\\) cho sắp xếp và \\(\\kern0pt O(dm)\\) cho quét tại nút. Với depth tối đa D, cận đơn giản cho cách sau là \\(O(Ddn\\log n)\\); không giả định mọi cây đều cân bằng. Không được gán chi phí của bản quét tối ưu cho đoạn mã ngây thơ đã chạy.

Riêng cấu trúc đang xét có ba candidate ở gốc, một ở con trái, hai ở con phải: sáu lượt chấm. Đếm một lượt phân tuyến mỗi hàng cho mỗi candidate cho \\(3\\times12+1\\times6+2\\times6=54\\) lượt; đây không phải số phép toán CPU, vì mã còn đếm lớp, tính log và dựng tuple. Cây có bảy nút; một dự đoán theo cây sâu 2 cần hai phép so, tổng quát \\(\\kern0pt O(D)\\); lưu cấu trúc cây cần bậc số nút, chưa tính các bản sao hàng mà mã giáo dục giữ để in đối chiếu. Các con số ấy không phải benchmark độ trễ.

Tôi đặt một tọa độ giả định `(100,0)` ở ngoài mép hình. Cây vẫn đi qua `X1>0.5`, rồi `X2≤0.5`, đến lá nhãn 1 như `(1,0)` và `(2,0)`. Dự đoán của lá là hằng trên cả miền được định tuyến tới nó. Vì vậy mở rộng đầu vào vượt khoảng đã thấy không tạo một xu hướng ngoại suy mới; cây tiếp tục trả đầu ra của lá. Đường đi đọc được chỉ giải thích phép định tuyến, không tự chứng minh quan hệ nhân quả hay sự đáng tin ở vùng chưa có dữ liệu.

Minh bỏ thẻ giả định ấy ra khỏi bảng trước khi chụp lại. Tôi thấy cậu đã thôi tìm một nhánh hoàn hảo để kết thúc buổi làm việc. Cậu đang giữ các câu hỏi bên cạnh cây.

Trong dự án, tôi chỉ ghi cây đơn là phương pháp giảng giải ứng viên để cân nhắc. PC001 vẫn dành cho nghiên cứu, chưa có dataset hay mô hình được huấn luyện; các quyết định về nguồn dữ liệu, nhãn, thời điểm khả dụng và đánh giá vẫn mở. Bảng này không lấp chỗ trống nào bằng một kết quả PROMETHEUS.

Linh cất tờ bản sao đổi nhãn cùng tờ gốc.

— Nếu câu hỏi đầu của một cây có thể đổi như vậy, tôi muốn thử một nhóm cây. Nhưng phải nói rõ chúng khác nhau bằng cách nào và kết hợp bằng quy tắc gì.

— Nhiều cây có làm câu trả lời bớt phụ thuộc vào một thẻ không? — Minh hỏi.

— Đó là điều ta cần kiểm — tôi đáp. — Giữ nguyên cả R01 lẫn bản sao này. Ta sẽ cần chúng khi hỏi xem những cây ấy đang đồng ý vì có thêm bằng chứng, hay chỉ cùng nhớ một điều.

## Ghi chú thực thi

Mã nguồn và kết quả chưa công khai, nằm trong kho mã riêng của tác giả. Chương trình đầy đủ `tree_from_scratch.py` đã chạy bằng lệnh `.venv\Scripts\python.exe books\predictive-healthcare\chapters\ch011\tree_from_scratch.py`, với Python 3.12.9 và thư viện chuẩn. Không dùng NumPy hay scikit-learn. `experiment-output.txt` lưu kết quả. Đoạn mã trong chương được trích lược, dùng các hàm và lớp định nghĩa trong tệp đầy đủ nên không chạy độc lập.

## Tài liệu tham khảo và đọc thêm

- Breiman và cộng sự, *Classification and Regression Trees*, chuyên khảo về cây phân lớp và hồi quy. https://doi.org/10.1201/9781315139470
