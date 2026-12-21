# Using the local Cloudroom model from other projects

Strata serves the Qwen4-35B-A3B **Cloudroom 2-bit** model on this PC as an OpenAI- and Anthropic-compatible API.
Any agent or app that can talk to OpenAI or Claude can use it by changing the base URL.

| | |
|---|---|
| OpenAI-style base URL | `http://127.0.0.1:8080/v1` |
| Anthropic-style base URL | `http://127.0.0.1:8080` (no `/v1`) |
| Model id | `qwen4-35b-a3b-gsq-rco-iq2_s` (the server accepts any name) |
| API key | none needed locally; send any non-empty string if a client insists |
| Context | 256K tokens (262,144), the most the model was trained on |
| Supports | chat, streaming, tool/function calls, images (via `mmproj`) |
| Speed (RTX 3070 Laptop, 8 GB) | ~50–67 tok/s writing; reading the prompt ~70–120 tok/s for short prompts, ~1,100–1,900 tok/s for long ones |

---

## 1. Start / stop the server

The settings are saved as the `cloudroom` preset. A start takes about 35 seconds (measured 2026-12-16): Strata skips setup and tuning and loads the model straight away.

```powershell
strata launch --preset cloudroom --no-tui     # start (returns once it is serving)
strata launch --status                        # is it running?
strata launch --stop --preset cloudroom       # stop
strata logs --follow                          # engine log
```

If the preset is ever lost, this command recreates it:

```powershell
strata launch --family qwen4-35b-a3b --model gsq-rco-iq2_s --mtp off --context 256k --access local --port 8080 --tune skip --save-preset cloudroom --no-tui
```

**Leave out `--model-path` once the model is installed.** Strata remembers where your files are. With `--model-path`, the files Strata prepared sit outside the folder you gave, so Strata redoes setup on every start: a 35 GB file check, and possibly rewriting the 12.6 GB prepared file.
`--model-path "C:\Users\User\strata-models\qwen4-cloudroom"` is only needed for the very first install, or to reinstall.

**Tuning is off (`--tune skip`) on purpose.** A full tuning run (2026-12-15, RTX 3070 Laptop) found the standard settings fastest. A preset with tuning on measures again at every start until it has a stored result, which takes about 40 minutes.

Only one model fits on the 8 GB card at a time. Stop any other Strata or LM Studio model first.

### Changing the context size

Strata treats a new context size as a new install. **Without `--model-path`, that install ignores your files and starts
downloading the official GSQ-RCO file** (13.4 GB). This happened on 2026-12-21. So change it in two steps:

```powershell
# 1. install at the new size from your own files (this rewrites the 12.6 GB prepared file once; nothing is downloaded)
strata launch --family qwen4-35b-a3b --model gsq-rco-iq2_s --model-path "C:\Users\User\strata-models\qwen4-cloudroom" --mtp off --context 256k --access local --port 8080 --tune skip --no-tui
# 2. save the preset WITHOUT --model-path, so later starts skip setup
strata launch --family qwen4-35b-a3b --model gsq-rco-iq2_s --mtp off --context 256k --access local --port 8080 --tune skip --save-preset cloudroom --restart --no-tui
```

Then run `strata connect opencode --write --yes` so OpenCode's limits follow.

If a stopped download leaves a `Qwen4-35B-A3B-GSQ-RCO-IQ2_S-00001-of-00002.gguf.part` file in `C:\Users\User\.lmstudio\models\qwen4-35b-a3b\`, it can be deleted.

**Which size:** 256K is the most the model was trained on. Strata also offers 512K and 1M, but it adds experimental
scaling for them and warns that answers may get less reliable. Measured on 2026-12-21 (RTX 3070 Laptop, 256K setting),
finding one fact hidden in a long document:

| Prompt | Reading speed | Time | Found it? |
|---|---|---|---|
| 25K tokens | ~1,900 tok/s | 13 s | yes |
| 203K tokens | ~1,100 tok/s | 3 min | yes |

### Health check before your agent starts

```powershell
Invoke-RestMethod http://127.0.0.1:8080/v1/models
```

or in Python:

```python
import httpx
def strata_up() -> bool:
    try:
        return httpx.get("http://127.0.0.1:8080/v1/models", timeout=2).status_code == 200
    except httpx.HTTPError:
        return False
```

---

## 2. Connect from code

### Python: OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local")

resp = client.chat.completions.create(
    model="qwen4-35b-a3b-gsq-rco-iq2_s",
    messages=[{"role": "user", "content": "Write a haiku about GPUs."}],
    max_tokens=500,
    extra_body={"reasoning_effort": "off"},   # "off" | "low" | "high" | "xhigh"; default is "high" (thinks first)
)
print(resp.choices[0].message.content)
```

### Python: tool calling (for agents)

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the weather for a city",
        "parameters": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]},
    },
}]

resp = client.chat.completions.create(
    model="qwen4-35b-a3b-gsq-rco-iq2_s",
    messages=[{"role": "user", "content": "What's the weather in Sydney?"}],
    tools=tools,
)
call = resp.choices[0].message.tool_calls[0]
print(call.function.name, call.function.arguments)   # get_weather {"city":"Sydney"}
```

Then append the assistant message plus a `{"role": "tool", "tool_call_id": call.id, "content": "..."}` message and call again, as with OpenAI.

### Python: Anthropic SDK

```python
import anthropic

client = anthropic.Anthropic(base_url="http://127.0.0.1:8080", api_key="local")
msg = client.messages.create(
    model="qwen4-35b-a3b-gsq-rco-iq2_s",
    max_tokens=1000,
    messages=[{"role": "user", "content": "Hello"}],
)
print([b.text for b in msg.content if b.type == "text"])
```

The reply may start with a `thinking` block before the `text` block. Give `max_tokens` enough room for both.

### Streaming

```python
for chunk in client.chat.completions.create(model="x", messages=[...], stream=True):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

### JavaScript / TypeScript

```ts
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "http://127.0.0.1:8080/v1", apiKey: "local" });
const r = await client.chat.completions.create({
  model: "qwen4-35b-a3b-gsq-rco-iq2_s",
  messages: [{ role: "user", content: "Hi" }],
});
```

### Frameworks

Most frameworks just need the base URL and a dummy key:

| Framework | Setting |
|---|---|
| LangChain | `ChatOpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local", model="qwen4-35b-a3b-gsq-rco-iq2_s")` |
| LiteLLM | `model="openai/qwen4-35b-a3b-gsq-rco-iq2_s", api_base="http://127.0.0.1:8080/v1", api_key="local"` |
| OpenAI Agents SDK | `AsyncOpenAI(base_url=..., api_key="local")` + `OpenAIChatCompletionsModel(model=..., openai_client=client)` |
| Anything reading env vars | `OPENAI_BASE_URL=http://127.0.0.1:8080/v1`, `OPENAI_API_KEY=local` |

A drop-in `.env` for a project:

```dotenv
OPENAI_BASE_URL=http://127.0.0.1:8080/v1
OPENAI_API_KEY=local
LLM_MODEL=qwen4-35b-a3b-gsq-rco-iq2_s
# for Anthropic-SDK projects:
ANTHROPIC_BASE_URL=http://127.0.0.1:8080
ANTHROPIC_API_KEY=local
```

---

## 3. Coding agents (ready-made setups)

Strata can write the config for these and test them:

```powershell
strata connect                         # list: opencode, codex, claude-code, cline, omp, pi, hermes, openclaw
strata connect opencode --check        # send one prompt and one tool call the way that app does
strata connect opencode --write        # write that app's config
```

---

## 4. Reaching it from another machine or a container

By default the server only listens on this PC (`127.0.0.1`).

- **Docker on this PC:** use `http://host.docker.internal:8080/v1`. The server must listen beyond localhost, so start it with `--access lan` (see below).
- **Another device on your network:** start with `--access lan`. Strata then creates an API key; get it with `strata launch --show-key` and send it as `Authorization: Bearer <key>` (OpenAI) or `x-api-key` (Anthropic).
- **Over the internet:** `--access cloudflare` or `--access tailscale`. Always keep an API key on.

```powershell
strata launch --preset cloudroom --access lan --save-preset cloudroom-lan --no-tui
```

---

## 5. Tips for agents

- **Thinking costs tokens.** The default reasoning effort is `high`. For quick tool-routing steps, send `reasoning_effort: "off"` (OpenAI API) to answer straight away.
- **Several agents at once** share the GPU. Requests queue or run in parallel slots, and each one gets slower.
- **It's a 2-bit quantization** of a model Strata runs as GSQ-RCO-IQ2_S. Quality is good but not perfect, so check outputs on important tasks.
- **Speed drops when the PC is busy.** Part of the model sits in system RAM, so close heavy apps for the best speed. When the PC is quiet, run `strata tune auto` to tune it.

---

## How this is wired (for reference)

- Original files (unchanged): `C:\Users\User\.lmstudio\models\davidondrej\Qwen4-35B-A3B-Cloudroom-GGUF\`
- `C:\Users\User\strata-models\qwen4-cloudroom\` has **hard links** to those files under the names Strata expects. They take no extra disk space; don't delete the originals. The single Cloudroom file stands in for both "shards", because it also contains the PLE table (`per_layer_token_embd`).
- The draft layer (MTP) is off because the Cloudroom file has none (`--mtp off`).
- Strata's data folder on this PC is `C:\Users\User\.lmstudio`. Its prepared engine copy is
  `models\qwen4-35b-a3b\prepared\GSQ-RCO-IQ2_S\trunk40-GSQ-RCO-IQ2_S.gguf` (12.6 GB) inside it: the model without the PLE table, which
  the engine still reads from the original file. Strata needs it to run, so don't delete it. If it is missing, the next start rebuilds it.
  The `packs` and `mtp` folders there are Strata's too; LM Studio doesn't use them.
