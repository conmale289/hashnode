---
title: "Chương 2: Bệnh nhân không phải một hàng trong cơ sở dữ liệu"
datePublished: 2026-12-15T04:47:07.677Z
cuid: cmxo7zgzx000002kwgp0sc1gt
slug: predictive-healthcare-ch002
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Buổi làm việc tiếp theo của chúng tôi bắt đầu bằng một tệp CSV.

Minh mở nó trên màn hình phòng họp. Cậu đã chuẩn bị bảng này để hỗ trợ việc kiểm tra timestamp mà tôi giao hôm trước. Mỗi dòng có một `patient_id`; bên phải là những cột như encounter gần nhất, giá trị sinh hiệu gần nhất, số lần xét nghiệm, có ghi nhận thuốc hay không, và vài thông tin tóm tắt khác.

— Em làm bản này cho dễ đưa vào model — Minh nói. — Mỗi bệnh nhân một dòng. Khi mình chốt được timestamp, em sẽ lọc lại feature.

Tôi kéo ghế lại gần màn hình. Bảng trông gọn, dễ đọc. Nhưng tôi không nhìn thấy người bệnh qua một hàng. Tôi chỉ thấy kết quả của một phép biến đổi mà ta chưa biết đã giữ lại những gì, gộp những gì, và bỏ những gì.

Lan ngồi đối diện, lật sang bản in của một dòng tổng hợp. Chị không đọc giá trị rồi đoán tình trạng. Chị nhìn các nhãn cột.

— Dòng này thuộc encounter nào?

Minh chỉ vào `last_encounter_id`.

— Encounter gần nhất của bệnh nhân.

— Vậy các số ở bên trái cũng chỉ từ encounter đó?

Minh nhìn lại bảng.

— Không hẳn. Một số cột là toàn bộ lịch sử, vài cột em lấy bản ghi mới nhất, còn số lần xét nghiệm thì cộng trên các encounter.

Lan đặt tờ giấy xuống.

— Thế thì “một dòng của bệnh nhân” đang nói về nhiều giai đoạn khác nhau.

Minh không phản bác. Cậu chỉ mở notebook để tìm các phép tổng hợp. Một số cột đúng là “latest”; một số là trung bình; vài cột là số đếm. Không có quy tắc nào được ghi ngay cạnh đầu ra.

— Mình đừng kết luận bảng sai — tôi nói. — Một hàng tổng hợp có thể hữu ích cho một câu hỏi cụ thể. Nhưng trước khi gọi nó là bệnh nhân, mình cần biết mỗi ô đại diện cho khoảng thời gian và loại record nào.

Tôi quay sang bảng trắng, vẽ một ô lớn ghi “Patient”. Từ đó tôi vẽ hai nhánh “Encounter”, rồi dưới mỗi nhánh là nhiều “Observation”, “Report”, “Medication record” và “Note”.

— Đây không phải một hàng tự nhiên trong thế giới — tôi nói. — Đây là một góc nhìn được dựng từ nhiều record. Nếu mình không biết các mối liên kết, có thể gộp lịch sử của nhiều encounter thành một con số mà không còn nhớ nó đến từ đâu.

Minh xoay laptop về phía tôi.

— Vậy mình dựng patient trajectory trước?

— Ừ. Một ví dụ tổng hợp thôi. Không diễn giải lâm sàng. Mình chỉ cần thấy patient, encounter, event và prediction example là bốn thứ khác nhau.

## Hồ sơ là những thực thể và mối liên kết

Tôi bắt đầu bằng một phân biệt đơn giản: **entity** là đối tượng được nhận diện; **record** là một mẩu thông tin hoặc một sự kiện được ghi; **relationship** cho biết record ấy gắn với đối tượng hay ngữ cảnh nào. Trong bài toán của chúng tôi, `Patient` có thể đại diện cho một định danh người bệnh; `Encounter` đại diện cho một lần tương tác hay một giai đoạn dịch vụ được mô tả; `Observation` ghi một phép đo hoặc đánh giá; `DiagnosticReport` có thể tổ chức kết quả cùng bối cảnh; medication records mô tả những loại sự kiện thuốc khác nhau; còn note hay document reference đưa thêm nội dung hoặc liên kết đến tài liệu.

Trong HL7 FHIR R4, `Patient` tập trung vào thông tin “ai” của người bệnh và hỗ trợ các nhu cầu hành chính liên quan. Bản thân Patient resource không phải toàn bộ diễn tiến lâm sàng. `Encounter` mô tả một tương tác mà dịch vụ được cung cấp hoặc tình trạng sức khỏe được đánh giá; chuẩn cũng thừa nhận ranh giới encounter có thể khác theo cách tổ chức và hệ thống. Vì vậy, không thể suy ra rằng mỗi lần nhập viện trong mọi cơ sở luôn được biểu diễn bằng đúng một encounter theo cùng một quy tắc.

`Observation` là một loại record thích hợp cho phép đo hoặc đánh giá tại một thời điểm hoặc trong một khoảng thời gian, có thể là sinh hiệu hoặc kết quả xét nghiệm; nó cũng có thể chứa một giá trị đơn hoặc thành phần nhóm. Mốc mà nội dung mô tả không tự nó cho biết record trở nên khả dụng cho pipeline khi nào; ý nghĩa của availability và system time vẫn cần được xác minh ở Chương 3. Nhưng không phải mọi dữ liệu lâm sàng đều là Observation. `DiagnosticReport` có thể gom bối cảnh, các kết quả nguyên tử, hình ảnh hoặc diễn giải; nó có thể tham chiếu tới các Observation cho từng kết quả. Report và các result liên quan vì thế không nhất thiết là cùng một record hay có cùng mức chi tiết.

Điểm quan trọng với người xây dựng mô hình là quan hệ này có thể là một-nhiều. Một người bệnh có thể có nhiều encounter; một encounter có thể có nhiều observations; một report có thể liên kết đến nhiều kết quả. FHIR cho ta một mô hình trao đổi có thể giúp đặt tên cho các khái niệm ấy, nhưng nó không chứng minh hệ thống PROMETHEUS hư cấu đang lưu dữ liệu như vậy, cũng không quy định cấu trúc cụ thể của mọi bảng tại một bệnh viện. Huy cần kiểm tra data contract và mapping của hệ thống thực tế trước khi gán ý nghĩa cho tên trường.

Để hình dung, hãy dùng các mối liên kết khái niệm sau:

```text
Patient
  └── Encounter
        ├── Observation
        ├── DiagnosticReport
        │     └── Observation result(s)
        ├── MedicationRequest
        │     └── MedicationAdministration event(s), if recorded
        └── Composition / DocumentReference / Note
```

Sơ đồ này không phải một schema SQL bắt buộc. Nó chỉ nhắc rằng record types khác nhau có thể liên kết với nhau nhưng không thể thay thế lẫn nhau. Một observation có thể là thành phần của một report; một medication request có thể dẫn đến hoặc không dẫn đến administration; một tài liệu có thể được tham chiếu thay vì nhúng nguyên văn vào record đang xem.

Tôi viết thêm vào dưới sơ đồ: “record ≠ patient; encounter ≠ patient; prediction example ≠ patient”.

Đó là điều Minh cần để ý khi chuẩn bị feature matrix. Nếu mỗi `patient_id` chỉ còn một dòng, dòng đó chưa nói cho ta biết model đang dự báo ở encounter nào, tại landmark nào, hay từ tập sự kiện nào. Để trả lời, ta phải giữ mối liên kết qua các record trước khi quyết định cách tổng hợp.

## Một tên thuốc không phải một sự kiện thuốc

Hương chưa tham gia buổi họp, nhưng bảng của Minh có một cột `medication_flag`. Tôi hỏi cột ấy được tạo ra từ đâu.

— Có medication record trong lịch sử thì đánh một — Minh đáp.

— Record đó là order, dispense, administration hay statement? — tôi hỏi.

Minh tìm trong notebook. Cột cờ được dựng từ một bảng có tên chung là `medication_events`.

— Em cần kiểm tra lại mapping.

Đó là câu trả lời đúng. “Medication record” là một nhãn rộng. Trong FHIR R4, `MedicationRequest` biểu diễn một yêu cầu hoặc order liên quan đến thuốc; chỉ có request không chứng minh thuốc đã được dùng. `MedicationAdministration` biểu diễn một sự kiện administration và là loại resource khác. Trạng thái và chi tiết của record cụ thể vẫn cần được đọc; không nên biến mọi bản ghi liên quan đến medication thành cùng một dấu hiệu nhị phân về việc người bệnh đã nhận thuốc.

Với mục tiêu dự báo, sự khác nhau ấy quan trọng theo hai cách. Thứ nhất, phép tổng hợp có thể sai nghĩa nếu một đơn được coi như đã thực hiện. Thứ hai, ngay cả khi hai record cùng mô tả một liệu pháp, thứ tự và mối liên kết của chúng với encounter có thể khác. Chúng ta chưa biết một hệ thống nào ghi nhận được đầy đủ các trạng thái đó. Đây là lý do cần từ điển dữ liệu và mapping, không phải bằng chứng rằng bảng của Minh đã sai.

Ghi chú lâm sàng cũng có thể xuất hiện dưới dạng document hoặc như nội dung trong cấu trúc tài liệu. Trong FHIR, `Composition` mô tả cách tập hợp các resource thành một clinical document có ngữ cảnh; `DocumentReference` có thể lập chỉ mục hoặc trỏ tới tài liệu như note hay đối tượng lưu trữ khác. Một reference không đồng nghĩa với toàn bộ phần thân văn bản, và provenance của record tham chiếu có thể khác nguồn tài liệu được trỏ tới.

Tôi gạch bỏ ý định thêm một cột `has_note` ngay lập tức.

— Mình có thể tạo feature kiểu đó sau — tôi nói — nhưng trước hết phải biết nó có nghĩa gì. Có note được tham chiếu? Có note đầy đủ? Có note nào trong encounter này hay trong toàn bộ hồ sơ? Nếu không trả lời, một con số 0 hoặc 1 sẽ làm phần còn lại của pipeline tưởng rằng dữ liệu thống nhất hơn thực tế.

Lan nhìn bảng trắng.

— Và dù có note, nội dung của nó không tự nói cho model biết điều gì nên làm.

— Đúng — tôi đáp. — Resource cho mình cấu trúc và quan hệ. Ý nghĩa của feature còn phụ thuộc câu hỏi nghiên cứu, nguồn, thời gian và cách mình xử lý nó.

Chúng tôi không cố diễn giải bất kỳ giá trị giả định nào thành lời khuyên chăm sóc. Mục tiêu của ví dụ ở đây chỉ là cho thấy rằng các loại record khác nhau có thể cùng xuất hiện dưới một patient identifier nhưng vẫn mang vai trò khác nhau.

## Từ hồ sơ dọc đến một patient trajectory

Tôi mở một bảng mới và đặt nhãn “dữ liệu tổng hợp — ví dụ cấu trúc”. Không có tên bệnh, không có chẩn đoán, không có ngưỡng, và các con số chỉ dùng để theo dõi quan hệ giữa record.

| Patient ID | Encounter ID | Record ID | Record kind | Synthetic value/content | Unit or note |
|---|---|---|---|---|---|
| SYN-P001 | SYN-E01 | SYN-O01 | Observation | 12 | arbitrary units |
| SYN-P001 | SYN-E01 | SYN-O02 | Observation | 15 | arbitrary units |
| SYN-P001 | SYN-E01 | SYN-L01 | Laboratory result | 3 | arbitrary units |
| SYN-P001 | SYN-E01 | SYN-L02 | Laboratory result | 4 | arbitrary units |
| SYN-P001 | SYN-E02 | SYN-O03 | Observation | 11 | arbitrary units |

Tất cả ID và giá trị trong bảng này đều được tạo cho ví dụ giáo dục; chúng không phải người bệnh hay xét nghiệm thật. Hai encounter minh họa rằng cùng một patient ID có thể gắn với nhiều episode. Các nhánh về thuốc và tài liệu trong sơ đồ ở trên chỉ minh họa các khái niệm. Chúng không nằm trong ví dụ phép join ở phần sau.

Ở dạng dọc, ta giữ được việc `SYN-P001` có nhiều encounter và nhiều record. Nếu chỉ nhìn một patient row, ta phải chọn một phép tổng hợp và chấp nhận những gì phép đó bỏ đi. Bảng này chỉ nhằm làm rõ định danh và liên kết; các giá trị của nó không có ý nghĩa lâm sàng.



Ta có thể viết hồ sơ lịch sử của patient \\(\\kern0pt p\\) như một tập record có liên kết:

$$
R\_p = \\{r\_1, r\_2, \\ldots, r\_n\\}.
$$

Một phép flattening tạo ra feature row bằng một phép biến đổi:

$$
z\_p = A(R\_p),
$$

trong đó \\(\\kern0pt A\\) có thể lấy giá trị mới nhất, trung bình, lớn nhất, số lượng record, hoặc một quy tắc khác. Nếu \\(\\kern0pt A\\) không giữ đầy đủ các record, thì nhiều lịch sử khác nhau có thể ánh xạ thành cùng \\(\\kern0pt z\_p\\). Khi đó ta không thể đảo ngược hàng tổng hợp để biết thứ tự hay episode nào đã tạo nên giá trị. Đây không phải lời kết tội mọi bảng tóm tắt: phép gộp có thể phù hợp nếu câu hỏi, khoảng thời gian, quy tắc, đơn vị và ý nghĩa được xác định rõ.

Một hàng duy nhất cũng có thể trộn các mốc: `last_encounter_id` từ lần gần nhất, `mean_observation` từ nhiều episode, `has_medication` từ toàn bộ lịch sử, và `lab_count` cộng từ mọi lần xét nghiệm. Khi đó các ô trong cùng một hàng không nhất thiết mô tả cùng giai đoạn. Một bộ dữ liệu mô hình hóa vẫn có thể chọn cách tổng hợp như vậy, nhưng cần ghi rõ vì sao và tránh gọi nó là bản sao trung tính của người bệnh.

## Vì sao join có thể nhân số hàng

Minh hỏi liệu bảng tổng hợp có thể được xây dựng lại từ các bảng con hay không. Có thể, nhưng phép join cần tuân theo cardinality — số record ở mỗi phía có thể khớp với record phía kia.

Để bàn về cardinality, tôi phác trên bảng một bộ dữ liệu minh họa: `SYN-E01` có hai observation (`SYN-O01`, `SYN-O02`) và hai kết quả xét nghiệm (`SYN-L01`, `SYN-L02`). Ghép trực tiếp hai tập con theo encounter tạo bốn cặp: mỗi observation đi với mỗi kết quả. Ở `SYN-E02`, còn một observation (`SYN-O03`) nhưng không có kết quả xét nghiệm tương ứng, nên phép left join giữ lại một dòng với phía kết quả rỗng. Tổng cộng là năm dòng join. Đó là phép nhân cardinality trong đúng ví dụ này; năm dòng không đồng nghĩa với năm phép đo độc lập hay năm prediction examples.

## EHR, EMR và sự khiêm tốn về từ vựng

Trong cuốn sách này, tôi dùng “EHR” như một quy ước biên tập cho môi trường dữ liệu dọc; tôi chỉ dùng “EMR” khi nêu tên gọi của một tổ chức. Quy ước ấy giúp tôi tránh dựng ra một khác biệt kỹ thuật không được xác định trong tài liệu dự án. Dù dùng tên nào, tên gọi tự nó không cho biết database schema, API, tính đầy đủ hay mức độ tương tác của một hệ thống.

FHIR R4 cũng cần được hiểu đúng phạm vi. Đó là một chuẩn trao đổi tài nguyên có phiên bản, cung cấp mô hình và ranh giới resource. Nó giúp ta nói rõ một Observation khác DiagnosticReport hay MedicationRequest khác MedicationAdministration. Nhưng khi Huy nhìn vào PROMETHEUS, anh vẫn cần biết nguồn dữ liệu đang sử dụng bảng nào, API nào, quy tắc định danh nào, và chuyển đổi tại ranh giới tích hợp ra sao. Chuẩn trao đổi không thay thế data contract của hệ thống cụ thể.

Tôi hỏi Huy:

— Nếu cùng một loại observation được đọc qua hai API khác nhau, em có giả định chúng dùng cùng cấu trúc không?

— Không — anh trả lời. — FHIR cho mình một mô hình trao đổi. Muốn biết hệ thống đang expose gì, phải xem implementation guide, mapping và provenance của nguồn đó.

Đó là phần chúng tôi còn thiếu. Bảng của Minh là artifact hư cấu trong cuộc điều tra; nó chưa chứng minh bất cứ mapping nào, và không đại diện cho một EHR có thật.

## Patient row không phải prediction example

Tôi quay lại PC001 trên màn hình. Hợp đồng dự thảo đặt một đơn vị nghiên cứu là một bệnh nhân tại mỗi landmark theo giờ, nếu đủ điều kiện. Nhưng hợp đồng chưa được kiểm tra với dataset, cohort hay clinical reviewer. Tôi không muốn để câu “mỗi bệnh nhân một dòng” lặng lẽ thay thế đơn vị đó.

Một **patient row** có thể là profile hay bản tóm tắt toàn lịch sử. Một **encounter row** đại diện cho một episode được xác định theo quy tắc hệ thống hoặc nghiên cứu. Một **prediction example** là đầu vào và nhãn được tạo cho một mục tiêu cụ thể tại một thời điểm cụ thể. Với dự thảo PC001, mỗi example tiềm năng sẽ gắn với patient và landmark; các event sẽ phải liên kết về bệnh nhân, encounter, record type và thời gian theo quy tắc được định nghĩa sau này.

Tôi chưa viết code để sinh landmark rows. Chúng tôi chưa có dataset nào được chọn, và vẫn chưa biết local data model sẽ cung cấp đủ thông tin nào. Điều có thể quyết định trong buổi họp này nhỏ hơn: giữ mô hình dữ liệu dọc như nguồn khái niệm; không vội biến nó thành một hàng vĩnh viễn; khi làm feature, cần chỉ rõ đơn vị dự báo và quy tắc tổng hợp theo cửa sổ.

Lan gõ ngón tay lên hai encounter trong sơ đồ.

— Nếu hai record có cùng con số nhưng thuộc hai encounter khác nhau, bảng tóm tắt có thể làm mất ngữ cảnh. Nhưng mình cũng không thể chỉ nhìn thứ tự trong bảng rồi nói có ý nghĩa lâm sàng gì.

— Chính xác — tôi nói. — Mình giữ cấu trúc trước. Ý nghĩa lâm sàng phải đến từ định nghĩa, nguồn và đánh giá phù hợp, không phải do mình đặt một cột cạnh một cột khác.

Minh đổi cột `patient_id` thành khóa đầu tiên trong sơ đồ, rồi thêm `encounter_id` và `record_id` trong bản thiết kế. Cậu đánh dấu cột `has_medication` để xem lại, thay vì giữ như một feature đã rõ nghĩa.

Huy chỉ vào phần timestamp.

— Còn các giờ này thì sao? Một record có thể có thời điểm đo, thời điểm nhập, thời điểm hệ thống nhận.

— Ghi lại các trường riêng — tôi nói. — Đừng gộp chúng dưới một nhãn “time”. Mình cần biết record là gì và nối với đâu trước; sau đó mới kiểm tra mỗi mốc có ý nghĩa nào.

Cuộc họp kết thúc với một sơ đồ nhiều nhánh hơn bảng CSV. Minh có một cấu trúc để truy ngược mỗi feature về record và encounter. Lan đã nhắc chúng tôi không gán ý nghĩa lâm sàng chỉ từ những con số giả định. Huy bắt đầu liệt kê các trường thời gian cần xác minh, nhưng chưa xác nhận semantics của trường nào.

Trên bảng, mỗi bệnh nhân không còn là một hàng. Đó là một tập hợp các encounter và record có liên hệ — và những liên hệ ấy là phần dữ liệu mà phép tổng hợp phải giải thích trước khi nó có thể xóa chúng đi.

