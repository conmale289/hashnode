---
title: "Chương 3: Một chỉ số, nhiều dấu thời gian"
datePublished: 2026-12-15T04:47:11.924Z
cuid: cmxo7zk8y000202mhccrl28dm
slug: predictive-healthcare-ch003
tags: data-science, machine-learning, time-series, healthcare, clinical-ai

---

Buổi làm việc giữa tháng Mười nối tiếp sơ đồ Minh vừa vẽ ở cuộc họp trước. Cậu đã đổi câu hỏi từ “mỗi bệnh nhân một dòng” sang “mỗi record có những mốc nào, và mốc nào nói được điều gì?”. Trên bàn là một worksheet Huy soạn để ghi các tên trường cần tìm trong hợp đồng dữ liệu. Nó là bản nháp khái niệm của nhóm, không phải kết quả xuất từ một API hay cơ sở dữ liệu bệnh viện.

Huy đặt bút cạnh các dòng `effective`, `issued`, `recorded`, `updated` và `ingested`.

— Nếu chỉ nhìn tên, mình sẽ muốn xếp chúng thành một cột thời gian — anh nói. — Nhưng chúng có thể nói về những việc khác nhau. Tôi chưa có tài liệu nguồn để khẳng định tên nào trong worksheet tương ứng với trường nào ở hệ thống cụ thể.

Minh nhìn sang tôi.

— Vậy câu hỏi mình giao cho anh là: giá trị đã sẵn sàng ở đâu, hay là lúc nó được đo?

— Cả hai đều có thể quan trọng — tôi đáp. — Nhưng chúng trả lời hai câu hỏi khác nhau. Ta phải giữ chúng riêng cho đến khi biết mỗi mốc có nghĩa gì.

Lan kéo worksheet về phía mình.

— Nếu kết quả được sửa sau đó, lần dự báo trước có được phép nhìn thấy bản sửa không?

Không ai trả lời ngay. Bên cạnh worksheet, tôi viết `10:00`, `10:15`, `11:42`, `11:50`, rồi vẽ hai ô nhỏ: **version 1** và **version 2**. Tôi nói rõ đó sẽ là các mốc giờ của một ví dụ hư cấu, không phải thời điểm lấy từ hồ sơ hay từ một bệnh viện. Trước khi quyết định model có thể dùng dữ liệu nào, chúng tôi cần định nghĩa “đã có sẵn” từ phía người dùng của model, rồi lần ngược qua nguồn và pipeline.

## Một thời gian không thể trả lời mọi câu hỏi

Từ “timestamp” thường khiến ta hình dung một chiếc đồng hồ duy nhất gắn với một record. Nhưng một quan sát có thể mang nhiều mốc: khi sự kiện xảy ra, khi phép đo được thực hiện, khi nó được ghi, khi nguồn phát hành kết quả, khi một resource được cập nhật, khi một pipeline nhận dữ liệu, và khi feature đã xử lý xong để model dùng. Có hệ thống không lưu đủ các mốc ấy; có nơi hai hoặc nhiều mốc trùng nhau; có nơi chúng lệch nhau. Danh sách này là từ vựng phân tích để đặt câu hỏi, không phải cam kết rằng mọi nền tảng đều có trường mang từng tên đó.

FHIR R4 giúp tách một số ý nghĩa ở cấp resource. Với `Observation`, `effective[x]` biểu diễn thời điểm hoặc khoảng thời gian mà giá trị được khẳng định là đúng; trong ngữ cảnh sinh học, thường đó là thời điểm có ý nghĩa sinh lý. Chuẩn lưu ý thời gian này thường gắn với thủ thuật hoặc lấy mẫu, nhưng nguồn gốc chính xác của ngày giờ có thể không được biết. Trường `issued` lại chỉ lúc phiên bản observation được cung cấp cho người hành nghề, thường sau khi kết quả được xem xét và xác minh. Một mốc là thời gian nội dung được cho là đúng; mốc kia là lúc kết quả được phát hành theo cách mà resource định nghĩa. Chúng không tự động là thời điểm hệ thống dự báo nhận được feature.

Điều này cũng giúp sửa cách nói “Observation là một phép đo tại một thời điểm” nếu câu đó khiến ta nghĩ mọi giá trị đều là điểm đơn. `effective[x]` có thể là ngày giờ hoặc một khoảng. Một kết quả có thể mô tả một thời đoạn, tùy loại quan sát và cách nó được biểu diễn. Nhưng ngay cả khi ta biết khoảng áp dụng, ta vẫn chưa biết record đã được một pipeline đọc, chuyển đổi và đưa tới model vào lúc nào. Ý nghĩa clinical/effective và khả năng sử dụng trong hệ thống là hai trục phải được xác minh riêng.

`DiagnosticReport` cũng phân biệt thời điểm có ý nghĩa của báo cáo với thời điểm bản báo cáo được phát hành. Trạng thái như `preliminary`, `final`, `amended`, `corrected` hay `entered-in-error` có thể làm thay đổi cách hiểu record qua các phiên bản. Một bản ban đầu có thể được đánh dấu cuối cùng rồi sau đó sửa hoặc hủy; tên trạng thái mô tả tình trạng của resource theo chuẩn, không tự cho biết lịch sử đó còn được lưu hay có sẵn cho người dùng cụ thể nào. Vì vậy, khi dựng dữ liệu hồi cứu, câu “kết quả của bệnh nhân là gì?” có thể chưa đủ. Ta còn cần hỏi “phiên bản nào, ở thời điểm nào, và ai đã có thể nhìn thấy nó?”.

Tôi chia bảng trên bảng trắng thành các lane:

| Lane khái niệm | Câu hỏi nó có thể trả lời | Không nên tự suy ra |
|---|---|---|
| Event / clinical occurrence | Hoạt động hoặc biến cố xảy ra khi nào, nếu biết? | Đây là lúc record được nhập |
| Measurement / effective | Giá trị được đo hoặc được khẳng định áp dụng lúc nào? | Model đã đọc được giá trị |
| Source recording | Nguồn ghi nhận một bản hoặc một hoạt động lúc nào? | Đây là giờ sự kiện lâm sàng |
| Source issued / availability | Kết quả được phát hành theo nghĩa của nguồn khi nào? | Pipeline dự báo đã xử lý xong |
| Resource update | Phiên bản resource được cập nhật ở máy chủ lúc nào? | Đây là lần đầu kết quả được biết |
| Ingestion / processing | Hệ thống phía sau nhận và xử lý dữ liệu lúc nào? | Mốc này tồn tại trong FHIR resource |
| Correction / version | Phiên bản nào sửa đổi phiên bản trước? | Có thể khôi phục mọi bản lịch sử |

“Source issued / availability” trong bảng vẫn là một lane ở mức nguồn, không đồng nghĩa với “model-ready availability”. Bảng cũng không buộc mọi dòng phải khác giờ nhau. Nếu record được nhập đúng lúc đo, hệ thống phát hành ngay, và feature sẵn sàng tức thì, vài mốc có thể trùng. Nếu có xét duyệt, truyền theo lô, xử lý nhiều bước hay sửa đổi, chúng có thể tách ra. Điều quan trọng là không điền ý nghĩa vào ô trống chỉ từ tên cột.

## Resource time không phải pipeline time

FHIR còn cung cấp các mốc khác, nhưng chúng vẫn nằm trong phạm vi mà chuẩn định nghĩa. `Resource.meta.lastUpdated` nói phiên bản resource trên máy chủ đã thay đổi lần cuối lúc nào; `meta.versionId` nhận diện một phiên bản. Đó không tự động là thời điểm sự kiện lâm sàng xảy ra, cũng không nhất thiết là lần đầu một kết quả được phát hành. R4 có cơ chế lịch sử phiên bản, nhưng máy chủ không bắt buộc phải giữ lịch sử. Nếu nguồn không giữ hoặc không cung cấp version cũ, consumer không thể mặc nhiên tái dựng điều model thấy trước lần sửa.

`Provenance` có thể mô tả hoạt động đã tạo hoặc cập nhật resource. `occurred[x]` nói hoạt động đại diện đã diễn ra trong khoảng hoặc tại thời điểm nào; `recorded` là lúc provenance được ghi nhận. `activity`, `target` và `agent` có thể giúp mô tả loại hoạt động, tài nguyên chịu tác động và tác nhân liên quan. Một activity có thể là xử lý, chuyển đổi, sửa đổi hoặc tạo resource. Nhưng provenance chỉ tồn tại nếu bên tạo ra nó ghi lại và cung cấp; nó không phải nhật ký ETL tổng quát được bảo đảm cho mọi hệ thống. Tương tự, `meta.lastUpdated` là mốc cập nhật resource trên server, không phải trường phổ quát cho lúc feature đến kho hay lúc model có thể dùng.

Huy khoanh tròn chữ `ingested`.

— Nếu mình có `issued`, có cần thêm giờ nhận vào platform không?

— Cần biết đường đi thực tế trước khi trả lời — tôi nói. — Source phát hành và model sẵn sàng có thể khác nhau. Nếu pipeline chạy theo lô, có cache, hoặc xử lý song song thì một công thức đơn giản như lấy mốc muộn nhất có thể không mô tả đúng điều model thực sự đọc. Mình phải biết phiên bản đi qua bước nào, được xác nhận ra sao, và lúc nào endpoint phục vụ feature có thể trả về nó.

Để xác định một đặc trưng có thể được dùng tại mốc dự báo hay không, nhóm cần biết khi nào đặc trưng đó thực sự khả dụng trong hệ thống. Thời điểm lấy mẫu và thời điểm kết quả được xác nhận có thể lệch. Các cột ngày giờ có thể biểu diễn lúc tạo, sửa cuối hoặc xác minh kết quả. Nhóm cần kiểm tra và ghi lại ngữ nghĩa từng mốc trước khi kết luận về độ trễ trong hệ thống PROMETHEUS hư cấu.

Tôi viết thêm vào cuối worksheet: **model-ready time phải được định nghĩa theo đường dữ liệu thật**. Với một hệ thống đơn giản, tuần tự, có thể cần đợi nguồn phát hành, downstream ingestion và xử lý feature hoàn tất. Nhưng nếu các bước chạy song song, có bản sao được cache, hoặc model đọc một cửa hàng khác, “mốc muộn nhất” chỉ đúng khi nó tương ứng với các điều kiện thực sự cần thiết của đường phục vụ. Công thức trong ví dụ không thay thế sơ đồ pipeline và data contract.

## Một replay có phiên bản theo thời điểm

Để thử cách suy nghĩ này trên giấy, chúng tôi tạo một record hoàn toàn giả định: `SYN-P01 / SYN-E02 / SYN-REC-Q`, với `marker-Q` có giá trị tùy ý `7.2` ở version 1. Đây không phải tên xét nghiệm hay giá trị lâm sàng. Mỗi giờ trong ví dụ đều thuộc ngày 14 tháng 10 năm 2026; chúng không mô tả workflow ở cơ sở y tế nào và không ánh xạ trực tiếp sang trường FHIR hoặc trường local.

| Lane khái niệm | Thời điểm giả định | Diễn giải trong pipeline minh họa |
|---|---:|---|
| Event/effective | 09:00 | Thời điểm giá trị được dự định là mô tả |
| Measurement | 09:12 | Phép đo giả định được thực hiện |
| Version 1 được ghi ở nguồn | 09:18 | Nguồn giả định lưu bản đầu tiên |
| Version 1 được nguồn phát hành | 09:42 | Nguồn giả định đánh dấu đã phát hành |
| Version 1 được downstream nhận | 09:51 | Nền tảng phía sau nhận bản đầu |
| Feature version 1 sẵn sàng | 10:05 | Giá trị đặc trưng giả định đã xử lý xong và sẵn sàng cho mô hình |
| Version 2 được tạo để sửa | 11:30 | Một bản sửa muộn của cùng logical record |
| Version 2 được nguồn phát hành | 11:36 | Nguồn giả định đánh dấu bản sửa đã phát hành |
| Version 2 được downstream nhận | 11:40 | Nền tảng nhận bản sửa |
| Feature version 2 sẵn sàng | 11:45 | Bản sửa hoàn tất xử lý cho model |

Ở đây, version 2 có giá trị tùy ý `6.8`. Mọi ID, giá trị, timestamp và bước pipeline đều là dữ liệu tổng hợp để giải thích thuật toán. Tên các lane là nhãn khái niệm của ví dụ. Không được đọc `effective_time` hay `issued_time` ở đây thành một mapping FHIR cụ thể.

Để nói chính xác hơn về “biết được”, ta cần định nghĩa một cutoff \\(\\kern0pt t\\): thời điểm dự báo mà ta muốn tái dựng. Với công thức dưới đây, chỉ xét trường hợp feature hồi cứu có thời điểm sự kiện dạng điểm: gọi \\(\\kern0pt e\_r\\) là thời điểm đơn mà record \\(\\kern0pt r\\) mô tả; gọi \\(a\_{\\text{model}}(r)\\) là lúc phiên bản đã hoàn tất, xác nhận và thực sự khả dụng trên đường phục vụ model; gọi \\(\\kern0pt v\_r\\) là định danh phiên bản. Nếu effective time của record là một khoảng \\(\\kern0pt \[s\_r,u\_r\]\\), bất đẳng thức điểm bên dưới không quyết định khoảng đó có đủ điều kiện hay không. Trước khi tính eligibility, phải chọn quy tắc riêng cho feature ấy, chẳng hạn khoảng phải nằm trọn trong cửa sổ hay chỉ cần giao với cửa sổ; lựa chọn này phụ thuộc định nghĩa feature. Nếu cửa sổ quan sát dài \\(\\kern0pt W\\), quy tắc ứng viên cho trường hợp thời điểm dạng điểm có thể viết:

$$
I\_{\\text{eligible}}(r,t) =
I(t-W \\le e\_r \\le t)
\\times I(a\_{\\text{model}}(r) \\le t)
\\times I(r \\text{ là phiên bản mới nhất đã khả dụng tại } t).
$$

Ở đây, \\(I(\\cdot)\\) bằng 1 khi điều kiện bên trong đúng và bằng 0 khi sai. Tích ba điều kiện chỉ bằng 1 nếu thời điểm dạng điểm nằm trong cửa sổ phù hợp, feature đã sẵn sàng không muộn hơn cutoff, và phiên bản được chọn là phiên bản mới nhất mà model có thể biết tại cutoff ấy. Với effective time dạng khoảng, phải thay điều kiện cửa sổ bằng predicate chứa đựng hoặc giao nhau đã được định nghĩa cho feature cụ thể; công thức điểm này không chọn thay ta. Điều kiện availability và phiên bản vẫn cần được áp dụng cho cutoff đó. Quy tắc ở đây chỉ dành cho feature quan sát hồi cứu, không phải định nghĩa đầy đủ mọi loại input.

Trong ví dụ tuần tự này, nhóm **định nghĩa** model-ready time bằng cực đại của source-issued, ingestion và feature-processing completion. Với version 1, các mốc đó là 09:42, 09:51 và 10:05, nên kết quả định nghĩa là 10:05. Với version 2, chúng là 11:36, 11:40 và 11:45, nên kết quả là 11:45. Chữ “định nghĩa” ở đây rất quan trọng: nó là quy tắc đã cài trong ví dụ này, không phải một trường có sẵn trong FHIR R4 hay một kết luận đã được xác minh trong hệ thống thực.

Chọn cửa sổ quan sát dài ba giờ cho cả bốn cutoff. Sự kiện lúc 09:00 nằm trong cửa sổ ngay cả ở mốc muộn nhất 11:50. Ta có thể đi qua bốn cutoff trước khi bàn về chạy code. Tại **10:00**, chưa version nào sẵn sàng theo quy tắc nên không chọn giá trị. Tại **10:15**, version 1 đã sẵn sàng từ 10:05, nên chọn `7.2`. Đến **11:42**, version 2 đã được downstream nhận nhưng feature chưa sẵn sàng cho tới 11:45; do đó version 1 vẫn là bản mới nhất model có thể dùng. Tại **11:50**, version 2 đã sẵn sàng, nên bản mới nhất khả dụng là `6.8`. Đây là phép tính trên những giờ giả định vừa nêu. Không có bước nào cho biết Minh đã dùng version nào trong báo cáo hư cấu.

Một cách truy vấn nguy hiểm hơn là lấy hàng “hiện tại mới nhất” cho mọi cutoff quá khứ. Trong ví dụ, cách đó luôn trả version 2 với giá trị `6.8`, kể cả ở 10:00, 10:15 và 11:42. Nó xóa mất thực tế rằng version 2 chỉ sẵn sàng lúc 11:45. Khi dùng kết quả hiện tại thay cho trạng thái lịch sử, một bản sửa có thể bị đưa ngược vào thời điểm dự báo cũ. Bản thân correction không sai; sai lầm là coi trạng thái sau sửa như thể đã có sẵn trước đó. Quy tắc as-of không bảo ta bản nào “đúng về lâm sàng”; nó chỉ bảo bản nào đủ điều kiện theo availability contract của ví dụ.



## Đọc thận trọng các mốc trong chuẩn

Đến đây, một câu hỏi dễ bật ra là: có thể dùng một trường chuẩn để làm `a_model(r)` không? Câu trả lời phụ thuộc định nghĩa trường và hệ thống tiêu thụ. `Observation.issued` nói thời điểm phiên bản observation được cung cấp cho người hành nghề theo định nghĩa của R4; `DiagnosticReport.issued` cũng là thời điểm báo cáo được phát hành theo resource. Chúng là bằng chứng về một mốc ở phía resource/nguồn theo chuẩn. Chúng không tự nói khi nào ETL nhận, feature store cập nhật, hay model-serving endpoint bắt đầu trả phiên bản ấy. `effective[x]` hữu ích cho câu hỏi giá trị áp dụng lúc nào; nó không thay thế một availability timestamp.

Tương tự, `meta.lastUpdated` có thể hữu ích khi cần hiểu phiên bản resource đã đổi lúc nào, nhưng không nên tự diễn dịch nó thành ngày giờ đo hoặc thời điểm đầu tiên kết quả được provider biết. `Provenance.recorded` ghi nhận lúc provenance được ghi; `Provenance.occurred[x]` mô tả lúc hoạt động diễn ra. Nếu một resource bị chuyển đổi rồi ghi vào server, provenance có thể mô tả hoạt động ấy, nhưng chỉ khi được tạo và cung cấp. Resource versioning có thể giúp xác định bản ghi, song nếu server không giữ lịch sử, ta vẫn không có đủ dữ liệu để tái dựng từng trạng thái lịch sử.

Vì vậy, từ một bảng hồi cứu chỉ chứa `effective`, `issued` và `lastUpdated`, không thể kết luận ngay rằng ta đã biết “thời gian model nhìn thấy”. Có thể bảng đó giữ được đủ thông tin để suy luận theo hợp đồng đã ghi chép; cũng có thể thiếu mốc ingestion, mất version cũ hoặc dùng timestamp có độ chính xác không đủ. Cần đọc implementation guide, mapping, quy tắc múi giờ, quy trình truyền nhận và logic phục vụ feature. Nhóm cần đối chiếu ý nghĩa các mốc với tài liệu trích xuất và người phụ trách hệ thống trước khi dùng chúng để tái dựng thời điểm dự báo.

Một cách để biến yêu cầu thành việc có thể kiểm tra là yêu cầu mỗi feature có một **lineage**: nguồn và khóa record; loại event; thời gian có ý nghĩa cho feature; phiên bản; trạng thái; mốc nguồn phát hành nếu có; mốc ingestion; bước xử lý; và quy tắc xác định lúc model có thể đọc. Không phải mọi cột phải tồn tại trong mọi dataset. Nếu nguồn không cung cấp một mốc quan trọng, ta phải ghi rõ giả định hoặc nói rằng chưa thể chứng nhận point-in-time correctness. Không nên thay một timestamp còn thiếu bằng một cột “update” có tên nghe gần đúng rồi xem việc đó như đã xác minh.

Cũng cần xử lý đồng hồ và độ phân giải. Một nguồn có thể ghi tới giây, nguồn khác chỉ có ngày; múi giờ có thể không rõ; ingestion theo batch có thể khiến thứ tự quan sát trong bảng khác thứ tự model nhìn thấy. Hai timestamp bằng nhau không chứng minh các sự kiện xảy ra đồng thời nếu đồng hồ, độ chính xác hoặc quy tắc làm tròn chưa biết. Khi một mốc trông ngược thứ tự, đó có thể là clock skew, sai mapping, back-entry, hoặc chỉ là khác định nghĩa. Mỗi cách giải thích cần bằng chứng riêng; không thể chọn nguyên nhân thuận tiện nhất để đóng điều tra.

## Quy tắc dự báo cần một ngoại lệ được gọi tên

Lan nhìn lại điều kiện thứ hai trong phương trình.

— Câu “phải có sẵn trước lúc dự báo” nghe đúng với kết quả đã đo. Nhưng nếu hệ thống biết trước một lịch hẹn hoặc một kế hoạch đã định thì sao?

Đó là một khác biệt quan trọng. Với **quan sát hồi cứu**, giá trị đo sau cutoff không được đưa ngược vào feature chỉ vì nó mô tả trạng thái trước đó. Với **input đã được lên kế hoạch**, thông tin về tương lai có thể đã được biết ở cutoff hiện tại. Nó chỉ đủ điều kiện nếu tác vụ, mục đích sử dụng và hợp đồng feature cho phép loại thông tin ấy. Nói cách khác, thời điểm mà nội dung hướng tới và thời điểm thông tin được biết đều cần được giữ; nhưng eligibility phụ thuộc vào loại feature và cách nó được định nghĩa, không phải chỉ vào tên timestamp.

Lan không duyệt một feature hay một quy trình chăm sóc trong buổi họp. Chị yêu cầu chúng tôi ghi rõ workflow dự kiến trước khi nói một kết quả “có sẵn” có hữu ích hay hợp lệ hay không. Huy đồng ý rằng bảng tên trường không đủ: cần biết bên nào tạo từng mốc, bên nào đọc nó, và phiên bản nào tồn tại tại cutoff. Quyết định lâm sàng về hành động thuộc chuyên môn và quy trình phù hợp; quy tắc dữ liệu của chúng tôi không biến một giá trị thành khuyến nghị điều trị.

## Đề xuất phép kiểm tra trên giấy

Trong cuộc họp tháng Mười, chúng tôi chưa chạy script. Tôi đề nghị Minh và Huy lập một ví dụ nhỏ có hai phiên bản, cùng một logical key và bốn cutoff. Trên giấy, chúng tôi viết ra câu hỏi cho từng cutoff và đặt cạnh đó một phép so sánh “latest current row” có chủ ý bỏ qua lịch sử. Huy sẽ xác định tài liệu nào cần có để kiểm tra một đường dữ liệu được phép; Minh sẽ xem cách bản xuất hư cấu của cậu biểu diễn correction; còn tôi sẽ cập nhật yêu cầu feature contract. Đây là các nhiệm vụ và giả thuyết, không phải kết quả kiểm toán nguồn dữ liệu. Chưa ai xem một FHIR endpoint, schema bệnh viện hoặc dữ liệu bệnh nhân.

## Quay lại worksheet

Khi quay lại bản nháp, Huy thêm cột “ngữ nghĩa đã được xác minh?” bên cạnh từng trường. Tất cả câu trả lời ban đầu đều để trống. Đó không phải là thất bại của cuộc họp; đó là ranh giới giữa những gì một chuẩn cho phép ta gọi tên và những gì một mapping cụ thể phải chứng minh.

Minh đặt dấu hỏi cạnh trường `updated` trong bản xuất hư cấu của mình. Cậu không xóa nó và cũng không đổi tên thành `available`.

— Em cần tìm xem nó cập nhật cái gì — cậu nói.

— Đúng — tôi đáp. — Một timestamp không trở thành thời gian model-ready chỉ vì mình cần một mốc như thế.

Lan gấp bản in lại, rồi chỉ vào chỗ version 2.

— Và nếu bảng hiện tại chỉ giữ bản sửa, lịch sử của lần dự báo cũ có thể không còn ở đó.

— Đó là câu hỏi cần đặt vào data contract — Huy nói. — Có version history không? Nếu có, ai giữ? Nếu không, mình có cách nào tái dựng bản model đã nhìn thấy không?

Chúng tôi ghi “provenance, version history, model-ready availability” thành yêu cầu cho mỗi feature ứng viên. Nếu không thể truy được một giá trị từ nguồn tới phiên bản có thể dùng tại cutoff, nhóm sẽ không gọi nó là point-in-time correct chỉ dựa trên timestamp có vẻ hợp lý. Yêu cầu đó chưa sửa model, không kết luận leakage, và không cấp quyền truy cập hệ thống hay dữ liệu lâm sàng. Nó chỉ định nghĩa bằng chứng nào cần có trước khi feature được xem là đủ điều kiện.

Tôi khép worksheet lại nhưng để trống các ô mapping. Giờ chúng tôi biết cần phân biệt những đồng hồ nào và cần hỏi ai về từng đường đi. Chúng tôi vẫn chưa biết các mốc trong bản xuất của Minh thật sự mang nghĩa gì, liệu lịch sử correction có được giữ không, hay một nguồn được phép có thể cho phép replay. Câu hỏi kế tiếp không còn chỉ là một phép đo vắng ở thời điểm nào. Nó còn là vì sao phép đo đó có mặt hoặc không có mặt trong hồ sơ — và liệu chính quá trình quan sát có mang thông tin.

## Tài liệu tham khảo và đọc thêm

- HL7, FHIR R4 Observation definitions, effective[x] và issued. https://hl7.org/fhir/R4/observation-definitions.html
- HL7, FHIR R4 Resource definitions, Meta.lastUpdated. https://hl7.org/fhir/R4/resource-definitions.html
