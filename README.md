# Hi, I'm Anirudh

I build AI agents, retrieval systems and the backend that keeps them fast and reliable.

I'm a master's student in Artificial Intelligence and Innovation at Carnegie Mellon, graduating in May 2027. Before CMU I spent two and a half years as a software engineer at JPMorgan Chase, and in summer 2026 I interned on the Kindle Generative AI team at Amazon.

## Experience

**Amazon, Kindle Generative AI (SDE Intern, 2026)**
Built and launched spoiler-safe recaps inside Ask This Book, the LLM chat in Kindle. A reader can ask what happened so far and get a recap that never goes past their current page. I built the intent routing, the progress-bounded retrieval and a two-judge LLM evaluation setup. It serves about 20K recap queries a day with p99 latency under 3 seconds.

**JPMorgan Chase (Software Engineer, 2023 to 2025)**
Payments engineering. Co-led moving 50+ post-trade reports from on-premises servers to AWS, wrote regression packs covering 100+ reports that run on every CI build, and built 20 automated payment feeds for clearing systems in four regions.

## Projects

| Project | What it is |
| --- | --- |
| **TieredCUA** | A local computer-use agent. A 9B open model does the clicking while a frontier model plans, advises and checks the work. 84.7% on 99 held-out OSWorld tasks. |
| **Graph-Enhanced Multimodal Web Agent** | Reads page structure and screenshots together to click the right thing. 49% element accuracy on Mind2Web, up from 22% for the same model reading plain text. |
| **Agentic LLM Tool Orchestrator** | Routes an LLM across 191 tools without flooding its context, by picking the service first and the tool second. |
| **Production Movie Recommender** | Recommendations from a live Kafka event stream with A/B tests, monitoring and drift detection. About 931,000 requests served with 0.35% errors. |
| **LLaMA-3 Edge Compression** | LLaMA-3 8B compressed to about 5 GB for an Apple M4, with distillation to win back what compression costs. |
| **Hybrid RAG for Domain-Specific QA** | Sparse and dense retrieval with reranking, built without frameworks. |

Write-ups with diagrams and results are on [my site](https://anirudh-mishra-portfolio.vercel.app).

## Open source

I contribute to [MLflow](https://github.com/mlflow/mlflow), mostly around LLM tracing. I reported a bug where OpenAI calls could fail while tracing was on ([#28606](https://github.com/mlflow/mlflow/issues/28606), now fixed), along with the underlying issue in the OpenAI Python SDK.

## Tools I use

- **Languages:** Python, Java, Kotlin, C++, SQL
- **ML:** PyTorch, Hugging Face, LLMs, multimodal models, LoRA and QLoRA, model compression
- **Agents and retrieval:** tool calling, agent orchestration, RAG, BM25, FAISS, LLM evaluation
- **Backend:** FastAPI, Spring Boot, AWS (Bedrock, OpenSearch, S3), Kafka, Elasticsearch, CI/CD

## Get in touch

[Portfolio](https://anirudh-mishra-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/anirudh-mishra02) · amishra3@andrew.cmu.edu
