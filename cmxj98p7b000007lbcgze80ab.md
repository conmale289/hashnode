---
title: "Chương 18: Ranh giới của tích chập"
datePublished: 2026-12-11T17:23:26.960Z
cuid: cmxj98p7b000007lbcgze80ab
slug: ch-ng-18-ranh-gi-i-c-a-t-ch-ch-p

---

Sáng 24 tháng 2, Minh đặt hai crop lên bàn, cách nhau bởi sợi cáp sạc. Crop thứ nhất có một vệt sáng mảnh ở góc trái. Crop thứ hai có một chấm sẫm sát mép phải. Anh dùng ngón tay nối chúng trên màn hình.

“Ca này phải ghép hai dấu hiệu ở hai vùng xa,” anh nói. “Cứ switch sang Transformer đi. CNN chỉ thấy cục bộ.”

Tôi chưa kịp mở notebook thì Linh kéo bảng trắng lại gần. “Khoan. ‘Ca này’ là ảnh nào, có prediction nào, geometry nào? Hay chỉ là cách ta đang kể lại crop?”

Minh nhíu mày. “Tôi đã xem đủ ca tương tự.”

“Xem là manh mối,” Linh đáp, “không phải estimand.”

Huy đã mở manifest capture. Cột camera có vài dòng, cột session có những ô trống. Anh phóng to hai crop rồi lùi ra. “Nếu không có kích thước vật thật và phép chiếu, tôi chưa biết ‘xa’ trên ảnh này có tương ứng với khoảng cách ở dây chuyền hay chỉ là hai ô bị resize.”

Tôi chia bảng thành hai cột.

H-RF-sufficient: mạng hiện tại đã có đường ảnh hưởng bao trùm hai cue; các tầng sâu, downsampling và đầu classifier đủ để giữ hai bằng chứng rồi ghép chúng. H-RF-insufficient: đường cần thiết chưa nối được hai cue, hoặc graph có nối nhưng hàm đã học không giữ hay không dùng quan hệ xa. Đây là hai mô tả cạnh tranh, chưa phải hai kết luận về F-19.

An bước vào đúng lúc Minh viết chữ “Transformer” to bằng bàn tay. “Sprint này cho các anh một buổi. Tôi cần phép thử làm được trong phạm vi đó, không cần lời hứa rằng kiến trúc mới sẽ thắng.”

Linh khoanh hai giả thuyết. “Vậy câu hỏi là: một unit nhìn được bao xa, cả mạng có thể truyền thông tin thế nào, và mô hình đã dùng đường đó chưa?”

## “Cục bộ” không có nghĩa là mù toàn cục

Minh chỉ vào kernel ba nhân ba tôi vẽ ở góc bảng. “Nếu mỗi kernel chỉ nhìn hàng xóm, vì sao nó biết hai vùng cách xa?”

Tôi vẽ cùng một kernel trượt sang ô kế bên, giữ nguyên các con số trên kernel. Đó là điểm bắt đầu của inductive bias: kiến trúc CNN đặt locality, cấu trúc lân cận hai chiều và translation equivariance vào từng layer; self-attention trong mô tả của ViT là global hơn, còn các quan hệ không gian của patch phải được học nhiều hơn từ dữ liệu.

“Bias là ưu tiên ban đầu,” tôi nói. “Không phải bức tường. Cùng weights trên những lân cận tương ứng giúp CNN tận dụng những mẫu lặp lại; depth và downsampling có thể nối các vùng vốn không kề nhau ở input.”

Linh chặn lại: “Đừng đổi ‘có ít bias hơn’ thành ‘cần dữ liệu khổng lồ’ như một định luật.”

Đúng. Nguồn về ViT chỉ báo cáo lợi ích của quy mô mô hình trong những setting pretrain cụ thể, từ ImageNet đến ImageNet-21k và JFT-300M; đó là kết quả có điều kiện của thí nghiệm, không phải lời tiên tri cho F-19 hay mọi ViT.

Huy gõ vào crop. “Còn attention distance?”

“Bài ViT có phân tích khoảng cách attention như một tương tự của receptive-field size; các head và các tầng có thể nhìn gần hoặc rộng khác nhau. Nhưng đó là quan sát gắn với ViT và quá trình pretrain của bài, không phải số đo của mọi attention, càng không phải số đo của CNN này.”

Minh xóa chữ “mù” rồi viết lại: local bias ≠ no global context.

Tôi ghi một quyết định nhỏ dưới hai cột: từ nay không dùng “CNN chỉ thấy cục bộ” như một kết luận. Ta phải tính graph trước, rồi mới hỏi mô hình dùng graph đó ra sao.

## RF trên bảng trắng

Linh mở terminal. “Tính bằng tay trước. Sau đó dùng graph chỉ số để bắt lỗi tay.”

Tôi bắt đầu với một trục. Gọi r là span đầu vào lý thuyết mà một unit có thể nhận ảnh hưởng, j là khoảng cách giữa tâm hai unit liên tiếp quy về input. Với r0 = 1, j0 = 1, recurrence là

$$
r_l = r_{l-1} + (k_l - 1)\  d_l\  j_{l-1}
$$

$$
j_l = j_{l-1}\  s_l.
$$

k là kích thước kernel, s stride và d dilation. Đây là suy dẫn theo graph một chiều; nó phải được đọc như span khả dĩ của một unit interior, không phải kích thước feature map.

Minh đọc cấu hình baseline: conv1 3/1/1, conv2 3/1/1, pool 2/2/1, conv3 3/1/1, conv4 3/2/1, conv5 3/1/1. Tôi viết từng dòng:

| sau layer | k,s,d | r | j |
|---|---:|---:|---:|
| input | — | 1 | 1 |
| conv1 | 3,1,1 | 3 | 1 |
| conv2 | 3,1,1 | 5 | 1 |
| pool | 2,2,1 | 6 | 2 |
| conv3 | 3,1,1 | 10 | 2 |
| conv4 | 3,2,1 | 14 | 4 |
| conv5 | 3,1,1 | 22 | 4 |

Hai conv 3×3 liên tiếp làm span từ 1 thành 3 rồi 5; đó là trường hợp quen thuộc trong cấu hình VGG, nơi hai layer cho receptive field 5×5 và ba layer cho 7×7. Ở đây pool và stride làm j tăng, nên kernel nhỏ phía sau nhảy qua những khoảng rộng hơn ở input. Các ý nghĩa của stride, padding và dilation trong phép tích chập cũng phụ thuộc đúng vào cách API định nghĩa các tham số đó; dilation là khoảng cách giữa các điểm kernel, không phải phép tăng kích thước ảnh.

Linh chạy rf_lab.py. Terminal in chuỗi 3,5,6,10,14,22 cho r, 1,1,2,2,4,4 cho j. Script quay ngược các chỉ số đầu vào từ một output interior, lấy max − min + 1 ở mỗi prefix. Các span brute-force khớp đúng chuỗi lý thuyết. Đây là quan sát của lab cục bộ, deterministic, pure Python, không training và không dùng dữ liệu dự án.

Minh nhìn con số 22. “Vậy hai cue cách nhau 21 pixel vẫn cùng receptive field trên một trục?”

“Theo graph lý thuyết, với điều kiện interior và căn chỉnh stride,” tôi nói. “Không có nghĩa trọng số đã học dùng cả 22 pixel.” Bảng 22×22 là span theo từng trục của một unit, không phải feature map cuối và không phải cam kết về ảnh thật.

Linh gạch chân chữ có thể. Theoretical receptive field là upper bound cấu trúc: pixel nào có đường ảnh hưởng thì có thể tác động. Effective hoặc used context hỏi một câu khác: gradient và trọng số thực sự lấy thông tin đáng kể từ đâu, và quan hệ đó có cần cho nhãn không. Chúng ta chưa có phép đo effective receptive field trong hồ sơ này; không được lấy r=22 làm câu trả lời cho câu hỏi đã học.

Huy khoanh output sát biên. “Padding làm graph chứa cả giá trị đệm. Một threshold xuất hiện gần mép có thể là shortcut vị trí.”

Tôi thêm hai ô vào kế hoạch tương lai: boundary-vs-interior và translation control. Với project experiment, một đường gãy gần 22 mà chỉ xảy ra ở biên chưa đủ gọi là giới hạn RF.

Minh hỏi dilation có giúp mà không thêm layer không. Tôi thay conv5 bằng 3×3, d=2, giữ s=1. Độ phủ của kernel dilated (dilated kernel extent) là 1 + 2·(3−1) = 5; từ r=14, j=4, ta được r=30, j=4. Lab cũng in span 30 ở prefix cuối. Dilation mở rộng graph mà không đổi bước không gian của layer này, nhưng đây vẫn là arithmetic hand-set, không phải benchmark latency hay accuracy.

Tôi quay lại hình vuông 64×64 để tránh một nhầm lẫn khác. Recurrence được tính độc lập trên chiều cao và chiều rộng; nói “RF 22” trong bảng là nói 22 vị trí liên tiếp trên mỗi trục cho một unit interior. Một cặp cue lệch cả ngang lẫn dọc không chỉ được mô tả bằng khoảng cách Euclid duy nhất; nó còn phụ thuộc căn chỉnh stride, vị trí unit và việc unit có chạm biên hay không. Vì vậy con số trên bảng là dụng cụ để đặt sweep, không phải ngưỡng tự nhiên của mọi ảnh.

Minh kéo crop lại gần. “Nếu hai cue nằm chéo nhau thì sao?”

“Ta chốt tọa độ trong protocol,” Linh nói. “Không thay câu hỏi bằng một khoảng cách thuận tiện sau khi thấy kết quả.” Cô thêm một cột cho độ lệch theo từng trục và một cột đánh dấu interior/boundary. Động tác nhỏ ấy giữ cho arithmetic không biến thành câu chuyện về pixel mà dữ liệu chưa hề đo.

Tôi cũng ghi rõ giới hạn của phép brute-force. Graph chỉ trả lời nơi nào có một đường chỉ số đi ngược về input. Nó không chạy forward với weights, không tính gradient, không đo độ nhạy khi che pixel. Một span khớp recurrence vì thế xác nhận phép đếm, chứ không xác nhận mạng sẽ dùng mọi pixel trong span.

## Một layer, cả mạng, và cái bẫy của từ “global”

Để khóa ngôn ngữ, Linh tạo tín hiệu 1-D dài N=32, cue A ở chỉ số 12, cue B ở 12+d. “Một valid convolution width k có cửa sổ liên tiếp dài k. Khi nào một output chứa cả hai?”

Tôi viết điều kiện span giữa hai cue là d+1. Nếu d+1 ≤ k, tức d ≤ k−1, tồn tại một cửa sổ hợp lệ chứa cả hai; nếu không, một unit của layer đó không thể nhận đồng thời hai cue. Check B xác nhận k=3 đúng cho d=1,2, còn d≥3 thì sai; k=5 đúng cho d=1..4, d≥5 thì sai. Đây chỉ là mệnh đề một unit, một layer, không phải định lý rằng toàn mạng không thể tính AND.

Minh khoanh “toàn mạng”. “Vậy stack nhiều layer vẫn có thể nối chúng?”

“Có thể,” tôi đáp, “nếu graph, nonlinearities và weights giữ được bằng chứng cần thiết. Một CNN không bị đóng đinh ở layer đầu.” Downsampling, các tầng sâu hơn và đầu classifier tạo những đường ảnh hưởng rộng hơn; một kiến trúc CNN có thể phụ thuộc vào nhiều vị trí xa ở output cuối. Nhưng ‘có đường’ khác ‘đã học đúng hàm’.

ResNet là ví dụ quen thuộc của đầu pipeline kết thúc bằng global average pooling rồi fully connected và softmax. GAP thực sự gom mọi vị trí vào vector, nhưng nó chỉ gom những thống kê mà các channel trước đó đã mã hóa. “Global” ở đây nói về phạm vi tổng hợp, không tự nói rằng khoảng cách hay cặp vị trí đã được giữ.

Linh mở Check C. Cô đặt N=16, cue A tại 5. Ở $X_{\text{pos}}$, cue B tại 8; ở $X_{\text{neg}}$, B tại 10. Hai indicator channel đều có đúng một số 1. Sau GAP, cả hai vector đều chính xác (1/16, 1/16). Bất kỳ hàm nào chỉ nhìn vector pooled ấy đều nhận cùng đầu vào, nên không thể tách hai khoảng cách. Đây là mô phỏng hand-set, không training, không project data.

Minh phản đối: “Nhưng channel giàu hơn có thể mã hóa quan hệ trước GAP.”

“Đúng,” Linh nói. “Check C không chứng minh CNN mất mọi vị trí. Nó chỉ chỉ ra giới hạn của pooled vector của hai indicator channel này.”

Để làm đối chứng, cô viết một detector hai layer hand-set: layer một dịch và căn channel B theo d; layer hai AND channel A với B đã căn. Với d=3, RF span 4, output tại vị trí A là $X_{\text{pos}}$=1, $X_{\text{neg}}$=0. Lab in đúng hai giá trị. Không có training; construction này không phủ định việc một CNN đầy đủ có thể mã hóa vị trí bằng con đường khác.

Tôi đóng khung câu kết luận: GAP cho phép phụ thuộc vào nhiều vùng, nhưng không bảo đảm đã học interaction cần thiết. Nếu muốn biết baseline dùng quan hệ nào, ta cần occlusion và một bài toán mà sự có mặt riêng lẻ không đủ để đoán nhãn.

## Đường đi ngắn không phải điểm accuracy

An nhìn bảng r=22 rồi hỏi: “Vì sao mọi người nói attention có đường ngắn hơn?”

Tôi đặt cạnh nó bảng path-length từ tài liệu sequence-transduction, với n là số token, d chiều biểu diễn, k kernel và r kích thước neighborhood:

| loại layer | complexity mỗi layer | maximum path length |
|---|---|---|
| self-attention | O(n²·d) | O(1) |
| convolution | O(k·n·d²) | O(log_k n) |
| restricted self-attention | $O(r·n·d)$ | O(n/r) |

Ý nghĩa của bảng là thuộc tính đồ thị và chi phí dưới các giả định đã nêu: self-attention nối mọi vị trí trong một layer; convolution cần stack hoặc dilation để nối xa. Nó không nói accuracy, không nói model đã học quan hệ, và không phải phép đo F-19.

Huy hỏi về Swin. “Swin dùng cửa sổ cục bộ rồi sao?”

“Đúng ở mức gợi ý kiến trúc: window attention giới hạn số token mỗi lần, các shifted windows xen kẽ tạo nối giữa các cửa sổ. Nhưng chúng ta chưa đi vào Q, K, V và chưa có lý do để gọi nó phù hợp cho ca này.”

An gạch dưới chữ chưa. “Không dùng path length như phiếu bầu cho Transformer.”

## Phép thử có thể phân biệt

Kế hoạch là tạo ảnh hoặc feature map có nền cố định và hai cue nhị phân. Nhãn dương chỉ khi cả hai xuất hiện. Ta sweep khoảng cách d dưới, gần và trên RF lý thuyết của baseline, bắt đầu quanh 22 và các giá trị lân cận do protocol chốt. Số cue, nền, class balance, preprocessing, model, optimizer, checkpoint policy và data budget phải giữ cố định. Đây là suy luận thiết kế, chưa phải kết quả chạy.

Minh nhận phần baseline và run plan. Linh giữ estimand, falsifier và acceptance rule. Huy phải audit capture geometry, metadata và khả năng latency trước; hiện anh chưa audit xong. An khóa fixed budget. Tôi ghi controls: che từng cue một, dịch cả cặp qua ảnh, rồi tách split boundary khỏi interior.

Linh đọc trước quy tắc diễn giải. Nếu lỗi gãy gần RF, mất khi che một cue và bền qua translation, kết quả sẽ hỗ trợ H-RF-insufficient; nó không chứng minh RF là nguyên nhân duy nhất. Nếu mô hình ổn định ngoài RF, điều đó chỉ làm yếu mệnh đề “một local unit duy nhất”, không chứng minh CNN đã học interaction hữu ích trên F-19. Lệch biên hoặc mất khi translation gợi ý padding, stride hoặc shortcut vị trí. Occlusion không đổi có thể nghĩa cue không được dùng hoặc task không phải AND.

“Và nếu geometry ngoài đời không đặt hai cue xa như vậy?” Huy hỏi.

“Thì project question đổi,” tôi nói. “Ta không được mượn một toy sweep để tạo ra long-range need.” F-19 vẫn chưa có full input, khoảng cách đo được, nhãn tham chiếu và protocol đủ khóa. Không có accuracy, latency, occlusion result hay architecture comparison nào được đo trong chương này.

Linh nhắc terminal. Hai lần chạy lab cho stdout giống byte-for-byte; cmp kết thúc với exit 0, stderr rỗng và môi trường ghi Python 3.15.2. Những quan sát đó nói artifact tái lập; chúng không biến assertions hand-set thành số đo model.

Tôi dán nhãn ngay cạnh terminal: “hand-set synthetic construction; no training; not project data; does not measure F-19 or choose an architecture.” Nhãn dài đến mức Minh phải dịch bàn phím sang bên, nhưng nó ngăn một lỗi biên tập rất dễ xảy ra: vài con số sạch sẽ trông giống kết quả benchmark nếu bị tách khỏi hoàn cảnh tạo ra chúng.

An hỏi liệu có cần chạy thêm một mạng đã train trong hôm nay không. Linh lắc đầu. Chạy một mô hình khác mà chưa khóa task, split và geometry chỉ tạo thêm một con số khó giải thích. Thứ thiếu lúc này không phải một log accuracy; là một phép thử có thể phân biệt “không có đường graph” với “có đường nhưng không dùng”.

## Quyết định trước khi đổi model

An thu bút. “Thông điệp sprint?”

Minh nhìn hai crop, lần này không nói “CNN chỉ thấy cục bộ”. “Ta cần biết cue có thật sự xa, rồi mới hỏi RF và used context.”

Tôi ghi quyết định: giữ baseline; không đổi CNN, ViT hay Swin; chạy geometry audit và hoàn thiện two-cue experiment trước. F-19, root cause, model choice và architecture comparison vẫn mở. Câu hỏi về effective/used context chưa đóng.

Khi mọi người rời bảng trắng, tôi viết việc kế tiếp ở mép terminal: **tính một phép tương tác token-to-token trực tiếp trên toy input để so với convolution bằng phép toán, không bằng nhãn “Transformer”.** Chương sau sẽ làm đúng phép tính đó. Q, K, V mới chỉ được gọi tên, chưa được tính ở đây; chúng ta chỉ vừa xác định vì sao cần một phép toán cho phép mọi token nói chuyện trực tiếp.
