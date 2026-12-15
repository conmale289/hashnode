---
title: "Chương 07. Đường thẳng học cách nghi ngờ"
datePublished: 2026-12-15T08:39:12.714Z
cuid: cmxog9xmz000002nh7oc6841f
slug: ch-ng-07-ng-th-ng-h-c-c-ch-nghi-ng
tags: artificial-intelligence, machine-learning, healthcare

---

![Ba biểu đồ trên z từ −8 đến 8. Sigmoid đi từ 0 đến 1, điểm ví dụ z=1.1 cho p≈0.750. Đạo hàm sigmoid đạt tối đa 0.25 tại z=0 và gần 0 ở hai đuôi. Với nhãn y=1, gradient của log-loss theo z là p−1 và vẫn lớn khi mô hình tự tin sai, còn gradient của bình phương sai số tiến về 0.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/55b2c13c-0fe2-4654-89ef-42edec6a3b4f.png)

*Hình 7. Sigmoid trên toàn miền z, đạo hàm bão hoà ở hai đuôi, và vì sao log-loss vẫn cho gradient khi mô hình tự tin sai. Bước cập nhật β₀ khớp phép tính tay trong văn bản và phép kiểm gradient của thí nghiệm.*

## Một commit chưa đủ để thành baseline

Đầu tháng Chín năm 2026, Minh gửi cho tôi một đường link commit trước khi bước vào phòng họp. Tiêu đề commit là 'try-logistic-baseline'. Tin nhắn đi kèm ngắn hơn cả tên hàm:

> Có nên bỏ luôn logistic regression không anh? Model cây sẽ hợp với dữ liệu y tế hơn.

Tôi mở diff. Có một hàm sigmoid, một vòng lặp cập nhật tham số, vài dòng tính loss, rồi một cấu hình penalty nằm trong file thử nghiệm. Không có protocol hoàn chỉnh. Không có endpoint đã khóa. Không có manifest row ID, split hay mô tả preprocessing fit trên partition nào.

Minh đến sau, đặt laptop xuống bàn.

“Em biết nó chạy được,” cậu nói. “Nhưng dữ liệu của mình có tương tác, missingness, thời gian. Một đường thẳng thì làm được gì?”

“Câu hỏi đó đúng,” tôi nói. “Nhưng ‘chạy được’ và ‘đáng tin để so sánh’ là hai trạng thái khác nhau. Trước khi hỏi đường thẳng có đủ sức hay không, ta phải biết nó đang được yêu cầu trả lời câu hỏi nào.”

Sau sự cố ở phần trước, nhóm đã buộc mỗi feature đi cùng cutoff, availability rule và lineage. Một validation score đẹp không còn được phép đứng một mình. Linh đang khóa evaluation protocol; Huy kiểm tra snapshot builder; Lan vẫn chưa chấp nhận một xác suất không gắn với intended use, population, thời điểm hành động và hậu quả workflow. Vì thế commit của Minh không phải bằng chứng về ASCLEPIUS. Nó là lời mời đặt một câu hỏi hẹp hơn: một baseline tuyến tính có thể giúp ta nhìn dữ liệu và các giả định của mình đến đâu?

Tôi viết lên bảng bốn ký hiệu:

$$x \longrightarrow z \longrightarrow \sigma(z) \longrightarrow p.$$

“Đây là toàn bộ con đường,” tôi nói. “Nhưng mỗi mũi tên là một chỗ có thể hiểu sai.”

### Thông báo về thế giới truyện và bằng chứng

ASCLEPIUS, Sơn, Minh, Linh, Huy, Lan và các cuộc trao đổi trong phần này là hư cấu giáo dục. Ví dụ số học được gọi rõ là synthetic. Chương không báo cáo hiệu năng trên cohort ASCLEPIUS, không chọn endpoint lâm sàng và không biến một mô hình xác suất thành khuyến nghị chăm sóc.

## Từ điểm số đến xác suất

Giả sử mỗi hàng dữ liệu có vector đặc trưng $x_i=(x_{i1},\ldots,x_{ip})$ và nhãn nhị phân $y_i\in\{0,1\}$. Logistic regression bắt đầu bằng linear predictor:

$$z_i=\beta_0+x_i^\top\beta
      =\beta_0+\sum_{j=1}^{p}\beta_jx_{ij}.$$

$z_i$ có thể nhận mọi giá trị thực. Nó là score trên thang log-odds, chưa phải xác suất. Nếu ta dùng thẳng $z_i$ làm xác suất, một hàng có thể nhận giá trị âm hoặc lớn hơn một. Hàm sigmoid sửa miền giá trị đó:

$$p_i=\sigma(z_i)=\frac{1}{1+e^{-z_i}}.$$

Với mọi $z_i$ hữu hạn, $0<p_i<1$. Khi $z_i=0$, $p_i=0{,}5$. Khi $z_i$ tăng, xác suất tăng nhưng tiến dần tới 1; khi $z_i$ giảm, nó tiến tới 0. Đây là ánh xạ thuận tiện cho outcome Bernoulli, chứ không phải lời bảo đảm rằng xác suất thật trong bệnh viện có quan hệ tuyến tính với feature.

Lấy odds của xác suất, rồi lấy log:

$$\operatorname{logit}(p_i)=\log\frac{p_i}{1-p_i}=z_i
   =\beta_0+x_i^\top\beta.$$

Do đó đặc tả cơ bản nói rằng log-odds thay đổi cộng tính theo các feature. Nó không nói rằng nguy cơ tuyệt đối thay đổi một lượng cố định. Nó cũng không tự đưa tương tác, ngưỡng, phi tuyến, missingness hay quan hệ nhân quả vào mô hình. (Nguồn 59; 60)

Minh khoanh chữ “tuyến tính”. “Vậy đây là giả định lớn nhất?”

“Một trong những giả định lớn nhất,” tôi đáp. “Nhưng chưa phải giả định duy nhất. Ta còn phải hỏi nhãn có nghĩa gì, feature có sẵn đúng lúc không, dữ liệu có bị trộn giữa các partition không, và xác suất này sẽ được dùng để làm gì.”

Đó là lý do baseline đơn giản vẫn đáng giữ: nó làm cho đặc tả hiện ra. Nếu một mô hình phức tạp tốt hơn, ta cần biết nó thêm tương tác hoặc phi tuyến nào, hay chỉ đang tận dụng một khác biệt trong pipeline.

## Vì sao log-loss phạt một dự đoán tự tin nhưng sai

Với một hàng, nếu $y_i=1$ thì khả năng Bernoulli của quan sát là $p_i$; nếu $y_i=0$ thì là $1-p_i$. Gộp hai trường hợp:

$$L_i(\beta)=-\left[y_i\log p_i+(1-y_i)\log(1-p_i)\right].$$

Loss trung bình trên $N$ hàng là

$$L(\beta)=\frac{1}{N}\sum_{i=1}^{N}L_i(\beta).$$

Biểu thức trong ngoặc vuông là log-likelihood Bernoulli của mẫu; tối thiểu hóa negative log-likelihood tương đương với cực đại hóa likelihood. Đó là nguồn gốc của binary cross-entropy trong logistic regression, không phải một con số được chọn tùy tiện vì phổ biến. (Nguồn 59)

Logarithm làm lộ một bất đối xứng quan trọng. Nếu nhãn là 1 mà mô hình cho $p$ rất gần 1, phạt nhỏ. Nếu mô hình cho $p$ gần 0, phạt tăng mạnh. Một dự đoán tự tin nhưng sai vì thế đắt hơn một dự đoán dè dặt. “Đắt” ở đây là trên hàm mục tiêu toán học; nó chưa phải chi phí lâm sàng của một false negative hay false positive. Muốn nói về hành động, nhóm vẫn cần threshold, utility, workload và intended use.

### Dẫn xuất gradient

Đặt $\eta_i=z_i$ và $p_i=\sigma(\eta_i)$. Đạo hàm sigmoid thỏa

$$\frac{d\sigma(\eta)}{d\eta}=\sigma(\eta)(1-\sigma(\eta)).$$

Với một hàng, quy tắc dây chuyền cho kết quả gọn:

$$\frac{\partial L_i}{\partial \eta_i}=p_i-y_i.$$

Vì $\eta_i=\beta_0+\sum_j\beta_jx_{ij}$, vector gradient của một hàng, nếu thêm một cột 1 cho intercept, là

$$\nabla L_i=(p_i-y_i)\begin{bmatrix}1\\x_i\end{bmatrix}.$$

Gradient của loss trung bình là trung bình các vector này:

$$\nabla L=\frac{1}{N}\sum_{i=1}^{N}(p_i-y_i)\begin{bmatrix}1\\x_i\end{bmatrix}.$$

Đây là công thức Linh yêu cầu phải kiểm tra trước khi bàn metric. Nó tách ba lỗi thường bị trộn vào nhau: sai công thức loss, sai gradient và optimizer không tìm được nghiệm tốt. Một trace loss tăng có thể bắt nguồn từ dấu gradient bị đảo; cũng có thể do learning rate quá lớn, feature có thang đo xấu, penalty quá mạnh hoặc dữ liệu đi qua pipeline sai. Không thể gọi tất cả là “model quá đơn giản”. (Nguồn 59; 34)

### Batch, stochastic và mini-batch

Batch gradient descent dùng toàn bộ training partition để tính gradient ở mỗi bước:

$$\beta^{(t+1)}=\beta^{(t)}-\eta\nabla L(\beta^{(t)}),$$

trong đó $\eta$ là learning rate. Stochastic gradient descent dùng một hàng; mini-batch dùng một nhóm hàng. Batch cho trace ổn định hơn nhưng mỗi bước đắt hơn. Stochastic và mini-batch có thể rẻ hơn theo bước, song trace nhiễu và phụ thuộc thứ tự, seed, batch construction. “Hội tụ” phải được định nghĩa bằng tiêu chí đã khai báo: thay đổi loss, norm gradient, thay đổi tham số, số bước hoặc tolerance. Loss giảm ở một fixture không chứng minh mô hình phù hợp với cohort.

Trong một implementation tối thiểu, Linh đề nghị dùng fixture synthetic cố định, so gradient giải tích với finite difference trung tâm:

$$\widehat{g}_k=\frac{L(\beta+\epsilon e_k)-L(\beta-\epsilon e_k)}{2\epsilon}.$$

Ở đây $e_k$ là vector chỉ có phần tử thứ $k$ bằng một và $\epsilon$ là nhiễu nhỏ. Đây là phép kiểm implementation tại một input cố định. Hồ sơ thí nghiệm phần 7 ghi rõ fixture có sáu hàng, hai feature, nhãn và tham số được viết trong script; nó không chứa dữ liệu bệnh nhân hay cohort ASCLEPIUS, và trạng thái pass của fixture không phải performance, calibration, utility, safety hay causal evidence.

Tôi nhắc Minh rằng một gradient check tốt chỉ nói “hai cách tính ở điểm này nhất quán trong tolerance đã khai báo”. Nó không nói preprocessing đúng, split đúng, optimizer đã chạy đủ, hay endpoint hợp lệ. Một bài test nhỏ có giá trị vì nó loại được một giả thuyết nhỏ, không phải vì nó chứng minh toàn bộ hệ thống.

## Regularization: ổn định lời giải, không cứu được câu hỏi sai

Khi số feature tăng hoặc các feature tương quan, nhiều vector hệ số có thể tạo dự báo tương tự trên dữ liệu quan sát. Regularization đưa thêm chi phí vào objective. Với L2, một quy ước thường dùng là:

$$L_{\lambda}(\beta_0,\beta)=L(\beta_0,\beta)+\lambda\sum_{j=1}^{p}\beta_j^2,$$

trong đó intercept thường không bị phạt theo quy ước này. Với L1:

$$L_{\lambda}(\beta_0,\beta)=L(\beta_0,\beta)+\lambda\sum_{j=1}^{p}|\beta_j|.$$

L2 có xu hướng co hệ số; L1 có thể tạo hệ số bằng 0 và nghiệm thưa. Elastic net kết hợp hai penalty bằng tham số trộn. Các thuật toán regularized logistic regression như coordinate descent tối ưu một negative log-likelihood có penalty; tài liệu phương pháp cũng mô tả bước xấp xỉ bậc hai/Newton và giả định predictor đã standardize trong thiết lập của họ. (Nguồn 59; 61)

Nhưng penalty không phải thuốc giải cho mọi vấn đề. Nó không sửa target leakage, nhãn thiên lệch, split sai, feature không có ở thời điểm hành động, population không đại diện hay intended use chưa định nghĩa. Nó chỉ thay đổi bài toán ước lượng. Nếu $\lambda$ được chọn bằng cách nhìn test set, test set không còn là đánh giá độc lập. Nếu scaling được fit trên toàn bộ dữ liệu trước split, trung bình và độ lệch chuẩn của test đã đi vào training pipeline; đó là một dạng thông tin rò rỉ. (Nguồn 34; 37; 40)

Vì vậy preprocessing phải được xem như một phần của model pipeline. Với training partition, ta fit scaler để có $\mu_j$ và $s_j$, rồi biến đổi:

$$x'_{ij}=\frac{x_{ij}-\mu_j}{s_j}.$$

Validation và test chỉ được transform bằng $\mu_j,s_j$ đã học từ training. Khi so sánh hai model, snapshot, split, label và fit scope phải giữ nguyên. Chúng ta có thể đổi estimator; không được đổi câu hỏi bằng cách âm thầm đổi dữ liệu.

## Đọc hệ số mà không biến chúng thành nguyên nhân

Nếu một feature tăng một đơn vị và các feature khác giữ nguyên theo đặc tả, log-odds tăng $\beta_j$. Odds được nhân bởi

$$\exp(\beta_j).$$

Đó là odds ratio có điều kiện. Nếu feature đã standardize, “một đơn vị” có thể là một độ lệch chuẩn theo quy ước scaler, không phải một đơn vị vật lý của xét nghiệm hay một năm tuổi. Nếu feature là biến phân loại, hệ số thường được đọc so với nhóm tham chiếu. (Nguồn 58)

Odds không phải probability. Với odds $o=p/(1-p)$, ta có $p=o/(1+o)$. Cùng một odds ratio có thể biến thành chênh lệch xác suất tuyệt đối khác nhau tùy xác suất nền. Hơn nữa, hệ số chịu ảnh hưởng của coding, scaling, tương quan giữa predictors, regularization và uncertainty. Một hệ số lớn không tự động là feature “quan trọng nhất”, càng không phải tác động nhân quả. (Nguồn 58; 59)

Sơn trong tôi muốn viết một bảng xếp hạng hệ số lên slide. Linh ngăn lại.

“Nếu hai feature cùng mang một tín hiệu,” cô nói, “hệ số có thể chia nhau tín hiệu. Đổi thang đo cũng đổi độ lớn hệ số. Đừng đưa bảng đó cho Lan như danh sách nguyên nhân.”

Lan gật đầu. “Và đừng gọi $p=0{,}8$ là nên gọi điện. Chưa có outcome, horizon, action policy hay ngưỡng đã thống nhất.”

Tôi xóa chữ “importance” trên bảng, thay bằng “association under specification”. Một bảng hệ số có thể giúp điều tra cấu trúc dữ liệu và phát hiện dấu hiệu bất thường. Nó không cấp quyền cho một workflow lâm sàng.

## Một ví dụ số nhỏ, không phải dữ liệu bệnh nhân

Xét một ví dụ synthetic chỉ để kiểm tra phép biến đổi. Giả sử một mô hình có intercept $\beta_0=-2$ và một feature với hệ số $\beta_1=\log 2$. Với một hàng có $x=1$:

$$z=-2+\log 2\approx-1{,}3069,$$

$$p=\frac{1}{1+e^{1{,}3069}}\approx0{,}212.$$

Nếu giữ mọi thứ khác cố định và tăng feature thêm một đơn vị, odds được nhân 2; xác suất mới không phải $0{,}212+2$. Odds ban đầu là khoảng $0{,}269$ và xác suất tương ứng với odds gấp đôi là

$$p'\approx\frac{2\times0{,}269}{1+2\times0{,}269}\approx0{,}350.$$

Ví dụ này chỉ minh họa odds ratio của đặc tả synthetic. Nó không mô tả biến lâm sàng, không ước lượng ASCLEPIUS và không cho phép suy luận causal. Với nhiều feature, “giữ mọi thứ khác cố định” là điều kiện của mô hình; trong dữ liệu thực, các feature có thể liên hệ và vùng giá trị đó có thể không có support.

## Baseline tái lập cần có gì

Khi quay lại phòng họp, Tuấn hỏi một câu thực tế: “Deliverable tuần này là một metric hay một quy trình?”

“Quy trình,” Linh nói trước tôi. Cô mở một trang trống và lập checklist:

1. intended use, target population, index time, horizon, endpoint và reference standard;
2. cohort manifest, label rule, patient/time/site split và lý do split khớp câu hỏi tổng quát hóa;
3. feature contract, snapshot hợp lệ, availability rule, lineage và row IDs;
4. preprocessing, fit scope, missing-value policy, scaling và coding;
5. loss, optimizer, learning rate, penalty, intercept convention, lambda và tiêu chí dừng;
6. seed, phiên bản phần mềm, source hash, loss trace, gradient check và cấu hình chạy;
7. metric theo protocol, confusion counts, calibration và uncertainty khi câu hỏi yêu cầu;
8. model card ghi rõ phạm vi fixture, cohort, giới hạn diễn giải và những điều chưa được kiểm tra.

Một baseline có thể được tái dựng không phải vì nó dùng ít dòng code. Nó được tái dựng vì người khác biết dữ liệu nào đi vào, biến đổi nào được fit ở đâu, mục tiêu nào được tối ưu, tham số nào được chọn và kết luận nào bị cấm. (Nguồn 30; 31; 37; 42)

Những câu hỏi lớn vẫn còn nguyên. ASCLEPIUS chưa có intended use được chốt trong hồ sơ này. Chưa có endpoint lâm sàng, target population, horizon hay action policy để diễn giải một xác suất. Chưa có kết quả cohort để nói logistic regression hoạt động tốt hay kém. Một metric yếu trong tương lai cũng chưa cho biết ngay lỗi nằm ở mô hình, scaling, regularization, label, split, feature contract hay dữ liệu.

Minh nhìn lại commit của mình.

“Vậy em không bỏ logistic. Em viết lại nó thành baseline có manifest, loss trace và gradient check. Nhưng em chưa chạy trên snapshot thật cho đến khi protocol khóa.”

“Đúng,” tôi nói. “Và khi model cây xuất hiện, nó phải dùng cùng snapshot, cùng split và cùng evaluation protocol. Nếu nó thắng, ta cần biết nó thắng bằng cấu trúc nào và trả thêm chi phí gì.”

Huy thêm một điều kiện: feature matrix phải truy nguyên được về contract, không chỉ có một file CSV cuối cùng. Lan yêu cầu trên màn hình phải phân biệt score, probability và action. Tuấn đổi tên deliverable trong kế hoạch từ “model comparison” thành “reproducible baseline protocol”.

Cuối buổi, đường thẳng chưa được tuyên bố là đủ tốt. Nó cũng chưa bị loại vì quá đơn giản. Nó đã làm việc quan trọng hơn: buộc nhóm viết ra những gì mình đang giả định trước khi dùng một con số để thuyết phục người khác.

Tôi đóng bảng trắng ở mũi tên cuối cùng. $p$ vẫn chỉ là output của một đặc tả. Phần tiếp theo sẽ đưa một model cây vào cùng cuộc kiểm tra, nơi năng lực biểu diễn tăng lên nhưng câu hỏi về leakage, split, calibration và diễn giải không tự biến mất.

## Ví dụ làm việc và bảng đối chiếu

Một bước gradient có thể kiểm bằng tay. Với hệ số mẫu số học `β0 = 0.2`, `β1 = 0.9` và một quan sát có `x = 1`, ta có `z = 0.2 + 0.9 × 1 = 1.1` và `p = σ(1.1) ≈ 0.750`. Nếu nhãn là `y = 1` thì đạo hàm `∂L/∂β0 = p − y ≈ −0.250`; với tốc độ học `η = 0.1`, hệ số chặn tăng thêm khoảng `0.025`. Phép kiểm trong thí nghiệm của chương so gradient giải tích với sai phân hữu hạn và cho sai số tuyệt đối tối đa dưới `2 × 10⁻¹⁰` — đây là kiểm tra tính nhất quán của đạo hàm trên fixture tổng hợp, không phải bằng chứng dự báo trên bệnh nhân.

| Việc cần phân biệt | Hệ số/điểm số nói gì | Điều chưa được suy ra |
|---|---|---|
| `p` cao | Model gán xác suất cao cho quan sát này | Không phải nguyên nhân lâm sàng |
| Gradient nhỏ | Hàm mục tiêu trên dữ liệu huấn luyện đang gần phẳng theo mọi hướng đã đo; đây là một tiêu chí dừng, chưa phải bằng chứng ở gần nghiệm | Không suy ra tham số gần cực tiểu, không suy ra mô hình đúng với dân số mới |
| Log-loss thấp | Dự đoán tự tin đúng được thưởng | Không loại bỏ nhu cầu hiệu chỉnh và đánh giá theo nhóm |

## Gradient nhỏ nói được gì về cực tiểu

Có một cách đọc quá tay: "gradient đã nhỏ, vậy tham số đã gần cực tiểu". Câu đó đúng trong một số hoàn cảnh và sai trong nhiều hoàn cảnh khác, nên cần tách từng điều kiện.

Gọi `L(θ)` là hàm mục tiêu khả vi. Tại một cực tiểu cục bộ `θ*` phải có `∇L(θ*) = 0` — đây là điều kiện **cần** bậc một. Chiều ngược lại không đúng: `∇L = 0` chỉ cho biết `θ` là điểm dừng, và điểm dừng có thể là cực tiểu, cực đại hoặc điểm yên. Hàm `L(x, y) = x² − y²` có gradient bằng 0 tại gốc, nhưng gốc là điểm yên. Điều kiện bậc hai tách các trường hợp: cực tiểu cục bộ đòi hỏi ma trận Hessian `H = ∇²L(θ*)` nửa xác định dương; `H` xác định dương cùng `∇L = 0` thì **đủ** cho một cực tiểu cục bộ chặt.

Còn một bước yếu hơn nữa: `‖∇L‖` *nhỏ*, chứ không bằng 0, nói gì về khoảng cách tới nghiệm? Nếu `L` là `μ`-lồi mạnh thì `‖θ − θ*‖ ≤ ‖∇L(θ)‖ / μ`. Cận này chỉ hữu ích khi `μ` không quá nhỏ. Khi Hessian có trị riêng gần 0 — đa cộng tuyến, vùng phẳng, hay mạng không lồi — gradient rất nhỏ vẫn tương thích với một khoảng cách rất lớn tới nghiệm.

Với hồi quy logistic, bức tranh sạch hơn nhưng vẫn có bẫy. Hessian của log-loss trung bình là `H = (1/n) XᵀWX` với `W = diag(pᵢ(1 − pᵢ))`, luôn nửa xác định dương, nên `L` lồi và mọi điểm dừng là cực tiểu toàn cục. Ba điều cần nhớ:

1. Nếu dữ liệu tách tuyến tính hoàn toàn, không có cực tiểu hữu hạn: gradient tiến về 0 trong khi `‖β‖` tiến ra vô cùng. Ví dụ hai quan sát `(x = −1, y = 0)` và `(x = 1, y = 1)` cho `L(β) = ln(1 + e^{−β})`, `L′(β) = −1/(1 + e^{β})`. Tại `β = 10`, `|L′| ≈ 4.5 × 10⁻⁵` — rất nhỏ — nhưng không tồn tại `β` hữu hạn nào làm gradient bằng 0.
2. Nếu các cột của `X` phụ thuộc tuyến tính, `H` suy biến: nếu cực tiểu tồn tại (với dữ liệu tách được hoàn toàn thì không tồn tại, xem ví dụ trên) thì nó không duy nhất, nên "gần cực tiểu" không xác định một tham số cụ thể.
3. Thêm điều chuẩn L2 với hệ số `λ > 0` làm `L` lồi mạnh với `μ ≥ λ` (khi hệ số chặn cũng bị phạt; nếu để hệ số chặn tự do thì tính lồi mạnh chỉ theo các hệ số còn lại), và cận khoảng cách ở trên áp dụng được.

Vì vậy tiêu chí dừng nên gồm nhiều tín hiệu: chuẩn gradient, mức giảm loss giữa các vòng, độ ổn định của hệ số qua các seed, và với dữ liệu hiếm sự kiện, kiểm tra có tách hoàn toàn hay không. Phép kiểm tra số cho các khẳng định trên nằm trong lab hồi quy logistic của sách (`labs/l01_logistic_optimality`); chúng là kiểm tra toán học trên dữ liệu tổng hợp, không phải bằng chứng về dự báo lâm sàng.

## Tài liệu tham khảo

- **[30]** Moons KGM, Wolff RF, Riley RD, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. doi:10.1136/bmj-2024-082505. https://www.bmj.com/content/388/bmj-2024-082505 (retrieved 2026-12-12), Abstract, Step 1: Specify the intended purpose, and applicability discussion. Updated tool for assessing model development quality and evaluation risk of bias/applicability. Defines participant/data source, predictor, outcome and analysis domains and recommends intended-purpose framing with PICOTS. It is an appraisal tool and does not certify clinical utility or safety. (nguồn).
- **[31]** Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. doi:10.1136/bmj-2023-078378. https://www.bmj.com/content/385/bmj-2023-078378 (retrieved 2026-12-12), Abstract and scope. Reporting guideline for clinical prediction model studies using regression or machine learning. Reporting completeness does not itself demonstrate efficacy, clinical utility or safety. (nguồn).
- **[34]** Sherman E, Gurm H, Balis U, Owens S, Wiens J. Leveraging Clinical Time-Series Data for Prediction: A Cautionary Tale. arXiv:1811.12520. 2018. https://arxiv.org/abs/1811.12520 (retrieved 2026-12-12), §§1, 3.1–3.2, 4.1, 5. Preprint study using MIMIC-III mortality and hypokalemia tasks. Defines prediction time and horizon and demonstrates that outcome-dependent indexing can yield unrealistically optimistic evaluation in its specific tasks. Results are dataset- and protocol-specific and do not generalize as ASCLEPIUS benchmarks. (nguồn).
- **[37]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 1): from development to external validation. BMJ. 2024;384:e074819. doi:10.1136/bmj-2023-074819. https://www.bmj.com/content/384/bmj-2023-074819.full.txt (retrieved 2026-12-12), validation and temporal validation sections. Methodological guidance describing internal, temporal and external validation and the different questions they address. Warns against repeatedly trying partitions until a satisfactory estimate appears. Split choice must match the intended target population and use. (nguồn).
- **[40]** Rouzrokh P, Khosravi B, Faghani S, et al. Mitigating Bias in Radiology Machine Learning: 1. Data Handling. Radiol Artif Intell. 2022;4(5):e210290. doi:10.1148/ryai.210290. https://pmc.ncbi.nlm.nih.gov/articles/PMC9533091/ (retrieved 2026-12-12), § Step 3: Data Splitting, Leakage between Datasets. Radiology-focused methodological review explaining that repeated images or studies from the same patient across training and test splits can cause leakage and recommending patient-level separation. The article notes that principles may apply to other data types while the appropriate grouping depends on data structure and evaluation target. (nguồn).
- **[42]** Moons KGM, Wolff RF, Riley RD, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. doi:10.1136/bmj-2024-082505. https://www.bmj.com/content/388/bmj-2024-082505 (retrieved 2026-12-12), analysis domain/calibration and intended-purpose sections. Appraisal tool addressing prediction-model development/evaluation and calibration as an analysis-domain concern. It does not certify a particular model's calibration, usefulness, or safety. (nguồn).
- **[58]** Sperandei S. Understanding logistic regression analysis. Biochem Med. 2014;24(1). PMID 24627710; PMC3936971, https://pmc.ncbi.nlm.nih.gov/articles/PMC3936971/ (retrieved 2026-12-12), results section with worked examples. Tutorial on logistic regression and odds ratios. Verified: exp(beta) is the odds ratio for a one-unit increase, others fixed; worked example gives exp(0.454)=1.58 and exp(1.333)=3.79 relative to the reference category. Do not generalise the example numbers beyond that dataset. (nguồn).
- **[59]** Friedman J, Hastie T, Tibshirani R. Regularization Paths for Generalized Linear Models via Coordinate Descent. J Stat Softw. 2010;33(1). doi:10.18637/jss.v033.i01; PDF https://hastie.su.domains/Papers/glmnet.pdf (retrieved 2026-12-12), sections on elastic net, two-class logistic regression (eqs. 11-14) and the Newton/quadratic-approximation algorithm. Verified in text: two-class logistic model in logit form (eq. 11); penalised binomial log-likelihood with penalty lambda*P_alpha (eq. 13); Newton step as iteratively reweighted least squares solved by coordinate descent; log-likelihood concave in the parameters; predictors assumed standardised. Convergence guarantees for the chapter's own derivations are not claimed here. (nguồn).
- **[60]** Hastie T, Tibshirani R, Friedman J. The Elements of Statistical Learning, 2nd ed. Springer; 2009. Official page https://hastie.su.domains/ElemStatLearn/. Sections 4.4, 4.4.1 (fitting logistic regression), 4.4.4 (L1-regularised logistic regression), verified from the PDF bookmark structure only. Standard textbook treatment of logistic regression fitting and regularisation. Only section titles were verified; formulas have not been checked line by line, so cite section numbers and not equations until read directly. (nguồn).
- **[61]** Harrell FE Jr. rms: Regression Modeling Strategies, R package manual. CRAN, https://cran.r-project.org/web/packages/rms/rms.pdf (retrieved 2026-12-12), package description. Package description states that rms implements penalised maximum likelihood estimation for logistic and ordinary linear models and is written for binary and ordinal regression. Supports the statement that penalised logistic fitting is standard practice in clinical prediction modelling. Does not provide the derivations. (nguồn).
