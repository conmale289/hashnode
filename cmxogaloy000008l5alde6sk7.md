---
title: "Chương 13. Biên giới của một tổn thương"
datePublished: 2026-12-15T08:39:43.895Z
cuid: cmxogaloy000008l5alde6sk7
slug: ch-ng-13-bi-n-gi-i-c-a-m-t-t-n-th-ng
tags: artificial-intelligence, machine-learning, healthcare

---

![Mask tham chiếu, mask dự đoán bị lệch xuống và các chỉ số Dice, IoU.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/fc2c132e-3e70-4a75-bc34-ae96d2694129.png)

*Hình 13a. So sánh vùng trên lưới 12×12.*

## Vùng sáng không phải một câu trả lời

Thứ hai đầu tháng 9, Minh kéo ghế tới bàn tôi với màn hình notebook còn mở từ tuần trước. Trên đó là feature map đã được phủ màu lên một ảnh tổng hợp: một vùng sáng liền mạch, bờ khá mượt, viền đỏ vẽ tay bằng công cụ annotation. Cậu nói câu mà tôi đã chờ đợi từ cuối phần trước:

"Anh ơi, nó trông gần như là vùng cần đánh dấu. Em threshold feature map này lại, ra một cái mask, đưa cho chị Lan xem vùng nghi vấn. Xong story, đúng không?"

"Gần như" không phải một từ kỹ thuật, tôi nói. Trước khi threshold, trả lời tôi năm câu. Feature map đó ở channel nào, resolution nào so với ảnh gốc? Giá trị của nó có phải xác suất không? Nếu phải threshold thì ngưỡng bao nhiêu và ai chọn ngưỡng? Target để so sánh là gì, ai tạo target? Và output này, nếu một pixel sai, sẽ làm ai làm gì sai?

Minh gõ dừng. Cậu làm đúng phần khó nhất của phần trước: giữ lineage input và config, không gọi activation là bệnh. Nhưng đường từ một feature map đẹp tới một mask cho bác sĩ xem dài hơn một phép so sánh ngưỡng.

Lan ngồi cuối bàn, không nhìn overlay trước. Cô hỏi ngược: "Nếu mask lệch đúng ở vị trí mà tôi cần đo kích thước, hoặc cần loại trừ, thì ai chịu trách nhiệm sửa? Tôi không review một màu. Tôi review một quyết định."

Câu ấy định hình cả tuần của chúng tôi. Classification trả lời câu hỏi "có hay không" cho cả ảnh. Segmentation phải trả lời "ở đâu", từng pixel một, và điều đó thay đổi target, loss, metric và cả giao diện review. Tôi vẽ hai ô lên bảng. Ô thứ nhất: một ảnh đi vào, một nhãn đi ra. Ô thứ hai: cùng ảnh đó đi vào, một lưới xác suất đi ra, mỗi ô một giá trị. Giữa hai ô là cả một hợp đồng mới mà chúng tôi chưa viết.

## Từ một nhãn đến một nhãn cho từng pixel

Trước khi chạm fixture, tôi cần ghi rõ các khái niệm, vì bài toán đổi tên khi đổi đơn vị của nhãn.

**Semantic segmentation** là bài toán gán một nhãn lớp cho từng pixel (hoặc voxel, trong ảnh 3D), thay vì một nhãn cho cả ảnh (Nguồn 116; 119). U-Net — bài báo mở đầu dòng kiến trúc này cho ảnh y sinh — nói rõ động cơ: các bài toán y sinh thường cần localization, tức phân loại từng pixel, chứ không chỉ nói ảnh này chứa gì (Nguồn 116). Metrics Reloaded, bộ khuyến nghị về validation cho image analysis, đặt semantic segmentation ở pixel level và phân biệt nó với image-level classification, object detection và instance segmentation (Nguồn 116; 119). Instance segmentation còn phải tách từng đối tượng riêng lẻ; semantic mask chỉ nói pixel thuộc lớp nào, không nói có bao nhiêu đối tượng và cái nào là cái nào.

Một mask có thể tồn tại ở hai trạng thái. Trước ngưỡng, đó là **probability map**: mỗi pixel một số trong $[0,1]$, ý nói "xác suất pixel này thuộc foreground". Sau ngưỡng, đó là **hard mask**: nhãn rời rạc, thường là 0/1. V-Net, phiên bản 3D của dòng tư tưởng này cho prostate MRI, mô tả output softmax cho foreground/background và chọn voxel foreground khi xác suất foreground cao hơn background trong setup của họ (Nguồn 117). Lưu ý phạm vi: đó là mô tả thiết kế của một bài báo trên một dữ liệu cụ thể, không phải policy ngưỡng cho dự án của chúng tôi.

Và một ranh giới ngôn ngữ mà Lan yêu cầu viết to: mask là vùng thuộc một lớp *theo reference annotation* — nhãn tham chiếu do con người hoặc quy trình định nghĩa. Nó không tự biến thành "bệnh thật", không phải kết luận chẩn đoán, càng không phải khuyến nghị can thiệp. Bước từ "pixel thuộc lớp X theo nhãn" tới "bệnh nhân có bệnh" đi qua intended use, chuẩn tham chiếu và workflow — những thứ chưa hề được duyệt trong dự án này.

## Một lưới 12×12 không mang bệnh

Minh mở fixture thay vì mở dataset. Lưới $12 \times 12$, tức 144 pixel; foreground là hình chữ nhật hàng 4–6, cột 4–7, đúng 12 pixel, chiếm $\frac{12}{144}=\frac{1}{12}\approx 8{,}3\%$. Bốn ô góc của hình chữ nhật — $(4,4)$, $(4,7)$, $(6,4)$, $(6,7)$ — được đặt tên là boundary cells để lần sau đếm "miss ở biên" có chủ đích. Tôi buộc ghi rõ trước khi chạy: shape $1 \times 1 \times 12 \times 12$ theo NCHW, convention foreground=1, không có xác suất, mọi mask là nhãn cứng (Nguồn 122).

"Foreground này không phải tổn thương," Lan nhắc. "Đó là hình học. Nếu các anh quên điều đó một lần, tôi dừng cả chuỗi."

Bốn prediction được đặt tên và định nghĩa trước: **empty** (toàn nền), **boundary_trimmed** (chỉ giữ khối trung tâm $2\times2$ của reference), **shifted_down** (reference dịch xuống một hàng), và **overfilled** (hình chữ nhật hàng 3–8, cột 3–8, tô rộng hơn reference). Mỗi prediction là một lỗi mà về sau một model thật có thể mắc — nhưng ở đây chúng được tạo tay, không phải model nào sinh ra.

## Pixel accuracy và sự lấn át của nền

Với nhãn cứng, mọi thứ quy về đếm pixel theo confusion counts: **TP** là prediction=1/reference=1; **FP** là prediction=1/reference=0; **FN** là prediction=0/reference=1; **TN** là prediction=0/reference=0. Pixel accuracy chỉ là

$$\text{accuracy}=\frac{TP+TN}{TP+FP+FN+TN}.$$

Bài toán nằm ở $TN$. Khi foreground nhỏ, nền áp đảo, nên một prediction rỗng — không đoán đúng một pixel foreground nào — vẫn có thể đạt accuracy cao. Trong fixture, empty có $(TP,FP,FN,TN)=(0,0,12,132)$, tức accuracy $=\frac{132}{144}=\frac{11}{12}\approx 91{,}67\%$, trong khi Dice và IoU đều bằng 0 (Nguồn 123). Đây là số liệu observed từ lần chạy fixture local đã lưu artifact: script deterministic, chỉ dùng Python standard library, chạy từ repository root, exit status 0, hash source và stdout được ghi trong run metadata (Nguồn 121; 122).

Linh không để con số ấy trôi qua. "phần 5 chúng ta đã học trò này rồi: metric phải trả lời failure mode, không phải tạo đường cong đẹp. Accuracy ở đây trả lời câu hỏi 'bao nhiêu pixel đúng trên toàn ảnh', trong khi câu hỏi của chị Lan là 'foreground ở đâu'. Hai câu hỏi khác số học."

Chúng tôi ghi quyết định đầu tiên của chương: pixel accuracy bị loại khỏi primary gate cho segmentation; mọi báo cáo phải kèm confusion counts và overlap đo riêng trên foreground (Nguồn 124). Không phải vì accuracy sai về mặt toán — nó đúng chính xác định nghĩa của nó — mà vì định nghĩa ấy không trỏ tới thuộc tính mà workflow cần.

## Dice, IoU và một quan hệ có thể kiểm

Hai metric quan trọng nhất cho overlap trong segmentation là Dice và IoU. Với cùng bộ đếm ở trên:

$$\text{Dice}=\frac{2TP}{2TP+FP+FN}, \qquad \text{IoU}=\frac{TP}{TP+FP+FN}.$$

Dice (DSC — Dice similarity coefficient) đo overlap giữa prediction và reference; ở mức pixel, Metrics Reloaded ghi rõ DSC chính là F1 score, còn IoU là intersection over union (Nguồn 119). Hai metric này không độc lập. Gọi $I=TP$ (giao của hai vùng) và $U=TP+FP+FN$ (hợp của hai vùng), ta có $2TP+FP+FN=TP+U=I+U$, nên

$$\text{Dice}=\frac{2I}{I+U}=\frac{2\,(I/U)}{1+I/U}=\frac{2\,\text{IoU}}{1+\text{IoU}}.$$

Quan hệ $\text{Dice}=\frac{2\,\text{IoU}}{1+\text{IoU}}$ là đồng nhất thức, đúng cho mọi cặp mask nhị phân tính theo cùng convention (Nguồn 119). Tôi bắt Minh kiểm trên chính fixture: IoU $=\frac{1}{3}$ phải cho Dice $=\frac{2\cdot\frac{1}{3}}{1+\frac{1}{3}}=\frac{1}{2}$; IoU $=\frac{1}{2}$ phải cho Dice $=\frac{2}{3}$. Cả hai khớp với giá trị observed của lần chạy (Nguồn 123). Cột số liệu của fixture, sau khi kiểm lại bằng Python trên phân số chính xác:

| prediction | TP | FP | FN | TN | accuracy | Dice | IoU | boundary miss |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| empty | 0 | 0 | 12 | 132 | $\frac{132}{144}\approx 0{,}917$ | $0$ | $0$ | 4 |
| boundary_trimmed | 4 | 0 | 8 | 132 | $\frac{136}{144}\approx 0{,}944$ | $\frac{1}{2}$ | $\frac{1}{3}$ | 4 |
| shifted_down | 8 | 4 | 4 | 128 | $\frac{136}{144}\approx 0{,}944$ | $\frac{2}{3}$ | $\frac{1}{2}$ | 2 |
| overfilled | 12 | 24 | 0 | 108 | $\frac{120}{144}\approx 0{,}833$ | $\frac{1}{2}$ | $\frac{1}{3}$ | 0 |

Bảng này là số liệu của fixture 12×12, không phải benchmark của model nào (Nguồn 123). Nhưng nó đủ để phá hai ảo tưởng.

Thứ nhất, accuracy và overlap kể hai chuyện khác nhau: boundary_trimmed và shifted_down cùng accuracy $\frac{136}{144}$ nhưng Dice khác hẳn ($\frac{1}{2}$ so với $\frac{2}{3}$). Thứ hai, và nguy hiểm hơn: boundary_trimmed và overfilled có **cùng** Dice $\frac{1}{2}$ và cùng IoU $\frac{1}{3}$, nhưng lỗi đối nghịch — dòng đầu bỏ sót 8 pixel foreground ($FN=8$, $FP=0$), dòng sau tô nhầm 24 pixel nền ($FP=24$, $FN=0$) (Nguồn 124). Một con số overlap không nói cho bạn lỗi nằm ở phía nào.

"Vậy hai mask này tương đương?" Linh hỏi, rồi tự trả lời trước khi ai kịp mở miệng: "Không. Một cái cắt mất biên, một cái tràn sang vùng không nên có. Với intended use đo kích thước hoặc loại trừ, chúng là hai sự cố khác nhau."

Lan gật: "Và cả hai cái đều có thể trông rất đẹp khi phủ màu."


![Sơ đồ U-Net hai mức: encoder giảm độ phân giải từ 32×32 xuống 8×8, decoder tăng lại, và hai skip connection nối đặc trưng encoder vào decoder cùng độ phân giải. Bên dưới là một ảnh tổng hợp, mask tham chiếu, dự đoán có skip và bỏ skip. Có skip Dice 0.973, lỗi biên 0.284; bỏ skip Dice 0.950, lỗi biên 0.541.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/225fd765-d59d-43a8-b14d-a347fdb37910.png)

*Hình 13b. U-Net nhỏ đã huấn luyện trên ellipse tổng hợp. Skip connection chuyển chi tiết biên từ encoder sang decoder: Dice chỉ chênh vài phần trăm nhưng lỗi biên gần gấp đôi khi bỏ skip. Một seed, không kết luận lâm sàng.*

## U-Net: context đi xuống, chi tiết đi lên

Minh hỏi câu kế tiếp rất tự nhiên: "Nếu feature map tầng cuối đã có context, sao không threshold nó luôn?"

"Vì tầng cuối đã trả giá cho context bằng spatial resolution," tôi nói, và vẽ chữ U lên bảng.

U-Net có hai nhánh đối xứng (Nguồn 116). **Contracting path** đi xuống: mỗi stage gồm các convolution 3×3 nối tiếp ReLU, rồi max pooling 2×2 stride 2 làm giảm kích thước không gian trong khi số feature channel tăng dần theo stage — mỗi tầng "nhìn" vùng rộng hơn, nắm context. **Expanding path** đi lên: feature map được upsample bằng up-convolution 2×2, rồi **concatenate** với feature map tương ứng từ contracting path — skip connection — trước khi qua các convolution tiếp theo. Skip connection ghép chi tiết độ phân giải cao từ phần đi xuống với biểu diễn giàu context từ phần đi lên; không có nó, output ở độ phân giải thấp chỉ vẽ được khối mơ hồ, không vẽ được biên.

Để thấy shape, tôi dùng một trace minh họa với convolution same-padding (giả định của ví dụ, không phải của paper gốc). Input $(1,1,64,64)$:

| stage | sau conv block | sau pool / up-conv | sau concat skip |
|---|---|---|---|
| contracting 1 | $(1,64,64,64)$ | $(1,64,32,32)$ | — |
| contracting 2 | $(1,128,32,32)$ | $(1,128,16,16)$ | — |
| contracting 3 | $(1,256,16,16)$ | $(1,256,8,8)$ | — |
| contracting 4 | $(1,512,8,8)$ | $(1,512,4,4)$ | — |
| bottleneck | $(1,1024,4,4)$ | — | — |
| expanding 4 | conv → $(1,512,8,8)$ | | concat với $(1,512,8,8)$ → $(1,1024,8,8)$ |
| expanding 3 | conv → $(1,256,16,16)$ | | concat với $(1,256,16,16)$ → $(1,512,16,16)$ |
| expanding 2 | conv → $(1,128,32,32)$ | | concat với $(1,128,32,32)$ → $(1,256,32,32)$ |
| expanding 1 | conv → $(1,64,64,64)$ | | concat với $(1,64,64,64)$ → $(1,128,64,64)$ |
| đầu ra | conv $1\times1$ → $(1,2,64,64)$: logit từng lớp cho từng pixel | | |

Trace này là simulated/illustrative để người đọc lần được NCHW; downsample làm giảm $H,W$ và tăng $C$, upsample và concatenate khôi phục resolution rồi gộp channel (Nguồn 116).

Hai chi tiết của paper gốc đáng nhớ. Một là: các convolution trong U-Net gốc là **valid** — không padding — nên mỗi conv làm mất border pixels, và feature map từ contracting path phải được **crop** cho khớp kích thước trước khi concatenate; output segmentation chỉ gồm các pixel có đủ context theo thiết kế đó, và paper dùng overlap-tile strategy với mirror extrapolation để xử lý vùng biên khi dự đoán ảnh lớn (Nguồn 116). Hai là: U-Net huấn luyện bằng pixel-wise softmax kết hợp cross-entropy, kèm weight map để bù tần suất lớp và nhấn mạnh dải phân cách giữa các cell chạm nhau — một lựa chọn thiết kế cho bài toán của họ, không phải chân lý chung (Nguồn 116).

Cảnh báo tôi viết cạnh chữ "skip connection": nó truyền chi tiết, không tự bảo đảm chi tiết đó đúng. Nếu feature map ở nhánh contracting phản ứng với một artifact của preprocessing, skip connection sẽ trung thành chuyển giao artifact đó xuống output. Shape khớp là điều kiện cần; không phải bằng chứng localization đúng.

Minh ghi thêm một dòng vào shape trace: concatenate không phải cộng hai tensor. Nếu hai nhánh có cùng $H,W$ nhưng lần lượt có $C=512$ và $C=512$, concatenate theo chiều channel tạo $C=1024$; phép cộng, nếu được dùng, vẫn giữ $C=512$ và đòi hỏi hai tensor tương thích từng phần tử. Chỉ nhìn hình chữ U mà bỏ qua trục nối là đủ để viết sai layer tiếp theo. Với U-Net gốc, crop còn làm kích thước không gian của skip nhỏ đi trước khi ghép. Vì thế diagram phải ghi cả trục concatenate, crop và convention NCHW — không chỉ những mũi tên đi xuống, đi lên. Tôi yêu cầu Minh lưu shape trace như một artifact kiểm tra riêng, để một thay đổi padding không âm thầm đổi ý nghĩa của toàn bộ mask (Nguồn 116).

## CE và Dice loss: hai tín hiệu khác nhau

Câu hỏi thực sự của tuần này nằm ở mục tiêu tối ưu. Cùng một probability map, hai loss có thể "thích" những prediction khác nhau.

**Pixel-wise cross-entropy** xem mỗi pixel là một bài toán phân lớp nhị phân. Với $N$ pixel, nhãn $y_i\in\{0,1\}$ và xác suất dự báo $p_i$ cho foreground:

$$L_{\text{CE}}=-\frac{1}{N}\sum_{i=1}^{N}\big[y_i\log p_i+(1-y_i)\log(1-p_i)\big].$$

CE phạt từng pixel theo độ tự tin sai lầm: một pixel foreground được dự báo $p_i=0{,}5$ đóng góp $\log 2\approx 0{,}693$; dự báo $0{,}9$ chỉ đóng góp $\log\frac{10}{9}\approx 0{,}105$. Tín hiệu của nó là *per-pixel*, tách rời việc pixel này đứng cạnh pixel nào.

**Soft Dice loss** ngược lại hướng tới overlap của toàn bộ vùng. Dạng thường viết với prediction mềm $p_i$ và target mềm $g_i$ là

$$L_{\text{Dice}}=1-\frac{2\sum_i p_i g_i}{\sum_i p_i+\sum_i g_i+\varepsilon},$$

trong đó $\varepsilon$ (hoặc smoothing) giữ mẫu số khác 0 khi cả hai vùng rỗng. Cần nói ngay về convention: V-Net viết Dice loss khả vi với mẫu số $\sum_i p_i^2+\sum_i g_i^2$ (Nguồn 117), nhiều implementation khác dùng dạng tổng không bình phương như trên; hai dạng không trộn lẫn được và gradient khác nhau. Chọn cái nào thì ghi cái đó, và metric báo cáo phải dùng đúng convention tương ứng (Nguồn 117; 118).

Để thấy hai loss có thể phân vân khác nhau, Linh dựng một ví dụ nhỏ trên chính mask fixture, với xác suất do chúng tôi tự đặt — simulated, chỉ minh họa tín hiệu (Nguồn 122). Nền: cả 132 pixel nền có $p=0{,}01$ (đóng góp như nhau vào hai phương án nên có thể bỏ qua khi so sánh chênh lệch). Phương án **A** "tự tin nhưng thiếu": giữ khối trung tâm $2\times2$ với $p=0{,}9$, tám pixel foreground còn lại $p=0{,}5$. Phương án **B** "thiếu tự tin nhưng phủ đủ": cả 12 pixel foreground đều $p=0{,}5$.

Tính theo công thức trên, mỗi pixel: CE của A là $\frac{4\log\frac{1}{0{,}9}+8\log\frac{1}{0{,}5}+132\log\frac{1}{0{,}99}}{144}\approx 0{,}0506$; CE của B là $\frac{12\log\frac{1}{0{,}5}+132\log\frac{1}{0{,}99}}{144}\approx 0{,}0670$. CE thích A — nó thưởng cho độ tự tin ở bốn pixel đúng, dù tám pixel còn lại chỉ "mờ mưa". Với soft Dice đúng convention đang viết, A cho $\frac{2\cdot(4\cdot0{,}9+8\cdot0{,}5)}{(4\cdot0{,}9+8\cdot0{,}5)+12}=\frac{15{,}2}{19{,}6}\approx0{,}7755$, còn B cho $\frac{12}{18}=\frac{2}{3}\approx0{,}6667$. Cả hai tín hiệu đều thích A trong ví dụ này; đó là kết quả cần ghi, không được bẻ số để tạo một bài học đẹp hơn. Ví dụ này chỉ minh họa rằng phải chốt convention và kiểm arithmetic; việc hai loss ưu tiên khác nhau cần một fixture khác được thiết kế và kiểm riêng. Mỗi phép tính đã được kiểm lại bằng Python trước khi vào chương; đây là minh họa arithmetic trên simulated probabilities, không phải kết quả huấn luyện.

Vậy loss nào thắng? Không ai được trả lời câu đó kiểu tổng quát, và đây là chỗ các thiết kế loss hiện đại thể hiện giả định của mình. **Generalized Dice Loss** xử lý imbalance bằng cách gán trọng số lớp $w_l$ tỉ lệ nghịch với bình phương volume reference của lớp đó, để lớp nhỏ có tiếng lớn hơn trong tổng loss (Nguồn 118). **Tversky loss** tổng quát hóa Dice bằng hai hệ số: $\alpha$ phạt FP, $\beta$ phạt FN; $\alpha=\beta=0{,}5$ cho đúng Dice, và tăng $\beta$ là nói rõ "bỏ sót tốn hơn tô nhầm" trong hàm mất mát (Nguồn 120). Bài báo gốc của Tversky minh họa trên lesion MS trong MRI 3D — bối cảnh gần câu hỏi của chúng tôi, nhưng vẫn không phải phép chọn hệ số cho hệ thống của chúng tôi.

Lan chặn trước khi có ai kịp đề xuất: "Tăng $\beta$ nghĩa là viết vào code một quan điểm về chi phí bỏ sót. Cái đó là của lâm sàng, phải đến từ intended use và reference standard, không phải từ một score retrospective trên fixture."

Chúng tôi ghi lại thành protocol: so sánh CE, Dice, Generalized Dice và Tversky trên cùng prediction set, ghi rõ logits/probability, $\varepsilon$, convention và gradient check; chưa chọn loss nào. Loss là tín hiệu tối ưu; metric là cách đánh giá output; và Metrics Reloaded còn cảnh báo đừng chọn metric chỉ để khớp loss đang train (Nguồn 119).

## Bờ, tổn thương nhỏ và vị trí quan trọng

Cột cuối trong bảng fixture là boundary miss — số trong bốn ô góc đã định nghĩa mà prediction bỏ sót: empty và boundary_trimmed miss cả 4, shifted_down miss 2, overfilled miss 0 (Nguồn 123). Linh yêu cầu ghi chú dài hơn cột số: chỉ báo này là quy ước của fixture, không phải một boundary metric tổng quát; nó không đo khoảng cách biên, không tính pixel spacing, và không thay thế các metric khoảng cách khi intended use cần đo biên thật.

Đây là lúc bộ khuyến nghị metric trở nên cụ thể. Metrics Reloaded khuyên chọn metric theo **problem fingerprint** của bài toán: biên có quan trọng không, volume có quan trọng không, cấu trúc dạng ống và centerline có quan trọng không, annotation có nhiễu không, prediction có cần calibration không (Nguồn 119). Nếu FP và FN không đối xứng, $F_\beta$ cho phép ưu tiên một phía; nếu cấu trúc dạng mạch, có metric riêng cho centerline; nếu biên quan trọng, overlap-only không đủ và cần metric bổ sung dựa trên khoảng cách biên (Nguồn 119). Một protocol segmentation hợp lý vì thế không giả định có một con số duy nhất dùng được cho mọi task, mọi kích thước tổn thương và mọi vị trí sai (Nguồn 119; 124).

Linh chuyển thành yêu cầu báo cáo: Dice/IoU phải theo **case**, theo **class**, theo **size strata** và subgroup — vì một aggregate đẹp có thể che một tổn thương nhỏ bị mất toàn bộ, miễn là những tổn thương lớn còn overlap tốt. Kèm theo đó là boundary overlay và, khi cần, metric khoảng cách biên. Một prediction có thể mượt, Dice khá, và vẫn sai đúng nơi cần nhìn.

Tuấn chỉ xuất hiện qua một tin nhắn cuối buổi: "Milestone ghi sao?" Tôi trả lời: "Segmentation protocol design. Không phải model demo." Cậu xác nhận trong ba phút — một cải tiến thật sự so với hồi đầu dự án.

Trên bảng trắng, tôi viết ba cột. **Đã biết:** metric hệ fixture, quan hệ Dice–IoU, hai loss kể hai câu chuyện khác nhau, aggregate có thể che lỗi vị trí. **Cần chạy:** loss comparison có kiểm soát, shape trace trên kiến trúc thật, protocol per-case/per-size, boundary metric đúng nghĩa. **Không được suy ra:** mọi thứ về patient, model trained, convergence, sensitivity/specificity, clinical utility. Ranh giới từ phần 11 vẫn đứng nguyên: không có tensor từ ảnh bệnh nhân trước khi object contract, privacy review, intended use và label policy được duyệt.

## Đẹp không có nghĩa là đúng ở chỗ này

Buổi cuối tuần, Minh hỏi câu có vẻ vô hại: "Em làm overlay đẹp hơn một chút cho buổi review được không? Màu mềm hơn, biên mượt hơn."

Lan kéo fixture lên, phóng tới hàng biên của hình chữ nhật — đúng vùng mà boundary_trimmed đã cắt mất, nơi các ô góc nằm. Cô nói, chậm hơn thường lệ:

"Đẹp không có nghĩa là đúng ở chỗ này."

Cô yêu cầu buổi review phải nhìn cùng lúc: raw input, reference annotation, mask, metric tính theo vùng, và lineage từ input tới output. Một mask không kèm được cả năm thứ đó thì trạng thái là hold — không phát đi đâu cả.

Tôi đóng notebook với một handoff mới. Feature map từ phần trước chỉ là đầu vào *có thể xem xét*; mask là một claim cần target, loss, metric và kiểm riêng. Câu hỏi chúng tôi mang sang tuần sau không phải "chọn model nào", mà là một câu khó hơn về giao diện: làm thế nào để hệ thống biết lúc nào phải giữ một mask lại và đưa cho bác sĩ xem, thay vì phát ra một màu thuyết phục?

## Phòng thí nghiệm nhỏ: U-Net có và không có skip connection

Ở `labs/l05_unet`, một U-Net hai mức (29.641 tham số) học tách một vùng hình elip khỏi nền nhiễu trên ảnh 32×32 tổng hợp. Trên 120 ảnh kiểm tra giữ lại, Dice là 0,973 và lỗi biên 0,284. Khi bỏ các skip connection mà giữ nguyên phần còn lại, Dice vẫn là 0,950, chỉ kém hai điểm phần trăm, nhưng lỗi biên tăng lên 0,541, gần gấp đôi. Đây là ví dụ cụ thể cho điều phần lý thuyết ở trên đã nói về Dice: một số liệu chồng lấp theo vùng có thể che đi chính chỗ mà mô hình sai, vốn là đường biên.

Cần đọc kết quả với giới hạn của nó: một seed, hình dạng đơn giản, không có khoảng tin cậy và không có bệnh nhân. Phép thử cho thấy skip connection chuyển chi tiết ở độ phân giải cao sang decoder; nó không cho biết U-Net sẽ làm gì với tổn thương thật.

## Tài liệu tham khảo

- **[116]** Ronneberger O, Fischer P, Brox T. U-Net: Convolutional Networks for Biomedical Image Segmentation. arXiv:1505.04597v1 [cs.CV], 18 May 2015. Abstract: https://arxiv.org/abs/1505.04597; PDF: https://arxiv.org/pdf/1505.04597 (retrieved 2026-12-13). Checked abstract and §1 Introduction (PDF p.1), Fig. 1/2 and §2 Network Architecture (PDF pp.2–4), §3 Training (PDF pp.4–5). Open-access primary paper supporting the distinction between image-level classification and pixel-wise localization, and the U-Net contracting path, expanding path, copied/cropped skip features, valid convolutions, overlap-tile strategy, softmax/cross-entropy training and weight maps. The paper's results are specific to its microscopy tasks and do not validate ASCLEPIUS or a clinical lesion workflow. (nguồn).
- **[117]** Milletari F, Navab N, Ahmadi S-A. V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation. arXiv:1606.04797v1 [cs.CV], 15 Jun 2016. Abstract: https://arxiv.org/abs/1606.04797; PDF: https://arxiv.org/pdf/1606.04797 (retrieved 2026-12-13). Checked abstract and §2 Method (PDF pp.1, 3–4), §3 Dice loss layer (PDF p.6), §3.1 Training and §3.2 Testing (PDF pp.6–7). Open-access primary paper supporting volumetric fully convolutional segmentation, the foreground/background imbalance motivation, a differentiable Dice objective, softmax voxel outputs and the paper's prostate-MRI setup. Its formula, data, thresholding and reported performance are specific to the paper; no result transfers to ASCLEPIUS. (nguồn).
- **[118]** Sudre CH, Li W, Vercauteren T, Ourselin S, Cardoso MJ. Generalised Dice overlap as a deep learning loss function for highly unbalanced segmentations. arXiv:1707.03237v3 [cs.CV], 14 Jul 2017. Abstract: https://arxiv.org/abs/1707.03237; PDF: https://arxiv.org/pdf/1707.03237 (retrieved 2026-12-13). Checked abstract and §2.1 Loss functions for unbalanced data (PDF pp.1–3), GDL/GDLv definition (PDF p.3), §3.1 Experiments (PDF pp.4–5). Open-access primary paper supporting Generalized Dice Loss and inverse-reference-volume weighting as a class-rebalancing design for highly unbalanced segmentation, plus the paper's controlled comparisons across loss functions, learning rates, patch sizes and imbalance. It does not establish a universal solution to imbalance or any ASCLEPIUS performance. (nguồn).
- **[119]** Maier-Hein L et al. Metrics Reloaded: Recommendations for image analysis validation. arXiv:2206.01653v8 [cs.CV], 23 Feb 2024. Abstract: https://arxiv.org/abs/2206.01653; PDF: https://arxiv.org/pdf/2206.01653 (retrieved 2026-12-13). Checked §2.1–2.2/problem fingerprint (PDF pp.4–12), §2.3 Semantic segmentation (PDF pp.15–16), Supplementary Note 2.3 on semantic-segmentation metrics (PDF pp.82–84), and metric definitions/relations including DSC, IoU, Fβ and boundary metrics (Supplementary Note 2.3, PDF pp.82–84). Open-access recommendation framework supporting task-specific metric selection: DSC/IoU for overlap, Fβ for FP/FN preference, clDice for centerlines/tubular structures, and complementary boundary/volume metrics when the problem fingerprint requires them. It also warns against selecting validation metrics solely to match the training loss. This is methodological guidance, not validation of ASCLEPIUS. (nguồn).
- **[120]** Salehi SSM, Erdogmus D, Gholipour A. Tversky loss function for image segmentation using 3D fully convolutional deep networks. arXiv:1706.05721v1 [cs.CV], 18 Jun 2017. Abstract: https://arxiv.org/abs/1706.05721; PDF: https://arxiv.org/pdf/1706.05721 (retrieved 2026-12-13). Checked §1 Introduction (PDF pp.1–2), §2.1 Network architecture and §2.2 Tversky loss layer (PDF pp.2–3), especially Eq. (2) and the α/β interpretation. Open-access primary paper supporting the Tversky index as a Dice generalization whose α and β terms control FP and FN penalties, respectively, including the paper's 3D MS-lesion MRI context. It does not authorize a clinical FP/FN policy or establish ASCLEPIUS performance. (nguồn).
- **[121]** Observed stdout artifact from a deterministic repository-local CPython standard-library run of seg_metrics_lab.py. The run computes pixel accuracy, Dice, IoU, confusion counts, and the fixture-defined corner-cell boundary-miss count for four predictions over one 12x12 binary reference. Inputs are synthetic; only the calculations and serialized output are observed. (quan sát cục bộ từ thí nghiệm).
- **[122]** Invented fixture inputs: a 12x12 binary reference with a 3x4 foreground rectangle (12 foreground pixels and 132 background pixels), four designated corner boundary cells, and empty, boundary-trimmed, one-row-shifted, and overfilled predictions. These are geometric educational inputs, not an image, patient, lesion label, trained model output, or reference standard. (mô phỏng).
- **[123]** Observed arithmetic from the saved fixture output: empty has accuracy 132/144, Dice 0 and IoU 0; boundary_trimmed has (TP,FP,FN,TN)=(4,0,8,132), Dice 1/2 and IoU 1/3; shifted_down has (8,4,4,128), Dice 2/3 and IoU 1/2; overfilled has (12,24,0,108), Dice 1/2 and IoU 1/3. Every confusion-count total is 144. These values describe this fixture only. (quan sát cục bộ từ thí nghiệm).
- **[124]** Bounded interpretation: in this synthetic class-imbalanced fixture, high pixel accuracy can coexist with zero foreground overlap, and equal Dice/IoU can hide opposite FP/FN patterns. The inference is limited to the defined masks and formulas; it does not establish model behavior, clinical importance, or a universal metric policy. (suy luận).
