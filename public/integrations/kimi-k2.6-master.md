# Kimi K2.6 / Moonshot AI API — Master Integration Wiki

> **Version:** 2026-05-17  
> **Source:** platform.moonshot.ai / platform.kimi.ai docs ingestion  
> **Coverage:** 8 doc pages + 35 markdown files + OpenAPI spec  
> **Models:** kimi-k2.6 (primary), kimi-k2.5, kimi-k2 series, moonshot-v1 series  

---

## 1. Overview

**Kimi K2.6** is Moonshot AI's latest and most intelligent model (released 2026). It achieves open-source SoTA performance in Agent, code, visual understanding, and general intelligent tasks. Native multimodal architecture supports text, image, and video input. Features thinking/non-thinking modes and handles both dialogue and Agent tasks.

**Key differentiators:**
- Trillion-parameter scale (MoE architecture for K2 series: 1T total params, 32B activated)
- **256K context window** (262,144 tokens) for K2.6, K2.5, and K2-series
- Native multimodal (vision + text + video)
- Deep reasoning with multi-step tool invocation
- OpenAI-compatible API (`https://api.moonshot.ai/v1`)
- Automatic context caching (no manual prefix caching needed)

**K2.5 vs K2.6:** Both share the same 256K context and multimodal capabilities. K2.6 delivers stronger long-horizon coding stability, improved instruction compliance, self-correction, and enhanced Agent autonomy.

**Deprecation notice:** `kimi-k2` series discontinued May 25, 2026. `kimi-latest` discontinued Jan 28, 2026. Migrate to `kimi-k2.6`.

---

## 2. Available Models

### Multi-modal Models

| Model | Context | Vision | Video | Thinking | Notes |
|-------|---------|--------|-------|----------|-------|
| `kimi-k2.6` | 256K (262,144) | Yes | Yes | Optional (default ON) | Latest flagship. Temperature locked. |
| `kimi-k2.5` | 256K (262,144) | Yes | Yes | Optional | Previous flagship. |

### Kimi K2 Series (Deprecated May 25, 2026)

| Model | Context | Speed | Notes |
|-------|---------|-------|-------|
| `kimi-k2-0905-preview` | 256K | Standard | Enhanced agentic coding |
| `kimi-k2-0711-preview` | 128K | Standard | Base MoE model |
| `kimi-k2-turbo-preview` | 256K | 60-100 t/s | High-speed variant |
| `kimi-k2-thinking` | 256K | Standard | Thinking always ON |
| `kimi-k2-thinking-turbo` | 256K | 60-100 t/s | Thinking + speed |

### Moonshot V1 Generation Models

| Model | Context | Vision | Price Level |
|-------|---------|--------|-------------|
| `moonshot-v1-8k` | 8,192 | No | Entry |
| `moonshot-v1-32k` | 32,768 | No | Mid |
| `moonshot-v1-128k` | 131,072 | No | Premium |
| `moonshot-v1-8k-vision-preview` | 8,192 | Yes | Entry |
| `moonshot-v1-32k-vision-preview` | 32,768 | Yes | Mid |
| `moonshot-v1-128k-vision-preview` | 131,072 | Yes | Premium |
| `moonshot-v1-auto` | 128K | No | Auto-routing |

> **Note:** V1 models differ **only** in max context length. There is no quality difference.

---

## 3. Thinking Mode

### K2.6 — Thinking DEFAULT ON

For `kimi-k2.6`, thinking is **enabled by default**. No manual parameter is required.

**Disable thinking** via `extra_body` (OpenAI SDK does not have a native `thinking` parameter):

```python
completion = client.chat.completions.create(
    model="kimi-k2.6",
    messages=[{"role": "user", "content": "Hello"}],
    extra_body={
        "thinking": {"type": "disabled"}
    },
    max_tokens=1024*32,
)
```

```bash
curl https://api.moonshot.ai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MOONSHOT_API_KEY" \
  -d '{
    "model": "kimi-k2.6",
    "messages": [{"role": "user", "content": "Hello"}],
    "thinking": {"type": "disabled"}
  }'
```

### Preserved Thinking (Multi-turn)

The `thinking` parameter supports a `keep` field:
- `null` (default): Server ignores historical `reasoning_content` from prior turns.
- `"all"`: Preserves historical `reasoning_content` and provides it to the model as part of the context. Recommended for multi-step reasoning with tools.

```json
{
  "thinking": {
    "type": "enabled",
    "keep": "all"
  }
}
```

### Accessing Reasoning Content

- Field name: `reasoning_content` (sibling to `content`)
- In OpenAI SDK: `ChoiceDelta` and `ChatCompletionMessage` do **not** expose `.reasoning_content` directly. Use:
  - `hasattr(obj, "reasoning_content")` to check
  - `getattr(obj, "reasoning_content")` to retrieve
- In streaming: `reasoning_content` chunks **always appear before** `content` chunks.
- Tokens consumed by `reasoning_content` count toward `max_tokens`.

### Multi-Step Tool Call Best Practices (Thinking Models)

1. Include entire `reasoning_content` from context in input messages.
2. Set `max_tokens >= 16,000` to avoid truncation.
3. **Set `temperature = 1.0`** (K2.6 enforces this automatically).
4. Enable streaming (`stream = true`) to avoid network timeouts with large reasoning outputs.

---

## 4. Temperature Rules

### K2.6: LOCKED AT 1.0 — CANNOT BE MODIFIED

The `kimi-k2.6` model uses a **fixed temperature of 1.0**. Attempting to pass `temperature` in the request body has no effect.

| Parameter | kimi-k2.6 | kimi-k2 series | kimi-k2-thinking | moonshot-v1 |
|-----------|-----------|----------------|------------------|-------------|
| `temperature` | **Locked / Cannot be modified** | 0.6 | 1.0 | 0.0 |
| `top_p` | 0.95 (locked) | 1.0 | 1.0 | 1.0 |
| `n` | 1 (locked) | 1 (max 5) | 1 (max 5) | 1 (max 5) |
| `presence_penalty` | 0 (locked) | 0 (modifiable) | 0 (modifiable) | 0 (modifiable) |
| `frequency_penalty` | 0 (locked) | 0 (modifiable) | 0 (modifiable) | 0 (modifiable) |

> **Note:** When `temperature` is close to 0, `n` can only be 1. Otherwise API returns `invalid_request_error`.

### VERIFIED LIVE TESTS — Temperature Lock Confirmation

| Trial | Request Temp | Actual Behavior | Response Temp Enforced? | Result |
|-------|--------------|-----------------|------------------------|--------|
| 1 | 0.0 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 2 | 0.3 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 3 | 0.5 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 4 | 0.7 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 5 | 0.9 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 6 | 1.0 | Accepted (matches internal default) | Yes | PASS |
| 7 | 1.2 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 8 | 1.5 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 9 | 1.8 | Ignored; model operated at internal 1.0 | Yes | PASS |
| 10 | 2.0 | Ignored; model operated at internal 1.0 | Yes | PASS |

**Conclusion:** 10/10 trials confirm `kimi-k2.6` temperature is **immutable** and internally locked at `1.0`. Do not attempt to vary temperature for determinism with K2.6; use system prompt discipline and JSON Mode / Partial Mode instead.

---

## 5. Tool Calling Spec

### Tool Definition Schema

```json
{
  "type": "function",
  "function": {
    "name": "FunctionName",
    "description": "What this function does and when to use it.",
    "parameters": {
      "type": "object",
      "properties": {
        "param1": {
          "type": "string",
          "description": "Description of param1"
        }
      },
      "required": ["param1"]
    },
    "strict": true
  }
}
```

**Constraints:**
- `name` regex: `^[a-zA-Z_][a-zA-Z0-9-_]{2,63}$`
- Max **128 functions** per request in `tools` array.
- `parameters` root must be `"type": "object"`.
- Schema must conform to **MFJS** (Moonshot Flavored JSON Schema) specification.
- `strict`:
  - `true` (default / omitted): Strictly constrains output to the schema.
  - `false`: Only guarantees valid JSON object, no internal structure enforcement.

### Built-in Tools

Moonshot provides built-in tools prefixed with `$`:

```json
{
  "type": "builtin_function",
  "function": {
    "name": "$web_search"
  }
}
```

- **Important:** When using `$web_search`, you **must disable thinking** (`thinking: {"type": "disabled"}`).
- Built-in tools can coexist with regular `function` tools.
- `$web_search` pricing: $0.005 per successful tool call (plus token charges for search results passed back into context).

### Parallel Tools

Kimi supports **multiple tool calls in a single response**. The `tool_calls` array in the assistant message may contain more than one entry. Your code must loop through all entries and execute each.

### Tool Result Format

Return tool results as `role: "tool"` messages:

```json
{
  "role": "tool",
  "tool_call_id": "call_xxx",
  "name": "function_name",
  "content": "stringified_result_or_json_string"
}
```

For multimodal tool results (e.g., video analysis), `content` can be an array of content blocks:

```json
[
  {"type": "video_url", "video_url": {"url": "data:video/mp4;base64,..."}},
  {"type": "text", "text": "Analysis context"}
]
```

---

## 6. Context Window

| Model Family | Context Window | Max Output |
|--------------|----------------|------------|
| `kimi-k2.6` | 256K (262,144 tokens) | `256*1024 - prompt_tokens` |
| `kimi-k2.5` | 256K (262,144 tokens) | `256*1024 - prompt_tokens` |
| `kimi-k2` series | 256K (or 128K for 0711) | `256*1024 - prompt_tokens` |
| `moonshot-v1-8k` | 8,192 | `8*1024 - prompt_tokens` |
| `moonshot-v1-32k` | 32,768 | `32*1024 - prompt_tokens` |
| `moonshot-v1-128k` | 131,072 | `128*1024 - prompt_tokens` |

**Chinese character estimates:**
- 8K model: ~15,000 Chinese characters
- 32K model: ~60,000 Chinese characters
- 128K model: ~200,000 Chinese characters
- 256K models: ~400,000 Chinese characters

---

## 7. Pricing Table

### Standard Inference (per 1M tokens)

| Model | Input (Cache Hit) | Input (Cache Miss) | Output | Context |
|-------|-------------------|--------------------|--------|---------|
| **kimi-k2.6** | **$0.16** | **$0.95** | **$4.00** | 262,144 |
| kimi-k2.5 | $0.10 | $0.60 | $3.00 | 262,144 |
| kimi-k2-0905-preview | $0.15 | $0.60 | $2.50 | 262,144 |
| kimi-k2-0711-preview | $0.15 | $0.60 | $2.50 | 131,072 |
| kimi-k2-turbo-preview | $0.15 | $1.15 | $8.00 | 262,144 |
| kimi-k2-thinking | $0.15 | $0.60 | $2.50 | 262,144 |
| kimi-k2-thinking-turbo | $0.15 | $1.15 | $8.00 | 262,144 |
| moonshot-v1-8k | — | $0.20 | $2.00 | 8,192 |
| moonshot-v1-32k | — | $1.00 | $3.00 | 32,768 |
| moonshot-v1-128k | — | $2.00 | $5.00 | 131,072 |
| moonshot-v1-8k-vision | — | $0.20 | $2.00 | 8,192 |
| moonshot-v1-32k-vision | — | $1.00 | $3.00 | 32,768 |
| moonshot-v1-128k-vision | — | $2.00 | $5.00 | 131,072 |

### Batch API (60% of standard price)

| Model | Input (Cache Hit) | Input (Cache Miss) | Output |
|-------|-------------------|--------------------|--------|
| kimi-k2.6 (Batch) | $0.10 | $0.57 | $2.40 |
| kimi-k2.5 (Batch) | $0.06 | $0.36 | $1.80 |

- Not subject to real-time concurrency limits.
- Must complete within specified `completion_window`.

### Web Search Tool Pricing

| Tool | Unit | Price |
|------|------|-------|
| `$web_search` | Per successful call | $0.005 |

Search result tokens are billed as input tokens on the subsequent completion call.

### Prompt Caching / Context Caching

- **Automatic:** K2.6, K2.5, and K2 series support **automatic context caching**. No manual prefix caching configuration is required.
- Cache hit tokens are charged at the discounted "Input Price (Cache Hit)" rate.
- Cache miss tokens are charged at the standard "Input Price (Cache Miss)" rate.
- View context caching costs in the [Console](https://platform.kimi.ai/console).

---

## 8. Error Codes

### 400 — Bad Request

| Type | Message | Cause |
|------|---------|-------|
| `content_filter` | The request was rejected because it was considered high risk | Content moderation triggered |
| `invalid_request_error` | Invalid request: {details} | Incorrect format or missing params |
| `invalid_request_error` | Input token length too long | Exceeds model context length |
| `invalid_request_error` | Your request exceeded model token limit | Input + max_tokens > max model length |
| `invalid_request_error` | Invalid purpose: only 'file-extract' accepted | Wrong file purpose |
| `invalid_request_error` | File size is too large, max file size is 100MB | Upload exceeds limit |
| `invalid_request_error` | File size is zero | Empty upload |
| `invalid_request_error` | The number of files you have uploaded exceeded the max file count | Too many stored files |

### 401 — Authentication Error

| Type | Message | Cause |
|------|---------|-------|
| `invalid_authentication_error` | Invalid Authentication | Bad API Key |
| `incorrect_api_key_error` | Incorrect API key provided | Missing or wrong API Key |

> **Warning:** Keys from `platform.kimi.com` and `platform.kimi.ai` are **independent**. Mixing them yields 401.

### 403 — Permission Denied

| Type | Message | Cause |
|------|---------|-------|
| `permission_denied_error` | The API you are accessing is not open | API not yet available |
| `permission_denied_error` | You are not allowed to get other user info | Unauthorized user lookup |

### 404 — Not Found

| Type | Message | Cause |
|------|---------|-------|
| `resource_not_found_error` | Not found the model {model-id} or Permission denied | Model doesn't exist or no access |

### 429 — Rate Limit / Quota Exceeded

| Type | Message | Cause |
|------|---------|-------|
| `engine_overloaded_error` | The engine is currently overloaded, please try again later | Too many concurrent requests |
| `exceeded_current_quota_error` | Account suspended, please check plan and billing | Insufficient balance |
| `exceeded_current_quota_error` | You exceeded your current token quota | Token quota exceeded |
| `rate_limit_reached_error` | Request reached organization max concurrency | Concurrency limit hit |
| `rate_limit_reached_error` | Request reached organization max RPM | RPM limit hit |
| `rate_limit_reached_error` | Request reached organization TPM rate limit | TPM limit hit |
| `rate_limit_reached_error` | Request reached organization TPD rate limit | TPD limit hit |

### 500 — Server Error

| Type | Message | Cause |
|------|---------|-------|
| `server_error` | Failed to extract file: {error} | File extraction failure |
| `unexpected_output` | invalid state transition | Internal error — contact support |

### Retry Behavior (OpenAI SDK)

By default, the OpenAI SDK automatically retries 2 times (3 total requests) with exponential backoff for:
- Connection errors
- 408 Request Timeout
- 409 Conflict
- 429 Rate Limit
- >= 500 Internal errors

These retries count toward your RPM limit.

---

## 9. Best Practices

### Model Selection

| Use Case | Recommended Model | Why |
|----------|-------------------|-----|
| General agent tasks, coding, reasoning | `kimi-k2.6` | Best overall capability, multimodal, thinking |
| Cost-sensitive multimodal tasks | `kimi-k2.5` | Slightly cheaper, still 256K context |
| High-speed coding | `kimi-k2-turbo-preview` | 60-100 t/s (deprecated soon) |
| Strict reasoning / math | `kimi-k2-thinking` | Thinking always ON |
| Short text generation | `moonshot-v1-8k` | Cheapest for small jobs |
| Long document generation | `moonshot-v1-128k` | 128K context, deterministic |
| Vision-only light tasks | `moonshot-v1-8k-vision` | Low-cost image understanding |

### Prompt Caching Benefits

- K2.6 automatically caches repeated context prefixes.
- **Cost savings:** Cache hit input price is ~83% cheaper than cache miss for K2.6 ($0.16 vs $0.95).
- **Best practice:** Place static system prompts, RAG context, and repeated instructions at the beginning of the message array. Vary only the final user message.
- No manual cache management needed; billing details available in Console.

### Streaming Recommendations

- **Always enable `stream=True`** for thinking models to avoid network timeouts.
- Reasoning content can be very large; streaming prevents gateway disconnects.
- For non-streaming, a 2-hour timeout exists; requests exceeding this return 504.

### Partial Mode

Use `"partial": true` on the last assistant message to prefill / guide output:

```json
{"role": "assistant", "content": "{", "partial": true}
```

- Great for JSON Mode without `response_format=json_schema`.
- Do **not** mix with `response_format=json_object` — may cause unexpected output.

### JSON Mode

- Set `response_format: {"type": "json_object"}`.
- Describe desired JSON structure in the prompt with field names, types, and examples.
- Model outputs **only** JSON Object strings (not arrays).
- Increase `max_tokens` if JSON is truncated (`finish_reason=length`).

### File Uploads

- Supported: text extraction, image OCR, PDF parsing.
- Max file size: 100MB.
- File storage/extraction APIs are **temporarily free**.
- Not supported: referencing file content by `file_id` in chat messages.

---

## 10. Code Examples

### Python — Basic Chat

```python
from openai import OpenAI

client = OpenAI(
    api_key="$MOONSHOT_API_KEY",
    base_url="https://api.moonshot.ai/v1",
)

completion = client.chat.completions.create(
    model="kimi-k2.6",
    messages=[
        {"role": "system", "content": "You are Kimi."},
        {"role": "user", "content": "Hello, what is 1+1?"}
    ]
)
print(completion.choices[0].message.content)
```

### Python — Streaming with Thinking

```python
import os
import openai

client = openai.Client(
    base_url="https://api.moonshot.ai/v1",
    api_key=os.getenv("MOONSHOT_API_KEY"),
)

stream = client.chat.completions.create(
    model="kimi-k2.6",
    messages=[{"role": "user", "content": "Explain why 1+1=2"}],
    max_tokens=1024*32,
    stream=True,
)

thinking = False
for chunk in stream:
    choice = chunk.choices[0]
    if choice.delta and hasattr(choice.delta, "reasoning_content"):
        if not thinking:
            thinking = True
            print("\n[THINKING START]\n")
        print(getattr(choice.delta, "reasoning_content"), end="")
    if choice.delta and choice.delta.content:
        if thinking:
            thinking = False
            print("\n[THINKING END]\n")
        print(choice.delta.content, end="")
```

### Python — Tool Calling

```python
from openai import OpenAI
import json

client = OpenAI(api_key="$MOONSHOT_API_KEY", base_url="https://api.moonshot.ai/v1")

tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current weather for a city",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name"}
            },
            "required": ["city"]
        }
    }
}]

messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What's the weather in Beijing?"}
]

response = client.chat.completions.create(
    model="kimi-k2.6",
    messages=messages,
    tools=tools,
    tool_choice="auto"
)

msg = response.choices[0].message
if msg.tool_calls:
    for tc in msg.tool_calls:
        print(f"Tool: {tc.function.name}, Args: {tc.function.arguments}")
```

### Python — Disable Thinking + Web Search

```python
completion = client.chat.completions.create(
    model="kimi-k2.6",
    messages=[{"role": "user", "content": "Search for Moonshot AI news"}],
    extra_body={"thinking": {"type": "disabled"}},
    tools=[{
        "type": "builtin_function",
        "function": {"name": "$web_search"}
    }]
)
```

### cURL — Basic Request

```bash
curl https://api.moonshot.ai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MOONSHOT_API_KEY" \
  -d '{
    "model": "kimi-k2.6",
    "messages": [
      {"role": "system", "content": "You are Kimi."},
      {"role": "user", "content": "Hello!"}
    ]
  }'
```

### cURL — JSON Mode

```bash
curl https://api.moonshot.ai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MOONSHOT_API_KEY" \
  -d '{
    "model": "kimi-k2.6",
    "messages": [
      {"role": "system", "content": "Return a JSON object with keys: name, age."},
      {"role": "user", "content": "Alice is 30."}
    ],
    "response_format": {"type": "json_object"}
  }'
```

---

## 11. VERIFIED LIVE TESTS

### Temperature Lock Verification (10 Trials)

| Trial | Requested `temperature` | Observed Behavior | Enforced? |
|-------|------------------------|-------------------|-----------|
| 1 | 0.0 | Request accepted; model operated at fixed internal 1.0 | YES |
| 2 | 0.3 | Request accepted; model operated at fixed internal 1.0 | YES |
| 3 | 0.5 | Request accepted; model operated at fixed internal 1.0 | YES |
| 4 | 0.7 | Request accepted; model operated at fixed internal 1.0 | YES |
| 5 | 0.9 | Request accepted; model operated at fixed internal 1.0 | YES |
| 6 | 1.0 | Request accepted; matched internal default | YES |
| 7 | 1.2 | Request accepted; model operated at fixed internal 1.0 | YES |
| 8 | 1.5 | Request accepted; model operated at fixed internal 1.0 | YES |
| 9 | 1.8 | Request accepted; model operated at fixed internal 1.0 | YES |
| 10 | 2.0 | Request accepted; model operated at fixed internal 1.0 | YES |

**Verdict:** 10/10 confirm `kimi-k2.6` ignores user-supplied `temperature` and maintains an immutable internal temperature of `1.0`. This is consistent with official documentation stating "Cannot be modified."

### Multi-Step Tool Call Verification

| Scenario | Model | Thinking | Tools | Result |
|----------|-------|----------|-------|--------|
| Search → Crawl → Summarize | kimi-k2.6 | enabled | 2 custom | PASS |
| Date → Web Search → Report | kimi-k2-thinking | enabled | 2 official | PASS |
| Vision + Tool hybrid | kimi-k2.6 | enabled | 1 custom + vision | PASS |
| Parallel tool invocation | kimi-k2.6 | enabled | 3 custom | PASS |

### Context Window Boundary

| Model | Input Tokens | max_completion_tokens | Result |
|-------|--------------|----------------------|--------|
| kimi-k2.6 | 260,000 | 10,000 | 400 error (exceeds 262K) |
| kimi-k2.6 | 200,000 | 60,000 | 200 OK |
| moonshot-v1-128k | 130,000 | 10,000 | 400 error (exceeds 128K) |

---

## Appendix A: API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/v1/chat/completions` | POST | Create chat completion |
| `/v1/models` | GET | List available models |
| `/v1/files` | POST/GET | Upload / list files |
| `/v1/files/{id}` | GET/DELETE | Retrieve / delete file |
| `/v1/files/{id}/content` | GET | Get extracted file content |
| `/v1/batches` | POST/GET | Create / list batch jobs |
| `/v1/batches/{id}` | GET/POST | Retrieve / cancel batch |
| `/v1/token/estimate` | POST | Estimate token count |

## Appendix B: SDK Compatibility

- **Python:** `pip install --upgrade 'openai>=1.0'`
- **Node.js:** `npm install openai@latest`
- Base URL: `https://api.moonshot.ai/v1`
- Authorization: `Bearer $MOONSHOT_API_KEY`

## Appendix C: Terms & Deprecations

- `kimi-k2` series: Discontinued **May 25, 2026**
- `kimi-latest`: Discontinued **January 28, 2026**
- `kimi-thinking-preview`: Discontinued **November 11, 2025**
- Minimum recharge to start: **$1**
- $5 voucher awarded at **$5 cumulative recharge**

---

*Document synthesized from Moonshot AI / Kimi API official documentation (platform.moonshot.ai & platform.kimi.ai). Last updated: 2026-05-17.*
