---
title: "Chương 30: Một dự báo đáng tin cậy phải biết giới hạn của mình"
datePublished: 2026-12-15T04:51:22.356Z
cuid: cmxo84xhf000302pgaoi9casn
slug: predictive-healthcare-ch030
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Xếp đúng thứ tự đã đủ chưa?

Cuối tháng 10 năm 2026, sau buổi tìm hiểu mô hình sống sót sâu, tôi để hai dòng trên bảng từ buổi trước. Dòng thứ nhất là câu hỏi của Minh: nếu đường cong xác suất trông gọn mà tần suất quan sát không khớp, và mức không chắc chắn không được trình bày trung thực, dựa vào đâu để tin nó? Dòng thứ hai là câu khung: một đường cong nguy cơ chỉ có ích nếu xác suất của nó đáng tin và mức không chắc chắn được biểu diễn đúng.

Chúng tôi khép lại phần ghi chép từ buổi trước.

Minh đề xuất gửi xác suất ra nếu mô hình đã xếp hạng tốt. Linh hỏi: “Xếp đúng thứ tự có nói được rằng con số 0,8 nghĩa là gì không?” Tôi nhắc rằng hôm nay mọi số đều tính tay: không mô hình nào được huấn luyện và không lựa chọn dự án nào được chốt. Chúng tôi lấy một bảng nhỏ để tách hai câu hỏi ấy.

Mười hai hàng dưới đây là dữ liệu giả định, không phải người bệnh hay đầu ra của mô hình đã huấn luyện. Mỗi hàng có xác suất dự đoán `p = P̂(Y = 1)` và nhãn `Y ∈ {0, 1}`. Mọi phép tính trong buổi là minh họa, chưa chọn thông số hay hành động cho PROMETHEUS.

| id | `p` | `Y` |
|---:|---:|---:|
| 1 | 1/10 | 0 |
| 2 | 1/10 | 0 |
| 3 | 1/5 | 0 |
| 4 | 1/5 | 1 |
| 5 | 1/2 | 0 |
| 6 | 1/2 | 1 |
| 7 | 1/2 | 1 |
| 8 | 4/5 | 1 |
| 9 | 4/5 | 1 |
| 10 | 4/5 | 0 |
| 11 | 9/10 | 1 |
| 12 | 9/10 | 1 |

Minh đếm các cặp dương–âm. Có bảy hàng dương, id `4, 6, 7, 8, 9, 11, 12`, và năm hàng âm, id `1, 2, 3, 5, 10`. Trong `35` cặp, `26` cặp có điểm dương cao hơn điểm âm, `4` cặp ngược thứ tự và `5` cặp hòa. Bảng này không có thời gian hay chân trời dự báo, nên chúng tôi giữ số đếm, không chuyển nó thành chỉ số sống sót.

“Thứ tự trông khá gọn,” Minh nói. Linh đáp: “Giờ giữ nguyên thứ tự và xem giá trị xác suất có đứng vững không.”

## Hiệu chuẩn là khớp nhau giữa xác suất nói ra và tần suất quan sát

Nếu gom nhiều dự đoán quanh mức 0,8, ta muốn tần suất biến cố trong nhóm ấy cũng gần 80%. Đó là trực giác của hiệu chuẩn xác suất lớp dương. Với `p̂` là xác suất dự đoán cho `Y = 1`, định nghĩa lý tưởng là `P(Y = 1 | p̂ = p) = p`.

Có một định nghĩa khác dành cho độ tin cậy của nhãn được dự đoán. Gọi `Ŷ` là nhãn đứng đầu và `P̂` là độ tin cậy dành cho nhãn ấy, hiệu chuẩn nhãn hàng đầu viết `P(Ŷ = Y | P̂ = p) = p`. Hai điều kiện nhóm dự đoán theo hai đại lượng khác nhau. Điều kiện thứ nhất không tự suy ra từ điều kiện thứ hai.

Trong mẫu hữu hạn, nhất là khi xác suất liên tục, khó đo tần suất tại từng giá trị chính xác. Ta gom dự đoán vào các khoảng, thường gọi là bin, rồi so sánh xác suất trung bình với tần suất dương trong từng bin. Số hàng đi kèm rất quan trọng vì một điểm trên biểu đồ không tự cho biết có bao nhiêu quan sát tạo ra nó.

Để tóm tắt sai lệch, chúng tôi dùng ECE, sai số hiệu chuẩn kỳ vọng theo cách chia bin. Với `n` hàng và `M` bin đều, lấy `I_m = ((m−1)/M, m/M]`. Gọi `B_m` là tập hàng trong bin, `acc(B_m)` là tần suất dương, `conf(B_m)` là xác suất trung bình. Khi đó

`ECE = Σ_{m=1..M} (|B_m|/n) · |acc(B_m) − conf(B_m)|`.

Trong phép xấp xỉ này, mô hình hiệu chuẩn hoàn hảo có `acc(B_m) = conf(B_m)` ở mọi bin, nên ECE bằng 0. Bin trống đóng góp 0; cách lấy trung bình có trọng số vẫn có thể che lệch trong từng bin và phụ thuộc cách chia. [Guo và cộng sự](https://arxiv.org/abs/1706.04599) trình bày ECE theo các bin đều, đồng thời dẫn công trình trước đó cho thước đo này.

Linh chọn `M = 5`. Theo quy ước đóng bên phải, B1 chứa id 1–4, B2 trống, B3 chứa id 5–7, B4 chứa id 8–10 và B5 chứa id 11–12.

| Bin `I_m` | id | `n_m` | `p` trung bình (`conf`) | Tần suất quan sát (`acc`) | `\|gap\|` | Đóng góp vào ECE |
|---|---|---:|---:|---:|---:|---:|
| B1 `(0, 1/5]` | 1, 2, 3, 4 | 4 | 3/20 = 0,150000 | 1/4 = 0,250000 | 1/10 | 1/30 |
| B2 `(1/5, 2/5]` | — | 0 | — trống | — trống | — | 0 |
| B3 `(2/5, 3/5]` | 5, 6, 7 | 3 | 1/2 = 0,500000 | 2/3 = 0,666667 | 1/6 | 1/24 |
| B4 `(3/5, 4/5]` | 8, 9, 10 | 3 | 4/5 = 0,800000 | 2/3 = 0,666667 | 2/15 | 1/30 |
| B5 `(4/5, 1]` | 11, 12 | 2 | 9/10 = 0,900000 | 1 = 1,000000 | 1/10 | 1/60 |

Cộng các đóng góp được `ECE(M = 5) = 1/30 + 0 + 1/24 + 1/30 + 1/60 = 15/120 = 1/8 = 0,125000`. B2 không có quan sát nên không có điểm để vẽ; nối qua khoảng trống sẽ tạo ra một điểm không tồn tại.

Linh đọc lại bằng lời thường dân: “ECE là tổng phần lệch giữa tần suất thật và `p` trung bình của từng bin; bin nào nhiều hàng thì nặng cân hơn, còn bin trống thì để trống, không nối qua.” Tôi nhắc rằng mỗi bin phải luôn đi kèm số lượng hàng của nó.

Ở B1, B3 và B5, tần suất dương cao hơn xác suất trung bình. B4 lệch theo chiều ngược lại. Số đếm cặp hỏi hàng dương có đứng trên hàng âm hay không. Bảng hiệu chuẩn hỏi con số dự đoán có khớp tần suất ở vùng đó hay không. Một phép đổi tăng nghiêm ngặt có thể giữ mọi thứ tự và hòa nhau, đồng thời thay đổi các xác suất; vì vậy ngay cả thứ tự hoàn hảo cũng không suy ra giá trị đã hiệu chuẩn.

Minh sửa đề xuất ban đầu: “Đếm được nhiều cặp đúng thứ tự vẫn chưa đủ để tin giá trị xác suất.”

## Một con số ECE phụ thuộc vào cách cắt bin

Trước khi tính tiếp, chúng tôi chọn hai phép kiểm để tránh chỉ tìm con số đẹp. Phép đầu tính ECE với `M = 2` trên cùng mười hai hàng. Phép sau đo độ lệch trung bình chung, lấy ECE với `M = 5` làm mốc so sánh. Với `M = 2`, cạnh quy ước cũ cho bin `(0, 1/2]` chứa id 1–7 với `p` trung bình `3/10 = 0,300000` và tần suất `3/7 = 0,428571`, đóng góp `3/40`. Bin `(1/2, 1]` chứa id 8–12 với `p` trung bình `21/25 = 0,840000` và tần suất `4/5 = 0,800000`, đóng góp `1/60`. Tổng là `ECE(M = 2) = 3/40 + 1/60 = 11/120 = 0,091667`, khác `1/8` đúng `1/30` trên cùng một bảng. Linh hỏi: “Đổi quy ước cạnh thì sao?” Tôi giải thích rằng hôm nay mọi bin đều đóng bên phải. Nếu cắt lại bằng quy ước nửa mở `[lo, hi)` với bin cuối đóng cả hai đầu, riêng `M = 2` sẽ cho `7/120` thay vì `11/120`. Quy ước cạnh là một phần của con số; vì vậy khi báo ECE, ta phải nói rõ quy ước này.

Khoảng lệch tổng thể tôi tính bằng một quy ước dấu viết thẳng trên bảng: **gap = mean(p) − mean(y)**. Tổng `p` là `2(1/10) + 2(1/5) + 3(1/2) + 3(4/5) + 2(9/10) = 63/10`, nên `mean(p) = 21/40 = 0,525000`; tổng `y` là `7`, nên `mean(y) = 7/12 = 0,583333`. Hiệu theo quy ước đã khai là `21/40 − 7/12 = −7/120 = −0,058333`: trên bảng giả định này, xác suất dự đoán trung bình nằm dưới tần suất quan sát trung bình. Linh chỉ dấu của từng bin: B4 có dấu `freq − conf = −2/15` còn B1, B3, B5 dương, nên tổng thể có thể trông yên hơn từng bin. Chênh lệch tổng thể không thay thế bảng bin. Buổi này chúng tôi không tính hay diễn giải độ dốc hiệu chuẩn.

## Đổi giá trị mà giữ nguyên thứ tự: phép thử nhiệt độ được gán

Để thấy giá trị xác suất có thể thay đổi trong khi thứ tự giữ nguyên, chúng tôi thử phép biến đổi nhiệt độ như một nhiễu có kiểm soát, không phải thuốc chữa. Temperature scaling chia mọi logit cho số dương duy nhất `T`: `q̂_i = max_k softmax(z_i/T)_k`; `T = 1` trả lại xác suất gốc, `T > 1` làm mềm phân phối, quy trình chuẩn tối ưu `T` theo mất mát log trên tập hợp lệ giữ riêng, và phép chia không đổi cực đại softmax nên nhãn argmax không đổi. Dạng nhị phân: chia logit cho `T` tương đương `odds_T = odds^{1/T}`. Với `T > 0`, `p_T ≥ 1/2 ⇔ odds^{1/T} ≥ 1 ⇔ odds ≥ 1 ⇔ p ≥ 1/2`, và hàm tăng nghiêm ngặt theo `p` — nên thứ tự, hòa nhau và phía của ngưỡng một phần hai đều bảo toàn.

Hôm nay `T = 2` là số được *gán* trong buổi học, không phải số được fit. Vì odds của năm giá trị riêng biệt đều là số chính phương hữu tỉ nên Linh cộng tay bằng căn odds: với `p = 1/10`, odds `1/9` có căn `1/3` nên `p_T = (1/3)/(4/3) = 1/4`; với `p = 1/5`, odds `1/4` có căn `1/2` nên `p_T = 1/3`; `p = 1/2` giữ nguyên `1/2`; `p = 4/5`, odds `4` có căn `2` nên `p_T = 2/3`; và `p = 9/10`, odds `9` có căn `3` nên `p_T = 3/4`.

| `p` | odds `p/(1−p)` | Căn odds | `p_T` ở `T = 2` |
|---:|---:|---:|---:|
| 1/10 | 1/9 | 1/3 | 1/4 |
| 1/5 | 1/4 | 1/2 | 1/3 |
| 1/2 | 1 | 1 | 1/2 |
| 4/5 | 4 | 2 | 2/3 |
| 9/10 | 9 | 3 | 3/4 |

Linh đếm lại cặp dương–âm dưới `p_T`: vẫn `26` hòa hợp, `4` lệch, `5` hòa. Nhưng các giá trị đã rời chỗ.

 Tổng `p_T = 2(1/4) + 2(1/3) + 3(1/2) + 3(2/3) + 2(3/4) = 37/6`, nên `mean(p_T) = 37/72 = 0,513889`; khoảng lệch tổng thể mới là `37/72 − 7/12 = −5/72 = −0,069444`. Cắt lại bin từ các giá trị `p_T` với `M = 5` và cùng quy ước cạnh cho `ECE_T = 1/72 + 1/24 + 1/24 = 7/72 = 0,097222`. 

Linh nhắc chúng tôi đọc hai kết quả cùng nhau. Thứ nhất, `T = 2` do chúng tôi gán sáng nay — không ai tối ưu nó bằng NLL trên dữ liệu hợp lệ giữ riêng — nên `7/72 < 1/8` chỉ là số học trên dữ liệu giả định này, không phải tuyên bố temperature scaling “hiệu quả”. Thứ hai, hai thước giá trị đi ngược nhau: ECE giảm còn độ lớn khoảng lệch tổng thể tăng từ `7/120` lên `5/72`; chọn một con số thuận lợi để kể chuyện là đang gọt bảng.

## Hai lựa chọn hiệu chuẩn hậu kỳ khác — và tiền đề dữ liệu độc lập

Minh hỏi vì sao không fit luôn một bộ hiệu chuẩn lên mười hai hàng. Tôi đáp: fit lên chính hàng đang phán xét là đọc đáp án. Ở mức tài liệu, Platt/sigmoid học một logistic hai tham số ánh xạ đầu ra của bộ phân loại thành xác suất; khi có xác suất thì đầu vào là `logit(p̂)`, tham số fit bằng hợp lí tối đa, với cảnh báo giả định logistic có thể sai với dạng lệch khác — nhất là dữ liệu rất mất cân bằng. Isotonic fit một hàm bậc thang không giảm, tối thiểu hóa sai số bình phương: chỉ ràng đơn điệu nên sửa được mọi méo mó đơn điệu, nhưng dễ khớp quá mức trên dữ liệu nhỏ. Tài liệu hướng dẫn thường nêu mốc hơn khoảng một nghìn mẫu để giảm nguy cơ này; bậc thang cũng tạo hòa nhau và có thể đổi thước xếp hạng sau hiệu chuẩn. Tiền đề chung: bộ hiệu chuẩn phải fit trên dữ liệu độc lập với dữ liệu huấn luyện, tốt nhất là tập giữ riêng cùng phân phối; sau đó đánh giá trên dữ liệu riêng chưa dùng để fit bộ hiệu chuẩn. Fit trên đầu ra huấn luyện kéo xác suất về phía 0 và 1, khiến đánh giá bị thiên lệch. Không hệ số Platt, đường isotonic hay nhiệt độ tối ưu nào được fit hôm nay.

## Điểm Brier cho biết điều gì?

Linh đề nghị: “Tôi cộng `(p − y)²` từng hàng — thêm một thước giá trị, mẫu số vẫn là mười hai hàng.” Tôi lưu ý phạm vi của nó. Brier là điểm số xác suất tổng hợp; theo phân rã Murphy, các điểm số đúng thực sự chặt chẽ như Brier đồng thời phản ánh độ tin cậy của xác suất, khả năng phân biệt (độ phân giải) và phần ngẫu nhiên của kết quả. Vì các thành phần cùng đi vào một con số, Brier thấp hơn tự nó không chứng minh mô hình được hiệu chuẩn tốt hơn. Cộng tay trên mười hai hàng giả định: nhóm âm tính cộng `1/100 + 1/100 + 1/25 + 1/4 + 16/25 = 19/20`; nhóm dương tính cộng `16/25 + 1/4 + 1/4 + 1/25 + 1/25 + 1/100 + 1/100 = 31/25`. Tổng cộng `219/100`; chia cho `12` được **`Brier = 73/400 = 0,182500`**. Con số này không chứng nhận hiệu chuẩn, không đổi số đếm cặp thành một chỉ số xếp hạng, và không mang nghĩa lâm sàng nào.

## Khi nói không chắc chắn, ta đang hỏi điều gì?

Một kết quả có thể khó dự đoán vì bản thân kết quả còn ngẫu nhiên ngay cả khi đã biết xác suất có điều kiện. Ta cũng có thể chưa biết mô hình hoặc các tham số đủ rõ. Hai câu hỏi này thường được gọi bằng các thuật ngữ aleatoric và epistemic.

Có thể xem độ phân tán giữa nhiều mô hình được huấn luyện riêng (deep ensemble), hoặc giữa nhiều lần chạy có dropout Monte Carlo (MC dropout), như một dấu hiệu tham khảo về mức bất định của mô hình. Ở đây chúng tôi chưa xác minh cách thực hiện hay cách gán độ phân tán đó cho từng loại bất định. Một con số phân tán tự nó chưa cho biết nhãn thật có nằm trong một tập dự báo với tần suất nào. Để trả lời câu hỏi sau, chúng tôi tìm hiểu split conformal.

## Split conformal: cắt dữ liệu trước, tính ngưỡng sau

Ý tưởng là dùng những cặp dữ liệu dành riêng để đo mức sai lệch thường gặp, rồi đưa vào tập dự báo mọi nhãn có độ sai lệch không vượt ngưỡng. Mô hình đã được xác định trước khi tính điểm trên tập hiệu chuẩn. Điểm không khớp `s(x, y)` càng lớn thì nhãn `y` càng không phù hợp với đầu ra tại `x`.

Với `n` điểm hiệu chuẩn và mức sai số `0 < α < 1`, sắp điểm tăng dần và đặt `k = ⌈(n+1)(1−α)⌉`. Nếu `k ≤ n`, lấy `q̂` là điểm thứ `k`. Nếu `k = n+1`, lấy `q̂ = +∞`. Tập dự báo là `C(x) = {y: s(x, y) ≤ q̂}`. Quy ước vô cùng xử lý trường hợp mẫu hiệu chuẩn quá nhỏ so với mức độ phủ mong muốn.

Tập hiệu chuẩn phải tách khỏi dữ liệu dùng để xây dựng mô hình. Bảo đảm còn cần các điểm hiệu chuẩn và điểm kiểm tra mới hoán đổi được khi mô hình đã cố định. [Angelopoulos và Bates](https://arxiv.org/abs/2107.07511) trình bày cách dựng này và phạm vi của độ phủ biên. Bảng giả định của chúng tôi chỉ minh họa phép tính, chưa kiểm chứng các tiền đề trên dữ liệu thực.

Trước khi tính, tôi chia bảng như sau. **id 1–8 là tập hiệu chuẩn, id 9–12 là tập kiểm tra**, với `α = 1/4` được gán cho buổi học. Điểm số nhị phân là `s = |y − p|`. Linh đọc tám điểm theo thứ tự id: “id 1 `1/10`, id 2 `1/10`, id 3 `1/5`, id 4 `4/5`, id 5 `1/2`, id 6 `1/2`, id 7 `1/2`, id 8 `1/5`. Sắp xếp tăng dần: `1/10, 1/10, 1/5, 1/5, 1/2, 1/2, 1/2, 4/5`.” Chỉ số phân vị đi theo dạng thống kê thứ tự: `k = ⌈(n_cal + 1)(1 − α)⌉ = ⌈9 × 3/4⌉ = ⌈27/4⌉ = 7`, nên `q̂` là điểm nhỏ thứ bảy trong tám điểm đã sắp, tức `q̂ = 1/2`.

Chỉ bảy trong tám hàng hiệu chuẩn có `s ≤ q̂` — chỉ id 4 với `s = 4/5` nằm ngoài — và Linh gạch ngay dưới con số `7/8`: đây là số đếm hữu hạn trên chính tập đã dùng để lấy ngưỡng, không phải phép kiểm của đảm bảo biên. Tôi tính tập phân loại cho nhánh kiểm tra bằng `C = {y ∈ {0, 1} : |y − p| ≤ 1/2}`:

| id kiểm tra | `p` | Khoảng cách tới `y = 0` | Khoảng cách tới `y = 1` | Tập `C` | `y` quan sát | Đạt? |
|---:|---:|---:|---:|---|---:|:---:|
| 9 | 4/5 | 4/5 > 1/2 | 1/5 ≤ 1/2 | `{1}` | 1 | đạt |
| 10 | 4/5 | 4/5 > 1/2 | 1/5 ≤ 1/2 | `{1}` | 0 | trượt |
| 11 | 9/10 | 9/10 > 1/2 | 1/10 ≤ 1/2 | `{1}` | 1 | đạt |
| 12 | 9/10 | 9/10 > 1/2 | 1/10 ≤ 1/2 | `{1}` | 1 | đạt |

Linh đọc lại: “Ngưỡng `q̂` là điểm sai lệch thứ bảy trong tám điểm hiệu chuẩn, bằng `1/2`; nhãn nào cách `p` không quá `1/2` thì vào tập. Trên bốn hàng kiểm tra, ba nhãn thật nằm trong tập.” Tôi nhắc rằng `3/4` và `7/8` chỉ là số đếm của ví dụ, chưa kiểm chứng bảo đảm thống kê.

Lấy riêng id 9 để nhìn cả hai cách đọc: tập phân loại là `{1}` vì `|0 − 4/5| = 4/5 > 1/2` còn `|1 − 4/5| = 1/5 ≤ 1/2`. Dải số `[p − q̂, p + q̂] = [3/10, 13/10]` cắt vào `[0, 1]` cho `[3/10, 1]` — tôi ghi chú ngay cạnh đó bằng chữ nhỏ: đây chỉ là minh họa số học của `p ± q̂` trên hàng giả định. Đây là ví dụ phân loại nhị phân, chưa chứng thực một khoảng hồi quy conformal. Một bài toán hồi quy cần biến đích, mô hình, điểm không khớp và dữ liệu hiệu chuẩn phù hợp. Có thể dùng phần dư tuyệt đối quanh dự đoán điểm để tạo khoảng đối xứng, còn một số biến thể dùng các dự đoán phân vị. Kiểm tra biên bằng các `p*` giả định với cùng `q̂`: `p* = 1/10` cho `{0}`, `p* = 1/2` cho `{0, 1}` vì cả hai khoảng cách đều bằng `1/2` và phép thuộc là `≤`, `p* = 9/10` cho `{1}`. Đếm hữu hạn trên nhánh kiểm tra là `3/4` đạt với id 10 trượt.

Trên bốn hàng kiểm tra, ba nhãn thật nằm trong tập. Kết quả `3/4` này và số `7/8` trên chính tập hiệu chuẩn đều là số đếm của ví dụ, chưa xác nhận bảo đảm thống kê.

Trong thiết lập phù hợp, bảo đảm là `P(Y ∈ C(X)) ≥ 1 − α`. Đây là độ phủ biên, tính trung bình qua tính ngẫu nhiên của tập hiệu chuẩn và điểm kiểm tra mới. Nó không hứa mức phủ ấy cho từng giá trị `X`, nhóm con hay người bệnh. Với một tập hiệu chuẩn đã cố định, độ phủ thực tế cũng có thể dao động. Khi có nhiều điểm hòa, độ phủ có thể vượt mức mục tiêu; vì vậy ở đây tôi chỉ nêu cận dưới và không khôi phục một cận trên chung.

Nếu phân phối thay đổi khiến tính hoán đổi không còn đúng, bảo đảm chuẩn không tự tồn tại. Có các mở rộng dùng trọng số với giả định riêng về dịch chuyển, nhưng chúng không bảo đảm cho mọi dạng drift. Xem thêm [Barber và cộng sự](https://doi.org/10.1214/23-aos2276).

Minh hỏi liệu có thể hoãn dự đoán khi mô hình thiếu tự tin. Đó là một câu hỏi khác, được nghiên cứu trong dự báo chọn lọc. Trong thủ tục Learn-then-Test, ngưỡng `λ̂` được chọn từ dữ liệu hiệu chuẩn bằng cách kiểm soát cận trên của sai số trên phần dự đoán được giữ lại. Nếu dữ liệu hiệu chuẩn và điểm kiểm tra là i.i.d., thủ tục này bảo đảm `P(Y_test = Ŷ(X_test) | P̂(X_test) ≥ λ̂) ≥ 1 − α` với xác suất ít nhất `1 − δ` trên dữ liệu hiệu chuẩn. Tập conformal lớn không tự tạo ra bảo đảm chọn lọc đó. Hôm nay nhóm chưa chọn ngưỡng hoãn, chưa hoãn quyết định nào và không trộn dự báo chọn lọc với phát hiện điểm ngoại lai.

## Từ xác suất đến quyết định

Lan quay lại câu hỏi mở đầu: “Một xác suất đã hiệu chuẩn vẫn chưa phải quyết định chăm sóc. Độ phủ trung bình của một tập cũng không phải lời hứa cho từng người bệnh.”

Trên bảng nhỏ, các bin có thể lệch dù thứ tự giữ nguyên. ECE đổi khi đổi cách chia, còn phép biến đổi nhiệt độ làm ECE giảm và độ lớn chênh lệch trung bình tăng. Tập conformal có một lần bỏ sót trong bốn hàng kiểm tra. Những quan sát ấy giúp chúng tôi đặt câu hỏi tốt hơn, chưa đủ để chọn mô hình, ngưỡng hay hành động lâm sàng.

Các giá trị `M ∈ {2, 5}`, `T = 2` và `α = 1/4` chỉ được gán cho ví dụ. Mười hai hàng không thể xác nhận độ ổn định hiệu chuẩn hay độ phủ. PROMETHEUS vẫn là dự án hư cấu, chưa chọn tập dữ liệu, chưa huấn luyện trên dữ liệu thật và chưa được xác thực lâm sàng.

Minh đổi hướng sang câu hỏi kế: “Vậy khi mỗi nguồn dữ liệu đưa ra một đường cong nguy cơ riêng, ta kết hợp chúng thế nào để điểm số cuối cùng không chỉ là thứ tự của một nguồn?” Linh nối ngay: “Và mỗi nguồn có phải được neo về cùng một thời điểm dự báo không — nguồn đến muộn không được phép chui vào rồi kéo cả đường cong sang tương lai?” Chúng tôi để câu hỏi kết hợp các nguồn và căn chỉnh thời điểm dự báo cho buổi tiếp theo.

## Tài liệu tham khảo và đọc thêm

- [Guo và cộng sự, On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599) — hiệu chuẩn, ECE và temperature scaling.
- [Niculescu-Mizil và Caruana, Predicting good probabilities with supervised learning](https://doi.org/10.1145/1102351.1102430) — khảo sát Platt scaling và isotonic.
- [Angelopoulos và Bates, A Gentle Introduction to Conformal Prediction](https://arxiv.org/abs/2107.07511) — split conformal và độ phủ biên.
- [Barber và cộng sự, Conformal prediction beyond exchangeability](https://doi.org/10.1214/23-aos2276) — mở rộng khi tính hoán đổi bị vi phạm.
