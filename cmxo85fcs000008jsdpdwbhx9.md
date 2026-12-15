---
title: "Chương 35: Xây dựng một Clinical Early Warning System"
datePublished: 2026-12-15T04:51:45.468Z
cuid: cmxo85fcs000008jsdpdwbhx9
slug: predictive-healthcare-ch035
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

“Điểm đã vượt ngưỡng. Thế ai nhận cảnh báo?” Lan hỏi.

Cuối tháng Mười 2026, sau buổi tính những lần cảnh báo lặp lại, câu hỏi ấy kéo chúng tôi ra khỏi bảng số. Một điểm mỗi giờ chưa cho biết dữ liệu nào đi vào, kết quả đến muộn xử lý ra sao hay người trực phải làm gì khi hệ thống gặp lỗi. Minh muốn biết hiệu chuẩn và bất định nằm ở đâu so với quyết định cảnh báo. Linh hỏi ai giám sát chính sách, khi nào hệ thống nên từ chối dự báo và khi nào cần phương án dự phòng.

PC001 vẫn là hợp đồng nghiên cứu. Từ chương về tổn thương thận cấp, nhóm tạm dùng hợp đồng AKI mới phát thay cho ứng viên chuyển ICU ngoài kế hoạch, vì định nghĩa vận hành của nó đầy đủ nhất trong các ứng viên. Ứng viên chuyển ICU chưa bị bác bỏ. Hợp đồng thận dùng mốc hằng giờ, chân trời tạm thời (t, t+6], quy ước xác định theo giờ kết quả sẵn sàng và ba trạng thái dương, âm, không xác định.

Chúng tôi dựng một hồ sơ giả định qua các mốc t=0..6 cùng hai ví dụ chấm điểm riêng. Đây là bài tập thiết kế, không dùng dữ liệu bệnh nhân hay nhật ký thật, và không có mô hình đã huấn luyện. Dấu vết minh họa đường đi của dữ liệu và cảnh báo, nhưng chưa thực hiện đầy đủ điều kiện còn nguy cơ của hợp đồng AKI. Tôi sẽ quay lại giới hạn ấy khi kết quả xét nghiệm xuất hiện.

## Từ sự kiện đến phản hồi

Tôi vẽ Clinical Events → Data Validation → Temporal Feature Extraction → Risk Prediction → Calibration → Uncertainty Assessment → Alert Policy → Clinical Review → Feedback. Mũi tên nét đứt quay lại đầu sơ đồ ghi “sửa đổi thiết kế có phiên bản, không tự cập nhật thầm lặng”. Đây là tổng hợp thiết kế của sách cho một dấu vết giả định, chưa phải hệ thống có nguồn hay đã triển khai. Câu hỏi của Minh được ghim giữa Calibration–Uncertainty–Alert Policy với chú thích “đặt chỗ theo thứ tự đặc tả, không phải bằng chứng đúng/đã chuẩn hóa”; ba ô người giám sát, điều kiện từ chối dự báo và dự phòng bên cạnh các giai đoạn cuối để trống có chủ ý.

| Giai đoạn | Đầu vào → Đầu ra | Cách hỏng |
|---|---|---|
| 1. Sự kiện lâm sàng | Sự kiện chỉ-thêm có giờ đo, giờ sẵn sàng, đơn vị, nguồn → bản ghi đầy đủ hai mốc giờ | Trùng, lệch thứ tự, sửa ghi đè lịch sử, sai đơn vị |
| 2. Kiểm tra dữ liệu | Luồng thô và quy tắc định trước → sự kiện hợp lệ kèm nguồn, hàng hỏng được cách ly cùng lý do | Bỏ/sửa câm lặng, lấp kết quả muộn vào mốc sớm |
| 3. Đặc trưng theo thời gian | Sự kiện đã hợp lệ và sẵn sàng tại mốc + đặc tả từng đặc trưng → vector mốc kèm nguồn, tuổi, cờ thiếu/cũ | Dùng cột đo thay cột sẵn sàng, trình giá trị cũ như mới, cửa sổ vượt mốc |
| 4. Dự báo nguy cơ | Vector tại mốc → điểm thô đúng kết cục/chân trời | Đọc điểm thô thành xác suất/chẩn đoán, nhầm xếp hạng với giá trị tuyệt đối |
| 5. Hiệu chuẩn | Điểm thô + nhãn dưới cùng hợp đồng → giá trị hiển thị cùng thang, kèm phiên bản ánh xạ | Hiệu chuẩn trên dữ liệu rò/lệch, vay ngưỡng hệ khác |
| 6. Bất định | Giá trị đã hiệu chuẩn + cờ tuổi/thiếu/lệch → khoảng hiển thị, trạng thái suy giảm/từ chối dự báo | Khoảng giả định đọc thành bảo đảm độ phủ, giấu bất định khỏi chính sách/người duyệt |
| 7. Chính sách cảnh báo | Điểm + khoảng + chính sách định trước + đồng hồ chế áp → phát cảnh báo / chế áp-ghi-ẩn / không-phát cảnh báo kèm lý do và phiên bản | Chọn ngưỡng quên gánh nặng, phát cảnh báo lặp, cảnh báo không hành động kèm |
| 8. Xét duyệt lâm sàng | Gói đã phát cảnh báo gồm điểm, khoảng, thành phần, giờ sẵn sàng và cờ → quyết định, đồng thuận/khác ý kèm lý do | Tự động cho qua, người quyết định cuối vô danh, khác ý không ghi |
| 9. Phản hồi | Quyết định xét duyệt + kết cục được xác định muộn + nhật ký lỗi → hàng nhật ký từng quyết định, đề xuất sửa có phiên bản | Đút hành động người duyệt ngược thành sinh lý, “chưa xác định” thành âm, đổi giữa chừng không tách phiên bản |

Ba giai đoạn đầu giữ kỷ luật thời gian. Chỉ dùng hàng có `available_at ≤ t`. Hàng sẵn sàng đúng mốc `t` cũng đủ điều kiện. Mỗi giá trị giữ nguồn, giờ đo, giờ sẵn sàng và tuổi. Hàng đã loại hoặc cách ly không được đưa lại vào, và giá trị cũ không được trình như mới. Số lần điểm vượt ngưỡng trước khi áp dụng chế áp, số cảnh báo thực sự phát, số lần vượt ngưỡng bị chế áp, số biến cố được phát hiện và tỷ lệ trên mỗi người bệnh-ngày là các đơn vị đếm riêng.

Giai đoạn bốn tạo điểm thô, chưa phải xác suất. Sau đó, thiết kế ánh xạ điểm sang giá trị đã hiệu chuẩn, rồi dùng giá trị ấy cùng cờ dữ liệu cũ hoặc thiếu để mô tả bất định. Chính sách cảnh báo đến sau hai bước này trong sơ đồ của chúng tôi. Đây là thứ tự nhóm chọn cho bài tập, không phải quy tắc chuẩn đã được xác nhận. Xếp hạng, hiệu chuẩn và ngưỡng gắn với hành động vẫn là ba câu hỏi khác nhau.

Ở giai đoạn bảy, chỉ lần phát thật đặt lại đồng hồ chế áp. Lần vượt ngưỡng bị chế áp vẫn được ghi lại. Giai đoạn tám chuyển cả gói gồm điểm, bất định, đặc trưng, giờ sẵn sàng, tuổi, cờ và phiên bản chính sách, chứ không chỉ một con số. Giai đoạn chín ghi kết cục sau khi đã xác định theo giờ sẵn sàng. “Chưa xác định lúc ra quyết định” cũng là trạng thái cần lưu. Linh nói: “Không ghi lý do cách ly thì các bước sau chỉ còn thấy một khoảng trống.” Tôi ghi lên góc bảng câu hỏi của buổi học: “Một điểm mỗi giờ có đủ chưa?” Dấu vết này giúp thử câu hỏi ấy. Một lần vượt ngưỡng có thể bị loại tại `t=3`, được phát thành cảnh báo tại `t=5` rồi bị chế áp tại `t=6`.

## Một xét nghiệm đến muộn và một giá trị mạch bị cách ly

Đối tượng `T01`: các giá trị creatinine chỉ là số minh họa, không khẳng định đơn vị hay khoảng lâm sàng. Mạch cũng là số giả định trong khoảng minh họa dưới đây.

| Sự kiện | Giá trị | Đo/ghi | Sẵn sàng | Ghi chú |
|---|---:|---:|---:|---|
| A creatinine | 1 | 0 | 0 | sẵn sàng đầu tiên |
| B creatinine | 6/5 | 2 | 2 | sẵn sàng đúng mốc |
| C creatinine | 9/5 | 3 | 5 | xét nghiệm muộn |
| D creatinine | 2 | 6 | 6 | |
| P0 mạch | 90 | 0 | 0 | mới |
| P1 mạch | không hàng | — | — | thiếu tại `t=1` |
| P2/P3 mạch | 108 / 112 | 2 / 3 | 2 / 3 | mới |
| P4 mạch | 999 | 4 | 4 | hỏng, ngoài khoảng ví dụ |
| P5/P6 mạch | 118 / 122 | 5 / 6 | 5 / 6 | mới |

Ba quy tắc được đóng băng trước khi tính đặc trưng. V1 sẵn sàng: chỉ đưa hàng vào đặc trưng tại `t` khi hàng đã hợp lệ và `available_at ≤ t`; đã đo nhưng chưa sẵn sàng mang cờ `MEASURED_NOT_AVAILABLE` và bị loại khỏi mốc đó. V2 cách ly: mạch ngoài khoảng minh họa 30–180 lần/phút, sai đơn vị hoặc có giờ sẵn sàng sớm hơn giờ đo phải vào cách ly cùng mã lý do; không bỏ, sửa hay lấp câm lặng. MD-1 thiếu dữ liệu: mang giá trị hợp lệ gần nhất, luôn kèm nguồn, tuổi và cờ; không bịa phép đo, không nội suy. MD-1 áp cho creatinine chưa có xét nghiệm mới, mạch thiếu tại `t=1` và mạch tại `t=4` sau khi P4 bị cách ly — mang P3 hợp lệ, không mang 999. Bài tập không đặt giới hạn tuổi để tự từ chối dự báo; tuổi chỉ được hiển thị và làm nở khoảng.

Linh lần theo trạng thái trước khi tính. Ở t=1, mạch được mang từ lần đo trước vì thiếu hàng mới. Tại t=3 và t=4, C đã được đo nhưng kết quả chưa sẵn sàng. Cũng tại t=4, P4 bị cách ly nên hệ thống dùng lại P3 và ghi tuổi của giá trị cũ.

## Sai lầm một: xét nghiệm muộn vào bằng giờ đo

Minh dựng hàng `t=3` bằng C vì “đã đo rồi thì có trong hồ sơ”: `d_first=4/5`, `d_prev=3/5`, mạch 112 nên `pulse_rise90=22`, cho `z=3/10`, giá trị ánh xạ khoảng 0,574443 — vượt ngưỡng 1/2 trước khi kết quả tồn tại. Minh chưa nhận ra sai ở đâu.

Linh đọc hai cột thời gian: “Cột giờ đo đã có. Cột giờ biết thì chưa.” Kết quả C ở `available_at=5`, nên chưa thể dùng tại mốc 3. Tôi tính tiếp trên cùng đồng hồ chế áp bốn giờ: nếu lần vượt ngưỡng sai ở `t=3` được tính là cảnh báo thật, nếu lần vượt ngưỡng sai ở `t=3` được tính như một lần phát, nó sẽ khởi động chế áp. Nhưng tại `t=5`, kết quả C đã sẵn sàng và tiêu chí AKI đã đạt; từ mốc đó bệnh nhân không còn thuộc tập nguy cơ AKI mới phát. Mốc `t=5` và `t=6` chỉ minh họa cơ chế đường ống, không phải cảnh báo hợp lệ hoặc lần cảnh báo bị bỏ lỡ của contract. Minh gạch hàng của mình, nhưng vẫn để lời thú nhận đọc được bên cạnh: “Tôi đưa C vào bằng giờ đo.”

Trong bảng, `d_first` là creatinine đang dùng trừ giá trị đầu A; `d_prev` là chênh lệch với kết quả hợp lệ trước đó, bằng 0 khi chỉ có A; `rise90` là mạch đang dùng trừ mạch 90 tại `t=0`. Hai số trong cột thời gian lần lượt là số giờ từ khi kết quả đang dùng sẵn sàng và tuổi của kết quả đó tính từ lúc đo. Mạch được ghi theo thứ tự giá trị, nguồn, giờ đo và tuổi.

Với dữ liệu khả dụng, creatinine không đổi từ `t=2` sang `t=4`, còn tuổi tăng. Mạch mới tại `t=3` tăng từ 108 lên 112, nên điểm chỉ đứng yên từ `t=3` sang `t=4`; tại `t=4`, hệ thống mang P3 tới sau khi cách ly P4. Đây là hàng phân biệt của ví dụ: điểm đứng yên nhưng hệ thống không đứng yên. Cùng một điểm không có nghĩa thông tin đầu vào vẫn mới.

| t | cr dùng | d_first | d_prev | thời gian từ sẵn sàng / tuổi từ đo | Mạch dùng (lần/phút, nguồn@giờ đo và tuổi) | rise90 | Cờ |
|---:|---|---:|---:|---:|---|---:|---|
| 0 | A=1 | 0 | 0 | 0  / 0 | 90 P0@0,0 mới | 0 | — |
| 1 | A=1 | 0 | 0 | 1  / 1 | 90 P0@0,1 dùng lại khi thiếu phép đo mới | 0 | `thiếu mạch, dùng giá trị trước` |
| 2 | B=6/5 | 1/5 | 1/5 | 0  / 0 | 108 P2@2,0 mới | 18 | — |
| 3 | B=6/5 | 1/5 | 1/5 | 1  / 1 | 112 P3@3,0 mới | 22 | `C đã đo, kết quả chưa sẵn sàng` |
| 4 | B=6/5 | 1/5 | 1/5 | 2  / 2 | 112 P3@3,1 dùng lại sau khi cách ly P4 | 22 | C chưa sẵn sàng, P4=999 bị cách ly vì ngoài khoảng |
| 5 | C=9/5 | 4/5 | 3/5 | 0  / 2 | 118 P5@5,0 mới | 28 | — |
| 6 | D=2 | 1 | 1/5 | 0  / 0 | 122 P6@6,0 mới | 32 | — |

Các tuổi trong bảng tính bằng giờ. Thời gian từ lúc kết quả sẵn sàng và tuổi tính từ lúc lấy mẫu trả lời hai câu hỏi khác nhau: tại `t=5`, C vừa sẵn sàng nhưng mẫu đã được đo hai giờ trước. Với mạch trong ví dụ, hai thời điểm trùng nhau.

Nếu dùng A làm nền, C/A = 1,8, vượt ngưỡng 1,5 lần nền. Trong ví dụ, mức tăng được giả định xảy ra trong khoảng thời gian cần xét. C đã sẵn sàng tại t=5, vì vậy từ mốc đó đối tượng không còn thuộc tập dự báo AKI mới phát. Dấu vết vẫn tiếp tục để minh họa cơ chế đường ống. Bản thực hiện hợp đồng cần lọc tập còn nguy cơ trước khi dự báo.

## Từ điểm đến quyết định cảnh báo

Điểm gom ba tín hiệu trong ví dụ: creatinine so với mức đầu, thay đổi so với kết quả trước và mạch so với mức đầu. Các giá trị lớn hơn làm điểm `z` tăng. Để minh họa cách một điểm có thể được tính, chúng tôi gán hệ số thay vì học chúng từ dữ liệu: `z=−3+2·d_first+d_prev+pulse_rise90/20`. Số 90 là giá trị mạch tại `t=0` trong ví dụ, không phải chuẩn lâm sàng. Các giá trị `z` chính xác là `[−3, −3, −3/2, −13/10, −13/10, 3/5, 4/5]`.

Tiếp theo, chúng tôi gán ánh xạ sigmoid `p_sigmoid=σ(z)` với `a=1, b=0`; đây là xác suất đầu ra của phép biến đổi giả định, không được hiệu chỉnh trên dữ liệu. Kết quả chỉ là phép tính minh họa, không phải nguy cơ của người bệnh nào. Sáu chữ số chỉ để đối chiếu tay: `[0,047426, 0,047426, 0,182426, 0,214165, 0,214165, 0,645656, 0,689974]`.

Để người xem thấy dữ liệu cũ đi, chúng tôi thử một khoảng hiển thị với nửa độ rộng đặt trước. Ở đây `age_cr` và `age_pulse` là số giờ từ lúc từng giá trị sẵn sàng, không phải tuổi từ lúc đo: `w=1/20+(age_cr+age_pulse)/20`, khoảng `[max(0,p_sigmoid−w), min(1,p_sigmoid+w)]`, rộng nhất ở `t=4` là `[0,014165, 0,414165]`. Đây không phải khoảng xác suất và không có bảo đảm độ phủ; không được vay nửa-độ-rộng có điều kiện của một bài độ phủ khác. Khoảng chỉ để hiển thị, không tham gia quyết định phát trong ví dụ. Nhóm chưa quyết định có dùng khoảng để đổi quyết định hay không.

| t | z | p_sigmoid | w | Khoảng | Quyết định |
|---:|---:|---:|---:|---|---|
| 0 | −3 | 0,047426 | 1/20 | [0, 0,097426] | không phát cảnh báo |
| 1 | −3 | 0,047426 | 3/20 | [0, 0,197426] | không phát cảnh báo, khoảng nở theo tuổi |
| 2 | −3/2 | 0,182426 | 1/20 | [0,132426, 0,232426] | không phát cảnh báo |
| 3 | −13/10 | 0,214165 | 1/10 | [0,114165, 0,314165] | không phát cảnh báo, C loại |
| 4 | −13/10 | 0,214165 | 1/5 | [0,014165, 0,414165] | không phát cảnh báo, C loại + mạch mang tới |
| 5 | 3/5 | 0,645656 | 1/20 | [0,595656, 0,695656] | **phát cảnh báo** |
| 6 | 4/5 | 0,689974 | 1/20 | [0,639974, 0,739974] | **bị chế áp**, ghi ẩn |

Trong bài tập, chính sách phát khi p_sigmoid≥1/2 (tương đương z≥0) nếu chưa phát cảnh báo trong bốn giờ qua. Sau một lần phát thật, lần vượt ngưỡng tiếp theo bị chế áp nếu t−t_phát<4. Lần bị chế áp không khởi động lại đồng hồ. Dấu vết cho `fired=[5]` và `suppressed=[6]`. Nghĩa là cảnh báo được phát ở mốc 5, còn lần vượt ngưỡng ở mốc 6 bị chế áp vì 6−5=1<4. Số lần vượt ngưỡng, số cảnh báo đã phát và số lần bị chế áp phải được giữ riêng.

Một điểm mỗi giờ chưa mô tả đủ hành vi. Cùng một chuỗi điểm có lần vượt ngưỡng bị loại tại mốc 3 vì dùng nhầm kết quả tương lai, cảnh báo được phát tại mốc 5 rồi lần vượt ngưỡng tại mốc 6 bị chế áp. Hơn nữa, hai mốc cuối không còn thuộc tập nguy cơ AKI mới phát. Chúng chỉ minh họa cơ chế, không phải đầu ra hợp lệ của hệ thống thực hiện hợp đồng.

Nhật ký minh họa có hai hàng. Ở mốc 5, bản ghi đánh dấu cảnh báo đã phát, dùng C và P5. Hai trường hành động đã ghi nhận và lý do ghi đè được lưu rõ là chuỗi rỗng, phân biệt với việc quên ghi. Vai trò người quyết định cuối được đánh dấu là chưa xác định. Kết cục lúc cảnh báo được phát ghi là “chưa xác định”. Ở mốc 6, bản ghi đánh dấu lần vượt ngưỡng bị chế áp và lưu `t_last_fired=5`; ô xét duyệt chưa mở, hành động và ghi đè vẫn là chuỗi rỗng. Chưa xác định kết cục tại lúc quyết định không xóa sự thật rằng C đã đạt tiêu chí creatinine của hợp đồng.

Nếu dùng tuổi từ lúc đo cho creatinine, riêng tại t=5 nửa độ rộng là 3/20 và khoảng là [0,495656, 0,795656]. Bảng giữ quy tắc tính từ giờ sẵn sàng để đối chiếu dấu vết.

## Ai nhận cảnh báo và điều gì xảy ra khi hệ thống hỏng?

Lan không chấm công thức hay ngưỡng. Cô hỏi ai nhận gói cảnh báo với vai trò lâm sàng nào, ai quyết định cuối cùng, và nếu người duyệt khác khuyến nghị thì lý do có được ghi hay không. Gói thông tin có thể sẵn sàng tại lúc phát, nhưng thời gian đáp ứng chưa được đặt. Người quyết định cuối vô danh là lỗ hổng cần để trống thay vì điền tên vội; nhóm chưa biết quy trình trực nào phù hợp và không tự đặt số người, thời hạn hay hành động.

Chính sách thiếu dữ liệu cần được định nghĩa riêng cho từng đặc trưng, không có một mặc định toàn cục. Chính sách phải nói rõ nguồn, ý nghĩa từng mốc giờ, tuổi tối đa, cách xử lý khi không có giá trị sẵn sàng và có cần cờ thiếu hay không. Các lỗi cần gọi tên: mang giá trị cũ mà không ghi tuổi, biến kết quả đã đo nhưng chưa sẵn sàng thành thiếu dữ liệu, đọc việc không có sự kiện thành giá trị bình thường, hoặc để hàng lỗi biến mất không có số đếm. Giá trị cũ không được trình như mới; hàng lỗi phải được cách ly cùng lý do.

Nguồn chỉ hỗ trợ cảnh báo ở mức khái niệm: dịch chuyển phân phối giữa dữ liệu huấn luyện và quần thể đánh giá có thể làm hiệu năng thay đổi và phơi ra hại bất ngờ. Nguồn không đưa ra bộ phát hiện, ngưỡng hay lịch giám sát cụ thể. Trong thiết kế của sách, một phương án là theo dõi phân phối đặc trưng, điểm và tỷ lệ thiếu hoặc cách ly so với tham chiếu định trước; nếu vượt quy tắc, hệ thống có thể yêu cầu người xem xét hoặc từ chối dự báo. Một quan sát khác thường so với tham chiếu không tự nó có nghĩa là nguy cơ cao.

Mặc định hỏng an toàn ở đây chỉ là thiết kế để tranh luận, chưa phải giao thức đã thông qua. Nếu giá trị còn trong giới hạn tuổi đã quy định, hệ thống có thể mang giá trị hợp lệ gần nhất, kèm tuổi và cờ; nếu quá cũ hoặc không còn giá trị dùng được, không tạo điểm mới mà ghi trạng thái suy giảm hoặc không sẵn sàng. Abstain phải được ghi rõ, không phải khoảng trống câm; khoảng trống đó không bao giờ được đọc thành “không phát”. Hàng hỏng bị cách ly, không lấp và không sửa. Nếu dịch vụ dừng, hệ thống không phát cảnh báo mà ghi không sẵn sàng. Dự phòng chấm tay trên biểu đồ chuẩn chỉ có ý nghĩa trong phạm vi của biểu đồ đó; dùng nó thay đường ống là một quyết định thiết kế. Lo ngại lâm sàng dù điểm thấp vẫn cần đường ghi đè có ô lý do.

## NEWS2 và cái giá của việc chọn nhầm thang oxy

Ở góc bảng, chúng tôi chuyển sang NEWS2 để có một điểm đối chiếu. Thang này khác đường ống vừa dựng và không phải hợp đồng thận. NEWS2 cộng điểm của sáu tham số sinh lý: nhịp thở, bão hòa oxy, huyết áp tâm thu, mạch, ý thức hoặc nhầm lẫn mới, và nhiệt độ. Người cần oxy bổ sung được cộng thêm 2 điểm.

| Tham số | Dải dùng ở buổi này → điểm |
|---|---|
| Nhịp thở | 21–24 → 2 |
| SpO2 thang 1 | ≤91 → 3; 92–93 → 2; 94–95 → 1; ≥96 → 0 |
| SpO2 thang 2 | ≤83 → 3; 84–85 → 2; 86–87 → 1; 88–92 → 0 |
| Oxy bổ sung | có → 2; khí trời → 0 |
| Huyết áp tâm thu | 101–110 → 1 (các dải khác không dùng ở đây) |
| Mạch | 111–130 → 2 |
| Ý thức | Alert → 0; CVPU → 3 |
| Nhiệt độ | 38,1–39,0 → 1 |

Chỉ các dải dùng trong hai hàng giả định được nêu. Các dải thang 2 trên 92% và những dải không dùng chưa được kiểm tra.

Hàng N01 giả định, thang 1, khí trời: nhịp thở 22→2, SpO2 94%→1, oxy 0, huyết áp 105→1, mạch 115→2, Alert→0, nhiệt độ 38,5→1. Tổng `2+1+0+1+2+0+1=7`, thuộc mức cao từ 7 trở lên. Không chỉ số sinh lý riêng lẻ nào đạt 3 điểm để kích hoạt dấu đỏ. Trong NEWS2, tổng từ 5 trở lên là ngưỡng quan trọng để đáp ứng hoặc xét duyệt lâm sàng khẩn cấp. Từ 7 trở lên là mức cao cần đánh giá cấp cứu. Một chỉ số riêng lẻ đạt 3 điểm cũng kích hoạt xét duyệt khẩn cấp, theo một đường cảnh báo khác với tổng điểm từ 5.

Minh chấm N02 theo thói quen. Với bão hòa 90% khi đang thở oxy, anh dùng thang 1 và cộng 3 điểm. Oxy đóng góp thêm 2 điểm, sáu điểm còn lại giống N01, thành tổng 11. Lan đối chiếu biểu đồ giả định. Mục tiêu 88–92% được kê trên biểu đồ, thang 2 được khoanh còn thang 1 bị gạch chéo. Tôi cộng lại theo thang 2. Bão hòa 90% được 0 điểm, oxy vẫn thêm 2, sáu điểm còn lại giữ nguyên, nên tổng đúng là **8**. Không chỉ số nào đạt 3 điểm vì mạch chỉ được 2. Hai cách chấm cho điểm bão hòa **3 so với 0** và tổng **11 so với 8**. Oxy thêm 2 ở cả hai, nên chênh lệch 3 điểm chỉ do chọn thang. Cả hai tổng đều từ 7 trở lên. Chọn sai thang khiến chỉ số bão hòa chạm mức đỏ dù biểu đồ yêu cầu thang 2. Minh gạch 11, để tổng đúng 8 bên cạnh rồi nhận lỗi: “Tôi đã dùng thang mặc định cho mọi độ bão hòa.”

Quy tắc chọn thang cũng có phạm vi. Thang 2 chỉ dùng cho người có suy hô hấp tăng thán khí đã được xác nhận bằng phân tích khí máu trong lần nhập viện hiện tại hoặc trước đó, với mục tiêu SpO₂ được kê là 88–92%. Người quyết định lâm sàng có thẩm quyền phải quyết định sử dụng thang 2 và ghi lựa chọn vào hồ sơ; việc người bệnh đang thở khí trời hay nhận oxy bổ sung được chấm riêng. Khi không có chỉ định dùng thang 2, dùng thang 1, và gạch chéo thang không dùng trên biểu đồ. Báo cáo NEWS2 chuẩn hóa đánh giá mức độ nặng bệnh cấp tính ở người lớn từ 16 tuổi trong bối cảnh bệnh viện. Thang này không dùng cho trẻ em hay phụ nữ có thai, cần thận trọng khi có tổn thương tủy sống, và hỗ trợ chứ không thay phán quyết lâm sàng. Vì outcome của thang là mức độ nặng bệnh cấp tính trong phạm vi đó, không được giả định nó hợp lệ cho outcome thận hay quần thể của dự án; ở đây nó chỉ là baseline dựa-trên-quy-tắc có thể so sánh và ví dụ cấu trúc về tổng điểm minh bạch. Chương nghiên cứu còn nhắc một thang cảnh báo sớm khác, nhưng các nguồn đã kiểm tra không cung cấp bảng, dải điểm hay ngưỡng của thang đó. Vì vậy tôi không đưa thêm số liệu. Linh nói: “Tên không phải bằng chứng.”


## Điểm đi kèm căn cứ và đánh giá trước khi sử dụng

Với thang quy tắc, có thể lần tổng điểm về từng dải tham số trên biểu đồ, mã màu và số điểm, rồi xem đáp ứng đã ghi. Minh bạch cách tính trong khung đó không chứng minh quyết định tốt hơn. Hướng dẫn đánh giá sớm chỉ đòi mô tả đầu ra và cách trình bày cho người dùng; nó ghi nhận chưa có cách được chấp nhận chung để lượng hóa khả năng diễn giải và không đưa mục diễn giải hay tin tưởng vào danh sách. Với đường ống đang thiết kế, nhóm muốn mỗi điểm hiển thị đi kèm các đầu vào tạo ra nó, giờ sẵn sàng, tuổi, cờ dữ liệu thiếu hoặc lệch, cùng phiên bản chính sách đã phát cảnh báo hay chế áp lần vượt ngưỡng. Đây là yêu cầu thiết kế của nhóm; chúng tôi chưa chọn phương pháp phân bổ hay giải thích mô hình nào.

Cập nhật động trong thiết kế này là tính lại mỗi mốc chỉ từ dữ liệu đã sẵn sàng: từ `t=3` sang `t=4`, điểm đứng yên nhưng tuổi dữ liệu tăng và khoảng hiển thị nở rộng. NEWS2 cũng ghi điểm định kỳ để theo dõi xu hướng và đáp ứng, nhưng việc ghi nhận lặp lại đó không tự nó quy định một luật cập nhật phần mềm. Chúng tôi tính lại ở từng mốc và vẫn giữ nguyên chân trời dự báo tạm thời. Khoảng trong ví dụ có độ rộng giả định, chỉ để hiển thị, không bảo đảm độ phủ và không tham gia quyết định phát cảnh báo; việc khoảng có nên đổi quyết định hay không vẫn bỏ ngỏ.

Tôi chia đánh giá thành ba bước. S0 là dấu vết tính tay hôm nay, không hiển thị cho ai. S1 là chạy câm trên nhật ký giả định đã cố định: các giai đoạn từ sự kiện đến chính sách chạy, mốc lẽ ra sẽ phát cảnh báo hoặc bị chế áp vẫn được ghi lại nhưng không hiển thị cho người dùng, trường xét duyệt ghi `NOT_DISPLAYED_SILENT`, và kết cục được đối chiếu sau theo giờ sẵn sàng. S2 là đánh giá có người dùng; bước này mới nằm trên bản thiết kế vì người quyết định cuối, người giám sát, thời gian đáp ứng và điều kiện từ chối dự báo còn chưa được xác định.

Kế hoạch đánh giá có người dùng cần nêu mục đích và quần thể, cách xử lý đầu vào thiếu hoặc kém và cách báo cáo thiếu dữ liệu, cách trình bày đầu ra, quy trình và thời điểm sử dụng, người quyết định cuối, định nghĩa lỗi trước khi biết kết quả, yếu tố con người và mọi thay đổi hệ thống. Nhóm cũng phải ghi bất đồng giữa người và máy, việc người dùng đổi ý theo khuyến nghị, cùng lỗi, nguyên nhân, khả năng sửa và ảnh hưởng tới chăm sóc. Đây là các yêu cầu thiết kế/báo cáo cho bước sống, chưa phải quy trình đã chọn.

Chạy câm có thể đếm gánh nặng cảnh báo dự kiến trước khi làm gián đoạn người trực. Nó không cho biết cảnh báo hữu ích hay an toàn khi dùng, liệu người duyệt đồng ý, hay cách nó ảnh hưởng công việc; DECIDE-AI chỉ dùng “shadow/offline” để phân biệt với đánh giá có người dùng, không đưa ra một danh sách kiểm tra vận hành cho chạy câm. Minh: “Chạy câm cho chúng ta đếm số lần hệ thống sẽ phát cảnh báo trước khi để người trực nhận chúng.”

Tóm lại, bài tập giữ chín giai đoạn, quy tắc về thời điểm, cách ly và dữ liệu thiếu, cùng một công thức điểm và ánh xạ sigmoid được gán. Khoảng hiển thị không bảo đảm độ phủ. Chính sách giả định dùng ngưỡng điểm và chế áp bốn giờ. Dấu vết minh họa cảnh báo phát ở mốc 5 và lần vượt ngưỡng bị chế áp ở mốc 6. Nhật ký để trống hành động và người quyết định. Ví dụ NEWS2 cho N01 là 7, còn N02 là 11 khi chọn sai thang và 8 khi chọn đúng thang. Nhóm đề xuất chạy câm trước khi đánh giá có người dùng và đang xem xét cách xử lý khi hệ thống hỏng. Dự án chưa chọn mô hình, ngưỡng, chính sách, hành động hay tập dữ liệu. Hợp đồng thận vẫn phục vụ nghiên cứu. Vai trò người xét duyệt, quy trình ca đêm và việc khoảng có nên ảnh hưởng quyết định vẫn còn bỏ ngỏ.

Linh đặt câu cuối, chưa trả lời: “Dấu vết tay sạch này chứng minh gì cho bệnh viện, quần thể hay tháng khác? Trước khi gọi là hữu ích thay vì gọn gàng, hồi cứu phải cho thấy gì để mời thử nghiệm quy trình?” Minh hỏi tiếp: “NEWS2 so với đường ống bằng bằng chứng hồi cứu nào, nếu giữ nguyên quần thể?” Lan không khép lại vấn đề: người quyết định chưa có tên vẫn phải có vai trò trước khi máy nói chuyện với ca đêm. Tôi để ba câu hỏi ấy mở khi tan buổi.

## Ghi chú thực thi

Các phép tính trong dấu vết được tính lại bằng Python với thư viện chuẩn. Hai tổng NEWS2 được cộng tay lại theo Chart 1 của RCP. Mã kiểm tra ban đầu nằm trong kho mã riêng của tác giả, chưa công khai, và dùng sai dải nhịp thở của NEWS2; vì vậy không dùng mã đó để xác nhận hai tổng này.

## Tài liệu tham khảo và đọc thêm

- Royal College of Physicians, [National Early Warning Score 2](https://www.rcp.ac.uk/improving-care/resources/national-early-warning-score-news-2/).

