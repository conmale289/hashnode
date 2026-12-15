---
title: "Chương 02. Bệnh án không phải một bảng tính"
datePublished: 2026-12-15T08:38:47.515Z
cuid: cmxog9e71000002ozc4eg7zng
slug: ch-ng-02-b-nh-n-kh-ng-ph-i-m-t-b-ng-t-nh
tags: artificial-intelligence, machine-learning, healthcare

---

Cuối tháng Tám, Minh vẫn chưa gửi cho tôi trace của AI Scribe. Tôi không hỏi cậu mỗi buổi sáng. Việc điều tra cần được làm cẩn thận hơn tốc độ mà một ô trạng thái sprint có thể thể hiện. Trong lúc chờ, Huy đặt lên bàn tôi một tệp JSON.

— Em dựng một luồng FHIR R4 nhỏ để thử hợp đồng ingest — cậu nói. — Chỉ là dữ liệu tổng hợp. Nhưng khi em flatten ra bảng cho Minh thử feature extraction, em không chắc mình giữ được đủ ngữ nghĩa.

Tôi xoay màn hình về phía mình. Huy đã chuẩn bị một `Patient`, một `Encounter` và vài `Observation`. Dữ liệu không đến từ bệnh viện hay bệnh nhân thật. Các identifier, thời gian và giá trị đều được tạo cho buổi rà soát này.

— Tốt — tôi nói. — Vậy ta có thể xem cấu trúc mà không nhầm nó với một hồ sơ thật. Em đang định flatten thế nào?

Huy mở bảng. Mỗi dòng là một patient. Cột là tuổi, chẩn đoán, nhịp tim mới nhất, nhiệt độ mới nhất, thuốc hiện tại và một vài biến nhị phân.

— Dùng cho model thì đơn giản hơn — cậu nói. — Nhưng mất mấy bản ghi có nhiều thời điểm. Em cũng chưa biết nên giữ thời điểm đo hay thời điểm nhận kết quả.

Đó là câu hỏi kiến trúc, không phải định dạng. Một giá trị trong hồ sơ thường đi cùng thời điểm, nguồn, đơn vị, người ghi, encounter và trạng thái. Nếu ta bỏ các quan hệ ấy khi tạo bảng, những mô hình phía sau không thể khôi phục chắc chắn điều đã bị bỏ. Data pipeline có thể cho ra một ma trận sạch về hình thức mà đã sai ngay từ biểu diễn.

![Nguồn EHR đi qua chuẩn hóa, provenance và workflow.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/68d6f997-a483-432a-ae8b-ed12194a0851.png align="center")

*Hình 2. Pipeline từ hồ sơ điện tử đến dữ liệu có ngữ cảnh.*

## Hồ sơ điện tử là một hành trình, không phải một ảnh chụp

Các thuật ngữ EMR và EHR thường được giải thích bằng phạm vi của hồ sơ. Một cách diễn giải phổ biến xem EMR như hồ sơ của một cơ sở hoặc phòng khám, còn EHR hướng tới bức tranh rộng hơn, có thể theo người bệnh qua nhiều tổ chức. Cơ quan ONC của Hoa Kỳ cũng nói các thuật ngữ đôi khi được dùng thay thế nhau. Vì vậy, tôi không dùng từ viết tắt để đoán kiến trúc của một sản phẩm. Tôi hỏi dữ liệu được tạo ở đâu, ai chịu trách nhiệm, nó có thể đi qua hệ thống nào và điều gì giữ được ý nghĩa khi được trao đổi. (Nguồn 25)

Một hồ sơ điện tử có thể chứa demographic data, diagnoses, problem lists, medication records, orders, laboratory results, vital signs, reports, notes, images và dữ liệu do người bệnh tạo. Một phần có cấu trúc như code hoặc số đo. Một phần là văn bản tự do. Một phần là hình ảnh, waveform hoặc tài liệu đính kèm. Các loại dữ liệu này có cách thu thập, lưu trữ và giới hạn truy cập khác nhau, nên việc gom chúng vào một schema phân tích đòi hỏi nhiều bước xử lý. (Nguồn 12)

Huy trỏ vào cột `heart_rate`.

— Cột này là giá trị nào nếu trong ngày có mười lần đo?

— Hiện tại em lấy lần cuối.

— Cuối theo giờ lâm sàng, giờ server nhận, hay thứ tự file đến?

Huy dừng chuột trên tiêu đề cột. Câu hỏi khiến lựa chọn tưởng như vô hại bỗng lộ ra một quy tắc ẩn. “Giá trị cuối cùng” chỉ có nghĩa khi biết thứ tự đang dùng để xác định cuối cùng. Bản ghi nhập muộn có thể mô tả một sự kiện đã xảy ra trước đó. Bản sửa có thể đến sau bản gốc nhưng nói về cùng một observation. Một thiết bị có thể mang giờ địa phương, còn dịch vụ ingest ghi thời gian tiếp nhận theo UTC. Bảng phẳng thường cất một con số nhưng không cho biết nó được chọn bằng quy tắc nào.

Trong nghiên cứu, người ta có thể dựng một snapshot tại thời điểm dự báo. Khi đó phải phân biệt thời điểm sự kiện với thời điểm mà hệ thống có thể biết sự kiện ấy. Đây là khác biệt quan trọng để tránh dùng nhầm dữ liệu chỉ xuất hiện sau mốc dự báo. Phần này chưa xây một mô hình dự báo, nhưng hợp đồng dữ liệu phải lưu đủ thông tin để câu hỏi đó có thể được trả lời.

## Resource, reference và ngữ nghĩa trao đổi

FHIR R4 là một chuẩn HL7 cho trao đổi dữ liệu y tế. Phiên bản R4.0.1 tổ chức thông tin thành các resource có kiểu và cấu trúc đã định nghĩa. Một resource có thể tham chiếu resource khác, do đó một Bundle thường được hiểu tốt hơn như một tập đối tượng có liên kết thay vì một tập JSON độc lập. FHIR R4 có cả thành phần normative và trial-use, nên cần xác định rõ phiên bản và trạng thái phần đặc tả đang dùng. (Nguồn 28)

Trong ví dụ của Huy, `Patient` đại diện đối tượng người bệnh trong phạm vi resource, `Encounter` mô tả một lần tương tác chăm sóc, còn `Observation` biểu diễn một phép đo hoặc assertion đơn giản về một subject. Một Observation có thể trỏ về patient và encounter liên quan. Các resource khác như `DiagnosticReport` có thể cung cấp bối cảnh hoặc kết quả tổng hợp liên quan tới các observations. Quan hệ này hữu ích vì giá trị đo đơn lẻ thường không đủ để giải thích hoàn cảnh tạo ra nó. (Nguồn 13; 29)

Tôi viết lên bảng một chuỗi:

```text
Patient ← Encounter ← Observation
                       ├─ code
                       ├─ value + unit
                       ├─ effective time
                       └─ issued time
```

Các mũi tên trong hình chỉ quan hệ tham chiếu khái niệm, không phải cú pháp JSON đầy đủ. Hợp đồng thực tế còn phụ thuộc cardinality, datatype, profile và implementation guide được chọn. Một Bundle có thể parse thành công mà vẫn có reference không phân giải được, code không hợp binding hoặc semantics cục bộ bị ánh xạ thiếu. Tính hợp lệ cú pháp chỉ trả lời một phần câu hỏi. (Nguồn 13; 16)

Tôi chọn một Observation tổng hợp để phân tích thời gian. `effective[x]` biểu diễn thời điểm hoặc khoảng thời gian mà observation có hiệu lực. `issued` là thời điểm phiên bản kết quả được ban hành. Một xét nghiệm được thu thập vào buổi sáng nhưng được xác nhận sau đó có thể có các mốc này khác nhau. Tùy resource và quy trình, còn có thời điểm nhận vào kho dữ liệu, thời điểm sửa và thời điểm người dùng nhìn thấy. Vì vậy, không nên thay mọi timestamp bằng một cột `date` duy nhất. (Nguồn 13)

— Nếu model chỉ nhìn dữ liệu tính tới 10 giờ sáng thì kết quả được ban hành lúc 11 giờ có được dùng không? — Minh hỏi.

— Câu trả lời phụ thuộc vào mục tiêu, luồng công việc và thời điểm hệ thống thực sự có thể truy cập kết quả — tôi nói. — Nếu dự báo được tạo lúc 10 giờ, dữ liệu đến lúc 11 giờ là tương lai đối với lần dự báo đó, cho dù observation nói về mẫu lấy lúc 9 giờ.

Đây là một cách để phân biệt event time và availability time. Cả hai có thể quan trọng nhưng trả lời hai câu hỏi khác nhau. Một mô hình hồi cứu có thể vô tình dùng thông tin tương lai nếu cohort được tạo theo thời gian sự kiện mà bỏ qua thời điểm dữ liệu trở nên sẵn có. Phép kiểm phải ghi rõ index time và quy tắc inclusion trước khi feature được tính.

## Chuỗi hiển thị không phải định danh

Huy mở trường `code` trong Observation. Trong dữ liệu healthcare, một code không nên được đọc như một con số tự đủ nghĩa. Thông thường ta cần biết code thuộc hệ thống mã nào, phiên bản nào nếu có, nhãn hiển thị là gì và value được đo theo đơn vị nào. Trong FHIR, các kiểu dữ liệu coding cho phép biểu diễn system, code, version và display. Display giúp người đọc, còn cặp namespace và code cung cấp định danh ổn định hơn chuỗi chữ đơn lẻ. (Nguồn 26)

— Nếu hai hệ thống cùng ghi “glucose”, có thể join theo tên này không? — Huy hỏi.

— Chưa. Trước tiên cần biết chúng đang nói cùng phép đo nào, trên loại mẫu nào, theo phương pháp nào, và value có cùng đơn vị không.

Trong FHIR, `CodeSystem` mô tả các code và ý nghĩa của chúng. `ValueSet` chọn những code được phép hoặc thích hợp cho một ngữ cảnh cụ thể. Hai display string có thể giống nhau nhưng trỏ tới code khác, hoặc hai nhãn khác nhau có thể biểu diễn concept tương đương trong những hệ thống mã khác nhau. Mapping giữa chúng cần có quy tắc, phiên bản và mức chắc chắn được ghi lại. (Nguồn 26)

Các terminology phục vụ những mục đích khác nhau. SNOMED CT tổ chức clinical meaning qua concepts, descriptions và relationships. LOINC tập trung vào định danh observations, phép đo và tài liệu. ICD chủ yếu là một họ classification phục vụ phân loại và báo cáo theo phiên bản cụ thể. Chúng không thay thế nhau theo kiểu một mã duy nhất bao trùm mọi yêu cầu. Chọn code system phụ thuộc vào loại thông tin, workflow, phiên bản và điều kiện sử dụng. (Nguồn 17; 18; 19)

Ví dụ, câu chữ “glucose” không cho biết đó là xét nghiệm nào, mẫu lấy từ đâu, giá trị bằng đơn vị gì hoặc được đo lúc nào. Một record có thể mang code cho loại quan sát, value cùng đơn vị, thời điểm hiệu lực và tham chiếu encounter. Nếu chuyển nó thành cột có tên `glucose`, các phân biệt này sẽ biến mất trừ khi chúng được giữ ở những cột hoặc quan hệ khác. Đây không phải vấn đề làm đẹp schema. Nếu mục tiêu học là dự báo hoặc phân tích xu hướng, loại mẫu, thời điểm và đơn vị có thể làm thay đổi ý nghĩa của feature.

FHIR profile và implementation guide có thể đặt thêm ràng buộc cho một bối cảnh cụ thể. Profile có thể yêu cầu trường, giới hạn cardinality, binding hoặc invariant phù hợp. Nó giúp các hệ thống phối hợp theo một contract cụ thể, nhưng không tự chứng minh code được ánh xạ đúng hay nội dung lâm sàng đúng. Cũng vậy, hai payload tuân theo cùng một resource type vẫn có thể khác workflow hoặc cách dùng terminology. (Nguồn 16)

## Chất lượng dữ liệu là câu hỏi về mục đích

Tôi không hỏi Huy “dữ liệu này sạch chưa?”. Tôi yêu cầu cậu chỉ ra mỗi kiểm tra sẽ bảo vệ quyết định nào. Một trường thiếu có thể không ảnh hưởng phân tích này nhưng phá hỏng phân tích khác. Một value nằm ngoài miền thường gặp có thể là lỗi đơn vị, nhưng cũng có thể là một quan sát thực. Không có ngưỡng phổ quát cho mọi dataset, population và intended use.

Một tổng quan về đánh giá chất lượng EHR cho mục đích tái sử dụng nghiên cứu mô tả các chiều như completeness, correctness, concordance, plausibility và currency, cùng những phương pháp đánh giá khác nhau. Đây là một khung để đặt câu hỏi, không phải một chứng nhận. Completeness hỏi dữ liệu cần thiết có hiện diện không. Correctness hỏi giá trị có phù hợp nguồn tham chiếu không. Concordance xét độ đồng thuận giữa nguồn hoặc phần tử. Plausibility xem giá trị có hợp lý theo quy tắc đã xác định không. Currency xét dữ liệu có phù hợp với thời điểm sử dụng không. Một phép kiểm có thể phát hiện bất thường nhưng vẫn cần người hiểu workflow để giải thích chúng. (Nguồn 20)

Huy thêm cột `data_quality_status` vào bảng. Tôi hỏi cậu nó có nghĩa gì.

— Tạm thời là cờ pass/fail.

— Pass qua kiểm tra nào?

Chúng tôi tách thành các kiểm tra cụ thể: thiếu reference, code không có system, đơn vị chưa chuẩn hóa, duplicate identifier, timestamp không có offset, trường bắt buộc vắng mặt theo profile, hoặc dữ liệu đến muộn hơn cutoff. Một cờ chung sẽ làm mờ nguyên nhân và khiến downstream không biết có nên loại bỏ, giữ lại hay yêu cầu review. Mỗi lỗi cần có mã, vị trí, mức ảnh hưởng và cách xử lý được định nghĩa.

Missingness cũng không chỉ là một ô trống. Nếu nhiệt độ chưa được đo, đó khác với thiết bị lỗi, dữ liệu không truyền về hoặc giá trị bị loại trong bước kiểm soát. Lý do thiếu có thể chứa thông tin về quy trình tạo dữ liệu. Trong EHR, việc một phép đo có được thực hiện hay không có thể phụ thuộc vào tình trạng, workflow hoặc quyết định của nhân viên y tế. Khái niệm informative missingness mô tả trường hợp cơ chế quan sát liên quan tới biến cần phân tích, nên missingness có thể mang thông tin và cũng có thể tạo sai lệch khi diễn giải. Điều này không có nghĩa là mọi missingness đều mang cùng một tín hiệu hoặc có thể được dùng như feature mà không cần xem xét. (Nguồn 14)

### Một phép làm phẳng nhỏ

Ngoài cảnh truyện, tôi chạy một fixture tổng hợp cục bộ để nhìn rõ việc làm phẳng. Fixture có bốn sự kiện cho một patient key giả: hai nhịp tim vào hai thời điểm khác nhau và hai bản ghi nhiệt độ thiếu với lý do khác nhau. Script tạo baseline một hàng mỗi bệnh nhân bằng cách giữ giá trị cuối cùng của mỗi loại observation. Đây là dữ liệu do tác giả tạo, không phải dữ liệu bệnh nhân hay FHIR Bundle thật.

Trong output thực thi, baseline còn nhịp tim cuối cùng là 96 và nhiệt độ `null`. Nó bỏ thời gian, đơn vị, nguồn và status. Hai lý do thiếu khác nhau vẫn được giữ trong danh sách sự kiện, nhưng cả hai đều trở thành `null` ở baseline. Quan sát này chỉ xác nhận hành vi của script trên fixture đã thiết kế. Nó không đánh giá dữ liệu EHR hay mô hình lâm sàng. (Nguồn 27)

Điều đáng chú ý không phải giá trị 96. Con số này được tạo thủ công và không có ý nghĩa y khoa. Điểm kiểm tra là baseline đã áp một quy tắc ngầm: với mỗi observation, giữ giá trị đến sau trong thứ tự danh sách. Vì thế, việc mất dữ liệu không bắt đầu khi model được huấn luyện. Nó xảy ra ngay ở bước đổi biểu diễn. Nếu bài toán cần trajectory, tóm tắt “lần cuối” có thể không đủ. Nếu muốn một snapshot, quy tắc snapshot phải nói rõ thời điểm cắt và cách xử lý late-arriving data.

## Provenance, consent và quyền sử dụng

Huy chọn đúng một resource trong fixture và hỏi liệu Provenance có giải quyết được độ tin cậy không. Trong FHIR R4, Provenance ghi lại hoạt động tạo, sửa, xóa hoặc ký một resource cùng các entity và agent liên quan. Nó có thể giúp truy tìm nguồn gốc, lịch sử và bối cảnh tạo resource. Nhưng chính tài liệu phân biệt hoạt động này với việc đánh giá chất lượng hay độ tin cậy của nội dung. Ghi được ai tạo ra một dữ kiện không chứng minh dữ kiện đó đúng. (Nguồn 21)

AuditEvent có phần giao với provenance nhưng thường ghi nhận sự kiện truy cập hoặc thao tác khi nó xảy ra. Việc chọn resource hay cơ chế nào cho audit phụ thuộc yêu cầu và implementation. Một pipeline AI có thể cần ghi model version, prompt/template version, input references, thời điểm xử lý, output version và ai review. Đây là các yêu cầu kiến trúc của ASCLEPIUS cần map vào tài nguyên và policy phù hợp, không thể giả định một resource tự ghi toàn bộ lịch sử cần thiết.

Consent là một câu hỏi khác. FHIR R4 có resource `Consent` để biểu diễn lựa chọn và policy context liên quan tới một tập hành động, actor, purpose hoặc khoảng thời gian. Resource này trong R4 ở trạng thái Trial Use. Việc có một `Consent` trong Bundle không tự chứng minh dữ liệu được phép dùng cho mọi mục đích AI. Cơ sở xử lý, quyền truy cập, mục đích sử dụng, policy của tổ chức và luật áp dụng phải được xác định trong bối cảnh cụ thể. (Nguồn 22)

Phương không có mặt trong buổi rà soát, nhưng câu hỏi governance đã nằm trong sprint. Một service có thể xác thực được người dùng mà vẫn cần kiểm tra họ được phép làm gì. Quyền đọc một resource không tự đồng nghĩa với quyền dùng nó để huấn luyện model, lưu lâu dài hoặc gọi một dịch vụ khác. Vì thế tôi viết một policy decision table riêng với các trường actor, action, resource scope, purpose, thời hạn và quyết định. Các hàng trong bảng sẽ là ví dụ thiết kế tổng hợp, không phải một phán quyết pháp lý.

— Vậy consent là thêm một cột boolean? — Minh hỏi khi quay lại bàn.

— Nếu chỉ giữ true/false, em sẽ mất ai đồng ý, đồng ý cho việc gì, trong phạm vi nào, đến khi nào, và policy nào quyết định. Rồi có ngày một dòng `true` phải gánh một cuộc họp dài hơn cả sprint.

Minh bật cười. Tôi giữ nguyên cốc cà phê đã nguội.

## Dữ liệu tổng hợp dùng được đến đâu?

Huy đề xuất dùng Synthea để sinh Bundle lớn hơn sau khi hợp đồng cơ bản ổn định. Synthea là một công cụ sinh bệnh nhân tổng hợp, có thể tạo dữ liệu không xuất phát từ người bệnh thật và hỗ trợ xuất sang các định dạng như FHIR. Điều đó hữu ích để kiểm thử parser, reference handling, giao diện, validation và plumbing trong môi trường cách ly. Nếu chạy, phải ghi release hoặc commit, seed, command, cấu hình exporter và hash artifact để biết chính xác dữ liệu nào đã đi qua pipeline. (Nguồn 15; 23)

Nhưng dữ liệu tổng hợp không tự đại diện cho quần thể, workflow hay phân phối của một bệnh viện. Tài liệu về Synthea lưu ý các giới hạn trong mô phỏng biến thiên chăm sóc và thống kê quần thể. Vì vậy, một pipeline chạy thành công với dữ liệu tổng hợp chỉ cho thấy nó xử lý được những trường hợp có trong fixture. Nó không chứng minh model sẽ dự báo tốt trên bệnh nhân thật, không chứng minh fairness, và không thay thế validation bên ngoài. (Nguồn 24)

Tôi nói với Huy rằng dùng dữ liệu tổng hợp là lựa chọn đúng cho bài kiểm thử đầu vào, miễn là cả nhóm không diễn dịch quá giới hạn. Chúng tôi có thể kiểm tra invariant như “mọi Observation phải tham chiếu tới subject”, “mọi số đo cần đơn vị”, hoặc “mọi timestamp không rõ offset phải được gắn cờ”. Ta không thể từ một bộ fixture nhỏ kết luận chất lượng clinical data nói chung.

## Hợp đồng trước feature

Tôi và Huy quay lại bảng phẳng. Một vài cột có thể vẫn hữu ích, nhưng chỉ sau khi chúng ta xác định phép biến đổi nào tạo ra chúng. Tôi phác một luồng ingest:

```text
FHIR resource
  → validate type/version/profile
  → resolve references and terminology
  → preserve event and availability times
  → retain source/provenance and quality flags
  → enforce purpose/access policy
  → derive task-specific feature
```

Mỗi mũi tên phải có đầu vào, đầu ra, lỗi có thể xảy ra và bằng chứng kiểm tra. Validation cú pháp có thể xác nhận JSON parse hoặc schema. Kiểm tra tham chiếu có thể phát hiện identifier không phân giải được. Terminology mapping có thể chỉ rõ version và mức chắc chắn. Policy engine mới quyết định mục đích nào được phép. Clinical review đánh giá ý nghĩa lâm sàng. Đó là các câu hỏi khác nhau nên không được gộp thành một dấu xanh duy nhất.

— Nếu một code không map được thì sao? — Huy hỏi.

— Giữ nguyên code nguồn, ghi trạng thái mapping chưa giải quyết, rồi xem feature đó có thể abstain hay cần một đường review. Đừng âm thầm thay bằng nhãn gần nhất.

Đó là hợp đồng đầu tiên tôi đề nghị cho ASCLEPIUS. Mỗi record đi qua ingest phải giữ coding identity, semantics thời gian, provenance, trạng thái chất lượng và quyết định policy theo mục đích. Khi thông tin quan trọng thiếu hoặc mơ hồ, hệ thống phải biểu diễn sự thiếu đó, không tự lấp bằng một giá trị trông có vẻ hợp lý.

Huy lưu sơ đồ vào design note. Bundle tổng hợp giúp chúng tôi thấy một bệnh nhân không phải một hàng dữ liệu, nhưng nó chưa trả lời cách biến sự kiện thành vector hay cách chọn outcome cho bài toán học. Hôm sau, Linh sẽ mang đến một cohort giả định cùng câu hỏi mà tôi muốn đặt trước mọi mô hình: nhãn của chúng ta đến từ đâu, và nó mô tả điều gì tại một thời điểm xác định?

## Tài liệu tham khảo

- **\[12\]** Ehrenstein V, Kharrazi H, Lehmann H, Overby Taylor C. Chapter 4: Obtaining Data From Electronic Health Records. In: Gliklich RE, Leavy MB, Dreyer NA, eds. Registries for Evaluating Patient Outcomes: A User's Guide, 3rd ed., Addendum 2. Rockville (MD): AHRQ; 2019 Oct. NCBI Bookshelf NBK551878. <https://www.ncbi.nlm.nih.gov/books/NBK551878/> (retrieved 2026-12-12), sections Common and Emerging EHR Data Types, Data Quality, Unstructured Data, and Technical Issues and Operational Challenges. Government user guide covering common EHR data types, workflow-oriented purposes, data quality, free text, temporal sampling, interoperability and secondary registry use. Scope is registry integration in the US context. It describes common patterns, not a universal profile of every EHR. (nguồn).
- **\[13\]** HL7 FHIR Release 4, version 4.0.1: Patient <https://hl7.org/fhir/R4/patient.html> (Scope and Usage); Encounter <https://hl7.org/fhir/R4/encounter.html> §§8.11.1–8.11.2; Observation <https://hl7.org/fhir/R4/observation-definitions.html> elements effective\[x\], issued, encounter, dataAbsentReason and value\[x\] (retrieved 2026-12-12). Normative/version-specific FHIR resource definitions for patient identity, encounter context/lifecycle, observation time and result availability, and one representation for missing expected value. Resource semantics do not guarantee source completeness, clinical validity or population of optional elements. (nguồn).
- **\[14\]** Groenwold RHH. Informative missingness in electronic health record systems: the curse of knowing. Diagnostic and Prognostic Research. 2020;4:8. DOI: 10.1186/s41512-020-00077-0. PMID 32699824. <https://pubmed.ncbi.nlm.nih.gov/32699824/>; <https://pmc.ncbi.nlm.nih.gov/articles/PMC7371469/> (retrieved 2026-12-12), Abstract and discussion. Methodological discussion of informative missingness in routinely collected EHR data. Supports treating missingness as potentially related to clinical/workflow processes; it does not establish that missingness is informative in every dataset or explain any ASCLEPIUS-specific pattern. (nguồn).
- **\[15\]** The MITRE Corporation, synthetichealth/synthea official README, <https://github.com/synthetichealth/synthea/blob/master/README.md> (retrieved 2026-12-12), sections Synthea Patient Generator, formats, CLI options and license. Current mutable master branch; pin commit/version before reproducing a run. Official documentation describes Synthea as generating synthetic, realistic but not real health records, lists FHIR R4 and other exports, seed options, current runtime requirements and Apache 2.0 license. Synthetic output supports software development and illustration but is not clinical outcome evidence or assurance of hospital-data representativeness. (nguồn).
- **\[16\]** HL7. FHIR R4, Profiling FHIR. <https://hl7.org/fhir/R4/profiling.html> (retrieved 2026-12-12), profiles and implementation guides. Official R4 explanation of profiles/implementation guides and constraints; a profile does not establish semantic truth. (nguồn).
- **\[17\]** SNOMED International. What is SNOMED CT? <https://www.snomed.org/what-is-snomed-ct>; SNOMED CT specifications, introduction. <https://docs.snomed.org/snomed-ct-specifications/snomed-ct-editorial-guide/readme/snomed-ct-introduction> (retrieved 2026-12-12). Official source for concepts, descriptions and relationships; edition, extension, language and license remain use-specific. (nguồn).
- **\[18\]** Regenstrief Institute. About LOINC. <https://loinc.org/about/> and LOINC Users Guide, Introduction. <https://loinc.org/kb/users-guide/introduction/> (retrieved 2026-12-12). Official source describing LOINC identifiers for observations and measurements; does not itself provide a measured result or unit. (nguồn).
- **\[19\]** World Health Organization. International Classification of Diseases (ICD). <https://www.who.int/standards/classifications/classification-of-diseases> (retrieved 2026-12-12). Official overview of ICD purpose and version family; specific codes require verification against the chosen release. (nguồn).
- **\[20\]** Weiskopf NG, Weng C. Methods and dimensions of electronic health record data quality assessment: enabling reuse for clinical research. J Am Med Inform Assoc. 2013;20(1):144-151. DOI 10.1136/amiajnl-2011-000681. <https://academic.oup.com/jamia/article/20/1/144/2909176> (retrieved 2026-12-12), Abstract, Methods, Table 1. Review of EHR data quality dimensions and methods in clinical research reuse; not a universal standard or certification. (nguồn).
- **\[21\]** HL7. FHIR R4 Provenance, §§6.3.1–6.3.2. <https://hl7.org/fhir/R4/provenance.html> (retrieved 2026-12-12). Normative R4 semantics for activity, agent, entity and target/version trace; provenance supports investigation and does not validate truth. (nguồn).
- **\[22\]** HL7. FHIR R4 Consent, §§6.2.1, 6.2.4–6.2.6. <https://hl7.org/fhir/R4/consent.html> (retrieved 2026-12-12). R4 Trial Use resource and policy/purpose scope; legal effect and authority depend on policy domain and jurisdiction. (nguồn).
- **\[23\]** MITRE. Synthea synthetic patient generator, official README. <https://github.com/synthetichealth/synthea/blob/master/README.md> (retrieved 2026-12-12). Official mutable repository documents synthetic generation, formats and FHIR exporters; pin release/commit and configuration for any run. (nguồn).
- **\[24\]** Office of the National Coordinator for Health Information Technology. Synthetic Health Data Challenge Frequently Asked Questions. [https://www.healthit.gov/sites/default/files/page/2021-10/Synthetic Health Data Project FAQs_508.pdf](https://www.healthit.gov/sites/default/files/page/2021-10/Synthetic%20Health%20Data%20Project%20FAQs_508.pdf) (retrieved 2026-12-12), pp. 4–5. Official discussion of synthetic-data limitations including care variation and population-level representativeness; no clinical validation claim. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Liên kết PDF không còn truy cập được (HTTP 404, kiểm tra 2026-12-15); chưa tìm được địa chỉ thay thế đã xác minh.*
- **\[25\]** Office of the National Coordinator for Health Information Technology. EMR vs EHR – What is the Difference? <https://healthit.gov/blog/electronic-health-and-medical-records/emr-vs-ehr-difference/> (retrieved 2026-12-12). Official US health IT explanation that terms are sometimes used interchangeably while describing a common scope distinction; terminology is not a universal architecture rule. (nguồn).
- **\[26\]** HL7 FHIR Release 4, version 4.0.1. Terminologies, <https://hl7.org/fhir/R4/terminologies.html>, and CodeSystem, <https://hl7.org/fhir/R4/codesystem.html> (retrieved 2026-12-12), Using Codes in Resources and Scope and Usage. Normative R4 terminology documentation for Coding fields including system, code, version and display, and for distinctions among CodeSystem, ValueSet and their uses. A display string alone is not a globally stable code identity. (nguồn).
- **\[27\]** Output from rerunning the local experiment output with Python 3.11.15 and the standard library. Four handcrafted synthetic events retain timestamps, units, sources and distinct missing statuses; the one-row baseline retains only the latest value per observation. The artifact demonstrates information loss in this transformation only. It does not validate FHIR or evaluate clinical data. (quan sát cục bộ từ thí nghiệm).
- **\[28\]** HL7 FHIR Release 4, version 4.0.1. Overview and Bundle, <https://hl7.org/fhir/R4/index.html> and <https://hl7.org/fhir/R4/bundle.html> (retrieved 2026-12-12). Official version-specific overview of FHIR as a healthcare data exchange standard and the R4 publication status, together with Bundle definitions for collections and exchange transactions. It does not guarantee compatible local interpretation or clinical correctness. (nguồn).
- **\[29\]** HL7 FHIR Release 4, version 4.0.1. DiagnosticReport, <https://hl7.org/fhir/R4/diagnosticreport.html> (retrieved 2026-12-12), Scope and Usage; Boundaries and Relationships. Official resource definition describing DiagnosticReport scope and links to observations and related diagnostic results. Exact resource constraints remain subject to the selected profile and implementation guide. (nguồn).