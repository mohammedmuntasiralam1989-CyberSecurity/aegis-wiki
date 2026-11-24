<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/ai-model-providers](https://www.redamon.org/docs/ai-model-providers)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# AI Model Providers

RedAmon supports **twelve AI providers** out of the box, giving you access to **400+ language models** through a single, unified interface. The model selector in project settings dynamically fetches available models from each configured provider — no hardcoded lists, no manual updates.

**Which model runs what.** Each project has its **agent model** (project settings → Agent Behaviour), which runs the AI agent and answers plain-English graph queries, and the recon AI pipeline has its own. Ten other AI features each run on their own model, chosen once for your account and used in all your projects: Triage review, CodeFix, Multi mute, Report narratives, RoE parsing, the Recon preset generator, the Command whisperer, AI Navigator, the Tradecraft librarian and the Skill names & descriptions writer. You choose them in **Global Settings → LLM Providers → [Models by feature](Global-Settings#models-by-feature)**, or when a feature first asks. Every feature runs on the provider keys of the person it runs for (the project owner's, for triage and CodeFix). Each installed **[plugin](Plugins)** that may call a model gets a model choice of its own in the same place. The plugin never sees a key: the agent makes the call for it, on the model you chose and with your keys, under a daily cap of its own (`PLUGIN_LLM_DAILY_CALL_CAP`, 100 calls), so a plugin cannot use up your other features' budget.

---

## Supported Providers

| Provider | Models |
|----------|--------|
| **OpenAI** (Direct) | ~30 chat models — GPT-5.2, GPT-5, GPT-4.1, o3, o4-mini |
| **Anthropic** (Direct) | ~15 models — Claude Opus 4.6, Sonnet 4.6/4.5, Haiku 4.5 |
| **Google Gemini** (Direct) | Gemini 3, 2.5, 2.0 (Pro / Flash / Flash-Lite families) |
| **DeepSeek** (Direct) | DeepSeek-V4 Pro, V4 Flash, Chat, Reasoner |
| **GLM (Zhipu AI)** (Direct) | GLM-4 family — Plus, Air, Flash, AirX, multilingual reasoning |
| **Kimi (Moonshot)** (Direct) | Moonshot-V1 (8k/32k/128k contexts), Kimi-K2 long-context |
| **Qwen (Alibaba)** (Direct) | Qwen-Max, Qwen-Plus, Qwen-Turbo, Qwen3-Coder |
| **xAI (Grok)** (Direct) | Grok 3, Grok 3 Fast, Grok 3 Mini, Grok 2 |
| **Mistral AI** (Direct) | Mistral Large, Mistral Small, Nemo, Codestral Mamba |
| **OpenRouter** | 300+ models — Llama 4, Gemini 3, Mistral, Qwen, DeepSeek |
| **AWS Bedrock** | ~60 foundation models — Claude, Titan, Llama, Cohere, Mistral |
| **OpenAI-Compatible** | Any self-hosted or third-party OpenAI-compatible API |

All providers are configured exclusively in **Global Settings** (http://localhost:3000/settings → gear icon in the header). API keys are stored per-user in the database.

One more key lives in the same tab but is **not a chat provider**: [TypeSafe AI (Jev)](#typesafe-ai-jev), a decision model that four recon AI hooks can use instead of an LLM, and that eight Jev-only recon hooks run on. It has its own section, never appears in a model picker, and does not count as "an LLM provider" for any gate. What Jev is and how it plugs into recon is covered on its own page, [TypeSafe Jev](TypeSafe-Jev).

---

## How It Works

1. **Provider configuration** — Configure providers in **Global Settings** (http://localhost:3000/settings). All API keys are stored per-user in the database.

<!-- Screenshot: 21-llm-providers.png — The Global Settings LLM Providers section showing configured providers with edit/delete/test actions -->
![LLM Providers](images/21-llm-providers.png)

2. **Dynamic model fetching** — the agent's `/models` endpoint fetches available models from all configured providers in parallel. OpenAI-Compatible providers appear as single custom model entries. Results are cached for 1 hour.
3. **Searchable model selector** — the project settings UI presents a searchable dropdown grouped by provider. Each model shows its name, context window size, and provider.

<!-- Screenshot: 22-model-selector.png — The LLM model selector dropdown in project settings, showing models grouped by provider with search filtering -->
![Model Selector](images/22-model-selector.png)

4. **OpenAI-Compatible setup** — Add any local or third-party OpenAI-compatible endpoint (Ollama, vLLM, Groq, etc.) with presets for common providers.

<!-- Screenshot: 23-openai-compatible-form.png — The Add OpenAI-Compatible Provider form with base URL preset, model identifier, and test connection -->
![OpenAI-Compatible Provider Form](images/23-openai-compatible-form.png)

4. **Provider prefix convention** — models are stored with a provider prefix (`custom/`, `openrouter/`, `bedrock/`, `deepseek/`, `gemini/`, `glm/`, `kimi/`, `qwen/`, `xai/`, `mistral/`) so the agent knows which SDK to use at runtime. OpenAI and Anthropic models are detected by name pattern (no prefix needed). A model of an instance provider (below) is stored as `instance/<provider id>/<model>` and is served only by that provider.
5. **Test Connection** — each provider can be tested before saving using the "Test Connection" button.

---

## Provider Setup

Open **Global Settings** (http://localhost:3000/settings → gear icon), click "Add Provider", choose the type, enter your credentials, test the connection, and save.

### OpenAI (Direct)

Enter your API key from [platform.openai.com/api-keys](https://platform.openai.com/api-keys).

### Anthropic (Direct)

Enter your API key from [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys).

> **Recommended** — Claude Opus 4.6 is the default model and generally provides the best results for autonomous pentesting tasks.

### Google Gemini (Direct)

Enter your API key from [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey). Uses the AI Studio endpoint (`generativelanguage.googleapis.com/v1beta`); the available model list is fetched live so new Gemini releases appear automatically.

> **Free-tier note:** Gemini Pro / preview models often have a free-tier quota of zero. If a chat hangs and the agent log shows `429 RESOURCE_EXHAUSTED ... limit: 0`, switch to a Flash-class model (e.g. `gemini-2.5-flash`) or enable billing on the linked Google Cloud project.

### DeepSeek (Direct)

Enter your API key from [platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys). DeepSeek's `/v1/models` endpoint is queried live; if the listing endpoint is rate-limited the agent falls back to a curated list of known-good model IDs so the dropdown is never empty.

### GLM (Zhipu AI) (Direct)

Enter your API key from [open.bigmodel.cn/usercenter/apikeys](https://open.bigmodel.cn/usercenter/apikeys). Uses the OpenAI-compatible endpoint at `https://open.bigmodel.cn/api/paas/v4`. Best suited for tasks requiring strong Chinese-language reasoning or multilingual analysis.

### Kimi (Moonshot) (Direct)

Enter your API key from [platform.moonshot.ai/console/api-keys](https://platform.moonshot.ai/console/api-keys). Uses the international endpoint at `https://api.moonshot.ai/v1`. Moonshot specializes in long-context models — `moonshot-v1-128k` and `kimi-k2-*` accept very large documents in a single request, making them useful when ingesting large recon outputs.

### Qwen (Alibaba) (Direct)

Enter your API key from [bailian.console.aliyun.com](https://bailian.console.aliyun.com/?apiKey=1#/api-key). Uses the international DashScope endpoint at `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`. Strong open-source family with cost-effective Turbo / Plus / Max tiers and a coder-tuned `qwen3-coder-plus` variant.

### xAI (Grok) (Direct)

Enter your API key from [console.x.ai](https://console.x.ai/). Uses the OpenAI-compatible endpoint at `https://api.x.ai/v1`; the available model list is fetched live, with a curated fallback (Grok 3 / 3-Fast / 3-Mini / 2) used if the listing endpoint is unreachable. Grok models excel at real-time reasoning and benefit from xAI's distinctive training corpus.

### Mistral AI (Direct)

Enter your API key from [console.mistral.ai/api-keys](https://console.mistral.ai/api-keys/). Uses Mistral's OpenAI-compatible endpoint at `https://api.mistral.ai/v1`; models are discovered live, with a fallback covering Mistral Large, Mistral Small, Nemo, and Codestral Mamba if discovery fails. Use the **Direct** provider rather than the OpenAI-Compatible preset to get automatic model discovery and the `mistral/` prefix routing.

### OpenRouter

Enter your API key from [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys). OpenRouter provides access to 300+ models from 50+ providers through a single API, including many free models for testing.

### AWS Bedrock

Bedrock supports two authentication methods. Pick one via the **Authentication Method** segmented control in the provider form.

**IAM Access Keys (SigV4).** Enter your AWS Region, Access Key ID, and Secret Access Key. Create an IAM user with `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, and `bedrock:ListFoundationModels` permissions (or attach the AWS-managed `AmazonBedrockFullAccess` policy). Long-lived, traditional auth.

**Long-term API Key (bearer auth).** Generate one in the Bedrock console under **API keys -> Long-term API keys**. Paste the resulting `ABSK...` token into the **Bedrock API Key** field. Single secret, simpler to rotate. Permissions are inherited from the IAM identity that issued the key. Internally this is sent as `Authorization: Bearer <token>` and works against both the Bedrock control plane and `bedrock-runtime`.

> **Short-term API keys are not supported.** They expire when the AWS console session that issued them ends (≤12 h), which would silently break long-running scans. Use IAM keys or long-term API keys.

> **Recommended region:** `us-east-1` (N. Virginia) has the widest model availability.

> **Model access** must still be enabled per-model in the Bedrock console (**Model access** tab) before models appear in the picker. Anthropic Claude models on Bedrock require an explicit grant — instant for most, manual approval for some.

### OpenAI-Compatible Provider

Add Provider → OpenAI-Compatible. Choose from presets (Ollama, vLLM, LM Studio, Groq, Together AI, Fireworks, Mistral, Deepinfra) or enter a custom base URL. Each entry configures one model.

Any backend exposing `/v1/chat/completions` endpoint works. The agent container includes `host.docker.internal` resolution, so local servers on your host machine are reachable from Docker.

### TypeSafe AI (Jev)

Settings → LLM Providers → **Jev providers** section → **Add Jev provider**. Choose the
**Jev backend**: *TypeSafe AI (Jev)*, with a key from
[console.typesafe.ai/keys](https://console.typesafe.ai/keys), or *OpenRouter (Jev)*, with an
OpenRouter key (an OpenRouter **chat** provider's key is not reused: add it here too). Give it a
name. You can also add one without leaving a project: the **AI in Pipeline** panel of the
project form has a **Jev engine** column with **Add Jev configuration**, and saving there is the
same as saving here. Then select it in each project that should use it. The full guide is
[TypeSafe Jev](TypeSafe-Jev).

- **Several per account, one per project.** Save as many named Jev providers as you like, on either backend; each project selects exactly one in its Target tab, and nothing is selected for you.
- **Pinned model, locked backend.** The model is always Jev 1.13 (`jev-1.13.0`, or `typesafe/jev-1.13` on OpenRouter): the recon thresholds are calibrated against that version, so a move to a newer one is a deliberate change, not an alias drift. You cannot set a base URL, headers or a model, and a saved provider cannot change backend; its key can only ever be sent to `api.typesafe.ai` or `openrouter.ai/api`.
- **Check key (free)** checks the key and the pinned model, which spends no credit.
- **Check API usage** adds every Jev provider to its report. TypeSafe has no balance endpoint, so its check also asks one tiny question (about 300 input tokens, roughly a hundredth of a cent) to prove the account can still pay: *Key valid*, *Key rejected* or *Quota used up*. An OpenRouter Jev provider reports the key's OpenRouter credit.
- **What it does.** It answers four recon AI hooks (FFuf extensions, Nuclei tags, WAF classification, takeover disambiguation) when you switch their engine to Jev, and eight Jev-only hooks when you turn them on (page-type labels, FFuf base-path ranking, Hakrawler seed order, tool health, serialized-object ranking, and the Route Exposure Scan's route ranking, login-wall check and lead assessment). See [TypeSafe Jev](TypeSafe-Jev). The recon container never sees the key: the agent calls the selected backend on its behalf.
- **Not a chat model.** It is excluded from model discovery, the project LLM gate and the triage preflight, so a Jev provider alone does not let you create a project or run a triage review. Add a chat provider for those.

---

## Local Models & Self-Hosted Options

### Ollama (Recommended for Local)

The easiest way to run local LLMs:

1. Install Ollama: [ollama.com](https://ollama.com/)
2. Pull a model: `ollama pull llama3.1:70b`
3. In Global Settings, add an OpenAI-Compatible provider:

**Ollama on the same machine as RedAmon:** use base URL `http://host.docker.internal:11434/v1`

**Ollama on a remote server (different machine):** use `http://192.168.1.50:11434/v1` (replace with your Ollama server's IP or hostname). Ensure port `11434` is reachable from the machine running RedAmon (check firewall rules).

> **Important — Bind Ollama to `0.0.0.0`:** By default, Ollama only listens on `localhost` and will reject connections from Docker containers and remote machines. You must configure it to listen on all interfaces:
> ```bash
> # If Ollama is managed by systemd (Linux):
> sudo mkdir -p /etc/systemd/system/ollama.service.d
> echo -e '[Service]\nEnvironment="OLLAMA_HOST=0.0.0.0"' | sudo tee /etc/systemd/system/ollama.service.d/override.conf
> sudo systemctl daemon-reload && sudo systemctl restart ollama
> ```
> This is required for **all Linux setups** (local or remote) and for **remote access from any OS**. macOS and Windows with Docker Desktop handle local container-to-host resolution automatically, but still need `OLLAMA_HOST=0.0.0.0` if Ollama must be accessed from a different machine.

### Other Self-Hosted Options

| Provider | Description | Example Base URL |
|----------|-------------|-----------------|
| [vLLM](https://github.com/vllm-project/vllm) | High-performance GPU inference | `http://host.docker.internal:8000/v1` |
| [LM Studio](https://lmstudio.ai/) | Desktop app with built-in server | `http://host.docker.internal:1234/v1` |
| [LocalAI](https://localai.io/) | Open-source OpenAI drop-in, runs on CPU | `http://host.docker.internal:8080/v1` |
| [Jan](https://jan.ai/) | Desktop app with local server mode | `http://host.docker.internal:1337/v1` |
| [llama.cpp server](https://github.com/ggerganov/llama.cpp) | Lightweight C++ inference | `http://host.docker.internal:8080/v1` |
| [OpenLLM](https://github.com/bentoml/OpenLLM) | Run open-source LLMs with one command | `http://host.docker.internal:3000/v1` |
| [text-generation-webui](https://github.com/oobabooga/text-generation-webui) | Gradio UI with OpenAI-compatible API | `http://host.docker.internal:5000/v1` |

### Gateway / Proxy

| Provider | Description |
|----------|-------------|
| [LiteLLM](https://github.com/BerriAI/litellm) | Proxy for 100+ LLMs in OpenAI format — self-hostable via Docker |

### Cloud Providers with OpenAI-Compatible API

| Provider | Description |
|----------|-------------|
| [Together AI](https://together.ai/) | 200+ open-source models, serverless |
| [Groq](https://groq.com/) | Ultra-fast inference for Llama, Mixtral, Gemma |
| [Fireworks AI](https://fireworks.ai/) | Fast open-source model hosting |
| [Deepinfra](https://deepinfra.com/) | Pay-per-token open-source models |
| [Mistral AI](https://mistral.ai/) | Mistral/Mixtral via OpenAI-compatible endpoint |
| [Perplexity](https://www.perplexity.ai/) | Sonar models via OpenAI-compatible API |

---

## Important Notes

- **Global Settings only** — All AI provider keys and Tavily API key are configured exclusively in the Global Settings page (and Root's instance providers on the IAM console's Instance page, below). They are not read from `.env` or environment variables.
- **Agent in the Loop is not a provider** — the *Agent in the Loop* entry in the agent's model list hands a chat's reasoning to your own Claude Code or Codex over the MCP server. It needs no key here, works only for the agent's chats (every other model picker hides it), and is off unless the deployment turns it on. See [Agent in the Loop](Agent-in-the-Loop).
- **Jev is separate** — a Jev provider (TypeSafe or OpenRouter) is not one of the twelve chat providers and is never offered as a model; it only powers the recon hooks you switch to it.
- **Multiple providers at once** — you can configure all twelve providers simultaneously. The model selector shows all available models from all providers, grouped by provider.
- **OpenAI-Compatible** — each entry in Global Settings configures a single model+endpoint. For key-based providers (OpenAI, Anthropic, Gemini, DeepSeek, GLM, Kimi, Qwen, xAI, Mistral, OpenRouter, Bedrock), all models are auto-discovered from a single API key.
- **Switching models** — you can change the model per project at any time. Switch between a free Llama model on OpenRouter for testing and Claude Opus on Anthropic for production assessments. The models in [Models by feature](Global-Settings#models-by-feature) are per account, not per project.

---

## Instance providers (shared by Root)

With the [IAM console](Identity-and-Access-Management#instance-llm-providers) on (`RBAC_GOVERNANCE_ENABLED`), the confirmed Root can add providers for the whole instance on **IAM → Instance → Instance LLM providers**: any of the chat provider types above (not Jev), each saved with Root's password, and assigned to permission sets. Whoever holds an assigned set sees its models in every model picker as **Instance: &lt;name&gt;**, without a key of their own and even without the right to add providers; Global Settings lists them under **Provided by your administrator**. Root uses every instance provider.

- **Keys stay hidden.** An instance provider's key is masked on every screen, never shown again after saving, never sent to a scan container, and changing its endpoint or type asks for the key again.
- **No silent fallback.** A project on an instance model runs only on that provider. If it is deleted, no longer assigned to the owner's sets, or the IAM console is turned off, the agent refuses with *instance_provider_unavailable* until the owner picks another model.
- **Shared projects.** On a project shared with you, the owner's assignments decide which instance models it may use.
- **Daily budget.** The quota **Model calls a day (instance providers)** caps calls per person per UTC day; the stricter of the limits of the person running the call and the project owner refuses with *llm_budget_exhausted*. The server's existing per-user daily cap still applies.
- **Bring your own.** With **Only accounts allowed to add their own providers keep them**, an account that lacks the permission to add providers no longer has its own providers used: only the instance ones.

---

## Next Steps

- **[Project Settings Reference > Agent Behavior](Project-Settings-Reference#agent-behavior)** — configure agent parameters
- **[Global Settings > Models by feature](Global-Settings#models-by-feature)** — choose the model each AI feature runs on
- **[AI Agent Guide](AI-Agent-Guide)** — learn how to use the agent
- **[Agent in the Loop](Agent-in-the-Loop)** — your own Claude Code or Codex as the agent's brain, with no provider key
