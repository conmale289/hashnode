---
title: "Chương 29. Một cửa sổ cho nhiều giác quan"
datePublished: 2026-12-15T08:41:08.233Z
cuid: cmxogcer9000102ozftp97n7p
slug: ch-ng-29-m-t-c-a-s-cho-nhi-u-gi-c-quan
tags: artificial-intelligence, machine-learning, healthcare

---

Sáng hôm đó Minh gửi cho tôi một ảnh chụp bảng trắng trước khi cậu kịp gửi lời chào. Bốn ô nằm cạnh nhau: `note`, `image`, `signal`, `structured`. Ở giữa là một huy hiệu màu xanh, chữ trắng: **fused**.

Tôi phóng to ảnh trên điện thoại. “Cái huy hiệu này là kết quả gì?”

“Chưa có kết quả,” Minh nói khi bước vào phòng. “Wireframe thôi. Nhưng nếu sau này có nhiều nguồn, người xem cần một câu trả lời gọn.”

Lan đặt cốc cà phê xuống cạnh bàn phím. “Gọn cho ai? Nếu candidate có vẻ hợp lý, tôi cần biết ảnh đã góp gì, tín hiệu đã góp gì, và nguồn nào không được dùng. Một chữ fused không trả lời được.”

Tôi đã định bảo vệ ý tưởng một vector hợp nhất. Nó sạch, dễ vẽ, dễ truyền qua các tầng còn lại. Nhưng Huy kéo bảng trắng lại gần, khoanh vào bốn timestamp trên một synthetic case card: giờ ghi note, giờ chụp ảnh, giờ thu tín hiệu và giờ ghi structured field. Chúng gần nhau, nhưng không cùng một sự kiện theo bất kỳ hợp đồng nào chúng tôi đã định nghĩa.

“Cùng ngày không có nghĩa là cùng encounter,” anh nói. “Cùng encounter cũng chưa chắc cùng event. Với integration, tôi phải biết source nào, version nào, locator nào, bytes nào, biến đổi nào đã đi vào nhánh này.”

Phương viết thêm một chữ đỏ dưới ô ảnh: `denied`. “Và nếu ảnh bị từ chối vì purpose hoặc role thì nó không phải một modality có giá trị bằng không. Nó là unavailable. Không được encode rồi chỉ giấu khỏi giao diện.”

Tôi nhìn lại dấu chấm xanh ở giữa. Chúng tôi đang gọi nhiều thứ là một quan sát trước khi chứng minh chúng có thể đứng chung trong một hợp đồng.



![Text, image và waveform chỉ ghép khi mốc và provenance tương thích.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/071d4f7a-1ed4-405d-8287-53ef9afc323f.png)

*Hình 29. Alignment contract cho nhiều modality.*

## Hợp đồng alignment: cùng nhau nghĩa là gì?

Trong multimodal machine learning, “fusion” không chỉ là nối các tensor. Văn liệu thường tách các vấn đề representation, alignment, fusion, co-learning và coordination; mỗi điểm đặt fusion tạo ra những giả định và failure mode khác nhau (Nguồn 301). Vì vậy, trước khi chọn kiến trúc, tôi viết một alignment contract.

Với mỗi mảnh dữ liệu $r$, contract cần giữ ít nhất:

* `source_id`, `source_version`, modality và locator;
* surrogate patient, encounter và event, nếu fixture được phép có các đơn vị đó;
* `event_time` và `available_time`, timezone và quy tắc clock-skew;
* metadata thu nhận: study/series của ảnh, channel và sampling interval của tín hiệu, authoring context của note, effective/recorded time của structured field;
* purpose, access decision, policy version, quality state, hash và transformation lineage.

Các quan hệ này không đồng nhất. Hai bản ghi có cùng surrogate patient chưa chắc cùng encounter. Hai bản ghi cùng encounter chưa chắc mô tả cùng event. Hai timestamp gần nhau chỉ cho ta một cặp ứng viên theo cửa sổ thời gian. Chúng không chứng minh cùng sự kiện, cùng acquisition context hay quan hệ nhân quả (Nguồn 301; 306; 307).

Huy đề nghị gọi đơn vị ghép là `alignment_unit`, nhưng không cho phép nó là một cột mơ hồ. Một fixture có thể tuyên bố unit là `(surrogate_patient, surrogate_encounter, event_window)`. Khi đó `event_window` là quy tắc tạo ứng viên, còn việc cặp đó được phép dùng vẫn cần identity, provenance, thời gian và policy. MIMIC-CXR cho thấy paired image, report và metadata có thể tạo thành dataset nghiên cứu có cấu trúc, nhưng dataset cụ thể ấy không biến thành external validity cho ASCLEPIUS (Nguồn 309). Các resource waveform cũng cần annotation và đường đi dữ liệu rõ ràng; một chuỗi số không tự nói nó đại diện cho event nào (Nguồn 310).

Tôi viết lên bảng:

```text
candidate pair ≠ aligned event
timestamp proximity ≠ shared meaning
permission denied ≠ negative evidence
```

Linh gật đầu. “Nếu không khóa được label của pair, ta phải ghi ambiguous và abstain trước khi nhìn output. Đừng để model quyết định ground truth sau khi đã thấy prediction.”

## Bốn cách ghép, bốn kiểu chịu lỗi

Giả sử modality $m$ có input $x_m$, encoder riêng $f_m$, và biểu diễn:

$$h_m=f_m(x_m), \qquad h_m\in\mathbb{R}^{L_m\times d_m}.$$

$L_m$ là số token, patch, time window hoặc feature slot của modality đó; $d_m$ là chiều biểu diễn. Tôi không gán một dimension cụ thể vào đây vì ASCLEPIUS chưa có model hay run nào. Mỗi encoder chỉ là một nhánh ứng viên.

### Early fusion

Ở early fusion, các biểu diễn được chiếu về chiều chung $d$, rồi ghép trước prediction head:

$$\tilde h_m=P_m(h_m),\qquad z=g([a_1\tilde h_1;\ldots;a_M\tilde h_M]).$$

Ở đây $a_m$ không nên chỉ là một số 0 hoặc 1. Nó phải đi cùng trạng thái availability, quality, permission và alignment. Nếu mọi nhánh đều được ép thành vector có cùng kích thước, một vector zero có thể bị hiểu nhầm là phép đo bằng không. Missing, parse failure và permission denied cần state riêng trong manifest và mask riêng trong computation graph (Nguồn 301; 304).

Ưu điểm của early fusion là các nhánh có thể tương tác sớm. Giá phải trả là một nhánh lỗi scale, timestamp hoặc tokenization có thể làm nhiễu toàn bộ biểu diễn. Nó cũng dễ che provenance nếu sau phép concatenate ta chỉ còn một vector. Đây là trade-off kiến trúc cần kiểm tra, chưa phải kết luận rằng early fusion kém.

### Late fusion

Late fusion giữ đầu ra hoặc representation của từng nhánh riêng rồi mới kết hợp:

$$s=G(\{q_m, a_m, u_m, p_m\}_{m=1}^{M}),$$

trong đó $q_m$ là score hoặc representation, $u_m$ là uncertainty, còn $p_m$ là provenance packet. Aggregator chỉ nhận nhánh hợp lệ theo policy đã đăng ký. Cách này dễ hiển thị nhánh nào đã tham gia và dễ chạy baseline unimodal, nhưng có thể bỏ lỡ một quan hệ cần nhìn token này với token kia: một từ trong note, một khoảng tín hiệu và một vùng ảnh có thể cần tương tác trước khi tạo representation cuối.

Survey multimodal hỗ trợ việc phân biệt representation-level và decision-level fusion, nhưng không chọn thay ASCLEPIUS một winner (Nguồn 301). Linh giữ late fusion như một arm so sánh, cùng split, seed, availability pattern và metric với các arm khác.

### Cross-attention

Cross-attention tạo tương tác token-level. Với query từ modality $A$, key và value từ modality $B$:

$$\operatorname{Attn}(Q_A,K_B,V_B)=
\operatorname{softmax}\left(\frac{Q_AK_B^T}{\sqrt{d_k}}+M_{AB}\right)V_B.$$

Nếu $Q_A\in\mathbb{R}^{L_A\times d_k}$, $K_B,V_B\in\mathbb{R}^{L_B\times d_k}$, ma trận điểm có shape $L_A\times L_B$. Mask $M_{AB}$ phải loại token absent, unauthorized, stale hoặc ngoài alignment window theo contract. Nó cũng phải giữ liên hệ ngược tới source, patch, time window hoặc evidence span.

Multimodal Transformer là một ví dụ về directional pairwise crossmodal attention cho các chuỗi không đồng bộ (Nguồn 302). Điều đó giải thích cơ chế query/key/value và soft alignment; nó không biến attention weight thành provenance hay causal attribution. Một token được attention nhiều có thể chỉ là shortcut, metadata leakage hoặc tương quan của fixture.

Minh hỏi: “Vậy badge contribution có thể lấy từ attention không?”

“Không mặc định,” tôi trả lời. “Badge phải mô tả lineage và behavior đã kiểm được. Attention có thể là một tín hiệu chẩn đoán, không phải giấy chứng nhận nguyên nhân.”

### Contrastive alignment

Contrastive learning học hai encoder để các cặp dương gần nhau và các cặp âm tách nhau trong một không gian chung. Với embedding đã chuẩn hóa $v_i,t_j$, một loss đối xứng có thể viết:

$$\mathcal{L}=\frac12\left[-\frac1N\sum_i\log
\frac{e^{\operatorname{sim}(v_i,t_i)/\tau}}
{\sum_j e^{\operatorname{sim}(v_i,t_j)/\tau}}
-\frac1N\sum_i\log
\frac{e^{\operatorname{sim}(t_i,v_i)/\tau}}
{\sum_j e^{\operatorname{sim}(t_i,v_j)/\tau}}\right].$$

$N$ là số cặp trong batch, $\tau>0$ là temperature, và `sim` thường là cosine similarity. CLIP minh họa cách học shared image-text embedding bằng đối sánh tương phản (Nguồn 303). Nhưng trong healthcare, cặp dương phải có surrogate identity, encounter/event, timestamp, provenance và eligibility. Một cặp “cùng patient” nhưng khác thời điểm hoặc khác qualifier có thể là false positive. Cặp âm được hoán vị ngẫu nhiên cũng có thể quá dễ, để model học metadata thay vì nội dung.

Contrastive similarity vì vậy chỉ trả lời câu hỏi hẹp: hai biểu diễn có gần nhau theo objective và sample construction đã đăng ký hay không. Nó không chứng minh hai record cùng event, đúng clinical meaning hay được phép ghép (Nguồn 303; 305; 313).

## Thiếu, bị từ chối và đã cũ không phải một mask

Phương không cho tôi dùng từ “missing” cho mọi trạng thái. Chúng tôi ghi một enum thiết kế, chưa phải policy đang chạy:

`absent`, `not_collected`, `parse_failure`, `permission_denied`, `stale/outside_cutoff`, `quality_failure`, `unknown`, `intentionally_masked`.

`absent` có thể nghĩa là source không có record. `not_collected` nói về quy trình thu thập. `parse_failure` nói về pipeline. `permission_denied` nói rằng dữ liệu tồn tại hoặc có thể tồn tại nhưng không được dùng cho purpose/role hiện tại. `stale` nói về cutoff. `quality_failure` nói về tín hiệu hoặc bytes không đạt điều kiện. Chúng có thể dẫn tới cùng disposition là unavailable, nhưng không cùng ý nghĩa và không được đưa vào training label như nhau.

Permission gate phải đứng trước retrieval, decode, preprocessing, cache, feature batch, prompt và fusion. Một modality bị deny không được biến thành evidence âm, cũng không được encode rồi ẩn khỏi màn hình. Huy bổ sung `source_version`, locator, hash và transformation lineage; Phương bổ sung source, purpose, role, thời điểm và policy version. Các chuẩn provenance như PROV-O và FHIR Provenance cung cấp ngôn ngữ cho entity, activity, agent, usage và derivation; chúng hỗ trợ lineage, không tự chứng minh clinical truth hay authorization (Nguồn 306; 307). DICOM security và audit profiles cũng không thay thế toàn bộ consent, purpose và preprocessing policy (Nguồn 308).

Modality dropout có thể là một chiến lược augmentation: trong huấn luyện, ta bỏ một số nhánh để khảo sát khả năng chịu input không đầy đủ. ModDrop là ví dụ cho ý tưởng này (Nguồn 304; 305). Nhưng dropout không phải permission control, không phải OOD detector, và không chứng minh robustness trước missing-not-at-random. `intentionally_masked` trong một phép kiểm không giống `permission_denied` trong workflow.

Lan yêu cầu candidate packet phải ghi:

```text
used / not used
reason code
source + locator + version + hash
alignment rule and time support
quality and uncertainty
conflict state
```

Nếu alignment mơ hồ, provenance đứt, source ngoài purpose, nhánh bị deny, hoặc các modality xung đột vượt policy, output phải là hold/abstain để review. Abstention là một disposition có lý do, không phải bằng chứng rằng hệ thống an toàn. Nó cũng chưa nói ai nhận, trong bao lâu, hay được phép làm gì tiếp theo (Nguồn 306; 307; 312; 313).

## Đánh giá không cho một con số che cả căn phòng

Linh gạch dưới chữ `fused` và chia protocol thành các tầng. Trước tiên là baseline từng modality. Sau đó là các arm early, late, cross-attention và contrastive, nếu sau này được cấp phép chạy. Mọi arm phải dùng cùng synthetic schema, pair contract, group split, seed, preprocessing scope và availability cases. Group split phải ngăn cùng surrogate, template, source hoặc episode rơi vào cả train và test; random split không tự bảo vệ khỏi leakage.

Các synthetic checks được đề xuất, tất cả **chưa chạy**, gồm:

1. kiểm schema, shape và mask với input đầy đủ, từng nhánh vắng, parse failure, stale và deny;
2. kiểm alignment bằng timestamp lệch, timezone, clock-skew, sampling rate và hard negative đổi surrogate/encounter/event;
3. kiểm contrastive pair bằng permutation control, che metadata và group split;
4. ablation từng modality và từng availability pattern, kèm provenance packet;
5. permission negative check để xác nhận dữ liệu denied không xuất hiện trong cache, feature batch, context hay output support;
6. conflict cases: supported, conflicting, stale, low-quality và insufficient;
7. calibration theo availability pattern và theo từng baseline, với denominator, bin count, uncertainty và support ghi rõ.

Calibration hỏi liệu xác suất dự báo có tương ứng với tần suất quan sát trong population/evaluation protocol đã định nghĩa không. ECE và temperature scaling là các công cụ đánh giá/hiệu chỉnh phổ biến, nhưng chúng không tạo ra threshold lâm sàng hay bảo đảm risk ngoài phân phối (Nguồn 311). Một score được calibration trên fixture không phải xác suất clinical đã được xác nhận.

Bảng đánh giá phải tách ít nhất: performance từng modality; fusion delta trên cùng split; pair retrieval/alignment; lỗi theo time offset, quality và missingness; conflict detection; provenance completeness; permission leakage; calibration; selective risk và coverage của case được nhận; cùng reviewer workload giả lập. Coverage là tỷ lệ case không bị từ chối, selective risk là risk trên phần được nhận. Hai con số này phải đi với label contract và chi phí của lỗi/hold, không được gọi là clinical utility (Nguồn 311; 313).

Attention weight, embedding similarity và thay đổi output khi mask một nhánh đều có giới hạn diễn giải. Chúng mô tả một hành vi của implementation trong protocol, không tự chứng minh nguyên nhân, ý nghĩa lâm sàng hay fairness. Synthetic fixture chỉ kiểm code và protocol trên phân phối do người viết tạo; nó không chứng minh generalization, privacy compliance, clinical performance, deployment readiness hay calibration ngoài fixture (Nguồn 312; 313).

## Huy hiệu đổi màu

Minh xóa chữ **fused**. Cậu thay bằng một card có bốn dòng: “đã dùng”, “không dùng vì”, “nguồn”, “cần review”. Không có con số nào được tô xanh.

Phương yêu cầu gate permission nằm trước encoder. Huy vẽ manifest provenance chạy song song với mọi nhánh. Linh giữ bốn kiến trúc như candidate arms và thêm baseline cùng negative controls. Lan khoanh vào phần conflict: “Nếu các nhánh không đồng ý, packet phải cho tôi thấy sự bất đồng trước khi tôi diễn giải candidate.”

Tôi sửa sơ đồ thành:

```text
source → permission/purpose gate → provenance + time contract
      → modality encoder + explicit state → candidate fusion
      → conflict / uncertainty / abstention gate → review packet
```

Đó là thiết kế trên bảng, không phải lựa chọn triển khai. Các kiểm tra là đề xuất, chưa chạy. Không có winner, score, threshold, clinical finding, recommendation, EHR/FHIR write, order hay deployment.

Lan chỉ vào một ô còn trống. “Nếu ảnh bị deny, tín hiệu stale, còn note và structured field mâu thuẫn, ai nhận case?”

Tôi không điền tên vào ô đó. Recipient, reason code, escalation và audit boundary cần một policy riêng; chốt vội ở đây sẽ biến một khoảng trống chưa điều tra thành quy trình có vẻ thật. Tôi ghi câu hỏi sang trang bên cạnh để chương kế tiếp xử lý.

SUMMARY-17 vẫn `disputed/unresolved/hold`; multimodal fusion không biến candidate thành clinical fact. I001 vẫn chưa có first divergence hoặc root cause. Bốn cửa sổ trên bảng chỉ cho chúng tôi biết cần giữ lại dấu vết nào trước khi gọi các nguồn là cùng một câu chuyện (Nguồn 312; 313).

## Tài liệu tham khảo

- **[301]** Tadas Baltrušaitis, Chaitanya Ahuja, Louis-Philippe Morency, Multimodal Machine Learning: A Survey and Taxonomy, IEEE TPAMI 41(2), 2019, DOI 10.1109/TPAMI.2018.2798607, https://arxiv.org/abs/1705.09406; §§2–6 (retrieved 2026-12-14 using curl -L --max-time 30). Multimodal representation, alignment, fusion, co-learning and coordination taxonomy; not ASCLEPIUS performance or clinical validity. (nguồn).
- **[302]** Yao-Hung Hubert Tsai et al., Multimodal Transformer for Unaligned Multimodal Language Sequences, ACL 2019, ACL Anthology P19-1656, https://aclanthology.org/P19-1656/; §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Crossmodal attention and soft alignment method; not provenance, causal attribution or healthcare safety. (nguồn).
- **[303]** Alec Radford et al., Learning Transferable Visual Models From Natural Language Supervision, ICML 2021, PMLR 139:8748–8763, https://proceedings.mlr.press/v139/radford21a.html; §§2–3 (retrieved 2026-12-14 using curl -L --max-time 30). Image/text contrastive shared-embedding method; not clinical alignment or generalization. (nguồn).
- **[304]** Judy Hoffman et al., ModDrop: Adaptive Multi-Modal Gesture Recognition, CVPR 2016, arXiv:1501.05348, https://arxiv.org/abs/1501.05348; §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Modality dropout for missing-modality robustness in gesture recognition; not healthcare missingness or safety evidence. (nguồn).
- **[305]** Chunyuan Li et al., M3AE: Multimodal Representation Learning for Brain Tumor Segmentation, arXiv:2205.14404, https://arxiv.org/abs/2205.14404; Abstract and method sections (retrieved 2026-12-14 using curl -L --max-time 30). Incomplete multimodal brain MRI representation method bounded to its dataset/task/protocol. (nguồn).
- **[306]** W3C, PROV-O: The PROV Ontology, W3C Recommendation 30 April 2013, https://www.w3.org/TR/prov-o/; §§2–3 (retrieved 2026-12-14 using curl -L --max-time 30). Provenance entity/activity/agent and derivation relations; not clinical truth, consent policy or compliance. (nguồn).
- **[307]** HL7 International, FHIR R4 Provenance, https://hl7.org/fhir/R4/provenance.html; resource definition and target/recorded/agent/entity elements (retrieved 2026-12-14 using curl -L --max-time 30). FHIR resource provenance specification; not correctness or write authorization. (nguồn).
- **[308]** NEMA, DICOM PS3.15: Security and System Management Profiles, current edition, https://dicom.nema.org/medical/dicom/current/output/html/part15.html; security profiles and audit sections (retrieved 2026-12-14 using curl -L --max-time 30). DICOM security/system management/audit profiles; not complete consent or preprocessing provenance policy. (nguồn).
- **[309]** Alistair E. W. Johnson et al., MIMIC-CXR, Scientific Data 6, 2019, Article 317, DOI 10.1038/s41597-019-0322-0, https://www.nature.com/articles/s41597-019-0322-0; dataset and de-identification sections (retrieved 2026-12-14 using curl -L --max-time 30). Paired radiograph/report dataset provenance; not ASCLEPIUS external validity or clinical performance. (nguồn).
- **[310]** Ary L. Goldberger et al., PhysioBank, PhysioToolkit, and PhysioNet, Circulation 101(23), 2000, DOI 10.1161/01.CIR.101.23.e215, https://physionet.org/about/database/; paper and resource documentation (retrieved 2026-12-14 using curl -L --max-time 30). Physiologic waveform resource and access/provenance context; not ASCLEPIUS alignment or clinical results. (nguồn).
- **[311]** Chuan Guo, Geoff Pleiss, Yu Sun, Kilian Q. Weinberger, On Calibration of Modern Neural Networks, ICML 2017, PMLR 70:1321–1330, https://proceedings.mlr.press/v70/guo17a.html; §§2–4 (retrieved 2026-12-14 using curl -L --max-time 30). Calibration and temperature scaling method; not clinical risk guarantee or ASCLEPIUS threshold. (nguồn).
- **[312]** World Health Organization, Ethics and Governance of Artificial Intelligence for Health, 2021, https://www.who.int/publications/i/item/9789240029200; executive summary and recommendations (retrieved 2026-12-14 using curl -L --max-time 30). Health-AI governance guidance; not model performance or approval. (nguồn).
- **[313]** U.S. FDA, Health Canada, and UK MHRA, Good Machine Learning Practice for Medical Device Development: Guiding Principles, 2021, https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles; principles on intended use, representative data, independent testing, human-AI performance and monitoring (retrieved 2026-12-14 using curl -L --max-time 30). Regulator-authored lifecycle principles; not clearance or ASCLEPIUS safety evidence. (nguồn).
