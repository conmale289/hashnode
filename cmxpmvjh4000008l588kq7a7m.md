---
title: "Chương 10: AgentOps và Kỹ thuật Hiệu năng"
seoTitle: "Chương 10: AgentOps và Kỹ thuật Hiệu năng"
seoDescription: "Bạn đã xây được agent chạy tốt trong demo. Ba tuần sau nó chạy cho 200 người dùng, và 4 giờ chiều thứ Ba một ai đó phàn nàn "agent trả lời lung tung". Bạn mở…"
datePublished: 2026-12-16T04:31:44.642Z
cuid: cmxpmvjh4000008l588kq7a7m
slug: chuong-10-agentops-va-ky-thuat-hieu-nang
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ef085a77-54b6-4a94-a060-23631de21f54.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ef085a77-54b6-4a94-a060-23631de21f54.png
tags: performance, devops, ai-agents, agentops

---

> **Trong chương này** Chương 9 cho bạn một harness an toàn. Chương này trả lời: khi harness chạy thật, làm sao **nhìn thấy nó** (nó đang làm gì, chậm ở đâu, đốt bao nhiêu tiền), làm sao **cam đoan chất lượng** bằng con số (SLI/SLO/error budget), làm sao **giảm chi phí** (token, caching, routing), và làm sao **thay đổi nó an toàn** (CI/CD, canary, rollback, incident). Đây là bộ dây an toàn biến harness từ demo thành dịch vụ — bản phác thảo của capstone vận hành ở Chương 11.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Thiết kế hệ observability đầy đủ cho harness: distributed tracing theo chuẩn OpenTelemetry GenAI, structured logging, metrics, dashboard.
- Định nghĩa và đo agent-specific SLI/SLO/error budget (task success rate, TTFT — time-to-first-token, thời gian đến token đầu tiên, chi phí mỗi task) và tính burn rate để báo động đúng lúc.
- Tính chính xác chi phí một run có và không có prompt caching, và quyết định caching có đáng hay không.
- Phân tích latency một run thành model/tool/queue, chọn cấu hình concurrency, và thiết kế model routing theo chi phí–độ khó.
- Xây pipeline CI/CD cho harness: version control cấu hình, eval gate, canary deployment, rollback.
- Phân loại incident agent, viết runbook, và chạy post-mortem.

## Vì sao demo và dịch vụ là hai thế giới

Bạn đã xây được agent chạy tốt trong demo. Ba tuần sau nó chạy cho 200 người dùng, và 4 giờ chiều thứ Ba một ai đó phàn nàn "agent trả lời lung tung". Bạn mở log console — hàng nghìn dòng văn bản không có thứ tự. Câu trả lời của người dùng rơi vào session nào, model nào trả lời, tool nào đọc nội dung gì — không ghép lại được. Bạn không thể sửa cái mình không nhìn thấy.

Đó là khoảng cách giữa **demo** (chạy được một lần) và **dịch vụ** (chạy đều, đo được, sửa được khi hỏng). Kỷ luật lấp khoảng cách này trong ngành phần mềm truyền thống gọi là **SRE (Site Reliability Engineering)** — kỹ thuật độ tin cậy, do Google khởi xướng; áp dụng cho hệ agent, người ta gọi là **AgentOps**.

Ba sự thật về hệ agent khiến AgentOps không chỉ là copy SRE cũ:

1. **Agent nondeterministic.** Cùng input, hai lần chạy khác output. "Deploy xong là xong" không đúng: model đằng sau API có thể đổi ngầm, tool bên ngoài có thể flaky, prompt của bạn có thể tương tác với dữ liệu mới theo cách chưa thấy.
2. **Chi phí theo token, biến động theo hành vi.** Một service HTTP thông thường có chi phí gần phẳng; agent có thể chạy vòng lặp 50 turn vì một task khó, hóa đơn lên gấp 20 lần task dễ. Vận hành mà không đo token là vận hành trên niềm tin.
3. **Chất lượng không thể đo bằng uptime.** Service trả về HTTP 200 nhưng câu trả lời sai 30% vẫn "khỏe mạnh" theo mọi dashboard truyền thống. Agent cần SLI riêng.

Một cách kiểm tra khả năng vận hành là chọn một lần phát hành có lỗi rồi hỏi ba câu. Bao nhiêu phiên bị ảnh hưởng? Mất bao lâu để phát hiện? Điều kiện nào kích hoạt rollback? Nếu thiếu dữ liệu, cần bổ sung chỉ số trước khi tăng traffic. [Hướng dẫn canary của Google SRE](https://sre.google/workbook/canarying-releases/) trình bày cách so sánh hai nhóm<sup>[9]</sup>.

Chương này đi qua 6 tầng, theo đúng trật tự bạn cần khi mang harness lên production.

## 10.1 Observability: tracing, logging, metrics

### 10.1.1 Ba trụ cột, và vì sao console.log không phải observability

**Observability** (khả năng quan sát) là tính chất của một hệ thống: từ *bên ngoài*, bạn có thể trả lời được câu hỏi "nó đang hoạt động thế nào bên trong và vì sao ra kết quả này" mà không cần đoán. Ba trụ cột cổ điển:

| Trụ cột | Là gì | Trả lời câu hỏi | Ví dụ trong agent |
| --- | --- | --- | --- |
| **Distributed tracing** (truy vết phân tán) | Cây các "spans" ghi một đơn vị công việc có thời gian bắt đầu/kết thúc | "Run này chậm ở đâu? Tool nào fail?" | Span cho mỗi model call, tool call, subagent |
| **Structured logging** (log có cấu trúc) | Log dạng JSON có trường cố định, không phải văn xuôi tự do | "Lúc 16h có chuyện gì ở session X?" | `{"event":"tool_call","session":"s-42","tool":"bash","status":"error"}` |
| **Metrics** (chỉ số tổng hợp) | Con số tổng hợp theo thời gian (counter, histogram) | "p95 latency tuần này bao nhiêu? Token tiêu bao nhiêu?" | `agent_task_duration_seconds`, `agent_tokens_total` |

Hiểu lầm số một: **logging console là không đủ**. Console log là văn xuôi, không có **correlation id** (mã định danh nối mọi bản ghi của cùng một run), và không thể ghép khi run của bạn đi qua nhiều service — agent gọi model provider, gọi MCP server, gọi tool của bạn. Observability đúng nghĩa = log/trace/metrics đều gắn cùng session id, cùng trace id, để từ một cảnh báo bạn truy ngược lại toàn bộ hành trình của một run.

> **Correlation id là thứ đầu tiên cần làm** Trước khi cài bất kỳ công cụ nào, hãy đảm bảo **mỗi run có một session id duy nhất**, và mọi log, mọi span, mọi ghi nhận chi phí đều mang id đó. Đây là việc làm được trong 10 dòng code, và là khác biệt giữa "debug 5 phút" và "debug 5 giờ".

### 10.1.2 Distributed tracing và chuẩn OpenTelemetry GenAI

**Distributed tracing** ghi một run thành cây **span**: mỗi span là một đơn vị công việc (gọi model, chạy tool, gọi subagent) có tên, thời điểm, thời lượng, trạng thái và các thuộc tính. Cây span gọi là **trace**. Đọc trace dạng **waterfall** (thác nước) — mỗi span là một thanh nằm ngang, kéo dài theo thời gian — bạn nhìn thấy ngay nút thắt.

Chuẩn chung của ngành là **OpenTelemetry (OTel)** — bộ spec mã nguồn mở cho tracing/metrics/logging; riêng cho hệ AI sinh tạo, OTel có **GenAI semantic conventions**: bộ quy ước đặt tên span và thuộc tính với tiền tố `gen_ai.*`<sup>[4]</sup>.

Chuẩn này định nghĩa (đang ở trạng thái **Development** — chưa Stable, có thể thay đổi):

- Các loại span: `chat` (một lần gọi model), `invoke_agent` (khi LLM điều khiển luồng — kiểu LangChain agent), `invoke_workflow` (khi app tự định nghĩa luồng — LangGraph, CrewAI), `execute_tool` (chạy tool)<sup>[4]</sup>.
- Thuộc tính quan trọng: `gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.agent.name` (đặt **low-cardinality** — ít giá trị khác nhau, không nhét session id vào đây!), `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`<sup>[4]</sup>.
- `gen_ai.conversation.id`: chỉ đặt khi framework thực quản lý session, không tự bịa UUID<sup>[4]</sup>.
- Nội dung message (prompt/response) là **Opt-In** vì có thể chứa PII — cần redact (che dữ liệu nhạy cảm) trước khi export<sup>[4]</sup>.

Ví dụ dưới đây là một implementation hoàn chỉnh, tự dùng được: decorator `@traced` bọc mọi bước của agent loop, sinh span OTel-GenAI đúng chuẩn kèm token usage.

> **Ví dụ 10.1: OTel GenAI tracing cho agent loop**
>
> ```python
> """Tracing chuẩn OTel GenAI cho agent loop — chạy được ngay, không cần backend."""
> from __future__ import annotations
> import time, functools
> from opentelemetry import trace
> from opentelemetry.sdk.trace import TracerProvider
> from opentelemetry.sdk.trace.export import ConsoleSpanExporter, BatchSpanProcessor
>
> # Đến production: thay ConsoleSpanExporter bằng OTLPExporter
> # đẩy sang Jaeger / Langfuse / Grafana Tempo.
> trace.set_tracer_provider(TracerProvider())
> trace.get_tracer_provider().add_span_processor(
>     BatchSpanProcessor(ConsoleSpanExporter()))
> tracer = trace.get_tracer("agent-harness")
>
> class AgentTracer:
>     """Ghi span OTel-GenAI cho các bước của harness."""
>
>     @staticmethod
>     def agent_span(name: str, session_id: str):
>         span = tracer.start_as_current_span(
>             "invoke_agent",
>             attributes={
>                 "gen_ai.operation.name": "invoke_agent",
>                 "gen_ai.agent.name": name,          # low-cardinality!
>                 "gen_ai.conversation.id": session_id,
>             })
>         return span
>
>     @staticmethod
>     def chat_span(model: str, provider: str = "anthropic"):
>         return tracer.start_as_current_span("chat", attributes={
>             "gen_ai.operation.name": "chat",
>             "gen_ai.request.model": model,
>             "gen_ai.provider.name": provider,
>         })
>
>     @staticmethod
>     def tool_span(tool_name: str, session_id: str = "unset"):
>         return tracer.start_as_current_span("execute_tool", attributes={
>             "gen_ai.operation.name": "execute_tool",
>             "gen_ai.tool.name": tool_name,
>             "gen_ai.conversation.id": session_id,
>         })
>
>     @staticmethod
>     def finish_chat(span, usage: dict):
>         span.set_attribute("gen_ai.usage.input_tokens", usage["input_tokens"])
>         span.set_attribute("gen_ai.usage.output_tokens", usage["output_tokens"])
>
> def traced(kind: str):
>     """Decorator: bọc một bước harness trong span đúng loại."""
>     def deco(fn):
>         @functools.wraps(fn)
>         def wrapper(*args, session_id: str = "unset", **kw):
>             if kind == "tool" and args and isinstance(args[0], dict) and "name" in args[0]:
>                 name = args[0]["name"]
>             else:
>                 name = getattr(fn, "__name__", kind)
>             mk = {"agent": AgentTracer.agent_span,
>                   "tool": AgentTracer.tool_span}[kind]
>             with mk(name, session_id):
>                 t0 = time.perf_counter()
>                 try:
>                     return fn(*args, **kw)
>                 except Exception as e:
>                     span = trace.get_current_span()
>                     span.record_exception(e)
>                     span.set_status(trace.Status(
>                         trace.StatusCode.ERROR, str(e)))
>                     raise
>                 finally:
>                     trace.get_current_span().set_attribute(
>                         "harness.duration_ms",
>                         round((time.perf_counter() - t0) * 1000, 1))
>         return wrapper
>     return deco
> ```
>
> Cách dùng trong agent loop từ chương 1 — chỉ thêm 3 dòng:
>
> ```python
> @traced("tool")
> def run_tool(call):            # span execute_tool tự sinh
>     return TOOLS[call["name"]](**call["arguments"])
>
> with AgentTracer.agent_span("assistant", session_id=run.session_id):
>     while not done:
>         with AgentTracer.chat_span(MODEL):
>             resp = call_model(messages)
>             AgentTracer.finish_chat(trace.get_current_span(), resp.usage)
>         for call in resp.tool_calls:
>             run_tool(call, session_id=run.session_id)
> ```
>
> Kết quả: mỗi run sinh ra một trace; mở dashboard (Jaeger, Langfuse…) bạn thấy cây `invoke_agent → chat → execute_tool → chat → …` kèm thời lượng và token từng nhánh.

Nếu không muốn tự lắp, có các platform observability chuyên cho LLM: **Langfuse** (open-source, self-host được, OTel-friendly), **LangSmith** (gắn hệ sinh thái LangChain, SaaS), **Braintrust** (trọng tâm eval + prompt playground). Cả ba đều tổ chức dữ liệu theo trace→span và có eval pipeline; chọn theo nhu cầu self-host và hệ sinh thái đang dùng<sup>[8]</sup>.

### 10.1.3 Structured logging: ghi gì, ghi thế nào

Trace trả lời "chạy chậm ở đâu"; log trả lời "chuyện gì xảy ra". Quy tắc structured logging cho harness:

1. **Một dòng = một event = một object JSON.** Trường cố định: `ts`, `level`, `session_id`, `event`, và các trường riêng của event. Không văn xuôi tự do.
2. **Ghi đủ 5 loại event tối thiểu**: `run_start` / `run_end` (kèm tổng token + chi phí), `model_call` (model, token, cached hay không, latency), `tool_call` (tool, args hash — không log raw args vì có thể chứa secret, status, duration), `policy_block` (hook/permission chặn gì — nối với chương 9), `error`.
3. **Không log secret và PII** vào log; redact trước khi ghi, và scan log định kỳ (nối với audit trail chương 9).

```python
import json, logging, time
log = logging.getLogger("harness")

def elog(level: str, event: str, session_id: str, **fields):
    rec = {"ts": round(time.time(), 3), "level": level, "event": event,
           "session_id": session_id, **fields}
    getattr(log, level.lower(), log.info)(json.dumps(rec, ensure_ascii=False))

# elog("info", "tool_call", "s-42", tool="bash", status="ok",
#      duration_ms=213, args_sha256="9f2a…")
```

### 10.1.4 Metrics cốt lõi và dashboard mẫu

**Metric** là con số tổng hợp theo cửa sổ thời gian. Bộ tối thiểu cho agent:

| Metric | Kiểu | Vì sao cần |
| --- | --- | --- |
| `agent_tasks_total{status}` | counter | Tỷ lệ thành công/fail theo thời gian — nguyên liệu SLI |
| `agent_task_duration_seconds` | histogram | p50/p95 độ trễ end-to-end |
| `agent_ttft_seconds` | histogram | Time-to-first-token — cảm nhận "nhanh/chậm" của người dùng |
| `agent_tokens_total{direction,type}` | counter | Token in/out, cache-read vs cache-write — nguyên liệu chi phí |
| `agent_cost_usd_total` | counter | Chi phí thực tế, gộp theo agent/model |
| `agent_tool_calls_total{tool,status}` | counter | Tool error rate — phát hiện tool hỏng trước user kêu |
| `agent_context_tokens` | gauge | Độ phình context mỗi turn — phát hiện context không được dọn |

**Dashboard** gộp các metric này thành 4 panel nên có trên mọi harness: (1) sức khỏe — success rate + p95 latency + burn rate; (2) tiền — cost/task theo model, token in/out, tỉ lệ cache hit; (3) hành vi — số turn/task, tool error rate, context size p95; (4) an toàn — số lần policy block, human-gate. Nhìn dashboard này mỗi sáng thay vì đọc log.

## 10.2 SLI/SLO/error budget cho agent

### 10.2.1 Trực giác: quỹ sai sót

Bạn cam kết với người dùng: "85% task agent làm xong đúng". Nghĩa là bạn được phép sai **15%**. Con số 15% đó là **error budget** — quỹ sai sót. Đúng như phép so sánh trong chương 8: nếu SLO là 99% thành công, bạn được phép sai 1%; dùng quỹ này để deploy thử nghiệm, đổi prompt, thêm skill. Cạn quỹ = đóng băng deploy, quay về phiên bản an toàn<sup>[7]</sup>.

Khác biệt lớn nhất với SRE truyền thống: **SLI của agent không phải uptime**. Agent có thể chạy 100% thời gian và vẫn là thất bại dịch vụ nếu trả sai một phần ba task.

> **Định nghĩa**
>
> - **SLI (Service Level Indicator)**: chỉ số đo được, ví dụ "tỉ lệ task được đánh giá là thành công trong 30 ngày".
> - **SLO (Service Level Objective)**: ngưỡng cam kết trên SLI, ví dụ "task success ≥ 85%".
> - **Error budget** = 1 − SLO: phần thất bại được phép. Dùng làm gate tự động chặn rollout khi cạn<sup>[7]</sup>.

### 10.2.2 Bảng SLI/SLO khởi điểm

| SLI | Định nghĩa | SLO gợi ý | Cách đo | Hành động khi vi phạm |
| --- | --- | --- | --- | --- |
| Task success rate | Tỉ lệ task được đánh giá thành công (eval tự động trên sample traffic + human review mẫu nhỏ) | ≥ 85% / 30 ngày | Đánh giá mỗi task xong; sample 10% qua grader tự động | Đóng băng deploy, hạ autonomy, rollback bundle |
| Tool error rate | Số tool call lỗi / tổng tool call | ≤ 2% / 7 ngày | Đếm từ span `execute_tool` status=error | Kiểm tra tool health, tạm tắt tool lỗi qua feature flag |
| Cost per task | USD trung bình mỗi task | ≤ $0.50 | Từ token usage × bảng giá, gộp per task | Bật caching, siết max-turns, routing sang model rẻ hơn |
| TTFT p95 | Thời gian đến token đầu tiên, bách phân vị 95 | ≤ 4 s | Histogram từ span `chat` (streaming) | Kiểm tra prefix caching, provider region, giảm context |
| Task wall-clock p95 | Thời gian hoàn thành task, p95 | ≤ 120 s | Histogram từ span `invoke_agent` | Rà nút thắt trace: tool chậm hay vòng lặp |
| Policy block rate | Số lần bị chặn bởi permission/hook / tổng action | theo ngưỡng rủi ro của bạn | Đếm event `policy_block` | Tăng đột biến = nghi ngờ injection — trigger playbook chương 9 |

Ba lưu ý khi đặt SLO: (1) đo **per task**, không per call — routing "rẻ" làm tăng retry có thể đắt hơn model đắt ngay từ đầu; (2) p95 quan trọng hơn mean, vì trải nghiệm người dùng bị chi phối bởi phần đuôi<sup>[6]</sup>; (3) success rate của agent chỉ đo được bằng **eval**, nên SLO của AgentOps dính chặt vào eval harness của chương 8 — không có eval thì không có SLO success rate.

### 10.2.3 Burn rate: báo động trước khi cạn quỹ

Giám sát error budget bằng **burn rate** — tốc độ tiêu hao so với kế hoạch:

$$\text{burn rate} = \frac{\text{lỗi tiêu hao thực tế đến thời điểm } t}{\text{ngân sách} \times t / T}$$

trong đó $T$ là độ dài cửa sổ SLO (ví dụ 30 ngày), $t$ là thời điểm hiện tại. Đọc thành lời: "đến nay mình đã tiêu bao nhiêu phần trăm quỹ, so với phần trăm thời gian đã trôi".

**Chính sách mẫu**: burn rate > 2× trong 1 giờ (hoặc trong ngày) → tự động đóng băng deploy + hạ autonomy (tắt auto-approve, bắt buộc human review mọi action ghi) — đây là cơ chế nối trực tiếp với permission gate chương 9<sup>[7]</sup>.

![Hình 10.1: Error budget tích lũy và burn rate trong một tháng mô phỏng. Panel trái: đường lỗi thực tế vượt xa kế hoạch trong tuần suy thoái (ngày 7–14, vùng tô đỏ). Panel phải: burn rate vượt ngưỡng 2× — tín hiệu báo động tự động đóng băng deploy, rồi hồi phục sau canary rollback.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/ef085a77-54b6-4a94-a060-23631de21f54.png align="center")

> **Ví dụ 10.2: Đặt SLO và tính burn rate trên traffic production**
>
> Đặt SLO: **task success ≥ 85%** trên cửa sổ **30 ngày**, kỳ vọng **10,000 tasks** production.
>
> - Error budget = $(1 - 0{,}85) \times 10{,}000 = \mathbf{1{,}500}$ **lỗi được phép** trong 30 ngày (tức trung bình $1{,}500 / 30 = 50$ lỗi/ngày).
> - **Tuần 1 (7 ngày đầu, $7/30 \approx 23{,}3\%$ thời gian)**: ghi nhận 400 lỗi. Kế hoạch tiêu hao tích lũy = $1{,}500 \times 7/30 = 350$ lỗi. Burn rate tích lũy = $400 / 350 \approx \mathbf{1{,}14\times}$ — sát nhịp, chưa cảnh báo.
> - **Tuần 2 (ngày 8–14)**: thêm 600 lỗi, nâng tổng sau 14 ngày ($14/30 \approx 46{,}7\%$ thời gian) lên **1,000 lỗi**. Kế hoạch tích lũy = $1{,}500 \times 14/30 = 700$ lỗi → **burn rate tích lũy** = $1{,}000 / 700 \approx \mathbf{1{,}43\times}$ (cảnh báo vàng: rà thay đổi gần nhất, chuẩn bị rollback).
> - **Phân biệt burn rate tích lũy vs. cửa sổ trượt (sliding window)**: nếu tính riêng **cửa sổ trượt 7 ngày** của tuần 2, tốc độ đốt đã là $600 / 350 \approx \mathbf{1{,}71\times}$ — sát ngưỡng 2×! Trong thực tế vận hành, hệ thống báo động nhanh luôn đo burn rate theo **cửa sổ trượt ngắn** (1 giờ hoặc 6 giờ), vì burn rate tích lũy cả tháng phản ứng quá chậm khi lỗi bùng phát đột ngột.
> - Giả sử tốc độ 14 ngày đầu tiếp diễn, dự phóng hết 30 ngày = $1{,}000 \times 30/14 \approx 2{,}143$ lỗi $> 1{,}500$ → **sẽ cạn quỹ vào khoảng ngày 21** nếu không can thiệp.
> - Can thiệp: rollback bundle prompt của thứ Hai (thay đổi gần nhất), burn rate cửa sổ trượt quay về ~1×. Lưu ý thống kê: nếu bạn chỉ kiểm tra trên một tập mẫu nhỏ (ví dụ 40 mẫu eval trong CI), khoảng tin cậy Wilson CI còn rất rộng (chương 8); vì vậy SLO trên production cần lấy mẫu đủ lớn và cửa sổ trượt phù hợp để trung hòa nhiễu.

## 10.3 Tối ưu token và chi phí

### 10.3.1 Đo trước khi tối ưu: token consumption

Chi phí một task là tổng chi phí của mọi lượt gọi model $i$:

$$\text{cost} = \sum_{i} \big(\text{in}i \times r{\text{in}} + \text{out}i \times r{\text{out}} + \text{cache}{w,i} \times 1.25\,r{\text{in}} + \text{cache}{r,i} \times 0.1\,r{\text{in}}\big)$$

với $r_{\text{in}}, r_{\text{out}}$ là giá mỗi token đầu vào/đầu ra. Để người mới dễ hình dung theo đúng cách API của Anthropic tách biệt các nhóm token trong trường `usage` (ba nhóm đầu vào **không chồng lấn nhau**):

- $\text{in}_i$: số token đầu vào **không nằm trong cache** (uncached input tokens), tính đúng $1\times r_{\text{in}}$.
- $\text{out}_i$: số token đầu ra (output tokens), tính $r_{\text{out}}$.
- $\text{cache}_{w,i}$: số token **ghi mới vào cache** (cache write tokens), tính $1{,}25\times r_{\text{in}}$ (với TTL 5 phút).
- $\text{cache}_{r,i}$: số token **đọc lại từ cache** (cache read tokens), chỉ tính $0{,}1\times r_{\text{in}}$ — tức tiết kiệm 90% so với input thường.

Trong agent loop, tổng token đầu vào mỗi lượt **không cố định**: mỗi turn nạp lại toàn bộ hội thoại cũ, nên token input tăng dần theo số turn. Đây gọi là **token consumption phình dần**, và là nguyên nhân số một khiến hóa đơn vượt dự kiến.

Cách đo: từ span `chat` của Ví dụ 10.1, gộp `gen_ai.usage.input_tokens` theo turn trong một trace — biểu đồ cột nhỏ "token mỗi turn" cho thấy ngay context đang phình hay không. Khi thấy phình, quay lại bộ công cụ chương 3: **compaction**, **tool result clearing** (xóa kết quả tool cũ khỏi context), **sub-agent isolation**.

> **Hiểu lầm phổ biến** "Tối ưu chi phí = giảm system prompt." Với harness agent, phần lớn token input nằm ở **tool results tích lũy qua các turn**, không phải prompt đầu. Kiểm tra bằng số liệu trước khi cắt chữ.

### 10.3.2 Prompt caching: cơ chế và ROI

**Prompt caching** (bộ nhớ đệm prompt): provider lưu trạng thái xử lý của một **prefix** (đoạn đầu prompt không đổi — system prompt, tool definitions, tài liệu) giữa các lần gọi; lần sau chỉ trả giá rẻ cho phần trùng. Cơ chế của Claude<sup>[2]</sup>:

| Loại token | Hệ số giá | Ghi chú |
| --- | --- | --- |
| Input thường | 1× | không cache |
| Cache write (TTL 5 phút) | 1.25× | mỗi cache hit **refresh TTL** miễn phí |
| Cache write (TTL 1 giờ) | 2× | đáng giá khi reuse kéo dài nhưng &lt; 1 giờ |
| Cache read | 0.1× | tiết kiệm 90% chi phí phần prefix |

Điều kiện để cache có tác dụng: prefix phải **khớp chính xác từng ký tự**; tối đa 4 breakpoints (`cache_control`); có ngưỡng token tối thiểu (~512 token tùy model); TTL 5 phút được refresh mỗi lần hit<sup>[2]</sup>. Kết quả khi dùng đúng: đến ~90% tiết kiệm chi phí phần prefix và giảm rõ TTFT (provider không phải re-process lại prefix dài)<sup>[2]</sup>.

Trực giác: caching giống **học thuộc đoạn mở đầu của đề thi** — lần sau chỉ cần đọc phần câu hỏi mới. Nhưng đổi một chữ trong đoạn thuộc là phải học lại toàn bộ: prefix cache rất dễ vỡ, và đây là lý do thứ tự các thành phần trong context assembly (chương 3) quan trọng cả về mặt chi phí, không chỉ chất lượng.

Bẫy thực tế đã được ghi nhận: **sub-agent cache trap** — sub-agent chạy thưa thớt, cách nhau quá 5 phút, TTL hết mỗi lần → mỗi lần bị charge 1.25× rebuild toàn prefix, **đắt hơn không cache**<sup>[3]</sup>.

![Hình 10.2: Chi phí prefix 20K token theo số call mỗi task, có và không có prompt caching (trái), và tỉ lệ tiết kiệm (phải). Số liệu minh họa tính theo bảng giá hệ số của Anthropic: write 1.25×, read 0.1×, model input $3/M.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/dfa3deac-5453-4d1e-aa4c-896744ef48fa.png align="center")

> **Ví dụ 10.3: tính chi phí một run 50 turn, có và không caching**
>
> Đề bài: agent chạy 1,000 tasks; mỗi task trung bình **50 lượt gọi model**; prefix bất biến (system + tools) = **20K token**; model input **$3/M token**; cache write 1.25×, read 0.1× (TTL 5 phút, các turn sát nhau nên TTL luôn được refresh)<sup>[2]</sup>.
>
> **Không cache** — mọi call trả 1× cho phần prefix (áp công thức mục 10.3.1 với $\text{in}_i = 20{,}000$, $\text{cache}_{w,i} = \text{cache}_{r,i} = 0$): 1000×50×20,000×31,000,000=$3,000
>
> **Có cache** — mỗi task gồm 1 lần write ($\text{cache}_{w,1} = 20{,}000$) + 49 lần read ($\text{cache}_{r,i} = 20{,}000$): write=1000×20,000×1.25×3/106=$75 read=1000×49×20,000×0.1×3/106=$294 ổếệtổng=$75+$294=$369(tiết kiệm 87,7
>
> **Khi nào caching KHÔNG đáng:**
>
> - Prefix nhỏ (dưới ngưỡng ~512 token, hoặc chỉ vài trăm token): phần tiết kiệm vô nghĩa so với phí write 1.25×.
> - Các lần gọi cách nhau quá TTL (sub-agent thưa thớt): mỗi lần gọi đều phải write lại toàn bộ prefix. Ví dụ cụ thể: prefix 5K, model $3/M, gọi thưa 1,000 lần (mỗi lần 1 write): không cache = 1000 × 5K × $3/M = **$15**; cache-miss-mỗi-lần = 1000 × 5K × 1.25 × $3/M = **$18.75 — đắt hơn 25%**.
> - Prefix thay đổi thường xuyên (timestamp ở đầu prompt, nội dung động chèn trước phần tĩnh): cache miss triền miên. Quyết định đúng: đo **cache hit rate** trên trace thật; nếu hit rate &lt; ~50%, tắt cache hoặc sắp xếp lại prompt để phần tĩnh đứng trước phần động.

### 10.3.3 Context optimization — số hóa lợi ích

Chương 3 dạy các chiến lược context engineering; AgentOps trả lời "đáng làm đến đâu?" bằng số. Quy trình đo:

1. **Baseline**: ghi token in/out mỗi turn + success rate + wall-clock cho 100 task hiện trạng.
2. **Thử một thay đổi một lần** (ví dụ: bật tool result clearing) trên cùng eval set.
3. **So sánh 3 số**: token/task (chỉ số chi phí), success rate (không được giảm có ý nghĩa thống kê — chương 8), latency p95.

Ví dụ thực tế đã được nghiên cứu: kiến trúc **sub-agent isolation** của Anthropic trong multi-agent research system — sub-agent tìm kiếm trong context riêng, chỉ nộp kết quả cô đọng về agent chính. Trong các kiến trúc đó, token tiêu thụ giải thích khoảng **80% phương sai hiệu năng**<sup>[1]</sup>; context engineering không phải tối ưu thẩm mỹ mà là đòn bẩy hiệu năng trực tiếp.

## 10.4 Latency, throughput, concurrency, model routing

### 10.4.1 Phân tích độ trễ một run

Latency của một task agent = tổng của ba loại:

- **Model latency**: thời gian model sinh token. Đo bằng **TTFT** (time to first token — thời gian đến token đầu) và **ITL** (inter-token latency — khoảng cách giữa các token sau đó)<sup>[6]</sup>. TTFT là cảm nhận "nhanh" của người dùng; prefix caching giảm TTFT đáng kể vì provider không re-process prefix.
- **Tool latency**: thời gian tool chạy (gọi API ngoài, chạy shell, đọc file). Với agent nhiều tool call, phần này thường chiếm đa số wall-clock — nhìn trace waterfall là thấy ngay.
- **Queue/wait latency**: chờ xếp hàng — rate limit provider, hàng đợi job của bạn, chờ human-gate (chương 9).

![Độ trễ toàn lượt gồm thời gian chuẩn bị, suy luận, gọi công cụ và các nhánh chạy song song.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/9a64724f-68df-44d2-ab19-1a2ae5a680b9.png align="center")

Quy tắc tối ưu: **đo trace trước, tối ưu sau**. Tối ưu model khi 80% thời gian nằm ở tool là phí công; ngược lại thay tool chậm bằng bản cached/parallel rẻ hơn cả đổi model.

### 10.4.2 Throughput và concurrency

**Throughput** (thông lượng): số task hoàn thành / đơn vị thời gian. **Concurrency** (tính song song): số task chạy đồng thời. Ba giới hạn cần biết:

1. **Rate limit của provider**: token/phút và request/phút theo tier — đặt `concurrency_max` thấp hơn giới hạn này tính theo token cận trên (task khó có thể 100K token mỗi call).
2. **Tài nguyên tool của bạn**: mỗi tool call có thể mở process, connection pool — concurrency cao quá làm tool tự sập (và tool error rate phá SLO).
3. **Đạo đức chi phí**: concurrency nhân throughput cũng nhân cả chi phí/giây — gắn concurrency với **cost budget** của Chương 7, không để hàng đợi tự do đốt tiền.

Cấu hình thực dụng: hàng đợi job + semaphore giới hạn số task chạy đồng thời; retry với exponential backoff khi gặp 429 (rate limit); phân tách hàng đợi cho task dài/ngắn để task ngắn không bị kẹt sau task dài (head-of-line blocking).

### 10.4.3 Model routing và cascades

**Model routing** (định tuyến model): gửi mỗi request tới model **rẻ nhất còn đủ khả năng** xử lý<sup>[5]</sup>. **Cascading**: bắt đầu từ model nhỏ, **leo thang** (escalate) khi fail hoặc khi tự đánh giá output không đạt<sup>[5]</sup>. Đây là pattern router-specialist của chương 6 áp vào chi phí.

| Độ khó task | Model | Lý do | Cách phát hiện cần leo thang |
| --- | --- | --- | --- |
| Phân loại, trích trường, format lại, tóm tắt đơn giản | Model nhỏ/rẻ ($ thấp) | Độ chính xác cao trên task đóng | Output sai schema → retry 1 lần → escalate |
| Task code/debug quen thuộc trong eval | Model tầm trung | pass@1 đủ cao, giá ~1/5 model lớn | Test fail, hoặc judge chấm dưới ngưỡng → escalate |
| Suy luận đa bước, kiến trúc, task lạ ngoài phân phối | Model lớn nhất | Chi phí fail (retry + thời gian) đắt hơn chênh giá | — (đích đến, không leo tiếp) |
| Task đã fail ≥ 2 lần trên model rẻ | Escalate lên model lớn | Cắt đuôi tổn thất: cost per **successful** task mới là chỉ số đúng | Đếm retry từ trace; ngưỡng đặt trong routing config |

Hai quy tắc khi thiết kế routing: (1) **đo cost per successful task**, không cost per call — routing rẻ tăng retry có thể tổng lại đắt hơn<sup>[6]</sup>; (2) bộ phân loại độ khó của bạn cũng sai được — hãy đo tỉ lệ đánh giá sai trên eval, nếu sai nhiều thì chênh giá phải đủ lớn để bù. Nghiên cứu survey 2026 về dynamic routing/cascading xác nhận đây là hướng tối ưu đang phát triển mạnh (preprint — đọc có phê phán)<sup>[5]</sup>.

> **Bắt đầu từ routing tĩnh** Đừng xây classifier động ngay từ đầu. Bắt đầu bằng **routing tĩnh theo loại task** (task type đã biết → model đã chọn), đo chi phí–chất lượng, rồi mới thêm leo thang tự động. Routing động sai ước lượng là nguồn bug khó debug: cùng một task, hôm nay model A, mai model B, hành vi đổi không rõ lý do.

**Resource management** (quản lý tài nguyên) gói cả bốn chủ đề trên: token (budget per task), model (routing table), concurrency (semaphore + rate limit), và tool (timeout, retry policy, connection pool). Trong Chương 11, đây là một phần của execution plane — tầng chịu tải chạy thật, tách khỏi control plane.

## 10.5 CI/CD cho harness

### 10.5.1 Cấu hình harness là code

Điểm mấu chốt: **prompt, skill, tool registry, routing config,** `**CLAUDE.md**` đều là mã nguồn. Mọi quy tắc kỹ thuật phần mềm áp dụng nguyên vẹn: version control bằng git, review trước khi merge, tag phiên bản, và **rollback bằng cách deploy lại bundle cũ**.

Cách làm chuẩn: mỗi lần deploy đóng một **immutable bundle** (gói không thể sửa) gồm: version prompt templates, skill files, tool registry (kèm hash của tool descriptions — chống rug pull của chương 9), model routing config, eval snapshot version. Rollback = deploy bundle trước đó — không cần sửa gì trong bundle cũ<sup>[6]</sup>.

### 10.5.2 Pipeline: eval gate là trái tim

Khác biệt lớn nhất giữa CI/CD cho agent và cho web service: **test gate chính là eval suite** của chương 8. Pipeline chuẩn<sup>[6]</sup>:

![Quy trình phát hành đi qua kiểm thử, eval, canary và quyết định mở rộng hoặc hoàn tác.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/1311f327-f66a-4f3e-9e41-dcb68e842a93.png align="center")

Vì sao eval gate phải chặn **mọi** thay đổi harness? Vì agent nondeterministic và tương tác phức hợp: đổi một dòng system prompt có thể cải thiện task A và phá task B mà không ai nhìn thấy đến khi user kêu. Eval regression là "thi lại đề cũ sau mỗi lần đổi cách học" — phép so sánh bạn đã gặp ở chương 8.

### 10.5.3 Canary deployment và rollback

**Canary deployment**: tung thay đổi cho một phần nhỏ traffic (5–10%), so metric với baseline, rồi promote hoặc rollback<sup>[6]</sup>. Với agent, "traffic" là các task thật; so trên chính các SLI của mục 10.2: task success, cost/task, p95 latency, policy block rate.

```python
"""Canary router + auto-rollback: skeleton hoàn chỉnh, chạy được."""
from __future__ import annotations
import hashlib
from dataclasses import dataclass

@dataclass
class CanaryConfig:
    stable_bundle: str = "harness-v41"
    candidate_bundle: str = "harness-v42"
    canary_percent: float = 10.0        # % traffic vào candidate
    slo_success: float = 0.85
    burn_limit: float = 2.0
    min_samples: int = 50               # chưa đủ mẫu thì chưa quyết

@dataclass
class Window:
    success: int = 0
    total: int = 0
    errors: int = 0
    plan_errors: float = 0.0            # error budget kế hoạch cùng cửa sổ

    @property
    def success_rate(self) -> float:
        return self.success / self.total if self.total else 1.0

def pick_bundle(cfg: CanaryConfig, session_id: str) -> str:
    """Chia traffic xác định theo hash session (cùng session luôn cùng bundle —
    không đổi bundle giữa chừng một hội thoại)."""
    h = int(hashlib.sha256(session_id.encode()).hexdigest(), 16) % 100
    return cfg.candidate_bundle if h < cfg.canary_percent else cfg.stable_bundle

def evaluate(cfg: CanaryConfig, cand: Window, base: Window) -> str:
    """Quyết định promote / rollback / tiếp tục canary."""
    if cand.total < cfg.min_samples:
        return "continue"                       # chưa đủ dữ liệu
    # Ngưỡng nhân thống kê: success canary phải không thấp hơn baseline
    # quá một khoảng cho phép (đơn giản hoá; production dùng test giống chương 8).
    if cand.success_rate < cfg.slo_success:
        return "rollback"
    if base.total >= cfg.min_samples and \
       base.success_rate - cand.success_rate > 0.05:
        return "rollback"                       # tụt hơn baseline 5 điểm
    if cand.plan_errors <= 0:
        return "rollback" if cand.errors else "continue"
    burn = cand.errors / cand.plan_errors
    if burn > cfg.burn_limit:
        return "rollback"                       # error budget cháy nhanh bất thường
    if base.total < cfg.min_samples:
        return "continue"
    if cand.total >= cfg.min_samples * 10:
        return "promote"
    return "continue"

# Vòng chạy định kỳ (cron / worker):
#   w = collect_window("harness-v42", last="1h")
#   b = collect_window("harness-v41", last="1h")
#   decision = evaluate(cfg, w, b)
#   if decision == "rollback": deploy(cfg.stable_bundle); page_oncall("canary rollback")
```

Ba chi tiết dễ sai: (1) chia traffic phải **deterministic theo session** — cùng một hội thoại không được đổi bundle giữa chừng; (2) chưa đủ mẫu thì không quyết — canary 5% trên 20 task là nhiễu thuần; (3) rollback phải **tự động**, không chờ người mở dashboard lúc 3 giờ sáng.

Ví dụ SLO 99% cho 500 yêu cầu canary trong một giờ cho phép 5 lỗi trong cửa sổ đó. Nếu ghi nhận 10 lỗi thì burn bằng 2. Dùng cùng khoảng thời gian cho hai nhóm. Với baseline rỗng, chỉ rollback khi vi phạm giới hạn tuyệt đối, còn lại tiếp tục quan sát. Đây là bước kiểm tra sau khi Capstone 6 đã qua kiểm soát quyền ở Chương 9.

> **Hiểu lầm phổ biến** "Canary chỉ dành cho web service." Harness thay đổi prompt/skill/tool cũng cần tung dần có đo lường — thậm chí quan trọng hơn, vì prompt mới có thể phá những task loại mà unit test không chạm tới. Ngược lại, rollback cho agent rẻ và an toàn hơn web service nhiều: quay lại bundle cũ, không có migration dữ liệu.

## 10.6 Incident management và vận hành

### 10.6.1 Phân loại incident agent

Khi chuông reo, việc đầu tiên là biết đó là loại hỏng hóc nào — mỗi loại có playbook riêng:

| Loại incident | Dấu hiệu trên dashboard | Phản ứng đầu tiên |
| --- | --- | --- |
| **Hallucination spike** (agent trả lời sai hàng loạt) | task success rate rơi; policy block không tăng | Truy trace các task fail; kiểm tra model version có đổi ngầm; rollback bundle prompt gần nhất |
| **Cost spike** (hóa đơn tăng bất thường) | cost/task tăng; token/turn tăng; turn/task tăng | Kiểm tra loop vô hạn (max-turns có bắn không); context phình; cache miss; tăng human-gate tạm thời |
| **Injection / security** | policy block rate tăng đột biến; tool call lạ trong trace | **Nối playbook chương 9**: cô lập session, revoke credential khả nghi, phân tích audit trail, vá policy |
| **Provider outage** (model API sập/chậm) | TTFT p95 tăng vọt; error 5xx từ provider | Fallback sang model/provider phụ qua routing config; giảm concurrency; thông báo trạng thái |
| **Tool failure** | tool error rate tăng trên một tool cụ thể | Feature-flag tắt tool đó; agent hoạt động degraded; sửa/redeploy tool |

Điểm chung: mọi phản ứng đều **có sẵn kịch bản** — viết thành **runbook** (sổ tay vận hành: các bước đã kiểm chứng cho từng loại sự cố) *trước* khi sự cố xảy ra. Runbook tối thiểu 5 mục: triệu chứng nhận diện, bước chặn thiệt hại (thường là rollback hoặc feature flag), cách xác nhận nguyên nhân, cách phục hồi, cách xác nhận đã phục hồi (metric nào về ngưỡng nào).

### 10.6.2 On-call, severity, post-mortem

- **Severity levels**: SEV1 (an toàn/tiền mất — injection thành công, chi phí chạy lốc), SEV2 (SLO vi phạm kéo dài — success rate dưới ngưỡng > 1 giờ), SEV3 (suy thoái có kiểm soát — canary rollback thành công). Severity quyết định ai được đánh thức lúc mấy giờ.
- **On-call** cho agent hệ giống on-call SRE: người trực có quyền rollback + hạ autonomy mà không cần phê duyệt (quyền này chính là lý do phải có audit trail chương 9).
- **Blameless post-mortem** (họp phân tích không đổ lỗi) sau SEV1/SEV2: timeline, nguyên nhân gốc, và — khác biệt với SRE truyền thống — **hỏi thêm: eval suite nào sẽ bắt được lỗi này?** Rồi thêm case đó vào eval. Đây là vòng khép: mỗi incident làm eval suite dày lên, lần sau eval gate chặn được trước khi ra production.

Vòng vận hành hoàn chỉnh nối các chương:

![Từ phát hiện sự cố đến phân loại, khắc phục và ghi nhận bài học sau sự cố.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/4705cd6d-e0a0-4c78-8cca-d6e21238791b.png align="center")

Khối "Research & tối ưu" là mỏ nối sang Chương 12 (self-improving harness): mọi dữ liệu trace/eval bạn thu ở chương này chính là nguyên liệu cho vòng Observe → Audit → Analyze → … → Promote/Rollback. Và toàn bộ chương này là bản phác thảo của capstone vận hành Enterprise Multi-Runtime Agent Platform ở Chương 11: control plane đọc SLI từ metrics, điều khiển routing và feature flags, execution plane chạy harness dưới các bundle có version.

## Tóm tắt chương

- **Observability** = trace + structured log + metrics, tất cả gắn correlation id. OTel GenAI conventions (`gen_ai.*`) là chuẩn đang Development cho span agent; console log không phải observability.
- **SLI/SLO của agent khác web service**: đo task success rate, tool error rate, cost per task, TTFT p95 — không phải uptime. Error budget = 1 − SLO; burn rate > 2× → đóng băng deploy + hạ autonomy.
- **Chi phí**: token input phình dần theo turn; đo token/turn trước khi tối ưu. Prompt caching (write 1.25×, read 0.1×, TTL 5 phút) tiết kiệm đến ~90% cho prefix dài lặp lại, nhưng cache-miss triền miên làm **đắt hơn** không cache.
- **Hiệu năng**: phân tích latency thành model (TTFT/ITL) + tool + queue; giới hạn concurrency bởi rate limit, tài nguyên tool và cost budget; routing = model rẻ nhất còn đủ khả năng, đo cost per **successful** task.
- **CI/CD cho harness**: cấu hình là code, bundle immutable, eval gate chặn mọi thay đổi, canary 5–10% traffic chia deterministic theo session, rollback tự động.
- **Incident**: 5 loại (hallucination spike, cost spike, injection, provider outage, tool failure), mỗi loại một runbook viết trước; post-mortem luôn hỏi "eval nào bắt được lỗi này?".

| Khái niệm | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| Span / trace | Đơn vị công việc có thời lượng / cây các span của một run | `invoke_agent → chat → execute_tool` |
| `gen_ai.*` attributes | Chuẩn OTel GenAI cho thuộc tính span model | `gen_ai.usage.input_tokens` |
| Correlation id | Mã nối mọi log/trace/metric của một run | `session_id = "s-42"` |
| SLI / SLO / error budget | Chỉ số đo / cam kết / quỹ sai sót | success ≥ 85% → budget 15% |
| Burn rate | Tốc độ tiêu hao quỹ so với kế hoạch | 40% quỹ trong 25% thời gian ≈ 1.6× |
| TTFT / ITL | Thời gian đến token đầu / giữa các token | SLO TTFT p95 ≤ 4s |
| Prompt caching | Cache prefix, read giá 0.1× | 50-turn run: $3000 → $369 |
| Canary deployment | Tung 5–10% traffic, so metric, promote/rollback | `pick_bundle` theo hash session |
| Immutable bundle | Gói cấu hình harness không thể sửa sau khi đóng | rollback = deploy bundle cũ |
| Runbook | Sổ tay các bước đã kiểm chứng cho từng loại sự cố | playbook cost spike: kiểm tra max-turns |

## Tự kiểm tra

1. Agent của bạn có uptime 100% (mọi HTTP request đều trả 200) nhưng task success rate chỉ 70%. Dashboard truyền thống báo hệ thống khỏe. Theo cách nhìn AgentOps, hệ thống này đang ở trạng thái nào, và SLI nào bị vi phạm?

   Đây chính là hiểu lầm "SLO của agent = uptime". Uptime chỉ đo *hệ thống có trả lời hay không*; agent trả lời sai 30% là **thất bại dịch vụ** dù mọi request thành công về mặt mạng. SLI bị vi phạm: **task success rate** (70% &lt; SLO 85% gợi ý). Error budget đang bị đốt với burn rate = (1 − 0.70)/(1 − 0.85) = 2× so với mức bền vững — chính là ngưỡng tự động đóng băng deploy + hạ autonomy. Bài học: SLI của agent phải đo *chất lượng kết quả* (qua eval), không chỉ *tính khả dụng*.
2. Tính chi phí prefix cho agent chạy 200 tasks, mỗi task 30 call, prefix 15K token, model $3/M, không cache. Rồi với cache (1 write + 29 read mỗi task). Cache có đáng không?

   Không cache: 200 × 30 × 15,000 × 3/10⁶ = **$270**. Có cache: write = 200 × 15,000 × 1.25 × 3/10⁶ = **$11.25**; read = 200 × 29 × 15,000 × 0.1 × 3/10⁶ = **$26.10**. Tổng ≈ **$37.35** — tiết kiệm ~86%. Cache đáng vì prefix lớn (15K), lặp nhiều (30 call/task), và các turn sát nhau (TTL 5 phút luôn được refresh). Nếu chỉ 2 call/task và các lần gọi cách nhau 20 phút (TTL đã hết): mỗi call đều phải write lại → cache = 200 × 2 × 15K × 1.25 × 3/10⁶ = $22.5 > không cache = 200 × 2 × 15K × 3/10⁶ = $18 — cache **đắt hơn 25%**. Quy tắc: prefix lớn × tần suất lặp cao × khoảng cách gọi &lt; TTL thì cache có lợi.
3. Trong hàm `evaluate()` của skeleton canary (mục 10.5.3), vì sao cần `min_samples = 50` trước khi quyết định rollback? Nếu bỏ điều kiện này sẽ xảy ra gì?

   Vì metric trên ít mẫu là nhiễu thuần. Với success rate 85%, chạy 10 task canary: xác suất thấy ≤ 6 thành công dù agent thực sự ổn là đáng kể (phân phối nhị thức) → rollback sai (false positive), bạn liên tục rollback bundle tốt, không thể deploy gì. Ngược lại 50 mẫu vẫn chưa đủ chặt (chương 8: Wilson CI tại n=50, p̂=0.85 vẫn rộng ±10 điểm), nhưng là tầng bảo vệ đầu; production dùng khoảng tin cậy hoặc kiểm định như mục 10.5.3 ghi chú. Bỏ điều kiện này = hệ rollback tự động hoạt động như máy xóc đĩa.
4. Bạn đo trace một task và thấy wall-clock 120s gồm: 3 span `chat` tổng 30s, 8 span `execute_tool` tổng 85s, 5s queue. Bạn nên tối ưu gì trước, và vì sao không nên đổi model trước?

   Tối ưu **tool** trước: 85/120 ≈ 71% thời gian nằm ở tool call, model chỉ chiếm 25%. Đổi model (nhanh hơn) tác động tối đa ~25% wall-clock; giảm tool latency (parallel hoá các tool độc lập, cache kết quả tool, tăng timeout hợp lý thay vì retry chậm) tác động tới 71%. Đó chính là quy tắc "đo trace trước, tối ưu sau": tối ưu phần chiếm đa số phân phối, không tối ưu phần dễ thấy.
5. Sau một post-mortem SEV2 (hallucination spike do prompt mới), bạn cần làm gì để incident này "trả lương"? Nêu ít nhất 2 hành động cụ thể.

   **Thêm eval case** tái hiện đúng failure mode vào regression suite — sau đó eval gate trong CI sẽ chặn mọi thay đổi harness tái tạo lỗi này trước khi ra production. (2) Cập nhật **runbook** với triệu chứng và bước rollback đã dùng thật (ghi lại thời gian từng bước để giảm MTTR lần sau). (3) Nếu nguyên nhân là model đổi ngầm: thêm kiểm tra model version vào pipeline (pin + verify version trong bundle). Nguyên tắc: mỗi incident làm lớp bảo vệ dày thêm một vòng — nếu post-mortem kết thúc mà eval suite không đổi, incident đó sẽ lặp lại.
6. Vì sao chia traffic canary phải deterministic theo hash session, không random mỗi request?

   Vì một hội thoại nhiều turn phải chạy **cùng một bundle** từ đầu đến cuối: đổi bundle giữa chừng nghĩa là cùng một agent đổi prompt/tool ngay giữa task, hành vi không thể quy về biến thể nào, số liệu canary nhiễm chéo và không còn so sánh được với baseline. Hash session đảm bảo cùng session → cùng bundle, trong khi vẫn đạt tỉ lệ chia mong muốn trên tập hợp session. Đây cũng là lý do `pick_bundle` dùng `int(hashlib.sha256(session_id.encode()).hexdigest(), 16) % 100` — tuyệt đối không dùng `random()`, và cũng không dùng hàm `hash(session_id)` tích hợp của Python vì Python ngẫu nhiên hóa salt của `hash()` mỗi lần khởi động process (khi chạy nhiều worker, cùng một `session_id` sẽ ra giá trị hash khác nhau).

---

## Nguồn tham khảo

- \[1\] Anthropic — "How we built our multi-agent research system" (token giải thích ~80% phương sai hiệu năng) — <https://www.anthropic.com/research/multi-agent-research-system>
- \[2\] Anthropic — "Prompt caching" docs (write 1.25×, read 0.1×, TTL 5 phút, breakpoints, threshold) — <https://platform.claude.com/docs/en/build-with-claude/prompt-caching>
- \[3\] "Your subagent cache expires every 5 minutes" (bẫy sub-agent cache TTL) — <https://dev.to/max_quimby/your-subagent-cache-expires-every-5-minutes-1oa9>
- \[4\] OpenTelemetry — GenAI semantic conventions (span types, `gen_ai.*` attributes, trạng thái Development) — <https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/> và <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md>
- \[5\] "Dynamic Model Routing and Cascading for Efficient LLM Inference: A Survey" (arXiv preprint) — <https://arxiv.org/abs/2603.04445>
- \[6\] MLflow — "LLM SLO Design: Error Budgets" và "Optimizing for cost and intelligence" (Anthropic docs) — <https://mlflow.org/articles/llm-slo-design/> ; <https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence>
- \[7\] Ajayk — "SRE for LLM Apps in 2026: SLOs for TTFT, Provider Outages and Evals" — <https://www.ajayk.sh/blog/sre-for-llm-applications-slos-2026/>
- \[8\] MLflow — "Braintrust vs LangSmith vs Langfuse (and MLflow) for Agent Observability" — <https://mlflow.org/articles/braintrust-vs-langsmith-vs-langfuse-agent-observability/>
- \[9\] Google SRE Workbook — Canarying Releases — <https://sre.google/workbook/canarying-releases/>