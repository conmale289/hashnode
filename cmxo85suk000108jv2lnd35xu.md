---
title: "Chương 39: PROMETHEUS — Giải phẫu một kiến trúc Predictive Healthcare"
datePublished: 2026-12-15T04:52:02.972Z
cuid: cmxo85suk000108jv2lnd35xu
slug: predictive-healthcare-ch039
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Minh vẽ một hộp giữa bảng, nối “dữ liệu” với “bảng điều khiển”. Anh đề xuất thay NEWS2 và đường ống ứng viên bằng một dịch vụ mô hình sâu duy nhất, vì nó mới hơn.

“Ít hộp thì dễ hiểu, chỉ còn một hợp đồng phục vụ,” anh nói.
Trên sơ đồ không có thành phần hiệu chuẩn, kho quản lý phiên bản hay cổng an toàn.

“Thế khi dịch vụ ấy hỏng, ai được báo và người bệnh được chăm sóc thế nào?” Lan hỏi. Minh nhìn lại sơ đồ. Câu hỏi chưa có chỗ để trả lời.

Hôm trước chúng tôi vừa xem kết quả có thể đến muộn hoặc bị ghi đè ra sao. Hôm nay Nam, Huy và cả nhóm ghép những thiết kế đã bàn thành kiến trúc tham chiếu trên giấy. PROMETHEUS là dự án hư cấu, chưa được xác thực lâm sàng, chưa chọn tập dữ liệu hay huấn luyện trên dữ liệu thật. Không hệ thống, máy chủ, kho dữ liệu, kho quản lý mô hình hay mô hình nào được dựng hoặc chạy trong buổi này.
Nam nhắc lại câu chốt của buổi trước: “Vậy phiên sau ta mổ từng ranh giới một.” Huy chồng ba cột đồng hồ: “Ranh giới đầu tiên: đồng hồ nào được phép nói thay đồng hồ nào?” Tôi ghi thêm quy tắc truy vết: mỗi thành phần phải có cấp độ, một trách nhiệm, một ranh giới vượt qua và ít nhất một hồ sơ quyết định; thiếu một điều là lỗi của sơ đồ.

Hợp đồng nghiên cứu tạm thời xét tổn thương thận cấp mới phát trong sáu giờ. Nó thay cho ứng viên chuyển ICU ngoài kế hoạch trong phần việc từ đây vì có định nghĩa vận hành đầy đủ nhất trong các ứng viên đã bàn. Ứng viên cũ chưa bị bác. Nhóm cũng chưa chọn mô hình, ngưỡng, chính sách cảnh báo, mức dịch vụ, chi phí hay nhà cung cấp.

## Chấm một bản nháp trước khi sửa

Linh đề nghị đánh giá đúng câu Minh vừa nêu. Mỗi tiêu chí có điều kiện đạt ghi trước. Nếu câu đề xuất hoặc hồ sơ kèm theo không nói tới điều kiện ấy, tiêu chí trượt. Trọng số do nhóm chọn để phép tính được rõ ràng.

| Mã | Tiêu chí | Điều kiện đạt | Phán quyết | Trọng số |
|---|---|---|---|---|
| C0 | Nêu tên mục tiêu và đơn vị thay thế | Nêu thứ bị thay và đơn vị thay thế | ĐẠT | 1 |
| C1 | Giữ ranh giới an ninh | Đồng ý/ủy quyền, ít quyền nhất ở cửa và giữa dịch vụ | TRƯỢT | 2 |
| C2 | Giữ ranh giới an toàn | Cổng an toàn, người rà soát, dự phòng còn trên đường đi | TRƯỢT | 2 |
| C3 | Giữ ranh giới dữ liệu | Một quy tắc theo thời điểm, nguồn công bố và hệ thống dùng được ≤ mốc | TRƯỢT | 2 |
| C4 | Tách hiệu chuẩn/bất định | Xác suất hiệu chuẩn và bất định là thành phần riêng | TRƯỢT | 1 |
| C5 | Kế toán gánh nặng cảnh báo | Chính sách và sổ gánh nặng còn | TRƯỢT | 1 |
| C6 | Vòng đời trôi | Giám sát trôi, đối thủ trong bóng trước thăng hạng | TRƯỢT | 1 |
| C7 | Dự phòng khi hỏng | Hỏng nhìn thấy; chăm sóc chuẩn tiếp tục | TRƯỢT | 2 |
| C8 | Đăng ký/quay lui | Phiên bản, bí danh, con trỏ quay lui | TRƯỢT | 1 |
| C9 | Chất lượng hồ sơ quyết định | Phương án, đánh đổi, liên kết bằng chứng | TRƯỢT | 1 |
| C10 | Kỷ luật phạm vi | Tự khai thiết kế giấy, chưa chọn ngưỡng | TRƯỢT | 1 |

Chỉ điều kiện gọi tên thứ bị thay và đơn vị thay thế được đáp ứng. Kết quả là đạt 1/11 tiêu chí, trượt 10/11. Các trọng số cộng lại thành 1+2+2+2+1+1+1+2+1+1+1 = 15. Phần đạt là 1, phần trượt là 14, nên điểm có trọng số là 1/15. Đây là phép cộng theo bảng kiểm đã chọn, không đo giá trị lâm sàng của mô hình.

Linh giải thích hệ quả của các ô trượt. Thiếu kiểm soát quyền có thể đưa dữ liệu sai thẩm quyền vào đường đi. Thiếu kiểm tra thời điểm có thể cho mô hình dùng kết quả chưa đến. Thiếu hiệu chuẩn, mô tả bất định và theo dõi gánh nặng khiến điểm số khó được diễn giải hoặc dùng trong quy trình cảnh báo. Thiếu giám sát, quản lý phiên bản và quay lui khiến nhóm khó phát hiện hay khắc phục phiên bản có vấn đề. Thiếu phương án thay thế và giới hạn phạm vi khiến quyết định không đủ căn cứ. Thiếu người rà soát và dự phòng có thể để cảnh báo đi thẳng vào luồng hoặc để lỗi dự báo ảnh hưởng chăm sóc.

Minh gạch cụm “vì nó mới hơn”. “Tôi chưa so sánh phương án và cũng chưa chỉ ra bằng chứng. Tôi rút lý do ấy.” Cả nhóm giữ bản nháp để sửa, thay vì coi điểm số là kết luận về mọi mô hình sâu.

## Vẽ hệ thống để thấy ranh giới

Huy bắt đầu từ ba thời điểm đã gặp ở buổi trước. Sự kiện xảy ra khi nào, nguồn công bố khi nào, và hệ thống nhận được khi nào là ba câu hỏi khác nhau. Nam bổ sung thứ tự xử lý dự kiến. Dữ liệu được kiểm tra trước, sự kiện trùng bị chặn theo mã ổn định, rồi mới phân loại theo mốc nước. Lỗi phục vụ phải hiện ra, không thể để điểm cũ trông như điểm hiện hành.
Khung tài nguyên chỉ được dùng ở mức tài nguyên; chúng tôi không suy ra máy chủ hay cơ chế vận chuyển. Hai người gom các thành phần theo nhóm nạp/tích hợp, truyền phát, kho thời gian, kho đặc trưng, dự báo, quản trị, an toàn và bằng chứng; mức mã vẫn là chỗ trống chỉ có tên.

Chúng tôi dùng [C4](https://c4model.com/abstractions) để tổ chức bản vẽ. Mức ngữ cảnh đặt hệ thống cạnh người dùng và hệ thống bên ngoài. Mức vùng chứa phân chia các ứng dụng hoặc kho dữ liệu dự kiến chạy riêng. Bên trong là thành phần, cuối cùng mới tới phần tử mã. Cách hiểu về ngữ cảnh và đơn vị chạy riêng là chú giải cho thiết kế này. Chúng tôi chỉ nêu tên mức mã vì chưa có mã để gán lớp hay hàm. Một cách chia khác vẫn có thể hợp lý nếu được giải thích.

## Hai mươi bảy thành phần trên giấy

Mỗi hàng dưới đây có trách nhiệm và ranh giới riêng. Các tên viết tắt chỉ những vùng trên bản vẽ, không phải dịch vụ đã tồn tại.

| # | Thành phần | Cấp [thiết kế] | Trách nhiệm | Ranh giới |
|---|---|---|---|---|
| 1 | Clinical Data Sources | Ngữ cảnh, ngoài | Phát sinh sự kiện ngoài hệ thống | Ngữ cảnh→ING |
| 2 | FHIR Integration | Vùng ING | Nối nạp khung FHIR | An ninh cửa vào |
| 3 | Consent and Authorization | Thành phần trong ING | Kiểm trước nạp/gọi dịch vụ | An ninh |
| 4 | Clinical Event Streaming | Vùng STREAM | Chở sự kiện, giữ ba đồng hồ | Trục thời gian |
| 5 | Data Validation | Thành phần trong STREAM | Kiểm trước, cách ly kèm lý do | Chất lượng dữ liệu |
| 6 | Temporal Data Store | Vùng TEMPORAL | Giữ ba đồng hồ và phiên bản | Thời gian/phiên bản |
| 7 | Clinical Feature Store | Vùng FEATURE | Vật chất hóa một quy tắc điểm-theo-thời-gian | Đúng thời điểm |
| 8 | Prediction Engine | Vùng PRED | Điều phối chấm, bàn cho SAFE | PRED→SAFE |
| 9 | Statistical Model Services | Thành phần trong PRED | Khe thống kê ứng viên; chưa chọn | Nội bộ PRED |
| 10 | Machine Learning Services | Thành phần trong PRED | Khe học máy ứng viên; chưa chọn | Nội bộ PRED |
| 11 | Deep Learning Services | Thành phần trong PRED | Khe học sâu; mới không phải tiêu chí chọn | Nội bộ PRED |
| 12 | Time-series Model Services | Thành phần trong PRED | Khe chuỗi thời gian; chưa chọn | Nội bộ PRED |
| 13 | Survival Analysis Services | Thành phần trong PRED | Khe sống sót; chưa chọn | Nội bộ PRED |
| 14 | Multimodal Prediction Services | Thành phần trong PRED | Khe hợp nhất; không khẳng định đầu vào | Nội bộ PRED |
| 15 | Kho quản lý mô hình | Vùng GOV | Giữ phiên bản, bí danh, thẻ (khái niệm) | Quản trị |
| 16 | Calibration Engine | Thành phần trong PRED | Hậu kỳ hiệu chuẩn, tách xếp hạng/ngưỡng | Ngữ nghĩa đầu ra |
| 17 | Uncertainty Engine | Thành phần trong PRED | Khe đầu ra bất định; chưa chọn cách | Ngữ nghĩa đầu ra |
| 18 | Explainability Engine | Thành phần trong PRED | Khe giải thích; không phải chứng minh nhân quả | Ngữ nghĩa đầu ra |
| 19 | Alert Policy Engine | Thành phần trong SAFE | Đánh giá chính sách; chưa chọn ngưỡng | An toàn lâm sàng |
| 20 | Clinical Safety Gateway | Vùng SAFE | Cổng giữ/chế áp/gắn cờ trước hiển thị | An toàn lâm sàng |
| 21 | Human Review | Ngữ cảnh; hàng đợi trong SAFE | Người ở trên hệ thống; hàng đợi là bề mặt trong | Thẩm quyền |
| 22 | Evidence Store | Vùng EVID | Lưu bằng chứng liên kết phiên bản/quyết định | Bằng chứng/kiểm toán |
| 23 | Clinical Workflow Integration | Vùng SAFE; luồng ngoài là ngữ cảnh | Bàn kết quả đã qua cổng ra ngoài | Lâm sàng, biên |
| 24 | Audit Trail | Vùng EVID | Ghi quyết định, chế áp, thăng hạng | Bằng chứng/kiểm toán |
| 25 | Observability | Vùng EVID | Bộ đếm rời, lý do cách ly, lỗi phục vụ | Vận hành |
| 26 | MLOps | Vùng GOV | Khe phát hành/vận hành; không công cụ nào | Quản trị/vận hành |
| 27 | Model Governance | Thành phần trong GOV | Cổng phê duyệt thăng hạng | Quản trị |


## Hồ sơ quyết định

Một quyết định kiến trúc cần có lý do để người đến sau hiểu vì sao nhóm chọn cách ấy và phải trả giá gì. [Hồ sơ quyết định kiến trúc](https://adr.github.io/) ghi lại lựa chọn cùng lý do. Trang nhóm đọc chỉ mô tả mục đích của hồ sơ, không cung cấp mẫu trường chi tiết; vì thế với bài tập này chúng tôi tự thêm số/tựa, trạng thái, ngữ cảnh-yêu cầu, quyết định, phương án xét, hậu quả, chế độ hỏng, liên kết bằng chứng, ranh giới và việc còn phải kiểm chứng. Từ vựng trạng thái và trạng thái Đề xuất là quy ước của sách. Cả 11 hồ sơ đều ở trạng thái đề xuất.

| Hồ sơ | Ngữ cảnh và quyết định | Phương án đã xét | Chế độ hỏng | Liên kết |
|---|---|---|---|---|
| ADR-01 Gán C4 | Truy vết 27 thành phần. Lấy bảng trên, tám vùng chứa; mã chỉ nêu tên | Nguyên khối; mỗi phần một vùng; chia khác | Sơ đồ không ranh giới | Ký hiệu C4; bàn giao mổ ranh giới |
| ADR-02 Đồng ý ở ING | Không chảy khi chưa kiểm. Kiểm ở ING và ít quyền nhất | Chỉ biên; chỉ PRED; hộp trang trí | Chảy không hợp lệ | FHIR tham chiếu; yêu cầu sách |
| ADR-03 Kiểm→khử lặp→mốc nước | Lớp hỏng rời theo ưu tiên. Cách ly, chặn lặp chỉ đếm, rồi phân loại | Theo đến nơi bỏ sẵn có; lặp sau mốc; điền âm thầm | Hỏng vào đặc trưng; áp lặp; muộn đội đúng hạn | Khái niệm mốc nước; thiết kế nhật ký giả định |
| ADR-04 Tách hai kho | Một quy tắc cho ngoại tuyến/phục vụ. TEMPORAL giữ đồng hồ/phiên bản; FEATURE lọc sự kiện, công bố và dùng được tại hệ thống ≤ mốc, TTL quét ngược, chọn bản đã biết; không hỗ trợ phải lỗi | Một kho; chỉ thời gian sự kiện; hai quy tắc | Thay đồng hồ; rò sau mốc | Nối điểm-theo-thời-gian tài liệu |
| ADR-05 PRED nhiều khe | Không chọn vì mới. Sáu khe ứng viên, chưa chọn; không hiển thị trực tiếp | Sâu duy nhất thay thế; thống kê duy nhất; hộp đen | Cũ/lệch phiên bản đội hiện hành | Hợp đồng kết quả; cổng sẵn có |
| ADR-06 Tách ba động cơ hậu kỳ | Xếp hạng≠hiệu chuẩn≠bất định≠hành động. Ba thành phần riêng; cách chưa chọn | Điểm thô làm xác suất; gộp ngưỡng; giải thích làm bằng chứng | Đọc điểm thành chắc chắn/chứng minh | Kỷ luật tách ngữ nghĩa đầu ra |
| ADR-07 Cổng đăng ký | Đích chỉ đổi qua cổng. Bảy bước mục dưới | Lật bí danh; tự thăng; xóa cũ | Bí danh sai/chưa xác minh | Khái niệm phiên bản/bí danh; đánh giá sớm |
| ADR-08 Cổng an toàn | Tới người trước hành động; hỏng không chặn chăm sóc. Chuỗi PRED→chính sách→cổng→người; dự phòng không điểm | Qua thẳng; chế áp vô hình; ngưỡng giấu trong mô hình | Cảnh báo lọt; chế áp vô hình; muộn biện minh ngược | Theo dõi cảnh báo; chạy câm trước luồng sống; ý kiến Lan; hợp đồng thận |
| ADR-09 EVID liên kết | Vết rời cho quyết định/lỗi. Ba vùng chứa liên kết phiên bản-hồ sơ-bằng chứng | Một log; bằng chứng rời phiên bản; không bộ đếm | Mất vết; hỏng im lặng | Bộ đếm rời; dòng dõi khái niệm |
| ADR-10 Tự xây/mua và NFR | NFR là yêu cầu chờ kiểm. Quyết theo vùng chứa bằng hồ sơ tương lai; đa thuê bao còn mở | Mua trọn chưa chọn; tự xây hết; tự thăng | Tự thăng; mất kế toán tải/chi phí | Bảng NFR; cấm tự thăng |
| ADR-11 Giữ NEWS2 | Thay thế cần bằng chứng. Bác nháp sâu-duy-nhất như đã viết; giữ NEWS2 làm mốc giấy | Thay ngay; giữ mốc, thăm lại bằng bóng | Thay vì mới; điểm hỏng im lặng duy nhất | Điểm 1/11, 1/15; thang bằng chứng |

## Kiểm kê mô hình

Linh hỏi: “Ta có đang tính một bộ ước lượng, một bộ phát hiện bất thường và một mô hình dự báo cá nhân như thể chúng làm cùng việc không?” Chúng tôi phân loại theo vai trò trước khi cộng. Có mặt trong kiến trúc nghĩa là có chỗ cho ứng viên hoặc cho thành phần hiệu chuẩn và bất định. Không họ nào được chọn cho PC001 chỉ vì được kể tên.

| # | Họ | Khe | Trạng thái/Lý do |
|---|---|---|---|
| 1 | Logistic regression | Thống kê/ML | Ứng viên; nền xác suất minh bạch |
| 2 | Decision trees, random forest, gradient boosting | ML | Ứng viên; so sánh cùng chia tách |
| 3 | Anomaly detectors (clustering, Isolation Forest, LOF, one-class SVM) | Ngoài PRED rủi ro | Loại/trì hoãn; hiếm ≠ xác suất/chẩn đoán |
| 4 | Signal/classical time-series (lọc nhân quả, phổ, ARIMA, CUSUM/EWMA) | Time-series | Ứng viên; dự báo tín hiệu ≠ biến cố |
| 5 | MLP | ML/Deep | Ứng viên; không chọn kiến trúc |
| 6 | CNN/TCN | Deep/Time-series | Ứng viên; mẫu cục bộ nhân quả |
| 7 | RNN/LSTM/GRU-D | Time-series/Deep | Ứng viên; nêu giả định thiếu vắng/thời gian |
| 8 | Attention/Transformer masked | Deep | Ứng viên; mask/sẵn có là nghĩa vụ ngoài |
| 9 | EHR Transformers (BEHRT/Med-BERT) | Deep/Multimodal | Ứng viên giấy; không chạy pretrained |
| 10 | Cox/AFT/competing-risk, Kaplan–Meier, Aalen–Johansen | Statistical/Survival | Ứng viên; KM chỉ ước lượng |
| 11 | DeepSurv/DeepHit/discrete-time | Survival/Deep | Ứng viên giấy; hiệu chuẩn tách riêng |
| 12 | Calibration/conformal (Platt/isotonic/temperature, split conformal) | Calibration/Uncertainty Engine | Chỉ-động-cơ; bao bọc không dự báo |

Trong 12 họ được liệt kê, 10 là ứng viên, một chỉ nằm trong thành phần hiệu chuẩn hoặc bất định, và một bị loại hoặc trì hoãn ở vai dự báo rủi ro. Như vậy 10 + 1 = 11 họ có mặt trong kiến trúc, thêm 1 họ bị loại hoặc trì hoãn thành 12. Kaplan–Meier thuộc họ thứ 10 ở vai trò ước lượng, không được tính thêm là một họ bị loại khi xét vai dự báo cá nhân.

Nếu tính thêm hai dòng ngoài danh sách, NEWS2 được giữ làm mốc so sánh và đề xuất thay toàn bộ bằng một dịch vụ học sâu bị bác như đã viết. Tổng lúc này là 12 dòng được giữ hoặc có mặt, 2 dòng bị loại hoặc trì hoãn, cộng 14. Hai mẫu số trả lời hai câu hỏi khác nhau. NEWS2 là điểm cảnh báo sớm từ sinh hiệu thường quy, không phải mô hình dự báo tổn thương thận cấp. Giữ nó làm mốc trên giấy không chứng minh nó vượt trội.

Bất kỳ họ nào dùng đầu vào chưa có tại mốc đều phải chờ đáp ứng điều kiện thời gian. Tương tự, điểm thô không được gọi là xác suất đã hiệu chuẩn chỉ vì được dùng để xếp hạng.

## Đưa một phiên bản vào sử dụng

Trong thiết kế của nhóm, kho quản lý mô hình dùng tên mô hình duy nhất, phiên bản bắt đầu từ 1 rồi tăng dần, thẻ và siêu dữ liệu. Một bí danh như “champion” trỏ tới một phiên bản và có thể được chuyển sang phiên bản khác. Kho cũng cần giữ dòng dõi, hỗ trợ so sánh, quay lui và quản lý song song. Tên môi trường Staging và Production chỉ là ví dụ. Quyền truy cập theo vai trò còn phụ thuộc nền lưu trữ hoặc dịch vụ phù hợp. Nhóm chưa chạy MLflow hay tạo phiên bản và bí danh thật cho PROMETHEUS.

Quy trình đề xuất gồm bảy bước. Đăng ký phiên bản, gắn trạng thái chờ xác minh, thu bằng chứng so sánh đối thủ chạy trong bóng, ghi phê duyệt quản trị, chuyển “champion”, giữ khả năng đưa bí danh về phiên bản trước, rồi ghi vết kiểm toán. Riêng việc đổi bí danh không đủ để kết luận phiên bản đã được phê duyệt.

Đánh giá lâm sàng sớm còn phải xem mục đích sử dụng, luồng và thời điểm, an toàn, sai sót và yếu tố con người. [DECIDE-AI](https://doi.org/10.1038/s41591-022-01772-9) là hướng dẫn báo cáo cho đánh giá lâm sàng giai đoạn sớm. Việc chạy trong bóng được đề xuất ở đây chưa đủ để nhận là tuân thủ hướng dẫn ấy.

## Những ranh giới cần được bảo vệ

**An ninh.** Khung quan sát ở đây chỉ dùng trong phạm vi phần tài liệu nhóm đã đọc; nó không xác lập máy chủ, vận chuyển, xác thực hay vòng đời thật. Kiểm tra đồng ý và quyền truy cập được đặt trước bước nạp cũng như trước các cuộc gọi giữa dịch vụ. Mỗi dịch vụ chỉ nên nhận dữ liệu cần cho nhiệm vụ của nó. Đây là yêu cầu thiết kế chưa được kiểm thử. Việc dùng khung tài nguyên FHIR ở cửa vào cũng chưa xác lập máy chủ, cơ chế truyền, xác thực hay vòng đời thực tế.

**Dữ liệu.** Huy hỏi: “Nếu nguồn công bố kết quả trước mốc, nhưng đường truyền đưa nó đến sau mốc thì sao?” Chỉ lưu giờ nguồn công bố sẽ làm phép nối hồi cứu tưởng hệ thống đã biết.

TEMPORAL giữ thời điểm sự kiện, thời điểm nguồn công bố, thời điểm đến cùng phiên bản và trạng thái. Khi dựng đặc trưng cho cả huấn luyện ngoại tuyến lẫn phục vụ, FEATURE yêu cầu sự kiện không muộn hơn mốc, nằm trong khoảng nhìn lùi TTL tính riêng cho từng hàng thực thể, nguồn đã công bố và dữ liệu đã thực sự dùng được tại hệ thống chấm điểm trước hoặc đúng mốc. Dùng được bao gồm giao nhận và xử lý thành công. Phải chọn phiên bản và trạng thái đã biết tại mốc. Nếu không hỗ trợ bộ lọc cần thiết, phép dựng phải báo lỗi.

Ví dụ nguồn công bố lúc 10:04, hệ thống nhận lúc 10:20, còn mốc dự báo là 10:10. Kết quả chưa thể được dùng ở mốc đó, dù giờ công bố đã qua. Khi thiếu lịch sử nhận hoặc xử lý, không thể tái dựng chính xác điều hệ thống đã biết. Phải ghi rõ giả định và giới hạn, thay vì mặc nhiên cho rằng hai thời điểm trùng nhau. Trong ví dụ chương trước, giờ công bố và giờ đến của các sự kiện duy nhất trùng nhau nên các kết quả đã tính không đổi.

[Phép nối theo thời điểm của Feast](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) giúp tái hiện giá trị đặc trưng theo thời điểm của từng hàng thực thể. Tài liệu ấy không tự bảo đảm xử lý mọi trường hợp nhận trễ hoặc hiệu đính. Quy tắc dùng chung cho huấn luyện và phục vụ ở đây là yêu cầu do nhóm đặt ra.
Trong phần tài liệu trực tuyến nhóm đã đọc, nguồn chỉ cho phép nói rằng một giá trị đã được phục vụ; nó không tự chứng minh toàn bộ quy tắc nhận trễ hay hiệu đính. Vì vậy quy tắc phục vụ ở đây vẫn là quy ước thiết kế của nhóm, không phải thuộc tính đã đo của một hệ thống.

**An toàn lâm sàng.** Lan chỉ vào đường từ dự báo tới người sử dụng. “Một kết quả đến muộn không thể biện minh cho quyết định đã đưa ra trước khi nó có mặt. Dự báo phải tới rà soát của người trước hành động. Và nếu đường dự báo hỏng, chăm sóc tiêu chuẩn vẫn phải tiếp tục.”

Vì thế đường đi đề xuất là PRED → chính sách cảnh báo → cổng an toàn → người rà soát và luồng lâm sàng. Chỉ kết quả đã qua cổng mới được hiển thị như một hành động; quyết định giữ lại, chế áp hay hiển thị đều phải có dấu vết. Khi dự báo hỏng, bị từ chối hoặc quá cũ, lỗi cần hiện bằng cờ hay bộ đếm. Phương án dự phòng là không có điểm dự báo, trong khi chăm sóc tiêu chuẩn tiếp tục. Ngưỡng, cách chế áp, hành động cụ thể và người có thẩm quyền quyết định cuối cùng vẫn chưa được xác định.

**Tổ chức.** Nam phụ trách góc nhìn nền tảng và vận hành, gồm truyền phát, quan trắc và các câu hỏi về quy mô, chi phí. Huy tập trung vào tích hợp, các đồng hồ và quy tắc dữ liệu. Lan giữ góc nhìn lâm sàng về dự phòng, kết quả muộn và thẩm quyền. Phương phụ trách mảng quản trị dữ liệu nhưng không nhận việc trong buổi này. Ai sở hữu bước phê duyệt ở các quyết định về quyền truy cập, phiên bản và tự xây hay mua vẫn chưa được phân công; các ô sở hữu tương ứng trong ADR-02, ADR-07 và ADR-10 để trống.

## Yêu cầu phi chức năng — chỉ yêu cầu, không con số

Một yêu cầu phi chức năng mô tả điều hệ thống cần làm khi vận hành, chẳng hạn chịu tải hay phục hồi sau sự cố. Viết yêu cầu lên giấy chưa cho biết hệ thống đáp ứng được đến đâu. Bảng ghi các kiểm chứng còn thiếu, còn mục tiêu số, mức dịch vụ, chi phí và nhà cung cấp chưa được chọn.

| Yêu cầu | Yêu cầu thiết kế | Kiểm chứng còn thiếu |
|---|---|---|
| Khả dụng | Hỏng nhìn thấy, không chặn chăm sóc | Diễn tập hỏng; ngân sách lỗi trống |
| Mở rộng ngang | Đơn vị mở rộng từng vùng; áp lực ngược tường minh, cấm âm thầm | Kiểm tải; chưa đo |
| Đa thuê bao | Tách khách thuê ở mọi biên nếu có; bản thân mô hình còn mở | Kiểm cô lập; quyết định mô hình |
| Khôi phục thảm họa | Đăng ký/kho bằng chứng/vệt khôi phục nhất quán | Diễn tập khôi phục; không số mục tiêu |
| Chi phí | Kế toán theo vùng chứa/giai đoạn | Đo giả lập; không số chi phí |
| Tự xây/mua | Quyết theo vùng chứa bằng hồ sơ, ghi mức phụ thuộc và lối thoát | Đánh giá nguyên mẫu; không chọn sản phẩm |

Chúng tôi kết thúc với các ranh giới rõ hơn bản vẽ đầu buổi. Kết quả dự báo không đi thẳng tới hành động. Hai kho có trách nhiệm khác nhau. Mỗi phiên bản cần dấu vết và khả năng quay lui. Bản nháp thay thế bằng một dịch vụ học sâu bị bác theo chính điều kiện đã nêu, còn NEWS2 được giữ làm mốc so sánh trên giấy, chưa có bằng chứng để tuyên bố vượt trội.

Bản kiến trúc có 27 thành phần và 11 hồ sơ đề xuất, nhưng vẫn còn những câu hỏi về ngưỡng, chính sách, mục tiêu phi chức năng, nhà cung cấp, phương pháp bất định và giải thích, mô hình thuê bao, ngăn xếp phục vụ và người quyết định cuối. Hợp đồng thận mới phát vẫn là hợp đồng tạm thời; trạng thái ứng viên trước đó không được nâng lên chỉ vì đã vẽ kiến trúc.

Lan hỏi: “Nếu điểm số đúng mà không còn bước người an toàn nào tiếp theo, thì dự báo ấy đáng giá bằng gì?”

## Tài liệu tham khảo và đọc thêm

- [C4 model — Abstractions](https://c4model.com/abstractions), các mức trừu tượng khi vẽ kiến trúc.
- [Architectural Decision Records](https://adr.github.io/), ghi lại quyết định kiến trúc và lý do.
- [Feast — Point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins), phép nối đặc trưng theo thời điểm từng hàng.
- [DECIDE-AI](https://doi.org/10.1038/s41591-022-01772-9), hướng dẫn báo cáo đánh giá lâm sàng sớm.
- [Royal College of Physicians — NEWS2](https://www.rcp.ac.uk/improving-care/resources/national-early-warning-score-news-2/), điểm cảnh báo sớm từ sinh hiệu.
