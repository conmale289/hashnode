---
title: "Chương 14. Khi ảnh rời khỏi dữ liệu huấn luyện"
datePublished: 2026-12-15T08:39:48.839Z
cuid: cmxogaphs000208l3dywf9w7o
slug: ch-ng-14-khi-nh-r-i-kh-i-d-li-u-hu-n-luy-n
tags: artificial-intelligence, machine-learning, healthcare

---

![Cột baseline: accuracy 0.993 ở site A nhưng chỉ 0.547 ở site B, gần mức đoán ngẫu nhiên; mô hình có augmentation đạt 0.960 và 0.980. Luật chỉ nhìn vạch quét đạt 0.907 ở site A và 0.487 ở site B, cho thấy mô hình baseline học đường tắt. Có kèm ảnh mẫu hai site.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/7200b788-4ceb-4753-9c02-619b31e5c80e.png)

*Hình 14. CNN baseline đạt accuracy rất cao ở site A nhưng gần mức ngẫu nhiên ở site B, vì tại site A vạch quét đi cùng nhãn (đường tắt); tại site B nó không còn dự đoán nhãn. Augmentation khôi phục kết quả, nhưng dải augmentation được chọn biết trước kiểu dịch chuyển nên không chứng minh khả năng tổng quát hoá. Dữ liệu tổng hợp.*

## Một bản sao vẫn có thể là một thế giới khác

Minh nhắn tôi lúc 8 giờ 17 sáng: **site B vẫn ra mask, nhưng cờ quality đổi màu**.

Tôi đọc lại tin nhắn hai lần. “Site B” chỉ là tên chúng tôi đặt cho một nhánh fixture tổng hợp; chưa có site bệnh viện nào, scanner nào, hay ảnh nào bước vào ASCLEPIUS. Nhưng chính sự tiện tay của cái tên làm tôi lo. Một nhãn giả rất dễ biến thành một sự kiện thật trong slide demo.

Minh kéo màn hình sang phía tôi. Cậu đã nhân bản các hàng dữ liệu hai chiều, giữ nguyên nhãn và hình học, rồi đổi intensity, contrast và một offset mang tính acquisition. Một đường phân cách vẫn hiện ra. Một vài dự báo vẫn có vẻ chắc chắn. Cờ quality thì không thống nhất với cảm giác nhìn bằng mắt.

“Em nghĩ model gặp domain shift,” Minh nói.

“Ta chưa có model ảnh,” tôi đáp. “Và chưa biết có shift hay lỗi preprocessing. Hãy bắt đầu bằng việc không đặt tên cho triệu chứng.”

Linh mở notebook. “Có ít nhất năm khả năng: đầu vào đổi nhưng quan hệ với target giữ nguyên; tỷ lệ lớp hoặc quần thể đổi; cách tạo nhãn đổi; mô hình bám shortcut; hoặc pipeline đưa tensor sai. Nếu gọi tất cả là OOD, dashboard sẽ có một từ rất đẹp để che một câu hỏi chưa làm.”

Lan không nhìn overlay. Cô nhìn bảng manifest. “Nếu output tự tin nhưng input không có provenance đủ rõ, nó được phép làm gì?”

Câu hỏi ấy nối thẳng với handoff của phần 13. Chúng tôi đã học rằng feature map không phải mask, mask không tự là bệnh, và Dice hay IoU không trả lời thay intended use. Bây giờ, ngay cả khi đã có một output hợp lệ về shape, tôi vẫn phải hỏi: nó có đang đứng trong thế giới mà dữ liệu phát triển từng mô tả không?

## Shift không phải một từ duy nhất

Gọi $X$ là đầu vào quan sát được và $Y$ là target theo một reference standard cụ thể. Dữ liệu phát triển có phân phối $P_{\text{train}}(X,Y)$; dữ liệu mà ta muốn dùng sau này có phân phối $P_{\text{test}}(X,Y)$. “Tổng quát hóa” không chỉ là đạt điểm cao trên một tập được tách ra từ cùng chiếc túi dữ liệu. Nó là giả thuyết rằng những quan hệ cần cho quyết định vẫn đứng vững khi quá trình lấy mẫu, đo đạc hoặc gán nhãn thay đổi (Nguồn 125).

### Covariate shift

Trong covariate shift, marginal của đầu vào đổi nhưng conditional target được giả định giữ nguyên:

$$P_{\text{test}}(X) \ne P_{\text{train}}(X), \qquad P_{\text{test}}(Y\mid X)=P_{\text{train}}(Y\mid X).$$

Ví dụ trực giác: cùng một loại phép đo và cùng quy ước target, nhưng scanner mới tạo tương phản hoặc nhiễu khác; các vùng $X$ xuất hiện thường xuyên hơn hoặc ít thường xuyên hơn. Đây là giả định mạnh. Khi acquisition thay đổi, không được tự động tuyên bố conditional giữ nguyên chỉ vì file vẫn có cùng số chiều. Nghiên cứu về causal mismatch trong medical imaging tách acquisition, population, annotation, prevalence và các dạng manifestation thay vì gộp chúng thành một “nhiễu ảnh” (Nguồn 125).

### Prior shift và label shift

Trong prior shift, cách viết đơn giản là $P(Y)$ đổi còn $P(X\mid Y)$ được giả định giữ nguyên. Với label shift, hai tên thường được dùng gần nhau; điều quan trọng là phải ghi rõ giả định của protocol. Nếu tỉ lệ các lớp ở cohort đích đổi, cùng một sensitivity đặc trưng có thể dẫn tới predictive value khác vì base rate đã đổi. Một ví dụ số nhỏ, chỉ để kiểm xác suất, không phải số liệu ASCLEPIUS: nếu một class có prior $0{,}1$ trong phát triển và $0{,}3$ ở quần thể mới, thì prior đã tăng ba lần. Không thể sửa việc đó bằng cách thêm vài ảnh nhiễu vào training rồi gọi là “đã đại diện”. Nếu prevalence ảnh hưởng quyết định, protocol phải đo và báo cáo nó; không suy ra từ một random split tiện lợi (Nguồn 125).

### Concept shift và conditional shift

Concept shift là khi quan hệ $P(Y\mid X)$ thay đổi. Một hình ảnh tương tự có thể được gán target khác vì intended use đổi, reference standard đổi, tiêu chí annotation đổi, hoặc cơ chế tạo target thay đổi. Trong y tế, “nhãn” không chỉ là một cột 0/1: nó có người đọc, hướng dẫn, thời điểm, mức bất đồng và bối cảnh sử dụng. Nếu site mới dùng quy ước annotation khác, việc so accuracy với site cũ có thể đang trộn hai câu hỏi.

Acquisition shift là thay đổi trong quá trình đo: scanner, protocol, view, spacing, orientation, crop, intensity và missingness. Site shift có thể bao gồm nhân sự, workflow, population hoặc phần mềm. Annotation shift là thay đổi trong người gán nhãn hay reference process. Những dấu vết này có thể cùng xảy ra. Một ảnh ngoài marginal train không tự cho biết là covariate shift, concept shift hay lỗi decode. Vì vậy Linh lập bảng cạnh manifest: biến nào đã đổi, biến nào được giả định bất biến, và bằng chứng nào đủ để phân biệt (Nguồn 125).

Tôi viết lên bảng:

| Câu hỏi | Điều cần khóa | Điều chưa được suy ra |
|---|---|---|
| $X$ có đổi không? | acquisition, site, scanner, protocol, preprocessing | không suy ra model hỏng |
| $P(Y)$ có đổi không? | cohort, sampling, prevalence | không sửa bằng random split |
| $P(Y\mid X)$ có đổi không? | target semantics, reference, annotation policy | không gọi là covariate shift |
| input có hợp đồng không? | shape, range, orientation, spacing, lineage | không phát score khi mismatch |

Lan gạch chân dòng cuối. “Nếu contract chưa đủ, trạng thái là hold. Không phải ‘model hơi bất định’.”

## Random split trả lời một câu hẹp

Minh chỉ vào slide cũ: random split accuracy 93,05556%. “Nếu cùng fixture đã tách ngẫu nhiên mà ổn, sao site B lại chỉ còn 77,77778%?”

Tôi bảo cậu đừng dùng câu “chỉ còn” như thể 93% là quyền sở hữu của hệ thống. Con số đầu tiên trả lời một câu hẹp: với các hàng được lấy ngẫu nhiên từ quy trình tạo dữ liệu gần như tương tự, phép học này làm gì trên phần còn lại? Nó không trả lời scanner mới, site mới, thời gian sau, protocol mới, prevalence mới hay reference standard mới.

Nếu một bệnh nhân có nhiều study hoặc một study có nhiều series, random split theo row có thể đưa các bản ghi liên quan vào cả train và test; khi ấy estimate không còn trả lời đúng câu hỏi độc lập cần hỏi. Đơn vị tách phải được đăng ký trước khi xem kết quả: patient, study, series, site, scanner, protocol, thời gian — tùy claim generalization. Internal validation, temporal validation và external validation là những câu hỏi khác nhau; thử nhiều partition rồi giữ partition cho điểm đẹp làm mất ý nghĩa của estimate (Nguồn 37; 55; 125).

Linh dựng bốn cột:

1. **Random/internal split:** kiểm tra một snapshot gần điều kiện phát triển, sau khi group đúng để tránh rò rỉ.
2. **Patient/study/series holdout:** kiểm tra độc lập giữa các đơn vị có liên quan.
3. **Site/scanner/protocol/temporal holdout:** kiểm tra một nguồn biến thiên cụ thể đã được đăng ký.
4. **External validation:** kiểm tra trên cohort độc lập, có target population, acquisition, reference standard, missingness và subgroup phù hợp intended use.

Không có cột nào tự động “tốt hơn”. Một external cohort có reference standard không tương thích vẫn không trả lời claim cần hỏi. Một random split tốt không được trình bày như external validation. Với ASCLEPIUS, tất cả các cột này mới là thiết kế; chưa có cohort, model hay clinical score.

External validation vì thế không chỉ là đổi thư mục dữ liệu. Nó cần mô tả target population, inclusion/exclusion, acquisition và scanner, missingness, subgroup, thời gian, quy trình tạo reference, calibration và khoảng tin cậy phù hợp câu hỏi. Nếu những điều kiện ấy không được ghi trước, “external” chỉ là một tính từ cho một tập dữ liệu khác. Tôi yêu cầu manifest giữ cả những trường hợp bị loại và lý do loại; thiếu dữ liệu cũng là một phần của domain, không phải khoảng trắng được phép giấu đi (Nguồn 37; 55; 125).

## Fixture local: một phép chạy hẹp, không phải bệnh viện thu nhỏ

Minh chạy lại lab từ repository root. Script dùng 240 hàng hai chiều, seed 14014, nhãn nhị phân tổng hợp. 168 hàng site A được dùng trong nhánh train; 72 hàng giữ làm test cùng site. Nhánh shifted-site giữ các ID test nhưng áp dụng intensity +0,48 ở feature thứ nhất, contrast nhân 1,32 và acquisition offset +0,82 ở feature thứ hai. Bảy logistic model nhỏ được huấn luyện trên bootstrap samples; các phép biến đổi, nhãn và dự báo đều là synthetic (Nguồn 131; 132).

Run CPython 3.15.2, Python standard library, exit status 0, stdout và source có hash trong metadata. Điều observed là bytes và phép tính của script; điều simulated là toàn bộ fixture. Đây không phải ảnh y khoa, không phải output của model ảnh, không phải benchmark và không phải validation (Nguồn 131; 132).

| Thiết lập fixture | Accuracy | Entropy trung bình (bit) | OOD distance trung bình | Wrong |
|---|---:|---:|---:|---:|
| random split, baseline | 0,9305556 | 0,1800256 | 1,2907474 | 5 |
| shifted site, baseline | 0,7777778 | 0,2426481 | 1,5353106 | 16 |
| shifted site, augmentation intensity/contrast | 0,7777778 | — | 1,5353106 | 16 |

Trong fixture, chênh lệch accuracy là $0{,}9305556-0{,}7777778=0{,}1527778$, tức 15,27778 điểm phần trăm; Python đã kiểm phép trừ này. E172 chỉ cho phép nói rằng implementation synthetic này thay đổi như vậy giữa hai điều kiện (Nguồn 131; 133). Nó không cho phép nói “model ASCLEPIUS giảm 15 điểm”, vì ASCLEPIUS chưa có model hay ảnh.

“Vậy augmentation thất bại?” Minh hỏi.

“Phép augmentation đã chọn không cải thiện fixture shifted-site này,” Linh sửa. “Nó mô hình hóa intensity/contrast, không mô hình hóa acquisition offset. Không có cohort độc lập, không có ablation đủ rộng, và không có lý do để nâng một kết quả hẹp thành định luật.” Bounded inference ấy được ghi ở E174 (Nguồn 135).

## Augmentation không thể phát minh ra target

Augmentation là cách tạo các biến thể được giả định hợp lý của dữ liệu. Với một phép biến đổi $T$, ta cần biết target có giữ nguyên, đổi theo một quy tắc equivariant, hay không còn xác định. Nếu $Y$ giữ nguyên, ta đang giả định $f(T(X))=f(X)$. Với segmentation, biến đổi không gian phải áp dụng nhất quán cho ảnh và mask; đổi một bên là tạo label sai. Với một số phép intensity hoặc noise, target có thể được giả định bất biến cho task cụ thể; nhưng giả định ấy cần được đăng ký, không được gắn nhãn “robustness” sau khi thấy kết quả (Nguồn 125; 130).

Augmentation mở rộng những biến thiên mà nhóm đã nghĩ tới. Nó không tự thay scanner thật, không tạo prevalence mới, không tạo bất đồng annotation, không tái hiện reference-standard drift và không chứng minh shortcut đã bị loại. Nếu site B có một artifact chưa biết, blur và noise đẹp trong training có thể chỉ làm model quen với hai artifact do kỹ sư tưởng tượng.

Minh muốn thêm nhiều biến đổi hơn. Lan hỏi: “Biến đổi đó có làm mất dấu hiệu mà target dựa vào không?” Linh hỏi tiếp: “Nếu mask phải biến đổi theo, ai phê chuẩn quy tắc? Nếu nhãn thay đổi, ta đang augmentation hay đang tạo một bài toán khác?”

Quyết định tạm thời của chúng tôi: ghi augmentation matrix trước training; mỗi dòng có invariant/equivariant assumption, range, cấm biến đổi, cách biến đổi mask và test holdout. Augmentation là một giả thuyết kỹ thuật, không phải vé miễn external validation.

## Khi xác suất trông quá bình tĩnh

Minh mở case tổng hợp 206. Dự báo sai, confidence 0,9953885; ensemble variance 0,0000664; predictive entropy 0,0424257 bit; OOD distance 0,9064.

“Nếu variance thấp như vậy mà vẫn sai, ensemble có ích gì?”

“Nó có thể là một tín hiệu,” tôi nói, “nhưng không phải giấy chứng nhận đúng.”

Với một phân phối dự báo nhị phân $p=(p_0,p_1)$, predictive entropy là

$$H(p)=-\sum_k p_k\log_2 p_k.$$

Entropy thấp nghĩa là phân phối dự báo tập trung; không đồng nghĩa với target đúng. Để kiểm arithmetic, nếu $p_1=0{,}8$ thì $H=-0{,}8\log_2(0{,}8)-0{,}2\log_2(0{,}2)\approx0{,}721928$ bit; Python đã tính giá trị này. Đây là entropy của một vector xác suất minh họa, không phải calibration hay confidence lâm sàng.

Với ensemble có các xác suất class 1 là $0{,}6,0{,}7,0{,}8,0{,}9,1{,}0,0{,}8,0{,}9$, trung bình là $0{,}8142857$. Variance quần thể $M^{-1}\sum_m(p_m-\bar p)^2$ bằng $0{,}0155102$; Python đã kiểm. Ensemble variance đo mức bất đồng giữa các thành viên theo cách định nghĩa đó, không đo mọi nguồn bất định.

**Aleatoric uncertainty** là bất định gắn với nhiễu hoặc mơ hồ của quan sát: hai phép đo có thể không đủ thông tin để tách target. **Epistemic uncertainty** là bất định của mô hình do dữ liệu, tham số hoặc vùng support chưa đủ. Phân biệt này hữu ích để thiết kế câu hỏi, nhưng một scalar trên UI không tự phân rã được hai nguồn. Một ensemble độc lập có thể cung cấp tín hiệu về bất đồng mô hình; MC Dropout dùng các stochastic forward pass theo một diễn giải Bayesian xấp xỉ. Cả hai là phương pháp cần đánh giá dưới các strata shift, không phải lựa chọn đã được ASCLEPIUS phê duyệt (Nguồn 126; 128; 129).

Nghiên cứu benchmark uncertainty dưới dataset shift ghi nhận accuracy và chất lượng uncertainty có thể suy giảm khi shift tăng; calibration trên i.i.d. không bảo đảm chuyển sang shifted/OOD. Trong benchmark đó, deep ensemble tốt trên nhiều metric, nhưng dataset, architecture, metric và số thành viên của paper không truyền thành policy cho hệ thống của chúng tôi (Nguồn 126; 128).

## OOD, khoảng cách và quyền được từ chối

OOD là một câu hỏi về support: điểm này có đủ giống vùng mà hệ thống từng được phát triển để phép dự báo có ý nghĩa không? Nó không đồng nhất với “sai”. Một site mới có thể là near-shift trong support mở rộng; một pattern lạ có thể là novelty; một tensor sai preprocessing có thể bị gắn nhãn OOD dù nguyên nhân thật là pipeline bug.

Với classifier có logits $z_k$, MSP thường được viết là $s_{\text{MSP}}=\max_k\operatorname{softmax}(z)_k$. Công trình nền tảng về MSP đề xuất nó như baseline cho misclassification và OOD, đồng thời cảnh báo softmax probability không phải confidence trực tiếp (Nguồn 127). Trong fixture của chúng tôi, “confidence” là $\max(p,1-p)$ của logistic output, còn OOD distance là khoảng cách Euclidean tới centroid train sau standardization. Đó là detector minh họa, không phải detector đã xác nhận (Nguồn 131; 132).

Giới hạn của những tín hiệu này cũng đã được ghi: dưới shift tăng dần, accuracy và chất lượng uncertainty có thể suy giảm, calibration đo trên i.i.d. có thể chuyển kém sang shifted/OOD, và một score như MSP chỉ là baseline, không phải safety gate đơn độc (Nguồn 126; 127).

Case 206 làm lộ vấn đề: confidence cao, entropy thấp, variance thấp và distance không cao. Một bộ tín hiệu có thể bỏ sót một lỗi. Ngược lại, distance cao không chứng minh dự báo sai; nó chỉ nói điểm xa một centroid theo metric được chọn. Đặt threshold sau khi xem vài case sẽ biến fixture thành câu chuyện tự xác nhận.

Selective prediction làm rõ trách nhiệm hơn một con số confidence. Gọi $g(X)\in\{0,1\}$ là hàm accept, trong đó 1 nghĩa là hệ thống cho phép output đi tiếp và 0 nghĩa là abstain/handoff. **Coverage** là tỷ lệ được accept; **risk** là lỗi trong phần được accept. Ta có thể vẽ coverage–risk curve, nhưng curve chỉ có nghĩa khi outcome, grouping, support, reference và chi phí review đã được định nghĩa. Tăng abstention có thể giảm risk nhưng tăng workload; false alarm có thể làm người review bỏ qua cờ; automation bias có thể khiến một người tin output chỉ vì UI cho nó màu xanh.

Đây cũng là lý do không nên gom mọi bất định vào một cột tên “confidence”. Entropy nói về độ phân tán của phân phối dự báo; variance nói về bất đồng trong ensemble; không cột nào tự nói rằng reference standard ổn định, target semantics đúng, hay người nhận có đủ thời gian. Một review packet tốt phải cho phép người đọc truy ngược từ cờ abstain về input, transform, model/config và phép đo đã tạo cờ (Nguồn 126; 128; 127).

Lan yêu cầu review packet có raw input, reference khi được phép, prediction/probability, quality flag, uncertainty method, OOD signal, input/config/weights hash, domain metadata và lý do handoff. “Human-in-the-loop” không có nghĩa bác sĩ có thể sửa mọi lỗi. Nó phải chỉ rõ ai nhận, trong bao lâu, được phép làm gì, log ra sao và khi nào escalation. Đây là đề xuất bounded của protocol ASCLEPIUS cho architecture review, không phải policy clinical đã được nguồn chứng minh (Nguồn 126; 127). Chưa có threshold, recipient hay policy clinical nào được duyệt.

## Một cuộc kiểm tra không có kết thúc tiện lợi

Buổi chiều, Minh trình bày matched pairs: cùng hàng hình học, một bản giữ nuisance, một bản đổi intensity; rồi một bản combined shift và một pattern novel. Cậu muốn đặt các mask cạnh nhau để hỏi “bản nào đẹp hơn”.

Linh ngăn lại. “Trước đó phải ghi reference convention và domain label. Nếu target semantics chưa giữ nguyên, khác biệt output chưa nói gì về robustness.”

Tôi yêu cầu replay manifest: bytes → decode → transform → tensor; shape, range, orientation, crop, preprocessing version, config hash và domain metadata. Nếu mismatch ở đây, phải hold diễn giải model. Nếu input contract sạch mà output đổi dưới nuisance matched, mở shortcut/acquisition investigation. Nếu uncertainty không tách được nhóm, giữ review; không đặt threshold từ fixture. Nếu các check nhất quán, chỉ đủ mở architecture review có điều kiện.

Lan kéo một output “đẹp” ra giữa bàn. “Mask này không được đi tiếp chỉ vì nó đẹp. Tôi cần biết nó đến từ input nào, qua transform nào, reference nào, uncertainty nào, và ai sẽ nhìn nó nếu hệ thống abstain.”

Tuấn cập nhật milestone trên bảng: **domain-shift/OOD protocol design — chờ artifact và review**. Cậu xóa chữ “demo validated”. Không ai phản đối. Một tiến độ nhỏ nhưng thật: chúng tôi đã đổi cách nói trước khi đổi model.

Tôi đóng bảng bằng ba nhóm.

**Đã biết:** covariate, prior/label và concept shift là các giả định khác nhau; acquisition, site và annotation có thể đổi đồng thời; random split trả lời câu hỏi hẹp; augmentation chỉ có ý nghĩa với giả định label-preserving/equivariant; entropy, variance, MSP và distance là tín hiệu có điều kiện.

**Observed trong fixture:** random baseline 0,9305556, shifted baseline 0,7777778; 16 lỗi shifted-site, trong đó 6 lỗi confidence ít nhất 0,90; một lỗi có confidence 0,9953885 và variance 0,0000664. Các số này thuộc fixture tổng hợp (Nguồn 131; 133; 134).

**Không được suy ra:** ASCLEPIUS có model ảnh; scanner/site thật đã được kiểm; augmentation đã giải quyết shift; uncertainty đã calibrated; OOD detector đã an toàn; threshold, clinical utility, human review safety hoặc deployment đã được chứng minh.

## Demo bị hoãn, architecture review được mở

Sơn hoãn demo. Không phải vì chúng tôi đã chứng minh fixture thất bại, mà vì câu hỏi vận hành chưa đủ rõ để gọi một màu trên màn hình là hành động. Minh giữ nhiệm vụ hoàn thiện manifest và replay. Linh giữ domain-grouped protocol, uncertainty methods và matched-pair checks. Lan giữ intended use, reference-standard và stop boundary. Tuấn giữ milestone theo mức bằng chứng.

Tối đó, Minh hỏi tôi qua cửa: “Phần tiếp theo mình chọn CNN hay attention?”

“Chưa chọn,” tôi nói. “Nhưng giờ ta biết cách đặt câu hỏi. Nếu architecture mới có receptive field hoặc quan hệ xa khác đi, nó phải được so trên cùng input contract, label contract, split, domain strata, support và handoff protocol. Attention không phải lời giải cho distribution shift.”

Trong lịch review, tôi mở một mục mới: **human-in-the-loop architecture review**. Nó không hứa rằng con người sẽ cứu được mọi dự báo. Nó chỉ buộc ASCLEPIUS thiết kế nơi hệ thống dừng, dữ kiện nào đi cùng output, và ai có quyền quyết định sau đó.

Chúng tôi chưa có clinical demo. Nhưng lần đầu tiên, việc hoãn demo không còn là khoảng trống giữa hai milestone. Nó là một quyết định kiến trúc có thể kiểm chứng.

Trạng thái cuối ngày được ghi rõ: ASCLEPIUS vẫn chưa có approved image model, clinical reference standard, threshold, PACS integration, clinical validation hay deployment. Demo bị hoãn; architecture review cho human-in-the-loop được mở như một câu hỏi thiết kế có điều kiện, không phải tuyên bố hệ thống đã an toàn (Nguồn 131; 135).

## Phòng thí nghiệm nhỏ: một đường tắt trông như năng lực

`labs/l04_cnn_shift` huấn luyện một CNN 354 tham số trên ảnh tổng hợp từ “site A”, nơi vạch quét ở mép ảnh trùng với nhãn. Trên 300 ảnh kiểm tra của site A, accuracy là 0,993 (khoảng tin cậy 95%: 0,976–0,998). Trên 300 ảnh site B, nơi vạch quét không còn đi cùng nhãn, accuracy tụt xuống 0,547 (0,490–0,602), gần mức đoán ngẫu nhiên. Một luật chỉ nhìn vạch quét, không nhìn tổn thương, đạt 0,907 ở site A và 0,487 ở site B: mô hình đã học gần giống luật này.

Augmentation phá vạch quét đưa accuracy về 0,960 ở site A và 0,980 ở site B. Phải nói rõ giới hạn: dải augmentation được chọn khi đã biết kiểu dịch chuyển nào đang xảy ra, nên đây là một phép sửa cho một lỗi đã biết, không phải bằng chứng cho khả năng tổng quát hoá sang những dịch chuyển chưa biết. Dữ liệu tổng hợp, một seed.

## Tài liệu tham khảo

- **[37]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 1): from development to external validation. BMJ. 2024;384:e074819. doi:10.1136/bmj-2023-074819. https://www.bmj.com/content/384/bmj-2023-074819.full.txt (retrieved 2026-12-12), validation and temporal validation sections. Methodological guidance describing internal, temporal and external validation and the different questions they address. Warns against repeatedly trying partitions until a satisfactory estimate appears. Split choice must match the intended target population and use. (nguồn).
- **[55]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 2): how to undertake an external validation study. BMJ. 2024;384:e074820. doi:10.1136/bmj-2023-074820. https://www.bmj.com/content/384/bmj-2023-074820 (retrieved 2026-12-12), summary points and sections on external validation performance estimates and subgroups. Methodological guidance for external validation that recommends assessing overall predictive performance and ideally key subgroups, including calibration estimates with confidence intervals, when relevant to the validation question. The recommendations concern external validation designs and do not establish subgroup fairness or performance for ASCLEPIUS. (nguồn).
- **[125]** Castro DC, Walker I, Glocker B. Causality matters in medical imaging. Nature Communications. 2020;11:3673. doi:10.1038/s41467-020-17478-w. Open article: https://www.nature.com/articles/s41467-020-17478-w; arXiv:1912.08142v1: https://arxiv.org/abs/1912.08142; PDF: https://arxiv.org/pdf/1912.08142 (retrieved 2026-12-13). Verified abstract/Introduction (PDF pp.1–2), §Causality in Medical Imaging (pp.3–4), augmentation (p.6), dataset shift (pp.7–8), Fig.3 and Table2. Supports data mismatch, scanner/acquisition and population shift, the population/annotation/prevalence/manifestation/acquisition taxonomy, and invariance/equivariance limits of augmentation. The examples and causal analysis are methodological; they do not prove an ASCLEPIUS shift or validate a clinical transform policy. Journal metadata was checked against the open article; cited text was retrieved from arXiv v1. (nguồn).
- **[126]** Ovadia Y, Fertig E, Ren J, et al. Can You Trust Your Model's Uncertainty? Evaluating Predictive Uncertainty Under Dataset Shift. NeurIPS 2019. Proceedings: https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html; arXiv:1906.02530v2: https://arxiv.org/abs/1906.02530; PDF: https://arxiv.org/pdf/1906.02530v2 (retrieved 2026-12-13). Verified abstract (p.1), method definitions (pp.4–5), shift results (pp.10–17), §5 (pp.21–22). Supports degradation of accuracy/uncertainty under increasing shift, weak transfer of i.i.d. calibration, and comparisons of temperature scaling, MC Dropout and deep ensembles. Deep ensembles performed best across most metrics in this classification benchmark and M=5 may suffice in that setup. No clinical-image, universal-size or safety guarantee transfers to ASCLEPIUS. (nguồn).
- **[127]** Hendrycks D, Gimpel K. A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks. ICLR 2017. OpenReview: https://openreview.net/forum?id=Hkg4TI9xl; arXiv:1610.02136v3: https://arxiv.org/abs/1610.02136; PDF: https://arxiv.org/pdf/1610.02136v3 (retrieved 2026-12-13). Verified abstract (p.1), Introduction (pp.1–2), §3 (pp.3–4), conclusion (p.11). Supports maximum softmax probability as an OOD/misclassification baseline and the warning that softmax is not direct confidence. Results are from the paper's vision, NLP and speech tasks; it is not a medical safety gate or ASCLEPIUS validation. (nguồn).
- **[128]** Lakshminarayanan B, Pritzel A, Blundell C. Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles. NeurIPS 2017. Proceedings: https://proceedings.neurips.cc/paper/2017/hash/9ef2ed4b7fd2c810847ffa5fa85bce38-Abstract.html; arXiv:1612.01474: https://arxiv.org/abs/1612.01474 (retrieved 2026-12-13). Verified abstract and sections on deep ensembles and experiments. Supports independently trained deep ensembles as a predictive-uncertainty method. Dataset, architecture and metrics are paper-specific; no ensemble size, calibration threshold or clinical policy transfers. (nguồn).
- **[129]** Gal Y, Ghahramani Z. Dropout as a Bayesian Approximation: Representing Model Uncertainty in Deep Learning. ICML 2016. PMLR: https://proceedings.mlr.press/v48/gal16.html; arXiv:1506.02142: https://arxiv.org/abs/1506.02142 (retrieved 2026-12-13). Verified abstract and sections on dropout variational inference/predictive uncertainty. Supports the theoretical motivation for MC Dropout uncertainty. It is an approximation with assumptions and does not prove calibration under scanner/site shift or any abstention policy. (nguồn).
- **[130]** Shorten C, Khoshgoftaar TM. A survey on Image Data Augmentation for Deep Learning. Journal of Big Data. 2019;6:60. doi:10.1186/s40537-019-0197-0. Open article: https://journalofbigdata.springeropen.com/articles/10.1186/s40537-019-0197-0 (retrieved 2026-12-13). Verified abstract and sections on geometric/color/filter/mixing/erasing/generative augmentation and label preservation. Secondary open-access survey supporting augmentation taxonomy and task/label-preservation cautions. It does not show that a selected policy covers a scanner/protocol shift or replace external validation. (nguồn).
- **[131]** Observed output from a deterministic repository-local CPython standard-library run of domain_shift_lab.py. The artifact serializes synthetic fixture inputs, split definitions, ensemble predictions, confidence, ensemble variance, predictive entropy, centroid OOD distance, summaries and limitations. Only the local calculations and serialized bytes are observed. (quan sát cục bộ từ thí nghiệm).
- **[132]** Invented two-feature binary fixture of 240 rows with deterministic seed 14014; site_b applies named intensity, contrast and acquisition transforms. Labels, rows and transforms are educational synthetic inputs, not images, patients, clinical labels, reference standards or trained medical outputs. (mô phỏng).
- **[133]** Observed fixture summary: random split baseline accuracy 0.9305555556 versus shifted-site baseline 0.7777777778; mean OOD distance 1.2907474 versus 1.5353106; mean entropy 0.1800256 versus 0.2426481. Shifted-site augmented accuracy is also 0.7777777778. These are results of this synthetic implementation only. (quan sát cục bộ từ thí nghiệm).
- **[134]** Observed per-case fixture output contains 16 shifted-site baseline errors, including 6 with confidence at least 0.90. Fixture ID 206 is wrong with confidence 0.9953885, ensemble variance 0.0000664, entropy 0.0424257 bits and OOD distance 0.9064. The values do not establish clinical overconfidence or detector validity. (quan sát cục bộ từ thí nghiệm).
- **[135]** Bounded interpretation from E164–E167: the random split overstates this fixture's shifted-site result; the named intensity/contrast augmentation does not improve this shifted-site fixture; and low ensemble variance does not prevent every wrong prediction. The augmentation observation is fixture-specific because acquisition shift was not augmented and there is no independent cohort. (suy luận).
