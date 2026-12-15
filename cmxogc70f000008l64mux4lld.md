---
title: "Chương 27. Thông điệp đi qua đồ thị"
datePublished: 2026-12-15T08:40:58.186Z
cuid: cmxogc70f000008l64mux4lld
slug: ch-ng-27-th-ng-i-p-i-qua-th
tags: artificial-intelligence, machine-learning, healthcare

---

Sáng hôm đó, Linh gửi vào kênh nhóm hai ảnh chụp màn hình trước khi tôi kịp mở máy.

> Cùng một evidence neighborhood. Một assertion được nối bằng `supports`, assertion kia bằng `contradicts`. Nếu cho message passing chạy, node nào sẽ nhận thông điệp nào?

Tôi nhìn hai đường nối xanh đỏ trên màn hình. Chúng đi vào cùng một cụm: một assertion, một đoạn nguồn, một snapshot context và một review record còn thiếu chữ ký. Cảnh tượng ấy nối tiếp buổi review phần 26, khi chúng tôi nhận ra graph có thể làm lineage dễ lần theo, nhưng một đường đi đẹp không làm cho mệnh đề ở cuối đường đi đúng hơn.

“Đừng bắt đầu bằng mô hình,” tôi nói khi Minh bước vào phòng. “Bắt đầu bằng việc nó được phép truyền cái gì.”

Minh đặt cốc cà phê xuống. “Nhưng nếu không cho nó truyền, làm sao biết graph có tín hiệu?”

“Biết tín hiệu nào,” Lan hỏi từ cuối bàn. “Tín hiệu tìm được evidence, hay tín hiệu tự biến một edge chưa adjudicate thành nghĩa lâm sàng?”

Không ai có kết quả để trả lời. SUMMARY-17 vẫn disputed và unresolved. I001 vẫn chưa có first divergence. Chúng tôi chỉ có contract, nguồn phương pháp và một danh sách kiểm tra chưa chạy.


![Một đồ thị 4 nút với đặc trưng 1, 2, 3, 4: lớp GCN với chuẩn hoá đối xứng cho nút v2 giá trị 1.515, khớp dạng ma trận (sai khác 2e-16). Đồ thị có phân biệt loại cạnh đạt 0.983 so với 0.939 khi gộp cạnh. Accuracy là 0.99 ở 2 lớp và 0.57 ở 8 lớp; năng lượng Dirichlet giảm từ 0.22 xuống 0.04.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/09ac501b-5373-4191-affd-5d919ddf760a.png)

*Hình 27. Một lớp GCN tính bằng tay khớp dạng ma trận; nhiều lớp làm biểu diễn các nút trộn vào nhau (oversmoothing) và accuracy sập; phân biệt loại cạnh giúp khi có cạnh nhiễu. Dữ liệu đồ thị tổng hợp, một seed.*

## Node, edge và thông điệp

Một graph ở đây không phải là “tri thức” tự nhiên đã nằm sẵn trong dữ liệu. Nó là một cách đóng gói các thực thể và quan hệ mà nhóm đã quyết định giữ lại: assertion, evidence span, context snapshot, artifact, activity và review. `supports`, `contradicts`, `derived-from`, `same-concept` và `before` là những quan hệ khác nhau. Nếu tất cả bị ép thành một ma trận kề không hướng, mô hình chỉ còn biết hai node có nối với nhau hay không; nó không còn biết vì sao chúng nối.

Message passing là khung tính toán cho phép một node nhận biểu diễn từ các node láng giềng. Với node $v$ ở lớp $l$, biểu diễn của nó là $h_v^{(l)}$, hàng xóm là $N(v)$ và loại cạnh từ $u$ đến $v$ là $r_{uv}$, ta có thể viết một lớp relation-aware đơn giản:

$$m_v^{(l)}=\bigoplus_{u\in N(v)} W_{r_{uv}}h_u^{(l)}, \qquad h_v^{(l+1)}=\sigma\left(W_0h_v^{(l)}+m_v^{(l)}\right).$$

$W_{r_{uv}}$ là phép biến đổi dành cho loại quan hệ, $\bigoplus$ là phép tổng hợp như `sum`, `mean` hoặc `max`, $W_0$ giữ phần tự thân của node, còn $\sigma$ là hàm kích hoạt. Sau một lớp, node thấy thông tin trong một hop; sau hai lớp, nó có thể nhận thông tin qua hai hop, miễn là các cạnh và thời điểm của chúng được phép đi qua. Đây là cơ chế lan truyền biểu diễn, không phải cơ chế xác thực edge (Nguồn 280).

Linh vẽ một assertion ở giữa bảng. Bên trái là evidence span, bên phải là một assertion mâu thuẫn, phía trên là activity tạo artifact.

“Nếu dùng một ma trận chung,” cô nói, “support và contradict cùng bị cộng vào. Mô hình có thể học một shortcut từ ID hoặc vị trí, thay vì học semantics.”

Đó là lý do phép `sum` không phải chi tiết vô hại. `sum` giữ quy mô theo số láng giềng; `mean` giảm ảnh hưởng của bậc node; `max` chỉ giữ tín hiệu mạnh nhất trên từng chiều. Không có phép nào tự biết một edge là đáng tin, còn thiếu lineage hay đã bị review giữ lại. Các paper về Message Passing Neural Networks và GCN mô tả cơ chế biểu diễn, không cung cấp bằng chứng cho dữ liệu hoặc hiệu năng ASCLEPIUS (Nguồn 280; 287).

## GCN và normalization

Minh muốn viết một baseline dễ kiểm. Tôi đồng ý, với điều kiện baseline được gọi đúng tên và đứng sau contract.

GCN phổ biến có thể viết:

$$H^{(l+1)}=\sigma\left(\hat D^{-1/2}\hat A\hat D^{-1/2}H^{(l)}W^{(l)}\right).$$

Ở đây $H^{(l)}\in\mathbb{R}^{n\times d_l}$ chứa biểu diễn của $n$ node, $W^{(l)}\in\mathbb{R}^{d_l\times d_{l+1}}$ là trọng số học được. $A$ là ma trận kề; $\hat A=A+I$ thêm self-loop để mỗi node giữ thông tin của chính nó. $\hat D$ là ma trận đường chéo với $\hat D_{vv}=\sum_u\hat A_{vu}$. Hai thừa số $\hat D^{-1/2}$ chuẩn hóa ở hai đầu, giúp giảm việc node bậc cao áp đảo tổng hợp. Công thức này giải thích cách GCN trộn context; nó không nói edge là đúng, causal, được phép dùng tại prediction time hay đã qua review (Nguồn 281).

Một ví dụ nhỏ làm rõ rủi ro. Giả sử assertion $a$ có hai hàng xóm: evidence $e$ và assertion $b$. Nếu $e$ nối bằng `supports`, còn $b$ nối bằng `contradicts`, adjacency nhị phân vẫn chỉ thấy hai số một. GCN không được cung cấp hướng dẫn nào để bảo toàn sự đối lập nếu ta đã xóa relation type trước khi tạo $A$. Thêm layer có thể đưa context rộng hơn vào $a$, đồng thời đưa cả lỗi rộng hơn vào $a$.

Chúng tôi ghi phép kiểm round-trip vào protocol: serialize rồi deserialize node, edge, hướng, timestamp, availability time và trạng thái `unresolved`; sau đó kiểm xem graph có giữ nguyên không. Đây là kiểm contract đề xuất, `proposed/not-run`, không phải kết quả quan sát. Cũng đề xuất xóa từng nhóm cạnh để xem candidate retrieval thay đổi ở đâu, nhưng không được gọi thay đổi đó là quan hệ nhân quả.

## Attention không phải lời giải thích

Linh chuyển sang GAT vì Minh muốn biết edge nào “quan trọng”. Với hàng xóm $u$ của $v$, một dạng attention có thể viết:

$$\alpha_{vu}=\operatorname{softmax}_{u\in N(v)}\left(a(h_v,h_u,r_{vu})\right), \qquad m_v=\sum_{u\in N(v)}\alpha_{vu}W_{r_{vu}}h_u.$$

$a(\cdot)$ tạo một điểm trước khi softmax; các điểm trong cùng neighborhood trở thành trọng số $\alpha$. Multi-head attention có thể tạo nhiều phép nhìn và rồi nối hoặc lấy trung bình các đầu. Trực giác rất hấp dẫn: thay vì cho mọi láng giềng tiếng nói ngang nhau, mô hình học cách tập trung.

Nhưng trọng số attention là thành phần của phép tính. Nó không phải phán quyết của clinician, không chứng minh quan hệ nguyên nhân và không tự chứng minh edge là fact (Nguồn 282). Một edge có trọng số cao có thể phản ánh ID, tần suất template hoặc shortcut. Vì vậy nếu sau này có attention artifact, nó phải đi cùng version mô hình, graph snapshot, split và input lineage. Chúng tôi đề xuất đổi permutation của relation, chèn một láng giềng không liên quan và bỏ một supporting edge để kiểm độ nhạy. Tất cả đều `proposed/not-run`.

## Link prediction và ý nghĩa của phủ định

“Cho tôi một nhiệm vụ hẹp,” Minh nói. “Mask một edge và xem mô hình có tìm lại được không.”

Đó là link prediction, nhưng câu hỏi chỉ có nghĩa sau khi khóa bốn thứ: loại edge, candidate universe, thời điểm quan sát và cách tạo negative. Nếu edge `supports` bị mask, target là một relation cụ thể giữa hai node trong snapshot cho phép nhìn thấy. Một non-edge chỉ nói rằng edge ấy không hiện diện trong snapshot hoặc candidate set. Nó không nói `contradicts`, không nói bệnh nhân không dùng thuốc, và không nói điều đó chưa bao giờ xảy ra (Nguồn 283; 287).

Với graph thuốc, `patient–takes–drug` và `patient–has-no-drug` là hai semantics khác nhau. Negative sampling ngẫu nhiên từ các cặp không có cạnh có thể tạo ra “negative” giả: dữ liệu có thể thiếu, quyền truy cập có thể hạn chế, event có thể xảy ra sau cutoff, hoặc lineage có thể bị mất. Vì vậy protocol phải tách observed edge, unobserved edge, candidate link và explicit negative. Assertion unresolved không được dùng ngầm làm negative.

Một phép đo link prediction, dù là AUC hay average precision, chỉ trả lời câu hỏi đã định nghĩa bởi task, split và sampling. Nó không phải factuality, clinical utility hay quyền tạo claim (Nguồn 283; 285; 286). Nếu một mô hình dự đoán được edge, output hợp lệ của nó vẫn chỉ là candidate path và locator để người duyệt xem lại.

## Khi các node trở nên giống nhau

Minh thêm ba lớp vào bản vẽ. Sau mỗi lớp, các vòng tròn biểu diễn node gần nhau hơn.

Đó là oversmoothing: sau nhiều bước propagation, biểu diễn của các node có thể trở nên quá giống nhau, làm mất khả năng phân biệt. Trong case của chúng tôi, một assertion `contradicts` có nguy cơ bị kéo gần assertion `supports` nếu chúng cùng nằm trong một neighborhood dày. Hiện tượng phụ thuộc topology, rule propagation, feature và depth; không có con số depth an toàn nào được suy ra cho ASCLEPIUS (Nguồn 284).

Kiểm đề xuất là theo dõi cosine similarity giữa embedding node theo layer, đồng thời giữ riêng khoảng cách giữa cặp contradiction. Residual connection, normalization, shallow depth hoặc edge gating chỉ là các giả thuyết thiết kế cần so sánh trong cùng fixture. Chưa có đường cong, chưa có kiến trúc thắng, chưa có graph result.

## Split trước mô hình

Huy mở file snapshot và chỉ vào trường availability time.

“Nếu review outcome của ngày mai đã nằm trong graph hôm nay thì model đang nhìn tương lai.”

Leakage trong graph có nhiều đường: cùng patient hoặc encounter ở hai phía split; duplicate text và artifact hash; node identity dùng lại; edge tạo từ label; review hoặc adjudication tương lai; preprocessing fit trên toàn graph; hoặc message passing đi xuyên từ test node vào train. Random edge split có thể cho điểm đẹp trong một protocol mà cùng entity và context vẫn tồn tại ở cả hai phía (Nguồn 285; 286).

Do đó split unit phải được đăng ký trước model: patient nếu câu hỏi là bệnh nhân mới, site nếu câu hỏi là cơ sở mới, time nếu câu hỏi là tương lai, hoặc relation nếu đúng mục tiêu là masked-edge reconstruction. Mỗi node và edge cần feature cutoff, label maturity, availability time, visibility của validation/test và negative policy. Grouped và temporal split phải được so sánh với random split chỉ để phơi bày optimistic bias; random split không tự trở thành generalization lâm sàng.

Huy ghi thêm overlap audit trên raw ID, normalized text, hash, source span, neighborhood và derived edge. Audit này cũng `proposed/not-run`. Nếu không có artifact, chúng tôi không được kể rằng leakage đã được phát hiện hay loại bỏ.

## Đường ranh retrieval

Lan đặt tay lên bản ghi SUMMARY-17. “Nếu graph trả về một đường đi, người đọc sẽ nghĩ đường đi đó là câu trả lời.”

Tôi viết output contract lên bảng:

- candidate node hoặc candidate path;
- exact evidence locator, source/context hash và availability time;
- relation types đã đi qua, missing lineage và review state;
- uncertainty hoặc lý do hold;
- đường chuyển cho người duyệt.

Không có clinical fact được sinh ra từ một predicted link. Không có MedicationStatement được tự động nâng thành MedicationRequest. Không có score, order, write payload hay deployment authorization. Graph có thể làm candidate retrieval và review queue rõ hơn; nó không thay adjudication, provenance bytes, intended meaning hay quyền ghi (Nguồn 287; 288; 289).

Điều này phù hợp với giới hạn rộng hơn của graph learning trong healthcare: dữ liệu dị biệt, missingness, riêng tư, robustness, interpretability và khoảng cách từ nghiên cứu sang thực hành vẫn phải được xử lý riêng (Nguồn 287). Hướng dẫn WHO đặt autonomy, safety, transparency, accountability, equity và sustainability vào thiết kế AI cho y tế; đó là khung quản trị, không phải giấy chứng nhận an toàn cho GNN của chúng tôi (Nguồn 288). Guidance về Clinical Decision Support cũng nhắc rằng intended use và thông tin để người dùng hiểu cơ sở khuyến nghị là một phần của ranh giới hệ thống; nó không xác nhận mô hình cụ thể (Nguồn 289).

Chiều muộn, Linh nhận handoff đóng băng fixture synthetic và protocol. Minh đồng ý ghi baseline retrieval cùng ngân sách evidence trước khi hỏi graph có “học” được gì. Huy giữ snapshot và hash. Hương và Lan giữ cửa Medication fact/order.

Tôi đóng bảng. Graph chưa giải quyết SUMMARY-17. Nó cũng chưa giải thích I001 (Nguồn 280; 287). Câu hỏi còn lại hẹp hơn và vì thế hữu ích hơn: khi cùng một evidence budget, split đúng và lineage đầy đủ, graph có tìm được tín hiệu ngoài baseline hay chỉ làm đường đi của lỗi dễ nhìn thấy hơn? Câu trả lời cần một phép kiểm được đăng ký, một artifact thật và một reviewer độc lập. Đến lúc đó, thông điệp chỉ được phép đưa người duyệt tới bằng chứng.

## Ví dụ làm việc: một vòng tổng hợp của GCN

Xét ba node tổng hợp với biểu diễn hai chiều: node đích có `h = [1, 0]`, hai hàng xóm là `[0, 1]` và `[2, 0]`. Lấy trung bình cộng cùng chính node đích (kiểu tự khuyên như trong GCN đơn giản hoá) ta được `([1,0] + [0,1] + [2,0]) / 3 = [1, 0.33]`. Kết quả nằm giữa các hàng xóm thay vì giữ nguyên vectơ riêng — đó chính là cơ chế lan truyền thông tin, và cũng là lý do lặp quá nhiều vòng làm các node trở nên giống nhau (oversmoothing). Phép tính này chỉ minh hoạ cơ học tổng hợp trên số liệu tự đặt; nó không cho kết luận link prediction hay hiệu năng lâm sàng nào.

## Phòng thí nghiệm nhỏ: lớp GCN, loại cạnh và độ sâu

`labs/l10_gnn` cài đặt GCN và R-GCN từ đầu trên đồ thị tổng hợp. Một đồ thị bốn nút với đặc trưng 1, 2, 3, 4 và W = 0,5 cho nút v2 giá trị 1,515 khi tính tay từng láng giềng, khớp dạng ma trận với sai khác 2×10⁻¹⁶. Trên đồ thị khối ngẫu nhiên, một MLP không dùng đồ thị đạt 0,667; GCN hai lớp đạt 0,994 nhưng sâu tám lớp chỉ còn 0,572, cùng lúc biểu diễn các nút gần như đồng nhất (năng lượng Dirichlet giảm từ 0,221 xuống 0,037). Hai điều này phù hợp với hiện tượng làm trơn quá mức; thí nghiệm không tách được nó khỏi khó khăn tối ưu hoá của mạng sâu, và độ sâu 16 cho đúng 0,572, dấu hiệu của dự đoán suy về một lớp. Khi có hai loại cạnh, một loại cùng lớp và một loại nhiễu, mô hình phân biệt loại cạnh đạt 0,983 so với 0,939 khi gộp. Một seed, 180 nút kiểm tra: khác biệt 0,94 so với 0,98 chưa đủ để kết luận chắc.

## Tài liệu tham khảo

- **[280]** Justin Gilmer et al., Neural Message Passing for Quantum Chemistry, ICML 2017 / arXiv:1706.02216, https://arxiv.org/abs/1706.02216; Abstract, §§2–3 and Eq. (1)–(2) (retrieved 2026-12-14 using curl -L --max-time 30). Primary message-passing framework; scope is molecular prediction tasks and formal mechanism, not clinical validity or ASCLEPIUS performance. (nguồn).
- **[281]** Thomas N. Kipf and Max Welling, Semi-Supervised Classification with Graph Convolutional Networks, ICLR 2017 / arXiv:1609.02907, https://arxiv.org/abs/1609.02907; §§2–3 and Eq. (1)–(2) (retrieved 2026-12-14 using curl -L --max-time 30). Primary GCN normalized-adjacency propagation method; results are bounded to citation-network experiments. (nguồn).
- **[282]** Petar Veličković et al., Graph Attention Networks, ICLR 2018 / arXiv:1710.10903, https://arxiv.org/abs/1710.10903; §§2–3 and attention equations (retrieved 2026-12-14 using curl -L --max-time 30). Primary GAT masked neighborhood attention and multi-head method; learned weights are not clinician-validated explanations or causal evidence. (nguồn).
- **[283]** Thomas N. Kipf and Max Welling, Variational Graph Auto-Encoders, NeurIPS 2016 workshop / arXiv:1611.07308, https://arxiv.org/abs/1611.07308; §§2–3 (retrieved 2026-12-14 using curl -L --max-time 30). Primary latent graph representation and link reconstruction/prediction framing; does not define clinical negatives or medication semantics. (nguồn).
- **[284]** Qimai Li, Zhichao Han and Xiao-Ming Wu, Deeper Insights into Graph Convolutional Networks for Semi-Supervised Learning, AAAI 2018 / arXiv:1809.02510, https://arxiv.org/abs/1809.02510; Abstract, §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Analysis of oversmoothing and loss of node distinguishability under studied propagation settings; not an ASCLEPIUS architecture result. (nguồn).
- **[285]** Oleksandr Shchur et al., Pitfalls of Graph Neural Network Evaluation, arXiv:1811.05868, https://arxiv.org/abs/1811.05868; Abstract, §§2–5 (retrieved 2026-12-14 using curl -L --max-time 30). Empirical evaluation of split, protocol and baseline sensitivity on stated graph tasks; supports protocol audit, not healthcare generalization. (nguồn).
- **[286]** Wen-bing Huang et al., Open Graph Benchmark, NeurIPS 2020 / arXiv:2005.00687, https://arxiv.org/abs/2005.00687; Abstract and §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Standardized graph tasks, datasets and split settings for reproducible comparison; no healthcare cohort or authorization. (nguồn).
- **[287]** Ruihan Wu et al., Graph Neural Networks for Healthcare: A Survey, arXiv:2103.03724, https://arxiv.org/abs/2103.03724; §§1–4 (retrieved 2026-12-14 using curl -L --max-time 30). Healthcare GNN synthesis covering heterogeneity, privacy, interpretability, robustness and deployment challenges; not ASCLEPIUS evidence. (nguồn).
- **[288]** World Health Organization, Ethics and Governance of Artificial Intelligence for Health, 2021, https://www.who.int/publications/i/item/9789240029200; Executive summary and principles (retrieved 2026-12-14 using curl -L --max-time 30). Health AI governance guidance on autonomy, safety, transparency, accountability, equity and sustainability; not model validation. (nguồn).
- **[289]** U.S. Food and Drug Administration, Clinical Decision Support Software, Draft Guidance, 2022, https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software; intended use, explainability and clinician review sections (retrieved 2026-12-14 using curl -L --max-time 30). Guidance on intended use, reviewable basis of CDS output and clinician responsibility; not approval or ASCLEPIUS safety evidence. (nguồn).