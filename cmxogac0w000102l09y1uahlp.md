---
title: "Chương 11. Ảnh không tự nói lên bệnh"
datePublished: 2026-12-15T08:39:31.405Z
cuid: cmxogac0w000102l09y1uahlp
slug: ch-ng-11-nh-kh-ng-t-n-i-l-n-b-nh
tags: artificial-intelligence, machine-learning, healthcare

---

“Anh Sơn, em gửi lại handoff radiology.”

Huy nói câu đó ngay trước khi tôi mở bảng theo dõi operating point. Anh đặt laptop xuống bàn, chuyển hệ điều hành sang chế độ chỉ đọc, rồi kéo thư mục radiology_intake_2026-09-03 vào màn hình. Bên trong có ba thư mục con, một bảng CSV và một README ngắn đến mức đáng ngờ.

    radiology_intake_2026-09-03/
    ├── objects/
    │   ├── IMG_0001.dcm
    │   ├── IMG_0002.dcm
    │   └── IMG_0003.dcm
    ├── labels/labels_export.csv
    ├── source_notes/README.txt
    └── manifest_draft.csv

Trong manifest, cột file có giá trị. Cột label có vài giá trị. Cột patient để trống. Không có nguồn của nhãn, không có acquisition view, không có thông tin về Transfer Syntax, và chưa ai nói ba file là ba ảnh của một lần khám hay ba lần khám khác nhau.

Minh nghiêng người. “Cho em mở IMG_0001 xem pixel trước được không?”

Huy giữ trackpad lại. “Pixel là câu hỏi thứ tư. Trước đó phải biết file này là object nào, thuộc Study nào, lấy từ đâu và ai cho phép đọc.”

Tôi nhìn bảng labels_export.csv, rồi nhớ tới buổi workshop hôm trước. Chúng tôi vừa mất một buổi để chứng minh rằng threshold không tự tạo ra action owner. Bây giờ một file có đuôi ảnh đang cố thuyết phục chúng tôi rằng nó tự tạo ra identity và diagnosis.


![Hai hình chữ nhật cùng 100 × 50 pixel: với PixelSpacing 0,5 mm chiều rộng thật là 50 mm và diện tích 1250 mm²; với PixelSpacing 1,0 mm chiều rộng là 100 mm và diện tích 5000 mm², gấp bốn lần. Một pipeline bỏ qua PixelSpacing sẽ coi hai tổn thương là bằng nhau. Cột phải nhắc thêm RescaleSlope và RescaleIntercept để đổi giá trị lưu thành đơn vị vật lý.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/10aee675-5579-4a28-9916-505ebb276e88.png)

*Hình 11. Metadata DICOM quyết định ý nghĩa của pixel: cùng 100×50 pixel nhưng PixelSpacing 0,5 mm hay 1,0 mm cho diện tích thật 1.250 mm² hoặc 5.000 mm², và giá trị lưu phải đổi qua slope/intercept. Phép tính xác định, ví dụ minh hoạ.*

## Một thư mục không phải một cohort

Huy gọi deliverable mới là **intake audit**, không phải “image demo”. Tuấn, đang đứng bên cửa với sổ lịch, gạch chữ demo khỏi bảng milestone. Lan không có mặt trong đoạn mở đầu, nhưng câu hỏi của cô đã nằm trong handoff: intended use là gì, nhãn dùng để làm gì, và nếu nhãn mơ hồ thì ai được phép dừng?

Tôi viết lên bảng trắng:

    Patient → Study → Series → Instance → Frame → Pixel
                 ↘ source file
                 ↘ label provenance

Đây là một đồ thị kiểm tra, không phải lời khẳng định rằng tên file chứa đầy đủ các cạnh. Mô hình thông tin DICOM tổ chức các thực thể theo Patient, Study, Series và Instance; Study, Series và SOP Instance có các UID tương ứng để nhận diện và liên kết object theo phạm vi của chúng. (Nguồn 91) Nhưng identity graph không phải bệnh án: nó giúp truy nguyên, phát hiện trùng và nối các object liên quan; nó không chứng minh hai object thuộc hai bệnh nhân khác nhau, không nói bệnh nhân có bệnh gì, và không biến một label thành reference standard. (Nguồn 91; 98)

“SOP Instance UID là khóa duy nhất à?” Minh hỏi.

“Là định danh của SOP Instance trong ngữ cảnh DICOM,” Huy đáp. “Nó không phải giấy chứng minh label đúng. Cũng không phải lý do để lấy basename làm khóa.”

Một DICOM object không chỉ là ma trận số. Modality cho biết loại phương thức được ghi trong object; SOP Class nói object tuân theo lớp thông tin nào; các module và data element quy định thuộc tính đi kèm. Một Study có thể có nhiều Series. Một Series có thể có nhiều Instance. Một Instance có thể là multi-frame. Cùng một file có thể chứa một object mà pipeline cần giữ nguyên như một thực thể, thay vì tách mỗi frame thành một bệnh nhân tưởng tượng. (Nguồn 91)

Tôi đổi manifest draft thành một bảng có các cạnh rõ ràng hơn: file, SOP Class, Study UID, Series UID, SOP Instance UID, frame, source, label edge và trạng thái. present chỉ có nghĩa field tồn tại trong bằng chứng đang đọc; nó không có nghĩa field đúng. chưa xác định không được tự đổi thành none, còn unresolved không được tự đổi thành negative.

## Từ Modality tới Pixel Data

Minh vẫn nhìn về viewer. Tôi bảo cậu hãy coi đường đi của pixel như một hàm có nhiều điểm có thể sai:

    bytes → transfer syntax → decoded samples → modality transform
          → photometric interpretation → window/VOI → tensor

Pixel Data trong DICOM được mã hóa; cách giải mã và diễn giải phụ thuộc Transfer Syntax cùng các thuộc tính mô tả ảnh, và pixel có thể được nén. Vì vậy một parser trả về một mảng số không đủ để kết luận mảng đó còn đúng ý nghĩa của object. (Nguồn 92) Transfer Syntax có thể quyết định byte order, biểu diễn giá trị và cách dữ liệu nén được đóng gói; decoder phải được kiểm tra phù hợp với object, không được ngầm coi mọi bytes là cùng một loại integer.

Sau khi giải mã, tôi yêu cầu manifest giữ Rows, Columns, NumberOfFrames, SamplesPerPixel, BitsAllocated, BitsStored, HighBit, signedness và các thuộc tính liên quan khi IOD yêu cầu. Đây là contract về dữ liệu vào, không phải lời hứa rằng mọi field đều có trong mọi modality. Huy thêm TransferSyntaxUID, PhotometricInterpretation, dtype, range quan sát được và trạng thái decoder. (Nguồn 92)

Photometric Interpretation mô tả cách đọc các mẫu pixel. Với ảnh đơn sắc, MONOCHROME1 và MONOCHROME2 có quy ước hướng giá trị sáng/tối khác nhau. Nếu code đảo polarity mặc định hoặc bỏ qua field, cùng một object có thể được nhìn như một ảnh khác. (Nguồn 93) Đây là lỗi semantic của ingest/display, chưa phải bằng chứng rằng một model “nhìn sai bệnh”.

### Rescale: stored value chưa chắc là giá trị modality

Trong các IOD áp dụng phép biến đổi modality, giá trị sau biến đổi được tính từ stored pixel value:

$$
y = mx + b
$$

Trong đó x là stored pixel value, m là Rescale Slope, b là Rescale Intercept, và y là giá trị modality sau biến đổi. (Nguồn 94) Công thức ngắn không cho phép ta áp dụng mù quáng: phải biết object/IOD có áp dụng transformation này hay không, field có mặt không, và version code đã đọc field nào.

Ví dụ tổng hợp: nếu x = 120, m = 2, b = -100, thì y = 2 × 120 − 100 = 140. Đây là phép tính minh họa, không phải giá trị của một ca. Nếu pipeline bỏ m và b, nó vẫn có thể tạo ra ma trận cùng kích thước, nhưng các con số không còn cùng semantic với đầu vào đã khai báo. (Nguồn 94)

### Window: cửa sổ hiển thị, không phải nhãn

Window Center và Window Width mô tả cách ánh xạ dải giá trị vào mức xám hiển thị; có thể có nhiều cặp window. Một biểu diễn tuyến tính đơn giản, chỉ để minh họa, là:

$$
w(y;c,q)=255\,\operatorname{clip}\left(\frac{y-(c-q/2)}{q},0,1\right)
$$

Ở đây y là giá trị sau rescale, c là Window Center, q là Window Width dương, clip cắt vào đoạn từ 0 đến 1, còn 255 là mức xám tối đa trong ví dụ 8-bit. Nếu y = 140, c = 100, q = 80, thì w = 255. Nếu y = 80, kết quả là 63,75, xấp xỉ 64 khi làm tròn. (Nguồn 95)

Con số 64 kia không phải “mức độ bất thường”. Windowing là lựa chọn presentation/VOI; nó làm thay đổi cách nhìn dải giá trị, không tự tạo thông tin chẩn đoán và không phải ground truth. (Nguồn 95) Nếu cần nhiều window, manifest phải ghi tất cả giá trị được cung cấp và quyết định chọn window nào.

### Pixel Spacing và đơn vị

Pixel Spacing mô tả khoảng cách vật lý giữa tâm các pixel, theo thứ tự row spacing rồi column spacing. Nếu field là [0.5, 0.8], cách đọc đúng trong ví dụ là 0,5 đơn vị theo chiều hàng và 0,8 theo chiều cột, thường được biểu diễn trong ngữ cảnh DICOM bằng millimetre nhưng phải tôn trọng định nghĩa của IOD và field cụ thể. (Nguồn 96)

Một công thức kích thước minh họa là:

$$
L_{row}=H\,s_{row},\qquad L_{col}=W\,s_{col}
$$

H là số hàng, W là số cột, s_row và s_col là hai thành phần Pixel Spacing, còn L_row và L_col là kích thước vật lý tương ứng. Với ma trận 512 × 256 và spacing [0.5, 0.8], kích thước theo cách tính đơn giản này là 256 × 204,8 đơn vị spacing. Đây không phải phép đo tổn thương; nó chỉ kiểm tra sự nhất quán giữa shape và metadata. Pixel Spacing thiếu hoặc sai không được “sửa” bằng resize rồi vẫn tuyên bố giữ nguyên đơn vị lâm sàng. (Nguồn 96)

Huy chốt: manifest phải lưu field gốc, field đã parse, đơn vị/ý nghĩa được khai báo, và quyết định biến đổi. “Đã resize về 224 × 224” không xóa được câu hỏi ảnh ban đầu là bao nhiêu millimetre trên mỗi pixel.

## H1: liên kết sai hay nhãn sai?

Minh đề xuất map label theo basename. Linh lắc đầu. Cô vẽ một Study có hai Series; một Series có nhiều Instance; một label report lại trỏ tới Study còn annotation trỏ tới một Instance.

“Nếu basename trùng sau khi export thì sao?” cô hỏi. “Nếu một Study có nhiều view? Nếu label nói về exam nhưng code huấn luyện coi mỗi file là một sample? Nếu một SOP Instance có hai dòng label từ hai nguồn?”

Tôi ghi sáu giả thuyết: link bằng filename sai; UID bị thay nhưng không nhất quán; acquisition/view không phủ intended use; pixel interpretation bị đổi; label trỏ sai cấp; hoặc split để cùng một bệnh nhân/Study lọt vào nhiều tập. Mỗi giả thuyết có test, expected observation, owner và stop condition. Không giả thuyết nào được giải bằng cách sửa file nguồn.

Linh nhấn mạnh rằng split phải phản ánh đơn vị khái quát hóa: nếu intended generalization là bệnh nhân mới, grouping theo patient là câu hỏi tối thiểu; nếu muốn tổng quát qua site, scanner, protocol hoặc thời gian, các trục đó cũng cần được ghi và kiểm tra. Đây là nguyên tắc điều tra, không phải bằng chứng đã có leakage trong ASCLEPIUS. (Nguồn 102)

## De-identification: xóa tên chưa xóa câu chuyện

Huy chuyển sang phần privacy. “Có người nói PatientName đã bị xóa,” anh nói, “nhưng handoff không ghi profile nào, version nào, UID được thay thế ra sao, và pixel đã được kiểm tra chưa.”

De-identification phải được coi là một transformation có profile, phiên bản, danh sách field giữ lại/thay thế/xóa, xử lý private tag, xử lý pixel và graphics, cùng đánh giá rủi ro theo context. DICOM cảnh báo bảo vệ data element theo confidentiality profile không tự bảo đảm toàn bộ Information Object đã de-identify hoặc được phép dùng cho mục đích mới. (Nguồn 97) Quyền đọc và mục đích sử dụng vẫn là phần của governance; header sạch không phải giấy phép.

Nếu thay UID trong các Instance liên quan, mapping mới phải nhất quán đủ để giữ linking cần thiết trong phạm vi được phép. Một Study mới với Series mới nhưng Instance còn tham chiếu UID cũ sẽ làm đứt graph; ngược lại, giữ mapping cũ ở nơi không được kiểm soát có thể mở rủi ro tái nhận diện. UID consistency bảo vệ khả năng truy vết nội bộ đã được phép, không chứng minh anonymity và không chứng minh link ban đầu đúng. (Nguồn 98)

Tôi viết hai dòng cạnh nhau: privacy transformation log khác semantic/linking provenance log. Dòng đầu ghi đã làm gì với PatientName, birth date, private tag, UID và visual content. Dòng sau ghi object đến từ đâu, link nào được giữ, link nào bị thay, label nối vào node nào, ai thực hiện và khi nào.

Burned-in PHI là ví dụ khiến cả phòng im lặng. Tên, mã bệnh nhân hoặc ngày tháng có thể xuất hiện trong pixel, overlay hay graphics. Cờ BurnedInAnnotation có thể là tín hiệu cần kiểm tra, nhưng không phải detector thần kỳ. DICOM có thảo luận về clean pixel data và clean graphics, đồng thời giới hạn rằng việc tìm và xóa visual identifier không được giải quyết bằng detector phổ quát của Standard. (Nguồn 99) Quy trình phải nói rõ đã kiểm tra bằng cách nào, trường hợp nào chưa kiểm tra, residual risk là gì, và ai có quyền đọc kết quả.

Lan bước vào đúng lúc Huy đang viết de-identified: yes.

“Bỏ chữ yes đi,” cô nói. “Viết profile: unresolved, pixel review: unresolved, UID policy: unresolved. Khi chưa có evidence, trạng thái đúng là chưa biết.”

## Dataset shift và những tín hiệu dễ dãi

Linh mở bảng acquisition_view. “Một label abnormal đang áp cho view nào, protocol nào, thời điểm nào? Nó đến từ report, adjudication, pathology, follow-up hay proxy? Người tạo label là ai? Có bất đồng không?”

Một annotation không chỉ là ô 0/1. Label provenance cần target definition, source, role/annotator, timestamp so với acquisition, protocol adjudication, missing/uncertain policy và maturity. Report-derived label có thể chứa ngôn ngữ và thói quen của site; adjudication cần biết ai đọc, đọc độc lập hay sau khi thấy kết quả khác; follow-up cần horizon và lý do không phải ca nào cũng có reference. DICOM nối acquisition với object, nhưng không tự biến report thành truth. (Nguồn 102)

Zech và cộng sự từng báo cáo hiệu năng của một mô hình phát hiện pneumonia thay đổi giữa các bệnh viện; nội bộ tốt không đủ để suy ra generalization qua site. (Nguồn 100) DeGrave và cộng sự nghiên cứu phát hiện COVID-19 trên radiograph và cho thấy mô hình có thể khai thác shortcut gắn với nguồn dữ liệu hoặc hospital thay vì tín hiệu bệnh, trong bối cảnh và các phép kiểm của nghiên cứu đó. (Nguồn 101) Hai kết quả này không phải validation cho ASCLEPIUS. Chúng là lý do để đặt câu hỏi về site, scanner, protocol, portable marker, crop, text overlay và thời gian thu thập.

Shortcut learning, theo khung tổng hợp của Geirhos và cộng sự, là xu hướng mô hình dùng tín hiệu dễ tối ưu nhưng không ổn định thay cho tín hiệu mà người thiết kế mong muốn. (Nguồn 103) Shortcut ở đây là hypothesis cần kiểm, không phải nhãn để gắn lên bất kỳ mô hình nào trước khi có test. Linh đề xuất metadata-only baseline, source/site classifier, crop hoặc overlay checks, kiểm tra khi đổi window/view và phân tích feature ngoài vùng giải phẫu. Những phép kiểm đó có thể làm lộ phụ thuộc đáng ngờ; chúng không tự chứng minh quan hệ nhân quả.

Oakden-Rayner và cộng sự thêm một nguy cơ khác: hidden stratification. Một label tổng hợp có thể che các subgroup lâm sàng hoặc biểu hiện khác nhau; aggregate metric vì vậy có thể trông ổn trong khi một subgroup quan trọng thất bại. (Nguồn 102) Label pneumonia hay abnormal chưa nói đủ nếu không biết định nghĩa, thời điểm, nguồn và các nhóm bị gộp. Linh thêm cột subgroup_known, support, uncertain và reference_maturity vào queue, nhưng không tự tạo subgroup từ tên file.

## Fixture tổng hợp: nhìn thấy kiểm tra, không nhìn thấy bệnh nhân

Minh hỏi liệu có thể chạy một kiểm tra nhỏ không. Tôi đồng ý với điều kiện đầu tiên: không gọi nó là DICOM parser và không gọi output là dataset evidence.

Fixture cục bộ dùng hai dictionary do script tự tạo. Một record trông hợp lệ; record kia cố ý có lỗi liên kết, Pixel Spacing bằng không, cờ burned-in PHI, metadata nhận dạng còn nguyên và label provenance thiếu. Script kiểm tra bảy nhóm điều kiện trên mỗi object: Study/Series/SOP UID linking, spacing dương, rescale, window, BurnedInAnnotation, trạng thái de-identification và presence của provenance. Tất cả input là simulated inputs; không dictionary nào là patient, file DICOM thật, label lâm sàng hay PACS export. (Nguồn 105)

Lần chạy local được ghi nhận trong artifact artifact thí nghiệm cục bộ CPython 3.15.2, standard library, không yêu cầu network, exit status 0; output quan sát được báo 14 checks trên hai object, 9 pass và 5 fail. (Nguồn 104) Kết quả này chỉ nói implementation của fixture đã phát hiện các điều kiện được người viết cài vào. Nó không chứng nhận DICOM conformance, de-identification, image quality, privacy, reference standard, model performance hay clinical safety. (Nguồn 104; 105)

Fixture không parse Transfer Syntax, VR, byte order, encapsulated pixel data, multi-frame object, modality-specific/private tags, overlay, burned-in text thật, UID generation, confidentiality profile hay access control. Pixel array chỉ là vài integer được đặt sẵn; arithmetic rescale/window chỉ minh họa; cờ BurnedInAnnotation không nhìn thấy PHI trong pixel; label check chỉ kiểm tra field có mặt, không xác minh annotator hay reference standard. (Nguồn 104; 105)

Tôi bảo Minh xem cả pass lẫn fail, nhưng không sửa input để làm đẹp output. Một audit tốt phải giữ lỗi như một object có provenance. Nếu check fail vì linking, trạng thái của object là hold; nếu spacing thiếu, đó là chưa xác định hoặc invalid, không mặc định [1,1]. Nếu label provenance thiếu, không được đẩy dòng ấy vào training chỉ vì pixel parse thành công.

## Reference standard không đến từ tên file

Lan vẽ một hàng trên bảng: object → acquisition/view → target definition → label source → reference protocol → timestamp/horizon → split.

“Nếu intended use là hỗ trợ review một finding tại thời điểm chụp,” cô nói, “reference phải nói finding nào, trong cửa sổ thời gian nào, ai adjudicate, và khi không đủ thông tin thì hệ thống làm gì. Không thể dùng một report xuất ra sau đó rồi giả vờ nó là ground truth tức thời.”

Reference standard phải được xác định theo intended use và endpoint trước split/evaluation. Có bài toán cần adjudication, có bài toán cần follow-up hoặc pathology; mỗi loại có sai lệch, missingness và time relation riêng. Claim đúng trong chapter này chỉ là thiết kế phải làm lộ nguồn và điều kiện của label, không phải ASCLEPIUS đã có reference standard. (Nguồn 102)

Nếu nhiều Instance từ một Study rơi vào train và test, metric có thể phản ánh việc nhận diện exam/site hơn là khái quát sang bệnh nhân mới. Nếu intended use là qua site, random split trong một site không trả lời câu hỏi đó. (Nguồn 100; 102)

Tuấn nhìn milestone mới. “Đầu ra tuần này là gì?”

Huy trả lời: “Read-only manifest, identity graph, unresolved queue, de-identification manifest và linking audit.”

“Không phải image score?”

“Chưa có object contract thì chưa có image score,” tôi nói. “Và không có label contract thì không có lý do để gọi một score là clinical.”

## Cánh cửa chỉ đọc

Cuối ngày, Huy viết pipeline contract: nhận input từ thư mục được cấp quyền hoặc fixture local, không tự tìm PACS; tạo manifest bất biến từ bản copy read-only; không sửa source object để vượt check; ghi SOP Class, Modality, Study/Series/SOP UID, frame, Transfer Syntax, pixel encoding, Photometric Interpretation, rescale, window và Pixel Spacing với trạng thái present/absent/uncertain; tách object/acquisition provenance khỏi label/reference provenance; giữ UID replacement và reference consistency trong audit trail được phép; đưa lỗi vào hold/unresolved queue; và không tạo tensor hoặc gọi model trước khi object contract, privacy review, intended use và label policy được xác nhận.

Đó là thiết kế pipeline của câu chuyện, không phải bằng chứng một bệnh viện đã chấp thuận. Huy sẽ phải nối nó với consent, access control và retention khi governance contract được mở; phần đó chưa được giải quyết trong phần 11.

Minh đóng viewer. Lần đầu trong ngày, cậu không hỏi “ảnh này trông thế nào?” mà hỏi “field nào cho biết nó là ảnh gì, và evidence nào cho phép tôi tin field đó?”

Huy ký tên vào manifest bằng version của pipeline, hash của source artifact và trạng thái mỗi liên kết. Anh không ghi bản đồ UID cũ–mới vào bảng chung; anh ghi rằng mapping tồn tại ở một nơi được kiểm soát và mỗi Instance liên quan phải dùng policy nhất quán. Nếu một link không giải được, link ấy được giữ là unresolved, không bị xóa để bảng trông sạch.

Tôi nhìn thư mục ban đầu. Ba file vẫn nằm đó, im lặng như lúc Huy mang tới. Chúng không nói chúng là ba mẫu độc lập, không nói label nào đúng, không nói pixel đã sạch, và càng không nói bệnh. Điều pipeline có thể làm là nói rõ nó biết gì, không biết gì, đã biến đổi gì, ai được phép đọc gì, và tại sao một liên kết được giữ lại.

Cuối ngày, Huy tạo một pipeline chỉ đọc, hợp pháp trong phạm vi dữ liệu được cấp quyền, rồi giữ linking audit cùng manifest thay vì chỉ giữ tensor cuối cùng. Handoff kế tiếp sẽ bắt đầu bằng object contract, de-identification review, label provenance và ranh giới truy cập; convolution có thể đợi. Ảnh không tự nói lên bệnh. Trước hết, pipeline phải nói nó là ảnh nào, đến từ đâu, được diễn giải theo đơn vị nào, và vì sao nó được phép đi tiếp.

## Tài liệu tham khảo

- **[91]** DICOM PS3.3 2026e, Information Model and IOD sections, official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/PS3.3.html (retrieved 2026-12-13); checked Patient/Study/Series/Instance hierarchy and UID attributes in Information Entity, General Study, General Series and SOP Common modules. Normative DICOM information model supporting Study/Series/Instance identity and relationships. Exact module requirements vary by IOD; identity does not establish diagnosis, label validity or access permission. (nguồn).
- **[92]** DICOM PS3.5 2026e, §8.1 Pixel Data and Related Data Elements, official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part05/chapter_8.html (retrieved 2026-12-13); checked §8.1 and Pixel Data/Transfer Syntax passages. Normative encoding guidance: Pixel Data interpretation depends on describing attributes and negotiated Transfer Syntax; compression may apply. Does not verify a particular decoder, file or clinical meaning. (nguồn).
- **[93]** DICOM PS3.3 2026e, Image Pixel Module, Photometric Interpretation (0028,0004), official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/chapter_C.html (retrieved 2026-12-13); checked Image Pixel Module/Photometric Interpretation definition and MONOCHROME behavior. Normative definition of photometric interpretation, including monochrome polarity conventions. Does not prove a display pipeline preserved the declared interpretation. (nguồn).
- **[94]** DICOM PS3.3 2026e, §C.11.1 Modality LUT Module, Rescale Intercept (0028,1052) and Rescale Slope (0028,1053), official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.html (mục C.11.1) (retrieved 2026-12-13); checked transformation definition and modality-specific applicability. Normative linear modality transformation for applicable IODs. Applicability depends on object/IOD; not a universal preprocessing rule. (nguồn). *Ghi chú kiểm tra liên kết (2026-12-15): Liên kết cũ trả về 404; mục C.11.1 nằm trong trang C.11.*
- **[95]** DICOM PS3.3 2026e, §C.11.2 VOI LUT Module, Window Center (0028,1050) and Window Width (0028,1051), official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.2.html (retrieved 2026-12-13); checked window transformation, VM and display semantics. Normative VOI/window display transformation. Windowing is presentation, not new clinical information or ground truth; multiple values and modality-specific behavior require care. (nguồn).
- **[96]** DICOM PS3.3 2026e, §C.7.6.3.1.2 Image Position and Image Orientation and Pixel Measures Functional Group, Pixel Spacing (0028,0030), official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.3.html (retrieved 2026-12-13); checked Pixel Spacing definition/order and physical spacing semantics. Normative physical spacing metadata. Presence and meaning depend on the relevant IOD/functional group; it does not repair incorrect metadata or justify arbitrary resampling. (nguồn).
- **[97]** DICOM PS3.15 2026e, §E.1 Basic Application Level Confidentiality Profile, official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html (retrieved 2026-12-13); checked warning that attribute de-identification does not guarantee de-identification of the Information Object and context/risk discussion. Normative de-identification limitation. Profile conformance is not a complete privacy/risk assessment and does not by itself authorize a dataset. (nguồn).
- **[98]** DICOM PS3.15 2026e, §E.1 Basic Application Level Confidentiality Profile, UID consistency and related Instance requirements, official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html (retrieved 2026-12-13); checked UID consistency passage and replacement rules. Normative requirement/guidance for internally consistent replacement UIDs across related protected Instances. Consistency preserves linking; it is not proof of correct patient linkage or anonymity. (nguồn).
- **[99]** DICOM PS3.15 2026e, §E.1 Basic Application Level Confidentiality Profile, burned-in identification and Clean Pixel Data/Clean Graphics discussion, official HTML: https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html (retrieved 2026-12-13); checked burned-in pixel/graphics passage and limitation that locating/removing visual identifiers is outside the Standard. Normative privacy warning for burned-in PHI and overlays/graphics. The Standard does not supply a universal detector; a project must validate its de-identification process and residual risk. (nguồn).
- **[100]** Zech JR et al. Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs: a cross-sectional study. PLOS Medicine. 2018;15(11):e1002683. Open-access publisher full text: https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002683 (retrieved 2026-12-13); checked Abstract, Results, Methods and Discussion on cross-hospital generalization and site differences. Empirical cross-hospital study supporting dataset/site shift concerns for chest-radiograph pneumonia detection. Scope is the studied model/data/task; it does not validate ASCLEPIUS or prove a universal failure mode. (nguồn).
- **[101]** DeGrave AJ et al. AI for radiographic COVID-19 detection selects shortcuts over signal. Nature Machine Intelligence. 2021;3:610–619. Open-access author preprint: https://www.medrxiv.org/content/10.1101/2020.09.13.20193565v1 (retrieved 2026-12-13); publisher DOI record: https://doi.org/10.1038/s42256-021-00338-7. Checked abstract, Methods/Results and shortcut/source-control analyses. Empirical study showing shortcut reliance in a COVID-19 radiograph setting. Preprint/version and pandemic dataset limitations apply; it supports audit hypotheses, not a universal causal claim or ASCLEPIUS result. (nguồn).
- **[102]** Oakden-Rayner L et al. Hidden stratification causes clinically meaningful failures in machine learning for medical imaging. Proceedings of the ACM Conference on Health, Inference, and Learning. 2020. Open-access author manuscript: https://arxiv.org/abs/1909.12475 (retrieved 2026-12-13); checked abstract and sections on hidden stratification, subgroup performance and clinical failure examples. Methodological/empirical analysis of aggregate labels hiding clinically important subgroups. The examples and tasks are specific; it does not define ASCLEPIUS reference standard. (nguồn).
- **[103]** Geirhos R et al. Shortcut learning in deep neural networks. Nature Machine Intelligence. 2020;2:665–673. Open-access preprint: https://arxiv.org/abs/2004.07780 (retrieved 2026-12-13); checked abstract and sections defining shortcut learning and evaluation implications. Review/framework for shortcut learning and non-robust cues. It is not a radiology cohort result and cannot identify a particular shortcut without task-specific tests. (nguồn).
- **[104]** Observed stdout artifact from a deterministic repository-local CPython standard-library run of dicom_pipeline_fixture.py. Two invented DICOM-like metadata records exercise Study/Series/SOP UID linking, positive PixelSpacing, rescale slope/intercept, windowing, BurnedInAnnotation, de-identification metadata, and label-provenance presence; the output reports 9 passed and 5 failed checks across 14 checks. This is implementation/fixture behavior only, not DICOM conformance, privacy, image quality, clinical, label, model, or deployment evidence. (quan sát cục bộ từ thí nghiệm).
- **[105]** The script invents all metadata, UID strings, pixel integers, expected links, PHI-like fields, de-identification values and label provenance. One record is intentionally safe-looking and one intentionally unsafe/incomplete so audit failures are observable. No dictionary represents a patient, a real DICOM object, a clinical label, a PACS export, or an approved de-identification profile. (mô phỏng).
