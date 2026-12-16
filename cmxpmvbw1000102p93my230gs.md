---
title: "Chương 4: Claude Code Harness Engineering: Nền tảng thực hành chính"
seoTitle: "Chương 4: Claude Code Harness Engineering: Nền tảng thực hành chính"
seoDescription: "Trước khi vào cấu hình, hãy nhớ lại khung lý thuyết từ Chương 2. Tài liệu chính thức của Claude Code định nghĩa rõ: "Claude Code is the layer around the model…"
datePublished: 2026-12-16T04:31:34.835Z
cuid: cmxpmvbw1000102p93my230gs
slug: chuong-4-claude-code-harness-engineering-nen-tang-thuc-hanh-chinh
cover: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/741fcd44-7ab0-488b-9263-b744cf2fdec6.png
ogImage: https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/741fcd44-7ab0-488b-9263-b744cf2fdec6.png
tags: ai-agents, anthropic, ai-coding, claude-code

---

> **Trong chương này** Từ Chương 1–3 bạn đã tự tay xây harness. Bây giờ ta mở nắp toà nhà thương mại được xây kỹ nhất trên thị trường: **Claude Code**. Mục tiêu không phải là "biết dùng tool" — mà là chế ngự nó như một **nền tảng harness** (harness platform), đến từng file cấu hình và từng điểm mở rộng: `CLAUDE.md`, settings 3 scope, hooks, subagents, skills, MCP, plugins và Claude Agent SDK. Chương kết bằng **capstone 2**: một Harness Kit tái sử dụng, cài đặt được, đạt chuẩn production — cùng một kỹ năng sống còn: phân biệt tính năng **chính thức** với quy ước **tự chế**.

## Mục tiêu học tập

Sau chương này bạn có thể:

- Liệt kê và giải thích vai trò của mọi cấu phần cấu hình của Claude Code: `CLAUDE.md/AGENTS.md`, rules, settings (3 scope), permissions, hooks, subagents, skills/SKILL.md, MCP, plugins.
- Vẽ và giải thích thứ tự ưu tiên (precedence) từ organization → project → personal, và giải thích tại sao "deny luôn thắng".
- Phân biệt chính xác tính năng chính thức được tài liệu bảo đảm với thư mục/script/workflow convention do harness developer tự đặt ra.
- Viết được một skill 3 mức hoàn chỉnh, một bộ hooks chặn/kiểm tra tool call, và cài đặt thử.
- Chọn đúng cấu phần cho đúng nhu cầu bằng bảng quyết định (subagent vs skill vs command vs plugin vs hook).
- Xây dựng, cài đặt, kiểm thử và phân phối một Claude Code Harness Kit hoàn chỉnh.

## 4.1 Tại sao Claude Code là "lớp học" của harness engineer

Trước khi vào cấu hình, hãy nhớ lại khung lý thuyết từ Chương 2. Tài liệu chính thức của Claude Code định nghĩa rõ: *"Claude Code is the layer around the model that provides the tools and manages the context the model sees. This surrounding layer is what the term agentic harness refers to"* <sup>[1]</sup>. Nghĩa là: Claude Code **chính là** một agent harness — đúng đối tượng mà 3 chương trước bạn đã học xây từ số 0.

Câu hỏi tự nhiên: "Tôi đã xây được harness rồi, sao phải học Claude Code?" Ba lý do:

1. **Nó có sẵn những gì bạn vừa vất vả tự chế**: vòng lặp gather→act→verify, compaction, permission gate, checkpoint/resume, tool registry. Học cách cấu hình nó = học kiến trúc harness "đi thi thật".
2. **Mọi concept từ Chương 2–3 đều có một cấu phần tương ứng**: procedural memory → `CLAUDE.md`; progressive disclosure → `SKILL.md`; context isolation → subagent; deterministic enforcement → hooks + permissions. Claude Code là bản "phiên âm thực dụng" của toàn bộ lý thuyết.
3. **Là nền tảng cho các chương sau**: Chương 5 sẽ đi sâu engineering từng thành phần trên chính nền tảng này.

> **Cách đọc chương này** Mỗi mục đi theo trật tự: **why** (vì sao cấu phần này tồn tại) → **what** (nó là gì) → **how** (cấu hình thế nào) → **when/when-not** (khi nào dùng/tránh) → trade-off. Kèm mỗi cấu phần là câu hỏi then chốt: *đây là tính năng chính thức hay quy ước tự chế?* — chủ đề mục 4.6.

## 4.2 Cấu hình nền: `CLAUDE.md`, `AGENTS.md`, rules, settings

### 4.2.1 `CLAUDE.md` — procedural memory được re-inject

Hãy nhớ lại Chương 3: **procedural memory** (bộ nhớ quy trình) là quy tắc và kỹ năng cần tồn tại *bền vững*, không bị compaction xoá mất. Câu chuyện đời thường: biên bản họp (lịch sử hội thoại) sẽ bị gấp lại thành tóm tắt khi sổ dày quá; nhưng **quy chế công ty** thì luôn nằm trên bàn. `**CLAUDE.md**` chính là quy chế đó.

**What.** `CLAUDE.md` là file markdown chứa chỉ thị lâu dài cho agent — phong cách code, quy ước repo, lệnh build/test. Theo tài liệu chính thức, nội dung này được **re-inject mỗi request** (chèn lại vào context ở mỗi lượt gọi model) dưới dạng *system reminders* — tức nó sống ngoài vòng compaction, không bao giờ bị tóm tắt mất <sup>[1][3]</sup>.

**Why.** Đây là giải pháp trực tiếp cho "bài toán 3" của Chương 3: agent chạy 30 turn, chất lượng giảm dần vì chỉ dẫn ban đầu bị compaction nuốt mất. Đưa chỉ dẫn vào `CLAUDE.md` = đảm bảo nó xuất hiện ở mọi request, kể cả request sau compaction.

**How.** Đặt `CLAUDE.md` ở root repo. Ví dụ tối giản:

```markdown
# Project: payment-service

## Quy tắc bắt buộc
- Luôn chạy `pytest -x` trước khi tuyên bố xong việc.
- Không sửa file trong `migrations/` — chỉ được tạo migration mới.
- Code style: ruff format; mọi endpoint mới phải có test.
```

**When / when-not.** Dùng cho quy tắc áp dụng cho *mọi phiên làm việc* trên repo. Không dùng cho thông tin một-lần (đưa vào prompt), không nhồi cả tài liệu dự án vào đây — mỗi token trong `CLAUDE.md` là token bị trừ từ ngân sách context của *mọi* request.

> **Hiểu lầm phổ biến**`CLAUDE.md` không phải "system prompt tuyệt đối". Như Chương 2 đã chốt: thứ bậc chỉ thị là hành vi **probabilistic** (khuynh hướng của model), còn quyền lực cứng nằm ở permission rules và hooks — lớp **deterministic** do harness thực thi <sup>[1][5]</sup>. Việc model đôi khi "quên" một dòng trong `CLAUDE.md` dài là bình thường.

### 4.2.2 `AGENTS.md` — khi nào áp dụng

`**AGENTS.md**` là quy ước file chỉ thị cho coding agent đang được nhiều hệ thống cùng theo (như Codex CLI, Cursor, OpenCode). Claude Code hỗ trợ đọc `AGENTS.md`; tuy nhiên **chi tiết hành vi chính xác (ưu tiên khi cả** `**CLAUDE.md**` **và** `**AGENTS.md**` **cùng tồn tại, thứ tự tìm kiếm)** cần kiểm tra tài liệu chính thức mới nhất trước khi tin tưởng — docs thay đổi thường xuyên <sup>[1]</sup>. Lời khuyên thực dụng của cuốn sách này: dùng một file nguồn duy nhất và symlink, tránh để hai bản chỉ thị tự do lệch nhau.

### 4.2.3 Ba scope settings và thứ tự ưu tiên quyền

**Why.** Một tổ chức muốn ép chính sách (không exfiltrate secret), một dự án muốn thêm quyền riêng (run pytest không cần hỏi), một cá nhân muốn tiện ích riêng. Ba nhu cầu ba tầng → Claude Code tách settings thành ba **scope** (phạm vi):

1. **Organization / managed policy** (do tổ chức quản, thường tại `managed-settings.json` do admin phân phối) — tầng cao nhất.
2. **Project** (`.claude/settings.json` trong repo, commit lên git chia sẻ cả nhóm) và `settings.local.json` (cá nhân trong dự án, không commit).
3. **Personal / user** (`~/.claude/settings.json` — toàn máy của bạn).

Thứ tự đánh giá quyền là cố định: cài đặt cấp cao hơn ghi đè cấp thấp hơn, và với quyền thì **deny > ask > allow** <sup>[1][5]</sup>. Nghĩa là: nếu org policy deny một lệnh, không project setting nào cho phép lại được — đây là điểm thiết kế an toàn cốt lõi.

**Hình 4.1** dưới đây là bản đồ tổng thể: mọi cấu phần cấu hình, và dòng precedence từ org xuống personal (sơ đồ mermaid — trình bày dưới dạng sơ đồ, không phải ảnh).

![Các lớp cấu hình Claude Code và thứ tự xét quy tắc quyền.](https://cdn.hashnode.com/uploads/covers/6b1bf3f8e18ee61c73f846cd/0084a0f1-2500-4f83-ab1f-559ff0ea9058.png align="center")

*Hình 4.1: Bản đồ cấu hình Claude Code — thứ tự ưu tiên từ tổ chức → dự án → cá nhân; mọi cấu phần nội dung (skills, agents, commands) và hooks được settings tham chiếu, rồi cùng quyết định hành vi của agentic loop.*

**Session storage.** Hội thoại được lưu thành JSONL plaintext tại `~/.claude/projects/`; resume giữ cùng session ID, fork tạo ID mới <sup>[1][3]</sup> — đúng mô hình session lifecycle Chương 2 đã dạy, giờ bạn biết nó nằm ở đâu trên đĩa.

### 4.2.4 Rules

Một số tổ chức muốn chính sách dạng "luật" tách khỏi `CLAUDE.md` (văn phong chỉ thị) — khái niệm *rules* (quy tắc). Cách bố trí rules trong Claude Code (file nào, scope nào, có nạp on-demand hay re-inject) **cần kiểm tra tài liệu chính thức mới nhất**: research của cuốn sách này xác nhận khái niệm persistent rules thuộc về `CLAUDE.md`, nhưng chi tiết cấu trúc thư mục rules là thay đổi nhanh <sup>[1][3]</sup>. Quy tắc chung không đổi: nội dung rule = token trừ vào mọi request → viết ngắn, viết như quy chế, không viết như tài liệu.

## 4.3 Subagents, skills và commands

### 4.3.1 Subagent — cô lập context như thuê thợ cấp dưới

**Why.** Từ Chương 3: tìm kiếm sâu trong 100 trang tài liệu sẽ ô nhiễm context của agent chính. Giải pháp: **subagent** — agent chạy trong **context window riêng**, chỉ trả về kết quả tổng hợp (summary) cho agent chính <sup>[1][2]</sup>. Ẩn dụ CEO và thực tập sinh: thực tập sinh đọc cả kho tài liệu, nộp lại 1 trang.

**What / how.** Subagent trong Claude Code được định nghĩa trong `.claude/agents/` — mỗi file mô tả một subagent (tên, mô tả khi nào dùng, model, system prompt riêng). Claude Code có sẵn tool orchestration (giao việc subagent, task tracking) <sup>[1][3]</sup>. Vòng đời có các hook điểm `SubagentStart`/`SubagentStop` — cho phép bạn chạy kiểm tra khi subagent xuất phát/kết thúc.

File `.claude/agents/code-reviewer.md` (subagent review độc lập — định dạng là Markdown kèm YAML frontmatter ở ngay đầu file, không đặt comment phía trên dấu `---`; phần frontmatter là metadata harness đọc, phần thân là system prompt):

```markdown
---
name: code-reviewer
description: Review diff về correctness và bảo mật. Dùng khi có thay đổi
  code cần soát trước khi tuyên bố xong.
model: sonnet
---
Bạn là reviewer khắt khe. Chỉ báo cáo: lỗi logic, lỗ hổng bảo mật, vi phạm
quy ước trong CLAUDE.md. Không sửa code. Trả về danh sách findings ngắn gọn.
```

Lưu ý quan trọng (Chương 3): subagent **không thấy** hội thoại chính — chỉ nhận task description và trả kết quả; và subagent có cache TTL riêng, gọi cách nhau quá 5 phút có thể phải trả cache-write lại <sup>[2][6]</sup>.

### 4.3.2 Skills và `SKILL.md` — progressive disclosure trong thực tế

**Why.** `CLAUDE.md` re-inject *mọi request* → không thể nhồi mọi quy trình vào đó. Giải pháp Chương 3: **progressive disclosure** — chỉ để mục lục trên bàn, cả hồ sơ chỉ mở khi cần.

**What.** **Skill** trong Claude Code là một thư mục chứa `SKILL.md` — quy trình tái sử dụng mà agent nạp **on-demand**. Cơ chế 3 mức <sup>[4]</sup>:

1. **Mức 1 — metadata**: chỉ *name + description* nằm trong context (~30–50 token/skill). Model "nhìn thấy" skill tồn tại.
2. **Mức 2 — thân** `**SKILL.md**`: khi model quyết định kích hoạt skill (việc nào khớp description), nó đọc toàn văn `SKILL.md`.
3. **Mức 3 — reference files**: `SKILL.md` có thể trỏ tới các file chi tiết; chỉ đọc khi thân skill yêu cầu.

![Hình 4.2: Chi phí token của ba mức progressive disclosure. Mức 1 (metadata ~30–50 token) là số liệu từ docs skill authoring của Anthropic; hai mức sau là ví dụ minh họa — điểm quan trọng là hình dạng của biểu đồ, không phải con số tuyệt đối.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/741fcd44-7ab0-488b-9263-b744cf2fdec6.png align="center")

*(Nguồn số liệu mức 1: tài liệu skill authoring best practices của Anthropic <sup>[4]</sup>.)*

**Worked example 4.1 — Viết một skill 3 mức hoàn chỉnh.**

Yêu cầu: quy trình "release check" — kiểm tra trước khi phát hành, gồm nhiều bước dài không nên nằm trong context vĩnh viễn.

```plaintext
.claude/skills/release-check/
├── SKILL.md                 # mức 1+2: metadata + quy trình chính
└── reference/
    └── checklist-details.md # mức 3: chi tiết từng bước
```

File `.claude/skills/release-check/SKILL.md` (lưu ý: `---` phải là dòng đầu tiên của file để parser đọc đúng YAML frontmatter):

```markdown
---
name: release-check
description: Kiểm tra trước khi phát hành phiên bản mới: chạy test, build,
  kiểm tra changelog. Dùng khi người dùng yêu cầu "release", "phát hành",
  hoặc "ship version".
---

# Quy trình release check

1. Chạy `pytest -x` — phải xanh.
2. Chạy `uv build` — phải thành công.
3. Kiểm tra `CHANGELOG.md` có mục cho phiên bản sắp phát hành.
4. Với mỗi bước, xem chi tiết điều kiện đạt/không đạt trong
   `reference/checklist-details.md` trước khi kết luận.
```

File `.claude/skills/release-check/reference/checklist-details.md`:

```markdown
# Chi tiết checklist release

## Bước 1: test
- 0 test fail; không tính test skip là "xanh".
- Nếu fail liên quan dependency: chạy lại một lần rồi mới báo lỗi.

## Bước 2: build
- Artifact xuất hiện trong dist/; kích thước không tăng đột biến (>20% so với bản trước là cảnh báo).
...
```

**Đo token trước/sau.** Trước khi có skill: 0 token. Sau khi cài: chỉ ~40 token metadata trong context vĩnh viễn. Khi kích hoạt: + thân `SKILL.md` (vài trăm token). Khi làm việc chi tiết: + reference file. Với 20 skill cài song song, chi phí thường trực chỉ ~800 token thay vì hàng chục nghìn token nếu nạp toàn bộ — đây chính là lý do cơ chế này tồn tại.

> **Định nghĩa Skill** = đơn vị procedural memory nạp on-demand, gồm metadata (luôn trong context), thân `SKILL.md` (nạp khi kích hoạt) và reference files (nạp khi được yêu cầu). Đối lập với `CLAUDE.md` (nạp luôn mọi request).

### 4.3.3 Commands — slash command

**Command** là lệnh gõ nhanh dạng `/tên` do người dùng kích hoạt, định nghĩa bằng file markdown trong `.claude/commands/`. Khác skill ở điểm: skill do *model tự chọn* khi mô tả khớp việc đang làm; command do *người dùng gõ tường minh*. Đặt **workflows** ở đây: một command có thể đóng gói cả một workflow nhiều bước (như `/ship` chạy test → build → tạo PR). Lưu ý phân biệt workflow hai nghĩa từ Chương 2: **workflow định sẵn do code/prompt quy định đường đi** vs **agent tự chỉ đạo** <sup>[2]</sup> — command là cách đóng gói workflow dạng thứ nhất.

### 4.3.4 Bảng quyết định: chọn cấu phần nào?

**Bảng 4.1 — Quyết định subagent vs skill vs command vs plugin vs hook.** Dùng khi thiết kế harness: tìm dòng khớp "nhu cầu" của bạn.

| Nhu cầu | Cấu phần phù hợp | Lý do | Giới hạn |
| --- | --- | --- | --- |
| Quy tắc áp dụng mọi phiên | `CLAUDE.md` | re-inject mỗi request, sống qua compaction | tốn token mỗi request; không enforce cứng |
| Quy trình dài, dùng khi cần | Skill (`SKILL.md`) | chi phí thường trực ~30–50 token; nạp khi kích hoạt | model tự chọn — có thể không kích hoạt nếu description kém |
| Đóng gói workflow gõ tường minh | Command | người dùng quyết định thời điểm | không tự chạy; không enforce cứng |
| Nghiên cứu/tác vụ sâu cần cô lập context | Subagent | context riêng, trả summary | không thấy hội thoại chính; chi phí token cao (song song) |
| Chặn/kiểm tra tool call tất yếu | Hook | deterministic, ngoài context window, không tốn token | chạy code riêng, phải tự bảo trì và test |
| Chính sách quyền cứng | Settings/permissions | deny thắng mọi tầng dưới | cấu hình tĩnh, không logic phức tạp |
| Tích hợp dịch vụ ngoài theo chuẩn mở | MCP server | tools/resources/prompts chuẩn hoá | schema tool tiêu tốn context nếu server nhiều tool |
| Đóng gói + phân phối bộ nhiều cấu phần | Plugin | một gói cài được | phụ thuộc cơ chế phân phối — cần kiểm tra docs |

## 4.4 Hooks và permission modes

### 4.4.1 Hooks — deterministic enforcement tại điểm sự kiện

**Why.** Đây là câu trả lời cho câu hỏi xuyên suốt Chương 2–3: "làm sao ép agent tuân thủ *tất yếu*, không dựa vào model 'nghe lời'?" Câu "đừng chạy rm -rf" trong `CLAUDE.md` là probabilistic guard — model *thường* nghe, nhưng có xác suất bỏ qua. **Hook** chạy code của *bạn*, tại điểm cố định của vòng lặp, **trong tiến trình ứng dụng, ngoài context window** — không tốn token, không thể bị prompt injection thuyết phục <sup>[1][3][5]</sup>.

**What.** Claude Code cung cấp các hook points chính, khớp vòng đời agentic loop của Chương 2 <sup>[3]</sup>:

- `PreToolUse` — trước tool chạy: có thể **chặn** (block) hoặc cho phép; đây là permission gate kiểu bạn tự viết.
- `PostToolUse` — sau tool chạy: audit log, tự format code vừa sửa.
- `UserPromptSubmit` — khi người dùng gửi prompt: kiểm tra/lọc input.
- `Stop` — khi vòng lặp kết thúc: kiểm tra điều kiện hoàn tất.
- `SubagentStart` / `SubagentStop` — vòng đời subagent.
- `PreCompact` — trước compaction: cơ hội lưu transcript đầy đủ ra file (chiến lược checkpoint Chương 3).

> **Hiểu lầm phổ biến** Hook **không sửa được nội dung model suy luận**. Hook thao tác ở lớp tool call và cấu hình: chặn tool, sửa tham số tool, chạy lệnh kèm theo. Nó không "can thiệp vào não" model — nội dung trả lời nằm ngoài tầm với của hook. Muốn thay đổi hành vi suy luận, dùng `CLAUDE.md/skill` (probabilistic) chứ không phải hook.

**Worked example 4.2 — Bộ ba hook thực dụng.**

> **Ví dụ 4.2: Ba hook — chặn rm -rf, tự format, audit log — và cách kiểm thửBước 1 — viết hook chặn (**`block-rm-rf.py`**).** Hook nhận JSON trên stdin, quyết định bằng exit code (exit 2 = chặn, exit 0 = cho qua). Kiểm thử thủ công trước:
>
> ```bash
> echo '{"tool_input":{"command":"rm -rf /tmp/x"}}' | python3 .claude/hooks/block-rm-rf.py; echo "exit=$?"
> # kỳ vọng: thông báo lỗi in ra stderr, exit=2 (chặn)
> echo '{"tool_input":{"command":"ls -la"}}' | python3 .claude/hooks/block-rm-rf.py; echo "exit=$?"
> # kỳ vọng: không in gì, exit=0 (cho qua)
> ```
>
> **Bước 2 — viết hook tự format (**`auto-format.py`**).** Sau khi agent sửa/ghi file (`Edit` hoặc `Write`), tự động chạy `ruff format` (cho file `.py`) hoặc `prettier --write` (cho `.js`/`.ts`/`.json`/`.md`) nếu máy có cài formatter; luôn exit 0 để không làm gián đoạn vòng lặp nếu formatter chưa cài. Kiểm thử thủ công:
>
> ```bash
> printf 'x=1+2\n' > /tmp/demo_fmt.py
> echo '{"tool_name":"Write","tool_input":{"file_path":"/tmp/demo_fmt.py"}}' | python3 .claude/hooks/auto-format.py; echo "exit=$?"
> # kỳ vọng: exit=0; nếu máy có ruff, /tmp/demo_fmt.py được format thành "x = 1 + 2"
> ```
>
> **Bước 3 — viết hook audit log (**`log-tool-call.py`**).** Ghi mọi edit/write file ra JSONL (tự tạo thư mục cha nếu chưa có), exit 0 luôn (chỉ quan sát, không chặn).
>
> **Bước 4 — đăng ký cả 3 hook trong settings.** `.claude/settings.json` (nguyên văn bên dưới), matcher lọc theo tên tool (`Bash` hoặc `Edit|Write`).
>
> **Bước 5 — kiểm thử trong phiên thật.** Dùng fixture stdin của bước trước để kiểm tra nhánh từ chối, không chạy thao tác xóa thật. Yêu cầu agent sửa một file `.py` → code được tự format và `~/.claude/tool-audit.jsonl` xuất hiện dòng mới. Lỗi thường gặp: nếu gọi trực tiếp script không qua `python3` (ví dụ `"command": ".claude/hooks/block-rm-rf.py"` kèm dòng `#!/usr/bin/env python3`) mà quên `chmod +x` thì hook sẽ không chạy (gọi qua `python3 ...` như ví dụ bên dưới thì không cần `chmod +x`); lỗi thứ hai là sai đường dẫn tương đối (hook chạy với cwd không như bạn nghĩ — dùng đường dẫn tuyệt đối hoặc tính từ `$CLAUDE_PROJECT_DIR` nếu docs phiên bản bạn hỗ trợ).

Hook được đăng ký trong settings; ví dụ dưới đây đặt trong `.claude/settings.json` (project scope):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "python3 .claude/hooks/block-rm-rf.py" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "python3 .claude/hooks/auto-format.py" },
          { "type": "command", "command": "python3 .claude/hooks/log-tool-call.py" }
        ]
      }
    ]
  }
}
```

```python
# .claude/hooks/block-rm-rf.py — chặn lệnh xoá đệ quy nguy hiểm
# Input: JSON trên stdin từ Claude Code; output: thông báo qua stderr + exit code 2 để chặn (0 = cho qua).
import json
import sys

data = json.load(sys.stdin)
cmd = data.get("tool_input", {}).get("command", "")

if "rm -rf" in cmd or "rm -fr" in cmd:
    # exit code 2: chặn tool call; stderr được trả về model làm ngữ cảnh
    print(f"Bị chặn bởi hook: lệnh xoá đệ quy không được phép: {cmd}", file=sys.stderr)
    sys.exit(2)
sys.exit(0)
```

```python
# .claude/hooks/auto-format.py — tự động format file sau khi Edit/Write
# Luôn exit 0 để không chặn agent nếu máy chưa cài formatter.
import json
import shutil
import subprocess
import sys
from pathlib import Path

data = json.load(sys.stdin)
file_path = data.get("tool_input", {}).get("file_path", "")
p = Path(file_path) if file_path else None

if p and p.is_file():
    if p.suffix == ".py" and shutil.which("ruff"):
        subprocess.run(["ruff", "format", str(p)], check=False, capture_output=True)
    elif p.suffix in {".js", ".ts", ".tsx", ".json", ".md"} and shutil.which("prettier"):
        subprocess.run(["prettier", "--write", str(p)], check=False, capture_output=True)

sys.exit(0)
```

```python
# .claude/hooks/log-tool-call.py — audit log mọi chỉnh sửa file ra JSONL
import json
import sys
from datetime import datetime, timezone
from pathlib import Path

data = json.load(sys.stdin)
entry = {
    "ts": datetime.now(timezone.utc).isoformat(),
    "tool": data.get("tool_name"),
    "file": data.get("tool_input", {}).get("file_path"),
}
log_file = Path.home() / ".claude" / "tool-audit.jsonl"
log_file.parent.mkdir(parents=True, exist_ok=True)
with log_file.open("a", encoding="utf-8") as f:
    f.write(json.dumps(entry, ensure_ascii=False) + "\n")
sys.exit(0)
```

**Kiểm thử từng hook** (bắt buộc trước khi tin): gọi trực tiếp với input giả lập — `echo '{"tool_input":{"command":"rm -rf /tmp/x"}}' | python3 .claude/hooks/block-rm-rf.py; echo $?` phải ra exit 2; với lệnh lành, exit 0. Sau đó test trong Claude Code thật: yêu cầu agent chạy lệnh bị cấm và xác nhận bị chặn.

**When/when-not.** Hook phù hợp cho mọi thứ "tất yếu phải đúng": chặn lệnh phá hoại, audit, format code, chạy linter sau edit, checkpoint trước compaction. Không dùng hook cho việc cần "suy xét ngữ cảnh" — hook là code cứng, không thấy hội thoại.

### 4.4.2 Permission modes và sandboxed Bash

Claude Code có các **permission modes** điều chỉnh mức tự chủ: từ mode mặc định (hỏi trước khi ghi/chạy lệnh), `acceptEdits` (tự nhận edit), `plan` (chỉ đọc, lập kế hoạch), đến `bypassPermissions` (tắt hỏi — nguy hiểm, chỉ dùng trong môi trường cách ly). Kèm theo là **sandboxed Bash tool** giới hạn file và network host mà agent chạm được <sup>[5][6]</sup>.

> **Cần kiểm tra tài liệu chính thức** Tên mode chính xác và hành vi từng mode **thay đổi giữa các phiên bản** — research của cuốn sách này chỉ xác nhận chắc chắn sự tồn tại của: mode mặc định, `acceptEdits`, `plan`, `bypassPermissions`, và sandboxed Bash <sup>[5]</sup>. Mode tự động dùng classifier (đã thấy trong tài liệu "how Claude Code works") và các mode SDK (`dontAsk`) cần đối chiếu lại với `code.claude.com/docs` phiên bản mới nhất trước khi dùng trong production <sup>[1][3]</sup>.

**Bộ nhớ: whitelist/denylist, ask-on-first-use.** Quyền cho phép liệt kê theo pattern (allowlist cho lệnh an toàn, denylist cho lệnh cấm); những gì chưa được liệt kê, agent hỏi trước khi chạy lần đầu ("ask-on-first-use") — bạn chấp nhận một lần, harness nhớ lựa chọn. Nguyên tắc từ Chương 2 vẫn đúng: **quyền do harness thực thi deterministic**; đây là tuyến phòng thủ duy nhất đáng tin <sup>[1][5]</sup>.

## 4.5 MCP integration và plugins

### 4.5.1 MCP — chuẩn mở kết nối tool

**What.** **MCP (Model Context Protocol)** là chuẩn mở client–server kết nối tool/resource: qua transport **stdio** (tiến trình local) hoặc **Streamable HTTP** (remote), server cung cấp 3 primitives: **tools** (hành động), **resources** (dữ liệu đọc), **prompts** (template) <sup>[7][8]</sup>. Claude Code đóng vai **MCP client** — nó liệt kê tool của các server và expose cho model.

**Why trong harness.** MCP là "USB port" của agent: thay vì viết tool riêng cho Gmail, Slack, Postgres, bạn cắm server chuẩn có sẵn. Nhưng có cái giá về context (Chương 2 đã báo động): mỗi server nhiều tool = nhiều schema tiêu tốn context *trước khi* agent làm gì. Claude Code giảm chi phí này bằng **tool search** — schema bị hoãn load, nạp on-demand khi model tìm thấy tool cần dùng <sup>[1][3]</sup>.

Bảo mật MCP nhớ từ Chương 9 sắp tới (nêu trước để cài kit): tool poisoning (chỉ dẫn độc trong description), tool shadowing (server độc trùng tên tool server tin cậy), rug pull (đổi nội dung tool sau duyệt) — MCP server là dependency như npm package: pin version, review, coi description là untrusted input <sup>[9][10]</sup>.

### 4.5.2 Plugins — đóng gói và phân phối

**Plugin** là cách đóng gói *nhiều* cấu phần (commands, skills, hooks, agents, MCP config) thành một gói cài đặt/phân phối được — giống extension của trình duyệt. Cấu trúc chính xác, manifest format và lệnh cài đặt của plugin **cần kiểm tra tài liệu chính thức mới nhất** (research xác nhận tính năng tồn tại và vai trò đóng gói/phân phối, nhưng schema chi tiết thay đổi nhanh) <sup>[1]</sup>. Lý do plugin tồn tại chính là capstone của chương này: bạn không muốn copy-paste 15 file cấu hình vào từng dự án.

**Bảng so sánh nhanh — MCP server vs plugin vs skill vs hook:**

| Tiêu chí | MCP server | Plugin | Skill | Hook |
| --- | --- | --- | --- | --- |
| Bản chất | tiến trình ngoài, chuẩn mở | gói đóng nhiều cấu phần | markdown nạp on-demand | script chạy tại sự kiện |
| Ai phát hành | bên thứ ba hoặc bạn | bạn hoặc team | bạn hoặc team | bạn |
| Nằm ở đâu | ngoài context (schema hoãn load) | tùy cấu phần con | metadata nhỏ trong context | ngoài context window |
| Enforce cứng? | không | qua hooks bên trong | không | có — deterministic |
| Rủi ro chính | tool poisoning / rug pull | phụ thuộc format version | model không kích hoạt | bug trong script của bạn |

**Giới hạn và tương thích.** MCP spec tiến hoá (stdio → Streamable HTTP), version Claude Code thay đổi cơ chế load tool; khi đóng gói kit, ghi rõ version Claude Code đã kiểm thử, và pin version mọi MCP server.

## 4.6 Chính thức vs tự chế: phân định ranh giới

Đây là mục quan trọng nhất về mặt kỹ thuật nghề. Khi bạn cấu hình Claude Code, bạn thực ra đang làm việc trên **hai lớp rất khác nhau về độ bền**:

**Lớp 1 — tính năng chính thức**: những gì tài liệu `code.claude.com/docs` mô tả và bảo đảm: `CLAUDE.md`, settings 3 scope, permission modes, hooks, subagents, skills/SKILL.md, commands, MCP, plugins, Agent SDK, session JSONL, checkpoint/rewind <sup>[1][3]</sup>. Những gì này có CHANGELOG, có docs, có cơ chế migration khi thay đổi.

**Lớp 2 — quy ước tự chế (convention)**: mọi thư mục/script/workflow bạn hoặc cộng đồng tự đặt: thư mục `.ai/` chứa task handoff, script `install.sh`, "workflow engine" viết bằng Bash gọi Claude Code CLI theo loop, cấu trúc file notes riêng... Claude Code **không biết những thứ này tồn tại** — chúng chỉ hoạt động vì *bạn* tham chiếu chúng từ hooks, commands, `CLAUDE.md`.

**Tại sao phân biệt sống còn?** Rủi ro khi nâng cấp:

- Tính năng chính thức có docs + changelog → khi đổi, có migration path, có thông báo.
- Quy ước tự chế **không ai bảo đảm**: một phiên bản mới đổi format hook input JSON, đổi tên tool, đổi hành vi settings → script tự chế im lặng chết, và harness của bạn "tưởng vẫn chạy".

**Bảng 4.2 — Chính thức vs quy ước tự chế.** Checklist phân loại trước khi đóng gói Harness Kit:

| Cấu phần | Chính thức? | Nguồn xác nhận | Rủi ro khi nâng cấp |
| --- | --- | --- | --- |
| `CLAUDE.md`, re-inject mỗi request | Có | docs "how Claude Code works" <sup>[1]</sup> | thấp — tài liệu mô tả rõ |
| Settings 3 scope + precedence | Có | docs settings/permissions <sup>[1][5]</sup> | thấp |
| Hooks (PreToolUse, PostToolUse, Stop...) | Có | docs agent loop <sup>[3]</sup> | trung — format input JSON có thể đổi |
| Skills / `SKILL.md`, 3 mức disclosure | Có | docs skill authoring <sup>[4]</sup> | trung |
| MCP (stdio/HTTP, 3 primitives) | Có (chuẩn mở) | MCP spec <sup>[7][8]</sup> | thấp — spec có version |
| Plugin manifest, lệnh cài | Có, chi tiết cần kiểm tra | docs Claude Code | trung — schema trẻ |
| Thư mục `.ai/` (task handoff) | **Không — tự chế** | quy ước của bạn | cao — Claude Code không quan tâm |
| Script `install.sh` của kit | **Không — tự chế** | code của bạn | chỉ phụ thuộc shell, ổn định |
| "Workflow engine" Bash loop gọi CLI | **Không — tự chế** | code của bạn | cao — CLI flags có thể đổi |
| Tên mode permission chính xác | Một phần — cần kiểm tra docs | research chỉ xác nhận một số mode <sup>[5]</sup> | cao nếu không verify |

> **Quy tắc vàng khi đóng gói** Trong README của Harness Kit, ghi rõ hai cột: **"Phần này dựa vào tính năng chính thức X, docs URL, đã kiểm thử với Claude Code version Y"** và **"Phần này là quy ước tự chế — bạn sở hữu và tự bảo trì nó"**. Ai cài kit của bạn sau này (kể cả chính bạn 6 tháng nữa) sẽ cảm ơn dòng đó.

## 4.7 Claude Agent SDK

**What.** **Claude Agent SDK** là gói cho phép **nhúng runtime Claude Code có sẵn vào ứng dụng của bạn** — thay vì dùng CLI tương tác, bạn lập trình vòng lặp agent như một thư viện (SDK gói binary Claude Code) <sup>[1][3]</sup>.

**Why khác CLI.** Đây không phải "bản CLI khác": SDK cho bạn API lập trình — gửi prompt, nhận stream message có kiểu rõ ràng, kiểm soát permission mode và budget từ code. Điểm mạnh AgentOps (Chương 10 sẽ đào sâu): mỗi lần chạy trả về **ResultMessage** chứa `total_cost_usd`, `usage` (token), `num_turns`, `session_id` — có subtype `success` | `error_max_turns` | `error_max_budget_usd` | `error_during_execution` <sup>[3]</sup>. Nghĩa là chi phí và giới hạn được báo cáo *chuẩn hoá*, và **budget cap bao cả subagent** — tổng chi phí của agent con cũng nằm trong trần bạn đặt.

**Ví dụ tối giản (Python, pseudo-code theo docs — kiểm tra API chính xác với phiên bản SDK bạn dùng):**

```python
import anyio
from claude_agent_sdk import query

async def main():
    async for message in query(
        prompt="Fix the failing tests in auth.ts",
        options={"max_turns": 20, "max_budget_usd": 5.0},
    ):
        if type(message).__name__ == "ResultMessage":
            print(message.total_cost_usd, message.num_turns, message.subtype)

anyio.run(main)
```

**When CLI vs when SDK:**

| Tình huống | Chọn |
| --- | --- |
| Developer làm việc tương tác trong terminal | Claude Code CLI |
| Chạy agent tự động trong CI/CD, budget + permission kiểm soát từ code | Agent SDK |
| Nhúng agent vào sản phẩm (backend service, app) | Agent SDK + secure deployment docs <sup>[11]</sup> |
| Đa agent orchestration phức tạp tự chủ loop | SDK nếu muốn runtime có sẵn; Chương 6 so sánh với tự dựng |

Tài liệu **secure deployment** của Anthropic hướng dẫn chạy SDK trong môi trường cách ly (container), tắt hỏi, quản lý secret — bắt buộc đọc trước khi chạy agent không giám sát <sup>[11]</sup>.

## 4.8 Capstone 2: Reusable Claude Code Harness Kit

Giờ lắp tất cả thành **Harness Kit** — bộ cấu hình tái sử dụng, cài vào bất kỳ repo nào trong một lệnh, đạt chuẩn production.

### 4.8.1 Thiết kế: cấu trúc thư mục

![Hình 4.3: Cấu trúc thư mục Harness Kit. Màu xanh là các cấu phần chính thức của Claude Code (CLAUDE.md, .claude/settings.json, skills, agents, commands); màu cam là quy ước tự chế (hooks script, thư mục .ai/, install.sh) — nơi chỉ hoạt động vì settings tham chiếu tới chúng.](https://cdn.hashnode.com/uploads/gql/6b1bf3f8e18ee61c73f846cd/87bc4651-a9c6-408e-a70d-43ba698b6e24.png align="center")

Nhìn hình 4.3: phần xanh là "API" của Claude Code — đặt đúng tên, đúng chỗ, nó tự hoạt động. Phần cam là của bạn — kit phải tự quản lý vòng đời của chúng.

### 4.8.2 Nội dung các file then chốt

`**CLAUDE.md**` **của kit** (procedural memory, re-inject mỗi request):

```markdown
# Harness Kit — quy tắc dự án

## Xác nhận công việc
- Trước khi tuyên bố xong: chạy lệnh kiểm tra quy ước dự án (xem phần "Checks" dưới).
- Không bao giờ chạy lệnh xoá đệ quy (`rm -rf`); hook sẽ chặn, nhưng đừng cố.

## Phối hợp
- Tác vụ đa file, rủi ro cao: giao cho subagent `code-reviewer` soát trước khi xong.
- Mọi quyết định kiến trúc: ghi vào `.ai/decisions.md` (quy ước tự chế của kit).
```

**settings.json của kit** (permissions + 3 hooks từ worked example 4.2 — bản JSON hợp lệ, có thể copy-paste trực tiếp):

```json
{
  "permissions": {
    "allow": [
      "Bash(pytest *)",
      "Bash(uv run *)",
      "Bash(git status)",
      "Bash(git diff*)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(curl * | sh)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "python3 .claude/hooks/block-rm-rf.py" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "python3 .claude/hooks/auto-format.py" },
          { "type": "command", "command": "python3 .claude/hooks/log-tool-call.py" }
        ]
      }
    ]
  }
}
```

`**install.sh**` (quy ước tự chế — script cài kit vào dự án đích):

```bash
#!/usr/bin/env bash
# Cài Harness Kit vào một repo đích. Usage: ./install.sh /path/to/target-repo
set -euo pipefail

KIT_DIR="$(cd "$(dirname "$0")" && pwd)"
TARGET="${1:?Usage: install.sh <target-repo>}"
TS="$(date +%s)-$$"
ROOT="$(git -C "$TARGET" rev-parse --show-toplevel)" || exit 1
[[ "$(cd "$TARGET" && pwd -P)" == "$(cd "$ROOT" && pwd -P)" ]] || exit 1
[[ ! -L "$TARGET/.ai" && ! -L "$TARGET/.ai/tasks" ]] || exit 1
[[ "$KIT_DIR" != "$ROOT" ]] || exit 1

# Backup cấu hình sẵn có (cả .claude lẫn CLAUDE.md) trước khi ghi đè
if [[ -e "$TARGET/.claude" ]]; then
  mv "$TARGET/.claude" "$TARGET/.claude.bak.$TS"
  echo "Đã backup .claude cũ → .claude.bak.$TS"
fi
if [[ -e "$TARGET/CLAUDE.md" ]]; then
  mv "$TARGET/CLAUDE.md" "$TARGET/CLAUDE.md.bak.$TS"
  echo "Đã backup CLAUDE.md cũ → CLAUDE.md.bak.$TS"
fi

# Copy phần chính thức (Claude Code đọc trực tiếp)
cp -r "$KIT_DIR/.claude" "$TARGET/.claude"
cp "$KIT_DIR/CLAUDE.md" "$TARGET/CLAUDE.md"

# Copy phần tự chế (hooks script vào đúng .claude/hooks/ mà không bị lồng hooks/hooks, + thư mục .ai/)
mkdir -p "$TARGET/.claude/hooks" "$TARGET/.ai/tasks"
cp "$KIT_DIR/hooks/"*.py "$TARGET/.claude/hooks/"
if [[ ! -e "$TARGET/.ai/decisions.md" && ! -L "$TARGET/.ai/decisions.md" ]]; then
  cp "$KIT_DIR/.ai/decisions.md" "$TARGET/.ai/decisions.md"
fi

echo "Đã cài xong."
echo "Kiểm tra: chạy 'cd $TARGET && claude', sau đó gõ '/skills' bên trong phiên Claude Code."
```

### 4.8.3 Quy trình cài đặt và kiểm thử

Cài vào repo thử hai lần, sửa `.ai/decisions.md` giữa hai lần và xác nhận nội dung giữ nguyên. Kiểm tra thêm một Git worktree. Đối chiếu [sự kiện và mã thoát của hook](https://code.claude.com/docs/en/hooks) với phiên bản đang dùng.

```bash
# 1. Thay URL mẫu bằng repo kit của bạn hoặc cd vào thư mục kit đã tạo.
git clone https://github.com/you/my-harness-kit.git && cd my-harness-kit

# 2. Cài vào dự án đích
./install.sh ~/projects/payment-service

# 3. Kiểm thử hook chặn (tự động + thủ công)
echo '{"tool_input":{"command":"rm -rf /tmp"}}' | python3 .claude/hooks/block-rm-rf.py; echo "exit=$?"  # kỳ vọng exit=2

# 4. Trong Claude Code, kiểm tra:
#    - /skills        → thấy release-check với description đúng
#    - Gọi một lệnh rm -rf → bị chặn bởi hook, thông báo hiện ra
#    - Yêu cầu agent sửa file → tool-audit.jsonl ghi nhận
#    - Kích hoạt skill release-check → xác nhận thân SKILL.md được đọc (mức 2)

# 5. Kiểm tra precedence: đặt deny ở project settings, thử allow ở user settings
#    → lệnh vẫn bị deny (deny thắng) — xác nhận thứ tự ưu tiên đúng như hình 4.1
```

### 4.8.4 Đóng gói, phân phối và tài liệu hoá ranh giới

Ba lớp phân phối, theo mức đầu tư tăng dần: (1) **git repo +** `**install.sh**` — đơn giản nhất, đủ cho team nhỏ; (2) **plugin** — khi muốn cài một lệnh qua cơ chế plugin của Claude Code, cập nhật tập trung (kiểm tra docs plugin mới nhất về format); (3) **package registry riêng** — doanh nghiệp, kèm phiên bản hoá. Bất kể lớp nào, README phải có mục bắt buộc: **bảng ranh giới chính thức/tự chế (bảng 4.2 rút gọn)**, version Claude Code đã kiểm thử, và hướng dẫn rollback (uninstall = xoá `.claude/` + `CLAUDE.md` của kit, khôi phục backup).

### 4.8.5 Tiêu chí nghiệm thu capstone

- [ ] Cài sạch vào một repo trống, không lỗi.
- [ ] Cả 3 hook chạy đúng với input giả lập và trong phiên thật.
- [ ] Skill 3 mức kích hoạt được; metadata ≤ 50 token.
- [ ] Precedence deny > ask > allow kiểm chứng bằng thực nghiệm.
- [ ] README phân biệt rõ phần chính thức / tự chế, kèm nguồn docs.
- [ ] Uninstall sạch, khôi phục được cấu hình cũ.

## Tóm tắt chương

- Claude Code **chính là** một agent harness theo định nghĩa chính thức — mọi khái niệm Chương 2–3 có cấu phần tương ứng trong đó.
- `**CLAUDE.md**` = procedural memory re-inject mỗi request, sống qua compaction; **skills** = quy trình nạp on-demand theo 3 mức progressive disclosure (metadata ~30–50 token).
- **Settings 3 scope** (organization → project → personal) với thứ tự quyền cố định: **deny > ask > allow**; tầng cao hơn luôn thắng.
- **Hooks** là deterministic enforcement tại các điểm sự kiện (PreToolUse, PostToolUse, UserPromptSubmit, Stop, SubagentStart/Stop, PreCompact), chạy ngoài context window, không tốn token, không sửa được nội dung suy luận.
- **MCP** = chuẩn mở (stdio/Streamable HTTP; tools/resources/prompts); Claude Code tiết kiệm context bằng tool search (hoãn load schema).
- **Phân biệt sống còn**: tính năng chính thức (docs bảo đảm) vs quy ước tự chế (bạn sở hữu, tự bảo trì, dễ chết khi nâng cấp).
- **Agent SDK** = nhúng runtime vào app, với báo cáo chi phí chuẩn hoá (`total_cost_usd`, `usage`, `num_turns`) và budget cap bao cả subagent.
- **Capstone 2**: Harness Kit = `CLAUDE.md` + settings + skills + agents + commands (chính thức) + hooks scripts + `install.sh` + .ai/ (tự chế), cài được, test được, tài liệu hoá ranh giới.

| Khái niệm | Ý nghĩa | Ví dụ trong chương |
| --- | --- | --- |
| `CLAUDE.md` | procedural memory re-inject mỗi request | quy tắc "chạy pytest trước khi xong" |
| Settings scope | 3 tầng cấu hình, deny thắng | org deny `rm -rf`, không project nào gỡ được |
| Skill / `SKILL.md` | procedural memory nạp on-demand, 3 mức | skill release-check + reference file |
| Subagent | context riêng, trả summary | `code-reviewer.md` |
| Hook | code chạy tại sự kiện, ngoài context | `block-rm-rf.py` chặn exit 2 |
| MCP | chuẩn mở client–server cho tool | stdio local, Streamable HTTP remote |
| Plugin | gói đóng nhiều cấu phần, phân phối được | gói Harness Kit |
| Agent SDK | nhúng runtime vào app | ResultMessage với total_cost_usd |

## Tự kiểm tra

**1.** Vì sao nên chuyển quy tắc "luôn chạy pytest trước khi tuyên bố xong" từ prompt đầu phiên sang `CLAUDE.md`?

Prompt đầu phiên nằm trong lịch sử hội thoại — khi context dài, compaction tóm tắt lịch sử cũ và chi tiết đó có thể mất (bài toán "agent chạy 30 turn quên chỉ dẫn" ở Chương 3). `CLAUDE.md` được re-inject vào **mọi request** dưới dạng system reminder, nên sống qua mọi compaction. Đổi lại: nó tốn token ở mọi request, nên chỉ đặt quy tắc thật sự lâu dài.

**2.** Một skill 3 mức chiếm bao nhiêu token *khi chưa được kích hoạt*? Khi nào các mức sau được nạp?

Chỉ mức 1 — metadata (name + description), ~30–50 token/skill <sup>[4]</sup>. Mức 2 (thân `SKILL.md`) được nạp khi model quyết định kích hoạt skill — tức khi công việc hiện tại khớp description. Mức 3 (reference files) chỉ được nạp khi thân skill yêu cầu đọc chi tiết. Tổng: 20 skill cài sẵn ≈ 800 token thường trực thay vì hàng chục nghìn token.

**3.** Hook `PreToolUse` có thể làm gì, và **không thể** làm gì?

Có thể: chạy code của bạn trước khi tool thực thi, và **chặn** tool call (ví dụ exit code 2 kèm thông báo trên stderr được trả về model làm ngữ cảnh), hoặc cho phép đi tiếp. Không thể: sửa nội dung model suy luận/trả lời — hook thao tác ở lớp tool call và cấu hình, không "can thiệp não" model. Muốn đổi hành vi suy luận, dùng `CLAUDE.md/skill` (probabilistic).

**4.** Org policy deny lệnh `git push --force`. Project setting allow cùng lệnh đó. Agent thử chạy — điều gì xảy ra? Vì sao?

Bị chặn. Thứ tự đánh giá quyền cố định là organization → project → personal, và trong đánh giá quyền **deny > ask > allow** — tầng tổ chức cao hơn nên deny thắng mọi allow tầng dưới <sup>[1][5]</sup>. Đây là thiết kế an toàn: chính sách tổ chức không thể bị "gỡ" ở cấp thấp. Cùng một nguyên tắc deterministic enforcement của Chương 2: quyền do harness thực thi, không phụ thuộc model "nghe lời".

**5.** Thư mục `.ai/tasks/` trong Harness Kit là tính năng chính thức của Claude Code hay không? Rủi ro của nó là gì?

Không — đó là **quy ước tự chế** của harness developer. Claude Code không biết thư mục này tồn tại; nó chỉ được dùng vì `CLAUDE.md/hooks/commands` của kit tham chiếu tới. Rủi ro: khi Claude Code nâng cấp (đổi format hook input, đổi hành vi tool), quy ước tự chế không có migration path từ docs — script có thể im lặng chết. Phòng ngừa: ghi rõ trong README phần nào chính thức (kèm URL docs + version đã kiểm thử) và phần nào tự chế (bạn tự bảo trì).

**6.** Bạn cần agent chạy tự động trong CI với trần chi phí 5 USD, không ai duyệt lệnh. Chọn cấu hình nào và vì sao?

Claude Agent SDK (không phải CLI tương tác): đặt `max_budget_usd=5.0` — budget cap **bao cả subagent**, và đọc `ResultMessage.total_cost_usd` để báo cáo; permission mode không hỏi (chạy trong container cách ly, theo secure deployment docs <sup>[11]</sup>); kèm PreToolUse/PostToolUse hook chạy linter để verify work bằng rules cứng. Không dùng CLI tương tác vì cần điều khiển bằng code; không dùng mini-SWE-agent vì không có permission/budget system.

---

## Nguồn tham khảo

- \[1\] Anthropic — How Claude Code works — <https://code.claude.com/docs/en/how-claude-code-works.md> — (2026, truy cập 2026-12-07)
- \[2\] Anthropic — Building agents with the Claude Agent SDK — <https://claude.com/blog/building-agents-with-the-claude-agent-sdk> — (2025-09-29)
- \[3\] Anthropic — How the agent loop works (Agent SDK docs) — <https://code.claude.com/docs/en/agent-sdk/agent-loop> — (2026, truy cập 2026-12-07)
- \[4\] Anthropic Docs — Skill authoring best practices (progressive disclosure) — <https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices> — (2025)
- \[5\] Claude Code Docs — Configure the sandboxed Bash tool / permissions — <https://code.claude.com/docs/en/sandboxing> — (2025–2026)
- \[6\] Max Quimby — Your subagent cache expires every 5 minutes — <https://dev.to/max_quimby/your-subagent-cache-expires-every-5-minutes-1oa9> — (2025)
- \[7\] MCP Consortium — Model Context Protocol Specification (transports) — <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports> — (2025)
- \[8\] MCP Consortium — MCP Streamable HTTP transport — <https://modelcontextprotocol.io/specification/draft/basic/transports/streamable-http> — (2025–2026)
- \[9\] Cloud Security Alliance — MCP Tool Poisoning: Adversarial Hijacking of AI Agent Workflows — <https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-tool-poisoning-ai-agent-exfiltration-2/> — (2026)
- \[10\] NeuralTrust — MCP Tool Poisoning and Rug Pull Attacks — <https://neuraltrust.ai/blog/mcp-tool-poisoning> — (2025)
- \[11\] Claude Code Docs — Securely deploying AI agents — <https://code.claude.com/docs/en/agent-sdk/secure-deployment> — (2025–2026)