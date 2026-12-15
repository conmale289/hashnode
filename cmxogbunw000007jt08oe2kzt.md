---
title: "Chương 24. Tên thuốc, ý nghĩa thuốc"
datePublished: 2026-12-15T08:40:42.181Z
cuid: cmxogbunw000007jt08oe2kzt
slug: ch-ng-24-t-n-thu-c-ngh-a-thu-c
tags: artificial-intelligence, machine-learning, healthcare

---

Minh đặt trước mặt tôi một bảng có sáu cột. Cột đầu là những cụm từ lấy từ một gói ghi chú tổng hợp mà cậu tự viết: “A10 10 mg viên”, “A-ten 10”, “A10 XR”, “MS”, “A10 10 mg”. Cột cuối, có tiêu đề rất tự tin, là `canonical_name`.

Trên cùng là một dòng màu vàng được đánh dấu `SUMMARY-17`. Nó đã lọt qua bản tóm tắt thử nghiệm với nhãn “đang dùng A10 10 mg”, dù đoạn nguồn chỉ ghi: “Mẹ tôi từng dùng A10; tôi thì chưa bắt đầu, nếu bác sĩ đồng ý.” Minh muốn giữ dòng đó để kịp bản demo chiều nay. Lan muốn khóa summary ngay lập tức. Hương đã chụp lại màn hình trước khi ai sửa nó.

“Em chỉ cần điền cột này,” Minh nói. “Sau đó pipeline sẽ biết các dòng nào cùng một thuốc. Nếu sửa được `SUMMARY-17`, demo không phải lùi.”

Hương kéo ghế ngồi xuống bên trái tôi. Chị không nhìn cột cuối trước; chị đọc các từ ở cột đầu, từng dòng một, như đọc nhãn trên những hộp thuốc không được phép cầm nhầm.

“Cùng một thuốc ở mức nào?” chị hỏi.

Minh chớp mắt. “Cùng hoạt chất?”

“Hay cùng sản phẩm lâm sàng? Cùng hoạt chất, hàm lượng, dạng bào chế và đường dùng? Hay cùng sản phẩm có nhãn hiệu? Nếu em trả lời ‘cùng thuốc’ mà không nói mức nào, cột đó chưa có nghĩa.”

Tôi nhìn lại bảng. Từ phần 23, chúng tôi đã biết một representation không tự biến thành fact. Bây giờ vấn đề hiện ra ở tầng kế tiếp: một surface form đã được nhận diện vẫn chưa có khái niệm thuốc. Nhưng ngay cả khái niệm thuốc được nối đúng cũng chưa nói bệnh nhân có dùng nó, và càng chưa nói ai đó có quyền ký một đơn.

Huy đứng phía sau Minh, tay cầm sơ đồ API chưa hoàn chỉnh. “Cột này cũng thiếu bốn thứ,” anh nói. “Hệ mã nào, release nào, request gửi gì, và response lấy từ đâu. Nếu ngày mai chạy lại mà không biết bốn thứ đó thì không gọi là replay được.”

Linh mở laptop, kéo `SUMMARY-17` xuống cuối bảng. “Em có thể thiết kế version-diff và ambiguity checks. Nhưng record này không được dùng làm expected winner. Nó phải trở thành negative case đầu tiên.”

Hương gạch một đường ngang dưới `canonical_name`. “Đầu tiên, đừng dùng chữ canonical như lời hứa.”

Minh xoay laptop về phía chị. “Em không hề đọc nhầm câu. Bộ trích xuất nhận ra A10, normalizer nhận ra 10 mg. Cái sai nằm ở đâu đó sau đó.”

“Không,” Hương nói, lấy bút khoanh hai chữ *mẹ tôi*. “Cái sai đã có trước khi em gọi terminology. Em đang đưa thuốc của một người khác vào bệnh nhân, rồi dùng một concept đúng để che nó.” Chị gõ vào dòng “nếu bác sĩ đồng ý”. “Và em biến điều kiện thành hiện tại.”

Lan đóng tập giấy của mình. “Nếu dòng này đi vào demo, người xem sẽ tưởng hệ thống đã xác nhận medication use. Tôi không ký màn hình đó.”

Minh nhìn đồng hồ. Cậu có lý do để chống lại việc dừng: demo đã gắn với lịch đánh giá, còn nhóm chưa có màn hình hiển thị trạng thái chưa giải quyết. Nhưng Hương đã kéo dòng vàng ra khỏi luồng chính và ghi bằng tay `hold — source semantics conflict`. Lần đầu trong buổi họp, một thao tác của nhân vật làm thay đổi thứ tự công việc, trước khi chúng tôi kịp định nghĩa nó.


![Surface form, ứng viên, terminology có version và ngữ cảnh.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ddcb214b-fcfe-4996-910e-1454bc3539f3.png)

*Hình 24. Liên kết thuật ngữ thuốc.*

## Từ bề mặt đến khái niệm

Normalization bắt đầu từ một câu hỏi nhỏ hơn entity linking. Ta có một chuỗi ký tự, có thể chứa viết tắt, nhãn hiệu, lỗi chính tả, hàm lượng, đơn vị, dạng bào chế hoặc đường dùng. Ta muốn tạo ra một biểu diễn nhất quán hơn để tìm ứng viên. Chẳng hạn, trong một fixture đồ chơi, “A10 viên 10 mg” và “A-ten 10 mg viên uống” có thể được quy về cùng các thuộc tính: hoạt chất giả A10, hàm lượng 10 mg, dạng viên, đường uống và giải phóng tức thì. Đây là phép chuẩn hóa thuộc tính trong dữ liệu giả; nó chưa phải kết luận về một bệnh nhân.

Linking đi thêm một bước: chọn hoặc trả về một concept trong một terminology. Khác biệt này quan trọng. Normalizer có thể tách `strength=10 mg` khỏi `form=tablet`; linker phải nói những thuộc tính ấy khớp concept nào, trong hệ mã nào, tại phiên bản nào. Một chuỗi không đủ thông tin có thể có nhiều ứng viên hợp lệ. Hệ thống tốt phải biết trả về `unresolved`.

Trong các mô tả lịch sử về RxNorm, các tên thuốc chuẩn hóa được tổ chức quanh những concept và quan hệ khác nhau, gồm ingredient, clinical drug và branded drug. Các term type thường được nhắc tới trong phạm vi chúng ta cần ở đây là IN, SCDC, SCD, SBD và BN: ingredient, semantic clinical drug component, semantic clinical drug, semantic branded drug và brand name. (Nguồn 248; 259) Tôi giữ chữ “phạm vi” thật chặt: phần này chỉ dùng năm loại ấy theo tài liệu đã kiểm tra, không mở rộng sang những loại khác và không biến sơ đồ giải thích thành một bản sao đầy đủ của RxNorm.

Có thể hình dung granularity như sau:

```text
IN   = hoạt chất ở mức ingredient
SCD  = thuốc lâm sàng có thuộc tính như hoạt chất, hàm lượng, dạng bào chế
SBD  = thuốc lâm sàng có thêm nhận diện nhãn hiệu
BN   = tên nhãn hiệu
SCDC = Semantic Clinical Drug Component
```

Tôi hỏi Hương: “Nếu có brand và generic cùng chỉ một hoạt chất, ta gộp chứ?”

“Chỉ khi workflow cần cùng hoạt chất,” chị đáp. “Nếu cần biết sản phẩm nào được ghi, giữ brand và candidate cùng lý do chọn tầng.”

Đó là điểm mà normalization dễ bị biến thành linking. Một rule xóa dấu câu, viết hoa và khoảng trắng có thể tăng khả năng tìm thấy ứng viên. Nó không chứng minh hai chuỗi đồng nghĩa trong mọi ngữ cảnh. Một rule tách `IR` và `ER` có thể ngăn một nhầm lẫn quan trọng; nó vẫn cần được kiểm tra theo vocabulary và dữ liệu đích.

## RxCUI, release và dấu vết

Minh thêm một trường `rxcui` vào bảng.

Hương ngẩng lên. “Đừng điền số thật vào ví dụ này.”

Tôi đồng ý. Trong phần này không có RxCUI thật nào. Mọi ID minh họa đều phải bắt đầu bằng `RX_TOY_`, chẳng hạn `RX_TOY_SCD_A10_IR`. Nhãn đó giúp người đọc thấy đây là fixture, không phải một lời tra cứu RxNorm.

Một mã concept cần được đọc cùng bối cảnh của nó. NLM công bố RxNorm với các release định kỳ và tài liệu về file, term type cùng lịch sử release. Vì nội dung có thể thay đổi theo release, record có thể tái lập phải giữ tối thiểu `code_system`, `code_version`, `concept_id`, source span, request parameters, thời điểm truy vấn và phần response đã dùng. (Nguồn 249; 250)

`concept_id` không nên được đặt một mình trong một bảng “thuốc chuẩn”. Huy viết lên bảng:

```text
source_span: [18, 35]
surface: "A10 10 mg viên"
system: RX_TOY_SYSTEM
version: v1
concept: RX_TOY_SCD_A10_IR
term_type: SCD
query: { ... }
response_digest: ...
software_version: ...
review_state: candidate | accepted | unresolved
```

“`response_digest` không phải bí thuật,” Huy nói. “Nó là cách ta biết response nào đã được dùng. Nếu dịch vụ không cho replay hoặc license không cho giữ response, phải ghi giới hạn đó.”

NLM phân biệt điều kiện truy cập UMLS với điều khoản riêng của vocabulary; SNOMED CT cũng có licensing theo jurisdiction. “Gọi API được” không đồng nghĩa “được phép nhúng, lưu, phân phối”. (Nguồn 251; 252) Huy yêu cầu ô `license_basis` và người sở hữu việc kiểm tra.

Linh viết hai bài test đề xuất: một bài kiểm tra candidate set, một bài so sánh v1/v2 cùng concept, term type, source span và lý do remap. Cô ghi: “Chưa có expected mapping. Chỉ có expected audit fields.”

## Terminology service không phải người quyết định

Huy thay bảng API bằng một sơ đồ FHIR R4. FHIR R4 định nghĩa `CodeSystem` để mô tả hệ mã và các concept của nó; `ValueSet` để xác định một tập mã bằng lựa chọn, bộ lọc hoặc các concept rõ ràng; `ConceptMap` để biểu diễn quan hệ ánh xạ giữa các concept. (Nguồn 254; 255; 256; 253)

Ba resource này có vai trò khác nhau.

`CodeSystem` trả lời: hệ mã này là gì, code và metadata của nó ra sao? `ValueSet` trả lời: tập code nào được phép hoặc được chọn trong phạm vi một ngữ cảnh? `ConceptMap` trả lời: có một quan hệ mapping được khai báo giữa code bên này và code bên kia không, với mức quan hệ nào? Một ConceptMap không tự biến mọi cặp code thành tương đương lâm sàng tuyệt đối. (Nguồn 253)

Ở tầng dịch vụ, FHIR R4 mô tả các thao tác như `$lookup` và `$validate-code`. `$lookup` có thể lấy thông tin về một code; `$validate-code` có thể kiểm tra code trong một CodeSystem hoặc ValueSet theo các tham số mà dịch vụ hỗ trợ. (Nguồn 253) Một kết quả validate nói rằng code phù hợp với phạm vi kiểm tra ấy. Nó không nói câu văn nguồn đã được hiểu đúng, bệnh nhân có đang dùng thuốc, bác sĩ có định kê, hay đơn đã hợp lệ.

Tôi viết một pipeline nhỏ trên bảng trắng:

```text
surface + source span
        ↓
normalization
        ↓
candidate retrieval / $lookup
        ↓
versioned comparison and provenance
        ↓
candidate set + ambiguity state
```

Không có mũi tên tự động nào từ dòng cuối sang order. `$validate-code` là cổng kiểm tra thuật ngữ, không phải phê duyệt lâm sàng; membership trong ValueSet cũng không biến thành chỉ định cho bệnh nhân.

Minh hỏi: “Vậy em gọi `$validate-code` sau khi model chọn candidate được không? Nếu record đã validate, em có thể trả `reported` cho demo chứ?”

“Có thể thiết kế một proposal như vậy,” Huy nói, “nhưng phải giữ request, version, parameters và response. Và model chọn candidate vẫn là một giả thuyết cần review.”

Hương thêm: “Nếu model chọn sai mà code vẫn hợp lệ trong ValueSet, validation không cứu được câu văn.”

Lan đẩy bản in `SUMMARY-17` về phía Minh. “Hãy validate code đó. Tôi vẫn chặn write.”

Minh làm theo. Kết quả toy trả về hợp lệ cho `RX_TOY_SCD_A10_IR`. Cậu ngẩng lên, như thể đã có một quân bài cứu được lịch demo.

Hương không nhìn màn hình. “Bây giờ đọc lại source span.”

Minh đọc. Mặt cậu đổi khác khi thấy experiencer không phải bệnh nhân. Linh gạch chữ `reported` trong bản nháp, thay bằng `ambiguous` ở phần candidate và `unresolved` ở phần medication meaning. Lan ký vào ô `no write`, rồi lấy thẻ demo khỏi tập slide.

“Chiều nay không có màn hình ‘đang dùng’,” Lan nói. “Có màn hình cho thấy hệ thống đã dừng vì không biết.”

Huy thở dài, nhưng ghi lại request và response toy thay vì phản đối. Minh xóa một mũi tên trong code demo. Cái giá của việc giữ boundary là buổi trình diễn mất tính năng được quảng cáo; đổi lại, record tranh chấp không bị biến thành bằng chứng giả.

Tôi ghi `(Nguồn 253)` bên cạnh sơ đồ. Chúng tôi cần một terminology service có version và provenance; chúng tôi chưa chọn service nào và chưa gọi service thật.

## Từ drug mention đến medication statement

Lan đến muộn mười phút, đặt một tập giấy cạnh laptop của Minh. “Tôi muốn xem ranh giới write trước khi xem demo,” cô nói.

Hương quay bảng sang phía Lan. “Đúng lúc. Đây là ba lớp mà ta không được gộp.”

Lớp đầu là `DrugMention`: một đoạn chữ trong nguồn, có surface, offset, người nói nếu biết, section và context. Nó có thể là thuốc của mẹ bệnh nhân hoặc một kế hoạch có điều kiện; candidate concept không phải fact đã được xác nhận.

Lớp thứ hai là `MedicationStatement`. Trong FHIR R4, MedicationStatement mô tả thông tin về việc sử dụng thuốc được báo cáo hoặc ghi nhận, cùng medication, source và status theo resource semantics. Nó khác MedicationRequest. (Nguồn 257; 258) Presence của statement không tự chứng minh việc uống thuốc hiện tại là đúng; status và nguồn phải được đọc trong bối cảnh.

Lớp thứ ba là `MedicationRequest`, tức resource cho yêu cầu thuốc hoặc order trong workflow của FHIR R4, có medication, intent, status và các trường liên quan. (Nguồn 257; 258) Một tên thuốc, một mapping, thậm chí một statement được ghi nhận, không tự tạo ra MedicationRequest hợp lệ.

Tôi vẽ rào chắn:

```text
DrugMention
  surface, span, context, candidates, terminology provenance
       ↓ review theo semantics
MedicationStatement
  assertion, experiencer, time, source, status
       ↓ không có chuyển đổi ngầm
MedicationRequest
  intent, status, authorization và workflow riêng
```

Tên trong sơ đồ chỉ phục vụ boundary; prototype chưa chọn schema production và sơ đồ không cấp quyền write.

Hương lấy bút đỏ đánh vào chữ “current”. “Câu ‘tôi từng dùng A10’ có thể tạo một statement lịch sử nếu source và thời gian đủ rõ. Câu ‘mẹ tôi dùng A10’ có experiencer khác. Câu ‘nếu bác sĩ đồng ý thì bắt đầu A10’ là kế hoạch có điều kiện. Câu ‘A10’ đứng một mình chỉ là mention có candidate, hoặc unresolved nếu không đủ thuộc tính.”

MedXN là một ví dụ nghiên cứu về trích xuất và normalization medication trong clinical text, gồm xử lý abbreviation trong task và corpus mà bài báo mô tả. Nó cho thấy extraction và normalization là những nhiệm vụ có thể nghiên cứu riêng; kết quả của bài đó không phải bằng chứng cho medication status, RxNorm hiện tại hay safety của ASCLEPIUS. (Nguồn 259)

“Vậy `valid_order` là label của model à?” Minh hỏi.

Lan nhìn thẳng vào cậu. “Không phải chỉ vì em đặt tên như vậy. Valid order cần một workflow có thẩm quyền, intent rõ, trạng thái, authorization và kiểm tra riêng. Hệ thống có thể phát hiện order candidate để người có trách nhiệm xem. Nó không được ký thay người đó.”

Tôi thấy agency của Lan nằm ở một từ nhỏ: *không*. Không phải mọi output cần được nối tới một hành động. Một hệ thống an toàn đôi khi chỉ làm cho sự chưa biết trở nên nhìn thấy được.

## Fixture đồ chơi và quyền được dừng

Linh mở `output.json` của fixture local. Cô nói rõ trước khi chiếu: “Đây là quan sát từ mã quy tắc hand-authored và dữ liệu mô phỏng. Không có real terminology service, patient data, model hay prescribing system. `SUMMARY-17` không nằm trong fixture; nó là record để kiểm tra semantics trước fixture.”

Trong fixture, hai trường hợp brand/generic có các thuộc tính khớp được quy về `RX_TOY_SCD_A10_IR`; một trường hợp extended-release được giữ ở `RX_TOY_SCD_A10_ER`. Các trường hợp “MS” mơ hồ, thiếu strength hoặc thiếu route trả về `abstain`. Một concept toy v1 đã retired được remap sang concept toy v2, đồng thời giữ `code_system`, `term_type` và `source_span` trong record. (Nguồn 260; 261)

Tôi nhấn mạnh: đây không phải độ chính xác hay coverage của RxNorm, chỉ là các nhánh fixture được viết để kiểm tra.

Nhánh workflow cũng tách được `mention`, `reported`, `historical` và `stopped` thành `no_order`; một record giống order nhưng thiếu validation và authorization thành `blocked_order`; chỉ record fixture có validation và authorization rõ mới thành `order_candidate`. (Nguồn 260; 261) Đây là gate đồ chơi, không phải lệnh kê thuốc. Nhưng nó là một phản ví dụ tốt cho ý tưởng nguy hiểm rằng chỉ cần concept ID là có thể đi tới order.

Hương xem sáu dòng output, rồi đặt bản `SUMMARY-17` úp xuống cạnh chúng. “Điều em cần bảo vệ không phải là winner. Là quyền không chọn, và quyền nói rằng candidate đúng nhưng record vẫn sai.”

Linh thêm ba trạng thái vào contract đề xuất:

```text
accepted      = candidate đáp ứng điều kiện đã định nghĩa và được review
ambiguous     = có nhiều candidate hoặc thiếu thuộc tính
unresolved    = chưa đủ evidence/context để adjudicate
```

`ambiguous` và `unresolved` không đồng nghĩa. Ambiguous có thể nói rõ có nhiều hướng; unresolved có thể thiếu source, thiếu experiencer hoặc thiếu quyền adjudicate. Cả hai đều không được tự động chuyển thành MedicationRequest.

Với mỗi record, tôi yêu cầu nhóm giữ năm câu hỏi theo thứ tự: span nào là nguồn; span nói về ai; thời điểm và trạng thái phát ngôn là gì; candidate nào phù hợp và còn thiếu thuộc tính nào; workflow nào, nếu có, được phép tạo statement hoặc request. Câu sau không được xóa câu trước.

Matcher có thể trả lời câu thứ tư mà không biết câu thứ hai; terminology service có thể validate code mà không biết câu thứ nhất. Các field vì thế là những câu hỏi khác nhau, với người sở hữu và bằng chứng khác nhau.

Provenance vì thế không chỉ là metadata ở cuối giao diện. Nếu candidate đổi giữa hai release, phải biết source span, context, query, ConceptMap và người review mapping; một bản remap có thể làm đổi ý nghĩa record cũ, không phải “sửa chính tả”.

Huy bổ sung một quy tắc replay: request canonical phải được lưu cùng version và hệ mã; response được sử dụng phải có reference; lỗi dịch vụ, timeout và empty result phải phân biệt với “không có concept”. Linh ghi thêm một negative test cho trường hợp `$validate-code` trả lời hợp lệ nhưng source span chứa experiencer khác bệnh nhân. Hương đánh dấu test đó là bắt buộc, vì một code hợp lệ trong người mẹ vẫn là code hợp lệ, nhưng không phải medication statement của người con. `SUMMARY-17` trở thành ví dụ đầu tiên: concept candidate được giữ, medication assertion bị chặn.

Lan không phản đối tự động hóa. Cô muốn quyền hạn nằm trong type và state: `candidate` vào hàng review, `accepted` chỉ dùng trong task được phê duyệt, còn `order_candidate` vẫn chờ workflow. Chữ `valid` không được che mất người, thời điểm và authorization.

Tôi hỏi Minh cậu sẽ sửa cột nào. Minh xóa `canonical_name`, thay bằng `candidate_concepts`. Cậu thêm `term_type`, `system`, `version`, `source_span`, `review_state` và `provenance_ref`. “Nếu chỉ có một candidate thì sao?”

“Vẫn ghi candidate set,” Linh nói. “Một kết quả đơn không có nghĩa là một câu hỏi đơn.”

Huy gật đầu. “Và nếu vocabulary không cho phép lưu response, provenance phải ghi chính sách truy cập và cách kiểm tra lại. Không được giấu khoảng trống bằng một hash đẹp.”

## Cái mà linking không thể trả lời

Đến chiều, chúng tôi có một contract đủ cụ thể để tranh luận nhưng chưa đủ để triển khai production. Nó giữ surface và span gốc; candidate theo concept level; system và release; request và response provenance; context, assertion, experiencer, temporality; ambiguity và review state. Nó chặn conversion ngầm từ mention hoặc statement sang order.

Contract ấy chưa chọn concept level, vocabulary, release, license, người adjudicate hay intended clinical meaning.

Lan gập sơ đồ lại. “Đây là boundary tốt hơn một canonical-name column. Nhưng trước khi ai ký summary, còn một việc: mở lại đúng bản nguồn đã tạo ra `SUMMARY-17`.”

Tôi biết cô đang nói về bản summary hư cấu đã đưa chúng tôi tới cuộc họp. Hai câu trong đó vẫn chỉ về hai medication claims xung đột nhau. Một câu gợi current use; câu kia gợi một trạng thái khác. Chúng tôi chưa có source passages, lineage đầy đủ, bytes của context và các artifact cần thiết để nói chúng lệch nhau ở đâu.

Hương không cho phép tôi dùng linking để lấp chỗ trống đó. “Một terminology match không phân xử được contradiction của summary. Muốn kiểm tra, phải quay về đúng đoạn nguồn, đúng provenance, đúng version và đúng thời điểm.”

Tôi mở checklist. Bước đầu là so sánh exact source passages và lineage của từng claim trước khi signing. Bước kế là ghi rõ điều gì còn thiếu hoặc xung đột. Không có dòng nào trong checklist cho phép chúng tôi chọn một câu vì nó nghe hợp lý hơn. Lan giao việc đó cho tôi và Hương trước 9 giờ sáng hôm sau; nếu chưa có source bytes và context lineage, bản summary sẽ bị treo, dù bản demo đã mất tính năng.

Sơn trong tôi muốn vẽ một mũi tên nguyên nhân, từ surface form tới summary. Tôi dừng bút. Chúng tôi chưa biết first divergence nằm ở đâu. Nó có thể liên quan một stage, hoặc không; phần này không có bằng chứng để nói.

Trước khi rời phòng, Minh nhìn lại bảng trắng. Cột `canonical_name` đã biến mất. Thay vào đó là các record có candidate, version, provenance và trạng thái dừng. Huy giữ bản request contract. Linh giữ danh sách test version-diff chưa chạy. Hương giữ quyền đánh dấu unresolved. Lan giữ write boundary. Minh giữ thẻ demo đã bị tháo xuống, như một lời nhắc rằng tiến độ của cậu vừa bị đổi lấy một khoảng trống trung thực.

Tôi đóng laptop mà không ký summary. Trong hộp công việc của phần 25, tôi để lại một dòng đỏ: “Hai câu vẫn mâu thuẫn; source bytes và lineage của `SUMMARY-17` chưa được đối chiếu.” Nếu không tìm thấy chúng vào buổi sáng, chúng tôi không chỉ thiếu một câu trả lời; chúng tôi sẽ phải thu hồi cả bản tóm tắt đã được dùng để đặt lịch đánh giá. Mâu thuẫn ban đầu quay lại như một kiểm tra bắt buộc trước khi ký, còn I001 vẫn chưa giải quyết. Câu hỏi phần 25 không phải candidate nào thắng, mà là bản summary đã làm mất đoạn nguồn nào trên đường đi.

## Tài liệu tham khảo

- **[248]** Nelson SJ et al. Normalized names for clinical drugs: RxNorm at 6 years. JAMIA. 2011;18(4):441-448. PMC3128404, https://pmc.ncbi.nlm.nih.gov/articles/PMC3128404/ (retrieved 2026-12-14 with curl -L --max-time 20), Abstract and §§1-3. Open paper describing RxNorm normalized names, RxCUI and term-type/concept modeling including IN, SCD, SBD and related forms. Historical 2011 scope; does not establish current release behavior or medication status. (nguồn).
- **[249]** NLM RxNorm overview, https://www.nlm.nih.gov/research/umls/rxnorm/ (retrieved 2026-12-14 with curl -L --max-time 20), purpose, releases and access sections. Official overview of RxNorm purpose, release cadence and access terms. It does not infer patient medication use or order validity. (nguồn).
- **[250]** NLM RxNorm documentation, https://www.nlm.nih.gov/research/umls/rxnorm/docs/ (retrieved 2026-12-14 with curl -L --max-time 20), term types, monthly files and historical release documentation. Official documentation for RxNorm files, term types and release/history handling. (nguồn).
- **[251]** NLM UMLS licensing and vocabulary-specific terms, https://www.nlm.nih.gov/research/umls/knowledge_sources/metathesaurus/release/license_agreement.html (retrieved 2026-12-14 with curl -L --max-time 20). Documents distinct licensing and redistribution terms for UMLS and included vocabularies; not legal advice. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Liên kết cũ trả về 404.*
- **[252]** SNOMED International licensing, https://www.snomed.org/licensing (retrieved 2026-12-14 with curl -L --max-time 20). Official SNOMED CT licensing and affiliate information; conditions vary by jurisdiction and use. (nguồn).
- **[253]** HL7 FHIR R4 Terminology Service, https://hl7.org/fhir/R4/terminology-service.html (retrieved 2026-12-14 with curl -L --max-time 20), operations including $lookup and $validate-code. FHIR R4 terminology service operations and bounded validation/lookup semantics; validation does not prove clinical intent. (nguồn).
- **[254]** HL7 FHIR R4 CodeSystem, https://hl7.org/fhir/R4/codesystem.html (retrieved 2026-12-14 with curl -L --max-time 20), resource definition and identifier/content fields. Defines the CodeSystem resource and code/concept scope. (nguồn).
- **[255]** HL7 FHIR R4 ValueSet, https://hl7.org/fhir/R4/valueset.html (retrieved 2026-12-14 with curl -L --max-time 20), compose, expansion and membership semantics. Defines ValueSet selection, composition and expansion semantics. (nguồn).
- **[256]** HL7 FHIR R4 ConceptMap, https://hl7.org/fhir/R4/conceptmap.html (retrieved 2026-12-14 with curl -L --max-time 20), groups, elements, targets and equivalence. Defines ConceptMap relationships; a map is not universal clinical equivalence. (nguồn).
- **[257]** HL7 FHIR R4 MedicationRequest, https://hl7.org/fhir/R4/medicationrequest.html (retrieved 2026-12-14 with curl -L --max-time 20), scope and medication/intent/status fields. Defines the R4 medication request/order resource and workflow semantics. (nguồn).
- **[258]** HL7 FHIR R4 MedicationStatement, https://hl7.org/fhir/R4/medicationstatement.html (retrieved 2026-12-14 with curl -L --max-time 20), scope, source, medication and status fields. Defines the R4 reported medication-use statement resource, distinct from a medication request. (nguồn).
- **[259]** Sohn S et al. MedXN: an open source medication extraction and normalization tool for clinical text. JAMIA. 2014;21(5):858-865. PMC4147619, https://pmc.ncbi.nlm.nih.gov/articles/PMC4147619/ (retrieved 2026-12-14 with curl -L --max-time 20), Methods and Results. Open medication extraction/normalization study on its stated corpus/task; results do not establish ASCLEPIUS or general clinical performance. (nguồn).
- **[260]** Hand-authored synthetic medication catalog, toy brand/generic and IR/ER attributes, ambiguity cases, version remap and workflow records. All identifiers use RX_TOY_; no real terminology or patient data. Script SHA-256 d07a43d1562afa42c468616bb794e4c553415a72e178abdc47f3877d7f66371b. (mô phỏng).
- **[261]** Actual successful local Python 3.15.2 execution (exit 0, assertions passed) of the simulated fixture. Shows implementation behavior only, not clinical evidence. Output SHA-256 f82938c05f31b1d50d4d86305315d15289f908c13aa56f0cce2cc33fa12d7ef8; run metadata is the local experiment output. (quan sát cục bộ từ thí nghiệm).
