# Hi, I'm Slava Dubrov

**Staff AI Systems Engineer · Production AI, agent evaluation & security**

![How I evaluate an AI system. User task, implementation, evaluation.](docs/workflow.svg)

I build AI systems across the full path from retrieval and model serving to agent execution, evaluation, and production infrastructure. My focus is what happens after a promising model output meets a real system.

[Website](https://slavadubrov.com/) · [Selected work](https://slavadubrov.com/work/) · [Writing](https://slavadubrov.com/blog/) · [LinkedIn](https://www.linkedin.com/in/slavadubrov/)

### Experience behind the code

- **octonomy AI** — production AI and software systems.
- **HubSpot** — Staff-level architecture and technical leadership for the Context Layer and Agent Execution: retrieval, grounding, memory, LLM deployment, fine-tuning, evaluation, safety, and runtime.
- **Wayfair** — fraud, scam detection, and embedding systems associated with approximately **$4M in annual savings**.
- **OLX** — recommendation and search ranking at marketplace scale.

My background also includes doctoral research in AI diagnostics: a Kandidat of Technical Sciences degree (Russian doctoral degree, PhD-equivalent).

### 🔬 What I'm exploring

**Meta-engineering AI systems:** agents that investigate failures, propose bounded changes, and use experiment results to decide what to try next. People define the objectives, budgets, allowed changes, and acceptance criteria; evaluation and security gates remain independent of the agent making the changes.

The [Meta-Engineering AI Lab](https://github.com/slavadubrov/meta-engineering-ai-lab) makes that process inspectable through recorded experiments with a memory tool.

### 🛠 Selected projects

These are public reference implementations and reproducible experiments. They illustrate engineering decisions; their results are scoped to the documented tasks and datasets.

| Project | What you can inspect |
| --- | --- |
| [Meta-Engineering AI Lab](https://github.com/slavadubrov/meta-engineering-ai-lab) | An LLM proposes memory-tool changes; Python validates and evaluates them; recorded feedback guides the next experiment. |
| [Market Analyst Agent](https://github.com/slavadubrov/market-analyst-agent) | An agent architecture connecting reasoning, tools, checkpointed memory, runtime, and review gates. Companion to *Engineering the Agentic Stack*. |
| [trace2evals](https://github.com/slavadubrov/trace2evals) | Agent traces become reviewed regression cases, with checks on tool calls and resulting environment state. |
| [RAG Evals Demo](https://github.com/slavadubrov/rag-evals-demo) | Retrieval metrics, filter diagnostics, answer evaluation, and judge calibration with explicit dataset boundaries. |
| [TypeScript Agent Service](https://github.com/slavadubrov/typescript-agent-service) | A streaming API, validated tool loop, persistence, worker, MCP server, and observability, explained for Python ML engineers. |
| [Search Ranking Stack](https://github.com/slavadubrov/search-ranking-stack) | BM25, dense retrieval, fusion, and reranking, with relevance measured stage by stage. |

### How I approach engineering

- Make behavior observable before making it autonomous.
- Evaluate actions and outcomes, not just plausible answers.
- Make added complexity earn its cost through experiments.
- Preserve failed experiments as evidence.

**Working toolkit:** Python, TypeScript, PyTorch, retrieval and RAG, LLM serving and fine-tuning, MCP, OpenTelemetry, AWS, GCP, and Kubernetes.

### Writing & speaking

I write **[Edge of Context](https://slavadubrov.com/blog/)**, connecting AI systems architecture to runnable code and explicit tradeoffs. Start with [Engineering the Agentic Stack](https://slavadubrov.com/blog/#engineering-the-agentic-stack), or [run a lab](https://slavadubrov.com/labs/).

I presented **Engineering the Agentic Stack** at World Agentic AI Summit Berlin 2026.

[More about me](https://slavadubrov.com/about/) · [Essays on Substack](https://slavadubrov.substack.com/)
