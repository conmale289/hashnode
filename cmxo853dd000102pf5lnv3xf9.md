---
title: "Chương 32: Từ những mảnh ghép dữ liệu đến dự báo nguy cơ diễn biến xấu"
datePublished: 2026-12-15T04:51:29.975Z
cuid: cmxo853dd000102pf5lnv3xf9
slug: predictive-healthcare-ch032
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

“Sau khi ghép các nguồn dữ liệu về cùng một mốc, ta vẫn phải chọn câu hỏi dự báo,” tôi nói. Lan kéo tờ giấy về phía mình. “Ta cần biết ai được dự báo, biến cố nào được tính, khi nào nó xảy ra và khi nào việc theo dõi kết thúc.”

## Năm ứng viên, năm câu hỏi

Chuyển vào ICU ngoài kế hoạch phụ thuộc cả vào giường, nhân lực và quy trình leo thang. Một ca chuyển sau mổ theo lịch và một ca chuyển khẩn đều có bản ghi chuyển khoa, nhưng không trả lời cùng câu hỏi. Tử vong trong bệnh viện kết thúc theo dõi, còn xuất viện sống thay đổi ý nghĩa của việc theo dõi trong bệnh viện. Ba ứng viên còn lại là nhiễm khuẩn huyết, tổn thương thận cấp và nhãn gộp “diễn biến xấu”. Nhãn gộp cần quy định thành phần, cửa sổ và thứ tự ưu tiên. Cùng một người bệnh, nhãn có thể dương ở câu hỏi này nhưng âm hoặc chưa xác định ở câu hỏi khác.

Lan nêu nhiễm khuẩn huyết là một ứng viên cần định nghĩa riêng. “Theo đồng thuận [Sepsis-3](https://doi.org/10.1001/jama.2016.0287),” cô nói, “đó là rối loạn chức năng cơ quan đe dọa tính mạng do đáp ứng của cơ thể với nhiễm khuẩn bị điều hòa sai. Trên lâm sàng, rối loạn ấy được nhận diện bằng tổng điểm SOFA tăng cấp tính ít nhất 2 điểm do nhiễm khuẩn. Người chưa được biết có rối loạn cơ quan từ trước được coi là có điểm nền bằng 0.” Đồng thuận cho ta định nghĩa lâm sàng. Muốn biến nó thành nhãn, nhóm còn phải chốt thời điểm nghi ngờ nhiễm khuẩn và cửa sổ thời gian quanh mốc đó.

“Chỗ dễ dùng sai nhất là qSOFA,” Lan nói tiếp. Đó là thang nhắc nhanh tại giường: có ít nhất hai trong ba dấu hiệu là nhịp thở từ 22 lần/phút, thay đổi ý thức và huyết áp tâm thu từ 100 mmHg trở xuống. Nó gợi ý người chăm sóc tìm rối loạn chức năng cơ quan và cân nhắc leo thang. Cả qSOFA lẫn SOFA đều không được dùng như định nghĩa độc lập của nhiễm khuẩn huyết. Không đạt ngưỡng qSOFA hay SOFA cũng không được là lý do trì hoãn điều tra hoặc điều trị nhiễm khuẩn. Tôi ghi “lời nhắc” bằng phấn đỏ: một ngưỡng nhắc không làm thay định nghĩa biến cố. Trong bài tập nhãn này, nhóm chưa dùng tiêu chí nhiễm khuẩn huyết nào để tạo nhãn.

Lan chọn tổn thương thận cấp, hay AKI, để nhóm đi sâu. Trong các ứng viên, đây là câu hỏi có định nghĩa vận hành đầy đủ nhất trong tài liệu nhóm đang có. Theo KDIGO 2012, một tiêu chí là creatinine huyết thanh tăng ít nhất 0,3 mg/dL trong 48 giờ. Một tiêu chí khác là creatinine đạt ít nhất 1,5 lần mức nền, khi mức tăng được biết hoặc có cơ sở giả định đã xảy ra trong bảy ngày trước. Bảy ngày nói về thời gian xảy ra mức tăng, tự nó không quy định tuổi mẫu nền. Định nghĩa còn có tiêu chí lượng nước tiểu dưới 0,5 mL/kg/giờ trong sáu giờ. KDIGO đang sửa định nghĩa và đã có dự thảo công khai năm 2026, chưa phải khuyến nghị mới.

“Định nghĩa chưa cho ta thuật toán chọn nền trên dữ liệu dự án,” Lan nói. “Ta cũng chưa xác minh được nước tiểu theo giờ, cân nặng hay giờ kết quả xét nghiệm trong nguồn được phép dùng.” Ba khối nguồn được mô tả ở chương trước mới cho thấy cấu trúc kho. Nhóm chưa xác minh các trường cụ thể, kể cả trường phân biệt chuyển khoa theo kế hoạch.

Ứng viên chuyển ICU ngoài kế hoạch từng là câu hỏi chính. Từ phần việc này, nhóm tạm thay câu hỏi ấy bằng AKI mới phát vì định nghĩa vận hành của nó đầy đủ nhất trong các ứng viên đang xét. Câu hỏi chuyển ICU cũ chưa bị bác bỏ.

Minh đề xuất gộp mọi biến cố vào một nhãn trong sáu giờ. Anh còn muốn ghi âm cho các cửa sổ bị ngắt giữa chừng để đủ dữ liệu huấn luyện. Linh đề nghị thử cả hai ý tưởng trên một bảng nhỏ.

## Năm dòng thời gian và hai đồng hồ

Các quy ước dưới đây là suy diễn thiết kế từ những định nghĩa đã nêu, không phải kết quả đo; bảng nhỏ chỉ dùng để kiểm tra cách gán nhãn.

Nhóm dựng năm người giả định A–E, với creatinine theo giờ và các mốc chuyển khoa, tử vong, kết thúc quan sát. Đây là ví dụ tính nhãn. Tại mỗi giờ từ t=0 đến t=5, một hàng đủ điều kiện nhìn về sáu giờ tiếp theo, tức khoảng (t, t+6]. Biến cố đúng t+6 được tính, còn người đã có biến cố tại t rời tập nguy cơ của câu hỏi mới phát.

Nhóm tự chọn creatinine đầu tiên tại t=0 làm nền. Trong ví dụ, giờ đo cũng là giờ kết quả sẵn sàng. Với dữ liệu thật, hai giờ có thể khác nhau. Giờ mẫu đạt tiêu chí theo phép đo, giờ hệ thống nhận kết quả và giờ có đủ bằng chứng gán nhãn cần được lưu riêng. Chỉ thông tin hệ thống đã có tại mốc mới được đưa vào đầu vào dự báo.

Áp dụng loại trừ AKI sẵn có tại mốc; không ai bị loại ở t=0 vì độ lệch so nền là 0 và tỷ lệ đều là 1.

| Người | Nền | Creatinine theo giờ (mg/dl) | Chuyển khoa | Tử vong | Dừng quan sát | Thời điểm đạt tiêu chí creatinine trong ví dụ |
|---|---|---|---|---|---|---|
| A | 1,0 | 1,0; 1,2; 1,2; 1,2; 1,2; 1,3 (t=5) | 5 | 18 | 20 | t=5 |
| B | 1,0 | 1,0; 1,0; 1,1; 1,1; 1,1; 1,2; 1,2; 1,2; 1,3 (t=8) | 8 | không | 20 | t=8 |
| C | 1,0 | 1,0; 1,0; 1,1; 1,1 (t≤3) | không ghi nhận | không ghi nhận | cắt ở 4 | không trước cắt |
| D | 0,9 | 0,9 và 1,0 xen kẽ đến t=11 | không | không | 20 | không |
| E | 1,0 | 1,0; 1,1; 1,1; 1,0 (t≤3) | không trước tử vong | 4 | tử vong ở 4 | không trước tử vong |

Lan bắt đầu với A và B. Trước giờ 5, mức tăng lớn nhất của A là 0,2 mg/dL và tỷ lệ lớn nhất là 1,2. Tại giờ 5, phép trừ 1,3 − 1,0 = 0,3 đạt tiêu chí tăng tuyệt đối trong 48 giờ, thuộc giai đoạn 1. Tỷ lệ 1,3 chưa đạt 1,5.

B đạt mức tăng 0,3 tại giờ 8, tỷ lệ là 1,3. Trước đó mức tăng lớn nhất là 0,2 ở giờ 5–7. C và E tăng tối đa 0,1, tỷ lệ 1,1. D tăng tối đa 0,1, tỷ lệ 10/9. Không ai đạt tiêu chí tỷ lệ 1,5 ở các giờ được ghi. Với D, chuỗi chỉ ghi đến giờ 11, còn việc không có AKI đến giờ 20 là giả định của ví dụ.

Giá trị đầu tại t=0 tình cờ cũng là giá trị nhỏ nhất trong mỗi chuỗi. Hai cách chọn nền cho cùng kết quả trong ví dụ này, nhưng chưa cách nào được xác minh cho dữ liệu thật. Nhóm còn phải xem xét nền trước nhập viện và thông tin nhìn ngược bảy ngày.

Ví dụ không có nước tiểu hay cân nặng, nên nhãn chỉ dựa trên hai tiêu chí creatinine. Người chỉ đạt tiêu chí qua nước tiểu có thể bị ghi âm hoặc không xác định ở đây dù đủ tiêu chí AKI đầy đủ. Chưa biết khoảng thiếu đó lớn đến đâu khi chưa kiểm tra được biểu đồ nước tiểu và cân nặng.

## Logic ba trạng thái và bảng nhãn tính tay

Trước hết, người bệnh phải còn sống, còn được quan sát, thuộc bối cảnh đủ điều kiện và chưa có biến cố chính tại mốc. Với AKI mới phát, người đã có AKI tại mốc không còn hàng dự báo mới phát. Không có hàng khác với có hàng nhưng chưa xác định nhãn.

Một hàng đủ điều kiện là dương khi biến cố xảy ra trong (t,t+6]. Hàng âm cần bằng chứng không có biến cố suốt cửa sổ, kể cả khi không ghi nhận biến cố nào về sau. Khi quan sát dừng trong cửa sổ trước khi thấy biến cố, nhãn không xác định. Tử vong trước biến cố cũng được ghi không xác định với mã cạnh tranh nếu câu hỏi chính không phải tử vong. Ghi 0 cho một khoảng chưa được quan sát sẽ khẳng định điều ta chưa biết.

Trong phép tính này, giờ dừng là mốc đã rời quan sát, không xác nhận trạng thái tại chính mốc đó. Vì thế cần giờ dừng > t+6 để ghi âm. Nếu nguồn khác xác nhận không biến cố đến và gồm t+6, trường hợp dừng đúng cuối cửa sổ có thể ghi âm theo quy ước quan sát ấy. Bảng này không kiểm tra trường hợp dừng đúng biên.

Linh bắt đầu với A tại t=0. Cửa sổ (0,6] chứa AKI và chuyển khoa ở giờ 5 nên cả hai nhãn đều dương. Tử vong giờ 18 nằm ngoài cửa sổ đã được quan sát đến giờ 20, nên nhãn tử vong âm.

C dừng ở giờ 4. Với cả ba câu hỏi, bốn mốc t=0..3 đều có cửa sổ chưa quan sát đủ, nên nhãn không xác định do bị cắt. E tử vong ở giờ 4. Bốn mốc t=0..3 là dương với câu hỏi tử vong, nhưng không xác định do tử vong cạnh tranh với câu hỏi AKI và chuyển khoa.

“Nếu ghi C âm, ta tạo thêm bốn hàng âm mà không biết trọn cửa sổ,” Linh nói. Số hàng âm của câu hỏi thận sẽ tăng từ 8 lên 12 chỉ bằng cách đổi cách ghi. Minh rút đề xuất ấy và cả đề xuất gộp, vì nhãn gộp có thể nổ ở thành phần sớm nhất, che mất biến cố nào tạo ra kết quả và cách xử lý đồng hồ, cạnh tranh.

Linh nhắc rằng cách lưu nhãn cạnh tranh chưa xác định đại lượng nguy cơ đích hay phương pháp xử lý trong huấn luyện và đánh giá. Tử vong và xuất viện có thể cần xử lý riêng. Tự động bỏ các hàng này có thể gây thiên lệch chọn mẫu. Bỏ tám hàng không xác định của AKI để lại 17 hàng, với tỷ lệ dương 9/17.

Linh kiểm từng mốc. Với AKI, t=0 và 1 mỗi mốc có 1 dương, 2 âm và 2 chưa xác định trên 5 hàng. Ở t=2 và 3, mỗi mốc có 2 dương, 1 âm và 2 chưa xác định trên 5 hàng. B có biến cố đúng biên phải ở giờ 8, thuộc khoảng (2,8] đóng phải, nên đã là dương tại t=2.

Đến t=4, C và E đã rời theo dõi, còn 3 hàng với 2 dương và 1 âm. Đến t=5, A đã đạt tiêu chí AKI, còn 2 hàng với 1 dương và 1 âm. Cộng lại được 9 dương, 8 âm và 8 chưa xác định trên 25 hàng. Trong tám hàng chưa xác định, bốn của C bị cắt theo dõi và bốn của E có tử vong cạnh tranh.

Chuyển khoa cho đúng các tổng ấy vì giờ biến cố của A và B được đặt trùng với giờ AKI trong ví dụ. Hai loại biến cố vẫn khác nhau. Với tử vong, tổng là 4 dương, 18 âm và 4 chưa xác định trên 26 hàng. Bốn hàng dương của E là t=0..3, bốn hàng chưa xác định của C bị cắt. Hàng tử vong thứ 26 là A tại t=5. A đã rời tập nguy cơ AKI và chuyển khoa ở giờ 5, nhưng vẫn được theo dõi tử vong vì giờ tử vong giả định là 18.

Trong bảng, POS, NEG và NEI lần lượt là dương, âm và không xác định. Số trong ngoặc là tổng số hàng.

| t | Thận POS/NEG/NEI | Chuyển khoa | Tử vong |
|---|---|---|---|
| 0 | 1/2/2 (5) | 1/2/2 (5) | 1/3/1 (5) |
| 1 | 1/2/2 (5) | 1/2/2 (5) | 1/3/1 (5) |
| 2 | 2/1/2 (5) | 2/1/2 (5) | 1/3/1 (5) |
| 3 | 2/1/2 (5) | 2/1/2 (5) | 1/3/1 (5) |
| 4 | 2/1/0 (3) | 2/1/0 (3) | 0/3/0 (3) |
| 5 | 1/1/0 (2) | 1/1/0 (2) | 0/3/0 (3) |
| Tổng | 9/8/8 (25) | 9/8/8 (25) | 4/18/4 (26) |

## Độ sớm của cảnh báo

Khoảng dẫn, hay lead time, là thời gian từ cảnh báo đủ điều kiện đầu tiên đến biến cố. Cảnh báo đủ điều kiện phải xảy ra trước biến cố và có cửa sổ dự báo chứa biến cố. Nếu không có cảnh báo như vậy, khoảng dẫn không xác định. Ghi bằng 0 sẽ mang nghĩa khác, rằng cảnh báo xảy ra đúng lúc biến cố. Cảnh báo sớm hơn chưa chắc hữu ích nếu quy tắc quá nhạy; cảnh báo chỉ nổ sau khi tiêu chí đã đạt cũng không phải cảnh báo sớm. Phép đo ở đây chỉ xét quy tắc minh họa, chưa đo thời gian đến nhận diện lâm sàng.

Nhóm đặt một quy tắc để tự tính, không phải ngưỡng đề xuất. Tại mốc còn nguy cơ, cảnh báo khi creatinine đã biết trừ nền đạt ít nhất 0,2 mg/dL. A có cảnh báo đầu ở t=1 vì 1,2−1,0=0,2. AKI ở giờ 5 nằm trong (1,7], nên khoảng dẫn là 5−1=4 giờ.

B chỉ tăng 0,1 ở t=2..4, rồi đạt 0,2 tại t=5. AKI giờ 8 nằm trong (5,11], nên khoảng dẫn là 8−5=3 giờ. C, D, E không đạt 0,2 và không có AKI được ghi nhận, vì thế không có khoảng dẫn AKI để tính. Trong hai người có AKI, số bỏ sót là 0/2, cả theo nghĩa cảnh báo đủ điều kiện lẫn có bất kỳ cảnh báo trước biến cố.

“Chín hàng dương không phải chín biến cố,” Linh nhắc. A có năm hàng dương t=0..4, B có bốn hàng t=2..5. Các cửa sổ của cùng người chồng lấn quanh một biến cố, nên các hàng không độc lập. Hai người tạo ra hai biến cố AKI và chín hàng dương trong 25 hàng có nguy cơ.

Với tử vong trong các cửa sổ đánh giá, E tạo một biến cố và bốn hàng dương t=0..3. Quy tắc creatinine không cảnh báo E, nên bỏ sót 1/1. A tử vong ở giờ 18, ngoài mọi cửa sổ đang tính, nên các hàng tử vong của A đều âm. Phép đếm phải giữ rõ đơn vị là hàng hay biến cố.
Không được trộn hai mẫu số của bảng ví dụ năm người thành một tuyên bố hiệu năng.

## Hợp đồng nghiên cứu tạm thời

Lan trở lại câu hỏi đầu buổi. “Chọn AKI làm câu chính giúp cả nhóm dùng cùng một đích. Các câu hỏi còn lại vẫn có thể phát triển riêng, với định nghĩa và nhãn riêng.”

Nhóm chọn tạm AKI mới phát từ giai đoạn ≥1, lần đầu đạt bất kỳ tiêu chí nào sau mốc và chưa đủ chuẩn tại mốc. AKI giai đoạn ≥2, nhiễm khuẩn huyết, tử vong và chuyển khoa là các biến thể hoặc mở rộng cần nhãn riêng. Lưới hằng giờ và chân trời sáu giờ vẫn chờ xác minh. Đầu ra là nguy cơ trong chân trời, chưa phải quyết định chăm sóc. Các thước đo phải ghi rõ chân trời, còn ngưỡng và chính sách cảnh báo được để mở.

| Trường | Thiết kế tạm thời |
|---|---|
| Mục đích | Nghiên cứu thuần túy: ước lượng nguy cơ thận mới phát trong chân trời, kiểm tra kỷ luật nhãn/đánh giá. Không triển khai, phân loại chăm sóc, tuyên bố cải thiện kết cục. |
| Quần thể | Nằm viện đang theo dõi creatinine theo bối cảnh đã nêu; tiêu chí đủ điều kiện cần được xác minh riêng. |
| Đủ điều kiện | Có nguy cơ tại mốc: còn sống, còn được quan sát, thuộc bối cảnh đủ điều kiện và chưa đạt tiêu chí AKI tại mốc. |
| Mốc/lưới | Hằng giờ t=0,1,2,… từ mốc vào nhóm bệnh nhân được chọn; chỉ dữ liệu đã biết tại mốc. |
| Chân trời | 6h tạm thời; (t,t+6] đóng phải; thước đo mang định danh chân trời. |
| Xác định biến cố | Lần đầu đạt tiêu chí AKI từ giai đoạn ≥1 sau mốc. Quy ước vận hành dùng giờ kết quả sẵn sàng, đồng thời lưu giờ đo và giờ đủ bằng chứng gán nhãn riêng. |
| Cạnh tranh/cắt | Tử vong/xuất viện trong cửa sổ trước đủ chuẩn: không xác định, mã cạnh tranh. Dừng quan sát trong cửa sổ: không xác định, mã cắt. Không ghi âm. |
| Ba trạng thái | Dương/âm/không xác định theo tập nguy cơ, mã con; vắng hàng không nhãn. |
| Đầu ra | Nguy cơ thận mới phát trong chân trời tại mốc; kiểu đầu ra được chốt ở mức nguy cơ, chưa chọn ngưỡng. |
| Đánh giá | Cấp mốc đếm/mẫu số theo mốc; cấp biến cố độ nhạy theo người có biến cố với quy tắc đủ điều kiện đã chốt, phân bố lead, không xác định khi không cảnh báo. Hàng mốc đo lặp theo người, không độc lập. |
| Khả thi/lùi | Tạm thời tới khi kiểm chứng quyền dữ liệu, nhìn ngược nền 7 ngày, thuật toán nền, trường giờ kết quả, biểu đồ nước tiểu/cân nặng. Nếu không thỏa, đưa AKI xuống câu hỏi mở rộng và biện luận lại câu chính, không âm thầm đổi nhãn. |

Dùng giờ kết quả làm mốc biến cố là quy ước vận hành của nhóm, không phải khẳng định AKI khởi phát đúng lúc hệ thống nhận kết quả. Kết quả đến muộn có thể dịch mốc biến cố, đổi nhãn trong chân trời, khoảng dẫn hoặc thứ tự với tử vong và xuất viện. Ví dụ trên không bộc lộ khác biệt vì giờ đo và giờ kết quả được đặt trùng nhau. Tên trường thật chưa xác minh.

Khả thi của hợp đồng còn phụ thuộc quyền dữ liệu, thông tin nền nhìn ngược bảy ngày, thuật toán nền, trường giờ kết quả, nước tiểu theo giờ, cân nặng và theo dõi liên tục sau chuyển khoa. Nhóm phải biện luận lại câu hỏi chính nếu dữ liệu được phép dùng không đáp ứng các điều kiện đó.

Lan kết luận: “Chốt biến cố khi nền tảng và các trường dữ liệu còn chưa kiểm chứng thì chưa phải là một quyết định lâm sàng. Nó mới chỉ là lời hứa trên bảng.”

PROMETHEUS chưa chọn tập dữ liệu, chưa huấn luyện trên dữ liệu thật và chưa được xác thực lâm sàng. Nhóm chưa chọn mô hình, đặc trưng, cách hợp nhất, ngưỡng hay hành động chăm sóc. Các con số trong bảng là phép tính tay trên năm dòng dữ liệu giả định, không phải kết quả lâm sàng.

Lan chỉ vào yêu cầu theo dõi creatinine. “Giả sử ta có đủ dữ liệu để làm đúng hợp đồng. Mô hình sẽ học diễn biến sinh lý, hay học cách nhân viên quyết định khi nào cần xét nghiệm?”

Câu hỏi ấy mở sang phần tiếp theo. Ngay cả khi một lệnh xét nghiệm đã có trước mốc dự báo, tần suất đặt lệnh và các can thiệp vẫn có thể mang dấu vết của quy trình chăm sóc. “Nếu vậy, ranh giới giữa tín hiệu sinh lý và dấu vết quy trình nằm ở đâu trong hợp đồng?” tôi hỏi; câu trả lời để lại cho phần sau.

## Tài liệu tham khảo và đọc thêm

- Singer và cộng sự, [The Third International Consensus Definitions for Sepsis and Septic Shock (Sepsis-3)](https://doi.org/10.1001/jama.2016.0287), JAMA, 2016.
- [KDIGO Clinical Practice Guideline for Acute Kidney Injury, 2012](https://kdigo.org/wp-content/uploads/2016/10/KDIGO-2012-AKI-Guideline-English.pdf).
- [KDIGO AKI/AKD Guideline, dự thảo công khai 2026](https://kdigo.org/wp-content/uploads/2016/10/KDIGO-2027-AKI-AKD-Guideline-Public-Review-Draft-Summary-of-Recommendations-and-Practice-Points.pdf).
