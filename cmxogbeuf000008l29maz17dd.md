---
title: "Chương 20. Bản ghi sau âm thanh"
datePublished: 2026-12-15T08:40:21.646Z
cuid: cmxogbeuf000008l29maz17dd
slug: ch-ng-20-b-n-ghi-sau-m-thanh
tags: artificial-intelligence, machine-learning, healthcare

---

![Sáu giai đoạn từ ASR đến so với hồ sơ cho câu 'Bệnh nhân không có ho'. ASR bỏ từ 'không' mà vẫn đạt độ tin cậy 0,97 ở mọi từ; chuẩn hoá, trích xuất (ho: khẳng định), sinh tóm tắt và kiểm chứng đều trung thành với đầu vào lỗi và kiểm chứng đạt 10/10; chỉ bước so với hồ sơ phát hiện xung đột phân cực và chuyển bản tóm tắt sang cần người xem lại, nơi người xem mô phỏng từ chối.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/61984cf0-a26b-43f1-8f50-d5ef9bcf514e.png)

*Hình 20. Dấu vết thật từ cài đặt tham chiếu: ASR bỏ từ phủ định nhưng giữ độ tin cậy cao, mọi giai đoạn sau trung thành với lỗi, validator đạt 10/10 vì chạy lại cùng bộ trích xuất, và chỉ đối chiếu hồ sơ độc lập chặn được bản nháp. Lỗi chèn có chủ đích trên dữ liệu tổng hợp; tách biệt với SUMMARY-17/I001.*

## Câu cuối trên màn hình

Sáng hôm đó, Minh mở cuộc họp bằng đúng câu khiến Lan dừng lại ở cửa phòng.

“Tóm tắt: bệnh nhân có tiền sử tăng huyết áp.”

Câu hiện trên một thẻ màu trắng, sạch đến mức khó chịu. Bên dưới là nút **xác nhận**, cạnh đó là dấu tích xanh và một dòng nhỏ: *đã tạo bản ghi*. Không có audio, không có đoạn văn bản nguồn, không có người nói, cũng không có khoảng thời gian nào trong cuộc trò chuyện mà tôi có thể kéo về.

Lan không ngồi. “Đừng đưa tôi câu cuối.”

Minh chạm bàn phím rồi dừng tay.

“Cho tôi thấy nó đã đi qua những đâu,” cô nói. “Từ câu trả lời này quay ngược lại: ai nói, nói khi nào, hệ thống nghe được gì, và nếu không biết thì ai phải giữ nó lại?”

Tôi nhớ câu Minh đặt ra cuối buổi trước: nếu audio hay transcript chưa có nguồn đáng tin, từ chối ở bước sau có đủ không? Lan đã yêu cầu mang “đường đi” của câu trả lời. Bây giờ cô đòi đường đi ấy trên một câu cụ thể.

Minh kéo ra năm cửa sổ: waveform, transcript, turns, facts và draft. Mỗi cửa sổ nói một giọng khác. Waveform chỉ là đường màu xanh; transcript có timestamp; turns dùng `speaker_A` và `speaker_B`; facts có concept chuẩn hóa; draft trôi chảy; validation hiện chữ *pass*.

“Gói này là trace thật à?” Huy hỏi. Anh đến sớm, đúng kiểu của một người từng mua lại đủ loại sự cố tích hợp.

“Gói review hư cấu của mình,” Minh đáp nhanh. “Em dựng để mô phỏng đường đi.”

“Vậy gọi nó là gói hư cấu ngay trên màn hình,” Lan nói. “Đừng để dấu tích làm người ta quên điều đó.”

Tôi kéo bảng trắng lại và viết một mũi tên dài:

`audio → ASR → turn attribution → extraction → generation → validation → review/write boundary`

Một ambient scribe không biến âm thanh thành sự thật chỉ bằng một bước. Các mô tả về công nghệ scribe môi trường cũng xem đây là chuỗi chuyển đổi nhiều tầng, từ âm thanh lâm sàng sang dữ liệu số, văn bản rồi bản nháp; bản nháp không phải bản ghi trực tiếp của cuộc gặp (Nguồn 207; 208).

“Câu sai bắt đầu ở đâu?” Minh hỏi.

“Chưa biết,” tôi nói. “Nhưng ta có thể thiết kế cách biết. Và nếu không giữ được đường đi, ta cũng không được gọi câu cuối là bằng chứng.”

## Đóng băng gói bằng chứng

Huy không nhìn chữ *tăng huyết áp*. Anh nhìn tên file.

“Transcript trên UI có hash không? Prompt thực tế có hash không? Retry thì sao? Nếu lần chạy đầu fail và lần hai thành công, ta đang nhìn cuộc trò chuyện của lần nào?”

Minh mở log. Một dòng ghi `transcript_view.json`; dòng khác ghi `prompt_context.txt`. Không có quan hệ rõ ràng giữa hai bytes đó. Tôi có thể nhìn thấy một transcript, nhưng chưa thể chứng minh đó là đúng chuỗi đã đi vào generator. Một đoạn hiển thị có thể đã được làm tròn timestamp, sắp xếp lại, hoặc lấy từ lần chạy trước. Transcript đẹp trên UI không phải chứng cứ về prompt.

Huy lấy bút đỏ khoanh sáu trường: `artifact_id`, `input_stage`, `source_hash`, `span`, `config_version`, `review_state`.

“Mỗi tầng cần một bản ghi bất biến,” anh nói. “Không cần blockchain. Cần biết record này nhận bytes nào, sinh ra từ record nào, dùng cấu hình nào, và nó được phép làm gì. Nếu thiếu artifact, ghi thiếu.”

Provenance không phải chiếc tem chứng nhận một câu là đúng. Nó là hợp đồng định danh: mọi artifact giữ ID, nguồn, span, cấu hình và trạng thái, để câu hỏi “thứ này từ đâu ra” có thể kiểm tra. Hash khớp không có nghĩa audio đã nói “có tiền sử”; nó chỉ giúp ta không nhầm một audio với một audio khác.

Trong lab local, một fixture mô phỏng nối năm record ASR, turn attribution, extraction, generation và validation. Mỗi record giữ timestamp, token span, source hash, record hash và liên kết stage trước; output xác nhận thứ tự cùng `all_source_hashes_match=true` (Nguồn 218; 219). Đây chỉ là kiểm tra tính liên tục của fixture, không xác thực audio hay gói hư cấu của Minh.

Đây là thay đổi đầu tiên trong cách điều tra. Chúng tôi không được phép bắt đầu bằng chữ *hallucination*. Nơi câu ấy lần đầu mang nghĩa “tiền sử tăng huyết áp” chưa được quan sát: có thể là ASR, lượt nói, context assembly, extraction, generation, hoặc validation. Chưa nhánh nào được ưu tiên.

## Khi từ đúng vẫn có thể sai

Linh đến muộn hai phút, tay cầm một bản in có ba dòng gạch chân.

“Đừng trộn ASR với người nói,” cô nói trước cả khi kéo ghế. “Nhận dạng tiếng nói trả lời câu hỏi *từ nào xuất hiện trong tín hiệu*. Diarization trả lời *ai nói khi nào*. Hai tầng khác nhau, hai metric khác nhau, và lỗi của tầng này không tự sửa lỗi tầng kia.”

Cô viết `no → a` ở dòng thứ nhất, `milligrams → milliliters` ở dòng thứ hai. Dòng thứ ba chỉ là một từ đệm bị thay.

“Nếu reference có $N$ từ, WER thường được tính là $\mathrm{WER}=(S+D+I)/N$,” Linh nói. “$S$ là substitution, $D$ là deletion, $I$ là insertion. Công cụ chấm điểm của NIST đếm correct, insertion, deletion và substitution trong alignment, và mặc định coi các lỗi từ có trọng số ngang nhau (Nguồn 205). Protocol phải nói rõ tokenization, normalization, chữ hoa, dấu câu, quy tắc số và đơn vị trước khi so sánh. Ngay cả khác biệt format nhỏ cũng có thể làm WER đổi; tài liệu Whisper ghi có trường hợp chuẩn hóa làm WER giảm đáng kể (Nguồn 204).”

Tôi viết thuật toán lên bảng, để alignment hiện nguyên vẹn thay vì chỉ một con số:

```text
dp[0][j] = j
dp[i][0] = i
dp[i][j] = min(
    dp[i-1][j] + 1,                          # xóa reference[i]
    dp[i][j-1] + 1,                          # chèn hypothesis[j]
    dp[i-1][j-1] + (reference[i] != hyp[j])  # khớp hoặc thay thế
)
```

Khoảng cách Levenshtein ở ô cuối là số phép sửa ít nhất khi chuyển reference thành hypothesis. Với chuỗi dài, back-pointer tách substitution, deletion và insertion; WER là tỷ lệ trên reference, không phải xác suất an toàn.

Linh bắt tôi làm một ví dụ nhỏ bằng tay. Reference là `no fever today`, hypothesis là `a fever today`. Bảng DP trông như sau:

| | ∅ | a | fever | today |
|---|---|---|---|---|
| ∅ | 0 | 1 | 2 | 3 |
| no | 1 | 1 | 2 | 3 |
| fever | 2 | 2 | 1 | 2 |
| today | 3 | 3 | 2 | 1 |

Hai token cuối khớp nên đường chéo đi thẳng; ô tương ứng `no` với `a` trả giá một substitution. Kết quả cuối là 1, tức $S=1$, $D=0$, $I=0$, $N=3$, và $\mathrm{WER}=1/3$. Không cần chạy code để biết điều đó.

“Nhưng tay phải khớp với lab,” Linh nói.

Lab dùng ba fixture 20 token, mỗi fixture chỉ có một substitution: một thay từ đệm/mạo từ, một đổi `no` thành `a` ở vị trí phủ định, một đổi `milligrams` thành `milliliters` ở vị trí đơn vị. Output quan sát ghi cùng một giá trị cho cả ba: $S=1$, $N=20$, nên $\mathrm{WER}=(1+0+0)/20=0{,}05$ (Nguồn 214; 215). Phép tính tay và output thống nhất. Đầu vào là dữ liệu mô phỏng; cái được quan sát là phép tính chạy local.

Ba dòng bằng nhau không có nghĩa ba lỗi bằng nhau: từ đệm minh họa tác động thấp, còn phủ định và đơn vị có thể đổi nghĩa câu. Đây là fixture, không phải lỗi thuốc thật hay chỉ dẫn dùng thuốc. WER đếm phép sửa; tác động ngữ nghĩa cần phân tích riêng.

“Vậy WER thấp không cứu được câu này?” Minh hỏi.

“WER thấp chỉ nói chuỗi gần reference theo protocol đã chọn,” Linh đáp. “Nó không nói token hiếm, phủ định, dose hay vai trò người nói có đúng. Và nó không chỉ ra lỗi nằm ở tầng nào.”

Điều đó gợi ý một khái niệm mà nhóm gọi tạm là *critical-error rate*: thay vì chỉ báo cáo WER tổng, tách riêng các nhóm lỗi có hậu quả ngữ nghĩa lớn như phủ định, tên thuốc, dose và đơn vị. Đây là suy luận có giới hạn: nó lấy ý từ việc WER mặc định đếm lỗi ngang bằng (Nguồn 205), từ yêu cầu đánh giá negation trên nhãn chuyên gia trong văn bản lâm sàng (Nguồn 211), và từ việc schema medication phải báo cáo theo từng lớp ngữ cảnh thay vì một điểm tổng (Nguồn 212). Nó không phải một metric chuẩn hóa, không có ngưỡng, và không được suy rộng ra ngoài những nguồn này. Tôi ghi nó vào bảng với nhãn **inference — bounded**, không phải một con số.

Tôi quay lại gói của Minh. “Nếu `no` bị nhận thành `a`, H1 là ASR. Ta cần audio segment, reference được phép dùng, word timestamps và alternatives nếu hệ thống có. Nếu transcript giữ nguyên từ nhưng sai người nói, đó là nhánh khác. Chưa nhánh nào thắng.”

## Who spoke when

Minh phóng to turns. `speaker_A` có câu hỏi của bác sĩ; `speaker_B` có câu trả lời của bệnh nhân. Nhưng hai nhãn ấy chỉ là nhãn ẩn danh sinh ra từ thuật toán gán lượt. Chúng không tự mang nghĩa “bác sĩ” và “bệnh nhân”.

Diarization được định nghĩa quanh câu hỏi “who spoke when”: gán audio vào các lớp speaker theo thời gian. DER thường gồm ba thành phần: false alarm của speech, missed speech và speaker confusion; và theo thời lượng, DER không phải luôn phản ánh độ chính xác của transcript ở mức từ, nên có người tách thêm WDER theo từ (Nguồn 206). Một vùng overlap được gán cho sai người có thể để nguyên từng từ trong transcript mà vẫn làm đảo ý nghĩa lâm sàng.

Linh tách hai lỗi mà bản demo trước đã gộp làm một. Trong DER chuẩn, nhãn hypothesis được ánh xạ tối ưu một-một sang nhãn reference trước khi đếm speaker confusion. Vì vậy một phép đổi tên speaker nhất quán trên toàn clip không phải lỗi diarization. Fixture có hai turn, mỗi turn dài hai giây, giữ nguyên từ và thời điểm; $T_{ref}=4$ giây và WER bằng 0.

Ở **case A**, cả hai turn hypothesis đều mang `speaker_A`, trong khi reference lần lượt là `speaker_A`, `speaker_B`. Ánh xạ một-một tối ưu chỉ có thể khớp một trong hai turn; turn còn lại vẫn nhầm trong hai giây. Không có speech giả hay bỏ sót:

$$
\mathrm{DER}_{A}=\frac{FA+Miss+Conf}{T_{ref}}=\frac{0+0+2}{4}=0{,}5.
$$

Ở case A, WER bằng 0 nhưng standard optimal-mapping DER là 0,5: một turn đúng, một turn nhầm (Nguồn 216; 217). Ở **case B**, hypothesis đổi `speaker_A` và `speaker_B` trên cả hai turn. Ánh xạ tối ưu đơn giản đổi lại hai nhãn, nên $FA=0$, $Miss=0$, $Conf=0$ và standard DER bằng 0. Tuy nhiên, nếu downstream cố định `speaker_A → clinician`, `speaker_B → patient` mà không kiểm chứng role map, cả bốn giây bị gán sai clinical role: fixed-role attribution error $=4/4=1{,}0$. Cả hai case đều có WER bằng 0. Như vậy DER chuẩn bất biến với hoán vị nhãn toàn cục; nó không xác nhận ánh xạ speaker-to-role.

Lan khoanh nhãn `speaker_A` trên màn hình.

“Đừng đổi nó thành `clinician` trong fact object nếu chưa có role map,” cô nói. “Người nói có thể là bệnh nhân, bác sĩ, người nhà, hoặc một kênh chưa xác định. Speaker identity và clinical role là hai trường riêng. Gán nhầm người nói có thể đảo experiencer: ‘tôi không dùng thuốc đó’ thành phát biểu của bác sĩ, và một phủ định của bệnh nhân biến mất khỏi hồ sơ chỉ vì nhãn.”

Tôi tưởng tượng lại câu trong gói hư cấu. Nếu bệnh nhân nói “tôi không có tiền sử tăng huyết áp”, transcript đúng từ nhưng turn bị hoán đổi, extraction có thể gán câu phủ định cho bác sĩ. Nếu bác sĩ hỏi “mẹ có tăng huyết áp không?”, một hệ thống bỏ qua speaker và experiencer có thể biến tiền sử gia đình thành tiền sử của bệnh nhân. Nếu hai người nói chồng lên nhau, ngay cả ranh giới timestamp cũng là một phần của bất định.

“Nhớ giới hạn,” tôi nói. “Ta chưa biết câu nào đã được nói trong packet hư cấu. Đây là phép tách giả thuyết, không phải lời giải.”

## Một concept chưa phải một fact

Minh mở cửa sổ extraction. Bên trong chỉ còn:

```json
{"concept":"hypertension","normalized":"HTN"}
```

Lan lắc đầu.

“Cái này không đủ để tôi ký.”

Tôi thêm các trường lên bảng: `assertion`, `experiencer`, `temporality`, `uncertainty`, `evidence_span`, `source_turn`, `review_state`. Cùng một concept có thể đứng trong những câu hoàn toàn khác nhau:

- “Không có tiền sử tăng huyết áp.”
- “Mẹ có tăng huyết áp.”
- “Đã từng bị tăng huyết áp.”
- “Có thể tăng huyết áp.”

Nhận diện thực thể chỉ cho biết cụm nào giống một concept. Nó không tự trả lời phủ định, người trải nghiệm, thời điểm hay mức chắc chắn. Các nghiên cứu về negation và speculation trong văn bản lâm sàng nhấn mạnh vai trò của nhãn ngữ cảnh và đánh giá theo task; kết quả trên radiology reports không phải bằng chứng cho audio scribe hay dose (Nguồn 211). Tương tự, một schema medication theo ngữ cảnh có thể tách current medication, discontinued/no medication, adverse events và allergies, nhưng hiệu năng của một corpus cụ thể không chứng minh độ an toàn của liều thuốc trong ASCLEPIUS (Nguồn 212).

Minh nhìn object của mình. “Nếu em thêm `assertion: present` thì sao?”

“Thì em đã biến thiếu thông tin thành một khẳng định,” Lan nói. “Span đâu? Timestamp nào trỏ về audio? Experiencer là ai? Nếu là thuốc, amount, unit, route, frequency và duration đâu? Không được tự điền phần còn thiếu cho đẹp schema.”

Linh đề xuất minimal-pair fixture: giữ nguyên concept, thay đúng một thuộc tính, rồi ghi span và source turn. Bốn cặp câu bên trên là hạt giống cho fixture ấy, không phải cách giải packet hiện tại. Chúng tôi chưa có transcript được phép dùng hay kết quả extraction để báo cáo.

Tôi nối fact với transcript bằng mũi tên ghi `span=[...]`, rồi nối tiếp về timestamp của audio. Một fact không có span reachable từ source có thể vẫn tồn tại như một gợi ý cần review, nhưng không được mang vẻ ngoài của một fact đã xác minh.

## Đặt generator dưới nghi vấn, nhưng không kết tội

Minh đóng cửa sổ facts và mở draft. “Nếu facts đúng mà câu cuối sai thì generator chịu trách nhiệm.”

“Có thể,” tôi đáp. “Trước hết, đóng băng facts.”

Chúng tôi sao chép JSON facts sang một file chỉ đọc, ghi hash, rồi viết lên bảng tập bằng chứng được phép: generation chỉ được nhìn các facts đủ thuộc tính và có span, phải ghi nhận fact nào được đưa vào, fact nào bị loại vì thiếu assertion hay thiếu experiencer, prompt bytes nào đã dùng, và output nào sinh ra từ lần chạy nào.

Tôi chia sai sót của tầng sinh thành ba loại. **Omission** là draft bỏ mất fact có bằng chứng. **Unsupported addition** là draft thêm “tăng huyết áp” khi frozen facts không có assertion như vậy. **Contradiction** là draft đổi “không có” thành “có”, hoặc đổi người trải nghiệm, thời điểm, liều hay đơn vị. Một câu trôi chảy không phân biệt được ba loại này; trơn tru là đặc tính bề mặt, không phải bằng chứng grounding.

Minh đề nghị chạy so sánh constrained/template với generator giống production trên cùng frozen facts.

“Đề xuất, chưa chạy,” tôi nói. “Không bịa output để chứng minh model. Nếu chạy, phải có artifact: input hash, output, và báo cáo unsupported claim.”

Những báo cáo công khai về scribe môi trường thường đo thời gian, after-hours work và sự hài lòng. Một cohort hồi cứu tại một khoa cấp cứu ghi nhận liên quan giữa công cụ và thời gian ghi chép trên shift, trong một trung tâm và với việc tự chọn sử dụng; con số thời gian ấy không là kết quả factual hay an toàn cho dự án này (Nguồn 209). Một viewpoint về đánh giá scribe cũng cảnh báo các miền như narrative fidelity, communication quality và equity thường bị thiếu trong báo cáo, kèm phân tích lỗi hạn chế có omission thường xuyên; đó là lý do mở rộng evaluation, không phải một ước lượng cho ASCLEPIUS (Nguồn 210).

Lan chỉ vào câu cuối. “Nếu frozen facts chỉ có `hypertension` mà không có assertion, generator phải bị giới hạn thế nào?”

“Hoặc giữ fact ở trạng thái review,” tôi nói. “Hoặc không phát câu. Nếu nó phát, validator phải nhận ra không có evidence span và chặn write.”

## Pass không chỉ là JSON hợp lệ

Huy kéo một sơ đồ validation sang giữa bàn. Ô đầu ghi `schema=true`. Ô cuối ghi `write=true`. Ở giữa chỉ có một đường thẳng.

“Đây là validator hiện tại,” anh nói. “Nó kiểm tra trường bắt buộc và JSON parse được.”

“Vậy câu sai có thể pass,” Lan nói.

Huy không phản đối. Anh vẽ thêm bốn cổng: provenance/span reachability, semantic consistency, policy, human review. Schema là điều kiện cần để máy đọc được, không phải chứng minh nội dung có nguồn. Provenance phải trả lời fact trỏ được về source span và source hash không. Semantic check phải xem assertion, experiencer, temporality, uncertainty, contradiction và quan hệ thuốc–liều–đơn vị có nhất quán không. Policy phải biết trường này có được phép tiến gần write boundary không. Human review phải là trạng thái thật trong thiết kế, không phải chữ “reviewed” được điền mặc định.

“Nếu unresolved thì sao?” Lan hỏi.

“Hold,” Huy nói. “Có reason code và trạng thái review. Không write.”

Lan lấy thẻ *tiền sử tăng huyết áp* ra khỏi panel facts, đặt vào một vùng màu vàng.

“Câu này không phải âm tính, cũng chưa phải dương tính,” cô nói. “Nó là chưa giải quyết. Và nếu route review không tồn tại, màn hình phải nói rõ điều đó, giống bài học ở buổi trước: một trạng thái không được giả vờ là kết quả.”

Tôi ghi quyết định thiết kế tạm thời: AI Scribe answer phải là một bundle gồm source span/turn, stage versions, reason codes, validation state và write eligibility. Đây là constraint nghiên cứu của ASCLEPIUS, chưa phải policy triển khai được phê duyệt. Nếu không có stage artifact, first divergence là *unlocalizable*; không được chọn ASR, diarization, extraction, generation hay validation làm thủ phạm cho đẹp báo cáo. Một perspective về voice-first healthcare cũng đặt trọng tâm vào end-to-end patient-safety validation thay vì suy ra an toàn từ một component riêng lẻ (Nguồn 213).

“Vậy câu hỏi từ buổi trước đã có câu trả lời chưa?” Minh hỏi.

“Có đường để đi tìm,” tôi nói. “Chưa có nguyên nhân.”

## Bản đồ năm tầng

Trước khi kết thúc, Huy đưa tôi một manifest rỗng. Tôi điền từng dòng, chậm hơn lần trước:

1. **ASR:** token/segment, timestamp, alternatives nếu có, cấu hình và source hash.
2. **Turn attribution:** speaker ID, ranh giới turn, overlap, confidence và role map tách riêng.
3. **Extraction:** concept, assertion, experiencer, temporality, uncertainty, span, source turn và review state.
4. **Generation:** frozen evidence set, input bytes/hash, draft và báo cáo omission/addition/contradiction.
5. **Validation:** schema, reachability, semantic consistency, policy, decision, reason code và write authorization.

Manifest này là định dạng cần giữ cho lần điều tra sau; fixture lab chỉ cho thấy các record mô phỏng có thể mang timestamp, span, hash và thứ tự nhất quán (Nguồn 218; 219). Nó không chứng minh gói của Minh có trace ấy, cũng không biến nguồn giả lập thành audio xác thực.

Linh lập bảng giả thuyết bên cạnh manifest. ASR cần alignment với reference được phép dùng. Turn attribution cần audit overlap và role map. Context assembly cần prompt bytes và chunk manifest. Extraction cần minimal pairs cùng adjudication. Generation cần frozen-fact comparison. Validation cần test hold/review/write. Mỗi dòng ghi **proposed/not run** đối với packet hư cấu.

Minh nhìn sáu dòng. “Có thể nhiều tầng cùng sai.”

“Đúng,” tôi nói. “First detectable divergence là nơi ta quan sát được sự thay đổi đầu tiên trong trace. Nó không nhất thiết là cơ chế duy nhất gây ra câu cuối. Và nếu trace bị mất giữa chừng, kết luận đúng là không định vị được — đó là một phát hiện về hệ thống, không phải một cái tên để đổ lỗi.”

Lan kéo thẻ vàng về phía mình. “Và không được gọi nó là fact chỉ vì câu văn hoàn chỉnh.”

Tôi xóa nút `write=true` khỏi sơ đồ, viết thay bằng `hold — unresolved`. Không có clinical result, không có model hay threshold được chọn, không có queue, rota, SLA hay deployment nào được tạo ra từ cuộc họp. Chỉ có một trace plan, một bảng giả thuyết chưa chạy, và quyền dừng tại write boundary.

## Câu hỏi còn lại trong một từ

Mọi người bắt đầu thu dọn. Minh giữ màn hình facts mở, nhưng concept hypertension không còn ở trạng thái đã xác nhận. Nó nằm cùng span đang thiếu, turn chưa được chứng minh và assertion chưa được gán.

Lan đứng bên cửa, giống buổi sáng cô mang câu hỏi từ phần trước sang.

“Lần tới bắt đầu ở fact object,” cô nói. “Tôi muốn biết hệ thống làm gì với ‘không’, với ‘mẹ’, với ‘đã từng’, với ‘có thể’.”

Tôi ghi bốn từ ấy dưới manifest. Chúng nhỏ hơn các công thức WER và DER, nhưng mỗi từ có thể đổi hướng cả một câu. Tôi chưa biết audio hư cấu đã nói từ nào, ai nói, hay tầng nào đầu tiên làm mất ý nghĩa. Điều tra I001 vẫn là *root cause chưa xác định*. Điều chúng tôi có được hôm nay là một con đường không cho phép câu cuối đi tắt: từ ASR đến lượt nói, từ lượt nói đến fact, từ fact đến generation, rồi qua validation trước khi chạm write boundary.

Lan tắt màn hình câu trả lời. “Bản ghi sau âm thanh,” cô nói, “phải giữ lại cả điều hệ thống chưa biết.”

Tôi đóng manifest, để trạng thái `unresolved` ở dòng cuối, và giao investigation kế tiếp cho negation, experiencer, temporality và uncertainty. Câu trả lời chưa được sửa. Nhưng lần này, nó có một con đường để bị chất vấn.

## Tài liệu tham khảo

- **[204]** https://arxiv.org/abs/2212.04356; PDF https://arxiv.org/pdf/2212.04356; Radford et al., Robust Speech Recognition via Large-Scale Weak Supervision, arXiv:2212.04356 (2022), retrieved 2026-12-13, Abstract, §2.3, §4 (PDF pp. 10–11), Table 2 Verified arXiv HTML/PDF. Abstract describes 680,000 hours of multilingual/multitask supervision and zero-shot benchmark transfer. §4 defines WER as string-edit based and discusses text normalization; Table 2 compares WER across in-distribution and other datasets in its robustness analysis. Limitation: benchmark speech evidence, not clinical or medication safety validation. (nguồn).
- **[205]** https://github.com/usnistgov/SCTK/blob/master/doc/sclite.htm; NIST SCTK sclite documentation, Word Error Scoring section and alignment/error-count examples, retrieved 2026-12-13 Verified open NIST-maintained SCTK documentation. Scoring examples enumerate correct, insertions, deletions and substitutions; Word Error Scoring states the default treats word errors with equal weight. The page supports edit-distance accounting, not a universal clinical tokenization or safety threshold. (nguồn).
- **[206]** https://arxiv.org/abs/2101.09624; PDF https://arxiv.org/pdf/2101.09624; Park et al., A Review of Speaker Diarization: Recent Advances with Deep Learning, arXiv:2101.09624 (2021), retrieved 2026-12-13, Abstract, §1.4.1 (PDF p. 4), §6 Verified arXiv HTML/PDF. Defines diarization as identifying who spoke when; §1.4.1 describes DER as false alarm, missed speech and speaker confusion, and discusses WDER because duration-based DER may not track lexical transcript accuracy. Limitation: review and speech-evaluation metrics, not clinical note validation. (nguồn).
- **[207]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13331764/; Kuhn, From Clinical Encounter to Draft Documentation: A Mechanistic Narrative Review of Ambient Scribe Technology, Cureus (2026), retrieved 2026-12-13, Abstract and Introduction Open full text describes ambient scribe as a multistage transformation from clinical sound to digital data, text and draft documentation, and presents Choose–Capture–Check. Limitation: narrative review and practical framework, not a prospective safety or accuracy trial. (nguồn).
- **[208]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13750627/; Vaid et al., Berta, an Open-Source, Modular AI Scribe for Clinical Documentation: Implementation Report, JMIR (2026), DOI 10.2196/105385, retrieved 2026-12-13, Abstract Open implementation report. Describes configurable ASR/LLM components, 21,548 sessions and more than 2,700 audio hours in a 9-month health-system use period, and reports documentation quality as the lowest-rated survey dimension. Limitation: different system and implementation; no inference for ASCLEPIUS WER, dose accuracy or clinical safety. (nguồn).
- **[209]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13376842/; Ambient AI Scribes and Emergency Department Documentation Burden: Retrospective Cohort Study, JMIR (2026), retrieved 2026-12-13, Abstract Open retrospective single-center cohort of 10,344 encounters and 100 attending physicians reports an association with 72.6 seconds less on-shift documentation time per encounter and 9.1 seconds more after-shift time. Limitation: observational/self-selected use and one ED; efficiency is not factual or safety validation. (nguồn).
- **[210]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13712405/; Beyond Time Saved: A Framework for Comprehensive Evaluation of AI Clinical Documentation, JMIR (2026), retrieved 2026-12-13, Abstract Open viewpoint characterizes gaps in reported ambient-scribe evaluation, including communication quality, narrative fidelity, cognition/education and equity; it notes omissions and complexity-related accuracy concerns in limited error analyses. Limitation: purposive illustrative sample and single-reviewer viewpoint, not a systematic effect estimate. (nguồn).
- **[211]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13740815/; Weng et al., Reducing Annotation Costs Using Knowledge Distillation for Label-Efficient Negation Detection in Radiology Reports, JMIR (2026), retrieved 2026-12-13, Abstract Open multisite study using 6,000 deidentified radiology reports; reports expert annotation agreement and compares human-labeled versus LLM-distilled supervision for negation/speculation detection, including per-condition F1 ranges. Limitation: radiology text and negation task, not audio, medication dose or ambient scribe. (nguồn).
- **[212]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13759830/; Granular by design: a fine-grained NER approach to context-aware medication extraction, Frontiers in AI (2026), DOI 10.3389/frai.2026.1927272, retrieved 2026-12-13, Abstract Open study defines medication context classes Current Medication, Discontinued/No Medication, Adverse Events and Allergies and reports overall and per-class cross-validation F1. Limitation: Hungarian clinical narratives, task-specific schema and no proof of medication-dose safety or ASR robustness. (nguồn).
- **[213]** https://pmc.ncbi.nlm.nih.gov/articles/PMC13817573/; Hussein, Voice-first generative artificial intelligence in healthcare requires end-to-end patient-safety validation, Frontiers in Digital Health (2026), DOI 10.3389/fdgth.2026.1968621, retrieved 2026-12-13, full text Open perspective arguing that voice-first generative healthcare systems require end-to-end patient-safety validation rather than isolated component claims. Used only to frame the investigation and validation boundary; not an evaluation of ASCLEPIUS or a measured clinical outcome. (nguồn).
- **[214]** Invented 20-token pairs with one substitution each: filler/article, negation, and medication dose/unit. (mô phỏng).
- **[215]** Observed local run calculates S=1, N=20, WER=0.05 for each deterministic transcript fixture; inputs simulated, calculations observed. output.json SHA-256 9a8990cc48561c016cc753aa74cb86731fc50e5f1766f2d17716acb9180e6d20. (quan sát cục bộ từ thí nghiệm).
- **[216]** Invented two 2-second-turn diarization cases with identical words: partial confusion (both hypothesis turns speaker_A) and a global speaker-label swap; standard duration-based DER uses optimal one-to-one mapping, with fixed speaker_A=clinician/speaker_B=patient role attribution also reported. (mô phỏng).
- **[217]** Observed run: partial confusion has FA=0, Miss=0, Conf=2, Tref=4, optimal-mapping DER=0.5 and WER=0; global label swap has optimal Conf=0 and DER=0, while fixed role mapping has Conf=4/Tref=4 attribution error=1.0. output.json SHA-256 9a8990cc48561c016cc753aa74cb86731fc50e5f1766f2d17716acb9180e6d20. (quan sát cục bộ từ thí nghiệm).
- **[218]** Invented five-stage ASR -> turn attribution -> extraction -> generation -> validation chain with timestamps, spans, source hash, and record hashes. (mô phỏng).
- **[219]** Observed run verifies five ordered stages, matching source hashes, timestamps/spans, and deterministic record hashes. output.json SHA-256 9a8990cc48561c016cc753aa74cb86731fc50e5f1766f2d17716acb9180e6d20. (quan sát cục bộ từ thí nghiệm).
