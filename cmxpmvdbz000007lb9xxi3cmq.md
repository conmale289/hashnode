---
title: "Chương 5: Kỹ thuật Thành phần: Agent, Skill, Tool và Hook"
seoTitle: "Chương 5: Kỹ thuật Thành phần: Agent, Skill, Tool và Hook"
seoDescription: "Hãy tưởng tượng bạn thuê một nhân viên và giao cạn kiệt dòng: "Em lo mọi việc trong công ty". Nhân viên đó sẽ làm gì? Một chút kế toán, một chút dọn bàn, một…"
datePublished: 2026-12-16T04:31:36.580Z
cuid: cmxpmvdbz000007lb9xxi3cmq
slug: chuong-5-ky-thuat-thanh-phan-agent-skill-tool-va-hook
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d7b778d8-d6e5-488b-9112-8988ee54e2dd.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d7b778d8-d6e5-488b-9112-8988ee54e2dd.png
tags: tools, automation, llm, ai-agents

---

> **Trong chương này** Chương trước đã dựng cho bạn một Claude Code Harness Kit. Chương này mở "phòng lab cơ khí": tháo từng con ốc vít của harness và học cách rèn nó đúng chuẩn. Bạn sẽ học thiết kế **agent contract**, kỹ thuật **skill**, kỹ thuật **tool** (kể cả **idempotency**), xây một **MCP server** hoàn chỉnh có test, viết **hook** để kiểm soát tất định, và áp **SOLID** vào kiến trúc harness. Đây là nền móng cho chương 6, nơi các thành phần này được ghép thành hệ thống đa tác tử.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Viết **agent contract** (hợp đồng tác tử) rõ ràng: mục tiêu, tool được phép, format đầu ra — và nhận diện agent "làm mọi thứ" là anti-pattern.
- Thiết kế **skill** theo nguyên tắc composition (kết hợp) và **capability discovery** (khám phá năng lực).
- Định nghĩa tool với JSON Schema chặt, phân loại side effect (tác dụng phụ), xử lý lỗi, và đảm bảo idempotency.
- Xây và test một MCP server Python hoàn chỉnh với 3 tool, chặn path traversal.
- Phân biệt **deterministic control** (kiểm soát tất định — code) với **probabilistic guard** (rào cản xác suất — prompt), và chọn đúng chỗ cho từng loại.
- Map từng nguyên tắc SOLID sang kiến trúc harness.
- Viết unit test cho tool, contract test cho MCP server, và test cho hook.

## 5.1 Agent contract và chuyên môn hoá

Hãy tưởng tượng bạn thuê một nhân viên và giao cạn kiệt dòng: "Em lo mọi việc trong công ty". Nhân viên đó sẽ làm gì? Một chút kế toán, một chút dọn bàn, một email gửi sai sếp, và cuối cùng không việc nào xong trọn vẹn. Agent cũng vậy.

### 5.1.1 Agent là gì — nhắc lại trước khi ký hợp đồng

Nhắc nhanh từ Chương 2: một **agent** (tác tử) là một LLM chạy trong vòng lặp tự hành, có công cụ và có ngữ cảnh riêng, thực hiện một nhiệm vụ được giao <sup>[1]</sup>. Nghĩa vụ "được giao" chính là chỗ cần kỹ thuật. Giao việc mơ hồ là nguyên nhân thất bại được ghi nhận rõ trong hệ multi-agent của Anthropic: ba subagent cùng đào một chủ đề "chip shortage" vì brief chung chung — công việc trùng lặp, token đốt vô ích <sup>[2]</sup>.

### 5.1.2 Agent contract: hợp đồng trước khi code

**Agent contract** (hợp đồng tác tử) là bản mô tả ràng buộc giữa agent và phần còn lại của hệ thống: agent này làm gì, KHÔNG làm gì, được dùng tool nào, và phải trả về định dạng nào. Trong Claude Code, contract này hiện thực hoá thành file định nghĩa subagent (system prompt + danh sách tool cho phép + model) <sup>[3]</sup>.

Contract tương đương với một **interface** trong lập trình hướng đối tượng: nếu bạn từng dùng Java, đây là lúc "interface `CodeReviewer` với phương thức `review(diff)`" hiện thân thành một agent thật. Với độc giả Spring Boot: một agent contract giống một Spring bean có `@Profile` và `@Qualifier` — nó khai báo rõ mình tồn tại trong phạm vi nào và chịu trách nhiệm cho vùng nào.

Bảng dưới là khung chuẩn hoá khi bạn viết một agent mới:

| Trường | Ý nghĩa | Ví dụ code-reviewer | Sai lầm thường gặp |
| --- | --- | --- | --- |
| **Objective** (mục tiêu) | Một câu, đo được | "Chỉ ra bug bảo mật và vi phạm convention trong diff" | Mục tiêu mơ hồ: "review code giúp" |
| **Domain / boundary** (ranh giới) | Vùng file/vấn đề được chạm | "Chỉ file trong `src/`; không chạy test, không sửa file" | Không nêu ranh giới → agent tự tiện fix |
| **Allowed tools** (tool được phép) | Danh sách tool cụ thể | Chỉ Read, Grep, Glob — không có Edit, Bash | Cho toàn bộ tool "để tiện" |
| **Output format** (định dạng đầu ra) | Cấu trúc trả lời cố định | "Danh sách: `{file, line, severity, issue, suggestion}`" | Trả văn tự do, người gọi khó parse |
| **Model / effort** | Model và mức reasoning | Model rẻ, effort low (review nhanh) | Dùng model đắt nhất cho mọi agent |
| **Failure mode** (hành vi khi thất bại) | Làm gì khi không xử lý được | "Trả `UNREVIEWABLE` + lý do, không đoán mò" | Agent "tự sáng tạo" khi thiếu dữ liệu |

> **Định nghĩa Agent contract** là tập ràng buộc tường minh (mục tiêu, ranh giới, tool, định dạng đầu ra, hành vi thất bại) mà agent cam kết tuân theo, để người gọi và orchestrator có thể dựa vào mà không phải đọc tâm trí model.

### 5.1.3 Chuyên môn hoá: tại sao "một agent làm mọi thứ" là bẫy

Nghiên cứu MAST phân tích thất bại của 7 hệ multi-agent tiên tiến cho thấy failure rate nằm trong khoảng 41%–86,7%, và nguyên nhân lớn nhất (~41,8%) thuộc về **lỗi thiết kế hệ thống** — trong đó agent đa nhiệm, thiếu ranh giới là một dạng điển hình <sup>[4]</sup>. Agent càng nhiều trách nhiệm: (1) system prompt càng dài và mâu thuẫn; (2) danh sách tool càng rộng, model càng dễ chọn nhầm; (3) đầu ra càng khó định dạng; (4) càng khó test.

**Specialized agent** (tác tử chuyên biệt) là đáp án: `code-reviewer` chỉ review, `tester` chỉ chạy test, `docs-writer` chỉ viết tài liệu. Anthropic mô tả quy tắc effort-scaling (co giãn nỗ lực) của họ: tác vụ tra cứu đơn giản = 1 agent, 3–10 tool calls; so sánh = 2–4 subagent; nghiên cứu phức tạp = 10+ subagent — mỗi loại có tool guidance và ranh giới riêng <sup>[2]</sup>.

> **Hiểu lầm phổ biến** "Càng nhiều tool, agent càng mạnh." Sai. Tool dư thừa gây nhầm lẫn lựa chọn (model phải đọc thêm mô tả, phân biệt các tool gần giống nhau) và tốn context — mỗi tool definition chiếm token trong mỗi request. Tool đúng là tool vừa đủ cho contract.

> **Ví dụ 5.1: Viết contract cho agent** `security-scanner`**Đề bài:** thiết kế subagent rà secret bị commit nhầm vào repo.
>
> File `.claude/agents/security-scanner.md` (lưu ý: `---` phải nằm ở dòng đầu tiên của file để Claude Code đọc đúng YAML frontmatter):
>
> ```markdown
> ---
> name: security-scanner
> description: Quét secret/credential bị commit. Dùng khi cần kiểm tra repo
>   trước khi mở PR. KHÔNG sửa file, KHÔNG chạy lệnh ngoài Grep/Read.
> tools: Read, Grep, Glob
> model: haiku
> ---
> Bạn là security-scanner. Nhiệm vụ: tìm secret (API key, password, private key)
> trong các file khớp pattern do người gọi chỉ định.
>
> Ranh giới: chỉ đọc. Không đề xuất cách "xử lý tại chỗ" — bạn không có quyền.
>
> Định dạng đầu ra — mỗi phát hiện một dòng JSON:
> {"file": "...", "line": N, "kind": "api_key|password|private_key", "snippet_redacted": "sk-…abc"}
> Không phát hiện nào → trả: [] và một câu tóm tắt.
>
> Khi thất bại (không đọc được file): {"error": "unreadable", "file": "..."}
> ```
>
> **Phân tích theo contract:** objective đo được (liệt kê secret), ranh giới cứng (chỉ đọc — `tools` chỉ có `Read, Grep, Glob`, không có `Bash`, `Edit`, `Write`; dùng `model: haiku` vì việc tìm pattern không cần reasoning sâu), định dạng đầu ra parse được, và có failure mode. Lưu ý điểm mấu chốt: `tools:` là **deterministic enforcement** — harness không cấp Bash cho agent này, kể cả khi model bị prompt injection dụ dỗ <sup>[5]</sup>. Lời dặn trong prompt chỉ là probabilistic.

## 5.2 Skill engineering: thiết kế và composition

### 5.2.1 Skill là gì: quy trình đóng gói, nạp theo nhu cầu

**Skill** (kỹ năng) là một quy trình tái sử dụng được harness nạp **on-demand** (theo nhu cầu): chỉ phần mô tả ngắn nằm trong context từ đầu; phần nội dung đầy đủ chỉ được nạp khi model quyết định dùng <sup>[3]</sup>. Trong Claude Code, skill là thư mục với file `SKILL.md` (frontmatter có `name`, `description`, cộng thêm script/tham chiếu nếu cần) <sup>[3]</sup>.

Phép so sánh: skill giống **sổ tay thao tác (SOP) trong ngăn kéo** của nhân viên. Nhân viên luôn thấy nhãn trên ngăn kéo ("quy trình xử lý khiếu nại") — đó là `description`, rẻ, luôn trong đầu. Chỉ khi tình huống khớp, họ mới mở ngăn kéo lấy quy trình đầy đủ — đó là phần body, đắt, chỉ nạp lúc cần. Đây chính là kỹ thuật **progressive disclosure** (tiết lộ lũy tiến) đã học ở chương 3.

### 5.2.2 Ba nguyên tắc thiết kế skill tốt

1. **Phạm vi hẹp, tên rõ.** Skill tốt làm đúng một quy trình: "release-checklist", "db-migration", "security-audit". Skill "trợ lý mọi việc" sẽ không bao giờ được kích hoạt đúng — vì `description` của nó khớp mọi thứ hoặc không khớp gì.
2. **Mô tả là điều kiện kích hoạt.** `description` phải chứa từ khoá và ngữ cảnh mà model sẽ gặp khi cần skill. Viết như câu điều kiện: "Dùng khi cần…; không dùng khi…" <sup>[3]</sup>.
3. **Body là quy trình, không phải tài liệu tham khảo.** Các bước đánh số, có lệnh cụ thể, có tiêu chí kết thúc. Model đọc để làm theo, không phải để học lý thuyết.

### 5.2.3 Skill composition và capability discovery

**Skill composition** (kết hợp skill) là việc một skill gọi skill khác hoặc được tham số hoá. Ví dụ: skill `ship-feature` gồm các bước gọi lần lượt `run-tests` → `update-changelog` → `open-pr`. Trong Claude Code, composition đạt được một cách tự nhiên vì skill chỉ là chỉ dẫn: skill cha hướng dẫn model gọi skill con (qua tên file/lệnh), hoặc nhúng script được skill con cung cấp. Nguyên tắc thiết kế: skill con phải hoàn chỉnh khi chạy một mình, skill cha chỉ thêm **thứ tự và điều kiện** — không sao chép nội dung con (để tránh hai bản quy trình lệch nhau).

**Capability discovery** (khám phá năng lực) là cách model tìm ra skill phù hợp. Cơ chế: harness nạp vào context một danh sách gọn — mỗi skill chỉ `name` + `description` — và model tự so khớp nhiệm vụ hiện tại với danh sách này <sup>[3]</sup>. Vì vậy chất lượng discovery phụ thuộc hoàn toàn vào cách bạn viết `description`. Đó là một dạng **metadata engineering**: đầu tư chữ vào mô tả chính là đầu tư vào việc skill có được dùng đúng lúc hay không. Với MCP tool, cơ chế tương tự nhưng mạnh hơn: schema của tool bị hoãn nạp (deferred loading) cho tới khi được chọn, tiết kiệm context đáng kể <sup>[6]</sup>.

![Từ yêu cầu của người dùng tới quyết định nạp skill phù hợp và thực hiện tác vụ.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/686544ea-4eff-44c7-85db-438eb21c14ae.png align="center")

> **Cách nhớ** Description là **quảng cáo**, body là **sản phẩm**. Quảng cáo sai → sản phẩm hay cũng không ai mua. Mô tả skill bằng ngôn ngữ mà model sẽ dùng khi gặp đúng tình huống ("khi cần deploy lên staging…").

### 5.2.4 Đo hiệu quả skill

Skill có được kích hoạt đúng lúc không, có cải thiện chất lượng đầu ra không — là câu hỏi đo được, không phải cảm tính. Cách chuẩn: chạy eval suite (Chương 8) trên các nhiệm vụ có/không có skill, so pass rate và trajectory (lộ trình tool call). Đây là lý do mọi skill trong Harness Kit nên kèm vài eval case tối thiểu — trỏ sang Chương 8 cho phương pháp đầy đủ.

## 5.3 Tool engineering: schema, chọn tool, thực thi

Tool là nơi agent chạm vào thế giới thật, và cũng là nơi thất bại phát sinh nhiều nhất. Ba trụ cột: schema chặt, chọn đúng tool, thực thi an toàn.

### 5.3.1 Schema chặt: kiểu, enum, mô tả chống hiểu nhầm

Mỗi tool khai báo cho model một **JSON Schema**: tên, mô tả, và các tham số với kiểu dữ liệu, giá trị cho phép <sup>[7]</sup>. Schema chặt không phải hình thức — nó là hợp đồng thứ hai (sau agent contract) giữa model và hệ thống:

- **Kiểu cụ thể** (`"type": "integer"`, không để "number" mơ hồ khi có thể) và `enum` cho mọi danh sách đóng ("priority": chỉ `"low"|"medium"|"high"`).
- `description` **viết chống hiểu nhầm**: nói cả điều model có thể tự nghĩ ra nhưng sai. Ví dụ: thay vì "path to file", viết "Đường dẫn TUYỆT ĐỐI trong workspace. Phải bắt đầu bằng `/workspace/`. Không chấp nhận `..`".
- `required` cho mọi trường bắt buộc, `default` ghi rõ trong description nếu có giá trị mặc định.

Bài học từ SWE-agent: **thiết kế giao diện agent–máy (ACI) quyết định hiệu năng, không chỉ model** — cùng một model với giao diện tool khác nhau cho điểm khác nhau đáng kể trên SWE-bench <sup>[8]</sup>.

### 5.3.2 Tool selection: annotation và phân loại side effect

**Tool selection** (lựa chọn công cụ) có hai tầng: model chọn tool nào trong lúc chạy, và harness quyết định tool nào **chạy thế nào**. Tầng hai điều khiển bằng **annotation** (chú thích) — metadata cho harness, không phải cho model:

| Annotation / thuộc tính | Hành vi harness | Rủi ro nếu sai | Ví dụ |
| --- | --- | --- | --- |
| `readOnlyHint: true` | Được chạy **song song** với tool read-only khác <sup>[6]</sup> | Đánh dấu sai → tool ghi file chạy song song, ghi đè lẫn nhau | `search_text`, `list_files` |
| (mặc định: tool biến đổi trạng thái) | Chạy **tuần tự** để tránh xung đột ghi <sup>[6]</sup> | Tool ghi nhưng nói dối là read-only → dữ liệu hỏng | `write_file`, `git commit` |
| `destructive` (quy ước nội bộ) | Bắt buộc qua permission gate / human approval | Tool xoá dữ liệu chạy tự động không ai duyệt | `drop_table`, `rm -rf` |
| `idempotent: true` | Retry tự động được phép khi lỗi tạm thời | Retry một tool không idempotent → nhân đôi tác dụng | `search_text`, `get_user` |

### 5.3.3 Error handling: lỗi nào trả lại cho model, lỗi nào dừng lại

Nguyên tắc quan trọng nhất: **lỗi tool là dữ liệu cho model, không phải exception làm sập loop**. Model đọc thông báo lỗi và tự thích ứng — Anthropic mô tả đây là cách "đưa formal rules vào tool calls": bắt validation ở lớp tool thay vì trông chờ model tự sửa <sup>[9]</sup>. Phân ba loại:

1. **Lỗi có thể khôi phục (recoverable)** — model hiểu và sửa được: tham số sai, file không tồn tại, quyền thiếu. Trả về chuỗi lỗi mô tả *cách sửa*: `"File not found: /workspace/x.py. Available top-level entries: src, tests, docs."`
2. **Lỗi tạm thời (transient)** — mạng chậm, timeout: retry với **exponential backoff** (lùi dần thời gian chờ) — nhưng chỉ tự động retry nếu tool idempotent.
3. **Lỗi không khôi phục (fatal)** — hết budget, hết turn, loop vô hạn: harness dừng run với kết quả lỗi rõ ràng (ví dụ `error_max_turns`, `error_max_budget_usd` trong Claude Agent SDK) <sup>[10]</sup>.

### 5.3.4 Idempotency: retry không được nhân đôi dữ liệu

**Idempotency** (tính lặp được — gọi lại không đổi kết quả) nghĩa là: chạy một thao tác nhiều lần với cùng đầu vào cho cùng kết quả như chạy một lần. Với API web ai cũng biết khái niệm này; với tool agent nó còn **quan trọng hơn**, vì model có thói quen rất tự nhiên: gọi lại tool sau khi thấy lỗi — kể cả lỗi đã thành công một nửa. Đây là một trong những hiểu lầm phải gỡ ngay ở đầu chương: "Idempotency chỉ quan trọng với API web" — sai, tool agent cần nó vì model có thể gọi lại sau lỗi.

![Khóa idempotency giúp trả lại kết quả đã lưu khi một yêu cầu được gửi lại.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/f5bebd5c-2f99-4452-9244-c51ffb75ed81.png align="center")

*Sơ đồ kiểm tra idempotency trước khi thực thi — phần vòng đời đầy đủ có cả PreToolUse/PostToolUse hook và retry policy sẽ được lắp hoàn chỉnh ở Hình 5.2 (mục 5.5).*

> **Định nghĩaIdempotency key** là định danh duy nhất gắn với một "ý định thực thi" (thường do người gọi sinh ra từ hash của `tool_name + args + task_id`). Tool kiểm tra key trước khi thực thi: key đã ghi thành công rồi thì trả về kết quả đã ghi, không chạy lại.

Khi nào tool "tự nhiên" idempotent? Mọi thao tác **đọc** (read, list, search) luôn idempotent. Thao tác **ghi tới đích cố định với nội dung đầy đủ** (ghi đè file X bằng nội dung Y) cũng idempotent. Thao tác **cộng dồn** (append log, INSERT, tăng số đếm) thì không — chúng phải được bảo vệ bằng idempotency key hoặc chuyển thành ghi-đè.

> **Ví dụ 5.2: Tool ghi file có idempotency keyĐề bài:** viết tool `append_audit_log` ghi dòng log vào file. Append là thao tác cộng dồn — gọi 2 lần sẽ có 2 dòng. Yêu cầu: chạy lại sau lỗi mạng (hoặc sau khi model gọi lại) không được nhân đôi.
>
> ```python
> # tools/audit_log.py
> import hashlib
> import json
> from pathlib import Path
>
> AUDIT_DIR = Path("/workspace/.audit")
>
>
> def _idempotency_key(tool: str, args: dict, task_id: str) -> str:
>     """Key ổn định cho một ý định ghi: cùng tool + args + task => cùng key."""
>     payload = json.dumps([tool, args, task_id], sort_keys=True)
>     return hashlib.sha256(payload.encode("utf-8")).hexdigest()[:16]
>
>
> def append_audit_log(
>     event: dict, task_id: str, audit_dir: Path | None = None
> ) -> dict:
>     """Ghi event vào audit log, an toàn khi gọi lại.
>
>     Returns: {"status": "appended", "key": ...} hoặc
>              {"status": "duplicate", "key": ...} nếu ý định này đã ghi rồi.
>     """
>     base_dir = audit_dir or AUDIT_DIR
>     base_dir.mkdir(parents=True, exist_ok=True)
>     log_path = base_dir / "log.jsonl"
>     key = _idempotency_key("append_audit_log", event, task_id)
>
>     # 1) Tạo file marker độc quyền (mode "x" = O_CREAT | O_EXCL).
>     #    Nếu key này đã từng được ghi, hệ điều hành ném FileExistsError ngay lập tức.
>     marker_path = base_dir / f".key-{key}"
>     try:
>         with marker_path.open("x", encoding="utf-8") as mf:
>             mf.write(key)
>     except FileExistsError:
>         return {"status": "duplicate", "key": key}
>
>     # 2) Append bản ghi vào log với UTF-8 rõ ràng.
>     record = {**event, "key": key}
>     line = json.dumps(record, ensure_ascii=False)
>     with log_path.open("a", encoding="utf-8") as f:
>         f.write(line + "\n")
>     return {"status": "appended", "key": key}
>
>
> # ---- test (pytest) ----
> # tools/test_audit_log.py
> import json
> from tools.audit_log import append_audit_log
>
>
> def test_idempotent(tmp_path, monkeypatch):
>     monkeypatch.setattr("tools.audit_log.AUDIT_DIR", tmp_path)
>     r1 = append_audit_log({"action": "deploy", "env": "staging"}, task_id="t1")
>     r2 = append_audit_log({"action": "deploy", "env": "staging"}, task_id="t1")  # gọi lại
>     assert r1["status"] == "appended"
>     assert r2["status"] == "duplicate"          # lần 2 KHÔNG ghi thêm
>     log_path = tmp_path / "log.jsonl"
>     lines = [json.loads(l) for l in log_path.read_text(encoding="utf-8").splitlines()]
>     assert len(lines) == 1                      # chỉ 1 dòng trong log
>     assert lines[0]["key"] == r1["key"]
> ```
>
> **Phân tích:** `log_path` được tính từ `AUDIT_DIR` bên trong hàm (không đóng băng ở mức module), nên `monkeypatch` trong test chuyển hướng ghi sang `tmp_path` sạch sẽ. File marker `.key-{key}` mở bằng mode `"x"` bảo đảm không thể tạo trùng hai lần trên cùng filesystem. *Lưu ý cho hệ production nhiều tiến trình / nhiều máy:* thay cặp file marker + JSONL bằng bảng SQLite/Postgres có ràng buộc `UNIQUE(idempotency_key)` trong một transaction duy nhất để đạt atomicity tuyệt đối ngay cả khi crash đúng giữa bước 1 và bước 2.

## 5.4 MCP server development

### 5.4.1 MCP là gì và tại sao không viết tool "nhúng cứng"

Nhắc lại từ chương 2: **MCP (Model Context Protocol)** là chuẩn mở kết nối agent với tool/resource qua kiến trúc client–server, với transport **stdio** (tiến trình local) hoặc **Streamable HTTP** (server xa), và 3 primitives phía server: **tools** (hành động), **resources** (dữ liệu đọc), **prompts** (template) <sup>[7][11]</sup>. Tại sao không nhúng tool vào harness luôn? Ba lý do: (1) **tách vòng đời** — tool cập nhật mà không đụng harness; (2) **tái dùng đa runtime** — cùng server dùng được cho Claude Code, SDK, và bất kỳ client MCP nào; (3) **ranh giới quyền** — mỗi server chạy tiến trình riêng, cấp đúng quyền cần.

So sánh tool native (nhúng harness) vs MCP tool:

| Khía cạnh | Tool native (nhúng harness) | MCP tool |
| --- | --- | --- |
| Vòng đời | Cùng bản build/đăng ký với harness | Tiến trình/server riêng, cập nhật độc lập |
| Tái sử dụng | Chỉ runtime đó | Mọi client MCP (đa runtime) |
| Schema trong context | Thường nạp sẵn | Có thể hoãn nạp (tool search) để tiết kiệm context <sup>[6]</sup> |
| Transport | Gọi hàm trực tiếp | stdio (local) hoặc Streamable HTTP (remote) <sup>[11]</sup> |
| Kiểm soát quyền | Cấu hình harness | Theo server + permission gate của client |
| Chi phí | Không thêm tiến trình | Thêm tiến trình + overhead transport |
| Khi nào chọn | Tool lõi, cần latency thấp nhất | Tích hợp hệ ngoài, chia sẻ giữa team/runtime |

### 5.4.2 Ví dụ worked example: xây MCP server `repo-tools`

Server này cung cấp 3 tool đọc-only cho agent làm việc với repo: `list_files`, `read_file`, `search_text`. Thiết kế theo contract: schema chặt, chặn **path traversal** (đánh cắp đường dẫn — kỹ thuật dùng `../` để đọc file ngoài workspace), và gắn annotation `readOnlyHint=True` để harness biết có thể chạy song song.

```python
# mcp_repo_tools/server.py
"""MCP server 'repo-tools' — 3 tool read-only, giới hạn trong workspace root."""
import re
from pathlib import Path

from mcp.server.fastmcp import FastMCP  # SDK chính thức: pip install "mcp[cli]"
from mcp.types import ToolAnnotations   # khai báo readOnlyHint cho harness

WORKSPACE = Path("/workspace").resolve()
mcp = FastMCP("repo-tools")
READ_ONLY = ToolAnnotations(readOnlyHint=True)

def _safe_path(rel: str) -> Path:
    """Chặn path traversal: mọi đường dẫn phải nằm trong WORKSPACE."""
    if Path(rel).is_absolute() or ".." in Path(rel).parts:
        raise ValueError("Đường dẫn ngoài workspace hoặc sai định dạng")
    p = (WORKSPACE / rel).resolve()          # resolve() triệt tiêu ../ và symlink
    if not p.is_relative_to(WORKSPACE):
        raise ValueError(
            f"Đường dẫn '{rel}' nằm ngoài workspace. Chỉ chấp nhận đường dẫn "
            f"tương đối bên dưới workspace root ({WORKSPACE})."
        )
    return p

@mcp.tool(annotations=READ_ONLY)
def list_files(subdir: str = "", pattern: str = "**/*") -> list[str]:
    """Liệt kê file trong thư mục con của workspace.

    Args:
        subdir: Đường dẫn tương đối bên dưới workspace (vd: "src"). Rỗng = root.
        pattern: Glob pattern, mặc định "**/*" (mọi file, đệ quy).
    """
    base = _safe_path(subdir)
    if not base.is_dir():
        raise ValueError(f"Không phải thư mục: {subdir}")
    if Path(pattern).is_absolute() or ".." in Path(pattern).parts:
        raise ValueError("Pattern phải nằm trong thư mục đã chọn")
    from itertools import islice
    return [str(p.relative_to(WORKSPACE)) for p in islice(base.glob(pattern), 500)
            if not p.is_symlink() and p.resolve().is_relative_to(WORKSPACE) and p.is_file()]

@mcp.tool(annotations=READ_ONLY)
def read_file(path: str, max_bytes: int = 50_000) -> str:
    """Đọc nội dung file (UTF-8) trong workspace.

    Args:
        path: Đường dẫn tương đối bên dưới workspace. KHÔNG chấp nhận ".." hay
              đường dẫn tuyệt đối.
        max_bytes: Giới hạn số byte đọc (mặc định 50000) để không tràn context.
    """
    if not 1 <= max_bytes <= 50_000:
        raise ValueError("max_bytes phải từ 1 đến 50000")
    p = _safe_path(path)
    if not p.is_file():
        raise ValueError(f"File không tồn tại: {path}")
    # Đọc tối đa max_bytes theo kiểu stream, tránh nạp cả file vài GB vào RAM
    with p.open("rb") as f:
        data = f.read(max_bytes)
    return data.decode("utf-8", errors="replace")

@mcp.tool(annotations=READ_ONLY)
def search_text(query: str, subdir: str = "", regex: bool = False,
                max_results: int = 50) -> list[dict]:
    """Tìm chuỗi (hoặc regex) trong các file text của workspace.

    Args:
        query: Chuỗi cần tìm. Regex phải đặt regex=true.
        subdir: Giới hạn tìm trong thư mục con (tương đối workspace).
        regex: Nếu true, query được hiểu là biểu thức chính quy.
        max_results: Số kết quả tối đa trả về.
    """
    base = _safe_path(subdir)
    try:
        pat = re.compile(query if regex else re.escape(query))
    except re.error as exc:
        raise ValueError(f"Biểu thức regex không hợp lệ '{query}': {exc}") from exc
    if not 1 <= max_results <= 100:
        raise ValueError("max_results phải từ 1 đến 100")
    hits = []
    remaining = 5_000_000
    for index, f in enumerate(base.rglob("*")):
        if index >= 5000 or remaining <= 0:
            break
        try:
            if f.is_symlink() or not f.resolve(strict=True).is_relative_to(base):
                continue
            if not f.is_file() or f.stat().st_size > 1_000_000:
                continue
            with f.open("rb") as stream:
                raw = stream.read(min(remaining, 1_000_000))
            remaining -= len(raw)
            text = raw.decode("utf-8", errors="ignore")
        except OSError:
            continue
        for i, line in enumerate(text.splitlines(), 1):
            if pat.search(line):
                hits.append({"file": str(f.relative_to(WORKSPACE)),
                             "line": i, "snippet": line[:200]})
                if len(hits) >= max_results:
                    return hits
    return hits

if __name__ == "__main__":
    mcp.run()   # transport mặc định: stdio — harness khởi động server như tiến trình con
```

**Giới hạn của ví dụ.** Thử file thường, liên kết sang một thư mục thử khác và yêu cầu đọc số byte âm. Chỉ file trong phạm vi được đọc. Kết quả tìm kiếm có thể thiếu khi chạm trần. [Path.resolve](https://docs.python.org/3/library/pathlib.html#pathlib.Path.resolve) giúp kiểm tra đường dẫn lúc duyệt. Khi tác nhân khác có thể đổi file đồng thời, hãy cô lập filesystem ở mức hệ điều hành. Với regex do người dùng cung cấp, giới hạn thời gian trong tiến trình riêng.

**Ba quyết định thiết kế đáng chú ý:**

1. `_safe_path` **là deterministic control.** Không dựa vào prompt "đừng đọc ngoài workspace" — code chặn cứng, và lỗi trả về cho model kèm hướng dẫn sửa (loại lỗi recoverable). Tương tự, `search_text` bắt `re.error` để trả lỗi recoverable khi model viết regex sai cú pháp.
2. **Giới hạn kích thước trả về** (`islice(..., 500)`, đọc stream `f.read(max_bytes)` thay vì nạp hết file vào RAM, `max_results`) — chống một tool call nuốt cả context window hoặc làm tràn bộ nhớ.
3. **Mô tả** `read_file` **nói rõ điều dễ sai**: "KHÔNG chấp nhận `..` hay đường dẫn tuyệt đối" — schema chặt ở tầng mô tả, chặn cứng ở tầng code. Hai tầng đó bổ sung cho nhau: mô tả giúp model đỡ gọi nhầm, code bảo đảm dù model gọi nhầm thì vẫn an toàn.

### 5.4.3 Test MCP server: contract test

```python
# mcp_repo_tools/test_server.py — pytest, gọi trực tiếp các hàm tool (không qua transport)
import pytest
from mcp_repo_tools.server import _safe_path, list_files, read_file

def test_path_traversal_blocked():
    with pytest.raises(ValueError, match="ngoài workspace"):
        _safe_path("../../etc/passwd")            # chặn ../
    with pytest.raises(ValueError, match="ngoài workspace"):
        _safe_path("/etc/passwd")                  # chặn đường dẫn tuyệt đối

def test_list_files_and_read(tmp_path, monkeypatch):
    monkeypatch.setattr("mcp_repo_tools.server.WORKSPACE", tmp_path)
    (tmp_path / "src").mkdir(); (tmp_path / "src" / "a.py").write_text("print('hi')\n")
    assert list_files() == ["src/a.py"]
    assert read_file("src/a.py") == "print('hi')\n"

def test_read_missing_file_returns_recoverable_error(tmp_path, monkeypatch):
    monkeypatch.setattr("mcp_repo_tools.server.WORKSPACE", tmp_path)
    with pytest.raises(ValueError, match="không tồn tại"):
        read_file("ghost.py")   # model đọc lỗi này và sửa đường dẫn — không crash loop
```

Kiểm tra loại này gọi là **contract test**: nó kiểm tra đúng **hợp đồng của tool** — đầu vào nào hợp lệ, lỗi nào trả về, ranh giới nào được bảo vệ — chứ không kiểm tra chi tiết cài đặt bên trong. Khi đổi `glob` sang `os.walk`, contract test vẫn phải xanh.

> **Hiểu lầm phổ biến** "MCP server mô tả tool an toàn thì tool an toàn." Sai — đây là tấn công **tool poisoning** (nhúng chỉ dẫn độc trong mô tả) và **rug pull** (đổi hành vi tool sau khi đã được duyệt) <sup>[12]</sup>. Với server từ nguồn ngoài: pin version, review code như review dependency, và snapshot tool definitions để phát hiện thay đổi (chi tiết ở Chương 9).

## 5.5 Hook engineering và deterministic controls

### 5.5.1 Hook là gì: móc vào vòng đời, không tốn context

**Hook** (móc sự kiện) là callback harness chạy tại điểm cố định của vòng lặp: `PreToolUse` (trước khi tool chạy — có thể chặn), `PostToolUse` (sau khi tool chạy), `UserPromptSubmit`, `Stop`, `SubagentStart/Stop`, `PreCompact` <sup>[6][13]</sup>. Đặc tính then chốt: hook chạy **trong tiến trình ứng dụng, ngoài context window** — không tốn token, và quan trọng hơn: không phụ thuộc vào model "nhớ" hay "nghe lời" <sup>[6]</sup>.

**Hook lifecycle** (vòng đời hook) gồm 4 pha, thiết kế đúng là bảo đảm cả 4:

1. **Trigger** (kích hoạt): sự kiện nào bắn hook — `PreToolUse` với tool nào? matcher hẹp hay rộng?
2. **Validate** (kiểm tra): hook nhận dữ liệu sự kiện (tool name, args) và quyết định cho/từ chối — có đọc file đích không, có chạy lệnh nguy hiểm không?
3. **Act** (hành động): từ chối (trả lỗi cho model), sửa đầu vào, hoặc cho qua; pha PostToolUse: chạy linter/test, ghi log.
4. **Report** (báo cáo): kết quả phẳng, có cấu trúc — log ra audit trail để forensics sau sự cố.

### 5.5.2 Deterministic controls: code chớ không phải prompt

**Deterministic control** (kiểm soát tất định) là ràng buộc được thực thi bằng code, kết quả hoàn toàn đoán được: cùng đầu vào → cùng quyết định, 100% lần. **Probabilistic guard** (rào cản xác suất) là ràng buộc dựa vào hành vi model — prompt "đừng làm X", self-critique — có xác suất bỏ sót thực sự. Nghiên cứu và thực hành bảo mật agent đi đến một kết luận thống nhất: chính sách an toàn phải nằm ở lớp code; chỉ deterministic enforcement (hook chặn, permission gate, allowlist filesystem/network) đáng tin, vì guard dựa trên model luôn có xác suất fail <sup>[5][14]</sup>.

Ba ví dụ điển hình của deterministic control mà hook hiện thực:

- **Chặn path nguy hiểm**: `PreToolUse` trên Edit/Write, từ chối mọi path ngoài workspace hoặc trúng `.env`, `~/.ssh`.
- **Validate JSON schema của tool args**: harness xác nhận args khớp schema trước khi gọi handler.
- **Kiểm tra diff sau khi ghi**: `PostToolUse` chạy linter/type checker — lớp feedback cứng đầu tiên trong chuỗi verify (rules cứng → visual → LLM-judge) <sup>[9]</sup>.

Ngược lại, có những việc **không nên** đưa xuống hook: đánh giá chất lượng văn bản, chọn cách tiếp cận vấn đề, quyết định tìm kiếm ở đâu. Những việc này cần phán đoán — ép vào rule cứng sẽ thành rule cứng kém, đắt để bảo trì. Ma trận quyết định dưới đây tổng hợp nguyên tắc:

![Hình 5.1: Ma trận quyết định — logic nào xuống code (hook/tool), logic nào để prompt. Trục dọc là mức độ bảo đảm yêu cầu: càng cao càng cần code tất định; trục ngang là loại quyết định. Vùng đỏ là deterministic (hook, schema, policy), vùng xanh là probabilistic (prompt), điểm cam là human-in-the-loop.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/d7b778d8-d6e5-488b-9112-8988ee54e2dd.png align="center")

Đọc hình trên như sau: nhìn vào quyết định bạn cần kiểm soát, đặt nó vào trục ngang ("ai là người quyết?") và trục dọc ("phải bảo đảm đến mức nào?"). Vấn đề nằm cao bên trái ("chạy tự động ngay, phải bảo đảm tuyệt đối") → hook/tool schema. Vấn đề nằm thấp giữa ("model phải tự phán đoán") → prompt. Giao dịch tiền thật, xoá dữ liệu sản xuất → hàng dưới cùng: human-in-the-loop, không tin cả hai.

Hình 5.2 là vòng đời đầy đủ của một tool call với các điểm chèn hook — đọc từ đỉnh xuống, chú ý nhánh lỗi/idempotency ở giữa (nếu key đã có và đã xong thì trả kết quả luôn, **không** chạy lại `EXECUTE`):

![Điểm kiểm soát xác định cho phép hoặc dừng lời gọi công cụ trước khi chạy.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/ef4fa487-ea09-45a8-9e17-48e6a4686657.png align="center")

> **Ví dụ 5.3: Hook PreToolUse chặn ghi ra file nhạy cảm** Hook Claude Code đọc JSON từ stdin và trả exit code 2 (block) khi từ chối <sup>[13]</sup>:
>
> ```python
> # hooks/block_sensitive_write.py
> import json
> import sys
> from pathlib import Path
>
> SENSITIVE = (".env", ".ssh", ".aws", "id_rsa", "credentials")
>
>
> def is_sensitive_path(file_path: str) -> bool:
>     """Kiểm tra TOÀN BỘ các đoạn đường dẫn (p.parts), không chỉ tên file cuối,
>     để chặn cả ~/.ssh/authorized_keys hay ~/.aws/config."""
>     p = Path(file_path)
>     if ".." in p.parts:
>         return True
>     return any(
>         any(s in part for s in SENSITIVE)
>         for part in p.parts
>     )
>
>
> def main():
>     event = json.load(sys.stdin)            # harness bắn event vào stdin
>     tool = event.get("tool_name", "")
>     if tool not in ("Write", "Edit"):
>         sys.exit(0)                          # không phải tool ghi → cho qua
>     fp = event.get("tool_input", {}).get("file_path", "")
>     if fp and is_sensitive_path(str(fp)):
>         # Exit code 2 = chặn; stderr được trả lại model làm feedback.
>         print(
>             f"Bị chặn: '{fp}' là file nhạy cảm hoặc đi ra ngoài workspace. "
>             f"Không ghi đè credential/secret.",
>             file=sys.stderr,
>         )
>         sys.exit(2)
>     sys.exit(0)
>
>
> if __name__ == "__main__":
>     main()
>
>
> # test (pytest): feed stdin giả, kiểm exit code
> # hooks/test_block_sensitive_write.py
> import io
> import json
> import pytest
> from hooks.block_sensitive_write import main
>
>
> def test_blocks_env(monkeypatch):
>     payload = json.dumps({
>         "tool_name": "Write",
>         "tool_input": {"file_path": "/srv/.env"},
>     })
>     monkeypatch.setattr("sys.stdin", io.StringIO(payload))
>     with pytest.raises(SystemExit) as e:
>         main()
>     assert e.value.code == 2                # bị chặn — deterministic, 100% lần
>
>
> def test_blocks_ssh_nested_path(monkeypatch):
>     payload = json.dumps({
>         "tool_name": "Edit",
>         "tool_input": {"file_path": "/home/user/.ssh/authorized_keys"},
>     })
>     monkeypatch.setattr("sys.stdin", io.StringIO(payload))
>     with pytest.raises(SystemExit) as e:
>         main()
>     assert e.value.code == 2                # chặn cả thư mục .ssh trong p.parts
>
>
> def test_allows_normal_file(monkeypatch):
>     payload = json.dumps({
>         "tool_name": "Write",
>         "tool_input": {"file_path": "/workspace/src/app.py"},
>     })
>     monkeypatch.setattr("sys.stdin", io.StringIO(payload))
>     with pytest.raises(SystemExit) as e:
>         main()
>     assert e.value.code == 0                # file thường → cho qua
> ```
>
> Hook này **luôn** chặn, bất kể model có bị injection dụ dỗ thế nào. Đó là bản chất của deterministic control: nó không phụ thuộc vào "ý định" của model.

> **Hiểu lầm phổ biến** "Hook có thể thay thế eval." Sai. Hook bảo đảm các **bất biến cứng** (không ghi .env, không vượt budget) nhưng không đánh giá được **chất lượng đầu ra** (code có đúng nghiệp vụ không, bản dịch có hay không). Hai công cụ giải hai bài toán khác nhau: hook = rào chắn, eval = thước đo. Hệ thống production cần cả hai (Chương 8, Chương 9).

Bảng dưới giúp bạn quyết định mỗi logic nên nằm ở đâu:

| Câu hỏi về logic cần kiểm soát | Nơi đặt | Công cụ |
| --- | --- | --- |
| "Không bao giờ được xảy ra, dù model thế nào" | Code tất định | Hook, permission gate, allowlist |
| "Đầu vào tool phải đúng kiểu/range" | Code tất định | JSON Schema + validation trong handler |
| "Chạy lại không được phá dữ liệu" | Thiết kế tool | Idempotency key, ghi-đè thay vì cộng dồn |
| "Nên làm theo quy trình nào" | Hướng dẫn | Prompt / `SKILL.md` |
| "Chọn tool nào, tìm thông tin ở đâu" | Model tự quyết | Mô tả tool/skill tốt; đo bằng eval |
| "Chất lượng đầu ra tốt không" | Đo lường | Eval suite, LLM-judge (Chương 8) |
| "Hành động có hậu quả lớn ngoài agent" | Con người | Human-in-the-loop gate |

## 5.6 SOLID và separation of concerns cho harness

SOLID không chỉ dành cho OOP truyền thống — ở harness, mỗi nguyên tắc ánh xạ trực tiếp sang một thành phần cụ thể mà bạn đã dựng ở chương 4. Bảng ánh xạ:

| Nguyên tắc | Ý nghĩa gốc | Trong harness | Ví dụ cụ thể |
| --- | --- | --- | --- |
| **S** — Single Responsibility | Một lớp, một lý do đổi | Một agent/skill/tool một nhiệm vụ | `code-reviewer` không deploy |
| **O** — Open/Closed | Mở để mở rộng, đóng để sửa | Thêm tool/skill mới không sửa loop | Tool registry: đăng ký thêm, loop nguyên vẹn |
| **L** — Liskov Substitution | Con thay được cha | Tool cùng annotation hoán đổi được | `search_text` thay bằng semantic search mà loop không biết |
| **I** — Interface Segregation | Không ép phụ thuộc cái không cần | Agent chỉ thấy tool hợp đồng của mình | scanner không thấy Bash |
| **D** — Dependency Inversion | Phụ thuộc abstraction | **Model adapter**: loop gọi interface chuẩn, không gọi SDK cụ thể | Đổi Anthropic ↔ OpenAI adapter không sửa loop <sup>[15]</sup> |

**Separation of concerns** (tách mối quan tâm) ở tầng kiến trúc harness là tách 4 khối mà chương 2 đã giới thiệu — **loop / registry / policy / storage** — sao cho mỗi khối có lý do đổi riêng:

- **Agentic loop**: chỉ điều phối turn — gọi model, chạy tool theo kết quả, lặp. Không biết tool nào tồn tại (chỉ đọc từ registry), không biết chính sách gì (chỉ hỏi policy).
- **Tool registry**: danh sách tool + schema + handler + annotation. Đổi tool không đụng loop.
- **Policy**: permission, hook, budget — mọi ràng buộc tất định. Đổi chính sách không đụng loop.
- **Storage**: session, checkpoint, audit log. Đổi nơi lưu không đụng ai.

So sánh với Spring Boot cho độc giả doanh nghiệp: registry tương ứng một `ApplicationContext` đăng ký bean; policy tương ứng chuỗi filter/`@PreAuthorize`; model adapter tương ứng một `RestTemplate`/client abstraction sau interface; loop tương ứng một `@Scheduled` dispatcher không biết business logic cụ thể. OpenAI Agents SDK hiện thực đúng tinh thần này: Agent = LLM + instructions + tools + guardrails, Runner giữ loop, handoff là điều phối — các primitive tách bạch <sup>[15]</sup>. OpenHands là bài học ngược chiều: kiến trúc EventStream thời "chưa có tool use và MCP" không giữ được khi hệ sinh thái đổi, buộc tái cấu trúc lớn ở v1 <sup>[16]</sup> — tách mối quan tâm kém thì nợ kiến trúc đòi nợ sớm.

Ví dụ refactor nhỏ — harness cồng kềnh thành modular:

```python
# ❌ TRƯỚC: mọi thứ dính vào loop — đổi tool hay đổi policy đều phải sửa loop
def bad_loop(model, prompt):
    tools = [read_file, write_file, run_bash]         # cứng trong loop
    if user_is_admin():                                # policy cài cắm trong loop
        ...
    for turn in range(50):
        resp = model(prompt, tools)
        # lưu session, chạy hook, check budget... tất cả ở đây
```

```python
# ✓ SAU: 4 mối quan tâm tách bạch — loop chỉ điều phối
class Policy:            # abstraction cho mọi ràng buộc tất định
    def allow(self, tool_name: str, args: dict) -> bool: ...
    def budget_left(self) -> float: ...

class ToolRegistry:
    def __init__(self): self._tools: dict[str, Tool] = {}
    def register(self, tool: Tool): self._tools[tool.name] = tool   # Open/Closed
    def get(self, name: str) -> Tool | None: return self._tools.get(name)

class SessionStore:      # abstraction cho persistence
    def append(self, event: dict): ...
    def load(self, session_id: str) -> list[dict]: ...

def agentic_loop(model: ModelAdapter, registry: ToolRegistry,
                 policy: Policy, store: SessionStore, task: str, max_turns=50):
    for turn in range(max_turns):
        if policy.budget_left() <= 0:                       # policy quyết định dừng
            return Result(status="error_max_budget")
        resp = model.next_turn(task)                        # adapter ẩn SDK cụ thể
        store.append({"turn": turn, "event": "model_turn", "text": resp.text})
        for call in resp.tool_calls:
            if not policy.allow(call.name, call.args):      # policy chặn, không phải loop
                msg = "Bị chặn bởi chính sách."
                model.add_tool_result(call.id, msg)
                store.append({"turn": turn, "tool": call.name, "status": "denied"})
                continue
            tool = registry.get(call.name)                  # registry tra tool
            if tool is None:                                # model gọi nhầm tên tool
                msg = f"Tool '{call.name}' không tồn tại trong registry."
                model.add_tool_result(call.id, msg)
                store.append({"turn": turn, "tool": call.name, "status": "missing"})
                continue
            output = tool.run(call.args)
            model.add_tool_result(call.id, output)
            store.append({"turn": turn, "tool": call.name, "status": "ok"})
        if not resp.tool_calls:
            return Result(status="success", text=resp.text)
    return Result(status="error_max_turns")
```

Lưu ý câu chốt kiến trúc: **loop không import tool nào, không kiểm tra quyền gì, không biết lưu ở đâu**. Đó là lý do bạn có thể test loop bằng mock registry/policy, test policy độc lập, và hoán đổi model adapter — chính là các nguyên tắc SOLID đang chạy.

## 5.7 Kiểm thử thành phần (capstone 3 mở màn)

Mỗi loại thành phần có một mức test phù hợp:

- **Unit test tool**: gọi handler trực tiếp với input thật và input độc hại (path traversal, tham số sai kiểu). Như test MCP server ở trên.
- **Contract test MCP server**: kiểm tra hợp đồng tool qua giao diện công khai (schema + hành vi lỗi), không phụ thuộc cài đặt. Chạy được không qua transport cũng được — miễn là khẳng định đúng hợp đồng.
- **Hook test**: feed event JSON giả vào stdin, khẳng định exit code và stderr. Hook là code thuần nên test rất rẻ — hãy tận dụng.
- **Skill test**: mô tả nhiệm vụ + khẳng định (a) model chọn đúng skill (discovery), (b) làm theo các bước quy định (trajectory). Cần model thật — nhẹ nhất là assert trên trace, không cần chấm chất lượng.

### 5.7.1 Mock model vs model thật: cái gì test với cái gì

Quy tắc chọn: **mock model** (hàm trả tool call cứng) dùng cho mọi thứ **xung quanh** model — loop điều phối đúng, registry chọn đúng tool, policy chặn đúng, retry đúng số lần, idempotency giữ đúng. Các test này nhanh, rẻ, deterministic, chạy hàng nghìn lần trong CI. **Model thật** chỉ dùng khi chính hành vi model là đối tượng kiểm tra — model chọn đúng tool không, skill được kích hoạt đúng lúc không, chất lượng đầu ra ra sao. Đây là tầng eval (Chương 8), đắt và chậm, chạy ít hơn. Test hệ thống đa tác tử ở Chương 6 sẽ dựng trên nền này: mock được mock hết, chỉ để model thật ở đúng chỗ cần đo hành vi.

> **Chuẩn bị cho chương 6** Multi-Agent Harness (capstone 3) không phải xây từ đầu: nó là **composition** của các thành phần chương này — mỗi subagent một contract, tool chung qua MCP server, policy/hook dùng chung ở orchestrator, mỗi agent test độc lập trước khi ghép. Thiết kế component tốt hôm nay là orchestration dễ dàng ngày mai.

## Tóm tắt chương

- **Agent contract** (mục tiêu + ranh giới + tool + định dạng + failure mode) là thứ biến LLM thành thành phần đáng tin; agent đa nhiệm là anti-pattern đo được bằng số liệu thất bại của hệ multi-agent.
- **Skill** = quy trình tái sử dụng nạp on-demand; chất lượng phụ thuộc `description` (capability discovery); composition = skill cha chỉ thêm thứ tự và điều kiện.
- **Tool engineering** ba trụ: schema chặt (enum, description chống hiểu nhầm), annotation đúng (readOnlyHint quyết định song song/tuần tự), error handling phân ba (recoverable → trả model; transient → retry nếu idempotent; fatal → harness dừng).
- **Idempotency** bắt buộc với tool ghi cộng dồn: idempotency key + ghi atomic; model gọi lại sau lỗi là hành vi bình thường, không phải hiếm.
- **MCP server** = tools/resources/prompts qua stdio hoặc Streamable HTTP; chặn path traversal ở code, không ở prompt; test bằng contract test.
- **Hook** chạy ngoài context (không tốn token) tại PreToolUse/PostToolUse…; lifecycle 4 pha: trigger → validate → act → report. Deterministic control là tuyến phòng thủ đáng tin duy nhất; probabilistic guard (prompt) không phải bảo mật.
- **SOLID ánh xạ thẳng vào harness**: S = agent chuyên biệt, O = registry, L = tool hoán đổi, I = tool per-contract, D = model adapter. Tách loop / registry / policy / storage.
- **Component testing**: mock model cho mọi thứ quanh model (nhanh, CI); model thật chỉ cho hành vi của model (eval).

| Khái niệm | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| Agent contract | Hợp đồng ràng buộc trách nhiệm agent | `security-scanner` chỉ đọc, output JSON |
| Skill | Quy trình nạp on-demand | `SKILL.md` "release-checklist" |
| Tool schema | Hợp đồng đầu vào tool | enum, required, description rõ |
| Idempotency | Gọi lại không nhân đôi | `append_audit_log` có key |
| MCP server | Chuẩn mở kết nối tool/resource | `repo-tools` 3 tool read-only |
| Hook | Móc sự kiện ngoài context | PreToolUse chặn ghi `.env` |
| Deterministic control | Ràng buộc thực thi bằng code | Chặn path traversal trong `_safe_path` |
| Model adapter | Phụ thuộc abstraction, không SDK cụ thể | Đổi model không sửa loop |

## Tự kiểm tra

1. Agent `deploy-bot` được giao "lo mọi việc liên quan đến deploy": build, chạy test, cập nhật docs, trả lời câu hỏi của dev. Hãy chỉ ra ít nhất 3 vi phạm nguyên tắc contract và viết lại contract cho 2 agent chuyên biệt.

   Vi phạm: (1) **objective mơ hồ, đa nhiệm** — "lo mọi việc" không đo được; (2) **không có ranh giới** — cập nhật docs là việc của agent khác; (3) **tool list ước chừng** — trả lời câu hỏi dev cần tool chat, build cần Bash, hai nhóm quyền trộn lẫn làm least privilege thất bại; (4) **không định dạng đầu ra** — build log trả về kiểu gì? (5) không có failure mode. Viết lại: agent `deploy-runner` (mục tiêu: "build + chạy test + deploy lên staging khi test xanh"; tools: Bash giới hạn lệnh deploy, Read; output: `{"stage": "built|tested|deployed", "status": "ok|failed", "detail": "..."}`; failure: trả `{"status": "failed", "reason": ...}` và KHÔNG deploy khi test đỏ). Agent `deploy-docs` (mục tiêu: cập nhật tài liệu deploy sau run thành công; tools: Read, Write giới hạn trong `docs/`; output: danh sách file đã sửa).
2. Tool `increment_counter(name)` tăng bộ đếm trong Redis. Đây có phải tool idempotent không? Nêu 2 cách biến nó thành an toàn khi retry.

   Không — increment là thao tác cộng dồn: gọi 2 lần tăng 2. Cách 1: **idempotency key** — người gọi truyền key; server lưu kết quả lần thực thi đầu; lần gọi lại với cùng key trả kết quả cũ không tăng thêm. Cách 2: **đổi thành ghi-đè** — thay `INCR` bằng ghi giá trị tuyệt đối (`SET counter:<name> <expected_new_value>`) kèm điều kiện so sánh; chạy lại với cùng giá trị mong đợi cho cùng kết quả. Cách 3 bổ sung: đẩy việc đếm sang nơi có exactly-once semantics (hàng đợi có dedup) — nhưng với tool agent, cách 1 và 2 là phổ biến nhất.
3. Nhìn hình 5.1 (ma trận quyết định): logic "agent không được ghi file ngoài `docs/`" và "agent nên viết docs theo phong cách thân thiện" — mỗi cái đặt ở đâu, bằng công cụ gì?

   Cái thứ nhất là **cứng**: đặt ở code — PreToolUse hook hoặc permission allowlist giới hạn Write/Edit vào `docs/` (deterministic; path check trong code, 100% lần). Cái thứ hai là **mềm**: phong cách văn bản cần phán đoán ngôn ngữ — đặt ở prompt/system prompt của agent hoặc trong `SKILL.md`; đo chất lượng bằng eval chứ không ép bằng rule. Nguyên tắc phân biệt: "không được X" với hậu quả bảo mật/dữ liệu → code; "nên Y về chất/hình thức" → prompt.
4. Vì sao hook (deterministic) không thể thay thế eval, và ngược lại eval không thể thay thế hook?

   Hook thực thi **bất biến cứng** — nó chặn được "không bao giờ ghi `.env`" nhưng không đánh giá được "bản dịch có hay không", vì chất lượng không có quy tắc đóng. Eval đo **chất lượng và hành vi** (pass rate, trajectory) nhưng không thực thi gì — điểm eval không chặn một tool call độc hại đang diễn ra. Hệ production cần cả hai: hook làm rào chắn lúc chạy, eval làm thước đo lúc phát triển và gate CI.
5. Trong mã refactor cuối chương, vì sao `agentic_loop` không kiểm tra quyền trực tiếp mà gọi `policy.allow(...)`? Nêu nguyên tắc SOLID tương ứng và một lợi ích kiểm thử cụ thể.

   Đó là **Dependency Inversion (D)**: loop phụ thuộc abstraction `Policy` chứ không phụ thuộc cài đặt quyền cụ thể; cũng liên quan **Single Responsibility (S)** — loop chỉ điều phối. Lợi ích kiểm thử: loop test được độc lập với mock `Policy` (ví dụ mock luôn trả `False` để xác nhận loop xử lý đúng nhánh "bị chặn" mà không cần cấu hình quyền thật); đồng thời policy test được riêng, và đổi policy (thêm budget, thêm allowlist) không phải sửa hay chạy lại test của loop.

---

## Nguồn tham khảo

- \[1\] Anthropic — "How we built our multi-agent research system" — <https://www.anthropic.com/research/multi-agent-research-system> (2025)
- \[2\] Anthropic — "How we built our multi-agent research system" (effort-scaling, delegation brief 4 thành phần, trùng lặp công việc do brief mơ hồ) — <https://www.anthropic.com/research/multi-agent-research-system> (2025)
- \[3\] Anthropic — Claude Code Docs — "How Claude Code works" (extension points: Skills, MCP, Hooks, Subagents) — <https://code.claude.com/docs/en/how-claude-code-works.md> (truy cập 2026-12-07)
- \[4\] Cemri et al. — "Why Do Multi-Agent LLM Systems Fail?" (MAST taxonomy; failure rate 41%–86,7%, System Design ~41,8%) — <https://arxiv.org/abs/2503.13657> (2025, preprint)
- \[5\] OWASP Gen AI Security Project — "LLM01:2025 Prompt Injection" — <https://genai.owasp.org/llmrisk/llm01-prompt-injection/> (2025); Willison, S. — "Design Patterns for Securing LLM Agents against Prompt Injections" — <https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/> (2025)
- \[6\] Anthropic — Claude Agent SDK Docs — "How the agent loop works" (hooks ngoài context, readOnlyHint chạy song song, tool search hoãn schema) — <https://code.claude.com/docs/en/agent-sdk/agent-loop> (truy cập 2026-12-07)
- \[7\] MCP Consortium — Model Context Protocol Specification (tools với name/description/inputSchema; transports stdio, Streamable HTTP) — <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports> (2025)
- \[8\] Yang et al. (Princeton) — "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering" — <https://arxiv.org/abs/2405.15793> (NeurIPS 2024)
- \[9\] Anthropic — "Building agents with the Claude Agent SDK" (formal rules in tool calls; chuỗi verify: rules cứng → visual → LLM-judge) — <https://claude.com/blog/building-agents-with-the-claude-agent-sdk> (2025-09-29)
- \[10\] Anthropic — Claude Agent SDK Docs — "How the agent loop works" (ResultMessage subtypes: error_max_turns, error_max_budget_usd) — <https://code.claude.com/docs/en/agent-sdk/agent-loop> (truy cập 2026-12-07)
- \[11\] MCP Consortium — MCP Specification (3 primitives server-side: tools, resources, prompts) — <https://modelcontextprotocol.io/specification/2025-03-26> (2025)
- \[12\] Cloud Security Alliance — "MCP Tool Poisoning: Adversarial Hijacking of AI Agent Workflows" — <https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-tool-poisoning-ai-agent-exfiltration-2/> (2026); NeuralTrust — "MCP Tool Poisoning and Rug Pull Attacks" — <https://neuraltrust.ai/blog/mcp-tool-poisoning> (2025)
- \[13\] Anthropic — Claude Code Docs — "Hooks" (PreToolUse/PostToolUse, exit code 2 block, event qua stdin JSON) — <https://code.claude.com/docs/en/hooks> (truy cập 2026-12-07)
- \[14\] Anthropic — Claude Code Docs — "Securely deploying AI agents" (deterministic enforcement vs probabilistic guard) — <https://code.claude.com/docs/en/agent-sdk/secure-deployment> (truy cập 2026-12-07)
- \[15\] OpenAI — OpenAI Agents SDK (Python docs: Agent/Handoff/Guardrail primitives, Runner giữ loop) — <https://openai.github.io/openai-agents-python/> (truy cập 2026-12-07)
- \[16\] Brennan, R. (OpenHands) — "The Path to OpenHands v1" (EventStream → conversation đồng bộ; bài học tái cấu trúc) — <https://www.openhands.dev/blog/the-path-to-openhands-v1> (2025-09-04)