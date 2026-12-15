---
title: "Chương 28: Đi tìm nguy cơ thay đổi theo thời gian"
datePublished: 2026-12-15T04:51:11.484Z
cuid: cmxo84p4q000008jmewzj6gb2
slug: predictive-healthcare-ch028
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

## Hazard gấp đôi, nguy cơ có gấp đôi?

“Hazard bằng hai thì nguy cơ cũng gấp đôi?” Minh hỏi khi chúng tôi còn đang nhìn tập nguy cơ của buổi trước.

Trong buổi làm việc cuối tháng 10 năm 2026, Kaplan–Meier giúp nhóm theo dõi ai còn có thể gặp biến cố tại từng thời điểm. Lần này, chúng tôi thêm một đặc điểm của từng người vào cách tính, rồi xem hệ số thu được thực sự nói lên điều gì.

Buổi trước chỉ ghi ai còn trong tập nguy cơ, ai đã gặp biến cố và ai dừng được quan sát; chưa có biến giải thích. Câu hỏi Lan để lại là: nếu một đặc điểm làm thay đổi hazard ngay tại thời điểm đang xét, thay vì chỉ giúp đoán nhãn đã hoàn tất ở cuối kỳ, ta diễn đạt điều đó bằng mô hình nào và phải kèm giả định gì? Cox là một cách thử để học cách đọc hệ số, chưa phải lựa chọn cho dự án.

Các bộ số dưới đây được đặt ra để học cách tính. PROMETHEUS vẫn là dự án nghiên cứu hư cấu, chưa chọn tập dữ liệu, chưa huấn luyện trên dữ liệu thật và chưa xác thực lâm sàng. Không phép tính nào trong buổi này chọn đặc điểm, mô hình hay hành động cho dự án.

## Cox: đường nền chung và hệ số nhân

Hãy hình dung mọi người cùng chia sẻ một đường hazard nền, tức cường độ xảy ra biến cố theo thời gian. Đặc điểm của mỗi người thay đổi đường đó bằng một hệ số nhân. Với hồ sơ tham chiếu `x=0`, mô hình Cox có dạng

$$h(t|x)=h\_0(t)\\exp(x'\\beta).$$

Ở đây `t` là thời gian, `h(t|x)` là hazard tại `t` của hồ sơ `x`, có đơn vị nghịch đảo thời gian. `h₀(t)` là hazard của hồ sơ tham chiếu, `x` là vectơ đặc điểm và `β` là vectơ hệ số. [Cox mô tả](https://doi.org/10.1111/j.2517-6161.1972.tb00899.x) dạng hazard gồm một hàm theo biến giải thích nhân với một hàm thời gian tùy ý, cùng cách suy luận bằng likelihood có điều kiện.

Cũng có cách viết căn giữa `h(t|x)=h₀(t)exp((x−x̄)'β)`. Tài liệu không định nghĩa ngay cạnh công thức rằng `x̄` nhất thiết là trung bình mẫu. Một phương thức vẽ trong cùng tài liệu gọi đường nền là đường tại “trung bình của tập dữ liệu gốc”, nên ở đây tôi chỉ xem `x̄` là quy ước căn giữa được in, không suy thêm về ruột phần mềm. Đường nền khi ấy thuộc hồ sơ tham chiếu dùng để căn giữa. Vì `−x̄'β` giống nhau giữa các hồ sơ, nó triệt tiêu khi lấy tỉ số; phép căn giữa đổi hồ sơ mà đường nền mô tả, không đổi tỉ số giữa hai hồ sơ.

Có một khác biệt trong cùng tài liệu: lớp spline viết hazard tích lũy bằng `H₀(t)exp(x'β)`, không căn giữa. Vì vậy, khi dùng đường sống sót tham chiếu, cần nêu hồ sơ tham chiếu theo đúng cách tham số hóa đang nói tới.

Ở cách mặc định được tài liệu mô tả, Cox bán tham số dùng Breslow để ước lượng đường nền tại các thời điểm quan sát; phần đặc điểm giữ dạng nhân mũ, còn đường nền không bị ép vào một họ hàm đặt sẵn. Tài liệu nhóm đọc nêu tên và vai trò của Breslow nhưng không in công thức, nên chúng tôi không suy diễn cách tính. Các lựa chọn tham số thay thế được chọn qua `baseline_estimation_method`: spline bậc ba với nút định trước hoặc giá trị từng đoạn với điểm gãy định trước. Chúng tôi chỉ gọi tên các cách biểu diễn này, chưa tính đường nền nào.

## Partial likelihood: vì sao đường nền biến mất

Tôi dựng sáu hồ sơ A–F để tính thử, với đơn vị thời gian tùy ý, không chẩn đoán, ngưỡng hay ý nghĩa lâm sàng gán cho `x`. Mỗi người mang `(thời gian, δ, x)`, trong đó `δ=1` là biến cố, `δ=0` là dừng quan sát và `x` là đặc điểm nhị phân: A `(2,1,1)`, B `(3,0,0)`, C `(5,1,0)`, D `(6,0,1)`, E `(8,1,1)`, F `(10,0,0)`. Không thời gian nào trùng nhau. Tôi chọn điểm đánh giá `β = ln 2` để dễ tính tay: `exp(βx)` bằng 2 khi `x=1`, bằng 1 khi `x=0`. Đó là giá trị được chọn, không phải hệ số được tối đa hoá; không sai số chuẩn hay khoảng tin cậy nào được suy ra.

Xét thời điểm sự kiện phân biệt `t_i` có đúng một sự kiện, và tập nguy cơ `R(t_i)` ngay trước `t_i` — những người còn trong quan sát, chưa sự kiện. Điều kiện hoá vào đúng một sự kiện tại `t_i`, xác suất người có sự kiện là `i` tỉ lệ với hazard: `h(t_i|x_i) / Σ_{j∈R(t_i)} h(t_i|x_j)`. Thay dạng Cox vào, tử số là `h0(t_i)exp(x_i'β)` và mọi số hạng mẫu số đều mang cùng thừa số `h0(t_i)`:

`h(t_i|x_i) / Σ_j h(t_i|x_j) = h0(t_i)exp(x_i'β) / Σ_j h0(t_i)exp(x_j'β) = exp(x_i'β) / Σ_j exp(x_j'β)`.

Thừa số chung `h0(t_i)` triệt tiêu; dạng căn giữa cũng vậy vì `exp(-x̄'β)` chung cho mọi tử số và mẫu số. Tích các tỉ số này qua các thời điểm sự kiện phân biệt là hàm hợp lý từng phần tại `β` đã chọn. Đánh giá tại `β = ln 2` là đánh giá, không phải fit; suy diễn đứng trong phạm vi một sự kiện mỗi thời điểm, biến giải thích đường nền cố định, quy ước về tập nguy cơ đã nêu.

Linh hỏi: “Mẫu số gồm những ai?” Minh đọc tên từng người còn trong tập nguy cơ, rồi cộng trọng số của họ. Tại `t=2` còn A–F, trọng số `2+1+1+2+2+1=9`, A có sự kiện trọng số 2: `2/9`. Tại `t=5` A đã sự kiện, B dừng ở 3, còn C,D,E,F: trọng số `1+2+2+1=6`, C trọng số 1: `1/6`. Tại `t=8` C đã sự kiện, D dừng ở 6, còn E,F: trọng số `2+1=3`, E trọng số 2: `2/3`.

| `t` | Tập nguy cơ ngay trước | Mẫu số | Tử số | Số hạng |
|---:|---|---:|---:|---:|
| 2 | A,B,C,D,E,F | 9 | A: 2 | 2/9 |
| 5 | C,D,E,F | 6 | C: 1 | 1/6 |
| 8 | E,F | 3 | E: 2 | 2/3 |

Tích tại điểm đã chọn là `(2/9)(1/6)(2/3)=2/81 ≈ 0.0246913580`; logarit là `ln(2/9)+ln(1/6)+ln(2/3) ≈ -3.7013019741`. Đây là phép tính minh họa ở `β=ln2`, không phải mô hình được fit.

## HR = 2 không phải nguy cơ gấp đôi

Minh quay lại câu hỏi ban đầu. “Vậy có thể nói nguy cơ gấp đôi chưa?” Trong dạng Cox, hai hồ sơ khác nhau một đơn vị ở một biến giải thích có tỉ số hazard `h(t|x+e_j)/h(t|x)=exp(β_j)` tại mọi `t`, đường nền và căn giữa triệt tiêu. Tài liệu gọi `hazard_ratios_` là `exp` của các hệ số. Tại điểm hôm nay tỉ số đó là `exp(ln2)=2` — một tỉ số hazard tức thời, chưa phải tỉ số nguy cơ tích lũy.

Nếu hồ sơ có hazard bằng hằng số `r` lần tham chiếu, `h(t|x)=r·h_ref(t)`, thì hazard tích lũy là `H(t|x)=r·H_ref(t)`. Với `S` là xác suất sống sót, dùng quan hệ quần thể liên tục `S=exp(-H)` đã suy ra ở buổi sắp xếp tập nguy cơ, được `S(t|x)=S_ref(t)^r`, với tham chiếu là hồ sơ `x=0` của cách viết tay hôm nay.

Với `r=2`, Linh tính trên bốn giá trị `S_ref` giả định, không phải ước lượng của một nhóm người:

| `S_ref` | `S_ref²` | Nguy cơ tham chiếu | Nguy cơ hồ sơ `x` | Tỉ số nguy cơ |
|---:|---:|---:|---:|---:|
| 0.95 | 0.9025 | 0.05 | 0.0975 | 1.95 |
| 0.90 | 0.81 | 0.10 | 0.19 | 1.90 |
| 0.80 | 0.64 | 0.20 | 0.36 | 1.80 |
| 0.50 | 0.25 | 0.50 | 0.75 | 1.50 |

Trong bảng, `S_exp=S_ref²` và tỉ số là nguy cơ của hồ sơ đang xét chia cho nguy cơ tham chiếu.


Khi `S_ref ≠ 1`, đại số cho `(1-S_ref²)/(1-S_ref)=1+S_ref`. Bài học tách hai thứ: HR `2` là tỉ số hazard tức thời tại `t` theo định nghĩa mô hình, không phụ thuộc đường nền; tỉ số nguy cơ tích lũy tới `t` bằng `1+S_ref(t)` với `r=2`, phụ thuộc đường nền, mốc và mức nguy cơ tham chiếu, chỉ tiến về 2 khi `S_ref→1` và về 1 khi `S_ref→0`. Nên “HR = 2 nghĩa là nguy cơ gấp đôi” sai như phát biểu tổng quát.

Minh đọc hàng `0.80`: “Nguy cơ là `0.20` và `0.36`, tỉ số `1.80`. Hazard gấp đôi tại cùng thời điểm chưa có nghĩa nguy cơ tới cuối kỳ gấp đôi.”

Lan bổ sung: “Một tỉ số hazard không tự cho ta xác suất của một người bệnh cụ thể hay hiệu quả của một điều trị.” Muốn trả lời những câu hỏi ấy cần thêm thông tin và thiết kế phù hợp.

## Giả định đi kèm: hệ số nhân đứng yên theo thời gian

Dạng Cox ép tỉ số giữa hai hồ sơ cố định thành `exp((x1-x2)'β)`, không chứa `t`. Đó là giả định tỉ lệ: một hệ số nhân hằng số cho mỗi tương phản, mọi thời điểm. Nó là hình dạng đóng sẵn, không phải khám phá từ sáu hồ sơ hôm nay.

Bảng hazard giả định cho hai kỳ cho thấy hình dạng ấy có thể hỏng. Nhóm A: `0.30` trước `t=5`, `0.05` từ `t=5`; nhóm B: `0.10` trước, `0.15` sau; đơn vị tùy ý, không chủ thể, không fit. Tỉ số A/B là `3` ở kỳ đầu và `1/3` ở kỳ hai.

| Kỳ | `h_A` | `h_B` | A/B |
|---|---:|---:|---:|
| Trước `t=5` | 0.30 | 0.10 | 3 |
| Từ `t=5` | 0.05 | 0.15 | 1/3 |

Thứ tự đảo ngược. Không hằng số nào vừa là 3 vừa là 1/3, nên một HR hằng số duy nhất sẽ giấu mất đảo ngược này. Buổi này không tuyên bố phép kiểm tỉ lệ, hệ số trung bình dưới vi phạm, hay số đo trên nhóm thật nào.

Linh nhìn lại hai kỳ: “Nếu báo một hệ số duy nhất, ta đang giấu mất việc thứ tự đã đảo.” Minh nhìn hai tỉ số rồi đáp: “Vậy giả định đứng yên không chỉ là điều kiện sau khi ước lượng; hình dạng ấy đã nằm trong công thức từ đầu.” Phân tầng theo biến phân loại là một lựa chọn được tài liệu nêu khi giả định tỉ lệ không phù hợp. Buổi này chúng tôi chưa tính mô hình phân tầng, cũng chưa kiểm tra giả định trên dữ liệu.

Minh hỏi thêm: “Nếu bản thân đặc điểm thay đổi trong lúc theo dõi thì sao?” Đó là câu hỏi khác với hiệu ứng thay đổi theo thời gian. Về ý tưởng, đặc điểm phụ thuộc thời gian cần dùng giá trị phù hợp tại thời điểm xét. Cách tổ chức dữ liệu và tính toán cần được kiểm chứng riêng, nên chúng tôi chưa đưa ra quy trình thực hiện.

## Sự kiện cạnh tranh: khi rời tập nguy cơ không phải dừng quan sát

Tôi đặt câu hỏi thứ hai: điều gì nếu rời tập nguy cơ là một sự kiện khác lấy mất cơ hội của sự kiện quan tâm? Minh dùng quán tính tốt của buổi trước: “Coi sự kiện kia là dừng quan sát rồi đọc `1-KM`.” Tôi đề nghị tính cả hai cách để xem kết quả khác nhau thế nào.

Hàm tỉ lệ mắc tích lũy, hay CIF, theo dõi xác suất tích lũy của từng loại biến cố khi các loại cạnh tranh cùng tồn tại. Ước lượng Aalen–Johansen dùng xác suất chưa gặp biến cố nào trước mỗi thời điểm để phân bổ phần tăng cho từng loại. Tài liệu Aalen–Johansen được đối chiếu cảnh báo rằng coi biến cố cạnh tranh như kiểm duyệt có thể làm ước lượng tích lũy của biến cố quan tâm cao hơn CIF. Tài liệu còn ví cách đọc `1−KM` ấy như đang ước lượng mật độ tích lũy trong tình huống mọi biến cố cạnh tranh đã được ngăn; đó là mô tả cách tính và câu hỏi nó gợi ra, không phải bằng chứng về kết quả của một can thiệp. Muốn diễn giải theo can thiệp vẫn cần nêu và biện minh giả định nhân quả. Việc đánh giá mô hình trong hoàn cảnh này cũng cần tính đến biến cố cạnh tranh, như [hướng dẫn của van Geloven và cộng sự](https://doi.org/10.1136/bmj-2021-069249) nêu.

Bộ số thứ hai độc lập với bộ Cox, dù dùng lại tên A–H. Mỗi cặp là `(thời gian, mã)`. Theo quy ước tổng quát, mã `0` là dừng quan sát, một số nguyên được chọn là biến cố quan tâm, còn các số nguyên dương khác là biến cố cạnh tranh. Trong ví dụ này, `1` là biến cố quan tâm và `2` là biến cố cạnh tranh: A `(1,1)`, B `(2,2)`, C `(3,1)`, D `(4,0)`, E `(5,2)`, F `(6,1)`, G `(7,0)`, H `(8,1)`. Không ai có `x` và không thời gian nào trùng nhau.

Gọi `n_i` là số người còn nguy cơ ngay trước `t_i`, `d_{k,i}` là số biến cố loại `k` tại mốc đó. Công thức tăng dưới đây là suy diễn từ cách cập nhật tập nguy cơ; tài liệu nhóm đọc không in công thức này. Phép tính Aalen–Johansen dùng xác suất còn chưa gặp biến cố ngay trước mỗi mốc: `Ŝ` toàn thể rơi ở mọi loại sự kiện, và `ΔCIF_k(t_i)=Ŝ(t_i-)·d_{k,i}/n_i`. Cột ngây thơ của Minh coi mã 2 là dừng, nên `Ŝ_KM` chỉ rơi ở mã 1.

| `t` | `n` | `d1` | `d2` | Dừng | `Ŝ(t-)` | `ΔCIF1` | `CIF1` | `CIF2` | `1-KM` ngây thơ |
|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|
| 1 | 8 | 1 | 0 | — | 1 | 1/8 | 1/8 | 0 | 1/8 |
| 2 | 7 | 0 | 1 | — | 7/8 | 0 | 1/8 | 1/8 | 1/8 |
| 3 | 6 | 1 | 0 | — | 3/4 | 1/8 | 1/4 | 1/8 | 13/48 |
| 4 | 5 | 0 | 0 | D | 5/8 | 0 | 1/4 | 1/8 | 13/48 |
| 5 | 4 | 0 | 1 | — | 5/8 | 0 | 1/4 | 9/32 | 13/48 |
| 6 | 3 | 1 | 0 | — | 15/32 | 5/32 | 13/32 | 9/32 | 37/72 |
| 7 | 2 | 0 | 0 | G | 5/16 | 0 | 13/32 | 9/32 | 37/72 |
| 8 | 1 | 1 | 0 | — | 5/16 | 5/16 | 23/32 | 9/32 | 1 |


Linh đọc bảng: CIF1 tăng `1/8, 0, 1/8, 0, 0, 5/32, 0, 5/16` thành `23/32=0.71875`; CIF2 cộng `1/8` ở `t=2` và `5/32` ở `t=5` thành `9/32=0.28125`; `1-KM` ngây thơ qua `13/48` ở `t=3`, `37/72` ở `t=6`, cuối là `1`. Tổng CIF bằng 1 ở `t=8` chỉ vì người cuối có sự kiện và `Ŝ` về 0 — hệ quả của việc chỉ còn một người ở cuối bảng, không ngoại suy ngoài `t=8`.

Cơ chế là mẫu số và bậc sống sót. Coi cạnh tranh là dừng rút người khỏi mẫu số sau đó nhưng không làm `Ŝ_KM` rơi ở `t=2` hay `t=5`; nên trước sự kiện loại 1 kế tiếp, `Ŝ_KM(t-)` cao hơn `Ŝ(t-)` toàn thể — `7/8` so với `3/4` ở `t=3`, `35/48` so với `15/32` ở `t=6` — và mọi phần tăng sau kế thừa mức phồng đó: khoảng cách `1/48≈0.020833` ở `t=3`, `31/288≈0.107639` ở `t=6`, cuối `9/32`. `1−KM` ở đây là đại lượng dựa trên hazard của nguyên nhân 1, khác CIF quan sát được. Muốn diễn giải nó thành nguy cơ khi can thiệp ngăn biến cố cạnh tranh cần xác định can thiệp và biện minh thêm các giả định nhân quả. Bảng không cho biết B sẽ ra sao nếu biến cố loại 2 tại `t=2` được ngăn. Aalen–Johansen làm `Ŝ` giảm ở cả hai loại biến cố để tính CIF.

Minh gạch cột ngây thơ: “Nó trả lời một đại lượng khác, không phải CIF của nhóm đang nhìn.” Tôi giữ cả hai cột trên bảng để thấy câu hỏi nào vừa bị đổi.

## AFT Weibull: đặt hiệu ứng lên trục thời gian

Cox đặt hiệu ứng lên hazard. Một cách nhìn khác là hỏi thời gian đến biến cố co giãn thế nào khi đặc điểm thay đổi. Đó là trực giác của mô hình accelerated failure time, viết tắt AFT. Với dạng Weibull, ta có `λ(x)=exp(β0+β1x1+…+βnx_n)`, tùy chọn `ρ(y)=exp(α0+α1y1+…+αmy_m)` khi tham số hình dạng được mô hình hoá, `S(t;x,y)=exp(-(t/λ(x))^ρ(y))` và `H(t;x,y)=(t/λ(x))^ρ(y)`. Ở đây `t` là thời gian, `λ>0` có cùng đơn vị với `t`, còn `ρ>0` không có đơn vị. Các vectơ `x`, `y` chứa đặc điểm và `β`, `α` là hệ số tương ứng. Tôi giữ `ρ` cố định trong ví dụ tính tay.

Giữ `ρ` cố định, tăng biến giải thích một đơn vị nhân `λ(x)` với `exp(β_i)`. Mọi phân vị xác suất cố định co giãn cùng `λ` — `t_p=λ·[-log(1-p)]^{1/ρ}` với `0<p<1` — nên trung vị và trung bình cũng nhân `exp(β_i)`. Ví dụ giả định: trung vị tham chiếu 10, `β_AFT=ln2` cho tỉ lệ thời gian 2, trung vị 20. Đây là suy diễn từ dạng trên số giả định, không phải fit; nó cần `ρ` giữ nguyên.

Dấu hệ số mang ý nghĩa khác nhau trong hai dạng: Cox `β>0` nhân hazard lên, về phía sống ngắn; Weibull AFT `β>0` nhân `λ` lên, làm `(t/λ)^ρ` nhỏ hơn tại `t` cố định, về phía sống dài. Cùng dấu dương, hai hệ số chỉ về hai hướng thời gian sống khác nhau. Cái giá là họ tham số `(λ,ρ)` áp hình dạng; buổi này chỉ dùng dạng Weibull được mô tả, không trình bày dạng AFT tổng quát như đã chứng thực ở đây.

## Chi phí đếm lại và các cách hỏng

Linh hỏi: “Đếm lại bao nhiêu lần trước khi mang công thức tay sang danh sách dài?” Gọi `n` là số người, `m` là số thời điểm biến cố phân biệt và `p` là số đặc điểm. Đánh giá trực tiếp hàm hợp lý từng phần tại `β` cố định cộng trọng số trong mọi tập nguy cơ: `Σ_i |R(t_i)|` lần mũ, mỗi lần `O(p)` nếu tính tích vô hướng mới từ `x` thô, thành `O(p·Σ_i|R(t_i)|)`, xấu nhất `Σ|R|≤n·m≤n²` khi tập nguy cơ giữ lớn; bộ số hôm nay đếm trực tiếp là `6+4+2=12` cộng theo thành viên. Cách sắp xếp: sắp một lần `O(n log n)`, tính `n` trọng số `O(np)`, tổng hậu tố `O(n)`, đọc mẫu số `O(1)`, tổng `O(n log n+np)` — với `p` cố định nói gọn `O(n log n)`. Đây là suy diễn quy trình, không đo thư viện; mẹo hậu tố cần khai trước quy ước hòa và dừng ngay tại thời điểm sự kiện, điều bộ số hôm nay tránh vì không hòa.

Bảng cạnh tranh rẻ hơn sau sắp xếp: sắp thời gian `O(n log n)`, rồi một lượt quét có thứ tự duy trì `Ŝ` toàn thể và hai CIF, mỗi chủ thể xử lý một lần khi thoát, là quét `O(n)`; sắp xếp trội tổng chi phí. Việc tính phương sai tại từng thời điểm biến cố có thể tốn kém; buổi này không tính phương sai nào, chỉ ghi tầng chi phí đó tách khỏi phần tăng vừa nhân tay.

Các cách hỏng còn lại tôi ghi như điểm phải kiểm. Hòa: phương pháp Efron là một cách xử lý thời gian hòa trong Cox; một triển khai Aalen–Johansen không xử lý trực tiếp thời gian hòa và tự thêm nhiễu nhỏ kèm cảnh báo — cả hai chỉ ở mức tên/giới hạn, bộ số hôm nay không hòa nên không phép tính hòa nào được khẳng định. Sai dạng đường nền: lượng Breslow được mô tả tại thời điểm quan sát, còn spline/từng đoạn/Weibull là biểu diễn bị áp, tài liệu không đưa chẩn đoán sai dạng; đuôi của mẫu nhỏ — tập nguy cơ cuối 2 người, hay `Ŝ=0` ở `t=8` — không cho ngoại suy. Tách biệt: nếu `x` sắp xếp hoàn hảo thứ tự sự kiện thì `β` tối đa hoá đi đâu? Buổi này chưa có đủ căn cứ về hiện tượng phân tách hoàn hảo hay likelihood đơn điệu, nên tôi chỉ để dấu hỏi cần thêm bằng chứng, không giảng kết quả.

Sâu nhất vẫn là giả định kế thừa từ buổi sắp xếp tập nguy cơ: độc lập giữa tuổi thọ và mất quan sát, cần được xem xét kỹ khi quần thể, cách lấy mẫu hay theo dõi thay đổi. Cox và Aalen–Johansen dùng cùng quy ước tập nguy cơ — người dừng quan sát rời tập sau thời điểm dừng, mã sự kiện/dừng/cạnh tranh phải có ý nghĩa trong bản ghi — và tài liệu hôm nay không chứng minh kiểm duyệt không mang thông tin trong nhóm thật. Lý do rời quan sát vẫn là ý nghĩa lâm sàng của bản ghi; bảng cạnh tranh thêm điều kiện là cạnh tranh không phải dừng thông thường đối với estimand tỉ lệ tích lũy.

## Những giới hạn còn mở

Chúng tôi giữ Kaplan–Meier, Cox và Aalen–Johansen ở mức phương pháp ứng viên để học và nghiên cứu. Không có mô hình nào được fit. Nhóm chưa chọn đặc điểm, mốc hay chân trời, ngưỡng, mức phạt, cách phân tầng, mã hóa biến cố và cạnh tranh, hoặc lựa chọn giữa Cox và AFT cho PROMETHEUS.

Minh nhìn lại bảng hazard đổi chiều. “Nếu muốn dự báo linh hoạt hơn, ta có thể nới giả định nào trước?”

“Tách ba câu hỏi,” Linh nói. “Quan hệ với đặc điểm có thể phi tuyến, hiệu ứng có thể đổi theo thời gian, hoặc giá trị đặc điểm có thể thay đổi trong theo dõi. Khi so sánh các phương pháp, phải giữ cùng định nghĩa biến cố, cách xử lý kiểm duyệt và cạnh tranh, cùng chân trời dự báo.”

Tôi giữ ba câu hỏi ấy cho buổi sau. Bảng hôm nay giúp chúng tôi nhận ra giới hạn, chưa cho câu trả lời về phương pháp nào nên dùng.

## Tài liệu tham khảo và đọc thêm

- [Cox, Regression Models and Life-Tables](https://doi.org/10.1111/j.2517-6161.1972.tb00899.x) — mô hình hazard với likelihood có điều kiện.
- [van Geloven và cộng sự, Validation of prediction models in the presence of competing risks](https://doi.org/10.1136/bmj-2021-069249) — đánh giá dự báo khi có biến cố cạnh tranh.
