<div align="center">

# AI Engineering API Notebooks

**A hands-on path from typed Python contracts to reliable AI systems.**

| 13 notebooks | 1,922 cells | 927 code cells |
| :---: | :---: | :---: |
| **13/13 successful Kaggle CPU runs** | **156 reciprocal notebook links** | **No paid model calls in default lessons** |

[Interactive API tree maps](https://asimali004.github.io/ai-engineering-api-notebooks/) · [Standalone projects](#13-standalone-project-repositories) · [Notebook catalog](#notebook-catalog) · [Learning map](#learning-map) · [Learning paths](#learning-paths) · [How to run](#how-to-use-the-notebooks) · [Evidence and scope](#evidence-and-scope-by-notebook)

</div>

## Why this series?

Go beyond isolated API snippets. Build a working understanding of data validation, web services, model clients, retrieval, graph workflows, multi-agent orchestration, tools, inference serving, tracing and evaluation. All 13 version-pinned workshops have a companion Kaggle notebook with saved, successful CPU execution outputs. The clean GitHub notebooks contain the same instructional source and peer links.

> **Scope matters.** These are original educational API workshops, not a claim that every public function, class, attribute, parameter combination or model architecture has been executed. Read each notebook's searchable inventory, test outputs, skipped-mode and residual categories. Local checks, mocked/HTTP-fixture behavior, inspected fields and gated examples are different evidence.

## Interactive API tree maps

**[Explore all 13 libraries in the interactive API Atlas](https://asimali004.github.io/ai-engineering-api-notebooks/)**

Each library has its own independent, searchable, expandable interactive map with pinned version information, notebook section references, GitHub and Kaggle links. Choose one map below or explore the entire collection. These are navigational API curricula, not claims of exhaustive executed coverage.

| Foundations & model access | Agents & tools | Models, evaluation & serving |
| --- | --- | --- |
| [Pydantic](https://asimali004.github.io/ai-engineering-api-notebooks/pydantic.html) | [LangChain](https://asimali004.github.io/ai-engineering-api-notebooks/langchain.html) | [Transformers](https://asimali004.github.io/ai-engineering-api-notebooks/transformers.html) |
| [FastAPI](https://asimali004.github.io/ai-engineering-api-notebooks/fastapi.html) | [LangGraph](https://asimali004.github.io/ai-engineering-api-notebooks/langgraph.html) | [Ollama](https://asimali004.github.io/ai-engineering-api-notebooks/ollama.html) |
| [OpenAI SDK](https://asimali004.github.io/ai-engineering-api-notebooks/openai.html) | [CrewAI](https://asimali004.github.io/ai-engineering-api-notebooks/crewai.html) | [vLLM](https://asimali004.github.io/ai-engineering-api-notebooks/vllm.html) |
| [LiteLLM](https://asimali004.github.io/ai-engineering-api-notebooks/litellm.html) | [MCP](https://asimali004.github.io/ai-engineering-api-notebooks/mcp.html) | [LangSmith](https://asimali004.github.io/ai-engineering-api-notebooks/langsmith.html) |
|  |  | [MLflow](https://asimali004.github.io/ai-engineering-api-notebooks/mlflow.html) |

## 13 standalone project repositories

Each public repository includes a version-pinned notebook, standalone interactive API tree, native expandable GitHub README, practical Python project, tests and pinned dependencies. All projects use free local computation or explicitly labeled deterministic fixtures. Test results do not establish exhaustive API coverage, live provider quality, or production security.

| Library | Practical project repository | What you’ll build | Verified local tests |
| --- | --- | --- | ---: |
| LangGraph | [Incident Triage & Recommendation Ledger](https://github.com/asimali004/langgraph-api-lab) | Join two evidence sources, route risk and replay a human-reviewed incident graph without duplicate recommendations. | 8/8 |
| CrewAI | [Evidence Review Crew](https://github.com/asimali004/crewai-api-lab) | Coordinate three evidence-review roles with local tools and independently reject inaccurate reports. | 6/6 |
| LangChain | [ReleaseGuard](https://github.com/asimali004/langchain-api-lab) | Retrieve current release evidence, enforce typed citations and abstain when a question is unsupported. | 11/11 |
| LangSmith | [Escalation Observatory](https://github.com/asimali004/langsmith-api-lab) | Compare escalation policies on a synthetic corpus using strict SDK fixtures, evaluators and local traces. | 7/7 |
| FastAPI | [ContractGate](https://github.com/asimali004/fastapi-api-lab) | Validate CSV and JSON inventory uploads, score accepted rows and return redacted validation errors. | 15/15 |
| Pydantic | [ProcureLedger](https://github.com/asimali004/pydantic-api-lab) | Migrate legacy procurement events and replay a strict idempotent state machine with rejection recovery. | 18/18 |
| OpenAI Python SDK | [ClaimCheck](https://github.com/asimali004/openai-python-sdk-lab) | Check fictional invoice decisions against actual typed SDK tool calls and independently verified evidence. | 13/13 |
| MCP Python SDK | [DataShelf](https://github.com/asimali004/mcp-python-sdk-lab) | Discover local tools, resources and prompts; approve only a clean snapshot with host-bound reviewer capability. | 12/12 |
| Transformers | [Incident-priority classification with tiny native BERT](https://github.com/asimali004/transformers-api-lab) | Train and reload a tiny native BERT classifier; expose errors under synthetic template shift. | 6/6 |
| LiteLLM | [BudgetBridge](https://github.com/asimali004/litellm-api-lab) | Reserve a fictional budget before dispatch, test bounded fallback and avoid duplicate charges. | 5/5 |
| MLflow | [CohortGate](https://github.com/asimali004/mlflow-api-lab) | Choose a model on validation data and promote a real local registry alias only after a fixed holdout gate. | 4/4 |
| Ollama Python | [Local Evidence Desk](https://github.com/asimali004/ollama-python-lab) | Test citation-grounded SDK responses and streaming against local HTTP fixtures, abstaining without evidence. | 10/10 |
| vLLM | [Token-budget admission and scheduling simulator](https://github.com/asimali004/vllm-api-lab) | Simulate token-budget admission and priority aging; verify actual native CPU configuration/output contracts without inference. | 6/6 |

**Validation:** 121 local project tests passed across the 13 standalone projects. All 13 public repositories and 78 uploaded files were independently verified against their validated packages. The corresponding notebooks and study trees are available elsewhere in this hub. See each repository for fixture boundaries, setup, reproducible results and optional runtime gates.

## Learning map

```mermaid
flowchart TD
    subgraph contracts["1 · Data contracts & HTTP"]
      P["Pydantic"] --> F["FastAPI"]
    end
    subgraph access["2 · Model access"]
      O["OpenAI Python SDK"] --> L["LiteLLM"]
    end
    subgraph agents["3 · Agent systems"]
      LC["LangChain"] --> LG["LangGraph"]
      LC --> C["CrewAI"]
    end
    subgraph local["4 · Open-model & serving foundations"]
      T["Transformers"] --> OL["Ollama"]
      T --> V["vLLM"]
    end
    subgraph tools["5 · Tool interoperability"]
      M["MCP Python SDK"]
    end
    subgraph observe["6 · Evaluation & observability"]
      LS["LangSmith"]
      ML["MLflow"]
    end
    F --> O
    L --> LC
    LG --> M
    C --> M
    OL --> LC
    M --> LS
    V --> ML
    LG --> LS
    C --> ML
```

The map is a suggested study sequence, not an installation dependency graph. The open-model and observability tracks can also be studied independently.

## Learning paths

| Goal | Suggested sequence |
| --- | --- |
| **Build a tool-using agent** | [Pydantic](./pydantic-data-contracts-from-zero-to-advanced.ipynb) → [OpenAI SDK](./openai-python-sdk-practical-complete-guide.ipynb) → [LangChain](./langchain-practical-api-deep-dive.ipynb) → [LangGraph](./langgraph-from-basics-to-durable-agents.ipynb) → [MCP](./mcp-python-sdk-build-reliable-servers.ipynb) |
| **Orchestrate multiple agents** | [LiteLLM](./litellm-routing-apis-and-evaluation.ipynb) → [CrewAI](./crewai-agents-crews-flows-and-tools.ipynb) → [LangGraph](./langgraph-from-basics-to-durable-agents.ipynb) → [LangSmith](./langsmith-practical-api-deep-dive.ipynb) |
| **Understand open-model inference** | [Transformers](./transformers-a-practical-api-deep-dive.ipynb) → [Ollama Python SDK](./ollama-python-local-ai-engineering.ipynb) → [vLLM](./vllm-from-inference-to-production.ipynb) |
| **Deploy, evaluate and monitor** | [FastAPI](./fastapi-from-routing-to-production-patterns.ipynb) → [LiteLLM](./litellm-routing-apis-and-evaluation.ipynb) → [LangSmith](./langsmith-practical-api-deep-dive.ipynb) → [MLflow](./mlflow-tracking-registry-and-genai.ipynb) |

## Notebook catalog

Recommended learning order and version pins. **Kaggle** opens the validated notebook with its outputs; **GitHub** opens the clean, runnable source.


| # | Kaggle notebook | Main package pin | GitHub | What you'll learn |
| ---: | --- | --- | --- | --- |
| 1 | [Pydantic: Data Contracts from Zero to Advanced](https://www.kaggle.com/code/syedasimalishah/pydantic-data-contracts-from-zero-to-advanced) | `pydantic==2.13.4` | [Open notebook](./pydantic-data-contracts-from-zero-to-advanced.ipynb) | Typed data, validation, serialization |
| 2 | [FastAPI: From Routing to Production Patterns](https://www.kaggle.com/code/syedasimalishah/fastapi-from-routing-to-production-patterns) | `fastapi==0.141.1` | [Open notebook](./fastapi-from-routing-to-production-patterns.ipynb) | HTTP application boundaries |
| 3 | [OpenAI Python SDK \| Practical Complete Guide](https://www.kaggle.com/code/syedasimalishah/openai-python-sdk-practical-complete-guide) | `openai==3.76.1` | [Open notebook](./openai-python-sdk-practical-complete-guide.ipynb) | Structured model requests and tool calls |
| 4 | [LiteLLM \| Routing, APIs and Evaluation](https://www.kaggle.com/code/syedasimalishah/litellm-routing-apis-and-evaluation) | `litellm==1.116.0` | [Open notebook](./litellm-routing-apis-and-evaluation.ipynb) | Provider routing and request normalization |
| 5 | [Transformers \| A Practical API Deep Dive](https://www.kaggle.com/code/syedasimalishah/transformers-a-practical-api-deep-dive) | `transformers==5.27.1` | [Open notebook](./transformers-a-practical-api-deep-dive.ipynb) | Tokenization, tiny CPU models, training, generation |
| 6 | [Ollama Python \| Local AI Engineering](https://www.kaggle.com/code/syedasimalishah/ollama-python-local-ai-engineering) | `ollama==0.6.5` | [Open notebook](./ollama-python-local-ai-engineering.ipynb) | Local runtime client contracts |
| 7 | [LangChain \| Practical API Deep Dive](https://www.kaggle.com/code/syedasimalishah/langchain-practical-api-deep-dive) | `langchain==1.7.1` | [Open notebook](./langchain-practical-api-deep-dive.ipynb) | Retrieval and runnable composition |
| 8 | [LangGraph: From Basics to Durable Agents](https://www.kaggle.com/code/syedasimalishah/langgraph-from-basics-to-durable-agents) | `langgraph==1.3.6` | [Open notebook](./langgraph-from-basics-to-durable-agents.ipynb) | Stateful graph agents and durable workflows |
| 9 | [CrewAI: Agents, Crews, Flows and Tools](https://www.kaggle.com/code/syedasimalishah/crewai-agents-crews-flows-and-tools) | `crewai==1.15.56` | [Open notebook](./crewai-agents-crews-flows-and-tools.ipynb) | Agents, tasks, crews, and Flows |
| 10 | [MCP Python SDK \| Build Reliable Servers](https://www.kaggle.com/code/syedasimalishah/mcp-python-sdk-build-reliable-servers) | `mcp==2.4.1` | [Open notebook](./mcp-python-sdk-build-reliable-servers.ipynb) | Tool/resource and context interoperability |
| 11 | [LangSmith \| Practical API Deep Dive](https://www.kaggle.com/code/syedasimalishah/langsmith-practical-api-deep-dive) | `langsmith==0.18.4` | [Open notebook](./langsmith-practical-api-deep-dive.ipynb) | Tracing, evaluation, dataset/run contracts |
| 12 | [MLflow \| Tracking, Registry and GenAI](https://www.kaggle.com/code/syedasimalishah/mlflow-tracking-registry-and-genai) | `mlflow==3.19.0` | [Open notebook](./mlflow-tracking-registry-and-genai.ipynb) | Experiment tracking and model lifecycle |
| 13 | [vLLM \| From Inference to Production](https://www.kaggle.com/code/syedasimalishah/vllm-from-inference-to-production) | `vllm==0.36.0` | [Open notebook](./vllm-from-inference-to-production.ipynb) | Inference serving concepts and contracts |

## How to use the notebooks

1. Open each notebook directly on Kaggle using the verified links above, or download the corresponding clean notebook from GitHub.
2. On Kaggle, use CPU / Accelerator **None** and a fresh Python session. Locally, create an isolated virtual environment for each notebook so package versions do not conflict. Python 3.12 was used by many reference runs; check the notebook setup for its actual requirements.
3. Run setup first. Missing pinned dependencies may require allowed Internet access to free public package registries. Some notebooks require explicit opt-in before installation. The table identifies main package pins only; the setup cell specifies companion versions.
4. Run cells in order. Default lessons do not require paid services, provider secrets, external model calls or live deployment. Read the assertions, output, skipped-mode messages and residual coverage; a recorded reference run is not a cross-platform guarantee.
5. Keep optional native serving, accelerator, distributed, external API and authenticated provider features disabled unless you intentionally configure compatible resources and understand any cost, resource or credential implications.

The Transformers notebook reuses compatible PyTorch and does not automatically replace large Torch wheels; its CPU examples use tiny random-weight models and synthetic inputs, not pretrained quality benchmarks. vLLM defaults to fixtures if a compatible pinned native package is unavailable; optional CPU installation has platform, ABI and storage checks and may involve large package downloads. The actual engine attempt was blocked by IPC permissions. Ollama's Python client is not the separately installed local runtime.

## Evidence and scope by notebook

Counts below describe the files and any explicitly supplied validation metrics, not complete API coverage.

| Library | Notebook size | Validation evidence supplied | Interpretation / remaining limits |
| --- | ---: | --- | --- |
| Pydantic | 233 cells / 100 code | 708 checks; Verified local QA; Kaggle CPU versions validated independently | Local validation examples; optional integrations are separately scoped. 756 directly demonstrated and 698 shape/trace fixtures; 13 exact direct-reference gaps documented. |
| FastAPI | 122 cells / 60 code | 548 checks; Verified local QA; Kaggle CPU versions validated independently | Local test-client API contracts; live server deployment is separate. Actual in-process ASGI, validation, authentication and response fixtures; inherited/runtime-only APIs separately labeled. |
| OpenAI Python SDK | 248 cells / 125 code | 978 indexed rows | Real SDK against deterministic HTTP fixtures; no live provider calls or charges. 481 of 489 resource/client methods tested per sync and async mode, using strict HTTP fixtures; eight WebSocket methods gated per mode. |
| LiteLLM | 146 cells / 72 code | 165 checks; Verified local QA; Kaggle CPU versions validated independently; 2824 indexed rows | Mock-supported or local examples; provider-specific live behavior is not asserted. 127 exercised local and fixture paths, 44 endpoint families reviewed; no real provider calls. |
| Hugging Face Transformers | 153 cells / 72 code | 127 checks; Verified local QA; Kaggle CPU versions validated independently; 7279 indexed rows | Real CPU model/configuration tests use random weights or synthetic data. Architecture-, tokenizer-, processor-, distributed- and hardware-specific residuals remain in the inventory. 851 configuration round-trips and 133 tiny native model/head forwards; architecture-specific residual 5,792 not demonstrated. |
| Ollama Python SDK | 64 cells / 31 code | 213 indexed rows | Real SDK against HTTP fixtures; the separate Ollama runtime and weights are not assumed installed. All scoped entries tested or gated; actual SDK HTTP fixture, no real local model inference. |
| LangChain | 141 cells / 70 code | 259 checks; Verified local QA; Kaggle CPU versions validated independently; 540 indexed rows | Local algorithms and fixtures; hosted integrations and uncovered symbols remain identified. Local agents, RAG, middleware and MCP; 256 official reference URLs demonstrated, remaining references documented. |
| LangGraph | 148 cells / 73 code | 204 checks; Verified local QA; Kaggle CPU versions validated independently; 477 indexed rows | Local graph/runtime examples; optional external stores and model providers remain separately scoped. State graphs, durable runtime, stores and persistence; local API execution plus explicit backend gates. |
| CrewAI | 150 cells / 74 code | 165 checks; Verified local QA; Kaggle CPU versions validated independently; 592 indexed rows | Actual orchestration with deterministic model/tool fixtures; no paid model calls. Local agents, crews, flows, tools, retries, persistence and human approval; model fixtures and explicit service gates. |
| MCP Python SDK | 96 cells / 47 code | 453 indexed rows | Local protocol and SDK contracts; external transports/services require separate configuration. 416 executed and 37 gated public scope entries; local in-memory client/server and protocol contracts. |
| LangSmith | 154 cells / 77 code | 319 checks; Verified local QA; Kaggle CPU versions validated independently; 187 indexed rows | Local HTTP fixtures and offline evaluation are not evidence of hosted LangSmith integration. Residual SDK scope is explicit. 187 direct method variants audited, 23 unexecuted; real local and strict HTTP fixtures, not hosted service. |
| MLflow | 139 cells / 68 code | 146 checks; Verified local QA; Kaggle CPU versions validated independently; 1542 indexed rows | Local tracking, synthetic data, bounded experiments; external deployment/registries are not assumed. 235 executed local API paths; SQLite tracking, models/registry, evaluation and tracing; optional and remote systems gated. |
| vLLM | 128 cells / 58 code | 49 checks; Kaggle fixture-only CPU; separate native local QA; 1290 indexed rows | Default fixtures need no large wheels. Compatible native objects run when available. Live engine test was blocked by IPC limits; GPU/worker/distributed operations remain gated, not tested. Kaggle default fixture-only; independent cloud native/config probes passed, live inference gated by IPC/hardware. |

## Repository layout

```text
README.md
docs/                         # Interactive API Atlas and 13 standalone HTML trees
pydantic-data-contracts-from-zero-to-advanced.ipynb
fastapi-from-routing-to-production-patterns.ipynb
openai-python-sdk-practical-complete-guide.ipynb
litellm-routing-apis-and-evaluation.ipynb
transformers-a-practical-api-deep-dive.ipynb
ollama-python-local-ai-engineering.ipynb
langchain-practical-api-deep-dive.ipynb
langgraph-from-basics-to-durable-agents.ipynb
crewai-agents-crews-flows-and-tools.ipynb
mcp-python-sdk-build-reliable-servers.ipynb
langsmith-practical-api-deep-dive.ipynb
mlflow-tracking-registry-and-genai.ipynb
vllm-from-inference-to-production.ipynb
```

Each clean notebook is intended for a fresh run. Where kept, the executed notebook preserves recorded reference outputs; it does not imply optional live services were exercised.

## Sources and responsible reuse

Official package documentation and versioned source references are cited within the individual notebooks and their API inventories. Third-party libraries, documentation, models and providers have their own terms and licenses. Check upstream sources before reuse. This README does not grant a license for third-party material or declare a repository-wide license.
