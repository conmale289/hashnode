---
title: "Chương 17. Từ sóng đến phổ"
datePublished: 2026-12-15T08:40:05.023Z
cuid: cmxogb1zy000002o29oyq8bkr
slug: ch-ng-17-t-s-ng-n-ph
tags: artificial-intelligence, machine-learning, healthcare

---

![Ba biểu đồ. (a) Tín hiệu tổng hợp 4 giây lấy mẫu 250 Hz. (b) Phổ biên độ một phía trên trục 0 đến 60 Hz với bốn đỉnh tại 0,25 Hz, 1,2 Hz, 2,4 Hz và 50 Hz; độ phân giải 0,25 Hz và tần số Nyquist 125 Hz. (c) Một sóng 10,1 Hz không rơi đúng bin gây rò phổ; cửa sổ Hann giảm rò mạnh so với cửa sổ chữ nhật.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/35f08b90-05a8-4771-8975-67de1f0dc635.png)

*Hình 17. Phổ DFT của tín hiệu tổng hợp trên trục tần số thật (Hz): bốn thành phần tách thành đỉnh riêng; thành phần không rơi đúng bin (1.2 Hz) bị đo thấp hơn biên độ thật (0.92 so với 1.0) và sóng 10.1 Hz rò sang các bin xa, được giảm bởi cửa sổ Hann. Dữ liệu tổng hợp, kiểm DFT bằng scipy.fft.*

## Ba hình, một câu chuyện quá dễ

Minh đặt ba hình cạnh nhau trên màn hình lớn: waveform thô của cửa sổ lab synthetic, magnitude spectrum và spectrogram. Cậu gạch một dải màu sáng: “Đây ạ. Vạch này đều và mạnh, em nghĩ nó là dấu hiệu quan trọng của đoạn tín hiệu xấu.”

Linh hỏi ngược: “Raw bytes nào? Một kênh hay nhiều? $f_s$ bao nhiêu, transform nào, normalization nào, quality flag ở đâu?” Minh gãi đầu: “Còn đó… em xuất từ notebook.”

Lan không đợi hình thứ ba. “Giả sử nó là artifact chứ không phải tín hiệu. Ai là người nhận cảnh báo dựa trên hình này, và họ sẽ làm gì khác đi? Nếu câu trả lời là không ai, thì đây chỉ là một bức đẹp.”

Tôi rút ra bài học phần 16: trước khi hỏi biểu diễn nói gì, hỏi biểu diễn được xây từ thông tin nào. Minh đã nhảy từ raw waveform qua sampling, window và scale thẳng tới một lời giải thích. “Trên bảng trắng,” tôi nói, “cùng nhau, không chọn thủ phạm từ hình đẹp.”

Linh đặt cùng đoạn raw cạnh hai bản vẽ khác: cùng số mẫu, cùng $f_s$, nhưng một bản đổi scale dọc và một bản đổi độ dài cửa sổ phổ. Đường nét khác hẳn. “Cùng raw, khác renderer,” cô nói. “Ảnh là một view, raw là tài liệu.” Minh chụp lại màn hình rồi ghi vào manifest một dòng mới: hash của raw segment trước khi vẽ.

## Tám nghi phạm trên bảng trắng

Linh viết tám giả thuyết, mỗi cột một dự đoán có thể thất bại:

- **H1 — Baseline drift:** năng lượng tần số rất thấp thay đổi theo detrending; drift là chuyển động chậm của nền, không phải nội dung nhịp.
- **H2 — Nhiễu tuần hoàn:** peak hẹp, ổn định qua nhiều cửa sổ; có thể là nhiễu nguồn điện hoặc máy khác trong phòng, nhưng metadata thiếu thì chưa được gán nguồn vật lý.
- **H3 — Motion/contact artifact:** burst hoặc step làm phổ rộng, không ổn định giữa các cửa sổ.
- **H4 — Clipping, saturation hoặc mất kênh:** sample chạm biên, run length dài, lead phẳng; discontinuity trong miền thời gian để lại dấu vết trong miền tần số.
- **H5 — Aliasing/resampling:** thành phần nhanh gập thành chậm khi hạ rate không có anti-alias; phần 16 đã đo hiện tượng này trên fixture riêng.
- **H6 — Filter/window artifact:** ringing, phase shift, padding, biên cửa sổ tạo gai hoặc dịch vị trí peak.
- **H7 — Spectral leakage:** peak bè ra hoặc đổi theo độ dài đoạn và loại cửa sổ, dù raw không đổi.
- **H8 — Visualization/normalization:** cùng raw, khác scale hoặc colormap; nếu chỉ ảnh đổi thì hypothesis thuộc về renderer, không phải tín hiệu.

“Peak của em đều đặn,” Minh nói, “nên chắc không phải nhiễu lung tung.”

“Đều là một clue, chưa phải attribution,” tôi nói. “Câu trả lời đúng cho H2 lúc này là: có một peak hẹp ổn định, nguồn chưa biết. Pattern không tự cho phép gọi tên nó.”

Lan thêm vào cuối bảng một cột: với mỗi giả thuyết, nếu kết luận sai, ai sẽ nhận hậu quả và hậu quả đó là gì. “Hai kết luận sai về artifact của cùng một vạch phổ,” cô nói, “có thể dẫn tới hai chỉ định bảo trì khác nhau hoặc hai tin nhắn giả cho điều dưỡng. Cột này đi cùng bảng.”

## Chuyên khảo: DFT — lưới tần số của một đoạn mẫu

Giả thuyết H7 cần ngôn ngữ chính xác của miền tần số. Cho một đoạn hữu hạn gồm $N$ mẫu $x[0],x[1],\dots,x[N-1]$, lấy mẫu đều với tần số $f_s$. Biến đổi Fourier rời rạc định nghĩa:

$$X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N},\quad k=0,1,\dots,N-1.$$

Mỗi $k$ tương ứng một tần số của lưới, $f_k=kf_s/N$, nên khoảng cách giữa hai bin liền kề là $\Delta f=f_s/N$. Điều bắt buộc là phải khai $N$, $n$, $k$, $f_s$ và cách chuẩn hóa trước khi diễn giải peak. FFT chỉ là thuật toán tính nhanh DFT; scipy.fft.fft tính DFT một chiều bằng FFT, với tham số n cho phép cắt hoặc zero-padding (Nguồn 161).

Ví dụ tay: $N=4$, $x=[1,1,0,0]$.

| $k$ | $X[k]$ | $|X[k]|$ |
|---|---|---|
| 0 | $2$ | $2$ |
| 1 | $1-j$ | $\sqrt{2}\approx 1{,}4142$ |
| 2 | $0$ | $0$ |
| 3 | $1+j$ | $\sqrt{2}\approx 1{,}4142$ |

Cách tính $X[1]$: $1+(1)(-j)+0+0=1-j$, vì $e^{-j2\pi/4}=-j$. Biên độ $|1-j|=\sqrt{2}\approx1{,}4142$. Tôi đã kiểm cả bốn giá trị bằng python3 trước khi đưa vào chương; X[2] trên máy là $-1{,}22\cdot10^{-16}$ do sai số dấu phẩy động, còn về lý thuyết là 0 (Nguồn 161).

Trong lab, bản ghi synthetic dài 1000 mẫu tại $f_s=250$ Hz, nên $\Delta f=250/1000=0{,}25$ Hz. DFT full-record tự cài đặt cho thành phần nền được sinh ở 0,3 Hz peak tại bin 1, tức 0,25 Hz gần nhất; thành phần 50 Hz nằm đúng bin 200. Hai biên độ observed là 0,06839694284682063 và 0,024668541578889158 (Nguồn 174; 175). Zero-padding làm lưới $f_k$ dày hơn nhưng không tạo thông tin quan sát mới (Nguồn 161).

Minh kéo con trỏ từ bin 1 sang bin 200 rồi nhìn lại bảng tám giả thuyết. “Em đã ghi hai peak này vào cột bằng chứng,” cậu nói.

“Ghi là quan sát của fixture,” Linh sửa, tay giữ chuột trên ô `source_status`. Cô thêm `simulated_input` và hash của đoạn raw vào manifest. “Nếu ngày mai đổi đoạn đầu vào mà bảng vẫn chỉ còn hai con số, chúng ta sẽ không biết mình đang so sánh cái gì.”

Tôi gạch một mũi tên từ bảng DFT về H2 và H8, không gạch về “nguồn điện”. Lan khoanh ô recipient: trước khi một peak đi vào packet, phải có người nhận và một hành động được phép. Cuộc điều tra quay lại đúng câu hỏi ban đầu: hình này giúp ta loại giả thuyết nào, với điều kiện nào?

## Chuyên khảo: STFT và cái giá của việc hỏi hai câu cùng lúc

Minh đã cắt waveform thành các đoạn rồi xếp spectrum của từng đoạn thành spectrogram. Short-time Fourier transform với cửa sổ $w[n]$ dịch bởi hop $H$ là:

$$X[m,k]=\sum_n x[n]w[n-mH]e^{-j2\pi kn/N}.$$

Mỗi chỉ số $m$ là tâm của một đoạn được nhân với $w$ rồi lấy DFT; xếp các $X[m,\cdot]$ tạo ma trận thời gian–tần số. SciPy phơi bày window, nperseg, noverlap, nfft, boundary và padding; STFT lượng hóa nội dung tần số và pha thay đổi theo thời gian của tín hiệu không dừng (Nguồn 162). spectrogram làm việc tương tự nhưng tài liệu hiện đánh dấu API là legacy và khuyến nghị ShortTimeFFT cho code mới (Nguồn 162; 163).

Cấu hình lab: $f_s=250$ Hz, $N=256$ mẫu, hop 64 mẫu. Vì vậy $\Delta f=250/256=0{,}9765625$ Hz, cửa sổ dài $256/250=1{,}024$ giây và hop dài $64/250=0{,}256$ giây. Trên 1000 mẫu, số frame là $1+\lfloor(1000-256)/64\rfloor=12$ (Nguồn 174; 177).

Đây là trade-off trung tâm: cửa sổ dài cho $\Delta f$ nhỏ, nhìn rõ hai tần số gần nhau, nhưng trộn mọi thứ xảy ra trong 1,024 giây; cửa sổ ngắn định vị thời gian tốt hơn nhưng $\Delta f$ lớn. Tích độ phân giải xấp xỉ $\Delta t\cdot\Delta f\approx1$; ở đây $1{,}024\times0{,}9765625=1{,}0$. Cửa sổ chỉ đặt ta ở đâu trên trade-off, không xóa được giới hạn (Nguồn 162; 163; 174; 177).

Fixture có burst 35 Hz từ giây 2,20 đến 2,52, đúng 80 mẫu. STFT đặt đỉnh vùng 35 Hz tại frame tâm 2,304 giây, bin gần nhất 35,15625 Hz (Nguồn 174; 177). Ba frame quanh burst có năng lượng lần lượt 0,010159704452303952 tại 2,048 s, 0,026632150410285393 tại 2,304 s và 0,017623048160707658 tại 2,56 s (Nguồn 174; 177). Burst dài 0,32 giây nhưng cửa sổ 1,024 giây khiến năng lượng đổ vào ba frame chạm đoạn đó. Đó là độ phân giải của cấu hình, không phải burst “dài ra”.

Lan hỏi: “Vùng màu đỏ này trùm lên một khoảng thiếu mẫu thì sao?” Linh trả lời bằng policy: time-frequency view chỉ được xem sau khi kiểm integrity và sampling; coverage và mask phải đi cùng hình, vì màu không phải độ tin cậy. Spectrogram trên dữ liệu đã điền đang vẽ cả quyết định điền.

Minh dừng phát lại ở frame 2,304 giây và mở mask cạnh spectrogram. Ô màu đỏ vẫn sáng, nhưng một dải trắng trong mask làm cậu bỏ tay khỏi nút “đưa vào model”. “Vậy frame này không bị xóa,” cậu nói, “nhưng cũng không được tự coi là đủ dữ liệu.” Lan gật đầu và đổi nhãn của nó sang `review`, còn Linh ghi coverage và tuổi của quan sát cuối vào packet thử nghiệm. Tôi quay lại bảng điều tra, thêm “missingness/coverage” vào phép kiểm của H3 và H8. Màu sắc vừa mất quyền làm bằng chứng độc lập.

## Chuyên khảo: cửa sổ và spectral leakage

Đoạn hữu hạn hiếm khi chứa số chu kỳ nguyên. Rectangular window tạo discontinuity ở hai đầu, khiến năng lượng lan sang bin lân cận: spectral leakage. Window như Hann làm mềm biên; scipy.signal.get_window tạo window chuẩn, với fftbins=True cho window periodic trong quy trình FFT (Nguồn 164).

Linh dùng fixture tone thuần 50,3 Hz, cố ý lệch bin, trên đoạn 256 mẫu. Lưới là 0,9765625 Hz; đỉnh gần nhất ở bin 52, tức 50,78125 Hz (Nguồn 174; 176).

| Đo lường | Rectangular | Hann |
|---|---:|---:|
| Tổng biên sidelobe ngoài 3 bin | 1,269422098046436 | 0,12739550332073102 |
| Tỷ lệ sidelobe/main | 1,709621759362991 | 0,13578526600665494 |
| Biên độ main lobe, 3 bin | 0,7425163438019329 | 0,9382130113770022 |
| Số bin trên nửa đỉnh | 4 | 4 |

Hann giảm tỷ lệ sidelobe/main khoảng 12,6 lần. Theo proxy số bin trên nửa đỉnh, main lobe của hai cửa sổ bằng nhau trong fixture này (4 và 4); tổng biên ba bin cao hơn ở Hann không phải là thước đo độ rộng. Đây là trade-off của fixture hữu hạn, không phải khuyến nghị lọc ECG thực. Tôi đã tính lại tỷ số bằng python3 trước khi ghi con số 12,6 (Nguồn 174; 176).

“Nếu đổi window hoặc N mà peak biến mất, đó là dấu hiệu cần điều tra — không phải bằng chứng artifact hay bệnh,” Minh nói.

“Đúng,” Linh đáp. “Window chỉ đổi cách ta cắt đoạn. Nó không phân biệt ECG với motion hay EMG.”

Linh lưu hai cấu hình cạnh nhau thay vì ghi đè file cũ: `tone50_3_rectangular` và `tone50_3_hann`. Minh định đóng bảng sau khi thấy tỷ lệ sidelobe giảm, nhưng Lan giữ lại tên fixture, độ dài đoạn và trạng thái “chưa gán nguyên nhân”. “Nếu peak biến mất sau một lựa chọn hiển thị,” cô nói, “người nhận phải thấy cả hai đường, không chỉ đường đẹp hơn.” Tôi chuyển H7 từ “đã giải thích” về “cần phép kiểm đổi N/window” trong bảng trắng.

## Chuyên khảo: filter design — mục đích, pha và cái giá

Minh đưa thêm bản đã lọc, mượt hơn raw. Một bộ lọc phải được mô tả bằng passband, stopband, transition band, attenuation, phase, delay và edge policy. Ba semantics của thư viện khác nhau:

- scipy.signal.butter thiết kế Butterworth theo bậc và Wn; Wn là điểm giảm 3 dB, và với bandpass/bandstop dạng SOS, ma trận cuối có bậc 2N (Nguồn 165).
- scipy.signal.firwin thiết kế FIR bằng window method và có linear phase; số tap chẵn/lẻ cho Type II/Type I, với ràng buộc tại Nyquist (Nguồn 166).
- scipy.signal.iirnotch tạo notch IIR bậc hai với tần số trung tâm w0 và Q, trong đó $Q=w0/bw$; nếu cung cấp fs, w0 dùng cùng đơn vị (Nguồn 167).

Linear phase của FIR là độ trễ. Với 65 tap, delay là $(65-1)/2=32$ mẫu; ở $f_s=250$ Hz là $32/250=0{,}128$ giây (Nguồn 166). IIR nhân quả có phase méo và transient. Notch tần số danh định của nguồn điện chỉ là ứng viên kiểm tra, không phải giấy phép xóa phổ trước khi biết sampling rate, clock, harmonic và phase; bối cảnh nhiễu điện trong MRI không đại diện cho mọi ca ECG (Nguồn 167; 170).

Anti-alias filter phải đứng trước downsample; filter không sửa được aliasing đã xảy ra. Bộ lọc hai chiều có thể phù hợp cho mô tả offline, nhưng dùng nó trong đường online mà không chứng minh availability tại cutoff là temporal leakage. Baseline wander, motion artifact và nhiễu điện có cơ chế khác nhau; việc làm sạch còn có thể đổi downstream analysis. Vì intended use và lead chưa khóa, nhóm không chọn filter “đúng” cho ECG — chỉ ghi các đối chứng impulse, step, tone, phase, delay và edge policy (Nguồn 169; 171; 172; 173).

Minh đặt raw và bản mượt cạnh nhau, lần này không dùng chữ “sạch” trong tên file. Linh mở một thư mục controls và tạo bốn ô trống cho impulse, step, tone và edge; cô ghi rõ mỗi ô cần phase, delay và policy ở biên. Lan hỏi đường đi của bản lọc nếu người nhận là người trực ca. Khi chưa biết available time, cô đóng nhánh online và để lại nhánh retrospective với nhãn `hold`.

“Đây là lúc bảng giả thuyết có ích,” tôi nói, nối bản mượt với H6 rồi nối sang H5. “Ta chưa biết artifact nào thắng. Ta chỉ biết phép kiểm tiếp theo và điều kiện để không cho view đã lọc đi xa hơn.” Minh quay lại manifest, thêm coefficients và trạng thái edge policy; cuộc điều tra tiếp tục từ một quyết định có thể kiểm lại, không từ vẻ mượt của đường cong.

## Mỗi artifact có một phép kiểm

| Giả thuyết | Phép kiểm trên fixture |
|---|---|
| H1 drift | Drift biết trước cộng vào, giữ raw song song |
| H2 periodic | Tone biết tần số, nhiều cửa sổ/kênh |
| H3 motion | Burst chèn vào đoạn biết trước |
| H4 clipping | Raw bytes, histogram, unique values |
| H5 aliasing | Raw / anti-aliased / naive resample |
| H6 filter/window | Impulse/step, prefix-invariance |
| H7 leakage | Đổi N và window trên tone biết tần số |
| H8 visualization | Hash raw, renderer cố định |

Minh đi từng dòng rồi dừng: “Không giả thuyết nào được giải bằng nhìn hình kỹ hơn. Mỗi dòng cần một fixture.”

Linh mở script local deterministic: seed 17017, bản ghi 4 giây, 1000 mẫu ở 250 Hz, các thành phần 1 Hz, 0,3 Hz, 50 Hz, burst 35 Hz từ 2,20 đến 2,52 giây và 83 Hz; tất cả là input simulated do script sinh (Nguồn 174; 175). Chạy từ repository root exit 0, stderr rỗng; các số trong bảng là phép tính observed của run, còn waveform là simulated (Nguồn 174; 175; 177; 176).

Cô chạy heuristic đơn giản trên synthetic signal cùng ba control: flatline toàn 0, saturation toàn 1,2 và sin 100 Hz. Hai control đầu kích hoạt nhánh flatline, saturation control còn kích hoạt nhánh saturation; sin 100 Hz có tỷ lệ năng lượng sai phân bậc nhất 0,9043357514360675, còn synthetic signal là 0,03662717826425024 (Nguồn 174; 177). “Đây là kiểm hành vi implementation,” cô nhấn, “không phải ngưỡng quality đã xác thực cho ECG.”

Minh ghi manifest gồm raw hash, $f_s$, đơn vị, transform config, seed và trạng thái từng giả thuyết. “Phổ là cách đặt câu hỏi có cấu trúc,” cậu nói. “Câu trả lời vẫn phụ thuộc vào ai giữ raw và ai giữ quyền kết luận.”

## Signal-quality gate trước inference

Lan kéo một đường đỏ ngang bảng trắng, trước ô “model”. Đây là policy proposed của ASCLEPIUS, không phải clinical guideline. Nghiên cứu signal-quality trên ECG có annotation ủng hộ việc coi quality là một bài toán đánh giá tường minh, nhưng ngưỡng và phương pháp của họ không tự chuyển sang setup của chúng tôi (Nguồn 168).

Gate gồm:

1. **Acquisition contract:** record/channel/lead, units, gain/baseline nếu có, $f_s$, tính đều của lưới, time base và config hash.
2. **Integrity:** missing/duplicate/reorder, gap, non-finite, clipping/saturation, flatline/run length, dải biên độ và đủ kênh. Ngưỡng chưa đăng ký là chưa xác định, không tự pass.
3. **Temporal validity:** event/device/ingest/available time, cutoff, lookahead, edge policy và prefix-invariance. Không chứng minh availability thì hold.
4. **Spectral diagnostics:** chỉ sau sampling contract; lưu raw spectrum, transform config, window/overlap, đơn vị tần số, normalization và boundary handling. Peak là clue, không phải nhãn.
5. **Decision output:** pass, review, hold hoặc not_comparable, cùng reason codes, coverage, artifact pointers và recipient.

Lan viết đậm: quality thấp không phải negative label và không phải probability thấp. Một đoạn flatline có thể là flatline, lead đứt hoặc thiết bị rời; trong cả ba trường hợp, suy luận về nhịp là không hợp lệ thay vì “xấu hơn”. Không có một cutoff duy nhất giải quyết mọi cơ chế artifact (Nguồn 169; 171; 172; 173).

Minh viết replay để kiểm prefix hash: chạy gate trên prefix ở cutoff, rồi prefix cộng suffix; mọi flag trong phần prefix phải bất biến. Đây là phép kiểm mở rộng từ bài học filter phần 16 (Nguồn 158; 160). Linh thêm quality_reason, coverage, mask và age của quan sát cuối. “Ngưỡng chưa đăng ký thì ghi chưa xác định,” cô nói. “Unknown là trạng thái trung thực.”

Tôi quay lại ba heuristic mà Linh vừa chạy, vì chúng dễ bị hiểu nhầm nhất. “Flatline” trong fixture chỉ là một điều kiện trên dãy số: biên độ peak-to-peak bằng 0 trong đoạn được kiểm. “Saturation” chỉ là điều kiện sample chạm đúng biên đã khai báo. “High-frequency” ở đây không phải tên của một bệnh cảnh; nó là tỷ lệ được implementation tính từ năng lượng sai phân bậc nhất. Mỗi điều kiện có thể tạo một cờ, nhưng cờ không tự nói vì sao nó xảy ra.

Nếu một đoạn gồm toàn các số 0, sai phân giữa hai mẫu liên tiếp cũng toàn 0. Đó có thể là control flatline của chúng tôi; nhưng trong một acquisition contract khác, nó cũng có thể là lead bị rút, giá trị bị mã hóa sai, hoặc một đoạn chưa đến. Nếu một đoạn toàn giá trị 1,2 đúng bằng mức saturation đã định nghĩa, cờ saturation bật lên; nó không chứng minh bộ chuyển đổi đã hỏng, càng không chứng minh một tín hiệu sinh lý nào. Với một sin 100 Hz ở $f_s=250$ Hz, mẫu dao động nhanh làm sai phân lớn hơn synthetic signal nền; đó là lý do control high-frequency bật, không phải lý do để gọi mọi năng lượng cao là noise.

Minh ngồi xuống cạnh tôi. “Vậy ba heuristic đều là detector của pattern trong số liệu, không phải detector của nguyên nhân.”

“Đúng. Và detector của pattern còn phải nói đoạn nào đã được nhìn, đơn vị gì, ngưỡng nào, ngưỡng được đăng ký bởi ai, và kết quả được phép dùng vào quyết định nào.”

Lan bổ sung: “Nếu các câu ấy chưa có, cờ chỉ được dùng để review. Đừng biến review flag thành một số điểm rồi đưa số đó vào model như thể nó là xác suất.”

Chúng tôi vẽ bốn trạng thái thay cho một scalar quality score:

| Trạng thái | Ý nghĩa vận hành đề xuất |
|---|---|
| pass | Contract và integrity đủ cho mục đích đã ghi; vẫn giữ raw và diagnostics |
| review | Có cờ cần người xem; chưa tự động suy luận |
| hold | Thiếu metadata, vi phạm temporal availability hoặc chưa chứng minh input hợp lệ |
| not_comparable | Hai đoạn không cùng contract nên không được so sánh |

Đây là thiết kế của ASCLEPIUS, không phải chuẩn chất lượng lâm sàng. Một đoạn có cùng quality flag “review” có thể cần hai hành động khác nhau tùy recipient: Linh có thể dùng nó để debug fixture, còn Lan có thể không cho nó đi vào workflow hỗ trợ. Vì thế packet phải mang reason codes và intended use chứ không chỉ mang màu xanh, vàng, đỏ.

Linh mở lại cửa sổ spectrogram. “Còn coverage,” cô nói. “Nếu frame có 256 vị trí nhưng 40 vị trí là missing, màu của frame không được so ngang với frame đủ mẫu.”

Tôi thêm $c_m$, tỷ lệ số mẫu hữu dụng trong frame, vào sơ đồ — không gán cho nó một ngưỡng vì ngưỡng chưa nằm trong contract. Cạnh nó là mask của từng mẫu, độ dài gap, age của giá trị gần nhất và provenance của mọi phép điền. Một frame có nhiều màu không đồng nghĩa có nhiều evidence; nó có thể chỉ có nhiều phép nội suy.

Điều này cũng giải thích vì sao quality gate phải đứng trước feature extraction. Nếu chúng tôi tính một peak trên waveform đã lọc rồi chỉ lưu peak, về sau không còn cách phân biệt peak đó đến từ raw, filter transient, window, zero-padding hay giá trị được điền. Nếu lưu raw hash, filter coefficients, window, boundary, mask và run metadata, người review có thể tái tạo đường đi. Traceability không làm tín hiệu tốt hơn, nhưng ngăn một view được nhầm thành nguồn.

Tôi viết lại pipeline thành một dòng có mũi tên và điểm dừng:

raw/provenance → acquisition contract → integrity → temporal validity → quality diagnostics → decision → feature/inference.

Mũi tên cuối cùng chỉ được mở khi decision là pass cho đúng intended use. review đi tới người xem, hold đi tới chủ sở hữu dữ liệu hoặc contract, not_comparable đi tới báo cáo giới hạn. Không nhánh nào biến hold thành negative label. Nếu một nghiên cứu sau này muốn học từ các đoạn quality thấp, nó phải định nghĩa target riêng cho quality và chuẩn tham chiếu riêng; không được tái sử dụng cờ hold như nhãn bệnh.

Minh hỏi về dữ liệu công khai. Linh trả lời rằng “public” không đồng nghĩa “đã sẵn sàng”: vẫn phải giữ record header, license, channel, units, gain/baseline, sample index, annotation time base và mọi resampling. Tên dataset trong notebook không đủ chứng minh bytes đã dùng là bytes nào. E225 chỉ mô tả một extension proposed, chưa chạy trên ECG artifact có provenance; nó không thể lấp các trường còn trống (Nguồn 178).

Lan khoanh hai từ “intended use”. “Một bộ lọc có thể chấp nhận cho biểu đồ retrospective nhưng không chấp nhận cho cảnh báo online. Cùng raw, cùng coefficients, khác quyền sử dụng vì khác available time.”

Tôi nhớ lại con số 0,128 giây của FIR 65 tap. Nếu người nhận cần hành động trong một lead time ngắn, delay đó phải được trừ khỏi ngân sách thời gian; nếu không biết delay, không thể gọi timestamp output là timestamp cảnh báo. Tương tự, một STFT frame dài 1,024 giây không thể trả lời câu hỏi xảy ra chính xác ở mẫu nào; nó chỉ trả lời câu hỏi về năng lượng trong một cửa sổ có tâm. Mọi feature đều có semantics thời gian trước khi có semantics mô hình.

Minh xóa chữ “nhịp xấu” khỏi tên file ảnh. Cậu đổi thành fixture_35hz_window256_hann_quality-review, rồi ghi thêm input: simulated. “Tên file cũng là provenance,” cậu nói.

“Ít nhất nó không còn giả vờ biết nhiều hơn dữ liệu,” tôi đáp.

## Review packet và giới hạn bằng chứng

Packet phần 17 gồm nguồn và giấy phép dữ liệu dự kiến; lead/channel; units; $f_s$; time base; raw hash; transform config; window/overlap; quality reason; coverage; prefix status và artifact pointers. Tôi phân loại: sourced method — DFT, STFT, window, filter và quality assessment (Nguồn 161; 162; 163; 164; 165; 166; 167; 168); observed local run — các số fixture (Nguồn 174; 175; 177; 176); simulated input — waveform; inference bounded — trade-off fixture; fictional clue — ba hình buổi sáng. Mỗi loại có quyền đòi khác nhau.

Lan đọc và đặt điều kiện handoff: “Chưa có reference standard thì không gọi tên morphology. Chưa khóa recipient và intended use thì chưa gọi đây là cảnh báo.”

Những gì hôm nay không quyết định: không chọn model ECG, không tuyên bố thủ phạm cho bất kỳ vạch phổ nào, không mở clinical use, không lấy ngưỡng quality từ nghiên cứu áp thẳng vào pipeline. Một mở rộng áp bộ DFT/STFT và quality checks cho ECG artifact có provenance dưới acquisition contract đã khóa được ghi là proposed, chưa chạy (Nguồn 178).

## Cửa sang dự báo

Trước khi tan, Minh hỏi: “Nếu đoạn qua gate rồi, cho spectrogram vào model được chưa?”

Tôi viết: index time → observation window → target/reference → horizon → lead time → label maturity → temporal split.

“Câu nào chưa trả lời, đoạn qua gate vẫn chỉ là một đoạn sạch, chưa phải một prediction. Chưa định nghĩa target thì spectrogram mới chỉ là representation đẹp.”

Linh nhắc rằng 0,3 Hz, 50 Hz, 35 Hz và 83 Hz là nhãn của các thành phần được script sinh ra, không phải chẩn đoán sinh lý hay thiết bị (Nguồn 174; 175). Lan hỏi: “Nếu hệ thống báo trước, nó phải báo trước bao lâu trước thời điểm xấu đi để ai đó kịp làm gì? Cảnh báo đến sau sự kiện không phải cảnh báo sớm, dù score đẹp đến đâu.”

Sơn kéo decision packet về máy mình: raw hash, acquisition contract, các view time–frequency kèm cấu hình, quality flags và reason codes, coverage/mask, trạng thái replay prefix cùng các artifact pointers. Anh lưu nó dưới tên `signal_quality_handoff`, rồi gửi bản đọc được cho Linh, Minh và Lan. “Packet này chỉ mở cửa cho câu hỏi tiếp theo,” anh nói. “Nó báo cáo signal-quality trước bất kỳ suy luận nào; phần 18 sẽ phải khóa observation window, target và lead time trước khi nói đến dự báo.”

## Phòng thí nghiệm nhỏ: đọc phổ trên trục tần số thật

`labs/l07_signal` tạo một tín hiệu tổng hợp dài 4 giây, lấy mẫu 250 Hz (1.000 mẫu), gồm bốn thành phần: trôi nền 0,25 Hz, thành phần giống nhịp tim 1,2 Hz, hài bậc hai 2,4 Hz và nhiễu điện lưới 50 Hz. Độ phân giải tần số là 1/T = 0,25 Hz và tần số Nyquist là 125 Hz. `numpy.fft.rfft` khớp `scipy.fft.rfft` (so hai thư viện với nhau, không phải một DFT tự viết) và định lý Parseval nghiệm đúng đến sai số tương đối 10⁻¹⁶.

Thành phần 1,2 Hz không rơi đúng vào một bin (nằm giữa 1,00 và 1,25 Hz), nên với cửa sổ chữ nhật biên độ đo được là 0,92 thay vì 1,00. Với một sóng 10,1 Hz, cửa sổ chữ nhật làm năng lượng rò sang các tần số xa (biên độ lớn nhất ngoài 3 Hz là 0,027) còn cửa sổ Hann giảm xuống 0,00016. Một sóng 60 Hz lấy mẫu ở 100 Hz hiện ra như 40 Hz: đó là aliasing. Dữ liệu tổng hợp; không có kết luận về tín hiệu sinh lý thật.

## Tài liệu tham khảo

- **[158]** At cutoff index 10, changing future index 11 leaves causal moving-average and causal IIR deltas at 0.0, while centered moving-average delta is 0.3333333333333333 and bidirectional-IIR delta is 0.16650390625. (quan sát cục bộ từ thí nghiệm).
- **[160]** Bounded interpretation: the defined causal implementations preserve cutoff-time availability, while centered/bidirectional filtering and bracketed linear interpolation can depend on post-cutoff samples. The result is a temporal-integrity lesson for this fixture, not clinical or model evidence. (suy luận).
- **[161]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.fft.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, API signature and Notes/Examples Official SciPy documentation for scipy.fft.fft: computes the one-dimensional n-point discrete Fourier transform with the efficient FFT algorithm; n controls cropping or zero-padding and axis selects the transformed dimension. Limitation: API semantics do not choose ECG sampling, window, normalization, or clinical interpretation. (nguồn).
- **[162]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.stft.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, function description, parameters, Notes and COLA/NOLA sections Official SciPy stft documentation: the short-time Fourier transform quantifies changing frequency and phase content of a nonstationary signal; parameters expose window, segment length, overlap, FFT length, boundary extension and padding. The page marks stft as legacy and recommends ShortTimeFFT for new code. Limitation: it does not establish an ECG diagnostic window or quality threshold. (nguồn).
- **[163]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.spectrogram.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, description, parameters and Notes Official SciPy spectrogram documentation: consecutive Fourier transforms visualize how a nonstationary signal's frequency content changes over time; window, nperseg, noverlap, nfft, detrend and scaling alter the result. The function is marked legacy and ShortTimeFFT is recommended for newer implementations. Limitation: a spectrogram is a representation, not evidence that a band is physiology rather than artifact. (nguồn).
- **[164]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.get_window.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, function description, parameters and Notes Official SciPy get_window documentation: creates standard windows, including parameterized windows; fftbins=True creates a periodic window suitable for multiplication in FFT workflows, while fftbins=False creates a symmetric window. Limitation: choosing a window requires an explicit resolution/leakage trade-off and does not by itself validate a signal-quality decision. (nguồn).
- **[165]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.butter.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, function description, Parameters Wn/btype/fs, Notes and Examples Official SciPy butter documentation: designs an Nth-order digital or analog Butterworth filter; low/high-pass Wn is scalar and bandpass/bandstop Wn is a two-element sequence; Wn is the -3 dB critical frequency for a Butterworth response. For bandpass/bandstop SOS output, the final SOS matrix has order 2N. Limitation: design parameters and numerical representation do not establish phase, latency, artifact safety, or clinical suitability. (nguồn).
- **[166]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.firwin.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, function description, Parameters, Notes and Examples Official SciPy firwin documentation: designs FIR coefficients with the window method; the filter has linear phase, with Type I for odd numtaps and Type II for even numtaps; a Type II filter has zero response at Nyquist and imposes a restriction when the passband reaches Nyquist. Limitation: linear phase means delay, and the page does not determine acceptable ECG morphology distortion or online edge policy. (nguồn).
- **[167]** https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.iirnotch.html, SciPy v1.18.0 Manual, retrieved 2026-12-13, function description, Parameters w0/Q/fs and Notes Official SciPy iirnotch documentation: designs a second-order digital IIR notch filter; it rejects a narrow band while leaving the rest little changed, with Q defined as center frequency divided by -3 dB bandwidth. If fs is supplied, w0 uses the same units as fs. Limitation: a notch at nominal mains frequency cannot be assumed to remove all electrical interference or preserve every clinically relevant component. (nguồn).
- **[168]** https://pmc.ncbi.nlm.nih.gov/articles/PMC5083778/, Zhang et al., 'Using Lempel-Ziv Complexity to Assess ECG Signal Quality' (J Med Biol Eng, 2016), retrieved 2026-12-13, Introduction, Methods and Results/Discussion sections Open-access ECG signal-quality study proposing Lempel-Ziv complexity as a signal-quality measure and evaluating it against annotated ECG quality. It supports treating quality as an explicit assessment problem rather than silently filtering every segment. Limitation: the studied database, annotation protocol and feature threshold do not transfer automatically to ASCLEPIUS, its lead setup, or clinical decisions. (nguồn).
- **[169]** https://pmc.ncbi.nlm.nih.gov/articles/PMC5361052/, Lenis et al., 'Comparison of Baseline Wander Removal Techniques considering the Preservation of ST Changes in the Ischemic ECG: A Simulation Study' (Comput Math Methods Med, 2017), retrieved 2026-12-13, Abstract, Methods and Results sections Open-access simulation study comparing baseline-wander removal techniques while examining preservation of ST changes in ischemic ECG simulations. It supports baseline correction as a morphology-preservation trade-off, not a neutral cleanup step. Limitation: simulated signals and the study's methods/metrics do not prove performance on real patients, devices, rhythms, or ASCLEPIUS workflow. (nguồn).
- **[170]** https://pmc.ncbi.nlm.nih.gov/articles/PMC5166575/, Dzwonczyk et al., 'Electrical Noise in the Intraoperative Magnetic Resonance Imaging Setting' (Anesth Analg, 2009; author manuscript in PMC), retrieved 2026-12-13, Introduction, Results and Discussion Open-access study of electrical noise in an intraoperative MRI environment, including interference mechanisms and observations relevant to power-line and medical-environment noise. It supports inspecting acquisition context before attributing narrow spectral peaks to physiology. Limitation: the MRI operating environment and instrumentation differ from ambulatory ECG; it does not prescribe a universal 50/60 Hz filter. (nguồn).
- **[171]** https://pmc.ncbi.nlm.nih.gov/articles/PMC7071113/, Xiong et al., 'A Wavelet Adaptive Cancellation Algorithm Based on Multi-Inertial Sensors for the Reduction of Motion Artifacts in Ambulatory ECGs' (Sensors, 2020), retrieved 2026-12-13, Abstract, Introduction, Methods and Discussion Open-access ambulatory-ECG study addressing motion artifacts with inertial-sensor-assisted adaptive cancellation and wavelets. It supports separating motion/artifact detection from a generic frequency filter and recording auxiliary-sensor/provenance context. Limitation: the algorithm, sensors, data and evaluation are study-specific; artifact suppression is not evidence of rhythm detection or clinical safety. (nguồn).
- **[172]** https://pmc.ncbi.nlm.nih.gov/articles/PMC8412097/, Kahl and Hofmann, 'Removal of ECG Artifacts Affects Respiratory Muscle Fatigue Detection - A Simulation Study' (Sensors, 2021), retrieved 2026-12-13, Abstract, Methods, Results and Discussion Open-access simulation study showing that removing ECG artifacts can affect a downstream physiological signal analysis. It supports the warning that denoising changes the signal and can alter later measurements. Limitation: simulated artifact and respiratory-muscle-fatigue task; it does not establish an ECG filter or ASCLEPIUS clinical endpoint. (nguồn).
- **[173]** https://pmc.ncbi.nlm.nih.gov/articles/PMC8708403/, Li and Boulanger, 'An Automatic Method to Reduce Baseline Wander and Motion Artifacts on Ambulatory Electrocardiogram Signals' (Sensors, 2021), retrieved 2026-12-13, Abstract, Introduction, Methods and Results Open-access ambulatory-ECG paper addressing baseline wander and motion artifacts together. It supports distinguishing low-frequency baseline movement from motion contamination and evaluating on ambulatory recordings rather than assuming a single cutoff solves both. Limitation: the proposed method and evaluation are not a general clinical quality gate or evidence for ASCLEPIUS deployment. (nguồn).
- **[174]** Observed stdout artifact from a deterministic repository-local CPython standard-library run of ecg_spectral_lab.py. The script constructs a synthetic ECG-like waveform and serializes direct DFT component peaks, rectangular-versus-Hann leakage metrics, STFT burst localization, and quality-heuristic results. Only the implementation's calculations and serialized bytes are observed; the waveform inputs are simulated. (quan sát cục bộ từ thí nghiệm).
- **[175]** Invented deterministic 4-second waveform at 250 Hz (1000 samples): stylized repeated 1 Hz pulses, 0.3 Hz baseline wander, 50 Hz powerline, a 35 Hz transient burst from 2.20 to 2.52 seconds, and deterministic 83 Hz noise. Inputs are synthetic and not physiologic measurements. (mô phỏng).
- **[176]** Observed fixture calculations: full-record DFT peaks fall in the 0.3 Hz and 50 Hz regions, and an off-bin 50.3 Hz tone shows Hann with a lower sidelobe-to-main ratio but a main lobe not narrower than rectangular's. The comparison is a finite-window property of this fixture, not a clinical filter recommendation. (quan sát cục bộ từ thí nghiệm).
- **[177]** Observed STFT and quality results: 0.9765625 Hz bins with 64-sample hop; 35 Hz-region burst energy concentrated in frames near 2.2-2.7 s; flatline, saturation, and high-frequency-difference controls trigger their corresponding simple checks while the synthetic signal does not. These checks are fixture heuristics, not validated ECG quality indices. (quan sát cục bộ từ thí nghiệm).
- **[178]** Proposed extension, clearly marked and not run: apply the same DFT/STFT and quality checks to an authorized, provenance-preserving ECG artifact under a locked acquisition contract, then evaluate time-frequency localization on that artifact. No clinical or model claim may cite this entry as observed evidence. (mô phỏng).
