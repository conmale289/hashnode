---
title: "Chương 06. Dấu vết của tương lai"
datePublished: 2026-12-15T08:39:06.912Z
cuid: cmxog9t4n000002l06cnh74av
slug: ch-ng-06-d-u-v-t-c-a-t-ng-lai
tags: artificial-intelligence, machine-learning, healthcare

---

Linh gửi bảng validation lúc gần trưa, ngay trước buổi review sprint. Tin nhắn chỉ có một câu: “Em chưa muốn đưa số này lên slide.”

Trên màn hình là một baseline logistic regression của cohort tổng hợp trong thế giới hư cấu của chúng tôi. Con số validation cao hơn nhiều so với điều Linh chờ đợi. Tuần trước, cô còn nói phải khóa protocol trước khi so sánh model. Hôm nay, model đầu tiên đã có kết quả đẹp trước khi cả nhóm hoàn thành việc xác định một row được phép nhìn thấy dữ liệu nào.

Tôi mở lịch sử pipeline, không mở biểu đồ. “Có thể là model học được tín hiệu. Cũng có thể là phép chia dữ liệu, phép nối, quy tắc tạo nhãn hay thời điểm của một cột. Ta chưa biết.”

Tuấn dừng tay trên bàn phím. Bản demo cuối sprint đang chờ một con số để đưa vào. “Nếu chờ đến khi audit xong thì chúng ta bỏ slot trình bày.”

“Ta có thể bỏ một slot,” Lan nói. “Ta không thể gọi một kết quả là dự báo sớm nếu đầu vào chỉ xuất hiện sau lúc cần hành động.”

Linh không bảo vệ biểu đồ. Cô đặt manifest, danh sách feature và một bản trích lineage lên bàn. “Em muốn biết cột nào đã có tại index time. Tên cột trong export không trả lời được câu đó.”

Tôi vẽ một đường ngang trên bảng và đánh dấu $t_0$. “Vậy ta bắt đầu từ thời điểm quyết định, rồi lần ngược từng dữ kiện. Chưa bàn model cho đến khi biết nó đã được phép nhìn thấy gì.”

Các nhân vật, cohort, metric validation, cột nghi vấn và cuộc họp trong phần này thuộc educational fiction. Những con số từ hệ thống validation trong cảnh cũng là hư cấu. Phần thực nghiệm local được ghi riêng ở cuối chương, dùng fixture do tác giả tạo, không dùng dữ liệu bệnh nhân hay model đã huấn luyện.


![Trái: hai cách chia sáu bệnh nhân với sáu lần khám mỗi người; chia ngẫu nhiên theo lần khám đặt cùng một bệnh nhân vào cả hai tập, chia theo bệnh nhân thì không. Phải: AUC trên tập kiểm tra qua 8 lần lặp, trung bình 0.826 khi chia theo lần khám và 0.517 khi chia theo bệnh nhân, trong khi đặc trưng không chứa thông tin thật nào về kết cục.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/82bf612e-c3fa-4324-89c6-3133a9ed2e52.png)

*Hình 6. Chia theo lần khám thay vì theo bệnh nhân làm AUC tăng giả tạo lên 0.83, trong khi đặc trưng không mang thông tin về kết cục (AUC thật 0.5, đo được 0.52 khi chia theo bệnh nhân). Mô phỏng tổng hợp, chỉ minh hoạ cơ chế rò rỉ.*

## Dự báo bắt đầu từ một thời điểm

Một bài toán dự báo cần một mốc mà tại đó hệ thống phải đưa ra thông tin. Ta gọi nó là index time hay prediction time, ký hiệu $t_0$. Outcome được quan sát trong một khoảng sau mốc ấy, chẳng hạn $(t_0,t_0+H]$, với $H$ là prediction horizon. Feature vector của row phải mô tả những gì quy trình có thể sử dụng tại $t_0$.

Ràng buộc này nghe đơn giản. Nhưng một bản ghi thường có nhiều thời điểm khác nhau. Sự kiện có thể xảy ra lúc 09:45. Thiết bị gửi dữ liệu lúc 09:48. Máy chủ nhận lúc 09:51. Một chuyên viên xác nhận kết quả lúc 11:20. Khi dựng lại dự báo tại 10:00, giá trị lúc 09:45 chưa chắc đã tồn tại trong hệ thống trước 10:00.

Tôi viết bốn nhãn bên cạnh đường thời gian:

- `event_time` là lúc điều được mô tả xảy ra hoặc được đo.
- `recorded_at` là lúc dữ kiện được ghi vào nguồn dữ liệu.
- `issued_at` là lúc kết quả được phát hành hoặc xác nhận theo semantics của resource.
- `available_at` là lúc dịch vụ dự báo được phép truy cập giá trị qua workflow thực tế.

Các nhãn này không phải bốn timestamp phổ quát có sẵn trên mọi hệ thống. Chúng là những khái niệm mà feature contract phải ánh xạ vào trường dữ liệu và quy trình cụ thể. Trong FHIR R4, Observation có `effective[x]` cho thời điểm có ý nghĩa lâm sàng và `issued` cho thời điểm kết quả được phát hành. Cách một triển khai địa phương đưa các giá trị ấy vào pipeline cần được xác nhận riêng. (Nguồn 13)

Huy nhìn bản lineage. “Timestamp trong export là thời điểm event. Nhưng bảng này được materialize từ bản cập nhật cuối cùng. Nó không ghi lúc pipeline nhận được row.”

“Vậy event xảy ra trước $t_0$ chỉ chứng minh event time,” tôi nói. “Nó chưa chứng minh availability.”

Giả sử một Observation được đo lúc 09:45, phát hành lúc 11:20, còn index time là 10:00. Nếu quyết định lúc 10:00 chỉ có thể dùng kết quả đã phát hành, feature này đến muộn. Nếu một nguồn streaming được xác thực cung cấp giá trị sơ bộ lúc 09:46 và workflow cho phép sử dụng giá trị đó, câu trả lời có thể khác. Quy tắc không thể được suy ra chỉ từ timestamp lâm sàng hay tên field. Cần biết hệ thống nào cung cấp dữ liệu, với độ trễ nào, trạng thái nào và quyền truy cập nào. (Nguồn 13; 34)

Tôi thêm một biến cho mỗi feature $X_j$. Gọi $A_j$ là thời điểm feature thực sự sẵn có theo contract. Điều kiện thời gian tối thiểu là:

$$
A_j \le t_0.
$$

Nếu feature được tổng hợp từ nhiều sự kiện, điều kiện áp dụng cho từng đầu vào và phép biến đổi của nó. Một aggregate “giá trị mới nhất” từ toàn bộ lịch sử có thể vi phạm điều kiện này dù tên cột nghe vô hại.

“Vậy `event_time <= t_0` không đủ?” Linh hỏi.

“Đúng. Ta cần kiểm tra cả lúc nó được ghi, phát hành và có thể được dịch vụ sử dụng.”

## Leakage là đường đi của thông tin không thuộc thời điểm dự báo

Data leakage xảy ra khi quá trình huấn luyện hoặc đánh giá tiếp cận thông tin mà theo câu hỏi dự báo sẽ chưa có tại thời điểm cần chấm điểm. Nó có nhiều cơ chế. Target leakage xuất hiện khi feature chứa trực tiếp hoặc gián tiếp outcome hay một quyết định được tạo ra sau outcome. Temporal leakage xuất hiện khi snapshot hoặc phép nối đưa dữ kiện hậu index vào row. Preprocessing leakage xuất hiện khi một phép biến đổi được fit bằng cả dữ liệu validation/test trước khi đánh giá. Split contamination xảy ra khi các quan sát phụ thuộc nhau bị chia giữa development và evaluation theo cách làm câu hỏi tổng quát hóa không còn đúng. Các cơ chế này cần những phép kiểm khác nhau. (Nguồn 34; 37)

Một ví dụ quen thuộc là “discharge status” dùng để dự đoán một biến cố trong đợt nằm viện. Nếu trạng thái chỉ được hoàn tất sau outcome hoặc lúc rời viện, nó có thể mã hóa gần như nhãn. Model đạt metric cao trong phép đánh giá ấy nhưng không có nghĩa nó dự báo biến cố sớm hơn. Trong một nghiên cứu time-series lâm sàng cụ thể, Sherman và cộng sự cho thấy cách dựng mốc dự báo phụ thuộc outcome có thể tạo đánh giá lạc quan; kết quả của họ thuộc các task MIMIC-III được nghiên cứu, không phải ước lượng cho ASCLEPIUS. (Nguồn 34)

Cần phân biệt “thông tin tương lai” với một quan hệ nhân quả y khoa. Trong phần này, causal ordering chỉ là thứ tự dữ liệu và quyết định trong workflow: encounter được mở, sự kiện xảy ra, nguồn ghi nhận, kết quả được phát hành, feature snapshot được đóng, score được tạo, rồi outcome window tiếp tục. Vẽ thứ tự ấy giúp tìm đường đi ngược từ quá trình xác định outcome về feature. Nó không chứng minh feature gây ra outcome hay outcome gây ra feature. (Nguồn 13; 34)

Linh đặt tay lên một dòng có tên “latest documented status”. “Nếu em lọc cột này theo timestamp index trong bảng export, nó vẫn có thể giữ phiên bản được cập nhật sau đó.”

“Đúng. Ta phải biết row được lấy từ snapshot nào,” tôi nói. “Tên cột là nhãn. Lineage mới kể được đường đi.”

Huy mở thêm một tab. Bản extract dùng bảng trạng thái cuối cùng, thay vì trạng thái tại cutoff. Đây là clue trong cuộc điều tra hư cấu. Join sai, target encoding, metric bug và patient overlap vẫn cần được kiểm tra trước khi quy anomaly cho một nguyên nhân.

## Dựng lại một row tại index time

Xét một index time giả định lúc 10:00 và horizon bảy ngày. Một phép đo có `event_time` 09:45 nhưng `available_at` 09:46 có thể đủ điều kiện nếu source, trạng thái và policy của workflow cho phép. Một kết quả cũng có event time 09:45 nhưng `available_at` 11:20 không thể được dùng trong snapshot 10:00 theo contract ấy. Một code được tạo ở ngày thứ tám để tổng kết outcome bảy ngày càng không thể xuất hiện trong feature vector lúc index. Các ví dụ timestamp này là minh họa, không mô tả bệnh viện hay dữ liệu thật. (Nguồn 57)

Một cách dựng feature có thể viết ngắn như sau:

```python
for prediction_row in cohort:
    cutoff = prediction_row.index_time
    candidate_events = load_events(prediction_row.subject_id)

    eligible = [
        event for event in candidate_events
        if event.available_at <= cutoff
        and event.source_is_permitted
        and event.semantic_version_is_valid
    ]

    prediction_row.features = transform_as_of(eligible, cutoff)
```

Hàm `transform_as_of` không được âm thầm chọn giá trị cuối cùng từ tương lai. Với một phép tổng hợp cửa sổ, ta có thể viết:

$$
X_j(t_0)=g_j\left(\{e_i : A(e_i)\leq t_0,\; e_i\in S_j\}\right),
$$

trong đó $S_j$ xác định loại sự kiện được phép, $A(e_i)$ là availability time của sự kiện $e_i$, còn $g_j$ là phép biến đổi đã định nghĩa. Nếu một đầu vào không có timestamp đáng tin, contract phải quy định giữ unresolved, đánh dấu missing hoặc loại row/feature theo protocol. Điền timestamp suy đoán để làm pipeline chạy được sẽ biến thiếu thông tin thành thông tin giả.

Hạn chế này không chỉ thuộc feature có timestamp hiển thị. Imputer có thể tính median từ toàn bộ tập trước khi chia dữ liệu. Scaler có thể dùng trung bình và độ lệch chuẩn của validation. Encoder có thể nhìn tần suất category trong test set. Dù không dùng trực tiếp nhãn, các phép biến đổi ấy đã rút thông tin từ tập evaluation. Cách làm chuẩn là tách dữ liệu trước, fit biến đổi trên training partition, rồi chỉ gọi `transform` trên validation hoặc test. (Nguồn 37)

```python
preprocessor.fit(X_train, y_train)
X_train_ready = preprocessor.transform(X_train)
X_valid_ready = preprocessor.transform(X_valid)
```

Trong pipeline thực tế, lựa chọn feature, imputation, scaling, vocabulary construction, calibration và tuning phải nằm trong quy trình resampling phù hợp. Nếu validation/test tham gia chọn tham số rồi được dùng báo kết quả cuối, estimate không còn độc lập cho câu hỏi ấy. Cách tổ chức cụ thể tùy thiết kế, nhưng partition đánh giá không được fit phép biến đổi mà chính nó sẽ đánh giá. (Nguồn 37)

“Chúng ta có thể xóa cột nghi vấn, chạy lại và xem AUC còn bao nhiêu,” Tuấn nói.

“Chưa,” Linh đáp. “Nếu cutoff, join và manifest vẫn không rõ, con số sau khi xóa một cột chưa nói được phần còn lại hợp lệ.”

Tôi gật đầu. “Trước tiên tái dựng row. Sau đó mới chọn phép so sánh.”

## Cohort, split và câu hỏi tổng quát hóa

Cohort construction bắt đầu từ câu hỏi sử dụng. Protocol cần nêu đơn vị quan sát, population mục tiêu, eligibility, index rule, outcome/reference standard, horizon, follow-up sufficiency và cách xử lý censored observations. Mỗi row cần snapshot time và label window có thể tái lập. Một row thiếu follow-up không tự động trở thành negative. Nhóm vẫn giữ các lựa chọn ấy mở trong label protocol. (Nguồn 30; 32; 35)

Sau khi cohort được xác định, split phải khớp câu hỏi generalization. Row-level random split có thể phù hợp với một estimand nhất định nếu các hàng độc lập và điều kiện sử dụng tương ứng. Nhưng nếu nhiều encounter của cùng một người xuất hiện trong cả train và test, model có thể hưởng lợi từ cấu trúc lặp của cá nhân. Khi mục tiêu là người chưa từng thấy, cần cân nhắc group split theo patient. Nghiên cứu về data handling trong radiology mô tả nguy cơ ảnh hoặc study lặp của cùng bệnh nhân ở nhiều partition; việc chuyển nguyên xi một quy tắc sang bảng EHR cần xét cấu trúc dữ liệu và intended target. (Nguồn 40)

Temporal validation giữ những quan sát ở thời kỳ sau cho evaluation để hỏi hiệu năng có duy trì trên giai đoạn tiếp theo hay không. Nó không tự trả lời khả năng chuyển sang bệnh viện khác, cũng không đảm bảo không trùng bệnh nhân giữa thời kỳ. External validation lại hỏi việc áp model vào dữ liệu từ nguồn hoặc bối cảnh khác hoạt động ra sao. Patient split, temporal split và site split là những thiết kế cho những mục tiêu khác nhau. Hướng dẫn đánh giá prediction model phân biệt các câu hỏi ấy và cảnh báo việc thử đi thử lại partition đến khi nhận được estimate mong muốn. (Nguồn 37)

Tôi viết ba dòng lên bảng:

```text
Người mới?       → group theo patient nếu đó là mục tiêu
Thời kỳ sau?     → giữ temporal holdout
Cơ sở khác?      → đánh giá site/external phù hợp
```

Ta phải biết hệ thống phục vụ ai, lúc nào và ở đâu. Split không có ý nghĩa “an toàn” tách rời mục tiêu. Nhiều encounter của bệnh nhân đã biết đặt câu hỏi khác với patient mới. Triển khai vào năm sau cần câu hỏi khác random split; mở sang site mới cũng cần evaluation phù hợp. (Nguồn 37; 40)

Linh kiểm tra manifest và tìm một patient ID lặp ở cả hai phía của split. Đây là thêm một phép kiểm trong câu chuyện. Nó không biến việc tách patient thành bằng chứng đủ về chất lượng model; nó cho biết estimate trước đó không trả lời đúng câu hỏi “patient mới” nếu đó là mục tiêu. Một lần nữa, phát hiện này thuộc thế giới hư cấu của chương, không phải kết quả của local lab hay đánh giá ASCLEPIUS.

## Audit pipeline theo các giả thuyết

Tôi đề nghị không gom mọi vấn đề dưới nhãn “leakage” rồi chỉ xóa một cột. Ta cần giữ dấu vết đủ để phân biệt cơ chế:

| Cơ chế nghi vấn | Dữ liệu cần lưu | Phép kiểm |
|---|---|---|
| Feature có sau index | event, record, issued, availability và snapshot times | Dựng lại matrix as-of cutoff rồi đếm feature bị loại |
| Label quay lại qua join | label rule, source IDs, join keys và version | So lineage của feature với event/reference standard tạo nhãn |
| Preprocessing nhìn validation | partition IDs, fit scope, transform version | Kiểm tra mỗi transformer chỉ fit trên training fold |
| Patient hoặc time overlap | patient key, encounter ID, partition và time range | Đếm giao nhau theo đơn vị phù hợp mục tiêu |
| Lỗi ghép hoặc metric | prediction ID, label ID, code, denominator | Reconcile row count và chạy lại fixture xác định |
| Không sẵn trong workflow | latency, access, interface và action time | Đối chiếu lúc dữ liệu sẵn có với lúc cần đưa ra quyết định |

Một phép kiểm chỉ phát hiện đường đi bất hợp lệ trong dữ liệu đang xét. Nó không xác nhận các feature còn lại, loại bỏ sai lệch label/sampling hay cho biết clinical performance. Nếu validation đổi sau khi loại feature, cần đọc lại cohort, split, metric và uncertainty trước khi diễn giải. (Nguồn 34; 37)

Huy chỉ vào trường `issued`. “FHIR cho ta một định nghĩa trường. Nhưng nếu upstream phát hành lúc này, gateway đồng bộ lúc khác, model service đọc một cache khác nữa, feature contract cần chọn điểm nào là availability.”

“Đúng,” tôi nói. “Ta phải ghi chính xác ranh giới của ASCLEPIUS, không lấy semantics tiêu chuẩn làm bằng chứng về latency địa phương.”

Lan hỏi: “Tại thời điểm bác sĩ có thể làm gì đó, thông tin nào thực sự có trước mắt họ?”

Câu hỏi ấy buộc kỹ thuật quay về workflow. Một feature có thể được ingest trước $t_0$ trong kho nhưng không được phép dùng cho mục đích này. Một kết quả có thể có sẵn trong một hệ thống nhưng đến sau thời điểm cảnh báo cần được phát. Bởi vậy, availability không chỉ là timestamp. Nó gắn với source, quyền truy cập và intended use. Nhóm chưa có một policy hoặc workflow cụ thể để chốt các trường hợp đó.

## Feature contract cho snapshot có thể tái dựng

Tôi viết một dòng mới dưới sơ đồ: “Feature không vào matrix trước khi khai báo nó là gì, có từ lúc nào, và được dùng khi nào.”

Feature contract cần một định danh ổn định; định nghĩa ngữ nghĩa; nguồn và phiên bản; đơn vị quan sát; code system, version và unit nếu áp dụng; khóa subject; trường event time và availability time; quy tắc snapshot; phép biến đổi; cách biểu diễn missingness và dữ liệu unresolved; fit scope; điều kiện access/purpose; owner; và cách audit. Một feature có giá trị nhưng không chứng minh được thời điểm hoặc provenance cần được giữ unresolved hay đưa qua review theo protocol đã chọn, thay vì tự điền hoặc lặng lẽ dùng. Contract này nối với ingest contract trước đó, nhưng không tự chứng minh feature có giá trị lâm sàng hay model an toàn. (Nguồn 13; 30)

Ví dụ schema rút gọn:

```yaml
feature_id: observation.latest_creatinine
source: Observation
semantic_definition: latest released creatinine result before index
coding: LOINC + local mapping version
unit: umol/L
observation_unit: patient_at_index
index_rule: encounter prediction snapshot
availability_field: issued
fallback: unresolved_if_issued_missing
transform: latest eligible value within 30 days
missingness: retain reason; do not impute before split
fit_scope: training partition only
purpose_policy: pending review
owner: integration-and-clinical-data-team
```

Đây chỉ là ví dụ schema giáo dục. Nó không khẳng định profile FHIR, mapping, thời hạn 30 ngày, đơn vị hay chính sách cụ thể nào đã được ASCLEPIUS chọn. Khi nhóm chốt intended use, mỗi field và fallback phải được kiểm tra với workflow, nguồn dữ liệu và chủ sở hữu chuyên môn. (Nguồn 57)

Contract cần có điểm thực thi. Tài liệu mà snapshot builder không đọc sẽ không chặn dữ liệu tương lai. Audit log có thể ghi `feature_id`, source record, event/availability/snapshot time, transform version và lý do loại. Test nên gồm feature đúng hạn, event trước index nhưng phát hành sau, và feature mã hóa outcome tương lai. Khi contract chưa quyết định, pipeline cần giữ row/feature unresolved theo trạng thái review đã định nghĩa. Đây là đề xuất kiến trúc, chưa phải hệ thống hay policy đã triển khai. (Nguồn 13; 37)

## Phép kiểm local và giới hạn của con số đẹp

Ngoài câu chuyện, tôi chạy một script Python standard library trên 12 dòng encounter tổng hợp do tác giả viết tay. Một rule cố định dùng `pre_index_signal` đạt TP=4, FP=2, FN=2, TN=4. Một rule cố định khác đọc trường reconciliation chỉ xuất hiện sau horizon và được dựng trực tiếp từ target cho kết quả hoàn hảo theo cấu trúc tạo dữ liệu. Audit availability từ chối field hậu kiểm ở cả 12 dòng. Lần chạy lại tạo output byte-identical. Đây là observed behavior của fixture, không phải huấn luyện model, dữ liệu bệnh nhân hay validation của ASCLEPIUS. (Nguồn 56; 57)

Điều quan trọng không phải rule đầu tiên “kém” hay rule thứ hai “tốt”. Cột hậu kiểm được tạo để chứa outcome, nên metric hoàn hảo không phải khám phá về dự báo. Nó là minh họa cơ học cho lý do feature contract cần biết thời gian và provenance. Fixture không cho biết tỷ lệ leakage trong hệ thống thật, mức giảm metric sau remediation, hay liệu một model hợp lệ có khả năng dự báo bất kỳ endpoint nào. (Nguồn 56; 57)

Trong câu chuyện, Huy và Linh tái dựng snapshot của cohort hư cấu. Sau khi soi lineage, họ thấy cột reconciliation được materialize từ trạng thái cuối, sau khi outcome window đã đóng. Khi dựng lại row theo index time, cột bị loại và validation không còn con số ban đầu. Đồng thời, manifest cho thấy một patient xuất hiện ở cả hai partition. Hai vấn đề này có thể cùng làm estimate lạc quan, nhưng chúng tác động qua các đường khác nhau. Chúng tôi không gán kết quả của cuộc điều tra hư cấu cho script local. Sự kiện truyện được công bố là hư cấu; các số liệu trong đoạn này không phải quan sát thực nghiệm. (Nguồn 57)

Linh đóng biểu đồ. “Em sẽ ghi lại hai thay đổi riêng: snapshot cũ có feature hậu index; split cũng không khớp câu hỏi patient mới. Em chưa thể nói phần nào đóng góp bao nhiêu vào metric.”

“Đó là kết luận vừa đủ,” tôi nói. “Ta có thể xác định lỗi thiết kế mà không bịa ra một performance delta.”

Lan gật đầu. “Và ta vẫn chưa có endpoint hay workflow để chọn ngưỡng.”

Tuấn xóa con số khỏi slide demo. Anh thay nó bằng một mục phụ thuộc: “Feature availability contract và cohort manifest cần review trước baseline.” Việc này làm trễ phần trình diễn, nhưng nhóm không biến một estimate sai câu hỏi thành lời hứa cho stakeholder.

## Từ audit sang quyết định kiến trúc

Tôi chốt ba yêu cầu cho bước kế tiếp. Mỗi prediction row phải có index time và label window xác định. Mỗi feature phải có nguồn, semantics, availability rule và phép biến đổi tái lập được. Mỗi split phải nêu rõ nó ước lượng khả năng tổng quát hóa đến encounter, patient, thời kỳ hay site nào. Validation/test không tham gia fit preprocessing hoặc chọn threshold cho estimate mà chúng được dùng để báo cáo. (Nguồn 30; 37; 13)

Các yêu cầu này giúp evaluation có thể kiểm toán hơn, nhưng không xác định intended use, sửa outcome/reference standard, đánh giá calibration, cân bằng clinical loss hay chứng minh utility. Snapshot đúng thời điểm vẫn có thể thiếu dữ liệu, sai ngữ nghĩa hoặc không đại diện. Evidence phải được đọc cùng thiết kế lấy mẫu, workflow và phạm vi áp dụng. (Nguồn 30; 32; 37)

Trong biên bản review, Linh nhận phần tái dựng cohort manifest và chuẩn hóa partition. Huy chịu trách nhiệm cùng team integration mô tả availability field và latency cho từng source. Lan sẽ góp ý về moment of action nếu nhóm xác định được intended use cụ thể. Sơn giữ nhiệm vụ ghép các giới hạn ấy vào feature contract và đảm bảo model comparison chỉ bắt đầu sau khi protocol được chốt.

Tôi ghi dưới đường $t_0$ ba câu hỏi cho mỗi feature: nó biểu diễn gì, sẵn có khi nào, và được phép dùng cho quyết định nào? Mỗi row cũng cần follow-up đủ cho label, còn split phải khớp population mục tiêu.

Chúng tôi chưa chọn endpoint, model, population, threshold hay deployment policy. Không ai được phép đọc con số hư cấu vừa xóa khỏi slide như kết quả lâm sàng. Nhưng nhóm đã xác định một điều kiện cần để bước tiếp: dấu thời gian phải thuộc về nguồn dữ liệu và workflow, không phải chỉ thuộc về file export.

Linh tạo một nhánh mới cho snapshot builder và gọi nó là “as-of contract”. Cô sẽ bắt đầu bằng một baseline đơn giản trên feature matrix được dựng lại, kèm manifest có thể tái lập. Khi tương lai đã bị chặn khỏi dữ liệu, câu hỏi tiếp theo là một baseline tuyến tính có thể chỉ ra cấu trúc gì mà một model phức tạp dễ che khuất.

## Tài liệu tham khảo

- **[13]** HL7 FHIR Release 4, version 4.0.1: Patient https://hl7.org/fhir/R4/patient.html (Scope and Usage); Encounter https://hl7.org/fhir/R4/encounter.html §§8.11.1–8.11.2; Observation https://hl7.org/fhir/R4/observation-definitions.html elements effective[x], issued, encounter, dataAbsentReason and value[x] (retrieved 2026-12-12). Normative/version-specific FHIR resource definitions for patient identity, encounter context/lifecycle, observation time and result availability, and one representation for missing expected value. Resource semantics do not guarantee source completeness, clinical validity or population of optional elements. (nguồn).
- **[30]** Moons KGM, Wolff RF, Riley RD, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. doi:10.1136/bmj-2024-082505. https://www.bmj.com/content/388/bmj-2024-082505 (retrieved 2026-12-12), Abstract, Step 1: Specify the intended purpose, and applicability discussion. Updated tool for assessing model development quality and evaluation risk of bias/applicability. Defines participant/data source, predictor, outcome and analysis domains and recommends intended-purpose framing with PICOTS. It is an appraisal tool and does not certify clinical utility or safety. (nguồn).
- **[32]** Wolff RF, Moons KGM, Riley RD, et al. PROBAST: A Tool to Assess the Risk of Bias and Applicability of Prediction Model Studies. Ann Intern Med. 2019;170(1):51–58. doi:10.7326/M18-1376. Explanation and Elaboration: https://www.probast.org/wp-content/uploads/2020/02/aime201901010-m181377.pdf (retrieved 2026-12-12), Outcome domain, pp. 9–12 of PDF. Explains outcome/reference standard options including single measure, composite outcome and expert consensus, and how outcome classification error may bias model estimates and performance. PROBAST+AI is the later updated tool. (nguồn).
- **[34]** Sherman E, Gurm H, Balis U, Owens S, Wiens J. Leveraging Clinical Time-Series Data for Prediction: A Cautionary Tale. arXiv:1811.12520. 2018. https://arxiv.org/abs/1811.12520 (retrieved 2026-12-12), §§1, 3.1–3.2, 4.1, 5. Preprint study using MIMIC-III mortality and hypokalemia tasks. Defines prediction time and horizon and demonstrates that outcome-dependent indexing can yield unrealistically optimistic evaluation in its specific tasks. Results are dataset- and protocol-specific and do not generalize as ASCLEPIUS benchmarks. (nguồn).
- **[35]** McHugh ML, et al. Survival Analysis. StatPearls. NCBI Bookshelf NBK560604. https://www.ncbi.nlm.nih.gov/books/NBK560604/ (retrieved 2026-12-12), Definition/Introduction and Censoring sections. Introductory medical overview of censoring as incomplete knowledge of event time/outcome at the end of observation and its implications. It does not prescribe a study-specific cohort policy or provide a full competing-risk treatment. (nguồn).
- **[37]** Riley RD, Archer L, Snell KIE, et al. Evaluation of clinical prediction models (part 1): from development to external validation. BMJ. 2024;384:e074819. doi:10.1136/bmj-2023-074819. https://www.bmj.com/content/384/bmj-2023-074819.full.txt (retrieved 2026-12-12), validation and temporal validation sections. Methodological guidance describing internal, temporal and external validation and the different questions they address. Warns against repeatedly trying partitions until a satisfactory estimate appears. Split choice must match the intended target population and use. (nguồn).
- **[40]** Rouzrokh P, Khosravi B, Faghani S, et al. Mitigating Bias in Radiology Machine Learning: 1. Data Handling. Radiol Artif Intell. 2022;4(5):e210290. doi:10.1148/ryai.210290. https://pmc.ncbi.nlm.nih.gov/articles/PMC9533091/ (retrieved 2026-12-12), § Step 3: Data Splitting, Leakage between Datasets. Radiology-focused methodological review explaining that repeated images or studies from the same patient across training and test splits can cause leakage and recommending patient-level separation. The article notes that principles may apply to other data types while the appropriate grouping depends on data structure and evaluation target. (nguồn).
- **[56]** Output from running the local experiment output with CPython 3.11.15 and the standard library on 12 handcrafted synthetic encounters. The fixed pre-index rule yields TP=4, FP=2, FN=2, TN=4. A prohibited post-index reconciliation field constructed from the synthetic target yields perfect counts by construction and is rejected for all 12 rows by the availability audit. This observes deterministic fixture behavior only. It is not trained-model, patient, clinical-performance, calibration, uncertainty, fairness or utility evidence. (quan sát cục bộ từ thí nghiệm).
- **[57]** Twelve invented encounter rows, an invented pre-index signal, an invented seven-day target and an invented reconciliation field available only on days 8–10. The reconciliation value deliberately encodes the target to demonstrate prohibited target leakage. The fixture is educational and does not represent patients, a clinical workflow or ASCLEPIUS data. (mô phỏng).
