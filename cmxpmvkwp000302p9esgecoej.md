---
title: "Chương 12: Self-Improving Harness và Kỹ thuật Nghiên cứu"
seoTitle: "Chương 12: Self-Improving Harness và Kỹ thuật Nghiên cứu"
seoDescription: "Hãy hình dung một phép so sánh gần gũi: một sinh viên làm bài thi thử bị sai, liền viết vào vở "mình sai câu này vì quên kiểm tra điều kiện biên", rồi lần thi…"
datePublished: 2026-12-16T04:31:46.549Z
cuid: cmxpmvkwp000302p9esgecoej
slug: chuong-12-self-improving-harness-va-ky-thuat-nghien-cuu
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c087badf-ed06-4c18-81a6-f3806b75aa09.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c087badf-ed06-4c18-81a6-f3806b75aa09.png
tags: research, llm, ai-agents, self-improving-ai

---

> **Trong chương này** Chương cuối cùng trả lời câu hỏi khó nhất của nghề: harness giỏi nhất không phải harness được thiết kế hoàn hảo từ đầu — mà là harness **biết tự nhìn vào vết thương của mình**, chẩn đoán, đề xuất thuốc, thử nghiệm có kiểm soát, và chỉ uống thuốc khi được phép. Bạn sẽ học: meta-agent và self-critique, vòng lifecycle tối ưu liên tục 12 bước, tối ưu prompt/skill/config/routing/context bằng tìm kiếm và evolutionary search, liên kết đúng mức reinforcement learning (không nhầm với train weights), hệ thống kiểm soát independent evaluation + approval + rollback, phương pháp nghiên cứu khoa học, và competency framework 7 vai trò — kèm capstone 8: Self-Improving Agent Harness Framework.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Thiết kế **meta-agent** phân tích trace chạy thật, phân loại phát hiện (lỗi lặp lại, tool sai, pattern thất bại) và giải thích giới hạn của **self-critique**.
- Mô tả và vận hành vòng lifecycle **Observe → Audit → Analyze → Research → Hypothesize → Design → Implement → Verify → Evaluate → Compare → Promote/Rollback → Repeat**, với baseline đo trước và cổng kiểm soát.
- Chọn phương pháp tối ưu phù hợp cho từng loại cấu phần harness (prompt, skill, config, routing, context) và dùng **evolutionary search** với **multi-objective** (Pareto frontier).
- Phân biệt chính xác **harness optimization** với **RL training** bằng bảng đối chiếu 8 tiêu chí, và giải thích tại sao cái này không phải cái kia.
- Thiết kế cơ chế **holdout độc lập, regression gate, versioning, approval boundary, rollback** cho harness tự thay đổi chính nó.
- Tiến hành một thí nghiệm có kiểm soát: giả thuyết, nhóm đối chứng, tái lập, phân tích thống kê (kiểm định ghép cặp McNemar, z-test hai tỉ lệ, CI), và viết báo cáo.
- Định vị bản thân trên competency framework 7 vai trò và hoàn thành capstone 8.

## 12.1 Meta-agent và self-critique

### 12.1.1 Trực giác: vở ghi lỗi thi

Hãy hình dung một phép so sánh gần gũi: một sinh viên làm bài thi thử bị sai, liền viết vào vở "mình sai câu này vì quên kiểm tra điều kiện biên", rồi lần thi sau mở vở ra đọc trước khi làm bài. Não không thay đổi (weights bất biến), nhưng kết quả vẫn tăng. **Meta-agent** là người quản lý vở ghi đó ở mức hệ thống: nó không thi, nó **đọc mọi bài thi đã trượt** (execution traces từ Chương 8 và Chương 10), tìm pattern sai lặp lại, và đề xuất cách sửa quy trình ôn thi (harness) — chứ không đụng vào não (model).

Đây là nguyên tắc khung của cả tập: **mọi kỹ thuật tự cải thiện ở đây biến đổi artifact bên ngoài model** — prompt, skill, tool instruction, routing rule, memory file. Không huấn luyện lại weights. Hệ quả trực tiếp: reproducibility chỉ cần khoá prompt + seed + dataset, không cần GPU training run; rollback chỉ là git revert một file cấu hình.

> **Định nghĩa Meta-agent** (siêu tác tử): agent được cấp quyền phân tích và đề xuất thay đổi cho harness khác — chính là "harness là mọi thứ ngoài weights: system prompt, memory file, skill, tool instruction, vòng act/check/stop". **Self-critique** (tự phê bình): agent tự chấm output của chính mình trong một lượt chạy. Hai khái niệm khác cấp: self-critique là cơ chế *trong lượt chạy*; meta-agent là cơ chế *giữa các lượt chạy*.

### 12.1.2 Self-critique và giới hạn của nó

Hai trụ cột nghiên cứu cho self-critique:

- **Reflexion** (Shinn và cộng sự, NeurIPS 2023): ba mô-đun actor/evaluator/self-reflect; feedback dạng ngôn ngữ lưu vào episodic buffer dùng cho lần thử sau — "agent memory without weight updates". Kết quả gốc: **91% pass@1 HumanEval** so với 80% GPT-4 (thời điểm đó), vượt baseline trên AlfWorld và HotPotQA<sup>[1]</sup>.
- **Self-Refine** (Madaan và cộng sự, NeurIPS 2023): một model đóng cả ba vai generator/feedback/refiner, lặp refine không cần supervised data hay RL; cải thiện rõ nhất trên code optimization, sentiment reverse, dialogue<sup>[2]</sup>.

Nhưng self-critique có **giới hạn có tên riêng**: self-eval bias. Agent tự chấm chính mình có xu hướng nương tay — cùng model chấm thì cùng thiên kiến (bài học từ LLM-as-a-Judge: judge cùng gốc model với generator thiên lệch có hệ thống, Chương 8 đã dạy cấu trúc này)<sup>[10]</sup>. Với Reflexion, đường cong khai thác phẳng nhanh: minh hoạ điển hình 60 → 78 → 84 → 85 → 84% qua 5 vòng — vòng 4–5 không tăng nữa, và tiếp tục tối ưu chỉ tốn tiền. Vì vậy meta-agent không được dùng chính model chấm chính mình làm *bằng chứng promote* — self-critique sinh **giả thuyết**, không sinh **kết luận**.

### 12.1.3 Meta-agent phân loại phát hiện từ trace

Meta-agent đọc trace (đã có nhờ observability ở Chương 10) và xếp phát hiện vào bảng loại. Bảng này là cầu giữa "thấy lỗi" và "biết sửa cái gì":

| Loại phát hiện | Dấu hiệu trong trace | Cấu phần cần sửa | Phương pháp tối ưu phù hợp |
| --- | --- | --- | --- |
| Lỗi lặp lại cùng kiểu | Cùng loại failure ≥ 3 lần/tuần, cùng bước | System prompt, skill instruction | Automatic prompt optimization (12.3) |
| Tool sai (chọn nhầm tool) | Tool call không khớp ý đồ task | Tool description, tool set | Tool spec rewrite + eval A/B |
| Pattern thất bại theo dạng task | Một nhóm task có pass rate thấp hơn hẳn | Routing rule, decomposition | Routing optimization (12.3) |
| Context tràn/loãng | Chi phí tăng, chất lượng giảm dần trong run dài | Compaction, memory policy | Context budgeting (Chương 3) + search |
| Thất bại hạ tầng | Timeout, rate limit, crash | Config runtime (retry, budget) | Config tuning — không phải model |

Điểm phân biệt quan trọng: phân tách **"runtime bug" khỏi "giới hạn model"** — lỗi hạ tầng sửa bằng config, lỗi hành vi mới thuộc về prompt/skill. Sửa nhầm chỗ là lãng phí vòng tối ưu.

## 12.2 Vòng lifecycle tối ưu liên tục

### 12.2.1 Bản đồ 12 bước

Vòng lifecycle đầy đủ:

![Mười hai bước từ quan sát đến so sánh kết quả, chọn triển khai hoặc hoàn tác rồi lặp lại.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/a2236057-5124-40d5-a4b4-e01fcca086af.png align="center")

Đọc sơ đồ: vòng tròn 12 bước với một đường rẽ tại Compare; các lớp kiểm soát (security policy, approval) là **rào chắn ngoài** chứ không phải bước trong vòng — chúng chặn mọi đường lách bỏ qua eval. Hình dưới thể hiện cùng vòng này ở dạng gate:

![Hình 12.1: Vòng lifecycle tự cải thiện harness: Observe → Audit → Analyze → Research → Hypothesize → Design → Implement → Verify → Evaluate → Compare → Promote/Rollback → Repeat. Các cổng kiểm soát (verify, eval, approval) là điểm dừng bắt buộc trước khi một thay đổi được đưa vào harness sống.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c087badf-ed06-4c18-81a6-f3806b75aa09.png align="center")

Ba quy tắc vận hành vòng:

1. **Baseline trước khi tối ưu.** Không đo trước thì không biết tiến bộ. Trước vòng đầu tiên, chạy eval suite trên harness hiện tại và ghi số — đó là baseline mà mọi Compare sau này đối chiếu. Đây là lỗi khởi đầu phổ biến nhất: teams bắt đầu "cải thiện" khi chưa có số gốc.
2. **Mỗi vòng một giả thuyết, một thay đổi.** Candidate thay nhiều thứ cùng lúc thì không biết cái nào hiệu quả (confounding — nghiên cứu Chương 8).
3. **Không có đường tắt.** Vòng này tồn tại *để* chống lại sự tự tin quá sớm; lách bất kỳ gate nào là phá hệ kiểm soát (liên hệ Chương 9: security controls là deterministic, không phải "policy mềm").

> **Hiểu lầm phổ biến** "Self-improving agent = tự fine-tune lại model." Sai ở gốc. Toàn bộ vòng trên biến đổi artifact *ngoài* weights. Fine-tuning/RLHF/DPO là nhánh hoàn toàn khác về công cụ, chi phí, rủi ro, reproducibility, và rollback — mục 12.4 phân biệt chi tiết bằng bảng. Nhầm hai thứ này dẫn đến quyết định sai cả kiến trúc lẫn ngân sách.

## 12.3 Optimization: prompt, skill, config, routing, context

### 12.3.1 Không gian tìm kiếm

Mỗi cấu phần harness là một **biến tìm kiếm** với không gian riêng:

- **Prompt**: instruction, few-shot demonstrations, format. Có công cụ tự động hoá: **OPRO** (LLM làm optimizer derivative-free — meta-prompt đưa trajectory các candidate + score, LLM đề xuất candidate mới; GSM8K +8% so với prompt người viết, Big-Bench Hard đến +50%)<sup>[3]</sup>; **MIPROv2/DSPy** — tối ưu prompt như hyperparameter với 3 pha: propose instruction candidates, bootstrap few-shot demos thỏa metric, Bayesian search (TPE surrogate); có chế độ light/medium/heavy theo ngân sách gọi model<sup>[8]</sup>. DSPy định vị triết lý này là "programming—not prompting"<sup>[9]</sup>.
- **Skill**: nội dung `SKILL.md`, điều kiện kích hoạt, cách compose. Bài học cấu trúc từ **Voyager**: skill viết thành code, lưu vector DB, tra bằng similarity khi gặp tình huống tương tự — năng lực tích luỹ trong *thư viện*, không trong *cái đầu* model<sup>[4]</sup>.
- **Config**: retry policy, budget, timeout, temperature — tìm kiếm lưới hoặc Bayesian trên không gian nhỏ.
- **Routing**: model nào cho loại task nào — tối ưu theo Pareto (12.3.3).
- **Context**: budget từng thành phần, compaction threshold, progressive disclosure — nối trực tiếp về Chương 3.

### 12.3.2 Evolutionary search và automated experimentation

Công thức chung của **evolutionary search**: LLM đề xuất chương trình/cấu hình (mutation) + automated evaluator chấm điểm (selection) + giữ quần thể đa dạng (island model). Hai chứng minh thực nghiệm: **FunSearch** (Romera-Paredes và cộng sự, Nature 625:468–475, 2024) — LLM đề xuất chương trình, evaluator chấm, island model; mở được kết quả mới trên cap set problem và bin packing<sup>[5]</sup>. **AlphaEvolve** (DeepMind, 2025, Gemini-based) mở rộng công thức sang 67 bài toán, gồm cải thiện thuật toán nhân ma trận<sup>[5]</sup>. Áp vào harness: mỗi "cá thể" là một bộ cấu hình harness, evaluator là eval suite, quần thể là các candidate đang thử.

Quản trị automated experimentation có ba luật. **Luật 1: holdout tuyệt đối** — không bao giờ tune trên test set; giữ eval contamination check (Chương 8: benchmark contamination là khảo sát có hệ thống, không phải hiếm)<sup>[11]</sup>. **Luật 2: ngân sách theo vòng** — mỗi vòng search gọi model để chấm candidate; MIPROv2 light tiết kiệm nhất, heavy đắt nhất — chọn trước khi chạy, không để search tự tiêu<sup>[8]</sup>. **Luật 3: đóng băng mọi thứ trừ biến đang thử** — một biến đổi/hypothesis; nếu cần thử hai biến, chạy hai nhánh.

### 12.3.3 Multi-objective: chất lượng × chi phí × độ trễ

Thực tế không có scalarization duy nhất đúng — tối ưu một số duy nhất "score − λ·cost" giấu một giả định về giá trị của λ mà bạn chưa hề quyết định. Thực hành đúng: **Pareto frontier** trên ba trục (chất lượng, chi phí, độ trễ), và phát biểu tối ưu dạng ràng buộc: *maximize quality subject to p95 latency &lt; 2 s và cost/1k tasks &lt; $X*. Mỗi vòng tối ưu phải báo **cả ba trục**, không chỉ accuracy.

![Hình 12.2. Hình chiếu độ trễ và chi phí. Cần xem thêm chất lượng để xác định cấu hình bị áp đảo trên ba mục tiêu.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/3714d557-7cd0-48ba-a5fb-8138ff91ffba.png align="center")

Một cấu hình chỉ bị áp đảo khi có cấu hình khác không kém trên cả ba mục tiêu và tốt hơn ở ít nhất một mục tiêu. Một điểm nhanh hơn và rẻ hơn vẫn có thể cho chất lượng thấp hơn.

Đọc hình 12.2: trục ngang là p95 latency (giây, log scale), trục dọc là chi phí trên 1k task (log scale) — càng về góc dưới-trái càng tốt. Điểm trên đường frontier là **non-dominated**: không có cấu hình nào khác cùng lúc nhanh hơn và rẻ hơn (và trên chất lượng thì không thua kém — trục thứ ba không vẽ được trên mặt phẳng, nên frontier thật phải kiểm cả ba trục). Điểm nằm sâu bên phải-trên bị một điểm khác "áp đảo" — loại ngay. Đây là công cụ trình bày cho ban lãnh đạo: thay vì "model A tốt hơn 2%", nói "model A nằm trên frontier ở mức chi phí mà ta chấp nhận".

> **Ví dụ 12.1: Chọn cấu hình routing theo Pareto** Ba cấu hình routing sau 20 vòng search (số minh hoạ): C1 — quality 82, cost $4.2/1k, p95 1.1 s; C2 — quality 88, cost $9.8/1k, p95 2.4 s; C3 — quality 87, cost $6.1/1k, p95 1.8 s. Ràng buộc SLO: p95 &lt; 2 s, cost &lt; $8/1k. C2 bị loại vì vi phạm cả hai ràng buộc dù quality cao nhất. C1 và C3 đều hợp lệ; C3 non-dominated so với C1 (quality +5 điểm, cost +$1.9). Nếu ngân sách là ràng buộc cứng $6/1k thì C1; nếu quality là ưu tiên trong ngân sách $8 thì C3. Bài học: **frontier cho ra tập hợp lựa chọn, ràng buộc SLO và ngân sách mới chọn ra cấu hình** — không có "cấu hình tốt nhất tuyệt đối".

## 12.4 RL, feedback loop và lý thuyết tối ưu — đúng mức

### 12.4.1 Liên kết đúng mức

Vòng tối ưu harness **giống cấu trúc RL** ở những chỗ này: có agent (harness), có action (thay đổi cấu hình), có reward (điểm eval), có exploration/exploitation (thử candidate mới vs giữ cấu hình tốt đã biết). Nhưng **khác căn bản ở cơ chế cập nhật**: RL cập nhật *trọng số* của hàm chính sách qua gradient; harness optimization cập nhật *artifact bên ngoài* (text, config, routing rule) qua tìm kiếm rời rạc. Reflexion được tác giả gọi là "verbal reinforcement learning" — và chính bài paper nhấn mạnh đó là phép so sánh, feedback dạng text lưu memory, không có gradient nào được tính<sup>[1]</sup>.

![Hình 12.3: Hai vòng cải thiện đặt cạnh nhau: tối ưu harness cập nhật artifact bên ngoài model qua tìm kiếm có evaluator, còn huấn luyện trọng số cập nhật chính bộ não qua gradient — cùng hướng mục tiêu, khác hoàn toàn cơ chế, chi phí và khả năng hoàn tác.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/8a75f75a-fa29-4648-b690-1180bc013742.png align="center")

Bảng đối chiếu — đây là bảng phải thuộc nếu bạn phỏng vấn ở level này:

| Tiêu chí | Harness config optimization | RL / fine-tuning training |
| --- | --- | --- |
| Thứ được cập nhật | Prompt, skill, config, routing — artifact ngoài model | Weights của model |
| Cơ chế | Tìm kiếm rời rạc có evaluator (Bayesian/evolutionary) | Gradient descent trên loss |
| Hạ tầng cần | CPU + API gọi model eval | GPU cluster, training data pipeline |
| Chi phí một vòng | Dollars — vài chục đến vài trăm lần gọi model | Thousands of dollars GPU-hours |
| Thời gian một vòng | Phút–giờ | Ngày–tuần |
| Reproducibility | Khoá prompt + seed + dataset là đủ | Cần seed + checkpoint + data order + hệ phần cứng nhất quán |
| Rollback | Git revert một file cấu hình, tức thì | Trả về checkpoint cũ, đắt và vẫn phải validate lại |
| Rủi ro chính | Overfit eval của chính mình (12.5) | Catastrophic forgetting, reward hacking |

### 12.4.2 Lý thuyết tối ưu: exploration vs exploitation và cạm bẫy overfitting

Hai khái niệm từ lý thuyết tối ưu mà bạn dùng hàng ngày ở vòng này:

- **Exploration vs exploitation**: thử cấu hình mới (khám phá) hay tinh chỉnh cấu hình đang tốt (khai thác). Quy tắc thực hành: ngân sách exploration có hạn — khi đường cong khai thác phẳng 3 vòng liên tiếp (như 85 → 84 ở 12.1.2), dừng khai thác, hoặc đổi không gian tìm kiếm, hoặc dừng hẳn. Diminishing returns là tín hiệu dừng, không phải tín hiệu tăng effort.
- **Cạm bẫy overfitting holdout**: vòng search chạy hàng trăm candidate trên cùng eval set, chọn max — ngay cả khi mọi candidate đều rác, max của 100 phép đo nhiễu vẫn "trông đẹp". Đây là selection bias ở mức meta. Đối phó: giữ **holdout thứ hai** (thử lần cuối trên tập chưa từng dùng trong search), và yêu cầu hiệu ứng có ý nghĩa thống kê (12.6.2), không chỉ "đẹp hơn trên dashboard".

## 12.5 Independent evaluation, versioning, approval, rollback

### 12.5.1 Ba lớp rào chắn

Một harness tự sửa chính nó mà không có rào chắn là một hệ có thể tự làm mình xấu đi một cách tự tin. Ba lớp bắt buộc:

1. **Independent evaluation + regression gate.** Candidate chỉ được promote khi: vượt baseline trên eval suite (validation), **không regression** trên holdout chưa từng dùng trong search, và không phá bất kỳ test đã pass trước đó. Regression gate là điều kiện *loại trừ*: một cải thiện +3% trên task chính mà làm sập 2 task khác thì candidate chết.
2. **Versioning như artifact.** Mỗi candidate harness là một phiên bản có hash (prompt + skill + config + routing), lưu trong registry — nối thẳng CI/CD của Chương 10: promote một cấu hình giống deploy một release, có tag, có lịch sử, có thể truy vết "run ngày 5/12 chạy harness phiên bản nào".
3. **Approval boundaries + rollback.** Thay đổi chạm security policy (tool permission, sandbox, secrets) **bắt buộc** human approval — không có chế độ tự động. Mọi promote phải có rollback path đã thử: trước khi promote lên live, chạy rollback rehearsal (áp cấu hình cũ, xác nhận hệ sống lại). Preprint 2026 "Harnesses That Improve Themselves" và RRSI xây khung tương tự; RRSI dùng **regularization** để chống overfit chính benchmark của mình — bằng chứng rằng cộng đồng nghiên cứu cũng coi đây là rủi ro số một<sup>[6][7]</sup>. (Cả hai là arXiv preprint 2026, chưa qua peer review — kiểm chứng trước khi trích.)

![Candidate đi qua kiểm thử, đánh giá và diễn tập hoàn tác trước khi chạy thật hoặc bị từ chối.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/4ab620f4-291d-49b4-aa08-1e0cf5183c7f.png align="center")

Sơ đồ trạng thái của một candidate: `draft → evaluating → rehearsing_rollback → promoted → live`, với security gate chặn đường qua `evaluating` khi thiếu approval và `rehearsing_rollback` bắt buộc chạy xong **trước** khi `promoted → live`. Lưu ý: đường `live → rolled_back` luôn mở — rollback không phải thất bại của quy trình, mà là một kết quả *bình thường* của nó.

> **Ví dụ 12.2: Kịch bản rollback** Meta-agent đề xuất thay đổi compaction threshold (giảm context, giảm 40% chi phí). Vòng 1–9 sạch: eval suite +2.1% quality, chi phí giảm đúng kỳ vọng. Promote lúc 10:00. Lúc 14:00, dashboard Chương 10 phát hiện task-type "phân tích hợp đồng" rơi từ 91% xuống 74% — eval suite không có đủ mẫu dạng này (điểm mù của validation set). Hành động theo playbook: (1) rollback về cấu hình trước bằng registry tag — 4 phút; (2) ghi phát hiện vào risk register; (3) bổ sung task-type đó vào eval suite (đây là *học* của chính vòng lifecycle — Repeat); (4) candidate mới phải qua lại toàn bộ vòng. Bài học: rollback nhanh là điều kiện để *được phép* chạy vòng tối ưu mạnh — không có rollback thì không dám thử gì.

## 12.6 Nghiên cứu khoa học cho harness

### 12.6.1 Phương pháp: thí nghiệm có kiểm soát

Nghề nghiên cứu harness là nghề khoa học thu nhỏ: một giả thuyết, một biến đổi, mọi thứ khác đóng băng. Quy trình: (1) phát biểu giả thuyết đo được — không phải "prompt mới tốt hơn" mà là "prompt X tăng pass@1 trên tập S ít nhất 3 điểm, ở temperature 0"; (2) nhóm đối chứng — baseline chạy cùng điều kiện, cùng ngày, cùng model version (model version là "phần cứng" của thí nghiệm — provider đổi model ngầm là thí nghiệm của bạn hỏng không ai báo); (3) lặp và ghi cả kết quả *không đẹp* — file log thí nghiệm cho kết quả âm là tài sản.

### 12.6.2 Phân tích thống kê: phân biệt tiến bộ thật khỏi nhiễu

Ví dụ tính toán đầy đủ (dạng bài chuẩn của chương này): baseline pass 100/500 task; candidate pass 112/500 trên cùng eval set (temperature 0, seed cố định). Hiệu ứng thô +2.4 điểm phần trăm. Đủ tin không?

**Cách 1 — Kiểm định z hai tỉ lệ (two-proportion z-test, cho hai nhóm độc lập):** $p_1 = 0{,}20$, $p_2 = 0{,}224$; tỉ lệ gộp $\hat{p} = (100 + 112)/1000 = 0{,}212$; sai số chuẩn $\text{SE} = \sqrt{0{,}212 \times 0{,}788 \times (2/500)} \approx 0{,}0259$; $z = 0{,}024 / 0{,}0259 \approx 0{,}93 \rightarrow p\text{-value} \approx 0{,}35 \rightarrow$ **KHÔNG đủ kết luận tăng thật**. Với hiệu ứng +2.4%, kiểm định độc lập cần $n \approx 2{,}000$ mỗi bên để $z > 1{,}96$.

**Cách 2 — Kiểm định ghép cặp McNemar (McNemar's test, cho cùng một tập task cố định):** Vì baseline và candidate chạy trên **đúng cùng 500 task**, hai kết quả có tương quan chặt chứ không độc lập. Two-proportion z-test bỏ qua thông tin ghép cặp nên hơi bảo thủ (dễ bỏ sót cải thiện thật). **McNemar's test** chỉ đếm hai nhóm task *đổi kết quả*:

- $b$: số task baseline **fail** nhưng candidate **pass** (cải thiện).
- $c$: số task baseline **pass** nhưng candidate **fail** (regression — thụt lùi).

Thống kê McNemar (hiệu chỉnh liên tục):

$$\chi^2 = \frac{(|b - c| - 1)^2}{b + c}$$

Nếu $\chi^2 > 3{,}84$ ($p < 0{,}05$) và $b > c$ thì cải thiện có ý nghĩa thống kê (khi $b + c < 25$, dùng kiểm định nhị thức chính xác). Hãy xem sức mạnh của McNemar trên đúng con số 100/500 → 112/500 (+12 task ròng):

- Với 14 ca cải thiện và 2 ca rớt, chỉ có 16 cặp bất đồng. Dùng nhị thức chính xác hai phía, p = 2 × (1 + 16 + 120) / 65536 ≈ 0,00418. Mức tăng có ý nghĩa ở ngưỡng 5%.
- Ngược lại, nếu $b = 62, c = 50$ (làm đúng thêm 62 câu nhưng làm hỏng tới 50 câu cũ): $\chi^2 = (12 - 1)^2 / 112 = 1{,}08$ ($p \approx 0{,}30$) → **chưa đủ bằng chứng về cải thiện.**

> **Khi nào dùng McNemar, khi nào dùng z-test?**
>
> - Dùng **McNemar's test** khi so hai phiên bản harness trên **cùng một bộ eval cố định** (tình huống phổ biến nhất khi đánh giá candidate).
> - Dùng **two-proportion z-test** khi so hai nhóm traffic **độc lập** (ví dụ A/B test hoặc canary deployment trên hai tập user khác nhau ở Chương 10).

Quy tắc báo cáo: luôn ghi **n, phương sai, khoảng tin cậy** — một improvement +2% không có CI là nhiễu cho đến khi chứng minh ngược lại (kỹ năng đo pass@k, Wilson CI từ Chương 8 dùng lại nguyên vẹn ở đây)<sup>[12]</sup>.

### 12.6.3 Xây benchmark và đọc/viết paper

- **Benchmark construction**: nhiệm vụ đa dạng (không 500 task cùng một dạng — điểm mù của ví dụ 12.2, trong đó eval suite thiếu mẫu task "phân tích hợp đồng" khiến regression không bị phát hiện), grader xác định (deterministic grader) khi có thể hoặc LLM-judge có calibration; kiểm tra contamination trước khi tin số liệu<sup>[11]</sup>.
- **Đọc paper**: arXiv là **preprint** — chưa qua peer review, kiểm chứng trước khi tin; số trong abstract hay đẹp hơn số trong bảng. Quy tắc của nghiên cứu này: mọi con số trích vào tài liệu phải tìm được trong bảng gốc của paper.
- **Viết báo cáo/paper**: cấu trúc chuẩn — problem, related work, method (cấu hình harness cũ/mới, đúng phiên bản), experiment setup (n, seed, model version, dataset), results (kèm CI), threats to validity (điểm yếu tự nhận — contamination, drift), và artifact (dataset + cấu hình để tái lập). Báo cáo không có threats to validity là báo cáo quảng cáo.

## 12.7 Competency framework 7 vai trò và capstone 8

### 12.7.1 Competency framework (đề xuất)

Framework sau là **đề xuất lộ trình học nghề**, không phải chuẩn được chứng nhận chính thức. Bảy vai trò, mỗi vai trò sở hữu một tầng năng lực của cả 12 tập:

| Vai trò | Trách nhiệm cốt lõi | Kỹ năng/khoá học chính | Câu hỏi phỏng vấn đặc trưng | Bằng chứng (portfolio) |
| --- | --- | --- | --- | --- |
| Junior AI Agent Engineer | Gọi API, prompt, 1 tool, agent loop đơn | Chương 1–2 | Viết agent loop không framework; giải thích tool calling | Minimal agent runtime (capstone 1) |
| AI Agent Harness Engineer | Harness hoàn chỉnh: context, memory, Claude Code kit, component | Chương 2–5 | Thiết kế context budget; hook vs skill chọn cái nào | Harness Kit (capstone 2) |
| Senior Harness Engineer | Multi-agent, long-running, cost/latency tuning | Chương 6–7, 10 | Thiết kế recovery cho run 8 tiếng | Multi-agent harness (capstone 3) |
| Staff Harness Engineer | Chất lượng đo được, security baseline | Chương 8–9 | Thiết kế eval suite chống contamination | Eval harness + threat model |
| Harness Architect | Kiến trúc doanh nghiệp: control/execution plane, multi-tenancy, ADR | Chương 11 | Vẽ control/execution plane cho 100 tenants | Kiến trúc platform + ADR set |
| Enterprise Platform Architect | Platform cho nhiều đội: model-agnostic, tenancy, governance | Chương 10–11 | Chọn silo vs pool với số; build-vs-buy | Enterprise platform (capstone 7) |
| Harness Research Engineer | Self-improving harness, thí nghiệm có kiểm soát, paper | Chương 12 | Thiết kế thí nghiệm chứng minh prompt mới tốt hơn không phải nhiễu | Self-improving framework (capstone 8) + báo cáo có CI |

Cách dùng bảng: định vị vai trò hiện tại bằng cột "trách nhiệm", chọn vai trò tiếp theo bằng cột "portfolio" — portfolio là thứ phỏng vấn viên tin, không phải tự nhận.

### 12.7.2 Capstone 8: Self-Improving Agent Harness Framework

Yêu cầu tổng hợp cả tập: xây framework mà trong đó vòng lifecycle 12.2 chạy **tự động** trừ các điểm cần người. Cấu phần bắt buộc:

1. **Trace collector** (Chương 10) → **meta-agent** với bảng phân loại 12.1.3.
2. **Candidate factory**: mỗi giả thuyết được hiện thực thành cấu hình versioned (hash toàn bộ prompt+skill+config+routing).
3. **Eval gate**: eval suite (validation) + holdout thứ hai + regression gate; chấm bằng grader xác định (deterministic grader) hoặc LLM-judge có calibration.
4. **Promotion service**: chỉ promote khi cả ba điều kiện qua; chạm security policy thì tạo approval request cho người; mọi promote kèm rollback tag đã rehearse.
5. **Experiment ledger**: mỗi vòng ghi giả thuyết, n, kết quả kèm CI, quyết định — đây là dataset cho vòng sau và là bằng chứng cho review.
6. **Pareto dashboard**: mọi candidate hiển thị 3 trục; đề xuất chỉ rút từ frontier.

Điều kiện nghiệm thu: framework chứng minh được (a) một cải thiện thật có ý nghĩa thống kê trên holdout chưa dùng trong search; (b) một rollback thành công trong &lt; 10 phút khi phát hiện suy thoái; (c) một vòng *từ chối* promote đúng — nghĩa là hệ kiểm soát hoạt động cả khi meta-agent sai. Điều (c) là điều kiện quan trọng nhất: giá trị của capstone không nằm ở việc nó cải thiện được, mà ở việc nó **không tự cho phép** cải thiện sai.

Dưới đây là cài đặt hoàn chỉnh bằng Python thuần (chỉ dùng thư viện chuẩn, chạy được ngay) cho hai trái tim của Capstone 8: **Promotion Gate** (kiểm định ghép cặp McNemar + holdout + ràng buộc SLO + rào chắn security approval + rollback rehearsal) và **Experiment Ledger**:

> **Ví dụ 12.3: Self-Improvement Promotion Gate & Experiment Ledger (Python thuần)**
>
> ```python
> """Promotion Gate + Experiment Ledger cho Self-Improving Harness (Capstone 8)."""
> from __future__ import annotations
> import hashlib, json, math
> from dataclasses import dataclass, field, asdict
> from datetime import datetime, timezone
>
> @dataclass(frozen=True)
> class CandidateConfig:
>     name: str
>     system_prompt: str
>     routing_rule: str
>     compaction_threshold: float = 0.75
>     touches_security_policy: bool = False
>
>     @property
>     def version_hash(self) -> str:
>         payload = json.dumps(asdict(self), sort_keys=True).encode()
>         return hashlib.sha256(payload).hexdigest()[:12]
>
> @dataclass
> class EvalResult:
>     val_outcomes: list[bool]       # kết quả từng task trên tập validation
>     holdout_outcomes: list[bool]   # kết quả từng task trên tập holdout độc lập
>     p95_latency_s: float
>     cost_per_1k_usd: float
>     val_ids: tuple[str, ...]
>     holdout_ids: tuple[str, ...]
>
>     @property
>     def val_rate(self) -> float:
>         return sum(self.val_outcomes) / len(self.val_outcomes)
>
>     @property
>     def holdout_rate(self) -> float:
>         return sum(self.holdout_outcomes) / len(self.holdout_outcomes)
>
> def mcnemar_test(base: list[bool], cand: list[bool]) -> tuple[int, int, float, float]:
>     """Kiểm định ghép cặp McNemar trên cùng một tập eval cố định.
>     Trả về b, c, chi2 và p hai phía. Dùng nhị thức khi ít cặp bất đồng."""
>     if not base or len(base) != len(cand):
>         raise ValueError("Tập rỗng hoặc không ghép cặp được")
>     b = sum(not x and y for x, y in zip(base, cand))
>     c = sum(x and not y for x, y in zip(base, cand))
>     if b + c == 0:
>         return b, c, 0.0, 1.0
>     # Chi-square hiệu chỉnh liên tục (df = 1) -> p = erfc(sqrt(chi2 / 2))
>     chi2 = (max(abs(b - c) - 1, 0) ** 2) / (b + c)
>     n = b + c
>     if n < 25:
>         p_val = min(1.0, 2 * sum(math.comb(n, j) for j in range(min(b, c)+1)) / 2**n)
>     else:
>         p_val = math.erfc(math.sqrt(chi2 / 2.0))
>     return b, c, round(chi2, 3), p_val
>
> @dataclass
> class PromotionGate:
>     max_p95_latency_s: float = 2.0
>     max_cost_per_1k_usd: float = 8.0
>     alpha: float = 0.05
>
>     def evaluate(
>         self,
>         cand_cfg: CandidateConfig,
>         base: EvalResult,
>         cand: EvalResult,
>         *,
>         rollback_rehearsed: bool,
>         human_approved: bool = False,
>     ) -> dict:
>         for split in ("val", "holdout"):
>             ids = getattr(base, split + "_ids")
>             if not ids or len(set(ids)) != len(ids) or ids != getattr(cand, split + "_ids"):
>                 raise ValueError("Cần ID duy nhất và đúng thứ tự trên " + split)
>             for result in (base, cand):
>                 values = getattr(result, split + "_outcomes")
>                 if len(values) != len(ids) or any(type(v) is not bool for v in values):
>                     raise ValueError("Thiếu kết quả boolean trên " + split)
>         if set(base.val_ids) & set(base.holdout_ids):
>             raise ValueError("Trùng ID giữa validation và holdout")
>         b, c, chi2, p_val = mcnemar_test(base.val_outcomes, cand.val_outcomes)
>         reasons: list[str] = []
>
>         # Cổng 1: Cải thiện có ý nghĩa thống kê trên validation (McNemar)
>         if not (b > c and p_val < self.alpha):
>             reasons.append(f"validation chưa có ý nghĩa (b={b}, c={c}, p={p_val})")
>         # Cổng 2: Holdout độc lập không được regression
>         failed = [key for key, x, y in zip(base.holdout_ids, base.holdout_outcomes,
>                    cand.holdout_outcomes) if x and not y]
>         if failed:
>             reasons.append(f"holdout regression: {failed}")
>         # Cổng 3: Ràng buộc SLO (Pareto: latency + cost)
>         if cand.p95_latency_s > self.max_p95_latency_s:
>             reasons.append(f"p95 latency {cand.p95_latency_s}s > {self.max_p95_latency_s}s")
>         if cand.cost_per_1k_usd > self.max_cost_per_1k_usd:
>             reasons.append(f"cost ${cand.cost_per_1k_usd} > ${self.max_cost_per_1k_usd}")
>         # Cổng 4: Approval boundary cho thay đổi security policy
>         if cand_cfg.touches_security_policy and not human_approved:
>             reasons.append("chạm security policy — bắt buộc human approval")
>         # Cổng 5: Rollback rehearsal bắt buộc trước khi promote
>         if not rollback_rehearsed:
>             reasons.append("chưa chạy rollback rehearsal")
>
>         decision = "PROMOTE" if not reasons else (
>             "PENDING_APPROVAL"
>             if reasons == ["chạm security policy — bắt buộc human approval"]
>             else "REJECT"
>         )
>         return {
>             "ts": datetime.now(timezone.utc).isoformat(timespec="seconds"),
>             "candidate": cand_cfg.name,
>             "version": cand_cfg.version_hash,
>             "decision": decision,
>             "mcnemar": {"b": b, "c": c, "chi2": chi2, "p_value": p_val},
>             "val_rate": round(cand.val_rate, 4),
>             "holdout_rate": round(cand.holdout_rate, 4),
>             "reasons": reasons,
>         }
>
> @dataclass
> class ExperimentLedger:
>     entries: list[dict] = field(default_factory=list)
>
>     def record(self, outcome: dict) -> None:
>         self.entries.append(outcome)
>
> if __name__ == "__main__":
>     gate = PromotionGate()
>     ledger = ExperimentLedger()
>     # Baseline: 100/500 pass validation, 80/100 pass holdout
>     ids = dict(val_ids=tuple(f"v{i}" for i in range(500)),
>                holdout_ids=tuple(f"h{i}" for i in range(100)))
>     base = EvalResult(**ids,
>         val_outcomes=[True] * 100 + [False] * 400,
>         holdout_outcomes=[True] * 80 + [False] * 20,
>         p95_latency_s=1.7, cost_per_1k_usd=6.0,
>     )
>
>     # Ca (a): Cải thiện thật (b=18, c=2, holdout tăng lên 84%), đã rehearse -> PROMOTE
>     good_val = [False] * 2 + [True] * 98 + [True] * 18 + [False] * 382
>     good_cfg = CandidateConfig("prompt-v2", "Check edge cases first.", "mid-tier")
>     res_a = gate.evaluate(
>         good_cfg, base,
>         EvalResult(good_val, [True] * 84 + [False] * 16, 1.8, 6.2, **ids),
>         rollback_rehearsed=True,
>     )
>     ledger.record(res_a)
>
>     # Ca (b): Chạm security policy nhưng chưa có human approval -> PENDING_APPROVAL
>     sec_cfg = CandidateConfig("tool-perm-v2", "Allow bash.", "mid-tier", touches_security_policy=True)
>     res_b = gate.evaluate(
>         sec_cfg, base,
>         EvalResult(good_val, [True] * 84 + [False] * 16, 1.8, 6.2, **ids),
>         rollback_rehearsed=True, human_approved=False,
>     )
>     ledger.record(res_b)
>
>     # Ca (c): Overfit validation (b=62, c=50 -> chưa đủ bằng chứng) và holdout tụt -> REJECT
>     noisy_val = [False] * 50 + [True] * 50 + [True] * 62 + [False] * 338
>     bad_cfg = CandidateConfig("overfit-v3", "Memorize benchmark.", "mid-tier")
>     res_c = gate.evaluate(
>         bad_cfg, base,
>         EvalResult(noisy_val, [True] * 72 + [False] * 28, 1.9, 6.5, **ids),
>         rollback_rehearsed=True,
>     )
>     ledger.record(res_c)
>
>     for e in ledger.entries:
>         print(f"{e['candidate']} ({e['version']}): {e['decision']} | {e['mcnemar']} | {e['reasons']}")
> ```
>
> Trong bài này, mọi task holdout đã đạt là ca bắt buộc. Validation được dùng để đo chênh lệch ghép cặp, còn holdout là điều kiện bảo toàn từng ca. Tách riêng bộ test bắt buộc khỏi validation và chạy trước gate. ID khác nhau chưa chứng minh nội dung độc lập, cần kiểm tra trùng dữ liệu. Đối chiếu p với [statsmodels McNemar](https://www.statsmodels.org/stable/generated/statsmodels.stats.contingency_tables.mcnemar.html). Kết quả mong đợi gồm `prompt-v2` được **PROMOTE** với b = 18, c = 2 và p chính xác ≈ 0,000402. `tool-perm-v2` ở trạng thái **PENDING_APPROVAL**. `overfit-v3` bị **REJECT** vì bằng chứng trên validation chưa đủ và holdout bị giảm. Hai candidate đầu đạt 116/500, candidate cuối đạt 112/500.

## Tóm tắt

- **Meta-agent** đọc trace, phân loại phát hiện (lỗi lặp lại, tool sai, pattern thất bại) và tách "runtime bug" khỏi "giới hạn model"; **self-critique** có thiên lệch tự chấm — nó sinh giả thuyết, không sinh kết luận.
- **Vòng lifecycle 12 bước** Observe → … → Promote/Rollback → Repeat với ba quy tắc: baseline trước, một giả thuyết mỗi vòng, không có đường tắt qua gate.
- **Tối ưu theo cấu phần**: prompt (OPRO, MIPROv2/DSPy), skill (thư viện kiểu Voyager), config, routing, context; **evolutionary search** = LLM đề xuất + evaluator + giữ đa dạng (FunSearch, AlphaEvolve); quyết định bằng **Pareto frontier** với ràng buộc SLO, không phải một score duy nhất.
- **RL đúng mức**: cùng cấu trúc feedback loop, khác cơ chế cập nhật — artifact ngoài weights qua tìm kiếm rời rạc, không phải gradient trên weights; rủi ro số một là overfit eval của chính mình.
- **Ba lớp rào chắn**: independent evaluation + regression gate; versioning như artifact; approval boundary (bắt buộc cho security) + rollback đã rehearse trước khi lên live. Rollback là kết quả bình thường của quy trình.
- **Nghiên cứu**: giả thuyết đo được, nhóm đối chứng, thống kê bắt buộc (kiểm định ghép cặp **McNemar** cho cùng tập eval cố định, **two-proportion z-test** cho hai nhóm độc lập), benchmark chống contamination, báo cáo có threats to validity; arXiv là preprint.
- **Competency framework 7 vai trò** từ Junior Engineer đến Research Engineer; **capstone 8** được nghiệm thu khi nó chứng minh cả khả năng từ chối chính nó.

| Khái niệm | Ý nghĩa | Ví dụ trong chương |
| --- | --- | --- |
| Meta-agent | Agent phân tích trace harness khác, đề xuất thay đổi | Bảng phân loại phát hiện 12.1.3 |
| Self-critique | Agent tự chấm output trong lượt chạy — có bias | Reflexion 91% HumanEval<sup>[1]</sup> |
| Lifecycle 12 bước | Vòng tối ưu có cổng kiểm soát | Hình 12.1 |
| Baseline | Số gốc đo trước khi tối ưu | Điều kiện để Compare có nghĩa |
| Pareto frontier | Tập cấu hình không bị áp đảo | Ví dụ 12.1 chọn routing |
| Holdout thứ hai | Tập test chưa dùng trong search | Luật chống selection bias |
| Regression gate | Điều kiện loại trừ khi promote | Ví dụ 12.2 rollback |
| Approval boundary | Ranh giới cần người phê duyệt | Mọi thay đổi security policy |
| McNemar's test | Kiểm định ghép cặp trên cùng tập eval cố định | b = 14, c = 2 cho p chính xác ≈ 0,00418 |
| Two-proportion z-test | Kiểm tra hiệu ứng giữa hai nhóm độc lập | +2.4% trên 500 task → nhiễu |
| Threats to validity | Mục tự nhận điểm yếu trong báo cáo | Contamination, model drift |

## Phụ lục: Bảng thuật ngữ Song ngữ Anh–Việt (Glossary)

Bảng dưới tổng hợp các thuật ngữ cốt lõi xuyên suốt Chương 1–12 để người mới tra cứu nhanh:

| Thuật ngữ tiếng Anh | Nghĩa tiếng Việt dễ hiểu | Chương chính |
| --- | --- | --- |
| **Agent Harness** | Bộ khung phần mềm bọc quanh LLM (vòng lặp, tool, memory, bảo mật, eval) giúp model làm việc thật | Ch 1–12 |
| **Agent Loop** | Vòng lặp *nghĩ → gọi tool → đọc kết quả → lặp lại* cho đến khi xong việc hoặc hết lượt | Ch 1, 2 |
| **Tool Calling / Function Calling** | Cơ chế model trả về yêu cầu gọi một hàm/công cụ cụ thể thay vì chỉ trả lời bằng chữ | Ch 1, 2 |
| **Context Window** | "Bàn làm việc" (giới hạn số token) mà model có thể đọc cùng lúc trong một lượt gọi | Ch 3 |
| **Compaction** | Nén/tóm tắt lịch sử hội thoại cũ để giải phóng chỗ trống trong context window | Ch 3, 10 |
| **Progressive Disclosure** | Chỉ nạp thông tin/skill khi cần thay vì nhồi hết vào prompt ngay từ đầu | Ch 3, 4 |
| **Episodic / Semantic Memory** | Trí nhớ theo sự kiện đã trải qua (episodic) vs. tri thức tổng quát/sự thật (semantic) | Ch 3, 4 |
| **MCP (Model Context Protocol)** | Giao thức chuẩn mở giúp agent kết nối thống nhất với các công cụ và nguồn dữ liệu bên ngoài | Ch 5 |
| **Hook** | Đoạn mã xác định tự động chạy tại các điểm cố định (trước/sau tool call) để kiểm tra hoặc chặn | Ch 5, 9 |
| **Skill (**`SKILL.md`**)** | Gói hướng dẫn chuyên môn có cấu trúc dạy agent quy trình làm một loại tác vụ cụ thể | Ch 5, 12 |
| **Sub-agent Isolation** | Tách tác vụ con cho sub-agent chạy trong context riêng rồi chỉ trả kết quả gọn về agent chính | Ch 6, 10 |
| **Checkpoint / Durable Execution** | Lưu trạng thái từng bước xuống đĩa/DB để agent chạy dài có thể hồi phục khi mất điện/crash | Ch 7, 11 |
| **Eval Suite / Grader** | Bộ bài thi tự động và bộ chấm điểm (code xác định hoặc LLM-judge) để đo chất lượng agent | Ch 8 |
| **pass@k / pass^k** | Xác suất làm đúng ít nhất 1 lần trong $k$ lần thử (`pass@k`) vs. đúng cả $k$ lần liên tiếp (`pass^k`) | Ch 8 |
| **Wilson CI** | Khoảng tin cậy thống kê cho tỉ lệ phần trăm, chính xác ngay cả khi số mẫu còn nhỏ | Ch 8, 12 |
| **Prompt Injection** | Tấn công chèn lệnh độc hại vào dữ liệu ngoài (web, email, file) để lừa agent làm sai ý chủ | Ch 9 |
| **Sandbox** | Môi trường cách ly (container/gVisor) giới hạn thiệt hại nếu tool hoặc mã lệnh của agent bị lỗi/bị lừa | Ch 9, 11 |
| **Defense-in-Depth** | Phòng thủ nhiều lớp độc lập (permission + sandbox + audit + human gate) để 1 lớp thủng không sập hệ | Ch 9 |
| **Human-in-the-Loop (HITL)** | Điểm dừng bắt buộc có người duyệt trước khi agent thực hiện hành động rủi ro cao | Ch 9, 12 |
| **Observability (Trace / Span)** | Khả năng nhìn thấu bên trong hệ thống qua cây span (OpenTelemetry), structured log và metrics | Ch 10 |
| **SLI / SLO / Error Budget** | Chỉ số đo (SLI), ngưỡng cam kết (SLO), và quỹ sai sót được phép ($1 - \text{SLO}$) | Ch 10 |
| **Burn Rate** | Tốc độ đốt quỹ sai sót so với kế hoạch; vượt ngưỡng (ví dụ 2×) sẽ tự động báo động/rollback | Ch 10 |
| **Prompt Caching** | Lưu đệm đoạn đầu prompt bất biến để các lượt sau chỉ trả 10% giá đọc thay vì tính lại từ đầu | Ch 10 |
| **Canary Deployment** | Tung phiên bản mới cho 5–10% traffic thật trước để đo đạc rồi mới mở 100% hoặc rollback | Ch 10 |
| **Control Plane vs. Execution Plane** | Tách tầng quản trị (policy, quota, registry) khỏi tầng chạy thật (worker, sandbox, state) | Ch 11 |
| **Multi-tenancy (Pool vs. Silo)** | Nhiều khách dùng chung hạ tầng (Pool — rẻ) vs. tách riêng hoàn toàn (Silo — cô lập/compliance cao) | Ch 11 |
| **ADR (Architecture Decision Record)** | Bản ghi bất biến đánh số lưu lại quyết định kiến trúc, bối cảnh và lý do để tổ chức không quên | Ch 11 |
| **Meta-agent** | Agent cấp cao chuyên đọc trace lỗi của harness khác và đề xuất cải thiện cấu hình | Ch 12 |
| **Pareto Frontier** | Tập các cấu hình tối ưu đa mục tiêu (chất lượng, chi phí, độ trễ) không bị phương án nào áp đảo | Ch 12 |
| **McNemar's Test** | Kiểm định thống kê ghép cặp so sánh 2 phiên bản agent trên đúng cùng một tập bài thi cố định | Ch 12 |

## Tự kiểm tra

1. Vì sao self-critique của cùng một model không đủ làm bằng chứng promote? Nêu cơ chế sai và điều kiện thay thế.

   Vì cùng model chấm generator thì chia sẻ thiên kiến hệ thống (self-eval bias — bài học LLM-as-a-Judge: judge cùng gốc model với generator thiên lệch có hệ thống). Nó nương tay với chính những lỗi mà nó có xu hướng mắc. Vì vậy self-critique chỉ sinh **giả thuyết**; bằng chứng promote phải đến từ evaluator độc lập: grader xác định (deterministic grader), hoặc LLM-judge khác model gốc và có calibration, chấm trên eval suite + holdout chưa dùng trong search. Cộng thêm đường cong khai thác phẳng nhanh (60→78→84→85→84) — tiếp tục tin vào self-assessment khi signal đã cạn là tự lừa.
2. Liệt kê 12 bước vòng lifecycle và chỉ ra 3 điểm bắt buộc có kiểm soát bên ngoài vòng.

   Observe → Audit → Analyze → Research → Hypothesize → Design → Implement → Verify → Evaluate → Compare → Promote/Rollback → Repeat. Ba điểm kiểm soát bên ngoài:\
   (1) Verify — unit/integration test phải pass trước khi candidate được đánh giá;\
   (2) Evaluate/Compare — eval suite + holdout độc lập + regression gate, không phải self-assessment;\
   (3) Promote — approval của người khi chạm security policy, kèm rollback tag đã rehearse trước khi deploy live. Ba điểm này là rào chắn *ngoài* vòng: vòng tự chạy, rào chắn không cho nó đi sai cửa.
3. Một candidate tăng quality từ 82 lên 87 trên validation, chi phí giảm 10%. Có nên promote ngay?

   Chưa. Kiểm tra theo trình tự: (1) hiệu ứng có ý nghĩa thống kê chưa — cần n, kiểm định ghép cặp McNemar (trên cùng tập eval) hoặc z-test/CI; +5 điểm trên n nhỏ có thể nhiễu (ví dụ chuẩn: +2.4% trên 500 task theo z-test hai tỉ lệ là z ≈ 0.93, không kết luận được); (2) regression gate — các task khác và holdout thứ hai chưa từng dùng trong search có giữ nguyên không; (3) chi phí giảm 10% nhưng p95 latency thế nào — báo cả ba trục, cấu hình có còn nằm trên frontier và trong ràng buộc SLO không; (4) thay đổi có chạm security policy không — nếu có thì cần approval; (5) rollback tag đã rehearse chưa. Chỉ sau cả năm điều kiện mới promote. Bài học: "tốt hơn trên một trục" chưa bao giờ là điều kiện đủ.
4. Giải thích tại sao harness optimization không phải RL training, bằng 4 tiêu chí trong bảng đối chiếu.

   (1) Thứ được cập nhật: harness optimization cập nhật artifact ngoài model (prompt, skill, config, routing); RL cập nhật weights của hàm chính sách. (2) Cơ chế: tìm kiếm rời rạc có evaluator (Bayesian/evolutionary) so với gradient descent trên loss. (3) Chi phí/thời gian một vòng: dollars và phút–giờ so với GPU-hours và ngày–tuần. (4) Rollback: git revert một file, tức thì, so với trả về checkpoint cũ và validate lại. Hệ quả quyết định kiến trúc: vòng harness optimization có thể chạy hàng ngày với rủi ro thấp vì rollback rẻ; việc đó không bao giờ thay thế được fine-tuning khi cần thay đổi *khả năng* của model chứ không phải *cách dùng* khả năng đó.
5. Baseline pass 100/500, candidate pass 150/500 trên hai nhóm task độc lập rút ngẫu nhiên từ cùng một quần thể. Tính z-test và kết luận.

   p₁ = 0.20, p₂ = 0.30; pooled p = 250/1000 = 0.25. SE = √(0.25 × 0.75 × (2/500)) = √0.00075 ≈ 0.02739. z = (0.30 − 0.20)/0.02739 ≈ 3.65 → p-value &lt; 0.001 → hiệu ứng +10 điểm có ý nghĩa thống kê mạnh (nếu đổi thiết kế sang cùng tập task, hãy thay z-test bằng McNemar's test để kiểm tra số lượng regression $c$). Nhưng kết luận dừng ở đây chưa đủ: đây mới là hiệu ứng trên validation set đã dùng trong quá trình chọn candidate. Trước promote phải chạy holdout thứ hai chưa từng dùng trong search — mọi ca holdout đã đạt phải tiếp tục đạt. Nếu muốn khẳng định cải thiện trên holdout, cần thêm phép kiểm đã định trước. Hai tầng kiểm tra khác nhau và đều bắt buộc.
6. Capstone 8 yêu cầu chứng minh "một vòng từ chối promote đúng". Vì sao điều này quan trọng hơn chứng minh một cải thiện thành công?

   Vì giá trị của hệ tự cải thiện nằm ở **hệ kiểm soát**, không ở khả năng đề xuất. Một hệ chỉ chứng minh được cải thiện thành công chưa loại trừ khả năng nó chỉ là một quy trình tối ưu may mắn, không có rào chắn — và một ngày nào đó meta-agent sai (đề xuất thay đổi overfit validation set, hoặc phá security property) thì không ai phát hiện. Vòng "từ chối đúng" chứng minh ba thứ cùng lúc: evaluator độc lập hoạt động (không bị thuyết phục bởi self-assessment), regression gate hoạt động, và approval boundary hoạt động. Đây là khác biệt giữa một automation và một hệ đáng tin: automation làm việc khi mọi thứ đúng; hệ đáng tin *dừng lại* khi mọi thứ sai.

## Nguồn tham khảo

- \[1\] Noah Shinn và cộng sự — "Reflexion: Language Agents with Verbal Reinforcement Learning" (NeurIPS 2023; arXiv preprint arXiv:2303.11366) — <https://arxiv.org/abs/2303.11366>
- \[2\] Aman Madaan và cộng sự — "Self-Refine: Iterative Refinement with Self-Feedback" (NeurIPS 2023; arXiv preprint arXiv:2303.17651) — <https://arxiv.org/abs/2303.17651>
- \[3\] Chengrun Yang và cộng sự — "Large Language Models as Optimizers (OPRO)" (ICLR 2024; arXiv preprint arXiv:2309.03409) — <https://arxiv.org/abs/2309.03409>
- \[4\] Guanzhi Wang và cộng sự — "Voyager: An Open-Ended Embodied Agent with Large Language Models" (arXiv preprint arXiv:2305.16291) — <https://arxiv.org/abs/2305.16291>
- \[5\] Romera-Paredes và cộng sự — "Mathematical discoveries from program search with large language models (FunSearch)" — Nature 625:468–475 — <https://doi.org/10.1038/s41586-023-06924-6> ; AlphaEvolve (DeepMind, 2025, preprint)
- \[6\] "Harnesses That Improve Themselves: A Unifying Framework" (arXiv preprint 2026 — cần xác minh trước khi trích in ấn) — <https://arxiv.org/html/2611.22299>
- \[7\] "RRSI: Regularized Recursive Self-Improvement of Agent Harnesses" (arXiv preprint 2026 — cần xác minh) — <https://arxiv.org/pdf/2609.24972v1>
- \[8\] Krista Opsahl-Ong, Michael J. Ryan, Josh Purtell, David Broman, Christopher Potts, Matei Zaharia, Omar Khattab — "Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs" (EMNLP 2024; arXiv:2406.11695) — <https://arxiv.org/abs/2406.11695> ; DSPy docs — <https://dspy.ai/api/optimizers/MIPROv2/>
- \[9\] Stanford NLP — DSPy ("programming—not prompting") — <https://github.com/stanfordnlp/dspy>
- \[10\] Lin Shi, Chiyu Ma, Wenhua Liang, Xingjian Diao, Weicheng Ma, Soroush Vosoughi — "Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge" (arXiv:2406.07791) — <https://arxiv.org/abs/2406.07791> ; ICLR 2025 "Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge" — <https://proceedings.iclr.cc/paper_files/paper/2025/file/fdca08d371e4b6c031397909e20043bd-Paper-Conference.pdf>
- \[11\] "Benchmark Data Contamination of Large Language Models: A Survey" (arXiv preprint) — <https://arxiv.org/html/2406.04244v1>
- \[12\] Cheng Jianglong — "Metrics & Evaluations — All Variants & Tricks" (Wilson CI cho pass rate) — <https://www.chengjianglong.com/ml/M-Metrics_Evaluations_SOTA_Updated.html>