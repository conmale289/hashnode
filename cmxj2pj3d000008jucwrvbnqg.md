---
title: "Chương 7: Baseline có thể tái lập"
datePublished: 2026-12-11T14:20:34.908Z
cuid: cmxj2pj3d000008jucwrvbnqg
slug: ch-ng-7-baseline-c-th-t-i-l-p

---

## Tên file không phải bằng chứng

Sáng thứ Sáu, Minh mở một thư mục tên `baseline_old` trước cuộc họp sprint. Bên trong có một bảng gồm hai cột: `accuracy` và `loss`. Không có seed, split, checkpoint, hash input hay lệnh chạy.

“Có thể dùng nó làm mốc không?” Minh hỏi.

Tôi nhìn con số rồi nhìn tên file. Một phần trong tôi muốn nói có. Sau hai chương về metric và biên bản điều tra, chúng tôi cần một mốc kỹ thuật để không tranh luận trong khoảng không. Nhưng Linh đã kéo ghế lại.

“Mốc của cái gì?” cô hỏi. “Cùng input nào, cùng đơn vị nào, cùng label policy nào?”

An cần một câu trả lời có thể gửi cho operator. Tôi nói: “Chúng ta sẽ dựng một comparator có hồ sơ đầy đủ. Nó không được gọi là sản phẩm và không được dùng để kết luận CNN hay Swin tốt hơn.”

## Baseline để hỏi một câu hẹp

Một baseline có ích không cần thắng. Nó cần trả lời được: với input, split, seed, environment và tiêu chí đã khóa, một quy trình tối thiểu có tái chạy được không? Nếu kết quả khác, ta biết phải tìm khác biệt ở đâu trước khi đổ lỗi cho kiến trúc.

Với ảnh xám kích thước `H × W`, cách đơn giản nhất là **flatten**: đọc các phần tử theo một quy tắc, chẳng hạn row-major, rồi nối thành vector

$$
x \in \mathbb{R}^{D},\qquad D=H\times W.
$$

Nếu ảnh có `C` kênh thì `D=H×W×C`. Flatten không xóa giá trị pixel; nó đổi lưới hai hoặc ba chiều thành một dãy tọa độ. Một lớp dense sau đó tính

$$
z = Wx+b,
$$

trong đó `W` có kích thước `K × D`, `b` có `K` phần tử và `K` là số lớp. Số tham số là `D×K+K`. Với ảnh `8×8` và hai lớp, `D=64`, nên lớp đầu ra có `64×2+2=130` tham số.

Nếu dùng một MLP nhiều lớp, vector đi qua các phép biến đổi `D→M→K`, thường có activation ở giữa. Lớp đầu có `D×M+M` tham số, lớp kế có `M×K+K`. MLP vẫn có thể học quan hệ phức tạp; flatten không phải bằng chứng rằng mô hình chắc chắn thất bại. Điểm cần ghi là nó không mã hóa sẵn quan hệ “hai pixel này nằm cạnh nhau”.

## Một phép chạy nhỏ, có sổ tay đi kèm

Để kiểm tra quy trình chứ không kiểm tra dự án, tôi đọc artifact `flatten_linear_baseline.py`. Harness tạo mười hai lưới `8×8` hư cấu. Một lớp có vùng sáng ở góc trên trái, lớp kia ở góc dưới phải; nhiễu được tạo bằng quy tắc cố định. Seed `20261209` xáo trộn record, giữ tám record cho train và bốn record cho test. Đây là dữ liệu mô phỏng và logic mô phỏng; run cục bộ là observed harness evidence.

Script flatten từng lưới thành vector 64 phần tử, khởi tạo bộ phân loại softmax hai lớp và thực hiện 25 cập nhật gradient đơn giản. Với logits `z`, softmax cho xác suất

$$
p_k=\frac{e^{z_k}}{\sum_j e^{z_j}},
$$

và cross-entropy cho nhãn đúng `y` là `-\log p_y`. Trong harness, đây là một bài kiểm tra nhỏ để xác nhận shape, số tham số, lệnh chạy và artifact; nó không phải pipeline huấn luyện của dự án.

Output quan sát được báo input `[8,8]`, vector `[64]`, 130 tham số, loss train mô phỏng `0.002476793279` và accuracy test `1.0` trên bốn record mô phỏng. Lần chạy lặp có stdout cùng SHA-256 `c681b5a28eabf1c4263ea448d1043ac7cce2d5686ac3b3ad3ed90b2c7c51b89a`. Con số `1.0` chỉ nói về bốn record dựng sẵn và quy trình đã ghi; nó không nói gì về accuracy, prevalence hay khả năng triển khai của dự án.

Điều đáng giá hơn con số là hồ sơ: script, input và seed, lệnh, environment, stdout/stderr, exit status, output lặp và hash. Nếu người khác không thể biết mình đã chạy gì, “baseline” chỉ là một danh từ.

## Flatten giữ gì và đánh mất gì?

Linh đặt bốn giá trị lên bảng:

```text
1 2
3 4
```

Theo row-major, vector là `[1, 2, 3, 4]`. Nếu hoán vị thành

```text
1 3
2 4
```

vector trở thành `[1, 3, 2, 4]`. Dense layer nhìn thấy hai vector khác nhau vì trọng số gắn với từng vị trí. Nhưng nó không có một quy tắc dùng chung cho mọi ô lân cận; muốn học tính tương tự khi một mẫu dịch chuyển, trọng số phải tự biểu diễn điều đó qua dữ liệu.

Đây là khác biệt về **inductive bias**, không phải lời tuyên bố MLP không thể học mẫu không gian. Convolution mà chúng ta sẽ học ở phần đang xét đưa vào local connectivity và weight sharing; MLP thì để phần lớn cấu trúc ấy cho tham số và dữ liệu học. Vì vậy baseline có thể cho biết một tín hiệu cố định ở góc ảnh dễ đến mức nào, nhưng không thể tự trả lời câu hỏi về shift, camera hay lỗi nhãn của ba case F-07/F-12/F-19.

An chấp nhận comparator có điều kiện. Minh nhận việc làm sạch manifest và chuẩn bị artifact baseline; Linh giữ schema và control; Huy vẫn chưa có model-boundary trace. D001 không đổi: chưa chọn CNN hay Swin.

Buổi chiều, tôi nhìn lại cột `spatial structure: not encoded`. Baseline đã làm đúng việc của nó: biến câu hỏi mơ hồ thành một phép thử có shape, seed, artifact và giới hạn rõ ràng. Câu hỏi kế tiếp không còn là “mô hình nào thông minh hơn”, mà là một phép lọc cục bộ có thể tận dụng lân cận ảnh như thế nào.
