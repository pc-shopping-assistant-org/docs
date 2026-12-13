# Agent Observability (Token Usage, Context Window & Performance)

Tài liệu này đặc tả kiến trúc, danh mục metrics/trace attributes, cơ chế Token Breakdown, Grafana Dashboard, hướng dẫn xác minh thực tế và số liệu **Baseline** cho hệ thống Agent Observability của `ai-service`.

---

## 1. Kiến trúc tổng thể & điểm thu thập dùng chung

Hệ thống tận dụng hoàn toàn hạ tầng **OpenTelemetry + Grafana LGTM** (`grafana/otel-lgtm:0.35.0`: OTLP Collector, Prometheus, Tempo, Loki, Grafana) có sẵn trong `infra/compose.yaml`, không bổ sung công cụ monitoring bên thứ ba.

```mermaid
flowchart LR
    subgraph Adapters["Agent LLM Adapters (không lặp logic telemetry)"]
        R["NativeFlexibleModel\n(react_decide / react_repair)"]
        RE["NativeRequirementExtractor\n(extract / amend / clarify)"]
        TE["NativeTaskExtractor\n(extract / amend / clarify)"]
    end

    R & RE & TE --> HOOK["invoke_provider()\n(failures.py — 1 điểm thu thập duy nhất)"]
    HOOK --> OBS["llm_observability.py\n(extract_token_usage + record_llm_call\n+ RunTokenAccumulator)"]
    HOOK --> BD["token_breakdown.py\n(Ước tính 5 phần input)"]
    OBS --> OTEL["observability.py\n(OpenTelemetry SDK: Meter / Tracer / Logger)"]
    OTEL -->|OTLP HTTP :4318| LGTM["grafana/otel-lgtm\n(Prometheus + Tempo + Loki + Grafana)"]
```

### Nguyên tắc kiến trúc (bắt buộc)

1. **Pure Observer:** `llm_observability.py` và `token_breakdown.py` chỉ quan sát, **không bao giờ tham gia quyết định định tuyến, retry, repair hay lập kế hoạch** của Agent.
2. **Fail-safe:** Mọi hàm ghi metric/span/log/breakdown đều được bọc `try/except`; lỗi telemetry không bao giờ làm gián đoạn nghiệp vụ.
3. **Zero PII & Low-cardinality:** Không sử dụng `run_id`, `conversation_id`, `execution_id`, `trace_id`, nội dung prompt, tin nhắn người dùng hay tool payload làm metric labels hoặc span attributes.
4. **Không bịa số 0 khi thiếu usage:** Nếu Provider không trả về hoặc chỉ trả một phần usage, `TokenUsage.status` được ghi nhận là `MISSING` hoặc `PARTIAL` (các trường thiếu giữ `None`), tăng bộ đếm `ai_llm_usage_missing_total`, và **không bao giờ mặc định bằng `0`**.

---

## 2. Cơ chế thu thập trên mọi Provider & chống đếm trùng

| Thành phần | Cơ chế thu thập usage thực tế |
|---|---|
| `GeminiModelProvider` (`gemini.py`) | LangChain `ChatGoogleGenerativeAI` gắn `usage_metadata` / `response_metadata` (gồm `reasoning` / `cached_input`). Structured calls dùng `include_raw=True`. |
| `OpenAIModelProvider` (`openai.py`) | Bật `stream_usage=True` trên `ChatOpenAI` để nhận `usage` trong chunk cuối của stream (`stream_options={"include_usage": true}`). Structured calls dùng `include_raw=True`. |
| `QwenModelProvider` (`qwen.py`) | `QwenChatModel.ainvoke()` chuẩn hóa `result["usage"]` thành `usage_metadata` (bỏ qua nếu thiếu, không gán `0`), gắn `response_metadata["model_name"]` cho model thực tế chạy (kể cả khi auxiliary head định tuyến về base model thay vì LoRA adapter), và hỗ trợ `with_structured_output(schema, include_raw=True)`. |
| `invoke_provider()` (`failures.py`) & `ModelAnswerGenerator` | Điểm ghi nhận dùng chung cho mọi operation: `react_decide`, `react_repair`, `requirement_extract`, `requirement_amend`, `clarification_unit`, `clarification_choice`, `task_extract`, `clarification_task`, `task_amend`, `answer_generate` (gồm cả nhánh lỗi/context overflow ngay bên trong span `model.call`). |
| `execution_trace()` (`observability.py`) | Gắn `RunTokenAccumulator` theo `ContextVar` riêng cho từng async execution; tự động `finalize()` lên root span `run.execute` và xuất các histogram cấp run. |

### Đảm bảo không đếm trùng token

- **Retry (`failures.py`):** Lần thử gặp lỗi `5xx`/mạng không trả về response nên không cộng token (chỉ tăng `ai_llm_calls_total{outcome="FAILED"}`). Usage chỉ được cộng đúng 1 lần trên lần thử thành công.
- **Streaming (`model_stream.py`):** `_dedup_stream_usage()` theo dõi `usage_metadata` trên từng `AIMessageChunk`. Nếu provider gửi snapshot tích lũy lặp lại trên nhiều chunk (ví dụ Gemini), hệ thống giữ snapshot cuối cùng thay vì cộng dồn giữa các chunk.
- **Checkpoint recovery (`durable.py` + `supervisor.py`):** Khi run phục hồi từ checkpoint (`generation > 1`), LangGraph bỏ qua các node đã hoàn tất; chỉ các lời gọi LLM mới thực sự đi qua `invoke_provider()` mới phát sinh metric mới.

---

## 3. Danh mục OpenTelemetry Metrics & Trace Attributes

### 3.1. Prometheus Metrics (xuất qua OTLP `/v1/metrics`)

| Tên OTel | Tên Prometheus | Kiểu | Labels (Low-cardinality) | Ý nghĩa |
|---|---|---|---|---|
| `ai_llm_calls` | `ai_llm_calls_total` | Counter | `provider`, `model`, `operation`, `outcome`, `is_repair` | Tổng số lần gọi LLM theo kết quả và trạng thái repair |
| `ai_llm_call_duration_ms` | `ai_llm_call_duration_ms_*` | Histogram (ms) | `provider`, `model`, `operation`, `outcome` | Phân phối độ trễ từng lần gọi LLM |
| `ai_llm_tokens` | `ai_llm_tokens_total` | Counter | `provider`, `model`, `operation`, `token_type` | Tổng token thực tế do Provider báo cáo (`input`, `output`, `total`, `reasoning`, `cached_input`) |
| `ai_llm_tokens_per_call` | `ai_llm_tokens_per_call_*` | Histogram | `provider`, `model`, `operation`, `token_type` | Phân phối tokens per model call (`input`, `output`, `total`) |
| `ai_llm_repair_tokens` | `ai_llm_repair_tokens_total` | Counter | `provider`, `model`, `token_type` | Token thực tế phát sinh trong vòng Repair Loop |
| `ai_llm_context_utilization_ratio` | `ai_llm_context_utilization_ratio_*` | Histogram | `provider`, `model`, `operation` | Tỷ lệ `input_tokens / context_window` mỗi lần gọi (0.0–1.0+) |
| `ai_llm_context_overflow` | `ai_llm_context_overflow_total` | Counter | `provider`, `model`, `operation`, `stage` | Số lần vượt context window (`stage`: `preflight` hoặc `provider`) |
| `ai_llm_usage_missing` | `ai_llm_usage_missing_total` | Counter | `provider`, `model`, `operation`, `reason` | Số lần gọi thành công nhưng provider thiếu usage (`missing` / `partial`) |
| `ai_llm_estimated_input_tokens` | `ai_llm_estimated_input_tokens_*` | Histogram | `provider`, `model`, `operation`, `section` | Token đầu vào **ước tính** theo từng phần prompt (tách biệt với usage thực tế) |
| `ai_agent_run_tokens` | `ai_agent_run_tokens_*` | Histogram | `provider`, `model`, `token_type` | Tổng token thực tế mỗi Agent run (`input`, `output`, `total`) |
| `ai_agent_run_peak_input_tokens` | `ai_agent_run_peak_input_tokens_*` | Histogram | `provider`, `model` | Đỉnh `input_tokens` lớn nhất của 1 call trong run |
| `ai_agent_run_context_utilization_ratio` | `ai_agent_run_context_utilization_ratio_*` | Histogram | `provider`, `model` | Đỉnh Context Utilization trong run |
| `ai_agent_run_model_calls` | `ai_agent_run_model_calls_*` | Histogram | `provider`, `model` | Tổng số lượt gọi LLM trong 1 run |
| `ai_agent_run_repair_tokens` | `ai_agent_run_repair_tokens_*` | Histogram | `provider`, `model` | Tổng token tiêu thụ bởi Repair Loop trong 1 run |

### 3.2. Trace Span Attributes (Tempo)

- **Span `model.call`:**
  - Định danh: `gen_ai.system`, `gen_ai.request.model`, `gen_ai.operation.name`, `ai.operation`, `ai.is_repair`.
  - Usage thực tế (chỉ ghi khi có): `ai.usage.status`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `ai.usage.total_tokens`, `ai.usage.reasoning_tokens`, `ai.usage.cached_input_tokens`.
  - Context Window: `ai.context.window`, `ai.context.utilization`, `ai.context.overflow`, `ai.context.overflow_stage`.
  - Breakdown ước tính (tách riêng với prefix `estimated`): `ai.tokens.estimator`, `ai.tokens.estimated.exact_template`, `ai.tokens.estimated.total_input`, `ai.tokens.estimated.system_prompt`, `ai.tokens.estimated.tool_schema`, `ai.tokens.estimated.requirement_state`, `ai.tokens.estimated.conversation_history`, `ai.tokens.estimated.tool_observations`, `ai.tokens.estimated.repair_feedback`.
- **Span gốc `run.execute`:**
  - `gen_ai.system`, `gen_ai.request.model`, `ai.run.model_calls`, `ai.run.repair_calls`, `ai.run.calls_missing_usage`, `ai.run.context_overflows`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `ai.run.total_tokens`, `ai.run.peak_input_tokens`, `ai.run.peak_context_utilization`, `ai.run.repair_tokens`.
- **Structured logs (Loki, không PII):** `llm.call_observed`, `run.usage_summary`, `llm.context_overflow`.

---

## 4. Token Breakdown (5 thành phần & Tokenizer)

Module `ai_service/infrastructure/token_breakdown.py` tách ước tính input tokens của `build_react_request` thành 5 thành phần logic (cộng `repair_feedback` khi ở vòng repair):

1. `system_prompt`: `REACT_SYSTEM_PROMPT` và chỉ dẫn pending bổ sung.
2. `tool_schema`: toàn bộ JSON schema của các công cụ được bind trong bước đó.
3. `requirement_state`: `requirements`, `pending`, `saved_build`, `build_result`, `memories`.
4. `conversation_history`: `history`, `task_message` và `HumanMessage` hiện tại.
5. `tool_observations`: các cặp `AIMessage(tool_calls)` + `ToolMessage` và control records trong phiên.

**Chiến lược Tokenizer (offline-safe, không tải model ở runtime):**
- **Qwen (`qwen*`):** ưu tiên `AutoTokenizer.from_pretrained(..., local_files_only=True)` + `apply_chat_template(..., tools=..., enable_thinking=False)` (`estimator="hf_qwen_template"`, `exact_template=True`); nếu container chưa có cache local thì fallback sang `tiktoken` `cl100k_base` (`estimator="tiktoken_cl100k_fallback"`).
- **OpenAI:** `tiktoken.encoding_for_model(model_name)` → fallback `o200k_base` (`estimator="tiktoken_model"` / `"tiktoken_o200k"`).
- **Gemini:** `tiktoken` `o200k_base` ước tính offline (`estimator="tiktoken_o200k_approx"`), không phát sinh thêm network RPC trên hot path.

---

## 5. Grafana Dashboard

Dashboard được provision tự động tại:
`infra/config/grafana/dashboards/pcshop-ai-agent-observability.json` (UID: `pcshop-ai-agent-observability`, tiêu đề **PC Shopping - AI Agent Observability (Tokens & Context)**).

- **Biến lọc:** `provider`, `model`, `operation` (tự động đọc qua `label_values(ai_llm_calls_total, ...)`).
- **Nhóm panel:**
  1. KPI tổng quan: Total Reported Tokens, Repair Loop Token Share (ngưỡng vàng 15%, đỏ 30%), Context Overflow Events, Calls Missing Provider Usage.
  2. Token Rate theo Provider/Model/Type & Token Consumption theo Operation.
  3. Phân phối Tokens per Model Call (p50/p95) & Tokens per Agent Run (p50/p95).
  4. Peak Input Tokens per Run & Context Window Utilization Ratio (p95, ngưỡng vàng 70%, đỏ 85%).
  5. LLM Call Latency (p50/p95 ms), Model Calls per Run & Repair Loop Tokens Rate.
  6. Estimated Input Token Breakdown theo 5 phần (tách bạch với usage thực tế) & bảng sự kiện Overflow/Missing Usage.
  7. Bảng log `run.usage_summary` (Loki) & bảng traces `ai.operation != ""` (Tempo) để drill-down xuống từng span.

---

## 6. Hướng dẫn xác minh dữ liệu thực tế

### Bước 1: Kiểm thử tự động (offline, bao gồm OTLP HTTP export)

```bash
cd ai-service
UV_CACHE_DIR=/tmp/pc-shopping-uv-cache uv run pytest -q tests/test_llm_observability.py tests/test_observability.py
UV_CACHE_DIR=/tmp/pc-shopping-uv-cache uv run ruff check src tests
UV_CACHE_DIR=/tmp/pc-shopping-uv-cache uv run mypy src

cd ..
python3 -m unittest discover -s infra/tests -v
```

### Bước 2: Xác minh end-to-end với `otel-lgtm` đang chạy

1. Khởi động hạ tầng monitoring (đảm bảo `AI_OTLP_ENDPOINT=http://lgtm:4318` trong container hoặc `http://127.0.0.1:4318` khi chạy `ai-service` local):
   ```bash
   cd infra && ./compose.sh up -d lgtm
   ```
2. Gửi 1–2 lượt chat thật (ví dụ tìm sản phẩm và build PC) tới `ai-service`, sau đó mở Grafana tại `http://127.0.0.1:3300`:
   - Mở dashboard **PC Shopping - AI Agent Observability (Tokens & Context)**.
   - Kiểm tra các truy vấn PromQL trong **Explore → Prometheus**:
     ```promql
     sum by (provider, model, operation, token_type) (ai_llm_tokens_total)
     histogram_quantile(0.95, sum by (le, provider, model) (rate(ai_agent_run_peak_input_tokens_bucket[15m])))
     sum by (provider, model, operation, reason) (ai_llm_usage_missing_total)
     ```
   - Kiểm tra **Explore → Tempo** với TraceQL `{ resource.service.name = "ai-service" && span.ai.operation != "" }` → mở span `model.call` và `run.execute` xác nhận các attribute `gen_ai.usage.*`, `ai.context.utilization`, `ai.tokens.estimated.*`, đồng thời kiểm tra không có dữ liệu prompt/tin nhắn người dùng.
   - Kiểm tra **Explore → Loki** với `{service_name="ai-service"} | event="run.usage_summary"`.

---

## 7. Baseline ghi nhận (phục vụ đánh giá các cải tiến Agent tiếp theo)

### 7.1. Baseline từ các đợt chạy Benchmark thật hiện có

Số liệu tổng hợp trực tiếp từ `scenario-results.jsonl` của 4 lần chạy thực tế trong `ai-service/benchmark/results/` (100% có usage thực tế từ provider, `missing_usage_calls = 0`):

| Mô hình / Đợt chạy | Số kịch bản | Avg Calls / Run | Avg Input / Run | Avg Output / Run | Avg Total / Run | p50 / p95 Total / Run | Avg Input / Call | Peak Input (p50 / p95 / Max) | Peak Context Util (p95 / Max) | Call Latency (p50 / p95 ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Qwen3-8B Base** (`04/12`, vLLM 32K) | 60 | 4,32 | 16.155 | 2.731 | 18.886 | 15.490 / 37.421 | 3.742 | 3.982 / 6.012 / 7.626 | 18,35% / 23,27% | 27.275 / 60.182 |
| **Qwen3-8B LoRA v2** (`07/12`, vLLM 32K) | 60 | 3,75 | 14.996 | 586 | 15.581 | 8.864 / 39.890 | 3.999 | 4.059 / 6.856 / 7.934 | 20,92% / 24,21% | 11.750 / 46.446 |
| **Qwen3-8B Ollama 16K** (`10/12`, S5) | 8 | 3,25 | 10.001 | 2.562 | 12.563 | 13.676 / 19.237 | 3.077 | 2.734 / 5.026 / 5.026 | 30,68% / 30,68% | 61.698 / 90.809 |
| **Gemini 3.5 Flash-Lite** (`10/12`, 1M ctx) | 60 | 5,02 | 32.717 | 835 | 33.552 | 18.369 / 100.373 | 6.522 | 5.696 / 16.809 / 32.441 | 1,60% / 3,09% | 2.087 / 17.451 |

### 7.2. Baseline Token Breakdown đầu vào (`build_react_request`)

Đo trực tiếp qua `estimate_react_breakdown()` trên prompt ReAct sản phẩm hiện tại (phân tách rõ là số ước tính bằng tokenizer):

| Tình huống | Estimator | Tổng ước tính | `system_prompt` | `tool_schema` | `requirement_state` | `conversation_history` | `tool_observations` | `repair_feedback` |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Turn 1 lạnh (đủ 10 tools, Gemini) | `tiktoken_o200k_approx` | **3.575** | 436 (12,2%) | **3.086 (86,3%)** | 42 (1,2%) | 11 (0,3%) | 0 | 0 |
| Turn 1 lạnh (đủ 10 tools, Qwen) | `tiktoken_cl100k_fallback` | **3.567** | 439 (12,3%) | **3.074 (86,2%)** | 40 (1,1%) | 14 (0,4%) | 0 | 0 |
| Multi-turn + Repair (`FINAL_ANSWER` lock, Gemini) | `tiktoken_o200k_approx` | **2.753** | 436 (15,8%) | **2.118 (76,9%)** | 42 (1,5%) | 122 (4,4%) | 0 | 35 (1,3%) |

### Nhận xét rút ra từ Baseline (định hướng tối ưu tiếp theo)

1. **`tool_schema` là chi phí cố định lớn nhất (~86% input token ở Turn 1):** ~3.080 token schema được gửi lại trong *mỗi* vòng gọi ReAct. Trên model cục bộ 16K–32K, tối ưu mô tả/thu gọn schema hoặc lọc tool theo pha (đã bắt đầu áp dụng ở bước `FINAL_ANSWER` giúp giảm từ `3.086 → 2.118` token) mang lại đòn bẩy tiết kiệm lớn nhất.
2. **Hội thoại dài & tool observation đẩy đỉnh input lên 16K–32K:** Trên Gemini 60 ca, `p95 peak input = 16.809` token và `max = 32.441` token (`CORE-S8-10` khi lặp nhiều vòng tra cứu) — vượt ngưỡng an toàn cho model cục bộ `16K` và chạm trần `32K` của Qwen nếu không nén `tool_observations` và chặn vòng lặp repair sớm.
3. **LoRA v2 giảm mạnh output token (4,66×):** Qwen3-8B LoRA v2 giảm `avg_output/run` từ `2.731 → 586` token và giảm `call latency p50` từ `27,3s → 11,8s` nhờ bỏ suy luận lan man.

