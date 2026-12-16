---
title: "Chương 11: Kiến trúc AI Agent Harness — Năng lực Kiến trúc sư"
seoTitle: "Chương 11: Kiến trúc AI Agent Harness — Năng lực Kiến trúc sư"
seoDescription: "Khi bạn xây một căn nhà (một agent, một harness), bạn tự quyết mọi thứ: dùng gạch gì, cửa hướng nào. Khi bạn xây khách sạn (một platform phục vụ nhiều đội),…"
datePublished: 2026-12-16T04:31:45.608Z
cuid: cmxpmvk69000302ld26zhcy89
slug: chuong-11-kien-truc-ai-agent-harness-nang-luc-kien-truc-su
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/9c495e7f-3291-4d90-8815-7b8268afc8d3.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/9c495e7f-3291-4d90-8815-7b8268afc8d3.png
tags: enterprise, software-architecture, system-design, ai-agents

---

> **Trong chương này** Đến đây bạn xây được **một** harness giỏi. Câu hỏi của kiến trúc sư khác hẳn: làm sao **50 đội trong doanh nghiệp** đều xây được harness giỏi mà không lặp lại 50 lần? Chương này là **bản vẽ tổng thể của toà nhà**, không phải của một căn hộ: từ yêu cầu chức năng/phi chức năng, clean architecture và Domain-Driven Design, control plane / execution plane, multi-tenancy, model-agnostic interface và plugin architecture, đến quyết định build-vs-buy có chữ ký, ADR (Architecture Decision Record), và capstone 7 — Enterprise Multi-Runtime Agent Platform kèm bộ tài liệu kiến trúc và phương pháp review.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Trích xuất **yêu cầu chức năng (F)** và **phi chức năng (NFR)** cho một agent platform, chuyển mỗi NFR thành chỉ số đo được và quyết định kiến trúc tương ứng.
- Áp dụng **clean architecture** và **Domain-Driven Design (DDD)** cho harness: phân tầng domain/application/infrastructure, định nghĩa bounded context, và giải thích khác biệt so với một ứng dụng Spring Boot.
- Thiết kế **control plane / execution plane** tách rời, giao tiếp event-driven, với idempotency và at-least-once delivery.
- Chọn mô hình **multi-tenancy** (silo/pool) theo yêu cầu compliance, và thiết kế cloud-native deployment.
- Thiết kế **model-agnostic interface**, **runtime adapter** và **plugin architecture** với điểm mở rộng chuẩn hoá.
- Ra quyết định **build-vs-buy** bằng khung tiêu chí, viết **ADR** hoàn chỉnh theo format Nygard, và phân tích trade-off bằng số.
- Hoàn thành capstone 7: tài liệu kiến trúc cho Enterprise Multi-Runtime Agent Platform, kèm template, reference architecture và checklist review.

## 11.1 Yêu cầu chức năng và phi chức năng — bản vẽ bắt đầu từ nhu cầu

### 11.1.1 Trực giác: xây khách sạn hay xây nhà phố?

Khi bạn xây một căn nhà (một agent, một harness), bạn tự quyết mọi thứ: dùng gạch gì, cửa hướng nào. Khi bạn xây **khách sạn** (một platform phục vụ nhiều đội), bài toán đổi hẳn: bao nhiêu sao? khách đóng cột phòng riêng được không? cháy thì thoát thế nào? điện nước có công tơ riêng từng phòng không?

Đó chính là khác biệt giữa **yêu cầu chức năng** (Functional requirements — F) và **yêu cầu phi chức năng** (Non-functional requirements — NFR):

- **F**: hệ thống *làm được gì* — chạy agent, gọi tool, lưu memory, thu kết quả.
- **NFR**: hệ thống *hoạt động thế nào khi làm* — nhanh cỡ nào, tin cậy cỡ nào, chi phí bao nhiêu, an toàn ra sao, đổi model có đau không.

> **Hiểu lầm phổ biến** Sai lầm số một của engineer chuyển lên architect: viết thật kỹ phần F rồi viết một dòng "hệ thống phải nhanh và ổn định" cho NFR. NFR không đo được thì không thi hành được. "Nhanh" không phải yêu cầu; "p95 latency &lt; 2 giây cho bước agent, đo trên trace" mới là yêu cầu. Mỗi NFR phải đi kèm **chỉ số đo** và **quyết định kiến trúc nó ép ra**.

### 11.1.2 NFR đặc thù của agent platform

Platform agent thừa hưởng các NFR quen thuộc của hệ phân tán (độ tin cậy, latency, bảo mật), nhưng thêm ba loại mà hệ thống truyền thống không có:

1. **Chi phí biến động theo hành vi model.** Một agent có thể tiêu 3K token hoặc 300K token cho cùng một yêu cầu, tuỳ model tự chọn lộ trình. Chi phí không còn là hàm của số request mà là hàm của *hành vi sinh* — bạn phải thiết kế quota theo token, không chỉ theo request.
2. **Khả năng thay model (model portability).** Để đo chi phí đổi nhà cung cấp, thử chạy một task qua hai adapter rồi so schema gọi tool, cách đếm token và sự kiện stream. LiteLLM minh họa cách dùng một giao diện cho nhiều provider<sup>[9]</sup>. Vẫn cần test hợp đồng cho từng model.
3. **Tuân thủ và khả năng giải trình.** Agent chạy tool thật, đụng dữ liệu thật. Mọi quyết định của agent phải còn dấu vết audit được, và dữ liệu phải nằm đúng chỗ quy định (data residency).

Bảng dưới là **khởi điểm F/NFR** cho một agent platform doanh nghiệp — bạn nên copy về rồi điều chỉnh số theo bối cảnh của mình:

| Loại | Yêu cầu | Chỉ số đo | Quyết định kiến trúc liên quan |
| --- | --- | --- | --- |
| F | Chạy agent đa runtime (Claude Code, Codex, SDK tự viết) | Số runtime được hỗ trợ qua cùng API | Runtime adapter layer (mục 11.5) |
| F | Agent gọi tool nội bộ và SaaS bên ngoài | Danh mục tool đăng ký được, có schema | Tool registry + MCP integration |
| F | Session dài chạy được nhiều ngày | Checkpoint/resume thành công | Durable state store, event-sourced |
| NFR | Độ tin cậy | p99 thành công ≥ 99,5% / error budget | Retry, checkpoint, at-least-once delivery |
| NFR | Latency | p95 mỗi bước agent &lt; 2 s (không tính inference dài) | Pool inference gần, async event bus |
| NFR | Chi phí | Chi phí/token giảm ≥ 30% sau 6 tháng; hạn mức theo team | Token-based quota, model routing, caching |
| NFR | Khả năng thay model | Đổi provider trong &lt; 1 sprint, không sửa domain code | Model-agnostic gateway + LLMPort (mục 11.5) |
| NFR | Bảo mật/tuân thủ | 100% tool call có audit trail; dữ liệu EU ở EU | Control plane policy engine, silo tenancy |
| NFR | Khả năng mở rộng | 100 tenants, burst 10× không vi phạm SLO | Multi-tenancy isolation (mục 11.4) |

### 11.1.3 Nguyên tắc kiến trúc (architecture principles)

**Nguyên tắc kiến trúc** là những quy tắc số ít mà mọi quyết định sau này phải tôn trọng. Chúng không phải khẩu hiệu treo tường — mỗi nguyên tắc phải có khả năng *loại bỏ* một phương án. Ví dụ năm nguyên tắc cho agent platform:

1. **Domain thuần tuý.** Code agent loop không import SDK của provider nào. Nếu một PR làm domain phụ thuộc Anthropic SDK, nguyên tắc này phải đủ sức để bị từ chối.
2. **Ranh giới trách nhiệm, không phải ranh giới deployment.** Control plane và execution plane tách theo *trách nhiệm*; có thể bắt đầu là hai module trong một binary, tách service khi tải đòi hỏi (hiểu lầm rất phổ biến là nghĩ phải tách service ngay).
3. **Mọi side effect đi qua port.** Gọi model, gọi tool, ghi memory, phát event — tất cả qua interface khai báo trước, để test bằng fake và hoán đổi bằng adapter.
4. **Mọi quyết định khó đảo chiều phải có ADR.** Xem mục 11.6.
5. **Eval là hạ tầng, không phải phụ kiện.** Không platform nào đáng tin nếu không đánh giá được thay đổi — điều này nối thẳng về Chương 8.

> **Cách nhớ** Nguyên tắc tốt có dạng "chọn A thay vì B, vì C". "Code sạch đẹp" không phải nguyên tắc. "Domain không phụ thuộc infrastructure, để đổi model chỉ là thay adapter" mới là nguyên tắc — nó buộc bạn từ chối một PR cụ thể.

## 11.2 Clean architecture và DDD cho harness

### 11.2.1 Trực giác: ổ cắm điện chuẩn

Bạn có 5 thiết bị điện (model providers) với 5 kiểu phích cắm khác nhau. Có hai cách: đập tường lắp lại ổ mỗi khi đổi thiết bị, hoặc làm **ổ cắm chuẩn cố định trong nhà** và đổi *phích chuyển* bên ngoài. Clean architecture chọn cách hai:

- Trong nhà (domain) là không gian ổn định — agent loop, task, policy nghiệp vụ.
- Ổ cắm chuẩn là **port** — interface khai báo trước.
- Phích chuyển là **adapter** — code gắn từng thế giới ngoài vào port.

Điểm tinh vi mà người mới hay bỏ qua: adapter thật sự *biến đổi giao thức* (JSON schema tool-calling khác nhau, streaming SSE khác nhau, error code khác nhau), không chỉ đổi hình dáng. Chương 2 đã dạy model adapter ở mức runtime; ở đây ta nâng lên mức kiến trúc tổ chức.

### 11.2.2 Phân tầng cho harness

Hình dưới ánh xạ ba tầng clean architecture sang các thành phần harness bạn đã biết từ các tập trước.

![Hình 11.1: Ánh xạ tầng clean architecture (domain → application → ports → infrastructure) sang các thành phần harness: agent loop, session lifecycle, ports chuẩn, và các adapter model/memory/bus/sandbox. Mũi tên phụ thuộc luôn hướng vào trong.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/9c495e7f-3291-4d90-8815-7b8268afc8d3.png align="center")

Đọc hình 11.1 như sau: **Tầng Domain** (trong cùng, xanh dương) chứa agent loop (quyết định → hành động → kiểm tra), task và policy nghiệp vụ — code thuần, không import SDK provider nào. **Tầng Application** (cam) chứa session lifecycle (tạo, resume, checkpoint) và run orchestration (ngân sách, timeout, retry, human gate) — đây là các use case của hệ thống. **Ports** (vàng) là năm interface chuẩn: `LLMPort`, `ToolRegistryPort`, `MemoryPort`, `EventBusPort`, `SandboxPort`. **Tầng Infrastructure** (xám) là các adapter cài port: model adapter cho Anthropic/OpenAI/Bedrock, memory adapter cho Postgres/Redis, event bus Kafka, sandbox container. Toàn bộ mũi tên phụ thuộc hướng **vào trong**: infrastructure biết port, domain không biết infrastructure<sup>[5]</sup>.

```python
# Port khai báo trong domain/application — không import SDK nào
from typing import Protocol, AsyncIterator
from mydomain.messages import Message, ModelReply, ToolCall

class LLMPort(Protocol):
    async def complete(
        self, messages: list[Message], tools: list[dict]
    ) -> ModelReply: ...
    def stream(
        self, messages: list[Message], tools: list[dict]
    ) -> AsyncIterator[ModelReply]: ...

# Adapter infrastructure — nơi duy nhất biết Anthropic SDK
class AnthropicAdapter(LLMPort):
    def __init__(self, client, model: str):
        self._client = client
        self._model = model

    @staticmethod
    def _to_anthropic(msg: Message) -> dict:
        return {"role": msg.role, "content": msg.content}

    @staticmethod
    def _from_anthropic(resp) -> ModelReply:
        text = "".join(b.text for b in resp.content if b.type == "text")
        calls = [
            ToolCall(id=b.id, name=b.name, arguments=b.input)
            for b in resp.content if b.type == "tool_use"
        ]
        return ModelReply(text=text, tool_calls=calls)

    async def complete(
        self, messages: list[Message], tools: list[dict]
    ) -> ModelReply:
        resp = await self._client.messages.create(
            model=self._model,
            max_tokens=2048,
            messages=[self._to_anthropic(m) for m in messages],
            tools=tools,
        )
        return self._from_anthropic(resp)

    async def stream(
        self, messages: list[Message], tools: list[dict]
    ) -> AsyncIterator[ModelReply]:
        async with self._client.messages.stream(
            model=self._model,
            max_tokens=2048,
            messages=[self._to_anthropic(m) for m in messages],
            tools=tools,
        ) as s:
            async for delta in s.text_stream:
                yield ModelReply(text=delta, tool_calls=[])
            final = self._from_anthropic(await s.get_final_message())
            if final.tool_calls:
                yield ModelReply(text="", tool_calls=final.tool_calls)
```

Chỉ ghép các đoạn văn bản một lần. Sau khi stream kết thúc, gom các yêu cầu gọi công cụ và giữ nguyên ID. Thử cả phản hồi chỉ có hai lệnh và phản hồi có văn bản kèm lệnh. Kết quả sau khi ghép phải tương đương `complete`. Ví dụ giả định messages chỉ gồm các lượt user và assistant theo schema của nhà cung cấp. Tách system thành tham số riêng, chuyển kết quả ở Chương 2 thành block tool_result với tool_use_id trước khi gửi.

Điểm mấu chốt của ví dụ: cả hai hàm chuyển đổi `_to_anthropic()` và `_from_anthropic()` đều nằm hoàn toàn **bên trong** `AnthropicAdapter` — các lớp domain (`Message`, `ModelReply`, `ToolCall`) giữ nguyên 100% tính độc lập, không hề biết đến Anthropic SDK. Nhờ đó, mọi chi tiết riêng của provider (schema tool-calling, streaming SSE, error code) bị "dịch" thành ngôn ngữ chung ngay tại ranh giới adapter.

### 11.2.3 So sánh với Java/Spring Boot

Nếu bạn đến từ thế giới doanh nghiệp Java, mọi thứ trên đã quen — mô hình Ports & Adapters (Hexagonal Architecture) ánh xạ trực tiếp sang Spring Boot, chỉ đổi tên<sup>[6]</sup>. Bảng đối chiếu:

| Khái niệm agent harness | Tương đương Spring Boot | Khác biệt đáng chú ý |
| --- | --- | --- |
| `LLMPort`, `MemoryPort` | Interface trong tầng service, `@Repository`/`@Client` | Port agent mang tính **streaming và xác suất** — reply có thể là tool call, không phải giá trị trả về cố định |
| Model adapter | Client cho dịch vụ ngoài (REST client) | Adapter phải chuẩn hoá schema tool-calling, SSE format, thinking tokens — vốn không có hợp đồng chung giữa providers<sup>[8]</sup> |
| Composition root chọn adapter theo config | Spring DI container (`@Bean` theo profile) | Giống nhau gần như hoàn toàn — đây là sự chuyển giao trực tiếp |
| Domain: agent loop, task, policy | Domain service thuần | Agent loop là **vòng lặp tự định hướng** — model tự chọn bước tiếp theo; workflow engine truyền thống là code path định trước. Anthropic phân biệt rõ "workflow" (định trước) với "agent" (tự định hướng) trong khuyến nghị thiết kế<sup>[7]</sup> |
| Policy engine trong control plane | Spring Security + policy filter | Agent policy kiểm cả *hành vi sinh* (quota theo token, tool permission động), không chỉ route vào |
| Event bus phát step event | `ApplicationEventPublisher` / Kafka binder | Consumer cùng đọc một stream: audit, billing, eval — giống kiến trúc event-driven quen thuộc |

Hiểu lầm cần phá: **kiến trúc agent platform không phải microservices cộng thêm LLM**. Phần tổ chức phân tầng, DI, event bus là kế thừa trực tiếp; nhưng tính xác suất (cùng input, output khác nhau, chi phí khác nhau) và vòng lặp tự định hướng đòi hỏi thêm layer kiểm soát (budget, human gate, eval) mà hệ thống deterministic không có.

### 11.2.4 Bounded context theo DDD

**Domain-Driven Design (DDD)** — thiết kế phân rã domain thành các **bounded context** (ngữ cảnh bị chặn biên): mỗi context sở hữu ngôn ngữ và mô hình riêng, giao tiếp qua hợp đồng. Cho một agent platform, phân rã tự nhiên là bốn context:

- **Harness context**: agent loop, session, skill, tool registry — "cách agent chạy".
- **Eval context**: dataset, grader, benchmark, kết quả chạy — "cách biết agent tốt". Lưu ý ngữ nghĩa *chạy thử* của eval khác hẳn ngữ nghĩa *chạy thật* của harness — trộn chung model sẽ sinh khái niệm lai khó bảo trì.
- **Observability context**: trace, log, metric, chi phí — "cách nhìn agent chạy".
- **Policy context**: quyền, quota, approval, audit — "cách bị cho phép chạy".

Bốn context trao đổi qua hợp đồng dữ liệu (trace id, run id) chứ không chia bảng database. Đây chính là nguyên tắc "context engineering" ở mức kiến trúc: mỗi context chỉ thấy phần thế giới nó cần.

## 11.3 Control plane / execution plane và distributed systems

### 11.3.1 Trực giác: sân bay

Tháp điều khiển cấp hành lang bay và theo dõi chuyến bay. Nếu tháp tạm ngừng, chuyến đang bay có thể tiếp tục theo kế hoạch đã cấp trong giới hạn an toàn. Với hệ đa tenant, Microsoft mô tả việc tách quản lý tenant khỏi xử lý yêu cầu<sup>[2]</sup>. Trong kiến trúc minh họa ở đây, control plane quản lý quyền và hạn mức, còn worker chạy task. Tham khảo thêm kiến trúc chat của Microsoft Foundry để đối chiếu cách phân vùng mạng và truy cập dữ liệu<sup>[3]</sup>.

Phân bổ trách nhiệm cụ thể:

- **Control plane sở hữu**: (a) provisioning tenant, (b) policy engine + RBAC, (c) quota/rate limit, (d) agent registry + versioning, (e) tổng hợp observability.
- **Execution plane sở hữu**: worker chạy agent loop, tool executor, vector store, sandbox.

![Control plane quyết định quyền và điều phối công việc cho execution plane.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/e9f28329-52b9-4f16-92f4-54b33fafa02d.png align="center")

Đọc sơ đồ: luồng **phía trước** (xin phép, check hạn mức) đi qua control plane; luồng **công việc thật** (enqueue, chạy loop, gọi tool) nằm trong execution plane; mọi sự kiện step phát ra bus để các consumer (audit, billing, eval) đọc song song — không ai gọi chéo sang plane kia.

### 11.3.2 Event-driven giữa hai plane và distributed systems

Giao tiếp hai plane nên đi qua **event bus/queue**, không gọi chéo. Lý do: một step event của agent thường có nhiều consumer cùng cần (audit trail, billing, eval sampling, dashboards) — publish/subscribe cho phép thêm consumer mà không sửa worker. Với agent chạy dài (nhiều ngày, nhiều context window), mỗi step phát event và consumer tiến trình state; durable workflow engine kiểu Temporal lo checkpoint/resume.

Ba khái niệm hệ phân tán bạn **bắt buộc** phải nail trước khi deploy:

1. **At-least-once delivery**: bus đảm bảo mỗi event đến ít nhất một lần — nghĩa là *có thể* đến hai lần. Hệ quả: mọi consumer phải **idempotent** (chạy hai lần cho cùng event cho ra cùng kết quả). Ví dụ: ghi billing theo `event_id` làm khoá upsert, không phải cộng dồn.
2. **Idempotency ở worker**: khi retry sau timeout, worker có thể đã gọi tool rồi. Dùng idempotency key cho tool call có side effect (gửi email, tạo ticket) — tool registry nên yêu cầu khai báo tính idempotent của từng tool.
3. **Consistency**: state của session (checkpoint) và event stream có thể lệch nhau trong khoảnh khắc. Chấp nhận eventual consistency cho analytics; dùng single-writer (chỉ worker sở hữu session được ghi checkpoint) để tránh xung đột.

> **Hiểu lầm phổ biến** "Control plane và execution plane phải là hai service riêng, hai cluster riêng." Sai ở mức khởi đầu. Ranh giới đầu tiên là **ranh giới trách nhiệm trong code** — hai module không import chéo, giao tiếp qua interface. Tách deployment là bước sau, do tải và failure isolation đòi hỏi. Tách sớm quá là trả giá vận hành không cần thiết.

## 11.4 Multi-tenancy, cloud-native và enterprise integration

### 11.4.1 Trực giác: chung cư và biệt thự

**Multi-tenancy** (đa người thuê): nhiều khách hàng dùng chung một platform. Hai mô hình cực:

- **Pool** (chung cư): mọi tenant chia sẻ inference pool và hạ tầng. Rẻ — bạn trả 1× chi phí cho 10 tenant. Nhưng tenant A chạy burst làm tenant B chậm — hiện tượng **noisy neighbor** (hàng xóm ồn ào).
- **Silo** (biệt thự): mỗi tenant có pool riêng. Đắt (10×) nhưng cô lập tuyệt đối, compliance dễ chứng minh.

AWS mô tả các nguyên tắc cô lập tenant trong SaaS Lens<sup>[4]</sup>. Với ví dụ 20 đội của chương này, ta chọn pool cho nhóm thông thường và silo riêng cho hai đội có yêu cầu lưu trú dữ liệu. Trong pool, kết hợp namespace, ResourceQuota, NetworkPolicy và đo mức sử dụng từng tenant. Mỗi lớp kiểm soát giải quyết một rủi ro riêng.

**Ví dụ có số.** Một inference pool phục vụ 3 tenant, mỗi tenant dùng trung bình 30% → chi phí GPU cố định $1\times$. Chuyển cả 3 sang 3 silo riêng → chi phí $3\times$. Nếu tenant A thường xuyên chạy burst gây p95 latency tăng 300 ms cho B và C, trong khi SLO của bạn là p95 &lt; 2 s và hệ thống đang rung quanh 1,9 s → chắc chắn vi phạm SLO. Quyết định kiến trúc: tách riêng A sang một silo dedicated ($1\times$ GPU), giữ B và C ở pool chung. Nếu giữ nguyên kích thước pool chung ($1\times$), tổng chi phí sẽ là $1\times + 1\times = 2\times$ (**tăng 100%** so với 1 pool ban đầu); nếu thu gọn pool chung xuống còn 2/3 kích thước cho vừa 2 tenant ($0{,}67\times$), tổng chi phí là $0{,}67\times + 1\times = 1{,}67\times$ (**tăng ~67%** — vẫn tiết kiệm hơn nhiều so với tách cả 3 sang silo $3\times$). Đổi lại, SLO của B và C được bảo vệ. Đây là bài toán trade-off cost/isolation **có số**, không cảm tính.

Mức isolation của **dữ liệu** là trục độc lập với mức isolation của **tính toán**: row-level (mọi tenant chung bảng, có `tenant_id`) → schema riêng → database riêng. Càng xuống dưới càng đắt và càng dễ chứng minh với auditor.

| Mô hình | Isolation tính toán | Isolation dữ liệu | Chi phí tương đối | Dùng cho |
| --- | --- | --- | --- | --- |
| Pool toàn phần | Chia sẻ inference pool | Row-level + `tenant_id` | 1× | Tenant nội bộ, dev/test |
| Pool có quota | Chia sẻ + token bucket per tenant | Schema riêng | ~1,2× | Hầu hết tenant production |
| Silo | Dedicated pool + namespace riêng | Database riêng | N× | Regulated, data residency |

### 11.4.2 Cloud-native deployment

**Cloud-native** nghĩa là thiết kế để hạ tầng co giãn và hỏng một phần không giết chết hệ thống. Bốn yêu cầu cụ thể cho agent platform:

1. **Stateless control plane.** Control plane giữ state trong Postgres/Redis, không phải trong RAM của pod — scale ngang được, restart không mất gì.
2. **Container + autoscaling worker.** Worker chạy agent đóng gói container, scale theo độ dài queue. Lưu ý đặc thù agent: mỗi run là một phiên dài phút-giờ, nên scale-down phải đợi run xong (graceful drain), và autoscaler phải tính theo *số run đang chạy*, không phải chỉ CPU.
3. **Sandbox một lớp nữa.** Tool executor chạy trong sandbox (container/gVisor) — nối tiếp nguyên tắc defense-in-depth từ Chương 9.
4. **Config và secrets qua control plane**, không bake vào image — một image, nhiều tenant, nhiều policy.

### 11.4.3 Enterprise integration

Platform không sống một mình trong doanh nghiệp. Ba điểm tích hợp bắt buộc:

- **SSO/IdP**: đăng nhập qua SAML/OIDC của công ty; RBAC map sang nhóm IdP, không quản user riêng.
- **Audit trung tâm**: mọi step event chảy về audit store trung tâm, gắn `tenant_id`, `user_id`, `agent_version` — đây là điều kiện để trả lời câu hỏi "tại sao agent làm việc X ngày 3 tháng trước".
- **Data residency**: với tenant EU, dữ liệu và inference phải ở EU. Đây là YÊU CẦU NFR ép quyết định tenancy: phải silo hoặc chọn region deployment.

## 11.5 Model-agnostic, runtime adapters và plugin architecture

### 11.5.1 Model-agnostic interface: hơn một wrapper API

Mục tiêu: gọi bất kỳ model nào mà không đổi code domain. Thực tế thị trường đã chuẩn hoá phần lớn qua **OpenAI-compatible API**. Hai mẫu triển khai phổ biến:

- **LiteLLM**: gateway self-hosted, hỗ trợ 100+ provider, theo dõi và chặn chi tiêu theo key/team/model, chạy được trong mạng air-gapped<sup>[8]</sup>.
- **OpenRouter**: managed aggregator, 500+ model, một base URL<sup>[8]</sup>. Có thể xếp lớp LiteLLM trên OpenRouter để vừa có governance chi tiêu vừa có danh mục rộng.

Nhưng **model-agnostic không dừng ở wrapper API**. Ba điểm nghẽn phải chuẩn hoá riêng (đã nhắc ở 11.2, nêu rõ ở đây):

1. **Tool-calling schema** khác nhau giữa providers — adapter phải dịch schema chung ↔ schema riêng, và phải test cả hai chiều.
2. **Streaming format** (SSE) khác nhau — chunking, event type, lỗi giữa stream.
3. **Thinking/reasoning tokens** không có hợp đồng chung — model nào nghĩ lộ, model nào giấu, chi phí đếm khác nhau.

Và lớp thứ tư mà engineer hay quên: **hành vi**. Cùng một harness chạy trên hai model cho hai hành vi khác nhau (tool selection, độ dài, mức tự tin). Nên một platform model-agnostic thật sự phải kèm **eval per model** — đây là lý do eval context ở 11.2.4 tồn tại. Hiểu lầm phổ biến là coi "model-agnostic = đổi base URL": đổi xong mà không chạy lại eval suite là platform của bạn đang âm thầm degrade.

### 11.5.2 Runtime adapter đa harness

Chương 6 đã dạy runtime adapter để điều phối Claude Code + Codex CLI. Ở mức platform, adapter layer này trở thành một sản phẩm nội bộ: đội nào trong công ty cũng gọi cùng một API `submit_task`, bất kể task đó cuối cùng chạy trên runtime nào. Adapter chuẩn hoá: format brief → lệnh riêng runtime, thu kết quả → schema chung, timeout/retry/isolation thống nhất. Kết hợp với model gateway, bạn có hai tầng hoán đổi độc lập: **đổi model không đụng runtime, đổi runtime không đụng model**.

### 11.5.3 Plugin architecture

**Plugin architecture** cho phép nạp/tháo capability (tool, hook, skill) mà không sửa core. Bốn yêu cầu để nó không thành thảm hoạ:

1. **Declaration-first**: plugin khai báo qua manifest (tool/hook/skill + schema + version), không tự ý can thiệp ngầm vào core.
2. **Sandbox boundary**: plugin không chạy cùng process không cách ly — đây là anti-pattern nguy hiểm nhất (một plugin xấu đọc biến môi trường của toàn platform).
3. **Versioned**: manifest có version; control plane registry giữ các version, cho phép rollback.
4. **Hot-load có kiểm soát**: nạp nóng qua control plane phê duyệt, không phải ai cũng deploy được plugin.

Thiết kế **điểm mở rộng** phải làm *sớm*. Không khai báo extension point từ đầu, platform sẽ hoá cục đá — đội đầu tiên cần hook kỳ lạ sẽ fork cả core. Đó là hiểu lầm "plugin là chuyện sau này" cần phá ngay ở đây.

![Runtime dùng giao diện chung để kết nối các plugin với nhà cung cấp bên ngoài.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/17514d39-52df-41eb-a67e-15351c1e8d24.png align="center")

## 11.6 Build-vs-buy, ADR và trade-off analysis

### 11.6.1 Trực giác: sửa xe hay mua xe

Khi so sánh tự xây với mua nền tảng, hãy ước tính riêng công phát triển, trực vận hành và chi phí chuyển đổi. Với mỗi phương án, chỉ định ai chịu trách nhiệm về memory, governance, eval và orchestration. Dùng hướng dẫn về lựa chọn xây hoặc mua phần mềm của chính phủ Anh làm khung câu hỏi<sup>[10]</sup>.

Hai câu hỏi kiểm tra trước khi quyết build (theo tinh thần của bài viết): đội có nhân lực duy trì **eval harness** không? Có quyền vận hành **model gateway** không? Nếu câu nào cũng "không", hướng build đang tự hủy.

Khung quyết định:

| Tiêu chí | Build | Buy | Adapt framework mã nguồn mở |
| --- | --- | --- | --- |
| Chi phí năm 1 | Cao nhất (nhóm core) | Thấp nhất (phí thuê) | Trung bình (fork + tuỳ biến) |
| Chi phí 3 năm | Cao, tăng dần | Trung bình, phụ thuộc hoá đơn | Trung bình–cao nếu tự lo eval/governance |
| Kiểm soát | Tuyệt đối | Theo roadmap vendor | Cao trên phần fork |
| Tốc độ ra thị trường | Chậm nhất (12–18 tháng) | Nhanh nhất (tuần) | Nhanh (tháng) |
| Chi phí ẩn hay bị bỏ qua | Memory, governance, eval, orchestration | Vendor lock-in, giới hạn tuỳ biến | Chi phí theo dõi upstream, rebase |
| Yêu cầu năng lực nội bộ | Đội platform riêng | Đội integration | Đội hiểu sâu framework |

Hình dưới minh hoạ chi phí tích luỹ 3 năm của ba hướng — dữ liệu minh hoạ theo mô hình trên (đội 5 kỹ sư), nhưng **hình dạng** đường là điều cần nhớ: build thấp chỉ nếu bạn bỏ sót chi phí ẩn, còn trên 3 năm khoảng cách thu hẹp nhanh.

![Hình 11.2: Chi phí tích luỹ 3 năm (USD nghìn, minh hoạ) của ba hướng đầu tư: tự build, adapt framework mã nguồn mở, mua platform thương mại. Chú ý chi phí ẩn của build — memory, governance, eval, orchestration — thường bị thiếu sót trong ngân sách năm 1.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/f53cc9ef-e185-4c14-bb53-1b663f275a32.png align="center")

> **Ví dụ 11.1: Quyết định cho một đội 8 người, ngân sách 1 năm** Các số sau là giả định để luyện cách lập ADR. Đội 8 kỹ sư cần platform cho 20 đội nội bộ trong 18 tháng. Chấm theo khung: (1) Tự build — cần 4 kỹ sư platform chuyên trách, 12–18 tháng ra bản đầu, chi phí ẩn eval/governance dễ bị bỏ sót; năm 1 ước ~$500K nội bộ. (2) Mua — ra production trong 1 tháng, ~$15K/tháng = $180K/năm, nhưng 20 đội nội bộ đòi hỏi tuỳ biến vượt mức platform thương mại cho phép. (3) Adapt framework mã nguồn mở — fork một runtime harness đã có, tự viết eval + gateway governance, 3 tháng ra bản đầu, ~$250K năm 1. Kết luận hợp lý: **adapt**, với ADR ghi rõ lý do và điều kiện xét lại (ví dụ: nếu hoá đơn model vượt $50K/tháng thì xét thêm gateway mua).

### 11.6.2 ADR — bộ nhớ quyết định của tổ chức

**Architecture Decision Record (ADR)** là bản ghi **bất biến, đánh số** của một quyết định kiến trúc đã có, kèm lý do. Format Nygard 5 mục: Title, Status, Context, Decision, Consequences; quy ước: file `doc/adr/0001-...md`, đánh số tăng dần, status lifecycle proposed → accepted → superseded, và khi có quyết định mới thì *không sửa* file cũ mà tạo file mới rồi cập nhật status của file cũ<sup>[1]</sup>. MADR là biến thể bổ sung "decision drivers" và bảng options kèm pros/cons khi cần ghi phương án bị loại.

> **Hiểu lầm phổ biến** ADR không phải giấy tờ hành chính, và không phải tài liệu *proposal*. ADR ghi quyết định **đã có**. Quyết định sai mà không ghi lại sẽ bị lặp lại; ADR là bộ nhớ dài hạn của tổ chức — năm sau, người mới đọc `doc/adr/` hiểu vì sao platform như vậy thay vì hỏi ngược người đã nghỉ việc.

> **Ví dụ 11.2: Một ADR hoàn chỉnh**
>
> ```markdown
> # ADR-0007: Chọn multi-runtime adapter thay vì khoá một harness
>
> ## Status
> Accepted (2026-11-20). Supersedes ADR-0003 ("Chuẩn hoá trên Claude Code").
>
> ## Context
> 20 đội nội bộ cần chạy agent. Nhu cầu chia 3 nhóm: coding (Claude Code
> mạnh nhất), automation/pipeline (Codex CLI đã sẵn trong hạ tầng OpenAI),
> và phân tích dữ liệu (SDK tự viết, cần kiểm soát chi phí). Mỗi đội cần
> đổi model mà không viết lại luồng phê duyệt và audit. Khoá một harness
> nghĩa là mỗi đội phải dùng runtime kém tối ưu cho bài toán của mình,
> và mỗi lần thị trường dịch chuyển ta trả giá migration.
>
> ## Decision
> Xây runtime adapter layer chuẩn hoá interface `submit_task` / `get_result`,
> hỗ trợ 3 runtime (Claude Code, Codex CLI, internal SDK) phía sau cùng API.
> Adapter chịu trách nhiệm: dịch brief → lệnh runtime, chuẩn hoá kết quả
> → schema chung, timeout/retry, isolation bằng git worktree.
>
> ## Options bị loại
> 1. *Khoá Claude Code*: đơn giản nhất, nhưng 7/20 đội cần Codex pipeline
>    đã có hạ tầng; chi phí migration sau này cao hơn chi phí adapter.
> 2. *Cho mỗi đội tự chọn harness, không chuẩn hoá*: nhanh ngắn hạn,
>    sinh 20 cách thu kết quả, không audit được tập trung — vi phạm
>    nguyên tắc "mọi side effect đi qua port".
>
> ## Consequences
> Dễ chịu: thêm runtime mới chỉ là thêm adapter; đổi harness của một đội
> không đụng đội khác. Khó chịu: mọi tính năng mới của runtime phải chờ
> được chuẩn hoá trong adapter (độ trễ 2–4 tuần); cần bộ contract test
> cho từng adapter; chi phí bảo trì ~0,5 kỹ sư chuyên trách.
> Điều kiện xét lại: nếu một runtime chiếm >90% workload trong 6 tháng,
> xem xét đơn giản hoá.
> ```

### 11.6.3 Trade-off analysis có số

Mỗi trade-off lớn nên trình bày bằng ba số: chi phí, chỉ số risk, thời gian. Ba trade-off cốt lõi của chương này:

- **Pool vs silo**: chi phí 1× vs N×; risk: vi phạm SLO khi noisy neighbor (ví dụ 11.4.1) vs risk compliance khi không đủ isolation.
- **Build vs buy**: chi phí 3 năm (hình 11.2) vs vendor lock-in; thời gian ra thị trường tháng vs tuần.
- **Tối ưu sớm vs tối ưu sau**: chi phí thiết kế extension point sớm (~2 tuần) vs chi phí fork core sau này (tháng).

Công thức trình bày trade-off cho ban lãnh đạo kỹ thuật: một câu phát biểu vấn đề → bảng 3 phương án × 3 số → một câu khuyến nghị + một câu điều kiện đảo chiều. Không hơn — quyết định là việc của ban lãnh đạo, việc của bạn là làm cho quyết định đó có số.

## 11.7 Capstone 7: Enterprise Multi-Runtime Agent Platform

### 11.7.1 Tổng quan bài toán

Xây platform phục vụ 20 đội nội bộ, 3 nhóm bài toán (coding, automation, phân tích dữ liệu), với các ràng buộc: SSO công ty, audit trung tâm, data residency EU cho 2 đội regulated, ngân sách platform 2 kỹ sư chuyên trách. Đây là bài toán tổng hợp mọi mục của chương — mỗi quyết định dưới đây là một ADR.

### 11.7.2 Kiến trúc đích (reference architecture)

**Bước 1. Cấp quyền và chọn vùng chạy**

![Control plane xác minh tenant, kiểm tra quyền và quota rồi định tuyến 18 đội vào pool và 2 đội vào silo EU.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/c13f4cbe-a59a-4b9b-8552-3a44fb5d6a58.png align="center")

Control plane dùng Postgres và Redis để lưu trạng thái ngoài tiến trình. Nhóm phân tích dữ liệu EU dùng SDK nội bộ. API chung không yêu cầu chuyển nội dung nhạy cảm ra ngoài EU. Khi không xác minh được quyền, dừng trước khi khởi tạo worker.

**Bước 2. Chạy task và ghi nhận sự kiện**

![Hai vùng thực thi có sandbox, model gateway và checkpoint riêng. Silo EU chỉ gửi metadata được phép sang event bus phục vụ audit, billing và eval.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/e23fc07f-85c9-4ab3-bd6b-6bdefa56a398.png align="center")

Mỗi sự kiện mang tenant ID, run ID và event ID để consumer nhận diện bản gửi lặp. Lưu nội dung checkpoint của nhóm EU trong vùng đã phê duyệt và kiểm tra danh sách trường được phép trước khi phát sự kiện.

Bốn quyết định kiến trúc chính (mỗi cái một ADR): (1) runtime adapter đa harness thay vì khoá một harness — ADR-0007 trong ví dụ 11.2; (2) model gateway self-hosted kiểu LiteLLM để có governance chi tiêu per-team, chạy trong mạng nội bộ; (3) tenancy pool có quota cho 18 đội thường, silo riêng cho 2 đội regulated EU; (4) event bus duy nhất cho audit/billing/eval, consumer idempotent.

### 11.7.3 Tài liệu kiến trúc: template và phương pháp

Tài liệu kiến trúc không phải cuốn sách 100 trang — nó là **bộ tài liệu sống** ai cũng tìm ra câu trả lời trong 5 phút. Template tối thiểu:

```markdown
# Architecture Overview — <Platform>
1. Ngữ cảnh: ai dùng, bài toán gì, ràng buộc nào (5 dòng)
2. Sơ đồ C4 mức 1–2 (context + container) — Mermaid
3. Nguyên tắc kiến trúc (5–7 điều, mỗi điều có "vì sao")
4. Các quyết định chính → bảng ADR index (số, tiêu đề, status)
5. Reference architecture (sơ đồ + mô tả 1 đoạn/sơ đồ)
6. Trade-offs chính (bảng 3 số: chi phí, risk, thời gian)
7. Rủi ro đã biết và điều kiện xét lại
```

Cặp tài liệu quan trọng nhất là **reference architecture** (kiến trúc mẫu đã được kiểm chứng, đội mới bắt đầu từ đây thay vì từ số 0) và **ADR index** (bộ nhớ quyết định). Mọi khẳng định trong tài liệu phải truy về một ADR hoặc một số liệu — tài liệu kiến trúc không chứa ý kiến không có chứng cứ.

### 11.7.4 Architecture review methodology

**Architecture review** là buổi kiểm tra kiến trúc trước khi commitment lớn. Quy trình 4 bước:

1. **Trước buổi**: chủ trì gửi trước tài liệu theo template ở 11.7.3; reviewer đọc ADR index trước.
2. **Trong buổi (60 phút)**: 15 phút trình bày problem + trade-offs (không trình bày giải pháp chi tiết trước trade-off); 30 phút chất vấn theo checklist; 15 phút kết luận.
3. **Checklist chất vấn**: mỗi NFR có chỉ số đo không? mỗi quyết định khó đảo chiều có ADR không? failure mode tệ nhất là gì và có phương án phục hồi không? điểm mở rộng được thiết kế trước cho nhu cầu đã biết nào? chi phí ẩn (memory/governance/eval) đã tính chưa? tenancy model khớp yêu cầu compliance không?
4. **Sau buổi**: kết luận ghi vào ADR (nếu có quyết định mới) hoặc risk register; review không ra quyết định thay thế ban chủ trì — nó buộc mọi quyết định phải có chứng cứ.

> **Chất lượng của buổi review** Review tốt khác review xấu ở một điểm: review xấu tranh luận về giải pháp, review tốt tranh luận về **trade-off**. Nếu cả buổi không ai nói đến "mình đánh đổi cái gì lấy cái gì", buổi đó thất bại dù cảm giác có vẻ hiệu quả.

## Tóm tắt

- **F/NFR**: NFR phải đo được và ép ra quyết định kiến trúc; agent platform thêm ba NFR đặc thù: chi phí biến động theo hành vi sinh, khả năng thay model, tuân thủ/giải trình.
- **Clean architecture + DDD**: domain thuần (agent loop, task, policy) → ports (`LLMPort`, `ToolRegistryPort`, `MemoryPort`, `EventBusPort`, `SandboxPort`) → adapters; phụ thuộc luôn hướng vào trong; bốn bounded context: harness, eval, observability, policy. Tổ chức này kế thừa trực tiếp kinh nghiệm Spring Boot.
- **Control/execution plane**: tách theo trách nhiệm (policy/quota/registry vs worker/sandbox/state), giao tiếp qua event bus, consumer idempotent với at-least-once delivery.
- **Multi-tenancy**: pool (rẻ, noisy neighbor) vs silo (đắt, compliance dễ); isolation tính toán và isolation dữ liệu là hai trục độc lập.
- **Model-agnostic**: gateway OpenAI-compatible (LiteLLM/OpenRouter) chỉ là bước đầu; chuẩn hoá tool schema, streaming, thinking tokens, và **eval per model** mới là đầy đủ.
- **Plugin architecture**: declaration-first, sandbox boundary, versioned, hot-load có kiểm soát; thiết kế extension point sớm.
- **Build-vs-buy**: tỷ lệ đảo chiều trong 12 tháng; memory/governance/eval/orchestration hay bị under-scope; quyết định bằng khung tiêu chí + số, ghi vào ADR bất biến (Nygard 5 mục, `doc/adr/`, supersede chứ không sửa).
- **Capstone 7**: platform 20 đội = runtime adapter + model gateway + tenancy pool/silo + event bus; tài liệu kiến trúc theo template 7 mục; review chất vấn trade-off, không chất vấn thị hiếu.

| Khái niệm | Ý nghĩa | Ví dụ trong chương |
| --- | --- | --- |
| NFR | Yêu cầu phi chức năng, đo được, ép quyết định kiến trúc | p95 &lt; 2 s; đổi provider &lt; 1 sprint |
| Port | Interface khai báo trước giữa domain và thế giới ngoài | `LLMPort` với 3 adapter |
| Bounded context | Ngữ cảnh DDD có ngôn ngữ và biên riêng | Eval context tách harness context |
| Control plane | Lớp quản trị: policy, quota, registry, không xử lý request | Policy engine + RBAC |
| Execution plane | Lớp chạy thật: worker, sandbox, state | Worker agent loop trong K8s |
| Silo vs pool | Tenancy riêng biệt vs chia sẻ | 2 đội regulated EU dùng silo |
| Model-agnostic | Gọi mọi model qua một hợp đồng | Gateway LiteLLM-style |
| Runtime adapter | Chuẩn hoá đa harness sau một API | `submit_task` cho 3 runtime |
| ADR | Bản ghi bất biến một quyết định + lý do | ADR-0007 multi-runtime |
| Trade-off analysis | So sánh phương án bằng số: chi phí, risk, thời gian | Pool 1× vs silo 3× |

## Tự kiểm tra

1. Một NFR viết "hệ thống phải nhanh và ổn định". Hãy viết lại nó thành hai NFR đo được và nêu quyết định kiến trúc mỗi cái ép ra.

   "Nhanh" → "p95 latency mỗi bước agent &lt; 2 s, đo trên trace, loại trừ thời gian inference dài" — ép quyết định: đặt worker gần inference pool, dùng event bus async thay vì gọi chéo đồng bộ. "Ổn định" → "p99 thành công run ≥ 99,5%, error budget 0,5%/tháng" — ép quyết định: checkpoint/resume cho run dài, retry có idempotency key cho tool call, at-least-once delivery với consumer idempotent. Điểm chấm: mỗi NFR có (i) chỉ số đo, (ii) điều kiện đo, (iii) quyết định kiến trúc tương ứng.
2. Vì sao "control plane và execution plane phải là hai service riêng" là hiểu lầm? Ranh giới đúng là gì?

   Ranh giới đúng là **ranh giới trách nhiệm**: control plane sở hữu policy/quota/registry, execution plane sở hữu worker/sandbox/state, và hai bên không import chéo — giao tiếp qua interface (event bus/API). Ở quy mô nhỏ, hai "plane" là hai module trong một binary; tách deployment là bước sau do tải và failure isolation đòi hỏi. Tách service ngay từ đầu trả giá vận hành (deploy, monitoring, network) mà chưa có lợi ích tương ứng. Tháp điều khiển sập thì máy bay đang bay vẫn bay — failure isolation là lý do cuối cùng để tách deployment, không phải lý do ban đầu.
3. Khác biệt căn bản giữa kiến trúc agent platform và kiến trúc microservices truyền thống là gì? Nêu hai ví dụ quyết định kiến trúc chỉ có ở agent platform.

   Phần tổ chức (phân tầng, DI, event bus) kế thừa trực tiếp, nhưng agent thêm **tính xác suất**: cùng input cho output và chi phí khác nhau, và **vòng lặp tự định hướng**: model tự chọn bước tiếp theo, khác code path định trước của workflow (Anthropic phân biệt workflow với agent ở đúng điểm này). Hai quyết định chỉ có ở agent platform: (i) quota theo **token** chứ không theo request — vì chi phí là hàm của hành vi sinh; (ii) **eval per model** bắt buộc trong model-agnostic layer — vì đổi model là đổi hành vi, không chỉ đổi endpoint; và lớp kiểm soát runtime (budget, human gate, eval gate) mà hệ deterministic không cần.
4. Cho 3 tenant dùng chung pool: mỗi tenant 30% utilisation, chi phí GPU 1×. Tenant A burst gây +300 ms p95 cho B, C; SLO p95 &lt; 2 s, đang ở 1,9 s. Tính và quyết định.

   Chuyển A sang silo dedicated ($1\times$ GPU): nếu giữ nguyên kích thước pool chung cho B, C ($1\times$) thì tổng chi phí là $1\times + 1\times = 2\times$ (**tăng 100%** so với trước); nếu thu gọn pool chung xuống còn $2/3$ kích thước ($0{,}67\times$) thì tổng chi phí là $0{,}67\times + 1\times = 1{,}67\times$ (**tăng ~67%** — vẫn tiết kiệm hơn nhiều so với tách cả 3 sang silo $3\times$). Nếu SLO đang rung quanh 1,9 s thì +300 ms khiến B, C vi phạm thường xuyên → bắt buộc hành động. Phương án nhẹ hơn silo: token bucket/admission control cho A trong pool (chi phí hạ tầng 0 nhưng không chắc chắn chặn hết burst). Quyết định có số: nếu burst của A lặp lại > 1 lần/tuần và vi phạm > 5% error budget → tách silo; nếu hiếm → thử token bucket trước, tách silo sau. Bài học: trade-off isolation/cost quyết bằng tần suất vi phạm và phép tính rõ ràng, không bằng cảm giác.
5. Vì sao "model-agnostic chỉ là wrapper API" sai? Nêu một hậu quả cụ thể nếu chỉ làm wrapper.

   Vì ngoài API, ba điểm nghẽn cần chuẩn hoá riêng: tool-calling schema (mỗi provider một JSON schema), streaming SSE format, thinking/reasoning tokens (không hợp đồng chung); và quan trọng nhất là **hành vi** — cùng harness chạy hai model cho hai hành vi khác nhau. Hậu quả của chỉ-làm-wrapper: đổi base URL xong, tool call của model B bị parse sai vì schema khác, streaming đứt giữa chừng vì event type khác — và tệ hơn, chất lượng task âm thầm giảm mà không ai phát hiện vì không chạy eval per model. Fix đúng: chuẩn hoá trong adapter + bắt buộc eval suite trên mỗi model trước khi thêm vào routing.
6. Tại sao ADR không được sửa sau khi quyết định, và cơ chế nào thay thế việc sửa?

   Vì ADR là bản ghi **đã có** tại một thời điểm, với context và hậu quả của thời điểm đó — sửa nó là xoá lịch sử lập luận, và người sau không còn cách hiểu vì sao quyết định cũ hợp lý lúc đó. Cơ chế thay thế: tạo ADR mới đánh số cao hơn, ghi `Supersedes ADR-XXXX`; cập nhật status của file cũ thành `Superseded by ADR-YYYY` (thay đổi status là thay đổi *vị trí trong lifecycle*, không thay đổi nội dung quyết định). Nhờ vậy `doc/adr/` đọc theo thứ tự số là một lịch sử ra quyết định của tổ chức.

---

## Nguồn tham khảo

- \[1\] Michael Nygard — "Documenting Architecture Decisions" (2011); ADR hub — <https://adr.github.io/>
- \[2\] Microsoft Learn — Considerations for Multitenant Control Planes — <https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/control-planes>
- \[3\] Microsoft Learn — Baseline Microsoft Foundry Chat Reference Architecture — <https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat>
- \[4\] AWS Well-Architected — SaaS Lens — <https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html>
- \[5\] Microsoft Learn — Common web application architectures, Clean Architecture — <https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures>
- \[6\] Javapro — "Hexagonal Architecture for Machine Learning: Ports, Adapters, and Model Versioning in Spring Boot" — <https://javapro.io/2026/08/19/hexagonal-architecture-for-machine-learning-ports-adapters-and-model-versioning-in-spring-boot/>
- \[7\] Anthropic — "Building effective agents" (workflow vs agent) — <https://www.anthropic.com/research/building-effective-agents>
- \[8\] LiteLLM docs + TrueFoundry — so sánh LiteLLM vs OpenRouter — <https://docs.litellm.ai/docs/> ; <https://www.truefoundry.com/blog/litellm-vs-openrouter>
- \[9\] LiteLLM — Supported Models & Providers — <https://docs.litellm.ai/docs/providers>
- \[10\] [GOV.UK](http://GOV.UK) — Define your purchasing strategy — <https://www.gov.uk/guidance/define-your-purchasing-strategy>