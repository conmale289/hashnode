---
title: "Chương 17: Khi điểm validation không đại diện"
datePublished: 2026-12-11T17:23:21.985Z
cuid: cmxj98ldl000002p778ymfodb
slug: ch-ng-17-khi-i-m-validation-kh-ng-i-di-n

---

Ngày 23 tháng 2, tôi vừa mở lại bảng theo dõi sprint thì Minh nhắn: “Anh vào triage F-19 được không?” Trong phòng họp, anh kéo một crop có vệt nhạt lên màn hình.

“It’s the lighting,” Minh nói.

Tôi nhìn crop, rồi nhìn dòng trạng thái của case: không có ảnh đầy đủ, không có prediction, không có run ID, không có nhãn tham chiếu. Câu nói của Minh có thể là một giả thuyết hữu ích, nhưng chưa phải một quan sát.

Linh xoay laptop về phía chúng tôi. “Đơn vị quan sát là gì? Một crop, một vật thể, một session hay một lần chạy? Nếu chưa khóa, đừng gọi đây là false negative.”

Huy mở manifest capture. Một số dòng có thời gian và camera ID; nhiều dòng khác để trống, hoặc không join được với source hash. Cột ánh sáng tồn tại ở vài bản ghi nhưng không có quy ước mức đo nhất quán. Ô trống được đánh dấu `empty/unrecorded`, không được điền bằng trí nhớ.

An không nhìn vào crop nữa. “Sprint này cần một câu trả lời có thể bảo vệ. Chúng ta có được phép đổi model không?”

“Chưa,” tôi nói. “Trước hết phải biết validation đang đại diện cho mixture nào.”

## Một điểm số có thể đổi mà mô hình không đổi

Minh muốn dựng một kiểm tra nhỏ ngay tại chỗ, thay vì tranh luận bằng trực giác. Chúng tôi dùng một script Python thuần thư viện chuẩn, không mạng, không model và không dữ liệu dự án. Lần chạy chính kết thúc với exit status 0; lần chạy lặp cho stdout giống byte-for-byte, `cmp` cũng trả 0. Đó là quan sát về artifact và khả năng tái lập của phép tính, không phải bằng chứng rằng mô hình dự án tốt hay xấu.

Tôi viết lên bảng phân rã của một phân phối chung:

`p(x,y) = p(x)p(y|x) = p(y)p(x|y)`.

`x` là ảnh và điều kiện đầu vào quan sát được, `y` là nhãn. Cùng một phân phối có thể được nhìn qua marginal của ảnh, conditional của nhãn theo ảnh, marginal của nhãn hoặc conditional của ảnh theo nhãn.

Từ đó, ba tên gọi thường dùng trở nên cụ thể hơn. Covariate shift giữ `p(y|x)` nhưng đổi `p(x)`: quy tắc dự đoán lý tưởng không đổi, còn mixture ảnh hoặc điều kiện chụp đổi. Label shift giữ `p(x|y)` nhưng đổi `p(y)`: hình thái ảnh trong từng lớp được giả định bất biến, nhưng tỷ lệ lớp đổi. Concept shift đổi `p(y|x)`: cùng một ảnh có thể được đánh giá theo quy tắc nhãn khác. Các định nghĩa này là giả định về bất biến, không phải nhãn có thể đọc thẳng từ một tập target không nhãn.

Linh gõ nhẹ vào dòng `p(y|x)`. “Nếu target không có nhãn, chúng ta có thể thấy `p_T(x)` khác, nhưng không tự biết conditional nào đã đổi.”

Đúng hơn, nếu không có một liên hệ cấu trúc nối source với target, hai thế giới có cùng ảnh target nhưng quy tắc nhãn khác nhau là không phân biệt được. Vì vậy, domain classifier có thể báo rằng ảnh thuộc hai miền khác nhau, nhưng nó không tự nói được lighting, prior nhãn hay taxonomy là nguyên nhân.

Linh yêu cầu tôi viết rõ “đang ước lượng cái gì” ngay dưới công thức. Nếu validation lấy mẫu ngẫu nhiên từng ảnh từ một pool, nó ước lượng rủi ro trên mixture của pool đó, không mặc nhiên ước lượng rủi ro trên vật thể mới, session mới hay điều kiện tương lai. Hai tập có cùng số ảnh vẫn có thể khác số source unit độc lập; một lô hoặc một phiên chụp lặp lại nhiều lần sẽ làm sai độ bất định nếu coi mọi ảnh là độc lập. Đây là lý do bảng condition phải ghi cả đơn vị lấy mẫu và group overlap, không chỉ đếm dòng manifest.

Tôi mô tả importance weighting bằng kỳ vọng để Minh thấy tại sao support xuất hiện trong điều kiện. Với loss `ℓ(f(x),y)`, rủi ro target là `E_T[ℓ]`. Nếu chỉ có mẫu source và giả định covariate shift, ta đổi tích phân:

$$
\mathbb{E}_T[\ell] = \int \ell(f(x), y)\, p_T(x, y)\, dx\,dy
$$

$$
= \int \ell(f(x), y)\, \frac{p_T(x)}{p_S(x)}\, p_S(x, y)\, dx\,dy.
$$

Tỷ số `β(x)` vì vậy nhân vào loss hoặc gradient của mẫu source. Nhưng nó không tạo ra ảnh ở vùng `p_T(x)>0` và `p_S(x)=0`; tỷ số ở đó không xác định. Nếu một vài ảnh có β rất lớn, tổng trọng số bị một số ít điểm chi phối, variance của ước lượng tăng. Cách sửa mixture chỉ hữu ích trong miền support đã quan sát và chỉ cho conditional được giả định bất biến.

“Nghĩa là ma trận condition không chỉ để kể chuyện,” Huy nói. “Nó còn cho biết chúng ta có support để đo hay không.”

Tôi gạch chân câu đó. Một ô target rỗng có thể là không có mẫu, có lỗi join, hoặc một điều kiện chưa được thu thập; ba khả năng ấy không nên bị gom thành accuracy bằng không.

Check A đặt classifier cố định trên hai condition tưởng tượng. Ở condition A, accuracy là `a_A = 19/20`; ở B là `a_B = 7/10`. Validation có mixture `(A,B)=(4/5,1/5)`, nên:

$$
\operatorname{Acc}_{\text{val}} = \frac{4}{5}\cdot\frac{19}{20} + \frac{1}{5}\cdot\frac{7}{10} = \frac{9}{10} = 0.90.
$$

Target đổi mixture thành `(3/10,7/10)`. Không thay classifier, ta có:

$$
\operatorname{Acc}_{\text{target}} = \frac{3}{10}\cdot\frac{19}{20} + \frac{7}{10}\cdot\frac{7}{10} = \frac{31}{40} = 0.775.
$$

Độ giảm là `1/8 = 0.125`. Khi trọng số B chạy qua `{0, 1/4, 1/2, 3/4, 1}`, accuracy tương ứng là `{19/20, 71/80, 33/40, 61/80, 7/10}`. Đây là phép tính mixture: cùng một hàm dự đoán, khác estimand. Nó không cho biết condition nào của dự án đã đổi.

Các giá trị Check A là mô phỏng số học được script in dưới dạng phân số và decimal; stdout đã quan sát được, nhưng không có ô nào là accuracy của model dự án. Hai lần chạy lặp lại chỉ xác nhận output của script trùng byte-for-byte; Python dùng cho artifact là 3.15.2 và lần chạy chính exit 0.

Nếu biết density source và target, ta có thể thử importance weighting với

$$
\beta(x) = \frac{q(x)}{p(x)} = \frac{p_T(x)}{p_S(x)}.
$$

Ước lượng trên source bằng trọng số này nhằm tái tạo kỳ vọng target khi `p_T(y|x)=p_S(y|x)`. Nhưng điều kiện support là bắt buộc: nơi target có xác suất dương phải có xác suất source dương. Nếu target xuất hiện vùng ảnh chưa từng có trong source, trọng số không thể tạo ra thông tin mới; vài trọng số cực lớn còn làm effective sample size sụt và phương sai tăng.

Minh hỏi: “Vậy chỉ cần reweight theo ánh sáng?”

“Chỉ khi ánh sáng thật sự là biến đủ, được ghi đáng tin, và giả định conditional bất biến đứng vững,” Linh đáp. “Nếu camera, session hoặc quy tắc nhãn cùng đổi, reweight một cột sẽ che mất vấn đề.”

## Khi ánh sáng chỉ là biến đứng tên

Huy đề nghị thêm một cột `Z`, nhưng không đặt tên nó là thiết bị hay site. Anh muốn cho thấy vì sao một bảng marginal dễ tạo câu chuyện sai. Chúng tôi dán nhãn phép thử đúng như artifact: **“simulated toy population; hand-set rates; not project data; does not identify the project's shift source”**.

Ở mức lighting “sáng”, có 80 quan sát `z1` và 20 quan sát `z2`; ở “tối”, có 20 `z1` và 80 `z2`. Error rate trong từng ô được đặt là 10% cho `z1`, 50% cho `z2`, giống nhau ở cả hai mức lighting. Vì thế marginal sáng có `18/100 = 0.18`, còn marginal tối có `42/100 = 0.42`.

Check B này là mô phỏng deterministic có assertion rằng tổng marginal bằng tổng các ô và rate theo cùng Z không đổi giữa lighting. Nó chỉ minh họa confounding; không phải phép đo F-19.

Linh đăng ký một falsifier cho câu “lighting alone”. Giả thuyết sẽ bị bác bỏ nếu sau khi stratify theo lighting, chênh lệch vẫn gắn ổn định với một field khác hoặc interaction có support; nếu cùng lighting nhưng các mức của field kia khác error vượt uncertainty đã định; hoặc nếu tái cân bằng mixture theo lighting mà gap vẫn còn. Nếu metadata ánh sáng thiếu hoặc target có ô rỗng, kết luận là `inconclusive`, không phải xác nhận giả thuyết.

## Label shift và bài toán BBSE

Một khả năng khác là label/prior shift. Nếu `p_T(x|y)=p_S(x|y)` nhưng prior lớp đổi, target có thể làm tỷ lệ dự đoán thay đổi dù cơ chế ảnh theo lớp được giả định giữ nguyên. BBSE dùng confusion matrix của classifier trên holdout source để nối prior target `p_T` với marginal nhãn dự đoán không nhãn `μ`:

$$
C\, p_T = \mu.
$$

Điều này đòi hỏi support target của mỗi lớp nằm trong source và ma trận kỳ vọng `C` khả nghịch; nếu confusion matrix gần suy biến, phép nghịch đảo nhạy với nhiễu. Khi `p(x|y)` đổi, giả định label shift vỡ và nghiệm không còn là prior có ý nghĩa.

Linh lấy Check C mô phỏng, cũng dán nhãn **“simulated toy population; hand-set rates; not project data; does not identify the project's shift source”**: hàng là `ŷ`, cột là `y`,

`C = [[0.90, 0.20], [0.10, 0.80]]`, `det(C)=0.70=7/10`.

Chọn prior target `[0.30,0.70]`, ta nhận được `μ = C p_T = [0.41,0.59]`. Nghịch đảo C cho lại `[0.30,0.70]` đúng ở mức số học population. Đây là mô phỏng với prior và rates đặt tay; stdout artifact chứa assertion `C @ recovered_prior == μ`, nhưng không phải ước lượng prior của dự án.

“Không nhãn không có nghĩa là không cần giả định,” tôi nói. “BBSE không phân biệt được label shift với covariate hay concept shift nếu `p(x|y)` không bất biến.”

Linh viết thành quy trình bốn bước để tránh biến công thức thành nút bấm thần kỳ. Một, khóa classifier và ước lượng `C` trên holdout source có nhãn, với quy ước hàng là nhãn dự đoán và cột là nhãn thật. Hai, chạy classifier trên target không nhãn để đếm marginal `μ` của các nhãn dự đoán. Ba, giải hệ tuyến tính `C p_T=μ`, kiểm tra nghiệm không âm và tổng bằng một. Bốn, báo điều kiện support, độ ổn định của nghịch đảo và sai số do ước lượng C. Nếu C gần suy biến, một thay đổi nhỏ ở μ có thể làm prior ước lượng dao động mạnh; nếu classifier bỏ hẳn một lớp, hệ không thể khôi phục prior lớp đó. Đây là giới hạn của phương pháp, không phải lỗi số học.

Check C chỉ chọn ma trận hai lớp vừa đủ để nhìn thấy cơ chế. `C` có đường chéo tương đối cao nên determinant `7/10` khác không; khi nhân với prior target, hai phần tử của μ vẫn nằm trong simplex. Script dùng `Fraction` để assertion không bị sai do làm tròn số thực. Cách làm ấy kiểm tra phép biến đổi đại số, không biến một prior được đặt tay thành bằng chứng rằng tỷ lệ lỗi của xưởng đã đổi.

Concept shift còn khó hơn: nếu quy tắc gán nhãn `p(y|x)` đổi vì taxonomy hoặc tiêu chí người đánh giá, reweight ảnh và prior cũ không học được quy tắc mới. Cần nhãn target, audit taxonomy và theo dõi thay đổi theo thời gian.

## Validation nào mới là validation?

Chúng tôi chuyển từ công thức sang câu hỏi về population. WILDS phân biệt domain generalization, nơi domain test có thể tách khỏi domain train, với subpopulation shift, nơi các domain có thể đã thấy nhưng tỷ trọng của chúng đổi. Trong trường hợp thứ hai, một random split từ cùng pool vẫn có thể cho điểm đẹp mà không ước lượng mixture triển khai. Metadata domain và condition vì thế là một phần của estimand, không phải ghi chú phụ.

Tôi phác ba cột trên bảng: training-domain validation, leave-one-domain-out validation và test-domain oracle. DomainBed xem model selection là một phần của bài toán DG: training-domain chọn checkpoint trên miền đã thấy; leave-one-domain-out giả lập miền chưa dùng bằng cách để một domain làm validation; oracle dùng test domain để chọn là không hợp lệ khi triển khai thật vì nó biết đáp án. Mỗi cách mã hóa một giả định khác về quan hệ train–test.

Điểm khó nằm ở checkpoint, không chỉ ở thuật toán huấn luyện. Nếu ta chọn epoch có điểm cao nhất trên training domains, ta đang giả định những miền đó đại diện cho test. Nếu luân phiên để một domain làm validation, ta giảm số miền dùng để học và đổi câu hỏi thành “bỏ một miền đã biết thì còn tổng quát không?”. Nếu dùng oracle, ta có thể xếp hạng đẹp nhưng đã dùng thông tin không có trong triển khai. Không có lựa chọn nào là trung lập; cần ghi nó như một phần của protocol và giải thích vì sao gần với deployment estimand.

Linh thêm một hàng “worst-domain” vào bản nháp. Trung bình có thể giữ nguyên khi một domain nhỏ sụt mạnh; nếu chi phí bỏ sót tập trung ở domain ấy, mean không đủ. Ngược lại, worst-domain trên một domain có rất ít source unit cũng có uncertainty lớn. Vì vậy ma trận phải giữ counts, group và khoảng bất định cùng metric, thay vì chỉ tô màu ô đỏ/xanh. Cách báo cáo này không kết luận F-19 thuộc DG hay subpopulation shift; nó chỉ bảo đảm câu hỏi sau sẽ phân biệt được hai trường hợp.

An hỏi: “Vậy một con số validation không nói gì sao?”

“Nó nói một điều kiện cụ thể,” tôi trả lời. “Nhưng phải ghi điều kiện đó: đơn vị độc lập, mixture, split, threshold và population. ID score không tự biến thành OOD claim.” WILDS cũng cảnh báo robustness trên corruption tổng hợp không nhất thiết chuyển sang shift tự nhiên giữa các tập dữ liệu.

Minh nhắc tới ImageNet-C. Benchmark này áp các corruption tổng hợp, gồm 15 loại với 5 mức severity trên ảnh validation ImageNet. Nó hữu ích để kiểm tra một họ nhiễu đã định nghĩa, nhưng không phải re-collection của camera và người vận hành thật. ImageNet-V2 lại là một bộ test được thu thập lại theo quy trình gần bản gốc; khoảng cách ở đó đặt câu hỏi về generalization tới ảnh hơi khó hơn và các lựa chọn thu thập/gán nhãn, chứ không chứng minh nguồn F-19.

“AugMix có sửa ánh sáng không?” Minh hỏi.

AugMix trộn các phép biến đổi ngẫu nhiên và thêm consistency Jensen–Shannon giữa dự đoán gốc và các view biến đổi, nhắm tới robustness trên corruption cụ thể. Nhưng augmentation luôn mã hóa giả định rằng nhãn bất biến dưới phép biến đổi. Nếu brightness, màu hoặc một biến đổi khác làm thay đổi ý nghĩa lớp, augmentation có thể xóa tín hiệu thật hoặc giữ lại tương quan giả. Nó không thay thế metadata condition, nhãn target hay phép holdout.

Tôi vẽ hai mũi tên đối lập. Re-collection như ImageNet-V2 thay đổi quá trình thu thập và người chọn ảnh; corruption như ImageNet-C giữ ảnh rồi áp phép biến đổi đã định nghĩa. AugMix chủ yếu tập cho mô hình không nhạy với họ biến đổi mà nhóm tác giả chọn, chứ không tạo ra bất biến đúng cho mọi domain tương lai. Một phép augmentation “hợp lý” trên ảnh tự nhiên có thể phá vết màu vốn là tín hiệu lỗi trên dây chuyền. Chỉ có kiểm tra nhãn và điều kiện triển khai mới cho biết biến đổi đó giữ nghĩa hay đổi nghĩa.

Minh mở notebook augmentation cũ. “Nếu ta tăng brightness trong train, model có thể bớt sợ đèn.”

“Có thể,” tôi nói, “nhưng đó là một intervention có giả định. Nếu brightness tương quan với loại lỗi hoặc với quy tắc kiểm tra, ta vừa xóa một tín hiệu có thật. Hãy ghi giả định vào architecture/data card, rồi kiểm tra trên condition holdout; đừng gọi benchmark corruption là bằng chứng cho xưởng.”

## Ma trận trước, model sau

An hỏi lần cuối: “Thông điệp cho nhóm sử dụng là gì?”

“Validation hiện có thể đúng với mixture của nó,” tôi nói, “nhưng chúng ta chưa chứng minh nó đại diện cho điều kiện nội bộ. Chưa định danh nguồn shift. Không đổi CNN hay Transformer trong sprint này.”
