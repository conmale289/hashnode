---
title: "Chương 7: Agent Tự chủ và Chạy dài hạn (Long-Running Agents)"
seoTitle: "Chương 7: Agent Tự chủ và Chạy dài hạn (Long-Running Agents)"
seoDescription: "Ai cũng làm được agent chạy 5 phút: một vòng lặp tool call, vài file, xong. Khó ở nhịp sống dài. Một agent viết tiểu thuyết phải chạy ba ngày, qua hàng chục…"
datePublished: 2026-12-16T04:31:40.524Z
cuid: cmxpmvg98000202ldfzh83ij1
slug: chuong-7-agent-tu-chu-va-chay-dai-han-long-running-agents
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/32502da8-f1f0-460a-9721-ffb1857f5950.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/32502da8-f1f0-460a-9721-ffb1857f5950.png
tags: llm, ai-agents, autonomous-agents, long-running-tasks

---

> **Trong chương này** Chương trước cho bạn một **đội** agent phối hợp trong một lần chạy. Chương này trả lời câu hỏi khó hơn: làm sao để agent **chạy suốt nhiều giờ, nhiều ngày** — sập giữa chừng, dậy tiếp, không làm lại từ đầu, không đốt tiền vô tội vạ, và biết khi nào phải dừng để hỏi người? Bạn sẽ học planning và điều kiện dừng, persistent state và checkpointing, retry/timeout/scheduling/task queues, durable workflows kiểu artifact-driven, quản lý cost budget, fault tolerance, human-in-the-loop — và hoàn thành capstone 4 và 5 của bộ giáo trình.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Thiết kế **goal-oriented execution**: biến mục tiêu thành plan, phân rã thành task DAG và khai báo **termination conditions** rõ ràng (thành công, thất bại, hết ngân sách, hết thời gian, cần con người).
- Xây **persistent state** và **checkpointing**: quyết định cái gì lưu, lưu khi nào, và khôi phục thế nào sau crash; thực hiện **session handoff / resume / fork** qua nhiều phiên.
- Cấu hình **retry** (có backoff, có idempotency), **timeout** mỗi step và mỗi run, **scheduler** và **task queue** cho khối lượng việc chạy nhiều ngày.
- Triển khai **durable workflow** và **artifact-driven execution**: tiến bộ được ghi thành artifact kiểm chứng được, không phụ thuộc một phiên sống sót.
- Đặt **cost budget** có cap bao trùm subagent, dùng **circuit breaker** và phát hiện vòng lặp chi phí.
- Thiết kế **human-in-the-loop (HITL)** cho run dài: điểm dừng hỏi người, checkpoint của quyết định con người, resume sau khi được duyệt.
- Làm capstone 4 (Long-Running Novel Writing Harness) và capstone 5 (Autonomous AI Research Lab), kèm thử nghiệm phá hỏng: kill giữa run và kiểm tra khôi phục.

## Bài toán: agent chạy 5 phút dễ, chạy 3 ngày khó

Ai cũng làm được agent chạy 5 phút: một vòng lặp tool call, vài file, xong. Khó ở **nhịp sống dài**. Một agent viết tiểu thuyết phải chạy ba ngày, qua hàng chục context window, viết 30 chương. Sẽ có lúc máy restart, mạng đứt, API quá tải, model đi vào vòng lặp lặp đi lặp lại một tool call, hoặc context bị "nhiễm độc" (context poisoning — liên hệ chương 3) khiến nó tự củng cố sai lầm. Nếu mọi thứ chỉ sống trong context window của một phiên, **sự cố giữa chừng = mất toàn bộ công**.

Phép so sánh đời thường: agent ngắn hạn là một nhân viên làm xong việc trong buổi sáng — giữ hết trong đầu không sao. Agent dài hạn là một đội xây dựng công trình ba năm: họ **ghi biên bản mỗi ngày**, **lưu hồ sơ thi công**, ai nghỉ việc thì người kế nhiệm đọc biên bản mà tiếp, và có **người giám sát** quyết định lúc nên ngừng thi công để xin phê duyệt. Chương này chính là thiết kế "hồ sơ thi công" đó.

Số liệu cho thấy rủi ro là thật: nghiên cứu MAST đo thất bại của 7 hệ multi-agent tiên tiến ở mức **41 %–86,7 %**, phần lớn lỗi nằm ở thiết kế hệ thống, không phải model<sup>[8]</sup>. Anthropic nêu rõ agent là hệ thống long-running và stateful nên "restart quá đắt" — bắt buộc có resume-from-failure, retry logic, checkpoints<sup>[1]</sup>. Và giới hạn chi phí phải là rào chắn **deterministic** của harness (`--max-budget-usd`, `--max-turns`), không phải lời dặn trong prompt<sup>[2][3]</sup>.

> **Định nghĩaLong-running agent** (agent chạy dài): agent thực hiện một mục tiêu **trải qua nhiều context window và nhiều phiên thực thi**, trong đó tiến bộ được lưu ra ngoài ngữ cảnh (file, DB, hàng đợi) để mọi sự cố chỉ làm mất một bước, không mất cả hành trình.

## 7.1 Planning, decomposition và termination

### 7.1.1 Goal-oriented execution: từ mục tiêu đến DAG

**Goal-oriented execution** (thực thi hướng mục tiêu) là kiểu chạy trong đó agent được cho **mục tiêu kết quả** ("trả về một tiểu thuyết 30 chương đã qua review") thay vì **chuỗi lệnh từng bước**. Agent tự lập kế hoạch — nhưng harness phải kiểm soát ba thứ model không tự làm được: kế hoạch phải **ghi ra ngoài**, phải có **điều kiện dừng**, và phải có **ngân sách**.

Chương 6 đã dạy **task decomposition** và DAG; ở đây dùng lại đúng cơ chế đó nhưng thêm một khác biệt dài hạn: mỗi node của DAG không chỉ có trạng thái, mà còn có **artifact** — sản phẩm ghi ra đĩa (file plan, chương sách, báo cáo). Trong hệ research của Anthropic, lead researcher lưu plan vào memory *trước khi* spawn subagent vì context có thể bị truncate; cách mạnh hơn là ghi ra filesystem rồi truyền **tham chiếu** thay vì truyền nội dung<sup>[1]</sup>.

![Mục tiêu dài hạn được chia thành đồ thị phụ thuộc và theo dõi theo từng mốc.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/8735c5dd-ae6e-47bc-90ed-7a86fe5fcaf7.png align="center")

**Đọc sơ đồ**: mục tiêu không nằm trong đầu model — nó là file. Kế hoạch là file. Kết quả từng task là artifact. Vòng lặp quay lại **hàng đợi** chứ không quay lại "trí nhớ" — đây là điểm khác biệt quyết định giữa agent chạy được 5 phút và agent chạy được 3 ngày.

### 7.1.2 Termination conditions: năm lối ra của một run dài

**Termination condition** (điều kiện dừng) là tập hợp các mệnh đề, khi đúng bất kỳ mệnh đề nào thì run kết thúc **có kiểm soát**. Một run dài phải có năm lối ra được khai báo trước:

| # | Điều kiện dừng | Biểu hiện | Ai phát hiện |
| --- | --- | --- | --- |
| 1 | **Thành công** | Model xác nhận xong + check (test/validator) pass<sup>[2]</sup> | Harness chạy validator |
| 2 | **Thất bại cố hữu** | Task fail hết số lần retry → dead-letter | Orchestrator |
| 3 | **Hết ngân sách** | Token/tiền vượt cap → `error_max_budget_usd`<sup>[3]</sup> | Harness (deterministic) |
| 4 | **Hết thời gian / lượt** | `error_max_turns` hoặc deadline wall-clock<sup>[3]</sup> | Harness (deterministic) |
| 5 | **Cần con người** | Human gate: PR review, quyết định không tự quyết được | HITL mechanism (mục 7.6) |

Claude Agent SDK có sẵn cặp limit chuẩn: `max_turns` và `max_budget_usd` — run dừng với trạng thái `error_max_turns` hoặc `error_max_budget_usd`, và **có thể resume với limit cao hơn** thay vì làm lại<sup>[3]</sup>. Đây chính là lối ra 3 và 4 được "hàng hoá hoá": bạn không cần tự viết bộ đếm.

> **Hiểu lầm phổ biến** "Nhắc model trong prompt là đừng chạy quá giới hạn là đủ an toàn." Sai. Model là bộ phận **non-deterministic**; giới hạn chi phí và lượt phải do harness ép bằng code<sup>[2][3]</sup>. Prompt chỉ là lớp mềm, có thể bị bỏ qua — nhất là khi model đã rơi vào vòng lặp.

### 7.1.3 Vòng lặp vô hạn: phát hiện và cắt

**Vòng lặp vô hạn** (infinite loop) là hỏng hóc đặc trưng của run dài: agent lặp cùng một tool call, hoặc viết–xóa–viết lại cùng một chương. Ba lớp phòng:

1. **Đếm lượt cứng**: `max_turns` chặn mọi vòng lặp ở cấp độ phiên<sup>[3]</sup>.
2. **Phát hiện lặp theo nội dung**: hash kết quả tool call của N lượt gần nhất; nếu lặp lại (ví dụ 3 lần liên tiếp cùng hash) → coi là kẹt, dừng hoặc đổi chiến lược.
3. **Phát hiện vòng lặp chi phí**: nếu chi phí tăng đều mà artifact không thay đổi (không file mới, không diff mới) → đây là **đốt tiền vô ích**, cắt ngay (mục 7.5).

Khi cắt, đừng vứt bỏ: ghi lại trạng thái, resume với prompt sửa lỗi hoặc human gate. Đó chính là lối "dừng có kiểm soát" mà bảng trên mô tả.

## 7.2 Persistent state và checkpointing

### 7.2.1 State sống ở ngoài context

Nguyên tắc số một của chương 3 được nâng lên cấp hệ thống: **state ngoài context** (persistent state — trạng thái bền vững). Trong run dài, thứ duy nhất đáng tin là đĩa: file plan, file note, JSONL log, DB nhỏ. Anthropic khuyến nghị "outsource to the filesystem" — model đọc lại file khi cần thay vì giữ trong context<sup>[4]</sup>; hệ multi-agent research của họ chốt bài học "summarize completed phases into external memory, spawn fresh subagents with clean contexts on handoff" — tóm tắt giai đoạn đã xong vào bộ nhớ ngoài, rồi khởi động agent mới với context sạch<sup>[1]</sup>.

Ba tầng lưu state, chọn theo độ cần "durable":

| Tầng | Công cụ | Mất khi nào | Dùng cho |
| --- | --- | --- | --- |
| Context window | Context của phiên | Khi compaction/crash | Việc đang làm **ngay bây giờ** |
| File / JSONL | `plan.json`, `state.json`, transcript `.jsonl` | Khi xóa đĩa | Tiến độ, artifact, plan |
| DB / hàng đợi | SQLite, Redis, Temporal, queue | Khi mất hạ tầng | Đa phiên, đa máy, cần truy vấn |

Claude Code làm tầng 2 tự động: transcript phiên được lưu dạng `.jsonl` trên đĩa, nên mọi phiên đều có thể resume<sup>[3]</sup>. Hệ lớn hơn dùng tầng 3 (mục 7.4).

### 7.2.2 Checkpointing: cái gì, khi nào, khôi phục thế nào

**Checkpointing** (điểm kiểm) là ghi trạng thái vào nơi bền vững tại các mốc, để crash sau đó chỉ mất công từ mốc gần nhất. Ba câu hỏi phải trả lời trước khi viết code:

1. **Cái gì lưu?** — Danh sách task và trạng thái; tham chiếu artifact đã xong (không cần copy nội dung); biến quyết định (nhánh đã chọn, model đang dùng); phiên hội thoại đang gắn với task nào.
2. **Lưu khi nào?** — Sau **mỗi bước ghi được kết quả** (write-ahead: ghi xong rồi mới sang bước sau), không phải "thỉnh thoảng". Checkpoint thưa = crash mất nhiều; checkpoint dày = chậm và tốn I/O. Quy tắc thực dụng: mỗi lần artifact mới ra đời hoặc một task chuyển trạng thái → checkpoint.
3. **Khôi phục thế nào?** — Đọc checkpoint → tìm task chưa xong đầu tiên theo thứ tự phụ thuộc → tiếp tục. Bước đã xong **không chạy lại** mà dùng artifact đã ghi.

> **Cách nhớCheckpoint = điểm lưu game.** Không ai lưu sau mỗi nhấn phím (chậm), nhưng cũng không ai đi cả ba map mới lưu (mất mạng là hét). Lưu ngay sau mỗi lần "giết được boss" — tức mỗi artifact được kiểm chứng xong.

### 7.2.3 Session handoff: resume và fork qua nhiều phiên

Chương 2 giới thiệu session lifecycle của một phiên; run dài mở rộng nó thành **session handoff** (bàn giao phiên) — tiến trình được tiếp tục qua nhiều phiên, có thể trên máy khác:

- **Resume**: quay lại phiên cũ theo session ID với toàn bộ lịch sử — dùng để phục hồi từ limit (`error_max_turns`), từ crash, hoặc restart process<sup>[3]</sup>.
- **Fork**: tạo phiên mới **copy** lịch sử cũ; bản gốc không đổi — dùng để thử một hướng khác mà vẫn giữ nhánh gốc<sup>[3]</sup>.

> **Hiểu lầm phổ biến** "Fork cũng copy filesystem." Sai — fork chỉ nhánh **lịch sử hội thoại**. Nếu phiên forked sửa file, thay đổi là thật và mọi phiên cùng thư mục đều thấy. Muốn nhánh cả *file* thì kết hợp fork với checkpoint file riêng hoặc git worktree<sup>[3]</sup>.

> **Ví dụ 7.1 — Durable runner với atomic checkpoint, crash recovery, retry và timeout thật (Python, chạy ngay được)**
>
> Bài toán: một run dài gồm nhiều task có phụ thuộc, chạy trên một máy, có thể bị kill giữa chừng; yêu cầu chạy lại là **tiếp tục đúng chỗ** (tự phục hồi task đang bị kẹt ở trạng thái `running` do crash), file checkpoint không bao giờ bị hỏng giữa chừng, và task fail hết retry thì rời hàng đợi vào dead-letter.
>
> Code dưới đây **tự chạy hoàn chỉnh không cần chuẩn bị trước**: nếu chưa có `plan.json`, script tự tạo kế hoạch mẫu 3 bước, rồi chạy luôn bài thử **mô phỏng crash ở bước 2 → khởi động lại → tự phục hồi và hoàn thành 3/3 bước** mà không chạy lại bước 1. Trong thực tế, bạn chỉ cần thay `fns` bằng lời gọi `claude -p` hoặc API model.
>
> ```python
> """durable_runner.py — Durable runner chuẩn: atomic checkpoint + crash recovery + retry/jitter + timeout thật.
> Chạy trực tiếp: python durable_runner.py"""
> import json, os, random, time
> from concurrent.futures import ThreadPoolExecutor, TimeoutError as FuturesTimeout
> from dataclasses import asdict, dataclass
> from pathlib import Path
>
> PLAN = Path("plan.json")
> STATE = Path("run_state.json")          # checkpoint: trạng thái + kết quả các task
> FAILED = Path("dead_letter.jsonl")      # hàng đợi "thư chết" cho task thất bại cố hữu
>
> @dataclass
> class Task:
>     id: str
>     deps: list[str]
>     status: str = "pending"             # pending -> running -> done | needs_human
>     result: dict | None = None
>     attempts: int = 0
>
> def ensure_sample_plan() -> None:
>     """Tạo plan.json mẫu nếu chưa có để người mới chạy được ngay."""
>     if not PLAN.exists():
>         sample = [
>             {"id": "outline", "deps": []},
>             {"id": "draft_ch1", "deps": ["outline"]},
>             {"id": "review_ch1", "deps": ["draft_ch1"]},
>         ]
>         PLAN.write_text(json.dumps(sample, indent=2, ensure_ascii=False), encoding="utf-8")
>
> def checkpoint(tasks: dict[str, Task]) -> None:
>     """Ghi checkpoint theo kiểu atomic: ghi ra file tạm rồi os.replace().
>     Nếu máy mất điện giữa lúc ghi, run_state.json cũ vẫn nguyên vẹn, không bị hỏng JSON."""
>     tmp = STATE.with_suffix(".tmp")
>     tmp.write_text(
>         json.dumps([asdict(t) for t in tasks.values()], indent=2, ensure_ascii=False),
>         encoding="utf-8",
>     )
>     os.replace(tmp, STATE)
>
> def load(tasks: dict[str, Task]) -> None:
>     """Khôi phục checkpoint nếu có và xử lý deadlock sau crash."""
>     if not STATE.exists():
>         return
>     recovered = False
>     for item in json.loads(STATE.read_text(encoding="utf-8")):
>         t = Task(**item)
>         if t.status == "running":
>             # Task đang dở khi tiến trình bị kill -> đặt lại pending để chạy tiếp
>             print(f"[recovery] Task '{t.id}' bị ngắt khi đang 'running' -> đặt lại 'pending'")
>             t.status = "pending"
>             recovered = True
>         tasks[t.id] = t
>     if recovered:
>         checkpoint(tasks)
>
> def run_step(t: Task, fn, timeout_s: float = 5.0, max_attempts: int = 3) -> dict:
>     """Chạy một bước với timeout thật (ThreadPoolExecutor) và retry có backoff + jitter."""
>     last_err: Exception | None = None
>     for attempt in range(max_attempts):
>         t.attempts += 1
>         executor = ThreadPoolExecutor(max_workers=1)
>         try:
>             future = executor.submit(fn, t)
>             return future.result(timeout=timeout_s)      # ép timeout thật cho cả hàm blocking
>         except FuturesTimeout:
>             last_err = TimeoutError(f"{t.id} vượt timeout {timeout_s}s")
>         except Exception as e:                           # noqa: BLE001 — mọi lỗi tạm thời đều retry
>             last_err = e
>         finally:
>             executor.shutdown(wait=False, cancel_futures=True)
>
>         # Chỉ ngủ backoff giữa các lần thử, KHÔNG ngủ sau lần thất bại cuối cùng
>         if attempt < max_attempts - 1:
>             delay = (2 ** attempt) + random.uniform(0.0, 0.4)   # exponential backoff + jitter
>             time.sleep(delay)
>     assert last_err is not None
>     raise last_err
>
> def execute(tasks: dict[str, Task], fns: dict, timeout_s: float = 5.0) -> None:
>     while True:
>         # Task sẵn sàng: pending và mọi dependency đã done
>         ready = [
>             t for t in tasks.values()
>             if t.status == "pending" and all(tasks[d].status == "done" for d in t.deps)
>         ]
>         if not ready:
>             break                                        # hết việc chạy được
>         for t in ready:
>             t.status = "running"
>             checkpoint(tasks)                            # ghi TRƯỚC khi chạy (write-ahead)
>             try:
>                 t.result = run_step(t, fns[t.id], timeout_s=timeout_s)
>                 t.status = "done"
>             except Exception as e:                       # noqa: BLE001
>                 t.status, t.result = "needs_human", {"error": str(e)}
>                 with FAILED.open("a", encoding="utf-8") as f:
>                     f.write(json.dumps(asdict(t), ensure_ascii=False) + "\n")
>             checkpoint(tasks)                            # ghi SAU khi có kết quả
>             print(f"  {t.id}: {t.status} (attempts={t.attempts})")
>
> def main() -> None:
>     ensure_sample_plan()
>     # --- Pha 1: mô phỏng chạy tới giữa 'draft_ch1' thì bị crash đột ngột ---
>     STATE.unlink(missing_ok=True)
>     tasks = {t["id"]: Task(**t) for t in json.loads(PLAN.read_text(encoding="utf-8"))}
>     print("=== Pha 1: Chạy bình thường rồi mô phỏng crash ở draft_ch1 ===")
>     tasks["outline"].status, tasks["outline"].result, tasks["outline"].attempts = "done", {"ok": True}, 1
>     tasks["draft_ch1"].status, tasks["draft_ch1"].attempts = "running", 1
>     checkpoint(tasks)                                    # trạng thái còn lại trên đĩa sau khi bị kill -9
>     print("  outline: done | draft_ch1: bị kill khi đang running!")
>
>     # --- Pha 2: Khởi động lại tiến trình mới, đọc checkpoint và chạy tiếp ---
>     print("\n=== Pha 2: Khởi động lại và resume từ checkpoint ===")
>     tasks2 = {t["id"]: Task(**t) for t in json.loads(PLAN.read_text(encoding="utf-8"))}
>     load(tasks2)                                         # tự phục hồi draft_ch1 từ running -> pending
>     fns = {tid: (lambda task, tid=tid: {"artifact": f"{tid}.md"}) for tid in tasks2}
>     execute(tasks2, fns)
>     done = sum(t.status == "done" for t in tasks2.values())
>     print(f"Hoàn thành {done}/{len(tasks2)} (outline KHÔNG phải chạy lại).")
>
> if __name__ == "__main__":
>     main()
> ```
>
> **Đọc code — bốn điểm then chốt cho người mới:**
>
> - **Atomic checkpoint bằng** `os.replace()`: không ghi đè thẳng vào `run_state.json`. Nếu máy sập giữa chừng khi đang ghi file, `run_state.json` gốc vẫn lành lặn — file `.tmp` dở dang bị bỏ qua.
> - **Phục hồi deadlock khi** `load()`: khi crash xảy ra ngay lúc task đang ở trạng thái `running`, nếu không chuyển lại thành `pending`, lần chạy sau sẽ thấy không có task nào `pending` và đứng im mãi mãi. Đoạn `if t.status == "running"` giải quyết triệt để lỗi này.
> - **Timeout thật + backoff có jitter**: `ThreadPoolExecutor` + `future.result(timeout=...)` ngắt được cả những hàm bị treo (blocking I/O); giữa các lần retry chờ `2^attempt + jitter` giây để tránh nhiều worker cùng thức dậy một lúc, và không ngủ thừa sau lần thất bại cuối.
> - **Dead-letter an toàn**: dùng `with FAILED.open("a", encoding="utf-8") as f:` để đóng file sạch sẽ; task fail hết retry chuyển sang `needs_human` và rời vòng lặp chính, không làm treo các nhánh độc lập khác.

Hai dòng `checkpoint(tasks)` quanh mỗi bước kết hợp bước khôi phục `running → pending` khi khởi động lại là toàn bộ bí quyết **durable**: ghi trạng thái `running` *trước* khi chạy (write-ahead), ghi kết quả *sau* khi xong. Kill script ở bất kỳ đâu rồi chạy lại — nó tự nhận diện task dang dở, chạy tiếp đúng chỗ, và không làm lại task `done`.

**Thử với số**: DAG 8 task, mỗi task 2 phút (tổng 16 phút), script crash ở phút 9 (giữa task thứ 5). Không checkpoint: mất cả 9 phút, chạy lại từ đầu — và nếu mỗi lần chạy dài thêm, crash càng muộn càng tốn. Với checkpoint: 4 task đầu đã `done` (8 phút công được giữ nguyên), chỉ mất duy nhất 1 phút của task thứ 5 đang dở.

## 7.3 Retry, timeout, scheduling và task queues

### 7.3.1 Retry với backoff — và điều kiện tiên quyết là idempotency

**Retry** (thử lại) chỉ an toàn khi bước bị lặp lại không gây hại — đó là **idempotency** (tính đẳng: chạy N lần cho cùng kết quả như chạy 1 lần), đã dạy ở chương 5. Gửi một API call tạo hóa đơn hai lần = hai hóa đơn → không idempotent → phải kèm idempotency key. Với agent, các bước đọc/ghi file có idempotent tự nhiên; các bước gọi API thanh toán, gửi email thì **phải** thiết kế idempotent trước khi bật retry.

Chính sách retry chuẩn (Temporal gọi là **Retry Policy**): exponential backoff — chờ 1s, 2s, 4s… giữa các lần — có giới hạn số lần và có jitter (nhiễu ngẫu nhiên nhỏ vào khoảng chờ để nhiều worker không dậy đồng loạt)<sup>[5]</sup>. Sau khi hết số lần, task rơi vào **dead-letter** (thư chết) — nơi chứa task thất bại để người hoặc agent khác xem sau, như đã thấy trong Ví dụ 7.1.

### 7.3.2 Timeout: hai cấp

**Timeout** (hạn chót) phải đặt ở **hai cấp** vì chúng chống hai lỗi khác nhau:

- **Timeout mỗi step** (10–120 giây): chống một tool call treo vĩnh viễn. Không có nó, một lệnh mạng chờ 10 phút là cả run đứng.
- **Timeout mỗi run** (deadline wall-clock hoặc `max_turns`): chống tổng thời gian phình vô hạn. SDK chuẩn của Claude có sẵn cặp này; khi dừng vì limit, trạng thái rõ ràng và resume được<sup>[3]</sup>.

Bảng cấu hình mẫu cho một run batch nhiều file (tham chiếu cách Anthropic khuyến nghị chạy headless `claude -p` cho từng file trong vòng lặp shell<sup>[2]</sup>):

| Tham số | Giá trị mẫu | Vì sao |
| --- | --- | --- |
| Timeout mỗi step | 60 s | Tool call bình thường &lt; 10 s; 60 s là đệm 6× |
| Timeout mỗi file (run con) | `--max-turns 20` | File khó hết lượt → dừng có kiểm soát, batch không treo<sup>[2]</sup> |
| Retry | 3 lần, backoff 1/2/4 s, jitter ±20 % | Đủ cho lỗi tạm thời (rate limit, mạng); không đốt quá 3× chi phí một bước |
| Ngân sách mỗi run con | `--max-budget-usd 2` | Một file "điên" không được đốt quá 2 USD |
| Ngân sách toàn batch | 100 USD cap, kiểm mỗi task | File đắt nhất không quyết định hóa đơn cả lô |
| Dead-letter | File JSONL + thông báo | Task fail 3 lần rời hàng đợi, người xem sau |

### 7.3.3 Scheduler và task queue

**Scheduler** (bộ lập lịch) quyết định *khi nào* việc bắt đầu: chạy định kỳ (cron — ví dụ mỗi đêm chạy lô tổng hợp), chạy theo sự kiện (file mới xuất hiện), hoặc chạy ngay khi có worker rảnh. **Task queue** (hàng đợi việc) là nơi chứa việc *chưa làm xong*, độc lập với worker. Hai câu quan trọng nhất khi chọn queue:

1. **Ai giữ trạng thái job?** Queue là chỗ đạt "durable" — hàng đợi giữ trạng thái, worker chết thì khi hồi phục việc vẫn hoàn tất<sup>[2]</sup>. Một vòng lặp shell `for file in $(cat files.txt); do claude -p ... ; done` là queue thô nhất có thể<sup>[2]</sup>; Redis/DB là mức giữa; Temporal là mức đầy đủ nhất.
2. **Có ưu tiên không?** **Priority queue** (hàng đợi ưu tiên) cần khi ngân sách có thể cạn giữa chừng — việc giá trị cao phải chạy trước, việc "nice to have" chịu nguy cơ bị cắt.

![Scheduler đưa task vào hàng đợi, worker xử lý rồi gửi kết quả về bộ tổng hợp.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/c0ab6efb-175d-4236-9db8-4f084b251f33.png align="center")

**Đọc sơ đồ**: worker 3 chết không làm mất việc của nó — job vẫn nằm trong queue; khi worker sống lại (hoặc worker khác nhặt job), retry policy lo phần còn lại. Chỉ job hết retry mới đi vào dead-letter.

## 7.4 Durable workflows và artifact-driven execution

### 7.4.1 Durable workflow: ghi xuống trước, sang bước sau

**Durable workflow** (quy trình bền vững) là workflow mà **mỗi bước ghi kết quả xuống nơi bền vững trước khi sang bước sau**. Cơ chế chuẩn công nghiệp là **durable execution** kiểu Temporal: lưu event history dạng append-only; khi crash, một worker khác **replay** (chạy lại) event history để dựng lại trạng thái — biến local, vị trí code — rồi tiếp tục từ đúng chỗ; các bước đã xong **không chạy lại** mà dùng kết quả đã ghi<sup>[5]</sup>.

Điều kiện tiên quyết dễ bị bỏ qua: **code workflow phải deterministic** — không dùng giờ hệ thống, số ngẫu nhiên, thread trực tiếp trong thân workflow — vì replay phải dựng lại *đúng* cùng trạng thái; nếu không deterministic, lỗi được coi là bug của code workflow<sup>[5]</sup>. Phép so sánh đời thường: biên bản cuộc họp phải là thứ có thể "đọc lại" để biết đến đâu, đừng làm lại phần đã xong — nhưng biên bản chỉ dùng được nếu mỗi dòng ghi lại *kết quả*, không ghi lại "trời hôm đó thế nào".

### 7.4.2 Artifact-driven execution: hợp đồng giữa các phiên

**Artifact-driven execution** là kỷ luật mạnh hơn: mọi kết quả trung gian đều là **artifact** — file có cấu trúc, có thể kiểm chứng được (report, diff, chương sách, JSON plan) — và giai đoạn sau **đọc artifact**, không đọc lại cuộc hội thoại. Trong hệ research của Anthropic, các agent trao đổi bằng tóm tắt qua orchestrator có nguy cơ "game of telephone"; cách được khuyến nghị là ghi artifact ra filesystem rồi chỉ truyền **tham chiếu nhẹ**<sup>[1]</sup>. Trong Claude Code chạy headless, prompt yêu cầu trả lời gọn "OK or FAIL" còn toàn bộ nội dung thật nằm trong file — phiên sau đọc file, phiên trước để lại gì thì đọc nấy<sup>[2]</sup>.

![Phiên sau đọc artifact bền vững để tiếp tục từ điểm đã xác nhận.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/f2c88e5a-895d-4f17-9e6c-1cf40030d620.png align="center")

**Đọc sơ đồ**: run crash sau bước 2 — không sao, artifact `ch01.md..ch30.md` vẫn nằm trên đĩa. Phiên mới đọc artifact gần nhất, thấy bước 1–2 đã xong (validator đã pass), chạy tiếp bước 3. Artifact chính là **hợp đồng kiểm chứng được giữa các phiên**: bất kỳ phiên nào, bất kỳ máy nào đọc đúng artifact đều biết chính xác công đã đến đâu.

### 7.4.3 Incremental progress qua nhiều context window: kỹ thuật re-anchor

Khi một mục tiêu dài hơn một context window, tiến bộ phải **truyền qua nhiều cửa sổ ngữ cảnh**. Kỹ thuật chuẩn, gọi ở đây là **re-anchor** (neo lại):

1. **Ghi giai đoạn xong ra ngoài trước khi context đầy**: tóm tắt kết quả giai đoạn thành file (Anthropic: "summarize completed phases into external memory")<sup>[1]</sup>.
2. **Khởi động phiên mới với context sạch**: phiên mới đọc file *mục tiêu* + file *trạng thái* + *artifact gần nhất* — chỉ những thứ cần, không đọc lại lịch sử cũ (chống context pollution, chương 3).
3. **Kiểm chứng rồi mới neo**: phiên mới xác nhận artifact khớp với trạng thái khai báo (ví dụ đếm chương, chạy validator) trước khi tin checkpoint.

Re-anchor chính là phiên bản chủ động của compaction: thay vì nén hội thoại cũ (mất chi tiết), ta **tái cấu trúc** điểm khởi đầu từ artifact thật. Đây là kỹ thuật capstone 4 và 5 dựa vào.

## 7.5 Cost budget và fault tolerance

### 7.5.1 Ngân sách theo run, bao trùm subagent

**Cost budget** (ngân sách chi phí) của run dài phải trả lời ba câu: ngân sách *gì* (token, USD, giờ wall-clock), *cấp nào* (mỗi step, mỗi task, mỗi run, cả dự án), và *bao trùm ai* — cap của orchestrator phải **bao gồm cả chi phí subagent nó spawn**, nếu không một subagent điên có thể vượt cap tổng. SDK của Claude có cap tích hợp sẵn (`max_budget_usd`, `error_max_budget_usd`)<sup>[3]</sup>; khi tự viết harness, hãy đếm token ở model adapter (chương 2) và kiểm trước mỗi lần gọi.

Số liệu đáng nhớ: multi-agent tiêu ~**15× token** so với chat đơn, và token usage giải thích ~80 % variance hiệu năng<sup>[1]</sup> — nghĩa là quản lý chi phí không phải tối ưu phụ mà là **điều khiển chính** của hệ thống dài hạn.

### 7.5.2 Vòng lặp chi phí, circuit breaker, fault tolerance

Hỏng hóc đặc trưng của run dài là **vòng lặp chi phí**: agent lặp tool call vô ích, artifact không đổi, tiền chảy đều. Ba biện pháp phòng vệ, xếp từ mềm tới cứng:

1. **Đo đốt tiền vô ích**: so chi phí gia tăng với "tiến bộ thật" (số artifact mới, số diff). Nếu 30 phút vừa qua tiêu 5 USD mà đĩa không đổi → báo động.
2. **Circuit breaker** (cầu chì): khi tốc độ tiêu vượt ngưỡng (ví dụ 2× trung bình) hoặc artifact đứng yên quá X phút → cắt run, giữ checkpoint, chuyển sang retry có backoff hoặc human gate.
3. **Dead agent detection**: heartbeat — mỗi worker ghi timestamp mỗi N phút; orchestrator thấy worker quá hạn heartbeat thì coi như chết, thu hồi job về queue (đây cũng là cách hệ phân tán chung phát hiện máy chết).

![Hình 7.1: Chi phí lũy tiến theo thời gian của một run dài. Đường đỏ là run không có budget cap: sau giờ 24, context poisoning đẩy agent vào vòng lặp chi phí, tổng chi phí tăng gần tuyến tính. Đường xanh là run có budget cap 40 USD và circuit breaker: run bị cắt khi chạm ngưỡng (khoảng giờ 45), chênh lệch hai đường ở nửa sau chính là chi phí lãng phí được tránh. Số liệu minh họa.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/32502da8-f1f0-460a-9721-ffb1857f5950.png align="center")

Hình 7.1 minh họa bằng số: cùng một run, phần "khoẻ" trước giờ 24 tiêu nhau như nhau (~9 USD); sự cố xảy ra, và chỉ trong 27 giờ cuối (từ giờ 45 đến giờ 72) run không kiểm soát đã tiêu thêm khoảng 40 USD so với run có cap (vọt lên ~80,5 USD thay vì dừng ở ngưỡng 40 USD) — toàn bộ là tiền đốt vào vòng lặp vô ích. **Budget cap không làm run xong nhanh hơn, nó làm run không thể trở thành lỗ hổng chi phí.**

**Fault tolerance** (chịu lỗi) tổng hợp tất cả các lớp trên thành một câu: *sự cố nào cũng chỉ mất một bước, không mất hành trình*. Bảng báo động và hành động:

| Dấu hiệu | Nguyên nhân thường gặp | Hành động |
| --- | --- | --- |
| Tiêu tiền tăng đều, artifact đứng yên | Vòng lặp tool call, context poisoning | Circuit breaker cắt → resume với prompt sửa lỗi |
| Worker mất heartbeat | Crash, OOM, mạng đứt | Thu hồi job về queue, retry trên worker khác |
| Cùng một task fail hết retry | Lỗi cố hữu (tool thiếu, dữ liệu xấu) | Dead-letter, đánh dấu blocked, tiếp tục việc khác |
| Run vượt deadline wall-clock | Phân rã sai (task quá to), model chậm | Dừng có kiểm soát; tách nhỏ task, resume |
| Output ngày càng lệch lạc so với plan | Context drift (chương 3) | Re-anchor từ artifact + plan, phiên mới |

## 7.6 Human intervention (HITL) cho run dài

**Human-in-the-loop** (HITL — người trong vòng) là các **điểm dừng có chủ đích** nơi run tạm ngừng để con người duyệt, sau đó resume. Run dài *bắt buộc* có HITL vì ba lý do: (1) có những quyết định không nên tự động hóa (xuất bản, chi tiêu lớn, xoá dữ liệu); (2) tích lũy lỗi qua nhiều ngày cần ai đó "chốt chặn" định kỳ; (3) rào chắn an toàn cuối cùng phải là người, không phải model — permission modes và approval policy (Claude Code: permission modes, allowlist; Codex CLI: sandbox `read-only|workspace-write|danger-full-access` + approval `on-request|never`) là lớp dưới, human gate là lớp trên<sup>[6][7]</sup>.

Thiết kế HITL cho run dài có ba phần:

- **Điểm dừng**: khai báo trước trong plan — "sau khi 30 chương draft xong, dừng chờ duyệt". Điểm dừng gắn với **sự kiện** (artifact ra đời) chứ không phải mốc giờ, để crash–resume không làm mất điểm dừng.
- **Checkpoint của quyết định con người**: khi người duyệt, kết quả duyệt (approve / sửa / từ chối + lý do) được ghi thành artifact JSON như mọi artifact khác — để khi run resume sau 2 ngày, nó *đọc lại quyết định* chứ không hỏi lại người lần thứ hai (người đã duyệt cái gì thì đừng hỏi lại).
- **Resume sau duyệt**: phiên mới đọc checkpoint + quyết định người, tiếp tục từ đúng chỗ — đúng cơ chế resume đã học ở 7.2.

Cách đặt điểm dừng ảnh hưởng trực tiếp tới độ an toàn khi chạy tự động: preset `--yolo` của Codex (không hỏi, không sandbox) chỉ nên dùng trong môi trường đã được hardening bên ngoài<sup>[7]</sup>; run dài trên máy làm việc thật luôn giữ ít nhất một human gate trước các thao tác phá huỷ hoặc xuất bản.

> **Cách nhớHITL = trạm thu phí, không phải rào chắn đường.** Trạm đặt ở nơi có giá trị đi qua (đầu tư lớn, kết quả quan trọng), mở nhanh khi xe hợp lệ, và mọi lượt qua trạm đều được ghi. Rào chắn đường (deny rule, sandbox) là lớp khác — chặn tuyệt đối, không ai qua được.

## 7.7 Capstone 4 và 5: Long-Running Novel Writing Harness + Autonomous AI Research Lab

Hai capstone dưới đây không chỉ là đề bài trên giấy — bạn có ngay **bản thiết kế thực hành** (schema `plan.json`, code Python chạy được cho `BudgetCircuitBreaker` + re-anchor + HITL gate, và tiêu chí nghiệm thu) để dựng lên từ `durable_runner.py` ở Ví dụ 7.1.

### 7.7.1 Capstone 4 — Long-Running Novel Writing Harness

**Yêu cầu**: viết một tiểu thuyết 30 chương trong 3 ngày, mỗi chương ≥ 2.000 từ, qua nhiều phiên, chịu được crash, tổng chi phí ≤ 50 USD.

**Kiến trúc** — kết hợp mọi cơ chế của chương:

| Thành phần | Thiết kế |
| --- | --- |
| Planning | Goal `novel-goal.md` → `plan.json`: DAG 30 node "viết chương" + node re-anchor mỗi 5 chương + node review/revise; mỗi node có acceptance criteria rõ ràng |
| Persistent state | `run_state.json` (trạng thái task, ghi atomic), `outline.json`, `story-state.md`, từng `chapters/chNN.md`, `approvals/*.json` |
| Artifact-driven | Chương là artifact; reviewer đọc file chương, không đọc hội thoại người viết |
| Durable workflow | Ghi chương → validator (đếm từ ≥ 2.000 + rubric pass) → mới đánh dấu `done` |
| Retry/timeout | Mỗi chương `max_turns 30`, budget 1.5 USD, timeout step 60 s, retry 2 lần |
| Cost budget | Cap tổng 50 USD kiểm mỗi task; cap bao trùm cả writer lẫn reviewer |
| HITL | Gate 1: duyệt `outline.json` trước khi viết; Gate 2: duyệt bản sau revise trước khi "xuất bản" |
| Re-anchor | Sau mỗi 5 chương: tóm tắt tiến trình cốt truyện ra `story-state.md`; phiên mới đọc goal + story-state + chương gần nhất |

**1\. Schema** `plan.json` **mẫu cho Capstone 4** (rút gọn 2 chương đầu + các mốc gate/re-anchor để bạn nhân bản ra 30 chương):

```json
{
  "project": "novel-30-chapters",
  "max_budget_usd": 50.0,
  "tasks": [
    {
      "id": "outline",
      "type": "generate",
      "deps": [],
      "artifact": "outline.json",
      "budget_usd": 1.0,
      "validator": {"required_keys": ["title", "characters", "chapters"]}
    },
    {
      "id": "gate_outline",
      "type": "hitl_gate",
      "deps": ["outline"],
      "artifact": "approvals/gate_outline.json",
      "prompt_for_human": "Duyệt outline.json trước khi viết 30 chương?"
    },
    {
      "id": "write_ch01",
      "type": "write_chapter",
      "deps": ["gate_outline"],
      "artifact": "chapters/ch01.md",
      "budget_usd": 1.5,
      "validator": {"min_words": 2000}
    },
    {
      "id": "reanchor_05",
      "type": "reanchor",
      "deps": ["write_ch05"],
      "artifact": "story-state.md",
      "budget_usd": 0.5
    }
  ]
}
```

**2\. Khối lõi chạy được:** `BudgetCircuitBreaker` **\+ Re-anchor + HITL Gate** (gắn trực tiếp vào vòng lặp của `durable_runner.py`):

```python
"""capstone_guards.py — BudgetCircuitBreaker, Re-anchor và HITL gate lưu artifact.
Chạy trực tiếp: python capstone_guards.py"""
import json
from dataclasses import dataclass
from pathlib import Path

@dataclass
class BudgetCircuitBreaker:
    max_budget_usd: float = 50.0
    max_stall_usd: float = 3.0        # tiêu >= 3 USD mà không có artifact mới -> cắt loop
    spent_usd: float = 0.0
    spent_since_progress: float = 0.0

    def record(self, cost_usd: float, new_artifacts: int) -> None:
        """Ghi nhận chi phí (bao gồm cả subagent) và kiểm tra 2 cầu chì."""
        self.spent_usd += cost_usd
        self.spent_since_progress = 0.0 if new_artifacts > 0 else self.spent_since_progress + cost_usd
        if self.spent_usd > self.max_budget_usd:
            raise RuntimeError(f"error_max_budget_usd: {self.spent_usd:.2f} > {self.max_budget_usd:.2f}")
        if self.spent_since_progress >= self.max_stall_usd:
            raise RuntimeError(f"circuit_breaker: đốt {self.spent_since_progress:.2f} USD mà 0 artifact mới")

def build_reanchor_prompt(goal_path: Path, state_path: Path, last_chapter: Path) -> str:
    """Tạo context sạch cho phiên mới từ artifact thật, không đọc lại chat cũ."""
    return (
        f"## MỤC TIÊU\n{goal_path.read_text(encoding='utf-8')}\n\n"
        f"## TRẠNG THÁI CỐT TRUYỆN\n{state_path.read_text(encoding='utf-8')}\n\n"
        f"## CHƯƠNG GẦN NHẤT\n{last_chapter.read_text(encoding='utf-8')[:1500]}"
    )

def require_human_gate(gate_file: Path, question: str, auto_decision: str | None = None,
                       *, run_id: str, artifact: bytes) -> dict:
    import hashlib
    scope = {"run": run_id, "step": gate_file.name, "question": question,
             "sha256": hashlib.sha256(artifact).hexdigest()}
    if gate_file.exists():
        record = json.loads(gate_file.read_text(encoding="utf-8"))
        if record.get("scope") != scope or record.get("decision") != "approve":
            raise RuntimeError("Chưa có phê duyệt phù hợp với phiên bản này")
        return record
    decision = auto_decision or input(f"[HITL] {question} (approve/reject): ").strip().lower()
    record = {"scope": scope, "decision": decision}
    gate_file.parent.mkdir(parents=True, exist_ok=True)
    with gate_file.open("x", encoding="utf-8") as f:
        json.dump(record, f, ensure_ascii=False)
    if decision != "approve":
        raise RuntimeError(f"HITL từ chối tại {gate_file.name}")
    return record

if __name__ == "__main__":
    cb = BudgetCircuitBreaker(max_budget_usd=50.0, max_stall_usd=3.0)
    cb.record(cost_usd=1.2, new_artifacts=1)        # viết xong ch01 -> reset bộ đếm stall
    cb.record(cost_usd=1.4, new_artifacts=0)        # thử lỗi lần 1 -> chưa cắt
    try:
        cb.record(cost_usd=1.8, new_artifacts=0)    # tổng stall = 3.2 USD -> cầu chì nổ!
    except RuntimeError as err:
        print("Cầu chì hoạt động:", err)

    import tempfile
    demo = tempfile.TemporaryDirectory()
    gate = Path(demo.name) / "gate_outline.json"
    scope = dict(run_id="demo-1", artifact=b"outline-v1")
    print("Lần 1 (ghi quyết định):", require_human_gate(gate, "Duyệt outline?", auto_decision="approve", **scope))
    print("Lần 2 (resume đọc lại, không hỏi):", require_human_gate(gate, "Duyệt outline?", **scope))
```

`auto_decision` chỉ phục vụ test. Trong hệ thật, lưu quyết định ở nơi worker không được sửa, gắn danh tính người duyệt và kiểm tra hash ngay trước khi thực hiện. Khi đổi bản thảo, tạo lượt duyệt mới và giữ bản ghi cũ. Nếu bản ghi hỏng hoặc bị từ chối, dừng quy trình.

**3\. Tiêu chí nghiệm thu (Acceptance Criteria) & thử nghiệm phá hỏng bắt buộc:**

- **Đủ sản lượng & chất lượng**: đủ 30 file `chapters/ch01.md`..`ch30.md`, mỗi file ≥ 2.000 từ, `story-state.md` cập nhật đúng sau mỗi 5 chương.
- **Đúng ngân sách**: tổng chi phí (writer + reviewer + re-anchor) ≤ 50 USD; nếu giả lập vòng lặp 0 artifact thì `BudgetCircuitBreaker` ngắt trước khi đốt quá 3 USD.
- **Thử nghiệm phá hỏng (bắt buộc)**: khi chương 12 đang viết, `kill -9` tiến trình. Chạy lại và kiểm tra 3 điều: (a) chương 1–11 **không** bị viết lại; (b) `load()` nhận diện chương 12 ở trạng thái `running` → đặt lại `pending` và viết tiếp; (c) quyết định ở `approvals/gate_outline.json` được đọc lại, không hỏi người dùng lần hai.

### 7.7.2 Capstone 5 — Autonomous AI Research Lab

**Yêu cầu**: hệ tự đặt giả thuyết nghiên cứu → tìm tài liệu → chạy phân tích/kiểm chứng → viết báo cáo, chạy nhiều ngày, có checkpoint và HITL gate trước khi một giả thuyết được "công bố" vào thư viện kiến thức.

**Kiến trúc**: mô phỏng đúng pattern orchestrator-worker của Anthropic<sup>[1]</sup> nhưng thay phím "chạy một lần" bằng vòng đời nhiều ngày:

![Phòng nghiên cứu tự động chia nhánh tìm nguồn, kiểm chứng và tổng hợp kết quả.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/e1f825a8-dcb2-44a5-95b1-d99e59433d5a.png align="center")

**Đọc sơ đồ**: đây là state machine của **cả run dài**. Trạng thái `paused` là điểm khác biệt của hệ dài hạn: run không chết khi hết budget — nó *ngủ*, và dậy khi người thao tác resume với limit cao hơn<sup>[3]</sup>. `human_gate` là nơi giả thuyết chờ duyệt trước khi ghi vào thư viện — quyết định duyệt được lưu thành artifact (`approvals/hyp-NN.json`), không hỏi lại.

**Schema artifact của một giả thuyết (**`hypotheses/hyp-01.json`**)**: mỗi giả thuyết chỉ được chuyển sang `human_gate` khi có đủ bằng chứng và vượt qua bước kiểm chứng độc lập:

```json
{
  "id": "hyp-01",
  "claim": "Thêm verification step độc lập giảm lỗi hệ multi-agent",
  "sources": ["https://arxiv.org/abs/2503.13657"],
  "verification_status": "passed",
  "verifier_notes": "MAST, phụ lục H: +15,6% trên ChatDev với ProgramDev khi thêm bước xác minh mục tiêu",
  "cost_usd": 2.40,
  "ready_for_human_gate": true
}
```

Về đánh giá chất lượng: thêm một **verification step** độc lập (agent review kết quả trước khi gate) đã được đo là tăng +15,6 % tỉ lệ thành công trên hệ MAST khảo sát<sup>[8]</sup> — đáng giá hơn nhiều việc thêm agent sinh nội dung. Chi phí research lab chạy 3 ngày nên được đo theo hai trục: USD/ngày (tránh vòng lặp chi phí) và số giả thuyết được duyệt/ngày (tiến bộ thật), không phải số token đã tiêu.

**Tiêu chí nghiệm thu & thử nghiệm phá hỏng bắt buộc**:

- Mọi giả thuyết công bố đều có `verification_status == "passed"`, đủ link nguồn kiểm chứng được, và có file duyệt tương ứng trong `approvals/`.
- Tổng chi phí (bao gồm mọi subagent tìm kiếm và kiểm chứng) nằm trong cap ngày/tuần; `BudgetCircuitBreaker` cắt ngay nếu quá ngưỡng USD/giả thuyết mà không tạo ra artifact mới.
- **Test phá hỏng**: giữa ngày 2, tắt toàn bộ process. Ngày 3 khởi động lại — lab phải tự phục hồi task đang `running`, tiếp tục từ checkpoint, các giả thuyết đã duyệt không bị hỏi duyệt lại, và báo cáo cuối liệt kê đúng những gì đã hoàn thành.

## Tóm tắt

- Run dài khác run ngắn ở một nguyên tắc duy nhất: **tiến bộ sống ở đĩa, không sống trong context**. Mọi cơ chế của chương đều phục tùng nguyên tắc này.
- Goal-oriented execution = goal file → plan (DAG) → termination conditions năm lối ra (thành công, thất bại, hết ngân sách, hết thời gian, cần người); limit phải là control deterministic của harness, không phải lời dặn trong prompt.
- Checkpointing: lưu trạng thái + tham chiếu artifact sau mỗi bước có kết quả; resume tiếp tục từ task dang dở; fork thử nhánh khác (fork chỉ copy hội thoại, không copy file).
- Retry cần idempotency, dùng exponential backoff có jitter; timeout đặt hai cấp (step và run); scheduler + task queue durable giúp worker chết không làm mất việc.
- Durable workflow ghi xuống trước, sang bước sau; artifact-driven execution biến kết quả trung gian thành hợp đồng kiểm chứng được giữa các phiên; re-anchor truyền tiến bộ qua nhiều context window.
- Cost budget phải bao trùm subagent; circuit breaker cắt vòng lặp chi phí; heartbeat phát hiện dead agent; fault tolerance = sự cố nào cũng chỉ mất một bước.
- HITL là trạm thu phí có ghi sổ: điểm dừng gắn sự kiện, quyết định người được lưu thành artifact, resume đọc lại quyết định thay vì hỏi lại.
- Capstone 4 (tiểu thuyết 30 chương) và capstone 5 (research lab) là hai bài kiểm tra tổng hợp — test phá hỏng "kill giữa run" là phần bắt buộc của cả hai.

| Khái niệm | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| Goal-oriented execution | Chạy theo mục tiêu kết quả, tự lập kế hoạch | "30 chương đã duyệt" thay vì từng bước lệnh |
| Termination condition | Điều kiện dừng khai báo trước | `error_max_turns`, `error_max_budget_usd`<sup>[3]</sup> |
| Persistent state | Trạng thái ngoài context, trên đĩa | `run_state.json`, transcript `.jsonl`<sup>[3]</sup> |
| Checkpoint | Điểm lưu để crash chỉ mất một bước | Checkpoint trước/sau mỗi task (Ví dụ 7.1) |
| Session handoff | Resume/fork qua nhiều phiên | Resume từ `error_max_turns` với limit cao hơn<sup>[3]</sup> |
| Retry + backoff | Thử lại chờ tăng dần, cần idempotency | 3 lần, 1/2/4 s, jitter |
| Task queue | Hàng đợi durable, worker chết việc còn | Vòng lặp `claude -p` theo file<sup>[2]</sup> → Redis → Temporal |
| Durable execution | Ghi event history, replay khi crash | Temporal: activity xong không chạy lại<sup>[5]</sup> |
| Artifact-driven | Kết quả trung gian là file kiểm chứng được | `ch12.md` + validator pass |
| Circuit breaker | Cắt run khi tiêu vượt ngưỡng | Tiêu 2× trung bình mà artifact đứng yên |
| Human gate | Điểm dừng chờ duyệt, quyết định lưu thành artifact | Duyệt outline trước khi viết |

## Tự kiểm tra

1. Workflow của bạn có 10 bước, crash ở bước 7. Với durable execution kiểu Temporal, bao nhiêu bước chạy lại khi có worker mới, và điều kiện nào để điều đó xảy ra?

   **0 bước chạy lại.** Replay dựng lại trạng thái từ event history: các bước 1–6 dùng kết quả đã ghi, worker mới tiếp tục từ bước 7 (được retry theo Retry Policy với exponential backoff)<sup>[5]</sup>. Điều kiện tiên quyết: code workflow phải **deterministic** — không dùng giờ hệ thống hay số ngẫu nhiên trực tiếp, vì replay phải dựng lại đúng cùng trạng thái; vi phạm được coi là bug của code workflow<sup>[5]</sup>.
2. Trong Ví dụ 7.1, tại sao phải gọi `checkpoint(tasks)` **trước** khi chạy task (đánh dấu `running`) chứ không chỉ sau khi xong?

   Vì crash có thể xảy ra **giữa** task. Nếu chỉ checkpoint sau khi xong, một task bị kill giữa chừng vẫn còn trạng thái `pending` trong checkpoint — lần chạy sau sẽ làm lại nó từ đầu, có thể ghi đè nửa công việc dang dở. Với checkpoint trước (trạng thái `running`), lần chạy sau biết task này **dang dở** và xử lý rõ ràng: chạy lại một bước idempotent, hoặc kiểm tra artifact dở của nó. Đây là nguyên tắc write-ahead của durable workflow: ghi ý định xuống trước, ghi kết quả xuống sau<sup>[5]</sup>.
3. Agent của bạn tiêu đều 0,5 USD mỗi giờ trong 20 giờ, rồi từ giờ 21 bắt đầu tiêu 2 USD mỗi giờ mà không có artifact mới nào xuất hiện. Chẩn đoán gì, và harness nên làm gì ngay?

   Chẩn đoán: **vòng lặp chi phí** — rất có thể do context poisoning (lỗi được lặp lại tham chiếu, chương 3) hoặc tool call lặp vô ích; bằng chứng là chi phí tăng trong khi tiến bộ thật (số artifact mới) bằng 0. Hành động: **circuit breaker cắt run ngay**, giữ checkpoint, kiểm tra hash kết quả tool call của các lượt gần nhất để xác nhận lặp; sau đó resume với prompt sửa lỗi hoặc đẩy sang human gate. Nếu không cắt, theo Hình 7.1, chỉ riêng trong **27 giờ** từ giờ 45 đến giờ 72, phần lãng phí thêm đã là **~40 USD** (chênh lệch giữa mức ~80,5 USD khi không giới hạn và mức trần 40 USD khi có cap) — gấp hơn 4 lần tổng chi phí phần làm việc thật (~9 USD trước giờ 24).
4. Bạn dùng session `fork` để thử viết lại chương 20 theo hướng khác. Sau khi phiên forked sửa file `ch20.md`, phiên gốc đọc file đó sẽ thấy gì?

   Phiên gốc thấy **bản đã sửa của phiên forked**. Fork chỉ nhánh **lịch sử hội thoại** — nó không copy filesystem<sup>[3]</sup>. File là tài nguyên thật, dùng chung cho mọi phiên cùng thư mục. Nếu muốn nhánh cả *nội dung file*, phải kết hợp: checkpoint file riêng cho mỗi nhánh, hoặc git worktree (mỗi nhánh một working tree)<sup>[9]</sup>, rồi merge có kiểm soát sau.
5. Run dài của bạn dừng với `error_max_budget_usd` ở 70 % tiến độ. Ba việc cần làm để tiếp tục mà không làm lại từ đầu là gì?

   (1) Xác nhận checkpoint và artifact các task đã xong còn nguyên (validator pass);\
   (2) **resume phiên** với `max_budget_usd` cao hơn — SDK chuẩn hỗ trợ resume sau `error_max_budget_usd` mà không mất context<sup>[3]</sup>;\
   (3) sửa nguyên nhân cạn ngân sách trước khi resume: tăng cap có chủ đích kèm giới hạn lại phạm vi (bỏ task không thiết yếu, hạ `max_turns` mỗi task), và thêm circuit breaker theo tốc độ tiêu để lần này vượt cap là bị cắt sớm chứ không cháy sạch.
6. Vì sao điểm dừng HITL nên gắn với **sự kiện** (artifact ra đời) thay vì mốc giờ (ví dụ "dừng lúc 18:00")?

   Vì run dài có crash và resume. Điểm dừng theo giờ sẽ **bị bỏ qua** nếu crash xảy ra đúng lúc đó, hoặc gây dừng sai lúc run vừa resume và đang bận khôi phục. Điểm dừng theo sự kiện ("sau khi 30 chương draft xong") gắn với trạng thái hệ thống — nó được lưu trong checkpoint như mọi trạng thái khác, nên sau crash, phiên mới đọc checkpoint vẫn biết "đã đến điểm cần người duyệt chưa". Quyết định duyệt sau đó cũng được ghi thành artifact để không hỏi lại người lần thứ hai.
7. Bạn muốn tiết kiệm chi phí nên cho cap tổng chỉ dựa vào đếm token của orchestrator, không đếm subagent. Rủi ro là gì, sửa thế nào?

   Rủi ro: tổng chi phí thật **vượt cap** — subagent là các phiên độc lập, mỗi phiên tự tiêu token; hệ multi-agent tiêu ~15× token so với chat đơn<sup>[1]</sup>, nên phần subagent thường là phần lớn của hóa đơn, không phải phần phụ. Sửa: cap phải **bao trùm** — orchestrator tổng hợp chi phí của mọi phiên con nó spawn (mỗi subagent báo token dùng về, hoặc harness đo ở tầng model adapter dùng chung trước mỗi lần gọi), và chặn spawn mới khi tổng đã sát cap.

---

## Nguồn tham khảo

- \[1\] Anthropic — "How we built our multi-agent research system" (durable checkpoint, resume-from-failure, external memory, 15× token, effort scaling) — <https://www.anthropic.com/research/multi-agent-research-system>
- \[2\] Anthropic / Claude Code Docs — "Best practices for Claude Code" (headless `claude -p`, `--max-turns`, `--max-budget-usd`, task queues qua vòng lặp shell, artifact-driven, deterministic vs non-deterministic) — <https://code.claude.com/docs/en/best-practices>
- \[3\] Anthropic / Claude Code Docs — "Work with sessions" (Claude Agent SDK: persist, resume, fork, `error_max_turns`, `error_max_budget_usd`, session storage `.jsonl`) — <https://code.claude.com/docs/en/agent-sdk/sessions>
- \[4\] Anthropic Engineering — "Effective context engineering for AI agents" (outsource to the filesystem, compaction, note-taking) — <https://www.anthropic.com/research/effective-context-engineering-for-ai-agents>
- \[5\] Temporal Technologies — "What is Durable Execution?" (event history, replay, deterministic workflow, Retry Policy với exponential backoff) — <https://docs.temporal.io/durable-execution>
- \[6\] Anthropic / Claude Code Docs — permission modes và allowlist tool (`--allowedTools`, `--permission-mode`) — <https://code.claude.com/docs/en/best-practices>
- \[7\] OpenAI — "Codex CLI reference" (sandbox mode `read-only|workspace-write|danger-full-access`, approval policy `on-request|never`, preset `--yolo` chỉ dùng trong môi trường đã hardening) — <https://developers.openai.com/codex/cli/reference/>
- \[8\] Mert Cemri và cộng sự — "Why Do Multi-Agent LLM Systems Fail?" (MAST taxonomy, failure rate 41–86,7 %, ChatDev trên ProgramDev +15,6 %, phụ lục H) — <https://arxiv.org/pdf/2503.13657>
- \[9\] Git — "git-worktree Documentation" — <https://git-scm.com/docs/git-worktree>