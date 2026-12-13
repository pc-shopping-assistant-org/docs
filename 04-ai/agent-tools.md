# Agent and tools

ReAct ở đây là vòng **chọn action → gọi tool → quan sát → chọn tiếp** trong LangGraph.
Agent được linh hoạt khám phá; application giữ requirements và kết quả đúng contract.

Adapter có streaming gửi public text qua draft DELTA trong lúc execution tiếp tục.
Adapter Qwen hiện trả toàn bộ response sau khi model gọi xong. Tool JSON và reasoning
được giữ trong runtime. Grounding, completion và CAS áp dụng cho kết quả cuối của
cả hai đường. Xem [SSE contract](../05-api/stateful-chat-v1.md#sse-contract).

Đã đọc [Architecture](../02-architecture/ai-architecture.md)? Trang này đi sâu vào vòng agent.

## Agent lifecycle

```text
Load accepted context → Agent
                                               │
                  ┌────────────────────────────┼───────────────────────┐
                  ▼                            ▼                       ▼
              CALL_TOOLS[]            PROPOSE_REQUIREMENTS     ASK_CLARIFICATION
              Policy/dispatch         Resolve/confirm/merge     Persist pending
                  │                            │                       │
                  └──── Observe → Agent ◄───────┘                 WAITING_INPUT
                                      │
                                 FINAL_ANSWER
                          Grounding + completion
                                      │
                              Prepare publication
```

Các node, bảng routing và bước kiểm tra publication dùng chung `ReActPhase`.
Checkpoint lưu `ReActPhase.code` dưới dạng chuỗi, nên graph có thể resume từ các
checkpoint đã lưu trước đó.

Requirement resolution không là mandatory prefix của mọi câu hỏi. Agent có thể
đọc catalog/web trước khi đủ thông tin build. Nó không được đổi BUILD/COMPARE thành
ANSWER chỉ để kết thúc sớm.

Lượt mới vào agent trực tiếp, không task extractor hoặc `register_tasks`.
Model có thể trả nhiều native tool calls trong cùng response. Application kiểm tra
từng call; các lượt đọc độc lập chạy song song trên cùng working state.
Hội thoại thường trả text ngay. Task/pending đã chấp nhận tiếp tục dùng binding cũ.
Các interpreter chọn/sửa pending hiện có vẫn giữ nguyên; backlog agent-first cho
nhánh này nằm ở ISSUE-150.

Internal RESPOND tạo response cho lượt hiện tại, không công nhận business completion.
Khi có pending, agent có thể giải thích context và publish response trong khi giữ
nguyên task/proposal; application revalidate việc bảo toàn này trước CAS.

Build clarification lấy blockers từ requirement compiler. Backend dựng câu hỏi và
lưu `WAITING_INPUT` để người dùng trả lời ở lượt sau. Khi BUILD đã xác định và
yêu cầu vừa được cập nhật, graph hỏi tiếp trực tiếp nếu vẫn còn thiếu thông tin.
Ví dụ, sau khi nhận ngân sách, graph chỉ hỏi nhu cầu sử dụng.
Lượt tiếp theo nhận mã còn thiếu trong `pending.missing_fields`. Một số tiền
đứng riêng trả lời câu hỏi về mức chi tối đa được resolve thành giới hạn `LTE`.

Compiler, catalog policy và bộ dựng câu hỏi dùng chung `CompilationReason` và
`CompilationStatus`. JSON của checkpoint lưu mã chuỗi ổn định.

Blockers dựa trên tồn kho hoặc thông số chỉ được dùng sau khi có catalog snapshot.
Hết tồn của SKU đã pin thì hỏi có muốn đổi mẫu. Thiếu thông số thì nêu giới hạn dữ liệu.
Yêu cầu đã chấp nhận vẫn được giữ cho đến khi người dùng thay đổi hoặc xác nhận.

## Actions and protocol

| Action | Effect |
| --- | --- |
| `CALL_TOOLS` | Mảng typed invocations; checkpoint cũ `CALL_TOOL` vẫn đọc được |
| `PROPOSE_REQUIREMENTS` | Draft được application resolve/validate; không tự merge |
| `ASK_CLARIFICATION` | Yêu cầu backend xác định và diễn đạt blocker của build |
| `FINAL_ANSWER` | Candidate phải qua grounding/completion trước publish |
| `RESPOND` | Hội thoại thường hoặc câu hỏi chen ngang; không tự hoàn tất task |

Model response không cấp owner, revision, checkpoint selector hay trusted task kind.
V2 action schemas: [tool reference](../05-api/tool-contracts.md).

Model trả text thường cho hội thoại, hoặc native function call. Control functions
`propose_requirements`, `ask_clarification`, `submit_result` được normalize thành
internal actions. `submit_result` chọn bằng chứng và trường cần hiển thị.
Application suy ra outcome từ canonical ledger. `task_index=null` trả grounded
response cho lượt này mà không hoàn tất task pending. Model không xuất JSON
FlexibleDecision; union này chỉ còn là representation nội bộ/đọc dữ liệu đã lưu.

Protocol `compact-native-tools-v8` giữ wire nhỏ. Proposal dùng items phẳng với
`value`, optional `unit`, `quote`; application chuyển thành domain draft và validate.
Không chạy extractor lần hai. Khi tra driver mà thiếu hệ điều hành, model có thể
gọi `ask_clarification({"field":"operating_system"})`. Server kiểm tra lại trường
còn thiếu và tạo câu hỏi. Lượt này không hoàn thành tác vụ đang chờ. Câu hỏi
làm rõ cấu hình PC vẫn do application tạo từ yêu cầu còn thiếu.
Submit dùng `refs`/`calls`. Các trường trích dẫn web chỉ mở sau khi đọc được nguồn.
Serving/training dùng chung projection; không đưa toàn bộ domain JSON schema vào tools.

`predicate` chỉ là tên thuộc tính (`budget`, `use_case`, `capacity`), tách khỏi
`subject`. Chuỗi số nguyên có `unit` được chuyển thành quantity bằng code; số
không có đơn vị không tự đổi thành capacity/giá. `build_pc` không nhận objective:
application tự tải catalog và chọn policy, không cần search từng linh kiện trước.
Khi sửa yêu cầu, `target_id` lấy từ state hiện tại. GOAL/REQUIREMENT scope được
bind theo ID đã tồn tại; ID không tồn tại vẫn reject, thiếu ID vẫn hỏi làm rõ.

**Source evidence:** model chỉ trả quote nguyên văn khi trích xuất
requirements, chọn/sửa pending hoặc đề xuất requirements trong ReAct. Application
tìm quote rồi tính `start/end` trước khi ghi state. `propose_requirements` chỉ gửi
thay đổi. Nếu `source_text` sao chép nguyên văn tin nhắn hiện tại, application
dùng chính tin nhắn đó để bind. Proposal dựa trên lịch sử hoặc nội dung do model
đề xuất vẫn cần xác nhận. Model không cung cấp offset. Checkpoint cũ vẫn đọc theo
contract nội bộ có span.

Native tool calling dùng OpenAI/Gemini/Qwen adapters; không text parser/`exec`.
Chỉ bind allowed subset. Mặc định tối đa **4 calls/batch, 8 calls/run**.
Search hai sản phẩm có thể chạy cùng lượt; search rồi đọc URL mới tìm thấy cần lượt
sau. Requirement controls chạy riêng, merge xong mới build. Optimizer chạy tuần tự.
Mỗi call có result COMPLETED/REJECTED/FAILED riêng và ToolMessage khớp call_id;
lỗi dependency ở một call không làm mất kết quả những call khác.
Graph và model projection dùng chung `require_tool_results`. Khi đọc transcript
mà vẫn còn call thiếu result, guard ném `UnresolvedToolCallError`.
Native task writes giữ kết quả đã hoàn tất khi batch bị ngắt. Recovery dùng đúng
checkpoint được coordinator cho phép, không lấy latest/orphan của thread.
Ledger giữ nguyên dữ liệu; projection model tối đa 12 KB/result, toàn request
(prompt, schemas, history, observations) tối đa 128 KB, window nguyên nhóm call/result.
Đây là giới hạn byte bảo thủ, không phải phép đếm token hay cam kết billing.
Repair hữu hạn dùng static feedback và durable attempt mới.

Build result chỉ đưa outcome đã đối chiếu, cấu hình được chọn và diagnostics cho
model. Candidates/pool IDs nằm trong ledger để replay, không nhét vào prompt.
Chọn `build_ref` hợp lệ đủ để application lấy evidence ref tương ứng. Một build đã
bắt đầu không được bỏ completion check bằng cách chuyển sang text thường; repair
yêu cầu `submit_result` khi optimizer đã có kết quả. `SEARCH_INCOMPLETE` không được
diễn giải thành thiếu ngân sách hay vô nghiệm.
Khi graph đã nhận đề xuất thay đổi gắn với tin nhắn hiện tại, kết quả build chỉ
được publish sau khi yêu cầu được xác thực và áp dụng. Receipt từ bộ yêu cầu cũ
không đủ để dùng lại cấu hình khi repair đã hết lượt.

Capacity hiện tại: tối đa 3.000 mapped variants, 30 trang ×100 sản phẩm; vẫn dùng
48 IO attempts/run. Checkpoint tối đa16 MB, canonical build result tối đa8 MB;
tool khác vẫn128 KB và model observation vẫn12 KB. Đây là giới hạn V1 đã test với
2.391 SKU; vượt giới hạn phải fail rõ, không cắt candidates âm thầm.

Gemini provider signature được giữ opaque theo call cho protocol recovery, không
là tool args/public output. Không gửi hidden reasoning ra frontend.
Control acknowledgements được checkpoint riêng với business ledger; AIMessage và
ToolMessage được project theo model-step order. Resume không chạy lại transition
đã commit để tạo acknowledgement.

## Tools

| Tool | Used for |
| --- | --- |
| `search_catalog` | BM25 + semantic retrieval, lọc brand/category/giá/tồn kho, đối chiếu catalog |
| `get_product_details` | Đọc detail/evidence một product |
| `compare_products` | So sánh 2–5 products |
| `build_pc` | Tạo mới/điều chỉnh từ trusted requirements qua optimizer/verifier |
| `search_web` | Tìm nguồn |
| `read_web_page` | Đọc nội dung/facts của nguồn đã chọn |
| `research_hardware` | Search + đọc review theo performance, nhiệt/ồn, VRM/BIOS, RAM, SSD, PSU, airflow, lỗi hoặc specs |
| `research_compatibility` | Search + đọc nguồn về hai model: BIOS, clearance, connector và concern cụ thể |
| `research_workload` | Search + đọc yêu cầu hoặc benchmark game/application với điều kiện user đã cung cấp |
| `research_pc_build` | Nghiên cứu từng linh kiện trong build hiện tại/đã lưu; báo nguồn đọc được và phần còn thiếu |
| `research_driver` | Tìm/đọc trang driver, BIOS, chipset hoặc RGB của đúng hãng; không tải/cài phần mềm |

Mỗi lần gọi `search_catalog` nhận tối đa một hãng. Model có thể gửi nhiều
truy vấn độc lập trong cùng lượt và cần kiểm tra thông số trên từng sản phẩm.

Khi tìm thành công nhưng không có sản phẩm, model nhận `COMPLETED` kèm
`NO_RESULTS`, số lượng 0 và tham số đã gửi nếu còn đủ chỗ. Kết quả này chỉ
áp dụng cho truy vấn đó. Backend không xác nhận từng bộ lọc đã áp dụng.
Lỗi kết nối có mã riêng. Khi thiếu bằng chứng, runtime dùng Ledger để
báo các lần tìm rỗng, lỗi và bằng chứng chưa dẫn hoặc chưa đủ.
Khi so sánh, phải dẫn đủ sản phẩm đã chọn dù một ứng viên riêng lẻ chỉ
khớp một trong các mã model người dùng nêu.

`search_catalog` gửi `query` tới BM25 và `semantic_query` tới kNN của search-service,
gộp product IDs bằng RRF (`k=60`), rồi đọc catalog canonical để xác nhận ACTIVE,
brand/category và giá/tồn kho trên **cùng SKU**. Elasticsearch chỉ chọn candidates;
catalog mới cung cấp facts. Mỗi HTTP call có durable IO reservation riêng.
Với `category`, AI tra `GET /categories` để đổi mã `hardwareType` (ví dụ `MONITOR`)
hoặc tên danh mục hiện có thành ID đang hoạt động. Nếu một mã có nhiều danh mục,
AI tìm theo từng `categoryId`, gộp theo product ID và kiểm tra lại danh mục từ catalog.
Fallback cũng dùng các ID đã resolve. Bộ lọc không nhận diện được trả `CATEGORY_UNRESOLVED`.
Nếu không cấu hình `AI_SEARCH_API_URL` hoặc index không có kết quả, fallback catalog
giữ nguyên keyword; không đổi semantic query thành danh sách sản phẩm bất kỳ.
Embedding chưa cấu hình/không sẵn sàng ở search-service thì dùng lexical fallback;
Redis cache tối đa500 kết quả/query+filters, TTL5 phút. Canonical revalidation vẫn chạy.

`submit_result` có thể chọn `refs`, `calls`, `build_ref` hoặc explanation refs.
Nếu chỉ có đúng một canonical catalog/detail/comparison/build result đã hoàn tất,
application có thể tự chọn nó; nhiều result vẫn cần lựa chọn rõ ràng.

### Trả lời thông số catalog

Với câu hỏi thông số, model chọn `specs` gồm các khóa trong `specifications`.
Ví dụ `["ram_slots", "m2_slots"]` yêu cầu hai trường trên từng sản phẩm đã
chọn. Native và compact dùng `refs`. Constrained có thể chọn bằng số thứ tự
trong menu evidence của lần gọi hiện tại.

Server lấy giá trị đơn từ từng bản ghi, giữ cả `0` và `false`. Khi thiếu
trường, kết quả giữ phần đã xác minh và trả `UNRESOLVED` với lý do
`PRODUCT_FOUND_BUT_SPEC_MISSING`. Trường thiếu không được điền từ sản phẩm khác.
Publication dựng lại câu trả lời từ Ledger cùng revision.

Với câu trả lời gắn trường, server thay phần diễn giải bằng dữ liệu catalog.
Khi có evidence catalog, SSE chờ nội dung đã xác minh để tránh hiện số liệu
nháp. Các lượt tư vấn không gắn trường vẫn có thể dùng diễn giải của model.

### Nguồn web

Research tools trả evidence từ trang thực sự đã đọc. Snippet không thành evidence.
Pipeline tra registry hãng trước, review domain theo chủ đề sau; lọc cả result/final
URL và giữ từng tier/query/status. Registry cấu hình bằng `AI_WEB_RESEARCH_SOURCES`;
không tự search toàn web khi hãng chưa xác định. Specs có thể dừng ở nguồn hãng;
đánh giá hiệu năng/chất lượng vẫn cần independent evidence.
`research_pc_build` dùng current-run `build_ref` hoặc accepted saved snapshot; không
nhận danh sách linh kiện/giá do model tự cấp. `READABLE` chỉ nói nguồn đọc được,
không chứng minh bài viết liên quan hoặc benchmark áp dụng cho toàn bộ cấu hình.
Phạm vi và ví dụ: [web research](web-research.md#research-tools).

Requirements tra publisher đã đăng ký rồi Steam, không review sites. Driver chỉ
tra registry hãng; không resolve được thì `SOURCE_UNRESOLVED`, không tìm mirror.
Các helper cũ dùng chung presets/policy, không expose thêm tám agent tools.

Không cần `adjust_build`; requirements đã merge quyết định lần build tiếp theo.
Commerce helpers không tự thành tools. Runtime không expose cart/order/payment mutation.

Helper Python `find_compatible_alternatives(args, catalog)` cũng không là tool V2.
Caller truyền active canonical `ComponentSpec` có ID; helper lọc category, mức giá
và socket/RAM được yêu cầu, sắp giá/ID rồi áp dụng limit. Thiếu catalog thì báo lỗi;
không có candidate phù hợp thì trả rỗng. Đây là matching theo tiêu chí, không phải
chứng nhận tương thích toàn bộ build. `in_stock=null` vì input chưa có stock evidence;
message là `CATALOG_ALTERNATIVES_FOUND` hoặc `CATALOG_ALTERNATIVES_EMPTY`.

## Tool policy

`allowed_tools(context)` tính subset theo trusted state; dispatcher recheck ngay
trước execution. Thiếu canonical catalog hoặc requirements chưa compile-ready thì
không expose `build_pc`. Read tools vẫn dùng được khi user đang khám phá.

Schema validation, policy và authorization khác nhau. Tool args hợp lệ không có
nghĩa được phép execute. Budget/deadline/cancel và principal do application cấp,
không lấy từ model.

## Ledger and observation

Typed ToolResult là canonical execution truth. LangGraph checkpoint giữ ledger;
AIMessage/ToolMessage được project từ complete, context-matching ToolRecords.

- Call ID khác args bị reject; cùng ID không cho phép sửa outcome.
- Current-run ledger giữ nguyên sau merge; stale-context results bị loại khỏi projection.
- Turn mới không copy toàn bộ ledger cũ; ancestors/evidence vẫn giữ trong checkpoint history.
- Native resume dùng outcomes đã commit, không execute lại tool chỉ để tạo ToolMessage.
- Attempt SUCCEEDED không chứng minh ToolResult đã checkpoint; hai loại ledger khác nhau.

Hash binds args/requirements/catalog. Giá hoặc build từ context cũ không tự thỏa
task sau khi requirements đã đổi.

## Requirements and consent

Proposal branch dùng [requirement pipeline](requirements.md). Explicit user changes
cần source-bound extraction/resolution; agent-origin changes cần immutable confirmation.

Ví dụ: user yêu cầu RAM32GB; agent muốn giảm RAM để tăng GPU. Đây là proposal,
không phải user instruction. “OK” phải gửi đúng proposal ID/hash/revision/base hash;
không chấp nhận một proposal đã bị đổi nội dung.

Merge chỉ sửa working state. Application replay/revalidate receipts từ accepted/
confirmed base trước publish; model confidence/source span không là authority tự thân.

## Requested tasks

Task registration dùng bounded accepted history để hiểu follow-up, nhưng không
được dùng history làm current facts hoặc new consent.

| Task | Completion requirement |
| --- | --- |
| BUILD | Verified feasible build hoặc scope-proven infeasibility |
| COMPARE | Đủ requested product subjects/evidence |
| EXPLAIN_SAVED_BUILD | Exact authorized accepted snapshot, đúng historical/stale label |
| ANSWER | Grounded selected evidence |
| Pending clarification | Original task giữ pending, không downgrade |

Product attachments dùng product IDs: một product là ANSWER; 2–5 là COMPARE.
Names cần canonical resolution; ambiguous binding giữ pending và có offered options.
Chưa bind đủ subjects không chặn read exploration nhưng không được công nhận completion.

Saved-build explanation không tạo fake tool call. Nó dùng snapshot từ accepted base,
giữ historical spending; không đáp ứng một task BUILD mới. Arbitrary older-run selectors
còn backlog.

## Grounding and completion

**Grounding:** câu trả lời dựa vào evidence nào?
**Completion:** evidence đó có đáp ứng đúng task user yêu cầu không?

Facts về giá/SKU/spec/tổng tiền được server render từ typed results. Web content-only
dùng exact excerpts; [web research](web-research.md) giải thích structured facts.

Qualitative explanation cần refs thuộc selected evidence và được ghi nhãn nhận định.
Ref validation không chứng minh mọi câu prose đúng; factuality/semantic eval là quality
gate riêng. Full claim-level extension không được giả là đã implemented.

| Final outcome | Required evidence |
| --- | --- |
| BUILT | Current verified optimizer receipt/build |
| INFEASIBLE | Actual sound search proof trong declared candidate scope |
| SEARCH_INCOMPLETE | Chưa tìm được nghiệm, thiếu completeness proof |
| INSUFFICIENT_EVIDENCE | Typed missing/empty/UNKNOWN/CONFLICT evidence phù hợp |
| DEPENDENCY_UNAVAILABLE | Actual failed dependency/tool outcome |
| ANSWERED | Grounded answer cho registered task |

Không tìm thấy ≠ không tồn tại. Backend error, advice hoặc stale result không là
infeasibility proof. SEARCH_INCOMPLETE không hoàn thành BUILD bằng khẳng định vô nghiệm.

Multi-task candidate phải cover từng registered task index đúng một lần.
Application validate từng task; có thể lưu build hợp lệ dù một task nghiên cứu web
còn unresolved. Overall completion chỉ khi tất cả tasks hoàn thành.

## Publication

Final action vẫn là candidate. Graph chuẩn bị sanitized accepted snapshot; coordinator
recheck task/grounding, receipts, native lineage, stop proof và CAS revision/head.
Working refs, ledger, internal owner/execution metadata không ra public DTO.

SSE chỉ project journal; COMPLETED sau successful publication. Disconnect không cancel,
không reconnect tự động. [State/recovery](context-management.md) giữ protocol chi tiết.

## Core acceptance

Read trước khi đủ budget; clarification không mất task; agent changes không tự merge;
unsupported không bị bỏ ngầm; stale evidence không publish; build cần optimizer/verifier;
resume reuse committed work; stop/lineage/CAS giữ accepted head bất biến khi fail.

Verification records: [core audit](core-audit.md), không suy live correctness từ test counts.

**Next:** [Requirements](requirements.md) · [Add a tool](guides/add-tool.md).
